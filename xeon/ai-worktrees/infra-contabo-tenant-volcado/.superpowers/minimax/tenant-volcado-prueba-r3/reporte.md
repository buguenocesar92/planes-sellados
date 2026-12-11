# Reporte tenant-volcado-prueba-r3 (constructor)

Estado: **BLOQUEADO en el verde de la Tarea 2** (ver bloqueo.md). Sin commits en r3; HEAD b7a753f; working tree limpio.

## Tarea 1 (sin commit, según el plan): completa
- Rojo t1 (script ausente, stub en 911067d): exit=1, 9/9 pruebas fallan.
- Rojo t1d (script en HEAD, solo el stub en 911067d): exit=1, falla con `descarga_fallida` en las pruebas 1-3 y 8.
  En las pruebas 4-7 la aserción que falla es la del motivo esperado (la salida real es `descarga_fallida`, sin el stub de descarga).
  La prueba 9 (argumentos) pasa, porque no depende del stub.
- Verdes: bats retiro-prueba (exit 0), shellcheck (exit 0), t1b acciones-retiro-volcado (exit 0),
  t1c verificar/borrar/lib (exit 0). La comprobación previa a t1c listó exactamente los 4 archivos esperados.

## Tarea 2 (sin commit, según el plan): rojo hecho, verde bloqueado
- Rojo (script de 2aef3c1): exit=1; fallan las pruebas 1-5. La prueba 6, «muestra: argumentos inválidos → 2», pasa en rojo
  porque el script viejo sale 2 con cualquier orden desconocida. El plan ya lo reconoce en «Fuera de alcance»
  (pendiente del slug tenant-volcado-prueba-muestra-args).
- Verde: interrumpido por tiempo, en la cola de carga-segura (bloqueo.md). No se ejecutó ninguna prueba.

## Pendiente
- Verdes de la Tarea 2, Tarea 3 completa (rojo, cambio de la línea 23, t3, t3b, mutación t3c, commit del título) y el Final local.
- Final remoto (gh pr checks): lo corre el arquitecto cuando vuelva el CI.
