## Revisión de seg-asterisk-webrtc, ronda 1

El laboratorio cumple casi todo el plan. La última corrida registrada en `verificacion.txt` termina en verde: bats con 77 tests ok, humo con HUMO OK, que ya prueba de punta a punta que la llamada llega al navegador como WebRTC (SAVPF, huella DTLS e ICE), y red-team y semgrep sin hallazgos altos ni medios. El árbol está limpio, y `humo.sh` ya no trae el chequeo de `chan_unistim`, que quedó guardado para la ronda r6. Quedan dos problemas, los dos del mismo tipo: quien arme el laboratorio desde cero no logra levantar el contenedor.

**Desvíos del plan que acepto:**
- **Endpoint y AOR `101web` propios, marcados con `Dial(PJSIP/101&PJSIP/101web)`.** El plan pedía `101-webrtc` compartiendo la AOR 101 con `max_contacts=2`. El cambio está bien hecho: con la AOR compartida, el INVITE saldría con el perfil del 101 SIP (RTP/AVP, sin DTLS ni ICE) y el navegador lo rechazaría. Está explicado en `README.md:95-102` y lo cubren w2, w2b, w2d y la prueba de humo.
- **`#tryinclude "local/pjsip_local.conf"` con el directorio `local/` montado.** El plan pedía montar el archivo. Si ese archivo no existe, Docker crearía en el repo un directorio de root con ese nombre; montar el directorio lo evita.

**Seguridad: sin hallazgos que bloqueen.**
- El puerto 8089 se publica solo en `100.88.136.51` y `127.0.0.1`.
- La página tiene CSP propia, sin orígenes ajenos ni `eval`, y la clave vive solo en memoria.
- El ejemplo del 999 usa marcadores; el endpoint sin clave queda limitado por un ACL `/32`.
- Ningún script imprime claves ni lee el `.env` por shell.
- La llave del certificado queda en 600 en el host y no se deja copia legible si falla el cambio de dueño.
- Los CVE de pjproject que ahora aplican, porque ICE está activo, están declarados en el README.

Detalle menor: la copia montada de la llave queda a nombre del uid 100 también en el host, donde ese uid puede ser una cuenta de sistema. Es aceptable en el laboratorio.

## CAMBIOS

1. **`infra/asterisk/tests/humo.sh:20-27`: el `.env` que genera humo ya no deja arrancar el contenedor.**
   - **Qué falla:** si falta el `.env`, humo lo crea desde `.env.example` y solo llena `CLAVE_ANEXO_101`, `CLAVE_ANEXO_102`, `CLAVE_ANEXO_999` y `TELEFONIA_HMAC_SECRETO`. Pero `entrypoint.sh:14` y `:26-32` ahora también exigen `CLAVE_ANEXO_101_WEB`, `TLS_CERT_FILE` y `TLS_KEY_FILE`. En un checkout nuevo el contenedor muere al arrancar y humo falla con «asterisk no arrancó», aunque `README.md:40` dice que humo «genera el .env si falta».
   - **Corrección:** dentro del mismo `if [[ ! -f "$DIR/.env" ]]`, después del bucle actual, agregar:
     - `bash "$DIR/scripts/certificado-lab.sh" >/dev/null`
     - `python3 "$DIR/scripts/clave-anexo-web.py" >/dev/null`

     Ese script completa `CLAVE_ANEXO_101_WEB`, `TLS_CERT_FILE`, `TLS_KEY_FILE` y `TLS_CERT_DIR` sin imprimir valores. Si alguno de los dos falla, debe llamar a `falla` y salir con `exit 1`. No hay que tocar el resto de humo.

2. **`infra/asterisk/README.md:36-42` y `:104-114`: los pasos para César no dicen cómo crear la clave web ni las rutas TLS.**
   - **Qué falla:** el plan (Tarea 4, punto 5) pide «pasos para César». Hoy son: certificado → configuración local → recrear el contenedor → abrir la sala con `CLAVE_ANEXO_101_WEB`. Pero ningún paso dice cómo se crea esa clave ni cómo se fijan `TLS_CERT_FILE` y `TLS_KEY_FILE`, y `clave-anexo-web.py` no aparece en todo el README. Siguiendo la sección «Levantarlo» o los pasos al pie de la letra, el entrypoint falla con «falta la variable obligatoria».
   - **Corrección:**
     - En «Pasos para César», entre el paso 1 y el 2, agregar: «`python3 infra/asterisk/scripts/clave-anexo-web.py` (crea `CLAVE_ANEXO_101_WEB` y fija `TLS_CERT_FILE`, `TLS_KEY_FILE` y `TLS_CERT_DIR` en el `.env`, sin imprimir valores)».
     - En «Levantarlo», antes del `docker compose … up -d`, agregar las dos líneas `bash infra/asterisk/scripts/certificado-lab.sh` y `python3 infra/asterisk/scripts/clave-anexo-web.py`.

VEREDICTO: CAMBIOS
