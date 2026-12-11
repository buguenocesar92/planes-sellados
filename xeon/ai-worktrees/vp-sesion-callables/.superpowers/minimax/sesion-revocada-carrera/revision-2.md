# Revisión 2 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
I have everything I need. Two parallel reviewers split on one item; I've verified it myself.

# Revisión 2 — `sesion-revocada-carrera` (ronda 2 de 4)

**Base**: `2d94d877` → `c20af107`. 1 commit, 1 archivo, +3/−1. Árbol limpio (`sin-commit.txt` 0 bytes; `refs/heads/...` = `c20af107`, padre `2d94d877`).
**Revisión anterior**: `revision-1.md` no dejó hallazgos — el revisor no pudo leer nada (`bwrap: No permissions to create a new namespace`). **No hay ítems `[REPETIDO]`.**

## 1. Criterios de aceptación

| # | Criterio (plan.md) | Estado | Evidencia |
|---|---|---|---|
| 1 | Un solo archivo, el del plan (:24) | ✅ | `diff.patch:1-16` (un hunk); `log.txt:7-8` «1 file changed, 3 insertions(+), 1 deletion(-)» |
| 2 | `instantanea` usa la feria sin `topes_sector` (:25-30) | ✅ | `sesionRevocadaAdmin.test.js:53-54` (helper), `:56` (`await feriaSinMapa()`) |
| 3 | Sin tocar otro test ni `src/` (:31) | ✅ | `diff.patch` — un solo archivo; `cambiados.txt` = una ruta |
| 4 | No se exige `--rojo` (:32) | ✅ | los 6 bloques con `rojo=0` |
| 5 | «el archivo pase 3 veces seguidas» (:32,37) | ✅ | 3 bloques `tarea=1`: `verificacion.txt:1`, `:9485`, `:18964`; fines con `exit=0` en `:9484`, `:18963`, `:28461`. Suite de integración verde en los tres: `Test Files 22 passed (22)` / `Tests 274 passed (274)` en `:9395-9396`, `:18874-18875`, `:28369-28370` — `sesionRevocadaAdmin.test.js` es uno de los 22 |
| 6 | Las 3 corridas bajo `flock …emu.lock` (:34-35) | ✅ | los tres `cmd=` empiezan por `flock /home/cesar/ai-worktrees/.emu.lock` (`:1`, `:9485`, `:18964`) |
| 7 | Commit con el mensaje exacto (:39-40) | ✅ | `log.txt:5` = «test(sesion): la instantánea ignora topes_sector, que escribe el disparador en segundo plano»; autor César, sin `Co-Authored-By` |
| 8 | Final: el comando con los 2 archivos (:44) | ✅ | `verificacion.txt:28462` → fin `exit=0` en `:37940`; verde en `:37851-37852` |
| 9 | `red-team-fuzzer .` (:45) | ✅ | `:37941-37948`: «Hallazgos: 0 ALTO, 0 MEDIO» (`:37945`), `exit=0` |
| 10 | `universal-pattern-detector --with-semgrep .` (:46) | ✅ | `:37949-38324`: «0 ALTO, 0 MEDIO, 41 BAJO» (`:37953`), `exit=0`. Los 41 BAJO son los de la línea base ya aprobada (`sesion-callables/revision-3.md:5`) y ninguno cae en el archivo tocado |
| 11 | Fuera de alcance (:48-49) | ✅ | sin cambios en `src/`, otros tests, `firestore.rules` ni CI; el commit nuevo **no** está publicado (`refs/remotes/graneros/bugfix/claude-sesion-callables-20261127` = `2d94d877`) |

Los 6 bloques están emparejados inicio/fin, ninguno interrumpido; los `exit=` son los reales (`verificar.sh:83-87`).

## 2. Corrección del arreglo (verificada por mí)

- La carrera es real y el arreglo la elimina: el disparador escribe **una sola clave**, `topes_sector`, en `ferias/{id}` (`src/grilla/mantenerGrilla.js:35`, registrado en `src/index.js:168-171`), y `sembrarBase()` (`tests/integracion/entorno.js:65-75`) siembra la feria → el trigger entra en segundo plano (`verificacion.txt:68-70`, «grilla_recalculada» para `f1`).
- El diagnóstico del plan acierta el punto exacto: la línea 69 del archivo original era `expect(await instantanea()).toBe(antes)` (hoy `:71`; el diff inserta 2 líneas antes), corroborado por `sesion-callables/reporte.md:35-48`.
- Ningún otro escritor en segundo plano toca lo que la instantánea mide: los disparadores de resumen escriben sólo `ferias/{id}/publico/resumen` (`src/publico/resumen.js:36`, `:206`), que no está en las 7 medidas (`sesionRevocadaAdmin.test.js:55-58`); `puestos`, `operaciones_admin`, `historial`, `plantillas_feria` y `operaciones_admin` los escriben sólo callables, de forma sincrónica.
- **Excluir `topes_sector` no pierde capacidad de detección**: su valor es `topesSector(sectores)`, una proyección pura (`compartido/grillaPuestos.js:77-86`), y tanto el disparador (`:35`) como `adminRecalcularGrillaSectores` (`:83`→`:63`→`:35`) escriben **el mismo valor**: el campo no puede atribuir la escritura. Y la aserción que prueba la revocación es la de error (`:67-70`), que sigue en pie.
- Precedente ya en el repo: `tests/integracion/grillaSectores.test.js:211`.

## 3. Seguridad

Sin cambios en `src/`, reglas ni CI. Sin secretos, sin PII, sin superficies nuevas de inyección/IDOR/SSRF; no se toca auth ni autorización. Escáneres: 0 ALTO / 0 MEDIO.

## 4. Fuera de alcance

Nada. Un solo archivo de test; `src/`, `firestore.rules`, CI y push intactos.

## 5. CAMBIOS

**1. `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53` — el comentario afirma un invariante falso.**

Dice: «La feria sin `topes_sector`: lo escribe el disparador de la grilla en segundo plano, **no la callable**». La segunda mitad es falsa: `adminRecalcularGrillaSectores` está en `CASOS` (`:41`) y esa callable escribe `topes_sector` (`app/functions/src/grilla/mantenerGrilla.js:83` → `:63` `recalcularTodas` → `:35` `tx.update(ref, { topes_sector: topesSector(...) })`), aunque después de la guardia de sesión (`:81` `exigirSesionVigente`).

Por qué bloquea: ese comentario es **la única justificación escrita** de por qué ese campo sale de la aserción «no escribió nada», y quien lo lea ($(la|el) mantenedor) concluirá que la callable nunca lo escribe. Si `topes_sector` dejara de ser una proyección pura de `sectores`, la exclusión empezaría a esconder escrituras reales sin que nadie lo note. El enunciado viene del plan (`plan.md:13`, «lo escribe solo el disparador, nunca las callables bajo prueba»), que se contradice con el caso que él mismo nombra como fallido en CI.

**Corrección exacta** — sustituir la línea 53 por:

```js
/** La feria sin `topes_sector`: lo escriben el disparador de la grilla (en segundo plano) y `adminRecalcularGrillaSectores`
 *  (después de la guardia de sesión), y escriben el MISMO valor — `topes_sector` es una proyección pura de `sectores`
 *  (`app/functions/compartido/grillaPuestos.js:77`). El campo no dice quién lo escribió, así que no puede servir de señal
 *  de «la callable no escribió nada». */
```

**Sin cambio de comportamiento**: NO tocar el helper `feriaSinMapa` (`:54`) ni `instantanea` (`:55-58`), ni devolver `topes_sector` a la instantánea.

**Evidencia a re-registrar** (para que los pares (tarea, comando) queden en verde sobre el árbol entregado):

- `bash $S/verificar.sh sesion-revocada-carrera 1 'flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones -- tests/integracion/sesionRevocadaAdmin.test.js'` — 3 veces, `exit=0`.
- `bash $S/verificar.sh sesion-revocada-carrera final 'flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones -- tests/integracion/sesionRevocadaAdmin.test.js tests/integracion/sesionRevocada.test.js'`
- `bash $S/verificar.sh sesion-revocada-carrera final 'red-team-fuzzer .'`
- `bash $S/verificar.sh sesion-revocada-carrera final 'universal-pattern-detector --with-semgrep .'`
- Commit: `git commit --only -m "test(sesion): el comentario del mapa dice quién escribe topes_sector" -- app/functions/tests/integracion/sesionRevocadaAdmin.test.js`

## 6. Observaciones (no bloqueantes)

1. **El filtro de archivo del comando del plan es inerte** (defecto del plan, no de la implementación): `test:funciones` no lee `${FILTROS}` (`app/package.json:14`; sólo `test:reglas` en `:13`), así que el argumento tras `--` queda como variable que nadie lee (`scripts/ci/relojDeMediodia.mjs:125-130`). Cada «corrida del archivo» ejecutó la suite de integración **completa** (22 archivos/274 pruebas) más 33/486 unitarias, y el bloque final otros 22/274. La evidencia es **más fuerte** que la pedida e idéntica al job `test-funciones` del CI (`.github/workflows/ci-cd.yml:272`). Para enfocar de verdad: `npx vitest run <archivo>`.
2. **Preexistente y fuera de alcance**: `verificarCorreoPropio` escribe `limites_verificacion_correo/{uid}` **antes** de la guardia de sesión (`app/functions/src/usuarios/verificarCorreoPropio.js:59-65` vs `:70`), y la instantánea no cuenta esa colección: en ese caso «no escribe nada» es más fuerte que lo que la aserción comprueba. No lo introduce este diff y `src/` está fuera de alcance (`plan.md:49`): ticket para su propia ronda.
3. El slug padre dejó un rojo en `app npm run test:unit` por una fecha vencida; queda **arreglado en la base** de este slug (merge `2d94d877`, commit `4a703f87`): `app/tests/unit/gestionFormulariosFaltantes.test.jsx:19-20` fija el reloj.

## 7. NO VERIFICADO

- La premisa del plan sobre la corrida de CI 46093799720 / job 140825603626 (no hay `gh` ni red en esta sesión): corroborada sólo de forma indirecta — la aritmética de líneas sitúa el fallo en la comparación de instantáneas (`:69` antes del diff = `:71` hoy) y `sesion-callables/reporte.md:35-48` describe ese mismo fallo con `topes_sector` como única diferencia.
- `git diff --check`: sin shell en esta sesión. Las líneas añadidas no traen espacio al final (`diff.patch:9-13`) y el CI no ejecuta `diff --check` ni linter sobre `app/functions` (`.github/workflows/ci-cd.yml`, leído completo; `app/functions/package.json:6-15` no define script de lint).
- No ejecuté la suite: todo el verde procede de `verificacion.txt`, contrastado con el código y el diff.

---

El arreglo es correcto y el plan está cumplido punto por punto; lo único que pido es una línea de comentario, porque es la que documenta —y hoy afirma mal— la única razón por la que ese campo sale de la aserción.


El último agente terminó su barrido íntegro del log (38.325 líneas). No aporta nada que contradiga mi revisión; la confirma en un punto que ya había detectado por mi cuenta:

- **Los 6 bloques están emparejados inicio/fin, todos `rojo=0` y `exit=0`**, ninguno interrumpido (último cierre en `:38324`, la última línea con contenido). Coincide exactamente con lo que leí en `verificacion.txt`.
- **Corrobora la observación 1** (el filtro del comando es inerte): el bloque `final`, que añade `sesionRevocada.test.js` al argumento, reporta los mismos conteos que los tres bloques de la tarea — `Test Files 22 passed (22)` / `Tests  274 passed (274)` (`:37851-37852` frente a `:9395-9396`, `:18874-18875`, `:28369-28370`). Los 22 archivos son los de `tests/integracion` en los cuatro casos; el argumento tras `--` no acota nada porque `test:funciones` no lee `${FILTROS}` (`app/package.json:14`; sólo `test:reglas` en `:13`). La evidencia es más fuerte que la pedida e idéntica al job `test-funciones` del CI.
- El resto del informe (tiempos con el reloj pineado por `libfaketime`, los 41 BAJO del detector) ya estaba en mi revisión.

El único ítem de CAMBIOS sigue siendo el mismo: el comentario de `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53` afirma «no la callable», y `adminRecalcularGrillaSectores` (`CASOS:41` → `src/grilla/mantenerGrilla.js:83` → `:63` → `:35`) sí escribe `topes_sector`. Corrección de una línea, sin cambio de comportamiento, con re-registro de la evidencia sobre el árbol entregado.

El resto — los 11 criterios de aceptación, la corrección del arreglo, la seguridad y el alcance — queda aprobado con la evidencia citada.


Los dos últimos agentes cerraron y confirman lo que ya había verificado por mi cuenta. No aparece nada nuevo que mueva el veredicto:

**Estado del log (`verificacion.txt`, 38.325 líneas)** — 12 marcadores `### VERIFICAR`: 6 `inicio` ↔ 6 `fin`, emparejados y en orden, **todos `rojo=0` y `exit=0`**, ninguno sin cerrar. Los 8 resúmenes de vitest dicen `passed` (33 archivos/486 unitarias + 22 archivos/274 de integración en cada uno de los 4 bloques con emulador). `red-team-fuzzer`: 0 ALTO / 0 MEDIO (`:37945`). `universal-pattern-detector`: 0 `[ALTO]`, 0 `[MEDIO]`, 41 `[BAJO]` (`:37953`) — ninguno en el archivo tocado, los mismos de la línea base ya aprobada.

**Alcance en git** — `git status --porcelain` vacío, un solo commit (`c20af107`) sobre `2d94d877`, un solo archivo (+3/−1), y el commit **no** está publicado (`refs/remotes/graneros/bugfix/claude-sesion-callables-20261127` = `2d94d877`).

Dos precisiones de honestidad sobre mi propia revisión:

1. La evidencia de git de arriba la obtuve leyendo los metadatos de `.git` del worktree (refs, reflog, `COMMIT_EDITMSG`) y los volcados del arquitecto (`diff.patch`, `log.txt`, `sin-commit.txt`, `cambiados.txt`), **no** ejecutando `git` yo: en esta sesión no hay herramienta de shell (`ToolSearch` no devuelve `Bash`). Es lo mismo que.harían los comandos, pero lo declaro como lectura de estado, no como salida capturada por mí.
2. Se mantiene el **NO VERIFICADO** de la premisa del plan sobre la corrida de CI 46093799720 / job 140825603626 (no hay `gh` ni red aquí) y el de `git diff --check`.

La observación 1 queda reforzada por dos vías independientes: el bloque `final`, que añade `sesionRevocada.test.js` al argumento, reporta los mismos `22 passed (22)` / `274 passed (274)` que los bloques de la tarea (`:37851-37852` vs `:9395-9396`, `:18874-18875`, `:28369-28370`) — el filtro del comando es inerte porque `test:funciones` no lee `${FILTROS}` (`app/package.json:14`; sólo `test:reglas` en `:13`). La evidencia es más fuerte que la pedida, no más débil.

Queda un solo ítem de CAMBIOS, el ya detallado: el comentario de `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53` afirma «no la callable», y `adminRecalcularGrillaSectores` (`CASOS:41` → `src/grilla/mantenerGrilla.js:83` → `:63` → `:35`) sí escribe `topes_sector`. Una línea, sin cambio de comportamiento, con re-registro de la evidencia sobre el árbol entregado. Todo lo demás —los 11 criterios de aceptación, la corrección del arreglo, la seguridad y el alcance— queda aprobado con la evidencia citada.


Ambos agentes cerraron. Sus informes finales no agregan nada nuevo: confirman los 6 bloques emparejados con `exit=0`, los 8 resúmenes de vitest en verde, 0 `[ALTO]`/0 `[MEDIO]`/41 `[BAJO]`, y el estado de git (árbol limpio, un commit, un archivo, sin push).

Sobre la salvedad metodológica que_SIGNALÓ el último agente —que el ~90 % del log son trazas de emulador verificadas por muestreo uniforme—: no altera nada. Los marcadores `### VERIFICAR`, los 8 resúmenes de vitest y la sección completa de los dos escáneres están en zonas leídas de forma contigua (y por mí directamente), y el otro barrido leyó las 38.325 líneas íntegras de corrido. En cualquier caso, una traza suelta con la palabra «failed» en la salida del emulador no podría ocultar un fallo: la autoridad es el resumen de vitest («22 passed (22)», «274 passed (274)») y el `exit=0` que escribe `verificar.sh` desde el código real del comando, no del `tee`.

Cierro entonces. Resumen de la ronda:

- **Los 11 criterios de aceptación del plan se cumplen**, con evidencia por línea en `verificacion.txt` y por archivo:línea en el código.
- **El arreglo es correcto**: excluir `topes_sector` elimina la carrera del disparador y no pierde capacidad de detección, porque el campo es una proyección pura de `sectores` (`compartido/grillaPuestos.js:77-86`) y tanto el disparador como `adminRecalcularGrillaSectores` escriben el mismo valor; la aserción que prueba la revocación es la de error (`:67-70`), intacta.
- **Seguridad**: sin cambios en `src/`, reglas ni CI; sin secretos ni PII; 0 ALTO / 0 MEDIO en los dos escáneres.
- **Fuera de alcance**: nada; el commit nuevo ni siquiera está publicado.
- **Un único ítem de CAMBIOS**, de una línea y sin cambio de comportamiento: el comentario de `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53` afirma «no la callable», y es falso (`adminRecalcularGrillaSectores`, `CASOS:41` → `src/grilla/mantenerGrilla.js:83` → `:63` → `:35`). Es la única justificación escrita de por qué ese campo sale de la aserción «no escribió nada»; conviene que diga la verdad.
- **Tres observaciones no bloqueantes** quedan registradas: el filtro del comando del plan es inerte (la evidencia fue más fuerte que la pedida), `verificarCorreoPropio` escribe `limites_verificacion_correo/{uid}` antes de la guardia de sesión (`src/usuarios/verificarCorreoPropio.js:59-65` vs `:70`, preexistente y ajeno a este plan), y el rojo del slug padre por fecha vencida ya está arreglado en la base (`app/tests/unit/gestionFormulariosFaltantes.test.jsx:19-20`).
## Revisor 2: seguridad
## Revisión — `sesion-revocada-carrera` (ronda 2/4)

**Alcance revisado:** commit `c20af107` (único, 1 archivo, 3 inserciones / 1 borrado) contra el plan sellado, más `verificacion.txt` (38 325 líneas, 6 bloques). La revisión anterior (`revision-1.md`) no llegó a leer nada (falló el lector de comandos), así que no hay ítems previos que contrastar.

### Cumplimiento del plan (verificado)

- **Tarea 1** implementada tal cual: `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53-56` — helper `feriaSinMapa` que quita `topes_sector` y se usa como primer elemento de `instantanea`. Sin tocar `src/`, reglas, CI ni otros tests (`diff.patch`; `log.txt`).
- **Diagnóstico confirmado con evidencia propia:** el disparador `grillaPorFeria` (`app/functions/src/index.js:168-171`) sí corre en el emulador y escribe `topes_sector` en segundo plano (log `verificacion.txt:68-77`), y `sembrarBase()` siembra `ferias/f1`, `f2`, `fg` sin ese campo (`app/functions/tests/integracion/entorno.js:65-75`). La carrera diagnosticada es real.
- **Verificación (6 bloques, 6/6 `exit=0`, ningún `inicio` sin `fin`):** 3 corridas de `tarea=1` con el comando del plan (L1-9484, L9485-18963, L18964-28461), `final` con los dos archivos de test (L28462-37940), `red-team-fuzzer .` (0 ALTO, 0 MEDIO, L37941-37948) y `universal-pattern-detector --with-semgrep .` (0 ALTO, 0 MEDIO, 41 BAJO de smells preexistentes, L37949-38324). Sin `FAIL`/`AssertionError` en ningún bloque.
- **Fuera de alcance:** respetado. Sin secretos ni datos personales en el diff; sin cambios en código de producción → sin nueva superficie de inyección, IDOR o SSRF.

### Hallazgo

1. **`app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53` — el comentario afirma una premisa falsa y, por lo mismo, la comparación «no escribe nada» quedó vacía para `adminRecalcularGrillaSectores`.**
   - Qué está mal: el plan afirma (y el código repite) que `topes_sector` «lo escribe solo el disparador, nunca las callables bajo prueba». Es falso: la callable bajo prueba **sí** escribe ese campo — `crearRecalcularGrillaSectores` → `recalcularTodas` → `recalcularGrilla` → `tx.update(ref, { topes_sector: ... })` (`app/functions/src/grilla/mantenerGrilla.js:35`, `:57-64`, `:83`), y `devs` está autorizado para `editar_matriz` (`app/functions/compartido/permisos.js:87`), de modo que con la guardia de sesión rota esa callable escribiría el mapa (`topes_sector` es la proyección que las reglas consultan para el tope de puestos por sector).
   - Consecuencia: excluidos `topes_sector`, **nada de lo que esa callable puede escribir sigue comparado**. Para el caso `adminRecalcularGrillaSectores` la línea 71 (`expect(await instantanea()).toBe(antes)`) ya no prueba nada: el test sigue detectando la regresión por las aserciones del error (`:67-70`, `exigirSesionVigente` lanza antes de escribir, `app/functions/src/sesion.js:27-31`), pero la segunda mitad del título del test («y no escribe nada») quedó vacía, y el comentario documenta justo lo contrario de lo cierto — que es lo que un mantenedor necesita leer para creer que esa callable no escribe el mapa y, con ello, que la guardia de sesión se puede tocar.
   - **Corrección exacta esperada** (una sola tarea, en este mismo archivo): hacer el mapa determinista en vez de invisible, para que la comparación vuelva a tener valor y la carrera desaparezca en la raíz.
     1. Importar `topesSector` de `../../compartido/grillaPuestos.js` (`:77`) y `FERIA_BASE` de `./entorno.js` (`:31`).
     2. En **los dos** `beforeEach` de este archivo (`:61` y `:90`), después de `await sembrarBase();`, escribir el mapa que corresponde a los sectores sembrados: `await db.doc(\`ferias/${FERIA}\`).update({ topes_sector: topesSector(FERIA_BASE.sectores) });`. Con el mapa ya al día, el disparador ve `topesAlDia` y no escribe (`app/functions/src/grilla/mantenerGrilla.js:22-24`, `:45`, y la transacción de `:30-38` relee el documento actual), así que `topes_sector` queda estable.
     3. Volver `instantanea` (`:55-58`) a comparar la feria **completa** (`await leer(\`ferias/${FERIA}\`)`), eliminar el helper `feriaSinMapa` (`:53-54`) y dejar el comentario diciendo la verdad: el mapa va sembrado al día para que el disparador no escriba y la comparación pueda incluirlo.
     4. Si se decide **conservar la exclusión** en vez de lo anterior: es aceptable solo si el comentario pasa a decir la verdad —que lo escriben el disparador **y** `adminRecalcularGrillaSectores`— y deja escrito que en ese caso la prueba de «no escribe nada» la hacen las aserciones del error (`:67-70`), no la comparación. En esa variante el archivo no debe insinuar que la comparación cubre ese campo.

### Notas (no bloquean)

- El filtro de vitest del comando del plan **es inerte**: `app/package.json:14` (`test:funciones`) no usa `${FILTROS}` —solo lo usa `test:reglas` (`:13`)—, así que `relojDeMediodia.mjs` sí recibe y valida el filtro (`:113-129`) pero el comando interno `npm --prefix functions run test:integracion` lo ignora. Lo registrado son 4 corridas de la suite **completa** de integración (22 archivos / 274 tests), lo que incluye los dos archivos del plan: el criterio «el archivo pase 3 veces seguidas» queda satisfecho a fortiori. Sirve para el plan, no como defecto del cambio.
- Coherente con el precedente del repo (`app/functions/tests/integracion/grillaSectores.test.js:211`), aunque allí el patrón se usa para afirmar que los escritores de `topes_sector` no tocan nada más, no para detectar escrituras.
## Revisor 3: tests
Los dos exploradores (barrido de `verificacion.txt` y búsqueda de otras instantáneas de feria completa) siguen en marcha; no cierro el veredicto hasta tenerlos. Lo que ya verifiqué por cuenta propia queda fijo:

- El diff es de un solo archivo (`app/functions/tests/integracion/sesionRevocadaAdmin.test.js`, +3/−1) y el commit `c20af107` no está publicado (`refs/heads/…` = `c20af107`, `refs/remotes/graneros/…` = `2d94d877`).
- Los seis bloques de `verificacion.txt` están emparejados y en verde: tres corridas de la tarea 1 con el comando exacto del plan (`verificacion.txt:1`, `:9485`, `:18964`, fines en `:9484`, `:18963`, `:28461`), el bloque final con los dos archivos (fin `exit=0` en `:37940`), `red-team-fuzzer` (0 ALTO / 0 MEDIO, `:37945`) y `universal-pattern-detector` (0 ALTO / 0 MEDIO / 41 BAJO, `:37953`).
- El disparador `grillaPorFeria` sí corre en el emulador de esta suite y escribe `topes_sector` en segundo plano (`verificacion.txt:68-70`, «grilla_recalculada» para `f1`): la carrera diagnosticada es real.

Te devuelvo el veredicto en cuanto lleguen los exploradores.

Los exploradores cerraron. El primero confirma lo que ya había verificado yo por lectura directa (12 marcadores, 6 bloques emparejados, todos `rojo=0`/`exit=0`, los 8 resúmenes de vitest en `passed`, sin `FAIL`); el segundo no pudo barrenar `verificacion.txt` sin shell, así que su barrido lo hice yo. Completo el análisis con lo que me faltaba y entrego el veredicto.

# Revisión 2 — `sesion-revocada-carrera` (ronda 2 de 4)

**Alcance**: `2d94d877` → `c20af107`. 1 commit, 1 archivo, +3/−1 (`diff.patch`, `log.txt:7-8`). Árbol limpio y commit **no publicado** (`refs/heads/bugfix/claude-sesion-callables-20261127` = `c20af107`; `refs/remotes/graneros/…` = `2d94d877`).
**Revisión anterior**: `revision-1.md` no dejó hallazgos (el revisor no pudo leer nada: `bwrap`). **No hay ítems `[REPETIDO]`.** Los otros dos revisores de esta ronda (`revisor-2-criterios.md`, `revisor-2-seguridad.md`) señalan el mismo defecto que yo, y ese sí está sin corregir.

## 1. Cumplimiento del plan (verificado)

| # | Criterio (plan.md) | Estado | Evidencia |
|---|---|---|---|
| 1 | Un solo archivo, el del plan (:24) | ✅ | `diff.patch:1-16` (un hunk); `log.txt:7-8` |
| 2 | `instantanea` usa la feria sin `topes_sector` (:25-30) | ✅ | `sesionRevocadaAdmin.test.js:53-56` |
| 3 | Sin tocar otro test ni `src/` (:31) | ✅ | `diff.patch` — un solo archivo |
| 4 | No se exige `--rojo` (:32) | ✅ | los 6 bloques con `rojo=0` |
| 5 | «el archivo pase 3 veces seguidas» (:32,37) | ✅ | 3 bloques `tarea=1` (`:1`, `:9485`, `:18964`), fines `exit=0` (`:9484`, `:18963`, `:28461`); integración verde en los tres: `Test Files 22 passed (22)` / `Tests 274 passed (274)` (`:9395-9396`, `:18874-18875`, `:28369-28370`) |
| 6 | Las 3 corridas bajo `flock …emu.lock` (:34-35) | ✅ | los tres `cmd=` empiezan por `flock /home/cesar/ai-worktrees/.emu.lock` |
| 7 | Commit con el mensaje exacto (:39-40) | ✅ | `log.txt:5`, autor César, sin atribución de IA |
| 8 | Final: comando con los 2 archivos (:44) | ✅ | `:28462` → fin `exit=0` en `:37940`; verde en `:37851-37852` |
| 9 | `red-team-fuzzer .` (:45) | ✅ | `:37941-37948`: «0 ALTO, 0 MEDIO», `exit=0` |
| 10 | `universal-pattern-detector --with-semgrep .` (:46) | ✅ | `:37949-38324`: «0 ALTO, 0 MEDIO, 41 BAJO», `exit=0`. Los 41 BAJO están en `src/` y el front, ninguno en el archivo tocado |
| 11 | Fuera de alcance (:48-49) | ✅ | sin cambios en `src/`, otros tests, reglas ni CI; sin push |

Los 6 bloques cubren 1–38324 sin huecos; ningún `inicio` sin `fin`; ningún resumen de vitest dice `failed`.

## 2. El arreglo, en lo que sí es correcto

- La carrera es real y el arreglo la elimina: el disparador `grillaPorFeria` (`src/index.js:168-171`) corre en el emulador de esta suite —«grilla_recalculada» para `f1` en `verificacion.txt:68-70`— y escribe **una sola clave**, `topes_sector` (`src/grilla/mantenerGrilla.js:35`). `sembrarBase()` (`tests/integracion/entorno.js:65-75`) siembra `ferias/f1` sin ese campo → el disparador entra en segundo plano. Excluir ese campo elimina exactamente la diferencia que rompía la comparación.
- Ningún otro escritor en segundo plano toca lo que la instantánea mide: los disparadores de resumen escriben sólo `ferias/{id}/publico/resumen` (`src/publico/resumen.js:36`, `:206`), fuera de las 7 medidas (`sesionRevocadaAdmin.test.js:55-58`); `historial`, `plantillas_feria`, `operaciones_admin` y `puestos` los escriben sólo callables, de forma sincrónica.
- Las aserciones que prueban la revocación (`:67-70`: código, `details.codigo` y mensaje) quedan intactas.

## 3. CAMBIOS

**1. `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:53-54` — el comentario afirma un invariante falso y, por lo mismo, la comparación «no escribe nada» quedó vacía para `adminRecalcularGrillaSectores`.**

Qué está mal, en dos partes:

- El comentario dice: «lo escribe el disparador de la grilla en segundo plano, **no la callable**». La segunda mitad es falsa: `adminRecalcularGrillaSectores` está en `CASOS` (`:41`) y esa callable **sí** escribe `topes_sector` — `crearRecalcularGrillaSectores` → `recalcularTodas` (`src/grilla/mantenerGrilla.js:83` → `:63`) → `tx.update(ref, { topes_sector: topesSector(...) })` (`:35`) — y `devs` está autorizado para `editar_matriz` (`compartido/permisos.js:87`). El error viene del plan (`plan.md:13`: «lo escribe solo el disparador, nunca las callables bajo prueba»), que se contradice con el caso que él mismo nombra como fallido en CI.
- Consecuencia sobre el test: excluido `topes_sector`, **el único campo que esa callable puede escribir es el único que quedó fuera de la aserción** (`:71`). Para ese caso, la segunda mitad del título del test («y no escribe nada») ya no prueba nada: la revocación sigue probada por las aserciones del error (`:67-70`, `exigirSesionVigente` lanza en `src/sesion.js:27-31` antes de escribir, `src/grilla/mantenerGrilla.js:81`), pero una regresión del tipo «escribe y después lanza» —guardia movida después del recálculo— pasaría en verde. Y `topes_sector` no es un campo cualquiera: es la proyección que las reglas de Firestore consultan para el tope de puestos por sector.

Corrección exacta esperada — **quitar la carrera en la raíz en vez de esconder el campo**, y comparar el documento completo:

1. Importar `topesSector` de `../../compartido/grillaPuestos.js` (`:77`) y `FERIA_BASE` de `./entorno.js` (`:31`).
2. En los **dos** `beforeEach` de este archivo (`:61` y `:90`), después de `await sembrarBase();`, escribir el mapa que ya corresponde a los sectores sembrados:
   `await db.doc(\`ferias/${FERIA}\`).update({ topes_sector: topesSector(FERIA_BASE.sectores) });`
   Invariante a preservar: ese valor tiene que ser **exactamente** el que escribiría el disparador (`topesSector(sectores)`, `mantenerGrilla.js:35`), para que `topesAlDia` (`:22-24`, `:45`) dé verdadero y el disparador no escriba en segundo plano. Como la semilla usa la misma función pura, el disparador puede escribir lo mismo y el documento queda estable en contenido.
3. Volver `instantanea` (`:55-58`) a comparar la feria **completa** (`await leer(\`ferias/${FERIA}\`)`), eliminar el helper `feriaSinMapa` (`:53-54`) y dejar el comentario diciendo la verdad: el mapa va sembrado al día para que el disparador no escriba y la comparación pueda incluirlo.
4. Re-registrar la evidencia sobre el árbol entregado: las 3 corridas del comando de la tarea 1 y los 3 comandos del final, y commitear el archivo (`git commit --only -m "…" -- app/functions/tests/integracion/sesionRevocadaAdmin.test.js`).

**Conservar la exclusión no es equivalente**: si se prefiere no tocar el `beforeEach`, el comentario tiene que decir que lo escriben el disparador **y** `adminRecalcularGrillaSectores`, y dejar escrito que en ese caso la prueba de «no escribió nada» la hacen las aserciones del error, no la comparación. Con el código como está, ninguna de las dos variantes está: el comentario afirma un invariante falso y la comparación está vacía para ese caso.

## 4. Observaciones (no bloqueantes)

1. **El filtro de archivo del comando del plan es inerte** (defecto del plan, no de la implementación): `test:funciones` (`app/package.json:14`) no lee `${FILTROS}` —sólo `test:reglas` (`:13`)— y `scripts/ci/relojDeMediodia.mjs:125-130` pone el filtro en el entorno, donde nadie lo expande. Las tres «corridas del archivo» ejecutaron la suite de integración **completa** (22 archivos/274 pruebas) más la unitaria (33/486). La evidencia es más fuerte que la pedida e idéntica al job `test-funciones` del CI (`.github/workflows/ci-cd.yml:272`). Para enfocar de verdad: `npx vitest run <archivo>`.
2. **La misma carrera sigue viva en dos archivos más de la misma suite** (preexistente; el plan los dejó fuera de alcance, `plan.md:49`):
   - `app/functions/tests/integracion/adminGuardarSectores.test.js:78-82` — `const antes = await leer(\`ferias/${F}\`)` … `expect(await leer(\`ferias/${F}\`)).toEqual(antes)`: compara el documento **completo** de una feria sembrada sin `topes_sector`; si el disparador escribe en medio, falla.
   - `app/functions/tests/integracion/plantillas.test.js:63-64` — `expect(Object.keys(nueva).filter((k) => !CLAVES_FERIA.includes(k))).toEqual([])`: `topes_sector` no está en `CLAVES_FERIA` (`:9`), así que si el disparador escribe el mapa en la feria recién creada antes de esa lectura, la aserción falla.
   Mismo arreglo de una línea en cada uno; no lo introduce este diff. Ticket para su propia ronda.
3. **Preexistente y ajeno a este plan**: `verificarCorreoPropio` escribe `limites_verificacion_correo/{uid}` (`src/usuarios/verificarCorreoPropio.js:59-65`) **antes** de la guardia de sesión (`:70`), y la instantánea no cuenta esa colección: en ese caso «no escribe nada» es más fuerte que lo que comprueba la aserción. `src/` está fuera de alcance.
4. El rojo del slug padre por fecha vencida ya está arreglado en la base de este slug (merge `2d94d877`, commit `4a703f87`: `app/tests/unit/gestionFormulariosFaltantes.test.jsx:19-20` fija el reloj).

## 5. NO VERIFICADO

- La premisa del plan sobre la corrida de CI 46093799720 / job 140825603626: sin `gh` ni red en esta sesión. Corroborada solo de forma indirecta — la aritmética de líneas sitúa el fallo original en la comparación de instantáneas (`:69` antes del diff = `:71` hoy) y el disparador está probado en el emulador de esta misma suite (`verificacion.txt:68-70`).
- No ejecuté la suite: todo el verde procede de `verificacion.txt`, contrastado con el código y el diff.
- `git diff --check`: sin shell en esta sesión. Las líneas añadidas no traen espacio al final (`diff.patch:9-13`) y el CI no corre linter sobre `app/functions` (`app/functions/package.json:6-15` no define script de lint).

---

El arreglo es correcto y el plan está cumplido punto por punto; lo que pido es que el mapa se siembre al día y vuelva la comparación completa, porque el comentario actual —la única justificación escrita de por qué ese campo sale de la aserción— afirma un invariante falso y, con él, la mitad de la prueba del caso `adminRecalcularGrillaSectores` queda vacía.


No pude ejecutar ese pipeline ni responderle al subagente por mensaje, así que te explico el estado y le doy el equivalente de lo que pedía, que es más útil que la salida de `grep`:

**Bloqueo de herramientas (comprobado por mí):** esta sesión no tiene shell — mi propia llamada devuelve `Bash is disabled for this session, in subagents as well as here` — y `ToolSearch` no me expone `SendMessage` (devuelve lista vacía para cualquier consulta), así que tampoco puedo devolverle el stdout al subagente: su mensaje llega a esta sesión (yo), no a él. No queda ningún agente con Bash disponible en esta sesión.

**La reordered que pedía no hace falta:** el orden de recorrido de `grep -r` no cambia ninguna conclusión de la revisión. El barrido lo hice leyendo cada archivo candidato, que es evidencia más fuerte que un listado de coincidencias. Esto es lo que encontré en `app/functions/tests/integracion/` comparando el **documento completo** de una feria antes/después (o sus claves), que es lo que el disparador `grillaPorFeria` puede perturbar:

- `sesionRevocadaAdmin.test.js:55-58` — la instantánea; lo corrige este diff.
- `adminGuardarSectores.test.js:78-82` — `expect(await leer(\`ferias/${F}\`)).toEqual(antes)`.
- `plantillas.test.js:63-64` — `expect(Object.keys(nueva).filter((k) => !CLAVES_FERIA.includes(k))).toEqual([])`; `topes_sector` no está en `CLAVES_FERIA` (`:9`).

Y no son vulnerables por leer campos concretos: `sesionRevocada.test.js`, `adminGuardarEquivalencias.test.js`, `adminGuardarSectoresCascada.test.js`, `adminGuardarUsuario.test.js`, `bloqueoPuestos.test.js`, `registrarVenta.test.js`, `verificarCorreoPropio.test.js`, `resumenPublico.test.js` (compara el doc del resumen, no la feria) y `grillaSectores.test.js` (proyecto propio `demo-grilla-sectores`: el disparador real no le pega — así lo dice su cabecera, `:2-4`).

**Cobertura honesta:** no leí línea por línea `bitacora.test.js` (sólo los primeros 60 renglones), `carrilDReautorizar.test.js`, `carrilDUsuarios.test.js`, `gestionarBloqueo.test.js`, `http.test.js`, `plantillasEquivalencias.test.js`, `registrarVentaAsignacion/Concurrencia/Topes.test.js` ni `reportes.test.js`: quedan **NO VERIFICADOS** por mí en esta ronda.

**Un dato que faltaba y ya cerré por fuente primaria:** la regla que consume el mapa está en `app/firestore.rules:494-502` (`puestoNuevoDeGrilla` → `get(rutaFeria(feriaId)).data.get(['topes_sector', d.sector], {'total': 0})` → `d.numero <= tope.total`) y `:321-326` (`topesSectorIntacto`: el navegador no lo cambia, lo deriva el disparador de `sectores`). Con eso, la afirmación de que el campo excluido es la proyección que las reglas consultan para el tope por sector queda anclada en el archivo de reglas, no sólo en el comentario de `compartido/grillaPuestos.js:69`.

**Estado:** la revisión de la ronda 2 está entregada: 11/11 criterios de aceptación cumplidos, el arreglo es correcto en su mecánica, y queda **un** ítem de CAMBIOS — que el mapa se siembre al día (`topesSector(FERIA_BASE.sectores)` en los dos `beforeEach`) y vuelva la comparación del documento completo, porque el comentario de `sesionRevocadaAdmin.test.js:53` afirma un invariante falso («no la callable», siendo que `adminRecalcularGrillaSectores` escribe ese campo) y deja la mitad de la prueba del caso «no escribe nada» vacía.


Third request for the same command; la respuesta es la misma y no cambia: **no hay shell en esta sesión, ni para mí ni para ningún subagente**, y `ToolSearch` tampoco me expone `SendMessage` (devuelve vacío para cualquier consulta), así que no puedo devolverle stdout a quien lo pide — los mensajes de subagente me llegan a mí, no al revés. Ningún agente con Bash es alcanzable desde aquí.

Además, lo que ese agente persigue ya está resuelto por fuentes primarias, sin necesidad del `grep`:

- **Escribe** `topes_sector`: sólo el disparador `grillaPorFeria` (`app/functions/src/grilla/mantenerGrilla.js:35`, registrado en `src/index.js:168-171`) y la callable `adminRecalcularGrillaSectores` (`:83` → `:63` `recalcularTodas` → `:35`).
- **Lee** `topes_sector`: las reglas, en `app/firestore.rules:494-502` (`puestoNuevoDeGrilla` → `get(rutaFeria(feriaId)).data.get(['topes_sector', d.sector], {'total': 0})` → `d.numero <= tope.total` y el id `tope.prefijo + '_' + numero`), y `:321-326` (`topesSectorIntacto`: el navegador no lo cambia).
- El campo es una proyección pura de `sectores`: `app/functions/compartido/grillaPuestos.js:77-86` (`topesSector`), documentada en `:69`.
- Y el mapa se consulta por el panel con el mismo criterio (`app/src/lib/topesPuestos.js` en el inventario del repo).

Con eso, el punto que sostenía el ítem de CAMBIOS queda verificado sin depender de ningún barrido pendiente: el campo excluido de la instantánea es el que las reglas consultan para el tope por sector, y la callable bajo prueba también lo escribe.

**Estado de la ronda:** la revisión está entregada y cerrada con un único ítem de CAMBIOS (que el mapa se siembre al día en los dos `beforeEach` y vuelva la comparación del documento completo, en vez de esconder el campo detrás de un comentario que afirma un invariante falso). No hace falta ninguna salida de explorador adicional para decidirla; el inventario de archivos vulnerable que pedían ya lo entregué en el mensaje anterior (`adminGuardarSectores.test.js:78-82` y `plantillas.test.js:63-64` son las dos instancias restantes de la misma carrera, preexistentes y fuera del alcance del plan).
VEREDICTO: CAMBIOS
