# Anexo del carril `asterisk-endurecido-r3` — ronda 5 (veredicto CAMBIOS)

Fecha: 2026-12-10. Worktree `/home/cesar/ai-worktrees/asterisk-endurecido-r3`, rama
`ci/asterisk-endurecido-r2`. Sin push, sin PR, sin merge.

## Qué se aplicó (ítem 1, `[REPETIDO]`)

`c7` comparaba el bloque `env:` del humo contra los once pares usando la vista sin comentarios
(`$WFA`), así que un comentario dentro del bloque pasaba desapercibido. Ahora `_env_del_humo()`
lee el **archivo original** y localiza el bloque por su pareja (el `env:` que va justo antes del
`run:` que ejecuta el humo), de modo que el bloque se compara entero, comentarios incluidos.

- TDD: primero se invirtió la expectativa de `m24` (rojo: `not ok 25`), después se implementó el
  bloque original (verde: `26/26 ok`).
- `m24` ahora exige que un comentario dentro de `env:` rompa `c7`.
- Las dos mutaciones que nombra el plan siguen detectadas: `m21` (variable comentada → `c7`) y
  `m22` (comando comentado → `c8`).
- `ci-imagen.bats` 12/12, suite final 98/98, mutaciones 26/26, `actionlint` 0, escáneres 0 ALTO
  y 0 MEDIO.

## Qué NO se aplicó (ítems 2 a 6) y por qué

Los cinco ítems piden deshacer trabajo de **otros carriles sobre esta misma rama**, cada uno
sellado y aprobado por un arquitecto:

| Ítem | Qué pide | A quién pertenece |
|---|---|---|
| 2 | borrar `c11` y `c12` de `ci-imagen.bats` | carril `r4` (plan «endurecer `ci-imagen.bats` con criterios exactos») |
| 3 | borrar `ci-imagen-mutaciones.bats` | carril `r4` (su Tarea 1; 22 casos) |
| 4 | borrar `humo-tuberias.bats` | carril `r6` |
| 5 | revertir `humo.sh` | carriles `r5` (SIGPIPE) y `r6` (registros CDR/CEL) |
| 6 | revertir `humo-transcripcion.sh` | carril `r5` |

Evidencia (estado sellado, sólo lectura):

- `~/.local/state/minimax-arquitecto/asterisk-endurecido-r3-d101aea13522/asterisk-endurecido-r4/revision-3.md`
  → **VEREDICTO: APROBADO** (cubre `ci-imagen-mutaciones.bats` y `ci-imagen.bats` con `c11`/`c12`).
- `~/.local/state/minimax-arquitecto/asterisk-endurecido-r3-d101aea13522/asterisk-endurecido-r6/revision-1.md`
  → **VEREDICTO: APROBADO** (cubre `humo.sh` y `humo-tuberias.bats`, con la corrida real de CI
  `48643472558` en verde).
- El plan de `r4` dice explícitamente que es la continuación de este carril: «El carril r3 escaló
  tras 4 rondas de Codex… Esas rondas se revisaron contra un plan que reescribió el replan
  automático, no contra el sellado. Este carril **no** las rehace».

Revertir esos archivos deshacería correcciones ya validadas en CI real (el falso rojo por SIGPIPE
con `pipefail` y la comprobación de registros CDR/CEL que importa por Ley 21.719) y rompería la
regla de conservar el trabajo ajeno en sesiones paralelas sobre el mismo repo.

El plan sellado de este carril quedó superado por el de `r4` (mismo archivo, mismo objetivo), que
es lo que la propia evidencia de `r4` reconoce. Por eso el único ítem aplicable era el 1.

## Commits de este carril

- `fa5b0814` — las dos mutaciones del plan y el bloque `env:` exacto quedan como pruebas
  permanentes.
- `c07447e7` — `c7` compara el bloque `env:` del archivo original, con los comentarios dentro.
