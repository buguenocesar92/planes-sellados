Revisé el plan, `Redactor.php`, `spike.php`, los dos tests, el workflow y `verificacion.txt`. La evidencia de verificación está completa y coincide con el plan. Hubo rojo antes del verde en las tareas 1 y 2, la política de workflows dio OK, el chequeo de alcance salió 0 y los escáneres corrieron. Los dos tests están copiados casi sin cambios: `spike_test.php:19` escapa la comilla doble de una clase de caracteres, y el patrón sigue siendo equivalente. El workflow coincide línea a línea con el plan.

`red-team-fuzzer` sacó 3 hallazgos ALTO, pero son falsos positivos: dos son llaves PEM ficticias (`ZZZ`, `QQQ`) que el plan exige en el test, y el tercero es `proc_open` con argumentos en arreglo. Su `exit 1` queda tapado por el `;` del comando que fija el plan, así que no es un ítem. No hay archivos fuera de alcance ni secretos en el código: la credencial solo viaja en la cabecera `apikey`, el host es la constante y la consola solo muestra mensajes fijos.

Lo que falla es el comportamiento del spike contra el plan:

1. **`tools/dte-spike/spike.php:133`: el folio del caso 01 nunca se encuentra.**
   - **Qué está mal:** `buscarFolio($respuesta01['cuerpo'])` recibe el cuerpo crudo (un `string`), y `buscarFolio()` (`:362-378`) solo recorre arreglos, así que siempre devuelve `null`. Por eso `07-emitir-61` y los cuatro `11-estado-*` se omiten en cada corrida, aunque la API devuelva folio. Eso incumple los casos 07 y 11 del plan (Tarea 2, paso 3).
   - **Corrección:** `$folio01 = $this->buscarFolio(json_decode($respuesta01['cuerpo'], true));`.

2. **`tools/dte-spike/spike.php:7-41`: el folio, la nota de crédito, la boleta y las pausas no tienen ninguna prueba que ejecute el código.**
   - **Qué está mal:** el ítem 1 pasó todos los tests porque `spike_test.php` solo inspecciona el texto del script y prueba las salidas tempranas. La lógica de cada caso queda sin ejercitar.
   - **Corrección:** sacar `buscarFolio` (y, si conviene, la armadura de los cuerpos 05 y 07) a funciones que se puedan llamar sin red, y agregar a `tools/dte-spike/tests/spike_test.php` al menos esta aserción: `buscarFolio(json_decode('{"FOLIO":123,"x":{"FOLIO":9}}', true)) === '123'`. Si es más simple, una prueba de `json_decode` + búsqueda en un helper `static` dentro de `Redactor.php` o en un archivo aparte del spike.
   - **Nota:** esto amplía el test literal del plan. Si el arquitecto prefiere no ampliarlo, basta con corregir el ítem 1, y este punto queda como recomendación.

3. **`tools/dte-spike/spike.php:126-127`: el caso 05 no hace lo que pide el plan.**
   - **Qué está mal:** el plan pide «boleta afecta sin receptor (o con el receptor genérico si la API lo exige; registrar cuál funcionó)». La implementación siempre manda el receptor completo y no registra nada.
   - **Corrección:** emitir primero `05-emitir-39` sin la clave `Receptor`, es decir, `documento()` debe aceptar `?array $receptor` y omitir la clave cuando sea `null`. Si el status es 4xx, repetir como `05b-emitir-39-receptor-generico` con `$receptor` y una `Idempotency-Key` nueva. La nota del resumen debe decir cuál de los dos funcionó.

4. **`tools/dte-spike/spike.php:140`: la nota de crédito 61 «anula» el folio 01 con montos en cero.**
   - **Qué está mal:** con `CodRef` 1 (anulación), el documento tiene que reproducir los montos del original. Con neto, IVA y total en 0, lo esperable es un rechazo que no prueba nada.
   - **Corrección:** `$this->documento($emisor, $receptor, 61, 10000, 1900, 11900, ['response' => [...]], null, $referencia)`.

5. **`tools/dte-spike/spike.php:99, 114-151, 154`: las pausas de 400 ms no funcionan como pide el plan.**
   - **Qué está mal:** `$primeraPeticion` vale siempre `true`, así que las ocho llamadas a `pausa()` no hacen nada (código muerto). Además:
     - `10a` sale sin pausa justo después de `09`.
     - El `01` de la fase B sale sin pausa justo después de la última petición de la fase A.

     El plan exige 400 ms entre peticiones, salvo dentro de la ráfaga.
   - **Corrección:** borrar `pausa()` y sus llamadas. Dejar que `caso()` decida con su último argumento: `true` solo para `10b`–`10e` (`$i > 0` en el `for`) y para el `01` de la fase A; `false` en todos los demás casos, incluidos `10a` y el `01` de la fase B (por ejemplo, `$fase !== 'fase-a'`).

6. **`tools/dte-spike/Redactor.php:58`, `:108` y `spike.php:304`: un texto que no está en UTF-8 borra la fixture sin avisar.**
   - **Qué está mal:** el XML de un DTE del SII suele venir en ISO-8859-1. Al decodificarlo y meterlo en el JSON con acentos (por ejemplo, «Dirección»), `json_encode` falla, y el `?: ''` deja `cuerpoJson()` o la fixture entera vacíos. El artefacto se publica sin el dato principal del spike. No es una fuga, pero el resultado se pierde sin ningún aviso.
   - **Corrección:** agregar `JSON_INVALID_UTF8_SUBSTITUTE` a las banderas de los tres `json_encode`. Para no deformar el XML, también en `redactarJson()`: si el texto decodificado no es UTF-8 válido (`! mb_check_encoding($d, 'UTF-8')`), convertirlo con `mb_convert_encoding($d, 'UTF-8', 'ISO-8859-1')` antes de pasarlo a `texto()`.

VEREDICTO: CAMBIOS
