# vigilancia-ia — vig-sin-camara-r2 (2026-12-10)

- Estado: APROBADO por Opus (revision-1.md). PR #3 integrada a `main` (merge 1468777, `--merge --match-head-commit`, rama conservada).
- Cambio: `tests/test_infra.py` arma un entorno mínimo (`PATH`, `HOME` y lo pedido) para cada subproceso; test candado AST. Commit 6f58a6b.
- Evidencia: CI local con Python 3.11 (uv, `.venv` del worktree) y `shellcheck-py==0.11.0.1` bajo `env -i`: `scripts/ci.sh` 206+70 en verde, shellcheck 0. GitHub Actions no corre por facturación de la cuenta (anotación del job 149518525715).
- Despliegue: `~/vigilancia-ia` ff a 1468777, unidad reinstalada, servicio `active (exited)`, NRestarts 0 estable 2,5 min (antes: `auto-restart`, NRestarts 543). Journal: «Cámara local ausente…». Detector `healthy`.
- Incidente: valor de `ANTHROPIC_AUTH_TOKEN` redactado (7+7 ocurrencias) en la evidencia de `vig-sin-camara`, autorizado por César.

## Pendientes de César
- **Rotar `ANTHROPIC_AUTH_TOKEN`** (estuvo en texto plano en disco y en el prompt del revisor).
- `tests/test_cicd.py` y `tests/test_cd_github.py` siguen copiando `os.environ` (otro slug).
- Facturación de GitHub Actions de `buguenocesar92`.
- Adaptar `scripts/cd.sh` a la cámara ausente (pendiente del plan original).
