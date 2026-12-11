Revisé el diff completo desde `feffa42` contra el plan y la revisión 3. No encontré nada que corregir.

**El ítem de la revisión 3 está corregido.** En la receta de restauración del `README.md`, las rutas usan `$HOME` en vez de `~`. El timer del CD se detiene al empezar y se vuelve a iniciar al final, y la definición de `C` está dentro del bloque.

**Tarea 1 (proyecto compose `sentinel`): cumple.**
- `scripts/cd_deploy.sh:39` define `readonly PROYECTO_COMPOSE="sentinel"` y `compose()` usa `-p "$PROYECTO_COMPOSE"`.
- `PROYECTO` sigue nombrando los directorios, y el comentario de cabecera dice lo que pide el plan.
- El test nuevo lee el `name:` del compose con `grep -E '^name:'` y lo compara con el valor del script.
- Los tests «con el comando exacto» y «toda llamada a docker es del proyecto propio» ahora esperan `-p sentinel`.

**Tarea 2 (healthcheck de core): cumple.**
- El `test` del compose es idéntico al `HEALTHCHECK` de `services/core/Dockerfile:28-29`, y se conserva `<<: *app-healthcheck`. Lo comprobé leyendo el Dockerfile.
- El test no solo busca las dos URLs: compara el comando completo de los dos archivos.
- Está el comentario de bot.
- Se tocó `deploy/tests/test_v2_entorno.py`, que no estaba en la lista de archivos. Era inevitable: ese test exigía `8080/health` y, sin cambiarlo, la suite no pasaba a verde.

**Tarea 3 (respaldo de la base de core): cumple.**
- `respaldar_core` primero mira si core corre (`ps --status running -q core`) y después respalda con `exec -T core python -c` y la API de respaldo de SQLite. Escribe en un temporal, lo renombra con `os.replace` y deja los 7 más nuevos.
- La ruta de la base se pasa al código como argumento, no se inserta en el texto del comando, y `HHS_CORE_DB` se valida con la expresión del plan antes de usarla. No queda vector de inyección.
- No imprime nada de la base: la salida estándar va a `/dev/null` y los errores pasan por `redactar`.
- Los tres casos del plan están cubiertos: core corriendo con el orden ps → exec → up, primer despliegue sin core, y exec que falla (sale 1, sin `up`, sin escribir `fallido`).
- Además hay un test que copia una base de verdad.

**Tarea 4 (reintento de un commit fallido): cumple.**
- `HHS_REINTENTO_S` se valida y un valor inválido sale con 2. `HHS_AHORA` también se valida.
- El archivo `fallido` guarda `<sha> <epoch> <intentos>`, y el formato viejo se lee como `<sha> 0 1`. El test deja fijado lo elegido: el formato viejo se reintenta una vez.
- Con `intentos >= 2` o antes del plazo no hace nada. Revisé la aritmética y los casos borde (archivo ilegible, commit nuevo que vuelve a contar desde uno) y están bien.

**Verificaciones.** Según `verificacion.txt`, cada tarea tiene su corrida en rojo con fallos coherentes con el diff y su corrida en verde. La final da 52/52 en bats, shellcheck sin avisos y pytest verde. `red-team-fuzzer` y `universal-pattern-detector` dan 0 hallazgos. Las corridas intermedias que fallaron se corrigieron después.

**Seguridad y alcance.**
- No hay secretos en el código. En el script no se ve ninguna llamada que instale o active el timer ni corra `compose up` fuera del stub de los tests. No hay nada fuera de alcance.
- Los commits están en español, explican el porqué y no tienen atribución a IA.

VEREDICTO: APROBADO
