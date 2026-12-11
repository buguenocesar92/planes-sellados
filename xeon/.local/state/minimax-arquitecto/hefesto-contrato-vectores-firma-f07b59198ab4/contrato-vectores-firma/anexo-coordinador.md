# Anexo del coordinador (prevalece sobre el prompt genérico donde choquen)

- `verificacion.txt` lo escribe SOLO `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh contrato-vectores-firma <N|final> [--rojo] '<comando>'`. Nunca `tee -a`, `echo >>` ni edición a mano.
- Cumple la sección «Restricciones del constructor» del plan: sin `docker` en ninguna forma, sin inspeccionar procesos o contenedores ajenos, sin leer `.env` ni credenciales, sin tocar el motor de pruebas.
- Cada comando Bash empieza con `export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH";`.
- Lo pesado (composer install, Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`, uno a la vez. Prohibido fijar `CARGA_*`.
- El `.env` de prueba se crea con `cp .env.example .env && php artisan key:generate` sin leer su contenido.
- Commits: `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Reanudación (intento anterior interrumpido por el coordinador por carga)

- Antes de nada, corre `git status` y `git diff`: hay 8 archivos sin commitear de tu intento anterior (core-rs.yml, README, generar.py, test_generar.py, Vectores.php y los tres JSON nuevos). **No los borres ni los reviertas**: compáralos con el plan, completa lo que falte y continúa desde ahí.
- Si el rojo de la Tarea 1 ya no se puede reproducir porque el código está escrito, registra igual el rojo con `verificar.sh --rojo` usando el método del plan (mutar-vector.sh u otro rojo indicado), nunca editando verificacion.txt.
