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
- **`registrarConstancia()`** (`src/Privacidad/Bitacora.php:750-759`) escribe la fila por `registrar()` y después anula
  su `user_id` con un UPDATE: entra a la cadena como cualquier otra fila, y `user_id` queda fuera del hash.
- **Mutación sancionada:** `Bitacora::desvincular()` y `registrarConstancia()` cambian `titular_type`, `titular_id`,
  `user_id` y `titular_ref` después de escrita la fila (anonimización). Esas columnas **no pueden** entrar al hash,
  porque cada anonimización rompería la cadena. Además, hashearlas reabriría la correlación que la anonimización corta:
  un `titular_id` es fácil de enumerar.
- **Concurrencia:** no hay ningún bloqueo en la escritura de la bitácora. Dos `registrar()` concurrentes leerían la misma
  cabeza y harían una bifurcación en la cadena. Hay que serializar.
- **JSON:** `datos` es `json` en PostgreSQL (no jsonb), LONGTEXT en MariaDB y JSON en MySQL, que reordena las claves. Además el cast `array`
  (`EntradaBitacora.php:31`) serializa enums, Carbon y JsonSerializable. Por eso el hash no puede
  calcularse sobre la cadena cruda guardada: va sobre un JSON canónico.
- **Lectores:**
  - `hefesto-laravel-arcop-panel/src/Bitacora/LineaDeTiempo.php:40-84` (sin cambios);
  - no existe ningún verificador de integridad.

**Decisión** (r2: incorpora las 15 objeciones de la crítica de Opus del 6-dic, en `critica-plan.md`).
1. **Columnas nuevas**, todas `->nullable()`: `secuencia` (unsignedBigInteger), `hash_anterior` (char 64) y `hash`
   (char 64), con índice único `(sistema, secuencia)`. Los tres motores admiten varios NULL en un índice único.
   - Hay una cadena por `sistema`.
   - `EntradaBitacora`: **no** se toca `$guarded = []` (`:28`). Se agrega el cast `'secuencia' => 'integer'` y las tres
     columnas al docblock `@property`.
2. **Qué se hashea:** `hash = sha256(json_canónico([secuencia, hash_anterior, sistema, evento, datos_canónicos, ocurrido_en]))`.
   - **`ocurrido_en`:**
     - `registrar()` usa `$ocurrido = now()->startOfSecond()`, el mismo valor en el INSERT y en el hash. La columna es
       `timestamp` de precisión 0: PostgreSQL y MySQL redondean y MariaDB trunca.
     - Se hashea el literal `Y-m-d H:i:s` en la zona de la app, **sin pasarlo a UTC**.
     - El verificador lee el valor crudo con `DB::table` (los primeros 19 caracteres), no el cast `datetime`.
   - **`datos_canónicos`:**
     - al escribir, `json_decode(json_encode($datos), true)`, es decir lo que el cast va a guardar;
     - al verificar, `json_decode` del valor crudo;
     - en los dos casos, claves ordenadas de forma recursiva con `ksort` en los arrays asociativos (las listas
       conservan su orden) y re-codificado con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION`;
     - si `datos` va cifrado, se hashea lo guardado, nunca el texto en claro.
   - La primera fila de cada sistema lleva `hash_anterior` = 64 ceros.
   - **Fuera del hash:** `titular_*`, `user_id`, `titular_ref`, `created_at` y `updated_at`.
3. **Serialización:** tabla `privacidad_bitacora_cabezas` (`sistema` PK, `secuencia`, `hash`). `registrar()`:
   1. abre `DB::transaction` (un savepoint si ya hay una abierta);
   2. hace `DB::table('privacidad_bitacora_cabezas')->insertOrIgnore(['sistema' => $s, 'secuencia' => 0, 'hash' => str_repeat('0', 64)])`;
   3. hace `lockForUpdate()->where('sistema', $s)->first()`;
   4. inserta la fila con `secuencia + 1` y actualiza la cabeza.

   **Riesgo declarado** (va a docs y al CHANGELOG): el candado dura hasta el commit de la transacción del flujo que la
   envuelve, así que las escrituras de bitácora de un sistema quedan en fila detrás del flujo más largo
   (`desvincular()`, `AplicarRetencion`), con riesgo de deadlock si el flujo ya tomó otros candados.
4. **Inmutabilidad:**
   - Las tres columnas nuevas entran a `InmutabilidadEnBaseDeDatos::COLUMNAS_UNA_SOLA_VEZ['privacidad_bitacora']` (`:158`):
     pueden pasar de NULL a un valor una vez, que es lo que hace el backfill, y nunca cambiar un valor no nulo.
   - Se reinstalan los triggers en los tres motores.
   - Que la cabeza solo avance **queda fuera de alcance**: no se protege con trigger. El verificador detecta una
     cabeza movida (`cabeza_distinta`).
5. **Verificador:** `Bitacora::verificarCadena(?string $sistema = null): ResultadoDeCadena`, más el comando
   `privacidad:verificar-cadena {--sistema=}` (sigue la convención `privacidad:*`), registrado en
   `src/HefestoSharedServiceProvider.php:124-133`.
   - **Algoritmo**, por sistema: `esperada = 1` y `previo = 64 ceros`. Recorre las filas con `secuencia` no nula en
     orden de `secuencia`, en lotes, y en cada fila comprueba, en este orden:
     1. si `secuencia ≠ esperada` → `hueco` en `esperada`;
     2. si `hash_anterior ≠ previo` → `bifurcada`;
     3. si el hash recalculado ≠ `hash` → `alterada`.

     El primer motivo corta el recorrido. Al terminar, si la última `(secuencia, hash)` ≠ la cabeza → `cabeza_distinta`.
     Además, toda fila con `hash IS NULL` → `sin_encadenar` (por ejemplo, la escribió código viejo durante un despliegue).
   - Sale 0 si está íntegra. Si no, sale 1, con la primera secuencia rota y su motivo.
   - **Nunca imprime `datos`** ni otra columna de contenido. Captura `Throwable` y muestra solo la clase de la excepción
     y un motivo genérico, nunca el mensaje: una `QueryException` traería el SQL con sus bindings.
6. **Backfill:** una migración. Por sistema, dentro de una transacción con `insertOrIgnore` + `lockForUpdate` sobre la
   cabeza:
   - parte de la cabeza;
   - encadena solo las filas con `hash IS NULL`, en orden de `id` y en lotes;
   - actualiza la cabeza;
   - es idempotente: si no hay filas con `hash IS NULL`, no cambia nada.

   Lo deja pasar `COLUMNAS_UNA_SOLA_VEZ`, sin desproteger nada ni usar DDL dentro de la transacción.

**Límite declarado** (va a docs y a la EIPD): la cadena **detecta** la alteración o el borrado de una fila, pero no lo
impide. Quien tiene escritura total sobre la base puede recalcular toda la cadena. Para cubrir eso hay que anclar la
cabeza fuera de la base: exportarla de forma periódica a un registro externo o firmarla con una clave fuera de la base.
Eso queda fuera de alcance y se propone como carril aparte.

## Patrones de diseño (Refactoring Guru)

No se propone ninguno. La cadena es una propiedad de los datos y el verificador es un recorrido lineal. Un Chain of
Responsibility o un Decorator sobre `RegistroDeEvidencia` agregaría indirección sin un segundo caso de uso: el contrato
tiene una sola implementación.

## Tarea 1: columnas, cabeza y escritura encadenada

**Archivos:**
- las migraciones de las columnas, el índice y `privacidad_bitacora_cabezas`;
- `BitacoraEnBaseDeDatos.php`;
- `EntradaBitacora.php` (cast y docblock);
- un servicio nuevo `src/Privacidad/CadenaDeBitacora.php` (canónico, hash, cabeza);
- `InmutabilidadEnBaseDeDatos.php` (`COLUMNAS_UNA_SOLA_VEZ`);
- `tests/Privacidad/BitacoraCadenaTest.php`.

**Criterios** (cada uno con su test, escrito en rojo antes del código):
1. Dos `registrar()` seguidos:
   - secuencias 1 y 2;
   - `hash_anterior` de la primera fila en 64 ceros, y el de la segunda igual al `hash` de la primera;
   - los dos `hash` son hex de 64 caracteres;
   - la cabeza queda en `(2, hash de la segunda)`.
2. Dos sistemas tienen cadenas independientes, y las dos empiezan en 1.
3. Un `registrar()` dentro de una transacción con rollback no deja fila ni mueve la cabeza.
4. **Microsegundos:** con `Carbon::setTestNow('2026-01-01 10:00:00.700000')` y `registrar()`, `verificarCadena()` da `ok`.
   Corre en los tres motores.
5. **Canónico de punta a punta:** `registrar()` con un `datos` que trae claves anidadas desordenadas, `ñ`, `/`, el float
   `1.0`, un enum respaldado, `[]` y `null`. Después `verificarCadena()` da `ok`. Corre en los tres motores.
6. Un `UPDATE` de `hash`, `hash_anterior` o `secuencia` sobre un valor no nulo falla en los tres motores, y el de
   NULL a un valor pasa una vez. `titular_*` y `user_id` siguen pudiendo pasar a NULL.
7. **MariaDB y PostgreSQL:** la consulta de la cabeza lleva `for update` (se ve en `DB::listen`). En SQLite se marca
   `skip`, con el motivo escrito. **Sin test concurrente:** `RefreshDatabase` no hace commit y PHP corre en un hilo.
8. **En los tres motores:** un INSERT directo con una `(sistema, secuencia)` repetida falla por el índice único.
9. Con `config('privacidad.sistema')` vacío o de más de 255 caracteres, `registrar()` lanza `SistemaDeBitacoraInvalido`
   y no inserta nada.
10. Un `migrate:fresh` completo seguido de `migrate:rollback --step=2` y `migrate` funciona en los tres motores
    (ver la r3.1).
11. Test unitario de `canonico()` (ver la r3.4).

**Verificación:** `bash $S/verificar.sh bitacora-cadena 1 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete tests/Privacidad'`
(`tests/Privacidad` completo, porque la tarea cambia `registrar()` y `condiciones()`),
más el rojo con `--rojo`. Los casos de MariaDB y PostgreSQL **solo se prueban en CI** (`ci.yml`, jobs `test-mariadb`
y `test-pgsql`): el plan no tiene `## Docker permitido`, así que el constructor no levanta `tools/pest-mariadb.sh`.

## Tarea 2: verificador y comando

**Archivos:**
- `src/Privacidad/Bitacora.php` (`verificarCadena`);
- `src/Privacidad/ResultadoDeCadena.php`;
- `src/Privacidad/Console/VerificarCadenaCommand.php`;
- el registro en `HefestoSharedServiceProvider.php:124-133`;
- `tests/Privacidad/BitacoraCadenaVerificacionTest.php`.

**Criterios** (en los tres motores, sin DDL ni tocar triggers):
1. Una cadena íntegra de 5 filas da `ok`, y el comando sale 0.
2. **Alterada:** `DELETE` de la fila de secuencia 3 e `INSERT` con el mismo `id`, `secuencia`, `hash_anterior` y
   `hash`, pero otro `datos` (el vector de `InmutabilidadEnBaseDeDatos.php:35-46`). Da `alterada` en la 3, y el comando
   sale 1.
3. **Hueco:** `DELETE` de la secuencia 3 da `hueco` en la 3.
4. **Bifurcada:** después de 2 filas, insertar la `secuencia = 3` con `hash_anterior = hash(1)` y un `hash` bien
   calculado sobre su propio contenido. Da `bifurcada` en la 3.
5. **Cola recortada:** `DELETE` de la última fila da `cabeza_distinta`.
6. **Sin encadenar:** una fila insertada con `hash` NULL da `sin_encadenar`.
7. **Mutación sancionada:**
   - con `actingAs` un usuario, registrar filas con un titular, y luego correr `desvincular()` y `registrarConstancia()`;
   - se comprueba que al menos una fila quedó con `titular_id` NULL y `titular_ref` no nulo, y que la fila de la
     constancia quedó con `user_id` NULL;
   - aun así la cadena da `ok`.
8. **Sin fugas:** se siembra un marcador único en `datos`.
   - En los casos 2 a 6, la salida del comando no contiene el marcador.
   - Con un `QueryException` forzado sin DDL, la salida contiene `QueryException` y no contiene `MARCADOR`, `select` ni
     `privacidad_`. Se fuerza con
     `DB::beforeExecuting(fn () => throw new QueryException('testing', 'select … MARCADOR', ['MARCADOR'], new \PDOException('MARCADOR')))`.
     Corre en los tres motores.
9. Borrar todas las filas de un sistema da `cabeza_distinta`.
10. Borrar una fila del medio y, además, intentar retroceder la cabeza: el UPDATE de la cabeza falla por el trigger
    (r4.5). Sin ese UPDATE, el verificador da `hueco`.
11. Con un tamaño de lote bajado a 2 (parámetro de `verificarCadena` o constante inyectable) y 5 filas, la cadena íntegra
    da `ok` y la alterada en la 4 da `alterada` en la 4.
12. `privacidad:verificar-cadena --encadenar-pendientes` encadena las filas `sin_encadenar` (las escritas por código
    viejo durante un despliegue). Después, la verificación da `ok`.

**Verificación:** igual que la Tarea 1, con `BitacoraCadenaVerificacionTest.php`.

## Tarea 3: backfill

**Archivos:** la migración de backfill, más tests en `tests/Privacidad/BitacoraCadenaBackfillTest.php`.

**Criterios:**
1. Filas insertadas sin hash, que simulan las de antes de la migración: después de correr el `up()` de la migración,
   `verificarCadena()` da `ok` y la cabeza coincide con la última fila.
2. Una segunda corrida no cambia ninguna fila ni la cabeza.
3. Sobre una tabla vacía no hace nada.
4. Con filas ya encadenadas y otras sin hash detrás, sigue desde la cabeza.
5. Los tests existentes siguen verdes **sin modificarse**, salvo `AnonimizacionDelGrafoTest.php:549` (ver la r4.1): `BitacoraTest`, `BitacoraDesvincularTest`,
   `AnonimizacionDelGrafoTest`, `RetencionConstanciaTest`, los tres de inmutabilidad y los de `AplicarRetencion` y
   `desvincular()`. En los jobs `test-mariadb` y `test-pgsql` tienen que **correr**, no quedar en skipped: lo confirma el
   arquitecto en el log. Si alguno de esos flujos bloquea más de una tabla, el constructor lo cita por archivo en su
   informe.

**Verificación:** `bash $S/verificar.sh bitacora-cadena 3 '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete tests/Privacidad'`.

## Tarea 4: documentación

- `CHANGELOG.md`, en `[Sin publicar]`: «Añadido» (la cadena, el verificador y el comando) y «Requiere migrate». En esa
  misma nota: el backfill puede tardar en tablas grandes, y el riesgo del candado de la Decisión 3.
- `docs/privacidad/modulo.md`: cómo verificar la cadena, el riesgo del candado y el límite declarado.
- `stubs/privacidad/eipd.md`: una fila de control (la integridad de la evidencia).

## Verificación final

- `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
  en verde. Los skipped por motor se cuentan contra la base.
- `bash $S/verificar.sh bitacora-cadena final '~/bin/carga-segura bcadena-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- **Remota:** los jobs SQLite, `test-mariadb` y `test-pgsql` de `ci.yml` en verde sobre la cabeza. Los casos de los
  criterios 1.4, 1.5, 1.6, 1.7 y 2.1 a 2.6 tienen que **correr** en MariaDB y PostgreSQL, no quedar en skipped. Lo
  comprueba el arquitecto en el log del job.

## Precisiones r3 (segunda crítica de Opus, 6-dic: mandan sobre lo anterior)

1. **Triggers y orden de migraciones.** Cinco migraciones viejas llaman a `proteger()` con las constantes vigentes
   (`2026_08_16_000001…:20`, `2026_08_16_000002:29`, `2026_08_16_000003:25`, `2026_08_24_000001…:80` y
   `2026_12_01_000001…:25`). Por eso `condiciones()`
   (`InmutabilidadEnBaseDeDatos.php:310`) pasa a recibir la `Connection` y **descarta las columnas que no existen**, con
   `$conexion->getSchemaBuilder()->hasColumn($tabla, $nombre)`.
   - El orden del `down()` lo fija la r4.2.
   - Lo prueba el criterio 1.10.
2. **Firmas fijas:**
   - `CadenaDeBitacora::canonico(mixed $datos): ?string` devuelve el JSON canónico, o `null` si `datos` es null.
   - `CadenaDeBitacora::hash(int $secuencia, string $anterior, string $sistema, string $evento, ?string $datosCanonicos, string $ocurridoEn19): string`.
     El arreglo que se hashea es `[secuencia, anterior, sistema, evento, datosCanonicos (string o null), ocurridoEn19]`,
     codificado con los mismos flags.
   - `final readonly class ResultadoDeCadena` con `bool $ok`, `?string $sistema`, `?int $secuencia`, `?int $id` y
     `?MotivoDeRotura $motivo`.
   - `enum MotivoDeRotura: string` con `hueco`, `bifurcada`, `alterada`, `cabeza_distinta` y `sin_encadenar`.
3. **Canónico al escribir:** el texto se obtiene como lo guarda el modelo, con el patrón de `comoSeGuarda()`
   (`Bitacora.php:699-708`): `(new EntradaBitacora)->forceFill(['datos' => $datos])->getAttributes()['datos']`. Después
   se decodifica y pasa por `canonico()`. Al verificar, se usa el crudo de la columna, decodificado y pasado por `canonico()`.
4. **Test unitario de `canonico()`** (Tarea 1, criterio 11):
   - `{"b":1,"a":{"d":1,"c":2},"l":[2,1]}` y una versión con las claves reordenadas dan exactamente
     `{"a":{"c":2,"d":1},"b":1,"l":[2,1]}`;
   - los dos hashes son iguales;
   - la lista conserva su orden.
5. **Sistemas que recorre el verificador:** la unión de `DISTINCT sistema` de la bitácora y de
   `privacidad_bitacora_cabezas`.
6. **Recorrido:** por cursor, con `where('secuencia', '>', $ultima)->orderBy('secuencia')->limit($lote)`. Nunca con
   `chunkById` ni `lazyById`.
7. **`sin_encadenar`:** reporta el `id`. Se revisa **después** del recorrido, así que los motivos de la cadena tienen
   prioridad. Se remedia con `--encadenar-pendientes` (criterio 2.12), que reusa la lógica del backfill, extraída a
   `CadenaDeBitacora::encadenarPendientes(string $sistema, int $lote = 500): int`. La migración del backfill llama a
   ese método.
8. **Nombres de las migraciones:**
   - `2026_12_06_000001_encadenar_la_bitacora.php`: columnas, índice, tabla de cabezas y `proteger()`.
   - `2026_12_06_000002_encadenar_las_filas_existentes.php`: backfill, que llama a `encadenarPendientes` por sistema.
   - Los tests de la Tarea 3 lo invocan con
     `(require dirname(__DIR__, 2).'/database/migrations/2026_12_06_000002_encadenar_las_filas_existentes.php')->up()`.
9. **`sistema` válido antes de `insertOrIgnore`:** en MariaDB compila `INSERT IGNORE`, que convierte errores en
   advertencias. Por eso se exige `sistema` no vacío y de 255 caracteres o menos, o se lanza `SistemaDeBitacoraInvalido`
   (criterio 1.9). `config/privacidad.php:10` no tiene fallback.

## Precisiones r4 (tercera crítica de Opus, 6-dic: mandan sobre todo lo anterior)

1. **`AnonimizacionDelGrafoTest.php:549`:** la Tarea 1 suma `hash`, `hash_anterior` y `secuencia` a
   `$conservadas['privacidad_bitacora']`, con el comentario «no guardan ningún valor del titular: son la huella de la
   cadena». Es la **única** edición permitida a un test existente.
2. **Orden de las migraciones:**
   - `down()` de la migración 1, en este orden exacto:
     1. `InmutabilidadEnBaseDeDatos::desproteger($conexion)`;
     2. `dropUnique` del índice `(sistema, secuencia)`;
     3. `dropColumn(['secuencia', 'hash_anterior', 'hash'])`;
     4. `Schema::dropIfExists('privacidad_bitacora_cabezas')`;
     5. `proteger($conexion)`.
   - `down()` de la migración 2 (backfill): no-op declarado, con un comentario del porqué. Volver los hashes a NULL lo
     rechaza el trigger.
3. **`--encadenar-pendientes`, para que no sirva para blanquear filas falsas:**
   - exige `--sistema`, y `--force` cuando no es interactivo; si no, sale ≠ 0 sin tocar nada;
   - se niega a correr si la cadena de ese sistema tiene cualquier motivo de rotura distinto de `sin_encadenar`;
   - imprime cuántas filas encadenó y sus `id`, nunca `datos`;
   - registra en la bitácora el evento `bitacora.pendientes_encadenados`, con los `id` y el `user_id` de quien lo
     ejecutó (o `null` desde la consola sin usuario). Ese evento entra a la cadena.

   Un test por cada conducta.
4. **`sin_encadenar`** = `secuencia IS NULL OR hash IS NULL OR hash_anterior IS NULL`, con un test por cada una de las
   tres combinaciones. `encadenarPendientes` usa el mismo filtro.
5. **La cabeza no retrocede:** `privacidad_bitacora_cabezas` entra a `InmutabilidadEnBaseDeDatos`.
   - Un UPDATE con `NEW.secuencia < OLD.secuencia`, o con la misma secuencia y un `hash` distinto, se rechaza. DELETE
     queda fuera de alcance.
   - Test en los tres motores: retroceder la cabeza falla, y avanzarla pasa.
   - **Límite declarado corregido:** sin un ancla externa no se detecta un DELETE de la cola junto con un DELETE de la
     fila de la cabeza y su reinserción.
6. **Canónico:** `ksort($arr, SORT_STRING)` en todos los niveles. El test 1.11 suma un caso con las claves `"10a"`, `9`
   y `10` en dos órdenes distintos que da el mismo canónico.
7. **Cambio que rompe:**
   - El CHANGELOG lleva «Cambiado (rompe)»: sin `PRIVACIDAD_SISTEMA`, o con más de 255 caracteres, `registrar()` lanza
     `SistemaDeBitacoraInvalido`.
   - `DiagnosticoCommand` falla si la variable está vacía o es demasiado larga. Va con un test.
   - Las filas antiguas con `sistema = ''` se encadenan y verifican con su propia cadena; el backfill no las valida.
     Hay un test en la Tarea 3.
8. **CI remoto:** `ci.yml:2-6` no corre con un push a una rama feature. La verificación final abre un **PR en borrador
   hacia `develop`** y corre `ci-github.sh` sobre su cabeza.
9. **Firma del comando:** `privacidad:verificar-cadena {--sistema=} {--encadenar-pendientes} {--force}`.
10. **Archivos y tipos:**
    - archivos nuevos:
      - `src/Privacidad/SistemaDeBitacoraInvalido.php`;
      - `src/Privacidad/MotivoDeRotura.php`;
      - `tests/Privacidad/CadenaDeBitacoraTest.php`, el test unitario de `canonico()` y `hash()`;
    - `privacidad_bitacora_cabezas` lleva `string('sistema')->primary()`, `unsignedBigInteger('secuencia')`,
      `char('hash', 64)` y `timestamps()`;
    - el backfill y `encadenarPendientes` escriben **solo** con `DB::table(...)->update()`, nunca por el modelo, cuyo
      `updating` lanza `BitacoraInmutable` (`EntradaBitacora.php:57-61`).
11. **Semántica:**
    - (a) Si no hay cabeza, cuenta como `(0, 64 ceros)`. Hay filas encadenadas y no hay cabeza → `cabeza_distinta`.
    - (b) `verificarCadena(null)` recorre los sistemas en orden alfabético, devuelve la primera rotura y da `ok` solo si
      todos están íntegros. Va un test con dos sistemas y la rotura en el segundo.
    - (c) En MySQL y MariaDB, el hash depende de que no cambie la zona horaria de la sesión (`time_zone`), porque la
      columna es `timestamp`. Va escrito en `docs/privacidad/modulo.md`: si cambia, todo da `alterada`.

## Precisiones r5 (cuarta crítica de Opus, 6-dic: mandan sobre todo lo anterior)

1. **`tests/TestCase.php::defineEnvironment`:** la Tarea 1 lo edita para poner
   `$app['config']->set('privacidad.sistema', 'pruebas')`. Es la segunda y última edición permitida a un archivo de test
   existente; la otra es la r4.1. Hay que confirmar que `DiagnosticoAdopcionTest.php:30` (`''`) y `RetencionTest.php:218`
   (`null`) siguen pisando ese valor y siguen verdes.
2. **`proteger()` tolera tablas y columnas ausentes:**
   - salta toda tabla con `! $conexion->getSchemaBuilder()->hasTable($tabla)`;
   - si `condiciones()` devuelve `[]`, no crea el trigger (nunca un `WHEN` vacío).

   **La cabeza** lleva una constante nueva, `CONDICIONES_PROPIAS['privacidad_bitacora_cabezas']`, con su expresión por
   motor:
   - SQLite: `NEW."sistema" IS NOT OLD."sistema" OR NEW."secuencia" < OLD."secuencia" OR (NEW."secuencia" = OLD."secuencia" AND NEW."hash" IS NOT OLD."hash")`;
   - MySQL y MariaDB: lo mismo con `NOT (NEW.x <=> OLD.x)`;
   - PostgreSQL: lo mismo con `IS DISTINCT FROM`.

   Va con su entrada en `MENSAJES`, de 128 caracteres o menos. El criterio 1.10 cubre de forma explícita un
   `migrate:fresh` en limpio.
3. **Sin deadlock al tomar la cabeza.** El orden queda así:
   1. `lockForUpdate()->where('sistema', $s)->first()`;
   2. solo si devuelve `null`: `insertOrIgnore` y otra vez `lockForUpdate()->...->first()`.

   El criterio 1.7 agrega que, con la cabeza ya existente, `DB::listen` no ve ningún `insert ignore` ni `on conflict`.
   **Esto reemplaza el orden de la Decisión 3.**
4. **Rechazos esperados:** todo UPDATE o INSERT que se espera rechazado y no es la última sentencia del test va como
   `expect(intento(fn () => …))->toThrow(QueryException::class)` (`tests/Pest.php:8-20`), igual que en
   `InmutabilidadEnPostgresTest.php:34-36`.
5. **`encadenarPendientes`** encadena **solo** las filas con `secuencia`, `hash_anterior` y `hash` en NULL.
   - Una fila con alguna de las tres no nula y otra nula se trata como alteración:
     - el verificador la reporta como `alterada`, con su `id`;
     - `--encadenar-pendientes` sale distinto de 0 sin tocar nada.
   - Lleva un test por cada combinación parcial, y otro que muestra la negativa.
   - **Esto reemplaza la r4.4** en lo que toca a la reparación.
6. **Criterio 1.10 en MariaDB:** cada DDL hace un commit implícito, que rompe `RefreshDatabase`.
   - El test del `migrate:fresh` y del `rollback` usa `DatabaseMigrations` en vez de `RefreshDatabase` (`uses(DatabaseMigrations::class)` en su archivo propio, `tests/Privacidad/BitacoraCadenaMigracionesTest.php`).
   - Si eso choca con `TestCase`, se marca `skip` en MariaDB con el motivo escrito. Corre en SQLite y PostgreSQL.
7. **`DiagnosticoCommand`:** con el sistema vacío o de más de 255 caracteres pasa de aviso a **fallo**: exit 1 y la
   línea `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres`.
   - Antes de cambiarlo, el constructor comprueba qué espera `DiagnosticoAdopcionTest.php:30`.
   - Si ese test exige exit 0 con `''`, **no** se cambia el código de salida: queda como aviso, con ese texto, y se
     declara en el CHANGELOG.
   - En los dos casos va un caso nuevo en `DiagnosticoAdopcionTest` sin tocar los existentes. Es un caso agregado, no
     una edición.
8. **Mayúsculas en `sistema`:** el `sistema` de `privacidad_bitacora_cabezas` y el de `privacidad_bitacora` se comparan
   distinguiendo mayúsculas en los tres motores. En MySQL y MariaDB, la columna de la tabla de cabezas lleva
   `->collation('utf8mb4_bin')`. Test: `'Soporte'` y `'soporte'` tienen cadenas distintas.
9. **Archivos por tarea** (para el `git commit --only`):
   - **Tarea 1:**
     - las dos migraciones;
     - `BitacoraEnBaseDeDatos.php`, `EntradaBitacora.php` e `InmutabilidadEnBaseDeDatos.php`;
     - `CadenaDeBitacora.php` y `SistemaDeBitacoraInvalido.php`;
     - `tests/TestCase.php` y `tests/Privacidad/AnonimizacionDelGrafoTest.php`;
     - `tests/Privacidad/BitacoraCadenaTest.php`, `tests/Privacidad/CadenaDeBitacoraTest.php` y
       `tests/Privacidad/BitacoraCadenaMigracionesTest.php`;
     - los tests de inmutabilidad que sumen casos.
   - **Tarea 2:**
     - `Bitacora.php`, `ResultadoDeCadena.php`, `MotivoDeRotura.php`, `Console/VerificarCadenaCommand.php` y
       `HefestoSharedServiceProvider.php`;
     - `tests/Privacidad/BitacoraCadenaVerificacionTest.php`.
   - **Tarea 3:**
     - la migración del backfill, que ya existe desde la Tarea 1; si cambia, se incluye;
     - `tests/Privacidad/BitacoraCadenaBackfillTest.php`;
     - `src/Privacidad/Console/DiagnosticoCommand.php` y el caso nuevo en `tests/…/DiagnosticoAdopcionTest.php`.
   - **Tarea 4:** `CHANGELOG.md`, `docs/privacidad/modulo.md` y `stubs/privacidad/eipd.md`.

## Precisiones r6 (quinta crítica de Opus, 6-dic: mandan sobre todo lo anterior)

1. **Mayúsculas también en la bitácora.** En la migración 1, solo para mysql y mariadb y antes de crear el índice:
   `$table->string('sistema')->collation('utf8mb4_bin')->change()` sobre `privacidad_bitacora`.
   - Es DDL, así que el trigger no lo ve.
   - El `down()` vuelve a la colación de la conexión.
   - El test de la r5.8 (`'Soporte'` y `'soporte'`, cadenas distintas) **tiene que correr en MariaDB**.
   - Se anota en el CHANGELOG.
2. **Orden para tomar la cabeza.** **Reemplaza la r5.3:**
   1. `DB::table('privacidad_bitacora_cabezas')->where('sistema', $s)->exists()`, sin candado;
   2. solo si da `false`, `insertOrIgnore`;
   3. `lockForUpdate()->where('sistema', $s)->first()`.

   **Riesgo declarado** (en docs y CHANGELOG): la primera escritura concurrente de un sistema nuevo puede dar un deadlock
   en InnoDB. MariaDB lo resuelve abortando una de las dos transacciones, que el flujo reintenta. Las escrituras
   siguientes no emiten `insert`. El criterio 1.7 se mantiene.
3. **Criterio 1.10 reemplazado** (sin `DatabaseMigrations` ni `migrate:fresh` dentro del test):
   - el test hace, en este orden:
     1. `(require …/2026_12_06_000002_encadenar_las_filas_existentes.php)->down()`;
     2. `(require …/2026_12_06_000001_encadenar_la_bitacora.php)->down()`;
     3. `->up()` de la 1 y luego `->up()` de la 2;
   - comprueba con `hasColumn` y `hasTable` que existen las columnas y la tabla de cabezas, y que el criterio 1.6 sigue
     cumpliéndose (los triggers están puestos);
   - corre en SQLite y PostgreSQL, donde el DDL es transaccional; en MariaDB va como `skip` con el motivo escrito.

   El `migrate:fresh` en limpio ya lo cubre el arranque de cada job, porque `RefreshDatabase` migra desde cero.
4. **`DiagnosticoCommand`. Reemplaza la r5.7:** ya falla con el sistema vacío (`DiagnosticoCommand.php:72,80-85`, y
   `DiagnosticoAdopcionTest.php:44` exige ≠ 0).
   - Se agrega a `revisarIdentidadDelSistema()` el caso de más de 255 caracteres, con el título
     `PRIVACIDAD_SISTEMA debe tener entre 1 y 255 caracteres`.
   - Se conserva el hallazgo del vacío.
   - Va un caso nuevo de más de 255 caracteres que exige exit ≠ 0 y ese texto.
5. **La Tarea 1 verifica la suite completa:** `~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete`.
   Si un test existente fuera de los dos autorizados (r4.1 y r5.1) falla por el nuevo valor por defecto de
   `privacidad.sistema`, el constructor escribe `bloqueo.md` con archivo:línea y **para**. No lo arregla.
6. **Una sola definición de las filas incompletas. Deroga entera la r4.4:**
   - `sin_encadenar`: solo una fila con `secuencia`, `hash_anterior` y `hash` **las tres en NULL**. Se revisa al final.
   - Una fila con alguna de esas columnas nula y otra no nula es `alterada`, con su `id`. Se revisa **antes** que
     `sin_encadenar`, y el recorrido por secuencia trata un `hash` o `hash_anterior` NULL como `alterada`.
   - Los tests de las combinaciones parciales son los de la r5.5.
7. **Evento de `--encadenar-pendientes`:**
   - el encadenado y el evento `bitacora.pendientes_encadenados` van en la misma `DB::transaction`;
   - el comando rechaza, con exit ≠ 0 y sin tocar nada, un `--sistema` distinto de `config('privacidad.sistema')`;
   - `datos` del evento lleva como máximo los primeros 1000 `id` y el conteo total;
   - lleva un test por cada caso.
8. **`encadenarPendientes()` se implementa en la Tarea 1**, en `CadenaDeBitacora.php`, porque la migración 2 lo usa. Sus
   tests son los de la Tarea 3, y el comando lo usa en la Tarea 2.
9. **Cómo se conecta `CONDICIONES_PROPIAS`:**
   - `condiciones($conexion, $tabla)` agrega `CONDICIONES_PROPIAS[$familia][$tabla]` después de las condiciones de
     columnas filtradas por `hasColumn`. La familia es `sqlite`, `mysql` (para mysql y mariadb) o `pgsql`.
   - `privacidad_bitacora_cabezas` entra a `MENSAJES`.
   - `proteger()` salta las tablas que no existen (r5.2).
   - `desproteger()` no usa `hasTable`, porque su `DROP … IF EXISTS` ya es idempotente.
10. **Códigos de salida del comando:**
    - 0: íntegra;
    - 1: cadena rota;
    - 2: no se pudo verificar, por un `Throwable` capturado.

    El criterio 2.8 comprueba el 2.

## Precisiones r7 (sexta crítica de Opus, 6-dic: mandan sobre todo lo anterior)

1. **Pint en cada tarea y en la final:**
   `bash $S/verificar.sh bitacora-cadena <N|final> '~/bin/carga-segura bcadena -- vendor/bin/pint --test'`.
2. **`canonico(array|int|float|string|bool|null $valor): ?string`** recibe el valor PHP **ya decodificado**, nunca un
   JSON crudo.
   - El test 1.11 llama `canonico(json_decode('{"b":1,…}', true))`.
   - Un caso extra exige `canonico('{"a":1}') === "\"{\\\"a\\\":1}\""`, es decir que un string se codifica como string.
3. **Firma única:** `Bitacora::verificarCadena(?string $sistema = null, int $lote = 500): ResultadoDeCadena`. El test
   2.11 pasa `lote: 2`.
4. **`encadenarPendientes()`:**
   - toma solo las filas con las tres columnas en NULL (`whereNull` × 3, en orden de `id`) e **ignora las parciales**;
   - no verifica la cadena y nunca lanza por una rotura;
   - la negativa ante una cadena rota o una fila parcial vive en el **comando**, que llama antes a `verificarCadena($sistema)`;
   - en la Tarea 3: con una fila parcial presente, la migración 2 termina sin error y la deja intacta.
5. **Deadlock: texto corregido** para docs y CHANGELOG. **Reemplaza la frase de la r6.2:** «el flujo recibe un
   `QueryException` (1213) y falla; el paquete no reintenta; el llamador debe reintentar la operación completa». No se
   agrega ningún reintento.
6. **`created_at` entra al hash:**
   - `registrar()` escribe `created_at` y `updated_at` iguales a `$ocurrido`;
   - el hash suma `created_at19` (los primeros 19 caracteres del crudo, o `null`) como último elemento del arreglo, así
     que la firma de `hash()` suma `?string $creadoEn19`;
   - el backfill hashea lo mismo;
   - criterio 2.13: un DELETE+INSERT que cambia solo `created_at` da `alterada`;
   - los documentos listan lo que **no** detecta la cadena: `titular_type`, `titular_id`, `user_id`, `titular_ref`,
     `updated_at` e `id`.
7. **Colación condicionada al motor:**
   - `if (in_array(DB::connection()->getDriverName(), ['mysql', 'mariadb'], true)) { $col->collation('utf8mb4_bin'); }`,
     y el mismo `if` para el `change()` de la r6.1;
   - el `down()` lee antes `TABLE_COLLATION` de `information_schema.TABLES` para `privacidad_bitacora` y vuelve a esa
     colación.
8. **`--force`:**
   - en modo interactivo y sin `--force`: `confirm(…, default: false)`; si la respuesta es no, sale 1 sin tocar nada;
   - sin interacción y sin `--force`: sale 1;
   - tests: uno con `expectsConfirmation(…, 'no')` y otro con `--no-interaction`.
9. **«Tres motores» = SQLite, MariaDB 11 y PostgreSQL 17**, los de `ci.yml`.
   - MySQL queda **no probado**, declarado en el CHANGELOG y en docs.
   - La lógica por motor trata `mysql` igual que `mariadb`.
   - El reordenamiento de claves solo lo cubre el test unitario 1.11.
10. **Verificación exacta por tarea:**
    - **Rojo:** `bash $S/verificar.sh bitacora-cadena <N> --rojo '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never <archivos de test nuevos de la tarea>'`.
      - T1: `tests/Privacidad/BitacoraCadenaTest.php tests/Privacidad/CadenaDeBitacoraTest.php tests/Privacidad/BitacoraCadenaMigracionesTest.php`.
      - T2: `tests/Privacidad/BitacoraCadenaVerificacionTest.php`.
      - T3: `tests/Privacidad/BitacoraCadenaBackfillTest.php`.
    - **Verde:** `bash $S/verificar.sh bitacora-cadena <N> '~/bin/carga-segura bcadena -- vendor/bin/pest --colors=never --fail-on-incomplete'`
      (suite completa), más PHPStan y Pint.

## Fuera de alcance

- Anclar la cabeza fuera de la base (firma o exportación periódica): es otro carril.
- Encadenar otras tablas (consentimientos, solicitudes): solo la bitácora.
- Proteger el DELETE con trigger: se podría agregar en otro carril. Acá la cadena lo **detecta**.

PLAN_LISTO
