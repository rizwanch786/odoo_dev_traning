# 06. Dev Hospital Tutorial — Part 3: Advanced

## 6.1 Overview

Part 3 completes the Dev Hospital project with advanced patterns:

- **`dev_hospital_prescription`** — medicines, prescription lines, stock integration concepts
- **`dev_hospital_billing`** — invoice generation from appointments
- **Model inheritance** — extend `res.partner`, `account.move`
- **SQL constraints, indexes, and performance**
- **Multi-company support**
- **Abstract models (mixins)**

---

## 6.2 Module: `dev_hospital_prescription`

### 6.2.1 Models

```python
# models/medicine.py
class HospitalMedicine(models.Model):
    _name = 'hospital.medicine'
    _description = 'Medicine'

    name = fields.Char(required=True)
    code = fields.Char()
    medicine_type = fields.Selection([
        ('tablet', 'Tablet'), ('capsule', 'Capsule'),
        ('syrup', 'Syrup'), ('injection', 'Injection'),
    ])
    unit_price = fields.Float(string='Unit Price')
    active = fields.Boolean(default=True)

    _sql_constraints = [
        ('code_unique', 'UNIQUE(code)', 'Medicine code must be unique!'),
    ]


# models/prescription.py
class HospitalPrescription(models.Model):
    _name = 'hospital.prescription'
    _description = 'Prescription'
    _inherit = ['mail.thread']
    _order = 'date desc'

    name = fields.Char(readonly=True, copy=False,
        default=lambda self: self.env['ir.sequence'].next_by_code('hospital.prescription'))
    patient_id = fields.Many2one('hospital.patient', required=True)
    doctor_id = fields.Many2one('hospital.doctor', required=True)
    appointment_id = fields.Many2one('hospital.appointment')
    date = fields.Date(default=fields.Date.today)
    state = fields.Selection([
        ('draft', 'Draft'), ('confirmed', 'Confirmed'), ('dispensed', 'Dispensed'),
    ], default='draft', tracking=True)
    line_ids = fields.One2many('hospital.prescription.line', 'prescription_id')
    total_amount = fields.Monetary(compute='_compute_total', store=True)
    currency_id = fields.Many2one('res.currency',
        default=lambda self: self.env.company.currency_id)
    notes = fields.Text()

    @api.depends('line_ids.subtotal')
    def _compute_total(self):
        for rx in self:
            rx.total_amount = sum(rx.line_ids.mapped('subtotal'))

    def action_confirm(self):
        self.write({'state': 'confirmed'})


class HospitalPrescriptionLine(models.Model):
    _name = 'hospital.prescription.line'
    _description = 'Prescription Line'

    prescription_id = fields.Many2one('hospital.prescription', ondelete='cascade')
    medicine_id = fields.Many2one('hospital.medicine', required=True)
    dosage = fields.Char(string='Dosage', help='e.g. 1 tablet twice daily')
    quantity = fields.Float(default=1.0)
    unit_price = fields.Float(related='medicine_id.unit_price')
    subtotal = fields.Float(compute='_compute_subtotal', store=True)

    @api.depends('quantity', 'unit_price')
    def _compute_subtotal(self):
        for line in self:
            line.subtotal = line.quantity * line.unit_price
```

---

## 6.3 Module: `dev_hospital_billing`

Integrates appointments with Odoo Accounting.

### 6.3.1 Manifest

```python
{
    'name': 'Dev Hospital — Billing',
    'version': '19.0.1.0.0',
    'depends': ['dev_hospital_appointment', 'account'],
    'data': [
        'views/appointment_views.xml',
        'views/account_move_views.xml',
        'data/product_data.xml',
    ],
}
```

### 6.3.2 Extend Appointment with Invoicing

```python
# models/appointment.py
class HospitalAppointment(models.Model):
    _inherit = 'hospital.appointment'

    invoice_id = fields.Many2one('account.move', string='Invoice', copy=False)
    consultation_fee = fields.Monetary(
        related='doctor_id.consultation_fee', string='Fee'
    )
    currency_id = fields.Many2one('res.currency',
        default=lambda self: self.env.company.currency_id)

    def action_create_invoice(self):
        for appt in self:
            if appt.invoice_id:
                raise UserError('Invoice already exists for this appointment.')
            if appt.state != 'done':
                raise UserError('Only completed appointments can be invoiced.')

            invoice = self.env['account.move'].create({
                'move_type': 'out_invoice',
                'partner_id': appt.patient_id.partner_id.id,
                'invoice_date': fields.Date.today(),
                'invoice_line_ids': [(0, 0, {
                    'name': f'Consultation — {appt.appointment_type}',
                    'quantity': 1,
                    'price_unit': appt.consultation_fee or 100.0,
                })],
            })
            appt.invoice_id = invoice.id
            appt.message_post(body=f'Invoice {invoice.name} created.')

        return True

    def action_view_invoice(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'res_model': 'account.move',
            'res_id': self.invoice_id.id,
            'view_mode': 'form',
        }
```

Add `consultation_fee` and `partner_id` on respective models:

```python
# dev_hospital_base/models/doctor.py
consultation_fee = fields.Monetary(string='Consultation Fee')
currency_id = fields.Many2one('res.currency',
    default=lambda self: self.env.company.currency_id)

# dev_hospital_base/models/patient.py
partner_id = fields.Many2one('res.partner', string='Contact')

@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        if not vals.get('partner_id'):
            partner = self.env['res.partner'].create({
                'name': vals.get('name', 'Patient'),
                'email': vals.get('email'),
                'phone': vals.get('phone'),
            })
            vals['partner_id'] = partner.id
    return super().create(vals_list)
```

---

## 6.4 Inheritance Patterns

### 6.4.1 Classical Inheritance (`_inherit` without `_name`)

```python
class HospitalDoctor(models.Model):
    _inherit = 'hospital.doctor'

    consultation_fee = fields.Monetary(string='Consultation Fee')
```

Extends the existing model in-place. All modules sharing this `_name` contribute fields and methods.

### 6.4.2 Prototype Inheritance (`_inherit` + `_name`)

```python
class HospitalPatientPartner(models.Model):
    _name = 'hospital.patient'
    _inherit = ['hospital.patient', 'portal.mixin']

    # Adds portal.mixin methods to hospital.patient
```

### 6.4.3 Delegation Inheritance (`_inherits`)

```python
class HospitalDoctor(models.Model):
    _name = 'hospital.doctor'
    _inherits = {'res.partner': 'partner_id'}

    partner_id = fields.Many2one('res.partner', required=True, ondelete='cascade')
    # Access partner fields directly: doctor.email, doctor.name
```

Creates a "parent" record automatically. Doctor record **contains** a partner record.

| Pattern | Use When |
|---------|----------|
| Classical `_inherit` | Adding fields/methods to existing model |
| Prototype | Merging multiple mixins into one model |
| Delegation `_inherits` | Your model "is-a" extension of another model |

---

## 6.5 Abstract Model (Mixin)

```python
# models/hospital_mixin.py
class HospitalTimestampMixin(models.AbstractModel):
    _name = 'hospital.timestamp.mixin'
    _description = 'Timestamp Mixin'

    created_by_id = fields.Many2one('res.users', readonly=True)
    confirmed_by_id = fields.Many2one('res.users', readonly=True)
    confirmed_date = fields.Datetime(readonly=True)

    def _action_confirm_with_tracking(self):
        self.write({
            'confirmed_by_id': self.env.user.id,
            'confirmed_date': fields.Datetime.now(),
        })


# Usage in prescription model:
class HospitalPrescription(models.Model):
    _name = 'hospital.prescription'
    _inherit = ['hospital.prescription', 'hospital.timestamp.mixin']
```

---

## 6.6 Override Chain & `super()`

```python
class HospitalPatient(models.Model):
    _inherit = 'hospital.patient'

    @api.model_create_multi
    def create(self, vals_list):
        # Pre-processing
        records = super().create(vals_list)
        # Post-processing
        for record in records:
            record.message_post(body='Patient registered in the system.')
        return records

    def unlink(self):
        for patient in self:
            if patient.appointment_ids.filtered(lambda a: a.state not in ('done', 'cancelled')):
                raise UserError('Cannot delete patient with active appointments.')
        return super().unlink()
```

**MRO (Method Resolution Order):** When multiple modules inherit the same model, Odoo uses dependency order from `depends` in manifests. Always call `super()` to preserve the chain.

---

## 6.7 Performance: Indexes & Query Optimization

```python
class HospitalAppointment(models.Model):
    _name = 'hospital.appointment'

    # Add SQL index on frequently searched fields
    _sql_constraints = []

    # In Odoo 16+, use index attribute:
    doctor_id = fields.Many2one('hospital.doctor', index=True)
    appointment_date = fields.Datetime(index=True)
```

Profiling in shell:

```python
# Enable SQL logging
import logging
logging.getLogger('odoo.sql_db').setLevel(logging.DEBUG)

# Use search_count instead of len(search())
count = env['hospital.appointment'].search_count([('state', '=', 'confirmed')])

# Use mapped() for field extraction
names = appointments.mapped('patient_id.name')

# Prefetch: browse related records efficiently
patients = appointments.mapped('patient_id')  # single query
```

---

## 6.8 Multi-Company

```python
class HospitalDepartment(models.Model):
    _name = 'hospital.department'

    company_id = fields.Many2one(
        'res.company', string='Company',
        default=lambda self: self.env.company,
        index=True,
    )

# Record rule:
# [('company_id', 'in', company_ids)]
```

---

## 6.9 Complete Module Dependency Graph

```mermaid
graph TD
    base[base] --> mail[mail]
    mail --> dev_base[dev_hospital_base]
    dev_base --> dev_appt[dev_hospital_appointment]
    calendar --> dev_appt
    dev_appt --> dev_rx[dev_hospital_prescription]
    dev_appt --> dev_bill[dev_hospital_billing]
    account --> dev_bill
    dev_appt --> dev_portal[dev_hospital_portal]
    portal --> dev_portal
    dev_appt --> dev_dash[dev_hospital_dashboard]
    web --> dev_dash
```

---

## 6.10 Exercises

1. Add `partner_id` auto-creation on patient and link invoices correctly.
2. Implement prescription → invoice flow (bill medicines to patient).
3. Add `_inherits` delegation for doctor → `res.partner`.
4. Write an `unlink` override that prevents deleting patients with confirmed prescriptions.
5. Add `company_id` to all models and test with 2 companies.
6. Profile a slow `search()` using SQL logging and optimize with `index=True`.

---

## 6.11 Checkpoint Questions

1. When would you use `_inherits` vs `partner_id = Many2one('res.partner')`?
2. What happens if two modules override the same method without calling `super()`?
3. Why is `store=True` important on computed fields used in search domains?
4. How does `ondelete='cascade'` on a Many2one affect deletion?
5. Explain the difference between `mapped()` and a for-loop with individual field access.

---

*Previous: [05 — Dev Hospital Part 2](./05-DEV-HOSPITAL-PART2-INTERMEDIATE.md) | Next: [07 — Odoo Core Framework](./07-ODOO-CORE-FRAMEWORK.md)*
