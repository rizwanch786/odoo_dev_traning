# 09. Portal Development

## 9.1 Overview

The Odoo **portal** allows external users (patients, customers, vendors) to access specific data through a web interface without backend access. Key components:

- `portal` module — base portal layout and authentication
- **Controllers** — HTTP routes serving portal pages
- **QWeb templates** — portal-specific HTML
- **Security** — portal user group + record rules
- **`portal.mixin`** — access URL and portal visibility helpers

---

## 9.2 Architecture

```
Patient (portal user) logs in at /web/login
              │
              ▼
┌─────────────────────────┐
│   Portal Home /my       │  portal.portal_my_home
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  /my/appointments       │  Custom controller route
│  Controller             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  QWeb Template          │  Renders appointment list
│  (portal layout)        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Record Rules           │  Patient sees only own records
└─────────────────────────┘
```

---

## 9.3 Module Setup: `dev_hospital_portal`

```python
{
    'name': 'Dev Hospital — Portal',
    'version': '19.0.1.0.0',
    'depends': ['dev_hospital_appointment', 'portal'],
    'data': [
        'security/portal_security.xml',
        'views/portal_templates.xml',
    ],
    'installable': True,
}
```

---

## 9.4 Link Patient to Portal User

```python
# models/patient.py
class HospitalPatient(models.Model):
    _inherit = ['hospital.patient', 'portal.mixin']

    def _compute_access_url(self):
        for patient in self:
            patient.access_url = f'/my/patient/{patient.id}'

    def action_grant_portal_access(self):
        """Create portal user for patient."""
        portal_group = self.env.ref('base.group_portal')
        for patient in self:
            if not patient.partner_id:
                raise UserError('Patient must have a linked contact.')
            if not patient.partner_id.user_ids:
                user = self.env['res.users'].sudo().create({
                    'name': patient.name,
                    'login': patient.email or f'patient_{patient.id}@devhospital.com',
                    'partner_id': patient.partner_id.id,
                    'groups_id': [(6, 0, [portal_group.id])],
                })
                patient.partner_id.signup_prepare()
```

---

## 9.5 Portal Security

**File:** `security/portal_security.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- Portal users see only their own patient record -->
    <record id="patient_portal_rule" model="ir.rule">
        <field name="name">Portal: Own Patient Record</field>
        <field name="model_id" ref="dev_hospital_base.model_hospital_patient"/>
        <field name="domain_force">[('partner_id', '=', user.partner_id.id)]</field>
        <field name="groups" eval="[(4, ref('base.group_portal'))]"/>
    </record>

    <!-- Portal users see only their own appointments -->
    <record id="appointment_portal_rule" model="ir.rule">
        <field name="name">Portal: Own Appointments</field>
        <field name="model_id" ref="dev_hospital_appointment.model_hospital_appointment"/>
        <field name="domain_force">[('patient_id.partner_id', '=', user.partner_id.id)]</field>
        <field name="groups" eval="[(4, ref('base.group_portal'))]"/>
    </record>
</odoo>
```

**File:** `security/ir.model.access.csv`

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_hospital_patient_portal,hospital.patient.portal,model_hospital_patient,base.group_portal,1,0,0,0
access_hospital_appointment_portal,hospital.appointment.portal,model_hospital_appointment,base.group_portal,1,0,0,0
```

---

## 9.6 Portal Controller

**File:** `controllers/portal.py`

```python
from odoo import http, _
from odoo.http import request
from odoo.addons.portal.controllers.portal import CustomerPortal, pager as portal_pager

class HospitalPortal(CustomerPortal):

    def _prepare_home_portal_values(self, counters):
        values = super()._prepare_home_portal_values(counters)
        partner = request.env.user.partner_id
        patient = request.env['hospital.patient'].search([
            ('partner_id', '=', partner.id)
        ], limit=1)
        if patient:
            values['appointment_count'] = request.env['hospital.appointment'].search_count([
                ('patient_id', '=', patient.id),
                ('state', 'in', ['confirmed', 'in_progress']),
            ])
        return values

    @http.route(['/my/appointments', '/my/appointments/page/<int:page>'],
                type='http', auth='user', website=True)
    def portal_my_appointments(self, page=1, sortby=None, **kw):
        partner = request.env.user.partner_id
        patient = request.env['hospital.patient'].search([
            ('partner_id', '=', partner.id)
        ], limit=1)

        if not patient:
            return request.redirect('/my')

        Appointment = request.env['hospital.appointment']
        domain = [('patient_id', '=', patient.id)]

        appointment_count = Appointment.search_count(domain)
        pager = portal_pager(
            url='/my/appointments',
            total=appointment_count,
            page=page,
            step=10,
        )

        appointments = Appointment.search(
            domain,
            order='appointment_date desc',
            limit=10,
            offset=pager['offset'],
        )

        values = {
            'patient': patient,
            'appointments': appointments,
            'page_name': 'appointments',
            'pager': pager,
            'default_url': '/my/appointments',
        }
        return request.render('dev_hospital_portal.portal_my_appointments', values)

    @http.route(['/my/appointments/<int:appointment_id>'],
                type='http', auth='user', website=True)
    def portal_appointment_detail(self, appointment_id, **kw):
        appointment = request.env['hospital.appointment'].browse(appointment_id)
        if appointment.patient_id.partner_id != request.env.user.partner_id:
            return request.redirect('/my')
        return request.render('dev_hospital_portal.portal_appointment_detail', {
            'appointment': appointment,
            'page_name': 'appointments',
        })
```

**File:** `controllers/__init__.py`

```python
from . import portal
```

---

## 9.7 Portal Templates

**File:** `views/portal_templates.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- Add appointment counter to portal home -->
    <template id="portal_my_home_appointments" inherit_id="portal.portal_my_home"
              name="Portal Home: Appointments">
        <xpath expr="//div[hasclass('o_portal_docs')]" position="inside">
            <t t-call="portal.portal_docs_entry">
                <t t-set="icon" t-value="'/dev_hospital_portal/static/src/img/calendar.svg'"/>
                <t t-set="title">Appointments</t>
                <t t-set="url" t-value="'/my/appointments'"/>
                <t t-set="text">View your hospital appointments</t>
                <t t-set="placeholder_count" t-value="'appointment_count'"/>
            </t>
        </xpath>
    </template>

    <!-- Appointment list page -->
    <template id="portal_my_appointments" name="My Appointments">
        <t t-call="portal.portal_layout">
            <t t-set="breadcrumbs_searchbar" t-value="True"/>
            <t t-call="portal.portal_searchbar">
                <t t-set="title">Appointments</t>
            </t>

            <t t-if="not appointments">
                <div class="alert alert-info">
                    You have no appointments scheduled.
                </div>
            </t>
            <t t-else="">
                <div class="table-responsive">
                    <table class="table table-hover">
                        <thead>
                            <tr>
                                <th>Reference</th>
                                <th>Date</th>
                                <th>Doctor</th>
                                <th>Type</th>
                                <th>Status</th>
                            </tr>
                        </thead>
                        <tbody>
                            <t t-foreach="appointments" t-as="appt">
                                <tr>
                                    <td>
                                        <a t-att-href="'/my/appointments/%s' % appt.id">
                                            <t t-esc="appt.name"/>
                                        </a>
                                    </td>
                                    <td><span t-field="appt.appointment_date"/></td>
                                    <td><span t-field="appt.doctor_id"/></td>
                                    <td><span t-field="appt.appointment_type"/></td>
                                    <td>
                                        <span t-if="appt.state == 'confirmed'"
                                              class="badge bg-success">Confirmed</span>
                                        <span t-elif="appt.state == 'done'"
                                              class="badge bg-primary">Done</span>
                                        <span t-else="" class="badge bg-secondary">
                                            <t t-esc="appt.state"/>
                                        </span>
                                    </td>
                                </tr>
                            </t>
                        </tbody>
                    </table>
                </div>
                <div t-if="pager" class="o_portal_pager">
                    <t t-call="portal.pager"/>
                </div>
            </t>
        </t>
    </template>

    <!-- Appointment detail page -->
    <template id="portal_appointment_detail" name="Appointment Detail">
        <t t-call="portal.portal_layout">
            <div class="container mt-4">
                <h2>Appointment <t t-esc="appointment.name"/></h2>
                <div class="card">
                    <div class="card-body">
                        <p><strong>Date:</strong> <span t-field="appointment.appointment_date"/></p>
                        <p><strong>Doctor:</strong> <span t-field="appointment.doctor_id"/></p>
                        <p><strong>Department:</strong> <span t-field="appointment.department_id"/></p>
                        <p><strong>Type:</strong> <span t-field="appointment.appointment_type"/></p>
                        <p><strong>Status:</strong> <span t-field="appointment.state"/></p>
                        <p t-if="appointment.notes"><strong>Notes:</strong> <span t-field="appointment.notes"/></p>
                    </div>
                </div>
                <a href="/my/appointments" class="btn btn-secondary mt-3">← Back to Appointments</a>
            </div>
        </t>
    </template>
</odoo>
```

---

## 9.8 JSON-RPC API for Portal (AJAX)

```python
@http.route('/my/appointments/api', type='jsonrpc', auth='user')
def portal_appointments_api(self):
    partner = request.env.user.partner_id
    patient = request.env['hospital.patient'].search([
        ('partner_id', '=', partner.id)
    ], limit=1)
    if not patient:
        return []
    appointments = request.env['hospital.appointment'].search_read(
        [('patient_id', '=', patient.id)],
        fields=['name', 'appointment_date', 'doctor_id', 'state'],
        order='appointment_date desc',
        limit=20,
    )
    return appointments
```

---

## 9.9 Portal User Creation Workflow

```
Receptionist creates Patient
         │
         ▼
Patient has partner_id (auto-created)
         │
         ▼
Receptionist clicks "Grant Portal Access"
         │
         ▼
System creates res.users (portal group)
         │
         ▼
Signup email sent to patient
         │
         ▼
Patient sets password via /web/signup
         │
         ▼
Patient logs in → sees /my/appointments
```

---

## 9.10 Security Best Practices

| Rule | Reason |
|------|--------|
| Always verify `partner_id` in controllers | Record rules can be bypassed with `sudo()` |
| Use `auth='user'` on portal routes | Ensures authentication |
| Never use `auth='none'` for patient data | Exposes data publicly |
| Portal users get `base.group_portal` only | Minimal permissions |
| Validate record ownership before render | Prevent IDOR attacks |

```python
# Always verify ownership
appointment = request.env['hospital.appointment'].browse(appointment_id)
if appointment.patient_id.partner_id != request.env.user.partner_id:
    return request.redirect('/my')  # or raise NotFound
```

---

## 9.11 Exercises

1. Create `dev_hospital_portal` module with appointment list and detail pages.
2. Add portal home counter showing upcoming appointment count.
3. Implement "Grant Portal Access" button on patient form.
4. Add record rules so portal patients see only their data.
5. Create a JSON API endpoint returning next 5 appointments.
6. Add prescription list to portal (read-only).

---

## 9.12 Checkpoint Questions

1. What is the difference between `auth='user'` and `auth='public'`?
2. How does `portal.mixin` help with portal URLs?
3. Why must controllers verify record ownership even with record rules?
4. What template provides the portal page layout wrapper?
5. How do you add a new card to the `/my` portal home page?

---

*Previous: [08 — Reports Development](./08-REPORTS-DEVELOPMENT.md) | Next: [10 — Dashboard, JS & OWL](./10-DASHBOARD-JS-OWL.md)*
