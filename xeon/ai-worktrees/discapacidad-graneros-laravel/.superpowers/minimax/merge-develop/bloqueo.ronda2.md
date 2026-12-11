# Bloqueo ronda 2 — paso 2 (línea base con BD): condición de parada

Pasos 0, 1 y 2.1 a 2.5 OK (composer install, arriba, package:discover y preparar salieron con 0).
Paso 2.6: `feature-antes-bd.log` (commit 0189ab8) termina con:

    Tests:    9 failed, 1067 warnings (5110 assertions)

No hay línea `N passed` con N > 0: según el plan, la línea base no sirve.

Causa: casi todos los tests terminan como WARN y no como PASS, por
`file_get_contents(<raiz>/<archivo de entorno>): Failed to open stream` (tests/TestCase.php:27, phpdotenv).
Pest cuenta esos tests como warnings. La regla 3 del plan prohíbe crear el archivo de entorno, así que no se
puede silenciar. La prueba del arquitecto ya mostraba el mismo patrón (18 tests, todos «warnings», 0 failed).
Por eso el criterio «N passed» de la 13' no puede cumplirse en este entorno.

Los 9 failed son RedisAutenticadoTest > "valida la clave contando las líneas que phpdotenv leería"
(datasets: corta, duplicada, duplicada con espacios, duplicada con export, entre comillas, null, sin línea,
solo con export, una línea). Leen el archivo de entorno que no existe.

Decisión pedida al arquitecto: o `ci-php.sh` entrega el archivo de entorno de pruebas como hace el CI, o la 13'
usa «passed + warnings» como cifra de no regresión.

Los pasos 3 a 6 no se ejecutaron: no se tocó nada en el worktree del carril. Limpieza del paso 7 hecha.
