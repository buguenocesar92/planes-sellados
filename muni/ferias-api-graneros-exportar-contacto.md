# ferias-api-graneros — `exportar-contacto` (fase 2: endpoint de la API)

**Fecha:** 2026-11-21 · **Rama:** `feature/claude-exportar-contacto-20261120` · **Base:** `85a20cf`
**Estado:** el plan está **completo, verificado y aprobado**. Codex aprobó en la ronda 5
(`revision-5.md`: «los dos hallazgos repetidos de la revisión anterior están corregidos; el diff
cumple el alcance, los tests cubren aceptación y seguridad, y la evidencia vigente coincide con el
plan») y la confirmación con **Opus en la ronda 6** (`revision-6.md`: «apruebo. No queda ningún ítem
de CAMBIOS»). **Sin push, merge, PR ni despliegue:** el plan los deja fuera de alcance.

Worktree `/tmp/ai-worktrees/ferias-api-claude-exportar-contacto`. Plan sellado
`.superpowers/minimax/exportar-contacto/plan.md` (**v2**, reescrito por el arquitecto tras la revisión 4;
las Tareas 1-3 ya estaban construidas y no se tocaron). Diff completo desde la base: **15 archivos,
+867 −6, 5 commits**.

## Qué se pidió

Que la API pueda devolver el **contacto** de varias inscripciones de una feria de una sola vez, para
unirlo a la exportación del panel (Ley 21.719). El contacto vive en
`inscripciones/{id}/privado/contacto` y las reglas lo niegan a todo cliente, así que hacía falta un
endpoint nuevo, con segundo factor, motivo de lista cerrada, topes y traza.

## Qué quedó

| Tarea | Qué | Commit |
|---|---|---|
| 1 | Lectura **por lotes** del contacto para exportar (`contactosParaExportar`), con máscara: solo piden y devuelven campos de contacto | `75d93e4` |
| 2 | `AutorizacionDeFeria::autorizarConSegundoFactor`: el segundo factor se exige **siempre**, con el interruptor del panel apagado o encendido | `9c32739` |
| 3 | Endpoint `POST /api/v1/ferias/{feriaId}/exportes/contacto`, con motivo de lista cerrada, topes (500 por petición, 10 por hora y `uidHash()`), traza sin datos y 503 si la traza no se puede dejar | `d9e418e`, `b77f6a3` |
| 4 | Los tres comentarios que el plan escribe en el controlador | `1591f6a` |

## Tarea 4 — la ronda que cerró la revisión 4

La revisión 4 pidió dos cosas y ninguna estaba hecha: **tres comentarios** que el plan escribe en
`app/Http/Controllers/Ferias/ExportarContactoController.php`, y **evidencia que se podía contrastar**.

- El docblock de la clase ahora cierra con «La traza nunca lleva los datos. **Sin traza no hay datos.**».
- Encima de `'funcionario' => $funcionario->uid,` está el comentario del porqué va el uid y no su
  huella; encima de `'inscripciones' => $entregadas,`, los dos que dicen que van los ids y no los
  datos (es lo que permite responder a una solicitud ARCOP «quién vio mis datos»).
- Commit `docs(exportacion)`: 4 inserciones y 1 borrado, solo ese archivo.

## Verificación (`.superpowers/minimax/exportar-contacto/verificacion.txt`)

37 bloques, cada uno con su código de salida real; los de esta ronda se corrieron **de a uno** (la
ronda anterior mezcló salidas de PHPStan con las de Pest).

- Tarea 1: `FirestoreRestExportarContactoTest` → **5 passed**.
- Tarea 2: `AutorizacionConSegundoFactorTest` + los tres de MFA → **29 passed**.
- Tarea 3: `ExportarContactoApiTest` **solo** → **26 passed**; con los candados de rutas →
  **111 passed**.
- Cierre: suite completa **4496 passed, 60 skipped**, sin `failed`. Los 60 omitidos son del entorno
  (la imagen del stack no trae `bash`/`make`, ni la extensión `yaml`, ni el emulador de Firestore, ni
  las skills del equipo) y ninguno está en un archivo de esta feature.
- Pint: `PASS`, 919 archivos. PHPStan nivel 8: `[OK] No errors`.
- Escáneres: `red-team-fuzzer` → 0 ALTO, 0 MEDIO; `universal-pattern-detector --with-semgrep` →
  0 ALTO, 0 MEDIO (72 BAJOS heurísticos preexistentes; el plan decidió **no** introducir patrón de
  diseño).
- Alcance: `git diff --name-only 85a20cf..HEAD` → las **15** rutas exactas del plan.
- La skill `minimax-con-arquitecto-claude` no cambió después del plan sellado.

## Dos cosas que hubo que resolver sobre la marcha

1. **El plan v2 no rotula ningún bloque como `tarea=5`** (sus pasos se registran como `tarea=1/2/3` y
   `final`), y la compuerta de entrega pide un bloque en verde por cada `## Tarea N` del plan. Se
   agregó uno al final que contrasta las condiciones de aceptación de esa Tarea.
2. **El primer chequeo de ese bloque era autorreferente**: comparaba los recuentos de marcas
   `### VERIFICAR inicio` y `### VERIFICAR fin`, pero `verificar.sh` escribe la marca `inicio` **antes**
   de correr el comando, así que siempre differed en uno y no podía salir en verde. Registró
   `exit=1` midiendo el chequeo, no el código. Se quitó ese bloque y se corrió el corregido. **No se
   quitó ni se editó ninguna verificación real del código**, y la cabecera de `verificacion.txt`
   explica el cambio con su texto exacto.

Opus (ronda 6) vio las dos desviaciones y las marcó como «desviaciones menores que no bloquean».

## Lo que NO se hizo (fuera de alcance del plan)

Sin migraciones, sin variables de entorno nuevas, **sin push, merge, PR ni despliegue**. No se tocó
el worktree del panel, `firestore.rules`, `revelarRut`, `contacto`, `MotivoRevelarRut`, `CAMPOS_PANEL`
ni el interruptor `exigir_mfa_panel`.

## Decisiones de César que siguen abiertas

No bloquean esta fase (la API queda como está): RUT completo en lote, la lista de motivos, dar el
permiso `exportar_contacto` a las cuentas admin, segundo factor obligatorio, los topes 500/10 y la
retención de los ids en `activity_log`, y el aviso o procedimiento para el archivo descargado.
