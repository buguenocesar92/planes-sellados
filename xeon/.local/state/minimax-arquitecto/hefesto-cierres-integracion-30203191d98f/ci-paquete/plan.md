# Plan ci-paquete: la suite de hefesto/php corre con su propio vendor, no con el de la raíz

## Diagnóstico
- `8e45a34` agregó `orchestra/testbench` al `require-dev` del `composer.json` RAÍZ (+493 líneas de `composer.lock`)
  solo para que la suite de `packages/hefesto-php` arranque con el `vendor/` del monorepo. El `composer.json` raíz
  viaja a cada proyecto generado, que NO lleva `packages/` (`generador/.../Exclusiones.php` excluye `/packages`): les
  sumaría 7 paquetes de desarrollo inútiles.
- La causa es `.github/workflows/ci.yml:154-163` (agregado en `fix/cierres-ci`): corre
  `./vendor/bin/pest --test-directory=packages/hefesto-php/tests …` y `./vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon`
  con el vendor raíz. `tests/Generador/CiDelNucleoTest.php:350-370` fija esas dos líneas.
- El paquete declara sus propias dependencias de desarrollo (`packages/hefesto-php/composer.json`: laravel/framework,
  filament/filament, orchestra/testbench, pest, phpstan, pint, fakerphp/faker) y NO tiene `composer.lock` versionado;
  `.github/workflows/motor-declarativo.yml:162-165` ya instala el vendor del paquete así
  (`working-directory: packages/hefesto-php`, `composer install --no-interaction --no-progress --prefer-dist`).
- `c0cef5d` agregó `scanFiles` a `packages/hefesto-php/phpstan.neon` porque con el vendor raíz no se registra el
  PSR-4 de tests del paquete; con el vendor propio puede no hacer falta (verificar; si sigue haciendo falta, se queda).

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es configuración de CI y de dependencias, sin código de dominio.

## Tarea 1 — Revertir testbench de la raíz
- `git checkout 1671707 -- composer.json composer.lock` (estado tras el merge de develop, antes de `8e45a34`).
- Comprobar que el diff de `composer.json` y `composer.lock` contra `1671707` queda vacío y que `composer validate
  --no-check-publish` y `composer audit --locked` pasan.
- Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete 1 'git diff --quiet 1671707 -- composer.json composer.lock && composer validate --no-check-publish && composer audit --locked'`
- Commit: `git commit --only -m "deps: testbench sale del composer.json raíz; la suite de hefesto/php usa su propio vendor" -- composer.json composer.lock`
- Después: `composer install --no-interaction --no-scripts` en la raíz para que el vendor raíz vuelva a coincidir.

## Tarea 2 — ci.yml corre la suite del paquete con su vendor
Primero el test (rojo): en `tests/Generador/CiDelNucleoTest.php`, el test de la línea ~350 pasa a exigir en `ci.yml`,
dentro del mismo job que hoy tiene los pasos del paquete:
- un paso `composer install --no-interaction --no-progress --prefer-dist` con `working-directory: packages/hefesto-php`
  e `if: hashFiles('packages/hefesto-php/composer.json') != ''`;
- un paso `php -d memory_limit=1G vendor/bin/pest` con `working-directory: packages/hefesto-php` y el mismo `if`;
- un paso `vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress` con `working-directory:
  packages/hefesto-php` y el mismo `if`;
- y que ya NO exista `--test-directory=packages/hefesto-php/tests` en ningún workflow (ajusta la aserción de la línea
  ~369 en consecuencia, sin borrar lo que vigila de otros workflows).
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete 2 --rojo './vendor/bin/pest --colors=never tests/Generador/CiDelNucleoTest.php'`
Luego edita `ci.yml` (mismo job, mismos pins de acciones, sin servicios nuevos) para cumplirlo. Si `packages/hefesto-php/tests/Pest.php`
o `phpstan.neon` necesitan ajuste para correr desde su directorio con su vendor (rutas, `scanFiles` de `c0cef5d`),
ajústalos sin cambiar qué se prueba.
Verde (todo en serie):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete 2 './vendor/bin/pest --colors=never tests/Generador/CiDelNucleoTest.php && bash tools/security/check-workflow-policy.sh && bash tools/security/check-toolchain-pins.test.sh && (cd packages/hefesto-php && composer install --no-interaction --no-progress --prefer-dist -q && php -d memory_limit=1G vendor/bin/pest --colors=never && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress && vendor/bin/pint --test)'`
Esperado: todo con salida 0; Pest del paquete ≈1056 passed.
Commit: `git commit --only -m "ci: la suite y el PHPStan de hefesto/php corren con el vendor del paquete" -- .github/workflows/ci.yml tests/Generador/CiDelNucleoTest.php <y los archivos del paquete que tocaste>`

## Verificación final
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete final 'git diff --quiet 1671707 -- composer.json composer.lock && ./vendor/bin/pest --colors=never tests/Generador && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance
- `data-py/src/hefesto_crud/factory.py` (hallazgo de seguridad de develop, otro carril).
- Versionar un `composer.lock` del paquete.
- Cualquier cambio de comportamiento en `src/` del paquete.

PLAN_LISTO
