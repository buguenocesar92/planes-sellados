**Revisión ronda 1 de `pos-reglas-endurecer`: aprobada, sin cambios pedidos.**

Leí el plan, el diff completo, el log de commits y las secciones de `verificacion.txt` que cubren las seis tareas y la verificación final. Solo cambiaron los cinco archivos de `presets/modulos/pos/src/` y los seis tests nuevos de `tests/Generador/Modulos/Pos/`. No se tocaron tests existentes ni el fixture, y no hay nada fuera de alcance: ni tablas, ni `packages/`, ni `core-rs`. Hay un commit por tarea, con el mensaje del plan y sin atribución a IA.

**Por tarea:**
- **Tarea 1:** el patrón quedó con `\z` (`CadenaDeBitacora.php:89`). El test fue rojo por aserción («not thrown») y después verde. `CadenaDeBitacoraTest` sigue verde.
- **Tarea 2:** `primeraRota` devuelve el índice cuando la fila no es un arreglo y atrapa `InvalidArgumentException|\JsonException`. El PHPDoc quedó como pide el plan y `hash()` ganó `@throws \JsonException`. La línea `json_encode` no cambió y no hay `(array)` ni `get_object_vars`. El rojo fue «lanzó JsonException» y «lanzó Error», como anticipaba el plan.
- **Tarea 3:** la guarda `> PHP_INT_MAX - $subtotal` está justo antes de cada suma, en `TotalesDeVenta` y en `ProrrateoDeDevolucion::presupuestos`. Sigue cubierto el caso que llega justo a `PHP_INT_MAX`. No se agregó `float` ni `round`.
- **Tarea 4:** las guardas van en el orden del plan y la comparación de pendiente es `$aDevolver > $cantidadLinea - $yaDevuelto`. `reembolso` no atrapa `NucleoException`.
- **Tarea 5:** la guarda `$total <= 0` aparece una sola vez, después de la de medio desconocido.
- **Tarea 6:**
  - El lector rechaza una colección opcional que no es lista.
  - Se agregaron los ayudantes `lista`, `id`, `sumar` y `restar`, y `milesimas` controla el rango.
  - Ya no queda ningún `(string) (` en `CuadraturaDeOrigen.php`.
  - El fixture no cambió y `OrigenDelMvpTest` sigue verde.

**Tests:** los seis archivos son copia literal del plan. Cada rojo registrado falló por la aserción, como el plan describe, y luego pasó a verde.

**Verificación final, pasos 1 a 4:** todo verde según `verificacion.txt`, que contrasté con el diff.
- La carpeta `Pos`: 122 tests, 417 aserciones. Salen como «warnings» por un `file_get_contents` del entorno, pero todos con exit 0.
- `pint --test`: pasa.
- `red-team-fuzzer`: 0 hallazgos altos o medios.
- `universal-pattern-detector`: solo 7 de nivel bajo, en archivos que esta ronda no tocó (`RolCaja.php` es uno). El plan ya decidió no aplicar patrón.

**Una desviación, aceptable:** `sumar` y `restar` (`CuadraturaDeOrigen.php:164-180`) revisan el desborde antes de operar, en vez de usar el `! is_int($a + $b)` que trae el plan. Hacen lo mismo, y comprobé a mano los bordes, incluido `$b = PHP_INT_MIN`. Además evitan que PHPStan marque ese `is_int` como comparación siempre falsa. No pido cambiarlo.

**Seguridad:** son guardas de validación sobre funciones puras. No hay entradas a red, consultas, rutas ni secretos, así que no aplica inyección, IDOR ni SSRF.

**Pendiente, y te toca a ti como arquitecto, no a MiniMax:** el paso 5 de la verificación final. Hay que empujar la rama, abrir el PR y registrar con `verificar.sh` los checks del CI. PHPStan nivel 8 solo corre ahí y todavía no hay evidencia; si sale en rojo, la ronda vuelve al constructor.

VEREDICTO: APROBADO
