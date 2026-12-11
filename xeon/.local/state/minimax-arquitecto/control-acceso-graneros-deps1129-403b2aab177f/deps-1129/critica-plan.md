<!-- crítica: claude (claude-opus-5-5), 2026-11-29T15:30:01-03:00 -->
Ya verifiqué las afirmaciones del plan contra el repo (lock, tests, `carga-segura`, `.gitignore`, `vendor/`). Van las objeciones.

## Objeciones al plan `deps-1129`

1. **Escribir en `vendor/` también afecta al otro worktree.** Riesgo de dañar trabajo ajeno.
   - El plan dice que composer "borra y re-extrae, eso sí es seguro" (plan.md:42-44). Eso vale para los paquetes, pero no para `vendor/composer/installed.json`, `installed.php`, `autoload_*.php`, `vendor/autoload.php` ni los proxies de `vendor/bin`.
   - Composer reescribe esos archivos sin cambiar de inodo. Si `vendor/` es un `cp -al`, la escritura llega también a `~/ai-worktrees/control-acceso-graneros-deps/vendor`. No lo verifiqué en el phar; es el comportamiento estándar de `file_put_contents` en PHP.
   - No pude comprobar con `stat` que `vendor/` siga enlazado (NO VERIFICADO).
   - **Corrección:** como paso 0 de la Tarea 1, cortar los enlaces y luego hacer `composer install`. O `rm -rf vendor`, que solo quita enlaces, o `mv vendor vendor.hl && cp -a vendor.hl vendor && rm -rf vendor.hl`. Después, comprobar `test "$(stat -c %h vendor/composer/installed.json)" = 1`.

2. **El diagnóstico de `vendor/` está desactualizado.**
   - El plan dice que muni-ui está en `v0.21.0` (plan.md:42). `vendor/composer/installed.php:1096-1099` ya tiene `v0.22.2`, ref `704b861`.
   - La referencia raíz es `1df6e934…` (`installed.php:6`): alguien ya corrió `install` sobre la base.
   - **Corrección:** borrar esa frase o reemplazarla por "verificar con la orden 4 de la Tarea 1 antes de medir". No cambia los pasos, pero el implementador no debe sacar conclusiones de un dato falso.

3. **`.superpowers/` no está en `.gitignore`.**
   - El plan lo afirma en plan.md:62, pero `.gitignore:1-76` no lo menciona. Además, el commit `9b3425b plan: deps-1129` versiona `plan.md` dentro de esa carpeta.
   - `*.log` sí está ignorado (`.gitignore:33`). Los `base-unit.txt`, `unit.txt` y `verificacion.txt` quedan como archivos sin versionar.
   - No pude revisar un `core.excludesFile` global (NO VERIFICADO).
   - **Corrección:** cambiar el texto a "no se commitea: quedan sin versionar; nunca `git add` sobre `.superpowers/`". Agregar a la orden Final 5 la verificación `test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934..HEAD -- .superpowers | grep -v '^.superpowers/minimax/deps-1129/plan.md$')"`.

4. **La orden 9 de la Tarea 1 (y la Final 4) pasa aunque Pest no llegue a correr.**
   - Si el bump rompe el arranque (fatal, autoload, clase faltante), `unit.log` no trae ninguna línea de fallo con formato. `normalizar-fallos.sh` devuelve vacío, `comm -13` da vacío y la verificación pasa con exit 0.
   - Lo mismo ocurre si la línea base se cae: todo pasaría después.
   - **Corrección:** agregar al final de las dos órdenes `grep -qE "Tests:.*[0-9]+ passed" .superpowers/minimax/deps-1129/unit.log`. Además, una comparación del número de tests aprobados contra la base, por ejemplo `test "$(grep -oE '[0-9]+ passed' unit.log | tail -1 | cut -d' ' -f1)" -ge "$(grep -oE '[0-9]+ passed' base-unit.log | tail -1 | cut -d' ' -f1)"`. En el paso 2 de la Tarea 1, exigir también que `base-unit.log` contenga `Tests:` y que `base-unit.txt` tenga a lo sumo el fallo conocido de `RedisEndurecidoTest`.

5. **Nada comprueba que cambiaron "exactamente 12 paquetes".**
   - El paso 3 de la Tarea 1 lo exige (plan.md:67), pero solo como instrucción.
   - La verificación 1 confirma que 18 versiones están presentes, no que no cambiaran otras. `sin-mayores.sh` solo detecta saltos mayores. Un paquete transitivo que suba de menor pasaría.
   - **Corrección:** agregar como verificación de la Tarea 1:
     `diff <(git show 1df6e934:composer.lock | jq -r '(.packages+.["packages-dev"])[]|.name+" "+.version' | sort) <(jq -r '(.packages+.["packages-dev"])[]|.name+" "+.version' composer.lock | sort) | grep -c '^>' | grep -qx 12`
     Agregar también la misma orden con `'^<'` (12 bajas), y que los nombres de las altas sean exactamente los 10 `filament/*`, `filament/upgrade` y `spatie/laravel-csp`.

6. **Tarea 2: el `.env` temporal y la verificación se contradicen.**
   - El paso 1 permite crear un `.env` si artisan lo pide y obliga a borrarlo. La verificación 1 vuelve a correr `artisan filament:assets` sin `.env` y la 2 exige `test ! -e .env`.
   - `php85` es un `docker run` sin `-e` ni paso de variables (según el resumen del wrapper). Un `APP_KEY` exportado en el host no llega al contenedor. Si el paso 1 necesitó `.env`, la verificación 1 falla siempre.
   - **Corrección:** decidirlo de antemano. O la verificación 1 crea y borra el `.env` temporal dentro del mismo comando (`cp .env.example .env && sed -i "s|^APP_KEY=.*|APP_KEY=base64:$(head -c32 /dev/urandom|base64)|" .env; …; rc=$?; rm -f .env; exit $rc`). O el plan deja comprobado que `filament:assets` arranca sin `.env` y elimina la rama condicional.
   - Además, el `.env` temporal debe crearse con `trap 'rm -f .env' EXIT` para que no sobreviva a un fallo.

7. **Tarea 3: el rojo es débil y puede caer por el entorno.**
   - `--rojo` acepta cualquier fallo del archivo completo: un arranque roto, `--network=none` o la falta de `REVERB_HOST` o de `APP_KEY`.
   - La memoria del proyecto registra fallos de entorno en Feature sin `.env`, por ejemplo `PoliticaDeContenidoTest`. No verifiqué si `DocumentacionNoMienteTest` (rutas, `->spa()`, `.env.example`) arranca dentro de `php85` sin red (NO VERIFICADO).
   - Si alguno de sus otros `it()` falla por entorno, la verificación verde de la Tarea 3 no pasa nunca.
   - **Corrección:** acotar el rojo y el verde con `--filter="la tabla de versiones del CLAUDE.md coincide con composer.lock"`, el `it()` de `DocumentacionNoMienteTest.php:49`.
   - Para el rojo, usar sin `--rojo` (la inversión va dentro del comando, según la memoria `verificar-rojo-invierte-dos-veces`):
     `… pest tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones" --colors=never 2>&1 | grep -F "filament/filament es v5.12.0 y composer.lock tiene v5.12.1"`
     Ese texto sale de `DocumentacionNoMienteTest.php:68`. Así el rojo prueba la causa y no un fallo cualquiera.

8. **Credenciales de composer: el paso "antes de cada comando" es ambiguo.**
   - Cada llamada del implementador es un shell nuevo, y `verificar.sh` ejecuta `bash -c`.
   - `carga-segura` usa `systemd-run --user --scope` (`~/bin/carga-segura:66`), que hereda el entorno. Pero el `export` tiene que ocurrir en el mismo comando.
   - **Corrección:** escribir el prefijo explícito en cada orden de composer que pueda tocar repos privados (paso 1 `install`, paso 3 `update`, y `audit`/`validate` si inicializan los repos VCS; esto último NO VERIFICADO): `COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" ~/bin/carga-segura …`. En `verificacion.txt` queda la expresión literal y no el valor, así que no se expone el token.

9. **Final 6 y 7: los escáneres sobre `.` incluyen `vendor/`.**
   - El `CLAUDE.md` global los define "sobre el diff". Correrlos sobre todo el árbol con `vendor/` puede devolver salida 1 por código de terceros y bloquear el cierre sin motivo.
   - Tampoco comprobé que `red-team-fuzzer` y `universal-pattern-detector` estén en `PATH` (NO VERIFICADO).
   - **Corrección:** antes, `command -v red-team-fuzzer universal-pattern-detector`. Copiar la invocación de un plan previo del repo ya aprobado (o la de la skill). Si no excluyen `vendor/` por sí mismos, pasarles la exclusión o la lista de archivos del diff.

10. **Hook `post-autoload-dump` y alcance de `filament:assets`.**
    - `composer.json:64-68` corre `@php artisan filament:upgrade` en `post-autoload-dump`. El plan usa `--no-scripts` en install y update, lo que es correcto. Hay que dejarlo como regla dura ("nunca sin `--no-scripts`"), porque con el PHP 8.4 del host ese script fallaría o republicaría assets fuera de la Tarea 2.
    - `filament:assets` publica también los assets de plugins registrados, como shield o muni-ui (NO VERIFICADO). El paso 2 de la Tarea 2 ya revierte rutas ajenas, pero no menciona los archivos nuevos sin versionar fuera de `public/`.
    - **Corrección:** en el paso 2, agregar `git -c core.fsmonitor= ls-files --others --exclude-standard` y reportar o borrar cualquier archivo nuevo fuera de las tres rutas.
    - Para la orden 7 de la Tarea 1 y la Final 2, PHPStan corre con el PHP 8.4 del host, sin intl. Usar `php85`, igual que Pest, o dejar escrito por qué el host basta.

11. **Lo confirmé y está bien (no requiere cambios):**
    - `CLAUDE.md:280` tiene `filament/filament | v5.12.0` y la tabla no trae otra fila de Filament (`CLAUDE.md:274-283`).
    - `DocumentacionNoMienteTest.php:42` lee `packages` y `packages-dev`.
    - Los tests de pines existen y fijan lock y ref: `PinDeFilamentShieldTest` en :141, :150 y :165, y el content-hash en :103-136. `composer.json` no cambia, así que el hash se mantiene.
    - `phpunit.xml:8-10` define la suite `Unit`.
    - `tests/Pest.php:19-21` aplica `TestCase` solo a Feature y deja `RefreshDatabase` comentado.

CRITICA: OBJECIONES
