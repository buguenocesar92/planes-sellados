# config-claude: Copilot revisa primero

Fecha: 2026-11-03. Estado: aprobado (salida 0, Codex) en la rama `feature/copilot-revisor-primero` de
`~/.config-claude`. Sin push ni merge: el plan los deja fuera de alcance y la skill viva no cambia hasta que
la rama se integre.

## Cambios
- `comun.sh`: la cadena por defecto de la sesión Claude pasa a `copilot,codex,claude,claude-api,minimax`.
  La sesión MiniMax no cambia (nunca se llama a Claude). `ARQUITECTO_CADENA` explícita sigue mandando.
- `claude-arquitecto.sh`: `ARQ_COPILOT_FINAL` (por defecto 1) decide si la aprobación de Copilot es final
  fuera de zona sensible o siempre provisional; en la sesión MiniMax también vale.
- `claude-arquitecto.sh`: `confirmar` es cruzado en las dos sesiones. La cadena sale de la de la sesión
  menos tres: MiniMax (quien construyó), el proveedor pendiente (nadie se autoaprueba) y su hermano de
  proveedor de modelo (`codex` ↔ `copilot`, que comparten pesos y puntos ciegos).
- `proveedores.sh`: si la ruta del repo no casa con `~/Dev/muni` ni `~/Dev/personal`, la entidad de Copilot
  se resuelve por el repo real (`git rev-parse --git-common-dir`, no el remoto `origin`, que es
  reescribible). Si tampoco casa, no se adivina: Copilot se salta.
- `SKILL.md`: tablas de cadenas, salidas de `revisar`, variables de entorno y `confirmar` al día.

## Por qué
Copilot sale de la cuenta de Copilot Business de la entidad, no del saldo de Claude: revisar con él no gasta
arquitectos de pago. Además, Codex y Copilot comparten proveedor de modelo, así que no son segunda opinión
independiente el uno del otro: `confirmar` nunca los cruza.

## Verificación
- 291 tests bats de la skill en verde, más `shellcheck -x` y `bash -n` de los tres scripts con código 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: 0 hallazgos ALTO y 0 MEDIO.
- Un commit por tarea (4 commits), cada uno con la suite completa en verde en su propio estado.
- 5 rondas de revisión del arquitecto: 4 con CAMBIOS (cada hallazgo, corregido) y la última con APROBADO.

## Límites
- La entidad de Copilot se resuelve por el repo real, no por el remoto: si alguien reescribe el `origin`, la
  clasificación por ruta sigue siendo la que manda.
- `ARQ_COPILOT_FINAL=0` deja toda aprobación de Copilot provisional: sirve para volver al comportamiento
  viejo sin tocar el código.
