Bloqueo al crear el commit local obligatorio de la Tarea 1. Git no puede escribir el índice administrativo del worktree, que el entorno reporta como solo lectura.

Comando:

```text
git -c core.fsmonitor=false commit --only -m "CI: el e2e de n8n declara pipefail y los tests ejecutan el paso del secret y el de make; ci.yml queda limpio para actionlint" -- tests/estaticos/e2e-n8n-workflow.bats .github/workflows/e2e-n8n.yml .github/workflows/ci.yml
```

Salida exacta:

```text
fatal: Unable to create '/home/cesar/Dev/personal/mvp/hefesto-bundle/.git/worktrees/hefesto-bundle-e2e-cobranza/index.lock': Read-only file system
```

PARA
