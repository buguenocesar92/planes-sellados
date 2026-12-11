# Plan rc-scanner — detección de sesiones recientes y métricas de /proc

Spec: `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md` (decisión 3). Se construye en el worktree de
la rama `feat/rc-scanner`, sobre `main` con el carril `rc-base` ya integrado. **No hacer push.**

## Diagnóstico

- `rc-base` dejó `src/xeon_rc/config.py` (`Settings`), `src/xeon_rc/paths.py` (`PathNotAllowed`,
  `validate_project_path`, `root_of`, `project_label`) y `tests/helpers.py` (`NOW`, `write_jsonl`).
  Reutilizarlos; no redefinirlos.
- Formato real verificado en el Xeon: cada línea de `~/.claude/projects/<dir>/<uuid>.jsonl` es un objeto JSON;
  los registros `user`/`assistant` traen `"cwd": "/home/cesar/Dev"`, los `summary`/`data-flow-records` no.
  Los subagentes viven en `<dir>/<uuid>/subagents/*.jsonl` y **no** cuentan.
- El nombre codificado de la carpeta (`-home-cesar-Dev-personal-hefesto-scaffold`) es ambiguo con guiones:
  **nunca** decodificarlo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones puras de lectura de archivos; no hay variantes
  intercambiables ni acoplamiento que romper.

## Tarea 1 — `xeon_rc.session_scanner`

Archivo: `src/xeon_rc/session_scanner.py`. Contrato exacto:

```python
@dataclass(frozen=True)
class RecentProject:
    path: Path                 # raíz del repo, resuelta
    last_activity: datetime    # UTC aware, = datetime.fromtimestamp(st_mtime, tz=UTC) del jsonl
    jsonl: Path

@dataclass(frozen=True)
class ScanResult:
    projects: list[RecentProject]          # orden: last_activity descendente
    skipped: list[tuple[str, str]]         # (cwd o ruta del jsonl, motivo)  motivo ∈ {"sin-cwd","no-existe","fuera-de-raiz"}

def read_last_cwd(jsonl: Path, max_bytes: int = 262_144) -> str | None
def find_repo_root(path: Path, roots: Sequence[Path]) -> Path
def scan_recent(projects_dir: Path, hours: float, roots: Sequence[Path], now: datetime | None = None) -> ScanResult
```

Reglas:
- `read_last_cwd`: lee solo los últimos `max_bytes` (seek); si no empezó en el byte 0, descarta la primera línea
  (puede estar cortada). Recorre las líneas de la última a la primera; ignora JSON inválido y lo que no sea `dict`;
  devuelve el primer `cwd` que sea `str` no vacío. Decodifica con `errors="replace"`. Archivo ilegible → `None`.
- `scan_recent`: `now` por defecto `datetime.now(UTC)`; `cutoff = now - timedelta(hours=hours)`.
  Si `projects_dir` no existe → `ScanResult([], [])`. Por cada subcarpeta directa, toma los `*.jsonl` **de primer nivel**
  con `mtime >= cutoff` y elige el de `mtime` mayor. `cwd = read_last_cwd(...)`:
  - `None` → `skipped (str(jsonl), "sin-cwd")`;
  - `validate_project_path(cwd, roots)` lanza `PathNotAllowed`: si `Path(cwd).expanduser()` no existe → `"no-existe"`,
    si existe → `"fuera-de-raiz"` (con `str(cwd)`).
  - válido → `find_repo_root(...)`; deduplicar por ruta quedándose con el `last_activity` mayor.
- `find_repo_root`: desde `path.resolve()` sube mientras el directorio esté estrictamente dentro de la raíz que lo
  contiene; devuelve el primero que tenga `.git` (archivo o carpeta). Si no hay, devuelve `path.resolve()`.

Test completo (`tests/test_session_scanner.py`), escrito primero:

```python
from datetime import timedelta

from helpers import NOW, write_jsonl

from xeon_rc.session_scanner import find_repo_root, read_last_cwd, scan_recent


def test_read_last_cwd_takes_last_record_with_cwd(tmp_path):
    f = tmp_path / "s.jsonl"
    write_jsonl(f, [{"type": "user", "cwd": "/a"}, {"type": "assistant", "cwd": "/b"}, {"type": "summary"}, "{roto"], 0)
    assert read_last_cwd(f) == "/b"


def test_read_last_cwd_none_when_absent(tmp_path):
    f = tmp_path / "s.jsonl"
    write_jsonl(f, [{"type": "summary"}, {"cwd": 5}, {"cwd": ""}, [1, 2]], 0)
    assert read_last_cwd(f) is None


def test_read_last_cwd_missing_file(tmp_path):
    assert read_last_cwd(tmp_path / "no.jsonl") is None


def test_read_last_cwd_tail_window_ignores_partial_first_line(tmp_path):
    f = tmp_path / "s.jsonl"
    write_jsonl(f, [{"type": "user", "cwd": "/viejo", "pad": "x" * 5000}, {"type": "assistant", "cwd": "/nuevo"}], 0)
    assert read_last_cwd(f, max_bytes=200) == "/nuevo"


def test_read_last_cwd_tail_cut_inside_record_with_cwd(tmp_path):
    f = tmp_path / "s.jsonl"
    write_jsonl(f, [{"type": "assistant", "cwd": "/unico", "pad": "x" * 5000}], 0)
    assert read_last_cwd(f, max_bytes=100) is None


def test_scan_uses_cwd_not_encoded_dirname(tmp_path, roots):
    proj = roots[0] / "hefesto-scaffold"
    proj.mkdir()
    write_jsonl(tmp_path / "projects" / "-x-Dev-personal-hefesto-scaffold" / "u1.jsonl", [{"cwd": str(proj)}], 2)
    res = scan_recent(tmp_path / "projects", 12, roots, now=NOW)
    assert [p.path for p in res.projects] == [proj.resolve()]
    assert res.projects[0].last_activity == NOW - timedelta(hours=2)
    assert res.skipped == []


def test_scan_filters_by_window_and_picks_newest_jsonl(tmp_path, roots):
    a = roots[0] / "a"
    a.mkdir()
    b = roots[1] / "b"
    b.mkdir()
    write_jsonl(tmp_path / "projects" / "pa" / "old.jsonl", [{"cwd": str(b)}], 30)
    write_jsonl(tmp_path / "projects" / "pa" / "new.jsonl", [{"cwd": str(a)}], 1)
    write_jsonl(tmp_path / "projects" / "pb" / "x.jsonl", [{"cwd": str(b)}], 13)
    res = scan_recent(tmp_path / "projects", 12, roots, now=NOW)
    assert [p.path for p in res.projects] == [a.resolve()]


def test_scan_ignores_subagent_jsonl(tmp_path, roots):
    a = roots[0] / "a"
    a.mkdir()
    write_jsonl(tmp_path / "projects" / "pa" / "uuid" / "subagents" / "agent-1.jsonl", [{"cwd": str(a)}], 1)
    assert scan_recent(tmp_path / "projects", 12, roots, now=NOW).projects == []


def test_scan_reports_skipped_reasons(tmp_path, roots):
    outside = tmp_path / "fuera"
    outside.mkdir()
    write_jsonl(tmp_path / "projects" / "p1" / "s.jsonl", [{"cwd": str(outside)}], 1)
    write_jsonl(tmp_path / "projects" / "p2" / "s.jsonl", [{"cwd": str(roots[0] / "borrado")}], 1)
    write_jsonl(tmp_path / "projects" / "p3" / "s.jsonl", [{"type": "summary"}], 1)
    write_jsonl(tmp_path / "projects" / "p4" / "s.jsonl", [{"cwd": str(roots[0] / ".." / "muni")}], 1)
    res = scan_recent(tmp_path / "projects", 12, roots, now=NOW)
    assert sorted(r for _, r in res.skipped) == ["fuera-de-raiz", "fuera-de-raiz", "no-existe", "sin-cwd"]
    assert res.projects == []


def test_scan_normalizes_subdir_to_repo_root_and_dedups(tmp_path, roots):
    repo = roots[0] / "calify"
    (repo / ".git").mkdir(parents=True)
    (repo / "app" / "Http").mkdir(parents=True)
    write_jsonl(tmp_path / "projects" / "p1" / "s.jsonl", [{"cwd": str(repo / "app" / "Http")}], 3)
    write_jsonl(tmp_path / "projects" / "p2" / "s.jsonl", [{"cwd": str(repo)}], 1)
    res = scan_recent(tmp_path / "projects", 12, roots, now=NOW)
    assert [p.path for p in res.projects] == [repo.resolve()]
    assert res.projects[0].last_activity == NOW - timedelta(hours=1)


def test_find_repo_root_stops_before_root(roots):
    (roots[0] / ".git").mkdir()  # la raíz misma nunca es un proyecto
    d = roots[0] / "suelto" / "sub"
    d.mkdir(parents=True)
    assert find_repo_root(d, roots) == d.resolve()


def test_worktree_git_file_counts_as_repo(roots):
    wt = roots[0] / "wt-x"
    wt.mkdir()
    (wt / ".git").write_text("gitdir: /otra/parte\n")
    (wt / "src").mkdir()
    assert find_repo_root(wt / "src", roots) == wt.resolve()


def test_scan_sorted_desc(tmp_path, roots):
    a = roots[0] / "a"
    a.mkdir()
    b = roots[1] / "b"
    b.mkdir()
    write_jsonl(tmp_path / "projects" / "pa" / "s.jsonl", [{"cwd": str(a)}], 5)
    write_jsonl(tmp_path / "projects" / "pb" / "s.jsonl", [{"cwd": str(b)}], 1)
    res = scan_recent(tmp_path / "projects", 12, roots, now=NOW)
    assert [p.path for p in res.projects] == [b.resolve(), a.resolve()]


def test_scan_missing_projects_dir(tmp_path, roots):
    res = scan_recent(tmp_path / "nada", 12, roots, now=NOW)
    assert res.projects == [] and res.skipped == []
```

Verificación: `uv run pytest -q tests/test_session_scanner.py` → todo verde.

## Tarea 2 — `xeon_rc.procinfo`

Archivo: `src/xeon_rc/procinfo.py`. Contrato exacto (todas con `proc: Path = Path("/proc")` inyectable, sin excepciones
hacia afuera: un proceso que desaparece o un archivo ilegible cuenta como 0 / `None`):

```python
def mem_info(proc: Path = Path("/proc")) -> tuple[int, int]               # (MemAvailable, MemTotal) en bytes; (0, 0) si no se lee
def tree_rss_bytes(pid: int, proc: Path = Path("/proc")) -> int          # VmRSS de pid + todos sus descendientes (vía PPid)
def process_start_epoch(pid: int, proc: Path = Path("/proc"), clk_tck: int | None = None) -> float | None
    # btime de proc/stat + starttime (campo 22 de proc/<pid>/stat) / clk_tck; clk_tck por defecto os.sysconf("SC_CLK_TCK")
```

`process_start_epoch` parte la línea por el **último** `)` (el `comm` puede tener espacios o paréntesis).

Test completo (`tests/test_procinfo.py`), escrito primero:

```python
from xeon_rc.procinfo import mem_info, process_start_epoch, tree_rss_bytes


def test_mem_info(tmp_path):
    (tmp_path / "meminfo").write_text("MemTotal:       32000000 kB\nMemFree: 1000 kB\nMemAvailable:   20480000 kB\n")
    assert mem_info(tmp_path) == (20480000 * 1024, 32000000 * 1024)


def test_mem_info_missing(tmp_path):
    assert mem_info(tmp_path) == (0, 0)


def _proc(root, pid, ppid, rss_kb=None):
    d = root / str(pid)
    d.mkdir()
    rss = f"VmRSS:\t{rss_kb} kB\n" if rss_kb is not None else ""
    (d / "status").write_text(f"Name:\tx\nPPid:\t{ppid}\n{rss}")


def test_tree_rss_sums_descendants_only(tmp_path):
    _proc(tmp_path, 10, 1, 100)
    _proc(tmp_path, 11, 10, 200)
    _proc(tmp_path, 12, 11, 300)
    _proc(tmp_path, 13, 10)          # hilo/kernel sin VmRSS
    _proc(tmp_path, 20, 1, 999)
    (tmp_path / "self").mkdir()
    assert tree_rss_bytes(10, tmp_path) == 600 * 1024


def test_tree_rss_missing_pid(tmp_path):
    assert tree_rss_bytes(77, tmp_path) == 0


def test_process_start(tmp_path):
    (tmp_path / "stat").write_text("cpu 1 2 3\nbtime 1763800000\n")
    d = tmp_path / "42"
    d.mkdir()
    fields = ["42", "(claude (rc) x)", "S"] + ["0"] * 18 + ["500", "0", "0"]
    (d / "stat").write_text(" ".join(fields) + "\n")
    assert process_start_epoch(42, tmp_path, clk_tck=100) == 1763800000 + 5.0


def test_process_start_missing(tmp_path):
    assert process_start_epoch(42, tmp_path, clk_tck=100) is None
```

Verificación: `uv run pytest -q tests/test_procinfo.py` → todo verde.

## Criterios de aceptación

- `uv run pytest -q` (suite completa, incluida la de `rc-base`) verde; `uv run ruff check .` limpio.
- Sin `shell=True`, `subprocess` ni red en estos módulos.
- Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA. Sin push.
- `verificar.sh` para tareas 1, 2 y `final` (suite + ruff + escáneres si existen; si no, registrar que no están).

## Fuera de alcance

- tmux, pane, service, CLI, bot y despliegue. No tocar `config.py`, `paths.py` ni `tests/helpers.py`.

PLAN_LISTO
