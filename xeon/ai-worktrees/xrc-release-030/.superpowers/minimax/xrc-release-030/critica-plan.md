Revisé el plan contra el código de `f30621c`. Las referencias están bien: `cd-desplegar.sh:94-117`, `config.py:48-49`, `ci.yml:64-76`, `README.md:223-226,250-252`, `test_cd_units.py:14-19`.

Seguí a mano cada test nuevo de la Tarea 2 contra el fixture `env` (`tests/test_cd.py:21-51`). En el fixture, la copia queda en `c1` con `origin/main`=`c1`, así que la guarda deja pasar la copia limpia. Los 6 tests seleccionados fallan antes del cambio y pasan después, y los existentes de `:170-247` no se rompen. La lógica del cambio está bien. Las objeciones son de ambigüedad, cobertura y orden:

1. **La documentación de la Tarea 2 no es opcional.** `README.md:223-226` sí describe la vigilancia («avisa una sola vez por episodio, reinstala y vuelve a mirar»), así que la condición «si la describen» se cumple siempre. `docs/operacion.md` no describe la vigilancia.
   - **Corrección:** «Se añade a `README.md:223-226` la frase: "Si la copia tiene cambios sin commitear, no está en `main` o va por delante de `origin/main`, no reinstala: avisa una vez y sale con error". `docs/operacion.md` no se toca por la vigilancia.»

2. **El comando de commit con `[README.md|docs/operacion.md si se tocaron]` es ambiguo.** Un constructor literal puede copiar los corchetes o meter el script en el commit rojo.
   - **Corrección:** escribir los dos comandos exactos:
     - Rojo: `git commit --only -m "…" -- tests/test_cd.py`
     - Verde: `git commit --only -m "…" -- scripts/cd-desplegar.sh README.md` (más `docs/operacion.md` si se acepta la objeción 3).

3. **`docs/operacion.md:22-24` dice algo falso en v0.3.0.** Dice que el arreglo del venv «está en la rama `feature/rc-venv-python`, **sin fusionar** (espera CI)», pero el PR #3 ya está en `develop`. Ni el criterio ni la verificación de la Tarea 4 lo detectan, porque solo buscan secretos y raíces.
   - **Corrección:** en la Tarea 4, añadir el criterio «`docs/operacion.md` no da por pendiente nada que el release ya incluye» y la verificación `! grep -q 'sin fusionar' docs/operacion.md`. Reescribir esas líneas («fusionado en v0.3.0») dentro del commit verde de la Tarea 2, en la misma rama `fix/xrc-cd-guarda-reinstalar`.

4. **La verificación roja acepta cualquier salida ≠0.** También pasaría con un error de colección (`NameError`, `SyntaxError`, `fixture not found`) sin que ningún test haya fallado por la razón correcta.
   - **Corrección:** `out=$(mktemp); uv run pytest -q -p no:cacheprovider tests/test_cd.py -k "no_reinstala or se_rearma or limpia_marcador_copia" >"$out"; cat "$out"; grep -qE '^6 failed' "$out" && ! grep -qiE '\berror' "$out"`. Son 6 tests: 4 `no_reinstala`, más `se_rearma`, más `limpia_marcador_copia`.

5. **El escaneo de secretos de la Tarea 4 no cubre el texto nuevo.** El rango fijo `69497aa..f30621c` deja fuera lo que la Tarea 2 añade al README (y a `docs/operacion.md` si se acepta la objeción 3).
   - **Corrección:** en el paso 1 del Cierre B, correr la misma verificación de la Tarea 4 con el rango `69497aa.."$D"`.

6. **El orden del Cierre A está desordenado (`plan.md:233-235`).** Dice «PR a develop y `gh pr merge`» antes de «Push … y PR a develop con `gh pr create`», y el mensaje de commit queda como «…». Hay que escribirlo en orden:
   - (4a) `git commit -m "Deja de versionar .superpowers: los planes no se versionan"`
   - (4b) `git push -u origin chore/release-030-limpieza`
   - (4c) `gh pr create -R buguenocesar92/xeon-rc-orchestrator --base develop --head chore/release-030-limpieza --title "…" --body "…"`
   - (4d) `gh pr merge <N> … --merge --match-head-commit "$(git rev-parse HEAD)"`
   - (4e) correr la aceptación.

7. **El plan no dice cómo forzar a Opus como revisor.** El objetivo y el Cierre B exigen «revisor opus», pero la cadena vigente (`~/.claude/CLAUDE.md`, paso 4) empieza por Copilot. Con esa cadena, `revisar` podría salir 0 aprobado por Copilot y el Cierre B no tendría cómo saber si cumple.
   - **Corrección:** indicar el comando exacto, `ARQUITECTO_CADENA=claude,claude-api bash $S/claude-arquitecto.sh revisar xrc-release-030`, y exigir que el informe nombre la casa y el modelo que aprobó. Si no fue Claude/Opus, no se pasa al Cierre B.

8. **Falta anotar un efecto de que la guarda vaya antes del `fetch` (`:120`).** Mientras la guarda corta, `refs/remotes/origin/main` no se actualiza, y la decisión «por delante de origin/main» se toma con la ref que trajo la última corrida que llegó al fetch. Si la copia no tiene esa ref (clon parcial), `merge-base` falla y la guarda bloquea para siempre. Es un fallo cerrado, aceptable, pero el plan solo lista «unidad en failed».
   - **Corrección:** añadir a «Efecto aceptado» que «la ref usada es la del último fetch; sin `refs/remotes/origin/main` la copia nunca se reinstala sola».

9. **La verificación de la Tarea 3 y la final no explican un fallo por falta de `tmux`.** En la Tarea 3, `command -v tmux >/dev/null && …` sale 1 sin decir nada si falta `tmux`, y en `verificacion.txt` queda indistinguible de un test rojo.
   - **Corrección:** `command -v tmux >/dev/null || { echo 'falta tmux'; false; } && …`, igual que ya hace la verificación final.

CRITICA: OBJECIONES
