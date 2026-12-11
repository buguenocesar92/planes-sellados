# po-auditoria-1 — Correcciones de la auditoría del diff 3d92d22..4014a54 (M-1, B-1, B-2, B-3, I-1)

Rama `bugfix/po-auditoria-1` desde `4014a54`. Cinco hallazgos de una auditoría de seguridad sobre `revisar --base/--todo`, el hook y el git neutralizado. Cada tarea: test rojo → mínimo → verde → `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA).

Ruta de verificación: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; cada tarea registra el rojo y el verde con `bash $S/verificar.sh po-auditoria-1 <N> [--rojo] '<comando>'`.

## Diagnóstico

Reproducido en el árbol actual (`4014a54`) con repos temporales y con los tests de este plan cargados en memoria (antes del arreglo: 13 rojos por la causa esperada; con el prototipo del arquitecto aplicado en memoria: 611 verdes, y los 3 rojos que quedaron son los que el plan cambia a propósito: el prefijo de argv en `test_git.py:84-88` y dos tests de CLI que corren en un subproceso con el código sin parchear; la CLI parcheada se comprobó en proceso: `rc=1`, `['src/nuevo.py']`, 1 hallazgo; con `core.worktree=/`: `rc=2`, stdout vacío, `error: fuera_de_raiz`).

- **M-1 (media)** — `src/patron_oportuno/revision.py:412` crea `_Git(..., str(raiz_real), ...)`: todas las órdenes corren con `-C raiz_real`. `revision.py:427-428` calcula el pathspec como `relpath(destino, top)` (relativo al **top**). `_lista_arbol` (`revision.py:310`, `ls-tree --full-tree`) lo interpreta relativo al top y devuelve nombres del top, pero `_lista_cambios` (`revision.py:334`, `ls-files`) interpreta el pathspec relativo al **cwd** y devuelve nombres relativos al cwd. Con `--raiz` en un subdirectorio, `pkg/src/nuevo.py` no aparece: pathspec `pkg` desde `pkg/` no casa y, aunque casara, el nombre `src/nuevo.py` no pasa `is_relative_to("pkg")` en `revision.py:434`. Reproducido: `revisar_base(r/"pkg", ".", "HEAD")` → `[]`, 0 hallazgos, tanto no preparado como preparado; con `revisar_base(r, "pkg", "HEAD")` → `['pkg/src/nuevo.py']`, 1 hallazgo. El test existente `tests/test_revision_base.py:124` no lo ve porque solo usa archivos modificados (que llegan por `ls-tree`).
- **B-1 (baja)** — `src/patron_oportuno/flanco.py:390-420` (`info_git`) confía en `rev-parse --show-toplevel`, que respeta `core.worktree` del `.git/config` del repo. Reproducido: con `core.worktree=/`, `info_git` devuelve `top='/'` y `revisar_base` sale con 0 hallazgos y exit 0 sobre un archivo cambiado; con `core.worktree=<otro dir>`, `top=<otro dir>` y `ErrorUso('git_error')`. Consumidores que confían en ese top: `revision.py:425-431` (pathspec, `raiz_top = raiz_real.relative_to(top)` en `:431`, que lanzaría `ValueError` sin capturar si un top no contiene a la raíz y git no fallara antes), `hook.py:197` (`rel` relativo a `/` → ruta absoluta en el diagnóstico), `hook.py:205` (`leer_fuente` confinado a `/`), `hook.py:231` (clave de estado por top) y `cli.py:138-140` (silencio por top).
- **B-2 (baja)** — `revision.py:127`: `recorrer` lista por **ruta** (`os.scandir(actual)` con `actual.is_dir()`, que sigue enlaces). Si entre listar el padre y listar el hijo se cambia el directorio hijo por un enlace, se listan nombres de fuera de la raíz. Reproducido con un `os.scandir` espía que cambia `raiz/src` por un enlace a `fuera/` tras la primera llamada: `revisar_todo` informa `src/secreto.py` (el contenido no se lee porque `leer_fuente` está confinado, pero el nombre se filtra).
- **B-3 (baja)** — `revision.py:451-452`: `os.path.islink` y luego `os.readlink` sin manejar `OSError`. Una carrera (el enlace desaparece entre ambos) aborta con traceback. Reproducido: `FileNotFoundError: [Errno 2] carrera`.
- **I-1 (defensa en profundidad)** — `flanco.py:345` pasa `-c protocol.allow=never`, pero `protocol.<x>.allow` del config del repo tiene prioridad sobre `protocol.allow`. Los `-c` de la línea de órdenes ganan a cualquier config de repo, así que hay que bloquear cada protocolo con nombre. Reproducido: con `protocol.ext.allow=always` en el repo, `git config --get protocol.ext.allow` vía `correr_git` devuelve `always`. El argv exacto lo fija `tests/test_git.py:84-88`.
- **I-2 (informativo)** — `revision.py:72-77` (`ruta_visible`) deja pasar prosa de hasta `MAX_RUTA=300` caracteres con espacios. No se cambia (ver Fuera de alcance).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son cinco correcciones locales (cambiar el directorio de un objeto existente, un predicado de coherencia, recorrer por descriptor, un `try/except` y opciones de argv). No hay variación de comportamiento que aislar ni jerarquía que crear. `_Git` ya concentra la ejecución de git y basta con fijar su `top`; meter Strategy o Template Method añadiría ceremonia sin beneficio (misma conclusión que el docstring de `revision.py:3-6`).

## Decisión B-1 (elegida y justificada)

Opciones evaluadas:
1. *Comprobar que `top` contenga a la raíz/archivo*: **no basta**. `core.worktree=/` contiene cualquier ruta y pasa el control.
2. *Pasar `-c core.worktree=` o `--work-tree` explícito*: obliga a saber de antemano cuál es el work tree (justo lo que se intenta averiguar). Además rompe los submódulos modernos, cuyo `.git/modules/<x>/config` fija `core.worktree` de forma legítima (comprobado: `git submodule add` lo escribe).
3. **Elegida — coherencia con el `.git` descubierto, puramente en el sistema de archivos**: `worktree_coherente(directorio, top)` sube desde `realpath(directorio)` hasta el primer ancestro que contenga una entrada `.git` (directorio o archivo, `os.path.lexists`) y exige que ese ancestro sea exactamente `top` (ya en `realpath`). Si no hay `.git` o no coincide, `info_git` devuelve `(None, "worktree_ajeno")`.

Por qué es la más simple y robusta:
- Un único punto (`info_git`) protege a todos los consumidores: `revisar` (pasa a `ErrorUso("fuera_de_raiz")`), el hook (`omitido`/`fuera_de_raiz`) y `cli silenciar` (`cli.py:138-140`, que ya sale con 2 si `info is None`).
- No añade ninguna llamada a git, así que el argv de `test_argv_y_entorno_neutralizados` no cambia por esta tarea y no hay timeouts nuevos.
- Falla cerrado. Acepta los casos legítimos, que tienen test: repo normal (`top/.git` es un directorio), worktree enlazado (`top/.git` es un archivo) y submódulo moderno (`top/.git` es un archivo y `core.worktree` está en `modules/`, apuntando a ese mismo directorio).
- Rechaza `core.worktree=/` (el `.git` más cercano es el del repo, no `/`) y `core.worktree=<otro>`.

Además, en `revisar_base` queda una guarda de contención explícita (`raiz_real` y `destino` bajo `top`) antes de `relative_to`. Así el `ValueError` de `revision.py:431` no puede escaparse aunque `info_git` cambie mañana.

Costo aceptado: un `.git` inválido intermedio (un directorio `.git` vacío dentro del repo, que git salta) hace que se rechace en vez de analizar. Es fail-closed y se documenta en el docstring.

## Tarea 1 — M-1: las órdenes git de `revisar --base` corren desde el top

**Archivos:** `src/patron_oportuno/revision.py`, `tests/test_revision_base.py`, `tests/test_cli_revisar_arbol.py`.

**Especificación:** en `revisar_base`, justo después de `top = Path(info.top)` (`revision.py:425`) y antes de `_resolver_ref`, fijar `g.top = str(top)`. Desde ahí, `rev-parse --verify`, `ls-tree` y `ls-files` corren con `-C top`, y el pathspec `relpath(destino, top)` y los nombres devueltos quedan en un solo marco (el top). No cambiar `_lista_arbol` ni `_lista_cambios`. `info_git` sigue recibiendo `str(raiz_real)`.

**Tests de aceptación** — añadir al final de `tests/test_revision_base.py` (usa `hacer_repo` de `tests/conftest.py`, `git_t` de `tests/ayudas.py` y `por_ruta`/`estados`/`PY_*` del propio archivo):

```python
def test_raiz_en_subdirectorio_ve_archivos_nuevos_no_rastreados(hacer_repo):
    r = hacer_repo({"pkg/src/a.py": PY_CORTO, "fuera/b.py": PY_CORTO})
    (r / "pkg/src/nuevo.py").write_bytes(PY_CINCO)
    (r / "fuera/nuevo.py").write_bytes(PY_CINCO)
    informe = revisar_base(r / "pkg", Path("."), "HEAD")
    assert sorted(por_ruta(informe)) == ["src/nuevo.py"]
    assert por_ruta(informe)["src/nuevo.py"]["base"] == "cero"
    assert estados(por_ruta(informe)["src/nuevo.py"]) == ["nuevo"]
    assert informe["hallazgos"] == 1


def test_raiz_en_subdirectorio_ve_archivos_nuevos_preparados(hacer_repo):
    r = hacer_repo({"pkg/src/a.py": PY_CORTO})
    (r / "pkg/src/nuevo.py").write_bytes(PY_CINCO)
    git_t(r, "add", "pkg/src/nuevo.py")
    for ruta in (Path("."), Path("src")):
        informe = revisar_base(r / "pkg", ruta, "HEAD")
        assert sorted(por_ruta(informe)) == ["src/nuevo.py"], ruta
        assert informe["hallazgos"] == 1, ruta


def test_ordenes_git_tras_info_corren_en_el_top(hacer_repo, monkeypatch):
    import os

    from patron_oportuno import revision

    r = hacer_repo({"pkg/src/a.py": PY_CUATRO})
    (r / "pkg/src/a.py").write_bytes(PY_CINCO)
    directorios = []
    real = revision.correr_git_acotado

    def espia(git, directorio, *args, **kw):
        directorios.append(str(directorio))
        return real(git, directorio, *args, **kw)

    monkeypatch.setattr(revision, "correr_git_acotado", espia)
    informe = revisar_base(r / "pkg", Path("."), "HEAD")
    assert sorted(por_ruta(informe)) == ["src/a.py"]
    assert directorios and set(directorios) == {os.path.realpath(r)}
```

En `tests/test_cli_revisar_arbol.py`, añadir `from ayudas import git_t` en el bloque de imports (después de `import pytest`) y al final:

```python
def test_base_con_raiz_en_subdirectorio_ve_archivos_nuevos(hacer_repo):
    r = hacer_repo({"pkg/src/a.py": PY_CORTO})
    (r / "pkg/src/nuevo.py").write_bytes(PY_CINCO)
    p = correr("revisar", "--base", "HEAD", "--json", "--raiz", str(r / "pkg"), cwd=r / "pkg")
    assert p.returncode == 1, p.stderr
    d = json.loads(p.stdout)
    assert [a["ruta"] for a in d["archivos"]] == ["src/nuevo.py"]
    assert d["hallazgos"] == 1
    git_t(r, "add", "pkg/src/nuevo.py")
    p = correr("revisar", "--base", "HEAD", "--json", "--raiz", str(r / "pkg"), cwd=r / "pkg")
    assert p.returncode == 1, p.stderr
    assert json.loads(p.stdout)["hallazgos"] == 1
```

Rojo observado (sin el arreglo): los cuatro fallan con `AssertionError` (lista vacía y `returncode == 0`).

**Verificación:**
```
bash $S/verificar.sh po-auditoria-1 1 --rojo '.venv/bin/pytest -q tests/test_revision_base.py tests/test_cli_revisar_arbol.py -k "subdirectorio_ve or ordenes_git"'
bash $S/verificar.sh po-auditoria-1 1 '.venv/bin/pytest -q tests/test_revision_base.py tests/test_cli_revisar_arbol.py'
```

## Tarea 2 — B-1: `core.worktree` hostil no redefine la raíz

**Archivos:** `src/patron_oportuno/flanco.py`, `src/patron_oportuno/revision.py`, `src/patron_oportuno/hook.py`, `tests/test_git.py`, `tests/test_revision_base.py`, `tests/test_hook.py`, `tests/test_cli_revisar_arbol.py`.

**Especificación:**

1. `flanco.py`, antes de `info_git`:
   ```python
   def worktree_coherente(directorio, top):
       """El top de git debe ser el directorio del .git mas cercano: core.worktree no lo redefine.

       Falla cerrado: sin .git, o con un .git intermedio que git ignoraria, se rechaza.
       """
       actual = os.path.realpath(directorio)
       while True:
           if os.path.lexists(os.path.join(actual, ".git")):
               return actual == top
           padre = os.path.dirname(actual)
           if padre == actual:
               return False
           actual = padre
   ```
2. `info_git` (`flanco.py:390-420`):
   - En la rama rápida, tras `info = _info_de_salida(...)` y `if info is None: return None, None`, añadir `if not worktree_coherente(directorio, info.top): return None, "worktree_ajeno"`.
   - En la rama de HEAD sin nacer (`flanco.py:420`), sustituir `return InfoGit(os.path.realpath(top), "", nombre), None` por `top = os.path.realpath(top)`, la misma comprobación y `return InfoGit(top, "", nombre), None`.
   - No añadir llamadas a git.
3. `revision.py`, en `revisar_base`:
   - En `if info is None:` (`:419`), primero `if evento == "worktree_ajeno": raise ErrorUso("fuera_de_raiz")`; después, lo existente (`git_timeout` / `sin_git`).
   - Tras `top = Path(info.top)` y **antes** de `g.top = str(top)` (Tarea 1): `if not raiz_real.is_relative_to(top) or not destino.is_relative_to(top): raise ErrorUso("fuera_de_raiz")`. Con esto el `relative_to` de `:431` ya no puede lanzar `ValueError`.
4. `hook.py:194-196`: si `info is None` y `evento == "worktree_ajeno"`, `anotar("omitido", motivo="fuera_de_raiz")`; si no, `anotar(evento or "sin_git")`; en ambos casos `return ""`. No añadir `worktree_ajeno` a `estado.EVENTOS` (nunca se registra como evento).
5. No tocar `cli.py`: `cli.py:138-140` ya devuelve 2 con `info is None`.

**Tests de aceptación** — al final de `tests/test_git.py`:

```python
def test_info_git_rechaza_core_worktree_ajeno(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CINCO})
    git_t(r, "config", "core.worktree", "/")
    assert info_git(str(r / "src")) == (None, "worktree_ajeno")
    otro = tmp_path / "otro"
    otro.mkdir()
    git_t(r, "config", "core.worktree", str(otro))
    assert info_git(str(r)) == (None, "worktree_ajeno")


def test_info_git_rechaza_core_worktree_ajeno_sin_head(hacer_repo):
    r = hacer_repo()
    git_t(r, "config", "core.worktree", "/")
    assert info_git(str(r)) == (None, "worktree_ajeno")


def test_info_git_acepta_worktree_enlazado_y_submodulo(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CINCO})
    enlazado = tmp_path / "enlazado"
    git_t(r, "worktree", "add", "-q", "--detach", str(enlazado))
    info, evento = info_git(str(enlazado / "src"))
    assert evento is None and info.top == os.path.realpath(enlazado)
    sub = hacer_repo({"x.py": b"x = 1\n"}, nombre="sub")
    git_t(r, "-c", "protocol.file.allow=always", "submodule", "add", "-q", str(sub), "vendor/sub")
    assert git_t(r / "vendor/sub", "config", "--get", "core.worktree").strip()
    info, evento = info_git(str(r / "vendor/sub"))
    assert evento is None and info.top == os.path.realpath(r / "vendor/sub")
```

Al final de `tests/test_revision_base.py`:

```python
def test_core_worktree_hostil_es_error_de_uso(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    git_t(r, "config", "core.worktree", "/")
    with pytest.raises(ErrorUso, match="fuera_de_raiz"):
        revisar_base(r, Path("."), "HEAD")
    otro = tmp_path / "otro"
    otro.mkdir()
    git_t(r, "config", "core.worktree", str(otro))
    with pytest.raises(ErrorUso, match="fuera_de_raiz"):
        revisar_base(r, Path("."), "HEAD")


def test_top_que_no_contiene_la_raiz_es_error_de_uso(hacer_repo, tmp_path: Path, monkeypatch):
    from patron_oportuno import revision
    from patron_oportuno.flanco import InfoGit

    r = repo_con_cambio(hacer_repo)
    otro = tmp_path / "otro"
    otro.mkdir()
    monkeypatch.setattr(revision, "info_git",
                        lambda *a, **k: (InfoGit(str(otro), "0" * 40, "refs/heads/main"), None))
    with pytest.raises(ErrorUso, match="fuera_de_raiz"):
        revisar_base(r, Path("."), "HEAD")
```

Al final de `tests/test_hook.py`:

```python
def test_core_worktree_hostil_no_redefine_la_raiz(hacer_repo, hook):
    r = preparar(hacer_repo, CUATRO, CINCO)
    git_t(r, "config", "core.worktree", "/")
    assert hook(entrada(r / "src/A.php")) == ""
    assert [(e["evento"], e["motivo"]) for e in hook.eventos()] == [("omitido", "fuera_de_raiz")]
    assert not hook.dir_estado.exists()
```

Al final de `tests/test_cli_revisar_arbol.py`:

```python
def test_base_con_core_worktree_hostil_sale_2(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    git_t(r, "config", "core.worktree", "/")
    p = correr("revisar", "--base", "HEAD", "--json", "--raiz", str(r), cwd=r)
    assert p.returncode == 2
    assert p.stdout == ""
    assert "fuera_de_raiz" in p.stderr
```

Rojo observado: los dos `info_git_rechaza_*` con `AssertionError`. `core_worktree_hostil_es_error_de_uso` con `DID NOT RAISE`. `top_que_no_contiene_la_raiz` con `'git_error'` en vez de `fuera_de_raiz`. El del hook con `AssertionError` (hoy avisa con top `/`) y el de CLI con `returncode` 0. `test_info_git_acepta_worktree_enlazado_y_submodulo` ya pasa hoy: es la guarda contra falsos rechazos y debe seguir verde.

**Verificación:**
```
bash $S/verificar.sh po-auditoria-1 2 --rojo '.venv/bin/pytest -q tests/test_git.py tests/test_revision_base.py tests/test_hook.py tests/test_cli_revisar_arbol.py -k "worktree or top_que_no"'
bash $S/verificar.sh po-auditoria-1 2 '.venv/bin/pytest -q tests/test_git.py tests/test_revision_base.py tests/test_hook.py tests/test_hook_modos.py tests/test_cli_revisar_arbol.py tests/test_silencio.py tests/test_fusion_final.py'
```

## Tarea 3 — B-2: `recorrer` por descriptores, sin seguir enlaces en ningún componente

**Archivos:** `src/patron_oportuno/revision.py`, `tests/test_revision_todo.py`.

**Especificación:** se mantiene la rama `destino.is_file()` de `recorrer` (`revision.py:115-120`) y se reemplaza el recorrido de directorios (`revision.py:121-159`). Antes de `recorrer`:

```python
FLAGS_DIR = os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW | os.O_CLOEXEC


def _abrir_dir(fd_raiz, partes):
    """Abre raiz/partes sin seguir enlaces en ningun componente; None si algo cambio."""
    fd = os.dup(fd_raiz)
    try:
        for parte in partes:
            siguiente = os.open(parte, FLAGS_DIR, dir_fd=fd)
            os.close(fd)
            fd = siguiente
    except OSError:
        os.close(fd)
        return None
    return fd
```

Cuerpo nuevo del recorrido (sustituye desde `vistos = 0` hasta el `return` final):

```python
    try:
        fd_raiz = os.open(destino, FLAGS_DIR)
    except OSError:
        return candidatos, False
    base_rel = destino.relative_to(raiz_real)
    vistos = 0
    cortado = False
    pendientes = [()]
    try:
        while pendientes:
            partes = pendientes.pop()
            fd = _abrir_dir(fd_raiz, partes)
            if fd is None:
                continue
            try:
                with os.scandir(fd) as iterador:
                    entradas = list(iterador)
            except OSError:
                entradas = []
            finally:
                os.close(fd)
            entradas.sort(key=lambda entrada: os.fsencode(entrada.name))
            for entrada in entradas:
                vistos += 1
                if vistos > tope:
                    cortado = True
                    pendientes.clear()
                    break
                rel = base_rel.joinpath(*partes, entrada.name)
                if entrada.is_dir(follow_symlinks=False):
                    if entrada.name not in DIRECTORIOS_EXCLUIDOS:
                        pendientes.append((*partes, entrada.name))
                    continue
                if rel.suffix.lower() not in EXTENSIONES or excluida(rel):
                    continue
                motivo = None
                if entrada.is_symlink():
                    motivo = "enlace"
                elif not entrada.is_file(follow_symlinks=False):
                    continue
                elif not nombre_valido(rel):
                    motivo = "nombre_invalido"
                candidatos.append((rel, motivo))
            if cortado:
                break
    finally:
        os.close(fd_raiz)
    candidatos.sort(key=lambda candidato: os.fsencode(str(candidato[0])))
    return candidatos, cortado
```

Razones del diseño:
- Cada directorio se reabre desde `fd_raiz` componente a componente con `O_NOFOLLOW`, así que un componente cambiado por un enlace da `ELOOP`/`ENOTDIR` y se salta.
- Solo hay como máximo dos descriptores abiertos a la vez además de `fd_raiz` (nada de un fd por directorio pendiente, que agotaría `RLIMIT_NOFILE` en árboles anchos).
- `os.scandir(fd)` duplica el fd internamente, así que cerrar el nuestro en `finally` es correcto.
- Semántica conservada: orden, exclusiones, `MAX_RECORRIDO`, `omitido: enlace` para archivos enlace y rutas relativas a `raiz_real`.

**Tests de aceptación** — al final de `tests/test_revision_todo.py` (ya importa `os`, `revision`, `escribir`, `rutas` y `PY_*`):

```python
class _ListaFija:
    """Imita al iterador de os.scandir sobre una lista ya leída."""

    def __init__(self, entradas):
        self.entradas = entradas

    def __iter__(self):
        return iter(self.entradas)

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        return False

    def close(self):
        pass


def test_directorio_cambiado_por_enlace_durante_el_recorrido_no_filtra_nombres(tmp_path: Path, monkeypatch):
    raiz = tmp_path / "raiz"
    fuera = tmp_path / "fuera"
    escribir(raiz, {"src/ok.py": PY_CORTO})
    escribir(fuera, {"secreto.py": PY_CINCO})
    scandir_real = os.scandir
    llamadas = []

    def scandir_con_carrera(argumento):
        with scandir_real(argumento) as iterador:
            entradas = list(iterador)
        llamadas.append(argumento)
        if len(llamadas) == 1:
            (raiz / "src").rename(raiz / "movido")
            os.symlink(fuera, raiz / "src")
        return _ListaFija(entradas)

    monkeypatch.setattr(revision.os, "scandir", scandir_con_carrera)
    informe = revisar_todo(raiz, Path("."))
    assert llamadas
    assert all("secreto" not in a["ruta"] for a in informe["archivos"])
    assert rutas(informe) == []


def test_recorrer_no_deja_descriptores_abiertos(tmp_path: Path):
    escribir(tmp_path, {f"d{i}/s/x.py": PY_CORTO for i in range(20)})
    antes = len(os.listdir("/proc/self/fd"))
    informe = revisar_todo(tmp_path, Path("."))
    assert len(rutas(informe)) == 20
    assert len(os.listdir("/proc/self/fd")) == antes


def test_recorrer_por_subdirectorio_mantiene_rutas_relativas_a_la_raiz(tmp_path: Path):
    escribir(tmp_path, {"a/b/c/x.py": PY_CINCO, "a/y.py": PY_CORTO, "z.py": PY_CORTO})
    assert rutas(revisar_todo(tmp_path, Path("a"))) == ["a/b/c/x.py", "a/y.py"]
    assert rutas(revisar_todo(tmp_path, Path("a/b"))) == ["a/b/c/x.py"]
```

Rojo observado: el de la carrera falla (`rutas == ['src/secreto.py']`). Los otros dos ya pasan hoy: son guardas de la reescritura y deben seguir verdes.

**Verificación:**
```
bash $S/verificar.sh po-auditoria-1 3 --rojo '.venv/bin/pytest -q tests/test_revision_todo.py -k cambiado_por_enlace'
bash $S/verificar.sh po-auditoria-1 3 '.venv/bin/pytest -q tests/test_revision_todo.py tests/test_cli_revisar_arbol.py tests/test_cli_revisar.py'
```

## Tarea 4 — B-3: `readlink` que falla por carrera sale como `omitido: enlace`

**Archivos:** `src/patron_oportuno/revision.py`, `tests/test_revision_base.py`.

**Especificación:** en `revisar_base` (`revision.py:451-456`):

```python
            if os.path.islink(ruta_actual):
                try:
                    destino_enlace = os.readlink(os.fsencode(ruta_actual))
                except OSError:
                    destino_enlace = None
                if destino_enlace is not None and oid_base and oid_blob(destino_enlace, len(oid_base)) == oid_base:
                    continue
                archivos.append({"ruta": rel, "veredictos": [], "omitido": "enlace"})
                continue
```

**Test de aceptación** — al final de `tests/test_revision_base.py`:

```python
def test_readlink_que_falla_por_carrera_sale_omitido(hacer_repo, monkeypatch):
    import os

    from patron_oportuno import revision

    r = hacer_repo({"src/a.py": PY_CORTO, "src/b.py": PY_CORTO})
    (r / "src/enlace.py").symlink_to("a.py")
    commit(r, "enlace")
    (r / "src/enlace.py").unlink()
    (r / "src/enlace.py").symlink_to("b.py")
    readlink_real = os.readlink

    def readlink_con_carrera(ruta, *a, **k):
        if os.fsencode(ruta).endswith(b"enlace.py"):
            raise FileNotFoundError(2, "carrera")
        return readlink_real(ruta, *a, **k)

    monkeypatch.setattr(revision.os, "readlink", readlink_con_carrera)
    informe = revisar_base(r, Path("."), "HEAD")
    assert por_ruta(informe) == {"src/enlace.py": {"ruta": "src/enlace.py", "veredictos": [], "omitido": "enlace"}}
```

Rojo observado: `FileNotFoundError: [Errno 2] carrera`.

**Verificación:**
```
bash $S/verificar.sh po-auditoria-1 4 --rojo '.venv/bin/pytest -q tests/test_revision_base.py -k readlink_que_falla'
bash $S/verificar.sh po-auditoria-1 4 '.venv/bin/pytest -q tests/test_revision_base.py'
```

## Tarea 5 — I-1: bloquear cada protocolo con nombre en `argv_git`

**Archivos:** `src/patron_oportuno/flanco.py`, `tests/test_git.py`.

**Especificación:** en `flanco.py`, antes de `argv_git`: `PROTOCOLOS_BLOQUEADOS = ("ext", "fd", "file", "git", "http", "https", "ssh")`. En `argv_git`, justo después de `"protocol.allow=never",` y antes de `"--literal-pathspecs"`, insertar `*(opcion for protocolo in PROTOCOLOS_BLOQUEADOS for opcion in ("-c", f"protocol.{protocolo}.allow=never")),`. Se mantiene `protocol.allow=never`, que cubre los protocolos sin nombre propio. Actualizar el docstring: «los -c ganan sobre el config del repo; protocol.<x>.allow del repo anularía protocol.allow».

Actualizar `tests/test_git.py:85-86` (`test_argv_y_entorno_neutralizados`):

```python
    prefijo = ["-c", "core.fsmonitor=false", "-c", "core.hooksPath=/dev/null",
               "-c", "protocol.allow=never",
               "-c", "protocol.ext.allow=never", "-c", "protocol.fd.allow=never",
               "-c", "protocol.file.allow=never", "-c", "protocol.git.allow=never",
               "-c", "protocol.http.allow=never", "-c", "protocol.https.allow=never",
               "-c", "protocol.ssh.allow=never",
               "--literal-pathspecs", "-C", str(tmp_path)]
```

**Test de aceptación** — al final de `tests/test_git.py`:

```python
def test_protocolos_bloqueados_ganan_al_config_del_repo(hacer_repo):
    from patron_oportuno.flanco import correr_git, git_por_defecto

    r = hacer_repo({"src/A.php": CINCO})
    protocolos = ("ext", "fd", "file", "git", "http", "https", "ssh")
    for protocolo in protocolos:
        git_t(r, "config", f"protocol.{protocolo}.allow", "always")
    git_t(r, "config", "protocol.allow", "always")
    for clave in ["protocol.allow", *(f"protocol.{p}.allow" for p in protocolos)]:
        salida = correr_git(git_por_defecto(), str(r), "config", "--get", clave)
        assert (salida.codigo, salida.salida) == (0, b"never\n"), clave
```

Rojo observado: `AssertionError: protocol.ext.allow` (devuelve `always`). Con el arreglo, `test_clon_parcial_sin_red` (`test_git.py:162-177`) sigue verde.

**Verificación:**
```
bash $S/verificar.sh po-auditoria-1 5 --rojo '.venv/bin/pytest -q tests/test_git.py -k "protocolos_bloqueados or argv_y_entorno"'
bash $S/verificar.sh po-auditoria-1 5 '.venv/bin/pytest -q tests/test_git.py tests/test_revision_base.py tests/test_hook.py'
```

## Tarea final

- `bash $S/verificar.sh po-auditoria-1 final 'uv pip install --python .venv -e ".[dev]" && .venv/bin/pytest -q'` → todo verde (prototipo en memoria: 611 verdes más los 2 tests de CLI y el argv actualizado).
- `bash $S/verificar.sh po-auditoria-1 final '.venv/bin/ruff check src/patron_oportuno/flanco.py src/patron_oportuno/revision.py src/patron_oportuno/hook.py tests/test_git.py tests/test_revision_base.py tests/test_revision_todo.py tests/test_hook.py tests/test_cli_revisar_arbol.py'` → sin errores.
- `bash $S/verificar.sh po-auditoria-1 final 'red-team-fuzzer --base 4014a54 .'` → salida 0 (salida 1 = hallazgo alto: se corrige).
- `bash $S/verificar.sh po-auditoria-1 final 'universal-pattern-detector --with-semgrep --base 4014a54 .'` → salida 0.
- Comprobar que el diff no toca nada fuera de los archivos listados: `git diff --stat 4014a54..HEAD -- . ':!.superpowers'`.

## Fuera de alcance

- **I-2**: `revision.ruta_visible` (`revision.py:72-77`) deja pasar nombres de archivo con espacios y prosa de hasta 300 caracteres. No se cambia el formato: hay tests que dependen de él (`test_ruta_visible_reemplaza_y_trunca`, `test_ruta_larga_se_mide_y_sale_truncada`, `test_nombres_hostiles_en_base`). Muestra lo mismo que `ls` sobre el árbol del usuario: los caracteres de control, bidi y de ancho cero ya se sustituyen por `?`, y el riesgo residual (un nombre que parece instrucción) es igual al de listar el directorio.
- Carrera en los ancestros de `--raiz` o del propio `destino` (entre `resolver_destino` y `os.open(destino, O_NOFOLLOW)`, que solo protege el último componente): la raíz la elige y la controla el usuario local. Mismo criterio que `seguro.leer_crudo`.
- Soportar `core.worktree` o `--work-tree` legítimos que no coincidan con el `.git` más cercano (repos con git-dir separado): se rechazan a propósito (fail-closed). Los submódulos modernos y los worktrees enlazados sí se aceptan y tienen test.
- `GIT_NO_LAZY_FETCH` y el resto de `entorno_git()`, `--literal-pathspecs`, la lectura confinada de `seguro.py`, `linea_base` y su `ls-tree` (`flanco.py:457`, que ya corre en `info.top`).
- Nuevo evento `worktree_ajeno` en `estado.EVENTOS` o en el diagnóstico (se registra como `omitido`/`fuera_de_raiz`).
- `cli.py`: no se modifica (el silencio ya sale con 2 cuando `info_git` devuelve `None`).
- Cambios a `reglas.py`, a los extractores, al corpus o a `docs/medicion/`.

PLAN_LISTO
