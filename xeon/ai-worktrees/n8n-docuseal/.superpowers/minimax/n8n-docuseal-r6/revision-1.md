**Revisión `n8n-docuseal-r6`, ronda 1: no encontré cambios que pedir.** No ejecuté nada: revisé el diff, el plan y `verificacion.txt` contrastándolos entre sí.

**Lo que coincide con el plan**
- **Tarea 1:** `n8n/kit.json` y `n8n/test/workflows.test.mjs` son copia literal del plan (441 líneas). La prueba en rojo quedó anotada con salida 1, y falla por lo que tiene que fallar: la carpeta de workflows vacía, sin README y sin el paso en CI.
- **Tarea 2:**
  - `n8n/workflows/docuseal-eventos.json` sigue la cadena fija nodo por nodo: Webhook v2 en POST con autenticación por cabecera, Config solo con valores fijos de `REEMPLAZAR`, el Switch v3.2 con tres reglas y sin salida de respaldo, los tres Set «Extraer» v3.4 y el Correo v2.1 en texto.
  - Cada evento toma el id del envío del campo correcto: `data.id` en `submission.*` y `data.submission_id` en `form.declined`.
  - El correo usa solo `submission_id`, `estado` y `enlace_panel`, y las credenciales van solo por nombre (`smtp`, `httpHeaderAuth`).
  - Los ajustes también cumplen: `active: false`, `saveDataSuccessExecution` y `saveDataErrorExecution` en `none`, `saveManualExecutions: false`, sin `staticData` ni `meta.instanceId`.
  - En `.github/workflows/ci.yml` el bloque de pasos coincide con el literal y el resto del archivo no cambió.
  - La comprobación previa del Paso 0 (el código de DocuSeal en la etiqueta 3.3.2) terminó con salida 0 e imprimió `DOCUSEAL-3.3.2 OK`.
- **Tarea 3:** el README trae todo lo que el plan pide:
  - la tabla de eventos con URL oficial de DocuSeal y las filas literales de la ruta `/submissions/<id>` y de la cabecera secreta;
  - la tabla de nodos con sus `typeVersion`, y `n8n >= 1.64` respaldado por `n8n-nodes-base@1.64.0`;
  - la retención (`EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE=168`) y la explicación de «Save failed production executions»;
  - la entrega «al menos una vez» con `onReceived`, el riesgo y permiso mínimo de cada credencial, la sección «Descartados» y el aviso de la Sustainable Use License.
- **Tarea 4:** el plan salió del índice con un commit sin pathspec (`690efa5`). Las comprobaciones de cierre anotadas en `verificacion.txt` (test final 20/20, sin trailers de IA, árbol limpio, `.superpowers` fuera del índice) salieron en 0, y el diff es consistente con ellas.

**Seguridad**
- No hay secretos, hosts ni correos reales en el código.
- El webhook está autenticado.
- No hay `HTTP Request`, así que no hay riesgo de que el servidor llame a una URL que decida otro (SSRF).
- El destinatario es fijo (`Config.aviso_para`) y ningún Set copia el resto del payload.
- Los dos escáneres (`red-team-fuzzer` y `universal-pattern-detector`) salieron sin hallazgos.

**Alcance:** el diff toca solo `n8n/`, `.github/workflows/ci.yml` y la salida del plan del índice. `archivos.txt` lista archivos fuera de `n8n/`, pero el diff no los modifica.

**Pendiente:** la objeción menor (6), validar que el id sea numérico antes del correo, sigue sin decidir. El plan la deja en tus manos para una ronda `-r7`, así que no la cuento como cambio.

VEREDICTO: APROBADO
