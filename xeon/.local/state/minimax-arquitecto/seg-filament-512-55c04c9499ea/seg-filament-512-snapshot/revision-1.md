1. `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:29`: el caso «components no lista» envía un `string`, por lo que sólo prueba `is_array()` y no `array_is_list()`. Además, no se prueban `memo.id` no-string ni `memo.id`/`memo.name` vacíos, aunque el plan exige strings no vacíos. Corregir el dataset usando un array asociativo para «components no lista» y agregando esas variantes; todas deben responder 404.

2. `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:78`: la prueba de rutas ajenas permite una respuesta 404, justamente el resultado que debe descartar. También pasaría si el middleware abortara 404 sin incrementar el limitador. Fijar el estado propio esperado de ambos POST —actualmente redirección 302 por validación— o, como mínimo, afirmar explícitamente que no es 404, conservando la comprobación de cero intentos.

VEREDICTO: CAMBIOS
1. `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:29`: el caso «components no lista» envía un `string`, por lo que sólo prueba `is_array()` y no `array_is_list()`. Además, no se prueban `memo.id` no-string ni `memo.id`/`memo.name` vacíos, aunque el plan exige strings no vacíos. Corregir el dataset usando un array asociativo para «components no lista» y agregando esas variantes; todas deben responder 404.

2. `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:78`: la prueba de rutas ajenas permite una respuesta 404, justamente el resultado que debe descartar. También pasaría si el middleware abortara 404 sin incrementar el limitador. Fijar el estado propio esperado de ambos POST —actualmente redirección 302 por validación— o, como mínimo, afirmar explícitamente que no es 404, conservando la comprobación de cero intentos.

VEREDICTO: CAMBIOS
