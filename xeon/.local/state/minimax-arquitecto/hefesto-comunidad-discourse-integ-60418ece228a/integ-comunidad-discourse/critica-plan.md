El plan copia una plantilla pensada para kits basados en compose, pero este kit funciona de otra manera. El foro se instala con el launcher oficial de Discourse en `/var/discourse` (`README.md:2`, `scripts/common.py:5`), y el único compose del repo es la pasarela Caddy. Por eso las Tareas 1 y 2 no se pueden ejecutar al pie de la letra.

1. **Tarea 1: el tipo de receta no está bien definido.** En la raíz no hay `compose.yaml`; el único compose es `compose.gateway.yaml` (`compose.gateway.yaml:1-12`). La forma (C) haría de `deploy/compose.yaml` "el único compose", y el implementador acabaría inventando un compose de Discourse. Eso contradice `README.md:2` ("no es un Compose alternativo"). Además, el bats fija `COMPOSE_EFECTIVO=compose.yaml` y la comprobación de la forma (A), que aquí fallan.
   **Corrección:** añadir una forma (D) explícita. `deploy/compose.yaml` contiene solo `include: - ../compose.gateway.yaml`. En el bats, `COMPOSE_EFECTIVO=compose.gateway.yaml` y el `grep` del primer test pasa a ser `'[[:space:]]*-[[:space:]]*\.\./compose\.gateway\.yaml'`. Prohibir de forma expresa crear un compose para Discourse.

2. **Tarea 1: no está claro qué va en `deploy/.env.example`.** La pasarela no usa ninguna variable `${…}`. Las variables reales del foro son `DISCOURSE_*` del `.env.example` de la raíz, que lee `common.py:9-24` y no el compose.
   **Corrección:** `deploy/.env.example` lleva solo un comentario: la pasarela no necesita variables y la configuración del foro va en `/.env.example` según `scripts/configure.py`. El tercer test se sustituye por el comentario, como ya prevé el plan. No tocar el `.env.example` de la raíz.

3. **Tarea 1: `deploy/README.md` puede describir mal la instalación o duplicar la documentación.** Hay que exigir que el orden sea el real: `configure.py`, luego `manage.py prepare`, `build` y `start` con sudo (`README.md:20-24`), y después la pasarela en Coolify. El respaldo y la restauración deben remitir a `docs/RESPALDO.md` y `docs/OPERACION.md`, sin copiarlos. Hay que prohibir `docker compose up` como forma de instalar el foro.

4. **Tarea 1: el comando de verificación usa `$TMP_ENV` sin crearlo.** Dentro de `verificar.sh` esa variable está vacía.
   **Corrección:** dar el comando completo en una sola línea: `TMP_ENV=$(mktemp) && sed -E '…' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`.

5. **Tarea 2: el contrato común no coincide con el kit, y la orden "corrección mínima" obliga a reescribir los scripts.**
   - `restore.py:4` exige `--accept-restored-jobs`, no `--confirmar CONFIRMAR_RESTAURACION`.
   - `restore.py` no genera `restore-report.json`.
   - `check_backup.py` sale con `SystemExit('texto')`, que siempre devuelve 1; no hay códigos 2 ni 4.
   - El manifiesto usa las claves `product`/`lock`/`sha256`/`status` (`backup.py:24`), no software/versión/base.
   - `backup.py:22` copia el `.env` (con la contraseña SMTP) en claro dentro del respaldo y no usa age.

   **Corrección:** eliminar el contrato común para este kit. Conservar la interfaz real (la bandera, los códigos de salida y el manifiesto tal como están). Declarar en el catálogo, bajo `respaldo.limites`, que el `.env` va en claro y se cifra fuera del VPS (`backup.py:25`). Esto es un riesgo de secretos y conviene señalárselo a César. Cifrar con age queda fuera de alcance, porque `restore.py:7-8` compara el sha del `.env`.

6. **Tarea 2: el ensayo, tal como está escrito, no se puede ejecutar o resulta peligroso en el host.**
   - Los scripts exigen root (`common.py:7-8`).
   - Operan sobre la ruta fija `/var/discourse` (`common.py:5`), así que una "copia temporal del kit" no cambia el destino.
   - Exigen que el contenedor se llame exactamente `app` (`backup.py:7`, `common.py:31`), lo que impide usar `ensayo-…-$$`.
   - Exigen `git rev-parse HEAD == launcher_commit` (`common.py:29-30`), un hash que no se puede fabricar.
   - Necesitan una imagen Discourse construida con `launcher bootstrap`, que pesa varios GB, va por red y no es hermética.
   - No hay "tabla" que borrar: el respaldo es un tar físico de `shared/standalone`.
   - El plan no prohíbe `sudo`. Un constructor podría ejecutar `sudo python3 scripts/backup.py` sobre el `/var/discourse` del host y la red `hefesto-comunidad`.

   **Corrección:** especificar el arnés exacto.
   - El ensayo arranca un contenedor efímero `ensayo-discourse-$$` de `python:3.12-slim` fijado por digest y se ejecuta como root solo dentro de él.
   - Monta una copia del kit y pone primero en el `PATH` unos stubs de `docker`, `git` (que devuelve `launcher_commit` de `source-lock.json`) y `/var/discourse/launcher`. Esos stubs simulan `inspect`/`save`/`load`/`info`/`tag` con una imagen falsa en un tar.
   - Siembra un SQLite testigo con 1 fila en `shared/standalone/postgres_data/testigo.db` y 1 archivo en `shared/standalone/uploads/`.
   - Ejecuta `backup.py`, después `check_backup.py`, borra la tabla y vacía `shared/standalone`, prepara `.env` y `app.yml` idénticos a los del respaldo (`restore.py:7-8`) y ejecuta `restore.py <dir> --accept-restored-jobs`.
   - Imprime las cuatro líneas y en la cabecera declara el límite: no se prueban ni PostgreSQL real ni la imagen Discourse.
   - Prohibir de forma expresa `sudo`, cualquier escritura en el `/var/discourse` del host, la red `hefesto-comunidad` y el socket de Docker dentro del contenedor.

7. **Tarea 2: "Docker permitido" no cubre el caso de este kit.** Añadir: sin `sudo`, sin montar `/var/run/docker.sock` en el contenedor del ensayo, sin red salvo descargar `python:3.12-slim`, y `--rm` más `docker rm -f ensayo-discourse-$$` en el `trap`.

8. **Tarea 2: `VALIDACION.txt` no encaja con lo que ya tiene el repo.** El diagnóstico dice que falta, pero existe `docs/VALIDACION.md`, y `README.md:47` afirma "sin Docker ni instalación real ejecutada".
   **Corrección:** anexar el resultado del ensayo con fecha y comando a `docs/VALIDACION.md` y no crear un `VALIDACION.txt` paralelo. Matizar `README.md:47` solo si el ensayo pasa, citando el límite sintético.

9. **Tarea 3: el test del catálogo pasaría aunque la entrada estuviera mal.** Con `grep 'licencia'`, `'estado:'` y `'url:'` sin anclar, valen comentarios o cualquier clave. Nada comprueba que `ensayo_resultado` contenga datos reales.
   **Corrección:** usar estos patrones:
   - `'^  estado: no-desplegado$'`
   - `'^  url: null$'`
   - `'^licencia:'`
   - `'ensayo_resultado: ".*restored_rows=1.*2026-12-06"'`
   - `'ensayo: tests/ensayo-restauracion.sh'`

10. **Tarea 3: no dice de dónde salen la licencia y los digests.**
    **Corrección:** la licencia sale de `LICENSE-Discourse.txt`, leído y no supuesto (si no se puede determinar si es GPL-2.0-only u -or-later, poner `NO VERIFICADO`). Las versiones y digests salen de `source-lock.json`: `discourse_version`, `discourse_commit`, `launcher_commit` y `base_image`. El de Caddy sale de `compose.gateway.yaml:4`. `receta:` debe apuntar a `scripts/manage.py` más `deploy/compose.yaml` (la pasarela), no solo a un compose.

11. **Tarea 4: el CI actual no valida lo nuevo.** El paso de render solo mira `compose.yaml` en la raíz y se omite con un aviso (`ci.yml:39-41`). shellcheck y `bash -n` solo recorren `scripts/` (`ci.yml:83-85`), así que `tests/ensayo-restauracion.sh` queda sin revisar.
    **Corrección:** fijar los dos cambios exactos.
    - Un paso nuevo, "Render de la receta deploy/", con el mismo `sed` sobre `deploy/.env.example` y `docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config --quiet`.
    - Extender el `find` a `scripts tests`: `find scripts tests -name '*.sh'`.
    - `bats tests/`, gitleaks 8.18.4 y `permissions` ya existen (`ci.yml:8-9`, `29`, `98`): no tocarlos.

12. **Verificación final: los comandos no cubren todo lo modificado.** Añadir `shellcheck -S warning tests/*.sh` y el render de `deploy/compose.yaml` (comando de la objeción 4) al `verificar.sh … final`. Así no queda solo `bats` más `py_compile`, que no detectan una regresión en la receta.

CRITICA: OBJECIONES
