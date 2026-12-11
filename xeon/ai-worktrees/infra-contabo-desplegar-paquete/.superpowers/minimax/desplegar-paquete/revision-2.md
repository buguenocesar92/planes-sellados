**Revisión ronda 2 — `desplegar-paquete`**

Sin ítems de CAMBIOS: la implementación cumple el plan sellado y la evidencia coincide con el diff. No ejecuté nada; todo sale de leer el plan, los archivos y `verificacion.txt`.

**Ronda anterior**
- El único ítem de la revisión 1 («Tarea 6 sin verificación en verde») está corregido: hay pares `tarea=6` en verde para `make shellcheck`, `make lint`, `make secretos`, los cuatro `.bats`, `red-team-fuzzer` y `universal-pattern-detector`, corridos después del último commit.

**Contraste con el plan**
- **Stubs, ayudante y tests:** los cinco stubs, `tests/empaquetar-ayudante.bash` y `tests/paquete-instalar.bats` son copia del plan. `tests/hefesto-empaquetar.bats` solo agrega una prueba (`:143-151`, «sin imágenes propias»), que cubre una línea del contrato que no tenía test.
- **Conteos:** por esa prueba los `1..N` suben en uno respecto de lo esperado (19, 26, 37 y 50 en vez de 18, 25, 36 y 49). El diff lo explica; no es una discrepancia.
- **`scripts/hefesto-empaquetar`:**
  - El orden de prerrequisitos es el del plan y ninguno toca docker, cosign ni sops.
  - La idempotencia va antes de crear la carpeta de trabajo (`:163-182`).
  - Toda ruta de error pasa por `fallar`, que borra el trabajo.
  - La clave solo llega al entorno de `sign-blob` y se vacía después (`:382-386`).
  - gitleaks falla cerrado con cualquier salida distinta de 0 (`:345-356`).
  - Se publica con el `.tar.gz` al final (`:394-399`).
- **`docs/plantillas/paquete/instalar.sh`:**
  - Integridad, slug y etiqueta, destino absoluto, `secretos.json` entero y lectura de `--pegar` ocurren antes de tocar el destino.
  - Los valores van por `ENVIRON`, nunca por argv ni por `echo`.
- **Makefile y README:** idénticos a los bloques del plan; en `bundle-empaquetar` el diff es solo el comentario.
- **Seguridad:** slug, `SERVIDOR`, nombres de compose, repo y rutas del manifiesto y de `secretos.json` están validados con regex, sin traversal. No hay literales con forma de secreto en el diff.
- **Alcance:** lo único fuera de la lista del plan es el commit `80f8ee2`, que saca `.superpowers/…/plan.md` del índice. Está justificado: `tests/gitignore.bats` 49 estaba en rojo con el archivo rastreado (`verificacion.txt:401`) y quedó en verde.

**Observaciones no bloqueantes**

Las tres primeras son del diseño del plan, no del constructor; conviene resolverlas antes del primer paquete real.

1. **Interpolación con `=plantilla`** (`scripts/hefesto-empaquetar:199-201`). Contra un `docker compose config` real puede dar `compose_invalido`: `env_file: ${ISLA_ENV_FILE:-.env}` apuntaría a un archivo `plantilla` que no existe, y `ports: "${ISLA_BIND_IP}:${ISLA_PUERTO}:8000"` quedaría con IP y puerto no numéricos. El stub de docker no lo detecta. No lo verifiqué (no hay docker real en los tests): hay que ensayarlo con el compose de calify.
2. **Comando de arranque** (`docs/plantillas/paquete/instalar.sh:224-228`). Imprime `-f docker-compose.endurecido.yml` con ruta relativa. Hasta donde sé, `--project-directory` no cambia la base de los `-f`, así que solo funcionaría si el cliente hace `cd <destino>` antes; el README no lo dice. Tampoco lo verifiqué.
3. **`--pegar` sobre un externo que vive solo en `.env`** (`instalar.sh:132-137`). Si ya tiene valor, no lo reemplaza y aun así informa `SECRETO_CARGADO`. Es lo que pide el plan («lo que ya tiene valor no se toca nunca»), pero impide rotar ese secreto con el instalador.
4. **`SECRETO_CARGADO` se imprime antes de escribir** (`instalar.sh:103`). Si un paso posterior falla, el mensaje ya salió. El plan no fija el punto; sería más fiel imprimirlo después de la escritura.

VEREDICTO: APROBADO
