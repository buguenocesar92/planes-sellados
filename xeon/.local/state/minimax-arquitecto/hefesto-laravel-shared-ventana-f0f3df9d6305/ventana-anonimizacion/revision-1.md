**Revisión de la ronda 1: `ventana-anonimizacion`, contra el plan sellado**

No hay ítems de CAMBIOS.

**Cumplimiento del plan**
- **Tarea 1.** Los 6 tests (1a, 1b, 1b2, 1c, 1c2 y 1c3) están al final de cada archivo, tal como los da el plan, y no agregan ningún `use`. El rojo tiene la forma exacta: `5 failed, 1 passed` y `Unknown named parameter $desde`. El que pasa es 1c2, que es la red de compatibilidad.
- **Tarea 2.**
  - La firma es `desvincular(Model $titular, ?CarbonInterface $desde = null)`. La ventana se pasa a la zona de la app con `Carbon::instance()->setTimezone()`, que copia el objeto y no muta el del llamador (`src/Privacidad/Bitacora.php:311`).
  - En `AplicarRetencion.php:316` y `Supresiones.php:299`, `$instante = now()` es la primera sentencia de la transacción. En la supresión va antes de `acoger()`, como pedía la crítica 1.
  - El docblock incluye la frase literal y el `@param`.
- **Tarea 3.**
  - `truncarAlDia()` está implementado como en el plan:
    - nunca toca `created_at` ni las columnas de `InmutabilidadEnBaseDeDatos::COLUMNAS`;
    - solo toca valores entre la ventana y ahora;
    - el piso es el `created_at` de la fila;
    - recibe la `Connection` concreta.
  - Se llama solo sobre las filas con `created_at < $ventana`, antes de `suprimirArchivos()` y mientras `titular_id` sigue puesto (`Bitacora.php:351`). Para la persona se llama después del `foreach` (`:385-391`).
  - Los textos de CHANGELOG, `modulo.md`, el stub de la EIPD y el docblock de `TitularDeDatos` coinciden con el plan.
- **Criterios de aceptación.**
  - Hay 3 commits, con los mensajes del plan.
  - El diff solo agrega líneas en los tests, así que ningún test existente se modificó.
  - No hay archivos fuera de la lista declarada.

**Verificaciones**

Leí `verificacion.txt` y lo contrasté con el diff. Todos los bloques `inicio` tienen su `fin`, y los conteos coinciden con lo que espera el plan:
- El rojo de la Tarea 3 da `3 failed, 1 passed`.
- Los verdes dan `6 passed` y `4 passed`.
- La repetición ×5 exige `12 passed` y sale con exit 0.
- `tests/Privacidad` pasa con 471 tests en la Tarea 2 y 475 en la Tarea 3 (14 saltados en ambas, por motor).
- PHPStan da `[OK] No errors`.
- `red-team-fuzzer` da 0 ALTO y 0 MEDIO; `universal-pattern-detector` da 0 ALTO, 0 MEDIO y 11 BAJO, que son olores de diseño.
- La comprobación del árbol, de los 3 commits y de la lista exacta de archivos sale con exit 0.
- No hay ninguna línea `(0 assertions)`.
- La suite completa local da `1 risky, 15 skipped, 740 passed`. El risky es el de `correo:probar`, que el plan declara fuera de alcance.
- La verificación remota da `EVIDENCIA ESTRICTA OK` en `#20` sobre `1073ef9`, en los tres jobs.

**Seguridad**
- Los nombres de columna que se interpolan vienen del esquema (`getColumns`) y los de tabla, de las constantes `TABLAS` o de `$titular->getTable()`. Ninguno viene de entrada del usuario, y los valores van por binding.
- No hay ruta de IDOR ni de SSRF, y no hay secretos en el código.

**Observación, sin bloqueo**

El plan asignaba al arquitecto la verificación remota, que exige que exista el PR. Según `verificacion.txt` la corrió el constructor, así que el PR #20 ya existe. La evidencia es válida y no cambia el código. Falta, como dice el plan, la aprobación de Codex sobre `6026f8f..PR` antes de fusionar.

VEREDICTO: APROBADO
