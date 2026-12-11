# inscripción terminada — la inscripción pública rechaza una feria cuyo último día ya pasó (8-nov-2026)

Rama `bugfix/claude-inscripcion-feria-terminada-20261108`, base `origin/develop` @ 70d99e7. Worktree
`~/Dev/muni/.worktrees/api-inscripcion-terminada-20261108`. Plan sellado:
`.superpowers/minimax/inscripcion-terminada/plan.md` (2 tareas). Veredicto del arquitecto: **APROBADO**
(ronda 1, Codex; Copilot sin cuota).

## Lo que resuelve

El flag «abierta» del panel no se apaga solo: una feria cuyo último día ya pasó seguía publicada como abierta y
seguía aceptando inscripciones por la API pública —alta 201 y correo de confirmación— aunque la feria ya hubiera
terminado. Ahora la inscripción mira el último día de la feria y responde 403 `cerrada`, sin escribir la
inscripción ni encolar el correo.

La regla es de **día de calendario en America/Santiago**, no de instante: el último día de la feria todavía
alcanza —ese día la feria sigue abierta— y se cierra al día siguiente. Es la misma regla que ya usaba el
catálogo, extraída a un solo sitio.

## Qué cambió

| Tarea | Archivos | Qué hizo |
|---|---|---|
| 1 | `app/Ferias/FechaFeria.php`, `app/Ferias/ProyeccionFeriaPublica.php` (+1 test) | `FechaFeria::terminada()`: la regla compartida de «¿terminó la feria?». El catálogo la usa y su método privado se elimina, sin cambiar de comportamiento. |
| 2 | `app/Http/Controllers/Ferias/InscripcionController.php`, `tests/Feature/Ferias/InscripcionesApiTest.php` | Guarda en la rama de feria: si el último día ya pasó, 403 `cerrada` y registro con motivo `terminada` (sin datos de nadie). La rama `sinFeria` no se toca. |

La guarda va **después** del chequeo de tenant (que va después del de `activa`): una feria de otro municipio se
rechaza por su tenant, y la respuesta no dice nada de ella. El `fechaFin` se lee del **documento de la feria**, no
del espejo —es donde el panel escribe las fechas de la feria, como ya las usan el voucher y las normas.

## Verificación

- `./vendor/bin/pest` — 256 pasan, 1 salta, 0 fallos (2414 avisos de PHPUnit por el `.env` ausente, que el sandbox
  no deja crear: avisos, no fallos).
- `./vendor/bin/phpstan analyse --memory-limit=2G` — sin errores (nivel 8).
- `./vendor/bin/pint --test` — `passed`.
- `red-team-fuzzer .` — 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` — 0 ALTO, 0 MEDIO; 6 BAJO, todos heredados (método extenso, clase
  masiva, acoplamiento y lista larga de parámetros del controlador de 985 líneas). El plan decidió no introducir
  patrones, así que no se refactoriza nada.
- TDD con evidencia: los tests de la Tarea 1 y de la Tarea 2 se corrieron en rojo antes del código (el test rojo de
  la inscripción daba 201 en vez de 403); el motivo del registro se probó en rojo con un motivo provisional.

Evidencia completa con códigos de salida: `.superpowers/minimax/inscripcion-terminada/verificacion.txt`.

## Fuera de alcance

- `ConfirmacionController`: confirmar una inscripción creada antes de `fechaFin` sigue como estaba.
- Datos en Firestore, catálogo y front: no se tocan.
- Los 6 BAJO del detector de patrones: el controlador no se reordena en este plan.

## Pendiente

Push, PR y merge quedan para la revisión de Claude (el plan no incluye publicación). La rama está local, con 3
commits sobre `origin/develop`.
