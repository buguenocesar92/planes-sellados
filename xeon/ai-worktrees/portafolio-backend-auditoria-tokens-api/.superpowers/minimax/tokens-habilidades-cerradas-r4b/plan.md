# Plan (r4): la lista cerrada de habilidades se impone al guardar, y el comodín deja de autorizar

> **r4b, re-verificación (4-dic, arquitecto).** Mismo plan que `tokens-habilidades-cerradas-r4`, ya construido en
> `c0f7bf4..031fe21` (Codex en las Tareas 1–2, sonnet de relevo en la 3; ver `../tokens-habilidades-cerradas-r4/reporte.md`).
> En r4, el comando `tok4-unit` original no podía dar 0 (`phpunit.xml:5` con `colors="true"`: los códigos ANSI separan
> `Tests:` de `4 passed`) y quedó con exit 1 en un `verificacion.txt` que es de solo anexar; la compuerta exige que el
> último resultado de cada comando sea 0, y ese comando ya no existe en el plan. Por eso se abre r4b, con evidencia
> nueva. **No hay código nuevo:** el arquitecto registra con `verificar.sh` los comandos literales de las Tareas 1–3 y
> el final sobre el árbol ya construido. Los rojos de r4 (`tok4-unit-rojo` y los de las pruebas) quedan en la evidencia
> de r4. La revisión de r4b mira el diff `aca9f6a..031fe21`.
>
> **Enmienda r4b-1 (revisión 1 de Gemini).** En la Tarea 2, la aserción de la prueba de pantalla era
> `assertHasActionErrors(['abilities'])`, que falla en Filament 5: la `CheckboxList` registra la regla `in:` sobre
> `abilities.*` (`vendor/filament/forms/src/Components/CheckboxList.php:545-548`), así que el error queda en
> `abilities.0`. Pasa a `assertHasActionErrors(['abilities.0'])`. Único cambio de código de esta ronda: esa línea en
> `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:97`, con un commit
> `test(seguridad): la prueba de pantalla espera el error de la regla in en abilities.0`. Después se vuelven a
> registrar, literales, las verificaciones de la Tarea 2 y las del final.

Repo `portafolio-backend` (Hefesto). Worktree `~/ai-worktrees/portafolio-backend-auditoria-tokens-api`, rama
`fix/auditoria-tokens-api-r3`, sobre `aca9f6a`. **Zona sensible (tokens de la Headless API): construye Codex (`codex exec -s workspace-write`; sonnet solo si Codex no tiene cuota,
declarado en el informe), nunca MiniMax** (decisión de César del 3-dic; constructor Codex por orden de César del 3-dic, vía coordinador).

## Diagnóstico (por qué r4)

La r3 (`fa88ded` + `aca9f6a`) obliga a que `HeadlessApiToken::issue()` solo acepte `HABILIDADES = ['read:ssg',
'write:cms']`. Codex la revisó en solo lectura como tercera casa (`tokens-habilidades-cerradas-r3/revision-codex-tercera-casa.md`)
y pidió CAMBIOS. El arquitecto comprobó cada hallazgo en el código:

1. **Real (defensa en profundidad).** `app/Models/HeadlessApiToken.php:41-50`: `abilities` está en `$fillable` y nada
   valida al guardar. `create()`, `fill()->save()`, `update()` y `forceFill()->save()` persisten `['*']` sin pasar por
   `issue()`. Hoy no es explotable desde la API genérica: `config/headless.php:39-45` excluye `headless-api-tokens`, y
   `AutoFilamentApiController` (`app/Http/Controllers/Api/V1/AutoFilamentApiController.php:213,249`) solo escribe en
   recursos permitidos. Pero cualquier código futuro que use el modelo esquiva la lista.
2. **Real.** `app/Filament/Resources/HeadlessApiTokenResource.php:67-73`: el formulario del recurso ofrece `'*'`.
   Hoy no tiene página de creación ni de edición, pero es una configuración insegura que queda a un `getPages()` de
   publicarse.
3. **Real.** `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php` (acción `issueToken`,
   `array_filter($data['abilities'], 'is_string')`): descarta en silencio lo que no es texto antes de validar, en vez
   de dejar que `issue()` rechace la entrada.
4. **Real.** `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:90-99`: la prueba de pantalla con
   `'*'` pasa sin ejercitar el `catch`, porque la `CheckboxList` ya rechaza un valor fuera de sus opciones. Afirma
   «no hay fila», pero no de dónde viene el rechazo.
5. **Real, resuelto en la Tarea 3.** `allowsAbility()` (`:167-173`) sigue aceptando `'*'` en tokens ya emitidos.
   El coordinador decidió el 3-dic que el comodín deja de autorizar y que esos tokens se revocan (sin convertirlos).

## Datos de cliente: no

Solo código y pruebas del portafolio propio de César; ningún dato de clientes ni de Graneros.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es mover una validación existente a un método reutilizable y llamarla desde un evento
del modelo.

## Tarea 1 — La lista cerrada se cumple en cualquier guardado

### Prueba (se escribe primero, tal cual), archivo nuevo `tests/Feature/Seguridad/HabilidadesCerradasAlGuardarTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

function filaDeTokenCruda(array $habilidades): int
{
    return (int) DB::table('headless_api_tokens')->insertGetId([
        'name' => 'heredado',
        'token_prefix' => 'hfs_abcd',
        'token_hash' => hash('sha256', 'hfs_abcd_'.str_repeat('x', 40)),
        'abilities' => json_encode($habilidades),
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

function atributosDeToken(array $habilidades): array
{
    return [
        'name' => 'directo',
        'token_prefix' => 'hfs_wxyz',
        'token_hash' => hash('sha256', 'hfs_wxyz_'.str_repeat('y', 40)),
        'abilities' => $habilidades,
    ];
}

it('create() no guarda el comodín', function () {
    HeadlessApiToken::query()->create(atributosDeToken(['*']));
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('fill() y save() no guardan una habilidad inventada', function () {
    (new HeadlessApiToken)->fill(atributosDeToken(['read:ssg', 'admin:all']))->save();
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');

it('forceFill() tampoco esquiva la lista', function () {
    (new HeadlessApiToken)->forceFill(atributosDeToken(['*']))->save();
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('create() exige al menos una habilidad', function () {
    HeadlessApiToken::query()->create(atributosDeToken([]));
})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');

it('create() rechaza un elemento que no es texto', function () {
    HeadlessApiToken::query()->create(atributosDeToken(['read:ssg', 5]));
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');

it('update() no convierte un token válido en comodín', function () {
    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];

    $lanzo = false;
    try {
        $token->update(['abilities' => ['*']]);
    } catch (InvalidArgumentException) {
        $lanzo = true;
    }

    expect($lanzo)->toBeTrue()
        ->and($token->fresh()?->abilities)->toBe(['read:ssg']);
});

it('ningún rechazo deja fila', function () {
    try {
        HeadlessApiToken::query()->create(atributosDeToken(['*']));
    } catch (InvalidArgumentException) {
    }

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('create() con habilidades válidas guarda sin duplicados', function () {
    $token = HeadlessApiToken::query()->create(atributosDeToken(['write:cms', 'read:ssg', 'write:cms']));

    expect($token->fresh()?->abilities)->toBe(['write:cms', 'read:ssg']);
});

it('un token heredado con comodín todavía se puede revocar', function () {
    $id = filaDeTokenCruda(['*']);
    $token = HeadlessApiToken::query()->findOrFail($id);

    $token->revoke();

    expect($token->fresh()?->revoked_at)->not->toBeNull()
        ->and($token->fresh()?->abilities)->toBe(['*']);
});
```

El último caso es la razón de que el guardia solo actúe al crear o cuando `abilities` cambia: revocar un token
heredado con `'*'` (decisión pendiente de César) no puede fallar.

### Código

En `app/Models/HeadlessApiToken.php`:

1. Nuevo método público y estático `normalizarHabilidades(array $abilities): array` (PHPDoc `@param array<int, mixed>
   $abilities` y `@return list<string>`). Su cuerpo es exactamente el bucle de validación que hoy está al comienzo de
   `issue()` (de `$habilidades = [];` hasta el `throw` de la lista vacía incluido), y devuelve `$habilidades`. Los
   mensajes de excepción no cambian.
2. `issue()` reemplaza ese bloque por `$habilidades = self::normalizarHabilidades($abilities);`. La validación sigue
   ocurriendo antes de `Str::random(40)`.
3. Nuevo `protected static function booted(): void` con:
   ```php
   static::saving(function (self $token): void {
       if ($token->exists && ! $token->isDirty('abilities')) {
           return;
       }

       $crudas = $token->getAttribute('abilities');
       $token->setAttribute('abilities', self::normalizarHabilidades(is_array($crudas) ? $crudas : []));
   });
   ```
   Si el modelo ya tiene un `booted()`, se agrega este registro adentro, sin quitar lo existente.

`abilities` sigue en `$fillable`: el guardia vale para cualquier camino de escritura, y sacarlo rompería `issue()`.

Verificación de la tarea (con `verificar.sh tokens-habilidades-cerradas-r4b 1 '<comando>'`, cada uno solo y en primer
plano):
```
~/bin/carga-segura tok4-t1 -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura tok4-stan1 -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Models/HeadlessApiToken.php
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual pero **no se corren aquí** (necesitan
Postgres; Docker prohibido). Las corre el CI del PR. Ojo: el job de Pest de este repo
(`.github/workflows/ci.yml:166-174`) no pasa `--fail-on-incomplete --fail-on-skipped`; cambiar el CI queda fuera de
alcance, y el final remoto exige el job de Pest en `pass` por nombre.

**Alcance del guardia de `saving`:** cubre los guardados Eloquent con eventos (`create`, `fill()->save()`, `update()`,
`forceFill()->save()`). No cubre `DB::table()->update()`, `query()->update()`, `saveQuietly()` ni
`withoutEvents()`, que no disparan eventos. Lo que se guarde por esos caminos no autoriza nada: la barrera de fondo es
`allowsAbility()` (Tarea 3), que solo concede habilidades de la lista cerrada.

Commits, en este orden: primero la prueba sola (`test(seguridad): …`), después el modelo (`fix(seguridad): la lista
cerrada de habilidades se impone al guardar el token, no solo al emitirlo`).

## Tarea 2 — Ninguna pantalla ofrece ni filtra en silencio

1. `app/Filament/Resources/HeadlessApiTokenResource.php`, `CheckboxList::make('abilities')`: las `options` pasan a
   `ListHeadlessApiTokens::etiquetasDeHabilidades()` (el mismo método que ya usa la página; si es `private` o
   `protected`, cámbialo a `public static` sin tocar su cuerpo). Desaparece la opción `'*'`.
2. `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`, acción `issueToken`: el bloque
   que arma `$abilities` pasa a
   ```php
   /** @var array<int, mixed> $abilities */
   $abilities = isset($data['abilities']) && is_array($data['abilities'])
       ? array_values($data['abilities'])
       : ['read:ssg'];
   ```
   Sin `array_filter`: los valores que no son texto llegan a `issue()`, que los rechaza y la acción muestra la
   notificación. El registro de actividad (`'permisos' => $abilities`) pasa a `'permisos' => $issued['token']->abilities`,
   que ya es la lista normalizada.
3. `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`: la prueba `'la pantalla no emite el comodín
   ni responde con error 500'` (`:90-99`) cambia su llamada a
   ```php
   Livewire\Livewire::test(ListHeadlessApiTokens::class)
       ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']])
       ->assertHasActionErrors(['abilities.0']);
   ```
   y conserva el `expect(...count())->toBe(0)`. Así deja dicho que el rechazo lo hace el formulario. Y se agregan al
   final del mismo archivo:
   ```php
   it('el formulario del recurso no ofrece el comodín', function () {
       $opciones = array_keys(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::etiquetasDeHabilidades());

       expect($opciones)->toBe(HeadlessApiToken::HABILIDADES)
           ->and(file_get_contents(app_path('Filament/Resources/HeadlessApiTokenResource.php')))
           ->not->toContain("'*' =>");
   });

   it('la acción ya no descarta en silencio lo que no es texto', function () {
       expect(file_get_contents(app_path('Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php')))
           ->not->toContain("array_filter(\$data['abilities']");
   });
   ```
   (Las dos últimas son guardas de regresión estáticas: la validación de fondo la prueba la Tarea 1.) La prueba de
   pantalla modificada también pasa ya hoy: la `CheckboxList` de la página ya no ofrece `'*'`, así que el rechazo lo
   hace el formulario antes del callback. Es una guarda de regresión que deja dicho de dónde viene el rechazo, no
   un rojo de esta tarea; la quita del `array_filter` la cubre la guarda estática y el rechazo de no-texto lo prueba
   la Tarea 1 en `issue()`.

Verificación (con `verificar.sh tokens-habilidades-cerradas-r4b 2 '<comando>'`, uno a la vez):
```
~/bin/carga-segura tok4-t2 -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura tok4-stan2 -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Models/HeadlessApiToken.php
test "$(command grep -c "'\*' =>" app/Filament/Resources/HeadlessApiTokenResource.php)" -eq 0
```
Los tres con salida 0. Commit: `fix(seguridad): el panel de tokens no ofrece el comodín ni filtra en silencio las habilidades`.

## Tarea 3 — El comodín deja de autorizar y los tokens que lo tienen quedan revocados

Decisión del coordinador Hefesto (dev-8e, 3-dic), avisada a César vía Brain: el repo nunca se ha desplegado, así que
no hay consumidores reales. César puede vetarla antes del primer push.

### Prueba (se escribe primero, tal cual), archivo nuevo `tests/Feature/Seguridad/ComodinDeTokensNoAutorizaTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('headless.enabled', true);
    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10', '127.0.0.1/32']);
    config()->set('headless.writable_resources', ['onboarding-tours']);
    config()->set('headless.publication_filters', []);
    config()->set('headless.allowed_resources', ['onboarding-tours']);
});

/**
 * Inserta un token por debajo del modelo (como uno emitido antes de la lista cerrada)
 * y devuelve su texto plano.
 *
 * @param  list<string>  $habilidades
 */
function tokenCrudoConHabilidades(array $habilidades, string $sufijo): string
{
    $plano = 'hfs_'.$sufijo.'_'.str_repeat($sufijo, 10);

    DB::table('headless_api_tokens')->insert([
        'name' => 'heredado-'.$sufijo,
        'token_prefix' => 'hfs_'.$sufijo,
        'token_hash' => hash('sha256', $plano),
        'abilities' => json_encode($habilidades),
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    return $plano;
}

it('un token con comodín ya no lee', function () {
    $plano = tokenCrudoConHabilidades(['*'], 'aaaa');

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($plano)
        ->getJson('/api/v1/schema')
        ->assertForbidden()
        ->assertJsonPath('error', 'insufficient_scope');
});

it('un token con comodín ya no escribe', function () {
    $plano = tokenCrudoConHabilidades(['*'], 'bbbb');

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($plano)
        ->postJson('/api/v1/resources/onboarding-tours', [
            'name' => 'Intento con comodín',
            'system' => 'comodin',
            'role' => 'operador',
            'surface' => 'panel',
            'active' => true,
        ])
        ->assertForbidden()
        ->assertJsonPath('error', 'insufficient_scope');
});

it('allowsAbility solo concede lo que está escrito', function () {
    $token = new HeadlessApiToken;
    $token->setRawAttributes(['abilities' => json_encode(['*'])]);

    expect($token->allowsAbility('read:ssg'))->toBeFalse()
        ->and($token->allowsAbility('write:cms'))->toBeFalse()
        ->and($token->allowsAbility('*'))->toBeFalse();
});

it('la migración revoca solo los tokens con comodín', function () {
    tokenCrudoConHabilidades(['*'], 'cccc');
    tokenCrudoConHabilidades(['read:ssg', '*'], 'dddd');
    tokenCrudoConHabilidades(['read:ssg'], 'eeee');
    tokenCrudoConHabilidades(['read:ssg', 'write:cms'], 'ffff');

    $migracion = require database_path('migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php');
    $migracion->up();

    $revocados = DB::table('headless_api_tokens')->whereNotNull('revoked_at')->pluck('token_prefix')->sort()->values()->all();
    $vigentes = DB::table('headless_api_tokens')->whereNull('revoked_at')->pluck('token_prefix')->sort()->values()->all();

    expect($revocados)->toBe(['hfs_cccc', 'hfs_dddd'])
        ->and($vigentes)->toBe(['hfs_eeee', 'hfs_ffff'])
        ->and(DB::table('headless_api_tokens')->where('token_prefix', 'hfs_cccc')->value('abilities'))
        ->toBe(json_encode(['*']));
});

it('la migración no toca la fecha de un token ya revocado', function () {
    tokenCrudoConHabilidades(['*'], 'gggg');
    DB::table('headless_api_tokens')->where('token_prefix', 'hfs_gggg')->update(['revoked_at' => '2026-01-01 00:00:00']);

    $migracion = require database_path('migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php');
    $migracion->up();

    expect((string) DB::table('headless_api_tokens')->where('token_prefix', 'hfs_gggg')->value('revoked_at'))
        ->toStartWith('2026-01-01');
});

it('la API genérica no ofrece un camino para emitir tokens', function () {
    $escritor = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
    config()->set('headless.writable_resources', ['onboarding-tours', 'headless-api-tokens']);
    config()->set('headless.allowed_resources', ['onboarding-tours', 'headless-api-tokens']);

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($escritor['plainTextToken'])
        ->postJson('/api/v1/resources/headless-api-tokens', [
            'name' => 'por-api',
            'token_prefix' => 'hfs_zzzz',
            'token_hash' => str_repeat('0', 64),
            'abilities' => ['*'],
        ])
        ->assertNotFound();

    expect(HeadlessApiToken::query()->where('token_prefix', 'hfs_zzzz')->exists())->toBeFalse();
});
```

La consola ya está cubierta en `HabilidadesCerradasDeTokensHeadlessTest.php` (`'la consola no emite acceso total'`).

La prueba `'la API genérica no ofrece un camino para emitir tokens'` pasa ya hoy: `config/headless.php:39-45` excluye
`headless-api-tokens`. Es una guarda de regresión de esa exclusión, no evidencia de esta tarea.

### Prueba unitaria (se escribe primero, tal cual), archivo nuevo `tests/Unit/HeadlessApiTokenAllowsAbilityTest.php`

`tests/Unit` no se enlaza a `Tests\TestCase` (`tests/Pest.php`: solo `Feature` y `Generador`), así que esta prueba no
arranca la app ni toca la base: corre en el Xeon sin Postgres. Es la verificación semántica de la autorización.

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;

/**
 * Token en memoria, sin base, con las habilidades guardadas tal cual (como uno heredado).
 *
 * @param  list<string>  $habilidades
 */
function tokenEnMemoriaConHabilidades(array $habilidades): HeadlessApiToken
{
    $token = new HeadlessApiToken;
    $token->setRawAttributes(['abilities' => json_encode($habilidades)]);

    return $token;
}

it('un token heredado con comodín no autoriza nada', function () {
    $token = tokenEnMemoriaConHabilidades(['*']);

    expect($token->allowsAbility('read:ssg'))->toBeFalse()
        ->and($token->allowsAbility('write:cms'))->toBeFalse()
        ->and($token->allowsAbility('*'))->toBeFalse();
});

it('el comodín mezclado con una habilidad real solo concede esa', function () {
    $token = tokenEnMemoriaConHabilidades(['read:ssg', '*']);

    expect($token->allowsAbility('read:ssg'))->toBeTrue()
        ->and($token->allowsAbility('write:cms'))->toBeFalse()
        ->and($token->allowsAbility('*'))->toBeFalse();
});

it('una habilidad fuera de la lista cerrada no autoriza aunque esté guardada', function () {
    $token = tokenEnMemoriaConHabilidades(['admin', 'read:ssg']);

    expect($token->allowsAbility('admin'))->toBeFalse()
        ->and($token->allowsAbility('read:ssg'))->toBeTrue();
});

it('las habilidades escritas de la lista siguen autorizando', function () {
    $token = tokenEnMemoriaConHabilidades(['read:ssg', 'write:cms']);

    expect($token->allowsAbility('read:ssg'))->toBeTrue()
        ->and($token->allowsAbility('write:cms'))->toBeTrue();
});
```

Rojo, con `verificar.sh tokens-habilidades-cerradas-r4b 3 --rojo '<comando>'`, antes de tocar el modelo:
```
~/bin/carga-segura tok4-unit-rojo -- vendor/bin/pest tests/Unit/HeadlessApiTokenAllowsAbilityTest.php
```
→ falla (hoy el comodín autoriza).

### Código

1. `app/Models/HeadlessApiToken.php`, `allowsAbility()`: después de armar `$abilities` como hoy, el retorno pasa a
   ```php
   return in_array($ability, self::HABILIDADES, true)
       && in_array($ability, $abilities, true);
   ```
   (se va el `in_array('*', …)`). Solo autoriza una habilidad de la lista cerrada que además esté escrita en el
   token: un `'*'` guardado, pedido o mezclado no concede nada, y una habilidad ajena guardada por un camino sin
   eventos tampoco. El PHPDoc del método dice: «Solo concede habilidades de HABILIDADES escritas en el token; el
   comodín `*` no concede nada desde el 3-dic-2026: los tokens que lo tenían quedaron revocados».
2. Migración nueva `database/migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php`, con el estilo de
   `2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php` (`declare(strict_types=1)`, clase anónima,
   comentario del porqué arriba). `up()`:
   ```php
   DB::table('headless_api_tokens')
       ->whereNull('revoked_at')
       ->whereJsonContains('abilities', '*')
       ->update(['revoked_at' => now(), 'updated_at' => now()]);
   ```
   `down()` no hace nada, con un comentario: un token revocado no se reactiva desde una migración; se reemite.
   No convierte las habilidades de los tokens: los revoca.
3. `CHANGELOG.md`, bajo `## Sin publicar`, en la sección de seguridad de los tokens (o una nueva `### Seguridad:
   tokens con comodín` si no encaja), exactamente esta línea:
   `- **Cambio de comportamiento:** tokens con '*' revocados: reemitir con habilidades explícitas.`

Verificación (con `verificar.sh tokens-habilidades-cerradas-r4b 3 '<comando>'`, uno a la vez):
```
~/bin/carga-segura tok4-t3 -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura tok4-stan3 -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Models/HeadlessApiToken.php database/migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php
~/bin/carga-segura tok4-unit -- bash -c 'o=$(vendor/bin/pest tests/Unit/HeadlessApiTokenAllowsAbilityTest.php --fail-on-incomplete --fail-on-skipped --colors=never 2>&1); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "Tests:[[:space:]]+4 passed"'
command grep -qF "tokens con '*' revocados: reemitir con habilidades explícitas" CHANGELOG.md
```
Los cuatro con salida 0. La tercera es la prueba semántica (reemplaza al `grep` de `in_array('*'`, que no probaba
nada): exige los 4 casos en verde y ninguno saltado. Commits, en este orden: la prueba sola (`test(seguridad): …`) y después
`fix(seguridad): el comodín de los tokens headless deja de autorizar y los tokens que lo tenían quedan revocados`
(modelo, migración y CHANGELOG).

## Verificación final

La registra el arquitecto con `verificar.sh tokens-habilidades-cerradas-r4b final '<comando>'`, uno a la vez:
```
git status --porcelain -- app database tests CHANGELOG.md; test -z "$(git status --porcelain -- app database tests CHANGELOG.md)"
~/bin/carga-segura tok4-stan -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app database | command grep "\.php$"); vendor/bin/phpstan analyse --memory-limit=2G --no-progress $f'
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base aca9f6a .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Todos con salida 0. La suite con Postgres la corre el CI del PR cuando el repo se publique (espera la allowlist de
strix-guard y la facturación de Actions). Ese final se anexa entonces con el literal del coordinador, y los jobs
obligatorios en `pass` por nombre. **El carril no se da por aprobado hasta ese final.**

## Prohibiciones del constructor

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>` (archivos nuevos: `git add -N` antes). El hook
  `pre-commit` (gitleaks, Pint y PHPStan de lo staged, con `vendor/` local) se respeta: no es una corrida tuya. Prohibido
  `--no-verify`, `-c core.hooksPath=…`, `SKIP=…`, `PHPSTAN_HOOK_OMITIR` y cualquier otra forma de saltarlo. Si el hook
  falla, corrige o escribe `bloqueo.md`.
- Ningún `docker`, `podman` ni `nsenter`, ni inspeccionar contenedores o procesos ajenos. No correr Pest (ni con
  SQLite): lo corre el CI. Única excepción: los dos comandos literales de la Tarea 3 sobre
  `tests/Unit/HeadlessApiTokenAllowsAbilityTest.php`, que no tocan la base.
- No leer `.env`, `auth.json` ni credenciales. No imprimir tokens.
- Sin `nice`, `ionice` ni variables `CARGA_*`. Nada de push, PR ni merge. Solo la rama `fix/auditoria-tokens-api-r3`.
- No tocar la skill, este plan ni `verificacion.txt` (solo lo escribe `verificar.sh`). Lo que no se pueda cumplir va
  a `.superpowers/minimax/tokens-habilidades-cerradas-r4/reporte.md`.

## Crítica del plan

Zona sensible. Construye Codex, así que el código lo revisa Gemini (Copilot comparte proveedor con Codex y no cuenta
como otra casa). Claude/Opus solo confirma al final si ninguna otra casa puede.

**agy sin sesión, 4-dic.** Excepción de Brain para hoy (Gemini sin sesión al criticar, Copilot sin respuesta,
DeepSeek con 402 y además su filtro de secretos no envía este plan): crítica de Codex en solo lectura (salida completa
en `critica-codex.md` de esta carpeta); se sella con `ARQ_CRITICA_PLAN=0` tras incorporar las objeciones:

1. `allowsAbility('*')` con `['*']` daba `true` con el cuerpo propuesto → **error real del plan, corregido**: solo
   concede habilidades de `HABILIDADES` escritas en el token.
2. La prueba de pantalla modificada pasa ya hoy → incorporada: declarada como guarda de regresión, no como rojo.
3. La prueba de la API genérica pasa ya hoy → incorporada: declarada como guarda de regresión de la exclusión de
   `config/headless.php`.
4. No se corría ninguna prueba y el CI no usa `--fail-on-*` → incorporada en parte: prueba unitaria sin base que
   corre en el Xeon (rojo y verde, con `--fail-on-incomplete --fail-on-skipped`); corregida la afirmación sobre el
   CI. Cambiar el job de CI queda fuera de alcance; el final remoto exige Pest en `pass` por nombre.
5. `saving` no cubre caminos sin eventos → incorporada: alcance explícito, y la barrera de fondo es `allowsAbility()`
   con la lista cerrada (probada por la unitaria, caso «fuera de la lista cerrada»).
6. El `grep` de `in_array('*'` no era semántico → incorporada: reemplazado por la prueba unitaria.

**Enmienda (4-dic, arquitecto), por `bloqueo.md` del constructor:** el comando `tok4-unit` no podía dar 0 porque
`phpunit.xml:5` tiene `colors="true"` y los códigos ANSI separan `Tests:` de `4 passed`. Se agrega `--colors=never`
a esa llamada de Pest. Las 4 pruebas ya pasaban; el rojo `tok4-unit-rojo` no cambia. Re-sellado con la base
restaurada a `aca9f6a`. Constructor de relevo: sonnet desde la Tarea 3 (Codex sin cuota hasta las 5:48 del 4-dic).

Veredicto literal de la crítica (última línea de `critica-codex.md`):

```
CRITICA: OBJECIONES
```

## Fuera de alcance

- La API genérica y su lista de recursos (ya excluye `headless-api-tokens`).
- Agregar `--fail-on-incomplete --fail-on-skipped` al job de Pest de `.github/workflows/ci.yml` (carril aparte).
- Barreras para escrituras sin eventos (`DB::table`, `saveQuietly`, `withoutEvents`): las neutraliza
  `allowsAbility()`; una restricción a nivel de base (CHECK) sería otro carril.

PLAN_LISTO
