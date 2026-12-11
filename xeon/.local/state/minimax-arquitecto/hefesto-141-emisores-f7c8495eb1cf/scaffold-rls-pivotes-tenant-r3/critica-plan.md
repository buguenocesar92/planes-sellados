No encontré nada que bloquee el plan. Lo contrasté con el código real en `3f36100f` y con `vendor/` en Laravel 13.46.

**Verificado:**
- **Bloques «Antes»:** cada uno aparece una sola vez y coincide con el código:
  - `AlcanceDeTenantEmitter.php:421-434`, `:407-409` y `:461-488`;
  - `PivoteDelMismoTenantTest.php:374-378` y `:471`;
  - `GitleaksIgnoraSoloElFixtureDeObsidianTest.php:5-9`, `:17` y `:21-22`;
  - `CredencialesModeloTest.php:163`.
- **Conteo de valores sintéticos:** `'clave-sintetica-123'` aparece 4 veces (154, 157, 158, 160) y `'otra-sintetica-456'` 2 veces (154, 159). Cuadra con el plan.
- **`forceDelete`:** en `Eloquent/Builder.php:1565-1568` es `$this->query->delete()`, sin `applyScopes`. Por eso agrupar sobre `getQuery()` también cubre ese camino.
- **Upsert con `$update === []`:**
  - `Eloquent/Builder.php:1338-1344` pasa `$update` a `addUpdatedAtToUpsertColumns`.
  - Como el pivote declara `$timestamps = false` (`AlcanceDeTenantEmitter.php:249`), la lista llega vacía a `Query/Builder.php:4487`, que la convierte en un `insert`.
  - La comprobación del tenant (`exigirFilasDelTenantActual`) corre antes y cubre el insert.
- **Los tests discriminan.** El test de la Tarea 1 falla con el código actual, porque el primer `update` reapunta la fila de t-a. Con la corrección:
  - `update` solo toca la fila de t-b;
  - en `updateOrInsert`, la comprobación de existencia no encuentra fila y el insert lanza «crear»;
  - `delete` y `forceDelete` dejan intacta la fila de t-a.
- **El test (c) de la Tarea 2 discrimina.** Con el código actual, `['articulo_id']` pasa la guarda. Los tests existentes siguen lanzando el mismo mensaje con la nueva guarda: el upsert sin `$update` (línea 341), el que recibe un mapa (líneas 364 y 505) y el que recibe `[]` con fila ajena (cambio b).
- **Gitleaks:** `strix-guard secreto` (`strix-guard:1149-1237`) hace `cd "$repo"` y corre `gitleaks detect` con `--log-opts`. No le pasa `--source` ni una ruta de ignore, así que gitleaks lee el `.gitleaksignore` de la raíz del repo. La huella `commit:archivo:regla:línea` solo cubre ese commit. Las dos fugas están en la misma línea y regla, así que una sola entrada basta. El rojo/verde con `gitleaks dir` comprueba el arreglo del archivo sin depender del ignore.
- **Fixtures dorados:** no hay ningún `*Pivote*` en `tests/Generador/fixtures`.
- **Controles finales:** el orden con `LC_ALL=C sort` coincide con las cinco rutas, y los controles con `!` capturan la salida antes de negarla.

**Observaciones menores (no bloquean):**
1. **Tarea 3, primer rojo:** corre `vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` sin el prefijo `env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` que llevan el verde y la línea base. Hoy igual fallaría por la aserción, porque `phpunit.xml` fuerza `DB_DATABASE=sistema_test` y el test no toca la base. Por consistencia conviene que sea `'~/bin/carga-segura r3-t3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'`.
2. **Cabecera de `.gitleaksignore`:** las líneas 3 y 8 siguen diciendo «Las tres líneas de abajo» y «Revisado el 1-dic». El bloque nuevo trae su propio comentario, así que solo queda algo impreciso.
3. **Tests que faltan, y está aceptado:** `touch`, `increment*` y `updateFrom` agrupados no tienen test propio. La ronda 1 justifica por qué en SQLite no se pueden probar sin romper una FK. Comparten `soloDelTenantActual()`, que sí queda cubierto.

CRITICA: SIN_OBJECIONES
