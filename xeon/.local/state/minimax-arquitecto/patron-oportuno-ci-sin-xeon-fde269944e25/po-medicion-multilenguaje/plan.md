# Plan po-medicion-multilenguaje — medición de Python y TypeScript y comparación de los tres lenguajes

Mide los corpus `corpus/casos-python.jsonl` y `corpus/casos-typescript.jsonl` (60 casos cada uno) con el predictor
actual, la variante con sombra y la línea base, como ya se hizo con PHP. Los resultados se commitean en `docs/medicion/`.
Se agregan tests que regeneran cada medición y la comparan con lo commiteado, y un script reproducible que escribe
`docs/medicion/comparacion-lenguajes.md`. **No se tocan umbrales ni reglas**: si los números salen malos se informan y
la calibración la decide César.

## Base

- Rama `feature/po-medicion-multilenguaje`, worktree `/home/cesar/.local/share/ai-worktrees/po-medicion-multilenguaje`,
  base `020b4eb`, `.venv` con `.[dev,mcp]`.
- Cada tarea se commitea con `git commit --only -- <rutas>`, con el mensaje en español.
- Evidencia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-medicion-multilenguaje <N|final> [--rojo] '<comando>'`.
- Todos los comandos se corren desde la raíz del worktree.

## Diagnóstico

Todas las referencias son a `020b4eb`.

**La medición ya admite Python y TypeScript: no hay que corregir `medir`**
- `src/patron_oportuno/medir.py:170-192`: `main` recibe `--casos`, `--raiz`, `--predictor`, `--json`, `--md` y
  `--sombra`, y escribe `metadatos` (`:183-189`). El predictor `patron-oportuno` deja `version=__version__` (`:185`);
  la línea base deja `binario` y `sha256[:12]` del detector (`:142-150`, `:187-188`).
- `src/patron_oportuno/predictor.py:8-15`: llama a `extractor_para(raiz / caso["fuente"])`.
- `src/patron_oportuno/lenguajes.py:6-18`: elige el extractor por sufijo: `.ts` y `.tsx` (con `tsx=True`), `.py`, y
  PHP para cualquier otro.
- `src/patron_oportuno/linea_base.py:19-56`: invoca `universal-pattern-detector --todo --json <fuente>`
  (`/usr/local/bin/universal-pattern-detector`, sha256 `6c359b20dbfe`, el mismo de `docs/medicion/linea-base.json`).
- Los tres JSONL tienen los mismos campos (`fuente`, `linea_inicio`, `linea_fin`, `etiqueta`, …). Las fuentes están en
  `corpus/fuentes/`: 60 `.php`, 60 `.py`, 44 `.ts` y 16 `.tsx`.
- Ejecutado hoy en `020b4eb`: las nueve corridas (3 lenguajes × {patron-oportuno, `--sombra`, linea-base}) salen con
  código 0 y `no_analizados: 0`. Patron-oportuno tarda unos 1,5 s por lenguaje y la línea base unos 8 s.

**PHP: lo commiteado se regenera igual**
- `docs/medicion/patron-oportuno.json`, `patron-oportuno-sombra.json` y `linea-base.json`, regenerados hoy, son
  idénticos a los commiteados en todo menos `metadatos`. Los commiteados dicen `fecha 2026-11-17` y `version 0.0.1`;
  la regeneración dice `fecha 2026-11-22` y `version 0.1.0`.
- **Hallazgo:** hoy **ningún test** regenera ni compara esos JSON. `tests/test_calibracion.py:22-59` fija los
  `UMBRALES` y el comportamiento de `extract_method` con unidades sintéticas, y `tests/test_medir.py:33-154` prueba
  `medir`, `wilson`, `a_markdown` y la CLI con predictores falsos. La comparación con lo commiteado solo aparece en el
  experimento puntual `docs/medicion/calibracion-em-20261117/final.py:18-19`, que lee `linea-base.json` y no es un test.
  La Tarea 1 crea esa verificación para los tres lenguajes, PHP incluido.

**Números medidos hoy (salida esperada, sin sombra salvo donde se indica)**

| Lenguaje | Predictor | Exactitud | Sobreingeniería | EM P / R | Objeto parámetro P / R | Otros |
| --- | --- | ---: | ---: | --- | --- | --- |
| php | patron-oportuno | 0.7167 | 0.0256 (1/39) | 0.8 / 0.2667 | 1.0 / 0.25 | Strategy R 0.0 (2 casos) |
| php | linea-base | 0.4167 | 0.8205 (32/39) | 0.48 / 0.8 | 0.2857 / 1.0 | Strategy P 0.0909 |
| python | patron-oportuno | 0.65 | 0.15 (6/40) | 0.3333 / 0.25 | 0.6667 / 0.3333 | Command R 0.0 (2 casos) |
| python | linea-base | 0.4667 | 0.725 (29/40) | 0.2821 / 0.9167 | 0.2727 / 1.0 | Extract Class FP 2 |
| typescript | patron-oportuno | 0.7833 | 0.05 (2/40) | 0.6 / 0.4615 | 1.0 / 0.6 | Command R 0.0 (2 casos) |
| typescript | linea-base | 0.4333 | 0.475 (19/40) | 0.3636 / 0.3077 | 0.3333 / 0.2 | Strategy FP 16 |

- Sombra: en Python es idéntica a la medición sin sombra. En TypeScript agrega un FP de `Strategy` (P 0.0) sin cambiar
  la exactitud (0.7833) ni la sobreingeniería (0.05). En PHP queda en 0.7 / 0.0513, con un FP de `Factory Method`.
- Lectura (se informa y no se calibra): en Python, `Extract Method` tiene precisión 0.3333, con 6 FP sobre 9
  predicciones, y la sobreingeniería sube a 0.15, frente a 0.0256 en PHP. Los umbrales de `extract_method` se
  calibraron solo con PHP (`docs/medicion/calibracion-em-20261117/`). La etiqueta `Command` (2 casos en py y 2 en ts)
  no tiene regla en el predictor, así que su recall es 0 por construcción.

**Detalle del formato**
- `a_markdown` (`medir.py:114-139`) titula el `.md` como `Medición <predictor>`, sin el lenguaje. El lenguaje queda en
  el nombre del archivo. Cambiarlo queda fuera de alcance.
- Los IC95 se guardan en el JSON como listas (`[0.3755, 0.9638]`) y el `.md` los muestra como tuplas
  (`(0.3755, 0.9638)`). La comparación usa el formato de tupla, igual que `a_markdown`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son mediciones ejecutadas con la CLI existente, un test
parametrizado que regenera y compara, y un script de una función pura `generar(directorio) -> str` que formatea
nueve JSON en dos tablas. No hay variación de comportamiento ni jerarquía que justifique un patrón. Una tabla de
nombres de archivo y un bucle bastan (YAGNI).

## Tarea 1 — Mediciones de Python y TypeScript commiteadas y test que regenera las nueve

**Archivos**
- Nuevos (generados con la CLI, **nunca escritos a mano**):
  - `docs/medicion/patron-oportuno-python.json`, `docs/medicion/patron-oportuno-python.md`
  - `docs/medicion/patron-oportuno-python-sombra.json`, `docs/medicion/patron-oportuno-python-sombra.md`
  - `docs/medicion/linea-base-python.json`, `docs/medicion/linea-base-python.md`
  - `docs/medicion/patron-oportuno-typescript.json`, `docs/medicion/patron-oportuno-typescript.md`
  - `docs/medicion/patron-oportuno-typescript-sombra.json`, `docs/medicion/patron-oportuno-typescript-sombra.md`
  - `docs/medicion/linea-base-typescript.json`, `docs/medicion/linea-base-typescript.md`
- Nuevo: `tests/test_medicion_regenerada.py`.
- **No se tocan** `src/`, los JSON y `.md` de PHP ni `corpus/`.

**Especificación**
1. Primero el test, en rojo: falla porque faltan los JSON de python y typescript.
2. Generar con exactamente estos comandos:
   ```bash
   for l in python typescript; do
     .venv/bin/python -m patron_oportuno.medir --casos corpus/casos-$l.jsonl --raiz . --predictor patron-oportuno \
       --json docs/medicion/patron-oportuno-$l.json --md docs/medicion/patron-oportuno-$l.md
     .venv/bin/python -m patron_oportuno.medir --casos corpus/casos-$l.jsonl --raiz . --predictor patron-oportuno --sombra \
       --json docs/medicion/patron-oportuno-$l-sombra.json --md docs/medicion/patron-oportuno-$l-sombra.md
     .venv/bin/python -m patron_oportuno.medir --casos corpus/casos-$l.jsonl --raiz . --predictor linea-base \
       --json docs/medicion/linea-base-$l.json --md docs/medicion/linea-base-$l.md
   done
   ```
3. Comprobar contra la tabla del Diagnóstico: `exactitud`, `sobreingenieria.tasa` y P/R por etiqueta deben coincidir
   exactamente. Si no coinciden, **no** ajustar nada: detenerse y reportar la diferencia.
4. El test compara cada JSON regenerado (en `tmp_path`) con el commiteado **sin `metadatos`**, porque la fecha cambia.
   La línea base se salta (`pytest.skip`) si el detector no está instalado o si su sha256 no coincide con el commiteado:
   un detector distinto mide otra cosa y no es una regresión de este paquete. También se comprueba que cada `.md`
   commiteado sea `a_markdown(json, "Medición <predictor>")`.

**Test (`tests/test_medicion_regenerada.py`, listo para copiar)**
```python
"""Regenera las mediciones commiteadas en docs/medicion y las compara (sin metadatos)."""

import json
from pathlib import Path

import pytest

from patron_oportuno import __version__
from patron_oportuno import medir as modulo

RAIZ = Path(__file__).resolve().parents[1]
DOCS = RAIZ / "docs" / "medicion"
LENGUAJES = ("php", "python", "typescript")
VARIANTES = (
    # (predictor, sombra, patrón de archivo)
    ("patron-oportuno", False, "patron-oportuno{s}"),
    ("patron-oportuno", True, "patron-oportuno{s}-sombra"),
    ("linea-base", False, "linea-base{s}"),
)


def _base(lenguaje: str, patron: str) -> str:
    return patron.format(s="" if lenguaje == "php" else f"-{lenguaje}")


def _cargar(ruta: Path) -> dict:
    return json.loads(ruta.read_text(encoding="utf-8"))


def _sin_metadatos(resultado: dict) -> dict:
    return {k: v for k, v in resultado.items() if k != "metadatos"}


CASOS = [(l, p, s, _base(l, patron)) for l in LENGUAJES for p, s, patron in VARIANTES]
IDS = [base for *_, base in CASOS]


@pytest.mark.parametrize(("lenguaje", "predictor", "sombra", "base"), CASOS, ids=IDS)
def test_medicion_regenerada_coincide(lenguaje, predictor, sombra, base, tmp_path: Path):
    commiteado = _cargar(DOCS / f"{base}.json")
    if predictor == "linea-base":
        binario, sha256 = modulo._version_binario()
        if sha256 == "desconocido":
            pytest.skip(f"detector de la línea base no instalado ({binario})")
        if sha256 != commiteado["metadatos"]["sha256"]:
            pytest.skip(f"detector distinto al medido: {sha256} != {commiteado['metadatos']['sha256']}")
    argv = [
        "--casos", str(RAIZ / "corpus" / f"casos-{lenguaje}.jsonl"), "--raiz", str(RAIZ),
        "--predictor", predictor,
        "--json", str(tmp_path / "r.json"), "--md", str(tmp_path / "r.md"),
    ]
    if sombra:
        argv.append("--sombra")
    assert modulo.main(argv) == 0
    regenerado = _cargar(tmp_path / "r.json")
    assert _sin_metadatos(regenerado) == _sin_metadatos(commiteado)


def _ic95_como_tuplas(resultado: dict) -> dict:
    # json guarda los IC95 como listas; medir los escribió en el .md como tuplas.
    for metricas in resultado["por_etiqueta"].values():
        for clave in ("precision_ic95", "recall_ic95"):
            if metricas[clave] is not None:
                metricas[clave] = tuple(metricas[clave])
    return resultado


@pytest.mark.parametrize(("lenguaje", "predictor", "sombra", "base"), CASOS, ids=IDS)
def test_markdown_commiteado_sale_del_json(lenguaje, predictor, sombra, base):
    resultado = _ic95_como_tuplas(_cargar(DOCS / f"{base}.json"))
    esperado = modulo.a_markdown(resultado, f"Medición {predictor}")
    assert (DOCS / f"{base}.md").read_text(encoding="utf-8") == esperado


@pytest.mark.parametrize("lenguaje", ("python", "typescript"))
def test_mediciones_nuevas_con_version_actual_y_sin_huecos(lenguaje):
    for _, _, patron in VARIANTES[:2]:
        r = _cargar(DOCS / f"{_base(lenguaje, patron)}.json")
        assert r["metadatos"]["binario"] == "patron-oportuno"
        assert r["metadatos"]["version"] == __version__
        assert r["total"] == 60 and r["no_analizados"] == 0
    lb = _cargar(DOCS / f"linea-base-{lenguaje}.json")
    assert set(lb["metadatos"]) == {"fecha", "binario", "sha256"}
    assert lb["total"] == 60 and lb["no_analizados"] == 0


def test_numeros_de_referencia():
    """Fija las cifras medidas el 2026-11-22 con 0.1.0; si cambian, es una decisión de calibración."""
    esperado = {
        "patron-oportuno-python": (0.65, 0.15),
        "patron-oportuno-typescript": (0.7833, 0.05),
        "linea-base-python": (0.4667, 0.725),
        "linea-base-typescript": (0.4333, 0.475),
        "patron-oportuno": (0.7167, 0.0256),
        "linea-base": (0.4167, 0.8205),
    }
    for base, (exactitud, sobre) in esperado.items():
        r = _cargar(DOCS / f"{base}.json")
        assert (r["exactitud"], r["sobreingenieria"]["tasa"]) == (exactitud, sobre), base
```

**Verificación**
```bash
V=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V po-medicion-multilenguaje 1 --rojo '.venv/bin/pytest -q tests/test_medicion_regenerada.py'   # antes de generar
bash $V po-medicion-multilenguaje 1 '.venv/bin/pytest -q tests/test_medicion_regenerada.py'          # tras generar
```
Esperado en verde con el detector `6c359b20dbfe` instalado: **21 passed** (9 regenerados + 9 markdown + 2 + 1). Si
falta el detector, 18 passed y 3 skipped. El rojo falla con `FileNotFoundError` en los parámetros python y typescript.
Validado hoy en memoria: los `.md` PHP commiteados coinciden con `a_markdown` solo después de convertir los IC95 a
tuplas, y por eso el test incluye `_ic95_como_tuplas`.

Commit: `git commit --only -- docs/medicion/patron-oportuno-python.json docs/medicion/patron-oportuno-python.md docs/medicion/patron-oportuno-python-sombra.json docs/medicion/patron-oportuno-python-sombra.md docs/medicion/linea-base-python.json docs/medicion/linea-base-python.md docs/medicion/patron-oportuno-typescript.json docs/medicion/patron-oportuno-typescript.md docs/medicion/patron-oportuno-typescript-sombra.json docs/medicion/patron-oportuno-typescript-sombra.md docs/medicion/linea-base-typescript.json docs/medicion/linea-base-typescript.md tests/test_medicion_regenerada.py -m "Mide Python y TypeScript con el predictor, la sombra y la línea base, y agrega el test que regenera las nueve mediciones"`.

## Tarea 2 — Script reproducible `scripts/comparar_lenguajes.py` y `docs/medicion/comparacion-lenguajes.md`

**Archivos**
- Nuevo: `scripts/comparar_lenguajes.py`.
- Nuevo (generado por el script, **nunca a mano**): `docs/medicion/comparacion-lenguajes.md`.
- Nuevo: `tests/test_comparar_lenguajes.py`.

**Especificación de `scripts/comparar_lenguajes.py`**
- Docstring del módulo: `"""Genera docs/medicion/comparacion-lenguajes.md desde los JSON de medición de cada lenguaje."""`.
- Importa `from patron_oportuno.medir import wilson`. No usa más dependencias que la biblioteca estándar.
- Constantes:
  - `RAIZ = Path(__file__).resolve().parents[1]`
  - `LENGUAJES = ("php", "python", "typescript")`
  - `VARIANTES = (("patron-oportuno", "patron-oportuno{s}.json"), ("patron-oportuno (sombra)", "patron-oportuno{s}-sombra.json"), ("linea-base", "linea-base{s}.json"))`,
    donde `{s}` es `""` para php y `-<lenguaje>` para el resto.
- `ruta_medicion(directorio: Path, lenguaje: str, patron: str) -> Path`.
- `_fmt(valor)`: `None` → `"—"`, una lista → `str(tuple(valor))`, el resto → `str(valor)`.
- `_version(metadatos)`: `metadatos["version"]` si existe; si no, `f"sha256:{metadatos['sha256']}"`.
- `generar(directorio: Path) -> str`: función pura. Lee los nueve JSON en el orden lenguaje → variante (si falta uno,
  deja propagar `FileNotFoundError`) y devuelve **exactamente** este texto:
  ```
  # Comparación por lenguaje
  <vacía>
  Generado por `scripts/comparar_lenguajes.py` desde los JSON de `docs/medicion/`; no editar a mano.
  Intervalos IC95% de Wilson. Umbrales y reglas sin recalibrar por lenguaje.
  <vacía>
  ## Resumen
  <vacía>
  | Lenguaje | Predictor | Versión | Total | No analizados | Exactitud | IC95 exactitud | Sobreingeniería | Marcados / NINGUNA |
  | --- | --- | --- | ---: | ---: | ---: | --- | ---: | ---: |
  | {lenguaje} | {variante} | {_version} | {total} | {no_analizados} | {_fmt(exactitud)} | {_fmt(wilson(k, total))} | {_fmt(tasa)} | {marcados}/{casos} |   ← una por medición, k = sum(d["correcto"] for d in detalle)
  <vacía>
  ## Precisión y recall por etiqueta
  <vacía>
  | Lenguaje | Predictor | Etiqueta | TP | FP | FN | Casos | Precisión | IC95 precisión | Recall | IC95 recall |
  | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: | --- |
  | {lenguaje} | {variante} | {etiqueta} | {tp} | {fp} | {fn} | {n_casos} | {_fmt(precision)} | {_fmt(precision_ic95)} | {_fmt(recall)} | {_fmt(recall_ic95)} |   ← en el orden de por_etiqueta de cada JSON
  ```
  El texto termina con un `"\n"` final, sin líneas vacías extra.
- `main(argv: list[str] | None = None) -> int`: `argparse` con `--dir` (por defecto `RAIZ / "docs" / "medicion"`) y
  `--salida` (por defecto `<dir>/comparacion-lenguajes.md`). Escribe `generar(dir)` en UTF-8 y devuelve 0. Ante un
  `FileNotFoundError` imprime en stderr `falta la medición: <ruta>` y devuelve 2 sin escribir nada.
- `if __name__ == "__main__": raise SystemExit(main())`.

**Generar el documento**: `.venv/bin/python scripts/comparar_lenguajes.py`.

**Salida esperada en el resumen** (verificada en memoria hoy con los JSON de la Tarea 1):
```
| php | patron-oportuno | 0.0.1 | 60 | 0 | 0.7167 | (0.5923, 0.8149) | 0.0256 | 1/39 |
| php | patron-oportuno (sombra) | 0.0.1 | 60 | 0 | 0.7 | (0.5749, 0.801) | 0.0513 | 2/39 |
| php | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4167 | (0.3006, 0.5427) | 0.8205 | 32/39 |
| python | patron-oportuno | 0.1.0 | 60 | 0 | 0.65 | (0.5236, 0.7583) | 0.15 | 6/40 |
| python | patron-oportuno (sombra) | 0.1.0 | 60 | 0 | 0.65 | (0.5236, 0.7583) | 0.15 | 6/40 |
| python | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4667 | (0.3463, 0.5911) | 0.725 | 29/40 |
| typescript | patron-oportuno | 0.1.0 | 60 | 0 | 0.7833 | (0.6638, 0.8688) | 0.05 | 2/40 |
| typescript | patron-oportuno (sombra) | 0.1.0 | 60 | 0 | 0.7833 | (0.6638, 0.8688) | 0.05 | 2/40 |
| typescript | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4333 | (0.3157, 0.559) | 0.475 | 19/40 |
```
La tabla por etiqueta tiene 31 filas. Por ejemplo:
`| typescript | patron-oportuno | Extract Method | 6 | 4 | 7 | 13 | 0.6 | (0.3127, 0.8318) | 0.4615 | (0.2321, 0.7086) |` y
`| python | patron-oportuno | Command | 0 | 0 | 2 | 2 | — | — | 0.0 | (0.0, 0.6576) |`.
PHP muestra la versión `0.0.1` porque sus JSON commiteados no se regeneran (ver Fuera de alcance). La Tarea 1 demuestra
que con 0.1.0 dan las mismas métricas.

**Test (`tests/test_comparar_lenguajes.py`, listo para copiar)**
```python
import importlib.util
import json
from pathlib import Path

import pytest

RAIZ = Path(__file__).resolve().parents[1]
DOCS = RAIZ / "docs" / "medicion"


def _modulo():
    spec = importlib.util.spec_from_file_location("comparar_lenguajes", RAIZ / "scripts" / "comparar_lenguajes.py")
    modulo = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(modulo)
    return modulo


def _medicion(metadatos, precision=1.0, precision_ic95=(0.2065, 1.0)):
    return {
        "total": 2, "no_analizados": 0, "exactitud": 0.5,
        "sobreingenieria": {"casos": 1, "marcados": 1, "tasa": 1.0},
        "por_etiqueta": {"Extract Method": {
            "tp": 1, "fp": 0, "fn": 0, "n_casos": 1,
            "precision": precision, "precision_ic95": None if precision_ic95 is None else list(precision_ic95),
            "recall": 1.0, "recall_ic95": [0.2065, 1.0],
        }},
        "detalle": [{"correcto": True}, {"correcto": False}],
        "metadatos": metadatos,
    }


def _poblar(directorio: Path, omitir: str | None = None) -> None:
    nombres = []
    for lenguaje in ("php", "python", "typescript"):
        s = "" if lenguaje == "php" else f"-{lenguaje}"
        nombres += [f"patron-oportuno{s}.json", f"patron-oportuno{s}-sombra.json", f"linea-base{s}.json"]
    for nombre in nombres:
        if nombre == omitir:
            continue
        if nombre.startswith("linea-base"):
            m = _medicion({"fecha": "2026-11-22", "binario": "/x/det", "sha256": "abcdef123456"})
        elif nombre == "patron-oportuno-python.json":
            m = _medicion({"fecha": "2026-11-22", "binario": "patron-oportuno", "version": "9.9.9"},
                          precision=None, precision_ic95=None)
        else:
            m = _medicion({"fecha": "2026-11-22", "binario": "patron-oportuno", "version": "9.9.9"})
        (directorio / nombre).write_text(json.dumps(m, ensure_ascii=False), encoding="utf-8")


def test_generar_formato_exacto(tmp_path: Path):
    _poblar(tmp_path)
    md = _modulo().generar(tmp_path)
    lineas = md.splitlines()
    assert lineas[0] == "# Comparación por lenguaje"
    assert "Generado por `scripts/comparar_lenguajes.py` desde los JSON de `docs/medicion/`; no editar a mano." in lineas
    assert ("| Lenguaje | Predictor | Versión | Total | No analizados | Exactitud | IC95 exactitud | "
            "Sobreingeniería | Marcados / NINGUNA |") in lineas
    assert "| python | patron-oportuno | 9.9.9 | 2 | 0 | 0.5 | (0.0945, 0.9055) | 1.0 | 1/1 |" in lineas
    assert "| typescript | linea-base | sha256:abcdef123456 | 2 | 0 | 0.5 | (0.0945, 0.9055) | 1.0 | 1/1 |" in lineas
    assert ("| php | patron-oportuno (sombra) | Extract Method | 1 | 0 | 0 | 1 | 1.0 | (0.2065, 1.0) | "
            "1.0 | (0.2065, 1.0) |") in lineas
    assert "| python | patron-oportuno | Extract Method | 1 | 0 | 0 | 1 | — | — | 1.0 | (0.2065, 1.0) |" in lineas
    assert md.endswith(" |\n") and not md.endswith("\n\n")
    resumen = [x for x in lineas if x.startswith("| php |") or x.startswith("| python |") or x.startswith("| typescript |")]
    assert len(resumen) == 18  # 9 de resumen y 9 por etiqueta (una etiqueta por medición)
    orden = [x.split(" | ")[0:2] for x in resumen[:9]]
    assert orden == [["| php", "patron-oportuno"], ["| php", "patron-oportuno (sombra)"], ["| php", "linea-base"],
                     ["| python", "patron-oportuno"], ["| python", "patron-oportuno (sombra)"],
                     ["| python", "linea-base"], ["| typescript", "patron-oportuno"],
                     ["| typescript", "patron-oportuno (sombra)"], ["| typescript", "linea-base"]]


def test_generar_es_determinista(tmp_path: Path):
    _poblar(tmp_path)
    modulo = _modulo()
    assert modulo.generar(tmp_path) == modulo.generar(tmp_path)


def test_falta_una_medicion(tmp_path: Path, capsys):
    _poblar(tmp_path, omitir="linea-base-typescript.json")
    modulo = _modulo()
    with pytest.raises(FileNotFoundError):
        modulo.generar(tmp_path)
    salida = tmp_path / "c.md"
    assert modulo.main(["--dir", str(tmp_path), "--salida", str(salida)]) == 2
    assert not salida.exists()
    assert "falta la medición" in capsys.readouterr().err


def test_main_escribe_el_documento(tmp_path: Path):
    _poblar(tmp_path)
    modulo = _modulo()
    assert modulo.main(["--dir", str(tmp_path)]) == 0
    assert (tmp_path / "comparacion-lenguajes.md").read_text(encoding="utf-8") == modulo.generar(tmp_path)


def test_documento_commiteado_coincide_con_el_script():
    esperado = _modulo().generar(DOCS)
    assert (DOCS / "comparacion-lenguajes.md").read_text(encoding="utf-8") == esperado


def test_documento_commiteado_trae_las_cifras_medidas():
    texto = (DOCS / "comparacion-lenguajes.md").read_text(encoding="utf-8")
    for fila in (
        "| python | patron-oportuno | 0.1.0 | 60 | 0 | 0.65 | (0.5236, 0.7583) | 0.15 | 6/40 |",
        "| typescript | patron-oportuno | 0.1.0 | 60 | 0 | 0.7833 | (0.6638, 0.8688) | 0.05 | 2/40 |",
        "| php | patron-oportuno | 0.0.1 | 60 | 0 | 0.7167 | (0.5923, 0.8149) | 0.0256 | 1/39 |",
        "| python | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4667 | (0.3463, 0.5911) | 0.725 | 29/40 |",
        "| typescript | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4333 | (0.3157, 0.559) | 0.475 | 19/40 |",
    ):
        assert fila in texto
```

**Verificación**
```bash
V=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V po-medicion-multilenguaje 2 --rojo '.venv/bin/pytest -q tests/test_comparar_lenguajes.py'   # sin script
bash $V po-medicion-multilenguaje 2 '.venv/bin/python scripts/comparar_lenguajes.py && .venv/bin/pytest -q tests/test_comparar_lenguajes.py && git diff --exit-code docs/medicion/comparacion-lenguajes.md'
```
Esperado: `6 passed`. El orden es: script en verde, generar el `.md`, commitear (abajo) y recién entonces registrar
la segunda verificación. El `git diff --exit-code` tras regenerar prueba que el documento es reproducible.

Commit: `git commit --only -- scripts/comparar_lenguajes.py docs/medicion/comparacion-lenguajes.md tests/test_comparar_lenguajes.py -m "Agrega el script que compara las mediciones de PHP, Python y TypeScript y el documento que genera"`.

## Tarea final

```bash
V=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V po-medicion-multilenguaje final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'
bash $V po-medicion-multilenguaje final '.venv/bin/ruff check src tests scripts'
bash $V po-medicion-multilenguaje final 'red-team-fuzzer --base 020b4eb .'
bash $V po-medicion-multilenguaje final 'universal-pattern-detector --with-semgrep --base 020b4eb .'
bash $V po-medicion-multilenguaje final 'git diff --stat 020b4eb -- src corpus docs/medicion/patron-oportuno.json docs/medicion/patron-oportuno.md docs/medicion/patron-oportuno-sombra.json docs/medicion/patron-oportuno-sombra.md docs/medicion/linea-base.json docs/medicion/linea-base.md | wc -l | grep -qx 0'
```
El último comando comprueba que no se tocó `src/`, `corpus/` ni las mediciones PHP, es decir, que no hubo calibración.
Escribir `.superpowers/minimax/po-medicion-multilenguaje/reporte.md` con la tabla de números de la Tarea 2 y la
lectura del Diagnóstico (EM en Python con P 0.3333 y sobreingeniería 0.15; `Command` sin regla). Ese archivo está
autorizado.

## Fuera de alcance

- Cambiar umbrales (`reglas.UMBRALES`), reglas, extractores o el predictor, aunque Python salga peor que PHP. La
  calibración por lenguaje la decide César con casos nuevos, porque la partición abierta de PHP ya se usó.
- Agregar una regla para `Command`.
- Regenerar o reescribir los JSON y `.md` de PHP (`patron-oportuno*.json/.md`, `linea-base.json/.md`) para que digan
  `0.1.0` y la fecha nueva. Quedan como están; la Tarea 1 prueba que sus métricas no cambian.
- Cambiar `medir.py`: el título del `.md` sin lenguaje, una opción `--fecha` o la detección de lenguaje desde el JSONL.
- Editar `docs/medicion/comparacion-fase1.md` o los archivos de `calibracion-em-20261117/`.
- Instalar o actualizar `universal-pattern-detector`. Si su sha256 cambia, los tests de línea base se saltan.
- Push, PR o merge.

PLAN_LISTO
