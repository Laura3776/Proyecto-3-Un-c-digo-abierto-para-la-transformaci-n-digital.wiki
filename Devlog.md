# Devlog
 
A record of major decisions, milestones, and technical context made during the development of SmartLog Monitor. Written to help future contributors understand not just *what* was built, but *why*.
 
---
 
## Week 1 — Project kickoff and problem definition
 
**Tags:** `design` `architecture`
 
The starting point was a real operational pain: incident management in IT/OT environments is typically handled over email and messaging apps, with no traceability, no SLA tracking, and no consistent assignment process. Incidents fall through the cracks, response times are invisible, and there is no audit trail for quality reviews.
 
I defined the core value proposition: a **structured, role-aware incident lifecycle system** that any organization can deploy without infrastructure investment.
 
**Key decision:** no framework, no build tool. The goal was to ship something functional that any developer could understand and modify without setup overhead. A developer with only HTML/CSS/JS knowledge should be able to contribute.
 
---
 
## Week 2 — Data model and role system design
 
**Tags:** `data-model` `rbac` `architecture`
 
I modeled the incident object to capture all operationally relevant fields. The most important design decision here was the **append-only timeline**: instead of tracking only the current state, every action is a new event appended to an array. This makes audit trails trivial and means no information is ever lost when an incident changes hands or state.
 
The role system was extracted to `config/policies.json` to make it configuration-driven rather than hardcoded. This was a deliberate choice: a future admin UI can allow administrators to modify roles and permissions without touching JavaScript. It also makes the permission matrix explicit and auditable in a single file.
 
I defined 5 roles based on real operational structures in IT/OT organizations: reporter, technician, supervisor, auditor, and admin. Each has a distinct scope of visibility and a specific set of allowed actions.
 
---
 
## Week 3 — Validation and storage modules
 
**Tags:** `refactor` `architecture` `security`
 
Early prototypes had validation logic mixed into UI event handlers. This made the code hard to test, hard to read, and easy to bypass. I refactored everything into two dedicated modules:
 
- `validation.js` — owns all business rules. Uses `Set` objects for allowed enum values: fast O(1) lookup and explicit about what values are accepted.
- `storage.js` — wraps all localStorage interactions. Every read and write goes through this module.
**This separation was the most important architectural decision of the project.** It means the persistence layer is swappable: connecting the frontend to a real backend only requires replacing `storage.js` with API calls. No other module needs to change.
 
The `normalizeImportedIncident()` function was added to handle bulk imports safely: instead of throwing on invalid records, it returns `null` for records that fail validation. The caller skips nulls. This prevents a single bad record in an import file from blocking the entire operation.
 
---
 
## Week 4 — Seed data
 
**Tags:** `ux` `testing`
 
A system like this is nearly impossible to evaluate without realistic data. I created 12 diverse seed incidents covering:
 
- All four teams (N1, N2, Infra, OT)
- All severity levels (Low, Medium, High, Critical)
- All states (New, In Analysis, In Progress, Pending Info, Resolved, Closed)
- Multiple incident types (IoT sensor failures, application errors, security alerts, network issues, hardware)
- Full timelines with multiple events per incident
Building this seed data also served as an integration test: it revealed three edge cases in the state machine that were fixed before the first release. Incidents with missing `asignadoA` (unassigned) needed special handling in the assignment view. Incidents in `Cerrada` state needed to be excluded from the technician inbox. And the timeline `by` field format needed to be standardized.
 
---
 
## Week 5 — Documentation system
 
**Tags:** `docs`
 
I built a dedicated documentation HTML page (`DOCUMENTATION/documentacion.html`) with tab-based navigation and a sticky sidebar TOC that highlights the active section on scroll. The goal was a documentation experience that works without any server or framework — open the file in a browser and it works.
 
The `app.js` in the documentation folder is separate from the main application's `app.js` — it only handles tab switching and TOC generation. This was intentional: the documentation should have zero dependency on the application logic.
 
---
 
## Week 6 — Open source preparation
 
**Tags:** `open-source` `docs` `release`
 
The project was restructured and documented for public release as part of Project 3. This involved:
 
- Writing a comprehensive `README.md` in English with deployment instructions for four platforms
- Writing `CONTRIBUTING.md` with code style guidelines, commit conventions, a skills matrix for contributors, and a detailed roadmap
- Creating this wiki with full developer documentation
- Answering 8 strategic analysis questions (`preguntas.md`) contextualizing the software within the fictional company TecnoPlanta S.A.
- Adding an MIT license and publishing the first release (v1.0.0)
**The most valuable insight from this phase:** documenting the system forced me to articulate decisions that had been implicit and undocumented. The process of writing the Architecture page revealed that the migration path to a backend had never been explicitly described, even though the code was designed for it. Writing it down made the design intention clear.
 
Documentation is not a post-hoc task — it is part of the design process.
 
---
 
## Next — v1.1 Backend API
 
**Tags:** `planned` `backend`
 
The next major milestone is replacing `localStorage` with a real backend. Planned stack:
 
- **Node.js + Express** for the REST API
- **PostgreSQL** for incident and user data
- **JWT** authentication with role claims
- **Object storage** (S3-compatible) for attachments
The frontend requires zero changes — only `storage.js` is replaced. This is the architectural payoff of the module separation done in Week 3.
 
See the [How to Add Features](How-to-Add-Features) page for the migration guide.
 
---

## Published on LinkedIn

This devlog has been published on LinkedIn as part of the open source release.

[View post on LinkedIn](https://www.linkedin.com/posts/laura-s%C3%A1nchez-manzanares-3b97b6404_smartlog-monitor-from-classroom-project-share-7451963957751304193-UIL4?utm_source=share&utm_medium=member_desktop&rcm=ACoAAGdYeb0BpOWMsTc67cgJ2XQPXRNsSNeH91A)

---
 
← [How to Add Features](How-to-Add-Features) · [Home](Home) →