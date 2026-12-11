# Anexo: por qué este plan se sella con `ARQ_CRITICA_PLAN=0`

Lane: `legal-vigencia-2027-r3` · repo: `hefesto-studio-docker` · fecha: 11-dic-2026

Ningún crítico externo de la cadena pudo revisar este plan. Se triedó cada casa, en el orden que fija la skill, y
el resultado fue el siguiente:

| Casa | Invocación | Resultado |
| --- | --- | --- |
| Copilot | `claude-arquitecto.sh sellar` con `ARQ_CRITICOS=copilot` | `criticar copilot sin-entidad` (primero) y luego `criticar copilot enfriamiento`: la skill registró el enfriamiento de cuota a las 04:14. Con `COPILOT_CUENTA=buguenocesar92` (la cuenta de Hefesto) pasó el veto por entidad y ahí fue el enfriamiento. |
| DeepSeek | cadena por defecto | 402, sin saldo. Además vetado en repos municipales. |
| Opus | cadena por defecto | `sesion-minimax`: en una sesión MiniMax no se llama a Claude, y la skill lo veta para el rol de crítico. |
| Gemini por el arnés | `ARQ_CRITICOS=gemini` | `gemini_critico_vetado`: el arnés rechaza `gemini` mientras se use el `~/.gemini` real. La skill manda usar agy directo. |
| Antigravity directo, cuenta 2 | `flock ~/.cache/agy1.turno agy2 -p "<plan>" --model gemini-4-neon-high` | 429 `RESOURCE_EXHAUSTED`: "Individual quota reached. Please upgrade your subscription to increase your limits. Resets in 57h20m48s." |
| Antigravity directo, cuenta 1 | `flock ~/.cache/agy1.turno agy -p "<plan>" --model gemini-4-neon-high` | el mismo 429, mismo reinicio. |

Codex no se usó como segunda casa: comparte proveedor con Copilot.

Por eso el plan se sella con `ARQ_CRITICA_PLAN=0` y el motivo queda escrito en el propio plan ("## Sello"), que es lo
que el brief de este carril manda cuando ningún crítico responde (`brief-plan-sellar.md`, paso 3). La autorización es de
César, 10-dic-2026: "puedes crear un plan tú o codex o antigravity o copilot; son 5 cuentas que pueden sellar planes".

Lo que este anexo NO hace: no maquillar la evidencia. El plan no cambia código, la evidencia de las verificaciones se
rehace desde cero con `verificar.sh` y la revisión final la hace el revisor de la cadena.

## Nota sobre el diff que se revisa

El diff revisado es el del PR #12 ya fusionado (`f0e9596..a4ef8b0`, merge `a4ef8b0`), que está en producción desde
el 1-dic. El sello de r2 y el de r3 quedaron con la base en `a4ef8b0` (el propio merge revisado), por lo que la
compuerta veía "No hay cambios desde la base" y la revisión nunca recibía el diff. La base correcta es `f0e9596`
(`a4ef8b0^1`): con ella el diff es exactamente el del PR #12, 7 archivos.
