# Plan cierres-endurecimiento: hallazgos del barrido de seguridad de release/2026-11-27 (statemachine y MCP)

Base: `origin/develop` 5d5e82b. Reportes: `~/Dev/reports/personal/cierres-aceleracion/barrido-seguridad/{3,4,6}-*.md`.
Los hallazgos del motor declarativo (data-py, Declarativo PHP, astro-ui) los corrige otra sesión: NO tocarlos.

## Diagnóstico
- `packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:53` valida el guard con
  `stateMachinePayload()` de la instancia en memoria ANTES de abrir la transacción (`:63`), y el UPDATE (`:64-66`) solo
  filtra por estado. Si otro escritor dejó `stock=0` en la base, `publicar` (guard `stock > 0`) se aplica igual. El
  docblock (`:37-44`) y `packages/hefesto-php/README.md` lo llaman «atómico». Reproducido con sqlite.
- `packages/hefesto-php/src/StateMachine/StateTransitioned.php:15-22`: el evento no dice qué registro cambió
  (sin clase ni clave del modelo): un listener de auditoría no puede responder «qué registro».
- `packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php:56,90-103`: las acciones no consultan
  ninguna policy del registro; `TransitionValidator.php:30` trata `allowedRoles` vacío como «cualquier rol» y el README
  no lo dice.
- `tools/mcp-hefesto-context/lib/catalog.mjs` (lecturas en ~:7,10,19,22,40,43,50-56) usa `existsSync`/`readFileSync`
  que SIGUEN enlaces simbólicos: un `packages/x/composer.json` symlink a un JSON fuera del repo lleva sus campos al
  contexto del LLM. `lib/fs-util.mjs:10` promete «No sigue enlaces simbólicos». `lib/statemachine-check.mjs:32` importa
  JS del repo en el proceso del servidor y su descripción no lo advierte (sí lo hace `diagnostics`).
- Profundidad: serde_json 1.0.154 (sin `unbounded_depth`) rechaza al entrar al contenedor número 128, o sea acepta
  como máximo 127 contenedores anidados (`core-rs/crates/hefesto-statemachine/src/lib.rs:44-53`); JS
  (`schemas/typespec/statemachine/src/machine.js:16`, `MAX_DEPTH = 128`) y PHP (`Machine.php:20,60`) aceptan uno más.
  Se alinea el contrato a «127 contenedores anidados como máximo» (lo que impone serde) en los tres runtimes.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: son correcciones locales (releer bajo bloqueo, un helper de
  lectura acotada, un parámetro opcional). Ningún patrón reduce complejidad aquí.

## Tarea 1 — El guard se valida contra la fila bloqueada
En `HasDeclarativeStateMachine::transition()`, dentro de la transacción: releer la fila con
`$this->setKeysForSaveQuery($this->newModelQuery())->lockForUpdate()->first()`; si no existe → `TransitionDenied`
(`InvalidFrom`). Construir el payload desde esa fila fresca (mismo `stateMachinePayload()` aplicado a ella) con los
atributos sucios del llamador (`$this->getDirty()`, sin el campo de estado) superpuestos, y el `from` desde la fila
fresca. Validar ahí; si falla, lanzar `TransitionDenied($result)` dentro de la transacción. Conservar el UPDATE
condicionado y la restauración del atributo en el `catch`. El evento usa el resultado validado dentro. Actualizar el
docblock y el README del paquete: qué es atómico (estado + guard releídos bajo `lockForUpdate`).
Tests nuevos en `packages/hefesto-php/tests/StateMachine/HasDeclarativeStateMachineTest.php` (rojo primero), usando
los helpers/fixtures existentes del archivo (`RemateDePrueba`, la máquina de prueba y el contexto con rol válido):
```php
it('el guard se reevalúa contra la fila de la base, no contra la instancia en memoria', function () {
    // remate en borrador con el campo del guard de "publicar" cumpliéndose (p. ej. stock 5)
    // otro escritor deja el campo incumpliendo el guard: RemateDePrueba::query()->whereKey($id)->update([...]);
    // expect(fn () => $remate->transition('publicar', $contextoValido))->toThrow(TransitionDenied::class);
    // la fila sigue en el estado de origen y no se despachó StateTransitioned
});
it('los cambios sin guardar del llamador sí cuentan para el guard', function () {
    // el llamador fija en memoria un valor que cumple el guard (la base no) y transiciona: se aplica y se guarda
});
```
Adapta nombres de campo/acción a la fixture real (la que ya usa el test de carrera de estado, ~:202). Los tests
existentes siguen verdes.
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 1 --rojo 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine/HasDeclarativeStateMachineTest.php'`
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 1 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress && vendor/bin/pint --test'`
(Antes, una vez: `cd packages/hefesto-php && composer install --no-interaction --no-progress --prefer-dist -q`.)
Commit: `git commit --only -m "fix(statemachine): el guard se valida contra la fila bloqueada, no contra la instancia en memoria" -- <rutas tocadas>`

## Tarea 2 — StateTransitioned identifica el registro
Agregar al final del constructor `public ?string $modelType = null, public int|string|null $modelKey = null`
(opcionales: no rompen a quien lo construya). El trait los llena con `static::class` (o `$this->getMorphClass()`) y
`$this->getKey()`. Sin valores de atributos ni datos personales. README: una línea.
Test (rojo primero) en `HasDeclarativeStateMachineTest.php`: tras una transición válida, el evento capturado trae
`modelType === RemateDePrueba::class` (o su morph class) y `modelKey === $remate->getKey()`.
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 2 --rojo 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine/HasDeclarativeStateMachineTest.php'`
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 2 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress && vendor/bin/pint --test'`
Commit: `fix(statemachine): StateTransitioned lleva la clase y la clave del registro para auditoría`

## Tarea 3 — Acciones Filament con autorización opcional por registro
`StateMachineActions::for(string $modelClass, Closure $contextResolver, ?Closure $authorize = null)`: si viene,
`$authorize(Model $record, string $transition): bool` se encadena a cada acción (`->authorize(...)` de Filament 5, o
dentro de `visible` + recomprobación en `run()` antes de transicionar: la acción NO se ejecuta si devuelve false,
aunque se llame directo). Sin `$authorize`, comportamiento actual. README del paquete: documentar que
`allowedRoles` vacío significa «cualquier rol» y que el rol es global (para limitar por registro, pasar `$authorize`).
Usa `context7` o el vendor instalado de Filament para la API real de `authorize` en `Filament\Actions\Action`.
Tests (rojo primero) en `tests/StateMachine/Filament/StateMachineActionsTest.php`, con el arnés existente
(`AccionesTestCase`/`AnfitrionDeAcciones`): (a) con `$authorize` que devuelve false, llamar la acción deja el estado
intacto y no despacha `StateTransitioned`; (b) con `$authorize` true transiciona; (c) sin `$authorize`, los tests
existentes siguen verdes.
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 3 --rojo 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine/Filament'`
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 3 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress && vendor/bin/pint --test'`
Commit: `feat(statemachine): StateMachineActions acepta una autorización por registro`

## Tarea 4 — El MCP no sigue enlaces simbólicos al leer
En `tools/mcp-hefesto-context/lib/fs-util.mjs`, exportar `readInsideRoot(root, abs)` (y una variante `existsInsideRoot`)
que devuelve el contenido solo si `lstatSync(abs).isFile()` (no symlink) y `realpathSync(abs)` empieza por
`realpathSync(root) + sep`; si no, `null`. `catalog.mjs` y `readJson` usan SOLO ese helper para leer y comprobar
existencia (composer.json, Cargo.toml, preset.json, Aplicacion.php y clases de comando). Un directorio symlink dentro
de `packages/` tampoco se recorre. En `statemachine-check.mjs`, la descripción de la herramienta advierte, igual que
`diagnostics`, que ejecuta código del repo.
Tests (rojo primero) en `test/catalog.test.mjs` y `test/fs-util.test.mjs`:
```js
test('catalog no sigue symlinks de archivo fuera de la raíz', () => {
  const base = mkdtempSync(join(tmpdir(), 'cat-sym-'));
  mkdirSync(join(base, 'root/packages/x'), { recursive: true });
  writeFileSync(join(base, 'fuera.json'), '{"name":"SECRETO-FUERA"}');
  symlinkSync(join(base, 'fuera.json'), join(base, 'root/packages/x/composer.json'));
  assert.ok(!JSON.stringify(catalog(join(base, 'root'))).includes('SECRETO-FUERA'));
});
test('readInsideRoot rechaza symlink y ruta fuera de la raíz, y lee un archivo normal', () => { /* tres casos */ });
test('la descripción de hefesto_statemachine_check advierte que ejecuta código del repo', () => { /* lee la definición */ });
```
Adapta la firma de `catalog(...)` a la real.
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 4 --rojo 'cd tools/mcp-hefesto-context && node --test test/'`
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 4 'cd tools/mcp-hefesto-context && node --test test/'`
Commit: `fix(mcp): catalog no sigue enlaces simbólicos fuera del repo`

## Tarea 5 — Profundidad máxima alineada en Rust, JS y PHP (127 contenedores)
Contrato: un documento con N contenedores (objeto/arreglo) anidados, contando la raíz, es válido si N ≤ 127 e
`invalid-shape`/`invalid_input` si N ≥ 128, en los tres runtimes, para la máquina y para payload/contexto donde cada
runtime ya aplica el límite. Cambiar `MAX_DEPTH` en `machine.js` y en `Machine.php` (y su `json_decode`/`json_encode`;
comprueba empíricamente cómo cuenta PHP la profundidad: el test manda) y actualizar la Enmienda 1 de
`docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md` (128 → 127, con el porqué: límite de serde_json).
Rust no cambia salvo comentario/test.
Tests (rojo primero; generan el anidamiento en código, sin fixtures gigantes), uno por runtime:
- Rust (`core-rs/crates/hefesto-statemachine/tests/`): en el payload de `validate_transition` (donde Rust ya aplica
  el límite), 127 contenedores → no es `InvalidInput` por profundidad; 128 → `InvalidInput`.
- JS (`schemas/typespec/test/machine.test.js`): `validateMachine` con 127 contenedores no da `invalid-shape` por
  profundidad; con 128 sí.
- PHP (`tests/StateMachine/MachineTest.php`): `Machine::fromJson` (o el punto de entrada real) con 127 no lanza por
  profundidad; con 128 lanza el error de forma.
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 5 --rojo 'cd schemas/typespec && npm run --silent test:statemachine && cd ../../packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine/MachineTest.php'`
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento 5 'cd core-rs && cargo test -p hefesto-statemachine --all-features && cargo clippy -p hefesto-statemachine --all-features -- -D warnings && cd ../schemas/typespec && npm run --silent test:statemachine && cd ../../packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never tests/StateMachine && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress'`
(Si `schemas/typespec` no tiene `node_modules`, `npm ci` antes, una vez.)
Commit: `fix(statemachine): profundidad máxima de 127 contenedores igual en Rust, JS y PHP`

## Verificación final
(Antes, una vez en la raíz: `composer install --no-interaction --no-scripts -q`, para `./vendor/bin/pest`.)
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierres-endurecimiento final 'cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest --colors=never && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress && vendor/bin/pint --test && cd ../../tools/mcp-hefesto-context && node --test test/ && cd ../../core-rs && cargo test --workspace --all-features && cd .. && ./vendor/bin/pest --colors=never tests/Generador && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance
- `data-py/`, `packages/hefesto-php/src/Declarativo/`, `packages/hefesto-astro-ui/`, `.github/workflows/` (otra sesión).
- `hefesto-cotizador` (otro repo).
- Cambiar quién arma roles/MFA del contexto, o el comportamiento por defecto de `allowedRoles` vacío.
- `composer.json`/`composer.lock` raíz.

PLAN_LISTO
