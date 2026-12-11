Ya revisé el plan contra el código. Encontré un defecto que bloquea la Tarea 1 y varias objeciones menores.

## Objeciones

1. **El test nuevo de `check_backup` (Tarea 1, paso 6) se bloquea siempre, o pasa sin comprobar lo que dice.**
   - Con un "directorio de respaldo vacío", `scripts/check_backup.py:41-43` sale con **código 2** (faltan `COMPLETED` y `manifest.json`) antes de llegar a la firma. Como el plan dice "si devuelve otro código… PARA y reporta", el constructor se detiene siempre.
   - Aunque el fixture traiga `COMPLETED` y `manifest.json`, el código 5 puede salir por otra causa:
     - `exigir_firma` pide `envoltura.backup_id` (`scripts/respaldo_firma.py:328-331`).
     - Luego `almacen()` exige `RESPALDO_FIRMA_DIR`; si falta, también sale con **5** (`:206-210`). Ese 5 viene del almacén, no de la clave, así que el test pasaría aunque `material_publico()` estuviera roto.
     - Sin el archivo `<id>.envol.json` sale con 6 (`:275-277`).
     - `material_publico()` solo se evalúa en `:293`, después de leer una firma en base64 válida.
   - **Corrección:** dejar el fixture escrito en el plan:
     - `mkdir -p "$d" "$a"; touch "$d/COMPLETED"`
     - `printf '{"backup_id":"x","envoltura":{"backup_id":"x"}}' > "$d/manifest.json"`
     - `printf '{"firma":"AAAA"}' > "$a/x.envol.json"`
     - `run env RESPALDO_FIRMA_CLAVE_PUBLICA="$pub" RESPALDO_FIRMA_DIR="$a" python3 "$RAIZ/scripts/check_backup.py" "$d"`
     - Aserciones: `[ "$status" -eq 5 ]`, `[[ "$output" == *"clave publica fijada esta vacia"* ]]` y `[[ "$output" != *Traceback* ]]`. La aserción del mensaje es la que ata el 5 a la clave.
     - `$d` y `$a` deben ser carpetas hermanas, no una dentro de otra, por `:271`.

2. **Las listas de la Tarea 1 no cuadran.** El paso 6 añade un 5.º test a `tests/firma_permisos.bats`, pero los "Tests de aceptación" listan solo `ok 1…ok 4` y la "Verificación" no lo menciona.
   - **Corrección:** agregar `ok 5 sin clave publica real check_backup sale con codigo 5 y sin traza`.
   - Declararlo test de caracterización (verde desde el inicio, exento de `--rojo`) y pedir una prueba de que detecta fallos: con `RESPALDO_FIRMA_DIR` sin definir debe fallar la aserción del mensaje.

3. **PyYAML en CI no está garantizado.** El caso `el catalogo es YAML valido` supone que PyYAML "viene en la imagen ubuntu-24.04". El workflow no lo instala (`.github/workflows/ci.yml:33` solo instala `age bats`) y nadie lo comprobó.
   - **Corrección:** en la Tarea 3, añadir `python3-yaml` a la línea `apt-get install` de `ci.yml:33`, y aclarar que eso es una excepción explícita a "No toques el resto del diff".

4. **La Tarea 1, paso 1 es ambigua:** "Revisa `git diff .gitignore` antes de comparar" no dice qué esperar.
   - **Corrección:** dar el criterio exacto: `git diff .gitignore` añade solo `__pycache__/` y `*.pyc` (hoy en `.gitignore:10-11`). Si hay otra cosa, `bloqueo.md`.

5. **Falta el test de la Tarea 1, paso 5.** `scripts/respaldo_firma.py:28` y `tests/firma_permisos.bats:4` cambian la referencia, pero ningún `--rojo` lo registra antes de editar. El `! grep -rn "CONTRATO-RESPALDO"` del paso 6 solo corre en verde.
   - **Corrección:** antes del paso 5, `verificar.sh rclone-kit-r2 1 --rojo '! grep -rn "CONTRATO-RESPALDO" scripts tests certs'`.

6. **La documentación promete algo que el código no cumple.** La Tarea 2, paso 4 dice que la clave pública en `certs/respaldo-firma.pub` es la "única vía de producción". Pero `scripts/respaldo_firma.py:81-83` acepta `RESPALDO_FIRMA_CLAVE_PUBLICA` en cualquier entorno: quien controle el entorno del cron puede cambiar la clave de confianza.
   - **Corrección:** en `deploy/README.md`, escribir "la clave versionada es la de producción; el host **no** debe definir la variable de override (ver `certs/README.md`)", sin nombrarla, porque el test lo exige.
   - Añadir a `pendientes:` de `catalogo.yaml`: "rechazar el override de la clave pública fuera de pruebas".

7. **El test del README puede pasar sin que haya instrucciones.** El paso 4 de la Tarea 2 pide nombrar `RESPALDO_FIRMA_LLAVE`, pero no prohíbe poner rutas concretas de la clave privada. El test solo comprueba que el nombre aparece, así que pasaría con la variable nombrada y sin pasos reales.
   - **Corrección:** exigir que `deploy/README.md` cite `certs/README.md`: `run grep -q 'certs/README.md' "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`.
   - Prohibir un `genpkey` copiado: `run grep -q genpkey "$RAIZ/deploy/README.md"`; `[ "$status" -ne 0 ]`. Así se evita reabrir la ventana de permisos que se acaba de cerrar en el `.pub`.

8. **El paso 9 de la Tarea final puede fallar por artefactos no ignorados.** `.gitignore` no ignora `backups/`, y `scripts/backup.py:120` escribe en `ROOT/backups/` si no recibe argumento. Si alguna prueba o ensayo manual corre `backup.py` sin destino, el árbol queda sucio.
   - **Corrección:** indicar que, si `git status --porcelain` muestra algo, el constructor lo reporta en `bloqueo.md` y **no** lo borra ni lo commitea.

CRITICA: OBJECIONES
