1. `.github/workflows/ci.yml:1004-1006`: si `sudo -n` falla, sale sin releer ni imprimir el valor final. Corrección: releer `RUTA_PROTECTED_REGULAR`, mostrar `fs.protected_regular=$valor` y después emitir `::error` y `exit 1`.

2. `tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php:483-488`: no prueba que `sudo` devuelva 0 pero deje el valor en 0; podría eliminarse la segunda lectura y los tests seguirían pasando. Corrección: agregar un `sudo` falso que termine 0 sin escribir el archivo y comprobar salida 1 con `::error`.

3. `.superpowers/minimax/seg-ci-github/reporte.md:29`: documenta el commit `579b6bf7`, pero `log.txt` registra `8494ed306137af97311f1aeda15baadefb3edf31`. Corrección: sustituir el hash por el commit registrado.

VEREDICTO: CAMBIOS
1. `.github/workflows/ci.yml:1004-1006`: si `sudo -n` falla, sale sin releer ni imprimir el valor final. Corrección: releer `RUTA_PROTECTED_REGULAR`, mostrar `fs.protected_regular=$valor` y después emitir `::error` y `exit 1`.

2. `tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php:483-488`: no prueba que `sudo` devuelva 0 pero deje el valor en 0; podría eliminarse la segunda lectura y los tests seguirían pasando. Corrección: agregar un `sudo` falso que termine 0 sin escribir el archivo y comprobar salida 1 con `::error`.

3. `.superpowers/minimax/seg-ci-github/reporte.md:29`: documenta el commit `579b6bf7`, pero `log.txt` registra `8494ed306137af97311f1aeda15baadefb3edf31`. Corrección: sustituir el hash por el commit registrado.

VEREDICTO: CAMBIOS
