# 02. Odoo Installation & PyCharm IDE Setup

## 2.1 System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| OS | Ubuntu 22.04 | Ubuntu 24.04 LTS |
| Python | 3.10 | 3.12 |
| PostgreSQL | 14 | 16 |
| RAM | 8 GB | 16 GB |
| Disk | 30 GB free | 50 GB SSD |
| CPU | 4 cores | 8 cores |

---

## 2.2 Install System Dependencies (Ubuntu)

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install -y \
  python3-pip python3-dev python3-venv \
  libxml2-dev libxslt1-dev libldap2-dev libsasl2-dev \
  libpq-dev libjpeg-dev libpng-dev libfreetype6-dev \
  zlib1g-dev libffi-dev libssl-dev \
  build-essential git wget curl \
  nodejs npm \
  postgresql postgresql-client \
  wkhtmltopdf
```

> **Note:** For Odoo 19 on Ubuntu 24.04, use the `wkhtmltopdf` package from Odoo's recommended source if the distro version is too old for PDF reports.

---

## 2.3 PostgreSQL Setup

```bash
# Switch to postgres user
sudo -u postgres psql

-- Inside psql:
CREATE USER odoo19 WITH CREATEDB PASSWORD 'odoo19';
ALTER USER odoo19 WITH SUPERUSER;   -- dev only; remove in production
\q
```

Verify connection:

```bash
psql -h localhost -U odoo19 -d postgres -c "SELECT version();"
```

---

## 2.4 Clone / Obtain Odoo 19 Source

If you already have the source at `/home/rizwan/odoo/odoo19.0`, skip to Section 2.5.

```bash
mkdir -p ~/odoo && cd ~/odoo

# Community edition
git clone https://github.com/odoo/odoo.git --branch 19.0 --depth 1 odoo19.0
cd odoo19.0
```

For Enterprise addons (requires Odoo partner access):

```bash
git clone git@github.com:odoo/enterprise.git --branch 19.0 enterprise_v19
```

---

## 2.5 Python Virtual Environment

```bash
cd /home/rizwan/odoo/odoo19.0

python3 -m venv venv
source venv/bin/activate

pip install --upgrade pip wheel setuptools
pip install -r requirements.txt
```

Verify:

```bash
python -c "import odoo; print(odoo.release.version)"
# Expected: 19.0 or similar
```

---

## 2.6 Odoo Configuration File

Create or edit `odoo19.conf` in the project root:

```ini
[options]
; Master password for database manager (keep secret)
admin_passwd = your_secure_master_password

; Database connection
db_host = False
db_port = False
db_user = odoo19
db_password = False

; HTTP port
http_port = 8019

; Addons paths (comma-separated, no spaces)
addons_path = /home/rizwan/odoo/odoo19.0/addons,\
/home/rizwan/odoo/odoo19.0/odoo_dev_training

; Development settings
dev_mode = reload,qweb,xml
log_level = info
log_handler = :INFO

; Performance limits (adjust for your machine)
limit_memory_hard = 2684354560
limit_memory_soft = 1073741824
limit_time_cpu = 600
limit_time_real = 1200
workers = 0

; Filter databases shown on login screen (optional)
; dbfilter = ^dev_.*$
```

### Key Configuration Options Explained

| Option | Purpose |
|--------|---------|
| `admin_passwd` | Password to create/duplicate/delete databases via web UI |
| `addons_path` | Directories scanned for installable modules |
| `http_port` | Port for web interface (default 8069; we use 8019) |
| `dev_mode` | `reload` = auto-reload Python; `qweb`/`xml` = no view cache |
| `workers` | `0` = single-process dev mode; `≥2` for production |
| `dbfilter` | Regex to restrict visible databases per hostname |

---

## 2.7 First Run — Create Development Database

```bash
cd /home/rizwan/odoo/odoo19.0
source venv/bin/activate

# Create database and install base module
./odoo-bin -c odoo19.conf \
  -d dev_hospital \
  -i base \
  --stop-after-init \
  --without-demo=all
```

Start Odoo server:

```bash
./odoo-bin -c odoo19.conf -d dev_hospital
```

Open browser: **http://localhost:8019**

Default credentials after first install:
- Email: `admin`
- Password: `admin` (change immediately)

---

## 2.8 PyCharm Professional Setup

### 2.8.1 Open Project

1. **File → Open** → select `/home/rizwan/odoo/odoo19.0`
2. Mark directories:
   - Right-click `odoo/` → **Mark Directory as → Sources Root**
   - Right-click `odoo_dev_training/` → **Mark Directory as → Sources Root**

### 2.8.2 Configure Python Interpreter

1. **File → Settings → Project → Python Interpreter**
2. Click gear icon → **Add → Existing Environment**
3. Select: `/home/rizwan/odoo/odoo19.0/venv/bin/python`
4. Apply

### 2.8.3 Configure Run/Debug Configuration

1. **Run → Edit Configurations → + → Python**
2. Name: `Odoo Dev Hospital`
3. Script path: `/home/rizwan/odoo/odoo19.0/odoo-bin`
4. Parameters:

```
-c /home/rizwan/odoo/odoo19.0/odoo19.conf -d dev_hospital --dev=reload,qweb,xml
```

5. Working directory: `/home/rizwan/odoo/odoo19.0`
6. Environment variables (optional):

```
PYTHONPATH=/home/rizwan/odoo/odoo19.0
```

7. Check **Emulate terminal in output console**
8. Apply → OK

### 2.8.4 Debug a Python Method

Example: set a breakpoint in a model's `create` method.

```python
# In your module's models/patient.py
@api.model_create_multi
def create(self, vals_list):
    import pdb; pdb.set_trace()  # PyCharm breakpoint alternative
    return super().create(vals_list)
```

Or click the gutter left of any line in PyCharm to set a red breakpoint, then click **Debug** instead of Run.

When the breakpoint hits during a form save, PyCharm pauses execution and you can inspect `vals_list`, `self`, and the call stack.

### 2.8.5 Useful PyCharm Plugins

| Plugin | Purpose |
|--------|---------|
| .ignore | Manage `.gitignore` visually |
| Rainbow Brackets | Easier XML/Python nesting |
| GitToolBox | Enhanced Git integration |
| String Manipulation | Quick text transforms for XML |

### 2.8.6 PyCharm Code Style for Odoo

**Settings → Editor → Code Style → Python:**

| Setting | Value |
|---------|-------|
| Hard wrap at | 120 columns |
| Indent | 4 spaces |
| Continuation indent | 4 spaces |

Enable **PEP 8** warnings: **Settings → Editor → Inspections → Python → PEP 8**

---

## 2.9 Useful CLI Commands

```bash
# Install / upgrade a module
./odoo-bin -c odoo19.conf -d dev_hospital -i dev_hospital_base --stop-after-init

# Upgrade module after code changes
./odoo-bin -c odoo19.conf -d dev_hospital -u dev_hospital_base --stop-after-init

# Update only Python (no DB schema change) — just restart server with --dev=reload

# Run tests for a module
./odoo-bin -c odoo19.conf -d dev_hospital_test \
  --test-enable --stop-after-init -i dev_hospital_base --log-level=test

# Shell — interactive ORM
./odoo-bin shell -c odoo19.conf -d dev_hospital
```

Inside Odoo shell:

```python
>>> env['hospital.patient'].search_count([])
>>> patient = env['hospital.patient'].create({'name': 'John Doe'})
>>> patient.name
'John Doe'
```

---

## 2.10 Scaffolding a New Module with `odoo-bin scaffold`

```bash
cd /home/rizwan/odoo/odoo19.0/odoo_dev_training

../odoo-bin scaffold dev_hospital_base .
```

This generates:

```
dev_hospital_base/
├── __init__.py
├── __manifest__.py
├── controllers/
├── demo/
├── models/
├── security/
└── views/
```

---

## 2.11 Common Installation Issues

| Problem | Solution |
|---------|----------|
| `fe_sendauth: no password supplied` | Set `db_password` in conf or use peer auth |
| `Module not found` | Check `addons_path` includes module parent directory |
| Port already in use | Change `http_port` or kill existing process: `fuser -k 8019/tcp` |
| `wkhtmltopdf not found` | Install wkhtmltopdf; needed for PDF reports |
| `lxml` compile error | Install `libxml2-dev libxslt1-dev` |
| Module changes not visible | Run `-u module_name` for XML/security; restart for Python |
| `Access Denied` on database | Check `admin_passwd` in conf file |

---

## 2.12 Development vs Production Settings

| Setting | Development | Production |
|---------|-------------|------------|
| `dev_mode` | `reload,qweb,xml` | *(empty)* |
| `workers` | `0` | `2 * CPU cores + 1` |
| `db_user` password | optional | required |
| `admin_passwd` | simple | strong random |
| `list_db` | `True` | `False` |
| `proxy_mode` | `False` | `True` (behind nginx) |
| SSL | not needed | required |

---

## 2.13 Exercises

1. Install Odoo 19 locally and create database `dev_hospital`.
2. Configure PyCharm run configuration and start Odoo from the IDE.
3. Scaffold module `dev_hospital_base` under `odoo_dev_training/`.
4. Add the training path to `addons_path` in `odoo19.conf`.
5. Install `dev_hospital_base` from Apps menu (after adding content in Doc 04).
6. Set a breakpoint in `res.partner.create` (core Odoo) and trigger it by creating a contact.

---

## 2.14 Checkpoint Questions

1. Why do we set `workers = 0` in development?
2. What is the difference between `-i` and `-u` flags?
3. When do you need `--stop-after-init`?
4. What does `dev_mode = reload` do?
5. How do you access the Odoo interactive shell?

---

*Previous: [01 — Learning Path](./01-LEARNING-PATH.md) | Next: [03 — Odoo Fundamentals](./03-ODOO-FUNDAMENTALS.md)*
