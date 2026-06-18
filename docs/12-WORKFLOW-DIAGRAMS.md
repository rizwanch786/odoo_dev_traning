# 12. Workflow Diagrams & System Architecture

## 12.1 Complete System Architecture

This document explains how all components connect in a typical Odoo project — from developer workstation to production on Odoo.sh.

---

## 12.2 High-Level Architecture

```mermaid
graph TB
    subgraph Developer["Developer Workstation"]
        PyCharm[PyCharm IDE]
        LocalOdoo[Odoo 19 Local Server]
        LocalPG[(PostgreSQL Local)]
        Git[Git Client]
    end

    subgraph GitHub["GitHub"]
        Repo[Repository<br/>rizwanch786/odoo_dev_traning]
        PR[Pull Requests]
        Actions[GitHub Actions CI]
    end

    subgraph OdooSH["Odoo.sh Platform"]
        DevBranch[Dev Branch Instance]
        StagingBranch[Staging Branch Instance]
        ProdBranch[Production Instance]
        DevDB[(Dev Database)]
        StagingDB[(Staging Database)]
        ProdDB[(Production Database)]
    end

    subgraph Users["End Users"]
        Staff[Hospital Staff<br/>Backend Users]
        Patients[Patients<br/>Portal Users]
    end

    PyCharm --> LocalOdoo
    LocalOdoo --> LocalPG
    Git --> Repo
    Repo --> DevBranch
    Repo --> StagingBranch
    Repo --> ProdBranch
    DevBranch --> DevDB
    StagingBranch --> StagingDB
    ProdBranch --> ProdDB
    Staff --> ProdBranch
    Patients --> ProdBranch
    PR --> Repo
    Actions --> Repo
```

---

## 12.3 Database ↔ Project ↔ GitHub Relationship

### The Three-Way Link

```
┌─────────────────────────────────────────────────────────────────┐
│                        GitHub Repository                        │
│  rizwanch786/odoo_dev_traning                                   │
│  ├── dev_hospital_base/                                         │
│  ├── dev_hospital_appointment/                                    │
│  └── requirements.txt                                           │
└──────────────────────────┬──────────────────────────────────────┘
                           │ git push (webhook)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Odoo.sh Project                            │
│  Project: odoo_dev_traning (Odoo 19.0)                          │
│  ├── Branch: main      → Production Instance                    │
│  ├── Branch: staging   → Staging Instance                       │
│  └── Branch: dev       → Development Instance                   │
└──────────────────────────┬──────────────────────────────────────┘
                           │ one database per branch
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PostgreSQL Databases                          │
│  ├── dev-hospital-main-12345      (production data)             │
│  ├── dev-hospital-staging-12345   (UAT copy)                  │
│  └── dev-hospital-dev-12345       (development data)            │
└─────────────────────────────────────────────────────────────────┘
```

### Key Relationships

| Component | Linked To | How |
|-----------|-----------|-----|
| GitHub Repo | Odoo.sh Project | Webhook on push |
| Git Branch | Odoo.sh Instance | One instance per active branch |
| Odoo.sh Instance | PostgreSQL DB | One DB per instance (isolated) |
| Odoo Module | Git Repo folder | Module folder in repository |
| Installed Module | Database | `ir_module_module` table tracks state |
| Database Records | Installed Modules | Tables created by module models |

---

## 12.4 Local Development Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git (local)
    participant GH as GitHub
    participant Local as Local Odoo
    participant DB as Local PostgreSQL

    Dev->>Git: git checkout -b feature/new-module
    Dev->>Local: Write code in PyCharm
    Dev->>Local: ./odoo-bin -u module_name
    Local->>DB: Update schema & data
    Local-->>Dev: Test in browser
    Dev->>Git: git add & commit
    Dev->>GH: git push origin feature/new-module
    GH-->>Dev: Create Pull Request
    Note over Dev,GH: Senior reviews PR
    Dev->>GH: Merge to dev branch
    GH->>OdooSH: Webhook triggers build
```

---

## 12.5 Module Installation Flow

```mermaid
flowchart TD
    A[Push code to GitHub] --> B[Odoo.sh detects changes]
    B --> C[Clone repository]
    C --> D[pip install requirements.txt]
    D --> E[Start Odoo server]
    E --> F{Module in ir_module_module?}
    F -->|No| G[Module appears in Apps list]
    F -->|Yes, updated| H[Run module upgrade]
    G --> I[Admin installs module]
    I --> J[Load __manifest__.py data files]
    J --> K[Create/update DB tables]
    K --> L[Register models in registry]
    L --> M[Module state = installed]
    H --> J
```

---

## 12.6 Odoo Request Flow (Backend)

```mermaid
sequenceDiagram
    participant Browser
    participant Nginx as Reverse Proxy
    participant Odoo as Odoo Server
    participant Registry as Model Registry
    participant ORM as ORM Layer
    participant PG as PostgreSQL

    Browser->>Nginx: HTTPS Request
    Nginx->>Odoo: Proxy to worker
    Odoo->>Odoo: Authenticate session
    Odoo->>Registry: Get model for database
    Registry->>ORM: env['hospital.patient'].search(...)
    ORM->>ORM: Check ACL & record rules
    ORM->>PG: SQL SELECT
    PG-->>ORM: Result rows
    ORM-->>Odoo: Recordset
    Odoo-->>Browser: JSON response / HTML page
```

---

## 12.7 Portal Request Flow

```mermaid
sequenceDiagram
    participant Patient
    participant Portal as Portal Controller
    participant Auth as Auth Layer
    participant Rules as Record Rules
    participant ORM as ORM
    participant Template as QWeb Template

    Patient->>Portal: GET /my/appointments
    Portal->>Auth: Verify session (auth=user)
    Auth-->>Portal: User authenticated
    Portal->>ORM: search appointments
    ORM->>Rules: Apply portal record rules
    Rules-->>ORM: Filtered domain
    ORM-->>Portal: Patient's appointments only
    Portal->>Template: Render portal_my_appointments
    Template-->>Patient: HTML page
```

---

## 12.8 Dev Hospital Data Model (ER Diagram)

```mermaid
erDiagram
    HOSPITAL_DEPARTMENT ||--o{ HOSPITAL_DOCTOR : has
    HOSPITAL_DEPARTMENT ||--o{ HOSPITAL_PATIENT : has
    HOSPITAL_DOCTOR ||--o{ HOSPITAL_PATIENT : treats
    HOSPITAL_PATIENT ||--o{ HOSPITAL_APPOINTMENT : books
    HOSPITAL_DOCTOR ||--o{ HOSPITAL_APPOINTMENT : attends
    HOSPITAL_APPOINTMENT ||--o{ HOSPITAL_PRESCRIPTION : generates
    HOSPITAL_PRESCRIPTION ||--|{ HOSPITAL_PRESCRIPTION_LINE : contains
    HOSPITAL_MEDICINE ||--o{ HOSPITAL_PRESCRIPTION_LINE : used_in
    HOSPITAL_PATIENT ||--o| RES_PARTNER : linked_to
    HOSPITAL_APPOINTMENT ||--o| ACCOUNT_MOVE : invoiced_as
    RES_PARTNER ||--o| RES_USERS : portal_user

    HOSPITAL_DEPARTMENT {
        int id PK
        string name
        string code
        int head_doctor_id FK
    }

    HOSPITAL_DOCTOR {
        int id PK
        string name
        int department_id FK
        int partner_id FK
        float consultation_fee
    }

    HOSPITAL_PATIENT {
        int id PK
        string reference
        string name
        int doctor_id FK
        int partner_id FK
        string state
    }

    HOSPITAL_APPOINTMENT {
        int id PK
        string name
        int patient_id FK
        int doctor_id FK
        datetime appointment_date
        string state
        int invoice_id FK
    }

    HOSPITAL_PRESCRIPTION {
        int id PK
        int patient_id FK
        int appointment_id FK
        string state
    }
```

---

## 12.9 Security Layer Flow

```mermaid
flowchart TD
    A[User Action] --> B{Authenticated?}
    B -->|No| C[Redirect to /web/login]
    B -->|Yes| D{Has ACL access?<br/>ir.model.access}
    D -->|No| E[AccessError]
    D -->|Yes| F{Record rules pass?<br/>ir.rule}
    F -->|No| G[Record hidden / AccessError]
    F -->|Yes| H{Field-level groups?}
    H -->|Restricted| I[Field not visible/editable]
    H -->|Allowed| J[Execute ORM operation]
    J --> K[PostgreSQL]
```

---

## 12.10 Deployment Promotion Pipeline

```mermaid
flowchart LR
    subgraph Local
        A[Developer<br/>Workstation]
    end

    subgraph GitHub
        B[feature branch]
        C[dev branch]
        D[staging branch]
        E[main branch]
    end

    subgraph OdooSH
        F[Dev Instance<br/>+ Dev DB]
        G[Staging Instance<br/>+ Staging DB]
        H[Production Instance<br/>+ Production DB]
    end

    A -->|push| B
    B -->|PR merge| C
    C -->|auto deploy| F
    C -->|PR merge| D
    D -->|auto deploy| G
    D -->|PR merge after UAT| E
    E -->|auto deploy| H

    style H fill:#d4edda,stroke:#28a745
    style G fill:#fff3cd,stroke:#ffc107
    style F fill:#cce5ff,stroke:#007bff
```

---

## 12.11 Multi-Developer Workflow

```
Developer A (feature/appointments)  ──┐
Developer B (feature/portal)        ──┼──► dev branch ──► Staging ──► main
Developer C (fix/invoice-bug)     ──┘
```

### Branch Rules for production Team

1. **Never commit directly to `main` or `staging`**
2. Feature branches named: `feature/<ticket>-<description>`
3. Bug fixes named: `fix/<ticket>-<description>`
4. Hotfixes: branch from `main`, merge back to both `main` and `dev`
5. Delete feature branches after merge
6. Tag releases on `main`: `v1.0.0`, `v1.1.0`

---

## 12.12 Database Isolation Explained

Each environment has a **completely separate** PostgreSQL database:

```
Production DB
  ├── res_users (real staff & patients)
  ├── hospital_patient (real patient data)
  └── account_move (real invoices)

Staging DB (copy of production or demo data)
  ├── res_users (test accounts)
  ├── hospital_patient (anonymized data)
  └── account_move (test invoices)

Local Dev DB
  ├── res_users (admin/admin)
  ├── hospital_patient (demo data)
  └── account_move (dummy data)
```

> **Never point a development module upgrade at a production database.**

---

## 12.13 Quick Reference — Who Owns What

| Asset | Owner | Location |
|-------|-------|----------|
| Source code | Developer (Git) | GitHub |
| Odoo Community/Enterprise | Odoo SA | Odoo.sh (built-in) |
| Custom modules | Developer | GitHub repo |
| Production data | Client | Odoo.sh Production DB |
| Staging data | Team/Client | Odoo.sh Staging DB |
| Local dev data | Developer | Local PostgreSQL |
| SSL certificates | Odoo.sh | Auto-managed |
| DNS records | Client/Team | Domain registrar |

---

*Previous: [11 — Odoo.sh Deployment](./11-ODOO-SH-DEPLOYMENT.md) | Next: [13 — Senior Assessment](./13-SENIOR-ASSESSMENT.md)*
