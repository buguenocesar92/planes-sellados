Ya revisé el plan, la revisión anterior, el código y verificacion.txt. Ahora cierro el veredicto.

## Revisión ronda 3: hedgedoc-kit

**Estado de los ítems de la revisión 2:**

| # | Estado |
|---|---|
| 1 `--dbname=postgres` | **Corregido.** `scripts/restore.py:92-97` toma la base de `${PGDATABASE:?…}` del servicio `dbtools`, que sigue a `DB_NAME`. El test `tests/backup_restore.bats:306-333` falló en rojo (`verificacion.txt:565-571`) y pasa en verde. El ensayo real restaura en `mvp_actas` y comprueba `restored_rows=1` (`verificacion.txt:714`). |
| 2 `rm -rf` sobre una ruta arbitraria | **Corregido.** `tests/ensayo_restauracion.sh:23-31`: no acepta argumentos (sale con 64), el directorio sale de `mktemp -d` y solo se borra `"$TMP"`. |
| 3 Comandos Docker fuera del alcance | **Corregido.** Ya no hay `docker network ls/inspect` ni `docker volume rm`. La subred se elige probando la creación del proyecto efímero (`:179-191`). |
| 4 Cierre sin comprobar contenedores | **Corregido.** `:311-314` comprueba `ps -aq` y los volúmenes con la etiqueta del proyecto. |
| 5 Preflight de `deploy/README.md` | **Corregido.** `deploy/README.md:13-18` usa el `.env.example` de la raíz, como pide el plan. |
| 6 Fecha del catálogo | **Retiro el ítem.** El ensayo corrió el 2026-12-10 (`verificacion.txt:666`). Poner 2026-12-08 en `prueba:` sería afirmar un ensayo en una fecha en que no ocurrió, y eso choca con «no se inventa» del propio plan (`plan.md:908`). El contenido coincide con el criterio de aceptación: 0 aplicaciones, proyecto hefesto id 2 y supabase running:healthy. |
| 7 `coolify-check.sh` | **Retiro el ítem.** Con solo `COMPOSE_FILES=("deploy/compose.yaml")`, las variables se extraerían de un fichero que solo tiene `include:`, el render fallaría por `DB_PASSWORD`/`SESSION_SECRET` requeridos y el criterio (5) del plan sería imposible de cumplir. Los cambios (`:21,55-56,74,85,174`) son el mínimo necesario. El criterio (4) se cumple: los binds resuelven a `<raíz>/ops` y `<raíz>/certs` (`verificacion.txt:225-226`). |
| 8 Contenido del ensayo | **Corregido.** `:229` tiene el `CREATE TABLE` exacto con `creado`. `:232-236` usa la ruta anidada `<uuid>/<uuid>/acta.txt`, y `:290-292` además comprueba que `creado` vuelve. |
| 9 Evidencia | **Parcial.** `py_compile` (`verificacion.txt:627-628`) y el diff vacío de `respaldo_contrato.py` (`:629-630`) ya están. Los 31 tests de la Tarea 3 son correctos: el plan contó mal (26+1 en `backup_restore` y 3+1 en `plantilla_entorno`). En la Tarea 1 hay 11 fallos en rojo en vez de 13 porque el stub de `age` ya existía, y lo acepto. Sigue faltando el rojo de la Tarea 3 (ítem 1). |

**Seguridad:** no encontré inyección, SSRF, IDOR ni secretos en el diff. `CLAVE_DB` sale de `openssl rand -hex`. El `.env` del ensayo tiene modo 600 y no se imprime. Los temporales del descifrado se crean con `TemporaryDirectory` y se borran al salir. Los escáneres no dan hallazgos altos ni medios (`verificacion.txt:779,785`).

**CAMBIOS:**

1. [REPETIDO] `.superpowers/minimax/hedgedoc-kit/verificacion.txt`: sigue sin haber fase roja de la Tarea 3 (`plan.md:763`). Corrección: en un worktree temporal en `5f06f0b` (el commit anterior a la Tarea 3), con `tests/backup_restore.bats` y `tests/plantilla_entorno.bats` copiados desde HEAD, correr `bash $S/verificar.sh hedgedoc-kit 3 --rojo 'bats tests/backup_restore.bats tests/plantilla_entorno.bats -f "usan la receta de despliegue|declaran COMPOSE_PROJECT_NAME"'`. Deben fallar los 2 tests y quedar registrado `exit≠0`. Después hay que borrar el worktree temporal.

2. `verificacion.txt`: faltan las verificaciones extra de la Tarea 4 (`plan.md:883`). Corrección: registrar con `verificar.sh hedgedoc-kit 4` el comando `shellcheck -S warning -x tests/ensayo_restauracion.sh`, que debe terminar sin avisos y con código 0. Registrar también el render del overlay con la misma plantilla que la CI (`.github/workflows/ci.yml:97-103`: `.env.example` con marcadores, `COMPOSE_PROJECT_NAME=receta` y `ENSAYO_CERTS=$PWD/certs`) y `docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml -f tests/ensayo.compose.yaml config --quiet`, que debe dar código 0. Si shellcheck da avisos, hay que corregirlos en `tests/ensayo_restauracion.sh` y volver a correr `bats tests/ensayo_script.bats`.

VEREDICTO: CAMBIOS
