---
name: minimax-con-arquitecto-claude
description: Use in EVERY task of César that creates, changes, fixes or reviews code, in any repo (Graneros, muni, KraftDo/Hefesto), from a Claude session or a MiniMax one (`claude-switch minimax`). Claude plans and reviews; MiniMax implements autonomously without permission prompts. Use for the architect/MiniMax workflow and its configuration. When Claude has no quota the chain falls back to Codex and then to a meticulous MiniMax architect, with provisional approvals that Claude confirms later. Also use when a previous attempt failed, when a diagnosis or design decision is needed, or when asked about the architect/MiniMax workflow, quotas or "aprobado provisional".
---

# MiniMax con arquitecto Claude

## Overview

**Claude piensa, MiniMax escribe.** Claude analiza, especifica, sella el plan y revisa; nunca edita código. MiniMax implementa con todas las herramientas de la sesión y sin confirmaciones de permisos, en bucle hasta `VEREDICTO: APROBADO`. La regla vale en todos los repos, incluidos Graneros y muni (César, 2026-10-16), y en las dos direcciones.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
```

**Si Claude se queda sin cuota, el trabajo no se detiene.** La cadena de arquitectos es `claude (opus → sonnet) → claude-api (crédito de la consola, mismos modelos) → codex → minimax meticuloso → copilot (modelo top configurado)`. Copilot solo se intenta cuando todos los arquitectos anteriores están sin cuota o disponibilidad; no consume saldo mientras otro arquitecto pueda responder. Cuando un proveedor responde que no tiene cuota, queda en enfriamiento (30 min por defecto) y nadie gasta otra llamada en él hasta que vence. Las aprobaciones de los respaldos quedan **provisionales** en una cola, y Claude las confirma cuando vuelve la cuota. Las aprobaciones de `claude-api` son **definitivas** (mismo Claude, otro medio de pago): no entran a la cola y no necesitan confirmación.

**La vigilancia no se puede saltar.** El plan sellado, la base, las rondas, los veredictos y la cola viven en `~/.local/state/minimax-arquitecto/…`, fuera del repo, donde MiniMax no escribe. En el repo (`.superpowers/minimax/<slug>/`) quedan solo copias, `verificacion.txt` y los logs.

## Automode (preferencia de César, 2026-10-27)

- Completar la tarea autorizada de principio a fin sin pedir permisos para comandos, dependencias, herramientas, pruebas, builds, correcciones, commits ni rondas de revisión. Resolver las decisiones rutinarias con criterio propio y conservar el alcance pedido.
- El constructor y las sesiones normales de MiniMax usan `bypassPermissions` por defecto. `auto` es otro modo de Claude Code: puede rechazar comandos con su clasificador. No forzarlo ni añadir `--restricted`, listas acotadas de herramientas o aislamiento extra al constructor.
- Los arquitectos que solo planifican o revisan conservan `--restricted` y usan `dontAsk` con sus lecturas permitidas. Esa separación de funciones no limita las herramientas del constructor.
- Si el objetivo incluye push, merge o despliegue, ejecutar sus pasos después de verificar y revisar, sin repetir una autorización ya dada. Una tarea local no autoriza publicaciones adicionales.
- Si el plan queda desactualizado, documentar el hallazgo y replanificar automáticamente. Continuar el trabajo independiente cuando un servicio o proveedor falle. Las salidas 3/5/6 describen bloqueos técnicos: intentar alternativas útiles y reportar lo pendiente; no pedir permiso para seguir trabajando.
- Ante una aprobación provisional, ejecutar `confirmar <slug>` automáticamente cuando Claude esté disponible. Conservar la revisión pendiente y la compuerta de publicación mientras no se confirme; no pedir a César aprobación para llamar al revisor.
- Mantener la integridad del plan y las revisiones, la separación de entidades y la protección de secretos. Los límites impuestos por el entorno se informan con su causa concreta; una instrucción de automode no los elimina.

**Secretos:** los modelos reciben `denegar-sensibles.json` y la regla de no revelar valores de secretos. Los revisores Claude/MiniMax corren en solo lectura; el constructor conserva las herramientas necesarias para implementar. El revisor Codex usa `codex exec -s read-only` con el aislamiento de credenciales existente. No atribuir al constructor un sandbox que está desactivado en automode.

## Crédito de la API (eslabón `claude-api`)

César tiene crédito en USD en la consola de Anthropic; el eslabón `claude-api` lo usa cuando Claude por suscripción se queda sin cuota. Para que la clave no la vea **ningún modelo**:

```bash
install -m 600 /dev/null ~/.config/anthropic/arquitecto-api.key
# luego pegar la clave con un editor; nunca por argumento ni en el chat
```

El eslabón corre la CLI con `--bare` y un `apiKeyHelper` que apunta al archivo (`cat -- <archivo>`): la clave no pasa por `argv` ni por variable de entorno, solo la lee la CLI para autenticarse. Si el archivo no existe, `claude-api` se salta sin error y la cadena sigue a Codex y MiniMax. La aprobación de `claude-api` es **definitiva**, como la de Claude nativo: no queda en cola de provisionales.

## Hooks (instalados en `settings.json`, se activan solos)

| Hook | Qué hace |
|---|---|
| `arquitecto-sesion.sh` (SessionStart) | Recuerda la Dirección A (sesión MiniMax) o B (sesión Claude). Avisa de cuotas en enfriamiento y de pendientes provisionales del repo |
| `arquitecto-estricto.sh` (PreToolUse Edit/Write) | En sesión Claude, **niega editar código** de un repo git. Permite `.md`/`.txt`, `docs/`, `.superpowers/` y archivos fuera de un repo. `ARQUITECTO_ESTRICTO=0` lo apaga; `ARQ_LINEAS_TRIVIALES=N` permite ediciones de ≤N líneas |
| `arquitecto-guard-push.sh` (PreToolUse Bash) | Bloquea `git push/merge` y `gh pr merge/create` si el repo tiene un APROBADO-PROVISIONAL sin confirmar. `ARQ_PERMITIR_PROVISIONAL=1 <cmd>` lo fuerza |

El hook estricto es una barrera de cortesía: no ve un `sed -i` ni un `cat >` por Bash. La regla sigue siendo tuya: **en sesión Claude no se edita código, ni por Bash**.

## Dirección A: la sesión corre en MiniMax

Para saber si la sesión corre en MiniMax: `echo "$ANTHROPIC_BASE_URL"` dice minimax. Los subagentes de esa sesión también son MiniMax, así que el arquitecto real solo se obtiene con el script.

1. **Planificar:** `bash $S/claude-arquitecto.sh planificar <slug> "<objetivo completo: síntomas, error literal, qué ya probaste>"`.
   - El arquitecto (el primero de la cadena con cuota) escribe el plan, en solo lectura, y lo sella.
   - Antes de sellar, evalúa si la solución amerita un patrón de diseño documentado en Refactoring Guru: si propone uno, cita su regla de conveniencia y su enlace oficial (ver «Regla de arquitectura: patrones»).
   - Si lo escribió MiniMax, pasó por borrador, crítica y refinado hasta que el crítico no objeta (máximo 3 pasadas). La salida dice `PLAN PROVISIONAL`, y si quedaron objeciones, `OBJECIONES ABIERTAS`: léelas antes de construir.
2. **Construir:** implementar los criterios de aceptación de cada `## Tarea N`, decidiendo los detalles necesarios dentro del alcance. Primero un test cuando cambia el comportamiento, después el código y la verificación, con `comando 2>&1 | tee -a .superpowers/minimax/<slug>/verificacion.txt`. Commit local por tarea.
3. **Revisar:** `bash $S/claude-arquitecto.sh revisar <slug>` y actuar según la tabla de salidas.
4. **Si el plan resulta imposible:** escribir `bloqueo.md` con el motivo exacto y volver a planificar con el error literal sin pedir permiso; continuar las tareas independientes.

## Dirección B: la sesión corre en Claude (arquitecto que no toca código)

1. **Investigar lo justo:** codebase-memory primero y leer solo lo que el plan necesita. Cada archivo que Claude lee cuesta cuota.
2. **Escribir el plan como especificación** en `.superpowers/minimax/<slug>/plan.md`, con la forma de abajo. El código lo escribe MiniMax; Claude escribe el **test de aceptación completo** (o los tests de aceptación en `tests/`, commiteados antes de sellar, para que MiniMax no pueda cambiarlos sin que se vea en el diff). Antes de sellar, evalúa si la solución amerita un patrón de diseño documentado en Refactoring Guru: si propone uno, cita su regla de conveniencia y su enlace oficial (ver «Regla de arquitectura: patrones»).
3. **Sellar:** `bash $S/claude-arquitecto.sh sellar <slug>`.
4. **MiniMax construye:** `bash $S/minimax-construye.sh <slug>`. Corre headless en modo `bypassPermissions`, con todas las herramientas. Publicar solo cuando el objetivo lo incluya y haya pasado la revisión. El estado se escribe en `~/.local/state`; si el entorno impone un límite real, informar su causa.
5. **Revisar:** `bash $S/claude-arquitecto.sh revisar <slug>`.
   - Si sale 2, volver al paso 4: MiniMax recibe la revisión.
   - Si sale 1 con `BLOQUEO`, Claude corrige el plan y vuelve a sellar.
   - Si un límite real del entorno impide una verificación, probar una alternativa disponible y registrar la evidencia o el impedimento concreto en `verificacion.txt`. No añadir un sandbox al constructor.

**Forma del plan:**
- `## Diagnóstico`, con archivo:línea.
- Una sección `## Tarea N` por tarea, con:
  - los archivos exactos;
  - las firmas, los contratos y los fragmentos críticos exactos (regex, SQL, config);
  - el test completo, escrito primero;
  - el comando de verificación y su salida esperada;
  - los criterios de aceptación.
- `## Fuera de alcance`.
- La última línea dice `PLAN_LISTO`.

## Regla de arquitectura: patrones de diseño (anti-*patternitis*)

Vale en las dos direcciones: en la sesión MiniMax (Dirección A) y en la sesión Claude (Dirección B).

- **Antes de sellar el plan**, el arquitecto evalúa si la solución amerita la introducción de un patrón de diseño documentado en [Refactoring Guru](https://refactoring.guru/). Si propone un patrón, debe citar la **regla de conveniencia** (consulta `claude-arquitecto.sh patron <nombre>`) y el **enlace oficial**.
- **Prohibido introducir patrones por capricho o anticipación prematura (evitar *patternitis*)**: solo se propone un patrón cuando existan **al menos 3 casos concretos** en el diagnóstico o un **acoplamiento probado**.
- Un patrón sin regla de conveniencia citada no se propone: es ruido con nombre, no diseño.

## Cómo ahorra Claude (automático)

- **Compuertas mecánicas antes de cualquier modelo.** Sin cambios desde la base, o sin `verificacion.txt`, se pide CAMBIOS sin gastar una llamada. Con `bloqueo.md`, se pide re-planificar.
- **Modelo según la ronda.** La ronda 1, o la que viene después de un revisor que no fue Claude, la revisa Opus completa. Las siguientes las revisa Sonnet, **solo sobre el diff incremental** desde la última revisión.
- **Si Opus se queda sin cuota, se prueba Sonnet** antes de salir de Claude.
- **Enfriamiento:** un proveedor sin cuota no se vuelve a llamar hasta que vence (`ARQ_ENFRIAMIENTO_MIN`).
- **Re-plan automático.** Si un ítem vuelve marcado `[REPETIDO]` (MiniMax lo falló dos veces), el arquitecto reescribe el plan con una instrucción **distinta** (plan v2, v3), conservando la base y la ronda. Hasta `ARQ_MAX_REPLANES` (2).

## Salidas de `revisar`

| Código | Significa | Siguiente paso |
|---|---|---|
| 0 | APROBADO final (Claude, o Codex fuera de zona sensible) | Mostrar la evidencia: verificación y diff |
| 2 | CAMBIOS (si dice `REPLAN`, el plan cambió) | Corregir cada ítem de `revision-N.md` (A) o volver a correr `minimax-construye` (B) |
| 3 | Rondas agotadas (4 por defecto) | Diagnosticar el historial, continuar tareas independientes y reportar el bloqueo si persiste |
| 4 | APROBADO-PROVISIONAL (aprobó MiniMax, o Codex en zona sensible) | Se puede seguir en local; **nada de push ni merge** hasta `confirmar <slug>` |
| 5 | Zona sensible y solo queda MiniMax | Consultar `estado`, probar las alternativas disponibles y continuar trabajo independiente |
| 6 | Nadie en la cadena tiene cuota | Consultar `estado`; continuar trabajo independiente y reportar la falta de cuota |
| 1 | Error (incluye `BLOQUEO`) | Leer el mensaje; re-planificar con más contexto |

**Zonas sensibles** (`scripts/zonas-sensibles.txt`, ERE sobre las rutas del diff):
- migraciones;
- policies, middleware, auth, login y permisos;
- `routes/`;
- CI;
- infraestructura y Docker;
- CSP, cifrado y tokens;
- hooks.

MiniMax no puede aprobarlas, y lo que aprueba Codex en ellas queda provisional.

## Otros comandos

- `claude-arquitecto.sh confirmar <slug>`: Claude (Opus) revisa completo lo que quedó provisional, sin tope de rondas. Si aprueba, lo saca de la cola.
- `claude-arquitecto.sh pendientes`: lista la cola provisional del repo.
- `claude-arquitecto.sh estado [slug]`: muestra la cadena, las cuotas en enfriamiento, los pendientes y la versión, ronda y revisor de la tarea.
- `claude-arquitecto.sh patron <patron_o_smell>`: ficha técnica de un patrón de diseño o code smell de [Refactoring Guru](https://refactoring.guru/): qué problema resuelve, cuándo conviene usarlo, cuándo **NO** conviene y el enlace oficial. Es local y offline: lee el catálogo del disco (`REFACTORING_GURU_CATALOG`, `~/.config/universal-pattern-detector/refactoring_guru_catalog.json` o `~/Dev/api-exports/refactoring-guru/catalog.json`) y, si no hay ninguno, un catálogo mínimo embebido en el script. No llama a ningún modelo ni sale a internet: responde en milisegundos y funciona en cualquier directorio, incluso fuera de un repo git. Si el patrón no existe, sale con código 1 y lista los slugs disponibles.

Cuando vuelve la cuota de Claude, lo primero es `pendientes` y `confirmar`. El hook de sesión lo recuerda.

## Reglas

- Los criterios de aceptación y el alcance se conservan. MiniMax decide la implementación; si el diagnóstico exige cambiar el plan o los tests de aceptación, lo replanifica con el arquitecto sin pedir permiso al usuario.
- La tarea se cierra solo con `VEREDICTO: APROBADO` y salida 0. Una salida 4 no cierra nada.
- Nunca editar el plan ni las revisiones para pasar la revisión. Las copias del repo se restauran desde el estado sellado.

| Pensamiento | Realidad |
|---|---|
| "Ya sé cómo arreglarlo, no necesito plan" | MiniMax dando vueltas sin plan fue el problema original. Planifica. |
| "Es una línea, la edito yo (Claude)" | Claude no edita código. Especifica y delega; si de verdad es trivial, que César fije `ARQ_LINEAS_TRIVIALES`. |
| "Pruebo una cosa más antes de re-planificar" | El segundo intento fallido es la señal para re-planificar con el error. |
| "Este ítem de la revisión no aplica" | Corrígelo o re-planifica explicando por qué. No lo saltes. |
| "Salió 4, ya está aprobado" | Es provisional. Sin `confirmar` no hay push ni merge. |
| "MiniMax revisándose 5 veces llega al nivel de Claude" | No: comparte los mismos puntos ciegos. Por eso existen Codex, el panel con focos distintos, las compuertas y la confirmación posterior. |

## Variables de entorno

| Variable | Defecto | Uso |
|---|---|---|
| `ARQUITECTO_CADENA` | `claude,claude-api,codex,minimax` | Orden de los arquitectos |
| `ARQ_API_KEY_FILE` | `~/.config/anthropic/arquitecto-api.key` | Archivo con la API key de la consola de Anthropic (0600). Si falta, `claude-api` se salta sin error |
| `ARQ_API_MAX_USD` | `2` | Tope de gasto en USD por consulta al API; va al flag `--max-budget-usd` |
| `CLAUDE_ARQUITECTO_MODEL` / `CLAUDE_REVISOR_MODEL` | `opus` / `sonnet` | Plan y revisión completa / rondas incrementales |
| `CODEX_ARQUITECTO_MODEL` | — | `-m` de Codex |
| `COPILOT_ARQUITECTO_MODEL` / `COPILOT_REVIEW_MODEL` | `gpt-6.1-sol` | Modelo top de Copilot usado solo como último arquitecto/revisor |
| `ARQ_CODEX_FINAL` | `1` | `0`: toda aprobación de Codex queda provisional |
| `CODEX_SIN_AISLAR` | — | `1`: Codex sin `bwrap` (no recomendado) |
| `ARQ_ENFRIAMIENTO_MIN` | `30` | Minutos sin volver a llamar a un proveedor sin cuota |
| `ARQ_PATRON_CUOTA` | (ver script) | ERE que reconoce los errores de cuota |
| `MINIMAX_ARQ_PASADAS` | `3` | Rondas crítica→refinado del plan MiniMax |
| `ARQ_REPLAN_AUTO` / `ARQ_MAX_REPLANES` | `1` / `2` | Re-plan por `[REPETIDO]` |
| `ARQ_ZONAS_FILE` | `scripts/zonas-sensibles.txt` | Zonas sensibles |
| `REFACTORING_GURU_CATALOG` | — | Ruta al JSON con el catálogo de Refactoring Guru que lee `claude-arquitecto.sh patron` |
| `CLAUDE_ARQUITECTO_MAX_RONDAS` | `4` | Tope de rondas de `revisar` |
| `MINIMAX_PERMISOS` / `MINIMAX_SIN_MCP` / `MINIMAX_MAX_TURNOS` | `bypassPermissions` / — / `150` | Lanzamiento de `minimax-construye` |
| `ARQUITECTO_ESTRICTO` / `ARQ_LINEAS_TRIVIALES` | `1` / `0` | Hook que impide a Claude editar código |
| `ARQ_HOOK_DESACTIVADO` | — | `1`: el hook de sesión no inyecta nada |

## Encaje en el flujo único (2026-10-23)

Esta skill es el motor del flujo único descrito en `~/.claude/CLAUDE.md` para sesiones Claude y MiniMax. Reemplaza a
`.agent-loop-state.md` y al "PROTOCOLO FULL AUTO" que agregó Gemini. Lo que se suma al ciclo de arriba:

- **Antes de `revisar`**, además de los comandos del plan, van a `verificacion.txt`:
  - `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: escáneres estáticos sobre el diff. Salida 1 = hallazgo alto,
    se corrige antes de revisar.
  - Del detector de patrones solo se justifica un refactor cuando el hallazgo viene con `conveniencia.conveniente == true`:
    los `false` son sugerencias, no trabajo pendiente. La regla que explica cada caso sale de `claude-arquitecto.sh patron <nombre>`.
  - No ejecutes `copilot-review` como paso paralelo si queda saldo en otro arquitecto: Copilot ya es el último
    proveedor de `claude-arquitecto.sh` y planifica/revisa solo cuando los anteriores no están disponibles.
    Si Copilot termina revisando, su aprobación queda provisional y requiere `confirmar` antes de push/merge.
- **Al salir 0:** informe corto en `~/Dev/reports/<muni|personal>/<repo>-<slug>.md` y
  `avisar-telegram "<repo>: <slug> aprobado"` (solo estado y nombres).
- **Rondas de CAMBIOS** (salida 2), replanes y confirmaciones del arquitecto se ejecutan sin preguntar. Push, merge y producción siguen el alcance autorizado, con las revisiones aplicables. Salidas 3/5/6 son bloqueos técnicos: continuar lo independiente y reportar lo que no se pudo completar.

**agy (Antigravity) todavía no es eslabón de la cadena.** `proveedores.sh` acepta solo
`claude|claude-api|codex|minimax`. Mientras no se implemente, agy se usa únicamente vía `frontier-architect` para
consultas sueltas. Los nombres reales de modelo en agy son `claude-opus-5-5-high`, `gemini-4-argon-high`, etc.
(`agy models`).
