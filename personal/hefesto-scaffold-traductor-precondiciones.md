# hefesto-scaffold · traductor-precondiciones (E1, carril 4c-0) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push). Commits `5fda2d17`, `d8033777`, `306d01d1`, `388ec5ae`.
Constructor: Opus headless. Revisó Fable 5.2 en la ronda 1, sin ítems. Una sola casa revisó; plan y ampliación
sellados sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- `generador/Traductor/Emisor/PrecondicionesEmitter`: copia el runtime de expresiones dentro del módulo
  (`Traduccion/Expresiones/`) y emite `Traduccion/Operaciones/Precondiciones.php` con una clausura compilada por
  precondición. `analizar` dice cuáles compilan y por qué no las demás.
- `generador/Traductor/Operaciones/Runtime/`: `Evaluador` (pasa / rechaza con mensaje / indeterminada),
  `Medidor` (clasifica cada dorado), `ConsultaNoDisponible`.
- `docs/traductor/precondiciones.md`.

## Medición sobre el POS (170 dorados de operación; cifras del constructor)
| Clase | Casos |
|---|---|
| coincide | 74 (45 rechazos con el mismo mensaje, 29 aceptados) |
| parcial | 31 |
| indeterminada | 63 |
| idempotente | 2 |
| difiere | 0 |

80 de 103 precondiciones compilan; las otras 23 no tienen expresión. Es la primera comprobación de que lector,
compilador y runtime, juntos, rechazan lo que el original rechaza: no hay ninguna diferencia.

## Hallazgos para el lector (los 63 indeterminados)
- La mayoría: precondiciones sin expresión, sobre todo en `sale` y `return`.
- `payment` y `supplier_payment` dependen de consultas del IR, aún sin implementar.
- 12 errores de tipo: `recortar(entrada.reason)` cuando falta `reason` (el original usa `?.` y el lector lo unió
  con `.`), y `largo(estado.held)` cuando el estado inicial no trae `held` (el original normaliza el estado
  antes; afecta a 8 de los 10 dorados de `hold`).

## Error mío corregido
- Un caso de test de plantillas esperaba `true` donde la regla del propio plan da `false`. El constructor
  implementó la regla y dejó el bloqueo; el caso se corrigió en una ampliación.

## Sin verificar / pendiente
- El revisor no ejecutó nada y leyó el cuerpo intermedio del registro por muestreo.
- Una excepción distinta de las dos previstas dentro de una condición aborta toda la medición: decidir antes del 4c.
- El nombre de la lista de idempotencia (`processed`) se pasa a mano: el lector debería guardarlo.
- `errores_de_despacho` solo está en el informe del lector, no en el de observar.
- El emisor no está integrado en el manifiesto ni en `module verify` (carril 6).
- Sigue sin identificar el test «risky» de la suite `Generador`.
