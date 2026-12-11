1. `generador/Propagacion/Propagador.php:470` — La línea de PR imprimible no escapa argumentos para shell: solo entrecomilla valores con espacios, dejando activos `$()`, comillas, punto y coma y backticks provenientes de `--worktrees` o del remoto. Debe aplicar escape POSIX seguro a cada argumento dinámico y añadir un test con metacaracteres que demuestre que se reciben literalmente.

2. `generador/Propagacion/Propagador.php:353` — `git commit --only` recibe rutas crudas. `--` termina las opciones, pero no desactiva la magia de pathspec (`*`, `?`, `[]`, `:(...)`), por lo que podría omitir o incluir archivos incorrectos. Debe usar pathspecs literales consistentemente en `diff`, `add`, `ls-files` y `commit`, con un test integral usando nombres que contengan esos caracteres.

3. `generador/Propagacion/Propagador.php:47` — `--fecha` se concatena sin validar el contrato `AAAAMMDD`; valores como `foo` crean ramas fuera del formato exigido. Debe validar ocho dígitos y una fecha real antes de calcular el plan o modificar el repositorio, devolviendo exit 1. Falta el test de rechazo sin rama ni worktree.

4. `tools/aplicar-frontend-terreno.php:200` — La mera aparición de `resources/js/pwa.js` en un comentario o en otra sección impide insertar la entrada de Vite. Debe comprobar que la ruta esté realmente dentro de `laravel({ input: [...] })`. El test debe incluir un `vite.config.js` que solo la mencione en un comentario y comprobar inserción e idempotencia.

5. `tests/Feature/EntradasDeViteTest.php:28` — El candado ignora literales con comillas dobles y considera válida una ruta comentada porque usa `toContain()` sobre todo `vite.config.js`. Debe detectar ambas formas de literal en `Vite::asset()` y `@vite()`, extraer las entradas efectivas del arreglo `input` ignorando comentarios y agregar casos que fallen con esos falsos negativos/positivos.

6. `tests/Generador/Propagacion/PropagadorTest.php:225` — El caso de archivo borrado solo prueba que fue clasificado como conflicto/rechazo; no demuestra “nunca aplicado a ciegas” ni que el commit conserve el resultado esperado. Si resulta rechazado, debe afirmar que el contenido original queda intacto; si resulta conflicto, debe afirmar marcadores y ambas versiones, además de verificar el contenido de la rama comprometida.

7. [REPETIDO] `.superpowers/minimax/scaffold-propagar/verificacion.txt:4487` — La tarea 9 sigue incompleta: la salida registra Pest y PHPStan, pero ninguna ejecución verde de Pint ni una comprobación de que `~/ai-worktrees/_pruebas-propagar` quedó vacío; además se usó un temporal persistente en `verificacion.txt:266`. Debe limpiar ese temporal y registrar salida exit 0 de `./vendor/bin/pint --test` sobre los PHP tocados y de la comprobación final de directorio vacío.

VEREDICTO: CAMBIOS
1. `generador/Propagacion/Propagador.php:470` — La línea de PR imprimible no escapa argumentos para shell: solo entrecomilla valores con espacios, dejando activos `$()`, comillas, punto y coma y backticks provenientes de `--worktrees` o del remoto. Debe aplicar escape POSIX seguro a cada argumento dinámico y añadir un test con metacaracteres que demuestre que se reciben literalmente.

2. `generador/Propagacion/Propagador.php:353` — `git commit --only` recibe rutas crudas. `--` termina las opciones, pero no desactiva la magia de pathspec (`*`, `?`, `[]`, `:(...)`), por lo que podría omitir o incluir archivos incorrectos. Debe usar pathspecs literales consistentemente en `diff`, `add`, `ls-files` y `commit`, con un test integral usando nombres que contengan esos caracteres.

3. `generador/Propagacion/Propagador.php:47` — `--fecha` se concatena sin validar el contrato `AAAAMMDD`; valores como `foo` crean ramas fuera del formato exigido. Debe validar ocho dígitos y una fecha real antes de calcular el plan o modificar el repositorio, devolviendo exit 1. Falta el test de rechazo sin rama ni worktree.

4. `tools/aplicar-frontend-terreno.php:200` — La mera aparición de `resources/js/pwa.js` en un comentario o en otra sección impide insertar la entrada de Vite. Debe comprobar que la ruta esté realmente dentro de `laravel({ input: [...] })`. El test debe incluir un `vite.config.js` que solo la mencione en un comentario y comprobar inserción e idempotencia.

5. `tests/Feature/EntradasDeViteTest.php:28` — El candado ignora literales con comillas dobles y considera válida una ruta comentada porque usa `toContain()` sobre todo `vite.config.js`. Debe detectar ambas formas de literal en `Vite::asset()` y `@vite()`, extraer las entradas efectivas del arreglo `input` ignorando comentarios y agregar casos que fallen con esos falsos negativos/positivos.

6. `tests/Generador/Propagacion/PropagadorTest.php:225` — El caso de archivo borrado solo prueba que fue clasificado como conflicto/rechazo; no demuestra “nunca aplicado a ciegas” ni que el commit conserve el resultado esperado. Si resulta rechazado, debe afirmar que el contenido original queda intacto; si resulta conflicto, debe afirmar marcadores y ambas versiones, además de verificar el contenido de la rama comprometida.

7. [REPETIDO] `.superpowers/minimax/scaffold-propagar/verificacion.txt:4487` — La tarea 9 sigue incompleta: la salida registra Pest y PHPStan, pero ninguna ejecución verde de Pint ni una comprobación de que `~/ai-worktrees/_pruebas-propagar` quedó vacío; además se usó un temporal persistente en `verificacion.txt:266`. Debe limpiar ese temporal y registrar salida exit 0 de `./vendor/bin/pint --test` sobre los PHP tocados y de la comprobación final de directorio vacío.

VEREDICTO: CAMBIOS
