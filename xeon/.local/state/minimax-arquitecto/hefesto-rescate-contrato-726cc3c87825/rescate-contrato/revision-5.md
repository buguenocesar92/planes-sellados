## Revisión ronda 5 — `rescate-contrato` (incremental sobre `c5b2ca3`)

El único ítem de la ronda 4 quedó corregido en `c667a63`, y no encontré nada nuevo que bloquee.

**Ítem 1 de la ronda 4: corregido**

- **`actor`** (`packages/hefesto-rescate/src/Comandos/ReglasDeDatos.php:183`): ahora lleva `filled`, así que `""`, `" "`, `"\n"` y 65 tabuladores dan 422 en vez de saltarse `string` y `regex`.
- **`recurso_id`** (`ReglasDeDatos.php:138`): mismo arreglo.
- **`motivo`** (`ReglasDeDatos.php:51-58`): la longitud se comprueba con `mb_strlen > 500` antes del `Validator` y lanza `ErrorDeComando(422, 'datos_invalidos', null, ['datos.motivo'])`. `""` sigue admitido, como en el schema.
- **Tests** (`packages/hefesto-rescate/tests/Feature/ComandosTest.php:261-285`): cubren los cuatro valores de `actor`, `recurso_id` en blanco y el `motivo` de 501 espacios. Cada uno comprueba el 422, `error.campos.0` y que `RescateComando::query()->count()` quede en 0.

**Lo que MiniMax agregó sin que se pidiera**

Puso `filled` también en `paginas_elegidas` y `publicar_parcial` (`ReglasDeDatos.php:97` y `:99`), con sus dos casos de test. Es la misma clase de defecto en el mismo archivo, así que lo doy por dentro del alcance. `publicar_parcial: false` sigue pasando, porque `filled` no trata `false` como vacío.

**`verificacion.txt` contra el diff**

- **Rojo de la tarea 6:** 8 fallos, exactamente los 8 tests nuevos, con 328 pasando. Seis reciben 202 y los dos de `crear_vista_previa_gratis` reciben 409, lo esperable antes del arreglo.
- **Verde de la tarea 6:** 336 passed (328 + 8) y PHPStan `[OK] No errors`.
- **Batería final, repetida tras `c667a63`:** Pint `passed`, PHPStan `[OK] No errors`, Pest 336 passed, Node 136 pass y 0 fail, gitleaks `no leaks found` (9 commits), `red-team-fuzzer` con 0 ALTO y 0 MEDIO, `universal-pattern-detector` con 0 ALTO, 0 MEDIO y 11 BAJO que el plan ya descartó.

**Alcance y seguridad**

El commit toca solo `ReglasDeDatos.php` y `ComandosTest.php`. No hay secretos, y los errores siguen devolviendo nombres de campo, nunca valores.

**Observaciones que no bloquean (para el plan B)**

- **`motivo` con `null` o `[]`** en `revertir_corte` y `cancelar_rescate` (`ReglasDeDatos.php:160`): pasa la validación por el mismo mecanismo, y el schema lo rechaza porque exige string. No tiene efecto hoy: el despachador no lee ni guarda `motivo` en esos comandos (`Despachador.php:154-155`). Si el plan B lo persiste, hay que rechazar ahí lo que no sea string.
- Siguen en pie las dos de la ronda 4: el posible 409 falso de `intervencion_rechazada` en MariaDB, y exigir un almacén de nonces compartido entre workers.

VEREDICTO: APROBADO
