# Plan: cotizaciones-dominio (capa de dominio puro del módulo `cotizaciones`, C1 parcial + reglas + importador puro)

Objetivo: construir la parte del módulo `presets/modulos/cotizaciones` que **no depende** de las piezas comunes que
aún no existen (`documentos`, `caja`, `clientes`, `articulos`, `importador`): esqueleto, migraciones 0001–0005,
modelos con tenant, cálculo de totales en enteros probado contra los vectores v1 de `core-rs`, máquina de estados
con su contexto de guardas, reglas R-* puras, seguimientos y notas, y la lectura y traducción del JSON del MVP sin
escribir en la base. Sin pantallas, sin HTTP, sin integraciones.

Spec: `docs/superpowers/specs/2026-12-01-modulo-cotizaciones-design.md` de la rama `feature/cotizaciones-pos-spec`
(PR #177, worktree `~/ai-worktrees/hefesto-cotizaciones-pos-spec`, HEAD `177d8be5`; **solo lectura**, no se copia a
esta rama). Decisiones D-1 a D-7 aprobadas (spec §14). Piezas comunes: spec
`docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` de esta misma base (§3.4 dinero, §3.5
`documento.emitido`, §5 `comun`, §8.2 `documentos`, Anexo D).

Repo: `/home/cesar/ai-worktrees/hefesto-cotizaciones-dominio`, rama `feature/cotizaciones-dominio`. Abreviaturas:
`M = presets/modulos/cotizaciones`, `T = tests/Generador/Modulos/Cotizaciones`, `C = presets/modulos/comun`.

## Base elegida y por qué

`feature/nucleo-piezas-comunes-spec` @ `d1fed650` (local, **sin push**: `git ls-remote` no la lista). Es la rama de
piezas comunes más avanzada que existe:

- `origin/develop` (`a62d497a`) **no** tiene `presets/modulos/` (verificado con `git ls-tree`): ni `comun`, ni
  `documentos`, ni `clientes`, ni `articulos`.
- `d1fed650` trae el módulo `comun` construido (plan `nucleo-comun`, tareas 1–6): `PerteneceATenant`/`TenantScope`
  (`C/src/Tenancy/PerteneceATenant.php:19-40`), `Dinero`/`Cantidad` (`C/src/Dinero/Dinero.php:16-24`,
  `C/src/Dinero/Cantidad.php:22-30`), outbox, idempotencia, historial de transiciones y `StateTransitioned` ampliado.
- `clientes`, `articulos`+`documentos`, `caja` e `importador` existen **solo como planes** en esa rama
  (`.superpowers/minimax/nucleo-{clientes,articulos-documentos,caja}/plan.md`, `nucleo-importador` en otra rama);
  no hay código. Por eso este plan se acota a la capa que no depende de ellos y deja puertos propios del módulo
  donde la spec manda usar una pieza ausente. **No se inventa ninguna API de piezas comunes.**

Si `feature/nucleo-piezas-comunes-spec` recibe commits nuevos, esta rama se rebasa sobre ella antes de integrar; no
se mezcla en esta construcción.

## Diagnóstico

1. **El módulo no existe.** No hay `presets/modulos/cotizaciones/` en ninguna rama. Molde: `C/` (README, `config/`,
   `database/migrations/000N_*`, `src/`, provider `C/src/ComunServiceProvider.php:25`), tal como pide la spec
   §1 («Formato del módulo»: namespace `Hefesto\Modulos\Cotizaciones\`, prefijo `cot_`, ULID, `PerteneceATenant`).
2. **Tablas del módulo** (spec §3, tabla de líneas 92-98): `cot_ajustes`, `cot_cotizaciones`, `cot_aceptaciones`,
   `cot_seguimientos`, `cot_notas`, en ese orden de FK (spec §3 «Migraciones», línea 105). `cot_cotizaciones.documento_id`
   es «FK única a `doc_documentos`», pero `doc_documentos` no existe en esta base: la columna se crea `char(26)`
   única **sin** restricción FK; la FK la agrega una migración `0006` en la tarea posterior P1 (prerrequisito:
   módulo `documentos` mergeado).
3. **Tenant y aislamiento.** `PerteneceATenant` rellena `tenant_id` en `creating` y lanza `TenantNoResuelto` sin
   tenant (`C/src/Tenancy/PerteneceATenant.php:25-38`); `TenantScope` devuelve 0 filas sin tenant (prueba de
   referencia `tests/Generador/Modulos/Comun/TenantTest.php:24-33`). Los hijos (`aceptación`, `seguimiento`, `nota`)
   necesitan además rechazar un `cotizacion_id` de otro tenant (spec §6, IDOR #6): la FK sola no lo impide.
4. **Cifrado.** La spec de piezas manda `CifradoCast` (`vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php:34`,
   namespace `Hefesto\Shared\Privacidad`; spec de piezas §2 línea 39 y §6.1 línea 176), y lo usa `comun`
   (`C/src/Estados/Transicion.php:8,49`). PII del módulo: spec §9 líneas 614-619.
5. **Cálculo.** La spec manda `CalculadoraDeTotales::calcular($lineas, Dinero $descuentoGlobal, string $politica,
   int $tasaBps): Totales` (Anexo D P-2 de piezas; spec cotizaciones R-IVA-1, línea 135), que vive en `documentos`
   y **no existe**. Las primitivas sí existen y son las que esa clase usará (spec de piezas §8.2 «Cálculo»):
   `Hefesto\Chile\Checkout::lineTotal(int $unitPrice, int $quantityMilli): int`
   (`packages/hefesto-php/src/Chile/Checkout.php:14`), `Iva::fromNet(int $net, int $rateBps): Breakdown`
   (`packages/hefesto-php/src/Chile/Iva.php:14`, tasa válida 0..10000, `:50-54`) y
   `Sale::allocate(int $total, array $weights): list<int>` (`packages/hefesto-php/src/Chile/Sale.php:50`, resto
   mayor y, a igualdad, el índice menor). Vectores v1: `core-rs/vectores/v1/iva.json` (42 casos `from_net`, algunos
   con `err`) y `core-rs/vectores/v1/venta.json` clave `linea` (25 casos, algunos con `error`).
6. **Máquina.** `hefesto/php` valida en `TransitionValidator::validate(Machine, string $state, string $action,
   array $payload, TransitionContext): TransitionResult` (`packages/hefesto-php/src/StateMachine/TransitionValidator.php:18`),
   función pura, orden fijo: transición desconocida → origen → rol → step-up → motivo (≥10 caracteres tras `trim`,
   `:13,50-53`) → guardas. **Trampa:** el operador `present` acepta `""` (`:62`, `$actual !== null`), así que el
   contexto debe convertir texto en blanco a `null` para que «referencia no vacía» (R-ENV-1, R-ACE-1) se cumpla.
   `HasDeclarativeStateMachine` (`.../HasDeclarativeStateMachine.php:17`) necesita un modelo con el estado (será
   `Documento`): en esta capa se evalúa con el validador puro.
7. **Reloj.** «Hoy» es `now('America/Santiago')` (spec R-VIG-2, línea 179; piezas §5 «Reloj»); `config/app.php:21`
   ya usa `America/Santiago` por omisión, pero el módulo lo fija explícito.
8. **MVP (fuente canónica).** Validación de forma `~/Dev/personal/mvp/hefesto-cotizaciones-supabase-odoo/lib/transfer.ts:2`
   (mensajes literales «Formato incompatible», «Colección inválida: …», «ID inválido o duplicado», «Configuración
   inválida», «Catálogo inválido», «Cotización inválida», «Línea inválida», «Pago inválido», «Saldo inválido»,
   «Tarea inválida»); totales con coma flotante `lib/domain.ts:6` (`Math.round(gross*discount/100)`,
   `Math.round(net*taxRate/100)` por línea) y `paid` en `:7`; estados en `:4`; «Vencida» derivada en `:5`.
9. **Entorno de pruebas.** Los tests de módulo corren en SQLite en memoria con un `Arranque` propio
   (`tests/Generador/Modulos/Comun/Arranque.php:23-118`: autoload PSR-4 en runtime, `migrate:fresh` con la ruta del
   módulo, transacción revertida). El worktree no tiene `.env` (y no se crea): `app.key` puede venir vacío, así que
   el `Arranque` de este módulo fija una clave de prueba solo si falta. `AppServiceProvider.php:290` activa
   `Model::preventLazyLoading` fuera de producción: ni el código ni los tests acceden a relaciones sin cargar.
   No hace falta MariaDB: no se usa docker en esta construcción.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? Sí: Adapter, uno solo, para el cálculo de totales.
  Patrón: Adapter
  - Acoplamiento probado: la spec obliga a calcular con `CalculadoraDeTotales` de `documentos` (Anexo D P-2), que no
    existe, y hay tres consumidores concretos en este plan que la necesitan ya: los tests de totales R-DESC/R-IVA
    (Tarea 2), el contexto de guardas que lee `total` (Tarea 3) y el importador que recalcula y cuadra al peso
    (Tarea 6). El módulo define su interfaz objetivo `CalculaTotalesDeCotizacion`; hoy la cumple
    `CalculoConNucleoChile` (primitivas de `Hefesto\Chile`) y en la tarea posterior P1 la cumplirá un adaptador
    sobre `CalculadoraDeTotales::calcular(..., Dinero::clp(0), ...)` sin tocar a los consumidores. La misma batería
    de la Tarea 2 corre contra el enlace vigente, así que el reemplazo queda probado.
  - Regla de conveniencia (`claude-arquitecto.sh patron adapter`): usar Adapter cuando se quiere usar una clase
    existente (o por venir) cuya interfaz no es compatible con el resto del código, y para reutilizar subclases que
    no pueden recibir la funcionalidad común en la superclase.
  - Enlace oficial: https://refactoring.guru/design-patterns/adapter
  - Nada más: la máquina de estados ya es declarativa (no se agrega State), y los modelos son Eloquent simples.

## Preparación (antes de la Tarea 1, sin entrada en verificacion.txt)

- `vendor/` lo deja el script de lanzamiento (copia del worktree `hefesto-piezas-comunes`, mismo `composer.lock`,
  md5 `efd92c0e…`). Si faltara: `composer install --no-interaction --no-progress`. **Nunca** `composer update` ni
  `composer require`: este plan no agrega dependencias.
- Todo corre ya dentro de `carga-segura` (lo lanza el script del constructor): no anidar otro `carga-segura`.
- Prefijo de Pest de todo el plan (abreviado `PEST` abajo, escribirlo completo en cada comando):
  `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest`
- `S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"`.

## Tarea 1: esqueleto, migraciones 0001–0005, modelos con tenant y cifrado

Archivos nuevos:
- `M/README.md` (qué trae, tablas, dependencias: `comun` y `hefesto/php`; qué falta y su prerrequisito: lista de
  «Tareas posteriores» de este plan; texto público sin mencionar la Ley 21.719 con fecha).
- `M/config/cotizaciones.php`: `['zona_horaria' => 'America/Santiago', 'tasa_iva_bps' => 1900, 'validez_dias' => 15, 'numero_inicio' => 1001]`.
- `M/src/CotizacionesServiceProvider.php` (`final`, `register()` hace `mergeConfigFrom` del config; en la Tarea 2
  se agrega el enlace del cálculo). Sin rutas, sin comandos, sin Schedule en este plan.
- `M/database/migrations/0001_create_cot_ajustes_table.php` … `0005_create_cot_notas_table.php`, con el `Schema`
  de Laravel (sin `->enum()`, sin `DB::statement`/`DB::unprepared`; portable a MariaDB y PostgreSQL):
  - `0001 cot_ajustes`: `ulid('id')->primary()`, `string('tenant_id', 64)->unique()`, `unsignedSmallInteger('validez_dias')->default(15)`, `text('terminos_por_omision')->nullable()`, `unsignedInteger('numero_inicio')->default(1001)`, `timestamps()`.
  - `0002 cot_cotizaciones`: `ulid('id')->primary()`, `string('tenant_id', 64)`, `char('documento_id', 26)->unique()` (sin FK: ver Diagnóstico 2), `string('titulo', 200)`, `unsignedBigInteger('creado_por')`, `foreignUlid('origen_id')->nullable()->constrained('cot_cotizaciones')->nullOnDelete()`, `string('numero_origen', 20)->nullable()`, `unsignedInteger('tasa_iva_bps')->default(1900)`, `string('politica_iva', 10)->default('documento')`, `text('referencia_envio')->nullable()`, `timestamp('enviada_en')->nullable()`, `unsignedInteger('revision')->default(0)`, `timestamps()`; índices `(tenant_id, creado_por)` y `(tenant_id, documento_id)`.
  - `0003 cot_aceptaciones`: `ulid('id')->primary()`, `string('tenant_id', 64)->index()`, `foreignUlid('cotizacion_id')->unique()->constrained('cot_cotizaciones')->restrictOnDelete()`, `text('receptor')`, `text('referencia')`, `boolean('confirmado')->default(false)`, `string('evidencia_ruta')->nullable()`, `char('evidencia_sha256', 64)->nullable()`, `string('evidencia_mime', 50)->nullable()`, `unsignedBigInteger('registrado_por')->nullable()`, `text('registrado_por_texto')->nullable()`, `timestamp('registrada_en')`, `timestamps()`.
  - `0004 cot_seguimientos`: `ulid('id')->primary()`, `string('tenant_id', 64)`, `foreignUlid('cotizacion_id')->constrained('cot_cotizaciones')->restrictOnDelete()`, `text('titulo')`, `text('notas')->nullable()`, `date('vence_el')`, `string('estado', 12)->default('pendiente')`, `timestamp('completada_en')->nullable()`, `unsignedBigInteger('asignado_a')->nullable()`, `unsignedBigInteger('creado_por')`, `timestamps()`; índice `(tenant_id, estado, vence_el)`.
  - `0005 cot_notas`: `ulid('id')->primary()`, `string('tenant_id', 64)->index()`, `foreignUlid('cotizacion_id')->constrained('cot_cotizaciones')->restrictOnDelete()`, `text('texto')`, `unsignedBigInteger('actor_id')->nullable()`, `string('origen', 10)->default('manual')`, `timestamp('ocurrio_en')`, `timestamps()`.
  - Cada `down()` hace `Schema::dropIfExists`.
- Modelos en `M/src/Models/`, todos `final`, con `HasUlids` y `PerteneceATenant`, `$table` explícita:
  - `Cotizacion` (`cot_cotizaciones`): `$fillable = ['titulo']` (exactamente); `$attributes` por omisión
    `tasa_iva_bps 1900`, `politica_iva 'documento'`, `revision 0`; casts `referencia_envio => CifradoCast::class`,
    `enviada_en => 'immutable_datetime'`, `tasa_iva_bps`/`revision`/`creado_por => 'integer'`. Relaciones
    `aceptacion(): HasOne`, `seguimientos(): HasMany`, `notas(): HasMany`, `origen(): BelongsTo` (self).
    Fábrica estática `public static function crearBorrador(string $documentoId, string $titulo, int $creadoPor): self`
    que asigna `documento_id`, `titulo` y `creado_por` con `forceFill` y guarda.
    **IDOR de `origen_id`** (objeción 10): en `static::saving`, si `$model->isDirty('origen_id')` y
    `origen_id !== null`, `Cotizacion::query()->whereKey($model->getAttribute('origen_id'))->firstOrFail()` con el
    `TenantScope` activo (sin `withoutGlobalScopes`): un origen de otro tenant o inexistente lanza
    `ModelNotFoundException` y no se escribe nada.
  - `Aceptacion` (`cot_aceptaciones`): `$fillable = ['receptor', 'referencia', 'confirmado']` (**exactamente**;
    objeción 11). `registrada_en`, `evidencia_ruta`, `evidencia_sha256`, `evidencia_mime`, `registrado_por` y
    `registrado_por_texto` los pone el servidor con `forceFill`. Casts `receptor`, `referencia`, `registrado_por_texto` con `CifradoCast::class`, `confirmado => 'boolean'`, `registrada_en => 'immutable_datetime'`.
  - `Seguimiento` (`cot_seguimientos`): `$fillable = ['titulo', 'notas', 'vence_el', 'asignado_a']`; casts `titulo`, `notas` con `CifradoCast::class`, `vence_el => 'immutable_date'`, `completada_en => 'immutable_datetime'`; `$attributes = ['estado' => 'pendiente']`.
  - `Nota` (`cot_notas`): `$fillable = ['texto', 'ocurrio_en']`; cast `texto => CifradoCast::class`, `ocurrio_en => 'immutable_datetime'`; `$attributes = ['origen' => 'manual']`.
  - `AjustesDeCotizaciones` (`cot_ajustes`): `$fillable = ['validez_dias', 'terminos_por_omision', 'numero_inicio']`;
    `public static function delTenant(): self` = `firstOrCreate([], [validez_dias 15, numero_inicio 1001])` bajo el
    scope (el `tenant_id` lo pone el trait; nunca se pasa).
  - Trait `M/src/Models/PerteneceACotizacion.php` (lo usan `Aceptacion`, `Seguimiento`, `Nota`): en
    `static::saving` (no solo en `creating`; objeción 10), **cuando `$model->isDirty('cotizacion_id')`** (en un
    modelo nuevo siempre lo está), `Cotizacion::query()->whereKey($model->getAttribute('cotizacion_id'))->firstOrFail()`
    (con el `TenantScope` activo): un `cotizacion_id` de otro tenant o inexistente lanza `ModelNotFoundException` y no
    se escribe nada, tanto al crear como al actualizar con `forceFill`.
- `T/Arranque.php` (namespace `Tests\Generador\Modulos\Cotizaciones`), siguiendo `tests/Generador/Modulos/Comun/Arranque.php`:
  - Constantes (objeción 13; las usan los tests de las tareas 1, 2 y 6):
    `public const RUTA_MODULO = 'presets/modulos/cotizaciones';` y
    `public const RUTA_MIGRACIONES = self::RUTA_MODULO.'/database/migrations';`. `preparar()` usa `RUTA_MIGRACIONES`
    para el `--path` del módulo.
  - `registrarAutoload()`: llama a `\Tests\Generador\Modulos\Comun\Arranque::registrarAutoload()` y agrega el PSR-4
    `Hefesto\Modulos\Cotizaciones\` → `presets/modulos/cotizaciones/src/`.
  - `prepararSinBase()`: autoload + `app()->register(ComunServiceProvider::class)` +
    `app()->register(CotizacionesServiceProvider::class)`.
  - `preparar()`: `prepararSinBase()`; si `config('app.key')` está vacío, fija
    `'base64:'.base64_encode(random_bytes(32))`, `app()->forgetInstance('encrypter')` y
    `Crypt::clearResolvedInstance('encrypter')`; si no existe `cot_notas`, `migrate:fresh --force` con
    `--path` = (en SQLite) `database/migrations/2026_06_02_124830_create_activity_log_table.php` o (en otro motor)
    `database/migrations`, más `presets/modulos/comun/database/migrations` y `M/database/migrations`; luego la misma
    transacción con `DatabaseTransactionsManager` que el `Arranque` de `comun`.
  - `conTenant(?string $tenant)`: delega en el de `comun`.
  - `cotizacion(string $tenant, int $creadoPor = 1, string $titulo = 'Sitio web'): Cotizacion`: fija el tenant y
    llama a `Cotizacion::crearBorrador((string) Str::ulid(), $titulo, $creadoPor)`.

Test nuevo, completo, `T/EsquemaYTenantTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Cotizaciones\Models\Aceptacion;
use Hefesto\Modulos\Cotizaciones\Models\AjustesDeCotizaciones;
use Hefesto\Modulos\Cotizaciones\Models\Cotizacion;
use Hefesto\Modulos\Cotizaciones\Models\Nota;
use Hefesto\Modulos\Cotizaciones\Models\Seguimiento;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Cotizaciones\Arranque;

beforeEach(fn () => Arranque::preparar());

it('crea las cinco tablas del modulo con sus columnas', function () {
    expect(Schema::hasColumns('cot_ajustes', ['id', 'tenant_id', 'validez_dias', 'terminos_por_omision', 'numero_inicio']))->toBeTrue()
        ->and(Schema::hasColumns('cot_cotizaciones', ['id', 'tenant_id', 'documento_id', 'titulo', 'creado_por', 'origen_id', 'numero_origen', 'tasa_iva_bps', 'politica_iva', 'referencia_envio', 'enviada_en', 'revision']))->toBeTrue()
        ->and(Schema::hasColumns('cot_aceptaciones', ['id', 'tenant_id', 'cotizacion_id', 'receptor', 'referencia', 'confirmado', 'evidencia_ruta', 'evidencia_sha256', 'evidencia_mime', 'registrado_por', 'registrado_por_texto', 'registrada_en']))->toBeTrue()
        ->and(Schema::hasColumns('cot_seguimientos', ['id', 'tenant_id', 'cotizacion_id', 'titulo', 'notas', 'vence_el', 'estado', 'completada_en', 'asignado_a', 'creado_por']))->toBeTrue()
        ->and(Schema::hasColumns('cot_notas', ['id', 'tenant_id', 'cotizacion_id', 'texto', 'actor_id', 'origen', 'ocurrio_en']))->toBeTrue();
});

it('las migraciones van en orden de FK y son portables', function () {
    $archivos = collect(File::files(base_path(Arranque::RUTA_MIGRACIONES)))->map(fn ($f) => $f->getFilename())->sort()->values()->all();

    expect($archivos)->toBe([
        '0001_create_cot_ajustes_table.php',
        '0002_create_cot_cotizaciones_table.php',
        '0003_create_cot_aceptaciones_table.php',
        '0004_create_cot_seguimientos_table.php',
        '0005_create_cot_notas_table.php',
    ]);
    foreach ($archivos as $archivo) {
        $codigo = (string) file_get_contents(base_path(Arranque::RUTA_MIGRACIONES.'/'.$archivo));
        expect($codigo)->not->toContain('->enum(')->not->toContain('DB::statement')->not->toContain('DB::unprepared');
    }
});

it('documento_id es unico', function () {
    $doc = (string) Str::ulid();
    Arranque::conTenant('A');
    Cotizacion::crearBorrador($doc, 'Uno', 1);

    expect(fn () => Cotizacion::crearBorrador($doc, 'Dos', 1))->toThrow(\Illuminate\Database\QueryException::class);
});

it('una cotizacion de otro tenant no se encuentra y sin tenant no se ve ni se crea nada', function () {
    $a = Arranque::cotizacion('A');
    $b = Arranque::cotizacion('B');

    Arranque::conTenant('A');
    expect(Cotizacion::query()->count())->toBe(1)
        ->and(Cotizacion::query()->find($a->id)?->id)->toBe($a->id)
        ->and(fn () => Cotizacion::query()->findOrFail($b->id))->toThrow(ModelNotFoundException::class);

    Arranque::conTenant(null);
    expect(Cotizacion::query()->count())->toBe(0)
        ->and(fn () => Cotizacion::crearBorrador((string) Str::ulid(), 'Sin tenant', 1))->toThrow(TenantNoResuelto::class)
        ->and(DB::table('cot_cotizaciones')->count())->toBe(2);
});

it('un tenant_id explicito distinto del resuelto se rechaza', function () {
    Arranque::conTenant('A');
    $c = new Cotizacion(['titulo' => 'Forzada']);
    $c->forceFill(['tenant_id' => 'B', 'documento_id' => (string) Str::ulid(), 'creado_por' => 1]);

    expect(fn () => $c->save())->toThrow(TenantNoResuelto::class)
        ->and(DB::table('cot_cotizaciones')->count())->toBe(0);
});

it('los campos controlados no se asignan en masa', function () {
    expect((new Cotizacion)->getFillable())->toBe(['titulo']);
    foreach (['tenant_id', 'documento_id', 'creado_por', 'revision', 'politica_iva', 'tasa_iva_bps', 'referencia_envio', 'enviada_en', 'origen_id', 'numero_origen'] as $campo) {
        expect((new Cotizacion)->isFillable($campo))->toBeFalse("{$campo} no debe ser asignable en masa");
    }
    expect((new Aceptacion)->getFillable())->toBe(['receptor', 'referencia', 'confirmado']);
    foreach (['tenant_id', 'cotizacion_id', 'registrado_por', 'registrado_por_texto', 'registrada_en', 'evidencia_ruta', 'evidencia_sha256', 'evidencia_mime'] as $campo) {
        expect((new Aceptacion)->isFillable($campo))->toBeFalse("{$campo} no debe ser asignable en masa");
    }
    foreach (['tenant_id', 'cotizacion_id', 'estado', 'completada_en', 'creado_por'] as $campo) {
        expect((new Seguimiento)->isFillable($campo))->toBeFalse("{$campo} no debe ser asignable en masa");
    }
    foreach (['tenant_id', 'cotizacion_id', 'actor_id', 'origen'] as $campo) {
        expect((new Nota)->isFillable($campo))->toBeFalse("{$campo} no debe ser asignable en masa");
    }
});

it('los datos personales del modulo quedan cifrados en la base y se leen en claro', function () {
    $c = Arranque::cotizacion('A');
    $c->forceFill(['referencia_envio' => 'Correo a paula@example.com'])->save();

    $acep = $c->aceptacion()->make(['receptor' => 'Paula Muñoz', 'referencia' => 'OC 77 de Paula', 'confirmado' => true]);
    $acep->forceFill(['registrado_por_texto' => 'ana@example.com', 'registrada_en' => now()])->save();

    $seg = $c->seguimientos()->make(['titulo' => 'Llamar a Paula Muñoz', 'notas' => 'Su celular es +56 9 5555 0501', 'vence_el' => '2026-12-05']);
    $seg->forceFill(['creado_por' => 1])->save();

    $nota = $c->notas()->make(['texto' => 'Paula pide factura', 'ocurrio_en' => now()]);
    $nota->save();

    $crudo = json_encode([
        DB::table('cot_cotizaciones')->where('id', $c->id)->value('referencia_envio'),
        DB::table('cot_aceptaciones')->where('id', $acep->id)->first(['receptor', 'referencia', 'registrado_por_texto']),
        DB::table('cot_seguimientos')->where('id', $seg->id)->first(['titulo', 'notas']),
        DB::table('cot_notas')->where('id', $nota->id)->value('texto'),
    ], JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    expect($crudo)->not->toContain('Paula')->not->toContain('paula@')->not->toContain('ana@')->not->toContain('5555')
        ->and($c->fresh()?->referencia_envio)->toBe('Correo a paula@example.com')
        ->and(Aceptacion::query()->find($acep->id)?->registrado_por_texto)->toBe('ana@example.com')
        ->and(Seguimiento::query()->find($seg->id)?->notas)->toBe('Su celular es +56 9 5555 0501')
        ->and(Nota::query()->find($nota->id)?->texto)->toBe('Paula pide factura');
});

it('un hijo con cotizacion_id de otro tenant se rechaza sin escribir', function (string $tabla) {
    $deA = Arranque::cotizacion('A');
    Arranque::conTenant('B');

    $hijo = match ($tabla) {
        'cot_aceptaciones' => (new Aceptacion(['receptor' => 'x', 'referencia' => 'y', 'confirmado' => true]))->forceFill(['registrada_en' => now()]),
        'cot_seguimientos' => (new Seguimiento(['titulo' => 'x', 'vence_el' => '2026-12-05']))->forceFill(['creado_por' => 1]),
        'cot_notas' => (new Nota(['texto' => 'x', 'ocurrio_en' => now()])),
    };
    $hijo->forceFill(['cotizacion_id' => $deA->id]);

    expect(fn () => $hijo->save())->toThrow(ModelNotFoundException::class)
        ->and(DB::table($tabla)->count())->toBe(0);
})->with(['cot_aceptaciones', 'cot_seguimientos', 'cot_notas']);

it('un hijo propio no se puede mover por update a una cotizacion de otro tenant', function (string $tabla) {
    $deA = Arranque::cotizacion('A');
    $deB = Arranque::cotizacion('B');

    $hijo = match ($tabla) {
        'cot_aceptaciones' => (new Aceptacion(['receptor' => 'x', 'referencia' => 'y', 'confirmado' => true]))->forceFill(['registrada_en' => now()]),
        'cot_seguimientos' => (new Seguimiento(['titulo' => 'x', 'vence_el' => '2026-12-05']))->forceFill(['creado_por' => 1]),
        'cot_notas' => (new Nota(['texto' => 'x', 'ocurrio_en' => now()])),
    };
    $hijo->forceFill(['cotizacion_id' => $deB->id])->save();

    expect(fn () => $hijo->forceFill(['cotizacion_id' => $deA->id])->save())->toThrow(ModelNotFoundException::class)
        ->and(DB::table($tabla)->where('id', $hijo->id)->value('cotizacion_id'))->toBe($deB->id);
})->with(['cot_aceptaciones', 'cot_seguimientos', 'cot_notas']);

it('origen_id no puede apuntar a una cotizacion de otro tenant, ni al crear ni al actualizar', function () {
    $deA = Arranque::cotizacion('A');
    $deB = Arranque::cotizacion('B');
    $otraDeB = Arranque::cotizacion('B', 1, 'Copia');

    expect(fn () => $otraDeB->forceFill(['origen_id' => $deA->id])->save())->toThrow(ModelNotFoundException::class)
        ->and(DB::table('cot_cotizaciones')->where('id', $otraDeB->id)->value('origen_id'))->toBeNull();

    $nueva = new Cotizacion(['titulo' => 'Cruzada']);
    $nueva->forceFill(['documento_id' => (string) Str::ulid(), 'creado_por' => 1, 'origen_id' => $deA->id]);
    expect(fn () => $nueva->save())->toThrow(ModelNotFoundException::class)
        ->and(DB::table('cot_cotizaciones')->where('tenant_id', 'B')->count())->toBe(2);

    $otraDeB->forceFill(['origen_id' => $deB->id])->save();
    expect(DB::table('cot_cotizaciones')->where('id', $otraDeB->id)->value('origen_id'))->toBe($deB->id);
});

it('los ajustes por omision del tenant son validez 15 e inicio 1001, uno por tenant', function () {
    Arranque::conTenant('A');
    $a = AjustesDeCotizaciones::delTenant();
    expect($a->validez_dias)->toBe(15)->and($a->numero_inicio)->toBe(1001)
        ->and(AjustesDeCotizaciones::delTenant()->id)->toBe($a->id);

    Arranque::conTenant('B');
    expect(AjustesDeCotizaciones::delTenant()->id)->not->toBe($a->id)
        ->and(DB::table('cot_ajustes')->count())->toBe(2);
});
```

(Los casts `integer` de `validez_dias`/`numero_inicio` en `AjustesDeCotizaciones` son necesarios para que `toBe(15)` pase.)

Verificación:
- Rojo: `bash $S/verificar.sh cotizaciones-dominio 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/EsquemaYTenantTest.php'`
- Verde: `bash $S/verificar.sh cotizaciones-dominio 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/EsquemaYTenantTest.php'` → 0 fallos.
- `bash $S/verificar.sh cotizaciones-dominio 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `[OK] No errors`.

Criterios: cinco tablas en orden de FK, portables; tenant que falla cerrado en lectura y escritura; hijos que no
cruzan de tenant ni al crear ni al actualizar (`saving` + `isDirty`), `origen_id` solo dentro del tenant; PII
cifrada en reposo; `$fillable` mínimo (`Aceptacion` solo `receptor`, `referencia`, `confirmado`). Commit: `feat(cotizaciones): esqueleto del módulo con sus cinco tablas, tenant que falla cerrado y PII cifrada`.

## Tarea 2: cálculo de totales en enteros detrás de un puerto propio, con los vectores v1

Archivos nuevos en `M/src/Calculo/` (namespace `Hefesto\Modulos\Cotizaciones\Calculo`):
- `enum PoliticaIva: string { case Documento = 'documento'; case Linea = 'linea'; }` (D-1: `documento` por omisión).
  En la Tarea 2 también se agrega a `Cotizacion` el cast `politica_iva => PoliticaIva::class`.
- `enum TipoDescuento: string { case Porcentaje = 'porcentaje'; case Monto = 'monto'; }` (R-DESC-3: uno por línea).
- `final readonly class LineaCotizada`: `__construct(public Dinero $precioUnitario, public Cantidad $cantidad,
  public bool $afecto = true, public TipoDescuento $descuentoTipo = TipoDescuento::Porcentaje, public int $descuentoValor = 0)`
  y `public static function de(int $precio, int $milesimas, int $descuento = 0, bool $afecto = true, TipoDescuento $tipo = TipoDescuento::Porcentaje): self`.
- `final readonly class TotalDeLinea`: `__construct(public Dinero $bruto, public Dinero $descuento, public Dinero $neto, public Dinero $iva, public Dinero $total, public bool $afecto)`.
- `final readonly class TotalesDeCotizacion`: `__construct(public Dinero $netoAfecto, public Dinero $netoExento, public Dinero $iva, public Dinero $total, public array $lineas)` con `@param list<TotalDeLinea> $lineas`.
- `final class DescuentoInvalido extends \DomainException`.
- `interface CalculaTotalesDeCotizacion` con
  `public function calcular(array $lineas, PoliticaIva $politica, int $tasaBps): TotalesDeCotizacion;`
  (`@param list<LineaCotizada> $lineas`). Docblock: «Puerto del módulo. La pieza común es
  `CalculadoraDeTotales::calcular(array $lineas, Dinero $descuentoGlobal, string $politica, int $tasaBps): Totales`
  (spec de piezas comunes, Anexo D P-2); cuando `documentos` exista, un adaptador la llama con
  `Dinero::clp(0)` (sin descuento global en v1, R-DESC-3) y este puerto no cambia.»
- `final class CalculoConNucleoChile implements CalculaTotalesDeCotizacion`, solo con `Hefesto\Chile`:
  1. Tasa fuera de `0..10000` → `\InvalidArgumentException('La tasa de IVA debe estar entre 0 y 10000 bps')`.
  2. Por línea: `bruto = Checkout::lineTotal(precio, milesimas)`.
     - Porcentaje: valor fuera de `0..100` → `DescuentoInvalido('El descuento porcentual debe estar entre 0 y 100')`;
       `descuento = intdiv(bruto * pct + 50, 100)` (R-DESC-1, half-up).
     - Monto: valor `< 0` o `> bruto` → `DescuentoInvalido('El descuento supera el valor de la línea')` (R-DESC-2).
     - `neto = bruto - descuento`.
  3. `netoAfecto = Σ neto de las afectas`, `netoExento = Σ neto de las exentas` (R-IVA-2).
  4. IVA: `Documento` → `Iva::fromNet(netoAfecto, tasa)->vat`, repartido por línea con
     `Sale::allocate(iva, [neto de cada línea afecta o 0 si exenta])`; `Linea` → `Iva::fromNet(neto, tasa)->vat` por
     cada afecta y la suma (R-IVA-1). Exentas: IVA 0.
  5. `total = netoAfecto + netoExento + iva`; `total` de línea = `neto + iva de línea`.
  6. Lista vacía → todo en 0.
  7. Las `Hefesto\Core\NucleoException` que lancen `Checkout`, `Iva` o `Sale` (negativo, desborde) se propagan **sin
     envolver ni capturar**; el porcentaje se valida antes de multiplicar y, con descuento 0, no se multiplica (no hay
     `bruto * 0` que pueda desbordar).
  Sin coma flotante en `M/src/Calculo/` (objeción 3; lo vigila un test por tokens, no por regex): ningún literal
  decimal (`T_DNUMBER`), ningún `/` ni `/=` (división: solo `intdiv`), ningún `**`/`**=` (`T_POW`, `T_POW_EQUAL`),
  ningún cast `(float)`/`(double)` (`T_DOUBLE_CAST`) y ninguna llamada a `round`, `floor`, `ceil`, `floatval`,
  `fdiv`, `intval` ni `is_float`. Los comentarios y docblocks no cuentan (el test los quita antes).
- `CotizacionesServiceProvider::register()` agrega `$this->app->bind(CalculaTotalesDeCotizacion::class, CalculoConNucleoChile::class);`.

Test nuevo, completo, `T/CalculoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Core\NucleoException;
use Hefesto\Modulos\Cotizaciones\Calculo\CalculaTotalesDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Calculo\DescuentoInvalido;
use Hefesto\Modulos\Cotizaciones\Calculo\LineaCotizada;
use Hefesto\Modulos\Cotizaciones\Calculo\PoliticaIva;
use Hefesto\Modulos\Cotizaciones\Calculo\TipoDescuento;
use Illuminate\Support\Facades\File;
use Tests\Generador\Modulos\Cotizaciones\Arranque;

beforeEach(function () {
    Arranque::prepararSinBase();
    $this->calc = app(CalculaTotalesDeCotizacion::class);
});

it('descuento porcentual half-up 3x333 al 10 da neto 899 e IVA 171', function () {
    $t = $this->calc->calcular([LineaCotizada::de(333, 3000, 10)], PoliticaIva::Documento, 1900);

    expect($t->lineas[0]->bruto->clp)->toBe(999)
        ->and($t->lineas[0]->descuento->clp)->toBe(100)
        ->and($t->lineas[0]->neto->clp)->toBe(899)
        ->and($t->iva->clp)->toBe(171)
        ->and($t->total->clp)->toBe(1070);
});

it('vector MVP 2x480000 al 10 da 1028160 con ambas politicas', function (PoliticaIva $p) {
    $t = $this->calc->calcular([LineaCotizada::de(480000, 2000, 10)], $p, 1900);

    expect($t->lineas[0]->bruto->clp)->toBe(960000)
        ->and($t->lineas[0]->descuento->clp)->toBe(96000)
        ->and($t->netoAfecto->clp)->toBe(864000)
        ->and($t->iva->clp)->toBe(164160)
        ->and($t->total->clp)->toBe(1028160);
})->with(PoliticaIva::cases());

it('descuento .5 exacto redondea hacia arriba y 100 por ciento deja la linea en 0', function () {
    $t = $this->calc->calcular([LineaCotizada::de(5, 1000, 10), LineaCotizada::de(1000, 1000, 100)], PoliticaIva::Documento, 1900);

    expect($t->lineas[0]->descuento->clp)->toBe(1)
        ->and($t->lineas[0]->neto->clp)->toBe(4)
        ->and($t->lineas[1]->neto->clp)->toBe(0)
        ->and($t->lineas[1]->total->clp)->toBe(0);
});

it('descuento por monto 30000 da total 535500', function () {
    $t = $this->calc->calcular([LineaCotizada::de(480000, 1000, 30000, true, TipoDescuento::Monto)], PoliticaIva::Documento, 1900);

    expect($t->netoAfecto->clp)->toBe(450000)->and($t->iva->clp)->toBe(85500)->and($t->total->clp)->toBe(535500);
});

it('descuento invalido falla con mensaje', function (LineaCotizada $l, string $mensaje) {
    expect(fn () => $this->calc->calcular([$l], PoliticaIva::Documento, 1900))->toThrow(DescuentoInvalido::class, $mensaje);
})->with([
    'monto mayor al bruto' => [LineaCotizada::de(480000, 1000, 500000, true, TipoDescuento::Monto), 'El descuento supera el valor de la línea'],
    'monto negativo' => [LineaCotizada::de(480000, 1000, -1, true, TipoDescuento::Monto), 'El descuento supera el valor de la línea'],
    'porcentaje 101' => [LineaCotizada::de(1000, 1000, 101), 'El descuento porcentual debe estar entre 0 y 100'],
    'porcentaje negativo' => [LineaCotizada::de(1000, 1000, -1), 'El descuento porcentual debe estar entre 0 y 100'],
]);

it('politica documento da 6069 y politica linea da 6070', function () {
    $lineas = [LineaCotizada::de(2550, 1000), LineaCotizada::de(2550, 1000)];
    $doc = $this->calc->calcular($lineas, PoliticaIva::Documento, 1900);
    $lin = $this->calc->calcular($lineas, PoliticaIva::Linea, 1900);

    expect($doc->iva->clp)->toBe(969)->and($doc->total->clp)->toBe(6069)
        ->and([$doc->lineas[0]->iva->clp, $doc->lineas[1]->iva->clp])->toBe([485, 484])
        ->and($lin->iva->clp)->toBe(970)->and($lin->total->clp)->toBe(6070)
        ->and([$lin->lineas[0]->iva->clp, $lin->lineas[1]->iva->clp])->toBe([485, 485]);
});

it('linea exenta no lleva IVA y suma a neto exento', function (PoliticaIva $p) {
    $t = $this->calc->calcular([LineaCotizada::de(480000, 2000, 10), LineaCotizada::de(120000, 1000, 0, false)], $p, 1900);

    expect($t->netoAfecto->clp)->toBe(864000)
        ->and($t->netoExento->clp)->toBe(120000)
        ->and($t->iva->clp)->toBe(164160)
        ->and($t->lineas[1]->iva->clp)->toBe(0)
        ->and($t->total->clp)->toBe(1148160);
})->with(PoliticaIva::cases());

it('tasa 0 y tasa 10000 bps se calculan y fuera de rango falla', function () {
    $l = [LineaCotizada::de(480000, 2000, 10)];

    expect($this->calc->calcular($l, PoliticaIva::Linea, 0)->total->clp)->toBe(864000)
        ->and($this->calc->calcular($l, PoliticaIva::Linea, 10000)->total->clp)->toBe(1728000)
        ->and(fn () => $this->calc->calcular($l, PoliticaIva::Linea, 10001))->toThrow(\InvalidArgumentException::class)
        ->and(fn () => $this->calc->calcular($l, PoliticaIva::Linea, -1))->toThrow(\InvalidArgumentException::class);
});

it('cantidad 2,5 por 35000 da 87500 y lista vacia da cero', function () {
    expect($this->calc->calcular([LineaCotizada::de(35000, 2500)], PoliticaIva::Documento, 1900)->lineas[0]->bruto->clp)->toBe(87500)
        ->and($this->calc->calcular([], PoliticaIva::Documento, 1900)->total->clp)->toBe(0);
});

/**
 * Casos from_net de iva.json que el cálculo puede reproducir: tasa ≤ 10000 bps y neto ≤ 10^12 (los netos mayores
 * desbordan en la suma neto + IVA y no son montos de una cotización).
 *
 * @return array<string, array{int, int, int, int}>
 */
function vectoresIvaFromNetV1(): array
{
    $d = json_decode((string) file_get_contents(base_path('core-rs/vectores/v1/iva.json')), true, flags: JSON_THROW_ON_ERROR);
    $casos = [];
    foreach ($d['cases'] as $c) {
        if ($c['fn'] !== 'from_net' || ! isset($c['out'])) {
            continue;
        }
        $neto = (int) $c['in']['net'];
        $tasa = (int) $c['in']['rate_bps'];
        if ($tasa > 10000 || $neto > 1_000_000_000_000) {
            continue;
        }
        $casos[(string) $c['id']] = [$neto, $tasa, (int) $c['out']['vat'], (int) $c['out']['total']];
    }

    return $casos;
}

/**
 * Todos los casos de venta.json `linea`: los válidos con su bruto esperado y los de error con null. Se calculan
 * sobre una línea **exenta** (objeción 1): así `Iva::fromNet` recibe neto afecto 0 y los brutos cercanos a
 * PHP_INT_MAX no desbordan en el IVA (Iva.php:21-25), solo se prueba `Checkout::lineTotal`.
 *
 * @return array<string, array{int, int, ?int}>
 */
function vectoresVentaLineaV1(): array
{
    $d = json_decode((string) file_get_contents(base_path('core-rs/vectores/v1/venta.json')), true, flags: JSON_THROW_ON_ERROR);
    $casos = [];
    foreach ($d['linea'] as $c) {
        $casos[(string) $c['nombre']] = [(int) $c['precio'], (int) $c['cantidad_milli'], isset($c['esperado']) ? (int) $c['esperado'] : null];
    }

    return $casos;
}

dataset('iva_from_net_v1', fn () => vectoresIvaFromNetV1());
dataset('venta_linea_v1', fn () => vectoresVentaLineaV1());

it('una linea afecta de cantidad 1 reproduce iva.json from_net v1 con ambas politicas', function (int $neto, int $tasa, int $iva, int $total) {
    foreach (PoliticaIva::cases() as $p) {
        $t = $this->calc->calcular([LineaCotizada::de($neto, 1000)], $p, $tasa);
        expect($t->iva->clp)->toBe($iva)->and($t->total->clp)->toBe($total);
    }
})->with('iva_from_net_v1');

it('el bruto de una linea exenta reproduce venta.json linea v1, y los casos error lanzan NucleoException', function (int $precio, int $milesimas, ?int $esperado) {
    $calcular = fn () => $this->calc->calcular([LineaCotizada::de($precio, $milesimas, 0, false)], PoliticaIva::Documento, 1900);

    if ($esperado === null) {
        expect($calcular)->toThrow(NucleoException::class);

        return;
    }

    $t = $calcular();
    expect($t->lineas[0]->bruto->clp)->toBe($esperado)
        ->and($t->lineas[0]->iva->clp)->toBe(0)
        ->and($t->netoExento->clp)->toBe($esperado)
        ->and($t->total->clp)->toBe($esperado);
})->with('venta_linea_v1');

it('los vectores v1 que se prueban, ya filtrados, son 20 o mas por archivo', function () {
    $venta = vectoresVentaLineaV1();

    expect(count(vectoresIvaFromNetV1()))->toBeGreaterThanOrEqual(20)
        ->and(count(array_filter($venta, fn (array $c) => $c[2] !== null)))->toBeGreaterThanOrEqual(20)
        ->and(count(array_filter($venta, fn (array $c) => $c[2] === null)))->toBeGreaterThanOrEqual(1);
});

it('el calculo no usa coma flotante (por tokens, sin comentarios)', function () {
    $funciones = ['round', 'floor', 'ceil', 'floatval', 'fdiv', 'intval', 'is_float'];
    $tokensProhibidos = [T_DNUMBER => 'literal decimal', T_POW => '**', T_POW_EQUAL => '**=', T_DIV_EQUAL => '/=', T_DOUBLE_CAST => '(float)'];
    $archivos = File::allFiles(base_path(Arranque::RUTA_MODULO.'/src/Calculo'));
    expect($archivos)->not->toBeEmpty();

    foreach ($archivos as $f) {
        $tokens = array_values(array_filter(
            token_get_all($f->getContents()),
            fn ($t) => ! (is_array($t) && in_array($t[0], [T_COMMENT, T_DOC_COMMENT], true)),
        ));
        foreach ($tokens as $t) {
            if (! is_array($t)) {
                expect($t)->not->toBe('/', "{$f->getFilename()}: división con / (usar intdiv)");

                continue;
            }
            expect(array_key_exists($t[0], $tokensProhibidos))->toBeFalse("{$f->getFilename()}:{$t[2]}: ".($tokensProhibidos[$t[0]] ?? ''));
            if (in_array($t[0], [T_STRING, T_NAME_FULLY_QUALIFIED, T_NAME_QUALIFIED], true)) {
                $nombre = strtolower(ltrim((string) strrchr('\\'.$t[1], '\\'), '\\'));
                expect(in_array($nombre, $funciones, true))->toBeFalse("{$f->getFilename()}:{$t[2]}: {$t[1]}");
            }
        }
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh cotizaciones-dominio 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/CalculoTest.php'`
- Verde: `bash $S/verificar.sh cotizaciones-dominio 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones'` → 0 fallos.
- `bash $S/verificar.sh cotizaciones-dominio 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

(Cuentas de los vectores: `iva.json` deja 22 casos `from_net` tras el filtro; `venta.json` `linea` trae 25 casos,
20 con `esperado` y 5 con `error` (2 `overflow`, 3 `negative_amount`), todos lanzados por `Checkout::lineTotal`.)

Criterios: R-DESC-1/2/3, R-IVA-1/2/4 y los vectores v1 al peso, sin float. Commit: `feat(cotizaciones): totales en enteros detrás de un puerto propio, probados con los vectores v1 del núcleo`.

## Tarea 3: máquina de estados, contexto de guardas armado en el servidor y vigencia

Archivos nuevos:
- `M/resources/statemachine/cotizacion.machine.json`: **exactamente** el JSON de la spec §5 (líneas 266-296),
  sin cambiar nombres, orden, guardas, roles, banderas ni eventos.
- `M/src/Reglas/CotizacionInvalida.php`: `final class CotizacionInvalida extends \DomainException`.
- `M/src/Reglas/Vigencia.php` (`final`, estático, zona `America/Santiago`):
  - `fecha(string $ymd): CarbonImmutable`: exige `preg_match('/\A\d{4}-\d{2}-\d{2}\z/D', $ymd) === 1` (anclas
    `\A`/`\z`: un `\n` final no pasa; objeción 7) y fecha real (ida y vuelta igual); si no,
    `CotizacionInvalida('Fecha inválida')`.
  - `calcular(string $fecha, int $validezDias): string` (Y-m-d): validez fuera de `1..365` →
    `CotizacionInvalida('La validez debe estar entre 1 y 365 días')`; `fecha + validez` (R-VIG-1).
  - `validar(string $fecha, string $vigenteHasta): void`: anterior → `CotizacionInvalida('La vigencia no puede ser anterior a la fecha')`.
  - `estaVigente(string $vigenteHasta, ?CarbonImmutable $ahora = null): bool` = `vigenteHasta >= hoy` en Santiago,
    con `$ahora ?? CarbonImmutable::now('America/Santiago')` convertido a Santiago (R-VIG-2).
- `M/src/Estados/HechosDeCotizacion.php`: `final readonly class` con
  `__construct(public int $lineas, public Dinero $total, public string $vigenteHasta, public Dinero $pagadoNeto,
  public ?string $referenciaEnvio = null, public ?string $receptor = null, public ?string $referencia = null,
  public bool $confirmado = false)`. Docblock: «Lo arma el servidor desde la base (Documento, Caja y la aceptación
  en curso cuando existan, tarea posterior P2). Nunca desde la petición.»
- `M/src/Estados/ContextoDeCotizacion.php`: `final class` con
  `public static function payload(HechosDeCotizacion $h, ?CarbonImmutable $ahora = null): array` que devuelve
  exactamente las claves `lineas` (int), `total` (int CLP), `vigente` (bool, vía `Vigencia::estaVigente`),
  `referencia_envio`, `receptor`, `referencia` (`?string`, `trim` y `''` → `null`), `confirmado` (bool) y
  `pagado_neto` (int CLP), con su `@return array{...}` exacto.
- `M/src/Estados/MaquinaDeCotizacion.php`: `final class` con `public const RUTA` (ruta absoluta al JSON vía
  `dirname(__DIR__, 2).'/resources/statemachine/cotizacion.machine.json'`), `public static function maquina(): Machine`
  (`Machine::fromFile`, memoizado) y `public static function evaluar(string $estado, string $accion,
  HechosDeCotizacion $h, TransitionContext $contexto, ?CarbonImmutable $ahora = null): TransitionResult` =
  `TransitionValidator::validate(self::maquina(), $estado, $accion, ContextoDeCotizacion::payload($h, $ahora), $contexto)`.

Test nuevo, completo, `T/MaquinaTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Cotizaciones\Estados\ContextoDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Estados\HechosDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Estados\MaquinaDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Reglas\CotizacionInvalida;
use Hefesto\Modulos\Cotizaciones\Reglas\Vigencia;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionErrorCode;
use Tests\Generador\Modulos\Cotizaciones\Arranque;

beforeEach(function () {
    Arranque::prepararSinBase();
    $this->travelTo(CarbonImmutable::parse('2026-12-10 12:00:00', 'America/Santiago'));
    $this->hechos = function (array $c = []): HechosDeCotizacion {
        $v = array_merge([
            'lineas' => 1, 'total' => 1028160, 'vigenteHasta' => '2026-12-16', 'pagadoNeto' => 0,
            'referenciaEnvio' => 'Correo a la clienta', 'receptor' => 'Ana', 'referencia' => 'OC 1', 'confirmado' => true,
        ], $c);

        return new HechosDeCotizacion($v['lineas'], Dinero::clp($v['total']), $v['vigenteHasta'], Dinero::clp($v['pagadoNeto']),
            $v['referenciaEnvio'], $v['receptor'], $v['referencia'], $v['confirmado']);
    };
});

it('cotizacion.machine.json carga como hefesto.statemachine/v1 con lo que declara la spec', function () {
    $m = MaquinaDeCotizacion::maquina();

    expect($m->machine)->toBe('Cotizacion')
        ->and($m->field)->toBe('estado')
        ->and($m->initial)->toBe('borrador')
        ->and($m->states)->toBe(['borrador', 'enviada', 'vencida', 'aceptada', 'rechazada', 'anulada'])
        ->and($m->final)->toBe(['anulada']);
});

it('cada transicion tiene origen, destino, habilidades, banderas y evento de la spec', function (string $nombre, array $desde, string $hacia, array $roles, bool $mfa, bool $motivo, string $evento) {
    $t = MaquinaDeCotizacion::maquina()->transition($nombre);

    expect($t)->not->toBeNull()
        ->and($t->from)->toBe($desde)
        ->and($t->to)->toBe($hacia)
        ->and($t->allowedRoles)->toBe($roles)
        ->and($t->requiresStepUpMfa)->toBe($mfa)
        ->and($t->auditReasonRequired)->toBe($motivo)
        ->and($t->emitEvent)->toBe($evento);
})->with([
    ['enviar', ['borrador'], 'enviada', ['cotizaciones.operar'], false, false, 'cotizacion.enviada'],
    ['vencer', ['enviada'], 'vencida', ['sistema'], false, false, 'cotizacion.vencida'],
    ['aceptar', ['enviada'], 'aceptada', ['cotizaciones.operar'], false, false, 'cotizacion.aceptada'],
    ['rechazar', ['enviada', 'vencida'], 'rechazada', ['cotizaciones.operar'], false, true, 'cotizacion.rechazada'],
    ['anular', ['borrador', 'enviada', 'vencida', 'rechazada'], 'anulada', ['cotizaciones.anular'], false, true, 'cotizacion.anulada'],
    ['anular_aceptada', ['aceptada'], 'anulada', ['cotizaciones.anular'], true, true, 'cotizacion.anulada'],
]);

it('evalua cada transicion como dice la spec', function (string $estado, string $accion, array $cambios, array $roles, bool $mfa, ?string $motivo, ?string $hacia, ?TransitionErrorCode $codigo) {
    $r = MaquinaDeCotizacion::evaluar($estado, $accion, ($this->hechos)($cambios), new TransitionContext($roles, $mfa, $motivo));

    expect($r->ok)->toBe($hacia !== null)->and($r->to)->toBe($hacia)->and($r->code)->toBe($codigo);
})->with([
    'enviar valido' => ['borrador', 'enviar', [], ['cotizaciones.operar'], false, null, 'enviada', null],
    'enviar sin lineas' => ['borrador', 'enviar', ['lineas' => 0], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'enviar total 0' => ['borrador', 'enviar', ['total' => 0], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'enviar vencida' => ['borrador', 'enviar', ['vigenteHasta' => '2026-12-09'], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'enviar sin referencia' => ['borrador', 'enviar', ['referenciaEnvio' => null], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'enviar referencia en blanco' => ['borrador', 'enviar', ['referenciaEnvio' => '   '], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'enviar sin habilidad' => ['borrador', 'enviar', [], [], false, null, null, TransitionErrorCode::RoleDenied],
    'enviar como sistema' => ['borrador', 'enviar', [], ['sistema'], false, null, null, TransitionErrorCode::RoleDenied],
    'enviar desde enviada' => ['enviada', 'enviar', [], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::InvalidFrom],
    'vencer pasada por sistema' => ['enviada', 'vencer', ['vigenteHasta' => '2026-12-09'], ['sistema'], false, null, 'vencida', null],
    'vencer vigente' => ['enviada', 'vencer', [], ['sistema'], false, null, null, TransitionErrorCode::GuardFailed],
    'vencer por usuario' => ['enviada', 'vencer', ['vigenteHasta' => '2026-12-09'], ['cotizaciones.operar', 'cotizaciones.anular'], false, null, null, TransitionErrorCode::RoleDenied],
    'vencer aceptada' => ['aceptada', 'vencer', ['vigenteHasta' => '2026-12-09'], ['sistema'], false, null, null, TransitionErrorCode::InvalidFrom],
    'aceptar valido' => ['enviada', 'aceptar', [], ['cotizaciones.operar'], false, null, 'aceptada', null],
    'aceptar el dia del vencimiento' => ['enviada', 'aceptar', ['vigenteHasta' => '2026-12-10'], ['cotizaciones.operar'], false, null, 'aceptada', null],
    'aceptar vencida por fecha' => ['enviada', 'aceptar', ['vigenteHasta' => '2026-12-09'], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'aceptar sin confirmacion' => ['enviada', 'aceptar', ['confirmado' => false], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'aceptar sin receptor' => ['enviada', 'aceptar', ['receptor' => null], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'aceptar receptor vacio' => ['enviada', 'aceptar', ['receptor' => ''], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'aceptar sin referencia' => ['enviada', 'aceptar', ['referencia' => ' '], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::GuardFailed],
    'aceptar borrador' => ['borrador', 'aceptar', [], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::InvalidFrom],
    'aceptar aceptada' => ['aceptada', 'aceptar', [], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::InvalidFrom],
    'aceptar rechazada' => ['rechazada', 'aceptar', [], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::InvalidFrom],
    'rechazar motivo corto' => ['enviada', 'rechazar', [], ['cotizaciones.operar'], false, 'Caro', null, TransitionErrorCode::ReasonRequired],
    'rechazar con motivo' => ['enviada', 'rechazar', [], ['cotizaciones.operar'], false, 'Eligió otro proveedor', 'rechazada', null],
    'rechazar vencida' => ['vencida', 'rechazar', ['vigenteHasta' => '2026-12-09'], ['cotizaciones.operar'], false, 'Eligió otro proveedor', 'rechazada', null],
    'rechazar borrador' => ['borrador', 'rechazar', [], ['cotizaciones.operar'], false, 'Eligió otro proveedor', null, TransitionErrorCode::InvalidFrom],
    'anular borrador' => ['borrador', 'anular', [], ['cotizaciones.anular'], false, 'Cliente desistió del proyecto', 'anulada', null],
    'anular rechazada con pagos' => ['rechazada', 'anular', ['pagadoNeto' => 300000], ['cotizaciones.anular'], false, 'Cliente desistió del proyecto', null, TransitionErrorCode::GuardFailed],
    'anular sin habilidad' => ['enviada', 'anular', [], ['cotizaciones.operar'], false, 'Cliente desistió del proyecto', null, TransitionErrorCode::RoleDenied],
    'anular sin motivo' => ['enviada', 'anular', [], ['cotizaciones.anular'], false, null, null, TransitionErrorCode::ReasonRequired],
    'anular aceptada por la via comun' => ['aceptada', 'anular', [], ['cotizaciones.anular'], true, 'Cliente desistió del proyecto', null, TransitionErrorCode::InvalidFrom],
    'anular_aceptada sin mfa' => ['aceptada', 'anular_aceptada', [], ['cotizaciones.anular'], false, 'Cliente desistió del proyecto', null, TransitionErrorCode::StepUpRequired],
    'anular_aceptada con pagos' => ['aceptada', 'anular_aceptada', ['pagadoNeto' => 300000], ['cotizaciones.anular'], true, 'Cliente desistió del proyecto', null, TransitionErrorCode::GuardFailed],
    'anular_aceptada valido' => ['aceptada', 'anular_aceptada', [], ['cotizaciones.anular'], true, 'Cliente desistió del proyecto', 'anulada', null],
    'anulada es final' => ['anulada', 'anular', [], ['cotizaciones.anular'], false, 'Cliente desistió del proyecto', null, TransitionErrorCode::InvalidFrom],
    'reabrir no existe' => ['enviada', 'reabrir', [], ['cotizaciones.operar'], false, null, null, TransitionErrorCode::UnknownTransition],
]);

it('acepta el dia del vencimiento hasta las 23:59 de Santiago y a las 02:30Z del dia siguiente, y rechaza a medianoche', function () {
    $h = ($this->hechos)(['vigenteHasta' => '2026-12-16']);
    $ctx = new TransitionContext(['cotizaciones.operar']);

    $this->travelTo(CarbonImmutable::parse('2026-12-16 23:59:00', 'America/Santiago'));
    expect(MaquinaDeCotizacion::evaluar('enviada', 'aceptar', $h, $ctx)->ok)->toBeTrue();

    $this->travelTo(CarbonImmutable::parse('2026-12-17T02:30:00Z'));
    expect(MaquinaDeCotizacion::evaluar('enviada', 'aceptar', $h, $ctx)->ok)->toBeTrue();

    $this->travelTo(CarbonImmutable::parse('2026-12-17 00:00:00', 'America/Santiago'));
    $r = MaquinaDeCotizacion::evaluar('enviada', 'aceptar', $h, $ctx);
    expect($r->ok)->toBeFalse()->and($r->code)->toBe(TransitionErrorCode::GuardFailed)->and($r->detail)->toBe('vigente');
});

it('el payload solo trae las claves de las guardas, con montos enteros y blancos en null', function () {
    $p = ContextoDeCotizacion::payload(($this->hechos)(['referenciaEnvio' => "  \t", 'pagadoNeto' => 5]));

    expect(array_keys($p))->toBe(['lineas', 'total', 'vigente', 'referencia_envio', 'receptor', 'referencia', 'confirmado', 'pagado_neto'])
        ->and($p['total'])->toBe(1028160)
        ->and($p['pagado_neto'])->toBe(5)
        ->and($p['vigente'])->toBeTrue()
        ->and($p['referencia_envio'])->toBeNull();

    $campos = [];
    foreach (['enviar', 'vencer', 'aceptar', 'rechazar', 'anular', 'anular_aceptada'] as $n) {
        foreach (MaquinaDeCotizacion::maquina()->transition($n)?->guard ?? [] as $cond) {
            $campos[] = $cond->field;
        }
    }
    expect(array_diff(array_unique($campos), array_keys($p)))->toBe([]);
});

it('vigencia por omision es fecha mas validez y valida sus limites', function () {
    expect(Vigencia::calcular('2026-12-01', 15))->toBe('2026-12-16')
        ->and(Vigencia::calcular('2026-12-20', 15))->toBe('2027-01-04')
        ->and(fn () => Vigencia::calcular('2026-12-01', 0))->toThrow(CotizacionInvalida::class, 'La validez debe estar entre 1 y 365 días')
        ->and(fn () => Vigencia::calcular('2026-12-01', 366))->toThrow(CotizacionInvalida::class)
        ->and(fn () => Vigencia::validar('2026-12-01', '2026-11-30'))->toThrow(CotizacionInvalida::class, 'La vigencia no puede ser anterior a la fecha')
        ->and(fn () => Vigencia::fecha('2026-02-30'))->toThrow(CotizacionInvalida::class, 'Fecha inválida')
        ->and(fn () => Vigencia::fecha('30-12-2026'))->toThrow(CotizacionInvalida::class, 'Fecha inválida')
        ->and(fn () => Vigencia::fecha("2026-12-01\n"))->toThrow(CotizacionInvalida::class, 'Fecha inválida')
        ->and(Vigencia::fecha('2026-12-01')->toDateString())->toBe('2026-12-01');
    Vigencia::validar('2026-12-01', '2026-12-01');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh cotizaciones-dominio 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/MaquinaTest.php'`
- Verde: `bash $S/verificar.sh cotizaciones-dominio 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones'`
- `bash $S/verificar.sh cotizaciones-dominio 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: máquina idéntica a la spec §5; R-ENV-1, R-VIG-1/2, R-ACE-1, R-REC-1, R-ANU-1 en la capa pura; el
texto en blanco no satisface `present`. Commit: `feat(cotizaciones): máquina de estados y contexto de guardas armado en el servidor, con vigencia en hora de Santiago`.

## Tarea 4: reglas puras de borrador, numeración, cobro y evidencia

Archivos nuevos en `M/src/Reglas/`:
- `LimitesDeCotizacion` (`final`, estático; errores con `CotizacionInvalida`, R-LIM-1, nunca truncan):
  - `titulo(string $t): string` → `trim`; largo (`mb_strlen`) fuera de `1..200` → `'El título debe tener entre 1 y 200 caracteres'`; devuelve el recortado.
  - `terminos(string $t): string` → más de 6000 → `'Los términos no pueden superar 6000 caracteres'`.
  - `nota(string $t): string` → `trim`; fuera de `1..2000` → `'La nota debe tener entre 1 y 2000 caracteres'`.
  - `puedeAgregarLinea(int $actuales): void` → `$actuales >= 100` → `'Máximo 100 líneas'`.
  - `cantidad(Cantidad $c): void` → fuera de `1..10_000_000` milésimas → `'La cantidad debe estar entre 0,001 y 10000'`.
  - `precio(Dinero $p): void` → fuera de `0..100_000_000` → `'El precio debe estar entre 0 y 100.000.000'`.
  - `articuloActivo(bool $activo): void` → `false` → `'Selecciona un artículo activo'` (solo al agregar; una línea ya cotizada no se toca).
- `Cotizacion::crearBorrador` (de la Tarea 1) pasa el título por `LimitesDeCotizacion::titulo()`.
- `Numeracion` (`final`, estático): `PREFIJO = 'COT-'`; `formatear(int $n): string` (`$n < 1` → `\InvalidArgumentException`);
  `etiquetaDeBorrador(string $ulid): string` = `'Borrador · '.strtoupper(substr($ulid, -6))` (R-NUM-1).
- `CobroNoAdmitido extends \DomainException`, `MedioNoPermitidoEnCotizacion extends \DomainException` (excepciones
  del módulo; no se reutiliza ni se inventa `MedioNoPermitido` de `caja`).
- `PoliticaDeCobro` (`final`, estático; la parte del módulo de R-COB-1, la que la spec asigna al servicio
  `CobrosDeCotizacion`): `MEDIOS = ['efectivo', 'transferencia', 'tarjeta_externa']`;
  `validar(string $estado, string $medio): void` → estado `≠ 'aceptada'` → `CobroNoAdmitido('La cotización no admite cobros en este estado')`;
  medio fuera de la lista → `MedioNoPermitidoEnCotizacion('Medio de pago no permitido en una cotización')`.
  Saldo, referencia y sesión de caja son reglas de `caja` (tarea posterior P3).
- `EvidenciaInvalida extends \DomainException`; `EvidenciaValidada` (`final readonly`: `string $mime, string $sha256, int $bytes`);
  `ValidadorDeEvidencia` (`final`, estático, R-ACE-2): `MIMES = ['application/pdf', 'image/png', 'image/jpeg', 'image/webp']`,
  `MAX_BYTES = 10 * 1024 * 1024`; `validar(string $ruta): EvidenciaValidada` → tamaño `> MAX_BYTES` →
  `'La evidencia supera 10 MB'`; MIME por contenido con `(new \finfo(FILEINFO_MIME_TYPE))->file($ruta)` (nunca la
  extensión) fuera de la lista → `'Formato de evidencia no permitido'`; `sha256 = hash_file('sha256', $ruta)`.
  Guardarla cifrada en disco privado es la tarea posterior P2.

Test nuevo, completo, `T/ReglasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Cotizaciones\Models\Cotizacion;
use Hefesto\Modulos\Cotizaciones\Reglas\CobroNoAdmitido;
use Hefesto\Modulos\Cotizaciones\Reglas\CotizacionInvalida;
use Hefesto\Modulos\Cotizaciones\Reglas\EvidenciaInvalida;
use Hefesto\Modulos\Cotizaciones\Reglas\LimitesDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Reglas\MedioNoPermitidoEnCotizacion;
use Hefesto\Modulos\Cotizaciones\Reglas\Numeracion;
use Hefesto\Modulos\Cotizaciones\Reglas\PoliticaDeCobro;
use Hefesto\Modulos\Cotizaciones\Reglas\ValidadorDeEvidencia;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Cotizaciones\Arranque;

beforeEach(fn () => Arranque::preparar());

it('titulo de 201 caracteres falla con error y no se trunca; se recorta el espacio', function () {
    expect(fn () => LimitesDeCotizacion::titulo(str_repeat('a', 201)))->toThrow(CotizacionInvalida::class, 'El título debe tener entre 1 y 200 caracteres')
        ->and(fn () => LimitesDeCotizacion::titulo('   '))->toThrow(CotizacionInvalida::class)
        ->and(LimitesDeCotizacion::titulo(str_repeat('ñ', 200)))->toBe(str_repeat('ñ', 200))
        ->and(LimitesDeCotizacion::titulo('  Sitio web  '))->toBe('Sitio web');

    Arranque::conTenant('A');
    expect(fn () => Cotizacion::crearBorrador((string) Str::ulid(), str_repeat('a', 201), 1))->toThrow(CotizacionInvalida::class)
        ->and(DB::table('cot_cotizaciones')->count())->toBe(0);
});

it('limites de terminos, notas, lineas, cantidad, precio y articulo', function () {
    expect(fn () => LimitesDeCotizacion::terminos(str_repeat('a', 6001)))->toThrow(CotizacionInvalida::class, 'Los términos no pueden superar 6000 caracteres')
        ->and(LimitesDeCotizacion::terminos(str_repeat('a', 6000)))->toHaveLength(6000)
        ->and(fn () => LimitesDeCotizacion::nota(''))->toThrow(CotizacionInvalida::class, 'La nota debe tener entre 1 y 2000 caracteres')
        ->and(fn () => LimitesDeCotizacion::nota(str_repeat('a', 2001)))->toThrow(CotizacionInvalida::class)
        ->and(fn () => LimitesDeCotizacion::puedeAgregarLinea(100))->toThrow(CotizacionInvalida::class, 'Máximo 100 líneas')
        ->and(fn () => LimitesDeCotizacion::cantidad(Cantidad::desdeMilesimas(0)))->toThrow(CotizacionInvalida::class, 'La cantidad debe estar entre 0,001 y 10000')
        ->and(fn () => LimitesDeCotizacion::cantidad(Cantidad::desdeMilesimas(10_000_001)))->toThrow(CotizacionInvalida::class)
        ->and(fn () => LimitesDeCotizacion::precio(Dinero::clp(100_000_001)))->toThrow(CotizacionInvalida::class, 'El precio debe estar entre 0 y 100.000.000')
        ->and(fn () => LimitesDeCotizacion::precio(Dinero::clp(-1)))->toThrow(CotizacionInvalida::class)
        ->and(fn () => LimitesDeCotizacion::articuloActivo(false))->toThrow(CotizacionInvalida::class, 'Selecciona un artículo activo');

    LimitesDeCotizacion::puedeAgregarLinea(99);
    LimitesDeCotizacion::cantidad(Cantidad::desdeMilesimas(1));
    LimitesDeCotizacion::cantidad(Cantidad::desdeMilesimas(10_000_000));
    LimitesDeCotizacion::precio(Dinero::clp(0));
    LimitesDeCotizacion::precio(Dinero::clp(100_000_000));
    LimitesDeCotizacion::articuloActivo(true);
});

it('numeracion COT-n y etiqueta de borrador con 6 caracteres del ULID', function () {
    expect(Numeracion::formatear(1001))->toBe('COT-1001')
        ->and(Numeracion::etiquetaDeBorrador('01jabcdefghjkmnpqrstvwxyz0'))->toBe('Borrador · VWXYZ0')
        ->and(fn () => Numeracion::formatear(0))->toThrow(\InvalidArgumentException::class);
});

it('solo una aceptada admite cobros', function (string $estado) {
    expect(fn () => PoliticaDeCobro::validar($estado, 'transferencia'))->toThrow(CobroNoAdmitido::class, 'La cotización no admite cobros en este estado');
})->with(['borrador', 'enviada', 'vencida', 'rechazada', 'anulada']);

it('medios permitidos en una aceptada y credito_cliente o desconocido no', function () {
    foreach (['efectivo', 'transferencia', 'tarjeta_externa'] as $medio) {
        PoliticaDeCobro::validar('aceptada', $medio);
    }
    expect(fn () => PoliticaDeCobro::validar('aceptada', 'credito_cliente'))->toThrow(MedioNoPermitidoEnCotizacion::class)
        ->and(fn () => PoliticaDeCobro::validar('aceptada', 'desconocido'))->toThrow(MedioNoPermitidoEnCotizacion::class);
});

it('evidencia: PDF y PNG reales pasan con sha256; un exe renombrado y una de mas de 10 MB no', function () {
    $dir = sys_get_temp_dir().'/cot-evidencia-'.bin2hex(random_bytes(4));
    mkdir($dir, 0700);
    try {
        file_put_contents("{$dir}/ok.pdf", "%PDF-1.4\n1 0 obj<<>>endobj\ntrailer<<>>\n%%EOF\n");
        file_put_contents("{$dir}/ok.png", base64_decode('iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6kgAAAABJRU5ErkJggg=='));
        file_put_contents("{$dir}/malo.pdf", "MZ\x90\x00\x03\x00\x00\x00\x04\x00\x00\x00\xff\xff\x00\x00".str_repeat("\x00", 64).'This program cannot be run in DOS mode.');
        file_put_contents("{$dir}/grande.pdf", "%PDF-1.4\n".str_repeat('a', 10 * 1024 * 1024));

        $pdf = ValidadorDeEvidencia::validar("{$dir}/ok.pdf");
        expect($pdf->mime)->toBe('application/pdf')
            ->and($pdf->sha256)->toBe(hash_file('sha256', "{$dir}/ok.pdf"))
            ->and(ValidadorDeEvidencia::validar("{$dir}/ok.png")->mime)->toBe('image/png')
            ->and(fn () => ValidadorDeEvidencia::validar("{$dir}/malo.pdf"))->toThrow(EvidenciaInvalida::class, 'Formato de evidencia no permitido')
            ->and(fn () => ValidadorDeEvidencia::validar("{$dir}/grande.pdf"))->toThrow(EvidenciaInvalida::class, 'La evidencia supera 10 MB');
    } finally {
        array_map('unlink', glob("{$dir}/*") ?: []);
        rmdir($dir);
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh cotizaciones-dominio 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/ReglasTest.php'`
- Verde: `bash $S/verificar.sh cotizaciones-dominio 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones'`
- `bash $S/verificar.sh cotizaciones-dominio 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: R-LIM-1 sin truncar, R-NUM-1 (formato), R-COB-1 (estado y medio), R-ACE-2 (MIME por contenido,
tope, sha256). Commit: `feat(cotizaciones): límites del borrador, numeración, política de cobro y validación de evidencia`.

## Tarea 5: seguimientos y notas

Archivos: `M/src/Models/Seguimiento.php` y `M/src/Models/Nota.php` (de la Tarea 1), más
`M/src/Reglas/SeguimientoYaCompletado.php` (`final class … extends \DomainException`).
- `Seguimiento::programar(Cotizacion $cotizacion, string $titulo, string $venceEl, int $creadoPor, ?string $notas = null, ?int $asignadoA = null): self`:
  título `trim` no vacío y ≤ 200 → si no, `CotizacionInvalida('El título del seguimiento es obligatorio')`;
  `Vigencia::fecha($venceEl)` (fecha real); crea con `cotizacion_id` de `$cotizacion` y `creado_por` por `forceFill`
  (el trait `PerteneceACotizacion` rechaza una cotización de otro tenant).
- `Seguimiento::completar(?CarbonImmutable $ahora = null): void`: si ya está `completada` →
  `SeguimientoYaCompletado('El seguimiento ya está completado')`; si no, `estado = 'completada'`,
  `completada_en = $ahora ?? now('America/Santiago')`, guarda.
- `scopePendientesParaHoy(Builder $q, ?CarbonImmutable $ahora = null)` (se usa como `Seguimiento::query()->pendientesParaHoy()`):
  `estado = 'pendiente'` y vence hoy o antes en Santiago (R-SEG-1, incluye atrasados). Fragmento exacto (objeción
  12: el cast `immutable_date` guarda `Y-m-d H:i:s` en SQLite y un `<=` contra `'Y-m-d'` excluiría el mismo día):
  `$hoy = ($ahora ?? CarbonImmutable::now())->setTimezone('America/Santiago');`
  `$q->where('estado', 'pendiente')->whereDate('vence_el', '<=', $hoy->toDateString());`
- `Nota::registrar(Cotizacion $cotizacion, string $texto, ?int $actorId): self`: texto por
  `LimitesDeCotizacion::nota()`, `origen = 'manual'`, `actor_id`, `ocurrio_en = now('America/Santiago')` (R-NOT-1:
  en cualquier estado; el módulo no conoce el estado del documento todavía, así que no lo consulta).

Test nuevo, completo, `T/SeguimientosYNotasTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Cotizaciones\Models\Nota;
use Hefesto\Modulos\Cotizaciones\Models\Seguimiento;
use Hefesto\Modulos\Cotizaciones\Reglas\CotizacionInvalida;
use Hefesto\Modulos\Cotizaciones\Reglas\SeguimientoYaCompletado;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Cotizaciones\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $this->travelTo(CarbonImmutable::parse('2026-12-05 10:00:00', 'America/Santiago'));
});

it('para hoy incluye atrasados y no los futuros ni los completados', function () {
    $c = Arranque::cotizacion('A');
    Seguimiento::programar($c, 'Llamar', '2026-12-04', 1);
    Seguimiento::programar($c, 'Enviar ficha', '2026-12-05', 1);
    Seguimiento::programar($c, 'Visitar', '2026-12-06', 1);
    Seguimiento::programar($c, 'Hecho', '2026-12-03', 1)->completar();

    expect(Seguimiento::query()->pendientesParaHoy()->count())->toBe(2);

    Arranque::conTenant('B');
    expect(Seguimiento::query()->pendientesParaHoy()->count())->toBe(0);
});

it('para hoy usa la fecha de Santiago y no la UTC', function () {
    $c = Arranque::cotizacion('A');
    Seguimiento::programar($c, 'Llamar', '2026-12-06', 1);

    $this->travelTo(CarbonImmutable::parse('2026-12-06T02:30:00Z'));
    expect(Seguimiento::query()->pendientesParaHoy()->count())->toBe(0);

    $this->travelTo(CarbonImmutable::parse('2026-12-06T03:30:00Z'));
    expect(Seguimiento::query()->pendientesParaHoy()->count())->toBe(1);
});

it('el mismo dia cuenta aunque la columna guarde hora, y el ahora explicito se lleva a Santiago', function () {
    $c = Arranque::cotizacion('A');
    Seguimiento::programar($c, 'Hoy', '2026-12-05', 1);

    expect(Seguimiento::query()->pendientesParaHoy()->count())->toBe(1)
        ->and(Seguimiento::query()->pendientesParaHoy(CarbonImmutable::parse('2026-12-05T02:59:00Z'))->count())->toBe(0)
        ->and(Seguimiento::query()->pendientesParaHoy(CarbonImmutable::parse('2026-12-05T03:00:00Z'))->count())->toBe(1);
});

it('completar dos veces falla', function () {
    $s = Seguimiento::programar(Arranque::cotizacion('A'), 'Llamar', '2026-12-05', 1);
    $s->completar();

    expect($s->fresh()?->estado)->toBe('completada')
        ->and($s->fresh()?->completada_en)->not->toBeNull()
        ->and(fn () => $s->completar())->toThrow(SeguimientoYaCompletado::class, 'El seguimiento ya está completado');
});

it('seguimiento sin titulo o con fecha invalida falla sin escribir', function () {
    $c = Arranque::cotizacion('A');

    expect(fn () => Seguimiento::programar($c, '   ', '2026-12-05', 1))->toThrow(CotizacionInvalida::class, 'El título del seguimiento es obligatorio')
        ->and(fn () => Seguimiento::programar($c, 'Llamar', '2026-02-30', 1))->toThrow(CotizacionInvalida::class, 'Fecha inválida')
        ->and(DB::table('cot_seguimientos')->count())->toBe(0);
});

it('seguimiento y nota sobre una cotizacion de otro tenant fallan sin escribir', function () {
    $deA = Arranque::cotizacion('A');
    Arranque::conTenant('B');

    expect(fn () => Seguimiento::programar($deA, 'Llamar', '2026-12-05', 1))->toThrow(ModelNotFoundException::class)
        ->and(fn () => Nota::registrar($deA, 'Nota cruzada', 1))->toThrow(ModelNotFoundException::class)
        ->and(DB::table('cot_seguimientos')->count())->toBe(0)
        ->and(DB::table('cot_notas')->count())->toBe(0);
});

it('la nota se registra con actor y hora, queda cifrada y valida su largo', function () {
    $c = Arranque::cotizacion('A');
    $n = Nota::registrar($c, '  Pide factura a nombre de Juan Pérez  ', 7);

    expect($n->texto)->toBe('Pide factura a nombre de Juan Pérez')
        ->and($n->origen)->toBe('manual')
        ->and($n->actor_id)->toBe(7)
        ->and($n->ocurrio_en?->toDateString())->toBe('2026-12-05')
        ->and((string) DB::table('cot_notas')->where('id', $n->id)->value('texto'))->not->toContain('Juan')
        ->and(fn () => Nota::registrar($c, '', 7))->toThrow(CotizacionInvalida::class)
        ->and(fn () => Nota::registrar($c, str_repeat('a', 2001), 7))->toThrow(CotizacionInvalida::class);
});
```

(`actor_id` necesita cast `integer` en `Nota`.)

Verificación:
- Rojo: `bash $S/verificar.sh cotizaciones-dominio 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/SeguimientosYNotasTest.php'`
- Verde: `bash $S/verificar.sh cotizaciones-dominio 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones'`
- `bash $S/verificar.sh cotizaciones-dominio 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: R-SEG-1 y R-NOT-1, con tenant y cifrado. Commit: `feat(cotizaciones): seguimientos con «para hoy» en hora de Santiago y notas cifradas`.

## Tarea 6: lectura y traducción del JSON del MVP, sin escribir en la base

El importador común (`Importador::registrar`, `imp_origenes`, `imp_corridas`, `dependeDe()` y orden topológico,
D-P-8) **no existe**: este carril no lo implementa ni lo imita. Construye solo lo propio del mapeador
`hefesto-cotizaciones` que es puro: validar la forma del MVP y traducir a objetos del módulo. Escribir en la base
es la tarea posterior P4.

Archivos nuevos en `M/src/Importacion/` (namespace `Hefesto\Modulos\Cotizaciones\Importacion`):
- `EstadoMvpInvalido extends \DomainException`.
- `EstadoMvp::validar(mixed $payload): array` (estático; devuelve el estado `payload.state ?? payload`): replica
  `lib/transfer.ts:2` en el mismo orden y con sus mensajes literales (ver Diagnóstico 8), con `taxRate` 0–100 y
  `validDays` 1–365 en `settings`, `price` entero 0–100.000.000 y `taxable` bool en el catálogo, y en cada cotización
  `id ^\d+$`, `customerId` existente, `customerSnapshot.name` e `issuer.name` presentes, `status` en
  `Borrador|Enviada|Aceptada|Rechazada|Anulada`, `lines`/`payments`/`history` arreglos, `taxRate` 0–100,
  `validUntil ^\d{4}-\d{2}-\d{2}$`; líneas con id único por cotización, `productId` existente, `qty` 1–10000,
  `price` 0–100.000.000, `discount` 0–100, `taxable` bool; pagos con `amount` entero y `reference` no vacía;
  `0 ≤ paid ≤ total` con `FormulaMvp` («Saldo inválido»); tareas con `quoteId` existente. Además (spec §8,
  validaciones extra): `validUntil` y `date` deben ser fechas reales → `'Fecha inválida'` (usa `Vigencia::fecha`
  capturando `CotizacionInvalida`). Enteros: `is_int`, nunca `is_numeric`.
  **Validaciones extra de Hefesto** (objeciones 7 y 8). Cada una corre dentro del chequeo del elemento dueño del
  campo, después de las del MVP para ese elemento, y lanza `EstadoMvpInvalido` con el mensaje literal indicado.
  «Texto» significa `is_string` y largo `mb_strlen` dentro del tope (un arreglo, un número o `null` donde se exige
  texto también falla). Todo patrón usa `\A…\z` con el modificador `D`; ningún `^…$`:
  - id de cotización: `preg_match('/\A[1-9]\d{0,8}\z/D', $id) === 1` (sin ceros a la izquierda, sin `\n` final,
    a lo más 9 dígitos, así `(int) $id` nunca desborda y `siguienteNumero` cabe) → si no, `'Cotización inválida'`;
    además, unicidad por **valor entero** entre las quotes (`(int) $id` repetido) → `'ID inválido o duplicado'`.
  - `validUntil` con `/\A\d{4}-\d{2}-\d{2}\z/D` → `'Cotización inválida'` (y luego fecha real → `'Fecha inválida'`).
  - cotización (`'Cotización inválida'`): `title` texto 1–200 tras `trim`; `terms` texto ≤ 6000; `customerSnapshot.name`
    e `issuer.name` texto 1–200; `sentReference` (si existe) texto ≤ 200; `reason` (si existe) texto ≤ 2000;
    `count(lines) <= 100` (se chequea antes que las líneas; 0 líneas se admite, como en el MVP, para no rechazar borradores vacíos); cada `history[]` con `text` texto ≤ 2000 y `date` texto;
    `acceptance` (si existe) con `receiver`, `reference` y `recordedBy` texto 1–200 y `date` texto.
  - línea (`'Línea inválida'`): `name` texto 1–200, `description` texto ≤ 2000, `unit` texto ≤ 50.
  - pago (`'Pago inválido'`): `amount` `is_int` y `abs($amount) <= 9007199254740991` (el `Number.isSafeInteger` del
    MVP); `reference` texto 1–200; `method` texto ≤ 50.
  - tarea (`'Tarea inválida'`): `title` texto 1–200; `notes` texto ≤ 2000; `status` en `['Pendiente', 'Completada']`
    (estricto); `due` texto con `/\A\d{4}-\d{2}-\d{2}\z/D`; `completedAt` (si existe) texto. Luego `due` fecha real
    → `'Fecha inválida'`.
  - auditoría (`'Auditoría inválida'`, mensaje nuevo de Hefesto): `action` texto 1–50, `reference` texto 1–50,
    `date` texto.
  - settings (`'Configuración inválida'`): `name`, `rut`, `email`, `phone`, `address` texto ≤ 200; `terms` texto ≤ 6000.
- `FormulaMvp::totales(array $quote): array{total: int, pagado: int}` (estático): replica `lib/domain.ts:6-7` con
  la **misma coma flotante** del MVP: `gross = qty * price`, `discount = (int) floor(gross * discount / 100 + 0.5)`,
  `net = gross - discount`, `tax = taxable ? (int) floor(net * taxRate / 100 + 0.5) : 0`; `pagado = Σ amount`.
  Es el único lugar del módulo con float, y existe solo para comparar contra el MVP (docblock que lo diga).
- `CotizacionImportada` (`final readonly`): `idExterno`, `estado`, `?numero`, `?numeroOrigen`, `titulo`,
  `terminos`, `fecha`, `vigenteHasta`, `tasaIvaBps` (int), `PoliticaIva $politica`, `?origenExterno`,
  `?referenciaEnvio`, `?enviadaEn`, `?motivo`, `array $lineas` (lista de
  `array{id_externo, articulo_externo, nombre, descripcion, unidad, cantidad_milesimas, precio_unitario, descuento_tipo, descuento_valor, afecto, precio_incluye_iva}`),
  `TotalesDeCotizacion $totales`, `array $cobros` (lista de
  `array{id_externo, tipo, monto, medio, referencia, ocurrio_en, origen}`), `?array $aceptacion`
  (`array{receptor, referencia, registrado_por_texto, registrada_en, confirmado}`), `array $notas`
  (lista de `array{texto, ocurrio_en, origen}`), `?array $instantaneaCliente`, `?array $instantaneaEmisor`,
  `int $pagadoNeto`. Docblocks con las formas exactas para PHPStan nivel 8.
- `PlanDeImportacion` (`final readonly`): `array $ajustes` (`{validez_dias, terminos_por_omision}`), `array $emisor`
  (`{name, rut, email, phone, address}`, en claro, D-P-10), `list<CotizacionImportada> $cotizaciones`,
  `array $seguimientos` (lista de `{id_externo, cotizacion_externa, titulo, notas, vence_el, estado, completada_en}`),
  `array $auditoria` (lista de `{accion, referencia, ocurrio_en}`), `array<string, string> $rechazadas`
  (id externo → motivo), `list<string> $avisos`, `int $siguienteNumero`, `int $sumaTotales`, `int $sumaPagos`,
  `int $sumaTotalesMvp`, `int $sumaPagosMvp` (cuadratura «antes», spec §8:536; objeción 5).
- `TraduccionMvp` (`final`; `__construct(private CalculaTotalesDeCotizacion $calculo)`;
  `traducir(array $estado, ?CarbonImmutable $hoy = null): PlanDeImportacion`). Reglas (spec §8, tabla líneas 516-531):
  - estado: `Borrador→borrador`, `Enviada→enviada` o `vencida` si `validUntil < hoy` (Santiago), `Aceptada→aceptada`,
    `Rechazada→rechazada`, `Anulada→anulada`;
  - emitida (no borrador) → `numero = Numeracion::formatear((int) id)`, `numeroOrigen = null`; borrador →
    `numero = null`, `numeroOrigen = id`, instantáneas `null` (se cuentan);
  - `title→titulo`, `terms→terminos`, `date→fecha`, `validUntil→vigenteHasta`, `taxRate*100→tasaIvaBps`,
    `politica = PoliticaIva::Linea`; `sentReference→referenciaEnvio`, `sentAt→enviadaEn`, `reason→motivo`;
  - `sourceId→origenExterno` en una segunda pasada (el origen puede venir después); si no está en el archivo, `null`
    y se cuenta;
  - líneas: nombre, descripción, unidad, precio y `afecto` **de la línea** (nunca del catálogo), `articulo_externo =
    productId`, `cantidad_milesimas = qty * 1000`, `descuento_tipo = 'porcentaje'`, `descuento_valor = discount`,
    `precio_incluye_iva = false`;
  - totales con `$this->calculo->calcular(..., PoliticaIva::Linea, tasaIvaBps)`; en una emitida, si `total` difiere de
    `FormulaMvp::totales($q)['total']`, la cotización va a `rechazadas[id] = 'Total distinto del MVP'` y **no** entra a
    `cotizaciones` (spec §8: se rechaza la fila, no se corrige);
  - cobros: `amount > 0` → `abono` por `amount`, `< 0` → `reembolso` por `|amount|`; medio `Transferencia→transferencia`,
    `Efectivo→efectivo`, `Tarjeta externa→tarjeta_externa`, `Reembolso manual` u otro → `desconocido`;
    `origen = 'importado'`, `date→ocurrio_en`; `pagadoNeto = Σ amount`;
  - `acceptance` → `{receptor: receiver, referencia: reference, registrado_por_texto: recordedBy, registrada_en: date, confirmado: true}`;
  - `history[]` → notas `{texto: text, ocurrio_en: date, origen: 'importado'}`; `actor` se descarta (D-P-7: nada a `com_transiciones`);
  - `tasks[]` → seguimientos (`Pendiente→pendiente`, `Completada→completada` con `completada_en = completedAt`, si no `null`);
  - `audit[]` → solo `{accion: action, referencia: reference, ocurrio_en: date}` (`actor` y `detail` se descartan);
  - `settings` → ajustes (`validDays`, `terms`) y emisor (`name, rut, email, phone, address`); `settings.taxRate ≠ 19`
    → aviso exacto `'taxRate de settings distinto de 19 (<n>): las cotizaciones nuevas usan 1900 bps'`;
  - **fila rechazada en cascada** (objeción 6): cuando una cotización va a `rechazadas`, salen también del plan sus
    seguimientos (`tasks[]` con `quoteId` = su id) y su auditoría (`audit[]` con `reference` = su id); y toda
    cotización traducida cuyo `sourceId` sea una rechazada queda con `origenExterno = null`. El rechazo se decide
    antes de resolver orígenes, seguimientos y auditoría (la segunda pasada ya conoce el conjunto de rechazadas);
  - avisos exactos, en este orden y solo si el conteo es > 0: `'instantáneas de borrador descartadas: <n>'`,
    `'origen no encontrado: <n>'`, `'origen rechazado: <n>'`, `'seguimientos descartados por fila rechazada: <n>'`,
    `'auditoría descartada por fila rechazada: <n>'` (el de `taxRate` de settings, si aplica, va antes de todos);
  - `siguienteNumero = max(ids de todas las quotes, borradores incluidos) + 1` (R-NUM-2);
  - cuadratura «después»: `sumaTotales` = Σ `total` de las cotizaciones traducidas; `sumaPagos` = Σ `pagadoNeto` de
    las traducidas. Cuadratura «antes»: `sumaTotalesMvp` = Σ `FormulaMvp::totales($q)['total']` y `sumaPagosMvp` =
    Σ `FormulaMvp::totales($q)['pagado']` sobre **todas** las quotes del archivo, borradores incluidos. Sin rechazos
    ambas parejas son iguales; con rechazos, `sumaTotalesMvp - sumaTotales` y `sumaPagosMvp - sumaPagos` son la suma
    MVP de las filas rechazadas.
  - **No escribe** (objeción 9): nada en `M/src/Importacion/` usa `DB`, `Model`, `Storage`, `File`, los modelos de
    `Hefesto\Modulos\Cotizaciones\Models`, el contenedor (`app(`, `resolve(`), funciones de archivo
    (`file_put_contents`, `fopen`, `fwrite`, `unlink`, `rename`, `copy`, `mkdir`, `touch`) ni métodos de escritura de
    Eloquent (`save`, `create`, `insert`, `update`, `delete`, `upsert`, `forceFill`, `firstOrCreate`,
    `updateOrCreate`). La dependencia de cálculo entra solo por el constructor. Lo vigilan tres tests: arch de Pest,
    tokens y `DB::listen` con 0 consultas durante `traducir()`.
- Fixture nuevo `T/fixtures/mvp-estado.json`, **exactamente**:

```json
{
  "format": "hefesto-cotizaciones",
  "schemaVersion": 1,
  "settings": {"name": "Hefesto Studio", "rut": "", "email": "", "phone": "", "address": "Santiago, Chile", "taxRate": 19, "validDays": 15, "terms": "50% de anticipo para iniciar."},
  "customers": [
    {"id": "c1", "name": "Café Bosque", "contact": "Paula Muñoz", "rut": "", "email": "paula@example.com", "phone": "+56 9 5555 0501", "address": "Providencia", "notes": ""},
    {"id": "c2", "name": "Distribuidora Norte", "contact": "Rodrigo Salas", "rut": "", "email": "rodrigo@example.com", "phone": "+56 9 5555 0502", "address": "Quilicura", "notes": ""},
    {"id": "c3", "name": "Estudio Bruma", "contact": "Carolina Fuentes", "rut": "", "email": "carolina@example.com", "phone": "+56 9 5555 0503", "address": "Ñuñoa", "notes": ""}
  ],
  "catalog": [
    {"id": "p1", "name": "Sitio web corporativo", "sku": "WEB-001", "category": "Desarrollo", "unit": "proyecto", "price": 520000, "taxable": true, "description": "Hasta 5 páginas.", "active": true},
    {"id": "p5", "name": "Consultoría técnica", "sku": "CON-001", "category": "Consultoría", "unit": "hora", "price": 45000, "taxable": true, "description": "Diagnóstico.", "active": true},
    {"id": "p6", "name": "Capacitación exenta", "sku": "CAP-001", "category": "Formación", "unit": "curso", "price": 120000, "taxable": false, "description": "Curso.", "active": false}
  ],
  "quotes": [
    {"id": "1004", "title": "Consultoría (copia)", "customerId": "c3", "customerSnapshot": {"id": "c3", "name": "Estudio Bruma"}, "issuer": {"name": "Hefesto Studio"}, "date": "2026-12-02", "validUntil": "2026-12-17", "taxRate": 19, "terms": "50% de anticipo para iniciar.", "status": "Borrador", "sourceId": "1001",
     "lines": [{"id": "l1004", "productId": "p5", "name": "Consultoría técnica", "description": "Diagnóstico.", "unit": "hora", "qty": 3, "price": 45000, "discount": 0, "taxable": true}],
     "payments": [], "history": [{"date": "2026-12-02T12:00:00.000Z", "text": "Duplicada desde COT-1001", "actor": "ana@example.com"}]},
    {"id": "1003", "title": "Sitio web", "customerId": "c1", "customerSnapshot": {"id": "c1", "name": "Café Bosque (antiguo)"}, "issuer": {"name": "Hefesto Studio"}, "date": "2026-12-01", "validUntil": "2026-12-16", "taxRate": 19, "terms": "50% de anticipo para iniciar.", "status": "Enviada", "sentAt": "2026-12-01T13:00:00.000Z", "sentReference": "Correo a Paula",
     "lines": [{"id": "l1003", "productId": "p1", "name": "Sitio web a medida", "description": "Diseño propio.", "unit": "proyecto", "qty": 2, "price": 480000, "discount": 10, "taxable": true}],
     "payments": [], "history": [{"date": "2026-12-01T12:00:00.000Z", "text": "Cotización de demostración", "actor": "ana@example.com"}]},
    {"id": "1002", "title": "Tienda y curso", "customerId": "c2", "customerSnapshot": {"id": "c2", "name": "Distribuidora Norte"}, "issuer": {"name": "Hefesto Studio"}, "date": "2026-12-01", "validUntil": "2026-12-16", "taxRate": 19, "terms": "50% de anticipo para iniciar.", "status": "Borrador", "sourceId": "999",
     "lines": [{"id": "l1002a", "productId": "p1", "name": "Sitio web corporativo", "description": "Hasta 5 páginas.", "unit": "proyecto", "qty": 1, "price": 480000, "discount": 0, "taxable": true},
               {"id": "l1002b", "productId": "p6", "name": "Capacitación exenta", "description": "Curso.", "unit": "curso", "qty": 1, "price": 120000, "discount": 0, "taxable": false}],
     "payments": [], "history": []},
    {"id": "1001", "title": "Consultoría", "customerId": "c3", "customerSnapshot": {"id": "c3", "name": "Estudio Bruma"}, "issuer": {"name": "Hefesto Studio"}, "date": "2026-12-01", "validUntil": "2026-12-16", "taxRate": 19, "terms": "50% de anticipo para iniciar.", "status": "Aceptada", "sentAt": "2026-12-01T14:00:00.000Z", "sentReference": "Correo a Carolina",
     "lines": [{"id": "l1001", "productId": "p5", "name": "Consultoría técnica", "description": "Diagnóstico.", "unit": "hora", "qty": 4, "price": 45000, "discount": 0, "taxable": true}],
     "payments": [{"id": "pay1", "date": "2026-12-03T15:00:00.000Z", "amount": 50000, "method": "Transferencia", "reference": "TRF-1"},
                  {"id": "pay2", "date": "2026-12-04T15:00:00.000Z", "amount": -10000, "method": "Reembolso manual", "reference": "DEV-1"}],
     "acceptance": {"receiver": "Carolina Fuentes", "reference": "OC 77", "recordedBy": "ana@example.com", "date": "2026-12-02T18:00:00.000Z"},
     "history": [{"date": "2026-12-02T18:00:00.000Z", "text": "Aceptación registrada: Carolina Fuentes", "actor": "ana@example.com"}]},
    {"id": "1005", "title": "Asesoría", "customerId": "c2", "customerSnapshot": {"id": "c2", "name": "Distribuidora Norte"}, "issuer": {"name": "Hefesto Studio"}, "date": "2026-12-01", "validUntil": "2026-12-16", "taxRate": 19, "terms": "50% de anticipo para iniciar.", "status": "Rechazada", "sentAt": "2026-12-01T15:00:00.000Z", "sentReference": "WhatsApp a Rodrigo", "reason": "Eligió otro proveedor",
     "lines": [{"id": "l1005", "productId": "p5", "name": "Consultoría técnica", "description": "Diagnóstico.", "unit": "hora", "qty": 1, "price": 45000, "discount": 0, "taxable": true}],
     "payments": [], "history": []},
    {"id": "1006", "title": "Soporte", "customerId": "c1", "customerSnapshot": {"id": "c1", "name": "Café Bosque"}, "issuer": {"name": "Hefesto Studio"}, "date": "2026-12-02", "validUntil": "2026-12-17", "taxRate": 19, "terms": "50% de anticipo para iniciar.", "status": "Enviada", "sentAt": "2026-12-02T13:00:00.000Z", "sentReference": "Correo a Paula",
     "lines": [{"id": "l1006a", "productId": "p5", "name": "Soporte mensual", "description": "Mes 1.", "unit": "mes", "qty": 1, "price": 2550, "discount": 0, "taxable": true},
               {"id": "l1006b", "productId": "p5", "name": "Soporte mensual", "description": "Mes 2.", "unit": "mes", "qty": 1, "price": 2550, "discount": 0, "taxable": true}],
     "payments": [], "history": []}
  ],
  "tasks": [
    {"id": "t1", "quoteId": "1003", "title": "Consultar recepción", "due": "2026-12-05", "status": "Pendiente", "notes": ""},
    {"id": "t2", "quoteId": "1001", "title": "Coordinar inicio", "due": "2026-12-03", "status": "Completada", "notes": "Llamar a Carolina", "completedAt": "2026-12-03T20:00:00.000Z"}
  ],
  "audit": [
    {"id": "a1", "date": "2026-12-01T13:00:00.000Z", "actor": "ana@example.com", "action": "send", "reference": "1003", "detail": "Sitio web a medida"},
    {"id": "a2", "date": "2026-12-02T18:00:00.000Z", "actor": "ana@example.com", "action": "accept", "reference": "1001", "detail": "Carolina Fuentes"}
  ]
}
```

Test nuevo, completo, `T/ImportacionMvpTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Cotizaciones\Calculo\CalculaTotalesDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Calculo\CalculoConNucleoChile;
use Hefesto\Modulos\Cotizaciones\Calculo\PoliticaIva;
use Hefesto\Modulos\Cotizaciones\Calculo\TotalesDeCotizacion;
use Hefesto\Modulos\Cotizaciones\Importacion\CotizacionImportada;
use Hefesto\Modulos\Cotizaciones\Importacion\EstadoMvp;
use Hefesto\Modulos\Cotizaciones\Importacion\EstadoMvpInvalido;
use Hefesto\Modulos\Cotizaciones\Importacion\FormulaMvp;
use Hefesto\Modulos\Cotizaciones\Importacion\PlanDeImportacion;
use Hefesto\Modulos\Cotizaciones\Importacion\TraduccionMvp;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Storage;
use Tests\Generador\Modulos\Cotizaciones\Arranque;

beforeEach(function () {
    Arranque::prepararSinBase();
    $this->estado = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Cotizaciones/fixtures/mvp-estado.json')), true, flags: JSON_THROW_ON_ERROR);
    $this->traducir = function (?array $estado = null, string $hoy = '2026-12-10 12:00:00'): PlanDeImportacion {
        return app(TraduccionMvp::class)->traducir(EstadoMvp::validar($estado ?? $this->estado), CarbonImmutable::parse($hoy, 'America/Santiago'));
    };
    $this->por = fn (PlanDeImportacion $p, string $id): CotizacionImportada => collect($p->cotizaciones)->firstOrFail(fn (CotizacionImportada $c) => $c->idExterno === $id);
});

it('valida y traduce el estado del MVP: estados, numeros y siguiente', function () {
    $p = ($this->traducir)();

    expect(collect($p->cotizaciones)->mapWithKeys(fn ($c) => [$c->idExterno => [$c->estado, $c->numero, $c->numeroOrigen]])->all())->toBe([
        '1004' => ['borrador', null, '1004'],
        '1003' => ['enviada', 'COT-1003', null],
        '1002' => ['borrador', null, '1002'],
        '1001' => ['aceptada', 'COT-1001', null],
        '1005' => ['rechazada', 'COT-1005', null],
        '1006' => ['enviada', 'COT-1006', null],
    ])->and($p->siguienteNumero)->toBe(1007)
        ->and($p->rechazadas)->toBe([])
        ->and(collect($p->cotizaciones)->every(fn ($c) => $c->politica === PoliticaIva::Linea && $c->tasaIvaBps === 1900))->toBeTrue();
});

it('acepta el envoltorio payload.state', function () {
    $p = app(TraduccionMvp::class)->traducir(EstadoMvp::validar(['format' => 'hefesto-cotizaciones', 'state' => $this->estado]), CarbonImmutable::parse('2026-12-10', 'America/Santiago'));
    expect($p->cotizaciones)->toHaveCount(6);
});

it('una enviada con vigencia pasada llega como vencida y una aceptada no', function () {
    $p = ($this->traducir)(null, '2026-12-20 12:00:00');

    expect(($this->por)($p, '1003')->estado)->toBe('vencida')
        ->and(($this->por)($p, '1001')->estado)->toBe('aceptada');
});

it('la linea conserva nombre y precio de la linea aunque el catalogo difiera, en milesimas y porcentaje', function () {
    $l = ($this->por)(($this->traducir)(), '1003')->lineas[0];

    expect($l)->toBe([
        'id_externo' => 'l1003', 'articulo_externo' => 'p1', 'nombre' => 'Sitio web a medida', 'descripcion' => 'Diseño propio.',
        'unidad' => 'proyecto', 'cantidad_milesimas' => 2000, 'precio_unitario' => 480000, 'descuento_tipo' => 'porcentaje',
        'descuento_valor' => 10, 'afecto' => true, 'precio_incluye_iva' => false,
    ]);
});

it('totales con politica linea al peso y cuadratura de totales y pagos antes y despues', function () {
    $p = ($this->traducir)();

    expect(collect($p->cotizaciones)->mapWithKeys(fn ($c) => [$c->idExterno => $c->totales->total->clp])->all())->toBe([
        '1004' => 160650, '1003' => 1028160, '1002' => 691200, '1001' => 214200, '1005' => 53550, '1006' => 6070,
    ])->and(($this->por)($p, '1002')->totales->netoExento->clp)->toBe(120000)
        ->and($p->sumaTotales)->toBe(2153830)
        ->and($p->sumaPagos)->toBe(40000)
        ->and($p->sumaTotalesMvp)->toBe(2153830)
        ->and($p->sumaPagosMvp)->toBe(40000)
        ->and($p->sumaTotalesMvp)->toBe($p->sumaTotales)
        ->and($p->sumaPagosMvp)->toBe($p->sumaPagos)
        ->and(($this->por)($p, '1001')->pagadoNeto)->toBe(40000);
});

it('dos lineas afectas de 1x2550 dan 6070 con IVA por linea 485 y 485 y no se rechazan: la politica es Linea, no Documento', function () {
    $p = ($this->traducir)();
    $c = ($this->por)($p, '1006');

    expect($c->totales->total->clp)->toBe(6070)
        ->and($c->totales->iva->clp)->toBe(970)
        ->and([$c->totales->lineas[0]->iva->clp, $c->totales->lineas[1]->iva->clp])->toBe([485, 485])
        ->and(FormulaMvp::totales($this->estado['quotes'][5]))->toBe(['total' => 6070, 'pagado' => 0])
        ->and($p->rechazadas)->not->toHaveKey('1006');
});

it('cobros: signo a abono o reembolso, medios mapeados y Reembolso manual a desconocido, origen importado', function () {
    expect(($this->por)(($this->traducir)(), '1001')->cobros)->toBe([
        ['id_externo' => 'pay1', 'tipo' => 'abono', 'monto' => 50000, 'medio' => 'transferencia', 'referencia' => 'TRF-1', 'ocurrio_en' => '2026-12-03T15:00:00.000Z', 'origen' => 'importado'],
        ['id_externo' => 'pay2', 'tipo' => 'reembolso', 'monto' => 10000, 'medio' => 'desconocido', 'referencia' => 'DEV-1', 'ocurrio_en' => '2026-12-04T15:00:00.000Z', 'origen' => 'importado'],
    ]);
});

it('history va a notas sin actor, la aceptacion guarda quien la registro y el borrador descarta instantaneas', function () {
    $p = ($this->traducir)();

    expect(($this->por)($p, '1003')->notas)->toBe([['texto' => 'Cotización de demostración', 'ocurrio_en' => '2026-12-01T12:00:00.000Z', 'origen' => 'importado']])
        ->and(($this->por)($p, '1001')->aceptacion)->toBe(['receptor' => 'Carolina Fuentes', 'referencia' => 'OC 77', 'registrado_por_texto' => 'ana@example.com', 'registrada_en' => '2026-12-02T18:00:00.000Z', 'confirmado' => true])
        ->and(($this->por)($p, '1003')->instantaneaCliente['name'] ?? null)->toBe('Café Bosque (antiguo)')
        ->and(($this->por)($p, '1002')->instantaneaCliente)->toBeNull()
        ->and(($this->por)($p, '1002')->instantaneaEmisor)->toBeNull()
        ->and($p->avisos)->toBe(['instantáneas de borrador descartadas: 2', 'origen no encontrado: 1']);
});

it('sourceId se resuelve aunque el origen venga despues en el arreglo y uno ausente queda null', function () {
    $p = ($this->traducir)();

    expect(($this->por)($p, '1004')->origenExterno)->toBe('1001')
        ->and(($this->por)($p, '1002')->origenExterno)->toBeNull();
});

it('envio, motivo de rechazo, ajustes, emisor, seguimientos y auditoria minimizada', function () {
    $p = ($this->traducir)();

    expect(($this->por)($p, '1003')->referenciaEnvio)->toBe('Correo a Paula')
        ->and(($this->por)($p, '1003')->enviadaEn)->toBe('2026-12-01T13:00:00.000Z')
        ->and(($this->por)($p, '1005')->motivo)->toBe('Eligió otro proveedor')
        ->and($p->ajustes)->toBe(['validez_dias' => 15, 'terminos_por_omision' => '50% de anticipo para iniciar.'])
        ->and($p->emisor)->toBe(['name' => 'Hefesto Studio', 'rut' => '', 'email' => '', 'phone' => '', 'address' => 'Santiago, Chile'])
        ->and($p->seguimientos)->toBe([
            ['id_externo' => 't1', 'cotizacion_externa' => '1003', 'titulo' => 'Consultar recepción', 'notas' => '', 'vence_el' => '2026-12-05', 'estado' => 'pendiente', 'completada_en' => null],
            ['id_externo' => 't2', 'cotizacion_externa' => '1001', 'titulo' => 'Coordinar inicio', 'notas' => 'Llamar a Carolina', 'vence_el' => '2026-12-03', 'estado' => 'completada', 'completada_en' => '2026-12-03T20:00:00.000Z'],
        ])
        ->and($p->auditoria)->toBe([
            ['accion' => 'send', 'referencia' => '1003', 'ocurrio_en' => '2026-12-01T13:00:00.000Z'],
            ['accion' => 'accept', 'referencia' => '1001', 'ocurrio_en' => '2026-12-02T18:00:00.000Z'],
        ]);
});

it('taxRate de settings distinto de 19 se informa y tasas 0 y 100 de una cotizacion se conservan', function () {
    $e = $this->estado;
    $e['settings']['taxRate'] = 10;
    $e['quotes'][1]['taxRate'] = 0;
    $e['quotes'][4]['taxRate'] = 100;
    $p = ($this->traducir)($e);

    expect($p->avisos)->toContain('taxRate de settings distinto de 19 (10): las cotizaciones nuevas usan 1900 bps')
        ->and(($this->por)($p, '1003')->tasaIvaBps)->toBe(0)
        ->and(($this->por)($p, '1003')->totales->total->clp)->toBe(864000)
        ->and(($this->por)($p, '1005')->tasaIvaBps)->toBe(10000)
        ->and(($this->por)($p, '1005')->totales->total->clp)->toBe(90000);
});

it('formas invalidas rechazan sin traducir', function (string $ruta, mixed $valor, string $mensaje) {
    $e = $this->estado;
    data_set($e, $ruta, $valor);

    expect(fn () => EstadoMvp::validar($e))->toThrow(EstadoMvpInvalido::class, $mensaje);
})->with([
    'formato' => ['format', 'otro', 'Formato incompatible'],
    'version' => ['schemaVersion', 2, 'Formato incompatible'],
    'coleccion' => ['tasks', 'no', 'Colección inválida: tasks'],
    'id duplicado' => ['customers.1.id', 'c1', 'ID inválido o duplicado'],
    'settings' => ['settings.validDays', 0, 'Configuración inválida'],
    'catalogo' => ['catalog.0.price', 1.5, 'Catálogo inválido'],
    'id de cotizacion' => ['quotes.0.id', 'A1', 'Cotización inválida'],
    'estado' => ['quotes.0.status', 'Vencida', 'Cotización inválida'],
    'producto ausente' => ['quotes.1.lines.0.productId', 'pX', 'Línea inválida'],
    'qty 0' => ['quotes.1.lines.0.qty', 0, 'Línea inválida'],
    'qty 10001' => ['quotes.1.lines.0.qty', 10001, 'Línea inválida'],
    'descuento 101' => ['quotes.1.lines.0.discount', 101, 'Línea inválida'],
    'referencia de pago vacia' => ['quotes.3.payments.0.reference', '', 'Pago inválido'],
    'pagado mayor al total' => ['quotes.3.payments.0.amount', 999999999, 'Saldo inválido'],
    'pagado negativo' => ['quotes.3.payments.0.amount', 5000, 'Saldo inválido'],
    'tarea huerfana' => ['tasks.0.quoteId', 'nada', 'Tarea inválida'],
    'fecha irreal' => ['quotes.1.validUntil', '2026-02-30', 'Fecha inválida'],
    // objeción 7: id del MVP y anclas
    'id con salto de linea final' => ['quotes.0.id', "1004\n", 'Cotización inválida'],
    'id con cero a la izquierda' => ['quotes.0.id', '01004', 'Cotización inválida'],
    'id de 10 digitos' => ['quotes.0.id', '1234567890', 'Cotización inválida'],
    'id de cotizacion repetido' => ['quotes.0.id', '1003', 'ID inválido o duplicado'],
    'vigencia con salto de linea final' => ['quotes.1.validUntil', "2026-12-16\n", 'Cotización inválida'],
    // objeción 8: tipos y largos (R-LIM-1 y topes de texto)
    'titulo arreglo' => ['quotes.1.title', ['x'], 'Cotización inválida'],
    'titulo de 201' => ['quotes.1.title', str_repeat('a', 201), 'Cotización inválida'],
    'terminos de 6001' => ['quotes.1.terms', str_repeat('a', 6001), 'Cotización inválida'],
    'terminos arreglo' => ['quotes.1.terms', ['x'], 'Cotización inválida'],
    'nombre de la instantanea arreglo' => ['quotes.1.customerSnapshot.name', ['x'], 'Cotización inválida'],
    'referencia de envio arreglo' => ['quotes.1.sentReference', ['x'], 'Cotización inválida'],
    'referencia de envio de 201' => ['quotes.1.sentReference', str_repeat('a', 201), 'Cotización inválida'],
    'motivo arreglo' => ['quotes.4.reason', ['x'], 'Cotización inválida'],
    'motivo de 2001' => ['quotes.4.reason', str_repeat('a', 2001), 'Cotización inválida'],
    '101 lineas' => ['quotes.1.lines', array_map(fn (int $i) => ['id' => "l{$i}", 'productId' => 'p1', 'name' => 'Sitio', 'description' => '', 'unit' => 'proyecto', 'qty' => 1, 'price' => 1000, 'discount' => 0, 'taxable' => true], range(1, 101)), 'Cotización inválida'],
    'texto de historial de 2001' => ['quotes.1.history.0.text', str_repeat('a', 2001), 'Cotización inválida'],
    'texto de historial arreglo' => ['quotes.1.history.0.text', ['x'], 'Cotización inválida'],
    'receptor de aceptacion arreglo' => ['quotes.3.acceptance.receiver', ['x'], 'Cotización inválida'],
    'registrado por de 201' => ['quotes.3.acceptance.recordedBy', str_repeat('a', 201), 'Cotización inválida'],
    'nombre de linea arreglo' => ['quotes.1.lines.0.name', ['x'], 'Línea inválida'],
    'nombre de linea de 201' => ['quotes.1.lines.0.name', str_repeat('a', 201), 'Línea inválida'],
    'descripcion de linea de 2001' => ['quotes.1.lines.0.description', str_repeat('a', 2001), 'Línea inválida'],
    'unidad arreglo' => ['quotes.1.lines.0.unit', ['x'], 'Línea inválida'],
    'monto sobre 2^53-1' => ['quotes.3.payments.0.amount', 9007199254740992, 'Pago inválido'],
    'monto bajo -(2^53-1)' => ['quotes.3.payments.1.amount', -9007199254740992, 'Pago inválido'],
    'monto decimal' => ['quotes.3.payments.0.amount', 50000.5, 'Pago inválido'],
    'referencia de pago arreglo' => ['quotes.3.payments.0.reference', ['x'], 'Pago inválido'],
    'titulo de tarea arreglo' => ['tasks.0.title', ['x'], 'Tarea inválida'],
    'titulo de tarea de 201' => ['tasks.0.title', str_repeat('a', 201), 'Tarea inválida'],
    'notas de tarea de 2001' => ['tasks.0.notes', str_repeat('a', 2001), 'Tarea inválida'],
    'estado de tarea desconocido' => ['tasks.0.status', 'Archivada', 'Tarea inválida'],
    'estado de tarea en minusculas' => ['tasks.0.status', 'pendiente', 'Tarea inválida'],
    'vencimiento de tarea con otro formato' => ['tasks.0.due', '05-12-2026', 'Tarea inválida'],
    'vencimiento de tarea arreglo' => ['tasks.0.due', ['x'], 'Tarea inválida'],
    'vencimiento de tarea irreal' => ['tasks.0.due', '2026-02-30', 'Fecha inválida'],
    'accion de auditoria arreglo' => ['audit.0.action', ['x'], 'Auditoría inválida'],
    'referencia de auditoria de 51' => ['audit.0.reference', str_repeat('1', 51), 'Auditoría inválida'],
    'direccion de settings arreglo' => ['settings.address', ['x'], 'Configuración inválida'],
    'terminos de settings de 6001' => ['settings.terms', str_repeat('a', 6001), 'Configuración inválida'],
]);

it('un total recalculado distinto del MVP rechaza la fila emitida y deja pasar los borradores', function () {
    app()->bind(CalculaTotalesDeCotizacion::class, fn () => new class implements CalculaTotalesDeCotizacion
    {
        public function calcular(array $lineas, PoliticaIva $politica, int $tasaBps): TotalesDeCotizacion
        {
            $t = (new CalculoConNucleoChile)->calcular($lineas, $politica, $tasaBps);

            return new TotalesDeCotizacion($t->netoAfecto, $t->netoExento, $t->iva, $t->total->sumar(Dinero::clp(1)), $t->lineas);
        }
    });
    $p = ($this->traducir)();

    expect($p->rechazadas)->toBe(['1003' => 'Total distinto del MVP', '1001' => 'Total distinto del MVP', '1005' => 'Total distinto del MVP', '1006' => 'Total distinto del MVP'])
        ->and(collect($p->cotizaciones)->pluck('idExterno')->all())->toBe(['1004', '1002']);
});

it('una fila rechazada saca sus seguimientos y su auditoria, deja en null el origen de su copia y la cuadratura lo explica', function () {
    // Calculadora falsa que solo descuadra la cotización 1001 (única con una línea de 45000 x 4 unidades).
    app()->bind(CalculaTotalesDeCotizacion::class, fn () => new class implements CalculaTotalesDeCotizacion
    {
        public function calcular(array $lineas, PoliticaIva $politica, int $tasaBps): TotalesDeCotizacion
        {
            $t = (new CalculoConNucleoChile)->calcular($lineas, $politica, $tasaBps);
            foreach ($lineas as $l) {
                if ($l->precioUnitario->clp === 45000 && $l->cantidad->milesimas === 4000) {
                    return new TotalesDeCotizacion($t->netoAfecto, $t->netoExento, $t->iva, $t->total->sumar(Dinero::clp(1)), $t->lineas);
                }
            }

            return $t;
        }
    });
    $p = ($this->traducir)();
    $mvp1001 = FormulaMvp::totales($this->estado['quotes'][3]);

    expect($p->rechazadas)->toBe(['1001' => 'Total distinto del MVP'])
        ->and(collect($p->cotizaciones)->pluck('idExterno')->all())->toBe(['1004', '1003', '1002', '1005', '1006'])
        ->and(collect($p->seguimientos)->pluck('id_externo')->all())->toBe(['t1'])
        ->and(collect($p->auditoria)->pluck('referencia')->all())->toBe(['1003'])
        ->and(($this->por)($p, '1004')->origenExterno)->toBeNull()
        ->and($p->avisos)->toBe([
            'instantáneas de borrador descartadas: 2',
            'origen no encontrado: 1',
            'origen rechazado: 1',
            'seguimientos descartados por fila rechazada: 1',
            'auditoría descartada por fila rechazada: 1',
        ])
        ->and($p->sumaTotalesMvp)->toBe(2153830)
        ->and($p->sumaPagosMvp)->toBe(40000)
        ->and($p->sumaTotales)->toBe(1939630)
        ->and($p->sumaPagos)->toBe(0)
        ->and($p->sumaTotalesMvp - $p->sumaTotales)->toBe($mvp1001['total'])
        ->and($p->sumaPagosMvp - $p->sumaPagos)->toBe($mvp1001['pagado']);
});

it('FormulaMvp replica domain.ts con su coma flotante', function () {
    $q = ['taxRate' => 19, 'lines' => [['qty' => 2, 'price' => 480000, 'discount' => 10, 'taxable' => true]], 'payments' => [['amount' => 50000], ['amount' => -10000]]];
    $r = ['taxRate' => 19, 'lines' => [['qty' => 3, 'price' => 333, 'discount' => 10, 'taxable' => true]], 'payments' => []];

    expect(FormulaMvp::totales($q))->toBe(['total' => 1028160, 'pagado' => 40000])
        ->and(FormulaMvp::totales($r))->toBe(['total' => 1070, 'pagado' => 0]);
});

arch('la importacion pura no usa la base, los modelos ni el disco')
    ->expect('Hefesto\Modulos\Cotizaciones\Importacion')
    ->not->toUse([DB::class, Model::class, Storage::class, File::class, 'Hefesto\Modulos\Cotizaciones\Models']);

it('la importacion pura no nombra escritura, contenedor ni archivos (por tokens, sin comentarios)', function () {
    $prohibidos = ['db', 'model', 'storage', 'file', 'app', 'resolve', 'file_put_contents', 'fopen', 'fwrite', 'unlink',
        'rename', 'copy', 'mkdir', 'touch', 'save', 'create', 'insert', 'update', 'delete', 'upsert', 'forcefill',
        'firstorcreate', 'updateorcreate'];
    $archivos = File::allFiles(base_path(Arranque::RUTA_MODULO.'/src/Importacion'));
    expect($archivos)->not->toBeEmpty();

    foreach ($archivos as $f) {
        foreach (token_get_all($f->getContents()) as $t) {
            if (! is_array($t) || in_array($t[0], [T_COMMENT, T_DOC_COMMENT], true)) {
                continue;
            }
            if (in_array($t[0], [T_NAME_QUALIFIED, T_NAME_FULLY_QUALIFIED], true)) {
                expect(str_contains(ltrim($t[1], '\\'), 'Hefesto\Modulos\Cotizaciones\Models'))->toBeFalse("{$f->getFilename()}:{$t[2]}: {$t[1]}")
                    ->and(str_starts_with(ltrim($t[1], '\\'), 'Illuminate\Database'))->toBeFalse("{$f->getFilename()}:{$t[2]}: {$t[1]}")
                    ->and(str_starts_with(ltrim($t[1], '\\'), 'Illuminate\Filesystem'))->toBeFalse("{$f->getFilename()}:{$t[2]}: {$t[1]}");
            }
            if (in_array($t[0], [T_STRING, T_NAME_QUALIFIED, T_NAME_FULLY_QUALIFIED], true)) {
                $nombre = strtolower(ltrim((string) strrchr('\\'.$t[1], '\\'), '\\'));
                expect(in_array($nombre, $prohibidos, true))->toBeFalse("{$f->getFilename()}:{$t[2]}: {$t[1]}");
            }
        }
    }
});

it('traducir no hace ninguna consulta a la base', function () {
    $consultas = 0;
    DB::listen(function () use (&$consultas): void {
        $consultas++;
    });

    $p = ($this->traducir)();

    expect($p->cotizaciones)->toHaveCount(6)->and($consultas)->toBe(0);
});
```

(Cuentas del fixture: 1003 = 864000 + 164160; 1002 = 480000 + 91200 + 120000; 1001 = 180000 + 34200 = 214200;
1004 (qty 3) = 135000 + 25650 = 160650; 1005 = 45000 + 8550; 1006 = 5100 + 485 + 485 = 6070 (con política
Documento daría 5100 + 969 = 6069 ≠ 6070 del MVP y se rechazaría); con tasa 100 % en 1005: 45000 + 45000 = 90000;
suma = 2153830; pagos = 50000 − 10000 = 40000. Con la calculadora que solo descuadra 1001: después = 2153830 − 214200
= 1939630 y 0 de pagos; la diferencia con el «antes» es exactamente el total (214200) y el pagado (40000) MVP de
1001. En el test de la calculadora que suma 1 a todo, los borradores también cambian, por eso la cuadratura exacta
se prueba con la calculadora selectiva.)

(Sobre el arch: `pest-plugin-arch` resuelve los namespaces con el `ClassLoader` de Composer y guarda el resultado
en un singleton; el PSR-4 del módulo lo registra `Arranque` en el `beforeEach`. Si en la misma corrida otro test arch
ya hubiera llenado ese singleton, el arch podría pasar sin mirar nada: por eso el test por tokens, que exige
archivos y los recorre, y el de `DB::listen` son los que garantizan. El constructor no toca `composer.json`.)

Verificación:
- Rojo: `bash $S/verificar.sh cotizaciones-dominio 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones/ImportacionMvpTest.php'`
- Verde: `bash $S/verificar.sh cotizaciones-dominio 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones'`
- `bash $S/verificar.sh cotizaciones-dominio 6 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: validación del MVP con sus mensajes más las extra de Hefesto (id `\A[1-9]\d{0,8}\z`, tipos y largos de
R-LIM-1, `tasks.status`, `due`, `amount` seguro), traducción completa de §8 sin escribir (arch, tokens y 0 consultas),
recálculo al peso con política `linea` y rechazo de fila en cascada (seguimientos, auditoría, origen), cuadratura
antes y después, minimización de `history` y `audit`. Commit: `feat(cotizaciones): lectura y traducción del estado del MVP con cuadratura al peso, sin escribir en la base`.

## Verificación final

Cada una con `bash $S/verificar.sh cotizaciones-dominio final '<comando>'`:
- `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Cotizaciones tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors` (completo, sin acotar, sin baseline nuevo ni `@phpstan-ignore`).
- `./vendor/bin/pint --test presets/modulos/cotizaciones tests/Generador/Modulos/Cotizaciones`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

Después: `git status --short` limpio. Commits: uno local por tarea con `git commit --only -- <rutas>`, mensaje en
español con el porqué, **sin** `Co-Authored-By` ni ninguna atribución a IA.

## Tareas posteriores (fuera de este plan; cada una con su prerrequisito)

- **P1 — Documento y cálculo común.** Prerrequisito: plan `nucleo-articulos-documentos` mergeado (Anexo D P-1..P-4,
  P-10). Migración `0006` con la FK `cot_cotizaciones.documento_id → doc_documentos`; `registrarTipo('cotizacion', …)`;
  adaptador `CalculaTotalesDeCotizacion` sobre `CalculadoraDeTotales` (la batería de la Tarea 2 debe pasar con él);
  edición de borrador con `revision` (R-EDI-1), envío con `emitir(closure)`, numeración y `fijarSiguiente`
  (R-ENV, R-NUM, R-IVA-3), vista previa, PDF.
- **P2 — Ejecutor de transiciones.** Prerrequisito: P1. `EjecutorDeTransiciones`, `Actor*`, `RegistroDeAcciones`,
  `#[Transicion]`, listener `TransicionSinEjecutor` y `TransicionesDeCotizacionContratoTest` (spec §6.1); aceptación
  con evidencia cifrada en disco privado; `cotizaciones:vencer`; duplicar (R-DUP-1); outbox `cotizacion.*` sin PII.
- **P3 — Cobros.** Prerrequisito: plan `nucleo-caja` mergeado (B-P2, B-P10, D-P-5, D-P-6). `CobrosDeCotizacion` sobre
  `Caja`, usando `PoliticaDeCobro` de la Tarea 4; anulación con `Caja::pagadoNeto`. **Efectivo exige `SesionCaja`
  abierta (D-6)**: un cobro en `efectivo` sin sesión de caja abierta del actor se rechaza y no escribe; no se usa la
  excepción por clase `caja.efectivo_sin_sesion`. Test obligatorio de P3: `anticipo en efectivo sin sesion de caja
  abierta se rechaza y no escribe; con sesion abierta se registra en ella` (más transferencia y tarjeta externa sin
  sesión, que sí pasan).
- **P4 — Importador que escribe.** Prerrequisito: pieza `importador` (con `imp_origenes`, `imp_corridas`, `dependeDe()`)
  más `clientes` y P1–P3. `MapeadorCotizaciones` registrado con `Importador::registrar`, que consume
  `TraduccionMvp`; idempotencia por id externo, huella, `com_transiciones` con `accion='importar'`. Modos (spec §8,
  objeción 9): **ensayo por omisión** (no escribe nada); `--ejecutar` **solo** con `--aprobacion=<hefesto.aceptacion/v1>`
  válida (sin ella, `--ejecutar` se rechaza); **sin aprobación, solo `--seudonimizar`**. Solo sobre un tenant sin
  cotizaciones previas, o idempotente sobre una corrida anterior del mismo archivo.
- **P5 — ARCOP.** Prerrequisito: plan `nucleo-clientes` mergeado (C-V4). RAT, `FuenteDeDatosDelCliente`, supresión.
- **P6 — HTTP, Policies, Gates, plantilla `TenantRole` y pantallas Inertia** (C10 de la spec): con parada obligatoria
  con César antes de cada pantalla; tests de IDOR HTTP (§6, 14 casos). La plantilla `TenantRole` da
  **`documentos.emitir` al `seller`** (además de `owner` y `manager`; D-7: enviar emite). Por D-5 (el `seller` ve solo
  sus cotizaciones sin `cotizaciones.ver_todas`), P6 incluye obligatoriamente los tests §6 n.º 1 (`seller no ve la
  cotizacion de otro seller del mismo tenant (404)`, ficha y PDF), n.º 2 (`seller no puede enviar, aceptar, rechazar
  ni duplicar una cotizacion ajena`, cada acción 404 y `com_transiciones` sin cambio) y n.º 13 (`seller sin
  cotizaciones.ver_todas no ve ajenas en la lista, el buscador por RUT ni el resumen`), más `seller con ver_todas
  concedida a mano ve ajenas; sin ella no`.
- **P7 — Exportación CSV Odoo** (§8.1). Prerrequisito: P3 y P6.
- Portabilidad real a MariaDB y PostgreSQL de las migraciones (correr esta batería con el patrón `pest.sh` y la
  contraseña por `--env-file`), en P1, cuando entre la FK.

## Fuera de alcance

- Pantallas (Inertia, Filament, Blade), rutas, controladores, Policies, Gates y comandos de consola.
- Cualquier clase o API de `documentos`, `caja`, `clientes`, `articulos` o `importador`: no se crean ni se imitan;
  solo el puerto propio `CalculaTotalesDeCotizacion`.
- Push, PR, merge o tag: nada sale del worktree.
- Tocar `.env`, `.env.*`, `.githooks`, `composer.json` o `composer.lock` (no se agregan dependencias).
- Exportar o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`; anidar `carga-segura`.
- Tocar la skill `minimax-con-arquitecto-claude` o sus scripts, el plan sellado o `base.txt`.
- Editar o borrar a mano `verificacion.txt`: solo escribe en él `verificar.sh`.
- Docker: no se lanza, detiene ni toca ningún contenedor (propio o ajeno); esta batería corre en SQLite.
- Modificar `presets/modulos/comun`, `packages/hefesto-php` o los tests de `comun`.
- Copiar `vendor/` desde una rama con otro `composer.lock`.

Crítica: zona sensible. Copilot no respondió (timeout 900 s, salida vacía, 1-dic). La crítica la hizo un subagente Opus de solo lectura, con veredicto OBJECIONES; se incorporaron las 14. Se sella con ARQ_CRITICA_PLAN=0 (DeepSeek sin saldo, Gemini todavía no critica en la skill).

PLAN_LISTO
