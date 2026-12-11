# Plan po-cd: despliegue continuo de patron-oportuno en el host (timer systemd --user)

Objetivo: cuando `main` de `buguenocesar92/patron-oportuno` avanza y su CI del Xeon (`ci.yml`, evento push) está en
`success`, el host instala ese SHA en un venv nuevo, le corre un humo y solo entonces adelanta el checkout del
marketplace (`merge --ff-only`) y cambia de forma atómica el enlace `venv` que usa el plugin. Dos archivos nuevos:
`scripts/cd_deploy.sh` y `scripts/install_cd.sh`, con sus tests en pytest.

## Diagnóstico

Patrón de referencia (solo lectura, no se modifica):

- `/home/cesar/ai-quota-monitor/scripts/cd_deploy.sh:4-7`: las VMs del CI no ven el host; el CD lo corre un timer del host.
- `…/cd_deploy.sh:38`: `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent` para que `gh` no espere el llavero sin sesión gráfica. Se copia.
- `…/cd_deploy.sh:51-52, 403, 411`: token de `gh auth token --user` solo en memoria, pasado como `GH_TOKEN=` a cada `gh api`. Se copia.
- `…/cd_deploy.sh:298-312, 315-320`: `avisar_una_vez` (un aviso por hora por código de salida) y `salir_con_error`. Se copia, con marcas en archivos de texto en vez de JSON.
- `…/cd_deploy.sh:411-412`: consulta `actions/workflows/<wf>/runs?head_sha=…&branch=…&event=push&per_page=10`; `:201-228` manda la corrida de push más reciente (un reintento rojo posterior gana a un verde anterior). Se copia, filtrando además `head_sha`.
- `…/cd_deploy.sh:430-458`: candado `flock -n 9` sobre un archivo abierto en modo append; ocupado → `exit 0`. Se copia, con el candado dentro del directorio de estado (del usuario, `0700`) en vez de `/tmp`.
- `…/cd_deploy.sh:484-493`: rama correcta y `status --porcelain --untracked-files=no` vacío (lo no versionado no bloquea); `:496` fetch con refspec explícito; `:506` `merge-base --is-ancestor HEAD origin/<rama>` (commits propios en el host → detenerse); `:545` un SHA fallido no se reintenta. Se copian.
- `…/cd_deploy.sh:577, 587, 612`: ahí se mergea primero y, si falla, `git reset --keep`. **Aquí no**: la tarea prohíbe reset; por eso se instala desde `git archive <sha>` y el `merge --ff-only` va después del humo, así un fallo deja el checkout intacto sin tener que revertirlo.
- `/home/cesar/ai-quota-monitor/scripts/install_cd.sh:14-19`: instala las unidades, `daemon-reload`, `enable --now` (idempotente); `:21-31` linger; `:35-37` avisa si falta el script. Aquí las unidades se **generan** (las rutas del checkout y de datos se escriben resueltas) y falta el script = `exit 1` sin instalar nada (un timer que falla cada 5 minutos no sirve).
- Unidades vivas (`systemctl --user cat`): `ai-quota-monitor-cd.service` = `Type=oneshot`, `ExecStart=%h/…/cd_deploy.sh`, `Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin`, `TimeoutStartSec=30min`; `ai-quota-monitor-cd.timer` = `OnBootSec=3min`, `OnUnitActiveSec=5min`, `Persistent=true`, `WantedBy=timers.target`; `xeon-monitor-cd.service` agrega `Nice=10`. Se replica.

Lo que se despliega en patron-oportuno:

- `plugin/hooks/hooks.json:9` ejecuta `"${CLAUDE_PLUGIN_DATA}/venv/bin/patron-oportuno" hook --agente claude`; `plugin/.mcp.json:4` ejecuta `${CLAUDE_PLUGIN_DATA}/venv/bin/patron-oportuno-mcp`. Un enlace `venv -> venv.<sha12>` es transparente para ambos.
- `CLAUDE_PLUGIN_DATA` real = `~/.claude/plugins/data/patron-oportuno-hefesto-local`; hoy `venv` ahí es un **directorio real** (uv 0.13.5, CPython 3.11 de uv, `pyvenv.cfg`). Los console scripts llevan shebang absoluto (`#!…/venv/bin/python`): un venv construido directamente en `venv.<sha12>` queda con shebang a `venv.<sha12>/bin/python` y no depende del enlace. Se usan 12 caracteres del SHA para no acercarse al límite de 127 bytes del shebang.
- `~/.claude/plugins/installed_plugins.json:284`: Claude Code usa una copia en caché del plugin (`~/.claude/plugins/cache/hefesto-local/patron-oportuno/0.1.0`). Mover el checkout del marketplace no cambia `hooks.json` ni `.mcp.json` en caso de que cambien: eso exige `claude plugin update` y queda fuera de alcance. El CD despliega el venv; el fast-forward mantiene el marketplace alineado.
- `mv` del host es GNU coreutils 9.4: no tiene `--exchange` (llega en 9.5). La migración del directorio real es `mv -T venv venv.previo` + `mv -T venv.enlace venv`: entre ambas renames hay una ventana de microsegundos sin `venv`; un hook que caiga justo ahí falla de forma no bloqueante (hooks.json:11 `timeout: 5`, el hook nunca bloquea). Aceptado; solo ocurre una vez.
- `src/patron_oportuno/hook.py:311`: fuera del modo `avisar` el hook devuelve `""`; `hook.py:61` lee `PATRON_OPORTUNO_MODO` (en `~/.claude/settings.json` vale `sombra`). El humo debe correr con `--modo avisar` explícito y **sin** `PATRON_OPORTUNO_MODO` en el entorno, o no habría JSON que validar.
- `src/patron_oportuno/estado.py:107-118` (`dir_datos`): con `CLAUDE_PLUGIN_DATA` escribe estado y diagnóstico ahí. El humo usa un `CLAUDE_PLUGIN_DATA` temporal para no ensuciar los datos reales.
- `src/patron_oportuno/mcp_servidor.py:16-17` importa `mcp` arriba y `:93-100` usa argparse: `patron-oportuno-mcp --help` sale 0 sin levantar el servidor y prueba que el extra `[mcp]` quedó instalado.
- Humo validado por el arquitecto contra el venv desplegado (en un directorio temporal): repo git con un commit, `src/Nuevo.php` con `function crear($a, $b, $c, $d, $e)` (el caso `tests/test_hook.py:70-76`), evento `Write` con `tool_response.type=create` → salida `{"hookSpecificOutput": {"hookEventName": "PostToolUse", "additionalContext": "patron-oportuno (aviso automático…)\n- L2 Objeto parámetro: -::crear exige 5 argumentos…"}}`, rc 0; `--help` de ambos binarios rc 0.
- `.github/workflows/ci.yml:2-4` corre en push a cualquier rama; `:7-9` `cancel-in-progress`: una corrida cancelada termina en `cancelled`, que no es `success` (no despliega; correcto).
- Estado actual en GitHub (consultado): `main` = `020b4eb`, y **no tiene ninguna corrida de CI** (`actions/runs?head_sha=020b4eb…` → `total_count 0`). La primera vuelta real del timer registrará "CI de 020b4eb no está en verde (sin_corrida)" y esperará el próximo push a `main`. Es lo esperado; no se adopta un SHA sin CI verde.
- Checkout de producción `/home/cesar/Dev/personal/patron-oportuno`: en `main`, al día con `origin/main`.
- Tests del repo: pytest (no hay bats). `tests/ayudas.py:7-13` (`ENV_GIT_TEST`), `:51` `git_t`, `:56` `commit` se reutilizan. Los tests de este plan fueron corridos por el arquitecto contra una implementación de referencia en su directorio temporal (31 en verde) y se comprobó que fallan al quitar `core.hooksPath`, la compuerta del CI o el aislamiento del humo.

Riesgo anotado: la poda deja 2 versiones (activa y anterior). Un servidor MCP de una sesión de Claude muy larga que
arrancó hace dos despliegues seguiría corriendo desde un directorio ya borrado; los módulos ya importados siguen en
memoria, pero un import tardío fallaría. Se acepta (lo pidió César: "dejando 2").

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son dos scripts de shell lineales (compuerta → instalación →
humo → conmutación) sin jerarquías ni variantes intercambiables. Lo único con forma de patrón es la conmutación del
enlace (un "blue/green" de despliegue, no un patrón GoF) y se resuelve con `ln -sfn` + `mv -T`. Seguir el script de
ai-quota-monitor tal cual es más claro que cualquier abstracción.

## Tarea 1: `scripts/cd_deploy.sh`

Archivos: `scripts/cd_deploy.sh` (nuevo, `chmod +x`, `#!/usr/bin/env bash`, `set -euo pipefail`, `umask 077`),
`tests/test_cd_deploy.py` (nuevo, contenido exacto abajo). No tocar nada más.

### Contrato

Entorno (con valores por defecto; los tests los inyectan):

| Variable | Por defecto |
|---|---|
| `PO_CD_REPO` | `$HOME/Dev/personal/patron-oportuno` (checkout del marketplace) |
| `PO_CD_DATOS` | `$HOME/.claude/plugins/data/patron-oportuno-hefesto-local` |
| `PO_CD_ESTADO` | `${XDG_STATE_HOME:-$HOME/.local/state}/patron-oportuno-cd` |
| `PO_CD_PYTHON` | `3.11` (versión para `uv venv --python`) |

Constantes: repo GitHub `buguenocesar92/patron-oportuno`, cuenta `buguenocesar92`, rama `main`, workflow `ci.yml`.
Exportar `DBUS_SESSION_BUS_ADDRESS="${DBUS_SESSION_BUS_ADDRESS:-unix:path=/nonexistent}"` y `GIT_TERMINAL_PROMPT=0`.
Todo git sobre el checkout pasa por una función `g() { git -c core.hooksPath=/dev/null -c core.fsmonitor=false -C "$REPO" "$@"; }`.

Archivos de estado en `$PO_CD_ESTADO` (texto plano, una línea, escritos con `tmp` + `mv -f`):
`desplegado` (SHA de 40), `fallido` (SHA de 40), `anterior` (nombre del venv anterior, p. ej. `venv.previo` o
`venv.<sha12>`, o vacío), `aviso.<código>` (epoch del último aviso), `cd.lock` (candado).

Orden exacto (cada paso que no se cumple termina ahí):

1. `mkdir -p "$ESTADO"`, `chmod 700`; `exec 9>>"$ESTADO/cd.lock"`; `flock -n 9` o log "otro despliegue está en curso" y `exit 0` **antes** de llamar a gh o git.
2. `mktemp -d "${TMPDIR:-/tmp}/po-cd.XXXXXX"` con `trap 'rm -rf "$TMP"' EXIT`. Exigir en PATH `gh git uv python3 tar timeout` (si falta: salida 1 con aviso).
3. `TOKEN_GH="$(gh auth token --user buguenocesar92 2>/dev/null || true)"`; vacío → salida 1 con aviso. El token nunca se imprime ni va a un archivo ni a un aviso.
4. `GH_TOKEN="$TOKEN_GH" gh api repos/buguenocesar92/patron-oportuno/branches/main` a un archivo temporal; extraer `.commit.sha` con `python3 -I -c` (sin jq: no está garantizado en las VMs del CI). Si no cumple `^[0-9a-f]{40}$` → salida 1 con aviso.
5. Si `$ESTADO/desplegado` == SHA → log "ya está desplegado <corto>" y `exit 0` (sin consultar el CI). Si `$ESTADO/fallido` == SHA → log y `exit 0`.
6. `GH_TOKEN=… gh api "repos/buguenocesar92/patron-oportuno/actions/workflows/ci.yml/runs?head_sha=$sha&branch=main&event=push&per_page=10"`; con `python3 -I`: filtrar corridas con `event=="push"`, `head_branch=="main"` y `head_sha==$sha`; la primera de la lista manda. Sin corridas → `sin_corrida`; `status != "completed"` → `pendiente`; si no, su `conclusion`. Cualquier cosa distinta de `success` → log "CI de <corto> no está en verde (<motivo>)" y `exit 0` sin aviso. Error de gh o JSON inválido → salida 1 con aviso.
7. Checkout: `g rev-parse --git-dir` o salida 1. `g symbolic-ref --quiet --short HEAD` debe ser `main`, si no salida 3. `g status --porcelain --untracked-files=no` vacío, si no salida 3. Nada se toca en esos casos.
8. `g fetch --quiet --no-tags origin "+refs/heads/main:refs/remotes/origin/main"` (fallo → salida 1). Si `g rev-parse refs/remotes/origin/main` != SHA de GitHub → log "se reintenta en la próxima vuelta" y `exit 0`. `g merge-base --is-ancestor HEAD "$sha"` o salida 4.
9. Preparar: `nombre="venv.${sha:0:12}"`, `nuevo="$DATOS/$nombre"`. Si `$DATOS/venv` es un enlace que ya apunta a `$nombre` → salida 1 (estado inconsistente). Si `$DATOS/venv` es directorio real y ya existe `$DATOS/venv.previo` → salida 1 sin tocar nada. `rm -rf "$nuevo"` (resto de un intento anterior).
10. Instalar **desde `g archive --format=tar "$sha" | tar -x -C "$TMP/src"`** (no desde el checkout, que aún no se adelantó): `uv venv --quiet --python "$PYTHON" "$nuevo"` y `uv pip install --quiet --python "$nuevo/bin/python" "$TMP/src[mcp]"`. Cualquier fallo → `rm -rf "$nuevo"`, escribir `fallido`, aviso "patron-oportuno: falló la instalación de <corto>", salida 5.
11. Humo (cada comando con `timeout 60`): `"$nuevo/bin/patron-oportuno" --help`; `"$nuevo/bin/patron-oportuno-mcp" --help`; repo temporal `$TMP/humo/repo` creado con `git -c core.hooksPath=/dev/null -c core.fsmonitor=false -c user.name=cd -c user.email=cd@localhost -c commit.gpgsign=false` (`init -q -b main`, `README`, `commit -q --no-verify`), luego `src/Nuevo.php` con `<?php\nfunction crear($a, $b, $c, $d, $e) {\n    return guardar($a, $b, $c);\n}\n`; evento JSON generado con `python3 -I` (`session_id: "cd-humo"`, `hook_event_name: "PostToolUse"`, `tool_name: "Write"`, `tool_input.file_path` = ruta absoluta del PHP, `tool_response: {"type": "create"}`); ejecutar `env -u PATRON_OPORTUNO_MODO CLAUDE_PLUGIN_DATA="$TMP/humo/datos" timeout 60 "$nuevo/bin/patron-oportuno" hook --agente claude --modo avisar < evento > salida` y validar con `python3 -I` que la salida es JSON con `hookSpecificOutput.hookEventName == "PostToolUse"`. Cualquier fallo → `rm -rf "$nuevo"`, escribir `fallido`, aviso "patron-oportuno: falló el humo de <corto>: el venv activo no cambió", salida 5.
12. `g merge --quiet --ff-only "$sha"`. Fallo → `rm -rf "$nuevo"`, salida 4 con aviso. **Nunca** `reset`, `stash`, `checkout` ni `clean`.
13. Conmutar: si `$DATOS/venv` es enlace → `anterior="$(readlink "$DATOS/venv")"`; si es directorio real → `mv -T "$DATOS/venv" "$DATOS/venv.previo"` y `anterior=venv.previo`; si no existe → `anterior=""`. Luego `ln -sfn "$nombre" "$DATOS/venv.enlace"` (destino **relativo**) y `mv -T "$DATOS/venv.enlace" "$DATOS/venv"` (rename atómico).
14. Estado: `desplegado=$sha`, `anterior=$anterior`, borrar `fallido`.
15. Podar: borrar con `rm -rf` cada `$DATOS/venv.*` que sea directorio (no enlace), cuyo nombre cumpla `^venv\.([0-9a-f]{12}|previo)$` y no sea ni `$nombre` ni `$anterior`. Nunca tocar `$DATOS/venv` ni otros nombres.
16. `avisar-telegram "patron-oportuno: desplegado <sha de 7>"` (exactamente ese texto; un fallo del aviso no cambia la salida) y `exit 0`.

Salidas: 0 (nada que hacer, CI no verde, candado ocupado, main se movió, desplegado), 1 (configuración, token,
GitHub, estado inconsistente), 3 (otra rama o cambios versionados sin commitear), 4 (commits propios o ff imposible),
5 (instalación o humo fallaron; el venv activo y el checkout no cambiaron).

Avisos: `avisar_una_vez <código> <mensaje>` con marca `$ESTADO/aviso.<código>` (no repetir dentro de 3600 s; la marca
solo se escribe si `avisar-telegram` salió 0). Mensajes con solo estado y SHA corto; nunca código, rutas de datos,
stderr de gh ni el token. Registro: `printf` a stdout/stderr (systemd lo manda al journal).

Comentario de cabecera: propósito, reglas, códigos de salida y cómo volver a mano a la versión anterior
(`ln -sfn "$(cat "$PO_CD_ESTADO/anterior")" "$DATOS/venv.enlace" && mv -T "$DATOS/venv.enlace" "$DATOS/venv"`).

`shellcheck scripts/cd_deploy.sh` debe salir 0: el literal PHP entre comillas simples necesita
`# shellcheck disable=SC2016` en esa línea; no usar `A && B || C` (SC2015); no dejar variables locales sin uso.

### Tests: `tests/test_cd_deploy.py` (copiar tal cual)

```python
"""CD del host: scripts/cd_deploy.sh con gh, uv y avisar-telegram falsos y git real.

git es real contra un origin local (bare): así el fast-forward, la rama y los
cambios sin commitear se prueban de verdad. gh, uv y avisar-telegram son
stubs en un PATH propio: nunca se toca GitHub, PyPI, Telegram ni el despliegue
real (todas las rutas se inyectan con PO_CD_*).
"""

import fcntl
import json
import os
import subprocess
from pathlib import Path

import pytest
from ayudas import commit, git_t

RAIZ = Path(__file__).resolve().parents[1]
CD = RAIZ / "scripts" / "cd_deploy.sh"

GH_FALSO = r"""#!/bin/bash
printf '%s\n' "$*" >> "$STUB_DIR/gh.log"
if [ "$1 $2" = "auth token" ]; then
  [ -f "$STUB_DIR/sin_token" ] && exit 1
  echo tok-falso-123
  exit 0
fi
if [ "$1" = api ]; then
  case "$2" in
    */branches/main) cat "$STUB_DIR/branch.json"; exit 0 ;;
    */actions/workflows/ci.yml/runs*) cat "$STUB_DIR/runs.json"; exit 0 ;;
  esac
fi
echo "gh falso: llamada no esperada: $*" >&2
exit 1
"""

UV_FALSO = r"""#!/bin/bash
printf '%s\n' "$*" >> "$STUB_DIR/uv.log"
if [ "$1" = venv ]; then
  destino="${@: -1}"
  mkdir -p "$destino/bin"
  exit 0
fi
if [ "$1 $2" = "pip install" ]; then
  [ -f "$STUB_DIR/instalar_falla" ] && exit 1
  py=""; previo=""
  for a in "$@"; do [ "$previo" = --python ] && py="$a"; previo="$a"; done
  bin="$(dirname "$py")"
  cp "$STUB_DIR/po-falso" "$bin/patron-oportuno"
  cp "$STUB_DIR/po-mcp-falso" "$bin/patron-oportuno-mcp"
  chmod +x "$bin/patron-oportuno" "$bin/patron-oportuno-mcp"
  exit 0
fi
exit 1
"""

PO_FALSO = r"""#!/bin/bash
modo="$(cat "$STUB_DIR/humo" 2>/dev/null || echo ok)"
case "$1" in
  --help) [ "$modo" = help ] && exit 1; echo uso; exit 0 ;;
  hook)
    cat > /dev/null
    printf '%s|%s|%s\n' "${CLAUDE_PLUGIN_DATA:-}" "${PATRON_OPORTUNO_MODO:-}" "$*" >> "$STUB_DIR/hook.env"
    case "$modo" in
      nojson) echo "esto no es json" ;;
      forma) echo '{"otra": 1}' ;;
      *) echo '{"hookSpecificOutput": {"hookEventName": "PostToolUse", "additionalContext": "x"}}' ;;
    esac
    exit 0 ;;
esac
exit 2
"""

PO_MCP_FALSO = r"""#!/bin/bash
[ "$(cat "$STUB_DIR/humo" 2>/dev/null)" = mcp ] && exit 1
[ "$1" = --help ] && exit 0
exit 2
"""

TELEGRAM_FALSO = r"""#!/bin/bash
printf '%s\n' "$1" >> "$STUB_DIR/telegram.log"
"""


def _ejecutable(ruta: Path, texto: str) -> None:
    ruta.write_text(texto)
    ruta.chmod(0o755)


class Entorno:
    def __init__(self, tmp: Path):
        self.tmp = tmp
        self.stub = tmp / "stub"
        self.bin = tmp / "bin"
        self.home = tmp / "home"
        self.datos = tmp / "datos"
        self.estado = tmp / "estado"
        for d in (self.stub, self.bin, self.home / ".claude", self.datos / "venv" / "bin", tmp / "tmp"):
            d.mkdir(parents=True)
        _ejecutable(self.bin / "gh", GH_FALSO)
        _ejecutable(self.bin / "uv", UV_FALSO)
        _ejecutable(self.bin / "avisar-telegram", TELEGRAM_FALSO)
        _ejecutable(self.stub / "po-falso", PO_FALSO)
        _ejecutable(self.stub / "po-mcp-falso", PO_MCP_FALSO)
        (self.datos / "venv" / "LEGADO").write_text("venv real previo\n")
        self.ajustes = self.home / ".claude" / "settings.json"
        self.ajustes.write_text('{"env": {"PATRON_OPORTUNO_MODO": "sombra"}}\n')

        self.origin = tmp / "origin.git"
        git_t(tmp, "init", "-q", "--bare", "-b", "main", str(self.origin))
        self.semilla = tmp / "semilla"
        git_t(tmp, "clone", "-q", str(self.origin), str(self.semilla))
        git_t(self.semilla, "checkout", "-q", "-b", "main")
        (self.semilla / "README").write_text("v0\n")
        self.a = commit(self.semilla, "a")
        git_t(self.semilla, "push", "-q", "origin", "main")
        self.repo = tmp / "repo"
        git_t(tmp, "clone", "-q", str(self.origin), str(self.repo))

    def avanzar(self, texto: str) -> str:
        (self.semilla / "README").write_text(texto)
        sha = commit(self.semilla, texto)
        git_t(self.semilla, "push", "-q", "origin", "main")
        return sha

    def gh_dice(self, sha: str, corridas: list[dict] | None = None) -> None:
        (self.stub / "branch.json").write_text(json.dumps({"name": "main", "commit": {"sha": sha}}))
        if corridas is None:
            corridas = [{"head_sha": sha, "event": "push", "head_branch": "main",
                         "status": "completed", "conclusion": "success"}]
        (self.stub / "runs.json").write_text(json.dumps({"total_count": len(corridas), "workflow_runs": corridas}))

    def correr(self) -> subprocess.CompletedProcess:
        env = {
            "PATH": f"{self.bin}:/usr/bin:/bin",
            "HOME": str(self.home),
            "LC_ALL": "C",
            "TMPDIR": str(self.tmp / "tmp"),
            "STUB_DIR": str(self.stub),
            "PO_CD_REPO": str(self.repo),
            "PO_CD_DATOS": str(self.datos),
            "PO_CD_ESTADO": str(self.estado),
            "PATRON_OPORTUNO_MODO": "sombra",
            "GIT_CONFIG_GLOBAL": "/dev/null",
            "GIT_CONFIG_NOSYSTEM": "1",
        }
        return subprocess.run(["bash", str(CD)], env=env, capture_output=True, text=True, timeout=120)

    def lineas(self, nombre: str) -> list[str]:
        f = self.stub / nombre
        return f.read_text().splitlines() if f.exists() else []

    def head(self) -> str:
        return git_t(self.repo, "rev-parse", "HEAD").strip()

    def estado_de(self, nombre: str) -> str | None:
        f = self.estado / nombre
        return f.read_text().strip() if f.exists() else None

    def versiones(self) -> list[str]:
        return sorted(p.name for p in self.datos.glob("venv.*"))

    def venv_intacto(self) -> bool:
        v = self.datos / "venv"
        return v.is_dir() and not v.is_symlink() and (v / "LEGADO").exists()


@pytest.fixture
def e(tmp_path: Path) -> Entorno:
    return Entorno(tmp_path)


def _sin_despliegue(e: Entorno) -> None:
    assert e.venv_intacto()
    assert e.versiones() == []
    assert e.head() == e.a
    assert e.estado_de("desplegado") is None
    assert e.lineas("uv.log") == []


@pytest.mark.parametrize("corridas", [
    [],
    [{"event": "push", "head_branch": "main", "status": "completed", "conclusion": "failure"}],
    [{"event": "push", "head_branch": "main", "status": "in_progress", "conclusion": None}],
    [{"event": "pull_request", "head_branch": "main", "status": "completed", "conclusion": "success"}],
    [{"event": "push", "head_branch": "otra", "status": "completed", "conclusion": "success"}],
    [{"event": "push", "head_branch": "main", "status": "completed", "conclusion": "failure"},
     {"event": "push", "head_branch": "main", "status": "completed", "conclusion": "success"}],
], ids=["sin_corridas", "rojo", "en_curso", "solo_pr", "otra_rama", "reintento_rojo_manda"])
def test_ci_no_verde_no_despliega(e: Entorno, corridas):
    b = e.avanzar("v1")
    e.gh_dice(b, [dict(c, head_sha=b) for c in corridas])
    p = e.correr()
    assert p.returncode == 0, p.stderr
    _sin_despliegue(e)
    assert e.lineas("telegram.log") == []


def test_consulta_el_ci_del_sha_por_push_en_main(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b, [])
    e.correr()
    [consulta] = [x for x in e.lineas("gh.log") if "actions/workflows/ci.yml/runs" in x]
    assert f"head_sha={b}" in consulta
    assert "event=push" in consulta
    assert "branch=main" in consulta
    assert "repos/buguenocesar92/patron-oportuno/" in consulta


def test_ya_desplegado_no_hace_nada(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    e.estado.mkdir(parents=True, exist_ok=True)
    (e.estado / "desplegado").write_text(b + "\n")
    p = e.correr()
    assert p.returncode == 0, p.stderr
    assert not any("actions/" in x for x in e.lineas("gh.log"))
    assert e.venv_intacto()
    assert e.head() == e.a
    assert e.lineas("uv.log") == []
    assert e.lineas("telegram.log") == []


def test_sha_invalido_de_github_no_despliega(e: Entorno):
    e.avanzar("v1")
    e.gh_dice("; rm -rf /")
    p = e.correr()
    assert p.returncode == 1
    _sin_despliegue(e)


def test_main_avanzo_entre_la_consulta_y_el_fetch(e: Entorno):
    e.avanzar("v1")
    e.gh_dice("c" * 40)
    p = e.correr()
    assert p.returncode == 0, p.stderr
    _sin_despliegue(e)


def test_checkout_sucio_aborta_sin_tocar_y_avisa_una_vez(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.repo / "README").write_text("editado a mano\n")
    p = e.correr()
    assert p.returncode == 3
    assert (e.repo / "README").read_text() == "editado a mano\n"
    _sin_despliegue(e)
    assert len(e.lineas("telegram.log")) == 1
    assert e.correr().returncode == 3
    assert len(e.lineas("telegram.log")) == 1


def test_checkout_en_otra_rama_aborta_sin_tocar(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    git_t(e.repo, "checkout", "-q", "-b", "otra")
    p = e.correr()
    assert p.returncode == 3
    assert git_t(e.repo, "rev-parse", "--abbrev-ref", "HEAD").strip() == "otra"
    _sin_despliegue(e)


def test_archivo_sin_versionar_no_bloquea(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.repo / "suelto.txt").write_text("x\n")
    p = e.correr()
    assert p.returncode == 0, p.stderr
    assert e.head() == b
    assert (e.repo / "suelto.txt").exists()


def test_checkout_con_commits_propios_aborta(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.repo / "local.txt").write_text("x\n")
    propio = commit(e.repo, "propio")
    p = e.correr()
    assert p.returncode == 4
    assert e.head() == propio
    assert e.venv_intacto()
    assert e.lineas("uv.log") == []


@pytest.mark.parametrize("modo", ["help", "mcp", "nojson", "forma"])
def test_humo_falla_venv_no_cambia_y_no_reintenta(e: Entorno, modo):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.stub / "humo").write_text(modo)
    p = e.correr()
    assert p.returncode == 5
    assert e.venv_intacto()
    assert e.versiones() == []
    assert e.head() == e.a
    assert e.estado_de("desplegado") is None
    assert e.estado_de("fallido") == b
    [aviso] = e.lineas("telegram.log")
    assert "humo" in aviso and b[:7] in aviso
    usos = len(e.lineas("uv.log"))
    assert e.correr().returncode == 0
    assert len(e.lineas("uv.log")) == usos


def test_instalacion_falla_venv_no_cambia(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.stub / "instalar_falla").write_text("")
    p = e.correr()
    assert p.returncode == 5
    assert e.venv_intacto()
    assert e.versiones() == []
    assert e.head() == e.a
    assert e.estado_de("fallido") == b


def test_exito_migra_el_venv_real_y_enlaza(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    p = e.correr()
    assert p.returncode == 0, p.stderr
    venv = e.datos / "venv"
    assert venv.is_symlink()
    assert os.readlink(venv) == f"venv.{b[:12]}"
    assert (venv / "bin" / "patron-oportuno").exists()
    assert (e.datos / "venv.previo" / "LEGADO").exists()
    assert e.versiones() == sorted([f"venv.{b[:12]}", "venv.previo"])
    assert e.head() == b
    assert e.estado_de("desplegado") == b
    assert e.estado_de("anterior") == "venv.previo"
    assert e.lineas("telegram.log") == [f"patron-oportuno: desplegado {b[:7]}"]
    [instalar] = [x for x in e.lineas("uv.log") if x.startswith("pip install")]
    assert instalar.endswith("[mcp]")
    assert str(e.repo) not in instalar


def test_segundo_despliegue_deja_dos_versiones(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    assert e.correr().returncode == 0
    c = e.avanzar("v2")
    e.gh_dice(c)
    p = e.correr()
    assert p.returncode == 0, p.stderr
    assert os.readlink(e.datos / "venv") == f"venv.{c[:12]}"
    assert e.versiones() == sorted([f"venv.{b[:12]}", f"venv.{c[:12]}"])
    assert e.estado_de("anterior") == f"venv.{b[:12]}"
    assert e.estado_de("desplegado") == c
    assert e.head() == c


def test_despues_de_un_fallo_un_commit_nuevo_si_despliega(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.stub / "humo").write_text("nojson")
    assert e.correr().returncode == 5
    (e.stub / "humo").unlink()
    c = e.avanzar("v2")
    e.gh_dice(c)
    assert e.correr().returncode == 0
    assert os.readlink(e.datos / "venv") == f"venv.{c[:12]}"
    assert e.estado_de("fallido") is None


def test_humo_aislado_del_modo_sombra_y_de_los_datos_reales(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    antes = e.ajustes.read_bytes()
    assert e.correr().returncode == 0
    [linea] = e.lineas("hook.env")
    datos, modo, args = linea.split("|")
    assert datos and not datos.startswith(str(e.datos))
    assert modo == ""
    assert args == "hook --agente claude --modo avisar"
    assert e.ajustes.read_bytes() == antes


def test_hooks_de_git_del_checkout_no_se_ejecutan(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    testigo = e.tmp / "TESTIGO"
    for nombre in ("post-merge", "post-checkout", "reference-transaction"):
        _ejecutable(e.repo / ".git" / "hooks" / nombre, f'#!/bin/sh\ntouch "{testigo}"\n')
    assert e.correr().returncode == 0
    assert e.head() == b
    assert not testigo.exists()


def test_candado_ocupado_sale_cero_sin_hacer_nada(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    e.estado.mkdir(parents=True, exist_ok=True)
    with open(e.estado / "cd.lock", "a") as f:
        fcntl.flock(f, fcntl.LOCK_EX | fcntl.LOCK_NB)
        p = e.correr()
    assert p.returncode == 0, p.stderr
    assert e.lineas("gh.log") == []
    _sin_despliegue(e)


def test_el_token_no_aparece_en_la_salida(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.stub / "humo").write_text("nojson")
    p = e.correr()
    todo = p.stdout + p.stderr + "\n".join(e.lineas("telegram.log"))
    assert "tok-falso-123" not in todo


def test_sin_token_no_despliega(e: Entorno):
    b = e.avanzar("v1")
    e.gh_dice(b)
    (e.stub / "sin_token").write_text("")
    p = e.correr()
    assert p.returncode == 1
    _sin_despliegue(e)
```

### Verificación

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh po-cd 1 --rojo '.venv/bin/pytest -q tests/test_cd_deploy.py'   # antes de escribir el script
bash $S/verificar.sh po-cd 1 '.venv/bin/pytest -q tests/test_cd_deploy.py && shellcheck scripts/cd_deploy.sh && .venv/bin/ruff check tests/test_cd_deploy.py'
```

Commit: `git commit --only -- scripts/cd_deploy.sh tests/test_cd_deploy.py -m "Agrega el CD del host: despliega main con CI verde en un venv nuevo tras un humo"`.

## Tarea 2: `scripts/install_cd.sh`

Archivos: `scripts/install_cd.sh` (nuevo, `chmod +x`, `set -euo pipefail`), `tests/test_install_cd.py` (nuevo, abajo).
No se agregan archivos de unidad al repo: el instalador las genera.

Especificación:

- `REPO="${PO_CD_REPO:-$HOME/Dev/personal/patron-oportuno}"`, `DATOS="${PO_CD_DATOS:-$HOME/.claude/plugins/data/patron-oportuno-hefesto-local}"`, unidades en `$HOME/.config/systemd/user`.
- Si `REPO` o `DATOS` contienen espacios → mensaje a stderr y `exit 2` sin escribir nada ni llamar a systemctl.
- Si `"$REPO/scripts/cd_deploy.sh"` no es ejecutable → mensaje a stderr ("instala primero el commit que trae el CD en el checkout de producción") y `exit 1` sin escribir nada ni llamar a systemctl. El timer corre el script **del checkout de producción** (que el propio CD mantiene al día), no el del worktree.
- Escribir `patron-oportuno-cd.service` (permisos 0644, sobrescribe → idempotente):
  ```ini
  [Unit]
  Description=patron-oportuno: despliega main cuando su CI del Xeon está en verde

  [Service]
  Type=oneshot
  ExecStart=<REPO>/scripts/cd_deploy.sh
  Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
  Environment=PO_CD_REPO=<REPO>
  Environment=PO_CD_DATOS=<DATOS>
  TimeoutStartSec=15min
  Nice=10
  ```
  y `patron-oportuno-cd.timer`:
  ```ini
  [Unit]
  Description=patron-oportuno: revisa cada 5 minutos si main avanzó con CI verde

  [Timer]
  OnBootSec=3min
  OnUnitActiveSec=5min
  Persistent=true

  [Install]
  WantedBy=timers.target
  ```
- `systemctl --user daemon-reload` y `systemctl --user enable --now patron-oportuno-cd.timer`.
- Linger como `ai-quota-monitor/scripts/install_cd.sh:21-31` (si `loginctl show-user "$USER" -p Linger --value` no es `yes`, intentar `loginctl enable-linger`; si falla, aviso a stderr y seguir).
- Al final imprimir las rutas instaladas y `systemctl --user list-timers --no-pager patron-oportuno-cd.timer || true`.
- Nunca leer ni escribir `~/.claude/settings.json`.
- `shellcheck scripts/install_cd.sh` debe salir 0.

### Tests: `tests/test_install_cd.py` (copiar tal cual)

```python
"""scripts/install_cd.sh genera las unidades systemd --user con systemctl y loginctl falsos."""

import subprocess
from pathlib import Path

import pytest

RAIZ = Path(__file__).resolve().parents[1]
INSTALAR = RAIZ / "scripts" / "install_cd.sh"

SYSTEMCTL_FALSO = '#!/bin/bash\nprintf \'%s\\n\' "$*" >> "$STUB_DIR/systemctl.log"\nexit 0\n'
LOGINCTL_FALSO = ('#!/bin/bash\nprintf \'%s\\n\' "$*" >> "$STUB_DIR/loginctl.log"\n'
                  '[ "$1" = show-user ] && echo yes\nexit 0\n')


@pytest.fixture
def entorno(tmp_path: Path):
    stub, binario, home, prod = (tmp_path / n for n in ("stub", "bin", "home", "prod"))
    for d in (stub, binario, home, prod / "scripts"):
        d.mkdir(parents=True)
    for nombre, texto in (("systemctl", SYSTEMCTL_FALSO), ("loginctl", LOGINCTL_FALSO)):
        (binario / nombre).write_text(texto)
        (binario / nombre).chmod(0o755)
    cd = prod / "scripts" / "cd_deploy.sh"
    cd.write_text("#!/bin/bash\nexit 0\n")
    cd.chmod(0o755)

    def correr(**extra):
        env = {"PATH": f"{binario}:/usr/bin:/bin", "HOME": str(home), "USER": "prueba",
               "STUB_DIR": str(stub), "PO_CD_REPO": str(prod), **extra}
        return subprocess.run(["bash", str(INSTALAR)], env=env, capture_output=True, text=True, timeout=60)

    return {"correr": correr, "home": home, "prod": prod, "stub": stub, "cd": cd}


def test_genera_las_unidades_y_activa_el_timer(entorno):
    p = entorno["correr"]()
    assert p.returncode == 0, p.stderr
    unidades = entorno["home"] / ".config" / "systemd" / "user"
    servicio = (unidades / "patron-oportuno-cd.service").read_text()
    timer = (unidades / "patron-oportuno-cd.timer").read_text()
    prod = entorno["prod"]
    assert "Type=oneshot" in servicio
    assert f"ExecStart={prod}/scripts/cd_deploy.sh" in servicio
    assert f"Environment=PO_CD_REPO={prod}" in servicio
    assert "Environment=PO_CD_DATOS=" in servicio
    assert "Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin" in servicio
    assert "TimeoutStartSec=" in servicio
    assert "settings.json" not in servicio
    assert "OnUnitActiveSec=5min" in timer
    assert "OnBootSec=3min" in timer
    assert "WantedBy=timers.target" in timer
    llamadas = (entorno["stub"] / "systemctl.log").read_text().splitlines()
    assert "--user daemon-reload" in llamadas
    assert "--user enable --now patron-oportuno-cd.timer" in llamadas


def test_es_idempotente(entorno):
    assert entorno["correr"]().returncode == 0
    primera = (entorno["home"] / ".config/systemd/user/patron-oportuno-cd.service").read_text()
    assert entorno["correr"]().returncode == 0
    assert (entorno["home"] / ".config/systemd/user/patron-oportuno-cd.service").read_text() == primera


def test_sin_cd_deploy_en_el_checkout_no_instala(entorno):
    entorno["cd"].unlink()
    p = entorno["correr"]()
    assert p.returncode == 1
    assert not (entorno["home"] / ".config" / "systemd" / "user" / "patron-oportuno-cd.service").exists()
    assert not (entorno["stub"] / "systemctl.log").exists()


def test_ruta_con_espacios_se_rechaza(entorno, tmp_path: Path):
    p = entorno["correr"](PO_CD_DATOS=str(tmp_path / "con espacio"))
    assert p.returncode == 2
    assert not (entorno["stub"] / "systemctl.log").exists()
```

### Verificación

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh po-cd 2 --rojo '.venv/bin/pytest -q tests/test_install_cd.py'
bash $S/verificar.sh po-cd 2 '.venv/bin/pytest -q tests/test_install_cd.py && shellcheck scripts/install_cd.sh && .venv/bin/ruff check tests/test_install_cd.py'
```

Commit: `git commit --only -- scripts/install_cd.sh tests/test_install_cd.py -m "Agrega el instalador del timer de CD de patron-oportuno"`.

## Tarea final

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh po-cd final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'
bash $S/verificar.sh po-cd final '.venv/bin/ruff check src tests scripts'
bash $S/verificar.sh po-cd final 'shellcheck scripts/*.sh'
bash $S/verificar.sh po-cd final 'red-team-fuzzer --base origin/develop .'
bash $S/verificar.sh po-cd final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

Los tests nunca ejecutan `install_cd.sh` contra el systemd real ni `cd_deploy.sh` contra el venv real: todo va por
`PO_CD_*`, `HOME` temporal y stubs. La instalación real del timer la hace el arquitecto después, y solo cuando el
commit con `scripts/cd_deploy.sh` esté en `main` del checkout de producción (el instalador lo exige); hasta entonces
el timer no tiene qué ejecutar. La primera vuelta real dirá "sin_corrida" para `020b4eb` y esperará el próximo push
a `main`.

## Fuera de alcance

- Publicar: push, PR, merge a develop/main, release, tags. PyPI.
- Instalar el timer real (`install_cd.sh`) y correr `cd_deploy.sh` contra el despliegue real: lo hace el arquitecto tras el merge a `main`.
- Tocar `~/.claude/settings.json`, el modo sombra (`PATRON_OPORTUNO_MODO`), `plugin/`, `.claude-plugin/`, `installed_plugins.json` o la caché de plugins; `claude plugin update`.
- Cambiar `.github/workflows/ci.yml`, el código de `src/` o los tests existentes.
- Verificación de salud de procesos MCP en curso, rollback automático tras el despliegue o comando `--revertir` (el rollback es manual, documentado en la cabecera).
- Las unidades y scripts de ai-quota-monitor y xeon-monitor (solo se leyeron).

PLAN_LISTO
