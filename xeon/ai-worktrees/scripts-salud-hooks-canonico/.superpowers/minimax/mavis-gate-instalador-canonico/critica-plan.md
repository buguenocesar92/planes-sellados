# Crítica del plan `mavis-gate-instalador-canonico`

Contrasté el plan con `salud-hooks.sh`, `salud-hooks.bats`, `instalar-hooks`, `instalar-hooks.bats`, `strix-guard:1400-1489` y la copia de `instalar-hook-canonico.bats` que hay en `/home/cesar/Dev/scripts`, solo con lectura. La mayor parte de la mecánica se sostiene: el stub, los dos tests de integración, el test que espera salida 2, los conteos 14/15/19 y el ancla de `reparar()`. Pero hay una contradicción que hace imposible la Tarea 2 y la Tarea final.

1. **Bloqueante: dos tests exigen hashes distintos para el mismo escáner.**
   - `strix-guard/tests/instalar-hooks.bats:18` fija `PIN_FLOTA="da34f9b8…"`.
   - El test de `instalar-hooks.bats:73-77` exige que `sha256sum "$RAIZ/strix-guard"` sea igual a `PIN_FLOTA`.
   - La Tarea 1, paso 2, pone `SHA_ESCANER=cf5ef520…` en `instalar-hook-canonico.bats`, y según el plan ese es el hash vigente.
   - Ambos tests miden el mismo archivo. Si el escáner da `cf5ef520`, `instalar-hooks.bats` ya falla hoy en main. Entonces no se pueden cumplir el criterio de la Tarea 2 («`instalar-hooks.bats` … en verde»), la Tarea final 1 (`bats tests/`) ni la afirmación del Diagnóstico 5 de que ese efecto empieza «desde que entra» la suite nueva. Además, `salud-hooks --reparar` en producción ya aborta hoy por ese mismo test.
   - **Corrección:**
     - Agregar al diagnóstico el hallazgo `instalar-hooks.bats:18` / `:73-77`.
     - En la Tarea 1, cambiar `PIN_FLOTA` a `cf5ef520…` y sumar `strix-guard/tests/instalar-hooks.bats` a las rutas del commit.
     - El arquitecto debe correr antes `git grep -n da34f9b8 -- strix-guard` y listar en el plan cada ocurrencia que haya que actualizar.
     - Agregar un rojo previo, `verificar.sh … 1 --rojo 'cd strix-guard && bats -f "queda byte a byte" tests/instalar-hooks.bats'`, para que el constructor no tropiece con esto a mitad de camino.
     - Mejor aún: que `instalar-hook-canonico.bats` no duplique el valor y reutilice uno solo. Con dos copias, cada cambio de escáner obliga a editar dos sitios.

2. **El `export STRIX_GUARD_ESCANER` global también afecta a las suites que corre `reparar()`.**
   - En la Tarea 2, paso 1, el export queda a nivel de script. En `--reparar`, `bats "$SUITES"/*.bats` (`salud-hooks.sh:318`) hereda esa variable.
   - Cada suite que hoy depende del valor por omisión (con `HOME` temporal, apunta a un escáner inexistente) correría en `--reparar` contra un escáner real. El resultado distinto entre la ejecución manual y la de `--reparar` no está medido.
   - **Corrección:** no exportar. Definir `ESCANER_INSTALADOR="${STRIX_GUARD_ESCANER:-$DIR/strix-guard}"` y pasarlo solo en la llamada de `salud-hooks.sh:354`: `if STRIX_GUARD_ESCANER="$ESCANER_INSTALADOR" "${INSTALLER[@]}" "$repo"; then`. Ajustar en consecuencia el comentario y la línea de cabecera de la Tarea 2, paso 2 («se pasa al instalador»).

3. **El paso 2 de la Tarea 1 es ambiguo sobre el comentario.**
   - Las líneas 34-35 de `instalar-hook-canonico.bats` dicen «Mientras sea este, el escaner NO se puede tocar (… 45 repos)». No queda claro si hay que reemplazarlas o agregar líneas.
   - **Corrección:** «reemplaza las dos líneas de comentario 34-35 por estas dos líneas literales». Así no quedan instrucciones contradictorias junto al valor nuevo.

4. **El comentario del test con el stub dice algo falso.**
   - El comentario dice que el instalador canónico no imprime «  post-commit -> ». Falso: el `instalar-hooks` real lo imprime (`instalar-hooks:455`, `:467`). La aserción funciona solo porque ahí se usa el stub. Un mantenedor que cambie el stub por el real la vería fallar sin entender por qué.
   - **Corrección:** «el stub canónico de este test no imprime nada; el legacy simulado imprime "  post-commit -> …": si aparece, se llamó al legacy».

5. **No se comprueba que los 12 tests traídos estén verdes hoy.**
   - El criterio dice que están verdes «HOY en main», pero la única verificación llega después de editarlos, y sus pruebas de push dependen del escáner modificado por la PR #27.
   - **Corrección:** antes del paso 2, correr `verificar.sh … 1 'cd strix-guard && bats -f "^(?!el escaner conserva)" …'`. Si el `-f` de bats no admite lookahead, correr la suite completa y exigir exactamente 1 `not ok` (el del sha). Así la regresión queda medida y no supuesta.

6. **Falta cubrir `STRIX_GUARD_INSTALLER` vacío.**
   - Si `STRIX_GUARD_INSTALLER` contiene solo espacios, `INSTALLER` queda vacío y `"${INSTALLER[0]}"` corta el script con `set -u` (unbound variable, rc 1), no con el error de configuración (2) que el plan quiere garantizar.
   - **Corrección:** en la Tarea 2, paso 3, usar `(( ${#INSTALLER[@]} > 0 )) && command -v -- "${INSTALLER[0]}" >/dev/null 2>&1 || { error "no existe el instalador: ${INSTALLER_RAW}"; exit 2; }`, con su test (`STRIX_GUARD_INSTALLER=" "` → status 2).

CRITICA: OBJECIONES
