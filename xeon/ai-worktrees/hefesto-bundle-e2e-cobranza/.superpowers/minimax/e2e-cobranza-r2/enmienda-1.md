# Enmienda 1 (arquitecto dev-6a, 4-dic): corrección de transcripción en la Tarea 2

Causa del bloqueo (`bloqueo.md`, renombrado a `bloqueo-2-indentacion.md`): el paso 5 del test de aceptación de la
Tarea 2 reemplaza una aserción que en el archivo está **sin sangría** (nivel 0 dentro del bloque `py`). La
transcripción le puso 4 espacios y Python da `IndentationError: unexpected indent`. No es un cambio del test: es un
error de copia.

Autorizado, y nada más que esto:
- En `tests/estaticos/e2e-n8n-workflow.bats`, la línea
  `    assert u["uses"] == "actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9", u["uses"]`
  queda sin sangría inicial, igual que la línea que reemplazó.
- Después, volver a registrar los dos rojos de la Tarea 2 con el literal del plan (los anteriores no valen: el
  `IndentationError` hacía fallar el test por otra causa) y seguir con la implementación y el verde.

Ninguna otra edición del test de aceptación.
