**Revisión de seg-tel-f5b-r3, ronda 1**

La tarea de esta ronda está bien hecha:
- **Revert:** `ff1656aa` es `git revert --no-edit 4a19aac2`, como pide el plan. `Sala.registrarYAsignar.test.tsx` ya no aparece en el diff contra `ac32c474`, así que el archivo ajeno volvió intacto.
- **Verificaciones:** `verificacion.txt` trae las cinco que pide el plan, todas con exit 0 y una sola corrida de cada una:
  - Vitest en la tarea 2: 147 archivos, 1453 tests.
  - Vitest en la final: 147 archivos, 1453 tests.
  - `tsc`.
  - `red-team-fuzzer`: 0 ALTO y 0 MEDIO.
  - `universal-pattern-detector`: solo hallazgos BAJO de tamaño de métodos y archivos.

  Entre las corridas no cambió el código, y nada quedó sin commitear fuera de `.superpowers/`.

El plan pide revisar todo F5b desde `ac32c474`. En el servidor no encontré defectos:
- **IDOR:** el GET filtra por `llamada_1511_id`.
- **Permisos:** exige `viewAny` y niega a quien solo ve emergencias.
- **Parámetro y respuesta:** `desde` se valida, la respuesta tiene un tope de 200 fragmentos y sale con `no-store`.
- **Bitácora:** no guarda el texto.
- **Límite de peticiones:** la ruta pasa por `throttle:consola`.
- **Socket:** el aviso no lleva texto.
- **Pintado:** el texto se pinta como texto.
- **Almacenamiento:** la transcripción vive solo en memoria.

El problema está en el cliente.

### Problemas

1. **Bucle de pedidos sin límite** en `resources/js/consola/sala/transcripcionEnVivo.ts:37` y `:54`.
   - **Qué está mal:** después de cada GET que sale bien, el código decide si vuelve a pedir con `sigue = seguimiento.anunciada > ultimaSecuencia(...)`. No comprueba que ese pedido haya traído algo nuevo.
   - **Cuándo pasa:** basta con que, tras el GET, el store no avance. Hay dos casos:
     - **La llamada no está en el store.** `sala/cargar` no carga `llamadas1511` (`store.ts:431-445`). Si el operador recarga la sala con una llamada ya contestada, llegan avisos de transcripción de una llamada que la sala no tiene. `aplicarFragmentos` los descarta, `ultimaSecuencia` sigue en -1 y `sigue` da `true` cada vez. Lo mismo pasa con una llamada que ya salió de las 20 más recientes.
     - **El GET devuelve `fragmentos: []`.**
   - **Consecuencia:** la sala repite el GET una y otra vez sin pausa. Solo se detiene cuando el límite de peticiones responde 429. Para entonces ya gastó el cupo de `throttle:consola` del operador, que comparte todas las acciones de la sala (despachar, registrar). Cada aviso nuevo, unos cada 3 s, vuelve a empezar el bucle.
   - **Corrección exacta esperada:**
     - (a) En el callback que devuelve `crearSeguidorDeTranscripcion` (línea 54), ignorar el aviso si la llamada no está en la sala. La condición del `return` debe ser: `!leerEstado().llamadas1511.some((l) => l.id === aviso.llamada_id) || aviso.secuencia <= ultimaSecuencia(...) || seguimiento.enVuelo`.
     - (b) En `pedirFragmentos`, guardar `const antes = ultimaSecuencia(leerEstado().transcripciones1511, llamadaId)` antes del `await`. Después, calcular `const despues = ultimaSecuencia(...)` y `sigue = despues > antes && seguimiento.anunciada > despues`.
     - (c) Agregar dos tests en `resources/js/consola/sala/transcripcionEnVivo.test.tsx`:
       - Un aviso de una llamada que no está en `llamadas1511` no hace ningún `pedir`.
       - Con `pedirFalso.mockResolvedValue({ fragmentos: [] })` y un aviso de secuencia 3 para L1, después de varios `await vaciar()` se llamó a `pedirFalso` exactamente una vez.
     - Los dos tests deben estar en rojo antes del arreglo: registrar ese rojo con `verificar.sh … --rojo` y después repetir Vitest y `tsc`.

VEREDICTO: CAMBIOS
