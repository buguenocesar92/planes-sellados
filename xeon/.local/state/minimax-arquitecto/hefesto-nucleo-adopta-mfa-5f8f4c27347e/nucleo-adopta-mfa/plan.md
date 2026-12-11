# Plan: el núcleo adopta hefesto/laravel-mfa 0.3.0 (`nucleo-adopta-mfa`)

- Repo: `hefesto-scaffold` (Hefesto, `~/Dev/personal`). Worktree `~/ai-worktrees/hefesto-nucleo-adopta-mfa`, rama
  `feature/nucleo-adopta-mfa`, base `origin/develop` `a62d497a`.
- Decisión de César (1-dic): el núcleo deja su MFA propio y adopta `hefesto/laravel-mfa` **0.3.0**. Spec:
  `~/ai-worktrees/hefesto-spec-pruebas-faltantes/docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md`
  §3.2 y §6. API del paquete: `~/ai-worktrees/hefesto-laravel-mfa-todos-los-canales/docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`
  (en adelante «spec MFA»).
- Zona sensible (auth, rutas, migraciones, CI). Revisión con `ARQ_REPLAN_AUTO=0`.
- Decisiones de César que este plan aplica (1-dic, noche): MFA obligatorio para dueño, admin y facturación; auditoría
  del segundo factor con la IP truncada o con hash, nunca completa; la marca de las pantallas del MFA es la paleta del
  sitio sobre `var(--hf-*)` (colores congelados: nada de hexadecimales).

## Precondiciones (el constructor las comprueba antes de tocar nada; si falla una, escribe `bloqueo.md` y para)

1. `git ls-remote --tags https://github.com/buguenocesar92/hefesto-laravel-mfa.git | grep -E 'refs/tags/v?0\.3\.0$'`
   devuelve una línea. Sin el tag **no se construye**.
2. `origin/develop` ya trae el PR de Filament 5.12 + gitleaks de dev-a3 (`composer.json` de develop pide
   `filament/filament` `^5.12.2` o mayor: el paquete lo exige). La rama se rebasa sobre ese develop antes de la Tarea 1
   (`git fetch origin && git rebase origin/develop`; si hay conflicto fuera de `.superpowers/`, `bloqueo.md`).
3. La API real de la 0.3.0 coincide con la que usan los tests de abajo (namespace `Hefesto\Mfa\…`, rutas
   `hefesto-mfa.*`, alias `hefesto-mfa`, `MarcaDeVerificacion::CLAVE` = `hefesto-mfa.verificado` con valor
   `DuenoDeCredencial::clave($usuario)` (`tipo|id`, B1 de la spec MFA), trait `Concerns\TieneCredencialesMfa`,
   columnas `authenticatable_type`/`authenticatable_id` en las tablas de credenciales, config
   `hefesto-mfa.*`, `Notifications\CodigoDeAcceso` con la propiedad privada `codigo`, `Livewire\VerificarMfa` con
   `$code`, `$metodo` y `verificar()`). Si algo difiere, **no se adaptan los tests a ojo**: `bloqueo.md` con la
   diferencia exacta (archivo:línea del paquete) y se replanifica con el arquitecto.
4. Para la Tarea 6, la 0.3.0 trae (slug `mfa-valores-cesar` del paquete): el Gate `hefesto-mfa.obligatorio` que el
   anfitrión puede redefinir, `Hefesto\Mfa\Support\RefuerzoDeSesion::cuentaConFactorFuerte($cuenta)` público, y una
   cuenta con `saveAppAuthenticationSecret()` cuenta como «con factor fuerte»; `ExigirSegundoFactor` hace el
   enrolamiento forzado (redirige a `hefesto-mfa.metodos` o `403 {"motivo":"enrolamiento"}`) y, con TOTP o passkey,
   el correo queda solo como recuperación (slug `mfa-aal2-olvido-correo`, Tareas 1 y 3). Antes de sellar, el arquitecto completa
   el dataset `tablasDeCredenciales` de la Tarea 2 con las tablas de credenciales que publican las migraciones reales
   de la 0.3.0.

## Diagnóstico

Inventario del MFA propio (leído en `a62d497a`):

**Código de la aplicación**
- `app/Http/Middleware/TwoFactorAuthentication.php:15-48`: middleware propio. Marca `auth.two_factor_verified`
  comparada como booleano (`:42`), **no atada a la cuenta**; exime `mfa.verify` y `logout` (`:37`).
- `app/Livewire/VerificarMfa.php` (299 líneas): pantalla propia.
  - `:63` y `:249` marcan la sesión con `true`.
  - `:133` guarda `two_factor_code` **en claro** (`random_int`), y `:122` lo pinta con `show_code`.
  - `:219-262` `verificar()` sin `session()->regenerate()`: fijación de sesión.
  - Topes propios con `RateLimiter` (`:89-111`, `:188-190`) leyendo `config('seguridad.*')`.
- `resources/views/livewire/verificar-mfa.blade.php` (211 líneas): vista propia.
- `app/Notifications/Auth/MfaCodeNotification.php` (30 líneas): correo del código.
- `app/Console/Commands/CodigoDeRescate.php:36-74`: `panel:codigo-de-rescate`, escribe el código en claro (`:61`).
  Choca de nombre con el comando del paquete.
- `config/mfa.php:16,32`: `enabled` y `show_code`.

**Cableado**
- `routes/web.php:4,74-82`: `GET /verificar-mfa` → `App\Livewire\VerificarMfa`, nombre `mfa.verify`, pila
  `RequestContextMiddleware`, `auth`, `sesion.acotada`, `sin-cache`, `AddCspHeaders:PoliticaDelPanel`.
- `bootstrap/app.php:139`: alias `mfa` → `TwoFactorAuthentication`. **Choca** con el alias `mfa` de
  `hefesto-laravel-acceso` (spec MFA, tabla de compatibilidad).
- `app/Providers/AppServiceProvider.php:9,241-242`: `Livewire::addPersistentMiddleware([TwoFactorAuthentication])`;
  `:259-266` fija `livewire.temporary_file_upload.middleware` y `FilePreviewController::$middleware` con `'mfa'`. El
  paquete hace las dos cosas; si el núcleo las sigue fijando, **pisa** lo del paquete.
- `app/Providers/Filament/AdminPanelProvider.php:250`: `'mfa'` en `authMiddleware`, después de `sesion.acotada`.
- `routes/api.php:25,37,45,68`: `'mfa'` en los cuatro grupos (sesión, webhook, token headless, abierto).
- `presets/inertia-react/archivos/routes/consola.php:169`: `'mfa'` en la consola Inertia (viaja al proyecto generado).

**Modelo y esquema**
- `app/Models/User.php:20`: solo `FilamentUser`. `:107-108` `two_factor_code`/`two_factor_expires_at` en
  `$fillable` (**asignables en masa**). `:115` oculta `two_factor_code`. `:123` castea `two_factor_expires_at`.
- `database/migrations/0001_01_01_000000_create_users_table.php:20-21`: las dos columnas.
- `app/Services/HeadlessApi/FilamentResourceInspector.php:38-46`: `SENSITIVE_ATTRIBUTES` no conoce las columnas
  nuevas del paquete (`app_authentication_secret`, `telegram_chat_id`, `sesiones_validas_desde`,
  `mfa_respaldo_ofrecido_en`).

**Producción y salud**
- `app/Support/Seguridad/ArranqueDeProduccion.php:81`: lee `config('mfa.enabled')`.
- `app/Filament/Pages/SaludDelSistema.php:318`: lee `config('mfa.enabled')`.
- `hefesto/laravel-shared` (`SegundoFactorEnProduccion`) ya reconoce `hefesto-mfa.enabled` y `hefesto-mfa.show_code`:
  no hay que tocarlo.

**Tests** (marca `auth.two_factor_verified` en 37 lugares)
- Prueban el código propio y desaparecen o se portan: `tests/Feature/{MfaFuerzaBrutaTest,MfaLimiteReenvioTest,
  MfaReenvioDeCodigoTest,MfaCodigoEnPantallaTest,MfaCorreoEnmascaradoTest,MfaCodeNotificationSeEnviaTest,
  EstiloDeVerificarMfaTest,CodigoDeRescateTest,CampoDelSegundoFactorTest,MfaBordesDelMontajeTest,MfaExencionesTest}.php`.
- Integración del anfitrión, se portan: `MfaProtegeAccionesTest.php` (persistente + `/livewire-{hash}/update`),
  `ApiExigeSegundoFactorTest.php` (`:58` busca `'mfa'` en la pila).
- Usan la marca vieja con `withSession(['auth.two_factor_verified' => true])`: `AccesoPanelesTest`,
  `MuestrarioDeComponentesTest`, `OnboardingControllerTest`, `OnboardingXssTest`, `PantallasAutenticadasSinCacheTest`,
  `RecordarmeNoSaltaLaContrasenaTest`, `RotarLaContrasenaCierraLasSesionesTest`, `WidgetActividadTest` y los 11 de
  `presets/inertia-react/archivos/tests/Feature/Consola/`. `PropsCompartidasSinPiiTest.php:186,215` lista columnas
  permitidas/prohibidas del usuario.
- También usan nombres viejos: `FronteraDeRolTest.php:37`, `PoliticaDeContenidoTest.php:95,261`,
  `SinCabecerasArtesanalesTest.php:98`, `SecretosFueraDeLaColaTest.php:4` (importa `MfaCodeNotification`) y
  `ApiExigeSegundoFactorTest.php:42,49` (ruta `mfa.verify` y marca `true`). Fuera de `tests/`:
  `docs/FRONTEND-INERTIA-REACT.md:98` y `tools/aplicar-frontend-inertia-react.php:371`.
- `app/Providers/AppServiceProvider.php:241-254` declara **tres** persistentes: `TwoFactorAuthentication`,
  `AcotarVidaDeSesion` y `SinCacheParaAutenticados`. Solo sale el primero.
- `.env.example:247-248`: `SEGURIDAD_CODIGOS_POR_VENTANA`/`_MINUTOS`, que solo leía la pantalla vieja.
- `e2e/tests/auth.setup.ts:22-41`: resuelve el código con `.simulator` de la pantalla propia, y `:47` espera `/admin`.
  Con el paquete, una cuenta con `mfa_respaldo_ofrecido_en` nulo pasa **una vez** por `/mfa/respaldo`
  (`OfertaDeRespaldo::corresponde()`, `ofrecer_respaldo=true`); el administrador sembrado después de migrar cae ahí.
- `.github/workflows/ci.yml:350`: pone `MFA_SHOW_CODE=true` (la variable es la misma en el paquete: se queda).

**Generador**
- El generador copia este árbol (preset `completo`) y aplica `paquete-compartido`; `tools/repos-locales.php` ya trata
  cualquier `hefesto/laravel-*`, así que basta con que `composer.json` declare el paquete y su repositorio VCS.
- `presets/completo/preset.json:4` dice «MFA obligatoria por TOTP para el panel»: es falso hoy (correo) y tras este
  carril pasa a ser «correo por omisión, TOTP y passkeys disponibles».

**Migración de datos (lo que hay en producción)**
- El MFA propio no tiene enrolamiento por cuenta: todas las cuentas usan correo. No hay TOTP ni passkeys guardados, así
  que **nadie tiene que re-enrolarse**: el correo sigue igual al adoptar el paquete.
- Lo incompatible son dos cosas. (1) `two_factor_code` en claro → la migración del paquete
  `purgar_los_codigos_mfa_en_claro` lo borra (solo obliga a pedir otro código). (2) Las sesiones vivas con
  `auth.two_factor_verified = true` → el paquete no la reconoce y pide el código **una vez**. Ese es el aviso: va en
  `CHANGELOG.md` y `README-despliegue.md`.

**Coexistencia con `hefesto-laravel-acceso`**: el núcleo no lo instala. Tras este carril el núcleo no usa ningún nombre
que choque (`mfa`, `mfa.verify`, `/verificar-mfa`, `auth.two_factor_verified`); el resto lo resuelve acceso 0.2.2.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es reemplazar código duplicado por la dependencia que ya implementa
  el Strategy de métodos (spec MFA, decisión 2); el núcleo solo cablea. Agregar una capa propia encima sería patternitis.

## Crítica del plan (Copilot, zona sensible)

Ronda 1 (1-dic noche, `copilot-worker`, cuenta personal): **OBJECIONES**, 7 puntos. Resolución:
1. Persistentes de una sola fuente y `CerrarSesionesRevocadas` exigido: **aceptada** (Tarea 1).
2. «`Closure::call` no entra al ámbito privado»: **rechazada**. `Closure::call($obj)` liga `$this` y el ámbito de la
   clase de `$obj` (manual de PHP), así que lee la propiedad privada; además la Precondición 3 fija `codigo` como
   privada en la 0.3.0.
3. Roles distinguibles y rutas del panel probadas con petición: **aceptada** (sin `super_admin` añadido; se pide
   también `/admin/usuarios`).
4. Vistas vacías y `expect(true)`: **aceptada** (vistas efectivas, publicadas o del paquete, y no vacías).
5. Candado de nombres viejos más amplio: **aceptada** (`tools`, `database`, `presets`, workflows, más extensiones y
   la plantilla de entorno).
6. Limpieza por tabla: **aceptada** (dataset por tabla con fila de otra cuenta que debe quedar). Autorización entre
   cuentas: a «Fuera de alcance», la prueban los tests del paquete.
7. `--archivo=` con `../` en `tools/repos-locales.php`: **rechazada**. Es una herramienta local que corre la persona
   con sus propios argumentos sobre su propio proyecto; no hay frontera de confianza que cruzar.
Además entra la Tarea 6 (decisión de César sobre TOTP o passkey obligatorios).

Ronda 2: **OBJECIONES**, 7 puntos. Resolución:
1. `MfaObligatorio.php` en «Archivos»: **aceptada**.
2. `dueno`/`facturacion` no sembrados: **aceptada** (el Gate mira también el nombre del rol; test de rol creado
   después de migrar).
3. Alcance existentes vs. futuras: **aceptada** (la obligación es del rol; escrito en contratos y despliegue).
4. Correo rechazado con TOTP y passkey como alternativa: **a «Fuera de alcance»**, es del paquete; el E2E lo ejercita.
5. Aplicación efectiva y `headless.token`: **aceptada en parte**. El token headless es de máquina y queda fuera
   explícitamente; la aplicación efectiva la prueban las peticiones de la Tarea 6 y el caso Livewire del E2E.
6. `two_factor_expires_at`: **aceptada** (oculto y en `SENSITIVE_ATTRIBUTES`; ya estaba fuera de `fillable`).
7. `$GITHUB_ENV` no llega al mismo paso: **aceptada** (`export` en el mismo shell).
Ronda 3: **OBJECIONES**, 3 puntos, todas **aceptadas**: total de la Tarea 2 corregido a 10; el test del despliegue
afirma cada aviso por separado (códigos borrados, sesiones que vuelven a verificar, sin re-enrolamiento, oferta de
respaldo, roles obligados); test de un rol fuera de la lista con el permiso. De paso se corrige la Tarea 3: las
bases desechables de portabilidad las levanta el arquitecto, no el constructor (prohibido docker).
Ronda 4: **OBJECIONES**, 3 puntos:
1. Petición real a la API headless: **rechazada**. El filtrado por `SENSITIVE_ATTRIBUTES` es código existente que
   este plan no toca; aquí solo se agregan nombres a la lista.
2. POST de `salir` sin marca: **aceptada** (desconecta e invalida la sesión).
3. `array_search` en `false`: **aceptada** (se afirma `$segundo` antes de comparar).
Ronda 5 (última por tope del coordinador): **OBJECIONES**, 2 puntos:
1. `two_factor_expires_at` en el contrato de `$hidden`: **aceptada**.
2. Orden en `getPersistentMiddleware()`: **rechazada**. Livewire reaplica los persistentes en el orden de la pila de
   la ruta original (la del panel), no en el de esa lista; el orden que importa ya lo afirma el test sobre
   `getAuthMiddleware()`.
**Crítica cerrada** (tope del coordinador: cinco rondas, lo pendiente es de forma o ya rechazado con motivo).

Ajuste posterior (coordinador, 1-dic noche): la 0.3.0 hace el enrolamiento forzado y el «correo solo como
recuperación» (slug `mfa-aal2-olvido-correo`, Tareas 1 y 3). Se quita el middleware propio `ExigirFactorFuerte` de
la Tarea 6 (el núcleo solo define el Gate y prueba el efecto) y `User` implementa `MustVerifyEmail` (Tarea 2).

Regla del coordinador (1-dic, después de la ronda 3): `hefesto/laravel-acceso` 0.2.0 vetada en el generador y el
núcleo; entra en la Tarea 5 (contrato y tres tests en `ReposLocalesVersionPorPaqueteTest.php`).

## Reglas de ejecución vigentes (dev-8c, César 1-dic noche)

Fuente: `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`. Mandan sobre cualquier otra mención de este plan.
- Un solo trabajo pesado a la vez en toda la sesión (constructor, Pest, PHPStan, Playwright, composer install), y nada
  nuevo con carga de 1 min ≥ 40. Todo lo pesado va envuelto en
  `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh`, por fuera de
  `verificar.sh` (`pesado-8c.sh bash $S/verificar.sh <slug> <N> '<cmd>'`), sin quitar `~/bin/carga-segura` del comando
  interno. Prohibido nice/ionice.
- Constructor: **siempre** MiniMax con la cuenta principal, también en los dos lanzamientos:
  `pesado-8c.sh env MINIMAX_CUENTAS_DIR=/var/empty bash $S/minimax-construye.sh <slug> > <log> 2>&1`.
  Ante un 429 de ritmo puro se espera 5–10 min y se reintenta. Con «Token Plan usage limit reached» (código 2056)
  MiniMax cuenta como no disponible y el constructor pasa a sonnet o haiku headless
  (`pesado-8c.sh ~/bin/carga-segura <nombre> -- env ARQUITECTO_ESTRICTO=0 claude -p --model sonnet …`). Nunca fable.
  No se sondea MiniMax. Cualquier otro fallo: mensaje exacto al coordinador.
- Crítica antes de sellar (zona sensible: auth): Copilot (`copilot-worker` con `COPILOT_CUENTA=buguenocesar92`), su
  veredicto anotado abajo en «Crítica del plan».
- Revisión: `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto`, precedida del grep `docker|inspect|_PASSWORD` sobre el material del constructor.
- PR a develop de a uno, sin tags, nunca `--delete-branch` ni `gh auth switch`; pantallas nuevas paran antes de main.

## Restricciones del constructor (todas las tareas)

- **`tools/dev/test-aislado.sh` hoy lee la clave de MariaDB del stack compartido** (`docker inspect`/`printenv`;
  lo corrige el carril `calidad-seguridad-arnes-aislado`). Hasta que ese arreglo esté en develop lo corre **solo el
  arquitecto**, y siempre con la salida recortada (`2>&1 | tail -n 40` bajo `pipefail`, como en los comandos de
  abajo), para no volcarla completa en `verificacion.txt` ni en logs. Toda entrada de `verificacion.txt` con
  `test-aislado.sh` o con el runner de `~/ai-worktrees/.runners/` es del arquitecto; el grep de `docker|inspect|_PASSWORD`
  previo a `revisar` se aplica solo a lo que tocó o ejecutó el constructor.
- **Prohibido `docker`** en cualquier forma (`docker run`, `exec`, `inspect`, `compose`, `ps`) y la inspección de
  contenedores o procesos ajenos (`/proc/<pid>/environ`, `ps e`, `cat /proc/*/cmdline`).
- **Prohibido leer el entorno o las credenciales de otros procesos o contenedores.**
- **Prohibido editar `verificacion.txt` a mano**: solo `verificar.sh` escribe ahí.
- **El motor de pruebas es fijo**: Pest con base MariaDB vía `tools/dev/test-aislado.sh`, y esos comandos los corre
  **el arquitecto**, no el constructor (el script usa docker). El constructor solo corre en el host, sin base de
  datos: `php -l`, `composer`, `vendor/bin/phpstan analyse --memory-limit=2G` y `vendor/bin/pint`. Por eso la
  construcción va en dos lanzamientos: (1) el constructor agrega **solo** los tests de aceptación de este plan y los
  commitea; el arquitecto registra los rojos; (2) el constructor implementa y el arquitecto registra los verdes. Si
  un verde falla, vuelve como ronda de CAMBIOS con la salida.

- **Fase activa del lanzamiento: antes de tocar nada, lee `.superpowers/minimax/nucleo-adopta-mfa/fase.md`.** El arquitecto la
  copia ahí desde `fase-1-tests.md` o `fase-2-implementacion.md` (anexos de este directorio) antes de cada
  lanzamiento. Su alcance manda: en la fase 1 no se escribe código de producción; en la fase 2 no se tocan los tests
  de aceptación ya commiteados. No edites `fase.md` ni sus anexos.

- Prohibido exportar o pasar cualquier `CARGA_MAX_*` (ni `CARGA_MAX_TRABAJOS`, ni `CARGA_MAX_HOLGADO`). Lo pesado va
  por `~/bin/carga-segura <nombre> -- <comando>` sin tocar sus variables.
- No leer ni editar `.env`. `.env.example` sí se edita (es plantilla versionada, sin valores secretos).
- Commits en español, sin atribución a IA, `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca `git stash`,
  nunca `HUMAN_OVERRIDE`, nunca push.
- No editar los tests de aceptación de este plan ni el arnés de la skill (`~/.claude/skills/**`).
- `composer`: credencial de solo lectura con
  `COMPOSER_AUTH="$(jq -cn --arg t "$(gh auth token --user buguenocesar92)" '{"github-oauth":{"github.com":$t}}')"`
  exportada **solo** en el comando de composer. Nunca escribir el token en un archivo ni en `auth.json`.
- **Colores congelados (César decide la paleta, 1-dic).** No se publican ni se reescriben las vistas del paquete. Si una
  vista o un estilo del MFA del núcleo hace falta, usa solo `var(--hf-*)` y componentes `x-hefesto::*`: ningún
  hexadecimal, `rgb()`/`hsl()` literal ni `font-family` fija. Lo comprueba `SinMfaPropioTest`.
- Antes de revisar: `bash $S/verificar.sh nucleo-adopta-mfa final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh nucleo-adopta-mfa final 'universal-pattern-detector --with-semgrep .'`.

## Tarea 1: dependencia, configuración y cableado

**Archivos**: `composer.json`, `composer.lock`, `config/hefesto-mfa.php` (publicado), `bootstrap/app.php`,
`app/Providers/AppServiceProvider.php`, `app/Providers/Filament/AdminPanelProvider.php`, `routes/web.php`,
`routes/api.php`, `presets/inertia-react/archivos/routes/consola.php`, `.env.example`.

**Contratos**
- `composer.json`: `"hefesto/laravel-mfa": "^0.3"` y el repositorio
  `"hefesto-mfa": {"type": "vcs", "url": "https://github.com/buguenocesar92/hefesto-laravel-mfa.git"}`.
  `COMPOSER_AUTH=… ~/bin/carga-segura adopta-mfa-composer -- composer require hefesto/laravel-mfa:^0.3 -W --no-interaction`.
  El diff de `composer.lock` solo puede agregar el paquete y sus dependencias nuevas (passkeys, webauthn, qrcode);
  ninguna otra dependencia cambia de versión mayor. Si cambia, rehacer con `--with` acotado. Única excepción
  permitida: subir `hefesto/laravel-ui` si la 0.3.0 lo exige (arreglo A4 del kit), anotándolo en el commit.
- `php artisan vendor:publish --tag=hefesto-mfa-config` (tag real de la 0.3.0) y en `config/hefesto-mfa.php` cambiar
  solo:
  - `'middleware' => ['web', 'auth', 'sesion.acotada', 'sin-cache', \Spatie\Csp\AddCspHeaders::class.':'.\App\Support\Csp\PoliticaDelPanel::class]`
    (más `\App\Http\Middleware\RequestContextMiddleware::class` delante, como la ruta vieja);
  - `'ruta_de_salida' => 'salir'`;
  - en `'middleware'` también `\App\Http\Middleware\EnsureVpnOrTunnelAccess::class.':admin'`: `/mfa/verificar`,
    `/mfa/metodos` y `/mfa/ajustes` son backoffice y quedan tras la misma frontera VPN que el panel;
  - `'destino'` queda en `null` (usa `User::homePath()`, que lleva a `/admin`);
  - `'titulo' => config('sitio.nombre')` y `'marca' => ['logo' => null, 'pie' => config('sitio.entidad.nombre')]`
    leídos con `env`/`config` sin cerrar sobre objetos (tiene que sobrevivir a `config:cache`);
  - la IP de la auditoría: si la 0.3.0 trae una clave para guardarla truncada o con hash, se fija en `truncada`
    (IPv4 /24, IPv6 /48). Si no la trae, ver Tarea 3 (observador del núcleo).
- `AdminPanelProvider`: `\Hefesto\Mfa\Http\Middleware\CerrarSesionesRevocadas::class` después de
  `AuthenticateSession` (el panel no pasa por `web`), salvo que el paquete ya lo aplique al panel; lo decide el test.
- Middleware persistente de Livewire, una sola fuente: `ExigirSegundoFactor` y `CerrarSesionesRevocadas` **los dos**
  en `getPersistentMiddleware()`. Si el paquete ya los registra, el núcleo no los repite; si falta alguno, el núcleo
  lo agrega en el mismo `Livewire::addPersistentMiddleware([...])` de `AppServiceProvider`.
  Los canales quedan con los valores del paquete (correo, TOTP, passkey y recuperación encendidos; Telegram y WhatsApp
  apagados por `MFA_TELEGRAM_ENABLED`/`MFA_WHATSAPP_ENABLED`).
- Borrar el alias `'mfa'` de `bootstrap/app.php:139` y su `use`.
- `AppServiceProvider`: quitar **solo la entrada** `TwoFactorAuthentication` de `addPersistentMiddleware` (siguen
  `AcotarVidaDeSesion` y `SinCacheParaAutenticados`), el `config()->set('livewire.temporary_file_upload.middleware', …)`
  y `FilePreviewController::$middleware = …` (el paquete los fija; conservar el comentario que explica por qué y
  apuntarlo al paquete).
- `AdminPanelProvider`: `'mfa'` → `\Hefesto\Mfa\Http\Middleware\ExigirSegundoFactor::class`, siempre después de
  `'sesion.acotada'`.
- `routes/web.php`: borrar la ruta `/verificar-mfa` y el `use App\Livewire\VerificarMfa`.
- `routes/api.php` y `consola.php`: `'mfa'` → `'hefesto-mfa'`.
- `.env.example`: el bloque de MFA nombra **todas** las `MFA_*` que lee `config/hefesto-mfa.php` (lo exige
  `EnvExampleCompletoTest.php:133-147`), con `MFA_ENABLED=true`, `MFA_SHOW_CODE=false`, `MFA_TELEGRAM_ENABLED=false`,
  `MFA_WHATSAPP_ENABLED=false`, `MFA_STEP_UP_ENABLED=false`; las de credenciales (`*_TOKEN`, `*_SECRET`, `*_KEY`)
  van vacías o comentadas.
- `tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php:49-53` tiene que seguir verde con el lock nuevo.

**Test de aceptación**: `tests/Feature/Mfa/AdopcionDelPaqueteTest.php`

```php
<?php

use App\Models\User;
use App\Support\Csp\PoliticaDelPanel;
use Filament\Facades\Filament;
use Hefesto\Mfa\HefestoMfaServiceProvider;
use Hefesto\Mfa\Http\Middleware\ExigirSegundoFactor;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;
use Livewire\Features\SupportFileUploads\FilePreviewController;
use Livewire\Mechanisms\PersistentMiddleware\PersistentMiddleware;
use Spatie\Csp\AddCspHeaders;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/** @param  array<int, mixed>  $pila */
function pilaConSegundoFactor(array $pila): bool
{
    return in_array('hefesto-mfa', $pila, true) || in_array(ExigirSegundoFactor::class, $pila, true);
}

it('carga el proveedor de hefesto/laravel-mfa', function () {
    expect(app()->providerIsLoaded(HefestoMfaServiceProvider::class))->toBeTrue();
});

it('trae correo, TOTP y passkeys encendidos y Telegram y WhatsApp apagados por omisión', function () {
    expect(config('hefesto-mfa.enabled'))->toBeTrue()
        ->and(config('hefesto-mfa.canales.email.enabled'))->toBeTrue()
        ->and(config('hefesto-mfa.canales.totp.enabled'))->toBeTrue()
        ->and(config('hefesto-mfa.canales.passkey.enabled'))->toBeTrue()
        ->and(config('hefesto-mfa.canales.recuperacion.enabled'))->toBeTrue()
        ->and(config('hefesto-mfa.canales.telegram.enabled'))->toBeFalse()
        ->and(config('hefesto-mfa.canales.whatsapp.enabled'))->toBeFalse();
});

it('el .env.example deja Telegram y WhatsApp apagados y sin credenciales', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toMatch('/^MFA_TELEGRAM_ENABLED=false$/m')
        ->and($ejemplo)->toMatch('/^MFA_WHATSAPP_ENABLED=false$/m')
        ->and($ejemplo)->toMatch('/^MFA_SHOW_CODE=false$/m')
        ->and($ejemplo)->not->toMatch('/^MFA_TELEGRAM_BOT_TOKEN=.+$/m')
        ->and($ejemplo)->not->toMatch('/^MFA_TELEGRAM_WEBHOOK_SECRET=.+$/m')
        ->and($ejemplo)->not->toMatch('/^MFA_WHATSAPP_ACCESS_TOKEN=.+$/m');
});

it('la pantalla del segundo factor es la del paquete, con la pila del panel', function () {
    $ruta = Route::getRoutes()->getByName('hefesto-mfa.verify');

    expect($ruta)->not->toBeNull()
        ->and($ruta->uri())->toBe('mfa/verificar');

    $pila = $ruta->gatherMiddleware();

    expect($pila)->toContain(
        \App\Http\Middleware\RequestContextMiddleware::class,
        'auth',
        'sesion.acotada',
        'sin-cache',
        AddCspHeaders::class.':'.PoliticaDelPanel::class,
        \App\Http\Middleware\EnsureVpnOrTunnelAccess::class.':admin',
    );

    $metodos = Route::getRoutes()->getByName('hefesto-mfa.metodos');

    expect($metodos)->not->toBeNull()
        ->and($metodos->gatherMiddleware())->toContain(\App\Http\Middleware\EnsureVpnOrTunnelAccess::class.':admin');
});

it('el panel corta las sesiones revocadas', function () {
    $pila = array_values(Filament::getPanel('admin')->getMiddleware());
    $persistentes = app(PersistentMiddleware::class)->getPersistentMiddleware();
    $corta = \Hefesto\Mfa\Http\Middleware\CerrarSesionesRevocadas::class;

    expect(in_array($corta, $pila, true) || in_array($corta, Filament::getPanel('admin')->getAuthMiddleware(), true))->toBeTrue()
        ->and(in_array($corta, $persistentes, true))->toBeTrue()
        ->and(in_array(ExigirSegundoFactor::class, $persistentes, true))->toBeTrue();
});

it('el MFA es obligatorio para dueño, admin y facturación', function (string $rol) {
    config()->set('hefesto-mfa.enabled', true);
    // Cada cuenta lleva solo el rol bajo prueba; el acceso al panel sale del permiso, no de super_admin.
    \Spatie\Permission\Models\Permission::findOrCreate('access_panel_admin', 'web');
    $papel = Role::findOrCreate($rol, 'web');
    if ($rol !== 'super_admin') {
        $papel->givePermissionTo('access_panel_admin');
    }
    app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions();
    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    expect($usuario->getRoleNames()->all())->toBe([$rol]);
    $this->actingAs($usuario)->get('/admin')->assertRedirect(route('hefesto-mfa.verify'));
    $this->actingAs($usuario)->get('/admin/usuarios')->assertRedirect(route('hefesto-mfa.verify'));
})->with(['dueno', 'administrator', 'facturacion', 'super_admin']);

it('las pantallas del MFA llevan la marca del sitio sin colores fijos', function () {
    expect(config('hefesto-mfa.titulo'))->toBe(config('sitio.nombre'))
        ->and(config('hefesto-mfa.marca.pie'))->toBe(config('sitio.entidad.nombre'));

    $usuario = User::factory()->create();
    $html = (string) $this->actingAs($usuario)->get(route('hefesto-mfa.verify'))->getContent();

    expect($html)->toContain('--hf-');
});

it('no quedan nombres que choquen con hefesto/laravel-acceso', function () {
    $alias = app('router')->getMiddleware();

    expect(Route::has('mfa.verify'))->toBeFalse()
        ->and($alias)->not->toHaveKey('mfa')
        ->and($alias)->toHaveKey('hefesto-mfa');
});

it('el panel exige el segundo factor del paquete después de acotar la sesión', function () {
    $pila = array_values(Filament::getPanel('admin')->getAuthMiddleware());
    $acotada = array_search('sesion.acotada', $pila, true);
    $mfa = array_search(ExigirSegundoFactor::class, $pila, true);

    expect($acotada)->not->toBeFalse()
        ->and($mfa)->not->toBeFalse()
        ->and($mfa)->toBeGreaterThan($acotada);
});

it('Livewire reaplica el segundo factor del paquete en cada acción', function () {
    $persistentes = app(PersistentMiddleware::class)->getPersistentMiddleware();

    expect(in_array(ExigirSegundoFactor::class, $persistentes, true))->toBeTrue()
        ->and(in_array(\App\Http\Middleware\AcotarVidaDeSesion::class, $persistentes, true))->toBeTrue()
        ->and(in_array(\App\Http\Middleware\SinCacheParaAutenticados::class, $persistentes, true))->toBeTrue()
        ->and(collect($persistentes)->contains(fn ($m): bool => str_starts_with((string) $m, 'App\\Http\\Middleware\\TwoFactor')))->toBeFalse();
});

it('la subida temporal y la vista previa exigen sesión y segundo factor', function () {
    $subida = (array) config('livewire.temporary_file_upload.middleware');

    expect($subida)->toContain('auth')
        ->and(pilaConSegundoFactor($subida))->toBeTrue()
        ->and(FilePreviewController::$middleware)->toContain('auth')
        ->and(pilaConSegundoFactor(FilePreviewController::$middleware))->toBeTrue();
});

it('las rutas de api y la consola usan el alias del paquete', function () {
    $sinMfa = collect(Route::getRoutes())
        ->filter(fn ($ruta): bool => str_starts_with($ruta->uri(), 'api/'))
        ->reject(fn ($ruta): bool => pilaConSegundoFactor($ruta->gatherMiddleware()))
        ->map(fn ($ruta): string => $ruta->uri())
        ->values()
        ->all();

    expect($sinMfa)->toBe([])
        ->and((string) file_get_contents(base_path('presets/inertia-react/archivos/routes/consola.php')))
        ->toContain("'hefesto-mfa'");
});

it('la salida queda exenta del segundo factor', function () {
    Role::findOrCreate('super_admin', 'web');
    $usuario = User::factory()->create();
    $usuario->assignRole('super_admin');

    expect(config('hefesto-mfa.ruta_de_salida'))->toBe('salir');

    // La pantalla del código ofrece salir por la ruta del núcleo, que no lleva segundo factor.
    $this->actingAs($usuario)
        ->get(route('hefesto-mfa.verify'))
        ->assertOk()
        ->assertSee('action="'.route('salir').'"', false);

    // Y el POST de salida funciona sin la marca: desconecta e invalida la sesión.
    $this->actingAs($usuario)->withSession(['clave-previa' => 'x'])
        ->post(route('salir'))
        ->assertRedirect();
    $this->assertGuest();
    expect(session('clave-previa'))->toBeNull();
});

it('un invitado que abre la pantalla del código va al ingreso del panel, no a un 500', function () {
    $this->get(route('hefesto-mfa.verify'))
        ->assertRedirect(route('filament.admin.auth.login'));
});

it('el comando de rescate es el del paquete', function () {
    $comando = Artisan::all()['panel:codigo-de-rescate'] ?? null;

    expect($comando)->not->toBeNull()
        ->and($comando::class)->toStartWith('Hefesto\\Mfa\\');
});
```

**Verificación**
- Rojo antes de tocar código: `bash $S/verificar.sh nucleo-adopta-mfa 1 --rojo 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t1 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/AdopcionDelPaqueteTest.php 2>&1 | tail -n 40"'`
- Verde: `bash $S/verificar.sh nucleo-adopta-mfa 1 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t1 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/AdopcionDelPaqueteTest.php 2>&1 | tail -n 40"'`
  → `Tests: 19 passed` (12 + revocadas + 4 roles + marca + el caso ampliado de la pantalla).

**Criterios**: todos los casos en verde; `composer.lock` sin saltos mayores ajenos al paquete; ninguna referencia a
`TwoFactorAuthentication` en `app/`, `bootstrap/` ni `routes/`.

## Tarea 2: el usuario puede registrar métodos fuertes sin exponerlos

**Archivos**: `app/Models/User.php`, `app/Services/HeadlessApi/FilamentResourceInspector.php`,
`database/factories/UserFactory.php` (solo si asigna campos del segundo factor).

**Contratos**
- `User implements FilamentUser, HasAppAuthentication, HasPasskeys` con `InteractsWithAppAuthentication` e
  `InteractsWithPasskeys` (`Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication`,
  `Filament\Auth\MultiFactor\App\Concerns\InteractsWithAppAuthentication`,
  `Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys`, `…\InteractsWithPasskeys`; los nombres exactos son los que
  documente el README de la 0.3.0).
- `use \Hefesto\Mfa\Concerns\TieneCredencialesMfa;` (B1: borra las credenciales del dueño al borrar la cuenta; no
  hay FK a `users`).
- `User` implementa también `Illuminate\Contracts\Auth\MustVerifyEmail` (con TOTP o passkey, el correo es solo
  recuperación y el paquete la exige con correo verificado). No se activa `->emailVerification()` en el panel ni el
  middleware `verified`: solo el contrato. `UserFactory` ya crea cuentas verificadas (`:30`) y tiene `unverified()`.
- `$hidden` suma `two_factor_expires_at`, `app_authentication_secret` y `telegram_chat_id`. Cast `'app_authentication_secret' => 'encrypted'`.
- `$fillable` **pierde** `two_factor_code` y `two_factor_expires_at`: el segundo factor nunca se asigna en masa.
- `SENSITIVE_ATTRIBUTES` suma `app_authentication_secret`, `telegram_chat_id`, `sesiones_validas_desde` y
  `mfa_respaldo_ofrecido_en`.

**Test de aceptación**: `tests/Feature/Mfa/UsuarioConMetodosFuertesTest.php`

```php
<?php

use App\Models\User;
use App\Services\HeadlessApi\FilamentResourceInspector;
use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys;

uses(RefreshDatabase::class);

it('el usuario puede registrar autenticador y passkey', function () {
    expect(new User)
        ->toBeInstanceOf(HasAppAuthentication::class)
        ->toBeInstanceOf(HasPasskeys::class);
});

it('el usuario verifica su correo, requisito de la recuperación por correo del paquete', function () {
    $usuario = User::factory()->create();

    expect($usuario)->toBeInstanceOf(\Illuminate\Contracts\Auth\MustVerifyEmail::class)
        ->and($usuario->hasVerifiedEmail())->toBeTrue()
        ->and(strtolower(trim((string) $usuario->routeNotificationFor('mail'))))->toBe(strtolower(trim($usuario->getEmailForVerification())))
        ->and(User::factory()->unverified()->create()->hasVerifiedEmail())->toBeFalse();
});

it('el secreto TOTP se guarda cifrado y nunca se serializa', function () {
    $usuario = User::factory()->create();
    $usuario->saveAppAuthenticationSecret('JBSWY3DPEHPK3PXP');

    $crudo = DB::table('users')->where('id', $usuario->getKey())->value('app_authentication_secret');

    expect($crudo)->not->toBeNull()
        ->and((string) $crudo)->not->toContain('JBSWY3DPEHPK3PXP')
        ->and($usuario->fresh()->getAppAuthenticationSecret())->toBe('JBSWY3DPEHPK3PXP')
        ->and($usuario->fresh()->toArray())->not->toHaveKey('app_authentication_secret');
});

it('oculta todo lo del segundo factor', function () {
    expect((new User)->getHidden())
        ->toContain('two_factor_code', 'two_factor_expires_at', 'app_authentication_secret', 'telegram_chat_id');
});

it('nadie puede asignar en masa los campos del segundo factor', function () {
    $asignables = (new User)->getFillable();

    foreach (['two_factor_code', 'two_factor_expires_at', 'app_authentication_secret', 'telegram_chat_id', 'sesiones_validas_desde'] as $campo) {
        expect($asignables)->not->toContain($campo);
    }
});

it('borrar una cuenta borra sus credenciales del segundo factor', function () {
    $usuario = User::factory()->create();
    app(\Hefesto\Mfa\Support\CodigosDeRecuperacion::class)->generar($usuario);

    $deLaCuenta = fn (): int => DB::table('mfa_recovery_codes')
        ->where('authenticatable_type', $usuario->getMorphClass())
        ->where('authenticatable_id', $usuario->getKey())
        ->count();

    expect($deLaCuenta())->toBeGreaterThan(0);

    $usuario->delete();

    expect($deLaCuenta())->toBe(0);
});

// El arquitecto completa el dataset al sellar con las tablas reales de la 0.3.0 (Precondición 4).
dataset('tablasDeCredenciales', ['mfa_recovery_codes', 'passkeys', 'mfa_dispositivos_confiables', 'mfa_canales_confirmados']);

it('borrar una cuenta no deja filas huérfanas en ninguna tabla de credenciales', function (string $tabla) {
    $usuario = User::factory()->create();
    $otro = User::factory()->create();

    expect(\Illuminate\Support\Facades\Schema::getColumnListing($tabla))->toContain('authenticatable_type', 'authenticatable_id');

    // Fila mínima por cuenta: valores neutros en las columnas NOT NULL sin valor por omisión.
    $fila = function (User $cuenta) use ($tabla): array {
        $datos = ['authenticatable_type' => $cuenta->getMorphClass(), 'authenticatable_id' => $cuenta->getKey()];
        foreach (\Illuminate\Support\Facades\Schema::getColumns($tabla) as $c) {
            if (isset($datos[$c['name']]) || $c['nullable'] || $c['default'] !== null || $c['auto_increment']) {
                continue;
            }
            $tipo = (string) $c['type_name'];
            $datos[$c['name']] = str_contains($tipo, 'int') ? 1
                : (str_contains($tipo, 'time') || str_contains($tipo, 'date') ? now() : 'x'.bin2hex(random_bytes(8)));
        }

        return $datos;
    };
    DB::table($tabla)->insert($fila($usuario));
    DB::table($tabla)->insert($fila($otro));

    $usuario->delete();

    $filas = fn (User $c): int => DB::table($tabla)->where('authenticatable_type', $c->getMorphClass())->where('authenticatable_id', $c->getKey())->count();
    expect($filas($usuario))->toBe(0)
        ->and($filas($otro))->toBe(1);
})->with('tablasDeCredenciales');

it('la API headless nunca expone los campos del segundo factor', function () {
    $sensibles = (new ReflectionClassConstant(FilamentResourceInspector::class, 'SENSITIVE_ATTRIBUTES'))->getValue();

    expect($sensibles)->toContain(
        'two_factor_code',
        'two_factor_expires_at',
        'app_authentication_secret',
        'telegram_chat_id',
        'sesiones_validas_desde',
        'mfa_respaldo_ofrecido_en',
    );
});
```

**Verificación**
- `bash $S/verificar.sh nucleo-adopta-mfa 2 --rojo 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t2 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/UsuarioConMetodosFuertesTest.php 2>&1 | tail -n 40"'`
- `bash $S/verificar.sh nucleo-adopta-mfa 2 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t2 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/UsuarioConMetodosFuertesTest.php 2>&1 | tail -n 40"'`
  → `Tests: 11 passed` (7 casos más 4 filas del dataset; si el arquitecto cambia el dataset al sellar, ajusta el total). (El segundo y el quinto caso necesita la columna de la Tarea 3: si se construye antes, el rojo es esperado y
  el verde se registra al cerrar la Tarea 3 con el mismo comando y la tarea `2`.)

**Criterios**: todos en verde; `PropsCompartidasSinPiiTest` del preset sigue sin dejar salir ninguna columna nueva
(se suman `app_authentication_secret` y `telegram_chat_id` a su lista de prohibidas en `:215`).

## Tarea 3: migraciones y datos de quienes ya usan el MFA

**Archivos**: migraciones publicadas por el paquete en `database/migrations/` (con su SQL si el paquete lo publica en
`docs/migraciones/`), `CHANGELOG.md`, `README-despliegue.md`.

**Contratos**
- Publicar con el/los tag(s) de migración que documente la 0.3.0 (en muni, `--tag=muni-mfa-migrations`; acá
  `hefesto-mfa-*`). Se conservan solo las que crean `passkeys`, `mfa_recovery_codes`, `mfa_dispositivos_confiables`,
  `mfa_settings`, `mfa_canales_confirmados` y las columnas `app_authentication_secret`, `telegram_chat_id`,
  `sesiones_validas_desde` (las **dos** migraciones, timestamp y microsegundos, en ese orden),
  `mfa_respaldo_ofrecido_en`, más `purgar_los_codigos_mfa_en_claro`. `mfa_settings` y las demás que vengan con tag
  propio (`hefesto-mfa-migracion-ajustes`, `-dispositivos`, `-canales`, `-telegram`, `-respaldo` o los que documente
  la 0.3.0) se publican cada una con su tag.
  Las columnas `two_factor_code`/`two_factor_expires_at` ya existen: **no** se vuelven a crear.
- Todas deben pasar `MigracionesPortablesTest` (MariaDB y PostgreSQL, subir y bajar).
- `CHANGELOG.md` y `README-despliegue.md`, sección «Adopción de hefesto/laravel-mfa 0.3.0»: qué migraciones aplicar
  (`APLICAR_MIGRACIONES=true`, en el **mismo** despliegue y **antes de servir tráfico**: con `User implements
  HasPasskeys` el selector consulta `passkeys` y sin la tabla la pantalla da 500), que las sesiones vivas
  piden el código **una vez**, que los códigos pendientes en claro se borran (hay que pedir otro), que nadie se
  re-enrola (no había métodos por cuenta), que a las cuentas existentes la migración las deja con el respaldo
  «ya ofrecido» (registran TOTP o passkey desde «Métodos de verificación» en el menú de usuario), que las sesiones vivas
  no tienen el ingreso marcado para `CerrarSesionesRevocadas` hasta volver a entrar, y que la cookie `__Host-` del
  dispositivo confiable exige HTTPS. Más una guía corta para **sistemas ya generados** (traen su copia del MFA propio):
  los mismos pasos de las Tareas 1 a 4, en ese orden.
- `.env.example`: quitar `SEGURIDAD_CODIGOS_POR_VENTANA` y `SEGURIDAD_VENTANA_CODIGOS_MINUTOS` (y de
  `HigieneDeDespliegueTest.php:211-212`, que las exige).
- `purgar_los_codigos_mfa_en_claro` es irreversible: su `down()` no hace nada y la guía lo dice (rollback = volver al
  código anterior; los códigos pendientes ya no existen y se piden de nuevo).
- `tests/Feature/EsquemaDiagramaTest.php:11` se actualiza con las columnas y tablas nuevas.
- **IP en la auditoría (decisión de César).** Si la 0.3.0 la guarda truncada o con hash por config, basta la Tarea 1.
  Si no, el núcleo agrega `app/Observers/IpEnAuditoriaMfa.php`, registrado en `AppServiceProvider` sobre el modelo
  `Spatie\Activitylog\Models\Activity` (`creating`): solo para eventos cuyo nombre empieza con `mfa.`, agrega
  `properties.ip` con `request()->ip()` truncada (IPv4 a /24 → `203.0.113.0`; IPv6 a /48) y nunca la completa. En
  consola (sin petición) no agrega nada.

**Test de aceptación**: `tests/Feature/Mfa/MigracionDelMfaPropioTest.php`

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

it('las tablas y columnas del paquete existen tras migrar', function () {
    foreach (['passkeys', 'mfa_recovery_codes', 'mfa_dispositivos_confiables', 'mfa_settings', 'mfa_canales_confirmados'] as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue("falta la tabla {$tabla}");
    }

    foreach (['two_factor_code', 'two_factor_expires_at', 'app_authentication_secret', 'telegram_chat_id', 'sesiones_validas_desde', 'mfa_respaldo_ofrecido_en'] as $columna) {
        expect(Schema::hasColumn('users', $columna))->toBeTrue("falta users.{$columna}");
    }
});

it('la migración de datos borra los códigos que el MFA propio guardó en claro', function () {
    $usuario = User::factory()->create();
    DB::table('users')->where('id', $usuario->getKey())->update([
        'two_factor_code' => '123456',
        'two_factor_expires_at' => now()->addMinutes(5),
    ]);

    $archivos = glob(database_path('migrations/*purgar_los_codigos_mfa_en_claro*.php')) ?: [];
    expect($archivos)->toHaveCount(1);

    $migracion = require $archivos[0];
    $migracion->up();

    expect(DB::table('users')->where('id', $usuario->getKey())->value('two_factor_code'))->toBeNull();
});

it('una sesión con la marca vieja vuelve a pedir el código una vez', function () {
    config()->set('hefesto-mfa.enabled', true);
    Role::findOrCreate('super_admin', 'web');
    $usuario = User::factory()->create();
    $usuario->assignRole('super_admin');

    $this->actingAs($usuario)
        ->withSession(['auth.two_factor_verified' => true])
        ->get('/admin')
        ->assertRedirect(route('hefesto-mfa.verify'));
});

it('la auditoría del segundo factor guarda la IP truncada o con hash, nunca completa', function () {
    config()->set('hefesto-mfa.enabled', true);
    \Illuminate\Support\Facades\Notification::fake();
    $usuario = User::factory()->create();

    $this->actingAs($usuario)
        ->withServerVariables(['REMOTE_ADDR' => '203.0.113.77'])
        ->get(route('hefesto-mfa.verify'))
        ->assertOk();

    $eventos = \Spatie\Activitylog\Models\Activity::query()
        ->where(fn ($q) => $q->where('description', 'like', 'mfa.%')->orWhere('event', 'like', 'mfa.%'))
        ->get();

    expect($eventos)->not->toBeEmpty();

    foreach ($eventos as $evento) {
        $propiedades = $evento->properties->toArray();
        $json = json_encode($propiedades);

        expect($json)->not->toContain('203.0.113.77')
            ->and(($propiedades['ip'] ?? null) === '203.0.113.0'
                || preg_match('/^[0-9a-f]{64}$/', (string) ($propiedades['ip_hash'] ?? '')) === 1)->toBeTrue();
    }
});

it('el despliegue documenta la adopción', function () {
    $despliegue = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($despliegue)->toContain('hefesto/laravel-mfa')
        ->and($despliegue)->toContain('APLICAR_MIGRACIONES=true')
        ->and($despliegue)->toMatch('/antes de servir tráfico/u')
        ->and($despliegue)->toMatch('/una vez/u')
        // Cada aviso del contrato, por separado:
        ->and($despliegue)->toMatch('/códigos? (pendientes|en claro)[^\n]*(borra|purga)/iu')
        ->and($despliegue)->toMatch('/sesiones[^\n]*(volver a verificar|verificar de nuevo|pedirán el código)/iu')
        ->and($despliegue)->toMatch('/(nadie|ninguna cuenta)[^\n]*re-?enrol/iu')
        ->and($despliegue)->toMatch('/oferta[^\n]*respaldo/iu')
        ->and($despliegue)->toMatch('/(dueño|administraci[oó]n|facturaci[oó]n)[^\n]*(TOTP|passkey)/iu');
});
```

**Verificación**
- `bash $S/verificar.sh nucleo-adopta-mfa 3 --rojo 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t3 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/MigracionDelMfaPropioTest.php 2>&1 | tail -n 40"'`
- `bash $S/verificar.sh nucleo-adopta-mfa 3 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t3 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/MigracionDelMfaPropioTest.php 2>&1 | tail -n 40"'` → `Tests: 5 passed`.
- `bash $S/verificar.sh nucleo-adopta-mfa 3 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t3p -- tools/dev/test-aislado.sh adoptamfa --filter=MigracionesPortables --fail-on-skipped 2>&1 | tail -n 40"'`
  → verde y **sin omitidos**: el test se omite si faltan `PORTABILIDAD_*_HOST` (`MigracionesPortablesTest.php:93,122`);
  **el arquitecto** los fija hacia una MariaDB y una PostgreSQL desechables que levanta él (`docker run --rm`, como en
  `ci.yml`), nunca hacia la base de trabajo. El constructor no usa docker (Restricciones).

## Tarea 4: borrar el MFA propio y portar los tests

**Archivos**: borrar `app/Http/Middleware/TwoFactorAuthentication.php`, `app/Livewire/VerificarMfa.php`,
`resources/views/livewire/verificar-mfa.blade.php`, `app/Notifications/Auth/MfaCodeNotification.php`,
`app/Console/Commands/CodigoDeRescate.php`, `config/mfa.php`; comentarios y textos que nombran `/verificar-mfa`
o `mfa.verify` (`SinCacheParaAutenticados.php:27,40`, `bootstrap/app.php:112-113`, `config/csp.php:16`,
`docs/FRONTEND-INERTIA-REACT.md:98`, `tools/aplicar-frontend-inertia-react.php:371`); `e2e/tests/auth.setup.ts`
(contrato en la Tarea 5, se hace acá porque el candado lo exige); las claves de `config/seguridad.php` que solo leía la
pantalla vieja (`codigos_por_ventana`, `ventana_de_codigos_en_minutos`, si nadie más las usa). `tests/Pest.php`,
`tests/Feature/*` listados en el diagnóstico, `presets/inertia-react/archivos/tests/Feature/Consola/*`.

**Contratos**
- `tests/Pest.php` agrega exactamente:

```php
/**
 * La marca del segundo factor del paquete, atada a la cuenta: un `true` ya no vale.
 *
 * @return array<string, string>
 */
function sesionConMfa(\Illuminate\Contracts\Auth\Authenticatable $usuario): array
{
    // B1: la marca guarda el dueño como «tipo|id», no el id suelto.
    return [\Hefesto\Mfa\Support\MarcaDeVerificacion::CLAVE => \Hefesto\Mfa\Support\DuenoDeCredencial::clave($usuario)];
}
```

- Cada `withSession(['auth.two_factor_verified' => true])` pasa a `withSession(sesionConMfa($usuario))` con la cuenta
  que actúa. Donde el `withSession` está en un `beforeEach` antes de crear la cuenta (`AccesoPanelesTest.php:20`,
  `OnboardingControllerTest.php:17` con tres cuentas, `MuestrarioDeComponentesTest.php:23`,
  `PropsCompartidasSinPiiTest.php:152`), se mueve a cada caso, después de crear la cuenta.
- `config()->set('mfa.enabled', …)` también en `UnaSolaPuertaDeAccesoTest.php:41`,
  `LimiteDeIntentosDelPanelTest.php:31`, `VidaDeSesionTest.php:23` y `RecordarElCorreoNoLaSesionTest.php:30`.
- Se borra `resources/views/emails/auth/mfa.blade.php` (plantilla de la notificación vieja).
- Comentarios de `presets/inertia-react/archivos/routes/consola.php:36` que nombran `/verificar-mfa`. Cada `session()->put('auth.two_factor_verified', true)` pasa a `MarcaDeVerificacion::marcar()` después de
  `actingAs`. `config()->set('mfa.enabled', …)` → `config()->set('hefesto-mfa.enabled', …)`.
- `MfaProtegeAccionesTest.php` se **porta**, no se borra: `TwoFactorAuthentication::class` →
  `ExigirSegundoFactor::class`, `App\Livewire\VerificarMfa` → `Hefesto\Mfa\Livewire\VerificarMfa`,
  `route('mfa.verify')` → `route('hefesto-mfa.verify')`. Conserva los seis casos, incluida la contraprueba 200.
- `ApiExigeSegundoFactorTest.php` se porta: la búsqueda de `'mfa'` en la pila pasa a `'hefesto-mfa'`.
- También se portan `FronteraDeRolTest`, `PoliticaDeContenidoTest`, `SinCabecerasArtesanalesTest` y
  `SecretosFueraDeLaColaTest` (este último cubre `Hefesto\Mfa\Notifications\CodigoDeAcceso`, que tiene que seguir
  implementando `ShouldBeEncrypted`).
- Los once tests del código propio se borran **solo** si el paquete tiene el equivalente; el mensaje del commit nombra
  el test del paquete que lo cubre (fuerza bruta, reenvío, código en pantalla, correo enmascarado, notificación,
  rescate, bordes). Lo que sea del anfitrión (CSP y `no-store` de la pantalla del código, exención de `salir`) se porta
  a `tests/Feature/Mfa/` contra `hefesto-mfa.verify`.

**Test de aceptación**: `tests/Feature/Mfa/EndurecimientoIntegradoTest.php`

```php
<?php

use App\Models\User;
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Notifications\CodigoDeAcceso;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.show_code', false);
    Role::findOrCreate('super_admin', 'web');
    Notification::fake();
});

function adminDePrueba(): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole('super_admin');

    return $usuario;
}

function ultimoCodigoEnviadoA(User $usuario): string
{
    $codigo = null;

    Notification::assertSentTo($usuario, CodigoDeAcceso::class, function (CodigoDeAcceso $aviso) use (&$codigo): bool {
        $codigo = (fn () => $this->codigo)->call($aviso);

        return true;
    });

    return (string) $codigo;
}

it('el canal por omisión es el correo y el código guardado no es el enviado', function () {
    $usuario = adminDePrueba();
    $this->actingAs($usuario);

    livewire(VerificarMfa::class)->assertSet('metodo', 'email');

    $codigo = ultimoCodigoEnviadoA($usuario);
    $guardado = DB::table('users')->where('id', $usuario->getKey())->value('two_factor_code');

    expect($codigo)->toMatch('/^\d{6}$/')
        ->and($guardado)->not->toBeNull()
        ->and($guardado)->not->toBe($codigo);
});

it('la marca de una cuenta no vale para otra en la misma sesión', function () {
    $a = adminDePrueba();
    $b = adminDePrueba();

    // Una marca válida de A (no un valor mal formado) no sirve para B.
    $this->actingAs($b)
        ->withSession(sesionConMfa($a))
        ->get('/admin')
        ->assertRedirect(route('hefesto-mfa.verify'));

    $this->actingAs($b)
        ->withSession(sesionConMfa($b))
        ->get('/admin')
        ->assertSuccessful();
});

it('verificar el código regenera la sesión y marca la cuenta', function () {
    $usuario = adminDePrueba();
    $this->actingAs($usuario);

    $componente = livewire(VerificarMfa::class);
    $codigo = ultimoCodigoEnviadoA($usuario);
    $antes = session()->getId();

    $componente->set('code', $codigo)->call('verificar')->assertRedirect('/admin');

    expect(session()->getId())->not->toBe($antes)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('los códigos erróneos tienen tope, anulan el código y no marcan la sesión', function () {
    $usuario = adminDePrueba();
    $this->actingAs($usuario);

    $componente = livewire(VerificarMfa::class);
    $codigo = ultimoCodigoEnviadoA($usuario);
    $malo = $codigo === '000000' ? '111111' : '000000';

    foreach (range(1, 6) as $intento) {
        $componente->set('code', $malo)->call('verificar');
    }

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    // Pasado el tope por minuto, lo que rechaza el código correcto es la anulación tras 5 fallos, no el freno.
    $this->travel(61)->seconds();
    $componente->set('code', $codigo)->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('sin la marca, el panel manda a la pantalla del paquete', function () {
    $this->actingAs(adminDePrueba())
        ->get('/admin')
        ->assertRedirect(route('hefesto-mfa.verify'));
});
```

**Test de aceptación (candado del código viejo)**: `tests/Feature/Mfa/SinMfaPropioTest.php`

```php
<?php

it('no queda el MFA propio del núcleo', function () {
    foreach ([
        'App\\Http\\Middleware\\TwoFactorAuthentication',
        'App\\Livewire\\VerificarMfa',
        'App\\Notifications\\Auth\\MfaCodeNotification',
        'App\\Console\\Commands\\CodigoDeRescate',
    ] as $clase) {
        expect(class_exists($clase))->toBeFalse("sigue existiendo {$clase}");
    }

    expect(file_exists(config_path('mfa.php')))->toBeFalse()
        ->and(file_exists(resource_path('views/livewire/verificar-mfa.blade.php')))->toBeFalse();
});

it('las vistas del MFA en el núcleo no fijan colores ni fuentes', function () {
    // Las vistas que de verdad pinta la pantalla: las publicadas en el núcleo si existen, si no las del paquete.
    $publicadas = glob(resource_path('views/vendor/hefesto-mfa/{,*/,*/*/}*.blade.php'), GLOB_BRACE) ?: [];
    $vistas = $publicadas !== []
        ? $publicadas
        : (glob(base_path('vendor/hefesto/laravel-mfa/resources/views/{,*/,*/*/}*.blade.php'), GLOB_BRACE) ?: []);

    expect($vistas)->not->toBeEmpty();

    foreach ($vistas as $vista) {
        expect((string) file_get_contents($vista))
            ->not->toMatch('/#[0-9a-fA-F]{3,8}\\b|\\b(rgb|rgba|hsl|hsla|oklch)\\(|font-family\\s*:/');
    }
});

it('ningún archivo del núcleo ni del generador usa la marca, la ruta ni el alias viejos', function () {
    $raices = ['app', 'bootstrap', 'config', 'routes', 'resources', 'tests', 'tools', 'database', 'presets', 'e2e/tests', '.github/workflows'];
    $hallazgos = [];

    foreach ($raices as $raiz) {
        $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path($raiz), FilesystemIterator::SKIP_DOTS));

        foreach ($iterador as $archivo) {
            $ruta = $archivo->getPathname();

            if (! $archivo->isFile() || ! preg_match('/\.(php|ts|tsx|js|json|ya?ml)$/', $archivo->getFilename())
                || str_contains($ruta, '/tests/Feature/Mfa/') || str_ends_with($ruta, '/config/hefesto-mfa.php')) {
                continue;
            }

            $texto = (string) file_get_contents($ruta);

            if (preg_match('/auth\.two_factor_verified|(?<![\w.-])mfa\.verify\b|[\'"]mfa[\'"]|config\([\'"]mfa\.|verificar-mfa/', $texto) === 1) {
                $hallazgos[] = substr($ruta, strlen(base_path()) + 1);
            }
        }
    }

    $plantilla = (string) file_get_contents(base_path('.env' . '.example'));
    if (preg_match('/auth\.two_factor_verified|verificar-mfa|^SEGURIDAD_CODIGOS_/m', $plantilla) === 1) {
        $hallazgos[] = 'plantilla de entorno';
    }

    expect($hallazgos)->toBe([]);
});
```

**Verificación**
- Los comandos con `test-aislado.sh` de esta y todas las tareas los corre el arquitecto (Restricciones).
- `bash $S/verificar.sh nucleo-adopta-mfa 4 --rojo 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t4 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/SinMfaPropioTest.php 2>&1 | tail -n 40"'`
- `bash $S/verificar.sh nucleo-adopta-mfa 4 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t4 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa 2>&1 | tail -n 40"'` → todos verdes.
- `bash $S/verificar.sh nucleo-adopta-mfa 4 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t4s -- tools/dev/test-aislado.sh adoptamfa 2>&1 | tail -n 40"'` →
  suite completa verde (incluye `MfaProtegeAccionesTest`, `ApiExigeSegundoFactorTest`, `HeadlessApi*`: el token
  headless no autentica sesión y debe seguir pasando sin segundo factor).

## Tarea 5: producción, salud, E2E de ingreso, generador y documentación

**Archivos**: `app/Support/Seguridad/ArranqueDeProduccion.php`, `app/Filament/Pages/SaludDelSistema.php`,
`presets/completo/preset.json`, `README.md`, `.ai/rules/middleware-del-panel.md`, `.ai/rules/cabeceras-y-csp.md`,
`app/Providers/Filament/AdminPanelProvider.php` (menú de usuario). `auth.setup.ts` ya quedó hecho en la Tarea 4 con
el contrato de abajo.

**Contratos**
- `ArranqueDeProduccion::problemasDelSegundoFactor()` y `SaludDelSistema` leen `hefesto-mfa.enabled`.
- `auth.setup.ts`: tras el login, si la URL incluye `/mfa/verificar`, lee el código de `[data-codigo-de-prueba]`
  (el `show_code` del paquete, que solo pinta con `APP_ENV` `local`/`testing`), lo escribe en el campo del código y
  envía. Si después cae en `/mfa/respaldo` (oferta única de la cuenta nueva), pulsa el botón de continuar
  (`wire:click="continuar"`) y sigue hasta `/admin`. El mensaje de error si falta el código conserva su texto actual,
  ajustado a la variable `MFA_SHOW_CODE` del paquete. Se ejercita de verdad en `e2e-mfa-nucleo` (Tarea 3 de ese plan
  corre también el proyecto `setup`). La Tarea 6 le agrega la rama TOTP (`E2E_ADMIN_TOTP`), que pasa a ser la
  principal del admin sembrado.
- `preset.json`: «MFA obligatoria por TOTP» → «segundo factor obligatorio (`hefesto/laravel-mfa`): código por correo
  por omisión, TOTP y passkeys disponibles; Telegram y WhatsApp apagados».
- `AdminPanelProvider`: `->userMenuItems([Action::make('metodos-de-verificacion')->label('Métodos de verificación')->icon('heroicon-o-shield-check')->url(fn (): string => route('hefesto-mfa.metodos'))])`
  (sin este enlace nadie puede registrar TOTP ni passkey). Es UI: la parada con César la hace el arquitecto.
- README y reglas `.ai/`: la pantalla vive en `/mfa/verificar` (`hefesto-mfa.verify`), el alias es `hefesto-mfa`, los
  métodos se registran en `/mfa/metodos`.

- `tools/repos-locales.php:29`: `VERSION_LOCAL = '0.1.0'` no cumple `^0.3`. La versión fijada pasa a ser, por
  paquete, la cota inferior de su restricción en `require` del proyecto (`^0.3` → `0.3.0`, `~0.1` → `0.1.0`,
  `^1.2.3` → `1.2.3`); sin restricción, `0.1.0`. Test en `tests/Generador/ReposLocalesVersionPorPaqueteTest.php`
  (abajo).
- **`hefesto/laravel-acceso` 0.2.0 vetada** (regla del coordinador, 1-dic: su marca del segundo factor no guarda el
  tipo de modelo). Ni el generador ni el núcleo la fijan nunca: si la cota inferior calculada para
  `hefesto/laravel-acceso` es `0.2.0` o menor, `tools/repos-locales.php` sale con código 1 y el mensaje
  «hefesto/laravel-acceso 0.2.0 tiene un fallo de seguridad: usa ^0.3 (o ^0.2.1 si 0.3 no está publicada)», sin
  escribir nada. Constraint permitido si el núcleo incorpora acceso: `^0.3`; `^0.2.1` solo si 0.3 no está publicada.
  Ningún `composer.json` del repo (raíz, `presets/**`, plantillas del generador) declara acceso con una cota inferior
  ≤ 0.2.0.
- Se portan `tests/Feature/ArranqueDeProduccionTest.php:12-61` y `CandadosDeMuniSharedTest.php:29` a las claves
  `hefesto-mfa.*`.

**Test de aceptación**: `tests/Feature/Mfa/ArranqueConElPaqueteTest.php`

```php
<?php

use App\Support\Seguridad\ArranqueDeProduccion;
use Filament\Actions\Action;
use Filament\Facades\Filament;

it('el menú de usuario enlaza los métodos de verificación', function () {
    $urls = collect(Filament::getPanel('admin')->getUserMenuItems())
        ->map(fn ($item): ?string => $item instanceof Action ? $item->getUrl() : null)
        ->filter()
        ->values()
        ->all();

    expect($urls)->toContain(route('hefesto-mfa.metodos'));
});

it('el arranque de producción vigila el interruptor del paquete', function () {
    $metodo = new ReflectionMethod(ArranqueDeProduccion::class, 'problemasDelSegundoFactor');

    config()->set('hefesto-mfa.enabled', '');
    expect($metodo->invoke(null))->not->toBe([]);

    config()->set('hefesto-mfa.enabled', true);
    expect($metodo->invoke(null))->toBe([]);
});

it('producción se niega a arrancar con el segundo factor apagado o mostrando el código', function () {
    config()->set('hefesto-mfa.enabled', false);
    config()->set('hefesto-mfa.show_code', false);
    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('hefesto-mfa.enabled');

    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.show_code', true);
    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('hefesto-mfa.show_code');
});

it('el preset completo describe el segundo factor real', function () {
    $preset = (string) file_get_contents(base_path('presets/completo/preset.json'));

    expect($preset)->not->toContain('MFA obligatoria por TOTP')
        ->and($preset)->toContain('hefesto/laravel-mfa');
});
```

**Verificación**
- `bash $S/verificar.sh nucleo-adopta-mfa 5 --rojo 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t5 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/ArranqueConElPaqueteTest.php 2>&1 | tail -n 40"'`
- `bash $S/verificar.sh nucleo-adopta-mfa 5 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t5 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/ArranqueConElPaqueteTest.php 2>&1 | tail -n 40"'` → `Tests: 4 passed`.
- `bash $S/verificar.sh nucleo-adopta-mfa 5 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-rl -- tools/dev/test-aislado.sh adoptamfa tests/Generador/ReposLocalesVersionPorPaqueteTest.php 2>&1 | tail -n 40"'` → `Tests: 1 passed`.

**Test de aceptación**: `tests/Generador/ReposLocalesVersionPorPaqueteTest.php`

```php
<?php

use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Process;

it('repos-locales fija para cada paquete una versión que cumple su restricción', function () {
    $raiz = sys_get_temp_dir().'/repos-locales-'.bin2hex(random_bytes(4));
    File::ensureDirectoryExists("{$raiz}/proyecto");

    foreach (['mfa', 'shared'] as $paquete) {
        File::ensureDirectoryExists("{$raiz}/paquetes/hefesto-laravel-{$paquete}");
        File::put("{$raiz}/paquetes/hefesto-laravel-{$paquete}/composer.json", json_encode(['name' => "hefesto/laravel-{$paquete}"]));
    }

    File::put("{$raiz}/proyecto/composer.json", json_encode([
        'require' => ['hefesto/laravel-mfa' => '^0.3', 'hefesto/laravel-shared' => '^0.1'],
        'repositories' => [
            'hefesto-mfa' => ['type' => 'vcs', 'url' => 'https://github.com/buguenocesar92/hefesto-laravel-mfa.git'],
            'hefesto-shared' => ['type' => 'vcs', 'url' => 'https://github.com/buguenocesar92/hefesto-laravel-shared.git'],
        ],
    ]));

    try {
        $proceso = Process::run([PHP_BINARY, base_path('tools/repos-locales.php'), "{$raiz}/proyecto", "{$raiz}/paquetes"]);
        expect($proceso->exitCode())->toBe(0, $proceso->errorOutput());

        $json = json_decode((string) File::get("{$raiz}/proyecto/composer.json"), true);

        expect($json['repositories']['hefesto-mfa']['options']['versions']['hefesto/laravel-mfa'])->toBe('0.3.0')
            ->and($json['repositories']['hefesto-shared']['options']['versions']['hefesto/laravel-shared'])->toBe('0.1.0');
    } finally {
        File::deleteDirectory($raiz);
    }
});

/** Proyecto temporal con acceso declarado con `$restriccion`; devuelve [código de salida, salida, composer.json final]. */
function reposLocalesConAcceso(string $restriccion): array
{
    $raiz = sys_get_temp_dir().'/repos-locales-acceso-'.bin2hex(random_bytes(4));
    File::ensureDirectoryExists("{$raiz}/proyecto");
    File::ensureDirectoryExists("{$raiz}/paquetes/hefesto-laravel-acceso");
    File::put("{$raiz}/paquetes/hefesto-laravel-acceso/composer.json", json_encode(['name' => 'hefesto/laravel-acceso']));
    $original = json_encode([
        'require' => ['hefesto/laravel-acceso' => $restriccion],
        'repositories' => ['hefesto-acceso' => ['type' => 'vcs', 'url' => 'https://github.com/buguenocesar92/hefesto-laravel-acceso.git']],
    ]);
    File::put("{$raiz}/proyecto/composer.json", $original);

    try {
        $proceso = Process::run([PHP_BINARY, base_path('tools/repos-locales.php'), "{$raiz}/proyecto", "{$raiz}/paquetes"]);

        return [$proceso->exitCode(), $proceso->output().$proceso->errorOutput(), (string) File::get("{$raiz}/proyecto/composer.json"), $original];
    } finally {
        File::deleteDirectory($raiz);
    }
}

it('repos-locales se niega a fijar hefesto/laravel-acceso 0.2.0', function (string $restriccion) {
    [$codigo, $salida, $final, $original] = reposLocalesConAcceso($restriccion);

    expect($codigo)->toBe(1)
        ->and($salida)->toContain('hefesto/laravel-acceso 0.2.0 tiene un fallo de seguridad')
        ->and($final)->toBe($original);
})->with(['^0.2', '~0.2', '0.2.0', '^0.2.0', '>=0.1']);

it('repos-locales acepta acceso desde 0.2.1', function (string $restriccion, string $fijada) {
    [$codigo, $salida, $final] = reposLocalesConAcceso($restriccion);
    $json = json_decode($final, true);

    expect($codigo)->toBe(0, $salida)
        ->and($json['repositories']['hefesto-acceso']['options']['versions']['hefesto/laravel-acceso'])->toBe($fijada);
})->with([['^0.3', '0.3.0'], ['^0.2.1', '0.2.1']]);

it('ningún composer.json del núcleo ni del generador admite hefesto/laravel-acceso 0.2.0', function () {
    $archivos = array_merge(
        [base_path('composer.json')],
        glob(base_path('presets/**/composer*.json'), GLOB_BRACE) ?: [],
        glob(base_path('presets/*/archivos/composer*.json')) ?: [],
        glob(base_path('stubs/**/composer*.json'), GLOB_BRACE) ?: [],
    );
    $malos = [];

    foreach (array_unique($archivos) as $archivo) {
        $json = json_decode((string) file_get_contents($archivo), true) ?: [];
        foreach (['require', 'require-dev'] as $seccion) {
            $restriccion = $json[$seccion]['hefesto/laravel-acceso'] ?? null;
            // Permitido: ^0.3…, ^0.2.N con N ≥ 1, o una mayor (^1…). Todo lo demás admite 0.2.0.
            if ($restriccion !== null && preg_match('/^\^(0\.([3-9]|\d{2,})(\.\d+)?|0\.2\.[1-9]\d*|[1-9]\d*(\.\d+){0,2})$/', trim((string) $restriccion)) !== 1) {
                $malos[] = substr($archivo, strlen(base_path()) + 1)." ({$restriccion})";
            }
        }
    }

    expect($malos)->toBe([]);
});
```
- `bash $S/verificar.sh nucleo-adopta-mfa 5 'bash -c "cd e2e && npx tsc --noEmit -p tsconfig.json"'` → salida 0.
- `bash $S/verificar.sh nucleo-adopta-mfa 5 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-gen -- tools/dev/test-aislado.sh adoptamfa tests/Generador 2>&1 | tail -n 40"'` → verde.
- `bash $S/verificar.sh nucleo-adopta-mfa 5 'bash -c "for f in presets/inertia-react/archivos/tests/Feature/Consola/*.php presets/inertia-react/archivos/routes/consola.php; do php -l \"\$f\" || exit 1; done"'`
  → sin errores de sintaxis (esos tests solo corren en un proyecto generado con `--frontend=inertia-react`).

## Tarea 6: TOTP o passkey obligatorios para dueño, administración y facturación

Decisión de César (1-dic): las cuentas **existentes** con rol `dueno`, `administrator` o `facturacion` quedan obligadas
a registrar TOTP o passkey en su próximo ingreso; al resto se le ofrece sin obligar. `super_admin` está por encima de
`administrator` y entra en la obligación (si César lo quiere distinto, se cambia la lista en un solo lugar).

**Archivos**: `app/Support/Seguridad/MfaObligatorio.php` (nuevo), migración nueva `database/migrations/<ts>_mapear_mfa_obligatorio_por_rol.php`, migración nueva
`database/migrations/<ts>_ofrecer_respaldo_a_cuentas_existentes.php` (con `<ts>` **posterior** a la publicada de
`agregar_respaldo_ofrecido_a_users`), `database/seeders/RolesSeeder.php`, `app/Providers/AppServiceProvider.php`,
`.env.example`, `README-despliegue.md`,
`CHANGELOG.md`, `tests/Pest.php`, `.github/workflows/ci.yml`, `e2e/tests/support/totp.ts` (nuevo),
`e2e/tests/auth.setup.ts`, y los tests existentes del panel que entran con una cuenta obligada.

**Contratos**
- Mapeo de roles → permiso, en un solo lugar: la constante `App\Support\Seguridad\MfaObligatorio::ROLES =
  ['dueno', 'administrator', 'facturacion', 'super_admin']` y `MfaObligatorio::PERMISO = 'mfa.obligatorio'`.
  - La migración `mapear_mfa_obligatorio_por_rol` crea el permiso (`guard web`) y se lo da a cada rol de la lista
    **que exista**; no crea roles. Limpia la caché de spatie. `down()` borra el permiso.
  - `RolesSeeder` hace lo mismo con los roles que siembra.
- Gate en `AppServiceProvider::boot()`:
  `Gate::define('hefesto-mfa.obligatorio', fn ($cuenta): bool => $cuenta instanceof User && ($cuenta->hasAnyRole(MfaObligatorio::ROLES) || $cuenta->checkPermissionTo(MfaObligatorio::PERMISO)))`
  (`checkPermissionTo` devuelve `false` si el permiso no existe; nunca lanza). El nombre del rol cubre a los
  proyectos que creen `dueno` o `facturacion` después de migrar (el núcleo no los siembra); el permiso permite
  obligar a otro rol sin tocar código. Redefine el Gate por omisión del paquete.
- Alcance: la obligación es del **rol**, no de la fecha de la cuenta. Las cuentas existentes la cumplen en su
  próximo ingreso y las nuevas con esos roles, desde el primero. Así queda en `README-despliegue.md`.
- **El enrolamiento forzado lo hace el paquete**, no el núcleo (Tarea 1 de `mfa-aal2-olvido-correo` en la 0.3.0):
  `ExigirSegundoFactor`, con la sesión ya verificada, manda a `route('hefesto-mfa.metodos')` (web, con
  `hefesto-mfa.enrolamiento_obligatorio = true` en la sesión) o responde `403 {"motivo":"enrolamiento"}` (JSON) a una
  cuenta que el Gate obliga y no tiene factor fuerte; las rutas `/mfa/*` no pasan por esa comprobación. El núcleo
  **no** agrega un middleware propio: solo define el Gate y prueba que el comportamiento llega a su panel y su API.
  Si la 0.3.0 no lo trae (Precondición 4), `bloqueo.md`.
- Migración `ofrecer_respaldo_a_cuentas_existentes`: deja `users.mfa_respaldo_ofrecido_en = null` en todas las cuentas
  que existían (la del paquete las marca como «ya ofrecidas»). Así, con `MFA_OFRECER_RESPALDO=true` (valor de
  `.env.example`), las no obligadas ven la oferta una vez y las obligadas no quedan «dadas por ofrecidas».
- `tests/Pest.php`: helper `cuentaQueCumpleMfa(User $usuario): array` = registra un TOTP de prueba
  (`saveAppAuthenticationSecret('JBSWY3DPEHPK3PXP')`) y devuelve `sesionConMfa($usuario)`. Los tests existentes que
  entran al panel o a la API con `super_admin`/`administrator` pasan a usarlo (si no, caen en `/mfa/metodos`). No se
  toca ningún test de aceptación de este plan.
- E2E: `e2e/tests/support/totp.ts` exporta `totp(secreto, ahora?)` (RFC 6238, SHA-1, 30 s, 6 dígitos; mismo código que
  el `soporte.ts` de `e2e-mfa-nucleo`, que pasa a importarlo de aquí). `auth.setup.ts`: si
  `process.env.E2E_ADMIN_TOTP` está, en `/mfa/verificar` elige el autenticador y escribe `totp(E2E_ADMIN_TOTP)`;
  si no, error claro que nombra la variable. Con TOTP registrado el correo deja de ser factor de ingreso (decisión de
  César), así que el `show_code` ya no sirve para el admin sembrado.
- `ci.yml`, job E2E, después de `migrate --seed`: genera un secreto base32 de 32 caracteres al vuelo
  (`python3 -c 'import base64,os;print(base64.b32encode(os.urandom(20)).decode())'`), lo enmascara con
  `::add-mask::`, lo exporta **en el mismo shell** (`export E2E_ADMIN_TOTP=…`) antes de `tinker` y además lo escribe
  en `$GITHUB_ENV` para los pasos siguientes, y lo registra con
  `php artisan tinker --execute='App\Models\User::where("email","admin@example.com")->firstOrFail()->saveAppAuthenticationSecret(getenv("E2E_ADMIN_TOTP"));'`.
  Es una cuenta de la base desechable del CI; el secreto no se guarda en ningún lado.
- `README-despliegue.md` y `CHANGELOG.md`: al desplegar, dueño, administración y facturación deben registrar TOTP o
  passkey en su próximo ingreso; las demás cuentas verán la oferta una vez.

**Test de aceptación** `tests/Feature/Mfa/FactorFuerteObligatorioTest.php` (exacto):

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Seguridad\MfaObligatorio;
use Hefesto\Mfa\Http\Middleware\ExigirSegundoFactor;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Livewire\Mechanisms\PersistentMiddleware\PersistentMiddleware;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

function migracionDelNucleo(string $nombre): object
{
    $archivos = glob(database_path("migrations/*_{$nombre}.php")) ?: [];
    expect($archivos)->toHaveCount(1);

    return require $archivos[0];
}

/** Cuenta con un solo rol y acceso al panel por permiso; corre el mapeo como en un despliegue. */
function cuentaConRol(string $rol): User
{
    Permission::findOrCreate('access_panel_admin', 'web');
    $papel = Role::findOrCreate($rol, 'web');
    if ($rol !== 'super_admin') {
        $papel->givePermissionTo('access_panel_admin');
    }
    migracionDelNucleo('mapear_mfa_obligatorio_por_rol')->up();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $cuenta = User::factory()->create();
    $cuenta->assignRole($rol);

    return $cuenta->fresh();
}

it('el mapeo da el permiso del MFA obligatorio a dueño, administración, facturación y super_admin, y a nadie más', function () {
    foreach ([...MfaObligatorio::ROLES, 'user'] as $rol) {
        Role::findOrCreate($rol, 'web');
    }
    migracionDelNucleo('mapear_mfa_obligatorio_por_rol')->up();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(MfaObligatorio::ROLES)->toBe(['dueno', 'administrator', 'facturacion', 'super_admin']);
    foreach (MfaObligatorio::ROLES as $rol) {
        expect(Role::findByName($rol, 'web')->hasPermissionTo(MfaObligatorio::PERMISO))->toBeTrue("{$rol} sin el permiso");
    }
    expect(Role::findByName('user', 'web')->hasPermissionTo(MfaObligatorio::PERMISO))->toBeFalse();
});

it('un rol obligado creado después de migrar también queda obligado', function () {
    migracionDelNucleo('mapear_mfa_obligatorio_por_rol')->up();
    Permission::findOrCreate('access_panel_admin', 'web');
    Role::findOrCreate('facturacion', 'web')->givePermissionTo('access_panel_admin');
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $cuenta = User::factory()->create();
    $cuenta->assignRole('facturacion');

    expect(Gate::forUser($cuenta->fresh())->allows('hefesto-mfa.obligatorio'))->toBeTrue();
    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->get('/admin')
        ->assertRedirect(route('hefesto-mfa.metodos'));
});

it('el permiso obliga también a un rol fuera de la lista', function () {
    migracionDelNucleo('mapear_mfa_obligatorio_por_rol')->up();
    Role::findOrCreate('auditor', 'web')->givePermissionTo(MfaObligatorio::PERMISO);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $cuenta = User::factory()->create();
    $cuenta->assignRole('auditor');

    expect(in_array('auditor', MfaObligatorio::ROLES, true))->toBeFalse()
        ->and(Gate::forUser($cuenta->fresh())->allows('hefesto-mfa.obligatorio'))->toBeTrue();
});

it('el mapeo no crea roles que el proyecto no tiene', function () {
    migracionDelNucleo('mapear_mfa_obligatorio_por_rol')->up();

    expect(Role::where('name', 'facturacion')->exists())->toBeFalse()
        ->and(Permission::where('name', MfaObligatorio::PERMISO)->exists())->toBeTrue();
});

it('el Gate del paquete sigue al permiso', function (string $rol, bool $obligada) {
    expect(Gate::forUser(cuentaConRol($rol))->allows('hefesto-mfa.obligatorio'))->toBe($obligada);
})->with([
    ['dueno', true], ['administrator', true], ['facturacion', true], ['super_admin', true], ['user', false],
]);

it('una cuenta obligada sin factor fuerte cae en el enrolamiento al entrar al panel', function (string $rol) {
    $cuenta = cuentaConRol($rol);

    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->get('/admin')
        ->assertRedirect(route('hefesto-mfa.metodos'));
    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->get('/admin/usuarios')
        ->assertRedirect(route('hefesto-mfa.metodos'));
})->with(['dueno', 'administrator', 'facturacion', 'super_admin']);

it('la pantalla de métodos queda abierta para enrolarse (sin bucle)', function () {
    $cuenta = cuentaConRol('administrator');

    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->get(route('hefesto-mfa.metodos'))->assertOk();
});

it('con TOTP registrado la cuenta obligada entra al panel', function () {
    $cuenta = cuentaConRol('administrator');
    $cuenta->saveAppAuthenticationSecret('JBSWY3DPEHPK3PXP');

    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->get('/admin')->assertOk();
});

it('una cuenta no obligada sin factor fuerte entra sin enrolarse', function () {
    $cuenta = cuentaConRol('user');

    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->get('/admin')->assertOk();
});

it('el núcleo no duplica el enrolamiento forzado del paquete', function () {
    expect(class_exists(\App\Http\Middleware\ExigirFactorFuerte::class))->toBeFalse()
        ->and(app('router')->getMiddleware())->not->toHaveKey('mfa-fuerte')
        ->and(app(PersistentMiddleware::class)->getPersistentMiddleware())->toContain(ExigirSegundoFactor::class);
});

it('la API con cuenta rechaza a una obligada sin factor fuerte con el 403 del paquete', function () {
    $cuenta = cuentaConRol('administrator');

    $this->actingAs($cuenta)->withSession(sesionConMfa($cuenta))->getJson(route('onboarding.tour'))
        ->assertForbidden()
        ->assertJsonPath('motivo', 'enrolamiento');
});

it('la migración no da por ofrecido el respaldo a las cuentas que ya existían', function () {
    $cuenta = User::factory()->create();
    DB::table('users')->where('id', $cuenta->getKey())->update(['mfa_respaldo_ofrecido_en' => now()]);

    migracionDelNucleo('ofrecer_respaldo_a_cuentas_existentes')->up();

    expect(DB::table('users')->where('id', $cuenta->getKey())->value('mfa_respaldo_ofrecido_en'))->toBeNull()
        ->and(config('hefesto-mfa.ofrecer_respaldo'))->toBeTrue();
});
```

**Verificación** (todas del arquitecto, por `pesado-8c.sh`):
- `bash $S/verificar.sh nucleo-adopta-mfa 6 --rojo 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t6 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/FactorFuerteObligatorioTest.php 2>&1 | tail -n 40"'`
- `bash $S/verificar.sh nucleo-adopta-mfa 6 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t6 -- tools/dev/test-aislado.sh adoptamfa tests/Feature/Mfa/FactorFuerteObligatorioTest.php 2>&1 | tail -n 40"'`
  → todos verdes.
- `bash $S/verificar.sh nucleo-adopta-mfa 6 'bash -o pipefail -c "~/bin/carga-segura adopta-mfa-t6s -- tools/dev/test-aislado.sh adoptamfa 2>&1 | tail -n 40"'`
  → suite completa verde (los tests del panel portados a `cuentaQueCumpleMfa`).
- `bash $S/verificar.sh nucleo-adopta-mfa 6 'bash -c "cd e2e && npx tsc --noEmit -p tsconfig.json"'` → salida 0.

**Criterios**: el permiso solo sale de `MfaObligatorio::ROLES`; el núcleo no tiene middleware propio de enrolamiento; los
tests de aceptación de las Tareas 1 a 5 siguen intactos y verdes.

## Tarea final: verificación completa

Cada comando con `bash $S/verificar.sh nucleo-adopta-mfa final '<cmd>'`, todos salida 0:
- `bash -o pipefail -c "~/bin/carga-segura adopta-mfa-suite -- tools/dev/test-aislado.sh adoptamfa 2>&1 | tail -n 40"` (del arquitecto)
- `~/bin/carga-segura adopta-mfa-stan -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G`
- `vendor/bin/pint --test` (en el host; el constructor formatea con `vendor/bin/pint` antes de cada commit)
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Antes de cada `revisar` (lo hace el arquitecto)

`git diff <base>..HEAD -- . ':!.superpowers'`, los logs del constructor (`.superpowers/minimax/nucleo-adopta-mfa/*.log`) y
`verificacion.txt` se buscan con `grep -nE 'docker|inspect|_PASSWORD'`. Las únicas apariciones esperadas son las que
imprime `tools/dev/test-aislado.sh` en los comandos que corre el arquitecto y los textos ya existentes del repo
(`.env.example`, `docker-compose*.yml`); cualquier otra en lo que tocó el constructor → no se revisa y se reporta al
coordinador.

## Fuera de alcance

- Instalar `hefesto-laravel-acceso` en el núcleo o tocar su repo (acceso 0.2.2 resuelve su lado).
- Cambiar el paquete `hefesto-laravel-mfa` (solo lectura). Un defecto del paquete se anota en `bloqueo.md` y se
  reporta a su carril.
- Encender Telegram, WhatsApp o step-up por omisión; crear bots, cuentas de Meta o credenciales.
- `StepUpMfaGate`/`mfaFresh` y el step-up del perfil (carril `stepup-ventana-y-perfil`; la antigüedad máxima es 0.3.1).
- E2E del flujo MFA (slug `e2e-mfa-nucleo`).
- Dos verificaciones **concurrentes** con el mismo código (spec §3.2): en un solo proceso de Pest no hay carrera real.
  Lo garantiza el consumo atómico del paquete (corrección 4.3 de la spec MFA) y su test propio; acá quedan el código
  hasheado y la anulación tras 5 fallos (`EndurecimientoIntegradoTest`).
- El MFA del **Dueño** del tenant en `/app` (preset `cuenta-cliente`, carril `passkey-dueno`): acá el rol `dueno` solo
  se prueba como cuenta del panel.
- Que el correo deje de ser factor de ingreso para cuentas con TOTP o passkey (decisión de César): lo implementa el
  paquete; aquí solo se adapta `auth.setup.ts` y lo prueba `e2e-mfa-nucleo`.
- Autorización entre cuentas sobre los métodos de otra (leer, cambiar o borrar): la cubren los tests del paquete.
- Que una passkey cuente como factor fuerte (`cuentaConFactorFuerte`) y que el correo se rechace con TOTP o passkey:
  comportamiento del paquete, con sus tests; aquí lo ejercita el E2E con TOTP.
- Rediseñar las pantallas del paquete (las da `mfa-ui-metodos`; aquí solo se enlaza `/mfa/metodos` desde el menú de
  usuario).
- Push, PR y despliegue (los hace el arquitecto tras la revisión y la parada de UI con César).

PLAN_LISTO
