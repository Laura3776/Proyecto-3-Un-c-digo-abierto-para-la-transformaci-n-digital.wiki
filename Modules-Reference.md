# Modules Reference
 
SmartLog Monitor is organized into small, focused modules. This page documents the public API of each module.
 
---
 
## storage.js
 
Handles all persistence. Currently wraps `localStorage`. **This is the only module that needs to change when migrating to a backend.**
 
### `loadIncidents()`
 
```javascript
/**
 * Loads all incidents from storage.
 * @returns {Incident[]} Array of incidents. Returns [] on error or empty storage.
 */
export function loadIncidents()
```
 
### `saveIncidents(incidents)`
 
```javascript
/**
 * Persists the full incident array to storage.
 * @param {Incident[]} incidents - The complete list of incidents to save.
 * @returns {void}
 */
export function saveIncidents(incidents)
```
 
### `clearIncidents()`
 
```javascript
/**
 * Removes all incidents from storage. Admin action — use with caution.
 * @returns {void}
 */
export function clearIncidents()
```
 
### `exportIncidents(incidents)`
 
```javascript
/**
 * Serializes incidents to a JSON string with version metadata.
 * @param {Incident[]} incidents - Incidents to export.
 * @returns {string} JSON string ready for download or clipboard.
 */
export function exportIncidents(incidents)
```
 
Output format:
```json
{
  "version": 1,
  "generatedAt": "2026-02-24T10:00:00.000Z",
  "incidents": [ ... ]
}
```
 
### `importIncidentsFromText(text)`
 
```javascript
/**
 * Parses incidents from an exported JSON string.
 * @param {string} text - JSON string in the export format.
 * @returns {Incident[]} Parsed incident array.
 * @throws {Error} If the format is invalid or the incidents array is missing.
 */
export function importIncidentsFromText(text)
```
 
---
 
## validation.js
 
All input validation and normalization logic. Business rules live here — not in event handlers.
 
### `validateIncidentInput(formData)`
 
```javascript
/**
 * Validates incident form data before submission.
 * @param {FormData} formData - Raw form data from the incident creation form.
 * @returns {{ ok: boolean, message?: string, value?: object }} 
 *   ok=true with value on success; ok=false with message on validation error.
 */
export function validateIncidentInput(formData)
```
 
**Validation rules applied:**
 
| Field | Rule |
|---|---|
| `titulo` | Minimum 4 characters after trimming |
| `descripcion` | Minimum 10 characters |
| `origen` | Must be in: `Servidor`, `Red`, `Aplicacion`, `IoT`, `Usuario` |
| `severidad` | Must be in: `Baja`, `Media`, `Alta`, `Critica` |
| `prioridad` | Must be in: `Baja`, `Media`, `Alta`, `Critica` (defaults to `Media`) |
| `categoria` | Must be in: `General`, `Red`, `Aplicacion`, `Seguridad`, `Hardware` (defaults to `General`) |
| `equipo` | Must be in: `N1`, `N2`, `Infra`, `OT` |
 
### `normalizeImportedIncident(raw)`
 
```javascript
/**
 * Normalizes a raw imported incident object.
 * Applies defaults for optional fields and validates required ones.
 * @param {object} raw - Raw incident object from an import file.
 * @returns {Incident|null} Normalized incident, or null if required fields are invalid.
 */
export function normalizeImportedIncident(raw)
```
 
Returns `null` (silent skip) if any required field is invalid. This prevents corrupt data from entering storage during bulk imports.
 
---
 
## main.js
 
UI utilities loaded on all pages.
 
### Menu toggle
 
Toggles the `.open` class on `#mainNav` when `#menuBtn` is clicked. Used for mobile navigation.
 
### Copy buttons
 
All elements with class `.copy-btn` get a click handler that copies the value of their `data-copy` attribute to the clipboard and temporarily shows "Copiado" as feedback.
 
---
 
## app.js (documentation page)
 
Handles tab switching and TOC generation in `DOCUMENTATION/documentacion.html`. Not related to the main application logic.
 
### `applyTab(tab)`
 
Switches the active documentation tab, hides/shows panels, rebuilds the TOC, and scrolls to top.
 
### `buildToc(tab)`
 
Generates anchor links in `#docToc` for all `h2` elements visible in the active tab panel.
 
---
 
← [Roles and Permissions](Roles-and-Permissions) · [How to Add Features](How-to-Add-Features) →