revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T05:07:32-03:00 contexto: git archive HEAD 1fa2c9d + .superpowers/minimax/contexto-presupuesto/plan.md .superpowers/minimax/contexto-presupuesto/verificacion.txt .superpowers/minimax/contexto-presupuesto/revision-2.md .superpowers/minimax/contexto-presupuesto/confirmacion-gemini.md .superpowers/minimax/contexto-presupuesto/diff-r4.patch .superpowers/minimax/contexto-presupuesto/diff-confirmar.patch
---
### Objeciones de FONDO

1. **El semáforo todavía falla CERRADO si `semaforo-lib.sh` existe pero no es legible o falla al cargarse** — [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L26-L29), [criticos.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L43-L46), [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L806-L809), [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L867-L870)
   - Se protegió el caso en que el archivo **falta**, pero ambos scripts usan `[[ -f ... ]]` (en vez de `[[ -r ... ]]`, a diferencia de `minimax-cuentas.sh` en [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L39)) y llaman `source` **sin `|| true`**.
   - Bajo `set -euo pipefail` (activo en [claude-arquitecto.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh#L25)), si `semaforo-lib.sh` existe sin permiso de lectura (`chmod 000`) o devuelve un código distinto de 0 al hacer `source`, `claude-arquitecto.sh` aborta en lugar de fallar abierto.
   - Además, en [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L806-L809) y [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L867-L870), `semaforo_filtrar_modelos` se invoca sin guardar su código de retorno: si devolviera distinto de 0 bajo `set -euo pipefail`, abortaría `consultar` en vez de conservar `modelos`.
   - **Arreglo concreto:**
     - En [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L26-L29) y [criticos.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L43-L46), comprobar legibilidad (`-r`) y tolerar fallo en `source`:
       ```bash
       if [[ -r "$_ARQ_DIR_PROVEEDORES/contexto/semaforo-lib.sh" ]]; then
         # shellcheck source=contexto/semaforo-lib.sh disable=SC1091
         source "$_ARQ_DIR_PROVEEDORES/contexto/semaforo-lib.sh" || true
       fi
       ```
       (y análogo en `criticos.sh` con `_ARQ_DIR_CRITICOS`).
     - En [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L806-L809) y [proveedores.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L867-L870), asignar `modelos` solo si el filtro termina en 0:
       ```bash
       if declare -F semaforo_filtrar_modelos >/dev/null 2>&1 \
          && semaforo_filtrar_modelos "$tipo" "claude" "$semaforo" "${modelos[@]}"; then
         modelos=("${SEMAFORO_MODELOS[@]}")
       fi
       ```
       (y con `"claude-api"` en `:867-870`).
     - Ampliar `se10` (o añadir un caso en [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L263-L288)) probando también bajo `set -euo pipefail` que un `semaforo-lib.sh` que falla al cargarse (o sin permisos de lectura) deja correr la cadena con `opus`.

---

### Objeciones de FORMA

- **Condición invertida en `_ahora_estable`** — [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L19-L27): el comentario indica evitar los últimos 10 minutos antes de medianoche (`23:50`–`23:59`, `10#$hm >= 2350`), pero el código evalúa `(( 10#$hm < 10 ))` (`00:00`–`00:09`). No rompe `se1`/`se1b` porque a las `00:00`–`00:09` el mediodía local sigue siendo hoy, pero conviene alinear condición y comentario.
- **Guardia frente a `set -e` en `_semaforo_unidades`** — [semaforo-lib.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo-lib.sh#L36): `salida="$(python3 -I "$SEMA_DIR/semaforo.py" 2>/dev/null)"; rc=$?` funciona hoy porque `semaforo.sh` no activa `-e` y `proveedores.sh`/`criticos.sh` llaman `semaforo_color || true`, pero `salida="$(python3 -I "$SEMA_DIR/semaforo.py" 2>/dev/null)" || rc=$?` también resiste una invocación directa bajo `set -e`.
- **Cobertura de `--nombre` en `ig6`** — [contexto-identidad-git.bats](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/tests/contexto-identidad-git.bats#L83-L93): `ig6` prueba `--correo=--edit` y `--correo "--edit"`, pero no `--nombre=--edit`/`--nombre "-e"` (aunque [identidad-git.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh#L110) sí valida ambos).
- **Precedencia menor en `semaforo.sh estado`** — [semaforo.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo.sh#L24-L29): cuando `SEMAFORO_LIMITE_UNIDADES` está vacío pero `ARQ_SEMAFORO_FORZAR` está definido, el bloque `if [[ -z "$limite" ]]` sigue imprimiendo `verde` e ignorando el `color` ya calculado por `_semaforo_color_de`.

---

### Comprobaciones resueltas y sin regresiones

- **Objeción 1 (`identidad-git.sh`) — resuelta:** [identidad-git.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh#L36-L52), [identidad-git.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh#L100-L134) rechaza valores vacíos o que empiecen por `-` con salida 64 antes de escribir, usa `--` en todas las llamadas a `git config`, corta al primer fallo con `|| exit 1` borrando `~/.gitconfig-muni` incompleto (probado en `ig6` e `ig7`) y mantiene el bloqueo sin `--ok-cesar` (salida 5, `ig2`).
- **Objeción 2 (`CADENA_FORZADA` y `declare -F`) — parcial:** `declare -F` está presente en `proveedores.sh` y `criticos.sh`, `se10` valida la ausencia del archivo y `CADENA_FORZADA` sigue intacto en [semaforo-lib.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo-lib.sh#L128-L167) (`se5b`, `se5c`); solo falta el cierre del caso «no carga» arriba señalado.
- **Objeción 3 (`se1` con `TZ=America/Santiago`) — resuelta:** `_fechas` en [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L35-L41) usa `TZ=America/Santiago` y `se1b` ([contexto-semaforo.bats](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L116-L128)) cubre la regresión a las 22:00 locales.
- **Objeciones de forma r3 — resueltas:** llamada única a `python3` en `semaforo.sh estado` (`se12`), verificación de `rc` en `_semaforo_unidades`, comentarios «anexa» en [prompt-brief.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/contexto/prompt-brief.sh#L5-L11) y [minimax-construye.sh](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh#L78-L79), y `PATH` aislado en `sy6` ([contexto-simbolos.bats](file:///home/cesar/.cache/agy1.Vdnhe9/skills/minimax-con-arquitecto-claude/tests/contexto-simbolos.bats#L91-L97)).
- **Alcance e invariantes:** el diff r4 ([diff-r4.patch](file:///home/cesar/.cache/agy1.Vdnhe9/.superpowers/minimax/contexto-presupuesto/diff-r4.patch)) y la verificación final ([verificacion.txt](file:///home/cesar/.cache/agy1.Vdnhe9/.superpowers/minimax/contexto-presupuesto/verificacion.txt#L6129-L6130)) confirman que no se tocan hooks, `CLAUDE.md` ni `settings*`, que solo cambian los 7 archivos existentes del plan y que los 535 tests + escáneres están en verde.

VEREDICTO: CAMBIOS
--- rc=0
