# Plan: subir Filament a ^5.12.3 por avisos de seguridad (hefesto-scaffold)

Rama `feature/filament-5-12-2-seguridad`, worktree `/home/cesar/ai-worktrees/hefesto-filament-5122`, base
`origin/develop` @ `a62d497a`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
No tocar el PR #162 (`feature/deps-ultimo`, otra sesión).
Objetivo: **Filament ^5.12.3** (v5.12.3 publicada en Packagist; 5.12.0 de la PR #162 no cierra los avisos). El slug y
el nombre de la rama conservan `5-12-2` solo por continuidad de rutas; no indican la versión destino.

> **Actualización 1-dic 16:45:** el `install` de la base y el `--dry-run` sí se ejecutaron (ver «Ensayo real» en el
> Diagnóstico); el update real, PHPStan y Pest quedaron sin ensayar por la pausa de carga. Sin docker (dev-8d).
>
> **ESTADO ORIGINAL: BORRADOR, SIN SELLAR.** El ensayo del update (Tarea 1 en seco) quedó **pendiente de ejecutar antes de
> sellar**: el 1-dic 13:55 el coordinador pausó toda carga pesada en el Xeon (memoria crítica) y no llegó a correr ni el
> `composer install` de la base. Antes de sellar, el arquitecto debe: (1) instalar vendor de la base, (2) ensayar el
> comando de la Tarea 1, (3) correr PHPStan completo y la suite Feature con el lock nuevo, (4) volcar las roturas reales
> en el Diagnóstico y en la Tarea 2, (5) poner `PLAN_LISTO` como última línea y sellar.

## Diagnóstico

Verificado sin ejecutar nada pesado (lectura de archivos, `composer audit --locked` y metadatos de Packagist/GitHub):

- `composer.json:19` exige `"filament/filament": "^5.10.1"`; `composer.lock` fija todos los `filament/*` en `v5.11.0`
  (`filament/upgrade` dev en `v5.10.1`, `composer.json:34` `^5.0`). `livewire/livewire` llega transitivo en `v4.4.8`.
- `composer audit --locked` sobre la base sale **1** con **18 avisos, todos de `filament/*`** (actions 5, filament 3,
  forms 5, notifications 1, schemas 1, support 1, tables 2): bypass de autorización en acciones montadas, XSS y
  adjuntos privados de RichEditor, enumeración de correos en el login, pivots ocultos, mezcla de tenancy en peticiones
  Livewire agrupadas, inyección de fórmulas en exportaciones, etc. Todos se cierran en `>= 5.12.1`.
- **Symfony y league/csv ya están sanos en esta base**: `symfony/http-kernel`, `routing`, `mailer`, `html-sanitizer`,
  `http-foundation`, `mime` en `v8.1.12`; `league/csv` en `9.29.1` (el aviso de CharsetConverter afecta `<9.29.1`).
  El riesgo es al revés: `filament/support 5.12.3` pide `symfony/html-sanitizer ^7.0|^8.0` y `symfony/console`
  `^7.0|^8.0`, y `symfony/* 8.2.0` salió el 28-nov, así que un `--with-dependencies` sin freno lleva Symfony a 8.2.
  Por eso la Tarea 1 fija **todo `symfony/*` 8.x a `~8.1.0`** (≥8.1.0 <8.2.0) con `--with`.
- `filament/support 5.12.3` exige `livewire/livewire ^4.4.9` → entra `v4.4.10` (24-nov).
  `bezhansalleh/filament-shield 4.2.0` (`composer.json:18`, `~4.2.0`, fijado a propósito) declara
  `filament/filament ^4.0|^5.0`: no hace falta moverlo.
- **Livewire 4.4.10** (`src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:195`):
  `if ($this->routeContext !== $this->getRouteContext($route)) abort(404);` con
  `getRouteContext() = ['uri' => $route->uri(), 'domain' => $route->getDomain()]` y `routeContext = memo.route`.
  El helper `actualizacionLivewireDesde()` de `tests/Feature/MfaProtegeAccionesTest.php:119-151` reetiqueta
  `memo.path` (`:138`) y `memo.method` (`:139`) pero no `memo.route` → los tres casos que lo usan (`:185`, `:198`,
  `:206`) recibirán **404** en vez de redirección/200. El `match()` de `:128` descarta la ruta que ya resuelve: basta
  capturarla. (Arreglo idéntico ya aprobado en calify-fit-api, commit `add9d5b`.)
  `tests/Feature/UnaSolaPuertaDeAccesoTest.php:131-166` toma el snapshot de un GET real a `/admin/login` sin
  reetiquetar: no debería verse afectado (confirmar en el ensayo).
- **TOTP:** este repo no tiene TOTP (no hay `totp`/`google2fa`/`authenticator` en `app/`, `config/`, `routes/`,
  `resources/views`; el segundo factor es código por correo, `app/Http/Middleware/TwoFactorAuthentication.php`). El
  aviso de «contraprueba con usuario con TOTP configurado» venía de otro repo y **no aplica aquí** salvo que el ensayo
  muestre lo contrario.
- **`getPanel()` nulable:** en 5.12.3 el docblock de la fachada pasó de `@method static Panel getPanel(...)` a
  `Panel | null` (`packages/panels/src/Facades/Filament.php:96`). En las rutas que analiza PHPStan (`app`, `tools`,
  `generador`, `presets`, ver `phpstan.neon`) **no hay ninguna llamada a `Filament::getPanel(`** (grep vacío); los
  usos están en `tests/` (`ArcopListoTest.php:26,64`, `SinCdnDeTercerosTest.php:19`, `PanelComoUnaSolaAplicacionTest.php:50,56,64`,
  `ArquitecturaDelPanelTest.php:58,73,93`, etc.), que PHPStan no analiza y que en runtime no cambian. Si el ensayo de
  PHPStan muestra algún error por eso, se corrige con `?? throw new \LogicException('panel admin no registrado')`,
  nunca con baseline ni `ignoreErrors`.
- **Assets versionados:** `public/js/filament/**` y `public/css/filament/**` están en git (48 archivos). El
  `post-autoload-dump` corre `php artisan filament:upgrade`, que los regenera: van en el mismo commit que el lock
  (en calify cambiaron ~16 archivos, `rich-editor.js` y `file-upload.js` incluidos).
- **Plantilla del generador:** el generador no tiene plantilla propia de `composer.json`; el proyecto generado hereda
  el `composer.json` raíz del scaffold (`generador/Operaciones/FusionarJson.php` solo fusiona claves de presets, y
  ningún preset declara `filament/*`, `symfony/*` ni `league/csv`). Lo único más que declara Filament es el paquete
  interno `packages/hefesto-php/composer.json:21` (`require-dev` `^5.10.1`) y su `suggest` (`:30`, «probado con
  ^5.10.1»), más `packages/hefesto-php/README.md:82`. Se suben a `^5.12.3` (no tienen lock versionado).
- `CLAUDE.md:422-423` documenta `livewire/livewire v4.4.7` y `filament/filament v5.10.1`: se actualiza a lo que
  quede en el lock.
- CI (`.github/workflows/ci.yml:160`) corre `composer audit --no-dev --format=plain`; aquí se exigen las dos variantes
  (con y sin dev) en 0.

- **Ensayo real del arquitecto (1-dic, 16:40, base `a62d497a`, vendor instalado):**
  - `composer audit --locked` → 18 avisos / 7 paquetes `filament/*` (confirmado).
  - `--dry-run` del comando de la Tarea 1 (con `--with filament/filament:^5.12.3` en vez de editar `composer.json`)
    → salida 0, **36 actualizaciones, 0 instalaciones, 0 bajas**: todos los `filament/*` `v5.11.0 → v5.12.3`
    (`filament/upgrade` `v5.10.1 → v5.12.3`), `livewire/livewire v4.4.8 → v4.4.10`, `league/csv 9.29.1 → 9.30.1`,
    `symfony/*` solo dentro de 8.1 (`console 8.1.12`, `finder/html-sanitizer/http-foundation/http-kernel/string
    8.1.13`, `process 8.1.12`), y arrastre dentro de serie: `blade-ui-kit/blade-icons 1.11.0`,
    `composer/class-map-generator 1.9.0`, `eloquent-power-joins 4.3.6`, `laravel/prompts v0.3.28`, `league/uri*
    7.10.1`, `masterminds/html5 2.12.0`, `nette/php-generator v4.2.4`, `openspout v4.33.0`,
    `paragonie/constant_time_encoding v3.1.5`, `phpstan/phpstan 2.3.7`, `rector/rector 2.9.2` (dev, por
    `filament/upgrade`), `spatie/invade 2.2.0`, `symfony/polyfill-php85 v1.44.0`, `ueberdosis/tiptap-php 2.2.1`.
    **Ningún** `symfony/*` a 8.2, ningún salto mayor; `laravel/framework` y `mockery` quedan fijos (raíz). Esta lista
    es la esperada: si el comando real difiere en algo fuera de serie, `bloqueo.md`.
  - El update real, PHPStan y Pest **no se llegaron a ensayar**: dev-ec pausó la carga (load 37) antes de lanzarlos.
    Las roturas de la Tarea 2 (helper `memo.route`, `getPanel()` nulable) son las del diagnóstico por lectura; el
    rojo de la Tarea 2 lo confirma o lo descarta. **`phpstan/phpstan` sube 2.3.1 → 2.3.7**: puede traer errores
    nuevos de PHPStan ajenos a Filament; se corrigen en código (nunca baseline ni `ignoreErrors`) y se enumeran en
    `reporte.md` con la regla de PHPStan que los marca.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una subida de versión de dependencias más un arreglo de un
  helper de test; no hay estructura de código nueva que diseñar.

## Reglas duras para el constructor

- Solo se tocan: `composer.json`, `composer.lock`, los assets que regenere `filament:upgrade`/`vendor:publish`
  (`public/js/filament/**`, `public/css/filament/**`, y lo que publique `hefesto-ui-filament` si cambia),
  `tests/Feature/MfaProtegeAccionesTest.php`, `packages/hefesto-php/composer.json`, `packages/hefesto-php/README.md`,
  `CLAUDE.md` (solo la tabla de versiones), y los arreglos mínimos que exija un test o PHPStan roto **por la subida**
  (cada uno enumerado en `reporte.md` con su causa). Nada de refactors ni otras dependencias.
- Prohibido `composer update` sin lista de paquetes y prohibido `-W`/`--with-all-dependencies`. Solo el comando de la
  Tarea 1. Prohibido llevar cualquier `symfony/*` a 8.2, Laravel, Livewire 5 o `filament-shield` fuera de `~4.2.0`.
- Todo lo pesado (composer install/update, pest, phpstan, docker) va por `~/bin/carga-segura <nombre> -- <cmd>` y se
  registra con `bash $S/verificar.sh`. **PROHIBIDO** exportar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o
  cualquier `CARGA_*`. Si `carga-segura` espera, se espera. seguridad-graneros tiene prioridad de carga: no competir.
- `verificacion.txt` no se edita nunca a mano. Si un comando sale distinto de 0, se corrige la causa y se repite **el
  mismo comando, letra por letra**, con el mismo número de tarea.
- Comandos largos en segundo plano y esperar (que no los mate el límite de tiempo de la herramienta).
- No leer ni imprimir `.env` ni secretos. Sin push, sin PR, sin merge.
- Commits en español con el porqué, `git commit --only -- <rutas>`, **sin `Co-Authored-By`** ni mención a IA.
- Si Composer no resuelve, o propone Symfony 8.2 o una versión mayor de algo: no se fuerza; `bloqueo.md` con la
  salida literal y se para.

## Tarea 1 — Subir Filament a ^5.12.3 y dejar `composer audit` en 0

Archivos: `composer.json`, `composer.lock`, assets de `public/` regenerados.

1. Vendor de la base (si `vendor/` no existe):
   `~/bin/carga-segura hf5122-install -- composer install --no-interaction --no-progress`
   (si los scripts fallan por falta de `.env`: `cp .env.example .env && php artisan key:generate` —`.env` está
   ignorado, no se commitea— y repetir).
2. Rojo (antes de tocar nada; debe salir ≠0 y nombrar `filament/*`):
   `bash $S/verificar.sh filament-5-12-2-seguridad 1 --rojo 'composer audit --locked --format=plain'`
3. Cambio:
   - `composer.json`: `"filament/filament": "^5.12.3"` (solo esa línea).
   - Ensayo en seco y luego real, con todo Symfony 8.x frenado en 8.1:
     ```bash
     WITH=$(python3 -c 'import json; l=json.load(open("composer.lock")); print(" ".join("--with "+p["name"]+":~8.1.0" for p in l["packages"]+l["packages-dev"] if p["name"].startswith("symfony/") and p["version"].lstrip("v").startswith("8.")))')
     ~/bin/carga-segura hf5122-upd -- composer update "filament/*" livewire/livewire league/csv --with-dependencies $WITH --with "league/csv:^9.30.0" --no-interaction --no-scripts --dry-run
     ```
     Si el `--dry-run` muestra cualquier `symfony/*` → 8.2, cualquier salto de versión mayor, o `laravel/framework`
     moviéndose de serie, NO se ejecuta: `bloqueo.md` con la salida. Si está limpio, el mismo comando sin `--dry-run`.
   - `~/bin/carga-segura hf5122-install -- composer install --no-interaction --no-progress` (con scripts: regenera
     autoload, `filament:upgrade` y los assets publicados).
4. Verde (todos con `verificar.sh … 1`):
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked --format=plain'` → salida 0, «No security vulnerability advisories found».
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked --no-dev --format=plain'` → salida 0.
   - Aserción de versiones del lock:
     ```
     bash $S/verificar.sh filament-5-12-2-seguridad 1 'python3 -c "import json; l=json.load(open(\"composer.lock\")); v={p[\"name\"]:tuple(int(x) for x in p[\"version\"].lstrip(\"v\").split(\".\")[:3]) for p in l[\"packages\"]+l[\"packages-dev\"] if p[\"version\"].lstrip(\"v\")[:1].isdigit()}; f=[n for n in v if n.startswith(\"filament/\") and n!=\"filament/upgrade\"]; assert f and all(v[n]>=(5,12,3) for n in f), {n:v[n] for n in f}; assert v[\"livewire/livewire\"]>=(4,4,10), v[\"livewire/livewire\"]; s={n:x for n,x in v.items() if n.startswith(\"symfony/\") and x[0]==8}; assert all(x[:2]==(8,1) for x in s.values()), s; assert all(v[n]>=(8,1,12) for n in [\"symfony/http-kernel\",\"symfony/routing\",\"symfony/mailer\",\"symfony/html-sanitizer\"]); assert v[\"league/csv\"]>=(9,30,0), v[\"league/csv\"]; assert v[\"bezhansalleh/filament-shield\"][:2]==(4,2); print(\"versiones-ok\")"'
     ```
     → imprime `versiones-ok`.
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer validate --no-check-publish'` → salida 0.
5. `reporte.md`: lista `paquete viejo → nuevo` de `git diff origin/develop -- composer.lock`, señalando todo lo que
   no sea `filament/*`/`livewire/livewire`, y los assets regenerados.
6. Commit: `git commit --only -m "fix(seguridad): sube Filament a 5.12.3 por 18 avisos contra versiones anteriores a 5.12.1" -- composer.json composer.lock public/js/filament public/css/filament` (+ cualquier otro asset regenerado, enumerado).

## Tarea 2 — Tests y PHPStan rotos por la subida

Archivo principal: `tests/Feature/MfaProtegeAccionesTest.php`.

Entorno de pruebas (orden de dev-8d, 1-dic: **sin docker ni navegador**; PROHIBIDO levantar contenedores, usar
`make test`, `tools/dev/test-aislado.sh` o cualquier stack):
- SQLite en memoria, sin servicios: `E="DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:"`. `phpunit.xml:31` fuerza
  `DB_DATABASE=sistema_test`, pero `DB_URL` manda sobre `database` (comprobado con `ConfigurationUrlParser`:
  `sqlite:///:memory:` → `database=':memory:'`). Caché, sesión y cola ya van en `array`/`sync` (`phpunit.xml:34-42`).
- Si las migraciones o un test no corren en SQLite por algo **del motor** (no de la subida), ese test queda al CI de
  GitHub del PR (que corre la suite completa con MariaDB): se anota en `reporte.md` con la salida literal, sin
  excluirlo del repo ni marcarlo como `skip`.

1. Rojo (con el lock nuevo y el helper viejo, los 3 casos del endpoint deben fallar con 404):
   `bash $S/verificar.sh filament-5-12-2-seguridad 2 --rojo "~/bin/carga-segura hf5122-pest -- env $E php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php"`
2. Arreglo exacto en `actualizacionLivewireDesde()`:
   - `:128` → `$ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));`
   - después de `:139` → `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];`
     (el orden de claves importa: Livewire compara con `!==`).
   - Actualizar el docblock del helper (`:109-117`) con una línea: Livewire ≥4.4.10 exige que `memo.route`
     coincida con la ruta de `memo.path` (si no, 404).
   - No se tocan las aserciones (`assertRedirect(route('mfa.verify'))`, `assertOk()`): siguen siendo el candado.
3. Verde: el mismo comando sin `--rojo`
   `bash $S/verificar.sh filament-5-12-2-seguridad 2 "~/bin/carga-segura hf5122-pest -- env $E php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php"` → 7 tests verdes.
4. Resto de roturas: Pest acotado y PHPStan de la Tarea 3 (la suite completa la corre el CI del PR). Cada test que falle **por la subida**
   (p. ej. mensajes de login cambiados por el arreglo de enumeración de correos de Filament 5.12.1, `UnaSolaPuertaDeAccesoTest`,
   `LimiteDeIntentosDelPanelTest`, assets) se arregla con el cambio mínimo que preserve la intención de seguridad del
   test (nunca debilitar una aserción de autorización, MFA, CSP o enumeración) y se enumera en `reporte.md` con la causa
   (enlace al aviso o al cambio de Filament/Livewire). PHPStan: si aparece `Panel|null` en código analizado →
   `?? throw new \LogicException('panel admin no registrado')`; sin baseline ni `ignoreErrors` nuevos.
5. Commit: `git commit --only -m "test(mfa): fija memo.route en el snapshot reetiquetado para Livewire 4.4.10" -- tests/Feature/MfaProtegeAccionesTest.php`
   (otros arreglos, en commits propios con su porqué).

## Tarea 3 — Paquete interno, documentación y verificación completa

1. `packages/hefesto-php/composer.json:21` → `"filament/filament": "^5.12.3"`; `:30` «probado con ^5.12.3».
   `packages/hefesto-php/README.md:82` → `^5.12.3`. `CLAUDE.md:422-423` → versiones reales del lock
   (`livewire/livewire`, `filament/filament`).
   `bash $S/verificar.sh filament-5-12-2-seguridad 3 'composer validate --no-check-publish packages/hefesto-php/composer.json && ! grep -rn "5\.10\.1" packages/hefesto-php/composer.json packages/hefesto-php/README.md && echo paquete-ok'` → `paquete-ok`.
2. PHPStan nivel 8 completo:
   `bash $S/verificar.sh filament-5-12-2-seguridad 3 '~/bin/carga-segura hf5122-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `[OK] No errors`.
3. Pint: `bash $S/verificar.sh filament-5-12-2-seguridad 3 './vendor/bin/pint --test'` → salida 0.
4. Pest **acotado** (orden de dev-8d: la suite completa la corre el CI del PR, no el Xeon). Solo los archivos que
   tocan Filament, Livewire, el panel o el MFA, en SQLite en memoria (entorno de la Tarea 2):
   `bash $S/verificar.sh filament-5-12-2-seguridad 3 "~/bin/carga-segura hf5122-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PanelComoUnaSolaAplicacionTest.php tests/Feature/SinCdnDeTercerosTest.php tests/Feature/ArcopListoTest.php"` → sin `failed`.
   (Si alguno de esos archivos no existe, se quita de la lista y se anota en `reporte.md`; si falla **solo por el
   motor SQLite** y también falla igual con el lock de `origin/develop`, queda al CI con la evidencia en `reporte.md`.)
   La suite Feature completa con MariaDB **queda al CI de GitHub** del PR; no se corre en el Xeon.
5. Escáneres: `bash $S/verificar.sh filament-5-12-2-seguridad final 'red-team-fuzzer .'` y
   `bash $S/verificar.sh filament-5-12-2-seguridad final 'universal-pattern-detector --with-semgrep .'` → salida 0.
6. Cierre:
   - `bash $S/verificar.sh filament-5-12-2-seguridad final 'composer audit --locked --format=plain'` → salida 0.
   - `bash $S/verificar.sh filament-5-12-2-seguridad final 'git log --format=%B origin/develop..HEAD | grep -ciE "co-authored|generated with" | grep -qx 0 && echo sin-atribucion'` → `sin-atribucion`.
   - `bash $S/verificar.sh filament-5-12-2-seguridad final 'test -z "$(git status --porcelain -- composer.json composer.lock app config public resources routes tests packages CLAUDE.md)" && echo limpio'` → `limpio`.
   - Commit: `git commit --only -m "chore(deps): alinea hefesto/php y la documentación con Filament 5.12.3" -- packages/hefesto-php/composer.json packages/hefesto-php/README.md CLAUDE.md`.

## Fuera de alcance

- PR #162 (`feature/deps-ultimo`) y cualquier otra rama.
- Symfony 8.2, Laravel, Livewire 5, `filament-shield` fuera de `~4.2.0`, y cualquier dependencia que `composer audit`
  no nombre (salvo las que Composer mueva como dependencia directa de Filament/Livewire dentro de su serie).
- TOTP (no existe en este repo).
- Push, PR, merge, tag y despliegue (los hace el arquitecto tras `revisar`).
- E2E de Playwright, la suite `Generador` y la suite Feature completa con MariaDB (las corre el CI del PR).
- Docker, contenedores y navegador en el Xeon (prohibidos por dev-8d para este carril).

PLAN_LISTO
