Revisé el plan contra el código real. Casi todo cuadra: los rangos de línea, los `use` que se quitan, los once cuerpos de la tabla, `Application.php:808-815`, `desplegar.yml:811` y `QrLegadoController.php:30`. `routes/api/inventario-*.php` no declaran limitadores y `UserFactory::definition()` no crea relaciones, así que `make()` no toca la base. Quedan estas objeciones:

1. **El arranque HTTP del subproceso puede caerse por una causa ajena al bug (Tarea 2, paso 2).** El script llama a `$app->make(Illuminate\Contracts\Http\Kernel::class)->bootstrap()` sin haber registrado antes una petición. En el flujo real, `Kernel::handle()` → `sendRequestThroughRouter()` registra la petición antes de `bootstrap()`, y en consola lo hace el bootstrapper `SetRequestForConsole`. Sin ella, cualquier proveedor que resuelva `request()` o `url` durante el `boot()` falla con «Target class [request] does not exist» o con un `TypeError` en el constructor de `UrlGenerator`. Ese fallo no tiene nada que ver con los limitadores. El plan solo dice «si falla por otra causa, detenerse y reportar», así que el constructor quedaría bloqueado sin salida. Además, si el rojo de consola se arregla y el HTTP falla, el verde nunca llega.
   **Corrección:** en el `$script`, solo cuando `__KERNEL__` sea el HTTP, antes de `->bootstrap()`:
   ```
   $app->instance('request', Illuminate\Http\Request::create('/', 'GET'));
   Illuminate\Support\Facades\Facade::clearResolvedInstance('request');
   ```
   La forma más simple es un segundo marcador, `__PRE__`: el test lo reemplaza por esas dos líneas en el proceso HTTP y por una cadena vacía en el de consola. El plan debe decir que esto reproduce lo que hace `Kernel::handle()` y que no es un atajo.

2. **El plan se contradice sobre cómo se afirma `broadcasting-auth`.** La nota bajo la tabla (línea 174) dice «el test compara contra esa misma expresión» (`(int) config(..., 30)`). La Tarea 1 (líneas 196-197) dice que las filas configurables se afirman «contra su centinela escrito a mano (`toBe(1202)`), no contra `Config::integer($clave)`». Un constructor que sigue el texto al pie de la letra no sabe cuál de las dos aplicar.
   **Corrección:** borrar la frase «el test compara contra esa misma expresión» de la nota. Dejar explícito que las dos filas de `broadcasting-auth` afirman `maxAttempts` con `toBe(1205)`.

3. **El criterio del rojo no deja claro cuántos `it` hay ni cuáles deben fallar (Tarea 2).** El plan dice que «el rojo válido es SOLAMENTE el de la afirmación 3». Pero en rojo también fallan los dos tests estructurales: el `ReflectionMethod` sobre `registrarLimitadores` lanza `ReflectionException`, y `routes/` todavía contiene `RateLimiter::for`. Con el texto actual, un constructor podría interpretar que esos rojos «no son válidos» y detenerse.
   **Corrección:** fijar tres `it`: (a) subproceso con rutas cacheadas, (b) `routes/` sin limitadores ni frases movidas, (c) `registrarLimitadores` privado y llamado en `boot()`. Decir que en rojo los tres fallan y que en (a) se exige el motivo descrito (`faltan` = los 10 nombres, con `successful()` y `cacheadas` verdaderos). En (b) y (c) cualquier fallo de aserción o `ReflectionException` es un rojo válido.

4. **El paso 1 del subproceso se contradice sobre `-d display_errors=stderr`.** El comando literal del paso 1 (línea 221) no lleva la opción. Un paréntesis del paso 2 (línea 225) dice que sí la lleva.
   **Corrección:** escribir el comando del paso 1 completo y con la opción: `[PHP_BINARY, '-d', 'display_errors=stderr', 'artisan', 'route:cache']`.

CRITICA: OBJECIONES
