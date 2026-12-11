La implementación cumple el plan sellado. No encontré nada que requiera cambios.

**Lo que cambió en `scripts/respaldo_firma.py`**

- **Constantes:** se agregaron `PERMISO_ENVOLTURA = 0o444`, `PERMISO_ALMACEN = 0o711` y `PERMISO_TEMPORAL = 0o600`. Los `os.chmod(…, PERMISO_TEMPORAL)` de `firmar_bytes` y `verificar_bytes` se mantienen, como pide el paso 3.
- **Creación del almacén (`guardar_envoltura_firmada`):** el código sigue el paso 2a al pie de la letra.
  - Recorre los directorios de arriba hacia abajo y salta los que ya existen. Crea cada uno sin `exist_ok` ni `parents`.
  - Solo cambia el modo de los directorios que crea este proceso. Si ese cambio de modo falla, borra el directorio y relanza el error.
  - Si en la ruta aparece un archivo o un enlace, devuelve el error «no es un directorio» con código 5. Los errores del sistema se convierten en «no es escribible» con código 5.
  - El comentario que explica por qué `is_dir()` sigue enlaces está presente.
  - `_error` devuelve un `ErrorFirma` o un `RespaldoError`, que no son `OSError`. Por eso el `except OSError` exterior no se traga el error propio.
- **Apertura del archivo:** `os.open` ya no lleva el `fchmod` adentro, y el comentario se movió sobre el `fchmod` del bloque c.
- **Limpieza ante fallos:** es literal la del plan. Cierra el archivo o el descriptor según el caso, nunca los dos, y borra el archivo creado. Si no lo puede borrar, avisa en el mensaje que quedó un archivo incompleto.

**Tests (`tests/firma_permisos.bats`)**

- Los tests 1 y 2, el `setup` y el `teardown` se conservan. El test 3 viejo, que solo hacía grep, ya no está.
- Los tres tests nuevos son idénticos a los del plan. Prueban el comportamiento de verdad: umask 077, un directorio del operador en 0750, fallos simulados de `fchmod`, `fsync`, `unlink` y `chmod`, conteo de descriptores abiertos, la rama «no es un directorio» y que el reintento funcione.

**Verificaciones (`verificacion.txt`), contrastadas con el código**

- **Rojo:** registrado sin `--rojo`, como pide el plan, y con `exit=0`. Fallan el test 3 (`almacen padre: 0o700`) y el 5 (`fchmod NO-FALLO`, `fsync existe`). El 4 pasa y el 1 y el 2 están bien. La salida coincide con lo que haría el código anterior al cambio.
- **Verde:** `bats tests/firma_permisos.bats tests/respaldo.bats` da 20 de 20 `ok`, con el test 1 en `skip`.
- **Final:** `bats tests` da 79 de 79. `py_compile`, `ruff --select F`, gitleaks, `red-team-fuzzer` y `universal-pattern-detector` salen todos con 0. El detector solo reporta hallazgos BAJO de estilo y tamaño.

**Alcance y seguridad**

- El commit `0a1ad8f` toca solo los dos archivos permitidos y lleva el mensaje literal del plan. El working tree está limpio.
- No hay secretos ni Docker.
- El cambio reduce riesgos: `O_NOFOLLOW` se mantiene y un enlace en la ruta del almacén se rechaza. El modo 0711 deja atravesar el almacén sin listar los `backup_id`.

VEREDICTO: APROBADO
