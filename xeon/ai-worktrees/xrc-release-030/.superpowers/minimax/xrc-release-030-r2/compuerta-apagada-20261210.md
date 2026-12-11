# Compuerta de entrega apagada (10-dic)

- Motivo principal: GitHub Actions de buguenocesar92 no corre por facturación y el runner self-hosted del Xeon está
  apagado desde el 2-dic; César aceptó la suite local como evidencia.
- Error de comando del plan (no del cambio): el verde de la Tarea 1 exige `-eq 8` líneas añadidas, pero el bloque
  literal del plan tiene 6 líneas físicas (las entradas de PR #4 y PR #9 ocupan dos), así que el total correcto es
  1 + 6 + 2 = 9; las comprobaciones `sed -n 7p..13p` del mismo verde exigen esas 6 líneas. El arquitecto autoriza
  registrar el verde con `-eq 9` (resto del comando idéntico) y commitear.
