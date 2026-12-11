# Bloqueo Tarea 3 (B3)

El test de aceptación sellado usa `->toThrow(Throwable::class)` (líneas de los tests 2 y 3). En el Pest instalado
(`vendor/pestphp/pest/src/Mixins/Expectation.php:965`) `toThrow` con string comprueba `class_exists($exception)`; `Throwable` es
una interfaz, `class_exists` da false y entonces compara el string "Throwable" como SUBCADENA del mensaje de la excepción
("Expected: Invalid counter. To contain: Throwable"). Ninguna excepción legítima (`CounterException`, mensaje "Invalid counter.")
puede pasarlo salvo metiendo la palabra "Throwable" en el mensaje, lo cual sería burlar el test.

Estado: implementación completa y sin commitear en el worktree; 3 de 5 tests pasan, los 2 que fallan lo hacen solo por esto.
Corrección propuesta al plan (r1): cambiar ambos `toThrow(Throwable::class)` por `toThrow(\Webauthn\Exception\CounterException::class)`.
verificacion.txt tiene el bloque de la tarea 3 con exit=1 (verde fallido).
