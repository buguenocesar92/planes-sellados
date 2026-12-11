<!-- crítica: claude (claude-opus-5-5), 2026-11-29T15:19:58-03:00 -->
No tengo Bash en esta sesión, así que lo que dependía de `stat` o de leer el `composer.lock` completo queda marcado como NO VERIFICADO. Hay dos objeciones de peso: los hardlinks de `vendor/` (1) y la verificación 1 de la Tarea 2 (2). El resto son correcciones menores.

## Objeciones

1. **Los hardlinks de `vendor/` contaminan otra copia de trabajo (riesgo alto).** La línea 4 del plan dice que `vendor/` está «enlazado con `cp -al`». `composer update`/`install` reescribe en el mismo lugar archivos como `vendor/composer/installed.json`, `installed.php` y `autoload_*.php`, y lo mismo pasa con cualquier archivo de un paquete que se actualice sin desvincularlo antes. Con hardlinks, esas escrituras pasan también al `vendor/` de origen (probablemente `/home/cesar/Dev/muni/licencias-graneros`). Esa copia quedaría con metadatos de 5.12.1 sobre código 5.12.0, y otras sesiones la usan. NO VERIFICADO: que Composer escriba sin desvincular antes en todos los casos y cuál es el origen del `cp -al` (no pude correr `stat -c %h`).
   **Corrección:** agregar a la Preparación, antes de la Tarea 1: `cp -a vendor vendor.tmp && rm -rf vendor && mv vendor.tmp vendor`. Así se rompen los vínculos con el origen. Como verificación previa, `test "$(stat -c %h vendor/composer/installed.json)" = 1`.

2. **La verificación 1 de la Tarea 2 falla si se corre antes del commit.** Tal como está, se ejecuta antes del commit. Si `filament:assets` cambió algo, `git diff --quiet -- public/` (`plan.md:107`) compara el árbol de trabajo con el índice y sale 1, y `status --porcelain` también lista los archivos.
   **Corrección:** marcarla «(tras el commit)» y correrla después del commit, igual que la 2. Así comprueba que volver a publicar es idempotente sobre HEAD.

3. **El test de huella de assets puede no estar en rojo antes.** La afirmación «en rojo antes de esta tarea» (`plan.md:109`) solo vale si 5.12.1 cambió algún asset respecto de 5.12.0. `tests/Feature/AssetsDeFilamentAlineadosTest.php:35` compara sha256 con vendor, y si el parche no tocó JS ni CSS queda verde antes y después. El mismo plan contempla ese caso en la línea 112.
   **Corrección:** cambiar el texto a «en rojo tras la Tarea 1 si 5.12.1 cambió algún asset; verde tras la Tarea 2». Que el constructor registre con `verificar.sh deps-1129 2 --rojo '…'` antes de `filament:assets`, solo si `git status --porcelain -- public/` cambia tras correrlo una vez en seco. Si no, dejar explícito que el test no prueba nada en esta tarea.

4. **El paso `--no-scripts` no equivale a lo que hace el CI.** El CI corre `composer install` con scripts, y `post-autoload-dump` ejecuta `package:discover` y `filament:upgrade` (`composer.json:72-76`, `ci.yml:156-165`). El plan instala con `--no-scripts` (`plan.md:84-85`), así que `bootstrap/cache/packages.php` y `services.php` no se regeneran, y `filament:upgrade` puede hacer más que `filament:assets`. Hoy no hay paquetes nuevos (prueba en seco: 0 installs), así que el riesgo es bajo, pero el plan no lo cubre.
   **Corrección:** en la Tarea 2, antes de `filament:assets`, correr `carga-segura … php85 artisan package:discover`. Mejor todavía, correr `php85 artisan filament:upgrade` en lugar de `filament:assets`, que es lo que hace el CI, y aceptar en el commit solo cambios bajo `public/{js,css,fonts}/filament/`.

5. **La referencia `CLAUDE.md:467` es imprecisa.** El título «Versiones de ESTE repo» está en `CLAUDE.md:461`, las filas en 465-467, y la 467 es solo la fila de filament. El constructor podría tocar solo esa línea, y entonces la verificación 2 (numstat 3/3) fallaría sin que se entienda por qué.
   **Corrección:** «reemplazar `CLAUDE.md:465-467` (las tres filas bajo el título de la línea 461)».

6. **La versión de `laravel-muni-ui` es inconsistente dentro del plan.** El `--with` usa `0.19.0` (`plan.md:84`), pero la verificación 4 de la Tarea 1 espera `"v0.19.0"` (`plan.md:93`). En el lock la tabla dice `v0.19.0` y la exclusión dice `0.19.0`. Si el campo `version` del lock es `0.19.0` sin `v`, la verificación falla aunque todo esté bien. NO VERIFICADO (no pude leer esa entrada del lock).
   **Corrección:** el arquitecto confirma el literal con `python3 -c` sobre el `composer.lock` de `01423a6` y lo copia exacto en la verificación 4. Lo mismo para `spatie/laravel-csp` (`3.31.1` contra `3.32.0`, sin `v`) y `bezhansalleh/filament-shield` (`4.2.0`, que sí confirmé en el lock).

7. **La línea base de la suite Unit se basa en una condición implícita.** `comparar-unit.sh` exige 0 fallos solo si no existe `base-fallos-licencias.txt`. Comprobé que no existe (solo hay de feria, atencionvecino, etc.), así que hoy es correcto. Además, `comparar-unit.sh:8` corre pest y lo cuenta como verde con rc=0, y el `.env` temporal tiene que seguir presente en ese momento.
   **Corrección:** ordenar explícitamente que `rm -f .env` va después de los pasos 1 y 2 de Final, no al terminar la Tarea 2.

8. **El estado de HEAD está desactualizado.** El plan dice «HEAD == origin/develop» (`plan.md:4`), pero HEAD es `3317367 plan: deps-1129`, por encima de `01423a6`. Las verificaciones con `HEAD~1..HEAD` siguen funcionando porque cada tarea hace su propio commit. El problema está en la verificación 5 de la Tarea 1: excluye `.superpowers/.*`, pero el commit del plan podría tocar otras rutas. NO VERIFICADO: qué rutas toca `3317367`.
   **Corrección:** cambiar el texto a «HEAD = 3317367 (commit del plan sobre 01423a6)» y confirmar que `3317367` solo toca `.superpowers/`.

Esto sí lo verifiqué y está bien: los tests nombrados existen y no usan la base de datos (`tests/Pest.php:17-19` no aplica `RefreshDatabase`). `phpunit.xml:23` fija `DB_DATABASE=sistema_test`, así que la salvaguarda de `tests/bootstrap.php:44` no aborta. La comprobación de assets del CI coincide con `ci.yml:165`. Las versiones de `composer.json` admiten los objetivos sin editarlo. Los scripts `sin-mayores.sh` y `comparar-unit.sh` existen y hacen lo que el plan dice. `COMPOSER_AUTH` se pasa solo por el entorno del comando, sin `auth.json`. No vi riesgos de inyección ni de secretos.

CRITICA: OBJECIONES
