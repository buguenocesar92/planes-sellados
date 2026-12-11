## Revisión del r7 de `n8n-paperless`

La implementación cumple las tres tareas del plan y la verificación local. Lo apruebo. Queda un paso que no es del constructor: correr `ci-github.sh` en GitHub, que toca al arquitecto después del push.

### Contraste con el plan

**Tarea 1:**
- `n8n/kit.json` coincide con el literal del plan: agrega `clase: nuevo` y `clase: estado`, y la nueva descripción ya no menciona título ni etiquetas.
- El diff de `n8n/test/workflows.test.mjs` reproduce el literal sellado, incluida la corrección de la sangría del paso de checkout (`:494-497`). No relajó ninguna aserción.
- El test en rojo está registrado antes del commit: 5 fallos (`not ok` 2, 8, 13, 19 y 24), exactamente los que nombra el plan. El comando que exige esos 5 motivos sale con 0.

**Tarea 2:**
- **`documento-nuevo.json`:**
  - La consulta usa `ordering=-id` y `fields=id,added`.
  - El campo `aviso_de` pasó a llamarse `remitente`, y `fromEmail` ahora lee `Config.remitente`.
  - Se agregó `saveDataErrorExecution: none`.
  - El nodo `Preparar aviso` tiene el id, la posición `[1320,0]`, las dos asignaciones con sus UUID y `options: {}` que pide el plan, sin `includeOtherFields`.
  - El correo se movió a `[1540,0]` y queda conectado así: `Quitar ya avisados` → `Preparar aviso` → `Avisar documento nuevo`.
  - El texto del correo es el literal, sin `title` ni `tags`. El asunto no cambió.
- **`sin-clasificar.json`:** tiene los mismos cambios de `remitente`, `fromEmail` y `saveDataErrorExecution`.
- **`n8n/README.md`:** están todos los reemplazos y agregados del plan:
  - fila de `ordering=-id` después de la línea 29;
  - cita de `is_tagged` reescrita sin la palabra prohibida;
  - línea 64 con `remitente`;
  - bloque de retención con `EXECUTIONS_DATA_MAX_AGE=168`;
  - viñeta de `deduplication-helper.js` con `PAPERLESS_TASK_WORKERS=1`;
  - párrafo de minimización sin título ni etiquetas.

**Tarea 3:** el commit `1d89d74` saca solo `.superpowers/minimax/n8n-paperless/plan.md` del índice. La verificación confirma que el archivo sigue en disco y que no queda nada de `.superpowers` en el control de versiones.

**Tarea final:**
- Los 26 tests pasan.
- No hay atribución a IA en los commits.
- El working tree de `n8n` y `.github` está limpio.
- `red-team-fuzzer` y `universal-pattern-detector` dan 0 hallazgos.

### Desvío del literal del README (justificado, no bloquea)
En `n8n/README.md:77-78` el texto «Save failed production executions» quedó en una sola línea. El literal del plan lo partía en dos (`«Save failed production` / `executions»`), y así la propia comprobación `grep -q "Save failed production executions"` del plan no podía pasar. El primer intento quedó registrado con salida 1 y el segundo con 0, y `verificacion.txt` se mantuvo de solo anexar. El contenido es el mismo; el defecto estaba en el plan, no en la implementación.

### Seguridad y alcance
- No hay secretos, hosts literales ni correos reales: todo usa `REEMPLAZAR` o `REEMPLAZAR@example.cl`.
- Las credenciales se referencian solo por nombre.
- Lo único que llega al correo es el id, `added_at` y el enlace armado desde `Config`. La consulta ya no trae a n8n datos personales del título ni de las etiquetas.
- No se tocó nada fuera de `n8n/` ni del índice de `.superpowers`, y `ci.yml` no cambió.
- Los mensajes de los tres commits son los literales del plan.

VEREDICTO: APROBADO
