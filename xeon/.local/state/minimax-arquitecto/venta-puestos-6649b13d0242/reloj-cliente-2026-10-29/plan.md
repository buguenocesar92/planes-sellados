# Plan: el reloj del equipo no bloquea una venta que las reglas aceptan (venta-puestos, 2026-10-29)

## Diagnóstico
Revisión de cierre (confianza ~60): `jornadaVigente()` usa el reloj del cliente en `useCupoDiario` y dentro de la transacción de venta (`app/src/hooks/useFirestore.js:~1293`). Si el equipo atrasa respecto del servidor, el panel muestra la jornada cerrada justo después de abrirla y bloquea la venta aunque las reglas la aceptarían. Las reglas (`config/dia`, `request.time`) son la autoridad.
Además, un puesto heredado no vendido que aún tiene `venta` muestra el mensaje genérico "el puesto puede estar tomado…".

## Tarea 1: el cliente no revalida la ventana con su reloj
- Tests unitarios primero (rojo): con `config/dia` vigente según el servidor y el reloj del cliente atrasado 10 min (`desde` en el "futuro" local), la UI/la función de venta NO bloquea y deja que la escritura decida; con `config/dia` ausente o `fecha` nula, sí bloquea con el mensaje de jornada no abierta; si la escritura falla por reglas, el mensaje es "la jornada de venta no está abierta" (no un error genérico).
- Código: la validación local de la ventana solo para mostrar avisos (tolerancia de 5 min), nunca para impedir el intento; la transacción no aborta por reloj local.

## Tarea 2: mensaje claro para el puesto heredado
- Si la escritura falla y el puesto leído tiene `estado !== 'vendido'` y `venta != null`, el mensaje dice que el puesto tiene una venta anterior que debe anularse con código de autorización. Test unitario del mapeo de errores.

## Tarea 3: verificación
`cd app && npm run test:unit`, `npm run test:reglas` (emulador con puerto propio 8398 si 8380 está ocupado; nunca 8181), `npm run build`. `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commits `git commit --only`, en español, sin atribución a IA.

## Fuera de alcance
Reglas de Firestore (no se tocan), publicar.

PLAN_LISTO
