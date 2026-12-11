# hefesto-scaffold — paquetes hefesto/laravel-* desde Hefesto-spa (6-dic-2026)

Repo: Hefesto-spa/hefesto-scaffold
Estado inicial: develop = 266e53f1 (tras #244). Había ya DOS carriles sobre el mismo defecto:
- PR #245 (`bugfix/paquetes-en-la-organizacion-org`, head ff2401ee), abierto por otra sesión, con la CI entera en verde y `CLEAN`.
- La rama local `bugfix/paquetes-en-la-organizacion` (f73fc5f0, sin publicar), que **mueve** los commits de `shared`
  (0446d4a5→3865d70f) y `ui` (d4c1566f→40cee633) en el lock.

## Qué hice
- No abrí un PR duplicado: #245 ya resuelve todo el alcance y cumple «sin mover ninguna otra dependencia» (en el lock
  solo cambian el content-hash, `plugin-api-version` 2.6.0→2.11.0 y un `published-time`; los tres paquetes conservan
  versión y commit). La rama local no se publica porque mueve dos referencias.
- Revisé el contenido de #245: composer.json/lock, `tools/usar-paquete-compartido.php` (corrige la cuenta vieja en vez
  de duplicarla), `Preset.php` (vigila las dos cuentas), `tools/repos-locales.php`, `preset.json`, README,
  docs/PAQUETE-COMPARTIDO.md, README-despliegue.md y `Entidad::organizacionDeGitHub()` (sustituye a `CUENTA_GITHUB`, que ya no existe).
- **Entidad:** el enum `Generador\Manifiesto\Entidad` tiene un solo caso (`hefesto`). **No existe `entidad: muni`**
  en este scaffold ni el manifiesto declara la organización, así que no se inventa `muni-graneros`: queda
  `Hefesto-spa` por omisión y `--repo` lo sobreescribe. Sumar la entidad municipal = agregar su caso al enum (el `match`
  sin `default` obliga a declararle la cuenta).

## Evidencia
- TDD, `tests/Generador/PaquetesEnLaOrganizacionTest.php`: en develop 266e53f1 → **9 failed** (12 pruebas);
  en #245 (ff2401ee), junto con ProvisionTest, PresetsRealesTest, UsarPaqueteCompartidoPintaLaLandingTest,
  ReposLocalesAislaPluginsTest y ElLockDeLosPaquetesHefestoTraeDistTest → **0 fallos** (255 aserciones, solo avisos).
- Punta a punta: `php bin/scaffold new "Prueba Paquetes" … --shared=hefesto --no-up --no-git --no-assets` → exit 0;
  composer.json/lock del proyecto apuntan solo a `github.com/Hefesto-spa/hefesto-laravel-*`; `composer install`
  con **Composer 2.11.3** (+ token de lectura de buguenocesar92 en COMPOSER_AUTH) → exit 0, instala
  hefesto/laravel-candados v0.1.1, laravel-shared v0.1.0 y laravel-ui v0.1.0.
- CI de #245: los 18 checks en SUCCESS (2 SKIPPED: provenance y cosign), incluido «Proyecto generado con los tres
  flags, de punta a punta» (el job que fallaba con el 404 en la release #242).

## Qué quedó a medias
- **Merge de #245 a develop y release #242 a main: NO hechos.** Se denegó el permiso para el comando que mergeaba #245
  (iba junto con un `rm -rf` del temporal, que también se denegó aparte). No reintenté. Falta que César autorice
  `gh pr merge 245 --merge` y después, con la CI de #242 en verde, `AUTORIZAR_MAIN=1 gh pr merge 242 --merge`.
- Con #245 en develop, #242 debería desbloquearse (corrige el 404 y el pip-audit de filelock que lo frenaban).
- Queda sin borrar el temporal `/home/cesar/Dev/ai-worktrees/tmp-e2e-paquetes` (rm denegado).
- Fuera de alcance (anotado en #245): no se suben las versiones de los paquetes (`^0.1` no cruza a v0.2/v0.3; acceso
  v0.3.0 exige correr antes las migraciones de `activity_log` de spatie/laravel-activitylog); los sistemas ya generados
  con la cuenta vieja en su composer necesitan su propio arreglo; `hefesto/laravel-ui` v0.1.0 trae en su composer.json
  un repo vcs a buguenocesar92 (inocuo para la instalación; se corrige en el repo del paquete).
- La rama local `bugfix/paquetes-en-la-organizacion` (f73fc5f0) queda sin publicar y sin borrar.

Producción: el scaffold no despliega.

---

## Barrido de PRs huérfanos, 6-dic-2026: PR #141 «scaffold import y scaffold module»

Repo: Hefesto-spa/hefesto-scaffold
Estado inicial: #141 (`feature/scaffold-import` → `develop`) abierto desde el 27-nov, 98 commits adelante y 72 atrás, con la CI verde de una base vieja. Los carriles de hoy (#245, distribución) no lo tenían.
Qué hice: merge de `develop` en la rama (sin conflictos, `0e36111`; pre-commit con Pint y PHPStan OK, `vendor` instalado en el worktree). La CI cayó en 1 de 3.065 tests: `CiInstalaUvTest` («instala uv antes de Pest con el mismo pin y versión que data-py.yml»). `develop` había subido `setup-uv` a v10.4.0 y el paso nuevo de `ci.yml` seguía en v10.3.3; lo alineé en `ff4ecf6`. Quité del cuerpo del PR la línea de atribución a IA. Merge `--merge` → release #246.
PR: #141 https://github.com/Hefesto-spa/hefesto-scaffold/pull/141   Merge develop: `672190e611ac6d3129f34cd4de997cd8e85f91a1`   Release main: #246 → `ad09fbe5de5eb1244cb675b6263feb74f289769f`
CI: #141 sobre `ff4ecf6`: todo success (CI listo). #246: success. Push a `main` `ad09fbe5`: CI, Generador, Motor declarativo, Data PY, Contratos Node, Esquemas UI y Supply chain, todos success.
Producción: `Despliegue` (47671465088) **skipped**: el scaffold no despliega por push.
Qué quedó a medias:
- Sin tag: el repo no etiqueta releases de forma sistemática (solo `v0.1.0` y tags de seguridad).
- Varios commits viejos de la rama nombran modelos de IA en el mensaje («aprobado por Opus», «aprobado por Fable 5.2»). Son historia publicada desde noviembre y no se reescribe sin force-push.
- Sin tocar: #159 y #160 (apilados sobre `feature/md-preset` y `feature/md-astro-preset`, cuyas bases son borradores), #166 (apilado sobre `feature/rescate-contrato`), #209 (CI en rojo, sin investigar) y unos 35 borradores de carriles de plan.
- Worktree local `/home/cesar/Dev/ai-worktrees/cierre-scaffold-141` (rama local `cierre-prueba-141`, con `vendor/` de 371 MB): se puede retirar con `git worktree remove` cuando ya no haga falta.

---

## Rama local `bugfix/paquetes-en-la-organizacion` (6-dic-2026, tarde): superada, no se publica

Repo: Hefesto-spa/hefesto-scaffold (worktree `/home/cesar/Dev/ai-worktrees/paquetes-org`)
Estado inicial: 2 commits locales sin publicar, `c56afecc` «fix(paquetes): baja los paquetes hefesto/* de la organización Hefesto-spa» y `f73fc5f0` «fix(generador): el repositorio del proyecto sale de la entidad». La rama iba 104 commits por detrás de `develop`.
Qué encontré: ese mismo trabajo ya entró **reescrito en un solo commit** (`aa84928f`) por el PR #245 (`bugfix/paquetes-en-la-organizacion-org`, merge `0489e02c`), que está en `develop` y en `main` (vía #246 `ad09fbe5`; el #242 también está mergeado, `034d1d17`). Lo pendiente de la sección de arriba («Merge de #245 y release #242: NO hechos») **ya está hecho**.
Qué hice: **no la publiqué**. Comparada archivo por archivo con `develop`, la rama no aporta nada que falte y choca con `develop` (`git merge-tree` da conflictos). Lo que la diferencia de lo mergeado:
- `provision --entidad`: no aporta nada mientras el enum `Entidad` tenga solo `Hefesto`. `develop` resuelve lo mismo con `Entidad::Hefesto->organizacionDeGitHub()` y `--repo`.
- `tools/repos-locales.php` con cualquier cuenta (`[A-Za-z0-9_.-]+`) en lugar de `Hefesto-spa|buguenocesar92`: es una alternativa de diseño, no un arreglo.
- `presets/paquete-compartido/Preset.php` solo vigila `Hefesto-spa`: **retrocede** respecto de `develop`, que vigila las dos cuentas.
Publicarla habría significado resolver conflictos para meter un retroceso. La rama local **no se borró** (`f73fc5f0`). Si alguien quiere `--entidad`, conviene que lo pida cuando exista una segunda entidad.
Producción: el scaffold no despliega.
Fixture del hefesto-bundle: este repo no es `hefesto-registro`, así que no hay nada que re-fijar.

## Revisión 6-dic 14:05: worktree paquetes-org (carril de PR sin dueño)

`/home/cesar/Dev/ai-worktrees/paquetes-org`, rama local `bugfix/paquetes-en-la-organizacion` (`c56afecc`, `f73fc5f0`),
**NO se publicó porque está superada**: la misma corrección entró como PR #245
(`bugfix/paquetes-en-la-organizacion-org` → `develop`, merge `0489e02c`), que ya está en `main`
(`git merge-base --is-ancestor 0489e02c origin/main` → sí). En `main`, `composer.json` y `composer.lock` apuntan a
`Hefesto-spa/hefesto-laravel-{shared,ui,candados}`, y `Entidad::organizacionDeGitHub()` existe y la usan
`Proyecto`, `ComandoProvision` y `ProvisionadorCloudflareGit`. La rama local choca con `develop` en 8 archivos
(es otra implementación de lo mismo): publicarla sería un duplicado. La rama local queda intacta, sin borrar.
