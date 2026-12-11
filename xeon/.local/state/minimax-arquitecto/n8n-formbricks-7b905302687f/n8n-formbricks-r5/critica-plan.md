El plan está revisado contra el código. Resultado: tiene objeciones. Los comandos de las Tareas 0 y 2 y el test de CI coinciden con el código real, pero hay huecos de cobertura y algunos tests que pasarían aunque el workflow fallara al ejecutarse.

**Lo que comprobé y está bien**
- El remoto `hefesto` existe (`.git/config:38-40`).
- `.gitignore` todavía no ignora `.superpowers/` (`.gitignore:1-3`).
- La imagen de Formbricks es la `6.0.2` (`compose.yaml:134`).
- En el `ci.yml` actual, el paso `Repositorio` va seguido de `Instalar herramientas` (`ci.yml:33-38`). La inserción YAML de la Tarea 2 cumple las sangrías y el orden que exige el test de CI.
- Las expresiones del correo de la Tarea 2 pasan la expresión regular de minimización y la lista blanca (`$json.ids`).

## Objeciones

1. **`formbricks.test.mjs` no corre en CI (plan:770-775).** Solo se añade `node --test n8n/test/workflows.test.mjs`. El contrato propio del kit (cadena de nodos, paginación, ventana, Limit) queda solo en local y una PR posterior puede romperlo sin que la CI lo detecte.
   - **Corrección:** añadir, justo después del paso del test y con la misma sangría, `      - run: node --test n8n/test/formbricks.test.mjs`. El test de CI lo admite: filtra por la línea exacta de `workflows.test.mjs` y solo revisa las líneas que van entre checkout y ese paso.

2. **La salida de `Juntar ids` no está fijada ni probada (plan:724).** El plan solo dice «agrega el campo `id` con nombre de salida `ids`». Si el Aggregate deja el nombre por defecto (`id`), `$json.ids.join` falla al ejecutarse y no sale ningún correo, pero los dos tests pasan.
   - **Corrección:** dar el `parameters` literal de Aggregate v1: `{"fieldsToAggregate":{"fieldToAggregate":[{"fieldToAggregate":"id","renameField":true,"outputFieldName":"ids"}]},"options":{}}`. Antes, el constructor debe confirmar esos nombres en `n8n-nodes-base@1.64.0`.
   - Añadir a `formbricks.test.mjs` un test que compruebe `fieldToAggregate === 'id'`, `renameField === true` y `outputFieldName === 'ids'`.

3. **La autenticación HTTP no se prueba entera (plan:641-642).** El test solo comprueba `credentials.httpHeaderAuth`. Si falta `genericAuthType: 'httpHeaderAuth'`, n8n no usa esa credencial y la petición sale sin `x-api-key`.
   - **Corrección:** añadir `assert.equal(h.parameters.authentication, 'genericCredentialType'); assert.equal(h.parameters.genericAuthType, 'httpHeaderAuth');`.
   - Añadir también `assert.equal(h.parameters.sendQuery, true)`: sin él, los `queryParameters` se ignoran, la consulta no filtra por fecha y el conteo cubre todo el historial.

4. **El disparador no se prueba (plan:686-687).** El horario de las 08:00, del que depende la ventana alineada, solo se comprueba con un `grep 08:00` sobre el README.
   - **Corrección:** añadir el test `const r = nodo('Cada día').parameters.rule.interval; assert.equal(r.length, 1); assert.equal(r[0].field, 'days'); assert.equal(Number(r[0].triggerAtHour), 8);`.
   - Añadir `settings.timezone` como requisito documentado en el README, o fijarlo en el JSON: sin zona horaria, «08:00» y `$now.startOf('hour')` dependen de cómo esté configurada la instancia del cliente.

5. **El asunto y el texto del correo no corresponden a lo que se mide (plan:729-730, 627-628).** Se filtra por `updatedAt` + `finished`. Una respuesta terminada hace días que se modifique dentro de la ventana (por ejemplo, editada por la API) cuenta como «terminada en las últimas 24 h».
   - **Corrección:** redactar el asunto como «respuestas terminadas con actividad en las últimas N h» y explicar esta semántica en el README.
   - Si César quiere «terminadas en la ventana» en sentido estricto, el plan debe decir en qué campo de la v2 queda registrado el término de una respuesta (y confirmarlo en la doc); si no existe, decirlo.
   - En el README, documentar también que paginar con `skip` ordenado por `updatedAt` puede saltarse ítems si una respuesta se actualiza durante la corrida.

6. **«Una salida por página» no tiene respaldo documental (plan:662, 730-732).** El «al menos» supone que el HTTP Request con paginación emite un ítem por página. Ese comportamiento no se cita en la doc y el test solo comprueba el texto de la expresión, no el resultado.
   - **Corrección:** marcarlo «verificar» y exigir que el constructor cite en el README la URL de docs.n8n.io «Pagination» o el código de `n8n-nodes-base@1.64.0` (`HttpRequestV3`) que lo confirma.
   - Si no se confirma, parar con `bloqueo.md`.

7. **No hay alternativa si falla el fetch (plan:198).** El remoto `hefesto` usa SSH (`git@github.com:…`), y el constructor puede no tener agente SSH. `origin` apunta al mismo repositorio por HTTPS (`.git/config:6-7`).
   - **Corrección:** si `fetch hefesto develop` falla, usar `fetch origin develop` y comprobar que `git rev-parse origin/develop` coincide con `hefesto/develop`, o parar con `bloqueo.md`. No dejarlo a criterio del constructor.

8. **La verificación de la v2 en 6.0.2 no es comprobable tal como está (plan:39-40).** «Changelog o `apps/web` del tag `v6.0.2`» no dice qué se registra. Además, la 6.0.2 trae `spicedb`/`hub` (`compose.yaml:275-287`), así que los permisos de las API keys pueden diferir de la doc genérica.
   - **Corrección:** exigir en el README la URL exacta del archivo de ruta del tag (`apps/web/modules/api/v2/management/responses/route.ts` o la que corresponda) y el tipo y alcance de la key en 6.0.2: solo lectura y un solo entorno. Sin esa URL, `bloqueo.md`.
   - Añadir a la Tarea 3 un `grep` que compruebe que esa URL del tag está en el README.

9. **Las citas del diagnóstico están desfasadas (plan:13).** `compose.yaml:136` es el `entrypoint` del servicio de migraciones y `:289` es `hub-migrate`, no la versión ni la API.
   - **Corrección:** citar `compose.yaml:134` para la imagen `6.0.2` y quitar o corregir `:289` y `docs/ODOO.md:13`.

10. **Pasos contradictorios en la Tarea 2 (plan:712-715).** El texto «Antes: `paginationCompleteWhen: other` … el resto de la paginación arriba» repite y mezcla el bloque literal, y el implementador puede leerlo como un segundo bloque de paginación.
    - **Corrección:** borrar desde «Antes:» hasta «arriba» y dejar solo el bloque JSON literal como fuente única.

11. **Falta precisar dónde va el webhook descartado (plan:743-745, 162-166).** Está bien que quede fuera de `kit.json` y de `workflows/`, pero ningún test ni `grep` comprueba que «Descartados» lo nombre.
    - **Corrección:** en la Tarea 3, añadir `grep -q responseFinished n8n/README.md`.

CRITICA: OBJECIONES
