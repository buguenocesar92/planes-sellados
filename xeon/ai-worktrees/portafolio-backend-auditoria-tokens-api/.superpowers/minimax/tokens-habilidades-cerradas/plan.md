# Plan: los tokens de la Headless API solo admiten habilidades de una lista cerrada (B1, segunda ronda)

- Repo `portafolio-backend`, rama `fix/auditoria-tokens-api`. Base: 66ce637 (B1 aprobado en su segunda ronda,
  `auditoria-tokens-api-r2`). Mismo contrato que `hefesto-scaffold` (rama `fix/tokens-headless-permiso-propio`):
  lista cerrada `read:ssg` y `write:cms`, sin `*`, validada en `HeadlessApiToken::issue`.
- Las pruebas y PHPStan corren con `.superpowers/minimax/auditoria-tokens-api/correr.sh` (no editarlo): levanta un
  contenedor desechable con ESTE worktree montado en /app, así que prueba los cambios del worktree. (La alternativa
  `docker compose exec app` no sirve porque esa app monta el checkout principal.) Ruta de `verificar.sh`:
  `~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.

## Diagnóstico

- `app/Models/HeadlessApiToken.php:70-94`: `issue()` guarda cualquier arreglo de habilidades tal como llega
  (`:85`, `array_values(array_unique($abilities))`). No hay lista: `['*']` o `['admin:all']` se persisten.
- `app/Models/HeadlessApiToken.php:140-146`: `allowsAbility()` concede todo a un token con `'*'`. Emitir `'*'` es emitir
  acceso total.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:31-47`: las opciones del
  `CheckboxList` son `read:ssg` y `write:cms`, pero el valor que llega del cliente solo pasa por `array_filter`
  (`:45-47`); la lista de la vista no es una validación del servidor.
- `app/Console/Commands/ManageHeadlessTokenCommand.php:46-59`: `--scopes` se parte por comas y va directo a `issue()`.
  Hoy `--scopes='*'` emite acceso total desde la consola.
- Llamadores de `issue(` en pruebas (`tests/Feature/Headless*Test.php`, `ObservabilidadTest.php`): todos usan
  `read:ssg` y/o `write:cms`; ninguno emite `'*'`.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es una constante con la lista y una comprobación al inicio de `issue()`. Un objeto de
valor por habilidad o una Specification serían indirección para dos cadenas.

## Tarea 1 — Lista cerrada en el modelo, usada por la pantalla y la consola

Archivos: `app/Models/HeadlessApiToken.php`, `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`,
`app/Console/Commands/ManageHeadlessTokenCommand.php`, `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php` (crear tal cual).

Reglas:
1. `HeadlessApiToken::HABILIDADES` es una constante pública `list<string>` con exactamente `['read:ssg', 'write:cms']`.
2. `issue()` valida ANTES de generar el secreto y de tocar la base: la lista sin duplicados no puede quedar vacía
   (`InvalidArgumentException('Un token necesita al menos una habilidad.')`) y cada elemento debe ser una cadena de
   `HABILIDADES` (`InvalidArgumentException('Habilidad no permitida: <valor>')`, con el primer valor inválido). El valor
   por omisión del parámetro sigue siendo `['read:ssg']`. Un elemento que no sea cadena da
   `InvalidArgumentException('Habilidad no permitida: (no es texto)')`. La excepción es la global: `use
   InvalidArgumentException;` en cada archivo que la lance o la capture (modelo, página, comando), y los `catch` envuelven
   solo la llamada a `issue()`.
3. La pantalla: las opciones del `CheckboxList` se arman a partir de `HABILIDADES` (las etiquetas actuales se conservan
   en un mapa local habilidad → etiqueta); si `issue()` lanza `InvalidArgumentException`, la acción muestra una
   notificación de peligro con el mensaje y no emite nada (no deja pasar la excepción como error 500).
4. La consola: si `issue()` lanza `InvalidArgumentException`, el comando escribe el mensaje (con `--json`, un objeto
   `{"status":"error","message":"…"}`) y devuelve `self::FAILURE`. Nunca imprime un token.
5. `allowsAbility()` (`:140-146`) NO se toca: un token antiguo con `'*'` que exista en una base desplegada sigue funcionando hasta que
   se revoque (ver «Fuera de alcance»).

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

beforeEach(function () {
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
});

function administradorDeHabilidades(): User
{
    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
    $usuario->assignRole('administrator');

    return $usuario;
}

it('emite con habilidades de la lista', function () {
    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];

    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('rechaza el comodín total', function () {
    HeadlessApiToken::issue('x', ['*']);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('rechaza una habilidad inventada', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');

it('rechaza la lista vacía', function () {
    HeadlessApiToken::issue('x', []);
})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');

it('no deja fila si rechaza', function () {
    $lanzo = false;
    try {
        HeadlessApiToken::issue('x', ['*']);
    } catch (InvalidArgumentException) {
        $lanzo = true;
    }

    expect($lanzo)->toBeTrue()
        ->and(HeadlessApiToken::query()->count())->toBe(0);
});

it('rechaza un elemento que no es texto', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 5]);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');

it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
});

it('la consola no emite acceso total', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
        ->expectsOutputToContain('Habilidad no permitida: *')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la consola sigue emitiendo con habilidades válidas', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
        ->assertSuccessful();

    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('la consola con --json devuelve un error estructurado y ningún token', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
        ->doesntExpectOutputToContain('plain_text_token')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la pantalla no emite el comodín ni responde con error 500', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    session(['auth.two_factor_verified' => true]);
    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));

    Livewire\Livewire::test(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la pantalla sigue emitiendo con habilidades de la lista', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    session(['auth.two_factor_verified' => true]);
    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));

    Livewire\Livewire::test(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
        ->assertHasNoErrors();

    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
});
```

Si `Livewire::test(...)->callAction(...)` lanza una excepción no manejada, la prueba falla: eso es el «sin 500». Si el
`CheckboxList` rechaza `*` por validación antes de llegar a `issue()`, la prueba igual pasa (no hay fila); está bien.

Verificación (rojo antes del código, verde después):
```
bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
```
Esperado: salida 0, todas las pruebas del archivo en verde.

Commit (`git commit --only -- <rutas>`, español, sin atribución a IA):
`fix(seguridad): los tokens de la Headless API solo admiten habilidades de una lista cerrada`

## Verificación final

Desde el worktree, una a la vez, con `verificar.sh tokens-habilidades-cerradas final '<comando>'`:
```
~/bin/carga-segura pb-tokens-pest -- bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/ObservabilidadTest.php
~/bin/carga-segura pb-tokens-stan -- bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/phpstan analyse --memory-limit=2G --no-progress
bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pint --test app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git status --porcelain; test -z "$(git status --porcelain)"
```
Todas con salida 0. Sin variables `CARGA_*`.


## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- No usar `docker` (ni `docker inspect`, `exec`, `ps`, `logs`) ni inspeccionar contenedores o procesos ajenos, salvo
  el motor de pruebas fijado en este plan tal cual está escrito.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Una corrida interrumpida se repite, no se arregla.
- No cambiar el motor de pruebas. Si algo lo exige, escribir `bloqueo.md` con el error literal y detenerse.
- Lo pesado solo por `~/bin/carga-segura`; prohibido `nice`, `ionice`, variables `CARGA_*` o correr suites/PHPStan
  directo. Si la cola tarda, se espera.
- No cambiar los comandos del plan. Si uno no puede pasar tal cual: `.superpowers/minimax/tokens-habilidades-cerradas/bloqueo.md`.
- Desde la ronda 2 el comando exige `--actor`: los tests de consola de este plan ya lo pasan.

## Ajuste tras bloqueo-1 (1-dic)

El constructor se detuvo con `bloqueo.md` (renombrado `bloqueo-1.md`): en la prueba «la consola con --json…» dos
`expectsOutputToContain` sobre la MISMA línea JSON no pueden cumplirse a la vez (Pest consume la línea con la primera
expectativa). Defecto del plan: la prueba ahora exige una sola subcadena con estado y mensaje. El código no cambia por
esto. Además: crear `.superpowers/minimax/tokens-habilidades-cerradas/reporte.md` con la consulta SQL de solo lectura
que lista tokens activos con `'*'` en `abilities` (sin ejecutarla).

## Crítica del plan

Zona sensible: criticado por Copilot (cuenta personal, 1-dic-2026). Incorporadas 1 (`allowsAbility`, no `can`), 2
(excepción global y elemento no texto), 3 (prueba de rechazo que exige la excepción; pruebas Livewire de la pantalla en
vez de buscar texto en la fuente), 4 (error JSON de la consola), 5 (aclarado: `correr.sh` monta este worktree) y 6
(tokens `'*'` antiguos: ver Fuera de alcance; el informe lo deja como condición previa al despliegue). Descartada 7: los
escáneres son los estáticos obligatorios del flujo, corren sobre el repo local y el worktree no tiene `.env`. DeepSeek
sin saldo: se sella con `ARQ_CRITICA_PLAN=0`.

## Fuera de alcance

- Tokens ya emitidos con `'*'` en una base desplegada: `allowsAbility()` los sigue honrando. Antes de desplegar, César
  decide si se revocan (consulta de solo lectura en `reporte.md`). Detectarlos y revocarlos es una
  operación sobre datos de producción que decide César (consulta de solo lectura sugerida en `reporte.md`, sin ejecutarla).
- Caducidad obligatoria y `allowed_ips` por defecto.
- Policy para el recurso, columna de dueño, propagación a otros repos.
- No tocar `.env`, `.githooks/`, `phpunit.xml`, `tests/Pest.php`, `correr.sh` ni pruebas existentes. No push ni merge.

PLAN_LISTO
