## Diagnóstico

- G5 está implementado en `HEAD=b286995c97803da6b8ff7fa2d99b6d5415171e96` y el árbol versionado está limpio.
- La selección por motor conserva el orden y usa las implementaciones MariaDB para copia y corte (`generador/Consola/ComandoGraduar.php:86-98`).
- El origen PostgreSQL remoto exige `sslmode=verify-full` y `sslrootcert`; `redactada()` excluye usuario y clave (`generador/Graduar/Datos/UrlPostgres.php:115-152`).
- La correspondencia `pg_dump -Fc`↔`postgres` y `mariadb-dump`↔`mariadb` se valida en `generador/Graduar/ValidadorDeGraduacion.php:221-240`; el cifrado vuelve a comprobarla en `generador/Graduar/Corte/PasoCifradoAge.php:79-87`.
- El corte MariaDB rechaza una huella que no sea SHA-256 válida (`generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:98-104`) y elimina un `volcado.dump` preexistente ante cualquier rechazo (`generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:263-279`).
- La compuerta reserva una tercera base para portabilidad (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:143-157`), exige JUnit real (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:279-298`) y registra `portabilidad-mariadb` (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:560-563`).
- Los siete defectos de `revision-2.md` están corregidos y fueron aprobados en `revision-4.md`. Los candados están en:
  - Borrado temprano y enlace duro: `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:145-171`.
  - Conexión realmente terminada: `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:372-414`.
  - Huella fallida: `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:465-480`.
  - Copia y seudónimos efectivos: `tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php:89-123`.
  - Estado separado por motor: `tests/Generador/Graduar/PasosPorMotorTest.php:70-92`.
  - Limpieza de compuerta: `tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php:1261-1407`.
- El pendiente es exclusivamente `[REPETIDO]` de `revision-7.md:1`: el ancla válida termina en `.superpowers/minimax/graduar-g5/verificacion.txt:16116`. La primera precondición nueva quedó roja en `:16117-16118`.
- Después se repitió la precondición en verde y los otros once bloques también terminaron en verde hasta `:19244`, pero eso no satisface “una sola vez y únicamente cierres verdes” porque la marca `exit=1` sigue en el mismo tramo.
- `verificar.sh` escribe el inicio antes de ejecutar el comando y registra su código real al final (`/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:75-94`). Por eso la precondición debe ejecutarse primero fuera del registrador y solo registrarse después de comprobar que pasará.
- `pest-mariadb.sh` exige JUnit no vacío y falla ante skips, warnings, casos incompletos o riesgos (`.superpowers/minimax/graduar-g5/pest-mariadb.sh:29-38`).
- La limpieza verde ya dejó ausentes los tres contenedores y los artefactos efímeros. No se inspeccionó el contenido de ningún archivo sensible.
- El `plan.md` actual contiene dos copias concatenadas del plan: la segunda comienza inmediatamente después de `PLAN_LISTO` (`plan.md:338-339`). Esta reescritura entrega una sola copia.

## Patrones de diseño (Refactoring Guru)

**No** — el único trabajo pendiente es restaurar y registrar evidencia de verificación; no se modifica diseño ni comportamiento de dominio.

## Cambios al plan

No cambia ningún criterio de aceptación.

Las tareas 1–7 permanecen cumplidas. La Tarea 8 cambia únicamente de procedimiento:

1. La precondición se comprueba fuera de `verificar.sh`.
2. Solo si pasa se restaura exactamente `verificacion.txt` hasta la línea 16116.
3. Los doce bloques se ejecutan bajo `set -e`, por lo que el primero que falle detiene la secuencia.
4. Un fallo obliga a limpiar y volver a restaurar desde el ancla antes de otro intento; nunca se continúa después de una marca roja.
5. El plan se entrega una sola vez, sin la duplicación actual.

## Tarea 1: Equivalencias, conversión y suma de control — CUMPLIDA

**Archivos exactos ya creados:**

- `generador/Graduar/Datos/MariaDb/Clase.php`
- `generador/Graduar/Datos/MariaDb/Equivalencias.php`
- `generador/Graduar/Datos/MariaDb/SumaDeControl.php`
- `generador/Graduar/Datos/MariaDb/Valor.php`
- `generador/Graduar/Datos/MariaDb/equivalencias-pg-mariadb.json`
- `tests/Generador/Graduar/Datos/MariaDb/EquivalenciasTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/SumaDeControlTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/ValorTest.php`

**Qué cambiar:** nada. Conservar `Clase`, `Equivalencias::cargar/clase/alternativa`, `Valor::paraMariaDb/canonico` y `SumaDeControl::codificar/sumar/hex`.

**Test TDD completo:** ya materializado íntegramente en los tres archivos de test anteriores (`1-75`, `1-64` y `1-103`, respectivamente). No reescribir ni reducir datasets.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/Datos/MariaDb/EquivalenciasTest.php \
  tests/Generador/Graduar/Datos/MariaDb/ValorTest.php \
  tests/Generador/Graduar/Datos/MariaDb/SumaDeControlTest.php
```

Salida esperada: código `0`; todos los casos pasan, sin skips ni warnings.

**Criterios de aceptación:** `ba31f19b` pertenece a `HEAD`; los archivos quedan sin diff; la verificación pasa.

## Tarea 2: URL, conexión y esquema MariaDB — CUMPLIDA

**Archivos exactos ya creados/modificados:**

- `generador/Graduar/Datos/MariaDb/UrlMariaDb.php`
- `generador/Graduar/Datos/MariaDb/ConexionMariaDb.php`
- `generador/Graduar/Datos/MariaDb/EsquemaMariaDb.php`
- `generador/Graduar/Datos/UrlPostgres.php`
- `generador/Graduar/Datos/EsquemaPostgres.php`
- `tests/Generador/Graduar/Datos/MariaDb/UrlMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/ConexionYEsquemaMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/Soporte/MariaDbDePrueba.php`
- `tests/Generador/Graduar/Datos/UrlPostgresTest.php`
- `tests/Generador/Graduar/Datos/ConexionPostgresTest.php`
- `tests/Generador/fixtures/graduar-mariadb/datos-pg.sql`
- `tests/Generador/fixtures/graduar-mariadb/esquema-mariadb.sql`
- `tests/Generador/fixtures/graduar-mariadb/esquema-pg.sql`

**Qué cambiar:** nada. Conservar redacción sin credenciales, TLS remoto obligatorio, conexión estricta, índices únicos y el orden exacto de las 18 columnas.

**Test TDD completo:** ya materializado en los archivos anteriores. La aserción exacta del orden está en `ConexionYEsquemaMariaDbTest.php:97-110`; no sustituirla por conteo o aserciones parciales.

**Verificación exacta:**

```bash
~/bin/carga-segura graduar-g5 -- bash \
  .superpowers/minimax/graduar-g5/pest-mariadb.sh \
  tests/Generador/Graduar/Datos
```

Salida esperada: código `0`; última línea `SIN-SKIPS: ok (N casos, ninguno omitido)`.

**Criterios de aceptación:** `a3ca8f2e` pertenece a `HEAD`; cero skips y ningún diff.

## Tarea 3: Copia Postgres→MariaDB verificada — CUMPLIDA

**Archivos exactos ya creados:**

- `generador/Graduar/Datos/MariaDb/CopiadorAMariaDb.php`
- `generador/Graduar/Datos/MariaDb/MotivoDePdo.php`
- `generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDb.php`
- `tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/SinFugasEnMariaDbTest.php`

**Qué cambiar:** nada. Conservar copia por lotes, anonimización, FK, unicidad, conteos y sumas de control.

**Test TDD completo:** ya materializado en `PasoCopiaVerificacionMariaDbTest.php:1-431` y `SinFugasEnMariaDbTest.php:1-27`. No reducir las aserciones de filas, seudónimos ni ausencia de datos personales.

**Verificación exacta:**

```bash
~/bin/carga-segura graduar-g5 -- bash \
  .superpowers/minimax/graduar-g5/pest-mariadb.sh \
  tests/Generador/Graduar/Datos
```

Salida esperada: código `0`; última línea `SIN-SKIPS: ok (N casos, ninguno omitido)`.

**Criterios de aceptación:** `6fe746ce` pertenece a `HEAD`; el destino contiene filas y seudónimos efectivos; cero skips.

## Tarea 4: Volcado de corte y base efímera — CUMPLIDA

**Archivos exactos ya creados/modificados:**

- `generador/Graduar/Datos/MariaDb/ContenedorDePaso.php`
- `generador/Graduar/Datos/MariaDb/EntornoDeLista.php`
- `generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php`
- `generador/Graduar/Datos/MariaDb/VolcadorMariaDbDump.php`
- `tests/Generador/Graduar/ContenedorDePasoRealTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/Soporte/HashDeVolcadoFalso.php`
- `tests/Generador/fixtures/graduar-mariadb/docker-falso`
- `tests/Generador/fixtures/graduar-mariadb/mariadb-dump-falso`

**Qué cambiar:** nada. Conservar lista blanca de entorno, contenedor `tmpfs`, vaciado posterior, borrado ante cualquier rechazo y regex SHA-256 `^[0-9a-f]{64}$`.

**Test TDD completo:** ya materializado en los cuatro tests, incluido `PasoVolcadoCorteMariaDbTest.php:1-511`. No añadir dobles alternativos.

**Verificación exacta:**

```bash
~/bin/carga-segura graduar-g5 -- bash -c \
'bash .superpowers/minimax/graduar-g5/pest-mariadb.sh --solo-levantar &&
 GRADUAR_TEST_CONTENEDOR=graduar-g5-mariadb \
 php -d memory_limit=2G vendor/bin/pest \
 tests/Generador/Graduar/ContenedorDePasoRealTest.php \
 --fail-on-skipped --fail-on-warning'
```

Salida esperada: código `0`, `4 passed`, sin skip ni warning.

**Criterios de aceptación:** `46921bcb` y `7c702e6d` pertenecen a `HEAD`; ambos falsos conservan modo Git `100755`.

## Tarea 5: Contrato formato↔motor y cifrado — CUMPLIDA

**Archivos exactos ya modificados:**

- `generador/Graduar/Corte/PasoCifradoAge.php`
- `generador/Graduar/ValidadorDeGraduacion.php`
- `schemas/graduacion/v1.schema.json`
- `schemas/test/graduacion.test.mjs`
- `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php`
- `tests/Generador/Graduar/GraduacionJsonTest.php`

**Qué cambiar:** nada. Mantener `pg_dump -Fc` únicamente para `postgres` y `mariadb-dump` únicamente para `mariadb`.

**Test TDD completo:** ya materializado en `PasoCifradoAgeTest.php:1-470`, `GraduacionJsonTest.php:1-479` y `graduacion.test.mjs:1-239`.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php \
  tests/Generador/Graduar/GraduacionJsonTest.php &&
npm --prefix schemas test
```

Salida esperada: código `0`; Pest verde; TAP con `fail 0`.

**Criterios de aceptación:** `576ac269` pertenece a `HEAD`; esquema JSON y validación PHP coinciden.

## Tarea 6: Compuerta MariaDB y portabilidad — CUMPLIDA

**Archivos exactos ya creados/modificados:**

- `generador/Graduar/Compuerta/CorridaDeCompuerta.php`
- `generador/Graduar/Compuerta/PasoCompuerta.php`
- `generador/Graduar/Compuerta/UrlLocal.php`
- `tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php`
- `tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php`
- `tests/Generador/Graduar/Compuerta/UrlLocalTest.php`

**Qué cambiar:** nada. Conservar tres bases distintas, las cinco variables `PORTABILIDAD_MARIADB_*`, JUnit obligatorio y limpieza en todos los rechazos posteriores a `git add`.

**Test TDD completo:** ya materializado en los tres tests. No reducir las cinco aserciones de `PasoCompuertaTest.php:1207-1212` ni las llamadas a `cTerminaLimpio()` de `:1317-1401`.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/Compuerta/UrlLocalTest.php \
  tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php \
  tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php
```

Salida esperada: código `0`; todos los casos pasan.

**Criterios de aceptación:** `a1d8bce4` pertenece a `HEAD`; no quedan `arbol`, `home` ni `portabilidad.xml` tras rechazos.

## Tarea 7: Selección de pasos por motor y guardas G2 — CUMPLIDA

**Archivos exactos ya modificados:**

- `generador/Consola/ComandoGraduar.php`
- `generador/Graduar/Datos/PasoCopiaVerificacion.php`
- `generador/Graduar/Datos/PasoVolcadoCorte.php`
- `tests/Generador/Graduar/PasosPorMotorTest.php`

**Qué cambiar:** nada. Conservar:

```php
public static function pasosPorOmision(
    string $modo = 'verificacion',
    string $motor = 'postgres',
): array
```

El orden común y el estado de cada motor deben seguir separados.

**Test TDD completo:** ya materializado en `tests/Generador/Graduar/PasosPorMotorTest.php:1-126`.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/PasosPorMotorTest.php
```

Salida esperada: código `0`, `6 passed`.

**Criterios de aceptación:** `5bc8a456` y `b286995c` pertenecen a `HEAD`; la corrida PostgreSQL llega a `no se pudo conectar a...`, no al motivo de URL MariaDB.

## Tarea 8: Restaurar y registrar una única verificación final verde

**Archivos exactos:**

- Modificar únicamente `.superpowers/minimax/graduar-g5/verificacion.txt`: truncar después de su línea 16116 y anexar automáticamente la nueva evidencia.
- Crear temporalmente, únicamente mediante `pest-mariadb.sh`, `.superpowers/minimax/graduar-g5/junit.xml` y el archivo identificado por `$clave`; ambos deben eliminarse al final.
- No modificar código, tests, schemas, dependencias, plan, revisión ni `reporte.md`.

**Qué cambiar, paso a paso:**

1. Ejecutar desde `/home/cesar/ai-worktrees/hefesto-graduar-g5`.
2. No abrir, imprimir, copiar, buscar ni inspeccionar el contenido del archivo de `$clave`, `.env`, llaves, certificados o credenciales.
3. Ejecutar primero esta precomprobación fuera de `verificar.sh`. Si cualquier `test` falla, detenerse sin truncar ni ejecutar tests:

```bash
cd /home/cesar/ai-worktrees/hefesto-graduar-g5
evidencia='.superpowers/minimax/graduar-g5/verificacion.txt'

test "$(git rev-parse HEAD)" = 'b286995c97803da6b8ff7fa2d99b6d5415171e96'
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test "$(sed -n '16116p' "$evidencia")" = \
  '### VERIFICAR fin tarea=8 rojo=0 exit=0'
```

4. Solo después de que esos tres comandos devuelvan `0`, restaurar el archivo exactamente al ancla exigida:

```bash
sed -i '16117,$d' "$evidencia"
test "$(wc -l < "$evidencia")" -eq 16116
test "$(tail -n 1 "$evidencia")" = \
  '### VERIFICAR fin tarea=8 rojo=0 exit=0'
```

5. Ejecutar el bloque completo siguiente en una misma shell. `set -euo pipefail` es obligatorio: no eliminarlo, no usar `|| true` alrededor de `verificar.sh` y no continuar manualmente si un bloque termina distinto de cero.
6. Cada invocación debe usar `tarea=final`; no usar `tarea=8` ni `--rojo`.
7. No escribir manualmente marcas `### VERIFICAR`; solamente `verificar.sh` puede producirlas.

**Test completo de cierre:**

```bash
set -euo pipefail

verificar='/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh'

bash "$verificar" graduar-g5 final \
'test "$(git rev-parse HEAD)" = "b286995c97803da6b8ff7fa2d99b6d5415171e96" &&
 test -z "$(git status --short)"'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- php -d memory_limit=2G vendor/bin/pest tests/Generador'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress'

bash "$verificar" graduar-g5 final \
'vendor/bin/pint --format agent && git diff --exit-code -- .'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- bash -c "bash .superpowers/minimax/graduar-g5/pest-mariadb.sh --solo-levantar && GRADUAR_TEST_CONTENEDOR=graduar-g5-mariadb php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/ContenedorDePasoRealTest.php --fail-on-skipped --fail-on-warning"'

bash "$verificar" graduar-g5 final \
'ls -d generador/Graduar/Datos/MariaDb tests/Generador/Graduar/Datos/MariaDb tests/Generador/fixtures/graduar-mariadb tests/Generador/Graduar/PasosPorMotorTest.php tests/Generador/Graduar/ContenedorDePasoRealTest.php tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php >/dev/null &&
 ! grep -RIlE "[a-z]+:/+[A-Za-z0-9_.%-]+:[A-Za-z0-9_.%*-]+@" generador/Graduar/Datos/MariaDb tests/Generador/Graduar/Datos/MariaDb tests/Generador/fixtures/graduar-mariadb tests/Generador/Graduar/PasosPorMotorTest.php tests/Generador/Graduar/ContenedorDePasoRealTest.php tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php'

bash "$verificar" graduar-g5 final \
'test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test'

bash "$verificar" graduar-g5 final \
'red-team-fuzzer .'

bash "$verificar" graduar-g5 final \
'universal-pattern-detector --with-semgrep .'

bash "$verificar" graduar-g5 final \
'test "$(git ls-files -s tests/Generador/fixtures/graduar-mariadb/docker-falso | awk "{print \$1}")" = 100755 &&
 test "$(git ls-files -s tests/Generador/fixtures/graduar-mariadb/mariadb-dump-falso | awk "{print \$1}")" = 100755'

bash "$verificar" graduar-g5 final \
'docker version >/dev/null &&
 docker rm -f graduar-g5-pg graduar-g5-mariadb graduar-g5-mariadb-binlog >/dev/null 2>&1 || true
 rm -f .superpowers/minimax/graduar-g5/.clave .superpowers/minimax/graduar-g5/junit.xml
 for nombre in graduar-g5-pg graduar-g5-mariadb graduar-g5-mariadb-binlog; do
   ! docker inspect --type container "$nombre" >/dev/null 2>&1 || exit 1
 done
 test ! -e .superpowers/minimax/graduar-g5/.clave
 test ! -e .superpowers/minimax/graduar-g5/junit.xml
 ! find . -path ./vendor -prune -o -path ./schemas/node_modules -prune -o \( -name volcado.dump -o -name portabilidad.xml -o -name junit.xml -o -name .clave \) -print -quit | grep -q .
 test "$(git rev-parse HEAD)" = "b286995c97803da6b8ff7fa2d99b6d5415171e96"
 test -z "$(git status --short)"'
```

**Salida esperada por bloque:**

1. Precondición registrada: sin salida; `exit=0`.
2. Suite `tests/Generador`: resumen Pest sin fallos; `exit=0`.
3. PHPStan: `[OK] No errors`; `exit=0`.
4. Pint: resultado `passed`, sin diff; `exit=0`.
5. MariaDB: `SIN-SKIPS: ok (N casos, ninguno omitido)`; `exit=0`.
6. Contenedor real: `4 passed`, sin skip ni warning; `exit=0`.
7. Escaneo de URLs: sin salida; `exit=0`. `grep -l` no imprime contenidos.
8. Schemas: TAP con `fail 0`; `exit=0`.
9. `red-team-fuzzer`: `Hallazgos: 0 ALTO`; `exit=0`.
10. `universal-pattern-detector`: `Hallazgos: 0 ALTO`; hallazgos bajos no bloquean; `exit=0`.
11. Modos Git: sin salida; `exit=0`.
12. Limpieza: sin salida; `exit=0`.

**Auditoría final, fuera de `verificar.sh`:**

```bash
evidencia='.superpowers/minimax/graduar-g5/verificacion.txt'

test "$(awk 'NR > 16116 && /^### VERIFICAR inicio tarea=final rojo=0 / { n++ } END { print n + 0 }' "$evidencia")" -eq 12
test "$(awk 'NR > 16116 && /^### VERIFICAR fin tarea=final rojo=0 exit=0$/ { n++ } END { print n + 0 }' "$evidencia")" -eq 12
awk 'NR > 16116 && /^### VERIFICAR fin/ && $0 !~ /exit=0$/ { exit 1 }' "$evidencia"
test "$(git rev-parse HEAD)" = 'b286995c97803da6b8ff7fa2d99b6d5415171e96'
test -z "$(git status --porcelain=v1 --untracked-files=all)"
```

Salida esperada: ninguna; código `0`.

**Si un bloque falla:**

- Detenerse inmediatamente.
- No ejecutar bloques posteriores ni modificar producción, tests o schemas.
- Eliminar únicamente los tres contenedores nombrados y los dos artefactos efímeros, sin leerlos:

```bash
docker rm -f \
  graduar-g5-pg \
  graduar-g5-mariadb \
  graduar-g5-mariadb-binlog >/dev/null 2>&1 || true

rm -f \
  .superpowers/minimax/graduar-g5/.clave \
  .superpowers/minimax/graduar-g5/junit.xml
```

- Reportar el bloque fallido.
- Para un nuevo intento, volver al paso 3: precomprobar, truncar nuevamente desde la línea 16117 y ejecutar los doce bloques desde el primero. No anexar una segunda secuencia detrás de evidencia roja.

**Criterios de aceptación verificables:**

- Después de la línea 16116 hay exactamente doce inicios y doce cierres.
- Todos los cierres posteriores al ancla son exactamente `### VERIFICAR fin tarea=final rojo=0 exit=0`.
- No queda ninguna marca roja ni secuencia duplicada después de la línea 16116.
- La corrida MariaDB contiene `SIN-SKIPS: ok (` y `ninguno omitido)`.
- `HEAD` continúa en `b286995c97803da6b8ff7fa2d99b6d5415171e96`.
- `git status --short` queda vacío.
- Ambos falsos conservan modo Git `100755`.
- Ninguno de los tres contenedores puede inspeccionarse al terminar.
- No quedan `volcado.dump`, `portabilidad.xml`, `junit.xml` ni `.clave` fuera de los directorios excluidos.
- No se lee ni imprime ningún valor secreto.
- No se crea commit ni se hace push.
- El diff versionado es `0`; la única evidencia persistente es el archivo ignorado `verificacion.txt`.

## Fuera de alcance

- Modificar producción, tests, fixtures, schemas o dependencias.
- Cambiar criterios de aceptación para acomodar una verificación roja.
- Corregir los hallazgos bajos de los escáneres.
- Actualizar `.superpowers/minimax/graduar-g5/reporte.md`.
- Reimplementar las tareas 1–7 ya aprobadas.
- Reconversión del MVP, traducción DDL, restauración en infraestructura o cambios de CI.
- Leer archivos `.env`, credenciales, llaves, certificados, archivos cifrados o el contenido del archivo de `$clave`.
- Crear commits, hacer rebase, merge o push.

PLAN_LISTO
## Diagnóstico

- G5 está implementado en `HEAD=b286995c97803da6b8ff7fa2d99b6d5415171e96` y el árbol versionado está limpio.
- La selección por motor conserva el orden y usa las implementaciones MariaDB para copia y corte (`generador/Consola/ComandoGraduar.php:86-98`).
- El origen PostgreSQL remoto exige `sslmode=verify-full` y `sslrootcert`; `redactada()` excluye usuario y clave (`generador/Graduar/Datos/UrlPostgres.php:115-152`).
- La correspondencia `pg_dump -Fc`↔`postgres` y `mariadb-dump`↔`mariadb` se valida en `generador/Graduar/ValidadorDeGraduacion.php:221-240`; el cifrado vuelve a comprobarla en `generador/Graduar/Corte/PasoCifradoAge.php:79-87`.
- El corte MariaDB rechaza una huella que no sea SHA-256 válida (`generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:98-104`) y elimina un `volcado.dump` preexistente ante cualquier rechazo (`generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:263-279`).
- La compuerta reserva una tercera base para portabilidad (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:143-157`), exige JUnit real (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:279-298`) y registra `portabilidad-mariadb` (`generador/Graduar/Compuerta/CorridaDeCompuerta.php:560-563`).
- Los siete defectos de `revision-2.md` están corregidos y fueron aprobados en `revision-4.md`. Los candados están en:
  - Borrado temprano y enlace duro: `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:145-171`.
  - Conexión realmente terminada: `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:372-414`.
  - Huella fallida: `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:465-480`.
  - Copia y seudónimos efectivos: `tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php:89-123`.
  - Estado separado por motor: `tests/Generador/Graduar/PasosPorMotorTest.php:70-92`.
  - Limpieza de compuerta: `tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php:1261-1407`.
- El pendiente es exclusivamente `[REPETIDO]` de `revision-7.md:1`: el ancla válida termina en `.superpowers/minimax/graduar-g5/verificacion.txt:16116`. La primera precondición nueva quedó roja en `:16117-16118`.
- Después se repitió la precondición en verde y los otros once bloques también terminaron en verde hasta `:19244`, pero eso no satisface “una sola vez y únicamente cierres verdes” porque la marca `exit=1` sigue en el mismo tramo.
- `verificar.sh` escribe el inicio antes de ejecutar el comando y registra su código real al final (`/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:75-94`). Por eso la precondición debe ejecutarse primero fuera del registrador y solo registrarse después de comprobar que pasará.
- `pest-mariadb.sh` exige JUnit no vacío y falla ante skips, warnings, casos incompletos o riesgos (`.superpowers/minimax/graduar-g5/pest-mariadb.sh:29-38`).
- La limpieza verde ya dejó ausentes los tres contenedores y los artefactos efímeros. No se inspeccionó el contenido de ningún archivo sensible.
- El `plan.md` actual contiene dos copias concatenadas del plan: la segunda comienza inmediatamente después de `PLAN_LISTO` (`plan.md:338-339`). Esta reescritura entrega una sola copia.

## Patrones de diseño (Refactoring Guru)

**No** — el único trabajo pendiente es restaurar y registrar evidencia de verificación; no se modifica diseño ni comportamiento de dominio.

## Cambios al plan

No cambia ningún criterio de aceptación.

Las tareas 1–7 permanecen cumplidas. La Tarea 8 cambia únicamente de procedimiento:

1. La precondición se comprueba fuera de `verificar.sh`.
2. Solo si pasa se restaura exactamente `verificacion.txt` hasta la línea 16116.
3. Los doce bloques se ejecutan bajo `set -e`, por lo que el primero que falle detiene la secuencia.
4. Un fallo obliga a limpiar y volver a restaurar desde el ancla antes de otro intento; nunca se continúa después de una marca roja.
5. El plan se entrega una sola vez, sin la duplicación actual.

## Tarea 1: Equivalencias, conversión y suma de control — CUMPLIDA

**Archivos exactos ya creados:**

- `generador/Graduar/Datos/MariaDb/Clase.php`
- `generador/Graduar/Datos/MariaDb/Equivalencias.php`
- `generador/Graduar/Datos/MariaDb/SumaDeControl.php`
- `generador/Graduar/Datos/MariaDb/Valor.php`
- `generador/Graduar/Datos/MariaDb/equivalencias-pg-mariadb.json`
- `tests/Generador/Graduar/Datos/MariaDb/EquivalenciasTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/SumaDeControlTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/ValorTest.php`

**Qué cambiar:** nada. Conservar `Clase`, `Equivalencias::cargar/clase/alternativa`, `Valor::paraMariaDb/canonico` y `SumaDeControl::codificar/sumar/hex`.

**Test TDD completo:** ya materializado íntegramente en los tres archivos de test anteriores (`1-75`, `1-64` y `1-103`, respectivamente). No reescribir ni reducir datasets.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/Datos/MariaDb/EquivalenciasTest.php \
  tests/Generador/Graduar/Datos/MariaDb/ValorTest.php \
  tests/Generador/Graduar/Datos/MariaDb/SumaDeControlTest.php
```

Salida esperada: código `0`; todos los casos pasan, sin skips ni warnings.

**Criterios de aceptación:** `ba31f19b` pertenece a `HEAD`; los archivos quedan sin diff; la verificación pasa.

## Tarea 2: URL, conexión y esquema MariaDB — CUMPLIDA

**Archivos exactos ya creados/modificados:**

- `generador/Graduar/Datos/MariaDb/UrlMariaDb.php`
- `generador/Graduar/Datos/MariaDb/ConexionMariaDb.php`
- `generador/Graduar/Datos/MariaDb/EsquemaMariaDb.php`
- `generador/Graduar/Datos/UrlPostgres.php`
- `generador/Graduar/Datos/EsquemaPostgres.php`
- `tests/Generador/Graduar/Datos/MariaDb/UrlMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/ConexionYEsquemaMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/Soporte/MariaDbDePrueba.php`
- `tests/Generador/Graduar/Datos/UrlPostgresTest.php`
- `tests/Generador/Graduar/Datos/ConexionPostgresTest.php`
- `tests/Generador/fixtures/graduar-mariadb/datos-pg.sql`
- `tests/Generador/fixtures/graduar-mariadb/esquema-mariadb.sql`
- `tests/Generador/fixtures/graduar-mariadb/esquema-pg.sql`

**Qué cambiar:** nada. Conservar redacción sin credenciales, TLS remoto obligatorio, conexión estricta, índices únicos y el orden exacto de las 18 columnas.

**Test TDD completo:** ya materializado en los archivos anteriores. La aserción exacta del orden está en `ConexionYEsquemaMariaDbTest.php:97-110`; no sustituirla por conteo o aserciones parciales.

**Verificación exacta:**

```bash
~/bin/carga-segura graduar-g5 -- bash \
  .superpowers/minimax/graduar-g5/pest-mariadb.sh \
  tests/Generador/Graduar/Datos
```

Salida esperada: código `0`; última línea `SIN-SKIPS: ok (N casos, ninguno omitido)`.

**Criterios de aceptación:** `a3ca8f2e` pertenece a `HEAD`; cero skips y ningún diff.

## Tarea 3: Copia Postgres→MariaDB verificada — CUMPLIDA

**Archivos exactos ya creados:**

- `generador/Graduar/Datos/MariaDb/CopiadorAMariaDb.php`
- `generador/Graduar/Datos/MariaDb/MotivoDePdo.php`
- `generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDb.php`
- `tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/SinFugasEnMariaDbTest.php`

**Qué cambiar:** nada. Conservar copia por lotes, anonimización, FK, unicidad, conteos y sumas de control.

**Test TDD completo:** ya materializado en `PasoCopiaVerificacionMariaDbTest.php:1-431` y `SinFugasEnMariaDbTest.php:1-27`. No reducir las aserciones de filas, seudónimos ni ausencia de datos personales.

**Verificación exacta:**

```bash
~/bin/carga-segura graduar-g5 -- bash \
  .superpowers/minimax/graduar-g5/pest-mariadb.sh \
  tests/Generador/Graduar/Datos
```

Salida esperada: código `0`; última línea `SIN-SKIPS: ok (N casos, ninguno omitido)`.

**Criterios de aceptación:** `6fe746ce` pertenece a `HEAD`; el destino contiene filas y seudónimos efectivos; cero skips.

## Tarea 4: Volcado de corte y base efímera — CUMPLIDA

**Archivos exactos ya creados/modificados:**

- `generador/Graduar/Datos/MariaDb/ContenedorDePaso.php`
- `generador/Graduar/Datos/MariaDb/EntornoDeLista.php`
- `generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php`
- `generador/Graduar/Datos/MariaDb/VolcadorMariaDbDump.php`
- `tests/Generador/Graduar/ContenedorDePasoRealTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpTest.php`
- `tests/Generador/Graduar/Datos/MariaDb/Soporte/HashDeVolcadoFalso.php`
- `tests/Generador/fixtures/graduar-mariadb/docker-falso`
- `tests/Generador/fixtures/graduar-mariadb/mariadb-dump-falso`

**Qué cambiar:** nada. Conservar lista blanca de entorno, contenedor `tmpfs`, vaciado posterior, borrado ante cualquier rechazo y regex SHA-256 `^[0-9a-f]{64}$`.

**Test TDD completo:** ya materializado en los cuatro tests, incluido `PasoVolcadoCorteMariaDbTest.php:1-511`. No añadir dobles alternativos.

**Verificación exacta:**

```bash
~/bin/carga-segura graduar-g5 -- bash -c \
'bash .superpowers/minimax/graduar-g5/pest-mariadb.sh --solo-levantar &&
 GRADUAR_TEST_CONTENEDOR=graduar-g5-mariadb \
 php -d memory_limit=2G vendor/bin/pest \
 tests/Generador/Graduar/ContenedorDePasoRealTest.php \
 --fail-on-skipped --fail-on-warning'
```

Salida esperada: código `0`, `4 passed`, sin skip ni warning.

**Criterios de aceptación:** `46921bcb` y `7c702e6d` pertenecen a `HEAD`; ambos falsos conservan modo Git `100755`.

## Tarea 5: Contrato formato↔motor y cifrado — CUMPLIDA

**Archivos exactos ya modificados:**

- `generador/Graduar/Corte/PasoCifradoAge.php`
- `generador/Graduar/ValidadorDeGraduacion.php`
- `schemas/graduacion/v1.schema.json`
- `schemas/test/graduacion.test.mjs`
- `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php`
- `tests/Generador/Graduar/GraduacionJsonTest.php`

**Qué cambiar:** nada. Mantener `pg_dump -Fc` únicamente para `postgres` y `mariadb-dump` únicamente para `mariadb`.

**Test TDD completo:** ya materializado en `PasoCifradoAgeTest.php:1-470`, `GraduacionJsonTest.php:1-479` y `graduacion.test.mjs:1-239`.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php \
  tests/Generador/Graduar/GraduacionJsonTest.php &&
npm --prefix schemas test
```

Salida esperada: código `0`; Pest verde; TAP con `fail 0`.

**Criterios de aceptación:** `576ac269` pertenece a `HEAD`; esquema JSON y validación PHP coinciden.

## Tarea 6: Compuerta MariaDB y portabilidad — CUMPLIDA

**Archivos exactos ya creados/modificados:**

- `generador/Graduar/Compuerta/CorridaDeCompuerta.php`
- `generador/Graduar/Compuerta/PasoCompuerta.php`
- `generador/Graduar/Compuerta/UrlLocal.php`
- `tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php`
- `tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php`
- `tests/Generador/Graduar/Compuerta/UrlLocalTest.php`

**Qué cambiar:** nada. Conservar tres bases distintas, las cinco variables `PORTABILIDAD_MARIADB_*`, JUnit obligatorio y limpieza en todos los rechazos posteriores a `git add`.

**Test TDD completo:** ya materializado en los tres tests. No reducir las cinco aserciones de `PasoCompuertaTest.php:1207-1212` ni las llamadas a `cTerminaLimpio()` de `:1317-1401`.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/Compuerta/UrlLocalTest.php \
  tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php \
  tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php
```

Salida esperada: código `0`; todos los casos pasan.

**Criterios de aceptación:** `a1d8bce4` pertenece a `HEAD`; no quedan `arbol`, `home` ni `portabilidad.xml` tras rechazos.

## Tarea 7: Selección de pasos por motor y guardas G2 — CUMPLIDA

**Archivos exactos ya modificados:**

- `generador/Consola/ComandoGraduar.php`
- `generador/Graduar/Datos/PasoCopiaVerificacion.php`
- `generador/Graduar/Datos/PasoVolcadoCorte.php`
- `tests/Generador/Graduar/PasosPorMotorTest.php`

**Qué cambiar:** nada. Conservar:

```php
public static function pasosPorOmision(
    string $modo = 'verificacion',
    string $motor = 'postgres',
): array
```

El orden común y el estado de cada motor deben seguir separados.

**Test TDD completo:** ya materializado en `tests/Generador/Graduar/PasosPorMotorTest.php:1-126`.

**Verificación exacta:**

```bash
php -d memory_limit=2G vendor/bin/pest \
  tests/Generador/Graduar/PasosPorMotorTest.php
```

Salida esperada: código `0`, `6 passed`.

**Criterios de aceptación:** `5bc8a456` y `b286995c` pertenecen a `HEAD`; la corrida PostgreSQL llega a `no se pudo conectar a...`, no al motivo de URL MariaDB.

## Tarea 8: Restaurar y registrar una única verificación final verde

**Archivos exactos:**

- Modificar únicamente `.superpowers/minimax/graduar-g5/verificacion.txt`: truncar después de su línea 16116 y anexar automáticamente la nueva evidencia.
- Crear temporalmente, únicamente mediante `pest-mariadb.sh`, `.superpowers/minimax/graduar-g5/junit.xml` y el archivo identificado por `$clave`; ambos deben eliminarse al final.
- No modificar código, tests, schemas, dependencias, plan, revisión ni `reporte.md`.

**Qué cambiar, paso a paso:**

1. Ejecutar desde `/home/cesar/ai-worktrees/hefesto-graduar-g5`.
2. No abrir, imprimir, copiar, buscar ni inspeccionar el contenido del archivo de `$clave`, `.env`, llaves, certificados o credenciales.
3. Ejecutar primero esta precomprobación fuera de `verificar.sh`. Si cualquier `test` falla, detenerse sin truncar ni ejecutar tests:

```bash
cd /home/cesar/ai-worktrees/hefesto-graduar-g5
evidencia='.superpowers/minimax/graduar-g5/verificacion.txt'

test "$(git rev-parse HEAD)" = 'b286995c97803da6b8ff7fa2d99b6d5415171e96'
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test "$(sed -n '16116p' "$evidencia")" = \
  '### VERIFICAR fin tarea=8 rojo=0 exit=0'
```

4. Solo después de que esos tres comandos devuelvan `0`, restaurar el archivo exactamente al ancla exigida:

```bash
sed -i '16117,$d' "$evidencia"
test "$(wc -l < "$evidencia")" -eq 16116
test "$(tail -n 1 "$evidencia")" = \
  '### VERIFICAR fin tarea=8 rojo=0 exit=0'
```

5. Ejecutar el bloque completo siguiente en una misma shell. `set -euo pipefail` es obligatorio: no eliminarlo, no usar `|| true` alrededor de `verificar.sh` y no continuar manualmente si un bloque termina distinto de cero.
6. Cada invocación debe usar `tarea=final`; no usar `tarea=8` ni `--rojo`.
7. No escribir manualmente marcas `### VERIFICAR`; solamente `verificar.sh` puede producirlas.

**Test completo de cierre:**

```bash
set -euo pipefail

verificar='/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh'

bash "$verificar" graduar-g5 final \
'test "$(git rev-parse HEAD)" = "b286995c97803da6b8ff7fa2d99b6d5415171e96" &&
 test -z "$(git status --short)"'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- php -d memory_limit=2G vendor/bin/pest tests/Generador'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress'

bash "$verificar" graduar-g5 final \
'vendor/bin/pint --format agent && git diff --exit-code -- .'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'

bash "$verificar" graduar-g5 final \
'~/bin/carga-segura graduar-g5 -- bash -c "bash .superpowers/minimax/graduar-g5/pest-mariadb.sh --solo-levantar && GRADUAR_TEST_CONTENEDOR=graduar-g5-mariadb php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/ContenedorDePasoRealTest.php --fail-on-skipped --fail-on-warning"'

bash "$verificar" graduar-g5 final \
'ls -d generador/Graduar/Datos/MariaDb tests/Generador/Graduar/Datos/MariaDb tests/Generador/fixtures/graduar-mariadb tests/Generador/Graduar/PasosPorMotorTest.php tests/Generador/Graduar/ContenedorDePasoRealTest.php tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php >/dev/null &&
 ! grep -RIlE "[a-z]+:/+[A-Za-z0-9_.%-]+:[A-Za-z0-9_.%*-]+@" generador/Graduar/Datos/MariaDb tests/Generador/Graduar/Datos/MariaDb tests/Generador/fixtures/graduar-mariadb tests/Generador/Graduar/PasosPorMotorTest.php tests/Generador/Graduar/ContenedorDePasoRealTest.php tests/Generador/Graduar/Compuerta/PortabilidadCanonicaTest.php'

bash "$verificar" graduar-g5 final \
'test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test'

bash "$verificar" graduar-g5 final \
'red-team-fuzzer .'

bash "$verificar" graduar-g5 final \
'universal-pattern-detector --with-semgrep .'

bash "$verificar" graduar-g5 final \
'test "$(git ls-files -s tests/Generador/fixtures/graduar-mariadb/docker-falso | awk "{print \$1}")" = 100755 &&
 test "$(git ls-files -s tests/Generador/fixtures/graduar-mariadb/mariadb-dump-falso | awk "{print \$1}")" = 100755'

bash "$verificar" graduar-g5 final \
'docker version >/dev/null &&
 docker rm -f graduar-g5-pg graduar-g5-mariadb graduar-g5-mariadb-binlog >/dev/null 2>&1 || true
 rm -f .superpowers/minimax/graduar-g5/.clave .superpowers/minimax/graduar-g5/junit.xml
 for nombre in graduar-g5-pg graduar-g5-mariadb graduar-g5-mariadb-binlog; do
   ! docker inspect --type container "$nombre" >/dev/null 2>&1 || exit 1
 done
 test ! -e .superpowers/minimax/graduar-g5/.clave
 test ! -e .superpowers/minimax/graduar-g5/junit.xml
 ! find . -path ./vendor -prune -o -path ./schemas/node_modules -prune -o \( -name volcado.dump -o -name portabilidad.xml -o -name junit.xml -o -name .clave \) -print -quit | grep -q .
 test "$(git rev-parse HEAD)" = "b286995c97803da6b8ff7fa2d99b6d5415171e96"
 test -z "$(git status --short)"'
```

**Salida esperada por bloque:**

1. Precondición registrada: sin salida; `exit=0`.
2. Suite `tests/Generador`: resumen Pest sin fallos; `exit=0`.
3. PHPStan: `[OK] No errors`; `exit=0`.
4. Pint: resultado `passed`, sin diff; `exit=0`.
5. MariaDB: `SIN-SKIPS: ok (N casos, ninguno omitido)`; `exit=0`.
6. Contenedor real: `4 passed`, sin skip ni warning; `exit=0`.
7. Escaneo de URLs: sin salida; `exit=0`. `grep -l` no imprime contenidos.
8. Schemas: TAP con `fail 0`; `exit=0`.
9. `red-team-fuzzer`: `Hallazgos: 0 ALTO`; `exit=0`.
10. `universal-pattern-detector`: `Hallazgos: 0 ALTO`; hallazgos bajos no bloquean; `exit=0`.
11. Modos Git: sin salida; `exit=0`.
12. Limpieza: sin salida; `exit=0`.

**Auditoría final, fuera de `verificar.sh`:**

```bash
evidencia='.superpowers/minimax/graduar-g5/verificacion.txt'

test "$(awk 'NR > 16116 && /^### VERIFICAR inicio tarea=final rojo=0 / { n++ } END { print n + 0 }' "$evidencia")" -eq 12
test "$(awk 'NR > 16116 && /^### VERIFICAR fin tarea=final rojo=0 exit=0$/ { n++ } END { print n + 0 }' "$evidencia")" -eq 12
awk 'NR > 16116 && /^### VERIFICAR fin/ && $0 !~ /exit=0$/ { exit 1 }' "$evidencia"
test "$(git rev-parse HEAD)" = 'b286995c97803da6b8ff7fa2d99b6d5415171e96'
test -z "$(git status --porcelain=v1 --untracked-files=all)"
```

Salida esperada: ninguna; código `0`.

**Si un bloque falla:**

- Detenerse inmediatamente.
- No ejecutar bloques posteriores ni modificar producción, tests o schemas.
- Eliminar únicamente los tres contenedores nombrados y los dos artefactos efímeros, sin leerlos:

```bash
docker rm -f \
  graduar-g5-pg \
  graduar-g5-mariadb \
  graduar-g5-mariadb-binlog >/dev/null 2>&1 || true

rm -f \
  .superpowers/minimax/graduar-g5/.clave \
  .superpowers/minimax/graduar-g5/junit.xml
```

- Reportar el bloque fallido.
- Para un nuevo intento, volver al paso 3: precomprobar, truncar nuevamente desde la línea 16117 y ejecutar los doce bloques desde el primero. No anexar una segunda secuencia detrás de evidencia roja.

**Criterios de aceptación verificables:**

- Después de la línea 16116 hay exactamente doce inicios y doce cierres.
- Todos los cierres posteriores al ancla son exactamente `### VERIFICAR fin tarea=final rojo=0 exit=0`.
- No queda ninguna marca roja ni secuencia duplicada después de la línea 16116.
- La corrida MariaDB contiene `SIN-SKIPS: ok (` y `ninguno omitido)`.
- `HEAD` continúa en `b286995c97803da6b8ff7fa2d99b6d5415171e96`.
- `git status --short` queda vacío.
- Ambos falsos conservan modo Git `100755`.
- Ninguno de los tres contenedores puede inspeccionarse al terminar.
- No quedan `volcado.dump`, `portabilidad.xml`, `junit.xml` ni `.clave` fuera de los directorios excluidos.
- No se lee ni imprime ningún valor secreto.
- No se crea commit ni se hace push.
- El diff versionado es `0`; la única evidencia persistente es el archivo ignorado `verificacion.txt`.

## Fuera de alcance

- Modificar producción, tests, fixtures, schemas o dependencias.
- Cambiar criterios de aceptación para acomodar una verificación roja.
- Corregir los hallazgos bajos de los escáneres.
- Actualizar `.superpowers/minimax/graduar-g5/reporte.md`.
- Reimplementar las tareas 1–7 ya aprobadas.
- Reconversión del MVP, traducción DDL, restauración en infraestructura o cambios de CI.
- Leer archivos `.env`, credenciales, llaves, certificados, archivos cifrados o el contenido del archivo de `$clave`.
- Crear commits, hacer rebase, merge o push.

PLAN_LISTO
