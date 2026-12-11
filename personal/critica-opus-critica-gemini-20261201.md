# Crítica post-arquitecto (Opus): plan `critica-gemini`

Plan: `/home/cesar/ai-worktrees/config-claude-critica-gemini/.superpowers/minimax/critica-gemini/plan.md`
Código contrastado: `skills/minimax-con-arquitecto-claude/` en 62dd3cb (worktree limpio). Solo lectura.

## Objeciones bloqueantes (seguridad)

1. **bwrap de Gemini sin `--unshare-pid`: `env -i` queda anulado.** El plan (Tarea 3, paso 1 de
   `_critico_gemini_args`, plan.md:261) arma `--proc /proc` sin espacio de PID propio. Así el procfs muestra
   los procesos del host, y con `kernel.yama.ptrace_scope=1` (comprobado en este host) eso solo limita
   `PTRACE_ATTACH`. `/proc/<pid>/environ` de cualquier proceso de `cesar` se puede leer, y ahí están los
   `ANTHROPIC_AUTH_TOKEN`, `GH_TOKEN`, etc. de las otras sesiones. El sandbox de Codex sí lo usa
   (`proveedores.sh:288`, `--unshare-pid`). **Corrección:** agregar
   `--unshare-pid --unshare-ipc --new-session --die-with-parent`, y en el bats t3 del bwrap
   `grep -qx -- --unshare-pid "$a"`.

2. **Montar `/run` entero expone sockets que dan root y credenciales.** `--ro-bind /run /run` (plan.md:254)
   no impide `connect()` a un socket Unix: el chequeo de solo lectura del kernel no se aplica a los sockets.
   En este host existen `/run/docker.sock` (`root:docker`, y `cesar` está en el grupo `docker`, o sea root
   en el host), `/run/user/1000/openssh_agent`, `gnupg/`, `keyring/` y `bus` (Secret Service). Una
   inyección de prompt hace `docker run -v /:/h` y sale del sandbox. **Corrección:** no montar `/run`. Basta
   montar lo que DNS necesita (`/run/systemd/resolve` si `/etc/resolv.conf` apunta ahí). Como mínimo, poner
   `--tmpfs /run/user` y `--ro-bind /dev/null /run/docker.sock`. Test: `! grep -qx /run/docker.sock` como
   destino visible, o `--tmpfs /run/user/$(id -u)` presente.

3. **`/home` en solo lectura entero: la «raíz mínima» no achica lo sensible.** Gemini corre con la cuenta
   personal y vería todo esto:
   - `~/ai-worktrees/*`: hay worktrees municipales, como `atencionvecino-*` y `_tmp-ferias-*`. Es una mezcla
     de entidades. El veto `_gemini_permitido` solo mira el repo en crítica, no lo que queda montado.
   - `~/.claude/projects` (transcripciones de todas las sesiones), `~/.copilot`, `~/.npmrc`,
     `~/.bash_history` y `~/.local/share/keyrings`.

   `_mascaras_secretos` (`proveedores.sh:144-187`) no cubre nada de eso, y solo `~/Dev` queda tapado.
   **Corrección:** `--tmpfs "$HOME"` y después volver a exponer solo lo necesario:
   - `--bind ~/.gemini`;
   - `--ro-bind ~/.local/bin/agy` (agy vive ahí);
   - el repo, el plan y el git-common-dir.

   Test: `grep -A1 -x -- --tmpfs "$a" | grep -qx -- "$HOME"`, y que ese tmpfs vaya antes del bind de
   `.gemini` y del repo.

4. **Veto municipal de Copilot evadible.** El paso 1 de la Tarea 2 (plan.md:219) confía solo en
   `_copilot_cuenta`. Esa función devuelve `COPILOT_CUENTA` explícita sin mirar la ruta
   (`proveedores.sh:713-720`). Con `COPILOT_CUENTA=buguenocesar92` exportada (es lo habitual en las sesiones
   personales, y el propio `setup` del bats la exporta) y un repo bajo `~/Dev/muni` o un worktree municipal en
   `~/ai-worktrees`, el plan y **todo el código rastreado de la lista blanca** salen a la cuenta Copilot
   personal. El test t3 municipal (plan.md:511-525) hace `unset COPILOT_CUENTA` y por eso no lo detecta.
   **Corrección:** antes de `_copilot_cuenta`, aplicar el mismo veto de procedencia de `_gemini_permitido`
   (ruta, repo real y remoto), con `ARQ_GEMINI_MUNI` forzado a 0 como hace `deepseek.sh:39-43`. Agregar el
   test «`COPILOT_CUENTA=buguenocesar92` + `nuevo_repo "$HOME/Dev/muni/sistema"` → copilot-worker 0 llamadas».

5. **El marcador de datos de cliente falla abierto.** La ERE es exacta, anclada y dentro del toggle de fences
   (plan.md:144-146). Cualquier variante manda los datos a DeepSeek, Copilot y Gemini:
   - `### Datos de cliente: sí`;
   - `**Datos de cliente:** sí`;
   - `## Datos de cliente: Sí.` o `## Datos de cliente: sí (RUT)`;
   - `## Datos del cliente: sí`;
   - un bloque abierto con `~~~` o con 4 backticks, o un fence sin cerrar más arriba, que deja el marcador
     «dentro» del bloque.

   El test t2 «el marcador dentro de un bloque de código no cuenta» (plan.md:589-595) consagra justamente
   ese fallo abierto. En un mecanismo de privacidad (Ley 21.719) el error tiene que caer del lado cerrado.
   **Corrección:** buscar sin distinguir mayúsculas `datos (de|del) cliente[*_ ]*:[*_ ]*s[ií]` en cualquier
   parte del plan, fences incluidos, o bien exigir un `## Datos de cliente: no` explícito para habilitar a los
   críticos externos. Invertir el test t2 en consecuencia.

## Objeciones no bloqueantes por sí solas

6. **El diagnóstico de Copilot es engañoso.** plan.md:227 dice que `copilot_context` «solo ve el plan nuevo».
   En realidad la etapa 1 (`proveedores.sh:653-683`) copia todo el código rastreado de la lista blanca del
   repo. Además, `_copilot_redactar` solo redacta RUT y correo, no nombres, teléfonos ni direcciones del texto
   del plan. Hay que dejarlo escrito, porque el marcador del punto 5 es la única defensa para esos datos.
7. **`~/.gemini` es escribible desde un agy que lee código del repo, que puede traer inyección.** Puede
   plantar una configuración (servidores MCP o hooks) que se ejecute **fuera** del sandbox la próxima vez que
   César use agy de forma interactiva. Conviene montar `.gemini` en una copia privada temporal, o al menos
   anotarlo como riesgo aceptado.
8. **Falta probar el orden de las máscaras.** Ningún test crea `$REPO/.env` ni comprueba que
   `--ro-bind /dev/null $REPO/.env` vaya **después** de `--ro-bind $REPO $REPO`. Si el constructor invierte el
   orden, el `.env` queda visible y la suite sigue verde. Por otra parte, la comparación de líneas `$HOME/Dev`
   contra `$REPO` (plan.md:621) es casi trivial: en el test `REPO=$T/repo` no está bajo `$HOME/Dev`.
9. **Hueco para el constructor: `criticos.bats` «tal cual» no se verifica.** Puede debilitar aserciones y
   nada lo detecta salvo la lectura del revisor. Hay que agregar a la verificación de la Tarea 1, por
   `verificar.sh`, un `diff` entre el bloque ```` ```bash ```` del plan (plan.md:321-748) y
   `tests/criticos.bats`. El `git diff --stat main...HEAD` de la verificación final (plan.md:756) tampoco pasa
   por `verificar.sh`, así que la compuerta no lo registra.
10. **`rc` y `hubo_error` locales.** Los manejadores tienen que declarar `local rc=0 hubo_error=0` y poner
    `rc=0` al inicio de cada iteración de modelo en `_critico_gemini`. Si no, el `rc=3` del modelo 1 se
    arrastra al modelo 2, o al `rc` de `criticar_plan`. Hoy lo atrapa el test «neon con cuota → carbon», pero
    el plan no lo exige.
11. **La verificación de la Tarea 4 es trivial**: tres `grep -q` que se cumplen con una línea suelta. Es
    aceptable para documentación.

## Referencias archivo:línea que no calzan

- El toggle de fences de `sellar_plan` está en `claude-arquitecto.sh:697`, no en `:705-708` (plan.md:146).
- `source "$SCRIPT_DIR/deepseek.sh"` está en `claude-arquitecto.sh:39`, no en `:40` (plan.md:188).
- El enfriamiento de copilot por rc 3 está en `proveedores.sh:998`, no en `:1000-1005` (plan.md:50).
- El resto calza: sellar en 1302, criticar en 1322, ROL en 678, PROHIBIDO en 626, el bucle de `minimax_plan`
  en 766-767, `claude_nativo` en 53, `_mascaras_secretos` en 144, `_raiz_por_partes` en 193,
  `_gemini_permitido` en 373, `_entorno_agy` en 418, `gemini_lectura` en 434, la lista blanca en 531,
  `copilot_context` en 633 (685/703), `_copilot_cuenta` en 713, `copilot_lectura` en 733 y la clave en 973.

## Lo que está bien

- **Parser del veredicto:** reutiliza `_deepseek_veredicto` (`deepseek.sh:115-126`). Solo cuenta la última
  línea no vacía, exacta tras quitar adornos. Un texto extra después del veredicto, o en la misma línea,
  falla cerrado como objeción. El test «SIN_OBJECIONES seguido de objeciones» lo cubre.
- **`env -i`:** la lista blanca de `_entorno_agy` y su test t3 son correctos, salvo el punto 1, que los anula
  vía `/proc`.
- **Bwrap:** nunca hay `--ro-bind / /`, el repo y el plan van en solo lectura y el estado global queda tapado.
- **DeepSeek:** conserva su propio veto municipal.
- **Tareas:** todas tienen comando de verificación, en rojo y en verde.

CRITICA: OBJECIONES
