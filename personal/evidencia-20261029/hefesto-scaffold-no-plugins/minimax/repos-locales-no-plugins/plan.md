# Plan repos-locales-no-plugins: `composer update` sin ejecutar plugins de repos ajenos

## Reglas generales
- Directorio: `/home/cesar/Dev/worktrees/hefesto-scaffold-no-plugins` (rama `fix/repos-locales-no-plugins`, desde `develop` de `~/Dev/personal/hefesto-scaffold`). NO toques el checkout `~/Dev/personal/hefesto-scaffold`, que tiene trabajo de otra sesión.
- Prohibido: push, merge, stash, reset --hard, checkout -- y `--no-verify`. Un commit en español, sin atribución a IA, con `git add -- <rutas> && git commit --only -m "..." -- <rutas>`.
- Tests desde este worktree: SIEMPRE `tools/dev/test-aislado.sh no-plugins <args de pest>` (base propia, sin `--parallel`); nunca `make test` (prueba el checkout principal). Lee `.ai/rules/tests.md` antes de escribir el test. Si hace falta `vendor/`, el script indica cómo; no copies ni enlaces el `vendor` del checkout principal.
- Pint: `tools/dev/test-aislado.sh no-plugins --pint` o `vendor/bin/pint --dirty --format agent` sobre los archivos tocados.
- Evidencia: `.superpowers/minimax/repos-locales-no-plugins/verificacion.txt`, con `2>&1 | tee -a`.

## Diagnóstico
`tools/repos-locales.php:126-128` arma `composer update <paquetes> --no-install --no-scripts --no-interaction --no-audit --no-progress`, SIN `--no-plugins`.
- Los nombres de paquete vienen del `composer.json` del proyecto destino y de repos hermanos bajo `~/Dev`.
- `--no-scripts` no impide que Composer cargue y ejecute los plugins que declara ese `composer.json`. Si el proyecto destino no lo escribiste tú, se ejecuta su código.
- El scaffold municipal ya lo resolvió: `tools/aplicar-frontend-inertia-react.php`, cerca de la línea 536, agrega `--no-plugins` con un comentario explicativo.

## Tarea 1: agregar `--no-plugins` y probarlo
- **Test primero.** Busca cómo prueban hoy las herramientas de `tools/` los tests de `tests/` (por ejemplo `tests/Generador/Nucleo/PresetsRealesTest.php`, que menciona `repos-locales`) y sigue ese patrón. Si existe un test de `repos-locales.php --sincronizar-lock`, amplíalo. Si no existe, crea uno que:
  - prepare en un directorio temporal un proyecto mínimo con un `composer.json` que requiera un paquete `hefesto/laravel-x` y un repo hermano local con ese paquete, como lo espera `repos-locales.php` (léelo para saber qué necesita);
  - ponga al principio del `PATH` un `composer` falso (script ejecutable) que escriba sus argumentos en un archivo y salga 0;
  - ejecute `php tools/repos-locales.php ... --sincronizar-lock` sobre ese proyecto;
  - compruebe que la línea capturada de `composer update` contiene `--no-plugins` y `--no-scripts`.
- **Rojo.** El test debe fallar antes del cambio. Anótalo.
- **Cambio.** En `tools/repos-locales.php`, agrega `--no-plugins` a la línea del `composer update`, con un comentario de dos líneas en el mismo tono que el del scaffold municipal: `--no-scripts` sin `--no-plugins` no aísla nada.
- **Verificación.** Corre el test nuevo y la suite del área con `tools/dev/test-aislado.sh no-plugins <archivo o directorio>`. Corre también `php -l tools/repos-locales.php`. No hace falta la suite completa si tarda más de 10 minutos; en ese caso anótalo.
- **Commit.** «repos-locales: composer update con --no-plugins (los plugins del composer.json destino ejecutaban código aunque hubiera --no-scripts)» `-- tools/repos-locales.php <test>`.

## Fuera de alcance
- `tools/aplicar-frontend-*.php`: el triage los dio por falsos positivos.
- Propagar el cambio a otros repos.

PLAN_LISTO
