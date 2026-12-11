# conflicto-167 — licencias-graneros PR #167 contra develop

Repo: `muni-graneros/licencias-graneros`. Worktree: `/home/cesar/ai-worktrees/licencias-graneros-conflicto-167`,
rama `chore/claude-muni-ui-0222-20261123`. Todo se corre desde la raíz del worktree.

El PR sube `muni-graneros/laravel-muni-ui` 0.19.0 → 0.22.2 (`composer.json` `^0.19` → `^0.22`; lock con la
referencia `704b86136aa83469a89162017a084a4f10070269`), republica el tema (`public/vendor/muni-ui/filament.css`) y
agrega `tests/Feature/TemaMuniUiAlDiaTest.php`.

## Constantes (fijadas por el arquitecto el 29-nov tras `fetch`; no se recalculan)

| Nombre | SHA | Qué es |
|---|---|---|
| `OLD` | `068f2e9dcf3249680164d55fe323afce17c7b97b` | cabeza del PR (local = `origin/chore/claude-muni-ui-0222-20261123`) |
| `DEV` | `01423a62f80315cf6bef94cf412647e9df99687b` | `origin/develop` tras el fetch; 12 commits que el PR no tiene |
| `MB`  | `b7dc90d5b353c5f92a25e839a6f5601fc80e8b58` | base común |

Se fusiona **el SHA `DEV`**, nunca la referencia móvil `origin/develop`, y `lock_igual.py` compara contra `DEV`.

- `verificar.sh` va siempre con ruta absoluta:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-167 <N|final> '<cmd>'`.
  Los comandos con comillas simples se pasan con heredoc literal: `… conflicto-167 1 "$(cat <<'CMD'` ⏎ `<comando tal
  cual>` ⏎ `CMD` ⏎ `)"`, sin reescribirlos.
- Git siempre con `-c core.fsmonitor=`. Lo pesado por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno.
- GitHub: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh … -R muni-graneros/licencias-graneros` (nunca `gh auth switch`).
- Herramientas del arquitecto en `.superpowers/minimax/conflicto-167/` (probadas; el constructor **no** las edita):
  - `ci-php.sh` — entorno equivalente al job `tests` de `.github/workflows/ci.yml` de `DEV`: imagen
    `ci-php85-conflictos:8.5.13` (runtime de producción `muni-php-runtime:1.13.6-php8.5`, PHP 8.5.13 con las
    extensiones del job `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, opcache` + git + Composer 2.11.3; receta en
    `/home/cesar/.cache/ci-composer/Dockerfile.ci-php85`). PHP 8.5.13 y Composer 2.11.3 son lo que `setup-php`
    (`php-version: '8.5'`, `tools: composer:v2`, sin versión fija) instaló el 29-nov en los runs de develop del
    workflow municipal (run 46258806408). **No es «el Composer del CI» por pin**: el CI usa la última 2.x estable y
    hoy esa es la 2.11.3; se registra la versión usada. `arriba`/`abajo` levantan y borran MariaDB 11, Redis 7 y
    Typesense 30.2 (los `services:` del job). `composer …` pasa `COMPOSER_AUTH` solo si viene en esa llamada.
  - `resolucion.sh CHANGELOG.md` — CHANGELOG resuelto exacto (sale 3 si la forma del conflicto cambió).
  - `lock_igual.py` — reescrito: exige que **todo** el lock sea el de `DEV` (todas las claves de nivel superior,
    incluidas `plugin-api-version`, `platform*`, `stability-flags` y `packages-dev`; todos los paquetes, en el mismo
    orden), salvo `content-hash` (32 hex y distinto del de `DEV`) y el objeto **completo** de muni-ui, que tiene que
    ser idéntico al del lock del PR, con `source.url`/`dist.url` del repo `muni-graneros/laravel-muni-ui` y ambas
    referencias en `704b861…`. `--autoprueba` demuestra que detecta cinco mutaciones (dist.url, plugin-api-version,
    otra dependencia, paquete extra, hash sin recalcular).
  - `verificar_merge.sh` — aceptación final del merge (usa `lock_igual.py` sobre `HEAD:composer.lock`).

## Diagnóstico

`git merge-tree --write-tree OLD DEV` (sin tocar el árbol): dos conflictos. Develop no toca `composer.json`,
`public/vendor/muni-ui/` ni `tests/Feature/TemaMuniUiAlDiaTest.php`; esos se fusionan como los dejó el PR.

1. `CHANGELOG.md` — cada lado inserta **una** viñeta tras la línea 4 de `MB` (tope de `## Sin publicar`): el PR la
   de muni-ui 0.22.2 y tema republicado (`TemaMuniUiAlDiaTest`), develop (`e40a6d3`) la de Sentry. Primero la del PR,
   luego la de develop.
2. `composer.lock` — no se resuelve a mano. Además del `content-hash`, el lock del PR salió de Composer 2.8.9:
   `plugin-api-version` `2.6.0` (develop tiene `2.11.0`) y sin `published-time` (develop lo trae en 146 paquetes).
   Develop además cambió dependencias (symfony/league-csv, menores #162, Filament 5.12). Se parte del lock de `DEV` y
   se repite el bump mínimo con Composer 2.11.3, que calcula el hash incluyendo `config.policy`.

Composición real del tag `muni-ui-filament` en 0.22.2 (`src/MuniUiServiceProvider.php:40-44` en `704b861`, leído
por la API de GitHub): `resources/css/muni-ui-filament.css` → `public/vendor/muni-ui/filament.css`,
`resources/js/filepond-video.js` → `public/vendor/muni-ui/filepond-video.js`,
`resources/js/nombre-accesible-select.js` → `public/vendor/muni-ui/nombre-accesible-select.js`.
`public/vendor/muni-ui/logo-graneros.png` **no** pertenece al tag (lo versiona el repo); queda cubierto por la
igualdad de todo `public/vendor/muni-ui` con `OLD`.

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1 — Merge de DEV con resolución

1. **Precondiciones (si alguna falla: detenerse y reportar; no `merge --abort`, no `checkout`, no `reset`, no
   `stash`).** `/home/cesar/Dev/scripts/sesion estado .` (informativo) y luego:
   `test "$(git -c core.fsmonitor= rev-parse HEAD)" = 068f2e9dcf3249680164d55fe323afce17c7b97b && ! test -e "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)" && ! test -e .env`
2. **Fetch y comprobación de DEV**:
   `git -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin` y
   `git -c core.fsmonitor= cat-file -e 01423a62f80315cf6bef94cf412647e9df99687b^{commit}`. Si `origin/develop` ya
   no es `DEV`, se sigue con `DEV` y se anota en el reporte.
3. **Merge del SHA fijado** (prohibido rebase):
   `git -c core.fsmonitor= merge --no-commit --no-ff 01423a62f80315cf6bef94cf412647e9df99687b`, y
   `test "$(git -c core.fsmonitor= diff --name-only --diff-filter=U | LC_ALL=C sort | tr '\n' ' ')" = "CHANGELOG.md composer.lock "`.
   Si hay otro conflicto: `git -c core.fsmonitor= merge --abort` (el árbol estaba limpio) y reportar.
4. **CHANGELOG** (no a mano):
   `bash .superpowers/minimax/conflicto-167/resolucion.sh CHANGELOG.md > CHANGELOG.md.res && mv CHANGELOG.md.res CHANGELOG.md && git -c core.fsmonitor= add CHANGELOG.md`.
5. **composer.lock: partir del de DEV** (se sobrescribe el archivo con marcadores que dejó el merge; no se usa
   `checkout`): `git -c core.fsmonitor= show 01423a62f80315cf6bef94cf412647e9df99687b:composer.lock > composer.lock`.
6. **Entorno**: `/home/cesar/bin/carga-segura l167-arriba -- bash .superpowers/minimax/conflicto-167/ci-php.sh arriba`.
7. **Bump mínimo** con scripts (el `post-update-cmd` del repo republica `muni-ui-filament` y `laravel-assets`, y el
   `post-autoload-dump` corre `package:discover` y `filament:upgrade`: es lo que hizo el PR en `068f2e9`; el
   `git config core.hooksPath` se salta solo porque en un worktree `.git` es archivo). El token va **solo en línea**:
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura l167-update -- bash .superpowers/minimax/conflicto-167/ci-php.sh composer update muni-graneros/laravel-muni-ui --with=muni-graneros/laravel-muni-ui:0.22.2 --no-interaction --prefer-dist --no-progress`
   Sin `--ignore-platform-reqs` ni `--no-scripts`. Si Composer quiere mover cualquier otro paquete o falla, detenerse
   y reportar (la verificación 3 lo detecta igual). Luego `git -c core.fsmonitor= add composer.lock`.
8. **Instalación como el CI** («Instalar dependencias»; el `composer config policy.advisories.block false` previo del
   CI se omite porque `composer.json` ya lo trae y esa orden reescribiría un archivo versionado):
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura l167-install -- bash .superpowers/minimax/conflicto-167/ci-php.sh composer install --no-interaction --prefer-dist --no-progress`
9. «Preparar entorno» del CI (`.env` ignorado; el paso 1 garantizó que no existía):
   `cp .env.example .env && bash .superpowers/minimax/conflicto-167/ci-php.sh php artisan key:generate`.
10. Verificación de la Tarea 1 (abajo) en verde, en orden.
11. **Commit del merge** (solo con todo en verde):
    `/home/cesar/bin/carga-segura l167-commit -- git -c core.fsmonitor= commit -m "merge: integra develop en el bump de laravel-muni-ui 0.22.2" -m "CHANGELOG conserva ambas entradas; composer.lock parte del de develop y solo sube muni-ui a 0.22.2 con Composer 2.11.3 (content-hash con config.policy, plugin-api-version de develop); tema republicado idéntico al del PR."`
    Sin `Co-Authored-By` ni atribución a IA. Sin push.
12. Verificación final (abajo) y limpieza: `bash .superpowers/minimax/conflicto-167/ci-php.sh abajo && rm -f .env`.

### Verificación Tarea 1

Cada una con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-167 1 '<cmd>'`
desde la raíz del worktree, en este orden:

1. CHANGELOG exacto: `cmp CHANGELOG.md <(bash .superpowers/minimax/conflicto-167/resolucion.sh CHANGELOG.md)` → exit 0.
2. Sin conflictos en ningún archivo: `test -z "$(git -c core.fsmonitor= ls-files -u)" && ! git -c core.fsmonitor= grep -n -E '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' && git -c core.fsmonitor= diff --cached --check 01423a62f80315cf6bef94cf412647e9df99687b` → exit 0.
   (Variante estricta de la regex común; sobre `DEV` ambas dan 0 coincidencias en licencias.)
3. Lock: `python3 -I .superpowers/minimax/conflicto-167/lock_igual.py 01423a62f80315cf6bef94cf412647e9df99687b 068f2e9dcf3249680164d55fe323afce17c7b97b muni-graneros/laravel-muni-ui --autoprueba && python3 -I .superpowers/minimax/conflicto-167/lock_igual.py 01423a62f80315cf6bef94cf412647e9df99687b 068f2e9dcf3249680164d55fe323afce17c7b97b muni-graneros/laravel-muni-ui` → exit 0.
4. Lock al día con `composer.json` según el mismo Composer que lo generó: `bash .superpowers/minimax/conflicto-167/ci-php.sh composer validate --no-check-publish --no-check-all` → exit 0. (Probado por el arquitecto: con un `content-hash` que no calza, Composer 2.11.3 imprime «The lock file is not up to date…» y sale 2.)
5. Versión instalada y tema publicado = manifiesto del tag en el paquete instalado, y nada más cambió: `grep -q '"reference": "704b86136aa83469a89162017a084a4f10070269"' vendor/composer/installed.json && cmp vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css && cmp vendor/muni-graneros/laravel-muni-ui/resources/js/filepond-video.js public/vendor/muni-ui/filepond-video.js && cmp vendor/muni-graneros/laravel-muni-ui/resources/js/nombre-accesible-select.js public/vendor/muni-ui/nombre-accesible-select.js && git -c core.fsmonitor= diff --quiet 068f2e9dcf3249680164d55fe323afce17c7b97b -- public/vendor/muni-ui && git -c core.fsmonitor= diff --quiet && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard)"` → exit 0. (`git diff --quiet` sin argumentos = el update, el install y sus scripts no dejaron nada sin stage: cubre el paso del CI «Assets de Filament al día con composer.lock».)
6. `bash .superpowers/minimax/conflicto-167/ci-php.sh composer check-platform-reqs` → exit 0.
7. «Migraciones» del CI: `/home/cesar/bin/carga-segura l167-migrate -- bash .superpowers/minimax/conflicto-167/ci-php.sh php artisan migrate --force` → exit 0.
8. Candados dirigidos (el del PR y los que trae develop): `/home/cesar/bin/carga-segura l167-foco -- bash .superpowers/minimax/conflicto-167/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/TemaMuniUiAlDiaTest.php tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php` → exit 0, sin `skipped`.
9. Suite Pest completa, el comando del paso «Pest»: `/home/cesar/bin/carga-segura l167-pest -- bash .superpowers/minimax/conflicto-167/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest` → exit 0.
10. PHPStan nivel 8, comando del CI: `/home/cesar/bin/carga-segura l167-stan -- bash .superpowers/minimax/conflicto-167/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → exit 0.
11. Pint del CI: `/home/cesar/bin/carga-segura l167-pint -- bash .superpowers/minimax/conflicto-167/ci-php.sh ./vendor/bin/pint --test` → exit 0.
12. Pint del `CLAUDE.md` del repo sin cambios resultantes: `bash .superpowers/minimax/conflicto-167/ci-php.sh ./vendor/bin/pint --dirty --format agent && git -c core.fsmonitor= diff --quiet` → exit 0. Si Pint reformatea algo, detenerse y reportar.
13. Auditoría del CI: `bash .superpowers/minimax/conflicto-167/ci-php.sh composer audit --no-dev --format=plain` → exit 0.

**Qué NO se corre localmente (queda para el CI y se dice en el reporte):** el job `seguridad` (Trivy), el job
Playwright E2E y el `cd.yml`. Del job `tests` se corre todo, con MariaDB 11, Redis 7 y Typesense 30.2 reales.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-167 final '<cmd>'`:

1. `bash .superpowers/minimax/conflicto-167/verificar_merge.sh` → exit 0 y `fallas=0`. Comprueba: dos padres,
   `HEAD^1 = OLD`, `HEAD^2 = DEV`; árbol limpio incluyendo no rastreados; índice sin entradas sin fusionar;
   `git diff --name-only DEV HEAD` = exactamente `CHANGELOG.md`, `composer.json`, `composer.lock`,
   `public/vendor/muni-ui/filament.css`, `tests/Feature/TemaMuniUiAlDiaTest.php`; `composer.json`,
   todo `public/vendor/muni-ui` y el test idénticos a `OLD`; CHANGELOG byte a byte igual a `resolucion.sh`;
   `lock_igual.py` sobre `HEAD:composer.lock`; sin marcadores en todo `HEAD`; `git diff --check DEV HEAD` limpio;
   mensaje sin `Co-Authored-By` ni atribución a IA; el candado del tema sin `skip`/`todo`.

## Fuera de alcance

- Subir cualquier otro paquete, `composer update` sin filtro, `composer config`, cambiar `composer.json` o `config.policy`.
- Editar a mano el `content-hash`, `plugin-api-version` o el CSS publicado.
- Republicar a mano otros tags (`laravel-assets`, Filament): lo que corran los scripts de Composer tiene que dejar
  `public/` igual a `DEV` + el tema del PR, o se reporta.
- Fijar la versión de Composer en `ci.yml`/`cd.yml` (cambio de CI fuera de este PR; queda como sugerencia).
- Editar `ci-php.sh`, `resolucion.sh`, `lock_igual.py` o `verificar_merge.sh`.
- Rebase, push, PR, merge a develop. `~/.claude`, la skill y `.superpowers/` salvo `conflicto-167/`.
- Nota para el orquestador: #169 (mismo repo) inserta en la misma línea del CHANGELOG; el que entre segundo a develop
  volverá a chocar ahí.

## Respuesta a la crítica

Correcciones comunes (a–h), aplicadas: (a) `DEV = 01423a6` fijado tras fetch y usado en merge, `lock_igual.py` y
aceptación; diagnóstico recalculado (12 commits). (b) sin `--ignore-platform-reqs`; PHP 8.5.13 con las extensiones
del job + Composer 2.11.3, los que instala hoy `setup-php`; se dejó de llamar «del CI» a `composer:2.11.1`. (c)
`COMPOSER_AUTH` solo en línea en cada orden composer. (d) precondición que aborta; `composer.lock` se toma con
`git show DEV:composer.lock >` (no `checkout --`); `.env` solo si no existía, y se borra al final. (e) marcadores en
todo el árbol. (f) `verificar_merge.sh`. (g) job `tests` completo + Pint del `CLAUDE.md` + candados nuevos. (h)
`lock_igual.py` compara todo el lock (incluido `plugin-api-version`) y el objeto completo de muni-ui; los scripts
de Composer corren, así que `package:discover` precede al publish.

1. **Base desactualizada y mutable** — aplicada: `DEV` fijo en todo el plan; `HEAD^2 = DEV` exigido.
2. **Composer 2.11.1 atribuido al CI** — aplicada a medias, a propósito: se elimina la afirmación y se usa 2.11.3,
   la versión que el CI instala hoy según su log. Pinchar Composer en `ci.yml`/`cd.yml` se rechaza aquí: es un
   cambio de CI ajeno a este PR (queda como sugerencia en el reporte).
3. **`--ignore-platform-reqs`** — aplicada: eliminado; `update` e `install` corren en PHP 8.5.13 con las extensiones
   del job y se agrega `check-platform-reqs`.
4. **No se corre la suite real** — aplicada: Pint completo, Pest completo, `composer audit`, migraciones, con
   MariaDB/Redis/Typesense y las variables del job.
5. **`lock_igual.py` no verifica íntegro el paquete** — aplicada: objeto completo igual al del PR, URLs y
   referencias explícitas, más `--autoprueba` con la mutación de `dist.url` (y cuatro más) que debe fallar.
6. **Cobertura incompleta de assets** — aplicada: manifiesto real del tag leído del proveedor en `704b861` (3
   archivos), `cmp` contra el paquete instalado, y todo `public/vendor/muni-ui` igual a `OLD`; se documenta que
   `logo-graneros.png` no es del tag. La lista final de nombres no cambia porque develop no toca ese directorio.
7. **`cp .env.example .env` puede pisar config** — aplicada: precondición `! test -e .env`; se crea solo como el CI,
   y se borra al final.
8. **Secreto con alcance amplio** — aplicada: asignación en línea; `carga-segura` solo registra el nombre del
   trabajo en su log (`carga-segura:46,60,64,92`: nombre, estado y código de salida, nunca el entorno), y `ci-php.sh` lo pasa por nombre (`-e COMPOSER_AUTH`), no en la línea
   de comandos.
9. **No se verifica el merge correcto ni el contenido** — aplicada: padres exactos, CHANGELOG byte a byte,
   `git diff --check`, marcadores en todo el árbol.

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
