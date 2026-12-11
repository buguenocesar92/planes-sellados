# hefesto-scaffold · traductor-lector-ajustes-2 (E1, carril 3c-0) — aprobado 1-dic-2026

Rama `feature/traductor-e1` (local, sin push). Commits de código `7348c25a`, `524e685d`, `3d6ac2dc`, `2062a0bd`,
`1a82332a`, `74cf76f1`, `d682e6fa`; documentación `4b5c17e4`, `91c12469`, `d107915d`.
Constructor: Opus headless. Revisaron dos casas: Copilot (revisión 1) y Codex (revisiones 2 a 4; la 4 aprueba).
Plan y ampliaciones sellados sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- `x?.m()` y toda la cadena que sigue a un `?.` se emiten `(X == null ? null : F)`; ya no lanzan error de tipo.
- Lecturas de claves que el original normaliza (`s.held ??= []`) salen como `(estado.held ?? [])`.
- La entidad de una operación con transición es la de la colección que cambia de estado (`receive_purchase` →
  `Purchases`, transición `draft → received`).
- El informe del lector publica `lista_idempotencia`; el de observar copia `errores_de_despacho`.
- `tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php` evalúa con el runtime real 15 casos que el lector
  emite (fixture compartido con el test de Python).
- `docs/traductor/medicion-pos.md` (versionado) con la medición.

## Medición sobre el POS (170 dorados de operación; cifras del constructor)
| Clase | Antes | Después |
|---|---|---|
| coincide | 74 | 76 |
| parcial | 31 | 31 |
| indeterminada | 63 | 61 |
| idempotente | 2 | 2 |
| difiere | 0 | 0 |

Errores de tipo: de 12 a 1 (queda uno en `return`). Huecos de oráculo del POS: de 38 a 37 antes de observar.

## Errores míos (cuatro rondas de revisión por ellos)
- Dejé como «límite declarado» que `a.reason?.trim().length` acabara en `largo(null)`. Copilot lo marcó; corregido.
- El plan de la ronda 3 decía que el test «evalúa» la expresión y solo miraba el texto. Codex lo marcó; corregido
  con el test PHP.
- La ronda 4 autorizó dos archivos que el chequeo de alcance del mismo plan no admitía: bloqueo del constructor.
- El umbral de memoria que puse para lanzar la ronda 3 (12 GB de intercambio libre) era inalcanzable: el
  constructor arrancó tras 10 horas de espera, al agotarse el bucle.

## Irregularidades del registro, declaradas
- Dos marcas `VERIFICAR-RETIRADO` en `verificacion.txt`: una del constructor (proceso muerto en cola de
  carga-segura) y otra mía (el chequeo de alcance antiguo, sustituido en la ronda 5). Las salidas no se borraron.
- Codex reescribió el plan entero con su re-plan automático en la revisión 2; restauré el del arquitecto desde git
  y las revisiones 3 y 4 corrieron con `ARQ_REPLAN_AUTO=0`. Copia de su versión en
  `~/ai-worktrees/_carriles/traductor-lector-ajustes-2-plan-codex-v2.md`.
- La corrección de numeración de `docs/traductor/expresiones.md` la hizo el arquitecto (es documentación).

## Sin verificar / pendiente
- El corte opcional da `null` donde JavaScript da `undefined` (documentado).
- `void`, `stock` y `stocktake` siguen con entidad `Movements`.
- 61 indeterminados: precondiciones sin expresión (`sale`, `return`) y consultas del IR sin implementar.
- Los efectos siguen sin valores: los casos aceptados dependen del «programa de efectos» (carril 3c, espera a César).
- Los revisores no ejecutaron el código; las cifras son del constructor.
- Sigue sin identificar el test «risky» de la suite `Generador`.
