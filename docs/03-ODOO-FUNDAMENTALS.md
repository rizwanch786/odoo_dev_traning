# 03. Odoo Fundamentals & Module Structure

## 3.1 What Is Odoo?

Odoo is an open-source ERP/CRM platform built on:

- **Python** — business logic, ORM, controllers
- **PostgreSQL** — data persistence
- **XML** — views, menus, security, data files
- **JavaScript (OWL)** — frontend UI framework
- **QWeb** — templating for reports and website

Everything in Odoo is a **module** (also called an addon). Even core features like Sales (`sale`) and Accounting (`account`) are modules.

---

## 3.2 Module Directory Structure

```
my_module/
├── __init__.py              # Python package init — imports subpackages
├── __manifest__.py          # Module metadata (name, version, dependencies, data files)
├── models/
│   ├── __init__.py          # from . import patient, doctor
│   ├── patient.py           # Model definitions
│   └── doctor.py
├── views/
│   ├── patient_views.xml    # Form, tree, search views + actions + menus
│   └── doctor_views.xml
├── security/
│   ├── ir.model.access.csv  # Model-level access control (CRUD per group)
│   └── hospital_security.xml # Groups and record rules
├── data/
│   └── sequence_data.xml    # Default records (sequences, cron, etc.)
├── demo/
│   └── demo_data.xml        # Demo data (loaded if demo=True)
├── report/
│   └── patient_report.xml   # QWeb report templates
├── wizard/
│   ├── __init__.py
│   ├── reschedule_wizard.py
│   └── reschedule_wizard_views.xml
├── controllers/
│   ├── __init__.py
│   └── portal.py            # HTTP routes for portal/website
├── static/
│   ├── src/
│   │   ├── js/              # JavaScript / OWL components
│   │   ├── xml/             # OWL templates
│   │   └── scss/            # Styles
│   └── description/
│       ├── icon.png
│       └── index.html       # Module description in Apps store
└── tests/
    ├── __init__.py
    └── test_patient.py
```

---

## 3.3 The Manifest File (`__manifest__.py`)

```python
{
    'name': 'Hospital Base',
    'version': '19.0.1.0.0',
    'category': 'Healthcare',
    'summary': 'Patient and Doctor management for Dev Hospital',
    'description': """
        Foundation module for the Dev Hospital training project.
        Manages patients, doctors, and departments.
    """,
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
    'auto_install': False,
}
```

### Manifest Keys Explained

| Key | Description |
|-----|-------------|
| `depends` | Modules that must be installed first |
| `data` | XML/CSV files loaded on install and upgrade |
| `demo` | Demo data; loaded only when `with_demo` is enabled |
| `application` | `True` = shows as top-level app in Apps menu |
| `assets` | JS/CSS bundles for frontend (Odoo 15+) |
| `external_dependencies` | Python packages via pip |

**Load order matters:** Security groups must load before `ir.model.access.csv`. Views referencing actions must load after action definitions.

---

## 3.4 Model Basics

### 3.4.1 Defining a Model

```python
from odoo import models, fields, api

class HospitalPatient(models.Model):
    _name = 'hospital.patient'
    _description = 'Hospital Patient'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'name'

    name = fields.Char(string='Patient Name', required=True, tracking=True)
    date_of_birth = fields.Date(string='Date of Birth')
    gender = fields.Selection([
        ('male', 'Male'),
        ('female', 'Female'),
        ('other', 'Other'),
    ], string='Gender')
    blood_group = fields.Selection([
        ('a+', 'A+'), ('a-', 'A-'),
        ('b+', 'B+'), ('b-', 'B-'),
        ('ab+', 'AB+'), ('ab-', 'AB-'),
        ('o+', 'O+'), ('o-', 'O-'),
    ], string='Blood Group')
    phone = fields.Char(string='Phone')
    email = fields.Char(string='Email')
    active = fields.Boolean(default=True)
    doctor_id = fields.Many2one('hospital.doctor', string='Primary Doctor')
    department_id = fields.Many2one('hospital.department', string='Department')
    appointment_ids = fields.One2many(
        'hospital.appointment', 'patient_id', string='Appointments'
    )
    appointment_count = fields.Integer(
        compute='_compute_appointment_count', string='Appointment Count'
    )

    @api.depends('appointment_ids')
    def _compute_appointment_count(self):
        for patient in self:
            patient.appointment_count = len(patient.appointment_ids)
```

### 3.4.2 Model Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Model `_name` | `module_name.model` (dot-separated, lowercase) | `hospital.patient` |
| Model class | PascalCase, no Odoo prefix | `HospitalPatient` |
| Field name | snake_case | `date_of_birth` |
| Module name | snake_case | `dev_hospital_base` |
| XML ID | `module_name.record_id` | `dev_hospital_base.patient_form_view` |

### 3.4.3 Field Types Reference

| Type | Python Type | SQL | Use Case |
|------|-------------|-----|----------|
| `Char` | `str` | `VARCHAR` | Short text, names |
| `Text` | `str` | `TEXT` | Long text, notes |
| `Integer` | `int` | `INTEGER` | Counts, quantities |
| `Float` | `float` | `NUMERIC` | Decimals |
| `Monetary` | `float` | `NUMERIC` | Money (needs `currency_field`) |
| `Boolean` | `bool` | `BOOLEAN` | True/False flags |
| `Date` | `date` | `DATE` | Dates without time |
| `Datetime` | `datetime` | `TIMESTAMP` | Date + time |
| `Selection` | `str` | `VARCHAR` | Fixed choices |
| `Many2one` | `int` (FK) | `INTEGER` | Link to one record |
| `One2many` | — (virtual) | — | Reverse of Many2one |
| `Many2many` | — (relation table) | — | Multiple links |
| `Binary` | `bytes` | `BYTEA` | Files, images |
| `Html` | `str` | `TEXT` | Rich text |
| `Image` | `bytes` | `BYTEA` | Avatar, photo (max 1920) |

---

## 3.5 ORM CRUD Operations

```python
# CREATE
patient = env['hospital.patient'].create({
    'name': 'Alice Johnson',
    'gender': 'female',
    'doctor_id': doctor.id,
})

# READ — search returns recordset
patients = env['hospital.patient'].search([
    ('gender', '=', 'female'),
    ('active', '=', True),
], order='name', limit=10)

# READ — browse by ID
patient = env['hospital.patient'].browse(42)

# UPDATE
patient.write({'phone': '+1-555-0100'})

# DELETE
patient.unlink()

# SEARCH READ — efficient for specific fields
data = env['hospital.patient'].search_read(
    [('active', '=', True)],
    fields=['name', 'gender', 'doctor_id'],
)
```

### Domain Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | equals | `('name', '=', 'John')` |
| `!=` | not equals | `('active', '!=', False)` |
| `>`, `>=`, `<`, `<=` | comparison | `('age', '>', 18)` |
| `like` | SQL LIKE (case-sensitive) | `('name', 'like', 'John%')` |
| `ilike` | case-insensitive LIKE | `('name', 'ilike', 'john')` |
| `in` | in list | `('id', 'in', [1, 2, 3])` |
| `child_of` | hierarchy | `('parent_id', 'child_of', root_id)` |

Combine with `&` (AND), `|` (OR), `!` (NOT):

```python
[
    '&',
        ('gender', '=', 'female'),
        '|',
            ('department_id', '=', dept_id),
            ('doctor_id', '=', doctor_id),
]
```

---

## 3.6 Views (XML)

### 3.6.1 Form View

```xml
<record id="hospital_patient_view_form" model="ir.ui.view">
    <field name="name">hospital.patient.form</field>
    <field name="model">hospital.patient</field>
    <field name="arch" type="xml">
        <form string="Patient">
            <header>
                <field name="active" widget="boolean_toggle"/>
            </header>
            <sheet>
                <div class="oe_title">
                    <h1><field name="name" placeholder="Patient Name"/></h1>
                </div>
                <group>
                    <group>
                        <field name="date_of_birth"/>
                        <field name="gender"/>
                        <field name="blood_group"/>
                    </group>
                    <group>
                        <field name="phone"/>
                        <field name="email"/>
                        <field name="doctor_id"/>
                        <field name="department_id"/>
                    </group>
                </group>
                <notebook>
                    <page string="Appointments" name="appointments">
                        <field name="appointment_ids">
                            <list>
                                <field name="appointment_date"/>
                                <field name="doctor_id"/>
                                <field name="state"/>
                            </list>
                        </field>
                    </page>
                </notebook>
            </sheet>
            <chatter/>
        </form>
    </field>
</record>
```

### 3.6.2 List (Tree) View

```xml
<record id="hospital_patient_view_list" model="ir.ui.view">
    <field name="name">hospital.patient.list</field>
    <field name="model">hospital.patient</field>
    <field name="arch" type="xml">
        <list string="Patients" decoration-muted="not active">
            <field name="name"/>
            <field name="gender"/>
            <field name="doctor_id"/>
            <field name="department_id"/>
            <field name="appointment_count"/>
        </list>
    </field>
</record>
```

### 3.6.3 Search View

```xml
<record id="hospital_patient_view_search" model="ir.ui.view">
    <field name="name">hospital.patient.search</field>
    <field name="model">hospital.patient</field>
    <field name="arch" type="xml">
        <search string="Search Patients">
            <field name="name"/>
            <field name="doctor_id"/>
            <filter string="Female" name="female" domain="[('gender','=','female')]"/>
            <filter string="Archived" name="archived" domain="[('active','=',False)]"/>
            <group>
                <filter string="Department" name="group_department"
                        context="{'group_by': 'department_id'}"/>
                <filter string="Doctor" name="group_doctor"
                        context="{'group_by': 'doctor_id'}"/>
            </group>
        </search>
    </field>
</record>
```

### 3.6.4 Action & Menu

```xml
<record id="action_hospital_patient" model="ir.actions.act_window">
    <field name="name">Patients</field>
    <field name="res_model">hospital.patient</field>
    <field name="view_mode">list,form</field>
    <field name="help" type="html">
        <p class="o_view_nocontent_smiling_face">
            Register your first patient
        </p>
    </field>
</record>

<menuitem id="menu_hospital_root"
          name="Hospital"
          sequence="10"
          web_icon="dev_hospital_base,static/description/icon.png"/>

<menuitem id="menu_hospital_patients"
          name="Patients"
          parent="menu_hospital_root"
          action="action_hospital_patient"
          sequence="10"/>
```

---

## 3.7 Security Basics

### 3.7.1 Access Control List (`ir.model.access.csv`)

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_hospital_patient_user,hospital.patient.user,model_hospital_patient,base.group_user,1,1,1,0
access_hospital_patient_manager,hospital.patient.manager,model_hospital_patient,base.group_system,1,1,1,1
```

### 3.7.2 Security Groups (`security/hospital_security.xml`)

```xml
<record id="group_hospital_user" model="res.groups">
    <field name="name">Hospital User</field>
    <field name="category_id" ref="base.module_category_services"/>
</record>

<record id="group_hospital_manager" model="res.groups">
    <field name="name">Hospital Manager</field>
    <field name="category_id" ref="base.module_category_services"/>
    <field name="implied_ids" eval="[(4, ref('group_hospital_user'))]"/>
</record>
```

---

## 3.8 The Odoo Request Lifecycle

```
Browser Request
      │
      ▼
┌─────────────┐
│  Werkzeug   │  HTTP routing
│  (web layer)│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Controller  │  @http.route (portal/website)
│ or RPC      │  jsonrpc (backend UI)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Registry   │  Loaded models for this database
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Environment │  env['model.name'] → ORM
│  (env/cr)   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ PostgreSQL  │
└─────────────┘
```

---

## 3.9 Environment & Context

```python
# env is available in every model method
self.env.user          # Current res.users record
self.env.company       # Current res.company
self.env.context       # Dict of context keys
self.env.cr            # Database cursor (raw SQL)

# Switch user (sudo — bypass security)
self.env['hospital.patient'].sudo().search([])

# With context
patients = self.env['hospital.patient'].with_context(
    active_test=False
).search([])

# Different company
self.with_company(company_id).env.company
```

---

## 3.10 Common Decorators

| Decorator | Use |
|-----------|-----|
| `@api.model` | Class-level method; `self` is empty recordset |
| `@api.model_create_multi` | Override `create`; receives list of dicts |
| `@api.depends('field')` | Compute field dependencies |
| `@api.onchange('field')` | Form UI onchange (no DB write) |
| `@api.constrains('field')` | Python validation; raises `ValidationError` |
| `@api.returns('model')` | Document return model type |

---

## 3.11 Exercises

1. Create module `dev_hospital_base` with models: `hospital.department`, `hospital.doctor`, `hospital.patient`.
2. Add form, list, and search views for each model.
3. Create security groups: Hospital User, Hospital Manager.
4. Add `ir.model.access.csv` — users can CRUD patients; only managers can delete.
5. Add a menu structure: Hospital → Patients, Doctors, Departments.
6. Use Odoo shell to create 5 patients and search by gender.

---

## 3.12 Checkpoint Questions

1. What is the difference between `_name` and `_inherit`?
2. When does Odoo load files listed in `demo` vs `data`?
3. What is a recordset?
4. Why must security XML load before `ir.model.access.csv`?
5. What is the difference between `@api.onchange` and `@api.constrains`?

---

*Previous: [02 — Installation & PyCharm](./02-INSTALLATION-AND-PYCHARM.md) | Next: [04 — Dev Hospital Part 1](./04-DEV-HOSPITAL-PART1-BASICS.md)*
