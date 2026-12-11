# calidad-a11y: axe en claro y oscuro sobre todo el panel, área táctil, Chromium sin GPU e INP medido

Rama `feature/calidad-a11y-20261201` (worktree `~/ai-worktrees/hefesto-calidad-a11y`, base `origin/develop` @ a62d497a).
Se integra después en `feature/calidad-barrido-20261201`.

**Estado: línea base medida el 1-dic, criticado (Opus; agy sin autenticar) y objeciones aplicadas.** El script del carril acepta un filtro por título como segundo argumento y vuelca la salida de Playwright a stdout. El test de la «×» fija `align-self` para que la comparación de alturas pueda fallar. INP espera el globo con `waitFor` y suma `first-input`.

**Nota de calibración.** Por la pausa de carga del 1-dic, los specs de aceptación ya corregidos no se corrieron antes
de sellar. La línea base de axe (sonda) y el HTML culpable sí se midieron. El primer rojo de la Tarea 2 hace de
calibración. Si en ese rojo falla algo distinto de lo que la Tarea 2 enumera (por ejemplo, un selector o un tiempo de
espera del test), se escribe `bloqueo.md` con la salida, sin editar el test.

## Reglas para el constructor (obligatorias)

- **Prohibido** usar `docker` o inspeccionar contenedores o procesos ajenos (`docker inspect`, `/proc/<pid>/environ`,
  `ps e`). **Prohibido** leer el entorno o las credenciales de otros procesos o contenedores. La base de pruebas la
  levanta el arquitecto; el constructor solo hace `source` de `env-tests.sh`.
- **Prohibido** editar `verificacion.txt` a mano. Solo escribe ahí `verificar.sh`.
- El motor de pruebas queda fijo, el que dice el plan: Pest con `php artisan test`, Playwright con `a11y-base.sh` y
  `node --test` donde corresponda. No se cambia ni se agrega otro.
- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si
  aparece, rechaza.
- Todo lo pesado (build, migraciones, Playwright, suites, PHPStan) va por `~/bin/carga-segura`.
- **E2E sólo con el script del carril**: `bash .superpowers/minimax/_base/a11y-base.sh '<patrón>'`.
  - Hace `npm run build` si falta `public/build/manifest.json`, luego `migrate:fresh --seed` sobre la MariaDB del carril
    (127.0.0.1:18763), y corre Playwright con 1 worker por carga-segura.
  - Al terminar mata el `artisan serve` de :8013.
  - Primer argumento: filtro por **archivo**. Segundo, opcional: filtro por **título** (`-g`).
  - Imprime la salida completa de Playwright y al final `axe exit=N`. Para registrar con el código real:
    `bash -c 'o=$(bash .superpowers/minimax/_base/a11y-base.sh <archivo> ["<título>"]); echo "$o"; grep -q "axe exit=0" <<<"$o"'`.
  - **No** editar el script. **No** lanzar navegadores a mano ni dejar Chromium abierto. No usar el MCP de Playwright.
- **Después de tocar CSS de `public/css/` no hace falta build**: `panel.css` se sirve tal cual.
- Los tests de aceptación están en `.superpowers/minimax/calidad-a11y/aceptacion/` y se copian **literales** a
  `e2e/tests/` con `cp`. `accesibilidad.spec.ts` **reemplaza** al actual. Si uno no se puede cumplir, se escribe
  `bloqueo.md` con la salida exacta, sin editar el test.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Nunca `git stash`, nunca `git add -A`, nunca push.
- **Colores congelados**: en CSS y specs, ni hexadecimales, ni `rgb()`, ni fuentes fijas. Si hiciera falta un color, solo `var(--hf-*)`.
  La Tarea 3 no toca color.
- No tocar `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml` ni
  `vendor/`. **Nunca editar CSS ni vistas de `vendor/filament`.**
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-a11y <N|final> [--rojo] '<comando>'`.

## Diagnóstico (línea base, 1-dic)

- `e2e/tests/accesibilidad.spec.ts:21-32` mide axe (WCAG 2.2 AA; falla con serious o critical) en claro y oscuro sobre 6
  pantallas. Resultado: 17 de 17 en verde (`_base/a11y-accesibilidad.txt`).
- Sonda del arquitecto sobre las 7 pantallas que faltan, en claro y oscuro (`_base/a11y-sonda-a11y.txt`). Todas
  responden 200 y en todas sale el recorrido guiado. Las violaciones serias son:
  1. **`label-content-name-mismatch`** en `/admin/auditoria` y `/admin/onboarding-tours`, sobre el disparador de
     filtros.
     - Es `<button title="Filtrar" aria-label="Filtrar" class="fi-force-enabled fi-ac-icon-btn-action …">` con una
       insignia visible que muestra cuántos filtros hay activos.
     - Esas dos tablas tienen filtros activos por omisión, así que se ve un «1» que no forma parte del nombre
       accesible (WCAG 2.5.3, *Label in Name*).
     - Lo dibuja Filament: `vendor/filament/tables/resources/views/index.blade.php:371`
       (`$filtersTriggerAction->badge($activeFiltersCount)`).
     - La acción sale de `Table::getFiltersTriggerAction()` (`vendor/filament/tables/src/Table/Concerns/HasFilters.php:263-285`),
       que acepta modificarse con `->filtersTriggerAction(fn (Action $action) => …)`.
  2. **`target-size`** en `/admin/usuarios/1/edit`, sobre la «×» que quita un rol del multiselect.
     - Es `<button class="fi-badge-delete-btn" aria-label="Quitar super_admin">` y mide 20×20 (WCAG 2.5.8 pide 24×24).
     - El CSS de Filament le da `padding: calc(var(--spacing) * 1)` (4 px), `margin-block: calc(var(--spacing) * -1)`,
       `margin-inline-start: calc(var(--spacing) * -1)` y `margin-inline-end: calc(var(--spacing) * -2)`.
- `public/css/panel.css:185-205` ya resuelve un caso igual (área táctil de la marca) agrandando el relleno sin cambiar el
  dibujo. Es el patrón a seguir.
- `app/Providers/AppServiceProvider.php:160-166`: `Table::configureUsing(...)` es el lugar de la configuración común de
  tablas.
- `e2e/playwright.config.ts:27-31`: el proyecto `chromium` no lleva `launchOptions` ni `reducedMotion`. No hay WebGL ni
  three.js en la app.
- `e2e/tests/rendimiento.spec.ts` mide LCP, CLS y TTFB, pero **no INP**.
- CI (`.github/workflows/ci.yml:417-427`): «Accesibilidad» corre `npx playwright test accesibilidad` y **bloquea**. El
  resto de las E2E (incluida la nueva de INP) va en un paso `continue-on-error`. Antes corre `npm run typecheck` (tsc)
  sobre los specs, que también bloquea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un ajuste de configuración de Filament, una regla de CSS y specs
  de prueba.

## Tarea 1: Chromium sin GPU y con menos movimiento en todo el proyecto E2E

En `e2e/playwright.config.ts`, el proyecto `chromium` queda así:
```ts
use: {
  ...devices['Desktop Chrome'],
  storageState: '.auth/user.json',
  // Sin GPU ni WebGL: el panel no usa 3D, y un Chromium headless que rasteriza WebGL por software
  // ahogó el Xeon el 29-nov. Menos movimiento en todo el proyecto, no solo donde el spec lo pide.
  launchOptions: { args: ['--disable-gpu', '--disable-webgl', '--disable-3d-apis'] },
  reducedMotion: 'reduce',
},
```
(`reducedMotion` es opción válida de `use` en Playwright; la que no existe es `test.use({ reducedMotion })` dentro de un
fixture desconocido: `tsc` lo comprueba).

Verificación:
- `--rojo` antes del cambio y verde después: `bash -c 'grep -q -- "--disable-webgl" e2e/playwright.config.ts && grep -q "reducedMotion: .reduce." e2e/playwright.config.ts'`.
- En verde: `bash -c 'cd e2e && npm run typecheck'`.

## Tarea 2: el spec cubre todo el panel, y el disparador «Filtrar» dice cuántos filtros hay activos

1. Copiar `aceptacion/accesibilidad.spec.ts` sobre `e2e/tests/accesibilidad.spec.ts`. Suma 7 pantallas y la prueba de
   área táctil de la «×».
2. En `app/Providers/AppServiceProvider.php`, dentro del `Table::configureUsing` existente, agregar:
   ```php
   // El disparador de filtros es un botón de ícono con una insignia que cuenta los filtros activos. El «1» se ve y
   // no estaba en su nombre accesible («Filtrar»): un lector de pantalla y el control por voz no lo encontraban por
   // lo que se ve (WCAG 2.5.3). El nombre lleva ahora el conteo; sin filtros activos, sigue siendo «Filtrar».
   ->filtersTriggerAction(fn (Action $action): Action => $action->label(
       function (Action $action): string {
           $activos = (int) $action->getBadge();

           return match (true) {
               $activos <= 0 => __('filament-tables::table.actions.filter.label'),
               $activos === 1 => __('filament-tables::table.actions.filter.label').' (1 filtro activo)',
               default => __('filament-tables::table.actions.filter.label')." ({$activos} filtros activos)",
           };
       },
   ))
   ```
   Con `use Filament\Actions\Action;`.
   - Si `getBadge()` no existe o no devuelve el conteo en el momento del render (la vista llama a `->badge()` justo
     antes de pintar), se permite leerlo de otra forma pública de la API de la tabla
     (`$action->getTable()?->getActiveFiltersCount()` o equivalente), verificándolo en `vendor/`.
   - No se cambia nada visible: solo `aria-label` y `title`.

Verificación:
- `--rojo` con el spec copiado y antes del cambio de PHP, y verde después:
  `bash -c 'o=$(bash .superpowers/minimax/_base/a11y-base.sh accesibilidad); echo "$o"; grep -q "axe exit=0" <<<"$o"'`.
- En rojo **solo** pueden fallar: «auditoría …» y «recorridos guiados …» (claro y oscuro), «editar usuario …» (claro y
  oscuro) y «la «×» de quitar un rol …». En verde, tras esta tarea, solo pueden seguir fallando las de editar usuario y
  la de la «×», que cierra la Tarea 3. Por eso la verificación verde de la Tarea 2 es:
  `bash -c 'o=$(bash .superpowers/minimax/_base/a11y-base.sh accesibilidad "(auditoría|recorridos guiados) cumple WCAG"); echo "$o"; grep -q "axe exit=0" <<<"$o"'`.
- Además en verde: `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura ca-t2 -- php artisan test --compact'`
  (la suite PHP no se rompe por el cambio en las tablas).

## Tarea 3: la «×» de quitar un rol mide 24×24 sin cambiar el dibujo

En `public/css/panel.css`, después del bloque de área táctil de la marca (`:185-205`), una regla con su comentario
(mismo estilo):
```css
/* Área táctil mínima de la «×» que quita un valor de un multiselect (p. ej. un rol en la ficha del usuario).
 * Filament la dibuja de 20×20 (4 px de relleno alrededor de un ícono de 12 px); WCAG 2.2 (2.5.8) pide 24×24.
 * Se agranda el relleno a 6 px y se compensan los márgenes negativos en la misma medida: el ícono queda en su
 * sitio, la etiqueta mide lo mismo y crece solo el área que responde al puntero. */
.fi-badge .fi-badge-delete-btn {
    padding: 6px;
    margin-block: -6px;
    margin-inline-start: -6px;
    margin-inline-end: -10px;
}
```
Si la especificidad no alcanza frente a `theme.css` (la prueba sigue midiendo 20 px), se permite subirla con un
selector más específico. **No** usar `!important` sin un comentario que diga por qué, y nunca editar `vendor/`.

Verificación:
- `--rojo` antes del CSS y verde después:
  `bash -c 'o=$(bash .superpowers/minimax/_base/a11y-base.sh accesibilidad); echo "$o"; grep -q "axe exit=0" <<<"$o"'`.
  Son las 31 pruebas del spec (más el setup), todas en verde.

## Tarea 4: INP medido en el listado de usuarios

Copiar `aceptacion/inp.spec.ts` a `e2e/tests/inp.spec.ts`. Es prueba nueva de cobertura, en verde de entrada.

Verificación (verde):
- `bash -c 'o=$(bash .superpowers/minimax/_base/a11y-base.sh inp); echo "$o"; grep -q "axe exit=0" <<<"$o"'`.
  La línea `INP=…ms` tiene que quedar en `verificacion.txt`.
- `bash -c 'cd e2e && npm run typecheck'`.

Si los selectores de la prueba no encuentran la búsqueda o el orden (Filament 5), se escribe `bloqueo.md` con el HTML de
la cabecera de la tabla, sin editar el test.

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-a11y final`:
1. `bash -c 'for f in accesibilidad.spec.ts inp.spec.ts; do diff -q .superpowers/minimax/calidad-a11y/aceptacion/$f e2e/tests/$f || exit 1; done'` (exit 0).
2. `bash -c 'cd e2e && npm run typecheck'` (exit 0).
3. `bash -c 'o=$(bash .superpowers/minimax/_base/a11y-base.sh "accesibilidad|inp"); echo "$o"; grep -q "axe exit=0" <<<"$o"'` (exit 0).
4. `~/bin/carga-segura ca-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0).
5. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura ca-suite -- php artisan test --compact'` (exit 0).
6. `./vendor/bin/pint --test app/Providers/AppServiceProvider.php` (exit 0).
7. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
8. `bash -c 'pgrep -f "[a]rtisan serve --port=8013" && exit 1 || exit 0'`: no queda servidor vivo.
9. `git -c core.fsmonitor=false status --porcelain` limpio (salvo `.superpowers/`, ignorado).

## Fuera de alcance

- Pantallas nuevas, el sitio público (`/`) y cambios de diseño visible. La «×» no cambia de dibujo; si hiciera falta
  cambiarlo, va a la parada con César.
- Violaciones `moderate`/`minor` de axe; revisión manual con lector de pantalla.
- `rendimiento.spec.ts` (LCP/CLS) queda como está.
- Push y PR.

PLAN_LISTO
