# calidad-seguridad-onboarding-selector: la pre-acción del tour solo pulsa anclas `[data-tour-accion="<id>"]`

**Lugar de trabajo (1-dic, al levantarse la pausa):** worktree propio `~/ai-worktrees/hefesto-calidad-onboarding`, rama `feature/calidad-onboarding-selector-20261201`, ramificada desde `feature/calidad-barrido-20261201` @ 4ae6c3ef. Se integra después en la rama del barrido. MariaDB propia del carril: la que indica `_base/env-tests.sh`. Donde este plan diga `hefesto-calidad-barrido` o `feature/calidad-barrido-20261201` como lugar de trabajo, vale este worktree.


Anexo de `calidad-seguridad`, sellado aparte. Se integra después en la rama del barrido.

Origen: hallazgo **M-1** de `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-onboarding-20261201.md` (dev-30,
por encargo de dev-8a). El contrato es el mismo que selló dev-30 para el paquete `hefesto-laravel-onboarding`. Plan de
referencia, solo de lectura: `~/ai-worktrees/calidad-hefesto-laravel-onboarding/.superpowers/minimax/calidad-onboarding/plan.md`.
El scaffold tiene su propia copia del módulo y no consume el paquete.

## Reglas para el constructor (obligatorias)

- **Prohibido** usar `docker`, `podman` o `docker compose`, e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`). **Prohibido** leer el entorno, los
  archivos de entorno o las credenciales de otros procesos, contenedores o repos. La base de pruebas la levanta el
  arquitecto; el constructor solo hace `source` de `env-tests.sh`.
- **Prohibido** editar `verificacion.txt` a mano. Solo escribe ahí `verificar.sh`.
- El motor de pruebas queda fijo: Pest con `php artisan test`, y `node --test` con el Node 22 indicado. No se cambia ni
  se agrega otro. Si un comando del plan no puede correr, se escribe `bloqueo.md` con la salida literal.
- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si
  aparece, rechaza.
- Todo lo pesado (suites, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Antes de Pest: `source .superpowers/minimax/_base/env-tests.sh`. No crear ni leer `.env`.
- Node: `~/.nvm/versions/node/v22.23.4/bin/node`. Para que el test PHP lo encuentre:
  `export PATH=~/.nvm/versions/node/v22.23.4/bin:$PATH`.
- Tests de aceptación en `.superpowers/minimax/calidad-seguridad-onboarding-selector/aceptacion/`, copiados
  **literales** con `cp`:
  - `OnboardingPreAccionTest.php` va a `tests/Feature/OnboardingPreAccionTest.php`;
  - `OnboardingJsPreAccionTest.php` va a `tests/Feature/OnboardingJsPreAccionTest.php`;
  - `onboarding-pre-accion.test.mjs` va a `tests/js/onboarding-pre-accion.test.mjs`. El directorio no existe todavía:
    `mkdir -p tests/js` antes del `cp`.
  Si uno no se puede cumplir, se escribe `bloqueo.md` con la salida exacta, sin editar el test.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Nunca `git stash`, nunca `git add -A`, nunca push.
- No tocar `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon` ni `phpunit.xml`.
- El constructor corre entero dentro de
  `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh`, que lanza el
  arquitecto y tiene un candado flock. **Prohibido invocar `pesado-8c.sh` desde dentro**: pediría el mismo candado y se
  bloquearía para siempre. Lo pesado va por `~/bin/carga-segura`, como dicen los comandos. Prohibido usar nice o ionice.
- Si `command -v red-team-fuzzer` o `command -v universal-pattern-detector` fallan, se escribe `bloqueo.md` y no se
  instalan. En ese caso la tarea final NO está completa: el paso 6 queda en rojo y el carril espera al arquitecto.
- Cada tarea termina con `git -c core.fsmonitor=false add -- <archivos nuevos exactos>` (nunca `-A`; `commit --only` no
  acepta archivos sin seguimiento) y luego `git -c core.fsmonitor=false commit --only -- <las mismas rutas y las modificadas>`:
  - Tarea 1: el modelo, el controlador, el RelationManager, la migración nueva, `CHANGELOG.md` y
    `tests/Feature/OnboardingPreAccionTest.php`;
  - Tarea 2: `public/js/onboarding.js`, `tests/js/onboarding-pre-accion.test.mjs` y
    `tests/Feature/OnboardingJsPreAccionTest.php`.
  
  El paso 8 de la tarea final (git status limpio) presupone esos dos commits.
- Prohibido editar `aceptacion/`, `~/.claude/skills/minimax-con-arquitecto-claude/**` y cualquier script de `~/bin`.
- El `--rojo` y el verde de una tarea se registran con el comando literalmente idéntico (la compuerta indexa por el
  texto del comando).
- Prohibido quitar o debilitar el filtro del controlador «porque el modelo ya valida»: la barrera del modelo no cubre
  `query()->update()`, `insert`, `upsert`, `saveQuietly` ni `withoutEvents`, y las filas heredadas solo las filtra el API.
- **Fuera de alcance y prohibido tocar**: el reset de progreso ajeno (B-2, lo lleva dev-9c en `onboarding-reset-permiso`).
  Tampoco se toca nada de los tokens headless (B1, lo lleva dev-a3).
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-onboarding-selector <N|final> [--rojo] '<comando>'`.

## Diagnóstico

- `public/js/onboarding.js:107-117` (`prepareStep`): `document.querySelector(step.pre_action_selector)` y `.click()`
  con el valor tal como llega del API.
- `public/js/onboarding.js:120-126` (`usableSteps`): consulta el DOM con el mismo valor sin filtrar.
- `app/Http/Controllers/OnboardingController.php:91`: `'pre_action_selector' => $s->pre_action_selector`, entregado
  tal cual.
- `app/Models/OnboardingStep.php:19-27`: el campo es `fillable` sin ninguna regla.
- `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:44-48`: `TextInput` con solo
  `maxLength(255)`, placeholder `[data-tour="nav-registro"]` y el texto «el tour pulsará».
- **Vector**: quien puede editar tours (permiso de contenido) pone en el tour del rol administrador una pre-acción que
  apunta a un botón destructivo. El tour del panel arranca solo (`onboarding.js:228-247`, `autoStart`) y hace el clic
  con la sesión del administrador. No necesita XSS.
- `database/seeders/OnboardingToursSeeder.php` no siembra `pre_action_selector`. No hay vistas con `data-tour` en
  `resources/views` (`grep`), así que hoy nadie depende de una pre-acción.
- La tabla viene de `database/migrations/2026_06_07_000001_create_onboarding_system_tables.php:36`
  (`string('pre_action_selector')->nullable()`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**. Es una lista blanca con una sola fuente de verdad (constante y método estático
  en el modelo) aplicada en cuatro bordes.

## Decisión de contrato

- Única forma admitida de `pre_action_selector`: `[data-tour-accion="<id>"]`, con `<id>` que cumpla
  `^[a-z0-9-]{1,64}$`.
  - En PHP se ancla con `\A…\z`, porque `$` acepta un salto de línea final:
    `'/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/'`.
  - En JS: `/^\[data-tour-accion="[a-z0-9-]{1,64}"\]$/`, sin la bandera `m` (en JS, `$` sin `m` no acepta salto final).
- `data-tour-accion` es un atributo **distinto** de `data-tour`. `data-tour` marca lo que se puede resaltar y puede
  estar sobre un botón peligroso. `data-tour-accion` es el permiso explícito, puesto por quien escribe la vista, de que
  el tour lo pulse.
- `element_selector` **no** se restringe: solo se resalta, nunca se pulsa.
- Los `[data-tour="x"]` de pre-acción que ya existan pasan a `[data-tour-accion="x"]` y dejan de pulsar hasta que la
  vista lleve `data-tour-accion="x"`. Es fallar hacia lo seguro y va en el CHANGELOG como cambio incompatible.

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
   Va con un docblock del porqué (M-1). Solo se valida cuando el campo cambia: una fila heredada se puede seguir
   editando en lo demás. El docblock dice también que esta barrera no cubre `query()->update()`, `insert`, `upsert`,
   `saveQuietly` ni `withoutEvents`, y que el borde que manda es el filtro del API.
2. **`app/Http/Controllers/OnboardingController.php:91`** pasa a
   `'pre_action_selector' => OnboardingStep::preAccionPermitida($s->pre_action_selector),`, con un comentario. Es el
   borde que cierra el vector, porque filtra también lo que ya estaba en la base.
   - La forma de la respuesta no cambia.
   - `title` y `description` siguen escapados, y `element_selector` no cambia.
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
   Agregar `use App\Models\OnboardingStep;` si falta. Verificar en
   `vendor/filament/forms/src/Components/Concerns/CanBeValidated.php` que `regex()` y `validationMessages()` existen en
   la versión instalada; si no, escribir `bloqueo.md`.
4. **Migración nueva** `database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php`:
   - autocontenida, sin importar clases de la app, y guardada por `Schema::hasTable('onboarding_steps')`;
   - recorre `DB::table('onboarding_steps')->whereNotNull('pre_action_selector')->lazyById()` y aplica, en orden:
     1. si cumple `/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/`, se deja;
     2. si cumple `/\A\[data-tour="([a-z0-9-]{1,64})"\]\z/`, pasa a `[data-tour-accion="$1"]`;
     3. cualquier otro valor pasa a `null`;
   - `down()` queda vacío, con un comentario: no se restauran selectores arbitrarios;
   - no toca `element_selector` y no registra en el log los valores descartados;
   - correrla dos veces no cambia el resultado.
5. **`CHANGELOG.md`**: una entrada «Seguridad», marcada como cambio incompatible, con la nueva forma de las pre-acciones.
   Debe decir también que el reset de progreso ajeno (B-2) sigue abierto y que lo lleva dev-9c.

Tests: `tests/Feature/OnboardingPreAccionTest.php` (copia literal).

Verificación, primero en rojo (con el test copiado y antes del cambio) y después en verde:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cos-t1 -- php artisan test --compact tests/Feature/OnboardingPreAccionTest.php
```
También en verde:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cos-t1b -- php artisan test --compact tests/Feature/OnboardingControllerTest.php tests/Feature/OnboardingPermisoDelegadoTest.php tests/Feature/MigracionesPortablesTest.php
```

## Tarea 2: el JS revalida antes de pulsar

1. **`public/js/onboarding.js`**:
   - Junto a las funciones auxiliares van `var PATRON_PRE_ACCION = /^\[data-tour-accion="[a-z0-9-]{1,64}"\]$/;` y
     `function preAccionPermitida(selector) { return typeof selector === 'string' && PATRON_PRE_ACCION.test(selector) ? selector : null; }`,
     con un comentario del porqué (tercera barrera; el servidor ya filtra).
   - `prepareStep`: `var pre = preAccionPermitida(step.pre_action_selector);`. Solo con `pre` se hace
     `document.querySelector(pre)` y `.click()`. Con un valor no permitido no se consulta el DOM con él: el paso sigue
     como si no tuviera pre-acción.
   - `usableSteps`: la misma regla. Una pre-acción no permitida cuenta como ausente y decide `element_selector`.
   - `window.Onboarding` suma `preAccionPermitida: preAccionPermitida`, `prepararPaso: prepareStep` y
     `pasosUsables: usableSteps`, que exponen las dos funciones para el test. Las claves existentes no cambian.
2. Tests: `mkdir -p tests/js`, copiar `onboarding-pre-accion.test.mjs` a `tests/js/` y `OnboardingJsPreAccionTest.php` a
   `tests/Feature/`.

Verificación, primero en rojo (con los tests copiados y antes del cambio) y después en verde:
```bash
~/.nvm/versions/node/v22.23.4/bin/node --test tests/js/onboarding-pre-accion.test.mjs
```
También en verde:
```bash
bash -c 'export PATH=~/.nvm/versions/node/v22.23.4/bin:$PATH && source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cos-t2 -- php artisan test --compact tests/Feature/OnboardingJsPreAccionTest.php'
```
La salida no puede decir «skipped».

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-seguridad-onboarding-selector final`:
1. `bash -c 'diff -q .superpowers/minimax/calidad-seguridad-onboarding-selector/aceptacion/OnboardingPreAccionTest.php tests/Feature/OnboardingPreAccionTest.php && diff -q .superpowers/minimax/calidad-seguridad-onboarding-selector/aceptacion/OnboardingJsPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php && diff -q .superpowers/minimax/calidad-seguridad-onboarding-selector/aceptacion/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion.test.mjs'` (exit 0).
2. `~/.nvm/versions/node/v22.23.4/bin/node --test tests/js/onboarding-pre-accion.test.mjs` (exit 0).
3. `~/bin/carga-segura cos-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0).
4. `bash -c 'export PATH=~/.nvm/versions/node/v22.23.4/bin:$PATH && source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cos-suite -- php artisan test --compact'` (exit 0).
5. `./vendor/bin/pint --test app/Models/OnboardingStep.php app/Http/Controllers/OnboardingController.php app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php tests/Feature/OnboardingPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php` (exit 0).
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
7. `bash -c 'export PATH=~/.nvm/versions/node/v22.23.4/bin:$PATH && source .superpowers/minimax/_base/env-tests.sh && o=$(~/bin/carga-segura cos-js -- php artisan test --compact tests/Feature/OnboardingJsPreAccionTest.php 2>&1); rc=$?; printf "%s\n" "$o"; test $rc -eq 0 && ! grep -qi skipped <<<"$o"'` (exit 0: el paso JS de la suite no se saltó).
8. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- app database public tests CHANGELOG.md)"'` (exit 0).

## Fuera de alcance

- **B-2**: el reset de progreso ajeno autorizado con un permiso de lectura. Lo lleva dev-9c en `onboarding-reset-permiso`.
- Restringir `element_selector` (solo resalta). B-1, B-3 y B-4 de la auditoría.
- Marcar vistas con `data-tour-accion`: hoy ningún tour del scaffold usa pre-acciones.
- El paquete `hefesto-laravel-onboarding` (lo lleva dev-30). Push y PR.
- **Contagio, para seguimiento por entidad sin mezclar.** El mismo `onboarding.js` con `pre_action_selector` crudo está
  en los Hefesto `hefesto-portal`, `calify-fit-api`, `portafolio-backend` y `hefesto-cotizador`, y en los municipales
  `scaffold-laravel-filament-pwa`, `licencias`, `rrhh`, `web`, `control-acceso`, `ferias-api`, `inventario` y
  `discapacidad`. Este carril solo cierra el scaffold: se reporta al coordinador para abrir un carril por entidad.

## Crítica del plan (1-dic)

Copilot, ronda 7: **CRITICA: SIN_OBJECIONES**.

Copilot, ronda 6: OBJECIONES (1), corregida. El test del formulario lee el código por tokens (`PhpToken`) sin
comentarios y con los literales vaciados, así que un `->regex(...)` dentro de un helperText ya no lo satisface. Un test
nuevo del propio lector lo demuestra con un caso que solo tiene el texto y otro con la llamada real.

Copilot, ronda 5: OBJECIONES (1), corregida. Un test nuevo del `.mjs` comprueba que, con una pre-acción no permitida,
`usableSteps` decide por `element_selector`: consulta `#existe`, conserva el paso y nunca consulta el selector prohibido.
Da 6/6 en verde con el parche de referencia y 0/6 con el `onboarding.js` original.

Copilot, ronda 4: OBJECIONES, ambas atendidas.
- (1) El paso 7 de la tarea final ahora exige `rc` de Pest igual a 0, además de que no aparezca «skipped».
- (2) El test del formulario quita los comentarios con `PhpToken::tokenize` antes de buscar, así un `->regex(...)`
  comentado ya no lo satisface. La validación efectiva sigue respaldada por el modelo (lanza `\InvalidArgumentException`)
  y por el API. Una prueba Livewire queda como mejora fuera de este carril.

Copilot, ronda 3: OBJECIONES, ambas corregidas.
- (2) `git add` de los archivos nuevos antes de `commit --only`.
- (1) Se resolvió al revés de lo propuesto: anidar `pesado-8c.sh` dentro del constructor, que ya corre bajo ese candado,
  lo bloquearía. La regla ahora lo prohíbe y explica por qué.

Copilot, ronda 2: OBJECIONES.
- Corregidas:
  - (3) si falta un escáner, la tarea final queda incompleta (regla del constructor);
  - (4) el CHANGELOG de este carril dice explícitamente que el reset de progreso ajeno (B-2) sigue abierto y que lo
    lleva dev-9c. El cierre de este carril no afirma nada sobre B-2.
- Se mantienen descartadas, con evidencia:
  - (1) prueba ejecutada con Node 22.23.4:
    `/^\[data-tour-accion="[a-z0-9-]{1,64}"\]$/.test(x)` da `false` con `\n`, `\r` y `\u2028` finales, y `true` con
    el valor limpio. En ECMAScript, `$` sin `m` solo calza al final de la entrada (ECMA-262, Assertion `$`). La
    objeción confunde JS con PCRE.
  - (2) una prueba Livewire del RelationManager: el repo no tiene ese arnés montado, el modelo lanza la excepción y el API
    filtra. Queda como mejora y no bloquea el cierre del vector.

Copilot, ronda 1: OBJECIONES.
- Corregidas:
  - (2) el test de `usableSteps` (ya agregado);
  - (3) la excepción, ahora `\InvalidArgumentException` totalmente calificada;
  - (5) `bloqueo.md` si faltan los escáneres;
  - (6) los commits explícitos por tarea;
  - (7) el encabezado;
  - (8) B-2 queda como riesgo residual aparte (dev-9c, `onboarding-reset-permiso`): este carril no lo resuelve y el
    CHANGELOG no debe decir que lo cierra.
- Descartadas con evidencia:
  - (1) en JS, `$` sin la bandera `m` solo calza al final absoluto de la entrada (no hay equivalente al `$` de PCRE).
    El caso `"[data-tour-accion=\"nav\"]\n"` ya está en el test 1 y pasa en rojo y en verde con Node 22.
  - (4) la prueba del formulario con Livewire: es mejora opcional, porque el modelo y el API respaldan la validación.


- Opus de solo lectura (auditor-seguridad), antes de llegar la regla de que critica Copilot: CORREGIR. Se corrigieron:
  - (1) `usableSteps` no tenía test: dos tests nuevos en el `.mjs`, comprobados en rojo con un parche que solo tocaba
    `prepareStep` y en verde con el parche completo;
  - (2) `mkdir -p tests/js`;
  - (3) Pint sobre los tests de aceptación: el arquitecto lo corrió y pasa;
  - (5) la regla del filtro del API;
  - (6) el encabezado contradictorio;
  - (7) el contagio, en «Fuera de alcance»;
  - (8) el paso 7 de la tarea final.
  
  La objeción (4), probar el formulario con Livewire, queda como mejora opcional: el modelo respalda.
- Copilot (crítico oficial en zona sensible): ver abajo.

PLAN_LISTO
