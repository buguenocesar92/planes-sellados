# Bloqueo parcial — Tarea 2: el comando de verificación no puede salir 0 con el código del plan

El comando de verificación de la Tarea 2 incluye
`test "$(grep -c 'assertKnownArgs(args' tools/mcp-hefesto-context/index.mjs)" = 1`,
pero el código que el mismo plan prescribe tiene dos líneas que contienen `assertKnownArgs(args`:

```
70:export function assertKnownArgs(args, inputSchema) {      <- definición literal del plan
91:    assertKnownArgs(args, tool.inputSchema);               <- única llamada (en callTool)
```

`grep -c` da 2 y la verificación sale con exit=1 aunque los 5 archivos de test están verdes
(`# pass 24`, `# fail 0`) y el resto de chequeos (sin `noExtraArgs`, sin `sm-contrato`/`(si existe)`,
sin `function readJson` en catalog.mjs) pasan. El prototipo del planificador
(`/home/cesar/.cache/fix-mcp-plan/repo/tools/mcp-hefesto-context/index.mjs:76,97`) tiene las mismas dos líneas,
así que tampoco pasa allí.

Decisión del constructor: NO improvisar. Se dejó el código literal del plan (una sola llamada de validación,
que es el criterio real «un solo punto de validación de argumentos») y se commiteó la tarea; el registro de
`verificar.sh fix-mcp 2` queda con exit=1 por esta razón. Las tareas 3-5 siguen.

Corrección sugerida para el arquitecto (una de las dos):
- cambiar el chequeo a `grep -c 'assertKnownArgs(args, tool.inputSchema)'` (= 1), o
- `= 2` en vez de `= 1`.
