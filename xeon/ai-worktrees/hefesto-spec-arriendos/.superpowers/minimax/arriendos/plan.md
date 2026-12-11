# Plan: módulo `arriendos` del núcleo (§1.6), backend y panel staff

Spec: `docs/superpowers/specs/2026-12-01-modulo-arriendos-design.md` (commit 53ea1f87 de esta rama, abreviada **S**).
Contrato de piezas comunes: `feature/nucleo-piezas-comunes-spec@6783e35c:docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`
(abreviado **§1.0**; anexos **B**, **C** y **D**). Entidad Hefesto, cuenta personal. Rama `feature/spec-arriendos-nucleo`.

## Precondición (bloqueante)

Este plan **no se construye** hasta que `comun`, `clientes`, `caja`, `documentos` e `importador` de §1.0 (con los anexos
B, C y D) y la ampliación de `StateTransitioned` (plan `nucleo-comun`, Tarea 6) estén en `origin/develop`, y esta rama
esté rebasada sobre ese develop. Hoy (1-dic) **nada de eso existe**: `presets/modulos/` no está en develop y solo hay plan
para `comun`. La Tarea 0 lo comprueba con un comando que sale distinto de 0 si falta algo. Si sale distinto de 0, el
constructor **se detiene** y lo reporta; no implementa nada, no crea dobles de las piezas ni las escribe él.

Si la Tarea 0 falla solo porque un nombre de la tabla «Contrato asumido» quedó distinto en la pieza real, el arquitecto
ajusta este plan (nombres en tests e implementación) y lo vuelve a sellar. El constructor no renombra por su cuenta.

## Diagnóstico

- **Molde de módulo.** `presets/modulos/` no existe en develop. El molde es `presets/modulos/requerimientos/` de
  `origin/feature/req-nucleo` (§1.0:43,79-99): `src/`, `config/`, `database/migrations/000N_*`, `resources/statemachine/`,
  `resources/views/`, provider con `mergeConfigFrom`/`singletonIf`/`bindIf` y **sin** `loadMigrationsFrom`.
  - Sus tests viven en `tests/Generador/Modulos/Requerimientos/` y arrancan con `Arranque::preparar()`
    (`origin/feature/req-nucleo:tests/Generador/Modulos/Requerimientos/Arranque.php:18-60`): `addPsr4` en runtime,
    `app()->register(provider)`, `migrate:fresh --path=[database/migrations, <módulo>]` una sola vez y una transacción por
    test que se revierte en `beforeApplicationDestroyed`.
  - El plan `nucleo-comun` (`hefesto-piezas-comunes:.superpowers/minimax/nucleo-comun/plan.md:8-28,76-80`) repite el molde,
    agrega `Arranque::conTenant()` y registra en runtime el PSR-4 de `packages/hefesto-php/src/{Chile,Core,Crypto,StateMachine}`.
  - `phpunit.xml:16-18` ya tiene la suite `Generador` (`tests/Generador`). `composer.json:54-58` mapea `Tests\` a `tests/`.
- **Máquinas de estado** (`packages/hefesto-php/src/StateMachine/`):
  - `HasDeclarativeStateMachine.php:47-85`: `transition()` valida con `TransitionValidator`, hace un UPDATE condicionado al
    estado de origen dentro de `getConnection()->transaction()` (anidable: savepoint) y despacha `StateTransitioned` en :84.
  - `HasDeclarativeStateMachine.php:94`: `stateMachinePayload()` es `protected` y sobrescribible: ahí se inyecta
    `via_servicio` (S §5.2).
  - `TransitionContext.php:22-37`: `roles` (lista de textos), `mfaFresh`, `reason`. Es un contrato cerrado: no se toca.
  - `TransitionErrorCode.php:8-16`: `guard_failed`, `role_denied`, `step_up_required`, `reason_required`, `invalid_from`.
  - `Filament/StateMachineActions.php:56-110`: `for()` llama directo a `$record->transition()`, por eso el panel de
    arriendos **no** lo usa para transiciones (S §5.2) y solo reutiliza `StateMachineActions::message()` (:84-95).
  - Formato `schemas/statemachine/statemachine.schema.json:7-52`: guardas `{field, op, value}`, `allowedRoles`,
    `requiresStepUpMfa`, `auditReasonRequired`, `emitEvent`.
- **Base de datos de pruebas.** `phpunit.xml` fuerza `DB_DATABASE=sistema_test`; el CI corre MariaDB (`.github/workflows/ci.yml:69-74`).
  En local, por la pausa de carga (sin docker), los tests se corren con SQLite en memoria: prefijo
  `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`. Las migraciones deben ser portables (MariaDB, Postgres, SQLite).
  - SQLite compila `lockForUpdate()` a nada: el test de carrera (Tarea 3) **se omite** en SQLite y corre en el CI con
    MariaDB. La revisión final exige verlo `passed` (no `skipped`) en el log del CI del PR.
  - **Trampa de MariaDB (REPEATABLE READ):** una lectura no bloqueante hecha antes de tomar el candado fija la foto de la
    transacción; si luego la consulta de traslape es una lectura normal, no ve la ocupación que otra transacción confirmó
    mientras esta esperaba el candado, y hay doble reserva. Por eso la consulta de traslape de `Disponibilidad` también es
    una lectura bloqueante (`->lockForUpdate()`), y el test de carrera hace una lectura normal antes de la barrera para
    reproducir la trampa.
- **Dependencias del proyecto:** `barryvdh/laravel-dompdf ^3.1`, `bezhansalleh/filament-shield ~4.2.0`,
  `filament/filament ^5.10.1` (`composer.json:17-19`). PHPStan nivel 8 (`phpstan.neon:5`) analiza `presets` entero (`:30,68`).
- **Cifrado:** `Hefesto\Shared\Casts\CifradoCast` (§1.0:39). Nunca `EncryptedSeguro`.

### Contrato asumido de las piezas (lo comprueba la Tarea 0)

Nombres tomados de §1.0 y sus anexos. Donde §1.0 nombra el método pero no el namespace, el namespace es el del molde
(`Hefesto\Modulos\<Pieza>\…`) y queda marcado *(ns asumido)*.

| Pieza | Símbolo que usa este plan | Fuente |
|---|---|---|
| comun | `Hefesto\Modulos\Comun\Tenancy\{PerteneceATenant, ResolutorDeTenant, TenantNoResuelto}` | plan nucleo-comun T1 |
| comun | `Hefesto\Modulos\Comun\Dinero\{Dinero, DineroCast}` | plan nucleo-comun T2 |
| comun | `Hefesto\Modulos\Comun\Idempotencia\Idempotencia::ejecutar` | plan nucleo-comun T4 |
| comun | `Hefesto\Modulos\Comun\Outbox\Outbox::publicar` | plan nucleo-comun T5 |
| comun | `Hefesto\Modulos\Comun\Estados\{Transicion, HistorialDeEstados}`; columnas `actor_rol`, `actor_tipo` | plan nucleo-comun T6, C-V8 |
| comun | `Hefesto\Modulos\Comun\Filament\ExtensionesDeRecurso::registrar(string $recurso, string $punto, Closure $f)` y `::para(string $recurso, string $punto): list<Closure>` *(ns y `para` asumidos)* | C-V9 |
| comun (tests) | `Tests\Generador\Modulos\Comun\Arranque::{registrarAutoload, conTenant}` | plan nucleo-comun T1 |
| clientes | `Hefesto\Modulos\Clientes\Models\Cliente` *(ns asumido)*, campos `tipo, nombre, rut, correo, customer_id` | §1.0 §6 |
| clientes | `Hefesto\Modulos\Clientes\Privacidad\FuenteDeDatosDelCliente { clave(): string; exportar(Cliente): array; suprimir(Cliente, string $fundamento): void }` y `Hefesto\Modulos\Clientes\Clientes::registrarFuente(FuenteDeDatosDelCliente)` *(ns asumido)* | C-V4 |
| clientes | `Hefesto\Modulos\Clientes\Privacidad\SupresionDeCliente::suprimir(Cliente, string $fundamento)` y `ExportacionDeCliente::exportar(Cliente): array` *(nombres asumidos)* | C-V4 |
| caja | `Hefesto\Modulos\Caja\Contratos\Cobrable { saldoPendiente(string $naturaleza): Dinero; admiteCobro(string $tipo, string $naturaleza): bool; mediosPermitidos(): list<string> }` *(ns asumido)* | B-P2 |
| caja | `Hefesto\Modulos\Caja\Caja::cobrar(Cobrable $destino, string $tipo, Dinero $monto, string $medio, ?string $referencia, string $naturaleza, ?string $sesionCajaId, string $claveIdempotencia, string $origen = 'manual'): Cobro`, `::anular(Cobro $c, string $motivo): Cobro`, `::pagadoNeto(Cobrable $c, string $naturaleza = 'ingreso'): Dinero` *(firma de `cobrar` y `anular` asumida)* | B-P1, B-P10, D-P5 |
| caja | `Hefesto\Modulos\Caja\Models\Cobro` (columnas `tipo, naturaleza, medio, origen, sesion_caja_id, cobrable_type, cobrable_id, monto`) y `Hefesto\Modulos\Caja\Excepciones\MedioNoPermitido` *(ns asumido)* | B-P1–P3, B-P10 |
| documentos | `Hefesto\Modulos\Documentos\Documentos::registrarTipo(string, TipoDeDocumento)`, `TipoDeDocumento(tributario: bool, anulacion: string)`, `Models\Documento::emitir(?Closure)`, `Impresion\Impresor::pdf(string $vista, array $datos, ?string $urlQr = null): PdfGenerado{bytes, sha256}` *(ns asumido)* | C-V5, D-P1, D-P3 |
| importador | `Hefesto\Modulos\Importador\Importador::registrar(Mapeador)`, `Contratos\Mapeador` con `formato()`, `colecciones()`, `dependeDe()` y `mapear()` *(firma de mapear asumida: `mapear(array $estado, ContextoDeImportacion $ctx): void`)*; comando `importar:estado` | §1.0 §7, B-P6, D-P8 |
| tablas | `cli_clientes`, `doc_documentos` (con `lineas()`, `total` como `Dinero`, `pdf_sha256`), `caj_*` vía modelo `Cobro` | §1.0 §6, §8 |
| hefesto-php | `Hefesto\StateMachine\StateTransitioned::$modelType` | plan nucleo-comun T6 |

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: el módulo no amerita patrón. Ningún caso llega a la regla de conveniencia del catálogo: no hay un `switch` de 3+ ramas por tipo que sustituir ni una jerarquía que extender.
- Las transiciones son 4 + 3 y cada una tiene reglas distintas; un método por operación en un servicio basta. **State**
  no aplica: la máquina declarativa de `hefesto-php` ya es el estado.
- `Disponibilidad` es una clase única porque la garantía exige un solo punto que tome el candado y lea ocupaciones
  (S §5.4, R3), no por un patrón.
- `FuenteDeDatosDelCliente`, `Cobrable` y `Mapeador` son contratos impuestos por §1.0; se implementan, no se diseñan.

## Global

- Namespace `Hefesto\Modulos\Arriendos\`, carpeta `presets/modulos/arriendos/`. Tablas `arr_`, ULID como PK,
  `tenant_id string(64)` indexado con `PerteneceATenant`. Montos `bigint` con `DineroCast`.
- Tests en `tests/Generador/Modulos/Arriendos/` (namespace `Tests\Generador\Modulos\Arriendos`).
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore`.
- «Hoy» siempre de `now()` (`America/Santiago`); los tests fijan la fecha con `$this->travelTo(...)`.
- Commits en español, `git commit --only -- <rutas>`, sin atribución a IA ni `Co-Authored-By`.
- Carga: el constructor **no** llama a `~/bin/carga-segura` dentro de los comandos de `verificar.sh` (no anidar), **no**
  sube `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`, no usa docker, VMs ni `pkill -f`. Si falta `vendor/`:
  `~/bin/carga-segura composer install --no-interaction --no-progress` una vez, antes de la Tarea 1 (no cuenta como tarea).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. `P='DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:'`
  (los comandos de abajo lo escriben literal).
- Cada tarea: rojo con `--rojo`, implementación, verde, PHPStan completo, Pint, commit. PHPStan y Pint de cada tarea:
  - `bash $S/verificar.sh arriendos <N> './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
  - `bash $S/verificar.sh arriendos <N> './vendor/bin/pint --test presets/modulos/arriendos tests/Generador/Modulos/Arriendos'`

### Valores conservadores y configurables (S §12)

`presets/modulos/arriendos/config/arriendos.php`:

```php
return [
    'numero_inicial' => (int) env('ARRIENDOS_NUMERO_INICIAL', 4001),
    'dias_maximos' => 365,
    'calendario_publico_dias' => 90,           // §12-11
    'solicitudes_pendientes_max' => 5,          // S §6
    'mfa_ventana_segundos' => 600,
    // §12-1, -3, -4, -6, -9, -10: sin configuración; se aplica lo conservador en código:
    // la garantía no cubre daños, sin multa automática, sin cargo por cancelar, la solicitud
    // no bloquea, la reserva no retirada solo avisa, la devolución anticipada no recalcula.
];
```

---

## Tarea 0 — Precondiciones

No escribe código. Comprueba que las piezas existen con los nombres del «Contrato asumido».

Antes: `git fetch origin develop` y, si la rama no lo contiene, `git rebase origin/develop`. Comando (sale 1 y lista lo que falta):

```bash
bash $S/verificar.sh arriendos 0 'f=0; git merge-base --is-ancestor origin/develop HEAD || { echo "rama no rebasada sobre origin/develop"; f=1; }; for d in comun clientes caja documentos importador; do test -d presets/modulos/$d/src || { echo "falta modulo $d"; f=1; }; done; while IFS="|" read -r ruta patron; do grep -rqE "$patron" $ruta 2>/dev/null || { echo "falta: $patron en $ruta"; f=1; }; done <<EOF
presets/modulos/comun/src|trait PerteneceATenant
presets/modulos/comun/src|final readonly class Dinero
presets/modulos/comun/src|class Idempotencia
presets/modulos/comun/src|class Outbox
presets/modulos/comun/src|trait HistorialDeEstados
presets/modulos/comun/src|class ExtensionesDeRecurso
presets/modulos/comun/src|function para\(
presets/modulos/comun/database|actor_tipo
presets/modulos/clientes/src|interface FuenteDeDatosDelCliente
presets/modulos/clientes/src|function registrarFuente\(
presets/modulos/clientes/src|class SupresionDeCliente
presets/modulos/clientes/src|class ExportacionDeCliente
presets/modulos/caja/src|interface Cobrable
presets/modulos/caja/src|function saldoPendiente\(
presets/modulos/caja/src|function mediosPermitidos\(
presets/modulos/caja/src|function pagadoNeto\(
presets/modulos/caja/src|function anular\(
presets/modulos/caja/src|class MedioNoPermitido
presets/modulos/caja/database|naturaleza
presets/modulos/caja/database|cobro_anulado_id
presets/modulos/documentos/src|function registrarTipo\(
presets/modulos/documentos/src|class Impresor
presets/modulos/documentos/src|function emitir\(
presets/modulos/documentos/database|doc_documentos
presets/modulos/clientes/database|cli_clientes
presets/modulos/importador/src|function dependeDe\(
presets/modulos/importador/src|rut-invalido
packages/hefesto-php/src/StateMachine|modelType
tests/Generador/Modulos/Comun|function conTenant
EOF
exit $f'
```

Si sale 0, se pasa a la Tarea 1 (sin commit). Si sale distinto de 0: **parar** y reportar la salida.

## Tarea 1 — Esqueleto, migraciones y modelos

**Archivos:**
- `presets/modulos/arriendos/README.md`: qué trae; dependencias (`comun`, `clientes`, `caja`, `documentos`,
  `importador`, `hefesto/php`); instalación manual (copiar migraciones, PSR-4 `Hefesto\Modulos\Arriendos\` → `src/`,
  registrar `ArriendosServiceProvider`); prerrequisito **opcional** `CREATE EXTENSION btree_gist` (lo hace infraestructura,
  nunca la migración); habilidades y su asignación a `owner`/`manager`.
- `config/arriendos.php` (sección Global).
- `src/ArriendosServiceProvider.php`: `mergeConfigFrom`; `singletonIf` de los servicios; Gates `arriendos.administrar`,
  `arriendos.operar`, `arriendos.ver` (D-P11: `Gate::define(h, fn ($u) => $u->hasPermissionTo(h))` si el usuario tiene
  `hasPermissionTo`, si no `false`); lanza `\LogicException('arriendos necesita el módulo comun')` si no existe
  `Hefesto\Modulos\Comun\Dinero\Dinero`.
- Migraciones `database/migrations/`:
  - `0001_create_arr_equipos_table.php`, `0002_create_arr_arriendos_table.php`, `0003_create_arr_ocupaciones_table.php`,
    `0004_create_arr_entregas_y_devoluciones_tables.php`, `0005_create_arr_cargos_table.php`,
    `0006_create_arr_garantias_table.php`, `0007_create_arr_mantenciones_table.php`, `0008_create_arr_solicitudes_table.php`,
    `0009_create_arr_secuencias_y_configuracion_tables.php`, `0010_add_exclusion_arr_ocupaciones.php`.
  - Columnas exactamente como S §5.1, más `arr_cargos.{anulado_en, anulado_por, motivo_anulacion}` (S §14-3).
    Textos con PII como `text` (cifrados) y `nullable` los que se purgan (`recibe`, `condicion`, `mensaje`,
    `motivo_cancelacion`). Fechas de arriendo `date`. `arr_arriendos.estado string(16) default 'reservado'`,
    `arr_equipos.estado string(16) default 'disponible'`.
  - Únicos: `arr_equipos(tenant_id, codigo)`, `arr_arriendos(tenant_id, numero)`, `arr_ocupaciones(arriendo_id)`,
    `arr_garantias(arriendo_id)`, `arr_entregas(arriendo_id)`, `arr_devoluciones(arriendo_id)`, `arr_secuencias(tenant_id)`,
    `arr_configuracion(tenant_id)`. Índice `arr_ocupaciones(tenant_id, equipo_id, activa, inicio)`.
  - «Una mantención abierta por equipo»: columna `abierta_clave string(64) nullable` = `equipo_id` mientras está abierta,
    `null` al cerrar, con `unique(tenant_id, abierta_clave)` (portable; no usa índices parciales).
  - `0010_*`: solo si `DB::getDriverName() === 'pgsql'` **y** `select 1 from pg_extension where extname = 'btree_gist'`
    devuelve fila, ejecuta
    `ALTER TABLE arr_ocupaciones ADD CONSTRAINT arr_ocupaciones_sin_traslape EXCLUDE USING gist (tenant_id WITH =, equipo_id WITH =, daterange(inicio, fin, '[]') WITH &&) WHERE (activa)`;
    si es pgsql sin la extensión, `Log::warning('arriendos: btree_gist no instalada; sin restricción de exclusión, rige el candado de la aplicación')`.
    `down()` hace `DROP CONSTRAINT IF EXISTS` solo en pgsql. Nunca `CREATE EXTENSION`.
- Modelos `src/Models/`: `Equipo`, `Arriendo`, `Ocupacion`, `Entrega`, `Devolucion`, `Cargo`, `GarantiaDeArriendo`,
  `Mantencion`, `SolicitudDeArriendo`, `ConfiguracionDeArriendos`. Todos `HasUlids` + `PerteneceATenant`,
  `$guarded = ['id', 'tenant_id']`. Casts: montos → `DineroCast`; `cliente_nombre`, `cliente_rut`, `motivo_cancelacion`,
  `recibe`, `condicion`, `mensaje` → `CifradoCast`; fechas `date:Y-m-d`. Relaciones: `Arriendo::{garantia, cargos,
  entrega, devolucion, ocupacion, equipo}`, `Equipo::{mantenciones, arriendos}`, `GarantiaDeArriendo::arriendo`.
- `src/Numeracion/SecuenciaDeArriendos.php`: `siguiente(): int` con `lockForUpdate` sobre `arr_secuencias` del tenant; si
  no existe la fila, la crea con `max(numero importado)+1` o `config('arriendos.numero_inicial')`. Si dos crean la fila
  a la vez, la que choca con el único relee.
- `src/Excepciones/ReglaDeArriendo.php` (`\DomainException`) y `EquipoNoDisponible extends ReglaDeArriendo` con el mensaje
  fijo «El equipo ya está reservado en esas fechas».
- `tests/Generador/Modulos/Arriendos/Arranque.php`:
  - `registrarModulos()`: llama a `Tests\Generador\Modulos\Comun\Arranque::registrarAutoload()`, agrega el PSR-4 de
    `clientes`, `caja`, `documentos`, `importador` y `arriendos`, registra sus providers y fija
    `config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('k', 32))]])`
    (también la usan los procesos hijos del test de carrera);
  - `migrar()`: si no existe `arr_arriendos`, `migrate:fresh` con `--path` = `database/migrations` y las migraciones de
    `comun`, `clientes`, `caja`, `documentos`, `importador` y `arriendos`, en ese orden;
  - `preparar()`: `registrarModulos()`, `migrar()`, `DB::beginTransaction()` y rollback en `beforeApplicationDestroyed`,
    y `conTenant('A')`;
  - `conTenant(?string)`: delega en el `Arranque` de `comun`.
- `tests/Generador/Modulos/Arriendos/Fabrica.php` (helpers estáticos): `cliente(string $nombre = 'Ana Pérez', string $rut = '11.111.111-1'): Cliente`,
  `equipo(int $tarifa = 25000, int $garantia = 100000, string $codigo = 'EQ-1'): Equipo`,
  `arriendo(Equipo $e, Cliente $c, string $inicio, string $fin, string $estado = 'reservado'): Arriendo` (inserta directo,
  con su ocupación activa si el estado es `reservado|entregado`, su `GarantiaDeArriendo` y número de la secuencia; solo
  para preparar tests), `operador(): Actor`, `admin(bool $mfa = true): Actor`, `lector(): Actor`.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/ModelosYTenantTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Models\Arriendo;
use Hefesto\Modulos\Arriendos\Models\Equipo;
use Hefesto\Modulos\Arriendos\Numeracion\SecuenciaDeArriendos;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(fn () => Arranque::preparar());

it('crea todas las tablas del módulo', function () {
    foreach (['arr_equipos', 'arr_arriendos', 'arr_ocupaciones', 'arr_entregas', 'arr_devoluciones', 'arr_cargos',
        'arr_garantias', 'arr_mantenciones', 'arr_solicitudes', 'arr_secuencias', 'arr_configuracion'] as $t) {
        expect(Schema::hasTable($t))->toBeTrue($t);
    }
    expect(Schema::hasColumns('arr_ocupaciones', ['inicio', 'fin', 'activa']))->toBeTrue()
        ->and(Schema::hasColumn('arr_ocupaciones', 'rango'))->toBeFalse();
});

it('ninguna migración crea extensiones de Postgres', function () {
    foreach (glob(base_path('presets/modulos/arriendos/database/migrations/*.php')) as $f) {
        expect(strtoupper((string) file_get_contents($f)))->not->toContain('CREATE EXTENSION');
    }
});

it('un equipo de otro tenant no se ve y sin tenant no se ve nada', function () {
    $e = Fabrica::equipo();
    Arranque::conTenant('B');
    expect(Equipo::query()->find($e->id))->toBeNull();
    Arranque::conTenant(null);
    expect(Equipo::query()->count())->toBe(0);
});

it('el código de equipo es único por tenant', function () {
    Fabrica::equipo(codigo: 'EQ-9');
    Arranque::conTenant('B');
    expect(Fabrica::equipo(codigo: 'EQ-9')->tenant_id)->toBe('B');
    Arranque::conTenant('A');
    Fabrica::equipo(codigo: 'EQ-9');
})->throws(UniqueConstraintViolationException::class);

it('montos como Dinero y PII de la instantánea cifrada en reposo', function () {
    $a = Fabrica::arriendo(Fabrica::equipo(), Fabrica::cliente('Ana Pérez', '11.111.111-1'), '2026-12-10', '2026-12-11');
    $crudo = DB::table('arr_arriendos')->where('id', $a->id)->first();
    expect($a->fresh()->tarifa_diaria)->toBeInstanceOf(Dinero::class)
        ->and($a->fresh()->tarifa_diaria->clp)->toBe(25000)
        ->and((string) $crudo->cliente_nombre)->not->toContain('Ana')
        ->and((string) $crudo->cliente_rut)->not->toContain('11')
        ->and($a->fresh()->cliente_nombre)->toBe('Ana Pérez');
});

it('numera desde 4001 por tenant, sin repetir', function () {
    $s = app(SecuenciaDeArriendos::class);
    expect([$s->siguiente(), $s->siguiente()])->toBe([4001, 4002]);
    Arranque::conTenant('B');
    expect($s->siguiente())->toBe(4001);
});

it('si el tenant tiene importados numera desde el máximo más uno', function () {
    Fabrica::arriendo(Fabrica::equipo(), Fabrica::cliente(), '2026-12-10', '2026-12-11')->forceFill(['numero' => 4700])->save();
    DB::table('arr_secuencias')->delete();
    expect(app(SecuenciaDeArriendos::class)->siguiente())->toBe(4701);
});

it('solo una mantención abierta por equipo', function () {
    $e = Fabrica::equipo();
    $e->mantenciones()->create(['origen' => 'manual', 'motivo' => 'revisión', 'abierta_en' => now(), 'abierta_clave' => $e->id]);
    $e->mantenciones()->create(['origen' => 'manual', 'motivo' => 'otra', 'abierta_en' => now(), 'abierta_clave' => $e->id]);
})->throws(UniqueConstraintViolationException::class);
```

### Pasos
1. `bash $S/verificar.sh arriendos 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Arriendos/ModelosYTenantTest.php'`
2. Implementar.
3. `bash $S/verificar.sh arriendos 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Arriendos/ModelosYTenantTest.php'`
4. PHPStan y Pint (Global) con `1`.
5. Commit: `feat(arriendos): esqueleto del módulo, tablas portables y numeración por tenant`.

## Tarea 2 — Máquinas de estado, actor y guarda `via_servicio`

**Archivos:**
- `resources/statemachine/arriendo.machine.json` (`format: hefesto.statemachine/v1`, `machine: Arriendo`, `field: estado`,
  `initial: reservado`, `states: [reservado, entregado, devuelto, cerrado, cancelado]`, `final: [cerrado, cancelado]`):
  - `entregar` [reservado→entregado], `devolver` [entregado→devuelto], `cerrar` [devuelto→cerrado]: `allowedRoles`
    `["arriendos.operar","arriendos.administrar"]`;
  - `cancelar` [reservado→cancelado]: `allowedRoles ["arriendos.administrar"]`, `requiresStepUpMfa: true`,
    `auditReasonRequired: true`;
  - todas con `guard: [{"field": "via_servicio", "op": "eq", "value": true}]`; `emitEvent` `arriendos.<transicion>`.
- `resources/statemachine/equipo.machine.json` (`machine: Equipo`, `initial: disponible`,
  `states: [disponible, en_mantencion, baja]`, `final: [baja]`):
  - `enviar_a_mantencion` [disponible→en_mantencion]: roles `["arriendos.operar","arriendos.administrar","sistema"]`;
  - `liberar` [en_mantencion→disponible]: roles `["arriendos.operar","arriendos.administrar"]`;
  - `dar_de_baja` [disponible, en_mantencion→baja]: roles `["arriendos.administrar"]`, MFA y motivo;
  - todas con la guarda `via_servicio`.
- `Arriendo` y `Equipo`: `HasDeclarativeStateMachine`, `HistorialDeEstados`; `stateMachinePath()` al JSON;
  `stateMachinePayload()` = `parent::stateMachinePayload() + ['via_servicio' => $this->viaServicio]`, con
  `private bool $viaServicio = false` y `public function conServicio(Closure $f): mixed` que lo enciende, ejecuta y lo apaga
  en `finally`. Solo `src/Transiciones/` y `src/Equipos/` llaman a `conServicio`.
- `src/Seguridad/Actor.php` (`final readonly`): `list<string> $habilidades`, `bool $mfaFresh`, `?string $usuarioId`;
  `static sistema(): self` (habilidades `['sistema']`); `contexto(?string $motivo = null): TransitionContext`;
  `puede(string $habilidad): bool`.
- `src/Seguridad/MfaReciente.php` (interface `fresco(): bool`) y `MfaRecienteDeSesion` (lee
  `session('auth.mfa_confirmado_en')`, timestamp, dentro de `config('arriendos.mfa_ventana_segundos')`), enlazada con `bindIf`.
  `Actor::desdeUsuario(Authenticatable $u)` arma habilidades con `Gate::forUser($u)->allows(...)` y `mfaFresh` con `MfaReciente`.
- `src/Equipos/ServicioDeEquipos.php`:
  - `enviarAMantencion(Equipo, string $motivo, Actor, string $origen = 'manual', ?string $arriendoId = null)`: transacción,
    `lockForUpdate` del equipo; rechaza con `ReglaDeArriendo('El equipo tiene un arriendo entregado')` si hay un arriendo
    `entregado` del equipo **salvo** `origen = devolucion`; transición; crea la `Mantencion` abierta.
  - `liberar(Equipo, string $detalle, Actor)`: exige `detalle` no vacío; cierra la mantención (`cerrada_en`, `abierta_clave = null`).
  - `darDeBaja(Equipo, string $motivo, Actor)`: rechaza si hay arriendos `reservado` o `entregado` del equipo (S §14-9).
  - Si un arriendo futuro `reservado` queda afectado por la mantención, publica en el outbox `arriendos.reserva_afectada`
    (`{arriendo_id, equipo_id}`, sin PII).
- `src/Transiciones/ServicioDeArriendos.php` con `cancelar(Arriendo, string $motivo, Actor)`: transacción, `lockForUpdate`
  del equipo y luego del arriendo; `conServicio(fn () => $a->transition('cancelar', $actor->contexto($motivo)))`;
  desactiva la ocupación. No devuelve dinero (S §5.3-7). Los demás métodos llegan en las tareas siguientes.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/MaquinasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Equipos\ServicioDeEquipos;
use Hefesto\Modulos\Arriendos\Excepciones\ReglaDeArriendo;
use Hefesto\Modulos\Arriendos\Models\Arriendo;
use Hefesto\Modulos\Arriendos\Models\Equipo;
use Hefesto\Modulos\Arriendos\Seguridad\Actor;
use Hefesto\Modulos\Arriendos\Transiciones\ServicioDeArriendos;
use Hefesto\StateMachine\Machine;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionDenied;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
});

it('las dos máquinas son válidas y tienen las transiciones de la spec', function () {
    $nombres = fn (string $f) => array_map(fn ($t) => $t->name, Machine::fromFile(base_path("presets/modulos/arriendos/resources/statemachine/$f"))->transitions);
    expect($nombres('arriendo.machine.json'))->toEqualCanonicalizing(['entregar', 'devolver', 'cerrar', 'cancelar'])
        ->and($nombres('equipo.machine.json'))->toEqualCanonicalizing(['enviar_a_mantencion', 'liberar', 'dar_de_baja']);
});

it('una transición directa, sin el servicio, falla con guard_failed', function () {
    $a = Fabrica::arriendo(Fabrica::equipo(), Fabrica::cliente(), '2026-12-10', '2026-12-11');
    try {
        $a->transition('entregar', new TransitionContext(['arriendos.operar']));
        $this->fail('debió rechazar');
    } catch (TransitionDenied $e) {
        expect($e->getMessage())->toBe('guard_failed')->and($a->fresh()->estado)->toBe('reservado');
    }
});

it('cancelar exige administrar, MFA y motivo, y libera la ocupación', function () {
    $a = Fabrica::arriendo(Fabrica::equipo(), Fabrica::cliente(), '2026-12-12', '2026-12-13');
    $s = app(ServicioDeArriendos::class);
    expect(fn () => $s->cancelar($a, 'el cliente desistió', Fabrica::operador()))->toThrow(TransitionDenied::class, 'role_denied')
        ->and(fn () => $s->cancelar($a, 'el cliente desistió', Fabrica::admin(mfa: false)))->toThrow(TransitionDenied::class, 'step_up_required')
        ->and(fn () => $s->cancelar($a, 'corto', Fabrica::admin()))->toThrow(TransitionDenied::class, 'reason_required');
    $s->cancelar($a, 'el cliente desistió', Fabrica::admin());
    expect($a->fresh()->estado)->toBe('cancelado')
        ->and(DB::table('arr_ocupaciones')->where('arriendo_id', $a->id)->value('activa'))->toBeFalsy();
});

it('mantención por sistema queda en el historial con actor_rol sistema', function () {
    $e = Fabrica::equipo();
    app(ServicioDeEquipos::class)->enviarAMantencion($e, 'revisión de rutina', Actor::sistema());
    expect($e->fresh()->estado)->toBe('en_mantencion')
        ->and($e->historialDeEstados()->sole()->actor_rol)->toBe('sistema')
        ->and($e->mantenciones()->whereNull('cerrada_en')->count())->toBe(1);
});

it('no se manda a mantención ni se da de baja un equipo con arriendo entregado', function () {
    $e = Fabrica::equipo();
    Fabrica::arriendo($e, Fabrica::cliente(), '2026-12-09', '2026-12-11', 'entregado');
    expect(fn () => app(ServicioDeEquipos::class)->enviarAMantencion($e, 'revisión', Fabrica::operador()))
        ->toThrow(ReglaDeArriendo::class, 'El equipo tiene un arriendo entregado')
        ->and(fn () => app(ServicioDeEquipos::class)->darDeBaja($e, 'equipo dado de baja por daño', Fabrica::admin()))
        ->toThrow(ReglaDeArriendo::class);
});

it('liberar exige detalle y cierra la mantención', function () {
    $e = Fabrica::equipo();
    $svc = app(ServicioDeEquipos::class);
    $svc->enviarAMantencion($e, 'revisión', Fabrica::operador());
    expect(fn () => $svc->liberar($e->fresh(), '  ', Fabrica::operador()))->toThrow(ReglaDeArriendo::class);
    $svc->liberar($e->fresh(), 'cambio de correa', Fabrica::operador());
    expect($e->fresh()->estado)->toBe('disponible')
        ->and($e->mantenciones()->whereNull('cerrada_en')->count())->toBe(0);
});

it('una reserva futura afectada por la mantención publica el aviso, sin PII', function () {
    $e = Fabrica::equipo();
    $a = Fabrica::arriendo($e, Fabrica::cliente('Ana Pérez'), '2026-12-20', '2026-12-21');
    app(ServicioDeEquipos::class)->enviarAMantencion($e, 'revisión', Fabrica::operador());
    $fila = DB::table('com_outbox')->where('tipo', 'arriendos.reserva_afectada')->sole();
    expect((string) $fila->carga)->toContain($a->id)->not->toContain('Ana');
});
```

### Pasos
Rojo, verde, PHPStan y Pint como en la Tarea 1, con `verificar.sh arriendos 2` sobre `MaquinasTest.php`. Commit:
`feat(arriendos): máquinas de arriendo y equipo, sin transiciones que salten el servicio`.

## Tarea 3 — Disponibilidad por días, reservas y carrera

**Archivos:**
- `src/Disponibilidad/Disponibilidad.php` — **única** clase que escribe o consulta `arr_ocupaciones`:
  - `bloquearEquipo(string $equipoId): Equipo` → `Equipo::query()->lockForUpdate()->findOrFail($id)`;
  - `verificar(Equipo $e, CarbonImmutable $inicio, CarbonImmutable $fin, ?string $excluirArriendoId = null): void`, que
    debe llamarse con el candado tomado y lanza `EquipoNoDisponible`/`ReglaDeArriendo` si:
    equipo no `disponible`; hay ocupación activa del equipo con `inicio <= :fin AND fin >= :inicio` (consulta con
    `->lockForUpdate()`, ver Diagnóstico); hay un arriendo `entregado` del equipo con `fin < hoy` (atraso);
  - `ocupar(Arriendo)`, `moverOcupacion(Arriendo, inicio, fin)`, `liberar(Arriendo)`;
  - `traslapesEntre(list<array{equipo_id: string, inicio: string, fin: string}>): bool`, sin tocar la base (lo usa el
    importador antes de escribir);
  - toda `QueryException` con SQLSTATE `23P01` al escribir se traduce a `EquipoNoDisponible`;
  - `calendario(Equipo, CarbonImmutable $desde, int $dias): list<array{fecha: string, libre: bool}>` (sin ids).
- `ServicioDeArriendos`:
  - `reservar(string $clienteId, string $equipoId, string $inicio, string $fin, Actor $actor, ?string $clave = null): Arriendo`:
    exige `arriendos.operar|administrar`; `inicio >= hoy`, `fin >= inicio`, `dias <= config('arriendos.dias_maximos')`
    (si no, `ReglaDeArriendo` con «Fechas inválidas»); transacción → `bloquearEquipo` → `verificar` → crea el arriendo con
    número, tarifa y garantía congeladas, `total_base = dias × tarifa`, instantánea del cliente, `GarantiaDeArriendo`
    y ocupación. Si viene `$clave`, va envuelto en `Idempotencia::ejecutar($clave, entrada, …)` y devuelve el mismo arriendo.
  - `reprogramar(Arriendo, string $inicio, string $fin, Actor)`: solo `reservado` y sin abonos brutos al arriendo ni a la
    garantía (`Cobro` tipo `abono` no anulado; S §14-4); revalida excluyendo el propio arriendo; recalcula con la tarifa
    congelada; mueve la ocupación; `activity()` sin PII.
  - `extender(Arriendo, string $nuevoFin, Actor)`: `arriendos.administrar` y MFA (si no, `ReglaDeArriendo`); solo `entregado`; `nuevoFin > fin`;
    verifica el tramo `fin+1 … nuevoFin`; mueve `fin`; crea el cargo `tipo=extension`, monto `días extra × tarifa`,
    motivo «Extensión hasta {fecha}», referencia `EXT-{numero}`.
- `src/Solicitudes/Solicitudes.php`: `crear(string $clienteId, string $equipoId, string $inicio, string $fin, ?string $mensaje)`
  (tope `solicitudes_pendientes_max` por cliente → `ReglaDeArriendo`; no bloquea), `convertir(SolicitudDeArriendo, Actor): Arriendo`
  (usa `reservar`; marca `convertida` y `arriendo_id`), `rechazar(SolicitudDeArriendo, string $motivo, Actor)`.
- `tests/Generador/Modulos/Arriendos/carrera/operar.php`: script hijo (ver test).

### Test de aceptación — `tests/Generador/Modulos/Arriendos/DisponibilidadTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Disponibilidad\Disponibilidad;
use Hefesto\Modulos\Arriendos\Equipos\ServicioDeEquipos;
use Hefesto\Modulos\Arriendos\Excepciones\EquipoNoDisponible;
use Hefesto\Modulos\Arriendos\Excepciones\ReglaDeArriendo;
use Hefesto\Modulos\Arriendos\Solicitudes\Solicitudes;
use Hefesto\Modulos\Arriendos\Transiciones\ServicioDeArriendos;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->s = app(ServicioDeArriendos::class);
    $this->e = Fabrica::equipo(tarifa: 25000, garantia: 100000);
    $this->c = Fabrica::cliente();
});

it('2 días × 25.000 = 50.000 con tarifa y garantía congeladas (paridad domain.test.mjs:5)', function () {
    $a = $this->s->reservar($this->c->id, $this->e->id, '2026-12-10', '2026-12-11', Fabrica::operador());
    $this->e->update(['tarifa_diaria' => \Hefesto\Modulos\Comun\Dinero\Dinero::clp(99000)]);
    $a = $a->fresh();
    expect($a->dias)->toBe(2)->and($a->total_base->clp)->toBe(50000)
        ->and($a->tarifa_diaria->clp)->toBe(25000)->and($a->garantia_requerida->clp)->toBe(100000)
        ->and($a->numero)->toBe(4001)->and($a->estado)->toBe('reservado');
});

it('extremos inclusivos: el día fin queda ocupado y el siguiente arriendo parte en fin + 1', function () {
    $this->s->reservar($this->c->id, $this->e->id, '2026-12-10', '2026-12-12', Fabrica::operador());
    expect(fn () => $this->s->reservar($this->c->id, $this->e->id, '2026-12-12', '2026-12-14', Fabrica::operador()))
        ->toThrow(EquipoNoDisponible::class, 'El equipo ya está reservado en esas fechas');
    expect($this->s->reservar($this->c->id, $this->e->id, '2026-12-13', '2026-12-14', Fabrica::operador())->estado)->toBe('reservado');
});

it('rechaza fechas pasadas, invertidas o de más de 365 días', function (string $i, string $f) {
    $this->s->reservar($this->c->id, $this->e->id, $i, $f, Fabrica::operador());
})->with([['2026-12-09', '2026-12-10'], ['2026-12-12', '2026-12-11'], ['2026-12-10', '2027-12-10']])
    ->throws(ReglaDeArriendo::class);

it('un entregado atrasado del equipo bloquea cualquier fecha (paridad domain.test.mjs:10)', function () {
    Fabrica::arriendo($this->e, $this->c, '2026-12-05', '2026-12-08', 'entregado');
    $this->s->reservar($this->c->id, $this->e->id, '2027-01-10', '2027-01-11', Fabrica::operador());
})->throws(EquipoNoDisponible::class);

it('un equipo en mantención no se reserva', function () {
    app(ServicioDeEquipos::class)->enviarAMantencion($this->e, 'revisión', Fabrica::operador());
    $this->s->reservar($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', Fabrica::operador());
})->throws(EquipoNoDisponible::class);

it('el lector no puede reservar', function () {
    $this->s->reservar($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', Fabrica::lector());
})->throws(ReglaDeArriendo::class);

it('la misma clave de idempotencia no crea dos reservas', function () {
    $a1 = $this->s->reservar($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', Fabrica::operador(), 'req-1');
    $a2 = $this->s->reservar($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', Fabrica::operador(), 'req-1');
    expect($a2->id)->toBe($a1->id)->and(DB::table('arr_arriendos')->count())->toBe(1);
});

it('reprogramar revalida sin chocar consigo mismo y recalcula con la tarifa congelada', function () {
    $a = $this->s->reservar($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', Fabrica::operador());
    $a = $this->s->reprogramar($a, '2026-12-21', '2026-12-23', Fabrica::operador());
    expect($a->dias)->toBe(3)->and($a->total_base->clp)->toBe(75000)
        ->and(DB::table('arr_ocupaciones')->where('arriendo_id', $a->id)->value('fin'))->toStartWith('2026-12-23');
});

it('extender solo con administrar y MFA, cobra la extensión como cargo y revalida el tramo nuevo', function () {
    $a = Fabrica::arriendo($this->e, $this->c, '2026-12-09', '2026-12-11', 'entregado');
    Fabrica::arriendo($this->e, Fabrica::cliente('Otro', '22.222.222-2'), '2026-12-14', '2026-12-15');
    expect(fn () => $this->s->extender($a, '2026-12-13', Fabrica::operador()))->toThrow(ReglaDeArriendo::class)
        ->and(fn () => $this->s->extender($a, '2026-12-14', Fabrica::admin()))->toThrow(EquipoNoDisponible::class);
    $a = $this->s->extender($a, '2026-12-13', Fabrica::admin());
    $cargo = $a->cargos()->sole();
    expect($a->fin->format('Y-m-d'))->toBe('2026-12-13')
        ->and($cargo->tipo)->toBe('extension')->and($cargo->monto->clp)->toBe(50000);
});

it('el calendario público solo dice fecha y libre', function () {
    $this->s->reservar($this->c->id, $this->e->id, '2026-12-11', '2026-12-11', Fabrica::operador());
    $cal = app(Disponibilidad::class)->calendario($this->e, now()->toImmutable()->startOfDay(), 3);
    expect($cal)->toBe([
        ['fecha' => '2026-12-10', 'libre' => true],
        ['fecha' => '2026-12-11', 'libre' => false],
        ['fecha' => '2026-12-12', 'libre' => true],
    ]);
});

it('las solicitudes no bloquean, tienen tope y se convierten con las reglas de reserva', function () {
    $sol = app(Solicitudes::class);
    foreach (range(1, 5) as $i) {
        $ultima = $sol->crear($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', null);
    }
    expect(fn () => $sol->crear($this->c->id, $this->e->id, '2026-12-20', '2026-12-21', null))->toThrow(ReglaDeArriendo::class);
    expect(DB::table('arr_ocupaciones')->count())->toBe(0);
    $a = $sol->convertir($ultima, Fabrica::operador());
    expect($ultima->fresh()->estado)->toBe('convertida')->and($ultima->fresh()->arriendo_id)->toBe($a->id);
});

it('solo Disponibilidad toca arr_ocupaciones (garantía de un solo candado)', function () {
    $permitido = realpath(base_path('presets/modulos/arriendos/src/Disponibilidad/Disponibilidad.php'));
    $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('presets/modulos/arriendos/src')));
    foreach ($it as $f) {
        if ($f->getExtension() !== 'php' || realpath($f->getPathname()) === $permitido
            || str_ends_with($f->getPathname(), 'Models/Ocupacion.php')) {
            continue;
        }
        $txt = (string) file_get_contents($f->getPathname());
        expect($txt)->not->toContain('arr_ocupaciones', $f->getPathname())
            ->and($txt)->not->toMatch('/Ocupacion::(query|create|where)/', $f->getPathname());
    }
});
```

### Test de aceptación — `tests/Generador/Modulos/Arriendos/CarreraDeReservasTest.php`

Script hijo `tests/Generador/Modulos/Arriendos/carrera/operar.php` (literal):

```php
<?php

declare(strict_types=1);

// Uso: php operar.php <barrera_dir> <yo> <otro> <operacion> <arg_json>
require __DIR__.'/../../../../../vendor/autoload.php';
$app = require __DIR__.'/../../../../../bootstrap/app.php';
$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

use Hefesto\Modulos\Arriendos\Equipos\ServicioDeEquipos;
use Hefesto\Modulos\Arriendos\Excepciones\ReglaDeArriendo;
use Hefesto\Modulos\Arriendos\Models\Arriendo;
use Hefesto\Modulos\Arriendos\Models\Equipo;
use Hefesto\Modulos\Arriendos\Transiciones\ServicioDeArriendos;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

[$_, $dir, $yo, $otro, $op, $json] = $argv;
$arg = json_decode($json, true, flags: JSON_THROW_ON_ERROR);
Arranque::registrarModulos();
Arranque::conTenant('CARRERA');
\Illuminate\Support\Carbon::setTestNow('2026-12-10 10:00:00');

DB::beginTransaction();
DB::table('arr_ocupaciones')->count(); // lectura normal antes del candado: fija la foto en MariaDB (trampa del Diagnóstico)
touch("$dir/$yo");
$t = microtime(true);
while (! file_exists("$dir/$otro") && microtime(true) - $t < 10) {
    usleep(10_000);
}
try {
    match ($op) {
        'reservar' => app(ServicioDeArriendos::class)->reservar($arg['cliente'], $arg['equipo'], $arg['inicio'], $arg['fin'], Fabrica::operador()),
        'mantencion' => app(ServicioDeEquipos::class)->enviarAMantencion(Equipo::query()->findOrFail($arg['equipo']), 'revisión', Fabrica::operador()),
        'extender' => app(ServicioDeArriendos::class)->extender(Arriendo::query()->findOrFail($arg['arriendo']), $arg['fin'], Fabrica::admin()),
    };
    DB::commit();
    echo json_encode(['ok' => true]);
} catch (ReglaDeArriendo $e) {
    DB::rollBack();
    echo json_encode(['ok' => false, 'error' => $e::class]);
}
```

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Excepciones\EquipoNoDisponible;
use Illuminate\Support\Facades\DB;
use Symfony\Component\Process\Process;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    if (DB::connection()->getDriverName() === 'sqlite') {
        $this->markTestSkipped('La carrera necesita un servidor real (MariaDB o Postgres): corre en el CI.');
    }
    Arranque::registrarModulos();
    Arranque::migrar();
    Arranque::conTenant('CARRERA');
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->dir = sys_get_temp_dir().'/arr-carrera-'.bin2hex(random_bytes(4));
    mkdir($this->dir);
});

afterEach(function () {
    if (DB::connection()->getDriverName() === 'sqlite') {
        return;
    }
    foreach (['arr_cargos', 'arr_ocupaciones', 'arr_garantias', 'arr_mantenciones', 'arr_arriendos', 'arr_secuencias', 'arr_equipos', 'com_transiciones', 'com_outbox'] as $t) {
        DB::table($t)->where('tenant_id', 'CARRERA')->delete();
    }
    DB::table('cli_clientes')->where('tenant_id', 'CARRERA')->delete();
});

function correrEnParalelo(string $dir, array $a, array $b): array
{
    $script = base_path('tests/Generador/Modulos/Arriendos/carrera/operar.php');
    $p1 = new Process(['php', $script, $dir, 'uno', 'dos', $a[0], json_encode($a[1])], base_path());
    $p2 = new Process(['php', $script, $dir, 'dos', 'uno', $b[0], json_encode($b[1])], base_path());
    $p1->start();
    $p2->start();
    $p1->wait();
    $p2->wait();
    expect($p1->getExitCode())->toBe(0, $p1->getErrorOutput())->and($p2->getExitCode())->toBe(0, $p2->getErrorOutput());

    return [json_decode($p1->getOutput(), true), json_decode($p2->getOutput(), true)];
}

it('dos reservas solapadas en paralelo: gana exactamente una', function () {
    $e = Fabrica::equipo(codigo: 'CAR-1');
    $c = Fabrica::cliente();
    expect(DB::transactionLevel())->toBe(0); // los hijos deben ver estos datos confirmados
    $r = correrEnParalelo($this->dir,
        ['reservar', ['cliente' => $c->id, 'equipo' => $e->id, 'inicio' => '2026-12-12', 'fin' => '2026-12-14']],
        ['reservar', ['cliente' => $c->id, 'equipo' => $e->id, 'inicio' => '2026-12-14', 'fin' => '2026-12-16']]);
    expect(collect($r)->where('ok', true)->count())->toBe(1)
        ->and(collect($r)->firstWhere('ok', false)['error'])->toBe(EquipoNoDisponible::class)
        ->and(DB::table('arr_ocupaciones')->where('tenant_id', 'CARRERA')->where('activa', true)->count())->toBe(1);
});

it('reserva contra envío a mantención en paralelo: el resultado es uno de los dos órdenes serializados', function () {
    $e = Fabrica::equipo(codigo: 'CAR-2');
    $c = Fabrica::cliente();
    [$reserva, $mantencion] = correrEnParalelo($this->dir,
        ['reservar', ['cliente' => $c->id, 'equipo' => $e->id, 'inicio' => '2026-12-12', 'fin' => '2026-12-14']],
        ['mantencion', ['equipo' => $e->id]]);
    $ocupaciones = DB::table('arr_ocupaciones')->where('tenant_id', 'CARRERA')->where('activa', true)->count();
    expect($mantencion['ok'])->toBeTrue()
        ->and(DB::table('arr_equipos')->where('id', $e->id)->value('estado'))->toBe('en_mantencion');
    // Orden 1: la reserva entró primero (S §5.3-12: la mantención no cancela reservas futuras).
    // Orden 2: la mantención entró primero y la reserva vio el equipo no disponible.
    expect($reserva['ok']
        ? $ocupaciones === 1
        : ($reserva['error'] === EquipoNoDisponible::class && $ocupaciones === 0))->toBeTrue();
});

it('reserva contra extensión del arriendo entregado en paralelo: gana exactamente una', function () {
    $e = Fabrica::equipo(codigo: 'CAR-3');
    $c = Fabrica::cliente();
    $entregado = Fabrica::arriendo($e, $c, '2026-12-09', '2026-12-11', 'entregado');
    $r = correrEnParalelo($this->dir,
        ['extender', ['arriendo' => $entregado->id, 'fin' => '2026-12-14']],
        ['reservar', ['cliente' => $c->id, 'equipo' => $e->id, 'inicio' => '2026-12-13', 'fin' => '2026-12-15']]);
    expect(collect($r)->where('ok', true)->count())->toBe(1)
        ->and(collect($r)->firstWhere('ok', false)['error'])->toBe(EquipoNoDisponible::class);
});

it('con Postgres y btree_gist la base rechaza dos ocupaciones solapadas aunque se salte la aplicación', function () {
    if (DB::connection()->getDriverName() !== 'pgsql' || DB::selectOne("select 1 as si from pg_extension where extname = 'btree_gist'") === null) {
        $this->markTestSkipped('Solo con Postgres y btree_gist instalada (restricción opcional, B-P8).');
    }
    $e = Fabrica::equipo(codigo: 'CAR-4');
    $a1 = Fabrica::arriendo($e, Fabrica::cliente(), '2026-12-20', '2026-12-22');
    $a2 = Fabrica::arriendo($e, Fabrica::cliente('Otro', '22.222.222-2'), '2026-12-25', '2026-12-26');
    DB::table('arr_ocupaciones')->where('arriendo_id', $a2->id)->update(['inicio' => '2026-12-22']);
})->throws(Illuminate\Database\QueryException::class);
```

**Datos del test de carrera.** Este archivo **no** usa `Arranque::preparar()` (no abre transacción), así que lo que
crea `Fabrica` queda confirmado y los hijos lo ven; `afterEach` lo borra por tenant. Un hijo que lanza algo distinto de
`ReglaDeArriendo` sale con código ≠ 0 y `correrEnParalelo` lo detecta (también un interbloqueo, que MariaDB corta con
error).

### Pasos
1. `bash $S/verificar.sh arriendos 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Arriendos/DisponibilidadTest.php'`
2. Implementar.
3. `bash $S/verificar.sh arriendos 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Arriendos/DisponibilidadTest.php tests/Generador/Modulos/Arriendos/CarreraDeReservasTest.php'`
   (la carrera sale `skipped` en SQLite; en el CI con MariaDB debe salir `passed`).
4. PHPStan y Pint con `3`.
5. Commit: `feat(arriendos): disponibilidad por días con candado por equipo y test de carrera`.

## Tarea 4 — Cobros, garantía en custodia y entrega

**Archivos:**
- `Arriendo implements Cobrable`: `saldoPendiente('ingreso')` = `total − pagadoNeto` (otra naturaleza → `Dinero::clp(0)`);
  `admiteCobro('abono','ingreso')` en `reservado|entregado|devuelto`, `admiteCobro('reembolso','ingreso')` en
  `reservado|cancelado`, todo lo demás `false`; `mediosPermitidos()` = `['efectivo','transferencia','tarjeta_externa']`.
- `GarantiaDeArriendo implements Cobrable`: naturaleza solo `custodia`; `saldoPendiente('custodia')` = `requerida − en custodia`;
  `abono` solo con el arriendo `reservado`; `reembolso` en `reservado|devuelto|cancelado` (nunca `entregado`); mismos medios.
- `src/Cobros/SaldosDeArriendo.php`: `de(Arriendo): Saldos` (`final readonly`: `total, pagado, saldo, garantiaRequerida,
  garantiaEnCustodia`, todos `Dinero`), con `Caja::pagadoNeto` y la suma de cargos no anulados. `total = total_base + Σcargos`.
- `src/Cobros/CobrosDeArriendo.php` (cada método: transacción, `lockForUpdate` del arriendo, validación, `Caja::cobrar`):
  - `abonar(Arriendo, Dinero, string $medio, string $referencia, Actor, string $clave, ?string $sesionCajaId = null)`:
    `arriendos.operar|administrar`; `monto` 1..100.000.000; **referencia no vacía en todos los medios** (S §5.3-8);
    `monto <= saldo` o `ReglaDeArriendo('El pago supera el saldo')`; `admiteCobro` o `ReglaDeArriendo`.
  - `reembolsar(...)`: `arriendos.administrar` + MFA; `monto <= pagado`.
  - `retenerGarantia(...)`: `arriendos.operar|administrar`; naturaleza `custodia`; `monto <= requerida − en custodia`.
  - `devolverGarantia(...)`: `arriendos.administrar` + MFA; en `entregado` lanza `ReglaDeArriendo('Devuelve primero el equipo')`.
  - Un medio fuera de `mediosPermitidos()` lo rechaza `caja` con `MedioNoPermitido`; el servicio no lo atrapa.
- `ServicioDeArriendos::entregar(Arriendo, string $recibe, string $condicion, bool $confirmado, Actor)`: `hoy ∈ [inicio, fin]`;
  candado del equipo y `verificar` (excluyendo el propio); ningún otro `entregado` del equipo; `pagado >= total` y
  `en custodia >= requerida` (si no, `ReglaDeArriendo('Falta pagar el arriendo o la garantía')`); `recibe`, `condicion`
  no vacíos y `$confirmado === true`; crea `Entrega` y transiciona.
- `src/Reportes/ReportesDeArriendos.php`: `ingresos(CarbonImmutable $desde, CarbonImmutable $hasta): Dinero` (cobros
  `naturaleza=ingreso` a arriendos, por fecha de cobro) y `garantiasEnCustodia(): Dinero`.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/CobrosYGarantiaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Cobros\CobrosDeArriendo;
use Hefesto\Modulos\Arriendos\Cobros\SaldosDeArriendo;
use Hefesto\Modulos\Arriendos\Excepciones\ReglaDeArriendo;
use Hefesto\Modulos\Arriendos\Reportes\ReportesDeArriendos;
use Hefesto\Modulos\Arriendos\Transiciones\ServicioDeArriendos;
use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\Cobrable;
use Hefesto\Modulos\Caja\Excepciones\MedioNoPermitido;
use Hefesto\Modulos\Caja\Models\Cobro;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->a = app(ServicioDeArriendos::class)->reservar(Fabrica::cliente()->id, Fabrica::equipo(25000, 100000)->id, '2026-12-10', '2026-12-11', Fabrica::operador());
    $this->cobros = app(CobrosDeArriendo::class);
});

it('arriendo y garantía son Cobrable con sus medios', function () {
    expect($this->a)->toBeInstanceOf(Cobrable::class)
        ->and($this->a->garantia)->toBeInstanceOf(Cobrable::class)
        ->and($this->a->mediosPermitidos())->toBe(['efectivo', 'transferencia', 'tarjeta_externa'])
        ->and($this->a->garantia->admiteCobro('abono', 'ingreso'))->toBeFalse()
        ->and($this->a->admiteCobro('abono', 'custodia'))->toBeFalse();
});

it('la garantía va en custodia y no cuenta como ingreso', function () {
    $this->cobros->abonar($this->a, Dinero::clp(50000), 'transferencia', 'TRF-1', Fabrica::operador(), 'c1');
    $this->cobros->retenerGarantia($this->a, Dinero::clp(100000), 'transferencia', 'TRF-2', Fabrica::operador(), 'c2');
    $s = app(SaldosDeArriendo::class)->de($this->a->fresh());
    expect($s->pagado->clp)->toBe(50000)->and($s->saldo->clp)->toBe(0)->and($s->garantiaEnCustodia->clp)->toBe(100000)
        ->and(Cobro::query()->where('naturaleza', 'custodia')->count())->toBe(1)
        ->and(app(Caja::class)->pagadoNeto($this->a->garantia, 'custodia')->clp)->toBe(100000)
        ->and(app(ReportesDeArriendos::class)->ingresos(now()->toImmutable()->startOfDay(), now()->toImmutable()->endOfDay())->clp)->toBe(50000)
        ->and(app(ReportesDeArriendos::class)->garantiasEnCustodia()->clp)->toBe(100000);
});

it('no se paga más que el saldo ni se retiene más que la garantía', function () {
    expect(fn () => $this->cobros->abonar($this->a, Dinero::clp(50001), 'transferencia', 'T', Fabrica::operador(), 'c3'))
        ->toThrow(ReglaDeArriendo::class, 'El pago supera el saldo')
        ->and(fn () => $this->cobros->retenerGarantia($this->a, Dinero::clp(100001), 'transferencia', 'T', Fabrica::operador(), 'c4'))
        ->toThrow(ReglaDeArriendo::class);
});

it('referencia obligatoria también en efectivo y crédito de cliente no se admite', function () {
    expect(fn () => $this->cobros->abonar($this->a, Dinero::clp(1000), 'efectivo', ' ', Fabrica::operador(), 'c5'))
        ->toThrow(ReglaDeArriendo::class)
        ->and(fn () => $this->cobros->abonar($this->a, Dinero::clp(1000), 'credito_cliente', 'X', Fabrica::operador(), 'c6'))
        ->toThrow(MedioNoPermitido::class);
});

it('la misma clave no duplica el cobro', function () {
    $this->cobros->abonar($this->a, Dinero::clp(1000), 'transferencia', 'T', Fabrica::operador(), 'misma');
    $this->cobros->abonar($this->a, Dinero::clp(1000), 'transferencia', 'T', Fabrica::operador(), 'misma');
    expect(app(SaldosDeArriendo::class)->de($this->a->fresh())->pagado->clp)->toBe(1000);
});

it('entregar exige pago completo y garantía completa (paridad domain.test.mjs:6)', function () {
    $s = app(ServicioDeArriendos::class);
    expect(fn () => $s->entregar($this->a, 'Juan', 'Sin observaciones', true, Fabrica::operador()))
        ->toThrow(ReglaDeArriendo::class, 'Falta pagar el arriendo o la garantía');
    $this->cobros->abonar($this->a, Dinero::clp(50000), 'transferencia', 'T1', Fabrica::operador(), 'e1');
    $this->cobros->retenerGarantia($this->a, Dinero::clp(100000), 'transferencia', 'T2', Fabrica::operador(), 'e2');
    expect(fn () => $s->entregar($this->a->fresh(), 'Juan', 'ok', false, Fabrica::operador()))->toThrow(ReglaDeArriendo::class);
    $s->entregar($this->a->fresh(), 'Juan', 'Sin observaciones', true, Fabrica::operador());
    expect($this->a->fresh()->estado)->toBe('entregado');
});

it('con el equipo entregado no se devuelve la garantía', function () {
    $this->cobros->abonar($this->a, Dinero::clp(50000), 'transferencia', 'T1', Fabrica::operador(), 'g1');
    $this->cobros->retenerGarantia($this->a, Dinero::clp(100000), 'transferencia', 'T2', Fabrica::operador(), 'g2');
    app(ServicioDeArriendos::class)->entregar($this->a->fresh(), 'Juan', 'ok', true, Fabrica::operador());
    $this->cobros->devolverGarantia($this->a->fresh(), Dinero::clp(100000), 'transferencia', 'T3', Fabrica::admin(), 'g3');
})->throws(ReglaDeArriendo::class, 'Devuelve primero el equipo');

it('reembolsar y devolver garantía exigen administrar con MFA', function () {
    $this->cobros->abonar($this->a, Dinero::clp(1000), 'transferencia', 'T', Fabrica::operador(), 'm1');
    $this->cobros->reembolsar($this->a->fresh(), Dinero::clp(1000), 'transferencia', 'T', Fabrica::admin(mfa: false), 'm2');
})->throws(ReglaDeArriendo::class);

it('fuera de rango de fechas no se entrega', function () {
    $this->travelTo(now()->setDate(2026, 12, 12));
    app(ServicioDeArriendos::class)->entregar($this->a, 'Juan', 'ok', true, Fabrica::operador());
})->throws(ReglaDeArriendo::class);
```

### Pasos
Rojo, verde, PHPStan y Pint con `verificar.sh arriendos 4` sobre `CobrosYGarantiaTest.php`. Commit:
`feat(arriendos): cobros como Cobrable, garantía en custodia y entrega con pago completo`.

## Tarea 5 — Cargos extra, devolución, cancelación con dinero y avisos

**Archivos:**
- `src/Cargos/CargosDeArriendo.php`:
  - `registrar(Arriendo, string $tipo, Dinero, string $motivo, string $referencia, Actor): Cargo`: tipos
    `danio|atraso|limpieza|otro` (`extension` solo lo crea el sistema); estados `entregado|devuelto`; monto 1..100.000.000;
    motivo y referencia no vacíos; `activity()` sin PII.
  - `anular(Cargo, string $motivo, Actor)`: `arriendos.administrar` + MFA; arriendo no `cerrado`; motivo ≥ 10.
- `ServicioDeArriendos::devolver(Arriendo, string $recibe, string $condicion, string $estadoEquipo, Actor)`:
  `estadoEquipo ∈ {operativo, requiere_mantencion}`; crea `Devolucion` (`devuelto_en = hoy`); libera la ocupación;
  transiciona; con `requiere_mantencion` llama a `ServicioDeEquipos::enviarAMantencion(..., Actor::sistema(), 'devolucion', $a->id)`
  en la misma transacción.
- `src/Reportes/ReportesDeArriendos.php`: `devolucionesPendientes(): Collection` (S §14-14), `atrasados()` (`entregado`,
  `fin < hoy`), `noRetirados()` (`reservado`, `fin < hoy`).
- Comandos (`src/Consola/`), programados a diario por el provider:
  - `arriendos:atrasados`: publica `arriendos.atrasado` (`{arriendo_id}`) en el outbox por cada atrasado; no cambia estado
    ni crea cargos (S §5.3-13, §12-3);
  - `arriendos:solicitudes-vencidas`: rechaza las `pendiente` con `inicio < hoy`, motivo «vencida».

### Test de aceptación — `tests/Generador/Modulos/Arriendos/CargosDevolucionYAvisosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Cargos\CargosDeArriendo;
use Hefesto\Modulos\Arriendos\Cobros\CobrosDeArriendo;
use Hefesto\Modulos\Arriendos\Cobros\SaldosDeArriendo;
use Hefesto\Modulos\Arriendos\Excepciones\ReglaDeArriendo;
use Hefesto\Modulos\Arriendos\Reportes\ReportesDeArriendos;
use Hefesto\Modulos\Arriendos\Solicitudes\Solicitudes;
use Hefesto\Modulos\Arriendos\Transiciones\ServicioDeArriendos;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->e = Fabrica::equipo(25000, 100000);
    $this->a = Fabrica::arriendo($this->e, Fabrica::cliente(), '2026-12-09', '2026-12-10', 'entregado');
});

it('un daño es un cargo que sube el saldo; la garantía no lo cubre (paridad domain.test.mjs:8)', function () {
    app(CargosDeArriendo::class)->registrar($this->a, 'danio', Dinero::clp(30000), 'Rayón en carcasa', 'FOTO-1', Fabrica::operador());
    $s = app(SaldosDeArriendo::class)->de($this->a->fresh());
    expect($s->total->clp)->toBe(80000)->and($s->garantiaRequerida->clp)->toBe(100000);
});

it('cargo sin motivo, en reservado o de tipo extension manual se rechaza', function () {
    $c = app(CargosDeArriendo::class);
    $reservado = Fabrica::arriendo(Fabrica::equipo(codigo: 'EQ-2'), Fabrica::cliente(), '2026-12-20', '2026-12-21');
    expect(fn () => $c->registrar($this->a, 'otro', Dinero::clp(1), ' ', 'R', Fabrica::operador()))->toThrow(ReglaDeArriendo::class)
        ->and(fn () => $c->registrar($reservado, 'otro', Dinero::clp(1), 'm', 'R', Fabrica::operador()))->toThrow(ReglaDeArriendo::class)
        ->and(fn () => $c->registrar($this->a, 'extension', Dinero::clp(1), 'm', 'R', Fabrica::operador()))->toThrow(ReglaDeArriendo::class);
});

it('un cargo anulado deja de sumar', function () {
    $cargo = app(CargosDeArriendo::class)->registrar($this->a, 'limpieza', Dinero::clp(5000), 'Barro', 'R1', Fabrica::operador());
    app(CargosDeArriendo::class)->anular($cargo, 'cargo ingresado por error', Fabrica::admin());
    expect(app(SaldosDeArriendo::class)->de($this->a->fresh())->total->clp)->toBe(50000);
});

it('devolver con requiere_mantencion manda el equipo a mantención como sistema y libera la ocupación', function () {
    app(ServicioDeArriendos::class)->devolver($this->a, 'Pedro', 'Golpe en la base', 'requiere_mantencion', Fabrica::operador());
    expect($this->a->fresh()->estado)->toBe('devuelto')
        ->and($this->e->fresh()->estado)->toBe('en_mantencion')
        ->and($this->e->mantenciones()->sole()->origen)->toBe('devolucion')
        ->and($this->e->historialDeEstados()->latest('ocurrio_en')->first()->actor_rol)->toBe('sistema')
        ->and(DB::table('arr_ocupaciones')->where('arriendo_id', $this->a->id)->value('activa'))->toBeFalsy();
});

it('devolver exige recibe, condición y un estado de equipo válido', function () {
    app(ServicioDeArriendos::class)->devolver($this->a, 'Pedro', 'ok', 'roto', Fabrica::operador());
})->throws(ReglaDeArriendo::class);

it('cancelar con dinero aparece en devoluciones pendientes y se apaga al reembolsar', function () {
    $r = Fabrica::arriendo(Fabrica::equipo(codigo: 'EQ-3'), Fabrica::cliente(), '2026-12-20', '2026-12-21');
    app(CobrosDeArriendo::class)->abonar($r, Dinero::clp(10000), 'transferencia', 'T', Fabrica::operador(), 'k1');
    app(ServicioDeArriendos::class)->cancelar($r->fresh(), 'el cliente desistió', Fabrica::admin());
    expect(app(ReportesDeArriendos::class)->devolucionesPendientes()->pluck('id')->all())->toContain($r->id);
    app(CobrosDeArriendo::class)->reembolsar($r->fresh(), Dinero::clp(10000), 'transferencia', 'T', Fabrica::admin(), 'k2');
    expect(app(ReportesDeArriendos::class)->devolucionesPendientes()->pluck('id')->all())->not->toContain($r->id);
});

it('atrasados: aviso en el outbox, sin cambiar estado ni crear cargos', function () {
    $this->travelTo(now()->setDate(2026, 12, 12));
    $this->artisan('arriendos:atrasados')->assertExitCode(0);
    expect($this->a->fresh()->estado)->toBe('entregado')->and($this->a->cargos()->count())->toBe(0)
        ->and(DB::table('com_outbox')->where('tipo', 'arriendos.atrasado')->count())->toBe(1)
        ->and(app(ReportesDeArriendos::class)->atrasados()->pluck('id')->all())->toBe([$this->a->id]);
});

it('solicitudes pendientes con inicio pasado se rechazan como vencidas', function () {
    $sol = app(Solicitudes::class)->crear(Fabrica::cliente()->id, $this->e->id, '2026-12-11', '2026-12-12', 'hola');
    $this->travelTo(now()->setDate(2026, 12, 13));
    $this->artisan('arriendos:solicitudes-vencidas')->assertExitCode(0);
    expect($sol->fresh()->estado)->toBe('rechazada');
});
```

### Pasos
Rojo, verde, PHPStan y Pint con `verificar.sh arriendos 5` sobre `CargosDevolucionYAvisosTest.php`. Commit:
`feat(arriendos): cargos tipificados, devolución con mantención y avisos de atraso`.

## Tarea 6 — Cierre y ficha PDF vía documentos

**Archivos:**
- Provider: `Documentos::registrarTipo('ficha_arriendo', new TipoDeDocumento(tributario: false, anulacion: 'documento'))`.
- `resources/views/ficha.blade.php` (vista `arriendos::ficha`, `loadViewsFrom`): contenido de S §5.8; nombre y RUT del
  cliente desde la instantánea; contacto desde `clientes`. Si `$provisional`, encabezado «BORRADOR» y la leyenda
  «Registro administrativo. No constituye firma electrónica, factura ni boleta.»
- `src/Fichas/Fichas.php`:
  - `provisional(Arriendo): PdfGenerado` → `Impresor::pdf('arriendos::ficha', [...datos, 'provisional' => true])`. No guarda nada.
  - `nombreDeArchivo(Arriendo): string` = `ARR-{numero}.pdf`.
- `ServicioDeArriendos::cerrar(Arriendo, Actor)`: `pagado == total` exacto y `en custodia == 0`, si no
  `ReglaDeArriendo('Para cerrar, el saldo y la garantía en custodia deben quedar en cero')`; en la misma transacción crea el
  `Documento` `ficha_arriendo` (líneas: «Arriendo {equipo} {dias} días» con precio = `total_base`, `precio_incluye_iva`
  true; una línea por cargo no anulado) y llama a `emitir(fn ($doc) => $a->forceFill(['documento_id' => $doc->id])->save())`;
  luego transiciona a `cerrado`. Si algo falla, no queda documento.
- `src/Policies/ArriendoPolicy.php`: `verFicha(?Authenticatable $u, Arriendo $a)`: staff con `arriendos.ver` del tenant, o
  el `Customer` cuyo `Cliente` (`customer_id`) es el del arriendo.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/CierreYFichaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Cobros\CobrosDeArriendo;
use Hefesto\Modulos\Arriendos\Excepciones\ReglaDeArriendo;
use Hefesto\Modulos\Arriendos\Fichas\Fichas;
use Hefesto\Modulos\Arriendos\Transiciones\ServicioDeArriendos;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Documentos\Models\Documento;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->s = app(ServicioDeArriendos::class);
    $this->c = app(CobrosDeArriendo::class);
    $this->a = $this->s->reservar(Fabrica::cliente('Ana Pérez')->id, Fabrica::equipo(25000, 100000)->id, '2026-12-10', '2026-12-11', Fabrica::operador());
    $this->c->abonar($this->a, Dinero::clp(50000), 'transferencia', 'T1', Fabrica::operador(), 'f1');
    $this->c->retenerGarantia($this->a, Dinero::clp(100000), 'transferencia', 'T2', Fabrica::operador(), 'f2');
    $this->s->entregar($this->a->fresh(), 'Juan', 'ok', true, Fabrica::operador());
    $this->s->devolver($this->a->fresh(), 'Juan', 'ok', 'operativo', Fabrica::operador());
});

it('no cierra con garantía en custodia (paridad domain.ts:22)', function () {
    $this->s->cerrar($this->a->fresh(), Fabrica::operador());
})->throws(ReglaDeArriendo::class, 'Para cerrar, el saldo y la garantía en custodia deben quedar en cero');

it('al cerrar emite la ficha definitiva, sin la garantía, con total igual al del arriendo', function () {
    $this->c->devolverGarantia($this->a->fresh(), Dinero::clp(100000), 'transferencia', 'T3', Fabrica::admin(), 'f3');
    $this->s->cerrar($this->a->fresh(), Fabrica::operador());
    $a = $this->a->fresh();
    $doc = Documento::query()->findOrFail($a->documento_id);
    expect($a->estado)->toBe('cerrado')->and($doc->tipo)->toBe('ficha_arriendo')
        ->and($doc->total->clp)->toBe(50000)->and($doc->pdf_sha256)->not->toBeEmpty()
        ->and($doc->lineas()->count())->toBe(1)
        ->and(DB::table('com_outbox')->where('tipo', 'documento.emitido')->count())->toBe(1);
});

it('si el cierre falla no queda documento', function () {
    try { $this->s->cerrar($this->a->fresh(), Fabrica::operador()); } catch (ReglaDeArriendo) {}
    expect(Documento::query()->count())->toBe(0)->and($this->a->fresh()->documento_id)->toBeNull();
});

it('la ficha provisional es un PDF BORRADOR que no se guarda', function () {
    $antes = DB::table('doc_documentos')->count();
    $pdf = app(Fichas::class)->provisional($this->a->fresh());
    expect(substr($pdf->bytes, 0, 4))->toBe('%PDF')->and($pdf->sha256)->toMatch('/\A[0-9a-f]{64}\z/')
        ->and(DB::table('doc_documentos')->count())->toBe($antes)
        ->and(app(Fichas::class)->nombreDeArchivo($this->a))->toBe('ARR-4001.pdf');
});

it('otro tenant no ve el arriendo ni su ficha', function () {
    Arranque::conTenant('B');
    expect(\Hefesto\Modulos\Arriendos\Models\Arriendo::query()->find($this->a->id))->toBeNull();
});
```

### Pasos
Rojo, verde, PHPStan y Pint con `verificar.sh arriendos 6` sobre `CierreYFichaTest.php`. Commit:
`feat(arriendos): cierre con ficha definitiva emitida por documentos y ficha provisional`.

## Tarea 7 — Panel Filament del staff

**Archivos** (`src/Filament/`; Livewire `->spa()` lo da el panel existente):
- `ArriendosPlugin` (Filament `Plugin`, con `recursos(): list<class-string>` que usa `register()`) que registra `EquipoResource`, `ArriendoResource`, `SolicitudResource`,
  `MantencionResource` y la página `ReportesDeArriendos`. Grupo de navegación «Arriendos».
- `src/Filament/OperacionesDePanel.php`: un método por acción (`reservar`, `reprogramar`, `extender`, `entregar`,
  `devolver`, `cerrar`, `cancelar`, `abonar`, `reembolsar`, `retenerGarantia`, `devolverGarantia`, `registrarCargo`,
  `anularCargo`, `enviarAMantencion`, `liberar`, `darDeBaja`, `convertirSolicitud`, `rechazarSolicitud`). Cada uno recibe
  `(Model $registro, array $data, Authenticatable $usuario)`, arma `Actor::desdeUsuario`, llama al servicio y devuelve
  `ResultadoDeOperacion{ok: bool, mensaje: string}`: éxito «Listo.»; `ReglaDeArriendo` → su mensaje; `TransitionDenied` →
  `StateMachineActions::message($e->result->code)`; `MedioNoPermitido` → «Ese medio de pago no está permitido.». Nunca
  incluye datos del cliente en el mensaje.
- Las acciones de los recursos (`Action::make(...)`) llaman a `OperacionesDePanel` y muestran el `mensaje` con
  `Notification`. Ninguna acción llama a `transition()` ni usa `StateMachineActions::for()`.
- Formularios sin campos de tarifa, días, total ni monto de garantía en la reserva (S §6).
- Provider: `ExtensionesDeRecurso::registrar(ClienteResource::class, 'pestanas', fn () => [ArriendosDelClienteRelationManager::class])`
  solo si existe la clase `ClienteResource` de `clientes`.
- `ArriendoResource::canViewAny()` = `Gate::allows('arriendos.ver')`.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/PanelTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Filament\ArriendosPlugin;
use Hefesto\Modulos\Arriendos\Filament\OperacionesDePanel;
use Hefesto\Modulos\Arriendos\Filament\Resources\ArriendoResource;
use Hefesto\Modulos\Arriendos\Filament\Resources\EquipoResource;
use Hefesto\Modulos\Arriendos\Models\Arriendo;
use Hefesto\Modulos\Arriendos\Seguridad\MfaReciente;
use Hefesto\Modulos\Comun\Filament\ExtensionesDeRecurso;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Gate;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->usuario = (new User)->forceFill(['id' => 7]);
    $this->habilidades = ['arriendos.operar', 'arriendos.ver'];
    foreach (['arriendos.administrar', 'arriendos.operar', 'arriendos.ver'] as $h) {
        Gate::define($h, fn () => in_array($h, $this->habilidades, true));
    }
    app()->instance(MfaReciente::class, new class implements MfaReciente { public function fresco(): bool { return false; } });
});

it('el plugin registra los recursos del staff sobre los modelos del módulo', function () {
    expect(ArriendosPlugin::make()->recursos())->toContain(ArriendoResource::class, EquipoResource::class)
        ->and(ArriendoResource::getModel())->toBe(Arriendo::class);
});

it('reservar desde el panel ignora tarifa y total enviados por el formulario', function () {
    $e = Fabrica::equipo(25000, 100000);
    $r = app(OperacionesDePanel::class)->reservar($e, [
        'cliente_id' => Fabrica::cliente()->id, 'inicio' => '2026-12-10', 'fin' => '2026-12-11',
        'tarifa_diaria' => 1, 'total_base' => 1,
    ], $this->usuario);
    expect($r->ok)->toBeTrue()->and(Arriendo::query()->sole()->total_base->clp)->toBe(50000);
});

it('cancelar sin MFA fresco devuelve el texto de step-up y no cambia el estado', function () {
    $this->habilidades[] = 'arriendos.administrar';
    $a = Fabrica::arriendo(Fabrica::equipo(), Fabrica::cliente('Ana Pérez'), '2026-12-12', '2026-12-13');
    $r = app(OperacionesDePanel::class)->cancelar($a, ['motivo' => 'el cliente desistió'], $this->usuario);
    expect($r->ok)->toBeFalse()->and($r->mensaje)->toContain('segundo factor')->not->toContain('Ana')
        ->and($a->fresh()->estado)->toBe('reservado');
});

it('una regla de negocio llega como mensaje, nunca como excepción', function () {
    $a = Fabrica::arriendo(Fabrica::equipo(), Fabrica::cliente(), '2026-12-10', '2026-12-11');
    $r = app(OperacionesDePanel::class)->entregar($a, ['recibe' => 'Juan', 'condicion' => 'ok', 'confirmado' => true], $this->usuario);
    expect($r->ok)->toBeFalse()->and($r->mensaje)->toBe('Falta pagar el arriendo o la garantía');
});

it('ninguna clase del panel transiciona directo', function () {
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('presets/modulos/arriendos/src/Filament'))) as $f) {
        if ($f->getExtension() === 'php') {
            $txt = (string) file_get_contents($f->getPathname());
            expect($txt)->not->toContain('->transition(')->and($txt)->not->toContain('StateMachineActions::for(');
        }
    }
});

it('agrega la pestaña de arriendos al recurso de Cliente si existe', function () {
    $recurso = 'Hefesto\\Modulos\\Clientes\\Filament\\Resources\\ClienteResource';
    if (! class_exists($recurso)) {
        $this->markTestSkipped('clientes sin recurso Filament');
    }
    expect(ExtensionesDeRecurso::para($recurso, 'pestanas'))->not->toBeEmpty();
});
```

### Pasos
Rojo, verde, PHPStan y Pint con `verificar.sh arriendos 7` sobre `PanelTest.php`. Commit:
`feat(arriendos): panel Filament del staff que opera solo a través de los servicios`.

## Tarea 8 — Importador del MVP

**Archivos:**
- `src/Importacion/MapeadorDeArriendos.php` implementa `Mapeador`: `formato()` = `hefesto-arriendos`;
  `colecciones()` = `['settings','assets','rentals','payments','charges','history','audit']`; `dependeDe()` = `['customers']`;
  `mapear()` según S §8:
  - `assets[]` → `Equipo` (código duplicado → error de corrida); `Mantenimiento` → `en_mantencion` + mantención `manual`;
  - `rentals[]` → `Arriendo` con `numero` = id numérico, estado en minúsculas sin transiciones, instantánea desde
    `customerSnapshot` (sin contacto), entregas/devoluciones, garantía, ocupación activa si `Reservado|Entregado`;
    **antes de escribir** llama a `Disponibilidad::traslapesEntre()` con las ocupaciones activas y, si hay, falla la
    corrida; escribe las ocupaciones con `Disponibilidad::ocupar()` (la prueba de arquitectura de la Tarea 3 sigue valiendo);
  - `payments[]` → `Caja::cobrar(..., origen: 'importado', sesionCajaId: null)`; `kind=Arriendo` → naturaleza `ingreso`,
    `Garantía` → `custodia`; signo → abono/reembolso; medio de la fuente o `desconocido`;
  - `charges[]` → `Cargo` `tipo=otro`; `history[]`/`audit[]` → `activity()->useLog('importado')` sin PII (D-P7);
  - `settings.terms` → `arr_configuracion.terminos`; emisor a `doc_emisores` solo si el tenant no tiene.
  - Inconsistencias de negocio (cerrado con saldo, reservado con inicio pasado) → advertencias del informe.
  - Al final fija `arr_secuencias.siguiente = max(numero) + 1`.
- Provider: `Importador::registrar(new MapeadorDeArriendos)`.
- Fixtures `tests/Generador/Modulos/Arriendos/fixtures/mvp-respaldo.json`: sobre del CLI
  `{"format":"hefesto-arriendos","version":1,"exportedAt":"2026-11-30T12:00:00Z","state":{...}}` con 2 clientes (RUT
  `11.111.111-1` y `22.222.222-2`), 2 equipos (uno `Mantenimiento`), 3 arriendos (`Cerrado` id 4001, `Entregado` id 4002,
  `Reservado` id 4003), pagos de arriendo y garantía (uno de garantía negativo, `Devolución manual`), 1 cargo, 1 entrada
  de `history`. Datos ficticios, sin PII real. `mvp-solapado.json`: igual pero 4003 solapa con 4002 en el mismo equipo.
  `mvp-rut-invalido.json`: igual a `mvp-respaldo.json` con un cliente sin arriendos y RUT `11.111.111-2`.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/ImportacionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Models\Arriendo;
use Hefesto\Modulos\Arriendos\Models\Equipo;
use Hefesto\Modulos\Arriendos\Numeracion\SecuenciaDeArriendos;
use Hefesto\Modulos\Caja\Models\Cobro;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $this->fx = fn (string $n) => base_path("tests/Generador/Modulos/Arriendos/fixtures/$n");
});

function importar(string $archivo, array $extra = []): int
{
    return test()->artisan('importar:estado', ['archivo' => $archivo, '--formato' => 'hefesto-arriendos', '--ejecutar' => true, '--seudonimizar' => true] + $extra)->run();
}

it('un ensayo no escribe nada', function () {
    $this->artisan('importar:estado', ['archivo' => ($this->fx)('mvp-respaldo.json'), '--formato' => 'hefesto-arriendos'])->assertExitCode(0);
    expect(Arriendo::query()->count())->toBe(0);
});

it('importa el sobre con version, estados tal cual, cobros importados sin sesión y numeración siguiente', function () {
    expect(importar(($this->fx)('mvp-respaldo.json')))->toBe(0);
    expect(Arriendo::query()->orderBy('numero')->pluck('estado', 'numero')->all())->toBe([4001 => 'cerrado', 4002 => 'entregado', 4003 => 'reservado'])
        ->and(Equipo::query()->where('estado', 'en_mantencion')->count())->toBe(1)
        ->and(Cobro::query()->where('origen', 'importado')->whereNotNull('sesion_caja_id')->count())->toBe(0)
        ->and(Cobro::query()->where('naturaleza', 'custodia')->where('tipo', 'reembolso')->count())->toBe(1)
        ->and(DB::table('arr_ocupaciones')->where('activa', true)->count())->toBe(2)
        ->and(DB::table('com_transiciones')->count())->toBe(0)
        ->and(app(SecuenciaDeArriendos::class)->siguiente())->toBe(4004);
});

it('la segunda corrida no crea nada y la plata cuadra al peso', function () {
    importar(($this->fx)('mvp-respaldo.json'));
    $antes = [Arriendo::query()->count(), Cobro::query()->count(), Cobro::query()->sum('monto')];
    expect(importar(($this->fx)('mvp-respaldo.json')))->toBe(0);
    expect([Arriendo::query()->count(), Cobro::query()->count(), Cobro::query()->sum('monto')])->toBe($antes);
    $corrida = DB::table('imp_corridas')->latest('inicio')->first();
    $conteos = json_decode((string) $corrida->conteos_json, true);
    expect($conteos['rentals']['creados'] ?? null)->toBe(0);
});

it('ocupaciones solapadas rechazan la corrida entera', function () {
    expect(importar(($this->fx)('mvp-solapado.json')))->not->toBe(0);
    expect(Arriendo::query()->count())->toBe(0)->and(Equipo::query()->count())->toBe(0);
});

it('RUT inválido: se rechaza por omisión y entra como prospecto con la opción', function () {
    expect(importar(($this->fx)('mvp-rut-invalido.json')))->not->toBe(0);
    expect(Arriendo::query()->count())->toBe(0);
    expect(importar(($this->fx)('mvp-rut-invalido.json'), ['--rut-invalido' => 'prospecto']))->toBe(0);
    expect(Arriendo::query()->count())->toBe(3);
});

it('el historial importado no deja PII en activity_log', function () {
    importar(($this->fx)('mvp-respaldo.json'));
    $props = DB::table('activity_log')->where('log_name', 'importado')->pluck('properties')->implode(' ');
    expect($props)->not->toContain('11.111.111')->not->toContain('11111111');
});
```

### Pasos
Rojo, verde, PHPStan y Pint con `verificar.sh arriendos 8` sobre `ImportacionTest.php`. Commit:
`feat(arriendos): importador idempotente del estado JSON del MVP`.

## Tarea 9 — Ley 21.719: exportar y suprimir con `FuenteDeDatosDelCliente`

**Archivos:**
- `src/Privacidad/FuenteDeArriendos.php` implementa `FuenteDeDatosDelCliente`:
  - `clave()` = `'arriendos'`;
  - `exportar(Cliente)`: `['arriendos' => [...], 'solicitudes' => [...]]` con número, estado, fechas, equipo (código y
    nombre), `total_base`, cargos, entrega y devolución (descifradas), y solicitudes con su mensaje;
  - `suprimir(Cliente, string $fundamento)`: si hay arriendos `reservado|entregado` lanza
    `SupresionVetadaPorArriendosActivos` (`\DomainException`); si no, en los arriendos con cobros o cerrados reemplaza
    `cliente_nombre`/`cliente_rut` por seudónimos HMAC deterministas: `$h = hash_hmac('sha256', 'arriendos.seudonimo|'.$cliente->id,
    base64_decode(config('comun.indice.claves')[config('comun.indice.actual')]))`; RUT = cuerpo
    `50000000 + (hexdec(substr($h, 0, 7)) % 40000000)` con su DV por módulo 11 (formato válido para `Rut::parse`);
    nombre = `'Titular suprimido '.substr($h, 0, 8)`; en los sin dinero, anonimiza; purga `recibe`, `condicion`, `mensaje`,
    `motivo_cancelacion`; deja `activity()->withProperties(['fundamento' => $fundamento, 'arriendos' => n])->log('supresion')`.
- Provider: `Clientes::registrarFuente(app(FuenteDeArriendos::class))`.

### Test de aceptación — `tests/Generador/Modulos/Arriendos/PrivacidadTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Arriendos\Privacidad\SupresionVetadaPorArriendosActivos;
use Hefesto\Modulos\Clientes\Privacidad\ExportacionDeCliente;
use Hefesto\Modulos\Clientes\Privacidad\SupresionDeCliente;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Arriendos\Arranque;
use Tests\Generador\Modulos\Arriendos\Fabrica;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(now()->setDate(2026, 12, 10)->setTime(10, 0));
    $this->cli = Fabrica::cliente('Ana Pérez', '11.111.111-1');
});

it('la exportación del cliente trae el bloque arriendos descifrado', function () {
    $a = Fabrica::arriendo(Fabrica::equipo(), $this->cli, '2026-12-01', '2026-12-02', 'cerrado');
    $a->entrega()->create(['recibe' => 'Ana Pérez', 'condicion' => 'Nueva', 'entregado_en' => now(), 'registrado_por' => '7']);
    $datos = app(ExportacionDeCliente::class)->exportar($this->cli);
    expect($datos)->toHaveKey('arriendos')
        ->and($datos['arriendos']['arriendos'][0]['numero'])->toBe($a->numero)
        ->and($datos['arriendos']['arriendos'][0]['entrega']['recibe'])->toBe('Ana Pérez');
});

it('con un arriendo activo la supresión entera se revierte', function () {
    Fabrica::arriendo(Fabrica::equipo(), $this->cli, '2026-12-10', '2026-12-11', 'entregado');
    expect(fn () => app(SupresionDeCliente::class)->suprimir($this->cli, 'solicitud del titular'))
        ->toThrow(SupresionVetadaPorArriendosActivos::class);
    expect($this->cli->fresh()->nombre)->toBe('Ana Pérez');
});

it('suprimir seudonimiza instantáneas de arriendos con dinero y purga los textos libres', function () {
    $a = Fabrica::arriendo(Fabrica::equipo(), $this->cli, '2026-12-01', '2026-12-02', 'cerrado');
    $a->entrega()->create(['recibe' => 'Ana Pérez', 'condicion' => 'Nueva', 'entregado_en' => now(), 'registrado_por' => '7']);
    app(SupresionDeCliente::class)->suprimir($this->cli, 'solicitud del titular');
    $a = $a->fresh();
    expect($a->cliente_nombre)->not->toBe('Ana Pérez')
        ->and(\Hefesto\Chile\Rut::parse((string) $a->cliente_rut)->canonical())->not->toBe('11111111-1')
        ->and($a->entrega->recibe)->toBeNull()
        ->and($a->total_base->clp)->toBe(50000);
    $props = DB::table('activity_log')->where('description', 'supresion')->pluck('properties')->implode(' ');
    expect($props)->toContain('solicitud del titular')->not->toContain('Ana');
});

it('la seudonimización es determinista para el mismo titular', function () {
    $a1 = Fabrica::arriendo(Fabrica::equipo(codigo: 'E1'), $this->cli, '2026-12-01', '2026-12-02', 'cerrado');
    $a2 = Fabrica::arriendo(Fabrica::equipo(codigo: 'E2'), $this->cli, '2026-12-03', '2026-12-04', 'cerrado');
    app(SupresionDeCliente::class)->suprimir($this->cli, 'solicitud del titular');
    expect($a1->fresh()->cliente_rut)->toBe($a2->fresh()->cliente_rut);
});

it('no queda PII en activity_log ni en com_transiciones del módulo', function () {
    Fabrica::arriendo(Fabrica::equipo(), $this->cli, '2026-12-01', '2026-12-02', 'cerrado');
    app(SupresionDeCliente::class)->suprimir($this->cli, 'solicitud del titular');
    $todo = DB::table('activity_log')->pluck('properties')->implode(' ').DB::table('com_transiciones')->pluck('motivo')->implode(' ');
    expect($todo)->not->toContain('Ana Pérez')->not->toContain('11.111.111-1');
});
```

### Pasos
Rojo, verde, PHPStan y Pint con `verificar.sh arriendos 9` sobre `PrivacidadTest.php`. Commit:
`feat(arriendos): exportación y supresión del titular vía FuenteDeDatosDelCliente`.

## Verificación final

- `bash $S/verificar.sh arriendos final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Arriendos'`
- `bash $S/verificar.sh arriendos final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh arriendos final './vendor/bin/pint --test presets/modulos/arriendos tests/Generador/Modulos/Arriendos'`
- `bash $S/verificar.sh arriendos final 'red-team-fuzzer .'`
- `bash $S/verificar.sh arriendos final 'universal-pattern-detector --with-semgrep .'`
- La suite con MariaDB la corre el CI del PR. **Criterio de cierre:** el log del CI muestra `CarreraDeReservasTest`
  con sus casos `passed` (no `skipped`). Sin eso, el plan no está terminado.

## Fuera de alcance

- **Las 5 pantallas públicas Inertia + React (P-1 a P-5 de S §5.7) y la landing Blade `/arriendos`.** Van a un plan
  posterior, después de la **parada con César** sobre el diseño (y del kit `@hefesto/ui`). Este plan solo deja el dominio
  que esas pantallas usarán (`Solicitudes::crear`, `Disponibilidad::calendario`, `Fichas`, policy).
- RLS de Postgres (`Rls::habilitar`, plan `nucleo-comun-rls`, C-V6): migración aditiva cuando esté en develop.
- `#[Tratamiento]` y `registro:tratamiento --estricto` (`feature/registro-21719`, no está en develop).
- Importación desde Odoo (S §8): solo si algún cliente lo usó.
- Multas automáticas, cargo por cancelación, varios equipos por arriendo, cobro en línea (R1), DTE (R2), WhatsApp (R7).
- Instalar `btree_gist` (infraestructura, opcional). Ninguna migración crea extensiones.
- Docker, navegador, VMs, `pkill -f`, subir el cupo de carga-segura, push.

PLAN_LISTO
