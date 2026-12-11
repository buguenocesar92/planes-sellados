# Bloqueo: Tarea 3 (rama de rojo remoto)

El plan (sección «Tarea 3», segundo comando) dice:

    git -C "$W" checkout feature/r7-whatsapp-spec -- tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php

No se puede ejecutar: `feature/r7-whatsapp-spec` apunta a `2b7d364003ee80b27174f1f49eb833f0950cd46f` (la base) y
el archivo no existe ahí. Salida real:

    $ git rev-parse feature/r7-whatsapp-spec
    2b7d364003ee80b27174f1f49eb833f0950cd46f
    $ git cat-file -e feature/r7-whatsapp-spec:tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php
    fatal: la ruta 'tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php' existe en disco, pero no en 'feature/r7-whatsapp-spec'

El propio encabezado del plan dice que el trabajo de r3 va en `feature/r7-whatsapp-r3`, y que `feature/r7-whatsapp-spec`
avanza a esta rama por fast-forward recién cuando se apruebe r2. El test commiteado en 2.1 está en
`feature/r7-whatsapp-r3` (commit `bbe7d4c3`).

Corrección probable (la decide el arquitecto, no el constructor): sacar el archivo de `feature/r7-whatsapp-r3` (o
del commit `bbe7d4c3`) en vez de `feature/r7-whatsapp-spec`. El resto de la Tarea 3 y su verificación no cambian.

Estado: no se creó el worktree `/home/cesar/ai-worktrees/r7wa3-rojo` ni la rama `test/r7-whatsapp-r3-rojo`.
Tareas 1 y 2 terminadas con su rojo y sus tres verdes en `verificacion.txt`.

## Resuelto por el arquitecto (3-dic)
El arquitecto creó la rama con el archivo tomado de `feature/r7-whatsapp-r3` (el mismo contenido de bbe7d4c3) y registró la verificación literal de la Tarea 3: `RAMA_ROJO_R3_OK`, exit=0. La causa fue la ruta de rama vieja en el plan, error del arquitecto.
