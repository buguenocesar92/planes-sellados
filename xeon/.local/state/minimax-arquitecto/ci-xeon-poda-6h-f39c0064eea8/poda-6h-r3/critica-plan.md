Revisé el plan contra `podar-contenedores.sh` y `tests/test-podar-contenedores.bats` en HEAD `90caf2c`.

**Lo que está bien:**
- La numeración cuadra: el archivo tiene 27 tests, el T2 de la plantilla es el 19 (`tests/test-podar-contenedores.bats:228`) y los 9 nuevos van del 28 al 36.
- El rojo esperado es coherente con el código actual. Con el script viejo, los registros con `0x1f` y sin `|` hacen que `nombre` falle la regex de `:171`: sale 0 y los tests 28 a 35 fallan como el plan dice.
- La rama `inspect)` que se reemplaza son efectivamente cuatro líneas (`:34-37`). Que el stub nuevo elija entre `|` y `0x1f` según la plantilla deja en verde los tests anteriores.
- Una inyección no puede pasar la validación de líneas. Cada salto de línea agrega una línea más que la cantidad de ids, y `$(…)` solo recorta el final, que es `.HostConfig.AutoRemove`, un campo que el atacante no controla.
- `red-team-fuzzer` y `universal-pattern-detector` existen en `/usr/local/bin`.

**Objeciones:**

1. **Paso 3.3: el texto de los errores trae `…` literal.** Dice `error "PODA_LISTA_CONSERVAR ilegible: …"` y `error "PODA_LISTA_CONSERVAR demasiado grande (más de 64 KiB): …"`. Un implementador literal puede copiar los puntos suspensivos tal cual. **Corrección:** fijar el texto exacto:
   - `error "PODA_LISTA_CONSERVAR ilegible: $PODA_LISTA_CONSERVAR"`, igual que hoy en `:57`/`:60`.
   - `error "PODA_LISTA_CONSERVAR demasiado grande (más de 64 KiB): $PODA_LISTA_CONSERVAR"`.

2. **Paso 3.6: el orden de las comprobaciones y el mensaje del conteo son ambiguos, y eso puede romper con `set -u`.** «para el conteo, el mismo texto sin la parte de la línea» no dice si `(id pedido ${ids[i]})` se queda. Tampoco obliga a comparar los conteos antes de recorrer las líneas. Si se recorre `registros` cuando hay más líneas que ids, `${ids[i]}` queda sin definir: con `set -u` (`:16`) el script muere con «unbound variable» y no con «registro malformado». **Corrección:** escribir el orden literal:
   1. `if (( ${#registros[@]} != ${#ids[@]} )); then error "registro malformado: ${#registros[@]} líneas para ${#ids[@]} contenedores"; exit 1; fi`
   2. Después, `for (( i = 0; i < ${#ids[@]}; i++ ))` con el mensaje por línea tal como está.

3. **Test R3 «un 0x1f dentro de un label…» (plan:108-118): solo mira stderr.** La regla dice que no se imprima nada del registro, pero un implementador podría mandar la línea o algún campo a stdout y el test seguiría en verde. **Corrección:** después de `[[ "$stderr" != … ]]`, agregar `[[ "$output" != *"$US"* && "$output" != *"pest-a-db"* ]]`. Repetir lo mismo en el test del salto de línea (plan:120-128).

4. **Paso 3.6 / test R3 del id distinto: el límite inferior de `PODA_HORAS` no se prueba en verde.** Se prueban `0`, `00`, `100000` y `99999`, pero no `1`. Una regex mal escrita, como `^[1-9][0-9]{1,4}$`, rechazaría `1` y la suite seguiría pasando. **Corrección:** en el test de `PODA_HORAS` (plan:162-174), agregar `PODA_HORAS=1 run "$SCRIPT" --ejecutar; [ "$status" -eq 0 ]` y comprobar que `docker stop -t 20 pest-a-db` aparece en `$STUB_LOG`.

5. **«Reglas para el constructor» (plan:50): `bloqueo.md` no tiene ruta.** **Corrección:** fijarla como `$W/.superpowers/minimax/poda-6h-r3/bloqueo.md`.

6. **Tarea final paso 4 (plan:260): falta `shellcheck`.** Repite `bats` pero no `shellcheck` sobre el commit final, así que un retoque posterior a la Tarea 1 podría entrar sin revisar. **Corrección:** `'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && test -z "$(git status --short --untracked-files=no)"'`.

CRITICA: OBJECIONES
