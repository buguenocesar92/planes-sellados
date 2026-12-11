Ya tengo lo necesario: el plan, el trait, los dos tests, `Arranque`, la configuración de PHPStan y el bootstrap de la suite. Estas son mis objeciones.

1. **La Tarea 1 ya está hecha y el plan dice «Archivo nuevo».** `tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php` ya existe con los dos casos del plan: el helper `hijoDeCotizacion` está en :20-30, el caso «no cambia por update» con los cinco modelos en :32-47 y el de lectura cruzada en :49-59. El HEAD `bb7d5a64` («test(cotizaciones): fija que el tenant de una fila existente no se cambia por update…») parece ser ese commit. Un implementador que lea el plan al pie de la letra va a reescribir el archivo, o intentará un commit vacío que falla.
   **Corrección:** cambiar la Tarea 1 a «el archivo ya existe en `bb7d5a64`: no lo reescribas; solo registra las marcas `--rojo` y el verde de lectura cruzada, y escribe `bloqueo.md`». Si no, quitar el paso de commit y decir explícitamente «si el archivo existe y su contenido cumple, no lo toques».

2. **El rojo no prueba nada concreto (`exit ≠ 0`).** `tests/bootstrap.php:12-27` hace `exit(1)` si hay config cacheada o si `DB_DATABASE` no termina en `_test`. Un error de sintaxis, un fallo de `migrate:fresh` (`Arranque.php:101-103`) o un `Cannot redeclare hijoDeCotizacion()` también dan salida distinta de 0. La marca roja saldría «buena» sin que el test haya llegado a ejecutar el `forceFill`.
   **Corrección:** exigir la causa en la salida. Por ejemplo: `… pest … --filter="no cambia por update" 2>&1 | tee /tmp/rojo.txt; grep -q "Failed asserting that exception of type" /tmp/rojo.txt && grep -qE "5 failed" /tmp/rojo.txt && exit 1`, o una forma equivalente que obligue a que fallen los 5 casos por la excepción esperada y no por otra cosa.

3. **El PHPStan de la Tarea 2 sobre un archivo de `tests/` no tiene precedente y casi seguro falla por ruido.** `phpstan.neon:29-40` deja `tests/` fuera de la cobertura a propósito; solo entra `tests/Generador/Modulos/Comun/Fixtures`. A nivel 8 con larastan es probable que salgan:
   - `match` sobre `string` sin `default` (:22 y :33);
   - `$fila->id` sobre un `Model` genérico (:46);
   - `it()`, `expect()` y `test()` sin el plugin de Pest.

   El implementador «arreglaría» el test sin criterio, y el plan no le dice qué hacer.
   **Corrección:** quitar ese paso. Por coherencia, `EsquemaYTenantTest.php`, que usa el mismo patrón, tampoco se analiza. Si se quiere mantener, pedir `vendor/bin/pint --test` sobre el archivo, que sí es verificable.

4. **El objetivo «el tenant no se puede cambiar» queda probado solo por el camino de eventos de Eloquent.** `PerteneceATenant.php:25` usa un hook de modelo. Si la corrección de dev-da agrega `updating`, un update masivo como `Cotizacion::query()->whereKey($id)->update(['tenant_id' => 'B'])` no dispara eventos. Además, el `TenantScope` deja pasar las filas del tenant A, así que ese update mueve la fila igual. El test se llama «no cambia por update» y deja abierta esa ruta del IDOR.
   **Corrección:** elegir una de dos.
   - (a) Agregar un caso 3, «un update masivo no cambia el tenant», y avisar a dev-da que su corrección debe cubrirlo; la Tarea 2 queda en rojo hasta entonces.
   - (b) Declararlo en `## Fuera de alcance` con una línea que nombre el riesgo y abrir un pendiente para dev-da.

   No dejarlo implícito.

5. **Faltan variantes triviales del contrato.** El caso 1 solo prueba `'B'` con A resuelto. No prueba `tenant_id => null` ni `''`, que son las formas típicas de «sacar» una fila de todo scope. Si la corrección compara solo contra cadenas no vacías, pasa estos tests y deja ese hueco.
   **Corrección:** agregar al dataset del caso 1 un segundo eje con los valores destino `'B'`, `null` y `''`, con la misma comprobación en la base de que la fila sigue en `'A'`.

6. **La precondición de la Tarea 2 no se puede verificar.** El plan dice «el arquitecto ya trajo `origin/feature/nucleo-comun-r2` corregido», pero no da ningún comando que lo compruebe. El implementador podría correr el verde sobre el núcleo sin corregir, ver el rojo y «ajustar el tipo de excepción» según el paso :47, con lo que el test quedaría aflojado.
   **Corrección:** agregar como primer paso de la Tarea 2: `git merge-base --is-ancestor <sha del fix de dev-da> HEAD || { escribir bloqueo.md; PARAR; }`. Además, `grep -q "updating\|saving" presets/modulos/comun/src/Tenancy/PerteneceATenant.php`. La regla de :47 debe exigir además que la excepción nueva salga del propio trait, citando la línea, y no de otro lugar.

7. **La «Verificación final» con los escáneres no aporta evidencia.** El diff contiene solo tests. Según la memoria del flujo, `universal-pattern-detector` excluye `tests/` y analiza 0 archivos, así que su salida 0 no significa que el diff esté limpio.
   **Corrección:** anotar en el plan que esas dos marcas son de forma («diff solo de tests; los escáneres no lo cubren») para que nadie las lea como revisión de seguridad. O reemplazarlas por la corrida conjunta de `EsquemaYTenantTest.php` y `TenantInmutableTest.php`, que ya está en la Tarea 2.

8. **El ancla del diagnóstico está mal citada.** El plan dice que los hijos se construyen «como en `EsquemaYTenantTest.php:140-145`». En esas líneas el `match` va en :140-144 y :145 ya guarda con `cotizacion_id => $deB->id`. No es un error grave, pero si se mantiene la orden «Archivo nuevo», el implementador copiaría un literal atado a `$deB`.
   **Corrección:** citar `:140-144` y apuntar al helper `hijoDeCotizacion` que ya existe (`TenantInmutableTest.php:20-30`).

CRITICA: OBJECIONES
