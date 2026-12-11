## Crítica del plan `bolsillo-cne-busqueda` (ronda 5)

Revisé el plan contra el código del repo y recalculé a mano todos los valores que esperan los tests literales. No encontré nada que exija corregir el plan antes de sellarlo.

### Lo que confirmé en el repo
- **Tests Unit sin app:** `tests/Pest.php:18-20` usa `Tests\TestCase` solo en `Feature` y `Generador`, y la línea de `RefreshDatabase` está comentada. `tests/TestCase.php:9-17` solo hace `withoutVite()`. Los tests de `tests/Unit/Combustible` corren con PHPUnit puro y los Feature no exigen base de datos.
- **Patrón de configuración:** `config/services.php:32-38` coincide con el que cita el plan.
- **Variables de entorno:** `EnvExampleCompletoTest` busca `env('…')` dentro de `config/` (líneas 49-88). Agregar `CNE_API_URL=` y `CNE_API_TOKEN=` a `.env.example` y leerlas en `services.php` cumple los dos sentidos del test. `config/sentry.php` no llama a `env()`, así que no afecta.
- **Fusión de la config de Sentry:** el proveedor llama a `mergeConfigFrom` (`vendor/sentry/sentry-laravel/src/Sentry/Laravel/ServiceProvider.php:136`) y pasa `before_breadcrumb` sin cambios a `ClientBuilder::create` (líneas 282-345). Un `config/sentry.php` mínimo funciona. La excepción a `.ai/rules/configuracion.md:33-34` está declarada en el plan.
- **Migas HTTP de Sentry:** `HttpClientIntegration.php:126-161` guarda la query aparte en `http.query`; la clave `url` va sin query. El plan cubre las dos claves.
- **API de `Breadcrumb`:** el constructor de 5 argumentos, `withMetadata`, `withoutMetadata` y `withMessage(string)` existen (`vendor/sentry/sentry/src/Breadcrumb.php:116,230,261,281`). El test literal le pasa una miga con mensaje `null`, así que una implementación que llame a `withMessage(null)` falla el test.
- **PHPStan:** `phpstan.neon` tiene `level: 8` y analiza solo `app` y `tools`. Los tests literales no quedan expuestos a PHPStan.

### Valores recalculados (Haversine, 111,195 km por grado)
- **Combustible 95 desde −33,4378:**
  - E1 queda a 1,1 km y E2 también a 1,1 km. E3 queda a 2,2 km, E4 a 6,7 km y E8 a 23,6 km.
  - El resultado es `['E2','E3','E1']` con `[1.1, 2.2, 1.1]`.
  - Las antigüedades dan `[3, 52, 2]`.
- **Combustible 93:**
  - E5 queda a 1,86 km (se muestra 1,9) y E1 a 1,1 km.
  - E8 queda fuera de 20 km, así que el radio es 20 y el resultado `['E5','E1']`.
- **Kerosene:** el precio `"0"` de E5 se omite y el resultado queda vacío.
- **Consultas desde −33,4678 y −33,5078:** la búsqueda se resuelve en 5 km y en 10 km respectivamente, y el segundo resultado es `['E4','E3','E2']`.
- **Fronteras:**
  - Con diferencia solo de latitud, Haversine da exactamente R·Δφ. X2 queda a 5,04 km, fuera del radio sin redondear y dentro si se redondea, así que el test sí detecta el redondeo indebido.
  - Las antigüedades de 86 400 s y 86 340 s dan 24 y 23 h, y una fecha futura da 0 h.
  - En diciembre `America/Santiago` está en −03:00, así que el formato `T10:00:00-03:00` es correcto.
- **Redirecciones:** el stub de `Http::fake` va dentro del middleware de redirección de Guzzle. Por eso el test de redirecciones falla si no se usa `withoutRedirecting()`: no pasaría aunque el código estuviera mal.
- **Nombres globales:** las funciones y constantes `cne*` y `CNE_*` no se repiten entre los cuatro archivos de test.

### Observaciones (no bloquean)
1. **Sentry en el cliente real.** El test de Sentry confirma el valor en la config, pero no que el callback llegue al cliente de Sentry. Como el proveedor pasa la opción sin tocarla, el riesgo es bajo. Si se quiere cerrar, se puede comprobar en el test no literal `SentryConfigFusionadaTest`: `app(Sentry\State\HubInterface::class)->getClient()?->getOptions()->getBeforeBreadcrumbCallback()` debe ser `[SentrySinTokenCne::class, 'miga']`.
2. **Alcance del filtro de Sentry.** `SentrySinTokenCne` quita `http.query` de todas las migas HTTP, no solo de las de la CNE. Es intencional y seguro; conviene decirlo en el docblock para que nadie lo "arregle" acotándolo.

CRITICA: SIN_OBJECIONES
