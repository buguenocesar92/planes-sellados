Revisé el plan `drawio-kit-r2` contra el código real y no encontré nada que bloquee. Todo es de solo lectura; no edité ni ejecuté nada (las rutas solo las ubiqué, no las corrí).

**Lo que el plan cita y coincide con el código**
- **El agujero existe tal como se describe.** `scripts/restore.py:136` revisa enlaces solo para los cuatro archivos de `CONFIG` (`:33`), que no incluye `.env`. Luego `:97` usa `is_file()`, que con un enlace roto da `False`. En `:113`, `age -o` escribe el `.env` descifrado donde apunte el enlace, y en `:118` `os.chmod` cambia los permisos de ese archivo ajeno.
- **El arreglo de los pasos 3 a 5 cierra el agujero:**
  - `main()` ahora revisa también el `.env`.
  - `restaurar_env` comprueba si el `.env` es un enlace antes del `is_file()`.
  - El archivo se crea con `O_CREAT|O_EXCL|O_NOFOLLOW` y modo 0600. Si ya existe algo con ese nombre (un enlace, un directorio, o un enlace creado entre el chequeo y la escritura), la creación falla y no se sobrescribe.
  - `RespaldoError(mensaje, codigo)` existe con el atributo `codigo` (`scripts/respaldo_contrato.py:41-46`), así que los tests 2 y 3 pueden salir con `sys.exit(e.codigo)`.
- **Los tres tests nuevos parten en rojo por la razón correcta y quedan en verde con el arreglo.** Revisé `tests/ayudante.bash:23`: el secreto de prueba sembrado es `valor-ficticio-no-real`, y `:54-55` exporta `AGE_RECIPIENT`.
- **El rojo de diagnóstico 2c reproduce el kit de prueba sin Docker.** `scripts/backup.py` no llama a `docker`. Los archivos `compose.yaml` y `compose.bootstrap.yaml` existen en la raíz.
- **La regresión e2e no se rompe.** `tests/e2e/respaldo_real.sh:70` restaura a un destino que no existe, y `:44` crea un `.env` normal.
- **Tarea 3:** el test hoy busca `SECRETO_DE_PRUEBA` (`tests/backup_restore.bats:181`), que también aparece en `env.vars`. El cambio a `valor-ficticio-no-real` junto con el chequeo de 0600 lo vuelve un test que sí prueba algo.
- **Tarea 4:**
  - El `.gitleaks.toml` tiene hoy 18 líneas. Reemplazar las líneas 6-18 por las 5 nuevas deja 10, como esperan los criterios.
  - `ci.yml:29` fija gitleaks 8.18.4, así que el nuevo comentario es correcto.
  - `tests/secretos.bats` no depende del texto del comentario.
- **Rutas:** existen `red-team-fuzzer`, `universal-pattern-detector`, `sesion`, `scripts/coolify-check.sh` y `tests/e2e/respaldo_real.sh`.

**Observaciones menores (no exigen cambiar el plan)**
1. En el paso 5, si `os.fdopen` fallara, el descriptor de archivo quedaría abierto. En la práctica no ocurre y no tiene impacto de seguridad.
2. El comentario nuevo de `.gitleaks.toml` deja de advertir que la forma `[[allowlists]]` se ignora sin aviso en 8.18.4. El riesgo es nulo: una excepción ignorada hace que gitleaks detecte más, no menos.

CRITICA: SIN_OBJECIONES
