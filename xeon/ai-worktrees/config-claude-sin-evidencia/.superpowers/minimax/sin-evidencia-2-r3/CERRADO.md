# CERRADO — sin-evidencia-2-r3, 2026-12-10

Estado: **APROBADO**. Revisión 1 (Codex) y confirmación de revisión 2 (Claude/Opus), que es la
definitiva porque el cambio toca zona sensible (`skills/minimax-con-arquitecto-claude/`).

Cierra el carril `sin-evidencia-2`, cuyo plan sellado se contradice a sí mismo: su patrón
(`(^|[^0-9])0 archivos analizados|No tests found|…`) casa con los nombres de sus propios tests, así
que con el `verificar.sh` revisado esa verificación da `exit=66` y no `exit=0` (lo Paypal
constató el revisor en `sin-evidencia-2-r2/revision-1.md`, ítem 2). El patrón y el archivo de test
son los del plan `sin-evidencia-3` (APROBADO), más los dos arreglos de la revisión 2 de
`sin-evidencia-2`: el aviso toma solo la primera coincidencia (`head -n1`) y el `exit=66` queda
documentado en la cabecera.

Slugs anteriores del mismo trabajo (quedan superseded, con su historial de revisiones en el estado):

- `sin-evidencia-2`: última revisión = CAMBIOS (ronda 4, Codex).
- `sin-evidencia-2-r2`: última revisión = CAMBIOS (ronda 1, Codex).

Commits del carril (rama `feature/sin-evidencia`, base `58e5421`):

- `97833a8` tests: el aviso SIN EVIDENCIA en una sola línea (rojo).
- `9393dec` verificar.sh: primera coincidencia (`head -n1`) y `exit=66` en la cabecera.
- `29929bd` tests: se restituye el archivo de test del plan sin-evidencia-2 (rojo) — reverted in `fd87c80`.
- `c9e0c81` verificar.sh: el patrón vuelve al valor exacto del plan sin-evidencia-2 — reverted in `fd87c80`.
- `429b4ef` SKILL: el aviso guarda la primera coincidencia.
- `fd87c80` verificar.sh: vuelve el patrón anclado (el plan sin-evidencia-2 se contradice).
- `201f334` SKILL: el patrón está anclado a la forma real de la salida.

Nada se publicó: sin push, sin PR, sin merge. `feature/sin-evidencia` es una rama de trabajo local
(origen `~/config-claude.git`); el patrón anclado y el `se7` ya están en `feature/aprobado-modelo` y
`feature/sin-evidencia-aserciones`, que son las ramas que entran a `main`. Para que los arreglos de
este carril lleguen a `main` hay que llevarlos a `feature/sin-evidencia-aserciones` (cherry-pick de
`97833a8` y `9393dec`): ese trabajo no se hizo aquí porque el encargo fue sin push, PR ni merge.

Pendiente de una decisión de César (fuera del alcance de este carril):

- La compuerta de entrega instalada (`~/.config-claude`) exige que `universal-pattern-detector`
  salga 0 cuando cambia código, y un `exit=0` de ese escáner sobre un diff de bash y bats no es
  evidencia (analyza 0 archivos). El plan lo deja fuera de alcance y la corrección está en
  `feature/aprobado-modelo` (la compuerta acepta un plan que declara «## Sin universal-pattern-detector»),
  pero esa compuerta no está instalada: instalarla es cosa del Brain, con su aprobación.
- Instalar el `verificar.sh` de este trabajo en `~/.config-claude` (para que el `exit=66` exista
  fuera de este worktree).
