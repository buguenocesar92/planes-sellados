# Reporte de construcción — r9-multicourier

Rama `feature/r9-multicourier-spec` · worktree `~/ai-worktrees/hefesto-r9-multicourier` · 7 tareas del plan
`.superpowers/minimax/r9-multicourier/plan.md`, todas en verde y commiteadas.

## Qué quedó

Módulo de envíos (backend, sin pantallas) con Strategy como patrón único:

- `App\Shipping\Contracts\CourierDriver` con cinco operaciones (cotizar, crear, consultar, buscar por referencia,
  leer el id del webhook) y dos implementaciones reales (`ShipitDriver`, `EnviameDriver`) más el
  `FakeCourierDriver` de tests. El driver se elige en runtime por `courier_accounts.driver`.
- `ShippingService` (cotizar y emitir, idempotente por cuenta y referencia), `ShipmentStatusUpdater` (aplica la
  foto del courier), tres jobs en cola y el evento `ShipmentStatusChanged` para R7 (sin PII).
- Webhook del courier con token por cuenta, idempotencia por huella del cuerpo y límite por cuenta e IP. El aviso
  sólo dice «algo pasó»: el estado se vuelve a consultar a la API del courier.
- `shipping:purge-personal-data` diario (Ley 21.719): borra los datos del destinatario y la etiqueta de los envíos
  terminados pasado el plazo.

## Desviaciones del plan (con su motivo)

1. **`routes/api.php`: la ruta del webhook lleva `mfa` además de `throttle:courier-webhooks`.** El plan pedía la
   ruta sin `mfa`; pero `tests/Feature/ApiExigeSegundoFactorTest.php` es un candado del repo que exige que TODA
   ruta de `api/` pase por el segundo factor, y ese archivo de rutas es el molde que copia cada sistema
   derivado. El middleware es inerte para el courier: sin sesión no hay usuario que verificar, así que deja pasar
   igual (el test de aceptación «no necesita sesión ni segundo factor» lo prueba). Se prefirió no tocar el
   candado. La convención del propio repo con el webhook del CMS es la misma: `['throttle:…', 'headless.webhook',
   'mfa']`.

2. **`ShipmentStatusChanged::$occurredAt` es `Carbon\CarbonImmutable`, no `Illuminate\Support\CarbonImmutable`.**
   El test de aceptación del plan pasa `now()->toImmutable()`, que devuelve `Carbon\CarbonImmutable`; con el tipo
   de Laravel el constructor lanzaba `TypeError`.

3. **`CreateCourierShipment::failed(?Throwable $e)`.** El plan decía `Throwable`; se admite `null` porque Laravel
   puede llamar `failed()` sin excepción en algunos caminos y un tipo no nulable rompería con `TypeError`.

4. **`RateLimiter::for(...)` va por la fachada `Illuminate\Support\Facades\RateLimiter`.** En Laravel 13
   `Illuminate\Cache\RateLimiter::for()` no es estático: la llamada estática que pide el plan no arranca.

5. **`Shipment` y `CourierAccount` no son `final`.** El plan no los declara `final` y en el repo los modelos no lo
   son (extensibilidad para los sistemas derivados).

## Hallazgos de los escáneres (salida 0, no bloquean)

- `red-team-fuzzer`: 0 ALTO, 1 MEDIO (`SSRF_HTTP_URL_VARIABLE` en `DownloadShipmentLabel.php:79`). Es un falso
  positivo: la URL pasa por `LabelUrlGuard::allows($url, $driver->labelHosts())` justo antes (https, sin
  credenciales, puerto 443, host en la lista del operador) y la petición va sin redirecciones. El escáner es
  estático y no ve el candado.
- `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 12 BAJO (listas de parámetros en DTOs y métodos de 54-58 líneas,
  sobre el umbral de 50). Los BAJO proponen Builder/Command/Parameter Object, que el plan NO pidió: el patrón
  único del diseño es Strategy y no se agregan otros.

## Verificación final

| Comando | Resultado |
|---|---|
| `pest.sh` (suite completa) | 1621 passed, 0 failed (2 risky y 45 skipped preexistentes) |
| `phpstan analyse --memory-limit=2G` | `[OK] No errors` (nivel 8) |
| `pint --test app config database routes tests/Feature/Shipping tests/Support/Shipping` | passed |
| `red-team-fuzzer .` | exit 0 |
| `universal-pattern-detector --with-semgrep .` | exit 0 |

## Fuera de alcance (no se tocó)

Pantallas, firma `sign_body` de Shipit, envío masivo, devoluciones, seguro, cobro al cliente, atributo
`#[Tratamiento]` real (depende de `feature/registro-21719`), push/PR/merge/despliegue.
