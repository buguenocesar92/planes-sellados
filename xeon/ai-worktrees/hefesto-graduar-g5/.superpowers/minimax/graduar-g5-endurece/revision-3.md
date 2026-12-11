**Revisión ronda 3 — `graduar-g5-endurece`**

Sin ítems de cambios. `diff-incremental.patch` está vacío: no hay código nuevo desde `a862e90e`, y la ronda 2 no dejó ítems pendientes, así que no hay nada que marcar `[REPETIDO]`.

Volví a leer el código de producción en el repo y los cierres de todos los bloques de `verificacion.txt`. No comparé de nuevo los archivos de test contra el texto del plan: eso lo hizo la ronda 2 y no cambiaron.

**Contraste con el plan**

- **Tarea 1 (`VolcadorMariaDbDump.php:71-92`)**: cumple el contrato.
  - Cada escritura pasa por `EscrituraDeVolcado::escribir`, que lanza el motivo exacto ante `false` o `0`.
  - Hay un único `catch (Throwable $e)` que hace `stop(0)`, cierra, borra el `.tmp` y relanza la `ErrorDeGraduacion` o conserva `NO_SE_PUDO`.
  - `fflush` y `fclose` se llaman siempre y se comprueban antes de `isSuccessful()`.
- **Tarea 2 (`VolcadorPgDump.php:72-92`)**: misma estructura y mismo motivo; conserva el mensaje de «instalar postgresql-client» y el de `pg_dump falló`. El ayudante `generador/Graduar/Datos/EscrituraDeVolcado.php` es una clase `final` estática, como permite el plan.
- **Tarea 3 (`ContenedorDePaso.php:87-152`)**: cumple el contrato.
  - `dockerHostLocal()` se resuelve fuera del `try` que traduce a `NO_INSPECCIONA`.
  - El candidato sale del constructor y, si no, del proceso; la regex es `#^unix:///\S*$#` y el motivo no repite el valor.
  - El respaldo es el socket de `XDG_RUNTIME_DIR` si existe, y si no `/var/run/docker.sock`.
  - El entorno del hijo es `EntornoDeLista::para(['PATH', 'HOME'], ['DOCKER_HOST' => $dockerHost] + $this->entorno)`.
  - El docblock de la clase está actualizado y `docker-falso` coincide con el fixture del plan.
- **Alcance y commits**: tres commits, uno por tarea, con los mensajes del plan y sin atribución a IA. No hay secretos en el código.

**Verificaciones (dato de MiniMax, contrastado con el código)**

| Bloque | Registrado | Esperado |
|---|---|---|
| Tarea 1 rojo / verde | 4 fallos y 1 pasa (15,11 s) / 15 pasan, «detiene» en 0,07 s, `exit=0` | coincide |
| Tarea 2 rojo / verde | 3 fallos y 1 pasa / 10 pasan, 2 omitidos por falta de Postgres, `exit=0` | coincide |
| Tarea 3 rojo / verde / modo | 10 fallos / 37 pasan, `exit=0` / `exit=0` | coincide |
| Final 1, suite | 1420 pasan, 69 omitidos, 1 risky, `exit=0` | sin fallos |
| Final 2, PHPStan | `[OK] No errors` | coincide |
| Final 3, Pint | `passed` | coincide |
| Final 4, bases reales | `SIN-SKIPS: ok (343 casos, ninguno omitido)` | coincide |
| Final 5, contenedor real | 4 pasan, sin skip ni warning | coincide |
| Final 6 y 7, escáneres | 0 ALTO, 0 MEDIO (32 BAJO en el detector) | coincide |
| Final 8, limpieza | `exit=0` | coincide |

El «1 risky» de la suite es `CiDelNucleoTest` («cada excepción del conmutador nombra un job que existe»), ajeno a este diff. Las tres marcas extra con `tarea=4` repiten bloques ya registrados con `final` y no contradicen nada.

**Observaciones de seguridad, no bloqueantes**

- `ContenedorDePaso.php:95`: una `DOCKER_CONTEXT` pasada por el constructor llegaría al hijo. No abre el hueco porque `DOCKER_HOST` fijado manda, y el constructor solo lo usan los dobles de prueba.
- `ContenedorDePaso.php:129`: `$` en la regex admite un salto de línea final. Sigue siendo `unix:///`, así que no permite un host remoto; es la regex literal del plan.
- `ContenedorDePaso.php:129` y `:137`: se acepta cualquier ruta `unix:///…` sin comprobar que sea un socket real. El plan lo deja en «Fuera de alcance».

VEREDICTO: APROBADO
