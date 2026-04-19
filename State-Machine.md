# State Machine
 
Every incident follows a controlled lifecycle. The application only allows valid transitions — attempting an invalid state change is rejected.
 
---
 
## States
 
| State | Description |
|---|---|
| `Nueva` | Incident has been created, not yet reviewed |
| `En análisis` | A technician has started reviewing it |
| `En progreso` | Active work is underway |
| `Pendiente de información` | Waiting for input from the reporter or a third party |
| `Resuelta` | Technician has applied a resolution; awaiting reporter confirmation |
| `Cerrada` | Reporter confirmed resolution, or supervisor force-closed |
 
---
 
## Transition Diagram
 
```
Nueva
  └─→ En análisis        (technician)
        └─→ En progreso   (technician)
              └─→ Resuelta (technician)
                    └─→ Cerrada (reporter confirms)
                    └─→ Cerrada (supervisor force-close)
                    └─→ Nueva   (supervisor reopens)
 
Any active state
  └─→ Pendiente de información (technician)
        └─→ En progreso         (technician, when info received)
```
 
---
 
## Transition Table
 
| From | To | Who can trigger | Notes |
|---|---|---|---|
| `Nueva` | `En análisis` | Technician | Technician picks up the incident |
| `En análisis` | `En progreso` | Technician | Active work has started |
| `En progreso` | `Pendiente de información` | Technician | Waiting for more info |
| `Pendiente de información` | `En progreso` | Technician | Info received, work resumes |
| `En análisis` / `En progreso` | `Resuelta` | Technician | Fix applied |
| `Resuelta` | `Cerrada` | Reporter | Reporter confirms the issue is resolved |
| `Resuelta` | `Cerrada` | Supervisor | Force-close without reporter confirmation |
| `Cerrada` | `Nueva` | Supervisor | Reopen if the issue recurs |
 
---
 
## Timeline Events
 
Every transition appends an event to the incident's `timeline` array. Common event types:
 
| Event | Triggered by |
|---|---|
| `creada` | Reporter creates the incident |
| `asignacion` | Supervisor assigns to a technician |
| `estado` | Any state transition |
| `comentario` | Any user adds a comment |
| `cierre_confirmado` | Reporter confirms close |
| `reapertura` | Supervisor reopens a closed incident |
 
> **The timeline is append-only.** No event is ever modified or deleted. This guarantees a complete, tamper-evident audit trail.
 
---
 
## Adding a New State
 
1. Add the state string to the `estadoSet` in `scripts/validation.js`
2. Add the allowed transition logic in `scripts/app.js`
3. Update this wiki page
4. Add a display style for the new state badge if needed
---
 
← [Data Model](Data-Model) · [Roles and Permissions](Roles-and-Permissions) →