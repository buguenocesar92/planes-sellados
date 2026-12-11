# Plan `nucleo-importador` — arnés común «estado JSON → tablas» (P7)

Estado: **BORRADOR SIN SELLAR**. Se sella sobre el commit de `comun` aprobado (lo avisa dev-a3). Antes de sellar,
el arquitecto corre cada comando de verificación de este plan contra el código real de `comun` y ajusta los nombres
que hayan cambiado.

Entidad: Hefesto. Repo: `hefesto-scaffold`. Worktree: `~/ai-worktrees/hefesto-importador`, rama
`feature/nucleo-importador` (apilada sobre `feature/nucleo-piezas-comunes-spec` @ 73e68fbc).
Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` §7, §6.1, §9 («Importador») y anexos B-P6,
D-P7, D-P8. Dueño de la spec: dev-a3. Dueño de este plan: dev-cf.

## Diagnóstico

1. **No existe ningún importador de datos.** `origin/develop` @ a62d497a no tiene `presets/modulos/`. `scaffold import`
   (PR #141, `generador/Consola/ComandoImport.php:44,93-100`) importa **código**, no datos; su `--dry-run` muestra
   archivos a emitir. No hay nada que reutilizar para el informe.
2. **Los 7 MVP Next y el POS guardan todo en un JSON** (lectura del 1-dic, rutas bajo `~/Dev/personal/mvp/` y
   `~/Dev/personal/hefesto-pos/`):
   - 6 de plantilla (cotizaciones, reservas, arriendos, soporte, distribuidora, mantenciones): sobre
     `{format, version:1, exportedAt, state}`; `state` trae `format`, `schemaVersion:1`, `demo`, `settings` y las
     colecciones. `lib/transfer.ts:2` acepta el sobre o el `state` suelto.
   - Taller: sobre `{format:'hefesto-taller', version:2, state}` (`app/advanced.tsx:17`); el `state` **no trae
     `format`**; `technicians` es una lista de textos y varias referencias van por nombre.
   - POS: sobre `{format:'hefesto-pos', version:2, exportedAt, state}` (`app/page.tsx:60`); el `state` no trae
     `format` ni versión. En base: `pos_stores(id, version, payload text)` (`db/schema.ts:3`).
   - Supabase: fila de `hefesto_<x>_states(workshop_id, state jsonb, revision, updated_at)`
     (`supabase/migrations/202610130001_hefesto_taller.sql:4-9`).
3. **Datos personales por todas partes**: `customers.*` (name, rut, email, phone, address, notes), `audit[].actor`
   (correo del usuario), `customerSnapshot`, fotos base64. §6.1 prohíbe PII en registros que no se borran: el arnés
   no puede copiar valores al informe ni a los logs.
4. **La aprobación**: §7 (73e68fbc) fija el contrato `VerificadorDeAprobacion` con una sola implementación v1, que
   valida `aprobacion-cliente.json` (mismas reglas que `generador/Graduar/Corte/AprobacionDelCliente.php:28-161` de
   `feature/graduar-g5`, reimplementadas en el módulo porque `generador/` no viaja al proyecto generado).
   `hefesto.aceptacion/v1` no tiene esquema: queda fuera de alcance.
5. **`comun` todavía no tiene código** (solo `.superpowers/minimax/nucleo-comun/plan.md`). Este plan consume de él:
   `Hefesto\Modulos\Comun\Tenancy\{ResolutorDeTenant, TenantFijo, TenantNoResuelto, PerteneceATenant}` y
   `Hefesto\Modulos\Comun\Dinero\Dinero`. **No usa `Idempotencia::ejecutar`**: esa pieza devuelve el resultado
   guardado de la primera llamada, y aquí la segunda corrida debe recalcular y decir «0 creados, N sin cambio». La
   idempotencia del importador es `imp_origenes` (identidad + huella).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: Strategy, en dos puntos.
- Patrón: **Strategy** — https://refactoring.guru/es/design-patterns/strategy
- Regla de conveniencia (de `claude-arquitecto.sh patron strategy`): «Conveniente cuando un switch/match evalúa tipos
  o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if
  basta.»
- Casos concretos: (a) `Fuente`, con 4 variantes reales del diagnóstico 2 (respaldo de plantilla, taller v2, POS,
  fila Supabase); (b) `Mapeador`, con al menos 5 que la spec §7 ya nombra (`customers`, `catalog|inventory|products`,
  `suppliers`, `movements`, `payments`) más los de cada vertical. `VerificadorDeAprobacion` tiene **una** sola
  implementación: es una interfaz por contrato de la spec, no se le agrega fábrica ni registro.
- No se introduce ningún otro patrón (ni Pipeline genérico, ni eventos, ni Builder).

## Convenciones (valen para todas las tareas)

- Módulo: `presets/modulos/importador/{README.md, config/importador.php, database/migrations/, src/}`.
  Namespace `Hefesto\Modulos\Importador\`. Prefijo de tabla `imp_`. PK ULID. `tenant_id string(64)` indexado.
- Tests: `tests/Generador/Modulos/Importador/` (namespace `Tests\Generador\Modulos\Importador`), Pest. Fixtures PHP en
  `Fixtures/`, migraciones de prueba en `fixtures/migrations/`.
- Todos los datos de prueba son **sintéticos**: correos `@demo.invalid`, RUT de prueba `11.111.111-1` y
  `22.222.222-2`, nombres «Cliente Uno», «Cliente Dos». Ningún archivo real de un MVP entra al repo.
- Lo pesado va por `~/bin/carga-segura` **sin** definir `CARGA_MAX_TRABAJOS` ni ninguna `CARGA_MAX*`. Prohibido
  tocar `.env`, `.githooks/`, `packages/`, `presets/modulos/comun/`, `generador/` y la skill del arquitecto.
- Commits: uno por tarea, `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada verificación se registra con
  `bash $S/verificar.sh nucleo-importador <N|final> [--rojo] '<comando>'`, con el comando **literal** de la tarea.
- PEST base: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped`.
- Nada de `exec`, `shell_exec`, `proc_open` ni `unserialize`. JSON siempre con `JSON_THROW_ON_ERROR`.
- **Prohibiciones del constructor (regla del 1-dic, sin excepción):** prohibido usar `docker`, `podman` o
  `nerdctl`; inspeccionar contenedores o procesos ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`); leer
  el entorno, los `.env` o las credenciales de otros servicios o sesiones; y editar `verificacion.txt` a mano (solo
  lo escribe `verificar.sh`). Motor de pruebas fijo: **SQLite en memoria** (PEST base). No se definen
  `PORTABILIDAD_*_HOST`: esos tests se saltan. Si algo exige otro motor, una base externa o un contenedor, se
  escribe `bloqueo.md` con el motivo y se detiene esa tarea.
- El informe, los errores, `imp_corridas`, los logs y las excepciones **nunca** llevan valores del archivo: solo
  colección, índice, `id_externo`, nombre de campo y código de error.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Contrato público (lo consumen dev-a3 y las verticales; no se cambia sin avisar)

```php
namespace Hefesto\Modulos\Importador\Fuente;

final readonly class EstadoLeido {
    /** @param array<string, list<array<string,mixed>>> $colecciones  @param array<string, list<scalar>> $listas
     *  @param array<string,mixed> $ajustes */
    public function __construct(
        public string $formato,        // 'hefesto-cotizaciones', 'hefesto-taller', 'hefesto-pos', …
        public int $version,           // schemaVersion; `version` es alias (anexo B, P6)
        public string $origen,         // 'respaldo' | 'taller-v2' | 'pos' | 'supabase'
        public string $archivoSha256,  // sha256 de los bytes del archivo
        public array $colecciones,     // claves del state cuyo valor es lista de objetos
        public array $listas,          // claves cuyo valor es lista de escalares (taller: technicians)
        public array $ajustes,         // settings (el resto de claves se descarta)
    ) {}
}
interface Fuente { /** @throws EstadoInvalido */ public function leer(string $ruta, ?string $formato = null): EstadoLeido; }
final class EstadoInvalido extends \DomainException { public function __construct(public readonly string $codigo) { parent::__construct($codigo); } }
// Implementaciones: ArchivoDeRespaldo, TallerV2, PosStores, FilaSupabase.
// Fuentes::para(string $nombre): Fuente   ('respaldo'|'taller-v2'|'pos'|'supabase'; otro → \InvalidArgumentException)
```

```php
namespace Hefesto\Modulos\Importador\Contratos;

final readonly class Registro { /** @param array<string,mixed> $datos */
    public function __construct(public string $coleccion, public int $indice, public string $idExterno, public array $datos) {} }
final readonly class Rechazo { public function __construct(public string $codigo, public ?string $campo = null) {} }
final readonly class Referencia { public function __construct(public string $modeloTipo, public string $modeloId) {} }
final readonly class Escrito { public function __construct(public string $modeloTipo, public string $modeloId, public int $dinero = 0) {} }

interface Contexto {
    public function formato(): string;
    public function opcion(string $nombre): ?string;                       // 'rut-invalido' => 'rechazar'|'prospecto'
    public function existe(string $coleccion, string $idExterno): bool;    // en el archivo o ya importado
    /** @throws ReferenciaAmbigua|ReferenciaInexistente */
    public function idPorNombre(string $coleccion, string $campo, string $valor): string; // nombre normalizado → id_externo
    public function resolver(string $coleccion, string $idExterno): ?Referencia;          // solo válido en escribir()
    public function previo(Registro $r): ?Referencia;                      // el modelo ya importado de este registro
    /** @return list<scalar> */ public function lista(string $nombre): array;             // taller: technicians
}

interface Mapeador {
    public function formato(): string;                 // formato exacto, o '*' para cualquiera
    public function coleccion(): string;
    /** @return list<string> */ public function dependeDe(): array;       // colecciones que deben escribirse antes
    /** @return array<string,string> ruta con puntos y `*` => nombre|rut|correo|telefono|texto */
    public function camposPersonales(): array;
    /** @return list<Rechazo> */ public function validar(Registro $r, Contexto $c): array; // NO escribe
    public function dinero(Registro $r): int;          // CLP del registro en el origen (0 si no lleva dinero)
    public function escribir(Registro $r, Contexto $c): Escrito;          // crea o actualiza (usa $c->previo($r))
}
```

```php
namespace Hefesto\Modulos\Importador;

final readonly class Opciones { public function __construct(public bool $seudonimizar = false, public string $rutInvalido = 'rechazar') {} }

final class Importador {                          // singleton del contenedor
    public function registrar(Contratos\Mapeador $m): void;   // (formato, colección) repetido → \LogicException
    public function ensayar(Fuente\EstadoLeido $e, Opciones $o): Informe\Informe;      // no escribe NADA
    /** @throws Aprobacion\AprobacionRequerida si $a es null y !$o->seudonimizar */
    public function ejecutar(Fuente\EstadoLeido $e, Opciones $o, ?Aprobacion\AprobacionVerificada $a): Informe\Informe;
}
```

```php
namespace Hefesto\Modulos\Importador\Informe;

final readonly class Informe {
    /** @param array<string, array{leidos:int,crear:int,actualizar:int,sin_cambio:int,rechazados:int,dinero_antes:int,dinero_despues:int}> $conteos
     *  @param list<array{coleccion:string,indice:?int,id_externo:?string,codigo:string,campo:?string}> $errores */
    public function __construct(
        public string $modo,      // 'ensayo' | 'ejecucion' | 'seudonimizada'
        public string $estado,    // 'ok' | 'rechazada' | 'fallida'
        public string $formato, public string $archivoSha256,
        public array $orden,      // colecciones en orden de escritura
        public array $conteos, public array $errores,
        public ?string $corridaId = null,
    ) {}
    public function aJson(): string;   // claves ordenadas recursivamente, JSON_UNESCAPED_UNICODE, sin fechas ni rutas
}
```

Códigos de error cerrados: `archivo_ilegible`, `archivo_demasiado_grande`, `json_invalido`, `formato_desconocido`,
`formato_no_coincide`, `version_no_soportada`, `estado_ausente`, `id_ausente`, `id_no_texto`, `id_duplicado`,
`sin_mapeador`, `dependencia_ciclica`, `dependencia_sin_mapeador`, `referencia_ambigua`, `referencia_inexistente`,
`dinero_no_cuadra`, `fallo_al_escribir`, más los que devuelva cada mapeador en `Rechazo::$codigo`
(`/\A[a-z][a-z0-9_]{2,63}\z/`; otro valor → `\LogicException`).

## Tarea 1 — Esqueleto, migraciones y modelos con tenant

**Archivos**
- `presets/modulos/importador/config/importador.php`:
  `['cliente' => env('IMPORTADOR_CLIENTE'), 'max_bytes' => 67108864, 'profundidad_json' => 64, 'seudonimo' => ['clave' => env('IMPORTADOR_SEUDONIMO_KEY')]]`
- `presets/modulos/importador/database/migrations/0001_create_imp_corridas_table.php`
- `presets/modulos/importador/database/migrations/0002_create_imp_origenes_table.php`
- `presets/modulos/importador/src/ImportadorServiceProvider.php`
- `presets/modulos/importador/src/Models/{Corrida,Origen}.php`
- `tests/Generador/Modulos/Importador/Arranque.php`
- `tests/Generador/Modulos/Importador/EsqueletoTest.php`

**Esquema exacto**
- `imp_corridas`: `ulid id` PK · `string tenant_id 64` index · `string formato 64` · `string origen 16` ·
  `char archivo_sha256 64` · `string modo 16` (`ejecucion|seudonimizada`) · `string estado 16` (`ok|fallida`) ·
  `char aprobacion_sha256 64` nullable · `char documento_sha256 64` nullable · `json conteos` · `json errores` ·
  `dateTime inicio` · `dateTime fin` nullable · timestamps.
  (Un ensayo y una corrida rechazada en validación **no** escriben fila.)
- `imp_origenes`: `ulid id` PK · `string tenant_id 64` · `string formato 64` · `string coleccion 64` ·
  `string id_externo 191` · `string modelo_tipo 191` · `string modelo_id 64` · `char huella_sha256 64` ·
  `ulid corrida_id` index · timestamps · `unique(['tenant_id','formato','coleccion','id_externo'], 'imp_origenes_identidad')`.
- Ambos modelos usan `PerteneceATenant` de `comun`, `HasUlids`, `$guarded = []`; `Corrida` castea `conteos` y
  `errores` a `array`.
- Provider: `mergeConfigFrom`, `singleton(Importador::class)`, `bindIf(VerificadorDeAprobacion::class, AprobacionDeArchivo::class)`,
  comando `importar:estado` solo en consola. Si falta `\Hefesto\Modulos\Comun\Tenancy\ResolutorDeTenant` lanza
  `\LogicException('importador necesita el módulo comun')`. No llama a `loadMigrationsFrom` (igual que `requerimientos`).
- `Arranque` (final class, calca de `tests/Generador/Modulos/Comun/Arranque.php`): `registrarAutoload()` (primero el
  de `Comun\Arranque`, luego `addPsr4('Hefesto\\Modulos\\Importador\\', base_path('presets/modulos/importador/src/'))`),
  `preparar()` (registra los providers de comun e importador; si no existe `imp_corridas` corre
  `migrate:fresh --force` con `database/migrations`, las de comun, las del módulo y
  `tests/Generador/Modulos/Importador/fixtures/migrations`; abre transacción y la revierte en
  `beforeApplicationDestroyed`), `conTenant(?string $t)` (delegado al de comun).

**Test (escribirlo primero) — `EsqueletoTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Importador\Models\Corrida;
use Hefesto\Modulos\Importador\Models\Origen;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Importador\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

function origenDePrueba(string $idExterno = 'c1'): Origen
{
    return Origen::create([
        'formato' => 'hefesto-prueba', 'coleccion' => 'customers', 'id_externo' => $idExterno,
        'modelo_tipo' => 'prueba', 'modelo_id' => '01HX', 'huella_sha256' => str_repeat('a', 64),
        'corrida_id' => '01HXCORRIDA0000000000000000',
    ]);
}

it('crea las dos tablas del módulo', function () {
    expect(Schema::hasTable('imp_corridas'))->toBeTrue()
        ->and(Schema::hasTable('imp_origenes'))->toBeTrue()
        ->and(Schema::hasColumns('imp_corridas', ['tenant_id', 'archivo_sha256', 'aprobacion_sha256', 'documento_sha256', 'conteos', 'errores']))->toBeTrue()
        ->and(Schema::hasColumns('imp_origenes', ['tenant_id', 'formato', 'coleccion', 'id_externo', 'huella_sha256', 'corrida_id']))->toBeTrue();
});

it('no guarda un origen sin tenant resuelto', function () {
    Arranque::conTenant(null);
    origenDePrueba();
})->throws(TenantNoResuelto::class);

it('aísla los orígenes por tenant', function () {
    Arranque::conTenant('tenant-a');
    origenDePrueba();
    Arranque::conTenant('tenant-b');
    expect(Origen::count())->toBe(0);
    origenDePrueba(); // misma identidad en otro tenant: permitido
    expect(Origen::count())->toBe(1);
});

it('impide dos orígenes con la misma identidad en un tenant', function () {
    Arranque::conTenant('tenant-a');
    origenDePrueba();
    origenDePrueba();
})->throws(QueryException::class);

it('una consulta sin tenant devuelve cero corridas', function () {
    Arranque::conTenant('tenant-a');
    Corrida::create([
        'formato' => 'hefesto-prueba', 'origen' => 'respaldo', 'archivo_sha256' => str_repeat('b', 64),
        'modo' => 'seudonimizada', 'estado' => 'ok', 'conteos' => [], 'errores' => [], 'inicio' => now(),
    ]);
    Arranque::conTenant(null);
    expect(Corrida::count())->toBe(0);
});
```

**Verificación**
- Rojo: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Importador/EsqueletoTest.php` → falla (clases inexistentes).
- Verde: el mismo comando → `Tests: 5 passed`.
- `./vendor/bin/pint --test presets/modulos/importador tests/Generador/Modulos/Importador` → sin diferencias.

**Criterios de aceptación**: los 5 tests en verde; ninguna migración usa tipos que no existan en MariaDB y
PostgreSQL (`json`, `char`, `string`, `ulid`, `dateTime`).

## Tarea 2 — Fuentes y normalización

**Archivos**: `src/Fuente/{EstadoLeido,EstadoInvalido,Fuente,Fuentes,LectorDeJson,ArchivoDeRespaldo,TallerV2,PosStores,FilaSupabase}.php`,
`tests/Generador/Modulos/Importador/FuentesTest.php`, `tests/Generador/Modulos/Importador/Fixtures/Estados.php`.

**Reglas exactas**
- `LectorDeJson::leer(string $ruta): array{0: array<mixed>, 1: string}` (datos, sha256):
  - la ruta debe ser un archivo regular y legible (`is_file`, `!is_link`, `is_readable`) → si no, `archivo_ilegible`;
  - `filesize > config('importador.max_bytes')` → `archivo_demasiado_grande` (se comprueba **antes** de leer);
  - `json_decode($bytes, true, config('importador.profundidad_json'), JSON_THROW_ON_ERROR | JSON_BIGINT_AS_STRING)`;
    cualquier `\JsonException` o raíz que no sea objeto → `json_invalido`.
- `ArchivoDeRespaldo`: `state = payload['state'] ?? payload` (como `lib/transfer.ts:2`). `formato = state['format']`;
  si falta → `formato_desconocido`. Si el sobre trae `format` y difiere del del estado → `formato_no_coincide`.
  Si se pasó `$formato` y difiere → `formato_no_coincide`. `version = state['schemaVersion'] ?? state['version'] ?? payload['version']`;
  si no es entero ≥ 1 → `version_no_soportada`.
- `TallerV2`: exige sobre con `format === 'hefesto-taller'` y `state` objeto (si no, `formato_no_coincide` /
  `estado_ausente`). `version = payload['version']`, debe ser `2` → si no, `version_no_soportada`. `formato = 'hefesto-taller'`.
- `PosStores`: acepta el respaldo `{format:'hefesto-pos', version:2, state}` **o** el objeto de estado suelto (el
  contenido de `pos_stores.payload`), que se reconoce por tener las claves `products`, `sales` y `sessions`.
  `formato = 'hefesto-pos'`, `version = 2`. Otra forma → `formato_desconocido`.
- `FilaSupabase`: objeto con `state` (objeto) y `revision` (entero ≥ 0); opcional `workshop_id`, que se **descarta**.
  El `state` se procesa como en `ArchivoDeRespaldo` (trae su `format`). Sin `state` → `estado_ausente`.
- Reparto del `state` (común a las cuatro): valor que es lista no vacía de objetos, o lista vacía → `colecciones`;
  lista no vacía de escalares → `listas`; clave `settings` → `ajustes`; el resto se descarta. Una lista que mezcla
  objetos y escalares → `json_invalido`.
- `origen` = `'respaldo' | 'taller-v2' | 'pos' | 'supabase'`.
- Ninguna excepción lleva en su mensaje contenido del archivo ni la ruta: solo el código.

**`Fixtures/Estados.php`** (datos sintéticos, lo escribe el constructor tal cual):
```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Importador\Fixtures;

final class Estados
{
    /** @return array<string,mixed> */
    public static function prueba(): array
    {
        return [
            'format' => 'hefesto-prueba', 'schemaVersion' => 1, 'demo' => true,
            'settings' => ['name' => 'Negocio Demo'],
            'customers' => [
                ['id' => 'c1', 'name' => 'Cliente Uno', 'rut' => '11.111.111-1', 'email' => 'uno@demo.invalid', 'phone' => '+56911111111'],
                ['id' => 'c2', 'name' => 'Cliente Dos', 'rut' => '22.222.222-2', 'email' => 'dos@demo.invalid', 'phone' => '+56922222222'],
            ],
            'payments' => [
                ['id' => 'p1', 'customerId' => 'c1', 'amount' => 3000],
                ['id' => 'p2', 'customerId' => 'c2', 'amount' => 1590],
                ['id' => 'p3', 'customerId' => 'c1', 'amount' => -500],
            ],
            'audit' => [],
        ];
    }

    /** @param array<string,mixed> $contenido */
    public static function archivo(array $contenido): string
    {
        $ruta = tempnam(sys_get_temp_dir(), 'imp-');
        file_put_contents($ruta, json_encode($contenido, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE));

        return $ruta;
    }

    /** @return array<string,mixed> */
    public static function sobre(array $estado, int $version = 1): array
    {
        return ['format' => $estado['format'] ?? 'hefesto-prueba', 'version' => $version, 'exportedAt' => '2026-12-01T12:00:00.000Z', 'state' => $estado];
    }
}
```

**Test (escribirlo primero) — `FuentesTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Importador\Fuente\EstadoInvalido;
use Hefesto\Modulos\Importador\Fuente\Fuentes;
use Tests\Generador\Modulos\Importador\Arranque;
use Tests\Generador\Modulos\Importador\Fixtures\Estados;

beforeEach(function () {
    Arranque::preparar();
});

function codigoAlLeer(string $fuente, string $ruta, ?string $formato = null): string
{
    try {
        Fuentes::para($fuente)->leer($ruta, $formato);
    } catch (EstadoInvalido $e) {
        return $e->codigo;
    }

    return 'sin_error';
}

it('lee el sobre y el estado suelto de la plantilla con el mismo resultado', function () {
    $estado = Estados::prueba();
    $a = Fuentes::para('respaldo')->leer(Estados::archivo(Estados::sobre($estado)));
    $b = Fuentes::para('respaldo')->leer(Estados::archivo($estado));

    expect($a->formato)->toBe('hefesto-prueba')
        ->and($a->version)->toBe(1)
        ->and($a->origen)->toBe('respaldo')
        ->and(array_keys($a->colecciones))->toBe(['customers', 'payments', 'audit'])
        ->and($a->colecciones)->toBe($b->colecciones)
        ->and($a->ajustes)->toBe(['name' => 'Negocio Demo'])
        ->and($a->archivoSha256)->toMatch('/\A[0-9a-f]{64}\z/')
        ->and($a->archivoSha256)->not->toBe($b->archivoSha256);
});

it('acepta version como alias de schemaVersion', function () {
    $estado = Estados::prueba();
    unset($estado['schemaVersion']);
    $estado['version'] = 1;
    expect(Fuentes::para('respaldo')->leer(Estados::archivo($estado))->version)->toBe(1);
});

it('rechaza formatos que no coinciden', function () {
    $sobre = Estados::sobre(Estados::prueba());
    $sobre['format'] = 'hefesto-otro';
    expect(codigoAlLeer('respaldo', Estados::archivo($sobre)))->toBe('formato_no_coincide')
        ->and(codigoAlLeer('respaldo', Estados::archivo(Estados::prueba()), 'hefesto-cotizaciones'))->toBe('formato_no_coincide');
});

it('lee taller v2, cuyo estado no trae formato, y separa las listas de textos', function () {
    $estado = ['customers' => [['id' => 'c1', 'name' => 'Cliente Uno']], 'technicians' => ['Técnico Uno', 'Técnico Dos'], 'orders' => []];
    $leido = Fuentes::para('taller-v2')->leer(Estados::archivo(['format' => 'hefesto-taller', 'version' => 2, 'state' => $estado]));

    expect($leido->formato)->toBe('hefesto-taller')
        ->and($leido->version)->toBe(2)
        ->and(array_keys($leido->colecciones))->toBe(['customers', 'orders'])
        ->and($leido->listas)->toBe(['technicians' => ['Técnico Uno', 'Técnico Dos']]);
});

it('rechaza un taller que no es versión 2', function () {
    $ruta = Estados::archivo(['format' => 'hefesto-taller', 'version' => 1, 'state' => ['customers' => []]]);
    expect(codigoAlLeer('taller-v2', $ruta))->toBe('version_no_soportada');
});

it('lee el respaldo del POS y el payload suelto de pos_stores', function () {
    $estado = ['products' => [['id' => 'hefesto_product_1', 'price' => 1590]], 'sales' => [], 'sessions' => [], 'customers' => [], 'processed' => ['r1']];
    $a = Fuentes::para('pos')->leer(Estados::archivo(['format' => 'hefesto-pos', 'version' => 2, 'state' => $estado]));
    $b = Fuentes::para('pos')->leer(Estados::archivo($estado));

    expect($a->formato)->toBe('hefesto-pos')
        ->and($a->version)->toBe(2)
        ->and($a->colecciones)->toBe($b->colecciones)
        ->and($a->listas)->toBe(['processed' => ['r1']]);
});

it('lee una fila de Supabase y descarta el identificador del negocio', function () {
    $fila = ['workshop_id' => 'negocio-demo', 'state' => Estados::prueba(), 'revision' => 7, 'updated_at' => '2026-12-01T12:00:00Z'];
    $leido = Fuentes::para('supabase')->leer(Estados::archivo($fila));

    expect($leido->origen)->toBe('supabase')
        ->and($leido->formato)->toBe('hefesto-prueba')
        ->and(json_encode($leido))->not->toContain('negocio-demo');
});

it('falla cerrado ante archivos hostiles', function () {
    $noJson = tempnam(sys_get_temp_dir(), 'imp-');
    file_put_contents($noJson, '{"format": ');
    $lista = Estados::archivo([1, 2, 3]);
    $mezcla = Estados::prueba();
    $mezcla['customers'][] = 'texto suelto';
    $enlace = sys_get_temp_dir().'/imp-enlace-'.bin2hex(random_bytes(4));
    symlink(Estados::archivo(Estados::prueba()), $enlace);
    config(['importador.max_bytes' => 10]);
    $grande = codigoAlLeer('respaldo', Estados::archivo(Estados::prueba()));
    config(['importador.max_bytes' => 67108864]);

    expect(codigoAlLeer('respaldo', $noJson))->toBe('json_invalido')
        ->and(codigoAlLeer('respaldo', $lista))->toBe('json_invalido')
        ->and(codigoAlLeer('respaldo', Estados::archivo($mezcla)))->toBe('json_invalido')
        ->and(codigoAlLeer('respaldo', $enlace))->toBe('archivo_ilegible')
        ->and(codigoAlLeer('respaldo', '/no/existe.json'))->toBe('archivo_ilegible')
        ->and($grande)->toBe('archivo_demasiado_grande')
        ->and(codigoAlLeer('supabase', Estados::archivo(['revision' => 1])))->toBe('estado_ausente');
});

it('no filtra contenido del archivo ni la ruta en el mensaje del error', function () {
    $ruta = Estados::archivo(['format' => 'hefesto-otro', 'state' => Estados::prueba()]);
    try {
        Fuentes::para('respaldo')->leer($ruta);
        $mensaje = '';
    } catch (EstadoInvalido $e) {
        $mensaje = $e->getMessage();
    }
    expect($mensaje)->toBe('formato_no_coincide');
});

it('rechaza una fuente desconocida', function () {
    Fuentes::para('ftp');
})->throws(InvalidArgumentException::class);
```

**Verificación**
- Rojo y verde: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Importador/FuentesTest.php` → verde: `Tests: 10 passed`.
- `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors` (por `~/bin/carga-segura`).

## Tarea 3 — Registro de mapeadores, orden topológico, ensayo e informe

**Archivos**: `src/Contratos/{Registro,Rechazo,Referencia,Escrito,Contexto,Mapeador,ReferenciaAmbigua,ReferenciaInexistente}.php`,
`src/{Importador,Opciones,Ordenador,ContextoDeCorrida,Huella}.php`, `src/Informe/Informe.php`,
`tests/Generador/Modulos/Importador/Fixtures/{MapeadorDeClientes,MapeadorDePagos,MapeadorSuelto}.php`,
`tests/Generador/Modulos/Importador/fixtures/migrations/0001_create_imp_pruebas_tables.php`,
`tests/Generador/Modulos/Importador/EnsayoTest.php`.

**Reglas exactas**
- **Selección de mapeador** por colección: primero el de `formato()` exacto, si no el de `'*'`.
  Una colección **con registros** y sin mapeador → error `sin_mapeador` (el informe queda `rechazada`). Una colección
  vacía sin mapeador se ignora y no aparece en `conteos`.
- **Orden** (`Ordenador::ordenar(array<string,list<string>> $dependencias): list<string>`): topológico (Kahn), y
  entre nodos sin dependencia pendiente, **alfabético** (determinista). Un ciclo → `\DomainException('dependencia_ciclica')`
  antes de validar nada. `dependeDe()` que nombra una colección sin mapeador o ausente del archivo: si la colección
  no está en el archivo se ignora; si está y no tiene mapeador → `dependencia_sin_mapeador`.
- **Identidad**: cada registro debe traer `id` texto no vacío de ≤ 191 caracteres. Falta → `id_ausente`; es número u
  otro tipo → `id_no_texto`; repetido dentro de la colección → `id_duplicado` (en el segundo). `campo` = `'id'`.
- **Huella** (`Huella::de(array $datos): string`): sha256 del JSON con claves ordenadas recursivamente
  (`JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR`); las listas conservan su orden.
- **Clasificación** por registro válido: sin fila en `imp_origenes` → `crear`; misma huella → `sin_cambio`; otra →
  `actualizar`. Con algún `Rechazo` → `rechazados` y un error por rechazo.
- **Nombre normalizado** (`idPorNombre`): `mb_strtolower(trim(preg_replace('/\s+/u', ' ', $valor)))` sobre el campo
  indicado de los registros de esa colección **del archivo**. 0 coincidencias → `ReferenciaInexistente`; 2 o más →
  `ReferenciaAmbigua`. Si el mapeador deja escapar esas excepciones desde `validar()`, el arnés las convierte en
  errores `referencia_inexistente` / `referencia_ambigua` del registro.
- **Dinero**: `dinero_antes` = Σ `dinero($r)` de **todos** los registros con id válido de la colección (con
  `Dinero::clp()->sumar()` de `comun` no sirve para negativos: se suma con enteros y `\OverflowException` si
  `PHP_INT_MAX` se supera). En ensayo `dinero_despues` = Σ de los no rechazados.
- **`estado`** del informe: `rechazada` si hay cualquier error; si no, `ok`.
- **`ensayar` no escribe nada**: ni `imp_corridas`, ni `imp_origenes`, ni llama a `escribir()`.
- `Contexto::resolver()` y `previo()` en ensayo: `resolver` lanza `\LogicException` (solo vale en `escribir`);
  `previo` devuelve la referencia de `imp_origenes` si existe.
- `Informe::aJson()` es determinista: dos ensayos del mismo archivo dan **bytes idénticos**.

**Fixtures de prueba** (el constructor los escribe con este comportamiento exacto):
- Migración de prueba: `imp_pruebas_clientes(ulid id, string tenant_id 64, string nombre, string rut nullable, string correo nullable, timestamps)`
  y `imp_pruebas_pagos(ulid id, string tenant_id 64, ulid cliente_id, bigInteger monto, timestamps)`.
- `MapeadorDeClientes`: `formato()='hefesto-prueba'`, `coleccion()='customers'`, `dependeDe()=[]`,
  `camposPersonales()=['name'=>'nombre','rut'=>'rut','email'=>'correo','phone'=>'telefono']`, `dinero()=0`.
  `validar()`: si `name` falta o está vacío → `[new Rechazo('nombre_ausente', 'name')]`; si `rut` es `'invalido'` y
  `$c->opcion('rut-invalido') !== 'prospecto'` → `[new Rechazo('rut_invalido', 'rut')]`.
  `escribir()`: `DB::table('imp_pruebas_clientes')` — si `$c->previo($r)` existe actualiza esa fila, si no inserta con
  ULID nuevo y `tenant_id` del resolutor; `rut` queda null si era `'invalido'`. Devuelve `new Escrito('imp_pruebas_clientes', $id)`.
- `MapeadorDePagos`: `coleccion()='payments'`, `dependeDe()=['customers']`, `camposPersonales()=[]`,
  `dinero()= (int) $r->datos['amount']`. `validar()`: `amount` no entero → `Rechazo('monto_no_entero','amount')`;
  si trae `customerId` y `!$c->existe('customers', $id)` → `Rechazo('referencia_inexistente','customerId')`;
  si trae `customerName` llama a `$c->idPorNombre('customers', 'name', $nombre)` **sin capturar**.
  `escribir()`: resuelve el cliente con `$c->resolver('customers', $id)`, inserta o actualiza y devuelve
  `new Escrito('imp_pruebas_pagos', $id, $monto + (self::$desvio))`, donde `public static int $desvio = 0` permite a
  un test descuadrar el dinero. También `public static bool $fallar = false`: si es true, `escribir()` lanza
  `\RuntimeException('correo uno@demo.invalid')` (para probar que el mensaje no se filtra).
- `MapeadorSuelto`: constructor `(string $coleccion, array $dependeDe)`, `formato()='*'`, valida `[]`, `dinero()=0`,
  `escribir()` lanza `\LogicException`.

**Test (escribirlo primero) — `EnsayoTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Importador\Fuente\EstadoLeido;
use Hefesto\Modulos\Importador\Fuente\Fuentes;
use Hefesto\Modulos\Importador\Importador;
use Hefesto\Modulos\Importador\Opciones;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Importador\Arranque;
use Tests\Generador\Modulos\Importador\Fixtures\Estados;
use Tests\Generador\Modulos\Importador\Fixtures\MapeadorDeClientes;
use Tests\Generador\Modulos\Importador\Fixtures\MapeadorDePagos;
use Tests\Generador\Modulos\Importador\Fixtures\MapeadorSuelto;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('tenant-a');
    MapeadorDePagos::$desvio = 0;
    MapeadorDePagos::$fallar = false;
});

function importadorDePrueba(): Importador
{
    $importador = new Importador;
    $importador->registrar(new MapeadorDePagos);
    $importador->registrar(new MapeadorDeClientes);

    return $importador;
}

/** @param array<string,mixed> $estado */
function leido(array $estado): EstadoLeido
{
    return Fuentes::para('respaldo')->leer(Estados::archivo($estado));
}

it('ensaya sin escribir nada y cuenta por colección', function () {
    $informe = importadorDePrueba()->ensayar(leido(Estados::prueba()), new Opciones);

    expect($informe->modo)->toBe('ensayo')
        ->and($informe->estado)->toBe('ok')
        ->and($informe->orden)->toBe(['customers', 'payments'])
        ->and($informe->conteos['customers'])->toBe(['leidos' => 2, 'crear' => 2, 'actualizar' => 0, 'sin_cambio' => 0, 'rechazados' => 0, 'dinero_antes' => 0, 'dinero_despues' => 0])
        ->and($informe->conteos['payments'])->toBe(['leidos' => 3, 'crear' => 3, 'actualizar' => 0, 'sin_cambio' => 0, 'rechazados' => 0, 'dinero_antes' => 4090, 'dinero_despues' => 4090])
        ->and($informe->conteos)->not->toHaveKey('audit')
        ->and($informe->errores)->toBe([])
        ->and($informe->corridaId)->toBeNull()
        ->and(DB::table('imp_corridas')->count())->toBe(0)
        ->and(DB::table('imp_origenes')->count())->toBe(0)
        ->and(DB::table('imp_pruebas_clientes')->count())->toBe(0);
});

it('ordena por dependencias y, sin dependencias, alfabéticamente', function () {
    $importador = new Importador;
    $importador->registrar(new MapeadorSuelto('zeta', []));
    $importador->registrar(new MapeadorSuelto('alfa', ['zeta']));
    $importador->registrar(new MapeadorSuelto('beta', []));
    $estado = ['format' => 'hefesto-prueba', 'schemaVersion' => 1, 'alfa' => [['id' => 'a']], 'beta' => [['id' => 'b']], 'zeta' => [['id' => 'z']]];

    expect($importador->ensayar(leido($estado), new Opciones)->orden)->toBe(['beta', 'zeta', 'alfa']);
});

it('rechaza un ciclo de dependencias antes de validar', function () {
    $importador = new Importador;
    $importador->registrar(new MapeadorSuelto('alfa', ['beta']));
    $importador->registrar(new MapeadorSuelto('beta', ['alfa']));
    $estado = ['format' => 'hefesto-prueba', 'schemaVersion' => 1, 'alfa' => [['id' => 'a']], 'beta' => [['id' => 'b']]];

    $importador->ensayar(leido($estado), new Opciones);
})->throws(DomainException::class, 'dependencia_ciclica');

it('no admite dos mapeadores para el mismo formato y colección', function () {
    $importador = importadorDePrueba();
    $importador->registrar(new MapeadorDeClientes);
})->throws(LogicException::class);

it('prefiere el mapeador del formato exacto sobre el comodín', function () {
    $importador = importadorDePrueba();
    $importador->registrar(new MapeadorSuelto('customers', []));
    $estado = Estados::prueba();
    $estado['customers'][0]['name'] = '';

    $informe = $importador->ensayar(leido($estado), new Opciones);
    expect($informe->conteos['customers']['rechazados'])->toBe(1);
});

it('marca colecciones con datos y sin mapeador', function () {
    $estado = Estados::prueba();
    $estado['audit'] = [['id' => 'a1', 'actor' => 'uno@demo.invalid', 'action' => 'x']];
    $informe = importadorDePrueba()->ensayar(leido($estado), new Opciones);

    expect($informe->estado)->toBe('rechazada')
        ->and($informe->errores)->toContain(['coleccion' => 'audit', 'indice' => null, 'id_externo' => null, 'codigo' => 'sin_mapeador', 'campo' => null]);
});

it('valida la identidad de cada registro', function () {
    $estado = Estados::prueba();
    $estado['customers'] = [
        ['id' => 'c1', 'name' => 'Cliente Uno'],
        ['id' => 'c1', 'name' => 'Cliente Repetido'],
        ['name' => 'Sin Id'],
        ['id' => 77, 'name' => 'Id Numérico'],
    ];
    $estado['payments'] = [];
    $informe = importadorDePrueba()->ensayar(leido($estado), new Opciones);
    $codigos = array_column($informe->errores, 'codigo');

    expect($informe->estado)->toBe('rechazada')
        ->and($codigos)->toBe(['id_duplicado', 'id_ausente', 'id_no_texto'])
        ->and($informe->conteos['customers']['rechazados'])->toBe(3)
        ->and($informe->errores[0])->toBe(['coleccion' => 'customers', 'indice' => 1, 'id_externo' => 'c1', 'codigo' => 'id_duplicado', 'campo' => 'id']);
});

it('rechaza una referencia por nombre ambigua o inexistente', function () {
    $estado = Estados::prueba();
    $estado['customers'][1]['name'] = '  cliente   UNO ';
    $estado['payments'] = [
        ['id' => 'p1', 'customerName' => 'Cliente Uno', 'amount' => 100],
        ['id' => 'p2', 'customerName' => 'Nadie', 'amount' => 100],
        ['id' => 'p3', 'customerId' => 'c9', 'amount' => 100],
    ];
    $informe = importadorDePrueba()->ensayar(leido($estado), new Opciones);

    expect($informe->estado)->toBe('rechazada')
        ->and(array_column($informe->errores, 'codigo'))->toBe(['referencia_ambigua', 'referencia_inexistente', 'referencia_inexistente'])
        ->and($informe->conteos['payments']['dinero_antes'])->toBe(300)
        ->and($informe->conteos['payments']['dinero_despues'])->toBe(0);
});

it('pasa la opción de RUT inválido a los mapeadores sin validarlo el arnés', function () {
    $estado = Estados::prueba();
    $estado['customers'][0]['rut'] = 'invalido';
    $importador = importadorDePrueba();

    expect($importador->ensayar(leido($estado), new Opciones)->conteos['customers']['rechazados'])->toBe(1)
        ->and($importador->ensayar(leido($estado), new Opciones(rutInvalido: 'prospecto'))->conteos['customers']['rechazados'])->toBe(0);
});

it('el informe es determinista y no contiene datos personales', function () {
    $estado = Estados::prueba();
    $estado['customers'][0]['name'] = '';
    $importador = importadorDePrueba();
    $a = $importador->ensayar(leido($estado), new Opciones)->aJson();
    $b = $importador->ensayar(leido($estado), new Opciones)->aJson();

    expect($a)->toBe($b)
        ->and($a)->not->toContain('demo.invalid')
        ->and($a)->not->toContain('11.111.111-1')
        ->and($a)->not->toContain('Cliente')
        ->and($a)->not->toContain('+569')
        ->and($a)->not->toContain(sys_get_temp_dir())
        ->and(array_keys(json_decode($a, true)))->toBe(['archivo_sha256', 'conteos', 'corrida_id', 'errores', 'estado', 'formato', 'modo', 'orden']);
});
```

**Verificación**
- `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Importador/EnsayoTest.php` → rojo antes; verde: `Tests: 10 passed`.
- `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.

## Tarea 4 — Ejecución: escritura idempotente, cuadratura, aprobación y seudónimos

**Archivos**: `src/Aprobacion/{VerificadorDeAprobacion,AprobacionDeArchivo,AprobacionVerificada,AprobacionInvalida,AprobacionRequerida}.php`,
`src/Seudonimos/Seudonimizador.php`, cambios en `src/Importador.php` y `src/ContextoDeCorrida.php`,
`tests/Generador/Modulos/Importador/{EjecucionTest,AprobacionTest,SeudonimosTest}.php`.

**Reglas exactas**
- `ejecutar()` primero hace **la misma validación que `ensayar()`**. Si el resultado es `rechazada`, devuelve ese
  informe con `modo` real, **sin escribir nada** (ni `imp_corridas`).
- Si `$a === null` y `!$o->seudonimizar` → `AprobacionRequerida` (`\DomainException`) **antes** de validar.
- Si valida: crea `imp_corridas` (`modo` = `seudonimizada` si `$o->seudonimizar`, si no `ejecucion`; guarda
  `aprobacion_sha256` y `documento_sha256` de `$a` cuando existe) y recorre las colecciones en orden. **Una
  `DB::transaction` por colección.** Dentro: por registro `crear`/`actualizar` llama a `escribir()` y hace
  `updateOrCreate` de `imp_origenes` (identidad → `modelo_tipo`, `modelo_id`, `huella_sha256`, `corrida_id`); los
  `sin_cambio` no se tocan (ni su `updated_at`).
- **Cuadratura**: `dinero_despues` = Σ `Escrito::$dinero` (creados y actualizados) + Σ `dinero($r)` de los
  `sin_cambio`. Si difiere de `dinero_antes` → se **revierte esa colección**, error `dinero_no_cuadra` (con
  `indice` e `id_externo` null), `estado = fallida`, y **no se escriben las colecciones siguientes**. Las ya
  confirmadas quedan (la corrida es reanudable: reejecutar las deja `sin_cambio`).
- Una excepción en `escribir()` → se revierte la colección, error `fallo_al_escribir` del registro (el mensaje de la
  excepción **no** se copia), `estado = fallida`, se detiene.
- Al terminar actualiza `imp_corridas` (`estado`, `conteos`, `errores`, `fin`) fuera de las transacciones de
  colección, y devuelve el informe con `corridaId`. En modo ejecución las claves de conteo son las mismas
  (`crear` = creados, `actualizar` = actualizados).
- `Contexto::resolver($coleccion, $id)`: lee `imp_origenes` del tenant y formato actuales.
- **Seudónimos** (`Seudonimizador`, constructor `(#[\SensitiveParameter] string $clave)`; clave vacía o de menos de
  32 bytes → `\LogicException('importador.seudonimo.clave')` al pedir `--seudonimizar`). Con `$o->seudonimizar`, el
  arnés reemplaza los campos de `camposPersonales()` **antes** de `validar`, de la huella y de `escribir`.
  `h = hash_hmac('sha256', $tipo."\0".$valor, $clave)`. Por tipo:
  - `nombre` → `'Persona '.substr($h, 0, 8)`
  - `correo` → `substr($h, 0, 16).'@demo.invalid'`
  - `telefono` → `'+569'.str_pad((string) (hexdec(substr($h, 0, 12)) % 100000000), 8, '0', STR_PAD_LEFT)`
  - `rut` → cuerpo `10000000 + (hexdec(substr($h, 0, 12)) % 80000000)` + `-` + dígito verificador módulo 11
    calculado (formato sin puntos: `NNNNNNNN-D`); debe pasar `\Hefesto\Chile\Rut::validateStrict`
  - `texto` → `'[seudonimizado]'`
  - valor null, ausente o no texto: se deja como está. Rutas con `*` recorren listas (`history.*.actor`).
  - Mismo valor y misma clave → mismo seudónimo (determinista); tipos distintos no se cruzan.
- **Aprobación** (`AprobacionDeArchivo implements VerificadorDeAprobacion`):
  `verificar(string $ruta, string $tenant, \DateTimeImmutable $ahora): AprobacionVerificada{string $archivoSha256, string $documentoSha256}`;
  cualquier falla → `AprobacionInvalida` (`\DomainException`) con `->motivos: list<string>` (códigos, nunca valores).
  Reglas (calcadas de `AprobacionDelCliente.php` de graduar):
  - archivo regular, no enlace, ≤ 16384 bytes, JSON objeto → si no `aprobacion_ilegible`;
  - **exactamente** las claves `version, cliente, aprobado_por, fecha, finalidad, documento_sha256` → `claves_inesperadas`;
  - `version === 1` → `version_no_soportada`;
  - `cliente === config('importador.cliente')` y este no vacío → `cliente_no_coincide`. (El `$tenant` se recibe para
    la futura implementación `hefesto.aceptacion/v1`; v1 compara contra la config.)
  - `aprobado_por` es objeto con la única clave `rol` (texto no vacío ≤ 64) → `aprobado_por_invalido`;
  - `fecha` RFC 3339 con zona, no futura y con ≤ 30 días de antigüedad → `fecha_invalida` / `aprobacion_vencida`;
  - `finalidad` texto de 1 a 500 caracteres sin correo (`/[^\s@]+@[^\s@]+\.[^\s@]+/`) ni RUT
    (`/\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b/`) → `finalidad_invalida`;
  - `documento_sha256` 64 hex minúsculas y distinto de
    `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` → `documento_sha256_invalido`.

**Test (escribirlo primero) — `EjecucionTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Importador\Aprobacion\AprobacionRequerida;
use Hefesto\Modulos\Importador\Aprobacion\AprobacionVerificada;
use Hefesto\Modulos\Importador\Opciones;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Importador\Arranque;
use Tests\Generador\Modulos\Importador\Fixtures\Estados;
use Tests\Generador\Modulos\Importador\Fixtures\MapeadorDePagos;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('tenant-a');
    MapeadorDePagos::$desvio = 0;
    MapeadorDePagos::$fallar = false;
});

function aprobada(): AprobacionVerificada
{
    return new AprobacionVerificada(str_repeat('c', 64), str_repeat('d', 64));
}

it('exige aprobación para ejecutar con datos reales', function () {
    importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, null);
})->throws(AprobacionRequerida::class);

it('importa, deja rastro de la aprobación y la segunda corrida no crea nada', function () {
    $importador = importadorDePrueba();
    $primera = $importador->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());

    expect($primera->modo)->toBe('ejecucion')
        ->and($primera->estado)->toBe('ok')
        ->and($primera->conteos['customers']['crear'])->toBe(2)
        ->and($primera->conteos['payments'])->toBe(['leidos' => 3, 'crear' => 3, 'actualizar' => 0, 'sin_cambio' => 0, 'rechazados' => 0, 'dinero_antes' => 4090, 'dinero_despues' => 4090])
        ->and(DB::table('imp_pruebas_clientes')->count())->toBe(2)
        ->and((int) DB::table('imp_pruebas_pagos')->sum('monto'))->toBe(4090)
        ->and(DB::table('imp_origenes')->count())->toBe(5);

    $corrida = DB::table('imp_corridas')->where('id', $primera->corridaId)->first();
    expect($corrida->aprobacion_sha256)->toBe(str_repeat('c', 64))
        ->and($corrida->documento_sha256)->toBe(str_repeat('d', 64))
        ->and($corrida->estado)->toBe('ok')
        ->and($corrida->fin)->not->toBeNull();

    $segunda = $importador->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());
    expect($segunda->conteos['customers'])->toMatchArray(['crear' => 0, 'actualizar' => 0, 'sin_cambio' => 2])
        ->and($segunda->conteos['payments'])->toMatchArray(['crear' => 0, 'actualizar' => 0, 'sin_cambio' => 3, 'dinero_antes' => 4090, 'dinero_despues' => 4090])
        ->and(DB::table('imp_pruebas_clientes')->count())->toBe(2)
        ->and(DB::table('imp_pruebas_pagos')->count())->toBe(3)
        ->and(DB::table('imp_origenes')->count())->toBe(5);
});

it('actualiza solo el registro cuya huella cambió', function () {
    $importador = importadorDePrueba();
    $importador->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());
    $estado = Estados::prueba();
    $estado['payments'][0]['amount'] = 3500;

    $informe = $importador->ejecutar(leido($estado), new Opciones, aprobada());
    expect($informe->conteos['payments'])->toMatchArray(['crear' => 0, 'actualizar' => 1, 'sin_cambio' => 2, 'dinero_antes' => 4590, 'dinero_despues' => 4590])
        ->and(DB::table('imp_pruebas_pagos')->count())->toBe(3)
        ->and((int) DB::table('imp_pruebas_pagos')->sum('monto'))->toBe(4590);
});

it('no escribe nada si la validación rechaza un solo registro', function () {
    $estado = Estados::prueba();
    $estado['payments'][2]['customerId'] = 'c9';
    $informe = importadorDePrueba()->ejecutar(leido($estado), new Opciones, aprobada());

    expect($informe->estado)->toBe('rechazada')
        ->and($informe->corridaId)->toBeNull()
        ->and(DB::table('imp_corridas')->count())->toBe(0)
        ->and(DB::table('imp_origenes')->count())->toBe(0)
        ->and(DB::table('imp_pruebas_clientes')->count())->toBe(0);
});

it('revierte la colección cuyo dinero no cuadra al peso y se detiene', function () {
    MapeadorDePagos::$desvio = 1;
    $informe = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());

    expect($informe->estado)->toBe('fallida')
        ->and(array_column($informe->errores, 'codigo'))->toBe(['dinero_no_cuadra'])
        ->and(DB::table('imp_pruebas_clientes')->count())->toBe(2)   // colección anterior, ya confirmada
        ->and(DB::table('imp_pruebas_pagos')->count())->toBe(0)
        ->and(DB::table('imp_origenes')->where('coleccion', 'payments')->count())->toBe(0)
        ->and(DB::table('imp_corridas')->where('id', $informe->corridaId)->value('estado'))->toBe('fallida');

    MapeadorDePagos::$desvio = 0;
    $reanudada = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());
    expect($reanudada->estado)->toBe('ok')
        ->and($reanudada->conteos['customers'])->toMatchArray(['crear' => 0, 'sin_cambio' => 2])
        ->and($reanudada->conteos['payments'])->toMatchArray(['crear' => 3]);
});

it('una excepción al escribir revierte la colección y no filtra su mensaje', function () {
    MapeadorDePagos::$fallar = true;
    $informe = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());
    $guardado = (string) DB::table('imp_corridas')->where('id', $informe->corridaId)->value('errores');

    expect($informe->estado)->toBe('fallida')
        ->and($informe->errores[0])->toBe(['coleccion' => 'payments', 'indice' => 0, 'id_externo' => 'p1', 'codigo' => 'fallo_al_escribir', 'campo' => null])
        ->and($informe->aJson())->not->toContain('demo.invalid')
        ->and($guardado)->not->toContain('demo.invalid')
        ->and(DB::table('imp_pruebas_pagos')->count())->toBe(0);
});

it('la identidad es por tenant: otro tenant importa el mismo archivo desde cero', function () {
    importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());
    Arranque::conTenant('tenant-b');
    $informe = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());

    expect($informe->conteos['customers']['crear'])->toBe(2)
        ->and(DB::table('imp_origenes')->count())->toBe(10);
});

it('la bitácora de corridas no guarda datos personales', function () {
    $informe = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones, aprobada());
    $fila = json_encode(DB::table('imp_corridas')->where('id', $informe->corridaId)->first(), JSON_THROW_ON_ERROR);
    $origenes = json_encode(DB::table('imp_origenes')->get(), JSON_THROW_ON_ERROR);

    foreach (['demo.invalid', '11.111.111-1', 'Cliente', '+569'] as $pii) {
        expect($fila)->not->toContain($pii)->and($origenes)->not->toContain($pii);
    }
});
```

**Test — `SeudonimosTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Chile\Rut;
use Hefesto\Modulos\Importador\Opciones;
use Hefesto\Modulos\Importador\Seudonimos\Seudonimizador;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Importador\Arranque;
use Tests\Generador\Modulos\Importador\Fixtures\Estados;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('tenant-a');
    config(['importador.seudonimo.clave' => str_repeat('k', 32)]);
});

it('genera seudónimos deterministas, con formato válido y sin cruzar tipos', function () {
    $s = new Seudonimizador(str_repeat('k', 32));
    $otra = new Seudonimizador(str_repeat('z', 32));

    expect($s->de('rut', '11.111.111-1'))->toBe($s->de('rut', '11.111.111-1'))
        ->and($s->de('rut', '11.111.111-1'))->not->toBe($otra->de('rut', '11.111.111-1'))
        ->and($s->de('rut', '11.111.111-1'))->toMatch('/\A\d{8}-[\dK]\z/')
        ->and(Rut::validateStrict($s->de('rut', '11.111.111-1')))->toBeTrue()
        ->and($s->de('correo', 'uno@demo.invalid'))->toMatch('/\A[0-9a-f]{16}@demo\.invalid\z/')
        ->and($s->de('telefono', '+56911111111'))->toMatch('/\A\+569\d{8}\z/')
        ->and($s->de('nombre', 'Cliente Uno'))->toMatch('/\APersona [0-9a-f]{8}\z/')
        ->and($s->de('texto', 'nota libre'))->toBe('[seudonimizado]')
        ->and($s->de('nombre', 'x'))->not->toBe('Persona '.substr($s->de('correo', 'x'), 0, 8));
});

it('rechaza una clave corta', function () {
    new Seudonimizador('corta');
})->throws(LogicException::class);

it('importa sin aprobación solo con seudónimos, y nada real llega a las tablas', function () {
    $informe = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones(seudonimizar: true), null);
    $filas = json_encode(DB::table('imp_pruebas_clientes')->get(), JSON_THROW_ON_ERROR);

    expect($informe->modo)->toBe('seudonimizada')
        ->and($informe->estado)->toBe('ok')
        ->and(DB::table('imp_corridas')->where('id', $informe->corridaId)->value('aprobacion_sha256'))->toBeNull()
        ->and($filas)->not->toContain('Cliente Uno')
        ->and($filas)->not->toContain('uno@demo.invalid')
        ->and($filas)->not->toContain('11.111.111-1')
        ->and($filas)->toContain('Persona ');

    $segunda = importadorDePrueba()->ejecutar(leido(Estados::prueba()), new Opciones(seudonimizar: true), null);
    expect($segunda->conteos['customers'])->toMatchArray(['crear' => 0, 'sin_cambio' => 2]);
});

it('seudonimiza rutas anidadas y listas', function () {
    $s = new Seudonimizador(str_repeat('k', 32));
    $dato = ['customerSnapshot' => ['name' => 'Cliente Uno'], 'history' => [['actor' => 'uno@demo.invalid', 'text' => 'ok'], ['text' => 'sin actor']], 'total' => 10];
    $salida = $s->aplicar($dato, ['customerSnapshot.name' => 'nombre', 'history.*.actor' => 'correo', 'no.existe' => 'texto']);

    expect($salida['customerSnapshot']['name'])->toStartWith('Persona ')
        ->and($salida['history'][0]['actor'])->toEndWith('@demo.invalid')
        ->and($salida['history'][0]['actor'])->not->toBe('uno@demo.invalid')
        ->and($salida['history'][1])->toBe(['text' => 'sin actor'])
        ->and($salida['total'])->toBe(10);
});
```

**Test — `AprobacionTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Importador\Aprobacion\AprobacionDeArchivo;
use Hefesto\Modulos\Importador\Aprobacion\AprobacionInvalida;
use Tests\Generador\Modulos\Importador\Arranque;
use Tests\Generador\Modulos\Importador\Fixtures\Estados;

beforeEach(function () {
    Arranque::preparar();
    config(['importador.cliente' => 'negocio-demo']);
});

/** @return array<string,mixed> */
function aprobacionValida(): array
{
    return [
        'version' => 1, 'cliente' => 'negocio-demo', 'aprobado_por' => ['rol' => 'dueno'],
        'fecha' => '2026-11-20T10:00:00-03:00', 'finalidad' => 'Migrar el estado del MVP al sistema nuevo',
        'documento_sha256' => str_repeat('d', 64),
    ];
}

/** @param array<string,mixed> $doc  @return list<string> */
function motivos(array $doc): array
{
    try {
        (new AprobacionDeArchivo)->verificar(Estados::archivo($doc), 'tenant-a', new DateTimeImmutable('2026-12-01T12:00:00-03:00'));
    } catch (AprobacionInvalida $e) {
        return $e->motivos;
    }

    return [];
}

it('acepta una aprobación vigente y devuelve sus dos huellas', function () {
    $ruta = Estados::archivo(aprobacionValida());
    $ok = (new AprobacionDeArchivo)->verificar($ruta, 'tenant-a', new DateTimeImmutable('2026-12-01T12:00:00-03:00'));

    expect($ok->archivoSha256)->toBe(hash_file('sha256', $ruta))
        ->and($ok->documentoSha256)->toBe(str_repeat('d', 64));
});

it('rechaza cada desviación con su código', function (array $cambio, string $codigo) {
    expect(motivos(array_merge(aprobacionValida(), $cambio)))->toContain($codigo);
})->with([
    'otro cliente' => [['cliente' => 'otro-negocio'], 'cliente_no_coincide'],
    'versión' => [['version' => 2], 'version_no_soportada'],
    'vencida' => [['fecha' => '2026-10-31T10:00:00-03:00'], 'aprobacion_vencida'],
    'futura' => [['fecha' => '2026-12-02T10:00:00-03:00'], 'fecha_invalida'],
    'fecha sin zona' => [['fecha' => '2026-11-20 10:00'], 'fecha_invalida'],
    'correo en finalidad' => [['finalidad' => 'pedido por uno@demo.invalid'], 'finalidad_invalida'],
    'rut en finalidad' => [['finalidad' => 'cliente 11.111.111-1'], 'finalidad_invalida'],
    'finalidad vacía' => [['finalidad' => ''], 'finalidad_invalida'],
    'nombre en aprobado_por' => [['aprobado_por' => ['rol' => 'dueno', 'nombre' => 'Cliente Uno']], 'aprobado_por_invalido'],
    'sha en mayúsculas' => [['documento_sha256' => str_repeat('D', 64)], 'documento_sha256_invalido'],
    'sha de archivo vacío' => [['documento_sha256' => 'e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855'], 'documento_sha256_invalido'],
    'clave de más' => [['correo' => 'uno@demo.invalid'], 'claves_inesperadas'],
]);

it('rechaza claves faltantes, cliente sin configurar y archivos hostiles', function () {
    $sinFecha = aprobacionValida();
    unset($sinFecha['fecha']);
    expect(motivos($sinFecha))->toContain('claves_inesperadas');

    config(['importador.cliente' => null]);
    expect(motivos(aprobacionValida()))->toContain('cliente_no_coincide');
    config(['importador.cliente' => 'negocio-demo']);

    $grande = aprobacionValida();
    $grande['finalidad'] = str_repeat('a', 20000);
    expect(motivos($grande))->toBe(['aprobacion_ilegible']);

    $verificador = new AprobacionDeArchivo;
    expect(fn () => $verificador->verificar('/no/existe.json', 'tenant-a', new DateTimeImmutable))->toThrow(AprobacionInvalida::class);
});

it('los motivos no repiten valores de la aprobación', function () {
    $doc = array_merge(aprobacionValida(), ['finalidad' => 'pedido por uno@demo.invalid', 'cliente' => 'otro-negocio']);
    expect(implode(' ', motivos($doc)))->not->toContain('demo.invalid')->not->toContain('otro-negocio');
});
```

**Verificación**
- `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Importador/EjecucionTest.php tests/Generador/Modulos/Importador/SeudonimosTest.php tests/Generador/Modulos/Importador/AprobacionTest.php`
  → rojo antes; verde: `Tests: 27 passed` (8 + 4 + 15).
- `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.

## Tarea 5 — Comando `importar:estado`, README y portabilidad

**Archivos**: `src/Consola/ImportarEstado.php`, `presets/modulos/importador/README.md`,
`tests/Generador/Modulos/Importador/{ComandoTest,PortabilidadTest}.php`.

**Contrato del comando**
`importar:estado {archivo} {--fuente=respaldo} {--formato=} {--ejecutar} {--aprobacion=} {--seudonimizar} {--rut-invalido=rechazar} {--json}`
- Sin `--ejecutar`: ensayo. Con `--ejecutar`: exige `--aprobacion=<ruta>` **o** `--seudonimizar`; las dos a la vez
  es error de uso (una corrida aprobada no se seudonimiza). `--aprobacion` o `--seudonimizar` sin `--ejecutar`
  también es error de uso.
- `--rut-invalido` ∈ `rechazar|prospecto`; `--fuente` ∈ `respaldo|taller-v2|pos|supabase`.
- Salida: con `--json`, **solo** `Informe::aJson()` en stdout; sin él, una tabla por colección (las 7 columnas de
  conteo) y la lista de errores como `colección[índice] id_externo código campo`. Nunca imprime valores del archivo,
  ni la ruta absoluta.
- Códigos de salida: `0` informe `ok`; `1` informe `rechazada` o `fallida`, `EstadoInvalido` (imprime el código) o
  `AprobacionInvalida` (imprime los motivos); `2` error de uso.
- Sin tenant resuelto: sale `1` con el texto `tenant_no_resuelto`.

**README** (secciones obligatorias): qué es y qué no es (no importa código: eso es `scaffold import`) · instalación
manual (copiar migraciones, registrar el provider, requiere `comun`) · variables `IMPORTADOR_CLIENTE` e
`IMPORTADOR_SEUDONIMO_KEY` (van en `.env`, nunca en el repo; cómo generar la clave: `openssl rand -hex 32`) · cómo
escribir un `Mapeador` (con el ejemplo de `customers`) · flujo «ensayo → informe → aprobación → ejecución» · forma
de `aprobacion-cliente.json` · tabla de códigos de error · Ley 21.719: qué guarda `imp_corridas` y por qué no hay
PII · cómo reanudar una corrida `fallida`.

**Test (escribirlo primero) — `ComandoTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Importador\Importador;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Importador\Arranque;
use Tests\Generador\Modulos\Importador\Fixtures\Estados;
use Tests\Generador\Modulos\Importador\Fixtures\MapeadorDeClientes;
use Tests\Generador\Modulos\Importador\Fixtures\MapeadorDePagos;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('tenant-a');
    MapeadorDePagos::$desvio = 0;
    MapeadorDePagos::$fallar = false;
    config(['importador.cliente' => 'negocio-demo', 'importador.seudonimo.clave' => str_repeat('k', 32)]);
    app()->forgetInstance(Importador::class);
    app(Importador::class)->registrar(new MapeadorDeClientes);
    app(Importador::class)->registrar(new MapeadorDePagos);
});

/** @param array<string,mixed> $opciones  @return array{0:int,1:string} */
function correr(string $archivo, array $opciones = []): array
{
    $codigo = Artisan::call('importar:estado', ['archivo' => $archivo] + $opciones);

    return [$codigo, Artisan::output()];
}

function aprobacionEnDisco(): string
{
    return Estados::archivo([
        'version' => 1, 'cliente' => 'negocio-demo', 'aprobado_por' => ['rol' => 'dueno'],
        'fecha' => now()->subDay()->toRfc3339String(), 'finalidad' => 'Migrar el estado del MVP',
        'documento_sha256' => str_repeat('d', 64),
    ]);
}

it('por omisión ensaya y no escribe', function () {
    [$codigo, $salida] = correr(Estados::archivo(Estados::prueba()), ['--json' => true]);
    $informe = json_decode($salida, true, 16, JSON_THROW_ON_ERROR);

    expect($codigo)->toBe(0)
        ->and($informe['modo'])->toBe('ensayo')
        ->and($informe['conteos']['payments']['dinero_antes'])->toBe(4090)
        ->and(DB::table('imp_origenes')->count())->toBe(0);
});

it('niega --ejecutar sin aprobación ni seudónimos', function () {
    [$codigo] = correr(Estados::archivo(Estados::prueba()), ['--ejecutar' => true]);
    expect($codigo)->toBe(2)->and(DB::table('imp_origenes')->count())->toBe(0);
});

it('niega combinar aprobación y seudónimos, y usarlos sin --ejecutar', function () {
    $archivo = Estados::archivo(Estados::prueba());
    expect(correr($archivo, ['--ejecutar' => true, '--aprobacion' => aprobacionEnDisco(), '--seudonimizar' => true])[0])->toBe(2)
        ->and(correr($archivo, ['--seudonimizar' => true])[0])->toBe(2)
        ->and(correr($archivo, ['--aprobacion' => aprobacionEnDisco()])[0])->toBe(2)
        ->and(correr($archivo, ['--rut-invalido' => 'ignorar'])[0])->toBe(2)
        ->and(correr($archivo, ['--fuente' => 'ftp'])[0])->toBe(2);
});

it('ejecuta con una aprobación válida y guarda su huella', function () {
    $aprobacion = aprobacionEnDisco();
    [$codigo, $salida] = correr(Estados::archivo(Estados::prueba()), ['--ejecutar' => true, '--aprobacion' => $aprobacion, '--json' => true]);
    $informe = json_decode($salida, true, 16, JSON_THROW_ON_ERROR);

    expect($codigo)->toBe(0)
        ->and($informe['modo'])->toBe('ejecucion')
        ->and(DB::table('imp_corridas')->where('id', $informe['corrida_id'])->value('aprobacion_sha256'))->toBe(hash_file('sha256', $aprobacion))
        ->and(DB::table('imp_pruebas_clientes')->count())->toBe(2);
});

it('una aprobación de otro cliente no ejecuta nada', function () {
    config(['importador.cliente' => 'otro-negocio']);
    [$codigo, $salida] = correr(Estados::archivo(Estados::prueba()), ['--ejecutar' => true, '--aprobacion' => aprobacionEnDisco()]);

    expect($codigo)->toBe(1)
        ->and($salida)->toContain('cliente_no_coincide')
        ->and(DB::table('imp_origenes')->count())->toBe(0);
});

it('ejecuta seudonimizado sin aprobación', function () {
    [$codigo, $salida] = correr(Estados::archivo(Estados::prueba()), ['--ejecutar' => true, '--seudonimizar' => true, '--json' => true]);
    expect($codigo)->toBe(0)->and(json_decode($salida, true)['modo'])->toBe('seudonimizada');
});

it('sale 1 ante un archivo inválido o un informe rechazado, sin mostrar datos', function () {
    $roto = tempnam(sys_get_temp_dir(), 'imp-');
    file_put_contents($roto, '{');
    [$codigoRoto, $salidaRoto] = correr($roto);

    $estado = Estados::prueba();
    $estado['customers'][0]['name'] = '';
    [$codigo, $salida] = correr(Estados::archivo($estado));

    expect($codigoRoto)->toBe(1)
        ->and($salidaRoto)->toContain('json_invalido')
        ->and($codigo)->toBe(1)
        ->and($salida)->toContain('nombre_ausente')
        ->and($salida)->not->toContain('demo.invalid')
        ->and($salida)->not->toContain('11.111.111-1')
        ->and($salida)->not->toContain(sys_get_temp_dir());
});

it('sin tenant resuelto no importa', function () {
    Arranque::conTenant(null);
    [$codigo, $salida] = correr(Estados::archivo(Estados::prueba()), ['--ejecutar' => true, '--seudonimizar' => true]);
    expect($codigo)->toBe(1)->and($salida)->toContain('tenant_no_resuelto');
});
```

**`PortabilidadTest.php`**: calca la estructura de `tests/Generador/Modulos/Comun/` para portabilidad (si `comun`
la trae; si no, la de `tests/Generador/Modulos/Requerimientos/MigracionesDelModuloTest.php:12-39` en
`feature/req-nucleo`): con `PORTABILIDAD_MARIADB_HOST` y `PORTABILIDAD_PGSQL_HOST` definidos corre las dos
migraciones del módulo y comprueba que el índice único `imp_origenes_identidad` rechaza un duplicado en cada motor;
sin esas variables el test se **salta** (`markTestSkipped`), no falla.

**Verificación**
- `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Importador/ComandoTest.php` → rojo antes; verde: `Tests: 8 passed`.
- Final (todas por `verificar.sh nucleo-importador final`):
  - `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Importador` → todo verde (el de portabilidad puede figurar como `skipped`).
  - `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Comun` → verde (no se rompió `comun`).
  - `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors` (completo, no acotado).
  - `./vendor/bin/pint --test presets/modulos/importador tests/Generador/Modulos/Importador` → sin diferencias.
  - `red-team-fuzzer .` → salida 0.
  - `universal-pattern-detector --with-semgrep .` → salida 0.
  - `grep -rnE "exec\(|shell_exec|proc_open|unserialize\(|env\(" presets/modulos/importador/src` → sin coincidencias (salida 1; registrar con `--rojo`).

**Criterios de aceptación del plan completo**
- Las tres pruebas de §9 de la spec: segunda corrida con 0 creados; el dinero cuadra al peso; una referencia por
  nombre ambigua rechaza la corrida sin escribir.
- `--ejecutar` es imposible sin aprobación válida o seudónimos.
- Ningún valor del archivo aparece en `imp_corridas`, `imp_origenes`, el informe, la salida del comando ni los
  mensajes de excepción.
- El arnés no escribe en `com_transiciones` ni en `activity_log` (P-7): eso es de cada mapeador.

## Fuera de alcance

- Los mapeadores reales (`customers → Cliente`, `catalog → Artículo`, `suppliers`, `movements`, `payments`: dev-a3;
  documentos de cada vertical: su dueño). Aquí solo hay mapeadores de prueba.
- `hefesto.aceptacion/v1` como segunda implementación de `VerificadorDeAprobacion` (espera el esquema de plataforma
  unificada).
- Numeración (`Documentos::fijarSiguiente`, anexo D P-4): la invoca el mapeador de `documentos`, no el arnés.
- Fotos base64 de taller y mantenciones: el arnés las entrega tal cual al mapeador; dónde se guardan es de la vertical.
- Lectura en vivo desde Supabase, D1 o Postgres del POS: el arnés lee **archivos** exportados. No hay cliente HTTP
  ni conexión a otra base (sin superficie SSRF).
- Orígenes externos WordPress, WooCommerce y Odoo: van por «rescatar mi sitio» (carriles 4 y 5), que entrega
  `rescate-paquete-v1`; un adaptador `Fuente` para ese paquete se planifica con el carril 5.
- Panel Filament para corridas e informes (sin pantalla nueva en este plan).
- `module add` y el registro en `schemas/catalogo-modulos/v1.json` (no existe en esta base; entra con la Fábrica).
- Regenerar la bóveda (`obsidian:sync`), push, PR y merge: se deciden al cerrar, tras la revisión.

<!-- Al sellar: quitar la línea de estado «BORRADOR SIN SELLAR» y dejar como última línea PLAN_LISTO -->
