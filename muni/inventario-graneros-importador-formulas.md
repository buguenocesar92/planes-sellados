# inventario-graneros — importador de fórmulas (inv-importador-formulas)

Fecha: 2026-12-01. Rama `bugfix/dev-68-importador-formulas`, empujada a origin en `9529723`. Base del plan: `5e161ad`,
con develop y el PR #5 ya integrados. El PR lo abre el coordinador.

## Resultado

- **Veredicto:** APROBADO definitivo en la ronda 3 (salida 0, sin aprobación provisional).
- **Revisor:** Claude (Opus). La cadena fue `codex,gemini,claude`, pero el registro de la revisión no dice por qué se
  saltaron Codex y Gemini.
- **Constructor:** MiniMax, lanzado con `minimax-construye.sh`. La CLI avisó `unrecognized_model MiniMax-M3`, pero aun
  así construyó e hizo el commit de la Tarea 1. Murió a mitad del PHPStan final cuando se detuvo el subagente padre.

## Verificación (verificar.sh, en serie, todo con exit 0)

- Pest de la Tarea 1: `tests/Feature/Inventario/Importacion` e `IdaYVueltaDafTest`. Pasaron 93 y se saltaron 2
  (`PlanillaRealTest`, sin la planilla real).
- PHPStan nivel 8 completo: sin errores.
- Pint sobre los 4 archivos: sin diferencias.
- Pest del PR #5 (ExportadorDaf, ExportadorDafInyeccionDeFormulas, IdaYVueltaDaf y FormulasDePlanilla): 183 pasan.
- `git merge-tree` contra `origin/develop`: sin conflictos.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos altos y 0 medios.

## Incidencias

- El constructor muerto dejó en `verificacion.txt` un `inicio` de PHPStan sin su `fin` (línea 687). La compuerta de
  entrega lo rechazó en las rondas 1 y 2. Corrí `comprobar-entrega.sh` a mano y esa era la única falla, y el mismo par
  (final, PHPStan) tiene bloques completos y verdes después. Por decisión del arquitecto, la ronda 3 se corrió con
  `ARQ_COMPUERTA_ENTREGA=0`.
- Antes de que existiera la regla de solo anexar, moví `verificacion.txt` para archivarlo y lo regeneré. Después lo
  rearmé como el original idéntico byte a byte (comprobado con `cmp`) más las entradas nuevas al final.
- Hay una rareza en la compuerta: si un constructor muere, su `inicio` huérfano no se puede limpiar sin editar el
  registro, y ahora el registro es de solo anexar. Conviene que la regla 2 ignore un huérfano cuando hay un bloque
  posterior completo y verde del mismo par.

## PR propuesto

**Título:** `fix(inventario): el importador toma el valor calculado de las fórmulas y nunca su texto «=…» (PENDIENTE #21)`

**Cuerpo:**

Una celda con fórmula de Excel llegaba a la base con su texto «=…»; al abrir la planilla importada se volvía a evaluar.

Cambio:
- `LectorDePlanillaDeInventario` resuelve la celda antes de convertirla en texto: usa el valor calculado que Excel dejó guardado.
- Rechaza con `ImportacionInvalida` (hoja, fila y columna) la fórmula sin valor en caché, con error o con resultado 0, y el texto literal «=…».
- Rechaza siempre, aunque traiga valor, la fórmula que lee datos externos (WEBSERVICE, RTD, DDE u otro libro).
- Nada se evalúa (openspout no tiene motor de fórmulas) y no se abre ninguna conexión.
- Ningún mensaje lleva la fórmula ni el valor de la celda (Ley 21.719).

Tests: `LectorDePlanillaFormulasTest`, `ImportarPlanillaConFormulasTest` y el apoyo `FormulasEnPlanilla`. Los del importador y los del PR #5 (ExportadorDaf, IdaYVueltaDaf, FormulasDePlanilla) siguen en verde sin modificarse.

Verificación: PHPStan 8 sin errores, Pint limpio, red-team-fuzzer y universal-pattern-detector sin hallazgos altos, sin conflictos con develop.

Cierra el punto 21 de `docs/PENDIENTE.md` (se anota en el carril de documentación).
