La implementación cumple con las cinco tareas y criterios de aceptación del plan sellado, corrigiendo también los puntos pendientes de la ronda anterior:

- **Tarea 1 (`HasDeclarativeStateMachine::transition`)**: relee la fila con `lockForUpdate()` dentro de la transacción, verifica el estado de origen contra la fila bloqueada, construye el payload del guard desde la fila fresca superponiendo los atributos sucios del llamador (sin el campo de estado), mantiene el `UPDATE` condicionado y restaura el atributo en memoria ante error. Cubierto con tests de concurrencia de guard y cambios sucios en memoria.
- **Tarea 2 (`StateTransitioned`)**: incorpora `modelType` y `modelKey` opcionales al final del constructor y los pobla desde `HasDeclarativeStateMachine::transition()` sin exponer atributos ni datos personales.
- **Tarea 3 (`StateMachineActions::for`)**: acepta `?Closure $authorize = null`, oculta y desautoriza la acción cuando deniega y vuelve a comprobar en `run()` antes de transicionar. Documentado en `packages/hefesto-php/README.md` y probado en `StateMachineActionsTest.php`.
- **Tarea 4 (`tools/mcp-hefesto-context`)**: `existsInsideRoot` y `readInsideRoot` validan `lstatSync(abs).isFile()` y pertenencia a `realpathSync(root) + sep`; `listDirs` excluye enlaces simbólicos; `catalog.mjs` y `readJson` usan exclusivamente dichos helpers; `hefesto_statemachine_check` advierte en su descripción que ejecuta código del repositorio.
- **Tarea 5 (profundidad máxima 127)**: `MAX_DEPTH = 127` alineado en JS (`machine.js`), PHP (`Machine.php`, con `JSON_DEPTH = 128` en `json_decode`/`json_encode`) y Rust (`json_api.rs`), junto con el spec y el schema JSON.
- **Verificaciones y alcance**: todos los cambios están commiteados, las suites de rojo/verde y la verificación final (incluyendo `red-team-fuzzer` y `universal-pattern-detector --with-semgrep .`) registran salida 0 en `verificacion.txt`, y no se tocaron rutas fuera de alcance.

VEREDICTO: APROBADO
