# 01. Learning Path & Skill Matrix

## 1.1 Program Goals

By the end of this program, a trainee will be able to:

1. Install, configure, and debug Odoo 19 on a local development machine
2. Scaffold, develop, test, and deploy custom Odoo modules
3. Understand and extend Odoo's core ORM, security, and view inheritance
4. Build QWeb reports, portal pages, and OWL-based dashboards
5. Manage Odoo.sh projects with Git-based deployment workflows
6. Review junior code, estimate tasks, and architect multi-module solutions

---

## 1.2 Skill Levels

### Level 1 — Junior Developer (0–3 months)

**Can do:**
- Set up local Odoo environment with PyCharm
- Create a basic module with models, views, menus, and security
- Use ORM CRUD operations (`create`, `search`, `write`, `unlink`)
- Define simple fields, constraints, and `onchange` methods
- Read and understand existing module code

**Cannot yet:**
- Design multi-module architectures independently
- Write complex computed fields with proper dependencies
- Debug JavaScript/OWL frontend issues
- Deploy to Odoo.sh without supervision

### Level 2 — Mid-Level Developer (3–8 months)

**Can do:**
- Build complete business modules with workflows and wizards
- Implement security groups, record rules, and access rights
- Create QWeb PDF reports and portal controllers
- Extend existing Odoo modules using `_inherit`
- Write unit tests with `TransactionCase`
- Use Git branches and submit pull requests

**Cannot yet:**
- Lead architecture decisions for enterprise projects
- Optimize performance for large datasets
- Customize OWL components and registry patches independently

### Level 3 — Senior Developer (8–18 months)

**Can do:**
- Architect multi-module solutions with clean dependency graphs
- Build custom OWL components, dashboards, and JS patches
- Profile and optimize ORM queries, SQL, and cron jobs
- Manage Odoo.sh staging/production pipelines
- Mentor juniors and conduct code reviews
- Integrate third-party APIs (payment gateways, shipping, etc.)

---

## 1.3 Skill Matrix

| Skill | Junior | Mid | Senior | Training Doc |
|-------|:------:|:---:|:------:|--------------|
| Linux & PostgreSQL basics | ✓ | ✓ | ✓ | 02 |
| Python OOP & decorators | ✓ | ✓ | ✓ | 03 |
| Odoo module scaffolding | ✓ | ✓ | ✓ | 03, 04 |
| ORM — fields & relations | ✓ | ✓ | ✓ | 03, 04, 07 |
| Views — form, tree, kanban | ✓ | ✓ | ✓ | 04, 05 |
| Security — ACL & rules | ✓ | ✓ | ✓ | 05, 07 |
| Workflows & state machines | | ✓ | ✓ | 05, 06 |
| Wizards (TransientModel) | | ✓ | ✓ | 05 |
| `_inherit` & mixins | | ✓ | ✓ | 06, 07 |
| Computed & related fields | | ✓ | ✓ | 06, 07 |
| QWeb Reports | | ✓ | ✓ | 08 |
| Portal controllers | | ✓ | ✓ | 09 |
| JavaScript / OWL | | ✓ | ✓ | 10 |
| Custom dashboards | | | ✓ | 10 |
| Odoo.sh deployment | | | ✓ | 11 |
| Performance tuning | | | ✓ | 07, 13 |
| API integrations | | | ✓ | 13 |

---

## 1.4 Weekly Study Plan (17 Weeks)

| Week | Focus | Documents | Deliverable |
|------|-------|-----------|-------------|
| 1 | Environment setup | 02 | Running Odoo + PyCharm debug session |
| 2 | Module basics | 03 | Hello-world module installed |
| 3 | ORM fundamentals | 03, 04 (start) | Patient & Doctor models |
| 4 | Views & menus | 04 | Full CRUD UI for hospital base |
| 5 | Relations & domains | 04, 05 (start) | Appointments with calendar |
| 6 | Security & workflows | 05 | Role-based access, appointment states |
| 7 | Wizards & actions | 05 | Reschedule wizard, server actions |
| 8 | Inheritance patterns | 06 (start) | Extend `res.partner` for patients |
| 9 | Billing integration | 06 | Invoice from appointment |
| 10 | Odoo Core deep dive | 07 | Explain registry, env, crons |
| 11 | Reports | 08 | Patient card PDF, appointment list |
| 12 | Portal | 09 | Patient login, view appointments |
| 13 | JS & OWL basics | 10 | Custom widget on form view |
| 14 | Dashboard | 10 | Hospital KPI dashboard |
| 15 | Odoo.sh setup | 11, 12 | Project on Odoo.sh with staging DB |
| 16 | Deployment practice | 11 | Push module, test on staging |
| 17 | Senior assessment | 13 | Complete capstone + review |

---

## 1.5 Dev Hospital Capstone Project

The capstone ties all skills together. By Week 17, the trainee delivers:

```
dev_hospital/                     (Git repository)
├── dev_hospital_base/
├── dev_hospital_appointment/
├── dev_hospital_prescription/
├── dev_hospital_billing/
├── dev_hospital_portal/
├── dev_hospital_dashboard/
├── README.md
└── .github/                        (optional CI)
```

### Capstone Acceptance Criteria

- [ ] All 6 modules install without errors on Odoo 19
- [ ] Patient can log into portal and see their appointments
- [ ] Doctor can create prescription linked to appointment
- [ ] Appointment confirmation generates a draft invoice
- [ ] PDF report prints patient summary with prescriptions
- [ ] Dashboard shows today's appointments, revenue, patient count
- [ ] Code deployed to Odoo.sh staging branch
- [ ] Security: patients see only their own records
- [ ] At least 5 unit tests pass
- [ ] Code review approved by senior developer

---

## 1.6 Tools & Accounts Checklist

Before starting Week 1, ensure each trainee has:

- [ ] Ubuntu 22.04/24.04 VM or local machine
- [ ] PyCharm Professional license (or trial)
- [ ] GitHub account (fork or clone the training repo)
- [ ] Odoo.sh access (trainer creates project)
- [ ] Odoo 19 Enterprise license (for enterprise module training)
- [ ] Clone repo: https://github.com/rizwanch786/odoo_dev_traning

---

## 1.7 Checkpoint Questions — Level 1

Answer these before moving to Part 2 of Dev Hospital:

1. What is the difference between `odoo-bin` and `odoo` command?
2. What does `addons_path` in `odoo.conf` control?
3. Name the 5 mandatory files/folders in a new Odoo module.
4. What is `_name` in a model class? What happens if you omit it?
5. How do you upgrade a module after changing Python code vs. XML views?
6. What is the purpose of `ir.model.access.csv`?
7. How do you set a breakpoint in PyCharm and debug an `onchange` method?

---

*Next: [02 — Installation & PyCharm Setup](./02-INSTALLATION-AND-PYCHARM.md)*
