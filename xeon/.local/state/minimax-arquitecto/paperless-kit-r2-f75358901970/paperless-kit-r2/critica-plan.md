## Crítica del plan `paperless-kit-r2`

Contrasté el plan con el código real: el script del ensayo, `estado-coolify.sh`, `restore.py`, `restore_db.py`, `linea_base.py`, `ayudante.bash`, `ci.yml` y `.gitignore` de la rama vieja; `ops/preflight.sh` de develop; y `verificar.sh` y `ci-github.sh`. Lo central se sostiene:

- **Números de línea:** los que cita el plan (`ensayo_restauracion.sh:177`, `:199`, `:217`, `:251`, `:272`, `:279-280`, `:286`, `:289-294`; `estado-coolify.sh:48-50`, `:92-94`) son correctos.
- **Mensaje de rechazo:** el que espera `SALIDA_AJENA` sí lleva el nombre de la tabla. `mensaje_extras` lo incluye (`linea_base.py:106-110`) y `restore.py:69,82` lo reimprime.
- **Healthcheck:** usa `http://localhost:8000` con `-L` (`deploy/compose.yaml:69`), así que `ALLOWED_HOSTS` acepta `localhost` y `/accounts/login/` debería responder 200 dentro del contenedor.
- **Bloqueo de Paperless en marcha:** existe en `restore_db.py:98-99`. Mover el `stop` hace que el rechazo con código 5 lo produzca la línea base.
- **Tarea 3:** el `.gitignore:6` de la rama vieja ya trae `deploy/certs/ca.crt`. Además, `ops/preflight.sh` es idéntico a `deploy/ops/preflight.sh`, así que el `cmp` no debería bloquear.
- **Tarea 5:** los 7 casos nuevos fallan hoy por la razón que dice el plan y quedan en verde con la regex propuesta.
- **Tarea 1:** el verde está respaldado por la evidencia vieja (`verificacion.txt:26-57`, 29/29).

Quedan tres objeciones concretas:

1. **Faltan prerrequisitos antes de la Tarea 2, y el de `jq` está en la tarea equivocada.**
   - `scripts/coolify-check.sh:42` usa `jq` (Tarea 2, tercer verde), pero el plan recién comprueba `jq` en la Tarea 3, paso 1.
   - `tests/catalogo.bats` necesita PyYAML: la CI lo instala aparte (`ci.yml:31-33` de `3bb3ffc`) y el plan no lo comprueba en local.
   - Si falta cualquiera de los dos, la Tarea 2 falla en un verde sin causa clara, y el implementador no tiene una regla que le diga qué hacer.
   - **Corrección:** agregar un paso 0 a la Tarea 2: «`command -v jq && python3 -c 'import yaml'`; si falla, `bloqueo.md` y PARAR». El paso 1 de la Tarea 3 queda como recordatorio.

2. **La Tarea final no vuelve a validar el compose ni el contrato de Coolify, aunque el plan lo dice.**
   - `## Docker permitido` declara «Tareas 2 y final: `docker compose … config`» (línea 74), pero el bloque de la Tarea final (líneas 518-525) no lo ejecuta.
   - Las Tareas 3-5 tocan el árbol (borran los originales de la raíz y modifican scripts) después de la única validación del compose, la de la Tarea 2.
   - **Corrección:** agregar a la Tarea final
     `bash "$S/verificar.sh" paperless-kit-r2 final 'docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet && bash scripts/coolify-check.sh'`.

3. **El ensayo comparte el directorio de trabajo con otra sesión que el propio plan da por posible.**
   - El paso 0 de la Tarea 6 admite que otra sesión puede estar corriendo el ensayo de la rama vieja con los mismos nombres.
   - Pero el ensayo hace `rm -rf -- "$WORK"` al arrancar (`ensayo_restauracion.sh:97`), y `limpiar()` borra `$WORK` (`:173`). El plan fija el directorio por omisión, `$HOME/.cache/hefesto-archivo-ensayos` (`:35`), que es el mismo para las dos ramas.
   - Si la otra sesión arranca después del chequeo previo, cada corrida borra el respaldo de la otra. El resultado puede ser un falso rojo, o datos mezclados en el restore.
   - **Corrección:** en la Tarea 6, correr `bash scripts/ensayo_restauracion.sh "$HOME/.cache/hefesto-archivo-ensayos-r2"`. El argumento posicional ya existe (`:28-35`) y pasa la validación de `:58-61`.
   - Agregar también, antes y después del ensayo, `test ! -e "$HOME/.cache/hefesto-archivo-ensayos"` como comprobación de que no hay otra corrida en curso. Si falla, `bloqueo.md` y PARAR.
   - Los nombres de recursos Docker siguen siendo los mismos para las dos ramas; eso ya lo cubre el chequeo previo del paso 0.

No encontré rutas ni APIs inexistentes, IDOR, SSRF ni secretos expuestos. La inyección en el comando remoto de SSH queda cerrada con la regex de la Tarea 5 y el `--` antes del host.

CRITICA: OBJECIONES
