Revisé el plan contra el código. Casi todo coincide con el repo:

- **Archivo de test en HEAD:** el actual `tests/Unit/ImagenOrganizacionTest.php` produce exactamente los 14 rojos que lista `arnes.sh:15-28`.
- **Archivo final:** `ImagenOrganizacionTest.final.php:15-19,66-89` solo cambia los cuatro detectores.
- **Comillas de los comandos:** el escapado de los pasos 4b, 5 y 6b resuelve bien bajo el `bash -c "$comando"` de `verificar.sh:175`.
- **Variables de Compose:** las variables obligatorias de `docker-compose.yml:33,75,161` están todas en el entorno del caso nuevo (`RedisEndurecidoTest.php:917-924`).
- **Salida de Pest:** el CI corre Pest sin `--compact` (`ci.yml:118`), así que `evidencia-ci.sh verde` puede contar los `✓`.

Quedan estas objeciones:

1. **El rojo del CI no prueba que el caso de Redis falle por la razón correcta.** `RedisEndurecidoTest.php:928-932` falla de dos maneras:
   - `assertFalse`: el `config` funciona. Es el rojo que se busca.
   - `assertStringContainsString`: el `config` se cae por otra causa, por ejemplo que Compose no acepte `--env-file /dev/null`.

   `evidencia-ci.sh:43-45` solo cuenta 1 `FAILED` de `RedisEndurecidoTest`, así que acepta las dos. Si la causa fuera la segunda, el verde de la Tarea 2 fallaría recién en el paso 9, después del push, y habría que gastar otro slug.
   **Corrección:** en el modo `rojo` de `evidencia-ci.sh`, después de `:45`, exigir también `grep -qF 'aceptó el compose de producción sin APP_IMAGE' <<<"$log"`. El arquitecto debe comprobarlo ahora contra el log del run `48663263526` (job `149569526061`) antes de sellar.

2. **El orden del rojo en la Tarea 1 contradice la regla del propio plan.** La regla de la línea 106 solo deja registrar antes del `--rojo` la comprobación de SHA-256. Pero el paso 1 de la Tarea 1 (`test "$(git rev-parse HEAD)" = 3b4fa74…`, línea 118) es una verificación en verde que va antes del rojo del paso 3. Un constructor literal o `revisar` pueden tomarlo como una violación.
   **Corrección:** cambiar la línea 106 a «la comprobación de HEAD y la del SHA-256 de los archivos copiados pueden registrarse antes».

3. **La numeración de los pasos es ambigua.** La Tarea 1 salta del 4 al 6, y el 6 y el 7 vienen después de «Commit: ninguno». En la Tarea 2, el paso «6b» va después del bloque Commit, pero lleva un número anterior al 7. Un ejecutor literal puede buscar un paso 5 que no existe o correr el 6b antes del commit, y entonces `HEAD~1` ≠ `3b4fa74` y el plan se bloquea en falso.
   **Corrección:** numerar seguido (Tarea 1: 1-6; Tarea 2: 1-7, commit como paso 8, y 9-12 para compuerta, push, `ci-github` y evidencia). Además, decir de forma explícita que la compuerta del PR va después del commit.

4. **No se dice qué hacer si el push es rechazado.** Otras sesiones editan esta rama (CLAUDE.md global, «sesiones paralelas»). Si `git push` (Tarea 2, paso 7, línea 165) es rechazado por non-fast-forward, el plan no dice nada. El ejecutor podría improvisar un `pull`, `rebase` o `merge`, y eso cambiaría el diff que verifica el paso 4 de la tarea final.
   **Corrección:** añadir «si el push sale ≠0, escribir `bloqueo.md` con la salida y parar. Prohibido `fetch`+`rebase`/`merge`/`pull` sobre la rama».

5. **El verde del CI exige que todos los checks salgan verdes, sin decirlo.** El paso 8 de la Tarea 2 (`ci-github.sh … --sha HEAD`, que debe salir 0) cuenta también los jobs `Trivy` y `Playwright E2E`. Esos jobs llevan `continue-on-error` (`ci.yml:125,143`), pero sus check-runs pueden quedar en `failure`. Un E2E inestable dejaría la tarea bloqueada sin que el plan lo prevea, o un constructor podría tratarlo como «contradicción» e improvisar.
   **Corrección:** decirlo de forma explícita: «si `ci-github.sh` sale 1 y el job "Pint + Pest" está en success pero falló E2E o Trivy, escribir `bloqueo.md` con el nombre del check y parar. No relanzar ni reintentar el run».

CRITICA: OBJECIONES
