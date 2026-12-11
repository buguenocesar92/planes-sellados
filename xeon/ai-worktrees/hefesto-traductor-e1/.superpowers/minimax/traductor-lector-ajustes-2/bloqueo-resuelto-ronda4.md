# Bloqueo — ronda 4, chequeo de alcance del cierre

Defecto del plan, no del código. La ronda 4 amplía el alcance «solo para esta tarea» a dos archivos:

- `tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php`
- `tests/Generador/fixtures/traductor/expresiones/corte-opcional.json`

pero pide repetir «letra por letra» el chequeo de alcance del cierre, cuya expresión regular solo admite
`data-py/src/hefesto_data/traductor/lector/`, `.../observar/`, `data-py/tests/traductor/`, `docs/traductor/` y
`.superpowers/`. Registrado con tarea 4, sale con 1. Salida literal del mismo `git diff` sin el conteo:

```
tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php
tests/Generador/fixtures/traductor/expresiones/corte-opcional.json
```

Son exactamente los dos archivos autorizados; nada más queda fuera. Para ponerlo en verde habría que borrar esos
archivos (deshacer la ronda 4) o cambiar el comando (prohibido: letra por letra). Propuesta para el arquitecto:
retirar esa marca y registrar el chequeo con la expresión regular ampliada, por ejemplo añadiendo
`tests/Generador/Traductor/Expresiones/CorteOpcionalTest\.php|tests/Generador/fixtures/traductor/expresiones/corte-opcional\.json`
a la alternativa.

Todo lo demás del cierre salió con 0 (ver «Ronda 4» en `reporte.md`).
