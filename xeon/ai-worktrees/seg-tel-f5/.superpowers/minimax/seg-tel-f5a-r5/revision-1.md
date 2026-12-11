# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea 2): ~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-tel-f5:/repo -w /repo/infra/transcripcion-1511 python:3.12.15-slim-bookworm sh -c "pip install -q -r requirements-dev.txt && pytest -q"
2. Verificación interrumpida (tarea 2): ~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-tel-f5:/repo -w /repo/infra/transcripcion-1511 python:3.12.15-slim-bookworm sh -c "pip install -q -r requirements-dev.txt && pytest -q -k \"a1 or a3\""
VEREDICTO: CAMBIOS
