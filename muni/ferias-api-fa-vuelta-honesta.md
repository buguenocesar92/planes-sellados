# ferias-api · fa-vuelta-honesta — APROBADO (2026-12-06)

- Construyó: MiniMax (zona sensible, autorizado por César 6-dic). Revisó: Opus (otra casa) → APROBADO.
- Commit local 05be0bf: la vuelta atrás de desplegar.yml revisa el código de salida del `up`, usa `--no-build` y no anuncia «el sitio volvió» si falla.
- Rojo 3 failed/2 passed → verde 5 passed; suite 97 sin fallos; Pint y escáneres limpios.
- Pendiente: push/PR/CI. Antes del merge a main: comprobar en el servidor que `docker compose up --help` lista `--no-build` y `--pull`. Sin despliegue durante ferias ni en la ventana de rotación de credenciales.
