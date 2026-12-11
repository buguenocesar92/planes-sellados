# Plan rc-cicd2 — tres observaciones de la confirmación de rc-cicd

Misma rama y worktree que `rc-cicd` (`feat/rc-cicd`, `~/Dev/personal/wt-rc-cicd`). **No hacer push.** Solo se tocan
`.github/workflows/ci.yml`, `scripts/cd-desplegar.sh`, `tests/test_ci_workflow.py` y `tests/test_cd.py`.

## Diagnóstico (confirmación de Opus sobre rc-cicd, 2026-11-22)

1. `.github/workflows/ci.yml:79`: `bash -n install.sh scripts/*.sh termux/*.sh` valida solo `install.sh`: con varios
   argumentos, `bash -n` toma el primero como script y el resto como sus argumentos posicionales.
2. `.github/workflows/ci.yml:63`: `apt-get install` sin `apt-get update` previo; en una VM nueva con listas viejas puede
   fallar y dejar el CI en rojo sin causa en el código.
3. `scripts/cd-desplegar.sh` (candado `mkdir "$CD_ESTADO/candado"`): si una corrida muere a medias (corte de luz, OOM,
   `kill -9`), el directorio queda y el CD responde «ocupado» para siempre sin avisar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: tres arreglos puntuales.

## Tarea 1 — Workflow

- Paso «Shell»: `for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f"; done` y luego, si existe `shellcheck`,
  `shellcheck install.sh scripts/*.sh termux/*.sh` (shellcheck sí acepta varios archivos).
- Paso «Herramientas»: con sudo, `sudo apt-get update -qq && sudo apt-get install -y -qq tmux shellcheck`.
- `tests/test_ci_workflow.py`: en `test_workflow_runs_the_full_gate` reemplazar la cadena
  `"bash -n install.sh scripts/*.sh termux/*.sh"` por `'for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f"; done'`
  y agregar:

```python
def test_apt_update_before_install():
    text = WF.read_text()
    assert "apt-get update" in text
    assert text.index("apt-get update") < text.index("apt-get install")
```

Verificación: `uv run pytest -q tests/test_ci_workflow.py` → verde.

## Tarea 2 — Candado del CD con caducidad

`scripts/cd-desplegar.sh`: variable `CD_CANDADO_MAX_MIN` (defecto `30`). Si `mkdir` del candado falla y el directorio
tiene más de `CD_CANDADO_MAX_MIN` minutos (`find "$CD_ESTADO/candado" -maxdepth 0 -mmin +"$CD_CANDADO_MAX_MIN"`
imprime algo), se avisa **una vez** `xeon-rc-orchestrator: candado de CD vencido, se libera` (marca `candado-vencido`
en `CD_ESTADO`, que se borra al terminar una corrida que sí tomó el candado), se borra el candado, se toma de nuevo y
se sigue. Si es reciente → `echo ocupado`, salida 0, como hoy.

Tests nuevos en `tests/test_cd.py`:

```python
def test_stale_lock_is_released(env):
    tmp, repo, log, e = env
    (tmp / "ci").write_text("pendiente\n")
    candado = tmp / "st" / "candado"
    candado.mkdir(parents=True)
    viejo = time.time() - 3600
    os.utime(candado, (viejo, viejo))
    r = _run(e)
    assert r.returncode == 0 and "esperando CI" in r.stdout
    assert "candado de CD vencido" in log.read_text()
    assert not candado.exists()


def test_recent_lock_still_blocks(env):
    tmp, repo, log, e = env
    (tmp / "st" / "candado").mkdir(parents=True)
    r = _run(e)
    assert "ocupado" in r.stdout and not log.exists()
```

(agregar `import time` arriba; `test_lock_held_exits_quietly` existente sigue verde).

Verificación: `uv run pytest -q tests/test_cd.py` → verde; `shellcheck scripts/cd-desplegar.sh` limpio.

## Criterios de aceptación

- `uv run pytest -q` verde; `uv run ruff check .` limpio; `shellcheck install.sh scripts/*.sh termux/*.sh` limpio.
- Commit local por tarea con `git commit --only -- <rutas>`, en español, sin atribución a IA. Sin push.
- `verificar.sh rc-cicd2` para tareas 1–2 (`--rojo` antes) y `final` (suite, ruff, shellcheck,
  `red-team-fuzzer --base develop .`, `universal-pattern-detector --with-semgrep --base develop .`).

## Fuera de alcance

- Todo lo demás.

PLAN_LISTO
