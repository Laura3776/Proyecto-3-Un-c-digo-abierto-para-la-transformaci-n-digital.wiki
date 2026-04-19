# Data Model
 
## Incident Object
 
Every incident is stored as a JSON object with the following schema:
 
```json
{
  "id": "INC-SEED-001",
  "titulo": "Error 500 en portal de clientes",
  "descripcion": "Al autenticar usuarios externos aparece error 500 intermitente.",
  "origen": "Aplicacion",
  "severidad": "Alta",
  "categoria": "Aplicacion",
  "prioridad": "Alta",
  "equipo": "N1",
  "reportanteId": "rep-laura",
  "asignadoA": "tec-ana",
  "adjunto": "captura-error-500.png",
  "estado": "En progreso",
  "creadaEn": "2026-02-18T08:15:00.000Z",
  "cerradaEn": null,
  "timeline": [
    {
      "at": "2026-02-18T08:15:00.000Z",
      "event": "creada",
      "detail": "Incidencia reportada",
      "by": "reportante:rep-laura"
    },
    {
      "at": "2026-02-18T08:21:00.000Z",
      "event": "asignacion",
      "detail": "Asignada a tec-ana",
      "by": "supervisor:sup-marta"
    }
  ]
}
```
 
### Field reference
 
| Field | Type | Allowed values | Required |
|---|---|---|---|
| `id` | string | UUID or `INC-XXX` format | ✓ |
| `titulo` | string | min 4 characters | ✓ |
| `descripcion` | string | min 10 characters | ✓ |
| `origen` | enum | `Servidor` `Red` `Aplicacion` `IoT` `Usuario` | ✓ |
| `severidad` | enum | `Baja` `Media` `Alta` `Critica` | ✓ |
| `categoria` | enum | `General` `Red` `Aplicacion` `Seguridad` `Hardware` | ✓ (defaults to `General`) |
| `prioridad` | enum | `Baja` `Media` `Alta` `Critica` | ✓ (defaults to `Media`) |
| `equipo` | enum | `N1` `N2` `Infra` `OT` | ✓ |
| `reportanteId` | string | User ID from `users.json` | ✓ |
| `asignadoA` | string | Technician user ID, or `""` | ✓ |
| `adjunto` | string | Filename, or `""` | ✓ |
| `estado` | enum | See [State Machine](State-Machine) | ✓ |
| `creadaEn` | ISO 8601 | Timestamp | ✓ |
| `cerradaEn` | ISO 8601 or `null` | Timestamp when closed | ✓ |
| `timeline` | array | Array of timeline events | ✓ |
 
---
 
## Timeline Event Object
 
The `timeline` array is **append-only** — entries are never modified or deleted.
 
```json
{
  "at": "2026-02-18T09:00:00.000Z",
  "event": "estado",
  "detail": "En progreso",
  "by": "tecnico:tec-ana"
}
```
 
| Field | Description |
|---|---|
| `at` | ISO 8601 timestamp of the event |
| `event` | Event type identifier (e.g. `creada`, `asignacion`, `estado`, `comentario`, `cierre_confirmado`) |
| `detail` | Human-readable description of the event |
| `by` | Actor in format `"role:userId"` — e.g. `"supervisor:sup-marta"` |
 
---
 
## User Object
 
Defined in `config/users.json`.
 
```json
{
  "id": "tec-ana",
  "name": "Ana Ruiz",
  "role": "tecnico",
  "team": "N1"
}
```
 
| Field | Allowed values |
|---|---|
| `role` | `reportante` `tecnico` `supervisor` `auditor` `admin` |
| `team` | `N1` `N2` `Infra` `OT` `QA` `Core` |
 
---
 
## Storage Format
 
When exported via `storage.js`, incidents are wrapped with metadata:
 
```json
{
  "version": 1,
  "generatedAt": "2026-02-24T10:00:00.000Z",
  "incidents": [ ... ]
}
```
 
This format is also expected on import — `importIncidentsFromText()` will throw if the `incidents` array is missing.
 
---
 
← [Architecture](Architecture) · [State Machine](State-Machine) →