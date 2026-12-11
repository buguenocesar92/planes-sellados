# Plan r4: security.txt — terminar la Tarea 3 del r3 con la exclusión por nombre exacto

Repo `Hefesto-spa/hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-securitytxt` · rama
`feature/security-txt`. Slug anterior: `security-txt-r3` (Tareas 1 y 2 hechas: `b0dfc02`, merge `4a3e8aa`; Tarea 3
bloqueada, ver `security-txt-r3/bloqueo.md`). Este r4 no lo reescribe. **Base de revisión: `b54765348949a159652b707f84ab1b1d2071ad6a`**
(`origin/develop`, ancestro de HEAD tras el merge `4a3e8aa`): la revisión cubre las 6 rutas de security.txt; el
arquitecto la fija en `base.txt` después de sellar. Integración: PR a `develop`, merge normal, sin borrar la rama.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) en el worktree, con `vendor` en laravel/framework v13.46.0:

- `git log --oneline -3` → `4a3e8aa` (merge de develop `b547653`), `b0dfc02` (security.txt), `b547653`.
- **Sin commitear (trabajo de la Tarea 3 del r3, de este mismo carril):** `.ai/rules/sitio-publico.md` (+4, bullet de
  excepción tras «Cacheable»), `SecurityTxtController.php:40` (`'Cache-Control' => 'no-store'`), `routes/sitio.php`
  (`use Illuminate\Http\Middleware\SetCacheHeaders;` en `:13` y `->withoutMiddleware(SetCacheHeaders::class)` en
  `:71`), `tests/Feature/Sitio/SecurityTxtTest.php` (dos tests nuevos al final, `:132-147`).
- **Por qué falla el verde:** `vendor/laravel/framework/src/Illuminate/Routing/Router.php:843-861` (13.46) rechaza un
  middleware excluido solo si el nombre resuelto coincide **exacto** (`in_array($name, $excluded, true)`) o si
  `class_exists($name)` y es subclase. El del grupo llega como
  `Illuminate\Http\Middleware\SetCacheHeaders:public;max_age=300;s_maxage=300;etag`: `class_exists` da false y la
  clase pelada no coincide. El r3 citó `Router.php:877-879` (`explode(':', …)`) de **v13.42**, el vendor anterior al
  merge; en 13.46 eso ya no existe. Pest: `2 failed, 22 passed` (`security-txt-r3/bloqueo.md`).
- **Corrección:** excluir el texto exacto del grupo, `'cache.headers:public;max_age=300;s_maxage=300;etag'`
  (`bootstrap/app.php:152`, bloque `group('sitio', [`); Laravel lo resuelve al mismo nombre y `in_array` coincide. El
  test «la ruta de security.txt no lleva la caché pública del grupo» detecta si ese texto deja de coincidir.
- **Pint:** el test literal del r3 usa `\Illuminate\Http\Middleware\SetCacheHeaders::class` en línea;
  `fully_qualified_strict_types` y `ordered_imports` piden el `use`. Se importa.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: una cadena y un `use`.

## Docker permitido

Solo el `docker exec` que hace `~/.local/state/portal-securitytxt/pest.sh` contra `hefesto-portal-app-mariadb`.
Nunca `docker` directo. La credencial nunca se imprime.

## Reglas para el constructor

- `<wt>` = `/home/cesar/ai-worktrees/hefesto-portal-securitytxt`, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`;
  sin `cd`: `git -C <wt>` y `env -C <wt> bash $S/verificar.sh security-txt-r4 …`.
- `<PEST args>` = `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh --colors=never <args>`.
- Una verificación a la vez, sin segundo plano ni `timeout`. `verificacion.txt` solo lo escribe `verificar.sh`.
- Commit en español, sin atribución a IA, `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Nada de `--no-verify`, `core.hooksPath`, `SKIP*`, `*_OMITIR`, `CARGA_MAX_*`, push, PR, merge, composer, `.env`.
- Solo se tocan `routes/sitio.php`, `tests/Feature/Sitio/SecurityTxtTest.php` y `.ai/rules/sitio-publico.md` (más el
  controlador, que ya está bien y no cambia). Un bloque «Antes» que no aparezca literal una sola vez → `bloqueo.md` y PARA.
- La sangría de lista (5 espacios) de los bloques Antes/Después no es parte del texto: en `routes/sitio.php` y en
  `.ai/rules/sitio-publico.md` las líneas empiezan en la columna 0 (las de continuación del bullet, con 2 espacios) y
  en el test el `expect` va con 4 espacios.

## Tarea 1: exclusión por nombre exacto, test importado y commit

1. Estado de partida, cada uno con `bash $S/verificar.sh security-txt-r4 1 '<cmd>'` → 0:
   - `test "$(git status --porcelain -- . ":!.superpowers" | LC_ALL=C sort | tr "\n" "|")" = " M .ai/rules/sitio-publico.md| M app/Http/Controllers/Sitio/SecurityTxtController.php| M routes/sitio.php| M tests/Feature/Sitio/SecurityTxtTest.php|"`
   - `awk "/group\\('\''sitio'\''/,/\\]\\);/" bootstrap/app.php | grep -qF "cache.headers:public;max_age=300;s_maxage=300;etag"`
     (el texto sigue en el bloque del grupo `sitio`; si falla, `bloqueo.md` y PARA)
2. Test primero:
   - `tests/Feature/Sitio/SecurityTxtTest.php`: insertar, inmediatamente antes de `use Illuminate\Support\Carbon;`
     (línea 3), estas dos líneas (la de Carbon **se conserva**):
     ```php
     use App\Http\Middleware\CabecerasDeEndurecimiento;
     use Illuminate\Http\Middleware\SetCacheHeaders;
     ```
     y reemplazar

     Antes:
     ```php
         expect(app('router')->gatherRouteMiddleware($ruta))
             ->each->not->toStartWith(\Illuminate\Http\Middleware\SetCacheHeaders::class);
     ```
     Después (la ruta conserva el resto del grupo `sitio`, CSP y endurecimiento incluidos):
     ```php
         $middleware = app('router')->gatherRouteMiddleware($ruta);

         expect($middleware)->toContain(CabecerasDeEndurecimiento::class)
             ->and($middleware)->each->not->toStartWith(SetCacheHeaders::class);
     ```
3. Rojo con su motivo, ya con el test final (verificación normal, el comando devuelve 0 solo si fallan exactamente los dos tests nuevos):
   `bash $S/verificar.sh security-txt-r4 1 'out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -ne 0 ] && grep -qE "Tests: +2 failed, 22 passed" <<<"$out" && grep -q "no deja security.txt en ninguna caché compartida" <<<"$out" && grep -q "no lleva la caché pública del grupo" <<<"$out"'`
4. Código:
   - `routes/sitio.php`: borrar la línea `use Illuminate\Http\Middleware\SetCacheHeaders;` y reemplazar

     Antes:
     ```php
     // Sin la caché pública del grupo: tras el vencimiento ningún proxy debe seguir sirviéndolo.
     Route::get('/.well-known/security.txt', SecurityTxtController::class)
         ->withoutMiddleware(SetCacheHeaders::class)
         ->name('sitio.security_txt');
     ```
     Después:
     ```php
     // Sin la caché pública del grupo: tras el vencimiento ningún proxy debe seguir sirviéndolo. El texto es el mismo
     // de bootstrap/app.php (grupo «sitio»): Laravel excluye por nombre exacto, con sus parámetros.
     Route::get('/.well-known/security.txt', SecurityTxtController::class)
         ->withoutMiddleware('cache.headers:public;max_age=300;s_maxage=300;etag')
         ->name('sitio.security_txt');
     ```
   - `.ai/rules/sitio-publico.md`: reemplazar

     Antes:
     ```markdown
     - **Excepción: `/.well-known/security.txt`** (`SecurityTxtController`). Excluye `SetCacheHeaders` con
       `withoutMiddleware` y responde `Cache-Control: no-store`, para que ningún proxy lo sirva después de que vence.
     ```
     Después:
     ```markdown
     - **Excepción: `/.well-known/security.txt`** (`SecurityTxtController`). Excluye el `cache.headers` del grupo con
       `withoutMiddleware` (el mismo texto, con sus parámetros: Laravel excluye por nombre exacto) y responde
       `Cache-Control: no-store`, para que ningún proxy lo sirva después de que vence.
     ```
5. Verde, cada uno con `bash $S/verificar.sh security-txt-r4 1 '<cmd>'` → 0, en orden:
   - `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests: +24 passed" <<<"$out"`
   - `./vendor/bin/pint --test app/Http/Controllers/Sitio/SecurityTxtController.php routes/sitio.php tests/Feature/Sitio/SecurityTxtTest.php`
   - `<PEST tests/Feature/Sitio>`
   - `<PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>`
   - `! grep -n "SetCacheHeaders" routes/sitio.php`
   Si `pint --test` falla: `./vendor/bin/pint routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php`
   (solo formato) y repetir `pint --test` y el Pest focal; si el segundo `pint --test` no sale 0, o el focal deja de dar «24 passed»: `bloqueo.md` y PARA. Si falla un candado que exige `cache.headers` o
   sitemap a toda ruta del grupo `sitio`: `bloqueo.md` con el nombre del test y PARA, sin tocar el candado.
6. Commit:
   `git -C <wt> -c core.fsmonitor=false commit --only -m "security.txt sale con Cache-Control: no-store y sin la caché pública del grupo sitio, para que ningún proxy lo siga sirviendo después del vencimiento" -- routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php .ai/rules/sitio-publico.md`

## Tarea final

Por `bash $S/verificar.sh security-txt-r4 final '<cmd>'`, una a la vez, → 0:
- `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (nivel de `phpstan.neon`, sin baseline nuevo)
- `<PEST tests/Feature/Sitio tests/Feature/ApiPublica>`
- `<PEST tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/CandadosDeConfiguracionTest.php>`
- `test "$(grep -rlE "getRoutes\(\)" tests | wc -l)" -ge 20 && <PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>`
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer --base b54765348949a159652b707f84ab1b1d2071ad6a .`
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep --base b54765348949a159652b707f84ab1b1d2071ad6a .`
- `L="$(git log --format=%B b54765348949a159652b707f84ab1b1d2071ad6a..HEAD)" && test -n "$L" && ! printf "%s\n" "$L" | grep -qiE "co-authored-by|generated with"`
- `test -z "$(git status --porcelain -- . ":!.superpowers")"`. Si lo único que aparece es
  `resources/js/consola/types/typescript-transformer-manifest.json`, restaurarlo con
  `git -C <wt> checkout -- resources/js/consola/types/typescript-transformer-manifest.json` y repetir; otra cosa → `bloqueo.md` y PARA.

Si un escáner sale 1: un hallazgo en una de las 6 rutas (las 5 de la Tarea 1 y `.ai/rules/sitio-publico.md`) se corrige dentro de ellas y se repite; uno fuera de ellas es
previo: se anota en `bloqueo.md` como «previo» (herramienta, regla, ruta:línea, sin valores) y no detiene la entrega.
Cualquier otro fallo de la Tarea final → `bloqueo.md` con la salida literal y PARA. La suite completa y E2E los corre la CI del PR.
## Fuera de alcance

- Push, PR, CI y merge a develop (arquitecto). Valores reales en producción (los pone César) y el `curl` posterior.
- Un middleware propio que no dependa del texto del grupo: el test de la ruta detecta el desfase; si se quiere, va aparte.
- Firma OpenPGP, alias `/security.txt`, Caddy, CSP.

## Crítica opus ronda 1 (10-dic): resolución

(1) escáneres y control de mensajes contra la base fija `b5476534…`, no contra `origin/develop`; (2) el test de la ruta
exige además `CabecerasDeEndurecimiento` (la ruta sigue en el grupo `sitio`; `bootstrap/app.php` lo lista como clase
sin parámetros); (3) Pint permitido también sobre el test (solo formato), con el Pest focal como guarda.

## Crítica opus ronda 2 (10-dic): resolución

(1) imports: se insertan dos líneas antes de Carbon, que se conserva; (2) el test se edita primero y el rojo corre
sobre su versión final; (3) se quita el PHPStan focal de la Tarea 1 (`phpstan.neon` analiza `app` y `tools`, no
`routes/` ni `tests/`; el controlador no cambia): queda el PHPStan completo de la Tarea final; (4) sangría aclarada en
las reglas; (5) segundo `pint --test` ≠ 0 → `bloqueo.md`.

PLAN_LISTO
