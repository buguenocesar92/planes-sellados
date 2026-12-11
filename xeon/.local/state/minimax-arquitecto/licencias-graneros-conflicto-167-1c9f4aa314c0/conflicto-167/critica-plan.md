<!-- crítica: codex, 2026-11-29T14:58:12-03:00 -->
Encontré objeciones concretas. No edité nada.

1. **La base del plan está desactualizada y es mutable.** El plan afirma que `origin/develop` está 6 commits por delante (`plan.md:7-8`), pero la referencia actual está 12 commits adelante. Además, las verificaciones usan `origin/develop`, que puede avanzar durante la ejecución.  
   **Corrección exacta:** tras el fetch, guardar `BASE_SHA=$(git rev-parse origin/develop)` y usar esa SHA en el merge, `lock_igual.py` y las verificaciones finales. Comprobar también que el segundo padre de `HEAD` sea exactamente `BASE_SHA`; contar tres padres no basta.

2. **El plan atribuye incorrectamente Composer 2.11.1 al CI.** El workflow solo declara `tools: composer:v2` en [`.github/workflows/ci.yml:122-131`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:122), y CD hace lo mismo en [`.github/workflows/cd.yml:145-150`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/cd.yml:145).  
   **Corrección exacta:** pinchar explícitamente Composer 2.11.1 en CI/CD, o eliminar esa afirmación y usar la versión real del workflow. La existencia de la imagen `composer:2.11.1` queda **NO VERIFICADO**.

3. **`--ignore-platform-reqs` puede producir un lock que CI no puede instalar.** El proyecto exige PHP `^8.4` ([`composer.json:14-20`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/composer.json:14)), pero el plan resuelve dependencias ignorando plataformas. CI instala sin ese flag ([`.github/workflows/ci.yml:153-162`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:153)).  
   **Corrección exacta:** generar y validar el lock con PHP/Composer compatibles con CI y ejecutar después `composer install --no-scripts --no-interaction --prefer-dist --no-progress` sin `--ignore-platform-reqs`.

4. **La verificación no ejecuta la suite real del proyecto.** El plan ejecuta solo `TemaMuniUiAlDiaTest.php` y Pint sobre ese archivo (`plan.md:59-61`). CI ejecuta Pint sobre todo el repositorio y Pest completo ([`.github/workflows/ci.yml:183-208`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:183)). Tampoco ejecuta el `composer audit` definido en [`ci.yml:189-195`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:189).  
   **Corrección exacta:** añadir `./vendor/bin/pint --test`, `php -d memory_limit=1G ./vendor/bin/pest` y `composer audit --no-dev --format=plain`, usando los servicios y variables CI de [`.github/workflows/ci.yml:47-117`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:47).

5. **`lock_igual.py` no verifica íntegramente el paquete actualizado.** El script solo comprueba versión y referencias del paquete objetivo ([`.superpowers/minimax/conflicto-167/lock_igual.py:21-28`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.superpowers/minimax/conflicto-167/lock_igual.py:21)); permitiría modificar, por ejemplo, `source.url`, `dist.url`, `require` o `autoload` manteniendo la misma referencia. El lock contiene esos campos ([`composer.lock:5152-5197`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/composer.lock:5152)).  
   **Corrección exacta:** comparar el objeto completo del paquete contra el resultado esperado de Composer, o validar explícitamente todos esos campos. Añadir una prueba negativa que modifique `dist.url` y confirme que el verificador falla.

6. **La cobertura de assets publicados es incompleta y el criterio final es contradictorio.** El test solo compara tres archivos ([`tests/Feature/TemaMuniUiAlDiaTest.php:13-17`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/tests/Feature/TemaMuniUiAlDiaTest.php:13)); el directorio publicado también contiene `logo-graneros.png`. Si ese archivo pertenece al tag, queda sin verificar; si no pertenece, el plan debe demostrarlo. La composición exacta del tag `muni-ui-filament` queda **NO VERIFICADA** porque `vendor/` no está instalado.  
   **Corrección exacta:** obtener el manifiesto real del tag desde el paquete instalado y comprobar exactamente todos sus archivos; ajustar también la lista final de nombres. No usar únicamente el diff contra `068f2e9`.

7. **`cp .env.example .env` puede sobrescribir una configuración local ignorada.** El paso está en `plan.md:43`, seguido de `key:generate --force`. Aunque `.env` no se inspeccionó por seguridad, la operación puede destruir valores locales. Además, Composer ya define creación automática de `.env` en [`composer.json:82-88`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/composer.json:82).  
   **Corrección exacta:** abortar si `.env` ya existe y ejecutar la publicación en un entorno temporal/aislado; no sobrescribir ni borrar una configuración preexistente.

8. **El secreto de Composer queda exportado con alcance demasiado amplio.** El plan usa `export COMPOSER_AUTH=...` (`plan.md:37-40`), mientras CI lo limita al paso de instalación ([`.github/workflows/ci.yml:140-156`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:140)).  
   **Corrección exacta:** usar una variable de entorno limitada a la única invocación de Docker, no exportarla al shell; verificar además que `carga-segura` no registre el entorno ni el comando expandido. No imprimir nunca el valor.

9. **El criterio final no verifica que el merge sea el merge correcto ni que el contenido sea correcto.** `rev-list ... | wc -w == 3` solo prueba que hay dos padres (`plan.md:67`); no prueba que el segundo padre sea la base capturada. La lista de nombres (`plan.md:68`) tampoco valida el orden del `CHANGELOG` ni el contenido exacto de sus dos entradas.  
   **Corrección exacta:** verificar los dos padres contra `BASE_SHA`, exigir las dos entradas esperadas con comprobaciones de contenido y ejecutar `git diff --check` además de la búsqueda de marcadores.

CRITICA: OBJECIONES
Encontré objeciones concretas. No edité nada.

1. **La base del plan está desactualizada y es mutable.** El plan afirma que `origin/develop` está 6 commits por delante (`plan.md:7-8`), pero la referencia actual está 12 commits adelante. Además, las verificaciones usan `origin/develop`, que puede avanzar durante la ejecución.  
   **Corrección exacta:** tras el fetch, guardar `BASE_SHA=$(git rev-parse origin/develop)` y usar esa SHA en el merge, `lock_igual.py` y las verificaciones finales. Comprobar también que el segundo padre de `HEAD` sea exactamente `BASE_SHA`; contar tres padres no basta.

2. **El plan atribuye incorrectamente Composer 2.11.1 al CI.** El workflow solo declara `tools: composer:v2` en [`.github/workflows/ci.yml:122-131`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:122), y CD hace lo mismo en [`.github/workflows/cd.yml:145-150`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/cd.yml:145).  
   **Corrección exacta:** pinchar explícitamente Composer 2.11.1 en CI/CD, o eliminar esa afirmación y usar la versión real del workflow. La existencia de la imagen `composer:2.11.1` queda **NO VERIFICADO**.

3. **`--ignore-platform-reqs` puede producir un lock que CI no puede instalar.** El proyecto exige PHP `^8.4` ([`composer.json:14-20`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/composer.json:14)), pero el plan resuelve dependencias ignorando plataformas. CI instala sin ese flag ([`.github/workflows/ci.yml:153-162`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:153)).  
   **Corrección exacta:** generar y validar el lock con PHP/Composer compatibles con CI y ejecutar después `composer install --no-scripts --no-interaction --prefer-dist --no-progress` sin `--ignore-platform-reqs`.

4. **La verificación no ejecuta la suite real del proyecto.** El plan ejecuta solo `TemaMuniUiAlDiaTest.php` y Pint sobre ese archivo (`plan.md:59-61`). CI ejecuta Pint sobre todo el repositorio y Pest completo ([`.github/workflows/ci.yml:183-208`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:183)). Tampoco ejecuta el `composer audit` definido en [`ci.yml:189-195`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:189).  
   **Corrección exacta:** añadir `./vendor/bin/pint --test`, `php -d memory_limit=1G ./vendor/bin/pest` y `composer audit --no-dev --format=plain`, usando los servicios y variables CI de [`.github/workflows/ci.yml:47-117`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:47).

5. **`lock_igual.py` no verifica íntegramente el paquete actualizado.** El script solo comprueba versión y referencias del paquete objetivo ([`.superpowers/minimax/conflicto-167/lock_igual.py:21-28`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.superpowers/minimax/conflicto-167/lock_igual.py:21)); permitiría modificar, por ejemplo, `source.url`, `dist.url`, `require` o `autoload` manteniendo la misma referencia. El lock contiene esos campos ([`composer.lock:5152-5197`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/composer.lock:5152)).  
   **Corrección exacta:** comparar el objeto completo del paquete contra el resultado esperado de Composer, o validar explícitamente todos esos campos. Añadir una prueba negativa que modifique `dist.url` y confirme que el verificador falla.

6. **La cobertura de assets publicados es incompleta y el criterio final es contradictorio.** El test solo compara tres archivos ([`tests/Feature/TemaMuniUiAlDiaTest.php:13-17`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/tests/Feature/TemaMuniUiAlDiaTest.php:13)); el directorio publicado también contiene `logo-graneros.png`. Si ese archivo pertenece al tag, queda sin verificar; si no pertenece, el plan debe demostrarlo. La composición exacta del tag `muni-ui-filament` queda **NO VERIFICADA** porque `vendor/` no está instalado.  
   **Corrección exacta:** obtener el manifiesto real del tag desde el paquete instalado y comprobar exactamente todos sus archivos; ajustar también la lista final de nombres. No usar únicamente el diff contra `068f2e9`.

7. **`cp .env.example .env` puede sobrescribir una configuración local ignorada.** El paso está en `plan.md:43`, seguido de `key:generate --force`. Aunque `.env` no se inspeccionó por seguridad, la operación puede destruir valores locales. Además, Composer ya define creación automática de `.env` en [`composer.json:82-88`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/composer.json:82).  
   **Corrección exacta:** abortar si `.env` ya existe y ejecutar la publicación en un entorno temporal/aislado; no sobrescribir ni borrar una configuración preexistente.

8. **El secreto de Composer queda exportado con alcance demasiado amplio.** El plan usa `export COMPOSER_AUTH=...` (`plan.md:37-40`), mientras CI lo limita al paso de instalación ([`.github/workflows/ci.yml:140-156`](/home/cesar/ai-worktrees/licencias-graneros-conflicto-167/.github/workflows/ci.yml:140)).  
   **Corrección exacta:** usar una variable de entorno limitada a la única invocación de Docker, no exportarla al shell; verificar además que `carga-segura` no registre el entorno ni el comando expandido. No imprimir nunca el valor.

9. **El criterio final no verifica que el merge sea el merge correcto ni que el contenido sea correcto.** `rev-list ... | wc -w == 3` solo prueba que hay dos padres (`plan.md:67`); no prueba que el segundo padre sea la base capturada. La lista de nombres (`plan.md:68`) tampoco valida el orden del `CHANGELOG` ni el contenido exacto de sus dos entradas.  
   **Corrección exacta:** verificar los dos padres contra `BASE_SHA`, exigir las dos entradas esperadas con comprobaciones de contenido y ejecutar `git diff --check` además de la búsqueda de marcadores.

CRITICA: OBJECIONES
