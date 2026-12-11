cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-07T05:06:26-03:00 plan sha256=dc843a59bec38c8c HEAD=b8d216e
---
Verificadas todas las referencias `archivo:línea` contra [bin/carga-segura](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/carga-segura), [bin/instalar.sh](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/instalar.sh), [bin/tests/test-carga-segura-uso.sh](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/tests/test-carga-segura-uso.sh) y [bin/tests/test-copilot-worker-entidad.sh](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/bin/tests/test-copilot-worker-entidad.sh): coinciden en líneas y comandos base (`b8d216e`, `bash 5.3.9`, `shellcheck 0.11.0`), y todas las tareas tienen verificación. Se encontraron las siguientes objeciones en [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md):

### FONDO

1. **`p3` y `p16` no prueban el fallo octal (`08`/`09`), dejando pasar implementaciones que incumplen "sin interpretar octal"**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L58) (`p3`), [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L70) (`p16`), respecto de [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L87).
   - **Problema:** Ambos tests solo prueban `07` (más `0` y `000`). En bash `07` es un octal válido (`$((07)) == 7`), mientras `08` y `09` fallan con error aritmético (`valor demasiado grande para la base`). Un constructor que omita quitar ceros a la izquierda y evalúe `$((val))` o `(( val > 9 ))` pasa `p3` y `p16` en verde, pero `CARGA_PRIORIDAD=08` o `09` falla en producción con error en stderr y salida rota.
   - **Arreglo concreto:** Agregar en `p3` (`plan.md:58`) los casos `3 08` → `8` y `3 09` → `9`, y en `p16` (`plan.md:70`) el caso `cs_aviso_prioridad 8 08` → vacío (todos exigiendo stderr vacío).

2. **`p17` ofrece una disyunción rota para la guarda `-O` que o falla en rojo contra el Diseño o deja pasar una guarda faltante**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L71) (`p17`), frente a [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L27-L28).
   - **Problema:** `p17` indica comprobar ``declare -f cs_cede | grep -qF -- '! -O'`` **o** `[ "$(declare -f cs_cede | grep -oE -- '-O ' | wc -l)" -ge 2 ]`.
     - Si el constructor de la Tarea 1 elige la primera opción (`grep -qF -- '! -O'`) y el de la Tarea 2 implementa la guarda positiva del Diseño (`[[ -d $dir && ! -L $dir && -O $dir ]]` y `[[ -f $e && ! -L $e && -O $e ]]`, líneas 27-28), **`p17` falla en rojo** con código correcto.
     - Si el constructor de la Tarea 1 codifica el `||` entre ambas, una implementación que compruebe `! -O $dir` y **omita** `-O` sobre cada entrada `$e` **pasa en verde**.
   - **Arreglo concreto:** Eliminar la alternativa `declare -f cs_cede | grep -qF -- '! -O' o` en `plan.md:71` y exigir únicamente `[ "$(declare -f cs_cede | grep -oE -- '-O ' | wc -l)" -ge 2 ]` (cubre tanto `-O` como `! -O` y verifica ambas guardas: directorio y entrada).

3. **Contradicción y orden no especificado en `cs_cede` entre "no borrar formato inválido" y "borrar entradas no vivas" (no cubierto por `p6`)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L31-L32), [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L61) (`p6`) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L87).
   - **Problema:** La línea 31 ordena no borrar archivos cuyo contenido no calza con `^[1-9] [0-9]{1,12} [01]$`, mientras la línea 32 ordena borrar al recorrer las entradas cuyo PID no calce con `^[1-9][0-9]*$`, esté muerto o tenga mtime > 180 s, sin definir precedencia. `p6` solo verifica la preservación sobre `cz-raro-$$` (PID **vivo** y mtime fresco). Si el constructor evalúa PID/mtime antes que el contenido, cualquier archivo regular ajeno a la fila (p. ej. `notas.txt`, `cz-raro-999999` o `cz-raro-$$` tras 180 s) será borrado con `rm -f`, contradiciendo la línea 31 y haciendo destructiva cualquier llamada a `cs_cede` sobre un directorio propio equivocado.
   - **Arreglo concreto:**
     - En `plan.md:31-33` y `plan.md:87`, exigir que `cs_cede` compruebe el prefijo (`[[ $base == cz-* ]]`) y valide el formato del contenido (`^[1-9] [0-9]{1,12} [01]$` tras `head -c 64`) **antes** de verificar PID/mtime y ejecutar `rm -f -- "$e"` (las entradas de `p5`, `p6`/`cz-cero-0` y `p11` tienen contenido válido y se siguen limpiando).
     - En `p6` (`plan.md:61`), añadir un archivo regular con contenido basura, sin PID vivo y mtime vencido (p. ej. `notas.txt` con `hola` y `touch -d '-10 min'`) y verificar que sigue existiendo (`-f "$T/esp3/notas.txt"`).

### FORMA

1. **Validación defensiva de argumentos numéricos y `local LC_ALL=C` en `cs_debe_ceder` y `cs_cede`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L33-L34) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-carga-prioridad/.superpowers/minimax/carga-segura-prioridad/plan.md#L87).
   - **Problema:** Aunque desde `bin/carga-segura` los argumentos `NIVEL`, `inicio_espera` y `$(date +%s)` son internos, `plan.md:87` omite `local LC_ALL=C` en `cs_debe_ceder` y no pide validar `mi_nivel` (en `cs_cede`) ni `inicio_espera`/`ahora` (en `cs_debe_ceder`) antes de usarlos dentro de `(( ))` si la biblioteca se invoca desde otro llamador.
   - **Arreglo concreto:** Incluir `cs_debe_ceder` en la lista de funciones con `local LC_ALL=C` en `plan.md:87` y exigir `[[ $mi_nivel =~ ^[1-9]$ ]] || return 1` en `cs_cede` y `[[ $inicio =~ ^[0-9]+$ && $ahora =~ ^[0-9]+$ ]] || return 1` en `cs_debe_ceder` antes de evaluar `(( ))`.

CRITICA: OBJECIONES
--- rc=0
