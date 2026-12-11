# Plan rc-cd-vigila-bot: el CD vigila que el bot esté vivo

## Diagnóstico

- Del 26 al 29-nov el bot estuvo caído (`ModuleNotFoundError: No module named 'xeon_rc'`, venv roto por el cambio
  de Python del sistema) y nadie se enteró. El timer del CD corrió cada 2 min y respondió «al día»:
  `scripts/cd-desplegar.sh:66-73` sale con `exit 0` cuando el commit remoto ya está desplegado, sin mirar si el bot
  está activo ni si el entorno importa el paquete. La comprobación de salud solo existe después de un despliegue
  (`scripts/cd-desplegar.sh:126-136`).
- `deploy/xeon-rc-orchestrator.service.in:13-14` tiene `Restart=always` y `RestartSec=5` sin `StartLimit*`: la unidad
  acumuló 17.428 reinicios en silencio, siempre en `activating (auto-restart)`, nunca en `failed`.
- El vigilante de cuenta (`deploy/xeon-rc-orchestrator-cuenta.service.in:8`) y `~/bin/rc-fleet` usan el mismo venv:
  fallaron por la misma causa (por eso `xeon-rc-orchestrator-cuenta.service` figuraba `failed`). Vigilar que el
  intérprete del venv importe `xeon_rc` los cubre a los tres.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una comprobación de salud más en un script de shell y dos directivas de systemd; un arreglo de causa no es un patrón.

## Tarea 1: el CD comprueba la salud en cada corrida, avisa y reinstala

Archivos: `scripts/cd-desplegar.sh`, `tests/test_cd.py`, `README.md`.

Contrato (`scripts/cd-desplegar.sh`):
- Variable nueva sobreescribible: `CD_PYTHON="${CD_PYTHON:-$CD_REPO/.venv/bin/python}"`.
- Marcadores en `$CD_ESTADO`: `bot-caido` (ya se avisó la caída) y `bot-sigue-caido` (ya se avisó que la
  reinstalación no bastó).
- La vigilancia corre **en cada corrida, justo después de tomar el candado (paso 1) y antes del `git fetch`**.
  No termina el script: deja el resultado en una variable (`salud=0` sano, `salud=1` sigue caído) y el flujo sigue,
  porque un commit nuevo puede traer justamente el arreglo.
- «Sano» significa las dos cosas:
  1. `"$CD_PYTHON" -P -c 'import xeon_rc'` sale 0 (salida descartada), y
  2. o bien `"$CD_SYSTEMCTL" --user is-enabled -q xeon-rc-orchestrator.service` falla (bot sin credencial: no se
     exige), o bien `"$CD_SYSTEMCTL" --user is-active -q xeon-rc-orchestrator.service` sale 0. Si `is-active` falla,
     se espera `sleep "$CD_ESPERA_SALUD"` y se vuelve a preguntar una vez: solo dos fallos seguidos cuentan (así el
     hueco de `RestartSec` de un reinicio normal no dispara una reinstalación).
- Motivo: `entorno de Python roto` si falla (1); `bot inactivo` si falla (2).
- Si está sano: si existe `bot-caido`, se borran `bot-caido` y `bot-sigue-caido` y se avisa
  `xeon-rc-orchestrator: bot recuperado`. Nada más.
- Si no está sano:
  1. Si no existe `bot-caido`: se crea y se avisa `xeon-rc-orchestrator: <motivo>, se reinstala`.
  2. `"$CD_SYSTEMCTL" --user reset-failed xeon-rc-orchestrator.service || true` (con `StartLimit` la unidad puede
     estar en `failed` y negarse a arrancar).
  3. `"$CD_INSTALAR" || true`.
  4. `sleep "$CD_ESPERA_SALUD"` y se vuelve a evaluar «sano» (sin la doble espera).
  5. Sano: se borran los dos marcadores y se avisa `xeon-rc-orchestrator: bot recuperado`; `salud=0`.
  6. No sano: `salud=1`; si no existe `bot-sigue-caido`, se crea y se avisa
     `xeon-rc-orchestrator: sigue caído tras reinstalar`.
- En la salida «al día» (paso 4) el script termina con `exit "$salud"` (antes `exit 0`). El resto de las salidas no
  cambia. Los avisos llevan solo estado y nombres: nunca salida de comandos, rutas ni logs.
- Actualizar el comentario de cabecera y numerar el paso nuevo. `README.md`: 2-3 líneas en la sección de despliegue
  explicando que el CD vigila el bot y el entorno en cada corrida, avisa una vez y reinstala.

Cambios permitidos en tests existentes de `tests/test_cd.py` (el falso de systemctl registra cada llamada, y ahora
se llama siempre):
- En el fixture `env`, agregar `"CD_PYTHON": "/usr/bin/true"` al entorno.
- En `test_waits_while_ci_pending`: reemplazar
  `not log.exists()` por `"AVISO" not in (log.read_text() if log.exists() else "")` y lo mismo para `"INSTALAR"`.
  `test_recent_lock_still_blocks` debe seguir pasando **sin tocarlo** (con candado ajeno no se vigila nada).
- Ningún otro test existente se modifica.

Test primero. Agregar al final de `tests/test_cd.py`:

```python
def _vigilado(env, *, activo, python_ok=True, instalar_repara=False, al_dia=True):
    """Prepara falsos con estado: el bot está activo si existe tmp/activo; el venv sirve si existe tmp/python-ok."""
    tmp, repo, log, e = env
    bin_dir = Path(e["CD_GH"]).parent
    _fake(bin_dir, "sctl", f'echo "SCTL $*" >> "{log}"\n'
                           'if [[ "$*" == *is-enabled* ]]; then exit "${SCTL_ENABLED:-0}"; fi\n'
                           f'if [[ "$*" == *is-active* ]]; then [[ -e "{tmp}/activo" ]]; exit; fi\n'
                           'exit 0\n')
    repara = f'touch "{tmp}/activo" "{tmp}/python-ok"\n' if instalar_repara else ""
    _fake(bin_dir, "instalar", f'echo "INSTALAR" >> "{log}"\n{repara}')
    _fake(bin_dir, "py", f'echo "PY $*" >> "{log}"\n[[ -e "{tmp}/python-ok" ]]\n')
    if activo:
        (tmp / "activo").touch()
    if python_ok:
        (tmp / "python-ok").touch()
    (tmp / "ci").write_text("pendiente\n")
    if al_dia:
        (tmp / "st").mkdir(exist_ok=True)
        (tmp / "st" / "desplegado").write_text(_head(tmp / "seed") + "\n")
    return {**e, "CD_PYTHON": str(bin_dir / "py")}


def test_vigila_sano_no_hace_nada(env):
    tmp, repo, log, _ = env
    r = _run(_vigilado(env, activo=True))
    texto = log.read_text()
    assert r.returncode == 0 and "al día" in r.stdout
    assert "PY -P -c import xeon_rc" in texto
    assert "INSTALAR" not in texto and "AVISO" not in texto


def test_vigila_bot_caido_avisa_reinstala_y_recupera(env):
    """Reproduce el 26-nov: commit ya desplegado («al día») con el bot caído."""
    tmp, repo, log, _ = env
    r = _run(_vigilado(env, activo=False, instalar_repara=True))
    texto = log.read_text()
    assert r.returncode == 0, r.stderr
    assert "AVISO xeon-rc-orchestrator: bot inactivo, se reinstala" in texto
    assert "SCTL --user reset-failed xeon-rc-orchestrator.service" in texto
    assert texto.count("INSTALAR") == 1
    assert "AVISO xeon-rc-orchestrator: bot recuperado" in texto
    assert texto.index("reset-failed") < texto.index("INSTALAR")
    assert not (tmp / "st" / "bot-caido").exists()
    assert "al día" in r.stdout


def test_vigila_entorno_roto_aunque_el_bot_figure_activo(env):
    tmp, repo, log, _ = env
    r = _run(_vigilado(env, activo=True, python_ok=False, instalar_repara=True))
    texto = log.read_text()
    assert r.returncode == 0, r.stderr
    assert "AVISO xeon-rc-orchestrator: entorno de Python roto, se reinstala" in texto
    assert texto.count("INSTALAR") == 1 and "bot recuperado" in texto


def test_vigila_sigue_caido_avisa_una_vez_y_reintenta(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False)
    r1 = _run(e)
    r2 = _run(e)
    texto = log.read_text()
    assert r1.returncode == 1 and r2.returncode == 1
    assert texto.count("INSTALAR") == 2
    assert texto.count("bot inactivo, se reinstala") == 1
    assert texto.count("sigue caído tras reinstalar") == 1
    assert (tmp / "st" / "bot-caido").exists()
    # Vuelve solo: se avisa la recuperación una vez y se limpian los marcadores.
    (tmp / "activo").touch()
    r3 = _run(e)
    r4 = _run(e)
    texto = log.read_text()
    assert r3.returncode == 0 and r4.returncode == 0
    assert texto.count("bot recuperado") == 1 and texto.count("INSTALAR") == 2
    assert not (tmp / "st" / "bot-caido").exists() and not (tmp / "st" / "bot-sigue-caido").exists()
    # Una caída nueva se vuelve a avisar.
    (tmp / "activo").unlink()
    _run(e)
    assert log.read_text().count("bot inactivo, se reinstala") == 2


def test_vigila_no_exige_bot_sin_habilitar(env):
    tmp, repo, log, _ = env
    r = _run({**_vigilado(env, activo=False), "SCTL_ENABLED": "1"})
    texto = log.read_text()
    assert r.returncode == 0 and "INSTALAR" not in texto and "AVISO" not in texto


def test_vigila_aunque_haya_commit_nuevo_esperando_ci(env):
    tmp, repo, log, _ = env
    r = _run(_vigilado(env, activo=False, instalar_repara=True, al_dia=False))
    texto = log.read_text()
    assert r.returncode == 0 and "esperando CI" in r.stdout
    assert texto.count("INSTALAR") == 1 and "bot recuperado" in texto


def test_avisos_de_vigilancia_no_llevan_rutas(env):
    tmp, repo, log, _ = env
    _run(_vigilado(env, activo=False))
    avisos = [linea for linea in log.read_text().splitlines() if linea.startswith("AVISO")]
    assert avisos and all("/" not in a for a in avisos)
```

Verificación:

```bash
bash $S/verificar.sh rc-cd-vigila-bot 1 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_cd.py -k vigila'
bash $S/verificar.sh rc-cd-vigila-bot 1 'uv run pytest -q -p no:cacheprovider tests/test_cd.py tests/test_cd_units.py'
```

Salida esperada: en rojo fallan los tests `vigila` nuevos (hoy el script no vigila); en verde pasa `tests/test_cd.py`
completo.

Criterios de aceptación: los 7 tests nuevos en verde; `test_recent_lock_still_blocks` intacto y en verde;
`shellcheck scripts/cd-desplegar.sh` limpio.

## Tarea 2: tope de reinicios en la unidad del bot

Archivos: `deploy/xeon-rc-orchestrator.service.in`, `tests/test_cd_units.py`.

Contrato: en la sección `[Unit]` de `deploy/xeon-rc-orchestrator.service.in` se agregan, con un comentario de una
línea que explique el porqué (17 mil reinicios en silencio; con el tope la unidad queda `failed`, visible, y el CD
la levanta con `reset-failed` + `install.sh`):

```ini
StartLimitIntervalSec=600
StartLimitBurst=10
```

`Restart=always` y `RestartSec=5` no cambian. No se toca la unidad del vigilante de cuenta (su
`StartLimitIntervalSec=0` es deliberado) ni la del CD.

Test primero. Agregar al final de `tests/test_cd_units.py`:

```python
def test_bot_unit_limita_reinicios():
    unidad = (ROOT / "deploy" / "xeon-rc-orchestrator.service.in").read_text()
    seccion_unit = unidad.split("[Service]")[0]
    assert "StartLimitIntervalSec=600" in seccion_unit
    assert "StartLimitBurst=10" in seccion_unit
    assert "Restart=always" in unidad and "RestartSec=5" in unidad


def test_vigilante_de_cuenta_conserva_su_limite():
    cuenta = (ROOT / "deploy" / "xeon-rc-orchestrator-cuenta.service.in").read_text()
    assert "StartLimitIntervalSec=0" in cuenta
```

Verificación:

```bash
bash $S/verificar.sh rc-cd-vigila-bot 2 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_cd_units.py::test_bot_unit_limita_reinicios'
bash $S/verificar.sh rc-cd-vigila-bot 2 'uv run pytest -q -p no:cacheprovider tests/test_cd_units.py tests/test_deploy_files.py tests/test_install.py'
bash $S/verificar.sh rc-cd-vigila-bot 2 'sed "s|@REPO@|/x|g" deploy/xeon-rc-orchestrator.service.in > /tmp/rc-vigila-unit.service && systemd-analyze --user verify /tmp/rc-vigila-unit.service 2>&1 | grep -v "is not executable" ; rm -f /tmp/rc-vigila-unit.service'
```

Salida esperada: rojo antes; verde después; `systemd-analyze` sin errores de sintaxis ni «Unknown key»
(el aviso de que `/x/.venv/bin/python` no es ejecutable se filtra y es esperado).

Criterios de aceptación: los dos tests en verde y ninguno existente roto.

## Verificación final

```bash
bash $S/verificar.sh rc-cd-vigila-bot final 'PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -p no:cacheprovider'
bash $S/verificar.sh rc-cd-vigila-bot final 'uv run ruff check .'
bash $S/verificar.sh rc-cd-vigila-bot final 'for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f" || exit 1; done; shellcheck install.sh scripts/*.sh termux/*.sh'
bash $S/verificar.sh rc-cd-vigila-bot final 'red-team-fuzzer .'
bash $S/verificar.sh rc-cd-vigila-bot final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: suite completa en verde, ruff y shellcheck limpios, escáneres con salida 0.
Un commit local por tarea (`git commit --only -- <rutas>`), mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Fijar la versión de Python y la comprobación de `install.sh`: carril `rc-venv-python` (otra rama; no tocar
  `install.sh` ni `.python-version` acá).
- Una tarjeta o alerta general de unidades en fallo: carril `monitor-vigila-servicios` (otro repo).
- Cambiar el candado del CD, el intervalo del timer o el contenido de los avisos existentes.
- Reiniciar o tocar el servicio real: lo hace el despliegue.

PLAN_LISTO
