# org-ghcr-atencionvecino-r2: ajustes de la revisión y Dependabot fuera del Xeon

## Diagnóstico
La rama `bugfix/ghcr-organizacion` ya tiene el cambio de imagen a minúsculas y `environment: produccion` (slug
`org-ghcr-atencionvecino`, 3 commits sobre origin/develop). Codex pidió CAMBIOS en `revision-1.md` de ese slug, todos sobre el test
`tests/Unit/ImagenOrganizacionTest.php`:
- líneas 7 y 23: Codex pidió pasarlo a Pest, pero el repo NO tiene Pest (composer.json trae `phpunit/phpunit ^13`, CI corre `./vendor/bin/phpunit`, los 32 tests Unit son `extends TestCase`): el test sigue en PHPUnit. Corrección del arquitecto tras `bloqueo-resuelto.md` del constructor;
- líneas 195-208: borra las expresiones `${...}`/`$VAR` antes de buscar mayúsculas, así que una definición
  `IMAGEN=ghcr.io/${GITHUB_REPOSITORY}` sin normalizar pasaría;
- líneas 304-323: el caso de `limpieza-ghcr.yml` no exige que el `DELETE` use el mismo prefijo `/$PREFIJO/$OWNER/packages/...` que el listado;
- línea 223: `str_starts_with()` acepta `ghcr.io/muni-graneros/muni-php-runtime-malicioso` como excepción.
Además, el 2-dic César apagó el CI del Xeon (`RUNNER_CI=github`), pero los `runs-on` de `ci.yml` (45, 176, 223) y `secretos.yml` (34)
siguen mandando los PR de Dependabot al runner `xeon-ci` con `|| github.actor == 'dependabot[bot]'`: esos jobs quedarían en cola para siempre.
Desde el 2-dic no hay carga en el Xeon: el test se ejecuta en el CI del PR de GitHub, no en local.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: son aserciones de un test que lee archivos y un fragmento de expresión YAML.

## Tarea 1: el test (PHPUnit, como el resto del repo) endurece sus tres comprobaciones
- `tests/Unit/ImagenOrganizacionTest.php` sigue en PHPUnit (`extends TestCase`), como todo `tests/Unit`. Se conservan todos los casos que hoy existen.
- Mayúsculas: además de la regla actual, cada línea que escribe `IMAGEN=`/`IMAGE_NAME=` en `$GITHUB_ENV` debe normalizar a minúsculas:
  contener `,,}` (expansión bash) o un `tr '[:upper:]' '[:lower:]'`, o ser un literal en minúsculas. Un caso explícito comprueba
  que la normalización de `Graneros-Municipalidad/atencionvecino` da `graneros-municipalidad/atencionvecino` ejecutando la expansión
  con `bash -c` sobre la misma expresión que usa el workflow (solo bash local, sin red).
- Limpieza: exigir que el listado y el `DELETE` de `limpieza-ghcr.yml` usen ambos el prefijo seleccionado `/$PREFIJO/$OWNER/packages/`
  (o el nombre de variable que use el workflow), con aserciones separadas.
- Excepción de la imagen base: separar tag (`:...`) y digest (`@...`) y comparar el nombre exacto con `ghcr.io/muni-graneros/muni-php-runtime`.
  Un caso con el texto `ghcr.io/muni-graneros/muni-php-runtime-malicioso:1` debe ser rechazado por la función de excepción.
Comando de verificación (sin carga): `bash -c 'grep -q "muni-php-runtime-malicioso" tests/Unit/ImagenOrganizacionTest.php && php -l tests/Unit/ImagenOrganizacionTest.php'`,
registrado primero con `--rojo`. El test Pest lo ejecuta el CI del PR.

## Tarea 2: Dependabot ya no va al Xeon
- En cada `runs-on:` de `.github/workflows/*.yml`, quitar exactamente ` || github.actor == 'dependabot[bot]'` y dejar el resto igual.
- NO tocar las condiciones `!= 'dependabot[bot]'` de los `if:` (p. ej. `imagen.yml:62`): impiden desplegar desde Dependabot.
Test de aceptación: un caso nuevo en el mismo test exige que ninguna línea `runs-on:` contenga `dependabot[bot]`.
Comando de verificación: `bash -c '! grep -nE "runs-on:.*dependabot\[bot\]" .github/workflows/*.yml && php -l tests/Unit/ImagenOrganizacionTest.php'`, registrado primero con `--rojo`.

## Verificación final
- El constructor registra como `final`: `python3 -c 'import yaml,glob;[yaml.safe_load(open(f)) for f in glob.glob(".github/workflows/*.yml")]'`,
  `actionlint .github/workflows/*.yml` y `php -l tests/Unit/ImagenOrganizacionTest.php`.
- El arquitecto empuja la rama, abre el PR a `develop` en `Graneros-Municipalidad/atencionvecino` y registra
  `verificar.sh org-ghcr-atencionvecino-r2 final 'gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/atencionvecino'`
  (todo pass/skipping, headRefOid = HEAD). Ahí corren PHPUnit, la suite y PHPStan.

## Fuera de alcance
- Sin docker, sin composer install, sin Pest/PHPStan/suites locales, sin `~/bin/carga-segura`, sin editar verificacion.txt a mano.
- No tocar la lógica de despliegue, rollback ni migraciones; no tocar composer.json ni composer.lock.
- El constructor no hace push: push y PR los hace el arquitecto.

PLAN_LISTO
