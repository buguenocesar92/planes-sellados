Revisé el incremento de la ronda 2 contra los seis ítems de la revisión 1. Cinco quedaron corregidos y uno sigue sin corregir.

**Ítems corregidos:**
- **Ítem 1 (folio del caso 01):** `spike.php:140` decodifica el cuerpo antes de buscar el folio, así que los casos 07 y 11 ya pueden ejecutarse.
- **Ítem 2 (pruebas del folio):** `buscarFolio` ahora es un método estático público. El nuevo `tools/dte-spike/tests/folio_test.php` incluye la aserción que pedí. `spike.php:420-423` solo ejecuta el spike cuando se llama directamente, así que el test puede incluirlo sin disparar peticiones. `verificacion.txt` muestra el rojo (salida 4, porque el `require` ejecutaba el spike) y después el verde.
- **Ítem 3 (boleta 05):** `documento()` acepta `?array $receptor` y omite `Receptor` cuando vale `null`. Si el 05 devuelve 4xx, se repite como `05b` con el receptor genérico `66666666-6` y una `Idempotency-Key` nueva. El resumen anota cuál de los dos funcionó.
- **Ítem 4 (nota de crédito 61):** `spike.php:146` ya usa 10000, 1900 y 11900.
- **Ítem 6 (XML que no viene en UTF-8):** los `json_encode` llevan `JSON_INVALID_UTF8_SUBSTITUTE`, y `redactarJson()` convierte desde ISO-8859-1 en los dos caminos de XML. Como `texto()` no usa la bandera `/u`, no hay riesgo de que devuelva `null`.

**Verificación:** `verificacion.txt` está completa y coincide con los comandos del plan. El chequeo de alcance salió 0 y no hay archivos fuera de alcance ni secretos nuevos en el código. Los 3 hallazgos ALTO de `red-team-fuzzer` siguen siendo los mismos falsos positivos de la ronda anterior.

**Lo que falta corregir:**

1. [REPETIDO] **`tools/dte-spike/spike.php:296-298`: siguen sin pausa dos peticiones que deberían llevarla.**
   - **Qué está mal:** se borró el código muerto de `pausa()`, y los argumentos de las llamadas ya son los que pedí: `$fase === 'fase-a'` para el `01` (`:110`) e `$i > 0` en la ráfaga (`:157`). Pero `caso()` agregó dos excepciones que los anulan:
     - `$esRafaga = str_starts_with($caso, '10')` omite la pausa también en `10a`. Así, `10a` sale pegado a `09` y quedan seis peticiones seguidas.
     - `$esPrimeraPeticionFaseB` omite la pausa en el `01` de la fase B. Así, ese `01` sale pegado a la última petición de la fase A.

     El plan (Tarea 2, paso 3) pide 400 ms entre peticiones, salvo dentro de la ráfaga `10a`…`10e`. Son justo los dos huecos que marcó el ítem 5 de la revisión 1.
   - **Corrección exacta:** borrar las líneas 296 y 297 y dejar la condición como `if (! $primeraPeticion) { usleep(400000); }`. Así decide solo el último argumento, que ya llega bien desde cada llamada.

VEREDICTO: CAMBIOS
