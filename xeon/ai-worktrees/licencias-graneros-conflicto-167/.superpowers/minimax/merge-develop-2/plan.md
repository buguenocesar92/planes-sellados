# merge-develop-2 — licencias-graneros PR #167: segunda integración de develop (trae #169)

Repo: `muni-graneros/licencias-graneros`. Worktree: `/home/cesar/ai-worktrees/licencias-graneros-conflicto-167`,
rama `chore/claude-muni-ui-0222-20261123`. Todo se corre desde la raíz del worktree.

El PR sube `muni-graneros/laravel-muni-ui` 0.19.0 → 0.22.2. Su cabeza local `37578c0` ya integró develop `01423a6`
(carril `conflicto-167`, aprobado). Después entró a develop el PR #169 (paleta AA del panel, `e3a4abb`), que trae
además #179 (Filament 5.12.1, laravel-csp 3.32.0, typesense-php 6.1.1). Este carril integra ese develop.

## Constantes (fijadas por el arquitecto el 29-nov tras `fetch`; no se recalculan)

| Nombre | SHA | Qué es |
|---|---|---|
| `OLD` | `37578c0852e467119cb2c7c683f6f3088bfda852` | HEAD local del PR (merge aprobado del carril `conflicto-167`) |
| `DEV` | `e3a4abb3d29273c81c0156501225a3e76c56f4c0` | `origin/develop` tras el fetch (merge de #169); 13 commits que `OLD` no tiene |
| `MB`  | `01423a62f80315cf6bef94cf412647e9df99687b` | base común (`= OLD^2`) |

Se fusiona **el SHA `DEV`**, nunca la referencia móvil `origin/develop`. Nada usa `HEAD~1`, `HEAD^` ni rangos
relativos: cada comparación nombra `OLD`, `DEV` o `MB`.

**Aviso para el orquestador:** `origin/chore/claude-muni-ui-0222-20261123` (y la cabeza del PR #167 en GitHub) sigue
en `068f2e9`; `37578c0` está **solo en local** («adelante 13»). Este carril no empuja; el push lo hace quien orquesta.

Reglas del carril (todas obligatorias):

- `verificar.sh` va siempre con ruta absoluta:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-develop-2 <1|final> '<cmd>'`.
  Los comandos que llevan comillas simples se pasan con heredoc literal, sin reescribirlos:
  `bash …/verificar.sh merge-develop-2 1 "$(cat <<'CMD'` ⏎ `<comando tal cual>` ⏎ `CMD` ⏎ `)"`.
- git **siempre** con `-c core.fsmonitor=`.
- Lo pesado (levantar servicios, `composer install`, migraciones, Pest, PHPStan, Pint completo, el commit con su
  hook) **solo** por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno. Prohibido exportar, subir o tocar
  `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO` (ni en el entorno ni en línea).
- Prohibido: push, PR, merge en GitHub, `gh pr …` de escritura, `--no-verify`, rebase, `reset`, `stash`,
  `checkout`/`switch` de ramas, `rm -rf` y `mv` sobre `vendor/`. Si hay que borrar, `rm` simple de archivos concretos.
- Ninguna orden nombra el archivo de entorno de Laravel (el arnés la deniega). El paso «Preparar entorno» del CI lo
  reproduce `ci-php.sh` (ver abajo) sin crear ese archivo en el worktree.
- Herramientas del arquitecto en `.superpowers/minimax/merge-develop-2/` (probadas; el constructor **no** las edita;
  `.superpowers/` está en `.gitignore`):
  - `ci-php.sh` — igual al de `conflicto-167` (imagen `ci-php85-conflictos:8.5.13`: PHP 8.5.13 con las extensiones del
    job `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, opcache` + git + Composer 2.11.3; `arriba`/`abajo` levantan y
    borran MariaDB 11, Redis 7 y Typesense 30.2 del job), con `SLUG=merge-develop-2` y un cambio: todo comando que no
    sea `composer` recibe el paso «Preparar entorno» vía `entorno_ci.py` (`--env-file` de docker armado con la
    plantilla leída del **objeto git `DEV`**, más una `APP_KEY` efímera en `.app-key`, el equivalente de
    `key:generate`). Respeta la precedencia del runner: `env:` del job > `<env>` de `phpunit.xml` > plantilla (con
    Pest excluye las claves de `phpunit.xml` para que PHPUnit las fije como en el CI). `composer` no lo recibe porque
    en el CI «Instalar dependencias» va antes de «Preparar entorno». Probado: `APP_ENV=local`, `APP_LOCALE=es`,
    `MFA_ENABLED=false`, `DB_DATABASE=sistema_test`; con Pest, `APP_ENV`/`CACHE_STORE` quedan para `phpunit.xml`.
    **Decisión del orquestador (30-nov):** leer la plantilla versionada del objeto `DEV` y pasarla con `--env-file`
    es aceptable: no trae secretos y no se crea ningún archivo de entorno real en el worktree.
    La imagen trae git y monta el directorio git común: `git rev-parse HEAD` y `pint --dirty` funcionan dentro.
  - `resolucion.sh CHANGELOG.md` — CHANGELOG resuelto exacto (sale 3 si la forma del conflicto cambió).
  - `lock_igual.py` — copia sin cambios del de `conflicto-167` (exige lock = el de `DEV` salvo `content-hash` y el
    objeto completo de muni-ui, idéntico al de `OLD`; `--autoprueba` con cinco mutaciones).
  - `verificar_merge.sh` — aceptación final del merge commiteado.

## Diagnóstico

Medido por el arquitecto sin tocar el árbol (`git merge-tree --write-tree --name-only OLD DEV` → árbol
`8f196a1e659bcf4f84f00140afe7ce58db89ee17`, salida 1):

1. **`CHANGELOG.md` — conflicto de contenido.** Ambos lados insertan **una** viñeta tras `CHANGELOG.md:4` de `MB`
   (tope de `## Sin publicar`; `git diff -U0 MB OLD` y `git diff -U0 MB DEV` dan los dos `@@ -4,0 +5 @@`):
   `OLD` en `CHANGELOG.md:5` la de muni-ui 0.22.2 y tema republicado (`TemaMuniUiAlDiaTest`); `DEV` en
   `CHANGELOG.md:5` la de accesibilidad de la paleta (`generateV3Palette`, `PaletaDelPanelConContrasteTest`). La lista
   va de lo más nuevo a lo más viejo (la de Sentry, la última entrada previa, está arriba) y #167 entra a develop
   después de #169: **primero la del PR, luego la de #169, luego el resto** (`CHANGELOG.md:5-` de `MB`). Resultado:
   28 líneas = 27 de `DEV` + la viñeta del PR. Lo imprime `resolucion.sh` (probado).
2. **`composer.lock` — autofusión correcta, no se regenera.** Develop no tocó `composer.json` (su `content-hash`
   sigue en `39370216…`, igual a `MB`) ni el objeto de muni-ui («laravel-muni-ui queda fijo», `67e0d95`); el PR solo
   cambió ese objeto y el hash. Los hunks no se tocan, así que git los fusiona solos. Comprobado sobre el lock del
   árbol `8f196a1`: `lock_igual.py DEV OLD muni-graneros/laravel-muni-ui --lock <ese lock>` → «lock = base e3a4abb +
   muni-graneros/laravel-muni-ui v0.22.2 (704b861), idéntico al del PR», salida 0; `content-hash` `587682c3…` = el
   de `OLD`; `plugin-api-version` `2.11.0` en los tres; 172 paquetes y 61 de desarrollo; y `composer validate
   --no-check-publish --no-check-all` con Composer 2.11.3 sobre `composer.json` de `OLD` + ese lock → «valid»,
   salida 0. muni-ui 0.22.2 solo pide `illuminate/support|view ^12|^13` y `php ^8.3`: no choca con Filament 5.12.1.
3. Resto: `git diff --name-only DEV 8f196a1` = exactamente `CHANGELOG.md composer.json composer.lock
   public/vendor/muni-ui/filament.css tests/Feature/TemaMuniUiAlDiaTest.php` (los 5 del PR). Lo que trae develop
   (`app/Providers/Filament/AdminPanelProvider.php`, `CLAUDE.md`, 8 assets de `public/js|css/filament`,
   `tests/Feature/PaletaDelPanelConContrasteTest.php`, el lock) entra sin conflicto. `ci.yml`, `phpunit.xml` y la
   plantilla de entorno no cambian entre `MB` y `DEV`.
4. **`vendor/` está desfasado**: es el de `OLD` (Filament 5.12.0). Hay que correr `composer install` (no `update`)
   del lock fusionado; su `post-autoload-dump` corre `filament:upgrade`, que republica los assets: deben quedar
   iguales a los que develop ya versionó para 5.12.1 (paso «Assets de Filament al día» del CI).
5. **`git commit --only` no sirve para un merge** (probado en un repo de prueba: con rutas, «no se puede realizar un
   commit parcial durante una fusión», 128; sin rutas, «--only sin ruta no tiene sentido», 128). El merge se
   commitea con `git commit` normal, y el riesgo del índice compartido se cubre con una comprobación exacta del
   índice justo antes (paso 9) y con `verificar_merge.sh` después.
6. El `pre-commit` del repo (`.githooks/pre-commit:35`, `core.hooksPath=.githooks`) toma como staged todos los
   `.php` que trae develop y corre gitleaks, Pint y PHPStan con el PHP del host (8.4.28) sobre un `vendor/`
   instalado con 8.5.13, y **puede re-stagear** lo que Pint reformatee. Si eso pasa, `verificar_merge.sh` lo detecta
   («diff contra develop = solo los archivos del PR»). Medido sobre el lock fusionado: ningún paquete exige
   `php >= 8.5` como mínimo (el mayor mínimo es `>=8.4.1`, `symfony/uid` y `symfony/var-dumper`; el `^8.5` de
   `dragonmantank/cron-expression` es una alternativa de `^8.2|…|^8.5`); `vendor/composer/platform_check.php` de
   hoy pide `PHP_VERSION_ID >= 80401` y `php -r 'require "vendor/autoload.php";'` en el host sale 0. Igual se
   comprueba tras el install (verificación 14), para que un fallo aparezca antes del commit con causa legible.
7. Comprobado por el arquitecto con shell el 30-nov (lo que la crítica marcó NO VERIFICADO):
   `git merge-base OLD DEV = MB = OLD^2`; `DEV` tiene 13 commits que `OLD` no, `OLD` 3 que `DEV` no; hunks de
   CHANGELOG `@@ -4,0 +5 @@` en `MB..OLD` y en `MB..DEV`; `content-hash` `587682c3…` en `OLD` y `39370216…` en `DEV`
   y en `MB`; `704b861…` aparece 3 veces en el lock de `OLD`; la imagen `ci-php85-conflictos:8.5.13` existe
   (`sha256:2ade091d…`); `rerere.enabled` no está definido (ni global ni en el repo) y no hay `rr-cache`; **`DEV`
   cambia los 8 assets de Filament respecto de `OLD`** (`public/css/filament/filament/app.css` y 7 de
   `public/js/filament/…`), así que con el merge sin commitear salen staged contra `HEAD`; ningún archivo
   versionado de `DEV` tiene líneas de marcador (`git grep` de la regex de la verificación 2: 0 coincidencias);
   `installed.json` lista `"name": "filament/filament"` y en la línea siguiente `"version": "v5.12.0"` (el
   `grep -A2` sirve); con un `content-hash` desfasado, `composer validate` de 2.11.3 imprime «The lock file is not
   up to date…» y sale 2.
8. La entrega cambia archivos fuera de `*.md`/`.superpowers/` (`composer.lock`, CSS, tests), así que
   `comprobar-entrega.sh:149-164` exige `red-team-fuzzer` y `universal-pattern-detector` con salida 0.

## Patrones de diseño (Refactoring Guru)

**No.** Es una integración de ramas: resolver un CHANGELOG y validar un lock autofusionado. No introduce clases,
responsabilidades ni colaboraciones nuevas que diseñar; los scripts auxiliares son verificaciones de un solo uso.

## Tarea 1 — Merge de DEV con resolución

**Regla de detención (aplica a todo el carril).** «Detenerse y reportar» significa, en este orden: si ya se corrió
el paso 6, `bash .superpowers/minimax/merge-develop-2/ci-php.sh abajo`; luego `/home/cesar/Dev/scripts/sesion
soltar .`; y reportar. El merge sin commitear (si lo hay) **se deja como está** y se dice en el reporte; nunca
`merge --abort` salvo en el caso exacto del paso 3.

1. **Precondiciones (si alguna falla: detenerse y reportar; no `merge --abort`, no `checkout`, no `reset`, no
   `stash`).** `/home/cesar/Dev/scripts/sesion estado .` (informativo; si hay marcador ajeno, reportarlo y seguir
   solo si `git status` está limpio) y luego:
   `test "$(git -c core.fsmonitor= rev-parse HEAD)" = 37578c0852e467119cb2c7c683f6f3088bfda852 && ! test -e "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"`
   Si pasan: `/home/cesar/Dev/scripts/sesion tomar . "merge-develop-2: integra develop e3a4abb en el PR #167"`.
2. **Fetch y comprobación de DEV:**
   `git -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin` y
   `git -c core.fsmonitor= cat-file -e e3a4abb3d29273c81c0156501225a3e76c56f4c0^{commit}`. Si `origin/develop` ya no
   es `DEV`, se sigue con `DEV` y se anota en el reporte (no se re-planifica).
3. **Merge del SHA fijado** (prohibido rebase), sin rerere:
   `git -c core.fsmonitor= -c rerere.enabled=false merge --no-commit --no-ff e3a4abb3d29273c81c0156501225a3e76c56f4c0`
   **Devuelve 1: es el conflicto esperado. No encadenar con `&&` ni tratar ese 1 como fallo.** Acto seguido, como
   orden separada:
   `test "$(git -c core.fsmonitor= diff --name-only --diff-filter=U | tr '\n' ' ')" = "CHANGELOG.md "`.
   Solo si ese `test` falla (otro conflicto, o ninguno): `git -c core.fsmonitor= merge --abort` (el árbol estaba
   limpio) y detenerse y reportar.
4. **CHANGELOG** (no a mano):
   `bash .superpowers/minimax/merge-develop-2/resolucion.sh CHANGELOG.md > .superpowers/minimax/merge-develop-2/CHANGELOG.resuelto && cp .superpowers/minimax/merge-develop-2/CHANGELOG.resuelto CHANGELOG.md && git -c core.fsmonitor= add CHANGELOG.md`.
5. **composer.lock: no se toca.** Se queda el autofusionado; no regenerar, no `composer update`.
6. **Validación antes de instalar nada:** las verificaciones **1, 2, 3 y 4** de la Tarea 1 (ninguna necesita
   `vendor/` actualizado ni los servicios). Si alguna falla, detenerse y reportar: así `post-autoload-dump`
   (`composer.json:72-76`) nunca corre con `COMPOSER_AUTH` sobre un lock cuyo `dist.url`/`source.reference` no se
   validó.
7. **Entorno** (el `abajo` previo limpia restos de un intento anterior; sin él, `docker run --name` falla por nombre
   duplicado): `bash .superpowers/minimax/merge-develop-2/ci-php.sh abajo && /home/cesar/bin/carga-segura md2-arriba -- bash .superpowers/minimax/merge-develop-2/ci-php.sh arriba`.
8. **Instalación como el CI** («Instalar dependencias»; el `composer config policy.advisories.block false` previo del
   CI se omite porque `composer.json` ya lo trae y esa orden reescribiría un archivo versionado). Primero la guarda
   del token: `test -n "$(gh auth token --user muni-graneros 2>/dev/null)"` (si falla, detenerse y reportar). Luego,
   con el token **solo en línea** y **sin envolver en `verificar.sh`** (que escribe el comando literal en
   `verificacion.txt`):
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura md2-install -- bash .superpowers/minimax/merge-develop-2/ci-php.sh composer install --no-interaction --prefer-dist --no-progress`
   Sin `--ignore-platform-reqs` ni `--no-scripts`.
9. Verificaciones **5 a 14** de la Tarea 1, en orden. La primera que falle: detenerse y reportar.
10. **Índice exacto antes de commitear** (sustituye a `--only`, que git no admite en un merge):
    `test -e "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)" && test "$(cat "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)")" = e3a4abb3d29273c81c0156501225a3e76c56f4c0 && test "$(git -c core.fsmonitor= diff --cached --name-only e3a4abb3d29273c81c0156501225a3e76c56f4c0 | tr '\n' ' ')" = "CHANGELOG.md composer.json composer.lock public/vendor/muni-ui/filament.css tests/Feature/TemaMuniUiAlDiaTest.php " && git -c core.fsmonitor= diff --quiet && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard)"`
11. **Commit del merge** (solo con todo en verde):
    `/home/cesar/bin/carga-segura md2-commit -- git -c core.fsmonitor= commit -m "merge: integra develop (#169) en el bump de laravel-muni-ui 0.22.2" -m "CHANGELOG conserva ambas entradas, primero la de muni-ui 0.22.2 y luego la de la paleta AA. composer.lock es la autofusión: el de develop (Filament 5.12.1) con solo muni-ui en 0.22.2 y el content-hash del PR; composer.json no cambia."`
    Sin `Co-Authored-By` ni ninguna atribución a IA. Sin push. Sin `--no-verify`: si el hook falla, detenerse y
    reportar.
12. Verificación final (abajo) y cierre:
    `bash .superpowers/minimax/merge-develop-2/ci-php.sh abajo && rm -f .superpowers/minimax/merge-develop-2/CHANGELOG.resuelto && /home/cesar/Dev/scripts/sesion soltar .`.

### Verificación Tarea 1

Cada una con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-develop-2 1 '<cmd>'`
desde la raíz del worktree (las que llevan comillas simples, con el heredoc literal). Las 1–4 van en el paso 6; las
5–14 en el paso 9.

1. CHANGELOG exacto: `cmp CHANGELOG.md <(bash .superpowers/minimax/merge-develop-2/resolucion.sh CHANGELOG.md) && test "$(wc -l < CHANGELOG.md)" -eq 28` → exit 0.
2. Sin conflictos en ningún archivo: `test -z "$(git -c core.fsmonitor= ls-files -u)" && ! git -c core.fsmonitor= grep -n -E '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' && git -c core.fsmonitor= diff --cached --check e3a4abb3d29273c81c0156501225a3e76c56f4c0` → exit 0. (En `DEV` la regex da 0 coincidencias: no hay líneas legítimas que choquen.)
3. Lock = develop + solo muni-ui, con el hash del PR: `python3 -I .superpowers/minimax/merge-develop-2/lock_igual.py e3a4abb3d29273c81c0156501225a3e76c56f4c0 37578c0852e467119cb2c7c683f6f3088bfda852 muni-graneros/laravel-muni-ui --autoprueba && python3 -I .superpowers/minimax/merge-develop-2/lock_igual.py e3a4abb3d29273c81c0156501225a3e76c56f4c0 37578c0852e467119cb2c7c683f6f3088bfda852 muni-graneros/laravel-muni-ui && git -c core.fsmonitor= diff --quiet 37578c0852e467119cb2c7c683f6f3088bfda852 -- composer.json && grep -q '"content-hash": "587682c3f6e29b7d7b4d1e03799fb93e"' composer.lock` → exit 0.
4. `composer validate` con el Composer del CI de hoy, comprobando también el texto (2.11.3 sale 2 con el lock desfasado; probado):
   `bash .superpowers/minimax/merge-develop-2/ci-php.sh composer validate --no-check-publish --no-check-all > .superpowers/minimax/merge-develop-2/validate.log 2>&1; rc=$?; cat .superpowers/minimax/merge-develop-2/validate.log; test "$rc" -eq 0 && ! grep -q 'not up to date' .superpowers/minimax/merge-develop-2/validate.log` → exit 0.
5. Instalado = lock, y assets al día. El paso «Assets de Filament al día» del CI (`ci.yml:165`) mira `git status`
   sobre un checkout commiteado; aquí el merge no está commiteado y `DEV` cambia los 8 assets respecto de `HEAD`
   (salen staged), así que se compara el árbol contra el índice y el índice contra `DEV`:
   `grep -q '"reference": "704b86136aa83469a89162017a084a4f10070269"' vendor/composer/installed.json && grep -A2 -F '"name": "filament/filament"' vendor/composer/installed.json | grep -q '"version": "v5.12.1"' && git -c core.fsmonitor= diff --quiet -- public/js/filament public/css/filament public/fonts/filament && git -c core.fsmonitor= diff --cached --quiet e3a4abb3d29273c81c0156501225a3e76c56f4c0 -- public/js/filament public/css/filament public/fonts/filament && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard -- public/js/filament public/css/filament public/fonts/filament)" && cmp vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css && git -c core.fsmonitor= diff --quiet && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard)"` → exit 0.
6. `bash .superpowers/minimax/merge-develop-2/ci-php.sh composer check-platform-reqs` → exit 0.
7. Pint del CI: `/home/cesar/bin/carga-segura md2-pint -- bash .superpowers/minimax/merge-develop-2/ci-php.sh ./vendor/bin/pint --test` → exit 0.
8. PHPStan nivel 8, comando del CI: `/home/cesar/bin/carga-segura md2-stan -- bash .superpowers/minimax/merge-develop-2/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → exit 0.
9. Auditoría del CI: `bash .superpowers/minimax/merge-develop-2/ci-php.sh composer audit --no-dev --format=plain` → exit 0.
10. «Migraciones» del CI: `/home/cesar/bin/carga-segura md2-migrate -- bash .superpowers/minimax/merge-develop-2/ci-php.sh php artisan migrate --force` → exit 0.
11. Candados dirigidos (el del PR, el de #169 y los que ya traía develop), sin ningún saltado, incompleto ni riesgoso; sin tubería, para no ocultar el código de salida:
    `/home/cesar/bin/carga-segura md2-foco -- bash .superpowers/minimax/merge-develop-2/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/TemaMuniUiAlDiaTest.php tests/Feature/PaletaDelPanelConContrasteTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Unit/CiSinTokenEnDiscoTest.php > .superpowers/minimax/merge-develop-2/foco.log 2>&1; rc=$?; cat .superpowers/minimax/merge-develop-2/foco.log; test "$rc" -eq 0 && ! grep -qiE '\b(skipped|incomplete|risky)\b' .superpowers/minimax/merge-develop-2/foco.log` → exit 0.
12. Suite Pest completa, el comando del paso «Pest», con la salida guardada para listar los saltados:
    `/home/cesar/bin/carga-segura md2-pest -- bash .superpowers/minimax/merge-develop-2/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest > .superpowers/minimax/merge-develop-2/pest.log 2>&1; rc=$?; cat .superpowers/minimax/merge-develop-2/pest.log; exit "$rc"` → exit 0.
    El reporte **lista cada test saltado** con su motivo (`grep -niE 'skipped|todo' .superpowers/minimax/merge-develop-2/pest.log`); el `CLAUDE.md` del repo avisa que un `StemmingEspanolTest` saltado es un stemming sin verificar: con Typesense arriba no debe saltarse, y si se salta se reporta.
13. Pint del `CLAUDE.md` del repo (`vendor/bin/pint --dirty --format agent`) sin cambios resultantes; corre dentro de la imagen, que trae git, con el merge aún sin commitear (los «dirty» son los `.php` que trae develop): `bash .superpowers/minimax/merge-develop-2/ci-php.sh ./vendor/bin/pint --dirty --format agent && git -c core.fsmonitor= diff --quiet` → exit 0. Si Pint reformatea algo, detenerse y reportar (no commitear el reformateo).
14. El `vendor/` instalado con 8.5.13 carga con el PHP del host que usa el `pre-commit` (para que un `platform_check.php` que aborte el hook aparezca aquí, con causa legible): `php -r 'require "vendor/autoload.php"; echo "autoload host ok\n";'` → exit 0.

**Qué NO se corre localmente (queda para el CI y se dice en el reporte):** el job `seguridad` (Trivy), el job
Playwright E2E y `cd.yml`. Del job `tests` se corre todo, con MariaDB 11, Redis 7 y Typesense 30.2 reales y el
paso «Preparar entorno» reproducido por variables (no por archivo); si un test falla y el fallo depende solo del
entorno, se reporta con el nombre del test y la variable, sin tocar `ci-php.sh` ni `entorno_ci.py`.

## Verificación final

Con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-develop-2 final '<cmd>'`,
tras el commit y antes del `abajo` del paso 12:

1. `bash .superpowers/minimax/merge-develop-2/verificar_merge.sh` → exit 0 y `fallas=0`. Comprueba: dos padres,
   `HEAD^1 = OLD (37578c0)`, `HEAD^2 = DEV (e3a4abb)` por SHA; árbol limpio incluidos no rastreados; índice sin
   entradas sin fusionar; `git diff --name-only DEV HEAD` = exactamente los 5 archivos del PR; `composer.json`, todo
   `public/vendor/muni-ui` y `TemaMuniUiAlDiaTest.php` idénticos a `OLD`; CHANGELOG byte a byte igual a
   `resolucion.sh`; `lock_igual.py` sobre `HEAD:composer.lock`; `content-hash` de `HEAD` = el de `OLD`; sin
   marcadores en todo `HEAD`; `git diff --check DEV HEAD` limpio; mensaje sin `Co-Authored-By` ni atribución a IA;
   `TemaMuniUiAlDiaTest.php` y `PaletaDelPanelConContrasteTest.php` presentes y sin `skip`/`todo`.
   (Probado antes del merge: fallan solo los 6 chequeos que dependen de él.)
2. `red-team-fuzzer .` → exit 0.
3. `universal-pattern-detector --with-semgrep .` → exit 0.

Si 2 o 3 marcan un hallazgo en código que viene de develop (no en los 5 archivos del PR), **no se corrige** (fuera de
alcance): detenerse y reportar archivo:línea y regla. Si lo marcan en un archivo del PR, también se reporta sin
corregir.

## Fuera de alcance

- Regenerar el lock, `composer update` (con o sin filtro), `composer config`, cambiar `composer.json` o `config.policy`.
- Editar a mano el `content-hash`, `plugin-api-version`, el CSS publicado o los assets de Filament.
- Tocar código de la app, tests o `CLAUDE.md`: lo que trae develop entra tal cual.
- Editar `ci-php.sh`, `entorno_ci.py`, `resolucion.sh`, `lock_igual.py` o `verificar_merge.sh`, o cualquier archivo
  de `~/.claude`, de la skill, de `carga-segura` o de `.superpowers/` fuera de `merge-develop-2/`.
- Crear, copiar, leer o borrar el archivo de entorno de Laravel en el worktree.
- Rebase, push, PR, merge en GitHub, `--no-verify`, `git commit --only` (imposible en un merge; ver Diagnóstico 5).
- Corregir hallazgos de `red-team-fuzzer` o `universal-pattern-detector`: se reportan con archivo:línea.
- Fijar la versión de Composer en `ci.yml`/`cd.yml` (sugerencia pendiente del carril anterior).
- Nota para el orquestador: tras este merge la rama queda 2 merges por delante de `origin` (`068f2e9`); el push que
  actualiza el PR #167 lo hace quien orquesta, y cualquier PR que entre a develop antes y toque el tope del
  CHANGELOG volverá a chocar en esa línea.

## Respuesta a la crítica

Crítica de Fable (`critica-plan.md`, 30-nov, 9 objeciones). Respaldo previo: `plan.v1-antes-de-critica.md`.

1. **Verificación 5 falla siempre** — aplicada. Confirmado con shell: `git diff --name-only OLD DEV` lista los 8 assets
   de Filament. La cláusula `git status` se reemplazó por árbol = índice, índice = `DEV` y sin no rastreados en esas rutas.
2. **Faltan los escáneres** — aplicada: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` en la
   Verificación final (2 y 3), con la regla de reportar sin corregir. Confirmado que `comprobar-entrega.sh:149-164`
   los exige porque hay cambios fuera de `*.md`/`.superpowers/`.
3. **Lock validado después de instalar** — aplicada: nuevo paso 6 con las verificaciones 1–4 antes de `arriba` y del
   install; el paso 9 corre las 5–14.
4. **El `merge` sale 1** — aplicada: el paso 3 dice que el 1 es esperado, que no se encadena con `&&` y que el
   `test` va aparte; se agregó `-c rerere.enabled=false`. Comprobado: `rerere.enabled` no está definido y no hay `rr-cache`.
5. **Criterios que el exit no mide** — aplicada: las verificaciones 4 y 11 guardan el log, conservan `rc` y hacen
   `grep` sin tubería; la 12 guarda `pest.log` y el reporte lista los saltados. Comprobado: con el lock desfasado,
   `composer validate` de 2.11.3 sale 2, así que el `grep` es una segunda barrera.
6. **Sin limpieza al detenerse** — aplicada: regla de detención (`abajo` y luego `sesion soltar`, el merge se deja
   como está); el paso 7 corre `abajo` antes de `arriba`.
7. **Token vacío** — aplicada: la guarda `test -n "$(gh auth token …)"` va antes del install, y el install se marca
   explícitamente como no envuelto en `verificar.sh`.
8. **Protocolo `sesion`** — aplicada: `sesion tomar` en el paso 1, `sesion soltar` en el paso 12 y en la regla de
   detención (`CLAUDE.md:8-9` del repo).
9. **Hook con PHP del host** — aplicada como verificación 14 (`php -r 'require "vendor/autoload.php";'`). Medido: el
   mayor mínimo del lock fusionado es `>=8.4.1` (ningún paquete exige 8.5), y `platform_check.php` pide `>= 80401`;
   el host (8.4.28) carga el autoload de hoy con salida 0. Se registró en el Diagnóstico 6.

Lo marcado NO VERIFICADO quedó comprobado con shell y anotado en el Diagnóstico 7: relaciones `OLD`/`DEV`/`MB`, hunks,
`content-hash`, `704b861…`, la imagen, el formato de `installed.json`, los marcadores en `DEV`. Ningún resultado
contradijo el plan, salvo la objeción 1, que se corrigió.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
