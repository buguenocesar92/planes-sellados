# Plan graduar-g2 — datos de `scaffold graduar`: anonimizador determinista, copia de verificación, volcado de corte y conteos

Worktree `~/ai-worktrees/hefesto-graduar-g2` · rama `feature/graduar-g2` · base: `feature/graduar` **con G1 ya integrado**
(29-nov: `feature/graduar` está en 567b562 y ya trae `generador/Graduar/` y `generador/Consola/ComandoGraduar.php`; G1
sigue en construcción: los archivo:línea de G1 que cita este plan son de ese commit y se reverifican al crear la rama).
Spec: `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` (§0 D3, §6.2 fase 3, §6.2.1, §6.3, §8, §10 carril G2).
Contrato que se consume: plan G1 `.superpowers/minimax/graduar-g1/plan.md` §Contrato (`Paso`, `ResultadoDePaso`,
`ContextoDeGraduacion`, `EstadoDeGraduacion`, `OrigenMvp`, `ErrorDeGraduacion`, `CorredorDeFases::APORTES`,
`Generador\Consola\ComandoGraduar::pasosPorOmision()`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- G1 (código real en 567b562): `Paso` (`nombre()`, `ejecutar(ContextoDeGraduacion): ResultadoDePaso`);
  `CorredorDeFases::correr()` (`generador/Graduar/CorredorDeFases.php:43-78`) corre los pasos en orden, el primer
  `rechazo` corta (:64-68) y, si todos pasan, `motivoPorFaltantes()` (:88-98) rechaza con `faltan pasos: …` según
  `APORTES` (:24-27): `'volcado' => 'volcar-datos'`, `'compuerta_e2e' => 'compuerta-e2e'`. **El paso que aporta
  `volcado` se llama `volcar-datos`**; G2 no toca `APORTES`.
- `ComandoGraduar` vive en `generador/Consola/ComandoGraduar.php` (namespace `Generador\Consola`):
  `pasosPorOmision()` (:63-66) hoy devuelve `[new PasoVerificarOrigen]` y **no recibe el modo**; el constructor (:56-60)
  lo resuelve antes de conocer `--modo` (:73, :164; no existe un flag `--corte`). `execute` valida el origen con
  `OrigenMvp::desde($raiz)` (:108) **antes** de correr pasos: un `ErrorDeGraduacion` ahí deja el documento `rechazado`
  con ese motivo y `verificar-origen => rechazo` (:109-115).
- `PasoVerificarOrigen::ejecutar` (`generador/Graduar/PasoVerificarOrigen.php:26-41`) anota `mvp_origen.commit` con
  `commitEn()` (:44-60), que devuelve `null` si el MVP no está en git: hoy **no rechaza**. `OrigenMvp::desde`
  (`generador/Graduar/OrigenMvp.php:52-92`) valida formato, entidad, motor, slug, cliente y E2E, y **no mira
  `modulos`**; `DocumentoDeGraduacion::modulos()` (`generador/Graduar/DocumentoDeGraduacion.php:143-166`) los copia
  sin comprobar repetidos ni catálogo. `schemas/catalogo-modulos/v1.json` (F1, 239f4ca, hoy solo en
  `~/ai-worktrees/hefesto-f1-catalogo`) todavía **no está** en `feature/graduar`; su forma es
  `{"formato":"hefesto.catalogo-modulos/v1","modulos":[{"id":"login-mfa",…},…]}` y `schemas/mvp/v1.schema.json:56-61`
  dice que la unicidad de ids y su existencia en el catálogo las comprueba el consumidor (`graduar`).
- Los tests de G1 usan `Prueba::mvp()` (`tests/Generador/Graduar/ayudas.php:32-39`): una copia del fixture en `/tmp`
  **sin git**. Al exigir commit, todo caso que espere `verificar-origen => ok` necesita un MVP con commit (Tarea 6).
- `DocumentoDeGraduacion::armar` (:27-29) copia **todos** los datos de las fases al documento (`$doc = $datos`): una
  clave `verificacion` llegaría a `graduacion.json` (Tarea 7).
- G2 agrega pasos y clases en `generador/Graduar/Datos/` (namespace `Generador\Graduar\Datos`) y toca de G1 solo lo
  que listan las Tareas 6 y 7. `Generador\` es autoload-dev (`composer.json:57`) y `generador/` no viaja al proyecto
  generado; `phpstan.neon:35` ya analiza `generador`.
- Si al crear la rama los nombres o líneas de G1 difieren de lo citado, el constructor ajusta solo los nombres (no la
  semántica) y lo anota en el commit de la tarea.
- **No hay anonimizador de bases ni copia entre bases** en el repo (spec §2, filas «Anonimización» y «Copia entre
  motores»). `ChileFaker` (`data-py/src/hefesto_data/synthetic/chile.py:118`) es Python y no sirve desde el generador PHP.
- **Columnas PII:** el contrato de dev-8d (`~/ai-worktrees/hefesto-registro-21719/docs/superpowers/specs/2026-11-28-registro-21719-design.md:26-53`)
  escribe `docs/legal/registro-tratamiento.json` con `actividades[] = {modelo, tabla, campo, categoria, finalidad,
  base_licitud, ..., formato}` y usa `"FALTA"` cuando no está declarada. **`categoria` es texto libre semántico**
  (`'contacto'`, `'salud (dato sensible)'`, tabla :102-110), no un formato: un correo y un teléfono son ambos
  `contacto`. **`formato`** (misma spec :47 y :111) es opcional: `null` o un `FormatoDeDato` (`rut`, `correo`,
  `telefono`, `nombre`, `texto`, `binario`). Por eso el formato de anonimización sale, en este orden, de `formato` →
  `categoria` exacta → nombre de la columna → `texto` (§Contrato, Tarea 2), y la categoría solo se exige presente.
- El registro solo ve modelos Eloquent con cast `EncryptedSeguro` o `#[Tratamiento]` (misma spec :92-98): `users.password`,
  `users.remember_token` o un `email` de una tabla sin modelo no aparecen. Hace falta una red de seguridad por nombre
  para que no lleguen datos reales al CI (anti-meta de la spec §3).
- **Tablas de sistema** del árbol base (`database/migrations/0001_01_01_00000{0,1,2}_*.php`): `cache`, `cache_locks`,
  `jobs`, `job_batches`, `failed_jobs`, `sessions`, `password_reset_tokens` (+ `migrations` de Laravel). Además:
  `activity_log` (`2026_06_02_124830_create_activity_log_table.php`, guarda valores viejos/nuevos en JSON: PII no
  anonimizable columna a columna) y `headless_api_tokens` (`2026_10_29_000001_*`, credenciales); Sanctum agrega
  `personal_access_tokens` en el graduado (D6). Spatie Permission (`2026_06_01_164859_*:23-94`) usa `roles.name` y
  `permissions.name`: una heurística por nombre que anonimice `name` rompería permisos y E2E.
- **Postgres en los tests:** `MotorPostgresTest` no usa una base viva (solo reescribe archivos, `tests/Generador/MotorPostgresTest.php:9-16`).
  El mecanismo vivo es el de `MigracionesPortablesTest` (`tests/Feature/MigracionesPortablesTest.php:40-66`): arma la
  conexión desde `PORTABILIDAD_PGSQL_*`, se salta con motivo si no hay host (`:93`) y exige base `_test` (`:97`).
  El job `tests` de `.github/workflows/ci.yml:49-58,76-78` levanta `postgres:17-alpine` (usuario `sistema`, superusuario
  del contenedor) con `PORTABILIDAD_PGSQL_HOST/PORT/PASSWORD`, y corre `pest` entero (`ci.yml:189`), que incluye el
  testsuite `Generador` (`phpunit.xml:16-18`). Se reutiliza: `GRADUAR_TEST_PG_URL` primero, si no `PORTABILIDAD_PGSQL_*`;
  **no se toca `ci.yml`** (viaja a cada proyecto generado y es zona sensible).
- `seOmitePorHerramientaAusente()` (`tests/Pest.php:58-71`) **lanza en CI**; no se usa para `pg_dump`, porque no está
  verificado que el runner tenga un `pg_dump` ≥ 17 (ver Dudas en el reporte). El caso real de `pg_dump` se salta con
  `markTestSkipped` y motivo explícito.
- Host del Xeon: PHP 8.4.28 **sin `pdo_pgsql`** y **sin `pg_dump`** (comprobado 28-nov). La imagen local
  `hefesto-scaffold-app:release-20261122` trae PHP 8.5.13 con `pdo_pgsql` y `pg_dump` 18.7; `postgres:17-alpine` está
  en el caché local. La verificación con Postgres real corre dentro de esa imagen (ver §Preparación).
- PDO pgsql: los mensajes de error de Postgres llevan valores (`DETAIL: Key (email)=(ana@...) already exists`). Nunca se
  copia `getMessage()` a un motivo, al estado ni a la consola: solo SQLSTATE (`errorInfo[0]`), fase y tabla.
- PDO pgsql bufferiza el resultado entero de un `SELECT`: la lectura por lotes exige cursor de servidor
  (`DECLARE … NO SCROLL CURSOR` + `FETCH FORWARD 1000`) dentro de una transacción.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No** (más allá de reutilizar el **Command** `Paso` de G1, que ya existe).
  Los formatos de anonimización son siete variantes pequeñas (≤ 15 líneas) que comparten estado (sal y memo de
  colisiones): un `enum Formato` + `match` dentro de `Anonimizador` es más simple que una Strategy por formato, que
  obligaría a repartir el memo de unicidad. Los dos pasos comparten conexión, esquema y conteos por **composición**
  (`ConexionPostgres`, `EsquemaPostgres`, `Conteos`), no por herencia: no hay Template Method que justifique una
  clase base.

## Contrato (lo que G3, G4 y G5 consumen; nombres exactos)

Namespace `Generador\Graduar\Datos`, carpeta `generador/Graduar/Datos/`. Todas las clases `final`, `declare(strict_types=1)`.

```php
enum Formato: string { case Rut = 'rut'; case Correo = 'correo'; case Telefono = 'telefono'; case Nombre = 'nombre';
    case Texto = 'texto'; case Fecha = 'fecha'; case Nulo = 'nulo'; }

final class Anonimizador {
    public const TEXTO_MAX = 200;
    public function __construct(#[\SensitiveParameter] string $sal);   // < 32 bytes => \InvalidArgumentException
    public static function conSalAleatoria(): self;                   // random_bytes(32); la sal nunca sale de la instancia
    public function seudonimo(Formato $formato, mixed $valor): mixed;   // null => null siempre; '' => '' (salvo Nulo)
    public static function rutValido(string $rut): bool;              // DV mod 11 (acepta con y sin puntos, K mayúscula o minúscula)
    public function __debugInfo(): array;                             // ['sal' => '[oculta]']
}

final readonly class ColumnaPersonal { public string $tabla; public string $campo; public Formato $formato;
    public string $origen; /* 'registro' | 'nombre' */ }

final class ReglasDeAnonimizacion {
    /** Los valores de `actividades[].formato` que el registro 21.719 puede traer (FormatoDeDato de dev-8d). */
    public const FORMATOS_DEL_REGISTRO = ['rut', 'correo', 'telefono', 'nombre', 'texto', 'binario'];
    /** Las `categoria` que valen como formato cuando `formato` es null. */
    public const CATEGORIAS_DE_FORMATO = ['rut', 'correo', 'telefono', 'nombre'];
    public static function desdeRegistro(string $raizDelMvp): self;   // lee docs/legal/registro-tratamiento.json; ErrorDeGraduacion
    /** null = la columna no es personal y se copia tal cual */
    public function columna(string $tabla, string $campo, string $tipoPg, bool $nullable): ?ColumnaPersonal;
}

final class UrlPostgres {
    public static function desdeEntorno(string $variable, array $entorno): self; // ErrorDeGraduacion 'falta <VARIABLE>'
    public static function desde(#[\SensitiveParameter] string $url, string $nombre): self;
    public function dsn(): string; public function usuario(): string; public function base(): string;
    public function redactada(): string;                              // postgresql://usuario:***@host:puerto/base
    /** @return array<string,string> PGHOST, PGPORT, PGDATABASE, PGUSER, PGPASSWORD[, PGSSLMODE] */
    public function variablesPg(): array;
    public function mismaBaseQue(self $otra): bool;                   // host (minúsculas) + puerto + base
    /** hash('sha256', strtolower("<host>:<puerto>/<base>")): sin usuario, clave ni query; puerto 5432 si la URL no lo trae */
    public function huella(): string;                                 // la compara la compuerta de G3 con su URL
    public function __debugInfo(): array;                             // ['url' => redactada()]
}

final class ConexionPostgres {
    public static function origenSoloLectura(UrlPostgres $url): \PDO; // + SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY
    public static function destino(UrlPostgres $url): \PDO;
    // ambas: ERRMODE_EXCEPTION, ATTR_STRINGIFY_FETCHES false, SET TIME ZONE 'UTC', application_name 'scaffold-graduar';
    // fallo de conexión => ErrorDeGraduacion("no se pudo conectar a {redactada} (SQLSTATE {code})")
}

final class TablasExcluidas {
    public const DE_SISTEMA = ['cache', 'cache_locks', 'failed_jobs', 'job_batches', 'jobs', 'migrations',
        'password_reset_tokens', 'sessions'];                         // fuera de la copia Y del volcado de corte
    public const FUERA_DE_VERIFICACION = ['activity_log', 'headless_api_tokens', 'personal_access_tokens'];
    // estas SÍ viajan en el corte (auditoría real a producción) y NO a la base de verificación
}

final class EsquemaPostgres {
    public function __construct(\PDO $pdo);
    /** @param list<string> $excluir @return list<string> tablas BASE TABLE de public, en orden topológico por FK, empates alfabéticos */
    public function tablas(array $excluir): array;
    /** @return list<array{nombre:string,tipo:string,nullable:bool,generada:bool,identidad_siempre:bool,max:?int}> */
    public function columnas(string $tabla): array;
    /** @return list<array{tabla:string,columnas:list<string>,tabla_ref:string,columnas_ref:list<string>}> */
    public function clavesForaneas(): array;
    /** @return list<string> tablas en ciclos de FK o con FK a sí mismas */
    public function ciclos(array $tablas): array;
}

final class Conteos { /** @param list<string> $tablas @return array<string,int> ordenado por tabla */
    public static function de(\PDO $pdo, array $tablas): array; }    // SELECT count(*) FROM "public"."t": solo números

final class InformeDeDatos {                                          // graduacion/datos.json (spec §6.2 fase 3)
    public static function registrar(string $dirGraduacion, string $clave, array $datos): void; // fusiona, tmp+rename, 0600
}

final class VolcadorPgDump {
    public function __construct(string $binario);                     // por omisión env GRADUAR_PG_DUMP o 'pg_dump'
    public function versionMayor(): int;                              // de `<binario> --version`
    /** @param list<string> $argumentos @param array<string,string> $entorno */
    public function volcar(array $argumentos, array $entorno, string $destino): void; // stdout -> destino.tmp -> rename, 0600
}

final class PasoCopiaVerificacion implements Paso {                   // nombre() === 'verificacion'
    public function __construct(?Anonimizador $anonimizador = null, ?array $entorno = null); // null => conSalAleatoria(), getenv()
}
final class PasoVolcadoCorte implements Paso {                        // nombre() === 'volcar-datos' (CorredorDeFases::APORTES['volcado'])
    public function __construct(?VolcadorPgDump $volcador = null, ?array $entorno = null);
}
```

**Anonimizador (reglas exactas).** `h(formato, x, n) = hash_hmac('sha256', formato->value."\0".x.($n ? "\0".$n : ''), sal, true)`;
`entero(h) = hexdec(substr(bin2hex(h), 0, 12))` (48 bits, cabe en int). Normalización antes del HMAC (para que el
mismo dato con distinta escritura dé el mismo seudónimo y las FK/joins por valor se conserven en todas las tablas):
- **Rut**: quitar puntos, espacios y guion; DV a mayúscula; cuerpo sin ceros a la izquierda. Salida: cuerpo
  `10000000 + entero(h) % 90000000` + DV mod 11 (11→`0`, 10→`K`); con puntos (`NN.NNN.NNN-D`) si la entrada tenía
  algún punto, si no `NNNNNNNN-D`. Cualquier texto no vacío en una columna Rut produce un RUT válido.
- **Correo**: `trim` + minúsculas. Salida `substr(bin2hex(h), 0, 16).'@ejemplo.invalid'`.
- **Telefono**: solo dígitos; si empieza con `56` y tiene 11 dígitos se quita el `56`. Salida
  `'+569'.str_pad((string) (entero(h) % 100000000), 8, '0', STR_PAD_LEFT)`.
- **Nombre**: `trim` + `mb_strtolower`. Salida `NOMBRES[entero(h) % 20].' '.APELLIDOS[(entero(h) >> 8) % 20]` con las
  listas fijas: NOMBRES = Alejandra, Benjamín, Camila, Diego, Elena, Felipe, Gabriela, Hugo, Isidora, Joaquín,
  Javiera, Lucas, Martina, Nicolás, Olivia, Pablo, Renata, Sebastián, Trinidad, Vicente; APELLIDOS = Araya, Bravo,
  Castro, Díaz, Espinoza, Fuentes, González, Herrera, Jara, Lagos, Muñoz, Navarro, Orellana, Pizarro, Quiroga, Rojas,
  Silva, Tapia, Vergara, Zúñiga. **No garantiza unicidad** (400 combinaciones; nombres no son claves).
- **Texto**: largo `L = min(mb_strlen(valor), TEXTO_MAX)`; salida = `bin2hex(h)` repetido y cortado a `L` (solo
  `[0-9a-f]`). `''` → `''`.
- **Fecha**: `1950-01-01 + (entero(h) % 20089) días` (hasta 2004-12-31); si la entrada trae hora, salida
  `YYYY-MM-DD 00:00:00` (y `+00` si la entrada traía zona).
- **Nulo**: siempre `null`.
- **Unicidad y distinción** (Rut, Correo, Telefono y Texto con `L ≥ 8`): memo por formato `clave(h0) → seudónimo` y
  `seudónimo → true`. Si el candidato ya fue asignado a OTRA entrada, o es igual a la entrada normalizada, se prueba
  `n = 1, 2, …` hasta 1000; al agotarlos, `ErrorDeGraduacion("no se pudo generar un seudónimo único (<formato>)")`.
  Nombre y Fecha solo cambian `n` si el candidato es igual a la entrada. El memo guarda HMAC y seudónimos, nunca la
  entrada.

**ReglasDeAnonimizacion (reglas exactas).**
- Archivo: `<raiz>/docs/legal/registro-tratamiento.json`. Falta → `ErrorDeGraduacion('falta docs/legal/registro-tratamiento.json: correr php artisan registro:tratamiento --formato=json en el MVP')`.
  `realpath` fuera de `<raiz>` → mensaje con `fuera del MVP`. JSON inválido → `no es JSON válido`. `actividades` que no
  sea lista, o una actividad sin `tabla`/`campo` string → `registro-tratamiento.json mal formado`.
- Actividad con `categoria` ausente, vacía o `"FALTA"` → **rechazo** con todas juntas:
  `registro 21.719: columnas personales sin categoría: clientes.rut, ordenes.email_contacto` (orden alfabético).
- **Formato de una columna del registro: cuatro niveles, gana el primero que resuelve.** Una columna del registro
  nunca se copia en claro: el último nivel siempre da Texto.
  1. **`formato` de la actividad** (clave ausente = `null`). Si es string, se compara tal cual (sin trim ni
     minúsculas) con `FORMATOS_DEL_REGISTRO`: `rut`→Rut, `correo`→Correo, `telefono`→Telefono, `nombre`→Nombre,
     `texto`→Texto, `binario`→Nulo. Cualquier otro valor no nulo (otro string, número, lista) →
     `ErrorDeGraduacion('registro 21.719: formato desconocido en <tabla>.<campo>')` (el valor no se copia al mensaje).
  2. **`categoria` exacta** (solo si `formato` es `null`): `categoria` con trim + minúsculas ∈
     `CATEGORIAS_DE_FORMATO` → ese formato. `texto`, `fecha`, `binario` o `nulo` como categoría **no** cuentan
     (siguen al nivel 3).
  3. **Nombre de la columna** (minúsculas), primera regla que calce:
     `/(^|_)(rut|run)(_|$)/` → Rut; `/(^|_)(email|correo|mail)(_|$)/` → Correo;
     `/(^|_)(telefono|fono|celular|movil|phone|whatsapp)(_|$)/` → Telefono;
     `/(^|_)(nombres?|apellidos?|name|razon_social)(_|$)/` → Nombre.
  4. **Texto.**
- Ajuste por tipo Postgres (`information_schema.columns.data_type`), **después** de los cuatro niveles y sea cual sea
  el que resolvió: texto (`character varying`, `text`, `character`, `citext`) usa el formato de arriba (Nulo incluido);
  `date`, `timestamp without time zone`, `timestamp with time zone` → Fecha; cualquier otro tipo → Nulo. Si el
  resultado es Nulo y la columna es NOT NULL →
  `ErrorDeGraduacion('columna personal <t>.<c> (<tipo>, NOT NULL): sin formato de anonimización')`.
- **Red de seguridad por nombre** (columna de tipo texto que NO está en el registro): Rut, Correo y Telefono con las
  mismas expresiones, y `/(^|_)(password|contrasena|remember_token|two_factor_secret|two_factor_recovery_codes)(_|$)/`
  → Texto. `origen = 'nombre'`. **Nombre no entra en la red** (rompería `roles.name`/`permissions.name`).

**PasoCopiaVerificacion — orden exacto de `ejecutar`.** Todo `ErrorDeGraduacion` y `\PDOException` termina en
`ResultadoDePaso::rechazo`; de un `PDOException` el motivo es `error de Postgres <SQLSTATE> al <fase> (<tabla>)`, sin
`getMessage()`.
1. `GRADUAR_ORIGEN_URL` del entorno (nunca argumento) → si falta: `falta GRADUAR_ORIGEN_URL`.
2. `GRADUAR_VERIFICACION_URL` → si falta: `falta GRADUAR_VERIFICACION_URL`.
3. `destino->mismaBaseQue(origen)` → `la base de verificación no puede ser el origen`.
4. `destino->base()` debe terminar en `_verificacion` o `_test` → si no:
   `la base de verificación (<base>) debe terminar en _verificacion o _test: se vacía antes de copiar`.
5. `ReglasDeAnonimizacion::desdeRegistro($ctx->origen->raiz)`.
6. Origen: `origenSoloLectura` + `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` (una sola foto para copia, conteos y
   sumas). Tablas = `tablas(DE_SISTEMA + FUERA_DE_VERIFICACION)`. Si una tabla copiada tiene FK hacia una excluida →
   `la tabla <t> referencia a <excluida>, que no se copia a verificación`.
7. Destino: cada tabla copiada debe existir con el mismo conjunto de columnas → si no:
   `la base de verificación no tiene el esquema del MVP: <t>` (el runbook migra antes; G2 no crea esquema).
8. Destino, una transacción: `TRUNCATE "public"."t1", … RESTART IDENTITY CASCADE`; si `ciclos()` no está vacío,
   `SET LOCAL session_replication_role = replica`, y si falla (42501) →
   `FK cíclicas en <tablas>: la base de verificación necesita un rol que pueda fijar session_replication_role`.
9. Por tabla, en orden: `DECLARE c NO SCROLL CURSOR FOR SELECT <columnas no generadas> FROM "public"."t"`,
   `FETCH FORWARD 1000`, anonimizar con `ReglasDeAnonimizacion::columna()` + `Anonimizador::seudonimo()`, `INSERT`
   multi-fila preparado (lote = `min(1000, intdiv(60000, ncolumnas))`, `OVERRIDING SYSTEM VALUE` si hay identidad
   ALWAYS, identificadores entre comillas dobles). Bind por tipo PHP: null→PARAM_NULL, bool→PARAM_BOOL,
   int→PARAM_INT, resource (bytea)→PARAM_LOB con `stream_get_contents`, resto→PARAM_STR.
10. Secuencias: por columna con `pg_get_serial_sequence`, `setval(seq, COALESCE(MAX(col), 1), MAX(col) IS NOT NULL)`.
11. `COMMIT` destino. Verificación: `Conteos::de` origen (misma foto) = destino, si no `conteo distinto en <t>`;
    huérfanos por cada FK del destino = 0, si no `FK rota en <t> -> <ref>`; suma de control de columnas NO personales
    `md5(string_agg(md5(ROW(c…)::text), '' ORDER BY md5(ROW(c…)::text)))` igual en ambos lados, si no
    `suma de control distinta en <t>`.
12. `ok(['verificacion' => ['conteos' => …, 'columnas_anonimizadas' => ['tabla.campo' => 'formato', …],
    'columnas_por_nombre' => ['tabla.campo', …], 'excluidas' => […], 'fk_verificadas' => int,
    'sumas_verificadas' => int, 'destino_sha256' => $destino->huella()]])` + `InformeDeDatos::registrar($dir,
    'verificacion', …)`. Nada de URL, host ni valores: `destino_sha256` es la huella de `<host>:<puerto>/<base>` de
    `GRADUAR_VERIFICACION_URL` (minúsculas, sin credenciales ni query), que la compuerta de G3 compara con la URL que
    recibe para saber que prueba la misma base que se copió.

**PasoVolcadoCorte (paso `volcar-datos`) — orden exacto.**
1. `$ctx->modo !== 'corte'` → `el volcado con datos reales solo corre con --modo=corte`.
2. `$ctx->motor !== 'postgres'` → `Postgres→MariaDB es del carril G5: no soportado todavía`.
3. `GRADUAR_ORIGEN_URL` (como arriba). Origen solo lectura + `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` +
   `SELECT pg_export_snapshot()`.
4. `versionMayor()` del volcador ≥ `intdiv(SHOW server_version_num, 10000)`, si no
   `pg_dump <c> no puede volcar un servidor <s>: instalar postgresql-client-<s> o fijar GRADUAR_PG_DUMP`.
5. Tablas = `tablas(DE_SISTEMA)`; `Conteos::de` en la misma transacción.
6. `volcar(['--format=custom', '--data-only', '--schema=public', '--no-owner', '--no-privileges',
   '--snapshot=<id>', '--exclude-table-data=public.<t>' por cada DE_SISTEMA en orden], variablesPg() +
   ['PGOPTIONS' => '-c default_transaction_read_only=on'], "$dir/volcado.dump")`. **Credenciales solo por entorno,
   nunca en argv** (argv se ve en `ps`). Timeout 3600 s.
7. `ok(['volcado' => ['archivo' => 'volcado.dump', 'sha256' => hash_file del texto plano, 'formato' => 'pg_dump -Fc',
   'motor_origen' => 'postgres', 'motor_destino' => 'postgres', 'conteos' => …]])` + `InformeDeDatos::registrar($dir, 'volcar-datos', …)`.
   G4 cifra `volcado.dump`, reemplaza `volcado.sha256` por el del cifrado y borra el texto plano.

`VolcadorPgDump::volcar`: Symfony Process con arreglo (nunca cadena de shell); stdout se escribe a `<destino>.tmp`
(creado con `0600` antes del primer byte), y al salir 0 `rename` a `<destino>`. Salida ≠ 0: borra el `.tmp` y lanza
`ErrorDeGraduacion("pg_dump falló (código <n>): <última línea de stderr, con PGPASSWORD reemplazada por *** y cortada a 200>")`.

**Origen del MVP: commit obligatorio y módulos (cambios a G1, Tarea 6).** Namespace `Generador\Graduar`.

```php
final readonly class OrigenMvp {                                      // generador/Graduar/OrigenMvp.php
    public const string CATALOGO = 'schemas/catalogo-modulos/v1.json';  // relativo a la raíz del scaffold
    public string $catalogo;                                          // 'presente' | 'ausente'
    /** $rutaCatalogo null => dirname(__DIR__, 2).'/'.self::CATALOGO (el catálogo del scaffold que corre) */
    public static function desde(string $raizDelMvp, ?string $rutaCatalogo = null): self;   // hoy :52, un solo parámetro
}
final class PasoVerificarOrigen implements Paso {                     // generador/Graduar/PasoVerificarOrigen.php
    public const string SIN_COMMIT = 'el MVP no tiene commit: la graduación prueba un commit';
    public function __construct(private readonly ?string $rutaCatalogo = null);   // hoy sin constructor
}
```

- `OrigenMvp::desde`: nuevo `private static function verificarModulos(array $mvp, ?string $rutaCatalogo): string`
  (devuelve `'presente'|'ausente'`), llamado entre la validación de `cliente` (:84-87) y `leerE2eAprobados` (:89); el
  constructor privado (:35-45) recibe el resultado y lo deja en `$catalogo`. Orden exacto:
  1. `mvp['modulos']` ausente o no lista → `mvp.json.modulos inválido: tiene que ser una lista de módulos.`
     (el esquema `mvp/v1` lo exige; `[]` es válido).
  2. Cada entrada debe ser un objeto con `id` string que calce `/^[a-z][a-z0-9-]{1,40}$/` (el `id_modulo` del
     catálogo); si no → `mvp.json.modulos inválido: cada módulo necesita un id (a-z, 0-9 y guiones).` Así un id
     arbitrario del `mvp.json` (lo arma el cliente) nunca llega a un motivo ni a la consola.
  3. Repetidos: recorriendo en orden, el primer `id` ya visto → **`módulo repetido: <id>`** (exacto, sin punto final).
  4. Catálogo: si `$rutaCatalogo` no es un archivo → `'ausente'` y **no se valida contra él**. Si existe: JSON con
     `modulos` lista de objetos con `id` string; si no cumple →
     `schemas/catalogo-modulos/v1.json no es un catálogo de módulos válido.` (se falla cerrado: es un archivo del
     scaffold, no del cliente). El primer `id` del MVP, en orden, que no esté en el catálogo →
     **`módulo desconocido: <id>`**. Los repetidos se comprueban antes que los desconocidos.
- `PasoVerificarOrigen::ejecutar` (:26-41): `OrigenMvp::desde($ctx->origen->raiz, $this->rutaCatalogo)` (:29); si
  `commitEn()` da `null` → `ResultadoDePaso::rechazo(self::SIN_COMMIT)` (sin datos). Si hay commit:
  `ok(['mvp_origen' => ['repo' => …, 'commit' => <sha>, 'version' => …, 'catalogo' => $origen->catalogo]])`
  (`'catalogo' => 'ausente'` cuando el scaffold no trae el catálogo). `schemas/graduacion/v1.schema.json:50-69` no
  cierra `mvp_origen` y `ValidadorDeGraduacion::erroresDeMvpOrigen` (:328-348) no rechaza claves extra: no se tocan.
- `commitEn()` (:44-60): el comando pasa a `[$git, '-c', 'core.fsmonitor=false', '-C', $raiz, 'rev-parse', 'HEAD']`
  (el repo lo arma el cliente; mismo criterio que G3 P1) y solo devuelve la salida si es un sha de 40 hex
  (`ValidadorDeGraduacion::esSha40`); cualquier otra cosa (sin git, sin repo, `git init` sin commits) → `null`.
- `ComandoGraduar::execute` (:108) sigue llamando `OrigenMvp::desde($raiz)` (catálogo por omisión): un módulo
  repetido o desconocido sale por :109-115 como documento `rechazado` con ese motivo.

**Registro en G1 (Tarea 7; `generador/Consola/ComandoGraduar.php`).**
`public static function pasosPorOmision(string $modo = 'verificacion'): array` (hoy :63-66, sin parámetro):
`verificacion` → `[PasoVerificarOrigen, PasoCopiaVerificacion]`; `corte` → `[PasoVerificarOrigen,
PasoCopiaVerificacion, PasoVolcadoCorte]` (la verificación va siempre primero, spec §6.2 fase 3; G3 inserta su
compuerta entre ambos). Como el constructor (:56-60) resuelve los pasos antes de conocer `--modo`, la propiedad pasa a
`private readonly ?array $pasos` (se guarda lo inyectado, `null` si nada) y `execute` (:132) usa
`new CorredorDeFases($this->pasos ?? self::pasosPorOmision($opciones['modo']))`. Nombres de fase, en orden de corte:
`verificar-origen`, `verificacion`, `volcar-datos`. Con `APORTES` real: una verificación en verde termina
`rechazado` con motivo exacto `faltan pasos: volcar-datos, compuerta-e2e`; un corte sin la compuerta de G3,
`faltan pasos: compuerta-e2e`.
`graduacion.json` solo lleva `volcado` (clave del contrato §6.2.1); `verificacion` queda en `estado.json` y
`datos.json`: `DocumentoDeGraduacion::armar` (:29) descarta la clave `verificacion` de los datos de las fases
(`unset($doc['verificacion'])` tras `$doc = $datos`).

## Preparación (no se commitea)

Postgres efímero y script de Pest con `pdo_pgsql` + `pg_dump` (el host no los tiene). Crear
`.superpowers/minimax/graduar-g2/pest-pg.sh` (`.superpowers/` está en `.gitignore:54`):

```bash
#!/usr/bin/env bash
# Uso: bash .superpowers/minimax/graduar-g2/pest-pg.sh <ruta de tests>
set -euo pipefail
docker inspect graduar-g2-pg >/dev/null 2>&1 || docker run -d --rm --name graduar-g2-pg \
  -e POSTGRES_USER=sistema -e POSTGRES_PASSWORD=sistema_pass -e POSTGRES_DB=postgres \
  -p 127.0.0.1:55432:5432 postgres:17-alpine >/dev/null
for _ in $(seq 1 30); do docker exec graduar-g2-pg pg_isready -U sistema -d postgres >/dev/null 2>&1 && break; sleep 1; done
exec docker run --rm --network host --user "$(id -u):$(id -g)" -v "$PWD":/app -w /app \
  -e GRADUAR_TEST_PG_URL=postgresql://sistema:sistema_pass@127.0.0.1:55432/postgres \
  --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=1G vendor/bin/pest "$@"
```

Todo lo pesado va por `~/bin/carga-segura graduar-g2 -- …`. Al terminar el carril: `docker stop graduar-g2-pg`.

Fixtures nuevos en `tests/Generador/fixtures/graduar-datos/` (`fixtures/registro` ya existe y es de otra cosa):

- `esquema.sql` (se aplica al origen Y al destino):
  ```sql
  CREATE TABLE clientes (id bigserial PRIMARY KEY, rut varchar(12) NOT NULL UNIQUE, email varchar(255) NOT NULL UNIQUE,
    nombre varchar(255) NOT NULL, notas text NULL, creado_en timestamptz NOT NULL DEFAULT now());
  CREATE TABLE ordenes (id bigserial PRIMARY KEY, cliente_id bigint NOT NULL REFERENCES clientes(id),
    email_contacto varchar(255) NULL, total integer NOT NULL, estado varchar(20) NOT NULL);
  CREATE TABLE migrations (id serial PRIMARY KEY, migration varchar(255) NOT NULL, batch integer NOT NULL);
  CREATE TABLE sessions (id varchar(255) PRIMARY KEY, payload text NOT NULL);
  ```
- `datos.sql` (solo origen; datos ficticios):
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
  INSERT INTO migrations (migration, batch) VALUES ('0001_01_01_000000_create_users_table', 1);
  INSERT INTO sessions (id, payload) VALUES ('s1', 'carga-de-sesion-secreta');
  ```
- `registro-tratamiento.json`: `{"version":1,"generado_en":"2026-11-28","actividades":[…],"faltantes":[]}` con
  actividades `clientes.rut` (`identificacion`), `clientes.email` (`contacto`), `clientes.nombre` (`identificacion`),
  `clientes.notas` (`otros`), `ordenes.email_contacto` (`contacto`); cada una con `modelo`, `finalidad`,
  `base_licitud`, `conservacion`, `destinatarios`, `medidas` = `"FALTA"` (G2 no los mira) y `"formato": null` (la
  forma real del contrato de dev-8d; con `null` el fixture resuelve por los niveles 3 y 4).
- `pg_dump-falso` (`#!/bin/sh`, modo 100755 en git): con `--version` imprime `pg_dump (PostgreSQL) ${FALSO_VERSION:-18.0}`;
  si no, escribe en `$FALSO_REGISTRO` una línea por argumento, luego `env-PG:<nombre>` por cada variable `PG*` (solo el
  nombre) y `clave-presente` si `PGPASSWORD` no está vacía; si `FALSO_FALLA=1` escribe en stderr
  `pg_dump: error: autenticación fallida para clave-falsa-123` y sale 3; si no, imprime `PGDMP-falso` en stdout y sale 0.

Soporte de tests `tests/Generador/Graduar/Datos/Soporte/PostgresDePrueba.php` (se carga con `require_once`; no es
`*Test.php`): `motivoSinPostgres(): ?string` (`'sin la extensión pdo_pgsql'` / `'Sin GRADUAR_TEST_PG_URL ni
PORTABILIDAD_PGSQL_HOST: la copia contra Postgres real no se probó'` / null); `urlAdminDePrueba(): string`
(`GRADUAR_TEST_PG_URL`, si no `postgresql://{PORTABILIDAD_PGSQL_USERNAME|sistema}:{PASSWORD}@{HOST}:{PORT|5432}/{DATABASE|sistema_portabilidad_test}`);
`crearBaseDePrueba(string $sufijo): string` (`CREATE DATABASE "graduar_<8 hex>_<sufijo>"`, devuelve su URL y la anota);
`borrarBasesDePrueba(): void` (`DROP DATABASE IF EXISTS … WITH (FORCE)`, en `afterEach`); `cargarSql(string $url, string $archivo)`;
`contextoDePrueba(string $modo, string $motor = 'postgres'): ContextoDeGraduacion` (parte de `Prueba::mvpSinCommit()` de
`tests/Generador/Graduar/ayudas.php` —copia de `fixtures/mvp-minimo` en un temp único, que `Prueba::limpiar()` borra;
sin git a propósito: estos pasos no leen el commit y la imagen de `pest-pg.sh` **no trae `git`** (comprobado 29-nov).
`mvpSinCommit()` se agrega a `ayudas.php` en la Tarea 4 con el cuerpo actual de `Prueba::mvp()` (:32-39), que pasa a
llamarlo; la Tarea 6 solo le suma el commit a `mvp()`—,
agrega `docs/legal/registro-tratamiento.json` del fixture, `dirGraduacion` = `<temp>/graduacion`, estado con
`IdentidadDeGraduacion::de($origen, $motor, $modo)`).
Los casos con Postgres real empiezan con `if ($m = motivoSinPostgres()) { $this->markTestSkipped($m); }`.

## Tarea 1 — Anonimizador y Formato (unidad pura)

Test `tests/Generador/Graduar/Datos/AnonimizadorTest.php`. Sales fijas: `A = str_repeat('a', 32)`, `B = str_repeat('b', 32)`.
- RUT `12.345.678-5` con A: calza `/^\d{2}\.\d{3}\.\d{3}-[\dK]$/`, `Anonimizador::rutValido()` es true, es `!==`
  `'12.345.678-5'`; otra instancia con A da exactamente el mismo; una con B da otro distinto (y también válido).
- `12345678-5` con A: calza `/^\d{8}-[\dK]$/` y es igual al seudónimo de `12.345.678-5` sin los puntos.
- `20.347.878-k` y `20.347.878-K` con A dan el mismo seudónimo.
- `rutValido`: `12.345.678-5`, `9.876.543-3`, `11.111.111-1`, `20.347.878-K` true; `12.345.678-6` false.
- Correo: `Ana.Perez@Correo-Falso.cl` y ` ana.perez@correo-falso.cl ` dan el mismo, que calza
  `/^[0-9a-f]{16}@ejemplo\.invalid$/`; dos llamadas en la misma instancia (como dos tablas) y una instancia nueva con A
  dan el mismo; con B, otro.
- Teléfono: `+56 9 1234 5678`, `56912345678` y `912345678` dan el mismo, calza `/^\+569\d{8}$/` y es `!== '+56912345678'`.
- Nombre `Ana Pérez`: resultado ∈ combinaciones `NOMBRES × APELLIDOS` (formato `'<Nombre> <Apellido>'`), `!== 'Ana Pérez'`,
  estable con A.
- Texto: `str_repeat('x', 5000)` → `mb_strlen === 200` y calza `/^[0-9a-f]+$/`; `'llamar después de las 18'` →
  largo 24 y solo hex; `''` → `''`.
- Fecha: `1985-03-14` → calza `/^\d{4}-\d{2}-\d{2}$/`, entre `1950-01-01` y `2004-12-31`, `!==` la entrada;
  `1985-03-14 10:00:00` → termina en ` 00:00:00`; `1985-03-14 10:00:00+00` → termina en ` 00:00:00+00`.
- `null` → `null` para cada `Formato` (dataset con los 7 casos); `Formato::Nulo` con `'x'` → `null`.
- Unicidad: los 2000 RUT válidos de cuerpo `10000000..10001999` (DV calculado en el test) dan 2000 seudónimos distintos,
  todos válidos; 2000 correos `persona{i}@correo-falso.cl` dan 2000 distintos.
- Sal de 31 bytes → `\InvalidArgumentException`. `print_r($anon, true)` y `var_dump` capturado con `ob_start` no
  contienen `aaaaaaaa` y sí `[oculta]`.
- `conSalAleatoria()` dos veces sobre el mismo correo dan seudónimos distintos.

Verificación:
- `bash $S/verificar.sh graduar-g2 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos/AnonimizadorTest.php'`
- `bash $S/verificar.sh graduar-g2 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos/AnonimizadorTest.php'`

## Tarea 2 — ReglasDeAnonimizacion (registro 21.719 + red por nombre)

Test `tests/Generador/Graduar/Datos/ReglasDeAnonimizacionTest.php` (unidad pura; cada caso escribe su registro en un
temp único copiando el fixture y lo modifica):
- Con el fixture: `columna('clientes','rut','character varying',false)->formato === Formato::Rut`, `origen === 'registro'`;
  `clientes.email` → Correo; `clientes.nombre` → Nombre; `clientes.notas` (`text`) → Texto; `ordenes.email_contacto` → Correo.
- Red por nombre: `('users','password','character varying',false)` → Texto, `origen 'nombre'`; `('users','email',…)` →
  Correo, `origen 'nombre'`; `('contactos','telefono_movil','text',true)` → Telefono; `('roles','name','character varying',false)`
  → `null`; `('ordenes','total','integer',false)` → `null`; `('ordenes','estado','character varying',false)` → `null`.
- **Prioridad del formato** (dataset; cada fila agrega UNA actividad al registro y llama
  `columna('clientes', <campo>, 'character varying', false)`; en todas `origen === 'registro'`):

  | Nivel | campo | `formato` | `categoria` | Esperado |
  |---|---|---|---|---|
  | 1 formato | `identificador` | `"rut"` | `otros` | `Formato::Rut` |
  | 1 formato | `casilla` | `"correo"` | `otros` | `Formato::Correo` |
  | 1 formato | `anexo` | `"telefono"` | `otros` | `Formato::Telefono` |
  | 1 formato | `alias` | `"nombre"` | `otros` | `Formato::Nombre` |
  | 1 gana al nombre de columna | `email` | `"texto"` | `contacto` | `Formato::Texto` |
  | 1 gana a la categoría | `codigo` | `"telefono"` | `correo` | `Formato::Telefono` |
  | 2 categoría, `formato: null` | `dato_a` | `null` | `rut` | `Formato::Rut` |
  | 2 categoría, `formato: null` | `dato_b` | `null` | `correo` | `Formato::Correo` |
  | 2 categoría, `formato: null` | `dato_c` | `null` | `telefono` | `Formato::Telefono` |
  | 2 categoría, `formato: null` | `dato_d` | `null` | `nombre` | `Formato::Nombre` |
  | 2 categoría, clave `formato` ausente | `dato_e` | (sin la clave) | `rut` | `Formato::Rut` |
  | 2 con trim y mayúsculas | `dato_f` | `null` | `" Correo "` | `Formato::Correo` |
  | 2 gana al nombre de columna | `email_alterno` | `null` | `telefono` | `Formato::Telefono` |
  | 2 no acepta `texto`: baja al 3 | `email_trabajo` | `null` | `texto` | `Formato::Correo` |
  | 3 nombre de columna | `rut_representante` | `null` | `identificacion` | `Formato::Rut` |
  | 3 nombre de columna | `correo_personal` | `null` | `contacto` | `Formato::Correo` |
  | 3 nombre de columna | `telefono_movil` | `null` | `contacto` | `Formato::Telefono` |
  | 3 nombre de columna | `razon_social` | `null` | `identificacion` | `Formato::Nombre` |
  | 4 texto | `observacion` | `null` | `otros` | `Formato::Texto` |
  | 4 texto, clave `formato` ausente | `detalle` | (sin la clave) | `salud (dato sensible)` | `Formato::Texto` |

- `formato: "binario"`: `columna('clientes','foto','bytea',true)` → `Formato::Nulo`; `('clientes','foto','text',true)`
  → `Formato::Nulo`; `('clientes','foto','bytea',false)` → `ErrorDeGraduacion` que contiene `clientes.foto` y
  `sin formato de anonimización`.
- `formato` desconocido: `clientes.rut` con `formato: "iban"` → `ErrorDeGraduacion` con mensaje exacto
  `registro 21.719: formato desconocido en clientes.rut` (no contiene `iban`); lo mismo con `formato: 7` y con
  `formato: "RUT"` (el nivel 1 no normaliza).
- El tipo manda sobre el nivel 1: `clientes.nacimiento` con `formato: "rut"` y tipo `date` → `Formato::Fecha`;
  `clientes.puntaje` con `formato: "telefono"`, tipo `integer`, nullable → `Formato::Nulo`.
- `ReglasDeAnonimizacion::FORMATOS_DEL_REGISTRO === ['rut','correo','telefono','nombre','texto','binario']` y
  `CATEGORIAS_DE_FORMATO === ['rut','correo','telefono','nombre']`.
- Tipo: actividad `clientes.fecha_nacimiento` con tipo `date` → Fecha; `clientes.preferencias` `jsonb` nullable → Nulo;
  `jsonb` NOT NULL → `ErrorDeGraduacion` con `clientes.preferencias` y `sin formato de anonimización`.
- `categoria: "FALTA"` en `clientes.rut` y ausente en `ordenes.email_contacto` → un solo `ErrorDeGraduacion` cuyo
  mensaje es exactamente `registro 21.719: columnas personales sin categoría: clientes.rut, ordenes.email_contacto`.
- Sin archivo → mensaje contiene `docs/legal/registro-tratamiento.json`; JSON roto → `no es JSON válido`; actividad
  sin `campo` → `mal formado`; `docs/legal/registro-tratamiento.json` symlink a un archivo fuera del temp → `fuera del MVP`.

Verificación:
- `bash $S/verificar.sh graduar-g2 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos/ReglasDeAnonimizacionTest.php'`
- `bash $S/verificar.sh graduar-g2 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos'`

## Tarea 3 — UrlPostgres y ConexionPostgres

Test `tests/Generador/Graduar/Datos/UrlPostgresTest.php` (unidad) y `ConexionPostgresTest.php` (Postgres real):
- `desde('postgresql://sistema:clave%40secreta@db.ejemplo.invalid:6543/mvp_taller?sslmode=require', 'X')`:
  `dsn() === 'pgsql:host=db.ejemplo.invalid;port=6543;dbname=mvp_taller;sslmode=require'`, `usuario() === 'sistema'`,
  `base() === 'mvp_taller'`, `redactada() === 'postgresql://sistema:***@db.ejemplo.invalid:6543/mvp_taller'`,
  `variablesPg() === ['PGHOST'=>'db.ejemplo.invalid','PGPORT'=>'6543','PGDATABASE'=>'mvp_taller','PGUSER'=>'sistema','PGPASSWORD'=>'clave@secreta','PGSSLMODE'=>'require']`;
  `print_r` y `var_dump` del objeto no contienen `secreta`.
- `huella()` de la URL de arriba `=== '22979890a205974f7152b14cc623025107d2c0621373dab8a28e38558b46f988'`
  (sha256 de `db.ejemplo.invalid:6543/mvp_taller`); `postgresql://OTRO:otra-clave@DB.Ejemplo.Invalid:6543/MVP_Taller`
  da la misma (credenciales y query no cuentan, todo en minúsculas); `postgres://y:2@db.local/a` →
  `'cb7994907ad3fc488ef19d5757a65b0d729dba6f2b46ba2e5b658bc85b3e88cf'` (sha256 de `db.local:5432/a`: puerto por
  omisión); otra base u otro puerto → otra huella.
- `postgres://u:p@h/b` → puerto 5432 y sin `PGSSLMODE`. `mismaBaseQue`: `postgresql://x:1@DB.local:5432/a` vs
  `postgres://y:2@db.local/a` → true; otra base → false.
- Rechazos (`ErrorDeGraduacion`, y el mensaje nunca contiene la clave `clave-x`): `mysql://u:clave-x@h/b` →
  contiene `postgres://`; `postgresql://u:clave-x@h` (sin base) → contiene `base`; `postgresql://u:clave-x@h/mvp;host=evil`
  → contiene `base`; `postgresql://u:clave-x@evil;port=1/b` → contiene `host`; `?sslmode=nada` → contiene `sslmode`.
- `desdeEntorno('GRADUAR_ORIGEN_URL', [])` → mensaje exacto `falta GRADUAR_ORIGEN_URL`.
- Postgres real: `origenSoloLectura($url)->exec('CREATE TABLE intruso (id int)')` lanza `PDOException` con
  `errorInfo[0] === '25006'`; `destino($url)` sí crea y borra la tabla; conectar a un puerto cerrado con clave
  `clave-super-secreta` → `ErrorDeGraduacion` que contiene `***` y `SQLSTATE` y no contiene `clave-super-secreta`.

Verificación:
- `bash $S/verificar.sh graduar-g2 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos/UrlPostgresTest.php'`
- `bash $S/verificar.sh graduar-g2 3 '~/bin/carga-segura graduar-g2 -- bash .superpowers/minimax/graduar-g2/pest-pg.sh tests/Generador/Graduar/Datos'`

## Tarea 4 — EsquemaPostgres, Conteos, InformeDeDatos y PasoCopiaVerificacion

Test `tests/Generador/Graduar/Datos/PasoCopiaVerificacionTest.php` (Postgres real; origen `crearBaseDePrueba('origen_test')`
con `esquema.sql` + `datos.sql`; destino `crearBaseDePrueba('verificacion')` con `esquema.sql`; entorno inyectado
`['GRADUAR_ORIGEN_URL' => …, 'GRADUAR_VERIFICACION_URL' => …]`; anonimizador con sal A):
- `nombre() === 'verificacion'`; resultado `ok`; `datos['verificacion']['conteos'] === ['clientes' => 3, 'ordenes' => 3]`;
  `excluidas` contiene `migrations` y `sessions`; `fk_verificadas === 1`; `sumas_verificadas === 2`;
  `datos['verificacion']['destino_sha256'] === UrlPostgres::desde($urlDestino, 'X')->huella()`, calza `/^[0-9a-f]{64}$/`
  y es distinta de la huella del origen; la misma clave está en `graduacion/datos.json`;
  `columnas_anonimizadas === ['clientes.email'=>'correo','clientes.nombre'=>'nombre','clientes.notas'=>'texto','clientes.rut'=>'rut','ordenes.email_contacto'=>'correo']`.
- Destino: `count(*)` de `clientes` y `ordenes` = 3; `sessions` = 0 y `migrations` = 0 (no se copiaron);
  `SELECT count(*) FROM ordenes o LEFT JOIN clientes c ON c.id = o.cliente_id WHERE c.id IS NULL` = 0.
- Ninguna celda PII original: para cada uno de `12.345.678-5`, `9.876.543-3`, `11.111.111-1`,
  `ana.perez@correo-falso.cl`, `bruno@correo-falso.cl`, `carla@correo-falso.cl`, `Ana Pérez`, `Bruno Díaz`,
  `Carla Soto`, `llamar después de las 18`, `cliente frecuente del taller`, `carga-de-sesion-secreta`: no aparece en
  `SELECT json_agg(t)::text` de `clientes`, `ordenes` ni `sessions` del destino, ni en `json_encode($resultado->datos)`,
  ni en ningún archivo bajo `graduacion/`.
- Mismo seudónimo entre tablas: `ordenes.email_contacto` (id 1) del destino `===` `clientes.email` (id 1) del destino.
  `ordenes.email_contacto` (id 2) sigue `NULL`; `clientes.notas` (id 2) sigue `NULL`. Todos los `clientes.rut` del
  destino cumplen `Anonimizador::rutValido`.
- No PII intacta: `SELECT sum(total)` de `ordenes` = 24000 y `estado` por id igual al origen; `creado_en` igual.
- Secuencias: `INSERT INTO clientes (rut, email, nombre) VALUES ('1-9','z@ejemplo.invalid','Z') RETURNING id` en el
  destino devuelve 4.
- Idempotencia: correr el paso dos veces seguidas sobre el mismo destino → ok y los mismos conteos (el TRUNCATE limpia).
- `graduacion/datos.json` existe, permisos `0600`, tiene la clave `verificacion` y no contiene `postgresql://`, `sistema_pass` ni `127.0.0.1`.
- Rechazos (motivo exacto o contenido): sin `GRADUAR_ORIGEN_URL` → `falta GRADUAR_ORIGEN_URL` (sin tocar ninguna base);
  destino = origen → `la base de verificación no puede ser el origen`; destino `…/graduar_x_prod` → contiene
  `debe terminar en _verificacion o _test`; destino sin `ordenes` → `la base de verificación no tiene el esquema del MVP: ordenes`;
  registro con `clientes.rut` en `FALTA` → contiene `sin categoría` y `clientes.rut`; destino con
  `CREATE UNIQUE INDEX ON ordenes (estado)` (dos `pagada`) → contiene `23505` y `ordenes` y **no** contiene `pagada`;
  el origen no cambió tras cualquier corrida (mismos conteos y sin tabla nueva).
- Candado de fugas `tests/Generador/Graduar/Datos/SinFugasEnDatosTest.php` (unidad): ningún `generador/Graduar/Datos/*.php`
  contiene `getMessage()`, `echo `, `print_r(`, `var_dump(`, `error_log(`, `STDERR` ni `shell_exec(`/`exec(`/`passthru(`/`system(`
  (las llamadas a procesos son Symfony Process con arreglo).
- `EsquemaPostgres` (en el mismo archivo, Postgres real): con `esquema.sql`, `tablas(TablasExcluidas::DE_SISTEMA) === ['clientes', 'ordenes']`;
  con una tabla extra `categorias (id bigserial PK, padre_id bigint REFERENCES categorias(id))`, `ciclos()` la incluye.

Verificación:
- `bash $S/verificar.sh graduar-g2 4 --rojo '~/bin/carga-segura graduar-g2 -- bash .superpowers/minimax/graduar-g2/pest-pg.sh tests/Generador/Graduar/Datos/PasoCopiaVerificacionTest.php tests/Generador/Graduar/Datos/SinFugasEnDatosTest.php'`
- `bash $S/verificar.sh graduar-g2 4 '~/bin/carga-segura graduar-g2 -- bash .superpowers/minimax/graduar-g2/pest-pg.sh tests/Generador/Graduar/Datos'`
- `bash $S/verificar.sh graduar-g2 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos'` (en el host:
  los casos con Postgres se saltan con el motivo `sin la extensión pdo_pgsql`; los de unidad en verde)

## Tarea 5 — VolcadorPgDump y PasoVolcadoCorte

Test `tests/Generador/Graduar/Datos/VolcadorPgDumpTest.php` (unidad con `fixtures/graduar-datos/pg_dump-falso`, sin Postgres):
- `versionMayor()` con `FALSO_VERSION=16.4` → 16 (el volcador acepta entorno extra para el falso).
- `volcar(['--format=custom','--data-only'], ['PGPASSWORD' => 'clave-falsa-123', 'PGUSER' => 'u', 'FALSO_REGISTRO' => $reg], $dest)`:
  `$dest` existe, empieza con `PGDMP`, permisos `0600`, no queda `$dest.tmp`; `$reg` contiene `--format=custom`,
  `env-PG:PGPASSWORD` y `clave-presente`, y **no** contiene `clave-falsa-123`.
- Con `FALSO_FALLA=1`: `ErrorDeGraduacion` con `código 3`, sin `clave-falsa-123` (sí `***`); ni `$dest` ni `$dest.tmp` existen.

Test `tests/Generador/Graduar/Datos/PasoVolcadoCorteTest.php`:
- Unidad: `(new PasoVolcadoCorte)->nombre() === 'volcar-datos'`, y es el mismo valor que
  `(new ReflectionClassConstant(CorredorDeFases::class, 'APORTES'))->getValue()['volcado']` (candado: si G1 renombra la
  fase, este test lo dice). Contexto `modo=verificacion` → rechazo exacto
  `el volcado con datos reales solo corre con --modo=corte`;
  `motor=mariadb` y `modo=corte` → contiene `G5`; sin `GRADUAR_ORIGEN_URL` → `falta GRADUAR_ORIGEN_URL`.
- Unidad con Postgres real y `pg_dump-falso` con `FALSO_VERSION=9.6` → contiene `no puede volcar un servidor`.
- Postgres real + `pg_dump` real (se salta con `markTestSkipped('sin pg_dump ≥ versión del servidor: no se probó el volcado real')`
  si `GRADUAR_PG_DUMP`/`pg_dump` no existe o es más viejo): ok; `graduacion/datos.json` tiene la clave `volcar-datos`;
  `datos['volcado']['conteos'] === ['clientes' => 3, 'ordenes' => 3]`; `formato === 'pg_dump -Fc'`; `sha256 ===
  hash_file('sha256', graduacion/volcado.dump)`; el archivo empieza con `PGDMP` y tiene `0600`; si hay `pg_restore`,
  `pg_restore --list` del archivo no menciona `migrations` ni `sessions` en entradas `TABLE DATA`, y restaurado con
  `pg_restore --data-only` en una base nueva con `esquema.sql` deja 3 y 3 filas; ningún archivo de `graduacion/` salvo
  `volcado.dump` contiene `ana.perez@correo-falso.cl`; ningún archivo de `graduacion/` contiene `sistema_pass`.

Verificación:
- `bash $S/verificar.sh graduar-g2 5 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Datos/VolcadorPgDumpTest.php'`
- `bash $S/verificar.sh graduar-g2 5 '~/bin/carga-segura graduar-g2 -- bash .superpowers/minimax/graduar-g2/pest-pg.sh tests/Generador/Graduar/Datos'`

## Tarea 6 — Origen: commit obligatorio y módulos contra el catálogo (toca G1)

Código: `generador/Graduar/OrigenMvp.php` y `generador/Graduar/PasoVerificarOrigen.php` según §Contrato «Origen del
MVP». No se tocan `ValidadorDeGraduacion`, `GraduacionJson`, `schemas/graduacion/v1.schema.json` ni
`schemas/catalogo-modulos/` (lo trae F1; G2 solo lo lee si está).

Soporte, `tests/Generador/Graduar/ayudas.php` (clase `Prueba`, :26-102):
- `Prueba::mvp()` (:32-39) pasa a devolver un MVP **con commit**: tras `mvpSinCommit()` (Tarea 4), corre con Symfony Process (arreglos,
  entorno `['GIT_CONFIG_GLOBAL' => '/dev/null', 'GIT_CONFIG_NOSYSTEM' => '1']`, `mustRun`) `git init -q <dir>`,
  `git -C <dir> add -A` y `git -C <dir> -c user.name=Prueba -c user.email=prueba@ejemplo.invalid -c commit.gpgsign=false
  commit -q --no-verify -m 'mvp de prueba'`. `mvpModificado()` (:49-59) y `modificarMvp()` (:79-86) quedan iguales
  (cambian `mvp.json` después del commit: el árbol queda sucio, pero HEAD existe).
- Nuevos: `Prueba::commitDe(string $dir): string` (`git -C <dir> rev-parse HEAD`, trim);
  `Prueba::catalogo(array $ids): string` (escribe en un `Prueba::dir()` un `v1.json`
  `{"formato":"hefesto.catalogo-modulos/v1","modulos":[{"id":…,"version":"1.0.0"},…]}` y devuelve su ruta);
  `Prueba::sinCatalogo(): string` (`Prueba::dir().'/no-existe.json'`).

Tests de G1 que cambian (los demás quedan intactos):
- `OrigenMvpTest.php:198-211` («la fase verificar-origen anota de qué MVP se gradúa»): suma
  `datos['mvp_origen']['commit'] === Prueba::commitDe($dir)`, que calza `/^[0-9a-f]{40}$/`, y
  `datos['mvp_origen']['catalogo']` ∈ `['presente','ausente']`.
- `ComandoGraduarTest.php:66-86`, `:154-166` y `:230-282` (los cuatro de reanudación con `PasoContador`) **no cambian
  de texto**, pero solo siguen en verde porque `Prueba::mvp()` ahora trae commit: sin él, `verificar-origen` rechaza y
  el contador corre 0 veces. Es la razón de cambiar el helper y no cada caso.
- `EstadoDeGraduacionTest.php:29,60,90,103,123` usan `'commit' => null` como dato literal del estado (no pasan por el
  paso): no cambian. `GraduacionJsonTest.php` no cambia.

Casos nuevos en `tests/Generador/Graduar/OrigenMvpTest.php` (contexto como en :199-201; `$cat = Prueba::catalogo(['login-mfa','arcop','reportes'])`):
- **Sin commit:** `$dir = Prueba::mvpSinCommit()` → `(new PasoVerificarOrigen)->ejecutar($ctx)`: `ok === false`,
  `motivo === 'el MVP no tiene commit: la graduación prueba un commit'` (`=== PasoVerificarOrigen::SIN_COMMIT`),
  `datos === []`.
- **`git init` sin commits** (HEAD sin nacer): `mvpSinCommit()` + `git init -q` → mismo motivo exacto.
- **Con commit:** `Prueba::mvp()` → `ok === true` y `commit === Prueba::commitDe($dir)`.
- Fixture con `$cat`: `OrigenMvp::desde($dir, $cat)->catalogo === 'presente'` (sus módulos `login-mfa` y `arcop` están).
- **Repetido:** `modulos = [login-mfa 1.0.0, arcop 1.0.0, login-mfa 1.1.0]` → `ErrorDeGraduacion` con mensaje exacto
  `módulo repetido: login-mfa`, con `$cat` **y** con `Prueba::sinCatalogo()` (no depende del catálogo).
- **Desconocido:** `modulos = [login-mfa, inventario-magico]` con `$cat` → mensaje exacto
  `módulo desconocido: inventario-magico`.
- **Catálogo ausente:** el mismo `modulos` con `Prueba::sinCatalogo()` → no lanza y `->catalogo === 'ausente'`.
- **Repetido antes que desconocido:** `modulos = [fantasma, login-mfa, fantasma]` con `$cat` → `módulo repetido: fantasma`.
- **Forma:** `modulos` ausente → contiene `mvp.json.modulos inválido`; `modulos: "arcop"` → ídem; entrada sin `id` e
  `id: "../../etc"` → mensaje exacto `mvp.json.modulos inválido: cada módulo necesita un id (a-z, 0-9 y guiones).`
  (no contiene `etc`); `modulos: []` → no lanza.
- **Catálogo roto:** archivo con `{}` y archivo con `no-es-json` → contiene `no es un catálogo de módulos válido`.
- **Catálogo por omisión:** `OrigenMvp::desde(Prueba::mvp())->catalogo === (is_file(base_path(OrigenMvp::CATALOGO)) ? 'presente' : 'ausente')`
  (verde antes y después de que F1 entre a `feature/graduar`).
- **Paso con catálogo:** `(new PasoVerificarOrigen(Prueba::sinCatalogo()))->ejecutar($ctx)` → `ok` y
  `datos['mvp_origen']['catalogo'] === 'ausente'`; con `new PasoVerificarOrigen($cat)` → `'presente'`; con `$cat` y el
  MVP con `inventario-magico` (se modifica después de armar el contexto) → `ok === false`,
  `motivo === 'módulo desconocido: inventario-magico'`.

Casos nuevos en `tests/Generador/Graduar/ComandoGraduarTest.php` (binario real, `binarioGraduar`, :45-51):
- `binarioGraduar(Prueba::mvpSinCommit(), '--json')` → código 1; `graduacionDe($dir)['estado'] === 'rechazado'`,
  `['motivo'] === 'el MVP no tiene commit: la graduación prueba un commit'`; la salida JSON trae
  `pasos['verificar-origen'] === 'rechazo'`; el documento no tiene la clave `mvp_origen`.
- `Prueba::mvpModificado` con `modulos = [login-mfa, arcop, arcop]` → código 1 y `motivo === 'módulo repetido: arcop'`.
- `Prueba::mvp()` con `--json` → `pasos['verificar-origen'] === 'ok'`,
  `graduacionDe($dir)['mvp_origen']['commit'] === Prueba::commitDe($dir)` y `['mvp_origen']['catalogo']` ∈
  `['presente','ausente']` (el documento sale `rechazado` por los pasos que faltan, pero lleva lo que anotó la fase).

Verificación:
- `bash $S/verificar.sh graduar-g2 6 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/OrigenMvpTest.php tests/Generador/Graduar/ComandoGraduarTest.php'`
- `bash $S/verificar.sh graduar-g2 6 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`
- `bash $S/verificar.sh graduar-g2 6 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress generador/Graduar'`

## Tarea 7 — Registro de los pasos en ComandoGraduar

Código: `generador/Consola/ComandoGraduar.php` (:50-66 y :132) y `generador/Graduar/DocumentoDeGraduacion.php` (:29),
según §Contrato «Registro en G1».

Test `tests/Generador/Graduar/PasosDeDatosRegistradosTest.php` (fuera de `Datos/`: usa `Prueba::mvp()`, que necesita
`git`, y la imagen de `pest-pg.sh` no lo trae) y ajuste de `tests/Generador/Graduar/ComandoGraduarTest.php` (G1):
- `array_map(fn ($p) => $p->nombre(), ComandoGraduar::pasosPorOmision('verificacion')) === ['verificar-origen', 'verificacion']`
  (no contiene `volcar-datos`); `pasosPorOmision()` sin argumento da lo mismo; con `'corte'` contiene
  `verificar-origen`, `verificacion` y `volcar-datos` en ese orden relativo (se compara la subsecuencia, para que la
  compuerta de G3 pueda ir en medio) y **no** contiene ningún paso llamado `corte`.
- `binarioGraduar()` (`ComandoGraduarTest.php:45-51`) pasa a lanzar el proceso con el entorno
  `['GRADUAR_ORIGEN_URL' => false, 'GRADUAR_VERIFICACION_URL' => false]` (Symfony Process: `false` quita la variable
  heredada), para que ningún caso de G1 toque una base real aunque el entorno la tenga definida.
- `bin/scaffold graduar <Prueba::mvp()>` sale 1 y `graduacion.json` tiene `estado: rechazado` y
  `motivo: falta GRADUAR_ORIGEN_URL`. **Test de G1 que cambia:** `ComandoGraduarTest.php:66-86` pasa de
  `->toStartWith('faltan pasos:')` (:76) a `->toBe('falta GRADUAR_ORIGEN_URL')` y su título deja de decir «todavía no
  lo aprueba» por los pasos que faltan (es el efecto buscado de G2, no una regresión); el resto de sus aserciones
  (cliente, slug, imagen, plan, canal, modulos) queda igual. `:154-166` (`--json`) sigue con `verificar-origen => ok` y
  suma `pasos['verificacion'] === 'rechazo'`. Los casos `:230-282` inyectan sus pasos y no cambian.
- `bin/scaffold graduar <Prueba::mvp()> --modo=corte` sin las variables sale 1 con el mismo motivo y no crea
  `graduacion/volcado.dump`.
- `APORTES` real: `(new CorredorDeFases([$falso]))->correr($ctx, $estado)['motivo'] === 'faltan pasos: compuerta-e2e'`
  cuando `$falso` es un `Paso` de prueba con `nombre() === 'volcar-datos'` que devuelve
  `ok(['volcado' => ['sha256' => str_repeat('a', 64)]])`; con un paso de prueba llamado `verificacion` que devuelve
  `ok(['verificacion' => ['conteos' => []]])` → `'faltan pasos: volcar-datos, compuerta-e2e'`.
- `DocumentoDeGraduacion::armar($mvp, ['verificacion' => ['conteos' => ['clientes' => 3]], 'volcado' => ['sha256' => str_repeat('a', 64)]], 'rechazado', 'x')`
  no tiene la clave `verificacion` y sí `volcado`.

Verificación:
- `bash $S/verificar.sh graduar-g2 7 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/PasosDeDatosRegistradosTest.php'`
- `bash $S/verificar.sh graduar-g2 7 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`

## Tarea final

- `bash $S/verificar.sh graduar-g2 final '~/bin/carga-segura graduar-g2 -- bash -c "php -d memory_limit=2G vendor/bin/pest tests/Generador && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"'`
- `bash $S/verificar.sh graduar-g2 final '~/bin/carga-segura graduar-g2 -- bash .superpowers/minimax/graduar-g2/pest-pg.sh tests/Generador/Graduar/Datos'`
  (solo `Datos/`: los tests de `tests/Generador/Graduar/*.php` necesitan `git` y la imagen no lo trae; esos corren en el host, línea de arriba)
- `bash $S/verificar.sh graduar-g2 final 'red-team-fuzzer .'` y `bash $S/verificar.sh graduar-g2 final 'universal-pattern-detector --with-semgrep .'`
  (salida 1 = hallazgo alto: se corrige).
- `ElGeneradorNoViajaNiContaminaTest` y `LosTestsDelGeneradorNoViajanTest` en verde (van en la suite de arriba); si exigen
  registrar `fixtures/graduar-datos` o `Graduar/Datos/Soporte`, hacerlo. `pg_dump-falso` queda con modo 100755 en git
  (`git ls-files -s` lo muestra).
- `docker stop graduar-g2-pg`. Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Cifrado `age`, sha256 del cifrado, borrado del texto plano y `aprobacion-cliente.json` (G4); Postgres→MariaDB (G5);
  archivos de Storage de Supabase y `storage.objects` (v2); compuerta (G3).
- Crear el esquema en la base de verificación (lo hace el runbook con las migraciones del MVP) y el delta final del corte.
- Anonimizar PII dentro de columnas JSON/JSONB (se anulan si son nullable o se rechazan); `activity_log` no va a verificación.
- `ci.yml`, `generador.yml` y cualquier workflow (zona sensible; ver dudas), `composer.json`/`composer.lock` (no se agregan
  dependencias: solo PDO pgsql y Symfony Process, que ya están), `tests/Pest.php` (viaja al proyecto generado).
- `docs/legal/registro-tratamiento.json` lo produce `registro:tratamiento` (dev-8d); G2 solo lo lee.
- De `mvp.json.modulos` solo se comprueban ids repetidos y desconocidos: que la `version` calce con la del catálogo y
  que el módulo no esté `planificado` no entra en este carril. Tampoco el árbol sucio del MVP (lo rechaza la compuerta
  de G3) ni cambios a `CorredorDeFases::APORTES`, `ValidadorDeGraduacion` o `schemas/graduacion/v1.schema.json`.

## Decisiones del arquitecto (28/29-nov) y dónde quedaron

- Formato: `formato` del registro → `categoria` exacta → nombre de columna → `texto` → §Contrato «ReglasDeAnonimizacion» y Tarea 2.
- `pg_dump` más viejo que el servidor: el test real se salta con motivo, sin tocar `ci.yml` → Tarea 5.
- FK cíclicas sin permiso para `session_replication_role`: rechazo con motivo → §Contrato «PasoCopiaVerificacion» paso 8 (Tarea 4).
- El esquema de verificación lo crea el runbook; el paso solo lo comprueba → paso 7 (Tarea 4) y Fuera de alcance.
- Nombres sin unicidad y PII fuera del registro: riesgo aceptado; la red por nombre no incluye `name`/`nombre` → Tareas 1 y 2.
- PII en JSON/JSONB: `null` si admite null, si no rechazo → Tarea 2 (ajuste por tipo) y Fuera de alcance.
- `mvp_origen.commit` obligatorio (`el MVP no tiene commit: la graduación prueba un commit`) → Tarea 6.
- Módulos repetidos/desconocidos contra `schemas/catalogo-modulos/v1.json` y `catalogo: ausente` → Tarea 6.
- El paso de corte se llama `volcar-datos` (`CorredorDeFases::APORTES`) → §Contrato «PasoVolcadoCorte», Tareas 5 y 7.
- `verificacion.destino_sha256` (huella de la base de verificación para la compuerta de G3) → `UrlPostgres::huella()` (Tarea 3) y paso 12 (Tarea 4).
- `commit` de primer nivel de `graduacion.json` = `mvp_origen.commit` (en la v1 el proyecto graduado ES el repo del
  MVP): `DocumentoDeGraduacion::armar` lo copia de los datos de `verificar-origen`; test en `ComandoGraduarTest`
  (el documento rechazado ya trae `commit` igual al HEAD del fixture). G4 reemplazará el `unset` de `verificacion`
  por una lista blanca de claves; aquí basta el `unset`.

PLAN_LISTO
