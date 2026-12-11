Leí el plan entero (587 líneas) y lo contrasté con `backup.py`, `restore.py`, `common.py`, `tests/stubs/docker`, `tests/backup_restore.bats`, los dos borradores, `deploy/compose.yaml`, `ops/tls_destino.sh`, `scripts/kit.json`, `.gitleaks.toml`, `verificar.sh` y los tests de referencia de baserow. El diagnóstico coincide con el código, la lógica invertida de `--rojo` en G3 está bien (`verificar.sh:181-184`) y los conteos (18 tests existentes) cuadran. Encontré estas objeciones:

## Objeciones

1. **El rojo de G3 y el conteo de I5 se contradicen (Tarea 1).** El comando literal de G3 (`plan.md:466`) exige `-eq 25`, pero I5 (`plan.md:553`) sube el total a 26 (18 + 8) sin dar el comando corregido. Si el constructor copia G3 tal cual, con los 8 tests escritos sale «faltan tests» con 0. Con `--rojo`, `verificar.sh` termina en 1 y la tarea queda bloqueada. Si en cambio escribe 7 tests, el rojo pasa y el test de I5 queda fuera.
   **Corrección:** reemplazar el literal de G3 por `test "$(grep -c "@test" tests/backup_restore.bats)" -eq 26 || …`, el resto igual. Quitar «18 + 7 = 25» de `plan.md:467` y de la línea «Conteo» de H9 (`plan.md:524`).

2. **`git commit --only` falla con archivos sin rastrear (Tareas 2–5).** Con una ruta nueva, `git commit --only -- <ruta>` da `pathspec … did not match any file(s) known to git`. Las reglas (`plan.md:44-45`) solo prohíben `git add -A` y no dicen cómo incorporar los archivos nuevos. Los afectados son `tests/ensayo_restauracion.bats`, `scripts/ensayo_restauracion.sh`, `.gitleaks.toml`, `tests/secretos.bats`, `catalogo.yaml`, `tests/catalogo.bats`, `scripts/estado-coolify.sh`, `tests/estado_coolify.bats` y `tests/stubs/coolify/*`.
   **Corrección:** agregar a las reglas: «antes de cada commit, `git -C $W add -- <exactamente las rutas nuevas del commit>`; luego `git -C $W commit --only -m … -- <rutas>`».

3. **La red del ensayo puede pisar redes del host (Tarea 2, seguridad y recursos ajenos).** Si falla el pool por defecto, `crear_red` (`ensayo_restauracion.sh:129-131`) prueba subredes fijas, entre ellas `192.168.0.0/24`. Con `--subnet` explícito, Docker no comprueba choques con las rutas del host, así que puede tapar la LAN o una ruta de VPN. Además C8 no aclara si las etiquetas de compose van en las dos llamadas a `network create`.
   **Corrección:** eliminar el bucle de subredes fijas. Si la red por defecto no se crea, `die "no se pudo crear la red del ensayo"`. Una sola orden: `docker network create --label cl.hefesto.product=hefesto-shlink-ensayo --label com.docker.compose.project=hefesto-shlink-ensayo --label com.docker.compose.network=default "$RED"`. Test estático: el script unido no contiene `--subnet`.

4. **El grep de H2 siempre encuentra algo y se salta consumidores (Tarea 1).** `git grep -n '"requiere"\|kit\[.requiere' -- scripts tests docs` encuentra la propia definición (`scripts/kit.json:9`), así que el constructor concluirá siempre que «algo lo consume». Además no detecta `KIT.get('requiere')` con comillas simples.
   **Corrección:** `git -C $W grep -n -i "requiere" -- scripts tests docs ':!scripts/kit.json'`. Solo si la salida está vacía, `"requiere": []`. Si no, ajustar cada consumidor listado.

5. **El test de H5 deja pasar claves literales (Tarea 2).** `(PASSWORD|CLAVE[A-Z_]*)=["']?[a-z]` no detecta un literal que empiece por mayúscula o dígito (`CLAVE="A1…"`).
   **Corrección:** usar `=["'"'"']?[A-Za-z0-9]`.

6. **El test de secretos impresos no cubre las variables del ensayo (Tarea 3).** Tras H5, las claves del ensayo viven en `$CLAVE` y `$CLAVE_API` (`ensayo_restauracion.sh:45-46`), y la lista de D8 no las incluye. Un `log "… $CLAVE"` pasaría el test.
   **Corrección:** agregar `$CLAVE` y `$CLAVE_API` a la lista de D8, con las mismas reglas de redirección a archivo.

7. **Los tests de gitleaks pueden aprobar en vacío (Tarea 3).** La referencia de baserow (`secretos.bats:52,59`) hace `skip` si no está gitleaks. Al adaptarla, el test pasaría sin escanear en un entorno sin el binario (CI). F5 solo mide la versión local.
   **Corrección:** en `tests/secretos.bats`, si falta `gitleaks`, el test falla con `[ -n "$(command -v gitleaks)" ]`, sin `skip`.

8. **Valor ambiguo en el commit de la Tarea 3.** «(y `.gitignore` si hizo falta)» (`plan.md:133`) deja al constructor decidir el alcance, y ningún paso lo modifica.
   **Corrección:** quitar el paréntesis. El commit va solo sobre `.gitleaks.toml tests/secretos.bats`.

9. **E13 deja la URL en un mensaje que ningún test cubre (Tarea 5).** E13 y H8 quitan `$URL` y `$HOST_SSH` de `:217` y `:231`, pero `validar_url_directa` sigue imprimiendo `La URL $url dejaria el bearer en claro…` (`estado-coolify.sh:139`). Con la URL interna por omisión (`:49`) eso sale en cualquier uso fuera de la evidencia.
   **Corrección:** cambiar `:139` a «La URL de COOLIFY_URL dejaría el bearer en claro…». Test: `COOLIFY_URL=http://10.11.12.13:8000`, con el stub de `ip` sin WireGuard, da `status` 6 y `[[ "$output" != *"10.11.12.13"* ]]`.

CRITICA: OBJECIONES
