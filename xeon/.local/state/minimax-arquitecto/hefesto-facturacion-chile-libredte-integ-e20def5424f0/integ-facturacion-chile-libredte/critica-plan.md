Revisé el plan contra el código real del worktree; HEAD coincide con `hefesto/main` (22aebd1). El plan copia la plantilla genérica (kits con `backup.py`, `restore.py` y age), pero este kit no tiene ningún archivo Python y su contrato de respaldo es `scripts/backup-hefesto.sh`. Tal como está escrito, la Tarea 2 no se puede cumplir sin reescribir el respaldo, que el propio plan prohíbe.

## Objeciones

1. **Tarea 2 exige scripts que no existen y entra en contradicción consigo misma.** En el repo no hay ningún `*.py`. Hay dos sistemas de respaldo:
   - `scripts/backup.sh`, que viene del upstream.
   - `scripts/backup-hefesto.sh`, propio de Hefesto, con las órdenes `now`, `verify` y `restore` en `scripts/backup-hefesto.sh:299-330`.

   Aun así, el plan pide `python3 scripts/backup.py`, `check_backup.py` y `restore.py` (plan:135). Su comprobación exige `grep -cE "scripts/(backup|check_backup|restore)\.py" ≥ 3` (plan:144). Al mismo tiempo dice «solo si un defecto real… no reescribirlos» (plan:123-124). El implementador terminará escribiendo tres scripts Python nuevos de respaldo para un sistema tributario.

   **Corrección:** reescribir la Tarea 2 sobre `backup-hefesto.sh`:
   - El ensayo ejecuta `bash scripts/backup-hefesto.sh now`, luego `verify <ts>`, luego `restore <ts>`, dentro de un contenedor `postgres:${POSTGRES_VERSION:-18}-alpine` propio.
   - Ese contenedor monta la copia temporal de `scripts/`, un `.env` sintético no vacío en `/host/.env` (`backup-hefesto.sh:96,100-101` lo exige), los volúmenes `media` y `state` en `/data/*`, y `backups` en `/backups`.
   - Recibe `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` y `DB_PASSWORD`, igual que en `compose.yaml:402-408`.
   - Si se usa `docker compose run`, debe llevar `--no-deps`, porque `depends_on: setup` (`compose.yaml:399-401`) obliga a construir la imagen slim desde GitHub.
   - El grep de la verificación pasa a ser `test "$(grep -cE 'backup-hefesto\.sh (now|verify|restore)' tests/ensayo-restauracion.sh)" -ge 3`.

2. **`python3 -m py_compile scripts/*.py` falla siempre.** Sin archivos `.py`, el glob no se expande y py_compile recibe la ruta literal `scripts/*.py`, que no existe, así que sale con código distinto de 0. Afecta a plan:144 y plan:172.

   **Corrección:** quitar esos `py_compile` y poner `bash -n scripts/*.sh && shellcheck -S warning scripts/backup-hefesto.sh tests/ensayo-restauracion.sh`.

3. **El contrato común no corresponde a este kit.** Plan:126-128 exige códigos de salida 0/1/2/4, `--confirmar CONFIRMAR_RESTAURACION`, `restore-report.json` y un manifiesto con «software, versión, base, status». Lo que hay realmente:
   - `verify` y `restore` salen con 1 cuando hay un fallo de integridad, un destino ocupado o conexiones activas (`backup-hefesto.sh:156-177,234-262`).
   - Una orden desconocida sale con 2 (`:328`).
   - La confirmación es `--force` y solo se pide cuando el destino está ocupado (`:219,258`).
   - El manifiesto trae `kit`, `creado_utc`, `db_name` y los `sha256` (`:109-123`).

   **Corrección:** declarar como contrato del kit lo que ya existe:
   - Manifiesto más un marcador `-COMPLETE` que lleva el sha256 del manifiesto.
   - `verify` antes de escribir nada.
   - Rechazo de un destino ocupado sin `--force`.
   - Validación del tar contra traversal y enlaces.

   El ensayo debe probar además tres negativos, cada uno con su línea de salida:
   - (a) Alterar un byte de `<ts>-db.dump` hace que `verify` salga con 1: `tamper_rejected=1`.
   - (b) Restaurar sobre una base con tablas sin `--force` sale con 1 y no toca nada: `occupied_rejected=1`.
   - (c) Un tar con `../x` lo rechaza `validar_tar`.

4. **Los respaldos llevan secretos en claro y el plan no toma una decisión.** Plan:126 dice que «el `.env` nunca sale en claro», pero `backup-hefesto.sh:96,107` copia el `.env` (con `DB_PASSWORD`) sin cifrar. Además, `state/`, que guarda `secrets.env` con `FIELD_ENCRYPTION_KEY` según `scripts/lib.sh` y `setup.sh`, va dentro del tar (`:95`). La única protección es `umask 077` (`:32`). Si el implementador aplica el contrato al pie de la letra, tendría que añadir cifrado: eso es rediseño en zona sensible y no una «corrección mínima».

   **Corrección:** decirlo explícitamente.
   - En este plan: «sin cifrado; limitación conocida». Registrarla en `catalogo.yaml` como `respaldo.cifrado: false` con `riesgo: ".env y FIELD_ENCRYPTION_KEY en claro dentro del respaldo; proteger el volumen backups y la copia off-site"`, y también en `deploy/README.md`.
   - El cifrado con age queda en un plan aparte, listado en «Fuera de alcance».
   - La prueba de «clave incorrecta» de la zona sensible (plan:197) se reemplaza por la de manipulación del punto 3a.

5. **Hay un defecto real que el plan no menciona.** En `scripts/backup-hefesto.sh:88`, la trampa ERR usa `${manifiosto}`, que no está definida; la variable correcta es `${manifiesto}`. Con `set -u` (`:30`), la trampa aborta al expandir la lista y no borra ningún temporal, incluida `.<ts>.tmp-env`, la copia del `.env`.

   **Corrección:** añadir a la Tarea 2 el cambio de esa línea, con un test rojo previo en `tests/backup-hefesto.bats` o dentro del ensayo. Al forzar un fallo de `pg_dump` (por ejemplo, `DB_NAME` inexistente), tras `now` no debe quedar ningún `.*.tmp*` en `/backups`. Hay que confirmar que el test falla antes del cambio. `backup-hefesto.sh` es código propio de Hefesto, no del tercero, así que esto no choca con plan:185.

6. **Las líneas que imprime el ensayo no se verifican.** El comando de verificación de plan:142 solo registra el código de salida; «la salida contiene…» no lo comprueba nada.

   **Corrección:** usar exactamente este comando:
   `out="$(/home/cesar/bin/carga-segura ensayo-hefesto-facturacion-chile-libredte -- bash tests/ensayo-restauracion.sh)"; rc=$?; printf '%s\n' "$out"; [ "$rc" -eq 0 ] && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=2 (media,state)' tamper_rejected=1 occupied_rejected=1; do grep -qxF "$l" <<<"$out" || exit 1; done`

   Hay que fijar el valor de `restored_files`: los volúmenes respaldados son exactamente `media` y `state` (`backup-hefesto.sh:95`), así que es `2 (media,state)`.

7. **La receta de despliegue deja los respaldos rotos en Coolify y el plan no lo trata.** `backup-hefesto` monta `./.env:/host/.env:ro` (`compose.yaml:416`). En un clon de Coolify ese archivo no existe (lo advierte el propio README:154-155): Docker crea un directorio en su lugar, `cp` (`backup-hefesto.sh:96`) falla y no se genera ningún respaldo. Además, el perfil solo se activa con `COMPOSE_PROFILES=hefesto`, y plan:88 permite omitir las variables `${VAR:-x}`.

   **Corrección:** en la Tarea 1:
   - `deploy/.env.example` debe declarar también `COMPOSE_PROFILES=` y `COMPOSE_PROJECT_NAME=`.
   - `deploy/README.md` debe incluir una sección «Respaldos en Coolify» que explique cómo proveer `/host/.env` (archivo montado por Coolify o persistente) o que declare que no está resuelto.
   - Un test bats que compruebe `grep -q 'COMPOSE_PROFILES' deploy/README.md` y `grep -qE '^COMPOSE_PROFILES=$' deploy/.env.example`.

   Arreglar el bind en `compose.yaml` es otra tarea, que tiene que quedar listada en «Fuera de alcance» o en el informe, no desaparecer.

8. **La verificación de la Tarea 1 usa `$TMP_ENV` sin definirla, y el render puede leer un `.env` real.** El comando que recibe `verificar.sh` no crea `TMP_ENV`. Además, con `include`, Compose carga por defecto el `.env` del directorio del archivo incluido, es decir, el `.env` de la raíz si existe, lo que choca con plan:78 y plan:188.

   **Corrección:** usar exactamente este comando:
   `test ! -e .env && test ! -e deploy/.env && TMP_ENV="$(mktemp)" && sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "${TMP_ENV:-}"; exit $rc`

   Hay que quitar la línea condicional de plan:119 sobre `env_file: .env`, porque el compose no usa `env_file` (lo verifiqué en `compose.yaml`).

9. **Falta `scripts/coolify-check.sh` en la verificación.** El kit ya trae un verificador de las reglas de Coolify (`scripts/coolify-check.sh`): sin `ports`, `container_name` ni binds fuera del repo en los servicios sin perfil. Que la receta única lo pase es el criterio natural de cierre.

   **Corrección:** añadir `bash scripts/coolify-check.sh` a la verificación de la Tarea 1 (salida 0) y a la CI de la Tarea 4.

10. **La Tarea 4 copia un workflow ajeno y no ejecuta los tests que ya existen.** No hay `.github/workflows/`. El workflow de gokapi está escrito para otro kit (pasos Python y posiblemente un job `trivy` propio), y plan:169 dice «no toques el job trivy», que aquí no existe. Con `bats tests/` (sin `-r`) no se ejecuta `tests/Dev/sin-defaults-mutables.bats`.

    **Corrección:** fijar el contenido del workflow nuevo:
    - `permissions: contents: read`.
    - `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh` y `tests/*.sh`.
    - `bats -r tests`.
    - El render de la Tarea 1 con `deploy/.env.example` → `__PLACEHOLDER__`.
    - `bash scripts/coolify-check.sh`.
    - gitleaks 8.18.4.
    - Ningún paso de Python y ninguna ejecución del ensayo.

    Añadir un test bats que haga `grep -q 'bats -r tests' .github/workflows/*.yml`.

11. **El test de catálogo pasa con cualquier cosa.** Patrones sin ancla como `licencia`, `estado:` o `url:` (plan:157) los satisface cualquier texto.

    **Corrección:** añadir estas aserciones:
    - `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' catalogo.yaml`
    - `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1' catalogo.yaml`
    - `grep -qE '^[[:space:]]+ensayo:[[:space:]]*tests/ensayo-restauracion\.sh' catalogo.yaml`
    - `grep -qE '^[[:space:]]+cifrado:[[:space:]]*false' catalogo.yaml` (por el punto 4)

    La licencia sale de `LICENCIAS.md` del repo; si no figura ahí, `NO VERIFICADO`. Hay que quitar la mención al digest: ninguna imagen está fijada por digest (`compose.yaml:30,88,112,130,301,355,395,433`).

12. **La forma de la receta debe quedar fijada, no a elección.** La raíz tiene `compose.yaml`, sin `include`, y no existe `deploy/`, así que corresponde la forma (A). Ofrecer las formas A, B y C a un implementador sin criterio invita a copiar el compose (forma B).

    **Corrección:** «Forma (A) obligatoria: `deploy/compose.yaml` = `include:\n  - ../compose.yaml`». Eliminar los párrafos de las formas B y C.

13. **Las variables obligatorias no se nombran ni se blindan contra valores mutables.** El compose efectivo exige `SLIM_VERSION`, `SITE_HOSTNAME`, `DB_PASSWORD`, `CORE_API_VERSION` y `SITE_ADDRESS` (`compose.yaml:32,47,58,71,308`). El `.env.example` de la raíz sigue trayendo `CORE_API_VERSION=latest` (`.env.example:125`), lo que contradice el commit 78e4f62. Hay riesgo de que el implementador copie la plantilla de la raíz.

    **Corrección:**
    - Listar esas cinco variables en la Tarea 1 como contenido mínimo de `deploy/.env.example`, todas vacías.
    - Añadir al bats: `run grep -nE '=(latest|master)$' "$RAIZ/deploy/.env.example"; [ "$status" -eq 1 ]`.
    - Anotar en «Fuera de alcance» que el `.env.example` de la raíz con `latest` queda pendiente.

14. **Faltan dos inexactitudes de documentación del propio kit.**
    - `docs/05-RESPALDOS-Y-RESTAURACION.md:18` dice que los dos sistemas de respaldo nunca comparten directorio, pero ambos montan `backups:/backups` (`compose.yaml:375,415`).
    - `docs/05-RESPALDOS-Y-RESTAURACION.md:95` atribuye a `verify` un `pg_restore --list` que solo ejecuta `backup` (`backup-hefesto.sh:103`).

    `deploy/README.md` «qué se respalda y cómo se restaura» no puede copiar esos errores.

    **Corrección:** que `deploy/README.md` describa el procedimiento a partir de `backup-hefesto.sh:17-24,216-295` y no de docs/05. Las dos líneas de docs/05 quedan anotadas como pendientes en el informe.

CRITICA: OBJECIONES
