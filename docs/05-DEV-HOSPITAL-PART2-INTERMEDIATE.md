# 05. Dev Hospital Tutorial — Part 2: Intermediate

## 5.1 Overview

In Part 2, you extend Dev Hospital with:

- **`dev_hospital_appointment`** — scheduling with calendar views and workflow states
- **Wizards** — reschedule and cancel appointment dialogs
- **Record rules** — doctors see only their patients/appointments
- **Server actions & automated actions**
- **Unit tests**

### Prerequisites

- Completed Part 1 (`dev_hospital_base` installed and working)
- Understanding of ORM relations, views, and security from Doc 03–04

---

## 5.2 Module: `dev_hospital_appointment`

### 5.2.1 Manifest

```python
{
    'name': 'Dev Hospital — Appointments',
    'version': '19.0.1.0.0',
    'depends': ['dev_hospital_base', 'calendar'],
    'data': [
        'security/ir.model.access.csv',
        'security/appointment_security.xml',
        'data/sequence_data.xml',
        'views/appointment_views.xml',
        'views/menu.xml',
        'wizard/reschedule_wizard_views.xml',
    ],
    'installable': True,
}
```

---

## 5.3 Appointment Model

**File:** `models/appointment.py`

```python
from odoo import models, fields, api
from odoo.exceptions import UserError, ValidationError
from datetime import timedelta

class HospitalAppointment(models.Model):
    _name = 'hospital.appointment'
    _description = 'Hospital Appointment'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'appointment_date desc'

    name = fields.Char(
        string='Reference', readonly=True, copy=False,
        default=lambda self: self.env['ir.sequence'].next_by_code('hospital.appointment')
    )
    patient_id = fields.Many2one(
        'hospital.patient', string='Patient', required=True, tracking=True
    )
    doctor_id = fields.Many2one(
        'hospital.doctor', string='Doctor', required=True, tracking=True
    )
    department_id = fields.Many2one(
        'hospital.department', string='Department',
        related='doctor_id.department_id', store=True
    )
    appointment_date = fields.Datetime(
        string='Appointment Date', required=True, tracking=True
    )
    duration = fields.Float(string='Duration (hours)', default=0.5)
    end_date = fields.Datetime(compute='_compute_end_date', store=True)
    appointment_type = fields.Selection([
        ('consultation', 'Consultation'),
        ('followup', 'Follow-up'),
        ('emergency', 'Emergency'),
        ('surgery', 'Surgery'),
    ], string='Type', default='consultation', required=True)
    state = fields.Selection([
        ('draft', 'Draft'),
        ('confirmed', 'Confirmed'),
        ('in_progress', 'In Progress'),
        ('done', 'Done'),
        ('cancelled', 'Cancelled'),
    ], string='Status', default='draft', tracking=True)
    notes = fields.Text(string='Notes')
    color = fields.Integer(compute='_compute_color')

    @api.depends('appointment_date', 'duration')
    def _compute_end_date(self):
        for appt in self:
            if appt.appointment_date and appt.duration:
                appt.end_date = appt.appointment_date + timedelta(hours=appt.duration)
            else:
                appt.end_date = appt.appointment_date

    @api.depends('state')
    def _compute_color(self):
        color_map = {
            'draft': 4, 'confirmed': 7, 'in_progress': 3,
            'done': 10, 'cancelled': 1,
        }
        for appt in self:
            appt.color = color_map.get(appt.state, 0)

    @api.constrains('appointment_date', 'doctor_id', 'state')
    def _check_doctor_availability(self):
        for appt in self:
            if appt.state == 'cancelled':
                continue
            overlapping = self.search([
                ('id', '!=', appt.id),
                ('doctor_id', '=', appt.doctor_id.id),
                ('state', 'not in', ['cancelled', 'done']),
                ('appointment_date', '<', appt.end_date),
                ('end_date', '>', appt.appointment_date),
            ])
            if overlapping:
                raise ValidationError(
                    f'Doctor {appt.doctor_id.name} already has an appointment '
                    f'at this time ({overlapping[0].name}).'
                )

    @api.onchange('patient_id')
    def _onchange_patient_id(self):
        if self.patient_id and self.patient_id.doctor_id:
            self.doctor_id = self.patient_id.doctor_id

    def action_confirm(self):
        self.write({'state': 'confirmed'})

    def action_start(self):
        self.write({'state': 'in_progress'})

    def action_done(self):
        self.write({'state': 'done'})

    def action_cancel(self):
        self.write({'state': 'cancelled'})

    def action_open_reschedule_wizard(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': 'Reschedule Appointment',
            'res_model': 'hospital.appointment.reschedule.wizard',
            'view_mode': 'form',
            'target': 'new',
            'context': {'default_appointment_id': self.id},
        }
```

---

## 5.4 Calendar View

**File:** `views/appointment_views.xml` (excerpt)

```xml
<record id="hospital_appointment_view_calendar" model="ir.ui.view">
    <field name="name">hospital.appointment.calendar</field>
    <field name="model">hospital.appointment</field>
    <field name="arch" type="xml">
        <calendar string="Appointments"
                  date_start="appointment_date"
                  date_stop="end_date"
                  color="doctor_id"
                  mode="week"
                  quick_create="0">
            <field name="patient_id"/>
            <field name="doctor_id"/>
            <field name="state"/>
        </calendar>
    </field>
</record>

<record id="action_hospital_appointment" model="ir.actions.act_window">
    <field name="name">Appointments</field>
    <field name="res_model">hospital.appointment</field>
    <field name="view_mode">calendar,list,form</field>
</record>
```

---

## 5.5 Wizard: Reschedule Appointment

**File:** `wizard/reschedule_wizard.py`

```python
from odoo import models, fields, api
from odoo.exceptions import UserError

class AppointmentRescheduleWizard(models.TransientModel):
    _name = 'hospital.appointment.reschedule.wizard'
    _description = 'Reschedule Appointment Wizard'

    appointment_id = fields.Many2one(
        'hospital.appointment', string='Appointment', required=True
    )
    new_date = fields.Datetime(string='New Date', required=True)
    reason = fields.Text(string='Reason')

    def action_reschedule(self):
        self.ensure_one()
        if self.new_date < fields.Datetime.now():
            raise UserError('Cannot reschedule to a past date.')
        old_date = self.appointment_id.appointment_date
        self.appointment_id.write({'appointment_date': self.new_date})
        self.appointment_id.message_post(
            body=f'Appointment rescheduled from {old_date} to {self.new_date}. '
                 f'Reason: {self.reason or "N/A"}'
        )
        return {'type': 'ir.actions.act_window_close'}
```

**File:** `wizard/reschedule_wizard_views.xml`

```xml
<record id="view_reschedule_wizard_form" model="ir.ui.view">
    <field name="name">hospital.appointment.reschedule.wizard.form</field>
    <field name="model">hospital.appointment.reschedule.wizard</field>
    <field name="arch" type="xml">
        <form string="Reschedule Appointment">
            <group>
                <field name="appointment_id" readonly="1"/>
                <field name="new_date"/>
                <field name="reason"/>
            </group>
            <footer>
                <button name="action_reschedule" string="Reschedule"
                        type="object" class="btn-primary"/>
                <button string="Cancel" class="btn-secondary" special="cancel"/>
            </footer>
        </form>
    </field>
</record>
```

---

## 5.6 Record Rules (Row-Level Security)

**File:** `security/appointment_security.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <!-- Doctors see only their own appointments -->
    <record id="appointment_rule_doctor" model="ir.rule">
        <field name="name">Doctor: Own Appointments Only</field>
        <field name="model_id" ref="model_hospital_appointment"/>
        <field name="domain_force">[('doctor_id.user_id', '=', user.id)]</field>
        <field name="groups" eval="[(4, ref('dev_hospital_base.group_hospital_doctor'))]"/>
    </record>

    <!-- Managers see all -->
    <record id="appointment_rule_manager" model="ir.rule">
        <field name="name">Manager: All Appointments</field>
        <field name="model_id" ref="model_hospital_appointment"/>
        <field name="domain_force">[(1, '=', 1)]</field>
        <field name="groups" eval="[(4, ref('dev_hospital_base.group_hospital_manager'))]"/>
    </record>
</odoo>
```

> **Important:** Link doctors to users by adding `user_id = fields.Many2one('res.users')` on `hospital.doctor` model.

---

## 5.7 Automated Action

Create via UI (Settings → Technical → Automation → Automated Actions) or XML:

```xml
<record id="auto_confirm_appointment_reminder" model="base.automation">
    <field name="name">Appointment: Send Reminder 1 Day Before</field>
    <field name="model_id" ref="model_hospital_appointment"/>
    <field name="trigger">on_time</field>
    <field name="trigger_field_id" ref="field_hospital_appointment__appointment_date"/>
    <field name="trg_date_range">-1</field>
    <field name="trg_date_range_type">day</field>
    <field name="filter_domain">[('state', '=', 'confirmed')]</field>
    <field name="state">code</field>
    <field name="code">
        for record in records:
            record.message_post(
                body="Reminder: Your appointment is tomorrow.",
                partner_ids=record.patient_id.partner_id.ids if record.patient_id.partner_id else []
            )
    </field>
</record>
```

---

## 5.8 Unit Tests

**File:** `tests/test_appointment.py`

```python
from odoo.tests import TransactionCase
from odoo.exceptions import ValidationError
from datetime import datetime, timedelta

class TestHospitalAppointment(TransactionCase):

    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.department = cls.env['hospital.department'].create({'name': 'Cardiology'})
        cls.doctor = cls.env['hospital.doctor'].create({
            'name': 'Dr. Smith',
            'department_id': cls.department.id,
        })
        cls.patient = cls.env['hospital.patient'].create({
            'name': 'Jane Doe',
            'doctor_id': cls.doctor.id,
        })
        cls.appointment_date = datetime.now() + timedelta(days=1)

    def test_create_appointment(self):
        appt = self.env['hospital.appointment'].create({
            'patient_id': self.patient.id,
            'doctor_id': self.doctor.id,
            'appointment_date': self.appointment_date,
        })
        self.assertTrue(appt.name)
        self.assertEqual(appt.state, 'draft')

    def test_overlap_constraint(self):
        self.env['hospital.appointment'].create({
            'patient_id': self.patient.id,
            'doctor_id': self.doctor.id,
            'appointment_date': self.appointment_date,
            'state': 'confirmed',
        })
        with self.assertRaises(ValidationError):
            self.env['hospital.appointment'].create({
                'patient_id': self.patient.id,
                'doctor_id': self.doctor.id,
                'appointment_date': self.appointment_date,
                'state': 'confirmed',
            })

    def test_workflow_confirm_to_done(self):
        appt = self.env['hospital.appointment'].create({
            'patient_id': self.patient.id,
            'doctor_id': self.doctor.id,
            'appointment_date': self.appointment_date,
        })
        appt.action_confirm()
        self.assertEqual(appt.state, 'confirmed')
        appt.action_start()
        appt.action_done()
        self.assertEqual(appt.state, 'done')
```

Run tests:

```bash
./odoo-bin -c odoo19.conf -d dev_hospital_test \
  --test-enable --stop-after-init \
  -i dev_hospital_appointment --log-level=test
```

---

## 5.9 Extend Patient Model (Cross-Module)

**File:** `dev_hospital_appointment/models/patient.py`

```python
from odoo import models, fields, api

class HospitalPatient(models.Model):
    _inherit = 'hospital.patient'

    appointment_ids = fields.One2many(
        'hospital.appointment', 'patient_id', string='Appointments'
    )
    appointment_count = fields.Integer(compute='_compute_appointment_count')

    @api.depends('appointment_ids')
    def _compute_appointment_count(self):
        for patient in self:
            patient.appointment_count = len(patient.appointment_ids)

    def action_view_appointments(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': 'Appointments',
            'res_model': 'hospital.appointment',
            'view_mode': 'list,form,calendar',
            'domain': [('patient_id', '=', self.id)],
            'context': {'default_patient_id': self.id},
        }
```

Add smart button to patient form:

```xml
<button name="action_view_appointments" type="object"
        class="oe_stat_button" icon="fa-calendar">
    <field name="appointment_count" widget="statinfo" string="Appointments"/>
</button>
```

---

## 5.10 Exercises

1. Add `user_id` field on `hospital.doctor` and test record rules with two doctor users.
2. Create a **Gantt view** for surgery-type appointments.
3. Add a **cancel wizard** that requires a cancellation reason before setting state to cancelled.
4. Implement a **cron job** that auto-cancels draft appointments older than 7 days.
5. Write a test for the reschedule wizard.

---

## 5.11 Checkpoint Questions

1. What is the difference between `TransientModel` and regular `Model`?
2. How do record rules interact with access rights in `ir.model.access.csv`?
3. Why do we use `ensure_one()` in action methods?
4. What is the purpose of `special="cancel"` on a wizard button?
5. How does `related` field with `store=True` affect database queries?

---

*Previous: [04 — Dev Hospital Part 1](./04-DEV-HOSPITAL-PART1-BASICS.md) | Next: [06 — Dev Hospital Part 3](./06-DEV-HOSPITAL-PART3-ADVANCED.md)*
