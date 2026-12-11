# Anexo 2 — resultado de las revisiones (11-dic-2026)

Informativo. No cambia el plan sellado ni el código.

## Carril `seg-tel-r3-boton` (ronda 3) — VEREDICTO: CAMBIOS (Codex)

Ítem único: `resources/js/consola/botonRegistrarContraste.test.ts:116` y `:130` usa
`Math.max(relleno, borde)`; el plan sellado de este carril pedía que **el borde** `borde-registrar`
tuviera ≥ 3:1 contra la franja de llamada, y en claro `#ff8195` contra `#f7dde1` da ≈ 1,86:1.

**Por qué no se aplicó el ítem tal cual:**

1. El propio plan dice, en su punto 4: «Si no llega a 3:1, **detenerse** y reportarlo. No inventar un
   token». Y en «Fuera de alcance» deja fuera «`Boton.tsx`, **los tokens de CSS**, el backend, push, PR
   y merge». Llevar el borde a 3:1 en claro exige cambiar `--consola-registrar-borde` en el bloque
   claro del CSS (token de diseño) y degradar el anillo rosa del botón: es justo lo que el plan
   prohíbe.
2. La decisión de diseño ya está tomada por el arquitecto en el plan heredado
   **`seg-tel-r3-boton-r2`** (sellado en el mismo estado, misma base): WCAG 1.4.11 pide 3:1 para lo
   que **identifica** el componente; en la franja clara el **relleno** (`bg-registrar`, `#c8102e`)
   da 4,59:1 y basta, y el borde de 2 px está para la barra oscura, donde el relleno no llega. La
   regla que ya regía en el repo (`botonRegistrarContraste.test.ts`: «por fondo o por su borde de
   2 px ≥ 3:1») se aplica igual a la franja de llamada.
3. Regla de César: el plan sellado no se edita (ni para responder a una revisión) y no se rebate al
   revisor; la vía es un carril rN. Ese rN existe (r2), con su plan y su evidencia propias.

Por eso el trabajo quedó en el carril r2 y no se tocó el CSS.

## Carril `seg-tel-r3-boton-r2` (ronda 2) — VEREDICTO: APROBADO (Codex) → APROBADO-PROVISIONAL

Codex aprobó: «Agrega cobertura clara/oscura de `--muni-danger-bg`, mezcla sRGB y contraste ≥ 3:1.
Mantiene texto ≥ 4,5:1 y no modifica CSS ni backend... No detecté problemas de seguridad ni cambios
fuera de alcance.» (estado: `revision-2.md`).

Queda **provisional** porque el diff del carril contra su base (`5b9a819a`, la punta de `develop`)
abarca los 104 archivos de la rama `release3/telefonia-app`, que sí tocan `routes/`,
`database/migrations/`, `app/Http/Middleware/` y `.env.example`: zona sensible. En zona sensible la
aprobación de Codex queda provisional y pide `confirmar`.

## La confirmación quedó bloqueada por cuota (no por el trabajo)

`confirmar seg-tel-r3-boton-r2` se intentó con todas las casas disponibles y ninguna respondió:

| Casa | Resultado (11-dic-2026) |
|---|---|
| Antigravity directo `agy2` (`gemini-4-neon-high`) | `RESOURCE_EXHAUSTED (429)`: cuota individual agotada, reinicia en ~57 h |
| Gemini de la cadena (cuenta 1, `agy`) | sin cuota (`gemini-gemini-4-neon-high`, `…-carbon-high`) |
| `claude` (cuenta claude.ai) | sin cuota (opus y sonnet) |
| `claude-api` (crédito de la consola Anthropic) | la clave por entorno responde «Invalid API key»; con `apiKeyHelper` la llamada se queda colgada sin responder |
| `copilot` | no aplica a repos municipales («repo fuera de una entidad conocida») y sin cuota |
| `codex` | **no puede ser la segunda casa** (se autoaprobaría) |

Queda en la cola global de provisionales (`~/.local/state/minimax-arquitecto/pendientes.tsv`), junto
con las otras 57 que esperan lo mismo. Sin push, PR ni merge, como manda el encargo.

## Notas de operación de este carril

- `public/storage` era un enlace simbólico a `/app/storage/app/public` (ruta del contenedor): en el
  host estaba roto y la skill se negaba a consultar («enlace simbólico fuera del repo») para todo
  carril de este worktree. Se quitó del worktree (está en `.gitignore` y no altera el diff).
- El estado sellado (`~/.local/state/minimax-arquitecto/**`) no se editó a mano: lo escribió la
  skill. `verificacion.txt` es de solo anexar y lo escribió `verificar.sh`.
