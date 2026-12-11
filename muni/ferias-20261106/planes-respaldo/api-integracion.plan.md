# Plan: integrar `origin/develop` en la rama Sanctum/catálogo de ferias-api sin perder producción

Worktree: `/home/cesar/Dev/muni/.worktrees/api-integracion-20261106`, rama `feature/claude-api-integracion-20261106`
(nace en `742987a`, la punta de `bugfix/minimax-strix-2026-10-27`). La PR irá a `develop`.

Instrucciones al constructor:
- Antes de tocar: `git status` y `git log --oneline -3`. No toques otros worktrees.
- PHP **8.5** obligatorio. Tests: `bash tools/dev/test-aislado.sh integracion <rutas>`; si falla por infraestructura,
  el `docker run` de `docs/HANDOFF-CONTEXTO-COMPLETO-2026-11-06.md` §13 montando ESTE worktree.
- Registra cada verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-integracion <N|final> [--rojo] '<comando>'`.
- Commits en español, sin atribución a IA, con `git commit --only -- <rutas>` (salvo el commit de merge, que es `git commit` normal tras `git add` de los archivos resueltos).
- Nunca `git push`, `reset --hard` ni `rebase`: se integra con **merge** para conservar la historia de ambos lados.

## Diagnóstico

- `git rev-list --left-right --count origin/develop...742987a` → `228 45`: la rama no contiene 228 commits de
  `develop` (que equivale a `main` tras `d1b7c60`). Merge-base `698bcf2f`.
- `git merge-tree origin/main 742987a` reporta conflicto de contenido en: `.env.example`,
  `app/Ferias/Contratos/RepositorioFerias.php`, `app/Ferias/Firebase/FirestoreRest.php`,
  `app/Ferias/Voucher/DatosVoucher.php`, `app/Filament/Pages/Auth/SolicitarRecuperacion.php`,
  `app/Http/Controllers/Ferias/InscripcionController.php`, `composer.lock`, `config/cors.php`, `routes/ferias.php`,
  `tests/Fakes/RepositorioFeriasEnMemoria.php`, `tests/Feature/Ferias/DobleOptInTest.php`,
  `tests/Feature/Ferias/InscripcionesApiTest.php`, `tests/Feature/Ferias/RutasEstrictasTest.php`,
  `tests/Feature/Ferias/SoloCuerpoJsonTest.php`, `tests/Feature/Ferias/VoucherCorreoTest.php`,
  `tests/Feature/TopeDeRecuperacionPorCuentaTest.php` (y `AppServiceProvider.php` auto-fusiona: revisarlo igual).
- `routes/ferias.php` en `develop` (producción): limitadores con nombre `throttle:ferias-publico` y
  `throttle:ferias-confirmacion`, nombres de ruta `ferias.*`, y el **panel de inscritos** que usa el frontend
  (`app/src/lib/panelFerias.js` de venta-puestos): `GET …/envios`, `POST …/rut`, `POST …/contacto`,
  `POST …/reenviar` (`develop:routes/ferias.php:109-151`), con ID token Firebase verificado en `PanelInscripcionController`.
- `routes/ferias.php` en la rama: agrega `GET /ferias` (catálogo, `:82`), `POST /auth/exchange` (`:90`),
  `GET /auth/me` y `POST /auth/logout` bajo `auth:sanctum` (`:94-100`), y `notificar-asignacion` con
  `auth:sanctum` + `abilities:ferias:notify` salvo `config('ferias.legacy_firebase_auth')` (`:109-115`); pero usa
  `throttle:10,1` y **no tiene** las rutas del panel ni los nombres de ruta.
- Si se mergeara la rama sin esta integración, producción perdería el panel de inscritos y el correo institucional
  (`056050c`), la rotación de logs (`8bdbec4`), el tope por cuenta de recuperación y los avisos symfony (`e51f7ff`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una integración de ramas con reglas de resolución; no hay diseño nuevo.

## Reglas de resolución (obligatorias, aplican a todas las tareas)

1. **Producción manda en lo que ya existe.** En cada conflicto se conserva el comportamiento de `develop`
   (limitadores con nombre, nombres de ruta, panel de inscritos, correo institucional, voucher, recuperación por
   cuenta, logs diarios, saneamiento de excepciones, symfony actualizado).
2. **La rama suma encima** solo lo nuevo: catálogo `GET /ferias` (+ su CORS de preflight GET con orígenes exactos),
   `FirebaseIdentity`, migraciones Sanctum, `ApiAuthenticationController`, `ferias:identidad-firebase`,
   `VerificadorIdTokenConClaims`, config `ferias.exigir_mfa_api|mfa_max_age_minutes|legacy_firebase_auth|roles_api`,
   y la protección Sanctum de `notificar-asignacion`.
3. `notificar-asignacion` queda así (sin cambiar el nombre de ruta de develop):
   - legacy (`ferias.legacy_firebase_auth=true`): middleware `throttle:ferias-publico` (como develop).
   - por defecto (false): `['throttle:ferias-publico', 'auth:sanctum', 'abilities:ferias:notify']` y además el límite
     por usuario que traía la rama (`throttle:10,1` puede quedar como segundo limitador).
4. `GET /ferias` usa un limitador con nombre nuevo `ferias-catalogo` (60/min por IP) definido junto a los otros
   limitadores existentes (búscalos en `AppServiceProvider` o `bootstrap/app.php`), con nombre de ruta `ferias.catalogo`.
   `/auth/exchange` usa limitador con nombre `ferias-auth` (10/min por IP), nombre de ruta `ferias.auth.exchange`.
5. Las rutas del panel **no cambian de autenticación** en esta integración (siguen con ID token Firebase).
6. `composer.lock`: partir del de `develop` y agregar solo `laravel/sanctum` con la restricción de la rama
   (`composer require laravel/sanctum:"^4.2" --no-interaction --no-scripts` dentro del contenedor PHP 8.5), sin
   actualizar otros paquetes. `composer validate --strict` en verde.
7. `.env.example`: unión de ambas variables, sin valores reales.
8. Tests en conflicto: conservar los casos de ambos lados; si un test de la rama contradice a producción en
   límites o nombres, gana producción y se ajusta la aserción de la rama, nunca al revés.
9. **Excepción a la regla 1 (decisión del arquitecto, re-plan v3):** en `app/Filament/Pages/Auth/SolicitarRecuperacion.php`
   gana la **rama** (tiempo mínimo de respuesta, bloqueo por cuenta, ninguna excepción hacia fuera: evita
   enumeración de cuentas). Se conserva lo que exige producción de fondo: el cupo por cuenta solo se consume si el
   correo sale (si el envío falla, el cupo se devuelve). El caso de develop
   `TopeDeRecuperacionPorCuentaTest` que espera `->toThrow(RuntimeException…)` se reescribe para esperar la
   respuesta neutra normal **y** el cupo devuelto; el resto de ese archivo se conserva. Los tests de la rama
   (`RecuperacionConCorreoCaidoTest`, `RecuperacionConFalloNeutralTest`, `RecuperacionDevuelveElCupoTest`,
   `RecuperacionEnElWorkerSinFugaTest`, tiempo mínimo y bloqueo) se conservan intactos.
10. Tras el merge el `composer.lock` difiere del checkout principal: instala `vendor/` del worktree con
   `composer install` dentro del contenedor PHP 8.5 antes de correr tests (no prestes el vendor del principal).

## Tarea 1 — Test de contrato de rutas (rojo antes del merge)

> **Re-plan v2 (bloqueo ronda 1, aceptado):** el test ya está commiteado en `ac8c273`. Solo hay que reemplazar el
> último caso por la versión de abajo (recarga de rutas con legacy apagado), `phpunit.xml` NO se toca, y volver a
> registrar el rojo. Commit: `test(ferias): el caso Sanctum recarga las rutas sin modo legacy`.

Archivo nuevo: `tests/Feature/Ferias/RutasIntegradasTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Route as RutaLaravel;
use Illuminate\Support\Facades\Route;

/**
 * Contrato de la integración develop + Sanctum/catálogo: producción no pierde
 * ninguna ruta y las nuevas quedan con limitadores con nombre.
 */
function rutaFerias(string $metodo, string $uri): ?RutaLaravel
{
    return collect(Route::getRoutes()->getRoutes())
        ->first(fn (RutaLaravel $r): bool => in_array($metodo, $r->methods(), true) && $r->uri() === $uri);
}

it('conserva las rutas de producción y suma las nuevas', function (string $metodo, string $uri): void {
    expect(rutaFerias($metodo, $uri))->not->toBeNull("Falta {$metodo} {$uri}");
})->with([
    ['GET', 'api/v1/inscripciones/confirmar'],
    ['POST', 'api/v1/inscripciones/confirmar'],
    ['POST', 'api/v1/inscripciones/{feriaId}'],
    ['POST', 'api/v1/inscripciones/{feriaId}/notificar-asignacion'],
    ['GET', 'api/v1/ferias/{feriaId}/inscripciones/{inscripcionId}/envios'],
    ['POST', 'api/v1/ferias/{feriaId}/inscripciones/{inscripcionId}/rut'],
    ['POST', 'api/v1/ferias/{feriaId}/inscripciones/{inscripcionId}/contacto'],
    ['POST', 'api/v1/ferias/{feriaId}/inscripciones/{inscripcionId}/reenviar'],
    ['GET', 'api/v1/ferias'],
    ['POST', 'api/v1/auth/exchange'],
    ['GET', 'api/v1/auth/me'],
    ['POST', 'api/v1/auth/logout'],
]);

it('usa los limitadores con nombre de producción', function (string $metodo, string $uri, string $limitador): void {
    expect(rutaFerias($metodo, $uri)?->gatherMiddleware() ?? [])->toContain($limitador);
})->with([
    ['POST', 'api/v1/inscripciones/{feriaId}', 'throttle:ferias-publico'],
    ['POST', 'api/v1/inscripciones/confirmar', 'throttle:ferias-confirmacion'],
    ['POST', 'api/v1/inscripciones/{feriaId}/notificar-asignacion', 'throttle:ferias-publico'],
    ['POST', 'api/v1/ferias/{feriaId}/inscripciones/{inscripcionId}/reenviar', 'throttle:ferias-publico'],
    ['GET', 'api/v1/ferias', 'throttle:ferias-catalogo'],
    ['POST', 'api/v1/auth/exchange', 'throttle:ferias-auth'],
]);

it('conserva los nombres de ruta de producción', function (string $nombre): void {
    expect(Route::has($nombre))->toBeTrue("Falta la ruta con nombre {$nombre}");
})->with([
    'ferias.inscripciones.store',
    'ferias.inscripciones.notificar-asignacion',
    'ferias.inscripciones.confirmar',
    'ferias.panel.envios',
    'ferias.panel.rut',
    'ferias.panel.contacto',
    'ferias.panel.reenviar',
    'ferias.catalogo',
    'ferias.auth.exchange',
]);

it('protege notificar-asignacion con Sanctum fuera del modo legacy', function (): void {
    // phpunit.xml fija FERIAS_LEGACY_FIREBASE_AUTH=true para los tests de producción que usan ID token
    // Firebase; aquí se prueba el modo por defecto recargando SOLO las rutas de ferias con legacy apagado.
    config()->set('ferias.legacy_firebase_auth', false);
    $router = app('router');
    $router->setRoutes(new \Illuminate\Routing\RouteCollection());
    // Mismo prefijo y grupo que aplica bootstrap/app.php a routes/ferias.php (verifícalo y cópialo exacto).
    $router->middleware('api')->prefix('api/v1')->group(base_path('routes/ferias.php'));

    $mw = rutaFerias('POST', 'api/v1/inscripciones/{feriaId}/notificar-asignacion')?->gatherMiddleware() ?? [];
    expect($mw)->toContain('auth:sanctum')
        ->toContain('abilities:ferias:notify')
        ->toContain('throttle:ferias-publico');
});
```

Nota: verifica con `grep -n "name('ferias.inscripciones.confirmar')" ` en develop el nombre exacto de la ruta de
confirmación (GET y POST pueden compartir o diferir); si el nombre real difiere, ajusta SOLO ese string del dataset
al nombre que tiene develop y déjalo anotado en el commit.

Verificación:
- Rojo (antes del merge): `verificar.sh api-integracion 1 --rojo 'bash tools/dev/test-aislado.sh integracion tests/Feature/Ferias/RutasIntegradasTest.php'`
- Commit: `test(ferias): contrato de rutas para integrar develop con Sanctum`

Criterios: el test existe, falla en la base por rutas/limitadores faltantes.

## Tarea 2 — Merge de `origin/develop` con las reglas de resolución

- `git fetch origin && git merge --no-ff origin/develop` → resolver todos los conflictos según las reglas 1-8.
- Comprobar: `git grep -nE '^(<{7}|>{7}|={7})( |$)' -- . ':!vendor' ':!node_modules'` sin resultados.
- Commit del merge: `merge: integra develop (panel, correo institucional, limitadores) con Sanctum y catálogo`.

Verificación:
- `verificar.sh api-integracion 2 'bash tools/dev/test-aislado.sh integracion tests/Feature/Ferias/RutasIntegradasTest.php'` → verde.
- `verificar.sh api-integracion 2 'bash tools/dev/test-aislado.sh integracion tests/Feature/Ferias tests/Unit/Ferias tests/Feature/Sanctum'` → verde (las omitidas por dependencias externas se aceptan si ya se omitían en develop).

Criterios: cero marcadores de conflicto; las suites de ferias, unit y Sanctum en verde; `RutasIntegradasTest` verde.

## Tarea 3 — Suite completa, estática y dependencias

- `verificar.sh api-integracion 3 'bash tools/dev/test-aislado.sh integracion'` (suite completa) → verde.
- PHPStan nivel 8 dentro del contenedor PHP 8.5: `verificar.sh api-integracion 3 'docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -w /var/www/html --entrypoint php ferias-api-graneros-app:latest -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G'` (si el worktree no tiene `vendor/`, instálalo con `composer install` dentro del contenedor antes).
- Pint: `verificar.sh api-integracion 3 'bash tools/dev/test-aislado.sh integracion --pint'`.
- `verificar.sh api-integracion 3 'docker run --rm -v "$PWD":/app -w /app --entrypoint composer ferias-api-graneros-app:latest validate --strict'`.
- Si algo falla, corregir con commits pequeños (`fix(integracion): …`) respetando las reglas.

Criterios: todo en verde, sin bajar el nivel de PHPStan ni añadir baseline nueva.

## Tarea 4 — Verificación final y escáneres

- `verificar.sh api-integracion final 'bash tools/dev/test-aislado.sh integracion'`
- `verificar.sh api-integracion final 'red-team-fuzzer .'`
- `verificar.sh api-integracion final 'universal-pattern-detector --with-semgrep .'`
- Actualizar `CHANGELOG.md` sección «Sin publicar» con: Sanctum (intercambio Firebase→Sanctum con MFA, identidad
  vinculada, revocación), catálogo público `GET /api/v1/ferias`, notificar-asignación protegido por Sanctum con
  modo legacy temporal. Commit `docs(changelog): integra Sanctum y catálogo`.

## Fuera de alcance

- Cambiar la autenticación de las rutas del panel (siguen con ID token Firebase).
- Requisito de forasteros (va en el slug `api-forasteros`, que se mergea después sobre esta rama).
- Escritura de ventas en la API (se decidió Cloud Function en venta-puestos).
- Push, PR, merge y despliegue (los hace el arquitecto).

PLAN_LISTO
