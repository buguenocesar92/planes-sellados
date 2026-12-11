# BRIEF openproject-kit

Repo real: `~/ai-worktrees/kit-openproject-contrato` (rama `feature/minimax-kit-contrato-ensayo`, base 6940fc0 = guard TLS canónico + contrato firmado del carril hermano). La ruta del encargo (`~/Dev/personal/mvp/...`) NO es repo git: está anotado, no se trabaja ahí.

NO reescribir `scripts/tls_destino.sh` (c075b94c…), `scripts/verificar_base_de_datos.sh` (64e11e5d…), `scripts/estado-coolify.sh` (46dbfa08…). Verificar con `git show HEAD:<ruta> | sha256sum` en cada tarea. Su puerta es `scripts/preflight.sh` (este kit NO tiene comprobador de Coolify).

Tarea 1: la puerta es el preflight. `tests/puerta_rota.py` pasa a apuntar a `scripts/preflight.sh` (modos `guard_falla` / `guard_ausente`); los dos tests de `tests/tls_destino.bats` (hoy en ROJO por `coolify-check.sh` inexistente) pasan al preflight y exigen código ≠ 0 SIN `Preflight OK`. Nuevo `tests/stubs/guard_falla.sh`. Añadir `.superpowers/` al `.gitignore`. Verde: 31/31.

Tarea 2: mitad de runtime de `scripts/preflight.sh` (antes de cualquier conexión): (1) `PGSSLMODE` declarado y exportado, sin él aborta (quitar el default `${PGSSLMODE:-verify-full}`); (2) `HOST_EFECTIVO=${PGHOSTADDR:-$PGHOST}` y `NOMBRE_CERT=${PGHOST:-$HOST_EFECTIVO}` → 6.ª argc del guard; (3) rechazo de overrides POR VARIABLE con las fronteras de su formato (conninfo: espacios; URI: autoridad + query) nombrando la variable, nunca su valor; (4) CA saneada con frescura: borrar antes, referencia `-nt`, y `export PGSSLROOTCERT` a la saneada; (5) `Preflight OK` sigue al final. Nuevo `tests/preflight_runtime.bats` (8 casos).

Tarea 3: el respaldo no queda en claro. `receptor_age()` acepta también `AGE_RECIPIENTE`. `backup.sh` ABORTA con código 5 sin receptor (sin crear el directorio) y cifra por pipe: `database.dump.age` y `assets.tar.gz.age` (el texto plano nunca toca disco). `check_backup.py` rechaza pieza en claro con código 4. `tests/ayudante.bash` fabrica las piezas cifradas.

Tarea 4: la restauración. `respaldo_contrato.py` gana `extraer_adjuntos()`: validar TODO el tar antes de escribir, solo miembros regulares (nada symlink/hardlink/device/FIFO), rechazar nombres absolutos, con `/` o `\`, `.`, `..` o vacíos, y crear cada miembro relativo al fd del destino. `restore.sh`: verifica la firma ANTES de descifrar, descifra a temporal (sin `AGE_IDENTITY_FILE` → 5), puerta de destino vacío ATADA a la base (`psql --dbname=$PGDATABASE`, la misma que recibe `pg_restore`; si la cuenta falla, error, nunca "0 tablas"; ocupada → 5), `pg_restore --exit-on-error --no-owner --no-acl --use-list=... --dbname=$PGDATABASE`, adjuntos planos, informe y auditoría al final.

Tarea 5: la receta que sí despliega. `deploy/compose.yaml` y `deploy/compose.supabase.yaml` = COPIA byte a byte de los composes de la raíz (el `include: ../compose.yaml` de hoy NO renderiza) + test `cmp`. Las 6 imágenes fijadas por digest en los 4 composes. `catalogo.yaml` al formato del portal (id, software.licencia.spdx, receta, variables, documentacion, despliegue, respaldo, secretos, datos_personales). Nuevos `tests/deploy.bats` y `tests/catalogo.bats`.

Tarea 6: estado real de despliegue verificado HOY con el verificador canónico (SOLO LECTURA, peer WireGuard `contabo`): 0 aplicaciones → no dado de alta (código 3). Fecha y cómo en `catalogo.yaml` y `docs/COOLIFY.md`. Nuevo `tests/estado_coolify.bats`.

Tarea 7: `tests/ensayo-restauracion.sh`: ensayo REAL con Docker (línea base desde la IMAGEN, datos sintéticos, backup cifrado, destruir origen, restaurar en destino nuevo y vacío, el contenido vuelve, destino ocupado → 5). 77 si falta algo. Documentar en `catalogo.yaml` y `deploy/README.md` qué se probó y qué no.

Fuera de alcance: reescribir el guard TLS, desplegar, push/PR/merge, migrar Supabase, tocar CI, versionar claves privadas.

Cada tarea: rojo con `verificar.sh`, luego verde, commit local en español con el porqué y SIN atribución a IA.
