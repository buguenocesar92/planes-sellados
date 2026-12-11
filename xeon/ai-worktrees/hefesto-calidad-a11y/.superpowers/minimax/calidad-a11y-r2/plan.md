# calidad-a11y-r2: el nombre del disparador de filtros sin paréntesis (axe 4.14 los descarta) y la rama al día con develop

Repo `Hefesto-spa/hefesto-scaffold` · worktree `/home/cesar/ai-worktrees/hefesto-calidad-a11y` · rama
`feature/calidad-a11y-20261201` · PR #219 (abierta, base `develop`). Entidad Hefesto. Zona NO sensible.

## Diagnóstico (medido el 10-dic)

1. La CI del PR #219 está en rojo solo por «Playwright E2E» (run 47676170694, headSha `6294eae6`, que es la punta
   actual de la rama). Comando: `gh pr view 219 -R Hefesto-spa/hefesto-scaffold --json statusCheckRollup` →
   `Playwright E2E=FAILURE`, `CI listo=FAILURE`, todo lo demás SUCCESS. Resumen del job: `4 failed, 28 passed`:
   `e2e/tests/accesibilidad.spec.ts:151` en «auditoría» (claro y oscuro) y «recorridos guiados» (claro y oscuro), las
   cuatro por la MISMA regla:
   `[serious] label-content-name-mismatch → button[title="Filtrar (0 filtros activos)"]`.
   El árbol de accesibilidad del reporte (artefacto `playwright-report`) muestra
   `button "Filtrar (0 filtros activos)": - generic: "0"`: el texto visible es la insignia «0».
2. Causa raíz (leída en el código de axe-core 4.14, `lib/checks/label/label-content-name-mismatch-evaluate.js`):
   antes de comparar, `curateTokens()` llama a `removeParentheticals()`, que **borra todo lo que va entre paréntesis**
   del nombre accesible. «Filtrar (0 filtros activos)» queda en el token `filtrar`, y el texto visible «0» ya no es una
   subsecuencia contigua de los tokens del nombre → violación. Por eso el arreglo de `83ec031c` (meter el conteo entre
   paréntesis) no sirvió: el conteo tiene que ir FUERA de paréntesis.
3. Dónde se arma el nombre: `app/Providers/AppServiceProvider.php:171-184`, closure de
   `->filtersTriggerAction(fn (Action $action): Action => $action->label(...))`. Hoy devuelve
   `$filtrar.' (1 filtro activo)'` (línea 181) o `$filtrar." ({$activos} filtros activos)"` (línea 182), y `$filtrar`
   solo si `blank($insignia)`. Filament pone la insignia en la vista (`vendor/filament/tables/resources/views/index.blade.php:371`,
   `$filtersTriggerAction->badge($activeFiltersCount)`) y la pinta también en 0 (`filled(0)` es verdadero), y el
   `aria-label` del botón sale de ese label (`vendor/filament/support/resources/views/components/icon-button.blade.php:88`).
4. La lógica vive en un closure sin test unitario: hoy nada falla en local si el formato vuelve a tener paréntesis.
   `git grep -n "filtros activos"` solo encuentra `AppServiceProvider.php:181-182` y un comentario del spec.
5. La rama está 47 commits detrás de `origin/develop` (`git rev-list --count HEAD..origin/develop` = 47; PR
   `mergeStateStatus=BEHIND`). `git merge-tree --write-tree --name-only HEAD origin/develop` no reporta conflictos y
   `composer.lock`/`package-lock.json` no cambian entre `HEAD` y `origin/develop`.
6. El `CHANGELOG.md` no tiene entrada de este trabajo (`grep -n "filtros activos" CHANGELOG.md` vacío).
7. La MariaDB del carril (127.0.0.1:18763) está apagada y el constructor no usa Docker: el E2E (axe) se verifica en la
   CI de GitHub sobre el commit publicado, no en local. En local: Pest unitario, Pint y PHPStan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (formato de una cadena) extraído a una
  función pura para poder probarlo; hay un solo caso, no tres, ni acoplamiento probado.

## Reglas para el constructor (obligatorias)

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-calidad-a11y`. Usa `git -C <ruta>` o `env -C <ruta>`; nunca `cd`.
- TDD: en la Tarea 2 primero escribes el test, lo registras en ROJO con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-a11y-r2 2 --rojo '<comando>'`,
  luego implementas y registras el verde con el mismo script sin `--rojo`. Cada verificación se registra con
  `verificar.sh calidad-a11y-r2 <N|final> '<comando>'` ejecutado con `env -C /home/cesar/ai-worktrees/hefesto-calidad-a11y`.
- **Prohibido** editar `verificacion.txt` a mano; solo lo escribe `verificar.sh`.
- Los comandos de verificación de este plan no llevan comillas simples: pásalos a `verificar.sh` entre comillas
  simples tal cual.
- Commits en español, el mensaje LITERAL que da cada tarea, sin `Co-Authored-By` ni atribución a IA, con
  `git -C <ruta> -c core.fsmonitor=false commit -m "<mensaje literal>" --only -- <rutas>` (el `-m` SIEMPRE antes de `--`: todo lo que va después de `--` es ruta; salvo el commit de merge de la Tarea 1, que es el
  que crea `git merge`). Nunca `--no-verify`, nunca variables `*_OMITIR`, nunca `git stash`, `git add -A`,
  `git reset --hard`, `git rebase`, push ni PR.
- **Prohibido** usar `docker` o inspeccionar contenedores o procesos ajenos. Prohibido exportar o pasar `CARGA_MAX*`.
  Lo pesado (PHPStan, Pest) va por `~/bin/carga-segura <nombre> -- <comando>`.
- No tocar `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`, `vendor/`, ni
  `e2e/tests/accesibilidad.spec.ts`.
- Si un test de aceptación resulta contradictorio o imposible de cumplir, PARA: escribe
  `.superpowers/minimax/calidad-a11y-r2/bloqueo.md` con la salida exacta y no edites el test.

## Tarea 1: traer `origin/develop` a la rama (merge, sin rebase)

**Pasos**
1. `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y fetch origin develop`.
2. `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y merge --no-ff origin/develop -m "Merge develop en feature/calidad-a11y-20261201: trae la base actual para que la CI del PR #219 sea válida"`.
   Se espera merge limpio (diagnóstico 5). Si hubiera conflicto, el único resoluble aquí es `CHANGELOG.md`: conservar
   las dos entradas (la de develop y la de la rama) sin perder texto, `git -C <ruta> add CHANGELOG.md` y
   `git -C <ruta> -c core.fsmonitor=false commit -m "Merge develop en feature/calidad-a11y-20261201: trae la base actual para que la CI del PR #219 sea válida"` (mismo mensaje literal del paso 2, nunca `--no-edit`). Cualquier conflicto en otro archivo → PARA y escribe `bloqueo.md`.

**Tests de aceptación**: regresión, ninguno nuevo.

**Verificación** (registrar con `verificar.sh calidad-a11y-r2 1 '<comando>'`):
- `test "$(git rev-list --count HEAD..origin/develop)" = 0`
- `git merge-base --is-ancestor origin/develop HEAD`
- `m=$(git rev-list --merges -1 --first-parent HEAD) && test "$(git rev-parse $m^2)" = "$(git rev-parse origin/develop)"`
  (el merge se busca por contenido, no por posición: el comando sigue valiendo después de las Tareas 2 y 3)
- `m=$(git rev-list --merges -1 --first-parent HEAD) && git diff --quiet $m^1 $m -- composer.lock package-lock.json e2e/package-lock.json` (si sale ≠ 0, PARA y escribe `bloqueo.md`: el
  `vendor/` local quedaría desfasado)
- `test "$(git show origin/develop:CHANGELOG.md | grep -vxF -f <(git show HEAD:CHANGELOG.md) | grep -c .)" = 0` (cada
  línea del CHANGELOG de develop sigue en HEAD, sin importar el orden: la rama ya reordenó su entrada, `6294eae6`)

**Commit**: el de merge del paso 2 (mensaje literal ahí).

## Tarea 2: el nombre del disparador lleva el conteo fuera de paréntesis, en una función pura con test

**Pasos**
1. Crear `tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php` con EXACTAMENTE este contenido:

```php
<?php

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
   `verificar.sh calidad-a11y-r2 2 --rojo '~/bin/carga-segura ca2-unit -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php'`
   (debe salir distinto de 0: clase inexistente).
3. Crear `app/Support/EtiquetaDelDisparadorDeFiltros.php`:
   - `namespace App\Support;`, `final class EtiquetaDelDisparadorDeFiltros`.
   - Firma exacta: `public static function para(string $base, mixed $insignia): string`.
   - Lógica: la guarda es **literal** (comprueba el tipo antes de `trim`/`ctype_digit`, que sobre `mixed` romperían
     PHPStan nivel 8 o lanzarían `TypeError`, y descarta negativos):
     `if (! (is_int($insignia) && $insignia >= 0) && ! (is_string($insignia) && ctype_digit(trim($insignia)))) { return $base; }`
     (cubre null, vacía, espacios, `abc`, `2.7`, `-1` y no escalares). Si no:
     `$activos = (int) (is_int($insignia) ? $insignia : trim($insignia));`
     y `return $activos === 1 ? "{$base}, 1 filtro activo" : "{$base}, {$activos} filtros activos";`.
   - PHPDoc de la clase en español, dos líneas: por qué existe (WCAG 2.5.3) y que axe 4.14 borra los paréntesis.
4. En `app/Providers/AppServiceProvider.php` localizar el bloque POR CONTENIDO (las líneas se mueven tras el merge): el
   `->filtersTriggerAction(...)` dentro de `Table::configureUsing`, y reemplazar el cuerpo del closure de `->label(...)` por:
   `fn (Action $action): string => EtiquetaDelDisparadorDeFiltros::para(__('filament-tables::table.actions.filter.label'), $action->getBadge())`
   (mismo `->filtersTriggerAction(fn (Action $action): Action => $action->label(...))` alrededor), agregar
   `use App\Support\EtiquetaDelDisparadorDeFiltros;` en orden alfabético, y reemplazar ENTERO el comentario de 4 líneas que empieza con «El
   disparador de filtros es un botón de ícono» (incluida la frase sobre `filled('0')`) por **exactamente** estas tres
   líneas, con la sangría del bloque:
   `// El disparador de filtros es un botón de ícono con una insignia visible que cuenta los filtros activos. WCAG 2.5.3 pide que lo`
   `// visible esté en el nombre accesible, y Filament pinta la insignia también en cero. El conteo va fuera de paréntesis`
   `// («Filtrar, 2 filtros activos») porque axe 4.14 descarta lo que va entre paréntesis (removeParentheticals). Ver EtiquetaDelDisparadorDeFiltros.` Pasar
   `__('filament-tables::table.actions.filter.label')` directo, como hoy (hoy pasa PHPStan nivel 8 sin cast). Si PHPStan lo marca, PARA y escribe `bloqueo.md` con la salida; no cambies la
   verificación. **Nunca** `(string)` sobre `__()`.
   En comentarios y PHPDoc (pasos 3 y 4) NO escribas ningún ejemplo del formato viejo con paréntesis; si citas un
   ejemplo, usa solo el nuevo, «Filtrar, 2 filtros activos».
5. Correr Pint sobre los dos archivos PHP tocados y el test: `./vendor/bin/pint app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`.

**Tests de aceptación**: los 5 `it` del paso 1 (21 casos: 6 + 6 + 4 + 4 + 1). Rojos hoy: todos (la clase no existe).
Regresión: `tests/Unit/CoordenadasTest.php` sigue verde.

**Verificación** (registrar con `verificar.sh calidad-a11y-r2 2 '<comando>'`, cada una exit 0):
- `~/bin/carga-segura ca2-unit -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php tests/Unit/CoordenadasTest.php`
- `./vendor/bin/pint --test app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`
- `~/bin/carga-segura ca2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php`
- `! grep -rnE "\(1 filtro activo\)|filtros activos\)" app/` (con `grep -r` y no `git grep`: antes del commit la clase
  nueva aún no está rastreada)
- `git grep -qF "EtiquetaDelDisparadorDeFiltros::para(__(" -- app/Providers/AppServiceProvider.php`
- `git grep -qF "filter.label" -- app/Providers/AppServiceProvider.php && git grep -qF "getBadge())" -- app/Providers/AppServiceProvider.php`
- `git grep -qF "\$action->getBadge())" -- app/Providers/AppServiceProvider.php && ! git grep -n "blank(\$insignia)" -- app/Providers/AppServiceProvider.php && ! git grep -n "filled(" -- app/Providers/AppServiceProvider.php`
  (el closure viejo, con `blank`/`filled` sobre la insignia, ya no está)

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y -c core.fsmonitor=false commit -m "a11y: el conteo de filtros activos va fuera de paréntesis en el nombre del disparador, porque axe 4.14 descarta lo que va entre paréntesis y la insignia visible quedaba fuera del nombre (WCAG 2.5.3)" --only -- app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php`

## Tarea 3: entrada del CHANGELOG

**Pasos**
1. En `CHANGELOG.md`, insertar el bloque inmediatamente después de la línea `## Sin publicar` y su línea en blanco, sin
   mover ni editar ninguna otra sección. El bloque **termina con una línea en blanco** antes del `###` que ya existía:

```markdown
### Accesibilidad del panel: axe en claro y oscuro, área táctil y nombre del disparador de filtros

- El spec de accesibilidad recorre todo el panel en modo claro y oscuro con axe (WCAG 2.2 AA) y falla ante cualquier
  violación seria o crítica; Chromium de las E2E corre sin GPU y con movimiento reducido.
- El disparador de filtros de las tablas dice en su nombre accesible cuántos filtros hay activos («Filtrar, 2 filtros
  activos»), fuera de paréntesis: axe 4.14 descarta lo que va entre paréntesis y la insignia visible quedaba fuera del
  nombre (WCAG 2.5.3).
- La «×» de quitar un rol mide 24×24 sin cambiar el dibujo (WCAG 2.5.8) y el listado de usuarios mide su INP en E2E.
```

Respaldo de cada bullet (commits de la rama, `git log --oneline origin/develop..HEAD`): bullet 1 → `97e5ebc7`
(«e2e: Chromium sin GPU ni WebGL y con menos movimiento en todo el proyecto») y `21c712bb` (el spec cubre todo el
panel); bullet 2 → `21c712bb`, `83ec031c` y la Tarea 2 de este plan; bullet 3 → `42ddcb2d` («la «×» de quitar un rol
mide 24×24») y `9421bf3b` («INP medido en el listado de usuarios»). Antes de escribir, comprobar que los cinco
commits existen (uno por SHA) con `git -C <ruta> cat-file -e <sha>^{commit}`; si alguno faltara, **PARA** y escribe `bloqueo.md` (no se recorta el texto a criterio propio).

**Tests de aceptación**: ninguno de código.

**Verificación** (`verificar.sh calidad-a11y-r2 3 '<comando>'`):
- `grep -q "Filtrar, 2 filtros" CHANGELOG.md`
- `sed -n "/^### Accesibilidad del panel: axe en claro y oscuro/,/^### /p" CHANGELOG.md | tail -2 | head -1 | grep -qx "" && sed -n "/^### Accesibilidad del panel: axe en claro y oscuro/,/^### /p" CHANGELOG.md | tail -1 | grep -q "^### "`
  (mide la línea anterior al `###` que sigue al bloque nuevo y exige que ese `###` exista; probado por el arquitecto en
  copias: con la línea en blanco sale 0, sin ella sale 1)
- `for s in 97e5ebc7 21c712bb 83ec031c 42ddcb2d 9421bf3b; do git cat-file -e "$s^{commit}" || exit 1; done` (registrar
  ANTES de escribir el bloque)
- `sed -n "/^## Sin publicar/,\$p" CHANGELOG.md | grep -m1 "^### " | grep -qF "### Accesibilidad del panel: axe en claro y oscuro"`
- `test "$(git diff --name-only HEAD~1 HEAD)" = "CHANGELOG.md"` (registrar DESPUÉS del commit)
- `test "$(git diff HEAD~1 HEAD -- CHANGELOG.md | grep -v "^--- " | grep -c "^-")" = 0` (después del commit: solo agrega)

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-calidad-a11y -c core.fsmonitor=false commit -m "docs(changelog): accesibilidad del panel y nombre del disparador de filtros sin paréntesis" --only -- CHANGELOG.md`

## Tarea final

Registrar con `verificar.sh calidad-a11y-r2 final '<comando>'` (cada uno exit 0):
1. `~/bin/carga-segura ca2-stan-full -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
2. `git diff --name-only --diff-filter=AM origin/develop...HEAD -- "*.php" | xargs -r ./vendor/bin/pint --test`
3. `~/bin/carga-segura ca2-unit-all -- env APP_ENV=testing ./vendor/bin/pest --fail-on-skipped --fail-on-incomplete tests/Unit`
4. `for f in app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php; do red-team-fuzzer "$f" || exit 1; done`
5. `for f in app/Support/EtiquetaDelDisparadorDeFiltros.php app/Providers/AppServiceProvider.php; do o=$(universal-pattern-detector --with-semgrep "$f" 2>&1); printf "%s\n" "$o"; printf "%s\n" "$o" | grep -q "1 archivos analizados" || exit 1; printf "%s\n" "$o" | grep -q "Hallazgos: 0 ALTO" || exit 1; done`
   (escáneres sobre los archivos de esta rama, uno a uno; el detector sale 0 aunque encuentre algo, por eso se exige
   «1 archivos analizados» y «0 ALTO» en su salida, formato medido el 10-dic. Un hallazgo ALTO en esos archivos se
   corrige; los BAJO, como el `boot` largo previo, no)
6. `test -z "$(git status --porcelain --untracked-files=no)"`

**Aceptación del objetivo (la comprueba el arquitecto, no el constructor):** `Playwright E2E=SUCCESS` y `Pint + Pest=SUCCESS`
en `gh pr view 219 -R Hefesto-spa/hefesto-scaffold --json statusCheckRollup` sobre el commit publicado; sin eso el
trabajo no está aprobado. La suite completa (Pest con MariaDB y Playwright E2E con axe) la verifica el arquitecto en la CI de GitHub con
`ci-github.sh` sobre el commit publicado; el constructor NO hace push.

## Crítica Opus ronda 4 (10-dic): resolución

Las 8 objeciones se aplicaron: (1) commit de merge con `-m` literal; (2) control del CHANGELOG por presencia de
líneas, no por orden; (3) merge localizado con `git rev-list --merges -1 --first-parent HEAD`; (4) comentario literal
de tres líneas; (5) línea en blanco final del bloque con su verificación; (6) `cat-file` registrado y PARA si falta un
SHA; (7) escáneres sobre los dos archivos de la rama, con el contador «1 archivos analizados» y «0 ALTO»; (8) grep de
`$action->getBadge())` y ausencia del closure viejo (`blank`/`filled`).

## Sellado forzado (César, 10-dic)

Ronda 5 de Opus (la última). Sus tres objeciones quedaron **aplicadas** (no queda ninguna pendiente):
1. La comprobación de la línea en blanco del CHANGELOG mide ahora el bloque nuevo y exige el `###` siguiente (probado en
   copias: 0 con la línea en blanco, 1 sin ella).
2. La búsqueda negativa del formato viejo usa `grep -r`, que ve la clase aún sin rastrear.
3. Guarda literal tipada de `EtiquetaDelDisparadorDeFiltros::para` y caso `negativo` (21 casos).
Menores tras aplicarlas: no bloquean la construcción, no son de seguridad y ningún test queda imposible ni trivial.

## Fuera de alcance

- Un test Feature que renderice un listado del panel (pedido por la crítica de la ronda 3): necesita MariaDB, que el
  constructor no tiene; el cableado real lo prueba el E2E de axe en la CI de GitHub, que es la aceptación del objetivo.

- A11Y-3 (`otp-input`), que espera el release de hefesto-laravel-ui (`a11y-3-pendiente.md`).
- Cambiar `e2e/tests/accesibilidad.spec.ts`, las vistas o el CSS de `vendor/filament`, o quitar la insignia en cero.
- Levantar bases de datos o contenedores; push, PR o merge.

PLAN_LISTO
