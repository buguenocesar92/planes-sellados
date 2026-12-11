# calify-fit — cifrado-local (2026-11-11)
Aprobado por Gemini (revisión 2). Commits e36fa53..ec94cbf en main (local, sin push).
- SecureStore: AES-GCM 256 + PBKDF2-SHA256 310k en IndexedDB, AAD por clave, migración desde localStorage.
- Ningún dato de salud en localStorage (test estático), pantalla de bloqueo, autobloqueo 10 min, exportación cifrada.
- 32 tests Vitest, astro check/tsc/build y escáneres en verde.
Pendiente: E2E Playwright real (pasos-e2e), contraste medido por píxel.
