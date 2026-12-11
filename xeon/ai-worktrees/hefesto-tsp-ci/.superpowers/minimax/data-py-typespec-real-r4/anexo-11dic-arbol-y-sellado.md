# Anexo 11-dic-2026 — carril `data-py-typespec-real-r4` (worktree `hefesto-tsp-ci`)

## Qué estaba mal y qué se hizo

El carril se construyó el 4-dic con `HEAD` en `0b9c91af`. Después el merge de `origin/develop`
movió la rama `ci/data-py-typespec-real` de `0b9c91af` a `72564fce`, y el worktree quedó con un
árbol que ya no era el del plan. La revisión 2 lo señaló («El árbol real no coincide con el plan:
`HEAD` es `52361780`, no `0b9c91af`»). El código nunca estuvo en discusión.

Correcciones aplicadas (el código no cambia):

1. **Árbol**: `git checkout --detach 0b9c91af` en este worktree. La rama publicada
   `ci/data-py-typespec-real` **no se tocó**: sigue en `72564fce`, que es lo que ve el PR #214.
   El worktree queda detached; para volver a la rama: `git checkout ci/data-py-typespec-real`.
2. **Locale**: el plan espera orden por bytes y el host tiene `LANG=es_ES.UTF-8` (colación que
   ignora la puntuación). `LC_ALL=C` como prefijo no alcanza al `sort`; hay que **exportar**
   `LC_ALL=C` en el entorno de `verificar.sh`. La cadena del comando no cambia.
3. **Base del sellado**: se sella con `HEAD` en `c4830398` (base del carril completo) para que la
   revisión vea el diff de los tres commits del carril y no un diff vacío.

## Sellado

`ARQ_CRITICA_PLAN=0`: no había crítico disponible (copilot sin créditos, deepseek 402, opus no se
llama desde sesión MiniMax, `agy2` y `agy` con 429 de cuota individual). El porqué, con las cuatro
constancias, queda escrito en el `## Crítica previa al sellado` del plan.

## Resultado de la corrida

- Evidencia: seis bloques nuevos anexados a `verificacion.txt` (Tarea 1 + las cuatro verificaciones
  finales + el paso «solo arquitecto» del run de CI), todos `exit=0`; espejo idéntico byte a byte.
- `comprobar-entrega.sh` con base `c4830398`: sin motivos (exit 0).
- Revisión ronda 1: **codex** → `VEREDICTO: APROBADO`. Como el diff toca `.github/workflows/`, la
  aprobación queda **provisional** y el slug está en la cola de `confirmar`.
- La confirmación cruzada no tiene casa disponible hoy: `agy` y `agy2` responden `429 Individual
  quota reached. Resets in 52h29m`; `copilot-worker` con `buguenocesar92` da `gh copilot rc=1`
  (sin créditos); MiniMax está excluida en `confirmar` (es la casa que construyó) y la skill la
  bloquea ante zona sensible; Codex es el que aprobó; Claude no se llama en la sesión MiniMax.

## Qué NO se hizo

- No hay commit nuevo: el plan lo pide así («este r4 solo produce evidencia, sin commits») y
  `.superpowers/` está ignorado, así que no hay nada commiteable.
- No se hizo push, PR ni merge.
- No se tocó la rama publicada ni el worktree `hefesto-tsp-ci-sellado` (que tiene su propio carril).
