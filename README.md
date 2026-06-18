# Odoo Developer Training

**Prepared by:** Rizwan  
**Repository:** [github.com/rizwanch786/odoo_dev_traning](https://github.com/rizwanch786/odoo_dev_traning)  
**Target Platform:** Odoo 19  

---

## About

Complete Odoo developer training program — from junior to senior full-stack. Includes hands-on **Dev Hospital** tutorial modules covering installation, ORM, reports, portal, OWL/JS dashboards, and Odoo.sh deployment.

## Documentation

Start here: **[docs/00-INDEX.md](docs/00-INDEX.md)**

| # | Topic |
|---|-------|
| 01 | [Learning Path & Skill Matrix](docs/01-LEARNING-PATH.md) |
| 02 | [Installation & PyCharm Setup](docs/02-INSTALLATION-AND-PYCHARM.md) |
| 03 | [Odoo Fundamentals](docs/03-ODOO-FUNDAMENTALS.md) |
| 04–06 | [Dev Hospital Tutorial (Parts 1–3)](docs/04-DEV-HOSPITAL-PART1-BASICS.md) |
| 07 | [Odoo Core Framework](docs/07-ODOO-CORE-FRAMEWORK.md) |
| 08 | [Reports Development](docs/08-REPORTS-DEVELOPMENT.md) |
| 09 | [Portal Development](docs/09-PORTAL-DEVELOPMENT.md) |
| 10 | [Dashboard, JS & OWL](docs/10-DASHBOARD-JS-OWL.md) |
| 11 | [Odoo.sh Deployment](docs/11-ODOO-SH-DEPLOYMENT.md) |
| 12 | [Workflow Diagrams](docs/12-WORKFLOW-DIAGRAMS.md) |
| 13 | [Senior Assessment](docs/13-SENIOR-ASSESSMENT.md) |

## Local Setup

Add to your `odoo.conf`:

```ini
addons_path = /home/rizwan/odoo/odoo19.0/addons,\
/home/rizwan/odoo/odoo19.0/odoo_dev_training
```

Clone this repo into your Odoo directory:

```bash
cd /home/rizwan/odoo/odoo19.0
git clone https://github.com/rizwanch786/odoo_dev_traning.git odoo_dev_training
```

## Training Modules (Dev Hospital)

Build these modules as you follow the tutorial:

```
odoo_dev_training/
├── dev_hospital_base/
├── dev_hospital_appointment/
├── dev_hospital_prescription/
├── dev_hospital_billing/
├── dev_hospital_portal/
└── dev_hospital_dashboard/
```

---

*Prepared by Rizwan — Odoo 19 Full-Stack Developer Training*
