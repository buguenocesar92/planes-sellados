# Anexo del coordinador (candados-h01-h03)

- La evidencia se registra SOLO con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh candados-h01-h03 <N|final> [--rojo] '<comando>'`,
  con el comando literal del plan. No uses `tee` hacia `verificacion.txt`: la compuerta de entrega solo lee las
  marcas que escribe `verificar.sh` y rechaza lo demás.
- Orden por tarea: copiar los archivos literales del plan → `verificar.sh ... N --rojo '<cmd>'` → implementar en
  `src/` → `verificar.sh ... N '<cmd>'` → `git -c core.fsmonitor= commit --only -- <rutas>` (mensaje en español,
  sin `Co-Authored-By` ni atribución a IA).
- `$S` en el plan es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- PATH: exporta `PATH="/home/cesar/bin:/home/cesar/.local/bin:/home/cesar/.claude/bin:$PATH"` antes de los
  comandos (los escáneres `red-team-fuzzer` y `universal-pattern-detector` viven en `/usr/local/bin`).
- `vendor/` y el descubrimiento de Testbench ya están hechos en este worktree; no corras `composer update`.
- Si `carga-segura` espera porque el equipo está cargado, espera: no la sortees ni toques `CARGA_MAX_*`.

## Ronda 2 (revision-1: compuerta mecánica, «Verificación interrumpida» de PHPStan)

El código de la ronda 1 ya está commiteado (596ab8a, ef364b4, 52c5c0a, 75c803c). En la ronda 1 hubo dos
corridas de PHPStan solapadas y una murió esperando cupo. Dejaron dos `### VERIFICAR inicio` sin `fin` que la
compuerta rechaza para siempre. El arquitecto archivó ese archivo, sin editarlo, como
`verificacion-ronda1.txt` (ahí quedan los rojos `--rojo` de las Tareas 1-3 como evidencia). En esta ronda:

- **No cambies código**, salvo que un comando salga en rojo.
- Registra en un `verificacion.txt` nuevo, **de a un comando por vez, en primer plano, sin paralelo y sin
  segundo plano**, los comandos verdes del plan en este orden: Tarea 1 verde, Tarea 2 verde, Tarea 3 verde y
  después los cinco de la Tarea final. Cada uno tiene que terminar (marca `fin`) antes de lanzar el siguiente.
- Si un comando tarda porque `carga-segura` espera cupo, déjalo esperar dentro de la misma llamada (timeout
  amplio); nunca lo relances mientras el anterior sigue vivo.
- No repitas los `--rojo`: el código ya está y saldrían verdes. La evidencia del rojo está en
  `verificacion-ronda1.txt`.
