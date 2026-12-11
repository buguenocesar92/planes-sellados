# calidad-a11y-r4: el nombre del disparador de filtros sin paréntesis (axe 4.14 los descarta), sobre develop `4939fe2a`

Repo `Hefesto-spa/hefesto-scaffold` · worktree `/home/cesar/ai-worktrees/hefesto-calidad-a11y` · rama
`feature/calidad-a11y-20261201` · PR #219 (abierta, base `develop`). Entidad Hefesto. Zona NO sensible.

Reescritura ACOTADA (regla de César del 10-dic para planes que no convergen): sustituye a `calidad-a11y-r3`, que
llegó a 7 rondas de crítica y luego se bloqueó porque develop volvió a avanzar. Dos tareas. El CHANGELOG pasa a otro
slug (ver «Fuera de alcance»). La base de develop queda FIJADA por SHA: si develop avanza otra vez durante la
construcción, no se persigue (la CI del PR prueba el merge con la base actual igual).

## Diagnóstico (medido el 10-dic)

1. La CI del PR #219 cae solo en «Playwright E2E» (resumen `4 failed, 28 passed`, run 47676170694): las cuatro por
   `[serious] label-content-name-mismatch → button[title="Filtrar (0 filtros activos)"]` en
   `e2e/tests/accesibilidad.spec.ts:151` (claro/oscuro × auditoría/recorridos). El texto visible es la insignia «0».
2. Causa raíz (axe-core 4.14, `lib/checks/label/label-content-name-mismatch-evaluate.js`): `curateTokens()` llama a
   `removeParentheticals()`, que borra lo que va entre paréntesis del nombre accesible. «Filtrar (0 filtros activos)»
   queda en `filtrar` y el «0» visible ya no está en el nombre. El conteo tiene que ir FUERA de paréntesis.
3. Dónde se arma: `app/Providers/AppServiceProvider.php` — comentario `:208-211`, closure `:212-225` de
   `->filtersTriggerAction(fn (Action $action): Action => $action->label(...))` (strings `:222-223`; único `));` solo
   en su línea del archivo: `:225`). Imports: `:21` `use App\Services\PersonaResolver\LocalPersonaResolver;`, `:22`
   `use App\Support\Seguridad\ArranqueDeProduccion;`. Filament pinta la insignia también en 0
   (`vendor/filament/tables/resources/views/index.blade.php:371`) y el `aria-label` sale del label
   (`vendor/filament/support/resources/views/components/icon-button.blade.php:88`).
4. La lógica vive en un closure sin test: nada falla en local si el formato vuelve a tener paréntesis.
5. Estado de la rama: HEAD `632f99bd` (merge de develop `f61ce626`, hecho en r2). `origin/develop` = `4939fe2a`
   (19 commits más, PR #262). `git merge-tree --write-tree HEAD 4939fe2a` sale 0 (sin conflictos). Esos commits NO
   tocan `AppServiceProvider.php`; `composer.json` gana `"ext-pdo_mysql": "*"` y `composer.lock` solo cambia el
   `content-hash` y `platform` (ningún paquete). `php -m` tiene `pdo_mysql`.
6. `vendor/` local desfasado: `vendor/composer/installed.json` trae laravel/framework v13.42.0; el lock fija v13.46.0.
7. Ningún test ni spec depende del nombre viejo: `git grep -nE "Filtrar \(|filtros? activos?\)" HEAD -- tests e2e` y el
   mismo sobre `4939fe2a` salen 1 (sin coincidencias), medido por el arquitecto el 10-dic. La Tarea 2 lo vuelve a comprobar.
8. Sin Docker ni base: el E2E (axe) lo verifica el arquitecto en la CI de GitHub sobre el commit publicado. En local:
   Pest unitario, Pint y PHPStan.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: arreglo de formato de una cadena extraído a una función pura para poder probarlo.

## Reglas para el constructor (obligatorias)

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-calidad-a11y`. Usa `git -C <ruta>` o `env -C <ruta>`; nunca `cd`.
- TDD: en la Tarea 2 primero escribes el test, lo registras en ROJO con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-a11y-r4 2 --rojo '<comando>'`,
  luego implementas y registras el verde con el mismo script sin `--rojo`. Cada verificación se registra con
  `verificar.sh calidad-a11y-r4 <N|final> '<comando>'` ejecutado con `env -C /home/cesar/ai-worktrees/hefesto-calidad-a11y`.
- **Prohibido** editar `verificacion.txt` a mano; solo lo escribe `verificar.sh`.
- Los comandos de verificación de este plan no llevan comillas simples: pásalos a `verificar.sh` entre comillas
  simples tal cual.
- Commits en español, el mensaje LITERAL que da cada tarea, sin `Co-Authored-By` ni atribución a IA, con
  `git -C <ruta> -c core.fsmonitor=false commit -m "<mensaje literal>" --only -- <rutas>` (el `-m` SIEMPRE antes de `--`: todo lo que va después de `--` es ruta; el commit de merge de la Tarea 1 lo crea `git merge -m` con su mensaje literal). Nunca `--no-verify`, nunca variables `*_OMITIR`, nunca `git stash`, `git add -A` (sí `git add -- <rutas nuevas de la tarea>`),
  `git reset --hard`, `git rebase`, push ni PR.
- **Prohibido** usar `docker` o inspeccionar contenedores o procesos ajenos. Prohibido exportar o pasar `CARGA_MAX*`.
  Lo pesado (PHPStan, Pest) va por `~/bin/carga-segura <nombre> -- <comando>`.
- No tocar (salvo lo que traiga el merge de la Tarea 1) `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`, ni
  `vendor/` salvo el `composer install` de la Tarea 1, ni
  `e2e/tests/accesibilidad.spec.ts`.
- Si un test de aceptación resulta contradictorio o imposible de cumplir, PARA: escribe
  `.superpowers/minimax/calidad-a11y-r4/bloqueo.md` con la salida exacta y no edites el test.

## Tarea 1: merge de develop `4939fe2a` y `vendor/` al día (sin update)

**Pasos**
1. Registrar con `verificar.sh calidad-a11y-r4 1 '<comando>'`, en serie (si alguno sale distinto de 0, PARA y `bloqueo.md`):
   - `git fetch origin develop`
   - `git cat-file -e 4939fe2a89a2cf4f93a60abfaa88b66748796ef7^{commit}`
   - `test "$(git rev-parse HEAD)" = "$(git rev-parse 632f99bd)"` (la rama no se movió desde el sellado)
   - `test -z "$(git status --porcelain --untracked-files=no)"`
   Si alguno falla: PARA y `bloqueo.md`.
2. Merge del SHA fijado (NO de `origin/develop`, que puede seguir avanzando):
   `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y -c core.fsmonitor=false merge --no-ff -m "Merge develop 4939fe2a en feature/calidad-a11y-20261201: base actual para la CI del PR #219" 4939fe2a89a2cf4f93a60abfaa88b66748796ef7`
   Si hay conflicto: `git merge --abort`, PARA y `bloqueo.md` con la salida (no se resuelve a mano).
3. Registrar (`verificar.sh calidad-a11y-r4 1`):
   - `test "$(git rev-parse HEAD^1)" = "$(git rev-parse 632f99bd)" && test "$(git rev-parse HEAD^2)" = 4939fe2a89a2cf4f93a60abfaa88b66748796ef7`
   - `git diff --quiet 4939fe2a89a2cf4f93a60abfaa88b66748796ef7 HEAD -- composer.json composer.lock`
   - `test ! -L vendor && test "$(realpath vendor)" = /home/cesar/ai-worktrees/hefesto-calidad-a11y/vendor`
4. Registrar `verificar.sh calidad-a11y-r4 1 '~/bin/carga-segura ca4-composer -- composer install --no-interaction --prefer-dist'`.
   Si sale distinto de 0 por cualquier causa: PARA y `bloqueo.md`. La credencial llega por el entorno `COMPOSER_AUTH`;
   nunca la imprimas ni la escribas. Nada de `composer update`, `require`, `remove`, `config` ni `auth.json`.
5. Verificación (`verificar.sh calidad-a11y-r4 1 '<comando>'`):
   - `git diff --quiet HEAD -- composer.json composer.lock`
   - `composer show laravel/framework | grep -qx "versions : \* v13.46.0"`
   - `composer validate --no-check-publish --no-check-all`
   - `test -z "$(git status --porcelain --untracked-files=no)"` (`post-autoload-dump` corre `filament:upgrade`; si
     cambia `public/` u otro archivo rastreado, PARA y `bloqueo.md` con `git status --porcelain`, sin commit ni checkout)

**Commit**: solo el de merge del paso 2 (`vendor/` no se versiona).

## Tarea 2: el nombre del disparador lleva el conteo fuera de paréntesis, en una función pura con test

**Pasos**
0. Registrar `verificar.sh calidad-a11y-r4 2 '! git grep -nE "Filtrar \(|filtros? activos?\)" -- tests e2e'`. Si sale distinto de 0: PARA y `bloqueo.md` con la salida, sin editar esos archivos.
1. Crear `tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Support\EtiquetaDelDisparadorDeFiltros;

/**
 * El disparador de filtros de las tablas es un botón de ícono con una insignia visible que cuenta los filtros activos.
 * WCAG 2.5.3 (Label in Name): lo que se ve tiene que estar en el nombre accesible. axe-core 4.14 descarta lo que va
 * entre paréntesis antes de comparar (removeParentheticals), así que el conteo va fuera de paréntesis.
 */
covers(EtiquetaDelDisparadorDeFiltros::class);

it('sin insignia el nombre es solo la etiqueta base', function (mixed $insignia) {
    expect(EtiquetaDelDisparadorDeFiltros::para('Filtrar', $insignia))->toBe('Filtrar');
})->with([
    'null' => [null],
    'cadena vacía' => [''],
    'espacios' => ['   '],
    'no numérica' => ['abc'],
    'decimal' => ['2.7'],
    'negativo' => [-1],
]);

it('con insignia el nombre lleva el conteo visible fuera de paréntesis', function (mixed $insignia, string $esperado) {
    expect(EtiquetaDelDisparadorDeFiltros::para('Filtrar', $insignia))->toBe($esperado);
})->with([
    'cero entero' => [0, 'Filtrar, 0 filtros activos'],
    'cero cadena' => ['0', 'Filtrar, 0 filtros activos'],
    'uno' => [1, 'Filtrar, 1 filtro activo'],
    'uno cadena' => ['1', 'Filtrar, 1 filtro activo'],
    'tres' => [3, 'Filtrar, 3 filtros activos'],
    'doce cadena' => ['12', 'Filtrar, 12 filtros activos'],
]);

it('el nombre nunca lleva paréntesis, que axe borra al comparar', function (mixed $insignia) {
    expect(EtiquetaDelDisparadorDeFiltros::para('Filtrar', $insignia))
        ->not->toContain('(')
        ->not->toContain(')');
})->with([[null], [0], [1], [7]]);

it('el número visible de la insignia es una palabra del nombre', function (int $activos) {
    $palabras = preg_split('/[^\p{L}\p{N}]+/u', EtiquetaDelDisparadorDeFiltros::para('Filtrar', $activos), -1, PREG_SPLIT_NO_EMPTY);

    expect($palabras)->toContain((string) $activos);
})->with([[0], [1], [2], [10]]);

it('respeta la etiqueta base traducida que recibe', function () {
    expect(EtiquetaDelDisparadorDeFiltros::para('Filter', 2))->toBe('Filter, 2 filtros activos');
});
```

2. Registrar el ROJO (la clase aún no existe):
   `verificar.sh calidad-a11y-r4 2 --rojo '~/bin/carga-segura ca4-unit -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php'`
   (debe salir distinto de 0: clase inexistente).
3. Crear `app/Support/EtiquetaDelDisparadorDeFiltros.php`:
   - `declare(strict_types=1);` tras `<?php` (como `app/Support/Seguridad/ArranqueDeProduccion.php:3`), `namespace App\Support;`, `final class EtiquetaDelDisparadorDeFiltros`.
   - Firma exacta: `public static function para(string $base, mixed $insignia): string`.
   - Lógica: la guarda es **literal** (comprueba el tipo antes de `trim`/`ctype_digit`, que sobre `mixed` romperían
     PHPStan nivel 8 o lanzarían `TypeError`, y descarta negativos):
     `if (! (is_int($insignia) && $insignia >= 0) && ! (is_string($insignia) && ctype_digit(trim($insignia)))) { return $base; }`
     (cubre null, vacía, espacios, `abc`, `2.7`, `-1` y no escalares). Si no:
     `$activos = (int) (is_int($insignia) ? $insignia : trim($insignia));`
     y `return $activos === 1 ? "{$base}, 1 filtro activo" : "{$base}, {$activos} filtros activos";`.
     Única variante autorizada: si PHPStan marca `trim($insignia)`, reemplazar la guarda y la asignación por
     `if (is_int($insignia) && $insignia >= 0) { $activos = $insignia; } elseif (is_string($insignia) && ctype_digit(trim($insignia))) { $activos = (int) trim($insignia); } else { return $base; }`
     y el mismo `return`. Cualquier otro error de PHPStan: PARA.
   - PHPDoc de la clase en español, dos líneas: por qué existe (WCAG 2.5.3) y que axe 4.14 borra los paréntesis.
4. En `app/Providers/AppServiceProvider.php` localizar el bloque POR CONTENIDO (las líneas se mueven tras el merge): el
   `->filtersTriggerAction(...)` dentro de `Table::configureUsing`, y reemplazar TODAS las líneas desde
   `->filtersTriggerAction(fn (Action $action): Action => $action->label(` hasta su cierre `));` INCLUSIVE (hoy
   `AppServiceProvider.php:212-225`; es el único `));` solo en su línea del archivo) por esta ÚNICA línea, con la misma
   sangría que `->persistColumnSearchesInSession()` y terminada en `;` (cierra la cadena `$table`, antes del `});`):
   `->filtersTriggerAction(fn (Action $action): Action => $action->label(fn (Action $action): string => EtiquetaDelDisparadorDeFiltros::para(__('filament-tables::table.actions.filter.label'), $action->getBadge())));`
   Agregar
   `use App\Support\EtiquetaDelDisparadorDeFiltros;` en orden alfabético (entre `use App\Services\PersonaResolver\LocalPersonaResolver;`, hoy `:21`, y `use App\Support\Seguridad\ArranqueDeProduccion;`, hoy `:22`) **en la MISMA edición** que reemplaza `:212-225` por la línea nueva, nunca antes ni en una edición aparte (un hook de Pint quita los imports sin uso); antes de correr PHPStan comprobar `git grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" -- app/Providers/AppServiceProvider.php`, y reemplazar ENTERO el comentario de 4 líneas que empieza con «El
   disparador de filtros es un botón de ícono» (incluida la frase sobre `filled('0')`) por **exactamente** estas tres
   líneas, con la sangría del bloque:
   `// El disparador de filtros es un botón de ícono con una insignia visible que cuenta los filtros activos. WCAG 2.5.3 pide que lo`
   `// visible esté en el nombre accesible, y Filament pinta la insignia también en cero. El conteo va fuera de paréntesis`
   `// («Filtrar, 2 filtros activos») porque axe 4.14 descarta lo que va entre paréntesis (removeParentheticals). Ver EtiquetaDelDisparadorDeFiltros.` Pasar
   `__('filament-tables::table.actions.filter.label')` directo, como hoy (hoy pasa PHPStan nivel 8 sin cast). Si PHPStan marca cualquiera de los dos archivos (este `__()` o la clase nueva), PARA y escribe `bloqueo.md` con la salida (sin `@phpstan-ignore`, casts ni baseline); no cambies la
   verificación. **Nunca** `(string)` sobre `__()`.
   En comentarios y PHPDoc (pasos 3 y 4) NO escribas ningún ejemplo del formato viejo con paréntesis; si citas un
   ejemplo, usa solo el nuevo, «Filtrar, 2 filtros activos».
5. Correr Pint sobre los dos archivos PHP tocados y el test: `./vendor/bin/pint app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`.
   Los cambios que haga Pint al test son los únicos permitidos sobre su contenido literal; anótalos en el reporte.

**Tests de aceptación**: los 5 `it` del paso 1 (21 casos: 6 + 6 + 4 + 4 + 1). Rojos hoy: todos (la clase no existe).
Regresión: `tests/Unit/CoordenadasTest.php` sigue verde.

**Verificación** (registrar con `verificar.sh calidad-a11y-r4 2 '<comando>'`, cada una exit 0):
- `~/bin/carga-segura ca4-unit -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php` (idéntico al ROJO del paso 2, carácter por carácter)
- `~/bin/carga-segura ca4-unit -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php tests/Unit/CoordenadasTest.php` (regresión)
- `./vendor/bin/pint --test app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`
- `~/bin/carga-segura ca4-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php`
- `! grep -rnE "\(1 filtro activo\)|filtros activos\)" app/` (con `grep -r` y no `git grep`: antes del commit la clase
  nueva aún no está rastreada)
- `git grep -qF "EtiquetaDelDisparadorDeFiltros::para(__(" -- app/Providers/AppServiceProvider.php`
- `git grep -qE "EtiquetaDelDisparadorDeFiltros::para\(__\(.filament-tables::table\.actions\.filter\.label.\), \\\$action->getBadge\(\)\)" -- app/Providers/AppServiceProvider.php` (la llamada completa en una línea; `.` cubre las comillas simples)
- `git grep -qF "\$action->getBadge())" -- app/Providers/AppServiceProvider.php && ! git grep -n "blank(\$insignia)" -- app/Providers/AppServiceProvider.php && ! git grep -n "filled(" -- app/Providers/AppServiceProvider.php`
  (el closure viejo, con `blank`/`filled` sobre la insignia, ya no está)
- `! git grep -n "function (Action \$action): string" -- app/Providers/AppServiceProvider.php` (no queda el `function` viejo ni un anidamiento)
- `git grep -qF "\$action->getBadge())));" -- app/Providers/AppServiceProvider.php && ! git grep -nE "^\s*\)\);\s*$" -- app/Providers/AppServiceProvider.php` (la llamada cierra en la misma línea con `;` y no queda el `));` suelto)
- `git grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" -- app/Providers/AppServiceProvider.php`

**Antes del commit**: `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y add -- app/Support/EtiquetaDelDisparadorDeFiltros.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php` (solo esas dos rutas nuevas; `--only` no admite rutas sin rastrear).

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y -c core.fsmonitor=false commit -m "a11y: el conteo de filtros activos va fuera de paréntesis en el nombre del disparador, porque axe 4.14 descarta lo que va entre paréntesis y la insignia visible quedaba fuera del nombre (WCAG 2.5.3)" --only -- app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`

## Tarea final

Registrar con `verificar.sh calidad-a11y-r4 final '<comando>'` (cada uno exit 0):
1. `~/bin/carga-segura ca4-stan-full -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
2. `git diff --name-only --diff-filter=AM origin/develop...HEAD -- "*.php" | xargs -r ./vendor/bin/pint --test`
3. `~/bin/carga-segura ca4-unit-all -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit`
4. `command -v red-team-fuzzer && red-team-fuzzer .` (forma documentada; sale 1 ante un hallazgo alto). Si sale distinto de 0 por un archivo fuera de alcance: PARA y `bloqueo.md`.
5. `for f in app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php; do o=$(universal-pattern-detector --with-semgrep "$f" 2>&1); printf "%s\n" "$o"; printf "%s\n" "$o" | grep -q "1 archivos analizados" || exit 1; printf "%s\n" "$o" | grep -q "Hallazgos: 0 ALTO" || exit 1; done`
   (escáneres sobre los archivos de esta rama, uno a uno; el detector sale 0 aunque encuentre algo, por eso se exige
   «1 archivos analizados» y «0 ALTO» en su salida, formato medido el 10-dic. Un hallazgo ALTO en esos archivos se
   corrige; los BAJO, como el `boot` largo previo, no)
6. `test -z "$(git status --porcelain --untracked-files=no)"`

Si PHPStan, Pint o Pest fallan en un archivo distinto de `app/Support/EtiquetaDelDisparadorDeFiltros.php`,
`app/Providers/AppServiceProvider.php` o `tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`, PARA y escribe
`bloqueo.md` con la salida; no edites ese archivo.

**Aceptación del objetivo (la comprueba el arquitecto, no el constructor):** `Playwright E2E=SUCCESS` y `Pint + Pest=SUCCESS`
en `gh pr view 219 -R Hefesto-spa/hefesto-scaffold --json statusCheckRollup` sobre el commit publicado; sin eso el
trabajo no está aprobado. La suite completa (Pest con MariaDB y Playwright E2E con axe) la verifica el arquitecto en la CI de GitHub con
`ci-github.sh` sobre el commit publicado; el constructor NO hace push.

## Crítica Opus r4, ronda 1 (10-dic): aplicada

(1) verde idéntico al rojo; (2) comprobación de que tests y e2e no dependen del nombre viejo (medido: sin coincidencias);
(3) el `git fetch` se registra.

## Fuera de alcance

- Un test Feature que renderice un listado del panel (pedido por la crítica de la ronda 3): necesita MariaDB, que el
  constructor no tiene; el cableado real lo prueba el E2E de axe en la CI de GitHub, que es la aceptación del objetivo.

- A11Y-3 (`otp-input`), que espera el release de hefesto-laravel-ui (`a11y-3-pendiente.md`).
- Cambiar `e2e/tests/accesibilidad.spec.ts`, las vistas o el CSS de `vendor/filament`, o quitar la insignia en cero.
- Levantar bases de datos o contenedores; push, PR o merge del PR (el único merge es el local de la Tarea 1).
- La entrada del CHANGELOG de este trabajo (era la Tarea 3 de r3): pasa al slug `calidad-a11y-changelog`, a planificar
  después de que el PR #219 quede verde.
- Perseguir avances de develop posteriores a `4939fe2a`.

PLAN_LISTO
