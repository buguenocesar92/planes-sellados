# Plan: seg-n-mas-uno — dos consultas repetidas (escalamiento y «Reasignar» del mapa)

Repo `seguridad-graneros` (municipal). Worktree `/home/cesar/ai-worktrees/seg-n-mas-uno`, rama `feature/claude-seg-n-mas-uno-20261127`, desde `origin/develop` b5fd833b.

## Reglas para el constructor (obligatorias)

- TDD: el test va primero y se registra en ROJO antes de tocar `app/`. Los tests de este plan se copian TAL CUAL (ya se corrieron contra el código actual: fallan por el motivo correcto).
- MEMORIA: Pest, PHPStan y Pint SOLO con los comandos de abajo (todos bajo `flock`), y SOLO los archivos de test que nombra el plan. Prohibido correr la suite completa. `seg-test.sh` levanta MariaDB y Redis propios de este worktree: no tocar `phpunit.xml`, ni `sistema_test` de nadie, ni `migrate:fresh` fuera de eso.
  - `PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-n-mas-uno'`
  - `DOCK='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-n-mas-uno:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G'` (PHPStan: `$DOCK ./vendor/bin/phpstan analyse --memory-limit=2G <archivos>`; Pint: `$DOCK ./vendor/bin/pint <archivos>`).
- TODA verificación se registra con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno <N|final> [--rojo] '<comando completo>'` (no con `tee`): la compuerta de entrega lee esas marcas y exige una entrada en verde por cada tarea (1, 2 y 3) y las `final`.
- Los avisos amarillos `file_get_contents(/app/.env)` de Pest son la línea base de este entorno (no hay `.env` en el worktree): no son un fallo y no se «arreglan».
- Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, SIN atribución a IA (ni `Co-Authored-By`). `vendor/` está sin seguimiento y no se commitea.
- Sin `pkill -f`, sin push, sin `gh`, sin `git stash`, sin cambiar de rama. No editar nada bajo `.superpowers/minimax/` salvo `verificacion.txt`, `bloqueo.md` y `reporte.md`.
- Si algo del plan no calza con el código (API distinta, test imposible), detenerse y escribir el motivo exacto en `.superpowers/minimax/seg-n-mas-uno/bloqueo.md`.

## Diagnóstico

1. **Destinatarios del escalamiento, una consulta por incidente.** `app/Console/Commands/EscalarSiNadieAtendio.php:123-131` recorre los candidatos y llama a `escalar()` por cada uno; `escalar()` (`:325-367`) hace en `:348-350` `User::query()->whereHas('roles', fn ($consulta) => $consulta->whereIn('name', $roles))->get()`. `$roles` es el mismo para todos los incidentes de una llamada a `escalarNivel()` (llega por parámetro, `:111`), así que la consulta es idéntica N veces. El comando corre cada 2 minutos. Medido hoy con 5 denuncias vencidas: 5 consultas `select * from \`users\` where exists (...)`.
   - Comportamiento a conservar: con `$roles === []` avisa por consola por cada incidente y no escala (`:334-338`); sin destinatarios avisa por cada incidente y NO deja constancia (`:352-356`); si todos los candidatos ya escalaron (`:119`, `:124`) hoy no se consulta `users` ni una vez.
   - `escalarNivel()` también lo usa `escalarPendientesPorPrioridad()` (`:156-170`): se beneficia sin cambios.
2. **«Reasignar» del mapa busca el mismo incidente varias veces.** `app/Filament/Pages/MapaOperativo.php`: `tienePatrulla()` (`:239-242`, llamada desde `modalHeading` `:171` y `modalSubmitActionLabel` `:174`), `opcionesPara()` (`:255-262`) y `leyendaPara()` (`:265-270`) hacen cada una `Incidente::query()->whereKey($arguments['incidente'] ?? null)->first()`. Filament evalúa esos cierres más de una vez por render. Medido hoy al montar la acción: 9 consultas `select * from \`incidentes\` where \`incidentes\`.\`id\` = ?` para el mismo id.
   - Los tres métodos son `static`: memoizar ahí con una propiedad estática o con `once()` (que en contexto estático guarda por proceso) dejaría el incidente vivo entre peticiones bajo Octane, y el modal mostraría un estado viejo. El recuerdo tiene que vivir en la INSTANCIA del componente, que Livewire crea de nuevo en cada petición; y en una propiedad NO pública, para que no viaje al navegador (mismo motivo que da el docblock `:152-155`).
   - Hallazgo al escribir los tests: `$arguments['incidente']` viene del navegador y hoy puede ser una lista; `whereKey([..])` busca «cualquiera de estos», y **confirmar la acción con una lista de ids reasigna de verdad** el primero (`:201`). Exige el permiso de despacho, así que no es una escalada, pero el id tiene que ser UN entero en los dos caminos.
   - El cierre `action` (`:192-235`) es el camino de ESCRITURA: sigue leyendo el incidente fresco con su propia consulta (no usa el recuerdo), sólo normaliza el id.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos arreglos de causa locales (subir una consulta fuera de un bucle y recordar una lectura dentro de una petición); no hay tres casos ni acoplamiento que justifiquen una abstracción nueva.

## Tarea 1: destinatarios una vez por hecho y nivel

Archivos: `tests/Feature/EscalamientoUnaConsultaDeDestinatariosTest.php` (nuevo), `app/Console/Commands/EscalarSiNadieAtendio.php`.

Test (crear tal cual):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\OrigenIncidente;
use App\Models\Incidente;
use App\Models\User;
use App\Notifications\Avisos\AvisoDelCad;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;

uses(RefreshDatabase::class);

/*
 * A QUIÉN se escala depende del hecho y del nivel, no del incidente.
 *
 * `avisos:escalar` corre cada dos minutos y buscaba a los destinatarios -los
 * usuarios con los roles del escalón- una vez POR INCIDENTE vencido: con cinco
 * denuncias sin confirmar eran cinco consultas idénticas a `users`. Acá queda
 * fijado que es una por hecho y nivel, y que nadie deja de recibir su aviso.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->administrador = User::factory()->create();
    $this->administrador->assignRole(Roles::ADMINISTRADOR);

    // Cinco denuncias vencidas del MISMO hecho y sólo del primer escalón.
    $plazo = (int) config('avisos.escalar.denuncia_minutos');

    $this->denuncias = Incidente::factory()->count(5)->create([
        'origen' => OrigenIncidente::Ciudadano,
        'estado' => EstadoIncidente::SinConfirmar,
        'created_at' => now()->subMinutes($plazo + 1),
    ]);
});

/**
 * Corre `avisos:escalar` y devuelve las consultas que buscaron usuarios.
 *
 * @return list<string>
 */
function consultasDeDestinatariosAlEscalar(): array
{
    DB::flushQueryLog();
    DB::enableQueryLog();

    test()->artisan('avisos:escalar')->assertSuccessful()->run();

    $consultas = collect(DB::getQueryLog())
        ->pluck('query')
        ->filter(fn (string $sql): bool => str_starts_with($sql, 'select * from `users`'))
        ->values()
        ->all();

    DB::disableQueryLog();
    DB::flushQueryLog();

    return $consultas;
}

it('busca a los destinatarios una sola vez para cinco incidentes del mismo hecho y nivel', function () {
    Notification::fake();

    $consultas = consultasDeDestinatariosAlEscalar();

    expect($consultas)->toHaveCount(1);

    // Y se avisa igual: los cinco, a los mismos de siempre.
    Notification::assertSentToTimes($this->supervisor, AvisoDelCad::class, 5);
    Notification::assertSentToTimes($this->administrador, AvisoDelCad::class, 5);
    Notification::assertNotSentTo($this->operador, AvisoDelCad::class);

    foreach ($this->denuncias as $denuncia) {
        Notification::assertSentTo(
            $this->supervisor,
            AvisoDelCad::class,
            fn (AvisoDelCad $aviso): bool => $aviso->incidente->is($denuncia)
                && $aviso->esEscalamiento
                && $aviso->nivelDeEscalamiento === 1,
        );
    }
});

it('no busca destinatarios si todos los vencidos ya escalaron', function () {
    Notification::fake();

    expect(consultasDeDestinatariosAlEscalar())->toHaveCount(1);

    // Segunda corrida, dos minutos después: nada nuevo que escalar.
    expect(consultasDeDestinatariosAlEscalar())->toBe([]);

    Notification::assertSentToTimes($this->supervisor, AvisoDelCad::class, 5);
});

it('sin nadie con el rol del escalón lo dice por cada incidente y no deja constancia', function () {
    Notification::fake();

    // A TODOS, no sólo a los dos de arriba: las fábricas y el sembrador pueden
    // haber dejado a alguien más con el rol.
    User::query()
        ->whereHas('roles', fn ($roles) => $roles->whereIn('name', [Roles::SUPERVISOR, Roles::ADMINISTRADOR]))
        ->get()
        ->each(fn (User $usuario) => $usuario->syncRoles([]));

    DB::flushQueryLog();
    DB::enableQueryLog();

    $comando = $this->artisan('avisos:escalar');

    foreach ($this->denuncias as $denuncia) {
        $comando->expectsOutputToContain("Sin destinatarios a quienes escalar el incidente {$denuncia->folio} (escalón 1).");
    }

    $comando->assertSuccessful()->run();

    $consultas = collect(DB::getQueryLog())
        ->pluck('query')
        ->filter(fn (string $sql): bool => str_starts_with($sql, 'select * from `users`'));

    DB::disableQueryLog();
    DB::flushQueryLog();

    expect($consultas)->toHaveCount(1);

    Notification::assertNothingSent();

    // Sin constancia: cuando aparezca alguien con el rol, la corrida siguiente
    // todavía tiene que poder escalarlos.
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->artisan('avisos:escalar')->assertSuccessful()->run();

    Notification::assertSentToTimes($this->supervisor, AvisoDelCad::class, 5);
});
```

Rojo esperado hoy: los tres fallan con `Failed asserting that actual size 5 matches expected size 1`.

Implementación (contrato):

- Nuevo método privado `destinatarios(array $roles): Collection` (`@param list<string> $roles`, `@return Collection<int, User>`, `Illuminate\Database\Eloquent\Collection`): si `$roles === []` devuelve `new Collection` SIN consultar; si no, la MISMA consulta de hoy (`User::query()->whereHas('roles', fn ($consulta) => $consulta->whereIn('name', $roles))->get()`). El comentario que explica por qué `whereHas` y no `role()` se muda con la consulta.
- `escalarNivel()`: después de calcular `$yaEscalados`, quedarse con los candidatos que NO escalaron; si no queda ninguno, devolver 0 sin consultar `users`; si queda alguno, llamar a `destinatarios($roles)` UNA vez y pasarle el resultado a `escalar()` por cada incidente.
- `escalar()` pasa a `escalar(string $hecho, int $nivel, array $roles, Collection $destinatarios, Incidente $incidente): bool` y deja de consultar. Conserva, con el mismo texto y por cada incidente, el `warn` de «Sin roles configurados…» (`$roles === []`) y el de «Sin destinatarios a quienes escalar…» (`$destinatarios->isEmpty()`), devolviendo `false` sin dejar constancia. La llamada a `ConstanciaDeAviso::avisarUnaVez(...)` queda igual.
- Nada de propiedades de clase ni `static` para recordar destinatarios: es una variable local de `escalarNivel()`. A quién se avisa no cambia.

Verificación:

1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno 1 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-n-mas-uno tests/Feature/EscalamientoUnaConsultaDeDestinatariosTest.php'` (antes de tocar `app/`).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-n-mas-uno tests/Feature/EscalamientoUnaConsultaDeDestinatariosTest.php tests/Feature/EscalamientoSinAtenderTest.php tests/Feature/EscalamientoPorPrioridadTest.php tests/Feature/ConstanciaDeAvisoTest.php tests/Feature/CierreDelPanicoTest.php'` → sin fallos (los avisos amarillos del `.env` son línea base).

Criterios de aceptación: los 3 tests nuevos en verde; los 4 archivos existentes siguen en verde sin editarlos; ninguna consulta a `users` dentro del bucle por incidente.

Commit: `Busca a los destinatarios del escalamiento una vez por hecho y nivel, no por incidente`.

## Tarea 2: «Reasignar» busca el incidente una vez por petición

Archivos: `tests/Feature/ReasignarBuscaElIncidenteUnaVezTest.php` (nuevo), `app/Filament/Pages/MapaOperativo.php`.

Test (crear tal cual):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Filament\Pages\MapaOperativo;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Despacho\Despachador;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Laravel\Pennant\Feature;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * Abrir «Reasignar» desde el globo del mapa buscaba el MISMO incidente por id
 * una vez por cada cierre del modal -título, botón, opciones, leyenda-. Acá
 * queda fijado que es una sola búsqueda por petición, y que lo recordado NO
 * sobrevive a la petición: el modal tiene que ver el estado de ahora.
 */
beforeEach(function () {
    Feature::activate('mapas-del-panel');

    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir(
        [[$patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    );
});

/**
 * Las consultas que buscaron ese incidente por su id.
 *
 * @return list<string>
 */
function busquedasDelIncidentePorId(Incidente $incidente): array
{
    return collect(DB::getQueryLog())
        ->filter(fn (array $consulta): bool => str_starts_with($consulta['query'], 'select * from `incidentes` where `incidentes`.`id` = ?')
            && ($consulta['bindings'][0] ?? null) === $incidente->id)
        ->pluck('query')
        ->values()
        ->all();
}

it('busca el incidente una sola vez al abrir «Reasignar»', function () {
    $incidente = Incidente::factory()->create();
    app(Despachador::class)->asignar($incidente, $this->turno, $this->operador);

    $mapa = Livewire::actingAs($this->operador)->test(MapaOperativo::class);

    DB::flushQueryLog();
    DB::enableQueryLog();

    $mapa->mountAction('reasignar', ['incidente' => $incidente->id])
        ->assertActionMounted('reasignar');

    $busquedas = busquedasDelIncidentePorId($incidente);

    DB::disableQueryLog();
    DB::flushQueryLog();

    expect($busquedas)->toHaveCount(1);

    // Y el modal sigue diciendo lo mismo.
    $accion = $mapa->instance()->getMountedAction();

    expect($accion?->getModalHeading())->toBe('Reasignar patrulla')
        ->and($accion?->getModalSubmitActionLabel())->toBe('Reasignar');
});

it('lo recordado no sobrevive a la petición: el modal ve el estado de ahora', function () {
    $incidente = Incidente::factory()->create();

    $mapa = Livewire::actingAs($this->operador)->test(MapaOperativo::class);

    $mapa->mountAction('reasignar', ['incidente' => $incidente->id]);

    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Asignar patrulla');

    $mapa->unmountAction();

    // Otra operadora lo despacha mientras tanto.
    app(Despachador::class)->asignar($incidente->fresh(), $this->turno, $this->operador);

    $mapa->mountAction('reasignar', ['incidente' => $incidente->id]);

    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Reasignar patrulla');
});

it('no confunde un incidente con otro en la misma página', function () {
    $conPatrulla = Incidente::factory()->create();
    app(Despachador::class)->asignar($conPatrulla, $this->turno, $this->operador);

    $sinPatrulla = Incidente::factory()->create();

    $mapa = Livewire::actingAs($this->operador)->test(MapaOperativo::class);

    $mapa->mountAction('reasignar', ['incidente' => $conPatrulla->id]);
    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Reasignar patrulla');

    $mapa->unmountAction();

    $mapa->mountAction('reasignar', ['incidente' => $sinPatrulla->id]);
    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Asignar patrulla');
});

it('un incidente que no existe abre el modal vacío, sin romperse', function () {
    $mapa = Livewire::actingAs($this->operador)->test(MapaOperativo::class);

    $mapa->mountAction('reasignar', ['incidente' => 999_999]);

    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Asignar patrulla');
});

/*
 * El argumento llega del navegador: es UN id entero o no es nada. Una lista de
 * ids hacía que `whereKey()` buscara «cualquiera de estos» y el modal se abría
 * sobre el primero que apareciera.
 */
it('un argumento que no es un id entero no elige ningún incidente', function (mixed $argumento) {
    $incidente = Incidente::factory()->create();
    app(Despachador::class)->asignar($incidente, $this->turno, $this->operador);

    $mapa = Livewire::actingAs($this->operador)->test(MapaOperativo::class);

    $mapa->mountAction('reasignar', ['incidente' => is_callable($argumento) ? $argumento($incidente) : $argumento]);

    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Asignar patrulla');
})->with([
    'una lista de ids' => [fn () => fn (Incidente $incidente): array => [$incidente->id]],
    'un texto' => ['abc'],
    'nada' => [null],
]);

it('acepta el id como texto numérico, que es como puede llegar del navegador', function () {
    $incidente = Incidente::factory()->create();
    app(Despachador::class)->asignar($incidente, $this->turno, $this->operador);

    $mapa = Livewire::actingAs($this->operador)->test(MapaOperativo::class);

    $mapa->mountAction('reasignar', ['incidente' => (string) $incidente->id]);

    expect($mapa->instance()->getMountedAction()?->getModalHeading())->toBe('Reasignar patrulla');
});

it('confirmar con una lista de ids tampoco reasigna nada', function () {
    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);

    $otroTurno = Turno::abrir(
        [[$patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    );

    $incidente = Incidente::factory()->create();
    app(Despachador::class)->asignar($incidente, $this->turno, $this->operador);

    Livewire::actingAs($this->operador)
        ->test(MapaOperativo::class)
        ->callAction('reasignar', data: ['turno_id' => $otroTurno->id], arguments: ['incidente' => [$incidente->id]]);

    expect($incidente->fresh()->turno_id)->toBe($this->turno->id);
});
```

Rojo esperado hoy: fallan 3 — «busca el incidente una sola vez» (9 en vez de 1), el caso «una lista de ids» del dataset (dice `Reasignar patrulla`) y «confirmar con una lista de ids tampoco reasigna nada». Los demás ya pasan y son candados: tienen que SEGUIR pasando (en particular «lo recordado no sobrevive a la petición», que es el que detecta un recuerdo estático).

Implementación (contrato):

- `private static function idDelGlobo(array $arguments): ?int` (`@param array<string, mixed> $arguments`): toma `$arguments['incidente'] ?? null`; devuelve el entero si es `int`, o `(int)` si es un `string` que cumple `ctype_digit`; en cualquier otro caso (lista, texto, null, negativo como texto) `null`. Función pura, sin estado.
- Propiedad NO pública de instancia en `MapaOperativo`: `/** @var array<int, Incidente|null> */ private array $incidentesDelGlobo = [];` con un docblock que diga por qué es de instancia y no `static` ni `once()` (Octane: la instancia muere con la petición; una estática no) y por qué no es pública (no viaja al navegador).
- `private function incidenteDelGlobo(array $arguments): ?Incidente`: con `idDelGlobo()`; `null` si el id es `null` (sin consultar); si no, busca con `Incidente::query()->whereKey($id)->first()` SÓLO la primera vez por id (usar `array_key_exists`, para recordar también el «no existe») y devuelve lo recordado.
- `tienePatrulla()`, `opcionesPara()` y `leyendaPara()` dejan de ser `static` y de consultar: usan `$this->incidenteDelGlobo($arguments)`. Los cierres de `reasignarAction()` (`modalHeading`, `modalSubmitActionLabel`, `options`, `helperText`) pasan de `self::…` a `$this->…`; mismos textos y mismo resultado. `puedeDespachar()` no se toca.
- Cierre `action`: SIGUE con su propia lectura fresca, ahora `Incidente::query()->whereKey(self::idDelGlobo($arguments))->first()` (NO usa `incidenteDelGlobo()`: es la escritura y no debe heredar un modelo con relaciones ya cargadas). El resto del cierre queda igual.
- Nada más del archivo cambia.

Verificación:

1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno 2 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-n-mas-uno tests/Feature/ReasignarBuscaElIncidenteUnaVezTest.php'` (antes de tocar `app/`).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno 2 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-n-mas-uno tests/Feature/ReasignarBuscaElIncidenteUnaVezTest.php tests/Feature/ReasignarIncidenteTest.php tests/Feature/MapaOperativoTest.php tests/Feature/MapasDelPanelTest.php tests/Feature/ModalesSinBurbujaNativaTest.php'` → sin fallos.

Criterios de aceptación: los tests nuevos en verde; los 4 archivos existentes siguen en verde sin editarlos; en `MapaOperativo.php` no queda ninguna propiedad `static` nueva ni `once(`; `grep -n "Incidente::query()->whereKey" app/Filament/Pages/MapaOperativo.php` da exactamente 2 líneas (el recuerdo y el cierre `action`).

Commit: `El modal «Reasignar» del mapa busca el incidente una vez por petición y sólo acepta un id entero`.

## Tarea 3: CHANGELOG, documentación al día, estáticos y escáneres

Archivos: `CHANGELOG.md`; y SÓLO si `DocumentacionAlDiaTest` lo exige, `README.md` (el test «el README no declara una cantidad de pruebas ya vencida» puede pedir actualizar el número tras sumar tests: hacer exactamente lo que su mensaje diga, nada más).

- `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado` (la primera, la de «Sin publicar»): una entrada en lenguaje de usuario, con el formato de las vecinas, que diga: (a) el escalamiento de avisos busca a quién avisar una vez por hecho y escalón y no una por incidente (corre cada dos minutos; avisa a los mismos); (b) abrir «Reasignar patrulla» desde el mapa consulta el incidente una vez en lugar de nueve; (c) esa acción sólo acepta un incidente por vez: una petición armada a mano con una lista de incidentes ya no reasigna ninguno. Cerrar con `**Al desplegar:** nada.`

Verificación (todas registradas):

1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno 3 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-n-mas-uno tests/Feature/DocumentacionAlDiaTest.php'` → sin fallos.
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno final 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-n-mas-uno:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G app/Console/Commands/EscalarSiNadieAtendio.php app/Filament/Pages/MapaOperativo.php'` → `[OK] No errors`.
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno final 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-n-mas-uno:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/pint --test app/Console/Commands/EscalarSiNadieAtendio.php app/Filament/Pages/MapaOperativo.php tests/Feature/EscalamientoUnaConsultaDeDestinatariosTest.php tests/Feature/ReasignarBuscaElIncidenteUnaVezTest.php'` → sin diferencias (si las hay: correr sin `--test`, commitear y repetir).
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno final 'red-team-fuzzer .'` y `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-n-mas-uno final 'universal-pattern-detector --with-semgrep .'` → salida 0. Un hallazgo alto sobre lo que tocó este plan se corrige; uno ajeno al diff se anota en `reporte.md` sin tocar ese código.
5. `git status --short` sin cambios pendientes (salvo `vendor/` sin seguimiento, que ya estaba).

Commit: `Anota en el CHANGELOG las dos consultas repetidas que se quitaron`.

## Fuera de alcance

Cualquier otro N+1 del repo; cambiar a quién se escala, los plazos o los textos de los avisos; `Despachador`, `OpcionesDeDespacho`, vistas Blade y `resources/js`; cachear destinatarios entre corridas (Redis/caché); migraciones, rutas, permisos; `phpunit.xml`; la suite completa; push, PR o `gh`.

PLAN_LISTO
