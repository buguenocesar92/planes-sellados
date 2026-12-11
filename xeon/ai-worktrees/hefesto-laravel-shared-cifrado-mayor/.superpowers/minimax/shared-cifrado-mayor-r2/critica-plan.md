## Crítica del plan `shared-cifrado-mayor-r2`

Comprobé lo que el plan dice del código, y casi todo coincide:
- `CifradoCast.php:100-101` lanza `TextoPlanoEnColumnaCifrada`, y `:116` trata `''` como no cifrado.
- `CifrarTextoLibreCommand.php:62` se salta solo `NULL` y lo ya cifrado, así que cifra las cadenas vacías.
- `TextoPlanoEnColumnaCifrada.php:8` extiende `DecryptException`.
- `EncryptedSeguro::TOLERANTE` existe (`src/Casts/EncryptedSeguro.php:27`).
- Las líneas citadas de `README.md:10` y `modulo.md:71`, `:88-101` y `:107-113` son exactas.
- `check-t1.sh` existe y hoy da `FALLA 1`.
- `carga-segura <nombre> -- <cmd>` es una sintaxis válida (`~/bin/carga-segura:2`).

Quedan estas objeciones:

1. **Tarea 2, paso 1: se excluye sin motivo un archivo de tests que sí corre en SQLite.** El `grep -vE "EnMariaDb|EnPostgres|InmutabilidadEnBaseDeDatos"` saca `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php`. Ese archivo no es exclusivo de MariaDB ni de PostgreSQL: unos 30 casos comprueban que el motor rechaza alterar `privacidad_textos` y `privacidad_bitacora`. Sus dos únicos skips son `->skip(fn () => TestCase::hayMariaDb(), …)` (`:286-292` y `:362-365`), y en SQLite no se cumplen. La CI sí lo corre (`ci.yml:28`). Hoy la corrida que el plan llama «más estricta que la CI» se salta justo los guardias de la evidencia legal después de una fusión.
   **Corrección:** usar `grep -vE "EnMariaDb|EnPostgres"`, sin `|InmutabilidadEnBaseDeDatos`, y quitar esa mención del texto del paso.

2. **Tarea 2, paso 1: la lista de «skips esperados» está incompleta.** Solo cuenta los `markTestSkipped` y omite los `->skip(...)` de Pest, que también cuentan para `--fail-on-skipped`. Ya hay dos en el archivo del punto 1. El constructor no puede saber si un skip estaba previsto.
   **Corrección:** agregar a la lista `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php:286` y `:362` (`->skip` solo si `TestCase::hayMariaDb()`, falso en SQLite). Además, exigir como paso 1a `bash $S/verificar.sh shared-cifrado-mayor-r2 2 'grep -rn -e "markTestSkipped" -e "->skip(" tests/'`, para que quede en la evidencia el inventario completo contra el que se juzga un skip inesperado.

3. **Tarea 1, ítem 2: el bullet nuevo pierde el orden respecto de `migrate`.** El texto actual dice «después de migrar», y el criterio 1 prohíbe esa frase. El reemplazo dice solo «antes de subir a 0.4.0». En MariaDB, si el comando corre antes de aplicar la migración que pasa `verificacion_identidad` de JSON a LONGTEXT, `CHECK (json_valid())` rechaza el ciphertext (`modulo.md:102-106`). Con eso, el adoptante que viene de una versión sin migrar tiene ahora una secuencia ambigua.
   **Corrección:** el ítem 2 debe decir literalmente «con la 0.3.x instalada y `php artisan migrate` ya aplicado, antes de subir a 0.4.0». La regex de `check-t1.sh:16` (`despu[eé]s de +migrar`) no choca con esa redacción. Agregar al criterio 3 la cadena `php artisan migrate`.

4. **La sección «Instalar en un sistema» (`modulo.md:117-124`) sigue siendo una receta de subida que lleva al fallo.** Hace `composer update hefesto/laravel-shared` y luego `php artisan migrate`, sin el paso de cifrado. Quien la use para actualizar de 0.3.x a 0.4.0 se encuentra con `TextoPlanoEnColumnaCifrada`, que es el mismo daño que el plan quiere evitar. El plan prohíbe tocar «ningún otro párrafo».
   **Corrección:** autorizar una línea justo antes del bloque de `:119`: «Si se sube desde 0.3.x, seguir antes `UPGRADING.md` (cifrar el texto libre con `privacidad:cifrar-texto-libre --ejecutar`).». Agregar a `check-t1.sh` un criterio que extraiga la sección `## Instalar en un sistema` y exija `UPGRADING.md`.

5. **Criterio 3: el check pasa con un bullet que diga lo contrario o que haya perdido la simulación.** Solo comprueba que estén ciertas palabras. No exige que el bloque bash conserve la línea de simulación sin `--ejecutar`, ni que el bullet empiece con `- ` y «Desde 0.4.0» (el awk de `check-t1.sh:24` acepta «Desde 0.4.0» en cualquier posición). Tampoco comprueba «falla cerrado». Un texto como «las cadenas vacías no lanzan…» también pasa.
   **Corrección:** en `check-t1.sh` hacer tres cosas:
   - Exigir que la primera línea de `$bul` cumpla `^- (\*\*)?Desde 0\.4\.0`.
   - Exigir en `$bul` las cadenas «falla cerrado», `privacidad:cifrar-texto-libre            # simulación` (copia literal de `modulo.md:95`) y «no es `NULL`».
   - En el plan, cambiar «con el mismo bloque `bash` de hoy» por «conservando literalmente las líneas 94-97 actuales (bloque bash con sus dos comandos)».

6. **Tarea 1, ítem 1: falta decir que la excepción es subclase de `DecryptException`.** Quien hoy captura `DecryptException` necesita saber que también atrapa el texto plano. Eso dice `UPGRADING.md:10` y `CHANGELOG.md:19`, y el plan no lo pide.
   **Corrección:** cambiar la redacción a «lanza `TextoPlanoEnColumnaCifrada` (subclase de `DecryptException`)», y exigir en el criterio 3 la cadena «subclase de `DecryptException`».

7. **Encabezado: no queda claro quién construye.** «Lo construye sonnet o Codex, no MiniMax» no dice con qué comando, y el flujo por omisión (`minimax-construye.sh`) lanza MiniMax.
   **Corrección:** fijar el comando exacto de construcción, o reemplazar la frase por «la construcción la lanza el arquitecto con <comando>; el constructor no elige modelo».

No encontré riesgos de inyección, IDOR, SSRF ni exposición de secretos: el plan no cambia código y los comandos no reciben entradas externas.

Lo que no pude verificar, porque los subagentes no tenían shell:
- Que `red-team-fuzzer` y `universal-pattern-detector` estén en el `PATH`.
- El inventario completo de `->skip(` en `tests/`.
- Que el comando `privacidad:cifrar-texto-libre` exista en `1b7157c`/0.3.1. Lo sugiere el `modulo.md` anterior a 0.4.0, pero no lo comprobé con `git show`.

CRITICA: OBJECIONES
