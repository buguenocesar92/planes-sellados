# Plan cms-webhook-firma-inequivoca: firma v2 inequívoca del webhook CMS (carril re-armado el 11-dic-2026)

> **Este documento es el plan recuperado del carril original (r1), cuyo `plan.md` se perdió con la purga del
> estado.** El carril ejecutable es **`cms-webhook-firma-inequivoca-r4`**
> (`.superpowers/minimax/cms-webhook-firma-inequivoca-r4/plan.md`): es la misma plan con las cinco objeciones de
> la crítica de Antigravity aplicadas y con la evidencia y el espejo propios, porque la evidencia de r1 no puede
> pasar la compuerta de entrega (su `verificacion.txt` fue editado a mano y su espejo se perdió con la purga;
> `verificar.sh` solo anexa, así que sobre el archivo de r1 el espejo y el archivo nunca podrían coincidir byte a
> byte). Ver el anexo `anexo-critica-antigravity-20261211.md` de este mismo directorio.

## Datos de cliente: no

Repo `Hefesto-spa/hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`,
rama `feature/cms-webhook-firma-inequivoca-r2`. Entidad: Hefesto.
**Zona sensible**: firma HMAC de un webhook (autenticación de un endpoint público); cualquier cambio acá
pasa a revisión provisional y necesita una segunda casa.

## Objetivo (reconstruido el 11-dic-2026 desde los rastros del carril)

Que la firma del webhook CMS deje de ser ambigua. Hoy la v1 firma `sha256=HMAC(ts . event_id . payload)`
concatenado: como el `event_id` admite punto, `(event_id "x", payload "a.b")` y `(event_id "x.a", payload "b")`
firman igual, y el mismo pasa con escalares JSON. La v2 (`v2=HMAC`) antepone el contexto `hefesto-cms/v2.` y
el largo en bytes del `event_id`, así que la separación es única. El emisor firma v2 por fases y la v1 se
acepta solo mientras la ventana de transición esté abierta; el contrato OpenAPI, la guía y el changelog
publican la forma nueva.

Objetivo heredado del carril original (r1), perdido con la purga del estado y recuperado hoy desde
`.superpowers/minimax/cms-webhook-firma-inequivoca-r2/plan-r1-referencia.md` (copia del plan de r1 que el
arquitecto había guardado) y de los artefactos de r1 (`reporte.md`, `revision-1.md`, `revision-2.md`,
`construye-sonnet-1.log`).

## Diagnóstico (medido el 11-dic-2026)

1. **El plan de r1 se perdió** con la purga del estado: `.superpowers/minimax/cms-webhook-firma-inequivoca/`
   conserva los artefactos pero no tiene `plan.md`, y el estado
   (`~/.local/state/minimax-arquitecto/hefesto-cms-webhook-firma-inequivoca-ed326a939e7b/`) ya no tiene la
   carpeta de ese slug. Este plan lo re-arma.
2. **El trabajo ya está hecho, revisado y fusionado.** Los cuatro commits del carril son `c10f0635` (vectores
   v2), `29fb668c` (firma v2 en PHP + ventana de transición + emisor v2 por fases), `8c31f03a` (test del
   gateway Go) y `b198c814` (contrato OpenAPI, guía y changelog), sobre la base fija `8b0321ca`. El cambio
   toca exactamente 17 archivos (`git diff --name-only 8b0321ca b198c814 | wc -l` → 17). El trabajo se
   integró con develop (`99f46c87`, ancestro de `HEAD`) y se publicó con la PR #272 (fusionada,
   `9efecb4f`, CI verde). Las revisiones de r2 y r3 quedaron APROBADO (Opus) y hay informes de cierre en
   `~/Dev/reports/personal/hefesto-scaffold-cms-webhook-firma-inequivoca-r2.md` y `-r3.md`.
3. **Por lo tanto este carril NO escribe código de producción**: re-verifica que el árbol integrado cumple
   los criterios de aceptación, con evidencia nueva y con los rojos de mutación que demuestran que los tests
   detectan una firma rota. Reimplementar la firma sobre develop duplicaría un cambio ya fusionado.
4. **La evidencia de r1 no sirve.** `revision-2.md` (revisión 2 de r1) rechazó la entrega: el
   `verificacion.txt` de r1 no coincidía con el registro de `verificar.sh` (editado, recortado o anexado a
   mano) y no hay espejo que lo respalde (el espejo de r1 se perdió con la purga). La evidencia de este
   carril es nueva: la escribe `verificar.sh` desde ahora.
5. **Lo que no se puede correr en local**: los tests `Feature` que necesitan base de datos
   (`tests/Feature/HeadlessRebuildWebhookTest.php` y compañía) — en este host (Xeon) no hay Docker y la
   `phpunit.xml` apunta a `sistema_test`. Los corrió la CI de GitHub sobre el commit publicado: job
   «Pint + Pest» en verde y «Proyecto generado (mariadb, stan + test)» en verde, ambos en la PR #272.

## Patrones de diseño (Refactoring Guru)

**No**: este carril no cambia la estructura del código. La firma v2 ya está escrita (contexto + largo en
bytes) y lo que queda es verificarla. No se agrega ni se modifica ningún patrón; lo único que se toca es
la evidencia de verificación.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; `W=/home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`.
  Todo con `env -C $W …` o `git -C $W …`; nada de `cd` dentro de un comando con preámbulo.
- Verificación: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca <N|final> [--rojo] '<comando>'`.
- Lo pesado (Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`. Nunca sin argumentos, nunca
  con `--help`, nunca con `VAR=valor` sueltos: ese script imprime el entorno completo.
- Prohibido: Docker en cualquier forma; inspeccionar contenedores o procesos ajenos; leer `.env` o
  credenciales; editar `verificacion.txt` a mano; tocar `~/.local/state`, la skill, `phpstan.neon`,
  `pint.json`, `phpunit.xml`, `.githooks`, `composer.*`; `git stash`; `git reset --hard`; `git push`;
  `gh`; `--no-verify`.
- Cada mutación restaura el archivo: al terminar cada tarea, `git -C $W diff --quiet -- <archivo mutado>`.
- Si un rojo no falla como dice este plan, o un verde no pasa: `bloqueo.md` con la salida exacta y parar.
- Ningún commit: este carril no escribe código. Si algo obligara a escribir, `bloqueo.md` y parar.

## Tarea 1: vectores v2 de la firma del webhook CMS

**Tests de aceptación**
- `core-rs/vectores/v1/firma_cms_webhook.json` trae las suites `sign_v2` y `verify_v2`, con el largo en
  bytes del `event_id` y el contexto `hefesto-cms/v2.`; los casos de v1 y v2 no se confunden.
- `core-rs/vectores/v1/test_generar.py` cubre esas suites y el README las documenta.
- `packages/hefesto-php/tests/Vectores.php` lee las suites nuevas sin romper (el paquete sigue verde).
- **Rojo**: con un veredicto `verify_v2` alterado, los tests de Python y de Pest detectan el cambio (el
  contrato no es decorativo). **Verde**: los vectores versionados coinciden con el generador.

**Pasos**
1. Rojo (mutación del veredicto v2, el script restaura el JSON):
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 1 --rojo '~/bin/carga-segura cwfi-t1-rojo -- bash .superpowers/minimax/cms-webhook-firma-inequivoca-r2/mutar-vector.sh --veredicto --fn verify_v2 core-rs/vectores/v1/firma_cms_webhook.json -- python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'`
   → 0. La salida debe decir `alterado firma_cms_webhook-verify_v2-0001 (veredicto)` y el resumen de
   unittest debe ser `FAILED`. Si dice `nada que alterar` o unittest pasa: `bloqueo.md`.
2. Restauración comprobada:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'git -C /home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca diff --quiet -- core-rs/vectores/v1/firma_cms_webhook.json'` → 0.

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'python3 core-rs/vectores/v1/generar.py --check'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 1 '~/bin/carga-segura cwfi-t1-pest-pkg -- bash -c "cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'gitleaks dir core-rs/vectores/v1 --no-banner --redact --config .gitleaks.toml'` → 0.

## Tarea 2: la firma v2 en PHP, la ventana de transición y el emisor por fases

**Tests de aceptación**
- `tests/Generador/Contrato/FirmaVectoresTest.php`: `sign_v2`/`verify_v2` contra los vectores; la v1 se
  acepta solo con la ventana abierta; la v1 y la v2 no se confunden; con la ventana mal configurada la v1
  falla cerrada y avisa una sola vez (nadie sin el secreto llena el log).
- `config/headless.php` lee `HEFESTO_CMS_WEBHOOK_ACCEPT_V1` como booleano estricto (inválido o vacío → null)
  y `HEFESTO_CMS_WEBHOOK_SIGN_VERSION` solo admite `v1` o `v2`.
- `app/Services/HeadlessApi/CmsWebhookSignature.php` compara en tiempo constante (`hash_equals`) y valida el
  formato de la firma antes de comparar.
- `tests/Feature/EnvExampleCompletoTest.php`: toda clave nueva de `config/headless.php` está en
  `.env.example` (verde, sin base de datos).
- **Rojo**: con un veredicto v2 alterado, Pest falla en ese caso (el test prueba el comportamiento, no la
  forma). **Verde**: los tres archivos de Pest, Pint y PHPStan del proyecto completo en verde.

**Pasos**
1. Rojo por mutación (Pest):
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 2 --rojo '~/bin/carga-segura cwfi-t2-rojo -- bash .superpowers/minimax/cms-webhook-firma-inequivoca-r2/mutar-vector.sh --veredicto --fn verify_v2 core-rs/vectores/v1/firma_cms_webhook.json -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'` → 0.
   La salida debe nombrar el id alterado y el fallo debe estar en ese caso. Si no: `bloqueo.md`.
2. Restauración comprobada:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 2 'git -C /home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca diff --quiet -- core-rs/vectores/v1/firma_cms_webhook.json'` → 0.

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-t2-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/CiDelNucleoTest.php tests/Feature/EnvExampleCompletoTest.php'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-t2-pint -- ./vendor/bin/pint --test app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php tests/Generador/Contrato/FirmaVectoresTest.php tests/Feature/HeadlessRebuildWebhookTest.php'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-t2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → 0 con `[OK] No errors`. **Sin rutas**: el proyecto completo según `phpstan.neon` (la revisión 1 de r2 pidió exactamente esto).

## Tarea 3: el gateway Go deja pasar la v2 intacta

**Tests de aceptación**
- `gateway-go/internal/server/server_test.go`: `TestServerConviveConLaFirmaDelWebhookDelCMS` acepta `v2=<hex>`
  y prueba que la cabecera viaja intacta; 6 subtests + el test padre = 7 líneas `--- PASS`.
- Resto de `gateway-go`: `gofmt`, `go vet` y `go test -race` en verde (regresión).
- **Rojo**: con la regex del upstream simulado devuelta a la v1, el subtest de la v2 falla (el test distingue
  las dos firmas). **Verde**: el archivo vuelve a su estado y la suite pasa.

**Pasos**
1. Rojo por mutación (el script restaura el archivo):
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 3 --rojo 'bash .superpowers/minimax/cms-webhook-firma-inequivoca-r2/mutar-regex-go.sh'` → 0. La salida debe decir `mutado: formatoWebhook = ^sha256=[a-f0-9]{64}$` y el subtest «con la cabecera propia la firma v2 del webhook viaja intacta» debe aparecer como `--- FAIL`. Si dice `MUTACION NO APLICADA` o el subtest no falla: `bloqueo.md`.
2. Restauración comprobada:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 3 'test ! -e gateway-go/internal/server/server_test.go.bak && git -C /home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca diff --quiet -- gateway-go/internal/server/server_test.go'` → 0.

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 3 'bash -c "cd gateway-go && test -z \"\$(gofmt -l .)\" && go vet ./... && go test -count=1 -race ./..."'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 3 'bash -c "cd gateway-go && set -o pipefail && n=\$(go test -count=1 -v ./internal/server/ -run \"^TestServerConviveConLaFirmaDelWebhookDelCMS\$\" | grep -c -- \"--- PASS\") && test \"\$n\" = 7"'` → 0.

## Tarea 4: el contrato publicado (OpenAPI, guía, changelog, cliente del frontend)

**Tests de aceptación**
- Las dos copias del contrato OpenAPI son idénticas (`cmp`) y `WebhookSignature.schema.pattern ==
  "^(sha256|v2)=[a-f0-9]{64}$"`, con `signature_version_rejected` en la descripción.
- El cliente generado del frontend Astro está al día (`generate-api-client.mjs --check`).
- `tests/Generador/FrontendAstroReactTest.php` en verde (regresión).
- `CHANGELOG.md` tiene la entrada `### Firma v2 del webhook CMS (inequívoca)` una sola vez, sin marcadores de
  conflicto; el cambio del carril en el changelog son 6 líneas agregadas y 0 borradas
  (`git diff --numstat 8b0321ca b198c814 -- CHANGELOG.md`).
- `docs/HEADLESS-API-OPENAPI.md` documenta `HEFESTO_CMS_WEBHOOK_ACCEPT_V1` y el contexto `hefesto-cms/v2`.

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'bash -c "cd presets/astro-react/archivos/frontend-astro && node scripts/generate-api-client.mjs --check"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 4 '~/bin/carga-segura cwfi-t4-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'python3 -c "import json,sys; p=json.load(open(\"schemas/openapi/headless-v1.json\"))[\"components\"][\"parameters\"][\"WebhookSignature\"]; sys.exit(0 if p[\"schema\"][\"pattern\"]==\"^(sha256|v2)=[a-f0-9]{64}\$\" and \"signature_version_rejected\" in p.get(\"description\",\"\") else 1)"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'grep -q HEFESTO_CMS_WEBHOOK_ACCEPT_V1 docs/HEADLESS-API-OPENAPI.md && grep -q "hefesto-cms/v2" docs/HEADLESS-API-OPENAPI.md && test "$(grep -c "^### Firma v2 del webhook CMS (inequívoca)$" CHANGELOG.md)" = 1 && ! grep -qE "^(<<<<<<<|=======|>>>>>>>)" CHANGELOG.md && test "$(git diff --numstat 8b0321ca b198c814 -- CHANGELOG.md)" = "$(printf "6\t0\tCHANGELOG.md")"'` → 0.

## Tarea final

- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'test -z "$(git status --porcelain --untracked-files=no)" && test ! -e gateway-go/internal/server/server_test.go.bak'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'` → 0.
- El cambio del carril son exactamente 17 archivos:
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'diff <(git diff --name-only 8b0321ca b198c814 -- . ":(exclude).superpowers" | sort) <(printf "%s\n" .env.example CHANGELOG.md app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md gateway-go/internal/server/server_test.go packages/hefesto-php/tests/Vectores.php presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json schemas/openapi/headless-v1.json tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php | sort)'` → 0.
- El árbol actual conserva el contenido del carril. `develop` amplió después del merge dos archivos del carril
  (`.env.example`, con el bloque del módulo `requerimientos` y el perfil de la institución, y `CHANGELOG.md`, con sus
  propias entradas), así que esos dos van aparte: los otros 15 se comparan enteros y los dos ampliados se comprueban
  por lo que el carril puso en ellos:
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'git diff --quiet b198c814 HEAD -- app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md gateway-go/internal/server/server_test.go packages/hefesto-php/tests/Vectores.php presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json schemas/openapi/headless-v1.json tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php'` → 0.
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'grep -q HEFESTO_CMS_WEBHOOK_SECRET .env.example && grep -q HEFESTO_CMS_WEBHOOK_ACCEPT_V1 .env.example && grep -q HEFESTO_CMS_WEBHOOK_SIGN_VERSION .env.example && grep -q HEFESTO_CMS_WEBHOOK_TOLERANCE .env.example'` → 0.
  La entrada del changelog del carril se comprueba en la Tarea 4 (una vez, sin marcadores de conflicto).
- Escáneres sobre los archivos del carril (no sobre el árbol entero: desde la base `8b0321ca` el árbol incluye
  código de develop que es de otro carril):
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'for f in app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php core-rs/vectores/v1/generar.py; do out=$(universal-pattern-detector --with-semgrep "$f") || { echo "$out"; exit 1; }; echo "$out"; echo "$out" | grep -qE "Alcance: +archivo · [1-9][0-9]* archivos analizados" || { echo "0 archivos analizados: $f"; exit 1; }; done'` → 0.
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca final 'for f in app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php; do red-team-fuzzer "$f" || exit 1; done'` → 0.
  Si alguno sale ≠ 0: `bloqueo.md` con los hallazgos y parar; no se corrige código.
- Un escáner en 0 no prueba ausencia de vulnerabilidades: solo que no hay hallazgo ALTO.

## Fuera de alcance

- **El código de la firma v2**: ya está escrito, revisado y fusionado (PR #272). Este carril no lo reescribe.
- Los tests `Feature` con base de datos: los corre la CI de GitHub (ya en verde sobre el commit publicado).
- La release a `main` y el `## Sin publicar` del CHANGELOG: es otra etapa del flujo, no de este carril.
- La PR #273 (`cms-webhook-firma-dedup-contenido`): su propio plan.
- Los `gob-*`/identidad municipal y cualquier cosa de la Municipalidad: este repo es de Hefesto.

PLAN_LISTO
