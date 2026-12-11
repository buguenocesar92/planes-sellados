La revisión encontró 6 objeciones. Ninguna bloquea el cambio de fondo: `ci.yml` y el test están bien planteados y la evidencia anterior (`.superpowers/minimax/sin-xeon/verificacion.txt:181-183` y `:186-197`) confirma el rojo y el verde. Los problemas están en cómo el ejecutor literal va a interpretar el plan.

1. **Dice a la vez que construye MiniMax y que no construye nadie.** `plan.md:3` («Construye MiniMax») y `plan.md:63-64` («Constructor: MiniMax (`minimax-construye.sh`)») chocan con `plan.md:11` («nadie implementa… No se usa… `minimax-construye.sh`») y con el MODO r2. Un ejecutor literal puede lanzar `minimax-construye.sh`.
   **Corrección:** cambiar `:3` y `:63-64` por «r2: no hay constructor; el diff es `4a18bce` (autor Claude sonnet). Prohibido correr `minimax-construye.sh`». Las «Restricciones del constructor» deben pasar a aplicarse al ARQUITECTO que registra la evidencia.

2. **La revisión con Copilot cuenta 2 no dice cómo se invoca ni qué cuenta como aprobación.** El script existe y exige argumentos: `copilot2.sh <worktree> <archivo-prompt> <salida> [ruta-extra…]` (`copilot2.sh:2`). Además, la salida debe ir al directorio de estado del slug (`copilot2.sh:7`). El plan no da el prompt, la ruta de salida, las rutas extra ni el criterio de aprobación.
   **Corrección:** agregar el comando literal:
   ```
   bash ~/Dev/reports/personal/herramientas/copilot2.sh /home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon <prompt> /home/cesar/.local/state/minimax-arquitecto/hefesto-laravel-arcop-panel-sin-xeon-a7cf5b9b7409/sin-xeon-r2/revision-1.md .superpowers/minimax/sin-xeon-r2/plan.md .superpowers/minimax/sin-xeon-r2/verificacion.txt
   ```
   Agregar también el texto del prompt, que debe exigir una última línea `REVISION: APROBADO|RECHAZADO`. El criterio queda así: aprueba solo si el archivo trae `rc=0` y `REVISION: APROBADO`, y se escribe `bloqueo.md` ante `rc≠0` o salida 3 («sin token»).

3. **El paso 3 de «Verificación final» se rompe si se copia tal cual.** El envoltorio es `'<cmd>'`, con comillas simples (`plan.md:253`). El comando 3 (`plan.md:256`) tiene `bash -c '…'` adentro, con sus propias comillas simples, así que pegarlo literal corta el argumento de `verificar.sh`. La corrida anterior funcionó (`verificacion.txt:244`) porque alguien ajustó las comillas, pero eso no está escrito en el plan.
   **Corrección:** escribir la línea completa ya escapada:
   ```
   … final '~/bin/carga-segura sin-xeon-arcop-suite -- bash -c "./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && ./vendor/bin/pest --colors=never"'
   ```
   Lo mismo vale para cada `<cmd>`: dar la invocación completa, no una plantilla.

4. **La respuesta a la ronda 3 afirma algo falso.** `plan.md:320-321` dice que el Alcance r2 va «sin `HEAD~1` de la ronda 1». Pero el paso 3 del MODO r2 (`plan.md:295`) manda correr «el Alcance de la Tarea 1, tal cual», y ese comando usa `git diff --name-only HEAD~1 HEAD` (`plan.md:248`). Como `4a18bce` es el único commit sobre la base, funciona igual, pero el ejecutor no sabe cuál de los dos textos manda.
   **Corrección:** reemplazar el paso 3 por un comando r2 explícito con la base fija:
   ```
   test "$(git rev-list --count 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD)" = 1 && test "$(git diff --name-only 0a9187b2f5256e00873d70b33cc508c90c82d64c HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"
   ```
   Y corregir `:320-321`.

5. **El remoto puede empujar algo que el paso 1 ya prohíbe.** `plan.md:298-299` dice «si HEAD local ≠ cabeza del PR se empuja sin forzar». Pero el paso 1 (`plan.md:293`) ya exige `HEAD = 4a18bce…`, y `verificacion.txt:223` muestra que la cabeza del PR era `4a18bce`. Un push en r2 solo pasaría si alguien movió la rama, y en ese caso el MODO r2 ordena parar.
   **Corrección:** cambiar a «si la cabeza del PR ≠ `4a18bce`, `bloqueo.md` y PARA; en r2 no se empuja nada».

6. **El remoto no comprueba de qué workflow vienen los checks.** El `jq` de `plan.md:269` pide `workflow` pero no lo filtra. Un check de otro workflow que se llame igual pasaría la comprobación, aunque hoy solo existe `ci.yml`.
   **Corrección:** agregar `select(.workflow == "CI")` a los dos filtros del `jq`: `[.[] | select(.workflow == \"CI\" and .name == \"CI listo\")]` y lo mismo para `Pint + PHPStan + Pest`.

Comprobé sin hallazgos el diagnóstico de `ci.yml:15-17` contra el archivo real y la cita `verificacion.txt:183` (`tarea=1 rojo=1 exit=1`). También que `/.superpowers/` está en `.gitignore`, así que `git status --porcelain` queda limpio, y que el paso de «CI listo» lee los resultados por `env` y no interpola `needs` en el `run`, por lo que no hay inyección. No encontré secretos expuestos.

CRITICA: OBJECIONES
