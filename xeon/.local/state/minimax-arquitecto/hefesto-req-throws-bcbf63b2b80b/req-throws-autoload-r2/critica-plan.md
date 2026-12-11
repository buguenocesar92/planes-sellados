El plan casi sirve, pero tiene dos objeciones que hay que corregir antes de sellarlo. Lo contrasté con los 8 archivos de `tests/Generador/Modulos/Requerimientos/`. No pude ejecutar comandos: solo leí archivos. Por eso no comprobé la base `c4830398` con `git show`.

**Lo que se sostiene:**
- Los dos comentarios citados existen: `AutoloadDelModuloTest.php:9` y `Arranque.php:31`.
- Hoy ningún archivo del módulo tiene una llamada `->throws(`.
- Los casos usan `->toThrow(...)` (`ModelosYTenantTest.php:86`, `ProbanzaTest.php:57`).
- `AutoloadDelModuloTest.php:17-18` da exactamente 2 aserciones.
- Existen `~/bin/carga-segura` y `vendor/bin/pest`.

**Objeciones:**

1. **El comando nuevo puede pasar aunque vuelva una llamada `->throws(`.** El comando del plan (línea 23) es:
   `^[[:space:]]*\}\)->throws\(`
   Solo detecta la llamada si está al inicio de la línea y justo después de `})`. No detecta estas formas, que Pest acepta igual:
   - `})` en una línea y `->throws(X::class)` en la siguiente;
   - `it('x', fn () => …)->throws(X::class);` en una sola línea;
   - `})->with([...])->throws(...)`.

   El comando original buscaba cualquier `->throws(`; este lo cambia por algo mucho más estrecho. La corrección es seguir buscando cualquier `->throws(` y descartar solo las líneas que son comentario:
   `test -d tests/Generador/Modulos/Requerimientos && ! command grep -rnE -e "->throws\(" tests/Generador/Modulos/Requerimientos/ | command grep -vE "^[^:]+:[0-9]+:[[:space:]]*(//|\*|/\*)"` → exit 0.
   - El `test -d` evita que pase sin revisar nada: si la ruta no existe, grep sale con 2 y no imprime nada.
   - Las comillas internas son dobles para no chocar con las simples de `verificar.sh '<cmd>'`.

2. **La comprobación contra la base (línea 25) usa el mismo patrón estrecho.** Solo prueba que el filtro detecta una de las formas, no la ausencia de las demás. Hay que usar el mismo criterio que en la objeción 1:
   `test "$(git show c4830398:tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php c4830398:tests/Generador/Modulos/Requerimientos/ProbanzaTest.php | command grep -E -e "->throws\(" | command grep -cvE "^[[:space:]]*(//|\*|/\*)")" = 2` → exit 0.
   El arquitecto debe correrlo una vez antes de sellar y confirmar que da 2. No pude verificar el contenido de la base.

3. **Lo de «(2 assertions)» (línea 29) no se verifica.** `verificar.sh` solo guarda el código de salida, así que esa condición queda sin comprobar. La corrección es pegarla al comando:
   `~/bin/carga-segura req-throws -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php --fail-on-incomplete --fail-on-skipped 2>&1 | tee /dev/stderr | command grep -q "(2 assertions)"`
   Con `set -o pipefail` al inicio, para que un fallo de Pest no quede oculto por el `grep`.

4. **Detalle menor: el comando final de la línea 39 usa `grep` sin `command`.** El resto del plan usa `command grep`, que evita un posible alias del shell. Para que sea coherente, cambiar `! printf "%s\n" "$b" | grep -vqxE "pass|skipping"` por `! printf "%s\n" "$b" | command grep -vqxE "pass|skipping"`.

CRITICA: OBJECIONES
