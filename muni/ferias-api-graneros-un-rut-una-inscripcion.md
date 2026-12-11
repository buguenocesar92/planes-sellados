# ferias-api-graneros — `un-rut-una-inscripcion`

**Fecha:** 2026-11-10 · **Rama:** `fix/claude-reemplazo-pendiente-20261109` · **Base:** `c2be429`
**Estado:** el plan está **completo y verificado**, con **APROBADO-PROVISIONAL** de Codex
(ronda 10, `revision-10.md`: «los tres hallazgos fueron corregidos y los tests/verificaciones
finales coinciden con los criterios de aceptación»). La confirmación no se pudo hacer en esta
sesión MiniMax (abajo). **Sin push, merge, PR ni despliegue:** el plan los deja fuera de
alcance y la aprobación provisional no los autoriza.

Worktree `~/Dev/muni/.worktrees/api-reemplazo-pendiente-20261109`. Plan sellado
`.superpowers/minimax/un-rut-una-inscripcion/plan.md` (5 tareas). Diff completo desde la base:
30 archivos, +5923 −95, 17 commits.

## Qué se pidió

Que un RUT tenga **una sola inscripción por feria**, y que esa uniquesidad se sostenga sin
correr nada a mano: el alta, la confirmación, la limpieza de las sobras y la purga de lo
reemplazado tienen que hablar del mismo índice.

## Qué se corrigió en esta ronda (los tres hallazgos de la revisión 8)

| Hallazgo | Commit | Qué cambió |
|---|---|---|
| La auditoría/log del comando registraba `por_reemplazar`, un conteo **planificado** | `760fc4d` | El `Log::info` lleva solo lo que se **escribió** (`reemplazadas`, `indices`, `saltadas`, `errores`); el conteo planificado desapareció del contexto. El test prohíbe que vuelva a aparecer. |
| El doble en memoria escribía la inscripción y **después** el índice: un fallo entre medias dejaba una inscripción sin su índice | `24e2749` | El doble **prepara las dos escrituras en copias** y las publica juntas (o no publica ninguna): hay un hook de carrera y una comprobación de la precondición real antes de publicar. |
| El commit solo condicionaba `rutPendiente`: una confirmación concurrente podía instalar `rutIndex` y quedar una confirmada y otra pendiente del mismo RUT | `94200be`, `56e955c` | El commit lleva además un `verify` de la versión observada de `rutIndex` (su ausencia, o su `updateTime` si existía inactivo), y tras un choque se reevalúan **los dos índices** y el espejo. |

## Verificación (`.superpowers/minimax/un-rut-una-inscripcion/verificacion.txt`)

- Tarea 1: `tests/Feature/Ferias/UnaInscripcionPorRutTest.php` → 11 passed.
- Tarea 2: `tests/Feature/Ferias/AltaUnicaPorRutRepositorioTest.php` → 13 passed.
- Tarea 3: `tests/Unit/Ferias/FirestoreRestAltaUnicaPorRutTest.php` + el de arriba → 18 passed.
- Tarea 4: `tests/Feature/Ferias/AltaUnicaPorRutTest.php` + `ModificarDatosTest.php` → 21 passed.
- Tarea 5: `UnaInscripcionPorRutTest` + `EstadoReemplazadaTest` + `FirestoreRestPurgaTest` → 43 passed.
- Cierre: suite completa **3134 passed, 20 skipped** (el skip es el test de YAML, que pide la
  extensión `yaml`); **PHPStan nivel 8 `[OK] No errors`**; **Pint** sin nada pendiente.
- Escáneres: `red-team-fuzzer .` → 0 ALTO (4 MEDIO preexistentes: URL del JWKS desde config y
  tres tests del emulador); `universal-pattern-detector --with-semgrep .` → 0 ALTO (solo
  BAJOS heurísticos preexistentes; el plan decidió **no** introducir patrón de diseño).
- Compuerta de entrega de la skill: **salida 0** (evidencia completa, las 5 tareas en verde,
  escáneres en verde, nada sin commitear).

## Por qué la revisión 9 parecía «cambios sin commit»

La revisión 9 es un snapshot de las **00:35**, anterior a los commits de las 00:41–01:19 que
ya traían las tres correcciones. El árbol estaba limpio; lo que la compuerta vio fue el diff
de la ronda anterior, no el estado entregado. La ronda 10 (Codex) ya revisó el diff final.

## Pendiente: la confirmación del APROBADO-PROVISIONAL

`claude-arquitecto.sh confirmar un-rut-una-inscripcion` sale 6 en esta sesión:

- **Codex** aprobó (ronda 10) y no puede autoaprobar.
- **Gemini**: `revision gemini sin-entidad` — repo municipal, cuenta Google personal vetada.
- **Copilot**: `muni-graneros sin Copilot` (`gh copilot rc=1`) y `gpt-6.1-sol` no disponible;
  no es un enfriamiento que se cure esperando (cada intento reinicia los 30 min).

El slug queda en la cola (`~/.local/state/minimax-arquitecto/pendientes.tsv`) para que lo
confirme una sesión Claude. Diagnóstico con evidencia en `verificacion.txt`.

## Lo que quedó fuera

- **Push, merge, PR y despliegue**: fuera de alcance del plan y bloqueados por la
  aprobación provisional.
- **No hay `bloqueo.md`**: el plan se cumple entero y no hubo bloqueo que documentar.
- La rama `rutIndex` que verifica el commit de producción usa `nombreDeDocumento()`
  (nombre completo del documento), no la ruta relativa que decía el plan al pie de la letra:
  Firestore exige el nombre completo en el campo `verify`, y es lo que ya usa el resto del
  repositorio para sus `verify`.
- La rama defensiva «el índice de las confirmadas existe pero sin `updateTime`» lanza
  `RuntimeException` como pide el plan, pero no tiene un test propio: el plan no lo pidió y
  la revisión no lo reclamó.
