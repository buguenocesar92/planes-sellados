**Revisión ronda 2: n8n-vikunja-r5**

Contrasté el diff con el plan sellado, tarea por tarea:

- **Tarea 1:** `n8n/kit.json` y `n8n/test/workflows.test.mjs` coinciden con el texto literal del plan (380 líneas, las mismas aserciones). El rojo está registrado con `exit=1`, y falla porque aún no existía `n8n/workflows`, que es lo que el plan esperaba.
- **Tarea 2:** `n8n/workflows/tareas-vencidas.json` cumple todo lo que pide el plan:
  - El nombre es `tareas-vencidas — Vikunja` y las `typeVersion` son las fijadas (1.2, 3.4, 4.2, 1, 2.2 y 2.1).
  - El disparo es diario a las 8 y la zona horaria es `America/Santiago`.
  - `Config` solo tiene los literales `base_url` y `aviso_para`.
  - La consulta es `GET …/api/v1/tasks`, sin query en la URL. El filtro va exacto en `queryParameters`.
  - La credencial `httpHeaderAuth` va solo por nombre (`vikunja-api`).
  - La paginación usa `page = $pageCount + 1` y `per_page = 50`. Para cuando `$pageCount >= x-pagination-total-pages` (sin `+1`), con tope de 50 páginas.
  - `Ids` es un Aggregate de `id` hacia `ids`, y el filtro `Hay vencidas` exige `ids.length > 0`.
  - El correo va en texto plano, con asunto fijo y sin la atribución de n8n. Los enlaces se arman como `base_url + '/tasks/' + i` y el separador está escapado: `join('\\n')`.
  - Los arcos entre nodos son exactamente los que pide el plan.
  - Las opciones de guardado están en el valor pedido: `active: false`, `saveData*: none` y `saveManualExecutions: false`.
  - El paso de CI está en `.github/workflows/ci.yml:21-24`, después de `fetch-depth: 0` y antes de `setup-python`, con la sangría correcta y sin `if` ni `continue-on-error`.
- **Tarea 3:** el README trae todo lo que el plan exige:
  - Las tablas de endpoint, con la URL fijada a `v2.7.0`, y de nodos.
  - `n8n >= 1.64` con la evidencia `n8n-nodes-base@1.64.0`.
  - Las dos credenciales, con los permisos mínimos y la rotación.
  - Crear el usuario con `/app/vikunja/vikunja user create`, sin `--password`, y el token `tasks`/`read_all` con fecha de expiración.
  - Que `fromEmail` se cambia en el nodo `Aviso`, cómo asignar `errorWorkflow` y la retención (`EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE=168`).
  - Que sin tareas vencidas no hay correo, la sección «Descartados» y el aviso de licencia (Sustainable Use).

  En `docs/traspaso-y-negocio.md:22` el cambio es exactamente la frase pedida, y va en el commit de esta tarea (`cbe6ef4`).
- **Tarea 4:** `verificacion.txt` tiene los cinco comandos de cierre con `exit=0`. Los tests dan 16 de 16 en verde, lo que concuerda con el JSON y el README del diff. No hay atribución a IA, el working tree está limpio y los dos escáneres salen sin hallazgos.
- **Seguridad:**
  - No hay secretos ni hosts literales; solo los marcadores `REEMPLAZAR` y `Bearer <token>`.
  - No hay SSRF: la URL base es un literal fijo en `Config`, que nunca lee datos de entrada.
  - El correo lleva solo ids y enlaces, nada de contenido de las tareas (cumple la minimización de la Ley 21.719).
  - El token es de solo lectura, de un usuario dedicado y con expiración.
- **Alcance:** solo cambian `n8n/`, `.github/workflows/ci.yml` y la frase permitida de `docs/`. Los tres commits tienen mensajes en español, sin atribución a IA y con el autor correcto.

La revisión 1 tenía dos observaciones de las compuertas automáticas. La de la Tarea 4 quedó resuelta: el cierre aparece como `tarea=final`. La de la Tarea 1 sigue sin un verde etiquetado con `tarea=1`, pero el plan solo pide el rojo para esa tarea y el verde completo aparece en las Tareas 2, 3 y en el cierre, así que no la cuento como pendiente.

No encontré nada que corregir.

VEREDICTO: APROBADO
