Ya terminé de revisar el diff. Mi veredicto es **APROBADO**, con algunas observaciones que no bloquean.

**Respecto al plan**
- **Tarea 1:** el rojo salió con `exit=1` y el verde con `exit=0`, y los dos ejecutan exactamente el comando del plan. En el diff, el código del arreglo (los 4 archivos de `app/` y los 3 de `tests/`) es el que describe la especificación.
- **CHANGELOG:** la entrada del arreglo está primera en `### Seguridad` (`CHANGELOG.md:119`), seguida de la de #402 completa y sin marcadores de conflicto.
- **Documentación:** `docs/DESPLIEGUE.md`, `docs/seguridad/limites-de-intentos.md` y el spec de la geocerca llevan el texto del r1.
- **Tarea final:** los cuatro bloques salen con `exit=0`. `red-team-fuzzer` da 0 ALTO y 0 MEDIO; `universal-pattern-detector` da 0 ALTO, 0 MEDIO y 2 BAJO, ambos de tamaño de clase y cantidad de parámetros, no de seguridad. El árbol queda limpio antes y después de los escáneres.
- **CI sobre HEAD `4c51864`:** 22 checks, 22 verdes (`exit=0`), con Pest en 8 shards, Pint+PHPStan y las E2E.

**Comportamiento comparado con la especificación**
- **Cupo de zona antes de comparar la clave:** en `TokenTerrenoController.php:154-160` se cobra el cupo de zona antes de `reservarFallo` y antes de `buscarLaCuenta`, solo cuando `esRechazoDeZona()`. Si está agotado, lanza `LimiteDeIntentos::excepcion()`, el mismo 429 de siempre, sin comparar la clave ni escribir en la bitácora. Cumple las decisiones 1 y 2.
- **Reserva de fallos:** en las dos ramas de zona se devuelve siempre (`:179-192`), y se sigue reservando para que una cuenta ya frenada reciba el mismo 429. Cumple la decisión 3.
- **Una sola huella:** `llavesDelIngreso()` calcula la huella del correo una sola vez y de ella salen las dos llaves. Cumple la decisión 4.
- **Huella del APK:** `IngresoEnLaZona::responderA` cobra el cupo de zona solo por mala precisión, por el correo canónico de la cuenta. Cumple la decisión 5.
- **Bitácora:** sigue igual. Cumple la decisión 6.
- **Seguridad:** no veo inyección, IDOR, SSRF ni secretos. El 429 de zona sale sin pasar por el Timebox, pero eso no filtra nada porque la llave depende solo del correo y el resultado es igual para la clave buena, la mala y una cuenta inexistente.
- **Tests:** `CupoDelIngresoSinOraculoTest.php` compara la secuencia completa (estado, cuerpo y `Retry-After`) de las tres variantes:
  - en los dos rechazos de zona;
  - en el cruce en dos fases, con la secuencia exacta `[422,422,422,429,429,422,422,422,422,422,429]`;
  - con el cupo agotado por la dueña;
  - en el caso de un tercero que bloquea a la víctima, comprobando que ella entra igual con buena posición;
  - y una guarda sin geocerca.

  Con el código anterior esas secuencias salían distintas, así que el test detecta la regresión. Los tests (3.1), (3.2), (3.4) y (3.7) ahora exigen igualdad, y (3.8) y (h6) solo cambian por la firma nueva. Los helpers `geoPlaza` y `geoAlNorte` están en `tests/Pest.php`, así que los shards los encuentran.

**Observaciones (no bloquean)**
- **Merge de develop:** `4c51864b` mezcla develop en la rama (incluye #437, que solo toca `composer.lock`). Por eso `rev-list --count 46a15124..HEAD` ya no da 2 en la punta, aunque sí daba 2 cuando el constructor corrió la verificación. Lo hizo el arquitecto después del constructor y no cambia el código del arreglo; contra develop, la PR solo muestra los 11 archivos.
- **CI roja anterior:** la primera corrida, sobre `d673376`, falló en «Pint + PHPStan» y la causa no está en la evidencia. La corrida verde sobre HEAD, con el mismo código del arreglo, la reemplaza.
- **Zona sensible:** como toca autenticación y límites de intentos, esta aprobación es provisional. Falta la confirmación de otra casa antes del merge, como dice el plan.

VEREDICTO: APROBADO
