Contrasté el plan con el código. Casi todas las referencias son correctas: `claude-arquitecto.sh:632`, `:629-631`, `:686`, `:1130-1135`, `:1239-1247` y `:652`; `proveedores.sh:79`, `:117`, `:528` y `:718-736`; `criticos.sh:311` (pasa por `claude_nativo`); `minimax-construye.sh:17` frente a `prompt-brief.sh:24-25`; `SKILL.md:45`; los tests de `respaldo.bats:245`, `:383`, `:602` y `:617`; y `aislar.bash:29`, que deja `ARQ_COMPUERTA_ENTREGA=0`, así que ra4 puede esperar código 0. Quedan estas objeciones:

1. **Ley 21.719: el plan da por hecho que MiniMax no es un tercero, y eso es falso (Tarea 2, paso 4b).**
   - El propio script lo dice en `claude-arquitecto.sh:630-631`: «Lo que Claude lea puede terminar en archivos que MiniMax envía a su API».
   - Codex (OpenAI) y Gemini (Google) también leen `$STATE`: Codex con `$STATE` montado en solo lectura (`SKILL.md:45`) y Gemini con `--ro-bind "$STATE"` (`proveedores.sh:479`).
   - Resultado: un volcado local sin rastrear, como `?? rut_12.345.678-5.csv` o `?? datos_vecinos.json`, llega con su nombre en claro a tres APIs externas. Hoy no llega a ninguna, porque `archivos.txt` solo lista lo rastreado.
   - **Corrección:** en el paso 2, generar el archivo ya redactado para todos: `git_seguro --no-optional-locks status --porcelain=v1 --untracked-files=all --ignore-submodules=dirty | _copilot_redactar > "$STATE/status.txt"` (la función está disponible porque `proveedores.sh` se carga en `:35`). Agregar `-c core.quotePath=false` antes de `--no-optional-locks`: sin esa opción, un guion largo (–) en el nombre sale como `\342\200\223` y la redacción no lo reconoce.
   - Ajustar la cadena del grep de (d) y las líneas de (a) y (c) de ra4 a la nueva forma.
   - En ra2, crear además `"$REPO/rut_12.345.678-5.csv"` y comprobar `grep -qF '?? rut_[RUT].csv' "$s/status.txt"` y `run -1 grep -qF '12.345.678-5' "$s/status.txt"`.
   - Borrar la frase «Los revisores Claude y MiniMax, que no son terceros, reciben status.txt completo». El 4b para Copilot (omitir los `??`) se mantiene.

2. **Ningún criterio comprueba que la CLI real deje de exponer `SendMessage` y las demás.**
   - ra1, ra1b, ra1c y ra3b solo comprueban los argumentos que recibe un mock.
   - El humo solo pide «OK», y eso pasa aunque `--tools`/`--disallowedTools` no quiten nada. Ese es justo el riesgo, porque `SendMessage`, `ListAgents` y `ToolSearch` son herramientas diferidas y no está comprobado que `--tools` las alcance.
   - **Corrección:** en las dos corridas de humo, agregar `--output-format stream-json --verbose` y extraer la lista de herramientas del evento de arranque con `jq -r 'select(.type=="system" and .subtype=="init") | .tools[]'`.
   - Criterio: la lista no contiene ninguna de las 24 de `PROHIBIDO` y sí contiene `Read` y `Glob`.
   - Si aparece alguna prohibida, se escribe `bloqueo.md` con la salida. Si el evento no trae el campo `tools`, se anota como pendiente en `humo-cli.md`, sin `bloqueo.md`.

3. **El caso de 4b falla cuando no hay líneas rastreadas, y ningún test lo cubre.**
   - `grep -v '^?? '` devuelve 1 si `status.txt` está vacío o solo trae líneas `??`. Ese es el caso normal en `revisar`, porque la compuerta exige todo commiteado.
   - Con `set -euo pipefail` (`claude-arquitecto.sh:25`) hoy no aborta solo porque `copilot_context` se llama dentro de `|| {…}` (`proveedores.sh:772`). Es frágil.
   - **Corrección:** `status.txt) { { grep -v '^?? ' "$origen" || true; } | _copilot_redactar; printf '# Copilot: %s archivos sin rastrear omitidos\n' "$(grep -c '^?? ' "$origen" || true)"; } > "$destino" ;;`.
   - Agregar un test ra2c en `copilot-contexto.bats`: `printf '?? solo.csv\n' > "$STATE/status.txt"; run copilot_context; [ "$status" -eq 0 ]; grep -qxF '# Copilot: 1 archivos sin rastrear omitidos' "$CTX/.architect-state/status.txt"; run -1 grep -qF 'solo.csv' "$CTX/.architect-state/status.txt"`.
   - Sumarlo al filtro de la verificación roja y verde (`^ra2[bc]:`) y llevar el «ocho tests» del criterio verde a nueve.

4. **El humo de MiniMax queda ambiguo.**
   - «Lo mismo sin el `env -u`…» no dice qué cuenta usar ni qué hacer con `--model sonnet`.
   - **Corrección:** escribir el comando completo: `cd /tmp && out="$(timeout 120 claude-switch minimax -p "Responde solo: OK" --permission-mode dontAsk --add-dir /tmp --settings "<misma ruta>" --tools "Read,Glob" --allowedTools Glob --disallowedTools "<las 24>" --strict-mcp-config --max-turns 1 2>&1)"; rc=$?`, con la cuenta por defecto (sin fijar `MINIMAX_KEY_FILE`).
   - Además, `--settings` debe apuntar al `denegar-sensibles.json` del worktree (`$PWD/skills/minimax-con-arquitecto-claude/scripts/denegar-sensibles.json`, con la ruta resuelta antes del `cd /tmp`), no al de `$HOME/.claude`, que puede ser otro checkout.

CRITICA: OBJECIONES
