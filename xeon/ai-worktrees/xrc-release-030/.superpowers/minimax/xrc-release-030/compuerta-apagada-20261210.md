# Compuerta de entrega apagada (10-dic)

- Motivo principal: GitHub Actions de la cuenta buguenocesar92 no corre por facturación («recent account payments have
  failed or your spending limit needs to be increased») y el runner self-hosted del Xeon (`ci.yml` usa
  `[self-hosted, xeon-ci]`) está apagado desde el 2-dic. César aceptó la suite local como evidencia (caso vigilancia-ia).
- Suite local registrada en verificacion.txt: pytest completo 422 passed, 0 skipped (con tmux); ruff check limpio;
  bash -n y shellcheck limpios.
- Errores de comando del plan (no del código):
  1. Tarea 2 rojo: el comando del plan sale 0 cuando fallan los 6 tests (está escrito así); se re-registró con el
     pytest focal, salida 1.
  2. Verificación final: `ruff format --check .` (añadido por la crítica, no está en ci.yml) falla con 43 archivos ya
     sin formatear en develop f30621c; no viene del cambio.
  3. Tarea 4: `grep -qE '^## .*0\.3\.0' CHANGELOG.md` falla: la entrada sigue como «Sin liberar (en develop)». Queda a
     juicio del revisor.
