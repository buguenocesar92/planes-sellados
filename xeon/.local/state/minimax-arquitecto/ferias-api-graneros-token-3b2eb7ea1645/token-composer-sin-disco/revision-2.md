Revisé las tres tareas contra el plan: el Dockerfile, `ci.yml` y el test nuevo. Cumplen el plan y no encontré nada que bloquee.

**El único ítem de la revisión 1 está corregido.** Faltaba la verificación en verde de la Tarea 1. Ahora está al final de `verificacion.txt`: 9 tests pasan, con salida 0.

**Tarea 1 (test de candado):**
- Están los 8 casos del plan.
- Las funciones auxiliares y la constante llevan «Token» en el nombre para no chocar con las de otros tests.
- Se revisan todos los workflows del repo.
- Solo se exige el token en los pasos con `composer install` o `composer update`; `composer audit` y Pest no lo reciben.
- La RUN del Dockerfile se ejecuta de verdad con `sh`, con un `composer` falso y el secreto en un archivo temporal. Después se comprueba que el token no quedó en el home de Composer ni en el directorio de trabajo.
- El rojo es real: en la base fallan 6 y pasan 3. Los 3 que pasan (el de nivel de workflow o job y los dos sin secreto) ya se cumplían antes del cambio, así que está bien.
- El commit usa `chore(ci):` y no el `test:` que decía el plan. Es correcto, porque las reglas del repo no admiten el tipo `test`.

**Tarea 2 (Dockerfile):**
- La RUN arma `COMPOSER_AUTH` dentro del mismo shell. Ya no hay `cp`, ni `composer config --global`, ni `mkdir "$COMPOSER_HOME"`.
- El JSON pasa tal cual; con un token crudo se le quitan los espacios.
- El comentario nuevo explica por qué: la capa intermedia más `cache-to mode=max` llevaban el token a la caché de Actions.
- No hay inyección: el secreto va entre comillas dobles y nunca pasa por `eval`.
- El resto del Dockerfile no se tocó.

**Tarea 3 (CI):**
- Los dos `setup-php` llevan `env: GITHUB_TOKEN: ''` con su comentario.
- Se quitaron `COMPOSER_GH_TOKEN` y el bloque `composer config --global` en los dos pasos de instalación.
- La expresión de `COMPOSER_AUTH`, tal como la entrega YAML, es idéntica a la constante del test.
- No se tocaron `desplegar.yml`, `runs-on` ni los pins.

**Verificaciones:** todas las del plan están en `verificacion.txt` con salida 0: Pest, actionlint, los dos `! grep`, Pint, PHPStan, red-team-fuzzer y universal-pattern-detector. El diff solo toca los 3 archivos previstos.

Observaciones menores, ninguna bloquea:
- En las primeras corridas de Pest con `tests/Feature` y `tests/Unit` aparecen avisos «!» por un `file_get_contents` de una ruta del worktree. Es del entorno y no viene de este cambio. Al repetir la verificación 2 de la Tarea 2 salió limpia: 14 pasan y 1 se omite porque falta la extensión yaml.
- En la verificación 4 de la Tarea 3 hay algo raro: la lista muestra avisos «!», pero la línea de resumen dice «2 skipped, 1565 passed» y no menciona avisos. Puede ser la compactación del archivo. Ese bloque no se repitió en limpio.
- `tests/Unit/TokenDeComposerSinDiscoTest.php:312` (`correrRunDelSecreto`) no borra el directorio temporal `token-composer-*`. Solo quedan tokens falsos, así que no hay riesgo.

VEREDICTO: APROBADO
