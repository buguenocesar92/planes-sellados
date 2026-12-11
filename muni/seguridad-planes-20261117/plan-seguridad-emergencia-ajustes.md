# Plan: Seguridad — ajustes del botón «Emergencia» (deduplicación sin GPS e interruptor para apagarlo)

Slug: `emergencia-ajustes`. Base: `c06b9374` (punta de `release/claude-integracion-4-20261118`, leída en `/tmp/ai-worktrees/seguridad-integracion-4`). Si al partir una línea citada se movió, manda el contenido citado, no el número.

Origen: auditoría de seguridad del botón «Emergencia» antes de desplegarlo hoy. Dos hallazgos de severidad media:

- **M-1.** Un vecino sin GPS puede perder su aviso si otro vecino sin GPS avisó antes desde la misma IP (CGNAT de la compañía de celular).
- **M-2.** No hay forma de apagar el botón ante un abuso; el cupo global (20 por minuto) se puede agotar a propósito.

## Diagnóstico

### A. Lo que existe hoy

- **M-1 — deduplicación sin coordenadas.** `app/Services/Publico/RegistroDeDenunciaCiudadana.php:286-315` (`emergenciaRepetida()`): busca los avisos del mismo `ip_hash` y del mismo tipo en los últimos 120 s (`SEGUNDOS_DE_REPETICION`, `:54`). En `:300-306`, si el aviso nuevo no trae coordenadas y el anterior tampoco, **devuelve el anterior sin comparar nada más**: ni la dirección ni el teléfono. El método ni siquiera los recibe (firma en `:286`, llamada en `:170`). Resultado: el segundo vecino recibe «Seguridad Municipal recibió tu aviso» con el folio del primero y su dirección se descarta. Con coordenadas la regla (`:308-311`, menos de 100 m) está bien y no se toca.
  - La dirección ya llega recortada (`:166`) y el teléfono normalizado a `+569…` o `null` (`:167`, `App\Support\TelefonoChileno::normalizar()`). `reportante_telefono` se guarda cifrado (`app/Models/Incidente.php:161`, `EncryptedSeguro`): se compara leyendo el modelo, nunca en SQL.
  - Tests actuales: `tests/Feature/Publico/RegistroDeEmergenciaTest.php` (ayudante `registrarEmergenciaDesde()` en `:44-50`; el caso `:169-177` «dos avisos seguidos sin coordenadas de la misma conexión son el mismo» usa la MISMA dirección y debe seguir en verde).
- **M-2 — no se puede apagar.**
  - Ruta `routes/web.php:403-405`: `POST /denuncia/emergencia` (`denuncia.emergencia.enviar`) con `throttle:emergencia-ciudadana` y `sin-cache-siempre`. `GET /denuncia/emergencia` (`denuncia.emergencia`) en `:399-401`.
  - Limitador `app/Providers/AppServiceProvider.php:784-796`: 3 por hora por huella de IP y 20 por minuto globales; agotado, responde `EmergenciaCiudadanaController::saturado()`.
  - `app/Http/Controllers/EmergenciaCiudadanaController.php:78-100` (`saturado()`): JSON 429 con `message`, `telefono` y `telefonoEnlace`, o redirección a `denuncia.emergencia` con `error` en flash. El texto sale de `avisoDeSaturacion()` (`:102-107`): «No pudimos recibir tu aviso en este momento. Llama ahora al 1511.». **Esa es la respuesta que se reutiliza con el botón apagado.** El botón React ya la sabe mostrar (`resources/js/publico/components/denuncia/Emergencia.tsx:286-291`): no hay que tocar JavaScript.
  - `app/Http/Requests/EnviarEmergenciaRequest.php:35-38`: `authorize()` devuelve `true`. En un Form Request, `authorize()` corre ANTES de validar.
  - El botón se dibuja en tres sitios: (1) React: prop `emergencia` en `app/Http/Controllers/DenunciaCiudadanaController.php:99`; `resources/js/publico/pages/Denuncia.tsx:23,42` ya acepta `null` y no dibuja nada; (2) Blade sin JavaScript: enlace en `resources/views/denuncia/partials/formulario-sin-javascript.blade.php:28-36` (ese parcial lo usan `/denuncia/sin-javascript`, `/denuncia` con React apagado y el `<noscript>` de `resources/views/publico.blade.php`); (3) la página `resources/views/denuncia/emergencia.blade.php:46-110` (formulario mínimo), que arma `EmergenciaCiudadanaController::pagina()` (`:39-45`).
- **Patrón de interruptores de esta rama** (`segundo-factor-de-terreno`):
  - Declaración con su valor inicial: `config/features.php:112-121`.
  - Lista cerrada del panel: `app/Support/Interruptores/InterruptoresAdministrables.php:33-39` (una entrada `InterruptorAdministrable`). `avisoLegal` en `null` = encender no pide casilla (`app/Support/Interruptores/InterruptorAdministrable.php:10-11`).
  - La página «Interruptores del sistema» (`app/Filament/Pages/InterruptoresDelSistema.php:85-96` y `resources/views/filament/pages/interruptores-del-sistema.blade.php:3-40`) dibuja una tarjeta por cada entrada de esa lista: **no hay que tocar la página ni su vista**.
  - Candados que enumeran los interruptores y hay que ampliar: `tests/Feature/CambiadorDeInterruptoresTest.php:28-29` (constantes), `:48-50` (lista exacta) y `:58-63` (las demás features no se exponen); `tests/Feature/InterruptoresDelSistemaPaginaTest.php:104-114` (lo que muestra la página).
  - `tests/Feature/InterruptoresDeFeaturesTest.php:50-73`: toda feature declarada debe aparecer entre comillas en algún archivo de `app/`, `resources/` o `routes/`. Se cumple con la constante del controlador y la entrada de la lista.
  - Pennant registra la directiva Blade `@feature('…') … @endfeature` (`vendor/laravel/pennant/src/PennantServiceProvider.php:46`).
- **Alertas técnicas (etapa 1).** Existen (`app/Support/AlertasTecnicas/`), pero funcionan con revisiones de salud: el único contador (`ContadorDeRespuestas.php:34`) sólo cuenta rutas `api.patrullero.*` y `api.terreno.*`, y cada alerta es una clase `Check` registrada en `AppServiceProvider.php:1050`. Avisar del cupo global agotado exige un contador nuevo, una revisión nueva y su registro: no cabe en 20 líneas. **Queda fuera de alcance.**
- **Documentación.** `tests/Feature/DocumentacionAlDiaTest.php:291-311`: el README (`README.md:54`) declara «(4820+ pruebas)»; la suite tiene 4904 declaraciones y el margen es 100. Este plan agrega 14 (4918).

### B. Decisiones de este plan (y qué vector cierra cada una)

1. **Sin coordenadas, sólo se deduplica si la dirección normalizada coincide** (minúsculas, espacios colapsados) y, si LOS DOS avisos traen teléfono, si el teléfono coincide. Con coordenadas, la regla de hoy. *Vector:* con IP compartida, el aviso de un segundo vecino ya no se descarta en silencio. Costo aceptado: la misma persona que reescribe su dirección de otra forma crea un segundo aviso (lo frena el límite de 3 por hora).
2. **Interruptor Pennant `boton-de-emergencia`, que nace ENCENDIDO** y se administra en «Interruptores del sistema» (sólo administrador, con motivo, queda en el registro de actividad). También `php artisan feature boton-de-emergencia apagada`.
3. **Apagado:** la pantalla React recibe `emergencia = null` (no dibuja el botón); el parcial Blade no dibuja el enlace; la página `/denuncia/emergencia` muestra el teléfono en vez del formulario; y `POST /denuncia/emergencia` responde con `saturado()` **antes de validar** y sin crear nada. *Vector:* ante un abuso se corta la puerta en la petición siguiente, sin desplegar, y quien tenía la página abierta recibe «Llama ahora al 1511».
4. El corte va en `authorize()` + `failedAuthorization()` del Form Request: sin middleware nuevo ni cambio en `routes/web.php`.
5. `avisoLegal` va en `null`: volver a encender no pide casilla, sólo el motivo.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`. Nunca `php artisan test` directo.
- Cada verificación se registra con `bash "$S/verificar.sh" emergencia-ajustes <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: el plan se escribió sin levantar contenedores ni correr suites. Si un test falla por un detalle del test que contradice el código real (una firma, un nombre), se escribe `.superpowers/minimax/emergencia-ajustes/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` ni `->todo()`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Se comprobó en `c06b9374` que no existen: el archivo `tests/Feature/Publico/BotonDeEmergenciaApagableTest.php`, la clave `boton-de-emergencia`, las funciones de test `avisoSinGps` y `avisoConElBotonApagable` / `administradorParaElBoton`, ni ninguno de los nombres de test nuevos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son dos comparaciones más dentro de un método privado que ya existe y un interruptor más en una lista cerrada que ya tiene su página, su servicio y sus candados. No hay una segunda política de deduplicación ni una segunda forma de apagar: extraer una Strategy de deduplicación o un middleware genérico «ruta con interruptor» sería diseñar para variantes que no existen.

## Tarea 1: sin GPS, sólo se fusionan avisos con la misma dirección (M-1)

**Archivos:**

- Modificar: `tests/Feature/Publico/RegistroDeEmergenciaTest.php` (agregar al final)
- Modificar: `app/Services/Publico/RegistroDeDenunciaCiudadana.php`

**Paso 1 — los tests. Agregar AL FINAL de `tests/Feature/Publico/RegistroDeEmergenciaTest.php`, sin cambiar nada de lo que ya hay:**

```php

/**
 * Un aviso sin ubicación del teléfono: sólo dirección y, si se quiere, teléfono.
 *
 * @return array<string, mixed>
 */
function avisoSinGps(string $direccion, ?string $telefono = null): array
{
    return ['latitud' => null, 'longitud' => null, 'precision' => null, 'direccion' => $direccion, 'telefono' => $telefono];
}

it('no fusiona emergencias sin GPS con direcciones distintas', function () {
    [$primero] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle A 10'));
    [$segundo, $esNuevo] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle B 99', '+56911111111'));

    expect($esNuevo)->toBeTrue()
        ->and($segundo->id)->not->toBe($primero->id)
        ->and($segundo->direccion)->toBe('Calle B 99')
        ->and(Incidente::count())->toBe(2);
});

it('sin GPS, la misma dirección escrita con otras mayúsculas y espacios es el mismo aviso', function () {
    [$primero] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle A 10'));

    $this->travel(90)->seconds();

    [$segundo, $esNuevo] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('  calle   a 10 '));

    expect($esNuevo)->toBeFalse()
        ->and($segundo->id)->toBe($primero->id)
        ->and(Incidente::count())->toBe(1);
});

it('sin GPS, la misma dirección con teléfonos distintos son dos avisos', function () {
    [$primero] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle A 10', '+56911111111'));
    [$segundo, $esNuevo] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle A 10', '+56922222222'));

    expect($esNuevo)->toBeTrue()
        ->and($segundo->id)->not->toBe($primero->id)
        ->and(Incidente::count())->toBe(2);
});

it('sin GPS, la misma dirección cuando sólo uno de los dos trae teléfono es el mismo aviso', function () {
    [$primero] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle A 10'));
    [$segundo, $esNuevo] = registrarEmergenciaDesde('200.1.1.1', avisoSinGps('Calle A 10', '+56911111111'));

    expect($esNuevo)->toBeFalse()
        ->and($segundo->id)->toBe($primero->id)
        ->and(Incidente::count())->toBe(1);
});
```

**Paso 2 — verlo fallar** (deben fallar el primero y el tercero):

```bash
bash "$S/verificar.sh" emergencia-ajustes 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/RegistroDeEmergenciaTest.php'
```

**Paso 3 — el código, en `app/Services/Publico/RegistroDeDenunciaCiudadana.php`:**

a) En `registrarEmergencia()`, cambiar la línea

```php
            $repetido = $this->emergenciaRepetida($tipo, $huella, $latitud, $longitud);
```

por

```php
            $repetido = $this->emergenciaRepetida($tipo, $huella, $latitud, $longitud, $direccion, $telefono);
```

b) Reemplazar el método `emergenciaRepetida()` COMPLETO por esto (y agregar los dos métodos privados que siguen, justo debajo):

```php
    /**
     * Con coordenadas: el mismo aviso es el que está a menos de 100 m. Sin
     * coordenadas: sólo si la dirección es la misma (y el teléfono, cuando
     * los dos lo traen). Varias personas comparten IP en la red celular: sin
     * esa comparación, el aviso de un segundo vecino se descartaba.
     */
    private function emergenciaRepetida(TipoIncidente $tipo, string $huella, ?float $latitud, ?float $longitud, string $direccion, ?string $telefono): ?Incidente
    {
        $recientes = Incidente::query()
            ->where('ip_hash', $huella)
            ->where('tipo_incidente_id', $tipo->id)
            ->where('created_at', '>=', now()->subSeconds(self::SEGUNDOS_DE_REPETICION))
            ->latest('id')
            ->limit(10)
            ->get();

        foreach ($recientes as $anterior) {
            $latAnterior = is_numeric($anterior->latitud) ? (float) $anterior->latitud : null;
            $lngAnterior = is_numeric($anterior->longitud) ? (float) $anterior->longitud : null;

            if ($latitud === null || $longitud === null) {
                if (($latAnterior === null || $lngAnterior === null)
                    && self::esElMismoAvisoSinUbicacion($direccion, $telefono, $anterior)) {
                    return $anterior;
                }

                continue;
            }

            if ($latAnterior !== null && $lngAnterior !== null
                && self::metrosEntre($latitud, $longitud, $latAnterior, $lngAnterior) < self::METROS_DE_REPETICION) {
                return $anterior;
            }
        }

        return null;
    }

    private static function esElMismoAvisoSinUbicacion(string $direccion, ?string $telefono, Incidente $anterior): bool
    {
        if (self::direccionNormalizada($direccion) !== self::direccionNormalizada((string) $anterior->direccion)) {
            return false;
        }

        $telefonoAnterior = $anterior->reportante_telefono;

        if ($telefono === null || ! is_string($telefonoAnterior) || $telefonoAnterior === '') {
            return true;
        }

        return $telefono === $telefonoAnterior;
    }

    /** Minúsculas y espacios colapsados: «  calle   a 10 » es «calle a 10». */
    private static function direccionNormalizada(string $direccion): string
    {
        return mb_strtolower(trim((string) preg_replace('/\s+/u', ' ', $direccion)));
    }
```

c) En el comentario de `registrarEmergencia()` que describe la deduplicación (el párrafo que nombra `SEGUNDOS_DE_REPETICION`, hacia la línea 144), agregar una frase: «Sin coordenadas sólo se considera repetido si la dirección coincide.» Nada más.

**Paso 4 — verde, estilo y tipos:**

```bash
bash "$S/verificar.sh" emergencia-ajustes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/RegistroDeEmergenciaTest.php tests/Feature/Publico/EmergenciaCiudadanaTest.php'
bash "$S/verificar.sh" emergencia-ajustes 1 './vendor/bin/pint --test app/Services/Publico/RegistroDeDenunciaCiudadana.php tests/Feature/Publico/RegistroDeEmergenciaTest.php'
bash "$S/verificar.sh" emergencia-ajustes 1 './vendor/bin/phpstan analyse --memory-limit=2G'
```

**Paso 5 — commit:**

```bash
git commit --only -m "fix(denuncia): sin GPS, la emergencia sólo se fusiona con otra de la misma dirección" -- app/Services/Publico/RegistroDeDenunciaCiudadana.php tests/Feature/Publico/RegistroDeEmergenciaTest.php
```

## Tarea 2: interruptor `boton-de-emergencia` para apagar el botón (M-2)

**Archivos:**

- Nuevo: `tests/Feature/Publico/BotonDeEmergenciaApagableTest.php`
- Modificar: `tests/Feature/CambiadorDeInterruptoresTest.php`
- Modificar: `tests/Feature/InterruptoresDelSistemaPaginaTest.php`
- Modificar: `config/features.php`
- Modificar: `app/Support/Interruptores/InterruptoresAdministrables.php`
- Modificar: `app/Http/Controllers/EmergenciaCiudadanaController.php`
- Modificar: `app/Http/Requests/EnviarEmergenciaRequest.php`
- Modificar: `app/Http/Controllers/DenunciaCiudadanaController.php`
- Modificar: `resources/views/denuncia/partials/formulario-sin-javascript.blade.php`
- Modificar: `resources/views/denuncia/emergencia.blade.php`

No se toca `routes/web.php`, `AppServiceProvider.php`, la página Filament, su vista ni ningún archivo de `resources/js/`.

**Paso 1 — el test nuevo, completo (crear `tests/Feature/Publico/BotonDeEmergenciaApagableTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\InterruptoresDelSistema;
use App\Http\Requests\EnviarEmergenciaRequest;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Database\Seeders\TiposIncidenteSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Inertia\Testing\AssertableInertia;
use Laravel\Pennant\Feature;

use function Pest\Livewire\livewire;

/*
 * El botón «Emergencia» es una puerta pública que crea trabajo para la sala.
 * Ante un abuso tiene que poder cerrarse sin desplegar: el interruptor
 * `boton-de-emergencia` nace ENCENDIDO y el administrador lo apaga desde
 * «Interruptores del sistema». Apagado, nadie ve el botón y el envío responde
 * «llama al número» sin crear nada, antes incluso de validar.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->withoutVite();
    $this->seed(TiposIncidenteSeeder::class);

    config()->set('denuncia.emergencia.por_hora_por_ip', 50);
    config()->set('denuncia.emergencia.global_por_minuto', 200);
    config()->set('denuncia.emergencia.telefono', '1511');
});

/**
 * @param  array<string, mixed>  $sobrescribir
 * @return array<string, mixed>
 */
function avisoConElBotonApagable(array $sobrescribir = []): array
{
    return array_merge([
        'latitud' => -34.0672,
        'longitud' => -70.7271,
        'precision' => 35,
        'telefono' => null,
        'direccion' => null,
        'pagina_web' => '',
        'formulario_emitido_en' => EnviarEmergenciaRequest::testigoDeTiempo(now()->subSeconds(5)),
    ], $sobrescribir);
}

function administradorParaElBoton(): User
{
    config()->set('muni-mfa.enabled', false);
    conSegundoFactorSuperado();
    test()->seed(RolesSeeder::class);
    Filament::setCurrentPanel(Filament::getPanel('admin'));

    $admin = User::factory()->create();
    $admin->assignRole(Roles::ADMINISTRADOR);

    return $admin;
}

it('el interruptor boton-de-emergencia nace encendido y está en la lista del panel', function () {
    expect(config('features.boton-de-emergencia'))->toBeTrue()
        ->and(Feature::active('boton-de-emergencia'))->toBeTrue()
        ->and(InterruptoresAdministrables::buscar('boton-de-emergencia'))->not->toBeNull()
        ->and(InterruptoresAdministrables::exigir('boton-de-emergencia')->avisoLegal)->toBeNull();
});

it('con el botón encendido el aviso crea el incidente', function () {
    $this->postJson('/denuncia/emergencia', avisoConElBotonApagable())->assertOk();

    expect(Incidente::count())->toBe(1);
});

it('con el botón apagado el envío no crea nada y deriva al teléfono de emergencia', function () {
    Feature::deactivate('boton-de-emergencia');

    $respuesta = $this->postJson('/denuncia/emergencia', avisoConElBotonApagable());

    $respuesta->assertStatus(429)
        ->assertJsonPath('telefono', '1511')
        ->assertJsonPath('telefonoEnlace', 'tel:1511');

    expect($respuesta->json('message'))->toContain('Llama ahora al 1511')
        ->and(Incidente::count())->toBe(0);
});

it('con el botón apagado ni siquiera se valida lo que mandó el cliente', function () {
    Feature::deactivate('boton-de-emergencia');

    $this->postJson('/denuncia/emergencia', avisoConElBotonApagable(['latitud' => 91, 'formulario_emitido_en' => null]))
        ->assertStatus(429)
        ->assertJsonMissingValidationErrors(['latitud', 'direccion']);

    expect(Incidente::count())->toBe(0);
});

it('con el botón apagado el envío sin JavaScript vuelve a la página con el aviso y el número', function () {
    Feature::deactivate('boton-de-emergencia');

    $this->post('/denuncia/emergencia', avisoConElBotonApagable([
        'latitud' => null,
        'longitud' => null,
        'precision' => null,
        'direccion' => 'Plaza de Armas',
    ]))
        ->assertRedirect(route('denuncia.emergencia'))
        ->assertSessionHas('error', fn (mixed $aviso): bool => is_string($aviso) && str_contains($aviso, '1511'));

    expect(Incidente::count())->toBe(0);
});

it('con el botón apagado la pantalla React no recibe la prop emergencia', function () {
    Feature::activate('denuncia-en-react');

    $this->get('/denuncia')->assertInertia(fn (AssertableInertia $pagina) => $pagina
        ->component('Denuncia')
        ->has('emergencia.urlEnviar')
        ->etc());

    Feature::deactivate('boton-de-emergencia');

    $respuesta = $this->get('/denuncia');

    $respuesta->assertInertia(fn (AssertableInertia $pagina) => $pagina
        ->component('Denuncia')
        ->where('emergencia', null)
        ->etc());

    expect((string) $respuesta->getContent())->not->toContain('href="'.route('denuncia.emergencia').'"');
});

it('con el botón apagado el formulario sin JavaScript no muestra el botón', function (string $ruta) {
    $enlace = 'href="'.route('denuncia.emergencia').'"';

    expect((string) $this->get($ruta)->assertOk()->getContent())->toContain($enlace);

    Feature::deactivate('boton-de-emergencia');

    expect((string) $this->get($ruta)->assertOk()->getContent())->not->toContain($enlace);
})->with(['/denuncia/sin-javascript', '/denuncia']);

it('con el botón apagado la página de emergencia muestra el teléfono y no el formulario', function () {
    Feature::deactivate('boton-de-emergencia');

    $html = (string) $this->get('/denuncia/emergencia')->assertOk()->getContent();

    expect($html)->toContain('Llama ahora al 1511')
        ->and($html)->toContain('href="tel:1511"')
        ->and($html)->not->toContain('name="direccion"')
        ->and($html)->not->toContain('name="formulario_emitido_en"')
        ->and(preg_match('/<script\b/i', $html))->toBe(0)
        ->and(substr_count($html, '<h1'))->toBe(1);
});

it('el interruptor aparece en la página de interruptores, encendido', function () {
    $this->actingAs(administradorParaElBoton());

    livewire(InterruptoresDelSistema::class)
        ->assertSee('Botón de emergencia de la denuncia')
        ->assertSee('Encendido');
});

it('el administrador lo apaga y lo vuelve a encender desde la página, con motivo', function () {
    $this->actingAs(administradorParaElBoton());

    livewire(InterruptoresDelSistema::class)
        ->callAction('cambiar', data: ['motivo' => 'Abuso del botón: avisos falsos en masa'], arguments: ['clave' => 'boton-de-emergencia'])
        ->assertHasNoActionErrors();

    expect(Feature::active('boton-de-emergencia'))->toBeFalse();

    livewire(InterruptoresDelSistema::class)
        ->callAction('cambiar', data: ['motivo' => 'Terminó el abuso, se repone el botón'], arguments: ['clave' => 'boton-de-emergencia'])
        ->assertHasNoActionErrors();

    expect(Feature::active('boton-de-emergencia'))->toBeTrue();
});
```

**Paso 2 — ampliar los dos candados que enumeran los interruptores:**

a) `tests/Feature/CambiadorDeInterruptoresTest.php`:

- Debajo de `const CLAVE_SEGUNDO_FACTOR_DE_TERRENO = 'segundo-factor-de-terreno';` agregar:

  ```php
  const CLAVE_BOTON_DE_EMERGENCIA = 'boton-de-emergencia';
  ```

- Reemplazar el test `'la allowlist de hoy es exactamente grabacion-de-terreno y segundo-factor-de-terreno'` completo por:

  ```php
  it('la allowlist de hoy es exactamente grabacion-de-terreno, segundo-factor-de-terreno y boton-de-emergencia', function () {
      expect(array_keys(InterruptoresAdministrables::todos()))->toBe([CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO, CLAVE_BOTON_DE_EMERGENCIA]);
  });
  ```

- En el test `'la allowlist no expone el resto de las features'`, cambiar la línea del `->reject(...)` por:

  ```php
      ->reject(fn (string $clave) => in_array($clave, [CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO, CLAVE_BOTON_DE_EMERGENCIA], true))
  ```

b) `tests/Feature/InterruptoresDelSistemaPaginaTest.php`: reemplazar el test `'muestra solo los interruptores administrables: grabación y segundo factor de terreno'` completo por:

```php
it('muestra solo los interruptores administrables: grabación, segundo factor de terreno y botón de emergencia', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->assertSee('Grabación de voz en terreno (Dictar)')
        ->assertSee('Segundo factor en la app de terreno')
        ->assertSee('Botón de emergencia de la denuncia')
        ->assertSee('Apagado')
        ->assertSee('Encendido')
        ->assertDontSee('modo-demostracion')
        ->assertDontSee('patente-por-foto')
        ->assertDontSee('consola-react');
});
```

**Paso 3 — verlo fallar:**

```bash
bash "$S/verificar.sh" emergencia-ajustes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/BotonDeEmergenciaApagableTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
```

**Paso 4 — el código:**

a) `config/features.php`: agregar al final del arreglo, después de `'segundo-factor-de-terreno' => false,` y antes del `];`:

```php

    // El botón «Emergencia» de la denuncia ciudadana. Nace ENCENDIDO (es el
    // único interruptor que nace así). Se apaga ante un abuso: apagado, la
    // denuncia no muestra el botón y `POST /denuncia/emergencia` responde
    // «llama al número» sin crear ningún aviso. Se administra desde el panel
    // («Interruptores del sistema») o con
    // `php artisan feature boton-de-emergencia apagada`.
    'boton-de-emergencia' => true,
```

b) `app/Support/Interruptores/InterruptoresAdministrables.php`: dentro de `$interruptores = [ … ]`, después de la entrada de `segundo-factor-de-terreno`, agregar:

```php
            new InterruptorAdministrable(
                clave: 'boton-de-emergencia',
                nombre: 'Botón de emergencia de la denuncia',
                descripcion: 'Muestra el botón «Emergencia» en la denuncia ciudadana: un aviso rápido con la ubicación del teléfono, sin llenar el formulario. Apagado, el botón desaparece y quien intente enviar un aviso recibe el teléfono de emergencia.',
                avisoLegal: null,
                consecuenciaAlApagar: 'Los vecinos dejan de ver el botón «Emergencia» y los avisos rápidos se rechazan con el teléfono de emergencia. El formulario de denuncia sigue funcionando. Úsalo ante un abuso del botón.',
            ),
```

c) `app/Http/Controllers/EmergenciaCiudadanaController.php`:

- Agregar `use Laravel\Pennant\Feature;` entre los `use` (orden alfabético: después de `Illuminate\Http\Request;`).
- Como primera línea del cuerpo de la clase:

  ```php
      /** El interruptor que apaga el botón ante un abuso (config/features.php). */
      public const INTERRUPTOR = 'boton-de-emergencia';

  ```

- Reemplazar el método `pagina()` completo por:

  ```php
      /** Formulario mínimo (dirección + teléfono), en Blade puro y sin JavaScript. */
      public function pagina(): View
      {
          $emergencia = EmergenciaCiudadanaData::armar();

          return view('denuncia.emergencia', [
              'formulario' => FormularioDeDenunciaData::armar(),
              'emergencia' => $emergencia,
              // Apagado: la página muestra el teléfono en vez del formulario.
              'activo' => Feature::active(self::INTERRUPTOR),
              'avisoApagado' => self::avisoDeSaturacion($emergencia->telefono),
          ]);
      }
  ```

d) `app/Http/Requests/EnviarEmergenciaRequest.php`:

- Agregar entre los `use` (orden alfabético): `use App\Http\Controllers\EmergenciaCiudadanaController;`, `use Illuminate\Http\Exceptions\HttpResponseException;` y `use Laravel\Pennant\Feature;`.
- Reemplazar el método `authorize()` (con su comentario) por:

  ```php
      /**
       * Pública: cualquier persona, con o sin sesión. Lo único que la cierra
       * es el interruptor `boton-de-emergencia`, que se apaga ante un abuso.
       * Corre ANTES de validar: apagado, no se gasta el testigo ni se
       * responde nada sobre lo que mandó el cliente.
       */
      public function authorize(): bool
      {
          return Feature::active(EmergenciaCiudadanaController::INTERRUPTOR);
      }

      /** Apagado no es un 403 mudo: la misma respuesta «llama al número» del cupo agotado. */
      protected function failedAuthorization(): void
      {
          throw new HttpResponseException(EmergenciaCiudadanaController::saturado($this, []));
      }
  ```

e) `app/Http/Controllers/DenunciaCiudadanaController.php`: en `formulario()`, cambiar

```php
            'emergencia' => EmergenciaCiudadanaData::armar(),
```

por

```php
            'emergencia' => Feature::active(EmergenciaCiudadanaController::INTERRUPTOR) ? EmergenciaCiudadanaData::armar() : null,
```

(`Feature` ya está importado en ese archivo; `EmergenciaCiudadanaController` está en el mismo espacio de nombres, no necesita `use`.)

f) `resources/views/denuncia/partials/formulario-sin-javascript.blade.php`: envolver el párrafo del enlace de emergencia. Queda así (sólo se agregan las dos líneas `@feature` / `@endfeature`):

```blade
@feature('boton-de-emergencia')
<p class="mb-4">
    <a href="{{ route('denuncia.emergencia') }}"
       class="flex min-h-14 w-full items-center justify-center rounded-lg bg-red-700 px-4 py-3 text-center text-lg font-bold text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
        Emergencia: avisar ahora sin llenar el formulario
    </a>
</p>
@endfeature
```

g) `resources/views/denuncia/emergencia.blade.php`: hay un único `@else` con 8 espacios de sangría (el que sigue al `</div>` de la confirmación con folio y precede a `@if (session('error'))`). Insertar JUSTO ANTES de ese `@else` este bloque, sin borrar nada:

```blade
        @elseif (! $activo)
            <div role="alert" class="rounded-xl border-2 border-red-700 bg-white p-5 text-slate-900">
                <h2 class="text-xl font-semibold">El aviso rápido de emergencia no está disponible ahora</h2>
                <p class="mt-3 text-sm text-slate-700">{{ $avisoApagado }}</p>
                @if ($emergencia->telefonoEnlace)
                    <p class="mt-4">
                        <a href="{{ $emergencia->telefonoEnlace }}"
                           class="inline-flex min-h-11 items-center justify-center rounded-lg border-2 border-red-700 bg-white px-4 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
                            Llamar al {{ $emergencia->telefono }}
                        </a>
                    </p>
                @endif
                <p class="mt-4 text-sm">
                    <a href="{{ route('denuncia.sin-js') }}" class="inline-flex min-h-11 items-center underline">Ir al formulario de denuncia</a>
                </p>
            </div>
```

(Todas las clases de ese bloque ya se usan en el mismo archivo: no hace falta tocar `resources/css/publico.css`.)

**Paso 5 — verde, estilo y tipos:**

```bash
bash "$S/verificar.sh" emergencia-ajustes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/BotonDeEmergenciaApagableTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/Publico/EmergenciaCiudadanaTest.php tests/Feature/Publico/PropsDeLaDenunciaSonDataTest.php'
bash "$S/verificar.sh" emergencia-ajustes 2 './vendor/bin/pint --test config/features.php app/Support/Interruptores/InterruptoresAdministrables.php app/Http/Controllers/EmergenciaCiudadanaController.php app/Http/Requests/EnviarEmergenciaRequest.php app/Http/Controllers/DenunciaCiudadanaController.php tests/Feature/Publico/BotonDeEmergenciaApagableTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
bash "$S/verificar.sh" emergencia-ajustes 2 './vendor/bin/phpstan analyse --memory-limit=2G'
```

**Paso 6 — commit:**

```bash
git add -- tests/Feature/Publico/BotonDeEmergenciaApagableTest.php
git commit --only -m "feat(denuncia): interruptor boton-de-emergencia para apagar el botón ante un abuso" -- tests/Feature/Publico/BotonDeEmergenciaApagableTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php config/features.php app/Support/Interruptores/InterruptoresAdministrables.php app/Http/Controllers/EmergenciaCiudadanaController.php app/Http/Requests/EnviarEmergenciaRequest.php app/Http/Controllers/DenunciaCiudadanaController.php resources/views/denuncia/partials/formulario-sin-javascript.blade.php resources/views/denuncia/emergencia.blade.php
```

## Tarea 3: CHANGELOG, contador del README y verificación final

**Archivos:**

- Modificar: `CHANGELOG.md`
- Modificar: `README.md`

**Paso 1 — `CHANGELOG.md`**, sección `## [Sin publicar]`:

- Bajo `### Agregado`, como PRIMERA viñeta (antes de «**Botón «Emergencia» en la denuncia ciudadana**»):

  ```markdown
  - **El botón «Emergencia» de la denuncia se puede apagar sin desplegar.** Interruptor `boton-de-emergencia` en «Interruptores del sistema» (sólo el administrador, con motivo; también `php artisan feature boton-de-emergencia apagada`). Nace encendido. Apagado, la denuncia deja de mostrar el botón —en la pantalla normal y en la versión sin JavaScript— y un aviso rápido que llegue igual recibe «Llama ahora al 1511» sin crear nada. Es la salida ante un abuso del botón. Candado: `tests/Feature/Publico/BotonDeEmergenciaApagableTest.php`.
  ```

- Bajo `### Corregido`, como PRIMERA viñeta:

  ```markdown
  - **Un aviso de emergencia sin GPS ya no se pierde cuando otro vecino avisó antes desde la misma conexión.** Dos avisos sin ubicación, desde la misma IP y dentro de dos minutos, se tomaban por el mismo aunque dijeran direcciones distintas: en la red celular varias personas comparten IP, y el segundo vecino recibía «recibimos tu aviso» mientras el suyo se descartaba. Ahora, sin ubicación, sólo se consideran el mismo aviso si la dirección coincide (y el teléfono, cuando los dos lo traen). Con ubicación la regla no cambia (menos de 100 metros). Candado: `tests/Feature/Publico/RegistroDeEmergenciaTest.php`.
  ```

**Paso 2 — `README.md:54`:** cambiar `(4820+ pruebas)` por `(4900+ pruebas)`. Nada más en ese archivo.

**Paso 3 — documentación al día:**

```bash
bash "$S/verificar.sh" emergencia-ajustes 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php'
```

**Paso 4 — commit:**

```bash
git commit --only -m "docs: CHANGELOG de los ajustes del botón de emergencia y contador de pruebas del README" -- CHANGELOG.md README.md
```

**Paso 5 — verificación final** (cada comando por separado, en primer plano):

```bash
bash "$S/verificar.sh" emergencia-ajustes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" emergencia-ajustes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" emergencia-ajustes final 'npm run test:js'
bash "$S/verificar.sh" emergencia-ajustes final 'npx tsc --noEmit'
bash "$S/verificar.sh" emergencia-ajustes final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" emergencia-ajustes final './vendor/bin/pint --test'
```

Si algo de la verificación final falla por un archivo que este plan no tocó, no se corrige: se anota el error literal en `.superpowers/minimax/emergencia-ajustes/bloqueo.md`.

## Fuera de alcance

- **Alerta técnica cuando se agota el cupo global del botón.** El mecanismo de alertas técnicas existe, pero pide un contador nuevo (el actual sólo cuenta la API de terreno), una revisión de salud nueva y su registro: es una tarea propia con sus tests, no un agregado de 20 líneas. Mientras tanto, la señal de abuso es la sala (avisos «Emergencia ciudadana» en ráfaga) y la salida es el interruptor de la Tarea 2.
- Cambiar los cupos del limitador (`denuncia.emergencia.*`), su orden o `routes/web.php`.
- Cualquier cambio en `resources/js/` (el botón React ya trata `emergencia = null` y el 429 con mensaje).
- El texto de la notificación de la página de interruptores («Los teléfonos lo ven en segundos»), que no describe bien este interruptor: es de la página, compartido por todos.
- Una entrada en `docs/DESPLIEGUE.md` o en los manuales sobre el interruptor nuevo.
- Normalizar direcciones más allá de mayúsculas y espacios (tildes, abreviaturas «Av.»/«Avenida»).
- Captcha o Turnstile en el botón.

PLAN_LISTO
