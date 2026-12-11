# Plan po-integracion — CLI `revisar`, predictor propio y medición comparada

Repo `patron-oportuno`. Rama `feature/po-integracion`, creada desde `main` con los tres carriles aprobados ya fusionados (`po-extractor-php`, `po-reglas-base`, `po-medicion`). Especificación: `docs/superpowers/specs/2026-11-16-patron-oportuno-design.md` §8, §10 y §13 (fase 1).

## Diagnóstico

- `src/patron_oportuno/php.py::extraer(fuente: bytes) -> dict` y `src/patron_oportuno/seguro.py::leer_fuente(ruta, raiz, max_bytes, max_linea) -> Lectura` producen las medidas (carril extractor).
- `src/patron_oportuno/reglas.py::evaluar(extraccion, umbrales=None) -> list[dict]` produce veredictos con `regla`, `veredicto`, `recomendacion`, `sombra`, `simbolo`, `linea`, `motivo`, `mensaje`, `firma_causa` (carril reglas).
- `src/patron_oportuno/medir.py` tiene `PREDICTORES = {"linea-base": linea_base.predecir}` (línea 153) y `_predecir_con_raiz` (línea 156), que pasa `raiz` al predictor si su firma la acepta. `main()` escribe JSON y Markdown (carril medición).
- `src/patron_oportuno/cli.py` ya tiene el subcomando `medidas`. Falta `revisar`, que es lo que usa una persona, y el predictor propio para medir contra la línea base `docs/medicion/linea-base.md` (exactitud 0,4167; sobreingeniería 0,8205).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es cablear tres funciones existentes y agregar una entrada a un diccionario de predictores que ya existe.

## Tarea 1 — Predictor propio

Archivos: `src/patron_oportuno/predictor.py`, `src/patron_oportuno/medir.py` (agregar `"patron-oportuno": predictor.predecir` a `PREDICTORES`), `tests/test_predictor.py`.

`predecir(caso: dict, raiz: Path = Path(".")) -> list[dict]`: lee `raiz / caso["fuente"]` con `leer_fuente(..., raiz)`; si no `ok`, devuelve `[{"veredicto": "no_analizado", "motivo": lectura.motivo}]`; si `ok`, devuelve `evaluar(extraer(contenido))`. Nunca lanza: cualquier excepción → `[{"veredicto": "no_analizado", "motivo": "error_interno"}]`.

```python
# tests/test_predictor.py
import os
from pathlib import Path

from patron_oportuno.medir import PREDICTORES, medir
from patron_oportuno.predictor import predecir

LARGO = "<?php\nfunction f($a, $b, $c, $d, $e) {\n    return g($a, $b, $c);\n}\n"


def caso(fuente, etiqueta="NINGUNA"):
    return {"id": "c1", "fuente": fuente, "linea_inicio": 1, "linea_fin": 10, "etiqueta": etiqueta}


def test_registrado():
    assert PREDICTORES["patron-oportuno"] is predecir


def test_objeto_parametro(tmp_path: Path):
    (tmp_path / "a.php").write_text(LARGO)
    vs = predecir(caso("a.php"), tmp_path)
    op = [v for v in vs if v["regla"] == "objeto_parametro"]
    assert op and op[0]["veredicto"] == "conviene" and op[0]["recomendacion"] == "objeto parámetro"


def test_no_analizado_por_enlace(tmp_path: Path):
    (tmp_path / "real.php").write_text(LARGO)
    os.symlink(tmp_path / "real.php", tmp_path / "e.php")
    assert predecir(caso("e.php"), tmp_path) == [{"veredicto": "no_analizado", "motivo": "enlace"}]


def test_medir_con_predictor_propio(tmp_path: Path):
    (tmp_path / "a.php").write_text(LARGO)
    r = medir([caso("a.php", "objeto parámetro")], lambda c: predecir(c, tmp_path))
    assert r["exactitud"] == 1.0


def test_nunca_lanza(tmp_path: Path):
    (tmp_path / "b.php").write_bytes(b"\x00\xff<?php {{{{")
    vs = predecir(caso("b.php"), tmp_path)
    assert isinstance(vs, list)
```

Verificación: `uv venv .venv && uv pip install --python .venv -e ".[dev]" && .venv/bin/pytest -q tests/test_predictor.py` → 5 passed.

## Tarea 2 — Subcomando `revisar`

Archivos: `src/patron_oportuno/cli.py`, `tests/test_cli_revisar.py`.

`python -m patron_oportuno revisar <archivo> [--raiz DIR] [--json] [--sombra]`:
- Lee con `leer_fuente`; si no `ok`: con `--json` imprime `{"omitido": "<motivo>"}`, sin `--json` imprime `omitido: <motivo>`; sale 0.
- Si `ok`: veredictos de `evaluar(extraer(...))`. Sin `--sombra` se descartan los de `sombra: true`.
- `--json`: `{"archivo": "<ruta relativa a la raíz>", "veredictos": [...]}`.
- Texto: una línea por veredicto, `<archivo>:<linea> <veredicto> <recomendacion o -> [<motivo>] <mensaje>`; si no hay, `sin observaciones`.
- Sale 0 siempre salvo uso incorrecto (2). No bloquea nada.

```python
# tests/test_cli_revisar.py
import json
import subprocess
import sys
from pathlib import Path

LARGO = "<?php\nfunction f($a, $b, $c, $d, $e) {\n    return g($a, $b, $c);\n}\n"
MAPA = ("<?php\nfunction e($s) {\n    switch ($s) {\n        case 1: return 'a';\n"
        "        case 2: return 'b';\n        case 3: return 'c';\n    }\n}\n")


def correr(*args, cwd):
    return subprocess.run([sys.executable, "-m", "patron_oportuno", *args],
                          capture_output=True, text=True, cwd=cwd, timeout=60)


def test_json(tmp_path: Path):
    (tmp_path / "a.php").write_text(LARGO)
    p = correr("revisar", "a.php", "--raiz", str(tmp_path), "--json", cwd=tmp_path)
    assert p.returncode == 0
    d = json.loads(p.stdout)
    assert d["archivo"] == "a.php"
    assert any(v["recomendacion"] == "objeto parámetro" for v in d["veredictos"])


def test_texto_mapa(tmp_path: Path):
    (tmp_path / "m.php").write_text(MAPA)
    p = correr("revisar", "m.php", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 0
    assert "m.php:3 alternativa mapa [solo_datos]" in p.stdout


def test_sin_observaciones(tmp_path: Path):
    (tmp_path / "c.php").write_text("<?php\nfunction f() { return 1; }\n")
    p = correr("revisar", "c.php", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.stdout.strip() == "sin observaciones"


def test_omitido(tmp_path: Path):
    (tmp_path / "x.php").write_bytes(b"<?php " + b"$a=1;" * 2000)
    p = correr("revisar", "x.php", "--raiz", str(tmp_path), "--json", cwd=tmp_path)
    assert json.loads(p.stdout) == {"omitido": "minificado"}
```

Verificación: `.venv/bin/pytest -q tests/test_cli_revisar.py` → 4 passed.

## Tarea 3 — Medición comparada sobre el corpus

Archivos: `docs/medicion/patron-oportuno.json`, `docs/medicion/patron-oportuno.md`, `docs/medicion/patron-oportuno-sombra.json`, `docs/medicion/patron-oportuno-sombra.md`, `docs/medicion/comparacion-fase1.md`. Si `main()` necesita un ajuste para que la versión que reporta el Markdown del predictor propio sea la del paquete (y no el sha256 del detector previo), hazlo en `medir.py` con su test.

Comandos:
- `.venv/bin/python -m patron_oportuno.medir --casos corpus/casos-php.jsonl --raiz . --predictor patron-oportuno --json docs/medicion/patron-oportuno.json --md docs/medicion/patron-oportuno.md`
- Lo mismo con sombra incluida (agrega la opción `--sombra` a `main()` que pasa `incluir_sombra=True`, con su test) hacia `patron-oportuno-sombra.*`.

`comparacion-fase1.md`: tabla con línea base frente a predictor propio (exactitud, sobreingeniería, precisión y recall por etiqueta con intervalos), los casos donde cada uno acierta y el otro no (ids), y una sección «Criterio de corte» que solo reporta las cifras sin decidir (la decisión es de César). Indica que el corpus tiene 14 casos en disputa (`docs/revision-corpus-2026-11-17.md`) y que la medición se repetirá cuando se resuelvan.

Verificación: los dos comandos salen 0 y `total` = 60 en ambos JSON; `.venv/bin/pytest -q` → todo en verde.

## Tarea final

- `.venv/bin/pytest -q` → todo verde. `.venv/bin/ruff check src tests` → sin errores.
- `red-team-fuzzer --base 9dfcd43 .` y `universal-pattern-detector --with-semgrep --base 9dfcd43 .` (usa el hash de `base.txt` del plan sellado; **una sola ruta** por invocación).

## Fuera de alcance

- Cambiar umbrales o reglas para mejorar la cifra (la calibración es una fase aparte y se hace contra un conjunto congelado).
- Modificar el corpus. Hook, MCP, otros lenguajes.

PLAN_LISTO
