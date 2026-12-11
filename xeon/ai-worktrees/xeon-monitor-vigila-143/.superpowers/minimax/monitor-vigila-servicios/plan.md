# Plan: el panel avisa de unidades caídas y de despliegues que no corren (`monitor-vigila-servicios`)

Objetivo: que lo que pasó entre el 26 y el 29-nov (un bot en bucle de reinicio 17.428 veces, dos unidades `failed`, un
despliegue continuo respondiendo «ocupado» 30 horas) se vea en el panel y llegue una vez a Telegram, sin darle al
contenedor del panel ningún acceso nuevo al host.

## Diagnóstico

- Ningún componente mira el estado de systemd. `app/main.py:381-467` (`_collect_fast`) vigila temperatura, ventiladores,
  SMART y el propio recolector; `scripts/cd-desplegar.sh` solo avisa de despliegues, no de «no estoy corriendo».
- El panel corre en el contenedor `web` (`docker-compose.yml:14-43`): `read_only`, usuario `65534`, `cap_drop: ALL`, sin
  socket de Docker y sin D-Bus. Desde ahí no se puede (ni se debe) hablar con `systemd --user` del host.
- El patrón que el repo ya usa para lo que el panel no puede leer solo es «alguien con el acceso deja un JSON y el
  panel lo lee»: `app/smart.py` escribe `/shared/*.json` y `app/main.py:151-166` (`_read_shared`) los lee marcando el
  dato viejo. Este plan repite ese patrón con un recolector que corre **en el host**, fuera de Docker.
- `systemctl --user show '*.service' -p Id,ActiveState,SubState,NRestarts` entrega un bloque `Clave=Valor` por unidad
  separado por una línea en blanco; `systemctl --user show '*-cd.timer' -p Id,ActiveState,LastTriggerUSec
  --timestamp=unix` entrega `LastTriggerUSec=@<epoch>` (vacío si nunca corrió). Comprobado en el Xeon el 29-nov: hay
  cinco timers `*-cd.timer` (xeon-monitor, xeon-rc-orchestrator, ai-quota-monitor, vigilancia-ia, patron-oportuno).
- `journalctl --user -u <servicio> -n N -o json` trae una línea JSON por mensaje; los de systemd («Starting…»,
  «Finished…») llevan `SYSLOG_IDENTIFIER` igual a `systemd` y los del script llevan otro.

### Vector de seguridad (por qué este diseño)

- **Superficie nueva del contenedor: un directorio de solo lectura** (`…/xeon-monitor-vigila/publico`, con un único
  archivo `servicios.json`). No se monta el socket de D-Bus, ni `/run/user`, ni el socket de Docker, ni el journal. Un
  panel comprometido no puede reiniciar, detener ni enmascarar unidades: el flujo es host → archivo → panel.
- **El archivo es dato no confiable para el panel** (lo podría escribir cualquier proceso del usuario): el panel solo
  acepta tipos y estados de una lista cerrada, nombres de unidad que calcen con `^[A-Za-z0-9@_.:-]{1,120}$`, y acota
  cantidades. El HTML se arma con `textContent` (`nodo()`), nunca con `innerHTML`.
- **Lo que sale a Telegram son solo nombres de unidad y estados** de la misma lista cerrada; nunca descripciones,
  salida de journal ni rutas. El recolector no lee `.env`, no toca la red y llama a los binarios con lista de
  argumentos (sin shell): un nombre de unidad malicioso no se ejecuta ni llega al mensaje.
- **Quién vigila al vigilante:** si el timer del host muere, el archivo envejece y el panel lo dice en la tarjeta y
  avisa una vez por Telegram (con su envío propio). Si el panel muere, el recolector del host sigue avisando con
  `avisar-telegram`. Los dos caminos son independientes.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: se reutiliza el mecanismo de archivo compartido que ya existe
  (`_read_shared`) y el vigilante `SensorWatch`; no hay tres variantes que pidan una abstracción nueva.

## Tarea 1 — Recolector del host `scripts/vigila-servicios.py`

Archivos: `scripts/vigila-servicios.py` (nuevo, modo 755), `tests/test_vigila_servicios.py` (nuevo). Ningún otro.

### Contrato

- Primera línea exacta: `#!/usr/bin/python3`. Solo biblioteca estándar. No importa nada de `app/`. Corre con el
  Python del sistema (3.14 hoy), sin entorno virtual: así una actualización del sistema no lo deja sin módulos.
- Configuración por entorno (con estos valores por defecto):
  - `VIGILA_ESTADO` = `~/.local/state/xeon-monitor-vigila`
  - `VIGILA_AVISAR` = `avisar-telegram` (se invoca como `[VIGILA_AVISAR, "<texto>"]`, tiempo máximo 60 s)
  - `VIGILA_IGNORAR` = `xfce4-notifyd.service,apport-autoreport.service` (nombres exactos separados por coma)
  - `VIGILA_CD_MAX_MIN` = `10`, `VIGILA_OCUPADO_N` = `5`, `VIGILA_REINICIOS_N` = `5`
- Comandos que ejecuta (por `PATH`, con lista de argumentos, sin shell, tiempo máximo 15 s cada uno):
  1. `systemctl --user list-units --type=service --state=failed --plain --no-legend --no-pager` (ámbito `usuario`)
  2. `systemctl list-units --type=service --state=failed --plain --no-legend --no-pager` (ámbito `sistema`)
  3. `systemctl --user show *.service -p Id,ActiveState,SubState,NRestarts --no-pager`
  4. `systemctl --user show *-cd.timer -p Id,ActiveState,LastTriggerUSec --timestamp=unix --no-pager`
  5. Por cada timer `X-cd.timer` activo y con corrida reciente:
     `journalctl --user -u X-cd.service -n <4*VIGILA_OCUPADO_N> -o json --no-pager`
- Nombre de unidad válido: `^[A-Za-z0-9@_.:-]{1,120}$`. Lo que no calce se descarta en silencio (no se publica ni se
  avisa). En `list-units` el nombre es la primera palabra de cada línea. Las unidades de `VIGILA_IGNORAR` se descartan.
- Problemas que detecta (cada uno es `{"tipo", "ambito", "unidad"}`):
  - `fallida`: aparece en 1 (`usuario`) o en 2 (`sistema`).
  - `bucle` (`usuario`): en 3, `SubState=auto-restart`, **o** `NRestarts` subió en `VIGILA_REINICIOS_N` o más respecto
    de la corrida anterior (el valor anterior se guarda en el estado interno; sin valor anterior no hay bucle).
  - `cd-detenido` (`usuario`, la unidad es el timer): `ActiveState` distinto de `active`.
  - `cd-sin-correr`: activo pero `LastTriggerUSec` vacío o más viejo que `VIGILA_CD_MAX_MIN` minutos.
  - `cd-ocupado`: activo y reciente, pero los últimos `VIGILA_OCUPADO_N` mensajes del servicio que **no** son de
    systemd (`SYSLOG_IDENTIFIER != "systemd"`) son todos exactamente `ocupado` (tras `strip()`). Con menos mensajes que
    `VIGILA_OCUPADO_N` no hay problema. Las líneas que no sean JSON de objeto se ignoran.
- Publica `VIGILA_ESTADO/publico/servicios.json` (escritura atómica: archivo temporal oculto en el mismo directorio y
  `os.replace`; el temporal no queda), modo `0644`; directorios `VIGILA_ESTADO` y `publico` en `0755`:
  `{"updated": <epoch entero>, "error": null, "problemas": [...], "cd": [{"unidad", "estado", "ultima"}...]}`
  con `estado` en `ok|detenido|sin-correr|ocupado`, `ultima` = epoch entero o `null`; `problemas` ordenado por
  (`unidad`, `tipo`, `ambito`) y `cd` por `unidad`.
- Estado interno `VIGILA_ESTADO/incidentes.json`, modo `0600`, fuera de `publico`: incidentes ya avisados y el último
  `NRestarts` por unidad. Un estado interno ilegible o corrupto se trata como vacío.
- Avisos, **una vez por incidente** (incidente = tipo + ámbito + unidad):
  - Incidentes nuevos (no avisados): un solo mensaje
    `xeon: servicios con problema: <unidad> (<etiqueta>), <unidad> (<etiqueta>)…` ordenado por unidad, con etiquetas
    `fallida`, `bucle de reinicio`, `despliegue detenido`, `despliegue sin correr`, `despliegue ocupado`.
  - Incidentes avisados que ya no están: un solo mensaje `xeon: servicios recuperados: <unidad>, <unidad>…`.
  - Si `VIGILA_AVISAR` sale distinto de 0 (o no existe, o vence), esos incidentes **no** se marcan: la corrida
    siguiente reintenta. El script igual sale 0.
- Si cualquiera de los comandos 1-5 falla (salida distinta de 0, no existe, vence): no se avisa nada, no se toca el
  estado interno (no hay «recuperados» falsos), se publica el archivo con `updated` nuevo, `error` =
  `"systemctl no respondió"` y los `problemas`/`cd` de la publicación anterior (o listas vacías), y el script sale 1.
- Salida 0 en el caso normal. No imprime nombres ni datos por stdout (el journal del timer queda limpio); los errores
  propios van por stderr en una línea, sin trazas con rutas.

### Test (escribirlo primero, tal cual, en `tests/test_vigila_servicios.py`)

```python
import json
import os
import stat
import subprocess
import sys
import time
from pathlib import Path
from types import SimpleNamespace

import pytest

RAIZ = Path(__file__).resolve().parent.parent
SCRIPT = RAIZ / "scripts" / "vigila-servicios.py"


def _stub(bindir, nombre, cuerpo):
    p = bindir / nombre
    p.write_text("#!/usr/bin/env bash\n" + cuerpo)
    p.chmod(0o755)


def _show(*unidades):
    """Salida de `systemctl show`: un bloque Clave=Valor por unidad, separados por línea en blanco."""
    return "\n\n".join("\n".join(f"{k}={v}" for k, v in u.items()) for u in unidades) + "\n"


def _diario(*mensajes):
    """Salida de `journalctl -o json`: una línea JSON por mensaje del script (no de systemd)."""
    return "".join(json.dumps({"SYSLOG_IDENTIFIER": "cd-desplegar.sh", "MESSAGE": m}) + "\n" for m in mensajes)


@pytest.fixture
def vg(tmp_path):
    bindir = tmp_path / "bin"
    bindir.mkdir()
    estado = tmp_path / "estado"
    log = tmp_path / "llamadas.log"
    T = str(tmp_path)
    ahora = int(time.time())
    cfg = {
        "FALLIDAS_USUARIO": "",
        "FALLIDAS_SISTEMA": "",
        "SERVICIOS": _show({"Id": "sano.service", "ActiveState": "active", "SubState": "running", "NRestarts": "0"}),
        "TIMERS": _show({"Id": "xeon-monitor-cd.timer", "ActiveState": "active", "LastTriggerUSec": f"@{ahora - 60}"}),
        "DIARIO": _diario("al día", "al día", "al día"),
        "RC_SYSTEMCTL": "0",
        "RC_AVISAR": "0",
    }
    # El stub distingue el ámbito por el primer argumento (--user) y la consulta por el verbo y el patrón.
    _stub(bindir, "systemctl", f'''echo "systemctl $*" >> {log}
[ "$(cat {T}/cfg-RC_SYSTEMCTL)" = 0 ] || exit "$(cat {T}/cfg-RC_SYSTEMCTL)"
case "$*" in
  "--user list-units"*) cat {T}/cfg-FALLIDAS_USUARIO ;;
  "list-units"*) cat {T}/cfg-FALLIDAS_SISTEMA ;;
  *"show"*"-cd.timer"*) cat {T}/cfg-TIMERS ;;
  *"show"*) cat {T}/cfg-SERVICIOS ;;
esac
exit 0
''')
    _stub(bindir, "journalctl", f'echo "journalctl $*" >> {log}\ncat {T}/cfg-DIARIO\n')
    _stub(bindir, "avisar", f'echo "AVISO $*" >> {log}\nexit "$(cat {T}/cfg-RC_AVISAR)"\n')

    def correr(**extra):
        for k, v in cfg.items():
            (tmp_path / f"cfg-{k}").write_text(v)
        if log.exists():
            log.unlink()
        env = {"PATH": f"{bindir}:/usr/bin:/bin", "HOME": T, "VIGILA_ESTADO": str(estado),
               "VIGILA_AVISAR": "avisar", "VIGILA_IGNORAR": "ruidosa.service", **extra}
        r = subprocess.run([sys.executable, str(SCRIPT)], env=env, capture_output=True, text=True, timeout=30)
        return r, (log.read_text() if log.exists() else "")

    def publicado():
        return json.loads((estado / "publico" / "servicios.json").read_text())

    return SimpleNamespace(cfg=cfg, correr=correr, estado=estado, publicado=publicado, ahora=ahora)


def _avisos(texto):
    return [linea for linea in texto.splitlines() if linea.startswith("AVISO ")]


def _fallida(nombre):
    return f"{nombre} loaded failed failed Una descripción cualquiera\n"


def test_todo_sano_publica_sin_problemas_y_no_avisa(vg):
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    datos = vg.publicado()
    assert datos["problemas"] == [] and datos["error"] is None
    assert abs(datos["updated"] - time.time()) < 30
    assert datos["cd"] == [{"unidad": "xeon-monitor-cd.timer", "estado": "ok", "ultima": vg.ahora - 60}]
    assert _avisos(log) == []


def test_archivo_publicado_legible_por_el_contenedor_y_estado_interno_privado(vg):
    vg.correr()
    publico = vg.estado / "publico"
    assert stat.S_IMODE(publico.stat().st_mode) == 0o755
    assert stat.S_IMODE((publico / "servicios.json").stat().st_mode) == 0o644
    assert sorted(p.name for p in publico.iterdir()) == ["servicios.json"]
    assert stat.S_IMODE((vg.estado / "incidentes.json").stat().st_mode) == 0o600


def test_unidad_fallida_de_usuario_y_de_sistema_avisa_una_sola_vez(vg):
    vg.cfg["FALLIDAS_USUARIO"] = _fallida("ci-xeon-podador.service") + _fallida("ruidosa.service")
    vg.cfg["FALLIDAS_SISTEMA"] = _fallida("apport.service")
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert vg.publicado()["problemas"] == [
        {"tipo": "fallida", "ambito": "sistema", "unidad": "apport.service"},
        {"tipo": "fallida", "ambito": "usuario", "unidad": "ci-xeon-podador.service"},
    ]
    assert _avisos(log) == ["AVISO xeon: servicios con problema: apport.service (fallida), ci-xeon-podador.service (fallida)"]
    # El mismo incidente no se vuelve a avisar.
    _, log = vg.correr()
    assert _avisos(log) == []
    assert len(vg.publicado()["problemas"]) == 2
    # Uno nuevo sí, y solo ese.
    vg.cfg["FALLIDAS_USUARIO"] += _fallida("cswap-auto.service")
    _, log = vg.correr()
    assert _avisos(log) == ["AVISO xeon: servicios con problema: cswap-auto.service (fallida)"]


def test_recuperacion_se_avisa_una_vez_y_permite_un_incidente_nuevo(vg):
    vg.cfg["FALLIDAS_USUARIO"] = _fallida("cswap-auto.service")
    vg.correr()
    vg.cfg["FALLIDAS_USUARIO"] = ""
    _, log = vg.correr()
    assert _avisos(log) == ["AVISO xeon: servicios recuperados: cswap-auto.service"]
    _, log = vg.correr()
    assert _avisos(log) == []
    vg.cfg["FALLIDAS_USUARIO"] = _fallida("cswap-auto.service")
    _, log = vg.correr()
    assert _avisos(log) == ["AVISO xeon: servicios con problema: cswap-auto.service (fallida)"]


def test_bucle_de_reinicio_por_subestado(vg):
    vg.cfg["SERVICIOS"] = _show(
        {"Id": "xeon-rc-orchestrator.service", "ActiveState": "activating", "SubState": "auto-restart", "NRestarts": "17428"},
        {"Id": "sano.service", "ActiveState": "active", "SubState": "running", "NRestarts": "9"},
    )
    _, log = vg.correr()
    assert vg.publicado()["problemas"] == [
        {"tipo": "bucle", "ambito": "usuario", "unidad": "xeon-rc-orchestrator.service"}]
    assert _avisos(log) == ["AVISO xeon: servicios con problema: xeon-rc-orchestrator.service (bucle de reinicio)"]


def test_bucle_de_reinicio_por_contador_que_sube_entre_corridas(vg):
    def servicio(n):
        return _show({"Id": "inquieto.service", "ActiveState": "active", "SubState": "running", "NRestarts": str(n)})

    vg.cfg["SERVICIOS"] = servicio(40)
    _, log = vg.correr()
    # La primera corrida no tiene con qué comparar: un contador alto y quieto no es un bucle.
    assert vg.publicado()["problemas"] == [] and _avisos(log) == []
    vg.cfg["SERVICIOS"] = servicio(42)
    vg.correr()
    assert vg.publicado()["problemas"] == []
    vg.cfg["SERVICIOS"] = servicio(47)
    _, log = vg.correr(VIGILA_REINICIOS_N="5")
    assert vg.publicado()["problemas"] == [{"tipo": "bucle", "ambito": "usuario", "unidad": "inquieto.service"}]
    assert len(_avisos(log)) == 1


def test_cd_sin_correr_y_cd_detenido(vg):
    vg.cfg["TIMERS"] = _show(
        {"Id": "xeon-monitor-cd.timer", "ActiveState": "active", "LastTriggerUSec": f"@{vg.ahora - 3600}"},
        {"Id": "vigilancia-ia-cd.timer", "ActiveState": "inactive", "LastTriggerUSec": ""},
        {"Id": "ai-quota-monitor-cd.timer", "ActiveState": "active", "LastTriggerUSec": f"@{vg.ahora - 30}"},
    )
    _, log = vg.correr(VIGILA_CD_MAX_MIN="10")
    datos = vg.publicado()
    assert datos["cd"] == [
        {"unidad": "ai-quota-monitor-cd.timer", "estado": "ok", "ultima": vg.ahora - 30},
        {"unidad": "vigilancia-ia-cd.timer", "estado": "detenido", "ultima": None},
        {"unidad": "xeon-monitor-cd.timer", "estado": "sin-correr", "ultima": vg.ahora - 3600},
    ]
    assert datos["problemas"] == [
        {"tipo": "cd-detenido", "ambito": "usuario", "unidad": "vigilancia-ia-cd.timer"},
        {"tipo": "cd-sin-correr", "ambito": "usuario", "unidad": "xeon-monitor-cd.timer"},
    ]
    assert _avisos(log) == ["AVISO xeon: servicios con problema: vigilancia-ia-cd.timer (despliegue detenido), "
                            "xeon-monitor-cd.timer (despliegue sin correr)"]


def test_cd_ocupado_repetido_es_el_candado_huerfano(vg):
    vg.cfg["DIARIO"] = (
        json.dumps({"SYSLOG_IDENTIFIER": "systemd", "MESSAGE": "Starting xeon-monitor-cd.service"}) + "\n"
        + _diario("al día", "ocupado", "ocupado", "ocupado")
        + json.dumps({"SYSLOG_IDENTIFIER": "systemd", "MESSAGE": "Finished xeon-monitor-cd.service"}) + "\n"
    )
    _, log = vg.correr(VIGILA_OCUPADO_N="3")
    datos = vg.publicado()
    assert datos["cd"][0]["estado"] == "ocupado"
    assert datos["problemas"] == [{"tipo": "cd-ocupado", "ambito": "usuario", "unidad": "xeon-monitor-cd.timer"}]
    assert _avisos(log) == ["AVISO xeon: servicios con problema: xeon-monitor-cd.timer (despliegue ocupado)"]
    assert "journalctl --user -u xeon-monitor-cd.service" in log
    # Con un «ocupado» menos no alcanza: una corrida que se cruza con otra es normal.
    vg.cfg["DIARIO"] = _diario("ocupado", "al día", "ocupado", "ocupado")
    vg.correr(VIGILA_OCUPADO_N="3")
    assert vg.publicado()["cd"][0]["estado"] == "ok"


def test_systemctl_caido_no_borra_incidentes_ni_avisa_recuperacion(vg):
    vg.cfg["FALLIDAS_USUARIO"] = _fallida("cswap-auto.service")
    vg.correr()
    vg.cfg["RC_SYSTEMCTL"] = "1"
    r, log = vg.correr()
    assert r.returncode == 1
    assert _avisos(log) == []
    assert vg.publicado()["error"] == "systemctl no respondió"
    vg.cfg["RC_SYSTEMCTL"] = "0"
    _, log = vg.correr()
    assert _avisos(log) == []
    assert vg.publicado()["error"] is None


def test_aviso_fallido_se_reintenta_en_la_corrida_siguiente(vg):
    vg.cfg["FALLIDAS_USUARIO"] = _fallida("cswap-auto.service")
    vg.cfg["RC_AVISAR"] = "1"
    r, log = vg.correr()
    assert r.returncode == 0 and len(_avisos(log)) == 1
    vg.cfg["RC_AVISAR"] = "0"
    _, log = vg.correr()
    assert _avisos(log) == ["AVISO xeon: servicios con problema: cswap-auto.service (fallida)"]
    _, log = vg.correr()
    assert _avisos(log) == []


def test_nombres_raros_no_llegan_ni_al_panel_ni_a_telegram(vg):
    vg.cfg["FALLIDAS_USUARIO"] = (
        "<script>alert(1)</script>.service loaded failed failed x\n"
        "$(reboot).service loaded failed failed x\n"
        + "a" * 200 + ".service loaded failed failed x\n"
        + _fallida("buena@1.service")
    )
    vg.cfg["SERVICIOS"] = _show({"Id": "con espacio.service", "ActiveState": "activating", "SubState": "auto-restart", "NRestarts": "x"})
    r, log = vg.correr()
    assert r.returncode == 0, r.stderr
    assert vg.publicado()["problemas"] == [{"tipo": "fallida", "ambito": "usuario", "unidad": "buena@1.service"}]
    assert _avisos(log) == ["AVISO xeon: servicios con problema: buena@1.service (fallida)"]


def test_no_usa_shell_ni_red_ni_lee_secretos():
    fuente = SCRIPT.read_text()
    for prohibido in ("shell=True", "os.system", "urllib", "socket", "requests", "TELEGRAM", "dbus", "docker"):
        assert prohibido not in fuente, prohibido
    assert os.access(SCRIPT, os.X_OK)
    assert fuente.startswith("#!/usr/bin/python3\n")
```

El arquitecto ejecutó este archivo contra un prototipo que cumple el contrato: 12 passed.

Verificación:

```
bash $S/verificar.sh monitor-vigila-servicios 1 --rojo 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_vigila_servicios.py'
bash $S/verificar.sh monitor-vigila-servicios 1 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_vigila_servicios.py'
```

Rojo esperado: los 12 fallan (el script no existe). Verde esperado: `12 passed`.

Criterios de aceptación: los 12 tests pasan sin modificar el archivo de test; el script cumple cada punto del contrato
aunque no lo cubra un test. Commit: `git commit --only -- scripts/vigila-servicios.py tests/test_vigila_servicios.py`,
mensaje `Recolector del host que publica unidades caídas, bucles de reinicio y despliegues que no corren`.

## Tarea 2 — El panel lee, limpia, muestra y avisa si el vigilante enmudece

Archivos: `app/collect.py`, `app/main.py`, `app/templates/dashboard.html`, `tests/test_servicios_panel.py` (nuevo).
Si algún test existente compara la foto completa (`SNAPSHOT`) y falla por la clave nueva, se actualiza ese test
agregando la clave; no se cambia ninguna otra aserción.

### Contrato

- `app/collect.py`: `parse_servicios(data) -> dict`. Función pura, no lanza nunca. Devuelve siempre exactamente las
  claves `updated`, `error`, `problemas`, `cd`:
  - `data` que no es `dict` → `{"updated": None, "error": "sin datos", "problemas": [], "cd": []}`.
  - `error`: `None` si no viene; si viene, `str` recortado a 80 caracteres. Si es `"sin datos"` o
    `"dato desactualizado"` (los que pone `_read_shared`), `updated` es `None` y las dos listas van vacías: un dato
    caducado no se muestra como vigente. Cualquier otro error (el del recolector) conserva las listas.
  - `updated`: `int`/`float` (no `bool`) o `None`.
  - `problemas`: solo `dict` con `tipo` en `{fallida, bucle, cd-detenido, cd-sin-correr, cd-ocupado}`, `ambito` en
    `{usuario, sistema}` y `unidad` `str` que calce con `^[A-Za-z0-9@_.:-]{1,120}$`; se copian solo esas tres claves;
    máximo 50 (los primeros).
  - `cd`: solo `dict` con `unidad` válida y `estado` en `{ok, detenido, sin-correr, ocupado}`; `ultima` es
    `int`/`float` (no `bool`) o `None`; se copian solo esas tres claves; máximo 20.
- `app/main.py`:
  - `SERVICIOS_FILE = os.getenv("SERVICIOS_FILE", "/host/servicios/servicios.json")`, `SERVICIOS_MAX_AGE_SEC = 360.0`
    (el timer corre cada 2 min: tres corridas perdidas), `SERVICIOS_TIMEOUT_SEC = float(os.getenv("SERVICIOS_TIMEOUT_SEC", "600"))`.
  - `SNAPSHOT["servicios"]` inicial: `{"updated": None, "error": "sin datos", "problemas": [], "cd": []}`.
  - `_servicios_watch = SensorWatch(SERVICIOS_TIMEOUT_SEC)` junto a los otros vigilantes.
  - En `_collect_fast`: `servicios = parse_servicios(_read_shared(SERVICIOS_FILE, SERVICIOS_MAX_AGE_SEC))`, fuera del
    bloque `try` de alertas (como `docker`), y `"servicios": servicios` en el `_set_snapshot` final.
  - Dentro del bloque `try` de alertas: `estado = _servicios_watch.update(servicios["error"] not in ("sin datos", "dato desactualizado"), now)`;
    con `"lost"` →
    `_notificar(f"🛑 SERVICIOS Xeon: el vigilante de servicios no entrega datos ({servicios['error']}). Nadie está mirando unidades caídas ni despliegues.")`;
    con `"back"` → `_notificar("✅ SERVICIOS Xeon: el vigilante de servicios volvió a entregar datos.")`.
  - El panel **no** avisa de cada unidad: eso lo hace el recolector del host.
- `app/templates/dashboard.html`:
  - Sección nueva entre «Contenedores» y «Red», con la misma estructura que las demás:
    `<section aria-labelledby="tit-servicios">`, `<h2 id="tit-servicios">Servicios</h2>`, `<div id="servicios"></div>`.
  - `function pintarServicios(caja, datos)` y, en la lista de `repintar(...)` después de `contenedores`:
    `repintar("servicios", function (caja) { pintarServicios(caja, datos); });`
  - Contenido, siempre con `nodo()`/`tabla()`/`region()` existentes (nunca `innerHTML`) y con el estado escrito en
    texto (el color no es el único portador):
    - Si `servicios.error` es `"sin datos"` o `"dato desactualizado"`: un párrafo `nivel-crit` con
      `"Vigilante de servicios sin datos (" + error + ")."` y nada más.
    - Si hay otro error: ese mismo párrafo y debajo lo último conocido.
    - Sin problemas: párrafo `"Sin unidades en fallo ni despliegues detenidos."`.
    - Con problemas: tabla «Unidad / Problema / Ámbito» dentro de
      `region("servicios-problemas", "Tabla de unidades con problema", "scroll")`; el problema se escribe con las
      etiquetas `"fallida"`, `"bucle de reinicio"`, `"despliegue detenido"`, `"despliegue sin correr"`,
      `"despliegue ocupado"` y clase `nivel-crit`.
    - Si `cd` no está vacío: tabla «Despliegue / Estado / Última corrida» dentro de
      `region("servicios-cd", "Tabla de despliegues continuos", "scroll")`; estado `ok` con `nivel-ok` y texto «al día»,
      los demás con `nivel-crit` y su etiqueta; la hora con la función `reloj()` existente.
  - Respetar lo que ya vigila `tests/test_panel.py` (contraste, tipografía mínima, sin `text-overflow: ellipsis`).

### Test (escribirlo primero, tal cual, en `tests/test_servicios_panel.py`)

```python
import os
import time
from pathlib import Path

os.environ["XM_DISABLE_COLLECTOR"] = "1"
os.environ.setdefault("TAILSCALE_BIND_IP", "100.88.136.51")

import pytest  # noqa: E402

from app import main  # noqa: E402
from app.alerts import SensorWatch  # noqa: E402
from app.collect import parse_servicios  # noqa: E402

RAIZ = Path(__file__).resolve().parent.parent
HTML = (RAIZ / "app" / "templates" / "dashboard.html").read_text(encoding="utf-8")

BUENO = {
    "updated": 1795970000,
    "error": None,
    "problemas": [
        {"tipo": "fallida", "ambito": "usuario", "unidad": "cswap-auto.service"},
        {"tipo": "cd-ocupado", "ambito": "usuario", "unidad": "xeon-monitor-cd.timer"},
    ],
    "cd": [{"unidad": "xeon-monitor-cd.timer", "estado": "ocupado", "ultima": 1795969900}],
}


def test_parse_servicios_deja_pasar_lo_valido():
    assert parse_servicios(BUENO) == BUENO


def test_parse_servicios_descarta_lo_que_no_es_del_contrato():
    sucio = {
        "updated": "ayer",
        "error": None,
        "problemas": [
            None, "texto", {"tipo": "fallida"},
            {"tipo": "inventado", "ambito": "usuario", "unidad": "a.service"},
            {"tipo": "fallida", "ambito": "root", "unidad": "a.service"},
            {"tipo": "fallida", "ambito": "usuario", "unidad": "<img src=x onerror=alert(1)>"},
            {"tipo": "fallida", "ambito": "usuario", "unidad": "a" * 121},
            {"tipo": "fallida", "ambito": "usuario", "unidad": 7},
            {"tipo": "bucle", "ambito": "sistema", "unidad": "ok@1.service", "extra": "se descarta"},
        ],
        "cd": [
            {"unidad": "x-cd.timer", "estado": "raro", "ultima": 1},
            {"unidad": "x-cd.timer", "estado": "ok", "ultima": True},
            {"unidad": "y-cd.timer", "estado": "sin-correr", "ultima": "ayer"},
            {"unidad": "z cd.timer", "estado": "ok", "ultima": 1},
        ],
    }
    assert parse_servicios(sucio) == {
        "updated": None,
        "error": None,
        "problemas": [{"tipo": "bucle", "ambito": "sistema", "unidad": "ok@1.service"}],
        "cd": [{"unidad": "x-cd.timer", "estado": "ok", "ultima": None},
               {"unidad": "y-cd.timer", "estado": "sin-correr", "ultima": None}],
    }
    for basura in (None, [], "x", 3):
        assert parse_servicios(basura) == {"updated": None, "error": "sin datos", "problemas": [], "cd": []}


def test_parse_servicios_acota_cantidades_y_el_texto_del_error():
    muchos = {"updated": 1, "error": "e" * 500,
              "problemas": [{"tipo": "fallida", "ambito": "usuario", "unidad": f"u{i}.service"} for i in range(80)],
              "cd": [{"unidad": f"c{i}-cd.timer", "estado": "ok", "ultima": i} for i in range(80)]}
    limpio = parse_servicios(muchos)
    assert len(limpio["problemas"]) == 50 and len(limpio["cd"]) == 20
    assert limpio["error"] == "e" * 80


@pytest.mark.parametrize("error", ["sin datos", "dato desactualizado"])
def test_parse_servicios_sin_dato_vigente_no_muestra_listas_viejas(error):
    assert parse_servicios({**BUENO, "error": error}) == {"updated": None, "error": error, "problemas": [], "cd": []}


def test_parse_servicios_error_del_vigilante_conserva_lo_ultimo_conocido():
    limpio = parse_servicios({**BUENO, "error": "systemctl no respondió"})
    assert limpio["error"] == "systemctl no respondió" and limpio["problemas"] == BUENO["problemas"]


@pytest.fixture
def capturar(monkeypatch):
    enviados = []
    monkeypatch.setattr(main, "_notificar", enviados.append)
    return enviados


def _compartido(servicios):
    def leer(path, max_age):
        if path == main.SERVICIOS_FILE:
            assert max_age == main.SERVICIOS_MAX_AGE_SEC
            return servicios
        return {"error": "sin datos"}
    return leer


def test_foto_inicial_y_recolector_publican_servicios(monkeypatch, capturar):
    assert main.SNAPSHOT["servicios"] == {"updated": None, "error": "sin datos", "problemas": [], "cd": []}
    assert main.SERVICIOS_FILE == "/host/servicios/servicios.json"
    assert main.SERVICIOS_MAX_AGE_SEC == 360.0
    monkeypatch.setattr(main, "_read_shared", _compartido(dict(BUENO)))
    main._collect_fast()
    assert main._snapshot_copy()["servicios"] == BUENO
    # El panel no avisa de cada unidad: eso lo hace el vigilante del host, una vez por incidente.
    assert not any("cswap-auto" in m for m in capturar)


def test_vigilante_mudo_se_avisa_una_vez_y_tambien_cuando_vuelve(monkeypatch, capturar):
    monkeypatch.setattr(main, "_servicios_watch", SensorWatch(timeout=0))
    monkeypatch.setattr(main, "_read_shared", _compartido({"error": "dato desactualizado"}))
    main._collect_fast()
    main._collect_fast()
    mudos = [m for m in capturar if m.startswith("🛑 SERVICIOS Xeon")]
    assert mudos == ["🛑 SERVICIOS Xeon: el vigilante de servicios no entrega datos (dato desactualizado). "
                     "Nadie está mirando unidades caídas ni despliegues."]
    assert main._snapshot_copy()["servicios"]["error"] == "dato desactualizado"
    monkeypatch.setattr(main, "_read_shared", _compartido({**BUENO, "updated": time.time()}))
    main._collect_fast()
    assert [m for m in capturar if m.startswith("✅ SERVICIOS Xeon")] == ["✅ SERVICIOS Xeon: el vigilante de servicios volvió a entregar datos."]


def test_error_del_vigilante_no_cuenta_como_mudo(monkeypatch, capturar):
    monkeypatch.setattr(main, "_servicios_watch", SensorWatch(timeout=0))
    monkeypatch.setattr(main, "_read_shared", _compartido({**BUENO, "error": "systemctl no respondió"}))
    main._collect_fast()
    assert not any("SERVICIOS Xeon" in m for m in capturar)


def test_tarjeta_de_servicios_en_el_panel():
    for aguja in [
        '<section aria-labelledby="tit-servicios">', '<h2 id="tit-servicios">Servicios</h2>', '<div id="servicios"></div>',
        "function pintarServicios(", 'repintar("servicios", function (caja) { pintarServicios(caja, datos); });',
        '"Sin unidades en fallo ni despliegues detenidos."', '"Vigilante de servicios sin datos ("',
        '"fallida"', '"bucle de reinicio"', '"despliegue detenido"', '"despliegue sin correr"', '"despliegue ocupado"',
        '"Tabla de unidades con problema"', '"Tabla de despliegues continuos"',
    ]:
        assert aguja in HTML, aguja
    assert HTML.index('id="tit-contenedores"') < HTML.index('id="tit-servicios"') < HTML.index('id="tit-red"')
    assert ".innerHTML" not in HTML
```

Verificación:

```
bash $S/verificar.sh monitor-vigila-servicios 2 --rojo 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_servicios_panel.py'
bash $S/verificar.sh monitor-vigila-servicios 2 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_servicios_panel.py tests/test_panel.py tests/test_robustez.py tests/test_main.py'
```

Rojo esperado: error de importación (`parse_servicios` no existe). Verde esperado: 0 fallos.

Criterios de aceptación: los tests del archivo pasan sin modificarlo; la suite existente sigue en verde.
Commit: `git commit --only -- app/collect.py app/main.py app/templates/dashboard.html tests/test_servicios_panel.py`
(más el test existente que hubiera que ajustar), mensaje
`El panel muestra las unidades con problema y avisa si el vigilante de servicios enmudece`.

## Tarea 3 — Montaje de solo lectura, unidades systemd y README

Archivos: `docker-compose.yml`, `deploy/systemd/xeon-monitor-vigila.service` (nuevo),
`deploy/systemd/xeon-monitor-vigila.timer` (nuevo), `README.md`, `tests/test_servicios_despliegue.py` (nuevo).

### Contrato

- `docker-compose.yml`, solo el servicio `web`:
  - en `environment`: `SERVICIOS_FILE: /host/servicios/servicios.json`
  - en `volumes`: `- ${VIGILA_DIR:-/home/cesar/.local/state/xeon-monitor-vigila/publico}:/host/servicios:ro`
  - nada más cambia (ni `smart`, ni privilegios, ni healthchecks).
- `deploy/systemd/xeon-monitor-vigila.service`:

```ini
[Unit]
Description=xeon-monitor: publica unidades caídas, bucles de reinicio y despliegues que no corren

[Service]
Type=oneshot
Environment=PATH=/home/cesar/.local/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/bin/python3 /home/cesar/xeon-monitor/scripts/vigila-servicios.py
TimeoutStartSec=90
Nice=10
```

- `deploy/systemd/xeon-monitor-vigila.timer`:

```ini
[Unit]
Description=xeon-monitor: revisa cada 2 minutos las unidades y los despliegues

[Timer]
OnBootSec=2min
OnUnitActiveSec=2min

[Install]
WantedBy=timers.target
```

- `README.md`: sección nueva `## Vigilante de servicios` (entre 4 y 14 líneas) que diga: qué hace
  `scripts/vigila-servicios.py` y que corre en el host con `xeon-monitor-vigila.timer`; que el contenedor solo recibe
  un directorio de solo lectura; que avisa una vez por incidente con `avisar-telegram` (solo nombres y estados); y la
  instalación en este orden: `mkdir -p ~/.local/state/xeon-monitor-vigila/publico` **antes** de levantar el compose
  (si no, Docker crea el directorio como root y el recolector no puede escribir), luego copiar las unidades y
  `systemctl --user enable --now xeon-monitor-vigila.timer`. No tocar la sección «CI y despliegue» (la vigila
  `tests/test_cicd.py`).

### Test (escribirlo primero, tal cual, en `tests/test_servicios_despliegue.py`)

```python
from pathlib import Path

import yaml

RAIZ = Path(__file__).resolve().parent.parent


def test_compose_solo_agrega_un_directorio_de_solo_lectura():
    compose = yaml.safe_load((RAIZ / "docker-compose.yml").read_text())
    web = compose["services"]["web"]
    montaje = "${VIGILA_DIR:-/home/cesar/.local/state/xeon-monitor-vigila/publico}:/host/servicios:ro"
    assert montaje in web["volumes"]
    assert web["environment"]["SERVICIOS_FILE"] == "/host/servicios/servicios.json"
    for volumen in web["volumes"]:
        assert "docker.sock" not in volumen and "dbus" not in volumen and "/run/user" not in volumen and "systemd" not in volumen
        assert volumen.endswith(":ro")
    assert web["read_only"] is True and web["cap_drop"] == ["ALL"] and web["user"] == "65534:65534"
    assert montaje not in compose["services"]["smart"]["volumes"]


def test_unidades_del_vigilante():
    s = (RAIZ / "deploy" / "systemd" / "xeon-monitor-vigila.service").read_text()
    t = (RAIZ / "deploy" / "systemd" / "xeon-monitor-vigila.timer").read_text()
    assert "Type=oneshot" in s
    assert "ExecStart=/usr/bin/python3 /home/cesar/xeon-monitor/scripts/vigila-servicios.py" in s
    assert "Environment=PATH=/home/cesar/.local/bin:/usr/local/bin:/usr/bin:/bin" in s
    assert "TimeoutStartSec=90" in s
    assert "OnBootSec=2min" in t and "OnUnitActiveSec=2min" in t and "WantedBy=timers.target" in t


def test_readme_explica_el_vigilante():
    readme = (RAIZ / "README.md").read_text()
    seccion = readme.split("## Vigilante de servicios\n", 1)[1].split("\n## ", 1)[0]
    for aguja in ["scripts/vigila-servicios.py", "xeon-monitor-vigila.timer", "solo lectura", "avisar-telegram",
                  "mkdir -p ~/.local/state/xeon-monitor-vigila/publico"]:
        assert aguja in seccion, aguja
    assert 4 <= len(seccion.strip().splitlines()) <= 14
```

Verificación:

```
bash $S/verificar.sh monitor-vigila-servicios 3 --rojo 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_servicios_despliegue.py'
bash $S/verificar.sh monitor-vigila-servicios 3 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_servicios_despliegue.py tests/test_cicd.py'
```

Rojo esperado: los 3 fallan. Verde esperado: 0 fallos.

Commit: `git commit --only -- docker-compose.yml deploy/systemd/xeon-monitor-vigila.service deploy/systemd/xeon-monitor-vigila.timer README.md tests/test_servicios_despliegue.py`,
mensaje `Monta el estado de servicios en solo lectura y agrega el timer del vigilante`.

## Verificación final

Cada comando por separado con `bash $S/verificar.sh monitor-vigila-servicios final '<comando>'`:

1. `PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider`
   → 0 fallos.
2. `/usr/bin/python3 -m py_compile scripts/vigila-servicios.py` → salida 0 (el script corre con el Python del sistema).
3. `docker compose -f docker-compose.yml config -q` **no** se corre (lee `.env`); en su lugar
   `/home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -c "import yaml,sys; yaml.safe_load(open('docker-compose.yml'))"` → salida 0.
4. `red-team-fuzzer .` → salida 0.
5. `universal-pattern-detector --with-semgrep .` → salida 0.

El venv `/home/cesar/ai-worktrees/_venvs/xeon-monitor` ya existe con las dependencias: no crear otro dentro del repo
ni instalar nada. No construir la imagen Docker ni levantar contenedores: eso lo hace el CI y el despliegue continuo.
Commits sin atribución a ninguna IA ni `Co-Authored-By`. No leer `.env`.

## Fuera de alcance

- Instalar o habilitar las unidades en el host, crear el directorio de estado, enviar la alerta de prueba, push, PR y
  merge: lo hace el arquitecto después de la revisión.
- Reparar las unidades que hoy están en fallo (`cswap-auto`, `ci-xeon-podador`): son de otro carril.
- Tocar `scripts/cd-desplegar.sh`, el workflow de CI, el servicio `smart`, los healthchecks o `app/alerts.py`.
- Reiniciar o modificar unidades desde el panel: el diseño es de solo lectura a propósito.

PLAN_LISTO
