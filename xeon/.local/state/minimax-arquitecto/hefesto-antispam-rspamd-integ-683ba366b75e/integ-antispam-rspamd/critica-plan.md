Ya revisé el plan contra el código real del kit. Estas son las objeciones:

1. **Tarea 1: el test «solo nombres» falla con el archivo actual, y el placeholder rompe la verificación.** `deploy/.env.example:2-10` trae valores que no son secretos (`RSPAMD_MILTER_PORT=11332`, `CLAMAV_MEMSIZE=2g`, `TZ=UTC`…). El segundo test (`plan.md:103-106`) falla aunque el plan diga «completar, no reescribir». Si se vacían los valores, la verificación pone `__PLACEHOLDER__`, y ese texto no sirve como puerto (`"127.0.0.1:${RSPAMD_MILTER_PORT}:11332"`, `compose.yaml:103-108`) ni como límite de memoria (`mem_limit: ${CLAMAV_MEMSIZE}`, `compose.yaml:164`). Entonces `docker compose config` sale distinto de 0 aunque la receta esté bien. Además, la CI (`ci.yml:25`) renderiza con `deploy/.env.example` tal cual.
   **Corrección:** en este kit se conservan los valores no secretos. El segundo test pasa a rechazar solo valores en nombres sensibles: `run grep -nE '^[[:space:]]*[A-Za-z_]*(PASSWORD|SECRET|TOKEN|KEY|PASS)[A-Za-z0-9_]*=[^[:space:]]' "$RAIZ/deploy/.env.example"; [ "$status" -eq 1 ]`. La verificación queda en `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config -q`, igual que la CI. Se elimina todo lo de `TMP_ENV`/`__PLACEHOLDER__`.

2. **Tarea 2: el ensayo pide filas y tablas, pero este kit no tiene base SQL.** `scripts/backup.py:9` declara `DATABASE="redis"` y solo empaqueta un directorio staging (`--source-dir`, `respaldo_contrato.py:47-53`). Las salidas `seeded_rows`/`tables_after_drop`/`restored_rows` (`plan.md:138-140`) no corresponden a nada real. El constructor inventaría una tabla o un significado. Lo de TLS, CA y rol también sobra.
   **Corrección:** el ensayo se escribe para Redis y archivos:
   - Levantar `docker run -d --name ensayo-redis-$$ -v ensayo-redis-data-$$:/data redis:8.10.2 redis-server --save 60 1`.
   - `SET ensayo:testigo 1` y luego `SAVE`.
   - Crear un volumen `ensayo-rspamd-data-$$` con un archivo testigo.
   - Copiar los dos volúmenes a `staging/redis/dump.rdb` y `staging/rspamd/`.
   - Correr `backup.py`, `check_backup.py` y `restore.py`.
   - `FLUSHALL` + `SAVE` y vaciar los volúmenes.
   - Detener Redis, copiar el `dump.rdb` restaurado al volumen, arrancar y hacer `GET`.
   - Imprimir exactamente `seeded_keys=1`, `keys_after_flush=0`, `restored_keys=1` y `restored_files=2 (rspamd-data redis-data)`.

   Las dos verificaciones de `plan.md:143-145` y el `ensayo_resultado` de la Tarea 3 buscan esas cadenas. Se elimina el párrafo de TLS, CA y rol.

3. **Tarea 2: el compose del kit no sirve para el ensayo.** `compose.yaml:41,75,139` fija `container_name: hefesto-rspamd-redis`, `hefesto-rspamd` y `hefesto-rspamd-clamav`. Con `docker compose -p ensayo-$$ up` chocaría con contenedores reales o de otras sesiones e incumpliría la regla del prefijo `ensayo-` (`plan.md:77`).
   **Corrección:** añadir «prohibido `docker compose up` en el ensayo; solo `docker run`/`docker volume create` con nombres `ensayo-*-$$`, sin `-p` ni puertos publicados».

4. **Tarea 2, seguridad: hay un defecto real del contrato que el ensayo, tal como está, no ve.** Las claves privadas DKIM viven en `/var/lib/rspamd/dkim/<dominio>.<selector>.key` (`config/local.d/dkim_signing.conf:24-27`). `respaldo_contrato.py:71-73,100-103` marca `*.key` como secreto en claro (código 4). Con datos reales, `check_backup.py` y `restore.py` fallan, o la clave DKIM viaja sin cifrar si alguien relaja el filtro. Si el ensayo siembra un archivo inocuo, pasa y oculta el problema.
   **Corrección:** el ensayo siembra también `rspamd/dkim/ejemplo.cl.dkim.key` (desechable, `openssl genpkey -algorithm RSA`). El plan debe decidir de forma explícita entre:
   - (a) cifrar con age los archivos `*.key` dentro de `backup.py` (clave desechable en el ensayo; esto sería la «corrección mínima» que autoriza `plan.md:124`), o
   - (b) dejar el ensayo fallando con código 4 y declararlo bloqueo.

   Prohibido añadir excepciones a `_secret` o filtrar la clave para pasar. Recomiendo (a).

5. **Tarea 2: hay dos sistemas de respaldo desconectados y el plan no lo dice.** El camino que documenta el operador es `scripts/backup-rspamd.sh`/`restore-rspamd.sh`. Exigen root y usan su propio formato `.tar.gz` + `CHECKSUMS.sha256` + `ARCHIVO.txt` (`backup-rspamd.sh:82,110-112`), no `manifest.json`. Ningún script lleva los volúmenes al staging que espera `backup.py` (`deploy/README.md:26-27`). Probar `backup.py` no prueba lo que se correría en producción.
   **Corrección:** declarar en `## Fuera de alcance` y en `deploy/README.md` que el puente volúmenes → staging lo hace hoy el ensayo y no un script de producción, y dejarlo como pendiente reportado. Otra opción es una tarea explícita para que `backup-rspamd.sh` invoque `backup.py` sobre su `$DESTINO`. No dejar que el constructor lo decida.

6. **Tarea 3: chocan claves del catálogo y el test no prueba lo que dice.** `catalogo.yaml:3-6` ya trae `estado: pendiente_despliegue`, `url: null`, `recipe:` y `coolify:`. Con «añade lo que falte» quedarían `recipe:` y `receta:` duplicados, y dos `estado:` contradictorios (`pendiente_despliegue` arriba, `no-desplegado` bajo `despliegue`). Además, los greps `'estado:'`/`'url:'`/`'licencia'` (`plan.md:158`) ya pasan con el archivo actual o con un comentario, así que el test pasaría sin bloque `despliegue`.
   **Corrección:**
   - Indicar exactamente qué hacer: añadir `software:`, `licencia:`, `receta: deploy/compose.yaml` (conservando `recipe:`), `respaldo:` y `despliegue:` con `estado`, `url` y `verificado`. Mantener `estado`/`coolify` de primer nivel sin cambios, o decidir cuál prevalece.
   - Reescribir el test con indentación: `grep -qE '^  estado: no-desplegado' && grep -qE '^  url: null' && grep -qE '^  ensayo_resultado: ".*restored_keys=1'`, o con `python3 -c 'import yaml…'` si PyYAML está instalado (verificarlo).
   - Tomar las licencias de `LICENCIAS.md` del repo. Redis 8 tiene licencia triple RSALv2/SSPLv1/AGPLv3, no BSD, y debe escribirse así o como `NO VERIFICADO`.

7. **Tarea 4: un paso que no corresponde y el único hueco real sin precisar.** `ci.yml` ya tiene `permissions: contents: read` (`:8-9`), gitleaks 8.18.4 (`:22`), el render de la receta (`:25`) y `bats tests/` (`:30`). Lo único que falta es shellcheck y `bash -n` sobre `tests/*.sh`. La línea `:29` solo cubre `scripts`. «No toques el job `trivy`» se refiere a un job que no existe.
   **Corrección:** «el único cambio en `ci.yml:29` es añadir `find tests -name '*.sh' -print0 | xargs -0 -r shellcheck -S warning -x` y `for f in tests/*.sh; do bash -n "$f"; done`». Quitar la mención a `trivy`. Ojo: `bats tests/` en la CI ejecutará `receta.bats`, así que la objeción 1 tiene que estar resuelta antes o la CI queda en rojo.

8. **Las verificaciones de las Tareas 1, 3 y final no detectan una receta rota.** `bats tests/receta.bats` no comprueba que `config -q` resuelva el `include` relativo (`deploy/compose.yaml:1-2`), y la verificación final solo corre `bats` + `py_compile`.
   **Corrección:** la verificación final suma `bats tests/` (incluye `backup_restore.bats`) y `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config -q`.

9. **`.gitleaks.toml` queda ambiguo.** «Solo con `[allowlist]` si hace falta» (`plan.md:171`) deja al constructor decidir qué silenciar, lo que contradice `plan.md:181-182`.
   **Corrección:** «si `gitleaks detect` marca algo, detenerse y reportar la ruta y la regla (sin el valor); prohibido crear `.gitleaks.toml` para pasar».

10. **`VALIDACION.txt`, contradicción menor.** El diagnóstico lo da como FALTA (`plan.md:28`), la Tarea 2 dice «si existe» y la crítica de la plantilla lo cuenta como incorporado.
    **Corrección:** decidir de forma explícita: crearlo con fecha, comando y las cuatro líneas reales del ensayo, o quitarlo del plan.

CRITICA: OBJECIONES
