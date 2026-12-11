Revisé el plan contra el código. La mayoría de las afirmaciones se sostienen:

- `coolify-check.sh:220` llama a `violaciones_montajes`, que no está definida.
- `puerta_rota.py:34-35` solo reescribe `SCRIPT_DIR`.
- `ayudante.bash:5` mete `tests/stubs` en el `PATH`.
- Los cinco rechazos de destino de `estado-coolify.sh:78-276` ocurren antes de que se lea el token (`:280-291`).
- Las expresiones `sed` de las mutaciones calzan con `:429` y `:433`.
- La línea tolerada de skip está en `gitleaks_allowlist.bats:127`.
- `compose.yaml` no tiene `env_file`, así que el render con el Docker real no depende de un `.env` local.
- bats exporta `BATS_TEST_TMPDIR` (`/usr/libexec/bats-core/bats-exec-test:77`).

Quedan estas objeciones:

1. **Tarea 4: los rojos por mutación pueden pasar sin que la mutación se aplique.** El plan dice: «Una mutación que no cambia nada no pasa por rojo: el `grep` previo lo impide». Es al revés. Con `--rojo`, salir distinto de 0 cuenta como rojo correcto. Si el `sed` no cambia nada, el `grep` de control falla y el comando sale 1. `verificar.sh` lo registra como rojo válido sin haber corrido bats sobre una copia mutada.
   - **Corrección:** que el control falle con salida 0. Ejemplo para la mutación 1:
     `m=$(mktemp) && sed "…" scripts/estado-coolify.sh > "$m" && { grep -q "curl -q -sS --config \"\$CONF\"" "$m" && { echo MUTACION_NO_APLICADA; rm -f "$m"; exit 0; }; ESTADO_COOLIFY="$m" bats tests/estado_coolify.bats; rc=$?; rm -f "$m"; exit $rc; }`
   - Para la mutación 2, lo mismo con `! grep -q "CODIGO\" == 9\*" "$m" && { echo MUTACION_NO_APLICADA; …; exit 0; }`.
   - Hay que corregir también la frase de la línea 326.

2. **Tarea 3, Rojo A: la evidencia no muestra la causa, aunque el plan dice que sí.**
   - Las aserciones nuevas de `tls_destino.bats:274-298` son `[[ "$output" == … ]]` sin `echo "$output"`. bats no imprime `$output` de `run` sin `--print-output-on-failure`.
   - Así, el `--rojo` de `bats tests/tls_destino.bats` pasa con cualquier fallo, también con un 3b mal hecho («compose no pudo renderizar»). El plan pide distinguir eso pero no lo verifica.
   - **Corrección:** después de los dos `--rojo` del paso 4, agregar estos verdes de diagnóstico:
     `verificar.sh integracion-r2 3 'bash -c "bats --print-output-on-failure tests/tls_destino.bats 2>&1 | grep -q \"violaciones_montajes: orden no encontrada\""'`
     y lo mismo para `tests/coolify_base_datos.bats`.
   - Además, en el paso 3 agregar `|| { echo "$output"; return 1; }` a las dos aserciones nuevas.

3. **Tarea 4: el umbral `-ge 10` deja omitir un caso.** El plan especifica 11 tests, pero el verde acepta 10. El constructor podría saltarse uno de los rechazos de destino y quedar en verde.
   - **Corrección:** usar `test $(bats --count tests/estado_coolify.bats) -ge 11` en el comando de verificación y cambiar «al menos 10» por «al menos 11» en los tests de aceptación.

4. **Tarea 4: no dice cómo llegan `STUB_CURL_CODIGO` y `STUB_CURL_CUERPO` al stub.** El `setup` solo describe el `export` de `COOLIFY_*` y de `TOK`. Si el constructor asigna `STUB_CURL_CODIGO=302` sin `export`, el stub no la ve y devuelve 200. El caso 302 fallaría por una razón equivocada o, peor, el constructor «ajustaría» el test.
   - **Corrección:** fijar la forma `run env STUB_CURL_CODIGO=302 bash "$ESTADO"`, o `export` dentro del `@test`, en los casos 200 con cuerpo, 302 y búsqueda `hefesto`.

5. **Tarea 4: los casos que exigen «`curl.argv` no existe» no comprueban que el stub esté en uso.** Si el stub queda mal instalado (no ejecutable o fuera del `PATH`), el script llamaría al `curl` real. Hoy solo lo detecta el caso 200 por la línea `-q`.
   - **Corrección:** agregar en `setup`, después de crear los stubs, `[ "$(command -v curl)" = "$BATS_TEST_TMPDIR/bin/curl" ]` y `[ "$(command -v ssh)" = "$BATS_TEST_TMPDIR/bin/ssh" ]`. Así ningún caso negativo pasa sin stub.

6. **Tarea 3, paso 7: falta un test de que la trap no rompe el código de salida.** Hoy solo se prueba el camino verde. `trap 'rm -f -- "$tmp"' EXIT` conserva el código, pero ningún test lo fija en un camino de fallo.
   - **Corrección:** en «el comprobador no deja su .env temporal», agregar también un caso con la copia `verificador_falla` de `puerta_rota.py`, con `TMPDIR` propio. Debe exigir `status -ne 0` y que no quede ningún `coolify-check.*` en ese directorio.

CRITICA: OBJECIONES
