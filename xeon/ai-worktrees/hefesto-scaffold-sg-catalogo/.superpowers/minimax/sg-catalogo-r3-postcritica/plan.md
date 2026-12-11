> Copia del plan sellado `sg-catalogo-r3` para crítica post hoc (se selló con ARQ_CRITICA_PLAN=0). No se construye.

## Datos de cliente: no
Código de catálogo, CI y tests; sin datos de personas.

# Plan sg-catalogo-r3: el CI del #203 en verde y los rojos remotos que faltan

Repo `buguenocesar92/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo` ·
rama `feature/servicios-gestionados-catalogo`, PR real **#203** a `develop`.
Base de este plan: `4b4f673447195fc2a9a30c98fc75c0d3333159de` (HEAD al sellar = merge de `origin/develop` 9716b670 en
la rama). Carriles anteriores: `sg-catalogo` (descartado) y `sg-catalogo-r2` (`.superpowers/minimax/sg-catalogo-r2/plan.md`).
Scripts de este carril (no versionados, `.gitignore:54`): `.superpowers/minimax/sg-catalogo-r3/rojo-pr.sh` y
`.superpowers/minimax/sg-catalogo-r3/comprobar-tdd.sh`.

## Diagnóstico

### CI del #203, run 46837699789, job «Pint + Pest», cabeza 4b4f6734

Resumen literal del log: `Tests:    25 failed, 2 risky, 6 skipped, 1583 passed (9866 assertions)`. Clases en `FAIL`:
`CatalogoServiciosApiTest`, `EstadoEfectivoTest`, `ServicioCatalogoPanelTest`, `SincronizarServiciosTest` y
`LosTestsDelGeneradorNoViajanTest`. Son tres defectos distintos:

- **D1. El modelo no usa `HasFactory`.** 23 fallos con
  `BadMethodCallException: Call to undefined method App\Models\ServicioCatalogo::factory()` (el primero en
  `tests/Feature/Servicios/CatalogoServiciosApiTest.php:35`). `database/factories/ServicioCatalogoFactory.php:17-19` existe
  y declara `$model`, pero `app/Models/ServicioCatalogo.php:52` (`class ServicioCatalogo extends Model`) no usa el trait.
  Los 18 `ServicioCatalogo::factory(` de `tests/Feature/Servicios/` mueren antes de probar nada. Es el único modelo
  del carril; en todo `tests/` los otros dos modelos con `::factory(` (`User`, `Persona`) ya tienen `HasFactory`
  (`app/Models/User.php:22-23`, `app/Models/Persona.php:37-38`, que es el patrón a seguir: import de la fábrica y
  `/** @use HasFactory<XFactory> */`).
- **D2. Un test de `tests/Unit` lee `presets/`.** `tests/Generador/LosTestsDelGeneradorNoViajanTest.php:59` falla con
  `tests/Unit/Servicios/CatalogoApiContratoTest.php lee presets/: es un test del generador y va en tests/Generador`.
  El caso es `CatalogoApiContratoTest.php:19-22` («la copia del contrato en el preset de Astro es idéntica byte a
  byte»), que lee `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json` (línea 20). **Esa misma
  comprobación ya existe en `tests/Generador`**: `tests/Generador/FrontendAstroReactTest.php:197`
  (`->and(file_get_contents($contratoAstro))->toBe(file_get_contents($contrato))`, con `$contratoAstro` en la línea
  176). Moverlo duplicaría ese candado: el caso se **quita** de `CatalogoApiContratoTest.php`, y los otros tres casos
  (contrato en `schemas/`, ruta y controlador, que sí viajan) se quedan en `tests/Unit`. Ningún otro archivo de
  `tests/Feature` o `tests/Unit` contiene `presets/` (grep del arquitecto, 2-dic).
- **D3. `SincronizarServiciosTest` compara objetos por identidad.** `tests/Feature/Servicios/SincronizarServiciosTest.php:138`
  falla con `Failed asserting that two variables reference the same object.`: `->value('updated_at')` devuelve un
  Carbon nuevo en cada lectura, y `toBe` es `===`. El test nunca podía pasar. El comando
  (`app/Console/Commands/SincronizarServiciosCommand.php`, `updateOrCreate` sin cambios en la ficha) es el que debe
  probarse con el instante (`toEqual`), no con el objeto. Este defecto no estaba en el encargo del coordinador: lo
  muestra el mismo log.

Los fallos de D1 taparon el resto de cada test con base. Con `HasFactory`, el CI puede destapar defectos nuevos en
esos tests (por ejemplo `read:ssg` o `fillForm`, que r2 dio por buenos sin poder correrlos). Si aparecen, van a r4.

### El rojo remoto de r2 no vale (verificacion.txt de r2, bloque `tarea=2 rojo=1`, exit 0)

La rama `test/sg-catalogo-r2-rojo` era develop (a62d497a) más los cuatro tests con base, sin los enums del carril.
Pest abortó al **cargar** `EstadoEfectivoTest.php` (`->with([... EstadoCatalogo::Disponible ...])`, líneas 37-41 y 63)
con `Pest\Exceptions\DatasetMissing` y no corrió ningún test. El arquitecto lo reprodujo el 2-dic con
`pest --list-tests` sobre 9716b670 + los cuatro tests: `Pest\Exceptions\DatasetMissing … EstadoEfectivoTest.php`.
Con los cuatro enums agregados (`app/Enums/{CapacidadArcop,EstadoCatalogo,ModoIngreso,NivelServicio}.php`), la suite
entera carga (`--list-tests`: 1568 tests, sin `Exception` ni `Fatal`), y `pint --test app/Enums` pasa.

Ese rojo era el de las tareas 2 a 5 de `sg-catalogo` (los tests con base). El de D1 de r2 (fecha futura,
`c94bd99b` test / `b28016c0` arreglo) sí tiene rojo local válido en r2 (`tarea=3 rojo=1 exit=1`), pero no remoto. Este
plan rehace los dos como ramas de rojo del coordinador (Cierre, C4 y C5) y además registra el rojo remoto de D1-D3
sobre el run que ya existe del #203 (C1).

### Lo que comprobó el arquitecto el 2-dic (worktrees desechables, ya borrados)

| Comprobación | Árbol | Salida real |
|---|---|---|
| Rojo Tarea 1 | HEAD + `FabricaDelCatalogoTest` | `Tests: 2 failed (0 assertions)`, 2 × `Call to undefined method App\Models\ServicioCatalogo::factory()`, sin `SQLSTATE` |
| Verde Tarea 1 | + `HasFactory` | `FabricaDelCatalogoTest` + `CompuertaConFechaFuturaTest` + `tests/Unit/Servicios`: 50 en verde; `pint --test` pasa; PHPStan sobre el modelo y la fábrica: `[OK] No errors` |
| Rojo Tarea 2 | HEAD real | `Tests: 1 failed, 5 passed` con `tests/Unit/Servicios/CatalogoApiContratoTest.php lee presets/`, exit 1 |
| Verde Tarea 2 | sin el caso | `LosTestsDelGeneradorNoViajanTest` + `tests/Unit/Servicios`: 43 en verde; `FrontendAstroReactTest --filter="versiona el contrato OpenAPI"`: `1 passed (22 assertions)` |
| Tarea 3 | cambio de la Tarea 3 | `pint --test` y `php -l` pasan (el test necesita base: lo corre el CI) |
| Rama de rojo D1 | HEAD+T1..T3, arreglo de `b28016c0` revertido | `CompuertaConFechaFuturaTest`: `Tests: 9 failed` por `Failed asserting that two variables reference the same object.`; `FabricaDelCatalogoTest` pasa; `pint --test` y PHPStan del modelo pasan; `pest --list-tests` carga 1617 tests |
| `rojo-pr.sh` de r3 | PR 203 @ 4b4f6734 (solo lectura) | con las 5 clases y los 3 literales: `ROJO DEMOSTRADO`, exit 1; con 4 clases: `SOBRAN … LosTestsDelGeneradorNoViajanTest`, `NO DEMOSTRADO`, exit 0 |

`git revert` de `b28016c0` sobre el árbol con `HasFactory` choca en los imports (`use Carbon\CarbonInterface;` queda
pegado a los dos `use` nuevos): por eso la rama de rojo D1 usa `git apply -R --reject` (el hunk 1, solo el import,
se rechaza, y los hunks 2 y 3 entran limpios) y borra el import con `sed`. El resultado se comprueba contra
`b28016c0^` en C4.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un trait de Laravel que faltaba en un modelo, un caso de test duplicado que se quita y una aserción mal elegida; no hay variación de comportamiento ni acoplamiento que lo justifique.

## Reglas del constructor (valen en todas las tareas)

- Constructor Claude headless (`CONSTRUCTOR_MODELO=sonnet` basta). Orden: Tarea 1 → 2 → 3 → verificación final.
- **TDD**: en la Tarea 1 el test va en **su propio commit, antes del código**, con el asunto exacto del plan (lo comprueba
  `comprobar-tdd.sh`). En las tareas 2 y 3 el rojo es un test que ya existe y falla hoy. Commits locales con
  `git add -- <rutas>` y `git commit --only -m "…" -m "<porqué>" -- <rutas>`, en español, con el porqué y **sin ninguna
  atribución a IA** (ni `Co-Authored-By`, aunque el harness lo sugiera). Sin push, PR, merge ni rebase. Sin `git stash`
  ni cambio de rama. El pre-commit del repo corre Pint y PHPStan sobre los archivos staged: se tolera, no se salta con
  `--no-verify`; si falla, se corrige lo que señala.
- **Nada de carga en el Xeon.** En local solo corren los comandos literales de este plan: Pest sobre archivos sin base,
  `php -l`, PHPStan sobre los dos archivos de la Tarea 1, `git`, `grep` y, al final, `red-team-fuzzer` y
  `universal-pattern-detector`. Prohibido: Pest con base (cualquier test con `RefreshDatabase`, incluidos
  `SincronizarServiciosTest` y los otros tres de `tests/Feature/Servicios/` con base), `tools/dev/test-aislado.sh`,
  `~/bin/carga-segura`, la suite completa, PHPStan o Pint sobre el repo entero y `composer install`.
- **Regla de seguridad:** prohibido Docker (`docker`, `docker compose`, `podman`, `nerdctl`; este plan no tiene
  `## Docker permitido`). Prohibido inspeccionar procesos, contenedores o servicios ajenos (`docker ps`, `/proc/*/environ`,
  `ps e`, `systemctl show`). Prohibido leer `.env*` o variables `*_PASSWORD`, `*_TOKEN`, `*_KEY` o `*_SECRET`. Prohibido
  editar `verificacion.txt`, cualquier archivo bajo `.superpowers/` (salvo `reporte.md` de la verificación final y
  `bloqueo.md`) y `~/.local/state`. Prohibido tocar `.superpowers/minimax/sg-catalogo/` y `.superpowers/minimax/sg-catalogo-r2/`.
  Datos de prueba ficticios. Si algo exige romper una regla, se escribe `.superpowers/minimax/sg-catalogo-r3/bloqueo.md`
  con el error literal y se para.
- **`verificacion.txt` solo lo escribe `verificar.sh`.** Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Toda verificación va con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 <N|final> [--rojo] '<cmd>'`,
  desde `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo` y **tal cual está escrita**. Los comandos de rojo salen
  con 1 solo si el rojo queda demostrado (estado correcto y fallo por la razón esperada) y con 0 en cualquier otro caso:
  con `--rojo`, un 0 queda como rojo inválido. Si un rojo sale 0, `bloqueo.md` y parar.

## Tarea 1: `HasFactory` en `ServicioCatalogo`

Archivos exactos:
- `tests/Feature/Servicios/FabricaDelCatalogoTest.php` (nuevo, **commit propio antes del código**);
- `app/Models/ServicioCatalogo.php` (solo los dos imports y las dos líneas del trait).

Ningún otro modelo del carril necesita el trait (diagnóstico D1).

### 1.1 Test, literal, escrito primero y commiteado solo

Es un Feature **sin base**: `make()` arma el modelo en memoria y no escribe; `fake()` necesita la app, por eso no
va en `tests/Unit` (que no arranca la app: `tests/Pest.php:16-17`).

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoCatalogo;
use App\Models\ServicioCatalogo;
use Database\Factories\ServicioCatalogoFactory;

/**
 * Sin base: `make()` arma el modelo en memoria y no escribe nada. Los tests con
 * base del catálogo usan `ServicioCatalogo::factory()`; sin `HasFactory` en el
 * modelo mueren con BadMethodCallException antes de probar lo suyo.
 */
it('el modelo del catálogo expone su fábrica', function (): void {
    expect(ServicioCatalogo::factory())->toBeInstanceOf(ServicioCatalogoFactory::class);
});

it('la fábrica arma en memoria un servicio disponible', function (): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->make();

    expect($servicio->exists)->toBeFalse()
        ->and($servicio->estadoEfectivo())->toBe(EstadoCatalogo::Disponible);
});
```

Commit: `git add -- tests/Feature/Servicios/FabricaDelCatalogoTest.php` y
`git commit --only -m "test(servicios): el modelo del catálogo expone su fábrica" -m "<porqué: 23 tests con base del #203 mueren con BadMethodCallException en ServicioCatalogo::factory()>" -- tests/Feature/Servicios/FabricaDelCatalogoTest.php`.

### 1.2 Rojo local (HEAD = commit del test, modelo sin tocar)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 1 --rojo 'test "$(git log -1 --format=%s)" = "test(servicios): el modelo del catálogo expone su fábrica" || exit 0; git diff --quiet 4b4f673447195fc2a9a30c98fc75c0d3333159de -- app/Models/ServicioCatalogo.php || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/Servicios/FabricaDelCatalogoTest.php 2>&1)"; rc=$?; grep -E "undefined method|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +2 failed" <<<"$o" && grep -qF "Call to undefined method App\Models\ServicioCatalogo::factory()" <<<"$o" && ! grep -q SQLSTATE <<<"$o" && exit 1; exit 0'
```

Esperado: `Tests: 2 failed (0 assertions)` y 2 × `Call to undefined method App\Models\ServicioCatalogo::factory()`,
`exit=1`, `verificar.sh` con 0. Si aparece `SQLSTATE`, el test tocó la base: `bloqueo.md`.

### 1.3 Código

`app/Models/ServicioCatalogo.php`, nada más que esto (mismo patrón que `app/Models/Persona.php:5-9,37-38`):

- Entre `use Carbon\CarbonInterface;` y `use Illuminate\Database\Eloquent\Model;`, las dos líneas:

```php
use Database\Factories\ServicioCatalogoFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
```

- Justo después de `class ServicioCatalogo extends Model` / `{`, antes del docblock de `COMPUERTAS_DE_DISPONIBLE`:

```php
    /** @use HasFactory<ServicioCatalogoFactory> */
    use HasFactory;

```

Commit: `git commit --only -m "fix(servicios): el modelo del catálogo usa HasFactory" -m "<porqué>" -- app/Models/ServicioCatalogo.php`.

### 1.4 Verificación local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 1 './vendor/bin/pest --colors=never tests/Feature/Servicios/FabricaDelCatalogoTest.php tests/Feature/Servicios/CompuertaConFechaFuturaTest.php tests/Unit/Servicios'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 1 './vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Models/ServicioCatalogo.php database/factories/ServicioCatalogoFactory.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 1 'bash .superpowers/minimax/sg-catalogo-r3/comprobar-tdd.sh 4b4f673447195fc2a9a30c98fc75c0d3333159de "test(servicios): el modelo del catálogo expone su fábrica" "fix(servicios): el modelo del catálogo usa HasFactory" tests/Feature/Servicios/FabricaDelCatalogoTest.php && test "$(git diff HEAD~1 HEAD --numstat -- app/Models/ServicioCatalogo.php | cut -f1,2)" = "$(printf "5\t0")" && php -l app/Models/ServicioCatalogo.php && echo TAREA_1_OK'
```

Esperado: `Tests: 50 passed` (2 + 10 + 38), `[OK] No errors`, `TDD_OK …` y `TAREA_1_OK`, los tres con `exit=0`.
El modelo cambia en exactamente 5 líneas agregadas.

## Tarea 2: el caso que lee `presets/` sale de `tests/Unit`

Archivo exacto: `tests/Unit/Servicios/CatalogoApiContratoTest.php`.

### 2.1 Rojo local (antes de tocar nada; el test que falla ya existe)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 2 --rojo 'grep -qF "presets/astro-react" tests/Unit/Servicios/CatalogoApiContratoTest.php || exit 0; o="$(./vendor/bin/pest --colors=never tests/Generador/LosTestsDelGeneradorNoViajanTest.php 2>&1)"; rc=$?; grep -E "lee presets/|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +1 failed, 5 passed" <<<"$o" && grep -qF "tests/Unit/Servicios/CatalogoApiContratoTest.php lee presets/" <<<"$o" && exit 1; exit 0'
```

Esperado (el arquitecto lo corrió sobre 4b4f6734): `Tests:    1 failed, 5 passed (1085 assertions)` y
`tests/Unit/Servicios/CatalogoApiContratoTest.php lee presets/: es un test del generador y va en tests/Generador`,
`exit=1`. `LosTestsDelGeneradorNoViajanTest` está en `tests/Generador` (arranca la app) pero no usa base: solo recorre
archivos con `Finder`.

### 2.2 Cambio

Borrar el bloque completo, con la línea en blanco que le sigue (5 líneas, `CatalogoApiContratoTest.php:19-23`):

```php
it('la copia del contrato en el preset de Astro es idéntica byte a byte', function (): void {
    expect(fuenteDelCatalogoApi('presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'))
        ->toBe(fuenteDelCatalogoApi('schemas/openapi/headless-v1.json'));
});

```

No se crea ningún archivo en `tests/Generador`: `tests/Generador/FrontendAstroReactTest.php:197` ya exige la copia byte
a byte. Nada más cambia en el archivo.

Commit: `git commit --only -m "test(servicios): la copia del contrato en el preset se vigila desde tests/Generador" -m "<porqué: tests/Unit viaja al proyecto generado, que no lleva presets/; FrontendAstroReactTest ya compara las dos copias>" -- tests/Unit/Servicios/CatalogoApiContratoTest.php`.

### 2.3 Verificación local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 2 './vendor/bin/pest --colors=never tests/Generador/LosTestsDelGeneradorNoViajanTest.php tests/Unit/Servicios'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 2 './vendor/bin/pest --colors=never tests/Generador/FrontendAstroReactTest.php --filter="versiona el contrato OpenAPI"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 2 '! grep -rqF "presets/" tests/Feature tests/Unit && test "$(git diff HEAD~1 HEAD --numstat -- tests/Unit/Servicios/CatalogoApiContratoTest.php | cut -f1,2)" = "$(printf "0\t5")" && test "$(git diff --name-only HEAD~1 HEAD)" = tests/Unit/Servicios/CatalogoApiContratoTest.php && echo TAREA_2_OK'
```

Esperado: `Tests: 43 passed` (6 + 37), `Tests: 1 passed (22 assertions)` y `TAREA_2_OK`, los tres con `exit=0`.

## Tarea 3: la segunda sincronización se compara por instante, no por objeto

Archivo exacto: `tests/Feature/Servicios/SincronizarServiciosTest.php` (solo el caso «una segunda corrida no toca las
filas que no cambiaron», líneas 130-139). El código del comando no cambia.

### 3.1 Rojo

Es remoto y ya existe: run 46837699789 del #203, `SincronizarServiciosTest.php:138`,
`Failed asserting that two variables reference the same object.` Lo registra el coordinador en C1 (tarea 3). El
constructor no lo corre: el test usa `RefreshDatabase`.

### 3.2 Cambio

Las líneas

```php
    $antes = ServicioCatalogo::query()->where('slug', 'boletines')->value('updated_at');

    $this->travel(10)->minutes();
    $this->artisan('servicios:sincronizar')->assertExitCode(0);

    expect(ServicioCatalogo::query()->where('slug', 'boletines')->value('updated_at'))->toBe($antes);
```

pasan a ser, literal:

```php
    $antes = ServicioCatalogo::query()->where('slug', 'boletines')->value('updated_at');
    expect($antes)->not->toBeNull();

    $this->travel(10)->minutes();
    $this->artisan('servicios:sincronizar')->assertExitCode(0);

    // value() arma un Carbon nuevo en cada lectura: se compara el instante, no el objeto.
    expect(ServicioCatalogo::query()->where('slug', 'boletines')->value('updated_at'))->toEqual($antes);
```

(`toEqual` con dos `DateTimeInterface` compara el instante: si la segunda corrida tocara la fila, `updated_at` quedaría
10 minutos después y el test fallaría. El `not->toBeNull()` evita que dos `null` pasen en verde.)

Commit: `git commit --only -m "test(servicios): la segunda sincronización compara el instante y no el objeto" -m "<porqué>" -- tests/Feature/Servicios/SincronizarServiciosTest.php`.

### 3.3 Verificación local (estática; el verde lo da el CI del #203)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 3 'php -l tests/Feature/Servicios/SincronizarServiciosTest.php && grep -qF "value('"'"'updated_at'"'"'))->toEqual(\$antes);" tests/Feature/Servicios/SincronizarServiciosTest.php && grep -qF "expect(\$antes)->not->toBeNull();" tests/Feature/Servicios/SincronizarServiciosTest.php && ! grep -qF "toBe(\$antes)" tests/Feature/Servicios/SincronizarServiciosTest.php && test "$(git diff HEAD~1 HEAD --numstat -- tests/Feature/Servicios/SincronizarServiciosTest.php | cut -f1,2)" = "$(printf "3\t1")" && test "$(git diff --name-only HEAD~1 HEAD)" = tests/Feature/Servicios/SincronizarServiciosTest.php && echo TAREA_3_OK'
```

Esperado: `TAREA_3_OK`, `exit=0`.

## Verificación final (constructor)

En este orden, cada uno con `verificar.sh sg-catalogo-r3 final`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final './vendor/bin/pest --colors=never tests/Unit/Servicios tests/Feature/Servicios/CompuertaConFechaFuturaTest.php tests/Feature/Servicios/FabricaDelCatalogoTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final 'red-team-fuzzer /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final 'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final 'test -z "$(git status --short)" && test "$(git rev-list --count 4b4f673447195fc2a9a30c98fc75c0d3333159de..HEAD)" = 4 && echo ARBOL_LIMPIO'
```

Esperado: `Tests: 55 passed` (37 + 10 + 2 + 6), los dos escáneres con salida 0, `ARBOL_LIMPIO`. Después,
`.superpowers/minimax/sg-catalogo-r3/reporte.md`: los cuatro commits y las salidas de los rojos. Sin push.

## Cierre (coordinador)

**Constructor:** termina en la verificación final. No hace push, no crea ramas de rojo, no abre ni cierra PR.

**Coordinador** (desde `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo`, cuenta personal de `gh`, un CI a la vez,
push con `SKIP_PREPUSH_TESTS=1`). `R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo`.

- **C0. Sellar** con HEAD en 4b4f6734:
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar sg-catalogo-r3`.
- **C1. Rojo remoto de D1-D3, sobre el run que ya existe** (solo lee GitHub; no necesita Actions). Va **antes** de
  cualquier push a la rama real, porque exige que la cabeza del #203 siga en 4b4f6734:

  ```bash
  bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 3 --rojo 'bash .superpowers/minimax/sg-catalogo-r3/rojo-pr.sh 203 4b4f673447195fc2a9a30c98fc75c0d3333159de CatalogoServiciosApiTest EstadoEfectivoTest ServicioCatalogoPanelTest SincronizarServiciosTest LosTestsDelGeneradorNoViajanTest -- "Call to undefined method App\Models\ServicioCatalogo::factory()" "SincronizarServiciosTest.php:138" "CatalogoApiContratoTest.php lee presets/"'
  ```

  → `ROJO DEMOSTRADO`, `exit=1` (el arquitecto lo corrió en seco el 2-dic: así sale). `rojo-pr.sh` de r3 exige,
  además de cada `FAIL  Tests\…\<Clase>`: el conjunto **exacto** de clases en FAIL, la línea `Tests: … failed …
  passed` y la ausencia de `Pest\Exceptions\` y `PHP Fatal error` (un aborto al cargar no es rojo).
- **C2. Construir:** constructor Claude (`CONSTRUCTOR_MODELO=sonnet`), nunca `minimax-construye.sh`.
- **C3. Verde en el PR real** (cuando GitHub Actions de la cuenta personal vuelva a arrancar jobs; hoy está frenado por
  facturación):
  - `SKIP_PREPUSH_TESTS=1 git push origin feature/servicios-gestionados-catalogo`.
  - `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr.sh sg-catalogo-r3 final hefesto-scaffold 203`.
  - Si sale distinto de 0 (defectos nuevos que `HasFactory` destapa), no se sigue: van a r4.
- **C4. Rojo remoto de D1 de r2 (fecha futura)**, solo con C3 en verde. Rama `test/sg-catalogo-r3-rojo` = HEAD real
  más un commit que revierte **solo el código de producción** de `b28016c005c7c0fb75ec6bc6beb52dcfac31517d` (el
  `CHANGELOG.md` de ese commit no se toca; `HasFactory` y los tests quedan):

  ```bash
  R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo; W=/home/cesar/ai-worktrees/sgcat3-rama-rojo
  F=app/Models/ServicioCatalogo.php
  git -C "$R" worktree add -q --detach "$W" HEAD || exit 1
  cp -al "$R/vendor" "$W/vendor" || exit 1
  git -C "$R" show b28016c005c7c0fb75ec6bc6beb52dcfac31517d -- "$F" | git -C "$W" apply -R --reject   # sale 1: el hunk 1 (import) se rechaza, 2 y 3 entran
  test -f "$W/$F.rej" && ! grep -q compuertaProbada "$W/$F" || { echo "revert inesperado"; exit 1; }
  sed -i '/^use Carbon\\CarbonInterface;$/d' "$W/$F" && unlink "$W/$F.rej"
  (cd "$W" && php -l "$F" && ./vendor/bin/pest --colors=never --list-tests >/dev/null) || exit 1
  git -C "$W" add -- "$F"
  git -C "$W" commit -q --only -m "test(sg-catalogo-r3): rama de rojo remoto D1, no se fusiona" -m "Revierte solo el código de b28016c0 sobre la rama con HasFactory: CompuertaConFechaFuturaTest tiene que fallar en el CI y nada más." -- "$F"
  git -C "$R" branch test/sg-catalogo-r3-rojo "$(git -C "$W" rev-parse HEAD)"
  git -C "$R" worktree list --porcelain | grep -qx "worktree $W" && git -C "$R" worktree remove --force "$W"; git -C "$R" worktree prune
  ```

  Verificación local de la rama (el modelo de rojo es `b28016c0^` más exactamente lo que vino después en ese archivo:
  el comentario de d5f7b2f3 y `HasFactory`):

  ```bash
  bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final 'git rev-parse --verify -q refs/heads/test/sg-catalogo-r3-rojo >/dev/null && test "$(git rev-parse test/sg-catalogo-r3-rojo^)" = "$(git rev-parse HEAD)" && test "$(git diff --name-only HEAD test/sg-catalogo-r3-rojo)" = app/Models/ServicioCatalogo.php && test "$(git diff b28016c005c7c0fb75ec6bc6beb52dcfac31517d HEAD -- app/Models/ServicioCatalogo.php | grep -E "^[-+][^-+]" | sort)" = "$(git diff b28016c005c7c0fb75ec6bc6beb52dcfac31517d^ test/sg-catalogo-r3-rojo -- app/Models/ServicioCatalogo.php | grep -E "^[-+][^-+]" | sort)" && ! git show test/sg-catalogo-r3-rojo:app/Models/ServicioCatalogo.php | grep -qE "compuertaProbada|CarbonInterface" && git show test/sg-catalogo-r3-rojo:app/Models/ServicioCatalogo.php | grep -q "use HasFactory;" && echo RAMA_ROJO_D1_OK'
  ```

  Luego: `SHA=$(git rev-parse test/sg-catalogo-r3-rojo)`; `SKIP_PREPUSH_TESTS=1 git push origin test/sg-catalogo-r3-rojo`;
  `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head test/sg-catalogo-r3-rojo --title "NO FUSIONAR: rojo r3 sg-catalogo" --body "Solo evidencia TDD de sg-catalogo-r3 (D1 de r2, fecha futura): se cierra sin fusionar."`;

  ```bash
  bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final --rojo 'bash .superpowers/minimax/sg-catalogo-r3/rojo-pr.sh <PR_ROJO> <SHA> CompuertaConFechaFuturaTest -- "Failed asserting that two variables reference the same object"'
  ```

  → `ROJO DEMOSTRADO`, `exit=1`. Debe fallar **solo** `CompuertaConFechaFuturaTest` (9 casos: los 7 del dataset, el
  piloto y la restauración por elemento). Ningún otro test del carril usa fechas futuras (grep del arquitecto) y
  `FabricaDelCatalogoTest` pasa con el modelo sin arreglo.
- **C5. Rojo remoto de los tests con base de `sg-catalogo` (lo que el rojo de r2 no demostró).** Rama
  `test/sg-catalogo-r3-rojo-base` = develop 9716b670 más los cuatro enums del carril (para que los datasets carguen) y
  los cuatro tests con base tal como quedan en HEAD; sin modelo, fábrica, migración, comando, rutas ni panel:

  ```bash
  R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo; B=/home/cesar/ai-worktrees/sgcat3-rama-rojo-base
  RUTAS="app/Enums/CapacidadArcop.php app/Enums/EstadoCatalogo.php app/Enums/ModoIngreso.php app/Enums/NivelServicio.php tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php"
  git -C "$R" worktree add -q --detach "$B" 9716b670da5d699b101d9a75508474e79f96e63f || exit 1
  cmp -s "$R/composer.lock" "$B/composer.lock" || { echo "composer.lock distinto"; exit 1; }
  cp -al "$R/vendor" "$B/vendor" || exit 1
  git -C "$B" checkout "$(git -C "$R" rev-parse HEAD)" -- $RUTAS
  (cd "$B" && ./vendor/bin/pest --colors=never --list-tests >/dev/null) || { echo "Pest no carga la suite"; exit 1; }
  git -C "$B" commit -q --only -m "test(sg-catalogo-r3): rama de rojo remoto de los tests con base, no se fusiona" -m "develop más los enums del carril y los cuatro tests con base: sin los enums Pest abortaba con DatasetMissing (rojo de r2 inválido)." -- $RUTAS
  git -C "$R" branch test/sg-catalogo-r3-rojo-base "$(git -C "$B" rev-parse HEAD)"
  git -C "$R" worktree list --porcelain | grep -qx "worktree $B" && git -C "$R" worktree remove --force "$B"; git -C "$R" worktree prune
  ```

  ```bash
  bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final 'test "$(git rev-parse test/sg-catalogo-r3-rojo-base^)" = 9716b670da5d699b101d9a75508474e79f96e63f && test "$(git diff --name-only test/sg-catalogo-r3-rojo-base^ test/sg-catalogo-r3-rojo-base | tr "\n" " ")" = "app/Enums/CapacidadArcop.php app/Enums/EstadoCatalogo.php app/Enums/ModoIngreso.php app/Enums/NivelServicio.php tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php " && git diff --quiet HEAD test/sg-catalogo-r3-rojo-base -- app/Enums tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php && ! git cat-file -e test/sg-catalogo-r3-rojo-base:app/Models/ServicioCatalogo.php 2>/dev/null && echo RAMA_ROJO_BASE_OK'
  ```

  Push, PR borrador `NO FUSIONAR: rojo r3 sg-catalogo (tests con base)` igual que en C4, y:

  ```bash
  bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r3 final --rojo 'bash .superpowers/minimax/sg-catalogo-r3/rojo-pr.sh <PR_ROJO_BASE> <SHA_BASE> CatalogoServiciosApiTest EstadoEfectivoTest ServicioCatalogoPanelTest SincronizarServiciosTest -- "Class \"App\Models\ServicioCatalogo\" not found"'
  ```

  → `ROJO DEMOSTRADO`, `exit=1`.
- **C6.** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar sg-catalogo-r3` con la
  cadena vigente.
- **C7. Tras el veredicto:** `gh pr close <PR_ROJO> -R buguenocesar92/hefesto-scaffold --delete-branch`, ídem
  `<PR_ROJO_BASE>`; `git branch -D test/sg-catalogo-r3-rojo test/sg-catalogo-r3-rojo-base test/sg-catalogo-r2-rojo`
  (el PR 198 de r2 ya está cerrado). El #203 sale de borrador solo con APROBADO.

**Evidencia esperada en `verificacion.txt` de sg-catalogo-r3:** rojos locales en las tareas 1 y 2; rojo remoto de la
tarea 3 (C1); verdes locales de las tareas 1, 2 y 3 y de la final; verde remoto (`verde-pr.sh` final); dos rojos
remotos (C4 y C5) con sus dos comprobaciones de rama.

## Fuera de alcance

- Cualquier cambio de código de producción fuera de los dos `use` de la Tarea 1. El comando de sincronización, el
  controlador, el panel y `estadoEfectivo()` no se tocan.
- Defectos nuevos que el CI destape una vez que `factory()` funcione (por ejemplo en `CatalogoServiciosApiTest` o
  `ServicioCatalogoPanelTest`): van a r4 con su propio rojo.
- `CHANGELOG.md`: `HasFactory` y los ajustes de tests no cambian nada visible.
- Mover la comprobación de la copia del contrato a un archivo nuevo de `tests/Generador` (ya la cubre
  `FrontendAstroReactTest.php:197`).
- Tocar `.superpowers/minimax/sg-catalogo/` o `.superpowers/minimax/sg-catalogo-r2/`.
- `->maxDate(now())` en el panel y el redondeo de `timestamp(0)` en Postgres frente a `isFuture()` (una compuerta marcada
  «ahora» podría quedar medio segundo en el futuro): otro carril si se quiere.
- Push, PR, rebase o merge por parte del constructor; facturación de GitHub Actions.

PLAN_LISTO
