1. `tests/Generador/CiSinDependabotAlXeonTest.php:19` — La detección por línea distingue mayúsculas en `dependabot[bot]`. Una variante como `Dependabot[bot]` pasa inadvertida en un generador o en una condición `if:` aunque la misma línea mencione `xeon`. Aplica la comparación insensible a mayúsculas a ambos términos y añade un caso que compruebe el número de línea.

2. `tests/Generador/CiSinDependabotAlXeonTest.php:42` — El recorrido acepta YAML en subdirectorios de `.github/workflows/` y archivos PHP, SH o STUB dentro de esa misma carpeta. Limita ese origen a los YAML directamente bajo `.github/workflows/`, busca los workflows de presets de forma recursiva y restringe los archivos de código a `generador/`, `tools/` y `presets/`.

3. `tests/Generador/CiSinDependabotAlXeonTest.php:72` — Los ejemplos solo ejercitan el detector por línea. La prueba del árbol limpio seguiría pasando si se eliminara la detección YAML por job. Conserva los tres casos del plan y añade casos positivos para `runs-on` como cadena multilínea y como lista, con la mención de `dependabot` en una línea sin los otros marcadores. Comprueba que ambos produzcan el hallazgo `ruta: job <nombre>`.

4. `verificacion.txt:109` y `verificacion.txt:117` — Las dos ejecuciones finales devolvieron `0`, pero analizaron cero archivos. La ejecución anterior sobre un archivo cubre solo el test nuevo y precede al cambio de compatibilidad. Registra ambos escáneres con un alcance que incluya los archivos del cambio final y con código de salida `0`.

5. `verificacion.txt:125` — La última corrida registra `pass` o `skipping` y una comparación de `headRefOid` con `HEAD`, pero omite `--fail-fast`, exigido por el plan sellado. Registra el comando de CI con esa opción y la comprobación del SHA revisado.

6. `log.txt:2447` — El mensaje del commit resume el resultado de `git grep -n` en lugar de incluir su salida literal. En el commit que incorpora el candado, la búsqueda también encuentra las menciones del propio test. Incluye en el mensaje del commit la salida literal de la búsqueda e identifica la revisión sobre la que se obtuvo.

VEREDICTO: CAMBIOS
1. `tests/Generador/CiSinDependabotAlXeonTest.php:19` — La detección por línea distingue mayúsculas en `dependabot[bot]`. Una variante como `Dependabot[bot]` pasa inadvertida en un generador o en una condición `if:` aunque la misma línea mencione `xeon`. Aplica la comparación insensible a mayúsculas a ambos términos y añade un caso que compruebe el número de línea.

2. `tests/Generador/CiSinDependabotAlXeonTest.php:42` — El recorrido acepta YAML en subdirectorios de `.github/workflows/` y archivos PHP, SH o STUB dentro de esa misma carpeta. Limita ese origen a los YAML directamente bajo `.github/workflows/`, busca los workflows de presets de forma recursiva y restringe los archivos de código a `generador/`, `tools/` y `presets/`.

3. `tests/Generador/CiSinDependabotAlXeonTest.php:72` — Los ejemplos solo ejercitan el detector por línea. La prueba del árbol limpio seguiría pasando si se eliminara la detección YAML por job. Conserva los tres casos del plan y añade casos positivos para `runs-on` como cadena multilínea y como lista, con la mención de `dependabot` en una línea sin los otros marcadores. Comprueba que ambos produzcan el hallazgo `ruta: job <nombre>`.

4. `verificacion.txt:109` y `verificacion.txt:117` — Las dos ejecuciones finales devolvieron `0`, pero analizaron cero archivos. La ejecución anterior sobre un archivo cubre solo el test nuevo y precede al cambio de compatibilidad. Registra ambos escáneres con un alcance que incluya los archivos del cambio final y con código de salida `0`.

5. `verificacion.txt:125` — La última corrida registra `pass` o `skipping` y una comparación de `headRefOid` con `HEAD`, pero omite `--fail-fast`, exigido por el plan sellado. Registra el comando de CI con esa opción y la comprobación del SHA revisado.

6. `log.txt:2447` — El mensaje del commit resume el resultado de `git grep -n` en lugar de incluir su salida literal. En el commit que incorpora el candado, la búsqueda también encuentra las menciones del propio test. Incluye en el mensaje del commit la salida literal de la búsqueda e identifica la revisión sobre la que se obtuvo.

VEREDICTO: CAMBIOS
