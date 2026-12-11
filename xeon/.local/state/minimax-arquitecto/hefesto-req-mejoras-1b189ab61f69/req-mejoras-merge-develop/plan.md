# Plan: req-mejoras al día con develop (vía feature/req-datapy)

Objetivo: integrar `feature/req-datapy` (que ya trae `origin/develop` 94ed15a7 y `feature/req-nucleo`) en `feature/req-mejoras`, resolviendo el único conflicto, sin cambiar comportamiento.

## Diagnóstico

- `git merge-tree --write-tree HEAD feature/req-datapy` en `feature/req-mejoras` da un solo conflicto de contenido: `tests/Feature/MigracionesPortablesTest.php`. `.github/workflows/ci.yml` y `tests/Generador/CiDelNucleoTest.php` se fusionan solos.
- Los dos lados arreglaron el mismo defecto por separado: `tablasDe()` (línea ~69-75 en ambos) listaba con `getTableListing()` sin esquema y en MariaDB veía tablas de otras bases.
  - Lado req-mejoras: agrega `use Illuminate\Database\QueryException;`, cambia `tablasDe()` a `getTableListing($esquema->getCurrentSchemaListing(), false)` y agrega al final el test de aceptación de su tarea 3: `it('tablasDe solo ve las tablas de la base de la conexión, no las de otra base o esquema del mismo servidor', …)`.
  - Lado develop/req-datapy: amplía el docblock de cabecera (líneas 18-24), hace `tablasDe()` más estricta (lanza `RuntimeException` si `getCurrentSchemaListing()` es null o vacío) y agrega tras el primer `it(...)` el test `it('tablasDe cuenta sólo la base de la conexión, no las otras que el usuario también ve', …)`.
- Resolución: tomar el lado de develop entero (docblock, `tablasDe()` estricta y su test) y sumar del lado req-mejoras SOLO el `use Illuminate\Database\QueryException;` y su test de aceptación al final del archivo, sin editarlo. Así ningún test se pierde y `tablasDe()` queda en la versión más estricta.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón: es una resolución de conflicto de merge en un archivo de tests, sin código de producción.

## Tarea 1: merge y resolución del conflicto

Pasos, en `/home/cesar/ai-worktrees/hefesto-req-mejoras` (rama `feature/req-mejoras`):

1. `git merge --no-ff --no-commit feature/req-datapy` (sale con conflicto; es lo esperado).
2. En `tests/Feature/MigracionesPortablesTest.php`: `git checkout --theirs -- tests/Feature/MigracionesPortablesTest.php`; luego agregar `use Illuminate\Database\QueryException;` en orden alfabético con los demás `use`, y pegar al final del archivo, literal, el bloque que req-mejoras tenía desde el comentario `// --- Test de aceptación del carril req-mejoras (tarea 3).` hasta el final (obtenerlo con `git show feature/req-mejoras:tests/Feature/MigracionesPortablesTest.php`). No editar ningún test.
3. `git add tests/Feature/MigracionesPortablesTest.php` y `git commit --no-edit -m "merge: integra feature/req-datapy en req-mejoras (al día con develop; tablasDe estricta de develop + test de aceptación de req-mejoras)"`. Sin Co-Authored-By ni atribución a IA.

Tests de aceptación (ya existen; no se escriben nuevos):
- `tablasDe cuenta sólo la base de la conexión, no las otras que el usuario también ve` (de develop).
- `tablasDe solo ve las tablas de la base de la conexión, no las de otra base o esquema del mismo servidor` (de req-mejoras).
- Sin hosts `PORTABILIDAD_*` locales se saltan con su mensaje; deben aparecer como skipped, nunca como failed.

Verificación (cada una con `bash $S/verificar.sh req-mejoras-merge-develop 1 '<comando>'`):
- `grep -c "tablasDe cuenta sólo la base de la conexión\|tablasDe solo ve las tablas de la base de la conexión" tests/Feature/MigracionesPortablesTest.php` debe dar 2.
- `git diff --name-only --diff-filter=U` vacío y `! grep -n '^<<<<<<<\|^>>>>>>>' tests/Feature/MigracionesPortablesTest.php`.
- `./vendor/bin/pest tests/Feature/MigracionesPortablesTest.php tests/Generador`
- `./vendor/bin/pint --test tests/Feature/MigracionesPortablesTest.php`
- `./vendor/bin/phpstan analyse --memory-limit=2G`

Verificación final (`bash $S/verificar.sh req-mejoras-merge-develop final '<comando>'`): `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Tocar cualquier otro archivo, la skill o sus scripts, `.env` o `.githooks`.
- Push (la CI personal está pausada por César).
- Correr la suite completa.
- Exportar o subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.

PLAN_LISTO
