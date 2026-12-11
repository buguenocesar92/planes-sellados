Revisé el plan contra el código real: el compose endurecido, `imagen.yml`, los seis tests, el script del rol, `SecretosDeArchivo`, `config/headless.php`, `check-composer-token.sh` y el `isla-desplegar` real de infra-contabo. Casi todo calza: `isla-desplegar` sí lee `ISLA_COMPOSE_ARCHIVOS`, `ISLA_READYZ_SERVICIOS`, `~/repo` y `~/config/app.env`; las líneas citadas existen, y R1–R6 quedan en rojo contra el árbol de la r2. Quedan tres objeciones.

1. **La comprobación de credenciales de la imagen puede dejar pasar el token sin avisar (Contrato (a), viñetas 2 y 4).** El paso corre con `set -euo pipefail` y el plan fija literalmente `if printf '%s\n' "$historial" | grep -qF COMPOSER_GH_TOKEN; then …` (y lo mismo con `$entorno`).
   - **El fallo:** `grep -q` termina en la primera coincidencia. Si `printf` todavía estaba escribiendo, muere por SIGPIPE con código 141, y con `pipefail` la tubería devuelve 141 aunque `grep` haya encontrado el token. El `if` da falso y la comprobación pasa sin error.
   - **Cuándo ocurre:** con un historial de más de 64 KiB, que con `--no-trunc` y las capas de la imagen base de PHP es posible.
   - **Además:** el caso R6 exige esas subcadenas exactas, así que el test congelaría el error.
   - **Corrección:** cambiar el contrato (a) y R6 (`WorkflowDeDespliegueTest`) por `if grep -qF COMPOSER_GH_TOKEN <<<"$historial"; then` y `if grep -qE 'COMPOSER_AUTH|GITHUB_TOKEN' <<<"$entorno"; then`, sin tubería. R6 afirma esas dos subcadenas exactas, mantiene `exit 1` antes de cada `fi`, y suma una regex negativa `/printf[^\n]*\|\s*grep\s+-q/` sobre el `run`. La tubería `find … | grep -q .` dentro del contenedor no cambia: `sh` de busybox no usa `pipefail` y ahí manda el código de `grep`.

2. **El test que prohíbe `inmutable` se detecta a sí mismo (Contrato (d), viñeta 7).** El plan prohíbe la palabra, sin distinguir mayúsculas, en el README, en `imagen.yml` y en `tests/Feature/WorkflowDeDespliegueTest.php`. No dice qué archivo hace esa aserción ni cómo arma la aguja.
   - Si el caso vive en `WorkflowDeDespliegueTest.php`, como sugiere el alcance, y escribe `'inmutable'` literal, falla contra su propio archivo.
   - El implementador lo resolvería a su criterio, por ejemplo excluyendo el propio archivo, y dejaría el candado hueco.
   - Para `docker/postgres-init` y `DROP OWNED` el plan sí exige agujas concatenadas.
   - **Corrección:** fijar el caso en `WorkflowDeDespliegueTest.php`, con un nombre exacto, por ejemplo `it('ni el README, ni imagen.yml, ni este test llaman inmutable a la etiqueta', …)`. La aguja va concatenada (`'inmu'.'table'`) y se compara con `stripos(...) === false` sobre los tres archivos completos, sin excluir ninguno.

3. **El diagnóstico cita mal `SecretosDeArchivo.php` (sección Diagnóstico, viñeta «Secretos de archivo»).** Dice «`:36-37` para las variables de Cloudflare Access». Esas líneas son la regex genérica `^([A-Z][A-Z0-9_]*)_FILE$` y el filtro de `/run/secrets/` (`app/Support/Despliegue/SecretosDeArchivo.php:35-37`). El archivo no tiene nada específico de Cloudflare.
   - **Riesgo:** un implementador literal podría buscar o «añadir» un manejo especial que no corresponde.
   - **Corrección:** reemplazar por «`:34-54`: bucle genérico `*_FILE` que carga cualquier `X_FILE` bajo `/run/secrets/`. `CF_ACCESS_CLIENT_ID_FILE` y `CF_ACCESS_CLIENT_SECRET_FILE` entran por ese bucle sin código nuevo; los fallos cerrados están en `:41-43` (ausente o ilegible) y `:47-49` (vacío)». Las citas «`:41,47`» de (b) quedan bien.

CRITICA: OBJECIONES
