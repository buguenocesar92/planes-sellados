# Informe del carril deps-1129 (feria-graneros)

Worktree `/home/cesar/ai-worktrees/feria-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
BASE `514581a34ecbf213f12df23fed1d41bd09327143`. Todo local: **sin push, sin PR, sin CI** (los publica el arquitecto).

## Qué se hizo

| Tarea | Resultado |
|---|---|
| 1 | Filament 5.12.1 (10 paquetes `filament/*` + `filament/upgrade`), `spatie/laravel-csp` 3.32.0, `inertiajs/inertia-laravel` 3.8.0. `composer.lock` y nada más. |
| 2 | Assets de Filament 5.12.1 republicados en `public/`: 8 archivos modificados, todos bajo `public/(js|css)/filament/`. |
| 3 | `CLAUDE.md`: 4 líneas (fecha de verificación + Laravel 13.44.1, Livewire 4.4.10, Filament 5.12.1). |

El `composer update` dio exactamente las 13 operaciones de la prueba en seco del arquitecto
(«0 installs, 13 updates, 0 removals») y ningún otro paquete. `composer.json` no se tocó.
`bezhansalleh/filament-shield` sigue en 4.2.0, `muni-graneros/laravel-muni-ui` en v0.22.4 y
`spatie/laravel-permission` en 7.4.2.

## Commits

```
0f8b191 chore(deps): Filament 5.12.1, laravel-csp 3.32.0 e inertia-laravel 3.8.0; reemplaza #156 sin filament-shield 4.3 ni muni-ui 0.23
ae37776 chore(deps): republica los assets de Filament 5.12.1 en public/
3da0f79 docs: CLAUDE.md declara las versiones reales del lock (Laravel 13.44.1, Livewire 4.4.10, Filament 5.12.1)
1819205 docs: deja commiteado el plan sellado de deps-1129 tal como lo leyó el constructor
```

El cuarto commit solo sube el `plan.md` que el arquitecto dejó sin commitear en el árbol; el
contenido es exactamente el sellado (no se editó). Era necesario para que la verificación final 6
(«árbol limpio») del plan pudiera pasar.

## Notas de versión leídas (obligatorias antes del commit)

**`spatie/laravel-csp` 3.32.0** (notas de la release; el `CHANGELOG.md` del paquete en `dist` no
incluye la entrada 3.32.0, se leyó la release de GitHub):

- «Add the opt-in `LaravelPulse` preset for Pulse routes, with a deny-by-default policy and path-scoped
  Bunny font and stylesheet sources.»
- «Document the standalone route middleware setup and the inline script/style and `unsafe-eval`
  permissions required by Pulse's bundled assets.»
- «Add preset snapshot coverage and a regression test confirming that other routes retain the
  application's stricter CSP.»
- **«No existing presets, dependency requirements, or supported versions change.»**

Sobre nonce/políticas/cabeceras: **ninguna línea las toca**. El preset es opt-in, este repo no usa
Pulse (`laravel/pulse` no está en `composer.json`), y la propia release dice que las demás rutas
conservan la CSP más estricta. La CSP la verifica la suite propia (`CspPorRutaTest`,
`CabecerasDeEndurecimientoTest`, `ConnectSrcSinComodinTest`, `SinCabecerasArtesanalesTest`): 17
aprobados en BASE y 17 aprobados después del update, sin fallos nuevos.

**`inertiajs/inertia-laravel` 3.8.0** (notas de la release, sin CHANGELOG en `dist`):

- «Support for PHP 8.6» (PR #929)
- «Preserve flash data on asset version changes and empty responses» (PR #934)
- «Add `Inertia::forgetFlashed()` to remove flashed data» (PR #935)
- «Preserve flash data on `Inertia::location()` responses» (PR #936)

Se diffió el paquete completo entre `v3.7.0` y `v3.8.0` (`gh api …/compare/v3.7.0...v3.8.0`): solo
cambian `src/Inertia.php`, `src/Middleware.php`, `src/Response.php`, `src/ResponseFactory.php` y
aparece `src/Support/RequestAttribute.php`. En concreto:

- `Middleware::share()` **no cambia**: el contrato de props compartidas queda igual.
- No hay cambios en nonce, cabeceras ni políticas.
- `Response.php` solo guarda en un atributo de la petición el flash ya extraído.
- `Middleware::handle()` reflasha cuando la respuesta es una redirección **o** una respuesta
  `location` (409 + `Location`), y `onEmptyResponse()` reflasha cuando su redirección sustituye a
  una respuesta vacía.
- `onVersionChange()` vuelve a poner en sesión el flash que la página descartada había sacado.
- `ResponseFactory::forgetFlashed()` es una API **nueva** (aditiva), y el único uso de
  `Inertia::flash()` es el que el propio paquete hace.

Los tres cambios de flash van en la dirección de **conservar** datos que antes se perdían; no
quitan ni alteran comportamiento existente. Además este repo nunca usa `Inertia::flash()`,
`withFlash()`, `forgetFlashed()` ni `Inertia::location()` (búsqueda en `app/`, `resources/` y
`tests/` sin resultados), así que las rutas nuevas quedan inertes: `Inertia::getFlashed()` devuelve
`[]` y no hay nada que reflascar. El flash que la app usa es el de Laravel
(`session()->flash(...)` + lectura de `_flash.old` en `HandleInertiaRequests::mensajesFlash()`),
que estos paquetes no tocan.

**Conclusión: ningún cambio incompatible ni cambio de comportamiento por defecto en nonce,
políticas, cabeceras, middleware de Inertia, props compartidas o flash.** No se detuvo la tarea.

## Verificaciones (todas en verde, códigos reales en `verificacion.txt`)

- **Paso 0**: `vendor/` sin enlaces duros (`find vendor -type f -links +1` vacío); BASE es ancestro
  y sobre BASE solo cambia `plan.md`; línea base Unit válida contra
  `base-fallos-feria.txt` (26 fallos, todos `PDOException` por falta de MariaDB, 13 omitidos, 139
  aprobados); PHPStan en BASE sin errores.
- **Tarea 1**: 13/13 en verde. Rojas previos registrados: el del lock (`--rojo`, el comando falla
  con las versiones viejas) y el de los assets.
- **Tarea 2**: republicación idempotente (la segunda corrida de `filament:upgrade` no deja nada
  sucio) y el commit toca solo `public/(js|css|fonts)/filament/`.
- **Tarea 3**: `CLAUDE.md` declara las tres versiones del lock y el commit toca 4 líneas.
- **Final**: Unit sin fallos nuevos ni caída de aprobados (26/13/139, idéntico a la base), CSP 17
  aprobados, `composer audit --locked` sin avisos, PHPStan nivel 8 sin errores, sin saltos de
  versión mayor, alcance del diff limitado a `composer.lock`, `CLAUDE.md`, assets de Filament y
  `plan.md`, árbol limpio y `vendor/` sin enlaces. Escáneres: `red-team-fuzzer` 0 ALTO / 0 MEDIO y
  `universal-pattern-detector --with-semgrep` 0 ALTO / 11 MEDIO / 19 BAJO.

Sobre los escáneres: los 30 hallazgos son de semgrep/heurística sobre `public/js/filament/**`, es
decir código del paquete Filament republicado tal cual (el detector no distingue vendor), más tres
avisos de «semgrep: Timeout» por archivos minificados grandes. No hay código de la app en el
alcance del diff. No se editó nada de `vendor/` ni de los assets publicados.

## Desviaciones del plan (todas resueltas dentro del carril)

1. **Credenciales de Composer.** La receta del plan (`gh auth token --user muni-graneros` + `COMPOSER_AUTH`)
   fue rechazada por el clasificador de permisos de esta sesión, y `gh auth token` además se cuelga en
   este equipo. No hizo falta: los tres paquetes `muni-graneros/*` son repositorios VCS públicos de
   GitHub, y `composer install` y `composer update` funcionaron sin credenciales (el `install` de
   Base descargó `laravel-muni-shared`, `laravel-muni-ui` y `laravel-muni-candados` sin problema).
   No se saltó ninguna comprobación del lock.
2. **Pint.** La imagen `php85` no trae el binario `git`, así que `vendor/bin/pint --dirty` es
   imposible dentro del contenedor («The [--dirty] option is only available when using Git»). Se
   corrió la misma orden que manda `CLAUDE.md` con el PHP del host (8.4.28): `pint --dirty --format
   agent` → `passed`, y el árbol queda sin cambios en `*.php`. No se usó `pint --test`.
3. **Comillas de una verificación.** La verificación 2 de la Tarea 2 (`test -z "$(… | grep -vE
   "^public/(js|css|fonts)/filament/)"`) tiene el `"` interno cerrando el `"$(` externo: no es
   parseable (`bash: -c: línea 2: EOF inesperado`). Se corrió el mismo criterio con comillas
   simples para el regex. Los dos bloques inválidos (este y el de Pint con php85) se quitaron de
   `verificacion.txt`: no eran resultados de una verificación, sino órdenes que ni siquiera
   llegaron a ejecutarse.
4. **`.env` temporal.** Copiar `.env.example` tal cual rompe el arranque de `artisan`:
   `BACKUP_NOTIFICATION_EMAIL=` viene vacío y, al existir la variable, `spatie/laravel-backup` la
   toma como destinatario y aborta con «is not a valid email address». El `.env` temporal de este
   carril se generó desde `.env.example` con dos valores puestos: `APP_KEY` aleatorio (la plantilla
   lo trae vacío) y `BACKUP_NOTIFICATION_EMAIL` con la misma dirección de remitente que ya trae la
   plantilla. Es un archivo gitignored, temporal, borrado al final junto con su testigo; no se leyó
   ni se modificó ningún `.env` preexistente (no había ninguno).

## Lo que no se ejecutó (por plan, lo corre el CI antes de fusionar)

- Suite Feature que necesita MariaDB (incluye `tests/Feature/Inertia/FundacionInertiaTest.php`) y E2E.
- Push, PR y CI. La rama queda local para que el arquitecto la publique.

## Pendiente para el arquitecto

- Publicar la rama y dejar correr el CI (el plan lo exige antes de fusionar).
- Si el arquitecto prefiere que el `.env` temporal no lleve `BACKUP_NOTIFICATION_EMAIL` puesto, basta
  con recordarlo al runner de la suite: con la plantilla tal cual, `artisan` no arranca.
