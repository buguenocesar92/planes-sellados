# Reporte — nucleo-caja-r2 (Tareas 2–5 del módulo `caja`)

Rama `feature/nucleo-caja`. Base del r2: `e4639be0` (Tarea 1 ya commiteada).

## Qué se construyó

| Tarea | Commit | Qué |
|---|---|---|
| 2 | `5852ea78` | Sesiones de caja, movimientos manuales, cuadratura de efectivo. Los 7 `->throws` convertidos a `toThrow` dentro del cuerpo + el test de arquitectura `SinThrowsDeModuloTest`. |
| 3 | `fdcfe7b7` | Cobros: pago mixto, vuelto, medios por destino, saldo bajo bloqueo. `SolicitudDeCobro`, `PagoSolicitado`, `ResultadoCobro`. |
| 4 | `4bee1f0a` | Reembolsos, anulaciones por registro inverso, custodia, importados fuera de cuadratura, reverso atómico del crédito. `SolicitudDeReembolso`, `ReversoDeCargo`, `AbonoSuperaElSaldo`, `CargoYaPagado`, fixtures `CuentaCorrienteFalsa` y `AbonoRechazadoDePrueba`. |
| 5 | `460bfe51` | Test del fiado a través del contrato `CuentaCorriente`, atómico con el cobro. |

Verificación final: 62 casos de `caja` en verde (179 aserciones), 73 de `comun` en
verde, PHPStan nivel 8 `[OK] No errors`, `red-team-fuzzer` 0 ALTO / 1 MEDIO (preexistente
de `comun`), `universal-pattern-detector --with-semgrep` 0 ALTO / 0 MEDIO / 21 BAJO.

## Desviaciones y decisiones

1. **El rojo de la Tarea 2 listó un archivo, no dos.** El r2 decía que la marca tenía
   que listar `SesionDeCajaTest.php` y `ActorYAutorizacionTest.php`; listó solo el
   primero, porque `ActorYAutorizacionTest.php` nunca tuvo `->throws` (el plan `nucleo-caja`
   ya lo escribía con `expect(fn () => …)->toThrow(…)`). El mecanismo funciona: el test de
   arquitectura detecta el `->throws` y nombra el archivo que lo tiene. Los 7 `->throws`
   de la Tarea 2 están todos en `SesionDeCajaTest.php` (plan `nucleo-caja`, líneas 340,
   346, 357, 366, 370, 380 y 392).

2. **Las validaciones que dependen del estado van dentro de la operación idempotente.**
   El plan pone la validación del saldo (paso 6) antes del `Idempotencia::ejecutar`
   (paso 9), pero su propio test «la misma clave no cobra dos veces» exige que el
   reintento con la misma clave devuelva el cobro guardado: con el saldo contrastado
   antes, el segundo intento fallaba con `PagoSuperaSaldo` (el primer cobro ya había
   gastado el saldo). Se movieron dentro de la operación idempotente las validaciones
   que dependen del estado —`admiteCobro`, el saldo bajo `lockForUpdate`, la sesión
   abierta y la cuenta corriente enlazada— y quedaron fuera las que dependen sólo de
   la entrada (monto, cuadre de pagos, medios admitidos, referencia). El orden entre
   ellas no cambia, y la autorización sigue siendo lo primero, fuera de la operación
   idempotente: un permiso revocado sigue bloqueando el reintento.

3. **El fiado carga a la cuenta la parte que fue a crédito, no el total del cobro.**
   El plan dice `cargar($clienteId, $monto, $cobro)`. Con un pago mixto (efectivo +
   crédito) eso cargaría al cliente también lo que pagó en efectivo. Se carga el monto
   del pago con medio `credito_cliente`, que en todos los tests del plan coincide con
   el total. Decisión dentro del alcance, documentada aquí.

4. **La auditoría del cobro lleva `medios` (lista), no `medio`.** Un cobro puede tener
   varios medios en un mismo asiento; la lista es la que no pierde información. El test
   del plan (`toContain('transferencia')`) sigue en verde, y la referencia del pagador
   no se audita.

5. **`importarCobro` sólo corre desde consola, y su test se agregó a `CuadraturaTest`.**
   Es la nota del arquitecto (1-dic) que vive en «Fuera de alcance» del plan
   `nucleo-caja`, y el r2 manda seguir también esa sección. La implementación lanza
   `LogicException('importarCobro solo corre desde consola')` desde la web. El test
   fuerza `runningInConsole()` a `false` por reflexión (la propiedad
   `isRunningInConsole` del `Application` es privada y se cachea; `Env::get` no sirve
   para `false`) y lo devuelve a `null` al terminar. El archivo de test del plan no lo
   traía: es el único test agregado al plan.

6. **La auditoría del import usa `causedByAnonymous()`.** El plan dice «registra sin
   causante»; con sólo «no llamar `causedBy`», spatie le pone como causante al usuario
   web autenticado, que es justo lo que la regla global de dev-8a (3-dic) quiere evitar.
   `causedByAnonymous()` deja `causer_id` y `causer_type` en nulo de verdad.

7. **`CuadraturaTest` necesitó el `use` de `DB`.** El archivo del plan usa `DB::table(…)`
   sin importar el facade (funciona por el alias global, como los demás tests del
   repo), pero se añadió el `use Illuminate\Support\Facades\DB;` para no depender del
   alias.

8. **El rojo de la Tarea 5: el primer intento pasó (exit 0) y se reprodujo.** El paso 8
   de `cobrar` (el fiado) lo implementa el plan en la Tarea 3, y la Tarea 4 lo necesita
   (`ReversoDeCreditoTest` cobra a crédito). Al llegar a la Tarea 5 la implementación
   ya estaba, así que el primer `--rojo` dio exit 0: no probó nada. Para tener un rojo
   honesto se quitó el paso 8 de `cobrar` (el `CreditoNoUnavailable` y el `cargar` a la
   cuenta), se corrió el test —4 fallos, exit 1— y se restauró el archivo con
   `git checkout HEAD -- presets/modulos/caja/src/Caja.php`. La marca `rojo=1 exit=0` del
   primer intento queda en `verificacion.txt` (el archivo es de sólo anexar) y la del
   rojo reproducido es `rojo=1 exit=1`.

9. **Se conserva la desviación de la Tarea 2** sobre `SesionCaja`: los montos van en
   `$guarded` y `apertura` tiene `0` crudo por omisión, para que la inserción directa
   que simula la carrera entre dos aperturas llegue a la base y choque con la unicidad
   en vez de morir antes en el `DineroCast`. Quedó anotada en el bloqueo de
   `nucleo-caja` y no se cambió.

## Lo que no se hizo (fuera de alcance, como manda el plan)

- No se tocaron `tests/Pest.php`, `tests/bootstrap.php` ni `phpunit.xml`.
- No se implementó la cuenta corriente real (`nucleo-clientes`), ni `Documento` como
  `Cobrable` (`nucleo-articulos-documentos`), ni el estado `en_cierre` con supervisor,
  ni los recursos Filament, ni informes ni multimoneda.
- No se tocó Docker, ni el cupo de `carga-segura`, ni se hizo push ni PR.

## Notas de los escáneres

`universal-pattern-detector` marca 21 BAJOS (listas largas de parámetros y métodos
extensos en `Caja` y en las solicitudes). Todos son consecuencia de las firmas que fija
el plan, y la evaluación del arquitecto —«¿Amerita patrón? No»— sigue vigente: se
anotan y no se siguen. `red-team-fuzzer` no da hallazgos ALTOS; el MEDIO que reporta es
de `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`, anterior a este r2.
