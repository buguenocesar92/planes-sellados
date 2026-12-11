<!-- crítica: claude (claude-opus-5-5), 2026-11-29T15:28:51-03:00 -->
Encontré 8 objeciones al plan, de las que 2 son graves: el paso 3 de la Tarea 1 puede dañar el otro worktree, y la verificación de la suite Unit puede dar verde aunque la suite no haya corrido. Sin Bash en esta sesión no pude contar enlaces duros, ver si existe un `.env` ni repetir la prueba en seco; lo marco NO VERIFICADO donde aplica.

1. **`composer update` escribe en archivos de `vendor/` que comparte con el otro worktree (grave).** El plan (línea 41-43) dice que `vendor/` se copió con `cp -al` y prohíbe editarlo en sitio. Pero el propio composer, en el paso 3, reescribe en sitio `vendor/composer/installed.json`, `installed.php`, `autoload_*.php` y `vendor/autoload.php`. Si esos archivos son enlaces duros, `~/ai-worktrees/feria-graneros-deps` terminaría declarando 5.12.1 con el código de 5.12.0 dentro. NO VERIFICADO: no pude contar enlaces ni ver ese worktree.
   **Corrección:** agregar un paso 0 antes del paso 1 de la Tarea 1: `cp -a vendor vendor.solo && rm -rf vendor && mv vendor.solo vendor`. Luego comprobar `test -z "$(find vendor -type f -links +1 -print -quit)"`. Registrar esa misma orden como verificación 0 de la Tarea 1.

2. **La verificación 9 de la Tarea 1 (y la 4 del Final) pasa aunque Pest no corra (grave).** `normalizar-fallos.sh:5` solo lista líneas `FAILED/⨯/✗`. Si Pest muere por un error fatal o no arranca el contenedor, `unit.txt` queda vacío, `comm` no da nada y `test -z` sale verde. La línea `Tests:` se imprime, pero no se exige.
   **Corrección:** terminar la orden con `grep -qE "Tests:.*[0-9]+ passed" .superpowers/minimax/deps-1129/unit.log && test "$(grep -oE '[0-9]+ passed' .superpowers/minimax/deps-1129/unit.log | tail -1 | cut -d' ' -f1)" -ge "$(grep -oE '[0-9]+ passed' .superpowers/minimax/deps-1129/base-unit.log | tail -1 | cut -d' ' -f1)"`. En el paso 2, abortar si `base-unit.log` no trae la línea `Tests:`.

3. **`comm` corre con otra configuración regional que la del orden de los archivos.** `normalizar-fallos.sh:3` ordena con `LC_ALL=C`, pero `comm` corre en el shell de `verificar.sh` con la configuración del usuario. Las líneas llevan `⨯`, que no es ASCII, así que `comm` puede avisar de «not in sorted order» y dar una diferencia equivocada.
   **Corrección:** usar `LC_ALL=C comm -13 …` en las dos llamadas.

4. **`gh auth token --user muni-graneros` puede quedarse colgado y deja un JSON inválido.** La memoria del proyecto lo registra (`gh-auth-token-user-se-cuelga.md`). Si falla, `COMPOSER_AUTH` queda con `"github.com":""` y composer puede rechazarlo.
   **Corrección:** `t=$(timeout 10 gh auth token --user muni-graneros 2>/dev/null); if [ -n "$t" ]; then export COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}"; else unset COMPOSER_AUTH; fi; unset t`. Los paquetes `muni-graneros/*` son públicos y sirven sin token. Lo bueno: `carga-segura:66` usa `systemd-run --scope`, que hereda el entorno, así que la variable sí llega.

5. **Tarea 2: el `.env` temporal puede borrar uno real y choca con la verificación 1.**
   - `.gitignore:9` ignora `.env`, así que "worktree limpio" no prueba que no exista uno. `rm -f .env` borraría uno real, y la verificación 2 (`test ! -e .env`) fallaría aunque nada esté mal. NO VERIFICADO: el hook bloquea mirarlo.
   - La verificación 1 vuelve a correr `artisan filament:assets` después de borrar el `.env`. Si artisan lo necesitaba en el paso 1, la verificación falla siempre.
   **Corrección:**
   - Paso 1a: `test -e .env && { echo ".env preexistente: no se crea ni se borra"; ENV_PREVIO=1; }`. Solo se crea y se borra si no había uno.
   - Verificación 2: `test ! -e .env || test "${ENV_PREVIO:-0}" = 1`.
   - Si hizo falta el `.env` temporal, la verificación 1 lo crea antes y lo borra después en la misma orden: `cp .env.example .env && …assets… ; rc=$?; rm -f .env; …`.

6. **Tarea 2, paso 2: no dice qué hacer con archivos nuevos sin versionar.** Si `filament:assets` publica assets de un plugin en una ruta nueva bajo `public/`, `git checkout` no los quita y la verificación 1 (`ls-files --others -- public/`) falla sin salida prevista.
   **Corrección:** "archivos nuevos fuera de `public/{js,css,fonts}/filament/`: listarlos con `git ls-files --others --exclude-standard -- public/`, borrar solo esos con `rm` y reportar las rutas".

7. **Es falso que `.superpowers/` esté ignorado.** El plan lo afirma en la línea 71, pero `.gitignore` no tiene esa entrada. Solo `*.log` (`.gitignore:31`) cubre los `.log`; `base-unit.txt` y `unit.txt` quedan como archivos sin versionar. Hoy no rompe nada (los commits usan `--only` y el Final 5 usa `--untracked-files=no`), pero un implementador literal podría commitearlos.
   **Corrección:** cambiar el texto a «no versionados; nunca se agregan» y agregar al Final: `test -z "$(git -c core.fsmonitor= diff --name-only 514581a3..HEAD -- .superpowers/minimax/deps-1129/*.txt)"`.

8. **inertia-laravel 3.8.0 y laravel-csp 3.32.0 quedan sin ninguna prueba de comportamiento antes de publicar.** El plan no los prueba en local: la suite Feature (CSP, `tests/Feature/Inertia/FundacionInertiaTest.php`) queda "para el CI" y el carril es "sin CI". La frase «sin cambios de contrato» de inertia es NO VERIFICADO: el plan no da fuente. Una regresión del nonce de CSP es un cambio de seguridad.
   **Corrección:** agregar a la Tarea 1 un paso no opcional:
   - Leer los CHANGELOG del vendor (`vendor/spatie/laravel-csp/CHANGELOG.md` e inertia) entre las dos versiones y citar en el commit las líneas que tocan nonce, políticas o el middleware de Inertia.
   - Correr esos tests de Feature con la suite aislada (MariaDB y Redis propios, como en `suite-aislada-sin-compose.md`) y registrarlo con `verificar.sh deps-1129 1`.
   - Si no hay forma de levantar la suite aislada, marcarlo «PENDIENTE CI» y que el arquitecto no apruebe antes de que el CI salga verde.

Lo que sí revisé y está bien:
- Las líneas de `CLAUDE.md` (221 y 225-227) son las que dice el plan, y el conteo de 8 líneas de diff en la verificación 2 de la Tarea 3 cuadra.
- La verificación 1 de la Tarea 1 espera 18 líneas y lista 18 patrones.
- La clave de tema queda vigilada por `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php:25`, que lee el vendor.
- `composer.json` permite todo sin cambios: `~4.2.0`, `^3.28`, `^3.5`, `^5.10`.

Las versiones del lock y la prueba en seco de 13 operaciones son NO VERIFICADO.

CRITICA: OBJECIONES
