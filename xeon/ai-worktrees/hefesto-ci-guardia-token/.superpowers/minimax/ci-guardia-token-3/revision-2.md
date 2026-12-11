Encontré una regresión real en CI. Escribo el veredicto.

1. **`.github/workflows/generador.yml:167-177`: en `push`, la generación con la consola se queda sin credenciales para los repositorios privados.**
   - **Qué pasa:** en `push`, `php bin/scaffold new … --frontend=inertia-react --shared=hefesto` ejecuta `composer update … --no-install` (`tools/aplicar-frontend-inertia-react.php:530-534`). Ese comando resuelve los repositorios vcs privados `hefesto-laravel-{shared,ui,candados}` declarados en `composer.json:99-112`. El propio comentario de `generador.yml:172-175` explica que por eso las PR usan Astro.
   - **Por qué antes funcionaba:** antes del cambio, este paso leía el `auth.json` global que dejaban `composer config --global` (línea 131) y `setup-php`. Ahora no hay `auth.json` y el paso no declara `COMPOSER_GH_TOKEN` ni `COMPOSER_AUTH`.
   - **Consecuencia:** el job `generado` de `generador.yml` va a fallar en cada `push` o ejecución manual.
   - **Por qué no se detectó:** ni `probar-auth-composer.sh` ni las verificaciones lo ven. El punto 3 solo cuenta los pasos que ya declaran el token, y en local la máquina tiene sus propias credenciales.
   - **Corrección:** en ese paso, agregar a `env:` la línea `COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}`. Dentro de la rama que no es `pull_request`, antes de `php bin/scaffold new`, agregar `if [ -n "$COMPOSER_GH_TOKEN" ]; then export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"; fi`, con la misma directiva SC2155 o con la asignación separada del `export`.
   - **Prueba que falta:** extender `tools/ci/probar-auth-composer.sh` para que falle si un paso que corre `bin/scaffold new` con `inertia-react` no recibe `COMPOSER_GH_TOKEN`. Para que el punto 3 siga cuadrando, contar también esa declaración condicional.
   - **Plan:** el contrato 3 («ninguna otra línea cambia») lo impide, así que hay que replanificar. Es un hueco del plan, no un desvío de MiniMax, pero sin esto el cambio rompe CI.

2. **`.github/workflows/ci.yml:160-161` (paso «Pest»): en `push`, `ComandoNewTest` se salta sin avisar.**
   - **Qué pasa:** el test «genera un proyecto con la consola Inertia + React y los locks sincronizados» (`tests/Generador/Nucleo/ComandoNewTest.php:450-459`) primero prueba con `composer show --all tightenco/ziggy` si puede leer los repositorios vcs privados. Antes lo lograba gracias al `auth.json` global. Ahora esa prueba falla y el test se marca como saltado con `markTestSkipped`.
   - **Consecuencia:** el CI de `main` deja de comprobar la sincronización de locks con `inertia-react` y sigue en verde.
   - **Corrección (elegir una y dejarla en el plan):**
     - **(a)** En `push`, darle al paso Pest `env: COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}` y armar `COMPOSER_AUTH` igual que en los pasos de instalación antes de `./vendor/bin/pest`. Es código de confianza en `push`, pero el token queda expuesto a toda la suite de ese paso: hay que declararlo en el plan.
     - **(b)** Aceptar el salto explícitamente: en el plan, en «Fuera de alcance» o como riesgo aceptado, y con un comentario en el paso Pest que diga que en CI ese test se salta.

3. **Desvío menor del contrato 2 y 3, aceptable pero sin anotar:** se agregó la línea `# shellcheck disable=SC2155` antes de cada `export COMPOSER_AUTH=…` (`ci.yml:118`, `ci.yml:288`, `generador.yml:132`, `generador.yml:226`, `integracion-nucleo.yml:90`). Hace falta para que `actionlint` pase, como muestra el primer intento fallido de la tarea 2 en `verificacion.txt:14-35`. Pero el contrato decía que ninguna otra línea cambia.
   - **Corrección:** anotar la desviación en el reporte de MiniMax o en el plan replanificado. No hace falta tocar código.

Lo demás está bien:
- Los 4 `setup-php` tienen `github-token: ''` y ya no queda ningún `composer config --global github-oauth`.
- El script de prueba cubre los puntos 1 a 5 del plan y además ejecuta de verdad la línea de `ci.yml`.
- `verificacion.txt` tiene el rojo de la tarea 1 y los verdes de la tarea 2 y de la final, que coinciden con el diff.
- No se imprimen ni se versionan secretos y no hay cambios fuera de alcance.

El punto 1 es bloqueante, y por eso no confirmo la aprobación provisional de Gemini.

VEREDICTO: CAMBIOS
