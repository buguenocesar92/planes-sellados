Revisé la ronda 1 de `seg-tel-f5b-r4` contra el plan. Lo implementado coincide con lo pedido y la apruebo.

**Lo que pide el plan, uno por uno:**
- **Callback ignora llamadas ajenas** (`resources/js/consola/sala/transcripcionEnVivo.ts:55-58`): ahora ignora el aviso si la llamada no está en `llamadas1511`, si la secuencia ya se conoce o si ya hay un pedido en vuelo. Es la condición del plan.
- **Guarda de progreso en `pedirFragmentos`** (`transcripcionEnVivo.ts:26` y `:37-38`): guarda la secuencia de `antes` del `await`, calcula la de `despues` y solo repite con `sigue = despues > antes && seguimiento.anunciada > despues`. Como `desde` se calcula ahora con ese mismo `antes`, la URL no cambia. Si el pedido falla, `sigue` queda en `false` y no hay bucle.
- **Tests nuevos** (`resources/js/consola/sala/transcripcionEnVivo.test.tsx`):
  - `:76-80` comprueba que un aviso de una llamada `'ajena'` no hace ningún pedido.
  - `:82-96` comprueba que un GET con `fragmentos: []` y un aviso de secuencia 3 para L1 se pide exactamente una vez. El tope de 5 pedidos solo evita que el worker se quede sin memoria sin el arreglo; con el arreglo no influye en el resultado.
- **Tests existentes**: siguen en verde. El de "dos avisos seguidos" (`:42-59`) ahora repite solo porque hubo progreso (de -1 a 0, con 1 anunciada), como pide el plan.

**Verificación**, contrastada con el diff:
- **Rojo**: la primera corrida con `--rojo` agotó la memoria del worker, por el bucle sin el arreglo. MiniMax agregó entonces el tope al test y en la segunda corrida fallan exactamente los dos tests nuevos, por las razones esperadas: un pedido a `/t/ajena?desde=0` y 6 pedidos en vez de 1. Entre las dos corridas cambió el test, no el arreglo, así que es una adaptación legítima y no un rojo maquillado.
- **Verde**: después del arreglo, Vitest pasó 1455 de 1455 y `tsc --noEmit` salió con 0, tanto en la Tarea 2 como en la final, siempre con el mismo comando.
- **Escáneres**: `red-team-fuzzer` reportó 0 hallazgos altos y 0 medios. `universal-pattern-detector` reportó solo hallazgos de nivel bajo (olores de código), sin nada de seguridad.

**Alcance**: el commit `b39d7bca` toca solo los dos archivos de F5b y el mensaje es el del plan. No hay nada sin commitear y no se tocó `sala/cargar` ni el backend, como manda el plan.

**Seguridad**: este cambio no agrega superficie nueva. El GET `TranscripcionDeLlamadaEnSalaController` mantiene la misma puerta (`Gate viewAny` y la restricción de solo emergencias), devuelve `no-store` y deja una entrada de bitácora sin el texto. No hay inyección, IDOR, SSRF ni secretos.

Hay un detalle menor que no bloquea: en `transcripcionEnVivo.ts:51-52` el mapa `porLlamada` registra también las llamadas ajenas, porque la guarda va después del `set`, y nunca se limpia. Durante un turno crece en una entrada por cada llamada distinta. Es despreciable; se puede ordenar cuando se cargue `llamadas1511` en `sala/cargar`, que quedó fuera de alcance.

VEREDICTO: APROBADO
