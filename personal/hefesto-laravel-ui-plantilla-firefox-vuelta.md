# hefesto-laravel-ui: plantilla-firefox-vuelta (2026-11-30)

- **Qué:** `PlantillaDePantallaTest` (caso de navegador) fallaba en `develop` con Firefox 159, solo en la página `publica`.
- **Causa:** el script de prueba, no el componente. El último Tab saca el foco del documento y el script confiaba en
  un Shift+Tab para volver a la última parada; en Firefox 159 sin ventana ya no vuelve.
- **Cambio:** `tests/navegador/plantilla-pantalla.py` pone el foco explícito en la última parada antes de desandar.
- **Rama:** `bugfix/claude-plantilla-firefox-ida-vuelta`, commit `6434ee8`.
- **Construyó:** Sonnet (MiniMax sin saldo). **Revisó:** Claude (Copilot sin cuota), aprobado en la primera ronda.
- **Verificado:** rojo reproducido; 28 pasan en el archivo; suite completa 1.431 sin excluir nada; PHPStan, Pint y
  escáneres limpios.
- **Sin verificar:** versiones de Firefox anteriores a la 159. El CI sigue sin instalar navegadores.
