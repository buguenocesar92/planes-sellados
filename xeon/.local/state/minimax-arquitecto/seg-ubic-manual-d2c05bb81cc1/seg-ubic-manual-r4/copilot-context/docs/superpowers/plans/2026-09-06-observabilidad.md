# Plan — Observabilidad del CAD

**Spec:** `docs/superpowers/specs/2026-09-06-observabilidad-design.md`
**Rama:** `fix/xss-onboarding-titulo-descripcion`
**Ciclo por tarea:** test rojo → implementación mínima → test verde → `vendor/bin/pint` → commit.

Los tests se corren filtrados (la máquina comparte Docker con el resto del ecosistema):

```
docker compose exec -e APP_ENV=testing -e DB_DATABASE=sistema_test -e PRIVACIDAD_SISTEMA=seguridad \
  app php -d memory_limit=1G ./vendor/bin/pest --filter=<Filtro>
```

`make test` **no** se usa mientras se itera: recrea la BD de desarrollo.

---

## Tarea 1 — Instalar Horizon y configurar la cola real

**Por qué:** `queue:work` bajo supervisord no dice cuántos trabajos esperan ni cuál falló.

1. `composer require laravel/horizon:^5.48` (verificado en seco: instala
   `laravel/horizon v5.48.3`, `laravel/sentinel v1.1.0`, `symfony/polyfill-php83
   v1.41.0`; sin avisos de seguridad).
2. `php artisan horizon:install` publica `config/horizon.php` y
   `app/Providers/HorizonServiceProvider.php`.
3. Ajustar `config/horizon.php`: una sola cola `default` sobre la conexión `redis`,
   `balance => 'auto'`, `minProcesses => 1`, `maxProcesses => 3` en producción y `2` en
   local, `tries => 3` y `timeout` alineado con lo que hoy usa supervisord
   (`--tries=3`, `--max-time=3600`).

**Test (rojo primero)** — `tests/Feature/HorizonConfiguradoTest.php`:

```php
it('supervisa exactamente las colas que el sistema usa', function () {
    $entornos = config('horizon.environments');

    expect($entornos)->toHaveKeys(['production', 'local']);

    foreach ($entornos as $entorno => $supervisores) {
        foreach ($supervisores as $supervisor) {
            expect($supervisor['connection'])->toBe('redis');
            expect($supervisor['queue'])->toBe(['default']);
        }
    }
});

it('no levanta mas procesos de los que caben en los 512 MB del contenedor', function () {
    expect(config('horizon.environments.production.supervisor-1.maxProcesses'))
        ->toBeLessThanOrEqual(3);
});
```

**Commit:** «Horizon reemplaza al queue:work suelto: la cola del CAD deja de ser opaca».

---

## Tarea 2 — Cerrar `/horizon` con Gate por rol

**Por qué:** el panel de Horizon muestra el payload de cada trabajo, y en este sistema
ese payload es el incidente serializado (dirección, descripción, denunciante). Dejarlo
en «cualquier autenticado» convierte a `/horizon` en un lector de datos personales sin
policy — el mismo agujero que el CLAUDE.md del repo describe para los Resources sin
policy, pero peor, porque no pasa por Filament.

1. En `HorizonServiceProvider::gate()`:

```php
protected function gate(): void
{
    Gate::define('viewHorizon', fn (?User $usuario): bool => $usuario?->hasRole(Roles::ADMINISTRADOR) ?? false);
}
```

2. En `config/horizon.php`, `'middleware' => ['web', 'auth', 'mfa']`.

**Test (rojo primero)** — `tests/Feature/AccesoAHorizonTest.php`:

```php
it('le da 403 a quien opera la central', function () {
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);

    $this->actingAs($operador)->get('/horizon')->assertForbidden();
});

it('se abre para quien administra el sistema', function () {
    $admin = User::factory()->create();
    $admin->assignRole(Roles::ADMINISTRADOR);

    $this->actingAs($admin)->get('/horizon')->assertSuccessful();
});

it('no se asoma al anonimo', function () {
    $this->get('/horizon')->assertRedirect('/login');
});
```

**Nota Octane:** `Gate::define` en `boot()` es correcto —el `Gate` es singleton y no
`scoped`—, pero hay que comprobar que el `Gate::before` de Shield (`define_via_gate =>
true`, rol `administrador`) no le abra `/horizon` a nadie más: devuelve `true` sólo para
`administrador` y `null` para el resto, así que el 403 del operador es real. El test
lo verifica en vez de suponerlo.

**Commit:** «/horizon exige rol de administrador: el payload de un trabajo es el incidente».

---

## Tarea 3 — Sustituir `queue:work` por Horizon en Docker

1. `docker/supervisord.conf`: el programa `laravel-worker` pasa de
   `php /app/artisan queue:work redis --sleep=3 --tries=3 --max-time=3600` con
   `numprocs=2` a `php /app/artisan horizon` con **un solo** proceso maestro
   (Horizon levanta sus propios trabajadores). `stopwaitsecs=3600` para que un
   despliegue no corte un trabajo a la mitad.
2. `laravel-schedule` (`schedule:work`) **no se toca**.
3. `docker-compose.yml`, servicio `worker`: el healthcheck pasa de
   `pgrep -f 'queue:work'` a `pgrep -f 'artisan horizon'`.
4. `docker-compose.prod.yml`: revisar que no reintroduzca `queue:work` (hoy no lo hace,
   hereda el `command` del base).

**Test (rojo primero)** — `tests/Unit/ProcesosDeColaTest.php`, que parsea los archivos
reales (`Yaml::parseFile(..., Yaml::PARSE_CUSTOM_TAGS)` por los `!reset`/`!override`):

```php
it('el worker corre horizon y no un queue:work suelto', function () {
    $supervisord = file_get_contents(base_path('docker/supervisord.conf'));

    expect($supervisord)->toContain('artisan horizon');
    expect($supervisord)->not->toContain('queue:work');
});

it('el healthcheck vigila el proceso que de verdad corre', function () {
    $compose = Yaml::parseFile(base_path('docker-compose.yml'), Yaml::PARSE_CUSTOM_TAGS);
    $prueba = implode(' ', $compose['services']['worker']['healthcheck']['test']);

    expect($prueba)->toContain('artisan horizon');
    expect($prueba)->not->toContain('queue:work');
});
```

**Ojo con el gotcha de Pest:** nada de `expect($x)->toContain($y, 'mensaje')` — con
segundo argumento no falla nunca. Los candados van sin mensaje.

**Commit:** «el contenedor de cola corre horizon y el healthcheck vigila ese proceso».

---

## Tarea 4 — `spatie/laravel-health` con comprobaciones reales

1. `composer require spatie/laravel-health:^1.40`.
2. `php artisan vendor:publish --tag="health-config"` y la migración de resultados si el
   paquete la trae.
3. **Pinchar los nombres de clase contra el vendor, no contra la memoria:**
   `ls vendor/spatie/laravel-health/src/Checks/Checks/` y `php artisan health:list`.
   Se registran únicamente los checks que existan en la versión instalada y que este
   sistema pueda responder de verdad: base de datos, Redis, espacio en disco, caché,
   migraciones al día, modo depuración apagado y estado de Horizon.
4. Registro en `AppServiceProvider::boot()` con `Health::checks([...])`. Bajo Octane
   `boot()` corre una vez por arranque de worker: hay que comprobar que un segundo
   arranque no acumule checks duplicados (test que llama a `boot()` dos veces y cuenta).

**Test (rojo primero)** — `tests/Feature/SaludComprobadaTest.php`:

```php
it('comprueba la base, la cache y el disco de verdad', function () {
    $nombres = collect(Health::registeredChecks())->map->getName();

    expect($nombres)->toContain('Database')
        ->and($nombres)->toContain('Cache')
        ->and($nombres)->toContain('UsedDiskSpace');
});

it('registrar dos veces no duplica las comprobaciones', function () {
    $antes = count(Health::registeredChecks());
    (new AppServiceProvider(app()))->boot();

    expect(count(Health::registeredChecks()))->toBe($antes);
});
```

**Commit:** «la salud se comprueba, no se declara: base, Redis, disco, cache y Horizon».

---

## Tarea 5 — Exponer el endpoint de salud con token

**Por qué va con token y no abierto:** el JSON enumera la infraestructura interna —motor
de base, disco libre, si Redis vive, atraso de la cola—. Es reconocimiento gratis para
quien ya tiene un pie dentro, y el compose de producción anota que el día que el sistema
se publique detrás del Caddy sólo hay que cambiar el `.env`: la protección no puede
depender de que hoy esté en loopback.

1. `SALUD_TOKEN=` en `.env.example` (vacío, con comentario), nunca en código.
2. Middleware `app/Http/Middleware/ExigirTokenDeSalud.php` que compara con
   `hash_equals()` —comparación en tiempo constante— y responde 404 si el token no está
   configurado, para no anunciar que el endpoint existe.
3. Ruta en `routes/web.php` con `throttle`, apuntando al controlador JSON del paquete.
4. `/up` se queda intacto.

**Test (rojo primero)** — `tests/Feature/EndpointDeSaludTest.php`:

```php
it('no le cuenta nada a quien no trae el token', function () {
    config()->set('salud.token', 'un-token-de-prueba');

    $this->getJson('/salud')->assertForbidden();
});

it('responde el diagnostico con el token correcto', function () {
    config()->set('salud.token', 'un-token-de-prueba');

    $this->getJson('/salud?token=un-token-de-prueba')->assertSuccessful();
});

it('se esconde cuando no hay token configurado', function () {
    config()->set('salud.token', null);

    $this->getJson('/salud')->assertNotFound();
});
```

**Commit:** «el diagnostico de salud sale por HTTP, pero sólo a quien trae el token».

---

## Tarea 6 — `spatie/laravel-schedule-monitor` sobre las 9 tareas

1. `composer require spatie/laravel-schedule-monitor:^4.3`.
2. Publicar config y migración; correr la migración.
3. En `routes/console.php`, poner `->monitorName('...')` a las nueve tareas
   (`backup:clean`, `backup:run`, `backup:monitor`, `vehiculos:purgar-rastro`,
   `avisos:purgar`, `turnos:cerrar-vencidos`, `sanctum:prune-expired`,
   `activitylog:clean`, `incidentes:anonimizar-denunciantes`, `avisos:escalar`) con un
   `graceTimeInMinutes()` acorde a su frecuencia: generoso para las diarias, corto para
   `avisos:escalar`, que corre cada dos minutos porque el plazo del pánico es ese.
4. Agendar la limpieza de registros viejos del propio monitor.
5. `schedule-monitor:sync` en el arranque del contenedor.

**Test (rojo primero)** — `tests/Feature/TareasVigiladasTest.php`:

```php
it('vigila todas las tareas programadas, sin excepciones', function () {
    $tareas = collect(app(Schedule::class)->events());

    $sinNombre = $tareas->filter(fn ($tarea) => blank($tarea->monitorName ?? null));

    expect($sinNombre)->toBeEmpty();
});
```

**Commit:** «las nueve tareas programadas quedan vigiladas: que una no corra es un hecho».

---

## Tarea 7 — Pulse: dejar la decisión escrita donde se busca

No se instala (spec §2.4). Se anota la decisión en `docs/DESPLIEGUE.md` con los números
—15 GB para seis islas, Redis capado a 200 MB compartido con la cola de despacho— para
que la próxima persona no la vuelva a plantear desde cero.

**Commit:** «anotado por qué Pulse no entra en esta isla».

---

## Tarea 8 — Cierre

- `vendor/bin/pint`
- Suite completa filtrada por lo tocado + `make stan`
- Revisar `config/octane.php` → `flush` por si algún paquete dejó un singleton con estado
- CHANGELOG
