# hefesto-scaffold · traductor-expr-php (E1, carril 4a) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push). Commits `eca11147`, `5aabbdc9`, `abe970b6`, `bcc776e4`. Constructor:
Opus headless. Revisó Fable 5.2 en la ronda 1, sin ítems. Codex y Copilot sin cuota, Gemini sin autenticación: una
sola casa revisó. Plan y ampliación sellados sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- `generador/Traductor/Expresiones/`: `Analizador` (AST, 16 códigos de error, forma canónica obligatoria, tope de
  profundidad), `Impresor`, `CompiladorPhp` (una expresión PHP de lista cerrada de tokens).
- `generador/Traductor/Expresiones/Runtime/`: `Js`, `Indefinido`, `ErrorDeTipoJs`. Semántica de JavaScript,
  autocontenido (sin `use`), listo para copiarse dentro de cada módulo emitido.
- `docs/traductor/expresiones.md`: sección «Evaluación en PHP» y pérdidas conocidas.

## Evidencia
- 165 casos de semántica cuyos valores esperados calculó Node 22 ejecutando el JavaScript equivalente: todos en verde.
- Las 78 expresiones reales de POS y reservas se analizan, se reimprimen idénticas y compilan dentro de la lista
  cerrada. Textos hostiles del origen quedan como dato.
- 818 tests del directorio; suite `Generador` 2082 tests con salida 0 (1 risky sin identificar); PHPStan, Pint y
  los dos escáneres con 0 altos y 0 medios.

## Qué pasó en el camino
- Defecto de mi plan: un test usaba `exec('php -l …')` y `red-team-fuzzer` lo marcó como hallazgo alto. Se
  sustituyó por un proceso sin shell en una ampliación del plan.

## Sin verificar / pendiente
- El revisor no leyó las marcas rojo/verde de la tarea 2 ni el rojo de la tarea 3 (el registro pesa 1,8 MB); se
  apoyó en `reporte.md` y en la compuerta.
- El tope de profundidad salta a las 33 llamadas anidadas, no a las 65 (cada llamada cuenta dos niveles).
- Pérdidas conocidas del lenguaje: `null` y `undefined` se comparan iguales; `x.y` sobre `null` da indefinido donde
  el original lanzaría; dos listas nunca son iguales. Los dorados dirán si alguna precondición real depende de eso.
- Ningún test compara todavía el resultado de una precondición compilada contra el rechazo real de un dorado: eso
  llega con el carril 4c.
- El worktree no tiene `.env` y Pest marca todos los tests como «warnings»; taparía un aviso real.
