# Bloqueo: el comando de verificación de la Tarea 2 no puede quedar en verde solo

## Motivo exacto

La Tarea 2 implementa el manejador de Copilot y su comando de verificación es
`bats -f "^t[12]: " skills/minimax-con-arquitecto-claude/tests/criticos.bats`.
Tres de los diez tests `t2:` dependen del manejador de **Gemini**, que es la Tarea 3:

- `t2: copilot no disponible (worker rc 3 → 6): pasa a gemini` (`tests/criticos.bats:180-186`)
  espera `orden == "copilot-worker agy"` y `critico-plan.txt == gemini`;
- `t2: copilot con error (rc 1): pasa a gemini` (`:188-196`) espera lo mismo;
- `t2: COPILOT_CUENTA=muni-graneros también salta copilot fuera de ~/Dev/muni` (`:213-221`)
  espera `llamadas agy -eq 1`.

Los tres necesitan que `agy` sea llamado y responda: sin el manejador de Gemini, la cadena salta
de Copilot a opus y nunca llega a `agy`. Al revés tampoco funciona: el grupo `t3:` depende del
veto por procedencia de Copilot (`criticar copilot sin-entidad` en
`t3: repo municipal: se saltan copilot y gemini y critica opus`, `tests/criticos.bats:196-210`),
así que las Tareas 2 y 3 son **una sola unidad de verificación**.

La consecuencia: el comando de la Tarea 2 sale 1 hasta que exista el manejador de la Tarea 3.

## Qué se hizo

- Tarea 2: implemented el manejador de Copilot con su veto por procedencia, su contexto propio
  (`$STATE/critica-copilot`), el plan nuevo redactado y el registro de envíos. Con eso quedan en
  verde 7 de los 10 tests `t2:` (los que no dependen de Gemini) y los 9 de `t1:`.
- Tarea 3: implementado el manejador de Gemini con su bwrap de solo lectura. Con eso quedan en
  verde los tres tests `t2:` que faltaban, los diez `t3:` y el resto de `t1:`.

El código de la Tarea 2 y el de la Tarea 3 quedan en commits separados (un commit por tarea, como
pide el plan). La verificación de la Tarea 2 se vuelve a correr al final de la Tarea 3 y queda en
verde: `bats -f "^t[12]: "` sale 0.

Este archivo se borra al cerrar la corrida: el motivo era del orden de las tareas del plan (no del
entorno) y quedó resuelto dentro del alcance del propio plan.
