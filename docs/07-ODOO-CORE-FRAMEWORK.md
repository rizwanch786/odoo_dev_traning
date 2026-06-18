# 07. Odoo Core Framework Deep Dive

## 7.1 The Registry

Every Odoo database has a **registry** — a mapping of model names to Python classes, built at server startup or first request.

```
Database "dev_hospital"
        │
        ▼
┌───────────────────┐
│     Registry      │
│  ┌─────────────┐  │
│  │ hospital.   │  │
│  │  patient    │──┼──► HospitalPatient class
│  ├─────────────┤  │
│  │ res.partner │──┼──► ResPartner class (+ all inherits)
│  ├─────────────┤  │
│  │ account.move│──┼──► AccountMove class
│  └─────────────┘  │
└───────────────────┘
```

Key points:
- Registry is **per-database** (not global)
- Rebuilt on module install/upgrade (`-i`, `-u`)
- Models from all installed modules are merged via MRO
- Invalidated in multi-worker setups via signaling

```python
# Access registry programmatically
registry = self.env.registry
model_names = registry.models  # dict of all models
```

---

## 7.2 Environment (`env`)

The `Environment` is the gateway to the ORM:

```python
env = self.env

env.cr        # Database cursor (psycopg2)
env.uid       # Current user ID (int)
env.user      # res.users record
env.company   # res.company record
env.companies # All allowed companies
env.context   # dict — language, allowed_company_ids, etc.
env.su        # bool — superuser flag
```

### Environment Variants

```python
# Superuser — bypasses all security
self.env['hospital.patient'].sudo().search([])

# Different user
self.env['hospital.patient'].with_user(other_user).search([])

# Context override
self.with_context(active_test=False).search([])  # include archived
self.with_context(lang='fr_FR').patient_id.name  # translated

# Company switch
self.with_company(branch_company).env.company
```

---

## 7.3 Transaction Management

Odoo wraps each request in a database transaction:

```
Request Start
     │
     ▼
  BEGIN (implicit)
     │
     ▼
  ORM operations (create/write/unlink)
     │
     ├── Success → COMMIT
     └── Exception → ROLLBACK
```

```python
# Manual cursor (rare — cron jobs, controllers)
with self.env.cr.savepoint():
    try:
        record.write({'state': 'done'})
    except Exception:
        # savepoint rolled back; outer transaction continues
        pass

# New cursor (independent transaction)
with self.env.registry.cursor() as new_cr:
    new_env = api.Environment(new_cr, self.env.uid, self.env.context)
    new_env['hospital.patient'].create({'name': 'Test'})
    new_cr.commit()
```

---

## 7.4 ORM Internals

### 7.4.1 Recordset

```python
patients = env['hospital.patient'].search([('active', '=', True)])
# patients is a recordset — ordered collection of records

len(patients)           # count
patients[0]             # first record (singleton)
patients[:5]            # slice
patients.filtered(lambda p: p.age > 18)
patients.mapped('name') # ['Alice', 'Bob', ...]
patients.sorted('name')
patients.grouped('department_id')  # Odoo 17+
```

### 7.4.2 Prefetching

Odoo automatically prefetches related records to minimize SQL queries:

```python
# BAD — N+1 queries
for patient in patients:
    print(patient.doctor_id.name)  # each access may query

# GOOD — prefetch happens automatically for recordsets
for patient in patients:
    print(patient.doctor_id.name)  # doctor records prefetched in batch
```

### 7.4.3 Computed Fields — Stored vs Non-Stored

```python
# Non-stored — computed on every access
total = fields.Float(compute='_compute_total')

# Stored — computed and saved to DB; searchable
total = fields.Float(compute='_compute_total', store=True)

# Inverse — writable computed field
partner_name = fields.Char(compute='_compute_partner_name', inverse='_inverse_partner_name')
```

### 7.4.4 `@api.depends_context`

```python
@api.depends_context('company')
def _compute_price(self):
    for record in self:
        record.price = record.base_price * self.env.company.price_factor
```

---

## 7.5 Field Types — Advanced

### Related Fields

```python
# Proxy field from related record
patient_email = fields.Char(related='partner_id.email', store=True, readonly=False)
# readonly=False makes it writable (writes through to partner_id.email)
```

### Monetary Fields

```python
amount = fields.Monetary(currency_field='currency_id')
currency_id = fields.Many2one('res.currency', default=lambda self: self.env.company.currency_id)
```

### Properties Fields (Odoo 16+)

```python
properties = fields.Properties('Properties', definition='department_id.patient_properties')
```

---

## 7.6 Constraints

### SQL Constraints

```python
_sql_constraints = [
    ('unique_code', 'UNIQUE(code)', 'Code must be unique!'),
    ('positive_fee', 'CHECK(consultation_fee >= 0)', 'Fee must be positive.'),
]
```

### Python Constraints

```python
@api.constrains('appointment_date', 'doctor_id')
def _check_availability(self):
    for appt in self:
        if appt.appointment_date < fields.Datetime.now():
            raise ValidationError('Appointment date must be in the future.')
```

### `_sql_constraints` vs `@api.constrains`

| Feature | SQL | Python |
|---------|-----|--------|
| Performance | Faster (DB-level) | Slower (Python loop) |
| Cross-field logic | Limited | Full Python |
| Error message | Static | Dynamic |
| Runs on | DB insert/update | After ORM write |

---

## 7.7 Cron Jobs (Scheduled Actions)

**File:** `data/cron_data.xml`

```xml
<record id="cron_cancel_old_draft_appointments" model="ir.cron">
    <field name="name">Hospital: Cancel Old Draft Appointments</field>
    <field name="model_id" ref="model_hospital_appointment"/>
    <field name="state">code</field>
    <field name="code">model._cron_cancel_old_drafts()</field>
    <field name="interval_number">1</field>
    <field name="interval_type">days</field>
    <field name="numbercall">-1</field>
    <field name="active" eval="True"/>
</record>
```

```python
@api.model
def _cron_cancel_old_drafts(self):
    deadline = fields.Datetime.now() - timedelta(days=7)
    old_drafts = self.search([
        ('state', '=', 'draft'),
        ('create_date', '<', deadline),
    ])
    old_drafts.write({'state': 'cancelled'})
    _logger.info('Cancelled %d old draft appointments', len(old_drafts))
```

---

## 7.8 Mail Thread & Activities

```python
class HospitalPatient(models.Model):
    _inherit = ['mail.thread', 'mail.activity.mixin']

    name = fields.Char(tracking=True)  # changes logged in chatter
    state = fields.Selection([...], tracking=True)

    def action_schedule_followup(self):
        self.activity_schedule(
            'mail.mail_activity_data_call',
            date_deadline=fields.Date.today() + timedelta(days=7),
            summary='Follow-up call',
            user_id=self.doctor_id.user_id.id,
        )
```

### Message Posting

```python
patient.message_post(
    body='Lab results received.',
    message_type='notification',
    subtype_xmlid='mail.mt_note',
)
```

---

## 7.9 View Inheritance

```xml
<!-- Extend patient form from appointment module -->
<record id="hospital_patient_form_inherit_appointment" model="ir.ui.view">
    <field name="name">hospital.patient.form.inherit.appointment</field>
    <field name="model">hospital.patient</field>
    <field name="inherit_id" ref="dev_hospital_base.hospital_patient_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//div[@name='button_box']" position="inside">
            <button name="action_view_appointments" type="object"
                    class="oe_stat_button" icon="fa-calendar">
                <field name="appointment_count" widget="statinfo" string="Appointments"/>
            </button>
        </xpath>
    </field>
</record>
```

### XPath Positions

| Position | Effect |
|----------|--------|
| `inside` | Append inside matched element |
| `after` | Insert after matched element |
| `before` | Insert before matched element |
| `replace` | Replace matched element |
| `attributes` | Modify attributes of matched element |

---

## 7.10 Security Architecture

```
User Request
     │
     ▼
┌─────────────┐
│ Access Rights│  ir.model.access — can user CRUD this model at all?
│   (ACL)      │
└──────┬──────┘
       │ pass
       ▼
┌─────────────┐
│ Record Rules │  ir.rule — which records can user see/edit?
│  (Row-level) │
└──────┬──────┘
       │ pass
       ▼
┌─────────────┐
│ Field Access │  groups= on field — visible to which groups?
└──────┬──────┘
       │
       ▼
   ORM Operation
```

### Field-Level Security

```python
salary = fields.Float(groups='hr.group_hr_manager')
```

```xml
<field name="consultation_fee" groups="dev_hospital_base.group_hospital_manager"/>
```

---

## 7.11 Caching

```python
# ORM cache — invalidate on write
@tools.ormcache('model_name', 'mode')
def _get_view(self, model_name, mode):
    ...

# Clear cache after module upgrade
self.env.registry.clear_cache()
```

---

## 7.12 Exercises

1. Add a cron that sends weekly appointment summary to hospital managers.
2. Create a stored computed field `is_senior` (age > 65) and add a search filter.
3. Use `message_post` with email notification when appointment is confirmed.
4. Inherit the patient form from a third module using xpath `position="after"`.
5. Write a SQL constraint and a Python constraint for the same business rule — compare error messages.

---

## 7.13 Checkpoint Questions

1. What is the difference between `env.cr` and `self.env.registry.cursor()`?
2. When does Odoo rebuild the registry?
3. How do `ir.model.access` and `ir.rule` work together?
4. What is `tracking=True` on a field?
5. Why should cron methods use `@api.model` instead of operating on `self`?

---

*Previous: [06 — Dev Hospital Part 3](./06-DEV-HOSPITAL-PART3-ADVANCED.md) | Next: [08 — Reports Development](./08-REPORTS-DEVELOPMENT.md)*
