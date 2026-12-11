1. `tests/Unit/ImagenOrganizacionTest.php:7,23` — El plan exige Pest, pero el archivo es PHPUnit clásico. Corrección: convertirlo a sintaxis Pest y ejecutar `./vendor/bin/pest`.

2. `verificacion.txt:843-862` — PHPStan solo analizó el test nuevo y se ejecutó sin `carga-segura`; no prueba el comando completo del plan. Corrección: ejecutar `~/bin/carga-segura org-atencionvecino-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G`.

3. `tests/Unit/ImagenOrganizacionTest.php:195-208` — El test elimina las expresiones dinámicas antes de verificar mayúsculas; una definición con `$GITHUB_REPOSITORY` sin normalizar podría pasar. Corrección: probar explícitamente `Graneros-Municipalidad/atencionvecino` y exigir `graneros-municipalidad/atencionvecino`, además de verificar la expansión `,,` o equivalente.

4. `tests/Unit/ImagenOrganizacionTest.php:304-323` — El test de limpieza verifica indirectamente la ruta de listado, pero no garantiza que el `DELETE` use el prefijo seleccionado. Corrección: exigir explícitamente rutas de listado y borrado con `/$PREFIJO/$OWNER/packages/...`.

5. `tests/Unit/ImagenOrganizacionTest.php:223` — `str_starts_with()` acepta imágenes como `muni-php-runtime-malicioso`; la excepción debe ser únicamente el repositorio `ghcr.io/muni-graneros/muni-php-runtime`. Corrección: comparar el nombre de repositorio exacto, separando tag/digest.

No detecté secretos expuestos, inyección, IDOR, SSRF ni cambios funcionales fuera del alcance en el diff.

VEREDICTO: CAMBIOS
1. `tests/Unit/ImagenOrganizacionTest.php:7,23` — El plan exige Pest, pero el archivo es PHPUnit clásico. Corrección: convertirlo a sintaxis Pest y ejecutar `./vendor/bin/pest`.

2. `verificacion.txt:843-862` — PHPStan solo analizó el test nuevo y se ejecutó sin `carga-segura`; no prueba el comando completo del plan. Corrección: ejecutar `~/bin/carga-segura org-atencionvecino-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G`.

3. `tests/Unit/ImagenOrganizacionTest.php:195-208` — El test elimina las expresiones dinámicas antes de verificar mayúsculas; una definición con `$GITHUB_REPOSITORY` sin normalizar podría pasar. Corrección: probar explícitamente `Graneros-Municipalidad/atencionvecino` y exigir `graneros-municipalidad/atencionvecino`, además de verificar la expansión `,,` o equivalente.

4. `tests/Unit/ImagenOrganizacionTest.php:304-323` — El test de limpieza verifica indirectamente la ruta de listado, pero no garantiza que el `DELETE` use el prefijo seleccionado. Corrección: exigir explícitamente rutas de listado y borrado con `/$PREFIJO/$OWNER/packages/...`.

5. `tests/Unit/ImagenOrganizacionTest.php:223` — `str_starts_with()` acepta imágenes como `muni-php-runtime-malicioso`; la excepción debe ser únicamente el repositorio `ghcr.io/muni-graneros/muni-php-runtime`. Corrección: comparar el nombre de repositorio exacto, separando tag/digest.

No detecté secretos expuestos, inyección, IDOR, SSRF ni cambios funcionales fuera del alcance en el diff.

VEREDICTO: CAMBIOS
