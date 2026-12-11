# xeon-rc-orchestrator · rc-venv-python (29-nov)

- Causa: el 26-nov el sistema pasó a Python 3.14 y quitó 3.12; el venv quedó sin site-packages y bot, vigilante de
  cuenta y rc-fleet cayeron con `ModuleNotFoundError: xeon_rc` (3 días). El 29-nov 12:38 un `install.sh` recreó el venv
  sobre el 3.12 de uv y el bot volvió.
- Arreglo: `.python-version` = 3.12, `uv sync --managed-python`, `install.sh` falla antes de tocar unidades si el venv
  no importa `xeon_rc`. Tests que reproducen la caída.
- Constructor MiniMax; revisión Claude Fable 5.2: APROBADO ronda 1. PR #3 a develop (rama feature/rc-venv-python).
