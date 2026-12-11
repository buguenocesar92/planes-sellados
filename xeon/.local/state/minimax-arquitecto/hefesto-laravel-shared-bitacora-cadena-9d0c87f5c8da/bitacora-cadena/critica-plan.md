Revisé el plan contra el código. Casi todas las referencias archivo:línea son correctas: `EntradaBitacora.php:24-31,57-68`, `BitacoraEnBaseDeDatos.php:13-28`, `InmutabilidadEnBaseDeDatos.php:158,189,212,252-255,263,275,292,310`, `Bitacora.php:659-686,699-708,742-759`, `HefestoSharedServiceProvider.php:124-133`, `ci.yml:2-6`, `DiagnosticoCommand.php:76-85`, `AnonimizacionDelGrafoTest.php:546-549`, `InmutabilidadEnBaseDeDatosTest.php:286-292,362-365` y `tests/Pest.php:17-20`. El paso de verificación de CI que cuenta los triggers (`ci.yml:92-94`, `:145-146`) filtra por nombre, así que la tabla nueva de cabezas no lo rompe. Quedan estas objeciones:

1. **El cambio en `condiciones()` debilita el guardia y solo deja un aviso en el log** (Decisión 4, «Firmas fijas»; criterio T1.15). Hoy `condiciones()` (`InmutabilidadEnBaseDeDatos.php:325-337`) nombra todas las columnas sin comprobar que existan. Si a un adoptante le falta una (por ejemplo, renombró `datos`), la creación del trigger falla o el error aparece en el primer UPDATE. Con el plan, esa columna se descarta, se anota `logger()->warning` y el trigger se instala sin proteger `datos`, que es la evidencia misma. En zona sensible, eso cambia un fallo visible por una protección parcial que no avisa a nadie.
   - **Corrección:** `hasColumn` se aplica solo a `secuencia`, `hash_anterior` y `hash`. Si falta otra columna de `COLUMNAS`, `COLUMNAS_SOLO_HACIA_NULL` o `COLUMNAS_UNA_SOLA_VEZ`, se lanza `\RuntimeException("{$tabla}.{$columna} no existe: el guardia de inmutabilidad no se instala incompleto")`.
   - El T1.15 se reescribe así: con un `privacidad_bitacora` de solo `id` en la conexión auxiliar, `proteger()` lanza esa excepción y `sqlite_master` no tiene ningún trigger. El caso «sin tablas» sigue sin lanzar.

2. **`$lote` no se valida** (Decisión 5 y Decisión 6). Con `lote: 0`, `limit(0)` devuelve 0 filas. `encadenarPendientes` devolvería 0 sin encadenar nada, y el backfill terminaría «bien» sin hacer nada. `verificarCadena` acabaría en un `cabeza_distinta` falso.
   - **Corrección:** las dos firmas lanzan `\InvalidArgumentException` si `$lote < 1`.
   - Se agrega un criterio en T1 (`encadenarPendientes('pruebas', lote: 0)` lanza) y otro en T2 (`verificarCadena(lote: 0)` lanza).

3. **Una colación leída de `information_schema` se interpola en DDL sin validarla** (Decisión 8, `colacionOriginalDeSistema()`). `->collation($c)` arma `collate '…'` dentro de la sentencia.
   - **Corrección:** `colacionOriginalDeSistema()` exige `preg_match('/^[A-Za-z0-9_]+$/', $c) === 1` o lanza `\RuntimeException`. Si la consulta no devuelve fila, también lanza: no se devuelve una cadena vacía.
   - El T1.27 suma la comprobación de que el valor devuelto cumple esa expresión.

4. **Las «ediciones permitidas» se contradicen.** La Decisión 9 dice «solo dos» ediciones a tests existentes. Pero la Tarea 1 lista «los tests de inmutabilidad que sumen casos» y la Tarea 3 agrega un caso a `DiagnosticoAdopcionTest.php`. Un implementador literal puede escribir `bloqueo.md` y parar, o modificar `it()` existentes.
   - **Corrección:** se agrega a la Decisión 9: «Agregar `it()` nuevos en archivos de test existentes está permitido; modificar o borrar un `it()`, un `beforeEach` o un helper existente no, salvo las dos ediciones listadas».

5. **El test de la ventana en T2.21 puede quedar rojo aunque el código esté bien.** El gancho se dispara «antes de la primera sentencia con `DB::transactionLevel()` mayor que el de base». Si `verificarCadena()` o el listado abren una transacción (el plan no lo prohíbe), el gancho siembra la fila antes del listado. Entonces la fila se lista y se certifica, y el test exige salida 1.
   - **Corrección:** se fija en la Decisión 5 que `verificarCadena()` y la consulta del listado no abren transacciones. El gancho se ata a la segunda consulta de pendientes: la primera `select` sobre `privacidad_bitacora` con `whereNull` emitida después del listado, identificada por un contador de esas consultas igual a 2.

6. **No se dice qué hace el diagnóstico después de los hallazgos nuevos** (Decisión 10, T3.8). Con el sistema vacío, `revisarIdentidadDelSistema()` retorna temprano (`DiagnosticoCommand.php:80-86`). El plan no dice si los casos de más de 255 caracteres y de espacios en los extremos retornan igual o siguen hacia `Finalidad::query()->delSistema($sistema)`.
   - **Corrección:** cada caso retorna temprano con un solo hallazgo, con `consecuencia` y `arreglo` fijos y sin interpolar el valor. El T3.8 afirma que la salida no contiene el valor configurado.

7. **La comprobación final de skipped puede leer un run que no ha terminado, y no se dice quién publica.** `gh run list --commit HEAD --limit 1` no filtra por estado, y `gh run view --log` de un run en curso falla o sale incompleto. Además, la «Verificación final» dice «se abre un PR en borrador», pero el flujo del constructor es solo de commits locales.
   - **Corrección:** el arquitecto, no el constructor, hace el push, abre el PR en borrador hacia `develop` y corre `ci-github.sh`. Recién cuando termina, corre el comando de skipped con `--status completed` agregado a `gh run list`.

8. **Los tests los escribe el constructor, y eso choca con el flujo único en zona sensible** (encabezado del plan, líneas 7-8). El flujo único de `~/.claude/CLAUDE.md` pide un plan con «tests de aceptación completos». Aquí el plan entrega solo criterios, y los mismos tests que escribe quien construye son los que lo validan. Varios criterios recalculan el hash con la propia `CadenaDeBitacora::hash()` (T1.6, T1.7, T1.24): pasarían aunque `canonico()` y `hash()` estuvieran mal de la misma forma.
   - Las respuestas conocidas de T1.16 y T1.18 mitigan solo en parte.
   - **Corrección mínima:** T1.6 y T1.7 además comparan el `hash` guardado con un SHA-256 escrito a mano en el test, en el estilo de T1.18. Se fija la entrada exacta (`setTestNow`, `datos`, sistema `pruebas`) para que el literal sea reproducible.
   - Si no se acepta que el constructor escriba los tests, el arquitecto escribe el código completo de T1.18, T1.20, T2.21 (ventanas) y T2.26/30/31 en el plan antes de sellar.

CRITICA: OBJECIONES
