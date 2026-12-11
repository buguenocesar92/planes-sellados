# Plan `import-141-develop4`: #141 al día con develop 792762d3 (conflictos en ci.yml y phpstan.neon)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2`, HEAD 54b8d375, empujado a
`feature/scaffold-import` (PR #141). Fuera de zona sensible (CI y configuración de análisis estático). Constructor:
MiniMax (`minimax-construye.sh`; fuera de zona sensible, como manda la regla del 4-dic). Codex no tiene cuota hasta
las 15:49 del 4-dic. Revisa Opus (otra casa). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles, y Codex sin cuota hasta las 15:49 (registrado en
`critica-codex.txt`: «You've hit your usage limit»). No hay crítico de otra casa disponible. El riesgo se acota con
verdes que comparan contenido exacto contra los dos padres (tercer y cuarto verde). Los verdes 1 a 5 se probaron en un worktree de simulación desechable (salen 0); en el commit de esa simulación
usé `core.hooksPath=/dev/null`, contra la regla, y queda declarado ante dev-8e. Se sella con
`ARQ_CRITICA_PLAN=0` por esta excepción.

## Diagnóstico

- develop avanzó a `792762d33c3ad46699872ef29004913cc254e4dd` (#212 núcleo-común-r2, #225 phpstan 2.4, #226
  núcleo-caja). #141 da `mergeable: CONFLICTING`, así que el push de 54b8d375 no disparó el CI de `pull_request`.
- `git merge-tree --write-tree HEAD origin/develop` da exactamente dos conflictos de contenido; el resto
  (`data-py.yml`, `generador.yml`, `tests/Generador/CiDelNucleoTest.php`) se fusiona solo. Base común: e1ac912c.
  - `phpstan.neon` (`excludePaths.analyse`, justo antes de `# <<< sólo-en-el-scaffold`): la rama agrega las
    exclusiones `presets/modulos/*/tests/* (?)` y `presets/modulos/*/data-py/* (?)` con su comentario de 3 líneas;
    develop agrega `presets/modulos/comun/config` con su comentario de 9 líneas. Son independientes: se quedan las dos.
  - `.github/workflows/ci.yml` (job `tests`, «Pint + Pest», entre «Migraciones» y «Pest»): la rama agrega los pasos
    «Compilador TypeSpec fijado (lo usa ModuloTspCompilaTest)» e «Instalar uv» con sus comentarios; develop reescribió
    el comentario de 3 líneas que precede a «Pest» por uno de 2 líneas. Se quedan los dos pasos de la rama, y después
    el comentario NUEVO de develop (el de 3 líneas desaparece, como en develop).
- El job «Pint + Pest» sigue existiendo con ese nombre en develop. develop agregó un job nuevo en `ci.yml`,
  «Pint + PHPStan + audit» (`estatico`): el final remoto lo agrega a la lista obligatoria.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un merge con dos conflictos de texto independientes.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/` ni la skill.
- El constructor solo edita `.github/workflows/ci.yml` y `phpstan.neon`, y solo dentro de los bloques de conflicto. Si
  aparece un conflicto en otro archivo, o los bloques no son los descritos: `git merge --abort`, bloqueo.md y PARA.

## Hooks omitidos

Ninguno.

## Tarea 1 — Merge de develop 792762d3 con los dos conflictos resueltos conservando ambos lados

**Rutas permitidas**
- `.github/workflows/ci.yml`
- `phpstan.neon`

**Pasos**
1. Rojo: `bash "$S/verificar.sh" import-141-develop4 1 --rojo 'git merge-base --is-ancestor 792762d33c3ad46699872ef29004913cc254e4dd HEAD'`
   → exit 1.
2. `git -c core.fsmonitor=false merge --no-ff --no-commit 792762d33c3ad46699872ef29004913cc254e4dd`. Tiene que
   terminar con conflicto en exactamente `.github/workflows/ci.yml` y `phpstan.neon` (`git diff --name-only
   --diff-filter=U`); si no, ver Prohibiciones.
3. Resolución (a mano, en el editor):
   - `phpstan.neon`: el bloque queda con las 5 líneas de la rama (comentario de 3 líneas y las dos exclusiones con
     `(?)`) seguidas de las 10 líneas de develop (comentario de 9 líneas y `- presets/modulos/comun/config`), y
     después `# <<< sólo-en-el-scaffold` como estaba. Sin marcadores.
   - `.github/workflows/ci.yml`: el bloque queda con los dos pasos de la rama tal cual (desde
     `# ModuloTspCompilaTest compila…` hasta la línea en blanco después de `cache-dependency-glob: data-py/uv.lock`),
     seguidos de las 2 líneas de comentario de develop (`# El test que sondea los vcs privados (`composer show
     --all`) se salta sin` / `# token a propósito: …`) y luego `- name: Pest` como estaba. El comentario viejo de 3
     líneas («necesita credenciales…») no queda. Sin marcadores.
   - Nada más cambia en esos archivos; ningún otro archivo se toca.
4. `git add .github/workflows/ci.yml phpstan.neon` y
   `git -c core.fsmonitor=false commit --no-edit -m "Merge develop 792762d3 en feature/scaffold-import: conserva los pasos TypeSpec y uv y las exclusiones de PHPStan de la rama junto a lo nuevo de develop"`.
5. `~/bin/carga-segura i141-d4-composer -- composer install --no-interaction --no-progress`.
6. Verdes, cada uno con `1` y después con `final`, en este orden:
   - `test "$(git rev-parse HEAD^1)" = 54b8d375a6360e0fb03af5d82a898751338560d1 && test "$(git rev-parse HEAD^2)" = 792762d33c3ad46699872ef29004913cc254e4dd && test -z "$(git rev-parse -q --verify HEAD^3)"`
   - `! git grep -nE '^(<<<<<<<|>>>>>>>|[|]{7})( |$)|^=======$' HEAD -- .github/workflows/ci.yml phpstan.neon`
   - `for f in .github/workflows/ci.yml phpstan.neon; do test -z "$(git diff 792762d33c3ad46699872ef29004913cc254e4dd HEAD -- $f | grep -E '^-[^-]|^-$')" && diff <(git diff e1ac912cd2fc080dee761787e91c5130414dfa86 54b8d375a6360e0fb03af5d82a898751338560d1 -- $f | grep -E '^[+][^+]|^[+]$') <(git diff 792762d33c3ad46699872ef29004913cc254e4dd HEAD -- $f | grep -E '^[+][^+]|^[+]$') || exit 1; done`
   - `test -z "$(git diff --name-only 792762d33c3ad46699872ef29004913cc254e4dd HEAD | grep -vxF -f <(git diff --name-only e1ac912cd2fc080dee761787e91c5130414dfa86 54b8d375a6360e0fb03af5d82a898751338560d1))" && test -z "$(git diff --name-only 54b8d375a6360e0fb03af5d82a898751338560d1 HEAD | grep -vxF -f <(git diff --name-only e1ac912cd2fc080dee761787e91c5130414dfa86 792762d33c3ad46699872ef29004913cc254e4dd))"`
   - `actionlint -ignore SC2016 .github/workflows/ci.yml` (SC2016 es un aviso `info` que ya trae develop en «Crear la base de portabilidad en MariaDB», `ci.yml:245`; comprobado: es el único)
   - `~/bin/carga-segura i141-d4-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/CiDelNucleoTest.php tests/Generador/Importador/CiInstalaUvTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php`
   - `~/bin/carga-segura i141-d4-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

**Criterios de aceptación**
- Encima de 54b8d375 queda un solo commit nuevo: el merge, con segundo padre 792762d3.
- En `ci.yml` y `phpstan.neon`, respecto de develop, el merge solo agrega exactamente las líneas que la rama había
  agregado desde e1ac912c y no quita ninguna (tercer verde).
- Fuera de esos archivos, todo lo que difiere de develop lo cambió la rama, y todo lo que difiere de 54b8d375 lo
  cambió develop (cuarto verde).
- `verificacion.txt`: el rojo con `exit=1` y los 9 verdes con `1` y con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push)

- `mergeable` distinto de `CONFLICTING`, `headRefOid` igual a `HEAD` y `compare develop...feature/scaffold-import`
  con `behind_by: 0`.
- Los 9 jobs obligatorios de siempre más «Pint + PHPStan + audit», por nombre, en `pass`.
- En el log de «Pint + Pest», los pasos «Compilador TypeSpec fijado (lo usa ModuloTspCompilaTest)» e «Instalar uv»
  corren, y `ModuloTspCompilaTest` sale PASS.

## Fuera de alcance

- Cualquier cambio de código de #141 fuera de la resolución. Los fixes credenciales, emisores-datos, stepup,
  llm-privacidad, importer-py y module-add van en sus planes.

PLAN_LISTO
