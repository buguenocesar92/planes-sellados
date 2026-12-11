# onboarding-selector: la pre-acción del tour solo pulsa anclas `[data-tour-accion="<id>"]`

**Lugar de trabajo:** worktree `~/ai-worktrees/scaffold-laravel-filament-pwa-onboarding`, rama
`bugfix/claude-onboarding-selector-20261201`, ramificada desde `origin/develop` @ `d6e1507`. Base del diff para los
escáneres: `d6e1507`.

Origen: hallazgo **M-1** (auditoría del módulo de onboarding, 1-dic), confirmado en este repo sobre `origin/develop`.
El contrato es el mismo que se selló para la copia gemela del módulo en otra base de código propia (código propio,
portado por decisión de César; sin datos ni marca de otra entidad).

## Entorno

- En este worktree no hay `vendor/`. Instalar con
  `~/bin/carga-segura onbsel -- php ~/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-progress`
  (Composer ≥ 2.11; el del host es viejo y rechaza el lock). Si pide credenciales de paquetes privados, usar
  `COMPOSER_AUTH` con el token de la cuenta muni-graneros que da `gh auth token --user muni-graneros`, **sin imprimirlo
  ni escribirlo en disco** (nunca `gh auth switch`).
- Los tests PHP de `tests/Feature` usan MariaDB: se corren con `tools/dev/test-aislado.sh onbsel <args de pest>`
  (contenedor desechable unido al stack del scaffold que ya corre; base propia `sistema_def_onbsel_test`).
- Node para los tests JS: `~/.nvm/versions/node/v22.23.4/bin/node`.
- Si `.env` falta y algo lo exige: `cp .env.example .env && php artisan key:generate`. **Prohibido leer `.env`
  reales** o el entorno de otros procesos/contenedores.

## Docker permitido

Solo lo que hace `tools/dev/test-aislado.sh` (un `docker run --rm` unido a la red del stack del scaffold). Prohibido
`docker compose up/down/restart`, `docker stop/rm` de contenedores existentes, `docker inspect`/`exec` sobre
contenedores ajenos y leer su entorno.

## Reglas para el constructor (obligatorias)

- **Prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh` (solo anexa).
- Todo lo pesado (composer, suites, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`, uno a la vez.
  **Prohibido** exportar, modificar o pasar cualquier `CARGA_MAX*` y editar `~/bin/carga-segura` o
  `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si aparece, rechaza.
- El motor de pruebas queda fijo: Pest (vía `tools/dev/test-aislado.sh`) y `node --test` con el Node 22 indicado. No se
  agrega otro. Si un comando del plan no puede correr, se escribe `bloqueo.md` con la salida literal.
- Tests de aceptación en `.superpowers/minimax/onboarding-selector/aceptacion/`, copiados **literales** con `cp`:
  - `OnboardingPreAccionTest.php` → `tests/Feature/OnboardingPreAccionTest.php`;
  - `OnboardingJsPreAccionTest.php` → `tests/Feature/OnboardingJsPreAccionTest.php`;
  - `onboarding-pre-accion.test.mjs` → `tests/js/onboarding-pre-accion.test.mjs`;
  - `onboarding-pre-accion-recorrido.test.mjs` → `tests/js/onboarding-pre-accion-recorrido.test.mjs`.
  `tests/js` no existe: `mkdir -p tests/js` antes del `cp`. Si un test no se puede cumplir, `bloqueo.md` con la salida
  exacta, sin editar el test.
- Prohibido editar `aceptacion/`, `plan.md`, `~/.claude/skills/minimax-con-arquitecto-claude/**` y cualquier script de
  `~/bin`.
- No tocar `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`, `tools/`,
  `docker-compose*.yml`.
- Commits en español, sin `Co-Authored-By` ni atribución a IA. Cada tarea termina con
  `git -c core.fsmonitor= add -- <archivos nuevos exactos>` (nunca `-A`) y
  `git -c core.fsmonitor= commit --only -- <las mismas rutas y las modificadas>`. Nunca `git stash`, nunca push.
  - Tarea 1: `app/Models/OnboardingStep.php`, `app/Http/Controllers/OnboardingController.php`,
    `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php`, la migración nueva,
    `CHANGELOG.md` y `tests/Feature/OnboardingPreAccionTest.php`.
  - Tarea 2: `public/js/onboarding.js`, `resources/views/onboarding/scripts.blade.php`, los dos `tests/js/*.mjs` y
    `tests/Feature/OnboardingJsPreAccionTest.php`.
- El `--rojo` y el verde de una tarea se registran con el comando **literalmente idéntico** (la compuerta indexa por el
  texto del comando).
- Prohibido quitar o debilitar el filtro del controlador «porque el modelo ya valida»: la barrera del modelo no cubre
  `query()->update()`, `insert`, `upsert`, `saveQuietly` ni `withoutEvents`, y las filas heredadas solo las filtra el
  API.
- Si `command -v red-team-fuzzer` o `command -v universal-pattern-detector` fallan, `bloqueo.md` y no se instalan.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh onboarding-selector <N|final> [--rojo] '<comando>'`.

## Diagnóstico

- `public/js/onboarding.js:107-118` (`prepareStep`): `document.querySelector(step.pre_action_selector)` y `.click()`
  con el valor tal como llega del API.
- `public/js/onboarding.js:120-126` (`usableSteps`): consulta el DOM con el mismo valor sin filtrar.
- `public/js/onboarding.js:211-218` (`autoStart`) + `:238-246`: el tour arranca solo al cargar la página y en cada
  `livewire:navigated`, y `drive()` (`:208`) ejecuta `prepareStep(steps[0])` antes de mostrar nada.
- `app/Http/Controllers/OnboardingController.php:91`: `'pre_action_selector' => $s->pre_action_selector`, entregado
  tal cual (título y descripción sí se escapan con `e()`, `:88-89`).
- `app/Models/OnboardingStep.php:19-27`: el campo es `fillable` sin ninguna regla.
- `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:44-48`: `TextInput` con solo
  `maxLength(255)`, placeholder `[data-tour="nav-registro"]` y el texto «el tour pulsará».
- `app/Policies/OnboardingStepPolicy.php:33-45`: crear/editar pasos exige `update_onboarding_tour`, un permiso de
  contenido que Shield puede delegar a un rol que no es `super_admin`.
- `resources/views/onboarding/scripts.blade.php:18`: `js/onboarding.js?v=1` (el navegador puede seguir usando la copia
  vieja si no cambia el parámetro).
- **Vector (confirmado)**: no hay fuente en la URL ni XSS: `querySelector` no ejecuta código y el texto que va a
  `innerHTML` ya está escapado. La fuente es el dato guardado: quien tiene `update_onboarding_tour` guarda en el tour del
  rol administrador una pre-acción que apunta a un botón destructivo (`button.fi-btn-danger`,
  `.fi-modal button[type="submit"]`, `button[wire\:click*="delete"]`). El tour del panel arranca solo y el navegador del
  administrador hace el clic con su sesión (clic delegado / confused deputy). Reproducido con
  `aceptacion/onboarding-pre-accion-recorrido.test.mjs` contra `d6e1507`: «pulsó "button.fi-btn-danger" con la sesión
  de quien ve el tour».
- `database/seeders/OnboardingToursSeeder.php` no siembra `pre_action_selector` y ninguna vista tiene `data-tour`
  (`grep -rln data-tour resources app` solo devuelve el RelationManager): hoy nadie depende de una pre-acción.
- La columna viene de `database/migrations/2026_06_07_000001_create_onboarding_system_tables.php:36`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una lista blanca con una sola fuente de verdad (constante y
  método estático en el modelo) aplicada en cuatro bordes; un arreglo de causa no es un patrón.

## Decisión de contrato

- Única forma admitida de `pre_action_selector`: `[data-tour-accion="<id>"]`, con `<id>` que cumpla `^[a-z0-9-]{1,64}$`.
  - PHP, anclado con `\A…\z` (porque `$` acepta un salto de línea final):
    `'/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/'`.
  - JS, sin bandera `m`: `/^\[data-tour-accion="[a-z0-9-]{1,64}"\]$/`.
- `data-tour-accion` es un atributo **distinto** de `data-tour`: `data-tour` marca lo que se puede resaltar;
  `data-tour-accion` es el permiso explícito, puesto en la vista por quien escribe el código, de que el tour lo pulse.
- `element_selector` **no** se restringe: solo se resalta, nunca se pulsa.
- Un `[data-tour="x"]` de pre-acción existente pasa a `[data-tour-accion="x"]` y deja de pulsar hasta que la vista lleve
  `data-tour-accion="x"`. Falla hacia lo seguro y va en el CHANGELOG como cambio incompatible.

## Tarea 1: la lista blanca en el modelo, el API y el formulario (PHP)

1. **`app/Models/OnboardingStep.php`**:
   ```php
   public const PATRON_PRE_ACCION = '/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/';

   /** El selector si cumple la lista blanca; si no, null. Única fuente de verdad (modelo, API, formulario). */
   public static function preAccionPermitida(?string $selector): ?string
   {
       return is_string($selector) && preg_match(self::PATRON_PRE_ACCION, $selector) === 1 ? $selector : null;
   }

   protected static function booted(): void
   {
       static::saving(function (self $paso): void {
           if ($paso->isDirty('pre_action_selector')
               && $paso->pre_action_selector !== null
               && self::preAccionPermitida($paso->pre_action_selector) === null) {
               throw new \InvalidArgumentException(
                   'pre_action_selector solo admite la forma [data-tour-accion="identificador"].',
               );
           }
       });
   }
   ```
   Con un docblock del porqué (M-1). Solo valida cuando el campo cambia: una fila heredada se puede seguir editando en
   lo demás. El docblock dice que esta barrera no cubre `query()->update()`, `insert`, `upsert`, `saveQuietly` ni
   `withoutEvents`, y que el borde que manda es el filtro del API. Si la clase ya tiene un `booted()`, se agrega dentro.
2. **`app/Http/Controllers/OnboardingController.php:91`** pasa a
   `'pre_action_selector' => OnboardingStep::preAccionPermitida($s->pre_action_selector),` con un comentario. Es el
   borde que cierra el vector, porque filtra también lo que ya estaba en la base. La forma de la respuesta no cambia;
   `title`/`description` siguen escapados y `element_selector` no cambia.
3. **`StepsRelationManager.php`**, campo `pre_action_selector`:
   ```php
   TextInput::make('pre_action_selector')
       ->label('Pre-acción: clic antes del paso (opcional)')
       ->maxLength(255)
       ->regex(OnboardingStep::PATRON_PRE_ACCION)
       ->validationMessages([
           'regex' => 'Solo se admite la forma [data-tour-accion="identificador"], con minúsculas, cifras y guiones.',
       ])
       ->placeholder('[data-tour-accion="nav-registro"]')
       ->helperText('El tour solo pulsa elementos que la vista marcó con data-tour-accion="…". Escribe [data-tour-accion="identificador"]; cualquier otro selector se rechaza.'),
   ```
   Agregar `use App\Models\OnboardingStep;`. Verificar en `vendor/filament/forms/src/Components/Concerns/CanBeValidated.php`
   (o donde viva en la versión instalada) que `regex()` y `validationMessages()` existen; si no, `bloqueo.md`.
4. **Migración nueva** `database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php`:
   - autocontenida (clase anónima), sin importar clases de la app, guardada por `Schema::hasTable('onboarding_steps')`;
   - recorre `DB::table('onboarding_steps')->whereNotNull('pre_action_selector')->lazyById()` y aplica, en orden:
     1. si cumple `/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/`, se deja;
     2. si cumple `/\A\[data-tour="([a-z0-9-]{1,64})"\]\z/`, pasa a `[data-tour-accion="$1"]`;
     3. cualquier otro valor pasa a `null`;
   - `down()` vacío, con un comentario: no se restauran selectores arbitrarios;
   - no toca `element_selector` ni registra en el log los valores descartados; correrla dos veces no cambia el resultado.
5. **`CHANGELOG.md`**, bajo `## Sin publicar`: una subsección «Seguridad (2026-12-01): pre-acción del tour», marcada
   como **cambio incompatible**, con la nueva forma de las pre-acciones, la migración de saneo y la nota
   «**Sistema ya generado**: no lo recibe solo; hay que portar modelo, controlador, formulario, migración y
   `public/js/onboarding.js`» (mismo estilo que las entradas vecinas).

Test: `tests/Feature/OnboardingPreAccionTest.php` (copia literal).

Verificación, primero en rojo (con el test copiado y antes del cambio) y después en verde, mismo texto:
```bash
~/bin/carga-segura onbsel-t1 -- tools/dev/test-aislado.sh onbsel tests/Feature/OnboardingPreAccionTest.php
```
También en verde:
```bash
~/bin/carga-segura onbsel-t1b -- tools/dev/test-aislado.sh onbsel tests/Feature/OnboardingControllerTest.php tests/Feature/OnboardingXssTest.php tests/Feature/PoliciesDeOnboardingTest.php
```

## Tarea 2: el JS revalida antes de pulsar

1. **`public/js/onboarding.js`**:
   - Junto a las funciones auxiliares: `var PATRON_PRE_ACCION = /^\[data-tour-accion="[a-z0-9-]{1,64}"\]$/;` y
     `function preAccionPermitida(selector) { return typeof selector === 'string' && PATRON_PRE_ACCION.test(selector) ? selector : null; }`,
     con un comentario del porqué (tercera barrera; el servidor ya filtra).
   - `prepareStep`: `var pre = preAccionPermitida(step.pre_action_selector);`. Solo con `pre` se hace
     `document.querySelector(pre)` y `.click()`. Con un valor no permitido no se consulta el DOM con él: el paso sigue
     como si no tuviera pre-acción.
   - `usableSteps`: la misma regla. Una pre-acción no permitida cuenta como ausente y decide `element_selector`.
   - `window.Onboarding` suma `preAccionPermitida: preAccionPermitida`, `prepararPaso: prepareStep` y
     `pasosUsables: usableSteps`. Las claves existentes no cambian.
2. **`resources/views/onboarding/scripts.blade.php:18`**: `?v=1` pasa a `?v=2`, para que el navegador no siga usando el
   archivo viejo en caché.
3. Tests: `mkdir -p tests/js`; copiar los dos `.mjs` a `tests/js/` y `OnboardingJsPreAccionTest.php` a `tests/Feature/`.

Verificación, primero en rojo (con los tests copiados y antes del cambio) y después en verde, mismo texto:
```bash
~/.nvm/versions/node/v22.23.4/bin/node --test tests/js/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs
```
Rojo esperado contra `d6e1507`: 7 fallos (entre ellos «pulsó "button.fi-btn-danger"»). Verde: `# pass 8`, `# fail 0`.
También en verde:
```bash
grep -q "js/onboarding.js.) }}?v=2" resources/views/onboarding/scripts.blade.php
```

## Tarea final: verificación completa

Registrar con `verificar.sh onboarding-selector final`:
1. `bash -c 'd=.superpowers/minimax/onboarding-selector/aceptacion; diff -q $d/OnboardingPreAccionTest.php tests/Feature/OnboardingPreAccionTest.php && diff -q $d/OnboardingJsPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php && diff -q $d/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion.test.mjs && diff -q $d/onboarding-pre-accion-recorrido.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs'` (exit 0).
2. `~/.nvm/versions/node/v22.23.4/bin/node --test tests/js/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs` (exit 0).
3. `~/bin/carga-segura onbsel-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0; sin baseline nuevo ni `@phpstan-ignore`).
4. Suite completa **comparada contra la base** (v2 del plan: la imagen local del stack no trae git y el Redis del stack
   no es alcanzable desde `test-aislado.sh`, así que la suite tiene 70 fallos de entorno que ya existen en `d6e1507`;
   el arquitecto dejó el informe JUnit de la base en `~/ai-worktrees/_onbsel/scaffold-base/storage/junit-base.xml`,
   corrido con el mismo script sobre un worktree detached de `d6e1507`: 1645 tests, 70 fallos). Se registra:
   `bash -c '~/bin/carga-segura onbsel-suite2 -- tools/dev/test-aislado.sh onbsel --log-junit /app/storage/junit-rama.xml; python3 /home/cesar/ai-worktrees/_onbsel/comparar-junit.py /home/cesar/ai-worktrees/_onbsel/scaffold-base/storage/junit-base.xml storage/junit-rama.xml'`
   (exit 0 = ningún fallo nuevo respecto de la base y no se ejecutan menos tests). Con eso en verde, `bloqueo.md` se
   elimina (era el bloqueo del paso 4 original). `storage/junit-rama.xml` no se commitea (storage está ignorado).
5. `./vendor/bin/pint --test app/Models/OnboardingStep.php app/Http/Controllers/OnboardingController.php app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php tests/Feature/OnboardingPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php` (exit 0).
6. `red-team-fuzzer --base d6e1507 .` y `universal-pattern-detector --with-semgrep --base d6e1507 .` (exit 0).
7. `bash -c 'test -z "$(git -c core.fsmonitor= status --porcelain -- app database public resources tests CHANGELOG.md)"'` (exit 0).

`npm run build` no aplica: `public/js/onboarding.js` es un asset estático que no pasa por Vite.

## Fuera de alcance

- Restringir `element_selector` (solo resalta).
- El reset del progreso de otro usuario autorizado con `view_any_onboarding::tour` en `OnboardingController::reset`
  (`:131-134`): se reporta aparte, no se toca aquí.
- Marcar vistas con `data-tour-accion`: hoy ningún tour del scaffold usa pre-acciones.
- `presets/terreno/**` (tour propio en TypeScript, sin `pre_action_selector`).
- Propagar a los sistemas generados (licencias, rrhh, control-acceso, discapacidad, paginaweb, inventario, ferias-api):
  carriles aparte, uno por repo.
- Push, PR y merge.

PLAN_LISTO
