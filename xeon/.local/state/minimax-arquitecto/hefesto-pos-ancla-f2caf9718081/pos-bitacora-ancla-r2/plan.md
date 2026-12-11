# Plan: pos-bitacora-ancla-r2 (issue #210 de hefesto-scaffold)

**Zona sensible: dinero.** Es la bitácora de operaciones de caja: sin esto se pueden borrar ventas, anulaciones o
retiros recientes sin que la auditoría lo note. La aprobación del revisor queda PROVISIONAL y la confirma Opus el
6-dic. `ARQ_REPLAN_AUTO=0`: el plan sellado no se reescribe en ronda; un CAMBIOS se corrige en código.

Repo `buguenocesar92/hefesto-scaffold` (Hefesto, cuenta `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/hefesto-pos-ancla`, rama `feature/pos-bitacora-ancla-r2`, base `7e7e74fb`
(`feature/pos-reglas-endurecer` de dev-6d, todavía local; depende de #196). Un commit por tarea, con
`git add -- <rutas nuevas de la tarea>` y luego `git -c core.fsmonitor=false commit --only -- <todas las rutas de la tarea>`
(con el pre-commit del repo activo: gitleaks, Pint y PHPStan locales; nunca `-c core.hooksPath=/dev/null` ni `--no-verify`.
Los tests de aceptación ya pasan Pint, así que el hook no los cambia; si el hook falla, se corrige la causa y se repite)
(con un archivo sin rastrear, `--only` solo falla con «pathspec did not match»). `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

`vendor/` ya está en el worktree (`composer install` propio del arquitecto, 3-dic: **prohibido editar nada bajo
`vendor/`**). Laravel v13.42.0 (`vendor/composer/installed.json`).


## Datos de cliente: no

Código del scaffold de Hefesto y tests con datos sintéticos (tenants T1/T2, montos de ejemplo); ningún dato de cliente ni de la municipalidad.

Las líneas de `.github/workflows/ci.yml` y de `tools/aplicar-motor-db.php` (que reescribe ese bloque) se citan como «archivo, línea N» y no en la forma `archivo:línea` **a
propósito**: el bloque `env:` del job `tests` trae contraseñas de prueba de los contenedores de servicio y la forma
`archivo:línea` haría viajar ese bloque al crítico externo. Donde el plan necesita esas líneas, el valor se escribe
`<valor de prueba>` (p. ej. `DB_PASSWORD: <valor de prueba>`); nada de este carril depende de esos valores.

## Por qué r2

El r1 (`pos-bitacora-ancla`, rama `feature/pos-bitacora-ancla`, que se conserva sin tocar)
terminó con `bloqueo.md` por dos errores del plan, no del constructor:

1. El test de aceptación usa constantes de clases del módulo (`RupturaDeBitacora::…`, `CadenaDeBitacora::GENESIS`)
   en datasets `->with([...])`, que Pest evalúa al **cargar** el archivo. El PSR-4 del módulo se registraba en el
   `beforeEach` (`Arranque::preparar()`), demasiado tarde: `DatasetMissing`. Además `Arranque::registrarAutoload()`
   usa `base_path()`, que al cargar el archivo todavía no existe. Se corrige con el patrón ya usado por el módulo de
   conciliación (`0d60f6ef`, rama `feature/mejoras-nucleo-specs`, `tests/Pest.php:3-10`): `tests/Pest.php` llama a
   `Arranque::registrarAutoload()` solo si la clase existe, y `Arranque` arma las rutas con `dirname(__DIR__, 4)`.
   En un proyecto generado `tests/Generador` no viaja (`tests/Generador/Nucleo/ExclusionesTest.php:36`): el
   `class_exists` da falso y no se registra nada.
2. La prosa ordenaba «secuencia antes que cadena», pero el test de aceptación espera `FILA_ROTA` cuando una fila
   reordenada rompe el eslabón. En r2 la cadena se verifica **antes** que la secuencia.

Y dos cambios pedidos por el coordinador después de sellar el r1:

3. **Postgres en CI (Tarea 2).** Hefesto usa PostgreSQL por omisión: el test de concurrencia corre también contra
   el servicio `postgres` del job `tests` de `ci.yml`, no solo con MariaDB.
4. **Pest sin verdes falsos.** Todo comando Pest lleva `--fail-on-incomplete` y `--fail-on-skipped`, salvo el salto
   declarado abajo, que se verifica con su JUnit.

La evidencia se rehace desde cero en este slug, en la rama nueva `feature/pos-bitacora-ancla-r2` desde `7e7e74fb`.
El código del r1 (`git show feature/pos-bitacora-ancla`) se puede reutilizar como referencia, pero cada tarea
se hace en orden: tests primero, rojo, código, verde.

**Saltos esperados (únicos):** en local con SQLite se salta
`it mientras una escritura tiene el ancla, otra conexion espera y no bifurca la cadena`
(`tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php`), porque SQLite no tiene bloqueo de fila. El
comando 3 de la Tarea 1 comprueba con el JUnit que es exactamente ese salto. Ningún otro test puede saltarse.

## Reglas de aislamiento (obligatorias)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Solo se escribe en este worktree. Prohibido escribir en `~/ai-worktrees/hefesto-pos-endurecer`,
  `~/ai-worktrees/hefesto-pos-reglas` y `~/ai-worktrees/hefesto-piezas-comunes` (son de otras sesiones).
- No leer ni editar `.env*`. No editar `verificacion.txt` (lo escribe solo `verificar.sh`). No tocar la skill.
- Sin push, sin PR, sin tags. Sin `Co-Authored-By` ni atribución a la IA en los commits.
- Todo test, escáner o comando pesado va por `~/bin/carga-segura pos-bitacora-ancla-r2 -- <comando>`, siempre con esa
  forma exacta (sin argumentos o con `VAR=valor` sueltos imprime el entorno). Prohibido `CARGA_MAX*`, `nice` o
  cualquier cambio del cupo.
- **Regla de César (2-dic): en el Xeon nada de carga.** Localmente solo los tests nombrados abajo con SQLite en
  memoria, `pint --test` sobre los archivos del diff y los dos escáneres. Prohibido: la suite completa sin ruta,
  PHPStan, docker, navegador, MariaDB/Postgres locales. La suite completa con MariaDB la corre el CI del PR.
- Los tests de aceptación de este plan se copian **byte a byte** y ya pasan `pint --test` (comprobado el 3-dic): Pint nunca se corre sin `--test` sobre ellos. Si `pint --test` los rechazara, `bloqueo.md`.
- **Prohibido correr composer** (`install`, `update`, `require`, `dump-autoload`): el `vendor/` y el `composer.lock`
  los deja listos el arquitecto y no cambian en este carril. Si hiciera falta un paquete, `bloqueo.md`.
- Si un test de aceptación resulta imposible de cumplir, `bloqueo.md`
  con el motivo y la salida literal; nunca se edita un test de aceptación para que pase.

## Diagnóstico

1. `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php:51-85` (`primeraRota`): recorre las filas desde `GENESIS` y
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
     CI (`.github/workflows/ci.yml`, línea 69, `DB_CONNECTION: mariadb`, y línea 189 `./vendor/bin/pest` sin ruta). La Tarea 2 agrega un paso que lo corre también con
     PostgreSQL, el motor por omisión de Hefesto.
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
/**
 * @param  iterable<mixed>  $filas  filas ordenadas por secuencia ascendente
 * @param  mixed  $ancla  arreglo, stdClass exacto o null (sin ancla)
 */
public function verificarConAncla(iterable $filas, mixed $ancla): ?RupturaDeBitacora
```
Las PHPDoc de `$filas` y `$ancla` quedan **exactamente** así (nunca más estrechas que `mixed`: PHPStan nivel 8
daría por imposible la rama «de otro tipo»). La regla del ancla vive en **un solo lugar**, que usan
`verificarConAncla` y el escritor:

```php
/** @return array{secuencia: int, hash: string}|null  null = ilegible */
public static function anclaLegible(mixed $ancla): ?array
```
Acepta un arreglo o un `stdClass` exacto con `secuencia` (`is_int($t) && $t >= 0`, o
`is_string($t) && ctype_digit($t) && (string) (int) $t === $t`) y `hash` (64 hex minúsculas); cualquier otra cosa → `null`. `verificarConAncla`
distingue primero «sin ancla» (`$ancla === null`) y después llama a `anclaLegible`.

Reglas, en este orden:
1. Normalizar cada fila: arreglo tal cual; objeto cuya clase es **exactamente** `\stdClass`
   (`get_class($f) === \stdClass::class`) → `(array) $f`; cualquier otra cosa → `null` en su lugar, **sin cortar**.
2. La lista normalizada completa pasa por `primeraRota()` (que devuelve el índice del primer no-arreglo o del primer
   eslabón roto, `CadenaDeBitacora.php:56-58`); si devuelve un índice → `FILA_ROTA` con ese índice. Así el índice
   informado es siempre el menor punto roto.
3. Cada fila `i` (base 0) debe traer `secuencia` igual a `i + 1`: se acepta `is_int($t)`, o
   `is_string($t) && ctype_digit($t) && (string) (int) $t === $t` (sin signo, sin ceros a la izquierda ni desborde: los drivers PDO de MariaDB a veces
   devuelven texto). Si no → `SECUENCIA` con índice `i`. (Esta regla solo se evalúa si la 2 no encontró ruptura.)
4. Si `$ancla !== null` y `CadenaDeBitacora::anclaLegible($ancla)` devuelve `null` → `ANCLA_INVALIDA`.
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
   `tenant_id` y no es `is_string` ni `is_int` → `InvalidArgumentException`; si lo es y
   `(string) $fila['tenant_id'] !== $tenantId` → `InvalidArgumentException`. Si falta alguna clave de
   `CadenaDeBitacora::CAMPOS` (salvo `tenant_id`) → `InvalidArgumentException`.
   Si `$fila` trae `hash_anterior`, `hash` o `secuencia` → `InvalidArgumentException` (los pone el escritor). Si
   trae cualquier otra clave fuera de `CadenaDeBitacora::CAMPOS` → `InvalidArgumentException` (una columna fuera de
   la cadena se podría alterar sin que la verificación lo note; si POS-1 necesita columnas técnicas como `id` o
   `created_at`, las agrega su `$insertar`, a sabiendas). Todo esto **antes de tocar la base**. Luego
   `$fila['tenant_id'] = $tenantId`.
2. `DB::connection($this->conexion)->transaction(...)` (si ya hay una transacción abierta, Laravel anida con
   savepoint: así se une a la del ejecutor de POS-1). Dentro:
   1. crear el ancla si falta con un upsert que no cambia nada de una fila existente:
      `->upsert([['tenant_id' => $tenantId, 'secuencia' => 0, 'hash' => CadenaDeBitacora::GENESIS, 'actualizado_en' => now()]], ['tenant_id'], ['tenant_id'])`.
      **No `insertOrIgnore`:** en MariaDB `INSERT IGNORE` sobre la clave duplicada toma un bloqueo compartido (S);
      dos ventas simultáneas del mismo tenant tendrían S y pedirían X a la vez → interbloqueo (1213). El upsert es
      `ON DUPLICATE KEY UPDATE` (toma X de entrada) en MariaDB y `ON CONFLICT DO UPDATE` (bloquea la fila) en
      Postgres;
   2. **siempre después**, `$leida = …->where('tenant_id', $tenantId)->lockForUpdate()->first();`
   3. `$ancla = CadenaDeBitacora::anclaLegible($leida)`; si es `null` →
      `\RuntimeException('El ancla de la bitácora es ilegible')`. **Nunca** se accede a propiedades de `$leida`
      (es `object|null` para PHPStan). Si `$ancla['secuencia'] === PHP_INT_MAX` →
      `\RuntimeException('La bitácora llegó al máximo de secuencia')`;
   4. `$hash = $this->cadena->hash($ancla['hash'], $fila)`; fila completa = `$fila` + `hash_anterior` = hash del ancla,
      `hash`, `secuencia` = secuencia del ancla + 1 (entero). **La secuencia sale del ancla, nunca de un `count`**;
   5. `$insertar($filaCompleta)`;
   6. comparar-y-fijar: `update(['secuencia' => nueva, 'hash' => $hash, 'actualizado_en' => now()])` con
      `where tenant_id = ? and secuencia = <vieja> and hash = <viejo>`; si las filas afectadas no son exactamente 1
      → `\RuntimeException('El ancla de la bitácora cambió durante la escritura')` (la transacción se revierte,
      el insert incluido);
   7. devolver la fila completa.
3. Cualquier excepción de `hash()` o de `$insertar` se propaga sin atrapar: la transacción se revierte y el ancla no
   avanza.
4. `EscritorDeBitacora.php` no contiene las cadenas `insertOrIgnore` ni `count(` **ni en comentarios** (el comando 6
   lo cobra): la explicación de por qué vive solo en el README.

**e) README del módulo** (`presets/modulos/pos/README.md`). La línea 3 pasa a decir «Reglas del punto de venta y la
tabla de ancla de la bitácora (`pos_bitacora_anclas`); sin Eloquent. Namespace `Hefesto\Modulos\Pos\`.» y la 14
«Tablas de operaciones, modelos, ejecutor de operaciones, terminal y boleta: son POS-1 y siguientes, sobre las piezas
comunes (§1.0).». Además, una sección corta «Bitácora encadenada y ancla» que diga
cómo llama POS-1 a `anexar()` dentro de su transacción, que la verificación se hace con
`verificarConAncla($filasOrdenadasPorSecuencia, $ancla)`, por qué el ancla se crea con upsert y no con
`insertOrIgnore` (interbloqueo de `INSERT IGNORE` en MariaDB), un párrafo **obligatorio** de reintento para POS-1:
`anexar()` puede lanzar `QueryException` o `DeadlockException` por concurrencia legítima (MariaDB 1213, 1205, 1020
con `innodb_snapshot_isolation`; Postgres `lock_timeout` o serialización); dentro de una transacción ya abierta
Laravel no reintenta, así que el ejecutor reintenta la **transacción completa** en el nivel externo
(`DB::transaction($cb, attempts: N)`), nunca solo la llamada a `anexar()`, y tras un fallo no reutiliza la fila
devuelta; un párrafo **obligatorio** de límite: «`verificarConAncla` no distingue un tenant sin operaciones de uno al que se le
borraron todas las filas y el ancla»; un párrafo **obligatorio** de origen del tenant: «`$tenantId` sale del contexto de tenant del servidor
(sesión o identidad autenticada), nunca de un parámetro del request ni del payload»; que la serialización real
depende del bloqueo de fila de
MariaDB/Postgres (en SQLite no hay escritores concurrentes), el límite del punto 7 del Diagnóstico y un párrafo
**obligatorio**: la migración `database/migrations/0001_create_pos_bitacora_anclas_table.php` no se registra sola
(el módulo no usa `loadMigrationsFrom`); POS-1 la publica o la registra al integrar el módulo.

**f) Autoload del módulo al cargar los tests.**
- `tests/Generador/Modulos/Pos/Arranque.php`:
  - método nuevo `public static function registrarAutoloadDelModulo(): void`, idempotente (bandera estática propia),
    que registra **solo** `Hefesto\Modulos\Pos\` → `dirname(__DIR__, 4).'/presets/modulos/pos/src'`, con
    `/** @var ClassLoader $loader */ $loader = require dirname(__DIR__, 4).'/vendor/autoload.php';` (como hoy en
    `Arranque.php:33-34`); `registrarAutoload()` obtiene el loader con la misma expresión;
  - `registrarAutoload()` (los paquetes `Hefesto\Chile|Core|Crypto|StateMachine` de `hefesto/php`) deja de usar
    `base_path()` (rutas con `dirname(__DIR__, 4)`, como `Tests\Generador\Modulos\Conciliacion\Arranque` en
    `0d60f6ef`), llama a `registrarAutoloadDelModulo()` y sigue llamándose **solo** desde `preparar()`: así los tests
    de Feature, que viajan al proyecto generado, no ven `hefesto/php` (`PaqueteDelNucleoNoViajaTest`).
- `tests/Pest.php`: el principio del archivo queda **exactamente** así (el resto, desde el bloque
  «Test Case», sin cambios):
  ```php
  <?php

  use Tests\Generador\Modulos\Pos\Arranque as ArranquePos;
  use Tests\TestCase;

  // Los datasets de los tests del POS usan constantes de sus clases y Pest los evalúa al CARGAR el archivo:
  // el PSR-4 del módulo tiene que estar registrado antes. En un proyecto generado tests/Generador no viaja
  // y class_exists() da falso.
  if (class_exists(ArranquePos::class)) {
      ArranquePos::registrarAutoloadDelModulo();
  }
  ```
- El docblock de `Arranque` (`tests/Generador/Modulos/Pos/Arranque.php:18-19`, «Este carril no tiene tablas…»)
  se actualiza: los tests del ancla crean sus tablas en su `beforeEach` y las borran en su `afterEach`.

### Test de aceptación 1 — `tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php` (copiar byte a byte)

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\EscritorDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\RupturaDeBitacora;
use Illuminate\Database\Events\TransactionBeginning;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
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
    DB::disableQueryLog();
    DB::flushQueryLog();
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

    expect($intento)->toThrow(RuntimeException::class, 'cambió durante la escritura')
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
    $transacciones = 0;
    Event::listen(TransactionBeginning::class, function () use (&$transacciones): void {
        $transacciones++;
    });
    DB::enableQueryLog();
    DB::flushQueryLog();

    expect($intento)->toThrow(InvalidArgumentException::class)
        ->and(DB::getQueryLog())->toBe([])
        ->and($transacciones)->toBe(0)
        ->and(DB::table('pos_bitacora_anclas')->count())->toBe(0)
        ->and(DB::table(ANCLA_TABLA_PRUEBA)->count())->toBe(0);
})->with([
    'tenant distinto' => ['T1', ['tenant_id' => 'T2']],
    'tenant vacio' => ['', ['tenant_id' => '']],
    'tenant largo' => [str_repeat('x', 65), ['tenant_id' => str_repeat('x', 65)]],
    'hash puesto' => ['T1', ['hash' => str_repeat('a', 64)]],
    'hash anterior puesto' => ['T1', ['hash_anterior' => CadenaDeBitacora::GENESIS]],
    'secuencia puesta' => ['T1', ['secuencia' => 1]],
    'campo fuera de la cadena' => ['T1', ['detalle' => 'x']],
    'tenant no escalar' => ['T1', ['tenant_id' => ['T1']]],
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

it('dentro de una transaccion externa que se revierte no queda ni la fila ni el ancla', function () {
    anclaAnexar();
    $antes = anclaDe();
    try {
        DB::transaction(function (): void {
            anclaAnexar(cambios: ['objeto_id' => 'V2']);
            throw new LogicException('falla del ejecutor');
        });
    } catch (LogicException) {
    }

    expect(DB::table(ANCLA_TABLA_PRUEBA)->count())->toBe(1)
        ->and(anclaDe())->toEqual($antes)
        ->and(anclaVerificar())->toBeNull();
});

it('rechaza una fila a la que le falta un campo de la cadena, sin tocar la base', function () {
    $fila = anclaFila();
    unset($fila['monto']);
    $transacciones = 0;
    Event::listen(TransactionBeginning::class, function () use (&$transacciones): void {
        $transacciones++;
    });
    DB::enableQueryLog();
    DB::flushQueryLog();

    expect(fn () => (new EscritorDeBitacora)->anexar('T1', $fila, function (array $fila): void {
        DB::table(ANCLA_TABLA_PRUEBA)->insert($fila);
    }))->toThrow(InvalidArgumentException::class)
        ->and(DB::getQueryLog())->toBe([])
        ->and($transacciones)->toBe(0);
});

it('un ancla ilegible o en el maximo detiene la escritura sin escribir nada', function (array $ancla, string $mensaje) {
    DB::table('pos_bitacora_anclas')->insert(['tenant_id' => 'T1', 'actualizado_en' => now()] + $ancla);
    $antes = anclaDe();

    expect(fn () => anclaAnexar())->toThrow(RuntimeException::class, $mensaje)
        ->and(DB::table(ANCLA_TABLA_PRUEBA)->count())->toBe(0)
        ->and(anclaDe())->toEqual($antes);
})->with([
    'hash ilegible' => [['secuencia' => 1, 'hash' => 'no-es-hash'], 'ilegible'],
    'secuencia en el maximo' => [['secuencia' => PHP_INT_MAX, 'hash' => CadenaDeBitacora::GENESIS], 'máximo de secuencia'],
]);

/** @return list<array<string, mixed>> */
function anclaCadenaPura(int $n): array
{
    $cadena = new CadenaDeBitacora;
    $anterior = CadenaDeBitacora::GENESIS;
    $filas = [];
    foreach (range(1, $n) as $i) {
        $fila = anclaFila(['objeto_id' => "V{$i}"]);
        $fila['hash_anterior'] = $anterior;
        $fila['hash'] = $anterior = $cadena->hash($anterior, $fila);
        $fila['secuencia'] = $i;
        $filas[] = $fila;
    }

    return $filas;
}

it('acepta secuencias como texto canonico y rechaza las demas formas', function (array $secuencias, mixed $anclaSecuencia, ?string $tipo) {
    $filas = anclaCadenaPura(count($secuencias));
    foreach ($secuencias as $i => $secuencia) {
        $filas[$i]['secuencia'] = $secuencia;
    }
    $ancla = ['secuencia' => $anclaSecuencia, 'hash' => $filas[array_key_last($filas)]['hash']];

    expect((new CadenaDeBitacora)->verificarConAncla($filas, $ancla)?->tipo)->toBe($tipo);
})->with([
    'enteros' => [[1, 2], 2, null],
    'texto canonico' => [['1', '2'], '2', null],
    'cero a la izquierda' => [[1, '02'], 2, RupturaDeBitacora::SECUENCIA],
    'decimal' => [[1, '2.0'], 2, RupturaDeBitacora::SECUENCIA],
    'negativa' => [[-1], 1, RupturaDeBitacora::SECUENCIA],
    'ancla negativa' => [[1], -1, RupturaDeBitacora::ANCLA_INVALIDA],
    'ancla con cero a la izquierda' => [[1], '01', RupturaDeBitacora::ANCLA_INVALIDA],
    'ancla desbordada' => [[1], '99999999999999999999', RupturaDeBitacora::ANCLA_INVALIDA],
    'ancla negativa como texto' => [[1], '-1', RupturaDeBitacora::ANCLA_INVALIDA],
    'secuencia negativa como texto' => [['-1'], 1, RupturaDeBitacora::SECUENCIA],
]);

it('una tabla vacia cuadra solo con un ancla en cero y GENESIS', function () {
    $cadena = new CadenaDeBitacora;

    expect($cadena->verificarConAncla([], ['secuencia' => 0, 'hash' => str_repeat('a', 64)])?->tipo)
        ->toBe(RupturaDeBitacora::NO_CUADRA_CON_ANCLA)
        ->and($cadena->verificarConAncla([], ['secuencia' => 0, 'hash' => CadenaDeBitacora::GENESIS]))->toBeNull();
});
```

### Test de aceptación 2 — `tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php` (copiar byte a byte)

Prueba que la segunda conexión espera en el upsert/bloqueo del ancla y no bifurca la cadena (no el índice único: no debe llegar a su `$insertar`). No prueba que haga falta `lockForUpdate()`: eso lo cobra el comando 6. **Se salta en SQLite** fuera del CI (local) y corre en el CI con MariaDB; en CI con otro
motor falla en vez de omitirse (misma regla que `seOmitePorHerramientaAusente`, `tests/Pest.php:58-71`).

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\EscritorDeBitacora;
use Illuminate\Database\QueryException;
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
    $llegoAlInsertar = false;
    (new EscritorDeBitacora)->anexar('T1', concurrenciaFila('V1'), function (array $fila) use ($insertarEn, &$bloqueada, &$llegoAlInsertar): void {
        $insertarEn(null)($fila);
        try {
            (new EscritorDeBitacora(conexion: 'pos_segunda'))->anexar('T1', concurrenciaFila('V2'), function (array $fila) use ($insertarEn, &$llegoAlInsertar): void {
                $llegoAlInsertar = true;
                $insertarEn('pos_segunda')($fila);
            });
            $bloqueada = false;
        } catch (QueryException $e) {
            $bloqueada = ($e->errorInfo[1] ?? null) === 1205 || ($e->errorInfo[0] ?? null) === '55P03';
        }
    });

    $despues = (new EscritorDeBitacora(conexion: 'pos_segunda'))->anexar('T1', concurrenciaFila('V2'), $insertarEn('pos_segunda'));

    $filas = DB::table(CONCURRENCIA_TABLA)->where('tenant_id', 'T1')->orderBy('secuencia')
        ->get([...CadenaDeBitacora::CAMPOS, 'secuencia', 'hash_anterior', 'hash'])->all();
    $ancla = DB::table('pos_bitacora_anclas')->where('tenant_id', 'T1')->first(['secuencia', 'hash']);

    expect($bloqueada)->toBeTrue()
        ->and($llegoAlInsertar)->toBeFalse()
        ->and($despues['secuencia'])->toBe(3)
        ->and(array_map(fn ($f) => (int) $f->secuencia, $filas))->toBe([1, 2, 3])
        ->and((new CadenaDeBitacora)->verificarConAncla($filas, $ancla))->toBeNull();
})->group('requiere-bloqueo-de-fila');
```

### Comandos (uno a la vez, en este orden)

Antes de todo: 0. Rama activa: `bash $S/verificar.sh pos-bitacora-ancla-r2 1 'test "$(git rev-parse --abbrev-ref HEAD)" = feature/pos-bitacora-ancla-r2'`
   (si da distinto de 0: `git switch feature/pos-bitacora-ancla-r2` y se repite el comando literal; nunca commitear
   con HEAD separado).

Antes del código, con los dos tests de aceptación ya escritos (incluido el `->group(...)`) y nada más:

1. Rojo: `bash $S/verificar.sh pos-bitacora-ancla-r2 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php --fail-on-skipped --fail-on-incomplete'`
   (falla: no existen la migración, las clases ni el autoload al cargar; cualquier salida distinta de 0, 90 y 91 es
   un rojo válido, incluida la 255 de un error fatal; se anota en `reporte.md` la salida y la primera línea del error).

Después del código (a–f):

2. Verde: `bash $S/verificar.sh pos-bitacora-ancla-r2 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php --fail-on-skipped --fail-on-incomplete'`
3. Salto declarado (el único): `bash $S/verificar.sh pos-bitacora-ancla-r2 1 'j=$(mktemp) && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php --fail-on-incomplete --log-junit "$j"; r=$?; l=$(grep -m1 -o "<testsuite [^>]*>" "$j"); printf "%s\n" "$l"; s=$r; for a in "tests=\"1\"" "assertions=\"0\"" "errors=\"0\"" "failures=\"0\"" "skipped=\"1\""; do printf "%s" "$l" | grep -qF "$a" || s=1; done; rm -f "$j"; exit "$s"'`
   (pasa solo si Pest sale 0 y el JUnit dice exactamente 1 test, 0 aserciones, 0 errores, 0 fallos y 1 salto).
4. Lo existente sigue verde: `bash $S/verificar.sh pos-bitacora-ancla-r2 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php --fail-on-skipped --fail-on-incomplete'`
5. Alcance (después del commit de la tarea): `bash $S/verificar.sh pos-bitacora-ancla-r2 1 'test "$(git diff --name-only 7e7e74fb HEAD -- . ":!.superpowers" | LC_ALL=C sort | paste -sd,)" = "presets/modulos/pos/README.md,presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php,presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php,presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php,presets/modulos/pos/src/Seguridad/RupturaDeBitacora.php,tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php,tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php,tests/Generador/Modulos/Pos/Arranque.php,tests/Pest.php"'`

6. Criterios (después del commit de la tarea): `bash $S/verificar.sh pos-bitacora-ancla-r2 1 'test -z "$(git diff 7e7e74fb HEAD -- presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php | grep -E "^-[^-]")" && ! grep -nE "insertOrIgnore|count\(" presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php && ! grep -rln "DB::" presets/modulos/pos/src --include=*.php | grep -v "/EscritorDeBitacora.php$" && grep -qE -- "->upsert\(\s*\[" presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php && grep -qE -- "->lockForUpdate\(\)\s*->first\(" presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php && ! grep -n "base_path(" tests/Generador/Modulos/Pos/Arranque.php && grep -q "attempts" presets/modulos/pos/README.md && grep -q "nunca de un parámetro" presets/modulos/pos/README.md && grep -q "no distingue un tenant sin operaciones" presets/modulos/pos/README.md && grep -q "0001_create_pos_bitacora_anclas_table" presets/modulos/pos/README.md && grep -q "registrarAutoloadDelModulo" tests/Pest.php && python3 /home/cesar/Dev/reports/personal/herramientas/tests-del-plan.py /home/cesar/.local/state/minimax-arquitecto/hefesto-pos-ancla-f2caf9718081/pos-bitacora-ancla-r2/plan.md tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php'`
   (cobra: `CadenaDeBitacora.php` solo agrega líneas; sin `insertOrIgnore` ni `count(` en el escritor; `DB::` solo
   en el escritor; upsert y `lockForUpdate()` presentes; `Arranque.php` sin `base_path(`; el README trae el contrato
   de reintento; los dos tests idénticos al plan sellado).

**Criterios:** los tests de aceptación sin modificar (idénticos al plan); `hash()`, `primeraRota()` y `CAMPOS` sin
cambios (`git diff 7e7e74fb -- presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php` solo agrega líneas); sin
`DB::` fuera de `EscritorDeBitacora`; sin `count()` para calcular la secuencia; `Arranque.php` sin `base_path(`
en `registrarAutoload()`. PHPStan nivel 8 analiza `presets/` (`phpstan.neon:30-37`) y aquí no se corre (regla del
2-dic): `verificarConAncla` con la PHPDoc exactamente como en (c); `anclaLegible` con la firma y la PHPDoc de (c); `anexar` con `@return array<string, mixed>`; y ninguna llamada a método,
propiedad u offset sobre `mixed` sin un `is_*`/`instanceof` antes.

## Tarea 2 — el test de concurrencia corre también con PostgreSQL en el CI

### Qué construir

En `.github/workflows/ci.yml`, job `tests`, un paso nuevo **inmediatamente después** del paso `name: Pest`
(el que corre `php -d memory_limit=1G ./vendor/bin/pest`, `ci.yml:181-189`), con este texto exacto (indentación de
6 espacios para el guion, como los demás pasos):

```yaml
      # El ancla de la bitácora del POS (#210) se prueba también en PostgreSQL, el motor por
      # omisión de Hefesto (lógica y bloqueo de fila, que no serializa igual). Va por DB_URL
      # porque phpunit.xml fuerza DB_DATABASE=sistema_test, que en este servicio no existe.
      # tests/Generador no viaja al proyecto generado: ahí este paso no corre.
      - name: Concurrencia del ancla del POS en PostgreSQL
        if: hashFiles('tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php') != ''
        env:
          DB_CONNECTION: pgsql
          DB_URL: pgsql://sistema:${{ env.PORTABILIDAD_PGSQL_PASSWORD }}@127.0.0.1:5432/sistema_portabilidad_test
        run: php -d memory_limit=1G ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php --fail-on-skipped --fail-on-incomplete
```

Nada más cambia en `ci.yml`. El paso no coincide con ningún anclaje de `tools/aplicar-motor-db.php` (líneas 269-286) (esos
buscan `DB_CONNECTION: mariadb` con 6 espacios y los bloques de servicio): `MotorPostgresTest` lo comprueba.

### Test de aceptación 3 — `tests/Generador/CiAnclaDelPosEnPostgresTest.php` (copiar byte a byte)

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

it('el job tests de ci.yml corre la concurrencia del ancla del POS tambien en PostgreSQL, despues de Pest', function () {
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    $job = $workflow['jobs']['tests'] ?? [];
    $pasos = array_values($job['steps'] ?? []);
    $indicePest = $indicePg = null;
    foreach ($pasos as $indice => $paso) {
        $run = (string) ($paso['run'] ?? '');
        if ($indicePest === null && str_contains($run, 'vendor/bin/pest') && ! str_contains($run, 'AnclaDeBitacoraConcurrenciaTest')) {
            $indicePest = $indice;
        }
        if (str_contains($run, 'tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php') && str_contains($run, 'tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php')) {
            $indicePg = $indice;
        }
    }

    expect($indicePest)->not->toBeNull('el job tests no corre Pest')
        ->and($indicePg)->not->toBeNull('el job tests no corre AnclaDeBitacoraConcurrenciaTest contra PostgreSQL')
        ->and($indicePg)->toBe((int) $indicePest + 1, 'el paso de PostgreSQL va inmediatamente despues de Pest');

    $paso = $pasos[$indicePg];
    $baseDelServicio = (string) ($job['services']['postgres']['env']['POSTGRES_DB'] ?? '');

    expect($baseDelServicio)->not->toBe('')
        ->and($paso['env']['DB_CONNECTION'] ?? null)->toBe('pgsql')
        ->and((string) ($paso['env']['DB_URL'] ?? ''))->toBe('pgsql://sistema:${{ env.PORTABILIDAD_PGSQL_PASSWORD }}@127.0.0.1:5432/'.$baseDelServicio)
        ->and(trim((string) $paso['run']))->toBe('php -d memory_limit=1G ./vendor/bin/pest tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php --fail-on-skipped --fail-on-incomplete')
        ->and($paso['continue-on-error'] ?? false)->toBeFalse()
        ->and((string) ($paso['if'] ?? ''))->toBe("hashFiles('tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php') != ''")
        ->and($job['env']['PORTABILIDAD_PGSQL_PASSWORD'] ?? null)->not->toBeNull();
});
```

### Comandos (uno a la vez, en este orden)

0. Rama activa: `bash $S/verificar.sh pos-bitacora-ancla-r2 2 'test "$(git rev-parse --abbrev-ref HEAD)" = feature/pos-bitacora-ancla-r2'`
1. Rojo (con el test escrito y `ci.yml` sin tocar): `bash $S/verificar.sh pos-bitacora-ancla-r2 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/CiAnclaDelPosEnPostgresTest.php --fail-on-skipped --fail-on-incomplete'`
   (cualquier salida distinta de 0, 90 y 91 es rojo válido; se anota en `reporte.md`).
2. Verde: `bash $S/verificar.sh pos-bitacora-ancla-r2 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/CiAnclaDelPosEnPostgresTest.php --fail-on-skipped --fail-on-incomplete'`
3. Los tests que leen `ci.yml` o lo transforman siguen verdes: `bash $S/verificar.sh pos-bitacora-ancla-r2 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/CiDelNucleoTest.php tests/Generador/MotorPostgresTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Generador/Nucleo/ExclusionesTest.php --fail-on-skipped --fail-on-incomplete'`
4. Test idéntico al plan sellado: `bash $S/verificar.sh pos-bitacora-ancla-r2 2 'python3 /home/cesar/Dev/reports/personal/herramientas/tests-del-plan.py /home/cesar/.local/state/minimax-arquitecto/hefesto-pos-ancla-f2caf9718081/pos-bitacora-ancla-r2/plan.md tests/Generador/CiAnclaDelPosEnPostgresTest.php'`
5. `ci.yml` solo agrega las 10 líneas no vacías del bloque: `bash $S/verificar.sh pos-bitacora-ancla-r2 2 'test -z "$(git diff 7e7e74fb HEAD -- .github/workflows/ci.yml | grep -E "^-[^-]")" && test "$(git diff 7e7e74fb HEAD -- .github/workflows/ci.yml | grep -cE "^\+[^+]")" -eq 10'`
6. Alcance (después del commit de la tarea): `bash $S/verificar.sh pos-bitacora-ancla-r2 2 'test "$(git diff --name-only 7e7e74fb HEAD -- . ":!.superpowers" | LC_ALL=C sort | paste -sd,)" = ".github/workflows/ci.yml,presets/modulos/pos/README.md,presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php,presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php,presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php,presets/modulos/pos/src/Seguridad/RupturaDeBitacora.php,tests/Generador/CiAnclaDelPosEnPostgresTest.php,tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php,tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php,tests/Generador/Modulos/Pos/Arranque.php,tests/Pest.php"'`

## Verificación final

El constructor, cada uno con `bash $S/verificar.sh pos-bitacora-ancla-r2 final '<comando>'`, en este orden y en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-bitacora-ancla-r2 -- ./vendor/bin/pest tests/Generador/Modulos/Pos tests/Generador/CiAnclaDelPosEnPostgresTest.php --exclude-group=requiere-bloqueo-de-fila --fail-on-skipped --fail-on-incomplete`
2. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos tests/Generador/CiAnclaDelPosEnPostgresTest.php tests/Pest.php`
3. `~/bin/carga-segura pos-bitacora-ancla-r2 -- red-team-fuzzer .`
4. `~/bin/carga-segura pos-bitacora-ancla-r2 -- universal-pattern-detector --with-semgrep .`

Escáner con salida 1 = hallazgo alto: se corrige con un commit acotado y se repiten el verde de la tarea afectada y
el comando literal del escáner. Pint distinto de 0: `./vendor/bin/pint` solo sobre los archivos que **no** son tests de
aceptación, commit acotado de estilo y se repite el comando literal 2; si el que falla es un test de aceptación,
`bloqueo.md`.

**Remota (la registra el ARQUITECTO, no el constructor)**, después de empujar la rama y abrir el PR `P` **a `develop`**
(solo cuando #196 y endurecer ya entraron: `ci.yml:10-11` dispara el CI solo en PR a `main`/`develop`, así que un
PR a la rama de endurecer no correría ningún check) y solo cuando Actions de la cuenta personal vuelva a
tener billing. `P` se reemplaza por el número del PR:

5. `bash $S/verificar.sh pos-bitacora-ancla-r2 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"; do test "$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
   Jobs obligatorios en `pass` por nombre exacto (los 6 del scaffold): `Pint + Pest` (`ci.yml`, job `tests`: corre
   Pest con MariaDB y el paso nuevo de PostgreSQL de la Tarea 2, así que cubre los dos motores), `Proyecto generado
   (mariadb, stan + test)` y `Proyecto generado (postgres, stan + test)` (`generador.yml`), `Secretos (gitleaks)` y
   `Trivy (vulnerabilidades)` (`ci.yml`) y `Política de workflows` (`supply-chain.yml`). «skipping» solo se acepta,
   declarado, en `Firma Cosign keyless` y `Provenance y attestation SBOM` (`supply-chain.yml`): firman y atestan
   artefactos publicados y no corren en un PR.

Si el CI falla en PHPStan o en Pint completo, el arquitecto pide una ronda: commit acotado y se repiten los verdes
locales de la tarea afectada y el final 1.

Además, antes de pedir el merge, el arquitecto saca del log del job `tests` (`gh run view <id> --log`) la línea del
test de concurrencia en **passed** en el paso «Pest» (MariaDB) y en el paso «Concurrencia del ancla del POS en
PostgreSQL», y las pega en el pedido.

## Fuera de alcance

- (Nota del arquitecto, 3-dic) La sexta crítica objetó que el HEAD del worktree está separado en `7e7e74fb`: es
  efecto del propio sellado (se sella desde la base y se vuelve a la rama); el constructor arranca en
  `feature/pos-bitacora-ancla-r2` y el comando 0 lo cobra.
- Quitar de `tests/Pest.php` la referencia a `Tests\Generador\…` en los proyectos generados:
  `tools/quitar-lo-del-generador.php` solo procesa marcadores `#` de `phpstan.neon`, no `tests/Pest.php`; el
  `class_exists` deja la línea inofensiva en el proyecto generado (comprobado por el arquitecto el 3-dic).
- La tabla `pos_operaciones`, su migración y el `EjecutorDeOperaciones` (POS-1, dev-6d).
- Publicar el ancla fuera de la base (outbox → almacenamiento de solo anexar o sello de tiempo externo): decisión
  pendiente del issue #210, documentada como límite en el README.
- Cambiar `hash()`, `primeraRota()`, `CAMPOS` o la forma canónica del hash.
- Comandos de auditoría, rutas HTTP, vistas o paneles que llamen a `verificarConAncla`.
- `composer.json`, `phpunit.xml`, `phpstan.neon`, `composer update`, `.env*`, push, PR, tags.
- `.github/workflows/*` salvo el único paso de la Tarea 2 en `ci.yml`.
- Registrar la migración del módulo en la aplicación generada (POS-1).
- Crear un `.env` en el worktree para quitar el aviso de `file_get_contents(.env)` de los tests.

PLAN_LISTO
