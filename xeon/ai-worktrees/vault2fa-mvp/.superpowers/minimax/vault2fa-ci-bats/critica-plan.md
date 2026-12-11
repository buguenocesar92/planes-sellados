Ya revisé el plan contra el código. El arreglo es correcto y los tests detectan de verdad el defecto. Tengo dos observaciones menores, pero ninguna bloquea.

**Lo que comprobé**

1. **El diagnóstico se sostiene.** El paso de `.github/workflows/ci.yml:50` añade bats a `$GITHUB_PATH` y la línea `:51` lo llama por su nombre dentro del mismo paso. La `line 7` del log coincide con `:51`: es la séptima línea del bloque `run:`, contando desde `set -euo pipefail` en `:45`. El arreglo usa `"$RUNNER_TEMP/bats/bin/bats"`, que es la ruta que crea `install.sh "$RUNNER_TEMP/bats"` en `:49`. Los pasos siguientes siguen funcionando porque `test:bats` es `bats tests` (`package.json:12`) y ahí la ruta de `$GITHUB_PATH` ya está en el PATH.

2. **El primer test nuevo, simulado a mano sobre el `ci.yml` actual:**
   - El regex del `echo` captura `$RUNNER_TEMP/bats/bin`.
   - La línea `name: bats 1.13.0` queda fuera porque la revisión empieza en la línea `run:`.
   - Las apariciones de `bats` dentro de rutas (`/bats-core`, `/bats"`, `/bats/bin`) quedan excluidas porque van precedidas de `/`.
   - Detecta `bats --version` en `:51` con la línea actual y deja de detectarlo con el arreglo.
   - Si alguien borra la línea de `$GITHUB_PATH`, el test cae por `assertGreater`, así que no puede pasar sin comprobar nada.

3. **El segundo test:** el regex sobre `install.sh` captura `$RUNNER_TEMP/bats`. `re.escape` escapa `$` y `"`, de modo que la línea esperada solo coincide después del arreglo. El rojo da `FAILED (failures=2)`, porque los tests actuales de `tests/test_ci.py:32-84` no dependen de `:51`.

4. **Los comandos de verificación cuadran con `verificar.sh`:**
   - Con `--rojo`, el script sale 0 cuando el comando falla (`verificar.sh:181-184`). El rojo del plan sale 1 solo si aparece exactamente `FAILED (failures=2)`, así que un error al pegar el bloque no cuenta como rojo.
   - La salida de error se mezcla con la normal (`:175`), así que `tee /dev/stderr` también queda registrado en la evidencia.
   - El chequeo de `skipped` con `pipefail` no da un falso verde.

5. **La mutación es correcta.** En la copia temporal, `RAIZ` se calcula desde `__file__` (`tests/test_ci.py:14`), así que el test lee el `ci.yml` modificado y no el del repo. En el `sed`, `\$` es un `$` literal y el `$` final es el ancla de fin de línea. Además, el `grep -qx` confirma que la mutación se aplicó antes de exigir `FAIL:` y `FAILED (failures=1)`.

6. **Lo que se commitea queda limpio.** `.superpowers/` está en `.gitignore:12`, así que `verificacion.txt` y `reporte.md` no ensucian el chequeo final de `git status --porcelain --untracked-files=no`.

7. **Seguridad:** no hay riesgo nuevo. No hay entrada externa, `permissions` sigue en `contents: read` y la fijación por sha de bats, shellcheck y gitleaks no cambia.

**Observaciones menores (no bloquean)**

- En el paso (d) dice «copiar el script a `reporte.md`» sin aclarar si se añade al final o se sobrescribe. Lo más probable es que el archivo no exista todavía en este slug nuevo, así que no hay daño. Si se quiere evitar la duda: «añadir al final de `reporte.md` (`>>`) el contenido del script dentro de un bloque ```bash».
- La línea del comentario en el bloque de `test_ci.py` que corresponde a la línea 61 del plan mide unos 106 caracteres. `ruff` con su configuración por defecto (no hay `pyproject.toml` ni `ruff.toml`) no revisa la longitud de línea (E501), así que `ruff check` sale 0.

CRITICA: SIN_OBJECIONES
