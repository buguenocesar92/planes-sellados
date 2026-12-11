## Ronda 2: revisión de `textos-21719-guardia`

Los dos ítems de la revisión anterior están corregidos en el commit `46b7e20`. No encontré cambios fuera de alcance ni problemas de seguridad.

### Ítem 1: cercanía medida en caracteres (corregido)
- En `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:277` y `:279`, la distancia se mide ahora con `mb_strlen(substr(...), 'UTF-8') <= 120` en los dos sentidos.
- La comparación de orden sigue en bytes, como se pidió. No hay riesgo de cortar un carácter: los offsets vienen de `preg_match_all` con `/u`, así que caen siempre en el borde de un carácter.
- Se agregó el caso `'fecha mala lejos en bytes pero cerca en caracteres'`, con resultado esperado `true`.
- Diferencia menor: el caso quedó en el dataset de `'el guardia detecta las afirmaciones…'` y no en el del guardia endurecido. Pasa por la misma función `hallazgosDeVigenciaDeLa21719` y prueba lo mismo, así que no cambia nada.

### Ítem 2: ventana de publicación sin cortar UTF-8 (corregido)
- En `:216` el código quedó exactamente como se pidió: `mb_substr(substr($texto, 0, $posicion), -25, null, 'UTF-8')`. Se quitó la comprobación de `=== false`.
- Se agregó el caso negativo `'negativo: publicación con carácter multibyte en la ventana'`, con resultado esperado `false`.

### `verificacion.txt` coincide con el diff
- **Rojo (tarea 1):** fallan solo los dos casos nuevos, en la línea 316. Uno con «false is identical to true», que es el caso 1, y otro con «true is identical to false», que es el caso 2. Es exactamente lo que el código anterior tenía que producir.
- **Verde (tarea 1):** 119 tests y 158 assertions, con `exit=0`. Son los 117 de antes más los 2 casos nuevos.
- **Final:** Pint `passed` y los dos escáneres sin hallazgos, con `exit=0`.

VEREDICTO: APROBADO
