# patron-oportuno — po-auditoria-2

Correcciones de la auditoría del diff de la ronda 2 (B-1, B-2, B-3). Rama `integracion/ronda2`.

**Estado:** revisión del arquitecto APROBADA (`revision-1.md`, veredicto del 2026-11-22).
Commits locales, sin push ni merge: la rama acumula 27 commits de varios slugs y su
publicación no estaba en el objetivo de este plan.

## Qué se corrigió

**B-1 — el MCP repetía el valor del cliente en los errores de tipo.** El SDK construye el
modelo pydantic desde la firma de cada herramienta y valida antes de llamar a la función;
un `ValidationError` se convertía en `ToolError` y el texto de pydantic (`input_value=…`)
viajaba de vuelta al cliente. El mismo error por argumento faltante devolvía el diccionario
de argumentos completo.

Los argumentos se declaran ahora `Annotated[Any, WithJsonSchema(...)]` con valor por
defecto en la frontera del SDK (`mcp_servidor.py`): no hay `ValidationError` y el tipo lo
valida la fachada con códigos cerrados. `WithJsonSchema` conserva el tipo publicado
(`"archivo": {"type": "string"}`), a costa de perder `"required"` — el SDK 2.3.0 no expone
API pública para fijar el `inputSchema`.

La fachada (`herramientas.py`) suma el código `argumento_invalido`: `sombra` y `quitar` que
no son `bool` se rechazan antes de cualquier trabajo y antes de escribir en el estado.

**B-2 — con un tope duro de CPU heredado bajo, el proceso moría con SIGKILL.** El blando
quedaba pegado al duro, así que el SIGKILL llegaba antes que el SIGXCPU: sin mensaje y sin
el código de presupuesto. `limites_cpu` deja ahora `GRACIA` entre ambos cuando cabe, el
mensaje de CPU informa el blando efectivo (no el pedido) y, cuando no queda margen, se
avisa por stderr.

**B-3 — el CI escribía la config global de git del runner.** En el runner self-hosted
`xeon-ci` las dos líneas de `git config --global` persistían en el `~/.gitconfig` de ese
usuario. Se borraron; la identidad de git viaja ahora por el entorno del paso de tests.

## Verificación

Diez verificaciones registradas en `.superpowers/minimax/po-auditoria-2/verificacion.txt`
con su código de salida real: el rojo y el verde de cada una de las tres tareas, más las
cuatro del cierre.

| Verificación | Resultado |
|---|---|
| Tarea 1 — rojo (test MCP) | exit=1 (19 fallos, los que el plan esperaba) |
| Tarea 1 — verde (MCP + fachada) | exit=0, 144 verdes |
| Tarea 2 — rojo (presupuesto) | exit=1 (12 fallos) |
| Tarea 2 — verde (presupuesto + revisar) | exit=0, 114 verdes |
| Tarea 3 — rojo (CI) | exit=1 (2 fallos) |
| Tarea 3 — verde (CI + config global anulada) | exit=0, 2 + 77 verdes |
| Final — suite completa | exit=0, **855 verdes** |
| Final — `ruff check src tests scripts` | exit=0 |
| Final — `red-team-fuzzer --base 5ed14f1 .` | exit=0, 0 alto, 0 medio |
| Final — `universal-pattern-detector --with-semgrep --base 5ed14f1 .` | exit=0, 0 alto, 0 medio, 2 bajo |

## Notas

- `universal-pattern-detector` marca dos **bajos** en `herramientas.py`: la lista larga de
  parámetros de `silenciar` (preexistente) y la complejidad ciclomática de `revisar_cambio`,
  que subió de 10 a 11 ramas por el chequeo `type(sombra) is not bool` que exige el plan.
  No obligan a corregir: el plan decidió explícitamente que esta zona no amerita un patrón
  de diseño, y el detector sugiere justo el que el plan descartó (Chain of Responsibility).
- Fuera de alcance, para otra ronda: lock con hashes para el CI (B-4), recuperar
  `"required"` en el esquema publicado (exige API privada del SDK) y los errores de
  protocolo JSON-RPC que el SDK rechaza antes del handler de tools.
