## Revisión 4: esqueleto-construible

Los nueve ítems de la revisión 2 quedaron corregidos. Los verifiqué en el código, no solo en la evidencia:

| Ítem rev. 2 | Estado | Dónde |
|---|---|---|
| 1. El CI quedaba rojo por falta de credenciales | ✓ Ahora se decide por sonda y se omite con `markTestSkipped`. `seOmitePorHerramientaAusente` queda solo en los `->skip()` | `ElProyectoGeneradoArrancaTest.php:90-94`, `:70`, `:130`; job «Pint + Pest» en verde en GitHub sobre `7c51859` (`verificacion.txt`, bloque `ci-github`) |
| 2. `use RuntimeException;` | ✓ Borrado; `grep -c "has no effect"` da 0 | `ayudas.php:5-12` |
| 3. Funciones globales sin guarda | ✓ Movidas a `ayudas.php`, cada una con `function_exists` | `ayudas.php:121-261` |
| 4. `afterEach` con `glob` | ✓ Borra solo `$this->destino` | `EsqueletoConstruibleTest.php:10-20` |
| 5. `esFallaDeEntorno` demasiado ancha | ✓ Eliminada | — |
| 6. Copias huérfanas | ✓ Los ocho casos usan `$this->dir` | `MotorPostgresTest.php:31,54,75,131,148,156,168,226` |
| 7. Ancla sin coma y JSON sin validar | ✓ Captura `(?<coma>,?)`, cubre las dos ramas y valida antes de escribir | `tools/extensiones-del-motor.php:111-136` |
| 8. Retiro silencioso | ✓ El lock se sincroniza siempre | `tools/extensiones-del-motor.php:110,139-157` |
| 9. Ningún Composer real lo confirmaba | ✓ `composer validate` en el caso sin red, y un test que demuestra que detecta un lock desfasado | `ElProyectoGeneradoArrancaTest.php:67-68`, `ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php` |

**Criterios del plan:**
- **Tarea 3:** cumple. En local el caso de punta a punta salió en verde, no omitido: «3 passed».
- **Tarea 4:** cumple. Rojo con 4 failed (el plan esperaba 5) y verde con 15 passed; la diferencia de conteo no afecta a ningún criterio.
- **Tarea 5:** cumple. Rojo con 2 failed y verde con 8 passed.
- **Tarea 6:** cumple en el código.
- **Alcance:** `ci.yml` no se tocó.
- **Desviación del plan:** la sonda usa `composer show --available`. Es necesaria, porque sin `--available` Composer solo mira lo instalado y el proyecto todavía no tiene `vendor/`. La doy por buena.
- **Seguridad:** sin hallazgos de inyección, IDOR, SSRF ni secretos. Los `Process` se lanzan con argv, sin shell; el motivo de la omisión pasa por `resumenSinCredenciales()`; los escáneres dan 0 ALTO y 0 MEDIO, y esta vez el detector recibió el archivo explícito.

## Ítems de CAMBIOS

1. **El CI de GitHub sobre el HEAD está rojo y nadie lo diagnosticó.**
   - **Dónde:** `verificacion.txt`, último bloque (`ci-github.sh`, `exit=1`): `failure Pint + PHPStan + audit` y `failure CI listo` en `7c51859`.
   - **Qué falla:** el job `estatico` (`.github/workflows/ci.yml:32-105`) corre Pint, PHPStan y `composer audit --no-dev`. Pint y PHPStan pasan en local, así que lo más probable es que falle `composer audit` o la instalación. No se puede descartar que lo cause este diff, porque toca `composer.json` y `composer.lock`. `CI listo` bloquea el merge.
   - **Corrección:** abrir el log del paso que falla y anotar la causa en `reporte.md`.
     - Si es un aviso de seguridad ajeno a este carril, demostrarlo: el mismo job tiene que fallar igual sobre la base `8b0321ca` u `origin/develop`. Se documenta como el rojo de FrankenPHP.
     - Si lo causa el diff (por ejemplo, el lock o el manifiesto), corregirlo y volver a correr `ci-github.sh` hasta que dé verde.

2. **La Tarea 6 pasó a verde sin ningún cambio de código y sin explicación.**
   - **Dónde:** `verificacion.txt`, bloques de la tarea 6, en este orden:
     1. `:1186-1213`: `composer validate` dice que el lock del proyecto generado no está al día («The lock file is not up to date»), mientras el modelo del repo, en `ElProyectoGeneradoArrancaTest.php:62`, lo da por bueno.
     2. `:1214-1266`: la sonda pasa, pero `composer install` recibe un 404 de GitHub al bajar `hefesto/laravel-ui`, `-shared` y `-candados`. Es la firma de un fallo de autenticación en un repositorio privado.
     3. `:1267-1274`: «4 passed».
   - **Qué está mal:** el commit `7c518598` no toca ni el lock ni la herramienta. Algo del entorno cambió entre corridas, y no queda registrado qué. El plan es explícito (Tarea 6, criterios): «si se queja, NO se tapa».
   - **Además:**
     - La corrida 1 indica que el modelo del hash no coincidió con el Composer local en ese momento.
     - La corrida 2 demuestra que la sonda puede dar verde en un entorno que no puede descargar. En ese caso el test queda rojo por una causa de entorno, que es el modo de falla que el plan quería eliminar.
   - **Corrección:** anotar en `reporte.md`, con evidencia, qué cambió entre las corridas: la salida de `composer --version` y si cambiaron `COMPOSER_HOME`, `PATH` o `COMPOSER_AUTH`. Después, repetir en serie con `verificar.sh` el comando verde de la tarea 6, dos veces seguidas, sin tocar nada entre una y otra, para demostrar que el verde se sostiene. Si la causa es la versión de Composer, declararla en el comentario de `elLockDelProyectoEstaFresco` (`tests/Generador/Nucleo/ayudas.php:243-261`).

3. **La suite completa local no cumple la salida esperada del plan.**
   - **Dónde:** `verificacion.txt`, bloque `final` de `pest --compact --exclude-filter=...`: «812 failed … exit=2», todos por `getaddrinfo for db failed`, es decir, no había MariaDB.
   - **Qué está mal:** el plan esperaba exit 0.
   - **Corrección:** hay dos caminos.
     - Repetir la suite con una base aislada (`tools/dev/test-aislado.sh esqueleto`, o una MariaDB propia).
     - O declarar en `reporte.md` que la suite completa la cubre el job `Pint + Pest` de GitHub, en verde sobre `7c51859`, y que la corrida local falló por falta de base de datos. Este segundo camino vale solo si se cierra antes el ítem 1.

## Observaciones (no bloquean)

- `ElProyectoGeneradoArrancaTest.php:94` imprime `$resultado['salida']` sin pasarlo por `resumenSinCredenciales()`. Lo dicta el texto del plan y Composer normalmente no imprime el token, pero lo coherente sería pasarlo por el mismo filtro.
- No existe `reporte.md` en `.superpowers/minimax/esqueleto-construible/`: los ítems 1 a 3 lo necesitan.

VEREDICTO: CAMBIOS
