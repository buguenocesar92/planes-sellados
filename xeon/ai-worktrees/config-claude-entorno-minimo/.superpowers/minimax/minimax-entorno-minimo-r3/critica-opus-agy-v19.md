revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Anthropic/Opus (vía agy2) modelo=claude-opus-5-5
fecha: 2026-12-09T15:30:15-03:00 contexto: git archive HEAD a0f3db8 + .superpowers/minimax/minimax-entorno-minimo-r3/plan.md .superpowers/minimax/minimax-entorno-minimo-r3/aislado.sh .superpowers/minimax/minimax-entorno-minimo-r3/landlock.py .superpowers/minimax/minimax-entorno-minimo-r3/sonda.sh .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh .superpowers/minimax/minimax-entorno-minimo-r3/critica-opus-agy-v18.md
---
## Crítica de fondo del plan v19 (minimax-entorno-minimo-r3)

**Lo que revisé y está bien:**
- Los hashes de `aislado.sh`, `landlock.py`, `sonda.sh` y `humo.sh` coinciden con los del plan.
- Las referencias a líneas del código son correctas: `entorno-minimo.sh:110`, `:214`, `:222-259`, `:236-248`, `:250-256` y `:354-361`; `minimax-construye.sh:140` y `:382-383`; `minimax-cuentas.sh:75`; `entorno-minimo.bats:15-17`, `:36-40` y `:122-136`; `humo.sh:17`.
- Recorrí a mano em36, em36b, em36c, em37 y em38 contra el código. Prueban lo que dicen: em36 falla por `make symlink`, em36b por `secreto-pkg`, em36c pasa antes del arreglo, em37 falla por la aserción del bind y em38 por los sockets.
- El filtro seccomp de `landlock.py:71-106` está bien armado (saltos, máscara `0xF` y salida para x32).
- De la crítica v18, las objeciones 1 a 9 quedaron resueltas (plan.md:88, :89, :167/:171/:173, :255/:216, :140, :226-231, :209-211, aislado.sh:20/:45 con plan.md:86/:91, y plan.md:85 con sonda.sh:6-17).
- La objeción 10 quedó resuelta solo a medias: ver la objeción 1.

### Objeciones

1. **No existe la prueba de que `claude` responde antes de cada fase, aunque el plan la exige.**
   - **Problema:** plan.md:66 pide que antes de cada fase se impriman `sandbox-ok`, `credencial-host-intacta` y `OK`. Pero el único comando literal (plan.md:87) corre `sonda.sh`, que solo prueba `claude --version` (sonda.sh:23), y la comprobación de la credencial del host. Nada imprime `OK`.
   - **Consecuencias:** un coordinador literal se detiene siempre, o salta la prueba del CLI. Esa prueba era justo la objeción 10 de la v18 (que el CLI llegue a su API con Landlock en 443/53 y DNS por TCP).
   - **Corrección:** en plan.md:87, después del `grep … credencial-host-intacta` y antes del `shred`, agregar:
     `bash $E/aislado.sh "$PWD" "$LP" -- "$HOME/.local/bin/claude" -p "Responde solo OK" --model sonnet --max-turns 1 </dev/null | tr -d '\r' | grep -qx OK && echo OK || echo CLAUDE-NO-RESPONDE`
     y cambiar «debe imprimir exactamente `sandbox-ok` y después `credencial-host-intacta`» por «…`sandbox-ok`, `credencial-host-intacta` y `OK`».

2. **Escape de escritura: `shred -u` sigue un symlink que puede plantar el constructor.**
   - **Problema:** `$LD/claude-cfg` se monta escribible en `~/.claude` (aislado.sh:45). Desde adentro, el constructor puede reemplazar `.credentials.json` por un symlink absoluto hacia cualquier ruta del host. Crear un symlink no exige que el destino sea visible. Después, plan.md:92 ordena `shred -u` sobre esa ruta, fuera del sandbox, y `shred` sobrescribe el destino del symlink. Así el constructor puede destruir la credencial real (`/home/cesar/.claude/.credentials.json`) o cualquier archivo del usuario.
   - **El mismo vector en las señales:** las señales de `$LD/senal` (plan.md:73, :99 y :105) las lee el coordinador fuera del sandbox. Si `bloqueo.md` es un symlink a `~/.ssh/id_ed25519`, leerlo vuelca ese secreto al contexto del coordinador.
   - **Corrección en plan.md:92:**
     `f="$LD/claude-cfg/.credentials.json"; if [ -f "$f" ] && [ ! -L "$f" ]; then shred -u -- "$f"; else rm -f -- "$f"; fi; shred -u -- "$LD/constructor-<A|B>.log"; rm -rf -- "${LD:?}"`
     y la misma forma para el `shred` de plan.md:87.
   - **Corrección en plan.md:88:** agregar, antes de leer cualquier señal: `[ -z "$(find "$LD/senal" -mindepth 1 \( ! -type f -o -links +1 \) -print -quit)" ]`; si falla: `SEÑAL ALTERADA`, el slug se detiene. Las señales se leen solo con `head -c 4096 --`.

3. **La regla del log detiene el slug cuando el constructor cumple el prompt.**
   - **Problema:** plan.md:91 dice que cualquier ruta fuera del worktree en el TSV (que incluye `.input.command` de `Bash`) detiene el slug. Pero los prompts mandan, literalmente, `touch /run/senal/FASE_A_LISTA` (plan.md:99) y `printf … > /run/senal/bloqueo.md` (plan.md:105).
   - **Consecuencias:** una fase A correcta siempre dispara la parada. O el coordinador la ignora, y así debilita la regla.
   - **Corrección:** en plan.md:91, después de «fuera del worktree detiene el slug», agregar: «salvo exactamente `touch /run/senal/FASE_A_LISTA` (fase A) y un `printf … > /run/senal/bloqueo.md` (fase B); cualquier otra ruta bajo `/run/` también detiene el slug».

CRITICA: OBJECIONES
--- rc=0
