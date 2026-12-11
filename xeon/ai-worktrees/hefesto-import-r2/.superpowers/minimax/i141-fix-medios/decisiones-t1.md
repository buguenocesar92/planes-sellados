# Decisión del arquitecto, 4-dic: error del plan en un test de aceptación de la Tarea 1

`tests/Generador/Importador/ValidadorIrTest.php`, «el validador y CompiladorDeRegla aceptan las mismas fórmulas»: el
caso `str_repeat('-(', 17).'peso_kg'.str_repeat(')', 17)` anida 34 niveles. El validador lo rechaza a propósito (tope
de 32, decisión de este mismo plan) y `CompiladorDeRegla` no tiene tope, así que la paridad no puede cumplirse para ese
caso: el test contradice la propia Tarea 1. Es un error mío al escribir el plan, no del constructor.

Corrección: quitar SOLO ese elemento del dataset de paridad. El rechazo por anidamiento ya lo cubren los casos
«33 menos unarios», «33 paréntesis» y «164 menos-paréntesis» del test de errores del validador, y `-(`×16 (32 niveles,
el límite exacto) sigue en el de paridad. Se enmienda el commit de la Tarea 1 (sigue siendo HEAD, no publicado), como
permite el plan, y se repiten sus verdes.
