# Plan: `repo_fuente` con solo espacios se rechaza (proyectos-y-entradas, r5)

Repo `portafolio-backend` (Hefesto), worktree `~/ai-worktrees/portafolio-backend-pye-r2`, rama `fix/proyectos-y-entradas-r5` (sale de la punta de `feature/proyectos-y-entradas`),
base `acd9575`. La ronda `proyectos-y-entradas` quedó en CAMBIOS (revision-3, Codex) por un solo hallazgo. Esa ronda
verificaba con Docker, que desde el 2-dic está prohibido en esta máquina (regla de César: «nada de carga en este
xeon»). Esta ronda corrige el hallazgo con otro slug y conserva el `verificacion.txt` anterior como evidencia.


## Por qué r5

La r4 (commit 44c0aed, rama fix/proyectos-y-entradas-r4) cumplió el plan, pero el constructor lanzó dos `verificar.sh`
a la vez. Sus bloques quedaron entrelazados en `verificacion.txt` y la compuerta lo leyó como una corrida
interrumpida. Las rondas anteriores (r2 319bf75, r3 e136924) se conservan como evidencia.

**Regla de esta ronda: cada `verificar.sh` va solo, en primer plano, y no se lanza el siguiente hasta ver su línea
`fin`.** Prohibido `run_in_background`, prohibido lanzar dos en el mismo turno y prohibido esperarlos con Monitor.

**Esta ronda reaplica el código ya escrito, sin rediseñarlo.** La rama nueva sale de la base del plan. Por cada commit
de la ronda anterior, en orden (44c0aed), corre `git cherry-pick -n <sha>` y luego `git commit --only -- <rutas>` con
el mismo mensaje. El hook `pre-commit` del repo se ejecuta: corre gitleaks, Pint y PHPStan sobre lo staged, con el
`vendor/` local y sin Docker. **Ese PHPStan del hook está permitido: no es una corrida tuya.** Prohibido `--no-verify`
y cualquier otra forma de saltarse el hook. Si el hook falla, corrige el código dentro del alcance del plan y vuelve a
commitear. Si no se puede, escribe `bloqueo.md` con la salida literal y detente.

**Cada `verificar.sh` se lanza en primer plano con el tiempo de la herramienta al máximo (600000 ms), nunca en
segundo plano.** Si la cola de `carga-segura` tarda, se espera. Si una corrida queda cortada (un «inicio» sin su
«fin»), no la repitas ni la toques: escribe `bloqueo.md` con la línea y detente.

## Diagnóstico

- `app/Models/Proyecto.php:139-141`: `if (is_string($repo) && trim($repo) === '') { return null; }` convierte en
  `null` una cadena de solo espacios. El plan original solo permitía la cadena vacía. Cualquier otro valor debe cumplir
  `PATRON_REPO` (`:34`, `/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+$/D`).
- `tests/Feature/Contenido/ProyectoTest.php:52-59` («valida el repositorio de origen») no prueba `'   '`.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es cambiar una condición.

## Tarea 1 — Solo la cadena vacía equivale a «sin repositorio»

1. En `tests/Feature/Contenido/ProyectoTest.php:56`, agrega `'   '` al arreglo de valores malos:
   `foreach (['solo-nombre', 'a/b/c', 'https://github.com/a/b', 'a/b c', "a/b\n", '   '] as $malo) {`
   No cambies nada más del test.
2. En `app/Models/Proyecto.php`, reemplaza `if (is_string($repo) && trim($repo) === '') {` por `if ($repo === '') {`.
   Así el patrón rechaza los espacios con `ContenidoInvalido`.

Verificación local, con `verificar.sh proyectos-y-entradas-r5 1 '<comando>'`, una a la vez:
```
~/bin/carga-segura pb-pye-lint -- bash -c 'php -l app/Models/Proyecto.php && php -l tests/Feature/Contenido/ProyectoTest.php'
~/bin/carga-segura pb-pye-pint -- vendor/bin/pint --test app/Models/Proyecto.php tests/Feature/Contenido/ProyectoTest.php
test "$(grep -c "trim(\$repo)" app/Models/Proyecto.php)" -eq 0
```
Las tres con salida 0. Las pruebas necesitan Postgres y las corre el CI del PR en GitHub, no esta máquina.

Commit (`git commit --only -- app/Models/Proyecto.php tests/Feature/Contenido/ProyectoTest.php`, en español, sin
atribución a IA): `fix(contenido): un repositorio de solo espacios se rechaza en vez de quedar vacío`.

## Verificación final

Quien construye registra con `verificar.sh proyectos-y-entradas-r5 final`:
```
git status --porcelain -- app tests; test -z "$(git status --porcelain -- app tests)"
```

Además, al final y después de la entrada anterior, los dos escáneres estáticos que la compuerta exige (analizan solo el
diff contra la base y son livianos), con `verificar.sh proyectos-y-entradas-r5 final`, uno a la vez y en primer plano:
```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base acd9575 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Ambos con salida 0. Si alguno reporta un hallazgo ALTO, corrígelo dentro del alcance y repite; si no se puede,
`bloqueo.md`.

Salida 0. Pest y PHPStan los corre el CI del PR en GitHub. El arquitecto empuja cuando César autorice
el primer push del repo (excepción de strix-guard pendiente) y registra `final` con
`gh pr checks <N> --watch --fail-fast -R buguenocesar92/portafolio-backend`, con «Pint + Pest» en pass y
headRefOid = `git rev-parse HEAD`.

## Prohibiciones del constructor (reglas del 1-dic y del 2-dic, sin excepción)

- Prohibido `git commit --no-verify` y cualquier forma de saltarse los hooks.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

- Ningún `docker`, `podman`, `nsenter` ni `tools/dev/test-aislado.sh`, y no inspeccionar contenedores ni procesos ajenos.
- No correr Pest, PHPStan ni builds en esta máquina: solo los comandos literales de este plan.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, repos o usuarios.
- No editar `verificacion.txt` (ni el de esta ronda ni el de la anterior): solo lo escribe `verificar.sh`.
- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Si un comando no puede pasar tal cual:
  `.superpowers/minimax/proyectos-y-entradas-r5/bloqueo.md` con el error literal, y detenerse.
- El checkout es compartido: commitea solo las dos rutas con `git commit --only`, sin `git add` de otras rutas, sin
  stash y sin cambiar de rama. `docs/superpowers/` sin seguimiento no es tuyo: no lo toques.

## Crítica del plan

No es zona sensible (validación de un campo de contenido público). DeepSeek sin saldo: se sella con el aviso de crítica
no disponible.

## Fuera de alcance

- Cualquier otro cambio de la rama, `.env`, `phpunit.xml`, `.githooks/`. Push, PR y merge.

PLAN_LISTO
