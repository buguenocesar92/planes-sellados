# Plan r3: req-throws-autoload, el cargador propio no pisa el registro de Composer

## Diagnóstico

La crítica retroactiva de Opus sobre el plan `req-throws-autoload` (`critica-plan.md`, objeción 3) encontró un defecto real en el código ya construido:

- En `tests/Generador/Modulos/Requerimientos/Arranque.php:33-35` hay `new ClassLoader(base_path('vendor'))` y `->register(true)`. Con `vendorDir` definido y `$prepend = true`, `vendor/composer/ClassLoader.php:395-396` hace `self::$registeredLoaders = array($this->vendorDir => $this) + self::$registeredLoaders`. La clave es la misma que la del cargador de Composer, así que este cargador lo reemplaza en el registro estático.
- Desde ese momento, `ClassLoader::getRegisteredLoaders()` ya no contiene ningún cargador que conozca `Illuminate\Foundation\Application`. Lo usan `vendor/laravel/framework/src/Illuminate/Foundation/Application.php`, `vendor/filament/support/src/helpers.php` y `vendor/composer/InstalledVersions.php`.
- Reproducido por el arquitecto con un script fuera del repo:
  - antes de registrar, `contains(findFile(Application) !== false)` da true;
  - con `new ClassLoader($vendor)` y `register(true)` da **false**;
  - con `new ClassLoader()` sin `vendorDir` sigue en **true**.
- Objeción 4, también real: el grep negativo no detecta que alguien borre los dos casos o cambie la clase. Se agregan verificaciones positivas.

Respuesta a las objeciones que no aplican:
- Objeciones 1 y 5: la crítica se pidió con el plan ya construido; los commits y la evidencia ya existen. La evidencia remota la registra solo el arquitecto.
- Objeción 2: `374228d3` es la referencia del mismo arreglo en otra rama, el núcleo común de dev-da. No se cita en el código.
- Objeción 6: se acepta como aclaración y queda en «Fuera de alcance».

Respuesta a la crítica de este r3 (Opus):
- Se aplican las objeciones 1 (Pint), 2 (imports y tipos), 3 (ValidadorTransicionesTest y declarar MariaDB) y 4 (criterio del rojo).
- Objeción 5: los flags existen. `vendor/phpunit/phpunit/src/TextUI/Configuration/Cli/Builder.php` los define, y la evidencia de `req-throws-autoload-r2` ya los usó con exit 0. Si no existieran, la objeción 4 aplicada frena el rojo falso.
- Objeción 6: `phpstan.neon:30-36` analiza `app`, `tools`, `generador` y `presets`, no `tests/`. Estos dos archivos quedan fuera de PHPStan y la sintaxis la cubre `php -l`. PHPStan completo no aporta nada sobre un cambio solo en `tests/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es un cambio de un argumento y una aserción.

## Tarea 1: el registro de Composer queda intacto

1. En `tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`, en el mismo cambio:
   - agrega `use Composer\Autoload\ClassLoader;` y `use Illuminate\Foundation\Application;` junto a los `use` existentes, en orden alfabético;
   - dentro del `it(...)` existente, después de `Arranque::registrarAutoload();`, agrega a la cadena de `expect`:
   ```php
       ->and(collect(ClassLoader::getRegisteredLoaders())
           ->contains(fn (ClassLoader $loader): bool => $loader->findFile(Application::class) !== false))->toBeTrue();
   ```
   El `it` queda con tres aserciones: las dos `class_exists` más esta.
2. Rojo, antes de tocar `Arranque.php`:
   `bash $S/verificar.sh req-throws-autoload-r3 1 --rojo '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'` → exit ≠ 0. En el bloque, la salida tiene que contener «Failed asserting that false is true» y el extracto de código que muestra Pest con `getRegisteredLoaders`; las dos `class_exists` ya pasan con el código actual. Si el rojo sale por otro motivo, escribe bloqueo.md y PARA.
3. En `tests/Generador/Modulos/Requerimientos/Arranque.php`, cambia `new ClassLoader(base_path('vendor'))` por `new ClassLoader()`. Agrega al comentario existente una línea: «Sin vendorDir: con él, register(true) reemplazaría a Composer en ClassLoader::getRegisteredLoaders().» No cambies nada más.
4. Verde: el mismo comando sin `--rojo` → exit 0, con «(3 assertions)». El único aviso esperado es el de `.env` inexistente: el worktree no lo tiene y no se crea.
   También el test del módulo que no usa base de datos, junto con el anterior y en el mismo proceso:
   `bash $S/verificar.sh req-throws-autoload-r3 1 '~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ValidadorTransicionesTest.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.
   Los tests del módulo que llaman a `preparar()` necesitan MariaDB y quedan fuera de esta verificación local. Los cubre la CI del PR #213 (evidencia remota más abajo).
5. Verificaciones positivas, cada una con `bash $S/verificar.sh req-throws-autoload-r3 1 '<cmd>'`:
   - `test "$(command grep -c "toThrow(TenantNoResuelto::class)" tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php)" = 1 && test "$(command grep -c "toThrow(YaSellado::class)" tests/Generador/Modulos/Requerimientos/ProbanzaTest.php)" = 1` → exit 0.
   - `! command grep -rnE "^[[:space:]]*\}\)->throws\(" tests/Generador/Modulos/Requerimientos/` → exit 0.
   - `! command grep -n "new ClassLoader(base_path" tests/Generador/Modulos/Requerimientos/Arranque.php` → exit 0.
   - `php -l tests/Generador/Modulos/Requerimientos/Arranque.php && php -l tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php` → exit 0.
   - Formato: `./vendor/bin/pint tests/Generador/Modulos/Requerimientos/Arranque.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php && ./vendor/bin/pint --test tests/Generador/Modulos/Requerimientos/Arranque.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php` → exit 0. Si Pint cambia algo, vuelve a correr los dos comandos verdes del paso 4.
6. Commit con `git commit --only -- tests/Generador/Modulos/Requerimientos/Arranque.php tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php`, mensaje en español y sin atribución a IA. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh req-throws-autoload-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh req-throws-autoload-r3 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh req-throws-autoload-r3 final 'test -z "$(git status --short --untracked-files=no)"'`

## Solo arquitecto (el constructor NO corre esto)

Evidencia remota del PR #213, cuando vuelva Actions:
`bash $S/verificar.sh req-throws-autoload-r3 final 'gh pr checks 213 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 213 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 213 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar. No leas ni crees `.env`. El vendor del worktree es propio: no lo copies ni lo enlaces.

## Fuera de alcance

- `tests/Generador/Modulos/Soporte/Arranque.php`, que registra el autoload al cargarse, antes de cualquier `class_exists` de Pest. No se toca.
- Los slugs `req-throws-autoload` y `req-throws-autoload-r2` y su evidencia.
- Código de `presets/` y cualquier otro test.

## Datos de cliente: no

Solo tests, CI y cargadores de clases; sin datos de clientes ni personales. Marcador agregado después del sellado para la crítica post hoc de otra casa; el plan sellado no cambia.

PLAN_LISTO
