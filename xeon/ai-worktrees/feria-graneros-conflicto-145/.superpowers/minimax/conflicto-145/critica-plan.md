<!-- crítica: codex, 2026-11-29T14:58:53-03:00 -->
1. **La referencia de `develop` está desactualizada.** El plan afirma `origin/develop @ ed3b858` (`plan.md:3-4`), pero Git muestra `origin/develop` en `514581a`; `ed3b858` pertenece a otra rama.  
   **Corrección:** después del fetch, guardar `DEVELOP_SHA=$(git rev-parse origin/develop)` y hacer merge contra `"$DEVELOP_SHA"`. Verificar luego que `HEAD^2` sea exactamente ese SHA.

2. **Las líneas indicadas para el conflicto no existen como se describe.** Ambos archivos actuales terminan en la línea 307; el bloque Sentry está en `tests/Unit/ConfigEnvVaciaTest.php:283-307`, y el bloque de colas en `origin/develop:tests/Unit/ConfigEnvVaciaTest.php:283-307`. Por tanto, las “líneas 333-334 existentes” de `plan.md:20-22,35-37` no existen antes de resolver.  
   **Corrección:** describir el resultado por estructura, no por números: ambos `describe` hermanos, separados por una línea en blanco, y cada uno con sus dos cierres propios.

3. **La aceptación no demuestra que se conservaron exactamente las aserciones.** El plan exige no modificarlas (`plan.md:38`), pero solo comprueba que Pest mencione dos nombres (`plan.md:54`). Alguien podría cambiar aserciones, marcarlas como `skip` o dejar pruebas triviales y el criterio podría seguir pasando. Las aserciones reales están en `tests/Unit/ConfigEnvVaciaTest.php:286-305` y en `origin/develop:tests/Unit/ConfigEnvVaciaTest.php:292-305`.  
   **Corrección:** añadir una comprobación de contenido exacto de ambos bloques contra un fixture/patch esperado y rechazar `skip`, `todo` o cambios en las aserciones; complementar con `git diff --check`.

4. **La comprobación de conflictos es demasiado estrecha.** Solo busca marcadores en dos archivos (`plan.md:39`), aunque el merge también incorpora cambios en `.github/workflows/ci.yml`, `composer.lock`, assets y tests.  
   **Corrección exacta:** ejecutar además:
   ```bash
   test -z "$(git ls-files -u)"
   git diff --check
   ! git grep -n -E '^(<<<<<<<|=======|>>>>>>>)' HEAD --
   ```

5. **La instalación no replica el CI pese a llamarse “Composer del CI”.** El plan usa `--no-scripts --ignore-platform-reqs` (`plan.md:40-44`), mientras el CI instala con requisitos normales (`.github/workflows/ci.yml:110-159`). Además, `composer.json:61-65` define scripts de autoload/package discovery, y los tests arrancan Laravel mediante `tests/bootstrap.php:7,25-26`.  
   **Corrección:** usar el mismo PHP 8.5 y extensiones del CI, quitar `--ignore-platform-reqs`, y ejecutar `composer check-platform-reqs`; si se conserva `--no-scripts`, ejecutar explícitamente el descubrimiento de paquetes antes de Pest.

6. **“Si algún test lo pide” es un paso ambiguo y no verificable.** `plan.md:44` no define qué fallo lo activa. PHPUnit ya fija `APP_ENV=testing` y `DB_DATABASE=graneros_test` (`phpunit.xml:23-35`), y el bootstrap aborta si la base no es de pruebas (`tests/bootstrap.php:44-47`).  
   **Corrección:** eliminar ese paso para estas pruebas o convertirlo en una condición explícita: comprobar `.env.testing`, ejecutar Pest y solo generar `.env` ante un error concreto de configuración.

7. **No se ejecuta el nuevo candado de seguridad que llega desde `develop`.** `origin/develop` añade `tests/Unit/CiSinTokenEnDiscoTest.php:7-24`, con aserciones sobre el manejo de credenciales en el workflow (`:66-119`), pero Pest solo ejecuta dos archivos (`plan.md:54`).  
   **Corrección:** incluir `tests/Unit/CiSinTokenEnDiscoTest.php` en la verificación focalizada o declarar expresamente que la validación completa queda delegada al CI y no presentar la verificación local como suficiente.

8. **El secreto queda exportado durante toda la sesión.** `plan.md:41` hace `export COMPOSER_AUTH=...`; después se ejecutan más comandos y el entorno se hereda al proceso lanzado por `carga-segura` (`/home/cesar/bin/carga-segura:66-67`).  
   **Corrección:** limitar `COMPOSER_AUTH` al único `docker run`, no exportarlo globalmente, y eliminarlo inmediatamente después. Nunca incluirlo como argumento ni imprimirlo en la salida.

9. **La verificación final no garantiza que el merge tenga los padres correctos.** Contar tres palabras en `rev-list` (`plan.md:62`) solo demuestra que existe algún commit con dos padres; no que el segundo sea el `develop` que se acaba de integrar.  
   **Corrección:** guardar el SHA previo de la rama y exigir:
   ```bash
   test "$(git rev-parse HEAD^1)" = "$OLD_HEAD"
   test "$(git rev-parse HEAD^2)" = "$DEVELOP_SHA"
   test -z "$(git status --porcelain)"
   ```

CRITICA: OBJECIONES
1. **La referencia de `develop` está desactualizada.** El plan afirma `origin/develop @ ed3b858` (`plan.md:3-4`), pero Git muestra `origin/develop` en `514581a`; `ed3b858` pertenece a otra rama.  
   **Corrección:** después del fetch, guardar `DEVELOP_SHA=$(git rev-parse origin/develop)` y hacer merge contra `"$DEVELOP_SHA"`. Verificar luego que `HEAD^2` sea exactamente ese SHA.

2. **Las líneas indicadas para el conflicto no existen como se describe.** Ambos archivos actuales terminan en la línea 307; el bloque Sentry está en `tests/Unit/ConfigEnvVaciaTest.php:283-307`, y el bloque de colas en `origin/develop:tests/Unit/ConfigEnvVaciaTest.php:283-307`. Por tanto, las “líneas 333-334 existentes” de `plan.md:20-22,35-37` no existen antes de resolver.  
   **Corrección:** describir el resultado por estructura, no por números: ambos `describe` hermanos, separados por una línea en blanco, y cada uno con sus dos cierres propios.

3. **La aceptación no demuestra que se conservaron exactamente las aserciones.** El plan exige no modificarlas (`plan.md:38`), pero solo comprueba que Pest mencione dos nombres (`plan.md:54`). Alguien podría cambiar aserciones, marcarlas como `skip` o dejar pruebas triviales y el criterio podría seguir pasando. Las aserciones reales están en `tests/Unit/ConfigEnvVaciaTest.php:286-305` y en `origin/develop:tests/Unit/ConfigEnvVaciaTest.php:292-305`.  
   **Corrección:** añadir una comprobación de contenido exacto de ambos bloques contra un fixture/patch esperado y rechazar `skip`, `todo` o cambios en las aserciones; complementar con `git diff --check`.

4. **La comprobación de conflictos es demasiado estrecha.** Solo busca marcadores en dos archivos (`plan.md:39`), aunque el merge también incorpora cambios en `.github/workflows/ci.yml`, `composer.lock`, assets y tests.  
   **Corrección exacta:** ejecutar además:
   ```bash
   test -z "$(git ls-files -u)"
   git diff --check
   ! git grep -n -E '^(<<<<<<<|=======|>>>>>>>)' HEAD --
   ```

5. **La instalación no replica el CI pese a llamarse “Composer del CI”.** El plan usa `--no-scripts --ignore-platform-reqs` (`plan.md:40-44`), mientras el CI instala con requisitos normales (`.github/workflows/ci.yml:110-159`). Además, `composer.json:61-65` define scripts de autoload/package discovery, y los tests arrancan Laravel mediante `tests/bootstrap.php:7,25-26`.  
   **Corrección:** usar el mismo PHP 8.5 y extensiones del CI, quitar `--ignore-platform-reqs`, y ejecutar `composer check-platform-reqs`; si se conserva `--no-scripts`, ejecutar explícitamente el descubrimiento de paquetes antes de Pest.

6. **“Si algún test lo pide” es un paso ambiguo y no verificable.** `plan.md:44` no define qué fallo lo activa. PHPUnit ya fija `APP_ENV=testing` y `DB_DATABASE=graneros_test` (`phpunit.xml:23-35`), y el bootstrap aborta si la base no es de pruebas (`tests/bootstrap.php:44-47`).  
   **Corrección:** eliminar ese paso para estas pruebas o convertirlo en una condición explícita: comprobar `.env.testing`, ejecutar Pest y solo generar `.env` ante un error concreto de configuración.

7. **No se ejecuta el nuevo candado de seguridad que llega desde `develop`.** `origin/develop` añade `tests/Unit/CiSinTokenEnDiscoTest.php:7-24`, con aserciones sobre el manejo de credenciales en el workflow (`:66-119`), pero Pest solo ejecuta dos archivos (`plan.md:54`).  
   **Corrección:** incluir `tests/Unit/CiSinTokenEnDiscoTest.php` en la verificación focalizada o declarar expresamente que la validación completa queda delegada al CI y no presentar la verificación local como suficiente.

8. **El secreto queda exportado durante toda la sesión.** `plan.md:41` hace `export COMPOSER_AUTH=...`; después se ejecutan más comandos y el entorno se hereda al proceso lanzado por `carga-segura` (`/home/cesar/bin/carga-segura:66-67`).  
   **Corrección:** limitar `COMPOSER_AUTH` al único `docker run`, no exportarlo globalmente, y eliminarlo inmediatamente después. Nunca incluirlo como argumento ni imprimirlo en la salida.

9. **La verificación final no garantiza que el merge tenga los padres correctos.** Contar tres palabras en `rev-list` (`plan.md:62`) solo demuestra que existe algún commit con dos padres; no que el segundo sea el `develop` que se acaba de integrar.  
   **Corrección:** guardar el SHA previo de la rama y exigir:
   ```bash
   test "$(git rev-parse HEAD^1)" = "$OLD_HEAD"
   test "$(git rev-parse HEAD^2)" = "$DEVELOP_SHA"
   test -z "$(git status --porcelain)"
   ```

CRITICA: OBJECIONES
