## Plan 2: desplegar-smoke-argv

**12. ALTA: la revisión 2 está bien, pero no basta. El test vacío de `tests/islas-tablero-rol.bats:304` se produjo porque el test no comprueba por qué falla.**
- **Evidencia:**
  - Confirmado en HEAD `e614eb1`: el caso de 21 elementos lleva `…<<<"$CALIFY")])}"`, así que el `-e` es JSON y YAML inválido y Ansible falla al parsear.
  - El plan (plan.md:207) estaba bien; el error lo metió el constructor.
  - El bucle (líneas 297-307) solo exige `status -ne 0`, así que cualquier error de parseo o una excepción de Jinja pasa el test.
  - Ese caso es el único que prueba el `length <= 20` de `tablero-validar.yml`.
- **Corrección:**
  1. Quitar el `)` de la línea 304.
  2. En el cuerpo del bucle, agregar `[[ "$output" == *"lista argv de 1 a 20 palabras"* ]] || { echo "sin el fail_msg: $caso"; echo "$output"; false; }` (es el texto real de `fail_msg` en `tablero-validar.yml`).
  3. Agregar un control positivo por el mismo camino: `run validar -e "{\"islas_lista\": [$(jq -c '.smoke.cmd = [range(20) | "a"]' <<<"$CALIFY")]}"` con `status -eq 0`. Eso prueba que el envoltorio arma JSON válido y que el límite está justo en 20.
  4. Prueba de mutación, anotada en el commit: cambiar `<= 20` por `<= 21` en `tablero-validar.yml` tiene que poner el test en rojo; luego se restaura.

**13. MEDIA: hay más tests que pasan por la razón equivocada.**
- **Evidencia:**
  - En `tests/isla-desplegar-firma.bats:328-329`, `tests/islas-desplegar-rol.bats:54-55` e `islas-tablero-rol.bats:94`, los casos `"php artisan smoke; id"` y `"$(id)"` siguen siendo **cadenas**. Ahora fallan porque `cmd` no es lista, ya no por el `;` o el `$()` que dicen probar.
  - En argv, `["php","$(id)"]` y `["php","a;b"]` solo aparecen en el test nuevo de `islas-desplegar-rol.bats`. Faltan en `isla-desplegar-firma.bats` (el script de producción), `islas-tablero-rol.bats` e `islas-tablero-medir.bats`.
  - `islas-tablero-medir.bats:187-196` exige solo `status -eq 2`, sin mirar el motivo.
- **Corrección:**
  - Agregar `'.smoke = {"cmd": ["php", "$(id)"]}'` y `'.smoke = {"cmd": ["php", "a;b"]}'` al bucle nuevo de `isla-desplegar-firma.bats:379`.
  - Agregar `'.islas[0].smoke.cmd = ["php", "$(id)"]'` y `'.islas[0].smoke.cmd = ["php", "a;b"]'` al de `islas-tablero-medir.bats`.
  - Agregar el equivalente con `$CALIFY` al de `islas-tablero-rol.bats`.
  - En el test de medir, comprobar además la línea de configuración inválida que imprime `islas-tablero`: el mismo texto que ya asertan los casos viejos de `medir`, o `[[ "$output" == *config* ]]`.
  - Cambiar los nombres de los casos con cadena para que digan «una cadena es inválida», no «inyección».

**14. BAJA: el log de argv con NUL confunde un argumento vacío con el fin de la llamada.**
- **Evidencia:** los stubs `tests/stubs/isla-desplegar-docker` y `tests/stubs/tablero-runuser` escriben `printf '%s\0' "$@"; printf '\0'`. `argv_tras` (`tests/ayudante.bash:117-148`) toma un `""` como cierre de llamada. Un `--env-file ""` o un argumento vacío partiría la llamada en dos y el test podría leer la llamada equivocada.
- **Corrección:** al comienzo de cada llamada, escribir la cantidad de argumentos: `printf '%d\0' "$#"; printf '%s\0' "$@"`. `argv_tras` lee primero la cantidad y después exactamente esos argumentos. Test del ayudante con una llamada que incluye `""`.

**15. BAJA: un `run ! grep` contra un archivo que no existe pasa sin comprobar nada.**
- **Evidencia:** en `tests/restauracion-isla.bats` (test nuevo), `run ! grep -q '^docker run' "$STUB_LOG"`. Si `STUB_LOG` no existe, `grep` sale con 2 y el `!` lo da por bueno.
- **Corrección:** anteponer `[ -f "$STUB_LOG" ]`, o cambiarlo por `[ "$(grep -c '^docker run' "$STUB_LOG")" -eq 0 ]`.

Revisé el resto del diff (8b13d6d..e614eb1): `validar.yml`, `tablero-validar.yml`, `cmd_ok` de `islas-tablero`, el `jq` de `isla-desplegar` y las fixtures de restauración. No encontré otro paréntesis o corchete descuadrado (`git grep` de `)])}` solo da la línea 304). Tampoco quedan `smoke.cmd` en cadena usados como caso válido.

### Archivos clave para implementar
- /home/cesar/ai-worktrees/hefesto-rescate-diagnostico/.superpowers/minimax/rescate-diagnostico/plan.md
- /home/cesar/ai-worktrees/hefesto-rescate-diagnostico/packages/hefesto-red-segura/src/ClienteHttpSeguro.php
- /home/cesar/ai-worktrees/hefesto-rescate-diagnostico/packages/hefesto-rescate/src/Red/PresupuestoDeRescate.php
- /home/cesar/ai-worktrees/hefesto-rescate-diagnostico/schemas/rescate/rescate-diagnostico-v1.schema.json
- /home/cesar/ai-worktrees/infra-contabo-desplegar-smoke-argv/tests/islas-tablero-rol.bats
