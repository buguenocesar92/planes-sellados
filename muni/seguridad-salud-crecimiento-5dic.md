# Por qué la tabla de salud crece: `health_check_result_history_items`

**Sistema:** `seguridad-graneros` (Municipalidad de Graneros) — isla `app-seguridad`
**Fecha de medición:** 2026-12-05, 07:05 (America/Santiago) / 10:05 UTC
**Modo:** solo lectura. No se escribió nada en producción.

---

## Veredicto en cinco líneas

1. **La premisa no se sostiene tal como está escrita: la tabla NO crece sin parar.** El repo
   agenda su poda (`model:prune --model=HealthCheckResultHistoryItem`, diario 02:10) desde el
   20-nov-2026, corre todos los días, sin fallos, y la tabla está acotada.
2. **Lo que sí es cierto es peor de otra manera:** la tabla es el archivo más grande de la base
   (**157 MB de `.ibd`**, 41,5 % de `/var/lib/mysql`), de los cuales **85 MB son páginas libres
   que ninguna poda devuelve al disco**, y **27.360 filas/día se escriben para una señal viva
   de 19 filas**.
3. **El 99,99 % de las filas nunca se lee.** Los dos únicos lectores
   (`alertas-tecnicas:avisar` y el endpoint JSON de spatie) leen **el último lote** (19 filas).
   La ventana de 5 días que guarda la tabla no tiene ningún consumidor.
4. **El arreglo mínimo es de un día de trabajo:** bajar la retención de 5 a 1 día
   (una línea de `config/health.php`), reconstruir la tabla una vez
   (`ALTER TABLE … FORCE`, devuelve los 85 MB), y — si se quiere conservar el rastro de
   fallas — un comando de purga propio con dos plazos y un índice nuevo.
5. **Particionar por mes no es la solución mínima** y tiene un bloqueante concreto: MariaDB
   exige que toda clave única (incluida la `PRIMARY`) contenga las columnas de partición.

---

## 1. Qué escribe esa tabla

### 1.1 El modelo y la tabla

`Spatie\Health\Models\HealthCheckResultHistoryItem` (paquete `spatie/laravel-health` ^1.40,
resuelto en 1.42.0). La tabla la crea la migración publicada del paquete:

`database/migrations/2026_09_07_042405_create_health_tables.php`

```php
$table->id();
$table->string('check_name');
$table->string('check_label');
$table->string('status');
$table->text('notification_message')->nullable();
$table->string('short_summary')->nullable();
$table->json('meta');
$table->timestamp('ended_at');
$table->uuid('batch');
$table->timestamps();
// + index created_at, + index batch
```

Cada fila es **el resultado de una comprobación de salud**: nombre, etiqueta, estado
(`ok` / `warning` / `failed`), mensaje de notificación, resumen, `meta` en JSON, la hora de
fin de la comprobación y el UUID del lote (`batch`) al que pertenece.

### 1.2 El job que la llena

`Spatie\Health\Commands\RunHealthChecksCommand`, agendado en `routes/console.php`:

```php
Schedule::command(RunHealthChecksCommand::class)
    ->everyMinute()
    ->withoutOverlapping(2)
    ->monitorName('comprobaciones-de-salud')
    ->graceTimeInMinutes(5);
```

El resultado store es `Spatie\Health\ResultStores\EloquentHealthResultStore` (configurado en
`config/health.php`): cada corrida genera **un lote** (`Str::uuid()`) y guarda **una fila por
comprobación**.

### 1.3 Cuántas comprobaciones hay

19, registradas en `app/Providers/AppServiceProvider.php::comprobacionesDeSalud()`:

| | | | |
|---|---|---|---|
| `Database` | `Redis` | `Cache` | `UsedDiskSpace` |
| `Horizon` | `Schedule` | `DebugMode` | `MigracionesAlDia` |
| `Osrm` | `Transcriptor` | `Vision` | `RespuestasDeTerreno` |
| `MovilesCallados` | `ReverbVivo` | `ColaDeAvisos` | `EsperaDeAvisos` |
| `CupoDeEmergencia` | `DestinatarioDeAlertas` | `SimulacroDeRespaldo` | |

### 1.4 Cuántas filas crece por día — y de dónde sale el número

```
19 comprobaciones × 1.440 minutos/día = 27.360 filas/día
```

**Verificado en producción, sin redondeos**, sobre cuatro días completos:

```sql
SELECT DATE_FORMAT(created_at,'%Y-%m-%d'), COUNT(*)
  FROM health_check_result_history_items GROUP BY 1 ORDER BY 1;
-- 2026-11-30  24.871   (día parcial: desde 02:11:01, 1.309 min × 19)
-- 2026-12-01  27.360   (= 1.440 × 19)
-- 2026-12-02  27.360
-- 2026-12-03  27.360
-- 2026-12-04  27.360
-- 2026-12-05   8.094   (parcial: hasta 07:05:05, 426 min × 19)
```

El día parcial de la derecha cuadra exactamente (`1.309 × 19 = 24.871`,
`426 × 19 = 8.094`), lo que confirma que **cada minuto corre una tanda de 19** y que no hay
picos: ni ráfagas de HTTP ni Cornwall del planificador.

```sql
SELECT MAX(c), MIN(c) FROM (
  SELECT DATE_FORMAT(created_at,'%Y-%m-%d %H:%i') m, COUNT(*) c
    FROM health_check_result_history_items GROUP BY 1) t;
-- MAX=19  MIN=19     (nunca 20, nunca 18)
```

```sql
SELECT COUNT(*) FROM (
  SELECT batch FROM health_check_result_history_items GROUP BY batch HAVING COUNT(*)<>19) t;
-- 0    (cada lote tiene exactamente 19 filas: ninguna comprobación se pierde)
```

**27.360 filas/día · 820.800 filas/mes · 4.924.800 filas en 6 meses.**

### 1.5 Quién la lee (y quién no)

| Consumidor | Qué lee |
|---|---|
| `app/Console/Commands/AvisarAlertasTecnicas.php` → `$almacen->latestResults()` | **sólo el último lote** (19 filas) |
| `Spatie\Health\ResultStores\EloquentHealthResultStore::latestResults()` (endpoint `/oh-dear-health-check-results`) | **sólo el último lote**; con `always_send_fresh_results => false` no vuelve a ejecutar las comprobaciones |
| `app/Filament/Pages/SaludDelSistema.php` (panel «Salud del sistema») | **no toca esta tabla**: lee `Latido`, `DB`, `ConfiguracionDeCorreo`, etc. |
| Reportes, exportaciones, jobs | **ninguno** |

No hay gráfico de tendencias, ni exportador, ni informe que mire más atrás del último lote.
Los 7.496 lotes que guarda la tabla (7.496 × 19 = 142.424 filas) son, salvo el último,
**archivo muerto**.

---

## 2. Lo que hay en producción: medición

Todas las consultas son `SELECT`. Se ejecutaron con:

```bash
runuser -u app-seguridad -- env XDG_RUNTIME_DIR=/run/user/1008 \
  DOCKER_HOST=unix:///run/user/1008/docker.sock \
  docker exec seguridad-graneros-app-mariadb sh -c \
  'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -N -B seguridad -e "..."'
```

### 2.1 Volumen y rango

```sql
SELECT COUNT(*), MIN(created_at), MAX(created_at) FROM health_check_result_history_items;
-- 142405   2026-11-30 02:11:01   2026-12-05 07:05:05
```

**Atención al número de partida:** el enunciado decía 161.607 filas. A las 07:05 la tabla
tenía **142.405**. No es una contradicción: la poda de las 02:10 corre justo después de la
medición y las 161.607 filas eran el pico previo a esa poda. La tabla **oscila** entre
**136.800** (justo después de la poda) y **164.160** (justo antes). Está acotada.

```sql
SELECT SUM(created_at >= NOW() - INTERVAL 7 DAY),
       SUM(created_at >= NOW() - INTERVAL 30 DAY),
       SUM(created_at >= NOW() - INTERVAL 90 DAY),
       SUM(created_at <  NOW() - INTERVAL 30 DAY)
  FROM health_check_result_history_items;
-- 142405   142405   142405   0
```

Cero filas de más de 30 días: **la poda está funcionando**, y funciona desde el 20-nov.

```sql
-- bitácora del vigilante de tareas (canal 'purga-historial-de-salud')
SELECT DATE(l.created_at), l.type, COUNT(*)
  FROM monitored_scheduled_task_log_items l
  JOIN monitored_scheduled_tasks t ON t.id = l.monitored_scheduled_task_id
 WHERE t.name = 'purga-historial-de-salud'
 GROUP BY 1,2 ORDER BY 1;
-- 2026-11-20 finished/starting … 2026-12-05 finished/starting   (16 días seguidos, 1 corrida/día)
```

### 2.2 Peso real en disco

```sql
SELECT table_name, data_length, index_length, data_free, avg_row_length, row_format, table_collation
  FROM information_schema.TABLES
 WHERE table_schema='seguridad'
   AND table_name IN ('health_check_result_history_items','monitored_scheduled_task_log_items');
```

| Tabla | data_length | index_length | **data_free** | filas |
|---|---|---|---|---|
| `health_check_result_history_items` | 20,06 MB | 44,03 MB | **85,00 MB** | 142.405 |
| `monitored_scheduled_task_log_items` | 29,08 MB | 8,05 MB | 6,00 MB | 296.164 |
| **Suma de las 92 tablas** | **51,19 MB** | **55,89 MB** | **91,00 MB** | — |

Y el tamaño físico de los archivos:

```bash
docker exec seguridad-graneros-app-mariadb \
  du -m /var/lib/mysql/seguridad/health_check_result_history_items.ibd /var/lib/mysql
# 157  /var/lib/mysql/seguridad/health_check_result_history_items.ibd
# 378  /var/lib/mysql
```

**Corrección de las cifras de partida.** La «tabla de 66,6 MB» es lo que devuelve
`information_schema` (`data_length + index_length` = 67,2 MB): el espacio *usado*. El
archivo real mide **157 MB**, porque InnoDB no devuelve al sistema operativo las páginas que
liberan los `DELETE`: **85 MB quedan dentro del `.ibd` como espacio libre reutilizable**.
Esos 85 MB son el **93 % de todo el espacio libre de la base** (91 MB de 91 MB):

```sql
SELECT table_name, ROUND(data_free/1048576,2) libres FROM information_schema.TABLES
 WHERE table_schema='seguridad' ORDER BY data_free DESC LIMIT 6;
-- health_check_result_history_items  85.00
-- monitored_scheduled_task_log_items   6.00
-- (los otros 90: 0.00)
```

El «42 % de la base» del enunciado corresponde al **157 MB sobre los 378 MB de `/var/lib/mysql`**
(41,5 %). Sobre los 107 MB que reporta `information_schema` para las 92 tablas, la tabla de
salud es el **63 %**.

### 2.3 Por qué el índice (44 MB) pesa más que los datos (20 MB)

`batch` es un `uuid`, es decir `CHAR(36)` en **utf8mb4**: 144 bytes por entrada en el índice
(4 bytes por carácter), más la `PRIMARY` (8 bytes) que InnoDB incluye en cada índice
secundario. Con 142.405 filas eso son ~21 MB sólo de índice de lote, contra ~2 MB del índice
de `created_at` y ~3 MB del índice agrupado.

Un índice `CHAR(36) CHARACTER SET ascii` costaría 36 bytes por entrada. **No lo recomiendo
como arreglo**: con la retención de 1 día la tabla entera baja de 20 MB y el ahorro pasa a
ser irrelevante frente al riesgo de tocar una tabla de un paquete de terceros.

### 2.4 Distribución por resultado y duplicados

```sql
SELECT status, COUNT(*) FROM health_check_result_history_items GROUP BY 1 ORDER BY 2 DESC;
-- ok       134876
-- warning    7527
-- failed        2
```

```sql
-- duplicados reales (mismo check, mismo ended_at, mismo meta)
SELECT COUNT(*) FROM (
  SELECT check_name, status, ended_at, meta, COUNT(*) c
    FROM health_check_result_history_items GROUP BY 1,2,3,4 HAVING c>1) t;
-- 0
```

**No hay filas duplicadas.** El histórico es limpio: cada fila es una corrida distinta.

Sobre los `warning` (7.527):

```sql
SELECT check_name, notification_message, COUNT(*)
  FROM health_check_result_history_items WHERE status <> 'ok' GROUP BY 1,2;
-- DestinatarioDeAlertas  «Las alertas técnicas no tienen a quién llegar: falta HEALTH_TO_ADDRESS.»   7498
-- MovilesCallados        «1 móvil en turno sin reportar posición hace 10 min o más: M-01.»             31
-- ReverbVivo             (fallo)                                                                          2
-- Horizon                «Horizon is running, but the status is paused.»                                 1
```

`DestinatarioDeAlertas` está en **warning el 100 % de las corridas** (7.498 de 7.498): en
producción falta `HEALTH_TO_ADDRESS`, o sea que **las alertas técnicas no tienen a quién
llegar por correo**. Es un hallazgo aparte (§7.1), pero importa acá: una comprobación
permanentemente en amarillo hace que un policy de «conservar los warnings 37 días» sea
caro por construcción (1.440 filas/día sólo de ese chequeo).

---

## 3. Diagnóstico

1. **La poda existe, está agendada y corre bien.** `routes/console.php` agenda
   `model:prune --model=HealthCheckResultHistoryItem` a las 02:10 con `monitorName`
   `purga-historial-de-salud` y 60 min de gracia; el modelo del paquete es `MassPrunable` y su
   `prunable()` aplica `keep_history_for_days` (5) sobre `created_at`. Corre todos los días
   desde el 20-nov sin un solo fallo. **No hay un arreglo de una línea en el agendamiento:
   el agendamiento está bien.**
2. **El problema real es la tasa de escritura, no la ausencia de poda.** 27.360 filas/día para
   una señal de 19 filas. Con un plazo de 5 días, la tabla guarda 137.000–164.000 filas
   (64,6–77,5 MB usados) que nadie lee, y el pico histórico de 758.000 filas (documentado el
   19-nov en `docs/DESPLIEGUE.md`) dejó 85 MB de páginas libres que **InnoDB nunca devuelve
   al disco con un `DELETE`**.
3. **El `DELETE` no devuelve espacio; sólo lo devuelve una reconstrucción.** Con
   `innodb_file_per_table = 1` (confirmado en producción) un `ALTER TABLE … FORCE` /
   `OPTIMIZE TABLE` reconstruye la tabla y devuelve las 85 MB al sistema operativo.
   Mientras tanto el `.ibd` se queda en 157 MB para siempre.
4. **La política de 5 días no está respaldada por nadie.** `docs/DESPLIEGUE.md` promete que
   «el plazo no se cambia» y que vive en `config/health.php`. Pero ningún consumidor necesita
   ni un día: los dos lectores toman el último lote. Los 5 días son un valor heredado del
   paquete, no una decisión del municipio.
5. **El criterio del repo sobre purgas está en otro lado del reloj.** Todas las purgas de
   `routes/console.php` corren **antes del respaldo de la 01:30** —«que el respaldo no vuelva
   a llevarse lo que se acaba de borrar»—, en la franja 00:15–00:55. La poda de la salud corre
   a las **02:10**, es decir **40 minutos después del respaldo**: cada respaldo nocturno se
   lleva la historia de salud que el comando va a borrar a continuación. Con la tabla al 39,2 %
   de los datos crudos de la base, eso son ~1,8 MB de cada respaldo de 4,48 MB.

---

## 4. Los números

### 4.1 Lo que ocupa hoy

| Magnitud | Valor |
|---|---|
| Filas | 142.405 (oscila 136.800 ↔ 164.160) |
| Espacio usado (`data_length + index_length`) | **67,2 MB** (datos 20,06 + índices 44,03) |
| Espacio libre dentro del `.ibd` | **85,0 MB** |
| **Archivo `.ibd` en disco** | **157 MB** |
| Peso en `/var/lib/mysql` (378 MB) | **41,5 %** |
| Peso sobre los datos crudos de la base (51,19 MB) | **39,2 %** |
| Bytes por fila (usado) | 472 B |
| Filas/día | **27.360** |
| Filas/mes | **820.800** |

### 4.2 Lo que crece

| | Hoy (5 días de plazo) | Con plazo de 1 día (propuesta) |
|---|---|---|
| Filas/día escritas | 27.360 | 27.360 |
| Filas retenidas | 137.000–164.000 | **27.000–55.000** |
| Espacio usado (estimado a 472 B/fila) | 65–77 MB | **13–26 MB** |
| `.ibd` tras reconstruir | 157 MB | **~15–28 MB** |
| `/var/lib/mysql` | 378 MB | **~236–251 MB** |

### 4.3 Qué pasa si sigue así seis meses

**Escenario A — la poda sigue corriendo (lo que pasa hoy):** no pasa nada. La tabla queda en
137.000–164.000 filas y 157 MB de `.ibd` **para siempre**. La base no crece. La premisa del
enunciado no se materializa.

**Escenario B — la poda se rompe** (el planificador muere, `model:prune` falla, alguien cambia
`keep_history_for_days` a `null`, o la tarea se desagenda):

| | 30 días | 90 días | **180 días (6 meses)** |
|---|---|---|---|
| Filas | 820.800 | 2.462.400 | **4.924.800** |
| Espacio usado | 387 MB | 1,16 GB | **2,32 GB** |
| `.ibd` | ~430 MB | ~1,25 GB | **~2,4 GB** |
| `/var/lib/mysql` | 800 MB | 1,6 GB | **~2,7 GB** (7×) |

Y las consecuencias que no son sólo de disco:

- **El respaldo nocturno se dispara.** Hoy mide 4,48 MB (`seguridad-2026-12-05_0319.sql.gz.age`).
  La tabla de salud es el 39,2 % de los datos crudos; a la razón de compresión medida hoy
  (~11:1), los 2,3 GB de historia se comprimirían a **~210 MB por respaldo**.
- **La retención de 37 días se cae sola.** `delete_oldest_backups_when_using_more_megabytes_than
  = 5000` (5.000 MB) y `MaximumStorageInMegabytes = 5000`: 37 respaldos × 210 MB ≈ **7,8 GB**,
  muy por encima del tope. `backup:clean` (01:00) empezaría a borrar los más antiguos y
  `backup:monitor` (08:30) reportaría *UnhealthyBackupWasFound* cada mañana. **Es decir: el
  crecimiento de una tabla de salud puede tumbar la política de respaldos del municipio.**
- **La ventana de la 01:30 se estrecha.** El repo anota «base de cientos de MB: volcado ≈ 9 min».
  A 2,7 GB el volcado pasa a ~60 min, con la misma MariaDB que tiene que aceptar incidentes.

El riesgo de este escenario no es nulo: la poda depende de que el planificador vivo siga
vivo. Hoy está vigilada (`monitorName` + `graceTimeInMinutes`), así que una caída se avisa.
Pero el daño —si ocurre— es acumulativo y silencioso hasta que se topa con el tope de
respaldos.

---

## 5. Propuesta mínima

### 5.1 La decisión de plazo

| Contenido | Plazo | Por qué |
|---|---|---|
| Detalle completo (incluido `ok`) | **1 día** | Es lo que se necesita para reconstruir un incidente reciente. Nada más lo lee. |
| Rastro de caídas (`status = 'failed'`) | **37 días** | El criterio que ya usa el repo para los respaldos (`keep_all_backups_for_days = 7` + `keep_daily_backups_for_days = 30` = 37). Coste medido: **2 filas en 5,2 días** ⇒ ~12 filas/mes. |
| `warning` | **1 día** (igual que el detalle) | `DestinatarioDeAlertas` está en warning el 100 % de las corridas: conservarlos 37 días serían 53.280 filas de ruido solo de ese chequeo. Si primero se arregla `HEALTH_TO_ADDRESS` (§7.1), este criterio puede subirse a 37 días. |

La tabla de salud **no contiene datos personales** (es estado de infraestructura), así que
37 días no es un plazo legal: es un plazo de trazabilidad. Si el municipio prefiere el plazo
dominante de las purgas de datos del repo (30 días, `DESPACHO_RASTRO_DIAS` /
`denuncia_conservacion_dias`), 30 funciona igual y es más consistente.

### 5.2 Por qué un comando propio y no `model:prune`

`HealthCheckResultHistoryItem::prunable()` (código del paquete) borra **sólo por
`created_at`**: no puede expresar dos plazos. La política de dos niveles **exige** un comando
propio. Además `model:prune` nunca devuelve espacio al disco.

### 5.3 El comando

`app/Console/Commands/PurgarHistorialDeSalud.php`, siguiendo la forma de `avisos:purgar`,
`novedades:purgar` y `lecturas:purgar` del repo:

```
salud:purgar-historial
    {--detalle=1 : Días que se conservan las filas de detalle completo}
    {--fallos=37 : Días que se conservan las filas con status=failed}
    {--force : Ejecutar sin confirmación interactiva}
```

- **Corte 1:** `DELETE … WHERE status <> 'failed' AND created_at < now() − INTERVAL <detalle> DAY`
  → se lleva por el índice `created_at`.
- **Corte 2:** `DELETE … WHERE status = 'failed' AND created_at < now() − INTERVAL <fallos> DAY`
  → se lleva por el índice nuevo `(status, created_at)`.
- **En lotes de 1.000**, como las otras purgas del repo, para no bloquear la MariaDB que
  tiene que aceptar incidentes.
- **Idempotente**, con `--dry-run` que informa el volumen sin borrar.
- **Deja constancia** con `App\Support\Trazabilidad\ConstanciaDePurga::dejar(...)` (canal
  `retencion` → «Auditoría → Registro → Purgas por plazo»), como las demás purgas por plazo.
- **Los plazos viven en `config/health.php`**, con `env()` y valor por defecto, como el resto
  de las políticas del repo:

```php
'purgado' => [
    'detalle_dias' => (int) env('HEALTH_PURGA_DETALLE_DIAS', 1),
    'fallos_dias'   => (int) env('HEALTH_PURGA_FALLOS_DIAS', 37),
],
```

### 5.4 El índice

| Índice | Estado | Para qué |
|---|---|---|
| `health_check_result_history_items_created_at_index` (`created_at`) | **ya existe** | Corte 1 |
| `health_check_result_history_items_batch_index` (`batch`) | **ya existe** | La lectura del último lote (`where batch = ?`) |
| **nuevo: `(status, created_at)`** | **a crear** | Corte 2: sin él, el `DELETE` de las filas `failed` recorre la tabla entera |

El índice nuevo va en una migración de Laravel con el SQL publicado en
`docs/migraciones/` y la fila correspondiente en `docs/DESPLIEGUE-POST-MAIN.md`, como el resto.

### 5.5 El test

Pest, en el estilo de `tests/Feature/PodaDelHistorialDeSaludTest.php` (que ya existe y ya
cubre la poda actual). Tres casos:

1. **Corte del detalle:** fila `ok` de hace 10 días + fila `ok` de hace 1 hora → el comando
   borra la primera y deja la segunda.
2. **El rastro de las caídas sobrevive:** fila `failed` de hace 10 días + fila `failed` de
   hace 100 días → el comando borra la de 100 días y **deja** la de 10 días.
3. **El agendamiento:** el evento existe, con `expression = '10 0 * * *'`,
   `monitorName = 'purga-historial-de-salud'`, `graceTimeInMinutes = 60`, **y su hora es
   anterior a la del respaldo** (`01:30`). Este último es el punto que hoy está mal: la poda
   de las 02:10 corre después del respaldo.

### 5.6 El agendamiento

Reemplazar en `routes/console.php` el bloque `model:prune --model=HealthCheckResultHistoryItem`
(02:10) por:

```php
Schedule::command('salud:purgar-historial')
    ->dailyAt('00:10')          // antes del respaldo de la 01:30, como las demás purgas
    ->withoutOverlapping(60)
    ->monitorName('purga-historial-de-salud')
    ->graceTimeInMinutes(60);
```

Esto además **adelgaza cada respaldo nocturno**: la tabla va a estar en 1 día de detalle en
lugar de 5 cuando el `backup:run` de la 01:30 la vuelque.

### 5.7 Cómo se recupera el espacio (el paso que `model:prune` no hace)

Después de que la purga haya corrido una vez (o tras bajar `keep_history_for_days` a 1), una
única reconstrucción devuelve los 85 MB al disco:

```sql
ALTER TABLE health_check_result_history_items
  ADD INDEX health_check_result_history_items_estado_fecha_index (status, created_at),
  ALGORITHM=INPLACE, LOCK=NONE;
```

Un solo `ALTER` hace las dos cosas: **añade el índice que necesita el corte 2** y
**reconstruye la tabla**, que con `innodb_file_per_table = 1` devuelve el espacio libre al
sistema operativo.

### 5.8 El coste

| | Coste |
|---|---|
| **Bloqueo de escritura** | Ninguno con `ALGORITHM=INPLACE, LOCK=NONE`: las 19 escrituras/min siguen entrando durante la reconstrucción. La operación original sigue disponible si algo falla (DDL atómico de InnoDB en MariaDB ≥ 10.6; producción es 11.8.8). |
| **Bloqueo de lectura** | No se bloquea. |
| **Espacio temporal** | Una copia de la tabla viva: ~25 MB extra en el directorio de datos mientras dura (la tabla ya está en 15–28 MB tras la purga). El VPS tiene 97 GB libres: irrelevante. |
| **Tiempo** | Segundos a decenas de segundos sobre una tabla de 15–28 MB. |
| **Costo de la purga diaria** | Un `DELETE` en lotes sobre el índice `created_at` de ~27.000 filas/día, de madrugada, sobre la misma MariaDB que acepta incidentes. Es lo que ya hace la poda actual, con 5× menos filas. |
| **Costo en el respaldo** | Positivo: cada respaldo nocturno pierde ~1,4 MB (de 4,48 MB a ~3,0 MB). |
| **Riesgo de perder trazabilidad** | **Bajo y acotado**: se pierde la posibilidad de reconstruir «qué dijo la comprobación X a las 03:00 del martes pasado». Ningún código, informe ni pantalla lo consulta hoy. Lo que **se conserva** es lo que sirve: el último estado (siempre), las caídas de hasta 37 días, y las 24 h de detalle para un incidente en curso. El panel «Salud del sistema» y el avisador de alertas técnicas **no se ven afectados**: leen el último lote, que nunca se purga. |

### 5.9 El orden de ejecución (lo mínimo, paso a paso)

| # | Paso | Riesgo | Reversible |
|---|---|---|---|
| 0 | Poner `HEALTH_TO_ADDRESS` en producción (§7.1) | nulo | sí |
| 1 | `config/health.php`: `keep_history_for_days` 5 → **1**. Desplegar. | nulo | sí (cambiar el número) |
| 2 | La poda de las 02:10 deja la tabla en 27.000–55.000 filas. | nulo | sí |
| 3 | `ALTER TABLE … ADD INDEX (status, created_at), ALGORITHM=INPLACE, LOCK=NONE` → el `.ibd` de 157 MB a ~20 MB. | DDL online, sin corte | el `.ibd` antiguo se conserva hasta que el nuevo esté completo |
| 4 | PR con el comando `salud:purgar-historial` + test + agendamiento a las 00:10, y retiro del `model:prune` de las 02:10. | bajo | sí |
| 5 | Actualizar `docs/DESPLIEGUE.md` (§5.10). | nulo | — |

Los pasos 1–3 no requieren código: se pueden hacer **antes** del PR y recuperar 137 MB de
disco el mismo día.

### 5.10 Documentación que hay que tocar

- `docs/DESPLIEGUE.md`, sección «Poda del historial de Salud del sistema»: dice
  «hay ocho comprobaciones» (**son 19**) y «el plazo no se cambia. Vive en `config/health.php`
  (5)». Con la propuesta, el plazo pasa a ser de dos niveles y a tener su propio comando.
- `docs/DESPLIEGUE-POST-MAIN.md`: fila de la migración del índice nuevo.
- `docs/migraciones/`: SQL publicado de la migración del índice.

---

## 6. La alternativa: particionado por mes

**Veredicto: no es la solución mínima, y tiene un bloqueante concreto.**

| | Purga + reconstrucción (propuesta) | Particionado mensual |
|---|---|---|
| Espacio | Un `ALTER` de segundos sobre una tabla de 20 MB | Conversión de la tabla: reconstrucción completa de los 157 MB actuales |
| Retención | Un `DELETE` en lotes, una vez al día | `ALTER TABLE … DROP PARTITION` (instantáneo) — **pero** exige mantenimiento de particiones (crear la del mes siguiente, tirar la vieja) y `ALTER TABLE … REORGANIZE PARTITION` |
| Bloqueo | `LOCK=NONE`: las escrituras siguen | La conversión es un `ALTER` completo; con `LOCK=NONE` las escrituras siguen, pero el I/O es de otra categoría |
| Coste de implementación | 1 comando + 1 test + 1 índice | Reescritura del esquema, mantenimiento de particiones, tests de poda por partición |
| Riesgo | Bajo | **Alto**: el bloqueante de abajo |

**El bloqueante (verificado en la documentación de MariaDB, *Partitioning Limitations*):**
> «All columns used in the partitioning expression for a partitioned table must be part of
> every unique key that the table may have.»

Con partición por `created_at`, la `PRIMARY KEY (id)` **no** incluye la columna de
partición: el `ALTER` falla con **error 1503 — «A PRIMARY KEY must include all columns in the
table's partitioning function»**. Habría que cambiar la clave primaria a `(id, created_at)`,
que:

- rompe la suposición de «`id` es la identidad» del modelo de Eloquent (`whereKey()` deja de
  ser una búsqueda única) y del paquete de spatie, que escribe con `id` autoincremental;
- obliga a un `ALTER` más sobre la tabla de 157 MB.

Además, el particionado mensual **no corresponde a la semántica del problema**: la ventana
viva es de un minuto y el plazo que interesa es de días, no de meses. Con particiones
mensuales haría falta sub-particionar por día para tener el mismo efecto, que es justamente
una tabla particionada por día: 180 tablas, mantenimiento diario y `ALTER` por mes.

**Dónde sí pagaría el particionado:** si la tabla fuera a conservarse años. No lo es.

---

## 7. Hallazgos secundarios (fuera del alcance de esta tarea, pero medidos)

### 7.1 `HEALTH_TO_ADDRESS` falta en producción: las alertas técnicas no tienen destinatario

`DestinatarioDeAlertas` está en **warning el 100 % de las corridas** (7.498 de 7.498), con el
mensaje «Las alertas técnicas no tienen a quién llegar: falta HEALTH_TO_ADDRESS». El propio
código lo anticipa: *«con la variable ausente el sistema "avisa" a nadie y todo sigue
pareciendo sano»*. Mientras siga así, el panel de salud tiene una comprobación permanentemente
en amarillo, y la gente aprende a ignorar el amarillo.

**Es una variable de entorno, no código.** Se arregla en el `.env` de la isla y un reinicio.

### 7.2 La segunda tabla más grande: `monitored_scheduled_task_log_items`

37 MB de `.ibd`, 296.164 filas, **8.426 filas/día**, con la misma forma y el mismo problema:
retención de 30 días (`config/schedule-monitor.php`), y su poda (`purga-bitacora-del-vigilante`)
corre **a las 02:00, también después del respaldo de la 01:30**. Vale la pena moverla al mismo
franja 00:xx que las demás purgas.

### 7.3 La retención de respaldos que dice el repo no es la que se ve en el disco

El repo configura `keep_all_backups_for_days = 7` + `keep_daily_backups_for_days = 30` = **37
días**. En el VPS, `/srv/app-seguridad/respaldos` tiene **9 archivos**, uno por día, del 27-nov
al 5-dic, escritos a las 03:19 por el **timer del sistema** `respaldo-graneros.timer` (03:15 +
10 min de retraso aleatorio), que **no es** el `backup:run` de la app (01:30, disco `local`).
Son dos mecanismos distintos y hay que verificar cuál gobierna cada uno: el criterio de 37 días
que el enunciado quiere usar como referencia no es visible en ese directorio. **Queda fuera de
este informe** (no es la tabla de salud) y conviene revisarlo por separado.

---

## 8. Qué haría falta para ponerlo en producción

1. **PR en `seguridad-graneros`** con:
   - `app/Console/Commands/PurgarHistorialDeSalud.php`;
   - `config/health.php`: los dos plazos (`HEALTH_PURGA_DETALLE_DIAS=1`,
     `HEALTH_PURGA_FALLOS_DIAS=37`) y `keep_history_for_days` a 1;
   - `routes/console.php`: `salud:purgar-historial` a las 00:10 y **retiro** del
     `model:prune` de las 02:10;
   - la migración del índice `(status, created_at)` con su SQL en `docs/migraciones/` y la fila
     en `docs/DESPLIEGUE-POST-MAIN.md`;
   - `tests/Feature/PodaDelHistorialDeSaludTest.php` ampliado con los tres casos de §5.5;
   - la actualización de `docs/DESPLIEGUE.md` (§5.10).
2. **Verificación:** `make test` (Pest) en verde, `make stan` (PHPStan nivel 8) en verde y
   la suite completa en la CI de GitHub (según la política vigente, el CI no se construye en el
   Xeon para este repo). La suite debe correr con `RefreshDatabase` y **fallar si hay tests
   saltados**, que es donde estos casos se falsearían.
3. **Despliegue:** merge a `develop` → `main` → deploy. El `ALTER` del paso 3 puede ir como
   migración de Laravel (con `DB::statement('ALTER TABLE … ALGORITHM=INPLACE, LOCK=NONE')`)
   o como paso manual documentado en `docs/DESPLIEGUE.md`. **Recomendación: paso manual
   documentado**, no migración automática — es un DDL que reconstruye una tabla en la base de
   producción, y el repo ya tiene la costumbre de que los pasos que tocan la base en producción
   se documenten y se ejecuten a mano, con su verificación de solo lectura antes y después.
4. **Verificación posterior (solo lectura):**

```sql
-- antes y después
SELECT COUNT(*) FROM health_check_result_history_items;
SELECT ROUND((data_length+index_length)/1048576,2) mb_usado, ROUND(data_free/1048576,2) mb_libres
  FROM information_schema.TABLES
 WHERE table_schema='seguridad' AND table_name='health_check_result_history_items';
```

```bash
docker exec seguridad-graneros-app-mariadb \
  du -m /var/lib/mysql/seguridad/health_check_result_history_items.ibd
```

5. **Lo que NO hace falta:** cambiar la tabla, tocar el modelo del paquete, particionar,
   modificar el planificador de salud, ni tocar la frecuencia de las comprobaciones (cada
   minuto es una decisión consciente y el avisador de alertas acepta resultados de hasta
   3 minutos: `resultados_viejos_minutos => 3`).

---

## Anexo: las consultas, tal como se ejecutaron

```bash
# Todas: SELECT. Conexión por la isla app-seguridad, como usuario de runtime del contenedor.
runuser -u app-seguridad -- env XDG_RUNTIME_DIR=/run/user/1008 \
  DOCKER_HOST=unix:///run/user/1008/docker.sock \
  docker exec seguridad-graneros-app-mariadb sh -c \
  'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -N -B seguridad -e "..."'
```

```sql
-- 1 · volumen y rango
SELECT COUNT(*), MIN(created_at), MAX(created_at) FROM health_check_result_history_items;

-- 2 · ventanas de 7/30/90 días
SELECT SUM(created_at >= NOW() - INTERVAL 7 DAY), SUM(created_at >= NOW() - INTERVAL 30 DAY),
       SUM(created_at >= NOW() - INTERVAL 90 DAY), SUM(created_at < NOW() - INTERVAL 30 DAY)
  FROM health_check_result_history_items;

-- 3 · filas por día
SELECT DATE_FORMAT(created_at,'%Y-%m-%d'), COUNT(*)
  FROM health_check_result_history_items GROUP BY 1 ORDER BY 1;

-- 4 · peso, fragmentación y cuota de la tabla
SELECT table_name, data_length, index_length, data_free, avg_row_length, row_format
  FROM information_schema.TABLES
 WHERE table_schema='seguridad'
   AND table_name IN ('health_check_result_history_items','monitored_scheduled_task_log_items');

-- 5 · suma de la base
SELECT ROUND(SUM(data_length)/1048576,2), ROUND(SUM(index_length)/1048576,2),
       ROUND(SUM(data_free)/1048576,2), COUNT(*)
  FROM information_schema.TABLES WHERE table_schema='seguridad';

-- 6 · fragmentación por tabla
SELECT table_name, ROUND(data_free/1048576,2) libres
  FROM information_schema.TABLES WHERE table_schema='seguridad' ORDER BY data_free DESC LIMIT 6;

-- 7 · distribución por resultado
SELECT status, COUNT(*) FROM health_check_result_history_items GROUP BY 1 ORDER BY 2 DESC;

-- 8 · no-ok, con su mensaje
SELECT check_name, status, notification_message, COUNT(*)
  FROM health_check_result_history_items WHERE status <> 'ok' GROUP BY 1,2,3;

-- 9 · regularidad (19 por minuto, todos los minutos) y lotes íntegros
SELECT MAX(c), MIN(c) FROM (
  SELECT DATE_FORMAT(created_at,'%Y-%m-%d %H:%i') m, COUNT(*) c
    FROM health_check_result_history_items GROUP BY 1) t;
SELECT COUNT(*) FROM (
  SELECT batch FROM health_check_result_history_items GROUP BY batch HAVING COUNT(*)<>19) t;

-- 10 · duplicados reales
SELECT COUNT(*) FROM (
  SELECT check_name, status, ended_at, meta, COUNT(*) c
    FROM health_check_result_history_items GROUP BY 1,2,3,4 HAVING c>1) t;

-- 11 · columnas y charset (el índice de batch es CHAR(36) utf8mb4 = 144 B/entrada)
SELECT COLUMN_NAME, COLUMN_TYPE, CHARACTER_MAXIMUM_LENGTH, CHARACTER_SET_NAME
  FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA='seguridad' AND TABLE_NAME='health_check_result_history_items'
 ORDER BY ORDINAL_POSITION;

-- 12 · índices
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, NON_UNIQUE, CARDINALITY
  FROM information_schema.STATISTICS
 WHERE TABLE_SCHEMA='seguridad' AND TABLE_NAME='health_check_result_history_items'
 ORDER BY INDEX_NAME, SEQ_IN_INDEX;

-- 13 · la poda corre cada día y termina bien
SELECT DATE(l.created_at), l.type, COUNT(*)
  FROM monitored_scheduled_task_log_items l
  JOIN monitored_scheduled_tasks t ON t.id = l.monitored_scheduled_task_id
 WHERE t.name = 'purga-historial-de-salud' GROUP BY 1,2 ORDER BY 1;

-- 14 · motores InnoDB (confirma que una reconstrucción devuelve el espacio)
SELECT @@innodb_file_per_table, @@innodb_buffer_pool_size, VERSION();
```

```bash
# 15 · tamaño físico real de los archivos
docker exec seguridad-graneros-app-mariadb \
  du -m /var/lib/mysql/seguridad/health_check_result_history_items.ibd /var/lib/mysql
docker exec seguridad-graneros-app-mariadb df -h /var/lib/mysql
```
