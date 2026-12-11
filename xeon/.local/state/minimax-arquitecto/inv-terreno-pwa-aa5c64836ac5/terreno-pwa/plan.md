# terreno-pwa: la app de terreno de Inventario se puede instalar como PWA

## Diagnóstico
Base: `origin/develop` `f741e46`. César entró a /terreno y no aparece «Instalar app». Causas:
- `resources/views/terreno.blade.php` no enlaza ningún manifiesto (`<link rel="manifest">`) y no registra el service worker.
  `resources/js/terreno/app.tsx` tampoco importa `resources/js/pwa.js`. Solo `components/sitio/layout.blade.php:13` enlaza el manifiesto.
- `public/manifest.webmanifest` es genérico: «Sistema Municipal», `start_url` y `scope` en `/`.
- `public/icons/icon-*.png` NO son de Graneros: dicen «FC FERIA», heredados del scaffold.
- `public/sw.js` es válido (red primero y caché solo de una lista fija de estáticos), y lo vigila `tests/Feature/ServiceWorkerPwaTest.php`.
  Solo le falta precachear lo nuevo.
- La CSP de terreno (`App\Support\Csp\PoliticaDeTerreno`, montada en `routes/terreno.php:214`) no declara `manifest-src` ni `worker-src`, así que caen a `default-src 'self'` y a `script-src 'self'`. No se toca.

## Datos de cliente: no

## Docker permitido
No.

## Patrones de diseño (Refactoring Guru)
**No**: son archivos estáticos y dos líneas de registro.

## Reglas del constructor
- Solo se tocan:
  - `public/terreno.webmanifest` (nuevo), `public/icons/terreno-*.png` (nuevos) y `public/sw.js`;
  - `tools/iconos-pwa/` (nuevo: `generar.sh` y `escudo-graneros.png`);
  - `resources/views/terreno.blade.php` y `resources/js/terreno/app.tsx`;
  - `tests/Feature/Terreno/PwaDeTerrenoTest.php` (nuevo), `tests/Feature/ServiceWorkerPwaTest.php` (solo agregar casos)
    y `e2e/tests/terreno-pwa.spec.ts` (nuevo).
- `public/manifest.webmanifest` y `public/icons/icon-*.png` NO se tocan: son del sitio y del panel, fuera de alcance.
- Prohibido:
  - Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa, Playwright local,
    push y `claude-arquitecto.sh`;
  - editar `verificacion.txt` o el plan, y leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, uno por tarea, con hooks
  activos, sin `--no-verify` y sin atribución a una IA.
- Ningún test existente se relaja ni se borra. El worker sigue sin cachear páginas: las reglas del encabezado de `sw.js` se
  mantienen.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: iconos del escudo y manifiesto de terreno
- Copiar `/home/cesar/Dev/muni/seguridad-graneros/tools/iconos-terreno/escudo-graneros.png` (1476x1683, md5 del escudo oficial
  `504f350b6a15c1ff868424b929e1a87a`) a `tools/iconos-pwa/escudo-graneros.png`.
- `tools/iconos-pwa/generar.sh` (bash, `set -euo pipefail`, ImageMagick `convert`, el mismo enfoque que
  `seguridad-graneros/tools/iconos-terreno/generar.sh`: `-trim +repage` y reducción con Lanczos). Genera:
  - `public/icons/terreno-192.png` y `public/icons/terreno-512.png` (`purpose: any`): el escudo centrado, alto = 88 % del
    lado, sobre fondo transparente;
  - `public/icons/terreno-maskable-512.png` (`purpose: maskable`): fondo opaco petróleo `#00404C` y el escudo centrado dentro
    de la zona segura (ver la corrección r2-2 (valor exacto: 282 px de alto)).
  - Sin metadatos de fecha en el PNG (`-strip`), para que el script sea reproducible.
- `public/terreno.webmanifest`:
  - campos: `name` «Inventario Graneros», `short_name` «Inventario», `description` «Inventario municipal en terreno: escanear,
    revisar y registrar activos.», `id` `/terreno`, `start_url` `/terreno`, `scope` `/terreno`, `display` `standalone`,
    `orientation` `portrait`, `lang` `es-CL`, `dir` `ltr`, `theme_color` `#00404C`, `background_color` `#0b0f14` (el fondo
    de terreno, que es siempre oscuro) y `categories` `["government","productivity"]`;
  - `icons`: los tres anteriores, con `type` `image/png` y su `sizes` real.

Tests `tests/Feature/Terreno/PwaDeTerrenoTest.php` (leen archivos; sin red):
- El manifiesto parsea como JSON y cumple cada valor de arriba exactamente, con `start_url` dentro de `scope`.
- Cada icono existe; `getimagesize` coincide con `sizes`; hay uno `maskable` de 512 y uno `any` de 192.
- El píxel (2,2) del maskable es opaco y su color es `#00404C` (tolerancia ±2 por canal).
- El de 512 `any` tiene el píxel (0,0) transparente: no es el icono viejo de fondo negro.
- `md5_file(tools/iconos-pwa/escudo-graneros.png)` = `504f350b6a15c1ff868424b929e1a87a`.

Verificación de la Tarea 1 (primero `--rojo`):
`bash -c 'set -e; bash tools/iconos-pwa/generar.sh; shellcheck tools/iconos-pwa/generar.sh; ./vendor/bin/pest tests/Feature/Terreno/PwaDeTerrenoTest.php; git diff --exit-code -- public/icons'`
(el `git diff --exit-code` final comprueba que regenerar no cambia los PNG commiteados: el script es reproducible.)

## Tarea 2: la vista de terreno enlaza el manifiesto y registra el worker
- `resources/views/terreno.blade.php`, en el `<head>`:
  - `<link rel="manifest" href="/terreno.webmanifest">`;
  - `<link rel="icon" type="image/png" sizes="192x192" href="/icons/terreno-192.png">`;
  - `<link rel="apple-touch-icon" href="/icons/terreno-192.png">`;
  - `<meta name="apple-mobile-web-app-title" content="Inventario">`.
  El `theme-color` sigue en `#0b0f14`: la barra del navegador coincide con el fondo oscuro de terreno. El manifiesto lleva
  el petróleo para la pantalla de presentación.
- `resources/js/terreno/app.tsx`: `import '../pwa.js';`, junto al import de `echo.js` y con un comentario corto del porqué.
  `pwa.js` registra `/sw.js` con scope `/`, que abarca `/terreno`. No se crea un worker nuevo.
- `public/sw.js`:
  - agregar a `ASSETS` `/terreno.webmanifest` y los tres `/icons/terreno-*.png`;
  - subir `CACHE` a `sistema-municipal-v2` para que la caché vieja se borre sola.
  Nada más cambia.

Tests:
- En `PwaDeTerrenoTest`:
  - la vista `terreno` renderizada (`view('terreno')` con lo mínimo que exija, o un GET autenticado a una ruta de terreno con
    el mismo usuario que usan los tests de `tests/Feature/Terreno`) contiene el `<link rel="manifest" href="/terreno.webmanifest">`
    exactamente una vez;
  - `app.tsx` importa `../pwa.js` (lectura de texto).
- En `ServiceWorkerPwaTest`, casos nuevos: `ASSETS` incluye `/terreno.webmanifest` y los tres iconos, y `CACHE` ya no es `sistema-municipal-v1`.
  Los casos existentes siguen verdes sin tocarlos: el de «todo lo que precachea existe en public/» cubre los archivos nuevos.
- La cabecera CSP de una respuesta de terreno contiene `default-src 'self'` y no contiene `manifest-src 'none'` ni `worker-src 'none'`.

Verificación de la Tarea 2 (primero `--rojo`):
`./vendor/bin/pest tests/Feature/Terreno/PwaDeTerrenoTest.php tests/Feature/ServiceWorkerPwaTest.php`

## Tarea 3: E2E de instalabilidad (corre en GitHub, no en local)
`e2e/tests/terreno-pwa.spec.ts`, con la sesión de terreno que usan las specs existentes (`auth.setup.ts` y `helpers.ts`;
seguir el patrón de `terreno-inventario.spec.ts`):
- en `/terreno`:
  - `link[rel=manifest]` apunta a `/terreno.webmanifest`;
  - `fetch` del manifiesto da 200 y su `start_url` es `/terreno`;
  - `await navigator.serviceWorker.ready` resuelve con un registro cuyo `scope` termina en `/`;
- con CDP (`page.context().newCDPSession(page)`, `Page.getInstallabilityErrors`): la lista de errores está vacía. Esto solo
  aplica a Chromium: en otros navegadores, `test.skip` con el motivo.

Verificación de la Tarea 3 (solo estática en local; la spec corre en el CI de GitHub):
`bash -c 'grep -q getInstallabilityErrors e2e/tests/terreno-pwa.spec.ts && grep -q "terreno.webmanifest" e2e/tests/terreno-pwa.spec.ts && grep -q "serviceWorker.ready" e2e/tests/terreno-pwa.spec.ts'`

## Verificación final
- `bash $S/verificar.sh terreno-pwa final './vendor/bin/pest tests/Feature/Terreno tests/Feature/ServiceWorkerPwaTest.php'`
- `bash $S/verificar.sh terreno-pwa final 'npm run test:js'`
- `bash $S/verificar.sh terreno-pwa final "bash -c './vendor/bin/pint --format agent tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php tests/Feature/Terreno/PwaDeTerrenoTest.php tests/Feature/ServiceWorkerPwaTest.php && git diff --exit-code -- tests/'"`
- `bash $S/verificar.sh terreno-pwa final 'red-team-fuzzer .'` y `bash $S/verificar.sh terreno-pwa final 'universal-pattern-detector --with-semgrep .'`
- PHPStan completo, la suite completa y Playwright corren en GitHub con el PR, que publica el arquitecto. Después vienen la
  release a main, el despliegue y la comprobación de «Instalar app» en Chrome (sin errores de instalabilidad) en producción.

## Fuera de alcance
- El rediseño visual de terreno, el onboarding y la pantalla de inicio: van en un diseño aparte que aprueba César.
- `public/manifest.webmanifest` y los iconos `icon-*.png` del sitio y el panel. Tienen la marca equivocada («FC FERIA»), pero
  son de otra superficie: se reporta como hallazgo.
- Modo sin conexión de las pantallas de terreno: el worker no cachea páginas, a propósito.

## Correcciones de la crítica r1 (Opus, `critica-plan.md`). MANDAN sobre el texto anterior.
1. Base de datos: **no hay Docker** (orden vigente: el Xeon no carga). Los tests se dividen en dos archivos:
   - `tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php`: SOLO lectura de archivos, sin base de datos ni `RefreshDatabase`.
     Corre en local. Lleva el manifiesto, los iconos, el escudo, `app.tsx`, `sw.js` y los tags de `terreno.blade.php`
     leídos como texto;
   - `tests/Feature/Terreno/PwaDeTerrenoTest.php`: el GET autenticado. Necesita MariaDB, así que corre solo en GitHub.
   La verificación local de cada tarea usa únicamente el archivo de lectura.
2. GET autenticado, con una sola forma: `uses(LazilyRefreshDatabase::class)`; `EscenarioDeAuditoria::crear()`; el usuario
   `Roles::ENCARGADO_DIRECCION` con `$e['dirA']->id`;
   `withSession(['auth.two_factor_verified' => (string) $usuario->getKey()])`; y
   `get(route('terreno.historial'))->assertOk()`. Copiar el patrón exacto de `PoliticaDeContenidoDeTerrenoTest.php`.
3. Se afirma cada tag del `<head>` exactamente una vez, tanto en el texto de `terreno.blade.php` (local) como en la respuesta
   del GET (CI): el manifest, `<link rel="icon" type="image/png" sizes="192x192" href="/icons/terreno-192.png">`,
   `<link rel="apple-touch-icon" href="/icons/terreno-192.png">` y `<meta name="apple-mobile-web-app-title" content="Inventario">`.
   Además, `<meta name="theme-color" content="#0b0f14">` sigue presente.
4. CSP: se ELIMINA el caso nuevo de CSP de la Tarea 2. Ya lo cubre `PoliticaDeContenidoDeTerrenoTest.php:79-87`, que no se toca.
5. Maskable: alto del escudo ≤ 60 % del lado (≤ 307 px en 512). Test con GD: todo píxel del maskable de 512 cuyo color difiera
   de `#00404C` en más de ±8 por canal está a ≤ 204,8 px del centro (256,256).
6. Reproducibilidad (verificación de la Tarea 1):
   `bash -c 'set -e; test "$(md5sum < /home/cesar/Dev/muni/seguridad-graneros/tools/iconos-terreno/escudo-graneros.png | cut -d" " -f1)" = 504f350b6a15c1ff868424b929e1a87a; bash tools/iconos-pwa/generar.sh; md5sum public/icons/terreno-*.png > /tmp/pwa-a.md5; bash tools/iconos-pwa/generar.sh; md5sum public/icons/terreno-*.png | diff /tmp/pwa-a.md5 -; shellcheck tools/iconos-pwa/generar.sh; ./vendor/bin/pest tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php'`
   Reemplaza a la verificación anterior de la Tarea 1. El arquitecto comprueba después del commit que
   `git status --porcelain -- public/icons` salga vacío.
7. E2E:
   - se excluyen los errores con `errorId === 'in-incognito'` (contexto de Playwright) y se exige que el resto sea `[]`, con
     un comentario que explique por qué;
   - `test.skip(browserName !== 'chromium', …)`.
8. El E2E NO bloquea en CI (`ci.yml:461-464`, `continue-on-error`). El arquitecto lee el resultado del paso `resto` y el
   `playwright-report` antes de aprobar. La prueba de instalabilidad que manda es la de producción, con Chrome, después del despliegue.
9. Verificación de la Tarea 3: `bash -c 'cd e2e && npm run typecheck'` (las dependencias de `e2e` ya están instaladas en el worktree).
10. GD está en el PHP del host (`php -m`) y en CI (`ci.yml:103`). El test de GD no se salta.
11. Precondición: el md5 del escudo de origen se comprueba como primer paso del comando de la corrección 6. Si no coincide,
    el constructor se detiene y escribe un bloqueo; no busca otro escudo.
- Verificación de la Tarea 2: `./vendor/bin/pest tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php tests/Feature/ServiceWorkerPwaTest.php`.
- Verificación final, en lugar de la primera línea: `bash $S/verificar.sh terreno-pwa final './vendor/bin/pest tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php tests/Feature/ServiceWorkerPwaTest.php'`.
  `PwaDeTerrenoTest.php` y el resto de `tests/Feature/Terreno` corren en GitHub.
- Rutas permitidas: se agrega `tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php`.

## Correcciones de la crítica r2 (Opus). MANDAN sobre todo lo anterior.
1. Los tests nuevos NO declaran funciones globales. La preparación va dentro de cada `it()` o en un `beforeEach`. Si hace
   falta un helper, su nombre termina en `Pwa`. Prohibido redeclarar `directivaCspDeTerreno`, `respuestaDeTerrenoConCsp`,
   `manifiestoDelScaffold` y `serviceWorkerDelScaffold`.
2. Maskable con un valor exacto: `-resize x282` (55 % de 512), centrado con `-gravity center -background '#00404C' -extent 512x512`.
   En el test, la distancia se mide desde el centro del píxel: `hypot($x + 0.5 - 256, $y + 0.5 - 256) <= 204.8`.
3. Cada salida se escribe como `PNG32:public/icons/terreno-*.png` con `-strip`. Los tests leen con
   `imagecolorsforindex($img, imagecolorat($img, $x, $y))`: transparente es `alpha === 127` y opaco, `alpha === 0`.
4. `expect($worker)->toContain("const CACHE = 'sistema-municipal-v2';")`.
5. En `sw.js`, junto a `CACHE`, el comentario «subir la versión al cambiar cualquier archivo de ASSETS».
6. E2E: `test.use({ ...devices['Pixel 7'], colorScheme: 'dark' })`. Después, `page.waitForLoadState('load')` antes de
   `navigator.serviceWorker.ready`, envuelto en `Promise.race` con un tiempo límite de 10 s y un mensaje claro.
7. Verificación de la Tarea 2 (reemplaza la anterior):
   `bash -c './vendor/bin/pest tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php tests/Feature/ServiceWorkerPwaTest.php && php -l tests/Feature/Terreno/PwaDeTerrenoTest.php && ./vendor/bin/pest --list-tests tests/Feature/Terreno/PoliticaDeContenidoDeTerrenoTest.php tests/Feature/Terreno/PwaDeTerrenoTest.php tests/Feature/Terreno/PwaDeTerrenoArchivosTest.php >/dev/null'`

## Correcciones de la crítica r3 (Opus). MANDAN sobre todo lo anterior.
1. Reparto de `PwaDeTerrenoArchivosTest.php`:
   - en la Tarea 1 lleva SOLO los casos del manifiesto, los iconos (tamaños, maskable, píxeles y zona segura) y el md5 del escudo;
   - en la Tarea 2 se le agregan los de `app.tsx`, los tags de `terreno.blade.php` y `theme-color`;
   - los de `sw.js` van solo en `ServiceWorkerPwaTest.php`.
2. E2E:
   - `expect(registro.scope).toBe(new URL('/', page.url()).href)`;
   - `registro.active?.scriptURL` termina en `/sw.js`.
3. Comandos exactos de los iconos:
   - el recorte es `convert "$FUENTE" -trim +repage "$TMP/escudo.png"`;
   - 512 `any`: `convert "$TMP/escudo.png" -filter Lanczos -resize x450 -background none -gravity center -extent 512x512 -strip PNG32:public/icons/terreno-512.png`;
   - 192 `any`: el mismo comando con `x169` y `192x192`.
4. `public/icons/terreno-apple-180.png`: fondo opaco `#00404C` y el escudo con `-resize x140`, centrado con `-extent 180x180`,
   `-strip` y `PNG32`.
   - La vista usa `<link rel="apple-touch-icon" href="/icons/terreno-apple-180.png">`, en lugar del de 192.
   - Se agrega a `ASSETS` de `sw.js`, a las rutas permitidas y a los tests (existe; mide 180x180; el píxel (2,2) es opaco `#00404C`).
   - NO va en el manifiesto.
5. El diagnóstico de la CSP ya está corregido arriba.

## Crítica
Ronda 3: OBJECIONES de opus (5), incorporadas arriba. Se sella con `ARQ_CRITICA_PLAN=0` porque, después de tres rondas, las
objeciones ya son solo valores exactos y precisiones de tests; no queda ninguna objeción de fondo. Ahorro de Claude por orden
de César. Ronda 2: OBJECIONES de opus (8), incorporadas arriba. Ronda 1: OBJECIONES de opus (11), todas incorporadas arriba. Críticos `copilot,deepseek,opus` (orden de dev-9e: gemini rota la sesión de César).

PLAN_LISTO
