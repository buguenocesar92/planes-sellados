# Compuerta de entrega apagada (ARQ_COMPUERTA_ENTREGA=0)

Motivo: Actions sin facturación en buguenocesar92; César aceptó CI local 10-dic.

- El job «Pruebas · Python 3.11» del PR #3 (run 48648884560) no arrancó: «The job was not started because recent
  account payments have failed or your spending limit needs to be increased».
- Evidencia que lo reemplaza: `scripts/ci.sh` del propio repo sobre el árbol de `cc1bb92` (suites del detector
  206 passed, infraestructura/CI 68 passed) y `shellcheck scripts/*.sh` sin hallazgos, registrado con
  `verificar.sh vig-sin-camara final` (exit=0) en `verificacion.txt`.
