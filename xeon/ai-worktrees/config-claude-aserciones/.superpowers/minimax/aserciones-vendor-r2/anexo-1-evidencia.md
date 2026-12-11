# Anexo: qué se registró en `verificacion.txt` y qué queda fuera de alcance

Este anexo es la nota que el brief deja para el slug (el estado sellado no se edita a mano).
No es una instrucción: son datos sobre la evidencia.

## 1. Los bloques del final: los comandos del plan, ejecutados por el código bajo revisión

Los bloques anexados al final los escribió el `verificar.sh` **de esta rama**
(`skills/minimax-con-arquitecto-claude/scripts/verificar.sh`), que es el código que se revisa:

| cmd | exit | qué demuestra |
|---|---|---|
| suite completa `carga-segura aserciones-vendor-r2 -- bats skills/minimax-con-arquitecto-claude/tests/` | 0 | 404/404 `ok` |
| `grep -qF "0 assertions" ... && bats .../documentacion-patrones.bats` | 0 | las tres frases del plan en `SKILL.md` |
| `red-team-fuzzer .` | 0 | 13 archivos analizados, 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 | el comando exacto del plan, sobre el diff |
| `universal-pattern-detector --with-semgrep --todo .` | 0 | 93 archivos analizados de verdad (no 0) |
| `test -z "$(git diff --name-only b184941..HEAD \| grep -vxE ...)"` | 0 | solo cambian las tres rutas que el plan permite |

## 2. Por qué están los dos comandos del detector

Este plan pide `universal-pattern-detector --with-semgrep .`. Sobre el diff de la rama (bash,
`.bats` y Markdown) ese comando no analiza ningún archivo: sale 0 diciendo "0 archivos analizados".
Con el código de esta rama (`scripts/verificar.sh:182`, `PATRON_SIN_EVIDENCIA_FIJO`) esa salida se
marca `SIN EVIDENCIA` y sale **66**: un verde sin análisis no es verde. La revisión 1 ofrecía dos
vías ("debe registrar `SIN EVIDENCIA` y `exit=66`, **o** el detector debe analizar archivos
reales"); la revisión 2 pidió conservar únicamente el comando del plan. quedaron los dos: el
comando del plan, que es el que la revisión 2 pide conservar, y el mismo detector con `--todo .`,
que analiza 93 archivos reales en vez de 0. Los 49 MEDIO que reporta son de `skills/seguridad-web/*`,
que no son de esta rama; el exit es 0.

Sobre el diff, el detector no tiene nada que ver: el diff es bash, `.bats` y Markdown.

## 3. Por qué el archivo tiene bloques viejos que no se pueden quitar

`verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`; la compuerta de entrega lo
contrasta byte a byte con el espejo que vive fuera del repo. Los bloques anteriores los registró
el `verificar.sh` **instalado** (`~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`),
anterior a esta rama: no tiene la regla `sin-evidencia` (66) ni la guarda de `vendor/` enlazado (67).
Por eso el bloque viejo del detector quedó con `exit=0` aunque su salida dice "0 archivos analizados".

No se puede borrar ni recortar (ni dejar un `verificacion*` hermano al lado: la compuerta lo
rechaza). La única forma de tener una evidencia limpia es un slug nuevo, que es lo que se hizo en
`aserciones-vendor-r3`.

## 4. El commit `2940325` es de otro carril, no de este

La revisión 2 pide "eliminar exclusivamente los cambios posteriores a `6d42574`". Esos cambios son
la entrega del carril `aserciones-vendor-r3`: su plan los pide expresamente ("una frase de
documentación" + el test que la fija) y su revisión
(`.superpowers/minimax/aserciones-vendor-r3/revision-1.md`, la del arquitecto vigente) los aprobó.
Este plan se selló el 3-dic, cuando el código estaba en `6d42574`; el 10-dic el carril `r3` movió el
`HEAD` a `2940325` con una entrega aprobada.

Deshacer ese commit:
- borraría una entrega aprobada de otro carril y dejaría su evidencia registrada (404 tests,
  `sa-doc` incluido) sin correspondencia con el código;
- contradiría el plan más reciente del carril;
- y no cerraría este carril igual, porque el otro ítem (evidencia nueva) solo se puede rehacer en
  un slug nuevo.

Por eso no se deshizo. Lo que sí se hizo: repetir las verificaciones prescritas con el código bajo
revisión, para que la cola de la evidencia sean los comandos del plan.

## 5. Lo que falta para cerrar este carril

- Evidencia limpia, sin los bloques viejos: exige un slug nuevo (aquí el estado está sellado y este
  archivo es de solo anexar). Ya existe: `aserciones-vendor-r3`, aprobado por el arquitecto vigente
  con el mismo `HEAD`.
- El `HEAD` en `6d42574` sin el commit de `r3`: es una decisión de arquitecto (re-planificar o
  re-sellar estos dos carriles, o dar por cerrado el trabajo en `r3`).
