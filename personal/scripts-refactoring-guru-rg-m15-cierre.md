# rg-m15-cierre: tests que no se cuelgan con stdin abierto y `drive-reporter` sin enlace público por defecto (2026-10-30)

Repo: `~/Dev/scripts` (worktree `~/Dev/worktrees/scripts-refactoring-guru`, rama `feature/minimax-refactoring-guru-arquitecto`).
Plan: `.superpowers/minimax/rg-m15-cierre/plan.md`. Evidencia completa: `.superpowers/minimax/rg-m15-cierre/verificacion.txt`.

## Qué se implementó (Tarea 3 del plan, 4 puntos)

1. **Los reportes municipales no suben a Drive.** Si el directorio de trabajo o el archivo fuente están bajo
   `$HOME/Dev/muni` (el contenedor real de los repos municipales), `drive-reporter` no hace `copyto` ni `link`
   —ni con `--enlace-publico`—: el reporte queda local y se imprime `[i] Reporte municipal: no se sube a Drive`.
   Las rutas se normalizan con `realpath -m` (base y candidatos por igual) para que no exista una forma literal
   de esquivar el control.
2. **Una subida fallida se anuncia como error.** Si `rclone copyto` falla, el aviso a Telegram dice
   `Estado: ERROR al subir` y el script sale con 1 (antes decía "OK" y salía con 0).
3. **Los bats comprueban algo.** Antes de cada comprobación negativa se exige que el registro del stub exista
   y, cuando la subida debía ocurrir, que `copyto` esté registrado; el aviso a Telegram tiene que existir y
   llevar la ruta no pública (`gdrive://`). Verificado por mutación: con un stub que no registra fallan 7 de 8.
4. **El cuelgue se comprueba sobre el archivo que lo provoca.** El test de regresión corre `test_fuzzer_seguridad`
   (control positivo de `core.fsmonitor`, el `cat` del hook esperando el EOF) con un pipe abierto.

## Verificación

- `python3 -m unittest discover -s tests </dev/null` → 311 tests, OK (1 skipped).
- Suite completa con stdin abierto (`sleep 300 | timeout 200 python3 -m unittest discover -s tests`) →
  `PIPESTATUS=0 0` (rojo pre-fix: `PIPESTATUS=0 124`, cuelgue real de 60 s).
- `bats tests/*.bats publicar-ramas/tests/*.bats </dev/null` → 169 tests, 0 `not ok`.
- `bash -n drive-reporter`, `shellcheck drive-reporter`, `shellcheck tests/drive-reporter.bats` → sin avisos.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO
  (21 BAJO, todos en código previo de los propios detectores).

## Revisión del arquitecto

Ronda 1 (revision-1.md): CAMBIOS — la precondición `log_existe` era vacua (el `setup` pre-creaba los registros)
y las líneas `$` de la evidencia no eran los comandos literales.
Ronda 2 (revision-2.md): CAMBIOS — la sección de mutación de la evidencia era engañosa (la salida anotada era
de una corrida sin mutación). Ronda 3 (revision-3.md): **APROBADO**.

## Fuera de alcance (no hecho, según el plan)

- Sin push, sin merge, sin instalar: `/usr/local/bin/drive-reporter` sigue con la versión anterior, así que las
  protecciones no están activas en el sistema hasta que el coordinador reinstale el script.
- Sin remotos de Drive separados por entidad.
- `cve-watcher:148` invoca `drive-reporter ... || true`: el nuevo exit 1 no lo rompe, y `--no-notify` evita el aviso.

## Observación (no corregida, fuera del alcance del plan)

Sin remoto `gdrive` configurado, `drive-reporter` deja el reporte local y aun así avisa `Estado: OK (Almacenado y
Verificado)`. Es el mismo caso de "no se subió" que la Tarea 3 punto 2 corrigió para `copyto`, pero el plan no lo
pidió: queda para el siguiente ciclo si César lo quiere.
