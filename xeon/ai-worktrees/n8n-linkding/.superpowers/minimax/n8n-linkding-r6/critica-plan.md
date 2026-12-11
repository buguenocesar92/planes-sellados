Revisé el plan contra el código real: `n8n/workflows/guardar-enlace.json`, `n8n/workflows/sin-etiquetar.json`, `.github/workflows/ci.yml` y `n8n/README.md`. Lo que el plan da por medido coincide con el código:
- `saveDataErrorExecution` falta en ambos workflows (`guardar-enlace.json:308-312`, `sin-etiquetar.json:258-262`).
- La validación actual es solo `startsWith('https://')` (`guardar-enlace.json:63`).
- La CI tiene el paso del contrato en `ci.yml:21-25`.
- El párrafo de retención está en `README.md:90-92`.

También cuadra la cuenta del rojo: 26 tests, 3 rojos y 23 verdes. La regex literal rechaza todos los casos de la lista. Los comandos de `verificar.sh` existen y el entrecomillado es correcto.

Objeciones:

1. **Tareas 2 y 3 se pisan en la misma fila del README.** El paso 7 de la Tarea 2 (`plan.md:846-847`) pide que la fila de `/api/bookmarks/` diga que no pagina. La Tarea 3 (`plan.md:901-902`) ubica esa fila por su texto inicial `` | `GET /api/bookmarks/` (`limit`, `offset` ``, que hoy está en `README.md:27`. Si la Tarea 2 ya cambió la fila, la Tarea 3 no la encuentra; si solo agregó texto, queda `offset` a medias. **Corrección:** quitar esa frase del paso 7 de la Tarea 2 y dejar el cambio solo en la Tarea 3.

2. **La fila de reemplazo de la Tarea 3 trae `| … |` literal.** Un implementador que copia al pie de la letra escribirá «…» y la fila quedará sin URL oficial ni versión. El test no lo detecta: `workflows.test.mjs` busca una fila que contenga `/api/bookmarks` y una URL que no sea de docs.n8n.io, y las filas de `/check/` y `POST` (`README.md:28-29`) ya la satisfacen. **Corrección:** dar la fila completa, por ejemplo: `` | `GET /api/bookmarks/` (`q=!untagged`, `limit=1`; respuesta `count`; sin paginar) | https://linkding.link/api/#bookmarks | linkding 1.47.0 | ``. Agregar al grep de la Tarea 3: `! grep -q '| … |' n8n/README.md`.

3. **El README seguirá recomendando el modo de fecha, que el plan prohíbe.** `README.md:17-18` sugiere «`removeItemsUpToStoredIncrementalKey` o `removeItemsUpToStoredDate`». Eso contradice la regla de `plan.md:168` («Nunca el modo de fecha»), y la Tarea 3 no lo toca. El criterio de `plan.md:928-929` dice que esa contradicción da CAMBIOS en la revisión. **Corrección:** en la Tarea 3, dentro de «## Versión mínima de n8n», dejar solo `removeItemsUpToStoredIncrementalKey` por id numérico, explicar por qué no se usa el de fecha, y agregar al grep `! grep -q removeItemsUpToStoredDate n8n/README.md`.

4. **«Qué reemplazar en `Config`» no incluye la nueva asignación.** `README.md:69-73` lista solo `base_url` y `aviso_para`. La Tarea 3 exige que aparezca `url_permitida_regex` en algún lugar del README, no en esa lista, que es justo donde el cliente mira tras importar. Si no la cambia, el filtro queda con `REEMPLAZAR\.example` y responde 422 a todo; falla cerrado, así que no es un hueco de seguridad, pero el kit queda inútil. **Corrección:** en la Tarea 3, agregar a esa lista un punto `url_permitida_regex` (solo `guardar-enlace`) que explique reemplazar `REEMPLAZAR\.example` por el dominio escapado. Agregar al grep: `grep -A8 "Qué reemplazar en" n8n/README.md | grep -q url_permitida_regex`.

5. **El test SSRF no amarra lo que valida el IF con lo que se envía a linkding (zona sensible).** `linkding-ssrf.test.mjs` exige que las llamadas HTTP solo se alcancen por la salida verdadera del IF, pero permite meter nodos intermedios: `set` está en la lista blanca de tipos. Un `Set` entre `URL permitida` y `Verificar enlace` podría reescribir `body.url`, y `Verificar enlace` consultaría la URL ya cambiada (`={{ $json.body.url }}`) sin que ningún test falle. El `POST` lee de `Config` y queda protegido; el `GET /check/` no, y en linkding también obtiene metadatos de la URL. **Corrección:** agregar al literal, en el test «ninguna llamada a la API…», `assert.deepEqual(verdadero.map((c) => c.node), [check.name])`, donde `check` es el HTTP cuya `url` termina en `/check/`. Así la salida verdadera del filtro va directo a `Verificar enlace`.

6. **Menor: la primera línea del README queda incompleta.** `README.md:4` dice que los workflows «no guardan ejecuciones exitosas»; tras la Tarea 2 tampoco guardan las fallidas. **Corrección:** en la Tarea 3, cambiar a «no guardan ejecuciones exitosas ni fallidas (`saveDataSuccessExecution` y `saveDataErrorExecution: "none"`)».

CRITICA: OBJECIONES
