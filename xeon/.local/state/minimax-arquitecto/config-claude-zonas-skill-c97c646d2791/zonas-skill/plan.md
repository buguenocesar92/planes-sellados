# Plan zonas-skill: la propia skill del arquitecto es zona sensible

Worktree: `/home/cesar/ai-worktrees/config-claude-zonas-skill`, rama `feature/zonas-skill`, sacada de
`feature/zonas-sensibles` en `a2171d2`. Entra en la misma instalación.

Pedido de dev-8a (2-dic): la herramienta que juzga la evidencia de todos los carriles (la skill
`minimax-con-arquitecto-claude`: compuerta, `verificar.sh`, cadena de revisores) no debe cerrarse con la aprobación de
un revisor de respaldo. Hoy, en config-claude, sus rutas son `skills/minimax-con-arquitecto-claude/...` y no casan con
ninguna zona, así que una aprobación de Codex o Gemini sobre la skill es final.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt`: ninguna línea casa con
  `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh` (ruta relativa al repo config-claude).
- `hooks/` ya está cubierto por `(^|/)(\.claude|\.?githooks|hooks)/` (línea 19); no se agrega nada para hooks.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una línea en una lista.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt` (un comentario y una
  línea al final) y `skills/minimax-con-arquitecto-claude/tests/zonas-skill.bats` (nuevo, contenido exacto).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr
  verificaciones que este plan no pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh zonas-skill <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: la skill es zona sensible

**Criterios de aceptación:**
1. Al final de `zonas-sensibles.txt`, en líneas separadas (el comentario en su propia línea):
   `# La skill del arquitecto (compuerta, verificar.sh, revisores) juzga la evidencia de todos: zona sensible (2-dic).`
   y `(^|/)skills/minimax-con-arquitecto-claude/`
2. `tests/zonas-skill.bats`, contenido exacto:

```bash
#!/usr/bin/env bats
# La propia skill del arquitecto es zona sensible: una aprobación de respaldo sobre ella queda provisional.

bats_require_minimum_version 1.5.0

COMUN="$BATS_TEST_DIRNAME/../scripts/comun.sh"

sensibles() {
  # shellcheck disable=SC1090
  ( unset ARQ_ZONAS_FILE; export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"; source "$COMUN"; printf '%s\n' "$@" | archivos_sensibles )
}

@test "zk1: los scripts, tests y SKILL.md de la skill son zona sensible" {
  run sensibles skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh \
    skills/minimax-con-arquitecto-claude/tests/respaldo.bats skills/minimax-con-arquitecto-claude/SKILL.md
  [ "$status" -eq 0 ]
  [ "${#lines[@]}" -eq 3 ]
}

@test "zk2: otras skills y rutas parecidas no se marcan" {
  run sensibles skills/bash-bats/SKILL.md docs/minimax-con-arquitecto-claude.md skills/minimax-con-codex-arquitecto/SKILL.md
  [ "${#lines[@]}" -eq 0 ]
}

@test "zk3: el comentario va en su propia línea (ninguna regla termina pegada a un '#')" {
  ! grep -nE '^[^#].*#' "$BATS_TEST_DIRNAME/../scripts/zonas-sensibles.txt"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh zonas-skill 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/zonas-skill.bats'` ≠ 0
  (test commiteado antes del cambio de la lista).
- Verde: `bash $S/verificar.sh zonas-skill 1 'bats skills/minimax-con-arquitecto-claude/tests/zonas-skill.bats skills/minimax-con-arquitecto-claude/tests/zonas-sensibles.bats'` sale 0.

## Sin universal-pattern-detector: el diff es una lista de texto y un bats; el detector analiza 0 archivos aquí

## Verificación final

- `bash $S/verificar.sh zonas-skill final 'red-team-fuzzer .'`
- `bash $S/verificar.sh zonas-skill final 'test -z "$(git diff --name-only a2171d2..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/zonas-sensibles\.txt|tests/zonas-skill\.bats)")"'`

## Fuera de alcance

- `hooks/` (ya cubierto).
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
