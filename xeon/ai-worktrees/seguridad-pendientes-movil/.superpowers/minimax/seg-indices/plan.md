# Plan seg-indices: índices de rutas de archivo, avisos y bitácora

Repo: `seguridad-graneros` (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/seg-indices`, rama
`feature/claude-seg-indices-20261127`, base `origin/develop` b5fd833b. Stack: Laravel 13, PHP 8.4, Pest 4,
MariaDB 11.8 (InnoDB, utf8mb4_unicode_ci, filas DYNAMIC).

## Diagnóstico

Diez consultas de producción filtran por columnas sin índice y recorren la tabla entera:

| Consulta (archivo:línea) | Filtro | Tabla |
|---|---|---|
| `app/Http/Controllers/FotoPrivadaController.php:138` y `:258` | `where ruta = ?` | `procedimiento_fotos` |
| `app/Http/Controllers/FotoPrivadaController.php:146` | `where foto_cierre_path = ?` | `incidentes` |
| `app/Http/Controllers/FotoPrivadaController.php:175` | `where ruta = ?` | `capturas_de_camara` |
| `app/Http/Controllers/FotoPrivadaController.php:222-223` | `where foto_cierre_path = ? or foto_apertura_path = ?` | `turno_vehiculos` |
| `app/Http/Controllers/AudioPrivadoController.php:170` | `where ruta = ?` | `audios_de_terreno` |
| `app/Console/Commands/PurgarRastroVehiculos.php:173`, `:213`, `:264-287` | `where ruta = ?`, `where ruta_difuminada = ?`, `where foto_cierre_path = ?` (una consulta POR ARCHIVO del disco) | las cinco de arriba |
| `app/Console/Commands/PurgarAvisos.php:58-61` | `where created_at < ? limit 2000` | `notifications` |
| `app/Filament/Widgets/AlertasDeLaSala.php:131-135` | `where type = ? and created_at >= ?` | `notifications` |
| `app/Filament/Resources/ActivityResource.php:131-161` | filtro de fecha sobre `created_at` (el comentario de `:131-136` deja escrito que no hay índice) | `activity_log` |

Verificado contra el esquema real que dejan las migraciones de `origin/develop` en MariaDB 11.8.9
(`information_schema`, base efímera del carril, 27-nov-2026):

- Las nueve columnas de ruta existen y son todas `varchar(255)`: `procedimiento_fotos.ruta` (NOT NULL),
  `procedimiento_fotos.ruta_difuminada`, `audios_de_terreno.ruta`, `capturas_de_camara.ruta`,
  `incidentes.foto_cierre_path`, `turno_vehiculos.foto_apertura_path`, `turno_vehiculos.foto_cierre_path` (las siete
  SIN índice) e `incidente_fotos.ruta`, `incidente_fotos.ruta_difuminada` (estas dos YA tienen índice desde
  `database/migrations/2026_09_30_130000_crear_incidente_fotos.php:40-41`; no se tocan).
- `notifications`: `type varchar(255)`, `created_at timestamp`; su único índice secundario es
  `notifications_notifiable_type_notifiable_id_index`
  (`database/migrations/2026_08_27_114150_create_notifications_table.php:23`).
- `activity_log`: índices `PRIMARY`, `subject`, `causer`, `activity_log_log_name_index`
  (`database/migrations/2026_06_02_124830_create_activity_log_table.php:21`); ninguno sobre `created_at`.
- Ninguna columna es TEXT ni más larga que 255.

**Decisión sobre el prefijo: índice de columna ENTERA, sin prefijo.** `varchar(255)` en utf8mb4 ocupa a lo sumo
1.020 bytes por clave y el compuesto `(type, created_at)` 1.025; el tope de InnoDB con filas DYNAMIC (las que crea
MariaDB 11.8 y las que ya tienen estas tablas) es 3.072 bytes. Un prefijo (`ruta(191)`) sólo hace falta con TEXT o con
filas COMPACT/REDUNDANT (tope 767), y cuesta: el índice deja de ser exacto y no sirve de cobertura. La base ya
tiene índices iguales en `incidente_fotos.ruta` y en `notifications.notifiable_type` (ambos `varchar(255)` enteros),
así que producción ya los admite.

**Decisión sobre ALGORITHM/LOCK: no se fuerzan en la migración.** Para `ADD INDEX` secundario InnoDB usa
`ALGORITHM=INPLACE` y, con el `LOCK=DEFAULT` implícito, el candado menos restrictivo que la operación admite, que es
`LOCK=NONE`: lecturas y escrituras siguen durante la construcción. Se usa el `Blueprint` de Laravel (como
`2026_11_24_120100_indice_de_patente_confirmada_en_procedimiento_fotos.php`) y no SQL crudo. El `.sql.txt` de la
Tarea 2 deja anotado cómo forzarlo si se aplica a mano.

**Idempotencia.** El DDL de MariaDB no es transaccional: si el despliegue se corta después del índice 4, el
reintento chocaría con «Duplicate key name». Por eso `up()` crea cada índice sólo si falta (mismo criterio que
`database/migrations/2026_11_19_100000_indice_de_tipo_y_hora_en_incidentes.php:35`) y `down()` quita sólo los que
están.

**Candado de migraciones aditivas.** `tests/Unit/MigracionesAditivasTest.php` prohíbe `dropIndex` dentro de `up()`
(mira desde `function up(` hasta `function down(`). Por eso `up()` va ANTES que `down()` en el archivo y `up()` no
quita nada.

**Prefijo de la migración.** La última de develop es `2026_11_25_130000_agregar_validacion_de_odometro.php`. Se usa
`2026_11_27_163000`, que no existe en ningún worktree abierto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una migración que agrega diez índices secundarios y sus
  candados de test; no hay lógica de dominio ni acoplamiento que resolver. Agregar un índice no es un patrón.

## Tarea 1: test en rojo, migración, test en verde

Archivos (sólo estos dos):

- `tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php` (nuevo)
- `database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php` (nuevo)

### Paso 1: escribir el test, tal cual

`tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php`, copiado sin cambios (el arquitecto ya lo corrió en verde
contra un borrador de la migración; 15 casos, 62 aserciones):

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/*
 * Candado de los índices de rutas de archivo, avisos y bitácora
 * (migración 2026_11_27_163000_indices_de_rutas_avisos_y_bitacora).
 *
 * Cada descarga privada (foto, audio, captura) y cada pasada de las purgas
 * busca la fila por la ruta del archivo; `avisos:purgar` y las alertas de la
 * sala filtran `notifications` por fecha, y la bitácora filtra `activity_log`
 * por fecha. Sin índice, cada una de esas consultas recorre la tabla entera.
 */
uses(RefreshDatabase::class);

const MIGRACION_DE_INDICES = '2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php';

/** Nombre del índice => [tabla, columnas]: lo que la migración tiene que dejar. */
const INDICES_ESPERADOS = [
    'procedimiento_fotos_ruta_index' => ['procedimiento_fotos', ['ruta']],
    'procedimiento_fotos_ruta_difuminada_index' => ['procedimiento_fotos', ['ruta_difuminada']],
    'audios_de_terreno_ruta_index' => ['audios_de_terreno', ['ruta']],
    'capturas_de_camara_ruta_index' => ['capturas_de_camara', ['ruta']],
    'incidentes_foto_cierre_path_index' => ['incidentes', ['foto_cierre_path']],
    'turno_vehiculos_foto_apertura_path_index' => ['turno_vehiculos', ['foto_apertura_path']],
    'turno_vehiculos_foto_cierre_path_index' => ['turno_vehiculos', ['foto_cierre_path']],
    'notifications_type_created_at_index' => ['notifications', ['type', 'created_at']],
    'notifications_created_at_index' => ['notifications', ['created_at']],
    'activity_log_created_at_index' => ['activity_log', ['created_at']],
];

function migracionDeIndices(): Migration
{
    return require database_path('migrations/'.MIGRACION_DE_INDICES);
}

/**
 * Los índices de una tabla, por nombre, con sus columnas en orden.
 *
 * @return array<string, list<string>>
 */
function indicesDe(string $tabla): array
{
    $indices = [];
    foreach (Schema::getIndexes($tabla) as $indice) {
        $indices[$indice['name']] = $indice['columns'];
    }

    return $indices;
}

/** ¿Algún índice de la tabla EMPIEZA por esa columna? Sólo así sirve a un `where columna = ?`. */
function tieneIndiceQueEmpiezaPor(string $tabla, string $columna): bool
{
    foreach (Schema::getIndexes($tabla) as $indice) {
        if (($indice['columns'][0] ?? null) === $columna) {
            return true;
        }
    }

    return false;
}

it('cada tabla lleva su índice, con el nombre y las columnas esperadas', function (string $nombre, string $tabla, array $columnas): void {
    expect(indicesDe($tabla))->toHaveKey($nombre)
        ->and(indicesDe($tabla)[$nombre])->toBe($columnas);
})->with(function (): Generator {
    foreach (INDICES_ESPERADOS as $nombre => [$tabla, $columnas]) {
        yield $nombre => [$nombre, $tabla, $columnas];
    }
});

it('la migración declara exactamente esos índices', function (): void {
    expect(migracionDeIndices()::INDICES)->toBe(INDICES_ESPERADOS);
});

/*
 * Un índice con prefijo (`ruta(191)`) no sirve de índice de cobertura y deja
 * de ser exacto. Acá no hace falta: todas las columnas son VARCHAR(255)
 * utf8mb4 (1.020 bytes) y el tope de InnoDB con filas DYNAMIC es 3.072.
 */
it('los índices cubren la columna entera, sin prefijo', function (): void {
    $conPrefijo = DB::table('information_schema.statistics')
        ->where('table_schema', DB::connection()->getDatabaseName())
        ->whereIn('index_name', array_keys(INDICES_ESPERADOS))
        ->whereNotNull('sub_part')
        ->pluck('index_name')
        ->all();

    $tipos = [];
    foreach (INDICES_ESPERADOS as [$tabla, $columnas]) {
        foreach ($columnas as $columna) {
            if ($columna === 'created_at') {
                continue;
            }
            $tipos[$tabla.'.'.$columna] = Schema::getColumnType($tabla, $columna, fullDefinition: true);
        }
    }

    expect($conPrefijo)->toBe([])
        ->and(array_unique(array_values($tipos)))->toBe(['varchar(255)']);
});

/*
 * Arquitectura: toda columna que guarda la ruta de un archivo privado
 * (`ruta`, `ruta_*`, `foto_*_path`) se busca por igualdad desde los
 * controladores de descarga y desde las purgas, así que tiene que ser la
 * PRIMERA columna de algún índice. Quien agregue una columna así sin índice
 * rompe este test.
 */
it('toda columna ruta* o foto_*_path es la primera columna de algún índice', function (): void {
    $vigiladas = [];
    $sinIndice = [];

    foreach (Schema::getTables(DB::connection()->getDatabaseName()) as $tabla) {
        foreach (Schema::getColumns($tabla['name']) as $columna) {
            if (preg_match('/^(?:ruta(?:_.+)?|foto_.+_path)$/', $columna['name']) !== 1) {
                continue;
            }

            $vigiladas[] = $tabla['name'].'.'.$columna['name'];
            if (! tieneIndiceQueEmpiezaPor($tabla['name'], $columna['name'])) {
                $sinIndice[] = $tabla['name'].'.'.$columna['name'];
            }
        }
    }

    sort($vigiladas);

    // El candado no puede quedar vacío sin que se note: estas nueve existen hoy.
    expect($vigiladas)->toBe([
        'audios_de_terreno.ruta',
        'capturas_de_camara.ruta',
        'incidente_fotos.ruta',
        'incidente_fotos.ruta_difuminada',
        'incidentes.foto_cierre_path',
        'procedimiento_fotos.ruta',
        'procedimiento_fotos.ruta_difuminada',
        'turno_vehiculos.foto_apertura_path',
        'turno_vehiculos.foto_cierre_path',
    ])->and($sinIndice)->toBe([], 'Estas columnas guardan la ruta de un archivo y no tienen índice: '.implode(', ', $sinIndice));
});

/*
 * `down()` y `up()` de verdad, sobre la base de pruebas. El DDL de MariaDB
 * cierra la transacción de `RefreshDatabase`, pero este test no escribe filas:
 * sólo quita y repone índices, y el `finally` los repone aunque falle a medias.
 */
it('down() quita los diez índices y up() los repone, y las dos son idempotentes', function (): void {
    $migracion = migracionDeIndices();

    try {
        $migracion->down();

        foreach (INDICES_ESPERADOS as $nombre => [$tabla]) {
            expect(indicesDe($tabla))->not->toHaveKey($nombre);
        }

        // Segunda bajada: no queda nada que quitar y no falla.
        $migracion->down();

        $migracion->up();

        foreach (INDICES_ESPERADOS as $nombre => [$tabla, $columnas]) {
            expect(indicesDe($tabla)[$nombre] ?? null)->toBe($columnas);
        }

        // Segunda subida (un despliegue reintentado tras quedar a medias): no falla con «Duplicate key name».
        $migracion->up();
    } finally {
        $migracion->up();
    }

    foreach (INDICES_ESPERADOS as $nombre => [$tabla, $columnas]) {
        expect(indicesDe($tabla)[$nombre] ?? null)->toBe($columnas);
    }
});

it('down() no toca los índices que ya existían antes de esta migración', function (): void {
    $antes = [];
    foreach (array_unique(array_column(INDICES_ESPERADOS, 0)) as $tabla) {
        $antes[$tabla] = array_diff_key(indicesDe($tabla), INDICES_ESPERADOS);
    }
    $migracion = migracionDeIndices();

    try {
        $migracion->down();

        foreach ($antes as $tabla => $indices) {
            expect(indicesDe($tabla))->toBe($indices);
        }
    } finally {
        $migracion->up();
    }
});
```

### Paso 2: verlo en rojo (antes de crear la migración)

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-indices'
bash $S/verificar.sh seg-indices 1 --rojo "$PEST tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php"
```

Salida esperada: Pest falla (faltan los índices y el `require` de la migración no encuentra el archivo);
`verificar.sh --rojo` sale 0.

### Paso 3: la migración

`database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php`. Contrato exacto:

- Clase anónima `return new class extends Migration`, con `declare(strict_types=1);`.
- Constante pública `INDICES`, con ESTE contenido y ESTE orden (nombre del índice => [tabla, columnas]):

```php
    /**
     * Nombre del índice => [tabla, columnas].
     *
     * @var array<string, array{0: string, 1: list<string>}>
     */
    public const INDICES = [
        'procedimiento_fotos_ruta_index' => ['procedimiento_fotos', ['ruta']],
        'procedimiento_fotos_ruta_difuminada_index' => ['procedimiento_fotos', ['ruta_difuminada']],
        'audios_de_terreno_ruta_index' => ['audios_de_terreno', ['ruta']],
        'capturas_de_camara_ruta_index' => ['capturas_de_camara', ['ruta']],
        'incidentes_foto_cierre_path_index' => ['incidentes', ['foto_cierre_path']],
        'turno_vehiculos_foto_apertura_path_index' => ['turno_vehiculos', ['foto_apertura_path']],
        'turno_vehiculos_foto_cierre_path_index' => ['turno_vehiculos', ['foto_cierre_path']],
        'notifications_type_created_at_index' => ['notifications', ['type', 'created_at']],
        'notifications_created_at_index' => ['notifications', ['created_at']],
        'activity_log_created_at_index' => ['activity_log', ['created_at']],
    ];
```

- `up()` va ANTES que `down()` en el archivo. Recorre `INDICES`; si `Schema::hasIndex($tabla, $columnas)` ya es
  verdadero (hay un índice con exactamente esas columnas, se llame como se llame), sigue con el siguiente; si no,
  `Schema::table($tabla, fn (Blueprint $t) => $t->index($columnas, $nombre))`. Sin SQL crudo, sin prefijo de
  longitud, sin `algorithm()` ni candado explícito. `up()` no quita ni renombra nada.
- `down()` recorre `INDICES` en orden inverso; si `Schema::hasIndex($tabla, $nombre)` (por NOMBRE) es falso, sigue;
  si no, `dropIndex($nombre)`. No toca ningún otro índice.
- Docblock de la clase, en español, que explique: qué consultas sirve cada grupo (con las rutas de archivo del
  diagnóstico, sin números de línea), por qué el índice es de columna entera y no con prefijo (los números del
  diagnóstico), por qué es idempotente, que sólo agrega índices secundarios (InnoDB los construye en línea,
  `ALGORITHM=INPLACE` y sin bloquear escrituras) y que `down()` sólo quita los índices con estos nombres.

### Paso 4: verlo en verde

```bash
bash $S/verificar.sh seg-indices 1 "$PEST tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php tests/Unit/MigracionesAditivasTest.php tests/Unit/MigracionesNoTocanRedisTest.php"
```

Salida esperada: salida 0, sin `FAIL` ni `failed` (los avisos amarillos `file_get_contents(/app/.env…)` son del
entorno de pruebas sin `.env` y no cuentan). Los 15 casos del test nuevo pasan.

### Criterios de aceptación

- El test se commitea idéntico al del plan. Si un caso fallara por un error mecánico del propio test (no por el
  criterio que prueba), no se cambia el test: se escribe `bloqueo.md`.
- Los diez índices existen con esos nombres y columnas; ninguno con prefijo.
- `down()` seguido de `up()` deja el esquema igual; ejecutar dos veces cualquiera de las dos no falla.
- `tests/Unit/MigracionesAditivasTest.php` sigue en verde.
- Commit: `git commit --only -- tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php`
  con mensaje `feat(db): índices para las búsquedas por ruta de archivo, avisos y bitácora` y un cuerpo breve con el
  porqué.

## Tarea 2: SQL de respaldo, runbook y CHANGELOG

Archivos (sólo estos tres):

- `docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt` (nuevo)
- `docs/DESPLIEGUE.md`
- `CHANGELOG.md`

### `docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt`

Mismo formato que `docs/migraciones/2026-11-25-validacion-de-odometro.sql.txt` (cabecera en comentarios `--`, SQL,
`INSERT` final en `migrations`). Tiene que decir, en la cabecera:

- `-- Migración: 2026_11_27_163000_indices_de_rutas_avisos_y_bitacora` y el propósito (qué consultas dejan de
  recorrer la tabla entera).
- ADITIVA: diez `ADD INDEX` secundarios; no agrega ni cambia columnas ni filas.
- DESPLIEGUE: `APLICAR_MIGRACIONES=true` sólo en el despliegue que la trae. El orden entre esquema y código da lo
  mismo: el código anterior y el nuevo funcionan con y sin los índices.
- TIEMPO Y BLOQUEO: InnoDB construye cada índice en línea (`ALGORITHM=INPLACE`, `LOCK=NONE`): lecturas y escrituras
  siguen. Al empezar y al terminar cada `ALTER` pide un candado de metadatos breve, que ESPERA a las transacciones
  abiertas sobre esa tabla: una transacción larga (un respaldo lógico sin `--single-transaction`, una sesión
  olvidada) lo deja en espera y encola detrás a las consultas nuevas de esa tabla. Medición del 27-nov-2026 en
  MariaDB 11.8.9 con un millón de filas (datos en memoria): 4,0 s el índice de una ruta `varchar(255)`, 2,9 s el
  compuesto `(type, created_at)`, 1,6 s el de `created_at`. En disco, contar entre 3 y 5 veces eso por millón de
  filas. Con las tablas de este sistema (decenas o cientos de miles de filas) la migración entera queda en segundos.
- COMPROBAR ANTES (sólo lectura), con estas dos consultas escritas en la cabecera:
  `SELECT table_name, table_rows, ROUND(data_length/1048576) AS mb, row_format FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name IN ('procedimiento_fotos','audios_de_terreno','capturas_de_camara','incidentes','turno_vehiculos','notifications','activity_log');`
  (el `row_format` tiene que ser `Dynamic` o `Compressed`: con `Compact` o `Redundant` el tope de la clave es 767
  bytes y los índices sobre `varchar(255)` utf8mb4 fallan con el error 1071) y
  `SELECT trx_id, trx_started, trx_mysql_thread_id FROM information_schema.innodb_trx ORDER BY trx_started;`
  (no debería haber transacciones de minutos).
- COMPROBAR DESPUÉS: `SELECT table_name, index_name, GROUP_CONCAT(column_name ORDER BY seq_in_index) FROM information_schema.statistics WHERE table_schema = DATABASE() AND index_name IN (<los diez nombres>) GROUP BY 1, 2;` devuelve diez filas.
- APLICADO A MANO: se puede agregar `, ALGORITHM=INPLACE, LOCK=NONE` al final de cada `alter table` para que MariaDB
  rechace la operación en vez de bloquear si no pudiera hacerla en línea. Si un índice ya existe, saltarse esa línea.
- Rollback: `down()` quita los diez índices y nada más; no se pierde ningún dato. Para volver atrás se despliega la
  imagen anterior SIN revertir la base. Los diez `alter table … drop index …` van escritos como comentario.
- Que el SQL se obtuvo de la propia migración con `DB::pretend()` (o leyendo `migrate --pretend`) contra una base
  efímera, sin ejecutarlo contra producción.

SQL (diez líneas, en el orden de `INDICES`, con la forma que emite la gramática MariaDB de Laravel 13):

```sql
alter table `procedimiento_fotos` add index `procedimiento_fotos_ruta_index`(`ruta`);
alter table `procedimiento_fotos` add index `procedimiento_fotos_ruta_difuminada_index`(`ruta_difuminada`);
alter table `audios_de_terreno` add index `audios_de_terreno_ruta_index`(`ruta`);
alter table `capturas_de_camara` add index `capturas_de_camara_ruta_index`(`ruta`);
alter table `incidentes` add index `incidentes_foto_cierre_path_index`(`foto_cierre_path`);
alter table `turno_vehiculos` add index `turno_vehiculos_foto_apertura_path_index`(`foto_apertura_path`);
alter table `turno_vehiculos` add index `turno_vehiculos_foto_cierre_path_index`(`foto_cierre_path`);
alter table `notifications` add index `notifications_type_created_at_index`(`type`, `created_at`);
alter table `notifications` add index `notifications_created_at_index`(`created_at`);
alter table `activity_log` add index `activity_log_created_at_index`(`created_at`);
```

Si el SQL que emite la migración difiere de estas líneas en algo más que espacios, manda el de la migración.
Al final, el `INSERT INTO migrations …` con el mismo texto de advertencia que el archivo del odómetro, con el nombre
`2026_11_27_163000_indices_de_rutas_avisos_y_bitacora`.

### `docs/DESPLIEGUE.md`

Una sección nueva `### Paso puntual: índices de rutas de archivo, avisos y bitácora`, inmediatamente ANTES de
`### Paso puntual: release R3`. Contenido (prosa breve, en el tono del resto del runbook):

- La migración `2026_11_27_163000_indices_de_rutas_avisos_y_bitacora` agrega diez índices secundarios (nombrar las
  siete tablas) y es aditiva; va con `APLICAR_MIGRACIONES=true` sólo en esa corrida («Migraciones: nunca solas»).
- Corre durante el despliegue, antes de recrear la app, con la versión anterior sirviendo: no bloquea lecturas ni
  escrituras, pero cada `ALTER` espera a las transacciones abiertas sobre su tabla. Tiempo esperado: segundos; la
  referencia medida (4 s por millón de filas en memoria, 3 a 5 veces más en disco) y las consultas de comprobación
  de antes y después están en `docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt`.
- Si se corta a medias, se relanza el despliegue: la migración crea sólo los índices que faltan.
- No hay rollback de esquema: se vuelve a la imagen anterior y los índices se quedan.

### `CHANGELOG.md`

Un ítem nuevo al final de la PRIMERA subsección `### Cambiado` de `## [Sin publicar]`, en lenguaje de quien opera:

> - **Las fotos, los audios y las capturas se encuentran por índice, y la limpieza de avisos y la bitácora también.**
>   Abrir un archivo privado, las purgas nocturnas (`rastro:purgar`, `avisos:purgar`), las alertas de la sala y el
>   filtro de fecha de la bitácora buscaban recorriendo la tabla entera; ahora usan un índice. Diez índices nuevos en
>   siete tablas, sin cambios de columnas ni de datos.
>   **Al desplegar:** la migración `2026_11_27_163000_indices_de_rutas_avisos_y_bitacora` necesita
>   `APLICAR_MIGRACIONES=true` en esa corrida; tarda segundos y no bloquea la operación
>   (`docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt`, `docs/DESPLIEGUE.md`).

Antes de escribir los nombres de los comandos de purga, confírmalos en la `$signature` de
`app/Console/Commands/PurgarRastroVehiculos.php` y `app/Console/Commands/PurgarAvisos.php` y usa los reales.

### Verificación

```bash
bash $S/verificar.sh seg-indices 2 "$PEST tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php"
bash $S/verificar.sh seg-indices 2 "grep -c 'add index' docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt && grep -n '2026_11_27_163000_indices_de_rutas_avisos_y_bitacora' docs/DESPLIEGUE.md CHANGELOG.md docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt"
```

Salida esperada: Pest sale 0; el `grep -c` da 10 o más y el segundo `grep` encuentra el nombre en los tres archivos.

### Criterios de aceptación

- Los tres archivos dicen lo de arriba, sin inventar cifras: las únicas medidas son las del plan.
- Commit: `git commit --only -- docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt docs/DESPLIEGUE.md CHANGELOG.md`
  con mensaje `docs: runbook y SQL de respaldo de los índices de rutas, avisos y bitácora`.

## Tarea 3: estilo, análisis estático y escáneres

Sin archivos nuevos. Si `pint` pide cambios en los dos PHP de la Tarea 1, se aplican (`./vendor/bin/pint <archivos>`
con el mismo comando docker), se vuelve a correr el test de la Tarea 1 con `verificar.sh seg-indices 3` y se commitea
con `git commit --only -- <esos archivos>` (`style: formato de pint`). El contenido de `INDICES_ESPERADOS`, los
nombres de los casos y las aserciones del test no cambian.

```bash
DOCKER_PHP='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-indices:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G'
bash $S/verificar.sh seg-indices 3 "$DOCKER_PHP ./vendor/bin/pint --test database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php"
bash $S/verificar.sh seg-indices 3 "$DOCKER_PHP ./vendor/bin/phpstan analyse --memory-limit=2G database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php"
bash $S/verificar.sh seg-indices final 'red-team-fuzzer .'
bash $S/verificar.sh seg-indices final 'universal-pattern-detector --with-semgrep .'
```

(`-u 1000:1000` es `id -u`:`id -g` de este equipo; si difiere, usa los reales.)

Salida esperada: los cuatro salen 0. Un hallazgo alto de un escáner sobre los archivos de este plan se corrige; uno
sobre archivos que este plan no toca se anota en `reporte.md` (en `.superpowers/minimax/seg-indices/`) sin tocar
esos archivos.

### Criterios de aceptación

- `pint --test` y PHPStan nivel 8 en verde sobre los archivos indicados.
- Los dos escáneres registrados con `verificar.sh … final`.
- `git status --short` sin cambios pendientes en archivos con seguimiento.

## Reglas para el constructor

- MEMORIA: Pest y PHPStan SÓLO con los comandos de este plan (bajo `flock …/seg-suite.lock`) y SÓLO los tests
  nombrados. Nunca la suite completa. `seg-test.sh` levanta un MariaDB y un Redis propios de este worktree: no se
  usa ninguna otra base.
- Toda verificación se registra con `bash $S/verificar.sh seg-indices <N|final> [--rojo] '<comando>'`, no con `tee`.
- No tocar `phpunit.xml`, `vendor/` (sin seguimiento, no se commitea), ni nada bajo `app/`.
- Sin `pkill -f`, sin `migrate:fresh` a mano, sin push, sin `gh`, sin `git stash`, sin cambiar de rama.
- Commits en español, formato Conventional Commits, sin atribución a IA ni `Co-Authored-By`, siempre con
  `git commit --only -- <rutas>`.
- No editar nada bajo `.superpowers/minimax/` salvo `verificacion.txt`, `bloqueo.md` y `reporte.md`.
- Si algo del plan es imposible, `bloqueo.md` con el motivo exacto; no improvisar.

## Fuera de alcance

- Cambiar consultas, controladores, comandos o recursos de `app/`. En particular, `ActivityResource` sigue ordenando
  por `id` y su comentario sobre la falta de índice queda como está: volver a ordenar por `created_at` es un cambio
  de comportamiento que merece su propio test y su propio plan.
- Índices sobre `privacidad_*.*_path` (tablas del paquete `laravel-muni-shared`, no son `foto_*_path`) y sobre
  `incidente_fotos` (ya los tiene).
- Tocar migraciones existentes, `phpunit.xml`, CI o configuración de despliegue.
- Aplicar nada contra producción, push, PR o merge.

PLAN_LISTO
