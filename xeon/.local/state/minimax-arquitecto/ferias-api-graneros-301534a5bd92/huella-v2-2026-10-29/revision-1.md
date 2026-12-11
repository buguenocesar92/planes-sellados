**Revisión ronda 1: huella-v2 (`5d45025..e560081`)**

Las tareas 1, 2 y 3 están bien en lo esencial:

- **Tarea 1:** el UPDATE solo escribe si `properties` sigue igual a lo leído. Si no, relee una vez, reintenta y, si vuelve a fallar, omite la fila. Las cuentas que no son texto quedan intactas y `down()` lanza. El test de concurrencia (`DB::listen` con 1 y 2 escrituras) prueba de verdad que no se pisa la escritura ajena. Hay rojo y verde registrados.
- **Tarea 2:** con `mixed` y la llave fija, ningún array se convierte en «Array». El vector fijo confirma que la llave de un correo de texto no cambió.
- **Tarea 3:** el test ejecuta el `boot()` real del proveedor. MiniMax registró además una mutación que lo deja en rojo.
- **Verificación:** Pint, PHPStan y el Pest completo terminan con `EXIT=0`. La primera corrida contra 8002 falló por conexión rechazada; luego se repitió con MariaDB 13551 y Redis 36998 desechables y pasó: 1067 tests correctos y 11 omitidos. El comando de esa segunda corrida no queda en el archivo; solo el encabezado. No hay cambios fuera de alcance ni secretos en el código.

**CAMBIOS**

1. **Falta la Tarea 4: no está implementada ni anotada.** `app/Support/Seguridad/HuellaDeCuenta.php:37` sigue siendo `mb_strtolower(trim($correo))`, que no trata NBSP ni BOM. El diff no toca ese archivo, no hay un test de vector fijo y en `verificacion.txt` no hay sección T4: se pasa de «T3 rojo (mutación…)» (línea 411) a «T5 pint» (línea 438). Ningún commit la menciona.
   - **Corrección esperada:** una de estas dos opciones.
     - **(a) Implementarla:** en `normalizar()`, aplicar `preg_replace('/[\p{Z}\x{00A0}\x{FEFF}]+/u', ' ', $correo)` antes de `trim`. En `tests/Feature/HuellaDeCuentaTest.php`, agregar un test con un vector `hash_hmac` literal precalculado que demuestre que `'quien@ejemplo.cl'` da la misma huella que antes, y otro que demuestre que `"quien@ejemplo.cl\u{00A0}"` da la misma huella que sin NBSP. Hacer un commit propio y registrar la salida del test (rojo y verde) en `verificacion.txt`.
     - **(b) No implementarla:** si se concluye que cambiaría huellas ya guardadas de correos con NBSP o BOM (hoy `trim` no los quita), dejarlo anotado en `verificacion.txt` bajo `### T4`, con el motivo concreto.

2. **La migración borra `cuenta` aunque sea texto en blanco, y el plan dice que solo se borre si es texto no vacío.** Está en `database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php:156-169`: si `cuenta` es `'   '`, igual hace `unset` y guarda `cuenta_hash: null`. El test `tests/Feature/SeudonimizarCorreosDelRegistroTest.php:118-126` («un correo en blanco se borra y no genera huella») fija ese desvío.
   - **Corrección esperada:** en `sinCorreo()`, devolver `null` sin escribir cuando `trim($correo) === ''`, igual que con los tipos no string, y contarlo si corresponde. Ajustar ese test para que espere la fila intacta (`properties` idéntico byte a byte a lo insertado). Si se quiere mantener el comportamiento actual, justificarlo explícitamente en `verificacion.txt` como desvío del plan.

VEREDICTO: CAMBIOS
