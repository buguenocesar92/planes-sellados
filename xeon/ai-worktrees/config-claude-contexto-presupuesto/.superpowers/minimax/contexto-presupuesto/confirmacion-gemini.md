revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T01:27:57-03:00 contexto: git archive HEAD fd2dddc + .superpowers/minimax/contexto-presupuesto/plan.md .superpowers/minimax/contexto-presupuesto/verificacion.txt .superpowers/minimax/contexto-presupuesto/revision-2.md .superpowers/minimax/contexto-presupuesto/diff-confirmar.patch
---
### Objeciones de FONDO

1. **Inyección de opciones en `git config` y fallo parcial silencioso en `identidad-git.sh`** — [identidad-git.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh#L34-L40), [identidad-git.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/contexto/identidad-git.sh#L97-L110)
   - `identidad-git.sh` nunca escribe sin `--ok-cesar` y bloquea `\n`/`\r` (inyección de secciones/claves), pero **no rechaza valores que empiecen por `-`** ni separa las opciones con `--` en `git config --file "$ARCHIVO_MUNI" user.name "$nombre"` y `user.email "$correo"`. Como `git config` interpreta opciones en cualquier posición antes de `--`, un valor como `--nombre --edit` (o `-e`) invoca `$EDITOR`, y `--nombre --file=/otra/ruta` o `--global` altera el destino. Además, en el bucle de argumentos (`:34-40`), `--nombre --correo a@b` consume `--correo` como valor de `nombre`.
   - El script usa `set -uo pipefail` (sin `-e`) y el subshell (`:106-110`) no encadena los comandos con `&&`: si `git config ... user.name "$nombre"` falla pero `user.email` tiene éxito, el subshell devuelve `0` y el script reporta éxito dejando `~/.gitconfig-muni` incompleto.
   - **Arreglo concreto:**
     - En `aplicar_cambio()` (antes de escribir), rechazar valores que empiecen por `-` con salida `64`:
       ```bash
       if [[ "$nombre" == -* || "$correo" == -* ]]; then
         error "el nombre y el correo no pueden empezar por '-'"
         exit 64
       fi
       ```
     - Usar `--` y encadenar con `&&` dentro del subshell:
       ```bash
       ( umask 077 && : > "$ARCHIVO_MUNI" \
         && git config --file "$ARCHIVO_MUNI" -- user.name "$nombre" \
         && git config --file "$ARCHIVO_MUNI" -- user.email "$correo" ) \
         || { error "no se pudo escribir $ARCHIVO_MUNI"; exit 1; }
       ```
     - Añadir un test en [contexto-identidad-git.bats](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/tests/contexto-identidad-git.bats) que verifique que `--nombre --edit` y `--correo -e` salen `64` sin crear `$HOME/.gitconfig-muni`.

2. **El semáforo no falla abierto si falta `semaforo-lib.sh`** — [proveedores.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L22-L24), [proveedores.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L795-L798), [proveedores.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L852-L855), [criticos.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L37-L39), [criticos.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L289-L295)
   - El filtro de modelos y el respeto a `CADENA_FORZADA` en `semaforo-lib.sh` son correctos, y cuando falla `python3`/`semaforo.py` falla abierto. Sin embargo, tanto `proveedores.sh:24` como `criticos.sh:39` hacen `source ".../contexto/semaforo-lib.sh"` sin comprobar legibilidad ni tolerar fallo. Bajo `set -euo pipefail` (activo en `claude-arquitecto.sh`), si `semaforo-lib.sh` no está presente o falla al cargarse, la cadena entera aborta en lugar de seguir igual.
   - **Arreglo concreto:**
     - Cargar la biblioteca de forma condicional (como ya hace `proveedores.sh:34-37` con `minimax-cuentas.sh`):
       ```bash
       if [[ -r "$_ARQ_DIR_PROVEEDORES/contexto/semaforo-lib.sh" ]]; then
         # shellcheck source=contexto/semaforo-lib.sh disable=SC1091
         source "$_ARQ_DIR_PROVEEDORES/contexto/semaforo-lib.sh" || true
       fi
       ```
       (y análogo en `criticos.sh:39`).
     - En `proveedores.sh:795-798` y `:852-855`, envolver el filtro comprobando `declare -F semaforo_color >/dev/null && declare -F semaforo_filtrar_modelos >/dev/null` y asignar `modelos=("${SEMAFORO_MODELOS[@]}")` solo si `semaforo_filtrar_modelos` devuelve `0`. En `criticos.sh:289-295`, comprobar `declare -F semaforo_color >/dev/null` antes de llamarla.

3. **Cálculo de `DOS30_UTC` en `se1` falla entre las 21:00 y 23:59 hora de Santiago** — [contexto-semaforo.bats](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/tests/contexto-semaforo.bats#L31-L32)
   - `DOS30_UTC` se calcula usando la fecha UTC (`date -u +%F`) en lugar de la fecha local de `America/Santiago`. Entre las 21:00 y 23:59 de Santiago (UTC-3; o 20:00–23:59 en UTC-4), `date -u +%F` ya es el día siguiente, por lo que `02:30Z` de esa fecha UTC cae a las 23:30/22:30 de **hoy** en Santiago y `se1` la contabiliza (65.000 en vez de 60.000), rompiendo el test.
   - **Arreglo concreto:** construir `DOS30_UTC` a partir de la fecha local de Santiago:
     ```bash
     hoy_cl="$(TZ=America/Santiago date +%F)"
     DOS30_UTC="${hoy_cl}T02:30:00Z"
     ```

---

### Objeciones de FORMA

- **`_semaforo_unidades` no verifica el código de salida de `python3`** — [semaforo-lib.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo-lib.sh#L34): si `python3` fallara emitiendo texto por stdout, `semaforo.sh estado` no imprimiría `desconocido`. Conviene comprobar el retorno: `if ! salida="$(python3 -I "$SEMA_DIR/semaforo.py" 2>/dev/null)" || [[ -z "$salida" ]]; then ...`.
- **Doble consulta y precedencia menor en `semaforo.sh estado`** — [semaforo.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo.sh#L17-L29): `estado()` invoca `_semaforo_unidades` y luego `semaforo_color` (dos invocaciones a `python3`), y con `SEMAFORO_LIMITE_UNIDADES` vacío fuerza `verde` incluso si `ARQ_SEMAFORO_FORZAR` está definido.
- **Comentarios desalineados en el brief** — [prompt-brief.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/contexto/prompt-brief.sh#L4-L7), [minimax-construye.sh](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh#L78-L84): los comentarios hablan de «anteponer» el brief, pero `_armar_prompt_brief` lo anexa al final del prompt (coherente con `br4`).
- **Fragilidad de entorno en `sy6`** — [contexto-simbolos.bats](file:///home/cesar/.cache/agy1.ZXZDzt/skills/minimax-con-arquitecto-claude/tests/contexto-simbolos.bats#L89): usar `PATH=/usr/bin:/bin` fallará en sistemas donde `rg` esté instalado en `/usr/bin/rg`; conviene usar un `PATH` vacío o un directorio temporal sin `rg`.

---

### Comprobaciones sin objeciones
- **Alcance e invariantes (Foco 3):** el diff solo modifica los 7 archivos existentes del plan r3 (`SKILL.md`, `claude-arquitecto.sh`, `criticos.sh`, `minimax-construye.sh`, `proveedores.sh`, `tests/aislar.bash`, `tests/calidad.bats`) y añade archivos nuevos en `scripts/contexto/`, `plantillas/` y `tests/contexto-*.bats`. No toca hooks, `CLAUDE.md` ni `settings*`.
- **Secretos y privacidad:** `semaforo.py` nunca lee `message.content` y solo cachea `{fecha, unidades, calculado}`. No hay credenciales ni exfiltración en el diff.
- **`minimax-construye.sh`:** solo carga `prompt-brief.sh` y lee únicamente `$STATE/brief.md` (nunca `$WORK/BRIEF.md`), conforme al plan.

VEREDICTO: CAMBIOS
--- rc=0
