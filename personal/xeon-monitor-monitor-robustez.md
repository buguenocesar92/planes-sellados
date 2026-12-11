# xeon-monitor — monitor-robustez (aprobado 2026-11-21: Codex provisional, confirmado por Antigravity)

Autoauditoría del arquitecto sobre el monitor desplegado:
- Arranque tras reinicio: antes, 4 min en bucle de caídas hasta que tailscale0 tenía IP (13 errores el 20-nov). Ahora espera la IP con un solo aviso; reproducido con una IP inexistente.
- Sensores perdidos: alerta «SIN SENSORES» a los 120 s sin lecturas y banner en el dashboard; aviso al restablecerse.
- Discos: alerta por SMART FAILED o NVMe ≥ 70 °C (solo con SMART fresco, < 180 s), con cooldown por disco.
- Aviso «NORMALIZADO» con histéresis de 3 °C tras una alerta térmica.
- Fallo de envío a Telegram registrado en el log; «último envío» solo cuenta entregas reales.
- Plan criticado 3 rondas por Codex y Antigravity antes de sellar. Suite: 48 tests verdes. Despliegue vivo verificado.
