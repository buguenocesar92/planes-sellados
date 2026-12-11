## Revisión de `n8n-umami-r6`, ronda 2

Lo implementado cumple el plan sellado. No hay cambios que pedir.

**Contraste del diff con el plan:**
- **Literales copiados tal cual:** `n8n/kit.json`, `n8n/test/workflows.test.mjs` (370 líneas, las 16 pruebas, incluida la propia del kit) y `n8n/workflows/resumen-semanal.json` son idénticos a los de las Tareas 1 y 2. Coinciden la cadena de nodos, la ventana `startOf('week')`, las comprobaciones `typeof` en `Métricas`, el único `Aggregate`, el correo con `reduce`, la credencial Header Auth `umami-api` y los ajustes (`active: false`, `saveData*: none`, `timezone: America/Santiago`).
- **`.github/workflows/ci.yml`:** solo agrega las 6 líneas del bloque exacto, después de `fetch-depth: 0` y antes de `setup-python`. No toca ninguna otra línea, así que no hay cambios fuera de alcance.
- **`n8n/README.md`:** trae lo que piden las Tareas 2 y 3:
  - las tablas de nodos y de endpoints con sus filas literales;
  - `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`;
  - la línea de versión mínima `n8n >= 1.64` con su evidencia de `n8n-nodes-base@1.64.0`;
  - el procedimiento del equipo con `team-view-only` y el aviso del cambio de dueño;
  - la frase «nunca se usa una clave de administrador» y la línea de «Descartados»;
  - la parte de 2FA y rotación, `errorWorkflow` y el aviso de licencia (Sustainable Use).
- **Commits:** son tres, con los mensajes literales del plan y sin atribución a IA. Todo cambio cae en `n8n/` o en el bloque autorizado de `ci.yml`. El commit de la Tarea 3 borra una línea, pero el README final conserva todo lo que exige la Tarea 2.

**Verificaciones (`verificacion.txt`, contrastadas con el diff):**
- **Tarea 1:** el rojo salió con código 1 por `ENOENT`, como esperaba el plan. El plan solo pide rojo en esa tarea; el verde lo cubre la Tarea 2. Por eso no repito el ítem de la revisión 1, que era una compuerta mecánica.
- **Tareas 2 y 3, y final:** `node --test` dio 16 aprobadas y 0 fallidas, con código 0. El JSON parsea, el `grep` de la fila del endpoint pasa y el `numstat` de `ci.yml` es 6/0. El `grep` de las secciones de la Tarea 3 pasa.
- **Escáneres y cierre:** `red-team-fuzzer` y `universal-pattern-detector` terminaron sin hallazgos. El log no tiene atribuciones y el árbol de `n8n` y `.github` está limpio.
- **Coherencia:** los resultados cuadran con el contenido del diff (por ejemplo, el README contiene exactamente lo que buscan los `grep`).

**Seguridad:**
- **Secretos:** no hay ninguno en el código. Las credenciales se referencian solo por nombre y los placeholders son `https://REEMPLAZAR` y `REEMPLAZAR@example.cl`.
- **SSRF:** la URL base es un literal en `Config` que fija quien instala, no un dato que entre desde fuera. El id de sitio pasa por `encodeURIComponent`, así que no hay inyección en la ruta.
- **Datos personales:** el correo lleva solo ids de sitio y conteos agregados (Ley 21.719).
- **Permisos:** la clave es de un usuario `view-only` con acceso a través de un equipo, sin alternativa de clave de administrador.

**Pendiente, fuera de esta revisión:** el plan deja al arquitecto el push y la corrida de `ci-github.sh` sobre el commit publicado.

VEREDICTO: APROBADO
