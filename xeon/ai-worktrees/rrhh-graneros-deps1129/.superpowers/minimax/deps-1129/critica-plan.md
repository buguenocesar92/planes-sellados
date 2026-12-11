<!-- crítica: claude (claude-opus-5-5), 2026-11-29T15:22:26-03:00 -->
# Crítica del plan deps-1129 (rrhh-graneros): 8 objeciones

El plan va bien encaminado, pero tiene un error que bloquea: la verificación 4 de la Tarea 1 falla siempre, aunque la actualización salga perfecta. Hay además dos riesgos de datos y varias ambigüedades que un implementador literal ejecutaría mal.

## Objeciones

### 1. La verificación 4 de la Tarea 1 no puede pasar (bloqueante)
- **Problema:** el script de Python solo busca en `["packages"]`. Pero `filament/upgrade` está en `packages-dev`: `composer.lock:12524` abre `packages-dev` y el paquete aparece en `composer.lock:12887`. También está en `require-dev` de `composer.json:35`.
- **Efecto:** `l.get("filament/upgrade")` devuelve `None`, así que `m` nunca queda vacío y sale con código 1.
- **Corrección:** cambiar la construcción del diccionario por:
  ```python
  d=json.load(open("composer.lock"));l={p["name"]:p["version"] for p in d["packages"]+d["packages-dev"]}
  ```
- **Además:** registrar esta misma verificación con `--rojo` ANTES del paso 2 de la Tarea 1. Hoy el lock dice `v5.12.0` y `3.31.1`, así que falla, y con eso queda el test que falla antes del cambio.

### 2. El `vendor/` enlazado con `cp -al` va a modificar otro worktree
- **Problema:** el plan dice que `vendor/` se armó con `cp -al` desde `rrhh-graneros-deps`. Con hardlinks, cuando `composer install` regenera archivos en su sitio, escribe sobre el mismo inodo, que es compartido. Eso aplica a `vendor/composer/installed.php`, `installed.json` y `autoload_*.php`.
- **Efecto:** se corrompe el `vendor/` del otro worktree. Que Composer escribe esos archivos en su sitio: NO VERIFICADO en su código. Sí verifiqué que `vendor/composer/installed.php:1034` hoy dice muni-ui `v0.21.0` y una referencia raíz `8d752e31…` que no es este HEAD, o sea que vendor viene de otra rama.
- **Corrección:** antes del paso 3 de la Tarea 1, agregar un paso 0 que rompa los hardlinks:
  ```bash
  rm -rf vendor && /home/cesar/bin/carga-segura rrhh-deps1129-install0 -- php …/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs
  ```
  Esto debe correr sobre el lock de develop, antes del `update`. Alternativa: `cp -a --no-preserve=links` desde una copia temporal. Como mínimo, comprobar `find vendor -links +1 | head` y abortar si encuentra algo.

### 3. `rm -f .env` puede borrar un `.env` que no creó el plan
- **Problema:** la Preparación solo crea `.env` si no existe (`test ! -e .env && …`), pero el cierre borra con `rm -f .env` sin condición.
- **Efecto:** si ya había un `.env`, que está ignorado en `.gitignore:12` y por eso no aparece en `git status`, se borra. Eso no tiene vuelta atrás.
- **Corrección:** al crearlo, dejar una marca y borrar solo si la marca existe:
  ```bash
  test ! -e .env && cp .env.example .env && touch .env.deps1129-temporal && sed …
  # al final:
  test -e .env.deps1129-temporal && rm -f .env .env.deps1129-temporal
  ```
  Si `.env` ya existía, no tocarlo y anotarlo en el informe.

### 4. El diagnóstico afirma un paso de CI que no existe
- **Problema:** el plan dice que el CI falla si `git status --porcelain` de `public/js/filament`… no queda limpio. Ninguno de los workflows tiene ese paso: `.github/workflows/ci.yml`, `cd.yml`, `secretos.yml`, `limpieza-ghcr.yml`.
- **Lo que sí pasa:** los assets se republican solos vía `post-autoload-dump`, que llama a `@php artisan filament:upgrade` (`composer.json:64`). Eso ocurre en cada `composer install` del CI (`ci.yml:106`, `ci.yml:242`, `ci.yml:368`; `cd.yml:179`). Y el Dockerfile copia el contexto tal cual con `COPY . .` (Dockerfile:118).
- **Corrección:** reescribir la viñeta: «el Dockerfile copia `public/` tal cual (`COPY . .`); hay que commitear los assets para que la imagen no sirva los JS/CSS de 5.12.0». La Tarea 2 se mantiene igual; solo se corrige el motivo, para que el revisor no busque un control inexistente.

### 5. La Tarea 2 no dice cuándo correr la verificación 1
- **Problema:** la verificación 1 exige `git diff --quiet -- public/` y nada sin rastrear en `public/`. Si se corre antes del commit, falla, porque los assets nuevos todavía no están commiteados. A la verificación 2 el plan sí le pone «(tras el commit)»; a la 1 no.
- **Corrección:** anteponer «(tras el commit)» a la verificación 1. Además, registrar ANTES del commit una verificación roja:
  ```bash
  verificar.sh deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet -- public/js/filament public/css/filament public/fonts/filament'
  ```
  Esa falla si hubo cambios, y prueba que `filament:assets` hizo algo.
- **Caso sin cambios:** si `filament:assets` no cambió nada, esa verificación roja tampoco aplica. El plan debe decirlo y pedir que se registre la salida de `git status --porcelain -- public/` como evidencia.

### 6. La línea citada del CLAUDE.md está mal
- **Problema:** el título está en `CLAUDE.md:268` y las filas en `CLAUDE.md:272-274`, no en `CLAUDE.md:274`.
- **Corrección:** cambiar la cita a `CLAUDE.md:268-274` e indicar textualmente qué reemplazar en cada fila:
  - línea 272: `| laravel/framework | \`v13.37.0\` |` → `` `v13.44.1` ``
  - línea 273: `| livewire/livewire | \`v4.4.7\` |` → `` `v4.4.10` ``
  - línea 274: `| filament/filament | \`v5.10.2\` |` → `` `v5.12.1` ``
- Revisé el archivo completo (292 líneas): las versiones viejas solo aparecen en esas tres líneas, así que la verificación con `numstat 3\t3` es coherente.

### 7. `pint --test` sobre todo el repo no tiene línea base
- **Problema:** la verificación 7 de la Tarea 1 falla si develop ya tenía archivos sin formatear, y la culpa caería en un cambio que no toca PHP. NO VERIFICADO si develop pasa hoy `pint --test`.
- **Corrección:** quitar la verificación 7, porque el diff no toca PHP: la verificación 5 ya garantiza que solo cambia `composer.lock`. Otra opción es correrla primero sobre `862a2eb` y documentar que da rc=0.
- La misma advertencia vale para PHPStan (verificaciones 6 y Final 4): falta escribir la línea base de develop, como ya se hace con la suite Unit.

### 8. Falta un test en la Final, y hay supuestos sin verificar
- **`TemaMuniUiPublicadoTest` no se corre en ningún lado:**
  - Es Feature, no usa RefreshDatabase (`tests/Pest.php:19-21` no la aplica de forma global) y lee `composer.lock` (líneas 26-33).
  - Compara por sha256 `public/vendor/muni-ui/filament.css` con el CSS del paquete en vendor. Con vendor pasando de v0.21.0 a v0.22.2 justo en esta rama, es el test que detectaría un desfase.
  - Corrección: agregar en la Final:
    ```bash
    verificar.sh deps-1129 final '/home/cesar/bin/carga-segura rrhh-vf-tema -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/TemaMuniUiPublicadoTest.php'
    ```
- **La ausencia de `session('filament.notifications')` está NO VERIFICADA:** no pude correr grep. Hay que agregar `! grep -rn "filament.notifications" app tests` como verificación de la Tarea 1, en vez de darlo por hecho en el diagnóstico.
- **`--ignore-platform-reqs` es demasiado amplio:** apaga también los requisitos de extensiones, y la versión de PHP ya la fija `config.platform.php = "8.5"` (`composer.json:89`). Corrección: usar `--ignore-platform-req='ext-*'` en `update` e `install`, para que una versión que exija otro PHP no entre al lock sin aviso.

## Lo que verifiqué y está correcto
- **Versiones del lock:** `filament/*` en `v5.12.0`, laravel `v13.44.1`, livewire `v4.4.10`, laravel-csp `3.31.1`, filament-shield `4.2.0`, laravel-permission `7.4.2`, muni-ui `v0.22.2`, y laravel-muni-mfa `v1.26.2` con referencia `ccd1cd3…` (`composer.lock:4854-4859`).
- **Tests citados:** `PinDeFilamentShieldTest` y `MfaVersion1262Test` existen y exigen lo que dice el plan.
- **Scripts externos:** todos existen, y `sin-mayores.sh` recibe bien el tercer argumento.
- **Diff contra `862a2eb`:** HEAD real es `13ae981` (el commit del plan), y el diff contra `862a2eb` excluye `.superpowers/`, así que no molesta.

CRITICA: OBJECIONES
