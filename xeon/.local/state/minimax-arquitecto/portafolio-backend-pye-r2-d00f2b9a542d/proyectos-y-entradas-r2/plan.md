# Plan: `repo_fuente` con solo espacios se rechaza (proyectos-y-entradas, r2)

Repo `portafolio-backend` (Hefesto), worktree `~/ai-worktrees/portafolio-backend-pye-r2`, rama `fix/proyectos-y-entradas-r2` (sale de la punta de `feature/proyectos-y-entradas`),
base `acd9575`. La ronda `proyectos-y-entradas` quedó en CAMBIOS (revision-3, Codex) por un solo hallazgo. Esa ronda
verificaba con Docker, que desde el 2-dic está prohibido en esta máquina (regla de César: «nada de carga en este
xeon»). Esta ronda corrige el hallazgo con otro slug y conserva el `verificacion.txt` anterior como evidencia.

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

Verificación local, con `verificar.sh proyectos-y-entradas-r2 1 '<comando>'`, una a la vez:
```
~/bin/carga-segura pb-pye-lint -- bash -c 'php -l app/Models/Proyecto.php && php -l tests/Feature/Contenido/ProyectoTest.php'
~/bin/carga-segura pb-pye-pint -- vendor/bin/pint --test app/Models/Proyecto.php tests/Feature/Contenido/ProyectoTest.php
test "$(grep -c "trim(\$repo)" app/Models/Proyecto.php)" -eq 0
```
Las tres con salida 0. Las pruebas necesitan Postgres y las corre el CI del PR en GitHub, no esta máquina.

Commit (`git commit --only -- app/Models/Proyecto.php tests/Feature/Contenido/ProyectoTest.php`, en español, sin
atribución a IA): `fix(contenido): un repositorio de solo espacios se rechaza en vez de quedar vacío`.

## Verificación final

Quien construye registra con `verificar.sh proyectos-y-entradas-r2 final`:
```
git status --porcelain -- app tests; test -z "$(git status --porcelain -- app tests)"
```
Salida 0. Pest, PHPStan y los escáneres los corre el CI del PR en GitHub. El arquitecto empuja cuando César autorice
el primer push del repo (excepción de strix-guard pendiente) y registra `final` con
`gh pr checks <N> --watch --fail-fast -R buguenocesar92/portafolio-backend`, con «Pint + Pest» en pass y
headRefOid = `git rev-parse HEAD`.

## Prohibiciones del constructor (reglas del 1-dic y del 2-dic, sin excepción)

- Ningún `docker`, `podman`, `nsenter` ni `tools/dev/test-aislado.sh`, y no inspeccionar contenedores ni procesos ajenos.
- No correr Pest, PHPStan, builds ni escáneres en esta máquina: solo los comandos literales de este plan.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, repos o usuarios.
- No editar `verificacion.txt` (ni el de esta ronda ni el de la anterior): solo lo escribe `verificar.sh`.
- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Si un comando no puede pasar tal cual:
  `.superpowers/minimax/proyectos-y-entradas-r2/bloqueo.md` con el error literal, y detenerse.
- El checkout es compartido: commitea solo las dos rutas con `git commit --only`, sin `git add` de otras rutas, sin
  stash y sin cambiar de rama. `docs/superpowers/` sin seguimiento no es tuyo: no lo toques.

## Crítica del plan

No es zona sensible (validación de un campo de contenido público). DeepSeek sin saldo: se sella con el aviso de crítica
no disponible.

## Fuera de alcance

- Cualquier otro cambio de la rama, `.env`, `phpunit.xml`, `.githooks/`. Push, PR y merge.

PLAN_LISTO
