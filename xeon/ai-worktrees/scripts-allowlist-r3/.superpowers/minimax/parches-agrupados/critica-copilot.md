# Crítica del plan parches-agrupados por Copilot (29-nov)

Arquitecto: Fable 5.2 (retoma el plan que dejó Opus sin sellar). Crítico: Copilot (`copilot-worker`, cuenta
`buguenocesar92`, modelo `auto`, solo lectura sobre una copia con `plan.md` y `ci-xeon/cve-merge-gate`).

## Ronda 1: CRITICA: OBJECIONES (4)

1. **MEDIA — `.github` enlace simbólico** (bloque `--aplicar`: `mkdir -p` + `cp`): con `.github` como enlace en
   `develop`, `--aplicar` escribía a través del enlace, fuera del worktree, y un `git add` fallido dejaba restos.
   **Aceptada.** `evaluar` mira `git ls-tree <ref> -- .github .github/dependabot.yml` y con modo `120000` devuelve
   `manual` (ni diff ni `--aplicar`); `git add` entra en la misma condición que el commit, así que su fallo también
   deshace worktree y rama. Tests nuevos: uno en `agrupar-parches.bats` (directorio y archivo enlazados → `manual`) y
   uno en `agrupar-parches-aplicar.bats` (sale 1, sin worktree ni rama, nada escrito en el destino del enlace).
2. **ALTA — el gate da `verde` con todo `skipped`** (`ci-xeon/cve-merge-gate:408-419`) y el plan no impide aplicar la
   normalización mientras siga así. **Cierta, pero fuera del mandato de este carril** (no tocar `cve-merge-gate`). El
   script no publica nada (rama local sin push), así que la brecha no se abre aquí; queda escrita como condición para
   publicar en «Fuera de alcance» y como pendiente de César en el informe del carril.
3. **MEDIA — un hook del repo podría hacer push**. **No se cambia**: los hooks de los repos son de César (strix-guard,
   pint) y son los que validan el commit; desactivarlos (`core.hooksPath`) sería peor. El contrato ahora dice que el
   script no promete nada sobre lo que haga un hook, y queda en «Fuera de alcance».
4. **BAJA — `jq` requerido pero sin comprobar**. **Aceptada.** `command -v jq` al inicio → sale 1 «se necesita jq» sin
   evaluar nada; el test de dependencias lo cubre con un PATH que solo tiene `bash`.

Además, al releer el plan: la base de la rama estaba mal (apilada sobre `af6526e`, no sobre
`feature/automerge-parches`); se avanzó a `7f6f593` sin commits propios, y el «Estado» del contrato ahora cita el gate
ya construido con archivo:línea.

Comprobado después de las correcciones, con los bloques del plan transcritos fuera del repo: `agrupar-parches.bats`
14 ok; `agrupar-parches-aplicar.bats` 1 de 9 con el script de la Tarea 1 (rojo) y 9 ok con el de la Tarea 2; las dos
juntas 23 ok; `shellcheck -x` 0; `comprobar-patrones.sh` 0.

## Ronda 2 (plan corregido): CRITICA: OBJECIONES (2), las dos aceptadas

Copilot confirmó que las tres correcciones de la ronda 1 están en el código y en los tests, y agregó:

1. **MEDIA — `mkdir -p`/`cp` fuera de la condición**: con `.github` como archivo normal en la base, `set -e` cortaba
   sin `limpiar_wt` y quedaban worktree y rama (la corrida siguiente daba 3). **Aceptada, dos veces:** `evaluar`
   devuelve `manual` «.github no es un directorio» (test en `agrupar-parches.bats`), y escribir, `git add` y commit
   van en una sola condición que deshace todo si cualquiera falla.
2. **MEDIA — dos `--aplicar` simultáneos**: la corrida que fallaba al crear el worktree borraba por nombre el worktree
   y la rama recién creados por la otra. **Aceptada:** candado `flock -n` en `<repo>/.git/agrupar-parches.lock` antes
   de comprobar si existen; ocupado → 3 sin tocar nada. Test nuevo con el candado tomado.

Comprobado con los bloques del plan transcritos fuera del repo: 14 ok + 10 ok (24 juntas), rojo de la Tarea 2 con el
script de la Tarea 1 = 1 de 10, `shellcheck -x` 0.

## Ronda 3 (final): CRITICA: SIN_OBJECIONES

El primer intento agotó los 15 minutos sin respuesta (rc 124); el segundo, acotado a `evaluar` y al bloque
`--aplicar`, respondió: «Las tres correcciones están bien aplicadas: `evaluar` distingue enlaces simbólicos y
`.github` que no sea directorio; el candado se adquiere antes de comprobar o modificar worktrees y ramas; y los fallos
al escribir, hacer `git add` o commit activan la limpieza. No encuentro errores nuevos demostrables de gravedad alta o
media.»
