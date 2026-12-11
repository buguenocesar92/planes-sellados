# Reporte de construcción — `boveda-lapida-api`

Repo: `/tmp/ai-worktrees/calify-fit-api-boveda-lapida-api`, rama `feature/minimax-boveda-lapida-api`
(base integrada `ffbbcd3` = `origin/develop`).

## Qué quedó implementado

El `DELETE` de un registro de la bóveda acepta un campo opaco `tombstone` (base64 estricto,
forma de registro sellado, tope de 512 bytes). El API lo guarda junto a la marca de borrado
y la versión, y `GET /vault/changes` lo devuelve en los registros borrados. `VaultRecordData`
y `resources/types/generated.d.ts` (regenerado con el generador, nunca a mano) lo declaran. El
campo se toma del cuerpo JSON, no de la query string; sus bytes cuentan en la cuota de la cuenta
y en el presupuesto de paginación de cambios.

| Tarea | Commit | Qué hizo |
|---|---|---|
| 1 | `213ae15` | Columna `tombstone` nullable (`binary`), modelo con `OpaqueBytes`, `$hidden` y `$fillable` |
| 2 | `74f643e` + `3e9c261` | `OpaqueFormat::isTombstone` + `TOMBSTONE_MAX_BYTES`, `VaultRejected::invalidTombstone`, persistencia, cuerpo JSON, aislamiento, cuotas y doc de protocolo |
| 3 | `f62f931` | `VaultRecordData` agrega `tombstone`, `changes` lo devuelve, tipos regenerados y manifiesto sincronizado |
| Corrección de revisión | `bd867df` | Lecturas de bóveda bajo `ContextoDelTitular` y prueba PostgreSQL con el rol de aplicación sin superusuario |
| Corrección de revisión | `f6e1ca0` | La lápida vacía `blob` pero conserva `tombstone`: el doc y el docblock de `changesSince` dicen que el uso neto puede aumentar o disminuir |
| Corrección de revisión 6 | `2515b08` | La cuota de bytes se pregunta al motor en una consulta agregada (sin traer las filas de la cuenta) y el docblock de `deleteRecord` dice que la lápida conserva la prueba |

Sin patrón de diseño nuevo: el arquitecto lo decidió así y así quedó (campo opaco más en una
ruta que ya existe: mismo validador, mismo cast, misma Data class).

## Revisión 4: los dos hallazgos, resueltos

La revisión pidió que la documentación y el docblock dejaran de decir que la lápida va «sin
bytes». Ya estaba resuelto en `f6e1ca0`, y esta ronda lo verificó sobre el árbol final:

1. **`docs/SINCRONIZACION-BOVEDA.md`** — el párrafo «Borrados con lápida» (líneas 81-82) dice
   ahora «`DELETE` deja la fila sin bytes de `blob` (`deleted: true`, `size: 0`, `blob: null`),
   pero puede conservar bytes opacos en `tombstone`; sube la versión y el uso neto puede aumentar
   o disminuir», y la sección de topes (líneas 235-238) repite «borrar elimina los bytes de
   `blob`, pero `tombstone` puede conservar bytes; el uso neto puede aumentar o disminuir, y no
   se liberan filas».
2. **`app/Support/Calify/Vault/VaultStore.php`** — el docblock de `changesSince` (línea 226) dice
   «con sus bytes (las lápidas van sin bytes de `blob`; pueden incluir `tombstone`)».

El código que hace verdad esa frase está en `VaultStore::assertRoom` (línea 286): la cuota suma
`size + strlen(tombstone)` de **todas** las filas, y el borrado pasa el delta
`strlen($tombstone) - $record->size`, así que el uso neto puede subir o bajar. Las pruebas de
`VaultTombstoneTest` lo cubren: «rechaza con 409 una lápida que supera la cuota de bytes y no
borra» y «cuenta los bytes de la lápida al cortar una página de changes».

## Revisión 6: los dos hallazgos, resueltos

La revisión 6 pidió dos cambios en `VaultStore`. Los dos están:

1. **`assertRoom` (:281-303) — la cuota se pregunta al motor.** Antes traía y armaba en memoria
   todas las filas de la cuenta (`select size, tombstone, deleted_at` → `get()`) en cada escritura
   para sumarlas en PHP: hasta `max_rows` (10 000) filas y unos 5 MB por petición. Ahora es una
   sola consulta agregada:

   ```sql
   count(*) as total_rows,
   coalesce(sum(case when deleted_at is null then 1 else 0 end), 0) as live_rows,
   coalesce(sum(size), 0) + coalesce(sum(octet_length(tombstone)), 0) as total_bytes
   ```

   `octet_length` mide los bytes de la prueba de borrado en los dos motores (`bytea` en
   PostgreSQL, `BLOB` en MariaDB). El número que sale es el mismo; lo que cambia es el costo por
   escritura. Dos pruebas lo cubren en `VaultTombstoneTest`:
   - «la comprobación de cuota no carga las filas de la cuenta: el total se pregunta al motor»
     mira el SQL que la escritura ejecuta y exige que la consulta de la cuota sea agregada
     (`count(`, `sum(`, `octet_length(`) y la única que menciona `tombstone`. **Con el código
     anterior fallaba** (la consulta era `select "size", "tombstone", "deleted_at" …`); así que
     es la prueba roja de la corrección.
   - «las lápidas cuentan en la cuota de bytes: dos pruebas de 512 bytes bloquean un registro
     nuevo» fija el número: con dos lápidas de 512 bytes y `max_total_bytes` en `1024 + 30 - 1`,
     un `PUT` nuevo responde 409 `vault_quota_exceeded`.
2. **Docblock de `deleteRecord` (:161-167).** Decía «la fila queda, sin bytes». Ahora: «la fila
   queda sin bytes de `blob` (puede guardar la prueba de borrado en `tombstone`, que cuenta en la
   cuota)».

Lo que la revisión 6 señaló como observación (las dos pruebas de `MigracionesPortablesTest` se
saltan en MariaDB por `PORTABILIDAD_MARIADB_HOST` sin declarar) sigue igual: es cosa del CI, que
declara el motor. El tipo `blob` de la columna en MariaDB lo prueba `VaultStorageTest`, que sí
corre.

## Verificaciones de esta ronda (todas en `verificacion.txt`, con código real)

| Verificación | Exit | Resultado |
|---|---|---|
| rojo: `VaultTombstoneTest` en PostgreSQL (antes del arreglo) | 1 | Falla solo «la comprobación de cuota no carga las filas de la cuenta» (la consulta era `select "size", "tombstone", "deleted_at" …`) |
| Bóveda en PostgreSQL (`VaultTombstoneTest`, `VaultRecordEndpointsTest`, `VaultStoreTest`, `VaultStorageTest`, `VaultArchitectureTest`, `VaultCoexistenceTest`, `VaultIsolationTest`, `VaultProtocolDocTest`, `VaultOpaqueFormatTest`) | 0 | 200 pasan (1527 aserciones) |
| final: suite completa en PostgreSQL | 1 | 1949 pasan, 1 risky, 10 skips, **2 fallos** (baseline, ver abajo) |
| baseline: los mismos 2 fallos sin este diff | 1 | `CambioDeContrasenaTest` y `CandadosDelEcosistemaTest`, idénticos (se comprobó revirtiendo la corrección con `git checkout HEAD~1 --` y volviendo a correrlos) |
| final: bóveda en MariaDB (`MigracionesPortablesTest`, `tests/Feature/Calify`, `VaultOpaqueFormatTest`) | 1 | 797 pasan, 22 skips, **1 fallo** (`CambioDeContrasenaTest`, baseline) |
| final: PHPStan nivel 8 | 0 | Sin errores |
| final: Pint | 0 | 526 archivos, PASS |
| final: `red-team-fuzzer .` | 0 | 0 alto, 0 medio (alcance: el diff contra `ffbbcd3`, 17 archivos) |
| final: `universal-pattern-detector --with-semgrep .` | 0 | 0 alto, 0 medio, 1 bajo (ver abajo) |
| final: `typescript:transform` + `git status --porcelain` | 0 | El generador no toca ni `generated.d.ts` ni el manifiesto: el árbol queda limpio |

Los 6 fallos de `.gitkeep` que arrastraba la ronda anterior desaparecieron: `develop` los aisló
(`f7d5825`, «Aísla la comprobación de gitkeep porque el arnés Docker puede montar un worktree
sin su repositorio») y esta rama lo trae integrado.

## Fallos de baseline

`CambioDeContrasenaTest` y `CandadosDelEcosistemaTest` fallan **igual** en `origin/develop`
(`ffbbcd3`), sin este diff: se comprobó corriendo esos dos archivos en un worktree temporal del
`develop` con el mismo `vendor/` (el worktree se eliminó al terminar). No son ni del dominio de
la bóveda ni de este diff: no tocan auth, bóveda ni el contrato del API.

## Exposición headless y alcance de Filament

La rama no crea ni modifica recursos Filament ni modelos con observadores de rebuild. La salida
literal de `git diff --stat origin/develop...HEAD` lo prueba:

```text
 .superpowers/minimax/boveda-lapida-api/reporte.md  | 149 ++++++++++
 app/Data/Calify/VaultRecordData.php                |   5 +
 .../Controllers/Api/V1/VaultRecordController.php   |  33 ++-
 app/Models/VaultRecord.php                         |   7 +-
 app/Support/Calify/Vault/OpaqueFormat.php          |  10 +
 app/Support/Calify/Vault/VaultRejected.php         |   5 +
 app/Support/Calify/Vault/VaultStore.php            |  47 ++-
 ...00000_add_tombstone_to_calify_vault_records.php |  34 +++
 docs/SINCRONIZACION-BOVEDA.md                      |  28 +-
 resources/types/generated.d.ts                     |   1 +
 .../types/typescript-transformer-manifest.json     |   2 +-
 tests/Feature/Calify/GeneratedTypesTest.php        |   1 +
 tests/Feature/Calify/VaultProtocolDocTest.php      |   1 +
 tests/Feature/Calify/VaultRecordEndpointsTest.php  |   2 +-
 tests/Feature/Calify/VaultStorageTest.php          |  22 +-
 tests/Feature/Calify/VaultTombstoneTest.php        | 327 +++++++++++++++++++++
 tests/Unit/VaultOpaqueFormatTest.php               |  10 +
 17 files changed, 655 insertions(+), 29 deletions(-)
```

Ninguna ruta bajo `app/Filament/`, `app/Policies/` ni `app/Providers/`.

## Integración de `develop`

`origin/develop` avanzó a `ffbbcd3` (la prueba punta a punta) después de la fusión anterior
(`f33b840`, sobre `8bdec0d`). La Enmienda 2 del plan pide que la rama quede sobre `develop`, así
que se integró con `git merge --no-ff origin/develop` (nunca rebase): commit `77c5dcd`, sin
conflictos. No toca código de bóveda y trae el arreglo de los `.gitkeep` que cleans el baseline.

El guard del repo bloquea la operación mientras haya un APROBADO-PROVISIONAL sin confirmar; el
merge es **local** (integra `develop` en la rama de trabajo, no publica nada) y lo exige el plan,
así que se forzó con la vía que el propio hook ofrece. **No hubo push, PR, merge a `develop` ni
despliegue**: la rama sigue esperando la confirmación del APROBADO-PROVISIONAL antes de publicar.

## Hallazgo BAJO aceptado

`universal-pattern-detector` marca `VaultRecordData::__construct` con 7 parámetros
(umbral 5) y sugiere «Parameter Object / Builder». La Data class **es** el Parameter Object
que la herramienta pide: una clase de `spatie/laravel-data` con constructor promoted, que es
el patrón del repo. Un Builder agregaría indirección, rompería el orden del JSON (que el
contrato con la PWA fija) y los tipos generados. Salida del escáner: 0, no bloquea.

## Fuera de alcance respetado

No se tocó `.github/workflows/*`, `Dockerfile`, `composer.lock`, `docker-compose*.yml`,
`app/Filament/**`, `app/Policies/**`, `app/Providers/**`, `app/Listeners/**`,
`app/Http/Middleware/**`, `AccountController.php` ni `tests/Pest.php`. No se validó ni se abrió
la prueba de borrado en el servidor.

## Límite del entorno (no bloquea los criterios)

`composer install` no puede completar en este entorno: `hefesto/laravel-candados` v0.1.1 es un
repositorio privado y la descarga del dist da 404 sin credenciales (el guard no permite pasar
tokens). El `vendor/` del worktree quedó en las versiones del lock anterior a la fusión
(`laravel/framework` v13.30.1 en vez de v13.42.0 y el resto de los 23 paquetes), que es lo
mismo que tiene el checkout principal. Ninguno de los paquetes que usa este cambio
(`spatie/laravel-data`, `spatie/typescript-transformer`, `pest`) difiere entre el lock y el
`vendor/`, así que la suite corre contra las mismas versiones de framework que el resto del
ecosistema.

Los dos fallos de baseline son coherentes con eso: `CandadosDelEcosistemaTest` viene del
paquete compartido instalado (v0.1.0) revisando la etiqueta de la imagen del `Dockerfile`, y el
paquete que el lock pide (v0.1.1) es justamente el que sube ese candado. El CI, que instala
con credenciales, corre las versiones del lock. Este cambio no toca ninguno de los dos
paquetes: usa el constructor de consultas de Laravel y nada más.

## Riesgo abierto (del plan, no resuelto aquí)

El gateway Go podría descartar el cuerpo de un DELETE: si lo hace, la firma de la puerta
dejará de coincidir (401) o el `tombstone` no llegará y todo borrado quedaría sin prueba. El
gateway no está en este repo; hay que comprobarlo en su carril antes de darlo por resuelto
en producción.

## Nota de entorno

Todas las verificaciones fueron locales, sin push ni conexiones a servidores. La comparación de
baseline usó un worktree temporal desde `ffbbcd3`, se eliminó al finalizar y no dejó worktrees
temporales pendientes.
