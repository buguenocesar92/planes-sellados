# Plan r3: `/.well-known/security.txt` — PHPStan en verde, commit, rama al día con develop y `no-store` propio

Repo `Hefesto-spa/hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-securitytxt` · rama
`feature/security-txt` (merge-base con `origin/develop` = `e61f62ad`). Integración: PR a `develop`, merge normal, sin
borrar la rama. Slug anterior: `security-txt-r2` (bloqueado en su paso 4b, ver su `bloqueo.md`); este r3 no lo reescribe.

## Datos de cliente: no

Sin datos de clientes ni personas: correos de prueba sintéticos (`seguridad@ejemplo.cl`).

## Diagnóstico

Medido hoy (2026-12-10) con `git -C /home/cesar/ai-worktrees/hefesto-portal-securitytxt …`:

- **Punto de partida = el árbol de trabajo del r2, sin commitear.** `git status --short` → modificados
  `.env.example`, `config/sitio.php`, `routes/sitio.php`; sin rastrear
  `app/Http/Controllers/Sitio/SecurityTxtController.php` y `tests/Feature/Sitio/SecurityTxtTest.php`. Según
  `security-txt-r2/verificacion.txt` y su `bloqueo.md`: el test ya está en el literal del r2 (22 pruebas), el `use` de
  `routes/sitio.php` ya está, y el verde de las 22 salió `exit=0`; el bloque `if ($fecha === null)` ya está insertado.
- **PHPStan focal rojo** (último `fin` de `security-txt-r2/verificacion.txt`: `exit=1`):
  `SecurityTxtController.php:133 … should return Illuminate\Support\Carbon|null but returns Carbon\Carbon|null`.
  La firma es `private function expira(): ?Carbon` (`SecurityTxtController.php:106`, con `use Illuminate\Support\Carbon;`
  en `:9`); `$fecha->endOfDay()->setMicrosecond(0)` (`:131`) lo infiere PHPStan como `Carbon\Carbon`. `expira()` solo
  se usa en `texto()` para `->format(...)`. Corrección decidida por César: el retorno pasa a `?CarbonInterface`
  (`Carbon\CarbonInterface`), sin ignores ni baseline.
- **La rama está 187 commits detrás de `origin/develop`** (`git rev-list --count HEAD..origin/develop` = 187, punta
  `b547653`). Develop toca tres de las cinco rutas de este trabajo (`.env.example`, `config/sitio.php`,
  `routes/sitio.php`) y sube `laravel/framework` de v13.42.0 a v13.46.0 (`composer.lock`). Sin ponerla al día la PR
  no se puede fusionar. Se hace en la Tarea 2 con un merge normal.
- **Caché:** el grupo `sitio` termina en `'cache.headers:public;max_age=300;s_maxage=300;etag'`
  (`bootstrap/app.php` de develop, `:152`; mismo texto en el HEAD actual). `SetCacheHeaders::handle`
  (`vendor/laravel/framework/src/Illuminate/Http/Middleware/SetCacheHeaders.php`) llama `setCache($options)` sin mirar
  si la respuesta ya trae `no-store`, así que un `Cache-Control` del controlador saldría mezclado con `public, s-maxage=300`.
  Decisión de César: `security.txt` lleva `Cache-Control: no-store` propio, para que tras el vencimiento ningún proxy
  lo sirva 5 minutos más. Forma: la ruta excluye ese middleware con `->withoutMiddleware(SetCacheHeaders::class)`
  (`vendor/laravel/framework/src/Illuminate/Routing/Router.php:877-879` compara también la clase sin parámetros) y el
  controlador pone `Cache-Control: no-store`.
- **Tests de rutas:** `git grep -lE "getRoutes\(\)" origin/develop -- tests | wc -l` = 20 (hoy, en el HEAD viejo, 18):
  tras el merge la Tarea final exige `-ge 20`.
- **Escáneres:** `red-team-fuzzer --help` y `universal-pattern-detector --help` (`/usr/local/bin/`) documentan
  `--base BASE  ref git contra la que se calcula el diff` (medido hoy).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un tipo de retorno, un merge y una cabecera.

## Docker permitido

Solo el `docker exec` que hace `~/.local/state/portal-securitytxt/pest.sh` contra `hefesto-portal-app-mariadb`
para crear la base de test del carril y leer su usuario. Nunca `docker` invocado directamente. La credencial nunca se imprime.

## Reglas para el constructor

- No uses `cd`: `git -C <wt>` y `env -C <wt> bash $S/verificar.sh security-txt-r3 …`, con
  `<wt>` = `/home/cesar/ai-worktrees/hefesto-portal-securitytxt` y `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- `<PEST args>` = `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh --colors=never <args>`.
- Una verificación a la vez, sin segundo plano ni `timeout`; timeout máximo de Bash y espera aunque `carga-segura` tarde.
  `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`.
- Commits en español, sin atribución a IA, con `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`
  (el de merge, ver Tarea 2). Nada de `--no-verify`, `core.hooksPath`, `SKIP_PREPUSH*`, `SKIP=`, `*_OMITIR`; no subas
  `CARGA_MAX_*`. Nada de push, PR ni merge a develop. No leas `.env`. No toques Caddy, CSP ni dependencias (más allá
  del `composer install` del lock que trae develop, Tarea 2).
- Si `pest.sh` falla antes de llegar a Pest (sin salida de tests), `bloqueo.md` con la salida literal y PARA.

## Tarea 1: PHPStan en verde y commit de security.txt

**Pasos** (en este orden):
1. `bash $S/verificar.sh security-txt-r3 1 'test -x ~/.local/state/portal-securitytxt/pest.sh'` → 0.
2. `bash $S/verificar.sh security-txt-r3 1 'test "$(git status --porcelain -- . ":!.superpowers" | LC_ALL=C sort | tr "\n" "|")" = " M .env.example| M config/sitio.php| M routes/sitio.php|?? app/Http/Controllers/Sitio/SecurityTxtController.php|?? tests/Feature/Sitio/SecurityTxtTest.php|"'` → 0. Otra cosa → `bloqueo.md` y PARA.
3. Rojo de PHPStan con su motivo (verificación normal, sin `--rojo`: el comando devuelve 0 solo si falla por `return.type`):
   `bash $S/verificar.sh security-txt-r3 1 'out=$(~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Sitio/SecurityTxtController.php 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -ne 0 ] && grep -q "return.type" <<<"$out"'`
4. En `app/Http/Controllers/Sitio/SecurityTxtController.php`:
   - reemplazar `use App\Support\Sitio\Direccion;` por las dos líneas
     ```php
     use App\Support\Sitio\Direccion;
     use Carbon\CarbonInterface;
     ```
   - reemplazar `    private function expira(): ?Carbon` por `    private function expira(): ?CarbonInterface`.
   Nada más cambia (`use Illuminate\Support\Carbon;` se queda: lo usa `createFromFormat`).
5. Verde, en orden, cada uno con `bash $S/verificar.sh security-txt-r3 1 '<cmd>'` → 0:
   - `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Sitio/SecurityTxtController.php`
   - `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests: +22 passed" <<<"$out"`
   - `<PEST tests/Feature/Sitio>`
   - `./vendor/bin/pint --test app/Http/Controllers/Sitio/SecurityTxtController.php config/sitio.php routes/sitio.php tests/Feature/Sitio/SecurityTxtTest.php`
   - `! grep -nE "^SEGURIDAD_(CONTACTO|TXT_EXPIRA|POLITICA)=.+" .env.example`
   Si `pint --test` sale ≠ 0: `./vendor/bin/pint` (sin `--test`) **solo** sobre
   `app/Http/Controllers/Sitio/SecurityTxtController.php config/sitio.php routes/sitio.php` y repetir la línea
   `--test`; si sigue fallando por el test literal, `bloqueo.md` con el diff y PARA.
6. Prueba de mutación del último segundo (sin otra verificación en medio):
   a. `bash $S/verificar.sh security-txt-r3 1 'sha256sum app/Http/Controllers/Sitio/SecurityTxtController.php > ~/.local/state/portal-securitytxt/securitytxt-controlador-r3.sha'`
   b. cambiar `$vencimiento = $fecha->endOfDay()->setMicrosecond(0);` por exactamente `$vencimiento = $fecha->endOfDay();`
   c. `bash $S/verificar.sh security-txt-r3 1 'out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -ne 0 ] && grep -qE "Tests: +1 failed, 21 passed" <<<"$out" && grep -q "deja de publicarse" <<<"$out"'` → 0
      (si da ≠ 0: restaurar la línea, paso d, `bloqueo.md` y PARA)
   d. restaurar la línea original y `bash $S/verificar.sh security-txt-r3 1 'sha256sum -c ~/.local/state/portal-securitytxt/securitytxt-controlador-r3.sha'` → 0.
7a. `git -C <wt> add -- app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php`
7b. Commit:
   `git -C <wt> -c core.fsmonitor=false commit --only -m "Publica /.well-known/security.txt (RFC 9116) desde la configuración y responde 404 si falta el contacto o venció, para no anunciar un canal de seguridad inválido" -- .env.example config/sitio.php routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php`

## Tarea 2: la rama al día con develop (merge normal)

0. `bash $S/verificar.sh security-txt-r3 2 'php -r "exit(PHP_VERSION_ID >= 80400 ? 0 : 1);" && composer --version'` → 0
   (develop exige `"php": "^8.4"`; medido hoy: PHP 8.4.28). Si falla: `bloqueo.md` y PARA antes de tocar el árbol.
1. `git -C <wt> fetch -q origin` y `git -C <wt> -c core.fsmonitor=false merge --no-ff --no-commit origin/develop`.
2. Conflictos esperables solo en `.env.example`, `config/sitio.php` y `routes/sitio.php`. Se resuelven **conservando
   las dos partes**: todo lo de develop tal cual, más el bloque de security.txt (las tres variables vacías con su
   comentario; la clave `security_txt` con su comentario; el `use App\Http\Controllers\Sitio\SecurityTxtController;`
   en orden alfabético y la ruta `sitio.security_txt` inmediatamente después de la línea de `sitio.sitemap`; si no existe, al final del archivo). Si un conflicto no es aditivo (las dos
   partes cambian la misma línea con sentidos distintos) o aparece en otro archivo: `git -C <wt> merge --abort`,
   `bloqueo.md` con `git diff --name-only --diff-filter=U` y PARA.
3. Dependencias del lock nuevo (en el mismo comando Bash, sin imprimir el token):
   `export COMPOSER_AUTH="$(python3 -c 'import json,subprocess;print(json.dumps({"github-oauth":{"github.com":subprocess.check_output(["gh","auth","token","--user","buguenocesar92"],text=True).strip()}}))')" && env -C <wt> composer install --no-interaction --no-progress`
   Si sale distinto de 0: `git -C <wt> merge --abort`, `bloqueo.md` con la salida y PARA.
   **Regla para todo `merge --abort` posterior a este paso (3b, 3c):** después del abort, repetir el mismo
   `composer install` (con el lock viejo ya restaurado) para que `vendor/` vuelva a coincidir, y recién entonces
   escribir `bloqueo.md` (anota si ese install falló).
3a. `bash $S/verificar.sh security-txt-r3 2 'composer check-platform-reqs >/dev/null && test -f vendor/autoload.php'` → 0
   (si falla: `git -C <wt> merge --abort`, `composer install` de vuelta, `bloqueo.md` y PARA).
3b. `git -C <wt> add -- .env.example config/sitio.php routes/sitio.php`, y luego
   `bash $S/verificar.sh security-txt-r3 2 'test -z "$(git diff --name-only -- . ":!.superpowers")"'` (nada versionado sin preparar: si
   `composer install` reescribió assets versionados, aparecen acá). Si falla: `git -C <wt> merge --abort`,
   `bloqueo.md` con la lista y PARA.
3c. `bash $S/verificar.sh security-txt-r3 2 'test "$(grep -c "sitio.security_txt" routes/sitio.php)" -eq 1'` y
    `bash $S/verificar.sh security-txt-r3 2 '! git grep -nE "^(<<<<<<<|=======|>>>>>>>)( |$)" -- .env.example config/sitio.php routes/sitio.php'`.
   Si sale ≠ 0: `git -C <wt> merge --abort`, `bloqueo.md` y PARA.
4. `git -C <wt> -c core.fsmonitor=false commit -m "Merge de origin/develop en feature/security-txt para ponerla al día antes de la PR"`.
5. Verificación, cada una con `bash $S/verificar.sh security-txt-r3 2 '<cmd>'` → 0:
   - `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Sitio/SecurityTxtController.php`
   - `git merge-base --is-ancestor origin/develop HEAD`
   - `test "$(git diff --numstat origin/develop HEAD -- .env.example config/sitio.php routes/sitio.php | awk '\''$2 != 0'\'' | wc -l)" -eq 0` (el merge no borró nada de develop: lo de security.txt es solo añadido)
   - `test -z "$(git diff --name-only --diff-filter=U)"`
   - `test "$(git diff --name-only origin/develop HEAD -- . ":!.superpowers" | LC_ALL=C sort | tr "\n" " ")" = ".env.example app/Http/Controllers/Sitio/SecurityTxtController.php config/sitio.php routes/sitio.php tests/Feature/Sitio/SecurityTxtTest.php "`
   - `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests: +22 passed" <<<"$out"`
   - `<PEST tests/Feature/Sitio>`

## Tarea 3: security.txt con `Cache-Control: no-store` propio

1. Agregar al final de `tests/Feature/Sitio/SecurityTxtTest.php`, tal cual:
   ```php

   it('no deja security.txt en ninguna caché compartida', function () {
       $respuesta = $this->get('/.well-known/security.txt')->assertOk();

       $cache = (string) $respuesta->headers->get('Cache-Control');
       expect($cache)->toContain('no-store')
           ->and($cache)->not->toContain('s-maxage')
           ->and($cache)->not->toContain('public')
           ->and($respuesta->headers->has('ETag'))->toBeFalse();
   });

   it('la ruta de security.txt no lleva la caché pública del grupo', function () {
       $ruta = app('router')->getRoutes()->getByName('sitio.security_txt');

       expect(app('router')->gatherRouteMiddleware($ruta))
           ->each->not->toStartWith(\Illuminate\Http\Middleware\SetCacheHeaders::class);
   });
   ```
2. Rojo con su motivo (verificación normal, sin `--rojo`; hoy sale `public, s-maxage=300` con ETag):
   `bash $S/verificar.sh security-txt-r3 3 'out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -ne 0 ] && grep -qE "Tests: +2 failed, 22 passed" <<<"$out" && grep -q "no deja security.txt en ninguna caché compartida" <<<"$out" && grep -q "no lleva la caché pública del grupo" <<<"$out"'`
2b. Los dos literales que se reemplazan siguen tal cual después del merge (si alguno falla: `bloqueo.md` y PARA):
   - `bash $S/verificar.sh security-txt-r3 3 'test "$(grep -cxF "Route::get('\''/.well-known/security.txt'\'', SecurityTxtController::class)->name('\''sitio.security_txt'\'');" routes/sitio.php)" -eq 1'`
   - `bash $S/verificar.sh security-txt-r3 3 'test "$(grep -cxF "        return response(\$texto, 200, ['\''Content-Type'\'' => '\''text/plain; charset=utf-8'\'']);" app/Http/Controllers/Sitio/SecurityTxtController.php)" -eq 1'`
   - `bash $S/verificar.sh security-txt-r3 3 'test "$(grep -cxF "use Illuminate\\Support\\Facades\\Route;" routes/sitio.php)" -eq 1'`
   - `bash $S/verificar.sh security-txt-r3 3 'test "$(grep -c "^- \*\*Cacheable\.\*\* \`Cache-Control: public\` + ETag" .ai/rules/sitio-publico.md)" -eq 1 && grep -q "^- \*\*Nuevas URLs públicas\*\*" .ai/rules/sitio-publico.md'`
3. Código:
   - `routes/sitio.php`: insertar `use Illuminate\Http\Middleware\SetCacheHeaders;` justo antes de
     `use Illuminate\Support\Facades\Route;`, y reemplazar
     `Route::get('/.well-known/security.txt', SecurityTxtController::class)->name('sitio.security_txt');` por
     ```php
     // Sin la caché pública del grupo: tras el vencimiento ningún proxy debe seguir sirviéndolo.
     Route::get('/.well-known/security.txt', SecurityTxtController::class)
         ->withoutMiddleware(SetCacheHeaders::class)
         ->name('sitio.security_txt');
     ```
     (`Router.php:877-879` excluye por clase: `explode(':', $name, 2)[0]`, así que no depende de los parámetros del grupo.)
   - `app/Http/Controllers/Sitio/SecurityTxtController.php`: reemplazar
     `        return response($texto, 200, ['Content-Type' => 'text/plain; charset=utf-8']);` por
     `        return response($texto, 200, ['Content-Type' => 'text/plain; charset=utf-8', 'Cache-Control' => 'no-store']);`
   - `.ai/rules/sitio-publico.md`: justo después del bullet que empieza con `- **Cacheable.**` (dos líneas, termina en
     «nada que dependa de sesión, usuario o petición.»), agregar este bullet, tal cual:
     ```markdown
     - **Excepción: `/.well-known/security.txt`** (`SecurityTxtController`). Excluye `SetCacheHeaders` con
       `withoutMiddleware` y responde `Cache-Control: no-store`, para que ningún proxy lo sirva después de que vence.
       No va en el sitemap (excepción a «Nuevas URLs públicas»: no es una página indexable). Lo vigila
       `SecurityTxtTest`.
     ```
4. Verde, cada una con `bash $S/verificar.sh security-txt-r3 3 '<cmd>'` → 0:
   - `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Sitio/SecurityTxtController.php`
   - `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests: +24 passed" <<<"$out"`
   - `./vendor/bin/pint --test app/Http/Controllers/Sitio/SecurityTxtController.php routes/sitio.php tests/Feature/Sitio/SecurityTxtTest.php`
   - `<PEST tests/Feature/Sitio>`
   - `<PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>`
   Si `pint --test` sale ≠ 0: `./vendor/bin/pint` (sin `--test`) solo sobre
   `app/Http/Controllers/Sitio/SecurityTxtController.php routes/sitio.php` y repetir la línea `--test`; si el que falla
   es el test literal, `bloqueo.md` con el diff y PARA. Si falla un candado que exige `cache.headers` o sitemap a toda
   ruta del grupo `sitio`: `bloqueo.md` con el nombre del test y PARA, sin tocar el candado.
5. Commit:
   `git -C <wt> -c core.fsmonitor=false commit --only -m "security.txt sale con Cache-Control: no-store y sin la caché pública del grupo sitio, para que ningún proxy lo siga sirviendo después del vencimiento" -- routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php .ai/rules/sitio-publico.md`

## Tarea final

Por `bash $S/verificar.sh security-txt-r3 final '<cmd>'`, una a la vez, → 0:
- `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (nivel de `phpstan.neon`, sin baseline nuevo)
- `<PEST tests/Feature/Sitio tests/Feature/ApiPublica>`
- `<PEST tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/CandadosDeConfiguracionTest.php>`
- `test "$(grep -rlE "getRoutes\(\)" tests | wc -l)" -ge 20 && <PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>`
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer --base origin/develop .`
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep --base origin/develop .`
- `L="$(git log --format=%B origin/develop..HEAD)" && test -n "$L" && ! printf "%s\n" "$L" | grep -qiE "co-authored-by|generated with"`
- `test -z "$(git status --porcelain -- . ":!.superpowers")"`. Si lo único que aparece es
  `resources/js/consola/types/typescript-transformer-manifest.json`, restaurarlo con
  `git -C <wt> checkout -- resources/js/consola/types/typescript-transformer-manifest.json` y repetir; otra cosa → `bloqueo.md` y PARA.

Si un escáner sale 1: un hallazgo en una de las 6 rutas (las 5 de la Tarea 1 y `.ai/rules/sitio-publico.md`) se corrige dentro de ellas y se repite; uno fuera de ellas es
previo: se anota en `bloqueo.md` como «previo» (herramienta, regla, ruta:línea, sin valores) y no detiene la entrega.
Cualquier otro fallo de la Tarea final → `bloqueo.md` con la salida literal y PARA. La suite completa y E2E los corre la CI del PR.

## Fuera de alcance

- Push, PR, CI y merge a develop (los hace el arquitecto).
- Valores reales en producción (`SEGURIDAD_CONTACTO`, `SEGURIDAD_TXT_EXPIRA`, los pone César) y el `curl` posterior al despliegue.
- Firma OpenPGP, alias `/security.txt` en la raíz, página de política de divulgación, Caddy, CSP.

## Crítica opus ronda 1 (10-dic): resolución

Las siete objeciones se aplicaron: (1) `LC_ALL=C sort`; (2) rojo de la Tarea 3 sin `--filter`, exigiendo
`1 failed, 22 passed` y el nombre del test; (3) rojo de PHPStan exige `return.type`; (4) `composer install`
comprobado y árbol sin cambios versionados fuera del merge antes del commit; (5) mensaje del merge en español;
(6) PHPStan focal tras subir Laravel; (7) chequeo de la cadena de `cache.headers` antes de usar `withoutMiddleware`.

## Crítica opus ronda 2 (10-dic): resolución

(1) cero borrados frente a develop en las tres rutas fusionadas; (2) sin marcadores de conflicto antes del commit del
merge; (3) chequeo de la cadena acotado al bloque del grupo `sitio`; (4) test del 404 agregado **como regresión**:
`SetCacheHeaders::handle` sale antes de `setCache` si `! $response->isSuccessful()`, así que hoy ya pasa; por eso el
rojo de la Tarea 3 sigue siendo `1 failed, 23 passed` (solo el del 200) y el verde `24 passed`.

## Crítica opus ronda 3 (10-dic): resolución

(1) `:!.superpowers` en el 3b; (2) los dos literales a reemplazar (y el `use` de Route) se comprueban tras el merge;
(3) `--base` medido con `--help` y citado en el Diagnóstico; (4) `composer install` de vuelta tras todo abort
posterior al install. Recomendación opcional aplicada: exclusión por clase `SetCacheHeaders::class`, sin depender del
texto del grupo (se quitó el chequeo del `awk`).

## Crítica opus ronda 4 (10-dic): resolución

(1) excepción documentada en `.ai/rules/sitio-publico.md` (entra en el commit de la Tarea 3; 6 rutas); (2) PHP medido
(8.4.28; develop exige `^8.4`, no 8.5) y `composer check-platform-reqs` registrado tras el install; (3) respaldo de
Pint en la Tarea 3; (4) `git add` antes del commit (7a/7b); (5) PHPStan focal en la Tarea 3; (6) umbral medido (20 en
develop); (7) ubicación exacta de la ruta tras `sitio.sitemap` y su conteo registrado.

## Crítica opus ronda 5 (10-dic): resolución

(1) anclas de `.ai/rules/sitio-publico.md` comprobadas tras el merge (medido en develop: `Cacheable` 1 vez, `Nuevas
URLs públicas` en `:98`) y el bullet nombra la excepción al sitemap; (2) `tests/Feature/Sitio` y los tests de rutas
corren antes del commit de la Tarea 3; (3) el test del 404 se reemplaza por uno que falla sin `withoutMiddleware`
(`gatherRouteMiddleware` de la ruta no debe traer `SetCacheHeaders`); rojo `2 failed, 22 passed`, verde `24 passed`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las objeciones de la ronda 5 son de robustez (anclas, orden de verificaciones, un test
más discriminante) y se aplicaron literalmente como las propuso el crítico. Se sella con `ARQ_CRITICA_PLAN=0` por el
tope de rondas; el revisor comprueba en el código que las tres quedaron aplicadas.

PLAN_LISTO
