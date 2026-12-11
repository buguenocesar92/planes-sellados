<!-- crítica: claude (claude-opus-5-5), 2026-11-29T15:28:51-03:00 -->
Ya revisé los archivos clave (test de muni-ui, phpunit.xml, Dockerfile, entrypoint, bootstrap de tests). Abajo va la crítica.

# Crítica del plan deps-1129

Las versiones de partida se confirman. `composer.json:16` tiene `bezhansalleh/filament-shield` en `~4.2.0` y `:23` tiene `muni-graneros/laravel-muni-ui` en `^0.22`. `vendor/composer/installed.php` muestra los 11 `filament/*` en v5.12.0, shield 4.2.0, muni-ui v0.22.2, laravel-permission 7.4.2, framework v13.44.1 y livewire v4.4.10. Las líneas `CLAUDE.md:254-256` son las que dice el plan.

Encontré estas objeciones:

1. **La verificación 9 de la Tarea 1 (y la 4 del Final) puede pasar con la suite rota.** El único resultado que cuenta es el último `test -z "$(comm -13 …)"`. El código de salida de pest se pierde por los `;`, y `grep "Tests:"` solo imprime, no comprueba nada.
   - Si pest se cae antes de correr (error fatal de autoload tras el update, o un aborto de `tests/bootstrap.php:12-27`), no hay líneas FAILED, la lista normalizada queda vacía y `comm` también: la verificación pasa.
   - **Corrección:** terminar la orden con una comparación de la línea de totales contra la base: `… ; test "$(grep -E "Tests:" .superpowers/minimax/deps-1129/unit.log | tail -1 | sed -E "s/\(.*//")" = "$(grep -E "Tests:" .superpowers/minimax/deps-1129/base-unit.log | tail -1 | sed -E "s/\(.*//")"`, además del `comm`.
   - En el paso 2 (línea base), agregar `grep -qE "Tests:.*[0-9]+ passed" base-unit.log || { echo "línea base inválida"; exit 1; }`, para no comparar contra una base vacía.

2. **El plan dice que «`MuniUiAlDiaTest` solo lee archivos», y es falso** (línea 136 del plan). El test de `tests/Feature/MuniUiAlDiaTest.php:37-41` hace `GET /admin/login` y espera `assertOk()`.
   - `phpunit.xml:20-32` no define `APP_KEY`, y el wrapper `php85` no reenvía variables de entorno (solo `-e HOME=/tmp`).
   - Sin un `.env` con clave, el middleware de cookies cifradas debería lanzar MissingAppKeyException, y la verificación 10 de la Tarea 1 fallaría por algo ajeno al cambio. Lo dejo NO VERIFICADO: el hook bloqueó comprobar si existe `.env` en el worktree.
   - **Corrección:** acotar la verificación 10 con `--filter="exige y resuelve|copia publicada|tema publicado trae"` y dejar explícito que el test de login lo cubre el CI. La otra opción es correrla en la Tarea 2 con el `.env` temporal y documentarlo.

3. **`rm -f .env` puede borrar un `.env` que ya existía** (Tarea 2, paso 1, y su verificación 2, `test ! -e .env`). El plan no comprueba el estado previo, y no pude verificar si el worktree trae uno.
   - **Corrección:** antes de la Tarea 1, guardar `test -e .env && echo 1 > .superpowers/minimax/deps-1129/env-previo || echo 0 > …`.
   - Crear y borrar el `.env` temporal solo si el valor era 0.
   - Cambiar la verificación 2 por `test "$(cat .superpowers/minimax/deps-1129/env-previo)" = 1 || test ! -e .env`.
   - Prohibir de forma explícita sobrescribir un `.env` existente.

4. **Riesgo con los enlaces duros de `vendor/`, que el plan reconoce pero no resuelve.** `composer install`/`update` reescribe en sitio, con `file_put_contents` sobre el mismo inodo, `vendor/composer/installed.json`, `installed.php`, `autoload_*.php` y los proxies de `vendor/bin/`. Eso modifica también `~/ai-worktrees/credenciales-graneros-deps/vendor`. Lo dejo NO VERIFICADO, por inferencia sobre cómo escribe Composer.
   - **Corrección:** antes del paso 1 de la Tarea 1, romper los enlaces: `find vendor -type f -links +1 -exec sh -c 'cp -p "$1" "$1.t" && mv -f "$1.t" "$1"' _ {} \;`, o bien `rm -rf vendor` y hacer un install limpio. Después, verificar `test -z "$(find vendor -type f -links +1 | head -1)"`.

5. **El diagnóstico se equivoca con el Dockerfile.** El plan dice «Dockerfile con `--no-scripts`», pero el `Dockerfile` no corre `composer install`: solo copia el binario (`Dockerfile:76`) y hace `COPY . .` (`:83`). El único `composer install` está en `docker-entrypoint.sh:11-15`, se ejecuta solo si falta `/app/vendor` y corre los scripts.
   - La conclusión se sostiene (la imagen no corre `filament:assets`, así que los assets se commitean), pero la premisa hay que corregirla: un implementador literal podría ir a buscar ese flag.

6. **El hallazgo «vendor desfasado, muni-ui v0.17.1 instalado» contradice lo que hay en disco.** `vendor/composer/installed.php` ya registra muni-ui v0.22.2, filament v5.12.0 y el root reference `a22c015…`.
   - **Corrección:** reescribir ese punto como «comprobar con la verificación 4 antes y después» en vez de afirmarlo. Si alguien ya sincronizó `vendor`, el riesgo del punto 4 puede haber ocurrido ya.

7. **PHPStan y Pint corren sin intérprete definido** (Tarea 1, verificaciones 7 y 8; Final, 2 y 3). `./vendor/bin/phpstan` corre con el PHP 8.4 del host, sin intl ni zip (según el propio plan), mientras el lock se resolvió con `--ignore-platform-reqs`. Larastan arranca la aplicación, y el resultado puede depender de extensiones que el host no tiene. Lo dejo NO VERIFICADO.
   - **Corrección:** usar el mismo runtime que los tests: `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y `/home/cesar/ai-worktrees/dev26/php85 vendor/bin/pint --test`. Si se prefiere el host, decirlo de forma explícita y explicar por qué es equivalente.

8. **El paso 3 de la Tarea 1 pide «las mismas 11 operaciones» sin una orden que lo compruebe.** La verificación 1 solo prueba que hay 16 líneas esperadas, no que no haya cambios extra en el lock.
   - **Corrección:** agregar como verificación `diff <(git -c core.fsmonitor= show a22c015dc647696c4001ac86fe19ce41fc2d7979:composer.lock | jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort) | grep -E "^[<>]" | grep -vc " filament/" | grep -qx 0`. El resultado debe ser exactamente 22 líneas `<`/`>`, todas de `filament/*`.

9. **Faltan cosas menores en la Tarea 2:**
   - Hay 7 woff2 de Inter huérfanos en `public/fonts/filament/` que `index.css` no referencia; `filament:assets` no borra archivos viejos. Conviene dejarlo en «Fuera de alcance» de forma explícita para que el implementador no los toque.
   - La verificación 3 supone que el commit del plan (`ad19599`) solo toca `.superpowers/minimax/deps-1129/`. Lo dejo NO VERIFICADO: no pude correr `git show --stat`. Si toca algo más, la verificación falla. Comprobarlo o agregar esa ruta al patrón.

10. **`COMPOSER_AUTH` exportado en el shell queda visible para todo proceso hijo** (carga-segura, verificar.sh, pest dentro de Docker no, pero sí los wrappers del host). No pude verificar si `carga-segura` o `verificar.sh` registran el entorno.
    - **Corrección:** pasar la variable solo en la invocación (`COMPOSER_AUTH=… ~/bin/carga-segura … composer …`) y hacer `unset COMPOSER_AUTH` en cuanto termine cada orden composer. `audit` y `validate` no necesitan el token de la organización, así que deben correr sin él.

CRITICA: OBJECIONES
