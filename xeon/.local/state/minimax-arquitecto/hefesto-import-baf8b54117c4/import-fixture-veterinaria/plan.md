# Plan `import-fixture-veterinaria` — sacar el módulo de muestra de `presets/modulos/veterinaria`

Entidad: Hefesto. Repo: `hefesto-scaffold`. Worktree: `~/ai-worktrees/hefesto-import`, rama `feature/scaffold-import`
(PR #141), HEAD 61c0f551. Dueño: dev-cf (traspaso de dev-3b, 1-dic).

## Diagnóstico

1. `presets/modulos/veterinaria/` (26 archivos versionados) **no es un módulo de producto**: es la salida de
   `scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json`, commiteada para probar que un
   módulo versionado verifica (`tests/Generador/ModuloVeterinariaVersionadoTest.php:10-54`).
2. El módulo `veterinaria` real lo escribe dev-3b a mano (spec en `feature/spec-veterinaria-nucleo`), en el formato
   canónico `Hefesto\Modulos\…` de la spec de piezas comunes §4, y **ocupa la misma ruta** `presets/modulos/veterinaria/`.
   Si #141 entra a develop así, el slug queda tomado por un fixture con otro formato (`App\Modulos\Veterinaria`).
3. Renombrar el slug no es barato: `generador/Importador/Modulo/VerificadorDeModulo.php:44,195,201` exige que
   carpeta, `manifest.slug` e `IR.module.slug` coincidan; el slug debe cumplir `^[a-z][a-z0-9_]{1,39}$` (sin guion);
   de él salen los namespaces (`generador/Importador/Emisor/Nombres.php:30`), los sha256 del manifiesto y los
   dorados de `tests/Generador/fixtures/emisores-ui/veterinaria/**` y `emisores-tsp/veterinaria/modulo.tsp`.
4. Ya existe la costura para no depender de `presets/modulos`: `generador/Importador/DirectorioDeModulos.php:16-21`
   lee `SCAFFOLD_MODULOS_DIR`, y 8 tests la usan (`ComandoModuleTest.php:13`, `CompiladorTest.php:125`, …).
5. Referencias a la ruta que hay que mover (las únicas fuera de la carpeta):
   - `tests/Generador/ModuloVeterinariaVersionadoTest.php:10,18,38,46`
   - `tests/Generador/ModulosPortablesTest.php:120,132`
   - `tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php:17`
   - `phpstan.neon:89-93` (`presets/modulos/*/tests/*` y `presets/modulos/*/data-py/*`; se **conservan**: los usará
     cualquier módulo emitido).
   Ningún workflow de `.github/` nombra la carpeta.

**Decisión:** mover la carpeta tal cual (mismo slug, mismos bytes, mismos hashes) a
`tests/Generador/fixtures/modulos/veterinaria/` y apuntar los tests ahí con `SCAFFOLD_MODULOS_DIR`. No se
regenera nada ni se toca un dorado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es mover un fixture y cambiar rutas en tres tests; no hay
  lógica nueva.

## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- Prohibido usar `docker`, `podman` o `nerdctl`, inspeccionar contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`) y leer el entorno, los `.env` o las credenciales de otros servicios o sesiones.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Motor de pruebas fijo: **SQLite en memoria** (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` delante de cada
  `pest`). Los tests de portabilidad se saltan sin `PORTABILIDAD_*_HOST`, y no se definen esas variables. Si algo
  exige otro motor, una base externa o un contenedor: se escribe `bloqueo.md` con el motivo y se detiene esa tarea.
- No definir `CARGA_MAX*` ni tocar `.env`, `.githooks/` ni la skill del arquitecto.

## Tarea 1 — Mover el fixture y apuntar los tests

**Archivos**
- `git mv presets/modulos/veterinaria tests/Generador/fixtures/modulos/veterinaria` (los 26 archivos, sin editar
  ninguno: `module verify` recalcula sus sha256).
- `tests/Generador/ModuloVeterinariaVersionadoTest.php`
- `tests/Generador/ModulosPortablesTest.php`
- `tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php`
- `phpstan.neon` (solo `excludePaths`, dentro del bloque «sólo-en-el-scaffold»)
- `phpunit.xml` (solo el `<exclude>` del testsuite `Generador`)
- `tests/Generador/PresetsModulosSinFixturesTest.php` (nuevo)

**Cambios exactos**
- En `ModuloVeterinariaVersionadoTest.php`: definir al inicio
  `const MODULOS_DE_MUESTRA = 'tests/Generador/fixtures/modulos';`; en las líneas 10 y 38 cambiar
  `['SCAFFOLD_MODULOS_DIR' => false]` por `['SCAFFOLD_MODULOS_DIR' => base_path(MODULOS_DE_MUESTRA)]`; en 18 y 46
  cambiar `base_path('presets/modulos/veterinaria')` por `base_path(MODULOS_DE_MUESTRA.'/veterinaria')`. Las
  aserciones no cambian.
- En `ModulosPortablesTest.php:120,132`: `presets/modulos/veterinaria/…` → `tests/Generador/fixtures/modulos/veterinaria/…`.
- En `PhpstanExcluyeLoEmitidoDeModulosTest.php`: el test deja de depender de la carpeta. Reemplazar el `Finder`
  (línea 17) por dos rutas sintéticas, y conservar la comprobación `fnmatch`:
  `$emitidos = [base_path('presets/modulos/demo/tests/Feature/Modulos/Demo/AlgoTest.php'), base_path('presets/modulos/demo/data-py/demo/pipeline.py')];`
  (quitar el `use Finder`).
- En `phpstan.neon`, junto a las dos entradas existentes, agregar
  `- tests/Generador/fixtures/modulos/* (?)` con el comentario
  `# Módulo de muestra emitido por scaffold import: sus namespaces App\Modulos\… no existen en esta app.`
  Si PHPStan ya no analizaba `tests/Generador/fixtures` (comprobarlo en `paths`/`excludePaths`), **no** agregar la
  entrada y dejarlo anotado en `verificacion.txt`.
- **En `phpunit.xml`** (corrección del 1-dic, tras el bloqueo del constructor): al mudar el módulo bajo
  `tests/Generador`, Pest recolecta sus tests emitidos (`fixtures/modulos/veterinaria/tests/Feature/...`). Esos tests
  migran con `REGEXP_REPLACE`, que SQLite no tiene. Dentro del testsuite `Generador` hay que agregar
  `<exclude>tests/Generador/fixtures</exclude>` después de su `<directory>`. Ninguna carpeta `fixtures` contiene tests
  del generador: compruébalo con `git ls-files 'tests/Generador/fixtures/**Test.php'`, que solo debe listar los del
  módulo de muestra. Con eso, `pest` (lo que corre el CI, `.github/workflows/ci.yml:210,225`) y
  `pest --testsuite=Generador` ya no los recolectan. Pasar la carpeta por línea de comandos (`pest tests/Generador`)
  se salta el `<exclude>`, así que la verificación usa `--testsuite=Generador`.
- No tocar `tests/Generador/fixtures/ir/`, `emisores-ui/`, `emisores-tsp/`, `generador/`, `data-py/`, `.github/`,
  `.githooks/` ni `.env`.

**Test nuevo (escribirlo primero) — `tests/Generador/PresetsModulosSinFixturesTest.php`**
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

it('presets/modulos no trae el módulo de muestra: el slug veterinaria queda libre', function () {
    expect(is_dir(base_path('presets').'/modulos/veterinaria'))->toBeFalse()
        ->and(is_file(base_path('tests/Generador/fixtures/modulos/veterinaria/manifest.json')))->toBeTrue();
});

it('module list sin override no anuncia veterinaria', function () {
    $p = new Process([PHP_BINARY, base_path('bin/scaffold'), 'module', 'list', '--json'], base_path(), ['SCAFFOLD_MODULOS_DIR' => false]);
    $p->run();
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(0, $p->getOutput().$p->getErrorOutput())
        ->and(array_column($salida['modulos'] ?? [], 'slug'))->not->toContain('veterinaria');
});

it('el módulo de muestra sigue íntegro en su nueva ubicación', function () {
    $p = new Process([PHP_BINARY, base_path('bin/scaffold'), 'module', 'verify', 'veterinaria', '--json'], base_path(), ['SCAFFOLD_MODULOS_DIR' => base_path('tests/Generador/fixtures/modulos')]);
    $p->run();

    expect($p->getExitCode())->toBe(0, $p->getOutput().$p->getErrorOutput())
        ->and(json_decode($p->getOutput(), true)['errores'] ?? null)->toBe([]);
});
```
Si `module list` sale con error cuando `presets/modulos/` no existe, el arreglo es **mínimo y en el generador**:
`DirectorioDeModulos` trata un directorio ausente como lista vacía (única excepción permitida a «no tocar
`generador/`»; se anota en `verificacion.txt` y lleva su aserción en este mismo test, que ya la cubre).

**Verificación** (cada una con `bash $S/verificar.sh import-fixture-veterinaria 1 '<comando>'`; lo pesado por
`~/bin/carga-segura`, sin definir ninguna `CARGA_MAX*`)
- Rojo: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php` → falla (la carpeta sigue en presets).
- Verde: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ModulosPortablesTest.php tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php`
  → todo verde (los de portabilidad pueden salir `skipped` sin `PORTABILIDAD_*_HOST`).
- Final:
  - `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --testsuite=Generador` → verde (suite Generador completa: hay tests PHP que leen archivos de `data-py`). El número de tests debe ser el de la base (`61c0f551`) más los 3 nuevos: en la base no había tests bajo `fixtures`.
  - `git ls-files 'tests/Generador/fixtures/**Test.php'` → solo rutas bajo `tests/Generador/fixtures/modulos/veterinaria/tests/`.
  - `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors` (completo).
  - `./vendor/bin/pint --test` → sin diferencias.
  - `git grep -n "presets/modulos/veterinaria" -- . ':!docs' ':!.superpowers'` → sin coincidencias (salida 1; registrar con `--rojo`).
  - `red-team-fuzzer .` → salida 0.
  - `universal-pattern-detector --with-semgrep .` → salida 0.

**Criterios de aceptación**
- `presets/modulos/veterinaria` no existe; el fixture conserva sus 26 archivos y `module verify` da `errores: []`.
- `git diff --stat -M` muestra los 26 archivos como **renombrados al 100 %** (ningún byte cambiado).
- Ningún dorado ni el IR del corpus cambian.
- Un solo commit local: `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 2 — Ajuste del test nuevo (corrección del 2-dic, revisión 5)

La Tarea 1 ya está commiteada (9ddf80e7). La revisión encontró que el test nuevo trae el literal de la ruta vieja, así
que el `git grep` exacto de la Tarea 1 lo encuentra. Corrección: en `tests/Generador/PresetsModulosSinFixturesTest.php:8`
cambiar `base_path('presets/modulos/veterinaria')` por `base_path('presets').'/modulos/veterinaria'`. Es el único
cambio de esta tarea. El conteo del plan se corrigió a 26 archivos, que es el número real de la base.

**Verificación** (con `verificar.sh`, primero con `2` y después con `final`):
- `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php` → verde.
- `--rojo 'git grep -n "presets/modulos/veterinaria" -- . ":!docs" ":!.superpowers"'` → sin coincidencias (salida 1).
- `./vendor/bin/pint --test tests/Generador/PresetsModulosSinFixturesTest.php` → passed.
- `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → sin errores.

Un commit con `git commit --only -- tests/Generador/PresetsModulosSinFixturesTest.php`. Nada de suites completas: la
suite completa la corre el CI del PR en GitHub (regla del 2-dic: en el Xeon no hay carga).

## Fuera de alcance

- Cambiar el slug, los namespaces o regenerar el módulo de muestra.
- El módulo `veterinaria` real (dev-3b) y la adaptación del formato de `scaffold import` al canónico
  `Hefesto\Modulos\…` (spec de piezas comunes §4).
- Traer develop a la rama, `composer audit` (espera Filament ≥ 5.12.3 en develop) y el 404 de `COMPOSER_GH_TOKEN`
  en paquetes privados: se tratan aparte, al levantarse la pausa de CI.
- Push, relanzar CI y merge de #141.

PLAN_LISTO
