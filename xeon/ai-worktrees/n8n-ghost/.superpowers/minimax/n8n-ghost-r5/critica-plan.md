Ya revisé el plan contra `ci.yml`, `compose.yaml`, `.gitignore` y `verificar.sh`. Casi todo cuadra; quedan dos objeciones.

## Lo que comprobé y está bien

- **CI:** `ci.yml:16-19` tiene `name:` antes de `uses:` en el checkout. Por eso el reordenamiento de la Tarea 2 es necesario: el test mide la sangría en la línea de `uses:`. Con la inserción indicada antes de `ci.yml:21`, el checkout, `setup-node`, `node-version` y `- run:` quedan todos en la sangría que el test exige.
  - El checkout del job `trivy` (`ci.yml:71`) no interfiere, porque `findIndex` toma la primera coincidencia.
- **Comillas de los comandos:** `verificar.sh:175` corre cada comando con `bash -c "$comando"`. Así, `\"\$(\x27Ventana\x27)\"` llega a Python como `$('Ventana')`, y el `$(git status …)` del cierre se expande bien.
- **Diagnóstico:** `compose.yaml:38` es Ghost 6.70.0 y `compose.yaml:72` es `/ghost/api/admin/site/`, como dice el plan.
- **Ventana y correo:**
  - La ventana alineada en UTC queda contigua para cualquier zona horaria.
  - Sin posts, `Split Out` no emite ítems y no se manda correo.
  - El correo pasa la lista blanca: `ids` y `fecha_*` están permitidos, y los valores de `Config` se descartan.
- **Secretos:** el test no dispara gitleaks. El patrón `-----BEGIN [A-Z ]*…` no cumple la clase `[ A-Z0-9_-]` de la regla de llave privada.

## Objeciones

1. **El test de la tabla de endpoints pasa sin la URL oficial de Ghost.**
   - El test (líneas 450-453 del plan) acepta cualquier fila que contenga `/ghost/api/content/posts` y alguna URL `https://` que no sea `docs.n8n.io`.
   - Una fila como `| https://REEMPLAZAR/ghost/api/content/posts/ | … |` lo cumple sin citar ninguna doc de Ghost.
   - El chequeo de la línea 441 también se satisface con cualquier `https://REEMPLAZAR` del README.
   - La Tarea 3 solo exige con grep `ghost.org/docs/webhooks`, no la doc de la Content API.
   - Además, la Tarea 2 (línea 676) pide las columnas «ruta, URL oficial y si pagina», pero el encabezado obligatorio es `| endpoint/evento | URL de la doc oficial de la app | versión |`. Es ambiguo.
   - **Corrección:** fijar esta fila literal en la Tarea 2:
     `| /ghost/api/content/posts/ | https://ghost.org/docs/content-api/#posts | Ghost 6.70.0 (pagina con meta.pagination.next, tope maxRequests: 10) |`
   - Y agregar esta verificación en las Tareas 2 y 3:
     `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-ghost-r5 2 'grep -qE "^\|[^|]*/ghost/api/content/posts/[^|]*\|[^|]*https://ghost\.org/docs/content-api" n8n/README.md'`
     (con `3` en la Tarea 3).

2. **La descripción literal de `kit.json` no coincide con el workflow.**
   - La descripción (línea 165) dice «resumen … con id, published_at y enlace al editor».
   - Pero el correo (pasos 6 y 7, líneas 546-557) solo agrega `ids` y enlaces. El `published_at` de cada post nunca aparece, solo el rango de la ventana en el asunto.
   - El constructor no puede arreglarlo: `kit.json` es literal y sus únicos cambios permitidos están enumerados (líneas 137-140). Un revisor del JSON construido lo marcará como incumplimiento.
   - **Corrección (sin tocar el correo):** cambiar el literal de la Tarea 1 a
     `"descripcion": "cron cada 30 min -> resumen al equipo con la ventana UTC (published_at) en el asunto y el id con enlace al editor de cada post publicado en ella"`.
   - Agregar en la Tarea 3 esta frase literal en el README: «El correo no lista el `published_at` de cada post: todos caen en la ventana indicada en el asunto.»
   - Comprobarla con `grep -qF "todos caen en la ventana indicada en el asunto" n8n/README.md` en la verificación de la Tarea 3.

CRITICA: OBJECIONES
