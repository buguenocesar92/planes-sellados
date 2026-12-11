# Bloqueo — plan req-api, Tarea 2 (cliente del gatekeeper)

## Qué no se puede cumplir

El test `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php` del plan no puede pasar completo con
ninguna implementación legítima de `GatekeeperHttp`. Falla un solo caso, de 26:

`it('mapea los fallos del servicio a códigos propios y no sigue redirecciones')` con el dato `['caida', 'gatekeeper_no_disponible']`.

```
Failed asserting that actual size 0 matches expected size 1.
at vendor/laravel/framework/src/Illuminate/Http/Client/Factory.php:561   (assertSentCount)
tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php:135
Tests: 1 failed, 25 passed (54 assertions)
```

El código mapeado sí es el correcto (`gatekeeper_no_disponible`); lo que falla es el `Http::assertSentCount(1)` que viene después.

## Causa exacta (Laravel 13.42, verificada en `vendor/`)

El plan simula la caída con `'caida' => fn () => throw new ConnectionException('caído')` (plan.md:328).
Ese stub **lanza** una `Illuminate\Http\Client\ConnectionException` desde dentro de `buildStubHandler`
(`Http/Client/PendingRequest.php:1819`). La fábrica solo registra una petición en dos sitios:

- `buildRecorderHandler` (`PendingRequest.php:1792-1810`): en el `then()` de la promesa, o sea solo si hubo respuesta;
- `marshalTransportException` (`PendingRequest.php:2132-2147`): solo para una `GuzzleHttp\Exception\TransferException`.

Una `ConnectionException` de Laravel lanzada por el stub no pasa por ninguno de los dos, así que `Factory::$recorded`
queda vacío y `assertSentCount(1)` da 0. No depende del cliente: el registro ocurre dentro del framework. La única
forma de ponerlo en verde desde `GatekeeperHttp` sería llamar a `Http::recordRequestResponsePair()` en el `catch`,
que es código de producción escrito para el test; no lo hice.

## Corrección propuesta (cambio de una línea en el test del plan)

Reemplazar plan.md:328 por el stub que el framework trae para esto (`Http/Client/Factory.php:304`):

```php
'caida' => Http::failedConnection('caído'),
```

Devuelve una promesa rechazada con `GuzzleHttp\Exception\ConnectException`, que Laravel convierte en
`ConnectionException` **y** registra. Comprobado en una copia desechable del test (ya borrada, no quedó en el repo)
con ese único cambio y la implementación actual: `Tests: 26 passed`. Con ese cambio el `use Illuminate\Http\Client\ConnectionException;`
del test queda sin uso y Pint lo quitará.

No edité el test por mi cuenta: es el criterio de aceptación del plan.

## Estado en que quedó el trabajo

- **Tarea 1: hecha y commiteada** (`f933bde`). Suite del módulo: 160 pasan, 4 se saltan. Pint y PHPStan limpios.
- **Tarea 2: implementada, SIN commit** (queda en el working tree):
  - nuevos: `presets/modulos/requerimientos/src/Gatekeeper/{ClienteGatekeeper,GatekeeperNoDisponible,GatekeeperNoConfigurado,PreguntaAnalisis,ResultadoAnalisis,GatekeeperHttp}.php`
    y `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php` (copia literal del plan);
  - modificados: `config/requerimientos.php` (clave `gatekeeper`) y `src/RequerimientosServiceProvider.php` (`bindIf`).
  - Rojo registrado; el verde registrado en `verificacion.txt` es `exit=1` (25/26). PHPStan del módulo: `[OK] No errors`. Pint: passed.
- **Tareas 3 a 6 y verificación final: no empezadas.** No dependen del caso bloqueado, pero el plan pide ir en orden y cerrar cada tarea en verde.
