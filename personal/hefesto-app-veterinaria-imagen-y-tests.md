# hefesto-app-veterinaria: imagen-y-tests y colas-y-arranque (22-nov-2026)

- Rama `fix/imagen-y-tests` (5eacfc0) → PR #3 a `main`, no borrador. CI en verde: «Verificacion de api/» e «Imagen de produccion».
- Plan `imagen-y-tests`: lo aprobó Gemini Hydrogen (revision-4) y lo confirmó Claude Opus (revision-5).
- Plan `colas-y-arranque`: lo aprobó Codex (revision-4) y lo confirmó Claude Opus (revision-5).
- Suite local: 95 pruebas, 85 pasan y 10 no pasan. Los 10 son G2–G7, ya conocidos, y no hay fallos nuevos. `verificar_imagen.sh` pasó dos veces seguidas. `patch-verify repo .` dio fallos=0.
- `patch-verify --build` no aplica a este repo: construye un `Dockerfile` en la raíz, que este repo no tiene, y termina con «failed to read dockerfile». `verificar_imagen.sh` hace la misma comprobación de runtime (PHP 8.4.28 y las cuatro directivas de sesión).
- Pendiente: G2–G7. `docker compose config` sale con 1 en un checkout limpio porque faltan los `.env` locales.
