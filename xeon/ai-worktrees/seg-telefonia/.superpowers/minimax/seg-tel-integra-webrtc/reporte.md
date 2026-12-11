# Reporte seg-tel-integra-webrtc

Merge `b777bf0a` (2 padres). Resueltos los cinco conflictos conservando F5a y WebRTC.

Desviaciones y notas:
- **`ASTERISK_LAB_IP`**: en F5a es la IP fija del contenedor en la red `lab` (la usa el puente), no una IP de publicación. No se le dio ese segundo uso. El 8089 se parametriza como SIP/RTP, con `ASTERISK_WSS` (127.0.0.1:8089) y `ASTERISK_WSS_TS` (100.88.136.51:8089). Sin eso, la instancia de prueba `asterisk-f5` chocaría con la real en el 8089. Ningún puerto en 0.0.0.0.
- `humo.sh`: certificado y clave web se crean en el bloque inicial del `.env`, antes de la guarda. Las comprobaciones WSS/REGISTER usan `docker port` de ESTE contenedor, y las claves del 101 y 101web salen del render congelado, sin `--env-file` ni releer `.env`.
- `llamada-wss-prueba.py` lee `.env` solo si falta `CLAVE_ANEXO_101_WEB` en el entorno; el humo la pasa por entorno.
- Pruebas ajustadas (ninguna borrada): `d7` (Dial con `${MARCAR}` y `MARCAR` con 101web), `d8*` (clave web y TLS en el render), `w1` (8089 parametrizado con esos valores por omisión).
- Humo real (docker up) NO corrido: el plan prohíbe tocar contenedores.
- `universal-pattern-detector`: 74+ avisos de patrones y 5 archivos sin analizar, salida 0. Son del diff completo de la rama, no de esta tarea.
