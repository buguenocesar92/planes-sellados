Revisé `diff.patch`, `log.txt`, `verificacion.txt`, el plan, `tools/repos-locales.php` y `.ai/rules/tests.md`.

**Lo que cumple el plan**
- El cambio está en `tools/repos-locales.php:127-130`: añade `--no-plugins` a la línea de `composer update`. Lleva un comentario de dos líneas en el tono pedido, mantiene `--no-scripts` y deja igual el escapado con `escapeshellarg`.
- El test nuevo `tests/Generador/ReposLocalesAislaPluginsTest.php` prueba el comportamiento de verdad:
  - Arma un proyecto temporal con un repo VCS `hefesto-laravel-x` y su copia local en `<paquetes>/hefesto-laravel-x/composer.json`, que es lo que exige `repos-locales.php:73-85`.
  - Pone un `composer` falso al principio del `PATH` del proceso hijo. Así lo encuentran tanto `command -v composer` como `exec`.
  - Comprueba que la salida termina en 0, que existe el archivo capturado y que contiene `update hefesto/laravel-x`, `--no-scripts` y `--no-plugins`.
  - Borra el directorio temporal en `finally`.
  - No usa `->not->toContain` con mensaje, así que respeta lo que vigila `NingunCandadoUsaToContainConMensajeTest`.
- La prueba en rojo es creíble: la salida que muestra coincide con el contenido y las líneas 40-48 del test, y no aparece `--no-plugins`.
- Hay un solo commit, con el mensaje exacto del plan y solo las dos rutas previstas. No hay cambios fuera de alcance: `tools/aplicar-frontend-*` no se tocó.
- Seguridad: no hay secretos, y las rutas que entran al shell en el test van con `escapeshellarg`.

**CAMBIOS**

1. `.superpowers/minimax/repos-locales-no-plugins/verificacion.txt:1-3`: el plan exige correr los tests SIEMPRE con `tools/dev/test-aislado.sh no-plugins <args>`. Ese script falló con «No pude deducir la imagen del stack… Fuérzala con TEST_AISLADO_IMAGEN», y en su lugar se usó `/tmp/pest-nplug.sh`, un script que no está en el repo y no se puede revisar.
   - Además, las rutas de la salida (`/tmp/hefesto-pr30/tests/TestCase.php` y `/tmp/hefesto-pr30/phpstan.neon` en las líneas 5 y 67) muestran que se ejecutó sobre otro árbol, `/tmp/hefesto-pr30`, y no sobre este worktree. Nada demuestra que ese árbol contenga este diff.
   - Corrección esperada: volver a correr con `TEST_AISLADO_IMAGEN=<imagen> tools/dev/test-aislado.sh no-plugins tests/Generador/ReposLocalesAislaPluginsTest.php` y luego con `tests/Generador`, desde `/home/cesar/Dev/worktrees/hefesto-scaffold-no-plugins`. Hay que anexar la salida completa con `2>&1 | tee -a`, cada una precedida de la línea `$ <comando>` exacta.

2. `verificacion.txt:44-49`: el bloque «$ (verde)» no dice qué comando se corrió ni qué archivo o directorio se probó. Por eso no se puede comprobar que sea la «suite del área» que pide el plan, ni que incluya el test nuevo.
   - Corrección esperada: dejar el comando literal antes de cada salida, tanto para el test nuevo como para la suite del área (`tests/Generador`, por ejemplo).

3. `verificacion.txt:46-48` y `:60-62`: el test nuevo termina con «1 warning» y la suite del área con «19 warnings». En la evidencia no aparece ni el contenido ni la causa de esos avisos, y el plan espera verde.
   - Corrección esperada: correr con `--display-warnings` (o el equivalente de Pest) dentro de `test-aislado.sh`. Si el aviso viene del test nuevo, hay que eliminarlo. Si es del entorno y ya existía, hay que anotarlo explícitamente en `verificacion.txt` con la salida que lo pruebe.

4. `verificacion.txt:65-71`: PHPStan también corrió sobre `/tmp/hefesto-pr30` y no sobre el worktree, y Pint con `--dirty` falló por «only available when using Git».
   - Corrección esperada: correr `tools/dev/test-aislado.sh no-plugins --pint`, como manda el plan, sobre el worktree y anexar la salida. Si se repite PHPStan, que sea sobre el worktree y con su comando literal.

El código y el test son correctos. Lo que falla es que la evidencia de verificación no cumple el procedimiento del plan y no demuestra que el verde corresponda a este worktree.

VEREDICTO: CAMBIOS
