# scripts — refactoring-guru: cierre rg-m15 (2026-10-30)

Rama `feature/minimax-refactoring-guru-arquitecto` (worktree `~/Dev/worktrees/scripts-refactoring-guru`).
**Sin push ni merge.** Dos commits, uno por tarea, con el mensaje exacto del plan.

Plan sellado: `.superpowers/minimax/rg-m15-cierre/plan.md`. Evidencia completa (salida real de cada
comando): `.superpowers/minimax/rg-m15-cierre/verificacion.txt`.

| Tarea | Commit | Resultado |
|---|---|---|
| 1. Los procesos git de los tests no heredan stdin | `06e35c8` | Suite completa con stdin abierto: 310 tests OK |
| 2. `drive-reporter` sin enlace público por defecto | `e801969` | 4/4 en `tests/drive-reporter.bats` |

## Tarea 1 — el cuelgue con stdin abierto

**Diagnóstico confirmado empíricamente**, no de memoria: `git status` sobre un repo con
`core.fsmonitor` apuntando a un hook que ejecuta `cat` **hereda el stdin de git**; si el runner lo
tiene abierto y sin EOF, ese `cat` espera para siempre. El hang estaba en
`test_fuzzer_seguridad.TestFuzzerNoEjecutaCodigoDelRepo.test_fsmonitor` (control positivo: el
`git status` sin protección, que es justamente el que debe ejecutar el hook hostil).

El cuelgue era el que del 29-oct: 20+ minutos colgados, resueltos solo con `</dev/null`.

**Arreglo:** `stdin=subprocess.DEVNULL` en los 7 `subprocess.run` de
`tests/test_detectores_seguridad.py` (los helpers `git` y `correr`, más las 5 llamadas directas).
`tests/test_fuzzer_seguridad.py` no tenía `subprocess.run` propios: usa esos helpers, así que queda
cubierto por el mismo cambio. Ningún proceso de esos tests necesita stdin.

**Test nuevo `tests/test_stdin_cerrado.py`** (rojo antes del arreglo, verde después):
- reproduce el cuelgue de forma acotada (proceso hijo con un pipe abierto y `timeout` de 30 s, en
  vez de los 200 s del plan): fallaba por `TimeoutExpired`; ahora el mismo test tarda 0,18 s;
- invariante estática por AST: todo `subprocess.run` de los dos archivos de tests de git lleva
  `stdin=DEVNULL`, para que ningún proceso git futuro vuelva a heredar el stdin del runner.

**Verificación:** `sleep 300 | timeout 200 python3 -m unittest discover -s tests` → `EXIT_TIMEOUT=0`,
`Ran 310 tests ... OK (skipped=1)`. Antes del arreglo esa misma corrida se quedaba colgada.

## Tarea 2 — `drive-reporter` sin enlace público por defecto

`rclone link` deja el reporte accesible para cualquiera con la URL, y esa URL se mandaba a Telegram.
Con un remoto `gdrive` configurado, un reporte con datos municipales habría quedado público por
defecto y en una sola cuenta para todas las entidades.

**Arreglo:** nueva opción `--enlace-publico` (documentada en `--help`). Por defecto no se llama a
`rclone link`: la salida es `gdrive://<carpeta>/<archivo>` y el mensaje «Archivo subido a Google
Drive». Con `--enlace-publico` se comporta como antes (enlace directo + difusión por Telegram).

**Test `tests/drive-reporter.bats`** (4 casos, con `HOME` temporal y stubs de `rclone` y
`avisar-telegram` en un `PATH` propio, sin red): sin la opción no hay llamada `link` y el aviso no
lleva `https://`; con la opción hay `link` y el aviso lleva el enlace; sin remoto configurado no hay
`copyto` y sale con 0; el `--help` documenta la opción.

## Revisión del arquitecto

- Ronda 1 (Opus): **CAMBIOS** — el caso 1 de los bats pasaba en verde aunque `drive-reporter` dejara
  de notificar, porque `run ! grep 'https://'` también pasa con el log vacío. Corregido añadiendo
  `grep -q 'gdrive://' "$TELEGRAM_LOG"` antes de esa comprobación.
- Ronda 2 (Sonnet): **APROBADO**.

El falso verde corregido está demostrado: con una copia de `drive-reporter` sin notificación, el
caso 1 falla en la línea de `gdrive://`.

## Verificación final (árbol commiteado)

- `python3 -m unittest discover -s tests </dev/null` → 310 tests, OK (1 omitido), exit 0.
- `bats tests/*.bats publicar-ramas/tests/*.bats </dev/null` → 165 casos, 0 `not ok`, exit 0.
- `bash -n drive-reporter` y `shellcheck drive-reporter` → sin avisos. `shellcheck
  tests/drive-reporter.bats` → sin avisos (se corrigió un SC2164 propio).
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO. Los 21
  BAJO son de archivos previos de la rama (`audit-ecosistema-patrones.py`, `extract-refactoring-guru.py`,
  `pattern-detector.py`), no de este cambio.

## Nota (fuera de alcance, para decidir)

Los detectores (`universal-pattern-detector`, `pattern-detector.py`, `red-team-fuzzer`) también
invocan `git` sin `stdin=DEVNULL`, pero siempre con el entorno endurecido
(`GIT_CONFIG_COUNT` con `core.fsmonitor=false` y los filtros vaciados), así que el hook hostil no
llega a ejecutarse y no hay cuelgue posible ahí. Lo que sí quedaba descubierto era el **arnés de
tests**, que por diseño corre un `git` sin protección como control positivo: eso era lo que colgaba.

Pendientes de esta tanda que siguen abiertos y no se tocaron aquí:
- Separar los remotos de Drive por entidad (queda fuera de alcance por plan).
- `drive-reporter` y `publicar-ramas/commitear.sh` instalados en `/usr/local/bin`: esta tarea no
  instala nada; el cambio llega por la vía habitual del coordinador.
