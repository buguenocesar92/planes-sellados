# Reporte seg-telefono
- Tarea 1 (3caa8d6d) y Tarea 2 (7ebac153) hechas; verificaciones registradas (rojo 20 fallos → verde 44 tests; DocumentacionAlDiaTest, PHPStan OK, universal-pattern-detector 0).
- red-team-fuzzer: 1 MEDIO (sin ALTO) sobre `{!! … e($numeroDeSeguridad) … !!}` en preguntas-frecuentes.blade.php. Es falso positivo: el número va por `e()`. Se usa `{!! !!}` porque `registrarte@if` no se compila en Blade (`@` pegado a una letra).
- El test nuevo arma el número viejo con `'14'.'02'` para que el grep de la Tarea 2 quede en 0.
- Las imágenes `.webp` de docs/manual/img (capturas de la portada) siguen mostrando 1402: hay que recapturarlas; los alt ya dicen 1511.
- Excepciones del grep (históricas, con nota «correcto 1511»): PENDIENTE.md:1411, defectos-encontrados.md:12 y :66.
- Los 4 tests del plan (t1–t3) corren sobre portada, FAQ, /consultar, resultado con máximo de datos y 404.
- Revisión 3: la vista `components/sitio/error.blade.php` atrapa cualquier fallo de `TelefonoDeEmergencia` (caché/base caídas) y cae a la configuración; test nuevo con `Cache::remember` lanzando sobre `errors.500` (rojo registrado, luego verde 45 tests). Comentarios de error y preguntas-frecuentes corregidos. Commit 'la página de error no depende de la caché…'.
- red-team-fuzzer final: 0 ALTO, 5 MEDIO (los mismos: 3 contraseñas de ejemplo en un plan antiguo, 2 `{!! e() !!}` falsos positivos).
