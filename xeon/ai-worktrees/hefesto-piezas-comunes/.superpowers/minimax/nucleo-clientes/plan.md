# Plan: módulo `clientes` del núcleo (piezas comunes §1.0, plan 2 de 7)

Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`, secciones §6, anexo B (P5), anexo C (V4, V7, V8) y anexo D (P-9, P-11). Commit 6783e35c.
Depende del plan `nucleo-comun` (`.superpowers/minimax/nucleo-comun/plan.md`): este plan arranca cuando `comun` esté aprobado en esta misma rama.
**Depende también de `nucleo-caja`** (decisión del arquitecto, 1-dic): `CuentaCorriente` tiene un solo contrato, el de caja (`Hefesto\Modulos\Caja\Contratos\CuentaCorriente`, `.superpowers/minimax/nucleo-caja/plan.md`, Tarea 1), y `clientes` lo implementa directamente, sin adaptador. Por eso `caja` se construye y se aprueba antes que este plan.
**Origen de un cargo (decisión del arquitecto, 1-dic):** el contrato recibe un `Hefesto\Modulos\Caja\Contratos\OrigenDeCargo` (`origenTipo()`, `origenId()`), no un `Cobro`. `clientes` se construye con **solo la interfaz de caja**, sin su lógica: no usa `Caja`, `Cobro` ni las tablas `caj_*`. `Cobro` la implementa (`'caja.cobro'`) y `distribuidora` la implementa en su pedido (`'distribucion.pedido'`) para cargar crédito comercial sin un cobro de caja.
Entidad: Hefesto. Base: `origin/develop` a62d497a. Rama: `feature/nucleo-piezas-comunes-spec`.

## Diagnóstico

- **Contratos ARCOP de `hefesto/laravel-shared`** (v0.1.0, instalado en la raíz; vendor `vendor/hefesto/laravel-shared/src/Privacidad/`):
  - `Contratos/TitularDeDatos.php`: `titularNombre(): string`, `titularDocumento(): string`, `exportarDatosPersonales(): array`, `purgarDatosSensibles(): void` («borrado real… la ley pide supresión»), `anonimizar(): void` («sin capacidad de reidentificación, conservando lo que sirve para estadística»), `camposRectificables(): list<string>`, `fechaNacimientoTitular(): ?\DateTimeInterface` (null = edad no acreditada).
  - `Contratos/BuscaTitulares.php`: `buscar(string $termino): array<int|string,string>` (clave => etiqueta) y `encontrar(int|string $clave): (Model&TitularDeDatos)|null`.
  - `Contratos/PropagaSupresion.php`: `propagar(TitularDeDatos $titular, string $documento): ResultadoDePropagacion`. Está pensado para registros federados (maestro), no para las copias que guardan las verticales.
  - `ExportacionDeDatos.php:90` arma la exportación con `'datos' => $titular->exportarDatosPersonales()`.
  - `Supresiones::aplicar(Solicitud, string $fundamento, …)` toma `$solicitud->titular` (morph) y termina llamando `anonimizar`/`purgarDatosSensibles` del titular (`Supresiones.php` ~:9828-15457 en offsets).
  - Conclusión: el gancho de las verticales (V4/P-9) se cuelga **dentro** de `Cliente::exportarDatosPersonales()` y `Cliente::anonimizar()`/`purgarDatosSensibles()`. Así entra solo por el flujo ARCOP existente, sin otro mecanismo. `anonimizar()` no recibe el fundamento, así que el contrato de las verticales tampoco lo recibe (diferencia con la spec V4, decidida aquí).
- **`BuscaTitulares` está enlazado una sola vez**: `app/Providers/AppServiceProvider.php:63`, `bind(BuscaTitulares::class, BuscadorDePersonas::class)`.
  - `app/Privacidad/BuscadorDePersonas.php:39` busca con LIKE en claro; `:65` hace `encontrar` por `Persona::query()->find($clave)`.
  - El compuesto debe envolver lo previo con `$this->app->extend(...)`, sin reemplazar el binding a mano. Así un sistema sin `Persona` sigue funcionando.
- **`CifradoCast`** (`Privacidad/CifradoCast.php`):
  - `__construct(?string $formato = null)`, con `'array'` como formato opcional;
  - métodos `get` y `set`, más los estáticos `cifrar(string)`, `descifrar(?string)`, `estaCifrado(?string)` y `columnasCifradasDe(Model)`;
  - lanza si el texto fue manipulado. Se usa `CifradoCast::class` en `$casts`.
- **Permisos.** `spatie/laravel-permission` está instalado (migración `database/migrations/2026_06_01_164859_create_permission_tables.php`; `App\Models\User` usa `HasRoles`). Las habilidades `clientes.*` (anexo D, P-11) se crean como permisos con `Permission::findOrCreate`, y la policy pregunta `$user->can(...)`.
- **No existe `Customer` en develop** (U7 está en la rama `feature/cuenta-cliente-al-nucleo-spec`). Por eso `customer_id` se guarda como `string(64)` sin FK; la clase del modelo de cuenta queda en `config('clientes.modelo_cuenta')`, null por omisión.
- **Del plan `nucleo-comun`:**
  - `PerteneceATenant` y `TenantScope`;
  - `TieneCamposBuscables::camposBuscables()` y `scopeBuscarPor`;
  - `IndiceDeBusqueda::normalizar('rut'|'correo'|'telefono', …)`;
  - `Dinero` y `DineroCast`;
  - `Idempotencia::ejecutar(clave, entrada, Closure): array`;
  - `Transicion` y `com_transiciones` (`actor_id`, `actor_rol`), más el listener `Estados\RegistrarTransicion`;
  - `tests/Generador/Modulos/Comun/Arranque.php` (`registrarAutoload`, `conTenant`).
- **Contrato `CuentaCorriente` de caja** (`nucleo-caja/plan.md`, Tarea 1, bloque «`src/Contratos/CuentaCorriente.php`»):
  - `cargar(string $clienteId, Dinero $monto, OrigenDeCargo $origen): void`
  - `abonar(string $clienteId, Dinero $monto, OrigenDeCargo $origen): void`
  - `OrigenDeCargo` (mismo namespace `Hefesto\Modulos\Caja\Contratos`): `origenTipo(): string` y `origenId(): string`. La idempotencia de la cuenta es por (`origenTipo`, `origenId`).
  - `Caja::cobrar` llama a `cargar($clienteId, $monto, $cobro)` dentro de su transacción (el `Cobro` implementa `OrigenDeCargo` con `'caja.cobro'`) y deja que la excepción se propague para revertir el cobro (`nucleo-caja/plan.md`, Tarea 3, paso 8). Al anular o reembolsar un cobro a crédito, caja llama a `abonar` (o `cargar`) con un origen `'caja.reverso'` cuyo id es el de la anulación o del reembolso, un ULID de 26 caracteres (`nucleo-caja/plan.md`, Tarea 4).
  - El test de reflexión de caja (Tarea 1) fija estas firmas.
  - Antes de esta corrección, `clientes` tenía `cargar(Cliente, Dinero, ?docTipo, ?docId, ?clave): string` (respuesta a dev-6a, H3) y luego `Cobro $origen`. Las firmas no calzaban con distribuidora.
- **Veto de supresión** (respuesta a dev-6a #4; decisión 7 del arquitecto): mantenciones, distribuidora y soporte necesitan impedir la supresión mientras haya un contrato vigente o una obligación legal. Hoy `FuenteDeDatosDelCliente` solo exporta y suprime (Tarea 3), así que nadie puede vetarla.
- RUT de prueba válidos (DV mod 11): `11.111.111-1`, `22.222.222-2`, `12.345.678-5`; `11.111.111-2` es inválido.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? Sí: **Composite** en `BuscaTitularesCompuesto` y **Decorator** al envolver el binding previo de `BuscaTitulares`.

- **Composite.** Ver `claude-arquitecto.sh patron composite`; se aplica su regla de conveniencia (estructura parte-todo tratada de forma uniforme por el cliente). El módulo de privacidad trata «un buscador» y «la suma de buscadores» con la misma interfaz `BuscaTitulares`. Hay al menos 2 hojas reales (`Persona` y `Cliente`) y cada vertical futura con titulares suma otra.
- **Decorator.** Ver `claude-arquitecto.sh patron decorator`; se aplica su regla de conveniencia (extender el comportamiento de un objeto ya enlazado sin modificar su clase). El compuesto envuelve, con `app()->extend`, al buscador que ya enlazó la app, sin tocar `AppServiceProvider` ni `BuscadorDePersonas`.
- Se descarta **Observer** para las fuentes de las verticales: un arreglo de `FuenteDeDatosDelCliente` recorrido en orden basta, y la regla de Observer pide más de un caso real de notificación desacoplada.

> Antes de sellar, el arquitecto corre `claude-arquitecto.sh patron composite` y `patron decorator` y pega aquí, entre comillas, la línea «Regla de conveniencia» de cada uno.

## Global

- **Módulo.** Namespace `Hefesto\Modulos\Clientes\`, carpeta `presets/modulos/clientes/`, tablas `cli_` con ULID y `tenant_id string(64)` indexado. Los modelos usan `PerteneceATenant` de `comun`.
- **Tests.** En `tests/Generador/Modulos/Clientes/` (namespace `Tests\Generador\Modulos\Clientes`).
  - `Arranque.php` llama a `\Tests\Generador\Modulos\Comun\Arranque::registrarAutoload()` y a `\Tests\Generador\Modulos\Caja\Arranque::registrarAutoload()` (solo los contratos `CuentaCorriente` y `OrigenDeCargo` y las excepciones de caja; **no** registra `CajaServiceProvider`, no corre migraciones de caja y los tests de este módulo no usan `Cobro`), agrega el PSR-4 `Hefesto\Modulos\Clientes\` → `presets/modulos/clientes/src/` y registra `ComunServiceProvider` y `ClientesServiceProvider`.
  - Si no existe `cli_clientes`, corre `migrate:fresh --path=[database/migrations, presets/modulos/comun/database/migrations, presets/modulos/clientes/database/migrations]`; después abre la transacción por test, igual que el Arranque de comun.
  - Reexporta `conTenant()`.
  - Fija en `config`: `comun.indice.actual = 1` y `comun.indice.claves = [1 => base64_encode(str_repeat('k', 32))]`.
- **Dinero.** Siempre `Dinero`, nunca int suelto, y en columnas `bigint`.
- **PII.** Toda PII va con `CifradoCast`. Nunca PII en `activity_log` ni en mensajes de excepción: las excepciones de este módulo nombran el id del cliente, nunca su RUT ni su nombre.
- **Comandos de verificación.** Prefijo de Pest local: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`, y `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. PHPStan **completo** en cada tarea. Pint sobre `presets/modulos/clientes tests/Generador/Modulos/Clientes`.
- **Carga y commits.**
  - Lo pesado va por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y nunca con `pkill -f`. Nada de docker en local.
  - Commits en español con `git commit --only -- <rutas>`, sin atribución a IA.

## Tarea 1 — `Cliente` y `Contacto` con PII cifrada y búsqueda exacta

**Archivos:**

- `presets/modulos/clientes/README.md`: instalación (requiere `comun`), variables y lista de permisos.
- `config/clientes.php`: `['modelo_cuenta' => env('CLIENTES_MODELO_CUENTA')]`.
- Migración `database/migrations/0001_create_cli_clientes_table.php`:
  - campos: `ulid id`, `string tenant_id 64` indexado, `string tipo 16` (`persona` o `empresa`), `text nombre`, `string nombre_fantasia 160 nullable`, `text rut nullable`, `string rut_hash 80 nullable`, `text correo nullable`, `string correo_hash 80 nullable`, `text telefono nullable`, `string telefono_hash 80 nullable`, `text direccion nullable`, `text notas nullable`, `json etiquetas nullable`, `boolean activo default true`, `bigInteger limite_credito default 0`, `string customer_id 64 nullable`, `timestamp anonimizado_en nullable`, timestamps;
  - índices: `unique(['tenant_id','rut_hash'])`, `unique(['tenant_id','customer_id'])`, `index(['tenant_id','correo_hash'])`, `index(['tenant_id','telefono_hash'])`. Las unique con NULL admiten varios null en MariaDB, Postgres y SQLite.
- Migración `0002_create_cli_contactos_table.php`: `ulid id`, `string tenant_id 64` indexado, `foreignUlid cliente_id` constrained `cli_clientes` y `cascadeOnDelete`, `text nombre`, `string cargo 120 nullable`, `text correo nullable`, `string correo_hash 80 nullable`, `text telefono nullable`, `string telefono_hash 80 nullable`, timestamps.
- `src/Modelos/Cliente.php`:
  - traits `HasUlids`, `PerteneceATenant` y `TieneCamposBuscables`; tabla `cli_clientes`;
  - casts: `nombre`, `rut`, `correo`, `telefono`, `direccion` y `notas` → `CifradoCast::class`; `etiquetas` → `array`; `limite_credito` → `DineroCast`; `activo` → `bool`; `anonimizado_en` → `datetime`;
  - `camposBuscables()` = `['rut' => 'rut', 'correo' => 'correo', 'telefono' => 'telefono']`;
  - `contactos(): HasMany`;
  - en `saving`: `tipo` ∈ {persona, empresa} o `\InvalidArgumentException`; si `tipo=persona`, fuerza `nombre_fantasia=null`; si `rut` no es null, lo guarda en forma canónica (`IndiceDeBusqueda::normalizar('rut', …)`, que lanza ante un RUT inválido);
  - un RUT repetido en el mismo tenant lanza `ClienteDuplicado` (`\DomainException`): se busca antes con `buscarPor('rut', …)` y se capturan las violaciones de unicidad. Su mensaje lleva el id del cliente existente, no el RUT.
- `src/Modelos/Contacto.php`: equivalente (cifra `nombre`, `correo` y `telefono`; busca por `correo` y `telefono`).
- `src/ClientesServiceProvider.php`: `mergeConfigFrom`; lanza `\LogicException('clientes necesita el módulo caja')` si `interface_exists(\Hefesto\Modulos\Caja\Contratos\CuentaCorriente::class)` es falso. Las tareas siguientes lo amplían.

### Test de aceptación — `tests/Generador/Modulos/Clientes/ClienteTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Clientes\Modelos\ClienteDuplicado;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Clientes\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

it('guarda la PII cifrada en la base y la devuelve en claro', function () {
    $c = Cliente::create(['tipo' => 'persona', 'nombre' => 'Ana Rojas', 'rut' => '11.111.111-1', 'correo' => 'Ana@Ejemplo.cl', 'telefono' => '9 8765 4321']);
    $fila = DB::table('cli_clientes')->where('id', $c->id)->first();
    foreach (['nombre' => 'Ana', 'rut' => '11111111', 'correo' => 'ana@', 'telefono' => '8765'] as $col => $pedazo) {
        expect(mb_strtolower((string) $fila->{$col}))->not->toContain(mb_strtolower($pedazo));
    }
    $leido = Cliente::query()->findOrFail($c->id);
    expect($leido->nombre)->toBe('Ana Rojas')->and($leido->rut)->toBe('11111111-1');
});

it('un prospecto no necesita RUT y luego se completa', function () {
    $c = Cliente::create(['tipo' => 'empresa', 'nombre' => 'Ferretería Sur SpA', 'nombre_fantasia' => 'Ferre Sur']);
    expect($c->rut)->toBeNull()->and($c->rut_hash)->toBeNull();
    $c->update(['rut' => '12.345.678-5']);
    expect(Cliente::query()->buscarPor('rut', '12345678-5')->pluck('id')->all())->toBe([$c->id]);
});

it('busca exacto por RUT, correo y teléfono en cualquier formato', function () {
    $c = Cliente::create(['tipo' => 'persona', 'nombre' => 'Luis', 'rut' => '22222222-2', 'correo' => 'luis@x.cl', 'telefono' => '+56 9 1111 2222']);
    expect(Cliente::query()->buscarPor('rut', '22.222.222-2')->first()?->id)->toBe($c->id)
        ->and(Cliente::query()->buscarPor('correo', ' LUIS@X.CL ')->first()?->id)->toBe($c->id)
        ->and(Cliente::query()->buscarPor('telefono', '911112222')->first()?->id)->toBe($c->id);
});

it('rechaza un RUT inválido y un tipo desconocido', function (array $datos) {
    Cliente::create($datos + ['nombre' => 'X']);
})->with([
    [['tipo' => 'persona', 'rut' => '11.111.111-2']],
    [['tipo' => 'socio']],
])->throws(InvalidArgumentException::class);

it('el mismo RUT dos veces en un tenant falla sin filtrar el RUT en el mensaje', function () {
    $a = Cliente::create(['tipo' => 'persona', 'nombre' => 'A', 'rut' => '11.111.111-1']);
    try {
        Cliente::create(['tipo' => 'persona', 'nombre' => 'B', 'rut' => '11111111-1']);
        $this->fail('debió lanzar ClienteDuplicado');
    } catch (ClienteDuplicado $e) {
        expect($e->getMessage())->toContain($a->id)->not->toContain('11111111');
    }
});

it('el mismo RUT en otro tenant es otro cliente', function () {
    Cliente::create(['tipo' => 'persona', 'nombre' => 'A', 'rut' => '11.111.111-1']);
    Arranque::conTenant('B');
    expect(Cliente::create(['tipo' => 'persona', 'nombre' => 'A', 'rut' => '11.111.111-1'])->tenant_id)->toBe('B');
});

it('una persona no guarda nombre de fantasía y una empresa sí', function () {
    expect(Cliente::create(['tipo' => 'persona', 'nombre' => 'P', 'nombre_fantasia' => 'X'])->nombre_fantasia)->toBeNull()
        ->and(Cliente::create(['tipo' => 'empresa', 'nombre' => 'E SpA', 'nombre_fantasia' => 'E'])->nombre_fantasia)->toBe('E');
});

it('contactos cifrados colgados de la empresa y el límite de crédito en Dinero', function () {
    $e = Cliente::create(['tipo' => 'empresa', 'nombre' => 'E SpA', 'limite_credito' => Dinero::clp(50000)]);
    $k = $e->contactos()->create(['nombre' => 'Marta Díaz', 'cargo' => 'Compras', 'correo' => 'marta@e.cl']);
    expect(DB::table('cli_contactos')->where('id', $k->id)->value('nombre'))->not->toContain('Marta')
        ->and($e->fresh()->limite_credito->clp)->toBe(50000)
        ->and($k->tenant_id)->toBe('A');
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh nucleo-clientes 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Clientes/ClienteTest.php'`
2. Implementar.
3. Verde: el mismo comando sin `--rojo`.
4. `bash $S/verificar.sh nucleo-clientes 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh nucleo-clientes 1 './vendor/bin/pint --test presets/modulos/clientes tests/Generador/Modulos/Clientes'`
6. Commit: `feat(clientes): Cliente y Contacto con PII cifrada, prospecto sin RUT y búsqueda exacta por hash`.

## Tarea 2 — Cuenta corriente (fiado) que implementa el contrato de caja, con tope e idempotencia

**Archivos:**

- Migración `0003_create_cli_movimientos_cuenta_table.php`:
  - campos: `ulid id`, `string tenant_id 64` indexado, `foreignUlid cliente_id` constrained `cli_clientes`, `string tipo 8` (`cargo` o `abono`), `bigInteger monto`, `string documento_tipo 120 nullable`, `string documento_id 64 nullable`, `string clave_idempotencia 191 nullable`, `timestamp ocurrio_en`, timestamps;
  - índice `index(['tenant_id','cliente_id'])`.
- `src/CuentaCorriente/CuentaCorriente.php`, `final class CuentaCorriente implements \Hefesto\Modulos\Caja\Contratos\CuentaCorriente` (importado con alias `ContratoCuentaCorriente`). Las firmas son **exactamente** las del contrato de caja; no hay otra variante pública de `cargar` ni de `abonar`:
  - `cargar(string $clienteId, Dinero $monto, OrigenDeCargo $origen): void`
  - `abonar(string $clienteId, Dinero $monto, OrigenDeCargo $origen): void`
  - `OrigenDeCargo` se importa de `Hefesto\Modulos\Caja\Contratos`. La implementación no conoce `Cobro`: acepta cualquier origen (`'caja.cobro'`, `'distribucion.pedido'`, …).
  - `saldo(Cliente $c): Dinero` = Σcargos − Σabonos, calculado. No es parte del contrato; lo usa la exportación ARCOP.
  - Reglas:
    - `monto` debe ser > 0, si no `\InvalidArgumentException`;
    - dentro de `DB::transaction` se toma `Cliente::query()->lockForUpdate()->find($clienteId)`, con el scope del tenant. Si no existe en el tenant, o está anonimizado (`anonimizado_en` no null), lanza `\Hefesto\Modulos\Caja\Excepciones\CreditoNoDisponible` (falla cerrado; el mensaje no lleva PII);
    - un cargo que deja `saldo > limite_credito` lanza `LimiteDeCreditoExcedido` (`\DomainException`, mensaje con el id del cliente), y con `limite_credito = 0` todo cargo falla;
    - un abono mayor que el saldo lanza `AbonoMayorQueSaldo`, que implementa `Hefesto\Modulos\Caja\Excepciones\AbonoSuperaElSaldo` (interface marcadora de caja). Con ella caja la reconoce y la envuelve en `CargoYaPagado` al revertir un cargo ya pagado;
    - **idempotencia por origen:** todo pasa por `Idempotencia::ejecutar('cli.cc.'.$op.':'.$origen->origenTipo().':'.$origen->origenId(), ['op' => $op, 'cliente' => $clienteId, 'monto' => $monto->clp], …)`, con `$op` = `cargar` o `abonar`. Repetir la llamada con el mismo (`origenTipo`, `origenId`) no crea un segundo movimiento, venga de caja o de otro módulo;
    - el movimiento guarda `documento_tipo = $origen->origenTipo()`, `documento_id = $origen->origenId()` y `clave_idempotencia` = la clave anterior;
    - no hay columna de saldo mutable;
    - cada movimiento escribe `activity()->performedOn($cliente)->withProperties(['tipo','monto'])->log('cuenta_corriente')`, sin PII.
- `ClientesServiceProvider::register()`: `$this->app->bindIf(ContratoCuentaCorriente::class, CuentaCorriente::class)`. Es el enlace que caja busca con `app()->bound(...)` (`nucleo-caja/plan.md`, Tarea 3, paso 8).
- `Cliente::movimientosCuenta(): HasMany`.

### Test de aceptación — `tests/Generador/Modulos/Clientes/CuentaCorrienteTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Contratos\CuentaCorriente as ContratoCuentaCorriente;
use Hefesto\Modulos\Caja\Contratos\OrigenDeCargo;
use Hefesto\Modulos\Caja\Excepciones\CreditoNoDisponible;
use Hefesto\Modulos\Clientes\CuentaCorriente\AbonoMayorQueSaldo;
use Hefesto\Modulos\Clientes\CuentaCorriente\CuentaCorriente;
use Hefesto\Modulos\Clientes\CuentaCorriente\LimiteDeCreditoExcedido;
use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Clientes\Arranque;

/** Origen de cargo de prueba: el contrato solo usa su tipo y su id, no hace falta ningún modelo de caja. */
function origenDe(string $tipo = 'caja.cobro', ?string $id = null): OrigenDeCargo
{
    return new class($tipo, $id ?? (string) Str::ulid()) implements OrigenDeCargo {
        public function __construct(private string $tipo, private string $id) {}
        public function origenTipo(): string { return $this->tipo; }
        public function origenId(): string { return $this->id; }
    };
}

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    $this->cliente = Cliente::create(['tipo' => 'persona', 'nombre' => 'Fiado', 'limite_credito' => Dinero::clp(10000)]);
    $this->cc = app(ContratoCuentaCorriente::class);
});

it('clientes implementa el contrato de caja y queda enlazado', function () {
    expect($this->cc)->toBeInstanceOf(CuentaCorriente::class);
});

it('cargos y abonos calculan el saldo', function () {
    $this->cc->cargar($this->cliente->id, Dinero::clp(7000), origenDe());
    $this->cc->abonar($this->cliente->id, Dinero::clp(2500), origenDe());
    expect(app(CuentaCorriente::class)->saldo($this->cliente)->clp)->toBe(4500);
});

it('un cargo que supera el tope falla y no deja movimiento', function () {
    $this->cc->cargar($this->cliente->id, Dinero::clp(9000), origenDe());
    try {
        $this->cc->cargar($this->cliente->id, Dinero::clp(1001), origenDe());
        $this->fail('debió lanzar');
    } catch (LimiteDeCreditoExcedido $e) {
        expect($e->getMessage())->toContain($this->cliente->id);
    }
    expect(DB::table('cli_movimientos_cuenta')->count())->toBe(1)
        ->and(app(CuentaCorriente::class)->saldo($this->cliente)->clp)->toBe(9000);
});

it('llegar exacto al tope sí se permite', function () {
    $this->cc->cargar($this->cliente->id, Dinero::clp(10000), origenDe());
    expect(app(CuentaCorriente::class)->saldo($this->cliente)->clp)->toBe(10000);
});

it('sin límite de crédito no hay fiado', function () {
    $sin = Cliente::create(['tipo' => 'persona', 'nombre' => 'Contado']);
    $this->cc->cargar($sin->id, Dinero::clp(1), origenDe());
})->throws(LimiteDeCreditoExcedido::class);

it('no se abona más de lo adeudado ni montos no positivos', function () {
    $this->cc->cargar($this->cliente->id, Dinero::clp(100), origenDe());
    expect(fn () => $this->cc->abonar($this->cliente->id, Dinero::clp(101), origenDe()))->toThrow(AbonoMayorQueSaldo::class)
        ->and(fn () => $this->cc->cargar($this->cliente->id, Dinero::clp(0), origenDe()))->toThrow(InvalidArgumentException::class);
});

it('el mismo origen no carga dos veces y queda como documento del movimiento', function () {
    $origen = origenDe();
    $this->cc->cargar($this->cliente->id, Dinero::clp(3000), $origen);
    $this->cc->cargar($this->cliente->id, Dinero::clp(3000), $origen);
    $fila = DB::table('cli_movimientos_cuenta')->sole();
    expect($fila->documento_tipo)->toBe('caja.cobro')
        ->and($fila->documento_id)->toBe($origen->origenId())
        ->and((int) $fila->monto)->toBe(3000);
});

it('la idempotencia es por tipo e id: el mismo id con otro tipo es otro cargo', function () {
    $this->cc->cargar($this->cliente->id, Dinero::clp(1000), origenDe('caja.cobro', 'X1'));
    $this->cc->cargar($this->cliente->id, Dinero::clp(1000), origenDe('distribucion.pedido', 'X1'));
    $this->cc->cargar($this->cliente->id, Dinero::clp(1000), origenDe('distribucion.pedido', 'X1'));
    expect(DB::table('cli_movimientos_cuenta')->count())->toBe(2)
        ->and(app(CuentaCorriente::class)->saldo($this->cliente)->clp)->toBe(2000);
});

it('carga con un origen que no es un cobro de caja (crédito comercial de distribuidora)', function () {
    $pedido = new class implements OrigenDeCargo {
        public function origenTipo(): string { return 'distribucion.pedido'; }
        public function origenId(): string { return 'PED-77'; }
    };
    $this->cc->cargar($this->cliente->id, Dinero::clp(6000), $pedido);
    $this->cc->cargar($this->cliente->id, Dinero::clp(6000), $pedido); // idempotente
    $fila = DB::table('cli_movimientos_cuenta')->sole();
    expect($fila->documento_tipo)->toBe('distribucion.pedido')->and($fila->documento_id)->toBe('PED-77')
        ->and(app(CuentaCorriente::class)->saldo($this->cliente)->clp)->toBe(6000);
    $this->cc->abonar($this->cliente->id, Dinero::clp(1000), origenDe('caja.reverso', 'ANU-1'));
    expect(app(CuentaCorriente::class)->saldo($this->cliente)->clp)->toBe(5000);
});

it('un cliente inexistente, de otro tenant o anonimizado no recibe crédito', function () {
    expect(fn () => $this->cc->cargar('NOEXISTE', Dinero::clp(1), origenDe()))->toThrow(CreditoNoDisponible::class);
    Arranque::conTenant('B');
    $deB = Cliente::create(['tipo' => 'persona', 'nombre' => 'B', 'limite_credito' => Dinero::clp(10000)]);
    Arranque::conTenant('A');
    expect(fn () => $this->cc->cargar($deB->id, Dinero::clp(1), origenDe()))->toThrow(CreditoNoDisponible::class);
    DB::table('cli_clientes')->where('id', $this->cliente->id)->update(['anonimizado_en' => now()]);
    expect(fn () => $this->cc->cargar($this->cliente->id, Dinero::clp(1), origenDe()))->toThrow(CreditoNoDisponible::class);
});

it('el registro de actividad no lleva PII', function () {
    $this->cc->cargar($this->cliente->id, Dinero::clp(500), origenDe());
    $props = (string) DB::table('activity_log')->where('description', 'cuenta_corriente')->value('properties');
    expect($props)->toContain('500')->not->toContain('Fiado');
});
```

### Pasos
Los mismos 6 pasos de la Tarea 1, con `verificar.sh nucleo-clientes 2` sobre `CuentaCorrienteTest.php`. Commit: `feat(clientes): cuenta corriente que implementa el contrato de caja, con tope, idempotente por cobro y sin saldo mutable`.

## Tarea 3 — Titular ARCOP y fuentes de las verticales

**Archivos:**

- `src/Privacidad/FuenteDeDatosDelCliente.php` (interface):
  - `clave(): string`: identificador estable, `/\A[a-z][a-z0-9_]*\z/`;
  - `exportar(Cliente $cliente): array`: datos de la vertical sobre ese cliente, serializables;
  - `suprimir(Cliente $cliente): void`: seudonimiza o borra sus copias;
  - `impideSupresion(Cliente $cliente): ?string`: **veto ARCOP**. Devuelve null si la vertical no se opone, o un motivo legible **sin PII** que calce con una excepción legal (contrato vigente, obligación legal). El docblock prohíbe nombres, RUT y montos en el motivo.
- `src/Privacidad/FuentesDeClientes.php` (singleton del provider):
  - `registrar(FuenteDeDatosDelCliente $f): void`, que con una clave duplicada o inválida lanza `\InvalidArgumentException`;
  - `todas(): list<FuenteDeDatosDelCliente>`, en orden de registro.
  - Fachada de uso: `Clientes::registrarFuente(...)`, con un método estático en `src/Clientes.php` que delega en el singleton.
- `Clientes::impedimentosDeSupresion(Cliente $c): array<string, string>` (clave de la fuente => motivo): consulta `impideSupresion` de cada fuente en orden y junta los que no son null. Sirve para que el panel y la solicitud ARCOP muestren el veto **antes** de empezar. Si una fuente lanza al consultarla, la excepción se propaga (falla cerrado).
- `src/Privacidad/SupresionImpedida.php` (`\DomainException`):
  - constructor con `array<string,string> $motivos` y `motivos(): array<string,string>`;
  - mensaje `'La supresión está impedida por: '.implode(', ', array_keys($motivos))`: solo las claves de las fuentes, nunca los motivos ni PII del cliente.
- `Cliente implements \Hefesto\Shared\Privacidad\Contratos\TitularDeDatos`:
  - `titularNombre()` = `nombre`, o `'(anonimizado)'` si `anonimizado_en`;
  - `titularDocumento()` = `rut` o `''`;
  - `exportarDatosPersonales()` = `['cliente' => [tipo, nombre, nombre_fantasia, rut, correo, telefono, direccion, notas, etiquetas], 'contactos' => [...], 'cuenta_corriente' => ['saldo' => saldo()->aArray(), 'movimientos' => [...sin documento_id]], 'fuentes' => [clave => exportar()]]`;
  - `anonimizar()`, en una transacción:
    0. relee el cliente con `static::query()->lockForUpdate()->findOrFail($this->getKey())` y, **con ese candado tomado**, llama a `Clientes::impedimentosDeSupresion()`. Si hay alguno, lanza `SupresionImpedida` sin tocar nada: ni fuentes, ni columnas, ni contactos. Si consultar una fuente lanza, se relanza y tampoco se toca nada (falla cerrado);
    1. llama a `suprimir()` de cada fuente; si una lanza, se revierte todo y se relanza;
    2. reemplaza `nombre` por `'Cliente anonimizado '.substr(id,-6)`;
    3. pone en null `rut`, `correo`, `telefono`, `direccion`, `notas`, `customer_id` y sus hashes;
    4. borra los contactos;
    5. fija `anonimizado_en = now()`.
    Conserva `tipo`, `etiquetas` y los movimientos de cuenta (estadística, sin PII).
  - `purgarDatosSensibles()` = `anonimizar()`. No borra la fila: los documentos la referencian. Así queda documentado en el docblock.
  - `camposRectificables()` = `['nombre','correo','telefono','direccion']`. El RUT no: corregirlo es otro cliente.
  - `fechaNacimientoTitular()` = `null`.

### Test de aceptación — `tests/Generador/Modulos/Clientes/TitularDeDatosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Clientes\Clientes;
use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Clientes\Privacidad\FuenteDeDatosDelCliente;
use Hefesto\Modulos\Clientes\Privacidad\FuentesDeClientes;
use Hefesto\Modulos\Clientes\Privacidad\SupresionImpedida;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Clientes\Arranque;

function fuenteDePrueba(string $clave, array &$suprimidos, bool $falla = false): FuenteDeDatosDelCliente
{
    return new class($clave, $suprimidos, $falla) implements FuenteDeDatosDelCliente {
        public function __construct(private string $c, private array &$s, private bool $f) {}
        public function clave(): string { return $this->c; }
        public function exportar(Cliente $cliente): array { return ['mascotas' => ['Toby']]; }
        public function suprimir(Cliente $cliente): void { if ($this->f) { throw new RuntimeException('vertical caída'); } $this->s[] = $cliente->id; }
        public function impideSupresion(Cliente $cliente): ?string { return null; }
    };
}

function fuenteConVeto(?string $motivo, bool $fallaAlConsultar = false): FuenteDeDatosDelCliente
{
    return new class($motivo, $fallaAlConsultar) implements FuenteDeDatosDelCliente {
        public function __construct(private ?string $m, private bool $f) {}
        public function clave(): string { return 'mantenciones'; }
        public function exportar(Cliente $cliente): array { return []; }
        public function suprimir(Cliente $cliente): void {}
        public function impideSupresion(Cliente $cliente): ?string { if ($this->f) { throw new RuntimeException('vertical caída'); } return $this->m; }
    };
}

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    app()->forgetInstance(FuentesDeClientes::class);
    $this->c = Cliente::create(['tipo' => 'persona', 'nombre' => 'Ana Rojas', 'rut' => '11.111.111-1', 'correo' => 'ana@x.cl']);
    $this->c->contactos()->create(['nombre' => 'Hermano', 'correo' => 'h@x.cl']);
});

it('Cliente cumple el contrato TitularDeDatos', function () {
    expect($this->c)->toBeInstanceOf(TitularDeDatos::class)
        ->and($this->c->titularNombre())->toBe('Ana Rojas')
        ->and($this->c->titularDocumento())->toBe('11111111-1')
        ->and($this->c->camposRectificables())->toBe(['nombre', 'correo', 'telefono', 'direccion'])
        ->and($this->c->fechaNacimientoTitular())->toBeNull();
});

it('la exportación junta cliente, contactos, cuenta y fuentes de las verticales', function () {
    $s = [];
    Clientes::registrarFuente(fuenteDePrueba('veterinaria', $s));
    $datos = $this->c->exportarDatosPersonales();
    expect($datos['cliente']['rut'])->toBe('11111111-1')
        ->and($datos['contactos'][0]['nombre'])->toBe('Hermano')
        ->and($datos['cuenta_corriente']['saldo'])->toBe(['cantidad' => 0, 'unidad' => 'clp'])
        ->and($datos['fuentes']['veterinaria'])->toBe(['mascotas' => ['Toby']]);
    expect(json_encode($datos, JSON_THROW_ON_ERROR))->toBeString();
});

it('anonimizar llama a las fuentes, borra PII y conserva la fila', function () {
    $s = [];
    Clientes::registrarFuente(fuenteDePrueba('veterinaria', $s));
    $this->c->anonimizar();
    $f = $this->c->fresh();
    expect($s)->toBe([$this->c->id])
        ->and($f->rut)->toBeNull()->and($f->rut_hash)->toBeNull()->and($f->correo)->toBeNull()
        ->and($f->nombre)->toStartWith('Cliente anonimizado ')
        ->and($f->anonimizado_en)->not->toBeNull()
        ->and($f->titularNombre())->toBe('(anonimizado)')
        ->and($f->contactos()->count())->toBe(0);
    expect(Cliente::query()->buscarPor('rut', '11111111-1')->count())->toBe(0);
});

it('si una fuente falla no se anonimiza nada', function () {
    $s = [];
    Clientes::registrarFuente(fuenteDePrueba('ok', $s));
    Clientes::registrarFuente(fuenteDePrueba('rota', $s, falla: true));
    expect(fn () => $this->c->anonimizar())->toThrow(RuntimeException::class);
    expect($this->c->fresh()->rut)->toBe('11111111-1')->and($this->c->fresh()->anonimizado_en)->toBeNull();
});

it('rechaza claves de fuente duplicadas o mal formadas', function (string $clave) {
    $s = [];
    Clientes::registrarFuente(fuenteDePrueba('vet', $s));
    Clientes::registrarFuente(fuenteDePrueba($clave, $s));
})->with(['vet', 'Vet', '1vet', 'vet-x'])->throws(InvalidArgumentException::class);

it('purgarDatosSensibles equivale a anonimizar y no borra la fila', function () {
    $this->c->purgarDatosSensibles();
    expect(DB::table('cli_clientes')->where('id', $this->c->id)->exists())->toBeTrue()
        ->and($this->c->fresh()->anonimizado_en)->not->toBeNull();
});

it('una fuente con impedimento deja todo intacto y explica el motivo sin PII', function () {
    $s = [];
    Clientes::registrarFuente(fuenteDePrueba('veterinaria', $s));
    Clientes::registrarFuente(fuenteConVeto('Contrato de mantención vigente'));
    expect(Clientes::impedimentosDeSupresion($this->c))->toBe(['mantenciones' => 'Contrato de mantención vigente']);
    try {
        $this->c->anonimizar();
        $this->fail('debió lanzar SupresionImpedida');
    } catch (SupresionImpedida $e) {
        expect($e->motivos())->toBe(['mantenciones' => 'Contrato de mantención vigente'])
            ->and($e->getMessage())->toContain('mantenciones')->not->toContain('Ana')->not->toContain('11111111');
    }
    $f = $this->c->fresh();
    expect($s)->toBe([])
        ->and($f->rut)->toBe('11111111-1')
        ->and($f->anonimizado_en)->toBeNull()
        ->and($f->contactos()->count())->toBe(1);
});

it('el veto también frena purgarDatosSensibles', function () {
    Clientes::registrarFuente(fuenteConVeto('Obligación legal de conservar'));
    expect(fn () => $this->c->purgarDatosSensibles())->toThrow(SupresionImpedida::class);
    expect($this->c->fresh()->anonimizado_en)->toBeNull();
});

it('sin impedimentos la supresión sigue', function () {
    Clientes::registrarFuente(fuenteConVeto(null));
    expect(Clientes::impedimentosDeSupresion($this->c))->toBe([]);
    $this->c->anonimizar();
    expect($this->c->fresh()->anonimizado_en)->not->toBeNull();
});

it('si consultar el impedimento falla, no se suprime nada', function () {
    $s = [];
    Clientes::registrarFuente(fuenteDePrueba('veterinaria', $s));
    Clientes::registrarFuente(fuenteConVeto(null, fallaAlConsultar: true));
    expect(fn () => $this->c->anonimizar())->toThrow(RuntimeException::class);
    expect($s)->toBe([])->and($this->c->fresh()->rut)->toBe('11111111-1');
});
```

> La concurrencia del veto (una vertical que crea un contrato mientras corre la supresión) depende del `lockForUpdate` sobre el cliente, que en SQLite no hace nada. La cubre el CI con MariaDB; las verticales que vetan deben tomar el mismo candado del cliente al crear lo que veta.

### Pasos
Los mismos de la Tarea 1, con `verificar.sh nucleo-clientes 3` sobre `TitularDeDatosTest.php`. Commit: `feat(clientes): Cliente como titular ARCOP con fuentes de las verticales para exportar, suprimir y vetar la supresión`.

## Tarea 4 — `BuscaTitularesCompuesto`

**Archivos:**

- `src/Privacidad/BuscaTitularesCompuesto.php` implementa `BuscaTitulares`:
  - **constructor:** `(?BuscaTitulares $previo)`.
  - **`buscar($termino)`:**
    - Primero intenta interpretar el término como RUT, correo o teléfono con `IndiceDeBusqueda::normalizar`, capturando `InvalidArgumentException`. Por cada forma válida hace `Cliente::query()->buscarPor(<campo>, $termino)`, con a lo más 15 resultados.
    - Las claves de los clientes llevan prefijo: `'cliente:'.$id` => `titularNombre().' (cliente)'`.
    - Une el resultado con el de `$previo?->buscar($termino)`, cuyas claves pasan sin cambio.
    - Total máximo de 15 resultados.
    - **Nunca** busca por nombre parcial de un cliente.
  - **`encontrar($clave)`:** si es string y empieza con `cliente:`, devuelve `Cliente::query()->find(substr(...))`. Si no, delega en `$previo`, o devuelve null cuando no hay previo.
- `ClientesServiceProvider::register()`: `$this->app->extend(BuscaTitulares::class, fn ($previo) => new BuscaTitularesCompuesto($previo))`. Si no había binding previo, registra `singletonIf(BuscaTitulares::class, fn () => new BuscaTitularesCompuesto(null))`.

### Test de aceptación — `tests/Generador/Modulos/Clientes/BuscaTitularesCompuestoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Clientes\Privacidad\BuscaTitularesCompuesto;
use Hefesto\Shared\Privacidad\Contratos\BuscaTitulares;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Illuminate\Database\Eloquent\Model;
use Tests\Generador\Modulos\Clientes\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    $this->c = Cliente::create(['tipo' => 'persona', 'nombre' => 'Ana Rojas', 'rut' => '11.111.111-1', 'correo' => 'ana@x.cl']);
});

function previoFalso(): BuscaTitulares
{
    return new class implements BuscaTitulares {
        public function buscar(string $termino): array { return $termino === 'pepe' ? [5 => 'Pepe (persona)'] : []; }
        public function encontrar(int|string $clave): (Model&TitularDeDatos)|null { return null; }
    };
}

it('el binding de la app envuelve al buscador previo', function () {
    expect(app(BuscaTitulares::class))->toBeInstanceOf(BuscaTitularesCompuesto::class);
});

it('encuentra clientes por RUT o correo exactos con clave prefijada', function () {
    $b = new BuscaTitularesCompuesto(previoFalso());
    expect($b->buscar('11.111.111-1'))->toBe(['cliente:'.$this->c->id => 'Ana Rojas (cliente)'])
        ->and($b->buscar('ANA@x.cl'))->toHaveKey('cliente:'.$this->c->id);
});

it('no busca clientes por nombre parcial y conserva lo del buscador previo', function () {
    $b = new BuscaTitularesCompuesto(previoFalso());
    expect($b->buscar('Ana'))->toBe([])->and($b->buscar('pepe'))->toBe([5 => 'Pepe (persona)']);
});

it('encontrar resuelve la clave prefijada y delega las demás', function () {
    $b = new BuscaTitularesCompuesto(previoFalso());
    expect($b->encontrar('cliente:'.$this->c->id)?->getKey())->toBe($this->c->id)
        ->and($b->encontrar(5))->toBeNull()
        ->and($b->encontrar('cliente:NOEXISTE'))->toBeNull();
});

it('no ve clientes de otro tenant', function () {
    Arranque::conTenant('B');
    expect((new BuscaTitularesCompuesto(null))->buscar('11.111.111-1'))->toBe([]);
});
```

### Pasos
Los mismos de la Tarea 1, con `verificar.sh nucleo-clientes 4` sobre `BuscaTitularesCompuestoTest.php`. Commit: `feat(clientes): buscador compuesto de titulares que envuelve al previo y busca clientes solo por hash`.

## Tarea 5 — Vínculo con la cuenta del portal (U7) y actor polimórfico en el historial

**Archivos:**

- `src/Cuentas/VinculoDeCuenta.php`:
  - **`vincular(Cliente $c, string $customerId): void`** (manual o por invitación):
    - si otro cliente del tenant ya tiene ese `customer_id`, `CuentaYaVinculada` (`\DomainException`);
    - si el cliente ya tiene otro `customer_id`, el mismo error;
    - un `customer_id` vacío da `\InvalidArgumentException`.
  - **`vincularPorCorreoVerificado(string $correo, bool $correoVerificado, string $customerId): ?Cliente`:**
    - si `! $correoVerificado`, devuelve null sin consultar;
    - busca con `buscarPor('correo', $correo)` entre clientes sin `customer_id` y no anonimizados;
    - vincula solo si hay **exactamente uno**; con 0 o con más de 1 devuelve null y no toca nada.
  - **`desvincular(Cliente $c): void`.**
  - Cada operación escribe `activity()->performedOn($c)->log('cuenta_vinculada'|'cuenta_desvinculada')` sin PII.
- **Migración `0004_add_actor_tipo_to_com_transiciones.php`** (en `presets/modulos/clientes/database/migrations`, aditiva):
  - `string('actor_tipo', 120)->nullable()->after('actor_id')`, si la columna no existe;
  - `down` la quita.
- **Modificación en `presets/modulos/comun/src/Estados/RegistrarTransicion.php`:**
  - si `Schema` tiene la columna `actor_tipo` (resultado memoizado por proceso), guarda `actor_tipo = auth()->user()?->getMorphClass()`;
  - el comportamiento de `actor_id` y `actor_rol` no cambia;
  - un actor que no es `User` (por ejemplo el `Customer` del portal, con el guard `customer`) queda con su clase morph.
  - Los tests de `comun` deben seguir verdes.

### Test de aceptación — `tests/Generador/Modulos/Clientes/VinculoYActorTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Clientes\Cuentas\CuentaYaVinculada;
use Hefesto\Modulos\Clientes\Cuentas\VinculoDeCuenta;
use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Comun\Estados\Transicion;
use Hefesto\StateMachine\TransitionContext;
use Tests\Generador\Modulos\Clientes\Arranque;
use Tests\Generador\Modulos\Comun\Fixtures\ModeloDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    $this->v = app(VinculoDeCuenta::class);
});

it('vincula a mano y no permite la misma cuenta en dos clientes del tenant', function () {
    $a = Cliente::create(['tipo' => 'persona', 'nombre' => 'A']);
    $b = Cliente::create(['tipo' => 'persona', 'nombre' => 'B']);
    $this->v->vincular($a, 'CUS-1');
    expect($a->fresh()->customer_id)->toBe('CUS-1');
    $this->v->vincular($b, 'CUS-1');
})->throws(CuentaYaVinculada::class);

it('por correo solo vincula si está verificado y hay exactamente una coincidencia', function () {
    $a = Cliente::create(['tipo' => 'persona', 'nombre' => 'A', 'correo' => 'uno@x.cl']);
    Cliente::create(['tipo' => 'persona', 'nombre' => 'B', 'correo' => 'dos@x.cl']);
    Cliente::create(['tipo' => 'persona', 'nombre' => 'C', 'correo' => 'dos@x.cl']);

    expect($this->v->vincularPorCorreoVerificado('uno@x.cl', false, 'CUS-9'))->toBeNull()
        ->and($a->fresh()->customer_id)->toBeNull();
    expect($this->v->vincularPorCorreoVerificado('DOS@x.cl', true, 'CUS-8'))->toBeNull();
    expect($this->v->vincularPorCorreoVerificado('UNO@x.cl', true, 'CUS-9')?->id)->toBe($a->id)
        ->and($a->fresh()->customer_id)->toBe('CUS-9');
});

it('la misma cuenta puede vincularse en otro tenant', function () {
    $a = Cliente::create(['tipo' => 'persona', 'nombre' => 'A']);
    $this->v->vincular($a, 'CUS-1');
    Arranque::conTenant('B');
    $b = Cliente::create(['tipo' => 'persona', 'nombre' => 'B']);
    $this->v->vincular($b, 'CUS-1');
    expect($b->fresh()->customer_id)->toBe('CUS-1');
});

it('el historial de transiciones guarda el tipo de actor', function () {
    \Tests\Generador\Modulos\Comun\Arranque::registrarAutoload();
    $u = (new \Illuminate\Foundation\Auth\User)->forceFill(['id' => 42]);
    auth()->setUser($u);
    $m = ModeloDePrueba::create([]);
    $m->transition('emitir', new TransitionContext);
    $t = Transicion::query()->where('modelo_id', (string) $m->id)->sole();
    expect($t->actor_tipo)->toBe($u->getMorphClass())->and($t->actor_id)->toBe('42');
});
```

> El último caso necesita la tabla `com_pruebas` del fixture de `comun`, así que `Arranque` de clientes incluye también `tests/Generador/Modulos/Comun/fixtures/migrations` en su `--path`.

### Pasos

1. Rojo: `bash $S/verificar.sh nucleo-clientes 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Clientes/VinculoYActorTest.php'`
2. Implementar.
3. Verde: el mismo comando sin `--rojo`, y además la suite de `comun`, para confirmar que el cambio del listener no rompe nada: `bash $S/verificar.sh nucleo-clientes 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun'`
4. PHPStan completo y Pint como en la Tarea 1, sumando `presets/modulos/comun` a las rutas de Pint.
5. Commit: `feat(clientes): vínculo con la cuenta del portal y tipo de actor en el historial de estados`.

## Tarea 6 — Permisos `clientes.*` y policy

**Archivos:**

- `src/Permisos.php`: `const HABILIDADES = ['clientes.ver', 'clientes.editar', 'clientes.suprimir', 'clientes.exportar', 'clientes.vincular_cuenta']`.
- `src/Consola/CrearPermisos.php`: el comando `clientes:permisos` hace `Permission::findOrCreate($h, 'web')` por cada habilidad. Es idempotente y lo registra el provider.
- `src/Politicas/ClientePolicy.php`:
  - `viewAny` y `view` → `clientes.ver`; `create` y `update` → `clientes.editar`; `delete` → siempre `false` (un cliente no se borra: se anonimiza);
  - método `exportar` → `clientes.exportar`; `suprimir` → `clientes.suprimir`; `vincularCuenta` → `clientes.vincular_cuenta`;
  - además, `view`, `update`, `suprimir` y `exportar` devuelven false si el cliente ya está anonimizado, salvo `view`.
- El provider registra la policy con `Gate::policy(Cliente::class, ClientePolicy::class)`.
- El módulo **no** asigna permisos a roles: eso le toca a la vertical o a U2 (anexo D, P-11).

### Test de aceptación — `tests/Generador/Modulos/Clientes/PermisosTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Clientes\Permisos;
use Spatie\Permission\Models\Permission;
use Tests\Generador\Modulos\Clientes\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    $this->artisan('clientes:permisos')->assertExitCode(0);
    $this->c = Cliente::create(['tipo' => 'persona', 'nombre' => 'A']);
});

it('crea los permisos una sola vez', function () {
    $this->artisan('clientes:permisos')->assertExitCode(0);
    expect(Permission::query()->whereIn('name', Permisos::HABILIDADES)->count())->toBe(count(Permisos::HABILIDADES));
});

it('sin permiso no puede ver ni suprimir; con permiso sí', function () {
    $u = User::factory()->create();
    expect($u->can('view', $this->c))->toBeFalse()->and($u->can('suprimir', $this->c))->toBeFalse();
    $u->givePermissionTo('clientes.ver', 'clientes.suprimir');
    $u = $u->fresh();
    expect($u->can('view', $this->c))->toBeTrue()->and($u->can('suprimir', $this->c))->toBeTrue();
});

it('nadie borra un cliente y un anonimizado no se edita ni se vuelve a suprimir', function () {
    $u = User::factory()->create();
    $u->givePermissionTo(...Permisos::HABILIDADES);
    $u = $u->fresh();
    expect($u->can('delete', $this->c))->toBeFalse();
    $this->c->anonimizar();
    $c = $this->c->fresh();
    expect($u->can('update', $c))->toBeFalse()->and($u->can('suprimir', $c))->toBeFalse()->and($u->can('view', $c))->toBeTrue();
});
```

> Si `User::factory()` exige columnas o pasos de MFA del scaffold, el constructor usa el mismo patrón de creación de usuario de prueba que `tests/Feature` ya usa: buscar con `grep -rn "User::factory()" tests/Feature | head`, sin inventar uno nuevo.

### Pasos
Los mismos de la Tarea 1, con `verificar.sh nucleo-clientes 6` sobre `PermisosTest.php`. Commit: `feat(clientes): permisos clientes.* y policy; un cliente nunca se borra, se anonimiza`.

## Verificación final

- `bash $S/verificar.sh nucleo-clientes final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Clientes tests/Generador/Modulos/Comun'`
- `bash $S/verificar.sh nucleo-clientes final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh nucleo-clientes final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-clientes final 'universal-pattern-detector --with-semgrep .'`

La suite con MariaDB y Postgres (unicidad con NULL, concurrencia) la corre el CI del PR.

## Fuera de alcance

- Recurso Filament de clientes (lista con búsqueda exacta, ficha con contactos y cuenta, acciones exportar y suprimir) y el registro `ExtensionesDeRecurso`. Van en un plan aparte, `nucleo-clientes-panel`, porque exigen registrar el panel y verificar en el navegador con capturas, y hoy no hay navegador por la pausa de carga. El panel consumirá `ClientePolicy` y `BuscaTitularesCompuesto` de este plan.
- La instantánea del cliente en los documentos emitidos, su seudonimización y la regeneración de los PDF: `nucleo-articulos-documentos`, Tarea 9 (`FuenteDocumentos` registrada con `Clientes::registrarFuente`).
- `Contacto` como titular ARCOP y con cuenta U7 (respuesta a dev-6a #5 e I4): exige más de una tarea (TitularDeDatos de `Contacto`, columnas nuevas, `Cliente|Contacto` en fuentes, buscador y vínculo), así que queda para un plan aparte; `anonimizar()` sigue borrando los contactos.
- La integración de distribuidora: su pedido implementa `OrigenDeCargo` (`'distribucion.pedido'`) en su propio plan. Aquí solo se prueba con un origen de prueba.
- Módulo `archivos` (adjuntos e imágenes, pedido #3 de dev-6a): plan aparte.
- El modelo `Customer` y el flujo de invitación U2: aquí solo `customer_id` y `VinculoDeCuenta`.
- La declaración en `schemas/catalogo-modulos/v1.json`, que se hace cuando exista el panel.
- RLS de Postgres (plan `nucleo-comun-rls`), docker, navegador, subir el cupo de carga y `pkill -f`.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
