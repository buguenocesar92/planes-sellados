Revisé el plan sellado, el diff completo, los cuatro commits y `verificacion.txt`, incluido el tramo que el resumen recortó.

**Lo que cumple el plan:**
- **Ensayo real (punto 2):** está la ejecución en `verificacion.txt`. Sale 0 y sus líneas aparecen en el orden pedido: `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=1 (files)` y `OK: …`. El primer intento falló por solaparse con la red de otro carril. Esa salida no se ocultó y el arreglo (`elegir_subnet`) solo mira las redes, no toca ninguna ajena. La limpieza con `trap limpiar EXIT` usa `down -v` y `rm -f -v` y queda limitada al proyecto del ensayo.
- **Coolify (punto 5):** el script parsea la URL con `urllib.parse`, rechaza `http://` a un host que no sea de loopback con salida 6, pasa el token por `--config` en un archivo 0600 y no sigue redirecciones. En modo SSH envía un script fijo y la URL viaja como dato. La consulta real dio `0 aplicaciones / no dado de alta`, igual que lo que dicen `catalogo.yaml` y `deploy/README.md`.
- **Catálogo, VALIDACION.txt y la verificación final:** las seis verificaciones finales salen 0, gitleaks no encuentra fugas y no queda nada sin commitear.

**CAMBIOS**

1. **`verificacion.txt` (tarea 2): falta el paso rojo.** Solo hay bloques `tarea=2 rojo=0`. El plan (Paso 2.1) exige el rojo de `bats tests/coolify-estado.bats` con el script ausente. Sin él no hay prueba de que los 4 tests detecten la falta de `scripts/estado-coolify.sh`.
   - Corrección: `bash $S/verificar.sh pretix-kit 2 --rojo 'mv scripts/estado-coolify.sh /tmp/eco.$$ && { bats tests/coolify-estado.bats; rc=$?; mv /tmp/eco.$$ scripts/estado-coolify.sh; exit $rc; }'`. Debe salir con `not ok` en los 4 tests y el archivo debe quedar restaurado.

2. **`verificacion.txt` (tarea 1, primer bloque): el «rojo» no fue rojo.** La salida da `ok 1..4` y `exit=0`. Los tests pasaron porque la implementación ya estaba en el árbol, así que no prueba que `tests/ensayo-ruta.bats` falle sin las marcas nuevas.
   - Corrección: correr `--rojo` contra el `respaldo_real.sh` anterior. Por ejemplo, `bash $S/verificar.sh pretix-kit 1 --rojo 'cp tests/e2e/respaldo_real.sh /tmp/rr.$$ && git show 09d77a8:tests/e2e/respaldo_real.sh > tests/e2e/respaldo_real.sh && { bats tests/ensayo-ruta.bats; rc=$?; cp /tmp/rr.$$ tests/e2e/respaldo_real.sh; exit $rc; }'`. Debe dar `not ok` en las marcas y en `DB_SSLMODE=disable`, y el working tree debe quedar limpio.

3. **`catalogo.yaml:4` y `tests/deploy.bats:72-74` (commit `51fcf77`): cambio fuera de alcance.** El plan no pide un campo `id:`. La Tarea 3 fija «`bats tests/deploy.bats` → 10 `ok`» y ahora hay 11.
   - Corrección: revertir `51fcf77` (`git revert --no-edit 51fcf77`) y volver a correr `bats tests/deploy.bats` (10 `ok`) y `bats tests/` en la verificación final.
   - Alternativa: si César quiere el `id`, que entre con un plan que lo incluya.

4. **`scripts/estado-coolify.sh:139-151`, `:210-212` y `:186` (script remoto): un token con caracteres de control puede inyectar directivas en el `--config` de curl.**
   - En modo directo se escapan `\` y `"`, pero no los saltos de línea. Un `COOLIFY_TOKEN` con `\n` añade una línea de configuración arbitraria, por ejemplo `output=` o `url=`.
   - En el script remoto (`printf '%s' "$token"`) no se escapa nada.
   - Corrección: después de obtener `TOKEN` (tras la línea 151), rechazarlo con salida 2 si contiene `[[:cntrl:]]`, `"` o `\`. En el script remoto, añadir antes de escribir `$cfg` un `case "$token" in *[[:cntrl:]]*|*\"*|*\\*) echo "estado-coolify: token invalido" >&2; exit 2;; esac`.
   - Test que lo pruebe: un caso en `tests/coolify-estado.bats` con `COOLIFY_TOKEN=$'a\noutput=/tmp/x'` que espere `status -eq 2` y `CURL_ARGS_LOG` vacío.

5. **`scripts/estado-coolify.sh:213-220`: el archivo temporal `cuerpo` queda huérfano cuando curl falla.** En el camino `|| { …; exit 4; }` no se borra, y `limpiar` solo borra `TMP_CONFIG`.
   - Corrección: declarar `CUERPO=""` junto a `TMP_CONFIG`, asignar `CUERPO="$(mktemp)"` y hacer que `limpiar` ejecute también `[ -n "$CUERPO" ] && rm -f "$CUERPO"`.

**Observaciones que no bloquean:**
- `universal-pattern-detector` informa «0 archivos analizados», así que esa verificación no cubre los `.sh` nuevos. Es un límite de la herramienta, no de MiniMax.
- No hay evidencia del criterio «no queda ninguna red, volumen ni contenedor `e2e-eventos-*`». El plan no autoriza `docker ps`/`ls` fuera del ensayo, así que solo descansa en el `trap`, que revisé en el código.
- `subnet_ocupado` compara prefijos con `.` sin escapar y no detecta solapes con subredes más amplias, como `/16`. Si ocurre, Docker falla con un error visible, sin daño silencioso.

VEREDICTO: CAMBIOS
