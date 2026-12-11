# seg-release-1dic-r2 — Revisión final del release sobre develop (PR #407 → main)

Worktree `/home/cesar/ai-worktrees/seg-release-r2`, rama local `revision/release-1dic-r2`. Nunca se empuja. Base de revisión: 5b9a819a, la develop anterior a la integración. Evidencia final: PR #407 (develop → main). **No hay código nuevo en este slug; las verificaciones las corre el arquitecto.**

## Diagnóstico

El #409 se fusionó a develop (squash 6c926b8b) antes de que corriera la revisión final de `seg-release-1dic`. La cabeza que se fusionó (17ff7ad8) traía 4 commits empujados por una sesión interactiva de Codex local, sin revisión de arquitecto:

| commit | qué cambia |
|---|---|
| **58f7572c** | `composer.json`/`composer.lock`: URLs `vcs` de `laravel-muni-{mfa,shared,ui,candados}` → `Graneros-Municipalidad`. |
| **30fa80fc** | `ci.yml`: Pest en serie para evitar el cuelgue de MariaDB. |
| **8469cf45** | `tools/e2e-android/avd.conf`: nueva `AVD_REVISION`. |
| **17ff7ad8** | Override `tar` 8 en `package.json`/`package-lock.json`; vacía `tools/ci/npm-audit-excepciones.json`. |

**Revisión de Codex de esos 4 commits** (`/home/cesar/ai-worktrees/_logs/codex-revision-409-post.log`, ya superada): **CAMBIOS**.
- **Alto, confirmado en CI.** Pest solo corre en serie con `vars.RUNNER_CI_LIVIANO == 'github'` (`ci.yml:~410`), pero el job cae en `ubuntu-latest` por más caminos (`ci.yml:251`), y esa variable **no existe** en el repo. En el #411 (run 47157432388), Pest corrió con `--parallel` en 2 vCPU y el tope de 55 min lo canceló sin resultado.
  - Corrección: carril `seg-pest-serie`, PR #412, con crítica, revisión de Codex y confirmación de Claude. La serie depende ahora de `runner.environment == 'github-hosted'` y de `nproc` ≤ 2.
- **Aprobados por Codex:** el override de `tar` 8 (Capacitor CLI usa solo `tar.extract({file,cwd})`, que tar 8 conserva; el APK usa Node 24; la imagen hace `npm ci --omit=dev`) y el borrado de las 13 excepciones.
- **Medio, operativo:** el AVD horneado del Xeon queda frío hasta rehacer la imagen (`ci.yml:1282-1295`). Hoy el CI corre en GitHub, así que no aplica.
- **Medio, seguridad:** `COMPOSER_GH_TOKEN` necesita lectura sobre la organización. Brain lo verificó: en el run 47007157218 (sin caché) se instalaron los 4 paquetes desde `Graneros-Municipalidad`, e `imagen.yml:142` usa el mismo secreto (`secrets.COMPOSER_GH_TOKEN`). **Confirmado por César (vía Brain, 2026-12-03):** el secreto es fine-grained, owner `Graneros-Municipalidad`, solo `Contents: read`, limitado a 9 repos de paquetes (laravel-muni-mfa, acceso, onboarding, candados, ui, shared, laravel-panel-base, centinela, rag), sin escritura ni otros permisos. Brain borró el `COMPOSER_GH_TOKEN` de repo (alcance desconocido); seguridad usa ahora el secreto de organización (el mismo con el que el CI de inventario baja los paquetes privados). La primera corrida de seguridad con ese secreto es la del #412/#411/#407: si `composer install` falla en el CI o en `construir`, se avisa a Brain de inmediato.

**Además entran en develop:**
- #406 (8d0367a7, `SnapshotDeLivewireBienFormado`);
- #411 (`seg-android-runner`, el emulador en `vars.RUNNER_ANDROID`);
- #412 (`seg-pest-serie` + `seg-pest-shards-r2`, squash `6d721b5d`): Pest en 4 fragmentos (`--shard`), cada uno en serie con su propia MariaDB. En CI, el job más largo tardó 26 min (run `47216756379`).
- #411 (`seg-android-runner` + `seg-android-runner-r3`, squash `b2cbe0b1`):
  - la instantánea del AVD (`avd.yml`) corre en la misma clase de runner que el emulador;
  - la clase de runner entra en la clave del caché;
  - la etiqueta larger está vetada fuera de esos dos jobs.
  - El emulador pasó en `ubuntu-4-cores` (run `47231733880`).
- Los checks obligatorios de Pest pasan a ser los 4 `Pint + Pest (k/4)` (`seg-release-r2-checks-obligatorios.txt`).
- La revisión de Codex (`revision-codex-release.sh` y `aceptar-revision-codex.sh`) suma a sus rutas `avd.yml`, `PestEnFragmentosTest.php`, `PuertaDelEmuladorAndroidCiTest.php` y `ReleaseSinRepetirLaSuiteTest.php`.

**Preexistente, fuera de este release.** `composer.json:102-106` trae `"policy": {"advisories": {"block": false}}` desde 4091ed7d / bf7aa47d. El control lo hace `composer audit` en el CI.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es integración y verificación; no se escribe código.

## Datos de cliente: no

Solo workflows de CI, tests y manifiestos de dependencias; sin datos personales ni de producción.

## Docker permitido

Solo para la base y Redis de prueba de los tests puntuales, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Prerrequisitos (antes de la primera verificación)

1. #411 y #412 están fusionados en develop, con verde estricto (`pr-verde-estricto.sh`).
2. **Paso 0:** `git -C /home/cesar/ai-worktrees/seg-release-r2 fetch origin && git -C /home/cesar/ai-worktrees/seg-release-r2 merge --no-edit origin/develop`.
   - Se repite antes de la verificación final.
   - El `vendor/` se reutiliza solo si `cmp` dice que `composer.lock` es idéntico al de `seg-android-runner`; si no, `~/bin/carga-segura seg-rel-composer -- composer install --no-interaction`.
3. **Revisión nueva de Codex**, que reemplaza la del log superado. Se hace después del Paso 0 y de la guarda 4:
   `bash /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/revision-codex-release.sh /home/cesar/ai-worktrees/seg-release-r2`
   - Escribe un log **nuevo**: `/home/cesar/ai-worktrees/_logs/codex-revision-release-r2.log`.
   - El diff revisado es `5b9a819a..origin/develop`, limitado a las rutas de los 4 commits, #411 y #412.
   - Anexa `RC=` (el código de salida real de `timeout codex exec`), `PATCH_SHA256=` y `SHA_REVISADO=`.
4. **Guarda de árbol limpio**, antes de cada tanda de verificaciones: `git -C /home/cesar/ai-worktrees/seg-release-r2 diff --quiet && git -C /home/cesar/ai-worktrees/seg-release-r2 diff --cached --quiet && test -z "$(git -C /home/cesar/ai-worktrees/seg-release-r2 ls-files --others --exclude-standard)"`.
   - Los archivos del propio slug en `.superpowers/` están commiteados, así que no cuentan como «otros».
   - Si falla, no se verifica.
5. **Lo de #411 y #412 está en el árbol** (sin esto las Tareas 2 y el diff de rutas fallan, que es lo correcto):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 2 'test -f tests/Feature/PestEnSerieSegunElRunnerTest.php && grep -q "runner.environment == .github-hosted." .github/workflows/ci.yml && test "$(grep -c "vars.RUNNER_ANDROID" .github/workflows/ci.yml)" -ge 1 && grep -q "RUNNER_ANDROID" tests/Feature/RunnersPropiosDelCiTest.php'`
6. **Imagen local de los tests:** `docker image inspect seguridad-graneros-app --format '{{.Id}}'` sale 0 (hoy existe, creada 2026-11-01; el sandbox de Codex no ve Docker, por eso su crítica la dio por ausente). Si no existe, se para y se avisa: construirla es carga pesada y no entra en este slug.
8. **`vendor/` corresponde al lock:** `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 1 'test "$(composer install --dry-run --no-interaction --no-progress 2>&1 | grep -c "Nothing to install, update or remove")" -eq 1'`. Si sale distinto de 0, se corre `composer install` por `carga-segura` y se repite. La guarda de árbol limpio no mira `vendor/` ni `.env`, que están ignorados; este paso cubre `vendor/`, y `.env` no lo lee el arquitecto.
7. **`vendor/` concreto:** `cmp composer.lock /home/cesar/ai-worktrees/seg-android-runner/composer.lock` sale 0 → se reutiliza; si no, `~/bin/carga-segura seg-rel-composer -- composer install --no-interaction` antes de la Tarea 1.

## Tarea 1 — CI: tarjeta de acceso y mitigaciones de setup-php

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 1 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-release-r2 tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php tests/Feature/TarjetaDeAccesoNoSaltaAlCargarTest.php tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'`

Los tests de JS de la denuncia, la sala y el rastro (`Formulario.errores.test.tsx`, `medicion-del-rastro.vitest.ts`) los corre `npm run test:js` en el job `tests` del #407 (`ci.yml:486`). No se corren en local.

## Tarea 2 — CI en GitHub: jobs livianos, Redis, tope y serie de Pest, emulador

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 2 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-release-r2 tests/Feature/EscenariosDeTerrenoEnElCiTest.php tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/PestEnFragmentosTest.php tests/Feature/PuertaDelEmuladorAndroidCiTest.php'`

## Tarea 3 — Imagen en minúsculas y ghcr de la organización

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 3 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-release-r2 tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/LimpiezaGhcrTest.php tests/Feature/DespliegueTrasElCiTest.php'`

`8469cf45` (`avd.conf`) no tiene test local: lo verifica el job `e2e-android` del #407, incluido en `pr-verde-estricto.sh`.

## Tarea 4 — Los 4 commits sin revisar se sostienen

Cada criterio tiene su comando (todos con cwd = worktree):

- **(a) Revisión de Codex nueva** (Prerrequisito 3): `RC=0`, último veredicto APROBADO, `SHA_REVISADO` igual a `origin/develop` y `PATCH_SHA256` igual al diff recalculado:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'bash /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/aceptar-revision-codex.sh /home/cesar/ai-worktrees/seg-release-r2'`
- **(b) Sin excepciones de tar:**
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'node -e "const e=require(\"./tools/ci/npm-audit-excepciones.json\");process.exit(e.some(x=>/tar/i.test(x.paquete??\"\"))?1:0)"'`
- **(b) Todas las copias de tar ≥ 8.0.5, incluidas las anidadas:**
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'node -e "const p=require(\"./package-lock.json\").packages;const t=Object.entries(p).filter(([k])=>/(^|\/)node_modules\/tar$/.test(k));if(!t.length)process.exit(1);for(const[,v]of t){const[a,b,c]=v.version.split(\".\").map(Number);if(!(a>8||(a===8&&(b>0||c>=5))))process.exit(1)}"'`
- **(b) La auditoría npm pasa:**
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'npm audit --json > /home/cesar/ai-worktrees/_planes/tmp-seg-rel-r2-audit.json; node tools/ci/auditar-npm.mjs --informe /home/cesar/ai-worktrees/_planes/tmp-seg-rel-r2-audit.json'`
- **(c) El test de la herramienta de auditoría pasa:**
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'node --test tests/js/auditar-npm.test.js'`
- **(d) `composer.json` válido:**
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'composer validate --no-check-publish --no-check-all'`
- **(d) Los 4 repos y las 8 URLs del lock (source y dist) apuntan a la organización**, con un script versionado junto al plan:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 4 'php8.4 /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/composer-organizacion.php'`
  - El nombre de paquete `muni-graneros/laravel-muni-*` es el namespace de Composer y no cambia.
  - Nota de riesgo bajo: el `source` de `laravel-muni-mfa` en el lock es SSH (`git@github.com:Graneros-Municipalidad/…`). Composer instala por `dist` (zipball por HTTPS con el token), así que no afecta al CI ni a la imagen salvo `--prefer-source`.

## Verificación final

El arquitecto espera el CI del #407 fuera de `verificar.sh` (`GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 407 -R Graneros-Municipalidad/seguridad-graneros --watch`) y repite el Paso 0. Con `origin/develop` igual a la cabeza del #407, registra:

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 final 'bash /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/pr-verde-estricto.sh 407 /home/cesar/ai-worktrees/seg-release-r2 origin/develop /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/seg-release-r2-checks-obligatorios.txt'`
  - Sale 0 solo si se cumplen tres condiciones:
    - todos los checks están en `pass` o `skipping` (`skipping` solo vale para los no obligatorios);
    - `headRefOid` es igual a `origin/develop`;
    - **cada check obligatorio** de `seg-release-r2-checks-obligatorios.txt` tiene al menos un `pass`: los 4 `Pint + Pest (k/4)`, E2E del APK en emulador Android, Redis, Escenarios de terreno, Playwright 1/2 y 2/2, gitleaks, Vision y Transcriptor.
    - Un obligatorio en `skipping` **no** cuenta, aunque lo haya saltado `ya-probado`: la compuerta sale 1 y se avisa a Brain. En el #407 (`develop`→`main`), `ya-probado` solo salta si otra corrida ya probó ese mismo árbol en verde.
    - Trivy no es obligatorio: es informativo (`continue-on-error`).
  - Lo probé contra el #407 actual: sale 1 («fail E2E del APK…»).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 final 'bash /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/rutas-dentro-de-lo-esperado.sh /home/cesar/ai-worktrees/seg-release-r2 5b9a819a origin/develop /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/rutas-esperadas.txt'`
  - Lista todas las rutas del release y sale 1 si alguna queda fuera de la lista esperada.
  - La lista y el script se versionan junto a este plan, en la carpeta del slug; su contenido queda fijado por el commit del plan.
  - No excluyen `.superpowers/`: los planes de los carriles también están en la lista.
  - La lista se compone de: los carriles r1/r2/r2b/APK/npm/ghcr/ci-github/pest-github/npm-tar, los 4 commits, #406, #411 (con r2 y r3) y #412 (con shards y shards-r2).
- **actionlint de todos los workflows**, ignorando solo los avisos que ya existían en la base `5b9a819a` (comprobado con `_planes/actionlint-base.sh`): la etiqueta self-hosted `municipal` (imagen.yml y sincronizar-apk-vps.yml), SC2016/SC2221/SC2222 del script de despliegue de imagen.yml, y SC2012 de ci.yml.
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 final 'actionlint -ignore SC2012 -ignore SC2016 -ignore SC2221 -ignore SC2222 -ignore "label \"municipal\" is unknown" .github/workflows/*.yml'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic-r2 final 'universal-pattern-detector --with-semgrep --base 5b9a819a .'`

**Aceptación del release:**
- Guarda de árbol limpio en 0 antes de cada tanda.
- Tareas 1–4 en verde.
- Revisión de Codex nueva: APROBADO, sobre el SHA de develop.
- #407 en verde estricto.
- Rutas dentro de lo esperado.
- Escáneres: `red-team-fuzzer .` sale 1 si hay un hallazgo ALTO, y `universal-pattern-detector` sale distinto de 0 si hay un ALTO (regla global). El criterio es el código de salida 0 de cada uno, registrado por `verificar.sh`.
- Trivy en CI es informativo (`continue-on-error`, preexistente): queda fuera de este criterio y no se presenta como prueba de ausencia de CVE.

**Puerta posterior al merge a main.** El riesgo de la imagen queda fuera del CI del #407, porque `imagen.yml` («Imagen y despliegue») solo corre con `workflow_run` en main. Lo hace el arquitecto, fuera de este slug, y no declara el despliegue como bueno sin:
`bash /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/puerta-post-merge.sh <sha-del-merge>`
Sale 0 solo si se cumplen las 5 condiciones. Busca el run en los últimos 50 de `imagen.yml` en main, y los comandos remotos son de solo lectura, por SSH como root, la única cuenta con llave al VPS:
1. Un run de `imagen.yml` en main tiene los jobs `construir` y `desplegar` en `success`.
2. Su log dice `✅ Desplegado: ghcr.io/graneros-municipalidad/seguridad-graneros:<sha>`. `desplegar` no imprime esa línea si `URL_SALUD` no responde o si un contenedor no llega a `healthy`: `imagen.yml:1118-1171`.
3. El registro confirma el push del tag `<sha>` (línea `<sha>: digest: sha256:…` en el log del job de construcción).
4. `http://127.0.0.1:8050/up` responde 2xx (hoy 204) desde el VPS (por SSH a Tailscale, solo lectura).
5. En el VPS (docker rootless de `app-seguridad`, solo lectura), los contenedores `frankenphp`, `worker`, `worker-lento` y `reverb` corren `ghcr.io/<owner>/seguridad-graneros:<sha>`, los 4 corren el mismo ID de imagen, y ese ID (el de `frankenphp`) tiene el digest de registro del push del punto 3. Distingue un servicio sano pero antiguo.

Lo probé contra la producción actual: `IMAGEN_OWNER=muni-graneros … 9b6c2102…` sale 0 («PUERTA POST-MERGE: OK»); con un SHA inexistente sale 1; con `b0839715…` (desplegado antes, build y deploy en success, imagen aún presente en el VPS) sale 1 por el punto 5 (contenedores y digest). El paso 3 usa la línea `<sha>: digest: sha256:…` del push en el log de `construir`, porque el token de muni no tiene `read:packages` y la API de ghcr da 403.

Composer en la imagen: `composer install --no-dev` (`Dockerfile:147-151`) instala **3** paquetes municipales (mfa, shared, ui). `laravel-muni-candados` es `require-dev` (`composer.json:53`) y solo se instala en el CI. Que el build de `construir` termine en `success` es la evidencia de que el token alcanza para esos 3.

Recién con la puerta en 0 se pone el tag de versión. Si algo falla:
- Si falla `construir`, no hay despliegue y producción sigue en la imagen anterior; la corrección va por develop.
- Si falla `desplegar`, el job revierte a la imagen previa (`DespliegueVuelveAtrasTest`). Se avisa a Brain con el log.

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Sin suite completa, Playwright, PHPStan completo ni builds en local.
- Sin `--no-verify`.

## Fuera de alcance

- Código nuevo.
- `policy.advisories.block` de `composer.json` (preexistente).
- **Riesgo residual del release (no se presenta como cubierto):** la cadena de suministro de desarrollo no queda auditada. `composer audit --no-dev` (`ci.yml:381-382`) no bloquea por avisos de dependencias de desarrollo, aunque el CI las instala y ejecuta (`laravel-muni-candados`, Pest, etc.). No llegan a la imagen (`composer install --no-dev`, `Dockerfile:147-151`). Queda como carril posterior; no lo introduce este release.
- El AVD horneado del Xeon (frío hasta rehacer la imagen; hoy el CI corre en GitHub).
- Dependabot en `runs-on`.
- El merge a main y el despliegue (los hace el arquitecto después de este slug, avisando antes a Brain).

## Crítica registrada (Codex, Gemini sin cuota)

Excepción de Brain: crítica de Codex registrada + `ARQ_CRITICA_PLAN=0`; re-crítica de Gemini cuando vuelva su cuota.
Log: `/home/cesar/ai-worktrees/_logs/codex-critica-release-r2-c9eb.log`. Veredicto literal: `CRITICA: OBJECIONES`.
1. #411/#412 aún no están en develop → es el estado esperado antes del Paso 0; añadido el prerrequisito 5, que falla mientras falten.
2. Rutas: solo comprobaba «sobran» → el script compara ahora en las dos direcciones (sobran y faltan).
3. `RUNNER_ANDROID` sin aceptación → el prerrequisito 5 exige `vars.RUNNER_ANDROID` en `ci.yml` y en `RunnersPropiosDelCiTest.php`.
4. Imagen Docker de tests y `vendor` → prerrequisitos 6 y 7 con comandos concretos (la imagen existe; el sandbox de Codex no ve Docker).
5. Token Composer → confirmado por César vía Brain (fine-grained, solo lectura, 9 repos de paquetes, secreto de organización); anotado en el diagnóstico.
6. La puerta no probaba la imagen en ejecución → punto 5 nuevo (contenedores y digest por ID); probado en positivo y en negativo.
7. `composer audit --no-dev` → declarado como riesgo aceptado preexistente en «Fuera de alcance».

## Segunda crítica (Codex, tras el Paso 0)

Log: `/home/cesar/ai-worktrees/_logs/codex-critica-release-r2-3500.log`. Veredicto literal: `CRITICA: OBJECIONES`.
1. `skipping` y Trivy → un obligatorio exige `pass` (el `skipping` no cuenta) y Trivy sale de la lista.
2. La revisión de Codex no cubría todo el diff → ahora revisa el diff completo, salvo planes y `package-lock.json` (unas 3500 líneas).
3. #406 sin su regresión principal → `SnapshotDeLivewireMalformadoTest.php` entra en la Tarea 1.
4. `vendor/` sin comprobar contra el lock → prerrequisito 8 (`composer install --dry-run` debe decir «Nothing to install…»).
5. La puerta miraba 10 runs y el digest de un solo contenedor → 50 runs, los 4 contenedores con el mismo ID de imagen; SSH root declarado como única cuenta y solo lectura.
6. Composer dev → declarado como riesgo residual, no como cubierto.
7. Sin actionlint → actionlint de todos los workflows, ignorando solo los avisos que ya existían en la base.

PLAN_LISTO
