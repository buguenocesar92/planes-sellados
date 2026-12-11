# Plan po-fusion-final — fusionar Python y hook en la integración y enrutar el hook por lenguaje

Rama `feature/po-integracion` (base `afab901`: revisar, predictor, TypeScript, `lenguajes.py`, calibración de Extract Method). Hay que fusionar dos ramas aprobadas por separado: `feature/po-extractor-python` (`21e8a75`) y `feature/po-hook-flanco` (`f4203cf`).

## Diagnóstico

- Verificado con `git merge-tree --write-tree --name-only` el 21-nov: `git merge --no-ff feature/po-extractor-python` choca en `pyproject.toml:11-13` (dependencias: la rama trae `tree-sitter-python==0.25.0`, la integración `tree-sitter-typescript==0.23.2`), `src/patron_oportuno/cli.py:5-8` (la rama Python agrega `_EXTRACTORES = {".py": python.extraer}` y una variable local `extraer`, que la integración ya reemplazó por `lenguajes.extractor_para`) y `tests/test_cli.py:39` (dos tests nuevos de cada lado).
- `git merge --no-ff feature/po-hook-flanco` choca en `src/patron_oportuno/cli.py` (la rama del hook agrega los subcomandos `hook` y `diagnostico` sobre una base sin `revisar`).
- El hook es solo PHP: `src/patron_oportuno/hook.py:42` (`EXTENSIONES = frozenset({".php"})`), `hook.py:178-181` y `src/patron_oportuno/flanco.py:475-478` importan `php.extraer` cuando no se inyecta `extraer`; `hook.py:69` excluye solo `Test.php` y `.blade.php`.
- `src/patron_oportuno/lenguajes.py:5` importa `php` y `typescript` al cargarse, es decir, `tree_sitter` y dos gramáticas. El hook exige no cargar `tree_sitter` para rutas que no mide (`tests/test_hook.py::test_caso27_28_modulos_cargados`), así que `lenguajes` debe importar cada extractor recién cuando se pide.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión; la elección de extractor sigue siendo un diccionario por sufijo que ya existe (`lenguajes.py`).

## Tarea 1 — Fusión de las dos ramas y hook multilenguaje

Archivos: **todos los que traen las dos ramas** entran tal cual salvo los conflictos: de Python, `src/patron_oportuno/python.py`, `tests/test_python.py` y su carpeta `.superpowers/minimax/po-extractor-python/`; del hook, `src/patron_oportuno/{estado,flanco,hook,diagnostico}.py`, `plugin/.claude-plugin/plugin.json`, `plugin/hooks/hooks.json`, `tests/{ayudas,conftest,test_estado,test_flanco,test_git,test_hook,test_diagnostico}.py`, `.gitignore` y `.superpowers/minimax/po-hook-flanco/`. Siguen intactos los de la integración (`predictor.py`, `typescript.py`, `medir.py`, `linea_base.py`, `reglas.py` calibrado, `tests/test_typescript.py`, `tests/test_predictor.py`, `tests/test_cli_revisar.py`, `tests/test_lenguajes.py`, `tests/test_calibracion.py`, `docs/medicion/`). Se editan: `pyproject.toml`, `src/patron_oportuno/cli.py`, `src/patron_oportuno/lenguajes.py`, `src/patron_oportuno/hook.py`, `src/patron_oportuno/flanco.py`, `plugin/.claude-plugin/plugin.json`, `tests/test_cli.py`; nuevo `tests/test_fusion_final.py`.

1. Antes de fusionar, comprobar `git rev-parse feature/po-extractor-python` = `21e8a75…` y `git rev-parse feature/po-hook-flanco` = `f4203cf…` (si no coinciden, detenerse y escribir `bloqueo.md`); fusionar los SHA: `git merge --no-ff 21e8a75` y luego `git merge --no-ff f4203cf`, mensajes en español. Ante un archivo que exista en ambos lados con contenido distinto, manda la versión de la integración salvo lo que esta lista ordena combinar. Resuelve conservando todo lo de ambos lados:
   - `pyproject.toml`: las tres gramáticas fijadas (`tree-sitter-php==0.25.1`, `tree-sitter-typescript==0.23.2`, `tree-sitter-python==0.25.0`), `[project.scripts]` del hook y el extra `dev = ["pytest>=8", "ruff==0.12.12"]` con el comentario que explica el pin (como está hoy en la integración, `pyproject.toml:15-19`); ninguna rama gana con `"ruff"` sin versión.
   - `cli.py`: subcomandos `medidas`, `revisar` (tal como está en la integración), `hook` y `diagnostico` (tal como están en la rama del hook). La elección de extractor solo pasa por `lenguajes.extractor_para`. Ninguna variable local se llama `extraer` y no queda `_EXTRACTORES`.
   - `tests/test_cli.py`: se conservan los tests de ambos lados.
2. `lenguajes.py`: `.ts` → `typescript.extraer`, `.tsx` → `partial(typescript.extraer, tsx=True)` (como hoy), `.py` → `python.extraer`. Importar `patron_oportuno.lenguajes` no carga `tree_sitter` ni ningún extractor; `extractor_para` importa solo el módulo del lenguaje pedido. Se mantiene la firma `extractor_para(ruta: Path) -> Callable[[bytes], dict]` y el valor por defecto `php.extraer`.
3. `plugin/.claude-plugin/plugin.json`: la descripción dice que mide archivos PHP, Python y TypeScript (y deja de decir solo PHP).
6. Versión: `pyproject.toml`, `src/patron_oportuno/__init__.py` (`__version__`, que usan `medir.py:16,185` y `tests/test_diagnostico.py::test_manifiesto_del_plugin`) y `plugin/.claude-plugin/plugin.json` pasan de `0.0.1` a `0.1.0`; `tests/test_medir.py:154` pasa a esperar `- Versión: 0.1.0`. `docs/medicion/*.json` no se regenera (su `version: 0.0.1` registra con qué versión se midió) (cambian las dependencias: un venv de plugin ya instalado debe reinstalarse; la reinstalación es del carril de despliegue).
5. Carrera de mediciones obsoletas (`hook.py:177-222` de la rama del hook): la medición se calcula fuera del candado y `flanco.aplicar_flanco` (`flanco.py:95`) solo la descarta si el `mtime_ns` guardado es **mayor**; con relojes de resolución gruesa otra edición puede dejar el mismo `mtime_ns` con otro contenido y la medición vieja pisa el estado. Corrección: dentro de `with bloquear(...)`, **después de `aplicar_flanco` e inmediatamente antes de `guardar`**, `hook.ejecutar` comprueba que el archivo sigue siendo el medido: `os.stat(..., follow_symlinks=False)` con el mismo `st_ino` y `st_mtime_ns` que se tomaron al medir, y una relectura con `leer_fuente` (mismos límites) cuyo `sha256(contenido)[:16]` es igual a `medicion.sha_contenido`. Si algo falla o difiere: no guarda (el estado mutado en memoria se descarta), registra `medicion_vieja` y devuelve `""`. La ventana residual entre esa comprobación y `os.replace` del guardado es de microsegundos y se acepta (no hay forma de cerrarla sin bloquear el editor). `aplicar_flanco` no cambia. Para poder probarlo, `ejecutar` llama a `aplicar_flanco` por el nombre del módulo `hook` (como hoy), de modo que un test pueda envolverlo con `monkeypatch`.
4. Hook: `EXTENSIONES = frozenset({".php", ".py", ".ts", ".tsx"})`. `excluida` agrega como tests los nombres `test_*.py`, `*_test.py`, `*.test.ts`, `*.spec.ts`, `*.test.tsx`, `*.spec.tsx`, y excluye también `*.d.ts`. Cuando no se inyecta `extraer`, `hook.py` y `flanco.linea_base` usan `extractor_para(Path(rel))` importando `lenguajes` dentro de la función (nunca al cargar el módulo).

```python
# tests/test_fusion_final.py
import json
import os
import subprocess
import sys
from pathlib import Path

import pytest

from patron_oportuno import python
from patron_oportuno.hook import EXTENSIONES, ejecutar, excluida
from patron_oportuno.lenguajes import extractor_para

PY_CINCO = b"def crear(a, b, c, d, e):\n    return guardar(a, b, c)\n"
PY_CUATRO = b"def crear(a, b, c, d):\n    return guardar(a, b, c)\n"
TS_CINCO = b"export function crear(a: number, b: number, c: number, d: number, e: number) {\n  return guardar(a, b, c);\n}\n"
TS_CUATRO = b"export function crear(a: number, b: number, c: number, d: number) {\n  return guardar(a, b, c);\n}\n"
TSX_CINCO = (b"export function Crear(a: number, b: number, c: number, d: number, e: number) {\n"
             b"  guardar(a, b, c);\n  return <div className=\"x\">{a}</div>;\n}\n")
TSX_CUATRO = (b"export function Crear(a: number, b: number, c: number, d: number) {\n"
              b"  guardar(a, b, c);\n  return <div className=\"x\">{a}</div>;\n}\n")


def test_tsx_usa_la_gramatica_tsx():
    extraccion = extractor_para(Path("src/A.tsx"))(TSX_CINCO)
    assert extraccion["tiene_error"] is False
    from patron_oportuno import typescript
    assert typescript.extraer(TSX_CINCO)["tiene_error"] is True  # control: sin la gramática TSX este JSX es error
    assert any(u["simbolo"].endswith("Crear") for u in extraccion["unidades"])


def test_extractor_para_python():
    assert extractor_para(Path("m.py")) is python.extraer
    assert extractor_para(Path("M.PY")) is python.extraer


def test_lenguajes_es_perezoso():
    codigo = (
        "import json, sys\n"
        "from pathlib import Path\n"
        "from patron_oportuno.lenguajes import extractor_para\n"
        "antes = 'tree_sitter' in sys.modules\n"
        "extractor_para(Path('x.py'))\n"
        "print(json.dumps([antes] + [m in sys.modules for m in "
        "('patron_oportuno.php', 'patron_oportuno.typescript', 'patron_oportuno.python')]))\n"
    )
    p = subprocess.run([sys.executable, "-c", codigo], capture_output=True, text=True, check=True, timeout=60)
    assert json.loads(p.stdout) == [False, False, False, True]


@pytest.mark.parametrize("rel", ["tests/a.py", "vendor/a.ts", "src/tipos.d.ts", "src/a.spec.tsx", "src/test_a.py"])
def test_excluidos_no_cargan_extractores_ni_crean_estado(hacer_repo, tmp_path: Path, rel):
    r = hacer_repo({rel: b"x = 1\n"})
    datos = tmp_path / "datos"
    evento = json.dumps({"session_id": "s1", "hook_event_name": "PostToolUse", "tool_name": "Edit",
                         "tool_input": {"file_path": str(r / rel)}, "tool_response": {}})
    codigo = (
        "import json, sys\n"
        "from patron_oportuno.hook import ejecutar\n"
        "salida = ejecutar(sys.stdin.buffer.read(), {'CLAUDE_PLUGIN_DATA': sys.argv[1]})\n"
        "print(json.dumps([salida] + [m in sys.modules for m in ('tree_sitter', 'patron_oportuno.php', "
        "'patron_oportuno.python', 'patron_oportuno.typescript')]))\n"
    )
    p = subprocess.run([sys.executable, "-c", codigo, str(datos)], input=evento.encode(), capture_output=True,
                       check=True, timeout=60, cwd=r)
    assert json.loads(p.stdout) == ["", False, False, False, False]
    assert not list(datos.rglob("*.json"))


def test_extensiones_del_hook():
    assert EXTENSIONES == frozenset({".php", ".py", ".ts", ".tsx"})


@pytest.mark.parametrize("rel", ["src/test_a.py", "src/a_test.py", "src/a.test.ts", "src/a.spec.ts",
                                 "src/a.test.tsx", "src/a.spec.tsx", "src/tipos.d.ts", "tests/a.py"])
def test_tests_y_declaraciones_excluidos(rel):
    assert excluida(rel)


@pytest.mark.parametrize("rel", ["src/a.py", "src/a.ts", "src/A.tsx", "src/A.php"])
def test_codigo_normal_no_excluido(rel):
    assert not excluida(rel)


@pytest.mark.parametrize("rel, cuatro, cinco", [("src/a.py", PY_CUATRO, PY_CINCO),
                                                ("src/a.ts", TS_CUATRO, TS_CINCO),
                                                ("src/A.tsx", TSX_CUATRO, TSX_CINCO)])
def test_hook_avisa_en_python_y_typescript(hacer_repo, tmp_path: Path, rel, cuatro, cinco):
    r = hacer_repo({rel: cuatro})
    (r / rel).write_bytes(cinco)
    evento = {"session_id": "s1", "hook_event_name": "PostToolUse", "tool_name": "Edit",
              "tool_input": {"file_path": str(r / rel)}, "tool_response": {}}
    salida = ejecutar(json.dumps(evento).encode(), {"CLAUDE_PLUGIN_DATA": str(tmp_path / "datos")},
                      ahora=lambda: 1000.0)
    contexto = json.loads(salida)["hookSpecificOutput"]["additionalContext"]
    assert "Objeto parámetro" in contexto
    assert "crear" in contexto.lower()


def _evento(ruta):
    return json.dumps({"session_id": "s1", "hook_event_name": "PostToolUse", "tool_name": "Edit",
                       "tool_input": {"file_path": str(ruta)}, "tool_response": {}}).encode()


def _eventos(datos):
    return [json.loads(linea)["evento"] for f in datos.rglob("*.jsonl") for linea in f.read_text().splitlines()]


def _estados(datos):
    return {f.relative_to(datos).as_posix(): f.read_bytes() for f in sorted(datos.rglob("*.json"))}


def _estado_previo(ruta, datos):
    """Deja un estado válido guardado (una edición normal previa) y devuelve su copia byte a byte."""
    contenido = ruta.read_bytes()
    ruta.write_bytes(contenido + b"\n# previo\n")
    ejecutar(_evento(ruta), {"CLAUDE_PLUGIN_DATA": str(datos)}, ahora=lambda: 900.0)
    ruta.write_bytes(contenido)
    st = ruta.stat()
    os.utime(ruta, ns=(st.st_atime_ns, st.st_mtime_ns + 10_000_000_000))  # la edición medida es más nueva
    previo = _estados(datos)
    assert previo, "la edición previa debe haber guardado estado"
    return previo


def test_medicion_obsoleta_con_mismo_mtime_no_pisa_el_estado(hacer_repo, tmp_path: Path):
    from patron_oportuno.lenguajes import extractor_para as real

    rel = "src/a.py"
    r = hacer_repo({rel: PY_CUATRO})
    ruta = r / rel
    ruta.write_bytes(PY_CINCO)
    datos = tmp_path / "datos"
    previo = _estado_previo(ruta, datos)
    st = ruta.stat()

    def extraer_con_edicion_concurrente(contenido):
        resultado = real(ruta)(contenido)
        ruta.write_bytes(PY_CUATRO)  # otra edición llega mientras se mide
        os.utime(ruta, ns=(st.st_atime_ns, st.st_mtime_ns))  # mismo mtime: reloj de resolución gruesa
        return resultado

    datos = tmp_path / "datos"
    salida = ejecutar(_evento(ruta), {"CLAUDE_PLUGIN_DATA": str(datos)},
                      ahora=lambda: 1000.0, extraer=extraer_con_edicion_concurrente)
    assert salida == ""
    assert "medicion_vieja" in _eventos(datos)
    assert _estados(datos) == previo, "el estado previo debe quedar byte a byte intacto"


def test_cambio_despues_de_aplicar_flanco_no_se_guarda(hacer_repo, tmp_path: Path, monkeypatch):
    from patron_oportuno import hook

    rel = "src/a.py"
    r = hacer_repo({rel: PY_CUATRO})
    ruta = r / rel
    ruta.write_bytes(PY_CINCO)
    datos = tmp_path / "datos"
    previo = _estado_previo(ruta, datos)
    st = ruta.stat()
    original = hook.aplicar_flanco

    def aplicar_y_editar(*args, **kwargs):
        resultado = original(*args, **kwargs)
        ruta.write_bytes(PY_CUATRO)  # la edición llega ya dentro del candado
        os.utime(ruta, ns=(st.st_atime_ns, st.st_mtime_ns))
        return resultado

    datos = tmp_path / "datos"
    monkeypatch.setattr(hook, "aplicar_flanco", aplicar_y_editar)
    assert hook.ejecutar(_evento(ruta), {"CLAUDE_PLUGIN_DATA": str(datos)}, ahora=lambda: 1000.0) == ""
    assert "medicion_vieja" in _eventos(datos)
    assert _estados(datos) == previo


def test_version_del_paquete_y_del_plugin():
    raiz = Path(__file__).resolve().parents[1]
    assert '\nversion = "0.1.0"' in (raiz / "pyproject.toml").read_text()
    assert json.loads((raiz / "plugin/.claude-plugin/plugin.json").read_text())["version"] == "0.1.0"


def correr(*args, cwd, entrada=None, env=None):
    return subprocess.run([sys.executable, "-m", "patron_oportuno", *args], capture_output=True, text=True,
                          input=entrada, timeout=60, cwd=cwd, env=env, check=False)


def test_subcomandos_reales(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    assert json.loads(correr("medidas", "src/a.py", "--raiz", str(r), cwd=r).stdout)["lenguaje"] == "python"
    rev = json.loads(correr("revisar", "src/a.py", "--raiz", str(r), "--json", cwd=r).stdout)
    assert any(v["regla"] == "objeto_parametro" and v["veredicto"] == "conviene" for v in rev["veredictos"])
    env = {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(tmp_path / "datos")}
    evento = json.dumps({"session_id": "s9", "hook_event_name": "PostToolUse", "tool_name": "Edit",
                         "tool_input": {"file_path": str(r / "src/a.py")}, "tool_response": {}})
    hook = correr("hook", "--agente", "claude", cwd=r, entrada=evento, env=env)
    assert hook.returncode == 0
    assert "Objeto parámetro" in json.loads(hook.stdout)["hookSpecificOutput"]["additionalContext"]
    diag = correr("diagnostico", "--json", cwd=r, env=env)
    assert diag.returncode == 0
    assert any(f.get("evento") == "aviso" for f in json.loads(diag.stdout)["eventos"])


def test_dependencias_fijadas():
    import tomllib

    raiz = Path(__file__).resolve().parents[1]
    proyecto = tomllib.loads((raiz / "pyproject.toml").read_text())["project"]
    deps = set(proyecto["dependencies"])
    for fijada in ("tree-sitter-php==0.25.1", "tree-sitter-typescript==0.23.2", "tree-sitter-python==0.25.0"):
        assert fijada in deps
    assert "ruff==0.12.12" in proyecto["optional-dependencies"]["dev"]
    assert proyecto["scripts"]["patron-oportuno"] == "patron_oportuno.cli:main"


@pytest.mark.parametrize("rel, contenido", [("src/a.py", PY_CINCO), ("src/a.ts", TS_CINCO), ("src/A.tsx", TSX_CINCO)])
def test_linea_base_por_lenguaje_no_avisa_lo_que_ya_estaba(hacer_repo, tmp_path: Path, rel, contenido):
    from patron_oportuno.flanco import info_git, linea_base

    r = hacer_repo({rel: contenido})  # HEAD ya tiene cinco parámetros
    comentario = b"# nota\n" if rel.endswith(".py") else b"// nota\n"
    (r / rel).write_bytes(comentario + contenido)
    info, _ = info_git(str(r))
    base, evento = linea_base(info, rel, False)
    assert evento is None and base.origen == "head"
    assert any(u["simbolo"].lower().endswith("crear") for u in base.extraccion["unidades"])
    salida = ejecutar(_evento(r / rel), {"CLAUDE_PLUGIN_DATA": str(tmp_path / "datos")}, ahora=lambda: 1000.0)
    assert salida == ""


def test_reemplazo_con_otro_inodo_o_borrado_no_se_guarda(hacer_repo, tmp_path: Path, monkeypatch):
    from patron_oportuno import hook

    for accion in ("reemplazo", "borrado"):
        rel = f"src/{accion}.py"
        r = hacer_repo({rel: PY_CUATRO}, nombre=f"repo-{accion}")
        ruta = r / rel
        ruta.write_bytes(PY_CINCO)
        datos = tmp_path / f"datos-{accion}"
        previo = _estado_previo(ruta, datos)
        original = hook.aplicar_flanco

        def aplicar_y_tocar(*args, _accion=accion, _ruta=ruta, **kwargs):
            resultado = original(*args, **kwargs)
            if _accion == "reemplazo":  # mismo contenido y mtime, otro inodo (escritura atómica de un editor)
                st = _ruta.stat()
                nuevo = _ruta.with_name("tmp-" + _ruta.name)
                nuevo.write_bytes(_ruta.read_bytes())
                os.utime(nuevo, ns=(st.st_atime_ns, st.st_mtime_ns))
                os.replace(nuevo, _ruta)
            else:
                _ruta.unlink()
            return resultado

        monkeypatch.setattr(hook, "aplicar_flanco", aplicar_y_tocar)
        assert hook.ejecutar(_evento(ruta), {"CLAUDE_PLUGIN_DATA": str(datos)}, ahora=lambda: 1000.0) == ""
        assert "medicion_vieja" in _eventos(datos)
        assert _estados(datos) == previo
        monkeypatch.setattr(hook, "aplicar_flanco", original)


def test_manifiesto_del_plugin_nombra_los_tres_lenguajes():
    raiz = Path(__file__).resolve().parents[1]
    descripcion = json.loads((raiz / "plugin/.claude-plugin/plugin.json").read_text())["description"]
    for lenguaje in ("PHP", "Python", "TypeScript"):
        assert lenguaje in descripcion
```

Verificación: `uv pip install --python .venv -e ".[dev]" && .venv/bin/pytest -q` → todo en verde (incluye los tests previos de integración, Python, hook y estos).

Criterios: `grep -n "extraer =" src/patron_oportuno/cli.py` y `grep -n "_EXTRACTORES" src/patron_oportuno/cli.py` no devuelven nada.

Ajuste heredado de la fusión: `tests/test_flanco.py::test_metricas_y_rearma` usa un fragmento de 6 sentencias (no 5), porque la integración calibró `reglas.UMBRALES["frag_sent"] = 6`; no se toca `reglas.py`.

## Tarea final

- `.venv/bin/pytest -q` → todo en verde.
- `.venv/bin/ruff check src/patron_oportuno/lenguajes.py src/patron_oportuno/cli.py src/patron_oportuno/hook.py src/patron_oportuno/flanco.py src/patron_oportuno/estado.py src/patron_oportuno/diagnostico.py src/patron_oportuno/python.py tests/test_fusion_final.py` → sin errores (los errores de ruff que esos archivos traigan de sus ramas se corrigen sin cambiar comportamiento).
- `red-team-fuzzer --base afab901 .` y `universal-pattern-detector --with-semgrep --base afab901 .` (una sola ruta por invocación).

## Fuera de alcance

- Rendimiento del extractor PHP (carril aparte `po-php-rendimiento`), servidor MCP, instalación del plugin, limpieza de ruff en archivos no listados, cambios a `reglas.py`, a los extractores o al corpus.

PLAN_LISTO
