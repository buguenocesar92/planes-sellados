# Anexo del coordinador — vp-sesion-fiscalizador

El prompt de `claude-api-construye.sh` (líneas 47-52) dice: «Guarda la salida REAL de cada comando de verificación en
verificacion.txt (comando 2>&1 | tee -a …)». **Para este plan manda el plan, no esa línea:**

1. **No uses `tee`** ni redirijas nada a `verificacion.txt`. Cada verificación va SOLO con
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador <N|final> [--rojo] '<cmd>'`,
   que ya anexa la salida y el código de salida real (y escribe el espejo). `tee` pierde el código de salida y
   deja bloques sin marcas que la compuerta rechaza.
2. `verificacion.txt` es de SOLO ANEXAR: nunca lo edites, recortes ni regeneres. Si algo no coincide con lo
   «esperado medido» del plan: `bloqueo.md` y parar.
3. Commit local por tarea: coincide con el plan (Tareas 1, 2 y 3; la Tarea 0 y la verificación final no commitean).
   Siempre `git commit --only -- <rutas>`; el `git add -- <archivo nuevo>` del plan es solo para el test nuevo de
   cada tarea (un archivo sin seguimiento no entra con `--only`).
4. Sin Docker (`## Docker permitido: no`). Nada de `cd X && …`: usa `env -C`, `npm --prefix`, `git -C`.
