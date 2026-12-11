# ESTADO bitacora-cadena: pausa hasta el jueves (César, por medio de dev-8e, 2026-12-06T17:29-03:00)
- Plan **sin sellar**. `plan.md` tiene 935 líneas y aplica las críticas 11 a 14 (Opus + Copilot cuenta 2). Respaldos en plan-r11.md a plan-r14.md.
- La crítica 15 (Opus + Copilot2) quedó cortada por la pausa: no hay resultado. No lo sellé porque sellar dispara un crítico, la pausa los prohíbe y la regla dice que la crítica no se apaga.
- Al retomar: crítica 15 con `ARQ_CRITICOS=opus CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus criticar` y copilot2.sh (prompt en el scratchpad de la sesión: reescribirlo si se perdió). Después sellar, construye sonnet (zona sensible) y revisa Copilot cuenta 2.
- Rama feature/claude-bitacora-cadena en 1b7157c, sin commits de código.

## 2026-12-06T18:13:20-03:00: pausa; espera crítica de otra casa (Codex, 10-dic)
- Plan **sin sellar**, unas 1130 líneas. Aplica las críticas 15 y 16 (Opus + Copilot 2) y las rondas 1 a 3 de la crítica de otra casa (Copilot 2), con respaldos plan-r15..r19.md y critica-otra-casa-r1..r3.md. Rechazos con la razón escrita en el plan: snapshot transaccional del verificador (ronda 2), IDs fuera de `datos` y test de dos conexiones (ronda 3; en su lugar, T1.20 exige que el SELECT for update sea la única lectura antes del INSERT).
- La corrida siguiente salió vacía (rc=1, Copilot 2 sin cuota hasta el 1-ene): `critica-otra-casa-vacia-rc1.md`. No hay crítica con OK sobre la versión vigente.
- Al retomar: Codex critica (prompt: prompt-critica-bitacora.md del scratchpad de la sesión 00890a2c, o reescribirlo con las etiquetas [FONDO]/[FORMA]), luego ARQ_CRITICA_PLAN=0 sellar, fila en planes-para-minimax.md (sensible sí) y aviso a dev-8e. Actualizar la casa en «## Sellado».

## 2026-12-09T19:16:34-03:00: carril copilot2 cortado; plan sin sellar
- Rondas de crítica de otra casa del 9-dic aplicadas (r4 a r7): números JSON (rechazo con límite declarado y literal en T4), T1.20 que admite el exists() de tomarCabeza, fechas crudas de 19 caracteres exactos (comprobación 2b y criterios en SQLite), comprobación de colaciones iguales en up() (T1.27b). Respaldos plan-r20..r23.md.
- La corrida siguiente salió vacía (rc=1; probablemente cuota de Copilot 2): critica-otra-casa-vacia-12091916.md. **No hay crítica con OK sobre la versión vigente.**
- Al retomar: una ronda más de crítica de otra casa sobre el plan vigente, luego ARQ_CRITICA_PLAN=0 sellar y la fila (sensible sí; construcción confirmada por Gemini o Claude, no Codex).
