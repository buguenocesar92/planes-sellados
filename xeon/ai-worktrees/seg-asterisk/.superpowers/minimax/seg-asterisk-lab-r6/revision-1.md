Revisión de `seg-asterisk-lab-r6`, ronda 1: la línea `noload`, el test `u1` y las verificaciones registradas están bien, pero faltan tres cosas del plan y hay una frase que quedó falsa.

No pude contrastar los identificadores, severidades ni versiones corregidas contra la fuente (revisión sin red): los juzgo solo por coherencia entre `reporte.md`, `README.md` y `CUTOVER_GTD.md`.

**Lo que cumple**
- `verificacion.txt` trae el rojo de `u1` con `--rojo` y exit 1, el verde, humo y los cuatro comandos finales con exit 0, todos los bloques cerrados.
- El diff toca solo los cuatro archivos esperados; un commit con el mensaje del plan; sin secretos ni cambios fuera de alcance.
- No fijar `pjproject` en el `Dockerfile` es correcto según el plan, porque Alpine 3.22 no ofrece versión corregida.
- `humo.sh` levanta con `--build`, así que el contenedor se recreó con la plantilla nueva.

**Cambios pedidos**

1. `infra/asterisk/tests/humo.sh:80` (y `reporte.md`): falta la comprobación en el contenedor que pide el paso 4 del plan.
   - Qué está mal: ni `reporte.md` ni `verificacion.txt` muestran `module show like unistim`. El test `u1` solo prueba que la plantilla renderiza la línea, no que Asterisk no cargue el módulo.
   - Corrección: agregar a `humo.sh`, junto al bloque de CDR/CEL, una aserción con el mismo patrón que la línea 80, que falle si `rx 'module show like unistim'` lista algún módulo cargado y si no imprima `ok   chan_unistim no está cargado`. Volver a registrar humo (tarea 1 y final) con `verificar.sh` y anotar el resultado en `reporte.md`.

2. `infra/asterisk/README.md:77`: dos identificadores sin respaldo en el reporte.
   - Qué está mal: CVE-2026-29068 («crítica») y CVE-2026-32945 («alta») se afirman con severidad y versión corregida (2.17), pero no figuran en la tabla de `reporte.md`. El plan exige fuente y estado por cada identificador antes de escribirlo.
   - Corrección: agregarlos a `reporte.md` con GHSA o URL, severidad, componente, versión corregida y «verificado». Si no se confirman, marcarlos en el README como «**sin verificar** (…)» o quitarlos.

3. `infra/asterisk/CUTOVER_GTD.md:3` y `infra/asterisk/README.md:83`: el requisito «`pjproject` ≥ 2.18» contradice al propio README.
   - Qué está mal: `README.md:78` y `reporte.md:18` dicen que GHSA-g277-c8wr-vgv2 y GHSA-87q4-47rc-6mv3 (altas, INVITE y SDP, lo que sí recibe el troncal) siguen sin versión corregida. El cutover presenta 2.18 como versión corregida sin esa salvedad.
   - Corrección: en `CUTOVER_GTD.md:3` dejar 2.18 como mínimo y añadir que esos dos avisos no tienen versión corregida declarada al 30-nov, por lo que hay que volver a consultarlos antes del cutover y exigir la versión que los corrija. Poner la misma salvedad en `README.md:83`.
   - Alternativa: si la fuente muestra que 2.18 queda fuera del rango afectado, decirlo explícitamente en `README.md:78` y en `reporte.md`, con la fuente.

4. `infra/asterisk/README.md:75`: la frase quedó falsa al reescribirla.
   - Qué está mal: «ARI/AMI/HTTP, H.323, XMPP, LDAP, SMS y los backends CDR/CEL (`modules.conf` los descarga)» dice que `modules.conf` descarga todos, y la plantilla solo descarga CDR/CEL. El original decía «`modules.conf` descarga CDR/CEL».
   - Corrección: restituir «(`modules.conf` descarga CDR/CEL)». Aclarar además que «SMS» es `app_sms` y no SIP MESSAGE, porque la línea 66 dice que `res_pjsip_messaging` está cargado y afectado por CVE-2025-47779.

VEREDICTO: CAMBIOS
