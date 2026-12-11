Revisé el plan contra `ci.yml`, `compose.yaml` y `docs/traspaso-y-negocio.md`. Las citas cuadran: `ci.yml:19` es `fetch-depth: 0` y `ci.yml:21` es `setup-python@v5`; `compose.yaml:30`, `:40` y `:54` también, y la frase reemplazada está en `docs/traspaso-y-negocio.md:22`. Las inserciones en CI pasan el test de sangría. No pude contrastar la fuente de Vikunja v2.7.0 ni de n8n 1.64.0 porque no tengo acceso a red. Hay cuatro objeciones.

1. **El test del filtro acepta una consulta equivocada** (`plan.md:445-446`). Las dos expresiones regulares buscan `done = false` y `due_date < now` cada una por su lado. Por eso pasa `done = false || due_date < now`, que traería todas las tareas abiertas. También pasa si el constructor agrega `filter_include_nulls=true`, que mete como vencidas las tareas sin fecha. Así el correo informaría tareas que no están vencidas.
   **Corrección:** reemplazar el assert por
   `assert.deepEqual((p.queryParameters?.parameters ?? []).map((q) => [q.name, String(q.value).trim()]), [['filter', 'done = false && due_date < now']], 'queryParameters: exactamente filter «done = false && due_date < now»');`

2. **El test no fija las conexiones entre nodos** (`plan.md:481-483`, Tarea 2 en `plan.md:538`). La Tarea 2 pide una «cadena exacta», pero el test solo revisa que el correo no se alcance desde `Ids` sin pasar por un Filter.
   - Un arco directo `Tareas vencidas → Aviso`, o `Schedule Trigger → Tareas vencidas`, pasa el test igual, porque todo sigue siendo alcanzable.
   - En el primer caso se manda un correo por cada tarea, con `ids` indefinido, y se salta el `Filter`.

   **Corrección:** agregar al test `tareas-vencidas.json` lo siguiente:
   ```js
   const arcos = Object.entries(w.connections).flatMap(([o, s]) => (s.main ?? []).flatMap((r, k) => (r ?? []).map((c) => `${o}#${k}->${c.node}`))).sort();
   assert.deepEqual(arcos, ['Config#0->Tareas vencidas', 'Hay vencidas#0->Aviso', 'Ids#0->Hay vencidas', 'Schedule Trigger#0->Config', 'Tareas vencidas#0->Ids'].sort(), 'cadena exacta Schedule Trigger → Config → Tareas vencidas → Ids → Hay vencidas → Aviso');
   ```
   La Tarea 2 debe nombrar `Schedule Trigger` y `Ids` de forma literal; hoy solo se nombran `Tareas vencidas`, `Hay vencidas` y `Aviso`.

3. **El README no explica que el remitente se cambia fuera de `Config`** (`plan.md:461` y `plan.md:566`). El test obliga a que `Config` tenga solo `base_url` y `aviso_para`, y `fromEmail` queda como `REEMPLAZAR@example.cl` dentro del nodo `Aviso`. La Tarea 3 solo pide decir «qué reemplazar en `Config`».
   - Si el cliente no cambia el remitente, el SMTP rechaza el correo o lo envía con un remitente de un dominio ajeno (suplantación, falla de SPF/DMARC).
   - Nada lo comprueba.

   **Corrección:** que la Tarea 3 exija explicar que se reemplaza `fromEmail` en el nodo `Aviso` por una dirección autorizada en la credencial `vikunja-smtp`. Y agregar al grep de la Tarea 3 (`plan.md:649`): `&& grep -q fromEmail n8n/README.md`.

4. **El comando para crear el usuario no funciona tal cual y expone la clave** (`plan.md:627-629`).
   - **Ruta del binario:** la imagen `vikunja/vikunja:2.7.0` no trae `vikunja` en el PATH; el binario está en `/app/vikunja/vikunja` y la imagen no tiene shell. Escrito como `vikunja user create …`, el `exec` falla.
   - **Clave visible:** `--password <clave>` deja la clave en el historial del shell y en `ps`.

   **Corrección:**
   - Verificar `ENTRYPOINT` en el `Dockerfile` del tag `v2.7.0` y escribir el comando exacto: `docker compose exec app /app/vikunja/vikunja user create --username <usuario> --email <correo>`.
   - Sin `--password`, si `pkg/cmd/user.go@v2.7.0` la pide por terminal cuando falta (citar la línea). Si no la pide, que el README advierta borrar el historial y rotar la clave en el primer acceso.
   - Cambiar el grep de la Tarea 3 de `"user create"` a `"/app/vikunja/vikunja user create"`.

CRITICA: OBJECIONES
