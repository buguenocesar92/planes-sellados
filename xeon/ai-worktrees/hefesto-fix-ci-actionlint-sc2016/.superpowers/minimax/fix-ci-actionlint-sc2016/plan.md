# fix-ci-actionlint-sc2016 — actionlint limpio en el paso «Crear la base de portabilidad en MariaDB»

Repo: hefesto-scaffold, rama `fix/ci-actionlint-sc2016` desde `origin/develop`. Solo commits locales.

## Diagnóstico
- `actionlint .github/workflows/ci.yml` reporta `ci.yml:168:9 SC2016` (shellcheck): el `run:` del paso «Crear la base
  de portabilidad en MariaDB» (`ci.yml:167-173`) pasa código PHP a `php -r '…'` entre comillas simples, y shellcheck
  cree que `$pdo` debía expandirse. Es intencional: `$pdo` es una variable de PHP, no de shell.
- No bloquea (ningún workflow corre actionlint), pero ensucia la verificación local y la de quien adopte el CI.
- El paso vive entre `# BASE-DE-PORTABILIDAD-INICIO/FIN` (`tools/aplicar-motor-db.php:277` lo quita con
  `--db=postgres`) y `tests/Generador/MotorPostgresTest.php:148-160` comprueba su contenido.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es una directiva de linter en un script de CI. Se sigue la convención de shellcheck
(`# shellcheck disable=SCxxxx` en la primera línea del script) en vez de reescribir el PHP para pasarlo por stdin.

## Tarea 1 — directiva de shellcheck en el run
En `.github/workflows/ci.yml`, paso «Crear la base de portabilidad en MariaDB», agregar como **primera línea** del
bloque `run: |` (misma indentación que `php -r '`):
```
# shellcheck disable=SC2016 # $pdo es una variable de PHP dentro de php -r, no de shell
```
Nada más cambia en el paso ni en el resto del archivo.

Test de aceptación: en `tests/Generador/MotorPostgresTest.php`, dentro del test que ya comprueba `$orden`
(`:155-160`), agregar a la cadena de `expect($orden)`:
```php
        ->and(strtok($orden, "\n"))->toStartWith('# shellcheck disable=SC2016')
```
(rojo antes del cambio de `ci.yml`, verde después).

Verificación (con `$S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; el constructor ya corre dentro de carga-segura: no anidar):
- rojo: `bash $S/verificar.sh fix-ci-actionlint-sc2016 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/MotorPostgresTest.php'`
- verde: `bash $S/verificar.sh fix-ci-actionlint-sc2016 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/MotorPostgresTest.php'`
- `bash $S/verificar.sh fix-ci-actionlint-sc2016 1 'actionlint .github/workflows/ci.yml'` (salida 0, sin hallazgos).

## Tarea 2 — cierre
Entrada en `CHANGELOG.md`, sección «Sin publicar», bajo la entrada existente de `MigracionesPortablesTest`:
«`ci.yml`: el paso que crea la base de portabilidad en MariaDB ya no da SC2016 en actionlint».
Verificación (salida 0), con `bash $S/verificar.sh fix-ci-actionlint-sc2016 2 '<cmd>'` y luego `final`:
- `actionlint .github/workflows/ci.yml`
- `php -d memory_limit=1G vendor/bin/pest tests/Generador/MotorPostgresTest.php`
- `php vendor/bin/pint --test tests`

## Fuera de alcance
Otros pasos y workflows, `tools/aplicar-motor-db.php`, agregar actionlint al CI. Nunca push, PR ni CI.

PLAN_LISTO
