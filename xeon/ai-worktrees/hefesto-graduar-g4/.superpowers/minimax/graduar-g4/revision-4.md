**Revisión ronda 4 — graduar-g4**

Los cuatro ítems de la revisión 3 quedaron corregidos en el código y con test, pero la verificación final no se repitió sobre el commit de esta ronda, así que el veredicto es CAMBIOS por un solo ítem.

Estado de los ítems de la revisión 3 (commit `162f668`):

- **Ítem 1 (fallo de `Process`), corregido.** `generador/Graduar/Corte/PasoCifradoAge.php:126-136` acepta una fábrica `$crearProceso` y convierte el `Throwable` en rechazo. `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php:220-236` hace lanzar la fábrica y afirma rechazo, texto plano intacto, sin `.age` y sin temporales.
- **Ítem 2 (`fstat` falso), corregido.** `generador/Graduar/Corte/BorradoSeguro.php:63-68` cierra la manija y lanza antes de escribir o borrar. `tests/Generador/Graduar/Corte/BorradoSeguroTest.php:177-246` lo prueba con un stream wrapper y cuenta cero escrituras y cero `unlink`.
- **Ítem 3 (`{}` frente a `[]`), corregido.** `generador/Graduar/Corte/PasoAprobacionDelCliente.php:74-83` distingue `stdClass` antes de convertir a arreglo. `tests/Generador/Graduar/Corte/PasoAprobacionDelClienteTest.php:101-120` trae los dos casos separados.
- **Ítem 4 (categorías asociativas), corregido.** `generador/Graduar/ValidadorDeGraduacion.php:199` exige `array_is_list`. `tests/Generador/Graduar/GraduacionJsonTest.php:353-359` espera solo el error de la lista.

No encontré cambios fuera de alcance en los nueve commits de `log.txt`, ni shell, ni secretos, ni rutas del documento firmado en los motivos. `archivos.txt` lista el árbol completo del repo y no sirve para acotar el diff; me guié por las estadísticas de `log.txt`.

**Cambios pedidos**

1. `.superpowers/minimax/graduar-g4/verificacion.txt:13356-13447`: la evidencia de la ronda 4 no salió de `verificar.sh` y no cubre la tarea final.
   - **Qué está mal:** el último `### VERIFICAR fin tarea=final rojo=0 exit=0` está en la línea 13327 y es anterior a `162f668`. Lo que sigue son fragmentos pegados a mano bajo «## ronda 4: rojo / verde», sin marca `inicio`/`fin`, sin comando y sin código de salida.
   - **Qué muestran esos fragmentos:** una corrida de 587 tests, que parece `tests/Generador/Graduar` y no `tests/Generador` (1173 en el último bloque marcado). Además hay un `[ERROR] Found 2 errors` de PHPStan (`nullCoalesce.offset`, líneas 13433-13439) seguido de un `[OK] No errors` sin comando que lo respalde.
   - **Qué falta:** sobre el código de esta ronda no hay corrida marcada de la suite completa, de PHPStan, de Pint ni de los dos escáneres.
   - **Corrección exacta:** sin tocar código, repetir en serie con el HEAD actual los comandos de «Tarea final» del plan, cada uno con `bash $S/verificar.sh graduar-g4 final '<comando>'` y todos con `exit=0`:
     - `~/bin/carga-segura graduar-g4 -- bash -c "php -d memory_limit=2G vendor/bin/pest tests/Generador && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"`
     - `test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test`
     - `red-team-fuzzer .`
     - `universal-pattern-detector --with-semgrep .`

     La corrida de Pest no debe mostrar el skip de `age`.

**Observaciones que no bloquean**

- Las expresiones `/^…$/` de `esFechaRfc3339`, `esRolDeAprobacion` y la referencia aceptan en PHP un `\n` final que el `pattern` del esquema JSON rechaza. Es literal del plan y falla cerrado del lado de desplegar; conviene `\z` o el modificador `D` en un carril posterior.
- Hay erratas en docblocks y mensajes de test: `BorradoSeguro.php:13` («que-travel»), `DestinatarioAge.php:21` («nieban»), `AprobacionDelCliente.php:16` («Six claves»), `PasoAprobacionDelClienteTest.php:217` («se toqué»).

VEREDICTO: CAMBIOS
