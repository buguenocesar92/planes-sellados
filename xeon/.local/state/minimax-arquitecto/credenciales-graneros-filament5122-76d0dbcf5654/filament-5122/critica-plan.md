<!-- crítica: claude (claude-fable-5-2), 2026-11-30T15:49:04-03:00 -->
Contrasté el plan con el repo y los ayudantes: hay seis objeciones, ninguna de diseño. Una parte quedó sin verificar porque esta sesión no tiene shell (ni `git`, ni `python3`, ni `grep`).

## Objeciones

1. **`$WS` se pierde entre el paso 2b y el paso 3 de la Tarea 1 (plan:238-244).**
   - El plan pide «la misma sesión de shell», pero da dos comandos separados y el 3 va por la receta. Un constructor que lance cada comando en un shell nuevo llega al update con `$WS` vacío.
   - Sin los `--with`, el update es el caso descartado en plan:120-123: 9 symfony a `v8.2.0` más `symfony/polyfill-deepclone`. `solo-filament.py:24,29` lo detecta después, pero el lock y `vendor/` ya quedaron sucios y la regla de parada prohíbe corregir.
   - Corrección: un solo literal que reemplace 2b y 3:
     ```
     set -f; WS="$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock)" && test "$(printf "%s\n" $WS | grep -cE "^--with=symfony/[a-z0-9-]+:8\.1\.\*$")" = 21 && test "$(printf "%s\n" $WS | wc -l)" = 21 && git -c core.fsmonitor= diff --quiet a5f6c9c869d1fcc4afc961300f8dccc857c034ac -- composer.lock && bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh cr5122-update update 'filament/*' --with-dependencies --with=filament/filament:5.12.2 --with=filament/upgrade:5.12.2 --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 $WS --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'
     ```
   - `set -f` evita que el shell expanda los `8.1.*` sin comillas.

2. **El update no fija la versión objetivo (plan:244).**
   - `update 'filament/*'` con piso `^5.12.2` (`composer.json:17`) resuelve la última 5.x del día. Si sale una 5.12.3 entre la prueba en seco y la ejecución, `filament-todos.py:12` falla y el carril se bloquea con el lock modificado.
   - Corrección: los dos `--with` de Filament ya incluidos en el literal del punto 1. NO VERIFICADO: que composer acepte un `--with` sobre un paquete de `require-dev`; el arquitecto debe repetir la prueba en seco con ese literal exacto.

3. **Los humos pasan aunque el test objetivo no pruebe nada (plan:269, 270, 305).**
   - `comparar.sh:9-13` solo exige la línea `Tests:` y ningún fallo nuevo por nombre. Sale 0 si el test ya fallaba en BASE bajo `suite.sh`, si Pest corre solo el primero de los dos archivos, o si se salta.
   - El humo de plan:270 es la única evidencia del delta 5.12.2 (`PersonaValidacionPanelTest.php:99-111`).
   - Corrección: agregar al final de cada literal, tras `comparar.sh`, un conteo exacto sin fallos:
     - plan:269: `&& grep -E "^ *Tests: " <log> | tail -1 | grep -qE "^ *Tests: +6 passed"` (1 + 3 del dataset + 2, `MuniUiAlDiaTest.php:9-41`).
     - plan:270: lo mismo con `12 passed` (6 en `PersonaValidacionPanelTest.php:47-141` y 6 en `RecordarElCorreoNoLaSesionTest.php:45-106`).
     - plan:305: lo mismo con `1 passed` (`AssetsDelPanelPublicadosTest.php:15`).
   - Si el conteo no calza: `bloqueo.md`. NO VERIFICADO: que Pest 4 acepte dos rutas en una invocación; el conteo de 12 lo delata si no.

4. **La verificación de herramientas del Paso 0.4 pasa aunque falte un escáner (plan:214).**
   - `command -v a b` en bash sale 0 si encuentra cualquiera de los dos. NO VERIFICADO por ejecución; lo afirmo por el fuente de bash.
   - `php -v` tampoco comprueba la serie 8.4 que el plan anuncia.
   - Corrección: `php -v | grep -E "^PHP 8\.4\." && … && command -v red-team-fuzzer && command -v universal-pattern-detector`.

5. **El Paso 0.5 puede borrar archivos que no creó (plan:217-220).**
   - El `xargs rm -f` borra todo lo sin seguimiento de `public/` listado después del `filament:upgrade`, sin haber comprobado antes que `public/` estaba limpio. `.gitignore:3-5` solo ignora `build`, `hot` y `storage`.
   - Tampoco dice qué hacer si `assets-base.txt` no queda vacío: esa deriva entraría al commit de la Tarea 2 o la bloquearía tarde.
   - Corrección: anteponer al literal de plan:217 `test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" &&`. Y añadir la regla: si `assets-base.txt` no queda vacío, `bloqueo.md` y detenerse (el PR #95 republicó 5.12.1 en `fbe3c20`, así que debe salir vacío).

6. **El rojo de contenido de la Tarea 2 no puede mostrar su causa (plan:285).**
   - `cmp -s` es mudo y también falla con salida 2 si una ruta de `vendor/` no existe. La regla de rojos válidos (plan:74) exige ver la causa en la salida.
   - Las tres rutas de `public/` existen; las de `vendor/filament/*/dist/…` son NO VERIFICADO porque no hay `vendor/`.
   - Corrección: registrar antes, en verde, un `test -f` de los seis archivos, y quitar `-s` en los dos literales (plan:285 y plan:309, que deben seguir idénticos).

## Verificado sin objeción

- `composer.json:14,17,30,58-62` y `CLAUDE.md:256` coinciden con el plan.
- `ci.yml:46-130` y `:108-111` coinciden; solo existen `ci.yml` y `secretos.yml`.
- `Dockerfile:83` hace `COPY . .` y no hay ningún `RUN composer`.
- `.githooks/pre-commit:18-36` corre gitleaks y sale si no hay `.php` preparados.
- `PersonaResource.php:130` y `UserResource.php:75-77` son los campos que el plan cita.
- Hay 54 archivos de assets de Filament en disco (36 js, 3 css, 15 de fuentes).
- `verificar.sh:66,83,87-92` corre en la raíz del repo con `bash -c`, y `--rojo` solo invierte la salida del script.
- `carga-segura:185-186,212` hereda el entorno sin `--setenv` y devuelve el código del comando.
- Los dos escáneres aceptan `--base` (`red-team-fuzzer:569`, `universal-pattern-detector:1770,1773`).

## NO VERIFICADO

- Contenido de `composer.lock`: los 11 `filament/*` en `v5.12.1`, los 21 symfony en 8.1 y `http-kernel v8.1.13`.
- HEAD, rama y `core.hooksPath`.
- Imágenes docker locales que usan `suite.sh` y `php85-test`.
- Versión de Composer del host (el plan espera 2.11.x).
- Si los escáneres dan salida 1 con el JS de `public/js/filament/` (no es `.min.js`, así que no se excluye). El arquitecto debería anotar en el plan qué dieron sobre `fbe3c20`, que es el mismo tipo de diff.

CRITICA: OBJECIONES
