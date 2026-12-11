# Plan graduar-g5 — `scaffold graduar --motor=mariadb`: copia transformadora Postgres→MariaDB, volcado `mariadb-dump` y compuerta en el motor de destino

Worktree `~/ai-worktrees/hefesto-graduar-g5` · rama `feature/graduar-g5` · base: `feature/graduar` **con G4 ya integrado**
(hoy `feature/graduar` está en 012a646 con G1+G2+G3; G4 vive en `feature/graduar-g4` @ 162f668, árbol limpio, con la
primera aprobación y esperando la segunda: **no crear la rama antes de que G4 entre**). Las líneas de este plan son las
de `feature/graduar-g4` @ 162f668 (re-comprobadas el 29-nov por el arquitecto sustituto),
que es como quedará la base; si al crear la rama una firma o línea difiere, el constructor ajusta solo los nombres (no
la semántica) y lo anota en el commit de la tarea.
Spec: `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` (§0 D1 y alcance 3-4, §4.1, §6.2.1, §6.3, §6.4, §10 carril G5).
MariaDB es **opcional** (D1): nada de este carril cambia el camino por omisión `--motor=postgres`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- `--motor=mariadb` se acepta (`generador/Consola/ComandoGraduar.php:102`, `MOTORES` `:51`) y entra a la identidad del
  estado (`generador/Graduar/IdentidadDeGraduacion.php:64`), pero **ningún paso sabe de MariaDB**:
  - `ComandoGraduar::pasosPorOmision(string $modo)` (`:84-98`) no mira el motor; el corredor se arma en `:126` solo con el modo.
  - `PasoCopiaVerificacion` (`generador/Graduar/Datos/PasoCopiaVerificacion.php:71-99`) **no mira `$ctx->motor`**: con
    `--motor=mariadb` hoy copiaría Postgres→Postgres y registraría una verificación que no es la del motor pedido.
    Todo su SQL es de Postgres: `TRUNCATE … RESTART IDENTITY CASCADE` (`:214`), `session_replication_role` (`:222`),
    `OVERRIDING SYSTEM VALUE` (`:258`), `pg_get_serial_sequence`/`setval` (`:325-335`), `md5(ROW(…)::text)` (`:393`).
  - `PasoVolcadoCorte` rechaza explícito: `Postgres→MariaDB es del carril G5: no soportado todavía`
    (`generador/Graduar/Datos/PasoVolcadoCorte.php:51-53`) y fija `formato: pg_dump -Fc`, `motor_destino: postgres` (`:89-91`).
  - `Conteos::de` y `Conteos::identificador` citan con `"public".` y comillas dobles (`generador/Graduar/Datos/Conteos.php:22,31`):
    no sirven contra MariaDB (comillas invertidas, sin esquema).
  - `EsquemaPostgres::columnas` (`generador/Graduar/Datos/EsquemaPostgres.php:57-83`) devuelve `data_type` pero no
    `udt_name`: una columna `USER-DEFINED` no se puede distinguir (`citext`, `vector`, un enum).
  - `PasoCifradoAge` (G4) **fija** `'formato' => 'pg_dump -Fc'` (`generador/Graduar/Corte/PasoCifradoAge.php:196`) y pone
    `motor_destino => $ctx->motor` (`:198`) aunque el volcado venga de otro formato: con `--motor=mariadb` y un volcado
    `pg_dump -Fc` hoy emitiría una pareja incoherente. `volcadoDeCorte()` (`:223-243`) no lee `formato`.
    **Dependencia declarada con G4:** este carril toca solo esas líneas y `volcadoDeCorte()`; si la segunda revisión de
    G4 cambia `PasoCifradoAge.php`, el constructor rebasa y re-ubica las líneas sin cambiar la semántica.
  - La compuerta (G3) es solo Postgres: `'DB_CONNECTION' => 'pgsql'` (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:26`)
    y `UrlLocal::desde` rechaza lo que no sea `postgres://` (`generador/Graduar/Compuerta/UrlLocal.php:39-41`, puerto por
    omisión 5432 en `:68`). Con `--motor=mariadb` nunca habría `compuerta_e2e` ni, por lo tanto, un `aprobado`.
- El contrato ya admite el destino: `GraduacionJson::FORMATOS_VOLCADO = ['pg_dump -Fc', 'mariadb-dump']`
  (`generador/Graduar/GraduacionJson.php:42`) y `motor_destino` (`ValidadorDeGraduacion.php:230-233`,
  `schemas/graduacion/v1.schema.json:178-183`), pero **nada ata el formato al motor**: un documento con
  `formato: pg_dump -Fc` y `motor_destino: mariadb` valida (`ValidadorDeGraduacion::erroresDeVolcado`, `:208-250`).
- `MigracionesPortablesTest` (`tests/Feature/MigracionesPortablesTest.php`) arma su conexión desde
  `PORTABILIDAD_MARIADB_{HOST,PORT,DATABASE,USERNAME,PASSWORD}` (`:41-67`), exige que la base termine en `_test` (`:99`),
  corre `migrate:fresh` + `migrate:reset` y **se salta** si no hay host (`:93-96`): un 0 de Pest no prueba que corrió.
  Tiene que ir en una base propia, distinta de la de la suite (docblock `:17-20`).
- Laravel resuelve el driver desde el esquema de `DB_URL`: `mariadb://` no tiene alias y pasa tal cual como driver
  `mariadb` (`vendor/laravel/framework/src/Illuminate/Support/ConfigurationUrlParser.php:17-27,96`); `mysql://` daría el
  driver `mysql`, que no es el del scaffold (`config/database.php:26`). Por eso este carril exige `mariadb://`.
- §6.4 pide `tools/graduar/equivalencias-pg-mariadb.json`. En la v1 (D2) el esquema de destino **no se traduce**: lo
  crean las migraciones Laravel del MVP corridas en MariaDB. La tabla de este carril es de **tipos de columna para copiar
  datos**; la parte de DDL de §4.1/§6.4 (índices GIN, parciales, CHECK con regex POSIX) es de la v2 (MVP Supabase-puro).
- **Comprobado en el Xeon el 29-nov** (MariaDB 11.8.9 de `mariadb:11` —la del `docker-compose.yml:104`— y Postgres 17,
  PDO con `ATTR_STRINGIFY_FETCHES=false`, imagen `hefesto-scaffold-app:release-20261122` con PHP 8.5.13, `pdo_pgsql`,
  `pdo_mysql`, `mariadb-dump` 11.8.10 y `pg_dump` 18.7; **el PHP del host no tiene `pdo_pgsql`**):
  - Postgres devuelve `boolean` como `bool` (MariaDB `tinyint(1)` → `int`); `character(5)` relleno con espacios
    (`'ab   '`; MariaDB devuelve `'ab'`); `timestamptz` como `2026-01-01 13:00:00.123456+00` con la sesión en UTC
    (MariaDB `timestamp(6)` con `time_zone='+00:00'` → `2026-01-01 13:00:00.123456`); `bytea` como recurso; `uuid` en
    minúsculas en los dos; `numeric(10,2)` `'10.50'` en los dos; `real`/`double precision` como `float`; `jsonb`
    normalizado (`{"a": [1, 2.0, 100], "b": 1}`) y `json` tal cual, y MariaDB devuelve **el mismo texto** que se insertó;
    `inet` `'192.168.1.10'` y `macaddr` como texto; un arreglo llega con `data_type = ARRAY`.
  - Con `utf8mb4_unicode_ci`, insertar `'ana'` donde ya está `'Ana'` en una columna única da SQLSTATE `23000`, código
    `1062`, y **el mensaje trae el valor** (`Duplicate entry 'ana' for key 'v'`): el mensaje de PDO no puede salir.
  - `TRUNCATE` de una tabla referida por una FK falla (`42000`/`1701`) salvo con `SET FOREIGN_KEY_CHECKS=0`; con
    `FOREIGN_KEY_CHECKS=0` un huérfano **entra**: las FK hay que comprobarlas después con una consulta.
  - `information_schema.columns.EXTRA` de una columna generada es `VIRTUAL GENERATED` / `STORED GENERATED`.
  - `SET SESSION sql_log_bin = 0` exige privilegio (`42000`/`1227`) y `SELECT @@log_bin` devuelve `0` en la imagen: el
    binlog no se puede apagar por sesión; se **comprueba**.
  - `mariadb-dump` toma la clave de `MYSQL_PWD` (nunca por argumento), sale `2` con clave mala, escribe un aviso de TLS
    en **stderr** y con `--no-create-info --single-transaction --skip-triggers --no-tablespaces --complete-insert
    --hex-blob --skip-comments --skip-dump-date --default-character-set=utf8mb4 --ignore-table=<base>.<tabla>` deja solo
    `INSERT` de las tablas no ignoradas, con `SET TIME_ZONE='+00:00'` y `FOREIGN_KEY_CHECKS=0` en la cabecera.
  - Los tres SQL de fixture de §Preparación cargan sin error en los dos motores.
- PHP 8.5 marca obsoletas las constantes `PDO::MYSQL_ATTR_*`; el `composer.json:15` exige `^8.4`, donde ya existen
  `Pdo\Mysql::ATTR_*`: se usan esas.
- El candado de G2 solo mira `generador/Graduar/Datos/*.php` (`tests/Generador/Graduar/Datos/SinFugasEnDatosTest.php:11`,
  `glob` sin recursión): una subcarpeta nueva queda sin vigilar si no trae su propio candado.
- `compuerta_e2e.suites` es una lista libre de strings (`schemas/graduacion/v1.schema.json:218-223`): se puede sumar una suite.
- `tools/aplicar-motor-db.php:44-47` solo convierte MariaDB→Postgres. El repo del MVP **queda** con su compose y su CI
  en Postgres: en la v1 graduar no regenera código (§10) y el motor de producción lo pone la isla de desplegar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No uno nuevo.** Se reutiliza el **Command** `Paso` de G1.
  - Se consideró **Strategy** (o **Template Method**) sobre «motor de destino» para unificar `PasoCopiaVerificacion` (G2)
    con la copia a MariaDB: el esqueleto es el mismo (comprobar esquema, vaciar, copiar por lotes, verificar). Se
    **descarta**: obligaría a reescribir una clase de datos personales ya revisada y aprobada para sostener un motor
    opcional, hay dos motores y ningún tercero previsto, y casi todos los pasos difieren de verdad (vaciado, secuencias,
    suma de control, conversión de valores). La parte común que sí se repite **dentro** de este carril —la copia sirve a
    la verificación y al corte— se resuelve con una sola clase colaboradora (`CopiadorAMariaDb`) a la que se le pasa o no
    un anonimizador; no es una jerarquía.
  - La elección de pasos por motor es un `match` en el método estático que ya existe (`pasosPorOmision`), no una Factory.
  - `Clase` es un `enum` con un `match` por conversión: doce casos cerrados, sin comportamiento que varíe en ejecución.

## Contrato (nombres exactos)

Código nuevo en `generador/Graduar/Datos/MariaDb/` (namespace `Generador\Graduar\Datos\MariaDb`; todo `final`,
`declare(strict_types=1)`). Tests en `tests/Generador/Graduar/Datos/MariaDb/`. Fixtures en
`tests/Generador/fixtures/graduar-mariadb/`.

### Variables de entorno (solo por entorno, nunca por argumento ni archivo versionado)

| Variable | Cuándo | Reglas |
|---|---|---|
| `GRADUAR_ORIGEN_URL` | siempre | `postgres://` de solo lectura (G2, sin cambios) |
| `GRADUAR_VERIFICACION_URL` | `--motor=mariadb` | `mariadb://`; la base termina en `_verificacion` o `_test`; la compuerta además exige que sea local |
| `GRADUAR_WCAG_DB_URL` | `--motor=mariadb` | `mariadb://` local, base `_test` (compuerta) |
| `GRADUAR_PORTABILIDAD_DB_URL` | `--motor=mariadb` | `mariadb://` local, base `_test`, distinta de las otras dos (compuerta) |
| `GRADUAR_CORTE_MARIADB_URL` | `--motor=mariadb --modo=corte` | `mariadb://` **local**, base termina en `_corte`: la base de paso |
| `GRADUAR_MARIADB_DUMP` | opcional | ruta de `mariadb-dump` si no está en el PATH |

Las bases de MariaDB las prepara el runbook con las migraciones del MVP (igual que G2 con la de verificación); graduar
solo comprueba que el esquema está. La base de paso del corte se levanta **efímera** (contenedor con el directorio de
datos en `tmpfs`) y se destruye al terminar: recibe datos reales.

### Tipos (`Equivalencias`, `Clase`, `Valor`)

```php
enum Clase: string {
    case Entero = 'entero'; case Booleano = 'booleano'; case Decimal = 'decimal'; case Real = 'real';
    case Doble = 'doble'; case Texto = 'texto'; case Caracter = 'caracter'; case Uuid = 'uuid';
    case Instante = 'instante'; case InstanteUtc = 'instante_utc'; case Json = 'json'; case Binario = 'binario';
}

final class Equivalencias {
    public const string ARCHIVO = __DIR__.'/equivalencias-pg-mariadb.json';
    public static function cargar(?string $ruta = null): self;          // ErrorDeGraduacion si no se lee o no cumple la forma
    public function clase(string $tipoPg, string $udt): ?Clase;         // null = sin equivalente
    public function alternativa(string $tipoPg, string $udt): string;   // el texto de la tabla, o el de omisión
}

final class Valor {
    public static function paraMariaDb(Clase $clase, mixed $valor): int|string|null;   // ErrorDeGraduacion('valor no representable en MariaDB')
    public static function canonico(Clase $clase, mixed $valor): string;               // misma cadena leído de Postgres o de MariaDB
}
```

**`generador/Graduar/Datos/MariaDb/equivalencias-pg-mariadb.json`** (versionado; `generador/` no viaja a los proyectos
generados, por eso no va en `tools/graduar/` como decía §6.4). Contenido exacto:

```json
{
  "version": 1,
  "tipos": {
    "bigint": "entero", "integer": "entero", "smallint": "entero", "boolean": "booleano", "numeric": "decimal",
    "real": "real", "double precision": "doble", "character varying": "texto", "text": "texto", "character": "caracter",
    "uuid": "uuid", "date": "texto", "time without time zone": "texto", "inet": "texto", "macaddr": "texto",
    "timestamp without time zone": "instante", "timestamp with time zone": "instante_utc",
    "json": "json", "jsonb": "json", "bytea": "binario"
  },
  "sin_equivalente": {
    "ARRAY": "tabla hija con una fila por elemento",
    "time with time zone": "guardar la hora en UTC en una columna time",
    "interval": "guardar la duración en segundos en una columna entera",
    "tsvector": "índice FULLTEXT sobre la columna de texto",
    "cidr": "columna de texto con la red y validación en la aplicación",
    "money": "columna decimal con la moneda aparte",
    "xml": "columna de texto",
    "bit": "columna entera", "bit varying": "columna entera"
  },
  "udt_sin_equivalente": {
    "citext": "columna de texto con colación _ci",
    "vector": "columna VECTOR nativa de MariaDB, migrada aparte",
    "geometry": "tipos espaciales de MariaDB, migrados aparte",
    "geography": "tipos espaciales de MariaDB, migrados aparte",
    "hstore": "columna JSON"
  },
  "por_omision": "sin equivalencia declarada en equivalencias-pg-mariadb.json"
}
```

- `cargar`: `version === 1`; `tipos` objeto no vacío cuyos valores son todos casos de `Clase`; `sin_equivalente` y
  `udt_sin_equivalente` objetos de strings no vacíos; `por_omision` string no vacío; ninguna clave está a la vez en
  `tipos` y en `sin_equivalente`. Si no → `ErrorDeGraduacion('la tabla de equivalencias Postgres→MariaDB no sirve')`.
- `clase($tipoPg, $udt)`: `tipos[$tipoPg]` o `null`. `alternativa`: si `$tipoPg === 'USER-DEFINED'`,
  `udt_sin_equivalente[$udt] ?? por_omision`; si no, `sin_equivalente[$tipoPg] ?? por_omision`.
- **`Valor::paraMariaDb`** (`null` → `null` en todas las clases). Un valor que no cumple lanza
  `ErrorDeGraduacion('valor no representable en MariaDB')` — **sin el valor**; el copiador le agrega tabla y columna:

  | Clase | Entrada de Postgres | Sale hacia MariaDB |
  |---|---|---|
  | `Entero` | `int` o cadena de dígitos con signo | el mismo `int`; la cadena, tal cual |
  | `Booleano` | `bool` | `1` / `0` |
  | `Decimal` | cadena | tal cual; `NaN`, `Infinity`, `-Infinity` → error |
  | `Real`, `Doble` | `float` | `(string) $valor`; `is_nan` o `is_infinite` → error |
  | `Texto`, `Caracter`, `Json` | cadena | tal cual |
  | `Uuid` | cadena | `strtolower` |
  | `Instante` | `AAAA-MM-DD HH:MM:SS[.ffffff]` | tal cual; no calza `/^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}(\.\d{1,6})?$/` (`infinity`, `BC`, año de 5 cifras) → error |
  | `InstanteUtc` | lo mismo terminado en `+00` | sin el `+00`; otro desfase o sin él → error (la sesión de origen va en UTC, `ConexionPostgres.php:44`) |
  | `Binario` | recurso o cadena | la cadena de bytes (`stream_get_contents` si es recurso) |

- **`Valor::canonico`** (`null` → `"\0"`; lo demás, una cadena que **no** empieza con `"\0"`):
  `Entero` → `(string)(int)`; `Booleano` → `'1'`/`'0'` (acepta `bool`, `int` o `'0'`/`'1'`); `Decimal` → si trae `.`,
  sin ceros finales y sin el punto final, y `-0` → `0`; `Real` → `sprintf('%.6g')`; `Doble` → `sprintf('%.15g')`;
  `Texto`, `Json` → tal cual; `Caracter` → `rtrim($v, ' ')`; `Uuid` → `strtolower`; `Instante` e `InstanteUtc` → sin
  `+00` final y, si trae fracción, sin sus ceros finales (ni el punto si queda vacío); `Binario` → `hash('sha256', …)`.

### Conexión y esquema

```php
final class UrlMariaDb {                                   // gemela de UrlPostgres (generador/Graduar/Datos/UrlPostgres.php)
    public static function desdeEntorno(string $variable, array $entorno): self;   // 'falta {variable}'
    public static function desde(#[\SensitiveParameter] string $url, string $nombre): self;
    public function dsn(): string;          // mysql:host=…;port=…;dbname=…;charset=utf8mb4
    public function usuario(): string;  public function clave(): string;  public function base(): string;
    public function host(): string;     public function puerto(): int;
    public function esLocal(): bool;        // host 127.0.0.1 o localhost
    public function redactada(): string;    // esquema, host, puerto y base; usuario y clave reemplazados por «***»
    public function huella(): string;       // sha256 de strtolower("host:puerto/base"): la MISMA fórmula que UrlPostgres::huella y UrlLocal::huella
    public function __debugInfo(): array;   // ['url' => redactada()]
}
```

`desde`, motivos exactos (ninguno lleva la URL ni la clave): esquema distinto de `mariadb` →
`{nombre} tiene que ser una URL mariadb://`; host fuera de `/^[A-Za-z0-9.-]+$/` → `{nombre}: el host no es válido`;
base fuera de `/^[A-Za-z0-9_]+$/` → `{nombre}: falta la base o su nombre no es válido`; **cualquier** parámetro de
consulta → `{nombre}: no admite parámetros`. Puerto por omisión 3306. Usuario y clave con `rawurldecode`.

```php
final class ConexionMariaDb {
    public static function destino(UrlMariaDb $url): PDO;
    public static function identificador(string $nombre): string;   // `nombre`, con ` duplicada
}
```

`destino`: `PDO` con `ERRMODE_EXCEPTION`, `ATTR_STRINGIFY_FETCHES=false`, `ATTR_EMULATE_PREPARES=false`,
`Pdo\Mysql::ATTR_MULTI_STATEMENTS=false` y `Pdo\Mysql::ATTR_LOCAL_INFILE=false`; después `SET NAMES utf8mb4`,
`SET SESSION time_zone = '+00:00'` y
`SET SESSION sql_mode = 'STRICT_ALL_TABLES,NO_ZERO_DATE,NO_ZERO_IN_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_VALUE_ON_ZERO,NO_ENGINE_SUBSTITUTION'`
(estricto: un texto que no cabe o una fecha fuera de rango **falla** en vez de truncarse; `NO_AUTO_VALUE_ON_ZERO` conserva
un id `0`). Fallo de conexión → `ErrorDeGraduacion("no se pudo conectar a {redactada} (SQLSTATE {código})")`, nunca el
mensaje de PDO.

```php
final class EsquemaMariaDb {
    public function __construct(PDO $pdo);
    /** @return list<string> tablas base de la base de la conexión (`table_schema = DATABASE()`), en orden alfabético */
    public function tablas(): array;
    /** @return list<array{nombre: string, tipo: string, generada: bool}> en orden de `ordinal_position` */
    public function columnas(string $tabla): array;          // generada = EXTRA contiene 'GENERATED'
}
```

`EsquemaPostgres` (G2) gana **un método**, sin tocar los existentes:
`/** @return array<string, string> columna => udt_name */ public function udt(string $tabla): array;`
(`information_schema.columns`, `table_schema = 'public'`).

### `CopiadorAMariaDb` (la copia, compartida por la verificación y el corte)

```php
final class CopiadorAMariaDb {
    public function __construct(PDO $origen, PDO $destino, Equivalencias $equivalencias,
        ?ReglasDeAnonimizacion $reglas = null, ?Anonimizador $anonimizador = null);   // los dos o ninguno
    /**
     * @param  list<string>  $excluidas
     * @return array{conteos: array<string,int>, anonimizadas: array<string,ColumnaPersonal>, fk_verificadas: int, sumas_verificadas: int}
     * @throws ErrorDeGraduacion|PDOException
     */
    public function copiar(array $excluidas): array;
    /** @param list<string> $excluidas  vacía las tablas que se copian (las del origen menos las excluidas) */
    public function vaciar(array $excluidas): void;
    public function fase(): string;      // 'leer el esquema' | 'vaciar' | 'copiar' | 'verificar'
    public function tabla(): string;     // la tabla en curso, o '-'
    public function motorEnCurso(): string;   // 'Postgres' | 'MariaDB': contra cuál iba la última sentencia
}
```

El origen llega **ya dentro** de su transacción `REPEATABLE READ READ ONLY` (la abre el paso, como en G2). `copiar`, en orden:

1. **Leer el esquema.** `$tablas = (new EsquemaPostgres($origen))->tablas($excluidas)` (padres antes que hijos).
   Una FK de una tabla que se copia hacia una que no → `la tabla {a} referencia a {b}, que no se copia`.
2. **Tipos.** Para cada columna no generada de cada tabla, `Equivalencias::clase(tipo, udt)`. Si alguna da `null`, **un
   solo** error con todas, ordenadas por `tabla.columna`, **antes de tocar el destino**:
   `tipos sin equivalente en MariaDB: {tabla}.{columna} ({tipo}: {alternativa}); …` — para `USER-DEFINED` el `{tipo}` es
   el `udt_name`.
3. **Esquema del destino.** Por tabla: los nombres de las columnas **no generadas** del origen y los de las **no
   generadas** del destino, ordenados, tienen que ser iguales → si no, `la base MariaDB no tiene el esquema del MVP: {tabla}`
   (una tabla ausente da el mismo motivo).
4. **Vaciar.** `SET FOREIGN_KEY_CHECKS=0` y `TRUNCATE TABLE` de cada tabla (identificadores con
   `ConexionMariaDb::identificador`). `vaciar()` público hace solo esto y termina con `SET FOREIGN_KEY_CHECKS=1`.
5. **Copiar.** `START TRANSACTION` en el destino. Por tabla: cursor `c_graduar` en el origen como en G2
   (`PasoCopiaVerificacion.php:260-264`), lotes de hasta 1000 filas y 60 000 parámetros, `INSERT INTO `tabla` (…) VALUES …`
   preparado. Cada valor: si hay reglas y la columna es personal (`ReglasDeAnonimizacion::columna($tabla, $campo, $tipoPg, $nullable)`),
   primero `Anonimizador::seudonimo` (un recurso se lee antes, como en `:294-296`) y el seudónimo se enlaza como cadena;
   si no, `Valor::paraMariaDb`. Enlace: `null` → `PARAM_NULL`, `int` → `PARAM_INT`, `Binario` → `PARAM_LOB`, lo demás
   `PARAM_STR`. Un `ErrorDeGraduacion` de `Valor` se relanza como `{motivo} en {tabla}.{columna}`. Al terminar todas:
   `COMMIT` y `SET FOREIGN_KEY_CHECKS=1`. Si algo falla: `ROLLBACK` (el destino queda vacío) y se relanza.
6. **Verificar** (los tres, en este orden):
   - conteos del origen (`Conteos::de`) contra `SELECT count(*) FROM `tabla`` del destino → `conteo distinto en {tabla}`;
   - por cada FK **del origen** entre dos tablas copiadas, la consulta de huérfanos de G2 (`:357-359`) escrita para
     MariaDB contra el destino → `FK rota en {a} -> {b}` (las FK se comprueban con las del origen: en el destino pueden faltar);
   - suma de control por tabla sobre las columnas no generadas y **no anonimizadas**: por fila,
     `hash('sha256', implode("\x1f", array_map(Valor::canonico, …)), true)`; la suma de la tabla es el **XOR** de esos 32
     bytes (no depende del orden). Se calcula leyendo el origen (cursor) y el destino (consulta sin búfer,
     `Pdo\Mysql::ATTR_USE_BUFFERED_QUERY=false` solo en esa sentencia), con las columnas en el orden del origen →
     `suma de control distinta en {tabla}`. Tabla sin columnas que sumar: no cuenta en `sumas_verificadas`.

Ningún motivo lleva un valor, una URL ni un mensaje de PDO.

### Pasos

```php
final class PasoCopiaVerificacionMariaDb implements Paso {     // nombre() === 'verificacion'
    /** @param null|array<string, mixed> $entorno por omisión, el del proceso */
    public function __construct(?Anonimizador $anonimizador = null, ?array $entorno = null);
}
final class VolcadorMariaDbDump {
    public function __construct(string $binario, array $entorno = []);
    public function comprobar(): void;      // `--version` sale 0 y dice 'MariaDB'; si no, ErrorDeGraduacion
    /** @param list<string> $argumentos @param array<string,string> $entorno */
    public function volcar(array $argumentos, array $entorno, string $destino): void;
}
final class PasoVolcadoCorteMariaDb implements Paso {          // nombre() === 'volcar-datos'
    /** @param null|array<string, mixed> $entorno */
    public function __construct(?VolcadorMariaDbDump $volcador = null, ?array $entorno = null);
}
```

**`PasoCopiaVerificacionMariaDb::ejecutar` — orden exacto** (nunca lanza):
1. `$ctx->motor !== 'mariadb'` → `la copia a MariaDB solo corre con --motor=mariadb`.
2. `UrlPostgres::desdeEntorno('GRADUAR_ORIGEN_URL')`, `UrlMariaDb::desdeEntorno('GRADUAR_VERIFICACION_URL')`; la base
   no termina en `_verificacion` ni `_test` →
   `la base de verificación ({base}) debe terminar en _verificacion o _test: se vacía antes de copiar` (texto de G2, `:83`).
3. `ReglasDeAnonimizacion::desdeRegistro($ctx->origen->raiz)`; origen `origenSoloLectura` +
   `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` (con `ROLLBACK` en `finally`); `ConexionMariaDb::destino`.
4. `CopiadorAMariaDb::copiar(DE_SISTEMA + FUERA_DE_VERIFICACION, ordenadas)`.
5. `ok(['verificacion' => $v])` con **las mismas siete claves que G2** (`:150-158`): `conteos`, `columnas_anonimizadas`,
   `columnas_por_nombre`, `excluidas`, `fk_verificadas`, `sumas_verificadas`, `destino_sha256` (= `UrlMariaDb::huella()`),
   e `InformeDeDatos::registrar($dir, 'verificacion', $v)`.
- `ErrorDeGraduacion` → su motivo. `PDOException` →
  `error de {Postgres|MariaDB} {SQLSTATE} al {fase} ({tabla})`; si es de MariaDB con `errorInfo[1] === 1062`, se agrega
  `: clave duplicada (MariaDB compara sin distinguir mayúsculas ni acentos)`. Nunca `getMessage()`.

**`PasoVolcadoCorteMariaDb::ejecutar` — orden exacto** (nunca lanza):
1. `$ctx->modo !== 'corte'` → `el volcado con datos reales solo corre con --modo=corte` (texto de G2).
2. `$ctx->motor !== 'mariadb'` → `el volcado mariadb-dump solo corre con --motor=mariadb`.
3. `GRADUAR_ORIGEN_URL`; `GRADUAR_CORTE_MARIADB_URL` (`falta GRADUAR_CORTE_MARIADB_URL`); no `esLocal()` →
   `GRADUAR_CORTE_MARIADB_URL debe ser local (127.0.0.1 o localhost): la base de paso recibe datos reales`; la base no
   termina en `_corte` → `la base de paso ({base}) debe terminar en _corte: se vacía antes y después de copiar`.
4. Volcador (`GRADUAR_MARIADB_DUMP` no vacío, o `mariadb-dump`) `->comprobar()` →
   `no se pudo ejecutar mariadb-dump: instalar mariadb-client o fijar GRADUAR_MARIADB_DUMP`. **Antes de copiar un dato.**
5. `ConexionMariaDb::destino`; `SELECT @@log_bin` distinto de `0` →
   `la base de paso tiene el binlog activo: los datos reales quedarían en él`.
6. Origen en `REPEATABLE READ READ ONLY`; `CopiadorAMariaDb` **sin** reglas ni anonimizador; `copiar(TablasExcluidas::DE_SISTEMA)`.
7. `volcar` a `graduacion/volcado.dump` con, exactamente y en este orden: `--protocol=TCP`, `--host={host}`,
   `--port={puerto}`, `--user={usuario}`, `--no-create-info`, `--single-transaction`, `--skip-triggers`,
   `--no-tablespaces`, `--complete-insert`, `--hex-blob`, `--skip-comments`, `--skip-dump-date`,
   `--default-character-set=utf8mb4`, un `--ignore-table={base}.{tabla}` por cada `DE_SISTEMA`, y `{base}`. La clave va
   **solo** en `MYSQL_PWD` del entorno del proceso.
8. **`finally` desde el paso 6:** `CopiadorAMariaDb::vaciar(DE_SISTEMA)` — siempre, haya salido bien o no. Si vaciar
   falla, el resultado es el rechazo `no se pudo vaciar la base de paso: destruirla a mano, tiene datos reales` (manda
   sobre cualquier otro motivo) y, si `volcado.dump` alcanzó a quedar, **se conserva** (0600): el corte no se pierde.
9. `ok(['volcado' => ['archivo' => 'volcado.dump', 'sha256' => hash_file, 'formato' => 'mariadb-dump',
   'motor_origen' => 'postgres', 'motor_destino' => 'mariadb', 'conteos' => $conteos]])` (las seis claves de G2,
   `PasoVolcadoCorte.php:86-93`) e `InformeDeDatos::registrar($dir, 'volcar-datos', …)`.
- Errores: como en la verificación (`ErrorDeGraduacion` → motivo; `PDOException` → `error de {motor} {SQLSTATE} al {fase} ({tabla})`).

**`VolcadorMariaDbDump`** — copia el patrón de `VolcadorPgDump` (`generador/Graduar/Datos/VolcadorPgDump.php:57-100`):
`Process` con arreglo (nunca cadena de shell), `<destino>.tmp` creado con `fopen('xb')` bajo `umask(0o077)`, solo
**stdout** al archivo, `rename` + `chmod 0600`, y si falla no queda nada. Las variables `GRADUAR_ORIGEN_URL`,
`GRADUAR_VERIFICACION_URL` y `GRADUAR_CORTE_MARIADB_URL` no le llegan al proceso. Salida ≠ 0 →
`mariadb-dump falló (código {n})` — **sin stderr** (puede traer el usuario y el host). No se pudo ejecutar o agotó el
tiempo (3600 s) → el motivo del paso 4.

### Contrato `graduacion/v1` y cifrado (toca G4)

- **Formato atado al motor.** `ValidadorDeGraduacion::erroresDeVolcado` (`:208-250`): si `formato` y `motor_destino`
  son válidos cada uno y no hacen pareja (`pg_dump -Fc`↔`postgres`, `mariadb-dump`↔`mariadb`) → error exacto
  `volcado.formato: «pg_dump -Fc» va con motor_destino «postgres» y «mariadb-dump» con «mariadb».`
  `schemas/graduacion/v1.schema.json`, en la definición de `volcado` (`:165-200`): `allOf` con dos `if`/`then`
  (`motor_destino` `const: mariadb` ⇒ `formato` `const: mariadb-dump`; `const: postgres` ⇒ `const: pg_dump -Fc`); Ajv
  corre en `strict`: cada `if`/`then` declara `type: object`, `properties` y `required`.
- **`PasoCifradoAge`** (`generador/Graduar/Corte/PasoCifradoAge.php`): `volcadoDeCorte()` (`:223`) exige además que el
  volcado del paso anterior traiga `formato` dentro de `GraduacionJson::FORMATOS_VOLCADO` (si no, el motivo que ya da:
  `falta el volcado de corte: el paso volcar-datos no terminó`) y lo devuelve; tras esa lectura, si el formato no hace
  pareja con `$ctx->motor` → rechazo `el volcado no corresponde al motor de esta graduación` (**antes** de llamar a
  `age`); y `:196` pasa de `'pg_dump -Fc'` a ese formato. Nada más cambia en G4.

### Compuerta en MariaDB (toca G3)

- `UrlLocal::desde(?string $url, string $variable, string $que, array $sufijos, string $motor = 'postgres')`
  (`generador/Graduar/Compuerta/UrlLocal.php:32`): con `mariadb` exige `#^mariadb://#i` → si no,
  `{variable} no es una URL mariadb://`; puerto por omisión 3306; **ningún** parámetro de consulta
  (`{variable} trae parámetros no permitidos`). Con `postgres` no cambia nada.
  Método nuevo `variablesDePortabilidad(): array<string, string>` →
  `PORTABILIDAD_MARIADB_HOST`, `_PORT`, `_DATABASE` (la base como viene en la URL), `_USERNAME` y `_PASSWORD`
  (`rawurldecode`).
- `PasoCompuerta::__construct` gana un quinto parámetro opcional
  `#[SensitiveParameter] ?string $urlDePortabilidad = null`; `desdeEntorno()` lo lee de `GRADUAR_PORTABILIDAD_DB_URL`.
  `CorridaDeCompuerta::__construct` (`:46-52`) lo recibe como sexto, también `#[SensitiveParameter]`.
- `CorridaDeCompuerta`: `DB_CONNECTION` deja de ser constante (`:26`): `mariadb` si `$ctx->motor === 'mariadb'`, si no
  `pgsql`. `comprobarUrlsYEstado()` (`:96-120`) pasa `$ctx->motor` a `UrlLocal::desde` a través del envoltorio privado
  `url()` (`:123-130`, que gana el parámetro `string $motor`) y, **solo con mariadb**, lee la
  tercera URL (`GRADUAR_PORTABILIDAD_DB_URL`, `base efímera de MigracionesPortablesTest`, sufijo `_test`); si es la misma
  base local que la de verificación o la de WCAG →
  `GRADUAR_PORTABILIDAD_DB_URL debe ser otra base que las de verificación y WCAG`.
- **Orden nueva, solo con mariadb, entre `phpstan` (`:210`) y `auditoriaWcag` (`:212`):**
  1. `tests/Feature/MigracionesPortablesTest.php` del árbol no es un archivo o es un enlace →
     `el commit no trae tests/Feature/MigracionesPortablesTest.php`.
  2. `EscrituraSegura::borrar(<compuerta>/portabilidad.xml, raíz)`; orden
     `[PHP_BINARY, '-d', 'memory_limit=1G', 'vendor/bin/pest', 'tests/Feature/MigracionesPortablesTest.php', '--log-junit', <compuerta>/portabilidad.xml]`,
     en el árbol, entorno `$php + ['DB_URL' => wcag] + variablesDePortabilidad()`, 900 s. Código ≠ 0 →
     `migraciones no portables a MariaDB (pest salió con código {N})`.
  3. El reporte: no es archivo, es enlace, pesa más de 5 MiB, contiene `<!DOCTYPE` o no carga con
     `simplexml_load_string($xml, SimpleXMLElement::class, LIBXML_NONET)` (sin `LIBXML_NOENT`) →
     `MigracionesPortablesTest no dejó un reporte legible`.
  4. Tiene que haber **al menos un** `<testcase>` cuyo atributo `name` contenga `las migraciones corren enteras` **y**
     `MariaDB`, sin hijos `skipped`, `failure` ni `error` → si no,
     `MigracionesPortablesTest no corrió contra MariaDB (caso omitido o ausente)`.
  `limpiar()` (`:446`) borra también `portabilidad.xml`. Con mariadb, `suites` lleva `portabilidad-mariadb` justo
  después de `phpstan` (`:412`).
- El `.env.example` del MVP dice `DB_CONNECTION=pgsql`; el entorno del proceso manda sobre `.env`, no se toca.

### Comando

`ComandoGraduar::pasosPorOmision(string $modo = 'verificacion', string $motor = 'postgres')` (`:84`); `:126` pasa
`$opciones['motor']`. Con `mariadb`: `PasoCopiaVerificacionMariaDb` en el lugar de `PasoCopiaVerificacion` y
`PasoVolcadoCorteMariaDb` en el de `PasoVolcadoCorte`; el resto de la lista y su orden no cambian.
`PasoCopiaVerificacion::copiar` (G2, `:71`) gana una guarda al inicio: `$ctx->motor !== 'postgres'` →
`la copia Postgres→Postgres solo corre con --motor=postgres`.

## Preparación (no se commitea)

`.superpowers/minimax/graduar-g5/pest-mariadb.sh` (`.superpowers/` está en `.gitignore`). Contenedores efímeros con
datos en `tmpfs`, puertos **solo en loopback** y propios del carril (Postgres `127.0.0.1:55433`, MariaDB
`127.0.0.1:53306`; el 55432 es de G2), clave generada en el momento (nada de credenciales escritas):

```bash
#!/usr/bin/env bash
# Uso: bash .superpowers/minimax/graduar-g5/pest-mariadb.sh <ruta de tests>
set -euo pipefail
dir="$(dirname "$0")"; clave="$dir/.clave"
if ! docker inspect graduar-g5-pg >/dev/null 2>&1 || ! docker inspect graduar-g5-mariadb >/dev/null 2>&1; then
  [ "$(free -g | awk '/^Mem/{print $7}')" -ge 8 ] || { echo "menos de 8 GB disponibles: no se lanzan contenedores" >&2; exit 75; }
  docker rm -f graduar-g5-pg graduar-g5-mariadb >/dev/null 2>&1 || true
  ( umask 077; openssl rand -hex 16 > "$clave" )
  docker run -d --rm --name graduar-g5-pg --tmpfs /var/lib/postgresql/data -e POSTGRES_USER=sistema \
    -e POSTGRES_PASSWORD="$(cat "$clave")" -e POSTGRES_DB=postgres -p 127.0.0.1:55433:5432 postgres:17-alpine >/dev/null
  docker run -d --rm --name graduar-g5-mariadb --tmpfs /var/lib/mysql -e MARIADB_ROOT_PASSWORD="$(cat "$clave")" \
    -p 127.0.0.1:53306:3306 mariadb:11 >/dev/null
fi
c="$(cat "$clave")"
for _ in $(seq 1 60); do docker exec graduar-g5-pg pg_isready -U sistema -d postgres >/dev/null 2>&1 && break; sleep 1; done
for _ in $(seq 1 60); do docker exec -e MYSQL_PWD="$c" graduar-g5-mariadb mariadb -uroot -e 'select 1' >/dev/null 2>&1 && break; sleep 1; done
exec docker run --rm --network host --user "$(id -u):$(id -g)" -v "$PWD":/app -w /app \
  -e GRADUAR_TEST_PG_URL="postgresql://sistema:$c@127.0.0.1:55433/postgres" \
  -e GRADUAR_TEST_MARIADB_URL="mariadb://root:$c@127.0.0.1:53306/mysql" \
  --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=2G vendor/bin/pest "$@"
```

**Antes de la primera corrida en el worktree:** si falta, copiar el `.env.example` como `.env` (está en `.gitignore:12`;
el de ejemplo no trae secretos). Lo comprobé el 29-nov sobre el árbol de G4, que no tiene ese archivo: el script corre
los 88 casos de `tests/Generador/Graduar/Datos` con 2362 aserciones, cero skips, y sale 0. Pero **los 88 quedan como
`warnings`** (`file_get_contents(/app/.env): Failed to open stream`), y una salida con `WARN` no cuenta como verde. Si
quedaron contenedores `graduar-g5-exp-*` de los experimentos del arquitecto, ocupan los mismos puertos: hay que
quitarlos con `docker rm -f` antes de correr el script.

La imagen trae `pdo_pgsql`, `pdo_mysql` y `mariadb-dump`, pero **no `git`** (como en G2): los tests de `Datos/MariaDb`
usan `contextoDePrueba()` de `tests/Generador/Graduar/Datos/Soporte/PostgresDePrueba.php:98-111`, que no necesita git
(tiene el parámetro `$motor`). Al cerrar el carril: `docker rm -f graduar-g5-pg graduar-g5-mariadb` y borrar `.clave`.

**Soporte** `tests/Generador/Graduar/Datos/MariaDb/Soporte/MariaDbDePrueba.php` (no es `*Test.php`; guarda
`function_exists`; requiere `../../Soporte/PostgresDePrueba.php`):
- `motivoSinMariaDb(): ?string` — `motivoSinPostgres()` si lo hay; `sin la extensión pdo_mysql`; sin
  `GRADUAR_TEST_MARIADB_URL` → `Sin GRADUAR_TEST_MARIADB_URL: la copia contra MariaDB real no se probó`. Los casos
  reales hacen `markTestSkipped` con ese motivo en `beforeEach` (nunca pasan en falso).
- `crearBaseMariaDbDePrueba(string $sufijo): string` — crea `graduar_<8 hex>_<sufijo>` con
  `CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci` y devuelve su URL `mariadb://`; `borrarBasesMariaDbDePrueba()`.
- `cargarSqlMariaDb(string $url, string $archivo): void` — ejecuta las sentencias del archivo una por una (separadas
  por `;` al final de línea). `pdoMariaDb(string $url): PDO` = `ConexionMariaDb::destino(UrlMariaDb::desde($url, 'X'))`.
- `basesDeCopiaMariaDb(string $sufijoDestino = 'verificacion'): array{0: string, 1: string}` — origen Postgres
  (`crearBaseDePrueba('origen_test')` + `esquema-pg.sql` + `datos-pg.sql`) y destino MariaDB con `esquema-mariadb.sql`.
- `PII_MARIADB`: la lista `PII` de `tests/Generador/Graduar/Datos/PasoCopiaVerificacionTest.php:17-19`.

**Fixtures** `tests/Generador/fixtures/graduar-mariadb/` (se commitean con la tarea que los usa):

`esquema-pg.sql`
```sql
CREATE TABLE clientes (id bigserial PRIMARY KEY, rut varchar(12) NOT NULL UNIQUE, email varchar(255) NOT NULL UNIQUE,
  nombre varchar(255) NOT NULL, notas text NULL, creado_en timestamptz NOT NULL DEFAULT now());
CREATE TABLE ordenes (id bigserial PRIMARY KEY, cliente_id bigint NOT NULL REFERENCES clientes(id),
  email_contacto varchar(255) NULL, total integer NOT NULL, estado varchar(20) NOT NULL);
CREATE TABLE muestras (id uuid PRIMARY KEY, orden_id bigint NULL REFERENCES ordenes(id), activo boolean NOT NULL,
  precio numeric(10,2) NOT NULL, peso real NULL, medida double precision NULL, codigo char(5) NOT NULL,
  tomada_en timestamptz(6) NOT NULL, anotada_en timestamp(0) NULL, dia date NULL, hora time(0) NULL,
  atributos jsonb NULL, crudo json NULL, adjunto bytea NULL, ip inet NULL, mac macaddr NULL, nivel smallint NOT NULL,
  doble integer GENERATED ALWAYS AS (nivel * 2) STORED);
CREATE TABLE migrations (id serial PRIMARY KEY, migration varchar(255) NOT NULL, batch integer NOT NULL);
CREATE TABLE sessions (id varchar(255) PRIMARY KEY, payload text NOT NULL);
```

`datos-pg.sql`
```sql
INSERT INTO clientes (id, rut, email, nombre, notas, creado_en) VALUES
  (1, '12.345.678-5', 'ana.perez@correo-falso.cl', 'Ana Pérez', 'llamar después de las 18', '2026-01-01T10:00:00Z'),
  (2, '9.876.543-3', 'bruno@correo-falso.cl', 'Bruno Díaz', NULL, '2026-01-02T10:00:00Z'),
  (3, '11.111.111-1', 'carla@correo-falso.cl', 'Carla Soto', 'cliente frecuente del taller', '2026-01-03T10:00:00Z');
SELECT setval('clientes_id_seq', 3);
INSERT INTO ordenes (id, cliente_id, email_contacto, total, estado) VALUES
  (1, 1, 'ana.perez@correo-falso.cl', 15000, 'pagada'), (2, 1, NULL, 2000, 'pendiente'),
  (3, 2, 'bruno@correo-falso.cl', 7000, 'pagada');
SELECT setval('ordenes_id_seq', 3);
INSERT INTO muestras (id, orden_id, activo, precio, peso, medida, codigo, tomada_en, anotada_en, dia, hora, atributos, crudo, adjunto, ip, mac, nivel) VALUES
  ('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 1, true, 10.50, 1.1, 0.1, 'ab', '2026-01-01T10:00:00.123456-03:00', '2026-01-01 10:00:00',
   '2026-01-01', '10:00:00', '{"b": 1, "a": [1, 2.0, 100]}', '{"b": 1,   "a": 2}', '\x00ff10', '192.168.1.10', '08:00:2b:01:02:03', 7),
  ('b1ffcd00-0d1c-4fa9-8c7e-7cc0ce491b22', NULL, false, 0.00, NULL, NULL, 'z', '2026-06-30T23:59:59Z', NULL,
   NULL, NULL, NULL, NULL, NULL, NULL, NULL, 0);
INSERT INTO migrations (migration, batch) VALUES ('0001_01_01_000000_create_users_table', 1);
INSERT INTO sessions (id, payload) VALUES ('s1', 'carga-de-sesion-secreta');
```

`esquema-mariadb.sql` (lo que dejan las mismas migraciones Laravel en MariaDB)
```sql
CREATE TABLE clientes (id bigint unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY, rut varchar(12) NOT NULL UNIQUE,
  email varchar(255) NOT NULL UNIQUE, nombre varchar(255) NOT NULL, notas text NULL,
  creado_en timestamp NOT NULL DEFAULT current_timestamp()) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE TABLE ordenes (id bigint unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY, cliente_id bigint unsigned NOT NULL,
  email_contacto varchar(255) NULL, total int NOT NULL, estado varchar(20) NOT NULL,
  CONSTRAINT ordenes_cliente_fk FOREIGN KEY (cliente_id) REFERENCES clientes (id)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE TABLE muestras (id uuid NOT NULL PRIMARY KEY, orden_id bigint unsigned NULL, activo tinyint(1) NOT NULL,
  precio decimal(10,2) NOT NULL, peso float NULL, medida double NULL, codigo char(5) NOT NULL,
  tomada_en timestamp(6) NOT NULL DEFAULT current_timestamp(6), anotada_en timestamp NULL, dia date NULL, hora time NULL,
  atributos json NULL, crudo json NULL, adjunto blob NULL, ip varchar(45) NULL, mac varchar(17) NULL, nivel smallint NOT NULL,
  doble int AS (nivel * 2) STORED,
  CONSTRAINT muestras_orden_fk FOREIGN KEY (orden_id) REFERENCES ordenes (id)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE TABLE migrations (id int unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY, migration varchar(255) NOT NULL, batch int NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE TABLE sessions (id varchar(255) NOT NULL PRIMARY KEY, payload text NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

`registro-tratamiento.json`: no se duplica; `contextoDePrueba()` ya copia el de `fixtures/graduar-datos/`
(`clientes.rut`, `clientes.email`, `clientes.nombre`, `clientes.notas`, `ordenes.email_contacto`).

`mariadb-dump-falso` (`#!/bin/sh`, modo 100755 en git; gemelo de `fixtures/graduar-datos/pg_dump-falso`): con
`--version` imprime `mariadb-dump from 11.8.0-MariaDB, client 10.19 for Linux (x86_64)` y sale 0 (con
`FALSO_SIN_VERSION=1` sale 127); si hay `FALSO_REGISTRO`, escribe ahí un argumento por línea y, si `MYSQL_PWD` no está
vacía, la línea `clave-presente`, y una línea `env:<NOMBRE>` por cada variable del entorno que empiece con `GRADUAR_`;
con `FALSO_FALLA=1` escribe `mariadb-dump: Got error: 1045: Access denied for user 'u'@'h' clave-falsa-123` en stderr y
sale 2; si no, imprime `-- volcado-falso` y sale 0.

Todos los casos trabajan sobre copias en `sys_get_temp_dir()`; `afterEach`: `borrarBasesMariaDbDePrueba()`,
`borrarBasesDePrueba()` (si hay motor) y `Prueba::limpiar()`.

## Tarea 1 — Tabla de equivalencias y conversión de valores

Test `tests/Generador/Graduar/Datos/MariaDb/EquivalenciasTest.php` (unidad, sin base):
- `Equivalencias::cargar()` no lanza; `clase('bigint', 'int8') === Clase::Entero`; dataset tipo → clase con **las
  veinte** entradas de `tipos` del JSON de §Contrato (`toBe`).
- `clase('ARRAY', '_int4')`, `clase('USER-DEFINED', 'citext')`, `clase('interval', 'interval')` y
  `clase('tipo que no existe', 'x')` → `null`.
- `alternativa('ARRAY', '_int4') === 'tabla hija con una fila por elemento'`;
  `alternativa('USER-DEFINED', 'citext') === 'columna de texto con colación _ci'`;
  `alternativa('USER-DEFINED', 'mi_enum')` y `alternativa('tipo que no existe', 'x')` →
  `'sin equivalencia declarada en equivalencias-pg-mariadb.json'`.
- El archivo real: `json_decode` de `Equivalencias::ARCHIVO` tiene `version === 1`, exactamente las claves `version`,
  `tipos`, `sin_equivalente`, `udt_sin_equivalente`, `por_omision`, y `array_intersect_key(tipos, sin_equivalente) === []`.
- `cargar(<ruta>)` lanza `ErrorDeGraduacion` con motivo exacto `la tabla de equivalencias Postgres→MariaDB no sirve`
  para (dataset, cada uno escrito en un temporal): ruta inexistente; `{roto`; `version: 2`; un valor de `tipos` que no
  es un caso de `Clase` (`"bigint": "numero"`); `tipos` vacío; la misma clave en `tipos` y en `sin_equivalente`;
  `por_omision` vacío.

Test `tests/Generador/Graduar/Datos/MariaDb/ValorTest.php` (unidad):
- `paraMariaDb` (dataset `[clase, entrada, salida]`, `toBe`): `Entero` `7` → `7`; `Entero` `'9007199254740993'` → la
  misma cadena; `Booleano` `true` → `1`, `false` → `0`; `Decimal` `'10.50'` → `'10.50'`; `Real` `1.1` → `'1.1'`;
  `Doble` `0.1` → `'0.1'`; `Texto` `'Ñandú 😀'` → igual; `Caracter` `'ab   '` → `'ab   '`; `Uuid`
  `'A0EEBC99-9C0B-4EF8-BB6D-6BB9BD380A11'` → en minúsculas; `Instante` `'2026-01-01 10:00:00'` → igual; `InstanteUtc`
  `'2026-01-01 13:00:00.123456+00'` → `'2026-01-01 13:00:00.123456'`; `Json` `'{"a": 1}'` → igual; `Binario` con un
  recurso (`fopen('php://memory')` con los bytes `00ff10`) → `hex2bin('00ff10')`; y `null` → `null` en las doce clases.
- `paraMariaDb` lanza `ErrorDeGraduacion` con motivo exacto `valor no representable en MariaDB` (dataset): `Decimal`
  `'NaN'` e `'Infinity'`; `Real` `NAN`; `Doble` `INF`; `Instante` `'infinity'`, `'0044-03-15 00:00:00 BC'` y
  `'12026-01-01 00:00:00'`; `InstanteUtc` `'2026-01-01 10:00:00-03'` y `'2026-01-01 10:00:00'`. El mensaje de la
  excepción **no contiene** la entrada.
- `canonico`: pares que tienen que dar **la misma** cadena (dataset `[clase, comoLlegaDePostgres, comoLlegaDeMariaDb]`):
  `Booleano` `true` / `1`; `Booleano` `false` / `0`; `Caracter` `'ab   '` / `'ab'`; `InstanteUtc`
  `'2026-01-01 13:00:00.123456+00'` / `'2026-01-01 13:00:00.123456'`; `InstanteUtc` `'2026-01-01 10:00:00+00'` /
  `'2026-01-01 10:00:00.000000'`; `Instante` `'2026-01-01 10:00:00'` / `'2026-01-01 10:00:00'`; `Decimal` `'10.50'` /
  `'10.5'`; `Decimal` `'-0.00'` / `'0'`; `Real` `1.1` / `1.100000023841858`; `Doble` `0.1` / `0.1`; `Uuid` mayúsculas /
  minúsculas; `Binario` recurso con `00ff10` / `hex2bin('00ff10')`; `Entero` `7` / `'7'`.
- `canonico` distingue: `Texto` `'Ana'` ≠ `'ana'`; `Texto` `''` ≠ `null`; `canonico(Texto, null) === "\0"`;
  `Decimal` `'10.50'` ≠ `'10.05'`; `InstanteUtc` `'…13:00:00.123456+00'` ≠ `'…13:00:00.123+00'`.

Verificación:
- `bash $S/verificar.sh graduar-g5 1 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/EquivalenciasTest.php tests/Generador/Graduar/Datos/MariaDb/ValorTest.php'`
- `bash $S/verificar.sh graduar-g5 1 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb'`

## Tarea 2 — URL, conexión y esquema de MariaDB; `EsquemaPostgres::udt`

Test `tests/Generador/Graduar/Datos/MariaDb/UrlMariaDbTest.php` (unidad; clave de prueba `clave-que-no-debe-salir`):
- `desde('mariadb://app:clave-que-no-debe-salir@db.interna:3307/taller_verificacion', 'X')`:
  `dsn() === 'mysql:host=db.interna;port=3307;dbname=taller_verificacion;charset=utf8mb4'`, `usuario() === 'app'`,
  `clave()` la clave, `base()`, `host()`, `puerto() === 3307`, `esLocal() === false`,
  `redactada() === 'mariadb://app:***@db.interna:3307/taller_verificacion'`,
  `huella() === hash('sha256', 'db.interna:3307/taller_verificacion')`.
- Sin puerto → `puerto() === 3306`. `127.0.0.1` y `localhost` → `esLocal() === true`; `127.0.0.1.evil.example` → `false`.
- Usuario y clave con `%40` y `%2F` se decodifican.
- Motivos exactos (dataset): `mysql://…`, `postgres://…` y `no-es-url` → `X tiene que ser una URL mariadb://`; host
  `db_interna` → `X: el host no es válido`; sin base y base `taller-verificacion;x` → `X: falta la base o su nombre no es válido`;
  `…/base?ssl-mode=DISABLED` y `…/base?local_infile=1` → `X: no admite parámetros`.
- `desdeEntorno('GRADUAR_VERIFICACION_URL', [])` y con valor `''` → `falta GRADUAR_VERIFICACION_URL`.
- Ningún motivo de los anteriores contiene `clave-que-no-debe-salir`; `print_r($url, true)` y `var_export` de
  `__debugInfo()` tampoco, y traen `***`.

Test `tests/Generador/Graduar/Datos/MariaDb/ConexionYEsquemaMariaDbTest.php` (base real; `beforeEach` con `motivoSinMariaDb()`):
- `ConexionMariaDb::identificador('a`b') === '`a``b`'` (este caso corre sin base).
- `destino()` sobre una base creada con `esquema-mariadb.sql`: `SELECT @@session.time_zone` → `+00:00`;
  `@@session.sql_mode` contiene `STRICT_ALL_TABLES` y `NO_AUTO_VALUE_ON_ZERO`; `SELECT 1` devuelve `int` (no cadena);
  `$pdo->exec('SELECT 1; SELECT 2')` **lanza** `PDOException` (sin multi-sentencia).
- Insertar `'x'` de 21 caracteres en `ordenes.estado` (con un cliente válido) lanza `PDOException` con SQLSTATE `22001`
  (estricto: no trunca).
- Conexión que falla (puerto `1`): `ErrorDeGraduacion` cuyo motivo empieza con `no se pudo conectar a mariadb://`,
  contiene `:***@` y `(SQLSTATE`, y **no** contiene la clave de la URL.
- `EsquemaMariaDb::tablas() === ['clientes', 'migrations', 'muestras', 'ordenes', 'sessions']` (solo las de **esa** base:
  se crea una segunda base con una tabla `ajena` y no aparece).
- `columnas('muestras')`: 18 entradas en el orden del `CREATE`; la de `doble` tiene `generada === true` y las otras 17
  `false`; `columnas('no_existe') === []`.
- `EsquemaPostgres::udt('muestras')` (origen con `esquema-pg.sql`): `['id' => 'uuid', 'activo' => 'bool',
  'precio' => 'numeric', 'codigo' => 'bpchar', 'tomada_en' => 'timestamptz', 'atributos' => 'jsonb', 'ip' => 'inet']`
  están contenidas (`toMatchArray`), y tiene 18 claves.

Verificación:
- `bash $S/verificar.sh graduar-g5 2 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/UrlMariaDbTest.php tests/Generador/Graduar/Datos/MariaDb/ConexionYEsquemaMariaDbTest.php'`
- `bash $S/verificar.sh graduar-g5 2 '~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'`
  (la salida **no** debe mostrar el skip de MariaDB ni el de Postgres; si lo muestra, revisar los contenedores).

## Tarea 3 — `CopiadorAMariaDb` y `PasoCopiaVerificacionMariaDb`

Test `tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php` (base real). Ayuda local
`pasoMariaDb($origen, $destino)` = `new PasoCopiaVerificacionMariaDb(new Anonimizador(str_repeat('a', 32)),
['GRADUAR_ORIGEN_URL' => $origen, 'GRADUAR_VERIFICACION_URL' => $destino])`; contexto `contextoDePrueba('verificacion', 'mariadb')`.
- **Copia, anonimiza y verifica:** `nombre() === 'verificacion'`; `motivo === null`; `ok`; `array_keys($v)` son
  exactamente `conteos`, `columnas_anonimizadas`, `columnas_por_nombre`, `excluidas`, `fk_verificadas`,
  `sumas_verificadas`, `destino_sha256`; `conteos === ['clientes' => 3, 'muestras' => 2, 'ordenes' => 3]`;
  `excluidas` contiene `migrations` y `sessions`; `fk_verificadas === 2`; `sumas_verificadas === 3`;
  `destino_sha256 === UrlMariaDb::desde($destino, 'X')->huella()`; `array_keys(columnas_anonimizadas)` =
  `['clientes.email', 'clientes.nombre', 'clientes.notas', 'clientes.rut', 'ordenes.email_contacto']`.
- **Ningún dato personal llega:** el volcado de **todas** las celdas de `clientes`, `ordenes` y `muestras` del destino
  (concatenadas) no contiene ninguna cadena de `PII_MARIADB`; `sessions` y `migrations` del destino tienen 0 filas;
  `graduacion/datos.json` y `json_encode($r->datos)` tampoco contienen ninguna.
- **Las FK se conservan con seudónimos deterministas:** en el destino, `ordenes.email_contacto` de la orden 1 es igual
  a `clientes.email` del cliente 1, y `Anonimizador::rutValido(clientes.rut)` es `true` en las tres filas.
- **Los tipos llegan bien** (`muestras` del destino, fila `a0eebc99-…`): `activo === 1`; `precio === '10.50'`;
  `codigo === 'ab'`; `tomada_en === '2026-01-01 13:00:00.123456'`; `anotada_en === '2026-01-01 10:00:00'`;
  `dia === '2026-01-01'`; `hora === '10:00:00'`; `atributos === '{"a": [1, 2.0, 100], "b": 1}'`;
  `crudo === '{"b": 1,   "a": 2}'`; `bin2hex(adjunto) === '00ff10'`; `ip === '192.168.1.10'`;
  `mac === '08:00:2b:01:02:03'`; `nivel === 7`; `doble === 14` (la generada la calcula MariaDB); `orden_id === 1`.
  Fila `b1ffcd00-…`: `activo === 0`, `precio === '0.00'`, `orden_id`, `peso`, `adjunto` y `atributos` son `null`,
  `tomada_en === '2026-06-30 23:59:59.000000'`, `doble === 0`.
- **Se vacía antes:** con una fila previa en `clientes` del destino (id 99), tras el paso hay 3 clientes y no existe el 99.
  Correr el paso **dos veces** seguidas da `ok` las dos y los mismos conteos.
- **El origen no se escribe:** antes y después, `SELECT md5(string_agg(t::text, '' ORDER BY id)) FROM clientes t` del
  origen es igual; y con un rol de origen de solo lectura el paso sigue dando `ok`.
- **Motor:** `contextoDePrueba('verificacion', 'postgres')` → rechazo exacto `la copia a MariaDB solo corre con --motor=mariadb`
  y el destino sigue vacío.
- **Entorno:** sin `GRADUAR_ORIGEN_URL` → `falta GRADUAR_ORIGEN_URL`; sin la de verificación →
  `falta GRADUAR_VERIFICACION_URL`; verificación `postgres://…` → `GRADUAR_VERIFICACION_URL tiene que ser una URL mariadb://`;
  base `graduar_x_produccion` → `la base de verificación (graduar_x_produccion) debe terminar en _verificacion o _test: se vacía antes de copiar`.
- **Tipo sin equivalente, antes de tocar el destino:** origen con `ALTER TABLE ordenes ADD COLUMN etiquetas text[]` y
  `ALTER TABLE clientes ADD COLUMN apodo citext` (con `CREATE EXTENSION IF NOT EXISTS citext`: `postgres:17-alpine` la trae en contrib), más un tercer caso con
  `CREATE TYPE estado_t AS ENUM ('a')` y `ALTER TABLE ordenes ADD COLUMN fase estado_t NULL` que aparece como
  `ordenes.fase (estado_t: sin equivalencia declarada en equivalencias-pg-mariadb.json)`
  y una fila previa (id 99) en `clientes` del destino → motivo exacto
  `tipos sin equivalente en MariaDB: clientes.apodo (citext: columna de texto con colación _ci); ordenes.etiquetas (ARRAY: tabla hija con una fila por elemento); ordenes.fase (estado_t: sin equivalencia declarada en equivalencias-pg-mariadb.json)`
  y **la fila 99 sigue** en el destino.
- **Esquema distinto:** destino sin la columna `ordenes.estado` → `la base MariaDB no tiene el esquema del MVP: ordenes`;
  destino sin la tabla `muestras` → `la base MariaDB no tiene el esquema del MVP: muestras`. Destino con una columna
  **generada** de más en `clientes` → `ok` (las generadas del destino no cuentan).
- **Colación:** tabla nueva en los dos lados `etiquetas (id bigint PK, nombre varchar(50) UNIQUE)` con las
  filas `'Taller'` y `'taller'` en el origen → rechazo exacto
  `error de MariaDB 23000 al copiar (etiquetas): clave duplicada (MariaDB compara sin distinguir mayúsculas ni acentos)`;
  el motivo no contiene `Taller` ni `taller'`, y `etiquetas` y `clientes` del destino quedan con 0 filas (`ROLLBACK`).
- **Texto que no cabe:** destino con `clientes.notas varchar(5)` → el motivo empieza con `error de MariaDB 22001 al copiar (clientes)`
  y no contiene ninguna cadena de `PII_MARIADB`.
- **Valor no representable:** origen con `UPDATE muestras SET anotada_en = 'infinity' WHERE nivel = 0` → motivo exacto
  `valor no representable en MariaDB en muestras.anotada_en`.
- **FK rota que el destino dejaría pasar** (durante la copia `FOREIGN_KEY_CHECKS=0`, así que un huérfano entra aunque
  la FK esté declarada): destino con `esquema-mariadb.sql` más
  `CREATE TRIGGER t_fk BEFORE INSERT ON ordenes FOR EACH ROW BEGIN IF NEW.id = 3 THEN SET NEW.cliente_id = 999; END IF; END`
  (se crea con `exec` directo, no con `cargarSqlMariaDb`, por el `;` interno) → rechazo exacto `FK rota en ordenes -> clientes`.
- **Suma de control:** destino con
  `CREATE TRIGGER t_suma BEFORE INSERT ON ordenes FOR EACH ROW BEGIN IF NEW.id = 2 THEN SET NEW.total = NEW.total + 1; END IF; END`
  → rechazo exacto `suma de control distinta en ordenes` (conteos y FK cuadran: el caso prueba que la suma mira valores).
- **Conteo:** destino con `CREATE TRIGGER t_conteo AFTER INSERT ON muestras FOR EACH ROW DELETE FROM ordenes WHERE id = 2`
  (`muestras` se copia después de `ordenes`; ninguna muestra apunta a la orden 2) → rechazo exacto `conteo distinto en ordenes`.
- En los tres: el motivo no contiene ninguna cadena de `PII_MARIADB`. Al terminar el caso, `DROP TRIGGER` va en el
  `afterEach` junto con la base.
- **Ciclo de FK:** en los dos lados, `ALTER TABLE clientes ADD COLUMN orden_favorita bigint NULL REFERENCES ordenes(id)`
  (en MariaDB `bigint unsigned` con su FK) y el cliente 1 apuntando a la orden 1 → `ok` y `fk_verificadas === 3`.
- **Tabla con la `id` 0:** un cliente con `id = 0` en el origen llega con `id = 0` (no se renumera).

Candado `tests/Generador/Graduar/Datos/MariaDb/SinFugasEnMariaDbTest.php` (unidad): los mismos patrones prohibidos de
`tests/Generador/Graduar/Datos/SinFugasEnDatosTest.php:14-18` sobre `generador/Graduar/Datos/MariaDb/*.php` (la lista
de archivos no puede estar vacía), más `fromShellCommandline` y `PDO::MYSQL_ATTR_`.

Verificación:
- `bash $S/verificar.sh graduar-g5 3 --rojo '~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php tests/Generador/Graduar/Datos/MariaDb/SinFugasEnMariaDbTest.php'`
- `bash $S/verificar.sh graduar-g5 3 '~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'`
- `bash $S/verificar.sh graduar-g5 3 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos'` (en el host:
  los casos con base se **saltan** con su motivo y los de unidad pasan; no puede haber fallos).

## Tarea 4 — `VolcadorMariaDbDump` y `PasoVolcadoCorteMariaDb`

Test `tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpTest.php` (unidad, con `fixtures/graduar-mariadb/mariadb-dump-falso`):
- `comprobar()` con el doble no lanza; con `FALSO_SIN_VERSION=1`, con un binario que no existe y con `/bin/true` →
  `ErrorDeGraduacion` exacto `no se pudo ejecutar mariadb-dump: instalar mariadb-client o fijar GRADUAR_MARIADB_DUMP`.
- `volcar(['--no-create-info', 'base'], ['MYSQL_PWD' => 'clave-falsa-123'], <temp>/volcado.dump)`: el archivo contiene
  `-- volcado-falso`, permisos `0600`, no queda `volcado.dump.tmp`; el registro tiene las líneas `--no-create-info`,
  `base` y `clave-presente`, **no** tiene `clave-falsa-123`, y no tiene ninguna línea `env:GRADUAR_ORIGEN_URL`,
  `env:GRADUAR_VERIFICACION_URL` ni `env:GRADUAR_CORTE_MARIADB_URL` aunque el test las ponga con `putenv` antes.
- Con `FALSO_FALLA=1` → `ErrorDeGraduacion` exacto `mariadb-dump falló (código 2)`; el motivo no contiene
  `clave-falsa-123` ni `Access denied`; no existen `volcado.dump` ni `volcado.dump.tmp`.
- Con un `volcado.dump.tmp` ya puesto → `no se pudo crear el archivo temporal del volcado.` y el archivo previo no cambia.

Test `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php` (base real salvo donde se indica; contexto
`contextoDePrueba('corte', 'mariadb')`; destino = `basesDeCopiaMariaDb('corte')`):
- `nombre() === 'volcar-datos'`.
- (sin base) `contextoDePrueba('verificacion', 'mariadb')` → `el volcado con datos reales solo corre con --modo=corte`;
  `contextoDePrueba('corte', 'postgres')` → `el volcado mariadb-dump solo corre con --motor=mariadb`; sin
  `GRADUAR_CORTE_MARIADB_URL` → `falta GRADUAR_CORTE_MARIADB_URL`; con host `db.interna` →
  `GRADUAR_CORTE_MARIADB_URL debe ser local (127.0.0.1 o localhost): la base de paso recibe datos reales`; con base
  `taller_verificacion` → `la base de paso (taller_verificacion) debe terminar en _corte: se vacía antes y después de copiar`.
  En los cinco, no existe `graduacion/volcado.dump`.
- **Sin `mariadb-dump` no se copia nada:** volcador con binario inexistente → motivo exacto del paso 4; las tablas de la
  base de paso siguen con 0 filas y no existe `volcado.dump`.
- **Corte con el doble** (`new VolcadorMariaDbDump(<mariadb-dump-falso>, ['FALSO_REGISTRO' => …])`): `ok`;
  `datos === ['volcado' => ['archivo' => 'volcado.dump', 'sha256' => hash_file('sha256', …), 'formato' => 'mariadb-dump',
  'motor_origen' => 'postgres', 'motor_destino' => 'mariadb', 'conteos' => ['clientes' => 3, 'muestras' => 2, 'ordenes' => 3]]]`
  (`toBe`); `volcado.dump` en `0600`; el registro tiene, en este orden, `--protocol=TCP`, `--host=127.0.0.1`,
  `--port=53306` (el de la URL), `--user=…`, `--no-create-info`, `--single-transaction`, `--skip-triggers`,
  `--no-tablespaces`, `--complete-insert`, `--hex-blob`, `--skip-comments`, `--skip-dump-date`,
  `--default-character-set=utf8mb4`, los ocho `--ignore-table=<base>.<tabla>` de `TablasExcluidas::DE_SISTEMA` y, al
  final, la base; ninguna línea contiene la clave; `graduacion/datos.json` tiene la clave `volcar-datos` con el mismo
  sha256 y `json_encode` de los datos y de `datos.json` no contiene ninguna cadena de `PII_MARIADB`.
- **La base de paso queda vacía:** tras el caso anterior, `clientes`, `ordenes` y `muestras` de la base de paso tienen 0 filas.
- **También queda vacía si el volcado falla:** doble con `FALSO_FALLA=1` → rechazo exacto `mariadb-dump falló (código 2)`,
  0 filas en las tres tablas y no existe `volcado.dump`.
- **Volcado real** (`markTestSkipped('sin mariadb-dump en el PATH: el volcado real no se probó')` si
  `(new ExecutableFinder)->find('mariadb-dump') === null`): `ok`; `volcado.dump` contiene `INSERT INTO `clientes``,
  `Ana Pérez` y `12.345.678-5` (**datos reales, sin anonimizar**), `0x00FF10`, y **no** contiene `CREATE TABLE`,
  `INSERT INTO `sessions``, `INSERT INTO `migrations`` ni `carga-de-sesion-secreta`; cargado con
  `cargarSqlMariaDb` en una base nueva con `esquema-mariadb.sql`, los conteos son `clientes 3, ordenes 3, muestras 2` y
  `clientes.nombre` del id 1 es `Ana Pérez`. `conteos` del resultado = los del origen.
- **Binlog:** caso de unidad con el `SELECT @@log_bin` no es inyectable; se prueba el camino feliz (`@@log_bin = 0` en la
  imagen) y, si el servidor de prueba lo trae en `1`, el caso espera el rechazo exacto del paso 5 (el test lee
  `@@log_bin` y afirma la rama que corresponde; nunca queda sin afirmación).

Verificación:
- `bash $S/verificar.sh graduar-g5 4 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpTest.php tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php'`
- `bash $S/verificar.sh graduar-g5 4 '~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'`
  (en la imagen el volcado real **corre**: la salida no debe mostrar el skip de `mariadb-dump`).

## Tarea 5 — Contrato: el formato va con el motor; `PasoCifradoAge` respeta el formato del volcado

Test `tests/Generador/Graduar/GraduacionJsonTest.php` (casos nuevos sobre `documentoDeGraduacionValido()`):
- El ejemplo (`pg_dump -Fc` + `postgres`) → `[]`. Con `volcado.formato = 'mariadb-dump'` y `motor_destino = 'mariadb'` → `[]`.
- `mariadb-dump` + `postgres`, y `pg_dump -Fc` + `mariadb` → exactamente
  `['volcado.formato: «pg_dump -Fc» va con motor_destino «postgres» y «mariadb-dump» con «mariadb».']`.
- Con `formato = 'sql'` y `motor_destino = 'mariadb'` → **solo** el error de formato que ya existía (`:223`), sin el de pareja.

Test `schemas/test/graduacion.test.mjs` (Ajv): el ejemplo sigue válido; `mariadb-dump` + `mariadb` válido;
`mariadb-dump` + `postgres` inválido; `pg_dump -Fc` + `mariadb` inválido.

Test `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php` (casos nuevos; ayudas de `Corte/ayudas.php`; para registrar
un volcado MariaDB, el caso re-registra `volcar-datos` en el estado con `formato => 'mariadb-dump'` y
`motor_destino => 'mariadb'` tras `volcadoDePrueba`):
- **Cifrado real con volcado MariaDB** (skip `SIN_AGE`): `contextoDeCorte(motor: 'mariadb', destinatario: …)` →
  `datos['volcado']` tiene exactamente las cinco claves con `formato === 'mariadb-dump'` y `motor_destino === 'mariadb'`.
- **Sin skip** (binario `age-basura`): volcado `mariadb-dump` con contexto de motor `postgres` → rechazo exacto
  `el volcado no corresponde al motor de esta graduación`; `volcado.dump` intacto, sin `volcado.dump.age` ni `*.tmp`.
  Lo mismo con volcado `pg_dump -Fc` y motor `mariadb`.
- Volcado registrado **sin** `formato`, y con `formato => 'sql'` → `falta el volcado de corte: el paso volcar-datos no terminó`.
- Los casos existentes de G4 (volcado `pg_dump -Fc`, motor `postgres`) siguen verdes sin tocarlos.

Verificación:
- `bash $S/verificar.sh graduar-g5 5 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/GraduacionJsonTest.php tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php'`
- `bash $S/verificar.sh graduar-g5 5 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar'`
- `bash $S/verificar.sh graduar-g5 5 'test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test'`

## Tarea 6 — La compuerta corre en MariaDB y exige `MigracionesPortablesTest`

Test `tests/Generador/Graduar/Compuerta/UrlLocalTest.php` (casos nuevos; `$m = fn (?string $u) => UrlLocal::desde($u,
'GRADUAR_VERIFICACION_URL', 'base de verificación anonimizada', ['_verificacion', '_test'], 'mariadb')`):
- `$m('mariadb://u:clave-que-no-debe-salir@127.0.0.1/taller_verificacion')->huella() === hash('sha256', '127.0.0.1:3306/taller_verificacion')`.
- `$m('postgres://…')` y `$m('mysql://…')` → `GRADUAR_VERIFICACION_URL no es una URL mariadb://`; con el motor por
  omisión, `mariadb://…` → `GRADUAR_VERIFICACION_URL no es una URL postgres://` (no cambió).
- `$m('mariadb://u:c@db.interna/taller_test')` → `… debe ser local (127.0.0.1 o localhost)`;
  `$m('mariadb://u:c@127.0.0.1/taller_test?sslmode=disable')` → `… trae parámetros no permitidos`.
- `variablesDePortabilidad()` de `mariadb://ana%40x:cl%2Fave@localhost:3307/Taller_Portab_test` es exactamente
  `['PORTABILIDAD_MARIADB_HOST' => 'localhost', 'PORTABILIDAD_MARIADB_PORT' => '3307',
  'PORTABILIDAD_MARIADB_DATABASE' => 'Taller_Portab_test', 'PORTABILIDAD_MARIADB_USERNAME' => 'ana@x',
  'PORTABILIDAD_MARIADB_PASSWORD' => 'cl/ave']`.
- Ningún motivo contiene `clave-que-no-debe-salir`.

Test `tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php` (casos nuevos; `mvpDeCompuerta` gana un tercer parámetro
`string $motor = 'postgres'` que va a `IdentidadDeGraduacion::de` y al `ContextoDeGraduacion`). Constantes nuevas:
`C_URL_VM = 'mariadb://verif:clave-que-no-debe-salir@127.0.0.1:3306/taller_verificacion'`,
`C_URL_WM = 'mariadb://wcag:clave-wcag-secreta@127.0.0.1:3306/taller_wcag_test'`,
`C_URL_PM = 'mariadb://port:clave-port-secreta@127.0.0.1:3306/taller_portabilidad_test'`. Ayuda
`cJunit(string $caso = 'ok'): string` que devuelve un JUnit con el `<testcase>` de nombre
`it las migraciones corren enteras y las del proyecto se revierten en el motor with data set "MariaDB"` (caso `ok`), el
mismo con `<skipped/>` (`omitido`), con `<failure/>` (`rojo`), solo el de `"PostgreSQL"` (`ausente`), y precedido de
`<!DOCTYPE x [<!ENTITY e SYSTEM "file:///etc/passwd">]>` (`doctype`). `escenarioVerdeMariaDb($raiz, $dir)` =
`escenarioVerde` con una orden `portabilidad` insertada **entre `phpstan` y `migrate`**:
`[PHP_BINARY, '-d', 'memory_limit=1G', 'vendor/bin/pest', 'tests/Feature/MigracionesPortablesTest.php', '--log-junit', $dir.'/compuerta/portabilidad.xml']`,
cuya respuesta escribe `cJunit()` en ese archivo. El MVP de estos casos trae `tests/Feature/MigracionesPortablesTest.php`
(un archivo cualquiera) **commiteado**; la base de verificación registrada es `127.0.0.1:3306/taller_verificacion`.
- **Verde en MariaDB:** `new PasoCompuerta($falso, C_URL_VM, C_URL_WM, C_AUTH, C_URL_PM)` con contexto `mariadb` → `ok`;
  `$falso->agotada()`; `datos['compuerta_e2e']['suites'] === ['registro-21719', 'pest', 'phpstan', 'portabilidad-mariadb', 'api', 'playwright', 'wcag']`;
  **todas** las llamadas que llevan `DB_CONNECTION` lo llevan en `mariadb` y ninguna en `pgsql`; la llamada
  `portabilidad` lleva `DB_URL === C_URL_WM`, las cinco `PORTABILIDAD_MARIADB_*` de `C_URL_PM`
  (`_DATABASE === 'taller_portabilidad_test'`, `_PORT === '3306'`) y timeout 900; la llamada `pest` de la suite **no**
  lleva ninguna `PORTABILIDAD_*`; la de `e2e` lleva `DB_URL === C_URL_VM`; tras terminar no existe
  `graduacion/compuerta/portabilidad.xml`.
- **Postgres no cambia:** el escenario verde de G3 con contexto `postgres` sigue pasando con sus 20 órdenes, **sin** la
  orden `portabilidad`, con `DB_CONNECTION === 'pgsql'` y sin `portabilidad-mariadb` en `suites` (caso existente, intacto).
- Motivos exactos con contexto `mariadb` (cada uno: `ok === false`, y el motivo no contiene ninguna de las tres claves):
  `C_URL_V` (postgres) como verificación → `GRADUAR_VERIFICACION_URL no es una URL mariadb://`; sin quinta URL →
  `falta GRADUAR_PORTABILIDAD_DB_URL (base efímera de MigracionesPortablesTest)`; quinta = `C_URL_WM`, y quinta =
  `mariadb://x:y@localhost:3306/taller_wcag_test` (la misma base que WCAG con otro nombre de host: `mismaBaseLocalQue`
  compara puerto y base, `UrlLocal.php:76-79`) → `GRADUAR_PORTABILIDAD_DB_URL debe ser otra base que las de verificación y WCAG`;
  quinta con base `taller_portabilidad` → `la base de GRADUAR_PORTABILIDAD_DB_URL debe terminar en _test`. En estos, el ejecutor recibió **cero** llamadas.
- MVP **sin** `tests/Feature/MigracionesPortablesTest.php` → `el commit no trae tests/Feature/MigracionesPortablesTest.php`;
  el mismo archivo como enlace simbólico commiteado → el mismo motivo. La cola se corta tras `phpstan` y sigue con `remove`.
- Orden `portabilidad` con código 1 → `migraciones no portables a MariaDB (pest salió con código 1)`; con
  `ResultadoDeEjecucion::TIEMPO_AGOTADO` → `… con código 124: tiempo agotado)`.
- Reporte: la orden sale 0 y no escribe nada → `MigracionesPortablesTest no dejó un reporte legible`; escribe `no es xml`
  → el mismo; escribe `cJunit('doctype')` → el mismo; el reporte es un enlace simbólico a un JUnit válido fuera del MVP →
  el mismo; `cJunit('omitido')`, `cJunit('rojo')` y `cJunit('ausente')` →
  `MigracionesPortablesTest no corrió contra MariaDB (caso omitido o ausente)`.
- En todos los rechazos posteriores a `add`, la cola termina con `remove` y no quedan `graduacion/compuerta/arbol`,
  `home` ni `portabilidad.xml`.

Verificación:
- `bash $S/verificar.sh graduar-g5 6 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Compuerta/UrlLocalTest.php tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php'`
- `bash $S/verificar.sh graduar-g5 6 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar'`

## Tarea 7 — Registro por motor en `ComandoGraduar`; guarda en la copia de G2

Test `tests/Generador/Graduar/PasosPorMotorTest.php` (requiere `ayudas.php`; usa git, corre en el host):
- Clases de `pasosPorOmision('verificacion', 'mariadb')`: contiene `PasoCopiaVerificacionMariaDb` y **no**
  `PasoCopiaVerificacion`; de `pasosPorOmision('corte', 'mariadb')`: contiene `PasoVolcadoCorteMariaDb` y no
  `PasoVolcadoCorte`. Con `'postgres'` y con los valores por omisión (`pasosPorOmision()`, `pasosPorOmision('corte')`):
  las de G2, ninguna de `Datos\MariaDb`.
- **Los nombres y el orden no dependen del motor:** `nombres(pasosPorOmision($modo, 'mariadb')) === nombres(pasosPorOmision($modo, 'postgres'))`
  para `verificacion` y `corte` (`toBe`).
- Binario real: `bin/scaffold graduar <copia> --motor=mariadb` con `GRADUAR_ORIGEN_URL` y `GRADUAR_VERIFICACION_URL`
  quitadas del entorno → sale 1 y `graduacion.json` tiene `estado: rechazado`, `motivo: falta GRADUAR_ORIGEN_URL`. Con
  `GRADUAR_ORIGEN_URL=postgres://u:c@127.0.0.1:1/x` y `GRADUAR_VERIFICACION_URL=postgres://u:c@127.0.0.1:1/x_verificacion`
  → `motivo: GRADUAR_VERIFICACION_URL tiene que ser una URL mariadb://` (prueba que corrió el paso de MariaDB y que no
  intentó conectar). `graduacion/estado.json` de esa corrida y uno de `--motor=postgres` sobre la misma copia no se
  reutilizan: tras correr con `mariadb` y luego con `postgres`, el motivo de la segunda es el de G2
  (`falta GRADUAR_ORIGEN_URL` o su error de conexión), no el de MariaDB.
- **Guarda de G2** (unidad, sin base): `(new PasoCopiaVerificacion(null, ['GRADUAR_ORIGEN_URL' => 'postgres://u:c@127.0.0.1:1/a',
  'GRADUAR_VERIFICACION_URL' => 'postgres://u:c@127.0.0.1:1/a_verificacion']))->ejecutar(contextoDePrueba('verificacion', 'mariadb'))`
  → rechazo exacto `la copia Postgres→Postgres solo corre con --motor=postgres`.
- `tests/Generador/Graduar/PasosDeDatosRegistradosTest.php` y `Corte/PasosDeCorteRegistradosTest.php` siguen verdes sin tocarlos.

Verificación:
- `bash $S/verificar.sh graduar-g5 7 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/PasosPorMotorTest.php'`
- `bash $S/verificar.sh graduar-g5 7 'php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar'`
- `bash $S/verificar.sh graduar-g5 7 '~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'`

## Tarea final

- `bash $S/verificar.sh graduar-g5 final '~/bin/carga-segura graduar-g5 -- bash -c "php -d memory_limit=2G vendor/bin/pest tests/Generador && php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"'`
  (PHPStan nivel 8, el del `phpstan.neon` del repo).
- `bash $S/verificar.sh graduar-g5 final '~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'`
  (con las dos bases reales: **ningún** skip de MariaDB, de Postgres ni de `mariadb-dump` en la salida).
- `bash $S/verificar.sh graduar-g5 final 'test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test'`
- `bash $S/verificar.sh graduar-g5 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh graduar-g5 final 'universal-pattern-detector --with-semgrep .'` (salida 1 = hallazgo alto: se corrige).
- `ElGeneradorNoViajaNiContaminaTest` y `LosTestsDelGeneradorNoViajanTest` en verde (van en la suite de arriba); si exigen
  registrar `generador/Graduar/Datos/MariaDb`, `tests/Generador/Graduar/Datos/MariaDb` o `fixtures/graduar-mariadb`, hacerlo.
  `mariadb-dump-falso` queda con modo 100755 en git (`git ls-files -s` lo muestra).
- Tras construir: `git status --short` limpio salvo lo commiteado (ningún `volcado.dump`, `portabilidad.xml` ni `.clave`
  dentro del árbol versionado), contenedores `graduar-g5-*` detenidos, y la skill del arquitecto sin tocar.
- Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. Sin push.

## Fuera de alcance

- **Reconvertir el repo del MVP a MariaDB** (compose, CI, `.env.example`, `scaffold.json.db`): `tools/aplicar-motor-db.php`
  solo va de MariaDB a Postgres y en la v1 graduar no regenera código. El motor de producción lo pone la isla.
- Traducción de **esquema** Postgres→MariaDB (DDL, índices GIN/parciales/de expresión, CHECK con regex POSIX, enums,
  `ON CONFLICT`, RLS): es de la v2 (MVP Supabase-puro). Acá el esquema de destino lo crean las migraciones Laravel.
- Restaurar el `mariadb-dump` en la isla, descifrarlo y comparar conteos (`hefesto desplegar --aplicar`, dev-96), y la
  copia del esquema `graduacion/v1` que publica infra-contabo (dev-96 la alinea con la regla formato↔motor).
- Preparar las bases de MariaDB (crearlas, migrarlas, levantar y destruir la base de paso): es del runbook.
- Volcado incremental, copia en paralelo, tablas sin clave primaria con filas duplicadas idénticas (el XOR de la suma
  las cancela de a pares; el conteo sigue vigilando) y tablas fuera del esquema `public`.
- Apagar el binlog de la base de paso: se comprueba y se rechaza, no se configura.
- Secuencias: MariaDB adelanta sola el `AUTO_INCREMENT` al insertar ids explícitos; no hay `setval` que portar.
- `--mantener-rls` (§6.4) y todo lo de `--motor=postgres`, que no cambia.
- `ci.yml` y cualquier workflow, `composer.json`/`composer.lock` (sin dependencias nuevas), `tests/Pest.php`,
  `CorredorDeFases::APORTES`, y de G4 todo salvo `PasoCifradoAge.php` (`:196` y `volcadoDeCorte()`).

## Decisiones del arquitecto (29-nov) y dudas abiertas

- El corte a MariaDB pasa por una **base de paso local y efímera** + `mariadb-dump`: MariaDB valida cada fila real antes
  de producción y el volcado es exactamente lo que desplegar restaura. Costo: datos reales en una base intermedia (se
  exige local, sufijo `_corte`, sin binlog, y se vacía siempre). **Duda para César/dev-96:** confirmar ese camino frente
  a generar el SQL desde PHP sin base intermedia.
- La tabla de equivalencias vive en `generador/` y no en `tools/graduar/` (§6.4) para que no viaje a los proyectos generados.
- Solo se admite `mariadb://` (no `mysql://`): es el driver del scaffold.
- La compuerta pide una **tercera** base (`GRADUAR_PORTABILIDAD_DB_URL`): `MigracionesPortablesTest` no puede compartir la de la suite.
- `formato`↔`motor_destino` pasa a ser regla del contrato: **avisar a dev-96** para la copia de infra-contabo.
- **Duda:** el nombre exacto del `<testcase>` de Pest con data set (`… with data set "MariaDB"`) se comprobó el 29-nov
  en el Xeon — ver la nota de §Compuerta si difiere; la regla usa `contiene`, no igualdad.
- **Crítica del plan (29-nov, arquitecto sustituto):** Antigravity no pudo revisarlo. Los tres modelos fallaron por
  autenticación OAuth vencida (`graduar-g5.critica-antigravity.md`). El plan va sin crítica externa, así que conviene
  que la revisión de la construcción la haga otra casa.
- Rojos comprobados el 29-nov en el árbol de G4 con carga-segura: T1 y T7 salen con código 2 (faltan los tests).
  `pest tests/Generador/Graduar` en el host da 587 casos con 3597 aserciones, todos en `warning` por la falta de `.env`
  (ver §Preparación).

PLAN_LISTO
