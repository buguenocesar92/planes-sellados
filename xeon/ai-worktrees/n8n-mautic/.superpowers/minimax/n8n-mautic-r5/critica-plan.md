Revisé el plan contra el repo. Las citas del diagnóstico son correctas: `compose.yaml:3,23,33,41`, `config/nginx.conf:10`, `README.md:1-45` sin mención de `/api` y `docs/PRODUCTO-Y-STACK.md:14`. `verificar.sh` corre el comando con `bash -c` desde la raíz del repo, así que las mutaciones y los `--rojo` funcionan como dice el plan. Las objeciones siguientes son casos en que el workflow puede quedar mal y el test pasar igual, más un riesgo de seguridad.

1. **No se comprueba que el disparador coincida con la ventana.** El test del kit (`plan.md:441-508`) no revisa la regla del `Schedule Trigger` ni los valores de `Config`. Un disparador cada 24 h con `ventana_horas: 1` pasa el test y pierde 23 de cada 24 horas de bajas sin dar error. Con `limite: 5000` o `ventana_horas: "1"` (texto) también pasa.
   **Corrección:** agregar al test específico del kit:
   - `rule.interval[0]` con `field: 'hours'`, `hoursInterval: 1` y `triggerAtMinute: 0`. Hay que confirmar la forma exacta en scheduleTrigger 1.2.
   - En `Config`, exactamente `url_base` = `'https://REEMPLAZAR'`, `aviso_para` = `'REEMPLAZAR@example.cl'`, `ventana_horas` = número `1` y `limite` = entero entre 1 y el máximo documentado.

2. **Un `Filter` invertido o vacío pasa el test.** La comprobación (`plan.md:480-506`) solo busca expresiones regulares dentro de `JSON.stringify(parameters)`. Un operador `boolean false`, una segunda condición con `combinator: 'or'` o la expresión en `rightValue` pasan igual.
   **Corrección:** exigir `conditions.conditions.length === 1`, `combinator: 'and'`, `operator.type === 'boolean'` y `operator.operation === 'true'`, y que la expresión esté en `leftValue`.

3. **El `IF «Hay bajas»` no se prueba.** Si la condición es `< 0` o `ids.length === 0`, nunca sale un correo y todo queda en verde.
   **Corrección:** exigir que `leftValue` sea `={{ $json.ids.length }}`, `operator` `{type:'number', operation:'gt'}` y `rightValue` `0`, o la forma equivalente que use if 2.2 y que se confirme en el paquete.

4. **Fallas silenciosas en el `HTTP Request`, sin cubrir en el test:**
   - Con `options.response.response.fullResponse: true` el cuerpo queda dentro de `body`. `Lista` lee `$json.contacts` como `undefined`, entrega `[]` y nunca hay aviso.
   - El parámetro `start` de la paginación puede quedar como `type: 'body'`. Así nunca avanza y la página 1 se repite 50 veces.
   - Con `genericAuthType` distinto de `httpBasicAuth`, la autenticación falla.

   **Corrección:** en el test del kit, `fullResponse` distinto de `true`, `genericAuthType === 'httpBasicAuth'`, `Object.keys(credentials)` igual a `['httpBasicAuth']`, y el parámetro `start` con `type === 'qs'`. El punto 4 de la Tarea 2 debe escribir `type: qs` de forma explícita.

5. **Basic Auth de Mautic queda abierto para todos los usuarios.** En Mautic, «Enable HTTP basic auth» se activa para toda la instancia y no solo para el usuario API. `/api/*` queda expuesto a fuerza bruta sobre todas las cuentas, incluida `hefesto_admin` (`README.md:16`), sin límite de intentos en `config/nginx.conf:5-13`. El plan solo advierte sobre HTTPS (`plan.md:659`).
   **Corrección:** en la sección «Activar la API de Mautic», documentar ese alcance. Recomendar limitar `/api` por IP de origen (la del n8n del cliente) o con `limit_req` en el proxy de Coolify o Traefik, anotado como tarea de la app fuera de esta rama. Agregar la frase `Basic Auth se habilita para todos los usuarios` al grep de verificación de la Tarea 2.

6. **La confirmación 1c no exige mirar el listado.** La confirmación (`plan.md:563-565`) verifica que la API serializa el DNC, pero no que `GET /api/contacts` (el listado, no `/api/contacts/{id}`) incluya `doNotContact` con su fecha. Si el listado usa otro grupo de serialización sin DNC, el `Filter` nunca se cumple y no hay error.
   **Corrección:** redactar 1c así: «que la respuesta **del listado** `GET /api/contacts` incluye `doNotContact[]` con `reason`, `channel` y el campo de fecha». Exigir evidencia `archivo:línea` de los grupos de serialización de `LeadApiController` en Mautic 7.2.1. Si no se confirma, `BLOQUEADO`.

7. **Las `typeVersion` no se pueden verificar dentro del flujo.** Se afirman «medidas en `n8n-nodes-base@1.64.0`» (`plan.md:466,556`), en especial emailSend 2.1, if 2.2 y filter 2.2. Ninguna verificación del constructor las comprueba contra el paquete, y el README las declara como evidencia.
   **Corrección:** agregar a la Tarea 2 esta verificación (descarga con `npm pack` a un directorio temporal vacío, sin ejecutar nada del paquete):

   `T=$(mktemp -d); cd "$T" && npm pack n8n-nodes-base@1.64.0 >/dev/null && tar xzf n8n-nodes-base-1.64.0.tgz && grep -rqE "version: \[[^]]*2\.1" package/dist/nodes/EmailSend/v2/*.js && …`

   Hace falta una aserción por nodo. Si alguna falla, bajar la versión mínima o subir `n8n >=` con su evidencia.

8. **El rojo de la mutación 2 depende de `jq`.** El comando (`plan.md:675-676`) usa `jq`, que nada garantiza que esté instalado. Si falta, sale «mutacion no aplicada», el `--rojo` sale verde y el constructor se detiene en `bloqueo.md` por un motivo ajeno al test.
   **Corrección:** hacer las mutaciones con Node, que ya es requisito. Por ejemplo: `node -e 'const fs=require("fs"),f=process.argv[1],w=JSON.parse(fs.readFileSync(f));for(const n of w.nodes)if(n.type==="n8n-nodes-base.emailSend")n.parameters.text=(n.parameters.text??"")+" {{ $json.city }}";fs.writeFileSync(f,JSON.stringify(w))' "$f"`, y lo mismo para la mutación del `type`.

9. **Atribución de n8n en el correo.** emailSend 2.x agrega por defecto «This email was sent automatically with n8n» con un enlace externo (`options.appendAttribution`). En un aviso interno minimizado es contenido que no se pidió.
   **Corrección:** punto 9 de la Tarea 2: `options.appendAttribution: false`, con su aserción en el test del kit si la opción existe en 2.1 en 1.64.0 (confirmar en el paquete; si no existe, anotarlo en el README).

CRITICA: OBJECIONES
