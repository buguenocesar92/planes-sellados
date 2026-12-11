Revisé el diff, el commit, el documento completo, la migración PHP, `HuellaDeCuenta` y `verificacion.txt`. Lo que sí cumple el plan:
- Ahora queda una sola indicación sobre la ventana: "correr en ventana controlada" (línea 44). Se quitó "sin ventana de mantenimiento".
- El conteo de control ahora filtra con `JSON_TYPE(...)='STRING'`, como pedía el plan, y explica que las filas omitidas por tipo se quedan a propósito, incluido el `cuenta: null`.
- Solo se tocó documentación. El commit 657c863 incluye un único archivo, está en español y no atribuye nada a una IA. `.githooks/strix-guard.sha256` sigue modificado sin commitear, igual que estaba, así que no se tocó. No aparecen secretos.
- No correspondía correr Pint, PHPStan ni Pest, porque no hay PHP ni tests relacionados. La MariaDB desechable lleva el PID en el nombre y se detuvo al final.

1. `docs/migraciones/2026-10-29-seudonimizar-correos-del-registro-de-accesos.sql.txt:17-19`: el conteo y la migración no tratan igual los textos que solo tienen espacios en blanco, así que "después: debe dar 0" puede seguir sin cumplirse.
   - **Qué hace el SQL:** `TRIM(...)` en MariaDB solo quita el espacio ASCII (0x20).
   - **Qué hace la migración:** `HuellaDeCuenta::normalizar` (`app/Support/Seguridad/HuellaDeCuenta.php:73-74`) convierte los espacios Unicode (`\p{Z}`, NBSP, BOM) en espacio normal y luego aplica `trim()` de PHP, que también quita `\t \n \r \0 \x0B`. Si queda vacío lanza `InvalidArgumentException`, y la migración cuenta la fila como «omitida por tipo» (`database/migrations/2026_10_29_120000_...php:100-101`).
   - **Consecuencia:** una fila con `cuenta` igual a `"\t"`, `"\n"` o `"\u00A0"` se queda sin convertir, pero el conteo la sigue sumando después de la migración. Además, la línea 19 dice que las cuentas "vacías" quedan fuera del conteo, y eso es falso para estos casos.
   - **Corrección esperada:** elegir una de dos.
     - (a) Que el conteo use el mismo criterio que PHP, por ejemplo `AND REGEXP_REPLACE(JSON_UNQUOTE(JSON_EXTRACT(properties,'$.cuenta')), '^[\\s\\p{Z}\\x{FEFF}]+|[\\s\\p{Z}\\x{FEFF}]+$', '') <> ''` (MariaDB usa PCRE).
     - (b) Mantener el `TRIM` y documentar justo debajo de la consulta: "si después queda >0, revisar a mano esas filas: si su `cuenta` solo tiene blancos no ASCII (tab, salto de línea, NBSP, BOM), la migración las omite por tipo a propósito y no son pendientes".
   - En cualquiera de los dos casos, agregar al fixture de la verificación una fila con `cuenta` = `"\t"` y otra con `"\u00A0"`, y pegar en `verificacion.txt` la salida antes y después de la conversión junto con `EXIT=$?`.

2. `.superpowers/minimax/cierre-docs-2026-10-29/verificacion.txt:14-16`: en el primer bloque "VERDE: consulta corregida, fixture ANTES (esperado 1)" la consulta corregida da `0`. El listado de tipos de las líneas 17-24 (ids 3 y 7 de tipo STRING) no cuadra con los ids omitidos de la línea 43 (`2,3,4,5`). El bloque se repitió después con el "fixture reiniciado" y ahí da 1, pero el archivo no explica por qué falló la primera vez ni qué se cambió. Además, `EXIT=$?` solo aparece al final y no después de cada consulta.
   - **Corrección esperada:** repetir la verificación desde un fixture limpio, una sola corrida, imprimiendo antes el contenido del fixture (`id, JSON_TYPE, LENGTH`), con `echo "EXIT=$?"` después de cada comando y sin bloques cuyo resultado contradiga lo esperado sin explicarlo.

VEREDICTO: CAMBIOS
