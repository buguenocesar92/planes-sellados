# Bloqueo: dos constructores sobre el mismo worktree y el mismo verificacion.txt

Fecha: 2026-12-02. Slug `traductor-programa-r2`.

## Qué pasó

- El código de las tareas 1 a 5 ya está commiteado (98b570fe, 9cf2abe2, 1bb8cbc2, 85290cc4, 488b9688, 65f502aa).
  El r2 solo rehace la evidencia, así que no escribí código nuevo.
- Mientras corría la tarea 2, vi que hay otro proceso trabajando el mismo plan en este mismo worktree:
  `claude-sub-construye.sh traductor-programa-r2` (pid 2666387, con su `tee` a `construccion-1.log`).
  Sus marcas se intercalan con las mías en `verificacion.txt`: bloques `inicio` sin `fin`
  (líneas 1817-1818, 5908-5909, 6444-6445) y un `fin` ajeno que se empareja con otro `inicio`.
- La primera orden de la tarea 1 del plan (`git rev-parse HEAD | tee .superpowers/minimax/traductor-programa/base-carril.txt`)
  la corrió alguien: `base-carril.txt` pasó de `a8af8753…` a `0d71a8db…` (HEAD actual). Con eso, las
  comprobaciones `base..HEAD` de la tarea 6 quedan vacías (falsos verdes). El valor correcto era
  `a8af87535b2eb466f7013e1baa5cf50f0aa712e1`. No lo restauré porque queda fuera de lo que puedo editar.
- Los dos constructores reescriben el árbol (`git checkout <base> -- <rutas>` para reproducir los rojos),
  así que cada uno puede estar probando el código a medias del otro.

## Evidencia registrada por mí (sin errores propios)

- Tarea 1: rojo `exit=2` (38 fallos) y verde `exit=0` para Expresiones y Operaciones, con el comando literal del plan.
- Tarea 2: los dos rojos registrados (`exit=2`). Detuve a mano la cadena de verdes a medias, y por eso
  hay un `inicio tarea=2 rojo=0 … ContratoTest.php` sin `fin`.

## Qué falta y qué hace falta decidir

Tareas 2 (verdes), 3, 4, 5 y 6 (cierre local). No sigo hasta que quede un solo constructor sobre este slug,
porque `verificacion.txt` es de solo anexar y cada bloque cruzado lo ensucia más.
Para limpiarlo, el arquitecto tiene que retirar los marcadores rotos (`VERIFICAR-RETIRADO`) y restaurar
`base-carril.txt`, y luego se repiten los comandos en serie.
