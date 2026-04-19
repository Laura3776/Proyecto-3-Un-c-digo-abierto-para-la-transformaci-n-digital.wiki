# Architecture
 
## Current Architecture (v1 — demo)
 
SmartLog Monitor is a **client-side single-page application** built with vanilla HTML, CSS, and JavaScript. It requires no build step, no framework, and no backend.
 
```
Browser
  └── index.html                  (entry point, all views rendered here)
       ├── scripts/app.js          (main logic: state, events, rendering)
       ├── scripts/main.js         (navigation, UI helpers)
       ├── scripts/storage.js      (localStorage read/write)
       ├── scripts/validation.js   (input validation and sanitization)
       └── config/*.json           (seed data and role policies, fetched at load)
```
 
### Design principles
 
- **No framework, no build tool** — open `index.html` in a browser and it works. Any developer can read and modify it without setup overhead.
- **Separation of concerns** — persistence is isolated in `storage.js`, validation in `validation.js`. The rest of the application calls these modules and does not interact with storage directly.
- **Configuration-driven roles** — permissions and menus are defined in `config/policies.json`, not hardcoded in JavaScript.
---
 
## Target Architecture (v2 — production)
 
The frontend is architecturally ready for a backend migration. Replacing `storage.js` with API calls is the only change needed on the frontend side.
 
```
Client (Browser)
  └── SPA (current frontend, unchanged)
        │
        ├── REST API (Node.js / FastAPI)
        │     ├── GET/POST  /incidents
        │     ├── PATCH     /incidents/:id
        │     ├── POST      /auth/login
        │     └── GET       /audit
        │
        ├── PostgreSQL           structured incident + user data
        ├── Object Storage       attachments (S3-compatible)
        └── Auth service         JWT + optional 2FA
```
 
### Migration path
 
1. Build the REST API (Node.js or Python FastAPI recommended)
2. Replace the functions in `scripts/storage.js` with `fetch()` calls
3. Add JWT-based authentication (replace the demo user selector)
4. Move attachments to object storage with signed URLs
5. Add server-side permission validation (mirror the client-side RBAC)
> **No changes needed** to `validation.js`, `app.js`, or any UI component.
 
---
 
## Project Structure
 
| Path | Description |
|---|---|
| `index.html` | Application entry point |
| `scripts/app.js` | Core application logic |
| `scripts/main.js` | Navigation and UI utilities |
| `scripts/storage.js` | Persistence layer — swap this for backend migration |
| `scripts/validation.js` | All business rules and input validation |
| `styles/main.css` | Application stylesheet (CSS custom properties) |
| `config/incidents_seed.json` | 12 realistic seed incidents |
| `config/policies.json` | Role definitions and permissions matrix |
| `config/users.json` | Demo users |
| `pages/equipo.html` | Team and project context page |
| `DOCUMENTATION/documentacion.html` | Full functional and academic documentation |
 
---
 
← [Home](Home) · [Data Model](Data-Model) →