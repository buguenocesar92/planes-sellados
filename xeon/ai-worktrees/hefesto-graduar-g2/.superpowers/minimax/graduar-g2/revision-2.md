Apruebo: el código cumple el plan sellado y la verificación de MiniMax coincide con el diff y los tests. No ejecuté nada; el extracto de `verificacion.txt` (408 KB) lo hizo un subagente de solo lectura y lo crucé con el código y los tests.

## Verificación

- **Tareas 1 a 7:** cada una tiene su par rojo → verde, y los rojos intermedios quedaron corregidos por un verde posterior del mismo comando.
- **Postgres real:** la corrida final en la imagen da 88 passed sin saltos, así que la copia, el `pg_dump` real y la restauración sí se ejercieron. En el host los 15 saltos son todos «sin la extensión pdo_pgsql», como prevé el plan.
- **Tarea final:** `tests/Generador` 780 passed, 15 skipped y 1 risky (`CiDelNucleoTest`, ajeno al carril); PHPStan `[OK] No errors`; Pint passed; `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector` 0 ALTO / 0 MEDIO / 12 BAJO.
- **Ítems de la revisión 1 (PHPStan de la tarea 6):** resueltos. El comando literal del plan sale con 1 porque el `ignoreErrors` de `phpstan.neon:117-120` no calza al analizar solo `generador/Graduar`; lo comprobé en el archivo, es un defecto del plan y no del código. MiniMax retiró la marca sin borrar la salida y corrió PHPStan sobre todo el repo, que es un superconjunto y sale limpio. No tocó `phpstan.neon`.

## Revisión contra el plan

- **Contrato:** nombres, firmas, mensajes exactos y orden de pasos de las tareas 1 a 7 coinciden con el plan.
- **Tests:** cubren los casos del plan y prueban comportamiento real (PII ausente en destino, datos e informe; FK, secuencias, idempotencia, origen intacto; SQLSTATE sin valores).
- **Seguridad:**
  - Credenciales: entran solo por entorno y nunca van en argv; las `GRADUAR_*_URL` no se heredan a `pg_dump`.
  - SQL: identificadores entre comillas y valores parametrizados.
  - Mensajes: ningún `getMessage()` de PDO llega a un motivo; el stderr de `pg_dump` sale con `PGPASSWORD` redactada.
  - Archivos: temporales exclusivos en 0600 y sin seguir enlaces.
  - Ids de módulo: se validan antes de nombrarlos en un mensaje.
- **Alcance:** un solo archivo de G1 fuera de las tareas 6 y 7: `generador/Graduar/ErrorDeGraduacion.php:24` gana `motivo()`. Es la salida mínima al choque entre el candado `SinFugasEnDatosTest` (prohíbe `getMessage()` en `Datos/`) y la necesidad de convertir el error en motivo; está declarado en el commit. Lo acepto.

## Observaciones no bloqueantes (para un carril siguiente)

1. `generador/Graduar/Datos/Anonimizador.php:138` — la guarda «el candidato es igual a la entrada normalizada» no puede cumplirse para Rut ni Teléfono: el candidato lleva guion o `+569` y la entrada normalizada no. Un RUT o teléfono podría salir idéntico al real con probabilidad del orden de 1e-8 por valor. Corrección: comparar el candidato normalizado igual que la entrada.
2. `generador/Graduar/Datos/ReglasDeAnonimizacion.php:28,125` — riesgo de privacidad que viene del plan. `information_schema.columns.data_type` devuelve `USER-DEFINED` para `citext`, no `citext`. Una columna `citext` del registro termina anulada o rechazada (falla segura), pero una que no está en el registro (un `email citext` de una tabla sin modelo) no entra a la red por nombre y se copia en claro a la base de verificación. Corrección: leer `udt_name` cuando `data_type` es `USER-DEFINED`.
3. `generador/Graduar/Datos/VolcadorPgDump.php:62` — si el proceso muere sin limpiar, queda `volcado.dump.tmp` con datos reales (0600) y las corridas siguientes fallan con «no se pudo crear el archivo temporal» hasta borrarlo a mano. Conviene decirlo en el mensaje o en el runbook.
4. `generador/Graduar/Datos/UrlPostgres.php:79,108` — el usuario de la URL no se valida y entra a `redactada()`, que llega al motivo de un fallo de conexión. Riesgo bajo (la URL la arma el operador); bastaría la misma lista corta de caracteres que el host.
5. El comando acotado de PHPStan de la tarea 6 no puede pasar en este repo: en planes futuros, usar el análisis completo.

VEREDICTO: APROBADO
