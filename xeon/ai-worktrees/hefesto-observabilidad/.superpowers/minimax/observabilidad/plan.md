# Plan: observabilidad de fábrica en hefesto-scaffold (slug `observabilidad`)

Spec: `docs/superpowers/specs/2026-11-28-observabilidad-design.md` (leerla entera antes de empezar: trae el
contrato acordado con dev-96/infra-contabo y las decisiones). Rama `feature/observabilidad` en el worktree
`/home/cesar/ai-worktrees/hefesto-observabilidad`. Entidad Hefesto: nada municipal.

Objetivo: que todo sistema generado por `./scaffold new` traiga (1) `php artisan smoke` post-despliegue,
(2) latidos de «dejó de pasar» como chequeos del smoke y (3) métricas mínimas en `/metrics`, solo por la red
directa de la isla.

## Re-plan 29-nov (tras `bloqueo.md`)

Tres adjuntos venían sin el formato de Pint (`fully_qualified_strict_types`, `ordered_imports`):
`ContadoresHttpTest.php.txt`, `EndpointDeMetricasTest.php.txt` y `ObservabilidadViajaAlProyectoTest.php.txt`.
Era un defecto del plan: el arquitecto los reemitió ya formateados (solo cambia la forma: la clase con nombre
completo pasa a `use` + nombre corto; las aserciones son las mismas). `LatidoTest` y `SmokeTest` no cambian.
Lo pendiente para el constructor, sin tocar el código ya entregado salvo que un test lo exija:

1. Volver a copiar con `cp` los tres adjuntos reemitidos a su destino (`tests/Feature/Observabilidad/` y
   `tests/Generador/`), sin editarlos.
2. Registrar con `verificar.sh` (tarea `final`) los tests de esos tres archivos en verde, y los pasos 3
   (`pint --test`, comando **literal** del plan, con todas sus rutas) y 4 (`cmp`) de la verificación final,
   además de PHPStan y los dos escáneres sobre el estado final.
3. Commit local de los tres tests (`git commit --only`), en español y sin atribución a IA.

No se edita ningún adjunto ni se borra `verificacion.txt`. El bloqueo anterior quedó archivado en
`bloqueo-1-resuelto.md`.

## Diagnóstico

- El preset base copia el árbol entero del scaffold: `presets/completo/Preset.php:38` (`CopiarArbol` con
  `Exclusiones::delArbolBase()`). Lo que se agrega a `app/`, `config/`, `routes/`, `bootstrap/`, `tests/Feature/`
  viaja solo a cada proyecto. **No se toca `generador/` ni `presets/`.**
- Sondas existentes: `bootstrap/app.php:39-42` registra `/healthz` y `/readyz` sin grupo de middleware;
  `ObservabilityController` (`app/Http/Controllers/ObservabilityController.php:70-81`). infra-contabo ya sondea
  `/readyz`: **no duplicar readiness**.
- `app/Support/Observability/Metrics.php:14-160`: contadores en memoria de proceso; solo los alimenta
  `RequestContextMiddleware.php:49` en rutas de la API. Bajo Octane cada worker ve lo suyo. **No se toca.**
- `routes/api.php:68-78`: `/api/observability/metrics` tras `headless.token`. **No se toca.**
- `app/Http/Middleware/FronteraDeRol.php:31-44`: global (`bootstrap/app.php:49`), en rol `api` solo sirve
  `/api/v1/*`, `healthz`, `readyz`, `up`. `/metrics` queda 404 en rol `api` a propósito. **No se toca.**
- `app/Support/Security/TrustedNetwork.php:47-54` (`contains`) y `:61-105` (`isSafeCidr`): rechaza `0.0.0.0/0`,
  RFC1918 y loopback enteros; acepta `/32`. Se reutiliza para el candado de `/metrics`.
- `routes/console.php:80-85`: último bloque agendado. Se **agrega** al final el latido del programador.
- `config/observability.php:1-25`: se **agregan** claves; no se cambia ninguna existente.
- `.env.example:184-191`: bloque comentado `OBSERVABILITY_*`; `tests/Feature/EnvExampleCompletoTest.php` exige
  documentar toda clave que `config/` lea.
- `docker-compose.prod.yml:91`: el worker es `queue:work redis --queue=default,rebuilds`; **no hay Horizon** en
  `composer.json` (Laravel `^13.0`, Octane `^2.15`, Pest `^4.7`, PHP `^8.4`). Las métricas de cola usan
  `Queue::size()` y la tabla de fallidos.
- `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:42-51`: con `HEFESTO_ADMIN_VPN_ONLY=true` (defecto,
  `config/headless.php:29`) `/admin/login` responde 403 desde fuera de Tailscale; por eso el panel acepta
  `200,403` por defecto.
- Tests: no hay `.env` en el worktree ni base MariaDB; los tests nuevos usan conexiones SQLite `:memory:`
  propias y caché `array`, sin `RefreshDatabase`.

Archivos compartidos con otros carriles (registro-21719, wcag-ci, propagacion): `bootstrap/app.php`,
`config/observability.php`, `routes/console.php`, `.env.example`, `README-despliegue.md`. En todos el cambio es
**solo agregar líneas**; no se reordena, reformatea ni borra nada existente. No tocar `ComandoUpgrade`, CI
generado, `EncryptedSeguro` ni nada de esos carriles.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son cinco piezas pequeñas y directas (un value helper de
  caché, un comando, un middleware, un controlador y un formateador), sin variantes intercambiables ni tres
  casos concretos de la misma variación; un patrón sería anticipación prematura.

## Reglas para el constructor (todas las tareas)

- Los tests de aceptación son los adjuntos de `.superpowers/minimax/observabilidad/adjuntos/*.php.txt`. Se copian
  **literalmente** con `cp` a la ruta indicada (sin el `.txt`) y no se editan. La tarea final comprueba con `cmp`.
- TDD: copiar el test, `verificar.sh … --rojo`, implementar, `verificar.sh` en verde, commit local de la tarea con
  `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en español, sin
  atribución a IA.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` (ya incluido en los comandos de abajo).
- `declare(strict_types=1);`, clases `final`, PHPDoc de tipos para PHPStan nivel 8, estilo Pint del repo.
- Nunca imprimir ni registrar el mensaje de una excepción en el smoke ni en `/metrics`: solo códigos fijos.
- Comentarios en español, explicando el porqué, como el resto del repo.
- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Tarea 1 — Configuración, latidos y sonda de cola

Archivos:
- `config/observability.php`: **agregar** al array (después de `'alerts'`) exactamente estas claves:

```php
    // Latidos esperados: «nombre:minutos,nombre:minutos». El smoke falla si alguno
    // envejece más de sus minutos (App\Support\Observability\Latido).
    'latidos' => (string) env('OBSERVABILITY_LATIDOS', 'programador:5'),

    // Latencia y errores HTTP agregados en la caché (App\Http\Middleware\MedirHttp).
    'http_metrics' => (bool) env('OBSERVABILITY_HTTP_METRICS', true),

    // `php artisan smoke` (contrato con isla-desplegar, ver README-despliegue.md).
    'smoke' => [
        'url' => (string) env('OBSERVABILITY_SMOKE_URL', 'http://127.0.0.1:8000'),
        'rutas' => (string) env('OBSERVABILITY_SMOKE_RUTAS', '/,/healthz'),
        'panel_login' => (string) env('OBSERVABILITY_SMOKE_PANEL_LOGIN', '/admin/login'),
        'panel_estados' => (string) env('OBSERVABILITY_SMOKE_PANEL_ESTADOS', '200,403'),
        'timeout_s' => (int) env('OBSERVABILITY_SMOKE_TIMEOUT_S', 5),
        'cola' => (bool) env('OBSERVABILITY_SMOKE_COLA', true),
        'cola_espera_s' => (int) env('OBSERVABILITY_SMOKE_COLA_ESPERA_S', 20),
    ],

    // `/metrics`: solo por la red directa de la isla (App\Http\Middleware\SoloRedDeMetricas).
    'metrics' => [
        'cidrs' => (string) env('OBSERVABILITY_METRICS_CIDRS', ''),
        'token' => env('OBSERVABILITY_METRICS_TOKEN'),
        'colas' => (string) env('OBSERVABILITY_METRICS_COLAS', 'default,rebuilds'),
    ],
```

- `.env.example`: **agregar** justo después de `# OBSERVABILITY_SLOW_REQUEST_MS=1000` (línea 191) estas líneas
  comentadas, en este orden:

```
# OBSERVABILITY_LATIDOS=programador:5
# OBSERVABILITY_HTTP_METRICS=true
# OBSERVABILITY_SMOKE_URL=http://127.0.0.1:8000
# OBSERVABILITY_SMOKE_RUTAS=/,/healthz
# OBSERVABILITY_SMOKE_PANEL_LOGIN=/admin/login
# OBSERVABILITY_SMOKE_PANEL_ESTADOS=200,403
# OBSERVABILITY_SMOKE_TIMEOUT_S=5
# OBSERVABILITY_SMOKE_COLA=true
# OBSERVABILITY_SMOKE_COLA_ESPERA_S=20
# OBSERVABILITY_METRICS_CIDRS=
# OBSERVABILITY_METRICS_TOKEN=
# OBSERVABILITY_METRICS_COLAS=default,rebuilds
```

- `app/Support/Observability/Latido.php` (nuevo):

```php
final class Latido
{
    public const string PREFIJO = 'hefesto:latido:';

    /** Guarda now()->getTimestamp() sin vencimiento en la caché por defecto. */
    public static function marcar(string $nombre): void;

    /** null = nunca marcado; si no, max(0, ahora - marca). Lanza si la caché falla (quien llama decide). */
    public static function edadEnSegundos(string $nombre): ?int;

    /** @return array<string, int>  nombre => minutos, en el orden configurado */
    public static function esperados(): array;
}
```
  - Nombre válido: `/\A[a-z0-9._-]{1,64}\z/`; si no, `InvalidArgumentException` (en `marcar` y `edadEnSegundos`).
  - `esperados()` parte `config('observability.latidos')` por comas, recorta espacios, exige
    `/\A([a-z0-9._-]{1,64}):([1-9][0-9]{0,5})\z/` y descarta lo demás sin lanzar.
- `app/Jobs/SondaDeCola.php` (nuevo): `final class SondaDeCola implements ShouldQueue` (traits `Dispatchable`,
  `Queueable`), `__construct(public readonly string $ficha)`,
  `public static function claveDeFicha(string $ficha): string` → `'hefesto:sonda-cola:'.$ficha`,
  `handle(): void` → `Cache::put(self::claveDeFicha($this->ficha), '1', 300)` y `Latido::marcar('cola')`.
  `public int $tries = 1;`.
- `routes/console.php`: **agregar al final**:

```php
// El latido del programador: si `schedule:work` muere, este latido envejece y el
// smoke horario del despliegue falla (App\Support\Observability\Latido).
Schedule::call(fn () => Latido::marcar('programador'))
    ->everyMinute()
    ->name('hefesto:latido-programador');
```
  con `use App\Support\Observability\Latido;` agregado a los `use` del archivo.

Test (copia literal): `.superpowers/minimax/observabilidad/adjuntos/LatidoTest.php.txt` →
`tests/Feature/Observabilidad/LatidoTest.php`.

Verificación:
1. `bash $S/verificar.sh observabilidad 1 --rojo '~/bin/carga-segura obs-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/LatidoTest.php'`
   (antes del código: falla porque `App\Support\Observability\Latido` no existe).
2. `bash $S/verificar.sh observabilidad 1 '~/bin/carga-segura obs-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/LatidoTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/RespaldoVigiladoTest.php'`
   → todo verde, salida 0.

Criterios: los 12 casos de `LatidoTest` verdes (incluido el dataset), `EnvExampleCompletoTest` y
`RespaldoVigiladoTest` siguen verdes.

## Tarea 2 — `php artisan smoke`

Archivo: `app/Console/Commands/Smoke.php` (nuevo), `final class Smoke extends Command`.

- Firma exacta: `protected $signature = 'smoke {--omitir=* : Familias a omitir: rutas, panel, base, cache, cola, latidos}';`
  `protected $description = 'Smoke post-despliegue: una línea JSON por chequeo; sale 1 si alguno falla.';`
- Salida: **solo** líneas JSON (`$this->line(json_encode($fila, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR))`),
  una por chequeo. Claves en este orden: `chequeo` (string), `ok` (bool), `ms` (int ≥ 0, duración del chequeo),
  `detalle` (string, solo si falla, de la lista fija de abajo), `edad_s` (int, solo en latidos con edad conocida).
  Nada más: ni cuerpos de respuesta, ni mensajes de excepción, ni URLs completas, ni configuración.
- Retorno: `self::FAILURE` (1) si algún chequeo tiene `ok=false`; si no `self::SUCCESS` (0).
- Validación previa de la URL base `config('observability.smoke.url')`: `parse_url` con esquema `http|https`,
  `host` no vacío, sin `user`, `pass`, `path` (se tolera `/` final), `query` ni `fragment`. Si no pasa: emite
  **una sola** línea `{"chequeo":"configuracion","ok":false,"ms":0,"detalle":"url_invalida"}`, no hace
  ninguna petición ni otro chequeo, y retorna 1.
- Orden y contenido de los chequeos (cada familia se salta si está en `--omitir`):
  1. `rutas`: por cada elemento no vacío (trim) de `observability.smoke.rutas` partido por comas. Ruta válida:
     `/\A\/(?!\/)[A-Za-z0-9._~\/-]*\z/` (empieza con `/`, no con `//`; sin `:`, `@`, `?`, `#`, `\`, espacios).
     Inválida → `{"chequeo":"ruta:invalida","ok":false,"ms":0,"detalle":"ruta_invalida"}` y **sin petición**.
     Válida → `chequeo` `ruta:<path>`, GET a `rtrim(url,'/').$path` con
     `Http::withoutRedirecting()->timeout($timeout)->connectTimeout($timeout)->accept('*/*')->get(...)`; ok si
     status == 200, si no `detalle` `http_<status>`; `ConnectionException`/cualquier `Throwable` → `sin_respuesta`.
  2. `panel`: igual con `observability.smoke.panel_login` (misma validación), `chequeo` `panel:<path>`; ok si el
     status está en la lista entera de `observability.smoke.panel_estados` (comas). Ruta inválida →
     `panel:invalida` / `ruta_invalida`.
  3. `base`: `DB::connection()->select('select 1')`; `Throwable` → `base_no_responde`.
  4. `cache`: `put` de `'hefesto:smoke:'.Str::random(16)` con valor aleatorio por 30 s, `get` igual, `forget`;
     distinto o `Throwable` → `cache_no_responde`.
  5. `cola` (solo si `observability.smoke.cola` es true): `$ficha = Str::random(32)`;
     `SondaDeCola::dispatch($ficha)`; luego comprobar `Cache::has(SondaDeCola::claveDeFicha($ficha))` de inmediato
     y, mientras no esté y no se pase `cola_espera_s` segundos, dormir 250 ms (`usleep(250_000)`) y repetir.
     Con `cola_espera_s = 0` se comprueba **una** vez. No está → `sin_procesar`; `Throwable` al despachar o leer →
     `cola_no_responde`.
  6. `latidos`: por cada `Latido::esperados()` → `chequeo` `latido:<nombre>`; edad `null` → `nunca_registrado`;
     edad > minutos×60 → `atrasado` con `edad_s`; ok → incluye `edad_s`. `Throwable` → `cache_no_responde`.
- `$timeout` = `max(1, (int) config('observability.smoke.timeout_s'))`.
- No usar `$this->info/error/table`; nada de colores.

Test (copia literal): `adjuntos/SmokeTest.php.txt` → `tests/Feature/Observabilidad/SmokeTest.php`.

Verificación:
1. `bash $S/verificar.sh observabilidad 2 --rojo '~/bin/carga-segura obs-t2 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/SmokeTest.php'`
2. `bash $S/verificar.sh observabilidad 2 '~/bin/carga-segura obs-t2 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/SmokeTest.php tests/Feature/Observabilidad/LatidoTest.php'`
   → verde, salida 0.

Criterios: todos los casos de `SmokeTest` verdes; la salida no contiene mensajes de excepción ni cuerpos.

## Tarea 3 — Métricas HTTP agregadas en caché

Archivos:
- `app/Support/Observability/ContadoresHttp.php` (nuevo):

```php
final class ContadoresHttp
{
    public const string PREFIJO = 'hefesto:http:';
    /** Límites superiores de los buckets, en segundos, en orden. */
    public const array BUCKETS = [0.1, 0.25, 0.5, 1.0, 2.5, 5.0];

    public static function registrar(int $status, float $segundos): void;

    /** @return array{clases: array<string, int>, buckets: array<string, int>, count: int, sum_ms: int} */
    public static function leer(): array;

    /** Borra todas las claves del módulo (tests y diagnóstico). */
    public static function reiniciar(): void;
}
```
  - `registrar`: clase = `intdiv($status, 100).'xx'` acotada a `1xx`..`5xx` (fuera de rango no cuenta clase);
    `Cache::increment` de `PREFIJO.'clase:'.$clase`, de `PREFIJO.'le:'.$etiqueta` para **cada** bucket con
    `$segundos <= $limite` (acumulado), de `PREFIJO.'count'` y de `PREFIJO.'sum_ms'` por `(int) round($segundos * 1000)`.
  - Etiqueta del bucket: el límite como string sin ceros sobrantes: `'0.1','0.25','0.5','1','2.5','5'`.
  - `leer()` devuelve siempre las cinco clases y los seis buckets (ceros incluidos), en ese orden, como `int`.
- `app/Http/Middleware/MedirHttp.php` (nuevo): `handle(Request $request, Closure $next): Response`; mide con
  `hrtime(true)` alrededor de `$next($request)` y, si `config('observability.http_metrics')` es true y el path no es
  `healthz`, `readyz`, `up` ni `metrics` (`$request->is(...)`), llama `ContadoresHttp::registrar(...)` dentro de
  `try { … } catch (\Throwable) {}`: una caché caída nunca rompe la petición. Devuelve la respuesta intacta.
- `bootstrap/app.php`: **agregar** dentro de `withMiddleware`, inmediatamente después de
  `$middleware->prepend(FronteraDeRol::class);` (línea 49), una línea `$middleware->append(MedirHttp::class);`
  con un comentario corto del porqué, y su `use App\Http\Middleware\MedirHttp;`. Nada más en ese archivo en
  esta tarea.

Test (copia literal): `adjuntos/ContadoresHttpTest.php.txt` → `tests/Feature/Observabilidad/ContadoresHttpTest.php`.

Verificación:
1. `bash $S/verificar.sh observabilidad 3 --rojo '~/bin/carga-segura obs-t3 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/ContadoresHttpTest.php'`
2. `bash $S/verificar.sh observabilidad 3 '~/bin/carga-segura obs-t3 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/ContadoresHttpTest.php tests/Feature/SondasDeOrquestacionTest.php tests/Feature/ObservabilidadTest.php tests/Feature/FronteraDeRolTest.php'`
   → verde, salida 0. Si `ObservabilidadTest` o `FronteraDeRolTest` necesitan una base que el worktree no tiene,
   registrar en `verificacion.txt` la salida literal y correrlos además con
   `env -C /home/cesar/ai-worktrees/hefesto-observabilidad tools/dev/test-aislado.sh tests/Feature/ObservabilidadTest.php tests/Feature/FronteraDeRolTest.php`
   (por `carga-segura`), dejando también esa salida.

## Tarea 4 — Endpoint `/metrics`

Archivos:
- `app/Http/Middleware/SoloRedDeMetricas.php` (nuevo), en este orden, todo con `abort(404)`:
  1. si `$request->headers->has('cf-connecting-ip')`, `has('x-forwarded-for')` o `has('forwarded')`;
  2. `$ip = (string) $request->server->get('REMOTE_ADDR', '')` (**no** `$request->ip()`); si
     `! TrustedNetwork::contains($ip, config('observability.metrics.cidrs'))`;
  3. `$token = config('observability.metrics.token')`; si es string no vacío (trim) y
     `! hash_equals($token, (string) $request->bearerToken())`.
- `app/Support/Observability/Indicadores.php` (nuevo), `public static function prometheus(): string`, texto
  Prometheus 0.0.4 con `# HELP`/`# TYPE` por familia y terminado en `\n`:
  - `hefesto_up{componente="base"}` 1/0 (`DB::connection()->select('select 1')`) y
    `hefesto_up{componente="cache"}` 1/0 (put/get de prueba) — gauge.
  - `hefesto_cola_pendientes{cola="<n>"}` por cada nombre de `observability.metrics.colas` válido
    (`/\A[a-z0-9._-]{1,64}\z/`), con `Queue::size($n)`; la que falla se omite — gauge.
  - `hefesto_trabajos_fallidos` = count de `config('queue.failed.table','failed_jobs')` en la conexión
    `config('queue.failed.database')` (o la por defecto si es null); si falla se omite la familia — gauge.
  - Por cada latido esperado: `hefesto_latido_edad_segundos{nombre}` (solo si tiene edad) y
    `hefesto_latido_atrasado{nombre}` 1 si nunca/atrasado, 0 si no — gauges. Si la caché falla, se omiten.
  - De `ContadoresHttp::leer()` (si falla, se omite): `hefesto_http_peticiones_total{clase="2xx"}` por cada clase
    (counter); histograma `hefesto_http_duracion_segundos` con `_bucket{le="0.1"}` … `_bucket{le="5"}`,
    `_bucket{le="+Inf"}` = count, `_sum` = `sum_ms/1000` formateado sin ceros sobrantes (`0.35`, `0`, `1.25`) y
    `_count`.
  - Nunca incluye mensajes de excepción, hosts, usuarios ni rutas.
- `app/Http/Controllers/MetricasController.php` (nuevo), `final`, `__invoke(): Response` →
  `response(Metrics::prometheus().Indicadores::prometheus(), 200, ['Content-Type' => 'text/plain; version=0.0.4; charset=utf-8', 'Cache-Control' => 'no-store'])`.
- `bootstrap/app.php`: **agregar** dentro del `then:` de `withRouting`, después de la línea de `/readyz`:

```php
            // Métricas: solo por la red directa de la isla (ISLA_BIND_IP), nunca por el
            // túnel. Sin grupo de middleware, como las sondas. Ver README-despliegue.md.
            Route::get('/metrics', MetricasController::class)
                ->middleware(SoloRedDeMetricas::class)
                ->name('observability.metrics.isla');
```
  con sus dos `use`. Nada más en ese archivo en esta tarea.

Test (copia literal): `adjuntos/EndpointDeMetricasTest.php.txt` → `tests/Feature/Observabilidad/EndpointDeMetricasTest.php`.

Verificación:
1. `bash $S/verificar.sh observabilidad 4 --rojo '~/bin/carga-segura obs-t4 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/EndpointDeMetricasTest.php'`
2. `bash $S/verificar.sh observabilidad 4 '~/bin/carga-segura obs-t4 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad tests/Feature/SondasDeOrquestacionTest.php'`
   → verde, salida 0.

## Tarea 5 — Documentación y viaje al proyecto generado

Archivos:
- `README-despliegue.md`: **agregar** una sección `## Observabilidad` antes de `## Desarrollo local contra el
  compose de producción`, que diga, en prosa corta y con estos literales:
  - el paso 3b de isla-desplegar corre `docker compose exec -T app php artisan smoke` vía `ISLA_SMOKE_CMD`
    (lo configura infra-contabo), y el timer horario corre el mismo smoke y alerta por `roles/alertas_envio`;
  - la tabla de chequeos y `detalle` posibles, `--omitir` (primer despliegue: `--omitir=latidos`);
  - cómo declarar un latido propio: `Latido::marcar('facturas')` en el job y `OBSERVABILITY_LATIDOS=programador:5,facturas:1500`;
  - `/metrics` responde solo a lo que llega directo por `ISLA_BIND_IP`: `OBSERVABILITY_METRICS_CIDRS` con la IP
    del scraper en `/32` (vacío = 404), `OBSERVABILITY_METRICS_TOKEN` opcional, 404 con cabeceras de túnel/proxy,
    y que en rol `api` no se sirve;
  - que `/readyz` lo sondea isla-desplegar y el smoke no lo duplica.
- Test (copia literal): `adjuntos/ObservabilidadViajaAlProyectoTest.php.txt` →
  `tests/Generador/ObservabilidadViajaAlProyectoTest.php`.

Verificación:
1. `bash $S/verificar.sh observabilidad 5 --rojo '~/bin/carga-segura obs-t5 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObservabilidadViajaAlProyectoTest.php --filter=README'`
2. `bash $S/verificar.sh observabilidad 5 '~/bin/carga-segura obs-t5 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObservabilidadViajaAlProyectoTest.php tests/Feature/EnvExampleCompletoTest.php'`
   → verde, salida 0.

## Verificación final

Todas con `bash $S/verificar.sh observabilidad final '<cmd>'`:
1. `~/bin/carga-segura obs-final -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad tests/Generador/ObservabilidadViajaAlProyectoTest.php tests/Feature/SondasDeOrquestacionTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/RespaldoVigiladoTest.php tests/Feature/SaludDelSistemaTest.php`
2. `~/bin/carga-segura obs-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Observability app/Jobs app/Console/Commands/Smoke.php app/Http/Middleware/MedirHttp.php app/Http/Middleware/SoloRedDeMetricas.php app/Http/Controllers/MetricasController.php`
3. `./vendor/bin/pint --test app/Support/Observability app/Jobs app/Console/Commands/Smoke.php app/Http/Middleware/MedirHttp.php app/Http/Middleware/SoloRedDeMetricas.php app/Http/Controllers/MetricasController.php config/observability.php routes/console.php bootstrap/app.php tests/Feature/Observabilidad tests/Generador/ObservabilidadViajaAlProyectoTest.php`
4. `bash -c 'for f in LatidoTest SmokeTest ContadoresHttpTest EndpointDeMetricasTest; do cmp .superpowers/minimax/observabilidad/adjuntos/$f.php.txt tests/Feature/Observabilidad/$f.php || exit 1; done; cmp .superpowers/minimax/observabilidad/adjuntos/ObservabilidadViajaAlProyectoTest.php.txt tests/Generador/ObservabilidadViajaAlProyectoTest.php'`
5. `~/bin/carga-segura obs-fuzzer -- red-team-fuzzer .`
6. `~/bin/carga-segura obs-upd -- universal-pattern-detector --with-semgrep .`

Si PHPStan sobre todo `app/` está disponible sin reventar memoria, correr además
`~/bin/carga-segura obs-phpstan-full -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y dejar su salida.

## Fuera de alcance

- Todo lo de infra-contabo: `ISLA_SMOKE_CMD`, el timer horario, `roles/alertas_envio`, el scrape (dev-96).
- Canal de alerta propio (correo/webhook) desde la app: el contrato lo deja en la isla.
- Horizon, Prometheus/Grafana/Alertmanager, servicios de pago, Sentry.
- Tocar `generador/`, `presets/`, `Metrics.php`, `RequestContextMiddleware.php`, `ObservabilityController.php`,
  `FronteraDeRol.php`, `routes/api.php`, `routes/web.php`, `docker-compose*.yml`, `.github/`.
- Migraciones, UI del panel, cambios en `SaludDelSistema`.
- Archivos de los carriles registro-21719, wcag-ci y propagacion.

Crítica DeepSeek: si no hay saldo/clave, se sella con AVISO (la crítica no bloquea).

PLAN_LISTO
