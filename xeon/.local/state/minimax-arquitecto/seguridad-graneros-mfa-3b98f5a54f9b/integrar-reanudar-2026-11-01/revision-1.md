1. `package-lock.json:3815-3817`: fija `follow-redirects` en `1.16.1`, aunque `package.json:64` exige `1.16.2`. Regenerar el lock y verificar la versión mínima exigida.

2. `tests/Feature/CodigoDeRescateTest.php:133-138`: el doble de Broadcast no invalida conexiones cacheadas; las expectativas de `terminateUserConnections()` fallan. Reiniciar los drivers tras configurar `reverb-doble`, conservando las aserciones `once()` de las líneas 601 y 610.

3. `tests/Feature/RescateDelSegundoFactorTest.php:90-99`: después de `session()->regenerate()`, la siguiente petición usa una sesión/cookie obsoleta y recibe 302. Corregir el test para continuar con la sesión regenerada y comprobar realmente `/admin` con 200; no eliminar la regeneración ni sembrar manualmente la marca MFA.

4. `Dockerfile:164`: la imagen no contiene `bash`; fallan 20 pruebas de workflows con `bash: not found`. Instalar `bash` en la imagen de test/runtime o ejecutar esas pruebas en una imagen que lo incluya, y repetir la suite.

5. `tests/Feature/CandadosDelEcosistemaTest.php:42`: la suite falla porque `vendor/composer/installed.json` identifica `laravel-muni-shared` como `dev-feature/...`, que el candado no puede comparar como versión `>=1.19.0`. Resolver el contrato de versión manteniendo la referencia requerida por el plan, o demostrar que es preexistente ejecutando el mismo candado contra `MERGE_HEAD` y documentarlo.

6. `tests/Feature/Consola/ZiggyListaBlancaTest.php:146,171`, `tests/Feature/LarastanVeLosComandosDeLaAppTest.php:5-9`, `tests/Feature/MfaDelPaqueteTest.php:13`, `tests/Feature/PantallasAutenticadasSinCacheTest.php:3-10`, `tests/Feature/RecordarmeNoSaltaLaContrasenaTest.php:3-9`, `tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php:3-10`, `tests/Feature/SesionAMediasNoAtrapaTest.php:10-14`: `verificacion.txt:228-235` reporta fallos de Pint; además `MfaDelPaqueteTest.php:13` conserva un import no usado. Aplicar Pint a esos archivos y repetir `pint --test`.

7. `README.md:54`: sigue declarando `4050+` pruebas, pero la corrida reporta una suite de aproximadamente 4995 casos. Actualizarlo al número real de la suite verde.

8. `/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/resoluciones.md`: falta el artefacto obligatorio de la Tarea 1. Crear las 14 resoluciones contrastadas, sin `DISCREPA`, antes de cerrar la integración.

VEREDICTO: CAMBIOS
1. `package-lock.json:3815-3817`: fija `follow-redirects` en `1.16.1`, aunque `package.json:64` exige `1.16.2`. Regenerar el lock y verificar la versión mínima exigida.

2. `tests/Feature/CodigoDeRescateTest.php:133-138`: el doble de Broadcast no invalida conexiones cacheadas; las expectativas de `terminateUserConnections()` fallan. Reiniciar los drivers tras configurar `reverb-doble`, conservando las aserciones `once()` de las líneas 601 y 610.

3. `tests/Feature/RescateDelSegundoFactorTest.php:90-99`: después de `session()->regenerate()`, la siguiente petición usa una sesión/cookie obsoleta y recibe 302. Corregir el test para continuar con la sesión regenerada y comprobar realmente `/admin` con 200; no eliminar la regeneración ni sembrar manualmente la marca MFA.

4. `Dockerfile:164`: la imagen no contiene `bash`; fallan 20 pruebas de workflows con `bash: not found`. Instalar `bash` en la imagen de test/runtime o ejecutar esas pruebas en una imagen que lo incluya, y repetir la suite.

5. `tests/Feature/CandadosDelEcosistemaTest.php:42`: la suite falla porque `vendor/composer/installed.json` identifica `laravel-muni-shared` como `dev-feature/...`, que el candado no puede comparar como versión `>=1.19.0`. Resolver el contrato de versión manteniendo la referencia requerida por el plan, o demostrar que es preexistente ejecutando el mismo candado contra `MERGE_HEAD` y documentarlo.

6. `tests/Feature/Consola/ZiggyListaBlancaTest.php:146,171`, `tests/Feature/LarastanVeLosComandosDeLaAppTest.php:5-9`, `tests/Feature/MfaDelPaqueteTest.php:13`, `tests/Feature/PantallasAutenticadasSinCacheTest.php:3-10`, `tests/Feature/RecordarmeNoSaltaLaContrasenaTest.php:3-9`, `tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php:3-10`, `tests/Feature/SesionAMediasNoAtrapaTest.php:10-14`: `verificacion.txt:228-235` reporta fallos de Pint; además `MfaDelPaqueteTest.php:13` conserva un import no usado. Aplicar Pint a esos archivos y repetir `pint --test`.

7. `README.md:54`: sigue declarando `4050+` pruebas, pero la corrida reporta una suite de aproximadamente 4995 casos. Actualizarlo al número real de la suite verde.

8. `/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/resoluciones.md`: falta el artefacto obligatorio de la Tarea 1. Crear las 14 resoluciones contrastadas, sin `DISCREPA`, antes de cerrar la integración.

VEREDICTO: CAMBIOS
