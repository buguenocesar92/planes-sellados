## Datos de cliente: no

# Plan: módulo `caja` del núcleo (piezas comunes §1.0, plan de P3)

Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`.
- Secciones que aplica: §8.3; anexo B, P1, P2, P3 y P10; anexo D, P-5, P-6 y P-11; §9 (valores de caja).
- Rama `feature/nucleo-piezas-comunes-spec`.
- Entidad: Hefesto.

**Dependencia dura:** este plan se construye en la rama `feature/nucleo-caja`, que nace de `feature/nucleo-comun-r2` **después de `nucleo-comun-r5`** (`Comun\Arranque::registrarFuncionesSqlite()`). Si ese método no existe, escribe bloqueo.md y PARA. Consume de `comun`:
- `Hefesto\Modulos\Comun\Tenancy\PerteneceATenant`;
- `Dinero\Dinero`;
- `Idempotencia\Idempotencia::ejecutar(string $clave, array $entrada, \Closure $operacion): array`;
- `Tests\Generador\Modulos\Comun\Arranque::{registrarAutoload, conTenant}`.

**Caja va antes que `clientes` y `documentos`** (decisión del arquitecto, 1-dic, sobre la respuesta a dev-6a H1 y H3):
- `CuentaCorriente` tiene **un solo contrato, el de caja**. `nucleo-clientes` lo implementa directamente, con las firmas exactas de la Tarea 1, sin adaptador.
- El origen de un cargo es la interfaz `OrigenDeCargo` (`origenTipo(): string`, `origenId(): string`), no el modelo `Cobro`: así `clientes` y `distribuidora` cargan a la cuenta sin depender de la lógica de caja. `Cobro` la implementa (`'caja.cobro'`, id del cobro); distribuidora la implementa en su pedido (`'distribucion.pedido'`). La idempotencia de la cuenta es por (`origenTipo`, `origenId`).
- `Cobrable` lo implementa `Documento` en `nucleo-articulos-documentos` (Tarea 8). Caja no trae ningún trait para documentos.
- Por eso los dos planes cargan los contratos de caja (`Contratos\*`, `Enums\*`, `Models\Cobro`, `Excepciones\*`), y el orden de construcción es: `comun` → `comun-secuencias` → **`caja`** → `clientes` → `articulos-documentos` → `inventario`.
- Las firmas de `Cobrable` y `CuentaCorriente` quedan fijadas por un test de reflexión (Tarea 1). Cambiarlas rompe a `clientes` y a `documentos`.

## Diagnóstico

- **No existe caja en el núcleo.** `origin/develop` no tiene cobros, sesiones de caja ni movimientos (inventario MVP §0.1). Las reglas salen de los MVP:
  - **Sesión de caja (POS, TAL):** una sola abierta («Ya hay una caja abierta»), POS `lib/pos.ts:185`, TAL `lib/workshop.ts:18`. Al cierre, `difference = counted − expected`: POS `:186`, TAL `:19`.
  - **Esperado de caja:** apertura + cobros en efectivo − salidas en efectivo; lo que no es efectivo no entra (POS `:176`, TAL `:10`).
  - **Abono y reembolso** (COT `lib/domain.ts:25-26`, ARR `:17-18`, RES `:24-25`, DIS `:25`):
    - abono: `paid + amount ≤ total`, si no «El pago supera el saldo»;
    - reembolso: `amount ≤ paid`; RES `tests/domain.test.mjs:5` falla con 5001 sobre 5000.
  - **Pago mixto y vuelto:** POS `:188`.
  - **Idempotencia:** `requestId`, POS `:183`.
- `Hefesto\Chile\Checkout` (`packages/hefesto-php/src/Chile/Checkout.php`):
  - `checkPayments(int $total, array $tenders): void` (`:84-116`) exige enteros ≥ 0 cuya suma sea exactamente `$total`; si no, lanza `NucleoException(NucleoError::PaymentMismatch)` (`:113-115`).
  - `changeDue(int $total, int $received): int` (`:118-129`) lanza `NucleoError::InsufficientPayment` si `received < total`.
  - Las dos están en `Hefesto\Chile`. El autoload en tests lo registra el `Arranque` de `comun`. PHPStan raíz las ve por el `scanDirectories` que agrega `nucleo-comun`, Tarea 1.
- **Molde de módulo y arranque de tests:** el de `nucleo-comun` (`presets/modulos/<slug>/`, `Arranque::preparar()` con `migrate:fresh --path=…` y una transacción por test).
- **Base de datos local:** SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), por la pausa de docker. El CI corre MariaDB. Las migraciones son portables y `lockForUpdate` en SQLite no hace nada, así que la concurrencia real la prueba el CI.
- **Gates:** las piezas declaran habilidades, no roles (anexo D P-11). Nada del núcleo usa hoy `Gate::define` para módulos. Se usa `Illuminate\Support\Facades\Gate`.
- **El 500 de §9:** en el POS (`/home/cesar/Dev/personal/wt-hefesto-pos-source/tests/pos.test.mjs:12-13`) es una venta fiada de 1590, que no toca el esperado, seguida de un abono en efectivo de 500 a la cuenta corriente, que sí lo sube a 10500. Caja no conoce la cuenta corriente real (llega con el plan de `clientes`). El test lo modela como un cobro en efectivo de 500 sobre un `CobrableDePrueba` con saldo 1590, que es exactamente lo que hará el `Cobrable` de la cuenta corriente, y comprueba que un abono de 2000 sobre el saldo restante de 1090 se rechaza (`PagoSuperaSaldo`, Tarea 3).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: la variación real se resuelve con contratos que implementa cada vertical (`Cobrable`, `CuentaCorriente`) y con un enum de medios; ningún switch llega a 3 ramas de comportamiento distinto que justifique Strategy.

- **Strategy**, revisada con `claude-arquitecto.sh patron strategy`. La regla de conveniencia dice: «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas… Con 2 ramas no conviene». Los medios solo cambian dos reglas: efectivo exige sesión y entra al esperado, y crédito llama a `CuentaCorriente`. Son condiciones puntuales, no algoritmos intercambiables.
- El signo del asiento (`signo` +1/−1) es un dato del registro, no una jerarquía de clases.

## Global

- Namespace `Hefesto\Modulos\Caja\` en `presets/modulos/caja/`.
  - Tablas con prefijo `caj_`; PK ULID; `tenant_id string(64)` indexado; todos los modelos usan `PerteneceATenant`.
  - Montos en `bigInteger`, leídos y escritos como `Dinero` (cast `DineroCast` de `comun`).
- **Libro de cobros.** Ningún cobro se edita ni se borra. Cada registro de `caj_cobros` lleva `signo`:
  - `abono` = +1;
  - `reembolso` = −1;
  - `anulacion` = −(signo del anulado).
  - Todo saldo es Σ `signo·monto`.
- Cada operación de dinero pasa por `Idempotencia::ejecutar` y `DB::transaction`, y toma `lockForUpdate` sobre la fila del destino.
- **Tres reglas transversales (decisiones del arquitecto, 1-dic, desde las necesidades del POS):**
  - **Autorización con caja, sobre el actor:** `AutorizaCaja::puede(string $actorId, string $habilidad, ?string $cajaId = null)`. Se autoriza **al actor de `ActorDeCaja`**, nunca al usuario web (corrección de dev-8a, 3-dic: con un terminal compartido, el usuario web puede tener permiso y el cajero no). Toda operación atada a una caja (abrir, cobrar en efectivo, cerrar y las demás) pasa el `cajaId`. La implementación por omisión lo ignora.
  - **Actor único:** el actor sale solo de `ActorDeCaja::actorId()` (por omisión `auth()->id()`), nunca de `auth()` directo, en `abierta_por`, `cerrada_por`, `cobrado_por`, `registrado_por`. Si es `null` en una operación que lo exige: `ActorDeCajaNoDisponible`.
  - **Causante del actor:** `ActorDeCaja::causante(): ?Model` entrega el modelo del actor. Debe existir y cumplir `(string) $causante->getKey() === actorId()`; si no, `ActorDeCajaNoDisponible` (falla cerrado). `activity_log.causer_id` es `bigint` (`nullableMorphs`, `database/migrations/2026_06_02_124830_create_activity_log_table.php:17`), así que el causante necesita una clave entera.
  - **Idempotencia anidada:** Caja guarda siempre `caja.<op>:<claveRecibida>` en `com_solicitudes`. Quien la llama pasa su clave cruda; una capa con prefijo propio (`pos.<op>:<clave>`) no choca.
- **Auditoría.** Cada operación escribe `activity()->causedBy($causante)->withProperties([...ids, monto, medio, naturaleza, tipo, 'actor' => $actorId])->log('caja.<operacion>')`, sin PII (sin nombres ni RUT) y sin la referencia libre. Sin `causedBy`, spatie pone como causante al usuario web autenticado: es justo el error que corrige dev-8a (3-dic). `importarCobro` (consola, sin actor) registra sin causante.
- Tests en `tests/Generador/Modulos/Caja/` (namespace `Tests\Generador\Modulos\Caja`).
- PHPStan nivel 8 completo, sin baseline ni `@phpstan-ignore`. Commits en español con `git commit --only -- <rutas>`, sin atribución a IA.
- **Carga:** lo pesado va por `~/bin/carga-segura`, sin subir `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`. Nunca `pkill -f`. Sin docker local.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. El Pest local lleva el prefijo `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.

## Tarea 1 — Esqueleto, contratos, modelos y habilidades

**Archivos:**
- `presets/modulos/caja/README.md`:
  - qué trae;
  - que depende de `comun` y de `hefesto/php`;
  - instalación manual (migraciones, PSR-4, provider);
  - los contratos `Cobrable`, `CuentaCorriente` y `OrigenDeCargo`;
  - el contrato `Hefesto\Modulos\Caja\Contratos\RegistroDeCajas` (`existe(string $caja): bool`, `nombre(string $caja): string`), que la vertical enlaza (el POS con `pos_cajas`, PC-3 de dev-30). Sin binding por omisión: si no hay registro enlazado (`app()->bound`), `abrirSesion` lanza `CajaDesconocida`: falla cerrado. Los tests usan un `RegistroDeCajasDePrueba` que conoce `caja-1` y `caja-2`;
  - el contrato `Hefesto\Modulos\Caja\Contratos\ActorDeCaja` (`actorId(): ?string` y `causante(): ?Model`, con la clave del causante igual al actorId y entera): única fuente del actor de Caja, para autorizar, registrar y auditar. Caja nunca lee `auth()` para registrar quién hizo algo (`abierta_por`, `cerrada_por`, `cobrado_por`, `registrado_por`); la vertical puede enlazar el suyo (cajero por PIN, terminal compartido) sin tocar Caja;
  - la regla de claves de idempotencia: Caja guarda siempre `caja.<op>:<claveRecibida>` en `com_solicitudes`, así una capa externa con su propio prefijo (`pos.<op>:<clave>`) no choca con ella;
  - la config `caja.efectivo_sin_sesion`;
  - las habilidades;
  - el punto de extensión de los recursos Filament (anexo C V9; los recursos van en otro plan).
- `presets/modulos/caja/config/caja.php`: `['efectivo_sin_sesion' => [] /* list<class-string<Cobrable>> */]`.
- `src/CajaServiceProvider.php`:
  - `mergeConfigFrom` con la clave `caja`;
  - `singleton(Caja::class)`;
  - `bindIf(AutorizaCaja::class, DenegarTodo::class)`;
  - `bindIf(ActorDeCaja::class, ActorAutenticado::class)`;
  - `RegistroDeCajas` queda sin binding (la vertical lo enlaza);
  - en `boot`, para cada habilidad de `Habilidades::TODAS`: `Gate::define($h, fn (?\Illuminate\Contracts\Auth\Authenticatable $user, ?string $cajaId = null) => ...)`. La closure **ignora `$user`**: lee `app(ActorDeCaja::class)->actorId()`, devuelve `false` si es `null` o `''`, y si no, `app(AutorizaCaja::class)->puede($actorId, $h, $cajaId)`. Así la UI y Caja evalúan al mismo actor. `Gate::allows('caja.cobrar', 'caja-1')` entrega el `cajaId` al contrato.
- `src/Habilidades.php`: `final class Habilidades { public const TODAS = ['caja.abrir', 'caja.cerrar', 'caja.cobrar', 'caja.anular_cobro', 'caja.movimiento']; }`.
- `src/Contratos/AutorizaCaja.php`, interface: `puede(string $actorId, string $habilidad, ?string $cajaId = null): bool`. `$actorId` es el de `ActorDeCaja`, nunca el usuario web. `$cajaId` es la caja física de la operación (`null` si no hay una); la implementación por omisión lo ignora, la de una vertical puede restringir por caja.
- `src/Autorizacion/DenegarTodo.php` (devuelve `false`, ignora `$cajaId`): falla cerrado hasta que la vertical enlace la suya.
- `src/Contratos/ActorDeCaja.php`, interface: `actorId(): ?string` y `causante(): ?\Illuminate\Database\Eloquent\Model`. `null` significa «no hay actor identificable». El docblock exige `(string) causante()->getKey() === actorId()`, con clave entera.
- `src/Actor/ActorAutenticado.php`: implementación por omisión; `actorId()` devuelve `auth()->id()` convertido a `string`, o `null` si no hay usuario; `causante()` devuelve `auth()->user()` si es un `Model`, si no `null`. Es el único lugar de `caja` que toca `auth()`.
- `src/Contratos/RegistroDeCajas.php`, interface: `existe(string $caja): bool` y `nombre(string $caja): string`.
- `src/Contratos/Cobrable.php`, interface con `@phpstan-require-extends \Illuminate\Database\Eloquent\Model`:
  - `saldoPendiente(Naturaleza $naturaleza): Dinero`
  - `admiteCobro(TipoCobro $tipo, Naturaleza $naturaleza): bool`
  - `/** @return list<Medio> */ mediosPermitidos(): array`
- `src/Contratos/OrigenDeCargo.php`, interface (mismo namespace que `CuentaCorriente`, `Hefesto\Modulos\Caja\Contratos`):
  - `origenTipo(): string`
  - `origenId(): string`
  - El docblock dice que el par (`origenTipo`, `origenId`) identifica el cargo de forma única y estable, y que la cuenta corriente lo usa como clave de idempotencia. No depende de ningún modelo de caja.
- `src/Contratos/CuentaCorriente.php`, interface:
  - `cargar(string $clienteId, Dinero $monto, OrigenDeCargo $origen): void`
  - `abonar(string $clienteId, Dinero $monto, OrigenDeCargo $origen): void`
  - Sin binding por omisión. La implementación real es `Hefesto\Modulos\Clientes\CuentaCorriente\CuentaCorriente`, que enlaza `ClientesServiceProvider` con `bindIf` (plan `nucleo-clientes`, Tarea 2). El docblock del contrato lo dice, junto con la regla de idempotencia por (`$origen->origenTipo()`, `$origen->origenId()`) que aplica quien lo implemente.
- Enums en `src/Enums/` (string-backed):
  - `TipoCobro`: `abono`, `reembolso`, `anulacion`;
  - `Naturaleza`: `ingreso`, `custodia`;
  - `Medio`: `efectivo`, `transferencia`, `tarjeta_externa`, `credito_cliente`, `desconocido`;
  - `Origen`: `caja`, `importado`;
  - `EstadoSesion`: `abierta`, `cerrada` (derivado de `cerrada_en`);
  - `Direccion`: `ingreso`, `retiro`.
- Migraciones en `presets/modulos/caja/database/migrations/`:
  - `0001_create_caj_sesiones_table.php`:
    - columnas `ulid id`, `string tenant_id 64` indexado, `string caja 64`, `string abierta_por 64`, `string cerrada_por 64 nullable`, `bigInteger apertura`, `timestamp abierta_en`, `timestamp cerrada_en nullable`, `bigInteger esperado nullable`, `bigInteger contado nullable`, `bigInteger diferencia nullable`, timestamps;
    - índice `(tenant_id, caja, cerrada_en)`;
    - columna `string abierta_clave 64 nullable`, con el valor de `caja` mientras la sesión está abierta y `null` al cerrarla, y `unique(tenant_id, abierta_clave)`. Es la unicidad de sesión abierta en la base, portable a MariaDB, Postgres y SQLite: los NULL no chocan, así que las sesiones cerradas no cuentan. Si dos aperturas llegan a la vez, la segunda falla con `CajaYaAbierta`; la violación de unicidad se traduce a esa excepción (PC-2 de dev-30).
    - El estado de la sesión es `abierta` si `cerrada_en` es null y `cerrada` si no; `SesionCaja::estado(): EstadoSesion` lo deriva, sin columna mutable.
  - `0002_create_caj_cobros_table.php`:
    - columnas `ulid id`, `string tenant_id 64` indexado, `string destino_tipo`, `string destino_id 64`, `string tipo 16`, `smallInteger signo`, `string naturaleza 16`, `string medio 24`, `bigInteger monto`, `string referencia 191 nullable`, `string motivo 500 nullable`, `ulid cobro_anulado_id nullable`, `ulid sesion_caja_id nullable`, `string origen 16 default 'caja'`, `boolean fuera_de_cuadratura default false`, `string cliente_id 64 nullable`, `string cobrado_por 64 nullable` (obligatorio en las operaciones de origen `caja`; solo `importarCobro` lo admite nulo, porque corre sin usuario), `string clave_idempotencia 191` (la clave cruda recibida, sin prefijo), `timestamp ocurrio_en`, timestamps;
    - índices `(tenant_id, destino_tipo, destino_id)`, `(sesion_caja_id)` y `unique(cobro_anulado_id)` (se anula una sola vez).
  - `0003_create_caj_movimientos_table.php`: `ulid id`, `string tenant_id 64` indexado, `ulid sesion_caja_id`, `string direccion 8`, `bigInteger monto`, `string motivo 500`, `string registrado_por 64`, `string clave_idempotencia 191`, `timestamp ocurrio_en`, timestamps.
- Modelos en `src/Models/`:
  - `SesionCaja`, `Cobro` y `MovimientoCaja`, con `HasUlids` y `PerteneceATenant`;
  - `Cobro implements OrigenDeCargo`: `origenTipo()` = `'caja.cobro'` y `origenId()` = `(string) $this->getKey()`;
  - casts de `Dinero` en los montos y de enum en tipo, naturaleza, medio, origen y dirección;
  - `Cobro::destino(): MorphTo` (`destino_tipo`/`destino_id`);
  - `Cobro` y `MovimientoCaja` bloquean `updating` y `deleting` con `\LogicException('libro de caja inmutable')`, salvo en `SesionCaja` al cerrar.
- `src/Excepciones/`, todas `extends \DomainException`, con el mensaje en español entre comillas:
  - `CajaYaAbierta` («Ya hay una caja abierta»)
  - `CajaDesconocida` («La caja no está registrada»)
  - `CajaNoAbierta` («No hay una caja abierta»)
  - `PagoSuperaSaldo` («El pago supera el saldo»)
  - `ReembolsoSuperaLoPagado` («El reembolso supera lo pagado»)
  - `MedioNoPermitido`
  - `CobroNoAdmitido`
  - `ReferenciaObligatoria`
  - `PagosNoCuadran`
  - `CobroYaAnulado`
  - `MotivoObligatorio`
  - `CreditoNoDisponible`
  - `ActorDeCajaNoDisponible` (`extends \LogicException`, «No se pudo identificar a quien opera la caja»): `ActorDeCaja::actorId()` devolvió `null` o vacío en una operación que exige actor.
- `tests/Generador/Modulos/Caja/Arranque.php`:
  - `registrarAutoload()` llama a `\Tests\Generador\Modulos\Comun\Arranque::registrarAutoload()` y registra el PSR-4 `Hefesto\Modulos\Caja\` → `presets/modulos/caja/src/` en un `Composer\Autoload\ClassLoader` **propio y antepuesto** (`new ClassLoader(base_path('vendor'))`, `addPsr4`, `register(true)`), nunca en el de Composer, con el mismo comentario que `Comun\Arranque::registrarAutoload` (commit `374228d3`: `->throws(X::class)` de Pest hace que Composer recuerde la clase como inexistente). Idempotente con un `static bool`;
  - `preparar(bool $autorizaTodo = true)` registra `ComunServiceProvider` y `CajaServiceProvider`; después enlaza con `app()->instance` un `RegistroDeCajasDePrueba` y, si `$autorizaTodo`, un `AutorizaGrabadora` permisivo (con `false` deja el `DenegarTodo` del provider). Antes de migrar (y también cuando la tabla ya existe) llama a `\Tests\Generador\Modulos\Comun\Arranque::registrarFuncionesSqlite()` (de `nucleo-comun-r5`). Si no existe `caj_pruebas_cobrables`, corre `migrate:fresh --force` con `--path` = `database/migrations` (el esquema raíz **completo**, sin rama por motor), las migraciones de `comun`, los fixtures de `comun`, las migraciones de `caja` y `tests/Generador/Modulos/Caja/fixtures/migrations`. Si la migración falla: el único salto permitido es SQLite con `REGEXP_REPLACE` en el error (mismo texto que `Comun\Arranque::saltarSiSqliteSinRegexpReplace`); cualquier otro fallo lanza `\RuntimeException` con la salida. Abre la transacción y la revierte en `beforeApplicationDestroyed`, como `comun`;
  - `conUsuario(int $id = 1): void` hace `auth()->setUser((new \Illuminate\Foundation\Auth\User)->forceFill(['id' => $id]))`.
- Fixture `tests/Generador/Modulos/Caja/fixtures/migrations/0001_01_01_000100_create_caj_pruebas_cobrables_table.php`: `ulid id`, `string tenant_id 64`, `bigInteger total`, `string estado 16 default 'abierto'`, `json medios nullable`, timestamps.
- Fixtures de contratos en `tests/Generador/Modulos/Caja/Fixtures/`:
  - `RegistroDeCajasDePrueba` implementa `RegistroDeCajas`: conoce `caja-1` y `caja-2`;
  - `AutorizaGrabadora` implementa `AutorizaCaja`: `public bool $permite = true`, `public ?string $soloActor = null`, `/** @var list<array{string, ?string}> */ public array $llamadas = []`, `/** @var list<string> */ public array $actores = []`; cada `puede` agrega `[$habilidad, $cajaId]` a `$llamadas` y `$actorId` a `$actores`, y devuelve `$permite && ($soloActor === null || $actorId === $soloActor)`;
  - `ActorFijo` implementa `ActorDeCaja`: constructor `(?string $id, ?\Illuminate\Database\Eloquent\Model $causante = null)`; `actorId()` devuelve `$id` y `causante()` devuelve `$causante`. Fábrica `ActorFijo::usuario(string $id): self` = `new self($id, (new \Illuminate\Foundation\Auth\User)->forceFill(['id' => (int) $id]))`.
- `tests/Generador/Modulos/Caja/Fixtures/CobrableDePrueba.php`: `Model` con `HasUlids` y `PerteneceATenant`, tabla `caj_pruebas_cobrables`, que implementa `Cobrable`:
  - `saldoPendiente(n)` = `total − app(Caja::class)->pagadoNeto($this, n)` para `ingreso`;
  - para `custodia`, `PHP_INT_MAX` (la garantía no tiene tope en el fixture);
  - `admiteCobro`: abono solo si `estado === 'abierto'`; reembolso siempre;
  - `mediosPermitidos`: los de `medios`, o por omisión `[efectivo, transferencia, tarjeta_externa, credito_cliente]`.

### Test de aceptación — `tests/Generador/Modulos/Caja/EsqueletoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Contratos\ActorDeCaja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Contratos\Cobrable;
use Hefesto\Modulos\Caja\Contratos\CuentaCorriente;
use Hefesto\Modulos\Caja\Contratos\OrigenDeCargo;
use Hefesto\Modulos\Caja\Enums\Naturaleza;
use Hefesto\Modulos\Caja\Enums\TipoCobro;
use Hefesto\Modulos\Caja\Habilidades;
use Tests\Generador\Modulos\Caja\Fixtures\ActorFijo;
use Tests\Generador\Modulos\Caja\Fixtures\AutorizaGrabadora;
use Hefesto\Modulos\Caja\Models\Cobro;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar(autorizaTodo: false);
    Comun::conTenant('A');
    Arranque::conUsuario();
});

it('crea las tres tablas del libro de caja', function () {
    expect(Schema::hasTable('caj_sesiones'))->toBeTrue()
        ->and(Schema::hasTable('caj_cobros'))->toBeTrue()
        ->and(Schema::hasTable('caj_movimientos'))->toBeTrue()
        ->and(Schema::hasColumns('caj_cobros', ['signo', 'naturaleza', 'cobro_anulado_id', 'origen', 'fuera_de_cuadratura', 'cobrado_por']))->toBeTrue()
        ->and(Schema::hasColumns('caj_sesiones', ['abierta_por', 'cerrada_por']))->toBeTrue()
        ->and(Schema::hasColumn('caj_movimientos', 'registrado_por'))->toBeTrue();
});

it('la habilidad entrega el cajaId a AutorizaCaja y sin caja entrega null', function () {
    $aut = new AutorizaGrabadora;
    app()->instance(AutorizaCaja::class, $aut);
    expect(Gate::allows('caja.cobrar', 'caja-7'))->toBeTrue()
        ->and(Gate::allows('caja.cerrar'))->toBeTrue()
        ->and($aut->llamadas)->toBe([['caja.cobrar', 'caja-7'], ['caja.cerrar', null]]);
});

it('el actor por omisión sale del usuario autenticado y es null sin usuario', function () {
    expect(app(ActorDeCaja::class)->actorId())->toBe('1')
        ->and(app(ActorDeCaja::class)->causante()?->getKey())->toBe(1);
    auth()->logout();
    expect(app(ActorDeCaja::class)->actorId())->toBeNull()
        ->and(app(ActorDeCaja::class)->causante())->toBeNull();
});

it('el Gate evalúa al ActorDeCaja y no al usuario web', function () {
    $aut = new AutorizaGrabadora;
    $aut->soloActor = '7';
    app()->instance(AutorizaCaja::class, $aut);
    expect(auth()->id())->toBe(1)->and(Gate::allows('caja.abrir', 'caja-1'))->toBeFalse();
    app()->instance(ActorDeCaja::class, ActorFijo::usuario('7'));
    expect(Gate::allows('caja.abrir', 'caja-1'))->toBeTrue()->and($aut->actores)->toBe(['1', '7']);
});

it('ActorDeCaja y RegistroDeCajas tienen la firma esperada', function () {
    expect((string) (new ReflectionMethod(ActorDeCaja::class, 'actorId'))->getReturnType())->toBe('?string')
        ->and(array_map(fn (ReflectionParameter $p) => $p->getName().':'.$p->getType(), (new ReflectionMethod(AutorizaCaja::class, 'puede'))->getParameters()))
        ->toBe(['actorId:string', 'habilidad:string', 'cajaId:?string'])
        ->and((string) (new ReflectionMethod(ActorDeCaja::class, 'causante'))->getReturnType())->toBe('?Illuminate\Database\Eloquent\Model')
        ->and(interface_exists(\Hefesto\Modulos\Caja\Contratos\RegistroDeCajas::class))->toBeTrue();
});

it('declara las habilidades de caja y por omisión las niega todas', function () {
    foreach (Habilidades::TODAS as $h) {
        expect(Gate::has($h))->toBeTrue()->and(Gate::allows($h))->toBeFalse();
    }
});

it('la vertical concede habilidades enlazando su AutorizaCaja', function () {
    app()->instance(AutorizaCaja::class, new class implements AutorizaCaja {
        public function puede(string $actorId, string $h, ?string $cajaId = null): bool { return $h === 'caja.cobrar'; }
    });
    expect(Gate::allows('caja.cobrar'))->toBeTrue()->and(Gate::allows('caja.cerrar'))->toBeFalse();
});

it('los contratos tienen la firma que implementan clientes y documentos', function () {
    $firma = fn (string $clase, string $metodo): array => array_map(
        fn (ReflectionParameter $p) => $p->getName().':'.$p->getType(),
        (new ReflectionMethod($clase, $metodo))->getParameters(),
    );
    $cuenta = ['clienteId:string', 'monto:'.Dinero::class, 'origen:'.OrigenDeCargo::class];
    expect($firma(CuentaCorriente::class, 'cargar'))->toBe($cuenta)
        ->and($firma(CuentaCorriente::class, 'abonar'))->toBe($cuenta)
        ->and((string) (new ReflectionMethod(CuentaCorriente::class, 'cargar'))->getReturnType())->toBe('void')
        ->and((string) (new ReflectionMethod(CuentaCorriente::class, 'abonar'))->getReturnType())->toBe('void')
        ->and($firma(OrigenDeCargo::class, 'origenTipo'))->toBe([])
        ->and($firma(OrigenDeCargo::class, 'origenId'))->toBe([])
        ->and((string) (new ReflectionMethod(OrigenDeCargo::class, 'origenTipo'))->getReturnType())->toBe('string')
        ->and((string) (new ReflectionMethod(OrigenDeCargo::class, 'origenId'))->getReturnType())->toBe('string')
        ->and($firma(Cobrable::class, 'saldoPendiente'))->toBe(['naturaleza:'.Naturaleza::class])
        ->and($firma(Cobrable::class, 'admiteCobro'))->toBe(['tipo:'.TipoCobro::class, 'naturaleza:'.Naturaleza::class])
        ->and($firma(Cobrable::class, 'mediosPermitidos'))->toBe([]);
});

it('Cobro es un origen de cargo identificado por su tipo y su id', function () {
    $cobro = (new Cobro)->forceFill(['id' => '01ABC']);
    expect($cobro)->toBeInstanceOf(OrigenDeCargo::class)
        ->and($cobro->origenTipo())->toBe('caja.cobro')
        ->and($cobro->origenId())->toBe('01ABC');
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh nucleo-caja 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Caja/EsqueletoTest.php --fail-on-skipped --fail-on-incomplete'`
2. Implementar.
3. Verde: `bash $S/verificar.sh nucleo-caja 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Caja/EsqueletoTest.php --fail-on-skipped --fail-on-incomplete'`
4. `bash $S/verificar.sh nucleo-caja 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh nucleo-caja 1 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'`
6. Commit: `feat(caja): esqueleto del libro de caja, contratos Cobrable y CuentaCorriente, habilidades que fallan cerradas`.

## Tarea 2 — Sesiones de caja y movimientos manuales

**Archivos:**
- `src/Caja.php`. Todas las operaciones validan su motivo o monto, y van con `Idempotencia` y una transacción. Tres ayudantes privados, usados por **todas** las operaciones de Caja (también las de las Tareas 3 y 4):
  - `autorizar(string $habilidad, ?string $cajaId): string`: resuelve primero `actor()` y llama a `app(AutorizaCaja::class)->puede($actorId, $habilidad, $cajaId)` **directamente** (no `Gate::allows`, que mira al usuario web); si devuelve `false`, `\Illuminate\Auth\Access\AuthorizationException`. Devuelve el actorId autorizado, que es el que se registra. Va **primero**, antes de cualquier lectura o escritura. Pasa el `cajaId` de la operación a `AutorizaCaja`: `abrirSesion` → `caja.abrir`, `cerrarSesion` → `caja.cerrar`, `movimientoManual` → `caja.movimiento`, cada una con su `$caja`;
  - `actor(): string`: `app(ActorDeCaja::class)->actorId()`, resuelto en cada llamada (el singleton `Caja` no lo guarda); si devuelve `null` o `''`, `ActorDeCajaNoDisponible` (falla cerrado). También exige `causante()` no nulo con `(string) getKey() === actorId`; si no, `ActorDeCajaNoDisponible`. Caja **nunca** llama a `auth()` fuera de `ActorAutenticado`. Lo llama `autorizar`, antes de escribir;
  - `auditar(string $op, array $propiedades): void`: `activity()->causedBy(app(ActorDeCaja::class)->causante())->withProperties($propiedades + ['actor' => <actorId>])->log("caja.{$op}")`. Todas las operaciones con actor auditan por aquí; `importarCobro` audita sin `causedBy`;
  - `claveSolicitud(string $op, string $claveRecibida): string` = `"caja.{$op}:{$claveRecibida}"`. Es la clave que se pasa a `Idempotencia::ejecutar`. Las `op` son `abrir`, `cerrar`, `movimiento`, `cobrar`, `reembolsar`, `anular` e `importar`. La clave cruda recibida es la que se guarda en `clave_idempotencia` de las tablas de caja. Si el prefijo la lleva sobre 191 caracteres, `\InvalidArgumentException`.
  - `abrirSesion(string $caja, Dinero $apertura, string $claveIdempotencia): SesionCaja`:
    - `$actor = autorizar('caja.abrir', $caja)` (sin actor o sin causante coherente: `ActorDeCajaNoDisponible`, que extiende `\LogicException`; actor sin permiso: `AuthorizationException`);
    - la caja debe existir en `RegistroDeCajas` (`app()->bound` y `existe`); si no, `CajaDesconocida`;
    - `apertura` no puede ser negativa;
    - si ya hay una sesión de esa caja con `cerrada_en` null en el tenant (con `lockForUpdate`), lanza `CajaYaAbierta`;
    - guarda `abierta_por = actor()`, `abierta_clave = $caja` y `abierta_en = now()`.
  - `sesionAbierta(string $caja): ?SesionCaja`.
  - `movimientoManual(string $caja, Direccion $direccion, Dinero $monto, string $motivo, string $claveIdempotencia): MovimientoCaja`:
    - `monto` debe ser > 0;
    - `motivo` sin espacios no puede quedar vacío (`MotivoObligatorio`);
    - exige la sesión abierta de esa caja (`CajaNoAbierta`);
    - guarda `registrado_por = actor()`.
  - `esperado(SesionCaja $s): Dinero` = `apertura` + Σ `signo·monto` de los cobros con `sesion_caja_id = s` y `medio = efectivo` (cualquier naturaleza y origen `caja`) + Σ ingresos − Σ retiros de `caj_movimientos` de la sesión.
  - `cerrarSesion(string $caja, Dinero $contado, string $claveIdempotencia): SesionCaja`:
    - exige la sesión abierta;
    - calcula `esperado`, guarda `contado`, `diferencia = contado − esperado`, `cerrada_por = actor()`, `abierta_clave = null` y `cerrada_en = now()`;
    - cierra siempre de inmediato, sea cual sea la diferencia: el estado `en_cierre` (cierre ciego con diferencia sobre el umbral que pasa a un supervisor) lo lleva el POS, no Caja (ver «Fuera de alcance»);
    - si la sesión ya está cerrada, no se puede cerrar de nuevo: `CajaNoAbierta`.

### Test de aceptación — `tests/Generador/Modulos/Caja/SesionDeCajaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Enums\Direccion;
use Hefesto\Modulos\Caja\Excepciones\ActorDeCajaNoDisponible;
use Hefesto\Modulos\Caja\Excepciones\CajaNoAbierta;
use Hefesto\Modulos\Caja\Enums\EstadoSesion;
use Hefesto\Modulos\Caja\Excepciones\CajaDesconocida;
use Hefesto\Modulos\Caja\Excepciones\CajaYaAbierta;
use Hefesto\Modulos\Caja\Models\SesionCaja;
use Hefesto\Modulos\Caja\Excepciones\MotivoObligatorio;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
});

it('abre una sola sesión por caja física', function () {
    $c = app(Caja::class);
    $s = $c->abrirSesion('caja-1', Dinero::clp(10000), 'a1');
    expect($s->apertura->clp)->toBe(10000)->and($c->sesionAbierta('caja-1')?->id)->toBe($s->id);
    $c->abrirSesion('caja-2', Dinero::clp(0), 'a2'); // otra caja física sí puede
    $c->abrirSesion('caja-1', Dinero::clp(5000), 'a3');
})->throws(CajaYaAbierta::class, 'Ya hay una caja abierta');

it('la unicidad de sesión abierta también la impone la base', function () {
    app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    // Inserción directa, sin pasar por el servicio: simula la carrera entre dos aperturas.
    SesionCaja::query()->create(['caja' => 'caja-1', 'abierta_clave' => 'caja-1', 'abierta_por' => 'u2', 'apertura' => 0, 'abierta_en' => now()]);
})->throws(\Illuminate\Database\UniqueConstraintViolationException::class);

it('cerrar libera la clave y permite reabrir la misma caja', function () {
    $c = app(Caja::class);
    $c->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $c->cerrarSesion('caja-1', Dinero::clp(0), 'c1');
    expect($c->abrirSesion('caja-1', Dinero::clp(0), 'a2')->estado())->toBe(EstadoSesion::Abierta);
});

it('una caja que el registro no conoce no se abre', function () {
    app(Caja::class)->abrirSesion('caja-fantasma', Dinero::clp(0), 'a1');
})->throws(CajaDesconocida::class);

it('los movimientos manuales mueven el esperado y exigen motivo', function () {
    $c = app(Caja::class);
    $s = $c->abrirSesion('caja-1', Dinero::clp(10000), 'a1');
    $c->movimientoManual('caja-1', Direccion::Ingreso, Dinero::clp(500), 'sencillo', 'm1');
    $c->movimientoManual('caja-1', Direccion::Retiro, Dinero::clp(1000), 'pago de flete', 'm2');
    expect($c->esperado($s)->clp)->toBe(9500);
    $c->movimientoManual('caja-1', Direccion::Retiro, Dinero::clp(1), '   ', 'm3');
})->throws(MotivoObligatorio::class);

it('un movimiento sin caja abierta falla', function () {
    app(Caja::class)->movimientoManual('caja-9', Direccion::Ingreso, Dinero::clp(1), 'x', 'm1');
})->throws(CajaNoAbierta::class, 'No hay una caja abierta');

it('el cierre guarda esperado, contado y diferencia, y no se cierra dos veces', function () {
    $c = app(Caja::class);
    $c->abrirSesion('caja-1', Dinero::clp(10000), 'a1');
    $cerrada = $c->cerrarSesion('caja-1', Dinero::clp(9900), 'c1');
    expect($cerrada->esperado->clp)->toBe(10000)->and($cerrada->contado->clp)->toBe(9900)
        ->and($cerrada->diferencia->clp)->toBe(-100)->and($cerrada->cerrada_en)->not->toBeNull()
        ->and($c->sesionAbierta('caja-1'))->toBeNull();
    $c->cerrarSesion('caja-1', Dinero::clp(1), 'c2');
})->throws(CajaNoAbierta::class);

it('la misma clave de idempotencia no abre dos sesiones', function () {
    $c = app(Caja::class);
    $a = $c->abrirSesion('caja-1', Dinero::clp(100), 'a1');
    $b = $c->abrirSesion('caja-1', Dinero::clp(100), 'a1');
    expect($b->id)->toBe($a->id);
});

it('sin usuario autenticado no se abre caja', function () {
    auth()->logout();
    app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1');
})->throws(ActorDeCajaNoDisponible::class);
```

### Test de aceptación — `tests/Generador/Modulos/Caja/ActorYAutorizacionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\ActorDeCaja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Enums\Direccion;
use Hefesto\Modulos\Caja\Excepciones\ActorDeCajaNoDisponible;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\ActorFijo;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
});

it('Caja pasa a AutorizaCaja el cajaId correcto en abrir, movimiento y cerrar', function () {
    $aut = app(AutorizaCaja::class);
    $c = app(Caja::class);
    $c->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $c->movimientoManual('caja-1', Direccion::Ingreso, Dinero::clp(1), 'sencillo', 'm1');
    $c->cerrarSesion('caja-1', Dinero::clp(1), 'c1');
    $c->abrirSesion('caja-2', Dinero::clp(0), 'a2');
    expect($aut->llamadas)->toBe([
        ['caja.abrir', 'caja-1'], ['caja.movimiento', 'caja-1'], ['caja.cerrar', 'caja-1'], ['caja.abrir', 'caja-2'],
    ]);
});

it('una autorización denegada impide la operación y no deja rastro', function () {
    app(AutorizaCaja::class)->permite = false;
    expect(fn () => app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1'))->toThrow(AuthorizationException::class);
    expect(DB::table('caj_sesiones')->count())->toBe(0)->and(DB::table('com_solicitudes')->count())->toBe(0);
});

it('el actor sale de ActorDeCaja aunque el usuario web sea otro', function () {
    app()->instance(ActorDeCaja::class, ActorFijo::usuario('77'));
    expect(auth()->id())->toBe(1);
    $c = app(Caja::class);
    $s = $c->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $m = $c->movimientoManual('caja-1', Direccion::Ingreso, Dinero::clp(1), 'sencillo', 'm1');
    $cerrada = $c->cerrarSesion('caja-1', Dinero::clp(1), 'c1');
    expect($s->abierta_por)->toBe('77')
        ->and($m->registrado_por)->toBe('77')
        ->and($cerrada->cerrada_por)->toBe('77');
});

it('se autoriza al ActorDeCaja: el usuario web con permiso no alcanza si el actor no lo tiene', function () {
    $aut = app(AutorizaCaja::class);
    $aut->soloActor = '1';
    app()->instance(ActorDeCaja::class, ActorFijo::usuario('2'));
    expect(auth()->id())->toBe(1);
    expect(fn () => app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1'))->toThrow(AuthorizationException::class);
    expect(DB::table('caj_sesiones')->count())->toBe(0)->and($aut->actores)->toBe(['2']);
    $aut->soloActor = '2';
    expect(app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a2')->abierta_por)->toBe('2');
});

it('la auditoría de caja tiene como causante al ActorDeCaja, no al usuario web', function () {
    app()->instance(ActorDeCaja::class, ActorFijo::usuario('77'));
    app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $fila = DB::table('activity_log')->where('description', 'caja.abrir')->latest('id')->first();
    expect($fila)->not->toBeNull()
        ->and((string) $fila->causer_id)->toBe('77')
        ->and($fila->causer_type)->toBe((new \Illuminate\Foundation\Auth\User)->getMorphClass())
        ->and($fila->properties)->toContain('"actor":"77"');
});

it('un causante ausente o con otra clave que el actor falla cerrado sin escribir', function () {
    app()->instance(ActorDeCaja::class, new ActorFijo('77'));
    expect(fn () => app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1'))->toThrow(ActorDeCajaNoDisponible::class);
    app()->instance(ActorDeCaja::class, new ActorFijo('77', (new \Illuminate\Foundation\Auth\User)->forceFill(['id' => 78])));
    expect(fn () => app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a2'))->toThrow(ActorDeCajaNoDisponible::class);
    expect(DB::table('caj_sesiones')->count())->toBe(0)->and(DB::table('activity_log')->where('description', 'like', 'caja.%')->count())->toBe(0);
});

it('si actorId() es null la operación falla cerrada y no escribe nada', function () {
    app()->instance(ActorDeCaja::class, new ActorFijo(null));
    expect(fn () => app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'a1'))->toThrow(ActorDeCajaNoDisponible::class);
    expect(DB::table('caj_sesiones')->count())->toBe(0);
});

it('Caja guarda su clave con el prefijo caja.<op>: y no choca con la de una capa externa', function () {
    DB::table('com_solicitudes')->insert([
        'id' => (string) Str::ulid(), 'tenant_id' => 'A', 'clave' => 'pos.abrir:K1', 'huella' => str_repeat('0', 64),
        'resultado' => '{}', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $s = app(Caja::class)->abrirSesion('caja-1', Dinero::clp(0), 'K1');
    expect($s->caja)->toBe('caja-1')
        ->and(DB::table('com_solicitudes')->where('clave', 'caja.abrir:K1')->count())->toBe(1)
        ->and(DB::table('com_solicitudes')->where('clave', 'pos.abrir:K1')->count())->toBe(1);
});
```

### Pasos
Rojo, verde, PHPStan completo y Pint, como en la Tarea 1, con `verificar.sh nucleo-caja 2` sobre `SesionDeCajaTest.php` y `ActorYAutorizacionTest.php` (los dos archivos en el mismo comando). Commit: `feat(caja): sesiones de caja con cuadratura de efectivo y movimientos manuales con motivo`.

## Tarea 3 — Cobros: abono, pago mixto, vuelto, medios y efectivo sin sesión

**Archivos:**
- `src/Solicitudes/PagoSolicitado.php`, `final readonly`: `Medio $medio`, `Dinero $monto`, `?string $referencia = null`.
- `src/Solicitudes/SolicitudDeCobro.php`, `final readonly`:
  - `Cobrable $destino`, `Dinero $monto`;
  - `/** @var list<PagoSolicitado> */ array $pagos`;
  - `string $claveIdempotencia`, `?string $caja = null`, `Naturaleza $naturaleza = Naturaleza::Ingreso`;
  - `?Dinero $efectivoRecibido = null`, `?string $clienteId = null`.
- `src/Solicitudes/ResultadoCobro.php`, `final readonly`: `/** @var list<Cobro> */ array $cobros`, `Dinero $vuelto`.
- `Caja::cobrar(SolicitudDeCobro $s): ResultadoCobro`. Antes de validar: `autorizar('caja.cobrar', $s->caja)` (el `cajaId` es el de la solicitud; en un cobro en efectivo siempre es la caja de la sesión) y `actor()`. Valida en este orden:
  0. Las dos de arriba (autorización y actor, con los ayudantes de la Tarea 2).
  1. `monto` > 0 y `pagos` no vacío. Si no, `\InvalidArgumentException`.
  2. `Checkout::checkPayments($s->monto->clp, array_map(fn ($p) => $p->monto->clp, $s->pagos))`. Si lanza `PaymentMismatch`, `PagosNoCuadran`.
  3. Cada `medio` debe estar en `destino->mediosPermitidos()`, y `desconocido` nunca vale aquí. Si no, `MedioNoPermitido`.
  4. Todo pago que no sea en efectivo lleva `referencia` con texto. Si no, `ReferenciaObligatoria`.
  5. `destino->admiteCobro(TipoCobro::Abono, naturaleza)`. Si no, `CobroNoAdmitido`.
  6. Con el destino tomado con `lockForUpdate` (`$destino->newQuery()->lockForUpdate()->findOrFail($destino->getKey())`), `monto ≤ saldoPendiente(naturaleza)`. Si no, `PagoSuperaSaldo`.
  7. **Efectivo**:
     - si la clase del destino está en `config('caja.efectivo_sin_sesion')`, el cobro queda con `sesion_caja_id` null y `fuera_de_cuadratura = true`;
     - si no, exige `sesionAbierta($s->caja)` (`CajaNoAbierta` si `caja` es null o no tiene sesión abierta);
     - el vuelto es `Checkout::changeDue(Σ efectivo, efectivoRecibido ?? Σ efectivo)`. `InsufficientPayment` se traduce a `PagosNoCuadran`.
  8. **`credito_cliente`**: exige `clienteId` y que `CuentaCorriente` esté enlazada (`app()->bound(...)`); si no, `CreditoNoDisponible`. Después de crear el cobro llama a `cargar($clienteId, $monto, $cobro)` (el `Cobro` es el `OrigenDeCargo`: `'caja.cobro'` + su id), en la misma transacción. Si `cargar` lanza, no queda nada.
  9. Crea un `Cobro` por pago (`tipo = abono`, `signo = +1`, `origen = caja`, `ocurrio_en = now()`, y `cliente_id = $s->clienteId` cuando el medio es `credito_cliente`, para poder revertirlo después, y `cobrado_por = actor()`), todo dentro de `Idempotencia::ejecutar(claveSolicitud('cobrar', $s->claveIdempotencia), entrada, op)`. La `op` devuelve `['cobros' => [ids], 'vuelto' => int]`, y el resultado se rearma desde los ids.
- `Caja::pagadoNeto(Cobrable $c, Naturaleza $n = Naturaleza::Ingreso): Dinero` = Σ `signo·monto` de los cobros del destino con esa naturaleza (incluye importados).

### Test de aceptación — `tests/Generador/Modulos/Caja/CobroTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\ActorDeCaja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Excepciones\ActorDeCajaNoDisponible;
use Hefesto\Modulos\Caja\Excepciones\CajaNoAbierta;
use Hefesto\Modulos\Caja\Excepciones\CobroNoAdmitido;
use Hefesto\Modulos\Caja\Excepciones\MedioNoPermitido;
use Hefesto\Modulos\Caja\Excepciones\PagoSuperaSaldo;
use Hefesto\Modulos\Caja\Excepciones\PagosNoCuadran;
use Hefesto\Modulos\Caja\Excepciones\ReferenciaObligatoria;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\ActorFijo;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

function cobro(CobrableDePrueba $d, int $monto, array $pagos, string $clave, ?int $recibido = null): SolicitudDeCobro
{
    return new SolicitudDeCobro(destino: $d, monto: Dinero::clp($monto), pagos: $pagos, claveIdempotencia: $clave,
        caja: 'caja-1', efectivoRecibido: $recibido === null ? null : Dinero::clp($recibido));
}

function efectivo(int $m): PagoSolicitado { return new PagoSolicitado(Medio::Efectivo, Dinero::clp($m)); }

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
    $this->caja = app(Caja::class);
    $this->venta = CobrableDePrueba::create(['total' => 3000]);
});

it('cobra en efectivo con vuelto y lo suma al esperado', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(10000), 'a1');
    $r = $this->caja->cobrar(cobro($this->venta, 3000, [efectivo(3000)], 'v1', 4000));
    expect($r->vuelto->clp)->toBe(1000)->and($r->cobros)->toHaveCount(1)
        ->and($this->caja->esperado($s)->clp)->toBe(13000)
        ->and($this->caja->pagadoNeto($this->venta)->clp)->toBe(3000);
});

it('pago mixto: los pagos deben sumar el monto y solo el efectivo entra al esperado', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $this->caja->cobrar(cobro($this->venta, 3000, [efectivo(1000), new PagoSolicitado(Medio::Transferencia, Dinero::clp(2000), 'TRX-1')], 'v1'));
    expect($this->caja->esperado($s)->clp)->toBe(1000)->and($this->caja->pagadoNeto($this->venta)->clp)->toBe(3000);
    $this->caja->cobrar(cobro(CobrableDePrueba::create(['total' => 5000]), 5000, [efectivo(1000), efectivo(1000)], 'v2'));
})->throws(PagosNoCuadran::class);

it('el pago no puede superar el saldo', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $this->caja->cobrar(cobro($this->venta, 2000, [efectivo(2000)], 'v1'));
    $this->caja->cobrar(cobro($this->venta, 1001, [efectivo(1001)], 'v2'));
})->throws(PagoSuperaSaldo::class, 'El pago supera el saldo');

it('un pago que no es en efectivo exige referencia', function () {
    $this->caja->cobrar(cobro($this->venta, 100, [new PagoSolicitado(Medio::Transferencia, Dinero::clp(100))], 'v1'));
})->throws(ReferenciaObligatoria::class);

it('solo acepta los medios que permite el destino, y nunca desconocido', function () {
    $d = CobrableDePrueba::create(['total' => 100, 'medios' => ['transferencia']]);
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $this->caja->cobrar(cobro($d, 100, [efectivo(100)], 'v1'));
})->throws(MedioNoPermitido::class);

it('el destino decide si admite cobro', function () {
    $d = CobrableDePrueba::create(['total' => 100, 'estado' => 'anulado']);
    $this->caja->cobrar(cobro($d, 100, [new PagoSolicitado(Medio::Transferencia, Dinero::clp(100), 'T')], 'v1'));
})->throws(CobroNoAdmitido::class);

it('el efectivo exige caja abierta salvo destinos configurados', function () {
    expect(fn () => $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'v1')))
        ->toThrow(CajaNoAbierta::class);
    config(['caja.efectivo_sin_sesion' => [CobrableDePrueba::class]]);
    $r = $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'v2'));
    expect($r->cobros[0]->sesion_caja_id)->toBeNull()->and($r->cobros[0]->fuera_de_cuadratura)->toBeTrue();
});

it('la misma clave no cobra dos veces', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $a = $this->caja->cobrar(cobro($this->venta, 3000, [efectivo(3000)], 'v1'));
    $b = $this->caja->cobrar(cobro($this->venta, 3000, [efectivo(3000)], 'v1'));
    expect($b->cobros[0]->id)->toBe($a->cobros[0]->id)->and(DB::table('caj_cobros')->count())->toBe(1);
});

it('el libro no se edita: un cobro guardado no se puede modificar ni borrar', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $c = $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'v1'))->cobros[0];
    expect(fn () => $c->update(['monto' => Dinero::clp(1)]))->toThrow(LogicException::class)
        ->and(fn () => $c->delete())->toThrow(LogicException::class);
});

it('la auditoría registra el cobro sin la referencia', function () {
    $this->caja->cobrar(cobro($this->venta, 100, [new PagoSolicitado(Medio::Transferencia, Dinero::clp(100), 'TRX-SECRETA-77')], 'v1'));
    $props = DB::table('activity_log')->where('description', 'caja.cobro')->latest('id')->value('properties');
    expect($props)->toContain('transferencia')->not->toContain('TRX-SECRETA-77');
});

it('el cobro en efectivo pasa a AutorizaCaja la caja de la solicitud', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $aut = app(AutorizaCaja::class);
    $aut->llamadas = [];
    $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'v1'));
    expect($aut->llamadas)->toBe([['caja.cobrar', 'caja-1']]);
});

it('el cobro lleva como cobrado_por el actor de ActorDeCaja, no el usuario web', function () {
    app()->instance(ActorDeCaja::class, ActorFijo::usuario('77'));
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $c = $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'v1'))->cobros[0];
    expect(auth()->id())->toBe(1)->and($c->cobrado_por)->toBe('77');
});

it('sin actor el cobro falla cerrado y no escribe nada', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    app()->instance(ActorDeCaja::class, new ActorFijo(null));
    expect(fn () => $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'v1')))->toThrow(ActorDeCajaNoDisponible::class);
    expect(DB::table('caj_cobros')->count())->toBe(0);
});

it('la misma clave cruda de una capa externa no bloquea el cobro de Caja', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    DB::table('com_solicitudes')->insert([
        'id' => (string) Str::ulid(), 'tenant_id' => 'A', 'clave' => 'pos.cobrar:K1', 'huella' => str_repeat('0', 64),
        'resultado' => '{}', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $r = $this->caja->cobrar(cobro($this->venta, 100, [efectivo(100)], 'K1'));
    expect($r->cobros)->toHaveCount(1)
        ->and(DB::table('com_solicitudes')->where('clave', 'caja.cobrar:K1')->count())->toBe(1)
        ->and(DB::table('com_solicitudes')->where('clave', 'pos.cobrar:K1')->count())->toBe(1);
});
```

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-caja 3` sobre `CobroTest.php`. Commit: `feat(caja): cobros con pago mixto, vuelto, medios por destino y saldo bajo bloqueo`.

## Tarea 4 — Reembolsos, anulaciones, custodia, importados y la cuadratura de §9

**Archivos:**
- `src/Solicitudes/SolicitudDeReembolso.php`, `final readonly`: `Cobrable $destino`, `Dinero $monto`, `Medio $medio`, `?string $referencia`, `string $motivo`, `string $claveIdempotencia`, `?string $caja = null`, `Naturaleza $naturaleza = Naturaleza::Ingreso`, `?string $clienteId = null` (obligatorio si el medio es `credito_cliente`).
- `src/ReversoDeCargo.php`, `final readonly class ReversoDeCargo implements OrigenDeCargo`: constructor `(string $id)`; `origenTipo()` = `'caja.reverso'`, `origenId()` = `$id`, que es el id (ULID de 26 caracteres) de la anulación o del reembolso que revierte. Es el origen con el que se revierte un cargo.
- `src/Excepciones/AbonoSuperaElSaldo.php`, interface que extiende `\Throwable` (marcador): la implementa la excepción de la cuenta corriente real cuando un abono supera lo adeudado (`AbonoMayorQueSaldo` de `clientes`, Tarea 2). Así caja la reconoce sin depender de `clientes`.
- `src/Excepciones/CargoYaPagado.php`, `extends \DomainException`, mensaje «El cliente ya pagó este cargo; registre un reembolso en dinero». Envuelve a la excepción original (`previous`).
- Regla común de esta tarea: `reembolsar` y `anularCobro` hacen `autorizar` y `actor()` como `cobrar` (`reembolsar` → `caja.cobrar` con `$s->caja`; `anularCobro` → `caja.anular_cobro` con `$caja`), guardan `cobrado_por = actor()` en la fila nueva, y pasan a `Idempotencia::ejecutar` la clave `claveSolicitud('reembolsar'|'anular'|'importar', $clave)`. `importarCobro` no autoriza ni exige actor (corre sin usuario, es una migración): `cobrado_por = actor` solo si `ActorDeCaja::actorId()` lo da, si no `null`.
- `Caja::reembolsar(SolicitudDeReembolso $s): Cobro`:
  - aplica las mismas reglas de medio, referencia y efectivo/sesión que el cobro, y además motivo obligatorio;
  - exige `admiteCobro(TipoCobro::Reembolso, n)`;
  - `monto ≤ pagadoNeto(destino, n)`, si no `ReembolsoSuperaLoPagado`;
  - crea el cobro con `tipo = reembolso` y `signo = −1` (y `cliente_id = $s->clienteId` si el medio es `credito_cliente`);
  - **Reverso del crédito:** si el medio es `credito_cliente`, exige `clienteId` y `CuentaCorriente` enlazada (`app()->bound(...)`); si falta alguno, `CreditoNoDisponible` antes de escribir nada (falla cerrado). Después de crear el cobro llama a `CuentaCorriente::abonar($clienteId, $monto, new ReversoDeCargo($reembolso->id))`, por el monto reembolsado y en la misma transacción. Si `abonar` lanza, no queda nada; si lo que lanza es un `AbonoSuperaElSaldo` (el cliente ya pagó), se envuelve en `CargoYaPagado`. Es idempotente por (`origenTipo`, `origenId`), y además por la clave de idempotencia de la solicitud.
- `Caja::anularCobro(Cobro $cobro, string $motivo, string $claveIdempotencia, ?string $caja = null): Cobro`:
  - motivo obligatorio;
  - una anulación no se anula (`\DomainException`);
  - si el cobro ya tiene una anulación, `CobroYaAnulado` (también lo respalda `unique(cobro_anulado_id)`);
  - si el anulado era en efectivo de origen `caja`, exige la sesión abierta de `caja` y la nueva fila queda en esa sesión;
  - crea `tipo = anulacion` con el mismo medio, naturaleza, monto, destino y `cliente_id`, `signo = −anulado.signo` y `cobro_anulado_id`;
  - **Reverso del crédito:** si el anulado usó `credito_cliente`, exige `CuentaCorriente` enlazada (si no, `CreditoNoDisponible` antes de escribir nada, falla cerrado) y, después de crear la anulación y en la misma transacción, revierte el monto completo del anulado con `new ReversoDeCargo($anulacion->id)`:
    - anulado de `tipo = abono` → `CuentaCorriente::abonar($anulado->cliente_id, $anulado->monto, …)`;
    - anulado de `tipo = reembolso` → `CuentaCorriente::cargar(…)` (se deshace el abono que hizo el reembolso).
    - Si el abono supera lo adeudado (el cliente ya pagó ese cargo), la excepción `AbonoSuperaElSaldo` se envuelve en `CargoYaPagado` («El cliente ya pagó este cargo; registre un reembolso en dinero») y no queda anulación. Cualquier otra excepción de la cuenta se propaga tal cual, también sin anulación.
- El origen del reverso es siempre `('caja.reverso', id de la fila de anulación o reembolso)`: único por construcción y de 26 caracteres.
- `tests/Generador/Modulos/Caja/Fixtures/CuentaCorrienteFalsa.php` (se crea aquí; la Tarea 5 la reutiliza):
  - implementa `CuentaCorriente` (con `OrigenDeCargo`);
  - `/** @var list<array{string,int,string}> */ public array $cargos` y `$abonos` (clienteId, monto, `origenId`);
  - ignora una repetición del mismo par (`origenTipo`, `origenId`), como hace la cuenta real;
  - `saldo(string $clienteId): int` = Σ cargos − Σ abonos;
  - `public bool $rechazaAbonos = false`: si es true, `abonar` lanza `AbonoRechazadoDePrueba`;
  - `tests/Generador/Modulos/Caja/Fixtures/AbonoRechazadoDePrueba.php`: `extends \DomainException implements AbonoSuperaElSaldo`, mensaje «Abono mayor que el saldo»;
  - `public int $limite = 10000`: lanza `\DomainException('Límite de crédito excedido')` si un cargo dejaría el saldo del cliente sobre `$limite`.
- `Caja::importarCobro(Cobrable $destino, TipoCobro $tipo, Dinero $monto, Medio $medio, ?string $referencia, Naturaleza $naturaleza, \DateTimeInterface $ocurrioEn, string $claveIdempotencia): Cobro`:
  - `origen = importado`, `sesion_caja_id` null, `fuera_de_cuadratura = true`;
  - admite `Medio::Desconocido`;
  - no valida saldo, porque el estado histórico manda;
  - solo acepta `abono` o `reembolso`.
- `Caja::ingresosDeSesion(SesionCaja $s): Dinero` = Σ `signo·monto` de los cobros de la sesión con naturaleza `ingreso`, en cualquier medio. La custodia queda fuera.

### Test de aceptación — `tests/Generador/Modulos/Caja/CuadraturaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\ActorDeCaja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Enums\Direccion;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Enums\Naturaleza;
use Hefesto\Modulos\Caja\Enums\TipoCobro;
use Hefesto\Modulos\Caja\Excepciones\CobroYaAnulado;
use Hefesto\Modulos\Caja\Excepciones\PagoSuperaSaldo;
use Hefesto\Modulos\Caja\Excepciones\ReembolsoSuperaLoPagado;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeReembolso;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\ActorFijo;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
    $this->caja = app(Caja::class);
});

function pagar(Caja $caja, CobrableDePrueba $d, int $monto, Medio $medio, string $clave, Naturaleza $n = Naturaleza::Ingreso, ?int $recibido = null)
{
    return $caja->cobrar(new SolicitudDeCobro(destino: $d, monto: Dinero::clp($monto),
        pagos: [new PagoSolicitado($medio, Dinero::clp($monto), $medio === Medio::Efectivo ? null : 'REF')],
        claveIdempotencia: $clave, caja: 'caja-1', naturaleza: $n,
        efectivoRecibido: $recibido === null ? null : Dinero::clp($recibido)));
}

it('cuadratura de §9: 10000 → venta 3000 (vuelto 1000) → 13000 → anulación → 10000 → abono fiado 500 → 10500 → retiro 1000 → 9500 → contado 9400 = −100', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(10000), 'a1');
    $venta = CobrableDePrueba::create(['total' => 3000]);
    $r = pagar($this->caja, $venta, 3000, Medio::Efectivo, 'v1', recibido: 4000);
    expect($r->vuelto->clp)->toBe(1000)->and($this->caja->esperado($s)->clp)->toBe(13000);

    $this->caja->anularCobro($r->cobros[0], 'venta mal ingresada', 'x1', 'caja-1');
    expect($this->caja->esperado($s)->clp)->toBe(10000)->and($this->caja->pagadoNeto($venta)->clp)->toBe(0);

    // Abono en efectivo a la deuda fiada de 1590 (POS pos.test.mjs:12-13): entra al esperado.
    $deuda = CobrableDePrueba::create(['total' => 1590]);
    pagar($this->caja, $deuda, 500, Medio::Efectivo, 'ab1');
    expect($this->caja->esperado($s)->clp)->toBe(10500)->and($deuda->saldoPendiente(Naturaleza::Ingreso)->clp)->toBe(1090);
    expect(fn () => pagar($this->caja, $deuda, 2000, Medio::Efectivo, 'ab2'))->toThrow(PagoSuperaSaldo::class);

    $this->caja->movimientoManual('caja-1', Direccion::Retiro, Dinero::clp(1000), 'retiro a bóveda', 'm2');
    expect($this->caja->esperado($s)->clp)->toBe(9500);

    $cerrada = $this->caja->cerrarSesion('caja-1', Dinero::clp(9400), 'c1');
    expect($cerrada->diferencia->clp)->toBe(-100);
});

it('un cobro por transferencia no entra al esperado', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(1000), 'a1');
    pagar($this->caja, CobrableDePrueba::create(['total' => 2000]), 2000, Medio::Transferencia, 'v1');
    expect($this->caja->esperado($s)->clp)->toBe(1000);
});

it('el reembolso no puede superar lo pagado: 5001 sobre 5000 falla', function () {
    $d = CobrableDePrueba::create(['total' => 5000]);
    pagar($this->caja, $d, 5000, Medio::Transferencia, 'v1');
    $this->caja->reembolsar(new SolicitudDeReembolso($d, Dinero::clp(5001), Medio::Transferencia, 'REF', 'devolución', 'r1'));
})->throws(ReembolsoSuperaLoPagado::class, 'El reembolso supera lo pagado');

it('un reembolso válido baja lo pagado y, si es en efectivo, el esperado', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $d = CobrableDePrueba::create(['total' => 5000]);
    pagar($this->caja, $d, 5000, Medio::Efectivo, 'v1');
    $this->caja->reembolsar(new SolicitudDeReembolso($d, Dinero::clp(2000), Medio::Efectivo, null, 'devolución parcial', 'r1', 'caja-1'));
    expect($this->caja->pagadoNeto($d)->clp)->toBe(3000)->and($this->caja->esperado($s)->clp)->toBe(3000);
});

it('la custodia entra al esperado pero no a los ingresos ni a lo pagado del documento', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $arriendo = CobrableDePrueba::create(['total' => 10000]);
    pagar($this->caja, $arriendo, 10000, Medio::Efectivo, 'v1');
    pagar($this->caja, $arriendo, 50000, Medio::Efectivo, 'g1', Naturaleza::Custodia);
    expect($this->caja->esperado($s)->clp)->toBe(60000)
        ->and($this->caja->ingresosDeSesion($s)->clp)->toBe(10000)
        ->and($this->caja->pagadoNeto($arriendo)->clp)->toBe(10000)
        ->and($this->caja->pagadoNeto($arriendo, Naturaleza::Custodia)->clp)->toBe(50000);
});

it('un cobro se anula una sola vez y la anulación exige motivo', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $c = pagar($this->caja, CobrableDePrueba::create(['total' => 100]), 100, Medio::Efectivo, 'v1')->cobros[0];
    expect(fn () => $this->caja->anularCobro($c, '  ', 'x0', 'caja-1'))->toThrow(\Hefesto\Modulos\Caja\Excepciones\MotivoObligatorio::class);
    $this->caja->anularCobro($c, 'error', 'x1', 'caja-1');
    $this->caja->anularCobro($c, 'error otra vez', 'x2', 'caja-1');
})->throws(CobroYaAnulado::class);

it('un cobro importado sin sesión cuenta en lo pagado pero no en ninguna cuadratura', function () {
    $s = $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $d = CobrableDePrueba::create(['total' => 7000]);
    $c = $this->caja->importarCobro($d, TipoCobro::Abono, Dinero::clp(7000), Medio::Desconocido, null, Naturaleza::Ingreso, now()->subYear(), 'imp-1');
    expect($c->sesion_caja_id)->toBeNull()->and($c->fuera_de_cuadratura)->toBeTrue()
        ->and($this->caja->pagadoNeto($d)->clp)->toBe(7000)
        ->and($this->caja->esperado($s)->clp)->toBe(0);
});

it('reembolsos y anulaciones pasan su cajaId a AutorizaCaja y llevan el actor de ActorDeCaja', function () {
    app()->instance(ActorDeCaja::class, ActorFijo::usuario('77'));
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $d = CobrableDePrueba::create(['total' => 5000]);
    $e = CobrableDePrueba::create(['total' => 100]);
    pagar($this->caja, $d, 5000, Medio::Efectivo, 'v1');
    $aEnular = pagar($this->caja, $e, 100, Medio::Efectivo, 'v2')->cobros[0];
    app(AutorizaCaja::class)->llamadas = [];
    $r = $this->caja->reembolsar(new SolicitudDeReembolso($d, Dinero::clp(1000), Medio::Efectivo, null, 'devolución', 'r1', 'caja-1'));
    $x = $this->caja->anularCobro($aEnular, 'error', 'x1', 'caja-1');
    expect($r->cobrado_por)->toBe('77')->and($x->cobrado_por)->toBe('77')
        ->and(app(AutorizaCaja::class)->llamadas)->toBe([['caja.cobrar', 'caja-1'], ['caja.anular_cobro', 'caja-1']]);
});

it('la clave de reembolso y de anulación se guarda con prefijo propio, sin chocar con otra capa', function () {
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $d = CobrableDePrueba::create(['total' => 5000]);
    pagar($this->caja, $d, 5000, Medio::Efectivo, 'v1');
    foreach (['pos.reembolsar:K1', 'pos.anular:K1'] as $clave) {
        DB::table('com_solicitudes')->insert(['id' => (string) Illuminate\Support\Str::ulid(), 'tenant_id' => 'A', 'clave' => $clave,
            'huella' => str_repeat('0', 64), 'resultado' => '{}', 'created_at' => now(), 'updated_at' => now()]);
    }
    $r = $this->caja->reembolsar(new SolicitudDeReembolso($d, Dinero::clp(100), Medio::Efectivo, null, 'devolución', 'K1', 'caja-1'));
    $this->caja->anularCobro($r, 'error', 'K1', 'caja-1');
    expect(DB::table('com_solicitudes')->whereIn('clave', ['caja.reembolsar:K1', 'caja.anular:K1'])->count())->toBe(2);
});

it('el cobro importado no exige actor', function () {
    app()->instance(ActorDeCaja::class, new ActorFijo(null));
    $d = CobrableDePrueba::create(['total' => 100]);
    $c = $this->caja->importarCobro($d, TipoCobro::Abono, Dinero::clp(100), Medio::Desconocido, null, Naturaleza::Ingreso, now()->subYear(), 'imp-1');
    expect($c->cobrado_por)->toBeNull();
});
```

### Test de aceptación — `tests/Generador/Modulos/Caja/ReversoDeCreditoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\CuentaCorriente;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Excepciones\CargoYaPagado;
use Hefesto\Modulos\Caja\Excepciones\CreditoNoDisponible;
use Hefesto\Modulos\Caja\Models\Cobro;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeReembolso;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\AbonoRechazadoDePrueba;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Caja\Fixtures\CuentaCorrienteFalsa;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

function fiadoDe(CobrableDePrueba $d, int $monto, string $clave): Cobro
{
    return app(Caja::class)->cobrar(new SolicitudDeCobro(destino: $d, monto: Dinero::clp($monto),
        pagos: [new PagoSolicitado(Medio::CreditoCliente, Dinero::clp($monto), 'fiado')],
        claveIdempotencia: $clave, clienteId: 'CLI-1'))->cobros[0];
}

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
    $this->cc = new CuentaCorrienteFalsa;
    $this->cc->limite = 100000;
    app()->instance(CuentaCorriente::class, $this->cc);
    $this->caja = app(Caja::class);
    $this->venta = CobrableDePrueba::create(['total' => 4000]);
});

it('anular un cobro a crédito revierte la deuda completa, una sola vez', function () {
    $cobro = fiadoDe($this->venta, 4000, 'f1');
    expect($this->cc->saldo('CLI-1'))->toBe(4000);

    $anulacion = $this->caja->anularCobro($cobro, 'venta mal ingresada', 'x1');
    expect($this->cc->saldo('CLI-1'))->toBe(0)
        ->and($this->cc->abonos)->toBe([['CLI-1', 4000, $anulacion->id]])
        ->and($this->caja->pagadoNeto($this->venta)->clp)->toBe(0);

    // Reintento con la misma clave: devuelve la misma anulación y no abona de nuevo.
    expect($this->caja->anularCobro($cobro, 'venta mal ingresada', 'x1')->id)->toBe($anulacion->id)
        ->and($this->cc->abonos)->toHaveCount(1);
});

it('un reembolso parcial a crédito revierte solo esa parte', function () {
    fiadoDe($this->venta, 4000, 'f1');
    $reembolso = $this->caja->reembolsar(new SolicitudDeReembolso(
        $this->venta, Dinero::clp(1500), Medio::CreditoCliente, 'devolución a cuenta', 'devolución parcial', 'r1', clienteId: 'CLI-1'));
    expect($this->cc->saldo('CLI-1'))->toBe(2500)
        ->and($this->cc->abonos)->toBe([['CLI-1', 1500, $reembolso->id]])
        ->and($this->caja->pagadoNeto($this->venta)->clp)->toBe(2500);
});

it('si el cliente ya pagó el cargo, anular falla con un mensaje explícito y no queda anulación', function () {
    $cobro = fiadoDe($this->venta, 4000, 'f1');
    $this->cc->rechazaAbonos = true; // simula que la deuda ya fue pagada: el abono superaría el saldo
    try {
        $this->caja->anularCobro($cobro, 'error', 'x1');
        $this->fail('debió lanzar CargoYaPagado');
    } catch (CargoYaPagado $e) {
        expect($e->getMessage())->toBe('El cliente ya pagó este cargo; registre un reembolso en dinero')
            ->and($e->getPrevious())->toBeInstanceOf(AbonoRechazadoDePrueba::class);
    }
    expect(DB::table('caj_cobros')->where('tipo', 'anulacion')->count())->toBe(0);
});

it('un reembolso a crédito sobre un cargo ya pagado falla igual y no queda reembolso', function () {
    fiadoDe($this->venta, 4000, 'f1');
    $this->cc->rechazaAbonos = true;
    expect(fn () => $this->caja->reembolsar(new SolicitudDeReembolso(
        $this->venta, Dinero::clp(100), Medio::CreditoCliente, 'ref', 'devolución', 'r1', clienteId: 'CLI-1')))->toThrow(CargoYaPagado::class);
    expect(DB::table('caj_cobros')->where('tipo', 'reembolso')->count())->toBe(0);
});

it('falla cerrado si la cuenta corriente ya no está enlazada', function () {
    $cobro = fiadoDe($this->venta, 4000, 'f1');
    app()->offsetUnset(CuentaCorriente::class);
    expect(fn () => $this->caja->anularCobro($cobro, 'error', 'x1'))->toThrow(CreditoNoDisponible::class);
    expect(fn () => $this->caja->reembolsar(new SolicitudDeReembolso(
        $this->venta, Dinero::clp(100), Medio::CreditoCliente, 'ref', 'devolución', 'r1', clienteId: 'CLI-1')))->toThrow(CreditoNoDisponible::class);
    expect(DB::table('caj_cobros')->whereIn('tipo', ['anulacion', 'reembolso'])->count())->toBe(0);
});

it('anular un reembolso a crédito vuelve a cargar la cuenta', function () {
    fiadoDe($this->venta, 4000, 'f1');
    $reembolso = $this->caja->reembolsar(new SolicitudDeReembolso(
        $this->venta, Dinero::clp(1500), Medio::CreditoCliente, 'ref', 'devolución', 'r1', clienteId: 'CLI-1'));
    $anulacion = $this->caja->anularCobro($reembolso, 'devolución errónea', 'x1');
    expect($this->cc->saldo('CLI-1'))->toBe(4000)
        ->and($this->cc->cargos[1])->toBe(['CLI-1', 1500, $anulacion->id]);
});
```

Los tests tercero y cuarto usan `CuentaCorrienteFalsa::$rechazaAbonos` y `AbonoRechazadoDePrueba` (definidos arriba).

### Pasos
1. Rojo: `bash $S/verificar.sh nucleo-caja 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Caja/CuadraturaTest.php tests/Generador/Modulos/Caja/ReversoDeCreditoTest.php'`
2. Implementar.
3. Verde: el mismo comando sin `--rojo`.
4. PHPStan completo y Pint como en la Tarea 1, con `verificar.sh nucleo-caja 4`.
5. Commit: `feat(caja): reembolsos, anulaciones por registro inverso, custodia e importados fuera de cuadratura, con reverso atómico del crédito a la cuenta corriente`.

## Tarea 5 — Crédito del cliente (fiado) a través de `CuentaCorriente`

**Archivos:**
- Solo lo de `Caja::cobrar` paso 8. El contrato `CuentaCorriente` y `OrigenDeCargo` existen desde la Tarea 1.
- `CuentaCorrienteFalsa` ya existe desde la Tarea 4 (`cargos` con clienteId, monto y `origenId`; `limite` por omisión 10000). Esta tarea solo la usa.

### Test de aceptación — `tests/Generador/Modulos/Caja/CreditoClienteTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\CuentaCorriente;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Excepciones\CreditoNoDisponible;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Caja\Fixtures\CuentaCorrienteFalsa;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

function fiado(CobrableDePrueba $d, int $monto, string $clave, ?string $cliente = 'CLI-1'): SolicitudDeCobro
{
    return new SolicitudDeCobro(destino: $d, monto: Dinero::clp($monto),
        pagos: [new PagoSolicitado(Medio::CreditoCliente, Dinero::clp($monto), 'fiado')],
        claveIdempotencia: $clave, clienteId: $cliente);
}

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
});

it('sin CuentaCorriente enlazada el crédito no está disponible', function () {
    app(Caja::class)->cobrar(fiado(CobrableDePrueba::create(['total' => 100]), 100, 'f1'));
})->throws(CreditoNoDisponible::class);

it('sin cliente no hay fiado', function () {
    app()->instance(CuentaCorriente::class, new CuentaCorrienteFalsa);
    app(Caja::class)->cobrar(fiado(CobrableDePrueba::create(['total' => 100]), 100, 'f1', null));
})->throws(CreditoNoDisponible::class);

it('el fiado carga la cuenta del cliente en la misma transacción', function () {
    $cc = new CuentaCorrienteFalsa;
    app()->instance(CuentaCorriente::class, $cc);
    $r = app(Caja::class)->cobrar(fiado(CobrableDePrueba::create(['total' => 4000]), 4000, 'f1'));
    expect($cc->cargos)->toBe([['CLI-1', 4000, $r->cobros[0]->id]]);
});

it('si la cuenta corriente rechaza, no queda cobro', function () {
    $cc = new CuentaCorrienteFalsa;
    $cc->limite = 1000;
    app()->instance(CuentaCorriente::class, $cc);
    expect(fn () => app(Caja::class)->cobrar(fiado(CobrableDePrueba::create(['total' => 4000]), 4000, 'f1')))
        ->toThrow(DomainException::class, 'Límite de crédito excedido');
    expect(DB::table('caj_cobros')->count())->toBe(0);
});
```

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-caja 5` sobre `CreditoClienteTest.php`. Commit: `feat(caja): fiado a través del contrato CuentaCorriente, atómico con el cobro`.

## Verificación final

- `bash $S/verificar.sh nucleo-caja final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Caja tests/Generador/Modulos/Comun --fail-on-incomplete'`
- `bash $S/verificar.sh nucleo-caja final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh nucleo-caja final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-caja final 'universal-pattern-detector --with-semgrep .'`

La concurrencia real (dos cobros simultáneos sobre el mismo saldo con `lockForUpdate`) la ejercita el CI con MariaDB; en SQLite el bloqueo no hace nada.

## Fuera de alcance

- La cuenta corriente real (`cli_movimientos_cuenta`, límite de crédito del Cliente): `nucleo-clientes`, Tarea 2, que implementa **directamente** el contrato `CuentaCorriente` de la Tarea 1, sin adaptador en caja. Los cargos que no nacen de un cobro de caja (crédito comercial de distribuidora) usan `OrigenDeCargo` propio, sin pasar por `Caja`.
- `Documento` como `Cobrable`: `nucleo-articulos-documentos`, Tarea 8 (`saldoPendiente` vía `Caja::pagadoNeto` y falla cerrado si caja no está instalada). Caja no trae un trait para documentos.
- El estado `en_cierre` (cierre ciego con diferencia sobre el umbral que pasa a un supervisor) vive en el POS, no en Caja. `cerrarSesion` cierra directamente, y el flujo de supervisor se construye encima en la vertical.
- Módulo `archivos` (adjuntos e imágenes, pedido #3 de dev-6a): plan aparte.
- Recursos Filament de caja y el registro `ExtensionesDeRecurso` (anexo C V9).
- Informes y arqueos por rango de fechas.
- Multimoneda.
- La concurrencia con procesos paralelos (va al plan de CI y RLS).
- Docker, navegador, subir el cupo de carga-segura, `pkill -f`.

> **Nota del arquitecto (1-dic): `importarCobro` sin autorización ni actor.** Solo se acepta cuando `app()->runningInConsole()` es true. Si no, lanza `\LogicException('importarCobro solo corre desde consola')`. Test en `CuadraturaTest`: llamado fuera de consola (forzar `runningInConsole` a false con `$this->app->instance('env', ...)` o con un mock de `App::runningInConsole`), falla y no escribe nada. Así un controlador web no puede registrar cobros sin actor.

## Regla de evidencia (dev-8a, 2-dic y 3-dic)

- Todo comando Pest de las Tareas 1–5 lleva `--fail-on-skipped --fail-on-incomplete`, también los de las Tareas 2–5 que dicen «como en la Tarea 1». En SQLite, con `registrarFuncionesSqlite()`, ningún test de caja se salta.
- Saltos esperados (declarados): en la verificación final, el caso «reproduce el registro de Pest…» de `tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php` (r4, salto a propósito). Por eso la final no lleva `--fail-on-skipped`, y su salida no puede mostrar otros saltos.
- Un bloque verde con «(0 assertions)» no es evidencia: la compuerta del carril lo rechaza.
- El worktree no tiene `.env` y no se crea ni se lee. Antes de cada `verificar.sh` con Pest, exporta una APP_KEY efímera **en el entorno del proceso**: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`. No la pongas en el comando ni en un archivo. Los warnings de phpdotenv por `.env` ausente son cosméticos: lo que vale es la salida con `--fail-on-skipped`.
- Sin Docker. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Los comandos Pest van por `~/bin/carga-segura <nombre> --`, sin subir el cupo.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
