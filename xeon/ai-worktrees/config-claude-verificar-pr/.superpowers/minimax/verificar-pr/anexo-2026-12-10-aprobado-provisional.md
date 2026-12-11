# Anexo — APROBADO PROVISIONAL: falta la segunda opinión (2026-12-10)

Ronda 7: **codex aprobó sin hallazgos** (los dos ítems de la ronda 6, corregidos). Pero quedó
**provisional**, no final, y no por falta de calidad del código: el diff toca
`skills/minimax-con-arquitecto-claude/`, y la regla de zonas sensibles de la propia skill
(`(^|/)skills/minimax-con-arquitecto-claude/`) dice que en esa zona la aprobación de Codex queda en
la cola hasta que `confirmar` la dé otro arquitecto.

## Por qué no se pudo confirmar (exit 6, tres intentos)

La cadena de confirmación de la sesión MiniMax es la de la sesión menos MiniMax (quien construyó)
y menos Codex (quien aprobó): o sea, **Gemini y Copilot**. No hay nadie más: Claude no se llama en
esta sesión y ni Codex ni MiniMax pueden autoaprobarse.

| intento | qué pasó |
|---|---|
| 1 | `gemini-4-neon-high` y `gemini-4-carbon-high` en enfriamiento; `copilot-gpt-6.1-sol` en enfriamiento → **SIN ARQUITECTO (rc=6)** |
| 2 | `gemini-3.8-flash-high` y `gemini-4-argon-high`: **modelo desconocido** para `agy` (los IDs de la lista no son válidos); `gemini-4-hydrogen-high`: **SIN CUOTA** → rc=1 |
| 3 | sin filtrar por enfriamiento: `gemini-4-neon-high` SIN CUOTA, `gemini-4-carbon-high` SIN CUOTA, `copilot-auto` SIN CUOTA/DISPONIBILIDAD → **SIN ARQUITECTO (rc=6)** |

O sea: no es que el carril esté mal, es que **hoy no hay segunda casa con cuota**. La cola
(`~/.local/state/minimax-arquitecto/pendientes.tsv`) sigue con la entrada `verificar-pr / codex` en
espera, que es exactamente lo que debe pasar: nada de push ni de merge hasta que `confirmar` libere.

## Qué falta

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh confirmar verificar-pr`
  desde la raíz del worktree, cuando Gemini o Copilot tengan cuota.
- Después, si César quiere integrarlo: la rama lleva 6 commits sin integrar y `main` ya tiene
  `scripts/ci-github.sh`, que cubre lo mismo (checks → código de salida, cancelados/pendientes ≠
  verde, sha exacto). La decisión de qué versión vive en `main` es de César, no del carril
  (ver `CERRADO.md`).
