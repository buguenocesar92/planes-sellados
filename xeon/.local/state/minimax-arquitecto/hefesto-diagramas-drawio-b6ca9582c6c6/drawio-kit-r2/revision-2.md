MiniMax implementó lo que pedía el plan `drawio-kit-r2`, sin desvíos, y no hay nada que corregir.

**Tarea 0/1 (precondiciones y contrato).** `verificacion.txt` registra `precondiciones-ok` y `contrato-canonico`, ambos con exit 0. El diff no toca `docs/CONTRATO-RESPALDO.md`. El commit `628224f` es trabajo ajeno aceptado según el plan.

**Tarea 2 (el `.env` ya no se escribe a través de un enlace simbólico).**
- `scripts/restore.py:150`: `main()` ahora revisa también el `.env` con `CONFIG + ['.env']`. `CONFIG` es una lista (`:33`), así que la suma es válida.
- `scripts/restore.py:97-99`: el rechazo del enlace va antes del `is_file()`, con código 5.
- `scripts/restore.py:116-132`: `age` descifra a memoria, sin `-o`. El archivo se crea con `os.open(O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, 0o600)`. Si aparece un `.env` existente, salta `FileExistsError` con el mensaje «existe y no es un archivo regular». Si la escritura falla, se borra el archivo a medias. Ya no hay `os.chmod` ni `'-o'`. El código coincide con el del plan.
- Los tres tests nuevos (`tests/backup_restore.bats:171-233`) coinciden con los del plan, con el Python en la columna 0.
- Los rojos son legítimos:
  - En el rojo 2b, el test 1 falla en `status -eq 5` (antes salía 0) y el test 2 también. El test 3 falla en el `grep` del mensaje: daba 5, pero por el error de `age`, no por la guarda nueva. Es justo el rojo que el plan anticipaba.
  - El rojo 2c sale con exit 1, porque el archivo de fuera aparecía.
- El verde da 18/18 sin skips. `py_compile` y `ruff --isolated` quedan limpios.
- El cambio deliberado de comportamiento está declarado en el plan: un `.env` enlazado, aunque apunte a un archivo válido, ahora aborta con 5. No lo cuento como regresión.

**Tarea 3 (test del `.env` restaurado).** El test busca ahora el valor descifrado `valor-ficticio-no-real` (antes buscaba el nombre de la variable) y comprueba los permisos 0600 con `stat -c %a`. Pasa sin `os.chmod`.

**Tarea 4 (comentario de `.gitleaks.toml`).** Las 13 líneas de comentario se reemplazaron por las 5 exactas del plan. El archivo queda en 10 líneas, sin ninguna sección `[allowlist]` añadida, y el comentario ya no dice que la haya. `tests/secretos.bats` está en verde y gitleaks da `no leaks found`.

**Tarea final.**
- Árbol limpio.
- `bats tests/` da 28/28 sin skips.
- El e2e reporta `archivos_restaurados_identicos=5`, 401 sin credenciales, 200 con credenciales y `OK`.
- Los escáneres no reportan hallazgos altos ni medios. Hay un aviso BAJO de complejidad en `restaurar_env`: no bloquea, y el plan ya justificó que no amerita un patrón de diseño.
- `coolify-check` da OK.

**Alcance y commits.** El diff solo toca `scripts/restore.py`, `tests/backup_restore.bats` y `.gitleaks.toml`. Son 3 commits, uno por tarea, con los mensajes literales del plan y sin atribución a IA.

**Seguridad.** El secreto descifrado solo vive en memoria del proceso y no llega a logs. Ya no hay escritura a través de un enlace ni la ventana en que el archivo quedaba con permisos 0644. No hay secretos en el código.

VEREDICTO: APROBADO
