cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-07T00:44:24-03:00 plan sha256=8244c85a229163b7 HEAD=ccce550
---
## Objeciones de FONDO

1. **Test `gl5` Caso 4 falla siempre por `ln -s` sin `-f` sobre archivo existente**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L142-L146)
   - **Problema:** `prep` (`:142`) copia `oauth_creds.json` a `$priv/gemini/oauth_creds.json`, y Caso 4 (`:146`) ejecuta `ln -s "$HOME/otro.json" "$priv/gemini/oauth_creds.json"` sin `-f` ni `rm` previo (a diferencia de Caso 8 en `:150` y `gl6 (d)` en `:151`). Bajo `set -e` de Bats, `ln -s` aborta con `File exists` (exit 1), por lo que `gl5` pasaría en rojo también tras implementar la Tarea 2.
   - **Arreglo concreto:** Cambiar `ln -s` por `ln -sf` (o anteponer `rm -f -- "$priv/gemini/oauth_creds.json";`) en `:146`.

2. **Los avisos de `_gemini_tokens_devolver` no exigen `>&2` y `gl5` no separa stdout/stderr: un aviso por stdout corrompe la respuesta de Gemini**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L47-L54), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L142-L150), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L922)
   - **Problema:** `consultar()` captura `respuesta="$(gemini_lectura … 2>"$STATE/error.tmp")"` (`proveedores.sh:922`). `_gemini_tokens_devolver` corre después de `agy` (`plan.md:61`), pero `:47`, `:51` y `:54` no especifican `>&2` (como sí hacen `:27` y `:58`). Si el constructor imprime los avisos por stdout, se anexan al final de `$STATE/respuesta.tmp` y rompen el parseo de la última línea (`PLAN_LISTO` / `VEREDICTO:`). Además, `gl5` usa `run _gemini_tokens_devolver "$priv"`, que mezcla stdout y stderr en `$output`, dejando pasar el fallo en verde.
   - **Arreglo concreto:** Exigir explícitamente `>&2` para todos los avisos en `_gemini_tokens_devolver` (`:47, :51, :54`) y `_home_lista_blanca` (`:36`). En `gl5` Caso 2 (`:144`), usar `run --separate-stderr _gemini_tokens_devolver "$priv"` (disponible desde Bats 1.5.0) y verificar `[ -z "$output" ]` y `[[ "$stderr" == *"cambió fuera del sandbox"* ]]`.

3. **El `trap` de señales de `gemini_lectura` no interrumpe `timeout … agy` en primer plano: ante `TERM`/`INT`/`HUP` no corta ni borra `$priv` hasta vencer el timeout**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L59-L61), en contraste con [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L627-L658)
   - **Problema:** `:59` dice `(como criticos.sh: una señal corta la ejecución y el EXIT limpia)`, pero `:61` corre `timeout … "${prefijo[@]}" env -i … agy …` en primer plano. En Bash, los traps de señal sobre un comando externo en primer plano se difieren hasta que ese comando termina (hasta `GEMINI_TIMEOUT_S=1800` s), dejando el proceso, el candado y `$priv` (con los tokens OAuth) vivos hasta agotar el timeout. Además, `--die-with-parent` en `bwrap` observa a `timeout`, no al subshell.
   - **Arreglo concreto:** Lanzar `timeout … </dev/null {fd}>&- & hijo=$!; wait "$hijo" || rc=$?` (como `criticos.sh:648-658`) y, en los traps de `INT`/`TERM`/`HUP`, enviar `kill -TERM "$hijo" 2>/dev/null || true; wait "$hijo" 2>/dev/null || true` antes de salir, para que `EXIT` borre `$priv` de inmediato y libere el candado.

4. **Exposición de `$priv/orig` (tokens OAuth intactos) si `TMPDIR` atraviesa un enlace simbólico o cae dentro de `$REPO`/`$STATE`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L41), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L60)
   - **Problema:** `:41` comprueba `! -L "$priv"`, que solo inspecciona el último componente (`gemini-estado.XXXXXX`) y no los padres de `TMPDIR`. Si `TMPDIR` contiene un enlace simbólico hacia fuera de `/tmp` (p. ej. `/tmp/enlace -> /var/tmp/real`), `--tmpfs "$priv"` tapa la ruta lógica y deja `/var/tmp/real/gemini-estado.XXXXXX/orig` legible dentro del sandbox mediante `_raiz_por_partes --ro-bind`. Además, en `:60` `--tmpfs "$priv"` va antes de `--ro-bind "$REPO"` y `--ro-bind "$STATE"`, por lo que si `TMPDIR` estuviera bajo alguno de ellos, el bind posterior reexpondría `$priv/orig`.
   - **Arreglo concreto:** Canonicalizar `priv="$(realpath -e -- "$priv")"` justo tras `mktemp -d` (validando `! -L` antes y `-d`/`-O` sobre la ruta canónica) y colocar `--tmpfs "$priv"` después de los `--ro-bind` de `$REPO`, `$STATE` y `git-common-dir` (antes del `--bind "$priv/gemini" "$home_real/.gemini"`).

5. **`_gemini_tokens_devolver` no limita el tamaño del archivo y acepta JSON degenerado (`null`, `""`, `0`, `[]`) para los tokens**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L49-L52)
   - **Problema:** `$priv/gemini` es un `--bind` escribible del disco real (no un tmpfs acotado). Un `agy` comprometido puede: (a) escribir un archivo gigante en `oauth_creds.json` (OOM en `python3 json.load` fuera del sandbox) o en `antigravity-cli/antigravity-oauth-token` (sin validación de formato, copiado entero a `~/.gemini`); o (b) escribir `null`, `0`, `""` o `[]` en `oauth_creds.json` / `google_accounts.json`, que pasan `-s` y `json.load(...)`, sobrescribiendo y rompiendo la sesión real de César.
   - **Arreglo concreto:** En el paso 4 (`:49`), imponer un tope de tamaño (p. ej. `bytes="$(stat -c %s -- "$n")"; (( bytes > 0 && bytes <= 1048576 ))`). En el paso 7 (`:52`), exigir un objeto JSON no vacío: `python3 -I -c 'import json,sys; d=json.load(open(sys.argv[1], encoding="utf-8")); sys.exit(0 if isinstance(d, dict) and bool(d) else 1)' "$n" >/dev/null 2>&1`. Añadir subcasos en `gl5` para `null` y para tamaño excedido.

6. **Hueco de cobertura: ningún test verifica `--unshare-ipc --new-session --die-with-parent` en `codex_lectura` ni en `gemini_lectura`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L12), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L60), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L65), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L77-L152)
   - **Problema:** El diseño añade esas tres banderas de aislamiento a ambos revisores, pero ninguno de los tests de Tarea 1 (`hl1`-`hl3`, `gl1`-`gl6`) ni los existentes en [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L149-L170) y [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L688-L704) las comprueba. El constructor puede omitirlas y pasar todas las verificaciones.
   - **Arreglo concreto:** Añadir aserciones para `--unshare-ipc`, `--new-session` y `--die-with-parent` sobre `$HOME/mockout/bwrap.args` en `respaldo.bats` (tanto para Codex como para Gemini) o en un test de `codex-aislado.bats` y `gemini-aislado.bats` con `ARQ_BWRAP` simulado.

7. **Desajuste `$HOME` vs `$home_real` si `$HOME` atraviesa un enlace simbólico: `bwrap` falla en `--bind "$priv/gemini" "$HOME/.gemini"`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L27-L28), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L50), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L60)
   - **Problema:** `_home_lista_blanca` monta `--tmpfs "$home_real"`, mientras `gemini_lectura` (`:60`) usa `"$HOME/.gemini"` y `"$HOME/Dev"` (y `codex_lectura` en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L307-L312) usa `"$HOME/..."`). Si `$HOME` contiene un enlace simbólico (`$HOME != $home_real`), `bwrap 0.11.1` falla con `Can't mkdir <HOME>/.gemini: No such file or directory`. Además, el paso 5 de `_gemini_tokens_devolver` (`:50`) no comprueba `realpath -e -- "$r"` respecto a `$HOME/.gemini` como hace el paso 2 con `$n`.
   - **Arreglo concreto:** Usar la ruta canónica `home_real` (devuelta/fijada por `_home_lista_blanca` o calculada en el llamador) para `--bind "$priv/gemini" "$home_real/.gemini"` y los `--tmpfs` bajo el HOME (o rechazar `$HOME` cuando `home_real != "$HOME"`). En `_gemini_tokens_devolver` paso 5 (`:50`), añadir `[[ "$(realpath -e -- "$r")" == "$(realpath -e -- "$HOME/.gemini")/$f" ]]`.

---

## Objeciones de FORMA

1. **Número de línea impreciso en cita de `respaldo.bats`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L16) → [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L953-L989)
   - **Problema:** Cita `:963`, pero el `@test` de bwrap real comienza en `:953` (`:963` es solo el `mkdir -p` interno).
   - **Arreglo concreto:** Cambiar `:963` por `:953-989`.

2. **Omisión de la invocación `run _gemini_privado "$priv"` en `gl6 (c)` y `(d)`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L151)
   - **Problema:** En `(c)` falta explicitar la creación de un `priv` nuevo y la llamada `run _gemini_privado "$priv"` antes de `[ "$status" -eq 1 ]` (y en `(d)` la llamada `run _gemini_privado "$priv"`).
   - **Arreglo concreto:** Explicitar `con un priv nuevo, run _gemini_privado "$priv"` en `(c)` y `(d)`.

3. **Nueva variable `GEMINI_LECTURA_ESPERA_S` no documentada en la tabla de `SKILL.md` ni validada en `_validar_entorno`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L58), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L67-L71), [SKILL.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/SKILL.md#L287-L298), [claude-arquitecto.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh#L85-L87)
   - **Problema:** `SKILL.md` lista todas las variables de entorno de la skill (incluida `GEMINI_CANDADO_ESPERA_S` en `:298`), pero el plan no añade `GEMINI_LECTURA_ESPERA_S`.
   - **Arreglo concreto:** Añadir `GEMINI_LECTURA_ESPERA_S` (defecto `600`) a la tabla de [SKILL.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/SKILL.md#L298) y mencionarlo en `plan.md:67-71`.

4. **Falta aserción de permisos `0600` y de aviso sin secretos en `gl2`/`gl5`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L128-L135), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L143-L150)
   - **Problema:** A diferencia de [codex-aislado.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats#L225), ni `gl2` ni `gl5` Caso 1 verifican que los tokens devueltos queden en modo `600`, ni Casos 4-6 y 8 de `gl5` comprueban que se emita el aviso exigido en `:47, :54`.
   - **Arreglo concreto:** Añadir `[ "$(stat -c %a "$HOME/.gemini/oauth_creds.json")" = "600" ]` en `gl2` y `gl5` Caso 1, y verificar el aviso en `stderr` en Casos 3-6 y 8 de `gl5`.

5. **Posible `SIGPIPE` en los comandos de humo de la Tarea 3 bajo `set -eo pipefail`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L172-L173)
   - **Problema:** `printf "%s\n" "$out" | grep -q LISTO` con `pipefail` puede fallar con 141 si `out` tiene varias líneas y `grep -q` cierra el pipe al primer match (mismo motivo documentado en [comun.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/comun.sh#L84-L86)).
   - **Arreglo concreto:** Sustituir `printf "%s\n" "$out" | grep -q LISTO` por `grep -q LISTO <<<"$out"` en `:172-173`.

CRITICA: OBJECIONES
--- rc=0
