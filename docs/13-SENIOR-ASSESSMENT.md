# 13. Senior Developer Skills & Assessment

## 13.1 Senior Developer Expectations

A senior Odoo developer is expected to:

- Architect multi-module solutions with clean dependencies
- Lead code reviews and enforce team standards
- Debug complex issues across Python, XML, JS, and PostgreSQL
- Estimate project effort and break down epics into tasks
- Deploy and manage production Odoo.sh environments
- Communicate technical decisions to clients and project managers
- Mentor junior and mid-level developers

---

## 13.2 Advanced Topics Checklist

### Architecture & Design

- [ ] Design module dependency graphs before coding
- [ ] Choose correct inheritance pattern (classical, prototype, delegation)
- [ ] Apply SOLID principles within Odoo constraints
- [ ] Plan database schema with proper indexes and constraints
- [ ] Design portal/security architecture for external users
- [ ] Document APIs and module interfaces

### Performance

- [ ] Profile slow queries with SQL logging
- [ ] Use `search_read`, `read_group`, `mapped()` efficiently
- [ ] Avoid N+1 queries in loops
- [ ] Use `store=True` on computed fields used in domains
- [ ] Optimize report generation for large datasets
- [ ] Configure workers and memory limits for production

### Integration

- [ ] Build REST/JSON controllers for external systems
- [ ] Implement webhook receivers
- [ ] Use `requests` library for outbound API calls
- [ ] Handle OAuth2 authentication flows
- [ ] Queue jobs with `queue_job` (OCA) for async processing
- [ ] Import/export data with CSV, XLS, and XML-RPC

### DevOps

- [ ] Manage Odoo.sh staging → production pipeline
- [ ] Write GitHub Actions for automated testing
- [ ] Handle database migrations across versions
- [ ] Plan zero-downtime module upgrades
- [ ] Monitor production logs and performance

---

## 13.3 Capstone Assessment Project

### Assignment

Extend the Dev Hospital project with a **Laboratory Module** (`dev_hospital_lab`) that includes:

1. **Lab Test** model with test types, prices, and sample requirements
2. **Lab Request** linked to appointment — doctor orders tests
3. **Lab Result** with result values, normal ranges, and approval workflow
4. **PDF Report** — printable lab result report
5. **Portal** — patient can view their lab results
6. **Dashboard widget** — pending lab requests counter
7. **Unit tests** — at least 8 tests covering CRUD, workflow, and constraints
8. **Deployed** to Odoo.sh staging branch

### Evaluation Rubric

| Criteria | Weight | Pass Threshold |
|----------|--------|----------------|
| Code quality & conventions | 20% | Clean, follows Odoo best practices |
| Model design & relations | 20% | Correct relations, constraints |
| Security (ACL + rules) | 15% | Portal isolation verified |
| Views & UX | 10% | Intuitive, consistent with hospital app |
| Reports | 10% | PDF renders correctly |
| Portal | 10% | Patient sees only own results |
| Tests | 10% | ≥ 8 tests, all pass |
| Deployment | 5% | Running on Odoo.sh staging |

**Pass:** ≥ 70% overall, no category below 50%

---

## 13.4 Code Review Checklist (Senior Use)

When reviewing junior/mid code, verify:

### Python

- [ ] `super()` called in all overrides
- [ ] `ensure_one()` on single-record actions
- [ ] No hardcoded IDs (use `self.env.ref()`)
- [ ] Proper exception types (`UserError`, `ValidationError`, `AccessError`)
- [ ] No raw SQL unless justified and parameterized
- [ ] `@api.depends` covers all computed field dependencies
- [ ] No `sudo()` without clear justification and comment

### XML

- [ ] Unique XML IDs with module prefix
- [ ] Security loaded before views
- [ ] No duplicate XML IDs
- [ ] `inherit_id` references are correct
- [ ] Menu sequence numbers are logical

### JavaScript

- [ ] `/** @odoo-module **/` present
- [ ] Components registered in correct registry category
- [ ] No global variables polluting window scope
- [ ] RPC calls use `orm` service, not raw `fetch`

### Security

- [ ] Every new model has `ir.model.access.csv` entries
- [ ] Portal models have record rules
- [ ] Controllers verify record ownership
- [ ] No sensitive data in `auth='public'` routes

### General

- [ ] `__manifest__.py` version bumped
- [ ] Module installs cleanly on fresh database
- [ ] Module upgrades without errors on existing database
- [ ] No `print()` statements left in code
- [ ] Meaningful commit messages

---

## 13.5 Interview-Style Technical Questions

### Junior → Mid

1. Explain the Odoo module lifecycle from scaffold to install.
2. What is a recordset? How is it different from a Python list?
3. How do you add a button to a form that calls a Python method?
4. What is the purpose of `mail.thread`?

### Mid → Senior

1. Explain the Odoo registry and when it is rebuilt.
2. How would you implement a approval workflow without the Approvals app?
3. Design a solution for syncing Odoo products with an external e-commerce API.
4. How do you handle a module upgrade that renames a field?
5. Explain the difference between `api.model` and `api.model_create_multi`.
6. How would you debug a report that renders blank pages in production only?

### Senior → Lead

1. Design a multi-company, multi-warehouse hospital chain in Odoo.
2. How would you plan an Odoo 17 → 19 migration for a client with 50 custom modules?
3. What strategies would you use to reduce portal page load time?
4. How do you structure a team of 4 developers on a 6-month ERP implementation?

---

## 13.6 Performance Debugging Guide

```python
# Step 1: Enable SQL logging
import logging
logging.getLogger('odoo.sql_db').setLevel(logging.DEBUG)

# Step 2: Count queries
from odoo.tools import SQL
# Run your operation and count log lines

# Step 3: Use read_group for aggregations
data = self.env['hospital.appointment'].read_group(
  domain=[('state', '=', 'done')],
  fields=['department_id', 'consultation_fee:sum'],
  groupby=['department_id'],
)

# Step 4: Explain analyze
self.env.cr.execute("EXPLAIN ANALYZE SELECT ...")
```

### Common Performance Anti-Patterns

| Anti-Pattern | Fix |
|-------------|-----|
| `for rec in records: rec.related_id.name` | Use `mapped()` |
| `search()` then `len()` | Use `search_count()` |
| Computed field in search domain without `store=True` | Add `store=True` |
| `create()` in a loop | Use `@api.model_create_multi` batch |
| Loading all records | Add `limit` and pagination |

---

## 13.7 API Integration Pattern

```python
import requests
import logging

_logger = logging.getLogger(__name__)

class HospitalLabIntegration(models.Model):
    _name = 'hospital.lab.integration'

    @api.model
    def _call_external_api(self, endpoint, payload):
        config = self.env['ir.config_parameter'].sudo()
        api_url = config.get_param('hospital.lab_api_url')
        api_key = config.get_param('hospital.lab_api_key')

        try:
            response = requests.post(
                f'{api_url}/{endpoint}',
                json=payload,
                headers={'Authorization': f'Bearer {api_key}'},
                timeout=30,
            )
            response.raise_for_status()
            return response.json()
        except requests.RequestException as e:
            _logger.error('Lab API error: %s', e)
            raise UserError(f'Lab system unavailable: {e}')

    def action_send_to_lab(self):
        for request in self:
            result = self._call_external_api('tests', {
                'patient': request.patient_id.name,
                'tests': request.line_ids.mapped('test_id.code'),
            })
            request.write({'external_id': result.get('id'), 'state': 'sent'})
```

---

## 13.8 Version Migration Notes (17 → 19)

| Change | Action |
|--------|--------|
| `<tree>` → `<list>` | Rename view XML tags |
| `attrs` / `states` deprecated | Use Python expressions in `invisible`/`readonly` |
| `@api.multi` removed | Remove decorator (default behavior) |
| `name_get()` → `_compute_display_name` | Refactor display name logic |
| `detailed_type` → `type` on products | Update product field references |
| OWL 1 → OWL 2 | Rewrite custom JS components |

---

## 13.9 Recommended Reading & Resources

| Resource | URL / Location |
|----------|----------------|
| Odoo 19 Official Documentation | https://www.odoo.com/documentation/19.0/ |
| Odoo Development Cookbook | Packt Publishing |
| OCA Guidelines | https://github.com/OCA/maintainer-tools |
| Odoo Portal examples | [Odoo Documentation](https://www.odoo.com/documentation/19.0/) |
| Community modules (OCA) | [OCA GitHub](https://github.com/OCA) |
| Odoo.sh Documentation | https://www.odoo.com/documentation/19.0/administration/odoo_sh.html |
| OWL Framework Docs | https://github.com/odoo/owl |

---

## 13.10 Certification Path

```
┌─────────────────────────────────────────────────────────┐
│  ODOO DEVELOPER CERTIFICATION PATH             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Level 1: Junior Developer                              │
│  ✓ Complete Docs 01–05                                  │
│  ✓ Dev Hospital Part 1 & 2 installed                    │
│  ✓ Pass Level 1 checkpoint questions                    │
│                                                         │
│  Level 2: Mid-Level Developer                           │
│  ✓ Complete Docs 06–10                                    │
│  ✓ Dev Hospital full project (6 modules)                │
│  ✓ Pass Level 2 checkpoint questions                      │
│  ✓ One production module contributed                      │
│                                                         │
│  Level 3: Senior Developer                              │
│  ✓ Complete Docs 11–13                                    │
│  ✓ Capstone lab module (≥ 70%)                           │
│  ✓ Lead one client deployment on Odoo.sh                 │
│  ✓ Mentor one junior for 4+ weeks                        │
│  ✓ Code review certification by tech lead                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 13.11 Final Assessment Submission

Submit the following to your tech lead:

1. GitHub repository URL with all modules
2. Odoo.sh staging instance URL
3. Test results screenshot (`--test-enable` output)
4. Portal demo: patient login showing appointments and lab results
5. PDF report sample (patient card + lab result)
6. Dashboard screenshot
7. Brief architecture document (1 page) explaining module dependencies
8. Self-assessment against the rubric in Section 13.3

---

*Previous: [12 — Workflow Diagrams](./12-WORKFLOW-DIAGRAMS.md) | Back to: [00 — Index](./00-INDEX.md)*
