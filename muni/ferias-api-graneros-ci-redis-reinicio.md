# ferias-api-graneros: ci-redis-reinicio (2026-11-16)

- PR #83 (hotfix/claude-ci-redis-reinicio-20261116 -> main), commit 54f0df1. Sin fusionar: lo hace César.
- Job nuevo `reinicio` en ci.yml: corre tests/despliegue/redis-reinicio.sh y worker-se-recupera.sh (imagen mínima: base del Dockerfile + supervisor).
- CI del PR: verde (run 43850453444; job reinicio 1m49s).
- Rojo comprobado en el CI real: run 43850494981 sobre una rama desechable sin el arreglo (ya borrada); fallan los dos pasos.
- Revisión: copilot sin cuota; codex APROBADO provisional (salida 4); confirmar con Claude opus APROBADO (salida 0).
- Pendiente: las pruebas antiguas de tests/despliegue/ siguen fuera del CI (down --volumes sobre el compose completo con volúmenes de nombre fijo).
