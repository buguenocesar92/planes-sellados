**Revisión ronda 1: `seg-rastro-sello-al-segundo`**

Sin ítems de CAMBIOS. Contrasté el plan contra `diff.patch`, el estado real de los tres archivos y `verificacion.txt`. No ejecuté nada: los tests existentes los recorrí a mano contra la regla nueva.

**Tarea 1 (`e2e/android/medicion-del-rastro.ts`)**
- **Opción nueva:** `resolucionDelSelloMs` está en `OpcionesDeMedicion` con el comentario pedido y se valida en el mismo bucle y con el mismo mensaje que `holguraDeSelloMs` y `corredorM` (líneas 215-223).
- **Emparejamiento:** las candidatas se recorren de la más temprana a la más tardía y la fila va a la primera cuyo tramo la contiene, con las reglas de antes (líneas 238-267). Sin candidatas cuenta en `filasSinVentana`; con candidatas y ninguna que la contenga, en `filasFueraDeTramo`.
- **Resolución 0:** la condición se reduce a la única ventana que contiene el sello, es decir, la regla anterior.
- **Adelanto y demora:** se siguen calculando con el sello sin sumar la resolución (líneas 291-292).
- **Diagnóstico:** `FilaNoEmparejada` está exportado, tiene exactamente las cinco claves, todas numéricas o `null`, y ninguna coordenada. El índice es 1-based y de la última candidata; las distancias van a un decimal.
- **Doc de `medirRastro`:** explica el intervalo y por qué se elige la primera ventana.

**Tests (`e2e/tests/medicion-del-rastro.vitest.ts`)**
- Los cinco tests 13–17 están textuales al plan.
- De los existentes solo cambió `OPC`/`OPCIONES`; ninguna aserción previa fue tocada.
- Recorridos a mano, los tests 1–12 y el «13. contadores» siguen dando lo mismo con la regla nueva (en el 9 el intervalo queda entero antes de la holgura).
- El test 14 cobra que la resolución 0 conserva la regla anterior, y el 15 que una lectura atrasada una fijación entera sigue viéndose como duplicado más pérdida.

**Tarea 2 (`e2e/android/rastro-pantalla-apagada.spec.ts`)**
- `resolucionDelSelloMs: 1000` con su comentario (líneas 412-413).
- Una sola línea condicional `RASTRO no emparejadas:` con el JSON (líneas 474-476).
- Nada más cambia en el spec y no se agregan coordenadas.

**Verificación (`verificacion.txt`)**
- **Rojo de la tarea 1:** fallan 13, 16 y 17 y pasan 14 y 15, que es lo que da el código anterior.
- **Verde de la tarea 1:** 37 de 37. Un `tsc` intermedio salió con 1, pero el último bloque del mismo comando sale con 0.
- **Tarea 2 y final:** `tsc` con salida 0, Vitest 80 de 80, `red-team-fuzzer` sin hallazgos y `universal-pattern-detector` con 0 ALTO, 0 MEDIO y 3 BAJO. Los tres BAJO son por tamaño de archivo y de método, ajenos a esta tarea.
- Todos los bloques tienen inicio y fin, y los comandos son los del plan.

**Alcance y seguridad**
- Solo tres archivos, todos bajo `e2e/`. No se tocan la app, el servidor, `clasificarFilas`, los workflows ni los valores de `holguraDeSelloMs` y `corredorM`.
- Dos commits con los mensajes exactos del plan y sin atribución a la IA.
- Sin secretos ni datos personales: lo que se imprime son solo números.

**Observaciones no bloqueantes**
- `medicion-del-rastro.ts:244`: el borde superior del intervalo es abierto (`inicioDeVentana(i) < hasta`), mientras el paso 2 del plan escribe `[a, b]` cerrado. Coincide con el comentario del propio plan (`[registradoEnMs, registradoEnMs + resolucion)`) y solo difiere cuando el inicio de una ventana cae exactamente en `sello + resolución`. Ningún test depende de ese borde.
- `medicion-del-rastro.vitest.ts:267` y `:319`: quedan dos tests con el número «13.». Viene de la numeración que dictó el plan; renumerar el de contadores a «18.» sería cosmético y puede ir en otra pasada.

VEREDICTO: APROBADO
