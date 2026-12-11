# recordar a quienes no confirmaron su correo — el último aviso con plazo nuevo (9-nov-2026)

Rama `feature/claude-recordar-confirmacion-20261109`, base `origin/main` @ 9e05f4e. Worktree
`~/Dev/muni/.worktrees/api-recordar-confirmacion-20261109`. Plan sellado:
`.superpowers/minimax/recordar-confirmacion/plan.md` (2 tareas). Veredicto del arquitecto: **APROBADO**
(ronda 7, Codex; confirmación pendiente de otra casa porque el diff toca `database/migrations/`).

## Lo que resuelve

Una inscripción nace «por_confirmar» con un enlace de un solo uso y un plazo de 48 horas; pasado el plazo, la
purga la borra. Hay un caso intermedio que la purga no resuelve: la persona se reinscribió con otro correo y
confirmó esa otra, así que su inscripción vieja sigue «por_confirmar» sin que nadie le avise de nada. De ahí las
~72 inscripciones sin confirmar de la feria `wtRy7JllD8EOFrES4tRX` (8-nov-2026).

Ahora hay una herramienta de soporte para llamarles de vuelta: `ferias:recordar-confirmacion {feria}` lista a
quién avisaría, y con `--aplicar` le da a cada persona un plazo nuevo, un testigo nuevo y le manda el aviso
«Último aviso: confirma tu inscripción — {feria}», que dice hasta cuándo y qué pasa si no confirma.

El enlace es el mismo que el del alta —el testigo en el fragmento, la página de confirmación, el botón—, con
otra huella: el enlace viejo deja de servir, porque el testigo es de un solo uso.

## Qué cambió

| Tarea | Archivos | Qué hizo |
|---|---|---|
| 1 | `app/Ferias/Confirmacion/RecordarConfirmacion.php`, `app/Ferias/Confirmacion/ResultadoRecordatorio.php`, `app/Notifications/RecordatorioConfirmacion.php`, `app/Ferias/Firebase/FirestoreRest.php`, `app/Ferias/Contratos/RepositorioFerias.php`, `app/Ferias/Voucher/OrigenEnvio.php`, `tests/Fakes/RepositorioFeriasEnMemoria.php` (+3 tests) | El caso de uso: quién es candidata, y el recordatorio con plazo nuevo, testigo nuevo y escritura condicional. |
| 2 | `app/Console/Commands/RecordarConfirmaciones.php`, `tests/Feature/Ferias/RecordarConfirmacionComandoTest.php` | El comando: en seco lista, con `--aplicar` recuerda; el plazo es obligatorio y tiene que ser futuro y de ≤14 días. |
| — | `database/migrations/2026_11_09_090000_ampliar_el_origen_de_voucher_envios.php` | La columna `voucher_envios.origen` era de 24 caracteres y `recordatorio_confirmacion` son 25: con la columna corta la fila del registro NO se creaba. |

### A quién se avisa

- Solo lo que está «por_confirmar» y no se ha recordado antes (la marca `recordatorioConfirmacionEn`).
- Solo si el RUT no tiene YA otra inscripción confirmada en la misma feria: esa persona ya hizo lo que se le pedía.
- De varias `por_confirmar` del mismo RUT, solo la más reciente. Si a la más reciente ya se le recordó, no se le
  avisa a la anterior: es la misma persona.
- El correo se mira **después** de elegir: si la más reciente no tiene a quién escribirle, no se le avisa con la de
  antes —sería un segundo aviso del mismo aviso—.

### Lo que no sale de acá

El aviso lleva el nombre de la persona y el nombre de la feria (escapados), el plazo y el enlace. No lleva el RUT
—ni entero ni tapado—, ni el teléfono, ni el testigo: el testigo viaja en el trabajo encolado, que va cifrado con
`ShouldBeEncrypted`. La salida del comando y el `activity_log` llevan el identificador de la inscripción y
conteos, nunca nombre, RUT ni correo. Las excepciones que se tragan no se reportan: pueden traer el correo de la
persona, así que solo se escribe la feria y qué pasó.

## Verificación

- `tools/dev/test-aislado.sh recordar --filter="RecordarConfirmacion|RecordatorioConfirmacion|Confirmacion"` — 67
  pasan (tarea 1).
- `tools/dev/test-aislado.sh recordar --filter="RecordarConfirmacion|RecordatorioConfirmacion"` — 36 pasan (tarea 2).
- `tools/dev/test-aislado.sh recordar` — 2738 pasan, 57 saltan, 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` — sin errores (nivel 8).
- `./vendor/bin/pint --test` — `passed` (665 archivos).
- `red-team-fuzzer .` — 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` — 0 ALTO, 0 MEDIO; 48 BAJO, todos heurísticos (método extenso,
  clase masiva, lista larga de parámetros). El plan decidió no introducir patrones, así que no se refactoriza nada.
- TDD con evidencia: el defecto de «se avisa dos veces» se reprodujo en rojo antes de arreglarlo (la segunda
  llamada devolvía `Recordada` en vez de `Cambio`), y para que se viera, el doble en memoria dejó de frenar lo que
  el repositorio de verdad permite.

Evidencia completa con códigos de salida: `.superpowers/minimax/recordar-confirmacion/verificacion.txt`.

## Lo que revisó el arquitecto y se corrigió

| Ronda | Hallazgo | Corrección |
|---|---|---|
| 2 | La proyección de Firestore tiraba `email`/`rutId` de las inscripciones antiguas; el correo se miraba antes de agrupar por RUT; los conteos mezclaban dos motivos; el doble en memoria ignoraba el contacto; faltaba la fila de `voucher_envios`; los plazos inválidos no se decían | Los cinco, con tests |
| 3 | La tarea 1 no tenía verificación en verde y había cambios sin commitear | Reverificado y commiteado |
| 4 | El origen no era `recordatorio_confirmacion`; la traza no guardaba los conteos del informe; faltaban tests HTTP de la escritura; faltaba la prueba de escape | Migración que ensancha la columna, traza con todos los conteos, tres tests HTTP y el test de escape |
| 5 | La consulta pedía el documento entero y todos los estados | Filtro `estado IN [...]` en la consulta y proyección de cinco campos |
| 6 | `recordar()` no rechazaba una inscripción ya recordada; la lectura del contacto traía el documento entero; `report($e)` podía mandar el correo a los logs | Marca antes de escribir, máscaras en las dos lecturas y logging sanitizado |

## Fuera de alcance

- **Ejecutarlo en producción**: lo hace el arquitecto, primero en simulación y después de la fusión de duplicados.
- La purga programada y el plazo de 48 h del alta: no se tocan.
- Botón en el panel: no hay.

## Pendiente

Push, PR y merge quedan para la revisión de César (el plan dice «No push, nada contra producción»). La rama está
local, con 10 commits sobre `origin/main`.

**La aprobación está provisional**: el diff toca `database/migrations/`, que es zona sensible, así que la segunda
opinión la tiene que dar una casa que no sea Codex. En una sesión MiniMax la cadena de confirmación es
`gemini, copilot` (Codex queda excluido por ser el que aprobó, MiniMax por ser el constructor, y Claude no se
llama desde esta sesión). Al cierre de este informe no se pudo obtener, por dos motivos que están en el log de
consultas (`~/.local/state/minimax-arquitecto/<id>/recordar-confirmacion/consultas.log`):

- `gemini` → **«sin-entidad»**: no está disponible para esta entidad.
- `copilot-auto` → **«cuota»**: Copilot agotó su cuota. El enfriamiento de 30 min es **global** (vive en
  `~/.local/state/minimax-arquitecto/cuota/`, compartido con las demás sesiones), y otra sesión lo re-marcó a las
  05:07:34, un minuto antes del intento.

Dos formas de desbloquearlo:

1. Esperar a que Copilot recupere la cuota y volver a correr
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh confirmar recordar-confirmacion`.
2. Correr ese mismo `confirmar` desde una sesión **Claude**: allí la cadena de confirmación es `claude, claude-api`
   y la segunda opinión la da Claude.

El código está completo y verificado; lo que falta es esa segunda firma, que es lo que desbloquea publicar.

La migración se aplica con el `migrate --force` que ya corre el entrypoint de producción detrás de la compuerta
`APLICAR_MIGRACIONES`, y el workflow respalda la base antes. No hay nada que preparar aparte.
