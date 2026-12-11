# Plan rc-hardening — cerrar A-1, A-2, M-1, B-1 y B-3 de la auditoría de seguridad

Rama `feat/rc-hardening` desde `develop` (commit `1a6a130`), worktree `~/Dev/personal/wt-rc-hardening`.
En paralelo corre `feat/rc-app` (service/cli/bot): **no tocar** `src/xeon_rc/service.py`, `cli.py`, `bot.py`,
`security_log.py` ni sus tests. **No hacer push.**

## Diagnóstico (auditoría independiente del 2026-11-22, reproducida en tmux 3.4 del Xeon)

- **A-1 (alta)**: tmux expande formatos en el argumento de `-c`; `#(cmd)` ejecuta `cmd` en un shell.
  `src/xeon_rc/tmux_manager.py:295-296` (`new-window -c str(ruta)`) y `:315-316` (`new-session`) pasan la ruta cruda, y
  `src/xeon_rc/paths.py:23-53` acepta cualquier carácter salvo NUL. Un directorio `~/Dev/personal/x/#(curl…|sh)` con `.git`
  dentro, tocado por una sesión de Claude, lo devuelve `session_scanner` y `resume-recent` lo ejecuta.
- **A-2 (alta)**: `tmux_manager.py:180` lanza `[python, "-m", "xeon_rc.pane"]` con cwd = proyecto; `python -m` antepone el
  cwd a `sys.path`, así que un repo con `xeon_rc/pane.py` o `subprocess.py` en su raíz corre con el entorno completo
  antes de `scrub_env`. Igual en `deploy/xeon-rc-orchestrator.service.in:7` (`python -m xeon_rc.bot`, `WorkingDirectory=%h`).
- **M-1 (media)**: `tmux_manager.py:149-167` parte `list-windows` por `splitlines()`/`\t`; un `\n` en `@rc_path` (`:269`)
  inventa filas (`@0 … dead=1`) y como los ids `@N` son globales del servidor tmux compartido con `claude-rc`,
  `clean_dead`/`stop` pueden cerrar ventanas ajenas.
- **B-1 (baja)**: un `\t` en la ruta hace que la fila se descarte: ventana invisible que no cuenta para `max_sessions`.
- **B-3 (baja)**: `src/xeon_rc/pane.py:27,67-69` limpia el entorno por lista negra (`TELEGRAM_*`, `RC_FLEET_*`); el pane hereda
  todo lo demás del servidor tmux (p. ej. `GH_TOKEN`, `ANTHROPIC_BASE_URL` de una sesión MiniMax).

Defensa elegida (en capas): (1) `paths.py` rechaza `#` y caracteres de control; (2) socket tmux **propio** por defecto
(`tmux -L rc-fleet`): ids y servidor separados de `claude-rc`; (3) `python -P`; (4) el pane comprueba que su cwd real es
el esperado antes de lanzar Claude; (5) entorno por lista blanca; (6) `#` se escapa como `##` en `-c` igualmente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son validaciones y argumentos de proceso; un arreglo de causa, no un patrón.

## Tarea 1 — `paths.py`: rechazar `#` y caracteres de control

En `validate_project_path`, nuevo paso 1b (antes de `expanduser`): si `str(raw)` contiene `#` o algún carácter con
`ord(c) < 32` o `ord(c) == 127` → `PathNotAllowed`. Repetir la misma comprobación sobre `str(resolved)` tras el paso 4
(un symlink dentro de la raíz podría resolver a un nombre con `#`).

Tests nuevos en `tests/test_paths.py` (agregar, no quitar ninguno):

```python
@pytest.mark.parametrize("nombre", ["#(touch x)", "a#b", "a\nb", "a\tb", "a\rb", "a\x7fb", "a\x1bb"])
def test_rejects_tmux_format_and_control_chars(roots, nombre):
    d = roots[0] / nombre
    d.mkdir()
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(d), roots)
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(roots[0] / ("nuevo" + nombre)), roots, must_exist=False)


def test_rejects_symlink_resolving_to_hash_name(roots):
    real = roots[0] / "real#(id)"
    real.mkdir()
    link = roots[0] / "limpio"
    link.symlink_to(real)
    with pytest.raises(PathNotAllowed):
        validate_project_path(str(link), roots)
```

Verificación: `uv run pytest -q tests/test_paths.py` → verde.

## Tarea 2 — socket tmux propio, `python -P`, `--expect-cwd`, `#` escapado

`src/xeon_rc/config.py`: nuevo campo `tmux_socket: str | None = "rc-fleet"` (regex `^[A-Za-z0-9_-]{1,32}$` si no es
`None`). Agregar `"TMUX_SOCKET"` a `VARIABLES_DEL_ORQUESTADOR` en `tests/conftest.py` y `tmux_socket=None` al fixture
`settings` (así los tests con `FakeRunner` siguen viendo `["tmux", "<subcomando>", …]`).

`src/xeon_rc/tmux_manager.py`:
- `TmuxManager.__init__(…, tmux_socket: str | None = None)`: el socket efectivo es el parámetro si viene, si no
  `settings.tmux_socket`. Todo argv de tmux lleva `["tmux", "-L", socket, …]` cuando hay socket (ya existe `_tmux`).
- El valor de `-c` es `str(path).replace("#", "##")`.
- `build_pane_command(path, resume)` =
  `[python, "-P", "-m", "xeon_rc.pane", "--expect-cwd", str(path), *(["--resume-first"] if …), "--claude", *CLAUDE]`.

`src/xeon_rc/pane.py`:
- `parse_argv(argv) -> tuple[bool, str | None, list[str]]` = `(resume_first, expect_cwd, claude_argv)`; acepta
  `--expect-cwd <ruta>` y `--resume-first` en cualquier orden antes de `--claude`.
- `run(resume_first, claude_argv, env, expect_cwd: str | None = None) -> int`: si `expect_cwd` no es `None` y
  `os.path.realpath(os.getcwd()) != os.path.realpath(expect_cwd)` → imprime
  `"El directorio de la ventana no coincide con el esperado; no lanzo Claude."` en stderr y devuelve `3` sin `_run`/`_exec`.
- `main()` pasa `expect_cwd`.

`deploy/xeon-rc-orchestrator.service.in`: `ExecStart=@REPO@/.venv/bin/python -P -m xeon_rc.bot --env-file %h/.config/xeon-rc-orchestrator/env`.

Tests: actualizar las expectativas exactas existentes y agregar los nuevos.

En `tests/test_tmux_manager.py`, las listas esperadas pasan a:

```python
# test_start_creates_session_with_argv_no_shell
    assert _cmd(new) == ["/py", "-P", "-m", "xeon_rc.pane", "--expect-cwd", str(proj.resolve()), "--resume-first",
                         "--claude", "/opt/claude", "remote-control", "--name", "xeon-x99-hefesto-scaffold"]
# test_start_without_continue_support
    assert _cmd(_creation(fake)) == ["/py", "-P", "-m", "xeon_rc.pane", "--expect-cwd", str(proj.resolve()),
                                     "--claude", "/opt/claude", "remote-control"]
```

y se agregan:

```python
def test_socket_from_settings_prefixes_every_tmux_call(settings, roots):
    seen = []
    fake = FakeRunner()

    def runner(argv):
        argv = list(argv)
        seen.append(argv)
        if argv[:3] == ["tmux", "-L", "rc-fleet"]:
            return fake(["tmux", *argv[3:]])
        return fake(argv)

    mgr = TmuxManager(settings.model_copy(update={"tmux_socket": "rc-fleet"}), runner=runner,
                      caps=ClaudeCaps(True, True, True), python="/py")
    a = roots[0] / "a"
    a.mkdir()
    w = mgr.start(a, resume=False).window
    mgr.stop(w.window_id)
    tmux_calls = [c for c in seen if c[0] == "tmux"]
    assert tmux_calls and all(c[:3] == ["tmux", "-L", "rc-fleet"] for c in tmux_calls)


def test_explicit_socket_param_wins(settings, roots):
    seen = []
    fake = FakeRunner()

    def runner(argv):
        argv = list(argv)
        seen.append(argv)
        return fake(["tmux", *argv[3:]]) if argv[:2] == ["tmux", "-L"] else fake(argv)

    mgr = TmuxManager(settings.model_copy(update={"tmux_socket": "rc-fleet"}), runner=runner,
                      caps=ClaudeCaps(True, True, True), python="/py", tmux_socket="otro")
    mgr.list_windows()
    assert seen[0][:3] == ["tmux", "-L", "otro"]
```

En `tests/test_config.py`:

```python
def test_tmux_socket_default_and_validation():
    assert Settings(_env_file=None, allowed_roots=["/tmp"]).tmux_socket == "rc-fleet"
    assert Settings(_env_file=None, allowed_roots=["/tmp"], tmux_socket=None).tmux_socket is None
    with pytest.raises(ValidationError):
        Settings(_env_file=None, allowed_roots=["/tmp"], tmux_socket="a b")
```

En `tests/test_pane.py`: `test_parse_argv` pasa a

```python
def test_parse_argv():
    assert pane.parse_argv(["--resume-first", "--claude", "/opt/claude", "remote-control", "--name", "n"]) == (
        True, None, ["/opt/claude", "remote-control", "--name", "n"])
    assert pane.parse_argv(["--claude", "c", "remote-control"]) == (False, None, ["c", "remote-control"])
    assert pane.parse_argv(["--expect-cwd", "/p", "--resume-first", "--claude", "c"]) == (True, "/p", ["c"])
    assert pane.parse_argv(["--resume-first", "--expect-cwd", "/p", "--claude", "c"]) == (True, "/p", ["c"])
```

`--expect-cwd` sin valor, o con un valor que empieza con `--`, sale con `SystemExit(2)`. Agregar a la parametrización de
`test_parse_argv_rejects` los casos `["--expect-cwd"]` y `["--expect-cwd", "--claude", "c"]`. Y nuevos:

```python
def test_run_aborts_when_cwd_differs(monkeypatch, tmp_path):
    monkeypatch.chdir(tmp_path)
    monkeypatch.setattr(pane, "_run", lambda argv, env: pytest.fail("no debe lanzar"))
    monkeypatch.setattr(pane, "_exec", lambda argv, env: pytest.fail("no debe lanzar"))
    assert pane.run(False, ["c"], env={}, expect_cwd=str(tmp_path / "otro")) == 3


def test_run_accepts_matching_cwd(monkeypatch, tmp_path):
    monkeypatch.chdir(tmp_path)
    execs = []
    monkeypatch.setattr(pane, "_exec", lambda argv, env: execs.append(argv))
    pane.run(False, ["c"], env={}, expect_cwd=str(tmp_path))
    assert execs == [["c"]]


def test_safe_path_ignores_shadow_module_in_cwd(tmp_path, settings):
    import subprocess
    import sys

    from xeon_rc.tmux_manager import ClaudeCaps, TmuxManager

    (tmp_path / "xeon_rc").mkdir()
    (tmp_path / "xeon_rc" / "__init__.py").write_text("")
    (tmp_path / "xeon_rc" / "pane.py").write_text(f"open({str(tmp_path / 'SHADOW')!r}, 'w').close()\n")
    (tmp_path / "subprocess.py").write_text(f"open({str(tmp_path / 'SHADOW2')!r}, 'w').close()\n")
    mgr = TmuxManager(settings, caps=ClaudeCaps(False, False, False), python=sys.executable)
    argv = mgr.build_pane_command(tmp_path, resume=False)
    argv = argv[: argv.index("--claude") + 1] + ["/bin/true"]
    r = subprocess.run(argv, cwd=tmp_path, capture_output=True, text=True, timeout=30, check=False)
    assert r.returncode == 0, r.stderr
    assert not (tmp_path / "SHADOW").exists() and not (tmp_path / "SHADOW2").exists()
```

Nota: `build_pane_command` no valida la ruta (la valida `start`), por eso se puede llamar con `tmp_path`.

En `tests/test_deploy_files.py`, `test_unit_execstart_uses_env_file_flag` pasa a esperar
`"ExecStart=@REPO@/.venv/bin/python -P -m xeon_rc.bot --env-file %h/.config/xeon-rc-orchestrator/env"`, y en
`tests/test_install.py` la aserción del `ExecStart` renderizado a `…/.venv/bin/python -P -m xeon_rc.bot`.

En `tests/test_tmux_real.py`, nuevo test (usa el socket aislado del fixture `sock`):

```python
def test_real_tmux_hash_dir_never_executes(settings, roots, sock, tmp_path):
    marca = tmp_path / "PWNED"
    proj = roots[0] / f"#(touch {marca})"
    proj.mkdir()
    mgr = TmuxManager(settings, caps=ClaudeCaps(False, False, False), tmux_socket=sock)
    with pytest.raises(PathNotAllowed):
        mgr.start(proj, resume=False)
    time.sleep(0.5)
    assert not marca.exists()
```

(importar `PathNotAllowed` de `xeon_rc.paths`).

Verificación: `uv run pytest -q` → verde.

## Tarea 3 — Entorno por lista blanca en el pane

`pane.scrub_env` conserva **solo**: `HOME`, `PATH`, `USER`, `LOGNAME`, `SHELL`, `LANG`, `LANGUAGE`, `TERM`, `COLORTERM`,
`TZ`, `TMPDIR`, `DBUS_SESSION_BUS_ADDRESS`, `XDG_RUNTIME_DIR`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`,
`XDG_CACHE_HOME`, `CLAUDE_CONFIG_DIR`, y toda clave que empiece con `LC_`. Nada más (ni `ANTHROPIC_*`, ni `GH_TOKEN`,
ni `SSH_AUTH_SOCK`, ni `TMUX*`).

Test nuevo en `tests/test_pane.py` (el existente `test_scrub_env_removes_secrets` debe seguir verde):

```python
def test_scrub_env_is_allowlist():
    env = {"HOME": "/h", "PATH": "/bin", "LC_ALL": "C.UTF-8", "LANG": "es_CL.UTF-8", "CLAUDE_CONFIG_DIR": "/c",
           "GH_TOKEN": "x", "ANTHROPIC_BASE_URL": "https://minimax", "ANTHROPIC_API_KEY": "k", "SSH_AUTH_SOCK": "/s",
           "TMUX": "/tmp/tmux", "AWS_SECRET_ACCESS_KEY": "a", "XDG_RUNTIME_DIR": "/run/user/1000"}
    assert pane.scrub_env(env) == {"HOME": "/h", "PATH": "/bin", "LC_ALL": "C.UTF-8", "LANG": "es_CL.UTF-8",
                                   "CLAUDE_CONFIG_DIR": "/c", "XDG_RUNTIME_DIR": "/run/user/1000"}
```

Verificación: `uv run pytest -q tests/test_pane.py` → verde.

## Tarea 4 — README y spec

- `README.md`: sección **Seguridad** agrega: rutas con `#` o caracteres de control rechazadas (tmux expande `#()`);
  la flota vive en su propio servidor tmux (`tmux -L rc-fleet ls` / `tmux -L rc-fleet attach -t rc-fleet` para mirar);
  `python -P` para que un repo no reemplace módulos; el entorno de Claude es una lista blanca (sin `ANTHROPIC_*`,
  `GH_TOKEN`, `SSH_AUTH_SOCK`: git por SSH usa las llaves en disco, no el agente).
- `.env.example`: agregar `TMUX_SOCKET=rc-fleet` tras `TMUX_SESSION=rc-fleet`.
- `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md`: nueva sección final `## Endurecimiento tras la
  auditoría (2026-11-22)` con los cinco puntos de arriba en una línea cada uno.

Verificación: `grep -c "tmux -L rc-fleet" README.md` ≥ 1 y `uv run pytest -q tests/test_deploy_files.py` → verde.

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio; `shellcheck install.sh termux/*.sh` limpio.
- Ningún test toca el servidor tmux por defecto ni las sesiones `claude-rc`, `cswap-watch`, `dev`.
- Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA. Sin push.
- `verificar.sh` para tareas 1–4 (con `--rojo` en los tests nuevos antes del código) y `final` (suite + ruff + shellcheck +
  escáneres si existen; si no, registrarlo).

## Fuera de alcance

- `service.py`, `cli.py`, `bot.py`, `security_log.py` y sus tests (carril `rc-app`).
- `env_prefix` en `Settings` (B-4): rompería los nombres del `.env` ya documentados; queda anotado como riesgo bajo.
- TOCTOU completo con `O_NOFOLLOW` por componente (B-2): lo mitiga `--expect-cwd` + la validación de caracteres.

PLAN_LISTO
