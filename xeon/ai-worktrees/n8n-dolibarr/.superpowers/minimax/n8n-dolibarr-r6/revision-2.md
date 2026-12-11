No encontré nada que corregir. Revisé contra el plan el diff, los cuatro commits y `verificacion.txt`.

**Criterios de aceptación**
- **Tarea 1:** `n8n/kit.json` y `n8n/test/workflows.test.mjs` son copia literal del plan (409 líneas cada uno, contrastadas por bloques). El rojo quedó registrado con `exit=1` y el ENOENT sobre `n8n/workflows` que el plan esperaba. El mensaje del commit coincide con el del plan.
- **Tarea 2:** `n8n/workflows/prospecto-nuevo.json` cumple cada paso de la cadena:
  - Las nueve `typeVersion` coinciden con las fijadas en el plan.
  - El disparador corre cada 30 min y va directo a `Config`, que trae los cinco campos con `limite` numérico 100.
  - Los dos `HTTP Request` usan `GET` explícito, la credencial `httpHeaderAuth`/`dolibarr-api`, `sendQuery`/`keypair`, `mode=2`, `sortfield=t.rowid`, orden descendente, `limit` desde `Config` y `properties=id`, sin paginación.
  - El IF del 404 usa AND, con los ids, `leftValue` y `options` exactos que pide el plan.
  - Si es «sin prospectos» va a `No Op`; si es una falla real va a `Wait` de 1 min y al reintento sin `onError`.
  - La deduplicación es incremental con `Number($json.id)`, seguida de `Juntar ids`, de `¿Hay nuevos?` y del correo de texto con el asunto y el cuerpo exactos y `appendAttribution: false`.

  La CI de `.github/workflows/n8n.yml` es literal, con las acciones fijadas por SHA y `persist-credentials: false`. Las tres verificaciones salieron 0, incluida la de `npm pack`.
- **Tarea 3:** el README trae lo que pide el plan:
  - la forma de `$json.error` con las dos citas archivo:línea;
  - la sección `dolibarr-api` (activar el módulo API REST, usuario dedicado con «leer todos los terceros», generar la clave);
  - la prueba manual con un prospecto «sin comercial asignado»;
  - la retención: `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`;
  - `n8n >= 1.64` con su evidencia `n8n-nodes-base@1.64.0`;
  - la tabla de endpoints con la URL fijada del commit de Dolibarr;
  - las secciones «Descartados» y licencia.

  Las dos verificaciones salieron 0.
- **Tarea 4:** el commit `9b374e0` saca solo `.superpowers/minimax/n8n-dolibarr/plan.md` del árbol versionado. Las seis verificaciones finales salieron 0: escáneres sin hallazgos, `git ls-files .superpowers` vacío más `check-ignore`, tests 16/16 en verde, ninguna atribución a IA y árbol limpio en `n8n` y `.github`.

**Lo que dice `verificacion.txt` frente a lo que hay en el código:** la salida de cada test corresponde a lo que el JSON y el README hacen de verdad. Por ejemplo, las aserciones exactas del IF y del correo pasan con los valores que trae el diff.

**Seguridad:**
- Las credenciales van solo por nombre, sin secretos ni hosts literales; las URL salen de `Config` con `REEMPLAZAR`.
- La consulta pide solo el id (`properties=id`) y el correo lleva solo el conteo y el enlace al panel, en cumplimiento de la Ley 21.719.
- La CI tiene `permissions: contents: read`.
- No hay vectores de SSRF ni de inyección: el servidor no recibe entradas del cliente.

**Fuera de alcance:** el diff solo toca `n8n/`, `.github/workflows/n8n.yml` y el borrado que pide la Tarea 4.

**Observaciones menores (no bloquean):**
- `¿Hay nuevos?` usa `typeValidation: "strict"`. El plan no fija ese valor y funciona porque compara un número con un número.
- Si la deduplicación no deja ítems, n8n no ejecuta los nodos siguientes y no se envía correo. Ese es el comportamiento buscado.

VEREDICTO: APROBADO
