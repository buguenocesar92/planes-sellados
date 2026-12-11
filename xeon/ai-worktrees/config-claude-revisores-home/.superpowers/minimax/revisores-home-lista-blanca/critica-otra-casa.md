revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T06:02:37-03:00 contexto: git archive HEAD ccce550 + .superpowers/minimax/revisores-home-lista-blanca/plan.md
---
Revisión completa de [plan.md](file:///home/cesar/.cache/agy1.6JvwHo/.superpowers/minimax/revisores-home-lista-blanca/plan.md) frente a [proveedores.sh](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh), [criticos.sh](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/scripts/criticos.sh), [comun.sh](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/scripts/comun.sh), [verificar.sh](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/scripts/verificar.sh), [SKILL.md](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/SKILL.md), [aislar.bash](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/tests/aislar.bash), [codex-aislado.bats](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats) y [respaldo.bats](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/tests/respaldo.bats).

- **Citas `archivo:línea`:** todas coinciden con HEAD.
- **Aislamiento de `$HOME` y binds:** tanto `codex_lectura` como `gemini_lectura` tapan `$HOME` canónico con `--tmpfs` (fallando cerrado si `$HOME` es vacío, `/` o pasa por enlace), exponen solo las raíces permitidas en `--ro-bind`, ocultan `$priv/orig` con `--tmpfs "$priv"` incluso con `TMPDIR` fuera de `/tmp`, cierran el fd del candado antes de `bwrap` (`{fd}>&-`), y devuelven únicamente los 3 tokens tras validar tipo/enlaces/tamaño/cambios externos/JSON antes de abrirlos y con reemplazo atómico (`mv -f -T`).
- **Tests y verificación:** los rojos de la Tarea 1 (`hl0`, `hl1`, `hl3`, `gl0`..`gl6`) fallan legítimamente en HEAD, `hl2` actúa como guarda en verde, no rompen las suites existentes (`codex-aislado.bats`, `respaldo.bats`) y todas las tareas tienen comandos `verificar.sh`.

## Objeciones de FONDO

Ninguna.

## Objeciones de FORMA

1. **[plan.md:43](file:///home/cesar/.cache/agy1.6JvwHo/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L43) (`_gemini_privado`):** al duplicar los tokens hacia `$priv/orig/`, copiar desde `$priv/gemini/$f` hacia `$priv/orig/$f` en lugar de leer dos veces `$HOME/.gemini/$f`. Así `gemini/` y `orig/` arrancan garantizados idénticos incluso si una sesión interactiva de `agy` refresca el token entre ambas copias (aunque el paso 6 de `_gemini_tokens_devolver` ya falla cerrado).
2. **[plan.md:80](file:///home/cesar/.cache/agy1.6JvwHo/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L80) y [plan.md:122](file:///home/cesar/.cache/agy1.6JvwHo/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L122) (`hl0`, `gl0`):** el envoltorio de `ARQ_BWRAP` fija `/usr/bin/bwrap` literal; conviene resolverlo en `setup` con `REAL_BWRAP="$(command -v bwrap)"` (como en [respaldo.bats:51](file:///home/cesar/.cache/agy1.6JvwHo/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L51)) para no depender de la ruta fija si `bwrap` vive en otro prefijo.

CRITICA: OK
--- rc=0
