# How to Add Features
 
Step-by-step guides for the most common ways to extend SmartLog Monitor.
 
---
 
## Add a new incident state
 
1. Add the state string to the `estadoSet` Set in `scripts/validation.js`:
   ```javascript
   const estadoSet = new Set([
     "Nueva",
     "En analisis",
     "En progreso",
     "Pendiente de informacion",
     "Resuelta",
     "Cerrada",
     "Tu nuevo estado"   // ← add here
   ]);
   ```
 
2. Add the allowed transitions in `scripts/app.js` state machine logic (find where transitions are evaluated and add your new `from → to` case).
3. Update the [State Machine](State-Machine) wiki page.
4. Optionally add a badge color in `styles/main.css`.
---
 
## Add a new role
 
1. Add the role object to `config/policies.json`:
   ```json
   "nuevo-rol": {
     "label": "New Role",
     "description": "What this role does.",
     "visibility": "team",
     "menu": ["Menu Item 1", "Menu Item 2"],
     "permissions": {
       "create_incident": false,
       "export_data": false,
       "assign_incident": false,
       "change_priority": false,
       "change_category": false,
       "close_by_supervisor": false,
       "reopen_incident": false
     },
     "incident_actions": ["view", "comment"]
   }
   ```
 
2. Add a demo user with that role in `config/users.json`:
   ```json
   { "id": "newrole-user", "name": "Example User", "role": "nuevo-rol", "team": "N1" }
   ```
 
3. Add conditional rendering in `scripts/app.js` where role-specific views are built.
4. Update the [Roles and Permissions](Roles-and-Permissions) wiki page.
---
 
## Add a new incident field
 
1. Add the field to the incident creation form in `index.html`.
2. Add validation for the new field in `scripts/validation.js` — `validateIncidentInput()`.
3. Add normalization for the field in `normalizeImportedIncident()` in `validation.js`.
4. Update the [Data Model](Data-Model) wiki page.
---
 
## Migrate storage to a backend API
 
This is the primary architecture evolution step. The frontend needs **zero changes** beyond `storage.js`.
 
1. Build your API with the following endpoints:
   ```
   GET    /incidents          → returns Incident[]
   POST   /incidents          → creates incident, returns Incident
   PATCH  /incidents/:id      → updates incident (state, assignment, etc.)
   GET    /incidents/:id      → returns single Incident
   POST   /auth/login         → returns JWT
   GET    /audit              → returns global audit log
   ```
 
2. Replace each function in `scripts/storage.js` with a `fetch()` call:
   ```javascript
   export async function loadIncidents() {
     const res = await fetch('/api/incidents', {
       headers: { Authorization: `Bearer ${getToken()}` }
     });
     return res.json();
   }
   ```
 
3. Add JWT storage (use `sessionStorage` or an in-memory variable — avoid `localStorage` for tokens in production).
4. Add server-side permission validation — mirror the `policies.json` rules on the backend.
---
 
## Add automated tests
 
The project currently has no test suite — this is a great first contribution.
 
**Recommended setup:**
 
```bash
npm init -y
npm install --save-dev vitest
```
 
**Good starting points for `validation.js`:**
 
```javascript
import { validateIncidentInput, normalizeImportedIncident } from '../scripts/validation.js';
import { describe, it, expect } from 'vitest';
 
describe('validateIncidentInput', () => {
  it('rejects a title shorter than 4 characters', () => {
    const fd = new FormData();
    fd.set('titulo', 'AB');
    fd.set('descripcion', 'Long enough description here');
    fd.set('origen', 'Servidor');
    fd.set('severidad', 'Alta');
    fd.set('equipo', 'N1');
    const result = validateIncidentInput(fd);
    expect(result.ok).toBe(false);
  });
});
```
 
See [CONTRIBUTING.md](https://github.com/Laura3776/Proyecto-3-Un-c-digo-abierto-para-la-transformaci-n-digital/blob/main/CONTRIBUTING.md) for more on testing contributions.
 
---
 
← [Modules Reference](Modules-Reference) · [Devlog](Devlog) →