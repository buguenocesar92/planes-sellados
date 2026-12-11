# Plan: APP_URL falla cerrado fuera de local/testing + test de comportamiento del origen de URLs

## Diagnóstico

**Hallazgo 1: con APP_URL vacía el enlace vuelve a salir del Host de la petición**
- `app/Providers/AppServiceProvider.php:371` llama a `URL::forceRootUrl((string) config('app.url'));`.
- En el vendor instalado, `UrlGenerator::forceRootUrl()` (`vendor/laravel/framework/src/Illuminate/Routing/UrlGenerator.php:777-782`) hace `$this->forcedRoot = $root ? rtrim($root, '/') : null;`. Con `''`, el resultado es `null`, y `formatRoot()` (`:648`) cae a `$this->request->root()`, que es el Host de quien pide.
- El esquema tampoco sale de APP_URL: `formatScheme()` (`:349`) usa `forceScheme` o el esquema de la petición. Solo en producción se fuerza https (`AppServiceProvider.php:374-376`).
- `config/app.php:27` declara `'url' => env('APP_URL', 'http://localhost')`. El valor por omisión solo se usa si la variable **no existe**. Con `APP_URL=` en el entorno llega `''`.
- La única guarda está en `ArranqueDeProduccion::problemasDeLaUrl()` (`app/Support/Seguridad/ArranqueDeProduccion.php:204-214`). Tiene dos huecos:
  - Solo actúa con `APP_ENV=production` (`problemas()`, `:58-62`).
  - `comprobar()` sale antes si `app.key` está vacía (`:79-81`).
- `comprobar()` se llama en `AppServiceProvider.php:128`, antes del `forceRootUrl` de la línea 371.
- El repo ya tiene un patrón para guardas que valen "en todo entorno salvo local y testing": `comprobarElEmuladorDeFirestore()` (`ArranqueDeProduccion.php:110-123`). Lanza `RuntimeException` con un mensaje que nombra la variable y nunca su valor.

**Decisión: la guarda va en `ArranqueDeProduccion`, en un método nuevo `comprobarLaUrlDeLaAplicacion()`, llamado al principio de `comprobar()` y antes del atajo de `app.key`.** Razones:
1. Es el sitio donde el repo corta el arranque, con su estilo de mensaje y sus tests (`tests/Feature/ArranqueDeProduccionTest.php`).
2. Ya corre en la línea 128, antes del `forceRootUrl` de la 371. El orden queda garantizado sin tocar el proveedor.
3. Si va antes del atajo de `app.key`, cierra también el segundo hueco. Esto no rompe el build de Docker: la etapa vendor (`Dockerfile:90-105`) corre `package:discover` sin `.env`, así que APP_URL no existe, vale `http://localhost` (`config/app.php:27`), que es absoluta, y pasa.
4. Octane: `boot()` corre una vez por worker. Si APP_URL está mal, el worker no arranca, que es justamente fallar cerrado. No hay estado por petición.
5. Artisan y colas: en `local` y `testing` la guarda no actúa. CI corre los tests con `APP_ENV=testing` (`phpunit.xml:22`) y el job e2e también (`.github/workflows/ci.yml:323`). Fuera de eso, que artisan y las colas también se corten es lo buscado, igual que con el emulador.

En `production` la regla más estricta (https y host no-localhost) sigue igual en `problemasDeLaUrl()`. La nueva solo exige "absoluta" (esquema http/https y host).

**Hallazgo 7: el test del proveedor solo busca texto**
- `tests/Feature/CorreoRestablecerContrasenaTest.php:110-118` hace `file_get_contents` del proveedor y busca el texto. Pasaría aunque la línea estuviera dentro de un `if (false)`.
- El test vecino de la línea 81 depende del APP_URL del `.env`: con `APP_URL=` falla, como reprodujo la auditoría.
- Corrección: un solo test de comportamiento que fija `config(['app.url' => 'https://ferias.example.test'])`, vuelve a ejecutar `AppServiceProvider::boot()` completo (así también prueba que boot hace el cableado) y pide con otra autoridad.
- Volver a ejecutar `boot()` es seguro: toda llamada de ese método es idempotente o queda en la app del propio test (listeners duplicados solo en ese test, `Sitemap::reiniciar()`, `Gate::policy`, `TrustProxies::at`, asignaciones estáticas). Cada test ya ejecuta `boot()` una vez.

**Documentación (BAJA)**
- `app/Listeners/RegistrarAcceso.php:25-27` y `:82-84`. Hay una imprecisión en el objetivo: **solo `cuenta_hash` es HMAC**. `cuenta_hash` es `hash_hmac('sha256', …, config('app.key'))` (`:55-61`). `ip_hash` es `hash('sha256', config('app.key').'|'.ip)` (`:84`): un SHA-256 con la clave como prefijo secreto, no HMAC. El docblock tiene que decir lo que el código hace de verdad, sin cambiar el algoritmo.

**Entorno de verificación** (de `.superpowers/minimax/strix-followup-2026-10-27/reporte.md`, "Desviaciones" 1 y 6):
- El `php` por defecto es 8.4. Se usó `/tmp/php85-ext/php85`.
- La base de pruebas es `sistema_test` en `127.0.0.1:8002`.
- Para la suite completa hacía falta un Redis en `127.0.0.1:26400`.
- PHPStan solo vale si **no** imprime `unable to bootstrap` (`verificacion.txt:66-71`).

---

## Tarea 0: Preparar el entorno (sin cambios de código)

1. Elegir el binario de PHP:
   ```bash
   /tmp/php85-ext/php85 -v
   ```
   Si imprime `PHP 8.5.x`, usar `PHP=/tmp/php85-ext/php85`. Si no existe, probar `php -v`. Si ese imprime 8.5, usar `PHP=php`. **Si ninguno es 8.5, DETENTE y repórtalo.** No reconstruyas extensiones ni instales nada.
2. Línea base (verde antes de tocar nada):
   ```bash
   $PHP vendor/bin/pest tests/Feature/ArranqueDeProduccionTest.php tests/Feature/CorreoRestablecerContrasenaTest.php
   ```
   Esperado: `Tests:    37 passed` (32 de ArranqueDeProduccion + 5 de CorreoRestablecer). Si falla por conexión a la base, repetir con `DB_HOST=127.0.0.1 DB_PORT=8002` delante del comando y usar ese prefijo en todo el plan.
3. Guardar toda la salida en `.superpowers/minimax/appurl-failclosed-2026-10-29/verificacion.txt` (crear la carpeta). Comprobar con `git check-ignore -q .superpowers/minimax/appurl-failclosed-2026-10-29/verificacion.txt; echo $?`. Si imprime `1` (no está ignorado), **no** hacer `git add` de ese archivo.

---

## Tarea 1: APP_URL absoluta obligatoria fuera de local/testing (Hallazgo 1)

### Archivos
- Modificar: `tests/Feature/ArranqueDeProduccionTest.php` (primero).
- Modificar: `app/Support/Seguridad/ArranqueDeProduccion.php`.
- Modificar: `app/Providers/AppServiceProvider.php` (solo el comentario de las líneas 365-370).

### 1.a Test primero (ROJO)

En `tests/Feature/ArranqueDeProduccionTest.php`:

**(i)** Cambiar `use App\Support\Seguridad\ArranqueDeProduccion;` (línea 3) por estas dos líneas:
```php
use App\Providers\AppServiceProvider;
use App\Support\Seguridad\ArranqueDeProduccion;
```

**(ii)** En el test existente `'sin APP_KEY (composer install, build) no se mete'` (líneas 110-118), añadir después de `config()->set('app.key', '');`:
```php
    // El build corre sin .env: APP_URL no existe y vale el «http://localhost»
    // por omisión de config/app.php, que es absoluta.
    config()->set('app.url', 'http://localhost');
```

**(iii)** Añadir al **final** del archivo, tal cual:
```php
it('fuera de local y testing, una APP_URL que no es absoluta detiene el arranque', function (string $entorno, mixed $url) {
    // Con APP_URL vacía o relativa, el origen de las URLs —y el del enlace de
    // recuperación, con el testigo adentro— vuelve a salir del «Host» de la
    // petición. Staging, demo y preproducción no tienen la guarda de
    // producción: tiene que cortarse igual.
    $this->app->detectEnvironment(fn (): string => $entorno);
    config()->set('app.key', 'clave-de-prueba');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', $url);

    expect(fn () => ArranqueDeProduccion::comprobar())
        ->toThrow(RuntimeException::class, 'APP_URL');
})->with([
    'staging, vacía' => ['staging', ''],
    'staging, nula' => ['staging', null],
    'staging, relativa' => ['staging', '/'],
    'staging, sin esquema' => ['staging', 'ferias.example.test'],
    'staging, protocolo relativo' => ['staging', '//ferias.example.test'],
    'staging, ftp' => ['staging', 'ftp://ferias.example.test'],
    'staging, sin host' => ['staging', 'https://'],
    'demo, vacía' => ['demo', ''],
    'production, vacía' => ['production', ''],
    'production, relativa' => ['production', '/admin'],
]);

it('sin APP_KEY, una APP_URL vacía fuera de local y testing igual detiene el arranque', function () {
    // El atajo de APP_KEY es para el build; no puede abrir este hueco.
    $this->app->detectEnvironment(fn (): string => 'staging');
    config()->set('app.key', '');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', '');

    expect(fn () => ArranqueDeProduccion::comprobar())
        ->toThrow(RuntimeException::class, 'APP_URL');
});

it('el mensaje de APP_URL nombra la variable y nunca el valor', function () {
    $this->app->detectEnvironment(fn (): string => 'staging');
    config()->set('app.key', 'clave-de-prueba');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', 'ftp://valor-que-no-debe-salir.example');

    try {
        ArranqueDeProduccion::comprobar();
        $this->fail('El arranque debía cortarse con una APP_URL ftp://');
    } catch (RuntimeException $e) {
        expect($e->getMessage())
            ->toContain('APP_URL')
            ->not->toContain('valor-que-no-debe-salir');
    }
});

it('en local y testing una APP_URL vacía o relativa no rompe el arranque', function (string $entorno, mixed $url) {
    $this->app->detectEnvironment(fn (): string => $entorno);
    config()->set('app.key', 'clave-de-prueba');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', $url);

    ArranqueDeProduccion::comprobar();

    expect(true)->toBeTrue();
})->with([
    'local, vacía' => ['local', ''],
    'local, nula' => ['local', null],
    'local, relativa' => ['local', '/'],
    'testing, vacía' => ['testing', ''],
    'testing, nula' => ['testing', null],
    'testing, relativa' => ['testing', '/'],
]);

it('fuera de local y testing, una APP_URL absoluta deja arrancar', function (string $url) {
    $this->app->detectEnvironment(fn (): string => 'staging');
    config()->set('app.key', 'clave-de-prueba');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', $url);

    ArranqueDeProduccion::comprobar();

    expect(true)->toBeTrue();
})->with([
    'https' => ['https://ferias.example.test'],
    'http con puerto' => ['http://staging.interno:8080'],
    'con subcarpeta' => ['https://ferias.example.test/subcarpeta'],
]);

it('el arranque del proveedor se corta con APP_URL vacía fuera de local y testing', function () {
    // De punta a punta: el boot real del proveedor, no solo la clase.
    $this->app->detectEnvironment(fn (): string => 'staging');
    config()->set('app.key', 'clave-de-prueba');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', '');

    expect(fn () => (new AppServiceProvider($this->app))->boot())
        ->toThrow(RuntimeException::class, 'APP_URL');
});

it('en local, el arranque del proveedor sigue con APP_URL vacía', function () {
    $this->app->detectEnvironment(fn (): string => 'local');
    config()->set('app.key', 'clave-de-prueba');
    config()->set('ferias.emulador_host', null);
    config()->set('app.url', '');

    (new AppServiceProvider($this->app))->boot();

    expect(true)->toBeTrue();
});
```

**Demostrar el ROJO** (antes de tocar `app/`):
```bash
$PHP vendor/bin/pest tests/Feature/ArranqueDeProduccionTest.php
```
Esperado: `Tests:    11 failed, 44 passed`. Fallan los 8 casos staging/demo del dataset, "sin APP_KEY…", "el mensaje…" y "el arranque del proveedor se corta…".

Los 2 casos `production` ya pasan sin el arreglo, porque `problemasDeLaUrl()` los atrapa. Eso es correcto: quedan como regresión. Si el número no coincide, pega la salida en verificacion.txt y explica qué casos difieren. No ajustes los tests para forzar el número.

### 1.b Implementación en `app/Support/Seguridad/ArranqueDeProduccion.php`

**(i)** Docblock de la clase. Después del párrafo que termina en `comprobarElEmuladorDeFirestore(), en este mismo archivo.` (línea 45), insertar una línea ` *` y este párrafo:
```
 * Y otra de entorno: fuera de local y testing, APP_URL tiene que ser una
 * dirección absoluta (http o https, con dominio). Con APP_URL vacía o
 * relativa, `URL::forceRootUrl()` no fija nada y el origen de las URLs —el
 * del enlace de recuperación de contraseña, con el testigo adentro— vuelve a
 * salir del «Host» de la petición. La vigila comprobarLaUrlDeLaAplicacion().
```

**(ii)** Reemplazar el cuerpo de `comprobar()` (líneas 74-90) por:
```php
    public static function comprobar(): void
    {
        // Va ANTES del atajo de APP_KEY: una instalación sin clave también
        // armaría los enlaces con el «Host» recibido. El build no se rompe:
        // corre sin .env y APP_URL vale el «http://localhost» por omisión.
        self::comprobarLaUrlDeLaAplicacion();

        // Sin clave de aplicación es el arranque de `composer install` o del
        // build de la imagen (package:discover arranca con APP_ENV=production
        // por omisión), no una instalación que proteger.
        if ((string) config('app.key') === '') {
            return;
        }

        self::comprobarElEmuladorDeFirestore();

        $problemas = self::problemas(app()->environment('production'));

        if ($problemas !== []) {
            throw new RuntimeException('El sistema no arranca en producción así: '.implode(' ', $problemas));
        }
    }
```

**(iii)** Añadir estos dos métodos inmediatamente **después** de `comprobarElEmuladorDeFirestore()` (después de la línea 123):
```php
    /**
     * Fuera del desarrollo, el origen de las URLs lo publica el municipio.
     *
     * El AppServiceProvider fija el origen con `URL::forceRootUrl(app.url)`,
     * pero con un valor vacío Laravel no fija nada y vuelve al «Host» de la
     * petición. Producción ya exige https y dominio público
     * (problemasDeLaUrl()); esto cubre staging, demo y preproducción, que no
     * tienen esa guarda. El mensaje nombra la variable y nunca su valor.
     */
    private static function comprobarLaUrlDeLaAplicacion(): void
    {
        if (app()->environment(['local', 'testing'])) {
            return;
        }

        if (self::esUrlAbsoluta(config('app.url'))) {
            return;
        }

        throw new RuntimeException('APP_URL no es una dirección absoluta (http o https, con dominio): el sistema no arranca fuera del desarrollo, porque los enlaces que arma —el de recuperación de contraseña, con el testigo de la cuenta adentro— saldrían con el «Host» de quien hace la petición. Define APP_URL con la dirección pública del sistema.');
    }

    private static function esUrlAbsoluta(mixed $url): bool
    {
        if (! is_string($url) || $url === '' || trim($url) !== $url) {
            return false;
        }

        $partes = parse_url($url);

        if ($partes === false) {
            return false;
        }

        return in_array(strtolower($partes['scheme'] ?? ''), ['http', 'https'], true)
            && ($partes['host'] ?? '') !== '';
    }
```
No toques `problemas()`, `problemasDeLaUrl()` ni ningún otro método.

### 1.c Comentario en `app/Providers/AppServiceProvider.php`

Solo el comentario de las líneas 365-370. Añadir al final del comentario, antes de la línea 371:
```php
        // Que app.url sea una dirección absoluta lo garantiza
        // ArranqueDeProduccion::comprobar() al principio de este boot, fuera
        // de local y testing: vacía, Laravel no fijaría nada y el origen
        // volvería a ser el «Host» de la petición.
```
La línea 371 `URL::forceRootUrl((string) config('app.url'));` y las líneas 373-376 **no se cambian**.

### Verificación
```bash
$PHP vendor/bin/pest tests/Feature/ArranqueDeProduccionTest.php
```
Esperado: `Tests:    55 passed`, 0 failed.

Prueba manual opcional, sin usar el `.env` de producción:
```bash
APP_ENV=staging APP_URL= FIRESTORE_EMULATOR_HOST= $PHP artisan --version
APP_ENV=local   APP_URL= FIRESTORE_EMULATOR_HOST= $PHP artisan --version
```
Esperado: la primera termina con `RuntimeException` y un mensaje que empieza por `APP_URL no es una dirección absoluta`. La segunda imprime `Laravel Framework 13.38.0`.

### Criterios de aceptación
- Se demostró el rojo con 11 fallos antes del cambio en `app/`, y la salida está en verificacion.txt.
- En `staging`, `demo` o `production`, con APP_URL vacía, nula, relativa, sin esquema, protocolo relativo, ftp o sin host, `comprobar()` lanza `RuntimeException` con `APP_URL` en el mensaje, también con `app.key` vacía.
- En `local` y `testing` nunca lanza por APP_URL.
- El mensaje no contiene el valor.
- `AppServiceProvider.php:371-376` sigue igual, salvo el comentario.

Commit local (sin push):
```bash
git add app/Support/Seguridad/ArranqueDeProduccion.php app/Providers/AppServiceProvider.php tests/Feature/ArranqueDeProduccionTest.php
git commit -m "fix(ferias): APP_URL absoluta obligatoria fuera de local y testing"
```

---

## Tarea 2: Test de comportamiento del origen de URLs (Hallazgo 7)

### Archivo
- Modificar solo: `tests/Feature/CorreoRestablecerContrasenaTest.php`.

### Cambio
**(i)** Imports: añadir `use App\Providers\AppServiceProvider;` como **primera** línea `use` (antes de `use App\Models\User;`, línea 3). Los demás se mantienen; `Route` y `Str` se siguen usando.

**(ii)** Borrar completos los dos tests de las líneas 81-118: `'no usa un Host falsificado para el enlace de recuperación'` y `'el proveedor fija el origen de URLs desde APP_URL'`. Poner en su lugar, tal cual:
```php
it('el origen de las URLs y del enlace de recuperación sale de app.url, no de la petición', function () {
    // El enlace de recuperación lleva DENTRO el testigo de la cuenta. Si el
    // origen saliera del «Host» de la petición, quien pudiera mandarla podría
    // hacer que el correo apunte a su sitio —con el testigo adentro—. Se fija
    // app.url y se vuelve a correr el boot REAL del proveedor: si alguien
    // quita, comenta o condiciona la línea que fija el origen, esto falla.
    // No depende del APP_URL del .env.
    config(['app.url' => 'https://ferias.example.test']);
    (new AppServiceProvider($this->app))->boot();

    $usuario = User::factory()->create();
    $token = Str::uuid()->toString();

    Route::get('/__prueba-origen-de-urls', function () use ($usuario, $token) {
        $correo = (new RestablecerContrasenaNotification($token))->toMail($usuario);

        return response()->json([
            'raiz' => url('/'),
            'enlace' => (string) collect($correo->viewData)->get('url'),
        ]);
    });

    // La petición va CON OTRA AUTORIDAD, que es como llega un «Host» forjado
    // detrás de un proxy mal configurado. La cabecera «Host» no sirve para
    // simularlo: Symfony la pisa con el host de la URI. Va por https para que
    // el esquema (que fuera de producción sigue al de la petición) coincida y
    // la comparación sea del origen completo.
    $respuesta = $this->get('https://atacante.example/__prueba-origen-de-urls');

    expect($respuesta->json('raiz'))->toBe('https://ferias.example.test');

    // Cambiar el origen no puede romper el enlace: la ruta del panel, el
    // testigo y la firma tienen que seguir ahí.
    expect((string) $respuesta->json('enlace'))
        ->toStartWith('https://ferias.example.test/admin/password-reset/reset')
        ->toContain($token)
        ->toContain('signature=')
        ->not->toContain('atacante.example');
});
```

### Demostrar que el test falla sin el arreglo (ROJO controlado)
1. En `app/Providers/AppServiceProvider.php:371`, anteponer temporalmente `// ` a `URL::forceRootUrl((string) config('app.url'));`.
2. Ejecutar:
   ```bash
   $PHP vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php
   ```
   Esperado: `1 failed, 3 passed`. El fallo es `Failed asserting that two strings are identical` con `'https://atacante.example'`.
3. Quitar el `// ` y dejar la línea **exactamente** como estaba. Comprobar con `git diff app/Providers/AppServiceProvider.php` que la línea 371 no aparece en el diff (solo el comentario de la Tarea 1, ya commiteado, así que el diff tiene que salir vacío). **No uses `git checkout`, `git restore` ni `git stash`.**

### Verificación
```bash
$PHP vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php
APP_URL= $PHP vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php
```
Esperado en ambos: `Tests:    4 passed`. El segundo es el escenario de la auditoría: ya no depende del `.env`.

### Criterios de aceptación
- No queda ningún `file_get_contents` en `CorreoRestablecerContrasenaTest.php`.
- El test nuevo falla con la línea 371 comentada y pasa con ella activa. Ambas salidas están en verificacion.txt.
- Pasa con `APP_URL=` en el entorno.

Commit local:
```bash
git add tests/Feature/CorreoRestablecerContrasenaTest.php
git commit -m "test(ferias): el origen de las URLs se prueba por comportamiento, no por texto"
```

---

## Tarea 3: Docblock de seudonimización en `RegistrarAcceso` (BAJA, solo documentación)

### Archivo
- Modificar solo el docblock de la clase en `app/Listeners/RegistrarAcceso.php`, líneas 25-27. **No** se tocan código, algoritmos ni la clave.

### Cambio
Reemplazar estas líneas:
```
 * El correo del intento fallido tampoco se guarda: por el mismo motivo. Lo que
 * se guarda es su huella, con la clave de la aplicación, para poder correlacionar
 * intentos contra la misma cuenta sin poder leer el correo.
```
por:
```
 * El correo del intento fallido tampoco se guarda: por el mismo motivo. Lo que
 * se guarda es su huella, con la clave de la aplicación, para poder correlacionar
 * intentos contra la misma cuenta sin poder leer el correo.
 *
 * Las dos huellas usan `config('app.key')` (APP_KEY) como secreto:
 * - `cuenta_hash` es un HMAC-SHA256 del correo normalizado (minúsculas, sin
 *   espacios), con APP_KEY como clave del HMAC.
 * - `ip_hash` es un SHA-256 de APP_KEY concatenada con la IP (`clave|ip`): la
 *   clave hace de sal secreta, pero NO es un HMAC.
 *
 * Para el registro de actividades de tratamiento de la Ley 21.719 esto es
 * SEUDONIMIZACIÓN, no anonimización: quien tenga APP_KEY puede volver a
 * calcular la huella de un correo o de una IP conocidos y reconocerla en el
 * registro. Las huellas siguen siendo datos personales.
 *
 * Rotar APP_KEY corta la correlación: los intentos registrados antes de la
 * rotación ya no coinciden con los posteriores de la misma cuenta o IP
 * (APP_PREVIOUS_KEYS solo sirve para descifrar, no para estas huellas).
```

### Verificación
```bash
$PHP vendor/bin/pest tests/Feature/RegistroDeAccesosTest.php
git diff HEAD -- app/Listeners/RegistrarAcceso.php
```
Esperado:
- Pest: `Tests:    7 passed`.
- En el diff solo hay líneas de comentario que empiezan por ` *`. No cambia ninguna línea de código, ni `hash_hmac`, ni `hash('sha256'`.

### Criterios de aceptación
- El docblock dice que `cuenta_hash` es HMAC con APP_KEY y que `ip_hash` es SHA-256 con APP_KEY como prefijo (no HMAC).
- Dice que es seudonimización para la Ley 21.719.
- Dice que rotar APP_KEY corta la correlación.
- No cambia el código.

Commit local:
```bash
git add app/Listeners/RegistrarAcceso.php
git commit -m "docs(ferias): las huellas del registro de accesos son seudonimización con APP_KEY"
```

---

## Tarea 4: Verificación final

```bash
$PHP vendor/bin/pint --test app/Support/Seguridad/ArranqueDeProduccion.php app/Providers/AppServiceProvider.php app/Listeners/RegistrarAcceso.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/CorreoRestablecerContrasenaTest.php
$PHP vendor/bin/phpstan analyse --memory-limit=1G --no-progress
REDIS_HOST=127.0.0.1 REDIS_PORT=26400 $PHP -d memory_limit=1G vendor/bin/pest
```

Esperado:
- **Pint:** `passed` o una salida sin archivos señalados. Si señala algo, ejecutar `pint` sin `--test` **solo sobre esos archivos** y hacer un commit aparte `style(ferias): pint`.
- **PHPStan:** `[OK] No errors`. La salida **no** debe contener `unable to bootstrap`. Si lo contiene, el resultado no vale: repórtalo.
- **Pest completo:** 0 failed. Aproximadamente `1038 passed, 11 skipped` (1016 de antes, −1 por los dos tests reemplazados por uno, +23 nuevos). Si el Redis de `26400` ya no existe y solo fallan los 2 tests de `RescateDelSegundoFactorTest` por DNS o conexión, es un fallo del entorno ya documentado: anótalo en verificacion.txt, no lo arregles.

Al final de verificacion.txt anota:
- `git log --oneline cf3bf84..HEAD`
- `git diff --stat cf3bf84..HEAD`
- `git status --short` (solo debe aparecer `?? .worktrees/` y, si no está ignorada, la carpeta de evidencia)

### Criterios de aceptación globales
- Hay 3 o 4 commits locales sobre `cf3bf84`, sin push.
- Los archivos tocados son exactamente: `app/Support/Seguridad/ArranqueDeProduccion.php`, `app/Providers/AppServiceProvider.php` (solo comentario), `app/Listeners/RegistrarAcceso.php` (solo docblock), `tests/Feature/ArranqueDeProduccionTest.php`, `tests/Feature/CorreoRestablecerContrasenaTest.php`.
- Pint, PHPStan nivel 8 y Pest en verde, con la salida real guardada.

---

## Fuera de alcance
- No migrar las filas viejas de `activity_log` con `cuenta` en claro.
- No cambiar la clave ni el algoritmo de `cuenta_hash` o `ip_hash`. Tarea 3 es solo comentario.
- No tocar la llave sha1 del limitador en `Ingresar.php`.
- No tocar `app/Ferias/Firebase/VerificadorJwks.php` ni nada de JWKS.
- No tocar `.github/workflows/`, `Dockerfile`, `docker/`, `docker-compose*.yml`, `deploy/`, `.env`, `.env.example`, `phpunit.xml`, `config/app.php`, `config/session.php`.
- No cambiar `problemas()`, `problemasDeLaUrl()` ni las demás guardas de `ArranqueDeProduccion`, ni `ProxiesDeConfianza`.
- No cambiar la línea `URL::forceRootUrl(...)` (371) ni el `forceScheme('https')` de producción (373-376). No sustituirlos por `useOrigin` ni forzar el esquema desde APP_URL.
- No modificar el test `'la comprobación está enganchada al arranque'` ni otros tests de texto ajenos a esta tarea.
- No usar `git checkout`, `restore`, `stash` ni `reset`. No hacer push, PR, merge ni despliegue. No leer `.env` ni archivos de credenciales. No tocar `.worktrees/`.

PLAN_LISTO
