Contrasté el plan con `tests/copilot-review.bats`, con `copilot-review:262-273` y con `verificar.sh`. Casi todo cuadra:

- **Números de línea:** las anclas 456, 533, 566, 592 y 604, los `run !` y las lecturas de `$stderr` en 461, 537, 568, 594 y 606 coinciden con el archivo real.
- **Diagnóstico:** es correcto. Los tests 560 y 586 hoy pasan aunque estén mal: comprueban que stderr no tenga PII, y stderr llega vacío.
- **La nueva comprobación positiva es válida.** `copilot-review:231` guarda el tamaño, la huella y la ruta tal cual. La línea 267 imprime `ENVIADO\t%s\t%s\t%q`, y `%q` de `app.php` da `app.php`. En los dos tests, `app.php` solo recibe `echo "x";`, que no tiene PII, así que se envía. Por eso `^ENVIADO\t[^\t]*\t[^\t]*\tapp\.php$` coincide.
- **Mutación B:** el filtro `-f` coincide exactamente con los dos tests. Poner `err=""` hace fallar la comprobación positiva, así que la mutación detecta el error de verdad.
- **Mutación A:** `awk "{print \$3}"` dentro de comillas simples llega a `bash -c` como `$3`, que es lo esperado.
- **Registro de evidencia:** `verificar.sh` solo anexa bloques y devuelve el código real. Ejecutar varias veces la tarea 1 con `--rojo` y terminar con el Verde no rompe nada.

Objeción:

1. **El chequeo de shellcheck no comprueba lo que promete** (líneas 81-82 del plan). El texto dice «Un aviso nuevo deja la tarea sin terminar», pero el comando solo compara cuántas líneas hay (`wc -l … -le …`). Si el cambio quita un aviso y mete otro distinto, el total queda igual y el chequeo pasa. Tampoco sirve comparar líneas `-f gcc` tal cual, porque los números de línea se mueven con cada inserción.
   **Corrección exacta:** cambiar el comando por una comparación del conjunto de códigos con su multiplicidad, sin números de línea:
   `bash $S/verificar.sh copilot-review-bats-stderr 1 'nuevos=$(comm -23 <(shellcheck -f gcc tests/copilot-review.bats | grep -oE "SC[0-9]+" | sort) <(shellcheck -f gcc <T>/base.bats | grep -oE "SC[0-9]+" | sort)); [ -z "$nuevos" ] || { echo "avisos nuevos: $nuevos"; exit 1; }; ! shellcheck -f gcc tests/copilot-review.bats | grep -q "SC1[0-9][0-9][0-9]"'`
   (`<T>` es la ruta literal). `comm -23` sobre listas ordenadas con repeticiones detecta tanto un código nuevo como un código que ya existía y ahora aparece más veces.

CRITICA: OBJECIONES
