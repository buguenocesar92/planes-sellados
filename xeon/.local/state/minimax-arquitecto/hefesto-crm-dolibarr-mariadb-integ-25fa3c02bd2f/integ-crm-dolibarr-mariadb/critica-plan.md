Ya terminé de revisar el plan contra el código del kit (`compose.yaml`, `scripts/backup.sh`, `configure.py`, `coolify-check.sh`, `Dockerfile`, `README.md`). No pude listar `.github/` porque el hook de ficheros de entorno bloquea los globs y no tengo Bash. Por eso el punto 9 parte del diagnóstico del propio plan, que dice que no hay workflows.

## Objeciones

1. **El kit no trae `backup.py`, `check_backup.py` ni `restore.py`; solo trae `scripts/backup.sh`.** El diagnóstico lo dice (plan.md:28), pero la Tarea 2 los trata como si existieran: «solo si un defecto real impide el contrato (no reescribirlos)» (plan.md:111) y «llama a `python3 scripts/backup.py`…» (plan.md:123). Un implementador al pie de la letra no sabrá si tiene que crearlos.
   **Corrección:** decir de forma explícita «Crear `scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py` desde cero». Además, detallar la CLI de cada uno: argumentos, carpeta de salida, esquema de `manifest.json` y códigos de salida. Decidir también qué pasa con `backup.sh`: o se elimina, o queda como envoltorio de `backup.py`.

2. **`scripts/backup.sh:7` copia el `.env` en claro al respaldo** (`cp .env "$folder/environment.env"`). Eso rompe el contrato «el `.env` nunca sale en claro» (plan.md:114), y el plan no lo menciona. Si `backup.sh` se mantiene, sigue habiendo un camino que saca el secreto.
   **Corrección:** añadir a la Tarea 2 que `backup.sh` deje de copiar `.env` en claro, o que se retire. Añadir también un test que falle si en el respaldo aparece un archivo `*.env` sin cifrar (es el código 4 de `check_backup.py`).

3. **Falta decidir el cifrado.** El plan dice «si el kit usa age» (plan.md:118) y «si el respaldo del kit va cifrado» (plan.md:185), pero el kit hoy no cifra nada. Aun así, el `.env` debe respaldarse: el README.md:31 dice que `INSTANCE_ID` debe conservarse incluso en traspasos.
   **Corrección:** fijarlo así: «el `.env` se cifra con `age` hacia el destinatario `BACKUP_AGE_RECIPIENT` (variable de entorno, nunca en el repo) como `environment.env.age`; `restore.py --identidad <archivo>` lo descifra». En consecuencia, la prueba de «clave incorrecta → salida ≠ 0» pasa a ser obligatoria, no condicional.

4. **Aislamiento del proyecto Docker en el ensayo.** `backup.sh` usa `docker compose` sin `-p`, así que el nombre del proyecto sale del directorio. También ejecuta `stop proxy cron web` y su `trap` hace `up -d` (backup.sh:8-9). Por otro lado, `compose.yaml:2` fija `image: hefesto-crm:24.0.2`, un tag global: el build del ensayo puede pisar una imagen ajena con ese mismo tag.
   **Corrección:** el ensayo exporta `COMPOSE_PROJECT_NAME=ensayo-crm-$$` antes de cualquier llamada. Además usa un override `-f compose.ensayo.yaml` (generado en el tmp) que cambia `image:` a `ensayo-crm-$$:local`. El `trap` hace `docker compose -p ensayo-crm-$$ down -v` y `docker image rm ensayo-crm-$$:local`; nunca `--rmi all`. Los scripts `.py` deben respetar `COMPOSE_PROJECT_NAME` y no fijar `-p`.

5. **El build necesita red que el plan prohíbe.** El `Dockerfile:6` descarga el código de Dolibarr desde `codeload.github.com`. Sin embargo, plan.md:175 permite «no red salvo la descarga de imágenes». El ensayo con la app real es imposible sin ese build.
   **Corrección:** autorizar de forma explícita esa descarga, que ya va verificada por SHA-256. La alternativa es declarar que el ensayo usa base y volúmenes sintéticos sin la imagen `web`. Pero `backup.sh` usa `run … web tar` para los volúmenes, así que en ese caso hay que especificar qué contenedor usa `tar`, por ejemplo `alpine` con los mismos volúmenes.

6. **La fila testigo y `tables_after_drop` están mal definidos.** «Borra la tabla» (plan.md:125) no dice cuál. Con `DOLI_INSTALL_AUTO=1` (compose.yaml:5), la base de Dolibarr tiene cientos de tablas `llx_*`. Además, `restore.py` exige «destino vacío».
   **Corrección:** especificarlo así:
   - Insertar 1 fila en `llx_societe` (`nom='ENSAYO-$$'`).
   - Destruir y recrear la base: `DROP DATABASE dolidb; CREATE DATABASE dolidb` como root.
   - `tables_after_drop` = `SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='dolidb'`.
   - `restored_rows` = `COUNT(*)` de `llx_societe WHERE nom='ENSAYO-$$'`.
   - Volúmenes: `documents` y `custom` (la base va por dump), con salida esperada `restored_files=2 (documents custom)`.

   Si la autoinstalación no se usa, la cabecera del ensayo debe declararlo, tal como pide el plan.

7. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` guarda solo el código de salida. Las condiciones «la salida contiene `seeded_rows=1`…» (plan.md:131) no las aplica nadie, y un ensayo que imprima esas líneas fijas con `echo` pasa igual.
   **Corrección:**
   - Comando: `bash -c 'set -o pipefail; out=$(/home/cesar/bin/carga-segura ensayo-hefesto-crm-dolibarr-mariadb -- bash tests/ensayo-restauracion.sh) || exit 1; printf "%s\n" "$out"; for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 "restored_files=2 (documents custom)"; do grep -qxF "$l" <<<"$out" || exit 1; done'`.
   - Exigir que cada valor salga de una consulta (`mariadb -N -e …`) y no de un literal. Prohibirlo con un grep negativo: `! grep -qE 'echo .?(seeded|restored)_rows=1' tests/ensayo-restauracion.sh`.

8. **La verificación de la Tarea 1 depende de un `$TMP_ENV` que nadie define.** El comando que se pasa a `verificar.sh` (plan.md:106) usa `"$TMP_ENV"`, pero la creación queda descrita en prosa. El valor `__PLACEHOLDER__` en `CRM_HOST` deja `https://__PLACEHOLDER__`, que sí renderiza. `$S` tampoco se define en el plan.
   **Corrección:**
   - Definir `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
   - Comando autocontenido: `'T=$(mktemp); trap "rm -f $T" EXIT; sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T"; bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q && bash scripts/coolify-check.sh'`.
   - Incluir `coolify-check.sh`: ya existe y el plan lo ignora.
   - Fijar la forma (A), porque hay `compose.yaml` en la raíz y `coolify-check.sh:14` lo valida ahí. Así se eliminan las ramas (B)/(C), que confunden al implementador.

9. **Tarea 4: copiar el workflow de gokapi sin adaptarlo arrastra referencias ajenas** (rutas, imagen y escaneo trivy de otro kit). El plan solo dice «copia… y añade bats» (plan.md:154).
   **Corrección:** enumerar los pasos exactos del workflow nuevo:
   - checkout;
   - `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh tests/*.sh`;
   - `python3 -m py_compile scripts/*.py`;
   - render de `deploy/compose.yaml` con `deploy/.env.example` rellenado;
   - `bash scripts/coolify-check.sh` (requiere `jq`);
   - `bats tests/receta.bats`;
   - gitleaks 8.18.4;
   - `permissions: contents: read`.

   Además, exigir que el workflow no haga referencia a ningún archivo que no exista en este repo, con un test bats que lo compruebe.

10. **Los tests del catálogo son demasiado débiles.** `grep -qE 'licencia'`, `'estado:'` y `'url:'` (plan.md:145) aceptan esas palabras en cualquier parte, incluso en un comentario. `ensayo_resultado` no se compara con el resultado real.
    **Corrección:** comprobar con `yq` las claves anidadas (`.respaldo.ensayo`, `.despliegue.estado == "no-desplegado"`, `.despliegue.url == null`) y que `ensayo_resultado` contenga `restored_rows=1`. Fijar las licencias verificables que ya están en el repo: Dolibarr GPL-3.0-or-later (README.md:51), el digest base del `Dockerfile:1` y `SOURCE_COMMIT` (`Dockerfile:3`), porque el compose no fija digest (`compose.yaml:2`).

11. **«Destino vacío» en `restore.py` no está definido para este kit.**
    **Corrección:** destino vacío = `dolidb` sin tablas y volúmenes `documents`/`custom` sin entradas. `restore.py` debe salir distinto de 0 sin escribir nada si no se cumple, con un caso en el ensayo que lo pruebe: restaurar sobre la base sembrada tiene que fallar.

12. **Contradicción en zona sensible.** El plan pide que lo construya «sonnet o Codex» y que confirme Codex desde el 10-dic (plan.md:182-183), pero Codex está sin cuota hasta el 10-dic (plan.md:12). Si construye Codex después del 10-dic, no puede confirmar la misma casa.
    **Corrección:** fijar «construye sonnet; confirma Codex desde el 10-dic».

CRITICA: OBJECIONES
