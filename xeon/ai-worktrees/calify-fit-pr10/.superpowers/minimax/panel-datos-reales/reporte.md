# Reporte de construcción — panel-datos-reales

Repo `calify-fit`, rama `bugfix/claude-panel-datos-reales`. Plan v2 (5 tareas). Todo commiteado local, sin push
(el push, el PR y el merge los hace el arquitecto: «Fuera de alcance» del plan).

## Qué se implementó

| Tarea | Commit | Estado |
|---|---|---|
| 1 · Panel conectado desde el espacio cifrado | `ff98fcc` | verde (constructor anterior) |
| 2 · Tema claro que respeta `prefers-color-scheme` | `a7ad01c` | verde (constructor anterior) |
| 3 · Enlaces de la puerta de acceso con área táctil | `a55719a` | verde (constructor anterior) |
| 4 · El error de la contraseña actual junto a su campo | `fc5fbaa` | verde (constructor anterior) |
| 5 · Tema claro: campos y estados interactivos (v2) | `fc8c9f9` | verde (esta corrida) |
| (alineación de sangría del test de cableado) | `74805ec` | verde (esta corrida) |

### Tarea 5 (esta corrida)

Causa real, medida en el navegador, no supuesta:

- Los `input` conservaban el fondo `#131923` del tema oscuro en modo claro: la regla base
  `input:not([type=range],[type=checkbox],[type=file]),…` tiene especificidad (0,1,1) y ganaba a la regla clara
  `input,textarea,select` (0,0,1). Medido: fondo de luminancia 0,01.
- Los estados `:hover` de los botones conservaban los colores oscuros: `.btn-soft:hover{background:#2a4c3c}` (0,2,0)
  ganaba a la regla clara `.btn-soft{…}` (0,1,0). Medido: 1,88:1 en «Nuevo registro», «Iniciar sesión / Registro»
  y «Exportar copia cifrada».

Arreglo: un bloque `@media (prefers-color-scheme:light)` al final de `src/styles/global.css`, que gana en la cascada
a las reglas heredadas. Campos con fondo blanco, texto del tema, borde perceptible (3:1) y texto de ejemplo a 4,5:1;
anillo de foco con `--emerald` (5,1:1 sobre el fondo claro, 3,2:1 sobre el panel oscuro, que es lo que mide
`wcag-aa.e2e.ts` B2); estados `:hover`, `:active` y `:focus` de `.btn` (todas sus variantes), `.text-link`,
`.habit-button`, `.mood-option`, `.chip`, `.sound-item`, `.icon-button` y la navegación. El tema oscuro queda intacto
(comprobado sobre el CSS compilado: las reglas oscuras siguen con sus valores originales).

Efecto colateral esperado y desirable: `e2e/sincronizacion.e2e.ts:103` fallaba en la corrida anterior del plan con
`color-contrast` en `.connect-panel` (el puntero queda sobre «Exportar copia cifrada» tras la descarga) — ahora pasa.

## Verificación (códigos de salida reales en `verificacion.txt`)

| Comprobación | Resultado |
|---|---|
| `npm run check` | exit 0 — 0 errores, 0 warnings, 2 hints preexistentes |
| `npm test` | exit 0 — 58 archivos, 502 pruebas |
| `npm run build` + `npx playwright test` (suite E2E completa) | exit 0 — 96 passed (8,8 min) |
| `red-team-fuzzer .` | exit 0 — 0 ALTO (1 MEDIO: falso positivo en el `plan.md` de otro slug) |
| `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 9 BAJO (olores preexistentes, fuera del cambio) |

Tarea 5 con su test rojo primero (`--rojo`, exit 1 por módulo ausente en la Tarea 1 y por contraste en la 5) y luego en
verde con el mismo archivo de pruebas.

## Lo que el arquitecto debe revisar

- La Tarea 5 cambia el aspecto del tema claro de los campos y de los estados de los botones; conviene mirarlo en vivo en
  claro y en oscuro. El oscuro no se tocó.
- La suite E2E se corrió con el host saturado por VMs de CI ajenas: una corrida intermedia fue cortada por el límite del
  proceso (no por un fallo) y un test agotó su tiempo por falta de memoria. La corrida final está completa y en verde.
- `red-team-fuzzer` marca un MEDIO en `.superpowers/minimax/contrato-cuenta-pwa/plan.md` (cadena de prueba en un plan de
  otro trabajo): no es un secreto real ni toca este cambio.
- Sin `bloqueo.md`: el plan se cumple entero y no hubo hallazgos que invalidaran nada.
