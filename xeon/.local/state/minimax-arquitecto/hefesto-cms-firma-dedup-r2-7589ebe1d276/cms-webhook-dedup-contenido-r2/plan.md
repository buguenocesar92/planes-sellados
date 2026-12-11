# Plan cms-webhook-dedup-contenido-r2 — integrar sobre develop la firma v2 y el dedup por contenido del webhook CMS

Entidad: **Hefesto** (`Hefesto-spa/hefesto-scaffold`). Worktree NUEVO: `/home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2`,
rama `feature/cms-webhook-firma-dedup-r2`, creada el 2026-12-10 desde `origin/develop` = `8b0321ca`. La base sellada es
ese commit: `revisar` verá exactamente el diff de la firma v2 + dedup sobre el develop de hoy.

## Datos de cliente: no

Solo vectores sintéticos y fixtures de test.

## Diagnóstico (medido el 2026-12-10)

- La rama vieja `feature/cms-webhook-dedup-contenido` (worktree `/home/cesar/ai-worktrees/hefesto-cms-webhook-dedup-contenido`)
  está **643 commits detrás** de `origin/develop` (`git rev-list --left-right --count origin/develop...HEAD` → `643 18`).
  De sus 18 commits, 11 son solo planes en `.superpowers/` (hoy ignorado por `.gitignore:54`, no deben viajar) y 7 son
  código:
  - `9ee97709` vectores v2 (`core-rs/vectores/README.md`, `core-rs/vectores/v1/{firma_cms_webhook.json,generar.py,test_generar.py}`, `packages/hefesto-php/tests/Vectores.php`);
  - `b9feb604` firma v2 + ventana v1 (`app/Services/HeadlessApi/CmsWebhookSignature.php`, `app/Services/HeadlessApi/CloudflareGitRebuilder.php`, `config/headless.php`, `.env.example`, `tests/Generador/Contrato/FirmaVectoresTest.php`, `tests/Feature/HeadlessRebuildWebhookTest.php`);
  - `d62c4221` gateway Go (`gateway-go/internal/server/server_test.go`);
  - `121f09b2` docs/OpenAPI (`CHANGELOG.md`, `docs/HEADLESS-API-OPENAPI.md`, `schemas/openapi/headless-v1.json`, `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`, `docs/superpowers/arquitectura/nucleo-v6.md`);
  - `5f886584` tests del dedup (`tests/Feature/HeadlessRebuildWebhookTest.php`);
  - `8d0cafe4` dedup: hash del cuerpo en el outbox y 409 (`app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php`, `app/Models/HeadlessRebuildOutbox.php`, `app/Services/HeadlessApi/CloudflareGitRebuilder.php`, `database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php`);
  - `e0cf5426` contrato OpenAPI 401/403/404/409/422/429 (`CHANGELOG.md`, `docs/HEADLESS-API-OPENAPI.md`, `schemas/openapi/headless-v1.json`, `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`, `tests/Generador/FrontendAstroReactTest.php`).
- Total: 21 archivos distintos (`git diff --name-only <merge-base> feature/cms-webhook-dedup-contenido -- . ':!.superpowers'`), enumerados en la Tarea final.
- `git merge-tree --write-tree --name-only origin/develop feature/cms-webhook-dedup-contenido` → único conflicto: `CHANGELOG.md`
  (los dos lados agregan entradas bajo `## Sin publicar`, línea 6 de develop).
- Críticas de Opus a la primera versión de este plan (ronda 1 de sellado), resueltas: (1) rojos y verdes ahora usan la
  misma cadena exacta; (2) el rojo de Pest lleva un comando «motivo» que confirma la causa; (3) `CloudflareGitRebuilder.php`
  agregado a la Tarea 4; (4) cada tarea con cambio de comportamiento tiene su rojo; (5) la lista de 21 archivos se
  verifica con `diff`; (6) los escáneres se fijan al diff con `--base 8b0321ca`. Ronda 2: motivos de rojo por mensaje exacto, firma de
  `enqueueWebhook`, `nullable` y descarte de NULL, ventana v1 por omisión, CHANGELOG solo con líneas agregadas, detector
  archivo por archivo, plan ante CI roja, Tarea 0 sin plan B. Ronda 3: llamador multilínea, cabecera saliente,
  numstat del CHANGELOG, orden de secciones, flags de escáneres, log de CI con los casos, receptores de la firma v2,
  hueco T1→T2.
- `origin/develop` no tiene la firma v2 ni `body_sha256`: `git grep -n -i "v2\|body_sha256" origin/develop -- app/Services/HeadlessApi/ app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php` sale vacío.
- Rondas anteriores:
  - `cms-webhook-firma-inequivoca`, revisión 1 (CAMBIOS): «PHPStan se ejecutó recortado a tres rutas… en lugar de analizar
    todo el proyecto». **Se resuelve** con PHPStan completo (nivel 8, `phpstan.neon` del repo) en la Tarea final, local con
    `carga-segura` y además en el job «Pint + PHPStan + audit» de GitHub.
  - `cms-webhook-firma-inequivoca`, revisión 2 (CAMBIOS): «verificacion.txt no coincide con el registro de verificar.sh».
    **Se resuelve** con slug y `verificacion.txt` nuevos desde cero (este plan).
  - `cms-webhook-dedup-contenido` nunca se revisó; su `reporte.md` deja sin correr los tests Feature
    (`HeadlessRebuildWebhookTest`, `HeadlessApiAutoEndpointsTest`) y PHPStan completo. **Se resuelve**: los Feature los
    corre el job «Pint + Pest» de GitHub (MariaDB real) sobre el commit publicado, registrado con `ci-github.sh`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es integrar código ya escrito (dos variantes de firma y una
  comprobación de hash) sobre la base nueva; un Strategy por versión agregaría una jerarquía para dos casos fijos.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada comando Bash empieza con
  `export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH";` y usa `git -C <wt>` con
  `<wt>=/home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2`.
- TDD: en cada tarea, primero el `verificar.sh … --rojo` indicado, después el cambio, después el verde.
- Toda verificación con `env -C <wt> bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 <N|final> [--rojo] '<cmd>'`.
- `verificacion.txt` lo escribe SOLO `verificar.sh`: prohibido editarlo, recortarlo o borrarlo. Si su último bloque es un
  `inicio` sin `fin`, escribir `bloqueo.md` y PARAR.
- Commits en español, sin atribución a IA. Aquí los commits los produce `git cherry-pick -x` (mensaje original + línea
  `cherry picked from`). Si hace falta un commit propio: `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Prohibido saltarse hooks, prohibido `*_OMITIR`, `git stash`, resets destructivos y push.
- **Prohibido `docker`** en cualquier forma, y prohibido leer `.env`, `~/.config/*`, `~/.ssh`, tokens o entornos ajenos.
- Lo pesado (composer, Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <cmd>`; prohibido fijar `CARGA_*`.
- No se tocan `phpunit.xml`, `tests/Pest.php`, `phpstan.neon*`, `pint.json`, `go.mod`, `go.sum`, ni `.superpowers/` (salvo
  `verificacion.txt` vía `verificar.sh` y `bloqueo.md`).
- Los vectores se escriben solo con `python3 core-rs/vectores/v1/generar.py`, nunca a mano.
- Si un test de aceptación es contradictorio con el código o con otro test, **parar y reportarlo** en `bloqueo.md`; no
  cambiar el test para que pase.

## Tarea 0 — Dependencias (sin commit)

**Pasos**
1. `~/bin/carga-segura cfd2-composer -- composer install --no-interaction --no-progress` en la raíz del worktree.
2. `~/bin/carga-segura cfd2-composer-paquete -- bash -c "cd packages/hefesto-php && composer install --no-interaction --no-progress"`.
3. Si alguno falla: `bloqueo.md` con la salida y PARAR (no hay plan B: `dump-autoload` no recupera paquetes que no se instalaron).

**Verificación** (los dos → exit 0; si el segundo falla, `bloqueo.md` y PARAR):
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 0 'test -f vendor/autoload.php && test -f packages/hefesto-php/vendor/autoload.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 0 'bash -c "red-team-fuzzer --help 2>&1 | grep -q -- --base && universal-pattern-detector --help 2>&1 | grep -q -- --base && universal-pattern-detector --help 2>&1 | grep -q -- --todo"'
```
(Medido por el arquitecto el 2026-12-10: los dos escáneres aceptan `--base`; el detector acepta `--todo` = «analizar el
repo completo, no solo el diff», que con una ruta de archivo analiza ese archivo; su salida trae `Alcance: archivo · N archivos analizados` y
`Hallazgos: N ALTO, N MEDIO, N BAJO`, y por eso el barrido busca esas dos líneas y no la palabra suelta `ALTO`.)

**Commit**: ninguno (`vendor/` está ignorado).

## Tarea 1 — Vectores v2 de la firma (cherry-pick de `9ee97709`)

**Pasos**
1. Rojo (antes del cherry-pick): correr el comando ROJO1 de abajo. Hoy falla porque
   `core-rs/vectores/v1/firma_cms_webhook.json` de develop no tiene ningún caso v2 (medido: `grep -c v2` → 0).
2. `git -C <wt> cherry-pick -x 9ee97709`. Sin conflictos esperados. Si hay conflicto: `git -C <wt> cherry-pick --abort`,
   `bloqueo.md` y PARAR.
3. Verdes (abajo); el primero es EXACTAMENTE la misma cadena del rojo.

**Tests de aceptación**
- ROJO hoy / verde después (misma cadena): ROJO1 = el JSON de vectores contiene casos `sign_v2` y `verify_v2`.
- Verde: `python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"` → exit 0.
- Verde: `python3 core-rs/vectores/v1/generar.py --check` → exit 0 (los vectores escritos coinciden con el generador).
- Regresión: Pest del paquete `packages/hefesto-php` en verde (los casos v1 `sign`/`verify` no cambian).
- Rojo conocido (fijo, sin rama condicional): `FirmaVectoresTest` de DEVELOP sobre el JSON nuevo FALLA siempre tras
  el cherry-pick de `9ee97709`: su caso «los archivos de firma que lee la app solo traen las funciones que la app
  ejecuta» (`tests/Generador/Contrato/FirmaVectoresTest.php:89-97` de `8b0321ca`) exige que `firma_cms_webhook.json`
  traiga exactamente `['sign', 'verify']`, y `9ee97709` agrega `canonical_v2`, `sign_v2` y `verify_v2`. Se registra
  con `--rojo` en la Tarea 1 (después del cherry-pick); si ese `--rojo` no se cumple (el test pasa): `bloqueo.md` y
  PARAR. La compuerta ignora los bloques `--rojo` (`comprobar-entrega.sh:35,110-129`: decide el último `rojo=0` de
  cada par tarea+comando), así que el par (1, cadena) no queda en rojo; el verde de esa misma cadena lo registra la
  Tarea 2 como par (2, cadena), después del cherry-pick de `b9feb604`, que trae la versión del test que acepta los
  `fn` v2. El comando «motivo» (registrado normal, debe salir 0) confirma que el único fallo es ese caso; si sale ≠ 0:
  `bloqueo.md` y PARAR. El commit intermedio de `9ee97709` deja ese test en rojo, igual que en la historia original; la CI corre
  sobre el commit final.

**Verificación**
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 --rojo 'python3 -c "import json,sys; s=json.dumps(json.load(open(\"core-rs/vectores/v1/firma_cms_webhook.json\"))); sys.exit(0 if \"sign_v2\" in s and \"verify_v2\" in s else 1)"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 'python3 -c "import json,sys; s=json.dumps(json.load(open(\"core-rs/vectores/v1/firma_cms_webhook.json\"))); sys.exit(0 if \"sign_v2\" in s and \"verify_v2\" in s else 1)"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 'python3 core-rs/vectores/v1/generar.py --check'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 --rojo '~/bin/carga-segura cfd2-firma-develop -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 'bash -c "out=\$(~/bin/carga-segura cfd2-firma-develop-motivo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php 2>&1); echo \"\$out\" | grep -qE \"FAILED.*los archivos de firma que lee la app solo traen las funciones\" && echo \"\$out\" | grep -qE \"Tests:[[:space:]]+1 failed\""'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 '~/bin/carga-segura cfd2-pest-paquete -- bash -c "cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest"'
```

**Commit**: el del cherry-pick (mensaje original + línea `cherry picked from commit …`).

## Tarea 2 — Firma v2, ventana v1 y gateway (cherry-pick de `b9feb604` y `d62c4221`)

Nota medida: develop no tocó `tests/Generador/Contrato/FirmaVectoresTest.php` ni `app/Services/HeadlessApi/*` desde el
merge-base (`git diff --stat <merge-base> origin/develop -- <archivo>` vacío), así que la versión del test en `b9feb604`
es idéntica a la que queda tras el cherry-pick.

**Pasos**
1. Rojo: `git -C <wt> checkout b9feb604 -- tests/Generador/Contrato/FirmaVectoresTest.php` y correr el `--rojo` y el
   «motivo» (abajo). Falla porque `CmsWebhookSignature::signV2` no existe. **Si el «motivo» sale ≠ 0: `bloqueo.md` y PARAR.**
2. Devolver el test a develop: `git -C <wt> checkout HEAD -- tests/Generador/Contrato/FirmaVectoresTest.php`;
   `git -C <wt> status --short` debe quedar vacío (salvo `.superpowers/`, ignorado).
3. `git -C <wt> cherry-pick -x b9feb604 d62c4221`. Sin conflictos esperados; si los hay: abort, `bloqueo.md` y PARAR.
4. Verdes (abajo); el verde de Pest es EXACTAMENTE la cadena del rojo.

**Tests de aceptación**
- ROJO hoy / verde después (misma cadena): `FirmaVectoresTest` (casos `sign_v2`/`verify_v2` contra `signV2` y `verify`).
- Verde: `tests/Generador/CiDelNucleoTest.php` → exit 0.
- Verde: la ventana v1 queda ABIERTA por omisión (`config/headless.php` lee `HEFESTO_CMS_WEBHOOK_ACCEPT_V1` con valor por
  omisión `true`, medido en `b9feb604`) y ningún otro test de develop firma con `sha256=` fuera de los tres archivos del
  diff, ni comprueba la cabecera saliente `X-Hefesto-Signature` (que pasa a `v2=` por omisión). **Si alguno de los dos
  comandos lista archivos: `bloqueo.md` con la lista y PARAR.** (Medido hoy en develop: solo
  `tests/Feature/HeadlessRebuildWebhookTest.php` contiene `sha256=`, y `git grep -il -e X-Hefesto-Signature -e
  HTTP_X_HEFESTO_SIGNATURE 8b0321ca -- tests` solo lista `HeadlessRebuildWebhookTest.php` y `FirmaVectoresTest.php`; lo
  mismo en `e0cf5426`.)
- Verde: `gofmt -l .` vacío, `go vet ./...` y `go test -count=1 -race ./...` en `gateway-go` → exit 0.
- Verde: `go test -count=1 -v ./internal/server/ -run TestServerConviveConLaFirmaDelWebhookDelCMS` → exactamente 7 `--- PASS`.
- Verde: `pint --test` sobre los PHP tocados.
- `tests/Feature/HeadlessRebuildWebhookTest.php` (necesita base de datos): lo corre GitHub en la Tarea final.

**Verificación**
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 --rojo '~/bin/carga-segura cfd2-firma -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 'bash -c "~/bin/carga-segura cfd2-firma-motivo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php 2>&1 | grep -qE \"Call to undefined method .*CmsWebhookSignature::signV2\\\\(\\\\)\""'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 '~/bin/carga-segura cfd2-firma -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 'bash -c "grep -q \"HEFESTO_CMS_WEBHOOK_ACCEPT_V1., true)\" config/headless.php && ! git grep -ln \"sha256=\" -- tests | grep -v -e HeadlessRebuildWebhookTest -e FirmaVectoresTest -e FrontendAstroReactTest"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 'bash -c "! git grep -il -e X-Hefesto-Signature -e HTTP_X_HEFESTO_SIGNATURE -- tests | grep -v -e HeadlessRebuildWebhookTest -e FirmaVectoresTest"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 '~/bin/carga-segura cfd2-firma-develop -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 '~/bin/carga-segura cfd2-nucleo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/CiDelNucleoTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 'bash -c "cd gateway-go && test -z \"\$(gofmt -l .)\" && go vet ./... && go test -count=1 -race ./..."'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 'bash -c "cd gateway-go && set -o pipefail && n=\$(go test -count=1 -v ./internal/server/ -run TestServerConviveConLaFirmaDelWebhookDelCMS | grep -c -- \"--- PASS\") && test \"\$n\" = 7"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 2 '~/bin/carga-segura cfd2-pint2 -- ./vendor/bin/pint --test app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php tests/Generador/Contrato/FirmaVectoresTest.php tests/Feature/HeadlessRebuildWebhookTest.php'
```
La línea `cfd2-firma-develop` (sexta) es el verde que cierra el rojo conocido de la Tarea 1: tras el cherry-pick corre
lo mismo que la tercera (otro nombre de `carga-segura`, a propósito, para que sea la misma cadena que el `--rojo` de
la Tarea 1). Orden: el `--rojo` y el «motivo» se corren en el paso 1 (con el test de `b9feb604` puesto); el «motivo» comprueba que
el rojo falla por `signV2` (la salida de Pest dice `Call to undefined method …::signV2()`). Si el «motivo» sale ≠ 0, el
rojo es por otra causa: `bloqueo.md` y PARAR. El tercer comando (verde) es EXACTAMENTE la cadena del rojo y se corre
después del cherry-pick.

**Commit**: los dos del cherry-pick.

## Tarea 3 — Docs y OpenAPI de la firma v2 (cherry-pick de `121f09b2`, con el conflicto de CHANGELOG)

**Pasos**
1. Rojo: correr ROJO3 (abajo) antes del cherry-pick. Hoy falla: el `pattern` de `WebhookSignature` en develop es
   `^sha256=[a-f0-9]{64}$` (medido).
2. `git -C <wt> cherry-pick -x 121f09b2`. Se espera conflicto SOLO en `CHANGELOG.md`.
3. Resolver `CHANGELOG.md`: conservar TODAS las entradas de develop tal cual y poner la sección
   `### Firma v2 del webhook CMS (inequívoca)` (con sus dos viñetas, texto idéntico al de `121f09b2`) como la PRIMERA
   sección bajo `## Sin publicar`. Sin marcadores de conflicto.
4. `git -C <wt> add CHANGELOG.md && git -C <wt> -c core.fsmonitor=false cherry-pick --continue --no-edit`.
5. Si el conflicto toca otro archivo además de `CHANGELOG.md`: `git -C <wt> cherry-pick --abort`, `bloqueo.md` y PARAR.
6. Verdes (abajo); el primero es EXACTAMENTE la cadena de ROJO3.

**Tests de aceptación**
- ROJO hoy / verde después (misma cadena ROJO3): `WebhookSignature.schema.pattern == "^(sha256|v2)=[a-f0-9]{64}$"` y su
  descripción menciona `signature_version_rejected`.
- Verde: `cmp` de `schemas/openapi/headless-v1.json` y la copia del preset → exit 0.
- Verde: `node scripts/generate-api-client.mjs --check` en el preset → exit 0 (el cliente generado no cambia).
- Verde: `docs/HEADLESS-API-OPENAPI.md` menciona `HEFESTO_CMS_WEBHOOK_ACCEPT_V1` y `hefesto-cms/v2`; `CHANGELOG.md` sin
  marcadores de conflicto y con `### Firma v2 del webhook CMS` exactamente una vez.

**Verificación**
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 3 --rojo 'python3 -c "import json,sys; p=json.load(open(\"schemas/openapi/headless-v1.json\"))[\"components\"][\"parameters\"][\"WebhookSignature\"]; sys.exit(0 if p[\"schema\"][\"pattern\"]==\"^(sha256|v2)=[a-f0-9]{64}\$\" and \"signature_version_rejected\" in p.get(\"description\",\"\") else 1)"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 3 'python3 -c "import json,sys; p=json.load(open(\"schemas/openapi/headless-v1.json\"))[\"components\"][\"parameters\"][\"WebhookSignature\"]; sys.exit(0 if p[\"schema\"][\"pattern\"]==\"^(sha256|v2)=[a-f0-9]{64}\$\" and \"signature_version_rejected\" in p.get(\"description\",\"\") else 1)"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 3 'bash -c "test \"\$(git diff --numstat 8b0321ca HEAD -- CHANGELOG.md | cut -f2)\" = 0"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 3 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 3 'bash -c "cd presets/astro-react/archivos/frontend-astro && node scripts/generate-api-client.mjs --check"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 3 'bash -c "grep -q HEFESTO_CMS_WEBHOOK_ACCEPT_V1 docs/HEADLESS-API-OPENAPI.md && grep -q hefesto-cms/v2 docs/HEADLESS-API-OPENAPI.md && ! grep -nE \"^(<<<<<<<|=======|>>>>>>>)\" CHANGELOG.md && test \$(grep -c \"^### Firma v2 del webhook CMS\" CHANGELOG.md) = 1"'
```

**Commit**: el del cherry-pick continuado.

## Tarea 4 — Dedup por contenido: 409 ante `event_id` repetido con otro cuerpo (cherry-pick de `5f886584`, `8d0cafe4`)

`8d0cafe4` toca (medido con `git show --stat`): `app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php`,
`app/Models/HeadlessRebuildOutbox.php`, `app/Services/HeadlessApi/CloudflareGitRebuilder.php` (la lógica del dedup:
`enqueueWebhook(string $eventId, array $payload, string $bodySha256)` y `hash_equals` sobre `body_sha256`) y
`database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php`.

**Pasos**
1. Rojo: correr ROJO4 (abajo) antes del cherry-pick. Hoy falla: develop no tiene `event_id_conflict` en el controlador
   ni el parámetro `$bodySha256` en `CloudflareGitRebuilder` (medido: 0 coincidencias).
2. `git -C <wt> cherry-pick -x 5f886584 8d0cafe4`. Sin conflictos esperados; si los hay: abort, `bloqueo.md` y PARAR.
3. Verdes (abajo); el primero es EXACTAMENTE la cadena de ROJO4.

**Tests de aceptación**
- ROJO hoy / verde después (misma cadena ROJO4): el controlador responde `event_id_conflict` con 409, y
  `CloudflareGitRebuilder` recibe `string $bodySha256` y compara con `hash_equals`.
- Verde local: la migración `add_body_sha256_to_headless_rebuild_outbox` existe una sola vez; `php -l` de los cuatro PHP
  de `8d0cafe4`; `pint --test` sobre ellos y sobre el test Feature.
- Verde local: el único llamador de `enqueueWebhook` (el controlador, llamada repartida en varias líneas) pasa el hash
  `hash('sha256', …)` dentro de las 4 líneas siguientes. PHPStan completo (Tarea final) solo cubre los llamadores de
  `app/` (`phpstan.neon:30-39` no analiza `tests/`), así que además se exige que `enqueueWebhook(` aparezca solo en
  el controlador y en `CloudflareGitRebuilder.php` (medido el 10-dic en `8b0321ca`, `8d0cafe4` y `e0cf5426` con
  `git grep -l "enqueueWebhook(" <ref> -- app tests packages presets`: exactamente esos dos archivos; ningún test lo
  llama directo).
- Verde local: `body_sha256` es `char(64)->nullable()` (las filas anteriores y `trigger()` no la llenan) y la comparación
  descarta el NULL antes de `hash_equals` (`$event->body_sha256 !== null && ! hash_equals(...)`), así que una fila heredada
  nunca lanza `TypeError`.
- Verde local: existen, con su nombre literal, los cuatro casos Feature de `5f886584`/`8d0cafe4`:
  «el mismo event_id con el mismo cuerpo responde 200 idempotente y no encola de nuevo»,
  «el mismo event_id con otro cuerpo responde 409, no encola y avisa solo con hashes»,
  «si otro proceso gana la carrera con otro cuerpo, también responde 409» y
  «una fila antigua sin hash se trata como duplicado (no hay con qué comparar)» (cubre la fila heredada con NULL → 200, nunca 500).
- Verde local: la ruta `/v1/webhooks/cms` sigue con `throttle:60,1` (el caso «pasado el límite de la ruta, el webhook
  responde 429…» de `5f886584` manda 60 peticiones y espera 429 en la 61; medido el 10-dic: `routes/api.php:34-37` igual
  en `8b0321ca` y en `e0cf5426`). Si no casa: `bloqueo.md` y PARAR.
- Comportamiento (GitHub, Tarea final): esos casos corren contra MariaDB en el job «Pint + Pest».

**Verificación**
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 --rojo 'bash -c "grep -q event_id_conflict app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php && grep -q \"string \\\$bodySha256\" app/Services/HeadlessApi/CloudflareGitRebuilder.php && grep -q hash_equals app/Services/HeadlessApi/CloudflareGitRebuilder.php"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "grep -q event_id_conflict app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php && grep -q \"string \\\$bodySha256\" app/Services/HeadlessApi/CloudflareGitRebuilder.php && grep -q hash_equals app/Services/HeadlessApi/CloudflareGitRebuilder.php"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "grep -q \"throttle:60,1.*headless.webhook:webhook\" routes/api.php"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "test \$(ls database/migrations | grep -c add_body_sha256_to_headless_rebuild_outbox) = 1 && php -l app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php && php -l app/Models/HeadlessRebuildOutbox.php && php -l app/Services/HeadlessApi/CloudflareGitRebuilder.php && php -l database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "git grep -n -A4 \"enqueueWebhook(\" -- app/Http | grep -qF \"hash(\" && git grep -n -A4 \"enqueueWebhook(\" -- app/Http | grep -q sha256"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "test \"\$(git grep -l \"enqueueWebhook(\" -- app tests packages presets | sort | tr \"\\n\" \" \")\" = \"app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php app/Services/HeadlessApi/CloudflareGitRebuilder.php \""'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "grep -q \"char(.body_sha256., 64)->nullable()\" database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php && grep -q \"body_sha256 !== null && ! hash_equals\" app/Services/HeadlessApi/CloudflareGitRebuilder.php"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 'bash -c "for c in \"el mismo event_id con el mismo cuerpo responde 200 idempotente y no encola de nuevo\" \"el mismo event_id con otro cuerpo responde 409, no encola y avisa solo con hashes\" \"si otro proceso gana la carrera con otro cuerpo, también responde 409\" \"una fila antigua sin hash se trata como duplicado (no hay con qué comparar)\"; do grep -qF \"\$c\" tests/Feature/HeadlessRebuildWebhookTest.php || { echo FALTA: \$c; exit 1; }; done"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 4 '~/bin/carga-segura cfd2-pint4 -- ./vendor/bin/pint --test app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php app/Models/HeadlessRebuildOutbox.php app/Services/HeadlessApi/CloudflareGitRebuilder.php database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php tests/Feature/HeadlessRebuildWebhookTest.php'
```
(Si la comilla del `grep` sobre `$bodySha256` da problemas de escape, el constructor NO la cambia por otra cosa: escribe
`bloqueo.md` con la salida y PARA.)

**Commit**: los dos del cherry-pick.

## Tarea 5 — Contrato OpenAPI con las respuestas reales (cherry-pick de `e0cf5426`)

`e0cf5426` toca: `CHANGELOG.md`, `docs/HEADLESS-API-OPENAPI.md`, `schemas/openapi/headless-v1.json`,
`presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`, `tests/Generador/FrontendAstroReactTest.php`.
Develop no tocó `tests/Generador/FrontendAstroReactTest.php` desde el merge-base (medido), así que su versión en
`e0cf5426` es la que queda tras el cherry-pick.

**Pasos**
1. Rojo: `git -C <wt> checkout e0cf5426 -- tests/Generador/FrontendAstroReactTest.php` y correr el `--rojo` y el «motivo»
   (abajo, los dos primeros). Falla porque el OpenAPI aún no declara 409/422/429; el «motivo» exige que la salida de Pest
   marque `FAILED` en el caso «el contrato del webhook CMS declara las respuestas que la ruta devuelve de verdad» (nombre
   literal en `e0cf5426`) y que el resumen sea `Tests: … 1 failed`. **Si el «motivo» sale ≠ 0: `bloqueo.md` y PARAR.** El tercer comando (verde) es
   EXACTAMENTE la cadena del rojo y se corre después del cherry-pick.
2. Devolver el test: `git -C <wt> checkout HEAD -- tests/Generador/FrontendAstroReactTest.php` (árbol limpio).
3. `git -C <wt> cherry-pick -x e0cf5426`. Conflicto posible solo en `CHANGELOG.md`: resolver igual que en la Tarea 3
   (develop intacto; la sección `### Webhook CMS: deduplicación por contenido` de `e0cf5426`, literal, justo ANTES de la
   de la firma v2, como la deja `e0cf5426`). Lo esperado es que el cherry-pick entre SIN conflicto y deje ese orden
   (simulado por el arquitecto el 10-dic con `git merge-file` sobre el `CHANGELOG.md` de develop con la sección de la
   firma ya puesta: 0 conflictos, secciones `### Webhook CMS: deduplicación por contenido`, `### Firma v2 del webhook CMS
   (inequívoca)` y luego las de develop). Si entra sin conflicto, no se toca `CHANGELOG.md`. Respecto de develop, `CHANGELOG.md` solo puede tener líneas AGREGADAS (se verifica). Otro conflicto → abort, `bloqueo.md`, PARAR.
4. Verdes (abajo); el verde de Pest es EXACTAMENTE la cadena del rojo.

**Tests de aceptación**
- ROJO hoy / verde después (misma cadena): `FrontendAstroReactTest` exige respuestas `200, 202, 401, 403, 404, 409,
  422, 429` en el webhook (`tests/Generador/FrontendAstroReactTest.php:211` de `e0cf5426`).
- Verde: `cmp` de los dos OpenAPI; `generate-api-client.mjs --check`; `CHANGELOG.md` sin marcadores.

**Verificación**
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 --rojo '~/bin/carga-segura cfd2-astro5 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'bash -c "out=\$(~/bin/carga-segura cfd2-astro5-motivo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php 2>&1); echo \"\$out\" | grep -qE \"FAILED.*el contrato del webhook CMS declara las respuestas\" && echo \"\$out\" | grep -qE \"Tests:[[:space:]]+1 failed\""'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 '~/bin/carga-segura cfd2-astro5 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'bash -c "test \"\$(git diff --numstat 8b0321ca HEAD -- CHANGELOG.md | cut -f2)\" = 0"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'bash -c "test \$(grep -c \"^### Webhook CMS: deduplicación por contenido\" CHANGELOG.md) = 1 && test \$(grep -c \"^### Firma v2 del webhook CMS\" CHANGELOG.md) = 1"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'bash -c "sed -n \"/^## Sin publicar/,\\\$p\" CHANGELOG.md | grep -m2 \"^### \" | diff - <(printf \"%s\\n%s\\n\" \"### Webhook CMS: deduplicación por contenido\" \"### Firma v2 del webhook CMS (inequívoca)\")"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'bash -c "! grep -nE \"^(<<<<<<<|=======|>>>>>>>)\" CHANGELOG.md"'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 5 'bash -c "cd presets/astro-react/archivos/frontend-astro && node scripts/generate-api-client.mjs --check"'
```

**Commit**: el del cherry-pick.

## Tarea final

El constructor corre (en este orden). Los escáneres se limitan al diff contra la base sellada con `--base 8b0321ca`
(los dos analizan solo el diff por omisión; `--base` fija la referencia):
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final '~/bin/carga-segura cfd2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final '~/bin/carga-segura cfd2-pint -- ./vendor/bin/pint --test'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'git diff --check 8b0321ca HEAD'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'bash -c "diff <(git diff --name-only 8b0321ca HEAD | sort) <(printf \"%s\n\" .env.example CHANGELOG.md app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php app/Models/HeadlessRebuildOutbox.php app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md gateway-go/internal/server/server_test.go packages/hefesto-php/tests/Vectores.php presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json schemas/openapi/headless-v1.json tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/FrontendAstroReactTest.php | sort) && ! git diff --name-only 8b0321ca HEAD | grep -q \"^\\.superpowers/\""'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'red-team-fuzzer --base 8b0321ca .'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'universal-pattern-detector --with-semgrep --base 8b0321ca .'
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'bash -c "n=0; for f in \$(git diff --name-only 8b0321ca HEAD | grep -E \"\\.(php|py|go)\$\"); do n=\$((n+1)); universal-pattern-detector --with-semgrep --todo \"\$f\" > /tmp/upd-cfd2.out 2>&1; cat /tmp/upd-cfd2.out; grep -qE \"Hallazgos: [1-9][0-9]* ALTO\" /tmp/upd-cfd2.out && { echo HALLAZGO_ALTO \$f; exit 1; }; grep -qE \"Alcance:.* [1-9][0-9]* archivos analizados\" /tmp/upd-cfd2.out || { echo SIN_ALCANCE \$f; exit 1; }; done; test \$n -gt 0"'
```
Los 21 archivos esperados están enumerados en el `printf` (son los del Diagnóstico). PHPStan completo (nivel 8 del
`phpstan.neon` del repo, sin recortar rutas) resuelve la objeción de la revisión 1 de la firma. Si un escáner da un
hallazgo alto (salida 1, o `HALLAZGO_ALTO` del barrido archivo por archivo del detector, que sí mira `tests/` y
`database/migrations/`, o `SIN_ALCANCE` si la salida no declara al menos un archivo analizado), `bloqueo.md` con el
hallazgo y PARAR (no se corrige fuera de plan).

Después, el **ARQUITECTO** (no el constructor) empuja la rama, abre la PR a `develop` y registra la suite completa de
GitHub (Pint + Pest con MariaDB, PHPStan, gateway-go, generador), que corre los tests Feature del webhook:
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```
Luego el ARQUITECTO registra que los cuatro casos de la Tarea 4 y «el contrato del webhook CMS declara las
respuestas…» aparecen como PASADOS (`✓ it …`) en el log del job «Pint + Pest» del run de `ci.yml` sobre el commit
publicado (un caso omitido sale con otra marca y no casa). Pest recorta los nombres largos en el log (medido el 10-dic
en el run 47693598909 de develop: `✓ it persiste un webhook CMS firmado y deduplica reintentos por event…`) y el log
trae los colores como texto `^[[..m`; por eso se buscan los primeros 50 caracteres de cada nombre tras quitar los
colores. Probado por el arquitecto sobre ese run: con dos nombres que existen sale `CASOS-OK` (0); con los de este
plan sale `FALTA: …` (1).
```
bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 final 'sha=$(git rev-parse HEAD); id=$(gh run list -R Hefesto-spa/hefesto-scaffold --workflow ci.yml --commit "$sha" --limit 1 --json databaseId -q ".[0].databaseId"); test -n "$id" || { echo SIN_RUN; exit 1; }; log=$(gh run view "$id" --log -R Hefesto-spa/hefesto-scaffold | sed -E "s/(\x1b|\^\[)\[[0-9;]*m//g" | grep -F "Pint + Pest"); for c in "el mismo event_id con el mismo cuerpo responde 200" "el mismo event_id con otro cuerpo responde 409, no" "si otro proceso gana la carrera con otro cuerpo, t" "una fila antigua sin hash se trata como duplicado" "el contrato del webhook CMS declara las respuestas"; do grep -qF "✓ it $c" <<<"$log" || { echo "FALTA: $c"; exit 1; }; done; echo CASOS-OK'
```
Si sale ≠ 0: `bloqueo.md` y re-plan `-r3`.

Criterio: todos exit 0. **Si `ci-github.sh` sale ≠ 0**: el arquitecto escribe `bloqueo.md` con el job y el test que
fallan; el constructor no corrige nada fuera de plan; el arquitecto vuelve a planificar con un `-r3`.

## Crítica ronda 4 (Opus, 10-dic)

Aplicadas: (1) rojo fijo de `FirmaVectoresTest` en la Tarea 1 (`:89-97`), sin rama condicional; (2) `enqueueWebhook(`
solo en sus dos archivos de `app/`, medido; (3) `Tests:[[:space:]]+1 failed`; (4) cabecera de firma con
`HTTP_X_HEFESTO_SIGNATURE` y sin distinguir mayúsculas; (5) log de CI registrado con `verificar.sh` (prefijos de 50
caracteres porque Pest recorta los nombres, probado sobre un run real); (6) la línea `cfd2-firma-develop` de la Tarea 2
es el verde del rojo conocido de la Tarea 1 (la compuerta ignora los `--rojo`). No se unen las Tareas 1 y 2: el
commit intermedio en rojo es el de la historia original y la CI corre sobre el commit final.

## Crítica ronda 5 (Opus, 10-dic) y Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las 3 objeciones de la ronda 5 se aplicaron: (1) el orden del CHANGELOG sigue a
`e0cf5426` (dedup antes que firma v2), simulado con `git merge-file`: 0 conflictos; (2) «motivo» del rojo de
`FirmaVectoresTest` en la Tarea 1; (3) `throttle:60,1` de la ruta comprobado en la Tarea 4. No queda ninguna objeción
pendiente; se sella sin una sexta ronda por la regla de César (máximo 5).

## Fuera de alcance

- Cambiar la lógica de la firma o del dedup respecto de los commits originales (solo se integran).
- Tocar la rama vieja `feature/cms-webhook-dedup-contenido` (queda como está; no se borra).
- Release a `main`, tags, despliegue. **Prerrequisito para cuando se haga la release a `main`** (no en esta tarea): la
  ventana v1 queda abierta por omisión (`HEFESTO_CMS_WEBHOOK_ACCEPT_V1=true`), así que los emisores CMS actuales siguen
  aceptados; cerrarla exige antes que todo emisor firme v2. Además, ESTA app pasa a firmar su salida (`X-Hefesto-Signature` hacia
  GitHub dispatch y el deploy hook, `CloudflareGitRebuilder::signedHeaders`) con v2 por omisión: antes de la release,
  inventariar los receptores que verifican esa cabecera (presets, workers, backends externos) y, si alguno solo entiende
  v1, desplegar con `HEFESTO_CMS_WEBHOOK_SIGN_VERSION=v1` hasta migrarlo.
- Docker y tests con `tools/dev/test-aislado.sh` (los Feature los corre GitHub).

PLAN_LISTO
