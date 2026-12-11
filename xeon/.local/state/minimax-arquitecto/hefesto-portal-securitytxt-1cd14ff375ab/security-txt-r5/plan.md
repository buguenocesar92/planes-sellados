# Plan r5: security.txt — commit del r4 con el candado de rutas sin el test que necesita la red Docker

Repo `Hefesto-spa/hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-securitytxt` · rama
`feature/security-txt`. Slugs anteriores: `security-txt-r4` (código aplicado y en verde salvo un test de entorno, ver su `bloqueo.md`) y `security-txt-r3` (Tareas 1 y 2 hechas: `b0dfc02`, merge `4a3e8aa`; Tarea 3
bloqueada, ver `security-txt-r3/bloqueo.md`). Este r5 no reescribe el r4 ni el r3. **Base de revisión: `b54765348949a159652b707f84ab1b1d2071ad6a`**
(`origin/develop`, ancestro de HEAD tras el merge `4a3e8aa`): la revisión cubre las 6 rutas de security.txt; el
arquitecto la fija en `base.txt` después de sellar. Integración: PR a `develop`, merge normal, sin borrar la rama.

## Datos de cliente: no

## Diagnóstico (histórico, del r4: describe el árbol ANTES de aplicar el código del r4; el estado actual está en «Diagnóstico r5»)

Medido en el r4 (10-dic), con `vendor` en laravel/framework v13.46.0:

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
  sin `cd`: `git -C <wt>` y `env -C <wt> bash $S/verificar.sh security-txt-r5 …`.
- `<PEST args>` = `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh --colors=never <args>`.
- Una verificación a la vez, sin segundo plano ni `timeout`. `verificacion.txt` solo lo escribe `verificar.sh`.
- Commit en español, sin atribución a IA, `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Nada de `--no-verify`, `core.hooksPath`, `SKIP*`, `*_OMITIR`, `CARGA_MAX_*`, push, PR, merge, composer, `.env`.
- Solo se tocan `routes/sitio.php`, `tests/Feature/Sitio/SecurityTxtTest.php` y `.ai/rules/sitio-publico.md` (más el
  controlador, que ya está bien y no cambia). Un bloque «Antes» que no aparezca literal una sola vez → `bloqueo.md` y PARA.
- La sangría de lista (5 espacios) de los bloques Antes/Después no es parte del texto: en `routes/sitio.php` y en
  `.ai/rules/sitio-publico.md` las líneas empiezan en la columna 0 (las de continuación del bullet, con 2 espacios) y
  en el test el `expect` va con 4 espacios.

## Diagnóstico r5 (medido hoy)

- El código del r4 está aplicado en el árbol, sin commit (`git status`: las 4 rutas del r4). En
  `security-txt-r4/verificacion.txt` quedaron en verde: rojo con motivo (`2 failed, 22 passed`), focal `24 passed`,
  `pint --test`, `tests/Feature/Sitio` (128 passed) y `! grep SetCacheHeaders routes/sitio.php`.
- Lo único rojo: `<PEST $(grep -rlE "getRoutes\(\)" tests …)>` → `3 failed, 310 passed`, los tres en
  `tests/Feature/App/MiSistemaTest.php` (`:42`, `:77`, `:87`, «Property [sistema.tenant.estado] does not exist»).
  Causa de entorno: `phpunit.xml:57` fija `REGISTRY_HOST=registry-test`, que solo resuelve dentro de la red Docker del
  stack, y `pest.sh` corre en el host. Ese test no depende del diff (no toca `App/MiSistema*` ni el registro) y falla
  igual corrido solo. **Decisión del arquitecto:** en local se corre el candado de rutas sin `MiSistemaTest`; ese test
  lo corre la CI del PR (con el stack). Sin el test: `304 passed` medido por el constructor del r4.

## Tarea 1: verificar el código del r4 y commitearlo

1. Estado de partida, cada uno con `bash $S/verificar.sh security-txt-r5 1 '<cmd>'` → 0:
   - `test "$(git status --porcelain -- . ":!.superpowers" | LC_ALL=C sort | tr "\n" "|")" = " M .ai/rules/sitio-publico.md| M app/Http/Controllers/Sitio/SecurityTxtController.php| M routes/sitio.php| M tests/Feature/Sitio/SecurityTxtTest.php|"`
   - `grep -qF -e "->withoutMiddleware('\''cache.headers:public;max_age=300;s_maxage=300;etag'\'')" routes/sitio.php && grep -qF "toContain(CabecerasDeEndurecimiento::class)" tests/Feature/Sitio/SecurityTxtTest.php`
   (el rojo con motivo de estos tests ya está en `security-txt-r4/verificacion.txt`; no se toca código en este slug).
2. Verde, cada uno con `bash $S/verificar.sh security-txt-r5 1 '<cmd>'` → 0, en orden:
   - `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests: +24 passed" <<<"$out"`
   - `./vendor/bin/pint --test app/Http/Controllers/Sitio/SecurityTxtController.php routes/sitio.php tests/Feature/Sitio/SecurityTxtTest.php`
   - `<PEST tests/Feature/Sitio>`
   - `<PEST $(grep -rlE "getRoutes\(\)" tests | grep -vxF tests/Feature/App/MiSistemaTest.php | LC_ALL=C sort)>`
   - `! grep -n "SetCacheHeaders" routes/sitio.php`
   Si `pint --test` falla: `./vendor/bin/pint routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php`
   (solo formato) y repetir `pint --test` y el Pest focal; si el segundo `pint --test` no sale 0, o el focal deja de dar «24 passed»: `bloqueo.md` y PARA. Si falla un candado que exige `cache.headers` o
   sitemap a toda ruta del grupo `sitio`: `bloqueo.md` con el nombre del test y PARA, sin tocar el candado.
3. Commit:
   `git -C <wt> -c core.fsmonitor=false commit --only -m "security.txt sale con Cache-Control: no-store y sin la caché pública del grupo sitio, para que ningún proxy lo siga sirviendo después del vencimiento" -- routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php .ai/rules/sitio-publico.md`

## Tarea final

Por `bash $S/verificar.sh security-txt-r5 final '<cmd>'`, una a la vez, → 0:
- `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (nivel de `phpstan.neon`, sin baseline nuevo)
- `<PEST tests/Feature/Sitio tests/Feature/ApiPublica>`
- `<PEST tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/CandadosDeConfiguracionTest.php>`
- `test "$(grep -rlE "getRoutes\(\)" tests | wc -l)" -ge 20 && <PEST $(grep -rlE "getRoutes\(\)" tests | grep -vxF tests/Feature/App/MiSistemaTest.php | LC_ALL=C sort)>` (`MiSistemaTest` necesita `registry-test` de la red Docker: lo corre la CI)
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer --base b54765348949a159652b707f84ab1b1d2071ad6a .`
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep --base b54765348949a159652b707f84ab1b1d2071ad6a .`
- `L="$(git log --format=%B b54765348949a159652b707f84ab1b1d2071ad6a..HEAD)" && test -n "$L" && ! printf "%s\n" "$L" | grep -qiE "co-authored-by|generated with"`
- Primero, fuera de `verificar.sh`: `git -C <wt> diff --quiet -- resources/js/consola/types/typescript-transformer-manifest.json || git -C <wt> checkout -- resources/js/consola/types/typescript-transformer-manifest.json`
  (lo regenera alguna suite); luego, un solo `test -z "$(git status --porcelain -- . ":!.superpowers")"`. Si sale ≠ 0 → `bloqueo.md` y PARA.

Las rutas de este trabajo (`git diff --name-only b547653..HEAD` tras el commit): `.ai/rules/sitio-publico.md`,
`.env.example`, `app/Http/Controllers/Sitio/SecurityTxtController.php`, `config/sitio.php`, `routes/sitio.php`,
`tests/Feature/Sitio/SecurityTxtTest.php`. Si un escáner sale 1 con un hallazgo alto en una de ellas: `bloqueo.md` con
el hallazgo y PARA (el arreglo va en un slug nuevo; este no edita código). Un hallazgo fuera de ellas es previo: se
anota en `bloqueo.md` como «previo» (herramienta, regla, ruta:línea, sin valores) y no detiene la entrega.
Un fallo de `tests/Feature/ApiPublica` o de los `Candados*Test.php` por entorno del host —`RegistroNoDisponible`,
«Property [sistema.tenant.*] does not exist» o falta de `qpdf`— se anota en `bloqueo.md` como «entorno» con
archivo:línea y no detiene la entrega (lo cubre la CI). Cualquier otro fallo → `bloqueo.md` con la salida literal y PARA.
## Fuera de alcance

- Push, PR, CI y merge a develop (arquitecto). El merge a `develop` solo con la CI del PR en verde sobre su commit
  (incluye `tests/Feature/App/MiSistemaTest.php` contra `registry-test`). Valores reales en producción (los pone César) y el `curl` posterior.
- Un middleware propio que no dependa del texto del grupo: el test de la ruta detecta el desfase; si se quiere, va aparte.
- Firma OpenPGP, alias `/security.txt`, Caddy, CSP.

## Crítica opus ronda 1 (10-dic): resolución

(1) las 6 rutas listadas; un hallazgo alto en ellas → `bloqueo.md` (este slug no edita código), así no hay choque con
las reglas; (2) por lo mismo no hace falta un commit de corrección; (3) merge solo con CI del PR en verde; (4) el
manifiesto se restaura antes, fuera de `verificar.sh`, y se registra un solo `test -z`; (5) texto viejo marcado como
histórico, «r5 no reescribe», y regla de fallos de entorno para ApiPublica/Candados.

PLAN_LISTO
