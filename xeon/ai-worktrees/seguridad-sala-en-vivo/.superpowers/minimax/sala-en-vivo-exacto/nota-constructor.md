# Nota del constructor

- WebSocket cortado en la prueba 1: Reverb, host `localhost:8080` (meta `reverb-host`/`reverb-port`), el Reverb de la pila principal.
- Desvío del plan: ese Reverb solo admite el origen `localhost` (`allowed_origins`); con `BASE_URL=http://127.0.0.1:8077` responde
  `pusher:error 4009 Origin not allowed` y la sala queda en «Sin conexión en vivo», así que la prueba 2 no podía pasar.
  Todas las corridas usan `BASE_URL=http://localhost:8077` (mismo contenedor y puerto). El primer rojo, con 127.0.0.1, ya
  fallaba en el `rejects.toThrow` de la prueba 1 (y la 2 por el origen); con `localhost` el rojo es exactamente el del plan.
