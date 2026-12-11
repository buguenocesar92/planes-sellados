# Plan `i141-fix-stepup-mfa`: el recurso Filament emitido rechaza siempre un step-up MFA que devuelve `Response` (PR #141)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2` (PR #141), HEAD al planificar 884a65ec
(árbol limpio). **Zona sensible (autenticación/MFA)**: el defecto se copia a cada módulo importado. Origen: revisión de
otra casa, `~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md`, filas F12 (step-up MFA con `Response`) y
F13 (test débil), carril N4. Constructor: Codex en opción B (solo edita las rutas permitidas; un script determinista
corre los `verificar.sh` literales y commitea). Este plan no se versiona.

**Orden:** va QUINTO (arcop → medios → credenciales → emisores-datos → stepup → llm-privacidad → module-add), después de `i141-fix-credenciales` (mismo emisor). Revisa Opus. No chocan: credenciales cambia dos líneas sueltas de
`FilamentResourceEmitter.php` (`:245`, formulario, y `:346`, tabla; su Tarea 3) y este plan solo toca el bloque
`BLOQUE_MAQUINA` (`:21-46` y `:62`), más arriba y sin líneas en común. Los bloques «Antes» de este plan son
multilínea, de ese bloque, y valen con o sin el cambio de credenciales; no dependen de números de línea.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en `critica-codex.txt`
(veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:

- `allowed() === true` estricto (la `Response` acepta cualquier valor en su constructor): matriz con `new Response(1)`,
  `new Response('true')` y `new Response([true])`, que deniegan.
- Test sin usuario autenticado (gate permisivo, `Gate::before` que aprueba y `auth()->forgetUser()`; no `logout()`, que dispara el listener `RegistrarAcceso` y falla por falta de `activity_log`): deniega, con motivo,
  estado intacto y `guardado === false`.
- Ningún comando de `verificar.sh '<cmd>'` lleva comillas simples (se reescribieron con comillas dobles o sin comillas).
- `vendor/bin/pint --dirty --format agent` antes de cada commit; `pint --test` queda como verde.
- Referencias de línea corregidas (`CargaRealRecursoTest.php:138`; `uiPacienteGuardado()` en `CargaRealRecursoTest.php:55-75`,
  `guardado` se asigna en `:66`).

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

- `generador/Importador/Emisor/FilamentResourceEmitter.php:41-44` (dentro de `BLOQUE_MAQUINA`, `ejecutarTransicion`):
  el emisor toma el callback de `Gate::abilities()['step-up-mfa']` y lo invoca directo (no usa `Gate::allows`, porque
  el `Gate::before` de Shield aprueba a `super_admin` cualquier habilidad; ver docblock `:28-34`). El resultado se
  acepta solo con `$verificacion($usuario) === true`. Un gate de Laravel puede devolver
  `Illuminate\Auth\Access\Response` (`Response::allow()`: `vendor/laravel/framework/src/Illuminate/Auth/Access/Response.php:59`,
  `allowed()` en `:106`), y `Gate::define` guarda el callback tal cual (`Gate.php:205-206`) o, para `'Clase@metodo'`,
  uno que devuelve lo que devuelva el método. Con `Response::allow()` el emisor rechaza siempre.
- Efecto: **falla cerrado**. Es un defecto funcional (nadie con step-up legítimo vía `Response` puede transicionar
  un estado que exige MFA), no una brecha. El arreglo no puede abrir un fail-open: hay que normalizar, no relajar.
- Regla de normalización: `true` exacto → permite; instancia de `Illuminate\Auth\Access\Response` con `allowed() ===
  true` → permite; todo lo demás → deniega (`false`, `null`, `1`, `'true'`, `[true]`, `Response::deny()`,
  `denyWithStatus`, `denyAsNotFound`, `new Response(1)`, `new Response('true')`, `new Response([true])` (el constructor acepta cualquier valor y `allowed()` no tiene tipo de retorno: por truthiness serían un fail-open), un objeto cualquiera y un objeto con un método `allowed()` que no es `Response`).
  Sin `instanceof` un duck-typing por `allowed()` sería un fail-open ante un objeto ajeno: por eso se exige la clase.
  Se referencia como `\Illuminate\Auth\Access\Response` (FQCN), igual que el `\BackedEnum` del mismo bloque, para no
  tocar el bloque de `use` del recurso.
- Cómo queda el código emitido: la condición `:44` pasa a `self::stepUpCompleto($verificacion, $usuario)` y se
  agrega un método privado `stepUpCompleto()`. La línea `$verificacion = Gate::abilities()['step-up-mfa'] ?? null;`
  (`:41`) no cambia (la fija `FilamentResourceEmitterTest.php:123`, que también prohíbe `Gate::allows('step-up-mfa')`).
- F13: `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:138-146` («con el step-up completado la transición
  pasa la verificación reforzada») solo comprueba `->not->toBe('Esta transición exige…')`: pasa aunque la transición
  falle por policy o por la máquina de estados. Debe exigir `toBeNull()`, el estado persistido (`alta`) y que se guardó
  (`$registro->guardado`, de `uiPacienteGuardado()`, declarada en `CargaRealRecursoTest.php:55-75`; `guardado` se asigna en `:66`). Los casos de denegación del test `:112-122` y `:124-132`
  quedan como están.
- Quién más contiene este código emitido (grep de `verificacion($usuario)` / `true exacto` sobre todo el repo, sin
  `vendor`): solo el emisor y dos dorados, que **se regeneran** en la Tarea 2:
  - `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`
    (lo compara `FilamentResourceEmitterTest.php:12-27`).
  - `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php` y su
    `manifest.json` (hash sha256 del archivo; lo verifica `module verify`, `ModuloVeterinariaVersionadoTest.php:16-21`).
  Los dos `PacienteResource` son hoy byte a byte idénticos (comprobado con `diff`).
- `CargaRealRecursoTest` no lee ningún fixture: `uiCargarVeterinaria()` (`ayuda-emisores-ui.php:108-129`) emite con
  `PoliticaEmitter` y `FilamentResourceEmitter` en un temporal y lo carga. Por eso el test cubre el código nuevo del
  emisor sin esperar a los dorados.
- Comando real para regenerar el módulo `veterinaria` (existe: `scaffold import --desde-ir`, que no usa Python ni red):
  `SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json`
  con `T="$(mktemp -d)"`; escribe `"$T/veterinaria"`. Comprobado en una copia aparte sobre 884a65ec: la salida es
  **idéntica** (`diff -r`) al fixture versionado, así que el pipeline es determinista y regenerar solo cambia lo que
  cambia el emisor. No hay otro script de regeneración en el repo; los dorados de `emisores-ui` se copian de esa salida.
- Los avisos `file_get_contents(<worktree>/.env)` de las suites son del entorno (el worktree no tiene `.env`); no se
  crea `.env`.

### Comprobado antes de planificar (copia aparte, 4-dic)

En un worktree desechable de 884a65ec con el `vendor` copiado, con exactamente los bloques de este plan:
sin el cambio del emisor, los dos casos «permite» con `Response` (`Response::allow()` y `Response::allow()` con
mensaje) de la Tarea 2 fallan con el mensaje de MFA y los demás casos pasan (`true` y las denegaciones); con el
cambio, pasan todos. El resultado literal está en «Criterios de aceptación».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una función pura de cuatro líneas dentro del bloque emitido que
  hoy ya lleva helpers estáticos privados (`estadoDe`, `etiqueta`). Un Strategy o un objeto de valor para «resultado de
  un gate» agregaría indirección en código que se copia a cada módulo y no tiene un segundo consumidor.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`.
- No crear `.env` para silenciar los avisos de `file_get_contents(.env)`.
- Solo se editan las rutas permitidas de cada tarea. En particular no se tocan `ReglasUi.php`,
  `ModeloEloquentEmitter.php`, `MigracionPortableEmitter.php`, `TestModuloEmitter.php`, `FastApiModuleEmitter.php` ni
  `data-py/**` (los cambian otros planes), ni `schemas/**`, ni `presets/**`.
- Los tests de aceptación se copian tal cual y no se ajustan. Si un bloque «Antes» de una edición no aparece literal
  (y una sola vez) en el archivo, escribe bloqueo.md con el archivo y el bloque, y PARA. No «adaptes» el bloque.
- Los dorados solo se regeneran con el comando de la Tarea 2 (nunca a mano). Si al regenerar cambia algún archivo
  fuera de los tres declarados (`PacienteResource.php`, su `.golden` y `manifest.json`), es un defecto: escribe
  bloqueo.md con la salida de `diff -rq` y PARA.
- No relajar la regla: nada que no sea `true` o una `Response` con `allowed() === true` puede completar el step-up.

## Hooks omitidos

Ninguno.

## Tarea 1 — F13: el test del step-up completado exige `toBeNull()` y el estado persistido

**Rutas permitidas:** `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`.

**Pasos**

1. Edición 1.1 — `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`

Antes (debe aparecer literal una sola vez):

```php
it('con el step-up completado la transición pasa la verificación reforzada', function () {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn (): bool => true);

    $this->actingAs(uiUsuario(superAdmin: true));
    $motivo = PacienteResource::ejecutarTransicion(uiPacienteGuardado('hospitalizado'), 'hospitalizado', 'alta', true);

    expect($motivo)->not->toBe('Esta transición exige verificación reforzada (step-up MFA) y no se completó.');
});
```

Después:

```php
it('con el step-up completado la transición pasa la verificación reforzada y se persiste', function () {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn (): bool => true);

    $this->actingAs(uiUsuario(superAdmin: true));
    $registro = uiPacienteGuardado('hospitalizado');
    $motivo = PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true);

    expect($motivo)->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('alta')
        ->and($registro->guardado)->toBeTrue();
});
```

   Este test pasa hoy (el defecto F12 no afecta a `true`): es endurecimiento, no un rojo. Por eso esta tarea no lleva
   `--rojo`. No se ajusta después.

2. `vendor/bin/pint --dirty --format agent` (único archivo sucio: el test; no debe cambiar nada si se copió tal cual).

3. Commit:
   `git -c core.fsmonitor=false commit -m "test(importador): el step-up completado exige toBeNull, el estado persistido y el guardado, no solo que el motivo sea otro" --only -- tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`

4. Verdes, cada uno con `1` (`bash "$S/verificar.sh" i141-fix-stepup-mfa 1 '<cmd>'`):
   - `~/bin/carga-segura i141-stepup-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`
   - `vendor/bin/pint --test tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/Generador/Importador/Emisores/CargaRealRecursoTest.php "`

## Tarea 2 — F12: normalizar el resultado del gate `step-up-mfa` (`true` o `Response` que permite; todo lo demás deniega)

**Rutas permitidas:** `generador/Importador/Emisor/FilamentResourceEmitter.php`,
`tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`,
`tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`,
`tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php`,
`tests/Generador/fixtures/modulos/veterinaria/manifest.json`.

**Pasos**

1. Tests de aceptación (se copian tal cual; los dos «Antes» son líneas del archivo).

Edición 2.1 — `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php` (import)

Antes (debe aparecer literal una sola vez):

```php
use Generador\Importador\Emisor\FilamentResourceEmitter;
use Illuminate\Support\Facades\Gate;
```

Después:

```php
use Generador\Importador\Emisor\FilamentResourceEmitter;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;
```

Edición 2.2 — `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php` (casos)

Antes (debe aparecer literal una sola vez; la edición agrega los tests ANTES de esta línea):

```php
it('la transición se hace con permiso, gate y regla del modelo; sin permiso o fuera de origen se niega', function () {
```

Después:

```php
/** Lo que devuelve el callback del gate «step-up-mfa» en cada caso de la tabla. */
function uiResultadoStepUp(string $caso): mixed
{
    return match ($caso) {
        'true' => true,
        'Response::allow()' => Response::allow(),
        'Response::allow() con mensaje' => Response::allow('verificado'),
        'false' => false,
        'Response::deny()' => Response::deny('no verificado'),
        'Response::denyWithStatus(403)' => Response::denyWithStatus(403),
        'Response::denyAsNotFound()' => Response::denyAsNotFound(),
        'new Response(1)' => new Response(1),
        "new Response('true')" => new Response('true'),
        'new Response([true])' => new Response([true]),
        'null' => null,
        'entero 1' => 1,
        'texto "true"' => 'true',
        'arreglo [true]' => [true],
        'objeto sin allowed()' => new stdClass,
        'objeto con allowed() que no es Response' => new class
        {
            public function allowed(): bool
            {
                return true;
            }
        },
        default => throw new InvalidArgumentException($caso),
    };
}

it('el step-up MFA se completa con true o con una Response que permite, y la transición se persiste', function (string $caso) {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn () => uiResultadoStepUp($caso));

    $this->actingAs(uiUsuario(superAdmin: true));
    $registro = uiPacienteGuardado('hospitalizado');
    $motivo = PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true);

    expect($motivo)->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('alta')
        ->and($registro->guardado)->toBeTrue();
})->with([
    'true',
    'Response::allow()',
    'Response::allow() con mensaje',
]);

it('el step-up MFA niega todo resultado que no sea true ni una Response que permite, y no guarda nada', function (string $caso) {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn () => uiResultadoStepUp($caso));

    $this->actingAs(uiUsuario(superAdmin: true));
    $registro = uiPacienteGuardado('hospitalizado');
    $motivo = PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true);

    expect($motivo)->toBe('Esta transición exige verificación reforzada (step-up MFA) y no se completó.')
        ->and($registro->getAttribute('estado'))->toBe('hospitalizado')
        ->and($registro->guardado)->toBeFalse();
})->with([
    'false',
    'Response::deny()',
    'Response::denyWithStatus(403)',
    'Response::denyAsNotFound()',
    'new Response(1)',
    "new Response('true')",
    'new Response([true])',
    'null',
    'entero 1',
    'texto "true"',
    'arreglo [true]',
    'objeto sin allowed()',
    'objeto con allowed() que no es Response',
]);

it('sin usuario autenticado el step-up MFA se niega aunque el gate permita y un Gate::before apruebe todo', function () {
    uiCargarVeterinaria();
    Gate::before(fn (?object $usuario = null) => true); // como Shield, pero admite invitados: la policy no frena
    Gate::define('step-up-mfa', fn () => true); // un gate permisivo no basta sin usuario

    auth()->forgetUser(); // sin evento Logout: ese listener escribe en activity_log, que el test no tiene
    $registro = uiPacienteGuardado('hospitalizado');
    $motivo = PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true);

    expect(auth()->user())->toBeNull()
        ->and($motivo)->toBe('Esta transición exige verificación reforzada (step-up MFA) y no se completó.')
        ->and($registro->getAttribute('estado'))->toBe('hospitalizado')
        ->and($registro->guardado)->toBeFalse();
});

it('una transición sin step-up MFA no consulta el gate y sigue funcionando', function () {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn () => throw new LogicException('no debe invocarse'));

    $this->actingAs(uiUsuario(superAdmin: true));
    $registro = uiPacienteGuardado('activo');

    expect(PacienteResource::ejecutarTransicion($registro, 'activo', 'hospitalizado', false))->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('hospitalizado')
        ->and($registro->guardado)->toBeTrue();
});

it('la transición se hace con permiso, gate y regla del modelo; sin permiso o fuera de origen se niega', function () {
```

   Los tests no se ajustan después. Si alguno no puede pasar con el código del paso 3, escribir `bloqueo.md` y PARAR.

2. Rojo (tests agregados, emisor sin tocar):
   `bash "$S/verificar.sh" i141-fix-stepup-mfa 2 --rojo '~/bin/carga-segura i141-stepup-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CargaRealRecursoTest.php'`
   → sale 1: fallan exactamente los dos casos «permite» con `Response` (`Response::allow()` y `Response::allow() con
   mensaje`), con el mensaje «Esta transición exige verificación reforzada…»; pasan `true`, las trece denegaciones, el
   caso sin MFA y el caso sin usuario.

3. Editar `generador/Importador/Emisor/FilamentResourceEmitter.php` (tres ediciones dentro de `BLOQUE_MAQUINA`; la
   sangría del literal es la del archivo, copiarla tal cual).

Edición 2.3 — `generador/Importador/Emisor/FilamentResourceEmitter.php` (docblock)

Antes (debe aparecer literal una sola vez):

```php
             * cualquier habilidad, definida o no. Sin gate, sin usuario o con un resultado que no
             * sea true exacto, se niega (falla cerrada).
```

Después:

```php
             * cualquier habilidad, definida o no. Sin gate, sin usuario o con un resultado que no
             * sea true ni una Response que permita (allowed() === true), se niega (falla cerrada).
```

Edición 2.4 — `generador/Importador/Emisor/FilamentResourceEmitter.php` (condición)

Antes (debe aparecer literal una sola vez):

```php
                if ($exigeMfa && ! (is_callable($verificacion) && $usuario !== null && $verificacion($usuario) === true)) {
```

Después:

```php
                if ($exigeMfa && ! self::stepUpCompleto($verificacion, $usuario)) {
```

Edición 2.5 — `generador/Importador/Emisor/FilamentResourceEmitter.php` (método nuevo, antes de `accionDeTransicion`)

Antes (debe aparecer literal una sola vez):

```php
            private static function accionDeTransicion(string $desde, string $hacia, bool $exigeMfa): Action
```

Después:

```php
            /**
             * Normaliza el resultado del callback del gate «step-up-mfa»: solo `true` o una Response
             * que permite (`Response::allow()`) cuentan como step-up completado. Todo lo demás (false,
             * null, un número, un texto, un arreglo, otro objeto, una Response que niega) deniega.
             */
            private static function stepUpCompleto(mixed $verificacion, mixed $usuario): bool
            {
                if (! is_callable($verificacion) || $usuario === null) {
                    return false;
                }

                $resultado = $verificacion($usuario);

                return $resultado === true
                    || ($resultado instanceof \Illuminate\Auth\Access\Response && $resultado->allowed() === true);
            }

            private static function accionDeTransicion(string $desde, string $hacia, bool $exigeMfa): Action
```

4. `vendor/bin/pint --dirty --format agent` ANTES de regenerar: los únicos archivos sucios son el emisor y el test, así
   pint no toca los fixtures (que son salida del emisor y `module verify` compara por hash; nunca se formatean).

5. Regenerar los dorados con el comando real (no a mano). Es un solo comando; no cambia nada más que lo que cambia el
   emisor:

```bash
T="$(mktemp -d)" && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && R=app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php && cp "$T/veterinaria/$R" "tests/Generador/fixtures/emisores-ui/veterinaria/$R.golden" && cp "$T/veterinaria/$R" "tests/Generador/fixtures/modulos/veterinaria/$R" && cp "$T/veterinaria/manifest.json" tests/Generador/fixtures/modulos/veterinaria/manifest.json && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria && echo "T=$T"
```

   El `diff -r` final debe salir 0 (el fixture quedó idéntico a lo emitido). Antes de commitear, comprobar que el
   árbol de trabajo cambió exactamente en estos cinco archivos:
   `test "$(git diff --name-only | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`
   y que en el `manifest.json` cambia una sola línea (el hash de `PacienteResource.php`):
   `test "$(git diff --numstat -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "1 1"`
   Si algo no se cumple, `bloqueo.md` con la salida y PARAR.

6. Commit:
   `git -c core.fsmonitor=false commit -m "fix(importador): el step-up MFA del recurso Filament acepta una Response que permite además de true, y niega todo lo demás" --only -- generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php tests/Generador/fixtures/modulos/veterinaria/manifest.json`

7. Verdes con `2` y después con `final`, en este orden (`bash "$S/verificar.sh" i141-fix-stepup-mfa 2 '<cmd>'`):
   - `~/bin/carga-segura i141-stepup-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`
   - `~/bin/carga-segura i141-stepup-pest-emisores -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php`
   - `~/bin/carga-segura i141-stepup-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `vendor/bin/pint --test generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`
   - `test "$(git diff --name-only HEAD~2 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`
   - `! git diff HEAD~2 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`
   - `! git diff HEAD~1 HEAD -- generador/Importador/Emisor/FilamentResourceEmitter.php | grep -E "^\+.*Gate::allows"`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

   Se registran con `final` solo estos cuatro: el diff de nombres contra `HEAD~2`, el grep de `phpstan-ignore`, `red-team-fuzzer .`
   y `universal-pattern-detector --with-semgrep .`; el resto, con `2`. Nota: `tests/Generador/ModulosPortablesTest.php` no entra en la
   lista porque exige una base real (MariaDB/Postgres) y sale 1 con solo avisos en un worktree sin `.env`.

## Criterios de aceptación

- Dos commits nuevos sobre el HEAD de partida (más solo commits de `.superpowers/`, si los hay): el de la Tarea 1 con
  1 archivo y el de la Tarea 2 con los 5 declarados. `schemas/**`, `data-py/**`, `.github/**`, `presets/**` y los
  demás emisores no cambian.
- El código emitido: `ejecutarTransicion` llama a `self::stepUpCompleto($verificacion, $usuario)`; el método devuelve
  `true` solo para `true` exacto o `instanceof \Illuminate\Auth\Access\Response` con `allowed() === true`. Los dos dorados y el
  manifiesto del fixture `veterinaria` coinciden con lo que emite el comando de regeneración (`diff -r` = 0) y
  `module verify veterinaria` sale 0.
- Rojo previo (probado en la copia aparte): 2 fallos de los 18 casos nuevos de la Tarea 2 (los dos que permiten vía
  `Response`); verde posterior: todos.
- `verificacion.txt` tiene el `--rojo` de la Tarea 2, los verdes de la Tarea 1 con `1` y los de la Tarea 2 con `2` y
  con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

`gh pr checks 141` con su código de salida, `headRefOid` igual al HEAD local, y estos 9 jobs comprobados por nombre,
todos en bucket `pass` (un `cancelled` o `skipping` no cuenta como verde): "Pint + Pest", "Tests, tipos y seguridad
del motor de datos", "Secretos (gitleaks)", "Proyecto generado (mariadb, stan + test)", "Proyecto generado (postgres,
stan + test)", "Proyecto generado con los tres flags, de punta a punta", "Paridad Rust/Wasm, Python y PHP", "Política
de workflows", "Trivy (vulnerabilidades)".

## Fuera de alcance

- Cambiar qué gate usa el emisor (`Gate::abilities()['step-up-mfa']` frente a `Gate::allows`): se mantiene a propósito
  por el `Gate::before` de Shield; lo fija `FilamentResourceEmitterTest.php:123-124`.
- Capturar excepciones del callback (`Response::authorize()`, un callback que lanza): una excepción corta la
  transición antes de guardar, o sea que falla cerrado; no se cambia.
- Que el test emitido por `TestModuloEmitter` (`:513-529`) pruebe un gate que devuelve `Response`: es otro archivo y
  otro carril; el comportamiento queda cubierto por `CargaRealRecursoTest`.
- Los demás hallazgos del emisor de UI (`ReglasUi`, credenciales en Filament, palabras reservadas): otros planes.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, final remoto y merge de #141: los hace el arquitecto.

PLAN_LISTO
