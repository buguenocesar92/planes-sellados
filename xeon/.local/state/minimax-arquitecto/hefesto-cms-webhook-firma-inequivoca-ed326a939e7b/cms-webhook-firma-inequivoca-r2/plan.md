# Plan cms-webhook-firma-inequivoca-r2: rehacer la entrega de la firma v2 del webhook CMS sobre develop, con evidencia desde cero

## Datos de cliente: no

Repo Hefesto-spa/hefesto-scaffold, worktree `/home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`.
Rama NUEVA `feature/cms-webhook-firma-inequivoca-r2`, creada por el arquitecto desde `origin/develop` (`8b0321ca`), que
es la base de este plan. La rama anterior `feature/cms-webhook-firma-inequivoca` queda intacta (no se borra ni se toca):
de ahí salen los cuatro commits de código que este plan vuelve a aplicar y verificar.

## Diagnóstico

Medido hoy (10-dic):
- La rama anterior (`feature/cms-webhook-firma-inequivoca`, HEAD `121f09b2`) quedó **643 commits detrás** de
  `origin/develop` (`git rev-list --left-right --count origin/develop...HEAD` → `643 10`). Sus 10 commits propios
  (`git cherry -v origin/develop feature/cms-webhook-firma-inequivoca`) son 6 de plan (`212e5c4e`…`4e7c9f39`, solo
  `.superpowers/…/plan.md`) y 4 de código:
  - `9ee97709` Vectores v2 (core-rs/vectores/README.md, v1/firma_cms_webhook.json, v1/generar.py, v1/test_generar.py,
    packages/hefesto-php/tests/Vectores.php).
  - `b9feb604` PHP: `.env.example`, `app/Services/HeadlessApi/CloudflareGitRebuilder.php`,
    `app/Services/HeadlessApi/CmsWebhookSignature.php`, `config/headless.php`, `tests/Feature/HeadlessRebuildWebhookTest.php`,
    `tests/Generador/Contrato/FirmaVectoresTest.php`.
  - `d62c4221` Go: `gateway-go/internal/server/server_test.go`.
  - `121f09b2` Docs: `CHANGELOG.md`, `docs/HEADLESS-API-OPENAPI.md`, `docs/superpowers/arquitectura/nucleo-v6.md`,
    `schemas/openapi/headless-v1.json`, `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`.
- Fusión de prueba `git merge-tree --write-tree --name-only origin/develop feature/cms-webhook-firma-inequivoca` → un
  único conflicto: `CHANGELOG.md` (la sección `## Sin publicar` cambió en develop). El resto fusiona limpio.
- Revisiones anteriores del slug `cms-webhook-firma-inequivoca`:
  - `revision-1.md` (CAMBIOS): «PHPStan se ejecutó recortado a tres rutas puntuales … en lugar de analizar todo el
    proyecto configurado en phpstan.neon como exige plan.md:684». **Cómo se resuelve aquí:** la Tarea 2 corre PHPStan
    completo, sin rutas, con `verificar.sh` (ya corrió verde el 10-dic en la rama vieja: `[OK] No errors`, pero esa
    evidencia no vale, ver la siguiente).
  - `revision-2.md` (CAMBIOS, compuerta mecánica): «verificacion.txt no coincide con el registro de verificar.sh …
    rehaz con un slug r2 y evidencia desde cero». Causa: la evidencia de la ronda 1 es anterior al espejo de
    `verificar.sh`. **Cómo se resuelve aquí:** slug nuevo `cms-webhook-firma-inequivoca-r2`, `verificacion.txt` nuevo,
    cada tarea vuelve a aplicar su commit y a correr su rojo y su verde.
- El diseño (esquema v2 = `"hefesto-cms/v2." + len(event_id) + ":" + event_id + "." + timestamp + "." + payload`,
  cabecera `v2=<hex>`, ventana `HEFESTO_CMS_WEBHOOK_ACCEPT_V1`, emisión por fases `HEFESTO_CMS_WEBHOOK_SIGN_VERSION`)
  no cambia: está en `plan-r1-referencia.md` (copia del plan sellado de la ronda 1, en esta carpeta) y la revisión 1
  dijo que el código «cumple con el plan sellado y sin hallazgos de seguridad ni cambios fuera de alcance».

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es reaplicar cuatro commits ya revisados; el código tiene dos variantes fijas (`sign`/`signV2`) y una rama en `verify`, sin jerarquía que justifique Strategy.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; `W=/home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`.
  Todo comando con `env -C $W …` o `git -C $W …`. Cada verificación: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 <N|final> [--rojo] '<cmd>'`.
- Antes de empezar: `git -C $W branch --show-current` debe imprimir `feature/cms-webhook-firma-inequivoca-r2`,
  `git -C $W rev-parse HEAD` debe ser `8b0321ca655caa2be13d2ec341715f1e7d660e09` y
  `git -C $W cat-file -e 9ee97709 && git -C $W cat-file -e b9feb604 && git -C $W cat-file -e d62c4221 && git -C $W cat-file -e 121f09b2`
  debe salir 0; si algo falla, `bloqueo.md` y parar. (El sellado no commitea nada: `.superpowers/` está ignorado,
  `.gitignore:54`, así que HEAD sigue en `8b0321ca` al empezar.) **Toda comparación usa la base fija `8b0321ca`**, nunca
  `origin/develop` (se mueve con cualquier `fetch`).
- Cómo abortar un `cherry-pick -n` que falló (con `reset --hard` prohibido):
  `git -C $W cherry-pick --abort 2>/dev/null || git -C $W restore --staged --worktree --source=HEAD -- <rutas del commit>`
  y después `bloqueo.md`. Con `-n` git normalmente no escribe `CHERRY_PICK_HEAD`, así que el camino normal para abortar es
  el `git -C $W restore --staged --worktree --source=HEAD -- <rutas>` con las rutas listadas en cada tarea. Antes de cada
  commit: `if git -C $W rev-parse -q --verify CHERRY_PICK_HEAD >/dev/null; then git -C $W cherry-pick --quit; fi`
  (con `CHERRY_PICK_HEAD` presente, `commit --only` falla con «cannot do a partial commit during a cherry-pick»).
  Rutas por tarea para abortar: T1 `core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py packages/hefesto-php/tests/Vectores.php`;
  T2 `.env.example app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php`;
  T3 `gateway-go/internal/server/server_test.go`; T4 la lista de su paso 1.
- Lo pesado (composer, Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`. Prohibido fijar `CARGA_*`.
- Commits: cada tarea termina en UN commit cuyo mensaje es el del commit original, literal (abajo), hecho con
  `git -C $W -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Sin atribución a IA, sin `--no-verify`,
  sin `*_OMITIR`, sin `core.hooksPath`. Nunca `git stash`, nunca `git reset --hard`, nunca `git cherry-pick` con commit
  automático (siempre `-n`, para poder correr el rojo antes de commitear).
- Prohibido Docker en cualquier forma (incluido `tools/dev/test-aislado.sh`): los tests con base de datos los corre la CI
  de GitHub. No leer `.env`. No tocar `phpunit.xml*`, `tests/Pest.php`, `phpstan.neon*`, `pint.json`, `go.mod`/`go.sum`.
- No editar `verificacion.txt` a mano. Si tiene un bloque `inicio` sin `fin`: `bloqueo.md` y parar.
- Si un rojo no falla como dice el plan, o un verde no pasa, o el plan no coincide con el código: parar, escribir
  `bloqueo.md` con la salida exacta y reportar. No cambiar tests para que pasen.
- Sin push, sin PR, sin `gh`.

## Tarea 0: dependencias

**Pasos**
1. `~/bin/carga-segura cwfi2-composer -- composer install --no-interaction --no-progress` (con `env -C $W`): develop cambió
   `composer.lock` (`git diff --stat feature/cms-webhook-firma-inequivoca 8b0321ca -- composer.lock` → 1120 líneas).
2. `~/bin/carga-segura cwfi2-composer-paquete -- bash -c "cd packages/hefesto-php && composer install --no-interaction --no-progress"`.
Sin commit (no cambia archivos rastreados). `post-autoload-dump` corre `php artisan filament:upgrade`
(`composer.json:61-65`), que puede republicar assets versionados bajo `public/` (50 archivos rastreados de Filament/vendor).
Si `git -C $W status --porcelain --untracked-files=no` muestra **solo** rutas bajo `public/`, devolverlas con
`git -C $W restore --worktree --source=HEAD -- public` y dejar evidencia:
`env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 0 'test -z "$(git status --porcelain --untracked-files=no)"'` → 0.
Cualquier otra ruta rastreada modificada: `bloqueo.md`.

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 0 'php vendor/bin/pest --version && php packages/hefesto-php/vendor/bin/pest --version'` → sale 0.
- Línea base de PHPStan, antes de cualquier cherry-pick:
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 0 '~/bin/carga-segura cwfi2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
  → sale 0. Si no sale 0: `bloqueo.md` con la salida y parar (el error es de la base, no del cambio).

## Tarea 1: vectores v2 (Python)

**Pasos**
1. `git -C $W cherry-pick -n 9ee97709`. Debe aplicar sin conflicto (si hay conflicto: abortar como dicen las reglas y `bloqueo.md`).
2. Rojo (como la ronda 1, `plan-r1-referencia.md:201-210`: solo el test es nuevo): devolver a la base el generador, el
   JSON y el README SOLO en el árbol de trabajo (el índice conserva lo que fusionó el cherry-pick),
   `git -C $W restore --worktree --source=HEAD -- core-rs/vectores/v1/generar.py core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/README.md`,
   y correr `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 --rojo 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'`
   → sale 0. En `verificacion.txt` la salida debe decir `FAILED` y nombrar como fallidos los tests nuevos de `FirmasCompartidas` (v2) SALVO
   `test_cms_v2_tiene_formato_propio` (recorre una lista vacía y pasa: esperado, `plan-r1-referencia.md:207-209`), más
   `test_el_readme_documenta_la_firma_v2_del_cms` y `test_esquema_de_cada_suite`. Tres de ellos
   (`test_cms_v2_separa_los_pares_que_v1_confunde`, `test_cms_v2_conserva_la_firma_fijada_de_forma_independiente`,
   `test_cms_verify_v2_escenarios_por_id`) aparecen como `ERROR: … KeyError: 'firma_cms_webhook-…_v2-…'` y el resumen es
   `FAILED (failures=…, errors=…)`: ese es el rojo esperado. Solo `ImportError`, `SyntaxError` o `ModuleNotFoundError` van a
   `bloqueo.md`.
3. Restaurar los tres archivos desde el índice (la versión fusionada): `git -C $W restore --worktree -- core-rs/vectores/v1/generar.py core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/README.md`, y dejar
   evidencia: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 'git diff --quiet -- core-rs/vectores/v1/generar.py core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/README.md'` → 0.

**Tests de aceptación** (vienen en el commit; no se escriben nuevos)
- `core-rs/vectores/v1/test_generar.py`: los casos v2 (`sign_v2`, `verify_v2`, separación de dominios v1/v2, largo en
  bytes del event_id). **Rojo** en el paso 2, **verde** tras el paso 3.
- `generar.py --check`: los vectores versionados coinciden con el generador (regresión, verde).
- `packages/hefesto-php` Pest: el paquete lee los vectores nuevos sin romper (regresión, verde).

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 'python3 core-rs/vectores/v1/generar.py --check'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 '~/bin/carga-segura cwfi2-pest-paquete -- bash -c "cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 'gitleaks dir core-rs/vectores/v1 --no-banner --redact --config .gitleaks.toml'` → 0.

**Commit**
Antes del commit: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 1 'bash -c "! git log -1 --format=%B 9ee97709 | grep -qiE \"co-authored-by|generated with|noreply@anthropic|claude|minimax\""'` → 0 (sin atribución a IA en el mensaje reaplicado; medido el 10-dic: 0 coincidencias). Si sale ≠ 0: `bloqueo.md`.
`git -C $W -c core.fsmonitor=false commit --only -m "$(git -C $W log -1 --format=%B 9ee97709)" -- core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py packages/hefesto-php/tests/Vectores.php`

**Rojo transitorio por diseño:** entre el commit de la Tarea 1 y el de la Tarea 2, `FirmaVectoresTest` queda en rojo
(`tests/Generador/Contrato/FirmaVectoresTest.php:89-97`: los archivos de firma traen `fn` v2 que la app aún no ejecuta;
`plan-r1-referencia.md:212-214`). No se corre ni se toca hasta la Tarea 2; no es regresión ni motivo de `bloqueo.md`.

## Tarea 2: PHP — firma v2, ventana de transición para v1 y emisor v2 por fases

**Pasos**
0. (Medición del arquitecto, no la corre el constructor.) Develop no agregó otro emisor ni verificador de la firma:
   `git grep -l -e CmsWebhookSignature -e "X-Hefesto-Signature" 8b0321ca -- app config routes presets packages` → 5
   archivos (el controlador `CmsRebuildWebhookController.php`, `CloudflareGitRebuilder.php`, `CmsWebhookSignature.php`,
   `packages/hefesto-php/tests/Vectores.php` y el `headless-v1.json` del preset), los mismos que cubre el diseño. Un
   llamador incompatible de develop lo detecta además el PHPStan completo de la verificación de esta tarea.
1. `git -C $W cherry-pick -n b9feb604` (sin conflicto; si lo hay, abortar como dicen las reglas y `bloqueo.md`).
2. Rojo por mutación (mismo método de la ronda 1): con el código ya aplicado, alterar un veredicto `verify_v2` del vector
   y comprobar que Pest lo detecta:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 --rojo '~/bin/carga-segura cwfi2-rojo-v2 -- bash .superpowers/minimax/cms-webhook-firma-inequivoca-r2/mutar-vector.sh --veredicto --fn verify_v2 core-rs/vectores/v1/firma_cms_webhook.json -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'`
   → sale 0. El constructor confirma en `verificacion.txt` que la salida dice `alterado firma_cms_webhook-verify_v2-0001 (veredicto)`
   y que Pest falla; si el id alterado es otro o Pest no falla por ese caso, `bloqueo.md`. `mutar-vector.sh` restaura el
   archivo con su `trap`; confirmar con `git -C $W diff --quiet -- core-rs/vectores/v1/firma_cms_webhook.json`.
3. Rojo de la ambigüedad: devolver SOLO `CmsWebhookSignature.php` a develop
   SOLO en el árbol de trabajo (`git -C $W restore --worktree --source=HEAD -- app/Services/HeadlessApi/CmsWebhookSignature.php`) y correr
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 --rojo '~/bin/carga-segura cwfi2-rojo-firma -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'`
   → sale 0. El constructor confirma en `verificacion.txt` que Pest falla y que la salida nombra `signV2` (llamada a un
   método que no existe en `CmsWebhookSignature` de la base). Si falla por otra causa (arranque, autoload, vector
   ilegible): `bloqueo.md`. Restaurar desde el índice:
   `git -C $W restore --worktree -- app/Services/HeadlessApi/CmsWebhookSignature.php` y dejar evidencia:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 'git diff --quiet -- app/Services/HeadlessApi/CmsWebhookSignature.php core-rs/vectores/v1/firma_cms_webhook.json'` → 0.

**Tests de aceptación** (vienen en el commit)
- `tests/Generador/Contrato/FirmaVectoresTest.php`: `sign_v2`/`verify_v2` contra los vectores; `verify` acepta v1 solo con
  la ventana abierta; v1 y v2 no se confunden. **Rojo** en los pasos 2 y 3, **verde** después.
- `tests/Feature/HeadlessRebuildWebhookTest.php` (necesita base de datos): se verifica en la CI de GitHub, no en local.
- `tests/Generador/CiDelNucleoTest.php`: regresión, verde.
- `tests/Feature/EnvExampleCompletoTest.php` (solo lee archivos, sin base de datos): toda clave nueva que lee
  `config/headless.php` (`HEFESTO_CMS_WEBHOOK_ACCEPT_V1`, `HEFESTO_CMS_WEBHOOK_SIGN_VERSION`) está en `.env.example`. Verde.

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 '~/bin/carga-segura cwfi2-pest-app -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/CiDelNucleoTest.php tests/Feature/EnvExampleCompletoTest.php'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 '~/bin/carga-segura cwfi2-pint -- ./vendor/bin/pint --test app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php tests/Generador/Contrato/FirmaVectoresTest.php tests/Feature/HeadlessRebuildWebhookTest.php'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 '~/bin/carga-segura cwfi2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
  → 0 con `[OK] No errors`. **Sin rutas**: el proyecto completo según `phpstan.neon` (objeción de `revision-1.md`).

**Commit**
Antes del commit: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 2 'bash -c "! git log -1 --format=%B b9feb604 | grep -qiE \"co-authored-by|generated with|noreply@anthropic|claude|minimax\""'` → 0 (sin atribución a IA en el mensaje reaplicado; medido el 10-dic: 0 coincidencias). Si sale ≠ 0: `bloqueo.md`.
`git -C $W -c core.fsmonitor=false commit --only -m "$(git -C $W log -1 --format=%B b9feb604)" -- .env.example app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php`

## Tarea 3: Go — el gateway deja pasar la v2 intacta

**Pasos**
1. `git -C $W cherry-pick -n d62c4221` (sin conflicto). El commit solo cambia el test (el gateway ya no reenvía ni
   reescribe `X-Hefesto-Signature`); la regex de formato vive en el upstream simulado del propio test
   (`formatoWebhook`, `server_test.go:456` en `d62c4221`).
2. Rojo por mutación (como la ronda 1, `plan-r1-referencia.md:703-710`): devolver esa regex a la v1 y comprobar que el
   subtest v2 falla; el script siempre restaura el archivo:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 3 --rojo 'bash .superpowers/minimax/cms-webhook-firma-inequivoca-r2/mutar-regex-go.sh'`
   → 0. Criterio: la salida dice `mutado: formatoWebhook = ^sha256=[a-f0-9]{64}$` y nombra
   «con la cabecera propia la firma v2 del webhook viaja intacta» como `--- FAIL`. Si dice `MUTACION NO APLICADA` o el
   subtest v2 no falla: `bloqueo.md`. Después, evidencia de que el archivo volvió:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 3 'test ! -e gateway-go/internal/server/server_test.go.bak && git diff --quiet -- gateway-go/internal/server/server_test.go'` → 0.

**Tests de aceptación**
- `TestServerConviveConLaFirmaDelWebhookDelCMS` (`gateway-go/internal/server/server_test.go`): acepta `v2=<hex>` y prueba
  que viaja intacta; 6 subtests + el test padre = 7 líneas `--- PASS`. Los 6 `t.Run` de
  `git show d62c4221:gateway-go/internal/server/server_test.go` (función `TestServerConviveConLaFirmaDelWebhookDelCMS`): «con la
  cabecera propia las dos firmas viajan juntas», «sin la firma del gateway el webhook firmado no llega a Laravel», «con la
  cabecera heredada el gateway rechaza la firma del webhook», «con la cabecera heredada, la firma del gateway la rechaza
  Laravel», «con la cabecera propia la firma v2 del webhook viaja intacta» y «con la cabecera heredada el gateway también
  rechaza la v2 del webhook».
- Resto de `gateway-go`: `gofmt`, `go vet` y `go test -race` en verde (regresión).

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 3 'bash -c "cd gateway-go && test -z \"\$(gofmt -l .)\" && go vet ./... && go test -count=1 -race ./..."'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 3 'bash -c "cd gateway-go && set -o pipefail && n=\$(go test -count=1 -v ./internal/server/ -run \"^TestServerConviveConLaFirmaDelWebhookDelCMS\$\" | grep -c -- \"--- PASS\") && test \"\$n\" = 7"'` → 0.

**Commit**
Antes del commit: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 3 'bash -c "! git log -1 --format=%B d62c4221 | grep -qiE \"co-authored-by|generated with|noreply@anthropic|claude|minimax\""'` → 0 (sin atribución a IA en el mensaje reaplicado; medido el 10-dic: 0 coincidencias). Si sale ≠ 0: `bloqueo.md`.
`git -C $W -c core.fsmonitor=false commit --only -m "$(git -C $W log -1 --format=%B d62c4221)" -- gateway-go/internal/server/server_test.go`

## Tarea 4: documentación y contrato publicado (con el único conflicto)

**Pasos**
1. `git -C $W cherry-pick -n 121f09b2`. Se espera conflicto SOLO en `CHANGELOG.md` (si aparece en otro archivo:
   `git -C $W cherry-pick --abort 2>/dev/null || git -C $W restore --staged --worktree --source=HEAD -- CHANGELOG.md docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`
   y después `bloqueo.md`). Comprobación mecánica del conflicto, justo después del cherry-pick:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 'test "$(git diff --name-only --diff-filter=U)" = CHANGELOG.md'`
   → 0. Si sale ≠ 0: abortar con las rutas de la Tarea 4 y `bloqueo.md`.
2. Resolver `CHANGELOG.md` a mano: dentro de `## Sin publicar`, dejar TODAS las entradas que ya trae develop, en su
   orden, y agregar como PRIMERA subsección (justo debajo de `## Sin publicar` y su línea en blanco) exactamente:
   el bloque de abajo (fuera de la lista, sin sangría: el título y los dos guiones van en la columna 1, sin espacios
   delante; la línea de continuación de la primera viñeta lleva exactamente 2 espacios delante, como `CHANGELOG.md:11`):

```
### Firma v2 del webhook CMS (inequívoca)

- La firma del webhook CMS deja de ser ambigua: la v2 (`v2=<hex>`) lleva el largo del `event_id` y el contexto
  `hefesto-cms/v2.`; el emisor firma v2 y v1 se acepta mientras `HEFESTO_CMS_WEBHOOK_ACCEPT_V1=true`.
- `HEFESTO_CMS_WEBHOOK_SIGN_VERSION=v1` mantiene el emisor en v1 durante la fase 1 del despliegue.
```

   seguido de UNA línea en blanco antes de la subsección que ya estaba primera en develop. Son 6 líneas agregadas:
   título, blanco, viñeta 1 (2 líneas), viñeta 2 (1 línea) y el blanco final. Sin marcadores `<<<<<<<`, `=======`,
   `>>>>>>>`. Ninguna otra línea del CHANGELOG cambia respecto de `8b0321ca`.
   Después `git -C $W add CHANGELOG.md` (solo ese archivo, para marcar el conflicto resuelto).
3. No hace falta rojo: es documentación y un patrón del contrato OpenAPI, verificados por las comprobaciones de abajo.

**Tests de aceptación**
- Las dos copias del contrato OpenAPI son idénticas (`cmp`) y `WebhookSignature.schema.pattern == "^(sha256|v2)=[a-f0-9]{64}$"` y su `description` nombra `signature_version_rejected`.
- El cliente generado del frontend Astro está al día (`generate-api-client.mjs --check`).
- `tests/Generador/FrontendAstroReactTest.php`: regresión, verde.
- El CHANGELOG contiene la entrada nueva una vez, sin marcadores de conflicto, y `git diff --numstat 8b0321ca -- CHANGELOG.md`
  es exactamente `6<TAB>0<TAB>CHANGELOG.md` (6 agregadas, 0 borradas).

**Verificación**
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 'bash -c "cd presets/astro-react/archivos/frontend-astro && node scripts/generate-api-client.mjs --check"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 '~/bin/carga-segura cwfi2-openapi -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 'python3 -c "import json,sys; p=json.load(open(\"schemas/openapi/headless-v1.json\"))[\"components\"][\"parameters\"][\"WebhookSignature\"]; sys.exit(0 if p[\"schema\"][\"pattern\"]==\"^(sha256|v2)=[a-f0-9]{64}\$\" and \"signature_version_rejected\" in p.get(\"description\",\"\") else 1)"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 'grep -q HEFESTO_CMS_WEBHOOK_ACCEPT_V1 docs/HEADLESS-API-OPENAPI.md && grep -q "hefesto-cms/v2" docs/HEADLESS-API-OPENAPI.md && test "$(grep -c "^### Firma v2 del webhook CMS (inequívoca)$" CHANGELOG.md)" = 1 && ! grep -qE "^(<<<<<<<|=======|>>>>>>>)" CHANGELOG.md && test "$(git diff --numstat 8b0321ca -- CHANGELOG.md)" = "$(printf "6\t0\tCHANGELOG.md")"'` → 0.

**Commit** (antes: `if git -C $W rev-parse -q --verify CHERRY_PICK_HEAD >/dev/null; then git -C $W cherry-pick --quit; fi`)
Antes del commit: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 4 'bash -c "! git log -1 --format=%B 121f09b2 | grep -qiE \"co-authored-by|generated with|noreply@anthropic|claude|minimax\""'` → 0 (sin atribución a IA en el mensaje reaplicado; medido el 10-dic: 0 coincidencias). Si sale ≠ 0: `bloqueo.md`.
`git -C $W -c core.fsmonitor=false commit --only -m "$(git -C $W log -1 --format=%B 121f09b2)" -- CHANGELOG.md docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`

## Tarea final

Con todo commiteado. PRIMERA verificación:
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'test -z "$(git status --porcelain --untracked-files=no)" && test ! -e gateway-go/internal/server/server_test.go.bak'`
  → 0. Si no sale 0: `bloqueo.md` (un `trap` de mutación no restauró o quedó `public/` republicado).
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'red-team-fuzzer .'` → 0, y además
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'red-team-fuzzer --base 8b0321ca .'` → 0.
  Si cualquiera sale ≠ 0: `bloqueo.md` con los hallazgos y parar; **nunca** corregir fuera de plan (el código es el de
  commits ya revisados; el arquitecto replanifica).
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'universal-pattern-detector --with-semgrep .'` → 0 (lo exige la compuerta),
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'universal-pattern-detector --with-semgrep --base 8b0321ca .'` → 0
  (la base fija; sin `--base` compara contra el merge-base con `origin/develop`, `universal-pattern-detector:6-7`).
  Si alguna corrida sobre `.` sale 1: `bloqueo.md` con los hallazgos ALTO y parar; no se corrige. Y además
  `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'for f in app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php core-rs/vectores/v1/generar.py; do out=$(universal-pattern-detector --with-semgrep "$f") || { echo "$out"; exit 1; }; echo "$out"; echo "$out" | grep -qE "Alcance: +archivo · [1-9][0-9]* archivos analizados" || { echo "0 archivos analizados: $f"; exit 1; }; done'` → 0.
  El conteo de archivos queda en `verificacion.txt` (línea «Alcance: archivo · 1 archivos analizados» por archivo) y el
  propio comando falla si alguna corrida analiza 0. **Corrección de la ronda anterior:** el escáner **sí** sale 1 con un
  hallazgo ALTO (`/usr/local/bin/universal-pattern-detector:1882`, «hallazgo(s) ALTO(s): exit 1»; medido el 10-dic sobre
  `CmsWebhookSignature.php`: `0 ALTO`, rc 0); lo que no hace es mirar `tests/` al barrer un directorio. Un ALTO en
  cualquiera de los cuatro archivos → `bloqueo.md` con el hallazgo y parar (el código es el de commits ya revisados; no
  se corrige fuera de plan).
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'diff <(git diff --name-only 8b0321ca..HEAD -- . ":(exclude).superpowers" | sort) <(printf "%s\n" .env.example CHANGELOG.md app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md gateway-go/internal/server/server_test.go packages/hefesto-php/tests/Vectores.php presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json schemas/openapi/headless-v1.json tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php | sort)'` → 0
  (lista exacta de los 17 archivos; `verificar.sh` corre con bash, así que `<(...)` funciona).

## Respuesta a la crítica (ronda 1, Opus, 10-dic)

1. Rojo de la Tarea 1 con `ERROR: … KeyError`: incorporado (Tarea 1, paso 2).
2. Escáner por archivo: incorporado en la Tarea final, con el conteo de archivos comprobado por el propio comando.
3. Emisores/verificadores nuevos en develop: Tarea 2, paso 0, con la lista medida el 10-dic sobre `8b0321ca`
   (`git grep -l -e CmsWebhookSignature -e "X-Hefesto-Signature" 8b0321ca -- app config routes presets packages`:
   5 archivos, los del comando).
4. Abortar `cherry-pick -n`: camino normal = `restore --staged --worktree --source=HEAD` con las rutas por tarea
   (Reglas); `cherry-pick --quit` solo dentro de `if … rev-parse -q --verify CHERRY_PICK_HEAD`.
5. Todas las verificaciones llevan `env -C $W`.
6. El 7 de la Tarea 3: 6 `t.Run` en `TestServerConviveConLaFirmaDelWebhookDelCMS` de `d62c4221` (medido:
   `git show d62c4221:gateway-go/internal/server/server_test.go | awk '/func TestServerConviveConLaFirmaDelWebhookDelCMS/,/^}/' | grep -c 't.Run('` → 6) + el padre.

## Respuesta a la crítica (ronda 2, Opus, 10-dic)

1. `universal-pattern-detector --base 8b0321ca .` agregado; salida 1 → `bloqueo.md`.
2. `red-team-fuzzer`: línea base en la Tarea 0 y corrida con `--base 8b0321ca` en la final; ≠ 0 → `bloqueo.md`.
3. `-run` anclado `^…$` en la Tarea 3.
4. Atribución en los mensajes reaplicados: medido el 10-dic, 0 coincidencias en los cuatro commits. Reemplazado por
   el control de cada bloque **Commit** (ronda 3, punto 1); aquí no hay comando que correr.
5. Id de la mutación medido: `git show 9ee97709:core-rs/vectores/v1/firma_cms_webhook.json | grep '"fn": "verify_v2"' | grep -m1 '"out": {"valid": true'`
   → `firma_cms_webhook-verify_v2-0001`; el criterio del paso 2 de la Tarea 2 queda como está.
6. Rojo transitorio de `FirmaVectoresTest` entre las Tareas 1 y 2: anotado al final de la Tarea 1.

## Respuesta a la crítica (ronda 3, Opus, 10-dic)

1. Control de atribución dentro de cada bloque **Commit** (Tareas 1-4), con número y sha, patrón ampliado
   `co-authored-by|generated with|noreply@anthropic|claude|minimax`.
2. Conflictos de la Tarea 4 comprobados con `git diff --name-only --diff-filter=U` = `CHANGELOG.md`.
3. Se quita la «línea base» de `red-team-fuzzer` de la Tarea 0 (con HEAD = base el diff es vacío); el control que vale
   es el de la Tarea final con `--base 8b0321ca`.
4. El paso 0 de la Tarea 2 pasa a ser una medición del arquitecto (constante sobre `8b0321ca`); el control vivo es el
   PHPStan completo de la Tarea 2.

## Respuesta a la crítica (ronda 4, Opus, 10-dic)

1. La Tarea 3 recupera el rojo por mutación de la ronda 1 con `mutar-regex-go.sh` (en esta carpeta; mutación verificada
   por el arquitecto sobre `git show d62c4221:…server_test.go`: la línea 456 queda `^sha256=[a-f0-9]{64}$`).
2. Tarea 0: assets de Filament republicados bajo `public/` se devuelven a `HEAD`; cualquier otra ruta, `bloqueo.md`.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica Opus (decisión de César: hasta 5). Las tres objeciones de la ronda 5 quedaron **aplicadas** en
el plan; se sella sin otra ronda porque ninguna es de seguridad, ninguna bloquea la construcción y ningún test queda
imposible o trivial. El revisor Opus lo comprueba en el código:
1. `ci-github.sh` con `$S` vacío dentro de `verificar.sh`: corregido con la ruta absoluta y `--sha`. Es el paso de
   cierre del **arquitecto** tras el push (el constructor no lo corre); un error ahí sale rojo visible, nunca un verde
   falso.
2. Árbol limpio antes de la Tarea final: agregado como primera verificación (`git status --porcelain
   --untracked-files=no` vacío y sin `server_test.go.bak`). Refuerza un control que ya existía en prosa.
3. Comando duplicado del control de atribución: quitado de «Respuesta a la crítica (ronda 2)»; queda solo el de cada
   bloque **Commit**. Era redacción, no lógica.
Detalle menor sin objeción formal (endurecer `mutar-regex-go.sh`): aplicado, el script sale 0 con
«MUTACION NO APLICADA» si tras el `sed` aún aparece `(sha256|v2)`.

## Criterio de cierre del arquitecto (no lo ejecuta el constructor)

Tras el push y el PR, el arquitecto corre `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$(git rev-parse HEAD)"'`
(ruta absoluta: `verificar.sh` corre el comando con `bash -c` y `S` no está exportada)
y exige en verde el job de Pest con base de datos, que incluye por nombre `HeadlessRebuildWebhookTest`,
`HeadlessRebuildOutboxComandoTest`, `HeadlessRebuildOutboxRelevoTest`, `EnvExampleCompletoTest` y
`HeadlessApiAutoEndpointsTest`. Mientras no estén en verde, el carril no se aprueba ni se fusiona. **Deuda declarada:**
el rojo de esos tests Feature con base de datos no se reprodujo en ninguna ronda (sin Docker en local); su cobertura es
el verde en la CI.

## Fuera de alcance

- Todo lo listado en `## Fuera de alcance` de `plan-r1-referencia.md` (apagar la v1, firma del gateway, emisores
  externos, deduplicación por `event_id`, respuestas del contrato preexistentes, URL del deploy hook).
- Cambiar el código de los commits reaplicados: si algo no compila o no pasa sobre develop, `bloqueo.md` (el arquitecto
  replanifica), nunca un arreglo improvisado.
- La rama vieja `feature/cms-webhook-firma-inequivoca` y sus archivos de plan: no se tocan.

PLAN_LISTO
