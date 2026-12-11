# ESTADO (pausa 6-dic): #62-r2, la clave registro_abierto pasa de config/legal.php a config/portal.php
- Construía sonnet. Solo reemplazó el test de aceptación (cambio sin commit en
  tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php, con el contenido literal del plan). El rojo se cortó en
  la cola de carga-segura (`inicio` sin `fin`). HEAD 0aa7290 (ronda 1, PR #62, CI roja por la guarda AltaTest).
- **Siguiente paso: r3** = copia de este plan. Constructor headless (claude -p, ARQUITECTO_ESTRICTO=0,
  BASH_*_TIMEOUT_MS=3600000) o el patrón A/B: el constructor edita y el arquitecto corre verificar.sh sin timeout.
  Revisa Copilot cuenta 2. El test cambiado puede quedarse: es el literal del plan.
