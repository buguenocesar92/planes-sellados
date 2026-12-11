Contrasté el plan con `vendor/sentry/sentry-laravel` (config v4.27, `ServiceProvider`, Features), `vendor/sentry/sentry` (`Options`, `Client`, `ClientBuilder`, `RequestIntegration`, `FrameBuilder`, `Event`, `UserDataBag`), `QueryException`/`Connection` de Laravel, `docker/php-seguridad.ini`, `phpstan.neon`, `.env.example`, `CHANGELOG.md` y `tools/dev/test-aislado.sh`.

**Lo que está bien.** Casi todo el diagnóstico es exacto:
- `max_request_body_size` vale `'medium'` por omisión (`Options.php:1366`).
- `ClientBuilder` está registrado con `bind` y no con `singleton` (`ServiceProvider.php:282`), así que `setTransport` en la prueba no contamina otras pruebas.
- Sin DSN se crea igual el cliente y se instala `RequestIntegration` (`IntegrationRegistry.php:142-152`).
- `before_send` y `before_send_transaction` corren antes del transporte (`Client.php:355`, `:476-488`).
- La firma de `QueryException` admite `$maskBindings` (`QueryException.php:58`, `:85-92`), y `Connection.php:871` lee esa configuración.
- La mutación del rojo de punta a punta sí falla: `X-Hefesto-Gateway-Signature` no está en `RequestIntegration.php:55-62`.

Las rutas de pruebas, las variables de `test-aislado.sh` y la línea 10 del CHANGELOG existen. Aun así, quedan huecos frente al objetivo «no sale ningún dato personal».

## Objeciones

1. **Livewire manda los datos de los formularios del panel en las migas.** `breadcrumbs.livewire` queda en `true` por omisión (config del paquete, l.74). `LivewirePackageIntegration.php` registra:
   - en `hydrate`, `$component->all()`, es decir, todas las propiedades públicas (`:161-170`);
   - en `mount`, sus parámetros (`:129-137`);
   - en `call`, los argumentos de los métodos (`:215-243`).

   Ninguna de las tres pasa por un control de PII. Livewire 4.4.7 está instalado, y el panel Filament maneja correos, contraseñas de restablecimiento y datos de cuenta. `LimpiezaDeEventos` no toca las migas.

   **Corrección:**
   - En `config/sentry.php`, fijar `breadcrumbs.livewire => false` como constante.
   - En la prueba 1, agregar `->and(config('sentry.breadcrumbs.livewire'))->toBeFalse()`.
   - En la lista de la prueba 2, agregar `'SENTRY_BREADCRUMBS_LIVEWIRE_ENABLED'`.

2. **Las notificaciones *on-demand* mandan el destinatario en claro.** `NotificationsIntegration.php:79-96` registra en miga y span el valor literal cuando el notifiable es un string (correo o teléfono en `Notification::route(...)`).

   **Corrección:**
   - Fijar `breadcrumbs.notifications => false` y `tracing.notifications => false` como constantes.
   - Agregar ambas aserciones a la prueba 1.
   - Agregar `'SENTRY_BREADCRUMBS_NOTIFICATIONS_ENABLED'` y `'SENTRY_TRACE_NOTIFICATIONS_ENABLED'` a la prueba 2.
   - Actualizar la línea del CHANGELOG para que diga «destinatarios de notificaciones» y «datos de formularios del panel».

3. **`LimpiezaDeEventos` no limpia las migas.** Cualquier integración que se agregue mañana, o una opción que no se apagó, vuelve a filtrar datos. La prueba de punta a punta revisa las migas, pero el evento sintético de la prueba 7 no trae ninguna.

   **Corrección:**
   - En `antesDeEnviar`, reconstruir cada miga sin metadata:
     ```php
     new \Sentry\Breadcrumb($b->getLevel(), $b->getType(), $b->getCategory(), $b->getMessage(), [], $b->getTimestamp())
     ```
     y reemplazar la lista con el setter de migas de `Event` (el implementador confirma su nombre en `vendor/sentry/sentry/src/Event.php`).
   - En la prueba 7, agregar antes de limpiar:
     ```php
     $evento->setBreadcrumb([new \Sentry\Breadcrumb('info', 'default', 'livewire', 'hydrate', ['email' => 'ana@ejemplo.cl'])])
     ```
   - Sumar `array_map(fn ($b) => $b->getMetadata(), $limpio->getBreadcrumbs())` al `$todo` de esa prueba, para que la búsqueda de `ana@ejemplo.cl` lo cubra.

4. **Los argumentos de las funciones en los frames del stacktrace no se limpian.**
   - `FrameBuilder.php:111` y `:172-206` meten los `args` del backtrace en `vars`, y no hay opción del SDK para apagarlo.
   - Hoy lo tapa solo `zend.exception_ignore_args = On` (`docker/php-seguridad.ini:34`, copiado en `Dockerfile:288`). Basta otra imagen u otro php.ini para que salgan contraseñas pasadas a `Hash::check`/`attempt`.

   **Corrección:**
   - En `antesDeEnviar`, recorrer `$evento->getExceptions()` → `getStacktrace()?->getFrames()` → `setVars([])`, que existe en `Frame.php:249`.
   - Agregar una prueba con este armado:
     ```php
     $bag = new \Sentry\ExceptionDataBag(new \RuntimeException('x'), new \Sentry\Stacktrace([new \Sentry\Frame('f', 'a.php', 1, null, null, ['password' => 'secreto-123'])]))
     ```
     y comprobar que, tras limpiar, todo frame cumple `getVars() === []`. El implementador ajusta la firma de `Frame`/`Stacktrace` al vendor sin cambiar la aserción.
   - Agregar el ítem al PHPDoc de la clase.

5. **PHPStan sobre `config/sentry.php` es un paso no verificable y diverge de la verificación final.** `phpstan.neon` analiza solo `app` y `tools` (l.19-21). Pasar `config/sentry.php` por línea de comandos analiza a nivel 8 un archivo copiado del vendor que la verificación final no analiza, y puede dar errores ajenos al cambio que el implementador «arreglaría» tocando la config.

   **Corrección:** quitar `config/sentry.php` del comando `sentry-1-stan`.

6. **La prueba 2 se queda corta respecto de su propio nombre.** Con las objeciones 1 y 2, la lista tiene que crecer.

   **Corrección:** hacerla robusta y no por enumeración. En el bloque `breadcrumbs` y en las claves de tracing que el plan fija, comprobar con `config()` que el valor es booleano constante. Si eso no es viable, al menos agregar los nombres de las objeciones 1 y 2 y dejar escrito en «Fuera de alcance» que el resto de las variables `SENTRY_*` (`sample_rate`, `traces_sample_rate`, `environment`, `release`) quedan abiertas a propósito porque no transportan datos personales.

CRITICA: OBJECIONES
