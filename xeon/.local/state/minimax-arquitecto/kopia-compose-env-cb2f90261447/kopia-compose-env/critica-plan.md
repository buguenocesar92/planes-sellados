Encontré 4 objeciones. La 1 basta para devolver el plan: tal como está escrita deja una línea suelta en la documentación. El núcleo técnico se sostiene. `compose.yaml:62` y `:107-112` y `compose.tls.yaml:62-68` coinciden con lo que dice el plan. Los tests fallan si el código está mal: con un solo `$` el compose interpola y falla el test 3 o el 4, y si se omite `/bin/kopia` falla el `sh -c`. No veo inyección, SSRF ni secretos en el comando.

1. **`docs/03-VARIABLES-Y-COMO-OBTENERLAS.md`: el rango de líneas está corrido en uno (Paso 3, ítem 5).** El plan dice `:58-65`, pero el recuadro «Trampa importante…» ocupa `docs/03-VARIABLES-Y-COMO-OBTENERLAS.md:59-66`. La 58 está en blanco y la 66 es la última línea del recuadro («`cli/command_server.go` (bloques `serverFlags` y `serverClientFlags`).»). Si se reemplaza 58-65 al pie de la letra, esa línea queda suelta debajo del recuadro nuevo y además se pierde la línea en blanco que lo separa de la tabla.
   **Corrección:** ubicarlo por texto: «reemplazar desde la línea que empieza con `> **Trampa importante con \`KOPIA_SERVER_USERNAME\`.**` hasta la línea `> \`cli/command_server.go\` (bloques \`serverFlags\` y \`serverClientFlags\`).` inclusive (HEAD `:59-66`), y conservar la línea en blanco anterior». Es la misma regla que el propio plan fija en el Paso 3 (ubicar por texto, no por número).

2. **El paso 3 de la Tarea final puede fallar por los archivos de la propia skill.** `.gitignore` no ignora `.superpowers/` (`.gitignore:1-43`), y `plan.md` vive en `$W/.superpowers/minimax/kopia-compose-env/`. Si esa ruta no está excluida por `.git/info/exclude` o por el excludes global, `test -z "$(git status --short --untracked-files=all)"` sale 1 por el plan mismo. Lo mismo pasa con un `bloqueo.md` que se escriba en el worktree. El plan no dice dónde está excluida.
   **Corrección:** que el arquitecto compruebe antes de sellar con `git -C $W check-ignore -q .superpowers/minimax/kopia-compose-env/plan.md`. Si no está ignorado, cambiar el comando a `test -z "$(git status --short --untracked-files=all -- . ':!.superpowers')"`.

3. **Quedan dos comentarios que contradicen el cambio.**
   - `compose.yaml:53` dice «Autenticacion de la interfaz web y de la API.». El ítem 7 solo reescribe `:56-57`, así que el bloque sigue afirmando que esa cuenta autentica «la API», justo lo que el plan desmiente.
     **Corrección:** agregar al ítem 7 que esa línea pase a `      # Autenticacion de la interfaz web (la API de control usa la cuenta de control).`
   - `.env.example:58` encabeza la sección con «SECRETOS -- TODAS OBLIGATORIAS EN PRODUCCION», pero el ítem 8 marca `KOPIA_SERVER_CONTROL_USERNAME` como «Opcional».
     **Corrección:** agregar al ítem 8 que `.env.example:58` pase a `# SECRETOS  --  OBLIGATORIAS EN PRODUCCION (salvo las marcadas Opcional)`.

4. **El comando nuevo de `docs/04-PRIMERA-CUENTA-Y-USUARIOS.md` (ítem 9) no sirve con TLS.** Ahora el comando usa la cuenta correcta, pero sigue apuntando a `--address=http://127.0.0.1:51515`. Con `compose.tls.yaml` activo el servidor solo habla HTTPS, así que el documento corregido sigue fallando en ese modo. Viene de antes, pero el plan reescribe justo ese bloque.
   **Corrección:** añadir debajo del bloque una línea literal: «Con `compose.tls.yaml`: usar `--address=https://127.0.0.1:51515 --server-cert-fingerprint="$KOPIA_TLS_FINGERPRINT"` dentro de las mismas comillas simples». Si no, sumarlo de forma explícita a `## Fuera de alcance` con el slug `kopia-docs-pruebas`.

Una observación que no cuenta como objeción: `VAR=… exec /bin/kopia` funciona en dash solo porque `KOPIA_SERVER_USERNAME` y `KOPIA_SERVER_PASSWORD` ya vienen exportadas desde el entorno del contenedor. Hoy siempre es así, porque el compose las exige con `:?`. El test 3 lo prueba con el `/bin/sh` del host.

CRITICA: OBJECIONES
