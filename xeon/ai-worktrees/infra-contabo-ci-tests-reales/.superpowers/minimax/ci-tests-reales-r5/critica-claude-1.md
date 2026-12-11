# Crítica Codex 1 de ci-tests-reales-r5 (2026-12-04 06:33, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan. Lo revisé solo con Read y Grep: el hook bloqueó Bash, así que no corrí git ni bats.

- **Tarea 0:** `sesion estado` siempre sale con código 0 (`scripts/sesion:112-114`). `make hooks` solo hace `git config core.hooksPath .githooks` (`Makefile:60-61`), así que no ensucia el árbol.
- **Coherencia con el cuerpo del plan:** los comandos de `verificar.sh` del guion son idénticos, byte a byte, a los del cuerpo. En la tarea 1 coinciden las líneas 64 y 66 con las 32 y 33. En la final coinciden las líneas 71, 74 y 77 con las 37, 38 y 39.
- **Lectura del resultado:** `verificar.sh` termina con el código real del comando (línea 186) y su última línea anexada es `### VERIFICAR fin … exit=<rc>` (línea 179). Por eso el `tail -n 1 … | grep -qF 'exit=0'` funciona, y `$SLUG` lo exporta `construir-b.py` (línea 78).
- **Archivos y nombres citados:** existen los 9 archivos de bats que el plan nombra. Los cinco tests que exige el final remoto existen con esos nombres: `islas.bats:891`, `islas.bats:1101`, `islas.bats:1243`, `islas-cloudflared.bats:156` y `borde.bats:268`. También existen el paso «Preparar imágenes y user namespaces…» (`ci.yml:139`), `TESTS_REALES` (`ci.yml:157`) y los tres nombres de job.
- **Saltos esperados en local:** que en local los tests reales se salten sin `TESTS_REALES` es lo que el plan declara, y r4 ya lo dejó registrado (`ci-tests-reales-r4/verificacion.txt:22-24`).
- **Docker, secretos y servidores:** hay sección `## Docker permitido` y no hay bloques `codigo`. El guion no contiene `gh`, `ssh` ni red; el final remoto queda fuera del guion, como debe. No hay secretos.
- **Árbol limpio:** el chequeo del árbol limpio excluye `.superpowers`, donde quedan el log y la evidencia, así que no da falso rojo.

Queda un riesgo menor sin verificar: el `%h` del chequeo final asume hashes abreviados de 7 caracteres. Coinciden con los que cita el plan, pero no pude confirmarlo sin ejecutar git.

VEREDICTO: APROBADO
