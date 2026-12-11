## Revisión ronda 2 — `n8n-metabase-r5`

**Qué revisé y qué encontré conforme**

- **Los dos ítems de la revisión 1 están corregidos.** `verificacion.txt` ya tiene la Tarea 1 en verde (`exit=0`, línea 555) y la Tarea 4 en verde (`exit=0`, línea 657).
- **El test es el literal del plan.** `n8n/test/workflows.test.mjs` coincide línea a línea con el bloque de la Tarea 1 (plan:165-476).
- **`kit.json` es el literal del plan**, con `"clase": "salud"`.
- **El rojo de la Tarea 1 es real.** Falló por `saveDataErrorExecution` (línea 17 de `verificacion.txt`), y el diff confirma que `salud.json` no tenía ese campo antes del cambio.
- **`salud.json` cumple las reglas del plan:**
  - Las dos comprobaciones `HTTP Request` tienen `continueErrorOutput`, y su salida de error llega a `Wait` o al correo.
  - El correo sale tanto por la rama falsa del `If` como por la salida de error de la segunda comprobación.
  - `toEmail` y `fromEmail` son exactos, la credencial `metabase-api` va solo por nombre y no hay host literal.
  - `Config` tiene solo literales y va justo después del disparador.
  - `saveDataErrorExecution: none` está presente.
- **CI:** `.github/workflows/ci.yml:15-21` tiene checkout → `setup-node@v4` con Node 22 → `node --test`, sin `if` ni `continue-on-error`.
- **Seguridad:** no hay secretos, SSRF ni credenciales en la query.
- **Alcance:** los commits tocan solo `n8n/`, no tienen atribución a IA y el working tree está limpio.

## CAMBIOS

1. **`n8n/README.md:8-9`: el README recomienda el modo de fecha, que el plan r5 prohíbe.** El texto actual dice: «Si se agregan workflows con `Remove Duplicates` entre ejecuciones, usar los modos de un solo valor (incremental o de fecha)». El plan dice «**Nunca** el modo de fecha: pierde ítems que califican con una fecha menor a la guardada» (plan:99-100, plan:24-27), y la Tarea 3 pide actualizar en el README el modo de deduplicación (plan:33). Si un cliente sigue esta guía, puede perder avisos.

   **Corrección:** reemplazar esas líneas por:

   > Si se agregan workflows con `Remove Duplicates` entre ejecuciones, solo en avisos de clase `nuevo` y en modo incremental (`logic: removeItemsUpToStoredIncrementalKey`, `incrementalDedupeValue` = `{{ $json.id }}` con id numérico creciente). Nunca «Value Is New», porque en n8n < 2.49 falla en todas las ejecuciones al llenarse su historial. Nunca el modo de fecha, porque pierde ítems que califican con una fecha menor a la guardada. Un aviso de estado es un resumen periódico sin deduplicar.

   Después hay que anexar de nuevo la verificación de la Tarea 3 y la final.

VEREDICTO: CAMBIOS
