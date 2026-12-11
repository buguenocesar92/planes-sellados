Apruebo: no hay cambios desde `8bf481d` (el `diff-incremental.patch` está vacío y el árbol está limpio), la revisión 2 no dejó ítems de CAMBIOS que corregir, y la verificación sigue coincidiendo con el código.

No ejecuté nada. `verificacion.txt` (4207 líneas) lo leyeron completo dos subagentes de solo lectura, en tramos solapados, y yo releí los cuatro archivos sensibles.

## Ítems de la revisión anterior

- **Ítems de CAMBIOS:** ninguno pendiente; la revisión 2 terminó en APROBADO.
- **Observaciones no bloqueantes 1 a 5 de la revisión 2:** siguen sin tocar, como corresponde a un carril siguiente. No las convierto en CAMBIOS: ninguna contradice un criterio del plan sellado.

## Verificación contrastada

- **Tareas 1 a 7:** cada una tiene su rojo y un verde posterior del mismo comando. Los tres no-rojos que fallaron (líneas 642, 1283 y 1681) quedaron cubiertos por un verde idéntico después.
- **PHPStan de la tarea 6:** el comando literal del plan (`… generador/Graduar`, línea 2503) sale con 1 y está marcado `VERIFICAR-RETIRADO` sin borrar la salida. Su único error es el patrón `ignoreErrors` de `presets/inertia-react` que no calza al analizar solo esa carpeta; no hay errores de código. Lo reemplaza el análisis completo (línea 4201, `[OK] No errors`). Es la misma desviación que la revisión 2 ya aceptó como defecto del plan.
- **Tarea final:**
  - `tests/Generador` en el host: 780 passed, 15 skipped, 1 risky (línea 3844). Los 15 saltos son todos «sin la extensión pdo_pgsql»; el risky es `CiDelNucleoTest`, ajeno al carril.
  - PHPStan `[OK] No errors` y Pint `passed`.
  - Postgres real en la imagen: 88 passed sin saltos (línea 3959), así que la copia, el `pg_dump` real y la restauración sí se ejercieron.
  - `red-team-fuzzer`: 0 ALTO, 0 MEDIO.
  - `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 12 BAJO, todos de tamaño de clase o método; el plan ya decidió que no amerita patrón.
- **Bloques:** todos tienen inicio y fin emparejados; ninguno quedó interrumpido.

## Código releído contra el plan

- `generador/Graduar/Datos/PasoCopiaVerificacion.php`:
  - Sigue los pasos 1 a 12 en el orden del plan.
  - Los motivos de `PDOException` llevan solo SQLSTATE, fase y tabla.
  - Los identificadores van entre comillas y los valores con bind por tipo.
  - El origen se lee en una sola foto de solo lectura, con `ROLLBACK` en `finally`.
- `generador/Graduar/Datos/PasoVolcadoCorte.php`:
  - Los rechazos por modo y motor salen antes de leer el entorno.
  - La versión del `pg_dump` se compara con la del servidor.
  - Las credenciales viajan solo por `variablesPg()`; en argv van el snapshot y las exclusiones.
- `generador/Graduar/Datos/VolcadorPgDump.php`:
  - El proceso se arma con arreglo.
  - El temporal se crea exclusivo en 0600 y se borra si falla.
  - El stderr sale con `PGPASSWORD` redactada y cortado a 200.
  - Las `GRADUAR_*_URL` no se heredan al hijo.
- `generador/Consola/ComandoGraduar.php:75-84,112`: `pasosPorOmision($modo)` y `$this->pasos ?? …` quedan como pide la tarea 7.

Sin secretos en código ni cambios fuera de alcance nuevos.

VEREDICTO: APROBADO
