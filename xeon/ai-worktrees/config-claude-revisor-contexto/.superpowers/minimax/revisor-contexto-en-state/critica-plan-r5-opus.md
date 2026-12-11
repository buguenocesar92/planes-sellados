Este plan (v5) aguanta bien la comparación con el código: las líneas y APIs que cita existen tal como las describe. Encontré 3 objeciones, una importante y dos menores.

**Lo que comprobé y está correcto:**
- `PROHIBIDO` está en `claude-arquitecto.sh:632` y su comentario en `:629-631`.
- `git_seguro` está en `:641-653` y pasa `"$@"` en `:652`.
- Los `diff`, `log` y `ls-files` que van al estado están en `:1130-1135`.
- El prompt de `revisar` está en `:1239-1247` y la línea «Cambios desde…» es la `:1241`.
- `ROL_REVISOR` está en `:686` y contiene el ancla `es un ítem de CAMBIOS. Si un ítem ya estaba…`. El texto nuevo no lleva comillas simples, así que no rompe el entrecomillado.
- Las tres llamadas con `--disallowedTools "$PROHIBIDO"` están en `proveedores.sh:79`, `:117` y `:528`.
- El crítico Opus pasa por `claude_nativo` (`criticos.sh:311`).
- `minimax-construye.sh:17` y `prompt-brief.sh:24-25` coinciden con lo que dice el plan. El párrafo **Secretos:** de `SKILL.md:45` termina con la frase que indica.
- Los helpers de los tests existen: `arg_de`, `estado` y `con_trabajo` en `claude-arquitecto.bats:46-59`; `arg_tras`, `args`, `sin_cuota` y `crear_clave` en `respaldo.bats:43-46` y `:602`.
- Los tests de referencia en `:245`, `:383` y `:617` esperan los códigos que el plan supone.
- `aislar.bash:29` apaga la compuerta de entrega, así que ra1 a ra4 pueden esperar salida 0 aunque solo haya un `echo "ok 1"` como evidencia.
- La mecánica de ra4 (filtro `clean`, mismo tamaño, `git_seguro diff` antes de `status`) es coherente: el índice no queda limpio, porque «uno» y «dos» difieren, así que un `git status` sin protección pasaría por el filtro.

**Objeciones**

1. **La única prueba con la CLI real va por MiniMax, que hoy no tiene cuota, y omite los flags que ya colgaron la CLI antes.**
   - `--tools` es un flag nuevo en las tres invocaciones, y la ruta crítica de las sesiones Claude es `claude_nativo`/`claude_api`.
   - El código documenta cuelgues de la CLI 2.1.318 con combinaciones de flags: `proveedores.sh:100-103` y `:119-121`, y `claude-arquitecto.bats:79`.
   - El humo del plan (`plan.md:100`) solo usa `claude-switch minimax`. Ahora mismo ambas cuentas MiniMax están sin cuota, así que lo más probable es que el constructor lo salte y lo anote como pendiente.
   - Además el humo no lleva `--settings` ni `--add-dir`, que son justamente los que causaron los cuelgues.
   - Con los tests simulados y el `grep` sobre `--help`, nada comprueba que `claude -p … --settings <json> --tools "Read,Glob" --disallowedTools "<24 entradas>"` responda sin colgarse. Si se cuelga, se caen todos los revisores, críticos y arquitectos basados en Claude.
   - **Corrección:** agregar un humo nativo que no bloquee, con el mismo criterio de cuota que el de MiniMax:
     `cd /tmp && out="$(timeout 120 claude -p "Responde solo: OK" --model sonnet --permission-mode dontAsk --add-dir /tmp --settings <ruta de denegar-sensibles.json que usa comun.sh> --tools "Read,Glob" --allowedTools Glob --disallowedTools "<las 24>" --strict-mcp-config --max-turns 1 2>&1)"; rc=$?`.
     Lo esperado es `rc=0` y `grep -qx OK`. Un timeout (`rc=124`) o un nombre de herramienta rechazado se anota en `bloqueo.md`.
   - Al humo de MiniMax también hay que agregarle `--settings` y `--add-dir`, para que replique `proveedores.sh:527-528`.

2. **La salida de escape de shellcheck choca con la compuerta de entrega.**
   - `plan.md:97` dice «si no fuera así, se anota la salida de `main` como línea base y no debe haber avisos nuevos».
   - Pero el bloque `verificar.sh … 2 'shellcheck …'` con código distinto de 0 sería el último bloque verde de ese comando. La regla 3 de la compuerta (`comprobar-entrega.sh:144-150`) lo rechaza sin remedio.
   - Además el texto dice «estos dos archivos» y lista tres. `proveedores.sh` se agregó en r4 y nadie comprobó que esté limpio.
   - **Corrección:** quitar la cláusula de línea base. Si shellcheck da avisos en líneas que este diff no toca, el constructor no lo maquilla: escribe `bloqueo.md` con la salida y se detiene. También hay que corregir «dos» por «tres».

3. **El plan reconoce que ra4 podría fallar por otro `git` del flujo, pero no le da al constructor cómo distinguir eso de un error suyo (`plan.md:65`).**
   - Ese `git` ajeno podría correr el filtro antes de que exista `status.txt`. El constructor solo ve que el `[ ! -e "$MARK" ]` sigue en rojo después del paso (c), y no tiene cómo saber si fue su línea u otra.
   - **Corrección:** agregar un diagnóstico concreto. Antes de anotar el bloqueo, correr `bats --filter "^ra4:" …` con la línea de `status.txt` comentada temporalmente:
     - Si `$MARK` sigue apareciendo, la causa es otro `git` y va a `bloqueo.md` con esa evidencia.
     - Si desaparece, el error es de la implementación y se corrige.
   - Después se restaura la línea y se repite el paso (d).

CRITICA: OBJECIONES
