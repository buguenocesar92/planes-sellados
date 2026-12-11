Revisé el plan, el diff desde `67ef0c8`, el log, el reporte de r2 y la verificación de MiniMax. Apruebo: no encontré nada que corregir.

**Tarea 1 (`tests/ensayo-restauracion.sh`, commit `ebb2303`)** cumple el plan punto por punto:
- **Arranque y limpieza:** `RUT_RECEPTOR`/`DV_RECEPTOR` están definidos. Quedó una sola línea `trap 'limpiar' EXIT`, justo después de `preflight`, y luego viene el `rm -rf "$SANDBOX"` con su comentario. También está la guarda de `logs/` y `restore-report.json`.
- **Shellcheck:** `FALLO` ya no aparece y `AGE_RECIPIENT` se asigna y se exporta en dos líneas.
- **Setup, `web` y `caddy`:** `up -d --wait` para las dependencias, `setup.log` con la comprobación del `Listo`, `web` y `caddy` arriba con `--wait --no-deps`, y la comprobación del `AVISO` del respaldo.
- **SQL:** es literal al plan. Inserta solo en `billing_receptor` y `billing_dteemitido`, con `codigo=33`. Comprueba el DTE en el origen y que vuelve al destino.
- **Destino ocupado:** marca la base y el logo restaurado antes de relanzar, y después comprueba que siguen intactos. El paso 9 exige que existan los dos archivos, el `"operacion": "restore"` y que no aparezca ninguno de los dos RUT.
- **Alcance:** no se tocó nada fuera de lo pedido. Los otros dos archivos del diff son los commits de r2 (`9cf4edc`, `f39c668`), dentro de lo que se esperaba.

**Commits de r2:** el test del RUT genera los archivos con las mismas llamadas que el contrato, compara contra una lista blanca y revisa por `ast` las llamadas reales de `restore.py`. El test del checker usa un archivo marca, así que prueba que el verificador se llama de verdad y no solo que el checker falla.

**Verificación (dato de MiniMax, contrastado con el diff y los scripts):**
- **Pruebas en rojo:** `shellcheck` y el comando de búsqueda de textos salieron 1 antes de editar, como pedía el plan. Después, la versión en verde salió 0.
- **Guarda de `preflight`:** muere con el mensaje «de otra corrida» y no deja `.env`.
- **Ensayo real:** salió 0 sobre el código commiteado (el `git diff --quiet HEAD` previo pasó) y muestra todas las líneas que exige el plan.
- **Mutaciones:** las tres hacen caer su test. Comparé los scripts con los de `libredte-kit-r2/reporte.md`: salen 0 solo cuando aparece `not ok 1`, así que el resultado cuadra.
- **Tarea final:** bats 69/69 sin tests saltados, gitleaks limpio, red-team sin hallazgos y el detector de patrones solo con hallazgos bajos de refactor en archivos fuera de alcance. El árbol de trabajo está limpio y el ensayo corrió sobre el mismo código que el estado final.

**Seguridad:** todos los datos son sintéticos y los valores del SQL son constantes del propio script, sin entrada externa. No hay secretos en el código.

Una observación que no bloquea: la línea final del ensayo sale con el prefijo doble `[ensayo] [ensayo] OK`. Ya pasaba antes de r3 y está fuera de alcance.

VEREDICTO: APROBADO
