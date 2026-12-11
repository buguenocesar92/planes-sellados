# av-ci-sin-xeon-r2 — cerrar las objeciones de la revisión 1 y dejar la rama al día con develop

Repo: `Graneros-Municipalidad/atencionvecino` (municipal). Rama `ci/sin-xeon`. Base de este plan: `fd15a3b` (HEAD al
sellar, el commit de av-ci-sin-xeon). Zona sensible (CI): la PR queda abierta, sin merge.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic-2026) en el worktree `/home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon`:

- `python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar` → `SIN_XEON_OK`, rc=0
  (`menciones=0`, `propios=imagen.yml:desplegar`). El objetivo funcional de av-ci-sin-xeon está cumplido en `fd15a3b`.
- `git rev-list --left-right --count origin/develop...HEAD` → `8 1`: la rama va 8 commits detrás de develop
  (bitácora shared 1.27.3, privacidad de cédula, MCP de GitHub). `git merge-tree --write-tree HEAD origin/develop` → rc=0:
  la fusión no tiene conflictos. `origin/develop` medido hoy es `d3cb3ab7e6c9a687607aaeae54323344a62724b4`; `git log fd15a3b..d3cb3ab7e6c9a687607aaeae54323344a62724b4 -- .github` sale vacío: ninguno de esos 8 commits toca `.github/` (en develop siguen las menciones del Xeon,
  `origin/develop:.github/workflows/ci.yml:32-46`), así que tras fusionar el comprobador debe seguir en `SIN_XEON_OK`.
- No hay `vendor/` en el worktree (y el constructor no instala dependencias): PHPUnit corre solo en el CI de GitHub.

Objeciones de la revisión 1 (`.superpowers/minimax/av-ci-sin-xeon/revision-1.md`, VEREDICTO: CAMBIOS) y cómo se
resuelven:

1. «`tests/Unit/CiSinXeonTest.php:3-101`: el plan exige el contenido exacto del test Pest, pero se reemplazó por una
   clase PHPUnit distinta… si se requiere PHPUnit, debe modificarse primero el plan sellado.»
   **Se modifica el plan (este r2).** El repo no tiene Pest: `composer.json:31` requiere `phpunit/phpunit ^13.4.8`,
   `pestphp/pest` no está en `require-dev` (solo aparece en `allow-plugins`, `composer.json:78`, y como dependencia
   opcional de terceros en el lock), el CI corre `./vendor/bin/phpunit` (`.github/workflows/ci.yml:167`) y todos los
   tests de `tests/Unit` son clases `PHPUnit\Framework\TestCase` (p. ej. `tests/Unit/DespliegueTrasCiTest.php:1-20`).
   El test Pest de r1 no habría corrido nunca. La clase PHPUnit actual aplica las dos mismas reglas con las mismas
   aserciones (lista de hallazgos vacía; `otros === []`; `propios === ['imagen.yml:desplegar']`). Queda como contenido
   válido, con una corrección: el nombre del primer método tiene una errata, `test_ningun_workflow_menta_runner_ci_ni_el_xeon`
   (`tests/Unit/CiSinXeonTest.php:40`) → `test_ningun_workflow_menciona_runner_ci_ni_el_xeon`.
2. «`.github/workflows/imagen.yml:47-50`: el bloque que debía reemplazarse por una sola línea conserva tres líneas
   adicionales.» **Se corrige**: el bloque de comentario de `imagen.yml:47-50` pasa a ser exactamente las dos líneas de
   la Tarea 2. La línea literal que pidió la revisión 1 se ajusta porque era inexacta: `imagen.yml` no tiene jobs de prueba, solo `construir` y `desplegar`; se conserva una sola línea más, la de la excepción del job
   `desplegar`, porque sin ella el comentario afirma algo falso («los jobs… corren en runners hospedados por GitHub»)
   cuando `imagen.yml:213` corre en `[self-hosted, municipal]`. Las dos líneas sobre `packages: write`/Dependabot se
   quitan: lo que garantizan ya lo dice y lo prueba el `if` del job `construir` (`DespliegueTrasCiTest`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es renombrar un método de test, ajustar un comentario YAML y fusionar
  develop; no hay lógica de dominio ni tres casos que lo justifiquen.

## Reglas para el constructor

- TDD: en cada tarea, primero el comando `--rojo` indicado con `verificar.sh av-ci-sin-xeon-r2 <N> --rojo '<cmd>'`
  (debe fallar hoy), luego el cambio, luego la verificación verde con `verificar.sh av-ci-sin-xeon-r2 <N> '<cmd>'`.
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Un commit por tarea, con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>` (`-m` siempre antes
  de `--`: lo que va después son rutas) y el mensaje literal dado; en español,
  sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`.
- Prohibido: Docker, `composer install`, `npm`, `git reset --hard`, `git rebase`, force-push, push, PR, borrar ramas o
  worktrees, editar `verificacion.txt` (solo lo escribe `verificar.sh`), subir `CARGA_MAX_*`, tocar `main`.
- No tocar nada fuera de las rutas de cada tarea. No tocar los jobs de despliegue ni otros tests.
- Si un test o una instrucción resulta contradictoria con el código, parar, escribir
  `.superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md` con la evidencia y reportar.

## Tarea 1 — fusionar origin/develop en la rama (sin rebase)

**Pasos**
1. `git -C /home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon fetch origin`.
2. `git -C /home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon merge --no-ff -m "Fusiona develop en ci/sin-xeon para que la PR quede al día (bitácora shared 1.27.3, privacidad de cédula, MCP de GitHub) sin conflictos" d3cb3ab7e6c9a687607aaeae54323344a62724b4`
   Antes de fusionar: si `git rev-parse origin/develop` ≠ `d3cb3ab7e6c9a687607aaeae54323344a62724b4` tras el fetch, NO fusionar: `bloqueo.md` y parar.
   Si la verificación verde falla después del merge, NO deshacerlo: `bloqueo.md` y parar.
   (fusión normal; si aparece cualquier conflicto: `git merge --abort` y `bloqueo.md`).
3. No se modifica ningún archivo a mano en esta tarea.

**Tests de aceptación**
- Rojo hoy: `test "$(git rev-list --count HEAD..d3cb3ab7e6c9a687607aaeae54323344a62724b4)" = 0` (hoy vale 8 → falla).
- Regresión: el comprobador sigue en `SIN_XEON_OK` tras la fusión.

**Verificación**
- Después del paso 1 (`fetch`) y antes del paso 2: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 1 --rojo 'n="$(git rev-list --count HEAD..d3cb3ab7e6c9a687607aaeae54323344a62724b4)" || exit 0; test "$n" = 0'`
  (si el objeto `d3cb3ab…` faltara, el comando sale 0 y `--rojo` lo marca como rojo inválido: `bloqueo.md` y parar).
- Después: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 1 'set -e; test "$(git rev-list --count HEAD..d3cb3ab7e6c9a687607aaeae54323344a62724b4)" = 0; test "$(git rev-parse HEAD^1)" = fd15a3bdcc8fd27e13269248cbb1ab8cb093f568; test "$(git rev-parse HEAD^2)" = d3cb3ab7e6c9a687607aaeae54323344a62724b4; test -z "$(git log --format=%H fd15a3b..d3cb3ab7e6c9a687607aaeae54323344a62724b4 -- .github)"; git diff --quiet HEAD; test -z "$(git diff --name-only HEAD^1 HEAD -- .github)"; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar; if git grep -qniE "RUNNER_CI|xeon" -- .github; then exit 1; fi'`
  (comprueba que HEAD es una fusión de la base `fd15a3b` con `origin/develop`, sin cambios a mano y sin tocar `.github/`).

**Commit**: el propio commit de merge del paso 2 (no hay commit adicional).

## Tarea 2 — comentario de `imagen.yml` y errata del test

**Pasos**
1. `.github/workflows/imagen.yml`: las cuatro líneas de comentario que hoy están justo antes de `jobs:` (líneas 47-50 en
   `fd15a3b`, empiezan por `# Los jobs de prueba y de construcción corren en runners hospedados por GitHub (ubuntu-latest).`)
   quedan en exactamente estas dos líneas, sin sangría (la primera reemplaza a la línea 47; la segunda, la 48, ya existe
   tal cual; se borran las líneas 49-50 sobre `packages: write`/Dependabot), y nada más cambia en el archivo:
   ```
   # El job «construir» corre en un runner hospedado por GitHub (ubuntu-latest).
   # El job «desplegar» es la excepción: corre en el runner propio del VPS municipal.
   ```
2. `tests/Unit/CiSinXeonTest.php`: renombrar el método `test_ningun_workflow_menta_runner_ci_ni_el_xeon` a
   `test_ningun_workflow_menciona_runner_ci_ni_el_xeon`. Nada más cambia en el archivo (namespace, `TestCase`, las dos
   reglas y sus aserciones quedan igual).

**Tests de aceptación** (comandos de shell, porque PHPUnit no corre en local; el test PHPUnit corre en el CI)
- Rojo hoy (A): `grep -q "test_ningun_workflow_menciona_runner_ci_ni_el_xeon" tests/Unit/CiSinXeonTest.php` (falla: hoy dice `menta`).
- Rojo hoy (B): el bloque de comentario previo a `jobs:` en `imagen.yml` mide 2 líneas (hoy mide 4, así que falla).
- Tamaño exacto del cambio (antes del commit): `imagen.yml` 1 línea añadida y 3 borradas; el test 1 añadida y 1 borrada.
- Regresión: sin `menta` en el test; las dos líneas literales presentes; el comprobador sigue en `SIN_XEON_OK`;
  `php -l` sin errores; actionlint sin errores; ningún otro archivo con cambios sin commitear.

**Verificación**
- Antes de editar, dos rojos separados:
  - `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 2 --rojo 'grep -q "test_ningun_workflow_menciona_runner_ci_ni_el_xeon" tests/Unit/CiSinXeonTest.php'`
  - `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 2 --rojo 'test "$(awk '"'"'/^jobs:/{print n; exit} /^#/{n++; next} {n=0}'"'"' .github/workflows/imagen.yml)" = 2'`
- Después de editar y **antes del commit** (obligatorio: el control de tamaño mira el diff sin commitear):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 2 'set -e; grep -q "test_ningun_workflow_menciona_runner_ci_ni_el_xeon" tests/Unit/CiSinXeonTest.php; test "$(grep -c menta tests/Unit/CiSinXeonTest.php)" = 0; test "$(awk '"'"'/^jobs:/{print n; exit} /^#/{n++; next} {n=0}'"'"' .github/workflows/imagen.yml)" = 2; grep -Fxq "# El job «construir» corre en un runner hospedado por GitHub (ubuntu-latest)." .github/workflows/imagen.yml; grep -Fxq "# El job «desplegar» es la excepción: corre en el runner propio del VPS municipal." .github/workflows/imagen.yml; test "$(git diff --numstat HEAD -- .github/workflows/imagen.yml | cut -f1,2)" = "$(printf "1\t3")"; test "$(git diff --numstat HEAD -- tests/Unit/CiSinXeonTest.php | cut -f1,2)" = "$(printf "1\t1")"; test -z "$(git status --porcelain --untracked-files=all | grep -vE "^( M|M |MM) (\.github/workflows/imagen\.yml|tests/Unit/CiSinXeonTest\.php)$")"; php -l tests/Unit/CiSinXeonTest.php; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar; timeout 90 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"municipal\" is unknown" .github/workflows/imagen.yml'`

**Commit** (después de la verificación verde): `git -c core.fsmonitor=false commit --only -m "ci: el comentario de imagen.yml dice solo dónde corren los jobs y el test del Xeon nombra bien su primer caso" -- .github/workflows/imagen.yml tests/Unit/CiSinXeonTest.php`
- Después del commit: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 2 'set -e; test -z "$(git status --porcelain)"; test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/imagen.yml tests/Unit/CiSinXeonTest.php "'` (el commit contiene exactamente esos dos archivos).

## Tarea final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 final 'set -e; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar; if git grep -qniE "RUNNER_CI|xeon" -- .github; then exit 1; fi; for f in .github/workflows/*.yml; do timeout 90 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"municipal\" is unknown" "$f"; done'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 final 'red-team-fuzzer --base d3cb3ab7e6c9a687607aaeae54323344a62724b4 .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 final 'universal-pattern-detector --with-semgrep --base d3cb3ab7e6c9a687607aaeae54323344a62724b4 .'`
- Suites completas (PHPUnit, PHPStan nivel 8 del repo) en GitHub: las corre el arquitecto tras push + PR con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/atencionvecino'`.
  El constructor NO hace push.

Escáneres: corren con `--base d3cb3ab7e6c9a687607aaeae54323344a62724b4` (el develop fusionado en la Tarea 1; SHA fijo
porque `origin/develop` es compartido y otra sesión puede moverlo con un `fetch`), así que solo analizan lo que esta rama cambia respecto de develop (los 8 commits fusionados en la Tarea 1 no entran). Salida 1 = hallazgo alto: si está en `imagen.yml` o `CiSinXeonTest.php` se corrige; cualquier otro, `bloqueo.md`. No se crean worktrees. Opción `--base` confirmada hoy con `red-team-fuzzer --help` y `universal-pattern-detector --help` («--base BASE  ref git contra la que se calcula el diff»). Si un escáner sale con un código distinto de 0 o 1 (uso inválido), `bloqueo.md` con su salida; no cambiar opciones por cuenta propia.

## Crítica del plan

Ronda 4 de Opus: 2 objeciones, aplicadas (rojo de la Tarea 1 después del `fetch` y robusto a un objeto ausente;
escáneres con el SHA fijo `d3cb3ab…` en vez de `origin/develop`).

Ronda 3 de Opus: 4 objeciones, aplicadas (fusión contra el SHA fijo de develop con reglas de parada; verificación real de que develop no toca `.github/`; `--base` confirmado con `--help` y regla para códigos de uso inválido; nota de `ci.yml:36` en fuera de alcance).

Ronda 2 de Opus: 5 objeciones, todas aplicadas (ruta literal en vez de `<ruta>`; mensaje de merge en español con el porqué; escáneres con `--base origin/develop` en vez de un worktree aparte; control con `git status --porcelain` y comprobación del commit; comentario exacto «construir»).

Ronda 1 de Opus (critica-plan.md): 6 objeciones, todas aplicadas — `! git grep` reemplazado por `if … then exit 1; fi`; rutas completas en vez de `$S` dentro de comillas simples; control de tamaño exacto del diff con `git diff --numstat`; la Tarea 1 comprueba los dos padres de la fusión, árbol limpio y que develop no toca `.github/`; dos `--rojo` separados en la Tarea 2; la verificación de la Tarea 2 corre antes del commit.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La única objeción de la ronda 5 (orden de `-m` y `--` en el commit de la Tarea 2) se
aplicó con la corrección literal del crítico y la regla general quedó explícita. No queda ninguna objeción abierta:
era un error de sintaxis de un comando, no de seguridad ni de tests.

## Fuera de alcance

- `ci.yml:36` repite el comentario genérico «Los jobs de prueba y de construcción…»; allí sí hay jobs de prueba y se deja igual.

- Documentos fuera de `.github/` que citan el Xeon o `RUNNER_CI` (docs/, README, `.ai/`).
- La variable `RUNNER_CI` del repo/organización; relanzar PR de dependabot cancelados.
- Cualquier cambio en los 8 commits que trae develop.
- Merge a develop y todo lo de `main` (zona sensible CI: la PR queda abierta para confirmación de otra casa).

PLAN_LISTO
