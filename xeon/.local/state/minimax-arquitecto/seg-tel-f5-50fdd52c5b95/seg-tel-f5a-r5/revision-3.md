Reviso la última entrega. El diff incremental y `verificacion.txt` ya están leídos, y los dos ítems de la ronda 2 quedaron corregidos.

**Ítem 1 (prueba 4b de `humo.sh`): corregido.**
- `render_con_url_inalcanzable` (`humo.sh:~69-79`) hace lo que pedía la revisión. Crea `RENDER_4B` con `mktemp` bajo `umask 077` y usa `python3 -I`. Solo cambia `TELEFONIA_URL_BASE` en `asterisk-1511` y no imprime el JSON.
- El `trap` de EXIT borra `$RENDER` y `${RENDER_4B:-}`.
- El `up` de 4b ahora es `docker compose -p "$PROYECTO" -f "$RENDER_4B" up -d asterisk-1511`. Ya no lleva la variable de entorno que Compose descartaba. La restauración posterior sigue con `"${COMPOSE[@]}"`, es decir, con el render sin URL.
- **g3c** busca asignaciones de entorno como prefijo de `"${COMPOSE[@]}"` y de `docker compose`.
- **g3d** ejecuta la función sobre un JSON de ejemplo. Comprueba la URL nueva, que `OTRA` y `container_name` se conserven, que la salida esté vacía y que el archivo quede en modo 600.
- Rojo: la corrida `tarea=3 rojo=1` muestra g3c fallando contra el `humo.sh` anterior y g3d fallando por no encontrar la función. Verde: la corrida `tarea=3 rojo=0` termina con exit 0.

**Ítem 2 (secretos efímeros dependían de `COMPOSE_PROFILES`): corregido.**
- `TRANSCRIPCION_ACTIVADA=0` se inicializa antes del primer render. `activar_transcripcion` la pone en 1. La condición de la línea 50 ya no mira `COMPOSE_PROFILES`.
- **g3e** cubre el caso exacto: `COMPOSE_PROFILES=transcripcion` exportado y `TRANSCRIBIR_LAB=1` solo en el `.env`. Exige un `TELEFONIA_HMAC_SECRETO` de 64 hex distinto del valor del `.env`, y un `TRANSCRIPTOR_TOKEN` no vacío en `puente`.
- Rojo: falla con «secreto no efimero». Verde: pasa.
- El cambio de `>` a `>>` en el envoltorio de g3a es necesario para que ese envoltorio no pise el `.env` que g3e prepara. Está dentro del alcance.

**Verificación final.** Está registrada después del último cambio y todas las corridas terminan en exit 0:
- bats: 88 de 88 ok.
- pytest: pasa completo.
- `red-team-fuzzer`: 0 ALTO y 0 MEDIO.
- `universal-pattern-detector`: 0 ALTO y 0 MEDIO, con 63 BAJO. Esos BAJO son olores de código, no hallazgos de seguridad; el que toca este diff (`servidor.py:129`) viene de la ronda anterior.

Quedó una corrida con exit=1 (`tarea=3 rojo=0`, g3e todavía en rojo) antes de la corrida verde que la sigue. Es parte del ciclo TDD y la corrida posterior la supera. No hay cambios fuera de alcance ni secretos en el código.

VEREDICTO: APROBADO
