# Operación de turnos — plan de implementación (Bloque 1)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que la Dirección de Seguridad Pública pueda mostrar todo lo que hace —turnos con dotación y horario, rondas, kilometraje de nueve vehículos, combustible e inventario— separando por fin la unidad que patrulla del vehículo con el que patrulla.

**Architecture:** `Turno` pasa a ser el centro del modelo: es el equipo que se arma al abrir y se deshace al cerrar. `Vehiculo` queda como el fierro (posición, odómetro, combustible) y `TurnoVehiculo` como el tramo que los une, lo que permite cambiar de móvil sin cerrar el turno. El despacho, el mapa, la PWA y los eventos pasan a apuntar a turnos.

**Tech Stack:** Laravel 13, Filament 5, Livewire 4, Reverb, Sanctum, PHP 8.5, MariaDB, Octane/FrankenPHP, Pest 4, Playwright.

**Spec:** `docs/superpowers/specs/2026-07-30-operacion-turnos-design.md`

## Global Constraints

- `declare(strict_types=1)` en **todo** archivo PHP nuevo.
- Modelos en español singular; enums en `App\Enums` con caso TitleCase, backing string en minúscula, y método `label(): string`.
- Roles siempre vía constantes de `App\Support\Roles`.
- Migraciones y tests con nombre descriptivo **en español**.
- Todo Resource de Filament necesita **policy**; toda Page, `HasPageShield`; todo Widget, `HasWidgetShield`.
- PHPStan **nivel 8 sin baseline**. Prohibido introducir baseline o `@phpstan-ignore` para tapar errores.
- Commits en español describiendo el *porqué*. **Nunca** `Co-Authored-By`.
- Ningún dato personal en claro: cast `EncryptedSeguro`. Ninguna IP cruda: siempre `ip_hash`.
- Cualquier dato de usuario que llegue al DOM va por `textContent` o Blade escapado, **nunca** por interpolación en HTML (ver el XSS del mapa, commit `565cd74`).
- Todo middleware propio que deba correr sobre acciones del panel necesita `Livewire::addPersistentMiddleware`.

## Comandos de referencia

```bash
make test                # suite (concurrencia corre aparte, después)
make test-concurrencia   # los que lanzan procesos reales
make stan                # PHPStan nivel 8
make pint                # formato
make fresh               # recrea la BD y siembra
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --filter=NombreDelTest
```

`composer` se corre **en el host** (el contenedor no trae `git` y los paquetes compartidos van por VCS), y después se regenera el autoload adentro con `docker compose exec app composer dump-autoload -o`.

## Estado de partida

- 231 tests, PHPStan limpio, E2E 5/5.
- **45 archivos** mencionan `Patrulla`. Por eso el renombrado va **por capas**, no de golpe: cada tarea deja la suite verde antes de la siguiente.

## Estrategia del renombrado

El riesgo de este bloque no es escribir las tablas nuevas: es mover 45 archivos sin romper lo que funciona. Se hace en tres pasos, y **en este orden**:

1. `Vehiculo` nace **junto** a `Patrulla`, sin borrarla (Tareas 1-2).
2. Los consumidores migran de a uno, con la suite verde entre cada uno (Tareas 5-8).
3. `Patrulla` se elimina recién cuando nadie la usa (Tarea 8).

Nunca hay un momento en que el sistema esté a medio migrar y sin tests que lo cubran.

---

## Tarea 1: Vehículos

**Files:**
- Create: migración `crear_vehiculos`, `app/Models/Vehiculo.php`, `app/Enums/TipoVehiculo.php`, `database/factories/VehiculoFactory.php`
- Create: `tests/Feature/VehiculoTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: `Vehiculo` con `$fillable = ['codigo','nombre','tipo','patente','ultima_lat','ultima_lng','ultima_actualizacion','activo']`, cast `tipo => TipoVehiculo::class`, scopes `activos()` y `conPosicion()`, y `TipoVehiculo::llevaOdometro(): bool`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/VehiculoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\TipoVehiculo;
use App\Models\Vehiculo;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('exige código único', function () {
    Vehiculo::factory()->create(['codigo' => 'V-01']);

    expect(fn () => Vehiculo::factory()->create(['codigo' => 'V-01']))
        ->toThrow(Illuminate\Database\QueryException::class);
});

/*
 * Solo los motorizados llevan odómetro. Estimar kilómetros a ojo en una
 * bicicleta ensuciaría los promedios que la Dirección necesita reportar.
 */
it('sabe qué tipos llevan odómetro', function () {
    expect(TipoVehiculo::Auto->llevaOdometro())->toBeTrue()
        ->and(TipoVehiculo::Moto->llevaOdometro())->toBeTrue()
        ->and(TipoVehiculo::Bicicleta->llevaOdometro())->toBeFalse();
});

it('el scope conPosicion excluye los que nunca reportaron', function () {
    Vehiculo::factory()->create(['ultima_lat' => -34.0672, 'ultima_lng' => -70.7271]);
    Vehiculo::factory()->create(['ultima_lat' => null, 'ultima_lng' => null]);

    expect(Vehiculo::conPosicion()->count())->toBe(1);
});

it('el scope activos excluye los dados de baja', function () {
    Vehiculo::factory()->create(['activo' => true]);
    Vehiculo::factory()->create(['activo' => false]);

    expect(Vehiculo::activos()->count())->toBe(1);
});

it('cada tipo tiene etiqueta legible', function () {
    foreach (TipoVehiculo::cases() as $tipo) {
        expect($tipo->label())->not->toBeEmpty();
    }
});
```

- [ ] **Step 2: Correr el test** — `pest --filter=VehiculoTest` → FAIL (`Class "App\Enums\TipoVehiculo" not found`).

- [ ] **Step 3: Crear el enum**

`app/Enums/TipoVehiculo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

/**
 * Con qué patrulla la unidad.
 *
 * `llevaOdometro()` es la única fuente de verdad de qué vehículos registran
 * kilometraje: una bicicleta reporta turno y ronda, pero no kilómetros.
 */
enum TipoVehiculo: string
{
    case Auto = 'auto';
    case Moto = 'moto';
    case Bicicleta = 'bicicleta';

    public function label(): string
    {
        return match ($this) {
            self::Auto => 'Automóvil',
            self::Moto => 'Motocicleta',
            self::Bicicleta => 'Bicicleta',
        };
    }

    public function llevaOdometro(): bool
    {
        return $this !== self::Bicicleta;
    }
}
```

- [ ] **Step 4: Migración**

```bash
docker compose exec app php artisan make:migration crear_vehiculos --no-interaction
```

```php
Schema::create('vehiculos', function (Blueprint $tabla) {
    $tabla->id();
    $tabla->string('codigo', 20)->unique();
    $tabla->string('nombre', 120);
    $tabla->string('tipo', 20);
    $tabla->string('patente', 12)->nullable();
    $tabla->decimal('ultima_lat', 10, 7)->nullable();
    $tabla->decimal('ultima_lng', 10, 7)->nullable();
    $tabla->timestamp('ultima_actualizacion')->nullable();
    $tabla->boolean('activo')->default(true);
    $tabla->timestamps();

    $tabla->index(['activo', 'tipo']);
});
```

- [ ] **Step 5: Modelo y factory**

`Vehiculo` con casts `tipo => TipoVehiculo::class`, `activo => 'boolean'`, `ultima_actualizacion => 'datetime'`, `ultima_lat`/`ultima_lng` a `float`, y `@property` para todos ellos (Larastan no infiere los casts declarados en `casts()` fuera del modelo — ver la deuda que pagó el commit `e59dd93`).

Scopes:

```php
    /** @param Builder<self> $consulta */
    public function scopeActivos(Builder $consulta): void
    {
        $consulta->where('activo', true);
    }

    /** @param Builder<self> $consulta */
    public function scopeConPosicion(Builder $consulta): void
    {
        $consulta->whereNotNull('ultima_lat')->whereNotNull('ultima_lng');
    }
```

`VehiculoFactory` genera coordenadas dentro del bbox de Graneros (lat `-34.10` a `-34.02`, lng `-70.78` a `-70.68`) y `codigo` con `fake()->unique()`.

- [ ] **Step 6: Correr** — `make fresh && pest --filter=VehiculoTest` → PASS los cinco. Después `make stan`.

- [ ] **Step 7: Commit**

```bash
git add database/migrations app/Enums/TipoVehiculo.php app/Models/Vehiculo.php \
        database/factories/VehiculoFactory.php tests/Feature/VehiculoTest.php
git commit -m "feat(flota): vehículos separados de la unidad que patrulla

Nace junto a Patrulla, sin reemplazarla todavía: 45 archivos la mencionan y
migrarlos de golpe sería irrevisable. Los consumidores pasan de a uno en las
tareas siguientes, con la suite verde entre cada uno.

Solo los motorizados llevan odómetro: estimar kilómetros a ojo en bicicleta
ensuciaría los promedios que la Dirección necesita reportar."
```

---

## Tarea 2: Turnos y ocupantes

**Files:**
- Create: migraciones `crear_turnos` y `crear_turno_ocupantes`, `app/Models/Turno.php`, `app/Models/TurnoOcupante.php`, `app/Enums/EstadoTurno.php`, `app/Enums/RolOcupante.php`, factories
- Create: `tests/Feature/TurnoTest.php`

**Interfaces:**
- Consumes: `Vehiculo` (Tarea 1).
- Produces: `Turno::abrir(array $ocupantes, Vehiculo $vehiculo, User $abiertoPor, bool $esMixto = false, ?string $unidadPolicial = null): self`, `Turno::cerrar(User $cerradoPor, ?int $odometroFinal = null): void`, `Turno::conductor(): ?User`, `Turno::vehiculoActual(): ?Vehiculo`, scope `abiertos()`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/TurnoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoTurno;
use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->conductor = User::factory()->create();
    $this->conductor->assignRole(Roles::PATRULLERO);

    $this->acompanante = User::factory()->create();
    $this->acompanante->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create();
});

it('la central abre un turno con su dotación y vehículo', function () {
    $turno = Turno::abrir(
        [[$this->conductor, RolOcupante::Conductor], [$this->acompanante, RolOcupante::Acompanante]],
        $this->vehiculo,
        $this->operador,
    );

    expect($turno->estado)->toBe(EstadoTurno::Abierto)
        ->and($turno->ocupantes()->count())->toBe(2)
        ->and($turno->conductor()?->id)->toBe($this->conductor->id)
        ->and($turno->vehiculoActual()?->id)->toBe($this->vehiculo->id)
        ->and($turno->abierto_por_user_id)->toBe($this->operador->id);
});

it('registra si el patrullaje es mixto y con qué unidad policial', function () {
    $turno = Turno::abrir(
        [[$this->conductor, RolOcupante::Conductor]],
        $this->vehiculo,
        $this->operador,
        esMixto: true,
        unidadPolicial: '2ª Comisaría de Graneros',
    );

    expect($turno->es_mixto)->toBeTrue()
        ->and($turno->unidad_policial)->toBe('2ª Comisaría de Graneros');
});

it('cerrar el turno sella la hora y quién lo cerró', function () {
    $turno = Turno::abrir([[$this->conductor, RolOcupante::Conductor]], $this->vehiculo, $this->operador);

    $turno->cerrar($this->operador, odometroFinal: 15_200);

    expect($turno->fresh()->estado)->toBe(EstadoTurno::Cerrado)
        ->and($turno->fresh()->finalizado_en)->not->toBeNull()
        ->and($turno->fresh()->cerrado_por_user_id)->toBe($this->operador->id);
});

/*
 * Una persona no puede estar en dos turnos a la vez: si eso pasa, el histórico
 * de quién atendió qué deja de significar algo y el reporte de horas miente.
 */
it('una persona no puede tener dos turnos abiertos', function () {
    Turno::abrir([[$this->conductor, RolOcupante::Conductor]], $this->vehiculo, $this->operador);

    expect(fn () => Turno::abrir(
        [[$this->conductor, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    ))->toThrow(App\Exceptions\TurnoInvalido::class);
});

it('el scope abiertos excluye los cerrados', function () {
    $abierto = Turno::abrir([[$this->conductor, RolOcupante::Conductor]], $this->vehiculo, $this->operador);

    $otro = Turno::abrir(
        [[$this->acompanante, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    );
    $otro->cerrar($this->operador);

    expect(Turno::abiertos()->pluck('id')->all())->toBe([$abierto->id]);
});
```

- [ ] **Step 2: Correr** — `pest --filter=TurnoTest` → FAIL.

- [ ] **Step 3: Enums**

`EstadoTurno`: `Abierto='abierto'`, `Cerrado='cerrado'`, `CerradoAutomaticamente='cerrado_automaticamente'`, con `label()` (`Abierto`, `Cerrado`, `Cerrado automáticamente`), `color()` (`success`, `gray`, `warning`) y `estaAbierto(): bool`.

`RolOcupante`: `Conductor='conductor'`, `Acompanante='acompanante'`, con `label()`.

- [ ] **Step 4: Migraciones**

`crear_turnos`:

```php
Schema::create('turnos', function (Blueprint $tabla) {
    $tabla->id();
    $tabla->timestamp('iniciado_en');
    $tabla->timestamp('finalizado_en')->nullable();
    $tabla->string('estado', 30)->default('abierto');
    $tabla->boolean('es_mixto')->default(false);
    $tabla->string('unidad_policial', 120)->nullable();
    $tabla->foreignId('abierto_por_user_id')->nullable()->constrained('users')->nullOnDelete();
    $tabla->foreignId('cerrado_por_user_id')->nullable()->constrained('users')->nullOnDelete();
    $tabla->text('observaciones')->nullable();
    $tabla->timestamps();

    $tabla->index(['estado', 'iniciado_en']);
});
```

`crear_turno_ocupantes`, con el mismo patrón de columna generada que ya protege `patrulla_turnos` (ver `agregar_indice_turno_vigente_unico_a_patrulla_turnos`):

```php
Schema::create('turno_ocupantes', function (Blueprint $tabla) {
    $tabla->id();
    $tabla->foreignId('turno_id')->constrained('turnos')->cascadeOnDelete();
    $tabla->foreignId('user_id')->constrained('users')->cascadeOnDelete();
    $tabla->string('rol', 20);
    $tabla->timestamps();

    $tabla->unique(['turno_id', 'user_id']);
    $tabla->index('user_id');
});
```

Y una migración aparte, `agregar_indice_turno_abierto_unico`, que impide dos turnos abiertos por persona **a nivel de base**:

```php
// MariaDB no tiene índices únicos parciales, pero no cuenta los NULL para la
// unicidad: una columna generada que vale `user_id` solo mientras el turno está
// abierto bloquea exactamente el caso inválido, sin tocar el histórico.
DB::statement("
    ALTER TABLE turno_ocupantes
    ADD COLUMN user_id_en_turno_abierto BIGINT UNSIGNED
        GENERATED ALWAYS AS (
            IF((SELECT estado FROM turnos WHERE turnos.id = turno_id) = 'abierto', user_id, NULL)
        ) STORED,
    ADD UNIQUE INDEX turno_ocupantes_usuario_abierto_unique (user_id_en_turno_abierto)
");
```

**Si MariaDB rechaza la subconsulta en la columna generada** (no todas las versiones la permiten), la alternativa es guardar `turno_abierto` como columna booleana propia de `turno_ocupantes`, sincronizada al abrir y cerrar, y generar sobre ella. Documentar cuál se usó y por qué.

- [ ] **Step 5: Modelos**

`Turno` con `abrir()` dentro de `DB::transaction`, validando **antes** que ninguno de los ocupantes tenga turno abierto y lanzando `App\Exceptions\TurnoInvalido` si lo tiene. `cerrar()` sella `finalizado_en`, `estado` y `cerrado_por_user_id`, y cierra el tramo de vehículo vigente (Tarea 3).

Crear también `app/Exceptions/TurnoInvalido.php` extendiendo `DomainException`, con constructores estáticos `personaYaEnTurno(User $usuario)` y `turnoYaCerrado(Turno $turno)`.

- [ ] **Step 6: Correr** — `make fresh && pest --filter=TurnoTest` → PASS los cinco. Verificar el candado de la base: intentar insertar a mano un segundo `turno_ocupantes` para una persona con turno abierto y confirmar que la base lo rechaza. **Un candado que no se probó fallando no es un candado.**

- [ ] **Step 7: `make stan` y commit**

```bash
git add database/migrations app/Enums/EstadoTurno.php app/Enums/RolOcupante.php \
        app/Models/Turno.php app/Models/TurnoOcupante.php app/Exceptions/TurnoInvalido.php \
        database/factories tests/Feature/TurnoTest.php
git commit -m "feat(turnos): el turno es la unidad que patrulla

La unidad no es un puesto fijo ni un vehículo: es el equipo que se arma al abrir
el turno y se deshace al cerrarlo. Eso permite dos personas por móvil y cambiar
de vehículo sin cerrar el turno.

El invariante «una persona, un turno abierto» se protege en la BASE con columna
generada más índice único, no solo en el método: cualquier código que inserte por
otra vía dejaría el reporte de horas mintiendo."
```

---

## Tarea 3: Tramos de vehículo y kilometraje

**Files:**
- Create: migración `crear_turno_vehiculos`, `app/Models/TurnoVehiculo.php`, factory
- Modify: `app/Models/Turno.php` (métodos `cambiarVehiculo`, `kilometrosRecorridos`)
- Create: `tests/Feature/KilometrajeTest.php`

**Interfaces:**
- Consumes: `Turno`, `Vehiculo`.
- Produces: `Turno::cambiarVehiculo(Vehiculo $nuevo, ?int $odometroCierre, ?int $odometroApertura): TurnoVehiculo`, `Turno::kilometrosRecorridos(): ?int`, `Turno::tramoVigente(): ?TurnoVehiculo`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/KilometrajeTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->conductor = User::factory()->create();
    $this->conductor->assignRole(Roles::PATRULLERO);
});

/** Abre un turno con el vehículo dado y odómetro inicial. */
function turnoCon(Vehiculo $vehiculo, User $conductor, User $operador, ?int $odometro = null): Turno
{
    $turno = Turno::abrir([[$conductor, RolOcupante::Conductor]], $vehiculo, $operador);

    if ($odometro !== null) {
        $turno->tramoVigente()?->update(['odometro_inicial' => $odometro]);
    }

    return $turno->fresh();
}

it('el kilometraje sale de la suma de los tramos, no de un campo suelto', function () {
    $auto = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]);

    $turno = turnoCon($auto, $this->conductor, $this->operador, odometro: 10_000);
    $turno->cerrar($this->operador, odometroFinal: 10_045);

    expect($turno->fresh()->kilometrosRecorridos())->toBe(45);
});

/*
 * El caso que obliga a separar el kilometraje del turno: la misma dotación
 * cambia de móvil a mitad de jornada.
 */
it('suma los tramos cuando se cambia de vehículo dentro del turno', function () {
    $primero = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]);
    $segundo = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]);

    $turno = turnoCon($primero, $this->conductor, $this->operador, odometro: 10_000);

    // Se cierra el primer tramo en 10.030 y se abre el segundo en 20.000.
    $turno->cambiarVehiculo($segundo, odometroCierre: 10_030, odometroApertura: 20_000);

    $turno->cerrar($this->operador, odometroFinal: 20_015);

    expect($turno->fresh()->kilometrosRecorridos())->toBe(45)
        ->and($turno->fresh()->tramos()->count())->toBe(2);
});

it('cambiar de vehículo cierra el tramo anterior', function () {
    $primero = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]);

    $turno = turnoCon($primero, $this->conductor, $this->operador, odometro: 500);
    $tramoViejo = $turno->tramoVigente();

    $turno->cambiarVehiculo(Vehiculo::factory()->create(), odometroCierre: 520, odometroApertura: 0);

    expect($tramoViejo?->fresh()->hasta)->not->toBeNull()
        ->and($turno->fresh()->tramoVigente()?->id)->not->toBe($tramoViejo?->id);
});

/*
 * En bicicleta no hay odómetro: se registra el turno y la ronda, sin kilómetros.
 * Devolver 0 sería afirmar que no se movió; null dice «no se mide».
 */
it('una bicicleta no reporta kilómetros', function () {
    $bici = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Bicicleta]);

    $turno = turnoCon($bici, $this->conductor, $this->operador);
    $turno->cerrar($this->operador);

    expect($turno->fresh()->kilometrosRecorridos())->toBeNull();
});

it('un turno sin odómetro final no inventa kilometraje', function () {
    $auto = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]);

    $turno = turnoCon($auto, $this->conductor, $this->operador, odometro: 10_000);
    $turno->cerrar($this->operador);

    expect($turno->fresh()->kilometrosRecorridos())->toBeNull();
});
```

- [ ] **Step 2: Correr** — `pest --filter=KilometrajeTest` → FAIL.

- [ ] **Step 3: Migración `crear_turno_vehiculos`**

```php
Schema::create('turno_vehiculos', function (Blueprint $tabla) {
    $tabla->id();
    $tabla->foreignId('turno_id')->constrained('turnos')->cascadeOnDelete();
    $tabla->foreignId('vehiculo_id')->constrained('vehiculos')->restrictOnDelete();
    $tabla->timestamp('desde');
    $tabla->timestamp('hasta')->nullable();
    $tabla->unsignedInteger('odometro_inicial')->nullable();
    $tabla->unsignedInteger('odometro_final')->nullable();
    $tabla->timestamps();

    $tabla->index(['turno_id', 'hasta']);
    $tabla->index('vehiculo_id');
});
```

- [ ] **Step 4: Modelo y métodos**

`Turno::kilometrosRecorridos()` suma `odometro_final - odometro_inicial` de los tramos **que tengan ambos valores**, y devuelve `null` si ninguno los tiene. No devuelve `0`: cero significa «no se movió», `null` significa «no se mide» —una bicicleta— o «falta el dato» —un turno cerrado automáticamente—. Confundirlos arruinaría los promedios.

`Turno::cambiarVehiculo()` va en `DB::transaction`: cierra el tramo vigente con su odómetro y abre el nuevo.

`Turno::abrir()` (Tarea 2) crea el primer tramo. `Turno::cerrar()` sella el odómetro final del tramo vigente.

- [ ] **Step 5: Correr** — `pest --filter=KilometrajeTest` → PASS los cinco. `make stan`.

- [ ] **Step 6: Commit**

```bash
git add database/migrations app/Models/TurnoVehiculo.php app/Models/Turno.php \
        database/factories tests/Feature/KilometrajeTest.php
git commit -m "feat(flota): kilometraje por tramos, con cambio de vehículo intra-turno

El kilometraje es la suma de los tramos y no un campo del turno: un dato
calculado no puede contradecir a las partes que lo componen, y la misma dotación
puede cambiar de móvil a mitad de jornada.

kilometrosRecorridos() devuelve null y no 0 cuando no hay odómetro. Cero
significaría que el móvil no se movió; null dice que no se mide (bicicleta) o que
falta el dato (turno cerrado automáticamente)."
```

---

## Tarea 4: Rondas de patrullaje

**Files:**
- Create: migración `crear_rondas`, `app/Models/Ronda.php`, factory
- Modify: `app/Models/Turno.php` (`iniciarRonda`, `rondaVigente`)
- Create: `tests/Feature/RondaTest.php`

**Interfaces:**
- Consumes: `Turno`.
- Produces: `Turno::iniciarRonda(?string $observaciones = null): Ronda`, `Turno::rondaVigente(): ?Ronda`, `Ronda::finalizar(?string $observaciones = null): void`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/RondaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $conductor = User::factory()->create();
    $conductor->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir(
        [[$conductor, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    );
});

/** Las patrullas hacen dos patrullajes por turno: cada salida es una ronda. */
it('un turno acumula varias rondas', function () {
    $this->turno->iniciarRonda()->finalizar();
    $this->turno->iniciarRonda()->finalizar();

    expect($this->turno->fresh()->rondas()->count())->toBe(2);
});

it('iniciar una ronda cierra la anterior si quedó abierta', function () {
    $primera = $this->turno->iniciarRonda();
    $this->turno->iniciarRonda();

    expect($primera->fresh()->finalizada_en)->not->toBeNull()
        ->and($this->turno->fresh()->rondas()->whereNull('finalizada_en')->count())->toBe(1);
});

it('la ronda vigente es la última sin finalizar', function () {
    $this->turno->iniciarRonda()->finalizar();
    $activa = $this->turno->iniciarRonda();

    expect($this->turno->fresh()->rondaVigente()?->id)->toBe($activa->id);
});

it('cerrar el turno finaliza la ronda que siguiera abierta', function () {
    $ronda = $this->turno->iniciarRonda();

    $this->turno->cerrar($this->operador);

    expect($ronda->fresh()->finalizada_en)->not->toBeNull();
});
```

- [ ] **Step 2: Correr** — `pest --filter=RondaTest` → FAIL.

- [ ] **Step 3: Migración**

```php
Schema::create('rondas', function (Blueprint $tabla) {
    $tabla->id();
    $tabla->foreignId('turno_id')->constrained('turnos')->cascadeOnDelete();
    $tabla->timestamp('iniciada_en');
    $tabla->timestamp('finalizada_en')->nullable();
    $tabla->text('observaciones')->nullable();
    $tabla->timestamps();

    $tabla->index(['turno_id', 'finalizada_en']);
});
```

- [ ] **Step 4: Modelo y métodos**

`Turno::iniciarRonda()` cierra la vigente antes de abrir la nueva, en la misma transacción. `Turno::cerrar()` finaliza la ronda abierta: un turno cerrado no puede tener una salida en curso.

- [ ] **Step 5: Correr** — `pest --filter=RondaTest` → PASS. `make stan`.

- [ ] **Step 6: Commit**

```bash
git add database/migrations app/Models/Ronda.php app/Models/Turno.php \
        database/factories tests/Feature/RondaTest.php
git commit -m "feat(turnos): rondas de patrullaje dentro del turno

Las patrullas hacen dos patrullajes por turno: cada salida es una ronda con su
hora de inicio y fin. De acá salen «rondas por turno» y «tiempo efectivo en
calle», y en el Bloque 2 los procedimientos se van a registrar dentro de una."
```

---

## Tarea 5: El despacho pasa a turnos

Primera tarea que toca código construido. **A partir de acá cada tarea deja la suite completa verde antes de la siguiente.**

**Files:**
- Create: migración `agregar_turno_id_a_incidentes`
- Modify: `app/Models/Incidente.php`, `app/Services/Despacho/Despachador.php`
- Modify: `tests/Feature/TransicionesIncidenteTest.php`
- Create: `tests/Feature/DespachoATurnoTest.php`

**Interfaces:**
- Consumes: `Turno`, `Vehiculo`.
- Produces: `Despachador::asignar(Incidente $incidente, Turno $turno, User $autor): Incidente` (cambia el segundo parámetro), `Incidente::turno(): BelongsTo`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/DespachoATurnoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\RolOcupante;
use App\Exceptions\TurnoInvalido;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Despacho\Despachador;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->conductor = User::factory()->create();
    $this->conductor->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir(
        [[$this->conductor, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    );
});

it('se asigna el incidente a un turno, no a un vehículo', function () {
    $incidente = Incidente::factory()->create();

    app(Despachador::class)->asignar($incidente, $this->turno, $this->operador);

    expect($incidente->fresh()->turno_id)->toBe($this->turno->id)
        ->and($incidente->fresh()->estado)->toBe(EstadoIncidente::Asignado);
});

/*
 * El congelado de «quién atendió» sigue valiendo, y ahora es más importante: un
 * turno tiene varias personas, y el conductor del momento es el responsable.
 */
it('congela quién conducía al momento de asignar', function () {
    $incidente = Incidente::factory()->create();

    app(Despachador::class)->asignar($incidente, $this->turno, $this->operador);

    expect($incidente->fresh()->atendido_por_user_id)->toBe($this->conductor->id);
});

it('no se puede asignar a un turno cerrado', function () {
    $incidente = Incidente::factory()->create();
    $this->turno->cerrar($this->operador);

    expect(fn () => app(Despachador::class)->asignar($incidente, $this->turno->fresh(), $this->operador))
        ->toThrow(TurnoInvalido::class);
});

it('el ciclo completo sigue funcionando con turnos', function () {
    $incidente = Incidente::factory()->create();
    $despachador = app(Despachador::class);

    $despachador->asignar($incidente, $this->turno, $this->operador);
    $despachador->aceptar($incidente, $this->conductor);
    $despachador->marcarEnSitio($incidente, $this->conductor);
    $despachador->resolver($incidente, $this->conductor, 'Sin novedad.');

    expect($incidente->fresh()->estado)->toBe(EstadoIncidente::Resuelto);
});
```

- [ ] **Step 2: Correr** — `pest --filter=DespachoATurnoTest` → FAIL.

- [ ] **Step 3: Migración**

```php
Schema::table('incidentes', function (Blueprint $tabla) {
    $tabla->foreignId('turno_id')->nullable()->after('patrulla_id')
        ->constrained('turnos')->nullOnDelete();
    $tabla->index('turno_id');
});
```

`patrulla_id` **se conserva** por ahora: se elimina en la Tarea 8, cuando ningún consumidor lo use.

- [ ] **Step 4: Adaptar `Despachador`**

`asignar()` recibe `Turno` en vez de `Patrulla`: valida que el turno esté abierto (si no, `TurnoInvalido::turnoYaCerrado()`), escribe `turno_id`, congela `atendido_por_user_id` con el **conductor** del turno, y sincroniza el estado del turno. `desasignar()` limpia `turno_id`.

El resto de las transiciones no cambia: siguen validando contra `EstadoIncidente::puedeTransicionarA()`.

- [ ] **Step 5: Adaptar los tests existentes**

`tests/Feature/TransicionesIncidenteTest.php` usa `Patrulla::factory()` e `iniciarTurno()`. Reemplazar por `Turno::abrir(...)`, **sin debilitar ninguna aserción**: los mismos casos, con el modelo nuevo.

- [ ] **Step 6: Correr la suite COMPLETA**

```bash
make test && make stan
```

Expected: todo verde. Si algo falla acá, es del cambio y hay que resolverlo antes de seguir.

- [ ] **Step 7: Commit**

```bash
git add database/migrations app/Models/Incidente.php app/Services/Despacho/Despachador.php \
        tests/Feature/DespachoATurnoTest.php tests/Feature/TransicionesIncidenteTest.php
git commit -m "feat(despacho): los incidentes se asignan a turnos

El despacho va al equipo que está en la calle, no a un móvil: un turno tiene
dotación y puede cambiar de vehículo sin dejar de ser el mismo turno.

atendido_por se congela con el CONDUCTOR del turno al momento de asignar. Ahora
importa más que antes: un turno tiene varias personas y el responsable es quien
conducía entonces.

patrulla_id se conserva hasta que ningún consumidor lo use (Tarea 8)."
```

---

## Tarea 6: La posición y el rastro pasan al vehículo

**Files:**
- Create: migración `migrar_posiciones_a_vehiculos`
- Modify: `app/Models/PosicionPatrulla.php` → renombrar a `app/Models/PosicionVehiculo.php`, `app/Models/Vehiculo.php`, `app/Events/PatrullaActualizoPosicion.php`
- Modify: `app/Console/Commands/PurgarRastroPatrullas.php`
- Modify: `tests/Feature/RastroGpsTest.php`

**Interfaces:**
- Consumes: `Vehiculo`, `Turno`.
- Produces: `Vehiculo::registrarPosicion(float $lat, float $lng, ?Turno $turno = null): void`, evento `VehiculoActualizoPosicion` (canal `private-central`, evento `vehiculo.posicion`).

- [ ] **Step 1: Adaptar el test existente**

`tests/Feature/RastroGpsTest.php` pasa a usar `Vehiculo` y `PosicionVehiculo`. **Los mismos casos**, incluido el de la purga a 30 días: que el rastro sea del vehículo no cambia que siga siendo dato personal del trabajador que lo conducía. Agregar:

```php
it('la posición del vehículo guarda el turno en que se reportó', function () {
    $turno = Turno::abrir([[$this->conductor, RolOcupante::Conductor]], $this->vehiculo, $this->operador);

    $this->vehiculo->registrarPosicion(-34.0672, -70.7271, $turno);

    expect(PosicionVehiculo::sole()->turno_id)->toBe($turno->id);
});
```

- [ ] **Step 2: Correr** — FAIL.

- [ ] **Step 3: Migración**

```php
Schema::table('posiciones_patrulla', function (Blueprint $tabla) {
    $tabla->foreignId('vehiculo_id')->nullable()->after('patrulla_id')
        ->constrained('vehiculos')->cascadeOnDelete();
    $tabla->foreignId('turno_id')->nullable()->after('vehiculo_id')
        ->constrained('turnos')->nullOnDelete();
});

// El rastro histórico apunta al vehículo que corresponde a la patrulla que lo
// generó: los ids se conservan en la migración de datos (Tarea 8).
DB::statement('UPDATE posiciones_patrulla SET vehiculo_id = patrulla_id WHERE vehiculo_id IS NULL');

Schema::rename('posiciones_patrulla', 'posiciones_vehiculo');
```

- [ ] **Step 4: Renombrar el modelo y el evento**

`PosicionVehiculo` con `$table = 'posiciones_vehiculo'`. `Vehiculo::registrarPosicion()` guarda la última posición, agrega la fila al rastro con `turno_id` y el `user_id` del conductor de ese turno, y emite el evento.

`VehiculoActualizoPosicion` reemplaza a `PatrullaActualizoPosicion`, con la misma regla que ya vale: **la carga identifica al móvil, no a la persona** (ver `PatrullaActualizoPosicion::broadcastWith()`).

El comando pasa a `PurgarRastroVehiculos`, con la misma señal `patrullas:purgar-rastro` renombrada a `vehiculos:purgar-rastro` y actualizada en `routes/console.php`.

- [ ] **Step 5: Actualizar los consumidores del evento**

`resources/js/mapa.js`, `app/Filament/Pages/MapaOperativo.php` y `Despacho.php` escuchan `.patrulla.posicion`. Pasan a `.vehiculo.posicion`.

- [ ] **Step 6: Correr la suite completa** — `make test && make stan` → verde.

- [ ] **Step 7: Verificar el tiempo real EN VIVO**

Los tests de eventos corren con `BROADCAST_CONNECTION=null`: no prueban que el evento llegue. Con `docker compose up -d reverb`, emitir una posición desde tinker y confirmar en el navegador que el marcador se mueve. **Sin esto no se sabe si el renombrado del evento rompió la suscripción**, que es exactamente la clase de fallo que no da ningún error.

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat(flota): la posición y el rastro son del vehículo

Quien se mueve por la comuna es el móvil. El rastro conserva además el turno y el
conductor del momento: sin eso no sirve para reconstruir un incidente, porque el
vehículo cambia de manos.

Sigue purgándose a los 30 días: que el rastro cuelgue del vehículo no cambia que
sea dato personal del trabajador que lo conducía (Ley 21.719)."
```

---

## Tarea 7: La API de terreno y la PWA pasan a turnos

**Files:**
- Modify: `app/Http/Middleware/SoloPatrulleroConTurno.php`, `app/Http/Controllers/Api/PatrulleroController.php`, `app/Http/Controllers/TerrenoController.php`
- Modify: `resources/views/terreno/index.blade.php`, `resources/js/terreno.js`
- Modify: `tests/Feature/ApiPatrulleroTest.php`, `tests/Feature/PwaPatrulleroTest.php`

**Interfaces:**
- Consumes: `Turno`, `Vehiculo`.
- Produces: el middleware deja el **turno** en `$request->attributes` (constante `ATRIBUTO_TURNO`), no la patrulla.

- [ ] **Step 1: Adaptar los tests existentes**

`ApiPatrulleroTest` y `PwaPatrulleroTest` pasan a `Turno::abrir(...)`. **Los tres de IDOR se conservan tal cual** —son el control de acceso central de la API— con «otra patrulla» reemplazado por «otro turno». Agregar:

```php
it('el acompañante también opera el incidente del turno', function () {
    $acompanante = User::factory()->create();
    $acompanante->assignRole(Roles::PATRULLERO);

    $turno = Turno::abrir([
        [$this->conductor, RolOcupante::Conductor],
        [$acompanante, RolOcupante::Acompanante],
    ], Vehiculo::factory()->create(), $this->operador);

    $incidente = Incidente::factory()->create();
    app(Despachador::class)->asignar($incidente, $turno, $this->operador);

    Sanctum::actingAs($acompanante);

    $this->postJson("/api/patrullero/incidentes/{$incidente->id}/aceptar")->assertOk();
});
```

Ese caso es nuevo y no existía antes: con un solo tripulante no se planteaba.

- [ ] **Step 2: Correr** — FAIL.

- [ ] **Step 3: Adaptar el middleware**

`SoloPatrulleroConTurno` ya busca por turno vigente: pasa a resolver `Turno` en vez de `Patrulla`, buscando por `turno_ocupantes` (cualquier rol, no solo conductor) con el turno abierto.

- [ ] **Step 4: Adaptar el controlador**

`turno()` devuelve el turno con su vehículo, dotación y ronda vigente. `ubicacion()` llama a `$vehiculo->registrarPosicion(..., $turno)`. `disponibilidad()` opera sobre el turno. `panico()` asigna al turno.

Agregar dos endpoints que las Tareas 3 y 4 habilitan:

```
POST /api/patrullero/rondas          → inicia una ronda
POST /api/patrullero/rondas/cerrar   → finaliza la vigente
```

- [ ] **Step 5: Adaptar la PWA**

`terreno.js` muestra el vehículo y el compañero de turno, y agrega los botones de ronda. El estado del GPS y la cola offline no cambian.

- [ ] **Step 6: Correr la suite completa** — `make test && make stan` → verde.

- [ ] **Step 7: Verificar EN NAVEGADOR**

Abrir `/terreno` con un patrullero real y recorrer: ver el turno, iniciar ronda, aceptar un incidente, cerrarlo. Los tests de Filament y de API no ejecutan JavaScript, así que **no prueban que la pantalla funcione** — es la lección que dejaron el mapa que no dibujaba y Echo que no cargaba.

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat(terreno): la app opera sobre el turno, no sobre la patrulla

El middleware ya resolvía por turno vigente, así que el cambio es natural. Lo
nuevo: el acompañante también puede operar el incidente —antes había un solo
tripulante y no se planteaba— y la app puede abrir y cerrar rondas.

Los tres tests de IDOR se conservan: siguen siendo el control de acceso central
de esta API."
```

---

## Tarea 8: Migración de datos y retiro de `Patrulla`

**Files:**
- Create: migración `migrar_patrullas_a_vehiculos_y_turnos`
- Create: `tests/Feature/MigracionPatrullasTest.php`

**Interfaces:**
- Consumes: todo lo anterior.
- Produces: los datos existentes convertidos, sin pérdida.

- [ ] **Step 1: Escribir el test de la migración**

`tests/Feature/MigracionPatrullasTest.php` verifica sobre datos sembrados a mano en las tablas viejas: misma cantidad de turnos, mismos ocupantes, cada incidente conservando el turno que lo atendió, y el rastro apuntando al vehículo correcto.

**Este test corre ANTES de tocar datos reales.** Es el único punto del bloque donde un error destruye información.

- [ ] **Step 2: Correr** — FAIL.

- [ ] **Step 3: Escribir la migración**

Sigue el mapeo campo por campo de la §2 del spec:

| Origen | Destino |
|---|---|
| `patrullas.id` | `vehiculos.id` (mismo id) |
| `patrullas.codigo`, `nombre`, `activa` | `vehiculos.codigo`, `nombre`, `activo` |
| `patrullas.ultima_lat/lng/actualizacion` | mismos campos en `vehiculos` |
| `patrullas.estado` | se descarta (el estado pasa a ser del turno) |
| `patrulla_turnos.iniciado_en`, `finalizado_en` | `turnos.*` |
| `patrulla_turnos.user_id` | `turno_ocupantes` rol `conductor` |
| `patrulla_turnos.patrulla_id` | `turno_vehiculos` (tramo único, sin odómetro) |
| `incidentes.patrulla_id` | `incidentes.turno_id` |

Los turnos históricos cerrados quedan `cerrado`; los abiertos, `abierto`. **Ninguno se marca `cerrado_automaticamente`**: ese estado significa que el sistema lo cerró por vencimiento, y aplicarlo a datos migrados sería mentir sobre lo que pasó.

El tipo de vehículo no existe en los datos viejos: se asigna `auto` por defecto y queda anotado que la Muni debe corregirlo desde el panel.

- [ ] **Step 4: Correr** — `pest --filter=MigracionPatrullas` → PASS.

- [ ] **Step 5: Probar sobre la base de desarrollo real**

```bash
docker compose exec app php artisan backup:run --only-db   # antes de tocar nada
make migrate
```

Verificar en tinker: `Turno::count()` coincide con los `patrulla_turnos` previos, y ningún incidente perdió su responsable.

- [ ] **Step 6: Retirar `Patrulla`**

Recién ahora, con todos los consumidores migrados: eliminar `app/Models/Patrulla.php`, `PatrullaTurno.php`, `EstadoPatrulla.php`, sus factories, policies y el Resource de Filament. Migración que borra `patrullas`, `patrulla_turnos` y la columna `incidentes.patrulla_id`.

Actualizar `EsquemaDiagramaTest` (FK y claves únicas) y `AislamientoDominioTest` (tablas propias).

- [ ] **Step 7: Correr todo** — `make test && make stan && make test-concurrencia` → verde.

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "refactor(flota): retiro de Patrulla, ya migrada a Vehiculo y Turno

La migración conserva el histórico completo: mismos turnos, mismos ocupantes, y
cada incidente con el responsable que tuvo. Verificado con un test antes de
correrla sobre datos reales — es el único punto del bloque donde un error
destruye información.

El tipo de vehículo no existía en los datos viejos: todos quedan como «auto» y la
Muni corrige los que sean moto o bicicleta desde el panel."
```

---

## Tarea 9: Panel de turnos

**Files:**
- Create: `app/Filament/Resources/Turnos/` (Resource, Pages, Schemas, Tables), `app/Policies/TurnoPolicy.php`
- Create: `app/Filament/Resources/Vehiculos/` y `app/Policies/VehiculoPolicy.php`
- Modify: `database/seeders/RolesSeeder.php`
- Create: `tests/Feature/TurnoResourceTest.php`

**Interfaces:**
- Consumes: `Turno`, `Vehiculo`.
- Produces: `/admin/turnos` y `/admin/vehiculos`.

- [ ] **Step 1: Escribir el test que falla**

Cubre, siguiendo el molde de `AccesoRecursosTest`: el operador abre turnos, la jefatura solo mira, el patrullero recibe 403, y **el recurso no aparece en el menú sin permiso** —verificado contra el HTML del panel, no solo por el código de estado—.

Más el caso propio del dominio:

```php
it('la acción de abrir turno rechaza a alguien que ya tiene uno', function () {
    // ...
});
```

- [ ] **Step 2: Correr** — FAIL.

- [ ] **Step 3: Generar los recursos**

```bash
docker compose exec app php artisan make:filament-resource Turno --generate --no-interaction
docker compose exec app php artisan make:filament-resource Vehiculo --generate --no-interaction
```

Filament 5 los genera en namespace anidado (`Resources/Turnos/`) con `Schemas/` y `Tables/` aparte: **conservar esa estructura**, es la convención del framework y ya se siguió en las fases anteriores.

`TurnoResource` con acción «Abrir turno» (dotación, vehículo, mixto), «Cerrar turno» (odómetro final) y «Cambiar vehículo». Las tres delegan en los métodos del modelo, sin reimplementar la lógica.

- [ ] **Step 4: Policies y permisos**

```bash
docker compose exec app php artisan shield:generate --all --panel=admin --no-interaction
```

Shield sobrescribe las policies escritas a mano con las suyas —mejor: nombres correctos y los 12 métodos—. Extender `RolesSeeder` con los permisos nuevos, creándolos con `firstOrCreate` para que funcione en una base recién migrada.

- [ ] **Step 5: Correr** — `pest --filter=TurnoResourceTest` → PASS. Después `make test` completo.

- [ ] **Step 6: Verificar EN NAVEGADOR con cada rol** — abrir un turno real desde el panel, cerrarlo, cambiar de vehículo. Bajo Octane la CLI y la web pueden calcular permisos distintos: **verificar en el navegador, nunca en tinker**.

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat(panel): gestión de turnos y vehículos

La central abre el turno: registra quiénes van, con qué móvil y si es mixto. Hay
un responsable de que el dato esté bien desde el minuto cero, en vez de que cada
patrullero se registre solo y nadie valide.

Las acciones delegan en los métodos del modelo, que ya protegen sus invariantes
en la base."
```

---

## Tarea 10: Inventario

**Files:**
- Create: migraciones `crear_items_inventario`, `crear_verificaciones_inventario`, `crear_verificacion_inventario_items`
- Create: `app/Models/ItemInventario.php`, `VerificacionInventario.php`, `VerificacionInventarioItem.php`, `app/Enums/EstadoItem.php`, `app/Enums/MomentoVerificacion.php`, factories, seeder
- Create: `app/Filament/Resources/ItemsInventario/`, `app/Policies/ItemInventarioPolicy.php`
- Modify: `app/Http/Controllers/Api/PatrulleroController.php` (endpoint de verificación), `resources/js/terreno.js`
- Create: `tests/Feature/InventarioTest.php`

**Interfaces:**
- Consumes: `Turno`.
- Produces: `Turno::verificarInventario(MomentoVerificacion $momento, User $verificadoPor, array $items): VerificacionInventario`, `Turno::itemsDanadosEnElTurno(): Collection`.

- [ ] **Step 1: Escribir el test que falla**

Cubre: dos verificaciones por turno (apertura y cierre); que un ítem que sale bueno y vuelve dañado quede detectado con el turno en que pasó —**la razón de ser de las dos verificaciones**—; que el acompañante pueda cargarla desde la API; y que no se pueda verificar el cierre de un turno ya cerrado.

- [ ] **Step 2: Correr** — FAIL.

- [ ] **Step 3: Enums, migraciones y modelos**

`EstadoItem`: `Bueno`, `Regular`, `Danado`, `DeBaja`. `MomentoVerificacion`: `Apertura`, `Cierre`.

Esquema según la §4 del spec.

`ItemsInventarioSeeder` con el equipamiento base (chalecos, cascos, radios), idempotente por `codigo`.

- [ ] **Step 4: Endpoint y PWA**

```
POST /api/patrullero/inventario   → { momento, items: [{ id, estado, observacion }] }
```

Lo carga el acompañante desde su teléfono, según lo definido.

- [ ] **Step 5: Correr** — `pest --filter=InventarioTest` → PASS. `make test` y `make stan`.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat(inventario): verificación de equipamiento al abrir y cerrar el turno

Dos verificaciones por turno, no una. Con solo la de salida no se sabría en qué
turno se dañó un chaleco, que es justamente lo que hace útil un control de
inventario.

Lo carga el acompañante desde su teléfono."
```

---

## Tarea 11: Combustible

**Files:**
- Create: migración `crear_cargas_combustible`, `app/Models/CargaCombustible.php`, factory
- Create: `app/Filament/Resources/CargasCombustible/`, `app/Policies/CargaCombustiblePolicy.php`
- Create: `tests/Feature/CombustibleTest.php`

**Interfaces:**
- Consumes: `Vehiculo`, `Turno`.
- Produces: `Vehiculo::rendimientoPromedio(?Carbon $desde = null, ?Carbon $hasta = null): ?float` (km/litro).

- [ ] **Step 1: Escribir el test que falla**

Verifica el rendimiento con dos cargas y odómetros conocidos, que devuelva `null` cuando no alcanzan los datos —**no `0`, que significaría «no rinde nada»**— y que una bicicleta nunca acepte una carga.

- [ ] **Step 2: Correr** — `pest --filter=CombustibleTest` → FAIL.

- [ ] **Step 3: Migración `crear_cargas_combustible`**

```php
Schema::create('cargas_combustible', function (Blueprint $tabla) {
    $tabla->id();
    $tabla->foreignId('vehiculo_id')->constrained('vehiculos')->restrictOnDelete();
    $tabla->foreignId('turno_id')->nullable()->constrained('turnos')->nullOnDelete();
    $tabla->decimal('litros', 8, 2);
    $tabla->unsignedInteger('monto');
    $tabla->unsignedInteger('odometro')->nullable();
    $tabla->timestamp('cargado_en');
    $tabla->foreignId('cargado_por_user_id')->nullable()->constrained('users')->nullOnDelete();
    $tabla->timestamps();

    $tabla->index(['vehiculo_id', 'cargado_en']);
});
```

- [ ] **Step 4: Modelo y rendimiento**

`Vehiculo::rendimientoPromedio()` divide los kilómetros recorridos entre dos cargas
por los litros de la segunda. Devuelve `null` si hay menos de dos cargas con
odómetro, o si el vehículo no lleva odómetro: **nunca `0`**, que diría que el móvil
no rinde nada y arrastraría hacia abajo el promedio de la flota.

Rechaza cargas en vehículos sin odómetro con `InvalidArgumentException`: una
bicicleta no consume combustible, y aceptar el registro ensuciaría el reporte.

- [ ] **Step 5: Resource con policy y `shield:generate`**

Siguiendo el molde de los recursos ya existentes. Sin policy, Filament permite todo.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat(flota): cargas de combustible y rendimiento por vehículo

rendimientoPromedio() devuelve null cuando no hay datos suficientes, no 0: cero
diría que el móvil no rinde nada, y ensuciaría el promedio de la flota."
```

---

## Tarea 12: Cierre automático de turnos

**Files:**
- Create: `app/Console/Commands/CerrarTurnosVencidos.php`
- Modify: `routes/console.php`, `config/despacho.php`
- Create: `tests/Feature/CierreAutomaticoTurnoTest.php`

**Interfaces:**
- Consumes: `Turno`.
- Produces: comando `turnos:cerrar-vencidos`.

- [ ] **Step 1: Escribir el test que falla**

```php
it('cierra los turnos que superan el máximo de horas', function () {
    $viejo = Turno::abrir(...);
    $viejo->update(['iniciado_en' => now()->subHours(20)]);

    $reciente = Turno::abrir(...);

    $this->artisan('turnos:cerrar-vencidos')->assertSuccessful();

    expect($viejo->fresh()->estado)->toBe(EstadoTurno::CerradoAutomaticamente)
        ->and($reciente->fresh()->estado)->toBe(EstadoTurno::Abierto);
});

/*
 * El sistema NO inventa kilometraje: un turno cerrado por vencimiento queda sin
 * odómetro final, y el reporte lo muestra como incompleto para que la central lo
 * reclame. Un promedio sobre datos inventados es peor que uno con huecos.
 */
it('el turno cerrado automáticamente queda sin kilometraje', function () {
    // ...
    expect($turno->fresh()->kilometrosRecorridos())->toBeNull();
});

it('cierra también la ronda que quedara abierta', function () {
    // ...
});
```

- [ ] **Step 2: Correr** — `pest --filter=CierreAutomaticoTurnoTest` → FAIL.

- [ ] **Step 3: El comando**

`app/Console/Commands/CerrarTurnosVencidos.php`, con firma `turnos:cerrar-vencidos`.
Busca los turnos abiertos cuyo `iniciado_en` sea anterior a
`now()->subHours(config('despacho.turno_horas_maximas', 16))`, los cierra en estado
`CerradoAutomaticamente`, finaliza su ronda abierta y **deja el odómetro final
vacío**. Informa cuántos cerró.

Agregar `turno_horas_maximas` a `config/despacho.php` y `TURNO_HORAS_MAXIMAS` a
`.env.example`.

- [ ] **Step 4: Programarlo**

En `routes/console.php`, junto a la purga del rastro GPS:

```php
Schema::command('turnos:cerrar-vencidos')->hourly()->withoutOverlapping();
```

Cada hora y no a diario: un turno vencido que sigue abierto bloquea a esa persona
para el turno siguiente.

- [ ] **Step 5: Verificar** — `pest --filter=CierreAutomatico` → PASS, y confirmar
con `php artisan schedule:list` que quedó programado.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "feat(turnos): cierre automático de turnos vencidos

Un turno que nadie cerró queda marcado como cerrado automáticamente y SIN
kilometraje: el sistema no inventa el dato que falta. La central ve qué turnos
quedaron incompletos y los reclama."
```

---

## Tarea 13: Reportes de operación

**Files:**
- Create: `app/Filament/Pages/ReporteOperacion.php`, `resources/views/filament/pages/reporte-operacion.blade.php`
- Create: `app/Services/Reportes/ResumenOperacion.php`
- Create: `tests/Feature/ReporteOperacionTest.php`

**Interfaces:**
- Consumes: `Turno`, `Vehiculo`, `Ronda`, `CargaCombustible`, `Incidente`.
- Produces: `ResumenOperacion::entre(Carbon $desde, Carbon $hasta): array` con turnos, horas, horas mixtas, kilómetros, rondas, incidentes atendidos y tiempo de reacción promedio.

- [ ] **Step 1: Escribir el test que falla**

Verifica los conteos sobre datos conocidos, que **las horas mixtas se separen de las normales** —lo que la Dirección necesita mostrar— y que el tiempo de reacción salga de los timestamps que ya se guardan desde la Fase 1 (`asignado_en` → `aceptado_en`).

Y el caso que más importa para no engañar a nadie:

```php
it('los turnos incompletos no ensucian los promedios', function () {
    // Un turno cerrado automáticamente, sin odómetro, no debe contarse como 0 km.
    // ...
    expect($resumen['kilometros'])->toBe(45)
        ->and($resumen['turnos_incompletos'])->toBe(1);
});
```

- [ ] **Step 2: Correr** — `pest --filter=ReporteOperacionTest` → FAIL.

- [ ] **Step 3: El servicio**

`App\Services\Reportes\ResumenOperacion::entre(Carbon $desde, Carbon $hasta): array`
devuelve: `turnos`, `horas`, `horas_mixtas`, `kilometros`, `rondas`,
`incidentes_atendidos`, `reaccion_promedio_segundos` y `turnos_incompletos`.

Las horas mixtas salen de `turnos.es_mixto`. La reacción promedio, de la diferencia
entre `asignado_en` y `aceptado_en` de los incidentes del período — timestamps que
ya se guardan desde la Fase 1.

- [ ] **Step 4: La página**

`app/Filament/Pages/ReporteOperacion.php` con `HasPageShield` (una Page no tiene
policy: sin el trait el permiso se togglea y no aplica nada), filtro de fechas por
`wire:model.live`, y la vista mostrando los indicadores.

- [ ] **Step 5: Verificar en navegador**

Con cada rol: el operador y la jefatura entran, el patrullero recibe 403. Bajo
Octane la CLI y la web pueden calcular permisos distintos — verificar en el
navegador, nunca en tinker.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat(reportes): resumen de operación entre fechas

Turnos, horas (separando mixtas de normales), kilómetros, rondas e incidentes
atendidos con su tiempo de reacción — el dato que justifica el sistema ante la
jefatura y que ya se guardaba desde la Fase 1 sin que nadie lo explotara.

Los turnos incompletos se cuentan aparte en vez de entrar como cero: un promedio
que incluye datos faltantes como ceros miente hacia abajo."
```

---

## Tarea 14: Kilómetros desde el rastro GPS

**Requiere la Tarea 6 hecha** (las posiciones ya cuelgan del vehículo).

**Por qué existe:** el kilometraje no puede quedar faltante. Con el odómetro
obligatorio (Tarea 3) queda un solo camino que deja un tramo sin medir: el cierre
automático, donde nadie estuvo para tipearlo. El rastro GPS ya se guarda y permite
reconstruir ese recorrido.

**Files:**
- Create: `app/Services/Flota/DistanciaRecorrida.php`
- Modify: `app/Models/Turno.php` (`kilometrosEstimadosPorGps`)
- Create: `tests/Feature/KilometrajePorGpsTest.php`

**Interfaces:**
- Consumes: `Turno`, `Vehiculo`, `PosicionVehiculo`.
- Produces: `DistanciaRecorrida::entre(Collection $posiciones): float`, `Turno::kilometrosEstimadosPorGps(): ?float`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/KilometrajePorGpsTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Flota\DistanciaRecorrida;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Collection;

uses(RefreshDatabase::class);

/*
 * Dos puntos de la Alameda de Graneros separados por ~1,1 km. La tolerancia es
 * amplia a propósito: lo que se prueba es que la fórmula sea de esfera y no una
 * resta de grados, no la precisión al metro.
 */
it('mide la distancia entre dos coordenadas conocidas', function () {
    $metros = DistanciaRecorrida::entre(new Collection([
        (object) ['latitud' => -34.0670, 'longitud' => -70.7290],
        (object) ['latitud' => -34.0770, 'longitud' => -70.7290],
    ]));

    expect($metros)->toBeGreaterThan(1000.0)->toBeLessThan(1200.0);
});

it('no estima nada con menos de dos posiciones', function () {
    expect(DistanciaRecorrida::entre(new Collection()))->toBe(0.0)
        ->and(DistanciaRecorrida::entre(new Collection([
            (object) ['latitud' => -34.067, 'longitud' => -70.729],
        ])))->toBe(0.0);
});

/*
 * El respaldo solo aplica al turno que nadie cerró a mano. Un turno cerrado por
 * una persona ya tiene su lectura de odómetro, que es el dato bueno: mezclar una
 * estimación con lecturas reales ensuciaría el promedio de la flota.
 */
it('estima los kilómetros de un turno cerrado automáticamente', function () {
    $operador = User::factory()->create();
    $vehiculo = Vehiculo::factory()->create();
    $turno = Turno::abrir([[$operador, RolOcupante::Conductor]], $vehiculo, $operador);

    $vehiculo->registrarPosicion(-34.0670, -70.7290, $turno);
    $vehiculo->registrarPosicion(-34.0770, -70.7290, $turno);

    $turno->cerrarPorVencimiento();

    expect($turno->fresh()->kilometrosRecorridos())->toBeNull()
        ->and($turno->fresh()->kilometrosEstimadosPorGps())->toBeGreaterThan(1.0);
});

it('no estima por GPS un turno que sí tiene odómetro', function () {
    $operador = User::factory()->create();
    $vehiculo = Vehiculo::factory()->create();
    $turno = Turno::abrir([[$operador, RolOcupante::Conductor]], $vehiculo, $operador);
    $turno->tramoVigente()?->update(['odometro_inicial' => 10_000]);

    $vehiculo->registrarPosicion(-34.0670, -70.7290, $turno);
    $vehiculo->registrarPosicion(-34.0770, -70.7290, $turno);

    $turno->cerrar($operador, 10_040);

    expect($turno->fresh()->kilometrosRecorridos())->toBe(40)
        ->and($turno->fresh()->kilometrosEstimadosPorGps())->toBeNull();
});
```

- [ ] **Step 2: Correr** — `pest --filter=KilometrajePorGps` → FAIL.

- [ ] **Step 3: El servicio**

`app/Services/Flota/DistanciaRecorrida.php` suma la distancia haversine entre
posiciones consecutivas y devuelve metros.

```php
public static function entre(Collection $posiciones): float
{
    $metros = 0.0;
    $anterior = null;

    foreach ($posiciones as $posicion) {
        if ($anterior !== null) {
            $metros += self::haversine(
                (float) $anterior->latitud, (float) $anterior->longitud,
                (float) $posicion->latitud, (float) $posicion->longitud,
            );
        }

        $anterior = $posicion;
    }

    return $metros;
}
```

`haversine()` privado, con radio terrestre 6_371_000.0 m.

- [ ] **Step 4: El método del turno**

`Turno::kilometrosEstimadosPorGps(): ?float` devuelve `null` salvo que el turno
esté en estado `CerradoAutomaticamente` **y** `kilometrosRecorridos()` sea `null`.
Toma las posiciones del turno ordenadas por `registrado_en` y divide por 1.000.

Nunca reemplaza al odómetro: es un número de otra naturaleza y el reporte lo
muestra aparte, marcado como estimado. Un turno cuyo kilometraje se estimó sigue
siendo un turno incompleto que la central tiene que reclamar.

- [ ] **Step 5: Verificar** — `pest --filter=KilometrajePorGps` → PASS, `make test`, `make stan`, `pint`.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat(flota): estimar por GPS los kilómetros del turno que nadie cerró

El kilometraje no puede quedar faltante. Con el odómetro obligatorio, el único
turno que queda sin medir es el que cerró el sistema por vencimiento: ahí el
rastro que ya se guarda permite reconstruir el recorrido.

La estimación no se mezcla con las lecturas de odómetro ni las reemplaza: va
aparte y marcada, y el turno sigue figurando como incompleto para reclamarlo."
```

---

## Tarea 15: Foto del odómetro

**Requiere las Tareas 7 y 9 hechas** (la PWA y el panel ya cierran turnos).

**Por qué existe:** el número del odómetro se ingresa a mano, y a mano se puede
tipear cualquier cosa. La foto del tablero es lo que lo respalda ante la jefatura,
y la coordenada dice dónde se tomó.

**Files:**
- Create: migración `agregar_respaldo_de_odometro_a_turno_vehiculos`
- Modify: `app/Models/TurnoVehiculo.php`, `app/Http/Controllers/Api/PatrulleroController.php`
- Modify: `app/Console/Commands/PurgarRastroPatrullas.php`
- Create: `tests/Feature/FotoOdometroTest.php`

**Interfaces:**
- Consumes: `TurnoVehiculo`.
- Produces: `TurnoVehiculo::adjuntarFoto(string $momento, UploadedFile $foto, ?float $lat, ?float $lng): void` con `$momento` en `apertura|cierre`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/FotoOdometroTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\TurnoVehiculo;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

/*
 * La foto del tablero es dato de un trabajador municipal en un lugar y momento
 * concretos (Ley 21.719): va a un disco privado, nunca al público.
 */
it('guarda la foto del odómetro en un disco privado', function () {
    Storage::fake('privado');

    $tramo = TurnoVehiculo::factory()->create();
    $tramo->adjuntarFoto('cierre', UploadedFile::fake()->image('tablero.jpg'), -34.067, -70.729);

    $ruta = $tramo->fresh()->foto_cierre_path;

    expect($ruta)->not->toBeNull();
    Storage::disk('privado')->assertExists($ruta);
    expect(Storage::disk('privado')->url($ruta))->not->toContain('public');
});

it('registra dónde se tomó la foto', function () {
    Storage::fake('privado');

    $tramo = TurnoVehiculo::factory()->create();
    $tramo->adjuntarFoto('cierre', UploadedFile::fake()->image('tablero.jpg'), -34.067, -70.729);

    expect($tramo->fresh()->foto_cierre_lat)->toBe(-34.067);
});

it('rechaza un momento que no existe', function () {
    Storage::fake('privado');

    $tramo = TurnoVehiculo::factory()->create();

    expect(fn () => $tramo->adjuntarFoto('mitad', UploadedFile::fake()->image('x.jpg'), null, null))
        ->toThrow(InvalidArgumentException::class);
});
```

- [ ] **Step 2: Correr** — `pest --filter=FotoOdometro` → FAIL.

- [ ] **Step 3: Migración y disco**

Agrega a `turno_vehiculos`: `foto_apertura_path`, `foto_apertura_lat`,
`foto_apertura_lng`, `foto_cierre_path`, `foto_cierre_lat`, `foto_cierre_lng`,
todas nullable (una bicicleta no lleva odómetro y no tiene qué fotografiar).

Definir el disco `privado` en `config/filesystems.php` (`local`, raíz
`storage/app/privado`). **Nunca `public`**: son fotos de un trabajador
identificable, con lugar y hora.

- [ ] **Step 4: El método y el endpoint**

`adjuntarFoto()` valida el momento contra `['apertura', 'cierre']` y lanza
`InvalidArgumentException` si no calza. Guarda con `store('odometros', 'privado')`.

En `PatrulleroController`, la foto viaja junto al cierre del turno: `image`,
`max:4096`, y las coordenadas validadas contra el bbox de la comuna como ya se
hace en `ubicacion()`.

- [ ] **Step 5: Purga**

Las fotos se purgan junto con el rastro GPS, con el mismo `config('despacho.rastro_dias')`:
es el mismo tipo de dato personal y no hay razón para conservarlas más tiempo.
Borrar el archivo del disco, no solo la fila.

- [ ] **Step 6: Verificar** — `pest --filter=FotoOdometro` → PASS, `make test`, `make stan`, `pint`.

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat(flota): respaldar con foto y coordenada la lectura del odómetro

El número se ingresa a mano y a mano se puede tipear cualquier cosa: la foto del
tablero es lo que lo respalda ante la jefatura, y la coordenada dice dónde se
tomó.

Van a un disco privado y se purgan con el mismo plazo que el rastro GPS: son
fotos de un trabajador identificable con lugar y hora (Ley 21.719)."
```

---

## Verificación final del bloque

- [ ] `make test && make test-concurrencia && make stan && make pint`
- [ ] `make e2e`
- [ ] Recorrido en navegador: abrir turno con dos personas → iniciar ronda → despachar incidente → el patrullero lo acepta y lo cierra desde el teléfono → cambiar de vehículo → cerrar turno con odómetro → ver el reporte.
- [ ] Actualizar `docs/DESPLIEGUE.md` (comando nuevo `turnos:cerrar-vencidos`) y `docs/PENDIENTE.md`.

## Qué NO entra en este bloque

Procedimientos con pasos configurables, derivaciones a Carabineros/Bomberos/DIDECO, fiscalizaciones y fotos adjuntas son el **Bloque 2**, y se registran dentro de una ronda —por eso van después de este—. Cámaras, WhatsApp y visión son el **Bloque 3**.
