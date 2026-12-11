**Revisión de seg-tel-integra-webrtc, ronda 1: aprobada.**

El merge `b777bf0a` cumple la Tarea 1 y la verificación final. No encontré nada que obligue a pedir cambios.

**Cómo quedó el merge**
- Es un merge real con dos padres (`e722dc4c` y `dfdfaa4b`) y el mensaje exacto que pide el plan.
- Los cambios solo tocan `infra/asterisk/**`, `.gitignore` y el plan heredado de la rama del laboratorio. No hay nada fuera de alcance: no toca Laravel ni hace push.

**F5a sigue intacto**
- **Guarda de `humo.sh`:** la guarda decide con `config --format json` (`name`, `container_name` y `TRANSCRIBIR_LAB`). Congela el render en un temporal 600 con `umask 077` y el `trap`. Todas las llamadas posteriores usan `-p "$PROYECTO" -f "$RENDER"`, y la 4b usa `-f "$RENDER_4B"`. El perfil `transcripcion` se activa antes del render y el JSON nunca se imprime.
- **Certificado y clave de la sala web:** se crean dentro de la generación del `.env`, antes de la guarda (`humo.sh:16-19`), así que el render congelado ya los trae. Las claves de los REGISTER salen de `clave_del_render`, no de volver a leer el `.env`.
- **Dialplan:** los bloques `>>> TRANSCRIBIR` y el `TRANSCRIBIR_LAB` del entrypoint siguen. También siguen en el compose el puente, el transcriptor y el receptor del perfil `transcripcion`, y los secretos efímeros (pruebas i6 y g3e en verde).

**WebRTC quedó integrado**
- El 101 marca `Dial(PJSIP/101&PJSIP/101web,30)` y la variable `MARCAR` de `sub-procesar-1511` también incluye `101web`, tanto en la primera marcación como en el failover.
- El puerto 8089 quedó parametrizado (`ASTERISK_WSS` y `ASTERISK_WSS_TS`), con valores por omisión `127.0.0.1` y `100.88.136.51`. Ningún puerto queda en `0.0.0.0`.

**Pruebas que se ajustaron**
- Ninguna prueba se borró: siguen siendo 122.
- Las cinco que fallaron en la primera corrida (d7, d8, d8b, d8d y w1) se ajustaron para exigir las dos cosas, no se aflojaron:
  - d7 cuenta dos `Dial(${MARCAR},…U(...))` y dos `Set(MARCAR=…101&PJSIP/101web…)`.
  - d8 a d8d ahora pasan `CLAVE_ANEXO_101_WEB` y `TLS_*`.
  - w1 exige que 8089 se publique solo en loopback y Tailscale, y que no exista ningún `0.0.0.0:8089`.

**Lo que registró `verificacion.txt`**
- La primera corrida de bats salió con exit 1 y quedó registrada sin `--rojo`. La segunda, mismo comando, salió en 122/122 con exit 0, y la compuerta juzga el último bloque.
- pytest de la transcripción salió con exit 0.
- En la verificación final:
  - bats: exit 0.
  - Pest de `tests/Feature/Telefonia`: 86 pasadas.
  - `red-team-fuzzer`: 0 ALTO y 0 MEDIO.
  - `universal-pattern-detector`: 0 ALTO. Sus MEDIO son de `public/js/filament` y no vienen de este merge.

**Dos detalles de documentación que no bloquean**
- En `infra/asterisk/docker-compose.asterisk.yml:34-36`, el comentario «SIP y RTP por variable…», que es del bloque `ports:`, quedó dentro de `environment:` justo antes de `TLS_CERT_FILE`. El YAML es válido, pero el comentario confunde: conviene moverlo a la línea anterior a `ports:`.
- En `infra/asterisk/tests/humo.sh:86-89`, la receta de instancia propia no lleva `ASTERISK_WSS` ni `ASTERISK_WSS_TS`. Si alguien la copia tal cual, choca con el 8089 de `asterisk-1511`. El README sí trae las dos variables (`127.0.0.1:18089` y `:18090`).

VEREDICTO: APROBADO
