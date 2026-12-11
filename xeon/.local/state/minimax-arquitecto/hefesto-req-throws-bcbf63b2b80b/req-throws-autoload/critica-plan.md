Revisé el plan contra el código. Hay un problema de fondo: **todo lo que pide ya está hecho en HEAD**, en los commits `5c2fc1e1` y `42fa9349`. Un constructor que lo siga al pie de la letra va a fallar o a improvisar.

1. **El plan está desfasado respecto de HEAD.**
   - `tests/Generador/Modulos/Requerimientos/Arranque.php:31-36` ya tiene el `ClassLoader` propio con `register(true)`, y ya no está el `require`. El diagnóstico describe en `Arranque.php:26-35` el código anterior.
   - `AutoloadDelModuloTest.php` ya existe y es igual al del plan, pero la Tarea 1 lo presenta como «Archivo nuevo».
   - `ModelosYTenantTest.php:83-87` y `ProbanzaTest.php:54-58` ya usan `toThrow(...)`. Las líneas `83-86` y `54-57` que cita el plan ya no corresponden.
   - Consecuencias:
     - El rojo «antes de tocar Arranque» no se puede reproducir.
     - Los dos `git commit --only -- …` salen con 1 por «nothing to commit».

   **Corrección:** convertir el plan en «verificar y registrar evidencia de los commits ya hechos».
   - Rojo de la Tarea 1: `git checkout c4830398 -- tests/Generador/Modulos/Requerimientos/Arranque.php`, correr `verificar.sh … 1 --rojo '<mismo comando>'` y restaurar con `git checkout HEAD -- tests/Generador/Modulos/Requerimientos/Arranque.php`.
   - Cambiar los pasos de commit por: «si `git diff --quiet HEAD` da 0, no se commitea».
   - Actualizar las referencias archivo:línea.

2. **La referencia del arreglo no existe en este árbol.** El plan cita el commit `374228d3` y `tests/Generador/Modulos/Comun/Arranque.php`, pero en esta rama solo existen `Soporte/Arranque.php` y `Requerimientos/Arranque.php`.
   **Corrección:** quitar esa referencia o aclarar que está en otra rama. La especificación ya se sostiene sola con los tres puntos de la Tarea 1.

3. **El cargador propio pisa el registro de Composer.** `new ClassLoader(base_path('vendor'))` seguido de `register(true)` reemplaza la entrada de Composer en `ClassLoader::$registeredLoaders`, porque usa la misma clave: el directorio `vendor` (`vendor/composer/ClassLoader.php:391-396`).
   - Desde ahí, `ClassLoader::getRegisteredLoaders()['…/vendor']` devuelve un cargador que solo conoce el PSR-4 del módulo. Rompería cualquier herramienta que busque el cargador principal por esa vía.
   - **Corrección:** usar `$loader = new ClassLoader();` sin `vendorDir`. Así no se toca el registro estático.
   - Agregar al test esta aserción: `expect(collect(\Composer\Autoload\ClassLoader::getRegisteredLoaders())->contains(fn ($l) => $l->findFile(\Illuminate\Foundation\Application::class) !== false))->toBeTrue();`

4. **El grep de la Tarea 2 pasaría con un cambio equivocado.** `! grep -rn -e "->throws("` también da 0 si alguien borra los dos casos o pone un `toThrow` con otra clase.
   - El comportamiento de `toThrow` está bien elegido: si la clase no existe, `vendor/pestphp/pest/src/Mixins/Expectation.php:965-969` relanza el `Error` y el test falla.
   - **Corrección:** agregar dos verificaciones positivas:
     - `test "$(grep -c 'toThrow(TenantNoResuelto::class)' tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php)" = 1`
     - `test "$(grep -c 'toThrow(YaSellado::class)' tests/Generador/Modulos/Requerimientos/ProbanzaTest.php)" = 1`

5. **El comando remoto puede dejar la compuerta en rojo.** La «Verificación final» incluye, en la misma lista que corre el constructor, el comando con `gh pr checks P …` y el marcador `P` sin reemplazar. Si el constructor lo ejecuta literal, deja un bloque rojo que la compuerta arrastra para siempre (exige el último verde).
   **Corrección:** moverlo a una sección aparte «## Solo arquitecto (no ejecutar en construcción)» con la frase «el constructor NO corre este comando».

6. **Falta acotar el alcance para `Soporte`.** `tests/Generador/Modulos/Soporte/Arranque.php:32-35` repite el patrón `require vendor/autoload.php` + `addPsr4`, y «Fuera de alcance» no lo menciona. Un constructor sin criterio podría tocarlo.
   **Corrección:** agregar a «Fuera de alcance»: «`tests/Generador/Modulos/Soporte/Arranque.php` (registra el autoload al cargar el archivo, antes de cualquier `class_exists` de Pest; no se toca)».

CRITICA: OBJECIONES
