<!-- crítica: codex, 2026-11-29T14:59:09-03:00 -->
1. El diagnóstico de base está desactualizado: el plan afirma 6 commits, pero `HEAD..origin/develop` contiene 12. Develop añade `config/sentry.php`, `app/Support/EnteroDeEntorno.php`, `composer.lock`, CI, assets y tests (`origin/develop:config/sentry.php:34-53`; `.github/workflows/ci.yml:140-202`). Corrección: después del fetch recalcular refs, conteo y conflictos; no reutilizar el diagnóstico de `/tmp/claude-1000/critica-plan.jCkI42/plan.md:4-5`.

2. La verificación cubre solo la paleta, PHPStan y dos archivos de Pint (`plan.md:43-49`). Puede pasar aunque fallen los cambios de Sentry, el endurecimiento del CI o los assets de Filament. El propio CI exige auditoría, migraciones, Pest completo y assets alineados (`.github/workflows/ci.yml:158-202`). Corrección: ejecutar, como mínimo, `tests/Unit/EnteroDeEntornoTest.php`, `ConfigEnvVaciaTest.php`, `CiSinTokenEnDiscoTest.php`, `AssetsDeFilamentAlineadosTest.php`, `composer audit --no-dev --format=plain`, Pint completo y Pest completo en el entorno MariaDB del CI.

3. `PaletaDelPanelConContrasteTest` tiene falsos positivos: usa blanco por defecto si falta la clave de texto (`tests/Feature/PaletaDelPanelConContrasteTest.php:19-20`) y no comprueba los cuatro colores esperados. Un proveedor incorrecto podría pasar con colores arbitrarios de alto contraste. Corrección: eliminar los `??`, exigir todas las claves del mapa y comparar cada paleta con `Color::generateV3Palette()` y los valores definidos en `AdminPanelProvider.php:129-132`. La implementación interna de Filament 5.12 no está disponible porque `vendor/` no existe: NO VERIFICADO.

4. La comprobación de conflicto solo busca marcadores en `CHANGELOG.md` y no incluye `|||||||` (`plan.md:29-31`). Corrección: buscar en todo el árbol con `git grep -n -E '^(<<<<<<<|=======|>>>>>>>|\|\|\|\|\|\|\|)'` y ejecutar `git diff --check`.

5. La aceptación final solo compara nombres de archivos (`plan.md:51-56`). Podría pasar con contenido incorrecto dentro de esos tres archivos. Corrección: guardar el SHA previo al merge y verificar `HEAD^1` contra él, `HEAD^2` contra el SHA recién obtenido de `origin/develop`, comprobar el contenido exacto del `CHANGELOG` y que proveedor/test coincidan con el parche previo del PR. Verificar también el mensaje y ausencia de `Co-Authored-By`/atribuciones.

6. El plan llama “Composer del CI” a `composer:2.11.1` y añade `--ignore-platform-reqs` (`plan.md:32-37`), pero el CI usa Composer v2 sin esa opción y PHP 8.5 (`.github/workflows/ci.yml:122-156`), mientras el proyecto requiere PHP `^8.4` (`composer.json:14-20`). Corrección: usar un entorno equivalente al CI, quitar `--ignore-platform-reqs` o ejecutar además una instalación sin esa opción; comprobar `php -v`, `composer --version` y que no se altere el lock.

7. `COMPOSER_AUTH` queda exportada para todos los comandos posteriores (`plan.md:34-36`), no solo Composer. Eso contradice el aislamiento que el CI aplica por paso (`.github/workflows/ci.yml:140-147`) y deja la credencial disponible para `artisan`, verificadores y procesos hijos. Corrección: pasarla como variable temporal exclusivamente al `docker run` y hacer `unset COMPOSER_AUTH` inmediatamente; no afirmar “nunca a archivos” sin verificar el comportamiento del daemon Docker: NO VERIFICADO.

8. `git checkout -- composer.lock` puede descartar cambios locales si la precondición de árbol limpio no se cumple (`plan.md:27`, `:37`). Corrección: abortar ante cualquier estado sucio o cambio inesperado del lock y pedir intervención; no restaurar archivos automáticamente.

9. `V` se define como variable no exportada (`plan.md:6`) pero se usa en comandos que podrían ejecutarse en shells separados (`plan.md:45`, `:53`). Corrección: usar la ruta absoluta de `verificar.sh` en cada comando o declarar `export V=...`.

CRITICA: OBJECIONES
1. El diagnóstico de base está desactualizado: el plan afirma 6 commits, pero `HEAD..origin/develop` contiene 12. Develop añade `config/sentry.php`, `app/Support/EnteroDeEntorno.php`, `composer.lock`, CI, assets y tests (`origin/develop:config/sentry.php:34-53`; `.github/workflows/ci.yml:140-202`). Corrección: después del fetch recalcular refs, conteo y conflictos; no reutilizar el diagnóstico de `/tmp/claude-1000/critica-plan.jCkI42/plan.md:4-5`.

2. La verificación cubre solo la paleta, PHPStan y dos archivos de Pint (`plan.md:43-49`). Puede pasar aunque fallen los cambios de Sentry, el endurecimiento del CI o los assets de Filament. El propio CI exige auditoría, migraciones, Pest completo y assets alineados (`.github/workflows/ci.yml:158-202`). Corrección: ejecutar, como mínimo, `tests/Unit/EnteroDeEntornoTest.php`, `ConfigEnvVaciaTest.php`, `CiSinTokenEnDiscoTest.php`, `AssetsDeFilamentAlineadosTest.php`, `composer audit --no-dev --format=plain`, Pint completo y Pest completo en el entorno MariaDB del CI.

3. `PaletaDelPanelConContrasteTest` tiene falsos positivos: usa blanco por defecto si falta la clave de texto (`tests/Feature/PaletaDelPanelConContrasteTest.php:19-20`) y no comprueba los cuatro colores esperados. Un proveedor incorrecto podría pasar con colores arbitrarios de alto contraste. Corrección: eliminar los `??`, exigir todas las claves del mapa y comparar cada paleta con `Color::generateV3Palette()` y los valores definidos en `AdminPanelProvider.php:129-132`. La implementación interna de Filament 5.12 no está disponible porque `vendor/` no existe: NO VERIFICADO.

4. La comprobación de conflicto solo busca marcadores en `CHANGELOG.md` y no incluye `|||||||` (`plan.md:29-31`). Corrección: buscar en todo el árbol con `git grep -n -E '^(<<<<<<<|=======|>>>>>>>|\|\|\|\|\|\|\|)'` y ejecutar `git diff --check`.

5. La aceptación final solo compara nombres de archivos (`plan.md:51-56`). Podría pasar con contenido incorrecto dentro de esos tres archivos. Corrección: guardar el SHA previo al merge y verificar `HEAD^1` contra él, `HEAD^2` contra el SHA recién obtenido de `origin/develop`, comprobar el contenido exacto del `CHANGELOG` y que proveedor/test coincidan con el parche previo del PR. Verificar también el mensaje y ausencia de `Co-Authored-By`/atribuciones.

6. El plan llama “Composer del CI” a `composer:2.11.1` y añade `--ignore-platform-reqs` (`plan.md:32-37`), pero el CI usa Composer v2 sin esa opción y PHP 8.5 (`.github/workflows/ci.yml:122-156`), mientras el proyecto requiere PHP `^8.4` (`composer.json:14-20`). Corrección: usar un entorno equivalente al CI, quitar `--ignore-platform-reqs` o ejecutar además una instalación sin esa opción; comprobar `php -v`, `composer --version` y que no se altere el lock.

7. `COMPOSER_AUTH` queda exportada para todos los comandos posteriores (`plan.md:34-36`), no solo Composer. Eso contradice el aislamiento que el CI aplica por paso (`.github/workflows/ci.yml:140-147`) y deja la credencial disponible para `artisan`, verificadores y procesos hijos. Corrección: pasarla como variable temporal exclusivamente al `docker run` y hacer `unset COMPOSER_AUTH` inmediatamente; no afirmar “nunca a archivos” sin verificar el comportamiento del daemon Docker: NO VERIFICADO.

8. `git checkout -- composer.lock` puede descartar cambios locales si la precondición de árbol limpio no se cumple (`plan.md:27`, `:37`). Corrección: abortar ante cualquier estado sucio o cambio inesperado del lock y pedir intervención; no restaurar archivos automáticamente.

9. `V` se define como variable no exportada (`plan.md:6`) pero se usa en comandos que podrían ejecutarse en shells separados (`plan.md:45`, `:53`). Corrección: usar la ruta absoluta de `verificar.sh` en cada comando o declarar `export V=...`.

CRITICA: OBJECIONES
