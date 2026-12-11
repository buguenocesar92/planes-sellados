Corrección aplicada tal como se pidió; la ronda 2 muestra PHPStan "[OK] No errors" y Pest 86 passed, 1 skipped. El diff incremental toca solo `AccionesController.php`, dentro del alcance. No hay @phpstan-ignore, assert, @var ni baseline. Lo que no se pudo comprobar: la salida de `verificacion.txt` la produjo MiniMax y no puedo ejecutar nada para contrastarla. Aun así, es coherente con el diff, porque `abort()` está declarado `never` y estrecha el tipo.

Ítem 1 de la revisión anterior: corregido.

VEREDICTO: APROBADO
