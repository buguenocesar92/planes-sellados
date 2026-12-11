**Revisión de `req-integracion-anon`, ronda 1: apruebo, no hay cambios que pedir.** Revisé el diff completo, los tres commits, el adaptador y `verificacion.txt` contra el plan; no ejecuté comandos.

**Tarea 1: el adaptador calza el contrato real**
- En `AnonimizadorHttp.php:34-37` el token se recorta antes de comprobar el largo mínimo de 32, como pide el plan.
- En `AnonimizadorHttp.php:121-129` un 401 da `anonimizador_no_autorizado`, un 422 da `entrada_rechazada` y cualquier otro estado distinto de 200 da `anonimizador_no_disponible`. La validación de `texto` y `entidades` no cambió.
- El docblock de `AnonimizacionFallida` ya lista los dos códigos nuevos.
- Los cinco fixtures son byte a byte los del plan, y el `ref` es ficticio.
- `AnonimizadorContratoTest.php` es idéntico al test de aceptación.
- La verificación muestra primero el rojo esperado: salía `anonimizador_no_disponible` donde se esperaba `anonimizador_no_autorizado`. Después, la suite pasa con 151 tests, y PHPStan y Pint salen OK.

**Tarea 2: humo contra el anonimizador real**
- `AnonimizadorHumoTest.php` es idéntico al del plan.
- `humo.sh` da `3 passed` contra el servicio real.
- En la suite normal los 3 tests de humo quedan `skipped` y la suite sale con 0 fallos.
- No se creó `bloqueo.md`, lo que cuadra con que el servicio respondió lo esperado.

**Tarea 3: README del módulo**
- La sección `## Anonimizador (obligatorio para el puente GitHub)` cubre las dos variables, el contrato con el tope de `ANONIMIZADOR_MAX_CARACTERES`, el fallo cerrado con `github_anonimizacion_fallida` y la tabla con los 7 códigos, cada uno con su causa y qué revisar. También dice qué pasa por el anonimizador y que los encabezados no.
- `--lote` y `--motivo-lote` quedan documentadas con un ejemplo cada una: la idempotencia, el mínimo de 10 caracteres y el evento `lote_reemplazado`.
- `ReadmeModuloTest.php` es idéntico al del plan; pasó de rojo a verde con 152 tests.

**Verificación final.** Las seis etapas que pide el plan están y todas salen con código 0:
- Pest: 152 pasados y 3 saltados.
- Humo: 3 pasados.
- PHPStan: sin errores.
- Pint: `passed`.
- `red-team-fuzzer`: 0 hallazgos.
- `universal-pattern-detector`: 0 altos y 0 medios. Los 16 bajos son de archivos que este diff no toca.
- `docker stop` de las dos bases de prueba.

`verificacion.txt` no comprueba por sí solo que, tras el humo, ya no estén el contenedor ni `humo.env`. Lo doy por bueno porque la limpieza viene de `humo.sh`, que no se modificó y que el plan dice que fue probado antes de sellar, y porque `humo.env` no aparece en el diff.

**Seguridad y alcance.** Ningún mensaje ni test lleva el texto ni el token, y el test de errores lo comprueba de forma explícita. El token de los tests es ficticio, el `ref` del fixture también, y no hay secretos en el código. El cambio no toca nada fuera de alcance: ni `/restituir`, ni `/embeber`, ni el servicio, ni los archivos protegidos.

VEREDICTO: APROBADO
