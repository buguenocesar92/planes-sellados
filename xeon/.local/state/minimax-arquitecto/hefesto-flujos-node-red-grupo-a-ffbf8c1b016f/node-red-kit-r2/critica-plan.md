Revisé el plan contra `scripts/respaldo_firma.py`, `scripts/respaldo_contrato.py:64-69`, `tests/firma_permisos.bats` y `verificar.sh`.

**Lo que se sostiene:**
- `RespaldoError` hereda de `Exception` y no de `OSError` ni de `SystemExit`, y lleva `codigo` (`respaldo_contrato.py:64-69`). Las aserciones `excepcion 5` sirven y el `except OSError` del recorrido no atrapa el `_error` propio.
- El comando del rojo funciona: `verificar.sh` lo corre con `bash -c` desde la raíz del repo (`verificar.sh:112,175`). Si se corre contra HEAD, fallan exactamente los tests 3 y 5, con `0o700` o `NO-FALLO` en el TAP.
- La limpieza literal (2c) deja los tres casos (`fchmod`, `fsync`, `unlink`) en `fds 0` y `limpio` (o con aviso), y el reintento queda en `0o444`.
- El caso `chmod` del test 5 pasa por `mkdir` y luego por `os.rmdir`, y termina en `limpio` con código 5.

**Objeciones:**

1. **El test 4 pasa aunque el código esté mal.** El test fija el directorio del operador en `chmod 0711` (plan:142), que es justo el valor de `PERMISO_ALMACEN`. Si el código hiciera `os.chmod(destino.parent, PERMISO_ALMACEN)` siempre, sin mirar si el directorio ya existía, el modo seguiría en `0o711` y el test pasaría. Es el defecto que este test dice vigilar («protege al operador del nuevo chmod»).
   **Corrección:** en plan:142, `chmod 0750 "$almacen"`; en plan:153, `[ "${lines[-1]}" = "0o750" ]`. Así sigue en verde contra HEAD (`ok 4` del rojo), porque HEAD usa `mkdir(exist_ok=True)` y no hace chmod.

2. **El test 3 no comprueba que un ancestro ya existente quede intacto.** `base` lo crea `mktemp -d` en `0700` y es el padre de `almacen/`. Si el recorrido se equivoca de límite y le aplica chmod a un ancestro que no creó, el test no lo nota (el 4, aun corregido, solo vigila `destino.parent`).
   **Corrección:** agregar `print(oct(destino.parent.parent.parent.stat().st_mode & 0o777))` antes de los tres `print` actuales, y la aserción `[ "${lines[-4]}" = "0o700" ] || { echo "ancestro del operador tocado: ${lines[-4]}"; return 1; }`.

3. **La rama `FileExistsError` no tiene ningún test** (plan:69-71). Es la que exige un directorio real y no un enlace, y la que lanza «no es un directorio» con código 5. Hoy en HEAD un archivo regular en la ruta del almacén produce un traceback sin código (`respaldo_firma.py:220`, `mkdir(exist_ok=True)` lanza `FileExistsError` fuera de todo `try`). El plan especifica ese comportamiento pero ningún test lo verifica.
   **Corrección:** agregar al final del bloque Python del test 5, antes del reintento:
   ```python
   bloqueado = Path(os.environ["ALMACEN"]) / "es-archivo"
   bloqueado.write_text("x")
   try:
       respaldo_firma.guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", bloqueado / "prueba.envol.json")
       print("noesdir NO-FALLO")
   except Exception as e:
       print("noesdir excepcion", getattr(e, "codigo", "sin-codigo"), "nodir" if "no es un directorio" in str(e) else "otro")
   ```
   Agregar también la aserción `[[ "$output" == *"noesdir excepcion 5 nodir"* ]] || { echo "noesdir: $output"; return 1; }`. Para el enlace colgante, agregar un caso igual con `os.symlink(str(base_inexistente), p)` en el lugar del directorio y esperar la misma salida.

4. **El paso 2b es ambiguo con el comentario que ya está en el código.** El comentario de `respaldo_firma.py:227-229` («`fchmod` fija el modo real») queda dentro del `try` del `os.open`, del que el plan saca el `fchmod`. Un implementador literal puede dejarlo ahí, describiendo algo que ya no ocurre en ese lugar.
   **Corrección:** decirlo en 2b de forma explícita: «mover el comentario de las líneas 227-229 encima del `os.fchmod` del bloque 2c; en el `try` del `os.open` no queda ningún comentario sobre `fchmod`».

5. **«Conservando la firma» (plan:59) se puede leer de dos maneras** en un módulo de firmas Ed25519: la firma de la función o la firma criptográfica.
   **Corrección:** escribir «conservando la signatura `guardar_envoltura_firmada(env: dict, firma: bytes, destino: Path) -> Path`, el docstring y el cálculo de `documento`/`cuerpo` (líneas 221-223)». Hoy esas líneas quedan fuera del cuerpo literal y el implementador podría omitirlas.

CRITICA: OBJECIONES
