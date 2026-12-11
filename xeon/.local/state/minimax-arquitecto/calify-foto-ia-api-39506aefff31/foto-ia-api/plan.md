# Plan: calorías por foto con IA en la API (consentimiento propio, compuerta de activación y estimación con proveedor falso)

Repo `calify-fit-api` (Hefesto), worktree `/home/cesar/ai-worktrees/calify-foto-ia-api`, rama `feature/claude-foto-ia-api`, base `origin/develop` 6ea5f7e. Spec: `docs/superpowers/specs/2026-12-06-calorias-por-foto-ia-design.md` (aprobada por César el 6-dic, decisiones D1 Anthropic, D2 solo con ZDR, D4 solo la imagen, D6 ~10 fotos/día y presupuesto con corte, D7 solo planes de pago). Es el **Plan 1** de su §13: ningún adaptador real llama a la red. El adaptador de Anthropic es otro plan (después de este).

**Zona sensible: sí** (datos de salud, transferencia internacional, encargado de tratamiento; Ley 21.719). No lo construye MiniMax: Codex o sonnet, y revisa otra casa.

**Depende de:** `sentry-sin-cuerpos` (mismo repo): deja `max_request_body_size => 'never'`, `send_default_pii => false` y el `before_send` que quita cuerpos, cookies y cabeceras. La spec §5.3 pide eso para esta ruta; este plan no lo repite. Construir después de que `sentry-sin-cuerpos` esté en `develop`: el **Paso 0** (antes de la Tarea 1) hace el merge normal de `origin/develop` y se detiene si falta `config/sentry.php`.

## Diagnóstico

- La foto hoy se rechaza: `app/Http/Controllers/Api/V1/MealController.php:31-41` responde 422 a todo multipart o campo `photo`, y `tests/Feature/Calify/RecordsEndpointsTest.php:183-210` lo fija. **Eso no cambia** (spec §5.1: la foto entra solo por la ruta nueva).
- El consentimiento de salud vive en `app/Support/Calify/HealthConsent.php` (`final`, finalidad y texto leídos de `config('calify.consent.*')`, `config/calify.php:50-53`), con su controlador `app/Http/Controllers/Api/V1/ConsentController.php:27-62`, su estado `app/Data/Calify/ConsentStatusData.php` (`for(User, HealthConsent)`), su middleware `app/Http/Middleware/RequireHealthConsent.php:27-41` (403 `consent_required`) y su comando `app/Console/Commands/PublishHealthConsentText.php` (`calify:publicar-consentimiento {archivo}`). La finalidad se siembra por migración (`database/migrations/2026_11_14_000001_register_calify_health_purpose.php`). Para la foto hace falta **otra** finalidad y otro texto (spec §4: no se reutiliza `calify-salud`).
- La política aprobada vigente sale de `App\Support\Legal\TextosLegales::vigenteAprobada('privacy')` (`app/Support/Legal/TextosLegales.php:31-40`), con el cuerpo en `LegalDocument::$body_md`. `legal:verificar` es `app/Console/Commands/VerificarTextosLegales.php`.
- El acceso de pago: `App\Support\Calify\Billing\Billing::access(User): BillingAccess` (`app/Support/Calify/Billing/Billing.php:106-127`), con `status` `active|trial|none` (`BillingAccess.php:15-19`).
- Rutas en `routes/api.php:141-217`; alias de middleware en `bootstrap/app.php:153-172`. Candados que una ruta nueva tiene que respetar: `tests/Feature/Calify/HealthConsentGateTest.php:22-41` (lista de exentas) y `tests/Feature/Calify/VaultCoexistenceTest.php:59-86` (toda escritura con `calify.consent` lleva `calify.legacy-write`; esta ruta **no** guarda nada, spec §2, así que entra como excepción explícita).
- GD está instalado (`Dockerfile:16`).
- **El tope del cuerpo tiene que ir antes de la puerta del gateway.** En el rol `api`, el middleware global `ExigirPuertaDelGateway` lee el cuerpo entero con `$request->getContent()` para verificar la firma (`app/Http/Middleware/ExigirPuertaDelGateway.php:102,111`), antes de cualquier middleware de ruta, y PHP acepta hasta `post_max_size = 24M` (`docker/php-seguridad.ini:20`). Por eso el tope de 1,5 MB de esta ruta va en un middleware **global** antepuesto a esa puerta (`bootstrap/app.php:58-61`), que mira solo `Content-Length` y nunca lee el cuerpo (spec §5.1: validar el tamaño antes de leerlo). El controlador conserva su verificación del largo real de los bytes.

## Decisiones del arquitecto (dentro de la spec)

- **Consentimiento:** se extrae `abstract class ConsentimientoPorFinalidad` con todo el cuerpo de `HealthConsent`; `HealthConsent` y `MealAiConsent` son `final` y solo dicen sus códigos. Así no se duplica la regla de vigencia (spec §4).
- **Activación** en una clase `App\Support\Calify\MealAi\ActivacionDeIaDeComidas` con `motivoDeBloqueo(): ?string`; el middleware y `legal:verificar` la usan. Falla cerrado.
- **Presupuesto mensual:** se cuenta en fotos enviadas al proveedor por mes, en una **tabla** (`meal_ai_monthly_usage`) con reserva atómica (un solo `UPDATE … WHERE photos < max`): una evicción o un `cache:clear` no lo reinicia. El tope diario por cuenta sí queda en caché (si se pierde, una cuenta gana a lo más unas fotos ese día, pero el presupuesto global sigue cortando), con un costo fijo por foto en configuración (`cost_per_photo_usd`, constante 0.02; el plan del adaptador lo afina). Presupuesto por omisión **0 = apagado**.
- **Tope diario:** 10 fotos por cuenta y día (D6), clave de caché con HMAC del id (no el id en claro).
- **Las fotos que cuentan** son las que llegan al proveedor: se reserva el cupo justo antes de llamarlo.
- **La salida del proveedor no se confía:** `totalKcal` lo calcula el servidor sumando los ítems validados.
- **Códigos de error:** `meal_ai_consent_required` 403, `meal_ai_disabled` 503, `meal_ai_plan_required` 403, `meal_ai_too_large` 413, `meal_ai_length_required` 411, `meal_ai_unsupported_type` 415, `meal_ai_unrecognized` 422, `meal_ai_quota` 429, `meal_ai_unavailable` 502.

## Datos de cliente: no

El plan no contiene datos de clientes ni secretos: solo valores de prueba inventados. La credencial de prueba es el literal `clave-de-prueba`.

## Docker permitido

Solo `./tools/dev/test-aislado.sh` y `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint), y en la Tarea 3 un `docker run --rm` de la imagen fijada `dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:0b064e…` (la del `Dockerfile:193`) solo para `frankenphp validate` del Caddyfile y para `tests/caddy/limite.sh` (un único `docker run --rm` que levanta Caddy dentro del mismo contenedor), siempre envueltos en `~/bin/carga-segura` y de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Entorno

`vendor/` ya está en el worktree (copiado por el arquitecto, `composer.lock` idéntico). No se instala ni se cambia nada en `vendor/`. Antes del código, leer `.ai/rules/index.md` y las reglas que cubran lo que se toca (al menos `.ai/rules/configuracion.md`, `.ai/rules/tests.md`, `.ai/rules/octane.md` y `.ai/rules/proxies-y-limites-por-ip.md`). Octane: nada de estado en propiedades estáticas; la foto vive solo en variables locales de la petición.

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez:

- **Rojos:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api <N> --rojo '<comando>'`.
- **Verificaciones:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca detener ni repetir a medias un `verificar.sh`.
- Orden: (a) crear la prueba; (b) registrar el rojo; (c) el código; (d) registrar la verificación; (e) commit.
- Los archivos nuevos se agregan con `git add -- <rutas nuevas>` antes del commit (`git commit --only` no acepta rutas sin seguimiento).
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español, sin atribución a IA, con los hooks normales (prohibido saltarlos u omitirlos por variable). Nunca rutas de `.superpowers/` en un commit.

## Patrones de diseño (Refactoring Guru)

- **Template Method** (https://refactoring.guru/design-patterns/template-method) en `ConsentimientoPorFinalidad`: la clase base fija el algoritmo (vigencia, otorgar, retirar, historial) y las subclases solo dicen qué finalidad y qué texto. Regla de conveniencia: «úsalo cuando varias clases tienen casi el mismo algoritmo con diferencias menores»; aquí son dos consentimientos idénticos salvo los códigos.
- **Strategy** (https://refactoring.guru/design-patterns/strategy) en `MealPhotoEstimator`: el proveedor se elige por configuración y las pruebas usan `FakeMealPhotoEstimator`. Regla: «úsalo cuando quieras usar distintas variantes de un algoritmo y poder cambiarlas en tiempo de ejecución»; aquí el proveedor (falso en pruebas, Anthropic en el plan siguiente).

## Paso 0: la dependencia `sentry-sin-cuerpos` tiene que estar en la base (antes de la Tarea 1)

Antes de crear cualquier prueba, el constructor corre, en el worktree:
```
git fetch origin
git merge --no-edit origin/develop
test -f config/sentry.php
```
Merge normal, nunca rebase. Si el merge tiene conflictos o `test -f config/sentry.php` falla, el constructor no sigue: escribe `bloqueo.md` con «falta sentry-sin-cuerpos en develop» (o el conflicto literal) y se detiene. Este paso no se registra con `verificar.sh` (no es una prueba).

## Tarea 1: consentimiento separado para la IA de comidas

**Ayudantes de prueba** (agregar al final de `tests/Pest.php`, literal):

```php
/*
|--------------------------------------------------------------------------
| IA de comidas
|--------------------------------------------------------------------------
*/

/** Texto vigente del consentimiento de IA de comidas; si no hay, publica uno que nombra al proveedor de prueba. */
function textoDeConsentimientoIa(string $contenido = 'Consentimiento IA de comidas: la foto se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto.'): TextoInformativo
{
    return app(\App\Support\Calify\MealAiConsent::class)->currentText()
        ?? app(Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), $contenido);
}

/** Deja a la persona con el consentimiento de IA de comidas vigente (además del de salud). */
function consentirIa(User $user): void
{
    app(\App\Support\Calify\MealAiConsent::class)->grant($user, (int) textoDeConsentimientoIa()->getKey(), '203.0.113.7');
}
```

**Prueba de aceptación** (crear `tests/Feature/Calify/MealAi/ConsentimientoIaDeComidasTest.php`, literal):

```php
<?php

use App\Models\User;
use App\Support\Calify\HealthConsent;
use App\Support\Calify\MealAiConsent;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-12-07 12:00:00', config('app.timezone')));
    $this->user = User::factory()->create(['name' => 'Ana']);
    consentir($this->user);
});

it('la finalidad propia de la IA de comidas existe y es distinta de la de salud', function () {
    $finalidad = app(MealAiConsent::class)->purpose();

    expect($finalidad)->not->toBeNull()
        ->and($finalidad?->codigo)->toBe('calify-foto-ia')
        ->and($finalidad?->base_licitud)->toBe('consentimiento')
        ->and($finalidad?->excepcion_dato_sensible)->toBe('consentimiento_expreso')
        ->and((bool) $finalidad?->es_accesoria)->toBeTrue()
        ->and((bool) $finalidad?->admite_nna)->toBeFalse()
        ->and($finalidad?->getKey())->not->toBe(app(HealthConsent::class)->purpose()?->getKey());
});

it('otorgar la IA de comidas no otorga salud y viceversa', function () {
    $sinNada = User::factory()->create();
    consentirIa($sinNada);

    expect(app(MealAiConsent::class)->isActive($sinNada))->toBeTrue()
        ->and(app(HealthConsent::class)->isActive($sinNada))->toBeFalse()
        ->and(app(MealAiConsent::class)->isActive($this->user))->toBeFalse();
});

it('GET, POST y DELETE /consent/meal-ai siguen el mismo contrato que /consent', function () {
    $texto = textoDeConsentimientoIa();

    $this->actingAs($this->user)->getJson('/api/v1/consent/meal-ai')
        ->assertOk()
        ->assertJsonPath('data.active', false)
        ->assertJsonPath('data.purpose', 'calify-foto-ia')
        ->assertJsonPath('data.text.id', $texto->getKey());

    $this->actingAs($this->user)->postJson('/api/v1/consent/meal-ai', ['textId' => $texto->getKey(), 'accepted' => true, 'adult' => true])
        ->assertOk()->assertJsonPath('data.active', true);
    $this->actingAs($this->user)->postJson('/api/v1/consent/meal-ai', ['textId' => $texto->getKey(), 'accepted' => true, 'adult' => true])
        ->assertOk()->assertJsonPath('data.active', true);

    expect(DB::table('privacidad_consentimientos')->where('finalidad_id', app(MealAiConsent::class)->purpose()?->getKey())->count())->toBe(1);

    $this->actingAs($this->user)->deleteJson('/api/v1/consent/meal-ai')->assertOk()->assertJsonPath('data.active', false);
    expect(app(MealAiConsent::class)->isActive($this->user))->toBeFalse()
        ->and(app(HealthConsent::class)->isActive($this->user))->toBeTrue();
});

it('otorgar la IA de comidas exige declarar mayoría de edad: sin ella, 422 y no queda consentimiento (la finalidad no admite NNA)', function (array $cuerpo) {
    $texto = textoDeConsentimientoIa();

    $this->actingAs($this->user)->postJson('/api/v1/consent/meal-ai', array_merge(['textId' => $texto->getKey(), 'accepted' => true], $cuerpo))
        ->assertStatus(422)->assertJsonValidationErrors('adult');
    expect(app(MealAiConsent::class)->isActive($this->user))->toBeFalse();
})->with([
    'sin el campo' => [[]],
    'false' => [['adult' => false]],
    'texto' => [['adult' => 'sí']],
]);

it('la declaración de mayoría de edad queda en la evidencia del consentimiento de IA, y la de salud no la lleva', function () {
    $texto = textoDeConsentimientoIa();

    $this->actingAs($this->user)->postJson('/api/v1/consent/meal-ai', ['textId' => $texto->getKey(), 'accepted' => true, 'adult' => true])->assertOk();

    $filas = DB::table('privacidad_bitacora')->where('evento', 'calify.consentimiento.aceptado_en_app')->orderBy('id')->pluck('datos')
        ->map(fn ($d) => json_decode((string) $d, true))->all();
    $deIa = array_values(array_filter($filas, fn (array $d): bool => ($d['finalidad'] ?? null) === 'calify-foto-ia'));
    $deSalud = array_values(array_filter($filas, fn (array $d): bool => ($d['finalidad'] ?? null) !== 'calify-foto-ia'));

    expect($deIa)->toHaveCount(1)
        ->and($deIa[0]['declara_mayor_de_edad'] ?? null)->toBeTrue()
        ->and($deIa[0])->not->toHaveKey('fecha_de_nacimiento');
    foreach ($deSalud as $datos) {
        expect($datos)->not->toHaveKey('declara_mayor_de_edad');
    }
});

it('un texto viejo responde 409 y sin texto publicado responde 503', function () {
    $this->actingAs($this->user)->postJson('/api/v1/consent/meal-ai', ['textId' => 999999, 'accepted' => true, 'adult' => true])
        ->assertStatus(503);

    $viejo = textoDeConsentimientoIa('Versión 1 que nombra a Anthropic PBC.');
    app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'Versión 2 que nombra a Anthropic PBC.');

    $this->actingAs($this->user)->postJson('/api/v1/consent/meal-ai', ['textId' => $viejo->getKey(), 'accepted' => true, 'adult' => true])
        ->assertStatus(409);
});

it('las rutas del consentimiento de IA llevan su tope propio', function () {
    foreach (['calify.consent.meal-ai.store', 'calify.consent.meal-ai.destroy'] as $nombre) {
        expect(Route::getRoutes()->getByName($nombre)?->gatherMiddleware())->toContain('throttle:10,1,calify-consent-meal-ai');
    }
});

it('el comando publica el texto de la IA de comidas con --finalidad y sin ella sigue publicando el de salud', function () {
    $ruta = tempnam(sys_get_temp_dir(), 'consent');
    file_put_contents($ruta, 'Texto IA que nombra a Anthropic PBC.');

    $this->artisan('calify:publicar-consentimiento', ['archivo' => $ruta, '--finalidad' => 'calify-foto-ia'])->assertSuccessful();
    expect(app(MealAiConsent::class)->currentText()?->contenido)->toBe('Texto IA que nombra a Anthropic PBC.');

    file_put_contents($ruta, 'Texto de salud nuevo.');
    $this->artisan('calify:publicar-consentimiento', ['archivo' => $ruta])->assertSuccessful();
    expect(app(HealthConsent::class)->currentText()?->contenido)->toBe('Texto de salud nuevo.');

    $this->artisan('calify:publicar-consentimiento', ['archivo' => $ruta, '--finalidad' => 'otra-cosa'])->assertFailed();
    unlink($ruta);
});
```

**Cambios en pruebas existentes** (mismo commit): en `tests/Feature/Calify/HealthConsentGateTest.php`, a `RUTAS_CALIFY_EXENTAS` (`:22-41`), después de `'calify.consent.destroy'`:
```php
    'calify.consent.meal-ai.show' => 'estado y texto del consentimiento de IA de comidas',
    'calify.consent.meal-ai.store' => 'otorgar el consentimiento de IA de comidas',
    'calify.consent.meal-ai.destroy' => 'retirar el consentimiento de IA de comidas: no puede depender de otro consentimiento',
```

**Código:**
- `config/calify.php`, clave nueva `'meal_ai' => ['consent' => ['purpose_code' => 'calify-foto-ia', 'text_code' => 'calify-consentimiento-foto-ia']]` (constantes, con comentario como el de `:47-49`). La Tarea 2 agrega el resto de `meal_ai`.
- `app/Support/Calify/ConsentimientoPorFinalidad.php`: `abstract class` con todo el cuerpo actual de `HealthConsent` (constructor, `purpose`, `currentText`, `isActive`, `activeRecord`, `grant`, `withdraw`, `history`, `recordsOf`), donde `purpose()` usa `$this->codigoDeFinalidad()` y `currentText()` usa `$this->codigoDeTexto()`; declara `abstract public function codigoDeFinalidad(): string;` y `abstract public function codigoDeTexto(): string;`. Conserva los comentarios del original.
- `app/Support/Calify/HealthConsent.php`: `final class HealthConsent extends ConsentimientoPorFinalidad` con solo los dos métodos (`config('calify.consent.purpose_code')`, `config('calify.consent.text_code')`) y su docblock.
- `app/Support/Calify/MealAiConsent.php`: `final class MealAiConsent extends ConsentimientoPorFinalidad` con `config('calify.meal_ai.consent.purpose_code')` y `config('calify.meal_ai.consent.text_code')`.
- `grant` de `ConsentimientoPorFinalidad` gana un último parámetro opcional `array $declaraciones = []` (solo claves `string` y valores `bool`), que se suma tal cual a los datos de la evidencia `calify.consentimiento.aceptado_en_app` (`HealthConsent.php:110-115` hoy). `MealAiConsentController::store` pasa `['declara_mayor_de_edad' => true]`; salud no pasa nada (su evidencia queda igual, `tests/Feature/Calify/HealthConsentServiceTest.php:97-99`). No se guarda fecha de nacimiento ni edad.
- `app/Data/Calify/ConsentStatusData.php`: `for(User $user, ConsentimientoPorFinalidad $consent)` y `purpose: $consent->codigoDeFinalidad()`.
- `app/Http/Controllers/Api/V1/AccountController.php`, `export` (`:58,101-102`): junto a la clave del historial de salud, agregar `'mealAiConsents'` con `app(MealAiConsent::class)->history($user)` mapeado igual con `ConsentRecordData` (derecho de acceso, Ley 21.719: el historial del consentimiento de IA es dato de la persona).
- `tests/Feature/Calify/ConsentAccountRightsTest.php`: prueba nueva «la exportación incluye el historial del consentimiento de IA de comidas»: `consentirIa($user)` y `getJson('/api/v1/me/export')->assertOk()->assertJsonCount(1, 'data.mealAiConsents')`; con una segunda persona que también consiente, el conteo de la primera sigue en 1.
- Migración `database/migrations/2026_12_07_000010_register_calify_meal_ai_purpose.php`: igual que la de salud, con `codigo` `config('calify.meal_ai.consent.purpose_code')`, `nombre` «Estimación de calorías por foto con IA», `descripcion` «Enviar la foto de una comida a un proveedor de IA externo para estimar calorías; la foto no se guarda.», `base_licitud` `consentimiento`, `excepcion_dato_sensible` `consentimiento_expreso`, `es_accesoria` true, `admite_nna` false, `categorias_datos` `["salud"]`. `down()` vacío con el mismo porqué.
- `app/Http/Controllers/Api/V1/MealAiConsentController.php`: copia de `ConsentController` con `MealAiConsent` (mismos tres métodos y contrato), con una diferencia: `store` valida además `'adult' => ['required', 'accepted']` antes de tocar nada (la finalidad se registra con `admite_nna = false`; la PWA muestra la casilla «Declaro ser mayor de 18 años»). El registro también exige la declaración (Tarea 4, decisión de César del 9-dic); esta casilla la vuelve a pedir para esta finalidad, sin verificación documental.
- `app/Http/Middleware/RequireMealAiConsent.php`: como `RequireHealthConsent`, con `MealAiConsent` y `ApiResponse::error('meal_ai_consent_required', 'Activa la IA de comidas para estimar con foto.', 403)`. Alias `calify.consent.meal-ai` en `bootstrap/app.php` junto a `calify.consent`.
- `routes/api.php`, en el grupo de `:141`, después de las tres rutas `/consent` (`:158-164`):
  ```php
  Route::get('/consent/meal-ai', [MealAiConsentController::class, 'show'])->name('consent.meal-ai.show');
  Route::post('/consent/meal-ai', [MealAiConsentController::class, 'store'])
      ->middleware('throttle:10,1,calify-consent-meal-ai')
      ->name('consent.meal-ai.store');
  Route::delete('/consent/meal-ai', [MealAiConsentController::class, 'destroy'])
      ->middleware('throttle:10,1,calify-consent-meal-ai')
      ->name('consent.meal-ai.destroy');
  ```
- `app/Console/Commands/PublishHealthConsentText.php`: firma `calify:publicar-consentimiento {archivo : …} {--finalidad=calify-salud : calify-salud o calify-foto-ia}`; `handle` resuelve `HealthConsent` o `MealAiConsent` según la opción (otro valor: error y `FAILURE`) y publica con `$consent->codigoDeTexto()`. El mensaje de `:50` («Falta la finalidad de salud…») pasa a, literal: `"Falta la finalidad {$consent->codigoDeFinalidad()} en el registro de tratamiento: corre las migraciones."`; los demás mensajes no cambian de sentido.

**Rojo:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 1 --rojo '~/bin/carga-segura foto-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/MealAi/ConsentimientoIaDeComidasTest.php'
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 1 '~/bin/carga-segura foto-1-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint app/Support/Calify app/Data/Calify/ConsentStatusData.php app/Http/Controllers/Api/V1/MealAiConsentController.php app/Http/Middleware/RequireMealAiConsent.php app/Console/Commands/PublishHealthConsentText.php app/Http/Controllers/Api/V1/AccountController.php config/calify.php routes/api.php bootstrap/app.php database/migrations/2026_12_07_000010_register_calify_meal_ai_purpose.php tests/Pest.php tests/Feature/Calify/MealAi tests/Feature/Calify/HealthConsentGateTest.php tests/Feature/Calify/ConsentAccountRightsTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 1 '~/bin/carga-segura foto-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/MealAi tests/Feature/Calify/HealthConsentGateTest.php tests/Feature/Calify/ConsentEndpointsTest.php tests/Feature/Calify/ConsentAccountRightsTest.php tests/Feature/Calify/VaultCoexistenceTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 1 '~/bin/carga-segura foto-1-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Calify app/Data/Calify/ConsentStatusData.php app/Http/Controllers/Api/V1/MealAiConsentController.php app/Http/Middleware/RequireMealAiConsent.php app/Console/Commands/PublishHealthConsentText.php app/Http/Controllers/Api/V1/AccountController.php'
```
Si `tests/Feature/Calify/ConsentEndpointsTest.php` no existe con ese nombre, se usa el archivo de pruebas que cubre `/api/v1/consent` (buscar `'/api/v1/consent'` en `tests/Feature/Calify`), sin cambiarlo.

**Commit:** `feat(privacidad): consentimiento propio y revocable para la IA de comidas, separado del de salud` -- los archivos de esta tarea (nuevos con `git add` antes).

## Tarea 2: la IA de comidas solo se enciende con proveedor declarado, ZDR, presupuesto y plan de pago

**Ayudante de prueba** (agregar al final de `tests/Pest.php`, literal):

```php
/** Deja todo listo para que la IA de comidas funcione con el proveedor falso y la persona en un plan de pago. */
/** Idempotente: se puede llamar varias veces con la misma persona (legal_documents y billing_subscriptions tienen únicos). */
function activarIaDeComidas(User $user, ?\Tests\Support\MealAi\FakeMealPhotoEstimator $falso = null): \Tests\Support\MealAi\FakeMealPhotoEstimator
{
    config([
        'calify.meal_ai.provider' => 'anthropic',
        'calify.meal_ai.providers.anthropic.api_key' => 'clave-de-prueba',
        'calify.meal_ai.zdr' => true,
        'calify.meal_ai.monthly_budget_usd' => 10.0,
    ]);
    \App\Models\LegalDocument::query()->where('kind', 'privacy')->where('version', 'v901')->exists()
        || documentoLegal('privacy', 'v901', true, "# Política\n\nLa foto de la IA de comidas se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto.");
    if (! app(\App\Support\Calify\MealAiConsent::class)->isActive($user)) {
        consentirIa($user);
    }
    // Aprobación explícita (dueño + abogado) de ESTOS textos exactos: la función se enciende solo con ellos.
    config([
        'calify.meal_ai.approved_texts.privacy_sha256' => hash('sha256', (string) app(\App\Support\Legal\TextosLegales::class)->vigenteAprobada('privacy')?->body_md),
        'calify.meal_ai.approved_texts.consent_sha256' => hash('sha256', (string) app(\App\Support\Calify\MealAiConsent::class)->currentText()?->contenido),
    ]);
    $plan = \App\Models\BillingPlan::query()->where('code', 'mensual')->first() ?? planDeCobro();
    $user->billingSubscription()->updateOrCreate([], ['plan_id' => $plan->id, 'current_period_starts_at' => now(), 'current_period_ends_at' => now()->addMonth()]);
    $falso ??= new \Tests\Support\MealAi\FakeMealPhotoEstimator;
    app()->instance(\App\Support\Calify\MealAi\MealPhotoEstimator::class, $falso);

    return $falso;
}
```

**Prueba de aceptación** (crear `tests/Feature/Calify/MealAi/ActivacionIaDeComidasTest.php`, literal):

```php
<?php

use App\Models\User;
use App\Support\Calify\MealAi\ActivacionDeIaDeComidas;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-12-07 12:00:00', config('app.timezone')));
    $this->user = User::factory()->create(['name' => 'Ana']);
    consentir($this->user);
    $this->falso = activarIaDeComidas($this->user);
});

it('con todo en regla no hay motivo de bloqueo', function () {
    expect(app(ActivacionDeIaDeComidas::class)->motivoDeBloqueo())->toBeNull();
});

it('cada condición que falta bloquea con su motivo', function (Closure $romper, string $motivo) {
    $romper();

    expect(app(ActivacionDeIaDeComidas::class)->motivoDeBloqueo())->toBe($motivo);
})->with([
    'sin proveedor' => [fn () => config(['calify.meal_ai.provider' => null]), 'sin_proveedor'],
    'proveedor desconocido' => [fn () => config(['calify.meal_ai.provider' => 'otro']), 'sin_proveedor'],
    'sin credencial' => [fn () => config(['calify.meal_ai.providers.anthropic.api_key' => '']), 'sin_credencial'],
    'política que no nombra al proveedor' => [fn () => documentoLegal('privacy', 'v902', true, '# Política sin proveedor'), 'politica_sin_proveedor'],
    // La vigente aprobada no nombra al proveedor; una versión posterior SIN aprobar que sí lo nombra no habilita la función.
    'política sin aprobar' => [fn () => [documentoLegal('privacy', 'v902', true, '# Política sin proveedor'), documentoLegal('privacy', 'v903', false, '# Política que nombra a Anthropic PBC')], 'politica_sin_proveedor'],
    'consentimiento que no nombra al proveedor' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'Texto sin proveedor.'), 'consentimiento_sin_proveedor'],
    // Spec §4: la política declara la retención cero; spec §3: el texto nombra proveedor, país y retención.
    'política sin el país' => [fn () => documentoLegal('privacy', 'v904', true, '# Política: la foto se envía a Anthropic PBC, con retención cero. Calify no guarda la foto.'), 'politica_sin_proveedor'],
    'política sin la retención cero' => [fn () => documentoLegal('privacy', 'v905', true, '# Política: la foto se envía a Anthropic PBC (Estados Unidos). Calify no guarda la foto.'), 'politica_sin_proveedor'],
    'política sin el no almacenamiento' => [fn () => documentoLegal('privacy', 'v906', true, '# Política: la foto se envía a Anthropic PBC (Estados Unidos), con retención cero.'), 'politica_sin_proveedor'],
    // Aprobada por error (su huella está en la configuración): la guarda de contradicciones la bloquea igual.
    'política que se contradice' => [function () {
        $texto = '# Política: la foto se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto. Aunque, en verdad, Calify guarda la foto 30 días.';
        documentoLegal('privacy', 'v907', true, $texto);
        config(['calify.meal_ai.approved_texts.privacy_sha256' => hash('sha256', $texto)]);
    }, 'politica_sin_proveedor'],
    'consentimiento sin el país' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC, con retención cero. Calify no guarda la foto.'), 'consentimiento_sin_proveedor'],
    'consentimiento sin la retención cero' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC (Estados Unidos). Calify no guarda la foto.'), 'consentimiento_sin_proveedor'],
    'consentimiento sin el no almacenamiento' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC (Estados Unidos), con retención cero.'), 'consentimiento_sin_proveedor'],
    'consentimiento que niega el envío' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto. Mentira: la foto no se envía a nadie.'), 'consentimiento_sin_proveedor'],
    'consentimiento que dice que guardamos la foto' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto, pero guardamos la foto en un respaldo.'), 'consentimiento_sin_proveedor'],
    // Las tres frases están, pero el texto no es el aprobado: no enciende (aprobación explícita por huella).
    'consentimiento no aprobado que dice que el proveedor conserva la imagen' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto. Anthropic conserva la imagen durante 30 días.'), 'consentimiento_sin_proveedor'],
    // Aunque alguien apruebe por error ese texto, la contradicción lo bloquea igual.
    'consentimiento aprobado por error que dice que el proveedor conserva la imagen' => [function () {
        $texto = 'La foto se envía a Anthropic PBC (Estados Unidos), con retención cero. Calify no guarda la foto. Anthropic conserva la imagen durante 30 días.';
        app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), $texto);
        config(['calify.meal_ai.approved_texts.consent_sha256' => hash('sha256', $texto)]);
    }, 'consentimiento_sin_proveedor'],
    'política vigente distinta de la aprobada' => [fn () => config(['calify.meal_ai.approved_texts.privacy_sha256' => hash('sha256', 'otra versión')]), 'politica_sin_proveedor'],
    'sin huella aprobada del consentimiento' => [fn () => config(['calify.meal_ai.approved_texts.consent_sha256' => null]), 'consentimiento_sin_proveedor'],
    'consentimiento sin retención cero de verdad' => [fn () => app(\Hefesto\Shared\Privacidad\Textos::class)->publicar((string) config('calify.meal_ai.consent.text_code'), 'La foto se envía a Anthropic PBC (Estados Unidos), sin retención cero. Calify no guarda la foto.'), 'consentimiento_sin_proveedor'],
    'sin ZDR' => [fn () => config(['calify.meal_ai.zdr' => false]), 'sin_zdr'],
    'sin presupuesto' => [fn () => config(['calify.meal_ai.monthly_budget_usd' => 0]), 'sin_presupuesto'],
    'sin adaptador del proveedor' => [fn () => app()->forgetInstance(\App\Support\Calify\MealAi\MealPhotoEstimator::class), 'sin_adaptador'],
]);

it('con un motivo de bloqueo la estimación responde 503 meal_ai_disabled y el proveedor no recibe nada', function (Closure $bloquear) {
    $bloquear();

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');
    expect($this->falso->llamadas)->toBe(0);
})->with([
    'sin ZDR' => [fn () => config(['calify.meal_ai.zdr' => false])],
    'sin huella aprobada de la política' => [fn () => config(['calify.meal_ai.approved_texts.privacy_sha256' => null])],
    'política distinta de la aprobada' => [fn () => config(['calify.meal_ai.approved_texts.privacy_sha256' => hash('sha256', 'otra')])],
    'sin huella aprobada del consentimiento' => [fn () => config(['calify.meal_ai.approved_texts.consent_sha256' => null])],
    'consentimiento distinto del aprobado' => [fn () => config(['calify.meal_ai.approved_texts.consent_sha256' => hash('sha256', 'otro')])],
    'sin presupuesto' => [fn () => config(['calify.meal_ai.monthly_budget_usd' => 0])],
    'sin proveedor' => [fn () => config(['calify.meal_ai.provider' => null])],
]);

it('una cuenta en prueba gratuita o sin plan recibe 403 meal_ai_plan_required y no llega al proveedor', function () {
    $this->user->billingSubscription()->delete();

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(403)->assertJsonPath('code', 'meal_ai_plan_required');

    $this->travel(60)->days();
    enviarFoto($this, $this->user->refresh(), jpegConExif())->assertStatus(403)->assertJsonPath('code', 'meal_ai_plan_required');
    expect($this->falso->llamadas)->toBe(0);
});

it('sin el consentimiento de IA responde 403 meal_ai_consent_required, aunque tenga el de salud', function () {
    app(\App\Support\Calify\MealAiConsent::class)->withdraw($this->user);

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(403)->assertJsonPath('code', 'meal_ai_consent_required');
    expect($this->falso->llamadas)->toBe(0);
});

it('sin el consentimiento de salud responde 403 consent_required', function () {
    app(\App\Support\Calify\HealthConsent::class)->withdraw($this->user);

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(403)->assertJsonPath('code', 'consent_required');
    expect($this->falso->llamadas)->toBe(0);
});

it('legal:verificar avisa cuando la IA está configurada y la política no nombra al proveedor', function () {
    documentoLegal('privacy', 'v902', true, '# Política sin proveedor');

    $this->artisan('legal:verificar')->expectsOutputToContain('IA de comidas activada sin proveedor declarado en la política')->assertSuccessful();
});

it('legal:verificar avisa aunque además falte la credencial', function () {
    config(['calify.meal_ai.providers.anthropic.api_key' => '']);
    documentoLegal('privacy', 'v902', true, '# Política sin proveedor');

    $this->artisan('legal:verificar')->expectsOutputToContain('IA de comidas activada sin proveedor declarado en la política')->assertSuccessful();
});

it('en producción legal:verificar además deja el aviso de la IA en el log, con los motivos', function () {
    app()->detectEnvironment(fn () => 'production');
    \Illuminate\Support\Facades\Log::spy();
    documentoLegal('privacy', 'v902', true, '# Política sin proveedor');

    $this->artisan('legal:verificar')->assertSuccessful();

    \Illuminate\Support\Facades\Log::shouldHaveReceived('warning')
        ->with('IA de comidas activada sin proveedor declarado.', ['motivos' => ['politica_sin_proveedor']])
        ->once();
});

it('legal:verificar no avisa de la IA si no hay proveedor configurado', function () {
    config(['calify.meal_ai.provider' => null]);
    documentoLegal('privacy', 'v902', true, '# Política sin proveedor');

    $this->artisan('legal:verificar')->doesntExpectOutputToContain('IA de comidas')->assertSuccessful();
});
```

Las funciones `enviarFoto` y `jpegConExif` (literal, abajo, en «Ayudantes de la Tarea 3») se agregan a `tests/Pest.php` **SOLO en esta tarea**, porque esta prueba las usa; la Tarea 3 no toca `tests/Pest.php` (pegarlas dos veces las redeclara y la suite cae con error fatal). La ruta de la Tarea 3 todavía no existe al registrar el rojo de esta tarea: el rojo falla, como corresponde. Para el **verde** de esta tarea se crea la ruta con un controlador mínimo que responde 501 tras pasar los middleware (la Tarea 3 lo completa); las pruebas de esta tarea no llegan al controlador.

**Código:**
- `config/calify.php`, `meal_ai` completo (todo constante salvo lo marcado con `env`):
  ```php
  'meal_ai' => [
      'provider' => env('CALIFY_MEAL_AI_PROVIDER'),            // D1: solo 'anthropic'
      'zdr' => (bool) env('CALIFY_MEAL_AI_ZDR', false),         // D2: retención cero aprobada por escrito
      // Aprobación explícita de los textos exactos (sha256 del body_md de la política vigente y del
      // contenido del consentimiento vigente), que fija el dueño tras la revisión del abogado.
      'approved_texts' => [
          'privacy_sha256' => env('CALIFY_MEAL_AI_PRIVACY_SHA256'),
          'consent_sha256' => env('CALIFY_MEAL_AI_CONSENT_SHA256'),
      ],
      'monthly_budget_usd' => (float) env('CALIFY_MEAL_AI_MONTHLY_BUDGET_USD', 0), // 0 = apagado
      'cost_per_photo_usd' => 0.02,
      'daily_limit' => 10,                                      // D6
      'max_bytes' => 1572864,
      'max_pixels' => 16000000,                                 // GD truecolor ~4 B/píxel: 16 MP ≈ 64 MB por decodificación (Octane)
      'max_side' => 1024,
      'timeout_seconds' => 20,
      'consent' => ['purpose_code' => 'calify-foto-ia', 'text_code' => 'calify-consentimiento-foto-ia'],
      'providers' => [
          'anthropic' => ['legal_name' => 'Anthropic PBC', 'country' => 'Estados Unidos', 'api_key' => env('CALIFY_MEAL_AI_ANTHROPIC_KEY')],
      ],
  ],
  ```
  con un comentario arriba: qué enciende cada condición y que la credencial llega SOLO como archivo (como Webpay, `config/calify.php:78-80`): `SecretosDeArchivo` llena `CALIFY_MEAL_AI_ANTHROPIC_KEY` desde `CALIFY_MEAL_AI_ANTHROPIC_KEY_FILE`. `.env.example` gana, sin secretos, las líneas activas `CALIFY_MEAL_AI_PROVIDER=`, `CALIFY_MEAL_AI_ZDR=false` y `CALIFY_MEAL_AI_MONTHLY_BUDGET_USD=0`, `CALIFY_MEAL_AI_PRIVACY_SHA256=` y `CALIFY_MEAL_AI_CONSENT_SHA256=`; `CALIFY_MEAL_AI_ANTHROPIC_KEY_FILE=/run/secrets/calify_meal_ai_anthropic_key` va **solo dentro de un comentario** («solo como archivo»), como Webpay y el gateway (`.env.example:276-279`, `:296-297`): una línea activa haría abortar el arranque (`SecretosDeArchivo.php:41-43`) porque `composer.json:74` copia `.env.example` a `.env`. **Nunca** una línea `CALIFY_MEAL_AI_ANTHROPIC_KEY=`.
- `app/Support/Calify/MealAi/ActivacionDeIaDeComidas.php` (`final`, inyecta `TextosLegales`, `MealAiConsent` y `PresupuestoDeIaDeComidas`): `motivoDeBloqueo(): ?string` devuelve, en este orden, el primer motivo que aplique: `sin_proveedor` (provider vacío o no presente en `providers`), `sin_credencial` (`api_key` vacía), `politica_sin_proveedor` (`vigenteAprobada('privacy')` nula, o `approved_texts.privacy_sha256` vacía o distinta —`hash_equals`— de `hash('sha256', $body_md)`, o su `body_md` no contiene **las tres** declaraciones canónicas, o contiene alguna frase que las contradice), `consentimiento_sin_proveedor` (texto vigente nulo o su `contenido` falla la misma regla contra `approved_texts.consent_sha256`). **La condición que manda es la aprobación explícita del texto exacto** (su huella en configuración, fijada por el dueño tras el abogado); las frases son una segunda guarda mecánica. Las declaraciones canónicas, armadas desde la configuración del proveedor: `"se envía a {legal_name} ({country})"`, `"retención cero"` y `"Calify no guarda la foto"`. Las frases que las contradicen (constante `CONTRADICCIONES`): `"no se envía"`, `"no se envia"`, `"sin retención cero"`, `"Calify guarda la foto"`, `"guardamos la foto"`, `"se guarda la foto"`, `"conserva la imagen"`, `"conserva la foto"` y `"almacena la foto"`. Todo se compara con `mb_stripos($texto, $frase) !== false` (sin distinguir mayúsculas, con UTF-8; ojo: `"Calify no guarda la foto"` no contiene `"Calify guarda la foto"`). Es una guarda mecánica: la redacción la revisa el abogado (fuera de alcance), pero un texto que omite o niega una de las tres cosas no enciende la función; `sin_zdr`, `sin_presupuesto` (`PresupuestoDeIaDeComidas::agotado()`), `sin_adaptador` (`app(MealPhotoEstimator::class) instanceof ProveedorSinAdaptador`: si alguien enciende la configuración antes del plan del adaptador, falla cerrado sin gastar cupo ni presupuesto); si nada aplica, `null`. Por eso `ProveedorSinAdaptador` y su binding en `AppServiceProvider::register()` se crean **en esta tarea** (no en la 3). Métodos `proveedor(): ?array` (la entrada de `providers`) como ayuda.
- Migración nueva `database/migrations/2026_12_07_000011_create_meal_ai_monthly_usage_table.php`: `char('month', 7)->primary()` (`AAAA-MM`), `unsignedInteger('photos')->default(0)`, `timestamps()`; `down()` la borra. Sin prefijo `calify_`: no tiene titular (es un contador global) y no lleva datos personales.
- `app/Support/Calify/MealAi/PresupuestoDeIaDeComidas.php` (`class`, **sin `final`**, con docblock que diga que queda abierta para que la prueba «un 503 por presupuesto en el paso de reserva…» pueda simularla: Mockery no simula clases `final` y el repo no trae `dg/bypass-finals`; y que cuenta en tabla para que ni una evicción ni `cache:clear` reabran el gasto). **No usa la caché.** Mes = `now()->format('Y-m')`. Compara **enteros, nunca `float`** (con 0,06 de presupuesto, `3*0.02 = 0.06000000000000001 > 0.06` cortaría antes):
  - `maxFotos(): int` = `intdiv((int) round(monthly_budget_usd * 1_000_000), max(1, (int) round(cost_per_photo_usd * 1_000_000)))`;
  - `fotosDelMes(): int` = `(int) (DB::table('meal_ai_monthly_usage')->where('month', $mes)->value('photos') ?? 0)`;
  - `agotado(): bool` = `maxFotos() <= 0` o `fotosDelMes() >= maxFotos()`; si la consulta lanza cualquier `Throwable`, `true` (falla cerrado: el middleware responde 503 `meal_ai_disabled`, no 500);
  - `reservar(): bool`: si `maxFotos() <= 0`, false; `DB::table('meal_ai_monthly_usage')->insertOrIgnore(['month' => $mes, 'photos' => 0, 'created_at' => now(), 'updated_at' => now()])`; luego `$filas = DB::table('meal_ai_monthly_usage')->where('month', $mes)->where('photos', '<', maxFotos())->increment('photos')` (un solo `UPDATE` atómico: dos peticiones a la vez no pasan las dos del tope) y devuelve `$filas === 1`. Cualquier `Throwable` de la base → `false` (falla cerrado) con `Log::warning('ia-comidas: no se pudo reservar presupuesto')` sin contexto.
- `app/Http/Middleware/RequireMealAiEnabled.php`: si `motivoDeBloqueo() !== null`, `ApiResponse::error('meal_ai_disabled', 'La estimación con foto no está disponible. Usa el buscador de alimentos.', 503)`. Alias `calify.meal-ai.enabled`.
- `app/Http/Middleware/RequirePaidPlan.php`: si `app(Billing::class)->access($user)->status !== BillingAccess::ACTIVE`, `ApiResponse::error('meal_ai_plan_required', 'La estimación con foto es parte de los planes pagados.', 403)`. Alias `calify.paid-plan`.
- Ruta en un **grupo propio, sin `calify.titular`**, dentro del mismo grupo exterior `name('calify.')` (`routes/api.php:120-122`), justo **antes** del comentario del grupo de cobros (`routes/api.php:248`). Motivo: `calify.titular` (`FijarTitularEnLaBase.php:35`) envuelve toda la petición en una transacción; la llamada al proveedor (hasta 20 s) quedaría dentro, con la conexión abierta, los incrementos de caché en tabla bloqueados hasta el final y las reservas deshechas por un rollback. Ninguna de estas compuertas lee tablas con RLS (las tablas con `FORCE ROW LEVEL SECURITY` son las `calify_*` de `2026_11_17_000001_enable_calify_row_level_security.php`; consentimientos, textos legales y suscripciones no lo son):
  ```php
  // IA de comidas: estima y NO guarda nada en el servidor. Sin calify.legacy-write (sirve también a
  // cuentas migradas a la bóveda) y sin calify.titular: la llamada al proveedor no puede quedar dentro
  // de una transacción de base de datos. Ninguna de estas compuertas lee tablas con RLS.
  Route::middleware(['auth:sanctum', 'throttle:60,1,calify-api', 'calify.gateway-session', 'calify.consent', 'calify.consent.meal-ai', 'calify.meal-ai.enabled', 'calify.paid-plan', 'throttle:6,1,calify-meal-ai'])
      ->group(function (): void {
          Route::post('/meals/photo-estimate', [MealPhotoEstimateController::class, 'estimate'])->name('meals.photo-estimate');
      });
  ```
- `app/Http/Controllers/Api/V1/MealPhotoEstimateController.php` con `estimate(Request $request): JsonResponse` que en esta tarea solo devuelve `ApiResponse::error('meal_ai_unavailable', 'Pendiente.', 501)` (la Tarea 3 lo reemplaza).
- `app/Support/Calify/MealAi/MealPhotoEstimator.php` (interfaz), `MealAiFailure.php`, `ProveedorSinAdaptador.php` (`final`, implementa la interfaz y lanza `MealAiFailure::unavailable()`) con su binding en `AppServiceProvider::register()`, y el doble de prueba `tests/Support/MealAi/FakeMealPhotoEstimator.php` (namespace `Tests\Support\MealAi`, como `Tests\Support\Billing\FakeGateway`, `tests/Pest.php:18-19`), todos ya con su forma final (ver Tarea 3), porque el ayudante y `motivoDeBloqueo()` los usan.
- `ActivacionDeIaDeComidas::incoherenciasLegales(): list<string>` evalúa **por separado** la política (`politica_sin_proveedor`) y el consentimiento (`consentimiento_sin_proveedor`), con la misma regla de las tres declaraciones, sin cortar en el primer motivo; con proveedor vacío o desconocido devuelve `[]`.
- `app/Console/Commands/VerificarTextosLegales.php`: **antes** de `if ($pendientes === [])`, si `config('calify.meal_ai.provider')` no está vacío e `incoherenciasLegales() !== []` (aunque falte la credencial u otra condición anterior), `$this->warn('IA de comidas activada sin proveedor declarado en la política o en el consentimiento.')` y, como el aviso existente (`VerificarTextosLegales.php:34-36`), `if (app()->isProduction()) Log::warning('IA de comidas activada sin proveedor declarado.', ['motivos' => $incoherencias]);` (el comando sigue saliendo `SUCCESS`, como hoy).
- `tests/Feature/Calify/VaultCoexistenceTest.php`, en `escriturasAnterioresSinCierre()` (`:59-86`): antes del `continue` de `:68`, además saltar las rutas de una constante nueva del archivo
  ```php
  /** Escrituras con compuerta de salud que NO guardan nada en el servidor: sin calify.legacy-write, con su porqué. */
  const ESCRITURAS_QUE_NO_GUARDAN = [
      'calify.meals.photo-estimate' => 'estima y no guarda: la PWA guarda el resultado cifrado en la bóveda',
  ];
  ```
  y una prueba nueva en ese archivo: `it('la excepción de escrituras que no guardan es solo la estimación por foto', fn () => expect(array_keys(ESCRITURAS_QUE_NO_GUARDAN))->toBe(['calify.meals.photo-estimate']));`.

**Rojo:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 2 --rojo '~/bin/carga-segura foto-2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/MealAi/ActivacionIaDeComidasTest.php'
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 2 '~/bin/carga-segura foto-2-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint app/Support/Calify/MealAi app/Http/Middleware/RequireMealAiEnabled.php app/Http/Middleware/RequirePaidPlan.php app/Http/Controllers/Api/V1/MealPhotoEstimateController.php app/Console/Commands/VerificarTextosLegales.php app/Providers/AppServiceProvider.php config/calify.php routes/api.php bootstrap/app.php tests/Pest.php tests/Support/MealAi tests/Feature/Calify/MealAi tests/Feature/Calify/VaultCoexistenceTest.php database/migrations/2026_12_07_000011_create_meal_ai_monthly_usage_table.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 2 '~/bin/carga-segura foto-2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/MealAi tests/Feature/Calify/VaultCoexistenceTest.php tests/Feature/Calify/HealthConsentGateTest.php tests/Feature/Legal'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 2 '~/bin/carga-segura foto-2-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Calify/MealAi app/Http/Middleware/RequireMealAiEnabled.php app/Http/Middleware/RequirePaidPlan.php app/Http/Controllers/Api/V1/MealPhotoEstimateController.php app/Console/Commands/VerificarTextosLegales.php app/Providers/AppServiceProvider.php'
```

**Commit:** `feat(ia-comidas): la estimación con foto solo se enciende con proveedor declarado, ZDR, presupuesto y plan de pago` -- los archivos de esta tarea (nuevos con `git add` antes).

## Tarea 3: `POST /api/v1/meals/photo-estimate` con el proveedor falso

**Ayudantes de la Tarea 3** (ya agregados en la Tarea 2; aquí solo como referencia, **no** se vuelven a pegar):

```php
/** JPEG válido de prueba con un segmento APP1 «Exif» que lleva GPS, marca de cámara y fecha. */
function jpegConExif(int $ancho = 64, int $alto = 48): string
{
    $imagen = imagecreatetruecolor($ancho, $alto);
    imagefilledrectangle($imagen, 0, 0, $ancho - 1, $alto - 1, (int) imagecolorallocate($imagen, 200, 120, 40));
    ob_start();
    imagejpeg($imagen, null, 90);
    $jpeg = (string) ob_get_clean();
    $carga = "Exif\0\0MM\0*GPSLatitude=-33.45 Make=TelefonoDePrueba DateTimeOriginal=2026:12:06 10:00:00";
    $app1 = "\xFF\xE1".pack('n', strlen($carga) + 2).$carga;

    return substr($jpeg, 0, 2).$app1.substr($jpeg, 2);
}

/** POST de bytes crudos a la estimación, como lo hace la PWA. */
function enviarFoto(mixed $test, User $user, string $bytes, string $tipo = 'image/jpeg', ?int $largo = null): \Illuminate\Testing\TestResponse
{
    return $test->actingAs($user)->call('POST', '/api/v1/meals/photo-estimate', [], [], [], [
        'CONTENT_TYPE' => $tipo,
        'HTTP_ACCEPT' => 'application/json',
        'CONTENT_LENGTH' => (string) ($largo ?? strlen($bytes)),
    ], $bytes);
}
```

**Forma de `MealPhotoEstimator` y del falso** (Tarea 2 los crea así; el falso vive en `tests/Support/MealAi/FakeMealPhotoEstimator.php`, namespace `Tests\Support\MealAi`):

```php
namespace App\Support\Calify\MealAi;

interface MealPhotoEstimator
{
    /**
     * Envía SOLO la imagen (JPEG recodificado) al proveedor con el prompt fijo del servidor.
     *
     * @return array<string, mixed> La respuesta del proveedor ya decodificada de JSON, sin validar.
     *
     * @throws MealAiFailure si el proveedor falla, no responde a tiempo o no entrega JSON.
     */
    public function estimate(string $jpeg): array;
}
```

`FakeMealPhotoEstimator implements MealPhotoEstimator`: constructor `public function __construct(private array|\Throwable $respuesta = ['recognized' => true, 'confidence' => 'medium', 'items' => [['name' => 'Arroz con pollo', 'grams' => 350, 'kcal' => 520, 'proteinG' => 32]]])`; propiedades públicas `public int $llamadas = 0;` y `public ?string $recibido = null;`; `estimate` guarda los bytes en `$recibido`, suma `$llamadas` y devuelve la respuesta o lanza el `Throwable`. `MealAiFailure` (`final class … extends \RuntimeException`) con constructores estáticos `unavailable()` y `unrecognized()` y mensajes fijos sin datos.

**Prueba de aceptación** (crear `tests/Feature/Calify/MealAi/EstimacionPorFotoTest.php`, literal):

```php
<?php

use App\Models\User;
use App\Support\Calify\MealAi\MealAiFailure;
use Tests\Support\MealAi\FakeMealPhotoEstimator;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Storage;
use Illuminate\Log\Events\MessageLogged;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-12-07 12:00:00', config('app.timezone')));
    $this->user = User::factory()->create(['name' => 'Ana']);
    consentir($this->user);
    $this->falso = activarIaDeComidas($this->user);
});

it('devuelve la estimación con el total calculado por el servidor, el proveedor y el descargo, sin id ni imagen', function () {
    $this->falso = activarIaDeComidas($this->user, new FakeMealPhotoEstimator([
        'recognized' => true, 'confidence' => 'high', 'totalKcal' => 1,
        'items' => [
            ['name' => 'Arroz', 'grams' => 150, 'kcal' => 195, 'proteinG' => 4],
            ['name' => 'Pollo', 'grams' => 120, 'kcal' => 198, 'proteinG' => 37],
        ],
    ]));

    enviarFoto($this, $this->user, jpegConExif())
        ->assertOk()
        ->assertExactJson(['success' => true, 'message' => 'OK', 'data' => [
            'items' => [
                ['name' => 'Arroz', 'grams' => 150, 'kcal' => 195, 'proteinG' => 4],
                ['name' => 'Pollo', 'grams' => 120, 'kcal' => 198, 'proteinG' => 37],
            ],
            'totalKcal' => 393,
            'confidence' => 'high',
            'provider' => 'Anthropic PBC',
            'disclaimer' => 'Estimación automática; puede equivocarse. Revísala antes de guardar.',
        ]]);
});

it('al proveedor le llega un JPEG recodificado, sin EXIF ni GPS, con el lado mayor en 1024 como máximo', function () {
    enviarFoto($this, $this->user, jpegConExif(2400, 1200))->assertOk();

    $recibido = (string) $this->falso->recibido;
    expect(substr($recibido, 0, 3))->toBe("\xFF\xD8\xFF")
        ->and($recibido)->not->toContain('Exif')
        ->and($recibido)->not->toContain("\xFF\xE1")
        ->and($recibido)->not->toContain('GPSLatitude')
        ->and($recibido)->not->toContain('TelefonoDePrueba');
    [$ancho, $alto] = getimagesizefromstring($recibido) ?: [0, 0];
    expect($ancho)->toBe(1024)->and($alto)->toBe(512);
});

it('el redimensionado respeta la proporción en fotos verticales y nunca agranda una foto chica', function (int $ancho, int $alto, int $anchoEsperado, int $altoEsperado) {
    enviarFoto($this, $this->user, jpegConExif($ancho, $alto))->assertOk();

    [$w, $h] = getimagesizefromstring((string) $this->falso->recibido) ?: [0, 0];
    expect([$w, $h])->toBe([$anchoEsperado, $altoEsperado]);
})->with([
    'vertical' => [1200, 2400, 512, 1024],
    'chica' => [64, 48, 64, 48],
]);

it('una foto WebP válida se acepta y al proveedor le llega como JPEG', function () {
    // Sin soporte WebP en el GD de la imagen de pruebas esta prueba FALLA (no se salta): el constructor
    // escribe bloqueo.md y no se anuncia WebP. install-php-extensions gd (Dockerfile:16) lo trae con libwebp.
    expect(function_exists('imagewebp'))->toBeTrue()
        ->and(gd_info()['WebP Support'] ?? false)->toBeTrue();
    $imagen = imagecreatetruecolor(80, 60);
    imagefilledrectangle($imagen, 0, 0, 79, 59, (int) imagecolorallocate($imagen, 40, 160, 90));
    ob_start();
    imagewebp($imagen, null, 80);
    $webp = (string) ob_get_clean();
    unset($imagen);

    enviarFoto($this, $this->user, $webp, 'image/webp')->assertOk();

    $recibido = (string) $this->falso->recibido;
    expect(substr($recibido, 0, 3))->toBe("\xFF\xD8\xFF")
        ->and(getimagesizefromstring($recibido) ?: [0, 0])->toMatchArray([0 => 80, 1 => 60]);
});

it('el tipo declarado tiene que coincidir con los bytes: WebP declarado como JPEG, o al revés, es 415', function () {
    $webp = 'RIFF'.pack('V', 30).'WEBPVP8 '.str_repeat("\0", 22);
    enviarFoto($this, $this->user, $webp, 'image/jpeg')
        ->assertStatus(415)->assertJsonPath('code', 'meal_ai_unsupported_type');
    enviarFoto($this, $this->user, jpegConExif(), 'image/webp')
        ->assertStatus(415)->assertJsonPath('code', 'meal_ai_unsupported_type');

    expect($this->falso->llamadas)->toBe(0);
});

it('rechaza lo que no es JPEG ni WebP con 415 y no llama al proveedor', function () {
    enviarFoto($this, $this->user, "\x89PNG\r\n\x1a\n".str_repeat("\0", 64), 'image/png')
        ->assertStatus(415)->assertJsonPath('code', 'meal_ai_unsupported_type');
    enviarFoto($this, $this->user, '<svg xmlns="http://www.w3.org/2000/svg"/>', 'image/jpeg')
        ->assertStatus(415)->assertJsonPath('code', 'meal_ai_unsupported_type');
    enviarFoto($this, $this->user, "\xFF\xD8\xFF".'basura', 'image/jpeg')
        ->assertStatus(415)->assertJsonPath('code', 'meal_ai_unsupported_type');
    // Cabecera JPEG válida y cuerpo cortado: GD/libjpeg emiten E_WARNING; tiene que ser 415, no 500.
    enviarFoto($this, $this->user, substr(jpegConExif(), 0, 300))
        ->assertStatus(415)->assertJsonPath('code', 'meal_ai_unsupported_type');

    expect($this->falso->llamadas)->toBe(0);
});

it('rechaza más de 1,5 MB por Content-Length y por los bytes, con 413', function () {
    enviarFoto($this, $this->user, jpegConExif(), 'image/jpeg', 1572865)
        ->assertStatus(413)->assertJsonPath('code', 'meal_ai_too_large');
    enviarFoto($this, $this->user, jpegConExif().str_repeat("\0", 1572864))
        ->assertStatus(413)->assertJsonPath('code', 'meal_ai_too_large');
    // Content-Length chico y cuerpo grande: en HTTP real no llega (Caddy corta la lectura en 1,5 MB, ver
    // la prueba de request_body); acá solo se comprueba la segunda línea del controlador.
    enviarFoto($this, $this->user, jpegConExif().str_repeat("\0", 1572864), 'image/jpeg', 100)
        ->assertStatus(413)->assertJsonPath('code', 'meal_ai_too_large');
    // Sin Content-Length (Transfer-Encoding: chunked): 411 antes de leer el cuerpo.
    $this->actingAs($this->user)->call('POST', '/api/v1/meals/photo-estimate', [], [], [], [
        'CONTENT_TYPE' => 'image/jpeg',
        'HTTP_ACCEPT' => 'application/json',
        'CONTENT_LENGTH' => '',
    ], str_repeat("\0", 1572865))->assertStatus(411)->assertJsonPath('code', 'meal_ai_length_required');

    expect($this->falso->llamadas)->toBe(0);
});

it('Caddy corta la lectura del cuerpo de esta ruta en 1,5 MB, antes de PHP, aunque Content-Length mienta', function () {
    $reglas = (string) file_get_contents(base_path('docker/caddy/estaticos.caddyfile'));

    expect($reglas)->toContain('@foto_ia_comidas path /api/v1/meals/photo-estimate')
        ->and($reglas)->toMatch('/request_body @foto_ia_comidas \{\s*max_size 1572864\s*\}/');
});

it('el tope de 1,5 MB corta en un middleware global ANTES de que la puerta del gateway lea el cuerpo, sin cuenta ni plan', function () {
    $globales = app(\Illuminate\Contracts\Http\Kernel::class)->getGlobalMiddleware();
    $tope = array_search(\App\Http\Middleware\LimitarCuerpoDeFotoDeComida::class, $globales, true);
    $puerta = array_search(\App\Http\Middleware\ExigirPuertaDelGateway::class, $globales, true);
    expect($tope)->toBeInt()->and($puerta)->toBeInt()->and($tope)->toBeLessThan($puerta);

    // Sin sesión: el corte no depende de autenticación, consentimiento ni plan.
    $sinCuenta = fn (array $servidor) => $this->call('POST', '/api/v1/meals/photo-estimate', [], [], [], array_merge([
        'CONTENT_TYPE' => 'image/jpeg',
        'HTTP_ACCEPT' => 'application/json',
    ], $servidor), 'x');
    $sinCuenta(['CONTENT_LENGTH' => '1572865'])->assertStatus(413)->assertJsonPath('code', 'meal_ai_too_large');
    $sinCuenta(['CONTENT_LENGTH' => ''])->assertStatus(411)->assertJsonPath('code', 'meal_ai_length_required');
    $sinCuenta(['CONTENT_LENGTH' => 'abc'])->assertStatus(411)->assertJsonPath('code', 'meal_ai_length_required');
    // Otra ruta con un cuerpo grande no se ve afectada por este middleware.
    $otra = $this->call('POST', '/api/v1/auth/login', [], [], [], ['CONTENT_TYPE' => 'application/json', 'HTTP_ACCEPT' => 'application/json', 'CONTENT_LENGTH' => '1572865'], '{}');
    expect($otra->status())->not->toBeIn([411, 413]);

    expect($this->falso->llamadas)->toBe(0);
});

it('rechaza una imagen de más de 16 megapíxeles antes de decodificarla', function () {
    config(['calify.meal_ai.max_pixels' => 64 * 48 - 1]);

    enviarFoto($this, $this->user, jpegConExif(64, 48))->assertStatus(413)->assertJsonPath('code', 'meal_ai_too_large');
    expect($this->falso->llamadas)->toBe(0);
});

it('si el proveedor no reconoce comida responde 422 y si falla responde 502', function () {
    activarIaDeComidas($this->user, new FakeMealPhotoEstimator(['recognized' => false, 'confidence' => 'low', 'items' => []]));
    enviarFoto($this, $this->user, jpegConExif())->assertStatus(422)->assertJsonPath('code', 'meal_ai_unrecognized');

    activarIaDeComidas($this->user, new FakeMealPhotoEstimator(MealAiFailure::unavailable()));
    enviarFoto($this, $this->user, jpegConExif())->assertStatus(502)->assertJsonPath('code', 'meal_ai_unavailable');

    activarIaDeComidas($this->user, new FakeMealPhotoEstimator(new \RuntimeException('se cortó la red')));
    enviarFoto($this, $this->user, jpegConExif())->assertStatus(502)->assertJsonPath('code', 'meal_ai_unavailable');
});

it('una respuesta del proveedor fuera del esquema responde 502: HTML en nombres, controles, topes, campos extra', function (array $respuesta) {
    activarIaDeComidas($this->user, new FakeMealPhotoEstimator($respuesta));

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(502)->assertJsonPath('code', 'meal_ai_unavailable');
})->with([
    'nombre con HTML' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => '<script>alert(1)</script>', 'grams' => 1, 'kcal' => 0, 'proteinG' => 0]]]],
    'nombre de más de 60' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => str_repeat('a', 61), 'grams' => 1, 'kcal' => 1, 'proteinG' => 0]]]],
    'nombre con control' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => "Pan\u{0007}", 'grams' => 1, 'kcal' => 1, 'proteinG' => 0]]]],
    'gramos sobre 3000' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => 'Pan', 'grams' => 3001, 'kcal' => 1, 'proteinG' => 0]]]],
    'kcal sobre 5000' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => 'Pan', 'grams' => 1, 'kcal' => 5001, 'proteinG' => 0]]]],
    'kcal negativa' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => 'Pan', 'grams' => 1, 'kcal' => -1, 'proteinG' => 0]]]],
    'proteína sobre 500' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => 'Pan', 'grams' => 1, 'kcal' => 1, 'proteinG' => 501]]]],
    'más de 12 ítems' => [['recognized' => true, 'confidence' => 'high', 'items' => array_fill(0, 13, ['name' => 'Pan', 'grams' => 1, 'kcal' => 1, 'proteinG' => 0])]],
    'confianza inventada' => [['recognized' => true, 'confidence' => 'total', 'items' => [['name' => 'Pan', 'grams' => 1, 'kcal' => 1, 'proteinG' => 0]]]],
    'campo extra' => [['recognized' => true, 'confidence' => 'high', 'items' => [['name' => 'Pan', 'grams' => 1, 'kcal' => 1, 'proteinG' => 0, 'url' => 'https://ejemplo.test']]]],
    'reconocido sin ítems' => [['recognized' => true, 'confidence' => 'high', 'items' => []]],
    'sin recognized' => [['confidence' => 'high', 'items' => [['name' => 'Pan', 'grams' => 1, 'kcal' => 1, 'proteinG' => 0]]]],
]);

it('el tope diario es de 10 fotos por cuenta y la undécima responde 429 sin llamar al proveedor', function () {
    foreach (range(1, 10) as $i) {
        enviarFoto($this, $this->user, jpegConExif())->assertOk();
        if ($i % 5 === 0) {
            $this->travel(2)->minutes();
        }
    }

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(429)->assertJsonPath('code', 'meal_ai_quota');
    expect($this->falso->llamadas)->toBe(10);

    $this->travelTo(Carbon::parse('2026-12-08 08:00:00', config('app.timezone')));
    enviarFoto($this, $this->user, jpegConExif())->assertOk();
});

it('al agotar el presupuesto del mes la función se apaga para todos hasta el mes siguiente', function () {
    config(['calify.meal_ai.monthly_budget_usd' => 0.04, 'calify.meal_ai.cost_per_photo_usd' => 0.02]);
    $beto = User::factory()->create(['name' => 'Beto']);
    consentir($beto);
    activarIaDeComidas($beto, $this->falso);
    config(['calify.meal_ai.monthly_budget_usd' => 0.04]);

    enviarFoto($this, $this->user, jpegConExif())->assertOk();
    enviarFoto($this, $beto, jpegConExif())->assertOk();
    enviarFoto($this, $this->user, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');
    enviarFoto($this, $beto, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');
    expect($this->falso->llamadas)->toBe(2);

    $this->travelTo(Carbon::parse('2027-01-01 09:00:00', config('app.timezone')));
    $this->user->billingSubscription()->update(['current_period_ends_at' => now()->addMonth()]);
    enviarFoto($this, $this->user, jpegConExif())->assertOk();
});

it('un 503 por presupuesto en el paso de reserva no gasta el cupo diario de la persona', function () {
    config(['calify.meal_ai.monthly_budget_usd' => 0.02, 'calify.meal_ai.cost_per_photo_usd' => 0.02]);
    // Otra petición ya reservó la única foto del mes después de que pasó el middleware: se simula
    // reservándola a mano y dejando que el middleware vea el presupuesto aún disponible.
    $this->mock(\App\Support\Calify\MealAi\PresupuestoDeIaDeComidas::class, function ($mock): void {
        $mock->shouldReceive('agotado')->andReturn(false);
        $mock->shouldReceive('reservar')->andReturn(false);
    });

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');

    $this->app->forgetInstance(\App\Support\Calify\MealAi\PresupuestoDeIaDeComidas::class);
    config(['calify.meal_ai.monthly_budget_usd' => 10.0]);
    foreach (range(1, 10) as $i) {
        enviarFoto($this, $this->user, jpegConExif())->assertOk();
        if ($i % 5 === 0) {
            $this->travel(2)->minutes();
        }
    }
    expect($this->falso->llamadas)->toBe(10);
});

it('el presupuesto cuenta en enteros: 0,06 USD a 0,02 por foto son exactamente 3 fotos', function () {
    config(['calify.meal_ai.monthly_budget_usd' => 0.06, 'calify.meal_ai.cost_per_photo_usd' => 0.02]);

    foreach (range(1, 3) as $i) {
        enviarFoto($this, $this->user, jpegConExif())->assertOk();
    }
    enviarFoto($this, $this->user, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');
    expect($this->falso->llamadas)->toBe(3);
});

it('si el almacén no puede contar, falla cerrado y no llama al proveedor', function (string $prefijo, int $estado, string $codigo) {
    $almacen = new class(new \Illuminate\Cache\ArrayStore, $prefijo) extends \Illuminate\Cache\Repository
    {
        public function __construct(\Illuminate\Contracts\Cache\Store $store, private string $prefijo)
        {
            parent::__construct($store);
        }

        public function increment($key, $value = 1)
        {
            return str_starts_with((string) $key, $this->prefijo) ? false : parent::increment($key, $value);
        }
    };
    app()->instance(\Illuminate\Contracts\Cache\Repository::class, $almacen);
    app()->forgetInstance(\App\Support\Calify\MealAi\CupoDiario::class);
    app()->forgetInstance(\App\Support\Calify\MealAi\PresupuestoDeIaDeComidas::class);

    enviarFoto($this, $this->user, jpegConExif())->assertStatus($estado)->assertJsonPath('code', $codigo);
    expect($this->falso->llamadas)->toBe(0);
})->with([
    'cupo diario' => ['calify-meal-ai:dia:', 429, 'meal_ai_quota'],
]);

it('vaciar la caché no reabre el presupuesto del mes: el contador vive en la base', function () {
    config(['calify.meal_ai.monthly_budget_usd' => 0.02, 'calify.meal_ai.cost_per_photo_usd' => 0.02]);

    enviarFoto($this, $this->user, jpegConExif())->assertOk();
    \Illuminate\Support\Facades\Cache::flush();
    $this->artisan('cache:clear')->assertSuccessful();
    $this->travel(1)->days();

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');
    expect($this->falso->llamadas)->toBe(1)
        ->and(\Illuminate\Support\Facades\DB::table('meal_ai_monthly_usage')->where('month', now()->format('Y-m'))->value('photos'))->toBe(1);
});

it('si la base no puede contar el presupuesto, falla cerrado y no llama al proveedor', function () {
    \Illuminate\Support\Facades\Schema::drop('meal_ai_monthly_usage');

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(503)->assertJsonPath('code', 'meal_ai_disabled');
    expect($this->falso->llamadas)->toBe(0);
});

it('el evento de Sentry de esta ruta no lleva la foto ni sus metadatos (SDK de verdad, transporte falso)', function () {
    expect(config('sentry.max_request_body_size'))->toBe('never')
        ->and(config('sentry.send_default_pii'))->toBeFalse();
    $transporte = new class implements \Sentry\Transport\TransportInterface
    {
        /** @var list<\Sentry\Event> */
        public array $eventos = [];

        public function send(\Sentry\Event $event): \Sentry\Transport\Result
        {
            $this->eventos[] = $event;

            return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success(), $event);
        }

        public function close(?int $timeout = null): \Sentry\Transport\Result
        {
            return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success());
        }
    };
    // Mismo armado que la prueba «el SDK de verdad pasa el evento por la limpieza…» de sentry-sin-cuerpos.
    $cliente = app(\Sentry\ClientBuilder::class)->setTransport($transporte)->getClient();
    $foto = jpegConExif();
    app()->instance(\Sentry\Laravel\Http\LaravelRequestFetcher::CONTAINER_PSR7_INSTANCE_KEY, new \GuzzleHttp\Psr7\ServerRequest(
        'POST',
        'https://api.calify.test/api/v1/meals/photo-estimate',
        ['Content-Type' => 'image/jpeg', 'Content-Length' => (string) strlen($foto)],
        $foto,
    ));
    $hub = \Sentry\SentrySdk::getCurrentHub();
    $original = $hub->getClient();
    try {
        $hub->bindClient($cliente);
        \Sentry\captureException(MealAiFailure::unavailable());
    } finally {
        $hub->bindClient($original ?? new \Sentry\Client(new \Sentry\Options, new class implements \Sentry\Transport\TransportInterface
        {
            public function send(\Sentry\Event $event): \Sentry\Transport\Result
            {
                return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::skipped(), $event);
            }

            public function close(?int $timeout = null): \Sentry\Transport\Result
            {
                return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success());
            }
        }));
        app()->forgetInstance(\Sentry\Laravel\Http\LaravelRequestFetcher::CONTAINER_PSR7_INSTANCE_KEY);
    }

    expect($transporte->eventos)->toHaveCount(1);
    $enviado = $transporte->eventos[0];
    $todo = (string) json_encode([$enviado->getRequest(), $enviado->getExtra(), $enviado->getContexts()], JSON_UNESCAPED_UNICODE | JSON_INVALID_UTF8_SUBSTITUTE);
    expect($enviado->getRequest()['url'] ?? null)->toBe('https://api.calify.test/api/v1/meals/photo-estimate')
        ->and($enviado->getRequest())->not->toHaveKey('data')
        ->and($todo)->not->toContain('GPSLatitude')
        ->and($todo)->not->toContain('TelefonoDePrueba')
        ->and($todo)->not->toContain(base64_encode(substr($foto, 0, 48)));
});

it('sin el token CSRF de la PWA responde 419 y no llama al proveedor; con el token correcto responde 200', function () {
    $foto = jpegConExif();
    $servidor = fn (string $token): array => [
        'CONTENT_TYPE' => 'image/jpeg',
        'CONTENT_LENGTH' => (string) strlen($foto),
        'HTTP_ACCEPT' => 'application/json',
        'HTTP_ORIGIN' => CALIFY_ORIGIN,
        'HTTP_REFERER' => CALIFY_ORIGIN.'/',
        'HTTP_X_XSRF_TOKEN' => $token,
    ];

    $this->actingAs($this->user)->withSession(['_token' => CALIFY_CSRF])
        ->call('POST', '/api/v1/meals/photo-estimate', [], [], [], $servidor('otro'), $foto)
        ->assertStatus(419);
    expect($this->falso->llamadas)->toBe(0);

    // Control: el mismo pedido con el token correcto pasa (el 419 lo da el token, no otra cosa).
    $this->actingAs($this->user)->withSession(['_token' => CALIFY_CSRF])
        ->call('POST', '/api/v1/meals/photo-estimate', [], [], [], $servidor(CALIFY_CSRF), $foto)
        ->assertOk();
    expect($this->falso->llamadas)->toBe(1);
});

it('la foto no queda en ningún disco, ni en el directorio temporal, ni en los logs, ni en la base ni en la caché', function () {
    $discos = array_keys((array) config('filesystems.disks'));
    expect($discos)->toContain('local', 'public', 's3');
    foreach ($discos as $disco) {
        Storage::fake($disco);
    }
    $temporalesAntes = scandir(sys_get_temp_dir()) ?: [];
    $logs = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e) use (&$logs): void {
        $logs[] = $e->message.json_encode($e->context);
    });
    $escrito = [];
    Event::listen(\Illuminate\Database\Events\QueryExecuted::class, function (\Illuminate\Database\Events\QueryExecuted $q) use (&$escrito): void {
        $escrito[] = $q->sql."\n".implode("\n", array_filter($q->bindings, 'is_string'));
    });
    Event::listen(\Illuminate\Cache\Events\KeyWritten::class, function (\Illuminate\Cache\Events\KeyWritten $e) use (&$escrito): void {
        $escrito[] = $e->key."\n".(is_string($e->value) ? $e->value : serialize($e->value));
    });
    $foto = jpegConExif();

    enviarFoto($this, $this->user, $foto)->assertOk();
    activarIaDeComidas($this->user, new FakeMealPhotoEstimator(MealAiFailure::unavailable()));
    enviarFoto($this, $this->user, $foto)->assertStatus(502);

    // Ni la foto original ni la recodificada (todo JPEG empieza con FF D8 FF; en base64, «/9j/»).
    $persistido = implode("\n", $escrito);
    expect($persistido)->not->toContain(substr($foto, 0, 16));
    expect($persistido)->not->toContain("\xFF\xD8\xFF");
    expect($persistido)->not->toContain('/9j/');
    expect($persistido)->not->toContain(base64_encode(substr($foto, 0, 48)));

    foreach ($discos as $disco) {
        expect(Storage::disk($disco)->allFiles())->toBe([], "disco {$disco}");
    }
    expect(array_values(array_diff(scandir(sys_get_temp_dir()) ?: [], $temporalesAntes)))->toBe([]);
    $todo = implode("\n", $logs);
    expect($todo)->not->toContain(base64_encode(substr($foto, 0, 48)))
        ->and($todo)->not->toContain(substr($foto, 0, 16))
        ->and($todo)->not->toContain('TelefonoDePrueba');
});

it('la estimación solo escribe lo permitido: comparada con una petición rechazada por la misma pila, agrega a lo más el contador del mes en la base y el cupo del día en la caché', function () {
    $escrituras = function (callable $peticion): array {
        $tablas = [];
        $claves = [];
        $oyeSql = function (\Illuminate\Database\Events\QueryExecuted $q) use (&$tablas): void {
            if (preg_match('/^\s*(insert\s+into|update|delete\s+from)\s+"?([a-z_]+)"?/i', $q->sql, $m) === 1) {
                $tablas[] = strtolower($m[2]);
            }
        };
        $oyeCache = function (\Illuminate\Cache\Events\KeyWritten $e) use (&$claves): void {
            $claves[] = $e->key;
        };
        Event::listen(\Illuminate\Database\Events\QueryExecuted::class, $oyeSql);
        Event::listen(\Illuminate\Cache\Events\KeyWritten::class, $oyeCache);
        $peticion();
        Event::forget(\Illuminate\Database\Events\QueryExecuted::class);
        Event::forget(\Illuminate\Cache\Events\KeyWritten::class);

        return [array_values(array_unique($tablas)), array_values(array_unique($claves))];
    };

    // Control: misma cuenta y misma pila de middleware, rechazada en el paso 1 del controlador (415).
    [$tablasControl, $clavesControl] = $escrituras(fn () => enviarFoto($this, $this->user, jpegConExif(), 'image/png')->assertStatus(415));
    [$tablasFoto, $clavesFoto] = $escrituras(fn () => enviarFoto($this, $this->user, jpegConExif())->assertOk());

    expect(array_values(array_diff($tablasFoto, $tablasControl)))->toBe(['meal_ai_monthly_usage']);
    foreach (array_diff($clavesFoto, $clavesControl) as $clave) {
        expect($clave)->toStartWith('calify-meal-ai:dia:');
    }
});

it('el código de la estimación no tiene ninguna vía para escribir la foto a disco o a un temporal', function () {
    $archivos = array_merge(
        glob(app_path('Support/Calify/MealAi/*.php')) ?: [],
        [app_path('Http/Controllers/Api/V1/MealPhotoEstimateController.php'), app_path('Http/Middleware/LimitarCuerpoDeFotoDeComida.php')],
    );
    expect($archivos)->not->toBeEmpty();
    foreach ($archivos as $archivo) {
        $codigo = (string) file_get_contents($archivo);
        foreach (['tempnam', 'tmpfile', 'fopen', 'file_put_contents', 'move_uploaded_file', 'Storage::', 'php://temp', 'getContent(true)', 'stream_get_contents', 'sys_get_temp_dir', 'Cache::put', 'Cache::forever', '->put('] as $prohibido) {
            expect(str_contains($codigo, $prohibido))->toBeFalse("{$prohibido} en ".basename($archivo));
        }
        // imagejpeg/imagewebp solo hacia la salida (null), que se captura con ob_start.
        expect(preg_match('/image(jpeg|webp|png)\(\s*\$[a-z]+\s*,\s*(?!null)/i', $codigo))->toBe(0, basename($archivo));
    }
});

it('una excepción del proveedor que trae la credencial no la devuelve ni la registra', function () {
    $logs = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e) use (&$logs): void {
        $logs[] = $e->message.json_encode($e->context);
    });
    activarIaDeComidas($this->user, new FakeMealPhotoEstimator(new \RuntimeException('fallo con clave-de-prueba')));

    $respuesta = enviarFoto($this, $this->user, jpegConExif())->assertStatus(502);

    expect((string) $respuesta->getContent())->not->toContain('clave-de-prueba')
        ->and(implode("\n", $logs))->not->toContain('clave-de-prueba');
});

it('la clave de caché del cupo diario no lleva el id en claro', function () {
    enviarFoto($this, $this->user, jpegConExif())->assertOk();

    $dia = now()->toDateString();
    expect(\Illuminate\Support\Facades\Cache::has('calify-meal-ai:dia:'.$this->user->id.':'.$dia))->toBeFalse()
        ->and(\Illuminate\Support\Facades\Cache::get('calify-meal-ai:dia:'.hash_hmac('sha256', 'meal-ai|'.$this->user->id, (string) config('app.key')).':'.$dia))->toBe(1);
});

it('con el cupo diario lleno, una foto válida responde 429 sin decodificarla', function () {
    $clave = 'calify-meal-ai:dia:'.hash_hmac('sha256', 'meal-ai|'.$this->user->id, (string) config('app.key')).':'.now()->toDateString();
    \Illuminate\Support\Facades\Cache::put($clave, 10, now()->endOfDay());
    $recodificador = new class extends \App\Support\Calify\MealAi\RecodificadorDeFoto
    {
        public int $llamadas = 0;

        public function recodificar(string $bytes, string $tipo): string
        {
            $this->llamadas++;

            return parent::recodificar($bytes, $tipo);
        }
    };
    app()->instance(\App\Support\Calify\MealAi\RecodificadorDeFoto::class, $recodificador);

    enviarFoto($this, $this->user, jpegConExif())->assertStatus(429)->assertJsonPath('code', 'meal_ai_quota');
    expect($recodificador->llamadas)->toBe(0)->and($this->falso->llamadas)->toBe(0);
});

it('la ruta lleva sus compuertas en orden, sin cierre por migración y sin transacción del titular', function () {
    $middleware = app('router')->getRoutes()->getByName('calify.meals.photo-estimate')?->gatherMiddleware() ?? [];
    $orden = ['auth:sanctum', 'throttle:60,1,calify-api', 'calify.gateway-session', 'calify.consent', 'calify.consent.meal-ai', 'calify.meal-ai.enabled', 'calify.paid-plan', 'throttle:6,1,calify-meal-ai'];

    $posiciones = array_map(fn (string $m): int|false => array_search($m, $middleware, true), $orden);
    expect($posiciones)->not->toContain(false);
    $ordenadas = $posiciones;
    sort($ordenadas);
    expect($posiciones)->toBe($ordenadas)
        ->and($middleware)->not->toContain('calify.legacy-write')
        ->and($middleware)->not->toContain('calify.titular');
});

it('una cuenta migrada a la bóveda también puede estimar', function () {
    abrirBoveda($this->user);
    $this->actingAs($this->user)->postJson('/api/v1/vault/migration')->assertOk();

    enviarFoto($this, $this->user, jpegConExif())->assertOk();
});

it('la ruta vieja de comidas sigue rechazando la foto', function () {
    $this->actingAs($this->user)->postJson('/api/v1/meals/analyze', ['description' => 'x', 'photo' => 'data:image/jpeg;base64,AAAA'])
        ->assertStatus(422);
});
```

`abrirBoveda()` ya existe en `tests/Pest.php:141`.

**Código:**
- `app/Support/Calify/MealAi/ValidadorDeEstimacion.php` (`final`): `validar(array $crudo): array` aplica el esquema exacto: claves de primer nivel exactamente `recognized` (bool), `confidence` (`low|medium|high`), `items` (lista) y opcional `totalKcal` (se ignora); si `recognized === false`, lanza `MealAiFailure::unrecognized()`; `items` entre 1 y 12; cada ítem con claves exactamente `name`, `grams`, `kcal`, `proteinG`; `name` string de 1 a 60 caracteres (`mb_strlen`), sin `<`, `>` ni caracteres de control (`/[\p{Cc}<>]/u`); `grams` entero 0..3000; `kcal` entero 0..5000; `proteinG` entero 0..500. Cualquier falla: `MealAiFailure::unavailable()`. Devuelve `items` limpios y `totalKcal` = suma de `kcal`.
- `app/Support/Calify/MealAi/RecodificadorDeFoto.php` (`class`, sin `final`, para que la prueba del cupo lo sustituya; **sin constructor** ni dependencias inyectadas: lee `config()` dentro de `recodificar`, así `new class extends RecodificadorDeFoto` funciona sin argumentos): `recodificar(string $bytes, string $tipo): string`, donde `$tipo` es el `Content-Type` ya normalizado del paso 1: comprueba bytes mágicos (JPEG `\xFF\xD8\xFF`; WebP `RIFF`….`WEBP`) **y que coincidan con `$tipo`** (bytes WebP declarados `image/jpeg`, o al revés, → `FotoRechazada::tipo()`), si no, `FotoRechazada::tipo()`; `getimagesizefromstring` (falla → tipo) y `ancho*alto > max_pixels` → `FotoRechazada::tamano()`; `imagecreatefromstring` (falla → tipo); escala **solo si** `max($ancho, $alto) > max_side`, a `(int) round($ancho * max_side / max($ancho, $alto))` × `(int) round($alto * max_side / max($ancho, $alto))` con `imagescale($img, $nuevoAncho, $nuevoAlto)` (nunca agranda; respeta la proporción en fotos horizontales y verticales); `imagejpeg($img, null, 85)` a un string con `ob_start`/`ob_get_clean`; se suelta con `unset($img)` (**nunca** `imagedestroy`: está deprecada en PHP 8.5 y su `E_DEPRECATED` dentro de la ventana del manejador convertiría toda foto válida en 415). Nada a disco. `imagecreatefromstring`, `imagescale` e `imagejpeg` van entre `set_error_handler(static fn (): never => throw FotoRechazada::tipo(), E_WARNING | E_NOTICE)` (solo esos niveles) y `restore_error_handler()` en un `finally` (si hay un `ob_start` abierto, se cierra con `ob_end_clean()` en ese `finally`): libjpeg emite `E_WARNING` con un JPEG corrupto y Laravel lo vuelve `ErrorException` (500 y reporte).
- `docker/caddy/estaticos.caddyfile` (se inyecta dentro del bloque del sitio, `:9-12`; ya lo leen `tests/Feature/SubidasNoEjecutablesTest.php` y `tests/Feature/CacheDeEstaticosTest.php`), al final, con un comentario de por qué (el cuerpo se lee entero en la puerta del gateway y en PHP; Caddy limita la **lectura**, así que corta aunque `Content-Length` mienta o falte):
  ```caddyfile
  @foto_ia_comidas path /api/v1/meals/photo-estimate
  request_body @foto_ia_comidas {
  	max_size 1572864
  }
  ```
  Se valida con `frankenphp validate` (línea `foto-3-caddy` de la verificación) y con la prueba de comportamiento de abajo (línea `foto-3-caddy-limite`).
- **Prueba de comportamiento del límite en Caddy** (archivos nuevos, literales, en `tests/caddy/`; corren dentro de UN solo `docker run --rm` de la imagen fijada, que se borra sola: nada de `docker run -d`, `stop` ni `rm`):
  - `tests/caddy/Caddyfile`:
    ```caddyfile
    {
    	frankenphp
    	auto_https off
    	admin off
    }
    :8080 {
    	import /c/estaticos.caddyfile
    	root * /prueba/public
    	php_server
    }
    ```
  - `tests/caddy/public/index.php` (lee el cuerpo entero, como la puerta del gateway): `<?php echo strlen((string) file_get_contents('php://input'));`
  - `tests/caddy/cliente.php`:
    ```php
    <?php
    // Uso: php cliente.php <largo|chunked> <bytes>. Imprime el código HTTP de la respuesta.
    [, $modo, $bytes] = $argv;
    $s = fsockopen('127.0.0.1', 8080, $errno, $errstr, 5) ?: exit('sin-conexion');
    $cuerpo = str_repeat("\0", (int) $bytes);
    $cabecera = "POST /api/v1/meals/photo-estimate HTTP/1.1\r\nHost: localhost\r\nContent-Type: image/jpeg\r\nConnection: close\r\n";
    if ($modo === 'largo') {
        @fwrite($s, $cabecera.'Content-Length: '.strlen($cuerpo)."\r\n\r\n".$cuerpo);
    } else {
        @fwrite($s, $cabecera."Transfer-Encoding: chunked\r\n\r\n");
        foreach (str_split($cuerpo, 65536) as $trozo) {
            @fwrite($s, dechex(strlen($trozo))."\r\n".$trozo."\r\n");
        }
        @fwrite($s, "0\r\n\r\n");
    }
    echo explode(' ', (string) fgets($s))[1] ?? 'sin-respuesta';
    ```
  - `tests/caddy/limite.sh`:
    ```sh
    #!/bin/sh
    # Caddy corta la lectura del cuerpo de la foto en 1,5 MB antes de que PHP lo tenga entero,
    # declare o no Content-Length (chunked). Corre dentro de la imagen fijada de FrankenPHP.
    set -eu
    frankenphp run --config /prueba/Caddyfile >/tmp/caddy.log 2>&1 &
    i=0; until php -r 'exit(@fsockopen("127.0.0.1", 8080) ? 0 : 1);'; do i=$((i+1)); [ "$i" -lt 50 ] || { cat /tmp/caddy.log; exit 1; }; sleep 0.2; done
    falla=0
    esperar() { r=$(php /prueba/cliente.php "$1" "$2"); echo "$1 $2 -> $r (esperado $3)"; [ "$r" = "$3" ] || falla=1; }
    esperar largo 1000 200
    esperar largo 1572864 200
    esperar largo 1572865 413
    esperar chunked 1000 200
    esperar chunked 2000000 413
    exit "$falla"
    ```
  Si la imagen responde otro código que no sea 200 en el exceso (por ejemplo, 500 en vez de 413), el constructor no cambia las expectativas: escribe `bloqueo.md` con la salida y se detiene.
- `app/Http/Middleware/LimitarCuerpoDeFotoDeComida.php` (`final`), con docblock que explique por qué es global y va antes de la puerta del gateway (Diagnóstico). Solo actúa si `$request->isMethod('POST')` y `$request->is('api/v1/meals/photo-estimate')`; en cualquier otro caso, `$next($request)`. **Nunca lee el cuerpo** (ni `getContent()` ni `all()`/`input()`). Lee `Content-Length` con `$request->server->get('CONTENT_LENGTH')` o la cabecera:
  - ausente, vacío o no solo dígitos (`ctype_digit`) → `ApiResponse::error('meal_ai_length_required', 'Envía la foto con su tamaño.', 411)`;
  - mayor que `config('calify.meal_ai.max_bytes')` → `ApiResponse::error('meal_ai_too_large', 'La foto es demasiado grande.', 413)`.
  En `bootstrap/app.php:58-61`, el `prepend` queda `[FronteraDeRol::class, LimitarCuerpoDeFotoDeComida::class, ExigirPuertaDelGateway::class]`, con una línea en el comentario de arriba. El código `meal_ai_length_required` 411 se suma a la lista de «Códigos de error».
- `app/Support/Calify/MealAi/FotoRechazada.php`: excepción con `tipo()` (415 `meal_ai_unsupported_type`, «Envía una foto JPEG o WebP.») y `tamano()` (413 `meal_ai_too_large`, «La foto es demasiado grande.»).
- `app/Support/Calify/MealAi/CupoDiario.php` (`final`, métodos de instancia, recibe `Illuminate\Contracts\Cache\Repository $cache` por constructor y usa solo `$this->cache`, nunca la fachada): clave `calify-meal-ai:dia:`.`hash_hmac('sha256', 'meal-ai|'.$userId, (string) config('app.key'))`.`:`.`now()->toDateString()`; `reservar(int $userId): bool` con `$this->cache->add($clave, 0, now()->endOfDay())` + `$this->cache->increment($clave)`; **si `increment` no devuelve un `int`, devuelve false (falla cerrado)**; si pasa de `daily_limit`, `decrement` y false; `agotado(int $userId): bool` = `(int) $this->cache->get($clave, 0) >= daily_limit`; `liberar(int $userId): void` hace `decrement` de la misma clave (para cuando la foto no llega al proveedor).
- `MealPhotoEstimateController::estimate`:
  1. `Content-Type` sin parámetros (antes de `;`) tiene que ser `image/jpeg` o `image/webp`, si no 415;
  2. `(int) $request->header('Content-Length', '0') > max_bytes` → 413 (redundante con `LimitarCuerpoDeFotoDeComida`, se deja como segunda línea);
  3. largo real de los bytes (sin `Content-Length` válido no se confía en la cabecera): `$bytes = $request->getContent(); if (strlen($bytes) > max_bytes) → 413`. **Nunca** `getContent(true)` ni `stream_get_contents`: en el rol `api` el contenido ya es un string (`ExigirPuertaDelGateway.php:102,111`) y `getContent(true)` lo copiaría a `php://temp`, que sobre 2 MB se vuelca a un archivo temporal (rompe «nada a disco», spec §5.1);
  4. `app(CupoDiario::class)->agotado($userId)` (consulta **sin reservar**) → si true, 429 `meal_ai_quota` sin decodificar nada (una cuenta sin cupo no fuerza decodificaciones);
  4b. `app(RecodificadorDeFoto::class)->recodificar($bytes, $tipo)` (excepciones → su código; se resuelve por el contenedor para que la prueba lo cuente);
  5. `app(CupoDiario::class)->reservar($userId)` → si false, 429 `meal_ai_quota` («Llegaste al tope de fotos de hoy. Usa el buscador de alimentos.»);
  6. `app(PresupuestoDeIaDeComidas::class)->reservar()` → si false, `app(CupoDiario::class)->liberar($userId)` y 503 `meal_ai_disabled` (la foto que no llega al proveedor no cuenta, decisión de arriba);
  7. `app(MealPhotoEstimator::class)->estimate($jpeg)` dentro de `try`; cualquier `Throwable` que no sea `MealAiFailure` se convierte en `MealAiFailure::unavailable()` **sin** `report()` ni log de su mensaje;
  8. `ValidadorDeEstimacion::validar`;
  9. `ApiResponse::ok(MealPhotoEstimateData::from([...]))` con `items`, `totalKcal`, `confidence`, `provider` (legal_name) y `disclaimer` 'Estimación automática; puede equivocarse. Revísala antes de guardar.'. La forma JSON es la del `assertExactJson` de la primera prueba.
  `MealAiFailure::unrecognized()` → 422 `meal_ai_unrecognized` («No reconocemos comida en la foto. Prueba otra o usa el buscador.»); `unavailable()` → 502 `meal_ai_unavailable` («No pudimos estimar ahora. Usa el buscador de alimentos.»). Las variables con la foto se sueltan (`unset`) antes de responder.
- `app/Data/Calify/MealPhotoEstimateData.php` (`final`, `extends Data`, como `ConsentStatusData`) con `items` (`list<MealPhotoEstimateItemData>`), `totalKcal` (int), `confidence` (string), `provider` (string) y `disclaimer` (string); y `app/Data/Calify/MealPhotoEstimateItemData.php` (`final`, `extends Data`: `name` string, `grams`, `kcal`, `proteinG` int). Spec §5.1 y regla global: los tipos TS salen de Data classes.
- El binding `MealPhotoEstimator::class` → `ProveedorSinAdaptador` ya existe desde la Tarea 2; el adaptador real de Anthropic es el plan siguiente. Las pruebas lo reemplazan con `app()->instance`.
- La dependencia `sentry-sin-cuerpos` ya entró en el Paso 0; la prueba «el evento de Sentry de esta ruta no lleva la foto…» lo comprueba con el SDK de verdad.
- `CHANGELOG.md`: en `## Sin publicar`, al final de la primera lista, la línea exacta:
  ```text
  - IA de comidas: `POST /api/v1/meals/photo-estimate` estima calorías de una foto (sin guardarla) con consentimiento propio, solo con proveedor declarado y ZDR, en planes de pago, con tope diario y presupuesto mensual con corte.
  ```

**Rojo:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 3 --rojo '~/bin/carga-segura foto-3-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/MealAi/EstimacionPorFotoTest.php'
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 3 '~/bin/carga-segura foto-3-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint app/Support/Calify/MealAi app/Data/Calify/MealPhotoEstimateData.php app/Data/Calify/MealPhotoEstimateItemData.php app/Http/Controllers/Api/V1/MealPhotoEstimateController.php tests/Support/MealAi tests/Feature/Calify/MealAi app/Http/Middleware/LimitarCuerpoDeFotoDeComida.php bootstrap/app.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 3 '~/bin/carga-segura foto-3 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/MealAi tests/Feature/Calify/RecordsEndpointsTest.php tests/Feature/Calify/VaultCoexistenceTest.php tests/Feature/Calify/HealthConsentGateTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 3 '~/bin/carga-segura foto-3-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Calify/MealAi app/Data/Calify/MealPhotoEstimateData.php app/Data/Calify/MealPhotoEstimateItemData.php app/Http/Controllers/Api/V1/MealPhotoEstimateController.php app/Http/Middleware/LimitarCuerpoDeFotoDeComida.php bootstrap/app.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 3 '~/bin/carga-segura foto-3-caddy -- docker run --rm --entrypoint "" -v "$PWD/docker/caddy:/c:ro" dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:0b064e00fd2cc0c72546da62f02daeee709635879730d34cbde1922ea43e6b94 sh -c "printf \":8080 {\\n\\timport /c/estaticos.caddyfile\\n}\\n\" > /tmp/Caddyfile && frankenphp validate --config /tmp/Caddyfile --adapter caddyfile"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 3 '~/bin/carga-segura foto-3-caddy-limite -- docker run --rm --entrypoint "" -v "$PWD/docker/caddy:/c:ro" -v "$PWD/tests/caddy:/prueba:ro" dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:0b064e00fd2cc0c72546da62f02daeee709635879730d34cbde1922ea43e6b94 sh /prueba/limite.sh'
```

**Commit:** `feat(ia-comidas): estimar calorías de una foto sin guardarla, sin metadatos y con la salida del proveedor validada` -- los archivos de esta tarea (nuevos con `git add` antes).

## Tarea 4: registrarse exige declarar mayoría de edad (decisión de César, 9-dic)

**Por qué.** César decidió que toda la app exige declarar 18 años o más al registrarse (en los términos), sin verificación documental; la foto con IA lo vuelve a pedir (Tarea 1). Hoy `AuthController::register` (`app/Http/Controllers/Api/V1/AuthController.php:72-78`) no pide nada de edad, y `RegistroDePacientes::altaConCandado` crea el usuario con nombre, correo y contraseña (`app/Support/Calify/RegistroDePacientes.php:110-114`).

**Condición de despliegue (bloqueante).** Desde esta tarea, un registro sin `adult` responde 422. La PWA de hoy no lo manda: esta API **no se despliega** hasta que la PWA (`calify-fit`) muestre la casilla obligatoria «Declaro tener 18 años o más y acepto los términos» y envíe `adult: true` en `POST /api/v1/auth/register`. Ese cambio de la PWA es otro plan; va en la fila de `planes-para-minimax.md` y en el informe de cierre.

**Prueba de aceptación** (crear `tests/Feature/Calify/RegistroMayorDeEdadTest.php`, literal):

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('sanctum.stateful', ['calify.hefesto-studio.cl']);
    config()->set('calify.registration_enabled', true);
});

function registrarConEdad(mixed $test, array $datos): mixed
{
    return $test->withSession(['_token' => CALIFY_CSRF])->withHeaders(pwa())->postJson('/api/v1/auth/register', $datos);
}

it('sin declarar mayoría de edad no se crea la cuenta', function (array $extra): void {
    registrarConEdad($this, array_merge(['name' => 'Ana', 'email' => 'ana@example.com', 'password' => 'contraseña-larga-1'], $extra))
        ->assertStatus(422)->assertJsonValidationErrors('adult');

    expect(User::query()->where('email', 'ana@example.com')->exists())->toBeFalse();
})->with([
    'sin el campo' => [[]],
    'false' => [['adult' => false]],
    'texto' => [['adult' => 'sí']],
]);

it('con la declaración se crea la cuenta y queda la fecha de la declaración, sin fecha de nacimiento', function (): void {
    $this->travelTo(now()->startOfMinute());
    registrarConEdad($this, ['name' => 'Ana', 'email' => 'ana@example.com', 'password' => 'contraseña-larga-1', 'adult' => true])->assertOk();

    $ana = User::query()->where('email', 'ana@example.com')->firstOrFail();
    expect($ana->adult_declared_at?->equalTo(now()))->toBeTrue()
        ->and(\Illuminate\Support\Facades\Schema::hasColumn('users', 'birth_date'))->toBeFalse();
});

it('la falta de la declaración responde igual exista o no el correo', function (): void {
    User::factory()->create(['email' => 'ana@example.com']);

    $existente = registrarConEdad($this, ['name' => 'X', 'email' => 'ana@example.com', 'password' => 'contraseña-larga-1']);
    $nuevo = registrarConEdad($this, ['name' => 'X', 'email' => 'nadie@example.com', 'password' => 'contraseña-larga-1']);

    expect($existente->status())->toBe(422)
        ->and($existente->json())->toBe($nuevo->json());
});
```

**Pruebas existentes** que registran sin `adult` (`tests/Feature/Calify/AuthTest.php:72,80,84`, `LimiteDeAccesoDePacientesTest.php:52`, `RegistroConTopeTest.php:34`, `RegistroUniformeTest.php:37,57,59,79`, `RegistroConTopeConcurrenciaTest.php` y `tests/Feature/GatewayDeCalifyEnElComposeTest.php` si registra): a cada cuerpo de `POST /api/v1/auth/register` se le agrega `'adult' => true` y nada más. Ninguna aserción cambia.

**Código:**
- Migración nueva `database/migrations/2026_12_07_000012_add_adult_declared_at_to_users_table.php`: `timestamp('adult_declared_at')->nullable()` (las cuentas de antes quedan en `null`; pedirles la declaración al entrar es otra decisión, fuera de alcance).
- `app/Models/User.php`: `adult_declared_at` en `$fillable` (`:197`) y en los casts como `datetime`.
- `AuthController::register`: `'adult' => ['required', 'accepted']` en la validación (`:72-78`), con un comentario de una línea (términos: solo mayores de 18; declaración sin verificación documental, decisión de César del 9-dic).
- `RegistroDePacientes::altaConCandado`: `'adult_declared_at' => now()` en el `User::create` (`:110-114`). Solo se llega ahí con la validación pasada.
- `docs/CAMBIOS-DE-CONTRATO-PWA.md`: entrada nueva «Registro: `adult` obligatorio» (qué manda la PWA, el 422 `adult` y la condición de despliegue).

**Rojo:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 4 --rojo '~/bin/carga-segura foto-4-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/RegistroMayorDeEdadTest.php'
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 4 '~/bin/carga-segura foto-4 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto tests/Feature/Calify/RegistroMayorDeEdadTest.php tests/Feature/Calify/AuthTest.php tests/Feature/Calify/LimiteDeAccesoDePacientesTest.php tests/Feature/Calify/RegistroConTopeTest.php tests/Feature/Calify/RegistroUniformeTest.php tests/Feature/Calify/RegistroConTopeConcurrenciaTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/MigracionesPortablesTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 4 '~/bin/carga-segura foto-4-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Api/V1/AuthController.php app/Support/Calify/RegistroDePacientes.php app/Models/User.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foto-ia-api 4 '~/bin/carga-segura foto-4-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test app/Http/Controllers/Api/V1/AuthController.php app/Support/Calify/RegistroDePacientes.php app/Models/User.php database/migrations/2026_12_07_000012_add_adult_declared_at_to_users_table.php tests/Feature/Calify/RegistroMayorDeEdadTest.php'
```

**Commit:** `feat(registro): crear una cuenta exige declarar mayoría de edad` -- la migración, `app/Models/User.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Support/Calify/RegistroDePacientes.php`, `docs/CAMBIOS-DE-CONTRATO-PWA.md`, la prueba nueva y las pruebas existentes tocadas.

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura foto-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_foto_final tests/Feature/Calify tests/Feature/Legal tests/Feature/CandadosDelEcosistemaTest.php
~/bin/carga-segura foto-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura foto-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura foto-rtf -- red-team-fuzzer --base 6ea5f7e .
~/bin/carga-segura foto-upd -- universal-pattern-detector --with-semgrep .
```

La suite completa corre en GitHub con `ci-github.sh` sobre el commit publicado; el PR a `develop` necesita «CI listo» en verde y la rama al día.

## Fuera de alcance

- Verificación documental de edad: César decidió (9-dic) que basta la declaración, al registrarse (Tarea 4) y al otorgar esta finalidad (Tarea 1). Pedir la declaración a las cuentas creadas antes de la Tarea 4 queda fuera.

- Un tope de cuerpo en Caddy para las **demás** rutas: va en infraestructura, aparte.

- El adaptador real de Anthropic (plan siguiente, con pruebas contra el proveedor fuera de CI): prompt fijo, salida estructurada, texto de la imagen como dato (la prueba de inyección por texto dentro de la imagen va ahí; este plan solo valida la salida), tiempo máximo de 20 s, host fijo, sin `metadata.user_id`.
- La PWA (flujo, borrado de EXIF en el cliente, buscador USDA, promesas de privacidad): plan `foto-ia-pwa` en `calify-fit`.
- Sentry: lo cubre `sentry-sin-cuerpos` (dependencia).
- La redacción del texto de consentimiento y de la política (dueño + abogado, spec §12) y encender en producción (ZDR por escrito, credencial, presupuesto).

PLAN_LISTO
