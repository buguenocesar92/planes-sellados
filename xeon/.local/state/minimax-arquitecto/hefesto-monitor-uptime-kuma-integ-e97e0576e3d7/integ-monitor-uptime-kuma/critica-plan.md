Revisé el plan contra `compose.yaml`, `scripts/backup.py`, `scripts/restore.py`, `scripts/configure.py`, `scripts/coolify-check.sh`, `.env.example` y `README.md` del worktree. El plan es una plantilla genérica (Postgres/MariaDB, TLS, age) que no se adaptó a este kit, que usa SQLite dentro de un volumen. Un implementador que no decide por su cuenta se va a trabar o va a inventar cosas en la Tarea 2.

## Objeciones

1. **La Tarea 2 exige un contrato que el kit no cumple, y el plan se contradice sobre cuánto se puede cambiar.**
   - `restore.py:5` solo acepta `restore.py /ruta`. No tiene `--confirmar CONFIRMAR_RESTAURACION` ni escribe `restore-report.json`.
   - `check_backup.py` no existe.
   - El plan dice a la vez "solo si un defecto real impide el contrato (no reescribirlos)" y "si algo falta, corrección mínima".
   - **Corrección:** declarar que esto es alcance obligatorio y especificarlo completo:
     - `check_backup.py <dir>` con estas salidas: 0 si está íntegro; 1 por uso indebido; 2 si falla alguna de estas comprobaciones: sha256 de `data.tar.gz` frente a `SHA256SUMS` y `manifest.json`, `status=completed`, `version=2.5.6`, rutas del tar seguras (misma regla de `restore.py:13-17`), presencia de `kuma.db`; 4 si encuentra un secreto en claro, con la regla definida (ver objeción 2).
     - `restore.py <dir> --confirmar CONFIRMAR_RESTAURACION`: sin ese argumento sale 1 antes de tocar Docker. Al terminar escribe `restore-report.json` (`backup`, `sha256`, `restored_at`, `status`) en `<dir>` o en `backups/`. Hay que decir en cuál.
     - Actualizar `README.md:13-19` y `docs/` con el nuevo uso.

2. **"El `.env` nunca sale en claro" choca con `backup.py:21` y no dice qué hacer.**
   - `backup.py:21` copia `.env` y `compose.yaml` sin cifrar.
   - En este kit `.env` solo guarda `COMPOSE_PROJECT_NAME` y `DATA_VOLUME` (`configure.py:11`): no son secretos.
   - El dato sensible es `data.tar.gz`, que contiene `kuma.db` con hashes, secretos 2FA y tokens de notificación. El propio script lo dice en `backup.py:27`.
   - **Corrección:** decidirlo explícitamente. Mi recomendación es dejar `.env` en claro y declarar que el cifrado del archivo es responsabilidad del operador, sin introducir age. La regla 4 de `check_backup.py` queda como "`.env` del respaldo con claves fuera de {`COMPOSE_PROJECT_NAME`,`DATA_VOLUME`} → 4". Si en cambio se quiere age, especificar formato, nombre de archivo y cómo se modifica `restore.py`.

3. **Instrucciones de base de datos que no aplican a este kit.** La Tarea 2 habla de "base efímera en contenedor propio", "TLS con CA (`verify-full`)", "rol que fija el compose" y prohíbe `pg_dump`/`mysqldump`. Nada de eso existe aquí: `compose.yaml` tiene un solo servicio, `kuma`, con SQLite en `data:/app/data`.
   - **Corrección:** reemplazar esos párrafos por la receta concreta del kit:
     - (a) Copiar el kit a `mktemp -d`. Escribir un `.env` sintético con `COMPOSE_PROJECT_NAME=ensayo-kuma-$$` y `DATA_VOLUME=ensayo-kuma-$$-data`, ambos en minúsculas.
     - (b) Crear un `kuma.db` sintético con el módulo `sqlite3` de Python en el host: tabla `testigo`, 1 fila. Incluir también un archivo extra (por ejemplo `upload/testigo.txt`).
     - (c) Cargar ambos al volumen con `docker compose run --rm --no-deps -T --user 0:0 --entrypoint tar kuma -xf - -C /app/data`.
     - (d) `docker compose up -d kuma` y esperar a que su estado sea `running`. `backup.py:10-11` aborta si no lo está.
     - (e) `backup.py`, luego `check_backup.py`.
     - (f) `docker compose down -v`. Restaurar sobre un volumen nuevo y vacío: otro `DATA_VOLUME`/proyecto `ensayo-kuma-$$-r` en una segunda copia del kit.
     - (g) Leer `kuma.db` restaurado con `tar` hacia el host y contarlo con Python `sqlite3`.
   - `tables_after_drop=0` no tiene sentido con SQLite. Cambiarlo por `files_before_restore=0`, medido con el mismo `find` de `restore.py:22`. También en el catálogo y en la verificación.
   - Declarar en la cabecera que la base es sintética. Kuma v2 crea `kuma.db` solo después del asistente web (`README.md:16`), y `backup.py:20` exige `kuma.db`.

4. **Riesgo no investigado: el volumen nuevo podría no estar vacío.** Docker copia lo que la imagen tenga en `/app/data` cuando monta un volumen con nombre nuevo. En ese caso `restore.py:22-23` cancelaría siempre la restauración.
   - **Corrección:** como primer paso de la Tarea 2, verificarlo con `docker compose run --rm --no-deps -T --entrypoint find kuma /app/data -mindepth 1` sobre un volumen nuevo y anotar el resultado. Si no está vacío, es un defecto real de `restore.py` y se arregla en esa misma tarea.

5. **La verificación de la Tarea 1 probablemente falla por el placeholder.**
   - `__PLACEHOLDER__` termina como `COMPOSE_PROJECT_NAME`, y por `compose.yaml:1` pasa a ser el nombre del proyecto.
   - Hasta donde sé, Compose rechaza nombres de proyecto con mayúsculas o que empiezan con `_`. No lo ejecuté. `coolify-check.sh:36` usa `x1234567890abcdef` en minúsculas, lo que es consistente con esa restricción.
   - **Corrección:** usar `sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1placeholder-x/'`. Además, decir explícitamente que este kit usa la forma (A), solo `include: - ../compose.yaml`, y que `COMPOSE_EFECTIVO=compose.yaml`. Así el implementador no tiene que elegir.

6. **Hay que sumar a la verificación el chequeo de Coolify que ya existe.** `scripts/coolify-check.sh` valida el contrato de Coolify, y nada en el plan lo vuelve a correr si se toca `compose.yaml`.
   - **Corrección:** agregar `bash scripts/coolify-check.sh` a la verificación de la Tarea 1 y al workflow de la Tarea 4.

7. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` guarda solo el código de salida. Un ensayo que haga `echo restored_rows=1` y salga 0 pasa igual.
   - **Corrección:** usar como comando `set -o pipefail; carga-segura ... -- bash tests/ensayo-restauracion.sh | tee "$T"; grep -qx 'seeded_rows=1' "$T" && grep -qx 'restored_rows=1' "$T" && grep -qx 'files_before_restore=0' "$T" && grep -qE '^restored_files=[1-9]' "$T"`.
   - Agregar `tests/check_backup.bats` con casos negativos reales, cada uno con su código de salida esperado:
     - `data.tar.gz` alterado → 2.
     - Miembro `../x` en el tar → 2.
     - `.env` con una clave extra → 4.
     - Sin argumentos → 1.
     - `restore.py` sin `--confirmar` → distinto de 0, y sin invocar `docker` (usar un mock en `PATH`).

8. **La Tarea 4 no considera el caso real.** No hay `.github/workflows/` (el diagnóstico lo confirma), pero el texto habla del "workflow existente", de "no toques el job `trivy`" y de "copia el de gokapi". El workflow de gokapi tiene pasos propios de gokapi.
   - **Corrección:** listar los jobs exactos del nuevo `.github/workflows/ci.yml`:
     - `permissions: contents: read`.
     - Checkout.
     - `bash -n` y `shellcheck` sobre `scripts/*.sh` y `tests/*.sh`.
     - `python3 -m py_compile scripts/*.py`.
     - Render de `deploy/compose.yaml` con el placeholder de la objeción 5.
     - `bash scripts/coolify-check.sh`.
     - `bats tests/`.
     - gitleaks 8.18.4 (indicar cómo se instala).
     - Trivy solo si se copia literal de gokapi, con la ruta de la imagen cambiada a la de `compose.yaml:4`.
   - Verificar con `actionlint .github/workflows/ci.yml`, o al menos parsear el YAML. Hoy la única verificación es gitleaks, que no valida el workflow.

9. **El test del catálogo es demasiado laxo.** `grep 'estado:'` y `grep 'url:'` coinciden en cualquier lugar del archivo, y `licencia` también coincide dentro de un comentario.
   - **Corrección:** usar `yq` o Python con `yaml` y afirmar claves concretas: `.despliegue.estado == "no-desplegado"`, `.despliegue.url == null`, `.respaldo.ensayo == "tests/ensayo-restauracion.sh"`, `.licencia` no vacía (MIT, según `README.md:71`) y `.software.imagen` igual al digest de `compose.yaml:4`.

10. **`$S` no está definido para el implementador.** El plan lo usa en todas las verificaciones.
    - **Corrección:** escribir la ruta absoluta `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`, o definir `S=` al inicio del plan.

11. **`deploy/README.md` dice "completar, no reescribir", pero el archivo no existe.** Además duplicaría `README.md` y `docs/COOLIFY.md`.
    - **Corrección:** crearlo corto y apuntando a los existentes: orden de instalación (configure → bootstrap → túnel → Coolify con el mismo `DATA_VOLUME`); qué se respalda (todo `/app/data`, con parada del servicio, `backup.py:16`); frecuencia (dato que hay que fijar, por ejemplo diaria); y restauración con el nuevo `--confirmar`.

12. **El trap y la limpieza no están definidos.** El ensayo usa dos proyectos o volúmenes. Además, `backup.py:26` vuelve a arrancar `kuma` en su `finally`.
    - **Corrección:** el `trap` corre `docker compose down -v --remove-orphans` en ambas copias del kit (los volúmenes llevan `name:` propio y no son externos, así que `-v` los borra). Después agrega `docker volume rm -f` sobre los dos nombres `ensayo-kuma-$$*`, y nada más.

CRITICA: OBJECIONES
