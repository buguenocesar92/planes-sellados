# Bloqueo del constructor

La Tarea 1 llegó a verde, pero no se puede cumplir el commit obligatorio. El comando requerido:

```text
git -c core.fsmonitor=false commit --only -m 'Acelera el CI filtrando E2E y consolidando el veredicto' -- tools/ci/cambios-por-ruta.sh tools/ci/ci-listo.sh .github/workflows/ci.yml tests/Unit/FiltrosPorRutaDelCiTest.php
```

falla antes de ejecutar hooks porque el sandbox rechaza la creación de:

```text
/home/cesar/Dev/muni/inventario-graneros/.git/worktrees/inv-ci-rapido/index.lock
```

Error recibido: `Read-only file system`.

El worktree permite modificar sus archivos, pero su gitdir compartido no permite actualizar el índice ni crear el commit. No se continuaron las Tareas 2 y 3.

Resuelto por el arquitecto (4-dic): el sandbox de codex workspace-write no deja escribir en el gitdir común; se relanza el constructor sin sandbox para commitear y seguir con las Tareas 2 y 3.
