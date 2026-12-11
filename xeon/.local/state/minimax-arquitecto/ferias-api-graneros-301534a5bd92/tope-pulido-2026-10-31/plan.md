## Diagnóstico

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php:8,145-151` ya contiene la implementación exigida por Tarea 4:

  ```php
  $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
  ```

- `app/Providers/AppServiceProvider.php:109-115` registra el binding correcto, pero accede dos veces a la clave:

  ```php
  \assert(is_string($parametros['token'] ?? null), 'Filament construye la notificación con el testigo');

  return new RestablecerContrasenaNotification($parametros['token']);
  ```

  PHPStan nivel 8 reporta ahí `Undefined array key "token"` cuando analiza la llamada de Tarea 4.

- `phpstan.neon:5,19-31` exige nivel 8 y solo ignora `isset.offset` en `tools/usar-paquete-compartido.php`; no debe modificarse.

- `.github/workflows/ci.yml:141-142` usa esta puerta real:

  ```bash
  ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
  ```

- `tests/Feature/CorreoRestablecerContrasenaTest.php:38-42` ya prueba el binding real y `:124-153` ya prueba que la solicitud resuelve mediante el binding. Ambos están verdes y no deben tocarse.

- No existe en el árbol versionado un archivo específico de plan, crítica o revisión anterior. `sesion` no está instalado. Se conservarán los cambios ajenos actuales en `.env.example` y `.worktrees/`.

Tareas 1 a 4 del plan v2 permanecen sin cambios. Esta es únicamente la corrección de Tarea 5.

## Tarea 5: Hacer alcanzable PHPStan nivel 8 sin cambiar la configuración

### Archivos exactos

Modificar únicamente:

- `app/Providers/AppServiceProvider.php:109-115`

Leer, ejecutar y conservar sin cambios:

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`
- `tests/Feature/CorreoRestablecerContrasenaTest.php`
- `phpstan.neon`

No crear archivos.

### Qué cambiar

Elegir la opción (b). Mantener intactas las firmas:

```php
static function (mixed $app, array $parametros): RestablecerContrasenaNotification
```

Reemplazar exclusivamente el cuerpo de la closure por:

```php
$token = $parametros['token'] ?? null;

\assert(is_string($token), 'Filament construye la notificación con el testigo');

return new RestablecerContrasenaNotification($token);
```

Contrato resultante:

- `$parametros` sigue siendo `array`.
- `token` se lee una sola vez mediante `??`.
- La aserción mantiene el contrato de que `token` debe ser `string`.
- No debe quedar ningún acceso directo adicional a `$parametros['token']`.
- No agregar `ignoreErrors` a `phpstan.neon`.
- No cambiar la llamada exacta de Tarea 4.

### Test completo que lo prueba

No agregar ni modificar tests. Mantener este test existente:

```php
it('el panel manda el correo del municipio, no el de fábrica', function () {
    $notificacion = app(NotificacionDeFilament::class, ['token' => 'testigo-de-prueba']);

    expect($notificacion)->toBeInstanceOf(RestablecerContrasenaNotification::class);
});
```

Mantener también sin cambios el test existente `la solicitud resuelve la notificación mediante el binding de Filament`, porque protege la llamada exacta de Tarea 4.

### Comandos exactos y salida esperada

Prueba funcional:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php
```

Debe incluir:

```text
Tests: 5 passed
```

Puerta estática:

```bash
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
```

Salida esperada:

```text
[OK] No errors
```

Comprobación del alcance del diff:

```bash
git diff --name-only -- app/Providers/AppServiceProvider.php app/Filament/Pages/Auth/SolicitarRecuperacion.php tests/Feature/CorreoRestablecerContrasenaTest.php phpstan.neon
```

Salida esperada:

```text
app/Providers/AppServiceProvider.php
```

### Criterios de aceptación

- PHPStan nivel 8 termina con `[OK] No errors`.
- La closure usa exactamente `$parametros['token'] ?? null`.
- No existe un segundo acceso directo a `$parametros['token']`.
- `app/Filament/Pages/Auth/SolicitarRecuperacion.php:150` conserva exactamente:

  ```php
  $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
  ```

- `tests/Feature/CorreoRestablecerContrasenaTest.php` permanece sin modificaciones y pasa con 5 tests.
- `phpstan.neon` permanece sin modificaciones y sin nuevas exclusiones.
- Se conservan sin cambios los límites de 3 correos por hora y cuenta, 60 minutos, 2 por origen, 60 segundos del broker y `TIMEBOX_MICROSEGUNDOS = 200_000`.
- El diff correctivo contiene únicamente `app/Providers/AppServiceProvider.php`.
- No hacer commit, push, PR, merge ni limpieza de worktrees.

## Fuera de alcance

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`, salvo conservar su línea exacta.
- `tests/Feature/CorreoRestablecerContrasenaTest.php` y los demás tests verdes.
- `phpstan.neon`; no usar `ignoreErrors`.
- `config/seguridad.php`, límites, Timebox, broker, colas, notificaciones y URLs.
- `.env.example`, `.worktrees/` y cualquier archivo de credenciales.
- Crear o modificar scripts de verificación.
- Commits, push, PR, merge o cambios de despliegue.

PLAN_LISTO
## Diagnóstico

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php:8,145-151` ya contiene la implementación exigida por Tarea 4:

  ```php
  $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
  ```

- `app/Providers/AppServiceProvider.php:109-115` registra el binding correcto, pero accede dos veces a la clave:

  ```php
  \assert(is_string($parametros['token'] ?? null), 'Filament construye la notificación con el testigo');

  return new RestablecerContrasenaNotification($parametros['token']);
  ```

  PHPStan nivel 8 reporta ahí `Undefined array key "token"` cuando analiza la llamada de Tarea 4.

- `phpstan.neon:5,19-31` exige nivel 8 y solo ignora `isset.offset` en `tools/usar-paquete-compartido.php`; no debe modificarse.

- `.github/workflows/ci.yml:141-142` usa esta puerta real:

  ```bash
  ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
  ```

- `tests/Feature/CorreoRestablecerContrasenaTest.php:38-42` ya prueba el binding real y `:124-153` ya prueba que la solicitud resuelve mediante el binding. Ambos están verdes y no deben tocarse.

- No existe en el árbol versionado un archivo específico de plan, crítica o revisión anterior. `sesion` no está instalado. Se conservarán los cambios ajenos actuales en `.env.example` y `.worktrees/`.

Tareas 1 a 4 del plan v2 permanecen sin cambios. Esta es únicamente la corrección de Tarea 5.

## Tarea 5: Hacer alcanzable PHPStan nivel 8 sin cambiar la configuración

### Archivos exactos

Modificar únicamente:

- `app/Providers/AppServiceProvider.php:109-115`

Leer, ejecutar y conservar sin cambios:

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`
- `tests/Feature/CorreoRestablecerContrasenaTest.php`
- `phpstan.neon`

No crear archivos.

### Qué cambiar

Elegir la opción (b). Mantener intactas las firmas:

```php
static function (mixed $app, array $parametros): RestablecerContrasenaNotification
```

Reemplazar exclusivamente el cuerpo de la closure por:

```php
$token = $parametros['token'] ?? null;

\assert(is_string($token), 'Filament construye la notificación con el testigo');

return new RestablecerContrasenaNotification($token);
```

Contrato resultante:

- `$parametros` sigue siendo `array`.
- `token` se lee una sola vez mediante `??`.
- La aserción mantiene el contrato de que `token` debe ser `string`.
- No debe quedar ningún acceso directo adicional a `$parametros['token']`.
- No agregar `ignoreErrors` a `phpstan.neon`.
- No cambiar la llamada exacta de Tarea 4.

### Test completo que lo prueba

No agregar ni modificar tests. Mantener este test existente:

```php
it('el panel manda el correo del municipio, no el de fábrica', function () {
    $notificacion = app(NotificacionDeFilament::class, ['token' => 'testigo-de-prueba']);

    expect($notificacion)->toBeInstanceOf(RestablecerContrasenaNotification::class);
});
```

Mantener también sin cambios el test existente `la solicitud resuelve la notificación mediante el binding de Filament`, porque protege la llamada exacta de Tarea 4.

### Comandos exactos y salida esperada

Prueba funcional:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php
```

Debe incluir:

```text
Tests: 5 passed
```

Puerta estática:

```bash
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
```

Salida esperada:

```text
[OK] No errors
```

Comprobación del alcance del diff:

```bash
git diff --name-only -- app/Providers/AppServiceProvider.php app/Filament/Pages/Auth/SolicitarRecuperacion.php tests/Feature/CorreoRestablecerContrasenaTest.php phpstan.neon
```

Salida esperada:

```text
app/Providers/AppServiceProvider.php
```

### Criterios de aceptación

- PHPStan nivel 8 termina con `[OK] No errors`.
- La closure usa exactamente `$parametros['token'] ?? null`.
- No existe un segundo acceso directo a `$parametros['token']`.
- `app/Filament/Pages/Auth/SolicitarRecuperacion.php:150` conserva exactamente:

  ```php
  $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
  ```

- `tests/Feature/CorreoRestablecerContrasenaTest.php` permanece sin modificaciones y pasa con 5 tests.
- `phpstan.neon` permanece sin modificaciones y sin nuevas exclusiones.
- Se conservan sin cambios los límites de 3 correos por hora y cuenta, 60 minutos, 2 por origen, 60 segundos del broker y `TIMEBOX_MICROSEGUNDOS = 200_000`.
- El diff correctivo contiene únicamente `app/Providers/AppServiceProvider.php`.
- No hacer commit, push, PR, merge ni limpieza de worktrees.

## Fuera de alcance

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`, salvo conservar su línea exacta.
- `tests/Feature/CorreoRestablecerContrasenaTest.php` y los demás tests verdes.
- `phpstan.neon`; no usar `ignoreErrors`.
- `config/seguridad.php`, límites, Timebox, broker, colas, notificaciones y URLs.
- `.env.example`, `.worktrees/` y cualquier archivo de credenciales.
- Crear o modificar scripts de verificación.
- Commits, push, PR, merge o cambios de despliegue.

PLAN_LISTO
