# config-claude: minimax-multicuenta (2026-10-30)

`minimax-construye.sh` elige la cuenta MiniMax con saldo y rota si se agota a mitad. Cuentas: `~/.config/minimax/api-key`
y `~/.config/minimax/cuentas/*.key`. Commits `806dd2d` y `a816e88`, sin push. Revisión Claude Opus: APROBADO, salida 0.

- Tests: 29/29 en las suites del cambio, con `curl` y `claude-switch` simulados.
- Respuesta real de cuota: HTTP 429 con «Token Plan usage limit reached ... (2056)»; la regex de la sonda la reconoce.
- Sin rotación: sesiones interactivas, arquitecto MiniMax y strix-guard.
- Sin probar con cuentas reales: una rotación completa a mitad de construcción.
- Sin test de regresión con el texto real: los mocks usan «usage limit exceeded».
