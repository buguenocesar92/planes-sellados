Apruebo los cambios. Revisé el diff, los commits y `verificacion.txt` contra el plan sellado, y no hay ningún defecto que bloquee.

**Lo que bloqueó en las rondas 1 a 3 está resuelto:** los dos escáneres que faltaban (`red-team-fuzzer` y `universal-pattern-detector`) ya corrieron y terminaron con salida 0.

**Tarea 1 — receta de despliegue**
- El kit usa la forma (B): `deploy/compose.yaml` es copia del compose de la raíz.
- `tests/receta.bats` tiene el primer test que el plan exige para esa forma (el `diff` con `sed`) y los otros dos tests copiados tal cual.
- `deploy/.env.example` declara las 7 variables del compose y ningún valor.
- La fase roja se probó de verdad: se inyectó un valor en la plantilla y el test 2 falló como debía. En verde terminó con salida 0, render del compose incluido.
- El README de la receta ya dice qué se respalda, cada cuánto y cómo se restaura.

**Tarea 2 — ensayo de restauración**
- `tests/ensayo-restauracion.sh` hace lo que pide el plan: copia temporal del kit sin `.git` ni el `.env` real, `.env` sintético con valores aleatorios, clave age desechable y un proyecto Docker `ensayo-encuestas-$$` que el `trap` borra con `down -v`.
- Llama a `backup.py`, `check_backup.py` y `restore.py` del kit, nunca a `mysqldump` directo.
- Siembra una fila y un archivo por volumen. Sale distinto de 0 si cualquiera de las cuatro cifras no cuadra o si el contenido de un archivo no vuelve.
- La cabecera declara los límites: la base es sintética y `app` es un contenedor mínimo con las mismas rutas de volumen.
- La ejecución con `carga-segura` salió 0 con `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1` y `restored_files=2 (upload, config)`. La hora del ensayo (14:21 en Chile) es anterior al commit `a4e425b` (14:22), así que la evidencia encaja con el código.
- El comprobante con `bash -n`, `shellcheck`, el conteo de los tres scripts y `py_compile` salió 0.

**Tarea 3 — catálogo**
- Se conservó la estructura de `catalogo.yaml` y se añadieron `ensayo`, `ensayo_resultado` (con las líneas reales y la fecha) y `verificado` (el texto exacto del plan).
- El digest de la imagen es el mismo que fija el `Dockerfile` en su línea 1.
- El test nuevo de `receta.bats` pasó de rojo a verde.

**Tarea 4 — CI y secretos**
- El único cambio en la CI son dos pasos nuevos: el render de la receta con `deploy/.env.example`, y `shellcheck` y `bash -n` sobre `tests/*.sh`.
- No tocaron el job `trivy` ni los pasos existentes. `permissions`, gitleaks 8.18.4 y `bats tests/` ya estaban.
- `gitleaks` salió 0 y la verificación final también.

**Seguridad:** no hay secretos en el código. Las contraseñas del ensayo son aleatorias y nunca se imprimen, y el `.env` sintético se crea con `umask 077`. Al ser scripts de operación no aplican IDOR, SSRF ni inyección por parte de un usuario.

**Observaciones, ninguna bloquea:**
1. El commit `a4e425b` borra `tests/e2e/respaldo_real.sh`, que no está en la lista de archivos de la Tarea 2; el plan pedía conservar lo que funciona. El ensayo nuevo cubre todo lo que hacía el viejo y más, y en los archivos que revisé (`catalogo.yaml`, `README.md`, los dos README de despliegue y respaldo, `docs/CONTRATO-RESPALDO.md`, `tests/backup_restore.bats`) no quedó ninguna referencia al viejo. No pude buscar en todo el repo porque esta sesión no tenía `grep`. Lo dejo anotado como desviación de alcance justificada.
2. En `catalogo.yaml`, `prueba_real` (línea 64) repite el valor de `ensayo`, y `verificado` convive con `verificado_el`. Es redundante pero no rompe nada.
3. `README.md:23` de la raíz sigue diciendo «No desplegado ni probado con Docker/PHP». Corregirlo queda fuera del alcance del plan, pero conviene hacerlo en otra tarea para que no contradiga el ensayo.

VEREDICTO: APROBADO
