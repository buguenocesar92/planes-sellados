# Bloqueo: commit de la Tarea 1

Cambio y test listos y verdes en el working tree (sin commitear):
- `tools/repos-locales.php`: `--no-plugins` agregado al `composer update`, con comentario.
- `tests/Generador/ReposLocalesAislaPluginsTest.php`: nuevo (rojo antes del cambio: faltaba `--no-plugins`; verde después). Pint pasó, `php -l` sin errores.

El `git commit --only` fue rechazado por el hook pre-commit:
`pre-commit: el contenedor «app» no está levantado: el análisis no corrió y no se salta en silencio.`
Las salidas alternativas son `PHPSTAN_HOOK_OMITIR=1` (omite el análisis) o `--no-verify` (vetado por el plan).
No las usé: saltarse la compuerta no está autorizado por el plan. Levantar el stack (`make up`) está en el checkout
principal, que el plan prohíbe tocar.

Tampoco funcionó `tools/dev/test-aislado.sh` (exige el contenedor `hefesto-scaffold-app-frankenphp`/`-mariadb`, que no corren).
Sustituto: `docker run` con la imagen `dg-test-php85:local`, el vendor del checkout principal en solo lectura y el worktree
montado también en `/tmp/hefesto-pr30` (ruta fija de ese vendor). Los tests de `tests/Generador` no usan BD. Ver `verificacion.txt`.

Para cerrar: levantar el stack y repetir el commit, o autorizar `PHPSTAN_HOOK_OMITIR=1` para este commit:
git commit --only -m "repos-locales: composer update con --no-plugins (los plugins del composer.json destino ejecutaban código aunque hubiera --no-scripts)" -- tools/repos-locales.php tests/Generador/ReposLocalesAislaPluginsTest.php
