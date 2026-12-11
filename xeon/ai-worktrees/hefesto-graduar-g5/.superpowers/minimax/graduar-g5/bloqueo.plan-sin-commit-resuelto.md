# Bloqueo — Tarea 8 (verificación final), bloque 1 (precondición)

La precondición del plan (`test -z "$(git status --short)"`) sale con `exit=1`
(`verificacion.txt`, última línea: `### VERIFICAR fin tarea=final rojo=0 exit=1`).

Causa exacta: `git status --short` devuelve ` M .superpowers/minimax/graduar-g5/plan.md`.
`plan.md` está versionado y el arquitecto lo reescribió (versión 2) sin commitearlo.
HEAD sí es `b286995c97803da6b8ff7fa2d99b6d5415171e96`.

El plan manda detenerse si un bloque falla y no ejecutar los siguientes. Tampoco
puedo resolverlo yo: editar, commitear o revertir `plan.md` está prohibido para el
implementador.

Salidas posibles (decide el arquitecto):
1. Commitear `plan.md` (por ejemplo `git commit --only -- .superpowers/minimax/graduar-g5/plan.md`)
   y volver a lanzar la ronda; pero entonces `HEAD` cambia y los chequeos de
   `HEAD=b286995c...` del plan dejan de coincidir.
2. Ajustar la precondición y la limpieza final del plan para ignorar `plan.md`
   (`git status --short -- . ':!.superpowers'`) y mantener el `HEAD` fijado.

No se ejecutó ningún bloque posterior (suite, PHPStan, Pint, MariaDB, contenedor
real, URLs, schemas, escáneres, modos, limpieza).
