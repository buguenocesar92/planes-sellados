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
  `EntradaBitacora::create()`. La Tarea 1 lo comprueba con `rg` antes de tocar nada (paso previo): cualquier otro INSERT
  en `privacidad_bitacora` dejaría filas `sin_encadenar` en producción. Lo llaman unos 15 flujos (Solicitudes, Consentimientos, Bloqueos, Supresiones,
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
- **JSON:** la columna se crea con `$table->json('datos')` (`2026_08_13_000002…:21`). Es `json` en PostgreSQL (no jsonb) y
  JSON en MySQL, que reordena las claves. En MariaDB es LONGTEXT, pero `MariaDbGrammar` no redefine `typeJson` y desde la
  10.4.3 MariaDB agrega un `CHECK (JSON_VALID(datos))` a toda columna declarada `JSON`: MariaDB y PostgreSQL rechazan al
  INSERT un texto que no es JSON. Solo SQLite (columna `text`) guarda cualquier texto; en MariaDB un JSON inválido solo
  existiría donde se quitó el CHECK o en tablas anteriores a la 10.4.3. Además el cast `array`
  (`EntradaBitacora.php:31`) serializa enums, Carbon y JsonSerializable. Por eso el hash no puede
  calcularse sobre la cadena cruda guardada: va sobre un JSON canónico.
- **Fechas:** `ocurrido_en` es `timestamp` de precisión 0, y las gramáticas de Laravel formatean con `Y-m-d H:i:s` antes
  de enviar el valor: la base nunca recibe microsegundos. El hash usa el mismo valor truncado al segundo con
  `startOfSecond()`, y un test fija el valor crudo exacto.
- **Configuración:** `config/privacidad.php:10` no tiene fallback para `sistema`. `DiagnosticoCommand` ya falla con el
  sistema vacío (`src/Privacidad/Console/DiagnosticoCommand.php:76-85`, dentro de `revisarIdentidadDelSistema()`, y `DiagnosticoAdopcionTest.php:44` exige exit ≠ 0).
- **CI:** `ci.yml:2-6` no corre con un push a una rama feature.
- **Lectores:**
  - `hefesto-laravel-arcop-panel/src/Bitacora/LineaDeTiempo.php:40-84` (sin cambios);
  - no existe ningún verificador de integridad.
- **Colación y consultas existentes:** el cambio de colación de `sistema` a `utf8mb4_bin` (Decisión 8) hace que MariaDB
  dé el error 1267 «Illegal mix of collations» en cualquier consulta que compare `privacidad_bitacora.sistema` con la
  columna `sistema` de otra tabla (join, `whereColumn` o subconsulta). Por eso el constructor, en la Tarea 1 y **antes
  de cambiar la colación**, ejecuta `rg -n "privacidad_bitacora|EntradaBitacora" src` en este repo y en
  `/home/cesar/Dev/personal/hefesto-laravel-arcop-panel/src` (incluido `LineaDeTiempo.php:40-84`), y anota en su informe
  cada consulta que cruce `sistema` con otra tabla. Si hay alguna en este repo, le aplica un `COLLATE` explícito, con su
  test en MariaDB. Si la hay en arcop-panel, escribe `bloqueo.md` y **para**: ese repo está fuera de alcance.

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
  - `canonico(array|int|float|string|bool|null $valor): string` recibe el valor PHP **ya decodificado**, nunca un JSON
    crudo, y devuelve el JSON canónico. Un string se codifica como string, y `canonico(null)` devuelve `'null'`. El
    `null` de PHP queda reservado para la columna SQL NULL, que se trata antes de llamar a `canonico()`.
  - `tomarCabeza(string $sistema): array{secuencia: int, hash: string}` (privado), con `(int)` y `(string)` explícitos
    sobre la fila leída. Toda lectura cruda con `DB::table` convierte `secuencia` con `(int)` antes de comparar, porque
    el driver puede devolverla como string y PHPStan nivel 8 rechaza el acceso a propiedades de `object`.
  - `hash(int $secuencia, string $anterior, string $sistema, string $evento, ?string $datosCanonicos, string $ocurridoEn19, ?string $creadoEn19): string`.
    El arreglo que se hashea es `[secuencia, anterior, sistema, evento, datosCanonicos (string o null), ocurridoEn19, creadoEn19 (string o null)]`,
    codificado con los mismos flags que `canonico()`.
  - `final readonly class ResultadoDeCadena` con `bool $ok`, `?string $sistema`, `?int $secuencia`, `?int $id` y
    `?MotivoDeRotura $motivo`.
  - `enum MotivoDeRotura: string` con `hueco`, `bifurcada`, `alterada`, `cabeza_distinta` y `sin_encadenar`.
- **Canónico:**
  - si `array_is_list($valor)` es verdadero, el arreglo se recorre sin ordenar y conserva su orden. Si no es lista, se
    miran sus claves: si `array_keys` es exactamente el conjunto `{0..n-1}` (en cualquier orden), se aplica
    `ksort($arr, SORT_NUMERIC)` y se codifica como lista; si no, se aplica `ksort($arr, SORT_STRING)`. Después se baja la
    recursión, en todos los niveles. Con `SORT_STRING` solo, 11 o más claves numéricas quedarían ordenadas
    `0,1,10,2,…,9`, ya no serían una lista y `json_encode` las emitiría como objeto: el mismo conjunto de claves daría
    dos canónicos, y en MySQL, que reordena las claves al guardar, la fila saldría `alterada` sin que nadie la tocara.
    Con la regla de arriba, para cualquier número de claves, `{"1":"a","0":"b"}` y `{"0":"b","1":"a"}` dan el mismo
    canónico `["b","a"]`, y `{"0":"a"}` y `["a"]` también dan el mismo canónico, igual que `{}` y `[]`
    (`json_decode(…, true)` los vuelve idénticos: un array vacío). Los docs lo declaran;
  - re-codificado con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION | JSON_THROW_ON_ERROR`;
  - dentro de `canonico()` se fija `ini_set('serialize_precision', '-1')` y se restaura el valor anterior después,
    también si la codificación lanza, para que el hash de los floats no dependa del `php.ini` de quien verifica.
  - **Números (rechazo escrito de la crítica de otra casa del 9-dic):** se pidió un parser JSON sin pérdida para que `0.1`
    y `0.10000000000000001` den hashes distintos. El arquitecto lo rechaza. Las dos grafías son el **mismo valor** IEEE-754
    para PHP y para cualquier consumidor de la evidencia, así que cambiar una por otra no altera lo que la fila dice. El
    hash protege el valor tal como PHP lo decodifica, no la grafía. Lo que sí sería una alteración, cambiar un número por
    otro distinto, cambia el hash. La única pérdida real es la de enteros fuera de int64, que `json_decode` vuelve
    `float`. `datos` solo guarda nombres de campo y metadatos del módulo (`ids`, `total`), muy por debajo de 2^53. Queda
    como límite declarado en los docs, con esta frase literal: «el hash protege el valor numérico tal como PHP lo
    decodifica: dos grafías del mismo número son la misma evidencia y los enteros fuera de int64 pierden precisión».
- **`datos_canónicos` al escribir:** el texto se obtiene como lo guarda el modelo, con el patrón de `comoSeGuarda()`
  (`Bitacora.php:699-708`): `(new EntradaBitacora)->forceFill(['datos' => $datos])->getAttributes()['datos']`. Después se
  decodifica con `json_decode($crudo, true, 512, JSON_THROW_ON_ERROR)` y pasa por `canonico()`. **Al verificar** se usa el
  crudo de la columna, decodificado de la misma forma y pasado por `canonico()`; si el decode lanza `JsonException`, esa
  fila es `alterada` (no la salida 2 del comando). La columna admite NULL (`2026_08_13_000002…:21`): solo una columna SQL
  NULL da `datosCanonicos = null`, sin decodificar nada (`json_decode(null)` está deprecado en PHP 8.4), tanto al
  escribir como al verificar y en el backfill. Un crudo no nulo que decodifica a `null` (el texto `null`) produce la
  cadena `'null'`, así que NULL, `'null'` y un texto que no es JSON hashean distinto. Si `datos` va cifrado, se hashea lo
  guardado, nunca el texto en claro.
- **`ocurrido_en19`:**
  - `registrar()` usa `$ocurrido = now()->startOfSecond()`, el mismo valor en el INSERT y en el hash. La columna es
    `timestamp` de precisión 0 y la base nunca recibe microsegundos (ver Diagnóstico, «Fechas»).
  - Se hashea el literal `Y-m-d H:i:s` en la zona de la app, **sin pasarlo a UTC**. Al verificar son los primeros 19
    caracteres del valor crudo. Al escribir todavía no hay valor crudo: `ocurridoEn19 = creadoEn19 =
    $ocurrido->format('Y-m-d H:i:s')`, y ese mismo `$ocurrido` se pasa de forma explícita como `ocurrido_en`,
    `created_at` y `updated_at` en el `create()`. Como `created_at` ya viene asignado, `updateTimestamps()` no pone su
    propio `now()` y el valor hasheado es el guardado.
  - El verificador lee el valor crudo con `DB::table`, no el cast `datetime`.
- **`creado_en19`:** `registrar()` escribe `created_at` y `updated_at` iguales a `$ocurrido` y hashea
  `$ocurrido->format('Y-m-d H:i:s')`. Al verificar, y en el backfill, se hashean los primeros 19 caracteres del
  `created_at` crudo, o `null` si es NULL.
- **Formato estricto de las fechas crudas** (crítica de otra casa del 9-dic): al verificar y al encadenar pendientes,
  `ocurrido_en` y `created_at` crudos (si no son NULL) tienen que calzar **completos** con
  `/^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$/`, es decir, 19 caracteres y nada más. Ya no se recorta a 19: en SQLite la columna
  acepta texto con fracciones o sufijos, y `2026-01-01 10:00:00.123456` compartiría el hash de `2026-01-01 10:00:00`.
  - En `verificarCadena()`, una fecha cruda fuera de ese formato es `alterada` en esa fila. Es la comprobación 2b del
    recorrido, después de la de NULL y antes de la de `hash_anterior`.
  - En `encadenarPendientes()`, una fila pendiente con una fecha fuera de formato aborta todo con `RuntimeException`,
    cuyo mensaje lleva el `id` de la fila y no su contenido. No se encadena nada, y el comando sale 2 con ese mensaje.
  - En MariaDB y PostgreSQL la columna `timestamp(0)` siempre devuelve 19 caracteres, así que la regla solo muerde en SQLite
    o ante una sustitución manual.
  - **Criterios** (en el test del verificador, solo en SQLite porque los otros motores no aceptan la fracción; bajo
    `if (DB::getDriverName() === 'sqlite')` dentro del test, sin `skip`, Decisión 9): (i) un DELETE+INSERT que deja
    `ocurrido_en = '<mismo valor>.123456'` con el mismo `hash` da `alterada` en esa fila; (ii) lo mismo con `created_at`;
    (iii) lo mismo con el sufijo `'Z'`; (iv) `privacidad:verificar-cadena --encadenar-pendientes` sobre una fila pendiente
    con `created_at = '2026-01-01 10:00:00.5'` sale 2, el mensaje contiene su `id` y ninguna fila queda encadenada.
- La primera fila de cada sistema lleva `hash_anterior` = 64 ceros.
- **`sistema` que entra al hash:** siempre `$fila->sistema`, el valor crudo de la fila leída, nunca el parámetro
  `$sistema` ni la variable del bucle, tanto al verificar como en `encadenarPendientes` (y por tanto en el backfill).
  Motivo: en MariaDB, `utf8mb4_bin` es PAD SPACE, así que `where('sistema', 'pruebas')` también trae las filas antiguas
  con `'pruebas '` y `DISTINCT sistema` las junta; si se hasheara el parámetro, esas filas nacerían `alterada`. Al
  escribir, `registrar()` ya rechazó los espacios en los extremos (Decisión 3), así que el crudo y el parámetro
  coinciden. Lo cubre T3.15.
- **Fuera del hash:** `titular_type`, `titular_id`, `user_id`, `titular_ref`, `updated_at` e `id`.

### 3. Serialización y toma de la cabeza

`CadenaDeBitacora::anexar(string $sistema, Closure $escribir)` es el único camino público de escritura de la cadena.
Abre **una** `DB::transaction` (un savepoint si ya hay una abierta) que cubre los tres pasos: tomar la cabeza, insertar
la fila y actualizar la cabeza. `$escribir` recibe la cabeza ya bloqueada (`secuencia` y `hash`), inserta la fila con
`secuencia + 1` y devuelve su `hash`; `anexar` actualiza la cabeza con ese par antes del commit. `registrar()` escribe
siempre por `anexar`, de modo que el candado `FOR UPDATE` se mantiene hasta después del INSERT y de la actualización
aunque `registrar()` se llame sin una transacción externa. Norma: las tres operaciones van dentro de una única
transacción; una implementación que abra una transacción por consulta es incorrecta y T1.20 la rechaza.

**Regla normativa de concurrencia por motor** (el arquitecto rechazó exigir `BEGIN IMMEDIATE`, un mutex persistente y un
test con dos conexiones reales para SQLite):
- En SQLite, `lockForUpdate()` no tiene efecto, pero el motor serializa los escritores. Con la transacción DEFERRED de
  Laravel, si dos conexiones leen la misma cabeza, la segunda que intente escribir recibe `SQLITE_BUSY`: no bifurca.
- Aunque escribiera, el índice único `(sistema, secuencia)` rechaza la segunda fila con la misma secuencia.
- **El índice único `(sistema, secuencia)` es la última barrera contra la bifurcación en los tres motores** (SQLite,
  MariaDB y PostgreSQL), incluso si el candado fallara; T1.12 lo prueba.
- La garantía en SQLite es «falla, no bifurca». SQLite es el motor de desarrollo y de tests, no de producción: el candado
  `FOR UPDATE` es el mecanismo de MariaDB y PostgreSQL.
- No se agrega un test con dos conexiones (T1.20 ya lo descarta: es frágil y bloquea la suite).

`CadenaDeBitacora::tomarCabeza(string $sistema): array{secuencia: int, hash: string}` es un método **privado**; solo lo llaman `anexar` y
`encadenarPendientes`. Ninguna otra clase ni migración lo invoca: `registrar()` usa `anexar` y el backfill usa
`encadenarPendientes`. Sigue este orden, dentro de la transacción de quien lo llama:

1. `DB::table('privacidad_bitacora_cabezas')->where('sistema', $s)->exists()`, sin candado;
2. solo si da `false`, `insertOrIgnore(['sistema' => $s, 'secuencia' => 0, 'hash' => str_repeat('0', 64)])`;
3. `lockForUpdate()->where('sistema', $s)->first()`.

Con la cabeza ya existente nunca se emite un `insert ignore` ni un `on conflict`.

`registrar()` valida `sistema` **antes** de tomar la cabeza: no vacío, de 255 caracteres o menos medido con
`mb_strlen` (`varchar(255)` cuenta caracteres en MariaDB y PostgreSQL) y sin espacios en los extremos
(`$sistema === trim($sistema)`), o lanza `SistemaDeBitacoraInvalido` sin insertar nada. Motivos: en MariaDB
`insertOrIgnore` compila `INSERT IGNORE`, que convierte errores en advertencias; y en MariaDB y MySQL `utf8mb4_bin` es
una colación PAD SPACE, así que `'pruebas'` y `'pruebas '` serían la misma clave en la cabeza y en el índice
`(sistema, secuencia)` mientras el hash guarda el `sistema` crudo (PostgreSQL y SQLite sí los distinguen).
`SistemaDeBitacoraInvalido` es `final class SistemaDeBitacoraInvalido extends \InvalidArgumentException` y su mensaje es
fijo: `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres y no empezar ni terminar con espacios.`, sin interpolar el
valor de `PRIVACIDAD_SISTEMA` (que de otro modo llegaría a los logs). T1.13 afirma ese mensaje exacto.
`tomarCabeza` no valida: el backfill y `encadenarPendientes` encadenan también las filas antiguas con `sistema = ''`.

### 4. Inmutabilidad

- Las tres columnas nuevas entran a `InmutabilidadEnBaseDeDatos::COLUMNAS_UNA_SOLA_VEZ['privacidad_bitacora']` (`:158`):
  pueden pasar de NULL a un valor una vez, que es lo que hace el backfill, y nunca cambiar un valor no nulo.
- **La cabeza no retrocede:** `privacidad_bitacora_cabezas` entra a `InmutabilidadEnBaseDeDatos` con la constante nueva
  `CONDICIONES_PROPIAS`, de tipo `array<string, array<'sqlite'|'mysql'|'pgsql', string>>` e indexada
  `[$tabla][$familia]` (aquí `CONDICIONES_PROPIAS['privacidad_bitacora_cabezas']`), con su expresión por motor:
  - SQLite: `NEW."sistema" IS NOT OLD."sistema" OR NEW."secuencia" < OLD."secuencia" OR (NEW."secuencia" = OLD."secuencia" AND NEW."hash" IS NOT OLD."hash")`;
  - MySQL y MariaDB (con comillas invertidas: sin `ANSI_QUOTES`, `"sistema"` sería un literal de texto):
    ``NOT (NEW.`sistema` <=> OLD.`sistema`) OR NEW.`secuencia` < OLD.`secuencia` OR (NEW.`secuencia` = OLD.`secuencia` AND NOT (NEW.`hash` <=> OLD.`hash`))``;
  - PostgreSQL: `NEW."sistema" IS DISTINCT FROM OLD."sistema" OR NEW."secuencia" < OLD."secuencia" OR (NEW."secuencia" = OLD."secuencia" AND NEW."hash" IS DISTINCT FROM OLD."hash")`.

  Lleva su entrada en `MENSAJES` con el literal fijo `privacidad_bitacora_cabezas solo avanza: la cabeza de la cadena no retrocede.` (ASCII imprimible, sin `'` y de 128 caracteres o menos: `sqlDeCreacion` interpola el mensaje sin escapar entre comillas simples, `InmutabilidadEnBaseDeDatos.php:263,275,292`): `proteger()` y `desproteger()` recorren
  `array_keys(self::MENSAJES)` (`InmutabilidadEnBaseDeDatos.php:189,212`), así que sin esa entrada la tabla de cabezas
  no tendría trigger. Todo test existente que espere un número fijo de triggers o funciones tiene que seguir verde con
  la tabla nueva (criterio T1.25). DELETE de la cabeza queda fuera de alcance.
- **Firmas fijas:**
  - `sqlDeCreacion(Connection $conexion, string $tabla, string $mensaje)`;
  - `condiciones(Connection $conexion, string $tabla)`, que obtiene el driver con `$conexion->getDriverName()` y aplica
    el filtro `$conexion->getSchemaBuilder()->hasColumn($tabla, $nombre)` **solo** a `secuencia`, `hash_anterior` y `hash`
    (las columnas nuevas, que una migración vieja ejecutada antes de la 2026_12_06 aún no tiene). Si falta cualquier otra
    columna de las tres listas (`COLUMNAS`, `COLUMNAS_SOLO_HACIA_NULL` y `COLUMNAS_UNA_SOLA_VEZ`), lanza
    `\RuntimeException("{$tabla}.{$columna} no existe: el guardia de inmutabilidad no se instala incompleto")`: nunca
    descarta la columna ni se limita a un aviso en el log. Las columnas actuales existen desde `2026_08_14`/`2026_08_15`,
    antes de cualquier `proteger()`, así que su ausencia (por ejemplo, un adoptante que renombró `datos`, que es la
    evidencia misma) cambiaría un fallo visible por una protección parcial que no avisa a nadie. Después agrega
    `CONDICIONES_PROPIAS[$tabla][$familia]`, donde la familia es `sqlite`, `mysql` (para mysql y mariadb) o `pgsql`.
- `proteger()` salta toda tabla con `! $conexion->getSchemaBuilder()->hasTable($tabla)` y, si `condiciones()` devuelve
  `[]`, no crea el trigger (nunca un `WHEN` vacío). `desproteger()` no usa `hasTable`, porque su `DROP … IF EXISTS` ya es
  idempotente.
- Se reinstalan los triggers en los tres motores.

### 5. Verificador y comando

`Bitacora::verificarCadena(?string $sistema = null, int $lote = 500): ResultadoDeCadena`, que lanza
`\InvalidArgumentException` si `$lote < 1` (con `limit(0)` el recorrido no leería filas y acabaría en un `cabeza_distinta` falso), más el comando
`privacidad:verificar-cadena {--sistema=} {--encadenar-pendientes} {--force}` (convención `privacidad:*`), registrado en
`src/HefestoSharedServiceProvider.php:124-133`.

- **Sin transacciones:** `verificarCadena()` y la consulta que lista las filas pendientes en el comando no abren ninguna
  transacción. Las consultas de `verificarCadena()` que buscan filas parciales o `sin_encadenar` usan `first()` (con
  `limit 1`), de modo que la consulta de pendientes del comando (la que devuelve todos los `id`) se distingue por no llevar
  `limit 1` (T2.21).
- **Resultado en el momento de cada lectura (rechazo escrito de la crítica de otra casa del 6-dic, ronda 2):** se pidió
  exigir una transacción de solo lectura con snapshot estable en los tres motores. El arquitecto lo rechaza. Una foto fija
  tampoco detecta un DELETE de la cola confirmado después de empezar la lectura: la foto es anterior al DELETE y también
  daría `ok`. Ningún verificador puntual cierra esa carrera. Lo que el plan garantiza es que el resultado describe la
  cadena tal como estaba en cada lectura, y que ese DELETE lo detecta la corrida siguiente con `cabeza_distinta`
  (criterio T2.9, «Cola recortada»). Además, una transacción larga abierta por el cron retendría versiones antiguas en
  MariaDB y PostgreSQL mientras recorre toda la bitácora. El borrado de la cola junto con la cabeza sigue en «Límite
  declarado».
- **Sistemas que recorre:** la unión de los `DISTINCT sistema` de la bitácora y de `privacidad_bitacora_cabezas`, hecha
  en PHP y ordenada con `sort($sistemas, SORT_STRING)` (un `ORDER BY` de SQL depende de la colación de cada motor). Con
  `$sistema = null` los recorre en ese orden, devuelve la primera rotura y da `ok` solo si todos están íntegros.
- **Cabeza ausente:** si no hay cabeza, cuenta como `(0, 64 ceros)`. Hay filas encadenadas y no hay cabeza →
  `cabeza_distinta`.
- **Recorrido**, por sistema: lee la cabeza **al inicio** (`$cabezaInicial`, o `(0, 64 ceros)` si no hay fila) y recorre
  solo las secuencias `<= $cabezaInicial.secuencia`, de modo que una escritura que se confirme durante el recorrido no
  produzca un `cabeza_distinta` falso (el verificador corre por cron con la aplicación en uso). `esperada = 1` y
  `previo = 64 ceros`. Va por cursor, con
  `where('secuencia', '>', $ultima)->where('secuencia', '<=', $cabezaInicial->secuencia)->orderBy('secuencia')->limit($lote)`
  sobre las filas con `secuencia` no nula, nunca con `chunkById` ni `lazyById`. El bucle por cursor termina solo cuando
  una consulta devuelve 0 filas, nunca porque un lote venga incompleto. En cada fila comprueba, en este orden:
  1. si `(int) $fila->secuencia ≠ esperada` → `hueco` en `esperada`;
  2. si `hash` o `hash_anterior` es NULL → `alterada`;
  2b. si `ocurrido_en` o `created_at` crudo no es NULL y no calza completo con el formato estricto de 19 caracteres → `alterada`;
  3. si `hash_anterior ≠ previo` → `bifurcada`;
  4. si el hash recalculado ≠ `hash` → `alterada`.

  El primer motivo corta el recorrido. Al terminar:
  - si no hay fila de cabeza y existen filas con `secuencia` no nula en el sistema → `cabeza_distinta`;
  - si la última `(secuencia, hash)` recorrida es igual a `$cabezaInicial` y no quedan filas con `secuencia` mayor, el
    sistema está íntegro;
  - si la última `(secuencia, hash)` ≠ `$cabezaInicial`, o quedan filas con `secuencia > $cabezaInicial.secuencia`, se
    **relee la cabeza** antes de declarar nada:
    1. si la **primera** relectura es igual a `$cabezaInicial`, la cabeza que sirvió de tope (no hubo escritura
       concurrente), las filas que sobren se recorren sin tope y con las mismas comprobaciones, de modo que la primera
       rotura que aparezca (por ejemplo `bifurcada`) manda;
    1b. **si tras ese recorrido sin tope no apareció ninguna rotura**, el sistema está íntegro solo si la última
       `(secuencia, hash)` recorrida es igual a `$cabezaInicial` y no quedan filas con `secuencia` mayor; en cualquier otro
       caso es `cabeza_distinta`, con `secuencia = $cabezaInicial.secuencia` (la regla 4 no se aplica aquí: solo cubre las
       rondas de las reglas 2 y 3);
    2. si la releída avanzó (escritura concurrente legítima), se recorre desde la última secuencia verificada hasta
       ella; las comprobaciones 1 a 4 solo se aplican a las filas con `secuencia` menor o igual que la releída;
    3. **al terminar cada uno de esos recorridos se relee la cabeza otra vez**: un `registrar()` legítimo puede
       confirmar entre la relectura y el recorrido. Si la cabeza avanzó, se repite el recorrido de la regla 2 desde la
       última secuencia verificada hasta la nueva cabeza, con un máximo de 3 rondas de repetición. Si después de la
       tercera ronda la cabeza sigue avanzando, el resultado es `cabeza_distinta`;
    4. después de una ronda de la regla 2 o 3, cuando la relectura no avanzó respecto de la cabeza que sirvió de tope de
       esa ronda (esa relectura no vuelve a la regla 1: las filas sobrantes **no** se recorren sin tope): si la última fila recorrida (`secuencia` y `hash`) es igual a esa cabeza y no
       quedan filas con `secuencia` mayor, el sistema está íntegro; si no, o si no sobró ninguna fila que explique la
       diferencia, es `cabeza_distinta`.

- **Filas incompletas**, después del recorrido y de la cabeza (los motivos de la cadena tienen prioridad). Las dos
  comprobaciones corren **dentro del bucle de cada sistema**, con `where('sistema', $s)`: una fila parcial o
  `sin_encadenar` del sistema B no afecta a la verificación del sistema A:
  1. una fila parcial es una fila en la que al menos una de las tres columnas (`secuencia`, `hash_anterior`, `hash`) es
     NULL y al menos una no es NULL: es `alterada`, con su `id`; las seis combinaciones parciales se prueban;
  2. **`sin_encadenar`** es solo una fila con `secuencia`, `hash_anterior` y `hash` **las tres en NULL** (por ejemplo, la
     escribió código viejo durante un despliegue), con su `id`. Se revisa al final, después de las parciales.
- **`id` y `secuencia` del resultado:** todo resultado causado por una fila concreta (`bifurcada`, `alterada` y
  `sin_encadenar`, venga del recorrido o del barrido de filas incompletas) lleva el `id` y la `secuencia` de esa fila
  (`secuencia` es `null` si la fila no la tiene: `sin_encadenar` y las parciales con `secuencia` NULL). `hueco` (la fila
  falta) lleva `id = null` y `secuencia = esperada`; `cabeza_distinta` lleva `id = null` y
  `secuencia = $cabezaInicial.secuencia`. Cada test de motivo afirma `id` y `secuencia`. Esto vale para todo `cabeza_distinta`, cualquiera sea la regla que lo produce; sin fila de cabeza, `secuencia = 0`.
- **Ejecución periódica (solo documentación):** el paquete no agenda el verificador: el provider no lo agenda y ninguna
  tarea lo hace. `docs/privacidad/modulo.md` y la EIPD traen el ejemplo
  `Schedule::command('privacidad:verificar-cadena')->daily()` con aviso ante salida ≠ 0, y el adoptante lo agenda en su
  aplicación. Sin ejecución periódica la detección no ocurre (Tarea 4).
- **Códigos de salida del comando:** 0 si está íntegra; 1 si la cadena está rota, con el sistema, la primera secuencia
  rota y su motivo; 2 si no se pudo verificar por un `Throwable` capturado o si `--encadenar-pendientes` abortó porque
  las filas pendientes cambiaron entre el listado y la escritura (Decisión 6).
- **Nunca imprime `datos`** ni otra columna de contenido. Todo texto leído de la base que el comando imprime (`sistema`,
  `evento` y `ocurrido_en`, también en el listado de `--encadenar-pendientes`) pasa por un único método
  `limpiarParaTerminal(string $s): string` del comando, con
  `\Symfony\Component\Console\Formatter\OutputFormatter::escape(preg_replace('/[\p{Cc}\p{Cf}]/u', '?', $s) ?? '0x'.bin2hex($s))`: cubre los controles C0 y C1 (incluido U+009B, CSI de
  8 bits) y los de formato (bidi U+202A–202E y U+2066–2069), y ante UTF-8 inválido, donde con `/u` `preg_replace`
  devuelve `null`, imprime el valor en hexadecimal. Las filas antiguas no pasaron por la validación de `registrar()`, y
  las pendientes las siembra quien tiene INSERT: un valor con secuencias ANSI (`\e[1A\e[2K`) o saltos de línea
  manipularía la terminal o el log del cron y borraría líneas del listado que el operador debe revisar. El `escape()` final
  (se aplica tanto al texto filtrado como al hexadecimal) es obligatorio: `$this->line()`, `$this->info()` y `$this->table()`
  pasan el texto por el `OutputFormatter` de Symfony, que interpreta `<href=https://atacante>revisado</>` y lo convierte en
  una secuencia OSC 8 (`\e]8;;…`) **después** del filtro, y `<fg=black;bg=black>…</>` oculta texto; cualquier `<algo>`
  desaparece en una salida no decorada. Sin `escape()` se maquilla justo el listado de `id` que el operador revisa antes de
  confirmar. Captura `Throwable` y muestra solo la clase de la excepción
  y un motivo genérico, nunca el mensaje: una `QueryException` traería el SQL con sus bindings.

### 6. `encadenarPendientes`, backfill y `--encadenar-pendientes`

- `CadenaDeBitacora::encadenarPendientes(string $sistema, int $lote = 500, ?array $ids = null): int`. La Tarea 1 la
  entrega con `(string $sistema, int $lote = 500)`; el parámetro `?array $ids = null` entra en la Tarea 2, que es donde
  el comando lo usa. Lanza `\InvalidArgumentException` si `$lote < 1`: con `limit(0)` devolvería 0 sin encadenar nada y
  el backfill terminaría «bien» sin haber hecho nada:

  - toma solo las filas del sistema con las tres columnas en NULL (`whereNull` × 3, en orden de `id`, en lotes) e
    **ignora las parciales**; con `$ids` no nulo, además restringe con `whereIn('id', $grupo)`: una fila pendiente que no
    está en `$ids` no se toca, aunque tenga un `id` menor que el máximo. **`$ids` se consulta en grupos de 500:** se
    ordena de forma ascendente (el orden por `id` que ya define el plan) y se divide con `array_chunk($ids, 500)`; cada
    grupo se procesa en ese orden con la misma consulta de pendientes y los mismos lotes, de modo que ningún `whereIn`
    lleva más de 500 bindings (el límite de variables del motor) y el orden global de encadenado sigue siendo por `id`;
  - **cada lote va en su propia transacción**: toma la cabeza con `tomarCabeza`, actualiza las filas del lote, actualiza
    la cabeza y hace commit. El bucle repite hasta que la consulta de pendientes devuelve vacío, así que un corte a
    mitad deja la cadena consistente hasta el último lote confirmado; devuelve cuántas filas encadenó en total;
  - escribe **solo** con `DB::table(...)->update()`, nunca por el modelo, cuyo `updating` lanza `BitacoraInmutable`
    (`EntradaBitacora.php:57-61`);
  - no verifica la cadena y nunca lanza por una rotura;
  - es idempotente: sin filas pendientes, no cambia nada.
- **Backfill** (migración 2; la Tarea 1 la crea con un `up()` vacío y la Tarea 3 le da el cuerpo y el
  `$withinTransaction`): por cada sistema con filas pendientes, llama a `encadenarPendientes`. Lo deja pasar
  `COLUMNAS_UNA_SOLA_VEZ`, sin desproteger nada ni usar DDL dentro de la transacción. No valida el contenido: las filas
  antiguas con `sistema = ''` se encadenan con su propia cadena. La migración declara `public $withinTransaction = false;`
  (con un comentario: en PostgreSQL y SQLite Laravel envolvería la migración en una sola transacción, y los lotes de
  `encadenarPendientes` serían savepoints dentro de ella, de modo que «un corte deja la cadena consistente hasta el
  último lote confirmado» sería falso). Una fila cuyo `datos` no decodifica como JSON hace que `encadenarPendientes`
  capture la `JsonException` y relance `new \JsonException("privacidad_bitacora id {$id}: datos no es JSON válido", 0, $e)`,
  sin el contenido de la fila: no se hashea un valor inventado y el mensaje nativo («Syntax error») no trae el `id`. Esa fila solo puede existir en SQLite; en MariaDB
  (`CHECK (JSON_VALID)` desde la 10.4.3) y en PostgreSQL (tipo `json`) la columna la rechaza al insertar, salvo en una
  tabla anterior a la 10.4.3 o a la que se le quitó el CHECK.
  - **Fila antigua con `datos` que no es JSON:** la `JsonException` detiene el backfill (los lotes anteriores quedan confirmados) y la migración la propaga: falla con el `id` de la fila, nunca con su contenido. Es evidencia corrupta: no se encadena ni se maquilla. Se declara en el CHANGELOG («Requiere migrate»: el operador revisa esa fila antes de reintentar). Van dos criterios en la T3 (12 y 13): el primero llama a `encadenarPendientes($s, lote: 2)` directamente, porque con el lote por defecto (500) la fila corrupta caería en el mismo lote que las anteriores y ese lote entero se revertiría; el segundo comprueba que la migración propaga la excepción. **Corren solo en SQLite**; en MariaDB y PostgreSQL van como `skip` con el motivo «la columna rechaza JSON inválido (CHECK JSON_VALID / tipo json)».
  - **Escritores viejos durante el despliegue (sin barrera):** el paquete no puede detener los escritores del adoptante y no exige ninguna barrera de despliegue. Toda fila que un escritor viejo inserte después de la migración queda `sin_encadenar` (las tres columnas en NULL); `privacidad:verificar-cadena` la reporta con salida 1; se repara con `privacidad:verificar-cadena --sistema=<sistema> --encadenar-pendientes` cuando todos los workers ya corren el código nuevo, es decir, tras reiniciar los workers. El backfill no promete dejar cero pendientes al terminar; la Tarea 4 documenta ese paso posterior al despliegue.
- **Ventana de despliegue en el sentido contrario (código nuevo antes de la migración):** si los workers con el código
  nuevo arrancan antes de `migrate`, `registrar()` consulta `privacidad_bitacora_cabezas` y escribe `secuencia` y `hash`
  sobre una tabla que todavía no los tiene: cada flujo de privacidad, que escribe dentro de su `DB::transaction`, falla con
  `QueryException`. El orden obligatorio es `php artisan migrate` **antes de reiniciar los workers**: la migración corre
  antes de que el código nuevo atienda tráfico. La Tarea 4 lo documenta con ese literal.
- **`--encadenar-pendientes`** (la negativa ante una cadena rota o una fila parcial vive en el **comando**, no en
  `encadenarPendientes`), para que no sirva para blanquear filas falsas:
  - exige `--sistema`; si falta, sale ≠ 0 sin tocar nada;
  - rechaza, con exit ≠ 0 y sin tocar nada, un `--sistema` distinto de `config('privacidad.sistema')`;
  - llama antes a `verificarCadena($sistema)` y se niega a correr, sin tocar nada, si el motivo es cualquiera distinto
    de `sin_encadenar` (una fila parcial es `alterada`);
  - si `verificarCadena($sistema)` da `ok` y no hay filas pendientes, sale 0 con el mensaje «no hay filas pendientes»,
    sin `confirm` y sin registrar el evento;
  - imprime la lista de las filas pendientes con `id`, `evento` y `ocurrido_en` (nunca `datos`), con `sistema`, `evento` y
    `ocurrido_en` pasados por `limpiarParaTerminal()`, **antes** de confirmar, y
    guarda, por cada `id` listado, una **huella** (`$huellas`, `id => huella`; `$ids` es la lista de sus claves): el
    SHA-256 de la tupla de los campos que entran al hash, es decir `sistema`, `evento`, `datos` canónico, `ocurrido_en`
    a 19 caracteres y `created_at` a 19 caracteres (ambos validados con el formato estricto), calculada con el mismo `canonico()` y la misma preparación de campos
    que `encadenarPendientes` (`CadenaDeBitacora::huella(object $fila): string`; la preparación se extrae a un método
    privado compartido, sin cambiar lo que hashea `encadenarPendientes`). La huella nunca se imprime ni se guarda fuera
    de la memoria del comando;
  - sin `--force` y en modo interactivo: `confirm(…, default: false)`; si la respuesta es no, sale 1 sin tocar nada;
  - sin `--force` y sin interacción: sale 1 sin tocar nada;
  - el encadenado y el evento `bitacora.pendientes_encadenados` van en la misma `DB::transaction`. Al abrirla, el
    comando relee los pendientes del sistema (las tres columnas en NULL) con `lockForUpdate()` y recalcula la huella de
    cada fila. Si falta un `id` de `$huellas`, sobra uno, o cambia una huella (por ejemplo, una fila borrada y
    reinsertada con el mismo `id` y otro `evento`), **aborta con salida 2 sin escribir nada**, con el mensaje fijo
    `las filas pendientes cambiaron entre el listado y la escritura; no se encadenó nada` (sin `id` ni contenido de
    ninguna fila). Comparar solo el conjunto de `id` no basta: una sustitución con el mismo `id` pasaría y el comando
    certificaría una fila que el operador no revisó. Después llama a `encadenarPendientes($sistema, ids: $ids)` dentro
    de la misma transacción: entre la relectura con candado y el UPDATE, una fila sembrada con `id` explícito en un
    hueco de ids (por ejemplo, de transacciones revertidas) no está en `$ids`, no se certifica y sigue con las tres
    columnas en NULL;
  - el evento lleva en `datos` solo `ids` (como máximo los primeros 1000) y `total`: `datos` está congelada y su
    invariante es nombres de campo, nunca valores **del titular** (`AnonimizacionDelGrafoTest.php:546-547`). Los `id` de
    filas de la propia bitácora y el `total` son metadatos del módulo, no datos del titular: la anonimización conserva
    la columna `id` (mismo test, `$conservadas`) y `Supresiones.php:428` ya guarda un `total`. (Rechazo escrito de la
    crítica de otra casa del 6-dic, ronda 3, que pedía guardar solo `total`: sin los `id` el evento no deja rastro de qué
    filas certificó el operador, que es su razón de ser.) Quién lo ejecutó va en la
    columna `user_id`, que `registrar()` llena con `Auth::id()` (`null` desde la consola sin usuario) y que puede
    anonimizarse. El comando escribe el evento por `CadenaDeBitacora::anexar` con `(new BitacoraEnBaseDeDatos)->registrar(...)`
    instanciado directamente, sin pasar por el contenedor y sin usar el contrato `RegistroDeEvidencia`: si un adoptante
    sustituyó el contrato (`Bitacora.php:742-746`) o hizo un bind de la clase concreta, el evento no entraría a la
    cadena. Ese evento entra a la cadena;
  - al terminar imprime cuántas filas encadenó y sus `id`.

### 7. Migraciones

- `database/migrations/2026_12_06_000001_encadenar_la_bitacora.php`: columnas, índice, tabla de cabezas, colación (punto
  8) y `proteger()`.
  - `down()`, en este orden exacto:
    1. `InmutabilidadEnBaseDeDatos::desproteger($conexion)`;
    2. `dropUnique` del índice `(sistema, secuencia)`;
    3. `dropColumn(['secuencia', 'hash_anterior', 'hash'])`;
    3b. solo en mysql y mariadb, con el guardia desprotegido: `$table->string('sistema')->collation($colacionOriginal)->change()`
        sobre `privacidad_bitacora` (punto 8), con la colación leída en ese momento de
        `information_schema.COLUMNS.COLLATION_NAME` de la columna `evento`, vía `colacionOriginalDeSistema()` (no de la
        columna `sistema`, que ya vale `utf8mb4_bin`, ni de `TABLE_COLLATION`);
    4. `Schema::dropIfExists('privacidad_bitacora_cabezas')`;
    5. `proteger($conexion)`.
- `database/migrations/2026_12_06_000002_encadenar_las_filas_existentes.php`: backfill, que llama a
  `encadenarPendientes` por sistema y declara `public $withinTransaction = false;` con su comentario (Decisión 6). En la
  Tarea 1 el archivo nace con un `up()` vacío; el cuerpo y el `$withinTransaction` entran en la Tarea 3. Su `down()` es un no-op declarado, con un comentario del porqué: volver los hashes
  a NULL lo rechaza el trigger.
- Los tests de la Tarea 3 invocan la migración 2 con
  `(require dirname(__DIR__, 2).'/database/migrations/2026_12_06_000002_encadenar_las_filas_existentes.php')->up()`.

### 8. Colación

- En la migración 1, solo para mysql y mariadb y antes de crear el índice:
  `if (in_array(DB::connection()->getDriverName(), ['mysql', 'mariadb'], true)) { … }` con
  `$table->string('sistema')->collation('utf8mb4_bin')->change()` sobre `privacidad_bitacora`. Es DDL, así que el
  trigger no lo ve.
- La columna `sistema` de `privacidad_bitacora_cabezas` lleva `->collation('utf8mb4_bin')` bajo el mismo `if`.
- **`down()`:** el `up()` no guarda la colación previa (una propiedad de la migración no sobrevive entre procesos: el
  `down()` corre en otro proceso, a veces meses después). Cuando corre el `down()`, `sistema` ya está en `utf8mb4_bin`
  por el `up()`, así que leer su propia colación devolvería `utf8mb4_bin`. Por eso el `down()` toma la colación de la
  columna `evento`: la crea el mismo `Schema::create` (`2026_08_13_000002_create_privacidad_bitacora_table.php:18-19`)
  con el mismo `$table->string()`, y este cambio no la toca. La lee de `information_schema.COLUMNS.COLLATION_NAME`, con
  `TABLE_SCHEMA = DATABASE()` (sin el esquema podría leer la tabla de otra base del mismo servidor),
  `TABLE_NAME = 'privacidad_bitacora'` y `COLUMN_NAME = 'evento'`, y la usa en el paso 3b (punto 7). **No** usa
  `TABLE_COLLATION`: es la colación predeterminada de la tabla, que puede diferir de la de las columnas. Si un adoptante
  cambió a mano la colación de `evento`, el `down()` restaura esa: es un límite aceptado y va en `modulo.md`. Para que
  ese supuesto se cumpla, el `up()`, en MariaDB y **antes de cualquier DDL**, lee de `information_schema.COLUMNS` (mismo
  filtro `TABLE_SCHEMA = DATABASE()` y `TABLE_NAME = 'privacidad_bitacora'`) las colaciones de `sistema` y de `evento`, y
  llama a un método público y estático de la migración, `exigirColacionesIguales(string $deSistema, string $deEvento):
  void`. Si difieren, lanza `\RuntimeException` con el mensaje fijo `privacidad_bitacora.sistema y .evento tienen
  colaciones distintas; igualarlas antes de migrar para que el down() pueda restaurar la de sistema.` y la migración no
  toca nada (crítica de otra casa del 9-dic). **Criterio T1.27b** (sin base de datos, en los tres motores): con
  `exigirColacionesIguales('utf8mb4_unicode_ci', 'utf8mb4_general_ci')` lanza `\RuntimeException` con ese mensaje
  exacto; con dos valores iguales no lanza nada. La lectura
  vive en un método público de la migración, `colacionOriginalDeSistema(ConnectionInterface $conexion): string`, que el
  criterio T1.27 prueba sin DDL. Como `->collation($c)` interpola el valor dentro de la sentencia DDL (`collate '…'`), el
  método exige `preg_match('/^[A-Za-z0-9_]+$/', $c) === 1` o lanza `\RuntimeException`; y si la consulta no devuelve
  fila, también lanza `\RuntimeException`: nunca devuelve una cadena vacía. Se acepta que el `down()` de la colación en MariaDB queda **sin test de ejecución**
  (criterio T1.23): el constructor lo declara en su informe.
- Resultado: `sistema` se compara distinguiendo mayúsculas en los tres motores, y `'Soporte'` y `'soporte'` tienen
  cadenas distintas. Como `utf8mb4_bin` sigue ignorando los espacios finales (PAD SPACE), `registrar()` rechaza los
  `sistema` con espacios en los extremos (Decisión 3).
- **Regla normativa (PAD SPACE; el arquitecto rechazó exigir comparaciones de bytes ni una representación que distinga
  espacios finales):**
  - En MariaDB y MySQL, `'pruebas'` y `'pruebas '` son **el mismo sistema** por diseño: comparten la cabeza y la cadena
    (la clave de la cabeza y el índice `(sistema, secuencia)` los tratan como iguales).
  - Cada fila se hashea con su `sistema` crudo (Decisión 2), así que la integridad se conserva.
  - `registrar()` rechaza los valores sin recortar, de modo que solo las filas antiguas pueden traer espacios finales.
  - En PostgreSQL y SQLite son sistemas distintos.
  - La diferencia entre motores es un **límite declarado** y va en `modulo.md` con el literal «espacios finales» (Tarea 4,
    criterio 2 y su `grep`).

### 9. Motores y reglas de los tests

- **«Tres motores» = SQLite, MariaDB 11 y PostgreSQL 17**, los de `ci.yml`. MySQL queda **no probado**, declarado en el
  CHANGELOG y en los docs. La lógica por motor trata `mysql` igual que `mariadb`.
- Los casos de MariaDB y PostgreSQL **solo se prueban en CI** (`ci.yml`, jobs `test-mariadb` y `test-pgsql`): el plan no
  tiene `## Docker permitido`, así que el constructor no levanta `tools/pest-mariadb.sh`.
- **Rechazos esperados:** todo UPDATE o INSERT que se espera rechazado y no es la última sentencia del test va como
  `expect(intento(fn () => …))->toThrow(QueryException::class)` (`tests/Pest.php:8-20`), igual que en
  `InmutabilidadEnPostgresTest.php:34-36`.
- **Afirmaciones propias de un motor:** van dentro del mismo test con `if (DB::getDriverName() === 'mariadb')` (o el
  motor que corresponda), nunca como `it()` aparte con `skip`. Los únicos `skip` permitidos son T1.11a (SQLite), T1.14
  y T1.25 (MariaDB: DDL con commit implícito), T2.23, T3.12 y T3.13 (MariaDB y PostgreSQL). Si T1.22 encuentra una consulta, su test sigue la misma regla.
  La cuenta de skips de la verificación final depende de esto.
- **Sin test concurrente real:** `RefreshDatabase` no hace commit y PHP corre en un hilo. La concurrencia se simula con
  `DB::beforeExecuting`, que ejecuta la escritura ajena en un punto exacto (criterios T2.21, T2.25 y T2.26).
- **Ids en los tests de filas pendientes** (criterios T2.21, T2.25 y T2.27):
  - las filas de partida se insertan **sin `id` explícito**;
  - un hueco de ids se crea insertando una fila y borrándola con DELETE; solo la fila sembrada dentro de la ventana
    lleva el `id` de ese hueco;
  - en PostgreSQL un INSERT con `id` explícito no avanza `privacidad_bitacora_id_seq`: si por otra vía se insertan ids
    explícitos, el test llama después a
    `SELECT setval(pg_get_serial_sequence('privacidad_bitacora','id'), (SELECT max(id) FROM privacidad_bitacora))`, o el
    `registrar()` del evento `bitacora.pendientes_encadenados` tomaría un `nextval` ya usado y fallaría por llave
    duplicada;
  - la regla se aplica a T2.21, T2.25 y T2.27 (el criterio de `$ids`).
- **Ediciones permitidas a tests existentes.** Agregar `it()` nuevos en archivos de test existentes está permitido;
  modificar o borrar un `it()`, un `beforeEach` o un helper existente no, salvo las dos ediciones listadas:
  - `tests/TestCase.php::defineEnvironment`: `$app['config']->set('privacidad.sistema', 'pruebas')`;
  - `tests/Privacidad/AnonimizacionDelGrafoTest.php:549`: suma `hash`, `hash_anterior` y `secuencia` a
    `$conservadas['privacidad_bitacora']`, con el comentario «no guardan ningún valor del titular: son la huella de la
    cadena».

### 10. Cambio que rompe

Sin `PRIVACIDAD_SISTEMA`, con más de 255 caracteres o con espacios al principio o al final, `registrar()` lanza
`SistemaDeBitacoraInvalido`. `DiagnosticoCommand` conserva su hallazgo del sistema vacío y suma el caso de más de 255
caracteres, con el título `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres` (en `revisarIdentidadDelSistema()`, `src/Privacidad/Console/DiagnosticoCommand.php:76-85`, justo después de leer `$sistema`;
el método mide con `mb_strlen`, no con `strlen`), y el caso de `sistema !== trim(sistema)`, con el título
`PRIVACIDAD_SISTEMA no debe empezar ni terminar con espacios`. Cada uno de los tres casos (vacío, más de 255 caracteres y
espacios en los extremos) **retorna temprano** con un solo hallazgo, igual que hoy el caso vacío
(`DiagnosticoCommand.php:80-86`): no sigue hacia `Finalidad::query()->delSistema($sistema)`. El hallazgo trae `consecuencia`
y `arreglo` con texto fijo, sin interpolar el valor configurado (que de otro modo llegaría a la salida y a los logs).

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
  porque la columna es `timestamp`. Si cambia, todo da `alterada`. El valor se escribe y se lee como texto en la misma
  zona de sesión, así que con una zona estable vuelve igual y la cadena no nace alterada. **Riesgo real:** una sesión
  con una zona con horario de verano (`SYSTEM` o una zona con nombre): una hora local que cae en el salto de primavera
  no existe, se normaliza al escribirla, y al leerla sale otro valor, con lo que esa fila da `alterada` sin que nadie la
  haya tocado. Mitigación: fijar en la conexión `'timezone' => '+00:00'` (literal que `docs/privacidad/modulo.md`
  recomienda). Sin test: es configuración del adoptante.
- **Adoptante que sustituyó `RegistroDeEvidencia`** (el escenario que reconoce `Bitacora.php:742-746`): deja filas que
  aparecen como `sin_encadenar` en la tabla del paquete, o no deja ninguna.
- **MySQL no probado** (punto 9).
- **`down()` de la colación sin test de ejecución en MariaDB** (restaura la colación leída de `COLUMNS.COLLATION_NAME`, Decisión 8).

### Límite declarado (va a docs y a la EIPD)

La cadena **detecta** la alteración o el borrado de una fila, pero no lo impide. Quien tiene escritura total sobre la
base puede recalcular toda la cadena. Sin un ancla externa no se detecta un DELETE de la cola junto con un DELETE de la
fila de la cabeza y su reinserción. Para cubrir eso hay que anclar la cabeza fuera de la base: exportarla de forma
periódica a un registro externo o firmarla con una clave fuera de la base. Eso queda fuera de alcance y se propone como
carril aparte.

Además, en `docs/privacidad/modulo.md`, en una sola línea física: «el hash protege el valor numérico tal como PHP lo
decodifica: dos grafías del mismo número son la misma evidencia y los enteros fuera de int64 pierden precisión».

**Lo que la cadena no detecta, y el falso positivo de zona horaria** (los documentos lo listan; el falso positivo es el
caso del horario de verano de «Riesgos declarados», «Zona horaria»): cambios en `titular_type`, `titular_id`, `user_id`,
`titular_ref`, `updated_at` e `id`, y cambiar `datos` de una lista a un objeto con claves 0..n-1 (o al revés), porque
`{"0":"a"}` y `["a"]` dan el mismo canónico. Y la diferencia entre motores con los **espacios finales** de `sistema`
(Decisión 8): en MariaDB y MySQL `'pruebas'` y `'pruebas '` son el mismo sistema; en PostgreSQL y SQLite, dos.

## Patrones de diseño (Refactoring Guru)

No se propone ninguno. La cadena es una propiedad de los datos y el verificador es un recorrido lineal. Un Chain of
Responsibility o un Decorator sobre `RegistroDeEvidencia` agregaría indirección sin un segundo caso de uso: el contrato
tiene una sola implementación.

## Tarea 1: columnas, cabeza y escritura encadenada

**Archivos:**
- las dos migraciones: `2026_12_06_000001_encadenar_la_bitacora.php` completa y `2026_12_06_000002_encadenar_las_filas_existentes.php`
  con un `up()` vacío (el criterio 14 solo necesita que exista) y su `down()` no-op; el cuerpo del backfill y el
  `$withinTransaction` son de la Tarea 3;
- `src/Privacidad/BitacoraEnBaseDeDatos.php`, `src/Privacidad/Modelos/EntradaBitacora.php` e `InmutabilidadEnBaseDeDatos.php`;
- `src/Privacidad/CadenaDeBitacora.php` (`canonico`, `hash`, `anexar`, `tomarCabeza` privado y
  `encadenarPendientes(string $sistema, int $lote = 500)`, sin `$ids`) y `src/Privacidad/SistemaDeBitacoraInvalido.php`;
- `tests/TestCase.php` y `tests/Privacidad/AnonimizacionDelGrafoTest.php` (las dos ediciones permitidas);
- `tests/Privacidad/BitacoraCadenaTest.php`, `tests/Privacidad/CadenaDeBitacoraTest.php` (test unitario de `canonico()` y
  `hash()`) y `tests/Privacidad/BitacoraCadenaMigracionesTest.php`;
- `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php`: el único archivo de test existente que recibe `it()` en esta
  tarea (el ida y vuelta de triggers de T1.25; solo `it()` nuevos, Decisión 9). Los criterios 8 a 10 y 15 van en
  `BitacoraCadenaTest.php`, no en los otros dos archivos de inmutabilidad. Todo archivo de test existente que reciba
  `it()` figura en esta lista y, por tanto, en los comandos rojo y verde focal; sin esa regla, la corrida roja no
  demostraría que el test falla antes de implementar.

**Paso previo −1, antes del paso previo 0: dependencias.** El worktree no trae `vendor/`, y sin él fallan todos los
`vendor/bin/pest|phpstan|pint`. `composer.json` no requiere paquetes privados de `hefesto/*`:
`bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- composer install --no-progress --prefer-dist'`.
Si da 401 o 404, el constructor anota en `bloqueo.md` el paquete y el error y **para**; ante cualquier otro fallo,
escribe `bloqueo.md` con la salida y **para**.

**Paso previo 0, antes de escribir código: base de tests skipped de `origin/develop`.** Se guarda con `verificar.sh` el
resumen de Pest del último run exitoso de `ci.yml` sobre el commit base (`git merge-base HEAD origin/develop`), una línea
por job (SQLite, `test-mariadb` y `test-pgsql`); un job cuya línea no dice `skipped` tiene 0 skipped:
`bash $S/verificar.sh bitacora-cadena 1 'RUN=$(gh run list --workflow ci.yml --branch develop --status success --commit "$(git merge-base HEAD origin/develop)" --limit 1 --json databaseId --jq ".[0].databaseId") && test -n "$RUN" && L=$(gh run view "$RUN" --log | sed "s/\x1b\[[0-9;]*m//g" | grep -E "Tests:[[:space:]]+[0-9]" | cut -f1,3) && echo "$L" && test "$(echo "$L" | wc -l)" -ge 3'`.
El `sed` quita los códigos ANSI que Pest pueda emitir entre `Tests:` y el número; sin él el `grep` no reconocería la línea
y el comando daría un falso bloqueo. El constructor anota en su informe `base_sqlite`, `base_mariadb` y `base_pgsql`. Si el comando falla (no hay run sobre
esa base o faltan jobs), escribe `bloqueo.md` y **para**.

**Paso previo, antes de tocar la colación** (dos consultas `rg`, con la salida anotada en el informe del constructor):
1. la del Diagnóstico («Colación y consultas existentes»), criterio 22;
2. la del único escritor, criterio 26:
   `rg -n "EntradaBitacora|privacidad_bitacora" src database /home/cesar/Dev/personal/hefesto-laravel-arcop-panel/src`.
   El constructor clasifica a mano cada coincidencia como lectura o escritura (`create`, `forceCreate`, `save`,
   `insert*`, `upsert`, `DB::insert`, `DB::statement`) y anota la clasificación en su informe. Cualquier escritura fuera
   de `BitacoraEnBaseDeDatos` va a `bloqueo.md` y el constructor **para**.

Esta tarea no usa `verificarCadena()`: se escribe en la Tarea 2. Cuando un criterio necesita comprobar un hash, lee la
fila cruda con `DB::table` y recalcula con `CadenaDeBitacora::hash(...)`.

**Criterios** (cada uno con su test, escrito en rojo antes del código):
1. Dos `registrar()` seguidos:
   - secuencias 1 y 2;
   - `hash_anterior` de la primera fila en 64 ceros, y el de la segunda igual al `hash` de la primera;
   - los dos `hash` son hex de 64 caracteres;
   - la cabeza queda en `(2, hash de la segunda)`.
2. `registrar()` escribe `created_at` y `updated_at` iguales a `ocurrido_en` (el `$ocurrido` explícito de la Decisión 2,
   no un `now()` de `updateTimestamps()`), y `EntradaBitacora::secuencia` es un entero (cast).
3. Dos sistemas tienen cadenas independientes, y las dos empiezan en 1.
4. `'Soporte'` y `'soporte'` tienen cadenas distintas, cada una desde 1. **Tiene que correr en MariaDB.** Dentro del
   mismo test, bajo `if (DB::getDriverName() === 'mariadb')` (Decisión 9), además, `information_schema.COLUMNS.COLLATION_NAME` es `utf8mb4_bin` para la columna `sistema` de
   `privacidad_bitacora` y de `privacidad_bitacora_cabezas`, filtrando por `TABLE_SCHEMA = DATABASE()`.
5. Un `registrar()` dentro de una transacción con rollback no deja fila ni mueve la cabeza.
6. **Microsegundos:** con `Carbon::setTestNow('2026-01-01 10:00:00.700000')` y un único
   `registrar('prueba.microsegundos', ['b' => 2, 'a' => 1])` en el sistema `pruebas` (primera fila de la cadena, `secuencia` 1),
   la fila cruda leída con `DB::table` tiene el `ocurrido_en` exactamente `'2026-01-01 10:00:00'` y el `created_at` idéntico; y el `hash`
   guardado es igual a `CadenaDeBitacora::hash(...)` recalculado con esos dos valores y
   `canonico(json_decode(datos, true, 512, JSON_THROW_ON_ERROR))`, **y además** es igual al literal escrito a mano
   `f5f107b94b37d9ac3b395c91d2686821f436530632fb360b091b3b36f56465f0`, sin calcularlo en el test.
   Cadena exacta que se hashea (Decisión 2: `[secuencia, hash_anterior, sistema, evento, datosCanonicos, ocurridoEn19, creadoEn19]`
   con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION`, sin espacios):
   `[1,"0000000000000000000000000000000000000000000000000000000000000000","pruebas","prueba.microsegundos","{\"a\":1,\"b\":2}","2026-01-01 10:00:00","2026-01-01 10:00:00"]`.
   Corre en los tres motores.
7. **Canónico de punta a punta:** con `Carbon::setTestNow('2026-02-03 04:05:06')` y un único `registrar('prueba.canonico', $datos)` en el
   sistema `pruebas` (primera fila, `secuencia` 1), donde `$datos` es
   `['z' => ['y' => 1, 'x' => 'a/b'], 'ñ' => 'año', 'f' => 1.0, 'e' => EstadoDePrueba::Activo, 'v' => [], 'n' => null]` y
   `EstadoDePrueba` es un `enum EstadoDePrueba: string { case Activo = 'activo'; }` declarado en el archivo del test. El
   `hash` guardado es igual al recalculado como en el criterio 6 **y además** al literal escrito a mano
   `bf7213e0b1ca6e36c5ee6bdf49b0a7bc66ca23b3e49bdc29a70d916b365818cd`.
   El cast `array` guarda `{"z":{"y":1,"x":"a\/b"},"ñ":"año","f":1,"e":"activo","v":[],"n":null}` (sin
   `JSON_PRESERVE_ZERO_FRACTION`, así que `1.0` se guarda y se hashea como `1`), que `canonico()` ordena a
   `{"e":"activo","f":1,"n":null,"v":[],"z":{"x":"a/b","y":1},"ñ":"año"}`.
   Cadena exacta que se hashea:
   `[1,"0000000000000000000000000000000000000000000000000000000000000000","pruebas","prueba.canonico","{\"e\":\"activo\",\"f\":1,\"n\":null,\"v\":[],\"z\":{\"x\":\"a/b\",\"y\":1},\"ñ\":\"año\"}","2026-02-03 04:05:06","2026-02-03 04:05:06"]`.
   Corre en los tres motores.
8. Un `UPDATE` de `hash`, `hash_anterior` o `secuencia` sobre un valor no nulo falla en los tres motores, y el de NULL a
   un valor pasa una vez.
9. Lo ya protegido no se pierde: `titular_type`, `titular_id` y `user_id` siguen pudiendo pasar a NULL; un UPDATE de
   `titular_ref` sobre un valor no nulo sigue siendo rechazado; `titular_ref` pasa una vez de NULL a un valor.
10. **La cabeza no retrocede**, en los tres motores: un UPDATE con `NEW.secuencia < OLD.secuencia`, o con la misma
    secuencia y un `hash` distinto, falla; avanzarla pasa.
11a. **Toma de la cabeza con candado:** en MariaDB y PostgreSQL, la consulta de la cabeza lleva `for update` (se ve en
    `DB::listen`). Es un test aparte: en SQLite se marca `skip`, con el motivo escrito.
11b. **Sin `insert ignore` con la cabeza existente**, en **los tres motores, sin `skip` en ninguno** (es un `it()` aparte
    de T1.11a): con la cabeza ya existente, `DB::listen` no ve, sin distinguir mayúsculas, ningún `insert ignore`,
    `insert or ignore` ni `on conflict` en `registrar()`, y tampoco en `encadenarPendientes()`: Laravel compila
    `insertOrIgnore` en SQLite como `insert or ignore into`, que no contiene los otros dos textos.
12. **En los tres motores:** un INSERT directo con una `(sistema, secuencia)` repetida falla por el índice único.
13. Con `config('privacidad.sistema')` vacío, `null`, de 256 caracteres o con espacios en los extremos (`'pruebas '`),
    `registrar()` lanza `SistemaDeBitacoraInvalido` con el mensaje exacto `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres y no empezar ni terminar con espacios.` (sin el valor configurado) y no inserta nada (criterio 21). Con 255 `ñ` (medido con `mb_strlen`), `registrar()` **pasa** y la fila queda guardada, en los
    tres motores.
14. **Ciclo de migraciones** (sin `DatabaseMigrations` ni `migrate:fresh` dentro del test). El test hace, en este orden:
    1. `(require …/2026_12_06_000002_encadenar_las_filas_existentes.php)->down()`;
    2. `(require …/2026_12_06_000001_encadenar_la_bitacora.php)->down()`;
    3. `->up()` de la 1 y luego `->up()` de la 2.

    Comprueba con `hasColumn` y `hasTable` que existen las columnas y la tabla de cabezas, y que los criterios 8, 9 y 10
    siguen cumpliéndose (los triggers están puestos). Corre en SQLite y PostgreSQL, donde el DDL es transaccional; en
    MariaDB va como `skip` con el motivo escrito (cada DDL hace un commit implícito, que rompe `RefreshDatabase`). El
    `migrate:fresh` en limpio ya lo cubre el arranque de cada job, porque `RefreshDatabase` migra desde cero.
15. `proteger()` no falla con una tabla ausente (el caso «sin tablas» no lanza) y no crea un trigger cuando `condiciones()` devuelve `[]` (nunca un
    `WHEN` vacío); `condiciones()` descarta, sin lanzar, solo `secuencia`, `hash_anterior` y `hash` cuando no existen; con un
    `privacidad_bitacora` de solo `id` en la conexión auxiliar, `proteger()` lanza `\RuntimeException` con un mensaje que cumple
    `/^privacidad_bitacora\.\w+ no existe: el guardia de inmutabilidad no se instala incompleto$/` y `sqlite_master` de esa conexión
    no tiene ningún trigger. `MENSAJES['privacidad_bitacora_cabezas']` es exactamente
    el literal de la Decisión 4, y **todo** valor de `MENSAJES` es ASCII imprimible (`/^[\x20-\x7E]+$/`), no contiene `'` y tiene 128
    caracteres o menos. **Sin DDL sobre la conexión principal:** el test usa una conexión auxiliar SQLite en memoria
    (`config(['database.connections.aux' => ['driver' => 'sqlite', 'database' => ':memory:']])`), sin tablas o con un
    `privacidad_bitacora` de solo `id`; comprueba en `sqlite_master` de esa conexión que no hay ningún trigger (en ambos casos). Así corre
    en los tres jobs y no rompe la transacción de `RefreshDatabase` en MariaDB.
16. **Test unitario de `canonico()`** (`CadenaDeBitacoraTest.php`):
    - `canonico(json_decode('{"b":1,"a":{"d":1,"c":2},"l":[2,1]}', true))` y la versión con las claves reordenadas dan
      exactamente `{"a":{"c":2,"d":1},"b":1,"l":[2,1]}`, y los dos hashes son iguales;
    - la lista conserva su orden;
    - un caso con las claves `"10a"`, `9` y `10` en dos órdenes distintos da el mismo canónico;
    - `json_decode('{"1":"a","0":"b"}', true)` y `json_decode('{"0":"b","1":"a"}', true)` dan el mismo canónico,
      exactamente `["b","a"]`, y `canonico` de `{}` y de `[]` dan el mismo resultado;
    - **11 claves numéricas desordenadas:** un objeto con las claves `"0"` a `"10"` en orden desordenado (por ejemplo
      `10,2,0,9,1,3,8,4,7,5,6`) y la lista ordenada de los mismos 11 valores dan el mismo canónico, una lista JSON;
    - **colisión conocida:** `canonico(json_decode('{"0":"a"}', true))` y `canonico(json_decode('["a"]', true))` dan el
      mismo canónico, `["a"]`; el test no intenta forzar la salida como objeto;
    - `canonico('{"a":1}') === "\"{\\\"a\\\":1}\""`: un string se codifica como string;
    - `canonico(null)` da `'null'` (el `null` de PHP se reserva para la columna SQL NULL, que se trata antes de llamar a
      `canonico`);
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

20. **Una sola transacción cubre los tres pasos.** *Norma: una implementación que abra una transacción por consulta
    falla este criterio.* Todos los tests corren dentro de la transacción de `RefreshDatabase`, así que comparar
    `DB::transactionLevel()` no basta. Durante `anexar()` (vía `registrar()`), el test registra en **un único arreglo
    ordenado** los eventos de `Event::listen(TransactionBeginning::class, …)`, `TransactionCommitted::class` y
    `TransactionRolledBack::class` y las consultas de `DB::listen`. Exige que:
    - haya exactamente un `TransactionBeginning` y un `TransactionCommitted` emitidos por `anexar()`, y ningún
      `TransactionRolledBack`;
    - el SELECT `for update` de la cabeza, el INSERT en `privacidad_bitacora` y el UPDATE de
      `privacidad_bitacora_cabezas` queden **todos** entre esos dos eventos, en el arreglo;
    - no haya ningún otro evento de transacción entre ellos;
    - durante `anexar()`, antes del INSERT, las consultas sobre `privacidad_bitacora_cabezas` sean **exactamente** las
      de `tomarCabeza()`, en su orden: el `exists()` (un `select exists(...)`, que no devuelve columnas), el
      `insertOrIgnore` solo si la cabeza no existía, y un único SELECT que devuelve `secuencia` y `hash`, que es el que
      lleva `for update` (en SQLite, ese SELECT). Ninguna otra consulta lee `secuencia` ni `hash` de las cabezas, y no
      hay ninguna lectura de `privacidad_bitacora` (por ejemplo un `MAX(secuencia)`) antes del INSERT, ni dentro ni
      fuera de la transacción. El `exists()`, el SELECT con candado, el INSERT y el UPDATE quedan entre el mismo
      `TransactionBeginning` y el mismo `TransactionCommitted`. Así ninguna implementación puede tomar la secuencia o el
      hash previo de una lectura sin candado. No se adopta el test de dos conexiones solapadas en
      MariaDB y PostgreSQL que pidió la crítica de otra casa del 6-dic (ronda 3): el motivo está escrito abajo.

    En SQLite el `for update` no se emite: en su lugar se toma la lectura de la cabeza (el SELECT sobre
    `privacidad_bitacora_cabezas`), con el motivo escrito, y se comprueban el INSERT y el UPDATE. No se adopta una prueba
    con dos conexiones concurrentes: es frágil y bloquea la suite. Laravel emite `beganTransaction` (en el método `beginTransaction()`) y `committed` (`vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php:72`) también en niveles anidados (savepoints), sin condicionar al nivel.
21. **Espacios en los extremos, en los tres motores:** `config('privacidad.sistema' => 'pruebas ')` (y también
    `' pruebas'`) hace que `registrar()` lance `SistemaDeBitacoraInvalido` y no inserte nada en `privacidad_bitacora` ni
    en `privacidad_bitacora_cabezas`.
22. **Consultas que cruzan `sistema`:** el informe del constructor trae la salida de `rg -n "privacidad_bitacora|EntradaBitacora" src`
    de este repo y de `/home/cesar/Dev/personal/hefesto-laravel-arcop-panel/src` (incluido `LineaDeTiempo.php:40-84`),
    anotada **antes** de cambiar la colación, con cada consulta que cruce `sistema` con otra tabla. Si hay alguna en
    este repo, lleva un `COLLATE` explícito y un test que la ejecuta sin el error 1267 (bajo `if (DB::getDriverName() === 'mariadb')`
    dentro del test, sin `skip`: Decisión 9). Si hay alguna en
    arcop-panel, el constructor escribe `bloqueo.md` y **para**.
23. **Colación de vuelta:** el `down()` de la migración 1 lee `COLLATION_NAME` de `information_schema.COLUMNS` para la
    columna `evento` (con `TABLE_SCHEMA = DATABASE()`), vía `colacionOriginalDeSistema()`, y la aplica en el paso 3b a
    `sistema`; no lee la columna `sistema` ni `TABLE_COLLATION`. En
    MariaDB este `down()` **no se puede ejecutar en un test** (criterio 14: el DDL rompe `RefreshDatabase`), y se acepta:
    el informe del constructor declara «`down()` de la colación sin test de ejecución en MariaDB». Lo que sí se prueba
    es la lectura (criterio 27). El `grep` de la verificación solo comprueba que el literal está en el archivo: no es una prueba y el informe no lo presenta como tal.
24. **`encadenarPendientes()`** (sin `$ids`) encadena solo las filas con las tres columnas en NULL, en orden de `id`,
    devuelve el conteo y no lanza ante una cadena rota. Con `lote: 2` y 5 filas pendientes encadena las 5 (cada lote en
    su propia transacción, hasta que la consulta viene vacía), devuelve 5 y las filas quedan con `secuencia` 1 a 5, cada
    `hash_anterior` igual al `hash` de la anterior y la cabeza en `(5, hash de la quinta)` (se comprueba con
    `DB::table` y `CadenaDeBitacora::hash(...)`, porque `verificarCadena()` es de la Tarea 2). Una segunda llamada
    devuelve 0 y no cambia nada. Las filas parciales se ignoran.
25. **Triggers y funciones contados:** todo test existente que espere un número fijo de triggers o funciones sigue verde
    con `privacidad_bitacora_cabezas` en `MENSAJES`. El constructor los busca con
    `rg -n "sqlite_master|pg_trigger|pg_proc|information_schema.TRIGGERS" tests` y anota en su informe cada archivo
    encontrado; si alguno exige un número distinto, lo cita en `bloqueo.md` con archivo:línea y **para** (solo hay dos
    ediciones permitidas, Decisión 9). Un test nuevo (ida y vuelta) comprueba que `proteger()` crea el trigger de la cabeza y
    `desproteger()` lo quita. Ejecuta DROP/CREATE TRIGGER, que en MariaDB hace commit implícito y rompe
    `RefreshDatabase`: lleva `->skip(fn () => TestCase::hayMariaDb(), …)` con el motivo escrito, igual que
    `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php:286-292` y `:362-365`, y corre en SQLite y PostgreSQL
    (Decisión 9).
26. **Único escritor:** el informe del constructor trae la salida de
    `rg -n "EntradaBitacora|privacidad_bitacora" src database /home/cesar/Dev/personal/hefesto-laravel-arcop-panel/src`,
    anotada **antes** de cambiar la colación, con cada coincidencia clasificada a mano como lectura o escritura
    (`create`, `forceCreate`, `save`, `insert*`, `upsert`, `DB::insert`, `DB::statement`). Solo `BitacoraEnBaseDeDatos`
    puede aparecer como escritura; cualquier otra va a `bloqueo.md`.

27. **Colación original para el rollback** (Copilot): sin DDL, después del `up()`, dentro del mismo test y bajo
    `if (DB::getDriverName() === 'mariadb')` (Decisión 9, nunca `skip`): la colación de `sistema`
    (`information_schema.COLUMNS.COLLATION_NAME`) es `utf8mb4_bin`, y
    `(require …/2026_12_06_000001_encadenar_la_bitacora.php)->colacionOriginalDeSistema(DB::connection())` devuelve
    exactamente el `COLUMNS.COLLATION_NAME` de la columna `evento`, que es distinto de `utf8mb4_bin`. Una
    implementación que lea la colación de `sistema` (devuelve `utf8mb4_bin`) falla este criterio. El valor devuelto
    cumple `/^[A-Za-z0-9_]+$/`, y con una conexión doble cuya consulta no devuelve fila (o devuelve un valor como
    `utf8mb4_bin' --`), el método lanza `\RuntimeException`; esta comprobación sin DDL corre en los tres motores. En SQLite y PostgreSQL
    la comprobación es: durante el `down()` del ciclo de T1.14, un `DB::listen` no ve ninguna consulta que contenga
    `COLLATION_NAME`.
28. **`$lote` inválido:** `encadenarPendientes('pruebas', lote: 0)` y `encadenarPendientes('pruebas', lote: -1)` lanzan
    `\InvalidArgumentException` y no cambian ninguna fila ni la cabeza. Corre en los tres motores.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo: `bash $S/verificar.sh bitacora-cadena 1 --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaTest.php tests/Privacidad/CadenaDeBitacoraTest.php tests/Privacidad/BitacoraCadenaMigracionesTest.php tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php'`
- Verde focal: `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaTest.php tests/Privacidad/CadenaDeBitacoraTest.php tests/Privacidad/BitacoraCadenaMigracionesTest.php tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php'`
- Verde (suite completa): `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
- PHPStan: `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint: `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`
- Colación (guardia de presencia del literal, no prueba del `down()`; criterio 23): `bash $S/verificar.sh bitacora-cadena 1 'grep -q "COLLATION_NAME" database/migrations/2026_12_06_000001_encadenar_la_bitacora.php && grep -q "'evento'" database/migrations/2026_12_06_000001_encadenar_la_bitacora.php && ! grep -q "TABLE_COLLATION" database/migrations/2026_12_06_000001_encadenar_la_bitacora.php'`

## Tarea 2: verificador y comando

**Archivos:**
- `src/Privacidad/Bitacora.php` (`verificarCadena`);
- `src/Privacidad/ResultadoDeCadena.php` y `src/Privacidad/MotivoDeRotura.php`;
- `src/Privacidad/Console/VerificarCadenaCommand.php`;
- `src/Privacidad/CadenaDeBitacora.php` (le suma el parámetro `?array $ids = null` a `encadenarPendientes`, que el
  comando usa, y `huella(object $fila): string`, con la preparación de campos extraída a un método privado compartido
  con `encadenarPendientes`);
- el registro en `src/HefestoSharedServiceProvider.php:124-133`;
- `tests/Privacidad/BitacoraCadenaVerificacionTest.php` (nuevo; ningún archivo de test existente recibe `it()` en esta
  tarea).

**Criterios** (en los tres motores, sin DDL ni tocar triggers). Los casos de alteración se hacen con `DELETE` e `INSERT`
con el mismo `id`, `secuencia`, `hash_anterior` y `hash`, pero otro valor en la columna alterada (el vector de
`InmutabilidadEnBaseDeDatos.php:35-46`, que describe la alteración por DELETE + INSERT o `REPLACE`; las columnas que el
trigger congela están en `:93-95` y las de asignación única en `:158`). **Todo test de motivo afirma también el `id` y la `secuencia` del resultado**,
según la regla de la Decisión 5 (`hueco` y `cabeza_distinta` llevan `id = null`):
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
9. **Cola recortada:** `DELETE` de la última fila da `cabeza_distinta`. Una fila bien encadenada añadida a mano con
   `secuencia = cabeza + 1`, sin mover la cabeza, también da `cabeza_distinta`, con `secuencia` igual a la de la cabeza
   inicial (regla 1b).
10. Borrar todas las filas de un sistema da `cabeza_distinta`.
11. Con filas encadenadas y sin fila de cabeza, da `cabeza_distinta`.
12. Borrar una fila del medio y, además, intentar retroceder la cabeza: el UPDATE de la cabeza falla por el trigger.
    Sin ese UPDATE, el verificador da `hueco`.
13. **Sin encadenar:** una fila insertada con `secuencia`, `hash_anterior` y `hash` en NULL da `sin_encadenar` con su
    `id`. Si además hay una rotura de la cadena, gana el motivo de la rotura.
14. **Filas parciales:** una fila con alguna de las tres columnas no nula y otra nula da `alterada` con su `id` (y con `secuencia = 3` en las tres combinaciones con `secuencia` no nula, `null` en las otras), en cada
    una de las seis combinaciones parciales, un test por combinación sobre una cadena de 2 filas. Las tres combinaciones
    con `secuencia` no nula usan `secuencia = cabeza + 1` (3); las otras tres usan `secuencia` NULL. Con otra
    `secuencia` no nula el resultado lo decidiría ese valor: si choca con una existente, el índice único rechaza el
    INSERT, y si está más allá de `cabeza + 1`, el recorrido sin tope da `hueco` y no `alterada`. Una fila dentro del recorrido (con `secuencia`) y `hash` o `hash_anterior`
    NULL también da `alterada`. Gana sobre `sin_encadenar`.
15. **Mutación sancionada:**
    - con `actingAs` un usuario, registrar filas con un titular, y luego correr `desvincular()` y `registrarConstancia()`;
    - se comprueba que al menos una fila quedó con `titular_id` NULL y `titular_ref` no nulo, y que la fila de la
      constancia quedó con `user_id` NULL;
    - aun así la cadena da `ok`.
16. **Sin fugas y código 2:** se siembra un marcador único en `datos`.
    - **`sistema` con caracteres de control:** una fila antigua con `sistema` igual a `"\e[2J"` (insertada directamente)
      se verifica con el comando: la salida no contiene `\e` (`"\x1B"`) y trae el `sistema` con los caracteres de control
      cambiados por `?`.
    - **`sistema` con etiqueta de Symfony:** una fila antigua con `sistema = '<href=https://x>a</>'` (insertada directamente)
      se verifica con el comando: la salida contiene ese literal completo y no contiene `"\x1B"` (el formateador no la
      convierte en OSC 8).
    - **`sistema` en UTF-8 inválido** (sale de T2.21, donde `--encadenar-pendientes` exige `--sistema` igual al configurado
      y ese sistema nunca se listaría): dentro de `if (DB::getDriverName() === 'sqlite')` en el mismo test, sin `skip`
      (Decisión 9; los otros motores rechazan UTF-8 inválido), se siembra el sistema `pruebas` íntegro y una fila
      `sin_encadenar` con `sistema = "\xC3\x28"`. Se corre `privacidad:verificar-cadena` **sin opciones**. Ese sistema queda
      después de `pruebas` con `SORT_STRING`, así que es la rotura que se informa: el comando sale 1 y la salida contiene
      `0xc328`.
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
    - **sin inyección en la terminal** (`limpiarParaTerminal()`): una fila pendiente con `evento = "\e[1A\e[2K"`, otra
      con `evento = "\u{202E}"` y otra con `evento = '<fg=black;bg=black>oculto</>'`: la salida no contiene `"\x1B"` ni
      `"\u{202E}"`, y contiene el literal completo `<fg=black;bg=black>oculto</>`, que sin `escape()` el formateador
      borra. (El caso de `sistema` en UTF-8 inválido vive en T2.16, porque aquí `--sistema` es el configurado);
    - registra el evento `bitacora.pendientes_encadenados` con `datos` que trae solo `ids` (como máximo los primeros 1000)
      y `total`, y sin la clave `user_id`; la columna `user_id` de esa fila es igual al usuario autenticado (o `null` sin
      usuario); y ese evento entra a la cadena (la verificación da `ok`);
    - **ventana entre el listado y el encadenado:** si, después del listado y antes de la transacción, se siembra una
      fila pendiente con `id` explícito menor o igual al máximo listado (sobra un `id` respecto de `$huellas`), el comando
      sale 2 sin encadenar nada y sin registrar el evento. El gancho es un `DB::beforeExecuting` que actúa una sola vez y
      se ata a la **segunda consulta de pendientes** (la relectura con `lockForUpdate()`, que en SQLite se emite sin
      `for update`): se cuentan las `select` sobre `privacidad_bitacora` que llevan las tres condiciones `is null`
      (`secuencia`, `hash_anterior` y `hash`) y no llevan `limit 1`; la 1 es el listado y la 2 es la que el comando emite
      al abrir su transacción, y el gancho siembra la fila justo antes de ejecutar la 2 (un contador igual a 2, no el
      nivel de transacción: `verificarCadena()` y el listado no abren transacciones, Decisión 5). Las filas de partida
      van sin `id` y el `id` de la fila sembrada sale de un hueco creado con INSERT + DELETE (regla de ids, Decisión 9);
    - **ventana posterior** (criterio 25): una fila sembrada después de la relectura no se certifica;
    - **sustitución con el mismo `id`** (criterio 34);
    - el encadenado y el evento van en la misma transacción: si el registro del evento falla, las filas siguen sin
      encadenar. El fallo se fuerza con un `DB::beforeExecuting` que lanza ante el `insert into privacidad_bitacora`
      cuyos bindings incluyen `bitacora.pendientes_encadenados`. **No** se sustituye `RegistroDeEvidencia`: el evento
      no pasaría por `anexar` y el test no probaría nada.
22. **Alterada, `datos` NULL → `'null'`:** una fila encadenada con `datos` NULL se reemplaza (DELETE+INSERT con el mismo
    `id`, `secuencia`, `hash_anterior` y `hash`) por otra con `datos = 'null'`: da `alterada`. Corre en los tres motores.
23. **Alterada, `datos` NULL → texto que no es JSON:** igual, con `datos = '{x'`: el decode lanza `JsonException` y la fila
    da `alterada` (no la salida 2 del comando). **Corre solo en SQLite.** En MariaDB y PostgreSQL va como `skip` con el
    motivo «la columna rechaza JSON inválido (CHECK JSON_VALID / tipo json)».
24. **Alcance por sistema:** una fila parcial (y una `sin_encadenar`) del sistema B no afecta a `verificarCadena('A')`, que
    da `ok`, ni a `--encadenar-pendientes --sistema=A`, que encadena las pendientes de A; `verificarCadena('B')` sí las
    informa.
25. **Carrera tras la segunda consulta:** con `DB::beforeExecuting` que, una sola vez, antes del primer UPDATE sobre
    `privacidad_bitacora` de `encadenarPendientes`, siembra una fila pendiente con `id` explícito menor que el máximo
    listado (un hueco), el comando termina, las filas listadas quedan encadenadas y esa fila sigue con `secuencia`,
    `hash_anterior` y `hash` en NULL. Las filas de partida van sin `id` y el hueco se crea con INSERT + DELETE (regla
    de ids, Decisión 9; en PostgreSQL, además, `setval` si el test insertó algún `id` explícito).
26. **Escritura concurrente durante el recorrido:** con una cadena íntegra de 3 filas y un `DB::listen` que, una sola
    vez, después de la primera consulta del recorrido sobre `privacidad_bitacora` con `secuencia <= cabezaInicial` (la
    cabeza leída al inicio, 3), hace un `registrar()` en el mismo sistema, `verificarCadena()` da `ok`: el recorrido no
    pasó de la secuencia 3 y la fila 4 se resuelve con la relectura de la cabeza, que avanzó a la secuencia 4; la
    relectura posterior al recorrido de la 4 no avanza. El gancho
    corre con cualquier forma de bucle, porque la primera consulta existe siempre. El test comprueba también que el
    gancho se disparó, y una segunda `verificarCadena()` posterior da `ok` con la secuencia 4.
27. **`$ids` en `encadenarPendientes`:** con `encadenarPendientes($sistema, ids: [...])` y una fila pendiente que no está
    en `$ids` (aunque tenga un `id` menor que el máximo de la lista), esa fila sigue con `secuencia`, `hash_anterior` y
    `hash` en NULL, mientras las pendientes de la lista quedan encadenadas y el conteo devuelto no incluye la excluida.
    Las filas se insertan sin `id` y la excluida es la del medio (regla de ids, Decisión 9).
28. **Sin filas pendientes:** con la cadena íntegra y sin filas pendientes, `--encadenar-pendientes --sistema=<el
    configurado>` sale 0 con «no hay filas pendientes», sin pedir confirmación (con `expectsConfirmation` ausente, el
    test falla si se llama a `confirm`) y sin registrar el evento `bitacora.pendientes_encadenados`.
29. **Adoptante que sustituyó `RegistroDeEvidencia`:** con el contrato reemplazado en el contenedor por un doble que no
    escribe en la tabla, `--encadenar-pendientes --force` encadena las pendientes y el evento
    `bitacora.pendientes_encadenados` queda en `privacidad_bitacora` y entra a la cadena (`verificarCadena()` da `ok`),
    porque el comando escribe con `(new BitacoraEnBaseDeDatos)->registrar(...)` instanciado directamente, por
    `CadenaDeBitacora::anexar`, y no por el contrato ni por el contenedor.
30. **Cabeza que avanzó y deja una fila suelta:** con una cadena íntegra de 3 filas y un `DB::listen` que, una sola vez,
    después de la primera consulta del recorrido, hace un `registrar()` (fila 4, la cabeza avanza a la 4) y luego inserta
    con `DB::table` una fila con `secuencia = 6` (cabeza + 2), `hash_anterior` igual al `hash` de la 4 y un `hash` bien
    calculado, sin fila 5. El primer `verificarCadena()` da `cabeza_distinta`, no `hueco`: la cabeza releída (4) es mayor
    que `cabezaInicial` (3), el segundo recorrido llega solo hasta ella y sus comprobaciones 1 a 4 no ven la fila 6, y la nueva
    relectura de la cabeza al terminar no avanza (sigue en 4) mientras quedan filas con `secuencia` mayor. Sin escritura concurrente, un
    `verificarCadena()` posterior da `hueco` en la secuencia 5. El test comprueba que el gancho se disparó. Las filas de
    partida van sin `id` (regla de ids, Decisión 9).
31. **Escritura legítima entre la relectura de la cabeza y el recorrido de sobrantes:** con una cadena íntegra de 3 filas
    y dos ganchos de `DB::listen`, cada uno una sola vez y sin contar las consultas que emite el propio `registrar()`
    del gancho: (a) después de la primera consulta del recorrido hace un `registrar()` (fila 4, la cabeza avanza a 4);
    (b) después de la **primera consulta sobre `privacidad_bitacora_cabezas` emitida después de que se disparó (a)**
    (la relectura de la cabeza) hace otro `registrar()` por `BitacoraEnBaseDeDatos` (fila 5, la cabeza avanza a 5).
    Se llama `verificarCadena('pruebas')` con el sistema explícito, no sin argumento: la unión de `DISTINCT sistema`
    sin argumento ya es una consulta sobre esa tabla y dispararía (b) antes del recorrido, con lo que una
    implementación sin la regla 3 también daría `ok`. `verificarCadena('pruebas')` da `ok` y el comando sale 0: la
    relectura al terminar el recorrido ve la cabeza 5 y repite desde la 4 hasta la 5. El test registra el orden de los
    ganchos en un arreglo y afirma que los dos se dispararon y que (b) se disparó **después** de (a). Las filas de partida van sin `id`.
32. **`$ids` grande, en grupos de 500:** se siembran 3 filas pendientes reales (sin `id` explícito) y se llama
    `encadenarPendientes($sistema, ids: $lista)` con una `$lista` de 1.200 ids, de los cuales solo esas 3 corresponden a
    filas pendientes reales (el resto no existe en la tabla). Las 3 quedan encadenadas (secuencias 1 a 3, en orden de
    `id`, cabeza en `(3, hash de la tercera)`), el conteo devuelto es 3 y el resto de la lista se ignora. Con
    `DB::listen`, ninguna consulta sobre `privacidad_bitacora` que lleve `in (` tiene entre los paréntesis más de 500
    placeholders `?` (`substr_count`), y se vio más de una consulta con `in (`. Corre en los tres motores.
33. **`$lote` inválido:** `verificarCadena('pruebas', lote: 0)` y `verificarCadena('pruebas', lote: -1)` lanzan
    `\InvalidArgumentException` (no devuelven un `ResultadoDeCadena`). Corre en los tres motores.
34. **Sustitución de una fila pendiente entre la confirmación y la transacción** (huella por `id`): con 3 filas
    pendientes sin `id` explícito (regla de ids, Decisión 9) y un `DB::listen` que, una sola vez, después del listado
    (la primera consulta de pendientes, contada como en el criterio 21; la confirmación, sea `--force` o
    `expectsConfirmation(…, 'yes')`, ocurre después de esa consulta y antes de abrir la transacción) borra la fila del
    medio con `DELETE` y la reinserta con **el mismo `id`** y con otro `evento` (un marcador único), el comando:
    - sale 2 y su salida contiene `las filas pendientes cambiaron` y no contiene el marcador ni el `id`;
    - deja las tres filas con `secuencia`, `hash_anterior` y `hash` en NULL, y la cabeza sin cambios (la misma fila, o
      sin fila si no existía);
    - no registra el evento `bitacora.pendientes_encadenados`.

    Una variante del mismo test borra la fila del medio sin reinsertarla (falta un `id`): mismo resultado, salida 2. El
    test comprueba que el gancho se disparó. Una implementación que compare solo el conjunto de `id` falla el caso de la
    sustitución. En PostgreSQL, la reinserción con `id` explícito reutiliza un `id` ya emitido y no requiere `setval`.
    Corre en los tres motores.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo: `bash $S/verificar.sh bitacora-cadena 2 --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaVerificacionTest.php'`
- Verde focal: `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaVerificacionTest.php tests/Privacidad/BitacoraCadenaTest.php tests/Privacidad/CadenaDeBitacoraTest.php'`
- Verde (suite completa): `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
- PHPStan: `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint: `bash $S/verificar.sh bitacora-cadena 2 '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`

## Tarea 3: backfill y diagnóstico

**Archivos:**
- `database/migrations/2026_12_06_000002_encadenar_las_filas_existentes.php`: el archivo existe desde la Tarea 1 con un
  `up()` vacío; aquí recibe el cuerpo del backfill y `public $withinTransaction = false;` con su comentario;
- `tests/Privacidad/BitacoraCadenaBackfillTest.php`;
- `src/Privacidad/Console/DiagnosticoCommand.php:76-85` (dentro de `revisarIdentidadDelSistema()`, justo después de leer `$sistema`) y el caso nuevo en `tests/Privacidad/DiagnosticoAdopcionTest.php`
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
8. **`DiagnosticoCommand`:** con `PRIVACIDAD_SISTEMA` de más de 255 caracteres, el diagnóstico sale con exit ≠ 0 y la
   línea `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres`; el caso del sistema vacío sigue dando exit ≠ 0. Con 255
   `ñ` (255 caracteres, 510 bytes) el diagnóstico **no** informa ese hallazgo, porque mide con `mb_strlen`. Con
   `'pruebas '` (espacio final) sale con exit ≠ 0 y la línea `PRIVACIDAD_SISTEMA no debe empezar ni terminar con espacios`
   (criterio 10). En los tres casos (vacío, más de 255 caracteres y espacios) la salida trae un único hallazgo, con su
   `consecuencia` y su `arreglo`, y **no contiene el valor configurado** (se prueba con un `PRIVACIDAD_SISTEMA` que
   incluye un marcador único); el diagnóstico retorna temprano y no consulta `Finalidad`.
9. Los tests existentes siguen verdes **sin modificarse**, salvo las dos ediciones permitidas: `BitacoraTest`,
    `BitacoraDesvincularTest`, `AnonimizacionDelGrafoTest`, `RetencionConstanciaTest`, los tres de inmutabilidad y los de
    `AplicarRetencion` y `desvincular()`. En los jobs `test-mariadb` y `test-pgsql` tienen que **correr**, no quedar en
    skipped: lo confirma el arquitecto en el log.
10. **`DiagnosticoCommand` y espacios, en los tres motores:** el caso de `'pruebas '` del criterio 8 corre en SQLite, MariaDB
    y PostgreSQL.
11. **Migración 2 sin transacción envolvente:** `(require …/2026_12_06_000002_encadenar_las_filas_existentes.php)->withinTransaction`
    es `false`, y el archivo contiene el comentario que explica por qué.
12. **Fila antigua con `datos` que no es JSON:** se insertan, sin hash y sin `id` explícito, 2 filas válidas, la fila
    con `datos = '{x'` (con un marcador sembrado en otra columna de contenido) y 2 filas posteriores, y se llama a
    `encadenarPendientes($s, lote: 2)` directamente. Lanza `JsonException` con el mensaje
    `privacidad_bitacora id <id de la fila corrupta>: datos no es JSON válido`, sin el contenido de la fila. Las filas 1
    y 2 quedan encadenadas (secuencias 1 y 2, cabeza en `(2, hash de la 2)`) y la corrupta y las 2 siguientes quedan con
    las tres columnas en NULL. **Corre solo en SQLite.** En MariaDB y PostgreSQL va como `skip` con el motivo «la
    columna rechaza JSON inválido (CHECK JSON_VALID / tipo json)».
13. **La migración propaga la excepción:** con el mismo escenario del criterio 12, el `up()` de la migración 2 lanza
    `JsonException` con el `id` de la fila corrupta en el mensaje y sin su contenido. **Corre solo en SQLite**, con el
    mismo `skip` en MariaDB y PostgreSQL.
14. **Fila insertada por un escritor viejo después de la migración** (en los tres motores): sobre una cadena de 2 filas
    ya encadenada y con la migración 2 corrida, se inserta con `DB::table` una fila directa con `secuencia`,
    `hash_anterior` y `hash` en NULL. `privacidad:verificar-cadena --sistema=<el configurado>` da `sin_encadenar` con su
    `id` y sale 1. Después `privacidad:verificar-cadena --sistema=<el configurado> --encadenar-pendientes --force` la
    encadena y sale 0, y la verificación siguiente sale 0.

15. **`sistema` crudo con colación PAD SPACE (MariaDB):** en MariaDB `'pruebas'` y `'pruebas '` son el mismo sistema por diseño
    (Decisión 8), así que las filas antiguas comparten la cadena con las nuevas; dentro de `if (DB::getDriverName() === 'mariadb')` en el mismo
    test, sin `skip` (Decisión 9): se inserta con `DB::table`, sin hash, una fila antigua con `sistema = 'pruebas '`
    (espacio final) y después filas con `sistema = 'pruebas'`; se corre el `up()` de la migración 2 y
    `verificarCadena('pruebas')` da `ok` (se hashea `$fila->sistema` crudo, Decisión 2). En SQLite y PostgreSQL el mismo
    test siembra solo las filas `'pruebas'` y comprueba `ok`.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo: `bash $S/verificar.sh bitacora-cadena 3 --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaBackfillTest.php tests/Privacidad/DiagnosticoAdopcionTest.php'`
- Verde focal: `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never tests/Privacidad/BitacoraCadenaBackfillTest.php tests/Privacidad/DiagnosticoAdopcionTest.php'`
- Verde (suite completa): `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
- PHPStan: `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint: `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`

## Tarea 4: documentación

**Archivos:** `CHANGELOG.md`, `docs/privacidad/modulo.md` y `stubs/privacidad/eipd.md`.

**Literales verificables.** Cada requisito documental obligatorio lleva un literal que el constructor escribe **tal cual**
(mayúsculas, tildes y espacios incluidos) en la sección que se indica; la verificación los busca con `grep -qF` (o con
`grep -qE` donde se indica una expresión). La verificación solo prueba la presencia de los literales; que el texto
alrededor sea correcto lo revisa el arquitecto.

**Criterios:**
1. `CHANGELOG.md`, en `[Sin publicar]` (los literales deben estar dentro de esa sección, no en versiones anteriores):
   - «Añadido»: la cadena, el verificador y el comando. Literales: `privacidad:verificar-cadena` y
     `--encadenar-pendientes`;
   - «Requiere migrate». Literal: `Requiere migrate`. Dentro de esa entrada:
     - `php artisan migrate` corre **antes de reiniciar los workers** (si el código nuevo atiende tráfico antes de la
       migración, `registrar()` falla con `QueryException` porque la tabla aún no tiene `secuencia` ni `hash`).
       Literales: `antes de reiniciar los workers` y `QueryException`;
     - el backfill puede tardar en tablas grandes. Literal: `puede tardar`;
     - en MySQL y MariaDB la migración cambia la colación de `sistema` a `utf8mb4_bin` en `privacidad_bitacora`.
       Literal: `utf8mb4_bin`;
     - tras reiniciar los workers hay que correr `privacidad:verificar-cadena --sistema=<sistema> --encadenar-pendientes`
       para encadenar las filas que un escritor viejo haya insertado después de la migración. Literal:
       `tras reiniciar los workers`;
   - una entrada con la marca `**Rompe:**` (dentro de la sección que corresponda, como las demás del archivo): sin
     `PRIVACIDAD_SISTEMA`, con más de 255 caracteres o con espacios al principio o al final, `registrar()` lanza
     `SistemaDeBitacoraInvalido`, y `DiagnosticoCommand` falla con más de 255 caracteres o con espacios en los
     extremos. Literales: `**Rompe:**`, `SistemaDeBitacoraInvalido` y `DiagnosticoCommand`;
   - los riesgos declarados de la Decisión, cada uno con su literal:
     - candado: `candado`;
     - deadlock, con su texto exacto: `el paquete no reintenta`;
     - zona horaria con su caso de horario de verano y la recomendación de la conexión: `time_zone`,
       `horario de verano` y la expresión `timezone.[[:space:]]*=>[[:space:]]*.\+00:00` (es decir, `'timezone' => '+00:00'`);
     - adoptante que sustituyó el contrato: `RegistroDeEvidencia`;
     - escritores viejos durante el despliegue: `escritores viejos`;
     - MySQL no probado: `MySQL no probado`;
     - `down()` de la colación sin test de ejecución en MariaDB: `sin test de ejecución en MariaDB`.
2. `docs/privacidad/modulo.md`:
   - **orden de despliegue** (`migrate` corre antes de que el código nuevo atienda tráfico; de lo contrario `registrar()`
     falla con `QueryException`). Literales: `antes de reiniciar los workers` y `QueryException`;
   - **cómo verificar la cadena y los códigos de salida**, uno por línea, con estas frases: `Código de salida 0`
     (íntegra), `Código de salida 1` (cadena rota o filas sin encadenar) y `Código de salida 2` (no se pudo verificar, o
     `--encadenar-pendientes` abortó porque las filas pendientes cambiaron). Nombra los motivos `cabeza_distinta` y
     `sin_encadenar`. Literal del comando: `privacidad:verificar-cadena`;
   - **uso de `--encadenar-pendientes`**: «revisar los `id` listados antes de confirmar» (literal: `listados antes de
     confirmar`) y, si las filas cambian entre el listado y la escritura, el comando aborta con la salida 2 y el mensaje
     `las filas pendientes cambiaron` (literal), sin escribir nada;
   - el **paso posterior al despliegue**: correr `privacidad:verificar-cadena --sistema=<sistema> --encadenar-pendientes`
     tras reiniciar los workers, cuando todos ya corren el código nuevo, porque toda fila que un escritor viejo inserte
     después de la migración queda `sin_encadenar` y la verificación sale 1 hasta repararla. Literales:
     `tras reiniciar los workers` y `escritores viejos`;
   - **riesgos declarados**, cada uno con su literal: `candado`; `el paquete no reintenta` (deadlock); `time_zone`
     (zona horaria) con `horario de verano` (la sesión con `SYSTEM` o una zona con nombre: la hora que cae en el salto de
     primavera se normaliza y sale `alterada`) y la recomendación de la conexión, expresión
     `timezone.[[:space:]]*=>[[:space:]]*.\+00:00`; `RegistroDeEvidencia`; `MySQL no probado`;
     `sin test de ejecución en MariaDB`;
   - **límite declarado**, con el literal `ancla externa`;
   - **lo que la cadena no detecta**: `titular_type`, `titular_id`, `user_id`, `titular_ref`, `updated_at` e `id`, y
     cambiar `datos` de una lista a un objeto con claves 0..n-1 o al revés (`{"0":"a"}` y `["a"]` dan el mismo
     canónico). Literales: `titular_ref`, `updated_at` y `0..n-1`;
   - el límite de **espacios finales** de `sistema` (en MariaDB y MySQL `'pruebas'` y `'pruebas '` son el mismo sistema por
     diseño y comparten cabeza y cadena; cada fila se hashea con su `sistema` crudo; `registrar()` rechaza los valores sin
     recortar, así que solo las filas antiguas pueden traer espacios finales; en PostgreSQL y SQLite son sistemas
     distintos). Literal: `espacios finales`;
   - el ejemplo de programación periódica, en una sola línea de código que **empieza** así:
     `Schedule::command('privacidad:verificar-cadena')->daily()->onFailure(` (el `onFailure` de Laravel corre cuando el
     comando sale con un código distinto de 0), con un comentario encima que contiene el literal
     `salida distinta de 0` y dice que debe avisarse. Debajo, la frase que dice que el paquete no lo agenda y que
     `sin ejecución periódica` la detección no ocurre (literal: `sin ejecución periódica`). Expresión del ejemplo:
     `Schedule::command\(.privacidad:verificar-cadena.\)->daily\(\)->onFailure\(`.
3. `stubs/privacidad/eipd.md`: una fila de control (la integridad de la evidencia; literal: `integridad de la evidencia`)
   que cita `privacidad:verificar-cadena` y `--encadenar-pendientes`, nombra los motivos `cabeza_distinta` y
   `sin_encadenar`, trae el límite declarado (literal `ancla externa`) y la línea «revisar los `id` listados antes de
   confirmar» (literal `listados antes de confirmar`). Trae también el ejemplo de programación periódica con la misma
   forma que en `modulo.md`: la línea que empieza con `Schedule::command('privacidad:verificar-cadena')->daily()->onFailure(`
   y el comentario con el literal `salida distinta de 0`.

**Verificación:** tres funciones buscan cada literal con `grep -qF -e` (`u`: sección `[Sin publicar]` del CHANGELOG; `m`:
`modulo.md`; `e`: la EIPD); `grep -qE` solo para las dos expresiones (zona horaria y ejemplo de `Schedule`). Cualquier
literal ausente corta la cadena con salida ≠ 0:
`bash $S/verificar.sh bitacora-cadena 4 'U=$(awk "/^## \[Sin publicar\]/{f=1;next}/^## \[/{f=0}f" CHANGELOG.md); u(){ printf "%s" "$U" | grep -qF -e "$1"; }; m(){ grep -qF -e "$1" docs/privacidad/modulo.md; }; e(){ grep -qF -e "$1" stubs/privacidad/eipd.md; }; S1="Schedule::command\(.privacidad:verificar-cadena.\)->daily\(\)->onFailure\("; TZ1="timezone.[[:space:]]*=>[[:space:]]*.\+00:00"; test -n "$U" && u "privacidad:verificar-cadena" && u "--encadenar-pendientes" && u "Requiere migrate" && u "antes de reiniciar los workers" && u "QueryException" && u "puede tardar" && u "utf8mb4_bin" && u "tras reiniciar los workers" && u "**Rompe:**" && u "SistemaDeBitacoraInvalido" && u "DiagnosticoCommand" && u "candado" && u "el paquete no reintenta" && u "time_zone" && u "horario de verano" && printf "%s" "$U" | grep -qE "$TZ1" && u "RegistroDeEvidencia" && u "escritores viejos" && u "MySQL no probado" && u "sin test de ejecución en MariaDB" && m "privacidad:verificar-cadena" && m "antes de reiniciar los workers" && m "QueryException" && m "tras reiniciar los workers" && m "escritores viejos" && m "Código de salida 0" && m "Código de salida 1" && m "Código de salida 2" && m "cabeza_distinta" && m "sin_encadenar" && m "--encadenar-pendientes" && m "listados antes de confirmar" && m "las filas pendientes cambiaron" && m "candado" && m "el paquete no reintenta" && m "time_zone" && m "horario de verano" && grep -qE "$TZ1" docs/privacidad/modulo.md && m "RegistroDeEvidencia" && m "MySQL no probado" && m "sin test de ejecución en MariaDB" && m "ancla externa" && m "titular_ref" && m "updated_at" && m "0..n-1" && m "espacios finales" && m "salida distinta de 0" && m "sin ejecución periódica" && grep -qE "$S1" docs/privacidad/modulo.md && e "integridad de la evidencia" && e "privacidad:verificar-cadena" && e "--encadenar-pendientes" && e "cabeza_distinta" && e "sin_encadenar" && e "listados antes de confirmar" && e "ancla externa" && e "salida distinta de 0" && grep -qE "$S1" stubs/privacidad/eipd.md && m "el hash protege el valor numérico tal como PHP lo decodifica: dos grafías del mismo número son la misma evidencia y los enteros fuera de int64 pierden precisión"'`
(con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).

## Verificación final

- Suite completa: `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
  en verde.
- **Quién publica:** el arquitecto, no el constructor, hace el push de la rama, abre el PR en borrador hacia `develop` y
  corre `ci-github.sh` sobre su cabeza. El constructor solo deja commits locales y no hace push ni abre el PR.
- **Skipped por job, contra la base del paso previo 0.** Solo cuando `ci-github.sh` terminó, el arquitecto lee el resumen
  de Pest de cada job del run del PR en borrador con
  `bash $S/verificar.sh bitacora-cadena final 'RUN=$(gh run list --workflow ci.yml --commit "$(git rev-parse HEAD)" --status completed --limit 1 --json databaseId --jq ".[0].databaseId") && test -n "$RUN" && L=$(gh run view "$RUN" --log | sed "s/\x1b\[[0-9;]*m//g" | grep -E "Tests:[[:space:]]+[0-9]" | cut -f1,3) && echo "$L" && test "$(echo "$L" | wc -l)" -ge 3'`
  y exige, por job, la base más exactamente los skips declarados (un test por cada skip, de modo que cada uno suma 1):
  SQLite = `base_sqlite` + 1 (T1.11a); `test-mariadb` = `base_mariadb` + 5 (T1.14, T1.25, T2.23, T3.12 y T3.13); `test-pgsql` =
  `base_pgsql` + 3 (T2.23, T3.12 y T3.13). Cualquier skipped de más es un criterio que no corrió.
- PHPStan: `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`.
- Pint: `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`.
- Escáneres estáticos, ambos con `verificar.sh` (sin él `revisar` rechaza por falta de evidencia en `verificacion.txt`):
  `bash $S/verificar.sh bitacora-cadena final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh bitacora-cadena final 'universal-pattern-detector --with-semgrep .'`.
- **Remota:** como `ci.yml:2-6` no corre con un push a una rama feature, el arquitecto abre un **PR en borrador hacia `develop`** y
  corre `ci-github.sh` sobre su cabeza (el constructor no publica nada). Los jobs SQLite, `test-mariadb` y `test-pgsql` de `ci.yml` tienen que quedar
  en verde. Los criterios de motor de las Tareas 1 y 2 tienen que **correr** en MariaDB y PostgreSQL, no quedar en
  skipped, salvo los `skip` declarados con su motivo (la consulta `for update` en SQLite, el ciclo de migraciones y el ida y vuelta de triggers de T1.25 en
  MariaDB, y los casos de `datos = '{x'` T2.23, T3.12 y T3.13 en MariaDB y PostgreSQL); el criterio 1.4 corre en MariaDB. Lo comprueba el arquitecto en el log del job.

## Fuera de alcance

- Anclar la cabeza fuera de la base (firma o exportación periódica): es otro carril.
- Encadenar otras tablas (consentimientos, solicitudes): solo la bitácora.
- Proteger el DELETE de la bitácora o de la cabeza con trigger: se podría agregar en otro carril. Acá la cadena lo
  **detecta**.
- Reintentar ante un deadlock: el paquete no reintenta.
- Probar MySQL.
- Agendar el verificador desde el provider (como `agendarRetencion()`): lo agenda el adoptante, según la documentación.

## Sellado

Sellado con crítica externa: `/home/cesar/ai-worktrees/hefesto-laravel-shared-bitacora-cadena/.superpowers/minimax/bitacora-cadena/critica-otra-casa.md`. La crítica la hizo Copilot cuenta 2 sobre esta versión del plan. César autorizó esta forma de sellar con carácter temporal (vía dev-8e, 6-dic): `ARQ_CRITICA_PLAN=0` solo procede si esa crítica no trae objeciones de fondo.

PLAN_LISTO
