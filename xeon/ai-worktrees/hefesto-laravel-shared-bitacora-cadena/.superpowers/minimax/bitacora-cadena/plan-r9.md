# bitacora-cadena: la bitácora de privacidad encadenada con SHA-256

> Carril aprobado por César el 6-dic (vía dev-8e). Es zona sensible (privacidad y evidencia legal). Según el reparto
> de la noche del 6-dic: **construye sonnet** (opción B, en un subagente Claude) y **revisa Copilot cuenta 2**, porque
> quien construye no revisa. Se sella con `ARQ_CRITICOS=copilot,opus`.
>
> **Los tests los escribe el constructor**, en rojo primero, a partir de los criterios numerados de cada tarea. El revisor
> comprueba que cada criterio tenga su test y que ese test falle si se quita la implementación.

Repo `hefesto-laravel-shared`, rama `feature/claude-bitacora-cadena` desde `origin/develop` (base `1b7157c`, con develop integrado el 6-dic).

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

## Diagnóstico

- **La auditoría es la bitácora de privacidad.** Es la tabla `privacidad_bitacora`, con el modelo
  `src/Privacidad/Modelos/EntradaBitacora.php:24-26`. La crea
  `database/migrations/2026_08_13_000002_create_privacidad_bitacora_table.php:16-26`: `id`, `sistema`, `evento`,
  `titular` (morph), `datos` json, `user_id`, `ocurrido_en` y timestamps. Después se agregó `titular_ref`.
  `hefesto-laravel-centinela` no es auditoría (son señales y avisos). `spatie/laravel-activitylog` es dependencia dura
  (`composer.json:26`, registrado en `tests/TestCase.php:36`) y existe como segunda capa, pero no es la evidencia del
  módulo (`2026_08_13_000002…:8-10`).
- **Un solo escritor:** `BitacoraEnBaseDeDatos::registrar()` (`src/Privacidad/BitacoraEnBaseDeDatos.php:13-28`), que hace
  `EntradaBitacora::create()`. Lo llaman unos 15 flujos (Solicitudes, Consentimientos, Bloqueos, Supresiones,
  AplicarRetencion, Brechas, etc.), cada uno dentro de su propia `DB::transaction`.
- **Inmutabilidad actual:**
  - guardias del modelo (`EntradaBitacora.php:57-68`);
  - triggers de UPDATE en SQLite, MySQL/MariaDB y PostgreSQL (`InmutabilidadEnBaseDeDatos.php`): `COLUMNAS` congela
    `sistema`, `evento`, `datos`, `ocurrido_en` y `created_at`; `user_id` y `titular_id` solo pueden pasar a NULL, y
    `titular_ref` pasa una sola vez de NULL a un valor.
  - **DELETE no está cubierto** (`:24-33`).
  - Quien tiene acceso a la base puede borrar los triggers o borrar filas, y hoy nada lo detecta.
- **Triggers y migraciones viejas:** cinco migraciones viejas llaman a `proteger()` con las constantes vigentes
  (`2026_08_16_000001…:20`, `2026_08_16_000002:29`, `2026_08_16_000003:25`, `2026_08_24_000001…:80` y
  `2026_12_01_000001…:25`). `condiciones(string $driver, string $tabla)` (`InmutabilidadEnBaseDeDatos.php:310`) la
  invoca `sqlDeCreacion(string $driver, …)` (`:252-255`). Una migración que corre antes de que existan las columnas
  nuevas no puede nombrarlas en un trigger.
- **`registrarConstancia()`** (`src/Privacidad/Bitacora.php:750-759`) escribe la fila por `registrar()` y después anula
  su `user_id` con un UPDATE: entra a la cadena como cualquier otra fila, y `user_id` queda fuera del hash.
- **Mutación sancionada:** `Bitacora::desvincular()` y `registrarConstancia()` cambian `titular_type`, `titular_id`,
  `user_id` y `titular_ref` después de escrita la fila (anonimización). Esas columnas **no pueden** entrar al hash,
  porque cada anonimización rompería la cadena. Además, hashearlas reabriría la correlación que la anonimización corta:
  un `titular_id` es fácil de enumerar. `truncarAlDia` (`Bitacora.php:659-686`) solo toca `updated_at` en la bitácora,
  que queda fuera del hash.
- **Concurrencia:** no hay ningún bloqueo en la escritura de la bitácora. Dos `registrar()` concurrentes leerían la misma
  cabeza y harían una bifurcación en la cadena. Hay que serializar.
- **JSON:** `datos` es `json` en PostgreSQL (no jsonb), LONGTEXT en MariaDB y JSON en MySQL, que reordena las claves. Además el cast `array`
  (`EntradaBitacora.php:31`) serializa enums, Carbon y JsonSerializable. Por eso el hash no puede
  calcularse sobre la cadena cruda guardada: va sobre un JSON canónico.
- **Configuración:** `config/privacidad.php:10` no tiene fallback para `sistema`. `DiagnosticoCommand` ya falla con el
  sistema vacío (`DiagnosticoCommand.php:72,80-85`, y `DiagnosticoAdopcionTest.php:44` exige exit ≠ 0).
- **CI:** `ci.yml:2-6` no corre con un push a una rama feature.
- **Lectores:**
  - `hefesto-laravel-arcop-panel/src/Bitacora/LineaDeTiempo.php:40-84` (sin cambios);
  - no existe ningún verificador de integridad.

## Decisión

### 1. Columnas, índice y modelo

- Columnas nuevas, todas `->nullable()`, en `privacidad_bitacora`: `secuencia` (unsignedBigInteger), `hash_anterior`
  (char 64) y `hash` (char 64), con índice único `(sistema, secuencia)`. Los tres motores admiten varios NULL en un
  índice único. Hay una cadena por `sistema`.
- Tabla nueva `privacidad_bitacora_cabezas`: `string('sistema')->primary()`, `unsignedBigInteger('secuencia')`,
  `char('hash', 64)` y `timestamps()`.
- `EntradaBitacora`: **no** se toca `$guarded = []` (`:28`). Se agrega el cast `'secuencia' => 'integer'` y las tres
  columnas al docblock `@property`.
- Archivos nuevos de `src/Privacidad/`: `CadenaDeBitacora.php`, `SistemaDeBitacoraInvalido.php`, `MotivoDeRotura.php`,
  `ResultadoDeCadena.php` y `Console/VerificarCadenaCommand.php`.

### 2. Qué se hashea

`hash = sha256(json_canónico([secuencia, hash_anterior, sistema, evento, datos_canónicos, ocurrido_en19, creado_en19]))`.

- **Firmas fijas** (en `CadenaDeBitacora`; los dos `json_encode` llevan `JSON_THROW_ON_ERROR`, que se declara en la
  firma con `@throws \JsonException`, para que un fallo nunca termine hasheando `false`):
  - `canonico(array|int|float|string|bool|null $valor): ?string` recibe el valor PHP **ya decodificado**, nunca un JSON
    crudo, y devuelve el JSON canónico, o `null` si el valor es null. Un string se codifica como string.
  - `hash(int $secuencia, string $anterior, string $sistema, string $evento, ?string $datosCanonicos, string $ocurridoEn19, ?string $creadoEn19): string`.
    El arreglo que se hashea es `[secuencia, anterior, sistema, evento, datosCanonicos (string o null), ocurridoEn19, creadoEn19 (string o null)]`,
    codificado con los mismos flags que `canonico()`.
  - `final readonly class ResultadoDeCadena` con `bool $ok`, `?string $sistema`, `?int $secuencia`, `?int $id` y
    `?MotivoDeRotura $motivo`.
  - `enum MotivoDeRotura: string` con `hueco`, `bifurcada`, `alterada`, `cabeza_distinta` y `sin_encadenar`.
- **Canónico:**
  - la decisión lista u objeto se toma con `array_is_list($valor)` sobre el array **original**, antes de ordenar nada: si
    es lista, se recorre sin ordenar y conserva su orden; si no, se aplica `ksort($arr, SORT_STRING)` y después se baja
    la recursión, en todos los niveles (así `{"1":"a","0":"b"}` no se confunde con una lista y da el mismo canónico que
    `{"0":"b","1":"a"}`);
  - `{}` y `[]` dan el mismo canónico, porque `json_decode(…, true)` los vuelve idénticos (un array vacío); los docs lo
    declaran;
  - re-codificado con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION | JSON_THROW_ON_ERROR`;
  - dentro de `canonico()` se fija `ini_set('serialize_precision', '-1')` y se restaura el valor anterior después,
    también si la codificación lanza, para que el hash de los floats no dependa del `php.ini` de quien verifica.
- **`datos_canónicos` al escribir:** el texto se obtiene como lo guarda el modelo, con el patrón de `comoSeGuarda()`
  (`Bitacora.php:699-708`): `(new EntradaBitacora)->forceFill(['datos' => $datos])->getAttributes()['datos']`. Después se
  decodifica con `json_decode(…, true)` y pasa por `canonico()`. **Al verificar** se usa el crudo de la columna,
  decodificado y pasado por `canonico()`. La columna admite NULL (`2026_08_13_000002…:21`): si el crudo es NULL,
  `datosCanonicos` es `null` y no se decodifica nada (`json_decode(null)` está deprecado en PHP 8.4), tanto al escribir
  como al verificar y en el backfill. Si `datos` va cifrado, se hashea lo guardado, nunca el texto en claro.
- **`ocurrido_en19`:**
  - `registrar()` usa `$ocurrido = now()->startOfSecond()`, el mismo valor en el INSERT y en el hash. La columna es
    `timestamp` de precisión 0: PostgreSQL y MySQL redondean y MariaDB trunca.
  - Se hashea el literal `Y-m-d H:i:s` (los primeros 19 caracteres del crudo) en la zona de la app, **sin pasarlo a UTC**.
  - El verificador lee el valor crudo con `DB::table`, no el cast `datetime`.
- **`creado_en19`:** `registrar()` escribe `created_at` y `updated_at` iguales a `$ocurrido`. Se hashean los primeros
  19 caracteres del `created_at` crudo, o `null` si es NULL. El backfill hashea lo mismo.
- La primera fila de cada sistema lleva `hash_anterior` = 64 ceros.
- **Fuera del hash:** `titular_type`, `titular_id`, `user_id`, `titular_ref`, `updated_at` e `id`.

### 3. Serialización y toma de la cabeza

`CadenaDeBitacora::anexar(string $sistema, Closure $escribir)` es el único camino público de escritura de la cadena.
Abre **una** `DB::transaction` (un savepoint si ya hay una abierta) que cubre los tres pasos: tomar la cabeza, insertar
la fila y actualizar la cabeza. `$escribir` recibe la cabeza ya bloqueada (`secuencia` y `hash`), inserta la fila con
`secuencia + 1` y devuelve su `hash`; `anexar` actualiza la cabeza con ese par antes del commit. `registrar()` escribe
siempre por `anexar`, de modo que el candado `FOR UPDATE` se mantiene hasta después del INSERT y de la actualización
aunque `registrar()` se llame sin una transacción externa.

`CadenaDeBitacora::tomarCabeza(string $sistema): object` es un método **privado**; solo lo llaman `anexar` y
`encadenarPendientes`. Ninguna otra clase ni migración lo invoca: `registrar()` usa `anexar` y el backfill usa
`encadenarPendientes`. Sigue este orden, dentro de la transacción de quien lo llama:

1. `DB::table('privacidad_bitacora_cabezas')->where('sistema', $s)->exists()`, sin candado;
2. solo si da `false`, `insertOrIgnore(['sistema' => $s, 'secuencia' => 0, 'hash' => str_repeat('0', 64)])`;
3. `lockForUpdate()->where('sistema', $s)->first()`.

Con la cabeza ya existente nunca se emite un `insert ignore` ni un `on conflict`.

`registrar()` valida `sistema` **antes** de tomar la cabeza: no vacío y de 255 caracteres o menos, medido con
`mb_strlen` (`varchar(255)` cuenta caracteres en MariaDB y PostgreSQL), o lanza `SistemaDeBitacoraInvalido` sin insertar
nada. Motivo: en MariaDB `insertOrIgnore` compila `INSERT IGNORE`, que convierte errores en advertencias.
`tomarCabeza` no valida: el backfill y `encadenarPendientes` encadenan también las filas antiguas con `sistema = ''`.

### 4. Inmutabilidad

- Las tres columnas nuevas entran a `InmutabilidadEnBaseDeDatos::COLUMNAS_UNA_SOLA_VEZ['privacidad_bitacora']` (`:158`):
  pueden pasar de NULL a un valor una vez, que es lo que hace el backfill, y nunca cambiar un valor no nulo.
- **La cabeza no retrocede:** `privacidad_bitacora_cabezas` entra a `InmutabilidadEnBaseDeDatos` con la constante nueva
  `CONDICIONES_PROPIAS['privacidad_bitacora_cabezas']`, con su expresión por motor:
  - SQLite: `NEW."sistema" IS NOT OLD."sistema" OR NEW."secuencia" < OLD."secuencia" OR (NEW."secuencia" = OLD."secuencia" AND NEW."hash" IS NOT OLD."hash")`;
  - MySQL y MariaDB: lo mismo con `NOT (NEW.x <=> OLD.x)`;
  - PostgreSQL: lo mismo con `IS DISTINCT FROM`.

  Lleva su entrada en `MENSAJES`, de 128 caracteres o menos. DELETE de la cabeza queda fuera de alcance.
- **Firmas fijas:**
  - `sqlDeCreacion(Connection $conexion, string $tabla, string $mensaje)`;
  - `condiciones(Connection $conexion, string $tabla)`, que obtiene el driver con `$conexion->getDriverName()` y filtra
    con `$conexion->getSchemaBuilder()->hasColumn($tabla, $nombre)` las tres listas (`COLUMNAS`,
    `COLUMNAS_SOLO_HACIA_NULL` y `COLUMNAS_UNA_SOLA_VEZ`), descartando las columnas que no existen. Después agrega
    `CONDICIONES_PROPIAS[$familia][$tabla]`, donde la familia es `sqlite`, `mysql` (para mysql y mariadb) o `pgsql`.
- `proteger()` salta toda tabla con `! $conexion->getSchemaBuilder()->hasTable($tabla)` y, si `condiciones()` devuelve
  `[]`, no crea el trigger (nunca un `WHEN` vacío). `desproteger()` no usa `hasTable`, porque su `DROP … IF EXISTS` ya es
  idempotente.
- Se reinstalan los triggers en los tres motores.

### 5. Verificador y comando

`Bitacora::verificarCadena(?string $sistema = null, int $lote = 500): ResultadoDeCadena`, más el comando
`privacidad:verificar-cadena {--sistema=} {--encadenar-pendientes} {--force}` (convención `privacidad:*`), registrado en
`src/HefestoSharedServiceProvider.php:124-133`.

- **Sistemas que recorre:** la unión de `DISTINCT sistema` de la bitácora y de `privacidad_bitacora_cabezas`. Con
  `$sistema = null` los recorre en orden alfabético, devuelve la primera rotura y da `ok` solo si todos están íntegros.
- **Cabeza ausente:** si no hay cabeza, cuenta como `(0, 64 ceros)`. Hay filas encadenadas y no hay cabeza →
  `cabeza_distinta`.
- **Recorrido**, por sistema: `esperada = 1` y `previo = 64 ceros`. Va por cursor, con
  `where('secuencia', '>', $ultima)->orderBy('secuencia')->limit($lote)` sobre las filas con `secuencia` no nula, nunca
  con `chunkById` ni `lazyById`. En cada fila comprueba, en este orden:
  1. si `secuencia ≠ esperada` → `hueco` en `esperada`;
  2. si `hash` o `hash_anterior` es NULL → `alterada`;
  3. si `hash_anterior ≠ previo` → `bifurcada`;
  4. si el hash recalculado ≠ `hash` → `alterada`.

  El primer motivo corta el recorrido. Al terminar, si la última `(secuencia, hash)` ≠ la cabeza → `cabeza_distinta`.
- **Filas incompletas**, después del recorrido y de la cabeza (los motivos de la cadena tienen prioridad):
  1. una fila parcial es una fila en la que al menos una de las tres columnas (`secuencia`, `hash_anterior`, `hash`) es
     NULL y al menos una no es NULL: es `alterada`, con su `id`; las seis combinaciones parciales se prueban;
  2. **`sin_encadenar`** es solo una fila con `secuencia`, `hash_anterior` y `hash` **las tres en NULL** (por ejemplo, la
     escribió código viejo durante un despliegue), con su `id`. Se revisa al final, después de las parciales.
- **Códigos de salida del comando:** 0 si está íntegra; 1 si la cadena está rota, con el sistema, la primera secuencia
  rota y su motivo; 2 si no se pudo verificar por un `Throwable` capturado.
- **Nunca imprime `datos`** ni otra columna de contenido. Captura `Throwable` y muestra solo la clase de la excepción
  y un motivo genérico, nunca el mensaje: una `QueryException` traería el SQL con sus bindings.

### 6. `encadenarPendientes`, backfill y `--encadenar-pendientes`

- `CadenaDeBitacora::encadenarPendientes(string $sistema, int $lote = 500, ?int $hastaId = null): int`:
  - toma solo las filas con las tres columnas en NULL (`whereNull` × 3, en orden de `id`, en lotes) e **ignora las
    parciales**; con `$hastaId` no nulo, solo las de `id <= $hastaId` (las de `id > $hastaId` no se tocan);
  - **cada lote va en su propia transacción**: toma la cabeza con `tomarCabeza`, actualiza las filas del lote, actualiza
    la cabeza y hace commit. El bucle repite hasta que la consulta de pendientes devuelve vacío, así que un corte a
    mitad deja la cadena consistente hasta el último lote confirmado; devuelve cuántas filas encadenó en total;
  - escribe **solo** con `DB::table(...)->update()`, nunca por el modelo, cuyo `updating` lanza `BitacoraInmutable`
    (`EntradaBitacora.php:57-61`);
  - no verifica la cadena y nunca lanza por una rotura;
  - es idempotente: sin filas pendientes, no cambia nada.
- **Backfill** (migración 2): por cada sistema con filas pendientes, llama a `encadenarPendientes`. Lo deja pasar
  `COLUMNAS_UNA_SOLA_VEZ`, sin desproteger nada ni usar DDL dentro de la transacción. No valida el contenido: las filas
  antiguas con `sistema = ''` se encadenan con su propia cadena.
- **`--encadenar-pendientes`** (la negativa ante una cadena rota o una fila parcial vive en el **comando**, no en
  `encadenarPendientes`), para que no sirva para blanquear filas falsas:
  - exige `--sistema`; si falta, sale ≠ 0 sin tocar nada;
  - rechaza, con exit ≠ 0 y sin tocar nada, un `--sistema` distinto de `config('privacidad.sistema')`;
  - llama antes a `verificarCadena($sistema)` y se niega a correr, sin tocar nada, si el motivo es cualquiera distinto
    de `sin_encadenar` (una fila parcial es `alterada`);
  - imprime la lista de las filas pendientes con `id`, `evento` y `ocurrido_en` (nunca `datos`) **antes** de confirmar, y
    guarda el máximo `id` listado (`$hastaId`) y los `id` listados;
  - sin `--force` y en modo interactivo: `confirm(…, default: false)`; si la respuesta es no, sale 1 sin tocar nada;
  - sin `--force` y sin interacción: sale 1 sin tocar nada;
  - el encadenado y el evento `bitacora.pendientes_encadenados` van en la misma `DB::transaction`. Al abrirla, el
    comando vuelve a consultar los pendientes con `id <= $hastaId` y, si ese conjunto difiere del listado, **aborta con
    salida 1 sin tocar nada** (cierra la ventana entre el listado y el encadenado, en la que se podría sembrar una fila
    que el operador no vio). Después llama a `encadenarPendientes($sistema, hastaId: $hastaId)`;
  - el evento lleva en `datos` solo `ids` (como máximo los primeros 1000) y `total`: `datos` está congelada y su
    invariante es nombres de campo, nunca valores (`AnonimizacionDelGrafoTest.php:546-547`). Quién lo ejecutó va en la
    columna `user_id`, que `registrar()` llena con `Auth::id()` (`null` desde la consola sin usuario) y que puede
    anonimizarse. Ese evento entra a la cadena;
  - al terminar imprime cuántas filas encadenó y sus `id`.

### 7. Migraciones

- `database/migrations/2026_12_06_000001_encadenar_la_bitacora.php`: columnas, índice, tabla de cabezas, colación (punto
  8) y `proteger()`.
  - `down()`, en este orden exacto:
    1. `InmutabilidadEnBaseDeDatos::desproteger($conexion)`;
    2. `dropUnique` del índice `(sistema, secuencia)`;
    3. `dropColumn(['secuencia', 'hash_anterior', 'hash'])`;
    3b. solo en mysql y mariadb, con el guardia desprotegido: `$table->string('sistema')->collation($colacionPrevia)->change()`
        sobre `privacidad_bitacora` (punto 8);
    4. `Schema::dropIfExists('privacidad_bitacora_cabezas')`;
    5. `proteger($conexion)`.
- `database/migrations/2026_12_06_000002_encadenar_las_filas_existentes.php`: backfill, que llama a
  `encadenarPendientes` por sistema. Su `down()` es un no-op declarado, con un comentario del porqué: volver los hashes
  a NULL lo rechaza el trigger.
- Los tests de la Tarea 3 invocan la migración 2 con
  `(require dirname(__DIR__, 2).'/database/migrations/2026_12_06_000002_encadenar_las_filas_existentes.php')->up()`.

### 8. Colación

- En la migración 1, solo para mysql y mariadb y antes de crear el índice:
  `if (in_array(DB::connection()->getDriverName(), ['mysql', 'mariadb'], true)) { … }` con
  `$table->string('sistema')->collation('utf8mb4_bin')->change()` sobre `privacidad_bitacora`. Es DDL, así que el
  trigger no lo ve.
- La columna `sistema` de `privacidad_bitacora_cabezas` lleva `->collation('utf8mb4_bin')` bajo el mismo `if`.
- El `down()` lee al empezar `TABLE_COLLATION` de `information_schema.TABLES` con
  `TABLE_SCHEMA = DATABASE()` y `TABLE_NAME = 'privacidad_bitacora'` (sin el esquema podría leer la tabla de otra base
  del mismo servidor) y la guarda como `$colacionPrevia`; el paso 3b del `down()` (punto 7) vuelve a esa colación.
- Resultado: `sistema` se compara distinguiendo mayúsculas en los tres motores, y `'Soporte'` y `'soporte'` tienen
  cadenas distintas.

### 9. Motores y reglas de los tests

- **«Tres motores» = SQLite, MariaDB 11 y PostgreSQL 17**, los de `ci.yml`. MySQL queda **no probado**, declarado en el
  CHANGELOG y en los docs. La lógica por motor trata `mysql` igual que `mariadb`.
- Los casos de MariaDB y PostgreSQL **solo se prueban en CI** (`ci.yml`, jobs `test-mariadb` y `test-pgsql`): el plan no
  tiene `## Docker permitido`, así que el constructor no levanta `tools/pest-mariadb.sh`.
- **Rechazos esperados:** todo UPDATE o INSERT que se espera rechazado y no es la última sentencia del test va como
  `expect(intento(fn () => …))->toThrow(QueryException::class)` (`tests/Pest.php:8-20`), igual que en
  `InmutabilidadEnPostgresTest.php:34-36`.
- **Sin test concurrente:** `RefreshDatabase` no hace commit y PHP corre en un hilo.
- **Ediciones permitidas a tests existentes**, solo dos:
  - `tests/TestCase.php::defineEnvironment`: `$app['config']->set('privacidad.sistema', 'pruebas')`;
  - `tests/Privacidad/AnonimizacionDelGrafoTest.php:549`: suma `hash`, `hash_anterior` y `secuencia` a
    `$conservadas['privacidad_bitacora']`, con el comentario «no guardan ningún valor del titular: son la huella de la
    cadena».

### 10. Cambio que rompe

Sin `PRIVACIDAD_SISTEMA`, o con más de 255 caracteres, `registrar()` lanza `SistemaDeBitacoraInvalido`.
`DiagnosticoCommand` conserva su hallazgo del sistema vacío y suma el caso de más de 255 caracteres, con el título
`PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres` (en `revisarIdentidadDelSistema()`, que mide con `mb_strlen`, no con `strlen`).

### Riesgos declarados (van a docs y al CHANGELOG)

- **Candado:** dura hasta el commit de la transacción del flujo que envuelve a `registrar()`, así que las escrituras de
  bitácora de un sistema quedan en fila detrás del flujo más largo (`desvincular()`, `AplicarRetencion`), con riesgo de
  deadlock si el flujo ya tomó otros candados.
- **Deadlock en la primera escritura:** la primera escritura concurrente de un sistema nuevo puede dar un deadlock en
  InnoDB. El texto exacto: «el flujo recibe un `QueryException` (1213) y falla; el paquete no reintenta; el llamador
  debe reintentar la operación completa». No se agrega ningún reintento. Las escrituras siguientes no emiten `insert`.
- **`--encadenar-pendientes` certifica filas que el paquete no vio escribir:** quien tiene INSERT puede sembrar filas
  con las tres columnas en NULL, y el operador las blanquea al correr el comando. Los docs y la EIPD dicen: «revisar los
  `id` listados antes de confirmar».
- **Zona horaria:** en MySQL y MariaDB el hash depende de que no cambie la zona horaria de la sesión (`time_zone`),
  porque la columna es `timestamp`. Si cambia, todo da `alterada`.
- **Adoptante que sustituyó `RegistroDeEvidencia`** (el escenario que reconoce `Bitacora.php:742-746`): deja filas que
  aparecen como `sin_encadenar` en la tabla del paquete, o no deja ninguna.
- **MySQL no probado** (punto 9).

### Límite declarado (va a docs y a la EIPD)

La cadena **detecta** la alteración o el borrado de una fila, pero no lo impide. Quien tiene escritura total sobre la
base puede recalcular toda la cadena. Sin un ancla externa no se detecta un DELETE de la cola junto con un DELETE de la
fila de la cabeza y su reinserción. Para cubrir eso hay que anclar la cabeza fuera de la base: exportarla de forma
periódica a un registro externo o firmarla con una clave fuera de la base. Eso queda fuera de alcance y se propone como
carril aparte.

**Lo que la cadena no detecta** (los documentos lo listan): cambios en `titular_type`, `titular_id`, `user_id`,
`titular_ref`, `updated_at` e `id`.

## Patrones de diseño (Refactoring Guru)

No se propone ninguno. La cadena es una propiedad de los datos y el verificador es un recorrido lineal. Un Chain of
Responsibility o un Decorator sobre `RegistroDeEvidencia` agregaría indirección sin un segundo caso de uso: el contrato
tiene una sola implementación.

## Tarea 1: columnas, cabeza y escritura encadenada

**Archivos:**
- las dos migraciones (`2026_12_06_000001_encadenar_la_bitacora.php` y `2026_12_06_000002_encadenar_las_filas_existentes.php`);
- `src/Privacidad/BitacoraEnBaseDeDatos.php`, `src/Privacidad/Modelos/EntradaBitacora.php` e `InmutabilidadEnBaseDeDatos.php`;
- `src/Privacidad/CadenaDeBitacora.php` (`canonico`, `hash`, `anexar`, `tomarCabeza` privado y `encadenarPendientes`) y
  `src/Privacidad/SistemaDeBitacoraInvalido.php`;
- `tests/TestCase.php` y `tests/Privacidad/AnonimizacionDelGrafoTest.php` (las dos ediciones permitidas);
- `tests/Privacidad/BitacoraCadenaTest.php`, `tests/Privacidad/CadenaDeBitacoraTest.php` (test unitario de `canonico()` y
  `hash()`) y `tests/Privacidad/BitacoraCadenaMigracionesTest.php`;
- los tests de inmutabilidad que sumen casos.

Esta tarea no usa `verificarCadena()`: se escribe en la Tarea 2. Cuando un criterio necesita comprobar un hash, lee la
fila cruda con `DB::table` y recalcula con `CadenaDeBitacora::hash(...)`.

**Criterios** (cada uno con su test, escrito en rojo antes del código):
1. Dos `registrar()` seguidos:
   - secuencias 1 y 2;
   - `hash_anterior` de la primera fila en 64 ceros, y el de la segunda igual al `hash` de la primera;
   - los dos `hash` son hex de 64 caracteres;
   - la cabeza queda en `(2, hash de la segunda)`.
2. `registrar()` escribe `created_at` y `updated_at` iguales a `ocurrido_en`, y `EntradaBitacora::secuencia` es un
   entero (cast).
3. Dos sistemas tienen cadenas independientes, y las dos empiezan en 1.
4. `'Soporte'` y `'soporte'` tienen cadenas distintas, cada una desde 1. **Tiene que correr en MariaDB.** Solo en
   MariaDB, además, `information_schema.COLUMNS.COLLATION_NAME` es `utf8mb4_bin` para la columna `sistema` de
   `privacidad_bitacora` y de `privacidad_bitacora_cabezas`, filtrando por `TABLE_SCHEMA = DATABASE()`.
5. Un `registrar()` dentro de una transacción con rollback no deja fila ni mueve la cabeza.
6. **Microsegundos:** con `Carbon::setTestNow('2026-01-01 10:00:00.700000')` y `registrar()`, el `hash` guardado es
   igual a `CadenaDeBitacora::hash(...)` recalculado con `substr(ocurrido_en, 0, 19)`, `substr(created_at, 0, 19)` y
   `canonico(json_decode(datos, true))` de la fila cruda leída con `DB::table`. Corre en los tres motores.
7. **Canónico de punta a punta:** `registrar()` con un `datos` que trae claves anidadas desordenadas, `ñ`, `/`, el float
   `1.0`, un enum respaldado, `[]` y `null`. El `hash` guardado es igual al recalculado como en el criterio 6. Corre en
   los tres motores.
8. Un `UPDATE` de `hash`, `hash_anterior` o `secuencia` sobre un valor no nulo falla en los tres motores, y el de NULL a
   un valor pasa una vez.
9. Lo ya protegido no se pierde: `titular_type`, `titular_id` y `user_id` siguen pudiendo pasar a NULL; un UPDATE de
   `titular_ref` sobre un valor no nulo sigue siendo rechazado; `titular_ref` pasa una vez de NULL a un valor.
10. **La cabeza no retrocede**, en los tres motores: un UPDATE con `NEW.secuencia < OLD.secuencia`, o con la misma
    secuencia y un `hash` distinto, falla; avanzarla pasa.
11. **Toma de la cabeza:**
    - en MariaDB y PostgreSQL, la consulta de la cabeza lleva `for update` (se ve en `DB::listen`); en SQLite se marca
      `skip`, con el motivo escrito;
    - con la cabeza ya existente, `DB::listen` no ve ningún `insert ignore` ni `on conflict` en `registrar()`, y
      tampoco en `encadenarPendientes()` (en los tres motores).
12. **En los tres motores:** un INSERT directo con una `(sistema, secuencia)` repetida falla por el índice único.
13. Con `config('privacidad.sistema')` vacío, `null` o de 256 caracteres, `registrar()` lanza `SistemaDeBitacoraInvalido`
    y no inserta nada. Con 255 `ñ` (medido con `mb_strlen`), `registrar()` **pasa** y la fila queda guardada, en los
    tres motores.
14. **Ciclo de migraciones** (sin `DatabaseMigrations` ni `migrate:fresh` dentro del test). El test hace, en este orden:
    1. `(require …/2026_12_06_000002_encadenar_las_filas_existentes.php)->down()`;
    2. `(require …/2026_12_06_000001_encadenar_la_bitacora.php)->down()`;
    3. `->up()` de la 1 y luego `->up()` de la 2.

    Comprueba con `hasColumn` y `hasTable` que existen las columnas y la tabla de cabezas, y que los criterios 8, 9 y 10
    siguen cumpliéndose (los triggers están puestos). Corre en SQLite y PostgreSQL, donde el DDL es transaccional; en
    MariaDB va como `skip` con el motivo escrito (cada DDL hace un commit implícito, que rompe `RefreshDatabase`). El
    `migrate:fresh` en limpio ya lo cubre el arranque de cada job, porque `RefreshDatabase` migra desde cero.
15. `proteger()` no falla con una tabla ausente y no crea un trigger cuando `condiciones()` devuelve `[]` (nunca un
    `WHEN` vacío); `condiciones()` descarta las columnas que no existen. `MENSAJES['privacidad_bitacora_cabezas']` tiene
    128 caracteres o menos.
16. **Test unitario de `canonico()`** (`CadenaDeBitacoraTest.php`):
    - `canonico(json_decode('{"b":1,"a":{"d":1,"c":2},"l":[2,1]}', true))` y la versión con las claves reordenadas dan
      exactamente `{"a":{"c":2,"d":1},"b":1,"l":[2,1]}`, y los dos hashes son iguales;
    - la lista conserva su orden;
    - un caso con las claves `"10a"`, `9` y `10` en dos órdenes distintos da el mismo canónico;
    - `json_decode('{"1":"a","0":"b"}', true)` y `json_decode('{"0":"b","1":"a"}', true)` dan el mismo canónico (la
      decisión lista u objeto se toma sobre el array original), y `canonico` de `{}` y de `[]` dan el mismo resultado;
    - `canonico('{"a":1}') === "\"{\\\"a\\\":1}\""`: un string se codifica como string;
    - `canonico(null)` da `null`;
    - `canonico(NAN)` lanza `JsonException` y no devuelve `false`.
17. **`serialize_precision`:** con `ini_set('serialize_precision', '17')` antes de llamar, `canonico(0.1)` da `0.1`, y
    después de la llamada `ini_get('serialize_precision')` sigue siendo `'17'`, también cuando `canonico()` lanza.
18. **Respuesta conocida de `hash()`** (`CadenaDeBitacoraTest.php`): `CadenaDeBitacora::hash(1, str_repeat('0', 64),
    'pruebas', 'x', '{"a":1}', '2026-01-01 10:00:00', '2026-01-01 10:00:00')` es igual a
    `hash('sha256', '<literal>')`, donde el literal es el `json_encode` escrito a mano en el test:
    `[1,"0000000000000000000000000000000000000000000000000000000000000000","pruebas","x","{\"a\":1}","2026-01-01 10:00:00","2026-01-01 10:00:00"]`.
    No se calcula con `json_encode` en el test. Además, cambiar solo uno de los siete argumentos (`secuencia`,
    `anterior`, `sistema`, `evento`, `datosCanonicos`, `ocurridoEn19`, `creadoEn19`) cambia el hash, y `creadoEn19 = null`
    da un hash distinto del de un valor.
19. **Tests existentes:** la suite completa pasa con las dos ediciones permitidas (`tests/TestCase.php` y
    `AnonimizacionDelGrafoTest.php:549`). `DiagnosticoAdopcionTest.php:30` (`''`) y `RetencionTest.php:218` (`null`)
    siguen pisando el valor de `tests/TestCase.php` y siguen verdes. Si un test existente fuera de esas dos ediciones
    falla por el nuevo valor por defecto de `privacidad.sistema`, el constructor escribe `bloqueo.md` con archivo:línea y
    **para**: no lo arregla.

20. **Una sola transacción cubre los tres pasos.** Todos los tests corren dentro de la transacción de `RefreshDatabase`, así
    que el test captura `$base = DB::transactionLevel()` antes de `registrar()` y, con `DB::listen`, comprueba que el
    SELECT `for update` de la cabeza, el INSERT en `privacidad_bitacora` y el UPDATE de `privacidad_bitacora_cabezas`
    ocurren con `DB::transactionLevel() > $base`. En SQLite el `for update` no se emite: ese SELECT se omite del
    chequeo, con el motivo escrito, y se comprueban el INSERT y el UPDATE.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo: `bash $S/verificar.sh bitacora-cadena 1 --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaTest.php tests/Privacidad/CadenaDeBitacoraTest.php tests/Privacidad/BitacoraCadenaMigracionesTest.php'`
- Verde (suite completa): `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
- PHPStan: `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint: `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`

## Tarea 2: verificador y comando

**Archivos:**
- `src/Privacidad/Bitacora.php` (`verificarCadena`);
- `src/Privacidad/ResultadoDeCadena.php` y `src/Privacidad/MotivoDeRotura.php`;
- `src/Privacidad/Console/VerificarCadenaCommand.php`;
- el registro en `src/HefestoSharedServiceProvider.php:124-133`;
- `tests/Privacidad/BitacoraCadenaVerificacionTest.php`.

**Criterios** (en los tres motores, sin DDL ni tocar triggers). Los casos de alteración se hacen con `DELETE` e `INSERT`
con el mismo `id`, `secuencia`, `hash_anterior` y `hash`, pero otro valor en la columna alterada (el vector de
`InmutabilidadEnBaseDeDatos.php:35-46`):
1. Una cadena íntegra de 5 filas da `ok`, y el comando sale 0.
2. **Alterada, `datos`:** da `alterada` en la 3, y el comando sale 1.
3. **Alterada, `created_at`:** un DELETE+INSERT que cambia solo `created_at` de la fila 3 da `alterada` en la 3.
4. **Alterada, `evento`:** un DELETE+INSERT que cambia solo `evento` de la fila 3 da `alterada` en la 3.
5. **Alterada, `ocurrido_en`:** un DELETE+INSERT que cambia solo `ocurrido_en` de la fila 3 da `alterada` en la 3.
6. **Cambio de `sistema` con la misma secuencia:** el sistema A tiene 3 filas y el sistema B tiene 2. Un DELETE+INSERT de
   la fila 3 de A pasa a `sistema = 'B'` con la misma `secuencia`, `hash_anterior` y `hash`. `verificarCadena('A')` da
   `cabeza_distinta` (su última fila desapareció) y `verificarCadena('B')` da `bifurcada` en la 3.
7. **Hueco:** `DELETE` de la secuencia 3 da `hueco` en la 3.
8. **Bifurcada:** después de 2 filas, insertar la `secuencia = 3` con `hash_anterior = hash(1)` y un `hash` bien
   calculado sobre su propio contenido. Da `bifurcada` en la 3.
9. **Cola recortada:** `DELETE` de la última fila da `cabeza_distinta`.
10. Borrar todas las filas de un sistema da `cabeza_distinta`.
11. Con filas encadenadas y sin fila de cabeza, da `cabeza_distinta`.
12. Borrar una fila del medio y, además, intentar retroceder la cabeza: el UPDATE de la cabeza falla por el trigger.
    Sin ese UPDATE, el verificador da `hueco`.
13. **Sin encadenar:** una fila insertada con `secuencia`, `hash_anterior` y `hash` en NULL da `sin_encadenar` con su
    `id`. Si además hay una rotura de la cadena, gana el motivo de la rotura.
14. **Filas parciales:** una fila con alguna de las tres columnas no nula y otra nula da `alterada` con su `id`, en cada
    una de las seis combinaciones parciales. Una fila dentro del recorrido (con `secuencia`) y `hash` o `hash_anterior`
    NULL también da `alterada`. Gana sobre `sin_encadenar`.
15. **Mutación sancionada:**
    - con `actingAs` un usuario, registrar filas con un titular, y luego correr `desvincular()` y `registrarConstancia()`;
    - se comprueba que al menos una fila quedó con `titular_id` NULL y `titular_ref` no nulo, y que la fila de la
      constancia quedó con `user_id` NULL;
    - aun así la cadena da `ok`.
16. **Sin fugas y código 2:** se siembra un marcador único en `datos`.
    - En los casos 2 a 14, la salida del comando no contiene el marcador.
    - Con un `QueryException` forzado sin DDL, el comando sale 2 y la salida contiene `QueryException` y no contiene
      `MARCADOR`, `select` ni `privacidad_`. Se fuerza con
      `DB::beforeExecuting(fn () => throw new QueryException('testing', 'select … MARCADOR', ['MARCADOR'], new \PDOException('MARCADOR')))`.
17. **Lotes:** con `lote: 2` y 5 filas, la cadena íntegra da `ok` y la alterada en la 4 da `alterada` en la 4.
18. **Varios sistemas:** `verificarCadena(null)` con dos sistemas y la rotura en el segundo (el orden alfabético) devuelve
    esa rotura con el sistema; da `ok` solo si ambos están íntegros. Un sistema que solo existe en
    `privacidad_bitacora_cabezas` también se recorre.
19. **Microsegundos:** con `Carbon::setTestNow('2026-01-01 10:00:00.700000')` y `registrar()`, `verificarCadena()` da `ok`.
20. **Canónico de punta a punta:** `registrar()` con un `datos` que trae claves anidadas desordenadas, `ñ`, `/`, el float
    `1.0`, un enum respaldado, `[]` y `null`. Después `verificarCadena()` da `ok`.
21. **`--encadenar-pendientes`, con un test por cada conducta:**
    - sin `--sistema`, sale ≠ 0 sin tocar nada;
    - con un `--sistema` distinto de `config('privacidad.sistema')`, sale ≠ 0 sin tocar nada;
    - sin `--force` y con `expectsConfirmation(…, 'no')`, sale 1 sin tocar nada;
    - sin `--force` y con `--no-interaction`, sale 1 sin tocar nada;
    - con `--force` y filas `sin_encadenar`, las encadena y después `verificarCadena()` da `ok`;
    - con una cadena rota (cualquier motivo distinto de `sin_encadenar`) o con una fila parcial, sale ≠ 0 sin tocar nada;
    - la salida lista `id`, `evento` y `ocurrido_en` de cada fila pendiente antes del `confirm`, cuántas filas encadenó y
      sus `id`, y nunca `datos` (con el marcador sembrado);
    - registra el evento `bitacora.pendientes_encadenados` con `datos` que trae solo `ids` (como máximo los primeros 1000)
      y `total`, y sin la clave `user_id`; la columna `user_id` de esa fila es igual al usuario autenticado (o `null` sin
      usuario); y ese evento entra a la cadena (la verificación da `ok`);
    - **ventana entre el listado y el encadenado:** si, después del listado y antes de la transacción, se siembra una
      fila pendiente con `id` explícito menor o igual al máximo listado (con un `DB::beforeExecuting` que lo hace una
      sola vez, antes de la primera sentencia que corre con un `DB::transactionLevel()` mayor que el de base), el
      comando sale 1 sin encadenar nada y sin registrar el evento;
    - el encadenado y el evento van en la misma transacción: si el registro del evento falla, las filas siguen sin
      encadenar.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo: `bash $S/verificar.sh bitacora-cadena 2 --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaVerificacionTest.php'`
- Verde (suite completa): `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
- PHPStan: `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint: `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`

## Tarea 3: backfill y diagnóstico

**Archivos:**
- la migración de backfill, que ya existe desde la Tarea 1; si cambia, se incluye;
- `tests/Privacidad/BitacoraCadenaBackfillTest.php`;
- `src/Privacidad/Console/DiagnosticoCommand.php` y el caso nuevo en `tests/Privacidad/DiagnosticoAdopcionTest.php`
  (un caso agregado, sin tocar los existentes).

**Criterios:**
1. Filas insertadas sin hash, que simulan las de antes de la migración: después de correr el `up()` de la migración,
   `verificarCadena()` da `ok` y la cabeza coincide con la última fila.
2. El backfill hashea el mismo `created_at19` que `registrar()`: una fila con `created_at` NULL queda `ok`, y una con
   `created_at` también. Una fila antigua con `datos` NULL (`datosCanonicos = null`, sin `json_decode`) también queda
   `ok`.
3. Una segunda corrida no cambia ninguna fila ni la cabeza.
4. Sobre una tabla vacía no hace nada.
5. Con filas ya encadenadas y otras sin hash detrás, sigue desde la cabeza.
6. Las filas antiguas con `sistema = ''` se encadenan con su propia cadena, sin que el backfill las valide.
7. Con una fila parcial presente, la migración 2 termina sin error y deja la fila parcial intacta; las filas con las tres
   columnas en NULL sí se encadenan.
8. `encadenarPendientes()` encadena solo las filas con las tres columnas en NULL, en orden de `id`, devuelve el conteo y
   no lanza ante una cadena rota. Con `lote: 2` y 5 filas pendientes encadena las 5 (cada lote en su propia
   transacción, hasta que la consulta viene vacía), devuelve 5 y `verificarCadena()` da `ok`.
9. **`DiagnosticoCommand`:** con `PRIVACIDAD_SISTEMA` de más de 255 caracteres, el diagnóstico sale con exit ≠ 0 y la
   línea `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres`; el caso del sistema vacío sigue dando exit ≠ 0. Con 255
   `ñ` (255 caracteres, 510 bytes) el diagnóstico **no** informa ese hallazgo, porque mide con `mb_strlen`.
10. Los tests existentes siguen verdes **sin modificarse**, salvo las dos ediciones permitidas: `BitacoraTest`,
    `BitacoraDesvincularTest`, `AnonimizacionDelGrafoTest`, `RetencionConstanciaTest`, los tres de inmutabilidad y los de
    `AplicarRetencion` y `desvincular()`. En los jobs `test-mariadb` y `test-pgsql` tienen que **correr**, no quedar en
    skipped: lo confirma el arquitecto en el log. Si alguno de esos flujos bloquea más de una tabla, el constructor lo
    cita por archivo en su informe.
11. **`hastaId`:** con `encadenarPendientes($sistema, hastaId: X)` y una fila pendiente con `id > X`, esa fila sigue con
    `secuencia`, `hash_anterior` y `hash` en NULL, mientras las pendientes con `id <= X` quedan encadenadas y el conteo
    devuelto no incluye la excluida.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo: `bash $S/verificar.sh bitacora-cadena 3 --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaBackfillTest.php tests/Privacidad/DiagnosticoAdopcionTest.php'`
- Verde (suite completa): `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
- PHPStan: `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint: `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`

## Tarea 4: documentación

**Archivos:** `CHANGELOG.md`, `docs/privacidad/modulo.md` y `stubs/privacidad/eipd.md`.

**Criterios:**
1. `CHANGELOG.md`, en `[Sin publicar]`:
   - «Añadido»: la cadena, el verificador y el comando;
   - «Requiere migrate»: el backfill puede tardar en tablas grandes; en MySQL y MariaDB la migración cambia la colación
     de `sistema` a `utf8mb4_bin` en `privacidad_bitacora`;
   - «Cambiado (rompe)»: sin `PRIVACIDAD_SISTEMA`, o con más de 255 caracteres, `registrar()` lanza
     `SistemaDeBitacoraInvalido`, y `DiagnosticoCommand` falla con más de 255 caracteres;
   - los riesgos declarados de la Decisión (candado, deadlock con su texto exacto, zona horaria, adoptante que sustituyó
     `RegistroDeEvidencia`, MySQL no probado).
2. `docs/privacidad/modulo.md`: cómo verificar la cadena y los códigos de salida 0, 1 y 2; el uso de
   `--encadenar-pendientes` con «revisar los `id` listados antes de confirmar»; los riesgos declarados; el límite
   declarado; y la lista de lo que la cadena no detecta (`titular_type`, `titular_id`, `user_id`, `titular_ref`,
   `updated_at` e `id`).
3. `stubs/privacidad/eipd.md`: una fila de control (la integridad de la evidencia), con el límite declarado y la línea
   «revisar los `id` listados antes de confirmar».

**Verificación:**
`bash $S/verificar.sh bitacora-cadena 4 'grep -q "Requiere migrate" CHANGELOG.md && grep -q "Cambiado (rompe)" CHANGELOG.md && grep -q "revisar los" docs/privacidad/modulo.md && grep -q "revisar los" stubs/privacidad/eipd.md'`
(con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).

## Verificación final

- Suite completa: `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
  en verde. Los skipped por motor se cuentan contra la base.
- PHPStan: `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`.
- Pint: `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- **Remota:** como `ci.yml:2-6` no corre con un push a una rama feature, se abre un **PR en borrador hacia `develop`** y
  se corre `ci-github.sh` sobre su cabeza. Los jobs SQLite, `test-mariadb` y `test-pgsql` de `ci.yml` tienen que quedar
  en verde. Los criterios de motor de las Tareas 1 y 2 tienen que **correr** en MariaDB y PostgreSQL, no quedar en
  skipped, salvo los `skip` declarados con su motivo (la consulta `for update` en SQLite y el ciclo de migraciones en
  MariaDB); el criterio 1.4 corre en MariaDB. Lo comprueba el arquitecto en el log del job.

## Fuera de alcance

- Anclar la cabeza fuera de la base (firma o exportación periódica): es otro carril.
- Encadenar otras tablas (consentimientos, solicitudes): solo la bitácora.
- Proteger el DELETE de la bitácora o de la cabeza con trigger: se podría agregar en otro carril. Acá la cadena lo
  **detecta**.
- Reintentar ante un deadlock: el paquete no reintenta.
- Probar MySQL.

PLAN_LISTO
