# vigilancia-ia — vig-shellcheck

**Fecha:** 2026-11-22 · **Rama:** `fix/shellcheck` (worktree `/tmp/ai-worktrees/vig-shellcheck`) · **Base:** `48de044`
**Alcance:** solo `.github/workflows/ci.yml` y `tests/test_cd_github.py`. Plan sellado `vig-shellcheck`: el CI instala
shellcheck en vez de suponerlo.

## Qué se cambió

1. **El CI instala shellcheck.** El run del paso `Dependencias` (`.github/workflows/ci.yml:37`) pasa de
   `pip install -r detector/requirements-test.txt -r tests/requirements.txt` a la misma línea más
   `shellcheck-py==0.11.0.1`. La versión va fijada a la exacta y el paso sigue siendo anterior al paso `shellcheck`, así
   que el ejecutable ya está en el PATH cuando se invoca `shellcheck scripts/*.sh`.
2. **Test de aceptación.** `test_workflow_instala_shellcheck_fijado` (`tests/test_cd_github.py:164`) verifica con regex
   que el paso `Dependencias` pide esa versión exacta y que el orden de los pasos es `Dependencias` → `shellcheck`.

Por qué: el run 45013958691 (22-nov, VM del Xeon) terminó con `shellcheck: command not found` (exit 127) porque la
imagen de las VMs no trae shellcheck y el workflow lo suponía instalado. La rueda de PyPI `shellcheck-py` trae el
binario oficial y se instala sin sudo ni apt, que es lo que las VMs garantizan.

## Evidencia

- Fase roja registrada antes del cambio (`verificacion.txt`): el test falla con `AssertionError: assert None` (exit 1).
- Suite completa: **56 tests en verde** (55 al inicio; 1 nuevo).
- `red-team-fuzzer .`: 0 alto/medio. `universal-pattern-detector --with-semgrep .`: 0 alto/medio/bajo.
- Revisión de arquitecto: **APROBADO** (`revision-2.md`, Gemini, salida 4 por zona sensible) y confirmado por segunda
  opinión independiente (`revision-3.md`, Copilot, salida 0). Cola de provisionales liberada.

## Fuera de alcance (no tocado)

`scripts/`, `deploy/`, `detector/`, `.env` y cualquier otro paso del workflow. Sin push ni `gh`: la rama queda local y
commiteada (`ce466d3`), sin atribución a IA.
