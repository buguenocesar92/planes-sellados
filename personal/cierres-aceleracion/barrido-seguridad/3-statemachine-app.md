# Barrido 3 — StateMachine, Faker, SecretosDeArchivo
- M-1 MEDIA (verificado con sqlite): `packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:53,63-66` —
  el guard se evalúa con atributos en memoria antes de la transacción y el UPDATE solo filtra por estado: con stock
  cambiado a 0 por otro escritor, `publicar` (guard stock>0) se aplica igual. Fix: releer con lockForUpdate dentro de
  la transacción y validar contra esa fila; README no debe prometer atomicidad del guard. Revisar Rust.
- B-2: `StateTransitioned.php:15-22` sin modelType/modelKey (auditoría Ley 21.719).
- B-3: `TransitionValidator.php:30` allowedRoles vacío = todos; `StateMachineActions.php:95-100` sin `->authorize()`.
- B-4 contagio: `~/Dev/personal/hefesto-cotizador/app/Support/Despliegue/SecretosDeArchivo.php:41` versión vieja (sin
  salto HTTP_ ni realpath); no alcanzable bajo Octane worker.
- Limpio: rol/step-up desde request, mass assignment, fuga $hidden/encrypt en evento, Faker en producción, secretos aquí.
