# 04. Dev Hospital Tutorial — Part 1: Basics

## 4.1 Project Overview

**Dev Hospital** is a fictional hospital management system used throughout this training program. In Part 1, you build the foundation module `dev_hospital_base` with three core entities:

- **Department** — Cardiology, Neurology, etc.
- **Doctor** — linked to `res.partner` and a department
- **Patient** — linked to a doctor and department

### Learning Objectives

- Scaffold a complete Odoo module from scratch
- Define models with relations (Many2one, One2many)
- Build form, list, kanban, and search views
- Configure security groups and access rights
- Add sequences, constraints, and computed fields
- Use `mail.thread` for chatter on patient records

---

## 4.2 Project Setup

```bash
cd /home/rizwan/odoo/odoo19.0/odoo_dev_training
mkdir -p training/dev_hospital
cd training/dev_hospital

# Scaffold the base module
../../../odoo-bin scaffold dev_hospital_base .
```

Add to `addons_path` in `odoo19.conf`:

```ini
addons_path = /home/rizwan/odoo/odoo19.0/addons,\
/home/rizwan/odoo/odoo19.0/odoo_dev_training
```

---

## 4.3 Module: `dev_hospital_base`

### 4.3.1 `__manifest__.py`

```python
{
    'name': 'Dev Hospital — Base',
    'version': '19.0.1.0.0',
    'category': 'Healthcare',
    'summary': 'Hospital departments, doctors, and patients',
    'author': 'Rizwan',
    'website': 'https://github.com/rizwanch786/odoo_dev_traning',
    'license': 'LGPL-3',
    'depends': ['base', 'mail'],
    'data': [
        'security/hospital_security.xml',
        'security/ir.model.access.csv',
        'data/sequence_data.xml',
        'views/department_views.xml',
        'views/doctor_views.xml',
        'views/patient_views.xml',
        'views/menu.xml',
    ],
    'demo': [
        'demo/demo_data.xml',
    ],
    'installable': True,
    'application': True,
}
```

### 4.3.2 `__init__.py`

```python
from . import models
```

### 4.3.3 `models/__init__.py`

```python
from . import department
from . import doctor
from . import patient
```

---

## 4.4 Model: Department

**File:** `models/department.py`

```python
from odoo import models, fields

class HospitalDepartment(models.Model):
    _name = 'hospital.department'
    _description = 'Hospital Department'
    _order = 'name'

    name = fields.Char(string='Department Name', required=True)
    code = fields.Char(string='Code', size=10)
    description = fields.Text(string='Description')
    head_doctor_id = fields.Many2one('hospital.doctor', string='Head Doctor')
    doctor_ids = fields.One2many('hospital.doctor', 'department_id', string='Doctors')
    patient_ids = fields.One2many('hospital.patient', 'department_id', string='Patients')
    doctor_count = fields.Integer(compute='_compute_counts', string='Doctors')
    patient_count = fields.Integer(compute='_compute_counts', string='Patients')
    active = fields.Boolean(default=True)

    def _compute_counts(self):
        for dept in self:
            dept.doctor_count = len(dept.doctor_ids)
            dept.patient_count = len(dept.patient_ids)
```

---

## 4.5 Model: Doctor

**File:** `models/doctor.py`

```python
from odoo import models, fields, api

class HospitalDoctor(models.Model):
    _name = 'hospital.doctor'
    _description = 'Hospital Doctor'
    _inherit = ['mail.thread']
    _order = 'name'

    name = fields.Char(string='Doctor Name', required=True, tracking=True)
    partner_id = fields.Many2one('res.partner', string='Contact')
    employee_id = fields.Many2one('hr.employee', string='Employee')  # optional, needs hr
    department_id = fields.Many2one(
        'hospital.department', string='Department', required=True, tracking=True
    )
    specialization = fields.Char(string='Specialization')
    phone = fields.Char(string='Phone')
    email = fields.Char(string='Email')
    image = fields.Image(string='Photo', max_width=1920, max_height=1920)
    patient_ids = fields.One2many('hospital.patient', 'doctor_id', string='Patients')
    patient_count = fields.Integer(compute='_compute_patient_count')
    active = fields.Boolean(default=True)
    color = fields.Integer(string='Color Index')

    @api.depends('patient_ids')
    def _compute_patient_count(self):
        for doctor in self:
            doctor.patient_count = len(doctor.patient_ids)

    @api.onchange('name')
    def _onchange_name(self):
        if self.name and not self.email:
            slug = self.name.lower().replace(' ', '.')
            self.email = f'{slug}@devhospital.com'
```

---

## 4.6 Model: Patient

**File:** `models/patient.py`

```python
from odoo import models, fields, api
from odoo.exceptions import ValidationError
from datetime import date

class HospitalPatient(models.Model):
    _name = 'hospital.patient'
    _description = 'Hospital Patient'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'reference desc'
    _rec_name = 'name'

    reference = fields.Char(
        string='Patient ID', readonly=True, copy=False,
        default=lambda self: self.env['ir.sequence'].next_by_code('hospital.patient')
    )
    name = fields.Char(string='Full Name', required=True, tracking=True)
    date_of_birth = fields.Date(string='Date of Birth', tracking=True)
    age = fields.Integer(compute='_compute_age', string='Age')
    gender = fields.Selection([
        ('male', 'Male'),
        ('female', 'Female'),
        ('other', 'Other'),
    ], string='Gender', tracking=True)
    blood_group = fields.Selection([
        ('a_pos', 'A+'), ('a_neg', 'A-'),
        ('b_pos', 'B+'), ('b_neg', 'B-'),
        ('ab_pos', 'AB+'), ('ab_neg', 'AB-'),
        ('o_pos', 'O+'), ('o_neg', 'O-'),
    ], string='Blood Group')
    phone = fields.Char(string='Phone')
    email = fields.Char(string='Email')
    address = fields.Text(string='Address')
    image = fields.Image(string='Photo', max_width=1920, max_height=1920)
    doctor_id = fields.Many2one('hospital.doctor', string='Primary Doctor', tracking=True)
    department_id = fields.Many2one(
        'hospital.department', string='Department',
        related='doctor_id.department_id', store=True, readonly=True
    )
    notes = fields.Html(string='Medical Notes')
    active = fields.Boolean(default=True)
    state = fields.Selection([
        ('draft', 'Draft'),
        ('confirmed', 'Confirmed'),
        ('discharged', 'Discharged'),
    ], string='Status', default='draft', tracking=True)

    @api.depends('date_of_birth')
    def _compute_age(self):
        today = date.today()
        for patient in self:
            if patient.date_of_birth:
                born = patient.date_of_birth
                patient.age = today.year - born.year - (
                    (today.month, today.day) < (born.month, born.day)
                )
            else:
                patient.age = 0

    @api.constrains('date_of_birth')
    def _check_date_of_birth(self):
        for patient in self:
            if patient.date_of_birth and patient.date_of_birth > date.today():
                raise ValidationError('Date of birth cannot be in the future.')

    def action_confirm(self):
        self.write({'state': 'confirmed'})

    def action_discharge(self):
        self.write({'state': 'discharged'})
```

---

## 4.7 Sequence Data

**File:** `data/sequence_data.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <record id="seq_hospital_patient" model="ir.sequence">
        <field name="name">Patient Reference</field>
        <field name="code">hospital.patient</field>
        <field name="prefix">PAT</field>
        <field name="padding">5</field>
        <field name="company_id" eval="False"/>
    </record>
</odoo>
```

---

## 4.8 Security

**File:** `security/hospital_security.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <record id="module_category_hospital" model="ir.module.category">
        <field name="name">Hospital</field>
        <field name="sequence">50</field>
    </record>

    <record id="group_hospital_receptionist" model="res.groups">
        <field name="name">Receptionist</field>
        <field name="category_id" ref="module_category_hospital"/>
    </record>

    <record id="group_hospital_doctor" model="res.groups">
        <field name="name">Doctor</field>
        <field name="category_id" ref="module_category_hospital"/>
        <field name="implied_ids" eval="[(4, ref('group_hospital_receptionist'))]"/>
    </record>

    <record id="group_hospital_manager" model="res.groups">
        <field name="name">Hospital Manager</field>
        <field name="category_id" ref="module_category_hospital"/>
        <field name="implied_ids" eval="[(4, ref('group_hospital_doctor'))]"/>
    </record>
</odoo>
```

**File:** `security/ir.model.access.csv`

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_hospital_department_receptionist,hospital.department.receptionist,model_hospital_department,group_hospital_receptionist,1,0,0,0
access_hospital_department_manager,hospital.department.manager,model_hospital_department,group_hospital_manager,1,1,1,1
access_hospital_doctor_receptionist,hospital.doctor.receptionist,model_hospital_doctor,group_hospital_receptionist,1,0,0,0
access_hospital_doctor_doctor,hospital.doctor.doctor,model_hospital_doctor,group_hospital_doctor,1,1,0,0
access_hospital_doctor_manager,hospital.doctor.manager,model_hospital_doctor,group_hospital_manager,1,1,1,1
access_hospital_patient_receptionist,hospital.patient.receptionist,model_hospital_patient,group_hospital_receptionist,1,1,1,0
access_hospital_patient_doctor,hospital.patient.doctor,model_hospital_patient,group_hospital_doctor,1,1,0,0
access_hospital_patient_manager,hospital.patient.manager,model_hospital_patient,group_hospital_manager,1,1,1,1
```

---

## 4.9 Patient Form View (Complete Example)

**File:** `views/patient_views.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <record id="hospital_patient_view_form" model="ir.ui.view">
        <field name="name">hospital.patient.form</field>
        <field name="model">hospital.patient</field>
        <field name="arch" type="xml">
            <form string="Patient">
                <header>
                    <button name="action_confirm" string="Confirm" type="object"
                            class="btn-primary" invisible="state != 'draft'"/>
                    <button name="action_discharge" string="Discharge" type="object"
                            invisible="state != 'confirmed'"/>
                    <field name="state" widget="statusbar"
                           statusbar_visible="draft,confirmed,discharged"/>
                </header>
                <sheet>
                    <field name="image" widget="image" class="oe_avatar"
                           options="{'preview_image': 'image'}"/>
                    <div class="oe_title">
                        <label for="name"/>
                        <h1><field name="name" placeholder="Patient Full Name"/></h1>
                        <h3><field name="reference" readonly="1"/></h3>
                    </div>
                    <group>
                        <group string="Personal Info">
                            <field name="date_of_birth"/>
                            <field name="age"/>
                            <field name="gender"/>
                            <field name="blood_group"/>
                        </group>
                        <group string="Contact">
                            <field name="phone" widget="phone"/>
                            <field name="email" widget="email"/>
                            <field name="address"/>
                        </group>
                    </group>
                    <group>
                        <group>
                            <field name="doctor_id"/>
                            <field name="department_id"/>
                        </group>
                    </group>
                    <notebook>
                        <page string="Medical Notes" name="notes">
                            <field name="notes"/>
                        </page>
                    </notebook>
                </sheet>
                <chatter/>
            </form>
        </field>
    </record>

    <record id="hospital_patient_view_list" model="ir.ui.view">
        <field name="name">hospital.patient.list</field>
        <field name="model">hospital.patient</field>
        <field name="arch" type="xml">
            <list string="Patients" decoration-info="state == 'draft'"
                  decoration-success="state == 'confirmed'"
                  decoration-muted="state == 'discharged'">
                <field name="reference"/>
                <field name="name"/>
                <field name="gender"/>
                <field name="age"/>
                <field name="doctor_id"/>
                <field name="department_id"/>
                <field name="state" widget="badge"
                       decoration-info="state == 'draft'"
                       decoration-success="state == 'confirmed'"/>
            </list>
        </field>
    </record>

    <record id="hospital_patient_view_kanban" model="ir.ui.view">
        <field name="name">hospital.patient.kanban</field>
        <field name="model">hospital.patient</field>
        <field name="arch" type="xml">
            <kanban class="o_kanban_mobile">
                <field name="name"/>
                <field name="doctor_id"/>
                <field name="state"/>
                <templates>
                    <t t-name="card">
                        <field name="name" class="fw-bold"/>
                        <field name="doctor_id"/>
                        <field name="state" widget="badge"/>
                    </t>
                </templates>
            </kanban>
        </field>
    </record>

    <record id="action_hospital_patient" model="ir.actions.act_window">
        <field name="name">Patients</field>
        <field name="res_model">hospital.patient</field>
        <field name="view_mode">list,kanban,form</field>
    </record>
</odoo>
```

---

## 4.10 Install & Test

```bash
./odoo-bin -c odoo19.conf -d dev_hospital \
  -i dev_hospital_base --stop-after-init
```

### Test Checklist

- [ ] Hospital app appears in Apps menu
- [ ] Create 3 departments: Cardiology, Neurology, Pediatrics
- [ ] Create 5 doctors assigned to departments
- [ ] Create 10 patients with auto-generated PAT00001 references
- [ ] Confirm a patient — state changes to Confirmed
- [ ] Age computes correctly from date of birth
- [ ] Chatter works on patient form (post a message)
- [ ] Receptionist cannot delete patients; Manager can

---

## 4.11 Exercises

1. Add a **unique constraint** on `hospital.department.code`.
2. Add a **smart button** on the doctor form showing patient count; clicking opens patient list filtered by doctor.
3. Add a **default value** for `department_id` on patient based on the current user's default department (use context).
4. Create **demo data** with 3 departments, 5 doctors, and 15 patients.
5. Add `avatar` display on kanban using `image` field.

---

## 4.12 Checkpoint Questions

1. What is `_rec_name` and when would you change it?
2. Explain the difference between `related` and `compute` fields.
3. Why is `reference` field set with `copy=False` and `readonly=True`?
4. What happens if you forget to add a model to `ir.model.access.csv`?
5. When must you run `-u dev_hospital_base` vs just restarting the server?

---

*Previous: [03 — Odoo Fundamentals](./03-ODOO-FUNDAMENTALS.md) | Next: [05 — Dev Hospital Part 2](./05-DEV-HOSPITAL-PART2-INTERMEDIATE.md)*
