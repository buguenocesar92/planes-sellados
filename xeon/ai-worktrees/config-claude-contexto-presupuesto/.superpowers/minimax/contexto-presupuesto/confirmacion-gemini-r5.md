revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T05:44:39-03:00 contexto: git archive HEAD 72e59ed + .superpowers/minimax/contexto-presupuesto/plan.md .superpowers/minimax/contexto-presupuesto/verificacion.txt .superpowers/minimax/contexto-presupuesto/revision-2.md .superpowers/minimax/contexto-presupuesto/confirmacion-gemini.md .superpowers/minimax/contexto-presupuesto/confirmacion-gemini-r4.md .superpowers/minimax/contexto-presupuesto/diff-r5.patch .superpowers/minimax/contexto-presupuesto/diff-r4.patch .superpowers/minimax/contexto-presupuesto/diff-confirmar.patch
---
### Objeciones de FONDO

La entrega r5 ([diff-r5.patch](file:///home/cesar/.cache/agy1.MQhVU2/.superpowers/minimax/contexto-presupuesto/diff-r5.patch)) únicamente aplicó el último punto de forma (`semaforo.sh estado` + `se13` + nota en `SKILL.md`). La objeción de fondo que quedó abierta en [confirmacion-gemini-r4.md](file:///home/cesar/.cache/agy1.MQhVU2/.superpowers/minimax/contexto-presupuesto/confirmacion-gemini-r4.md) y en `Correcciones r5` de [plan.md](file:///home/cesar/.cache/agy1.MQhVU2/.superpowers/minimax/contexto-presupuesto/plan.md#L305-L313) sigue **sin aplicarse** en el código actual:

1. **Carga del semáforo sigue fallando CERRADO si `semaforo-lib.sh` es ilegible (`chmod 000`) o su `source` devuelve ≠ 0** — [proveedores.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L26-L29), [criticos.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L43-L46)
   - Ambos scripts siguen usando `if [[ -f ".../contexto/semaforo-lib.sh" ]]; then source ".../contexto/semaforo-lib.sh"; fi` (sin `-r` y sin `|| true`). Bajo `set -euo pipefail`, un archivo con `chmod 000` o que salga con código distinto de 0 al cargarse aborta la ejecución.
   - **Arreglo concreto:** reemplazar por comprobación de legibilidad y tolerancia de fallo en `source`:
     ```bash
     if [[ -r "$_ARQ_DIR_PROVEEDORES/contexto/semaforo-lib.sh" ]]; then
       # shellcheck source=contexto/semaforo-lib.sh disable=SC1091
       source "$_ARQ_DIR_PROVEEDORES/contexto/semaforo-lib.sh" || true
     fi
     ```
     y lo análogo con `_ARQ_DIR_CRITICOS` en [criticos.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L43-L46).

2. **`modelos` se sobrescribe sin comprobar que `semaforo_filtrar_modelos` haya salido 0** — [proveedores.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L806-L809), [proveedores.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L867-L870)
   - Tanto en `claude)` como en `claude-api)`, se llama `semaforo_filtrar_modelos ...` directamente y luego `modelos=("${SEMAFORO_MODELOS[@]}")`. Si `semaforo_filtrar_modelos` falla bajo `set -euo pipefail`, aborta `consultar` en vez de conservar `modelos` sin filtrar.
   - **Arreglo concreto:** en ambas ramas (`"claude"` en `:806-809` y `"claude-api"` en `:867-870`):
     ```bash
     if declare -F semaforo_filtrar_modelos >/dev/null 2>&1 \
        && semaforo_filtrar_modelos "$tipo" "claude" "$semaforo" "${modelos[@]}"; then
       modelos=("${SEMAFORO_MODELOS[@]}")
     fi
     ```

3. **`se10` no prueba los casos de fallo bajo `set -euo pipefail`** — [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L263-L288)
   - `se10` sigue probando únicamente la ausencia del archivo y sin `set -euo pipefail`. No cubre ni la variante (a) (`semaforo-lib.sh` con `return 1` al cargarse) ni la variante (b) (`semaforo-lib.sh` con `chmod 000`, saltando con `skip` solo si corre como root).
   - **Arreglo concreto:** ampliar `se10` (o añadir subcasos `se10b`/`se10c`) ejecutando el `source` de `proveedores.sh` (y `criticos.sh`) y la llamada a `consultar` en subshell con `set -euo pipefail` para ambos escenarios, verificando que la cadena `claude` llama a `opus` y sale 0.

---

### Objeciones de FORMA

Tres de las cuatro objeciones de forma de r4 siguen abiertas (solo se resolvió la 4.ª, `semaforo.sh estado` + `se13`):

- **Condición invertida en `_ahora_estable`** — [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L19-L27): el comentario habla de los últimos 10 minutos antes de medianoche (`23:50`–`23:59`, `10#$hm >= 2350`), pero el código sigue evaluando `(( 10#$hm < 10 ))` (`00:00`–`00:09`). Alinear código y comentario.
- **Guardia `|| rc=$?` en `_semaforo_unidades`** — [semaforo-lib.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo-lib.sh#L36): sigue usando `salida="$(python3 -I "$SEMA_DIR/semaforo.py" 2>/dev/null)"; rc=$?` en lugar de `salida="$(python3 -I "$SEMA_DIR/semaforo.py" 2>/dev/null)" || rc=$?` para resistir invocaciones directas bajo `set -e`.
- **Cobertura de `--nombre` en `ig6`** — [contexto-identidad-git.bats](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/tests/contexto-identidad-git.bats#L83-L93): sigue probando solo `--correo=--edit` y `--correo "--edit"`, sin cubrir `--nombre=--edit` / `--nombre "--edit"`.

---

### Comprobaciones resueltas y sin regresiones

- **Objeción 1 original (`identidad-git.sh`):** sigue resuelta en [identidad-git.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh#L100-L135) (`exit 64` para valores vacíos o que empiecen por `-`, uso de `--` en `git config`, borrado de `~/.gitconfig-muni` incompleto si falla una escritura, bloqueo `exit 5` sin `--ok-cesar`, tests `ig2`/`ig6`/`ig7`).
- **Objeción 3 original (`se1` con `TZ=America/Santiago`):** sigue resuelta en [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L35-L41) y `se1b` (`:116-128`).
- **Forma #4 de r4 (`semaforo.sh estado` sin límite con `ARQ_SEMAFORO_FORZAR`):** resuelta correctamente en [semaforo.sh](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo.sh#L24-L40), cubierta por `se13` ([contexto-semaforo.bats](file:///home/cesar/.cache/agy1.MQhVU2/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L323-L340)) y documentada en `SKILL.md`, sin regresiones.
- **Alcance e invariantes:** ni r4 ni r5 tocan hooks, `CLAUDE.md` ni `settings*`; solo cambian los 7 archivos existentes autorizados ([verificacion.txt](file:///home/cesar/.cache/agy1.MQhVU2/.superpowers/minimax/contexto-presupuesto/verificacion.txt#L7288-L7289)) y los 536 tests + escáneres reportan verde.

VEREDICTO: CAMBIOS
--- rc=0
