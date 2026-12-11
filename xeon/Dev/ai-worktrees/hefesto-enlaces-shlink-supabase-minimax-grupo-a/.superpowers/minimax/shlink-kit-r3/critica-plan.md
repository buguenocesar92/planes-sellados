Revisé el plan contra `scripts/backup.py`, `tests/stubs/docker`, `tests/backup_restore.bats`, `scripts/common.py`, `scripts/restore.py`, `deploy/compose.yaml`, `scripts/coolify-check.sh`, `tests/deploy.bats` y los documentos. El diagnóstico coincide con el código: la precondición está en `backup.py:77-82`, el `start` incondicional en `:142-143`, la rama `psql` del stub en `:157-158` y `start)` en `:96-98`. La sonda deja en `$resto` la cadena `dbtools --no-psqlrc -Atc SELECT 1`, porque `-f` y `--env-file` de `dc_args`, `--rm`, `--no-deps`, `-T` y `--entrypoint` se consumen en `stub:37-39`. Así que la aserción `== "dbtools "*` es correcta. La consulta de `restore.py:77` no contiene `SELECT 1`. El rojo esperado de 6 `not ok` y 2 `ok` también cuadra con HEAD.

## Objeciones

1. **La tarea final usa Docker real aunque el plan lo prohíbe.** `tests/deploy.bats:21` ejecuta `scripts/coolify-check.sh`, que en `:75` llama a `docker compose … config` con el binario real; `deploy.bats:4-6` no carga el ayudante a propósito. El plan dice «Sin Docker real» y no trae `## Docker permitido`. Con el bloqueo de Docker del constructor, la verificación final puede fallar por el entorno y no por el código, o empujar al constructor a rodear el bloqueo.
   **Corrección:** quitar `tests/deploy.bats` del comando de la tarea final, porque este cambio no lo afecta:
   `env -C $W bash $S/verificar.sh shlink-kit-r3 final 'bats tests/backup_restore.bats tests/coolify_check_binds.bats tests/tls_destino.bats'`.
   Si se quiere conservar, añadir `## Docker permitido` limitado a `docker compose config` (sin daemon, sin `run`/`up`).

2. **El documento del Paso 5 no coincide con el código del Paso 4.** El texto nuevo de `docs/operacion.md` dice «Detiene app, si estaba corriendo», pero el Paso 4 deja `dc("stop", servicio)` sin condición (`backup.py:96`) y «nada más cambia». El test «no enciende app si estaba detenido» pasa aunque se llame a `stop` (crea `docker-stub-state`), así que nada detecta la discrepancia.
   **Corrección:** mantener el `stop` sin condición, porque es inocuo y cubre que `app` arranque entre el `ps` y el volcado, y reescribir esa oración del Paso 5 como: «Detiene app para pausar escrituras (si ya estaba detenida, sigue detenida), hace pg_dump de public (custom, sin propietarios/ACL) y, solo si app estaba corriendo o reiniciándose, la vuelve a encender incluso ante fallo.»

3. **Una aserción no prueba nada y el recorte del diagnóstico queda sin test.** `[[ "$output" != *"clave-sintetica-de-prueba"* ]]` en el test de la base caída pasa siempre: el stub nunca imprime la clave y el código no lee `.env` en ese camino. El recorte `[-500:]` del Paso 4 tampoco tiene test.
   **Corrección:** en la rama `STUB_DB_DOWN=1` del stub, imprimir antes del mensaje actual una línea con un marcador seguida de más de 500 caracteres de relleno:
   `printf 'MARCADOR-INICIO-%0600d\n' 0 >&2`
   En el test, reemplazar la aserción de la clave por `[[ "$output" != *"MARCADOR-INICIO-"* ]]` y mantener `*"connection to server"*`. Si no, eliminar la aserción y su comentario para no aparentar una cobertura que no existe.

4. **Falta el mismo defecto en la restauración en `## Fuera de alcance`.** `restore.py:79` devuelve `""` si `psql` falla, y `restore.py:185` trata `""` como destino vacío y sigue restaurando. Es la misma falla abierta de «la base no responde» que este plan cierra en el respaldo.
   **Corrección:** añadir en `## Fuera de alcance`: «`restore.py:cuenta_tablas` trata un `psql` fallido como esquema vacío (`:79`, `:185`); debe fallar cerrado con código 5: slug `shlink-restore-sonda`.»

5. **Riesgo no verificado: un consumidor externo de `"requiere": ["app"]`.** El diagnóstico descarta `scripts/kit.json:9-11` porque no lo lee nada de este repo. Pero `docs/CONTRATO-RESPALDO.md:4-5` dice que el respaldo lo orquesta `hefesto-monitor-uptime-kuma`. Si ese orquestador lee `requiere`, seguirá exigiendo `app` encendido y el objetivo de respaldar con `app` detenido no se cumpliría de punta a punta.
   **Corrección:** añadir al diagnóstico la verificación (`git grep -n requiere` en `hefesto-monitor-uptime-kuma`) o declarar en `## Fuera de alcance` que el orquestador externo no se revisó.

CRITICA: OBJECIONES
