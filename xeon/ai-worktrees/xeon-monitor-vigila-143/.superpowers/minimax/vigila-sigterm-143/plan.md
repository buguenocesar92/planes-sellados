# Plan vigila-sigterm-143: no publicar como «fallida» una unidad detenida por SIGTERM (143)

## Diagnóstico
- `scripts/vigila-servicios.py:213-224` (`_detectar`): toda unidad que `systemctl list-units --state=failed` devuelve se anota como `fallida`, sin mirar la causa. El wrapper de qemu de `ci-xeon-vm@N.service` sale con 143 (128+15) cuando el despachador apaga una VM ociosa; systemd lo marca `failed` con `Result=exit-code`, `ExecMainStatus=143`. Resultado: alarmas falsas por Telegram.
- `scripts/vigila-servicios.py:81`: la lista por defecto de `VIGILA_IGNORAR` es `xfce4-notifyd.service,apport-autoreport.service`; falta `xdg-desktop-portal.service` (ruido conocido).
- `scripts/vigila-servicios.py:108-118` (`_correr`): devuelve `(False, "")` si el comando falla; `_detectar` devuelve `None, None, None` y `main` llama `_sin_estado` (no publica ni avisa). Hay que respetar esto también para el nuevo `systemctl show`.
- `scripts/vigila-servicios.py:121-142` (`_bloques`): parsea la salida `Clave=Valor` de `systemctl show`; se reutiliza.
- `tests/test_vigila_servicios.py:37-85`: fixture `vg` con un stub bash de `systemctl` que enruta por patrón del `case "$*"`; `*"show"*"-cd.timer"*` y `*"show"*` (SERVICIOS) son los casos de show actuales. La consulta nueva contiene `ExecMainStatus`, así que el stub necesita un caso propio ANTES de `*"show"*)`.
- Verificado por el arquitecto con una unidad transitoria: una unidad con `RuntimeMaxSec` vencido da `Result=timeout` (y el monitor debe seguir publicándola).

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es un filtro condicional de unas pocas líneas dentro de una función existente; un patrón añadiría indirección sin beneficio.

## Tarea 1
Archivos: `scripts/vigila-servicios.py` y `tests/test_vigila_servicios.py` (solo estos).

### 1a. Cambios al fixture de `tests/test_vigila_servicios.py`
- En el dict `cfg` de la fixture `vg` agregar `"RESULTADO": "Result=exit-code\nExecMainStatus=1\n",`.
- En el stub de `systemctl`, insertar ANTES de la línea `  *"show"*) cat {T}/cfg-SERVICIOS ;;` esta línea:
  `  *"show"*"ExecMainStatus"*) cat {T}/cfg-RESULTADO ;;`
  (es un f-string con `{T}`; mantener el estilo de las demás líneas).

### 1b. Tests nuevos (agregar al final de `tests/test_vigila_servicios.py`, completos)

```python
def _publicadas(vg):
    return [(p["tipo"], p["unidad"]) for p in vg.publicado()["problemas"]]


def test_unidad_detenida_por_sigterm_143_no_se_publica_ni_avisa(vg):
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("ci-xeon-vm@3.service")
    vg.cfg["RESULTADO"] = "Result=exit-code\nExecMainStatus=143\n"
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert _publicadas(vg) == []
    assert _avisos(log) == []
    # Se consultó la unidad en su ámbito (sistema: sin --user), solo con Result y ExecMainStatus.
    assert "systemctl show -p Result,ExecMainStatus" in log
    assert "ci-xeon-vm@3.service" in log


def test_unidad_fallida_de_usuario_con_143_tambien_se_ignora_y_se_consulta_con_user(vg):
    vg.cfg["FALLIDAS_USUARIO"] = _fallida("tarea.service")
    vg.cfg["RESULTADO"] = "Result=exit-code\nExecMainStatus=143\n"
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert _publicadas(vg) == []
    assert "systemctl --user show -p Result,ExecMainStatus tarea.service" in log


def test_exit_code_distinto_de_143_si_se_publica(vg):
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("ci-xeon-vm@4.service")
    vg.cfg["RESULTADO"] = "Result=exit-code\nExecMainStatus=1\n"
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert _publicadas(vg) == [("fallida", "ci-xeon-vm@4.service")]
    assert len(_avisos(log)) == 1 and "ci-xeon-vm@4.service (fallida)" in _avisos(log)[0]


def test_timeout_aunque_el_estado_sea_143_si_se_publica(vg):
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("ci-xeon-vm@5.service")
    vg.cfg["RESULTADO"] = "Result=timeout\nExecMainStatus=143\n"
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert _publicadas(vg) == [("fallida", "ci-xeon-vm@5.service")]


def test_oom_kill_si_se_publica(vg):
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("ci-xeon-vm@6.service")
    vg.cfg["RESULTADO"] = "Result=oom-kill\nExecMainStatus=0\n"
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert _publicadas(vg) == [("fallida", "ci-xeon-vm@6.service")]


def test_salida_ilegible_del_show_se_trata_como_fallida(vg):
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("ci-xeon-vm@7.service")
    vg.cfg["RESULTADO"] = "basura sin pares\n"
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert _publicadas(vg) == [("fallida", "ci-xeon-vm@7.service")]


def test_si_falla_el_show_de_una_fallida_no_se_publica_ni_avisa(vg, tmp_path):
    # systemctl responde bien a list-units pero falla al consultar la unidad: la corrida no publica nada.
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("ci-xeon-vm@8.service")
    _stub(tmp_path / "bin", "systemctl", f'''case "$*" in
  "list-units"*) cat {tmp_path}/cfg-FALLIDAS_SISTEMA ;;
  "--user list-units"*) : ;;
  *"ExecMainStatus"*) exit 1 ;;
  *"show"*"-cd.timer"*) cat {tmp_path}/cfg-TIMERS ;;
  *"show"*) cat {tmp_path}/cfg-SERVICIOS ;;
esac
exit 0
''')
    r, log = vg.correr()
    assert r.returncode == 1
    assert _avisos(log) == []
    assert vg.publicado()["error"] is not None


def test_xdg_desktop_portal_se_ignora_por_defecto(monkeypatch):
    import importlib.util

    monkeypatch.delenv("VIGILA_IGNORAR", raising=False)
    spec = importlib.util.spec_from_file_location("vigila_servicios_mod", SCRIPT)
    mod = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    ignorar = mod._config()["ignorar"]
    assert {"xdg-desktop-portal.service", "xfce4-notifyd.service", "apport-autoreport.service"} <= ignorar
```

### 1c. Implementación en `scripts/vigila-servicios.py`
- Línea ~81: añadir `xdg-desktop-portal.service` al valor por defecto de `VIGILA_IGNORAR`.
- Agregar una constante junto a las demás `CMD_*`: `PROPS_RESULTADO = "Result,ExecMainStatus"` y la señal SIGTERM como `SALIDA_SIGTERM = "143"`.
- Agregar una función `_detenida_por_sigterm(unidad: str, ambito: str)` que corra `systemctl [--user] show -p Result,ExecMainStatus <unidad> --no-pager` con `_correr` (con `--user` solo si el ámbito es `AMBITO_USUARIO`; el orden de argumentos debe ser exactamente `systemctl`, `[--user]`, `show`, `-p`, `Result,ExecMainStatus`, `<unidad>`, `--no-pager`), parsee con `_bloques` y devuelva `None` si el comando falló, `True` si el primer bloque trae `Result=exit-code` y `ExecMainStatus=143`, `False` en cualquier otro caso (incluida salida sin pares).
- En `_detectar`, en el bucle de unidades fallidas: para cada `unidad` que no esté en `ignorar`, llamar a `_detenida_por_sigterm`; si devuelve `None` → `return None, None, None` (la corrida no publica); si `True` → `continue` (no anotar); si `False` → `anotar("fallida", ...)`. No consultar las unidades ya ignoradas.
- No usar shell, no añadir red ni lecturas de secretos (existe `test_no_usa_shell_ni_red_ni_lee_secretos`). Solo se envían a systemctl nombres que ya pasaron `NOMBRE_UNIDAD`.

### Verificación
- Rojo (después de escribir 1a/1b, antes de 1c): `bash $S/verificar.sh vigila-sigterm-143 1 --rojo 'PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m pytest -q -p no:cacheprovider tests/test_vigila_servicios.py'`
- Verde: `bash $S/verificar.sh vigila-sigterm-143 1 'PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m pytest -q -p no:cacheprovider'` (suite completa; el CI hace exactamente eso). Si `.venv` no existe en el worktree: `python3 -m venv .venv && .venv/bin/pip install -q -r requirements.txt -r requirements-dev.txt` primero (no commitear `.venv`).
- Criterios: suite completa verde, los tests de `test_vigila_servicios.py` previos intactos, diff solo en las 2 rutas, commit «Vigilante: una unidad detenida por SIGTERM (143) no es fallida».

## Fuera de alcance
- Editar `~/xeon-monitor` in situ, tocar el servicio desplegado, `cd-desplegar.sh`, el panel o la imagen Docker.
- Cambiar el formato de `servicios.json`, las etiquetas o añadir tipos de problema.
- Ejecutar `systemctl` real en los tests.

PLAN_LISTO
