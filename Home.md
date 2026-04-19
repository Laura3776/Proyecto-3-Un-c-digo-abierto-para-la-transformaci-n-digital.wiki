# SmartLog Monitor — Wiki
 
Welcome to the official wiki for **SmartLog Monitor**, an open-source incident management system for IT and OT environments.
 
**Live demo:** https://laura3776.github.io/Proyecto-3-Un-c-digo-abierto-para-la-transformaci-n-digital/
 
---
 
## Table of Contents
 
| Page | Description |
|---|---|
| [Home](Home) | This page — overview and navigation |
| [Architecture](Architecture) | System design, current and target architecture |
| [Data Model](Data-Model) | Incident and user object schemas |
| [State Machine](State-Machine) | Incident lifecycle and transitions |
| [Roles and Permissions](Roles-and-Permissions) | RBAC system — roles, visibility, capabilities |
| [Modules Reference](Modules-Reference) | API reference for storage.js and validation.js |
| [How to Add Features](How-to-Add-Features) | Step-by-step guides for extending the system |
| [Devlog](Devlog) | Development log — decisions, milestones, and context |
 
---
 
## What is SmartLog Monitor?
 
SmartLog Monitor centralizes incident operations in a single, structured, role-aware system. It tracks the full lifecycle of every issue — from the moment it is reported to its final resolution and closure confirmation — with a complete, append-only audit trail.
 
It was built for organizations managing both **IT infrastructure** (servers, networks, applications) and **OT environments** (industrial sensors, PLCs, IoT devices), where incidents are typically fragmented across emails and messaging apps with no traceability or SLA control.
 
---
 
## Key Features
 
- Structured incident creation with area, type, description, attachments, priority, and severity
- Role-based access control (RBAC) with 5 roles: reporter, technician, supervisor, auditor, admin
- Controlled state machine — no invalid transitions allowed
- Append-only timeline on every incident (full audit trail)
- Dashboards, Kanban view, calendar, and reports
- Global audit log with export
- Admin panel for users, teams, and system parameters
- Realistic seed data included — 12 incidents ready on first run
---
 
## Quick Start
 
```bash
git clone https://github.com/Laura3776/Proyecto-3-Un-c-digo-abierto-para-la-transformaci-n-digital.git
cd Proyecto-3-Un-c-digo-abierto-para-la-transformaci-n-digital
python -m http.server 8000
# Open http://localhost:8000
```
 
See the [README](https://github.com/Laura3776/Proyecto-3-Un-c-digo-abierto-para-la-transformaci-n-digital/blob/main/README.md) for full deployment instructions.
 
---
 
## Tech Stack
 
| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Data | JSON (config + seed files) |
| Storage | `localStorage` (demo) → PostgreSQL (production roadmap) |
| Deployment | Static — no backend required for demo |
 
---
 
*SmartLog Monitor is distributed under the [MIT License](https://github.com/Laura3776/Proyecto-3-Un-c-digo-abierto-para-la-transformaci-n-digital/blob/main/LICENSE).*