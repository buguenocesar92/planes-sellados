# scripts — continuacion-20261027-refactoring-guru-hallazgos-medios

- **Fecha**: 2026-10-27
- **Repo**: `~/Dev/scripts` (worktree `~/Dev/worktrees/scripts-refactoring-guru`)
- **Rama**: `feature/minimax-refactoring-guru-arquitecto`
- **Veredicto del arquitecto**: APROBADO dos veces — plan v1 (ronda 1, `claude-api`/opus) y plan v2
  (ronda 1, `claude-api`/opus), salida 0 en ambos
- **Publicación**: sin push ni merge (fuera del alcance del plan)

## Qué se corrigió

Tres hallazgos medios de la auditoría de seguridad del auditor de Patterns/Olores, todos
reproducidos antes de tocar código y con test de regresión committed.

| # | Hallazgo | Archivo | Corrección |
|---|---|---|---|
| M1 | DoS por symlink a `/dev/zero`, FIFO o archivo gigante | `universal-pattern-detector`, `pattern-detector.py` | La rama sin git filtra igual que la rama git: solo archivo regular, nunca symlink, y con tope `MAX_BYTES` (2 MiB, el mismo en los dos detectores). El secundario ahora tiene tope de tamaño y salta symlinks/FIFOs al recorrer. |
| M2 | Markdown/HTML activo en el reporte | `audit-ecosistema-patrones.py` | Se escapan `< > & ` [ ] \` y los caracteres de control en el nombre del repo, el smell, el patrón y el motivo; el code span de la ubicación usa una valla más larga que cualquier racha de backticks del texto. Un salto de línea ya no parte el bullet, el encabezado ni la tabla. |
| M3 | Rutas del manifiesto sin confinar | `audit-ecosistema-patrones.py` | Un `path:` absoluto, con `..` que sale, o un symlink dentro de la raíz que apunta fuera ya no se audita: se descarta con `AVISO` y sin fila. La contención se hace **sobre la ruta resuelta** (ver más abajo). |

## Plan v2: el hook de seguridad corrigió el diseño de M3

El hook `security-guidance@claude-code-plugins` marcó la primera versión de M3 como **[MEDIUM] Path
Traversal / Symlink Containment Bypass**: la contención era **léxica**, así que un `path:` del
manifiesto que fuera un symlink dentro de `~/Dev` pero apuntando a `/etc` o a `~/.ssh` se seguía
auditando, y el `.resolve()` posterior seguía el symlink sin volver a comprobar nada.

El plan v1 protegía ese caso a propósito ("la contención es léxica a propósito"), así que no se
puede cambiar el criterio sin el arquitecto: se escribió `bloqueo.md`, se replanificó (plan v2) y se
implementó.

Antes de replanificar se comprobó que endurecer no costaba nada en el ecosistema real:

| Comprobación | Resultado |
|---|---|
| `~/Dev/mani.yaml` (25 proyectos) con ruta que sale de la raíz en léxico | 0 |
| `~/Dev/mani.yaml` con ruta dentro en léxico pero fuera al resolver | 0 |
| Directorios repo que sean symlink bajo `~/Dev/muni/*` o `~/Dev/personal/*` | 0 |

El caso "legítimo" que el plan v1 protegía no existe, y el auto-descubrimiento (`escanear_repos`)
sigue resolviendo symlinks por diseño: un repo enlazado dentro de `muni/` o `personal/` se sigue
encontrando. El plan v2 además cierra dos fallos colaterales del mismo punto: un `path:` con byte
nulo (que antes tumbaba el auditor con `ValueError: embedded null byte`) y un bucle de symlinks
(`RuntimeError`) ahora se descartan con AVISO, sin traza y con exit 0.

## Verificación

- Suite completa: **110 tests, OK** (103 de la línea base + 7 nuevos).
- Fases rojas registradas: T1 `FAILED (failures=2, errors=1)`, T2 `FAILED (failures=2)`,
  T3 v1 `FAILED (failures=1)`, T3 v2 `FAILED (failures=2)`.
- Reproducción manual de M1 con `ulimit -v 2 GiB`: `archivos_analizados 0`, `total 0`, `total_smells 0`, `exit=0` en los dos detectores (antes colgaba).
- Reproducción manual del bypass de symlink: `AVISO: repo-enlace: ... ('enlace'); no se audita`, sin fila `repo-enlace`, `exit=0`.
- `red-team-fuzzer .`: 8 ALTO `SECRETO_AWS_KEY`, todos preexistentes en `strix-guard/tests/*.bats`, ninguno en los archivos de esta rama.
- `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, solo BAJO preexistentes, `exit=0`. Los BAJO del plan v1 ya existían en `a14ab86` (mismos tipos y funciones; solo se desplazan las líneas).
- Log completo con las salidas reales: `.superpowers/minimax/continuacion-20261027-refactoring-guru-hallazgos-medios/verificacion.txt`.

## Commits (locales)

| Commit | Alcance |
|---|---|
| `5a73c1b` | M1: no seguir symlinks ni FIFOs y tope de bytes en el recorrido sin git |
| `fb44f38` | M2: escapar Markdown/HTML en el reporte |
| `ede47d9` | M3 (v1): confinar las rutas del manifiesto a la raíz del ecosistema |
| `c408ab7` | Log de verificación de cierre |
| `0bfa3b4` | Aclaración de la etiqueta del hallazgo propio de LONG_METHOD |
| `ea4a1b5` | M3 (v2): contención sobre la ruta resuelta, no léxica (symlink bypass) |
| `766c940` | Log de verificación del plan v2 |
| `7ad993a` | Corrida completa del cierre y notas de la revisión del plan v2 |

## Desviación del plan v1

El comando literal del plan para la suite completa, `python3 -m unittest discover -s tests -t .`,
falla con `ImportError: Start directory is not importable`: `tests/` no tiene `__init__.py` y en
Python 3.12 el descubrimiento con `-t .` lo exige. Se corrió el mismo descubrimiento sin `-t .`
(`-s tests -p 'test_*.py'`), que da exactamente los tests esperados, y se registraron **ambas**
salidas en el log. No se modificó ningún archivo para sortearlo. La misma causa hacía inviable la
línea base de 103 tests del plan v1 con su comando literal; el plan v2 ya usa la forma correcta.

## Pendiente

- `api-exports/refactoring-guru/catalog.json` queda modificado y sin stage: lo reescribe la suite
  del extractor (cambia `meta.generado`). Es lo que pide el plan.
- Fuera de alcance y sin tocar: `extract-refactoring-guru.py` y `--reverse-api` (M4 aceptado), unificar
  las CLI de los detectores, y el off-by-one de `LONG_METHOD` entre los dos detectores, que quedó
  anotado como hallazgo propio en el log.
- Sin test: el bucle de symlinks (queda cubierto por el `except RuntimeError`, pero el plan v2 no
  pidió un caso específico para él).
