# Roles and Permissions
 
SmartLog Monitor uses **Role-Based Access Control (RBAC)**. Every user has exactly one role, which determines what they can see and what actions they can perform.
 
Roles are defined in `config/policies.json` — adding or modifying a role requires only a config change, not a code change.
 
---
 
## Role Overview
 
| Role | Label | Visibility scope | Primary purpose |
|---|---|---|---|
| `reportante` | Reporter | Own incidents only | Create and track incidents |
| `tecnico` | Technician | Team or assigned incidents | Work and resolve incidents |
| `supervisor` | Supervisor | Team incidents | Manage flow, priorities, assignments |
| `auditor` | Auditor | All incidents (read-only) | Audit, export, compliance |
| `admin` | Administrator | All incidents (read-only) | System configuration and user management |
 
---
 
## Permissions Matrix
 
| Permission | Reporter | Technician | Supervisor | Auditor | Admin |
|---|---|---|---|---|---|
| Create incident | ✓ | X | X | X | X |
| View incidents | Own | Team/Assigned | Team | All | All |
| Add comment | ✓ | ✓ | ✓ | X | X |
| Transition state | X | ✓ | X | X | X |
| Assign incident | X | X | ✓ | X | X |
| Change priority | X | X | ✓ | X | X |
| Change category | X | X | ✓ | X | X |
| Force close | X | X | ✓ | X | X |
| Confirm close | ✓ | X | X | X | X |
| Reopen incident | X | X | ✓ | X | X |
| Export data | X | X | X | ✓ | X |
| Manage users | X | X | X | X | ✓ |
 
---
 
## Role Details
 
### Reporter (`reportante`)
Creates incidents on behalf of their team. Can only see their own incidents. Receives the resolved incident back for confirmation — the loop closes when the reporter confirms or the supervisor force-closes.
 
**Menu:** Create Incident, My Incidents, Tracking
 
### Technician (`tecnico`)
Works on incidents assigned to them or belonging to their team. Drives the state machine forward. Can request reassignment if an incident is outside their competence.
 
**Menu:** Technical Inbox, States, Request Reassignment
 
### Supervisor (`supervisor`)
Controls the operational flow of their area. Assigns incidents to technicians, adjusts priorities and categories, and can close or reopen incidents. Key escalation point.
 
**Menu:** Assignments, Priorities, Closures, Reports
 
### Auditor (`auditor`)
Read-only access to all incidents across all teams. Can export the full dataset. Designed for quality assurance and compliance reviews.
 
**Menu:** Global Query, Traceability, Export
 
### Admin (`admin`)
Manages system configuration: users, teams, incident types, and system parameters. Has read access to all incidents but does not intervene in the operational flow.
 
**Menu:** Administration, Users, Permissions, Parameters
 
---
 
## Demo Users
 
| ID | Name | Role | Team |
|---|---|---|---|
| `rep-laura` | Laura Díaz | Reporter | N1 |
| `rep-carlos` | Carlos Méndez | Reporter | OT |
| `rep-maria` | María Torres | Reporter | Infra |
| `rep-luis` | Luis Vega | Reporter | N2 |
| `tec-ana` | Ana Ruiz | Technician | N1 |
| `tec-jose` | José Lira | Technician | Infra |
| `tec-diego` | Diego Rojas | Technician | N1 |
| `tec-paula` | Paula León | Technician | OT |
| `tec-sara` | Sara Nieto | Technician | N2 |
| `sup-marta` | Marta Gil | Supervisor | N1 |
| `sup-ivan` | Iván Pardo | Supervisor | OT |
| `sup-alma` | Alma Costa | Supervisor | Infra |
| `sup-noe` | Noé Salas | Supervisor | N2 |
| `aud-sofia` | Sofía Navas | Auditor | QA |
| `aud-bruno` | Bruno Arias | Auditor | QA |
| `adm-root` | Admin Root | Admin | Core |
 
---
 
## Security Note
 
> In the current demo, permission checks are enforced **client-side only**. In a production deployment, all actions must be re-validated on the server regardless of the UI role. The role claim from the JWT token must be the authoritative source of permissions — never the client.
 
---
 
← [State Machine](State-Machine) · [Modules Reference](Modules-Reference) →