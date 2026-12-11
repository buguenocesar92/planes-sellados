# Anexo: qué se registró en `verificacion.txt` y qué queda fuera de alcance

Este anexo es la nota que el brief deja para el slug (el estado sellado no se edita a mano).
No es una instrucción: son datos sobre la evidencia.

## 1. Los bloques del final: el plan, ejecutado por el código bajo revisión

Los bloques anexados al final los escribió el `verificar.sh` **de esta rama**
(`skills/minimax-con-arquitecto-claude/scripts/verificar.sh`), que es el código que se revisa:

| cmd | exit | qué demuestra |
|---|---|---|
| suite completa `carga-segura aserciones-vendor -- bats skills/minimax-con-arquitecto-claude/tests/` | 0 | 404/404 `ok`: la suite incluye el test `sa-doc` que la revisión pedía que quedara cubierto |
| `grep -qF "0 assertions" ... && bats .../documentacion-patrones.bats` | 0 | las tres frases del plan en `SKILL.md` |
| `red-team-fuzzer .` | 0 | 13 archivos analizados, 0 ALTO, 0 MEDIO |
| `test -z "$(git diff --name-only b184941..HEAD \| grep -vxE ...)"` | 0 | solo cambian las tres rutas que el plan permite |

La cola de la evidencia es exactamente la lista de comandos del plan, en el orden del plan, y
**sin el detector**: este plan declara `## Sin universal-pattern-detector`, así que el detector no
se corre.

## 2. Por qué el archivo tiene bloques viejos que no se pueden quitar

`verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`; la compuerta de entrega lo
contrasta byte a byte con el espejo que vive fuera del repo. Los bloques anteriores los registró
el `verificar.sh` **instalado** (`~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`),
anterior a esta rama: no tiene la regla `sin-evidencia` (66) ni la guarda de `vendor/` enlazado (67).
Por eso el bloque viejo del detector (`verificacion.txt:441-448`) quedó con `exit=0` aunque su salida
dice "0 archivos analizados": con el código de esta rama esa salida se marca `SIN EVIDENCIA` (66).

No se puede borrar ni recortar (ni dejar un `verificacion*` hermano al lado: la compuerta lo
rechaza). La única forma de tener una evidencia limpia es un slug nuevo, que es lo que se hizo en
`aserciones-vendor-r3`.

## 3. El commit `2940325` es de otro carril, no de este

La revisión 2 pide "eliminar las líneas 62–68" del archivo de tests (el test `sa-doc`) porque este
plan pedía contenido exacto. Esos cambios son la entrega del carril `aserciones-vendor-r3`:
su plan los pide expresamente ("una frase de documentación" + el test que la fija) y su revisión
(`.superpowers/minimax/aserciones-vendor-r3/revision-1.md`, la del arquitecto vigente) los aprobó.
Este plan se selló el 3-dic, cuando el código estaba en `6d42574`; el 10-dic el carril `r3` movió el
`HEAD` a `2940325` con una entrega aprobada.

Deshacer ese commit:
- borrar una entrega aprobada de otro carril y dejar su evidencia registrada (404 tests, `sa-doc`
  incluido) sin correspondencia con el código;
- contradecir el plan más reciente del carril;
- y no cerraría este carril igual, porque el otro ítem (evidencia nueva) solo se puede rehacer en
  un slug nuevo.

Por eso no se deshizo. Lo que sí se hizo: repetir las verificaciones prescritas con el código bajo
revisión, para que la evidencia cubra el test añadido y la cola sea la del plan.

## 4. Lo que falta para cerrar este carril

- Evidencia sin el bloque del detector: exige un slug nuevo (aquí el estado está sellado y este
  archivo es de solo anexar). Ya existe: `aserciones-vendor-r3`, aprobado por el arquitecto vigente
  con el mismo `HEAD`.
- El `HEAD` en `6d42574` sin el commit de `r3`: es una decisión de arquitecto (re-planificar o
  re-sellar estos dos carriles, o dar por cerrado el trabajo en `r3`).
