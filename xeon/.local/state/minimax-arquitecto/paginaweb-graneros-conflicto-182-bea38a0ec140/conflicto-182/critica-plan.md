<!-- crítica: codex, 2026-11-29T15:00:51-03:00 -->
Encontré objeciones concretas; no edité nada.

1. El diagnóstico usa referencias desactualizadas. `plan.md:8` dice que `origin/develop` está 14 commits adelante, pero el repositorio actual tiene 22 (`git rev-list HEAD..origin/develop`). Además, `plan.md:20-24` cita `composer.lock:14440-14448`, pero en el checkout esas líneas corresponden a otro paquete (`composer.lock:14441-14457`); el conflicto real está alrededor de `phpstan/phpstan` (`origin/develop:composer.lock:14375-14437`). La afirmación histórica del merge previo queda `NO VERIFICADO`.

   Corrección: después del fetch, guardar `DEVELOP_SHA=$(git rev-parse origin/develop)` y usar ese SHA en todo el plan; localizar el conflicto por nombre de paquete, no por líneas.

2. `--no-scripts` impide el descubrimiento de paquetes, pero el plan ejecuta inmediatamente `vendor:publish` (`plan.md:34-42`). Composer define `package:discover` en `post-autoload-dump` y el publish en `post-update-cmd` (`composer.json:65-73`). Con `--no-scripts`, el proveedor de muni-ui puede no registrar el tag `muni-ui-filament`.

   Corrección exacta: después de crear `.env` y antes de publicar, ejecutar `php artisan package:discover --ansi`; luego `php artisan vendor:publish --tag=muni-ui-filament --force`.

3. El chequeo `lock_igual.py` no verifica todo el lock. Solo compara `packages` y `packages-dev`, y dentro del paquete objetivo únicamente versión y referencias (`.superpowers/minimax/conflicto-182/lock_igual.py:15-33`). No detecta cambios indebidos en `plugin-api-version`, metadatos superiores ni campos no comprobados del paquete.

   Corrección: comparar todos los campos de nivel superior contra el lock base, permitiendo únicamente el `content-hash` recalculado y el objeto completo esperado de muni-ui. Exigir también que `plugin-api-version` conserve el valor de develop (`origin/develop:composer.lock:16126-16129`).

4. El lock actual demuestra por qué el punto anterior importa: tiene `plugin-api-version` `2.6.0` (`composer.lock:15918-15921`), mientras develop tiene `2.11.0` (`origin/develop:composer.lock:16126-16129`). El test de `PinDeFilamentShield` solo comprueba el `content-hash` (`tests/Unit/PinDeFilamentShieldTest.php:208-215`), por lo que podría pasar con ese metadato incorrecto.

   Corrección: añadir una aserción explícita del `plugin-api-version` y validar con el mismo Composer que generará el lock.

5. El plan llama a `composer:2.11.1` “la versión del CI” (`plan.md:23-24`), pero CI usa el tag flotante `composer:v2` (`.github/workflows/ci.yml:117-124` y `:372-379`). No hay garantía de que ambos generen el mismo lock.

   Corrección: o se fija CI a `2.11.1`, o se elimina esa afirmación y se registra la versión real usada; en ambos casos, comprobar que el `plugin-api-version` resultante coincide con el lock base.

6. `--ignore-platform-reqs` (`plan.md:36`) puede instalar dependencias incompatibles con la plataforma declarada (`composer.json:87-93`) y ocultar fallos que CI sí verá en PHP 8.5 (`.github/workflows/ci.yml:121-124`).

   Corrección: eliminar `--ignore-platform-reqs`; si el contenedor carece de una extensión concreta, ignorar solo esa extensión y ejecutar después `composer check-platform-reqs`. Las pruebas deben ejecutarse en PHP 8.5.

7. La verificación no reproduce CI: solo ejecuta dos tests Pest y dos archivos Pint (`plan.md:54-59`). Omite `view:cache` (`.github/workflows/ci.yml:183-187`), el Pest completo (`.github/workflows/ci.yml:252-253`), Pint completo (`.github/workflows/ci.yml:180-181`) y `composer audit` (`.github/workflows/ci.yml:215-216`).

   Corrección: mantener los tests dirigidos como comprobación rápida, pero añadir exactamente esos cuatro comandos completos antes del commit.

8. El test nuevo de nonce solo renderiza `x-muni::gob-stripe` directamente (`tests/Feature/Seguridad/EstilosDelPaqueteConNonceTest.php:18-31`). Puede pasar aunque falle la sustitución del marcador, la cabecera CSP o la integración con una petición real. El repositorio ya tiene esas comprobaciones en `CuerpoCoherenteConLaPoliticaTest.php:31-67` y `NoncePorPeticionTest.php:39-95`.

   Corrección: incluir esos tests existentes en la verificación dirigida o ejecutar Pest completo; no aceptar únicamente el render aislado.

9. El comando de conflicto está mal expresado como criterio de éxito (`plan.md:44`): `grep` devuelve código 1 cuando no encuentra marcadores, justamente el resultado esperado. Bajo `verificar.sh`, eso se registra como fallo (`/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:80-93`).

   Corrección exacta: usar `! grep -q -E '^(<{7}|={7}|>{7})' composer.lock`, o `test -z "$(grep ... composer.lock)"`.

10. La precondición no comprueba realmente `MERGE_HEAD` (`plan.md:32`) y sugiere `merge --abort` ante cualquier estado no limpio. Eso es ambiguo y puede ocultar cambios locales ajenos.

    Corrección exacta:

    ```bash
    merge_head="$(git rev-parse --git-path MERGE_HEAD)"
    if test -e "$merge_head"; then
        git merge --abort
    fi
    test -z "$(git status --porcelain --untracked-files=all)" || {
        echo "árbol sucio; detenerse" >&2
        exit 1
    }
    ```

11. `COMPOSER_AUTH` queda exportado para toda la sesión (`plan.md:35-42`), por lo que también se hereda a Artisan, Pest, PHPStan, Pint y el commit. Aunque no se escribe en `verificacion.txt`, amplía innecesariamente la superficie de exposición.

    Corrección: limitarlo al comando Composer mediante una asignación de entorno y ejecutar `unset COMPOSER_AUTH` inmediatamente después. No imprimir nunca el valor de `COMPOSER_AUTH` ni de `GH_TOKEN`.

12. La comprobación de supply chain solo valida referencias y rechaza algunas URL SSH (`.superpowers/minimax/conflicto-182/lock_igual.py:23-28`; `tests/Unit/PinDeFilamentShieldTest.php:218-240`). No exige que el paquete objetivo conserve exactamente el repositorio GitHub esperado ni que su `dist.url` sea HTTPS del repositorio municipal.

    Corrección: verificar `source.url`, `source.reference`, `dist.url` y `dist.reference` contra `https://github.com/muni-graneros/laravel-muni-ui.git` y el commit esperado; ejecutar también `composer audit`.

13. La verificación final prueba que `origin/develop` es ancestro y que el commit tiene dos padres (`plan.md:63-66`), pero no prueba que el segundo padre sea exactamente el develop usado. Un merge distinto podría pasar.

    Corrección exacta: conservar `OLD_HEAD` y `DEVELOP_SHA`, y exigir:

    ```bash
    test "$(git rev-parse HEAD^1)" = "$OLD_HEAD"
    test "$(git rev-parse HEAD^2)" = "$DEVELOP_SHA"
    ```

CRITICA: OBJECIONES
Encontré objeciones concretas; no edité nada.

1. El diagnóstico usa referencias desactualizadas. `plan.md:8` dice que `origin/develop` está 14 commits adelante, pero el repositorio actual tiene 22 (`git rev-list HEAD..origin/develop`). Además, `plan.md:20-24` cita `composer.lock:14440-14448`, pero en el checkout esas líneas corresponden a otro paquete (`composer.lock:14441-14457`); el conflicto real está alrededor de `phpstan/phpstan` (`origin/develop:composer.lock:14375-14437`). La afirmación histórica del merge previo queda `NO VERIFICADO`.

   Corrección: después del fetch, guardar `DEVELOP_SHA=$(git rev-parse origin/develop)` y usar ese SHA en todo el plan; localizar el conflicto por nombre de paquete, no por líneas.

2. `--no-scripts` impide el descubrimiento de paquetes, pero el plan ejecuta inmediatamente `vendor:publish` (`plan.md:34-42`). Composer define `package:discover` en `post-autoload-dump` y el publish en `post-update-cmd` (`composer.json:65-73`). Con `--no-scripts`, el proveedor de muni-ui puede no registrar el tag `muni-ui-filament`.

   Corrección exacta: después de crear `.env` y antes de publicar, ejecutar `php artisan package:discover --ansi`; luego `php artisan vendor:publish --tag=muni-ui-filament --force`.

3. El chequeo `lock_igual.py` no verifica todo el lock. Solo compara `packages` y `packages-dev`, y dentro del paquete objetivo únicamente versión y referencias (`.superpowers/minimax/conflicto-182/lock_igual.py:15-33`). No detecta cambios indebidos en `plugin-api-version`, metadatos superiores ni campos no comprobados del paquete.

   Corrección: comparar todos los campos de nivel superior contra el lock base, permitiendo únicamente el `content-hash` recalculado y el objeto completo esperado de muni-ui. Exigir también que `plugin-api-version` conserve el valor de develop (`origin/develop:composer.lock:16126-16129`).

4. El lock actual demuestra por qué el punto anterior importa: tiene `plugin-api-version` `2.6.0` (`composer.lock:15918-15921`), mientras develop tiene `2.11.0` (`origin/develop:composer.lock:16126-16129`). El test de `PinDeFilamentShield` solo comprueba el `content-hash` (`tests/Unit/PinDeFilamentShieldTest.php:208-215`), por lo que podría pasar con ese metadato incorrecto.

   Corrección: añadir una aserción explícita del `plugin-api-version` y validar con el mismo Composer que generará el lock.

5. El plan llama a `composer:2.11.1` “la versión del CI” (`plan.md:23-24`), pero CI usa el tag flotante `composer:v2` (`.github/workflows/ci.yml:117-124` y `:372-379`). No hay garantía de que ambos generen el mismo lock.

   Corrección: o se fija CI a `2.11.1`, o se elimina esa afirmación y se registra la versión real usada; en ambos casos, comprobar que el `plugin-api-version` resultante coincide con el lock base.

6. `--ignore-platform-reqs` (`plan.md:36`) puede instalar dependencias incompatibles con la plataforma declarada (`composer.json:87-93`) y ocultar fallos que CI sí verá en PHP 8.5 (`.github/workflows/ci.yml:121-124`).

   Corrección: eliminar `--ignore-platform-reqs`; si el contenedor carece de una extensión concreta, ignorar solo esa extensión y ejecutar después `composer check-platform-reqs`. Las pruebas deben ejecutarse en PHP 8.5.

7. La verificación no reproduce CI: solo ejecuta dos tests Pest y dos archivos Pint (`plan.md:54-59`). Omite `view:cache` (`.github/workflows/ci.yml:183-187`), el Pest completo (`.github/workflows/ci.yml:252-253`), Pint completo (`.github/workflows/ci.yml:180-181`) y `composer audit` (`.github/workflows/ci.yml:215-216`).

   Corrección: mantener los tests dirigidos como comprobación rápida, pero añadir exactamente esos cuatro comandos completos antes del commit.

8. El test nuevo de nonce solo renderiza `x-muni::gob-stripe` directamente (`tests/Feature/Seguridad/EstilosDelPaqueteConNonceTest.php:18-31`). Puede pasar aunque falle la sustitución del marcador, la cabecera CSP o la integración con una petición real. El repositorio ya tiene esas comprobaciones en `CuerpoCoherenteConLaPoliticaTest.php:31-67` y `NoncePorPeticionTest.php:39-95`.

   Corrección: incluir esos tests existentes en la verificación dirigida o ejecutar Pest completo; no aceptar únicamente el render aislado.

9. El comando de conflicto está mal expresado como criterio de éxito (`plan.md:44`): `grep` devuelve código 1 cuando no encuentra marcadores, justamente el resultado esperado. Bajo `verificar.sh`, eso se registra como fallo (`/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:80-93`).

   Corrección exacta: usar `! grep -q -E '^(<{7}|={7}|>{7})' composer.lock`, o `test -z "$(grep ... composer.lock)"`.

10. La precondición no comprueba realmente `MERGE_HEAD` (`plan.md:32`) y sugiere `merge --abort` ante cualquier estado no limpio. Eso es ambiguo y puede ocultar cambios locales ajenos.

    Corrección exacta:

    ```bash
    merge_head="$(git rev-parse --git-path MERGE_HEAD)"
    if test -e "$merge_head"; then
        git merge --abort
    fi
    test -z "$(git status --porcelain --untracked-files=all)" || {
        echo "árbol sucio; detenerse" >&2
        exit 1
    }
    ```

11. `COMPOSER_AUTH` queda exportado para toda la sesión (`plan.md:35-42`), por lo que también se hereda a Artisan, Pest, PHPStan, Pint y el commit. Aunque no se escribe en `verificacion.txt`, amplía innecesariamente la superficie de exposición.

    Corrección: limitarlo al comando Composer mediante una asignación de entorno y ejecutar `unset COMPOSER_AUTH` inmediatamente después. No imprimir nunca el valor de `COMPOSER_AUTH` ni de `GH_TOKEN`.

12. La comprobación de supply chain solo valida referencias y rechaza algunas URL SSH (`.superpowers/minimax/conflicto-182/lock_igual.py:23-28`; `tests/Unit/PinDeFilamentShieldTest.php:218-240`). No exige que el paquete objetivo conserve exactamente el repositorio GitHub esperado ni que su `dist.url` sea HTTPS del repositorio municipal.

    Corrección: verificar `source.url`, `source.reference`, `dist.url` y `dist.reference` contra `https://github.com/muni-graneros/laravel-muni-ui.git` y el commit esperado; ejecutar también `composer audit`.

13. La verificación final prueba que `origin/develop` es ancestro y que el commit tiene dos padres (`plan.md:63-66`), pero no prueba que el segundo padre sea exactamente el develop usado. Un merge distinto podría pasar.

    Corrección exacta: conservar `OLD_HEAD` y `DEVELOP_SHA`, y exigir:

    ```bash
    test "$(git rev-parse HEAD^1)" = "$OLD_HEAD"
    test "$(git rev-parse HEAD^2)" = "$DEVELOP_SHA"
    ```

CRITICA: OBJECIONES
