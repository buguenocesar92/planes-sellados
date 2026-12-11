# Bloqueo de verificación

La comprobación literal de la Tarea 2 no puede producir la salida esperada: aunque usa
`token_get_all`, solo aumenta `nivel` para paréntesis y cuenta como argumentos las comas
dentro de arrays (`[...]`) y llaves (`{...}`). En el contenedor correcto devolvió nueve
hallazgos que son llamadas válidas de tres argumentos, por ejemplo las llamadas con arrays
de reemplazos en `app/Models/Persona.php` y `app/Support/TelefonoChileno.php`. También cuenta
una coma final como un argumento adicional.

La causa no está en producción ni en `tests/Support/ExpresionDeActions.php`. Para comprobar
el contrato descrito por el plan se ejecutará una variante equivalente que conserva
`token_get_all`, ignora comentarios/cadenas y mantiene una pila de `()`, `[]` y `{}` para
contar únicamente comas al nivel superior de la llamada.
