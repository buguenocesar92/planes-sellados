# Plan po-licencia — licencia Apache-2.0 y documentación de las limitaciones del corpus

Rama `feature/licencia-apache` (desde `origin/develop`, `ef42cc6`). Decisiones de César del 22-nov: licencia Apache-2.0; nombre `patron-oportuno`; sin segundo etiquetador (se declara como limitación); los 14 casos en disputa los etiqueta él más adelante.

## Diagnóstico

- El repo no tiene `LICENSE` ni `NOTICE` (raíz: `borradores catalogo corpus docs plugin pyproject.toml README.md scripts src tests`).
- `pyproject.toml:5-8` (`[project]`) no declara `license` ni `license-files`.
- `plugin/.claude-plugin/plugin.json` no declara `license`.
- `README.md:8-13` (`## Estado`) no menciona la licencia; no hay sección de limitaciones del corpus.
- Contenido de terceros que NO queda bajo Apache-2.0: `corpus/fuentes/*` (fragmentos de proyectos de código abierto, con sus licencias en `corpus/fuentes/licencias/*-LICENSE.txt`) y el catálogo `catalogo/catalogo.json` + `borradores/catalogo.json` (resúmenes y enlaces de Refactoring Guru, pendientes de su permiso).
- Los 14 casos en disputa ya están documentados en `docs/revision-corpus-2026-11-17.md` (tabla con id, símbolo, las tres etiquetas y recomendación).
- El texto oficial de Apache-2.0 está en el host en `/usr/share/common-licenses/Apache-2.0` (11 358 bytes, sha256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son archivos de licencia, metadatos y documentación.

## Tarea 1 — LICENSE, NOTICE y metadatos

Archivos: nuevos `LICENSE` y `NOTICE`; `pyproject.toml`; `plugin/.claude-plugin/plugin.json`; nuevo `tests/test_licencia.py`.

1. `LICENSE`: copia byte a byte de `/usr/share/common-licenses/Apache-2.0` (`cp`), sin editarla.
2. `NOTICE` (texto plano, español):
   ```text
   patron-oportuno
   Copyright 2026 Hefesto

   Este producto se distribuye bajo la Licencia Apache, versión 2.0 (ver LICENSE).

   Contenido de terceros que NO está cubierto por la licencia Apache-2.0:
   - corpus/fuentes/: fragmentos de proyectos de código abierto usados solo para medir; cada
     proyecto conserva su licencia, incluida en corpus/fuentes/licencias/.
   - catalogo/ y borradores/catalogo.json: nombres, resúmenes y enlaces derivados de
     Refactoring.Guru (Alexander Shvets). Todos los derechos son de sus autores; su uso está
     sujeto al permiso solicitado a Refactoring.Guru y el repositorio no se publica hasta tenerlo.
   ```
3. `pyproject.toml`, en `[project]`: `license = "Apache-2.0"` y `license-files = ["LICENSE", "NOTICE"]` (PEP 639; si el hatchling resuelto no los acepta, el plan se bloquea: anótalo en `bloqueo.md` con el error exacto, no inventes otra sintaxis).
4. `plugin/.claude-plugin/plugin.json`: agrega `"license": "Apache-2.0"` sin tocar el resto (la versión sigue igual).

```python
# tests/test_licencia.py
import hashlib
import json
import tomllib
from pathlib import Path

RAIZ = Path(__file__).resolve().parents[1]
SHA_APACHE = "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"


def test_license_es_el_texto_oficial_de_apache_2():
    assert hashlib.sha256((RAIZ / "LICENSE").read_bytes()).hexdigest() == SHA_APACHE


def test_notice_excluye_el_contenido_de_terceros():
    notice = (RAIZ / "NOTICE").read_text(encoding="utf-8")
    assert "Copyright 2026 Hefesto" in notice
    for ruta in ("corpus/fuentes/", "corpus/fuentes/licencias/", "catalogo/", "Refactoring.Guru"):
        assert ruta in notice
    assert "KraftDo" not in notice


def test_pyproject_declara_la_licencia():
    proyecto = tomllib.loads((RAIZ / "pyproject.toml").read_text())["project"]
    assert proyecto["license"] == "Apache-2.0"
    assert proyecto["license-files"] == ["LICENSE", "NOTICE"]


def test_plugin_declara_la_licencia():
    datos = json.loads((RAIZ / "plugin/.claude-plugin/plugin.json").read_text())
    assert datos["license"] == "Apache-2.0"
```

Verificación: `.venv/bin/pytest -q tests/test_licencia.py` y además `uv build --wheel --out-dir /tmp/po-licencia-wheel . && unzip -p /tmp/po-licencia-wheel/*.whl '*/METADATA' | grep -E '^License-Expression: Apache-2.0$'` (el wheel declara la licencia).

## Tarea 2 — README: licencia y limitaciones

Archivos: `README.md`, nuevo `tests/test_readme_licencia.py`.

1. En `## Estado`, una viñeta: "Licencia Apache-2.0 (ver `LICENSE` y `NOTICE`); el corpus y el catálogo de Refactoring Guru tienen sus propias condiciones."
2. Nueva sección `## Limitaciones de la medición`, antes de `## Seguridad`, con estos puntos (redacción libre, contenido obligatorio):
   - Las etiquetas del corpus las puso **una sola persona**; no hay segundo etiquetador humano, así que no hay acuerdo entre etiquetadores (kappa) que reportar. Las etiquetas de Copilot y Gemini en `corpus/segundo-etiquetado/` son una contrastación con IA, no un segundo etiquetador.
   - Hay **14 casos en disputa** listados en `docs/revision-corpus-2026-11-17.md`; quedan pendientes de la revisión de César y la medición se repetirá cuando se resuelvan.
   - Los umbrales de Extract Method se calibraron con el corpus PHP; en Python la precisión es baja (ver `docs/medicion/comparacion-lenguajes.md`). La calibración por lenguaje se hará después de la semana en modo `sombra` (al menos 200 ediciones medidas).
3. No cambies la tabla de la CLI ni otras secciones (`tests/test_readme.py` debe seguir en verde).

```python
# tests/test_readme_licencia.py
from pathlib import Path

README = (Path(__file__).resolve().parents[1] / "README.md").read_text(encoding="utf-8")


def test_readme_cita_la_licencia():
    assert "Apache-2.0" in README
    assert "`NOTICE`" in README


def test_readme_declara_las_limitaciones():
    assert "## Limitaciones de la medición" in README
    seccion = README.split("## Limitaciones de la medición", 1)[1].split("\n## ", 1)[0]
    assert "una sola persona" in seccion
    assert "docs/revision-corpus-2026-11-17.md" in seccion
    assert "14 casos" in seccion
    assert "comparacion-lenguajes.md" in seccion
    assert README.index("## Limitaciones de la medición") < README.index("## Seguridad")
```

Verificación: `.venv/bin/pytest -q tests/test_readme_licencia.py tests/test_readme.py`.

## Tarea final

- `uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q` → todo en verde.
- `.venv/bin/ruff check src tests scripts` → sin errores.
- `red-team-fuzzer --base ef42cc6 .` y `universal-pattern-detector --with-semgrep --base ef42cc6 .`.

## Fuera de alcance

- Publicar el repo o el paquete, cambiar la versión, tocar el catálogo, el corpus o las etiquetas, enviar el correo a Refactoring Guru (lo envía César), y la calibración por lenguaje.

PLAN_LISTO
