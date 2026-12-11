**Revisión ronda 2 — `graduar-g5-endurece`**

Sin ítems de cambios. El diff cumple el plan en las cuatro tareas y `verificacion.txt` coincide con la salida esperada en los bloques que leí.

No tuve acceso a la lista de la ronda 1, así que no puedo marcar nada como `[REPETIDO]`. Tampoco leí entero `verificacion.txt` (2925 líneas): leí todas las marcas de las tareas 1–3 y los cierres de los ocho bloques `final`, pero del cuerpo de la suite completa y de `pest-mariadb.sh` solo muestras.

**Contraste con el plan**

- **Tarea 1 (`VolcadorMariaDbDump.php:71-92`)**: cumple el contrato.
  - Cada escritura pasa por `EscrituraDeVolcado::escribir`, que lanza el motivo exacto ante `false` o `0`.
  - Hay un único `catch (Throwable $e)` alrededor de `run()`: hace `stop(0)`, cierra, borra el `.tmp` y relanza la `ErrorDeGraduacion` o conserva `NO_SE_PUDO`.
  - `fflush` y `fclose` se llaman siempre y se comprueban antes de `isSuccessful()`.
- **Tarea 2 (`VolcadorPgDump.php:72-92`)**: misma estructura, mismo motivo, y el mensaje de «instalar postgresql-client» se conserva. El ayudante compartido `generador/Graduar/Datos/EscrituraDeVolcado.php` es una clase `final` con métodos estáticos, como permite el plan.
- **Tarea 3 (`ContenedorDePaso.php:87-152`)**: cumple el contrato.
  - `dockerHostLocal()` se resuelve fuera del `try` que traduce a `NO_INSPECCIONA`.
  - El candidato sale del entorno del constructor y, si no, del proceso; la regex es `#^unix:///\S*$#` y el motivo no repite el valor.
  - El respaldo es el socket de `XDG_RUNTIME_DIR` si existe, y si no `/var/run/docker.sock`.
  - El entorno del hijo es `EntornoDeLista::para(['PATH', 'HOME'], ['DOCKER_HOST' => $host] + $this->entorno)`.
  - El docblock de la clase está actualizado y `docker-falso` sigue en `100755` con el bloque `FALSO_VALORES` en su sitio.
- **Tests**: los cuatro archivos de test y `DiscoLleno.php` coinciden con el texto del plan.
- **Alcance**: el diff toca solo los 9 archivos previstos. Los tres commits van uno por tarea, con los mensajes del plan y sin atribución a IA.

**Verificaciones (dato de MiniMax, contrastado con el diff)**

| Bloque | Resultado registrado | Esperado por el plan |
|---|---|---|
| Tarea 1 rojo | 4 fallos, 1 pasa (15,11 s el de «detiene») | coincide |
| Tarea 1 verde | 15 pasan, «detiene» en 0,07 s, `exit=0` | coincide |
| Tarea 2 rojo | 3 fallos, 1 pasa | coincide |
| Tarea 2 verde | 10 pasan, 2 omitidos por falta de Postgres, `exit=0` | coincide |
| Tarea 3 rojo | 10 fallos | coincide |
| Tarea 3 verde | 37 pasan, `exit=0`; modo del doble `exit=0` | coincide |
| Final 1, suite | 1420 pasan, 69 omitidos, 1 risky, `exit=0` | sin fallos |
| Final 2, PHPStan | `[OK] No errors` | coincide |
| Final 3, Pint | `passed` | coincide |
| Final 4, bases reales | `SIN-SKIPS: ok (343 casos, ninguno omitido)` | coincide |
| Final 5, contenedor real | 4 pasan, sin skip ni warning | coincide |
| Final 6 y 7, escáneres | 0 ALTO, 0 MEDIO (32 BAJO en el detector) | coincide |
| Final 8, limpieza | `exit=0` | coincide |

En la muestra leída de la suite el único aviso está en `CiDelNucleoTest`, ajeno a este diff; no localicé a qué test corresponde el «1 risky» del total. Hay tres marcas extra con `tarea=4` (PHPStan, Pint, árbol limpio) que repiten bloques ya registrados con `final`; sobran pero no contradicen nada.

**Observaciones de seguridad, no bloqueantes (el plan ya las acepta o las deja fuera)**

- `ContenedorDePaso.php:95`: lo que llegue por el constructor en `$this->entorno` pasa al hijo tal cual, incluida una eventual `DOCKER_CONTEXT`. No abre el hueco porque `DOCKER_HOST` fijado manda, pero el «ninguna otra `DOCKER_*`» solo vale para el entorno heredado del proceso.
- `ContenedorDePaso.php:129`: cualquier `unix:///…` se acepta, también un socket que no sea el del daemon real. Validar que sea un socket de verdad está en «Fuera de alcance».
- El `.tmp` parcial se borra con `unlink`, sin sobrescritura; también fuera de alcance.

VEREDICTO: APROBADO
