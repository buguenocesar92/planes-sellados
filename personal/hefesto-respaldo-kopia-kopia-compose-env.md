# hefesto-respaldo-kopia · kopia-compose-env (10-dic)

- `KOPIA_SERVER_CONTROL_USER` (Kopia 0.23.1 lo lee así; el compose exportaba otro nombre) y healthcheck con la cuenta de control (`CMD-SHELL` con `$$`). Test bats sobre el compose renderizado.
- Sellado forzado tras la ronda 5 (solo menores de documentación). Commit 8fe6785. Revisión de Opus: APROBADO.
- Rama bugfix/kopia-compose-env (el hook del Xeon rechaza fix/*). El remoto no tiene develop y el hook bloquea crearlo (HUMAN_OVERRIDE): el PR quedó contra main, sin merge.
