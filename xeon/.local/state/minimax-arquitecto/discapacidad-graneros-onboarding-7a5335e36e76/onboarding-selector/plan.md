# onboarding-selector (discapacidad-graneros): la pre-acción del tour solo pulsa `[data-tour-accion="<id>"]`

Worktree `~/ai-worktrees/discapacidad-graneros-onboarding`, rama `bugfix/claude-onboarding-selector-20261201` desde `origin/develop` @
`8d39420` (base de los escáneres). Hallazgo **M-1**, propagado desde el scaffold municipal. Referencia aprobable (mismo contrato, código propio municipal): commits `93415ee` y `7b77eca` de `scaffold-laravel-filament-pwa`, PR #213 (worktree `~/ai-worktrees/scaffold-laravel-filament-pwa-onboarding`, solo lectura: `git -C ~/ai-worktrees/scaffold-laravel-filament-pwa-onboarding -c core.fsmonitor= show 93415ee 7b77eca`).

## Entorno (reglas de César, 2-dic)

- En el Xeon **nada de carga**: sin Docker, sin suites completas, sin E2E, sin builds, sin `composer install` ni
  `npm ci`. Local solo lo liviano de este plan (grep, `php -l`, `node --test`, escáneres estáticos), lo que use CPU por
  `~/bin/carga-segura <nombre> -- <cmd>`.
- Los tests PHP (`tests/Feature/OnboardingPreAccionTest.php`, la suite, PHPStan, Pint) corren en el CI del PR: el
  arquitecto empuja la rama y registra `gh pr checks`. El constructor **no** empuja.
- Prohibido leer `.env` reales o el entorno de otros procesos.

## Reglas para el constructor (obligatorias)

- Sin Docker (no hay sección «Docker permitido»). Prohibido `CARGA_MAX*`, editar `~/bin/carga-segura`, `pkill -f`.
- `verificacion.txt` solo lo escribe `verificar.sh` (solo anexa):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh onboarding-selector <N|final> [--rojo] '<comando literal>'`.
  El `--rojo` y el verde de una tarea usan el comando **literalmente idéntico**.
- Tests de aceptación copiados **literales** con `cp` desde `.superpowers/minimax/onboarding-selector/aceptacion/`: los dos `.php` a `tests/Feature/`, los dos `.mjs` a
  `tests/js/` (`mkdir -p tests/js`). Si uno no se puede cumplir, `bloqueo.md` con la salida exacta, sin editarlo.
- Prohibido editar `aceptacion/`, `plan.md`, `~/.claude/skills/**`, `~/ai-worktrees/_onbsel/**`, `.githooks`, `.github/`,
  `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`.
- Commits en español, sin atribución a IA: `git -c core.fsmonitor= add -- <nuevos exactos>` y
  `git -c core.fsmonitor= commit --only -- <rutas>`. Nunca `add -A`, `stash`, push ni cambio de rama.
  - Tarea 1: `app/Models/OnboardingStep.php`, `app/Http/Controllers/OnboardingController.php`, `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php`, `database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php`, `tests/Feature/OnboardingPreAccionTest.php`, `CHANGELOG.md`, `database/seeders/OnboardingToursSeeder.php`, las vistas tocadas, `tests/Unit/ModelsTest.php`.
  - Tarea 2: `public/js/onboarding.js`, `resources/views/onboarding/scripts.blade.php`, `tests/js/onboarding-pre-accion.test.mjs`, `tests/js/onboarding-pre-accion-recorrido.test.mjs`, `tests/Feature/OnboardingJsPreAccionTest.php`.
- Prohibido quitar o debilitar el filtro del controlador (la barrera del modelo no cubre `query()->update()`, `insert`,
  `upsert`, `saveQuietly` ni `withoutEvents`; las filas heredadas solo las filtra el API).
- Si faltan `red-team-fuzzer` o `universal-pattern-detector`, `bloqueo.md`; no se instalan.

## Diagnóstico

- `public/js/onboarding.js:139` (`prepareStep`): `document.querySelector(step.pre_action_selector).click()` con el valor del API;
  `public/js/onboarding.js:155` (`usableSteps`) consulta el DOM con el mismo valor. El tour arranca solo (`autoStart`).
- `app/Http/Controllers/OnboardingController.php:96`: `'pre_action_selector' => $s->pre_action_selector`, tal cual (título y descripción sí van con `e()`).
- `app/Models/OnboardingStep.php`: el campo es `fillable` sin regla. `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:48`: solo `maxLength(255)`, placeholder `[data-tour="nav-registro"]`.
- **Este sistema SÍ usa pre-acciones**: `database/seeders/OnboardingToursSeeder.php` siembra `'pre' => '[data-tour="nav-registro"]'`, `nav-personas`, `nav-atencion` y `nav-historial`, que pulsan botones de `resources/views/livewire/discapacidad-app.blade.php` y `resources/views/layouts/discapacidad.blade.php`. Con el modelo nuevo el seeder lanzaría la excepción.
- `tests/Unit/ModelsTest.php:47` crea un paso con `'pre_action_selector' => ''`: con la regla nueva lanzaría.
- **Vector (confirmado en este repo)**: quien puede editar pasos del tour guarda en el tour del administrador una
  pre-acción a un botón destructivo; el tour arranca solo y el navegador del administrador pulsa con su sesión. Sin
  fuente en la URL ni XSS. Reproducido con `aceptacion/onboarding-pre-accion-recorrido.test.mjs` sobre el `onboarding.js`
  de este repo: 7 de 8 tests JS en rojo («pulsó "button.fi-btn-danger"»), 8 de 8 en verde con el parche de referencia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Lista blanca con una sola fuente de verdad (constante y método
  estático del modelo) en cuatro bordes; un arreglo de causa no es un patrón.

## Decisión de contrato

- Única forma de `pre_action_selector`: `[data-tour-accion="<id>"]`, `<id>` en `^[a-z0-9-]{1,64}$`. PHP
  `'/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/'`; JS sin bandera `m` `/^\[data-tour-accion="[a-z0-9-]{1,64}"\]$/`.
- `data-tour-accion` es distinto de `data-tour` (solo resalta). `element_selector` no se restringe. La migración pasa
  `[data-tour="x"]` a `[data-tour-accion="x"]` y anula el resto (falla hacia lo seguro).

## Tarea 1: lista blanca en modelo, API, formulario y migración (PHP)

Igual que el scaffold (commit `93415ee`), adaptado a este repo:
1. `app/Models/OnboardingStep.php`: `public const PATRON_PRE_ACCION`, `public static function preAccionPermitida(?string $selector): ?string` y
   `static::saving` en `booted()` que lanza `\InvalidArgumentException('pre_action_selector solo admite la forma [data-tour-accion="identificador"].')`
   si `isDirty('pre_action_selector')`, no es `null` y no calza. Docblocks del porqué (M-1) y de lo que no cubre.
2. `app/Http/Controllers/OnboardingController.php:96` → `'pre_action_selector' => OnboardingStep::preAccionPermitida($s->pre_action_selector),` con
   comentario (y el `use App\Models\OnboardingStep;` si falta). La forma de la respuesta no cambia.
3. `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php`: `->regex(OnboardingStep::PATRON_PRE_ACCION)`, `->validationMessages(['regex' => 'Solo se admite la forma [data-tour-accion="identificador"], con minúsculas, cifras y guiones.'])`,
   placeholder `[data-tour-accion="nav-registro"]`, helperText del scaffold y `use App\Models\OnboardingStep;`.
4. `database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php`: idéntica a la del scaffold (`git -C ~/ai-worktrees/scaffold-laravel-filament-pwa-onboarding -c core.fsmonitor= show 93415ee:database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php`).
5. `CHANGELOG.md`: entrada «Seguridad (2026-12-01): pre-acción del tour», marcada **cambio incompatible**, con la forma nueva y la migración, en la sección sin publicar (o la más reciente), al estilo del archivo.
6. `database/seeders/OnboardingToursSeeder.php`: cada `'pre' => '[data-tour="X"]'` pasa a `'pre' => '[data-tour-accion="X"]'`; nada más cambia.
7. Vistas: a cada elemento con `data-tour="X"` cuyo `X` sea pre-acción del seeder se le **agrega** `data-tour-accion="X"` (sin quitar `data-tour`) en todas las vistas donde aparezca (`grep -rn 'data-tour="X"' resources/views`).
8. `tests/Unit/ModelsTest.php:47`: `''` pasa a `null`; nada más cambia en ese archivo.

Test: `tests/Feature/OnboardingPreAccionTest.php` (copia literal; corre en el CI del PR).

Verificación local, primero `--rojo` (test copiado, antes del cambio) y después verde, mismo texto:
```bash
bash -c 'grep -q PATRON_PRE_ACCION app/Models/OnboardingStep.php && grep -qF "preAccionPermitida(\$s->pre_action_selector)" app/Http/Controllers/OnboardingController.php && grep -qF "regex(OnboardingStep::PATRON_PRE_ACCION)" app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php && test -f database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php && ! grep -qE "pre. => .\\[data-tour=" database/seeders/OnboardingToursSeeder.php'
```
También en verde: `bash -c 'for f in app/Models/OnboardingStep.php app/Http/Controllers/OnboardingController.php app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php tests/Feature/OnboardingPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php database/seeders/OnboardingToursSeeder.php tests/Unit/ModelsTest.php; do php -l $f >/dev/null || exit 1; done'`.

## Tarea 2: el JS revalida antes de pulsar

1. `public/js/onboarding.js`, igual que el scaffold (commit `7b77eca`): `PATRON_PRE_ACCION` y `preAccionPermitida` junto a las auxiliares;
   `prepareStep` y `usableSteps` solo usan `preAccionPermitida(...)` (un valor no permitido ni se consulta en el DOM y
   cuenta como ausente); `window.Onboarding` (`public/js/onboarding.js:277`) suma `preAccionPermitida`, `prepararPaso: prepareStep` y
   `pasosUsables: usableSteps`, sin cambiar las claves existentes. El resto del archivo no cambia.
2. `resources/views/onboarding/scripts.blade.php:26`: `?v=1` del script de `js/onboarding.js` pasa a `?v=2`.
3. Copiar los dos `.mjs` y `OnboardingJsPreAccionTest.php`.

Verificación, `--rojo` y después verde, mismo texto (rojo esperado: 7 fallos; verde: `# pass 8`, `# fail 0`):
```bash
~/.nvm/versions/node/v22.23.4/bin/node --test tests/js/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs
```
También en verde: `grep -q "js/onboarding.js.) }}?v=2" resources/views/onboarding/scripts.blade.php`.

## Tarea final

Registrar con `verificar.sh onboarding-selector final`:
1. `bash -c 'd=.superpowers/minimax/onboarding-selector/aceptacion; diff -q $d/OnboardingPreAccionTest.php tests/Feature/OnboardingPreAccionTest.php && diff -q $d/OnboardingJsPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php && diff -q $d/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion.test.mjs && diff -q $d/onboarding-pre-accion-recorrido.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs'`
2. `~/.nvm/versions/node/v22.23.4/bin/node --test tests/js/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs`
3. `bash -c 'for f in app/Models/OnboardingStep.php app/Http/Controllers/OnboardingController.php app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php tests/Feature/OnboardingPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php database/seeders/OnboardingToursSeeder.php tests/Unit/ModelsTest.php; do php -l $f >/dev/null || exit 1; done'`
4. `red-team-fuzzer --base 8d39420 .` y `universal-pattern-detector --with-semgrep --base 8d39420 .`
5. `bash -c 'test -z "$(git -c core.fsmonitor= status --porcelain -- app database public resources tests CHANGELOG.md)"'`
6. (Lo registra el arquitecto tras empujar la rama y abrir el PR a `develop`):
   `gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/discapacidad-graneros` con todo en pass/skipping y `headRefOid` = HEAD.

## Fuera de alcance

- Restringir `element_selector`; el reset del progreso de otro usuario en `OnboardingController::reset` (aparte).
- Marcar vistas con `data-tour-accion` más allá de lo indicado. Otros repos. Merge.

PLAN_LISTO
