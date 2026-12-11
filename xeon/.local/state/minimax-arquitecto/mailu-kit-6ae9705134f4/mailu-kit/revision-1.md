## Revisión de mailu-kit, ronda 1: hacen falta cambios

Lo principal está hecho: la receta en `deploy/`, el contrato en Python con cifrado age obligatorio, el ensayo real que da `seeded_rows=1 … restored_files=7`, el catálogo, la CI y gitleaks limpio. Los registros de `verificacion.txt` cuadran con el diff. Quedan defectos de corrección en la restauración y en el ensayo, un test de aceptación sin hacer y desvíos respecto del plan.

1. **`scripts/restore.py:109-115`: la validación de los tar se mezcla con la escritura.** Cada tar se valida justo antes de extraerlo. Si el último volumen (`webmail`) trae un symlink, los seis anteriores ya quedaron escritos: el destino queda a medias y ocupado, y un reintento sale con 5. El plan pide validar los miembros «antes de escribir».
   - **Corrección:** dos pasadas. En la primera, `age -d` por flujo hacia `tarfile.open(fileobj=…, mode="r|gz")` valida los 7 sin escribir nada. En la segunda, `age -d` por flujo hacia `tar -x` en el contenedor. Así además el correo de los vecinos no queda descifrado en `/tmp`, que es lo que pasa ahora con el `TemporaryDirectory`.
   - **Test nuevo:** un symlink en `webmail.tar.gz.age` da código 2 y `STUB_EXTRACT_DIR` queda vacío.

2. **`scripts/restore.py:67`: un tar corrupto o vacío termina en traceback.** La propia `verificacion.txt` muestra `tarfile.ReadError: empty file`. El código de salida es 1 y el aborto no queda auditado, porque `restore.py:127-133` solo captura `RespaldoError`.
   - **Corrección:** envolver `tarfile.TarError`, `EOFError` y `OSError` en `RespaldoError(..., 2)`.
   - **Test:** un `.tar.gz.age` con un tar vacío, con el sha256 actualizado, da 2 y deja la línea `abortado` en el log.

3. **`scripts/kit_mailu.py:102-105` (`listado_destino`) no comprueba el código de salida.** Si `dc run` falla (imagen ausente, compose inválido, red), la salida llega vacía y el destino se da por vacío. La comprobación falla abierta.
   - **Corrección:** si `proc.returncode != 0`, devolver `None`. En `restore.py:53`, abortar con 5 cuando el listado sea `None`.
   - **Test:** el stub hace fallar el `run` de `ls` y la restauración sale con 5.

4. **`scripts/kit_mailu.py:58-65`: sin `COMPOSE_PROJECT_NAME` el proyecto cae a `"mailu"`.** Pero `docker compose` con `--project-directory deploy` usa el nombre `deploy`. Resultado: `backup.py:72` comprueba `mailu_*` (que pueden ser de otro despliegue) mientras `dc run … tar` empaqueta `deploy_*`, que se crean vacíos. Es un respaldo vacío y silencioso. El plan declara esa variable **obligatoria**.
   - **Corrección:** `nombre_proyecto()` lanza `RespaldoError(…, 5)` si falta o está vacía en el `.env`. Hay que quitar `PROYECTO_POR_DEFECTO` y el atajo por `HEFESTO_COMPOSE_PROJECT`.
   - **Test:** `.env` sin `COMPOSE_PROJECT_NAME` hace que `backup.py` salga con 5 sin crear la carpeta.

5. **`scripts/restore.py:127-131`: `restore.py` sin `--confirmar` escribe `logs/restore.log`.** El `except` llama a `auditar()` también con código 3 (y en `--dry-run` cuando falla el check). El plan dice «sin `--confirmar` … no escribe nada (código 3)». El test `backup_restore.bats:134-142` solo mira `restore-report.json`, por eso no lo detecta.
   - **Corrección:** auditar solo cuando el modo es `confirmado`, es decir, después de `opciones_restore`.
   - **Test:** añadir `[ ! -d "$KIT/logs" ]` a ese test.

6. **Falta el test 13b del plan: `restore` rechaza un tar con un nodo de dispositivo (código 2).** `backup_restore.bats` solo tiene el caso del symlink (líneas 199-240).
   - **Corrección:** añadir el mismo test con `info.type = tarfile.CHRTYPE`. Conviene uno más con `LNKTYPE` (hard link) y otro con `FIFOTYPE`.

7. **`tests/ensayo-restauracion.sh:290-293`: `tables_after_drop=0` está fijado en el código, no medido.** `quitar_resto` acaba de borrar el volumen, así que la rama `if docker volume inspect` nunca entra y siempre se imprime 0.
   - **Corrección:** después de `quitar_resto`, crear el volumen `data` vacío y contar las tablas sin crear el fichero. Por ejemplo, en `admin`: `test -e /data/main.db && sqlite3 "file:/data/main.db?mode=ro" … || echo 0`, o en Python con `uri=True` y `mode=ro` sobre `sqlite_master`. Imprimir el valor medido.

8. **`tests/ensayo-restauracion.sh:193-197`: si el ensayo falla, el `trap` no borra los recursos Docker.** `limpiar` retorna sin llamar a `quitar_resto`, y el plan exige que el `trap` borre siempre volúmenes, redes y contenedores `ensayo-mailu-$$*`.
   - **Prueba en `verificacion.txt`:** las subredes avanzan 103 → 104 → 105 → 106 entre las corridas fallidas, señal de que las redes de los PID 1461119, 1480819 y 1529306 siguieron ocupando su segmento.
   - **Corrección:** llamar siempre a `quitar_resto` y conservar solo el directorio del sandbox cuando hay fallo.
   - **Limpieza:** hay que avisar a César de que quedaron recursos `ensayo-mailu-{1461119,1480819,1529306}_*` para borrarlos a mano (solo esos nombres).

9. **`scripts/check_backup.py:27-28`: solo se rechazan los 7 `.tar.gz` con nombre fijo.** Un `otro.tar.gz` o un `.tar` en claro termina con 2 (por cobertura), no con 4. El plan dice «rechaza cualquier `.tar.gz` en claro».
   - **Corrección:** en el check, recorrer el árbol y dar 4 ante cualquier `*.tar`, `*.tar.gz` o `*.tgz` en claro.
   - **Test:** `extra.tar.gz` dentro del respaldo da 4.

10. **`scripts/backup.py:85-87`: no se comprueba el resultado de `dc("stop", servicio)`.** Si la parada falla, el respaldo sigue sin ventana de coherencia y aun así sale `completed`.
    - **Corrección:** si `returncode != 0`, lanzar `RespaldoError("No se pudo detener …", 5)`. El `finally` relevanta los ya detenidos.

11. **La Tarea 4 se verificó con otro comando.** `verificacion.txt` registra `COOLIFY_SSH_HOST=contabo COOLIFY_URL=http://10.77.0.1:8000 bash scripts/estado-coolify.sh`. El plan pedía `bash scripts/estado-coolify.sh` sin variables. El cambio no está justificado ni en el plan ni en `VALIDACION.txt`.
    - **Corrección:** dejar escrito en `VALIDACION.txt` por qué el comando por defecto no aplica (el panel no tiene TLS en loopback local) y que el reproducible es el de SSH. Mejor aún, que `estado-coolify.sh` lea esos valores de un fichero de configuración local no versionado, de modo que el comando del plan funcione tal cual.

12. **`catalogo.yaml:226-232` y `docs/COOLIFY.md:9-10` publican topología interna.** Aparecen `contabo` y `http://10.77.0.1:8000`, y `catalogo.yaml` lo consume el portal.
    - **Corrección:** usar marcadores (`COOLIFY_SSH_HOST=<host-con-vpn> COOLIFY_URL=http://<ip-interna>:8000`).

13. **`catalogo.yaml:188-208`: algunas licencias SPDX parecen incorrectas o faltan, según lo que recuerdo; no lo comprobé contra las fuentes.**
    - Rspamd figura como `MIT`; hasta donde sé es `Apache-2.0`.
    - Dovecot figura como `GPL-2.0-or-later`; creo que es `LGPL-2.1-only AND MIT`.
    - No aparecen Postfix (`IPL-1.0 OR EPL-2.0`), nginx (`BSD-2-Clause`) ni Unbound (`BSD-3-Clause`), que van en las imágenes de Mailu.
    - **Corrección:** confirmar cada licencia en el `COPYING`/`LICENSE` del proyecto y alinear `LICENCIAS.md`.

14. **Falta la prueba de dos copias que el plan exige «byte a byte».**
    - `scripts/respaldo_contrato.py`, frente al de `hefesto-wiki-bookstack-mariadb`.
    - `scripts/estado-coolify.sh`, frente al de `hefesto-crm-dolibarr-mariadb`, con solo `KIT` cambiado.

    No puedo leer esos repos desde aquí. **Corrección:** anexar con `verificar.sh` un `cmp` contra `git show HEAD:…` para el primero y un `diff` que muestre una única línea distinta para el segundo.

**Otras observaciones**
- `tests/compose.ensayo.yaml` y el gancho `HEFESTO_COMPOSE_EXTRA` en `scripts/kit_mailu.py:30` quedan fuera de la lista de archivos de la Tarea 3. Los acepto porque el commit lo justifica: el host agotó sus pools de direcciones y el plan prohíbe tocar `compose.yaml`.
- El ensayo corre `backup.py` con `HEFESTO_SIN_PARAR=1`, así que la ruta real de stop/start solo la prueba el stub.

VEREDICTO: CAMBIOS
