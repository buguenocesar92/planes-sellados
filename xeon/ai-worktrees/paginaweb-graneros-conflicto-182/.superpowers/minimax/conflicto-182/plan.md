# conflicto-182 — paginaweb-graneros PR #182 contra develop

Repo: `muni-graneros/paginaweb-graneros`. Worktree: `/home/cesar/ai-worktrees/paginaweb-graneros-conflicto-182`,
rama `chore/claude-muni-ui-0222-20261123`. Todo se corre desde la raíz del worktree.

Commits del PR: `845f13d` (muni-ui `^0.21` → `^0.22`, 0.22.2, referencia `704b86136aa83469a89162017a084a4f10070269`,
tema republicado, `MuniUiVersionYTemaTest`), `7987e11` (`tests/Feature/Seguridad/EstilosDelPaqueteConNonceTest.php`),
`e9b5684` (content-hash recalculado a mano con el algoritmo de `PinDeFilamentShieldTest`).

## Constantes (fijadas por el arquitecto el 29-nov tras `fetch`; no se recalculan)

| Nombre | SHA | Qué es |
|---|---|---|
| `OLD` | `e9b56840a69334755217b7bac37247cf054f5680` | cabeza del PR (local = `origin/chore/claude-muni-ui-0222-20261123`) |
| `DEV` | `676cf8a688bac7827c21707a85159e667af07a94` | `origin/develop` tras el fetch; 22 commits que el PR no tiene |
| `MB`  | `609510740cefad8d8e8d03e8b95c35ea17a92621` | base común |

Se fusiona **el SHA `DEV`**, nunca la referencia móvil `origin/develop`, y `lock_igual.py` compara contra `DEV`.

- `verificar.sh` va siempre con ruta absoluta:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-182 <N|final> '<cmd>'`.
  Los comandos con comillas simples se pasan con heredoc literal: `… conflicto-182 1 "$(cat <<'CMD'` ⏎ `<comando tal
  cual>` ⏎ `CMD` ⏎ `)"`, sin reescribirlos.
- Git siempre con `-c core.fsmonitor=`. Lo pesado por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno.
- GitHub: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh … -R muni-graneros/paginaweb-graneros` (nunca `gh auth switch`).
- Herramientas del arquitecto en `.superpowers/minimax/conflicto-182/` (probadas; el constructor **no** las edita):
  - `ci-php.sh` — entorno equivalente al job `tests` de `.github/workflows/ci.yml` de `DEV`: imagen
    `ci-php85-conflictos:8.5.13` (runtime de producción `muni-php-runtime:1.13.6-php8.5`, PHP 8.5.13 con las
    extensiones del job `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, opcache` + git + poppler-utils
    (`pdftoppm`, lo instala el job) + gitleaks 8.30.1 verificado por checksum (paso «Instalar gitleaks») +
    Composer 2.11.3; receta en `/home/cesar/.cache/ci-composer/Dockerfile.ci-php85`). PHP 8.5.13 y Composer 2.11.3
    son lo que `setup-php` (`tools: composer:v2`, sin versión fija) instaló el 29-nov en los runs de develop del
    workflow municipal (run 46258806408). **No es «el Composer del CI» por pin**: el CI toma la última 2.x estable y
    hoy es la 2.11.3; se registra la versión usada. `arriba`/`abajo` levantan y borran MariaDB 11 (contraseña
    efímera, como el paso «Credenciales efímeras de la BD») y Redis 7. `composer …` pasa `COMPOSER_AUTH` solo si
    viene en esa llamada; ningún otro comando lo recibe.
  - `lock_igual.py` — reescrito: exige que **todo** el lock sea el de `DEV` (todas las claves de nivel superior,
    incluidas `plugin-api-version`, `platform`, `platform-overrides`, `stability-flags`, `packages-dev`; todos los
    paquetes, en el mismo orden), salvo `content-hash` (32 hex, distinto del de `DEV`) y el objeto **completo** de
    muni-ui, idéntico al del lock del PR y con `source.url = https://github.com/muni-graneros/laravel-muni-ui.git`,
    `dist.url = https://api.github.com/repos/muni-graneros/laravel-muni-ui/zipball/704b861…` y ambas referencias en
    `704b861…`. `--autoprueba` demuestra que detecta cinco mutaciones (dist.url, plugin-api-version, otra
    dependencia, paquete extra, hash sin recalcular).
  - `verificar_merge.sh` — aceptación final del merge (usa `lock_igual.py` sobre `HEAD:composer.lock`).

## Diagnóstico

`git merge-tree --write-tree OLD DEV` (sin tocar el árbol): **un** conflicto, en `composer.lock`. Develop no toca
`composer.json`, `public/vendor/muni-ui/` ni los dos tests del PR; esos quedan como los dejó el PR. Develop trae
dependabot #185, symfony 8.1.12/league-csv 9.30.0, webauthn 5.3.x, laravel-muni-mfa 1.26.2
(`MfaVersion1261Test` → `MfaVersion1262Test`), el aviso de entrada libre de ferias (4 tests nuevos en
`tests/Feature/Ferias/`), assets de Filament 5.12 y el token de Composer por `COMPOSER_AUTH`
(`tests/Unit/CiSinTokenEnDiscoTest.php`).

1. `composer.lock` — el choque cae en la zona de paquetes que develop actualizó (alrededor de `phpstan/phpstan` en el
   lock de `DEV`): el lock del PR salió de Composer 2.8.9 y no tiene `published-time` (develop lo trae en 138
   paquetes), su `plugin-api-version` es `2.6.0` (develop: `2.11.0`) y su `content-hash` deja de valer porque develop
   cambió dependencias. No se resuelve a mano: se parte del lock de `DEV` y se repite el bump mínimo con Composer
   2.11.3, que calcula el hash con `config.policy` igual que `PinDeFilamentShieldTest`.

Composición real del tag `muni-ui-filament` en 0.22.2 (`src/MuniUiServiceProvider.php:40-44` en `704b861`, leído
por la API de GitHub): `resources/css/muni-ui-filament.css` → `public/vendor/muni-ui/filament.css`,
`resources/js/filepond-video.js` → `public/vendor/muni-ui/filepond-video.js`,
`resources/js/nombre-accesible-select.js` → `public/vendor/muni-ui/nombre-accesible-select.js`.

Regex de marcadores: la común `^(<<<<<<<|=======|>>>>>>>|\|\|\|\|\|\|\|)` da **55 falsos positivos** en `DEV`
(`public/sitio/css/style.css`, comentarios `=====…`). Se usa la variante estricta
`^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$` (como los escribe Git), que en `DEV` da 0.

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1 — Merge de DEV con resolución

1. **Precondiciones (si alguna falla: detenerse y reportar; no `merge --abort`, no `checkout`, no `reset`, no
   `stash`: un `MERGE_HEAD` o cambios presentes pueden ser de otra sesión).**
   `/home/cesar/Dev/scripts/sesion estado .` (informativo) y luego:
   `test "$(git -c core.fsmonitor= rev-parse HEAD)" = e9b56840a69334755217b7bac37247cf054f5680 && ! test -e "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)" && ! test -e .env && ! test -e public/storage && ! test -L public/storage`
2. **Fetch y comprobación de DEV**:
   `git -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin` y
   `git -c core.fsmonitor= cat-file -e 676cf8a688bac7827c21707a85159e667af07a94^{commit}`. Si `origin/develop` ya
   no es `DEV`, se sigue con `DEV` y se anota en el reporte.
3. **Merge del SHA fijado** (prohibido rebase):
   `git -c core.fsmonitor= merge --no-commit --no-ff 676cf8a688bac7827c21707a85159e667af07a94`, y
   `test "$(git -c core.fsmonitor= diff --name-only --diff-filter=U | tr '\n' ' ')" = "composer.lock "`.
   Si hay otro conflicto: `git -c core.fsmonitor= merge --abort` (el árbol estaba limpio en el paso 1) y reportar.
4. **composer.lock: partir del de DEV** (sobrescribe el archivo con marcadores que dejó el merge; sin `checkout`):
   `git -c core.fsmonitor= show 676cf8a688bac7827c21707a85159e667af07a94:composer.lock > composer.lock`.
   Prohibido recalcular o editar el `content-hash` a mano.
5. **Entorno**. Primero comprobar que la imagen trae gitleaks y pdftoppm:
   `docker run --rm --entrypoint sh ci-php85-conflictos:8.5.13 -c 'gitleaks version && command -v pdftoppm'`; si
   falla, reconstruirla con la receta (no editarla):
   `/home/cesar/bin/carga-segura ci-php85-build -- docker build -f /home/cesar/.cache/ci-composer/Dockerfile.ci-php85 -t ci-php85-conflictos:8.5.13 /home/cesar/.cache/ci-composer`
   y repetir la comprobación. Luego `/home/cesar/bin/carga-segura p182-arriba -- bash .superpowers/minimax/conflicto-182/ci-php.sh arriba`.
6. **Bump mínimo**, con scripts: el `post-update-cmd` republica `muni-ui-filament` (y `laravel-assets`) y el
   `post-autoload-dump` corre `package:discover` y `filament:upgrade` **antes** del publish, así que no hace falta un
   `package:discover` aparte; `git config core.hooksPath` se salta solo porque en un worktree `.git` es archivo.
   El repositorio `path` `.paquetes-locales/filament-upload` está dentro del montaje. El token va **solo en línea**:
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura p182-update -- bash .superpowers/minimax/conflicto-182/ci-php.sh composer update muni-graneros/laravel-muni-ui --with=muni-graneros/laravel-muni-ui:0.22.2 --no-interaction --prefer-dist --no-progress`
   Sin `--ignore-platform-reqs` ni `--no-scripts`. Si falla o quiere mover otro paquete, detenerse y reportar.
   Luego `git -c core.fsmonitor= add composer.lock`.
7. **Instalación como el CI** («Instalar dependencias»; su `composer config policy.advisories.block false` previo se
   omite porque `composer.json` ya lo trae y esa orden reescribiría un archivo versionado; si falla por red, se
   repite una vez, como los reintentos del CI):
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura p182-install -- bash .superpowers/minimax/conflicto-182/ci-php.sh composer install --no-interaction --prefer-dist --no-progress`
8. «Preparar entorno» del CI (`.env` y `public/storage` están ignorados y el paso 1 garantizó que no existían):
   `cp .env.example .env && bash .superpowers/minimax/conflicto-182/ci-php.sh php artisan key:generate && bash .superpowers/minimax/conflicto-182/ci-php.sh php artisan storage:link`.
9. Verificación de la Tarea 1 (abajo) en verde, en orden.
10. **Commit del merge** (solo con todo en verde):
    `/home/cesar/bin/carga-segura p182-commit -- git -c core.fsmonitor= commit -m "merge: integra develop en el bump de laravel-muni-ui 0.22.2" -m "composer.lock parte del de develop y solo sube muni-ui a 0.22.2 con Composer 2.11.3 (content-hash con config.policy y plugin-api-version de develop, sin editarlos a mano); tema republicado idéntico al del PR."`
    Sin `Co-Authored-By` ni atribución a IA. Sin push.
11. Verificación final (abajo) y limpieza de lo creado por este plan:
    `bash .superpowers/minimax/conflicto-182/ci-php.sh abajo && rm -f .env public/storage`.

### Verificación Tarea 1

Cada una con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-182 1 '<cmd>'`
desde la raíz del worktree, en este orden:

1. Sin conflictos en ningún archivo: `test -z "$(git -c core.fsmonitor= ls-files -u)" && ! git -c core.fsmonitor= grep -n -E '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' && git -c core.fsmonitor= diff --cached --check 676cf8a688bac7827c21707a85159e667af07a94` → exit 0.
2. Lock: `python3 -I .superpowers/minimax/conflicto-182/lock_igual.py 676cf8a688bac7827c21707a85159e667af07a94 e9b56840a69334755217b7bac37247cf054f5680 muni-graneros/laravel-muni-ui --autoprueba && python3 -I .superpowers/minimax/conflicto-182/lock_igual.py 676cf8a688bac7827c21707a85159e667af07a94 e9b56840a69334755217b7bac37247cf054f5680 muni-graneros/laravel-muni-ui` → exit 0.
3. Lock al día con `composer.json` según el Composer que lo generó: `bash .superpowers/minimax/conflicto-182/ci-php.sh composer validate --no-check-publish --no-check-all` → exit 0. (Probado por el arquitecto: con un `content-hash` que no calza, Composer 2.11.3 imprime «The lock file is not up to date…» y sale 2.)
4. Versión instalada y tema publicado = manifiesto del tag en el paquete instalado, y nada más cambió: `grep -q '"reference": "704b86136aa83469a89162017a084a4f10070269"' vendor/composer/installed.json && cmp vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css && cmp vendor/muni-graneros/laravel-muni-ui/resources/js/filepond-video.js public/vendor/muni-ui/filepond-video.js && cmp vendor/muni-graneros/laravel-muni-ui/resources/js/nombre-accesible-select.js public/vendor/muni-ui/nombre-accesible-select.js && git -c core.fsmonitor= diff --quiet e9b56840a69334755217b7bac37247cf054f5680 -- public/vendor/muni-ui && git -c core.fsmonitor= diff --quiet && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard)"` → exit 0. (El `git diff --quiet` sin argumentos y la lista de no rastreados vacía cubren el paso del CI «Assets publicados al día con el lock».)
5. `bash .superpowers/minimax/conflicto-182/ci-php.sh composer check-platform-reqs` → exit 0.
6. «Migraciones» del CI: `/home/cesar/bin/carga-segura p182-migrate -- bash .superpowers/minimax/conflicto-182/ci-php.sh php artisan migrate --force` → exit 0.
7. Candados dirigidos — los del PR, el del lock, la CSP con petición real y los nuevos de develop: `/home/cesar/bin/carga-segura p182-foco -- bash .superpowers/minimax/conflicto-182/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/PinDeFilamentShieldTest.php tests/Feature/MuniUiVersionYTemaTest.php tests/Feature/Seguridad/EstilosDelPaqueteConNonceTest.php tests/Feature/Seguridad/CuerpoCoherenteConLaPoliticaTest.php tests/Feature/Seguridad/NoncePorPeticionTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/MfaVersion1262Test.php` → exit 0, sin `skipped` (incluye «mantiene el lock sincronizado con composer.json»).
8. Vistas: «Comprobar que todas las vistas compilan»: `bash .superpowers/minimax/conflicto-182/ci-php.sh php artisan view:cache` → exit 0.
9. Suite Pest completa, el comando del paso «Pest» (con `pdftoppm` y `gitleaks` en la imagen, como el job): `/home/cesar/bin/carga-segura p182-pest -- bash .superpowers/minimax/conflicto-182/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest` → exit 0.
10. PHPStan nivel 8 sin baseline, comando del CI: `/home/cesar/bin/carga-segura p182-stan -- bash .superpowers/minimax/conflicto-182/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → exit 0.
11. Pint del CI: `/home/cesar/bin/carga-segura p182-pint -- bash .superpowers/minimax/conflicto-182/ci-php.sh ./vendor/bin/pint --test` → exit 0.
12. Pint del `CLAUDE.md` del repo (`vendor/bin/pint --dirty --format agent`) sin cambios resultantes: `bash .superpowers/minimax/conflicto-182/ci-php.sh ./vendor/bin/pint --dirty --format agent && git -c core.fsmonitor= diff --quiet` → exit 0. Si Pint reformatea algo, detenerse y reportar.
13. Auditoría del CI: `bash .superpowers/minimax/conflicto-182/ci-php.sh composer audit --no-dev --format=plain` → exit 0.

**Qué NO se corre localmente (queda para el CI y se dice en el reporte):** el job `seguridad` (Trivy), el job
Playwright E2E, el workflow de Secretos y `desplegar.yml`. Del job `tests` se corre todo, incluido Pest completo
contra MariaDB 11 y Redis 7 reales.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-182 final '<cmd>'`:

1. `bash .superpowers/minimax/conflicto-182/verificar_merge.sh` → exit 0 y `fallas=0`. Comprueba: dos padres,
   `HEAD^1 = OLD`, `HEAD^2 = DEV`; árbol limpio incluyendo no rastreados; índice sin entradas sin fusionar;
   `git diff --name-only DEV HEAD` = exactamente `composer.json`, `composer.lock`,
   `public/vendor/muni-ui/filament.css`, `tests/Feature/MuniUiVersionYTemaTest.php`,
   `tests/Feature/Seguridad/EstilosDelPaqueteConNonceTest.php`; `composer.json`, todo `public/vendor/muni-ui` y los
   dos tests idénticos a `OLD`; `lock_igual.py` sobre `HEAD:composer.lock`; sin marcadores (regex estricta) en todo
   `HEAD`; `git diff --check DEV HEAD` limpio; mensaje sin `Co-Authored-By` ni atribución a IA; los candados del
   PR sin `skip`/`todo`.

## Ronda 2: solo se repite la verificación 9 (el merge ya está commiteado)

La revisión 1 marcó un solo rojo: la verificación 9 de la Tarea 1, la suite Pest completa con `ci-php.sh`. Fallaron
dos casos de `CredencialesDeDesarrolloTest`, los dos por el entorno y no por el merge:
- En la imagen no estaba el binario de docker («sh: exec: line 0: docker: not found»).
- gitleaks se pasó del timeout de 60 s: con 4 CPU tardó 105 s.

El runner del CI tiene las dos cosas. La corrida equivalente del constructor (`p182-pest-ci`, con docker y más CPU)
dio 2386 passed y 0 failed.

**Decisión del arquitecto.** Se amplía `ci-php.sh`, que es del arquitecto (respaldo en `ci-php.sh.v-antes-ronda2`):
- monta el CLI de docker con su plugin compose y el socket del host;
- sube el contenedor a 12 CPU.

La verificación 9 se repite con el **mismo comando** del plan. No se acepta `p182-pest-ci` en su lugar.

En esta ronda:
1. **NO** se repite el merge, el bump ni ningún commit, y no se edita `ci-php.sh`.
2. Se levanta el entorno: `/home/cesar/bin/carga-segura p182-arriba -- bash .superpowers/minimax/conflicto-182/ci-php.sh arriba`.
3. Se rehace el paso 8, «Preparar entorno», tal como está escrito, porque la limpieza anterior borró `.env` y
   `public/storage`. Luego se repite la verificación 6 (migraciones), que la suite necesita.
4. Se registra con `VER conflicto-182 1 '<cmd>'` la verificación 9, con su comando literal, y tiene que salir en
   verde.
5. Se repite la «Verificación final» y la limpieza del paso 11, tal como están escritas: `ci-php.sh abajo`, y
   después se borran `.env` y `public/storage`.
6. Si la verificación 9 vuelve a salir en rojo: `bloqueo.md` con los casos que fallan y su salida. No se toca código
   ni tests.

## Fuera de alcance

- Subir cualquier otro paquete, `composer update` sin filtro, `composer config`, tocar `composer.json`,
  `config.policy` o `PinDeFilamentShieldTest`.
- Editar a mano `content-hash`, `plugin-api-version`, `time`/`published-time` o el CSS publicado.
- Republicar a mano otros tags (`laravel-assets`, Filament): lo que corran los scripts de Composer tiene que dejar
  `public/` igual a `DEV` + el tema del PR, o se reporta.
- Fijar la versión de Composer en los workflows (cambio de CI ajeno a este PR; queda como sugerencia).
- CHANGELOG (el PR no lo toca).
- Editar `ci-php.sh`, `lock_igual.py` o `verificar_merge.sh`.
- Rebase, push, PR, merge a develop. `~/.claude`, la skill y `.superpowers/` salvo `conflicto-182/`.

## Respuesta a la crítica

Correcciones comunes (a–h), aplicadas: (a) `DEV = 676cf8a` fijado tras fetch y usado en merge, `lock_igual.py` y
aceptación; diagnóstico recalculado (22 commits) y el conflicto localizado por paquete, no por línea. (b) sin
`--ignore-platform-reqs`; PHP 8.5.13 con las extensiones del job + Composer 2.11.3; ya no se llama «del CI» a
`composer:2.11.1`. (c) `COMPOSER_AUTH` solo en línea en cada orden composer. (d) precondición que aborta sin tocar
nada; `composer.lock` con `git show DEV:composer.lock >`; `.env` y `public/storage` solo si no existían, borrados al
final. (e) marcadores en todo el árbol, con la variante estricta porque la común da 55 falsos positivos en `DEV`.
(f) `verificar_merge.sh`. (g) job `tests` completo (install, assets, `view:cache`, Pint, PHPStan 8, audit,
migraciones, Pest completo con `pdftoppm` y `gitleaks`) + Pint del `CLAUDE.md` + candados nuevos de develop.
(h) `lock_igual.py` compara todo el lock, incluido `plugin-api-version`, y el objeto completo de muni-ui; los
scripts de Composer corren, así que `package:discover` precede al publish.

1. **Referencias desactualizadas / líneas del lock** — aplicada.
2. **`--no-scripts` impide `package:discover` antes de `vendor:publish`** — aplicada de otra forma: se quita
   `--no-scripts`; `post-autoload-dump` (discover) corre antes que `post-update-cmd` (publish).
3. **`lock_igual.py` no verifica todo el lock** — aplicada: todas las claves de nivel superior contra `DEV`, solo
   `content-hash` y el objeto de muni-ui pueden diferir.
4. **`plugin-api-version` 2.6.0 vs 2.11.0** — aplicada en `lock_igual.py` (exige el de `DEV`) y con
   `composer validate` del mismo Composer que generó el lock. Agregar la aserción a `PinDeFilamentShieldTest` se
   rechaza aquí: cambiaría un test fuera del PR; queda como sugerencia en el reporte.
5. **`composer:2.11.1` no es «la versión del CI»** — aplicada: se elimina la afirmación; se usa y registra 2.11.3,
   la que el CI instala hoy según su log; `plugin-api-version` resultante = el de `DEV` (lo exige `lock_igual.py`).
   Fijar Composer en los workflows se rechaza en este plan (cambio de CI ajeno al PR).
6. **`--ignore-platform-reqs`** — aplicada: eliminado, sin excepciones por extensión (la imagen trae las del job), y
   `check-platform-reqs`.
7. **La verificación no reproduce el CI** — aplicada: `view:cache`, Pest completo, Pint completo y `composer audit`.
8. **El test de nonce solo renderiza el componente** — aplicada: `CuerpoCoherenteConLaPoliticaTest` y
   `NoncePorPeticionTest` en los candados dirigidos, además de la suite completa.
9. **`grep` sale 1 sin marcadores** — aplicada: `! git grep …` (éxito = sin coincidencias).
10. **Precondición de `MERGE_HEAD` y `merge --abort` ante cualquier estado** — aplicada la comprobación real de
    `MERGE_HEAD` con `--git-path`; rechazado el `merge --abort` automático de la propuesta: un merge a medias o
    cambios presentes pueden ser de otra sesión, así que se detiene y reporta. `merge --abort` solo se permite tras el
    merge propio del paso 3, con el árbol limpio comprobado.
11. **`COMPOSER_AUTH` exportado** — aplicada: asignación en línea; nada que `unset`. Nunca se imprime ni él ni
    `GH_TOKEN`.
12. **Supply chain del paquete objetivo** — aplicada: `lock_igual.py` exige `source.url`, `dist.url`, ambas
    referencias y `dist.type`, y se corre `composer audit`.
13. **Segundo padre no verificado** — aplicada: `HEAD^1 = OLD` y `HEAD^2 = DEV`.

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
