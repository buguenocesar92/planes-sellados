cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-07T00:57:13-03:00 plan sha256=cf38b4558a956531 HEAD=b8d216e
---
Todas las referencias `archivo:línea` del plan ([plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md)) coinciden con `HEAD` (`b8d216e`) en [bin/carga-segura](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/carga-segura) y [bin/instalar.sh](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/instalar.sh), todas las tareas tienen comandos de verificación y no hay dependencias rotas entre Tarea 1 y Tarea 2. Sin embargo, hay objeciones de fondo que rompen la verificación final o dejan sin cubrir requisitos funcionales y de seguridad.

### Objeciones de FONDO

1. **La Verificación final siempre falla en rojo en `test-copilot-worker-entidad.sh`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L104) y [bin/tests/test-copilot-worker-entidad.sh](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/tests/test-copilot-worker-entidad.sh#L16-L17).
   - **Problema:** `verificar.sh` ejecuta `for t in bin/tests/test-*.sh; do bash "$t" || exit 1; done` desde la raíz del repo, pasando `$0` relativo (`bin/tests/test-copilot-worker-entidad.sh`). En `test-copilot-worker-entidad.sh:16-17`, `cd "$2"` cambia a `/tmp/.../wt/...` antes de evaluar `${CW_BIN:-$(cd "$(dirname "$0")/.." && pwd)/copilot-worker}`, por lo que `cd bin/tests/..` falla e intenta ejecutar `/copilot-worker` (comprobado en `HEAD`: 6/6 fallos, `rc=6`).
   - **Arreglo concreto:** Pasar `CW_BIN` y `CARGA_BIN` (como hace [bin/instalar.sh](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/instalar.sh#L12-L14)) o invocar con ruta absoluta:
     ```bash
     bash $S/verificar.sh carga-segura-prioridad final 'for t in "$PWD"/bin/tests/test-*.sh; do CW_BIN="$PWD/bin/copilot-worker" CARGA_BIN="$PWD/bin/carga-segura" bash "$t" || exit 1; done'
     ```

2. **`p17` ("directorio y entradas que no son propios") no prueba `-O` en `cs_cede` ni ejercita el filtro de dotfiles**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L27-L28) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L70).
   - **Problema:** El Diseño exige que `cs_cede` verifique propiedad (`-O`) en `<dir>` y en cada entrada `$e`, y que ignore nombres que empiezan con `.`. Pero todos los archivos/symlinks de `p17` pertenecen al usuario actual (`-O` siempre es verdadero) y ningún otro test comprueba `-O` en `bin/carga-segura-prioridad.bash`; si el constructor omite `-O` por completo en `cs_cede`, toda la suite pasa en verde. Además, sin `dotglob` activo, `"$dir"/*` nunca expande `.tmp.abc`, de modo que `p17` tampoco detecta la ausencia de filtro explícito para `.*`.
   - **Arreglo concreto:** En `p17`:
     - Ejecutar el caso sobre `$T/esp7` en subshell con `dotglob` activo (`(shopt -s dotglob; ! cs_cede "$T/esp7" cz-yo-999999 3)`) para obligar al filtro explícito de nombres `.*`.
     - Comprobar en `declare -f cs_cede` (o en `bin/carga-segura-prioridad.bash`, igual que `p7` hace con `bin/carga-segura`) que existen las guardas `-O` tanto para el directorio como para cada entrada (dado que sin root el test no puede hacer `chown` en `$T`).

3. **`p18` falla falsamente si el entorno hereda cualquier variable `CARGA_*` y tiene `wait` ambiguo con `sleep 30` en segundo plano**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L71).
   - **Problema:** `p18` exige que la entrada en `$E` calce con `^9 [0-9]+ 0$` (`ENDURECIDO=0`), pero lanza `CARGA_PRIORIDAD=9 timeout -s TERM 8 bash "$R/bin/carga-segura" ...` sin limpiar variables `CARGA_*` heredadas del entorno. Si el invocador (o `instalar.sh`) tiene exportado cualquiera de los 10 frenos de arranque (`CARGA_MAX_TRABAJOS`, `CARGA_MIN_RAM_GB`, etc.), `ENDURECIDO` resulta `1` y `p18` falla en rojo. Además, `p18` tiene `sleep 30 >/dev/null 2>&1 & a=$!` corriendo a la vez y solo indica «y espera que termine»; un `wait` sin PID bloquearía 30 s esperando a `$a`.
   - **Arreglo concreto:** En `p18`, lanzar con `env -u CARGA_MAX_TRABAJOS -u CARGA_MAX_HOLGADO -u CARGA_MIN_RAM_GB -u CARGA_MAX_IO_PSI -u CARGA_MAX_MEM_PSI -u CARGA_MAX_LOAD -u CARGA_LOAD_HOLGADA -u CARGA_RAM_HOLGADA_GB -u CARGA_MIN_HOLGURA_GB -u CARGA_MIN_RAM_PRIORITARIO_GB CARGA_PRIORIDAD=9 timeout -s TERM 8 bash "$R/bin/carga-segura" ... & p=$!`, sondear mientras corre y esperar explícitamente con `wait "$p"`.

4. **Huecos en `p2b`, `p10`, `p11` y `p8` que permiten cumplir los tests sin cumplir el Diseño**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L56), [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L62), [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L64-L65).
   - **Problema:**
     - `p2b` solo prueba el límite de 100 líneas, no el tope de 64 KiB (`head -c 65536`) exigido en el Diseño ([plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L24)); omitir `head -c 65536` pasa todos los tests.
     - `p10` solo prueba `now-5401` y `now-10`; fijar la constante anti-inanición en `60` o `300`, o usar `> 5400` en lugar de `>= 5400`, pasa `p10` en verde.
     - `p11` solo prueba `mtime` de `-10 min` (600 s); fijar el vencimiento en `30 s` o `60 s` (menor o igual al `sleep 60` del bucle, borrando entradas vivas en producción) pasa `p11` en verde.
     - `p8` no verifica las definiciones de respaldo (`cs_endurecido() { echo 1; }`, `cs_debe_ceder() { return 1; }`, etc.) dentro del `if ! source`; un fallback incompleto o con `cs_endurecido() { echo 0; }` pasa `p8` y rompe la garantía de línea 88 («para que sin biblioteca nadie haga ceder»).
   - **Arreglo concreto:**
     - En `p2b`: añadir un archivo con una línea de `#` + 66 000 caracteres + `\n` + `1 ^portal` y exigir `cs_nivel portal-61` → `5`.
     - En `p10`: probar la frontera exacta `$((now-5399))` → sale 0 y `$((now-5400))` → sale 1.
     - En `p11`: añadir una entrada con `touch -d '-120 sec'` (≤ 180 s) y exigir que `cs_cede` salga 0 y la entrada siga existiendo.
     - En `p8`: exigir también `grep -qF 'cs_endurecido() { echo 1; }'` y `grep -qF 'cs_debe_ceder() { return 1; }'` (o los 6 fallbacks literales del Diseño) en `bin/carga-segura`.

### Objeciones de FORMA

1. **Orden de `trap EXIT` respecto a la primera escritura atómica y respecto a `T=...`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L45-L46) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L89).
   - **Problema:** En Tarea 2 (línea 89) se instala `trap 'rm -f "$ESPERANDO/$unidad"' EXIT` después de la primera escritura atómica (pequeña ventana donde una señal deja la entrada huérfana hasta el siguiente `cs_cede`). En Tarea 1 (líneas 45-46) el `trap ... "${T:?}" EXIT` se describe antes que `T="$(mktemp -d -p "$B")"`; si el constructor respeta ese orden y falla algo antes de asignar `T`, el trap dispara error por parámetro nulo.
   - **Arreglo concreto:** Instalar las trampas `EXIT`/`INT`/`TERM` de `bin/carga-segura` inmediatamente antes de la primera escritura atómica, y precisar en Tarea 1 que `T="$(mktemp -d -p "$B")"` se asigna antes de registrar el `trap EXIT`.

2. **Carga de prioridad antes del atajo de llamadas anidadas**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L88) y [bin/carga-segura](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/carga-segura#L108-L119).
   - **Problema:** Colocar la carga de biblioteca, `cs_nivel`, `cs_aviso_prioridad` y `mkdir -p "$ESPERANDO"` después de `:108` hace que una llamada anidada dentro de un scope `cz-*` registrado (que sale por `exec` en `:116` sin hacer fila) lea la biblioteca/config y pueda loguear avisos por un `CARGA_PRIORIDAD` heredado.
   - **Arreglo concreto:** Mover ese bloque después de `:118` (tras descartar llamadas anidadas registradas).

3. **Sub-check no discriminante en `p7` y caso de truncado faltante en `p16`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L61) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L69).
   - **Problema:** En `p7`, `grep -q 'esperando' "$R/bin/carga-segura"` ya pasa en `HEAD` porque la palabra existe en comentarios ([bin/carga-segura](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/carga-segura#L111) y [bin/carga-segura](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/carga-segura#L168)). En `p16`, `99999999999999999999` tiene solo 20 dígitos, por lo que nunca prueba el truncado a 40 caracteres exigido en línea 88 ni el caso `cs_aviso_prioridad 3 0`.
   - **Arreglo concreto:** Reemplazar `grep -q 'esperando'` en `p7` por `grep -qF 'ESPERANDO='`, y añadir en `p16` un valor de 50 nueves verificando truncado a 40 caracteres más `cs_aviso_prioridad 3 0`.

CRITICA: OBJECIONES
--- rc=0
