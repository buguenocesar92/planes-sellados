# Reporte del constructor: fix-migraciones-portables-mariadb

Rama `fix/migraciones-portables-mariadb`. Tres commits locales, sin push. Árbol limpio.

| Tarea | Commit | Archivos |
|---|---|---|
| 1 | `bef9385` | `tests/Feature/MigracionesPortablesTest.php` |
| 2 | `ff7e9b7` | `.github/workflows/ci.yml`, `tools/aplicar-motor-db.php`, `tests/Generador/MotorPostgresTest.php`, `tests/Feature/MigracionesPortablesTest.php` (docblock) |
| 3 | `8ea573f` | `CHANGELOG.md` |

## Verificaciones (todas repetidas en serie sobre `8ea573f`; salida real en `verificacion.txt`)

| Qué | Resultado |
|---|---|
| T1 rojo | `2 failed, 3 warnings (12 assertions)`, `rc=1`: el test nuevo y el viejo, como preveía el plan |
| T1 verde | `5 warnings (12 assertions)`, `rc=0 aserciones=12` |
| T1 Pint | `PASS 1 file` |
| T2 rojo | ver «Desviaciones» |
| T2 candados + política de workflows | `58 warnings, 1 risky (611 assertions)`, `Política de workflows OK` |
| T2 simulación del paso del CI | imprime `1`, salida 0 |
| T2 test de la Tarea 1 otra vez | `rc=0 aserciones=12` |
| T2 Pint | `PASS 3 files` |
| T2 PHPStan (`tools/aplicar-motor-db.php`) | `[OK] No errors` |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO (5 archivos) |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 2 BAJO |
| Suite Feature con MariaDB encendida | `830 warnings, 1 risky (3331 assertions)`, salida 0 |
| Contenedor `fix-maria-portables` | bajado; `grep -c fix-maria` → `0` |

## Desviaciones del plan

1. **`composer.lock` no coincide con el de `hefesto-import`.** El plan decía detenerse si no coincidía, pero esa
   condición gobernaba el atajo de copiar `vendor/`. El worktree ya traía `vendor/` instalado y lo comparé contra su
   propio `composer.lock`: 205 paquetes, ninguna versión distinta. No copié nada y seguí.
2. **La rama no parte de `83a43b8` sino de `5549530`** (`origin/develop` hoy, merge del PR #142). `83a43b8` es
   ancestro. Entre ambos solo cambió `composer.lock` de los archivos del carril; las anclas y líneas del plan calzaron.
3. **El rojo de la Tarea 2 salió en dos pasos, no en uno.** El plan esperaba los dos tests de `MotorPostgresTest`
   en rojo antes de tocar código. Solo falló el (b) (`PORTABILIDAD_MARIADB_HOST` ausente). El (a) pasa sobre el árbol
   sin cambios porque describe cómo queda hoy un proyecto `--db=postgres`: es candado de regresión. Lo registré rojo
   con `ci.yml` ya editado y la herramienta sin ajustar: `ParseException` por las claves `PORTABILIDAD_MARIADB_*`
   duplicadas, que es justo el daño que el plan anticipaba. Hay dos bloques `rojo=1` en la tarea 2 (exit 1 y 2).
4. **Cifras del cierre.** `MotorPostgresTest` y vecinos dan 611 aserciones y la suite Feature 830 warnings / 3331
   aserciones, contra los 828 / 3325 «vistos» del plan. La diferencia son los tests nuevos y la base más reciente.

## Para César

- `universal-pattern-detector` solo analizó `tools/aplicar-motor-db.php` (excluye `tests/` y no lee YAML): su «sin
  hallazgos altos» no cubre el test ni `ci.yml`. Los 2 BAJO son «lista larga de parámetros» en `reemplazarAnclado`
  (`:140` y `:269`), el estilo que ya tenía la herramienta; no los toqué.
- Sigue pendiente lo que el plan dejó fuera de alcance: el cruce de tablas propias del test solo reconoce
  `Schema::create('literal'`, así que las tablas de `create_permission_tables` y `activity_log` no entran al candado.
- El paso nuevo del CI no corrió en GitHub ni en el Xeon: lo probé leyendo el `run` desde `ci.yml` y ejecutándolo
  contra el contenedor local, con el puerto y la contraseña de root cambiados por `sed`.
