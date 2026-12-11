# Reporte md-sync-pull-fix (base 32c8bac)

## Commits
- 378d4d2 fix(sync): cifrar el cursor de descarga y aceptar claves anteriores (Tarea 1, con Re-plan v2)
- 58a9458 fix(sync): no delatar en la descarga las filas que la policy niega (Tarea 2)
- cc835d2 fix(mobile-ui): no pisar ediciones concurrentes y validar lo descargado (Tarea 3)

## Rojos
- T1: exit 2 (registrado en verificacion.txt, previo al bloqueo).
- T2: 6 fallidos, 21 en verde (MAX_EXAMINED indefinido, comportamiento anterior, README sin XChaCha20-Poly1305).
- T3: 4 fallidos, 22 en verde (3 tests nuevos y el toEqual sin `invalid`).

## Verdes
- T1: tests/Declarativo/Sync 269 en verde (290 sumando EsqueletoTest), PHPStan sin errores, Pint passed.
- T2: 274 en verde, PHPStan sin errores, Pint passed.
- T3: Vitest 201 en verde, tsc sin salida.
- T4 y final: Pest 1212 en verde (7778 aserciones), PHPStan, Pint, Vitest 201, tsc, red-team-fuzzer (0 ALTO, 0 MEDIO) y
  universal-pattern-detector: los 7 con salida 0 en ambas etiquetas.
- git status limpio; `git diff 32c8bac` toca 14 archivos nombrados por el plan; 0 enlaces simbólicos nuevos.

## Observaciones
- universal-pattern-detector (salida 0) avisa "Lista Larga de Parámetros" en SyncPullController::scan (6). La firma es la
  del plan; no se cambió.
- Carrera residual del cliente: si durante la aplicación de un registro un save() y además su flush() terminan (la
  mutación ya salió del outbox) entre las lecturas de fuera del candado y la escritura, la relectura no la ve y la
  descarga puede escribir datos y versión anteriores. El plan deja fuera la carrera del flush con la descarga, pero la
  frase literal del README de mobile-ui ("una edición concurrente nunca se pisa") es más fuerte que esa garantía.
  Deducido leyendo el código; no hay test que lo reproduzca.
- El reproductor de la auditoría (opcional) no se corrió.
