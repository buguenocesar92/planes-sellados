# privacidad-registro-r2: sacar el plan versionado del diff

Rama `feature/privacidad-registro-20261128` (worktree `~/ai-worktrees/privacidad-registro/laravel-muni-shared`),
repo `Graneros-Municipalidad/laravel-muni-shared`. Zona sensible (Ley 21.719, datos personales).

**`CLAUDE.md` del repo, «Qué NO hacer aquí»: «No hacer `git push` ni `git merge`: los hace César».** Manda sobre las
reglas globales. Por eso este plan solo corrige la objeción de `revision-3.md`; la fusión con develop, el push y la PR
quedan para César (ver «Fuera de alcance»).

## Datos de cliente: no

## Diagnóstico (medido 2026-12-10 tras `git fetch`)

- `git log --oneline origin/develop..HEAD`: 9 commits; el último, `60b499a`, solo agrega
  `.superpowers/minimax/privacidad-registro/plan.md` (369 líneas).
- `git ls-files .superpowers` → `.superpowers/minimax/privacidad-registro/plan.md`, aunque `.gitignore:2` ignora
  `/.superpowers/` (se agregó con `git add -f`).
- **Objeción de `revision-3.md` (única, VEREDICTO: CAMBIOS):** «`.superpowers/minimax/privacidad-registro/plan.md:1`:
  archivo interno del proceso versionado fuera del alcance sellado […] Eliminar este archivo del diff final».
  Se resuelve en la Tarea 1 con `git rm --cached` y un commit nuevo (la rama no se reescribe: no hay rebase ni
  force-push). El archivo queda en disco, ignorado. Las demás viñetas sobre develop son contexto para César, que
  hace la fusión.
- `git rev-list --count HEAD..origin/develop` → 37: la rama está atrasada. `git merge-tree --write-tree origin/develop
  HEAD` → un solo conflicto, `src/MuniSharedServiceProvider.php`: develop agregó `RepararAnonimizacionesCommand`
  (import en la línea 24 y registro en la línea 107) y esta rama agregó `RegistroTratamientoCommand` en los mismos
  dos lugares. `CHANGELOG.md` se fusiona solo: la entrada de `privacidad:registro` queda en `## [Sin publicar]`,
  encima de `## [1.28.0] - 2026-12-06`.
- develop trae 1.28.0 (`DelegadoDeProteccion`): `privacidad:rat --json` ahora devuelve `responsable.delegado =
  "por designar"`. `GeneradorDeRegistro` no lee ese campo: la sección «1. Responsable y delegado»
  (`GeneradorDeRegistro.php:101`, `:116-118`) es humana (título, nota y «pendiente»). La suite de privacidad se
  corre solo como regresión general.
- Tests que trae develop y que la fusión que hará César (fuera de alcance) debe dejar verdes (existen en `origin/develop`, no en esta rama hasta
  fusionar): `tests/Privacidad/RepararAnonimizacionesTest.php` (llama por Artisan a
  `privacidad:reparar-anonimizaciones` en `:125`, `:141`, `:193`: si se pierde el registro del comando, falla),
  `tests/Privacidad/DelegadoPorDesignarTest.php`, `tests/Privacidad/DelegadoDeProteccionTest.php`.
- `git diff --stat 0e6bbcc origin/develop -- composer.json` → vacío (0e6bbcc = merge-base): la fusión no cambia
  dependencias. Igual se comprueba tras la fusión que hará César (fuera de alcance).
- `git grep -n -E "^(function (seccion|documento|celdaDeFinalidad)\(|const PENDIENTE)" origin/develop -- tests` →
  vacío: los helpers globales de `RegistroTratamientoTest.php:11,37,44` no chocan con tests de develop.
- Repo: el remoto real (`git remote -v`) es `git@github-graneros:Graneros-Municipalidad/laravel-muni-shared.git`;
  la org se renombró (memoria «Repos muni en org»: transferidos). `muni-graneros/laravel-muni-shared` del CLAUDE.md
  es el nombre viejo; el coordinador usa `Graneros-Municipalidad/laravel-muni-shared` (GitHub redirige ambos).
- `vendor/orchestra/testbench-core/laravel/` medido el 2026-12-10 (`find -maxdepth 1 -name '.e*'`): solo
  `.env.example`; el archivo de entorno colado de la ronda 3 **ya no está**. La Tarea final lo comprueba igual en su
  paso 0.
- PHPStan nivel 8 sobre `src/Privacidad/Registro` y `src/Privacidad/Console/RegistroTratamientoCommand.php`: `[OK] No
  errors` (hoy). La configuración del repo (`phpstan.neon:5`) es nivel 5 para todo el árbol.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es higiene de la rama (quitar un archivo del índice) y una fusión
  con un conflicto de dos líneas; no hay lógica nueva.

## Reglas para el constructor

- TDD: cada tarea registra primero el rojo con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh privacidad-registro-r2 <N> --rojo '<cmd>'`
  y después el verde con el **mismo comando literal** sin `--rojo`.
- Commits en español, sin atribución a IA. Excepción exacta: en la Tarea 1 el commit de un `git rm --cached` va
  **sin** `--only` ni pathspec (con pathspec git volvería a agregar el archivo que sigue en disco), tras comprobar que
  el índice solo tiene esa ruta. El worktree tiene índice propio. Si el hook `pre-commit` (`.githooks`) falla, no
  saltarlo: escribir `bloqueo.md` con la salida y parar.
- Prohibido `git merge` y `git push` (`CLAUDE.md` del repo) y `composer update`/`install`.
- Prohibido: `--no-verify`, variables `*_OMITIR`, Docker, subir `CARGA_MAX*`, `git reset --hard`, rebase, force-push,
  `git stash`, push, borrar ramas o worktrees, editar `verificacion.txt` a mano, y tocar cualquier archivo
  versionado salvo quitar del índice `.superpowers/minimax/privacidad-registro/plan.md`. En particular,
  `src/MuniSharedServiceProvider.php` **no se toca**: sin fusión no hay conflicto, y `RepararAnonimizacionesCommand`
  no existe en esta rama (agregarlo rompería la carga del provider en toda la suite).
- **PROHIBIDO crear, copiar o editar archivos en `vendor/`** (en especial archivos de entorno del esqueleto de
  Testbench en `vendor/orchestra/testbench-core/laravel/`: esa copia causó los 103 fallos `no such table: cache` de la
  ronda 3), modificar `tests/TestCase.php` y ejecutar `vendor/bin/testbench`.
- Si `vendor/bin/pest` falla con `no such table: cache`, o si un test es contradictorio o la suite falla por algo
  ajeno al cambio, **parar** y escribir `.superpowers/minimax/privacidad-registro-r2/bloqueo.md` con la salida
  literal.

## Tarea 1: sacar el plan versionado del diff

**Pasos**
1. Registrar el rojo (comando de **Verificación** con `--rojo`).
2. `git rm --cached -- .superpowers/minimax/privacidad-registro/plan.md` (queda en disco, ignorado por `.gitignore:2`).
3. `test "$(git diff --cached --name-only)" = ".superpowers/minimax/privacidad-registro/plan.md"`; si falla, parar y
   escribir `bloqueo.md`.
4. `git -c core.fsmonitor=false commit -m "chore(privacidad-registro): saca el plan interno del diff; el proceso no se versiona"`
   (sin `--only` ni pathspec, ver Reglas).
4b. `test "$(git show --name-status --format= HEAD)" = "$(printf 'D\t.superpowers/minimax/privacidad-registro/plan.md')"`:
   el commit solo borra esa ruta del índice. Si falla, escribir `bloqueo.md` con la salida y parar (sin reset).
5. Registrar el verde con el mismo comando, sin `--rojo`.

**Tests de aceptación**
- `sin-superpowers-en-el-diff`: `git diff --name-only origin/develop...HEAD -- .superpowers` vacío y
  `git ls-files .superpowers` vacío. **Rojo hoy** (lista el plan).
- `sigue-en-disco-e-ignorado`: `test -f .superpowers/minimax/privacidad-registro/plan.md && git check-ignore -q
  .superpowers/minimax/privacidad-registro/plan.md` (detecta un `git rm` sin `--cached`). La copia que
  queda en disco tras `git rm --cached` está ignorada por `.gitignore:2` y no forma parte de ningún commit ni del
  diff; la copia sellada vive en `~/.local/state/minimax-arquitecto/…/privacidad-registro/`. No borrarla del disco
  (no es parte de esta tarea).

**Verificación** (con `--rojo` en el paso 1, sin él en el paso 5):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh privacidad-registro-r2 1 'test -z "$(git diff --name-only origin/develop...HEAD -- .superpowers)" && test -z "$(git ls-files .superpowers)" && test -f .superpowers/minimax/privacidad-registro/plan.md && git check-ignore -q .superpowers/minimax/privacidad-registro/plan.md'`

**Commit**: `chore(privacidad-registro): saca el plan interno del diff; el proceso no se versiona`

## Tarea final

Paso 0: `test ! -e vendor/orchestra/testbench-core/laravel/.env`; si falla, escribir `bloqueo.md` y parar (no tocar
`vendor/`).

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh privacidad-registro-r2 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=1G --no-progress && vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress src/Privacidad/Registro src/Privacidad/Console/RegistroTratamientoCommand.php && vendor/bin/pest && composer audit --no-dev --format=plain && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

La suite en GitHub (`ci-github.sh`) se corre cuando César publique la rama.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica Opus (decisión de César: tope de 5). Las cuatro objeciones de la ronda 5 se aplicaron en el
plan y ninguna queda abierta como mayor:

1. Entorno colado en `vendor/`: medido, ya no está (Diagnóstico); paso 0 de la Tarea final lo comprueba y para si
   vuelve. Menor: no bloquea la construcción.
2. Commit sin pathspec sin revisar: se agregó el paso 4b (`git show --name-status HEAD` debe ser solo el borrado).
3. Archivo en disco: el comando de verificación vuelve a exigir `test -f` y `git check-ignore -q` (no contradice
   `revision-3.md`, que pide sacarlo del diff, no del disco).
4. PHPStan `--memory-limit`: alineado a `1G` como `CLAUDE.md:41` y el CI (`ci.yml:30`).

## Fuera de alcance

- **Para César** (`CLAUDE.md` del repo): fusionar `origin/develop` (37 commits; un solo conflicto previsto en
  `src/MuniSharedServiceProvider.php`, dejar `RegistroTratamientoCommand` y `RepararAnonimizacionesCommand` en el
  `use` y en `commands([...])`), push y PR a develop. Zona sensible: sin merge hasta confirmación de otra casa.
- Cambiar el generador, sus tests o el CHANGELOG.
- Publicar versión, tag o tocar `main`. Reescribir la historia de la rama.

PLAN_LISTO
