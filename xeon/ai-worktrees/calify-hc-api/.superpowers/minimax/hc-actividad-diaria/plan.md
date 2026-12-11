# Plan: la API acepta los totales diarios de Health Connect para cuentas no migradas

Repo `calify-fit-api` (Hefesto), worktree `/home/cesar/ai-worktrees/calify-hc-api`, rama `feature/claude-hc-actividad-diaria`, base `origin/develop` 6ea5f7e. Spec: `docs/superpowers/specs/` de `calify-fit` → `2026-12-06-health-connect-healthkit-design.md` §7 (aprobada por César el 6-dic; Plan 2 de su §12).

**Zona sensible: sí** (datos de salud, Ley 21.719). No lo construye MiniMax: Codex o sonnet, y revisa otra casa.

## Diagnóstico

- `POST /api/v1/health/activity` (`app/Http/Controllers/Api/V1/HealthController.php:48-92`) recibe **deltas** (`steps_delta`, `walk_minutes_delta`) y los suma al día de hoy con bloqueo de fila. Health Connect entrega **totales por día** (y de hasta 30 días atrás, al conceder el permiso): mandarlos como deltas contaría dos veces y no permite fechas pasadas.
- `dashboard` (`:28-46`) devuelve `calories: null` fijo (`:40`): no hay dónde guardar kcal.
- La tabla `calify_daily_activity` (`database/migrations/2026_11_12_100000_create_calify_tables.php:24-32`) tiene `steps`, `walk_minutes`, único `(user_id, recorded_at)`; RLS por titular (`2026_11_17_000001_enable_calify_row_level_security.php:27-34`). El modelo es `app/Models/DailyActivity.php`.
- Las rutas de salud viven en `routes/api.php:176-217`, grupo `calify.consent`; toda escritura legible lleva `calify.legacy-write` (409 `account_migrated_to_vault` para cuentas migradas a la bóveda, `app/Http/Middleware/RejectLegacyWritesAfterVaultMigration.php:35`). Dos candados lo vigilan: `tests/Feature/Calify/VaultCoexistenceTest.php:105-117` (lista exacta de rutas cerradas) y `tests/Feature/Calify/HealthConsentGateTest.php:128` (toda ruta de Calify pasa por la compuerta).
- Las cuentas migradas a la bóveda no usan esta ruta: guardan los agregados cifrados en el registro `activity:<fecha>` (lo hace el plan de la PWA).

## Decisiones del arquitecto (dentro de la spec)

- **Nace apagada** (`config/features.php`, `'importacion-health-connect' => false`): el texto del consentimiento de salud que menciona Health Connect (D4) está pendiente del abogado. Con la feature apagada la ruta responde 404 y no guarda nada. **Dos excepciones intencionales**, porque la compuerta de la feature vive en el controlador y los middlewares del grupo corren antes: una cuenta sin consentimiento recibe 403 `consent_required` y una cuenta migrada a la bóveda recibe 409 `account_migrated_to_vault`, con la feature apagada o encendida. Es la misma respuesta que da cualquier ruta de Calify a esas cuentas, así que no revela nada del contrato de importación, y en ningún caso se guarda nada. No se mueve la compuerta antes de `calify.consent`: sacaría la ruta del grupo que vigila `HealthConsentGateTest`. Las dos combinaciones tienen prueba. Se enciende con `php artisan feature importacion-health-connect encendida` cuando se publique ese texto **y** esté definida y aplicada la supresión de los datos de salud al retirar el consentimiento (hoy pendiente y sin plazo: `docs/superpowers/specs/2026-11-14-consentimiento-salud-design.md:128-135`, `resources/legal/borradores/politica-privacidad.md:24,40`), con su plazo informado a la persona. Este plan no cambia esa retención: la importación escribe en la misma tabla `calify_daily_activity` que ya guarda los pasos manuales, y por eso nace apagada.
- **Lote, no un día por petición.** Importar 30 días con una petición por día choca con el tope de 60/min del grupo (`routes/api.php:141`). El cuerpo es `{"source":"health-connect","days":[{"date":"AAAA-MM-DD","steps":int,"kcal":int|null}, …]}`, máximo 31 días, fechas distintas.
- **Reemplaza siempre**: el origen de esta ruta es siempre `health-connect`, así que el valor importado reemplaza `steps` y `kcal` del día (spec §7: «reemplaza el valor del día si es mayor o si el origen es health-connect»). `walk_minutes` no se toca.
- **`kcal` = `TotalCaloriesBurnedRecord` del día** (el permiso `READ_TOTAL_CALORIES_BURNED` de la spec §4, incluye el metabolismo basal), en kcal enteras; por eso el tope de 20000.
- **La clave `kcal` es obligatoria** (`present`): `null` cuando Health Connect no tiene el dato. Un cliente que la omite recibe 422 (`days.N.kcal`): así un error del cliente no se confunde con «sin dato».
- **Las filas se arman solo desde lo validado** (`$data = $request->validate(...)`), campo por campo; nunca desde `$request->input('days')`, `$request->all()` ni con `...$dia`. `user_id` sale siempre del paciente autenticado.
- **Mensaje del panel:** si el día viene de Health Connect, `message` dice «Actividad sincronizada desde Health Connect».
- **Actividad mixta:** `source` toma tres valores: `manual`, `health-connect` y `mixto`. Si la ruta de deltas suma a un día cuyo origen es `health-connect`, ese día pasa a `mixto` (el panel dice «Actividad sincronizada desde Health Connect y ajustada a mano» y la exportación lo declara `mixto`). Reimportar el día lo deja otra vez en `health-connect` (la importación reemplaza). Un delta sobre un día `manual` o `mixto` no cambia el origen.
- **Portabilidad:** la exportación (`AccountController::export`) incluye `kcal` y `source` de cada día.
- **Topes:** `steps` 0..250000 (el mismo `MAX_DAILY_STEPS`, `:24`), `kcal` 0..20000 o `null`. Fecha entre hoy−31 y hoy+1 (zona `config('app.timezone')`, `America/Santiago`): Health Connect entrega los días en la zona del teléfono, y un día de holgura a cada lado evita que una persona de viaje pierda el lote entero. `max:31` se mantiene.
- Tope propio `throttle:10,1,calify-activity-import`, **antes** de `calify.legacy-write` como en `meals.analyze` (`routes/api.php:209-211`): una cuenta migrada gasta su tope en intentos que reciben 409; es intencional y no se cambia.
- La respuesta es `{"success":true,"data":{"imported":<n>}}` con `ApiResponse::ok(['imported' => $n])` (no hace falta una clase Data nueva).

## Datos de cliente: no

El plan no contiene datos de clientes ni secretos: solo valores de prueba inventados.

## Docker permitido

Solo `./tools/dev/test-aislado.sh` y `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint), siempre envueltos en `~/bin/carga-segura` y de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Entorno

`vendor/` ya está en el worktree (copiado por el arquitecto, `composer.lock` idéntico). No se instala ni se cambia nada en `vendor/`. Antes del código, leer `.ai/rules/index.md` y las reglas que cubran `routes/`, `database/migrations/`, `app/Http/Controllers/` y `tests/**` (al menos `.ai/rules/tests.md` y `.ai/rules/configuracion.md`).

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh hc-actividad-diaria <N> --rojo '<comando>'`.
- **Verificaciones:** `bash $S/verificar.sh hc-actividad-diaria <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca detener ni repetir a medias un `verificar.sh`.
- Orden: (a) crear la prueba; (b) registrar el rojo; (c) el código; (d) registrar la verificación; (e) commit.
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español, sin atribución a IA, con los hooks normales (prohibido saltarlos u omitirlos por variable). Nunca rutas de `.superpowers/` en un commit.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón: es una acción de controlador con validación y un `upsert`, igual que la ruta hermana `activity`.

## Tarea 1: `POST /api/v1/health/activity/daily-total` y `calories` en el panel

**Prueba de aceptación** (crear `tests/Feature/Calify/ImportacionDiariaDeActividadTest.php`, literal):

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

const RUTA_IMPORTACION = '/api/v1/health/activity/daily-total';

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-11-11 12:00:00', config('app.timezone')));
    $this->user = User::factory()->create(['name' => 'Ana']);
    consentir($this->user);
    \Laravel\Pennant\Feature::activate('importacion-health-connect');
});

/** @param list<array{date: string, steps: int, kcal: int|null}> $dias */
function importacion(array $dias, string $origen = 'health-connect'): array
{
    return ['source' => $origen, 'days' => $dias];
}

it('importa los totales diarios y el panel muestra pasos y calorías de hoy', function () {
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([
        ['date' => '2026-11-10', 'steps' => 7000, 'kcal' => 2100],
        ['date' => '2026-11-11', 'steps' => 4321, 'kcal' => 1800],
    ]))->assertOk()->assertExactJson(['success' => true, 'data' => ['imported' => 2], 'message' => 'OK']);

    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')
        ->assertOk()
        ->assertJsonPath('data.steps', 4321)
        ->assertJsonPath('data.calories', 1800)
        ->assertJsonPath('data.walkMinutes', 0)
        ->assertJsonPath('data.message', 'Actividad sincronizada desde Health Connect');

    $ayer = DB::table('calify_daily_activity')->where('user_id', $this->user->id)->where('recorded_at', '2026-11-10')->first();
    expect($ayer?->steps)->toBe(7000)
        ->and($ayer?->kcal)->toBe(2100)
        ->and($ayer?->source)->toBe('health-connect');
});

it('reimportar el mismo día no duplica: reemplaza pasos y calorías y conserva los minutos de caminata', function () {
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 9000, 'walk_minutes_delta' => 25])->assertOk();

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 5000, 'kcal' => 1500]]))->assertOk();
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 4000, 'kcal' => null]]))->assertOk();

    $filas = DB::table('calify_daily_activity')->where('user_id', $this->user->id)->get();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]->steps)->toBe(4000)
        ->and($filas[0]->kcal)->toBeNull()
        ->and($filas[0]->walk_minutes)->toBe(25)
        ->and($filas[0]->source)->toBe('health-connect');
});

it('una fila creada por la ruta de deltas queda con origen manual y sin calorías', function () {
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 100, 'walk_minutes_delta' => 1])->assertOk();

    $fila = DB::table('calify_daily_activity')->where('user_id', $this->user->id)->first();
    expect($fila?->source)->toBe('manual')->and($fila?->kcal)->toBeNull();
    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')
        ->assertJsonPath('data.calories', null)
        ->assertJsonPath('data.message', 'Actividad ingresada manualmente');
});

it('un delta manual sobre un día importado lo marca mixto, y reimportar lo devuelve a health-connect', function () {
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 4000, 'kcal' => 1500]]))->assertOk();
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 500, 'walk_minutes_delta' => 5])->assertOk();

    $fila = DB::table('calify_daily_activity')->where('user_id', $this->user->id)->first();
    expect($fila?->steps)->toBe(4500)
        ->and($fila?->kcal)->toBe(1500)
        ->and($fila?->source)->toBe('mixto');
    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')
        ->assertJsonPath('data.message', 'Actividad sincronizada desde Health Connect y ajustada a mano');
    $this->actingAs($this->user)->getJson('/api/v1/me/export')
        ->assertOk()
        ->assertJsonFragment(['source' => 'mixto']);

    // Un segundo delta no cambia el origen mixto.
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 1, 'walk_minutes_delta' => 0])->assertOk();
    expect(DB::table('calify_daily_activity')->where('user_id', $this->user->id)->value('source'))->toBe('mixto');

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 6000, 'kcal' => 1700]]))->assertOk();
    $fila = DB::table('calify_daily_activity')->where('user_id', $this->user->id)->first();
    expect($fila?->steps)->toBe(6000)->and($fila?->source)->toBe('health-connect');
});

it('la exportación incluye las calorías y el origen de cada día', function () {
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 4321, 'kcal' => 1800]]))->assertOk();

    $this->actingAs($this->user)->getJson('/api/v1/me/export')
        ->assertOk()
        ->assertJsonPath('data.activity.0.date', '2026-11-11')
        ->assertJsonPath('data.activity.0.steps', 4321)
        ->assertJsonPath('data.activity.0.kcal', 1800)
        ->assertJsonPath('data.activity.0.source', 'health-connect');
});

it('acepta de hoy−31 a hoy+1 (holgura de zona horaria) y rechaza fuera de esa ventana', function () {
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([
        ['date' => '2026-10-11', 'steps' => 1, 'kcal' => 1],
        ['date' => '2026-11-12', 'steps' => 1, 'kcal' => 1],
    ]))->assertOk();

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-10-10', 'steps' => 1, 'kcal' => 1]]))
        ->assertStatus(422)->assertJsonValidationErrors('days.0.date');
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-13', 'steps' => 1, 'kcal' => 1]]))
        ->assertStatus(422)->assertJsonValidationErrors('days.0.date');
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '11/11/2026', 'steps' => 1, 'kcal' => 1]]))
        ->assertStatus(422)->assertJsonValidationErrors('days.0.date');
});

it('aplica los topes de integridad y rechaza el lote entero si un día no valida', function () {
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([
        ['date' => '2026-11-10', 'steps' => 100, 'kcal' => 100],
        ['date' => '2026-11-11', 'steps' => 250001, 'kcal' => 20001],
    ]))->assertStatus(422)->assertJsonValidationErrors(['days.1.steps', 'days.1.kcal']);

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => -1, 'kcal' => -1]]))
        ->assertStatus(422)->assertJsonValidationErrors(['days.0.steps', 'days.0.kcal']);

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, ['source' => 'health-connect', 'days' => [['date' => '2026-11-11', 'steps' => 10]]])
        ->assertStatus(422)->assertJsonValidationErrors('days.0.kcal');

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('acepta exactamente los topes: 31 días, 250000 pasos y 20000 kcal', function () {
    $dias = [];
    foreach (range(0, 30) as $i) {
        $dias[] = ['date' => Carbon::parse('2026-11-12')->subDays($i)->toDateString(), 'steps' => 250000, 'kcal' => 20000];
    }

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion($dias))
        ->assertOk()->assertJsonPath('data.imported', 31);

    expect(DB::table('calify_daily_activity')->where('user_id', $this->user->id)->count())->toBe(31)
        ->and(DB::table('calify_daily_activity')->max('steps'))->toBe(250000)
        ->and(DB::table('calify_daily_activity')->max('kcal'))->toBe(20000);
});

it('sin source responde 422 y no guarda nada', function () {
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, ['days' => [['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]])
        ->assertStatus(422)->assertJsonValidationErrors('source');

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('rechaza más de 31 días, fechas repetidas, un lote vacío y otro origen', function () {
    // 32 días con el último repetido: el error que se exige es el de `days` (max:31), no el de `distinct`.
    $dias = [];
    foreach (range(0, 31) as $i) {
        $dias[] = ['date' => Carbon::parse('2026-11-11')->subDays($i % 31)->toDateString(), 'steps' => 1, 'kcal' => null];
    }
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion($dias))->assertStatus(422)->assertJsonValidationErrors('days');

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([
        ['date' => '2026-11-11', 'steps' => 1, 'kcal' => null],
        ['date' => '2026-11-11', 'steps' => 2, 'kcal' => null],
    ]))->assertStatus(422)->assertJsonValidationErrors('days.1.date');

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([]))->assertStatus(422)->assertJsonValidationErrors('days');

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => null]], 'manual'))
        ->assertStatus(422)->assertJsonValidationErrors('source');

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('con la feature apagada responde 404 y no guarda nada', function () {
    \Laravel\Pennant\Feature::deactivate('importacion-health-connect');

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]))
        ->assertStatus(404);
    // Un cuerpo inválido también da 404: la compuerta va antes de validar y no filtra el contrato.
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, [])->assertStatus(404);

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('nace apagada: sin fila en features la ruta responde 404', function () {
    \Laravel\Pennant\Feature::purge('importacion-health-connect');
    expect(config('features.importacion-health-connect'))->toBeFalse();

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]))
        ->assertStatus(404);

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('sin consentimiento de salud responde 403 y no guarda nada', function () {
    $sinConsentimiento = User::factory()->create();

    $this->actingAs($sinConsentimiento)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]))
        ->assertStatus(403)->assertJsonPath('code', 'consent_required');

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('no toca la actividad de otra cuenta', function () {
    $beto = User::factory()->create(['name' => 'Beto']);
    consentir($beto);
    $this->actingAs($beto)->postJson('/api/v1/health/activity', ['steps_delta' => 333, 'walk_minutes_delta' => 3])->assertOk();

    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([
        ['date' => '2026-11-11', 'steps' => 9999, 'kcal' => 999, 'user_id' => $beto->id, 'walk_minutes' => 500, 'source' => 'manual'],
    ]))->assertOk();

    $fila = DB::table('calify_daily_activity')->where('user_id', $beto->id)->first();
    expect($fila?->steps)->toBe(333)->and($fila?->kcal)->toBeNull();

    $deAna = DB::table('calify_daily_activity')->where('user_id', $this->user->id)->first();
    expect($deAna?->steps)->toBe(9999)
        ->and($deAna?->walk_minutes)->toBe(0)
        ->and($deAna?->source)->toBe('health-connect');
});

it('la ruta lleva, en este orden, consentimiento, tope propio y cierre por migración', function () {
    $ruta = app('router')->getRoutes()->getByName('calify.health.activity.daily-total');
    expect($ruta)->not->toBeNull();

    $middleware = array_values(array_filter($ruta?->gatherMiddleware() ?? [], 'is_string'));
    $consentimiento = array_search('calify.consent', $middleware, true);
    $tope = array_search('throttle:10,1,calify-activity-import', $middleware, true);
    $cierre = array_search('calify.legacy-write', $middleware, true);

    expect($consentimiento)->toBeInt()
        ->and($tope)->toBeInt()
        ->and($cierre)->toBeInt()
        ->and($consentimiento)->toBeLessThan($tope)
        ->and($tope)->toBeLessThan($cierre);
});

it('una cuenta migrada gasta su propio tope: 10 intentos reciben 409 y el undécimo 429, sin guardar nada', function () {
    abrirBoveda($this->user);
    $this->actingAs($this->user)->postJson('/api/v1/vault/migration')->assertOk();
    $cuerpo = importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]);

    for ($i = 1; $i <= 10; $i++) {
        $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, $cuerpo)
            ->assertStatus(409)->assertJsonPath('code', 'account_migrated_to_vault');
    }
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, $cuerpo)->assertStatus(429);

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});

it('excepciones intencionales con la feature apagada: sin consentimiento da 403 y una cuenta migrada da 409, sin guardar nada', function () {
    \Laravel\Pennant\Feature::deactivate('importacion-health-connect');
    $cuerpo = importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]);

    $sinConsentimiento = User::factory()->create();
    $this->actingAs($sinConsentimiento)->postJson(RUTA_IMPORTACION, $cuerpo)
        ->assertStatus(403)->assertJsonPath('code', 'consent_required');

    abrirBoveda($this->user);
    $this->actingAs($this->user)->postJson('/api/v1/vault/migration')->assertOk();
    $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, $cuerpo)
        ->assertStatus(409)->assertJsonPath('code', 'account_migrated_to_vault');

    expect(DB::table('calify_daily_activity')->count())->toBe(0);
});
```

`ApiResponse::ok` (`app/Support/ApiResponse.php:14-21`) devuelve `message => 'OK'` por omisión: la prueba lo fija.

**Cambios en pruebas existentes** (mismo commit):
- `tests/Feature/Calify/RlsDeExtremoAExtremoTest.php`: agregar, después de «una escritura de la persona entra con su titular…» (`:58-66`), literal:
  ```php
  it('la importación diaria entra con su titular y queda solo a su nombre', function () {
      \Laravel\Pennant\Feature::activate('importacion-health-connect');
      $this->actingAs($this->beto)->postJson('/api/v1/health/activity/daily-total', ['source' => 'health-connect', 'days' => [['date' => '2026-11-11', 'steps' => 111, 'kcal' => 11]]])->assertOk();
      $cuerpo = ['source' => 'health-connect', 'days' => [
          ['date' => '2026-11-10', 'steps' => 7000, 'kcal' => 2100],
          ['date' => '2026-11-11', 'steps' => 4000, 'kcal' => 1800],
      ]];
      $this->actingAs($this->ana)->postJson('/api/v1/health/activity/daily-total', $cuerpo)->assertOk();
      $this->actingAs($this->ana)->postJson('/api/v1/health/activity/daily-total', $cuerpo)->assertOk();

      ContextoDelTitular::fijar(DB::connection(), (int) $this->ana->id);
      expect(DB::table('calify_daily_activity')->count())->toBe(2);

      ContextoDelTitular::fijar(DB::connection(), (int) $this->beto->id);
      expect(DB::table('calify_daily_activity')->count())->toBe(1)
          ->and(DB::table('calify_daily_activity')->value('steps'))->toBe(111);
  });
  ```
  (El `beforeEach` de ese archivo siembra con `/api/v1/journal` y `/api/v1/panic/trigger`, no con actividad: la única fila de Beto es la de 111 pasos, en la misma fecha que importa Ana, y así se prueba que el `ON CONFLICT (user_id, recorded_at)` no cruza titulares bajo RLS.)
- `tests/Feature/Calify/VaultCoexistenceTest.php`:
  - en `escriturasAnteriores()` (`:29-38`), agregar después de la línea de `/api/v1/health/activity`: `['POST', '/api/v1/health/activity/daily-total', ['source' => 'health-connect', 'days' => [['date' => '2026-11-11', 'steps' => 100, 'kcal' => 50]]]],`;
  - en la lista de `toEqualCanonicalizing` (`:112-115`), agregar `'calify.health.activity.daily-total'`.
  - en su `beforeEach` (`:88`), como primera línea: `\Laravel\Pennant\Feature::activate('importacion-health-connect');` (la feature nace apagada y el `beforeEach` escribe por todas las rutas).
- `tests/Feature/Calify/IsolationTest.php`, lista «sin sesión todo responde 401» (`:84-105`): agregar después de `:90` la línea `['POST', '/api/v1/health/activity/daily-total'],`.
- `tests/Feature/Calify/HealthEndpointsTest.php:29` (`data.calories` null) no cambia: sigue valiendo porque esa prueba solo usa deltas.

**Código:**

- `config/features.php`: después de `asistente-ia`, con comentario «Importación de los totales diarios de Health Connect. Apagada hasta que (1) se publique el texto del consentimiento de salud que la menciona (D4, abogado) y (2) esté definida y aplicada la supresión de los datos de salud al retirar el consentimiento, con su plazo informado (spec de consentimiento, borrado diferido pendiente).»: `'importacion-health-connect' => false,`.
- Migración nueva `database/migrations/2026_12_07_000001_add_kcal_and_source_to_calify_daily_activity.php`: `kcal` `unsignedInteger()->nullable()->after('walk_minutes')` y `source` `string('source', 20)->default('manual')->after('kcal')`; `down()` las quita. No toca RLS (la política es por fila, no por columna).
- `app/Models/DailyActivity.php`: `@property int|null $kcal`, `@property string $source`; `kcal` y `source` en `$fillable`; casts `'kcal' => 'integer'`, `'source' => 'string'`. La primera frase del docblock de la clase (`:12`) pasa a, literal: «Pasos, minutos de caminata y calorías de un día, y su origen (`manual`, `health-connect` o `mixto`). Es el único dato de Calify que va en claro: la ruta de deltas lo incrementa con bloqueo de fila y la importación diaria lo reemplaza.»
- `app/Http/Controllers/Api/V1/HealthController.php`:
  - constante `private const MAX_DAILY_KCAL = 20000;` y `private const IMPORT_DAYS_BACK = 30;` junto a las de `:24-26`;
  - `dashboard`: `calories: $activity?->kcal,` en lugar de `null`, y `message: match ($activity?->source) { 'health-connect' => 'Actividad sincronizada desde Health Connect', 'mixto' => 'Actividad sincronizada desde Health Connect y ajustada a mano', default => 'Actividad ingresada manualmente' },`;
  - `activity` (ruta de deltas, `:81-86`): el `update` de la fila bloqueada agrega `'source' => $row->source === 'health-connect' ? 'mixto' : $row->source` (lo demás igual);
  - método nuevo `dailyTotal(Request $request): JsonResponse`:
    - primera línea: `abort_unless(Feature::active('importacion-health-connect'), 404);` (`use Laravel\Pennant\Feature;`);
    - valida (`$data = $request->validate([...])`), con `$desde = now()->subDays(self::IMPORT_DAYS_BACK + 1)->toDateString()` y `$hasta = now()->addDay()->toDateString()`:
      `'source' => ['required', 'string', 'in:health-connect']`,
      `'days' => ['required', 'array', 'min:1', 'max:31']`,
      `'days.*.date' => ['required', 'date_format:Y-m-d', 'distinct', "after_or_equal:{$desde}", "before_or_equal:{$hasta}"]`,
      `'days.*.steps' => ['required', 'integer', 'between:0,'.self::MAX_DAILY_STEPS]`,
      `'days.*.kcal' => ['present', 'nullable', 'integer', 'between:0,'.self::MAX_DAILY_KCAL]`;
    - `$filas` se arma recorriendo lo validado, con este texto literal para PHPStan nivel 8:
      ```php
      /** @var list<array{date: string, steps: int|string, kcal: int|string|null}> $dias */
      $dias = $data['days'];
      ```
      y de cada `$dia` toma solo `'recorded_at' => $dia['date']`, `'steps' => (int) $dia['steps']` y `'kcal' => $dia['kcal'] === null ? null : (int) $dia['kcal']` (la regla `integer` acepta `"4000"`: se convierte antes del `upsert`), con `user_id => $this->patient($request)->id`;
    - en una `DB::transaction`, un `DB::table('calify_daily_activity')->upsert($filas, ['user_id', 'recorded_at'], ['steps', 'kcal', 'source', 'updated_at'])` con una fila por día (`user_id` del paciente, `recorded_at`, `steps`, `walk_minutes => 0`, `kcal`, `source => 'health-connect'`, `created_at`, `updated_at`): en un día existente no se toca `walk_minutes`;
    - devuelve `ApiResponse::ok(['imported' => count($filas)])` (mensaje por omisión `'OK'`).
  - el comentario de `:60-62` pasa a, literal: «`DB::table` en dos puntos: el incremento atómico de `activity` y el `upsert` de `dailyTotal`; ninguno pasa por el modelo para no depender de `$fillable`.»;
  - comentario corto encima de `dailyTotal`: por qué es otra ruta (totales, no deltas; el reloj ya sumó), por qué reemplaza, y que `kcal` es `TotalCaloriesBurnedRecord` del día.
- `app/Http/Controllers/Api/V1/AccountController.php`, `export` (`:75-80`): cada día agrega `'kcal' => $day->kcal,` y `'source' => $day->source,` después de `walkMinutes`.
- `routes/api.php`, dentro del grupo `calify.consent`, justo después de `health.activity` (`:178-180`):
  ```php
  Route::post('/health/activity/daily-total', [HealthController::class, 'dailyTotal'])
      ->middleware(['throttle:10,1,calify-activity-import', 'calify.legacy-write'])
      ->name('health.activity.daily-total');
  ```
- `README.md`, tabla de rutas (`:129-150`), después de la fila de `/health/activity` (`:140`): `| POST | \`/health/activity/daily-total\` | sesión, 10/min | \`{ imported }\` |`.
- `docs/CAMBIOS-DE-CONTRATO-PWA.md` (va del más nuevo al más viejo): entrada nueva **justo antes** de `## 2026-11-22 — Beta cerrada…` (`:6`), con el encabezado `## 2026-12-06 — Importación diaria de Health Connect (apagada)`, un ejemplo JSON del cuerpo y de la respuesta (`{"success":true,"data":{"imported":2},"message":"OK"}`), un bloque **«Qué debe hacer la PWA:»** como los de `:6` y `:31` (mandar totales del día, no deltas; enviar siempre la clave `kcal`, `null` si no hay dato; tratar el 404 como «función no disponible» sin reintentar), y además el cuerpo, los topes, la ventana de fechas (hoy−31 a hoy+1), que `kcal` es obligatoria aunque sea `null`, que nace apagada (404), y los campos nuevos `kcal` y `source` (`manual`, `health-connect` o `mixto`) en `/me/export` y `calories` en `/health/dashboard`.
- `CHANGELOG.md`: en `## Sin publicar`, al final de la primera lista (después de la línea `- Devolución pendiente: …`), la línea exacta:
  ```text
  - Actividad: `POST /api/v1/health/activity/daily-total` importa los totales diarios de Health Connect (hasta 30 días) y el panel muestra las calorías.
  ```

Cada línea de los bloques «Rojo» y «Verificación» se registra envuelta en `verificar.sh`, como dice «Cómo se registra la evidencia» (por ejemplo, `bash $S/verificar.sh hc-actividad-diaria 1 --rojo '<la línea>'`); `carga-segura` va dentro, nunca en lugar de `verificar.sh`.

**Rojo** (antes del código; debe fallar):
```
~/bin/carga-segura hc-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_hc tests/Feature/Calify/ImportacionDiariaDeActividadTest.php
```

**Verificación** (en este orden: Pint con arreglo, pruebas, `pint --test`, PHPStan):
```
~/bin/carga-segura hc-1-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint app/Http/Controllers/Api/V1/HealthController.php app/Http/Controllers/Api/V1/AccountController.php tests/Feature/Calify/RlsDeExtremoAExtremoTest.php tests/Feature/Calify/IsolationTest.php config/features.php app/Models/DailyActivity.php routes/api.php database/migrations/2026_12_07_000001_add_kcal_and_source_to_calify_daily_activity.php tests/Feature/Calify/ImportacionDiariaDeActividadTest.php tests/Feature/Calify/VaultCoexistenceTest.php
~/bin/carga-segura hc-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_hc tests/Feature/Calify/ImportacionDiariaDeActividadTest.php tests/Feature/Calify/HealthEndpointsTest.php tests/Feature/Calify/VaultCoexistenceTest.php tests/Feature/Calify/HealthConsentGateTest.php tests/Feature/Calify/IsolationTest.php tests/Feature/Calify/AccountPrivacyTest.php tests/Feature/Calify/RlsDeExtremoAExtremoTest.php tests/Feature/Calify/RlsPorUsuarioTest.php tests/Feature/MigracionesPortablesTest.php tests/Feature/InterruptoresDeFeaturesTest.php
~/bin/carga-segura hc-1-pint-test -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test app/Http/Controllers/Api/V1/HealthController.php app/Http/Controllers/Api/V1/AccountController.php tests/Feature/Calify/RlsDeExtremoAExtremoTest.php tests/Feature/Calify/IsolationTest.php config/features.php app/Models/DailyActivity.php routes/api.php database/migrations/2026_12_07_000001_add_kcal_and_source_to_calify_daily_activity.php tests/Feature/Calify/ImportacionDiariaDeActividadTest.php tests/Feature/Calify/VaultCoexistenceTest.php
~/bin/carga-segura hc-1-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Api/V1/HealthController.php app/Http/Controllers/Api/V1/AccountController.php app/Models/DailyActivity.php
```

**Commit:** `feat(actividad): importar los totales diarios de Health Connect sin contar dos veces y mostrar las calorías` -- `database/migrations/2026_12_07_000001_add_kcal_and_source_to_calify_daily_activity.php app/Models/DailyActivity.php app/Http/Controllers/Api/V1/HealthController.php app/Http/Controllers/Api/V1/AccountController.php routes/api.php tests/Feature/Calify/ImportacionDiariaDeActividadTest.php tests/Feature/Calify/VaultCoexistenceTest.php tests/Feature/Calify/RlsDeExtremoAExtremoTest.php tests/Feature/Calify/IsolationTest.php config/features.php README.md docs/CAMBIOS-DE-CONTRATO-PWA.md CHANGELOG.md` (los nuevos, la migración y la prueba, con `git add -- <ruta>` antes)

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura hc-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_hc_final tests/Feature/Calify tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/MigracionesPortablesTest.php
~/bin/carga-segura hc-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura hc-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura hc-rtf -- red-team-fuzzer --base 6ea5f7e .
~/bin/carga-segura hc-upd -- universal-pattern-detector --with-semgrep .
```

La suite completa corre en GitHub con `ci-github.sh` sobre el commit publicado; el PR a `develop` necesita «CI listo» en verde y la rama al día (ruleset de org 28886390).

## Fuera de alcance

- La PWA y el contenedor Android (plan `hc-android` en `calify-fit`).
- Cuentas migradas a la bóveda: siguen sin cambios (409 por `calify.legacy-write`; sus agregados van cifrados en `activity:<fecha>`).
- Que la ruta de deltas (`activity`) recalcule un día importado: sigue sumando como hoy (solo marca el día `mixto`). La fusión «si el manual es mayor, mostrar ambos» (spec §5) es del cliente.
- Peso desde Health Connect: va por la ruta existente `POST /api/v1/weight` tras la confirmación de la persona (plan de la PWA).
- El texto nuevo del consentimiento `calify-salud` que menciona Health Connect (D4, pendiente del abogado): se publica con `calify:publicar-consentimiento` cuando esté redactado.
- La supresión de los datos de salud al retirar el consentimiento (borrado diferido de la spec de consentimiento): es otro plan y es **condición para encender** la feature, junto con el texto de D4.

sellado con crítica externa: /home/cesar/ai-worktrees/calify-hc-api/.superpowers/minimax/hc-actividad-diaria/critica-otra-casa.md (Copilot cuenta 2, GPT, CRITICA: OK sobre 7e90ad7c). Revisor de la construcción: NO Codex (misma casa GPT); Gemini o Claude.

PLAN_LISTO
