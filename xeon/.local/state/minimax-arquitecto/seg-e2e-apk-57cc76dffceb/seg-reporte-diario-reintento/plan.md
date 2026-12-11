# Plan: el reporte diario a la jefatura se entrega por destinatario y se reintenta solo

Rama feature/claude-seg-reporte-diario-reintento-20261127 desde origin/release/claude-r6-20261127 (c299a171).
Worktree /home/cesar/ai-worktrees/seg-reporte-diario-reintento. Repo MUNICIPAL (seguridad-graneros).

REGLAS (obligatorias):
- Pest SOLO bajo flock y SOLO los tests del área (más DocumentacionAlDiaTest):
  `PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-reporte-diario-reintento'`
  (seg-test.sh levanta MariaDB y Redis propios de este worktree).
- PHPStan y pint en docker bajo el mismo flock:
  `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-reporte-diario-reintento:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G <rutas>`
  (pint: `./vendor/bin/pint --test <rutas>` en lugar de phpstan).
- Sin `pkill -f`, sin `migrate:fresh` fuera de la base efímera, sin push, sin gh, sin atribución a IA en commits
  (mensajes en español, sin Co-Authored-By). Commit por tarea con `git commit --only -- <rutas>`. No tocar phpunit.xml.
  vendor/ está sin seguimiento y NO se commitea. El aviso de phpdotenv «Failed to open stream» de Pest es del entorno.
- Ninguna dirección de correo en claro en logs, en la tabla nueva ni en mensajes de consola.

## Diagnóstico
1. app/Mail/ReporteDiarioJefatura.php:133-141 — `failed()` suelta el candado del día
   (`Cache::forget(self::candado($this->dia))`) y deja un error en el log, pero nada relanza el envío: el docblock
   (líneas 125-128) lo dice, «Nada lo relanza solo». El destinatario que falló se queda sin reporte.
2. app/Console/Commands/EnviarReporteDiarioJefatura.php:74-77 — el comando encola a TODOS los destinatarios vigentes,
   sin saber quién ya lo recibió. Con el candado libre (punto 1), volver a correrlo a mano repite el correo a quienes
   sí lo recibieron. No existe registro por destinatario y día.
3. app/Mail/ReporteDiarioJefatura.php:39 — el correo no anota su entrega: `Mailable::send()`
   (vendor/laravel/framework/src/Illuminate/Mail/Mailable.php:202) es lo que llama el worker vía
   `SendQueuedMailable::handle()` (vendor/.../Mail/SendQueuedMailable.php:112); es el punto donde marcar «enviado».
4. routes/console.php:429-434 — sólo hay la corrida de las 07:00; no hay reintento programado.
5. tests/Feature/Reportes/ReporteDiarioCandadoYCacheTest.php:61-75 fija el comportamiento viejo (tras un fallo, el
   comando a mano reencola a los 3: espera 6). Con este cambio debe reencolar sólo al que falló: espera 4.
6. tests/Feature/Reportes/EnvioReporteDiarioJefaturaTest.php:97 filtra los eventos del schedule con
   `str_contains($command, 'reportes:diario-jefatura')`: por eso el comando nuevo se llama
   `reportes:reintentar-diario-jefatura` (no contiene esa subcadena) y ese test no se toca.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un registro de entregas con un reclamo atómico (INSERT IGNORE /
  UPDATE condicional) usado desde dos comandos y el correo; una clase de servicio basta y no hay variación de
  comportamiento ni acoplamiento que lo justifique.

## Tarea 1: registro de entregas, correo que se anota, comando que sólo manda a los pendientes y reintento programado

### Archivos
- NUEVO `database/migrations/2026_11_27_201700_crear_entregas_reporte_diario.php` (prefijo único, verificado contra
  todas las ramas).
- NUEVO `app/Models/EntregaDelReporteDiario.php`.
- NUEVO `app/Support/Reportes/EntregasDelReporteDiario.php`.
- NUEVO `app/Console/Commands/ReintentarReporteDiarioJefatura.php`.
- `app/Mail/ReporteDiarioJefatura.php`, `app/Console/Commands/EnviarReporteDiarioJefatura.php`, `routes/console.php`.
- NUEVO `tests/Feature/Reportes/ReintentoDelReporteDiarioTest.php` (texto EXACTO abajo; primero, en rojo).
- `tests/Feature/Reportes/ReporteDiarioCandadoYCacheTest.php` (sólo el test de las líneas 61-75, ver abajo).

### Migración (aditiva, sólo CREATE TABLE)
Docblock en español: qué guarda, que NO guarda la dirección (sólo su HMAC), que se poda a los 90 días.
```php
Schema::create('entregas_reporte_diario', function (Blueprint $tabla): void {
    $tabla->id();
    $tabla->date('dia');
    $tabla->char('destinatario_hash', 64);
    $tabla->string('estado', 10); // pendiente | enviado | fallido
    $tabla->unsignedSmallInteger('intentos')->default(1);
    $tabla->timestamp('enviado_en')->nullable();
    $tabla->timestamps();
    $tabla->unique(['dia', 'destinatario_hash']);
});
```
`down()`: `Schema::dropIfExists('entregas_reporte_diario');`

### Modelo `App\Models\EntregaDelReporteDiario`
`final class ... extends Model`, `use Prunable;`, `protected $table = 'entregas_reporte_diario';`, `$guarded = []` no:
`$fillable = ['dia', 'destinatario_hash', 'estado', 'intentos', 'enviado_en']`, `@property` de cada columna, y
```php
/** @return Builder<static> */
public function prunable(): Builder
{
    return self::query()->where('dia', '<', now()->subDays(self::DIAS_DE_CONSERVACION)->toDateString());
}
```
con `public const DIAS_DE_CONSERVACION = 90;`. Mismo estilo que app/Models/RegistroDeAvisoAlVecino.php.

### Servicio `App\Support\Reportes\EntregasDelReporteDiario` (final, sin estado, se resuelve con `app()`)
Todo con `DB::table('entregas_reporte_diario')` (constructor de consultas, atómico). Contrato EXACTO:
```php
public const ENVIADO = 'enviado';
public const PENDIENTE = 'pendiente';
public const FALLIDO = 'fallido';
/** Un pendiente sin noticias por más de esto se da por perdido (los reintentos del correo suman ~25 min). */
public const MINUTOS_SIN_NOTICIAS = 60;

/** HMAC-SHA256 de la dirección normalizada (trim + mb_strtolower) con config('app.key'): nunca la dirección en claro. */
public static function huella(string $correo): string;

/**
 * Reclama el envío de $dia a $correo. true = quien llama DEBE encolar el correo.
 * - Sin fila y $crear=true: INSERT IGNORE (insertOrIgnore) estado pendiente, intentos 1 → true si insertó 1 fila.
 * - Con fila: UPDATE ... SET estado=pendiente, intentos=intentos+1, updated_at=now()
 *   WHERE dia=? AND destinatario_hash=? AND (estado='fallido' OR (estado='pendiente' AND updated_at < now()-60 min))
 *   → true sólo si afectó 1 fila. 'enviado' nunca se reclama.
 * - Sin fila y $crear=false: false.
 */
public function reclamar(string $dia, string $correo, bool $crear = true): bool;

/** --forzar: deja la fila en pendiente (la crea si falta) sin mirar su estado, intentos+1. */
public function forzar(string $dia, string $correo): void;

public function yaEnviado(string $dia, string $correo): bool;

/** upsert: estado enviado, enviado_en = now(). */
public function marcarEnviado(string $dia, string $correo): void;

/** Crea la fila si falta (insertOrIgnore, fallido) y si existe la pasa a fallido SÓLO si no está 'enviado'. */
public function marcarFallido(string $dia, string $correo): void;
```
`now()` en todas las marcas de tiempo (los tests viajan en el tiempo con `travelTo`).

### Correo `App\Mail\ReporteDiarioJefatura`
- Sobrescribir `send($mailer)` (misma firma y phpdoc que el padre): toma las direcciones de `$this->to`
  (`array_column($this->to, 'address')`), descarta las que `yaEnviado($this->dia, ...)`; si no queda ninguna,
  `return null` SIN enviar (un trabajo repetido no duplica el correo); si quedan, `$this->to` se reduce a ellas,
  `$enviado = parent::send($mailer)` y luego `marcarEnviado()` por cada una; devuelve `$enviado`.
- `failed()`: además de lo que ya hace, `marcarFallido($this->dia, $direccion)` por cada dirección de `$this->to`.
  El mensaje del log pasa a: `'El reporte diario a la jefatura agotó sus reintentos: queda pendiente para el reintento programado.'`
  con el mismo contexto (`dia`, `motivo`). Nada de la dirección ni de su huella en el log.
- Actualizar el docblock de `failed()` (ya no es cierto que «nada lo relanza solo» ni que el comando a mano reenvíe a
  todos) y el de la clase con una línea sobre el registro de entregas.

### Comando `reportes:diario-jefatura` (EnviarReporteDiarioJefatura)
- Sin `--forzar`: por cada destinatario, `if (! $entregas->reclamar($fecha, $d)) { continue; }` y recién ahí
  `Mail::to($d)->queue(...)`. Con `--forzar`: `$entregas->forzar($fecha, $d)` y se encola a todos (comportamiento
  explícito: «Reenvía aunque ya se haya enviado»).
- Si el encolado lanza: además de `Cache::forget($candado)`, `marcarFallido($fecha, $d)` del destinatario en curso
  (para que el reintento lo tome) y se relanza.
- Mensaje final: `"Reporte del {$fecha} encolado para {$n} destinatarios."` con `$n` = los encolados de verdad; si
  `$n === 0`: `"El reporte del {$fecha} ya les llegó a todos los destinatarios."`.
- Docblock de la clase: sustituir el párrafo del candado/`failed()` para explicar el registro por destinatario y el
  reintento.

### Comando nuevo `reportes:reintentar-diario-jefatura` (ReintentarReporteDiarioJefatura)
- Sin opciones. `$dia = now()->subDay()->format('Y-m-d')` (el mismo día que reporta la corrida de las 07:00 de hoy:
  así, pasada la medianoche, el reporte anterior ya no se reintenta).
- Destinatarios: `array_values(array_unique(app(DestinatariosDelReporteDiario::class)->vigentes()))` (un destinatario
  quitado de la lista no se reintenta). Sin destinatarios: termina bien sin log.
- Por cada uno: `if ($entregas->reclamar($dia, $d, crear: false)) { Mail::to($d)->queue(new ReporteDiarioJefatura($dia)); $n++; }`
  (sólo reintenta filas que ya existen: no inventa el envío del día si la corrida de las 07:00 no ocurrió). Si
  encolar lanza: `marcarFallido($dia, $d)` y se relanza.
- Si `$n > 0`: `Log::info('Reporte diario: reintento encolado.', ['dia' => $dia, 'destinatarios' => $n])`. Consola:
  `"Reintento del reporte del {$dia}: {$n} destinatarios."`. Nunca direcciones.
- Idempotente por construcción: el reclamo pasa la fila a pendiente con `updated_at` = ahora, así que otra corrida
  inmediata no la vuelve a reclamar.

### routes/console.php
Después del bloque de `reportes:diario-jefatura` (línea 434) y ANTES del latido (que debe seguir siendo el último),
con un comentario en español del mismo estilo que explique el porqué:
```php
Schedule::command('reportes:reintentar-diario-jefatura')
    ->cron('30 8-23 * * *')
    ->timezone('America/Santiago')
    ->withoutOverlapping()
    ->monitorName('reintento-reporte-diario-jefatura')
    ->graceTimeInMinutes(30);

Schedule::command('model:prune', ['--model' => EntregaDelReporteDiario::class])
    ->dailyAt('02:20')
    ->withoutOverlapping()
    ->monitorName('purga-entregas-reporte-diario')
    ->graceTimeInMinutes(30);
```
(`use App\Models\EntregaDelReporteDiario;` arriba, junto a los demás `use`.) Si `TareasVigiladasTest`,
`CandadosDelPlanificadorTest` u otro test del planificador exigen algo más a toda tarea nueva (lista de nombres,
gracia, candado), cumplirlo en `routes/console.php` o en la config que pidan, sin relajar esos tests.

### Cambio en tests/Feature/Reportes/ReporteDiarioCandadoYCacheTest.php
Sólo el test de las líneas 61-75: renombrarlo a
`'si el correo falla en el worker tras agotar los reintentos, el candado queda libre y el comando a mano sólo le reenvía al que falló'`
y cambiar `Mail::assertQueued(CorreoReporteDiario::class, 6);` por:
```php
    Mail::assertQueued(CorreoReporteDiario::class, 4);
    expect(Mail::queued(CorreoReporteDiario::class)->filter(fn (CorreoReporteDiario $c): bool => $c->hasTo('jefatura@municipio.test')))
        ->toHaveCount(2);
```
Nada más en ese archivo.

### Test de aceptación (escribir PRIMERO, exacto, y verlo en rojo)
`tests/Feature/Reportes/ReintentoDelReporteDiarioTest.php`:
```php
<?php

declare(strict_types=1);

use App\Mail\ReporteDiarioJefatura as CorreoReporteDiario;
use App\Models\EntregaDelReporteDiario;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Contracts\Mail\Factory as FabricaDeCorreo;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Mail\Events\MessageSent;
use Illuminate\Mail\SendQueuedMailable;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Queue;

uses(RefreshDatabase::class);

/*
 * El reporte diario a la jefatura se entrega por destinatario.
 *
 * Antes, si el correo de UN destinatario agotaba sus intentos en el worker, el
 * día quedaba libre pero nadie lo reenviaba solo, y volver a correr el comando
 * a mano repetía el correo a quienes sí lo habían recibido. Ahora cada entrega
 * queda anotada por día y destinatario (sin la dirección en claro) y un
 * reintento programado cada hora, hasta el fin del día del envío, manda el
 * reporte sólo a los que faltan.
 *
 * Los trabajos se capturan con `Queue::fake()` y se ejecutan a mano como lo
 * haría el worker: `handle()` con el correo real (mailer `array`) para los que
 * llegan y `failed()` para el que agota sus intentos.
 */

const REINTENTO_JEFATURA = 'jefatura@municipio.test';
const REINTENTO_DIRECCION = 'direccion@municipio.test';
const REINTENTO_ALCALDIA = 'alcaldia@municipio.test';

beforeEach(function () {
    $this->seed(TiposIncidenteSeeder::class);
    $this->travelTo(Carbon::parse('2026-11-24 07:00:00'));
    config(['reportes.diario_jefatura.destinatarios' => [REINTENTO_JEFATURA, REINTENTO_DIRECCION, REINTENTO_ALCALDIA]]);

    $this->enviados = [];
    Event::listen(MessageSent::class, function (MessageSent $evento): void {
        foreach ($evento->message->getTo() as $direccion) {
            $this->enviados[] = $direccion->getAddress();
        }
    });
});

/**
 * Los trabajos del reporte que quedaron en la cola falsa, por dirección.
 *
 * @return array<string, SendQueuedMailable>
 */
function reintentoTrabajos(): array
{
    $trabajos = [];

    foreach (Queue::pushed(SendQueuedMailable::class) as $trabajo) {
        if (! $trabajo->mailable instanceof CorreoReporteDiario) {
            continue;
        }

        foreach ($trabajo->mailable->to as $destinatario) {
            $trabajos[$destinatario['address']] = $trabajo;
        }
    }

    return $trabajos;
}

/** @return list<string> */
function reintentoEncolados(): array
{
    $direcciones = array_keys(reintentoTrabajos());
    sort($direcciones);

    return $direcciones;
}

/** Lo que hace el worker cuando el correo sale bien. */
function reintentoEntregar(SendQueuedMailable $trabajo): void
{
    $trabajo->handle(app(FabricaDeCorreo::class));
}

/** Lo que hace el worker cuando el correo agota sus intentos. */
function reintentoFallar(SendQueuedMailable $trabajo): void
{
    $trabajo->failed(new RuntimeException('550 '.REINTENTO_ALCALDIA.' rechazado'));
}

/** La corrida de las 07:00: llega a jefatura y dirección, falla en alcaldía. */
function reintentoCorridaConUnFallo(): void
{
    Queue::fake();
    test()->artisan('reportes:diario-jefatura')->assertSuccessful();

    $trabajos = reintentoTrabajos();
    expect(array_keys($trabajos))->toHaveCount(3);

    reintentoEntregar($trabajos[REINTENTO_JEFATURA]);
    reintentoEntregar($trabajos[REINTENTO_DIRECCION]);
    reintentoFallar($trabajos[REINTENTO_ALCALDIA]);
}

function reintentoA(string $cuando): void
{
    test()->travelTo(Carbon::parse($cuando));
    Queue::fake();
    test()->artisan('reportes:reintentar-diario-jefatura')->assertSuccessful();
}

it('si el correo de un destinatario agota sus intentos, el reintento se lo envía sólo a él', function () {
    reintentoCorridaConUnFallo();

    reintentoA('2026-11-24 08:30:00');

    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA]);

    reintentoEntregar(reintentoTrabajos()[REINTENTO_ALCALDIA]);

    $enviados = $this->enviados;
    sort($enviados);
    expect($enviados)->toBe([REINTENTO_ALCALDIA, REINTENTO_DIRECCION, REINTENTO_JEFATURA]);
});

it('quien ya recibió el reporte no lo recibe de nuevo, ni por el reintento ni al correr el comando a mano', function () {
    reintentoCorridaConUnFallo();

    // El fallo soltó el candado del día: el comando a mano vuelve a correr,
    // pero sólo para el que falta.
    Queue::fake();
    $this->artisan('reportes:diario-jefatura')->assertSuccessful();
    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA]);

    // Media hora después del reenvío a mano: el correo sigue fresco en la cola.
    reintentoA('2026-11-24 07:30:00');
    expect(reintentoEncolados())->toBe([], 'el correo de alcaldía ya está en la cola: el reintento no lo duplica');
});

it('el worker no reenvía a quien ya lo recibió aunque el trabajo llegue repetido', function () {
    reintentoCorridaConUnFallo();

    reintentoEntregar(new SendQueuedMailable((new CorreoReporteDiario('2026-11-23'))->to(REINTENTO_JEFATURA)));

    expect(array_count_values($this->enviados)[REINTENTO_JEFATURA] ?? 0)->toBe(1);
});

it('al día siguiente no se reintenta el reporte anterior', function () {
    reintentoCorridaConUnFallo();

    reintentoA('2026-11-24 23:30:00');
    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA], 'hasta el fin del día del envío sí se reintenta');
    reintentoFallar(reintentoTrabajos()[REINTENTO_ALCALDIA]);

    reintentoA('2026-11-25 00:30:00');
    expect(reintentoEncolados())->toBe([]);

    reintentoA('2026-11-25 08:30:00');
    expect(reintentoEncolados())->toBe([]);

    expect(DB::table('entregas_reporte_diario')->where('dia', '2026-11-23')->where('estado', 'fallido')->count())->toBe(1);
});

it('el reintento es idempotente: dos corridas seguidas encolan un solo correo', function () {
    reintentoCorridaConUnFallo();

    reintentoA('2026-11-24 08:30:00');
    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA]);

    reintentoA('2026-11-24 08:31:00');
    expect(reintentoEncolados())->toBe([]);
});

it('si el reintento vuelve a fallar, se reintenta a la hora siguiente', function () {
    reintentoCorridaConUnFallo();

    reintentoA('2026-11-24 08:30:00');
    reintentoFallar(reintentoTrabajos()[REINTENTO_ALCALDIA]);

    reintentoA('2026-11-24 09:30:00');
    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA]);
});

it('un correo encolado sin noticias por más de una hora se reintenta; uno reciente no', function () {
    Queue::fake();
    $this->artisan('reportes:diario-jefatura')->assertSuccessful();
    $trabajos = reintentoTrabajos();
    reintentoEntregar($trabajos[REINTENTO_JEFATURA]);
    reintentoEntregar($trabajos[REINTENTO_DIRECCION]);
    // El de alcaldía se perdió: el worker nunca lo tomó.

    reintentoA('2026-11-24 07:40:00');
    expect(reintentoEncolados())->toBe([]);

    reintentoA('2026-11-24 08:30:00');
    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA]);
});

it('un destinatario quitado de la lista no se reintenta', function () {
    reintentoCorridaConUnFallo();

    config(['reportes.diario_jefatura.destinatarios' => [REINTENTO_JEFATURA, REINTENTO_DIRECCION]]);

    reintentoA('2026-11-24 08:30:00');
    expect(reintentoEncolados())->toBe([]);
});

it('--forzar reenvía a todos, también a quien ya lo recibió', function () {
    reintentoCorridaConUnFallo();

    Queue::fake();
    $this->artisan('reportes:diario-jefatura', ['--forzar' => true])->assertSuccessful();
    expect(reintentoEncolados())->toBe([REINTENTO_ALCALDIA, REINTENTO_DIRECCION, REINTENTO_JEFATURA]);

    reintentoEntregar(reintentoTrabajos()[REINTENTO_JEFATURA]);
    expect(array_count_values($this->enviados)[REINTENTO_JEFATURA] ?? 0)->toBe(2);
});

it('las entregas quedan anotadas por día y destinatario, sin la dirección en claro', function () {
    reintentoCorridaConUnFallo();

    $filas = DB::table('entregas_reporte_diario')->where('dia', '2026-11-23')->orderBy('estado')->get();

    expect($filas)->toHaveCount(3)
        ->and($filas->pluck('estado')->all())->toBe(['enviado', 'enviado', 'fallido']);

    $todo = (string) json_encode($filas->all(), JSON_UNESCAPED_UNICODE);
    expect($todo)->not->toContain('@')
        ->and($todo)->not->toContain('municipio')
        ->and($todo)->not->toContain('jefatura')
        ->and($todo)->not->toContain('alcaldia');
});

it('ni el envío, ni el fallo, ni el reintento dejan la dirección en los logs', function () {
    $registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $registro) use (&$registros): void {
        $registros[] = $registro->message.' '.json_encode($registro->context, JSON_UNESCAPED_UNICODE);
    });

    reintentoCorridaConUnFallo();
    reintentoA('2026-11-24 08:30:00');
    reintentoEntregar(reintentoTrabajos()[REINTENTO_ALCALDIA]);

    expect($registros)->not->toBeEmpty('el fallo del correo tiene que quedar en el log');

    foreach ($registros as $registro) {
        expect($registro)->not->toContain('@')
            ->and($registro)->not->toContain('municipio.test');
    }
});

it('las entregas de más de 90 días se podan', function () {
    $fila = fn (string $dia, string $huella): array => [
        'dia' => $dia,
        'destinatario_hash' => hash('sha256', $huella),
        'estado' => 'enviado',
        'created_at' => now(),
        'updated_at' => now(),
    ];

    DB::table('entregas_reporte_diario')->insert([
        $fila('2026-08-20', 'vieja'),
        $fila('2026-09-20', 'reciente'),
    ]);

    $this->artisan('model:prune', ['--model' => EntregaDelReporteDiario::class])->assertSuccessful();

    expect(DB::table('entregas_reporte_diario')->pluck('dia')->map(fn ($dia): string => substr((string) $dia, 0, 10))->all())
        ->toBe(['2026-09-20']);
});

it('el schedule reintenta cada hora, de 08:30 a 23:30 hora de Santiago, y poda las entregas', function () {
    $eventos = collect(app(Schedule::class)->events());

    $reintento = $eventos->filter(fn ($evento): bool => str_contains((string) $evento->command, 'reportes:reintentar-diario-jefatura'));

    expect($reintento)->toHaveCount(1)
        ->and($reintento->first()->expression)->toBe('30 8-23 * * *')
        ->and($reintento->first()->timezone)->toBe('America/Santiago');

    $poda = $eventos->filter(fn ($evento): bool => str_contains((string) $evento->command, 'model:prune')
        && str_contains((string) $evento->command, 'EntregaDelReporteDiario'));

    expect($poda)->toHaveCount(1);
});
```
El test se escribe tal cual. Sólo si un detalle del ARNÉS (no del comportamiento) no funciona en este Laravel
(p. ej. cómo se lee `->to` del correo encolado o cómo se invoca `handle()`), se ajusta el mínimo indispensable y se
explica en el mensaje del commit; las aserciones (qué se encola, a quién, cuántas veces, qué queda en la tabla y en el
log) NO se cambian.

### Verificación (cada una con `bash $S/verificar.sh seg-reporte-diario-reintento 1 [--rojo] '<comando>'`)
- ROJO antes del código: `--rojo '$PEST tests/Feature/Reportes/ReintentoDelReporteDiarioTest.php'` → falla.
- `$PEST tests/Feature/Reportes tests/Feature/TareasVigiladasTest.php tests/Feature/CandadosDelPlanificadorTest.php tests/Feature/ReintentosDeLaColaTest.php tests/Feature/DocumentacionAlDiaTest.php`
  → todo verde (incluye los 13 tests nuevos y el test ajustado de ReporteDiarioCandadoYCacheTest).
- PHPStan sobre `app/Models/EntregaDelReporteDiario.php app/Support/Reportes/EntregasDelReporteDiario.php app/Console/Commands/ReintentarReporteDiarioJefatura.php app/Console/Commands/EnviarReporteDiarioJefatura.php app/Mail/ReporteDiarioJefatura.php routes/console.php`
  → `[OK] No errors`.
- Pint `--test` sobre los mismos archivos más la migración y los dos tests → sin diferencias.
Commit: `El reporte diario se anota por destinatario y se reintenta cada hora sólo a los pendientes` (cuerpo con el
porqué: un fallo dejaba al destinatario sin reporte y el reenvío manual duplicaba a los demás).

## Tarea 2: documentación (CHANGELOG, despliegue, SQL de la migración)
- CHANGELOG.md, `## [Sin publicar]`: reescribir la entrada existente «Reporte diario a la jefatura: un correo fallido
  ya no deja el día marcado como enviado» (línea ~235) para que NO diga que el comando reenvía a todos: ahora cada
  entrega se anota por día y destinatario (HMAC de la dirección, nunca en claro), un reintento cada hora de 08:30 a
  23:30 (America/Santiago) manda sólo a los pendientes del día y el día siguiente ya no se reintenta; `--forzar`
  sigue reenviando a todos; las entregas se podan a los 90 días. Terminar con
  `**Al desplegar:** migración aditiva `2026_11_27_201700_crear_entregas_reporte_diario` (`APLICAR_MIGRACIONES=true`)
  y dos programados nuevos.` y `Candado: tests/Feature/Reportes/ReintentoDelReporteDiarioTest.php.` Líneas ≤ 120 col.
- NUEVO `docs/migraciones/2026-11-27-entregas-reporte-diario.sql.txt`, con la forma de
  docs/migraciones/2026-11-25-validacion-de-odometro.sql.txt: propósito, ADITIVA (sólo CREATE TABLE), conteo de control
  (`SELECT COUNT(*) FROM entregas_reporte_diario; -- 0`), ORDEN (esquema ANTES que el código: sin la tabla, el comando
  de las 07:00 y el correo fallan), rollback (`drop table if exists entregas_reporte_diario;` y que se pierde el
  registro de entregas), y el SQL obtenido con `DB::pretend()` en la base efímera (no inventarlo a mano: correr la
  migración en pretend dentro de un test desechable que NO se commitea, o `php artisan migrate --pretend` contra la
  base efímera de seg-test.sh).
- docs/DESPLIEGUE.md: en la lista donde están «Reporte diario» y «Programados nuevos» (líneas ~832-837), añadir
  `reportes:reintentar-diario-jefatura` (08:30 a 23:30 cada hora, America/Santiago) y la poda
  `model:prune` de `EntregaDelReporteDiario` (02:20); y un `### Paso puntual: entregas del reporte diario` corto con
  la migración, que es aditiva y que va ANTES del código, apuntando al .sql.txt.
- Si `DocumentacionAlDiaTest` exige subir el número del README, subirlo al valor que indique (no más).
Verificación: `bash $S/verificar.sh seg-reporte-diario-reintento 2 '$PEST tests/Feature/DocumentacionAlDiaTest.php tests/Feature/Reportes/ReintentoDelReporteDiarioTest.php'` → verde.
Commit: `docs: reintento del reporte diario y su migración`.

## Fuera de alcance
- Cambiar el horario de las 07:00, el contenido del correo o del PDF, la caché de `DatosDelReporte`, el candado del
  día (sigue igual, incluido que `failed()` lo suelte).
- Reintentar días anteriores al de hoy, una opción `--fecha` en el reintento o un panel de entregas.
- Guardar la dirección de correo en claro o cifrada: sólo su HMAC.
- Tocar `DestinatariosDelReporteDiario`, phpunit.xml, composer.json o cualquier otra tarea programada.
- Push, PR, merge, despliegue.

## Corrección v2 (bloqueo 1, resuelto por el arquitecto)
El test «quien ya recibió el reporte no lo recibe de nuevo…» reintentaba a las 08:30 con el reenvío a mano hecho a
las 07:00: 90 minutos, más que `MINUTOS_SIN_NOTICIAS`, contradiciendo al test de la ventana de 60 min. Decisión A del
bloqueo: ese test reintenta a las 07:30 (arriba ya corregido). El contrato de `reclamar()` NO cambia. Se acepta el
ajuste de arnés `reintentoColaNueva()` (`Queue::fake()` + `Mail::forgetMailers()`) descrito en el bloqueo, sin tocar
aserciones. Retomar: aplicar el cambio de hora, verificar Tarea 1, commit, y Tarea 2.

PLAN_LISTO
