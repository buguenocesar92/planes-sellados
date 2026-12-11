# xeon-monitor · monitor-vigila-servicios (29-nov)

- Qué: `scripts/vigila-servicios.py` (Python del sistema, sin venv) corre en el host con `xeon-monitor-vigila.timer`
  cada 2 min. Detecta unidades `failed` (usuario y sistema), bucles de reinicio (`auto-restart` o `NRestarts` que sube
  ≥5 entre corridas), timers `*-cd.timer` detenidos o sin correr >10 min y CD que responde «ocupado» 5 veces seguidas.
  Avisa una vez por incidente y una vez al recuperarse con `avisar-telegram` (solo nombres y estados).
- Panel: tarjeta «Servicios»; lee `servicios.json` de un directorio montado en solo lectura. Aviso propio si el
  vigilante enmudece (>10 min sin datos frescos).
- Vector: el contenedor no recibe D-Bus, socket de Docker ni journal; el archivo es dato no confiable (lista cerrada de
  tipos, regex de nombres, cantidades acotadas, `textContent`). Sin shell ni red en el recolector.
- Constructores: MiniMax (ronda 1), sonnet headless (ronda 2, MiniMax sin saldo). Revisión: Claude, CAMBIOS (4 ítems:
  excepción con valores no hashables que congelaba el panel, traza con rutas, test renombrado, shlex) → APROBADO.
- Suite 128 passed, escáneres en 0.
- Hueco de diseño abierto (lo marcó el revisor): si `systemctl` falla de forma permanente, el recolector publica
  `error="systemctl no respondió"` y nadie recibe Telegram. Propuesta: carril corto que avise si ese error dura >N min.
- Ignorados por defecto: `xfce4-notifyd.service`, `apport-autoreport.service` (ruido de escritorio).
