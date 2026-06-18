# Odoo Developer Training Program

**Prepared by:** Rizwan  
**Trainer:** Rizwan  
**Repository:** [rizwanch786/odoo_dev_traning](https://github.com/rizwanch786/odoo_dev_traning)  
**Target Platform:** Odoo 19  
**Audience:** Junior → Senior Full-Stack Odoo Developers  
**Version:** 1.0.0  
**Date:** June 08, 2026  

---

## Program Overview

This training program takes a developer from zero Odoo experience to senior full-stack competency. It combines theory, hands-on exercises, and a progressive **Dev Hospital** example project that builds real-world Odoo development skills step by step.

### What You Will Learn

| Skill Area | Outcome |
|------------|---------|
| Installation & IDE | Run Odoo locally, configure PyCharm, debug Python/JS |
| Module Development | Build custom modules from scratch following Odoo conventions |
| Odoo Core | Master ORM, security, workflows, inheritance, and the registry |
| Reports | QWeb PDF reports, XLS exports, paper formats |
| Portal | External user access, controllers, QWeb templates, record rules |
| Dashboard / JS / OWL | Backend views, custom widgets, OWL components, dashboards |
| Deployment | Odoo.sh projects, Git branches, staging → production workflow |

---

## Document Index

| # | Topic | File | Level | Est. Hours |
|---|-------|------|-------|------------|
| 1 | Learning Path & Skill Matrix | [01-LEARNING-PATH.md](./01-LEARNING-PATH.md) | All | 2 |
| 2 | Installation & PyCharm Setup | [02-INSTALLATION-AND-PYCHARM.md](./02-INSTALLATION-AND-PYCHARM.md) | Junior | 8 |
| 3 | Odoo Fundamentals & Module Structure | [03-ODOO-FUNDAMENTALS.md](./03-ODOO-FUNDAMENTALS.md) | Junior | 12 |
| 4 | Dev Hospital Tutorial — Part 1 (Basics) | [04-DEV-HOSPITAL-PART1-BASICS.md](./04-DEV-HOSPITAL-PART1-BASICS.md) | Junior | 16 |
| 5 | Dev Hospital Tutorial — Part 2 (Intermediate) | [05-DEV-HOSPITAL-PART2-INTERMEDIATE.md](./05-DEV-HOSPITAL-PART2-INTERMEDIATE.md) | Mid | 20 |
| 6 | Dev Hospital Tutorial — Part 3 (Advanced) | [06-DEV-HOSPITAL-PART3-ADVANCED.md](./06-DEV-HOSPITAL-PART3-ADVANCED.md) | Mid–Senior | 24 |
| 7 | Odoo Core Framework Deep Dive | [07-ODOO-CORE-FRAMEWORK.md](./07-ODOO-CORE-FRAMEWORK.md) | Mid–Senior | 20 |
| 8 | Reports Development | [08-REPORTS-DEVELOPMENT.md](./08-REPORTS-DEVELOPMENT.md) | Mid | 12 |
| 9 | Portal Development | [09-PORTAL-DEVELOPMENT.md](./09-PORTAL-DEVELOPMENT.md) | Mid | 16 |
| 10 | Dashboard, JavaScript & OWL | [10-DASHBOARD-JS-OWL.md](./10-DASHBOARD-JS-OWL.md) | Mid–Senior | 20 |
| 11 | Odoo.sh Deployment & CI/CD | [11-ODOO-SH-DEPLOYMENT.md](./11-ODOO-SH-DEPLOYMENT.md) | Senior | 10 |
| 12 | Workflow Diagrams & Architecture | [12-WORKFLOW-DIAGRAMS.md](./12-WORKFLOW-DIAGRAMS.md) | All | 4 |
| 13 | Senior Developer Skills & Assessment | [13-SENIOR-ASSESSMENT.md](./13-SENIOR-ASSESSMENT.md) | Senior | 8 |

**Total Estimated Training:** ~172 hours (≈ 4–5 months at 10 hrs/week)

---

## Recommended Learning Order

```
Phase 1 — Foundation (Weeks 1–3)
├── 01 Learning Path
├── 02 Installation & PyCharm
└── 03 Odoo Fundamentals

Phase 2 — Hands-On Project (Weeks 4–9)
├── 04 Dev Hospital Part 1
├── 05 Dev Hospital Part 2
└── 06 Dev Hospital Part 3

Phase 3 — Specialization (Weeks 10–14)
├── 07 Odoo Core Framework
├── 08 Reports
├── 09 Portal Development
└── 10 Dashboard / JS / OWL

Phase 4 — Production Readiness (Weeks 15–17)
├── 11 Odoo.sh Deployment
├── 12 Workflow Diagrams
└── 13 Senior Assessment
```

---

## Dev Hospital Project Modules

The tutorial builds these modules progressively:

```
dev_hospital_base/          ← Patients, Doctors, Departments
dev_hospital_appointment/   ← Scheduling, calendar views
dev_hospital_prescription/  ← Prescriptions, medicines
dev_hospital_billing/       ← Invoicing integration
dev_hospital_portal/        ← Patient portal access
dev_hospital_dashboard/     ← KPI dashboard with OWL
```

Place all tutorial modules under:

```
odoo_dev_training/
```

---

## Quick Reference — Local Dev Setup

```
/home/rizwan/odoo/odoo19.0/
├── odoo/                  ← Odoo core source
├── addons/                ← Community addons
├── enterprise_v19/        ← Enterprise addons (if licensed, optional)
├── odoo_dev_training/     ← This training repo (custom modules + docs)
│   ├── docs/              ← Training documentation
│   ├── dev_hospital_base/
│   ├── dev_hospital_appointment/
│   └── ...                ← Other Dev Hospital modules
├── odoo-bin               ← Odoo launcher
└── odoo19.conf            ← Configuration file
```

---

## Prerequisites for Trainees

| Requirement | Details |
|-------------|---------|
| Python | 3.10 – 3.12 (3.12 recommended for Odoo 19) |
| PostgreSQL | 14+ (16 recommended) |
| Git | Basic branching, commits, pull requests |
| Linux/macOS | Ubuntu 22.04/24.04 preferred; WSL2 acceptable on Windows |
| IDE | PyCharm Professional (recommended) or VS Code |
| HTML/CSS/JS | Basic web development knowledge |
| SQL | Basic SELECT/JOIN queries helpful but not required |

---

## Trainer Notes

- Each document ends with **Exercises** and **Checkpoint Questions**.
- Part 1–3 of Dev Hospital must be completed sequentially.
- Documents 07–10 can be studied in parallel after Part 2 is complete.
- Senior assessment (Doc 13) should be proctored by a lead developer.
- Explore other open-source Odoo modules on GitHub as real-world examples after completing Part 2.

---

*Prepared by Rizwan — update this index when adding new training modules.*
