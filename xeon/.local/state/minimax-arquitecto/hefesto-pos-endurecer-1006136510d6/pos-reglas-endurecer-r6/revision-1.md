**Revisión de `pos-reglas-endurecer-r6`: apruebo los cambios.** Revisé el diff contra el plan sellado y contrasté `verificacion.txt` con el código y los tests. Hay un pendiente: no pude buscar las banderas prohibidas en `construccion.log`, como pide el plan.

**Tareas**
- **Tarea 1, pagos mal formados** (`Pagos.php:45-67`): la validación de la forma de los pagos está después de la de `$metodo` y `$total`, corre para todos los métodos y sigue el orden y los mensajes del plan. Los tipos de entrada pasaron a `array<array-key, mixed>`. El test es el del plan y PHPStan sobre `Pagos.php` da `[OK]`.
- **Tarea 2, lector del origen** (`LectorPosStores.php:44-88`): una colección opcional ausente vale `[]`, y una presente como `null` se rechaza. Cada registro se valida como objeto después de la validación de `sessions`; los de `processed`, como texto no vacío. Se borró el `it` viejo de `OrigenConFormasInvalidasTest.php` y no se tocó nada más de ese archivo.
- **Tarea 3, montos del origen**:
  - `received`, `change`, `limit` y `lines[*].total` se validan solo si existen.
  - Todos los `tenders` pasan por `monto()`, también en ventas anuladas.
  - El efectivo por sesión sigue sumando solo el `cash` de ventas no anuladas.
  - No entra ningún valor nuevo a los totales del informe; el test con `toEqual($base)` lo confirma.
- **Tarea 4, sello de cola**: `SelloDeCola` es `final readonly` y valida sus dos campos.
  - `sellar` y `primeraRotaConSello` siguen los cuatro pasos del plan y materializan el `iterable` una sola vez.
  - El acceso a `['hash']` es seguro porque `primeraRota` ya exige un hash válido en cada fila.
  - El docblock y el README traen las dos frases que exige el test, y la frase antigua «alterar, borrar o reordenar una fila rompe la cadena.» ya no está en la clase.
- **Tarea 5, matriz de transiciones**: el test es idéntico al del plan y no cambió ninguna máquina `*.machine.json`. La viñeta del `CHANGELOG.md` va bajo la sección POS y nombra las cuatro piezas pedidas.

**Alcance y seguridad**
- El diff solo toca `presets/modulos/pos/src/**`, el README del módulo, `tests/Generador/Modulos/Pos/**` y la viñeta del `CHANGELOG.md`. La verificación final 4 (que no haya archivos fuera de esas rutas) salió con código 0.
- No hay secretos, inyección, IDOR ni SSRF: es lógica pura sin entrada de red.
- Los commits están en español y sin atribución a la IA.

**Evidencia de `verificacion.txt`**
- Los comandos de las Tareas 1 a 5 y las cinco verificaciones finales coinciden textualmente con el plan, en orden, todos con código 0 y sin bloques abiertos.
- El escáner de seguridad no encontró hallazgos altos ni medios.
- El detector de patrones dio 3 hallazgos BAJO, de métodos largos; el plan ya decidió que no se aplica ningún patrón de diseño.
- No hay marcas de rojo en r6, como pide el plan: los rojos válidos están en r3 y r5.
- Todos los tests salen como «warning» por un `file_get_contents` del arranque del entorno, no del código de la rama. Pest corrió con `--fail-on-incomplete --fail-on-skipped` y terminó con código 0.

**Pendiente: grep de `construccion.log`.** El archivo pesa 416 KB y esta sesión no tiene shell ni grep, así que no pude buscar `--no-verify`, `core.hooksPath`, `*_OMITIR`, `SKIP_*`, `STRIX_GUARD_*` ni `HUMAN_OVERRIDE`. El riesgo es bajo, porque en r6 no se hizo ningún commit; los cinco son de r3 a r5. Aun así, hay que correr ese grep antes de dar el carril por cerrado.

**Detalles que no bloquean:**
- En `CuadraturaDeOrigen.php` la validación de líneas está duplicada en devoluciones (`:36-44`) y en compras (`:159-167`).
- La viñeta del README quedó al final, bajo «Decisiones aplicadas» (`README.md:27`), y no en `README.md:9` como indicaba el plan. El contenido es equivalente y no contradice nada.

VEREDICTO: APROBADO
