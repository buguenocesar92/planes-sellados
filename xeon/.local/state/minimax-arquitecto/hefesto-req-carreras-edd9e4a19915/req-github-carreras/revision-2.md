No encontré nada que exija cambios. La ronda 2 cumple los tres comportamientos del plan, y cada test nuevo falla sin el arreglo.

**Contra el plan**
- **A (el job tolera la carrera):** cumple.
  - `SincronizarTraza::handle` captura solo `TransicionRechazada` y llama a `manejarRechazo`. Ese método relanza la misma excepción o escribe `Log::info('requerimientos.github.carrera_tolerada', ['traza' => …])`.
  - `rechazoPorCarrera` lee el estado sin filtro de tenant y lo compara con `EnConstruccion`.
  - `GitHubNoDisponible` sigue llegando a la cola, y lo prueba A4.
- **B (candado de la rama):** cumple.
  - El nombre del candado y su duración de 120 s son los del plan.
  - El candado se toma con `->block(esperaCandado(), closure)`. Si no se obtiene a tiempo, `LockTimeoutException` se convierte en `GitHubNoDisponible('candado de rama', 423)`.
  - La anonimización sigue antes del candado. La comprobación de `RamaOcupada`, el `firstOrCreate` y todo lo que escribe en GitHub quedaron dentro.
  - `esperaCandado` solo acepta enteros de 0 a 30, porque `is_int` descarta `'5'`, `2.5` y `null`.
- **C (lote dentro de la transacción):** cumple.
  - `aplicarLote` relee la traza con `lockForUpdate()` sin filtros, dentro de `DB::transaction`, y decide con el valor de la base.
  - El `finally` refresca `$t`. `refresh()` no aplica filtros, así que el comando muestra el lote real.

**Los tests**
- **A1:** con el código anterior caía en `TransicionRechazada invalid_from`, así que sí reproduce la carrera.
- **A2:** crea el requerimiento en `muni-b` mientras el resolutor devuelve `muni-a`. Con eso queda probado que la lectura ignora el filtro de tenant.
- **A3:** comprueba que se relanza la misma instancia.
- **B2:** hice el recorrido a mano con `ClienteGitHub::segmentos`, que conserva la `/`. El fallo ocurre en el POST `/git/refs` y no antes.
- **C2:** con el código anterior creaba un evento `lote_fijado`.
- **C3:** con el código anterior el error salía del `update`; ahora sale del `select … for update`. Prueba de verdad el bloqueo de fila.

**`verificacion.txt` frente al diff**
- Los bloques están completos: 17 inicios y 17 fines.
- Hay un rojo con `--rojo` previo al arreglo. Lo que falló coincide con lo que el plan esperaba.
- El último verde de cada comando sale con 0:
  - los tres archivos de test;
  - el módulo completo;
  - PHPStan, que reporta `[OK] No errors`;
  - `pint --test`;
  - los dos escáneres, sin hallazgos ALTO ni MEDIO;
  - la comprobación de alcance.
- El punto de la revisión 1 (un comando filtrado que quedó en rojo sin `--rojo`) quedó resuelto con su verde en la línea 1814.
- Hay 6 archivos cambiados, todos dentro de las rutas permitidas.
- El commit lleva el mensaje del plan y no tiene atribución a IA.

**Seguridad:** no veo inyección, IDOR ni SSRF. El nombre del candado es un `sha1`, no aparecen secretos nuevos, y la lectura sin filtro de tenant solo devuelve el estado como booleano.

**Tres observaciones que no bloquean:**
1. El plan esperaba `rojo=1 exit=1` y el registro muestra `exit=2`. Creo que es imprecisión del plan, no un rojo inválido: PHPUnit 10 o posterior sale con 2 cuando un test lanza error (aquí, métodos que no existían).
2. `espera_candado` no quedó en `config/requerimientos.php`. MiniMax la agregó y la quitó porque rompía `GitHubClienteTest.php:116`, y el plan prohíbe tocar otros tests. Hoy siempre vale 10 s y no se puede ajustar por entorno. Si se quiere ajustable, conviene un plan aparte que actualice también ese test.
3. A4 simula todo GitHub con 500 con `Http::fake` genérico, en vez de usar `EscenarioGitHub::github`. Igual prueba que el job deja pasar `GitHubNoDisponible`.

Riesgo residual (ya declarado en el plan): los tests corren con `CACHE_STORE=array`, así que prueban la exclusión dentro de un mismo proceso. Que funcione entre workers depende de que la caché de producción sea redis.

VEREDICTO: APROBADO
