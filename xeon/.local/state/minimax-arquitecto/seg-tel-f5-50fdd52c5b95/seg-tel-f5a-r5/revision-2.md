**Revisión ronda 2 — seg-tel-f5a-r5**

Los dos ítems de la revisión 1 (corridas interrumpidas de la Tarea 2) quedaron resueltos. Esas corridas se marcaron `RETIRADO` con una nota y después se repitieron completas: hay rojo de mutación, verde y verde final.

**Lo que cumple:**
- **Tarea 2 cumple los criterios.** `conversar_abierta` no llama a `write_eof`. a1 exige que el servidor cierre y que el transcriptor reciba cero peticiones. a3 usa un timeout acotado de 2 s. El rojo de mutación (líneas 285-346) muestra el log «se cierra la conexión» con la conexión todavía abierta, que es justo el caso que el test debía atrapar. El archivo del servidor no aparece en el diff, así que la mutación se revirtió.
- **Tarea 1 tiene sus tests.** g3a y g3b pasan de rojo a verde, y g3a comprueba que `build.context` quede absoluto.
- **Verificación final.** bats, pytest, `red-team-fuzzer` y `universal-pattern-detector` terminan todos con código 0.

**Problemas:**

1. **`infra/asterisk/tests/humo.sh:149` y `:172`: la prueba 4b dejó de probar lo que dice.**
   - **Qué está mal:** la línea 149 hace `TELEFONIA_URL_BASE="https://10.255.255.1:9" "${COMPOSE[@]}" up -d asterisk-1511`. Ahora `COMPOSE` usa `-f "$RENDER"`, un JSON ya interpolado. Compose no vuelve a interpolar `${TELEFONIA_URL_BASE}` (el compose lo define en la línea 23), así que la variable de entorno se descarta en silencio.
   - **Consecuencia:** el chequeo «el hook no retrasa la marcación aunque Laravel no responda» corre con la URL del render congelado, que suele estar vacía. Puede dar `ok` sin haber probado nunca el destino inalcanzable. La línea 172 («dejar sin URL») pasa a no hacer nada.
   - **Corrección esperada:**
     - Agregar una función en `humo.sh`, por ejemplo `render_con_url_inalcanzable`. Con `umask 077` y `mktemp`, más la limpieza en el `trap` de EXIT, crea `RENDER_4B` a partir de `$RENDER` usando `python3 -I`. Solo cambia `services["asterisk-1511"]["environment"]["TELEFONIA_URL_BASE"] = "https://10.255.255.1:9"`; todo lo demás queda igual, y el JSON no se imprime.
     - Reemplazar la línea 149 por `docker compose -p "$PROYECTO" -f "$RENDER_4B" up -d asterisk-1511`.
     - Dejar la línea 172 con `"${COMPOSE[@]}"` (`$RENDER`, sin URL), que ahora sí restaura.
   - **Tests en `infra.bats`:**
     - **g3c:** ningún `"${COMPOSE[@]}"` de `humo.sh` lleva una asignación de entorno como prefijo, por ejemplo `! grep -E '^[A-Z_]+=[^ ]+ "\$\{COMPOSE\[@\]\}"' humo.sh`.
     - **g3d:** se ejecuta la función sobre un JSON de ejemplo. El resultado tiene `TELEFONIA_URL_BASE` = `https://10.255.255.1:9`, conserva `container_name` y tiene permisos 600.
     - Rojo primero contra el `humo.sh` actual.

2. **`infra/asterisk/tests/humo.sh:50`: los secretos efímeros dependen del valor que traiga `COMPOSE_PROFILES`.**
   - **Qué está mal:** la condición para volver a renderizar es `"${COMPOSE_PROFILES:-}" != *transcripcion*`. Supongamos que el operador ya tiene `COMPOSE_PROFILES=transcripcion` exportado y que `TRANSCRIBIR_LAB=1` viene solo del `.env`.
   - **Consecuencia:** `activar_transcripcion` no se llama nunca. El render validado y congelado lleva `TRANSCRIPTOR_TOKEN` vacío y el `TELEFONIA_HMAC_SECRETO` del `.env`. Eso contradice i6 («efímeros, sin leerlos del .env»); antes del cambio siempre se exportaban cuando `TRANSCRIBIR_RENDERIZADO==1`.
   - **Corrección esperada:**
     - En `activar_transcripcion`, poner `TRANSCRIPCION_ACTIVADA=1`, inicializada en `0` antes del primer render.
     - Cambiar la condición de la línea 50 a `[[ "$TRANSCRIBIR_RENDERIZADO" == 1 && "$TRANSCRIPCION_ACTIVADA" != 1 ]]`.
   - **Test g3e (bats):**
     - Caso: `.env` con `TRANSCRIBIR_LAB=1`, entorno con `COMPOSE_PROFILES=transcripcion`, `ASTERISK_CONTENEDOR=asterisk-f5` y `COMPOSE_PROJECT_NAME=asterisk-f5`, y el envoltorio de g3a.
     - Esperado: el JSON congelado tiene en `asterisk-1511` un `TELEFONIA_HMAC_SECRETO` de 64 hex distinto del valor del `.env` de la copia, y un `TRANSCRIPTOR_TOKEN` no vacío en `puente`.
     - Rojo primero.

VEREDICTO: CAMBIOS
