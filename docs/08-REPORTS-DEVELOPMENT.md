# 08. Reports Development

## 8.1 Overview

Odoo reports are built with **QWeb** — an XML templating engine that renders to HTML and converts to PDF via `wkhtmltopdf`. This document covers:

- QWeb PDF reports
- Paper formats
- Report actions
- Custom SQL reports (advanced)
- XLS/XLSX export

---

## 8.2 Report Architecture

```
User clicks "Print"
        │
        ▼
┌──────────────────┐
│ ir.actions.report│  report_action() → report type, model, template
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  QWeb Template   │  Renders HTML with record data
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   wkhtmltopdf    │  HTML → PDF (for qweb-pdf reports)
└────────┬─────────┘
         │
         ▼
    PDF Download
```

---

## 8.3 Basic PDF Report — Patient Card

### 8.3.1 Report Action

**File:** `report/patient_report.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <record id="action_report_patient_card" model="ir.actions.report">
        <field name="name">Patient Card</field>
        <field name="model">hospital.patient</field>
        <field name="report_type">qweb-pdf</field>
        <field name="report_name">dev_hospital_base.report_patient_card</field>
        <field name="report_file">dev_hospital_base.report_patient_card</field>
        <field name="binding_model_id" ref="model_hospital_patient"/>
        <field name="binding_type">report</field>
        <field name="print_report_name">'Patient Card - %s' % (object.name)</field>
    </record>
</odoo>
```

Add to `__manifest__.py` data list:

```python
'data': [
    ...
    'report/patient_report.xml',
    'report/patient_card_template.xml',
],
```

### 8.3.2 QWeb Template

**File:** `report/patient_card_template.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <template id="report_patient_card">
        <t t-call="web.html_container">
            <t t-foreach="docs" t-as="patient">
                <t t-call="web.external_layout">
                    <div class="page">
                        <h2>Patient Card</h2>
                        <div class="row mt-4">
                            <div class="col-3">
                                <img t-if="patient.image"
                                     t-att-src="image_data_uri(patient.image)"
                                     style="max-height: 120px;"/>
                            </div>
                            <div class="col-9">
                                <table class="table table-sm">
                                    <tr>
                                        <td><strong>Patient ID</strong></td>
                                        <td><span t-field="patient.reference"/></td>
                                    </tr>
                                    <tr>
                                        <td><strong>Name</strong></td>
                                        <td><span t-field="patient.name"/></td>
                                    </tr>
                                    <tr>
                                        <td><strong>Date of Birth</strong></td>
                                        <td><span t-field="patient.date_of_birth"/></td>
                                    </tr>
                                    <tr>
                                        <td><strong>Age</strong></td>
                                        <td><span t-field="patient.age"/></td>
                                    </tr>
                                    <tr>
                                        <td><strong>Blood Group</strong></td>
                                        <td><span t-field="patient.blood_group"/></td>
                                    </tr>
                                    <tr>
                                        <td><strong>Doctor</strong></td>
                                        <td><span t-field="patient.doctor_id"/></td>
                                    </tr>
                                    <tr>
                                        <td><strong>Department</strong></td>
                                        <td><span t-field="patient.department_id"/></td>
                                    </tr>
                                </table>
                            </div>
                        </div>
                    </div>
                </t>
            </t>
        </t>
    </template>
</odoo>
```

---

## 8.4 QWeb Syntax Reference

### Variables & Loops

```xml
<t t-set="total" t-value="0"/>
<t t-foreach="patient.appointment_ids" t-as="appt">
    <t t-set="total" t-value="total + appt.consultation_fee"/>
    <span t-esc="appt.name"/> — <span t-esc="appt.appointment_date"/>
</t>
<p>Total: <t t-esc="total"/></p>
```

### Conditionals

```xml
<t t-if="patient.state == 'confirmed'">
    <span class="badge bg-success">Active Patient</span>
</t>
<t t-elif="patient.state == 'discharged'">
    <span class="badge bg-secondary">Discharged</span>
</t>
<t t-else="">
    <span class="badge bg-warning">Draft</span>
</t>
```

### Field Rendering

```xml
<!-- Formatted field (respects user language & format) -->
<span t-field="patient.date_of_birth"/>

<!-- Raw value -->
<span t-esc="patient.name"/>

<!-- Widget -->
<span t-field="patient.notes" t-options="{'widget': 'html'}"/>
```

### Sub-Templates

```xml
<t t-call="dev_hospital_base.patient_header">
    <t t-set="patient" t-value="patient"/>
</t>
```

---

## 8.5 Appointment Report with Lines

```xml
<template id="report_appointment_detail">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="appt">
            <t t-call="web.external_layout">
                <div class="page">
                    <h2>Appointment Report</h2>
                    <p><strong>Reference:</strong> <span t-field="appt.name"/></p>
                    <p><strong>Patient:</strong> <span t-field="appt.patient_id"/></p>
                    <p><strong>Doctor:</strong> <span t-field="appt.doctor_id"/></p>
                    <p><strong>Date:</strong> <span t-field="appt.appointment_date"/></p>
                    <p><strong>Status:</strong> <span t-field="appt.state"/></p>

                    <t t-if="appt.prescription_ids">
                        <h4>Prescriptions</h4>
                        <table class="table table-bordered">
                            <thead>
                                <tr>
                                    <th>Medicine</th>
                                    <th>Dosage</th>
                                    <th>Qty</th>
                                    <th>Subtotal</th>
                                </tr>
                            </thead>
                            <tbody>
                                <t t-foreach="appt.prescription_ids" t-as="rx">
                                    <t t-foreach="rx.line_ids" t-as="line">
                                        <tr>
                                            <td><span t-field="line.medicine_id"/></td>
                                            <td><span t-field="line.dosage"/></td>
                                            <td><span t-field="line.quantity"/></td>
                                            <td><span t-field="line.subtotal"/></td>
                                        </tr>
                                    </t>
                                </t>
                            </tbody>
                        </table>
                    </t>
                </div>
            </t>
        </t>
    </t>
</template>
```

---

## 8.6 Paper Format

```xml
<record id="paperformat_patient_card" model="report.paperformat">
    <field name="name">Patient Card A5</field>
    <field name="format">A5</field>
    <field name="orientation">Portrait</field>
    <field name="margin_top">15</field>
    <field name="margin_bottom">15</field>
    <field name="margin_left">10</field>
    <field name="margin_right">10</field>
    <field name="header_line" eval="False"/>
    <field name="dpi">90</field>
</record>

<!-- Link to report -->
<field name="paperformat_id" ref="paperformat_patient_card"/>
```

---

## 8.7 Custom Report with Python

For complex data preparation:

```python
# report/patient_report.py
from odoo import api, models

class PatientReport(models.AbstractModel):
    _name = 'report.dev_hospital_base.report_patient_card'
    _description = 'Patient Card Report'

    @api.model
    def _get_report_values(self, docids, data=None):
        patients = self.env['hospital.patient'].browse(docids)
        return {
            'doc_ids': docids,
            'doc_model': 'hospital.patient',
            'docs': patients,
            'extra_data': {
                p.id: {
                    'appointment_count': len(p.appointment_ids),
                    'last_visit': p.appointment_ids[:1].appointment_date if p.appointment_ids else None,
                }
                for p in patients
            },
        }
```

Access in template:

```xml
<span t-esc="extra_data[patient.id]['appointment_count']"/>
```

---

## 8.8 Print Button on Form View

```xml
<header>
    <button name="%(action_report_patient_card)d" string="Print Card"
            type="action" class="btn-secondary"/>
</header>
```

Or via Python:

```python
def action_print_card(self):
    return self.env.ref('dev_hospital_base.action_report_patient_card').report_action(self)
```

---

## 8.9 XLS Export (Controller)

```python
# controllers/export.py
import io
import xlsxwriter
from odoo import http
from odoo.http import request

class HospitalExport(http.Controller):

    @http.route('/hospital/export/patients', type='http', auth='user')
    def export_patients_xls(self, **kwargs):
        patients = request.env['hospital.patient'].search([])

        output = io.BytesIO()
        workbook = xlsxwriter.Workbook(output)
        sheet = workbook.add_worksheet('Patients')

        headers = ['Reference', 'Name', 'Gender', 'Age', 'Doctor', 'Department']
        for col, header in enumerate(headers):
            sheet.write(0, col, header)

        for row, patient in enumerate(patients, start=1):
            sheet.write(row, 0, patient.reference or '')
            sheet.write(row, 1, patient.name)
            sheet.write(row, 2, patient.gender or '')
            sheet.write(row, 3, patient.age)
            sheet.write(row, 4, patient.doctor_id.name or '')
            sheet.write(row, 5, patient.department_id.name or '')

        workbook.close()
        output.seek(0)

        return request.make_response(
            output.read(),
            headers=[
                ('Content-Type', 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'),
                ('Content-Disposition', 'attachment; filename=patients.xlsx'),
            ],
        )
```

---

## 8.10 Common Issues

| Issue | Solution |
|-------|----------|
| PDF blank page | Check `web.html_container` and `web.external_layout` wrappers |
| CSS not applied | Use Bootstrap classes; inline styles for PDF |
| Image not showing | Use `image_data_uri()` helper for binary fields |
| Report not in Print menu | Set `binding_model_id` and `binding_type` |
| Wrong paper size | Configure `report.paperformat` record |
| Template not found | Upgrade module; check `report_name` matches template id |

---

## 8.11 Exercises

1. Create a Patient Card PDF report with photo and details.
2. Create an Appointment Detail report listing prescriptions.
3. Add custom A5 paper format.
4. Implement `_get_report_values` to pass appointment statistics.
5. Add an XLS export endpoint for all patients.
6. Add a "Print Card" button on the patient form header.

---

## 8.12 Checkpoint Questions

1. What is the difference between `t-esc` and `t-field`?
2. What does `binding_model_id` do on `ir.actions.report`?
3. Why do we wrap templates in `web.html_container`?
4. When would you use a custom Python report class vs pure QWeb?
5. What tool converts HTML to PDF in Odoo?

---

*Previous: [07 — Odoo Core Framework](./07-ODOO-CORE-FRAMEWORK.md) | Next: [09 — Portal Development](./09-PORTAL-DEVELOPMENT.md)*
