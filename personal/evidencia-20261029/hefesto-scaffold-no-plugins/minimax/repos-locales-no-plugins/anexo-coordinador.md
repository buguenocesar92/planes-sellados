# Anexo del coordinador: ronda de corrección (solo evidencia)

El código y el test ya están commiteados (9defaf8) y la revisión los da por correctos. NO los cambies, salvo que el aviso de Pest venga del test nuevo (ítem 3 de la revisión).

Aclaración para `verificacion.txt`: `/tmp/hefesto-pr30` era ESTE worktree montado dentro del contenedor con `-v <worktree>:/tmp/hefesto-pr30`, porque el `vendor` del checkout principal tiene esa ruta fija. Deja esta línea escrita en la evidencia, pero vuelve a correr todo con el script oficial.

Cómo hacer funcionar `tools/dev/test-aislado.sh` sin levantar el stack del checkout principal:

1. **`vendor` propio del worktree.** Instálalo dentro de un contenedor de la imagen `dg-test-php85:local`:
   ```
   docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/app -w /app -e COMPOSER_HOME=/tmp/c dg-test-php85:local composer install --no-interaction --no-scripts --no-plugins --no-progress
   ```
   Si la imagen no trae composer, usa `composer:2` como imagen. Anota la salida.

2. **Base desechable propia.** Lee `tools/dev/test-aislado.sh` para ver qué espera de `TEST_AISLADO_DB` (nombre de contenedor, red, credenciales). Levanta un MariaDB 11 desechable con un nombre único, por ejemplo `noplugins-test-db`, en la red que el script necesite, con `docker run -d --rm`. Si el script exige una red del compose, crea una red propia con un nombre único y pásasela.

3. **Correr los tests.** Usa `TEST_AISLADO_IMAGEN=dg-test-php85:local TEST_AISLADO_DB=<contenedor> tools/dev/test-aislado.sh no-plugins tests/Generador/ReposLocalesAislaPluginsTest.php`, después `tests/Generador`, después `--pint`. Agrega `--display-warnings`, o el equivalente que acepte Pest 4, para ver los avisos.
   - Antes de cada salida, escribe una línea `$ <comando exacto>`.
   - Usa `2>&1 | tee -a verificacion.txt`.

4. **PHPStan.** Si el script lo admite, córrelo con él. Si no, usa `docker run` con el worktree montado en `/app` y su propio `vendor`, sin `/tmp/hefesto-pr30`. Escribe el comando literal en la evidencia.

5. **Al terminar**, detén y borra el contenedor de la base y la red que creaste. No dejes `vendor/` versionado: ya está en `.gitignore`. Compruébalo con `git status`.

Si el aviso de Pest viene del entorno y ya existía antes, anótalo con la salida que lo demuestra. Si viene del test nuevo, corrígelo y haz un commit aparte con `git commit --only`.
