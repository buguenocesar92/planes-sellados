# Anexo del coordinador — vp-fiscalizacion-muniui

Choques entre el lanzador `claude-api-construye.sh` (líneas 38-52) y el plan; manda el plan:

1. El prompt del lanzador dice «Guarda la salida REAL … (comando 2>&1 | tee -a $WORK/verificacion.txt)». NO usar `tee`:
   cada verificación se corre SOLO con
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui <N|final> [--rojo] '<cmd>'`,
   que ya anexa salida y código de salida a verificacion.txt y a su espejo. Un `tee` adicional duplica o rompe los
   bloques `### VERIFICAR` y la compuerta lo rechaza. verificacion.txt es SOLO ANEXAR.
2. `--allowedTools` no lista `Bash(bash:*)` ni `Write`; la sesión corre con `bypassPermissions`, así que no debería
   bloquear. Si `bash …/verificar.sh` o la creación de archivos es rechazada, escribir `bloqueo.md` con el error literal
   y parar; no reemplazar verificar.sh por `tee`.
3. Las capturas se escriben fuera del repo (`~/Dev/reports/muni/vp-fiscalizacion-muniui/`) por el proceso de
   Playwright; es lo que pide el plan. No crear nada más fuera del repo.
4. Sin Docker (el plan dice `## Docker permitido: no`). Sin `cd X && …`: usar `env -C app …` como en el plan.
