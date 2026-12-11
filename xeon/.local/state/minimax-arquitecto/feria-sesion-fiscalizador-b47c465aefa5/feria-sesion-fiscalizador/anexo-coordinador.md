# Anexo del coordinador: feria-sesion-fiscalizador

Este anexo explica cómo encaja el prompt del lanzador `claude-api-construye.sh` con `plan.md`. Si el plan y este anexo
chocan, manda el plan.

1. **Evidencia: `verificar.sh`, no `tee`.** El prompt dice «comando 2>&1 | tee -a verificacion.txt». En este plan, cada
   verificación va por `bash $S/verificar.sh feria-sesion-fiscalizador <N|final> [--rojo] '<comando>'`, que ya anexa a
   `verificacion.txt` la salida real y el código de salida. No la dupliques con `tee`. `verificacion.txt` es de solo
   anexar: no lo edites ni lo regeneres.
   - Si el entorno te niega `bash $S/verificar.sh`, no inventes otro mecanismo. Escribe el motivo en `bloqueo.md` y
     para.
   - Antes del primer comando, corre `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
2. **Commits.** El prompt pide `git commit --only -- <rutas>` y prohíbe `git add -A` y `git add .`. El plan cumple con
   eso.
   - `git commit --only` no admite archivos sin seguimiento. Por eso cada tarea primero hace `git add -- <archivos nuevos
     exactos>` y después `commit --only` con la lista completa.
   - Usa los comandos literales de cada tarea. Son 5 commits, uno por tarea, y la Tarea 5 lleva el CHANGELOG. El mensaje
     va en español y sin atribución a ninguna IA.
3. **Dónde termina tu trabajo.** Terminas en 5.4 (`reporte.md`). Las secciones 5.3, «Despliegue» y «Verificación en
   producción» son del coordinador. No hagas push, PR ni merge. No uses Docker, ni `gh`, ni ningún `.env*`.
4. **Cifras.** Cada «Esperado (medido)» del plan lo midió el arquitecto sobre `d2f175f` aplicando este mismo plan. Si
   una cifra no coincide, escribe `bloqueo.md` con la salida y para.
   - No corras en local `SesionDeJornadaDelFiscalizadorTest` ni `CierreRemotoDeSesionesTest`: necesitan MariaDB. Con
     ellos solo se hace `php -l` y `--list-tests`.
5. **Presupuesto.** El plan es largo. Si el lanzador corta por turnos o presupuesto, deja escrito en `reporte.md` hasta
   qué paso llegaste, con el hash del último commit. No dejes cambios sin commitear fuera de una tarea.
