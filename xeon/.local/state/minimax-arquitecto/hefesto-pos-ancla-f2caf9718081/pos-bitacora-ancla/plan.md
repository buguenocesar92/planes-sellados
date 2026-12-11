# Plan: pos-bitacora-ancla (issue #210 de hefesto-scaffold)

**Zona sensible: dinero.** Es la bitácora de operaciones de caja: sin esto se pueden borrar ventas, anulaciones o
retiros recientes sin que la auditoría lo note. La aprobación del revisor queda PROVISIONAL y la confirma Opus el
6-dic. `ARQ_REPLAN_AUTO=0`: el plan sellado no se reescribe en ronda; un CAMBIOS se corrige en código.

Repo `buguenocesar92/hefesto-scaffold` (Hefesto, cuenta `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/hefesto-pos-ancla`, rama `feature/pos-bitacora-ancla`, base `7e7e74fb`
(`feature/pos-reglas-endurecer` de dev-6d, todavía local; depende de #196). Un commit por tarea, con
`git commit --only -- <rutas>`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

`vendor/` ya está en el worktree (enlaces duros `cp -al` del worktree de endurecer: **prohibido editar nada bajo
`vendor/`**). Laravel v13.42.0 (`vendor/composer/installed.json`).

## Reglas de aislamiento (obligatorias)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Solo se escribe en este worktree. Prohibido escribir en `~/ai-worktrees/hefesto-pos-endurecer`,
  `~/ai-worktrees/hefesto-pos-reglas` y `~/ai-worktrees/hefesto-piezas-comunes` (son de otras sesiones).
- No leer ni editar `.env*`. No editar `verificacion.txt` (lo escribe solo `verificar.sh`). No tocar la skill.
- Sin push, sin PR, sin tags. Sin `Co-Authored-By` ni atribución a la IA en los commits.
- Todo test, escáner o comando pesado va por `~/bin/carga-segura pos-bitacora-ancla -- <comando>`, siempre con esa
  forma exacta (sin argumentos o con `VAR=valor` sueltos imprime el entorno). Prohibido `CARGA_MAX*`, `nice` o
  cualquier cambio del cupo.
- **Regla de César (2-dic): en el Xeon nada de carga.** Localmente solo los tests nombrados abajo con SQLite en
  memoria, `pint --test` sobre los archivos del diff y los dos escáneres. Prohibido: la suite completa sin ruta,
  PHPStan, docker, navegador, MariaDB/Postgres locales. La suite completa con MariaDB la corre el CI del PR.
- Los tests de aceptación de este plan se copian **byte a byte**. Si uno resulta imposible de cumplir, `bloqueo.md`
  con el motivo y la salida literal; nunca se edita un test de aceptación para que pase.

## Diagnóstico

1. `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php:51-87` (`primeraRota`): recorre las filas desde `GENESIS` y
   exige que cada `hash_anterior` sea el `hash` de la anterior. Una cadena a la que le faltan las **últimas** filas
   sigue siendo una cadena válida desde `GENESIS`: `primeraRota` devuelve `null`. Nada fuera de la tabla recuerda
   dónde terminaba la cadena (issue #210, hallazgo de la confirmación de Opus del 2-dic).
2. No existe ningún escritor: `pos_operaciones` y el `EjecutorDeOperaciones` los crea POS-1 (dev-6d, en paralelo).
   Contrato acordado con dev-6d el 3-dic:
   - este carril crea la tabla `pos_bitacora_anclas` y el servicio `EscritorDeBitacora::anexar()`;
   - POS-1 crea `pos_operaciones` con `secuencia` unsignedBigInteger, único `(tenant_id, secuencia)`, `hash_anterior`
     y `hash` char(64), y su ejecutor llama a `anexar()` **dentro de su transacción** pasando un `$insertar` que hace
     el insert real;
   - mientras no exista `pos_operaciones`, los tests usan la tabla de prueba `pos_operaciones_prueba` con las columnas
     de `CadenaDeBitacora::CAMPOS` + `hash_anterior`, `hash` y `secuencia`.
3. `tenant_id`: string de 64, igual que el módulo `comun`
   (`~/ai-worktrees/hefesto-piezas-comunes/presets/modulos/comun/database/migrations/0002_create_com_outbox_table.php:15`,
   `$table->string('tenant_id', 64)`; lo mismo en `0001_…:15` y `0003_…:15`).
4. Los módulos no registran migraciones en su provider (`presets/modulos/pos/src/PosServiceProvider.php:12-19` solo
   hace `mergeConfigFrom`; `comun` tampoco usa `loadMigrationsFrom`): la migración va como archivo en
   `presets/modulos/pos/database/migrations/` y los tests la ejecutan con `require`.
5. Las lecturas con el query builder devuelven `stdClass`; `primeraRota` las cuenta como rotas
   (`CadenaDeBitacora.php:56-58`). La verificación nueva convierte **solo** la clase exacta `stdClass` a arreglo;
   cualquier otro objeto (un modelo, `ArrayObject`) es fila rota (acuerdo con dev-6d, punto 3).
6. **Concurrencia.** `lockForUpdate()` es un no-op en SQLite (el motor de los tests locales). La serialización real
   la dan Postgres o MariaDB con el bloqueo de la fila de ancla. Por eso hay dos niveles de prueba:
   - lógica, en SQLite: la secuencia sale del ancla bloqueada (no de un `count`) y la actualización del ancla es
     comparar-y-fijar (`where secuencia = vieja and hash = viejo`): si el ancla cambió entre la lectura y la
     escritura, `anexar` lanza y se revierte todo. **No es una prueba de concurrencia** y no se presenta como tal;
   - bloqueo real, solo con MariaDB/Postgres: `AnclaDeBitacoraConcurrenciaTest.php` se salta en SQLite y corre en el
     CI (`.github/workflows/ci.yml:69`, `DB_CONNECTION: mariadb`, y `:189` `./vendor/bin/pest` sin ruta). Postgres
     no lo cubre el CI de esta suite: límite declarado.
7. Límite declarado (issue #210, «defensa adicional, a decidir»): quien tenga escritura en la base puede reescribir la
   tabla **y** el ancla a la vez y la verificación no lo nota. La publicación externa del ancla (outbox → almacenamiento
   de solo anexar) queda fuera de este carril y se documenta en el README del módulo.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son un servicio con un método transaccional y un método de verificación que devuelve un objeto
de valor. El `callable $insertar` es una inyección de función, no un Strategy con jerarquía: POS-1 tiene un único
insert y no hay familia de algoritmos intercambiables (regla de conveniencia de Strategy:
https://refactoring.guru/design-patterns/strategy — «cuando tienes muchas clases parecidas que solo difieren en cómo
ejecutan un comportamiento»; no es el caso). Un Repository para el ancla sería una capa sin segundo uso.

## Tarea 1 — tabla de ancla, escritor y verificación con ancla

### Qué construir

**a) Migración** `presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php` (clase anónima
que extiende `Migration`, con `declare(strict_types=1);`):

```php
Schema::create('pos_bitacora_anclas', function (Blueprint $table): void {
    $table->string('tenant_id', 64)->primary();
    $table->unsignedBigInteger('secuencia');
    $table->char('hash', 64);
    $table->timestamp('actualizado_en')->nullable();
});
```
`down()` hace `Schema::dropIfExists('pos_bitacora_anclas')`.

**b) Objeto de valor** `presets/modulos/pos/src/Seguridad/RupturaDeBitacora.php`:

```php
final readonly class RupturaDeBitacora
{
    public const string FILA_ROTA = 'fila_rota';
    public const string SECUENCIA = 'secuencia';
    public const string TRUNCADA = 'truncada';
    public const string NO_CUADRA_CON_ANCLA = 'no_cuadra_con_ancla';
    public const string ANCLA_INVALIDA = 'ancla_invalida';

    public function __construct(public string $tipo, public ?int $indice = null, public ?int $secuenciaEsperada = null) {}
}
```

**c) Verificación** en `CadenaDeBitacora`, método público nuevo (sin cambiar `hash()`, `primeraRota()` ni `CAMPOS`):

```php
/** @param iterable<mixed> $filas  filas ordenadas por secuencia ascendente */
public function verificarConAncla(iterable $filas, mixed $ancla): ?RupturaDeBitacora
```
Reglas, en este orden:
1. Normalizar cada fila: arreglo tal cual; objeto cuya clase es **exactamente** `\stdClass`
   (`get_class($f) === \stdClass::class`) → `(array) $f`; cualquier otra cosa → `FILA_ROTA` con su índice (base 0).
2. Cada fila `i` (base 0) debe traer `secuencia` igual a `i + 1`: se acepta `int` o una cadena solo de dígitos sin
   ceros a la izquierda (los drivers PDO de MariaDB a veces devuelven texto). Si no → `SECUENCIA` con índice `i`.
3. La cadena de las filas normalizadas pasa por `primeraRota()`; si devuelve un índice → `FILA_ROTA` con ese índice.
4. El ancla se normaliza igual (arreglo o `stdClass` exacto; `null` = sin ancla). Ancla de otro tipo, o con
   `secuencia` que no sea entero ≥ 0 (mismas formas que en 2, más el `0`), o con `hash` que no sea 64 hex minúsculas
   → `ANCLA_INVALIDA`.
5. Sin ancla: si no hay filas → `null` (cadena vacía íntegra); si hay filas → `ANCLA_INVALIDA`.
6. Con `n` filas y ancla `(s, h)`:
   - `n < s` → `TRUNCADA` con `secuenciaEsperada = s`;
   - `n > s`, o `n === 0` con `h !== GENESIS`, o `n > 0` con el `hash` de la última fila distinto de `h`
     (`hash_equals`) → `NO_CUADRA_CON_ANCLA` con `secuenciaEsperada = s`;
   - si no → `null`.

**d) Escritor** `presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php`:

```php
final class EscritorDeBitacora
{
    public const string TABLA_ANCLAS = 'pos_bitacora_anclas';

    public function __construct(private readonly CadenaDeBitacora $cadena = new CadenaDeBitacora, private readonly ?string $conexion = null) {}

    /**
     * @param  array<string, mixed>  $fila  campos de CadenaDeBitacora::CAMPOS (sin hash_anterior, hash ni secuencia)
     * @param  callable(array<string, mixed>): void  $insertar  hace el insert real de la fila completa
     * @return array<string, mixed>  la fila completa con hash_anterior, hash y secuencia
     */
    public function anexar(string $tenantId, array $fila, callable $insertar): array
}
```
Comportamiento exacto:
1. `$tenantId` debe tener entre 1 y 64 caracteres (`mb_strlen`), si no `InvalidArgumentException`. Si `$fila` trae
   `tenant_id` y `(string) $fila['tenant_id'] !== $tenantId` → `InvalidArgumentException` **antes de tocar la base**.
   Si `$fila` trae `hash_anterior`, `hash` o `secuencia` → `InvalidArgumentException` (los pone el escritor). Luego
   `$fila['tenant_id'] = $tenantId`.
2. `DB::connection($this->conexion)->transaction(...)` (si ya hay una transacción abierta, Laravel anida con
   savepoint: así se une a la del ejecutor de POS-1). Dentro:
   1. `insertOrIgnore` de `['tenant_id' => $tenantId, 'secuencia' => 0, 'hash' => CadenaDeBitacora::GENESIS,
      'actualizado_en' => now()]` en `pos_bitacora_anclas`;
   2. **siempre después**, leer el ancla con `->where('tenant_id', $tenantId)->lockForUpdate()->first()`;
   3. validar el ancla leída (secuencia entero ≥ 0 en las formas de la regla c.2, hash de 64 hex): si no,
      `\RuntimeException('El ancla de la bitácora es ilegible')`;
   4. `$hash = $this->cadena->hash($anclaHash, $fila)`; fila completa = `$fila` + `hash_anterior` = hash del ancla,
      `hash`, `secuencia` = secuencia del ancla + 1 (entero). **La secuencia sale del ancla, nunca de un `count`**;
   5. `$insertar($filaCompleta)`;
   6. comparar-y-fijar: `update(['secuencia' => nueva, 'hash' => $hash, 'actualizado_en' => now()])` con
      `where tenant_id = ? and secuencia = <vieja> and hash = <viejo>`; si las filas afectadas no son exactamente 1
      → `\RuntimeException('El ancla de la bitácora cambió durante la escritura')` (la transacción se revierte,
      el insert incluido);
   7. devolver la fila completa.
3. Cualquier excepción de `hash()` o de `$insertar` se propaga sin atrapar: la transacción se revierte y el ancla no
   avanza.

**e) README del módulo** (`presets/modulos/pos/README.md`): una sección corta «Bitácora encadenada y ancla» que diga
cómo llama POS-1 a `anexar()` dentro de su transacción, que la verificación se hace con
`verificarConAncla($filasOrdenadasPorSecuencia, $ancla)`, que la serialización real depende del bloqueo de fila de
MariaDB/Postgres (en SQLite no hay escritores concurrentes) y el límite del punto 7 del Diagnóstico.

### Test de aceptación 1 — `tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php` (copiar byte a byte)

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\EscritorDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\RupturaDeBitacora;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Pos\Arranque;

const ANCLA_TABLA_PRUEBA = 'pos_operaciones_prueba';

beforeEach(function () {
    Arranque::preparar();
    Schema::dropIfExists(ANCLA_TABLA_PRUEBA);
    Schema::dropIfExists('pos_bitacora_anclas');
    (require base_path('presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php'))->up();
    Schema::create(ANCLA_TABLA_PRUEBA, function (Blueprint $table): void {
        $table->id();
        foreach (CadenaDeBitacora::CAMPOS as $campo) {
            $campo === 'monto' ? $table->bigInteger($campo)->nullable() : $table->string($campo, 80)->nullable();
        }
        $table->unsignedBigInteger('secuencia');
        $table->char('hash_anterior', 64);
        $table->char('hash', 64);
        $table->unique(['tenant_id', 'secuencia']);
    });
});

afterEach(function () {
    Schema::dropIfExists(ANCLA_TABLA_PRUEBA);
    Schema::dropIfExists('pos_bitacora_anclas');
});

/** @return array<string, mixed> */
function anclaFila(array $cambios = []): array
{
    return array_merge([
        'tenant_id' => 'T1', 'caja_id' => 'CAJA-A', 'sesion_caja_id' => 'S1', 'operacion' => 'registrar_venta',
        'actor_id' => 7, 'autorizador_id' => null, 'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXYZ0',
        'objeto_tipo' => 'venta', 'objeto_id' => 'V1', 'monto' => 5500, 'resultado' => 'ok', 'codigo_error' => null,
        'ip_hash' => 'v1:'.str_repeat('a', 64), 'ocurrio_en' => '2026-12-03T15:00:00Z',
    ], $cambios);
}

/** @return array<string, mixed> */
function anclaAnexar(string $tenant = 'T1', array $cambios = []): array
{
    return (new EscritorDeBitacora)->anexar($tenant, anclaFila(['tenant_id' => $tenant] + $cambios), function (array $fila): void {
        DB::table(ANCLA_TABLA_PRUEBA)->insert($fila);
    });
}

/** @return list<object> */
function anclaFilas(string $tenant = 'T1'): array
{
    return DB::table(ANCLA_TABLA_PRUEBA)->where('tenant_id', $tenant)->orderBy('secuencia')
        ->get([...CadenaDeBitacora::CAMPOS, 'secuencia', 'hash_anterior', 'hash'])->all();
}

function anclaDe(string $tenant = 'T1'): ?object
{
    return DB::table('pos_bitacora_anclas')->where('tenant_id', $tenant)->first(['secuencia', 'hash']);
}

function anclaVerificar(string $tenant = 'T1'): ?RupturaDeBitacora
{
    return (new CadenaDeBitacora)->verificarConAncla(anclaFilas($tenant), anclaDe($tenant));
}

it('anexar encadena desde GENESIS, numera desde 1 y deja el ancla en la ultima fila', function () {
    $primera = anclaAnexar();
    $segunda = anclaAnexar(cambios: ['objeto_id' => 'V2']);
    $tercera = anclaAnexar(cambios: ['operacion' => 'anular_venta', 'autorizador_id' => 9]);

    expect($primera['hash_anterior'])->toBe(CadenaDeBitacora::GENESIS)
        ->and([$primera['secuencia'], $segunda['secuencia'], $tercera['secuencia']])->toBe([1, 2, 3])
        ->and($segunda['hash_anterior'])->toBe($primera['hash'])
        ->and($tercera['hash_anterior'])->toBe($segunda['hash'])
        ->and((int) anclaDe()->secuencia)->toBe(3)
        ->and(anclaDe()->hash)->toBe($tercera['hash'])
        ->and((new CadenaDeBitacora)->primeraRota(array_map(fn ($f) => (array) $f, anclaFilas())))->toBeNull()
        ->and(anclaVerificar())->toBeNull();
});

it('borrar la ultima fila se detecta como truncado aunque primeraRota no lo vea', function () {
    anclaAnexar();
    anclaAnexar(cambios: ['objeto_id' => 'V2']);
    anclaAnexar(cambios: ['objeto_id' => 'V3']);
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 3)->delete();

    $ruptura = anclaVerificar();

    expect((new CadenaDeBitacora)->primeraRota(array_map(fn ($f) => (array) $f, anclaFilas())))->toBeNull()
        ->and($ruptura)->toBeInstanceOf(RupturaDeBitacora::class)
        ->and($ruptura->tipo)->toBe(RupturaDeBitacora::TRUNCADA)
        ->and($ruptura->secuenciaEsperada)->toBe(3);
});

it('borrar las N ultimas filas se detecta, incluso dejando la tabla vacia', function (int $quedan) {
    foreach (range(1, 5) as $n) {
        anclaAnexar(cambios: ['objeto_id' => "V{$n}"]);
    }
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', '>', $quedan)->delete();

    $ruptura = anclaVerificar();

    expect($ruptura?->tipo)->toBe(RupturaDeBitacora::TRUNCADA)
        ->and($ruptura?->secuenciaEsperada)->toBe(5);
})->with([4, 2, 0]);

it('alterar el ancla se detecta', function (array $cambio, string $tipo) {
    anclaAnexar();
    anclaAnexar(cambios: ['objeto_id' => 'V2']);
    DB::table('pos_bitacora_anclas')->where('tenant_id', 'T1')->update($cambio);

    expect(anclaVerificar()?->tipo)->toBe($tipo);
})->with([
    'hash distinto' => [['hash' => str_repeat('f', 64)], RupturaDeBitacora::NO_CUADRA_CON_ANCLA],
    'secuencia mayor' => [['secuencia' => 3], RupturaDeBitacora::TRUNCADA],
    'secuencia menor' => [['secuencia' => 1], RupturaDeBitacora::NO_CUADRA_CON_ANCLA],
    'hash ilegible' => [['hash' => 'no-es-hash'], RupturaDeBitacora::ANCLA_INVALIDA],
]);

it('un ancla borrada con filas en la tabla es invalida y una cadena vacia sin ancla es integra', function () {
    expect(anclaVerificar())->toBeNull();

    anclaAnexar();
    DB::table('pos_bitacora_anclas')->delete();

    expect(anclaVerificar()?->tipo)->toBe(RupturaDeBitacora::ANCLA_INVALIDA);
});

it('las secuencias deben ser contiguas desde 1 y en orden', function () {
    anclaAnexar();
    anclaAnexar(cambios: ['objeto_id' => 'V2']);
    anclaAnexar(cambios: ['objeto_id' => 'V3']);
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 3)->update(['secuencia' => 7]);

    $saltada = anclaVerificar();

    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 7)->update(['secuencia' => 3]);
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 2)->update(['secuencia' => 20]);
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 3)->update(['secuencia' => 2]);
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 20)->update(['secuencia' => 3]);

    $permutada = anclaVerificar();

    expect($saltada?->tipo)->toBe(RupturaDeBitacora::SECUENCIA)
        ->and($saltada?->indice)->toBe(2)
        ->and($permutada?->tipo)->toBe(RupturaDeBitacora::FILA_ROTA)
        ->and($permutada?->indice)->toBe(1);
});

it('una fila alterada en medio sigue detectandose con su indice', function () {
    anclaAnexar();
    anclaAnexar(cambios: ['objeto_id' => 'V2']);
    anclaAnexar(cambios: ['objeto_id' => 'V3']);
    DB::table(ANCLA_TABLA_PRUEBA)->where('secuencia', 2)->update(['monto' => 1]);

    $ruptura = anclaVerificar();

    expect($ruptura?->tipo)->toBe(RupturaDeBitacora::FILA_ROTA)->and($ruptura?->indice)->toBe(1);
});

it('solo stdClass exacto se convierte; otro objeto es fila rota', function () {
    anclaAnexar();
    anclaAnexar(cambios: ['objeto_id' => 'V2']);
    $filas = anclaFilas();
    $cadena = new CadenaDeBitacora;

    $conArreglos = $cadena->verificarConAncla(array_map(fn ($f) => (array) $f, $filas), (array) anclaDe());
    $filas[1] = new ArrayObject((array) $filas[1], ArrayObject::ARRAY_AS_PROPS);
    $conOtroObjeto = $cadena->verificarConAncla($filas, anclaDe());
    $anclaRara = $cadena->verificarConAncla(anclaFilas(), new ArrayObject((array) anclaDe(), ArrayObject::ARRAY_AS_PROPS));

    expect($conArreglos)->toBeNull()
        ->and($conOtroObjeto?->tipo)->toBe(RupturaDeBitacora::FILA_ROTA)
        ->and($conOtroObjeto?->indice)->toBe(1)
        ->and($anclaRara?->tipo)->toBe(RupturaDeBitacora::ANCLA_INVALIDA);
});

it('dos primeras inserciones seguidas sobre un tenant sin ancla no chocan con el unico', function () {
    expect(anclaDe('T9'))->toBeNull();

    $a = anclaAnexar('T9');
    $b = anclaAnexar('T9', ['objeto_id' => 'V2']);

    expect([$a['secuencia'], $b['secuencia']])->toBe([1, 2])
        ->and(DB::table('pos_bitacora_anclas')->where('tenant_id', 'T9')->count())->toBe(1)
        ->and(anclaVerificar('T9'))->toBeNull();
});

it('la secuencia y el hash anterior salen del ancla, no de contar filas', function () {
    $previo = hash('sha256', 'ancla previa');
    DB::table('pos_bitacora_anclas')->insert(['tenant_id' => 'T1', 'secuencia' => 5, 'hash' => $previo, 'actualizado_en' => now()]);

    $fila = anclaAnexar();

    expect($fila['secuencia'])->toBe(6)
        ->and($fila['hash_anterior'])->toBe($previo)
        ->and((int) anclaDe()->secuencia)->toBe(6)
        ->and(anclaDe()->hash)->toBe($fila['hash']);
});

it('si el ancla cambia durante la escritura, anexar falla y no queda nada escrito', function () {
    anclaAnexar();
    $antes = anclaDe();

    $intento = fn () => (new EscritorDeBitacora)->anexar('T1', anclaFila(['objeto_id' => 'V2']), function (array $fila): void {
        DB::table(ANCLA_TABLA_PRUEBA)->insert($fila);
        DB::table('pos_bitacora_anclas')->where('tenant_id', 'T1')->update(['secuencia' => 2, 'hash' => $fila['hash']]);
    });

    expect($intento)->toThrow(RuntimeException::class)
        ->and(DB::table(ANCLA_TABLA_PRUEBA)->count())->toBe(1)
        ->and(anclaDe())->toEqual($antes)
        ->and(anclaVerificar())->toBeNull();
});

it('si el insert falla, el ancla no avanza', function () {
    anclaAnexar();
    $antes = anclaDe();

    $intento = fn () => (new EscritorDeBitacora)->anexar('T1', anclaFila(), function (): void {
        throw new LogicException('insert fallido');
    });

    expect($intento)->toThrow(LogicException::class, 'insert fallido')
        ->and(anclaDe())->toEqual($antes);
});

it('rechaza un tenant de la fila distinto y campos de cadena puestos por el llamador, sin tocar la base', function (string $tenant, array $cambios) {
    $intento = fn () => (new EscritorDeBitacora)->anexar($tenant, anclaFila($cambios), function (array $fila): void {
        DB::table(ANCLA_TABLA_PRUEBA)->insert($fila);
    });

    expect($intento)->toThrow(InvalidArgumentException::class)
        ->and(DB::table('pos_bitacora_anclas')->count())->toBe(0)
        ->and(DB::table(ANCLA_TABLA_PRUEBA)->count())->toBe(0);
})->with([
    'tenant distinto' => ['T1', ['tenant_id' => 'T2']],
    'tenant vacio' => ['', ['tenant_id' => '']],
    'tenant largo' => [str_repeat('x', 65), ['tenant_id' => str_repeat('x', 65)]],
    'hash puesto' => ['T1', ['hash' => str_repeat('a', 64)]],
    'hash anterior puesto' => ['T1', ['hash_anterior' => CadenaDeBitacora::GENESIS]],
    'secuencia puesta' => ['T1', ['secuencia' => 1]],
]);

it('cada tenant tiene su propia cadena y su propia ancla', function () {
    anclaAnexar('T1');
    anclaAnexar('T1', ['objeto_id' => 'V2']);
    $otro = anclaAnexar('T2');

    expect($otro['secuencia'])->toBe(1)
        ->and($otro['hash_anterior'])->toBe(CadenaDeBitacora::GENESIS)
        ->and(anclaVerificar('T1'))->toBeNull()
        ->and(anclaVerificar('T2'))->toBeNull();
});
```

### Test de aceptación 2 — `tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php` (copiar byte a byte)

Prueba el bloqueo real. **Se salta en SQLite** fuera del CI (local) y corre en el CI con MariaDB; en CI con otro
motor falla en vez de omitirse (misma regla que `seOmitePorHerramientaAusente`, `tests/Pest.php:58-71`).

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\EscritorDeBitacora;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Pos\Arranque;

const CONCURRENCIA_TABLA = 'pos_operaciones_concurrencia';

beforeEach(function () {
    $motor = DB::connection()->getDriverName();
    if (! in_array($motor, ['mysql', 'mariadb', 'pgsql'], true)) {
        if (filter_var(getenv('CI'), FILTER_VALIDATE_BOOLEAN)) {
            throw new RuntimeException("En CI este test no se omite: necesita MariaDB o Postgres y el motor es {$motor}.");
        }
        $this->markTestSkipped("El bloqueo de fila solo existe en MariaDB/Postgres (motor actual: {$motor}).");
    }

    Arranque::preparar();
    config(['database.connections.pos_segunda' => config('database.connections.'.config('database.default'))]);
    Schema::dropIfExists(CONCURRENCIA_TABLA);
    Schema::dropIfExists('pos_bitacora_anclas');
    (require base_path('presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php'))->up();
    Schema::create(CONCURRENCIA_TABLA, function (Blueprint $table): void {
        $table->id();
        foreach (CadenaDeBitacora::CAMPOS as $campo) {
            $campo === 'monto' ? $table->bigInteger($campo)->nullable() : $table->string($campo, 80)->nullable();
        }
        $table->unsignedBigInteger('secuencia');
        $table->char('hash_anterior', 64);
        $table->char('hash', 64);
        $table->unique(['tenant_id', 'secuencia']);
    });
});

afterEach(function () {
    if (in_array(DB::connection()->getDriverName(), ['mysql', 'mariadb', 'pgsql'], true)) {
        DB::purge('pos_segunda');
        Schema::dropIfExists(CONCURRENCIA_TABLA);
        Schema::dropIfExists('pos_bitacora_anclas');
    }
});

/** @return array<string, mixed> */
function concurrenciaFila(string $objeto): array
{
    return [
        'tenant_id' => 'T1', 'caja_id' => 'CAJA-A', 'sesion_caja_id' => 'S1', 'operacion' => 'registrar_venta',
        'actor_id' => 7, 'autorizador_id' => null, 'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXY'.substr(md5($objeto), 0, 2),
        'objeto_tipo' => 'venta', 'objeto_id' => $objeto, 'monto' => 1000, 'resultado' => 'ok', 'codigo_error' => null,
        'ip_hash' => 'v1:'.str_repeat('a', 64), 'ocurrio_en' => '2026-12-03T15:00:00Z',
    ];
}

it('mientras una escritura tiene el ancla, otra conexion espera y no bifurca la cadena', function () {
    $insertarEn = fn (?string $conexion) => function (array $fila) use ($conexion): void {
        DB::connection($conexion)->table(CONCURRENCIA_TABLA)->insert($fila);
    };
    (new EscritorDeBitacora)->anexar('T1', concurrenciaFila('V0'), $insertarEn(null));

    $segunda = DB::connection('pos_segunda');
    $segunda->getDriverName() === 'pgsql'
        ? $segunda->statement("SET lock_timeout = '1s'")
        : $segunda->statement('SET SESSION innodb_lock_wait_timeout = 1');

    $bloqueada = null;
    (new EscritorDeBitacora)->anexar('T1', concurrenciaFila('V1'), function (array $fila) use ($insertarEn, &$bloqueada): void {
        $insertarEn(null)($fila);
        try {
            (new EscritorDeBitacora(conexion: 'pos_segunda'))->anexar('T1', concurrenciaFila('V2'), $insertarEn('pos_segunda'));
            $bloqueada = false;
        } catch (Throwable) {
            $bloqueada = true;
        }
    });

    $despues = (new EscritorDeBitacora(conexion: 'pos_segunda'))->anexar('T1', concurrenciaFila('V2'), $insertarEn('pos_segunda'));

    $filas = DB::table(CONCURRENCIA_TABLA)->where('tenant_id', 'T1')->orderBy('secuencia')
        ->get([...CadenaDeBitacora::CAMPOS, 'secuencia', 'hash_anterior', 'hash'])->all();
    $ancla = DB::table('pos_bitacora_anclas')->where('tenant_id', 'T1')->first(['secuencia', 'hash']);

    expect($bloqueada)->toBeTrue()
        ->and($despues['secuencia'])->toBe(3)
        ->and(array_map(fn ($f) => (int) $f->secuencia, $filas))->toBe([1, 2, 3])
        ->and((new CadenaDeBitacora)->verificarConAncla($filas, $ancla))->toBeNull();
});
```

### Comandos (uno a la vez, en este orden)

Antes del código, con los dos tests de aceptación ya escritos y nada más:

1. Rojo: `bash $S/verificar.sh pos-bitacora-ancla 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla -- ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php'`
   (falla: no existen la migración ni las clases; Pest sale 1 o 2, ambos válidos; 90/91 no).

Después del código:

2. Verde: `bash $S/verificar.sh pos-bitacora-ancla 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla -- ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php'`
3. El de concurrencia en local se salta (no falla): `bash $S/verificar.sh pos-bitacora-ancla 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla -- ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php'`
4. Lo existente sigue verde: `bash $S/verificar.sh pos-bitacora-ancla 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php'`
5. Alcance: `bash $S/verificar.sh pos-bitacora-ancla 1 'test "$(git diff --name-only 7e7e74fb HEAD -- . ":!.superpowers" | LC_ALL=C sort | paste -sd,)" = "presets/modulos/pos/README.md,presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php,presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php,presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php,presets/modulos/pos/src/Seguridad/RupturaDeBitacora.php,tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php,tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php"'`
   (correr después del commit de la tarea).

**Criterios:** los tests de aceptación sin modificar (`git diff` de esos dos archivos contra el plan = idéntico);
`hash()`, `primeraRota()` y `CAMPOS` sin cambios (`git diff 7e7e74fb -- presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php`
solo agrega líneas: el método nuevo, sus imports y, si hace falta, helpers privados nuevos); sin `DB::` fuera de
`EscritorDeBitacora`; sin `count()` para calcular la secuencia.

## Verificación final

El constructor, cada uno con `bash $S/verificar.sh pos-bitacora-ancla final '<comando>'`, en este orden y en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla -- ./vendor/bin/pest tests/Generador/Modulos/Pos`
2. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
3. `~/bin/carga-segura pos-bitacora-ancla -- red-team-fuzzer .`
4. `~/bin/carga-segura pos-bitacora-ancla -- universal-pattern-detector --with-semgrep .`

Escáner con salida 1 = hallazgo alto: se corrige con un commit acotado y se repiten el verde de la Tarea 1 y el
comando literal del escáner. Pint distinto de 0: `./vendor/bin/pint presets/modulos/pos tests/Generador/Modulos/Pos`,
commit acotado de estilo y se repite el comando literal 2.

**Remota (la registra el ARQUITECTO, no el constructor)**, después de empujar la rama y abrir el PR `P` (a `develop`
si #196 y endurecer ya entraron; si no, a la rama de endurecer) y solo cuando Actions de la cuenta personal vuelva a
tener billing. `P` se reemplaza por el número del PR:

5. `bash $S/verificar.sh pos-bitacora-ancla final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

Ese CI corre `./vendor/bin/pest` completo con MariaDB (`.github/workflows/ci.yml:69` y `:189`), incluido el test de
concurrencia que en local se salta.

## Fuera de alcance

- La tabla `pos_operaciones`, su migración y el `EjecutorDeOperaciones` (POS-1, dev-6d).
- Publicar el ancla fuera de la base (outbox → almacenamiento de solo anexar o sello de tiempo externo): decisión
  pendiente del issue #210, documentada como límite en el README.
- Cambiar `hash()`, `primeraRota()`, `CAMPOS` o la forma canónica del hash.
- Comandos de auditoría, rutas HTTP, vistas o paneles que llamen a `verificarConAncla`.
- Prueba de concurrencia en Postgres (el CI de esta suite solo trae MariaDB).
- `composer.json`, `phpunit.xml`, `phpstan.neon`, `.github/workflows/*`, `composer update`, `.env*`, push, PR, tags.

PLAN_LISTO
