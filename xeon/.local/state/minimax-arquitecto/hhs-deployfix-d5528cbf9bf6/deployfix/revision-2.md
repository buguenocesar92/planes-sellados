Ya revisé el plan, el diff completo, `verificacion.txt` y la revisión anterior. Las cuatro tareas cumplen su contrato, con un solo defecto en la documentación de restauración.

**Lo que contrasté contra el código y los tests:**
- **Tarea 1:** `PROYECTO_COMPOSE="sentinel"` está en `scripts/cd_deploy.sh:40` y `compose()` lo usa con `-p`. El test bats compara ese valor con el `^name:` del compose. Los tests existentes ya esperan `-p sentinel`. El rojo de la verificación muestra fallar los tests 4, 16 y 17 por la razón correcta.
- **Tarea 2:** el `test` del healthcheck en `deploy/docker-compose.yml` es idéntico al `HEALTHCHECK` de `services/core/Dockerfile:28-29`. El test lo compara con `json.loads` del Dockerfile, y `json`, `re` y `REPO` ya estaban importados. El comentario sobre bot está, y voice y agent no cambian.
- **Tarea 3:** `HHS_CORE_DB` se valida antes de usarse y viaja como argumento, no dentro del código Python, así que no hay inyección. El respaldo usa la API `backup` de SQLite, escribe primero a un temporal y deja los 7 más nuevos. Se llama justo antes de `levantar`. Si falla, sale 1 sin escribir `fallido`. Un test corre el respaldo de verdad sobre una SQLite y comprueba que no imprime su contenido.
- **Tarea 4:** el archivo `fallido` guarda `<sha> <epoch> <intentos>`. Un `fallido` del formato viejo se lee como `<sha> 0 1`, y el test deja fijado ese comportamiento. `HHS_REINTENTO_S` o `HHS_AHORA` inválidos salen con 2, y desde `intentos >= 2` no se reintenta.
- **Verificación:** hay rojo y verde por tarea, y en la corrida final pasan 52 tests bats, shellcheck sin avisos, pytest, red-team-fuzzer y universal-pattern-detector. Una advertencia SC2015 que apareció en la tarea 4 quedó corregida en `cd_deploy.sh:219`.
- **Seguridad y alcance:** no encontré secretos en el código ni cambios fuera de alcance. Los commits van uno por tarea y sin atribución a IA.

**CAMBIOS:**

1. `README.md:26-27` y `README.md:37-38`: la receta para restaurar un respaldo, que el plan exige en la Tarea 3, no funciona tal como está escrita. Dentro de las comillas dobles de `C="docker compose … --env-file ~/.config/… -f ~/.local/share/…"` bash no expande `~`, y `$C stop core` tampoco lo expande después. Docker recibe la ruta literal `~/.config/hefesto-home-sentinel/deploy.env` y falla porque el archivo no existe. Además, el aviso de detener el timer aparece después de los pasos, cuando ya se habría corrido la receta.
   **Corrección esperada:** cambiar `~` por `$HOME` en las dos rutas, quedando `C="docker compose -p sentinel --env-file $HOME/.config/hefesto-home-sentinel/deploy.env -f $HOME/.local/share/hefesto-home-sentinel/checkout/deploy/docker-compose.yml"`. Mover la línea `systemctl --user stop hefesto-home-sentinel-cd.timer` al principio del bloque `sh`, antes de `$C stop core`, y añadir al final `systemctl --user start hefesto-home-sentinel-cd.timer`.

VEREDICTO: CAMBIOS
