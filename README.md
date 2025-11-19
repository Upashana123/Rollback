🚀 MonkDB RBAC & Versioned SQL Framework

Author: Upashana Chatterjee
A modular, shell-driven SQL versioning framework for MonkDB with role-based access control (RBAC), fine-grained security policies, and reproducible database migrations—implemented entirely without HTTP methods or API calls.

📌 Overview

This project provides a complete, production-ready SQL versioning environment for MonkDB. It ensures:

✔️ Strict Role-Based Access Control (RBAC)

✔️ Transaction-safe DDL / DML / DCL execution

✔️ Fully trackable SQL migrations with forward/backward compatibility

✔️ Zero API calls — everything runs through shell scripts + MonkDB CLI

✔️ Multi-tenant security using row-level policies

✔️ Automated environment setup, rollback, and version querying

📁 Project Structure
monkdb-versioning/
│
├── sql/
│   ├── 01_schema.sql
│   ├── 02_triggers.sql
│   ├── 03_policies.sql
│   ├── 04_rollback.sql
│   └── test_data.sql
│
├── scripts/
│   ├── setup.sh
│   ├── rollback_example.sh
│   └── version_query.sh
│
├── config/
│   └── monkdb.conf
│
├── docs/
│   ├── ARCHITECTURE.md
│   └── RBAC_MODEL.md
│
└── README.md

🛡️ RBAC Architecture

MonkDB uses a layered RBAC model designed for fine-grained table-level and row-level security.

User Roles
Role	Purpose
super_admin	Full cluster-level control
tenant_admin	Manages users inside a tenant
read_write	CRUD access inside tenant
read_only	Restricted SELECT-only access
auditor	Compliance + audit log access
🔒 Example RBAC Policy
CREATE POLICY tenant_isolation_policy
ON users
FOR SELECT, INSERT, UPDATE, DELETE
USING (tenant_id = current_setting('app.current_tenant')::uuid);


This ensures each tenant only sees and modifies its own data.

🔄 Versioned SQL Migration Workflow
Step 1 — Add new migration

Place your migration file inside sql/:

05_add_payments_table.sql

Step 2 — Apply migration
bash scripts/setup.sh

Step 3 — Check version
bash scripts/version_query.sh

Step 4 — Rollback (if needed)
bash scripts/rollback_example.sh


All scripts run inside a single transaction to guarantee safety.

🧪 Test Dataset

To populate initial test data:

monkdb-sql --file sql/test_data.sql

⚙️ System Requirements

MonkDB ≥ v1.4

Bash shell

Docker (optional but recommended)

Linux-based environment

🐳 Running MonkDB with Docker
docker run -d \
  --name monkdb \
  --network monkdb \
  -p 7070:7070 \
  dev150900/docker-dev-monk:v1

📄 Scripts Explained
setup.sh

Runs all SQL files in order

Applies schema, triggers, policies

Logs version number

Enforces RBAC

rollback_example.sh

Reverts to the last stable schema

Uses 04_rollback.sql

version_query.sh

Prints current DB version

Shows migration history

🧱 High-Level Architecture
               +---------------------------+
               |        MonkDB Engine      |
               +---------------------------+
                      ↑            ↑
            DDL / DML / DCL     Policies
                      ↑            ↑
              shell-driven SQL executor
                      ↑
        +-------------+-------------+
        |  Versioned SQL Migrations |
        +---------------------------+

⭐ Key Features

🔹 Enterprise-grade RBAC model

🔹 Multi-tenant row-level security

🔹 Deterministic SQL versioning

🔹 Shell-only execution (no HTTP, no API calls!)

🔹 Human-readable migration files

🔹 Clean rollback strategy

🔹 Compatible with CI/CD pipelines

🧑‍💻 About the Author

Upashana Chatterjee
Developer 

Passionate about building secure, scalable SQL-driven architectures.

📬 Support

For issues, open a GitHub issue or message directly.