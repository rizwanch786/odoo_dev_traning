# 11. Odoo.sh Deployment & CI/CD

## 11.1 What Is Odoo.sh?

**Odoo.sh** is Odoo's official Platform-as-a-Service (PaaS) for hosting Odoo projects. It provides:

- Git-based deployment (push to deploy)
- Automatic staging databases per branch
- Production environment with custom domain
- Built-in monitoring, logs, and shell access
- Automatic SSL certificates
- PostgreSQL backups

---

## 11.2 Odoo.sh Project Structure

When you create an Odoo.sh project, Odoo links:

```
GitHub Repository  ←→  Odoo.sh Project  ←→  PostgreSQL Databases
```

### Repository Layout (Required)

```
your-repo/
├── .gitignore
├── README.md
├── odoosh/                    # Optional: Odoo.sh config (auto-managed)
├── dev_hospital_base/         # Your custom modules (at repo root or subfolder)
├── dev_hospital_appointment/
├── dev_hospital_portal/
└── requirements.txt           # Extra Python dependencies
```

> **Important:** Odoo.sh automatically includes Odoo Community and Enterprise addons. You only push **your custom modules**.

---

## 11.3 Creating an Odoo.sh Project

### Step 1: Prepare GitHub Repository

```bash
cd /home/rizwan/odoo/odoo19.0/odoo_dev_training

git init
git add .
git commit -m "Initial commit: Dev Hospital training modules"

# Create repo on GitHub (via gh CLI or web UI)
gh repo create rizwanch786/odoo_dev_traning --private --source=. --remote=origin
git push -u origin main
```

### Step 2: Create Odoo.sh Project

1. Go to [https://www.odoo.sh/](https://www.odoo.sh/)
2. Sign in with Odoo.com account (partner account required)
3. Click **Create a Project**
4. Select GitHub repository: `rizwanch786/odoo_dev_traning`
5. Choose Odoo version: **19.0**
6. Select subscription tier (depends on your Odoo partnership)

### Step 3: Configure Branches

Odoo.sh automatically creates environments per branch:

| Branch | Environment | Purpose |
|--------|-------------|---------|
| `main` / `master` | Production | Live client data |
| `staging` | Staging | Pre-production testing |
| `dev` | Development | Active development |
| Feature branches | Temporary staging | Per-PR testing |

---

## 11.4 Branch → Database Mapping

```
Git Branch: main
     │
     ▼
Odoo.sh Production Instance
     │
     ▼
PostgreSQL: production_db (persistent, backed up daily)

Git Branch: staging
     │
     ▼
Odoo.sh Staging Instance
     │
     ▼
PostgreSQL: staging_db (can be reset/rebuilt)

Git Branch: feature/appointment-portal
     │
     ▼
Odoo.sh Temporary Instance
     │
     ▼
PostgreSQL: feature_appointment_portal_db (auto-deleted when branch merged)
```

---

## 11.5 Deployment Workflow

### Standard Git Flow for production Projects

```
Developer                    GitHub                    Odoo.sh
    │                           │                          │
    │  git push origin dev      │                          │
    │ ─────────────────────────►│                          │
    │                           │  webhook trigger         │
    │                           │ ────────────────────────►│
    │                           │                          │ Build & Deploy
    │                           │                          │ Create/Update DB
    │                           │                          │ Install/Upgrade modules
    │                           │                          │
    │  Test on dev.odoo.sh      │                          │
    │ ◄─────────────────────────────────────────────────────│
    │                           │                          │
    │  Merge PR → staging       │                          │
    │ ─────────────────────────►│                          │
    │                           │ ────────────────────────►│ Staging deploy
    │                           │                          │
    │  UAT on staging           │                          │
    │ ◄─────────────────────────────────────────────────────│
    │                           │                          │
    │  Merge PR → main          │                          │
    │ ─────────────────────────►│                          │
    │                           │ ────────────────────────►│ Production deploy
```

### Deployment Steps (What Odoo.sh Does Automatically)

1. **Detect push** via GitHub webhook
2. **Clone/pull** repository at the pushed commit
3. **Install** `requirements.txt` Python dependencies
4. **Build** asset bundles
5. **Run** database migrations (module upgrades)
6. **Restart** Odoo workers
7. **Send** notification email on success/failure

---

## 11.6 `requirements.txt` for Odoo.sh

```txt
# Extra Python packages not in Odoo's base requirements
xlsxwriter>=3.1.0
```

Place at repository root. Odoo.sh runs `pip install -r requirements.txt` on each build.

---

## 11.7 Installing Modules on Odoo.sh

### Option A: Via `odoosh` branch settings (UI)

1. Odoo.sh dashboard → Branch → **Settings**
2. **Modules to Install** → add module names
3. Rebuild branch

### Option B: Via `odoo.conf` in repository (not typical on Odoo.sh)

Odoo.sh manages `addons_path` automatically. Your modules must be at the repository root or configured subfolder.

### Option C: Via Odoo Shell (SSH)

```bash
# Access shell from Odoo.sh dashboard → Branch → Shell
odoo-bin -d <database> -i dev_hospital_base,dev_hospital_appointment --stop-after-init
```

### Option D: Via Apps Menu

After deployment, log into the Odoo instance and install via Apps menu (development/staging only).

---

## 11.8 Environment Variables & Settings

Configure in Odoo.sh dashboard → Project → Settings:

| Setting | Example | Purpose |
|---------|---------|---------|
| Custom domain | `hospital.example.com` | Production URL |
| Workers | 2–4 | Performance |
| Staging databases | Auto | Per-branch DB |
| Submodules | Enterprise repo | If using git submodules |

---

## 11.9 Connecting a Custom Domain

```
1. Odoo.sh → Project → Settings → Custom Domain
2. Add: hospital.example.com
3. DNS: CNAME hospital.example.com → <your-project>.odoo.sh
4. SSL: Auto-provisioned by Odoo.sh (Let's Encrypt)
```

---

## 11.10 Database Management

### Backup & Restore

```
Odoo.sh Dashboard → Branch → Backups
  - Automatic daily backups (production)
  - Manual backup before major upgrades
  - Restore to same or different branch
```

### Duplicate Database (Staging from Production)

```
Odoo.sh Dashboard → Production Branch → Duplicate to Staging
  - Copies production data to staging for realistic UAT
  - Anonymize sensitive data before sharing with developers
```

### Download Database Dump (for local dev)

```
Odoo.sh Dashboard → Branch → Backups → Download
  - Import locally: createdb dev_hospital_staging && pg_restore ...
```

---

## 11.11 Submodule Setup (Enterprise Addons)

If your project requires Enterprise modules:

```bash
git submodule add git@github.com:odoo/enterprise.git enterprise
git commit -m "Add enterprise submodule"
```

Odoo.sh detects submodules and includes them in `addons_path`.

---

## 11.12 CI/CD Best Practices for production

| Practice | Details |
|----------|---------|
| Branch naming | `feature/`, `fix/`, `hotfix/` prefixes |
| PR reviews | Require 1 senior approval before merge to staging |
| Never push to `main` directly | Always via PR from staging |
| Run tests before merge | `./odoo-bin --test-enable` in CI |
| Version bump | Update `__manifest__.py` version on each release |
| Changelog | Maintain `CHANGELOG.md` per module |
| Staging UAT | Client signs off on staging before production |
| Production deploy | Schedule during low-traffic hours |

---

## 11.13 Deploying Dev Hospital to Odoo.sh — Step by Step

```bash
# 1. Prepare repository
cd /home/rizwan/odoo/odoo19.0/odoo_dev_training
git init && git add . && git commit -m "Dev Hospital v1.0.0"

# 2. Push to GitHub
gh repo create rizwanch786/odoo_dev_traning --private --push

# 3. Create Odoo.sh project (via web UI)
#    - Link rizwanch786/odoo_dev_traning repo
#    - Version: 19.0

# 4. First build completes → access dev instance URL

# 5. Install modules via shell:
odoo-bin -d dev-hospital-dev-12345 \
  -i dev_hospital_base,dev_hospital_appointment,\
dev_hospital_prescription,dev_hospital_billing,\
dev_hospital_portal,dev_hospital_dashboard \
  --stop-after-init

# 6. Verify all features on dev instance

# 7. Create staging branch
git checkout -b staging
git push origin staging
# → Odoo.sh creates staging instance automatically

# 8. After UAT, merge to main for production
```

---

## 11.14 Monitoring & Logs

```
Odoo.sh Dashboard → Branch → Logs
  - odoo.log       — Application logs
  - install.log    — Build/install logs
  - pip.log        — Python dependency logs

Odoo.sh Dashboard → Branch → Monitoring
  - CPU / Memory usage
  - Worker status
  - Request latency
```

---

## 11.15 Exercises

1. Create a GitHub repository for Dev Hospital modules.
2. Create an Odoo.sh project linked to the repository.
3. Deploy to the `dev` branch and install all 6 modules.
4. Create a `staging` branch and verify a separate database is created.
5. Configure a custom subdomain for the staging instance.
6. Download a staging backup and restore it locally.

---

## 11.16 Checkpoint Questions

1. What happens when you push to a new branch on GitHub?
2. Why should you never develop directly on the production branch?
3. What is the purpose of `requirements.txt` on Odoo.sh?
4. How do you install modules on an Odoo.sh instance?
5. What is the recommended promotion path: dev → ? → production?

---

*Previous: [10 — Dashboard, JS & OWL](./10-DASHBOARD-JS-OWL.md) | Next: [12 — Workflow Diagrams](./12-WORKFLOW-DIAGRAMS.md)*
