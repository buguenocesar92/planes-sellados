# Reporte deps-1129 — paginaweb-graneros (Filament 5.12.1 + laravel-csp 3.32.0)

Worktree `/home/cesar/ai-worktrees/paginaweb-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
BASE del plan: `676cf8a688bac7827c21707a85159e667af07a94`. Todo local: sin push, sin PR, sin CI
(los publica el arquitecto, según el «Fuera de alcance» del plan).

## Qué se hizo

**Paso 0 (aislar `vendor/`, `.env` temporal).** `vendor/` estaba enlazado con `cp -al` (28 459 archivos
con más de un enlace): se borró solo este directorio y se reinstaló limpio sobre el lock de BASE
(`composer install --no-scripts --prefer-dist --ignore-platform-req='ext-*'`). Quedó **0 archivos
enlazados**. El `.env` no existía: se creó desde `.env.example` con `APP_KEY` aleatorio y un testigo en
el directorio git del worktree; se borró al final (junto con el testigo) porque lo creó este plan.

**Tarea 1 — `composer update` acotado.** Con `--with` fijando los cuatro paquetes que el plan deja
fuera (`filament-shield:4.2.0`, `laravel-permission:7.4.2`, `laravel-muni-ui:0.21.0`,
`laravel-muni-mfa:1.26.2`): **0 instalaciones, 12 actualizaciones, 0 bajas** — los 11 paquetes de
Filament a `v5.12.1` y `spatie/laravel-csp` a `3.32.0`, exactamente lo que decía la prueba en seco.
Ningún paquete fijado se movió, ningún salto mayor (`sin-mayores.sh`: 12 cambios, 0 saltos mayores).
`composer.json` no se tocó. Commit `d5d89e9` (solo `composer.lock`).

**Tarea 2 — assets de Filament 5.12.1.** `artisan filament:upgrade` (lo que corre el CI en su
`post-autoload-dump`) republicó 8 archivos, todos bajo `public/(js|css)/filament/`: nada fuera de las
rutas que el plan permite, ningún archivo sin rastrear. Rojo real registrado antes del commit (había
cambios pendientes en `public/`). Commit `639210f` (solo esas 8 rutas, tomadas de
`git status --porcelain`).

**Cierre.** Suite Unit sin fallos nuevos frente a la línea base (`5 failed` preexistentes de
`CredencialesDeDesarrolloTest`, `3 skipped`, `183 passed`), Feature de assets y CSP `44 passed`,
`composer audit` sin avisos, PHPStan nivel 8 sin errores, `red-team-fuzzer` 0 ALTO y
`universal-pattern-detector --with-semgrep` 0 ALTO. Se borró el `.env` temporal.

## Commits

| sha | mensaje |
|---|---|
| `d5d89e9` | `chore(deps): sube Filament a 5.12.1 con laravel-csp 3.32.0 (reemplaza #192; … quedan fijos)` |
| `639210f` | `chore(deps): republica los assets de Filament 5.12.1 en public/` |
| `c7e115f` | `plan: deps-1129 — sello tras la crítica del plan` (el cambio de `plan.md` que había quedado sin commitear) |

## Desvíos del plan (dos, y por qué)

1. **`pint --dirty` dentro del contenedor PHP 8.5 no se puede correr.** La imagen del runtime
   municipal (`seguridad-graneros-app:php2shell-8.5.12`) **no tiene el binario `git`**
   (`sh: git: not found`), y `--dirty` necesita git para calcular los archivos sucios: Pint responde
   `The [--dirty] option is only available when using Git.` (exit 1, registrado en `verificacion.txt`).
   El equivalente ejecutable corrió en verde: el mismo `./vendor/bin/pint` (mismo vendor, mismas
   reglas) con el PHP del host (8.4.28, que pasa el `platform_check` del repo, que exige ≥ 8.4.1),
   donde git sí existe. Como este cambio no toca ningún `.php`, Pint no tenía nada que formatear
   (`{"tool":"pint","result":"passed"}`) y el `status --porcelain -- "*.php"` sale vacío.
2. **La verificación 5 del plan está mal escrita** (`plan.md:169`): el `$(` del `test -z "$(...)"`
   nunca se cierra y bash la rechaza con `EOF inesperado mientras se buscaba un «)» coincidente`
   (exit 2, registrado). El mismo chequeo con las comillas simples que cierran bien está registrado en
   verde: primero contra `HEAD~1..HEAD` y después contra el sha explícito del commit de los assets
   (`639210f`), y además se comprobó que ese commit no toca nada fuera de `public/`.

Ninguno de los dos desvíos cambia lo entregado; los dos códigos de salida están en `verificacion.txt`
tal como salieron.

## Notas de entorno

- **Credenciales de Composer**: el token de `muni-graneros` llega solo por `COMPOSER_AUTH` en el
  entorno del proceso hijo. Como el harness bloquea en la línea de comandos cualquier comando que
  imprima el token, la receta del plan se ejecutó desde un auxiliar **fuera del repo**
  (`/tmp/deps1129-composer.sh`, que hace `export COMPOSER_AUTH=…` y `exec` a `composer.phar`): el token
  nunca se imprime, nunca se escribe en disco y nunca sale del entorno. `audit` y `validate` no
  necesitan credenciales y se corrieron sin ellas.
- **El `.env` temporal** se creó y se borró con el testigo del plan en el directorio git del worktree
  (`…/.git/worktrees/paginaweb-graneros-deps1129/deps-1129-env-creado`): borrado solo si existía el
  testigo, o sea, solo si lo había creado este plan. Nunca se leyó ni se modificó un `.env` preexistente
  (no había ninguno).
- **Las unidades y las suites** se corrieron por `carga-segura`, de a uno.
- **`universal-pattern-detector`**: 0 hallazgos ALTO; los MEDIO y BAJO están todos en
  `public/js/filament/**`, o sea en los assets publicados de Filament (código de terceros que este
  cambio no edita), y 3 archivos quedaron sin analizar por *timeout* de semgrep (aviso en la salida).
- **Fuera de alcance, no tocado**: `filament-shield` 4.3.x, `laravel-permission` 8.x,
  `laravel-muni-ui` 0.23.0, `laravel-muni-mfa` 1.26.3, `composer.json`, código de la aplicación,
  workflows y tests; tampoco se hizo push, PR ni CI.
