# Cierre de Hefesto-spa/portafolio-backend (5-6 dic-2026)

Repo: `Hefesto-spa/portafolio-backend` (checkout `~/Dev/personal/portafolio-backend`)
Rama de trabajo: `feature/proyectos-y-entradas` (29 commits de la fase 1 + 1 de este cierre)
Estado final: **publicado, mergeado a `develop` y a `main`**.

## Estado inicial

- La rama `feature/proyectos-y-entradas` ya estaba publicada (los 24 commits pendientes
  los empujó el agente anterior) con el **PR #17 abierto a `develop`**.
- El PR estaba en `UNSTABLE`: la CI tenía 8 checks en verde y **`Playwright E2E` en
  rojo** con `Error: Timed out waiting 60000ms from config.webServer.`
- El hallazgo de la revisión 3 (`trim()` convertía un repositorio de solo espacios en
  «sin repositorio») **ya estaba corregido y commiteado** (`18b1e81`); el «fix mínimo
  en el modelo» que el agente anterior estaba applying ya estaba en la rama y en el
  remoto. El rojo que quedaba era otro.
- `main` y `develop` apuntaban al mismo commit (`6ea8958c`).
- Sin commits sin publicar al llegar; `docs/superpowers/` quedó sin trackear (los planes
  no se versionan).

## El rojo que quedaba: el job `e2e` sin servidor

`Playwright E2E` moría en la **sonda de disponibilidad**, antes de correr una sola
prueba. No era un defecto de las pruebas:

1. La rama introduce el perímetro «el proyecto nace cerrado»: la portada pública se apaga
   con `SITIO_PUBLICO`, y `.env.example` lo trae en `false`.
2. En CI el `.env` es una copia de `.env.example` (paso «Preparar entorno Laravel»), así
   que `config('sitio.publico')` era `false` y `/` respondía **404** (middleware
   `SitioPublicoEncendido`).
3. La sonda de Playwright (`e2e/playwright.config.ts`, `webServer.url`) mira la raíz, y
   desde Playwright 1.23 el servidor sólo cuenta como listo con **2xx, 3xx, 400, 401,
   402 o 403**: un 404 no cuenta. El job consumía los 60 s de espera y moría.
4. El job `tests` sí encendía la portada (`SITIO_PUBLICO: true`, añadido en la misma
   rama); el job `e2e` se quedó atrás y lo pagaba el CI entero.

Comprobado con el servidor HTTP de verdad, no sólo leyendo el YAML:

| Condición | `GET /` | `GET /robots.txt` |
| --- | --- | --- |
| `SITIO_PUBLICO=false` (como salía de `.env.example`) | **404** | **404** |
| `SITIO_PUBLICO=true` | **200** | — |

## Qué hice

### 1. Fix del CI con TDD (commit `cab00f2`)

- **Rojo**: `tests/Feature/CiSitioPublicoParaElSondeoDePlaywrightTest.php` (nuevo).
  Fallaba sólo el caso `e2e`: *««e2e» no enciende la portada pública… Failed asserting that
  null is true»*.
- **Verde**: una línea en `.github/workflows/ci.yml`, `SITIO_PUBLICO: true` en el `env`
  del job `e2e`, con el porqué en el comentario.
- El test sigue el patrón que el propio repo ya usa para auditar el workflow
  (`tests/Feature/CiTokenDeComposerSoloMismoRepoTest.php`: leer `ci.yml` con
  `Symfony\Component\Yaml\Yaml` y afirmar sobre el job).

### 2. Verificación local (en el contenedor del proyecto)

| Verificación | Resultado |
| --- | --- |
| `pest` (suite completa, base propia `sistema_def_cierre5dic_test`) | **1001 passing**, 3946 aserciones, 26 skipped, 1 risky |
| `phpstan analyse` (nivel 8, sin baseline) | **0 errores** |
| `pint --test` | **379 archivos, sin diferencias** |
| CI del PR #17 | **los 9 checks en verde**, incluido `Playwright E2E` |
| CI del PR #18 | **los 9 checks en verde**, incluido `Playwright E2E` |
| CI de `main` (push) | **4/4 jobs en verde**: Pint + Pest, Playwright E2E, Trivy, gitleaks |
| Supply chain (`main`) | **success** |

### 3. Publicación

- Push `086bd9d..cab00f2` a `feature/proyectos-y-entradas` (pre-push `strix-guard`: sin
  secretos en el rango).
- Cuerpo del PR #17 actualizado con la causa del rojo y la evidencia.
- **PR #17 → `develop`: mergeado** con `--merge` → `3740b2d`
  (`Merge pull request #17 from Hefesto-spa/feature/proyectos-y-entradas`), 02:57:25Z.
- **PR #18 `develop` → `main`: creado** con el cuerpo del release (qué entra, cómo se
  verificó, migraciones pendientes, fuera de alcance y la lista de 31 commits), CI verde
  y **mergeado** con `--merge` y `AUTORIZAR_MAIN=1` → `6053698`
  (`Merge pull request #18 from Hefesto-spa/develop`).
- `cab00f2` y `3740b2d` verificados como ancestros de `main` (`git merge-base
  --is-ancestor`).
- El repo **no usa tags** (no hay ninguno): no se etiquetó.

## Producción

**El repo no despliega.** El workflow `desplegar.yml` lleva la condición de la
plantilla, `github.repository == 'buguenocesar92/portafolio-backend'`, y este repo vive
en `Hefesto-spa/`: la condición es siempre falsa. Confirmado en la corrida del push a
`main`: el workflow «Despliegue» se ejecutó y su job quedó **`completed/skipped`**.

No lo corregí a propósito: sin isla provisionada, sin runner `isla-portafoliobackend`
registrado y sin la variable de repositorio `DESPLIEGUE_ISLA=true`, **cambiar la cadena
dejaría el job EN COLA para siempre** y bloquearía los siguientes (lo advierte el propio
comentario del workflow). Encenderlo es una decisión de despliegue, no de este cierre.

Qué falta para que despliegue (todo manual, desde el equipo de administración, por
WireGuard):

1. Corregir la cadena `<cuenta>/<slug>` en `desplegar.yml` **y** `migrar.yml` a
   `Hefesto-spa/portafolio-backend`.
2. `./scaffold provision <slug> --uid=<libre> --dominio=<dominio>` e imprimir la entrada
   de `islas_lista` en `group_vars/<servidor>/vars.yml` de infra-contabo, con
   `islas_activo: true`.
3. Secretos en sops (`DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`, `APP_KEY`,
   `COMPOSER_GH_TOKEN`) y `make apply TAGS=firewall,islas` + `make confirmar`.
4. Deploy key de sólo lectura de la isla, token de registro del runner y
   `make verificar ROL=islas`.
5. Variable de repositorio `DESPLIEGUE_ISLA=true` y environment `produccion` con regla
   de ramas «sólo main».
6. Primer despliegue a mano (Actions → «Despliegue» → *Run workflow*), porque con la
   base vacía el job se detiene a propósito.

## Qué quedó a medias

- **El despliegue**, por lo anterior: este release está en `main` y **no está sirviéndose
  en ningún sitio**. El repo no tenía isla antes de este cierre y sigue sin tenerla.
- **Migraciones pendientes** en el release: `create_proyectos_table`,
  `create_entradas_table` y `add_app_authentication_to_users_table`. Cuando exista la
  isla, hay que revisarlas y aplicarlas con el workflow «Migrar»; el flujo de despliegue
  las imprime y se detiene a propósito.
- `administrator` recibe los permisos nuevos por `RolesSeeder`; en una isla desplegada
  hay que correr `db:seed --class=RolesSeeder --force` porque el entrypoint sólo genera
  los permisos de Shield.
- Quedan 15 PR abiertos en el repo sin mergear (2 de Dependabot con标签 `develop`, 13
  más): los de contenido, TOTP y Filament 5.12.2 ya entraron en `main` **vía el PR #17**
  (sus ramas se integraron); los PR #11, #12, #13, #14 y #16 siguen abiertos y ahora
  están detrás de lo ya mergeado.

## Dependencia con `Hefesto-spa/portafolio` (PR #6)

No se tocó ese repo. Al momento de este cierre, su **PR #6 sigue abierto y sin
mergear** (`base: main`), lo deja la otra agente.

La dependencia es de contrato, no de código, y **no bloquea a ninguno de los dos lados**:

- El exportador de instantánea firmada (Ed25519) es el contrato entre el backend y el
  sitio. Este release **no altera ese contrato**: exporta `casos` como antes y deja
  `proyectos` y `entradas` explícitamente fuera de alcance («el sitio todavía no muestra
  estos dos bloques»).
- El backend no necesita ningún cambio del frontend para funcionar.
- Si el sitio consume la instantánea, sigue leyendo el mismo formato; los dos bloques
  nuevos se suman más adelante, con su propio plan.

## Estado del checkout al terminar

- Rama `develop` en `3740b2d`, sincronizada con `hefesto/develop`, **sin cambios sin
  commitear y sin stashes**. La rama `feature/proyectos-y-entradas` no se borró (queda
  publicada y mergeada).
- `docs/superpowers/` sigue sin trackear: son planes, y los planes no se versionan.
- Base de pruebas `sistema_def_cierre5dic_test` creada en el postgres del stack para
  aislar la suite; la base de desarrollo `sistema_test` no se tocó.

---

## Barrido de PRs huérfanos, 6-dic-2026: CVE-2026-142610 (PR #14)

Repo: Hefesto-spa/portafolio-backend
Estado inicial: `develop` en `laravel/framework` **v13.44.1**, sin el parche. #14 abierto desde el 4-dic, `CONFLICTING`, CI en rojo. Además: #5 y #9 (Dependabot), #16 «CI fuera del Xeon» (en conflicto, CI en rojo) y #1 (borrador).
Qué hice: rehíce el #14 sobre el `develop` actual con el mismo comando del carril (`composer require laravel/framework:^13.45 -W --no-scripts`), con Composer **2.11.3**. El 2.8.9 del sistema borraba los `published-time` y bajaba `plugin-api-version` a 2.6.0, así que lo descarté. Rama `bugfix/deps-laravel-13-45` (el gate no acepta `chore/*`), PR #19; cerré el #14 como superado (rama conservada). Release #20 con lo que había en `develop` (#19 y los Dependabot #2, #3, #4, #6, #7, #8, #10).
PR: #19 https://github.com/Hefesto-spa/portafolio-backend/pull/19   Merge develop: `ea8cf546fcc7989cddd63b5ce7b6759d1ef88fc2`   Release main: #20 → `84519e2285d13ce3d546cee5d39644317ee3637d`
CI: local `composer audit` sin avisos, `pint --test` y `phpstan` OK (Pest necesita Postgres: lo corrió la CI). #19 sobre `34b9760`: todo success (Pint + Pest, Playwright E2E, Trivy, gitleaks, SBOM). #20: success. Push a `main` `84519e22`: CI 47671457330 success, Supply chain success y Motor declarativo success.
Producción: `Despliegue` (47671457230) quedó **skipped**, igual que antes (el job no tiene isla ni `DESPLIEGUE_ISLA`; ver arriba). No hay contenedor que verificar.
Qué quedó a medias: #16 «CI fuera del Xeon» (en conflicto, rojo), #5 frankenphp 1.14.0 (CI en rojo), #9 marked 18.4.0 (en conflicto) y #1 (borrador): sin tocar por tiempo. Sin tags (el repo no usa).

---

## Verificación del carril de publicación, 6-dic-2026 (tarde)

Repo: Hefesto-spa/portafolio-backend (worktree `/home/cesar/Dev/ai-worktrees/cierre-portafolio-backend`, rama `bugfix/deps-laravel-13-45`)
Estado inicial: 1 commit local, `34b9760` «chore(deps): laravel/framework ^13.45 por CVE-2026-142610».
Qué hice: nada que publicar. Al hacer el fetch, `34b9760` ya era ancestro de `develop` (`ea8cf54`, PR #19) y de `main` (`84519e2`, PR #20), como recoge la sección anterior. Comprobado con `git merge-base --is-ancestor 34b9760 origin/main`. Corridas del push a `main` `84519e2`: CI 47671457330 success, Supply chain success, Motor declarativo success, Despliegue 47671457230 skipped (sin isla).
Qué quedó a medias: lo mismo que en la sección anterior (despliegue sin isla; #16, #5, #9 y #1 abiertos).

---

## Cierre de PRs en borrador, 6-dic-2026 (tarde)

- **#1 → (a)** «test(seguridad): contraseñas de fixture generadas». La CI estaba roja porque la rama estaba desactualizada: composer daba 404 al bajar `hefesto/laravel-*` y fallaba la política de workflows, y `develop` ya lo tenía resuelto. Lo marqué listo, actualicé la rama con `develop` (merge, sin force) y quedó con la CI en verde: Pint + Pest, Playwright E2E, política de workflows, gitleaks, Trivy y SBOM. Mergeado a `develop`.
- Release: #24 (`develop` → `main`), estado al final de este carril más abajo.
