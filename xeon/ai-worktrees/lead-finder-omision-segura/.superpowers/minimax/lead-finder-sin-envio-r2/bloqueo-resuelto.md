# Bloqueo: revisión 2, ítem 2 (`frontend/src/layoutOverflow.test.ts:56`)

La revisión pide restaurar `expect(views.length).toBeGreaterThan(20)` porque «las 21 vistas actuales aún cumplen
el umbral original». La premisa es falsa: `frontend/src/views` tiene hoy **19** archivos `.tsx` que no son test
(22 en `ef02262^` menos `Campaigns.tsx`, `CampaignDetail.tsx` y `CampaignEdit.tsx`, borrados por la Tarea 4).

Evidencia (salida real de la verificación de la Tarea 4 con el umbral restaurado, en `verificacion.txt`):

```
FAIL  src/layoutOverflow.test.ts > ninguna rejilla con tabla deja la columna sin acotar > encuentra las vistas
AssertionError: expected 19 to be greater than 20
Test Files  1 failed | 58 passed (59)
Tests  1 failed | 522 passed (523)
```

Con 19 vistas, `toBeGreaterThan(20)` no puede pasar sin agregar vistas (fuera de alcance). Se revirtió ese
cambio; el umbral queda en `> 15` hasta que el arquitecto decida (p. ej. `toBeGreaterThan(18)`, que conserva el
sentido original de «todas las vistas menos las retiradas»). El ítem 1 sí se corrigió y commiteó.

## RESUELTO (arquitecto, 3-dic-2026)

El umbral pasa a `toBeGreaterThan(18)` (19 vistas reales menos 1), en 1bb67f6; la revisión suponía 21 vistas.
