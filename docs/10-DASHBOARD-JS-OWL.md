# 10. Dashboard, JavaScript & OWL Development

## 10.1 Overview

Odoo 19 frontend is built on **OWL (Odoo Web Library)** — a React-like framework. This document covers:

- Asset bundles and module JS structure
- OWL components
- Patching existing components
- Custom form widgets
- Dashboard / KPI views
- RPC from JavaScript to Python

---

## 10.2 Frontend Architecture

```
Browser loads /web
        │
        ▼
┌──────────────────┐
│  Asset Bundles   │  web.assets_backend, web.assets_frontend
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  OWL Components  │  Form, List, Kanban controllers
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  ORM Service     │  rpc('/web/dataset/call_kw', ...)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Python Models   │
└──────────────────┘
```

---

## 10.3 Asset Registration

**File:** `__manifest__.py`

```python
{
    'name': 'Dev Hospital — Dashboard',
    'depends': ['dev_hospital_appointment', 'web'],
    'data': [
        'views/dashboard_views.xml',
        'views/menu.xml',
    ],
    'assets': {
        'web.assets_backend': [
            'dev_hospital_dashboard/static/src/scss/dashboard.scss',
            'dev_hospital_dashboard/static/src/js/hospital_dashboard.js',
            'dev_hospital_dashboard/static/src/xml/hospital_dashboard.xml',
        ],
    },
}
```

---

## 10.4 Python — Dashboard Data Endpoint

**File:** `models/dashboard.py`

```python
from odoo import api, models
from datetime import datetime, timedelta

class HospitalDashboard(models.Model):
    _name = 'hospital.dashboard'
    _description = 'Hospital Dashboard'

    @api.model
    def get_dashboard_data(self):
        """Return KPI data for the dashboard OWL component."""
        today = datetime.today().replace(hour=0, minute=0, second=0)
        tomorrow = today + timedelta(days=1)

        Appointment = self.env['hospital.appointment']
        Patient = self.env['hospital.patient']

        return {
            'total_patients': Patient.search_count([('active', '=', True)]),
            'today_appointments': Appointment.search_count([
                ('appointment_date', '>=', today),
                ('appointment_date', '<', tomorrow),
                ('state', 'not in', ['cancelled']),
            ]),
            'pending_appointments': Appointment.search_count([
                ('state', 'in', ['draft', 'confirmed']),
            ]),
            'completed_today': Appointment.search_count([
                ('appointment_date', '>=', today),
                ('appointment_date', '<', tomorrow),
                ('state', '=', 'done'),
            ]),
            'recent_appointments': Appointment.search_read(
                [('appointment_date', '>=', today - timedelta(days=7))],
                fields=['name', 'patient_id', 'doctor_id', 'appointment_date', 'state'],
                order='appointment_date desc',
                limit=10,
            ),
            'appointments_by_department': self._get_appointments_by_department(),
        }

    def _get_appointments_by_department(self):
        query = """
            SELECT d.name, COUNT(a.id) as count
            FROM hospital_appointment a
            JOIN hospital_doctor doc ON a.doctor_id = doc.id
            JOIN hospital_department d ON doc.department_id = d.id
            WHERE a.state NOT IN ('cancelled', 'done')
            GROUP BY d.name
            ORDER BY count DESC
        """
        self.env.cr.execute(query)
        return [{'department': row[0], 'count': row[1]} for row in self.env.cr.fetchall()]
```

---

## 10.5 OWL Dashboard Component

**File:** `static/src/js/hospital_dashboard.js`

```javascript
/** @odoo-module **/

import { Component, onWillStart, useState } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { useService } from "@web/core/utils/hooks";
import { standardActionServiceProps } from "@web/webclient/actions/action_service";

export class HospitalDashboard extends Component {
    static template = "dev_hospital_dashboard.HospitalDashboard";
    static props = { ...standardActionServiceProps };

    setup() {
        this.orm = useService("orm");
        this.state = useState({
            data: null,
            loading: true,
        });

        onWillStart(async () => {
            this.state.data = await this.orm.call(
                "hospital.dashboard",
                "get_dashboard_data",
                []
            );
            this.state.loading = false;
        });
    }

    get completionRate() {
        if (!this.state.data) return 0;
        const total = this.state.data.today_appointments;
        if (!total) return 0;
        return Math.round((this.state.data.completed_today / total) * 100);
    }
}

registry.category("actions").add("hospital_dashboard", HospitalDashboard);
```

**File:** `static/src/xml/hospital_dashboard.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">

    <t t-name="dev_hospital_dashboard.HospitalDashboard">
        <div class="o_hospital_dashboard p-4">
            <h2 class="mb-4">Hospital Dashboard</h2>

            <t t-if="state.loading">
                <div class="text-center p-5">
                    <i class="fa fa-spinner fa-spin fa-2x"/>
                    <p>Loading dashboard...</p>
                </div>
            </t>

            <t t-else="">
                <!-- KPI Cards -->
                <div class="row g-3 mb-4">
                    <div class="col-md-3">
                        <div class="card text-center p-3 border-primary">
                            <h3 class="text-primary" t-esc="state.data.total_patients"/>
                            <p class="text-muted mb-0">Total Patients</p>
                        </div>
                    </div>
                    <div class="col-md-3">
                        <div class="card text-center p-3 border-success">
                            <h3 class="text-success" t-esc="state.data.today_appointments"/>
                            <p class="text-muted mb-0">Today's Appointments</p>
                        </div>
                    </div>
                    <div class="col-md-3">
                        <div class="card text-center p-3 border-warning">
                            <h3 class="text-warning" t-esc="state.data.pending_appointments"/>
                            <p class="text-muted mb-0">Pending</p>
                        </div>
                    </div>
                    <div class="col-md-3">
                        <div class="card text-center p-3 border-info">
                            <h3 class="text-info"><t t-esc="completionRate"/>%</h3>
                            <p class="text-muted mb-0">Completion Rate</p>
                        </div>
                    </div>
                </div>

                <!-- Recent Appointments Table -->
                <div class="card">
                    <div class="card-header">
                        <h5 class="mb-0">Recent Appointments</h5>
                    </div>
                    <div class="card-body p-0">
                        <table class="table table-hover mb-0">
                            <thead>
                                <tr>
                                    <th>Reference</th>
                                    <th>Patient</th>
                                    <th>Doctor</th>
                                    <th>Date</th>
                                    <th>Status</th>
                                </tr>
                            </thead>
                            <tbody>
                                <t t-foreach="state.data.recent_appointments" t-as="appt" t-key="appt.id">
                                    <tr>
                                        <td t-esc="appt.name"/>
                                        <td t-esc="appt.patient_id[1]"/>
                                        <td t-esc="appt.doctor_id[1]"/>
                                        <td t-esc="appt.appointment_date"/>
                                        <td>
                                            <span class="badge bg-secondary" t-esc="appt.state"/>
                                        </td>
                                    </tr>
                                </t>
                            </tbody>
                        </table>
                    </div>
                </div>
            </t>
        </div>
    </t>

</templates>
```

---

## 10.6 Client Action (Menu Entry)

**File:** `views/dashboard_views.xml`

```xml
<record id="action_hospital_dashboard" model="ir.actions.client">
    <field name="name">Hospital Dashboard</field>
    <field name="tag">hospital_dashboard</field>
</record>

<menuitem id="menu_hospital_dashboard"
          name="Dashboard"
          parent="dev_hospital_base.menu_hospital_root"
          action="action_hospital_dashboard"
          sequence="1"/>
```

---

## 10.7 Custom Form Widget

**File:** `static/src/js/age_widget.js`

```javascript
/** @odoo-module **/

import { registry } from "@web/core/registry";
import { standardFieldProps } from "@web/views/fields/standard_field_props";
import { Component } from "@odoo/owl";

export class AgeBadgeWidget extends Component {
    static template = "dev_hospital_dashboard.AgeBadgeWidget";
    static props = { ...standardFieldProps };

    get ageClass() {
        const age = this.props.record.data[this.props.name];
        if (age >= 65) return "badge bg-warning text-dark";
        if (age >= 18) return "badge bg-success";
        return "badge bg-info";
    }

    get ageLabel() {
        const age = this.props.record.data[this.props.name];
        if (age >= 65) return `Senior (${age})`;
        return `${age} years`;
    }
}

registry.category("fields").add("age_badge", {
    component: AgeBadgeWidget,
});
```

Use in form view:

```xml
<field name="age" widget="age_badge"/>
```

---

## 10.8 Patching Existing Components

```javascript
/** @odoo-module **/

import { ListController } from "@web/views/list/list_controller";
import { patch } from "@web/core/utils/patch";

patch(ListController.prototype, {
    async onClickCreate() {
        if (this.props.resModel === "hospital.appointment") {
            console.log("Creating new appointment from patched list controller");
        }
        return super.onClickCreate(...arguments);
    },
});
```

---

## 10.9 SCSS Styling

**File:** `static/src/scss/dashboard.scss`

```scss
.o_hospital_dashboard {
    .card {
        transition: transform 0.2s;
        &:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
    }
}
```

---

## 10.10 Debugging JavaScript

1. Open browser DevTools (F12) → Console
2. Enable assets debug mode: add `?debug=assets` to URL
3. Set breakpoints in Sources tab on your `.js` files
4. Use `console.log` sparingly; prefer OWL devtools

```bash
# Regenerate assets after JS changes
./odoo-bin -c odoo19.conf -d dev_hospital -u dev_hospital_dashboard --stop-after-init

# Or use dev_mode = reload in config and hard-refresh browser (Ctrl+Shift+R)
```

---

## 10.11 RPC Patterns

```javascript
// Call model method
const data = await this.orm.call("hospital.dashboard", "get_dashboard_data", []);

// Search read
const patients = await this.orm.searchRead(
    "hospital.patient",
    [["active", "=", true]],
    ["name", "age", "doctor_id"],
    { limit: 10 }
);

// Create record
const id = await this.orm.create("hospital.patient", { name: "Test Patient" });

// Write
await this.orm.write("hospital.patient", [id], { phone: "555-0100" });
```

---

## 10.12 Exercises

1. Build the Hospital Dashboard with 4 KPI cards and recent appointments table.
2. Create a custom `age_badge` widget for the patient form.
3. Add a department breakdown chart (use Chart.js or simple HTML bars).
4. Patch the appointment list controller to log create events.
5. Add a refresh button to the dashboard that re-fetches data.
6. Write SCSS hover effects on KPI cards.

---

## 10.13 Checkpoint Questions

1. What is the difference between `web.assets_backend` and `web.assets_frontend`?
2. How do you register a new client action in OWL?
3. What does `/** @odoo-module **/` do?
4. How do you call a Python method from JavaScript?
5. When do you need `-u module_name` vs browser hard-refresh for JS changes?

---

*Previous: [09 — Portal Development](./09-PORTAL-DEVELOPMENT.md) | Next: [11 — Odoo.sh Deployment](./11-ODOO-SH-DEPLOYMENT.md)*
