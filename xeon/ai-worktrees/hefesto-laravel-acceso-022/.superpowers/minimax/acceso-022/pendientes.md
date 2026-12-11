# Pendientes de acceso-022 (versión 0.3.0), estado 01-dic ~20:15

Bloqueos: 0.2.1 (feature/acceso-sso-exige-mfa) aún sin PR ni merge en develop; pausa de carga
(seguridad graneros) hasta aviso del coordinador (~22:15).

Al levantarse la pausa y entrar 0.2.1:
1. Línea base: `~/bin/carga-segura acceso-pest -- ./vendor/bin/pest` (la primera se cortó en cola, exit 143).
2. Rojos en la copia de prueba /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/acceso-rojo.
3. `git merge origin/develop`, ajustar líneas del plan, sellar con `ARQ_REPLAN_AUTO=0`.
4. Crítica agy con `GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-3.8-flash-high`
   (gemini-4-argon-high ya no existe); si agy no está autenticado, Opus en subagente.
5. Construcción por carga-segura; revisión con
   `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,copilot,claude COPILOT_CUENTA=buguenocesar92 COPILOT_ARQUITECTO_MODEL=auto`.
6. PR a develop, aviso a dev-8a con verde estricto; release 0.3.0, tag lo empuja César.
7. Antes de revisar: compuerta grep del plan («Restricciones del constructor»), sobre diff, logs y verificacion.txt.
REGLA dev-8c: todo lo pesado (línea base, rojos, constructor completo) envuelto en /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh <comando>; un trabajo a la vez, carga 1 min < 40; sin nice/ionice. El constructor se lanza entero dentro del wrapper (los comandos del plan no cambian: la compuerta los indexa literal).
REGLA dev-8a (zona sensible): crítica formal = subagente Opus de solo lectura, anotada en el plan. agy solo revisa.
Revisión: ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92 COPILOT_ARQUITECTO_MODEL=auto (reemplaza la cadena anterior).
REGLAS VIGENTES (César): ~/Dev/reports/personal/dev-8c-reglas-vigentes.md. Crítica formal = Copilot (copilot-worker, COPILOT_CONTEXT_DIR); Opus solo si Copilot falla (la de Opus ya lanzada se termina y se anota). Constructor: MiniMax primero (minimax-construye.sh dentro de pesado-8c.sh); si falla, mensaje exacto al coordinador y recién ahí sonnet/haiku headless; nunca fable. PR de a uno.
CAMBIO César: constructor SIEMPRE minimax-construye.sh; ante 429 de ritmo esperar 5-10 min y reintentar; NO caer a sonnet.
MiniMax (coordinador): `pesado-8c.sh env MINIMAX_CUENTAS_DIR=/var/empty bash $S/minimax-construye.sh acceso-022 > <log> 2>&1` (cuenta principal; un 429 enfría 30 min para todos).
CORRECCIÓN comando MiniMax (coordinador): `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh ~/bin/carga-segura acceso022 -- env MINIMAX_CUENTAS_DIR=/var/empty bash $S/minimax-construye.sh acceso-022 > <log> 2>&1`. Ante 429: esperar >= 30 min. La corrección de la spec de mfa (0.3.0) la lleva el coordinador al carril mfa: no tocarla.

## Regla MiniMax actualizada (César, vía coordinador, 01-dic noche)
- Si MiniMax responde «Token Plan usage limit reached» (código 2056): NO DISPONIBLE. El constructor pasa a
  sonnet o haiku headless, igual por `pesado-8c.sh ~/bin/carga-segura acceso022 -- ...`
  (`ARQUITECTO_ESTRICTO=0 claude -p` con `CONSTRUCTOR_MODELO=sonnet|haiku`).
- Un 429 de ritmo puro sigue esperando ≥30 min y se reintenta MiniMax.
- No sondear MiniMax: se lanza minimax-construye.sh directamente y se lee la respuesta.
- Crítica cerrada en la pasada 6 (v9, 548cf5a). Listo para sellar cuando 0.2.1 esté en develop.
- Línea base Pest sobre origin/develop (93df29d), por pesado-8c: 130 passed (379 assertions), exit 0, 28 s.
- El plan NO lleva «## Docker permitido» (regla César 01-dic: sin esa línea el constructor no usa Docker; verificacion.txt solo anexar).
