He contrastado el plan con el código del kit. Tiene ocho defectos serios y tres menores. El más grave es que el ensayo podría escribir en un volumen Docker real o borrarlo.

1. **El ensayo puede tocar o borrar un volumen real (seguridad, bloqueante).** En `compose.yaml:48-50` el nombre del volumen sale de `name: ${VOLUME_PREFIX:-hefesto-boveda}-data`. Ese nombre fijo no depende del nombre del proyecto Compose. La regla "nombre con `ensayo-` y `$$`" (plan:69) no lo cubre. Si el `.env` sintético no fija `VOLUME_PREFIX`, el ensayo escribe en `hefesto-boveda-data`. Un `down -v` en el `trap` borraría ese volumen real del host.
   **Corrección:** el `.env` sintético fija `COMPOSE_PROJECT_NAME=ensayo-boveda-$$` y `VOLUME_PREFIX=ensayo-boveda-$$`. Al arrancar, el ensayo aborta si existe un volumen con ese nombre. El `trap` borra solo con `docker volume rm "ensayo-boveda-$$-data"`, nunca con un nombre derivado sin prefijo.

2. **La Tarea 2 usa una plantilla genérica que no corresponde al kit.** Habla de "base efímera en contenedor propio", TLS/CA, `verify-full` y rol de base (plan:124-127). Este kit usa SQLite dentro del volumen `/data` (`compose.yaml:9`), sin servicio de base. Además, la salida "si la app no crea su base, la base es sintética" (plan:132) es inválida aquí. `scripts/archive_check.py:24` exige la tabla `users` de Vaultwarden, así que una base sintética hace fallar `backup.py` y `check_backup.py`.
   **Corrección:** borrar esos puntos de la Tarea 2 y escribir la secuencia concreta:
   - `up -d app` y esperar a que el healthcheck esté `healthy`, para que Vaultwarden migre su esquema.
   - `stop app`.
   - Sembrar la tabla `ensayo_testigo` con 1 fila y el archivo `/data/ensayo-testigo.txt` (contenido aleatorio, se guarda su sha256).
   - `start app`, porque `backup.py:34` exige la app en marcha.
   - `python3 scripts/backup.py` y `python3 scripts/check_backup.py <dir>`.
   - `stop app` y borrar el volumen del punto 1 (vaciar la tabla no basta: `restore.py:46-50` exige el volumen vacío).
   - `tables_after_drop` = número de tablas de un `db.sqlite3` inexistente = 0.
   - `restore.py <dir> --confirmar CONFIRMAR_RESTAURACION`.
   - Contar la fila y comparar el sha256 del archivo.

3. **No dice con qué herramienta se lee y escribe en SQLite.** La imagen `vaultwarden/server` no trae, hasta donde sé, la CLI `sqlite3`. El implementador va a improvisar, y el plan prohíbe atajos (plan:128-129).
   **Corrección:** fijarlo así:
   - Extraer `db.sqlite3` con `docker compose run --rm --no-deps -T --user 0 --entrypoint tar app -czf - -C /data db.sqlite3`.
   - Leerlo y escribirlo con `python3 -I` y el módulo `sqlite3` del host, que ya usa `archive_check.py:3`.
   - Devolverlo con el mismo `tar -x` y la app parada.

4. **Hay un defecto real del contrato que el plan no nombra.** `check_archive` lanza `ValueError` (`archive_check.py:10,15,17,23,24`). `ejecutar()` solo captura `RespaldoError` (`respaldo_contrato.py:305-311`). Una base corrupta o sin `users` produce entonces un traceback con salida 1 ("uso"), no 2 ("integridad"). Eso contradice el contrato del propio plan (plan:120) y `check_backup.py:4-5`. Lo mismo pasa en `restore.py:36`.
   **Corrección:** añadirlo a la Tarea 2 como corrección mínima: en `check_backup.py` y `restore.py`, envolver `check_archive` y traducir `ValueError`/`tarfile.TarError` a `RespaldoError(..., 2)`. Llevarlo con un test rojo nuevo en `tests/backup_restore.bats`: un `db.sqlite3` sin tabla `users` debe dar `status -eq 2`.

5. **La prueba de "clave incorrecta" es inaplicable y queda ambigua.** "Restaurar con clave incorrecta falla" (plan:190) no aplica: solo `env.age` va cifrado (`respaldo_contrato.py:113`) y `restore.py` nunca lo descifra. Además, `data.tar.gz`, que guarda las claves de firma `rsa_key*` y la bóveda, sale sin cifrar (`backup.py:41-43`).
   **Corrección:** reemplazar la frase por esto:
   - Con `AGE_RECIPIENT` exportado desde una clave desechable de `age-keygen` en el tmp, el ensayo comprueba que existe `env.age` y que el manifiesto trae `env_cifrado: true`.
   - `age -d` con otra identidad desechable debe fallar con salida distinta de 0.
   - `grep` del valor sintético del `.env` sobre todo el respaldo debe salir 1.
   - En `deploy/README.md` y en `catalogo.yaml` (`respaldo.nota`), declarar que `data.tar.gz` contiene las claves de firma en claro y debe cifrarse antes de salir del VPS.

6. **La receta y los scripts de respaldo no comparten proyecto Compose.** Con la forma (A), desplegar con `docker compose -f deploy/compose.yaml` crea el proyecto `deploy`. `backup.py:34` y `restore.py:41` llaman a `docker compose` desde la raíz (proyecto = nombre del directorio raíz), no ven la app y fallan con "app no esta activa". El volumen se comparte por `name:`, pero el contenedor no.
   **Corrección:** exigir en la Tarea 1 que `deploy/.env.example` declare `COMPOSE_PROJECT_NAME=`. `deploy/README.md` debe indicar que respaldar y restaurar usan el mismo `COMPOSE_PROJECT_NAME` en el `.env` de la raíz. El ensayo ya lo fija (punto 1).

7. **Las verificaciones no cubren la suite existente.** Si la Tarea 2 toca `scripts/*.py`, puede romper `tests/backup_restore.bats` (por ejemplo `:57`, que espera 2). La verificación de la Tarea 4 y la final solo corren `tests/receta.bats` (plan:155, 165), aunque la CI corre `bats tests/` (`ci.yml:98`).
   **Corrección:** cambiar la verificación de las Tareas 2 y 3 y la final por `bats tests/ && python3 -m py_compile scripts/*.py`.

8. **La verificación de la Tarea 2 no comprueba las líneas que exige.** "La salida contiene `seeded_rows=1`…" (plan:136) no lo verifica nadie. `verificar.sh` guarda solo el código de salida, y un script que sale 0 sin imprimir nada pasaría. El conteo `grep -c … -ge 3` (plan:137) también pasa con comentarios.
   **Corrección:** usar `out="$(/home/cesar/bin/carga-segura ensayo-hefesto-boveda-vaultwarden-sqlite -- bash tests/ensayo-restauracion.sh)" && printf '%s\n' "$out" && grep -qx 'seeded_rows=1' <<<"$out" && grep -qx 'tables_after_drop=0' <<<"$out" && grep -qx 'restored_rows=1' <<<"$out" && grep -qxE 'restored_files=1 \(.+\)' <<<"$out"`. Y en el chequeo estático, exigir llamadas reales con `grep -cE '^[^#]*python3 [^#]*scripts/(backup|check_backup|restore)\.py'`.

9. **El ensayo no prueba que la bóveda restaurada arranque.** Hoy termina con `restored_rows=1`. `restore.py:58` dice "arrancar app; realizar aceptación", y `check_backup.py:26` admite que falta la prueba funcional.
   **Corrección:** después de restaurar, `up -d app`, esperar `healthy` (con tiempo límite de 180 s) y luego imprimir `app_healthy=1`. Añadir esa línea al grep del punto 8.

10. **El test del catálogo es débil (Tarea 3, plan:149-153).** Patrones como `'licencia'`, `'estado:'` o `'url:'` se cumplen en cualquier lugar del archivo, y `ensayo_resultado` puede quedar sin los datos reales.
    **Corrección:** exigir:
    - `grep -qE 'ensayo_resultado:.*restored_rows=1' "$RAIZ/catalogo.yaml"`;
    - `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' "$RAIZ/catalogo.yaml"`;
    - que la licencia no esté vacía: `grep -qE 'licencia:[[:space:]]*[^[:space:]]'`.

    La licencia upstream debe verificarse en el repo de Vaultwarden (es AGPL-3.0, pero que lo confirme el implementador).

11. **Detalles menores:**
    - La regex de "solo nombres" (plan:96) deja pasar `VAR= valor`, con espacio tras `=`. Usar `'^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*=[[:space:]]*[^[:space:]]'`.
    - `deploy/README.md` debe indicar que `compose.smtp.yaml` es un overlay opcional (exige `SMTP_*` con `:?`) y que `compose.bootstrap.yaml` abre registros y publica `127.0.0.1:8091`: nunca en producción.
    - La verificación de la Tarea 1 con `include` depende de que `--env-file` llegue al archivo incluido. Debe correr sin ningún `.env` en la raíz del worktree; si falla, renderizar en un directorio temporal como hace `ci.yml:59-64`.

CRITICA: OBJECIONES
