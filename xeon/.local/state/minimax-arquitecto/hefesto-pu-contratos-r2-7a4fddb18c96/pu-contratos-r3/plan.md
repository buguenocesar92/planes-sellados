# (r3, carril c06, 10-dic) PU contratos: traer develop a la rama, re-verificar las Tareas 1–6 sobre la base nueva y publicarlas; las Tareas 7–8 salen a un slug de seguimiento

Rama `feature/pu-contratos-r2`, worktree `/home/cesar/ai-worktrees/hefesto-pu-contratos-r2`, repo `Hefesto-spa/hefesto-scaffold`.
Plan anterior sellado: `.superpowers/minimax/pu-contratos-r2/plan.md` (manda para el **contenido** de las Tareas 1–6; este
plan no lo reescribe ni cambia ningún archivo de producto).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic-2026)

1. **Las Tareas 1–6 del r2 están construidas y en verde sobre la base vieja.** `git log --oneline a62d497a..HEAD` da 6
   commits: `6bad57dc` (orden), `0943a616` (orden-resultado), `01c583b5` (estado-nodo), `39c8a8e4` (aceptacion),
   `8ea1db7a` (derechos), `7a3431ba` (`Entitlements` PHP). `.superpowers/minimax/pu-contratos-r2/verificacion.txt`
   tiene rojo→verde de las tareas 1, 2, 4, 5 y 6 (la 3 solo verde) y `tarea=final` `cd schemas && npm test` con exit 0.
   No tiene la parte PHP de la verificación final (pest + phpstan como `final`), ni `red-team-fuzzer` ni
   `universal-pattern-detector`. No hay revisión ni PR.
2. **Las Tareas 7–8 siguen bloqueadas.** `bloqueo.md` del r2: necesitan `schemas/catalogo-modulos/v1.json`, que vive
   solo en PR #155 (`feature/fabrica-f1-catalogo`, cabeza `976461c3`). Hoy: `gh pr view 155` → `state: OPEN`,
   `mergedAt: null`, sin actividad desde el 4-dic. `git cat-file -e origin/develop:schemas/catalogo-modulos/v1.json`
   → `fatal: ruta ... no existe`. #155 no es de este carril: no se fusiona ni se copia.
3. **La rama está 653 commits detrás de `origin/develop`** (`git rev-list --left-right --count origin/develop...HEAD`
   → `653 6`; base `a62d497a`, develop `8b0321ca` del 6-dic). La compuerta de publicación exige `behind_by=0`.
   `git merge-tree --write-tree origin/develop HEAD` sale 0 (sin conflictos). Ninguno de los 28 archivos de la rama
   existe en develop (comprobado archivo por archivo con `git cat-file -e origin/develop:<ruta>`).
4. **Lo que develop cambió y toca a esta rama** (`git diff a62d497a origin/develop -- <archivos que usan las Tareas>`):
   - `packages/hefesto-php/composer.json`: `filament/filament ^5.10.1 → ^5.12.3` y `phpstan/phpstan ^2.1 → ^2.4` en
     `require-dev`. `vendor/` y `composer.lock` del paquete están ignorados (`packages/hefesto-php/.gitignore`), así que
     el `vendor/` actual del worktree se resolvió con las restricciones viejas y hay que volver a resolverlo.
   - `.github/workflows/esquemas-ui.yml`: solo `runs-on` pasa a `ubuntu-24.04` fijo. No afecta a los tests.
   - `schemas/package.json` y `schemas/package-lock.json`: sin cambios (`ajv` 8.20.0 igual).
   - `packages/hefesto-php/tests/Pest.php`, `tests/EsqueletoTest.php`, `src/Core/NucleoServiceProvider.php`,
     `phpstan.neon`: sin cambios.
5. **Zona sensible: no.** Ninguna ruta del diff contra develop casa con `scripts/zonas-sensibles.txt` (comprobado con
   `grep -E -f`, salida 1). Tras el merge, el diff contra develop son exactamente los 28 archivos de las Tareas 1–6.
6. `.superpowers/` está en `.gitignore:54` de develop: los planes no se versionan ni entran al PR.

**Decisión de arquitectura:** publicar ahora las Tareas 1–6 (son autónomas: el r2 ya decía «Tareas 1–6 NO dependen de
#155») y llevar las Tareas 7–8 a un slug de seguimiento `pu-contratos-catalogo` que se planifica cuando #155 esté en
develop. Esperar a #155 deja 1735 líneas probadas sin integrar y cada día más lejos de develop. Se trae develop con
**merge** (no rebase): la rama no está publicada, pero un merge no reescribe los 6 commits ya verificados y deja la
evidencia del r2 apuntando a commits que siguen existiendo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Este plan no cambia código: integra develop y vuelve a correr la
  verificación. No hay variantes ni acoplamiento que resolver.

## Base de la revisión (lo prepara el arquitecto antes de sellar)

`revisar` compara contra el HEAD guardado al sellar. Para que la revisión vea **exactamente los 28 archivos de las
Tareas 1–6** (nunca revisados) y no los 653 commits de develop, el arquitecto sella con el worktree en
`origin/develop` = `8b0321ca655caa2be13d2ec341715f1e7d660e09` (`git switch --detach 8b0321ca…`, sellar,
`git switch feature/pu-contratos-r2`; el árbol está limpio y `.superpowers/` está ignorado, así que no se pierde nada).
Por eso el merge de la Tarea 1 usa **ese SHA literal** (`DEV=8b0321ca655caa2be13d2ec341715f1e7d660e09`), no
`origin/develop`: si develop avanza entretanto, la base de la revisión sigue siendo la misma y el orquestador trae el
avance nuevo en un plan r4 antes de publicar. Tras el merge, `git diff $DEV HEAD` = los 28 archivos, y la zona sensible
se mide sobre ellos (ninguno casa con `zonas-sensibles.txt`).

**Prerrequisito de la construcción (lo cumple el arquitecto antes de delegar):** el worktree está de vuelta en la rama:
`git rev-parse --abbrev-ref HEAD` = `feature/pu-contratos-r2` y `git rev-parse HEAD` =
`7a3431baa7d7194d493588353cb9709416b459eb` (medido el 10-dic tras sellar). El constructor no hace `git switch`; si al
empezar no se cumple, `bloqueo.md` y parar. `.superpowers/` está ignorado tanto en la base `a62d497a` como en develop
(`.gitignore:54` en ambas, medido con `git show a62d497a:.gitignore | grep -n superpowers`).

## Reglas para el constructor

- Al empezar, exportar: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` y
  `export DEV=8b0321ca655caa2be13d2ec341715f1e7d660e09` (con `export`: `verificar.sh` corre el comando con `bash -c`).
- Toda verificación con `bash $S/verificar.sh pu-contratos-r3 <N|final> '<comando>'` desde la raíz del worktree,
  **copiando el comando del plan byte a byte**. Un reintento repite la orden exactamente igual (la compuerta exige que el
  último bloque de cada par tarea+comando salga 0; un texto distinto deja el rojo anterior para siempre).
- Las verificaciones se corren **en serie**, una tras otra. **Nunca se mata un `verificar.sh` en curso** (dejaría un
  bloque `inicio` sin `fin` y el slug muerto). Por eso todo lo que pasa por `carga-segura` lleva su propio tope:
  `timeout --kill-after=30 3600 ~/bin/carga-segura …`; si vence, el bloque queda cerrado con exit 124 y el constructor
  **no corre ninguna verificación más**: anota en `bloqueo.md` («carga-segura sin cupo o colgado») la salida de
  `systemctl --user list-units --type=scope | grep pu-contratos` (el trabajo corre en un scope de systemd que el
  `timeout` puede no matar) y para.
- Las preparaciones que cambian de directorio van en subshell, `( cd schemas && … )`, para que el shell del constructor
  siga en la raíz del worktree.
- Nunca editar `verificacion.txt` a mano, ni este `plan.md`, ni nada bajo `.superpowers/minimax/pu-contratos-r2/`.
- **No hay rojo en este plan**: ninguna tarea cambia comportamiento (merge + re-verificación). No se corre `--rojo`.
- **No se edita ningún archivo de producto.** Si un test, PHPStan, Pint o el merge fallan, **parar**: escribir
  `.superpowers/minimax/pu-contratos-r3/bloqueo.md` con el comando y la salida literal, y terminar. No «arreglar»
  esquemas, tests ni PHP para que pasen; eso exige un plan r4.
- Si un test de aceptación parece contradictorio, parar y reportar en `bloqueo.md`.
- Lo pesado (`npm ci`, `composer update`, `pest`, `phpstan`) va por `~/bin/carga-segura`, un trabajo a la vez. No subir
  `CARGA_MAX_*` ni exportar `CARGA_*`.
- Prohibido: `git reset --hard`, `rebase`, `cherry-pick`, `push`, `gh pr`, borrar ramas o worktrees, `--no-verify`,
  variables `*_OMITIR`, `SKIP_PREPUSH`, Docker o podman, tocar `.env*`, tocar la skill o sus scripts, fusionar o
  copiar nada de `feature/fabrica-f1-catalogo` (#155).
- Commits en español, sin `Co-Authored-By` ni ninguna atribución a IA.

## Tarea 1 — Traer develop (`$DEV`) a la rama con un merge

**Pasos**
1. `git fetch origin develop` (para que `$DEV` exista localmente; ya existe, es idempotente).
2. Árbol limpio, registrado como evidencia:
   `bash $S/verificar.sh pu-contratos-r3 1 'test -z "$(git status --short)"'` → 0. `.superpowers/` y los
   `node_modules`/`vendor` están ignorados, así que no aparecen. Si sale distinto de 0: `bloqueo.md` y parar, sin
   excepciones.
3. `git merge --no-ff "$DEV" -m "Integra develop en pu-contratos: base al día para publicar los esquemas PU v1 y Entitlements"`
   Por qué: deja la rama al día sin reescribir los 6 commits verificados. Debe terminar sin conflictos (medido con
   `merge-tree`). Si aparece cualquier conflicto: `git merge --abort` (no destructivo: vuelve al estado previo) y
   `bloqueo.md` con la lista de archivos. Nunca resolver conflictos a mano.

**Tests de aceptación** (comprobaciones de estado; todas deben salir 0)
- A1 «develop está contenido»: `git merge-base --is-ancestor "$DEV" HEAD`.
- A2 «el diff contra develop son exactamente los 28 archivos del r2»:
  `test "$(git diff --name-only "$DEV" HEAD | sort)" = "$(git diff --name-only a62d497a 7a3431ba | sort)"`.
- A3 «el único commit propio nuevo es el merge» (no se coló ningún commit del constructor):
  `test -z "$(git log --no-merges --format=%H 7a3431ba..HEAD --not "$DEV")"`.
- A4 «nada de #155 entró»: `! git cat-file -e HEAD:schemas/catalogo-modulos/v1.json`.
- A5 «el contenido de los 28 archivos es idéntico al ya verificado en el r2»:
  `git diff --quiet 7a3431ba HEAD -- $(git diff --name-only a62d497a 7a3431ba)`.
- A6 «HEAD es un único merge con padres 7a3431ba y $DEV»:
  `test "$(git rev-parse HEAD^1)" = "$(git rev-parse 7a3431ba^{commit})" && test "$(git rev-parse HEAD^2)" = "$DEV" && test "$(git rev-list --count 7a3431ba..HEAD --not "$DEV")" = 1`.

**Verificación** (un solo comando)
```
bash $S/verificar.sh pu-contratos-r3 1 'git merge-base --is-ancestor "$DEV" HEAD && test "$(git diff --name-only "$DEV" HEAD | sort)" = "$(git diff --name-only a62d497a 7a3431ba | sort)" && test -z "$(git log --no-merges --format=%H 7a3431ba..HEAD --not "$DEV")" && ! git cat-file -e HEAD:schemas/catalogo-modulos/v1.json && git diff --quiet 7a3431ba HEAD -- $(git diff --name-only a62d497a 7a3431ba) && test "$(git rev-parse HEAD^1)" = "$(git rev-parse 7a3431ba^{commit})" && test "$(git rev-parse HEAD^2)" = "$DEV" && test "$(git rev-list --count 7a3431ba..HEAD --not "$DEV")" = 1'
```
Salida esperada: exit 0.

**Commit**: el propio merge del paso 3 (mensaje literal ahí). No hay otro commit en esta tarea.

## Tarea 2 — Los esquemas de las Tareas 1–5 pasan sobre la base nueva

**Pasos**
1. Preparación (no es verificación): `( cd schemas && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-npm -- npm ci )`.
2. Correr las cinco suites focales, la suite completa de `schemas/` (incluye los tests que develop trae) y el candado de
   deriva que la CI corre en todo PR que toca `schemas/**` (`.github/workflows/esquemas-ui.yml:50-51`).
3. Comprobar que no quedó nada suelto.

**Tests de aceptación** (regresión; ninguno es rojo hoy, todos deben seguir verdes)
- `schemas/test/orden.test.mjs`, `orden-resultado.test.mjs`, `estado-nodo.test.mjs`, `aceptacion.test.mjs`,
  `derechos.test.mjs`: tal cual quedaron en el r2; aserción: `node --test` sale 0 con `# fail 0`.
- `npm test` (todos los `schemas/test/*.test.mjs` de develop más los cinco nuevos): sale 0.
- Candado de deriva: `node tools/compilar-esquemas-ui.mjs --check --json` sale 0.
- Árbol limpio: `git status --short` vacío.

**Verificación**
```
bash $S/verificar.sh pu-contratos-r3 2 'cd schemas && node --test test/orden.test.mjs test/orden-resultado.test.mjs test/estado-nodo.test.mjs test/aceptacion.test.mjs test/derechos.test.mjs'
bash $S/verificar.sh pu-contratos-r3 2 'cd schemas && npm test'
bash $S/verificar.sh pu-contratos-r3 2 'node tools/compilar-esquemas-ui.mjs --check --json'
bash $S/verificar.sh pu-contratos-r3 2 'test -z "$(git status --short)"'
```
Salida esperada: exit 0 en los cuatro.

**Commit**: ninguno (no cambia archivos).

## Tarea 3 — `Entitlements` pasa Pest, PHPStan nivel 8 y Pint con las dependencias nuevas de develop

**Pasos**
1. Preparación: `( cd packages/hefesto-php && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-composer -- composer update --no-interaction --no-progress --prefer-dist )`.
   Por qué `update` y no `install`: `composer.lock` del paquete está ignorado y develop subió `filament` a `^5.12.3` y
   `phpstan` a `^2.4`; hay que resolver de nuevo contra el `composer.json` actual. Si falla por red, se repite el mismo
   comando; si falla dos veces, `bloqueo.md` y parar.
2. Correr el test focal, la suite completa del paquete, PHPStan y Pint. En develop `8b0321ca`, el job `tests` de
   `.github/workflows/ci.yml` corre en `packages/hefesto-php` la suite (`:291-294`, `php -d memory_limit=1G vendor/bin/pest`)
   y PHPStan (`:296-299`); el job `estatico` corre `./vendor/bin/pint --test` en la raíz (`:99`).
3. Comprobar que `composer update` no dejó cambios versionados ni sueltos.

**Tests de aceptación** (regresión)
- `packages/hefesto-php/tests/Core/EntitlementsTest.php` tal cual del r2: Pest sale 0, `0 failed`.
- Suite completa de `packages/hefesto-php`: sale 0 (confirma que los archivos nuevos no rompen `EsqueletoTest` ni otros).
  Si falla en un test que **no** es de `Core/Entitlements`, anotarlo en `bloqueo.md` con la salida literal y parar.
- PHPStan con `phpstan.neon` del paquete (nivel 8 sobre `src`): `[OK] No errors`, exit 0.
- Pint `--test` sobre **los siete archivos PHP del diff** (los seis de `src/Core/Entitlements/` y
  `tests/Core/EntitlementsTest.php`), con el Pint del paquete. **Limitación explícita:** no es idéntico al
  `./vendor/bin/pint --test` del job `estatico` (`ci.yml:99`), que usa el `vendor/` de la raíz (no existe en este
  worktree) y otra versión posible de `laravel/pint`. La prueba vinculante de ese punto es el job `estatico` en
  `ci-github.sh` (Tarea final, orden del orquestador).
- `git status --short` vacío.

**Verificación**
```
bash $S/verificar.sh pu-contratos-r3 3 'cd packages/hefesto-php && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-pest -- php -d memory_limit=1G vendor/bin/pest tests/Core/EntitlementsTest.php'
bash $S/verificar.sh pu-contratos-r3 3 'cd packages/hefesto-php && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-pest-todo -- php -d memory_limit=1G vendor/bin/pest'
bash $S/verificar.sh pu-contratos-r3 3 'cd packages/hefesto-php && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-phpstan -- vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
bash $S/verificar.sh pu-contratos-r3 3 'cd packages/hefesto-php && vendor/bin/pint --test src/Core/Entitlements/Decision.php src/Core/Entitlements/Entitlements.php src/Core/Entitlements/Lease.php src/Core/Entitlements/LeaseResult.php src/Core/Entitlements/LocalEntitlements.php src/Core/Entitlements/QuotaLimit.php tests/Core/EntitlementsTest.php'
bash $S/verificar.sh pu-contratos-r3 3 'test -z "$(git status --short)"'
```
Salida esperada: exit 0 en los cinco.

**Commit**: ninguno.

## Tarea final

Con `bash $S/verificar.sh pu-contratos-r3 final '<comando>'`, cada uno por separado, en serie, en este orden:
1. `cd schemas && npm test` → 0.
2. `node tools/compilar-esquemas-ui.mjs --check --json` → 0.
3. `cd packages/hefesto-php && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-phpstan -- vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress` → 0.
4. `cd packages/hefesto-php && timeout --kill-after=30 3600 ~/bin/carga-segura pu-contratos-pest-todo -- php -d memory_limit=1G vendor/bin/pest` → 0.
5. `red-team-fuzzer --base "$DEV" .` → 0. (Ambos escáneres analizan por omisión solo el diff contra la base; con
   `--base "$DEV"` el diff son los 28 archivos de la rama, no los 653 commits de develop.)
6. `universal-pattern-detector --with-semgrep --base "$DEV" .` → 0. Limitación conocida: solo lee
   `.php/.ts/.js/.py/.go/.rs` y excluye `tests/`; aquí cubre los seis `src/Core/Entitlements/*.php`. Los `.json` y
   `.mjs` los cubren `npm test`, el candado de deriva y `red-team-fuzzer`.
7. `test -z "$(git status --short)"` → 0 (árbol limpio, incluidos archivos sin seguimiento no ignorados).
8. `git merge-base --is-ancestor "$DEV" HEAD && test "$(git diff --name-only "$DEV" HEAD | sort)" = "$(git diff --name-only a62d497a 7a3431ba | sort)"` → 0
   (la base de la revisión ve exactamente los 28 archivos).

Orden del orquestador (no del constructor), según «Suites en GitHub» de la skill: terminado el constructor y **antes**
de `revisar`: comprobar `behind_by=0` contra `origin/develop` (si develop avanzó más allá de `$DEV`, plan r4 para
traerlo), push de la rama, PR a `develop` (borrador si hace falta) y
`bash $S/verificar.sh pu-contratos-r3 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha 7a3431ba-MERGE'`
donde `7a3431ba-MERGE` se reemplaza por el SHA completo del merge (`git rev-parse HEAD`) **antes** de escribir la orden;
esa ejecución tiene que salir 0, con todos los jobs verdes, incluidos `estatico` (Pint de la raíz) y `tests` (Pest y
PHPStan del paquete). Solo entonces `revisar`. Ese bloque va antes de la revisión, así que no la reabre.

## Fuera de alcance

- **Tareas 7 y 8 del r2** (catálogo de productos `hefesto.catalogo-productos/v1` y estado efectivo del catálogo): pasan
  al slug de seguimiento `pu-contratos-catalogo`, que se planifica **cuando #155 esté fusionado en develop**, en una
  rama nueva desde develop. Su especificación sigue siendo la del r2 (secciones «Tarea 7» y «Tarea 8»).
- Fusionar, revisar o tocar PR #155 o su rama.
- Cualquier cambio a los esquemas, tests o PHP de las Tareas 1–6 (si algo falla, plan r4).
- Todo lo que el r2 ya dejaba fuera de alcance (endpoints, agente, Central, firmas reales, cobro, enlazar
  `Entitlements` en el contenedor, workflows de CI).
- Release a `main` y tags.

PLAN_LISTO
