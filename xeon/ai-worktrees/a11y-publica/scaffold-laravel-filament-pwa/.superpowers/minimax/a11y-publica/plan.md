# Plan a11y-publica: accesibilidad WCAG 2.2 AA en cada PR que toque páginas públicas

Origen: sección (c) de ~/Dev/reports/muni/mejoras-transversales-spec.md. Decreto 1/2015 SEGPRES.
Repo: scaffold-laravel-filament-pwa, rama feature/a11y-publica-pr-20261128 (desde origin/develop).
Código y nombres técnicos en inglés cuando son de framework; comentarios, mensajes y textos en español (convención del repo).

## Diagnóstico
- `.github/workflows/ci.yml`: job `e2e` (línea ~205). El paso «Accesibilidad (WCAG 2.2 AA, claro y oscuro)» corre
  `npx playwright test accesibilidad --reporter=line,html` con `continue-on-error: false` (línea ~363). El paso siguiente
  «Ejecutar el resto de las E2E» (`npm test`) lleva `continue-on-error: true`.
- AGUJERO: la portada se prueba en `e2e/tests/sitio.spec.ts` (axe serious/critical en claro y oscuro, sin scripts, teclado).
  Como el filtro `accesibilidad` no la selecciona, solo corre en el paso con `continue-on-error: true`: una violación en la
  portada no bloquea. Se arregla cambiando el comando bloqueante a `npx playwright test accesibilidad sitio`.
- El job corre en todos los PR, depende de internet (`npx playwright install --with-deps chromium`; DEJARLO como está:
  quitar `--with-deps` queda fuera de alcance).
- `e2e/playwright.config.ts`: `testDir ./tests`, proyecto `setup` (auth.setup.ts) y `chromium` con `storageState`.
  Los specs públicos NO necesitan sesión, por eso van con su propia config.
- Rutas públicas: `routes/sitio.php` (`sitio.portada` `/`, `sitio.robots`, `sitio.sitemap`; grupo de middleware `sitio` sin
  sesión). El login del panel (`/admin/login`) también es público y necesita sesión en base de datos (SESSION_DRIVER=database).
- `tests/Feature/PuertaDeAccesibilidadCiTest.php` lee ci.yml (sin comentarios) y exige que no haya `continue-on-error` antes
  del paso de accesibilidad, que el paso declare `continue-on-error: false` y que «Ejecutar el resto de las E2E» declare
  `continue-on-error: true` en sus primeros 200 caracteres. Hay que conservar esas tres garantías y extenderlas.
- `app/Console/Commands/` tiene Doctor.php, CleanData.php, etc. (autodescubiertos). No existe `rutas:publicas`.
- No hay `config/accesibilidad-publica.txt`, `tools/toca-publico.sh`, ni tests bats en el repo (`bats` está en /usr/bin/bats).

## Patrones de diseño (Refactoring Guru)
No. La solución no amerita un patrón de diseño: son un comando de consola de una sola responsabilidad, un script de shell, un workflow y un spec
de Playwright. Solo una nota práctica: el reporter de Playwright acumula en el proceso principal (no en el spec) porque Playwright reinicia el
worker tras un test fallido y el estado a nivel de módulo se perdería.

## Contratos comunes (léelos antes de las tareas)
- Formato de `e2e/rutas-publicas.json` Y de la salida de `php artisan rutas:publicas --json` (idéntico byte a byte,
  JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE, terminado en `\n`):
  `{"version": 1, "rutas": [{"nombre": "sitio.portada", "ruta": "/"}, ...]}` ordenado por `ruta`. Sin `generado_en` ni
  fechas (tiene que ser reproducible).
- Qué es una ruta pública para `rutas:publicas`: método GET, URI sin parámetros (`{`), sin NINGÚN middleware de autenticación o
  autorización (resuelto con `$route->gatherMiddleware()`, conteniendo cualquiera de: clase o alias que empiece por
  `auth`, `can`, `verified`, `password.confirm`, `signed`, o las clases `Illuminate\Auth\Middleware\*`,
  `Filament\Http\Middleware\Authenticate`, `ExigirSegundoFactor`/`ExigirSegundoFactorApi` (busca por el nombre corto de la
  clase), `Laravel\Sanctum\*`), y que sirva HTML. Se excluyen por no ser páginas: `robots.txt`, `sitemap.xml`, `up`, URIs
  que empiecen por `api/`, `livewire`, `filament/` (assets), `storage/`, `broadcasting/`, `sanctum/`, `_`, o terminen en
  `.xml .txt .json .webmanifest .js .css`. Redirecciones puras (Route::redirect) también se excluyen. Mira la salida real de
  `php artisan route:list --json` en este repo antes de fijar las listas: el resultado tiene que ser la portada `/` y el
  login del panel, más cualquier otra página HTML pública que exista; si la lista real te sorprende, documéntalo.
- Matriz del spec: cada ruta de `rutas-publicas.json` × modo (`light`, `dark`) × ancho (1440x900, 390x844).
- Umbral: 0 violaciones con impacto `serious` o `critical` (después de aplicar excepciones vigentes). `moderate`/`minor`
  no fallan pero van al informe.
- `e2e/a11y-excepciones.json`: `{"version": 1, "excepciones": []}`, cada excepción
  `{"regla": "color-contrast", "ruta": "/", "selector": "(opcional, subcadena del selector del nodo)", "motivo": "...", "vence": "AAAA-MM-DD"}`.
  Una excepción vencida (vence < hoy) o mal formada FALLA el spec (no se ignora en silencio).
- Cuando el hecho decisivo sea el resultado de ejecutar algo (route:list, spec, bats), corre el comando y úsalo; no supongas.

## Tarea 1: comando `rutas:publicas` y `e2e/rutas-publicas.json`
Archivos: `app/Console/Commands/RutasPublicas.php` (signature `rutas:publicas {--json : Salida JSON estable}`),
`e2e/rutas-publicas.json`, `tests/Feature/RutasPublicasTest.php`.
- Sin `--json`: tabla (nombre, ruta). Con `--json`: el JSON del contrato, solo eso por stdout. Código de salida 0.
- Tests de aceptación (Pest, `tests/Feature/RutasPublicasTest.php`, escribirlos PRIMERO y verlos fallar):
  1. `--json` produce JSON válido con `version` 1 y `rutas` ordenadas por `ruta`, y contiene `sitio.portada` con ruta `/`.
  2. Ninguna ruta del resultado tiene middleware de autenticación/autorización: registra en el test rutas temporales
     (`Route::middleware('auth')->get('/__a11y-privada', ...)->name('t.privada')`, `Route::middleware('can:x')...`,
     `Route::get('/__a11y-param/{id}', ...)`, `Route::get('/__a11y-publica', ...)->name('t.publica')` con `Route::middleware('web')`
     y una ruta POST) y comprueba que SOLO `t.publica` aparece. Recomputa la lista tras registrarlas (el comando lee `Route::getRoutes()`).
  3. No aparecen `sitio.robots`, `sitio.sitemap`, ni nada bajo `api/`, `livewire`, `filament/`.
  4. SINCRONÍA: `json_decode(Artisan::output)` del comando es igual a `json_decode(file_get_contents(base_path('e2e/rutas-publicas.json')))`
     (y además los strings crudos son idénticos). El mensaje de fallo dice: `Regenera con: php artisan rutas:publicas --json > e2e/rutas-publicas.json`.
     OJO: este test debe correr sin las rutas temporales del test 2 (cada test restablece las rutas o usa `Route::getRoutes()` fresco;
     Pest/Laravel recrea la app por test, comprueba que no haya contaminación).
- Genera `e2e/rutas-publicas.json` con el propio comando (`php artisan rutas:publicas --json > e2e/rutas-publicas.json`).
- Verificación: `./vendor/bin/pest --filter=RutasPublicas` y `./vendor/bin/phpstan analyse --memory-limit=2G app/Console/Commands/RutasPublicas.php` y `./vendor/bin/pint --test app/Console/Commands/RutasPublicas.php tests/Feature/RutasPublicasTest.php`.
- Comenta en el docblock de la clase que, si conviene, el comando se llevará a laravel-muni-shared en otra entrega.

## Tarea 2: `tools/toca-publico.sh`, `config/accesibilidad-publica.txt`, tests bats
Archivos: `tools/toca-publico.sh` (ejecutable), `config/accesibilidad-publica.txt`, `tests/Shell/toca-publico.bats`,
`tests/Feature/TocaPublicoShellTest.php`.
- Estilo bash-bats del ecosistema: `set -euo pipefail`, `export LC_ALL=C`, errores a stderr con `error:`, salida 2 por uso incorrecto,
  identificadores en español, sin `eval`, sin `source` de la config (se lee como datos línea a línea). Comentario de cabecera con el porqué.
- Uso: `toca-publico.sh [--config <archivo>] [--github-output <archivo>] (--stdin | --base <ref> [--head <ref>])`.
  - `--stdin`: lista de archivos cambiados, uno por línea.
  - `--base <ref>` (y `--head`, por defecto `HEAD`): usa `git diff --name-only "$base"..."$head"`. Si el diff falla (ref ausente,
    clon superficial) => FALLA CERRADO: imprime `true` y avisa por stderr (es mejor correr el job de más que dejar pasar).
  - Imprime en stdout exactamente `true` o `false`. Con `--github-output <archivo>` agrega además la línea `publico=true|false` a ese archivo.
  - Código de salida 0 en ambos casos; 2 uso incorrecto; 1 si la config no existe o está vacía (sin patrones válidos no se puede decidir:
    nunca devolver false por una config rota).
- Config: un patrón por línea, `#` comentarios y líneas en blanco ignorados. Patrón que termina en `/` = prefijo de directorio;
  si no, coincide con el archivo exacto o con un glob de bash (`*`, `?`). Los patrones del archivo (ajústalos mirando el árbol real):
  `resources/views/sitio/`, `resources/views/layouts/`, `resources/views/components/`, `resources/views/auth/`, `resources/views/errors/`,
  `resources/views/vendor/`, `routes/web.php`, `routes/sitio.php`, `resources/css/sitio.css`, `resources/js/pwa.js`,
  `app/Http/Controllers/Sitio/`, `app/Console/Commands/RutasPublicas.php`, `config/accesibilidad-publica.txt`,
  `tools/toca-publico.sh`, `e2e/tests/publico/`, `e2e/tests/sitio.spec.ts`, `e2e/tests/accesibilidad.spec.ts`,
  `e2e/playwright.publico.config.ts`, `e2e/rutas-publicas.json`, `e2e/a11y-excepciones.json`, `e2e/reporters/`,
  `.github/workflows/ci.yml`. Cada línea con un comentario corto de por qué.
- Tests bats (`tests/Shell/toca-publico.bats`, con `setup()` que crea un directorio temporal con una config de prueba y un repo git
  temporal para el modo `--base`): (a) `resources/views/sitio/portada.blade.php` => `true`; (b) `app/Models/User.php` => `false`;
  (c) mezcla de ambos => `true`; (d) `resources/views/layouts/app.blade.php` => `true`; (e) lista vacía => `false`;
  (f) línea de comentario y en blanco de la config no cuentan; (g) prefijo `resources/views/sitio-otro/` NO coincide con `resources/views/sitio/`;
  (h) `--github-output` agrega `publico=true`; (i) config inexistente => salida 1; (j) opción desconocida => salida 2;
  (k) `--base` con ref inexistente => `true` y aviso en stderr; (l) `--base`/`--head` reales en un repo temporal: un commit que
  toca `resources/views/sitio/x.blade.php` da `true` y otro que toca `app/Models/X.php` da `false`; (m) el `config/accesibilidad-publica.txt`
  REAL del repo reconoce `resources/views/sitio/portada.blade.php` y no reconoce `app/Models/User.php`.
- `tests/Feature/TocaPublicoShellTest.php` (Pest): corre el script real por `Symfony\Component\Process` con `--stdin` para los casos (a), (b), (c),
  (m) y, si `bats` existe (`shell_exec('command -v bats')`), ejecuta además `bats tests/Shell/toca-publico.bats` y exige código 0; si no existe `bats`,
  esa parte hace `->skip()` con el motivo. Así el CI sin bats sigue cubriendo la lógica clave.
- Verificación: `bats tests/Shell/toca-publico.bats && ./vendor/bin/pest --filter=TocaPublicoShell && shellcheck tools/toca-publico.sh` (si shellcheck no está, omite solo ese tercer comando y dilo).

## Tarea 3: spec público, configuración, excepciones y reporter
Archivos: `e2e/playwright.publico.config.ts`, `e2e/tests/publico/accesibilidad-publica.spec.ts`, `e2e/a11y-excepciones.json`,
`e2e/reporters/informe-a11y.ts`, cambio en `e2e/playwright.config.ts` (agregar `testIgnore: '**/publico/**'`),
`e2e/.gitignore` o `.gitignore` raíz (ignorar `e2e/informe-a11y/` si no lo está), `tests/Feature/AccesibilidadPublicaE2eTest.php`.
- `playwright.publico.config.ts`: `testDir: './tests/publico'`, sin proyecto `setup` ni `storageState`, un proyecto `publico` con
  `devices['Desktop Chrome']`, `locale 'es-CL'`, `workers: 1`, `retries: 0`, mismo `webServer` y `baseURL` que la config principal,
  reporters `[['list'], ['html', {outputFolder: 'informe-a11y/html', open: 'never'}], ['./reporters/informe-a11y.ts']]`.
  No agregues `outputDir` que pise `test-results` de la otra config sin razón: usa `outputDir: 'informe-a11y/resultados'`.
- `playwright.config.ts`: `testIgnore: '**/publico/**'` para que ni `npx playwright test accesibilidad` ni `npm test` recojan el spec público
  (el filtro «accesibilidad» coincidiría con el nombre del archivo nuevo y correría sin el candado de red).
- Spec: recorre la matriz del contrato leyendo `rutas-publicas.json` (`import rutas from '../../rutas-publicas.json'` con `resolveJsonModule`, o `fs`).
  Para cada combinación, UN test `` `${ruta} · ${modo} · ${ancho}px` `` que llama `auditar(...)`:
  1. `page.setViewportSize`, `page.emulateMedia({ colorScheme: modo, reducedMotion: 'reduce' })` y `addInitScript` que fija
     `localStorage['filament:theme:mode'] = modo` y `['theme']` ANTES de `goto` (el orden importa, ver `accesibilidad.spec.ts`).
  2. BLOQUEO DE RED EXTERNA: `page.route('**/*', ...)` aborta toda petición http(s) cuyo host no sea el del `baseURL` y la registra; cualquier
     host externo hace FALLAR el test con el listado de hosts. Cubre también `page.on('requestfailed')` de hosts externos.
     (`data:` y `blob:` no pasan por `route`; está bien.)
  3. `page.goto(ruta)` esperando 200, `networkidle`.
  4. axe: `new AxeBuilder({ page }).withTags(['wcag2a','wcag2aa','wcag21a','wcag21aa','wcag22aa']).analyze()`. Aplica las excepciones
     vigentes (regla + ruta + selector opcional por subcadena); las excepciones aplicadas se listan en el informe como «exceptuada».
     Falla si quedan violaciones `serious`/`critical`; `moderate`/`minor` solo al informe.
  5. CRITERIO 2.4.11 (Focus Not Obscured, Minimum; axe no lo cubre): presiona Tab hasta 60 veces (o hasta que el foco vuelva al `body`/al primer
     elemento); en cada parada toma el `getBoundingClientRect()` del elemento enfocado, evalúa una cuadrícula de 3x3 puntos dentro del rectángulo
     (recortado al viewport) con `document.elementsFromPoint` y declara la parada «tapada» si NINGÚN punto cae en el elemento enfocado ni en un
     descendiente/ancestro suyo (tapado por completo por contenido del autor, p. ej. un header `position: fixed/sticky`). Una parada tapada
     es violación `wcag-2.4.11` (impacto `serious`) con el selector del elemento y el selector de quien lo tapa. Ignora elementos de tamaño 0 u ocultos.
  6. Adjunta (`testInfo.attach('hallazgos-a11y', {contentType: 'application/json', body: JSON.stringify({...})})`) un objeto con ruta, modo, ancho,
     violaciones (id, impacto, ayuda, nodos con selector, exceptuada o no) y resultado 2.4.11.
- Excepciones: se leen de `e2e/a11y-excepciones.json` con validación estricta (forma, fecha ISO real, no vencida). Si el archivo es inválido o hay una vencida,
  un test inicial `excepciones vigentes` falla con el motivo y la regla afectada. La lógica de validación vive en una función pura exportada desde
  `e2e/tests/publico/excepciones.ts` (no en el spec) para poder probarla.
- Reporter `e2e/reporters/informe-a11y.ts` (clase que implementa `Reporter` de `@playwright/test/reporter`): en `onTestEnd` lee los adjuntos `hallazgos-a11y`,
  en `onEnd` escribe en `informe-a11y/` (relativo a `e2e/`): `hallazgos.json` (todo) y `resumen.md` con una tabla markdown: ruta, modo, ancho, #serious/critical, #moderate/minor,
  #2.4.11, #exceptuadas, y debajo el detalle de cada violación (regla, impacto, selector). Si no hubo tests, igual escribe un resumen que lo dice. Sin dependencias nuevas.
  El reporter NO escribe en GITHUB_STEP_SUMMARY (eso lo hace un paso del CI, Tarea 4).
- `e2e/a11y-excepciones.json` inicial: `{"version": 1, "excepciones": []}`.
- Tests Pest `tests/Feature/AccesibilidadPublicaE2eTest.php`: (1) `a11y-excepciones.json` tiene `version` 1 y cada excepción trae `regla`, `ruta`, `motivo` y `vence` con forma `AAAA-MM-DD`
  de fecha real; (2) `e2e/playwright.config.ts` contiene `testIgnore` con `publico`; (3) el spec contiene `serious` y `critical`, `2.4.11`, `page.route`, `rutas-publicas.json` y `a11y-excepciones.json`
  (candados de contrato: si alguien quita el bloqueo de red, esto lo canta); (4) la config pública no define `storageState`.
- Verificación (todo en `e2e/`): `npm run typecheck` y `./vendor/bin/pest --filter=AccesibilidadPublicaE2e` (desde la raíz). La ejecución real del spec es la Tarea 5.

## Tarea 4: `ci.yml` (jobs `cambios`, `accesibilidad-publica`, `puerta-accesibilidad`) y `PuertaDeAccesibilidadCiTest`
Archivos: `.github/workflows/ci.yml`, `tests/Feature/PuertaDeAccesibilidadCiTest.php`.
- Paso bloqueante del job `e2e`: `npx playwright test accesibilidad sitio --reporter=line,html`. Nombre del paso:
  «Accesibilidad (WCAG 2.2 AA, claro y oscuro) y portada» (debe seguir empezando por `Accesibilidad (WCAG 2.2 AA`). Conserva `id: accesibilidad` y `continue-on-error: false`.
  Actualiza el comentario explicando que la portada (`sitio.spec.ts`) estaba en el paso frágil y por eso una violación en ella no bloqueaba.
  NO toques `--with-deps` ni el resto del job `e2e`.
- Job `cambios` (nombre «Detectar cambios en páginas públicas»): mismo `runs-on` que `e2e` (copia la expresión), `permissions: contents: read`,
  `outputs: publico: ${{ steps.deteccion.outputs.publico }}`; pasos: `actions/checkout` con el MISMO sha fijado que ya usa el archivo y `fetch-depth: 0`, `persist-credentials: false`;
  paso `deteccion` (`id: deteccion`) que corre bash puro (SIN acciones de terceros): si `github.event_name` no es `pull_request` => `publico=true` (push a main/develop y dispatch siempre auditan);
  si es PR => `bash tools/toca-publico.sh --base "$BASE_SHA" --head "$HEAD_SHA" --github-output "$GITHUB_OUTPUT"` con `BASE_SHA`/`HEAD_SHA` por `env:` desde `github.event.pull_request.base.sha` / `head.sha`
  (nunca interpolar `${{ }}` dentro del script). Imprime el resultado en el log.
- Job `accesibilidad-publica` (nombre «Accesibilidad de páginas públicas»): `needs: cambios`, `if: needs.cambios.outputs.publico == 'true'`, mismo `runs-on`/`timeout-minutes: 30`,
  los mismos `services` (mariadb, redis) y `env` que `e2e` (el login del panel usa sesión en base), y los mismos pasos de preparación que `e2e` hasta «Instalar navegadores Playwright»
  (checkout, PHP, caché composer, composer install con el mismo COMPOSER_AUTH, preparar entorno, Node, npm ci raíz, `npm run build`, migrar y poblar, npm ci e2e, `npm run typecheck`,
  `npx playwright install --with-deps chromium` con el mismo bloque que e2e, que queda como está). Luego:
  - Paso «Accesibilidad de páginas públicas (claro y oscuro, 1440 y 390)»: `npx playwright test --config playwright.publico.config.ts`, `working-directory: e2e`, `continue-on-error: false`.
  - Paso «Resumen en el panel del job» con `if: always()`: si existe `e2e/informe-a11y/resumen.md`, hace `cat e2e/informe-a11y/resumen.md >> "$GITHUB_STEP_SUMMARY"`; si no, escribe una línea que dice que no hubo informe.
  - Paso `actions/upload-artifact` (mismo sha fijado que ya usa el archivo) con `if: always()`, `name: informe-a11y`, `path: e2e/informe-a11y`, `retention-days: 14`, `if-no-files-found: warn`. SIN `continue-on-error` en ningún paso de este job.
- Job `puerta-accesibilidad` (nombre «Puerta de accesibilidad»): `needs: [cambios, accesibilidad-publica]`, `if: always()`, mismo `runs-on`, `timeout-minutes: 5`, sin `continue-on-error`.
  Un paso bash con `env:` `CAMBIOS: ${{ needs.cambios.result }}` y `AUDITORIA: ${{ needs['accesibilidad-publica'].result }}`: pasa (exit 0) si `CAMBIOS == success` y `AUDITORIA` es `success` o `skipped`;
  en cualquier otro caso (failure, cancelled, o `cambios` no exitoso) imprime el motivo y sale 1. Con comentario: este es el ÚNICO check pensado para ser requerido (no se configura aquí).
- Orden de jobs en el archivo: los tres nuevos van DESPUÉS del job `e2e` (el test existente busca «Accesibilidad (WCAG 2.2 AA» desde el inicio de `e2e:`; no deben aparecer antes).
- Extiende `PuertaDeAccesibilidadCiTest` (mantén el `it` existente tal cual salvo lo que haga falta; agrega `it`s nuevos): lee ci.yml sin comentarios y exige:
  (1) el paso bloqueante del job `e2e` contiene `playwright test accesibilidad sitio` Y está antes de «Ejecutar el resto de las E2E»;
  (2) existen los jobs `cambios`, `accesibilidad-publica`, `puerta-accesibilidad`; `puerta-accesibilidad` contiene `if: always()` y `needs: [cambios, accesibilidad-publica]`;
  (3) `accesibilidad-publica` tiene `if: needs.cambios.outputs.publico == 'true'`, NO contiene `continue-on-error`, contiene `playwright.publico.config.ts`;
  (4) el paso de resumen y el de subida llevan `if: always()`; el artefacto se llama `informe-a11y` con `retention-days: 14`; aparece `GITHUB_STEP_SUMMARY`;
  (5) `cambios` invoca `tools/toca-publico.sh` y no usa ninguna acción de terceros salvo `actions/checkout` (todo `uses:` dentro del bloque de `cambios` empieza por `actions/checkout@`);
  (6) `puerta-accesibilidad` no contiene `continue-on-error`.
  Para recortar bloques por job usa una función auxiliar que corte desde `\n  <job>:\n` hasta el siguiente job de primer nivel (`\n  [a-z][a-z0-9-]*:\n`).
- Verificación: `./vendor/bin/pest --filter=PuertaDeAccesibilidadCi` y validar el YAML con `python3 -c "import yaml,sys; yaml.safe_load(open('.github/workflows/ci.yml'))"`
  (o `ruby -ryaml`; si no hay ninguno, `node -e` con la dependencia `yaml` de e2e si existe) y `actionlint .github/workflows/ci.yml` si está instalado.

## Tarea 5: ejecutar el spec nuevo y la portada contra la aplicación real; corregir defectos reales
Esta tarea NO tiene test nuevo propio: su evidencia es la ejecución. Prepara la app (ver abajo) y corre desde `e2e/`:
`npx playwright test --config playwright.publico.config.ts` y `npx playwright test accesibilidad sitio --reporter=line` (el paso bloqueante nuevo).
- Preparación local: `cp .env.example .env`, `php artisan key:generate`, `MFA_SHOW_CODE=true`, `npm run build` en la raíz. Base de datos: levanta un MariaDB temporal con
  `docker run -d --rm --name a11y-publica-mariadb -p 33991:3306 -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11`
  y apunta `DB_HOST=127.0.0.1 DB_PORT=33991` en el `.env` (ignorado por git); Redis: usa `CACHE_STORE=file QUEUE_CONNECTION=sync` y `SESSION_DRIVER=database` si no hay Redis a mano.
  Al terminar `docker stop a11y-publica-mariadb`. Si Chromium de Playwright no está instalado: `npx playwright install chromium` (NO `--with-deps`, no hace falta sudo). Nunca commitees `.env`.
- Si el spec nuevo o `sitio.spec.ts` encuentran violaciones `serious`/`critical` REALES en la portada o en el login, corrígelas en esta misma rama en el código de la vista/CSS real
  (no con excepciones ni bajando umbrales; una excepción solo si es un falso positivo demostrado de axe, con motivo y vencimiento a ≤ 90 días). Cada corrección lleva un test de regresión
  Pest sobre el HTML renderizado cuando sea posible (p. ej. el atributo, el contraste en la variable CSS) o queda cubierta por el propio spec. Documenta CADA defecto (regla de axe, selector,
  modo/ancho, causa, corrección) en `.superpowers/minimax/a11y-publica/hallazgos.md`. Si no hay defectos, el archivo lo dice.
- Si el spec revela un defecto del PROPIO spec (falso positivo de 2.4.11 por no considerar algo), corrige el spec, no la portada, y explícalo en hallazgos.md.
- Verificación: la salida completa de las dos ejecuciones de Playwright debe quedar en verde (0 fallos) y pegada en `verificacion.txt` vía `verificar.sh`.

## Tarea 6: pruebas de rama (evidencia de que el candado muerde) y CHANGELOG
Sin commitear los cambios temporales:
- Cambio temporal A: en `resources/views/sitio/portada.blade.php` agrega `<img src="/favicon.ico" width="16" height="16">` SIN `alt`. Corre
  `npx playwright test --config playwright.publico.config.ts` y comprueba que FALLA con `image-alt`. Pega el fragmento relevante en `hallazgos.md`. Revierte con `git checkout -- <archivo>`.
- Cambio temporal B: agrega a la portada `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto">`. Comprueba que falla por host externo `fonts.googleapis.com`. Revierte.
  (Con la política de contenido del sitio el navegador podría bloquearla antes; el test debe fallar por la petición abortada o por el listado de hosts: si no falla, ESO es un defecto del
  bloqueo de red del spec y se corrige.) Confirma con `git status` que quedó limpio.
- `CHANGELOG.md`, sección «Sin publicar»: una entrada breve en el estilo del archivo sobre la accesibilidad de páginas públicas por PR (jobs, `rutas:publicas`, la portada ahora bloquea) y, si los hubo, los defectos corregidos.
- Verificación: `git status --short` sin rastros de los cambios temporales ni de `.env`, y `./vendor/bin/pest --filter="RutasPublicas|TocaPublicoShell|AccesibilidadPublicaE2e|PuertaDeAccesibilidadCi"`.

## Verificación final (Tarea final)
`./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=2G`, `./vendor/bin/pest` completo (puede tardar; no debe haber rojos nuevos respecto de origin/develop; si hay un rojo previo ajeno, demuéstralo ejecutándolo en `git stash`-free: con `git worktree` de develop NO, basta mostrar que el test no toca lo cambiado),
`bats tests/Shell`, `(cd e2e && npm run typecheck)`.

## Corrección del arquitecto (29-nov): por qué la ronda 3 volvió con CAMBIOS y qué falta
La ronda 3 NO fue rechazada por el código (los siete puntos de la revisión 2 quedaron hechos): la rechazó la compuerta
mecánica de `verificacion.txt`. Regla de la compuerta: para cada par (tarea, comando EXACTO) registrado con `verificar.sh`
sin `--rojo`, la ÚLTIMA ejecución tiene que haber salido 0. Cambiar el comando por otro parecido NO borra el rojo anterior.
Hoy hay dos comandos cuya última ejecución es roja. Lo único que falta en esta entrega es dejarlos en verde, registrados
con `verificar.sh` y con el texto del comando idéntico carácter por carácter:
1. Tarea 3: `./vendor/bin/pest --filter=AccesibilidadPublicaE2e && ./vendor/bin/pint --test tests/Feature/AccesibilidadPublicaE2eTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G tests/Feature/AccesibilidadPublicaE2eTest.php`
   Falló por PHPStan nivel 8 sobre el archivo de test (en su momento: `markTestSkipped()` sobre el `TestCall`, `expect()` con
   dos argumentos —el segundo se ignora, es un defecto real—, `->not` sin tipo, `format()` sobre `DateTimeImmutable|false` y
   un `?->` sobrante). Corrige el ARCHIVO DE TEST hasta que ese comando exacto salga 0: sin `@phpstan-ignore`, sin baseline,
   sin `@var` para tapar tipos, sin tocar `phpstan.neon` y sin quitar ni debilitar ninguna aserción (donde Pest no tenga
   tipos, usa las aserciones de PHPUnit `\PHPUnit\Framework\Assert::assert*` con su mensaje, o comprueba el `false` de forma
   explícita). `tests/` sigue fuera de las rutas de `phpstan.neon`; esto es solo para este archivo y este comando.
2. Tarea final: `cd e2e && npm run typecheck && BASE_URL=http://127.0.0.1:8155 npx playwright test --config playwright.publico.config.ts`
   Falló porque el MariaDB temporal ya estaba detenido (las páginas del panel necesitan sesión en base). Levanta la base
   (migrada y poblada) y la aplicación en el puerto 8155 como en la Tarea 5 y vuelve a correr ESE comando exacto hasta verde.
Orden obligatorio de cierre (corrige la frase «Al terminar `docker stop`» de la Tarea 5, que indujo el error): primero TODAS las
verificaciones que necesitan la base o el servidor (incluidas la verificación final completa y los dos escáneres); SOLO DESPUÉS
`docker stop a11y-publica-mariadb` y detener el servidor; y como última entrada, registrada con la tarea `final`,
`docker ps -a --format "{{.Names}}" | grep -c a11y-publica-mariadb; git status --short` (debe dar 0 y nada sin commitear).
Después de detener la base no se registra ningún comando que la necesite. No reescribas ni recortes `verificacion.txt`.
Si al corregir el test cambia algún archivo, commitéalo (mensaje en español) antes de la entrada final. Nada más está pendiente:
no rehagas tareas ya aprobadas ni amplíes el alcance.

## Fuera de alcance
- Quitar `--with-deps` de `playwright install` (depende de validar la imagen dorada del ci-xeon): déjalo exactamente como está.
- Lighthouse (segunda fase).
- Configurar el check requerido en GitHub (ramas protegidas / rulesets).
- Llevar `rutas:publicas` a laravel-muni-shared (otra entrega; solo se deja el comentario en el docblock).
- Tocar las ramas `bugfix/ejemplos-sin-forma-de-secreto-20261128` y `feature/scaffold-propagar-20261128`.
- Cambiar los umbrales o reglas de `accesibilidad.spec.ts` existente, o los paneles de Filament.
- push, PR, merge, tags (los hace el arquitecto).

PLAN_LISTO
