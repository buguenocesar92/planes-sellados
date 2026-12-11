# Plan `inv-composer-org`: los paquetes municipales se bajan de la organización nueva

Zona sensible: dependencias y CI. Decisión de Brain del 3-dic: va PRIMERO, antes de #14/#15/#16. Rama
`bugfix/dev-68-composer-org` desde `graneros/develop`.

## Diagnóstico

- La organización `muni-graneros` se transfirió a `Graneros-Municipalidad` el 2-dic.
- `composer.json:108`, `:113`, `:118` y `:123` (bloque `repositories`) siguen apuntando a
  `https://github.com/muni-graneros/laravel-muni-{mfa,shared,ui,candados}.git`.
- `composer.lock` repite el dueño viejo solo en `source.url` y `dist.url` (`https://api.github.com/repos/muni-graneros/…`)
  de los cuatro paquetes (`:5251-5262`, `:5338-5349`, `:5426-5437`, `:14995-15006`). No tienen bloque `support` y su
  `shasum` está vacío.
- El job de Consola («TypeScript + Vitest + build») instala desde cero y muere con un 404 al bajar esos paquetes. «Pint +
  Pest» pasa solo porque restaura `vendor/` del caché.
- seguridad-graneros hizo el mismo cambio en su `develop` (commit `58f7572c`): URLs a `Graneros-Municipalidad`, mismas
  versiones y mismas referencias de commit, y `content-hash` recalculado. Ahí funciona junto con su token rotado.
- **Los nombres de paquete NO cambian.** `muni-graneros/laravel-muni-*` es el *vendor* de Composer (`composer.json:26-28`,
  `:48`, y los `name`/`require` del lock). Solo cambian las URLs.

## Datos de cliente: no

Solo toca `composer.json`, `composer.lock` y un test. No lee ni envía datos de personas.

## Patrones de diseño (Refactoring Guru)

No aplica: es un cambio de configuración de dependencias, sin código de aplicación.

## Tarea 1: URLs de los repositorios VCS en la organización nueva

Archivos: `tests/Feature/RepositoriosDeComposerTest.php` (nuevo), `composer.json`, `composer.lock`.

1. **Test primero, en rojo.** `tests/Feature/RepositoriosDeComposerTest.php`, con Pest, leyendo con `json_decode(…, true,
   512, JSON_THROW_ON_ERROR)`:
   - **composer.json:** los cuatro repositorios `laravel-muni-mfa`, `muni-shared`, `muni-ui` y `muni-candados` existen y
     su `url` es exactamente `https://github.com/Graneros-Municipalidad/<repo>.git`, con `<repo>` en
     `laravel-muni-mfa`, `laravel-muni-shared`, `laravel-muni-ui` y `laravel-muni-candados`.
   - **composer.lock**, con un mapa exacto `name → [repo, reference]`:
     - `muni-graneros/laravel-muni-mfa` → `laravel-muni-mfa`, `492e83183c60a899951a84ef06fc33e3e9a54931`;
     - `muni-graneros/laravel-muni-shared` → `laravel-muni-shared`, `02be35e470e910986c41920359a826d24710df82`;
     - `muni-graneros/laravel-muni-ui` → `laravel-muni-ui`, `30245c5ecccbc9821c40b866aaf1a4134d43de92`;
     - `muni-graneros/laravel-muni-candados` → `laravel-muni-candados`, `64eee8f481fdd50f2f6032825bfd42cd27184447`.

     Para cada uno, buscado en `packages` y `packages-dev`:
     - `source.url === "https://github.com/Graneros-Municipalidad/<repo>.git"`;
     - `source.reference === <reference>`;
     - `dist.url === "https://api.github.com/repos/Graneros-Municipalidad/<repo>/zipball/<reference>"`;
     - `dist.reference === <reference>`.

     Además, hay exactamente 4 paquetes cuyo `name` empieza por `muni-graneros/laravel-muni-` (`toHaveCount(4)`).
   - **Ningún archivo apunta al dueño viejo:** ni `composer.json` ni `composer.lock` contienen `github.com/muni-graneros/`
     ni `api.github.com/repos/muni-graneros/` (`str_contains`, en minúsculas con `strtolower`).
   - **El lock sigue al día** (comprobado por el arquitecto: con las URLs nuevas en `composer.json` y el lock viejo,
     `composer validate` sin red dice «The lock file is not up to date»). El test corre
     `Illuminate\Support\Facades\Process` (con `use` explícito):
     `Process::env(['COMPOSER_DISABLE_NETWORK' => '1'])->path(base_path())->run(['composer', 'validate', '--no-check-publish', '--no-check-all', '--strict'])`.
     Exige `successful()` y que `output().errorOutput()` no contenga `not up to date`.
2. **El cambio.**
   - En `composer.json:108`, `:113`, `:118`, `:123`: `https://github.com/muni-graneros/` → `https://github.com/Graneros-Municipalidad/`.
   - En `composer.lock`, solo en las URLs: `https://github.com/muni-graneros/` → `https://github.com/Graneros-Municipalidad/`
     y `https://api.github.com/repos/muni-graneros/` → `https://api.github.com/repos/Graneros-Municipalidad/`.
     **No toques** `name`, `require`, `reference`, versiones ni el resto del lock.
   - Recalcula `content-hash` sin red, con el Composer instalado:
     ```bash
     cp /usr/local/bin/composer "$TMPDIR/composer.phar"
     php -r 'require "phar://'"$TMPDIR"'/composer.phar/vendor/autoload.php"; echo Composer\Package\Locker::getContentHash(file_get_contents("composer.json")), "\n";'
     ```
     y escribe ese valor en `"content-hash"` del lock. **Prohibido** `composer update`, `composer install` y
     `composer require`: piden la red y el token, y pueden mover versiones.
   - Comprobación, con el test ya en el índice: `git add -- tests/Feature/RepositoriosDeComposerTest.php composer.json
     composer.lock` y `git diff --cached --stat` muestra solo esos tres. En el lock, el diff solo tiene claves `"url"` y
     `"content-hash"`: `git diff --cached composer.lock | grep '^[-+] ' | grep -v -E '^[-+] *"(url|content-hash)": '`
     tiene que salir vacío.

Commit único: `git commit --only -m '<mensaje en español con el porqué>' -- tests/Feature/RepositoriosDeComposerTest.php composer.json composer.lock`.

## Verificación (sin Docker, solo el test puntual)

```bash
bash $S/verificar.sh inv-composer-org 1 --rojo '~/bin/carga-segura inv-composer -- /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh tests/Feature/RepositoriosDeComposerTest.php'
bash $S/verificar.sh inv-composer-org 1 '~/bin/carga-segura inv-composer -- /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh tests/Feature/RepositoriosDeComposerTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/VersionDelPaqueteCompartidoTest.php tests/Feature/MfaDelPaqueteTest.php'
# Antes del final: ./vendor/bin/pint --dirty --format agent (corrige; commit si cambió algo).
bash $S/verificar.sh inv-composer-org final '~/bin/carga-segura inv-composer -- bash -c "./vendor/bin/pint --test tests/Feature/RepositoriosDeComposerTest.php && COMPOSER_DISABLE_NETWORK=1 composer validate --no-check-publish --no-check-all --strict"'
```

Verificación del PR (la corre el arquitecto): `gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros`,
con todo en pass/skipping y headRefOid = HEAD, y además el job «TypeScript + Vitest + build» (`consola.yml`, que instala
desde cero, `:104-113`) en **success**, nunca skipping: es la única prueba de que los cuatro artefactos se bajan de la
organización nueva. Si el 404 sigue con las URLs nuevas, el problema es el token de la
organización (`COMPOSER_GH_TOKEN`), que solo puede cargar César.

Reglas: sin Docker, sin red para Composer, sin suites completas, **sin push**, sin `skip`. `verificacion.txt` es de solo
anexar. `vendor/` está enlazado con enlaces duros: no edites nada dentro. La base de test se comparte con otros carriles:
no corras Pest en paralelo. No toques ningún archivo fuera de los tres de la Tarea 1.

## Fuera de alcance

- Los nombres de paquete `muni-graneros/laravel-muni-*` (vendor de Composer): no cambian.
- El secreto `COMPOSER_GH_TOKEN` y cualquier workflow (`ci.yml`, `consola.yml`): nada de cachés ni de cambios de
  autenticación.
- La imagen base `ghcr.io/muni-graneros/muni-php-runtime` (carril GHCR).
- Rebasar #14/#15/#16: lo hace el arquitecto cuando esto entre en develop.

## Crítica de Codex (3-dic, otra casa)

`agy` (Gemini) sin sesión. Codex criticó en solo lectura (`codex exec -s read-only`). Veredicto literal:
`CRITICA: OBJECIONES`, 7 puntos; texto completo en `critica-codex.md`. Incorporados los 7. Se sella con
`ARQ_CRITICA_PLAN=0` por la regla de Brain del 3-dic: «agy sin sesión, crítica de Codex registrada». Cuando Gemini
vuelva y el carril siga abierto, se repite la crítica con Gemini.

PLAN_LISTO
