Revisión parcial (el código de producción ya está leído; siguen corriendo los tres contrastes de `verificacion.txt` y de los tests contra el plan, y la lista definitiva sale cuando terminen). Hallazgos confirmados hasta ahora:

1. `generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:268` — `motivoTrasBorrar()` solo borra `volcado.dump` si `$this->volcadoIniciado` es `true`. El plan (paso 8, «Regla general») exige el borrado ante un rechazo **por cualquier motivo** si el archivo existe. Un rechazo temprano (entorno, contenedor no efímero, binlog, tablas ajenas) deja en claro, y sin decirlo, un `volcado.dump` de una corrida anterior.
2. `generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:106` — `(string) hash_file(...)` convierte un fallo en `''` y el paso sigue hasta `ok` con `sha256` vacío. El plan nombra justo ese fallo como caso de rechazo con borrado del volcado.

VEREDICTO: CAMBIOS

Llegó el contraste de `verificacion.txt`: los 34 bloques están completos, no falta ningún comando exigido y la última corrida de cada verde salió 0 (final: 1399 tests, PHPStan sin errores, Pint, `SIN-SKIPS: ok (321 casos)`, escáneres con 0 ALTO). El rojo de la ronda 1 (tarea 3) tiene corrida posterior en verde del mismo comando. Faltan los dos contrastes de tests contra el plan; los dos hallazgos del paso de corte siguen en pie.

VEREDICTO: CAMBIOS

Llegó el contraste de tests de las tareas 1 a 3: no falta ningún caso, pero hay tests debilitados en `PasoCopiaVerificacionMariaDbTest.php` (tres casos que no afirman `ok` o no prueban lo que el plan pide) y uno en `ConexionYEsquemaMariaDbTest.php` (orden de columnas). Falta el contraste de las tareas 4 a 7 para cerrar la lista.

VEREDICTO: CAMBIOS

# Revisión ronda 2 — graduar-g5

**El ítem de la ronda 1 quedó resuelto, pero hay dos defectos en el paso de corte y varios tests que no prueban lo que el plan pide.** No ejecuté nada; el contraste de los tests y de `verificacion.txt` lo hicieron subagentes de solo lectura, y el código de producción lo leí yo completo.

Ronda 1 (rojo en tarea 3, `pest-mariadb.sh … Datos/MariaDb`): el mismo comando tiene corrida posterior con exit 0 (210 casos, `SIN-SKIPS: ok`) y el comando exigido por el plan (`… Datos`) está en verde en las tareas 3, 4, 7 y final.

`verificacion.txt` contrastado: 34 bloques completos, ningún comando exigido falta y la última corrida de cada verde salió 0. Final: 1399 tests, PHPStan `[OK] No errors`, Pint, `SIN-SKIPS: ok (321 casos)`, `ContenedorDePasoRealTest` 4/4, npm 121/121, escáneres con 0 ALTO.

## Cambios pedidos

1. **`generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:268`** — `motivoTrasBorrar()` solo borra `volcado.dump` si `$this->volcadoIniciado` es `true`. El plan (paso 8, «Regla general») exige el borrado ante un rechazo **por cualquier motivo** si el archivo existe. Hoy un rechazo temprano (falta una variable, contenedor no efímero, binlog, tablas ajenas, tipos sin equivalente) deja en claro, y sin decirlo, un volcado de una corrida anterior.
   - Corrección: quitar la condición `! $this->volcadoIniciado` (y la propiedad si queda sin uso).
   - Test nuevo en `PasoVolcadoCorteMariaDbTest.php`: con un `graduacion/volcado.dump` puesto por el caso y sin `GRADUAR_CORTE_MARIADB_CONTENEDOR`, el rechazo es el exacto de esa variable y el archivo ya no existe. Con el archivo como enlace duro, el motivo termina en `; no se pudo borrar volcado.dump: borrarlo a mano, tiene datos reales`.

2. **`PasoVolcadoCorteMariaDb.php:106`** — `(string) hash_file('sha256', $archivo)` convierte un fallo en `''`; el paso registra `volcar-datos` y devuelve `ok` con `sha256` vacío. El plan nombra justo ese fallo como rechazo con borrado.
   - Corrección: si `hash_file` no devuelve 64 hex, lanzar `ErrorDeGraduacion('no se pudo calcular la huella del volcado')`; el `rechazar()` existente borra el volcado.
   - Test: después del volcado, el archivo queda ilegible o ausente → `ok === false`, sin `volcado.dump`, `datos.json` sin `volcar-datos`.

3. **`tests/Generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDbTest.php:335-382`** (conexión muerta durante el volcado) — el guion traga el fallo del `KILL` (`catch (Throwable) {}`, línea 343) y `mariadb-dump-falso` ignora su código de salida. Si no se mata ninguna conexión el caso pasa igual: es el camino feliz.
   - Corrección: el guion escribe en `FALSO_DIR` cuántas conexiones mató y el caso afirma que fueron al menos una.

4. **`tests/Generador/Graduar/Datos/MariaDb/PasoCopiaVerificacionMariaDbTest.php`** — tres casos pasan aunque el paso no copie nada o no prueban lo pedido:
   - `:89-104` (ningún dato personal llega): agregar `expect($r->ok)->toBeTrue()`, que `graduacion/datos.json` existe y que `clientes` del destino tiene 3 filas.
   - `:106-115` (FK con seudónimos): afirmar `$r->ok`, que hay 3 ruts y que el email del cliente 1 es una cadena no vacía distinta del original (hoy `false === false` pasa con destino vacío).
   - `:164-190` (el origen no se escribe): el plan pide md5 igual antes y después **con el usuario dueño**, y además `ok` con rol de solo lectura. Hoy solo corre con el rol de solo lectura, donde el md5 es trivialmente igual. Agregar la primera corrida con el dueño.

5. **`tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php`**
   - `:1258-1383`: el plan exige que en **todos** los rechazos posteriores a `add` la cola termine en `remove` y no queden `arbol`, `home` ni `portabilidad.xml`. Solo el caso `omitido` (`:1385-1397`) lo afirma. Agregar esas aserciones a los casos de enlaces, «no es el del scaffold», reescritura, código de salida y reportes.
   - `:1207-1210`: afirmar con `toBe` las **cinco** `PORTABILIDAD_MARIADB_*` (hoy solo `_DATABASE` y `_PORT`; faltan `_HOST`, `_USERNAME` y `_PASSWORD`).

6. **`tests/Generador/Graduar/PasosPorMotorTest.php:85-87`** — «el estado no se reutiliza entre motores» no puede fallar: la corrida `postgres` va sin URLs y espera `falta GRADUAR_ORIGEN_URL`, el mismo motivo que da el paso de MariaDB.
   - Corrección: correr `postgres` con las URL de la segunda corrida (`127.0.0.1:1`) y afirmar que el motivo empieza con `no se pudo conectar a` y no es `GRADUAR_VERIFICACION_URL tiene que ser una URL mariadb://`.

7. **Aserciones más laxas que el «exactamente» del plan:**
   - `PasoVolcadoCorteMariaDbTest.php:222` (binlog): las líneas del registro que no empiezan por `env:` deben ser `toBe(['--no-defaults', '--version'])`.
   - `ContenedorDePasoTest.php:44`: `array_slice($l, 0, 4)` no detecta un quinto argumento; mismo filtro y `toBe(['inspect', '--type', 'container', 'graduar-paso'])`.
   - `ConexionYEsquemaMariaDbTest.php:97-109`: afirmar con `toBe` los 18 nombres de `columnas('muestras')` en el orden del `CREATE` (hoy solo el conteo y `[0]`).

## Observaciones que no bloquean

- El `--rojo` de la tarea 1 falló por `DatasetMissing` (defecto del test, ningún caso corrió), no por aserción.
- Cinco verdes intermedios en rojo siguen en `verificacion.txt` sin `VERIFICAR-RETIRADO`; todos tienen corrida posterior del mismo comando con exit 0.
- `CorridaDeCompuerta.php:36` agrega `; regenerar el MVP con el scaffold actual antes de graduar` al motivo «exacto» de la Tarea 6. Es lo que pide la decisión C3 de César; lo doy por bueno.
- `MariaDbDePrueba.php:171-204` usa `mezclarInspeccion` en vez de `array_replace_recursive`. Es necesario para poder quitar claves; debería quedar anotado en `reporte.md`.
- `MotivoDePdo.php:18`: sin copiador dice «Postgres» aunque la sentencia que falló fuera de MariaDB (la consulta de `@@hostname`).
- Seguridad: sin inyección (identificadores citados, procesos por arreglo), sin secretos ni URL con credenciales en los archivos nuevos, entorno de lista blanca correcto. Solo se tocaron los archivos de G2–G4 que el plan autoriza.
- `log.txt` muestra 7 commits, uno por tarea y sin atribución a IA; `sin-commit.txt` está vacío.

VEREDICTO: CAMBIOS
