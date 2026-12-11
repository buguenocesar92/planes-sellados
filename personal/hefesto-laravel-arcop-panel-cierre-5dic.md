Repo: hefesto-laravel-arcop-panel
Estado inicial: rama `plan/hefesto-laravel-arcop-panel` publicada, 1 commit por delante de `origin/develop`
  (`0fea0fc chore: publica cambios locales pendientes`), sin PR. La rama base era `ef790f5`, **4 commits
  atrás** de `develop`: su merge habría revertido el fix de ruta nula (`acb9acf`, PR #4) y el trabajo de
  CI (`76e1b0e`, PR #6). `origin/main` en `a4885fc`, `origin/develop` en `4e0a7ce`. Sin PR abiertos hacia
  `main` (el único PR abierto era el DRAFT #7 «Reescritura limpia 1.0.0», que no bloquea).

Qué hice:
- Aislé el trabajo en un worktree (`/home/cesar/ai-worktrees/arcop-panel-cierre`) desde `origin/develop`,
  y **rebaseé el contenido** del commit de `plan/` sobre `develop` con `git cherry-pick`, en vez de
  mergear la rama estancada. Un solo conflicto (AccionesController): lo resolví **a favor de la versión
  de `plan/`**, que es más estricta y subsume el fix de `develop` (la lista blanca de vistas implica el
  404 de ruta nula).
- **Terminé lo que estaba a medias** con TDD: añadí el test «responde 404 si la acción de la ruta no está
  en la lista de vistas» (`tests/AccionesRutaNulaTest.php`) y verifiqué que **detecta** el código anterior
  (lo revertí a mano: falla con `Error: Call to a member function estaResuelta() on null` en vez de
  `NotFoundHttpException`).
- **Versión 0.2.0**: los paquetes de Composer de este ecosistema no llevan campo `version` en
  `composer.json` (la versión la da el tag); subí la versión en el `CHANGELOG.md` y marqué los cambios
  incompatibles con **Rompe**. El commit toca la API pública: PHP `^8.3`→`^8.4`, `illuminate/*`
  `^12.0|^13.0`→`^13.0`, `hefesto/laravel-shared` `^0.1`→`^0.2`, Pest `^3|^4`→`^4`, Testbench
  `^9|^10|^11`→`^11`, y el nombre de la vista deja de armarse con la ruta.
- Publicación, PR a `develop`, CI verde, merge con `--merge` (vía `merge-gated.sh`), PR de release
  `develop`→`main`, merge con `AUTORIZAR_MAIN=1`, y tag `v0.2.0` verificado con `git merge-base
  --is-ancestor` contra el merge de `develop` (`3c66d3a`) antes de empujarlo.

PR: #9 https://github.com/Hefesto-spa/hefesto-laravel-arcop-panel/pull/9 (→ develop)
    #10 https://github.com/Hefesto-spa/hefesto-laravel-arcop-panel/pull/10 (→ main)
Merge develop: 3c66d3a3a55a283aaddb7aa3bc0512f0617232e2
Release main: 5c3ad080459523793e56f572d6199b194c0a48ea
Tag: v0.2.0 (apunta al merge de `main`; `git merge-base --is-ancestor 3c66d3a v0.2.0` = OK)

CI: verde en los dos PRs.
  - PR #9: `Pint + PHPStan + Pest` — success (28s), run 47596829833.
  - PR #10: `Pint + PHPStan + Pest` — success (28s), runs 47597172465 y 47597209914.
  - Local antes del PR: `./vendor/bin/pest` → **103 passed, 1 skipped** (el skip es
    `IndiceLineaDeTiempoTest` «con MariaDB/MySQL real»: exige el motor, SQLite no soporta la columna
    generada con `json_unquote()`/`json_extract()`; el propio test lo declara y dice que queda sin
    ejercitar en este entorno); `./vendor/bin/pint --test` → `{"tool":"pint","result":"passed"}`;
    `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (nivel 8, sin baseline) → `[OK] No
    errors`; `composer audit --no-dev --format=plain` → sin avisos.

Producción: no despliega. El repo es una librería de Composer sin imagen ni flujo de despliegue; lo que
se publica es el tag `v0.2.0` para que los consumidores lo instalen por VCS.

Qué quedó a medias:
- **El PR #7 «Reescritura limpia de hefesto-laravel-arcop-panel 1.0.0» (DRAFT) queda en pie y ahora
  tiene que rebasarse sobre `develop`.** No lo toqué (es DRAFT y la regla de la casa es que un DRAFT no
  se fusiona), pero su base era `develop` anterior a este merge: cuando se retome, hay que rebasarlo y
  resolver el conflicto de `AccionesController` con la lista blanca de vistas.
- **Aviso para los consumidores:** la 0.2.0 rompe a quien use Laravel 12, PHP 8.3 o
  `hefesto/laravel-shared` 0.1. Con `hefesto/laravel-shared` hay una fricción real: el `composer.json`
  del panel pide `^0.2` y el `shared` ya tiene el tag `v0.3.0` publicado **solo en `origin/develop` del
  checkout local**, no en `Hefesto-spa/hefesto-laravel-shared` ni en el fork personal (los dos remotos
  tienen `v0.1.0` y `v0.2.0`). Verifiqué que `composer require hefesto/laravel-shared:0.3.0` **no
  resuelve** con el repositorio `vcs` que declara el panel. Con la 0.2.0 el panel instala y la suite
  pasa (102 tests verdes con shared 0.2.0), así que **no es un bloqueante**, pero publicar
  `hefesto/laravel-shared` v0.3.0 en los remotos y subir el piso del panel a `^0.3` es el siguiente
  paso natural. Lo dejo anotado en vez de tocar el `shared`, que no estaba en el encargo.
