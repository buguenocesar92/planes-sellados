# Plan candados-modelos-estrictos-r2 — dependencias con avisos al día y evidencia rehecha desde cero (CAN-W03 + CAN-W04)

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-modelos-estrictos`, rama `feature/candados-modelos-estrictos` (HEAD
`90c0551`, base `origin/develop` @ `641ef01`). Plan de origen, que sigue siendo la especificación del código ya
commiteado: `.superpowers/minimax/candados-modelos-estrictos/plan.md` (contratos, reglas y tests literales de las
tareas 1-3). Revisión que origina este r2: `.superpowers/minimax/candados-modelos-estrictos/revision-1.md`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` (lo define la skill).

## Datos de cliente: no

## Diagnóstico

- `revision-1.md:2` — la tarea final registró `composer audit --format=plain` con salida 1
  (`candados-modelos-estrictos/verificacion.txt:378`). Medido hoy (2026-12-10) en el worktree:
  `composer audit --format=plain` → `Found 9 security vulnerability advisories affecting 3 packages`, salida 1.
  **No es solo Carbon** (la revisión 1 solo vio Carbon; los otros avisos se publicaron después):
  - `nesbot/carbon` instalado `3.15.1`; avisos «isoFormat() and translatedFormat() take quadratic time…» y
    «CarbonInterval::fromString() takes quadratic time…», afectadas `<=3.15.1`. Corregida: **`3.15.2`**
    (`composer show -a nesbot/carbon`: `3.15.2, * 3.15.1, …`).
  - `laravel/framework` instalado `v13.45.0`; seis avisos del 9-dic (operator injection en `whereRelation()`,
    `X-Forwarded-Prefix` en `TrustProxies`, agotamiento de memoria en mensajes de validación, inyección en etiquetas
    Vite, open redirect en `RedirectResponse::enforceSameOrigin()`), afectadas `>=13.0.0,<13.46.0`. Corregida:
    **`v13.46.0`** (`composer show -a laravel/framework`: `v13.46.0, * v13.45.0, …`).
  - `guzzlehttp/guzzle` instalado `8.6.2`; aviso «Response header lines misread as separate headers» (7-dic),
    afectadas `>=8.0.0,<8.6.4`. Corregidas: `8.6.4`/`8.6.5`/`8.7.0`.
  Si se subiera solo Carbon, `composer audit` seguiría saliendo 1 por los otros dos paquetes y la tarea final
  volvería a quedar en rojo; por eso la Tarea 1 sube los tres, sin salto mayor.
- Dry-run medido (`composer update nesbot/carbon laravel/framework guzzlehttp/guzzle --with-dependencies --dry-run`):
  solo parches y menores dentro de la misma mayor: `nesbot/carbon 3.15.1 → 3.15.2`, `laravel/framework v13.45.0 →
  v13.46.0`, `guzzlehttp/guzzle 8.6.2 → 8.7.0`, `guzzlehttp/psr7 3.6.0 → 3.6.1`, `laravel/prompts v0.3.28 → v0.3.29`,
  `webmozart/assert 2.5.1 → 2.6.0`, `symfony/* v8.2.0 → v8.2.1` y `symfony/polyfill-* v1.43.x → v1.44.1`. Las
  restricciones de `composer.json:14` (`laravel/framework: ^13.0`) y `:21` (`orchestra/testbench: ^11.0`) ya admiten
  esas versiones: **no hay que tocar `composer.json`**.
- `composer.lock` y `vendor/` están en `.gitignore:1-2`: la subida cambia solo el `vendor/` local y **no deja nada que
  commitear**. El CI (`.github/workflows/ci.yml:57`) corre `composer install` sin lock versionado, así que resuelve
  las últimas versiones compatibles y su paso de auditoría (`ci.yml:67`) ya ve las corregidas; el rojo es del
  `vendor/` local, que quedó viejo.
- `revision-1.md:3` — `verificacion.txt` del slug original no coincide con el espejo de `verificar.sh` (regla 9 de
  `$S/comprobar-entrega.sh`). Esa evidencia no se repara: se rehace entera en el slug
  `candados-modelos-estrictos-r2`, empezando por un `verificacion.txt` que no existe.
- El código de las tareas del plan de origen ya está commiteado y no se cambia:
  - `c8a872a` — `src/Candados/NingunModeloAbiertoAAsignacionMasiva.php` (194 líneas), su test
    `tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php` y las 14 fixtures de `tests/Fixtures/Modelos/**`.
  - `43815e5` — `src/Candados/EloquentEstrictoFueraDeProduccion.php` y
    `tests/Candados/EloquentEstrictoFueraDeProduccionTest.php`.
  - `90c0551` — `src/Candados.php`, `README.md`, `CHANGELOG.md`, `tests/Adopcion/ModelosEstrictosTest.php`.
  Como Laravel sube de `v13.45.0` a `v13.46.0`, los tres tests focales se vuelven a correr **después** de la Tarea 1:
  el candado lee `GuardsAttributes` y las protecciones de `Model` en el vendor, así que la evidencia nueva tiene que
  ser contra el vendor nuevo.
- Escáneres medidos hoy sobre la rama (alcance propio de los escáneres: diff contra `641ef01`, la base de develop;
  no es el diff que verá `revisar`, que se fija en «Base de revisión»): `red-team-fuzzer .` → `0 ALTO, 0 MEDIO`, salida 0;
  `universal-pattern-detector --with-semgrep .` → `0 ALTO, 0 MEDIO, 4 BAJO`, salida 0. Uno de los BAJO es
  `src/Candados/NingunModeloAbiertoAAsignacionMasiva.php:63`, «Método Extenso», `ningunModeloQuedaAbierto` con 56
  líneas (umbral 50). Es BAJO y **no** hace fallar al detector, así que no entra en este plan (ver Fuera de alcance);
  los otros tres BAJO son de candados anteriores a la rama.
- La rama va 52 commits detrás de `origin/develop`, con 3 conflictos conocidos: no se integra develop aquí.

## Base de revisión (la fija el arquitecto, no el constructor)

- `sellar` escribe como base el HEAD del momento (`$S/claude-arquitecto.sh:732`), que sería `90c0551`. Como este r2 no
  agrega commits, `revisar` vería un diff vacío y saldría por la compuerta mecánica «No hay cambios desde la base»
  (`claude-arquitecto.sh:1163-1165`) sin que ningún modelo revise el código; tampoco correría `comprobar-entrega.sh`
  (`:1175`). La revisión 1 se cayó en las compuertas, así que el código de `c8a872a..90c0551` aún no lo revisó nadie.
- Por eso, **después de `sellar` y antes de lanzar al constructor**, el arquitecto reemplaza el `base.txt` del r2
  (`~/.local/state/minimax-arquitecto/hefesto-candados-candados-modelos-estrictos-ad0114425444/candados-modelos-estrictos-r2/base.txt`)
  por la base del slug original, `857931218b8dd7957501f9419f825ef017c64bf5` (commit `8579312`, último commit del plan
  de origen; está en el `base.txt` de `candados-modelos-estrictos`). Así el diff revisado son exactamente las tres
  tareas commiteadas (`c8a872a`, `43815e5`, `90c0551`). El constructor no toca `~/.local/state`.
- `sellar` reescribe `base.txt` cada vez que corre: el reemplazo se rehace **después de cada** `sellar`. Antes de
  `minimax-construye.sh` y antes de cada `revisar`, el arquitecto comprueba
  `test "$(cat ~/.local/state/minimax-arquitecto/hefesto-candados-candados-modelos-estrictos-ad0114425444/candados-modelos-estrictos-r2/base.txt)" = 857931218b8dd7957501f9419f825ef017c64bf5`;
  si sale distinto de 0, no se lanza nada.

## Por qué la tarea final corre suites completas en local

- La regla general manda las suites completas (Pest, PHPStan) a GitHub con `ci-github.sh`. Aquí se corren en local, a
  propósito: lo que se verifica es el `vendor/` local recién subido en la Tarea 1, que el CI no ve (el CI resuelve
  sus propias versiones sin lock, `ci.yml:57`), y este r2 no publica nada (sin push), así que no hay commit publicado
  sobre el cual correr `ci-github.sh`. La carga va envuelta en `~/bin/carga-segura`. El CI del PR, cuando se abra,
  corre las mismas suites en GitHub.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: el r2 no escribe código; sube dependencias y vuelve a registrar
  evidencia.

## Reglas para el constructor (obligatorias)

- Todo comando del plan se registra con `bash $S/verificar.sh candados-modelos-estrictos-r2 <N|final> [--rojo] '<cmd>'`,
  **en el orden de las tareas** y con el comando **literal** que da el plan. Nunca otro slug.
- **No se edita ningún archivo versionado**: ni `src/`, ni `tests/`, ni `README.md`, ni `CHANGELOG.md`, ni
  `composer.json`, ni `phpstan.neon`, `pint.json`, `.githooks`, `.github`. Este r2 no produce commits.
- `composer update` está permitido **solo** en la Tarea 1 y **solo** con el comando literal de abajo (tres paquetes y
  `--with-dependencies`; nunca `-W`/`--with-all-dependencies`, nunca un `composer update` sin paquetes, nunca
  `composer require`, nunca `--ignore-platform-reqs`). No se versiona `composer.lock` (está en `.gitignore`).
- Si el dry-run de la Tarea 1 muestra un salto de versión **mayor** en cualquier paquete, o si algún test focal o de la
  tarea final falla después de la subida: escribir `.superpowers/minimax/candados-modelos-estrictos-r2/bloqueo.md`
  con el comando y la salida literal, y **parar**. No se arregla código ni tests en este slug.
- Prohibido `docker` en cualquier forma, inspeccionar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ`), leer `.env` o el entorno/credenciales de otros procesos.
- Prohibido editar `verificacion.txt` a mano (solo lo escribe `verificar.sh`), copiarlo desde el slug original o
  dejar otro archivo `verificacion*` en la carpeta del r2. No se toca nada de
  `.superpowers/minimax/candados-modelos-estrictos/` (es la evidencia invalidada; queda como registro).
- Si `verificacion.txt` del r2 queda con un `### VERIFICAR inicio` sin su `fin` (corte), no tocarlo: `bloqueo.md` y
  parar.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`). `carga-segura` siempre con nombre y `-- <comando>` explícito (nunca sin
  argumentos, `--help`, `-i` ni `VAR=valor` sueltos).
- Nada de `git stash`, `git reset`, `git checkout`, `git revert`, `git merge`, `git rebase`, `git push`, ni PR.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos del
  plan; sin opciones que salten pruebas.
- El anexo `candados-modelos-estrictos/anexo-reglas-20261202.md` no aplica a este slug en lo que toca a la tarea
  final: aquí la tarea final **sí** la corre el constructor, con la carga envuelta en `~/bin/carga-segura` como se
  indica abajo.

## Tarea 1 — Subir las dependencias con avisos de seguridad (nesbot/carbon, laravel/framework, guzzlehttp/guzzle)

Archivos: ninguno versionado (cambia `vendor/` y `composer.lock`, ambos ignorados por `.gitignore:1-2`). Sin commit.

Pasos, en este orden:

1. **Rojo** (la auditoría actual tiene que fallar):
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 --rojo 'composer audit --format=plain'`
   → `verificar.sh` sale 0 porque el comando sale 1. En la salida registrada tienen que aparecer
   `Package: nesbot/carbon`, `Package: laravel/framework` y `Package: guzzlehttp/guzzle`. Si el comando sale 0 (ya
   no hay avisos), `verificar.sh` sale 1: escribir `bloqueo.md` y parar (el entorno cambió y el plan ya no aplica).
1b. **El rojo es el que se espera** (no un fallo de red ni del repositorio de avisos): los tres paquetes, y solo
   ellos, aparecen en la auditoría. Sin `pipefail` a propósito, porque `composer audit` sale 1:
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 'composer audit --format=plain 2>&1 | grep -oE "^Package: [^ ]+$" | LC_ALL=C sort -u | tee /dev/stderr | tr "\n" " " | grep -x "Package: guzzlehttp/guzzle Package: laravel/framework Package: nesbot/carbon "'`
   → salida 0: la lista ordenada de paquetes con avisos es exactamente esos tres. Si sale 1 (falta uno o hay otro),
   `bloqueo.md` con la salida y parar.
2. **Dry-run con guarda** (registrado, sin cambiar nada; el propio comando falla si hay un salto de versión mayor
   —primera cifra, o la segunda en `0.x`—, una línea `Downgrading`, `Removing` o `Installing` de un paquete nuevo,
   o ninguna subida; probado hoy: sale 0 con el dry-run real y 1 con una línea `Upgrading foo/bar (v1.2.0 => v2.0.0)`):
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 'set -o pipefail; composer update nesbot/carbon laravel/framework guzzlehttp/guzzle --with-dependencies --dry-run --no-interaction --no-progress 2>&1 | tee /dev/stderr | sed -nE "s/^ +- (Upgrading|Downgrading|Removing|Installing) /\1 /p" | awk '"'"'$1!="Upgrading"{m=1} $1=="Upgrading"{d=$3;h=$5;gsub(/[()v]/,"",d);gsub(/[()v]/,"",h);split(d,a,".");split(h,b,".");if(a[1]!=b[1]||(a[1]=="0"&&a[2]!=b[2]))m=1;n++} END{exit (m||n==0)}'"'"''`
   → salida 0. Si sale distinto de 0: `bloqueo.md` con la salida y parar.
3. **Subida**:
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 '~/bin/carga-segura candados-composer -- composer update nesbot/carbon laravel/framework guzzlehttp/guzzle --with-dependencies --no-interaction --no-progress'`
   → salida 0.
4. **Versiones instaladas**:
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 'set -o pipefail; composer show | grep -E "^(nesbot/carbon|laravel/framework|guzzlehttp/guzzle) "'`
   → salida 0 y tres líneas. Es un registro informativo de las versiones que quedaron: la prueba de que ya no
   están en los rangos afectados es el paso 5 (`composer audit` con salida 0), y la de que no hubo salto mayor es el
   paso 2.
5. **Verde** (la auditoría tiene que pasar):
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 'composer audit --format=plain'`
   → salida 0, `No security vulnerability advisories found.`
6. **Árbol limpio** (ni `composer.json` ni ningún archivo versionado o nuevo fuera de `.superpowers/`):
   `bash $S/verificar.sh candados-modelos-estrictos-r2 1 'git status --porcelain --untracked-files=all -- . ":(exclude).superpowers" | (! grep .)'`
   → salida 0 (sin líneas). Si sale 1, `bloqueo.md` con la salida y parar.

## Tarea 2 — Re-registrar la evidencia de `NingunModeloAbiertoAAsignacionMasiva` (commit `c8a872a`)

Archivos: ninguno (solo lectura). Especificación: Tarea 1 del plan de origen (contrato, reglas 1-7 y test literal).

El rojo de esta tarea no se repite: la clase ya existe en `c8a872a` y está prohibido revertirla o cambiar de rama para
provocarlo. Lo que se rehace es el verde, contra el vendor de la Tarea 1.

- Verde (el `grep` final exige el resumen exacto; `--fail-on-risky --fail-on-skipped` hacen que un test saltado o
  sin aserciones salga distinto de 0; `grep` sin `-q` para no cortar la tubería con SIGPIPE):
  `bash $S/verificar.sh candados-modelos-estrictos-r2 2 'set -o pipefail; XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest --colors=never --fail-on-risky --fail-on-skipped tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php 2>&1 | tee /dev/stderr | grep -E "Tests: +6 passed \(" >/dev/null'`
  → salida 0 (6 passed, nada más en la línea `Tests:`).
- Además, que ni el código ni el test cambiaron desde el commit de la tarea (sin `HEAD`: compara contra el árbol de
  trabajo, así también ve ediciones sin commitear):
  `bash $S/verificar.sh candados-modelos-estrictos-r2 2 'git diff --exit-code c8a872a -- src/Candados/NingunModeloAbiertoAAsignacionMasiva.php tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php tests/Fixtures/Modelos'`
  → salida 0.

## Tarea 3 — Re-registrar la evidencia de `EloquentEstrictoFueraDeProduccion` (commit `43815e5`)

Archivos: ninguno (solo lectura). Especificación: Tarea 2 del plan de origen.

- Verde: `bash $S/verificar.sh candados-modelos-estrictos-r2 3 'set -o pipefail; XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest --colors=never --fail-on-risky --fail-on-skipped tests/Candados/EloquentEstrictoFueraDeProduccionTest.php 2>&1 | tee /dev/stderr | grep -E "Tests: +5 passed \(" >/dev/null'`
  → salida 0 (5 passed, nada más en la línea `Tests:`).
- `bash $S/verificar.sh candados-modelos-estrictos-r2 3 'git diff --exit-code 43815e5 -- src/Candados/EloquentEstrictoFueraDeProduccion.php tests/Candados/EloquentEstrictoFueraDeProduccionTest.php'`
  → salida 0.

## Tarea 4 — Re-registrar la evidencia de la fachada, README, CHANGELOG y adopción (commit `90c0551`)

Archivos: ninguno (solo lectura). Especificación: Tarea 3 del plan de origen.

- Verde: `bash $S/verificar.sh candados-modelos-estrictos-r2 4 'set -o pipefail; XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest --colors=never --fail-on-risky --fail-on-skipped tests/Adopcion/ModelosEstrictosTest.php 2>&1 | tee /dev/stderr | grep -E "Tests: +3 passed \(" >/dev/null'`
  → salida 0 (3 passed, nada más en la línea `Tests:`).
- Los tres títulos que registra la fachada (por prefijo: Pest recorta los títulos largos, ver
  `candados-modelos-estrictos/verificacion.txt:246`):
  `bash $S/verificar.sh candados-modelos-estrictos-r2 4 'set -o pipefail; XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest --colors=never tests/Adopcion/ModelosEstrictosTest.php 2>&1 | tee /dev/stderr | grep -cF -e "ningún modelo de Eloquent queda abierto" -e "nadie apaga la protección de asignación" -e "Eloquent corre en modo estricto fuera" | grep -x 3'`
  → salida 0 (imprime `3`).
- `bash $S/verificar.sh candados-modelos-estrictos-r2 4 'git diff --exit-code 90c0551 -- src/Candados.php README.md CHANGELOG.md tests/Adopcion/ModelosEstrictosTest.php'`
  → salida 0.

## Tarea final — Verificación completa

En este orden, cada uno con salida 0:

- `bash $S/verificar.sh candados-modelos-estrictos-r2 final './vendor/bin/pint --test'`
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'XDEBUG_MODE=off ~/bin/carga-segura candados-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
  → `[OK] No errors` (nivel 8, sin baseline).
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest'`
  → toda la suite en verde (0 failed); incluye los 6 + 5 + 3 tests de la rama.
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'composer audit --format=plain'`
  → `No security vulnerability advisories found.` Si en el intervalo se publica un aviso nuevo que la Tarea 1 no
  cubre, la salida queda registrada tal cual por `verificar.sh` y se escribe `bloqueo.md` con el paquete y el aviso;
  no se sube nada fuera de la Tarea 1.
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'universal-pattern-detector --with-semgrep .'`
  (salida 0 medida hoy, con 4 hallazgos BAJO; los BAJO no se corrigen en este r2).
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'test "$(git rev-parse HEAD)" = "$(git rev-parse 90c0551)"'`
  → salida 0 (este r2 no agregó commits).
- `bash $S/verificar.sh candados-modelos-estrictos-r2 final 'git status --porcelain --untracked-files=all -- . ":(exclude).superpowers" | (! grep .)'`
  → salida 0 (árbol limpio salvo `.superpowers/`).

Criterios de aceptación: los bloques verdes de las tareas 1-4 y los ocho comandos finales con salida 0;
`verificacion.txt` del r2 idéntico a su espejo (solo lo escribió `verificar.sh`); `git status` limpio salvo
`.superpowers/`; HEAD sigue en `90c0551` (este r2 no agrega commits).

## Crítica del plan (registro)

- Ronda 1, Opus (`ARQ_CRITICOS=opus`): 6 objeciones, todas incorporadas: base de revisión fijada en la del slug
  original (si no, `revisar` vería un diff vacío); paso 1b que exige que el rojo sea el de los tres paquetes y no un
  fallo de red; `git diff` contra el árbol de trabajo (sin `HEAD`); HEAD y árbol limpio con comando en la tarea
  final; conteos de Pest exigidos por `grep` con `--fail-on-risky --fail-on-skipped` (verificados en
  `./vendor/bin/pest --help`); excepción escrita para correr las suites completas en local.
- Ronda 2, Opus: 4 objeciones, todas incorporadas: el dry-run falla solo ante salto mayor, bajada, borrado o paquete
  nuevo (comando probado en positivo y negativo); el paso 4 queda como registro informativo (la prueba es el audit);
  los tres títulos de la fachada se comprueban por prefijo con su propio comando; el reemplazo de `base.txt` se rehace
  y se comprueba tras cada `sellar`.

## Fuera de alcance

- **Integrar `origin/develop`** (merge o rebase): la rama va 52 commits detrás con 3 conflictos conocidos; se hace en
  otro paso, con su propio slug, antes del PR.
- Partir `ningunModeloQuedaAbierto` (`src/Candados/NingunModeloAbiertoAAsignacionMasiva.php:63`, 56 líneas): el
  detector lo marca BAJO y sale 0; refactorizar código ya revisado no corresponde a un r2 de evidencia.
- Subir el piso de `laravel/framework` u otros en `composer.json` (p. ej. `^13.46`): es una decisión de los paquetes
  consumidores y de toda la familia de candados, no de este carril; el CI ya resuelve versiones corregidas sin lock.
- Versionar `composer.lock` (el paquete es una librería y lo ignora a propósito).
- Cualquier cambio de `src/`, `tests/`, README o CHANGELOG: lo especificó y construyó el plan de origen.
- Los otros tres hallazgos BAJO (`erroresNoSalenDelPais`, `cookieDeRecordarInerte`, `higieneDeLaEtapaDeAssets`):
  vienen de develop.
- Push, PR, merge, versión, tag y release.

PLAN_LISTO
