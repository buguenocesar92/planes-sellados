# release-main-head-toctou: release-main.sh solo fusiona a main el commit cuyos checks verificó

Rama `bugfix/release-main-head-toctou`, apilada sobre `bugfix/mergers-todo-skipped-main` (PR #35, que contiene la
#34) en `b59bd6e`. Reutiliza `gate_pr_checks_verdes` y `gate_head_intacto` de `gate-8a51.sh` tal como están en esa
base: **este plan no toca `gate-8a51.sh`**.

## Diagnóstico

`release-main.sh` (en `b59bd6e`) decide así cuando `MERGEAR=1`:

1. `release-main.sh:41` verifica los checks del release con `gate_pr_checks_verdes "$r" "$pr"`. La función pregunta
   por el PR, no por un sha: mide los checks del head que el PR tenga **en ese instante**.
2. `release-main.sh:50` lee el head (`gh pr view … --json headRefOid`) **después** de esa verificación.
3. `release-main.sh:54` fusiona con `gh pr merge … --match-head-commit "$head_pr"`.

El agujero (TOCTOU): si llega un push al release entre el paso 1 y el paso 2, los checks verdes eran del commit A,
el head leído es el commit B y `--match-head-commit B` coincide con el head actual, así que GitHub fusiona a `main`
un commit que nadie verificó. El atado al head existe, pero está atado al commit equivocado: al leído después de
verificar y no al verificado. Los repos municipales no tienen ramas protegidas, así que GitHub no lo frena.

Además `release-main.sh:51` solo rechaza un head vacío: si `gh pr view` imprime otra cosa (`null`, un error HTTP
en stdout, un valor que empieza por `--`), ese texto viaja como argumento de `gh pr merge`.

Los otros motores ya lo hacen bien y son el patrón a seguir: `merge-verdes.sh:33` lee el sha **antes** de
`gate_pr_checks_verdes` (`merge-verdes.sh:36`), comprueba `gate_head_intacto` (`merge-verdes.sh:42`) y fusiona
atado a ese sha (`merge-verdes.sh:43`). `gate_head_intacto` está en `gate-8a51.sh:182` (0 = el head sigue siendo
el leído, 1 = cambió, 2 = no verificable).

Test rojo medido por el arquitecto sobre `b59bd6e` con
`bats .superpowers/minimax/release-main-head-toctou/tests/test-release-main-head.bats`: 8 tests, **6 rojos**
(1, 2, 4, 5, 6 y 8) y 2 verdes (3 y 7, que son guardas de regresión y ya pasan). El rojo 2 es el agujero tal cual:
la fusión sale con `--match-head-commit bbbb…` cuando los checks vistos eran de `aaaa…`.

Lo que **no** está en este repo (comprobado con `git ls-tree -r` en todas las ramas y con `find`):
`merge-4a.sh` y `produccion-2026-10-13.sh` / `produccion-2026-10-14.sh` viven en otro repositorio
(`buguenocesar92/scripts`, checkout `~/Dev/scripts`), y `ci-xeon-personal` no es una carpeta de este repo sino un
segundo clon del mismo (`~/Dev/scripts/ci-xeon-personal`, en `main`): recibe el arreglo con un `git pull` cuando
esta rama se fusione. Ninguno de los tres entra en este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es mover una lectura unas líneas más arriba y llamar a una
  función del gate que ya existe; es un arreglo de causa en un solo script, sin casos repetidos que unificar.

## Tarea 1: el head se lee antes de los checks, se comprueba después y la fusión se ata a ese sha

Archivos (exactamente estos tres, ninguno más):

- `release-main.sh` (se modifica)
- `tests/test-release-main-head.bats` (nuevo: copia **byte a byte** de
  `.superpowers/minimax/release-main-head-toctou/tests/test-release-main-head.bats`; no se edita ninguna de las dos)
- `tests/test-release-main-checks.bats` (se modifica solo el `gh` falso, tres cambios exactos, abajo)

### Contrato de `release-main.sh`

Por cada repo, en este orden:

1. Como hoy hasta la lectura de `info` (`mergeable mergeStateStatus`).
2. **Antes** de `gate_pr_checks_verdes`, leer el head del release en `head_pr`, con el mismo comando de hoy y el
   token municipal: `GH_TOKEN="$T" gh pr view "$pr" -R "muni-graneros/$r" --json headRefOid --jq .headRefOid`
   (stderr descartado). Si `gh` sale distinto de 0, `head_pr` queda vacío. La lectura se hace siempre, con o sin
   `MERGEAR`; un head ilegible **no** cambia la línea de informe cuando no se va a fusionar.
3. `gate_pr_checks_verdes` y el `printf` del informe, sin cambios.
4. Con `MERGEAR=1`, `AUTORIZAR_MAIN=1`, checks `verdes` e `info` que empieza por `MERGEABLE`:
   - si `head_pr` no cumple exactamente `^[0-9a-f]{40}$` (comparación de bash `[[ =~ ]]`, sin `grep`): imprimir
     ` → BLOQUEADO: no se pudo leer el head del release (fail-closed)` y no llamar a `gh pr merge`;
   - si no, llamar `GH_TOKEN="$T" gate_head_intacto "$r" "$pr" "$head_pr"` con su stderr descartado (el informe es
     una línea por repo) y mirar su código de salida:
     - `1`: imprimir un texto que empiece por ` → BLOQUEADO: el head del release cambio` y termine en
       `(fail-closed)`; no llamar a `gh pr merge`;
     - cualquier otro distinto de `0`: imprimir un texto que empiece por
       ` → BLOQUEADO: no se pudo comprobar el head del release` y termine en `(fail-closed)`; no llamar a
       `gh pr merge`;
     - `0`: `gh pr merge "$pr" -R "muni-graneros/$r" --merge --match-head-commit "$head_pr"` como hoy, con los
       mismos mensajes ` → MERGEADA a main` / ` → FALLÓ el merge`.
5. El resto (`→ no se mergea todavía`, `→ BLOQUEADO` por `AUTORIZAR_MAIN`, apertura del release) no cambia. El
   script sigue saliendo con 0 y escribiendo una sola línea por repo en stdout.

No se lee el head una segunda vez con `gh pr view` dentro del bloque de fusión: `head_pr` es el del paso 2.

La línea 2 del archivo (`# INDICE DE COMPROBACIONES (grep por nombre): …`) se actualiza: mismos nombres de
entrada y mismo formato `clave=texto Ln[,n]` separados por ` | `, con los números de línea reales tras el cambio
(cada línea citada tiene que contener el texto de su entrada), y una entrada nueva `intacto=gate_head_intacto L<n>`.

No se toca `GATE=/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh` ni `. "$GATE"` (un test existente los exige literales).

### Cambios exactos en `tests/test-release-main-checks.bats`

El script ahora exige un sha de 40 hexadecimales y comprueba el head por la API, así que el `gh` falso de este
archivo tiene que responder a eso. Solo estos tres cambios; ningún `@test` se toca, se borra ni se salta:

1. En el caso `"pr view"`: `echo abc123` pasa a `echo abc1230000000000000000000000000000000000`.
2. En el `case "$ruta"`, antes de la rama `*)`, una rama nueva:
   `repos/muni-graneros/demo/pulls/7) echo '{"number":7,"head":{"sha":"abc1230000000000000000000000000000000000"},"base":{"ref":"main"}}' ;;`
3. En `fusiona()`: la línea esperada termina en `--match-head-commit abc1230000000000000000000000000000000000`.

La copia histórica `.superpowers/minimax/mergers-todo-skipped/tests/test-release-main-checks.bats` no se toca.

### Test de aceptación (escrito primero, por el arquitecto)

`.superpowers/minimax/release-main-head-toctou/tests/test-release-main-head.bats`, ya commiteado. Sus 8 tests:

1. `test_release_head_se_lee_antes_de_los_checks_se_comprueba_despues_y_se_fusiona_ese`
2. `test_release_push_despues_de_verificar_los_checks_no_fusiona_el_commit_nuevo`
3. `test_release_push_entre_la_lectura_del_head_y_los_checks_no_fusiona`
4. `test_release_push_tras_la_ultima_comprobacion_lo_frena_match_head_commit`
5. `test_release_head_ilegible_o_mal_formado_no_fusiona`
6. `test_release_head_no_comprobable_tras_los_checks_no_fusiona`
7. `test_release_sin_MERGEAR_informa_y_no_fusiona_aunque_el_head_se_mueva`
8. `test_release_indice_de_comprobaciones_apunta_a_las_lineas_reales`

### Verificación

Rojo, antes de tocar `release-main.sh` (el test copiado falla):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh release-main-head-toctou 1 --rojo 'cmp .superpowers/minimax/release-main-head-toctou/tests/test-release-main-head.bats tests/test-release-main-head.bats && bats tests/test-release-main-head.bats'
```

Salida esperada: `verificar.sh` sale 0 (el comando falló: `not ok` en los tests 1, 2, 4, 5, 6 y 8).

Verde, después:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh release-main-head-toctou 1 'cmp .superpowers/minimax/release-main-head-toctou/tests/test-release-main-head.bats tests/test-release-main-head.bats && bats tests/test-release-main-head.bats tests/test-release-main-checks.bats && shellcheck -x release-main.sh tests/test-release-main-head.bats tests/test-release-main-checks.bats'
```

Salida esperada: exit 0, `1..17` con los 17 en `ok` (8 nuevos + 9 existentes), `shellcheck` sin salida.

### Criterios de aceptación

- Los 8 tests nuevos y los 9 de `tests/test-release-main-checks.bats` en verde; `shellcheck -x` sin avisos y sin
  directivas `disable` nuevas en `release-main.sh`.
- En `release-main.sh` hay una sola lectura de `headRefOid` y está antes de `gate_pr_checks_verdes`.
- Commit local único de la tarea con
  `git commit --only -- release-main.sh tests/test-release-main-head.bats tests/test-release-main-checks.bats`,
  mensaje en español con el porqué y sin ninguna atribución a una IA.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh release-main-head-toctou final '~/bin/carga-segura bats-release-main-head-toctou -- bash -c "cmp .superpowers/minimax/release-main-head-toctou/tests/test-release-main-head.bats tests/test-release-main-head.bats && bats tests/test-release-main-head.bats tests/test-release-main-checks.bats tests/test-gate-8a51-checks.bats tests/test-gate-8a51-pr-checks.bats tests/test-merge-verdes-checks.bats tests/test-merge-gated-checks.bats tests/test-fusionar-desde-develop-checks.bats tests/test-tren-checks.bats && shellcheck -x release-main.sh gate-8a51.sh tests/test-release-main-head.bats tests/test-release-main-checks.bats && git diff --quiet b59bd6e -- gate-8a51.sh"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh release-main-head-toctou final '~/bin/carga-segura rtf-release-main-head-toctou -- red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh release-main-head-toctou final '~/bin/carga-segura upd-release-main-head-toctou -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: los tres con exit 0.

`git diff --stat b59bd6e -- . ':!.superpowers'` tiene que mostrar solo tres archivos: `release-main.sh`,
`tests/test-release-main-head.bats` y `tests/test-release-main-checks.bats`.

`verificacion.txt` y los `revision-*.md` de `.superpowers/minimax/release-main-head-toctou/` **no se versionan**.

### Reglas de carga del equipo (obligatorias)

- Todo lo pesado (suites, escáneres) corre por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez y
  sin anidar un `carga-segura` dentro de otro.
- **Prohibido** definir, exportar o pasar cualquier variable `CARGA_MAX_*` (por ejemplo `CARGA_MAX_TRABAJOS` o
  `CARGA_MAX_HOLGADO`), editar `~/bin/carga-segura` o `~/.config/carga-segura.max`, o esquivar el cupo de otra
  forma. Si `carga-segura` espera, se espera.
- Prohibido tocar la skill `~/.claude/skills/minimax-con-arquitecto-claude/`, `~/.local/share/arquitecto-carriles/`,
  los hooks y cualquier archivo del arnés de revisión.
- No leer ningún `.env`. No hacer `push`, ni abrir, comentar o fusionar PR. No tocar el checkout
  `~/Dev/scripts/ci-xeon` ni ningún otro worktree.

## Fuera de alcance

- Cualquier archivo que no sea los tres de la tarea. En particular `gate-8a51.sh` (se reutiliza tal cual),
  `merge-verdes.sh`, `merge-gated.sh`, `fusionar-desde-develop.sh`, `tren.sh`, `cved-merge-release.sh` y
  `paso-cve.sh`: ya leen el sha antes de verificar y fusionan atados a él.
- `merge-4a.sh` y `produccion-2026-10-1*.sh`: están en el repo `buguenocesar92/scripts`, no en este. Necesitan su
  propio carril allá.
- `ci-xeon-personal`: es otro clon de este repo; se actualiza con `git pull` tras la fusión, no con código.
- Verificar los checks por sha en `release-main.sh` (cambiar `gate_pr_checks_verdes` por `gate_checks_verdes`):
  cambiaría qué API decide el verde (los estados de commit quedarían fuera) y no hace falta para cerrar la ventana.
- Ramas protegidas en los repos municipales, despliegue del arreglo al checkout vivo, push y PR (los hace el
  arquitecto tras la revisión).

PLAN_LISTO
