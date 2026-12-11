# Revisión ronda 1: seg-asterisk-lab

Revisé el diff, los tests y `verificacion.txt` contra el plan; no ejecuté nada. Los dos ítems salen de leer la configuración y de lo que recuerdo de Asterisk 20: ninguno está confirmado en el contenedor, y por eso cada corrección incluye la evidencia en `humo.sh` que lo zanja.

## Cambios pedidos

1. **`infra/asterisk/templates/pjsip.conf.tpl:94-98` y `:106` — el `acl` del troncal GTD no hace lo que pide la Tarea 2.**
   - **Qué está mal:**
     - `acl=acl-gtd` en un endpoint PJSIP busca un ACL con nombre en `acl.conf`, y ese archivo no se genera. Asterisk lo marca como indefinido y rechaza todo lo que pase por él. En el laboratorio no se nota porque nadie entra por `gtd-trunk`; en el cutover rechazaría al SBC.
     - La sección `[acl-gtd] type=acl` dentro de `pjsip.conf` es un ACL global de `res_pjsip_acl`. Filtra todo el SIP entrante, también el de los anexos 101, 102 y 999, no solo el del troncal como dice el comentario.
     - `dialplan.bats:74-79` (d5) solo busca las cadenas `type=acl` y `100.64.0.0/10`, así que pasa igual con el ACL inoperante.
   - **Corrección esperada:**
     - Crear `templates/acl.conf.tpl` con `[acl-gtd]`, `deny=0.0.0.0/0.0.0.0`, `permit=${GTD_SBC_IP_EFECTIVA}` y `permit=100.64.0.0/10`. El entrypoint ya renderiza `*.tpl` y esa variable ya está en `VARIABLES`.
     - Quitar de `pjsip.conf.tpl` la sección `type=acl`. Si se quiere conservar como defensa global, renombrarla (por ejemplo `[acl-sip-global]`) y corregir el comentario: aplica a todos los endpoints y deja fuera a un softphone que entre por `127.0.0.1`, porque llega con la IP del bridge.
     - Ampliar d5 para que exija `[acl-gtd]` en el `acl.conf` renderizado.
     - Añadir a `humo.sh` dos comprobaciones: que el log de arranque no tenga ningún WARNING ni ERROR que mencione `acl`, y que `pjsip show endpoint gtd-trunk` muestre el ACL aplicado.

2. **`infra/asterisk/Dockerfile:9`, `templates/modules.conf.tpl:2` y `tests/humo.sh:40` — «sin patrones de salida en ningún contexto» solo está probado sobre `extensions.conf` y `from-lab`.**
   - **Qué está mal:**
     - La imagen instala `asterisk-sample-config` con `autoload=yes`. El log del build muestra `lua5.1-libs`, así que `pbx_lua` viene en el paquete, y probablemente `pbx_ael` también.
     - Los `extensions.lua` y `extensions.ael` de ejemplo cargan contextos con patrones `_NXXXXXX` y similares que marcan hacia troncales.
     - Hoy no son alcanzables desde `from-lab` ni `from-gtd`, pero existen en el dialplan en ejecución. Ni d1 (`dialplan.bats:21-26`) ni el humo los ven.
     - Los mismos ejemplos levantan otros canales dentro del contenedor (IAX2 y similares). El compose no los publica, pero sobran.
   - **Corrección esperada:**
     - En el Dockerfile, borrar tras el `apk add` `/etc/asterisk/extensions.ael` y `/etc/asterisk/extensions.lua`.
     - En `modules.conf.tpl`, añadir `noload` para `pbx_ael.so`, `pbx_lua.so`, `pbx_dundi.so` y `chan_iax2.so`.
     - En `humo.sh`, comprobar que `dialplan show` completo (sin argumento de contexto) no tiene ninguna extensión que empiece por `_`, y fallar si la hay.

## Sin objeción (no requieren cambio)

- **Red:** el compose publica solo en `100.88.136.51` y `127.0.0.1`, con el rango RTP 10000-10050; i1 lo cobra y el humo lo mide con `ss`.
- **Secretos:** no hay ninguno en el repo; `.env` está ignorado y `.env.example` va sin valores. El paso del secreto HMAC por argumento a `openssl` (visible en `ps` dentro del contenedor) está documentado.
- **Inyección:** el CallerID y el id de llamada se filtran con `FILTER` en el dialplan y con `tr -cd` en el hook; el destino queda acotado a 101 o 102.
- **Hook y horario:** `System(… &)`, `--max-time 2`, salida 0, escritura atómica y conservación del último bueno; h1 a h6 lo prueban de verdad. Hay un `! grep` intermedio en h4 que no puede hacer fallar el test, pero la última línea cubre lo mismo.
- **Grabación:** no hay `MixMonitor` ni `Monitor`.
- **Verificaciones:** están todas las que pide el plan y la última corrida de cada una sale con 0. Tres matices:
  - El verde de la Tarea 2 se registró con `decision.bats` añadido al comando; la Tarea 5 y la final lo cubren.
  - El humo cambió «el originate termina en < 2 s» por «llega a la línea de failover en < 2 s», tras un rojo de 6,75 s en la medición anterior. Es una medición razonable y está comentada en el script.
  - `universal-pattern-detector` analizó 0 archivos, así que no aporta nada sobre este diff.
- **Alcance:** `decidir-destino.sh`, `lib-firma.sh` y las plantillas `logger`, `modules` y `rtp` son soporte necesario. No se tocó la app.

## Para F2 (fuera de este plan)

- La firma no cubre ni el método ni la ruta.
- La respuesta de `/horario` no viene autenticada: con `TELEFONIA_URL_BASE` en `http://`, quien intercepte el tráfico puede forzar la derivación a guardia.
- `decidir-destino.sh` no reconoce franjas que cruzan la medianoche (22:00 a 06:00); caen en `fuera_de_franja`.

VEREDICTO: CAMBIOS
