# seg-geocerca-precision — un ingreso de terreno con precisión peor que 100 m ya no entra

Rama `feature/geocerca-precision` desde `origin/develop` @ `ed21d6f8`, worktree `/home/cesar/ai-worktrees/seg-geocerca-precision`. Sin push (lo hace el arquitecto). Pendiente 8 de `~/Dev/reports/muni/seguridad-pendientes-20261126.md`; autorizado por César el 30-nov.

## Diagnóstico

- `app/Support/Territorio/IngresoEnLaZona.php:66-68`: con `precision_m` mayor que `ConfiguracionDeGeocerca::precisionMaximaM()` la revisión devuelve `null` («puede ingresar») ANTES de medir la distancia (línea 70). Con la geocerca encendida, una app que declara 150 m —o 2 000 m, que es lo que entrega Android con el permiso de «ubicación aproximada»— entra desde Rancagua o desde cualquier parte. Viene del ajuste §11.3 del spec (`docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md:373-378`, commit `3f2327b5`), que reemplazó el 422 `ubicacion_imprecisa` del §5.2 (`:150-151`). Los tests que hoy fijan ese hueco: `tests/Feature/Geocerca/IngresoEnLaZonaTest.php:110-124` (2.8 y 2.8b), `:164-166` (2.13) y `tests/Feature/Huella/IngresoConHuellaGeocercaTest.php:147-151` (h).
- Los dos caminos de ingreso usan la misma revisión: contraseña en `app/Http/Controllers/Api/TokenTerrenoController.php:127-139` (decide) y `:163-174` (dice «fuera de comuna» tras comprobar la clave, con la misma respuesta para la buena y la mala); huella en `app/Http/Controllers/Api/HuellaIngresoController.php:96-106` (decide antes de consumir el reto) y `:172-179` (lo dice sólo tras una firma válida).
- Bitácora de hoy para el rechazo por zona: `activity('terreno')->causedBy($usuario)->withProperties(['distancia_m' => …])->log('login_fuera_de_comuna')` (`TokenTerrenoController.php:167-170`; la huella suma `'metodo' => 'huella'`, `HuellaIngresoController.php:173-176`). Nunca coordenadas. Con la clave mala no hay nombre: `anotarElRechazo()` deja `Credenciales rechazadas` en `seguridad` con `ip_hash` (`TokenTerrenoController.php:373-381`).
- Límites de hoy: la ruta `POST /api/terreno/token` lleva `LimitarIntentosPorOrigen` (30/min por red, apagado en testing; `routes/api.php:66-68`) y el controlador reserva el cupo de FALLOS por cuenta, 5 cada 15 min (`TokenTerrenoController.php:150-161`); la clave acertada devuelve su reserva, así que un rechazo por zona con la clave buena hoy sólo lo acota el tope por red (test 3.2, `IngresoEnLaZonaTest.php:208-220`). La huella lleva `throttle:terreno-huella-ingreso` (60/min por IP y 10/min por credencial; `routes/api.php:97`, `AppServiceProvider.php:530-537`). La primitiva atómica es `LimiteDeIntentos::reservar($llave, $tope, $segundos)` (`app/Support/Seguridad/LimiteDeIntentos.php:197-205`); el 429 de terreno en JSON (`demasiados_intentos` + `Retry-After`) sólo se arma para la ruta `api.terreno.token` (`bootstrap/app.php:643-650`), no para la huella.
- El umbral ya es configurable: `despacho.geocerca.precision_maxima_m` (`config/despacho.php:634`, `DESPACHO_GEOCERCA_PRECISION_MAXIMA_M`, por omisión 100, acotado 10–1000 en `ConfiguracionDeGeocerca.php:41-44`). Se conserva. El límite es inclusivo: 100 m exactos deciden (test 2.8c).
- La app no necesita cambios para mostrar el texto: `ingresar()` lanza `cuerpo.message` de cualquier respuesta no OK (`resources/app-terreno/api.js:397-399`) y la huella muestra el mensaje del servidor cuando el rechazo trae `codigo_de_error` (`resources/app-terreno/turno.ts:2023-2028`); sólo `huella_no_valida`/`huella_cambiada` borran la llave (`:2002`). La APK 1.3.10 ya instalada muestra el mensaje nuevo tal cual. El único archivo de la app que queda mintiendo es un test: `resources/app-terreno/api-geocerca.test.ts:90-95` («un ingreso con mala precisión entra»).
- Con el interruptor `geocerca-de-terreno` apagado nada de esto corre (`TokenTerrenoController.php:127`, `HuellaIngresoController.php:96`): **no cambia nada, y se prueba**.

## Decisiones de diseño

1. **Qué se rechaza.** Con la geocerca encendida, `precision_m > precision_maxima_m` responde 422 `{message, codigo_de_error: 'ubicacion_imprecisa'}` esté donde esté la lectura: no se mide la distancia. Sin `precision_m` (la app no la manda si el teléfono no la entrega) sigue decidiendo por las coordenadas, como hoy (test 2.9): no se toca en este plan.
2. **Texto:** «No pudimos confirmar tu ubicación: la señal de GPS es débil. Sal a un lugar despejado, espera unos segundos y vuelve a intentarlo. Si sigue igual, revisa que la app tenga el permiso de ubicación precisa.» (tuteo, sin voseo: `SinVoseoEnLaApiDeTerrenoTest`).
3. **Cuándo se dice.** Igual que «fuera de comuna»: se decide antes de mirar la cuenta y se DICE después de comprobarla, para dejar constancia de quién lo intentó. Contraseña: misma respuesta con la clave buena, la mala y la cuenta inexistente (no confirma credenciales), y la clave mala gasta el cupo de fallos de siempre. Huella: sólo tras una firma válida y con todo lo demás aprobado (antes es `huella_no_valida`); el reto queda consumido, sin token, sin uso de la credencial y sin registrar el teléfono. «Sin ubicación» no cambia (se dice antes de la cuenta y sin consumir el reto).
4. **Bitácora.** Cuenta comprobada: `activity('terreno')->causedBy($usuario)->log('login_ubicacion_imprecisa')` con `precision_m` (entero, tope 99 999) y, en la huella, `metodo: 'huella'`. Ni coordenadas ni distancia (Ley 21.719: la precisión declarada es un número de diagnóstico, no una posición). Clave mala o cuenta inexistente: el `Credenciales rechazadas` anónimo de siempre.
5. **Reintento acotado.** Cupo propio por CUENTA, compartido por contraseña y huella: `despacho.geocerca.reintentos_por_precision` (10 por omisión, acotado 1–60) rechazos por precisión cada `seguridad.fallos_por_cuenta_minutos` (15 min), llave `intentos:precision:{id de usuario}`, con la primitiva atómica `LimiteDeIntentos::reservar()`. Sólo se cobra con la cuenta ya comprobada (quien no tiene la clave no puede gastarlo; a ese lo frena el cupo de fallos). Pasado el tope: 429 `{message: LimiteDeIntentos::aviso(…), codigo_de_error: 'demasiados_intentos'}` con `Retry-After`, y ya no se escribe otra fila en la bitácora. Una lectura buena entra aunque el cupo esté agotado. No toca el cupo de fallos: un mal GPS no bloquea el panel ni la recuperación de contraseña.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. `IngresoEnLaZona` ya es un objeto de valor con un código por motivo: gana un tercer código y un método que concentra lo que los dos controladores repetían (anotar y responder). El freno reutiliza la primitiva existente. Un Strategy o un Chain of Responsibility para tres motivos sería más código que el problema.

## Tarea 0 — Preparar el worktree (sin commit)

Si falta `vendor/`: `~/bin/carga-segura seg-geoprec-composer -- composer install --no-interaction --prefer-dist` desde la raíz del worktree (no copiar `vendor/` de otro worktree). Si falta `node_modules/`: `~/bin/carga-segura seg-geoprec-npm -- npm ci`. No leer ni crear `.env`.

## Tarea 1 — La regla, el cupo y los dos caminos de ingreso

Archivos: `app/Support/Territorio/IngresoEnLaZona.php`, `app/Support/Territorio/ConfiguracionDeGeocerca.php`, `app/Support/Seguridad/LimiteDeIntentos.php`, `config/despacho.php`, `.env.example`, `app/Http/Controllers/Api/TokenTerrenoController.php`, `app/Http/Controllers/Api/HuellaIngresoController.php`. Tests: `tests/Pest.php` (un helper), `tests/Feature/Geocerca/IngresoEnLaZonaTest.php`, `tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`.

### 1.1 Tests primero (rojo)

**`tests/Pest.php`**, junto a `geoRancagua()`:

```php
/** El 422 del ingreso con una lectura peor que `precision_maxima_m` (contraseña y huella). */
function geoRechazoPorPrecision(): array
{
    return [
        'message' => 'No pudimos confirmar tu ubicación: la señal de GPS es débil. Sal a un lugar despejado, espera unos segundos y vuelve a intentarlo. Si sigue igual, revisa que la app tenga el permiso de ubicación precisa.',
        'codigo_de_error' => 'ubicacion_imprecisa',
    ];
}
```

**`tests/Feature/Geocerca/IngresoEnLaZonaTest.php`.** Agregar `use App\Support\Seguridad\LimiteDeIntentos;`, `use App\Support\Terreno\DesafioDeIngreso;` y, junto a `rechazosPorZona()`:

```php
function rechazosPorPrecision(): int
{
    return Activity::query()->where('log_name', 'terreno')->where('description', 'login_ubicacion_imprecisa')->count();
}
```

Se ELIMINAN los tests (2.8), (2.8b) y (2.13) (fijaban el hueco) y en su lugar van estos. (2.8c) y (2.9) quedan como están.

```php
it('(2.8) con precisión de 150 m no entra, esté dentro o fuera de la comuna: 422 ubicacion_imprecisa y sin token', function (string $donde) {
    Feature::activate('geocerca-de-terreno');

    ingresoDeTerreno(conUbicacion($donde === 'dentro' ? geoPlaza() : geoAlNorte(30000), 150.0))
        ->assertUnprocessable()
        ->assertExactJson(geoRechazoPorPrecision());

    expect($this->patrullero->tokens()->count())->toBe(0)
        ->and(rechazosPorZona())->toBe(0)
        ->and(rechazosPorPrecision())->toBe(1);
})->with(['dentro de la comuna' => ['dentro'], 'a 30 km' => ['fuera']]);

it('(2.8a) con precisión de 100 m o de 50 m dentro de la comuna entrega el token', function (float $precision) {
    Feature::activate('geocerca-de-terreno');

    ingresoDeTerreno(conUbicacion(geoPlaza(), $precision))->assertOk()->assertJsonStructure(['token']);

    expect(rechazosPorPrecision())->toBe(0);
})->with([[100.0], [50.0]]);

it('(2.8b) fuera de la comuna con buena precisión se rechaza por zona, como hoy', function () {
    Feature::activate('geocerca-de-terreno');

    ingresoDeTerreno(conUbicacion(geoAlNorte(3000), 50.0))
        ->assertUnprocessable()
        ->assertExactJson(['message' => 'Solo puedes iniciar turno dentro de Graneros.', 'codigo_de_error' => 'fuera_de_comuna']);

    expect(rechazosPorZona())->toBe(1)->and(rechazosPorPrecision())->toBe(0);
});

it('(2.8d) el rechazo por precisión queda en la bitácora con quién y con qué precisión, sin coordenadas ni distancia', function () {
    Feature::activate('geocerca-de-terreno');

    ingresoDeTerreno(conUbicacion(geoRancagua(), 150.4))->assertUnprocessable();

    $registro = Activity::query()->where('description', 'login_ubicacion_imprecisa')->sole();

    expect($registro->log_name)->toBe('terreno')
        ->and((int) $registro->causer_id)->toBe($this->patrullero->id)
        ->and($registro->properties->toArray())->toBe(['precision_m' => 150])
        ->and(json_encode($registro->properties))->not->toContain('34.17')->not->toContain('70.74');
});

it('(2.8e) con mala precisión, la clave mala y la cuenta inexistente responden exactamente lo mismo que la buena y no dejan el registro con nombre', function () {
    Feature::activate('geocerca-de-terreno');

    $buena = ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0));
    $mala = ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0), 'otra-clave');
    $noExiste = $this->postJson('/api/terreno/token', [
        'email' => 'nadie-'.$this->patrullero->id.'@ejemplo.invalid',
        'password' => 'otra-clave',
        'dispositivo' => 'app-terreno',
        ...conUbicacion(geoPlaza(), 150.0),
    ]);

    expect($buena->getStatusCode())->toBe(422)
        ->and($mala->getStatusCode())->toBe(422)
        ->and($mala->getContent())->toBe($buena->getContent())
        ->and($noExiste->getStatusCode())->toBe(422)
        ->and($noExiste->getContent())->toBe($buena->getContent())
        ->and(rechazosPorPrecision())->toBe(1)
        ->and(Activity::query()->where('log_name', 'seguridad')->where('description', 'Credenciales rechazadas')->count())->toBe(2);
});

it('(2.8f) con el interruptor apagado la precisión no decide nada: 150 m desde Rancagua entrega el token y no deja registro', function () {
    ingresoDeTerreno(conUbicacion(geoRancagua(), 150.0))->assertOk()->assertJsonStructure(['token']);

    expect(rechazosPorPrecision())->toBe(0)->and(rechazosPorZona())->toBe(0);
});

it('(2.8g) con el segundo factor exigido, la mala precisión se rechaza en el primer paso: no hay desafío', function () {
    Feature::activate('geocerca-de-terreno');
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    ingresoDeTerreno([...conUbicacion(geoPlaza(), 150.0), 'acepta_segundo_factor' => true])
        ->assertUnprocessable()
        ->assertExactJson(geoRechazoPorPrecision());
});

it('(2.8h) una precisión absurda no revienta ni llega entera a la bitácora', function () {
    Feature::activate('geocerca-de-terreno');

    ingresoDeTerreno(conUbicacion(geoPlaza(), 1.0e15))->assertUnprocessable()->assertExactJson(geoRechazoPorPrecision());

    expect(Activity::query()->where('description', 'login_ubicacion_imprecisa')->sole()->properties['precision_m'])->toBe(99999);
});

it('(2.13) el umbral sigue saliendo de la configuración: con 200 m de tope, 150 m dentro entra', function () {
    Feature::activate('geocerca-de-terreno');
    config(['despacho.geocerca.precision_maxima_m' => 200]);

    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertOk()->assertJsonStructure(['token']);
});
```

Al final del archivo, tras (3.4):

```php
it('(3.5) con la clave buena, el rechazo por precisión tiene su propio cupo por cuenta: al tope responde 429, deja de anotar y una lectura buena igual entra', function () {
    cupoDelIngresoAPrueba();
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    $this->freezeTime();
    Feature::activate('geocerca-de-terreno');

    foreach (range(1, 3) as $intento) {
        ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertUnprocessable()->assertExactJson(geoRechazoPorPrecision());
    }

    $frenado = ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))
        ->assertStatus(429)
        ->assertJsonPath('codigo_de_error', 'demasiados_intentos');

    expect((int) $frenado->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(900)
        ->and((string) $frenado->json('message'))->toStartWith('Demasiados intentos.')
        ->and(rechazosPorPrecision())->toBe(3)
        ->and($this->patrullero->tokens()->count())->toBe(0);

    ingresoDeTerreno(conUbicacion(geoPlaza()))->assertOk()->assertJsonStructure(['token']);
});

it('(3.6) el cupo de la precisión se abre de nuevo al vencer la ventana', function () {
    cupoDelIngresoAPrueba();
    config(['despacho.geocerca.reintentos_por_precision' => 2]);
    $this->freezeTime();
    Feature::activate('geocerca-de-terreno');

    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertUnprocessable();
    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertUnprocessable();
    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertStatus(429);

    $this->travel(15 * 60 + 1)->seconds();

    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertUnprocessable()->assertExactJson(geoRechazoPorPrecision());

    expect(rechazosPorPrecision())->toBe(3);
});

it('(3.7) la clave mala con mala precisión no gasta el cupo de la precisión: la frena el de fallos, con el umbral de siempre', function () {
    cupoDelIngresoAPrueba();
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    $this->freezeTime();
    Feature::activate('geocerca-de-terreno');

    foreach (range(1, 4) as $intento) {
        ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0), 'otra-clave')->assertUnprocessable()->assertExactJson(geoRechazoPorPrecision());
    }

    // Cuatro fallos no frenan la cuenta (tope 5) y el cupo de la precisión sigue entero: tres con la clave buena.
    foreach (range(1, 3) as $intento) {
        ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertUnprocessable()->assertExactJson(geoRechazoPorPrecision());
    }

    expect(rechazosPorPrecision())->toBe(3)
        ->and(Activity::query()->where('log_name', 'seguridad')->where('description', 'Credenciales rechazadas')->count())->toBe(4);

    // El quinto y el sexto fallo: el cupo de FALLOS por cuenta responde su 429.
    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0), 'otra-clave')->assertUnprocessable();
    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0), 'otra-clave')->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');
});

it('(3.8) el tope del cupo de la precisión sale de la configuración, acotado', function () {
    expect(ConfiguracionDeGeocerca::reintentosPorPrecision())->toBe(10);

    config(['despacho.geocerca.reintentos_por_precision' => 0]);
    expect(ConfiguracionDeGeocerca::reintentosPorPrecision())->toBe(1);

    config(['despacho.geocerca.reintentos_por_precision' => 5000]);
    expect(ConfiguracionDeGeocerca::reintentosPorPrecision())->toBe(60);

    expect(LimiteDeIntentos::llaveDeLaPrecision($this->patrullero))->toBe('intentos:precision:'.$this->patrullero->id);
});
```

(3.8) necesita `use App\Support\Territorio\ConfiguracionDeGeocerca;` en el archivo. El comentario de cabecera del archivo (líneas 17-20) se actualiza: «§5.2, §9.1 y el ajuste del 30-nov: la mala precisión no entra».

**`tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`.** Agregar `use App\Support\Seguridad\LimiteDeIntentos;` y, en el `beforeEach`, `$this->porPrecision = fn (): int => Activity::query()->where('description', 'login_ubicacion_imprecisa')->count();`. Se ELIMINA el test (h) («una lectura imprecisa no rechaza») y en su lugar van:

```php
it('(h) con precisión de 150 m y firma buena no entra, dentro o fuera: 422 ubicacion_imprecisa, nada emitido y la precisión en la bitácora', function (string $donde): void {
    Feature::activate('geocerca-de-terreno');

    $respuesta = ($this->entrar)([...$this->equipo->cuerpo(($this->reto)()), ...($this->donde)($donde === 'dentro' ? geoPlaza() : geoAlNorte(30000), 150)])
        ->assertStatus(422)
        ->assertExactJson(geoRechazoPorPrecision());

    expect($respuesta->headers->get('Cache-Control'))->toContain('no-store')
        ->and(PersonalAccessToken::query()->count())->toBe(0)
        ->and(CredencialDeHuella::query()->count())->toBe(1)
        ->and($this->equipo->credencial->fresh()->ultimo_uso_en)->toBeNull()
        ->and(Activity::query()->where('description', 'mfa.verificado')->count())->toBe(0)
        ->and(($this->fueraDeComuna)())->toBe(0);

    $traza = Activity::query()->where('description', 'login_ubicacion_imprecisa')->sole();
    $propiedades = $traza->properties->toArray();
    ksort($propiedades);

    expect($traza->log_name)->toBe('terreno')
        ->and($traza->causer_id)->toBe($this->patrullero->id)
        ->and($propiedades)->toBe(['metodo' => 'huella', 'precision_m' => 150]);
})->with(['dentro de la comuna' => ['dentro'], 'a 30 km' => ['fuera']]);

it('(h2) el reto rechazado por precisión quedó consumido', function (): void {
    Feature::activate('geocerca-de-terreno');
    $cuerpo = [...$this->equipo->cuerpo(($this->reto)()), ...($this->donde)(geoPlaza(), 150)];

    ($this->entrar)($cuerpo)->assertStatus(422)->assertJsonPath('codigo_de_error', 'ubicacion_imprecisa');
    ($this->entrar)($cuerpo)->assertStatus(422)->assertExactJson(HUELLA_NO_VALIDA);
});

it('(h3) con mala precisión y la firma alterada responde huella_no_valida y no deja el registro con nombre', function (): void {
    Feature::activate('geocerca-de-terreno');

    ($this->entrar)([...$this->equipo->cuerpo(($this->reto)(), 'otro mensaje'), ...($this->donde)(geoPlaza(), 150)])
        ->assertStatus(422)->assertExactJson(HUELLA_NO_VALIDA);

    expect(($this->porPrecision)())->toBe(0);
});

it('(h4) con precisión de 100 m o de 50 m dentro de la comuna entra', function (float $precision): void {
    Feature::activate('geocerca-de-terreno');

    ($this->entrar)([...$this->equipo->cuerpo(($this->reto)()), ...($this->donde)(geoPlaza(), $precision)])
        ->assertOk()->assertJsonStructure(['token']);

    expect(($this->porPrecision)())->toBe(0);
})->with([[100.0], [50.0]]);

it('(h5) con la geocerca apagada la precisión no decide nada: 150 m desde Rancagua entra', function (): void {
    ($this->entrar)([...$this->equipo->cuerpo(($this->reto)()), ...($this->donde)(geoRancagua(), 150)])
        ->assertOk()->assertJsonStructure(['token']);

    expect(($this->porPrecision)())->toBe(0);
});

it('(h6) el cupo de la precisión es de la cuenta y la huella lo comparte: al tope, 429 en JSON, sin guardar y sin otra fila', function (): void {
    Feature::activate('geocerca-de-terreno');
    config(['despacho.geocerca.reintentos_por_precision' => 2]);
    $this->freezeTime();

    $intentar = fn (): TestResponse => ($this->entrar)([...$this->equipo->cuerpo(($this->reto)()), ...($this->donde)(geoPlaza(), 150)]);

    $intentar()->assertStatus(422)->assertExactJson(geoRechazoPorPrecision());
    $intentar()->assertStatus(422)->assertExactJson(geoRechazoPorPrecision());

    $frenado = $intentar()->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');

    expect((int) $frenado->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(900)
        ->and((string) $frenado->json('message'))->toStartWith('Demasiados intentos.')
        ->and($frenado->headers->get('Cache-Control'))->toContain('no-store')
        ->and(($this->porPrecision)())->toBe(2)
        ->and(PersonalAccessToken::query()->count())->toBe(0)
        ->and(CredencialDeHuella::query()->count())->toBe(1)
        // La misma llave que cobra el ingreso con contraseña: ya está agotada.
        ->and(LimiteDeIntentos::cobrarALaPrecision($this->patrullero))->toBeInt();
});

it('(h7) con mala precisión y el teléfono revocado, el 403 de hoy va primero', function (): void {
    Feature::activate('geocerca-de-terreno');
    $this->equipo->telefono->forceFill(['revocado_en' => now()])->save();

    ($this->entrar)([...$this->equipo->cuerpo(($this->reto)()), ...($this->donde)(geoPlaza(), 150)])
        ->assertForbidden()->assertJsonPath('codigo_de_error', 'telefono_revocado')->assertJsonMissingPath('token');

    expect(($this->porPrecision)())->toBe(0);
});
```

Si `$this->donde` rechaza un `float` en (h4) por su firma (`float $precision = 12`), no se toca el helper: el dataset ya entrega `float`. Los demás tests de ambos archivos NO se tocan y tienen que seguir verdes; si alguno falla con la regla nueva, no se cambia su aserción: se reporta en `reporte.md` con el porqué.

### 1.2 Implementación

1. **`config/despacho.php`** (bloque `geocerca`, tras `aviso_supervisor_min`): `'reintentos_por_precision' => VariableDeEntorno::entero(env('DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION'), 10),`. **`.env.example`**, tras la línea 414: `# DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION=10` (comentada, como sus vecinas; sin ella `DocumentacionAlDiaTest` falla).
2. **`ConfiguracionDeGeocerca`**: `public static function reintentosPorPrecision(): int { return self::acotado('reintentos_por_precision', 10, 1, 60); }` con su doc («Rechazos por mala precisión que se le dicen a una cuenta por ventana, en el ingreso»).
3. **`LimiteDeIntentos`** (junto a `llaveDeLaRecuperacion`):
   - `public static function llaveDeLaPrecision(User $usuario): string` → `'intentos:precision:'.$usuario->getKey()`.
   - `public static function cobrarALaPrecision(User $usuario): ?int` → `self::reservar(self::llaveDeLaPrecision($usuario), ConfiguracionDeGeocerca::reintentosPorPrecision(), max(1, (int) config('seguridad.fallos_por_cuenta_minutos', 15)) * 60)`. Sin `Timebox`: se llama con la cuenta ya comprobada, no hay nada que tapar. Doc: contador aparte del de fallos; sólo con la cuenta comprobada (contraseña acertada o firma válida); ventana fija desde el primer rechazo; null = sigue, int = segundos de espera. Actualizar el doc de la clase («Los dos cupos…») con una línea que lo nombre.
4. **`IngresoEnLaZona`**:
   - `public const string UBICACION_IMPRECISA = 'ubicacion_imprecisa';` y `private const int PRECISION_MAXIMA_EN_LA_BITACORA_M = 99_999;`.
   - El constructor gana `public ?int $precisionM = null`.
   - En `revisar()`, la rama de la línea 66 pasa a devolver `new self(self::UBICACION_IMPRECISA, '<texto de la decisión 2>', null, (int) round(min($precisionM, self::PRECISION_MAXIMA_EN_LA_BITACORA_M)))`. El orden no cambia: primero «sin ubicación», después la precisión, después la distancia (con mala precisión NO se mide la distancia).
   - `public function seDiceSinMirarLaCuenta(): bool` → `$this->codigo === self::SIN_UBICACION`.
   - `public function responderA(User $usuario, array $extra = []): JsonResponse` (`@param array<string, string> $extra`): si el código es `UBICACION_IMPRECISA`, `$espera = LimiteDeIntentos::cobrarALaPrecision($usuario)`; con `$espera !== null` devuelve, SIN anotar, `response()->json(['message' => LimiteDeIntentos::aviso($espera), 'codigo_de_error' => 'demasiados_intentos'], Response::HTTP_TOO_MANY_REQUESTS, ['Retry-After' => (string) $espera])` (el mismo cuerpo de `bootstrap/app.php:645-649`). Si no, `activity('terreno')->causedBy($usuario)->withProperties([...$propias, ...$extra])->log($evento)` y `return $this->respuesta()`, donde para `FUERA_DE_COMUNA` `$propias = ['distancia_m' => $this->distanciaM]` y `$evento = 'login_fuera_de_comuna'` (exactamente lo de hoy), y para `UBICACION_IMPRECISA` `$propias = ['precision_m' => $this->precisionM]` y `$evento = 'login_ubicacion_imprecisa'`. Se devuelve, no se lanza: la huella lo llama dentro de su transacción.
   - Doc de la clase: reemplazar «una lectura imprecisa … nunca rechaza (§11.3)…» por la regla nueva (30-nov-2026: peor que `precision_maxima_m` no entra; se dice tras comprobar la cuenta; se anota la precisión declarada, nunca coordenadas ni distancia; reintento acotado por cuenta).
5. **`TokenTerrenoController`**: `$fueraDeComuna` pasa a `$rechazoDeZona`. Línea 134: `if ($rechazo !== null && $rechazo->seDiceSinMirarLaCuenta()) { return $rechazo->respuesta(); }`. El bloque 163-174 queda: con `$usuario === null`, `self::anotarElRechazo($request); return $rechazoDeZona->respuesta();`; si no, `return $rechazoDeZona->responderA($usuario);`. Actualizar los dos comentarios (119-124 y 141-149): «imprecisa» ya no va antes del cupo; va con «fuera de comuna», después del cupo de fallos y con la misma respuesta para la clave buena y la mala. Nada más del controlador cambia (el `acierto()` de la línea 160 se conserva: la clave acertada devuelve su reserva también cuando el rechazo es por precisión).
6. **`HuellaIngresoController`**: `$fueraDeComuna` pasa a `$rechazoDeZona` (propiedad del closure, firma de `resolver()` y usos). El bloque 172-179 queda `if ($rechazoDeZona !== null) { return $rechazoDeZona->responderA($cuenta, ['metodo' => self::METODO]); }`. La línea 103 puede usar `seDiceSinMirarLaCuenta()`. Actualizar el doc «GEOCERCA» de la clase (41-45) y el comentario 170-171 para nombrar la mala precisión junto a «fuera de comuna».

Sin migraciones. Sin cambios en rutas, en `bootstrap/app.php` ni en la app (`resources/app-terreno/*.js|*.ts` de producción, `android/`).

### 1.3 Verificación (desde la raíz del worktree)

- ANTES de implementar, con los tests ya escritos (rojo):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 1 --rojo '~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'`
  Deben fallar al menos (2.8), (2.8d), (2.8e), (2.8g), (2.8h), (3.5)–(3.8), (h), (h2), (h3), (h6) y (h7). (2.8a), (2.8b), (2.8f), (2.13), (h4) y (h5) pasan ya: fijan lo que NO debe cambiar.
- Después (verde):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 1 '~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php tests/Feature/Geocerca/BaseDeLaGeocercaTest.php tests/Feature/DocumentacionAlDiaTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 1 './vendor/bin/pint --test app/Support/Territorio/IngresoEnLaZona.php app/Support/Territorio/ConfiguracionDeGeocerca.php app/Support/Seguridad/LimiteDeIntentos.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Controllers/Api/HuellaIngresoController.php config/despacho.php tests/Pest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'`

Commit (`git commit --only -- <rutas>`): `fix(geocerca): un ingreso con precisión peor que el tope ya no entra; se anota y tiene cupo por cuenta`.

## Tarea 2 — Documentación, registro de cambios y el contrato del lado de la app

1. **`CHANGELOG.md`**, bajo `## [Sin publicar]`, en su primer `### Cambiado` (el que está antes del siguiente `## [`; si no hubiera, crearlo tras `### Agregado`), una línea:
   `- **Geocerca: un ingreso con mala precisión ya no entra.** Con `geocerca-de-terreno` encendido, la app de terreno que declara una ubicación con precisión peor que `DESPACHO_GEOCERCA_PRECISION_MAXIMA_M` (100 m) recibe un 422 `ubicacion_imprecisa` con el aviso de reintentar con mejor señal, con contraseña y con huella, esté dentro o fuera de la comuna (antes entraba desde cualquier lugar y el turno partía «sin confirmar»). El rechazo queda en `activity_log` (`terreno`, `login_ubicacion_imprecisa`: quién y qué precisión declaró, sin coordenadas) y tiene un cupo propio por cuenta: `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION` (10) cada 15 minutos; después, 429 con `Retry-After`. Con el interruptor apagado no cambia nada. **Al desplegar:** nada (sin migraciones; la variable nueva es opcional); la APK 1.3.10 ya muestra el aviso.`
2. **`docs/DESPLIEGUE.md`**, sección «Encender la geocerca de terreno» (línea ~2173):
   - en el párrafo inicial, tras «solo se puede iniciar sesión dentro de la comuna más el margen», agregar «y con una lectura de GPS de 100 m o mejor (peor que eso, la app pide reintentar con mejor señal)»;
   - punto 2: corregir `DESPACHO_GEOCERCA_PRECISION_MAXIMA_M=100` a «un punto del rastro menos preciso que esto no decide, y un ingreso menos preciso que esto se rechaza»; agregar `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION=10`: «rechazos por mala precisión que se le dicen a una cuenta cada `SEGURIDAD_FALLOS_POR_CUENTA_MINUTOS` (15); después responde 429»;
   - punto 4: sumar `login_ubicacion_imprecisa` (quién lo intentó y la precisión declarada, sin coordenadas);
   - punto 6: agregar que la precisión también la declara el teléfono: la regla cierra el ingreso de la app sin modificar con GPS malo o permiso de ubicación aproximada, no el de un teléfono que miente.
3. **`docs/seguridad/limites-de-intentos.md`**, en «Fuera de alcance» (línea ~133) o en una sección corta nueva antes de ella: el cupo `intentos:precision:{id}` (qué cuenta, cuánto, que no comparte contador con el de fallos y que sólo se cobra con la cuenta comprobada).
4. **`docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md`**: al final, `## 12. Ajuste del 30-nov (César)`: el punto 3 del §11 queda sin efecto para el ingreso; vuelve el 422 `ubicacion_imprecisa` del §5.2 con el texto nuevo, dicho tras comprobar la cuenta, con bitácora y cupo. El estado «sin confirmar» de la sala no cambia (turno sin lectura precisa todavía).
5. **`resources/app-terreno/api-geocerca.test.ts`** (sólo el test; ningún archivo de producción de la app): en el `it.each` de la línea 81 agregar la fila `['ubicacion_imprecisa', '<texto de la decisión 2>']`; reemplazar el test de las líneas 90-95 por uno que afirme que el 429 `demasiados_intentos` también llega con el mensaje del servidor (`servidor(429, { message: 'Demasiados intentos. Por seguridad, espera 15 minutos antes de volver a intentarlo.', codigo_de_error: 'demasiados_intentos' })` → `rejects.toThrow('Demasiados intentos.')`); el comentario de cabecera vuelve a «los tres 422». Este test pasa antes y después (la app ya reenvía el mensaje): no hay rojo, fija el contrato.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 2 '~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/DocumentacionAlDiaTest.php tests/Feature/SinVoseoEnLaApiDeTerrenoTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 2 '~/bin/carga-segura seg-geoprec-vitest -- npx vitest run resources/app-terreno/api-geocerca.test.ts'`

Commit: `docs(geocerca): el ingreso con mala precisión se rechaza; registro de cambios, despliegue y contrato de la app`.

## Verificación final

Todo con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision final '<comando>'`:

- `~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/Geocerca tests/Feature/Huella tests/Feature/Interruptores/GeocercaYHuellaConvivenTest.php tests/Feature/Interruptores/GeocercaYHuellaSimultaneasTest.php tests/Feature/TokenAppTerrenoTest.php tests/Feature/LimiteDeIntentosTest.php tests/Feature/LimitesEnLasPuertasTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/SinVoseoEnLaApiDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php`
- `~/bin/carga-segura seg-geoprec-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G`
- `~/bin/carga-segura seg-geoprec-vitest -- npx vitest run resources/app-terreno/api-geocerca.test.ts`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

No correr la suite completa (la corre el CI). Nunca `pkill`. No leer `.env`.

## Fuera de alcance

- La app: `resources/app-terreno/*.js|*.ts` de producción, `android/`, versión de la APK. En particular `ubicacionParaIngresar()` (`resources/app-terreno/ubicacion-de-ingreso.ts:36`, `maximumAge: 30_000` y una sola lectura): un reintento dentro de 30 s puede reenviar la misma lectura mala. Mejorarla (esperar una lectura ≤ 100 m antes de enviar) es una tarea de APK aparte.
- El ingreso sin `precision_m` (sigue decidiendo por coordenadas), el margen, la histéresis, la máquina de zona, el rastro, el estado «sin confirmar» de la sala y su eventual tope de tiempo.
- Los tokens ya emitidos (duran 30 días): la regla rige al ingresar, no sobre sesiones abiertas.
- El cupo de fallos por cuenta, el tope por red, `throttle:terreno-huella-ingreso`, `bootstrap/app.php`, rutas, migraciones, interruptores y sus guardas de encendido.
- Push, PR, merge, despliegue y el encendido de `geocerca-de-terreno`.

## Crítica del plan

- **Zona sensible (autenticación de terreno): la aprobación del primer revisor es provisional y la confirma otra casa** (no Codex y Copilot entre sí; en muni no hay Copilot: Antigravity → Codex → Claude).
- **Qué cierra y qué no.** Cierra el ingreso de la app sin modificar que reporta mala precisión (GPS malo bajo techo, permiso de «ubicación aproximada», GPS desactivado con ubicación por red). NO cierra a quien falsifica la posición: latitud, longitud y precisión las declara el cliente (ya documentado en `DESPLIEGUE.md`, punto 6). No se vende como control de acceso.
- **Oráculo de credenciales.** Una petición con mala precisión responde lo mismo con la clave buena, la mala y la cuenta inexistente (test 2.8e). Queda una diferencia por CONTEO: la clave mala se frena al sexto intento (cupo de fallos) y la buena al undécimo (cupo de precisión). No entrega nada nuevo: quien prueba claves ya obtiene la confirmación directa declarando una posición precisa dentro de la comuna, y en ambos casos paga el mismo cupo de fallos (5 cada 15 min). Es la misma asimetría que hoy tiene «fuera de comuna» (test 3.2).
- **Riesgo operativo.** Un patrullero con mal GPS al iniciar turno queda fuera hasta conseguir señal, y tras 10 rechazos espera hasta 15 min. Es lo pedido; el tope es configurable y un buen GPS entra aunque el cupo esté agotado. La lectura en caché de 30 s de la app (fuera de alcance) puede gastar reintentos sin que la lectura cambie: el texto pide «espera unos segundos».
- **Bitácora.** A lo más 10 filas por cuenta cada 15 min por este motivo; `precision_m` acotado a 99 999 (el campo acepta cualquier número ≥ 0 y no se endurece la validación para no cambiar el comportamiento con el interruptor apagado).
- **Tests existentes que cambian a propósito:** (2.8), (2.8b), (2.13) de `IngresoEnLaZonaTest` y (h) de `IngresoConHuellaGeocercaTest` afirmaban el comportamiento que se corrige; se reemplazan, no se adaptan otros.
- **No ejecutado por el arquitecto:** el worktree no tiene `vendor/` ni `node_modules/` y el encargo era de sólo lectura; los tests de este plan no se corrieron. Puntos a mirar en el rojo/verde: que `$this->travel()` venza la ventana del limitador en el almacén de caché de testing (3.6) y que `throttle:terreno-huella-ingreso` (10/min por credencial) no se cruce en (h6) (son 6 peticiones).

PLAN_LISTO
