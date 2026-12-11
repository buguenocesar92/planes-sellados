# Anexo: la revisión no se pudo producir el 11-dic-2026 (cuota agotada)

## Qué pasó

El carril quedó con el trabajo y la evidencia completos y en verde, pero **la revisión del
arquitecto no se pudo producir**: el 11-dic ninguna casa de arquitecto tenía cuota.

Se intentó la cadena por omisión (`codex,gemini,copilot,minimax`) y además se encabaron a mano
`claude`, `claude-api` y el modelo `auto` de Copilot. Resultado, con el literal de cada casa:

| Casa | Qué respondió | Cuándo vuelve |
|---|---|---|
| `codex` | `ERROR: You've hit your usage limit … try again at 2:33 PM` | hoy 14:33 |
| `gemini` (Antigravity, `agy` y `agy2`) | `RESOURCE_EXHAUSTED (429) Individual quota reached. Resets in 51h57m`; `agy usage`: Gemini 0 % (13-dic), Claude/GPT 0 % (12-dic 03:27Z) | 12-dic 00:27 / 13-dic |
| `copilot` (`gpt-6.1-sol` y `auto`) | `SIN CUOTA/DISPONIBILIDAD: copilot-…` | cuando César recargue |
| `claude` (cuenta claude.ai) | `You've hit your weekly limit · resets Dec 17, 1pm` | 17-dic |
| `claude-api` | `Invalid API key · Fix external API key` (la clave de `~/.config/anthropic/arquitecto-api.key`) | al rotar la clave |
| `minimax` | `BLOQUEADO: zona sensible, MiniMax no puede aprobar` | por diseño: el diff toca `database/migrations/`, `app/Policies/`, `app/Notifications/Auth/` y `resources/views/emails/auth/` |

MiniMax está bloqueado **a propósito** (la skill no deja que MiniMax apruebe un diff que toca zona
sensible), así que no se forzó ni se rodeó ese control: la revisión tiene que salir de otra casa.

## Cómo queda el carril

- Plan sellado: `.superpowers/minimax/u3-primer-uso-r2/plan.md` (base `a62d497`, la del carril original).
- Evidencia: `verificacion.txt` del carril `u3-primer-uso-r2`, escrita solo por `verificar.sh`
  (4 tareas + 6 verificaciones finales, todo en verde; compuerta de entrega con rc=0).
- Código sin cambios respecto de lo aprobado en las revisiones 4 y 5 del carril original.
- Un solo comando cierra el carril cuando vuelva la cuota:

```bash
cd ~/ai-worktrees/hefesto-u3-primer-uso
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar u3-primer-uso-r2
```

- Mientras tanto quedó un reintento acotado en segundo plano (cada 20 min, hasta ~5 h): para
  cuando el límite de Codex levante, la revisión se produce sola y queda en el estado del slug.

Nada de push, PR ni merge: el carril sigue parado, como manda el plan.
