Repo: hefesto-laravel-candados
Estado inicial: rama `plan/hefesto-laravel-candados` publicada, 1 commit por delante de `origin/develop`
  (`9cff533 chore: publica cambios locales pendientes`), sin PR. La rama base era `5ac0ecd`, **28 commits
  atrás** de `develop`: su merge habría revertido el candado de cabeceras de seguridad (PR #19), los hooks con
  la regla de tags (PR #14), la política de workflows y los tests de `pre-push-tags.bats`. `origin/main` en
  `30b2621`, `origin/develop` en `b58239d`. Sin PR abiertos hacia `main`.

Qué hice:
- Aislé el trabajo en un worktree (`/home/cesar/ai-worktrees/candados-cierre`) desde `origin/develop`, y
  **rebaseé el contenido** del commit de `plan/` sobre `develop` con `git cherry-pick`, en vez de mergear la
  rama estancada. Tres conflictos, resueltos así:
  - `.githooks/pre-push`: **quedé con la versión de `develop`**, que es un superconjunto estricto (55 líneas
    frente a 8: trae el bloque de tags, la verificación del pin del escaner y el escaneo de toda la ascendencia
    en rama nueva).
  - `README.md`: la cuenta de candados. `todos()` registra **9 de los 13** (contado con un script sobre el
    código, no a ojo).
  - `src/Candados.php`: cada lado añadía un método distinto (`cabecerasDeSeguridad` el de `develop`,
    `laBateriaSeEjecuta` el de `plan/`). **Conservé los dos.**
- **Corregí un defecto que venía del commit de `plan/`**: la modification de `.gitignore` dejaba el archivo sin
  salto de línea final (`.direnv/` sin `\n`). Lo devolví byte a byte igual que `develop`.
- **Versión 0.2.0**: los paquetes de Composer de este ecosistema no llevan campo `version` en `composer.json`
  (la versión la da el tag); subí la versión en el `CHANGELOG.md` y marqué los cambios incompatibles con
  **Rompe**. El commit toca la API pública: entra un candado nuevo en `todos()`.
- Publicación, PR a `develop`, CI verde en PHP 8.4 y 8.5, merge con `--merge` (vía `merge-gated.sh`), PR de
  release `develop`→`main`, merge con `AUTORIZAR_MAIN=1`, y tag `v0.2.0` verificado con `git merge-base
  --is-ancestor` contra el merge de `develop` (`01bcad5`) antes de empujarlo.

PR: #24 https://github.com/Hefesto-spa/hefesto-laravel-candados/pull/24 (→ develop)
    #25 https://github.com/Hefesto-spa/hefesto-laravel-candados/pull/25 (→ main)
Merge develop: 01bcad5604e7d70920250530f998616902461b81
Release main: cf24cd85afe79106101e7d52336de0eaea047ab2
Tag: v0.2.0 (anotado; `git merge-base --is-ancestor 01bcad5 v0.2.0` = OK. Verificado además por API: el tag
  apunta a `cf24cd8`, que es exactamente `main`)

CI: verde en los dos PRs, en PHP 8.4 y 8.5.
  - PR #24: `Pest + PHPStan + Pint + audit (8.4)` — success (31s), run 47598455942; `(8.5)` — success (32s).
  - PR #25: los mismos dos jobs — success (23s y 29s), runs 47598700879 y 47599649280.
  - Local antes del PR: `./vendor/bin/pest` → **193 passed** (720 assertions); `make test` → 193 passed;
    `./vendor/bin/pint --test` → `{"tool":"pint","result":"passed"}`; `./vendor/bin/phpstan analyse
    --memory-limit=1G --no-progress` (nivel 8, sin baseline) → `[OK] No errors`; `composer validate
    --no-check-publish --strict` → `./composer.json is valid`.

Producción: no despliega. El repo es una librería de Composer sin imagen ni flujo de despliegue; lo que se
publica es el tag `v0.2.0` para que los consumidores lo instalen por VCS.

Qué quedó a medias:
- **Impacto en los consumidores: cuatro sistemas dependen de este paquete** (`hefesto-scaffold`,
  `calify-fit-api`, `portafolio-backend`, `hefesto-cotizador`, todos con `hefesto/laravel-candados: ^0.1`).
  Los cuatro **no se rompen**: llaman a la fachada desde `tests/Feature/CandadosDelEcosistemaTest.php`, que
  está dentro de `tests/`, así que el candado nuevo los da por adoptados. Pero los cuatro registran los
  candados de a uno (no llaman `todos()` a secas, porque `todos()` no acepta argumentos), así que **no
  reciben `LaBateriaSeEjecuta` hasta que lo añadan a mano** con `Candados::laBateriaSeEjecuta()`. Si se quiere
  que lo adopten, hay que tocar esos cuatro archivos. No lo hice: está fuera del encargo y es un cambio en
  repos de otros carriles.
- **El `composer.lock` no está versionado** (está en `.gitignore`), así que el `LockSincronizadoTest` que trae
  el commit verifica el lock que genera el `composer install` de cada máquina, no uno versionado. El texto del
  CHANGELOG que traía el commit de `plan/` («el lock ahora trae Filament v5.10.2») describía un archivo que no
  se publica; lo reescribí para que diga lo que de verdad queda en el repo (la validación del manifiesto y las
  pruebas que fallan si la instalación no es la declarada). Lo verifiqué: `composer validate --no-check-publish
  --strict` pasa, y el lock local trae Filament v5.12.4 (dentro de `^5.10.1`).
- Quedan tres PRs DRAFT de planes de candados sin tocar (CAN-W01 rutas y CSRF, CAN-W14/15 metacandado de
  herramientas, CAN-W07 CSP) y el PR #23 «CI fuera del Xeon» abierto. No los toqué: son carriles paralelos.
