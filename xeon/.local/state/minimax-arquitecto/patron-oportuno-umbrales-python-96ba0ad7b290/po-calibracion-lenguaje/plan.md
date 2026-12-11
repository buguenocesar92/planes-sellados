# Plan po-calibracion-lenguaje: umbrales de Extract Method por lenguaje (PROPUESTA)

Worktree `/home/cesar/.local/share/ai-worktrees/po-calibracion-lenguaje`, rama `feature/po-calibracion-lenguaje` desde `origin/develop` = `f65adde`. Paquete `patron-oportuno` (Hefesto). Decisión de César (22-nov): sombra hasta tener al menos 200 ediciones medidas y después calibrar por lenguaje. Ya hay 752. Esto es una **PROPUESTA**: termina en un PR en borrador hacia `develop` y no se mergea sin que César lo apruebe.

Todos los comandos se corren desde la raíz del worktree con rutas `.venv/bin/...`. Commits en español con `git commit --only -- <rutas>`, sin atribución a IA.

## Diagnóstico

- `src/patron_oportuno/reglas.py:29-46`: hay un solo diccionario `UMBRALES`, calibrado con el corpus PHP el 17-nov (`frag_entradas=3`, `frag_salidas=2`, `frag_sent=6`, `em_exigir_x2=False`).
- `src/patron_oportuno/reglas.py:91-94`: `evaluar(extraccion, umbrales=None)` copia `UMBRALES` y no mira `extraccion["lenguaje"]`.
- Los extractores ya dicen el lenguaje: `php.py:868` (`"php"`), `python.py:923` (`"python"`) y `typescript.py:938` (`"tsx" if tsx else "typescript"`). **`tsx` tiene que tratarse como `typescript`.**
- Todos los que llaman a `evaluar` le pasan solo la extracción, así que heredarán los umbrales por lenguaje sin tocarlos: `predictor.py:13`, `cli.py:133`, `hook.py:225`, `revision.py:197`, `revision.py:522` y `flanco.py:537`.
- `src/patron_oportuno/flanco.py:19,105`: `aplicar()` arma `limites` con `UMBRALES` y con eso calcula `metricas()` (`flanco.py:66` usa `frag_sent` para `dup_hash`) y `rearma()`. Si Python usa otro `frag_sent`, la regla y la histéresis del flanco quedan desalineadas: `dup_hash` se calcula con 6 mientras la regla dispara con 4, el flanco se rearma con la regla todavía arriba y avisa de nuevo. Hay que usar los umbrales del lenguaje de `medicion.extraccion`.
- `src/patron_oportuno/estado.py:155-162`: `catalogo()` es la huella que invalida el estado guardado y hoy solo incluye `UMBRALES`. Si cambia un override por lenguaje, la huella tiene que cambiar. Esto obliga a ajustar el valor esperado en `tests/test_estado.py:76-78`, que es la **única** edición de un test existente en la Tarea 1 y está justificada.
- `src/patron_oportuno/revision.py:418-419`: `_crecio` llama a `metricas(…, UMBRALES)`, pero solo lee `n_sent`, `n_nodos`, `bytes` y `n_params`, que no dependen de los umbrales. No se toca.
- La calibración PHP está en `docs/medicion/calibracion-em-20261117/`:
  - `experimento.py:136-137` parte por `origen`: calibración = `propio` (30 casos), prueba = `abierto` (30 casos de koel, bookstack y laravelio).
  - `barrido.py:1-8,167-181`: la rejilla es `frag_entradas {3,4,6} × frag_salidas {1,2} × frag_sent {6,4} × X2 {sí,no} × bloques {no,sí}`. El criterio es el máximo F1 de EM con sobreingeniería ≤ 0.10 en calibración. El desempate prefiere la más estricta: menos marcados, X2 sí, entradas menor, salidas menor, sentencias mayor.
  - `final.py` mide una sola vez en prueba.
  - `experimento.py:19` fija `RAIZ=/tmp/ai-worktrees/...` y el extractor «bloques» es solo PHP (y se descartó), así que no se puede reutilizar. El script nuevo usa el pipeline de producción (`extractor_para` + `leer_fuente` + `evaluar`).
- Los corpus de Python y TypeScript tienen la misma forma: 60 casos cada uno, 30 `propio` y 30 `abierto`. Los `abierto` son 3 repos públicos por lenguaje: Python healthchecks, linkding y changedetection; TS excalidraw, umami y verdaccio. Los casos `abierto` no traen la clave `repo` y el repo sale de `id.split("-")[1]`.
- `scripts/comparar_lenguajes.py:53` escribe «Umbrales y reglas sin recalibrar por lenguaje.», que dejará de ser cierto.
- Cifras fijadas por tests que cambian con la propuesta: `tests/test_medicion_regenerada.py:146-158` (`patron-oportuno-python` = `(0.65, 0.15)`) y `tests/test_comparar_lenguajes.py:102-110` (fila de Python). El docstring del test dice «si cambian, es una decisión de calibración», que es justo este caso.
- `README.md:138-141`: la viñeta «Calibración por lenguaje pendiente» hay que actualizarla.

### Barrido ya ejecutado por el arquitecto (salida esperada)

El script de la Tarea 2 se ejecutó en memoria con el venv del worktree a `f65adde`; tarda unos 5 s. El control de PHP reproduce exactamente la calibración vigente (3, 2, 6, sin X2), lo que valida que la metodología se replica con el pipeline de producción.

| Lenguaje | Elegida en calibración | Adoptada | Calibración F1 EM (PHP → elegida) | Prueba EM P / R / F1 (PHP → elegida) | Prueba sobreingeniería | Completo EM P / R, sobreingeniería |
| --- | --- | --- | --- | --- | --- | --- |
| php (control) | ent 3, sal 2, sent 6, X2 no | no (coincide) | 0.4 → 0.4 | 1.0 / 0.25 / 0.4 (igual) | 0/19 (igual) | 0.8 / 0.2667, 1/39 (igual) |
| python | **ent 6, sal 1, sent 4, X2 sí** | **sí** | 0.0 → 0.5455 | 0.6 / 0.5 / 0.5455 → **0.8 / 0.6667 / 0.7273** | 2/20 → **0/20** | 0.3333 / 0.25, 6/40 → **0.7 / 0.5833, 2/40**; exactitud 0.65 → 0.7833 |
| typescript | ent 6, sal 1, sent 4, X2 sí | **no** | 0.5 → 0.6154 | 0.6 / 0.5 / 0.5455 → 0.5556 / 0.8333 / 0.6667 | 2/20 → **4/20 (0.2 > 0.10)** | sin cambio: 0.6 / 0.4615, 2/40 |

Desglose por repo en prueba (casos NINGUNA marcados, PHP → elegida):
- Python: changedetection 0 → 0 (EM fp 0 → 1, en un caso `Command`, no en uno NINGUNA), healthchecks 0 → 0 (EM tp 1 → 2), linkding 2 → 0. La mejora se sostiene en los tres repos.
- TS: excalidraw 1 → 2, umami 1 → 2, verdaccio 0 → 0. La elegida en calibración duplica la sobreingeniería en los dos repos con casos NINGUNA. **No sobrevive a la partición, así que TypeScript hereda PHP.**

Advertencias que el PR tiene que decir:
- Las muestras son chicas: 6 casos EM por partición en Python y los IC95 son anchos.
- En la calibración de Python la elegida queda justo en el límite de sobreingeniería (2/20 = 0.10).
- La regla de adopción la formulé después de ver el barrido de calibración y antes de fijar este plan. Sus tres condiciones en prueba son: (a) el F1 de EM sube respecto de PHP, (b) la sobreingeniería queda ≤ 0.10 y (c) ningún repo marca más casos NINGUNA.

**Alcance resultante:** se adopta un override solo para Python. TypeScript y PHP quedan en `{}`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es una tabla de datos (override por lenguaje sobre un diccionario base) y una función pura de búsqueda. No hay comportamiento que varíe por lenguaje, solo números. Un Strategy por lenguaje (https://refactoring.guru/es/design-patterns/strategy) sería sobreingeniería: la regla de Refactoring Guru pide variantes de algoritmo, no variantes de parámetros.

## Tarea 1: soporte de umbrales por lenguaje (sin cambiar comportamiento)

Archivos: `src/patron_oportuno/reglas.py`, `src/patron_oportuno/flanco.py`, `src/patron_oportuno/estado.py`, `tests/test_estado.py` (solo el valor esperado del catálogo), nuevo `tests/test_umbrales_lenguaje.py`.

Especificación:

1. En `reglas.py`, justo después de `UMBRALES` (que **no se toca**, ni un valor ni una clave):
   ```python
   # Overrides sobre UMBRALES (calibrados con PHP). Un lenguaje sin override usa exactamente los
   # de PHP. Calibración por lenguaje: docs/medicion/calibracion-lenguajes-20261123/.
   UMBRALES_POR_LENGUAJE = {
       "php": {},
       "python": {},
       "typescript": {},
   }

   _ALIAS_LENGUAJE = {"tsx": "typescript"}


   def umbrales_para(lenguaje):
       """Umbrales efectivos de un lenguaje: los de PHP más su override; desconocido = PHP."""
       clave = str(lenguaje or "")
       clave = _ALIAS_LENGUAJE.get(clave, clave)
       return {**UMBRALES, **UMBRALES_POR_LENGUAJE.get(clave, {})}
   ```
   En la Tarea 1 los tres overrides quedan **vacíos**. Los valores de Python entran en la Tarea 3.
2. `evaluar()`: reemplazar `limites = dict(UMBRALES)` por `limites = umbrales_para(extraccion.get("lenguaje"))`. El resto queda igual: `umbrales` explícitos siguen ganando con `limites.update(umbrales)`. La firma `evaluar(extraccion, umbrales=None)` no cambia.
3. `flanco.py`: en `aplicar()`, `limites = {**umbrales_para((medicion.extraccion or {}).get("lenguaje")), **(umbrales or {})}`. Cambiar la importación de la línea 19 a `from .reglas import umbrales_para`. Si `UMBRALES` queda sin uso, quitarlo para que ruff no marque F401.
4. `estado.py`: en `catalogo()`, agregar `"umbrales_por_lenguaje": UMBRALES_POR_LENGUAJE` al diccionario `datos` e importarlo junto a `UMBRALES`.
5. `tests/test_estado.py:77`: el `datos` esperado pasa a ser `{"umbrales": UMBRALES, "umbrales_por_lenguaje": UMBRALES_POR_LENGUAJE, "motivos": sorted(MOTIVOS), "activas": list(estado.REGLAS_HOOK)}`, importando `UMBRALES_POR_LENGUAJE` en la línea 13. No se toca nada más de ese archivo.

Test nuevo `tests/test_umbrales_lenguaje.py` (completo):

```python
"""Umbrales por lenguaje: PHP intacto, overrides acotados a su lenguaje y huella del estado."""

import pytest

from patron_oportuno import estado, flanco
from patron_oportuno.reglas import UMBRALES, UMBRALES_POR_LENGUAJE, evaluar, umbrales_para

# Copia literal de reglas.UMBRALES en f65adde: los umbrales de PHP no se mueven en esta rama.
PHP_CALIBRADO = {
    "em_sent": 25, "em_nodos": 500, "em_bytes": 4000, "frag_sent": 6, "frag_entradas": 3,
    "frag_salidas": 2, "frag_profundidad": 3, "em_exigir_x2": False, "declarativo": 0.8,
    "op_params": 5, "op_obligatorios": 5, "op_juntos": 3, "op_grupo": 3, "op_funciones": 3,
    "desp_brazos": 3, "desp_sitios": 2,
}


def u(**k):
    base = dict(simbolo="C::m", tipo="metodo", linea_inicio=10, linea_fin=60, confiable=True,
                es_constructor=False, n_sent=30, n_nodos=50, bytes=300, parametros=[],
                despachos=[], fragmentos=[], declarativo=0.0, usos_conjuntos_max=0)
    base.update(k)
    return base


def f(li, lf, n=6, ent=1, sal=0, prof=1, h="aaaaaaaaaaaa"):
    return dict(linea_inicio=li, linea_fin=lf, n_sent=n, profundidad=prof,
                entradas=ent, salidas=sal, ancla="rama", hash=h)


def ex(lenguaje, *unidades):
    return {"lenguaje": lenguaje, "tiene_error": False, "primera_linea_error": None,
            "unidades": list(unidades)}


def em(extraccion, umbrales=None):
    return [v for v in evaluar(extraccion, umbrales) if v["regla"] == "extract_method"]


def test_php_conserva_exactamente_los_umbrales():
    assert UMBRALES == PHP_CALIBRADO
    assert UMBRALES_POR_LENGUAJE["php"] == {}
    assert umbrales_para("php") == PHP_CALIBRADO


def test_claves_de_lenguaje_y_overrides_validos():
    assert set(UMBRALES_POR_LENGUAJE) == {"php", "python", "typescript"}
    for override in UMBRALES_POR_LENGUAJE.values():
        assert set(override) <= set(UMBRALES)


@pytest.mark.parametrize("lenguaje", ["python", "typescript", "tsx"])
def test_sin_override_hereda_php(monkeypatch, lenguaje):
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "python", {})
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "typescript", {})
    assert umbrales_para(lenguaje) == PHP_CALIBRADO


@pytest.mark.parametrize("lenguaje", [None, "", "rust", 3])
def test_lenguaje_desconocido_usa_php(lenguaje):
    assert umbrales_para(lenguaje) == PHP_CALIBRADO


def test_umbrales_para_devuelve_una_copia():
    umbrales_para("python")["frag_sent"] = 99
    assert UMBRALES["frag_sent"] == 6
    assert UMBRALES_POR_LENGUAJE["python"].get("frag_sent") != 99


def test_override_se_aplica_solo_a_su_lenguaje(monkeypatch):
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "python", {"frag_sent": 4})
    unidad = u(fragmentos=[f(12, 20, n=4)])
    (py,) = em(ex("python", unidad))
    (php,) = em(ex("php", unidad))
    assert (py["veredicto"], py["motivo"]) == ("conviene", "bloques_separables")
    assert (php["veredicto"], php["motivo"]) == ("no_conviene", "sin_bloques_separables")


def test_tsx_usa_el_override_de_typescript(monkeypatch):
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "typescript", {"frag_sent": 4})
    (v,) = em(ex("tsx", u(fragmentos=[f(12, 20, n=4)])))
    assert v["veredicto"] == "conviene"


def test_umbrales_explicitos_ganan_al_override(monkeypatch):
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "python", {"frag_sent": 4})
    (v,) = em(ex("python", u(fragmentos=[f(12, 20, n=4)])), {"frag_sent": 6})
    assert v["motivo"] == "sin_bloques_separables"


def test_extraccion_sin_lenguaje_sigue_como_php():
    (v,) = em({"unidades": [u(fragmentos=[f(12, 20, n=4)])]})
    assert v["motivo"] == "sin_bloques_separables"


def _metricas_guardadas(lenguaje):
    e = estado.nuevo_estado("refs/heads/main", "a" * 40, 1)
    frag = {"n_sent": 4, "hash": "abc"}
    unidad = {"simbolo": "m", "linea_inicio": 1, "linea_fin": 30, "confiable": True, "n_sent": 10,
              "n_nodos": 50, "bytes": 200, "parametros": [], "fragmentos": [frag, dict(frag)]}
    medicion = flanco.Medicion(1, "0" * 16, ex(lenguaje, unidad), [])
    flanco.aplicar(e, "a.py", medicion, flanco.BASE_CERO, "a" * 40)
    return e["archivos"]["a.py"]["simbolos"][estado.hash_corto("m")]["metricas"]


def test_flanco_mide_con_los_umbrales_del_lenguaje(monkeypatch):
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "python", {"frag_sent": 4})
    assert _metricas_guardadas("python")["dup_hash"] is True
    assert _metricas_guardadas("php")["dup_hash"] is False


def test_catalogo_cambia_si_cambia_un_override(monkeypatch):
    antes = estado.catalogo()
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "typescript", {"frag_sent": 5})
    assert estado.catalogo() != antes
```

Rojo (antes de implementar): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje 1 --rojo '.venv/bin/pytest -q tests/test_umbrales_lenguaje.py'`

Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje 1 '.venv/bin/pytest -q tests/test_umbrales_lenguaje.py tests/test_estado.py tests/test_calibracion.py tests/test_reglas.py tests/test_reglas_extra.py tests/test_flanco.py tests/test_medicion_regenerada.py tests/test_comparar_lenguajes.py'`. En esta tarea `test_medicion_regenerada` y `test_comparar_lenguajes` tienen que seguir verdes **sin regenerar nada**, porque los overrides están vacíos.

Commit: `git commit --only -- src/patron_oportuno/reglas.py src/patron_oportuno/flanco.py src/patron_oportuno/estado.py tests/test_estado.py tests/test_umbrales_lenguaje.py -m "Umbrales por lenguaje sobre los de PHP, aún sin overrides: permite calibrar Python y TypeScript sin mover PHP"`

## Tarea 2: barrido reproducible por lenguaje

Archivos nuevos: `docs/medicion/calibracion-lenguajes-20261123/barrido.py`, `barrido.json`, `final.json` y `final.txt` (los tres últimos los genera el script) y `tests/test_calibracion_lenguajes.py`.

`barrido.py` (copiar tal cual; el arquitecto lo ejecutó y pasa `ruff check`):

```python
"""Barrido de umbrales de Extract Method por lenguaje (Python y TypeScript, con PHP de control).

Misma metodología que docs/medicion/calibracion-em-20261117/barrido.py (PHP):
- Partición: calibración = origen «propio» (30 casos); prueba = origen «abierto» (30 casos de
  3 repositorios públicos). Los umbrales se eligen SOLO en calibración; prueba se mide una vez.
- Rejilla fija: frag_entradas {3,4,6} x frag_salidas {1,2} x frag_sent {6,4} x X2 {sí,no} = 24.
  La dimensión «bloques» de PHP no se repite: era un extractor experimental solo PHP y quedó
  descartada en aquella calibración.
- Criterio: máximo F1(Extract Method) sujeto a sobreingeniería <= 0.10 en calibración.
  Desempate (más estricta): menos casos marcados; X2 sí > no; entradas menor; salidas menor;
  sentencias mayor.
- Adopción: la elegida se adopta solo si en prueba (a) F1 EM sube respecto de los umbrales PHP,
  (b) la sobreingeniería queda <= 0.10 y (c) ningún repositorio de prueba marca más casos
  NINGUNA que con los umbrales PHP. Si no, el lenguaje hereda los umbrales PHP.
- Control: PHP se barre igual y debe reproducir los umbrales vigentes (3, 2, 6, sin X2).

Uso: .venv/bin/python docs/medicion/calibracion-lenguajes-20261123/barrido.py [--salida DIR]
Escribe barrido.json, final.json y final.txt sin fechas: la salida es determinista.
"""

from __future__ import annotations

import argparse
import itertools
import json
from pathlib import Path

from patron_oportuno.lenguajes import extractor_para
from patron_oportuno.medir import cargar_casos, medir
from patron_oportuno.reglas import UMBRALES, evaluar
from patron_oportuno.seguro import leer_fuente

AQUI = Path(__file__).resolve().parent
RAIZ = AQUI.parents[2]
LENGUAJES = ("php", "python", "typescript")
CLAVES = ("frag_entradas", "frag_salidas", "frag_sent", "em_exigir_x2")
REJILLA = tuple(itertools.product((3, 4, 6), (1, 2), (6, 4), (True, False)))
SOBRE_MAX = 0.10
ACTUAL = {clave: UMBRALES[clave] for clave in CLAVES}


def _repo(caso: dict) -> str:
    return caso.get("repo") or caso["id"].split("-")[1]


def _hacer_predictor(raiz: Path, configuracion: dict, cache: dict):
    umbrales = {**UMBRALES, **configuracion}

    def predecir(caso: dict) -> list[dict]:
        if caso["id"] not in cache:
            ruta = raiz / caso["fuente"]
            lectura = leer_fuente(ruta, raiz)
            cache[caso["id"]] = extractor_para(ruta)(lectura.contenido) if lectura.ok else None
        extraccion = cache[caso["id"]]
        if extraccion is None:
            return [{"veredicto": "no_analizado", "motivo": "lectura"}]
        return evaluar(extraccion, umbrales)

    return predecir


def _em(medicion: dict) -> dict:
    em = medicion["por_etiqueta"].get("Extract Method", {})
    tp, fp, fn = em.get("tp", 0), em.get("fp", 0), em.get("fn", 0)
    denominador = 2 * tp + fp + fn
    return {"tp": tp, "fp": fp, "fn": fn, "precision": em.get("precision"),
            "recall": em.get("recall"), "f1": round(2 * tp / denominador, 4) if denominador else 0.0}


def _resumen(medicion: dict) -> dict:
    return {
        "total": medicion["total"],
        "exactitud": medicion["exactitud"],
        "sobreingenieria": medicion["sobreingenieria"],
        "marcados_total": sum(bool(d["predichas"]) for d in medicion["detalle"]),
        "em": _em(medicion),
        "errores": [[d["id"], d["etiqueta"], sorted(d["predichas"])]
                    for d in medicion["detalle"] if not d["correcto"]],
    }


def _configuracion(fila: dict) -> dict:
    return {clave: fila[clave] for clave in CLAVES}


def _barrer(calibracion: list[dict], raiz: Path, cache: dict) -> list[dict]:
    filas = []
    for entradas, salidas, sentencias, x2 in REJILLA:
        configuracion = dict(zip(CLAVES, (entradas, salidas, sentencias, x2)))
        r = _resumen(medir(calibracion, _hacer_predictor(raiz, configuracion, cache)))
        filas.append({**configuracion, **r["em"], "sobre": r["sobreingenieria"]["tasa"],
                      "sobre_marcados": r["sobreingenieria"]["marcados"],
                      "exactitud": r["exactitud"], "marcados_total": r["marcados_total"]})
    return filas


def _orden(filas: list[dict]) -> list[dict]:
    validas = [f for f in filas if f["sobre"] <= SOBRE_MAX]
    return sorted(validas, key=lambda f: (-f["f1"], f["marcados_total"], not f["em_exigir_x2"],
                                          f["frag_entradas"], f["frag_salidas"], -f["frag_sent"]))


def _por_repo(prueba: list[dict], predictores: dict) -> dict:
    salida = {}
    for repo in sorted({_repo(c) for c in prueba}):
        subconjunto = [c for c in prueba if _repo(c) == repo]
        salida[repo] = {}
        for nombre, predictor in predictores.items():
            r = _resumen(medir(subconjunto, predictor))
            salida[repo][nombre] = {"total": r["total"],
                                    "ninguna_marcados": r["sobreingenieria"]["marcados"],
                                    "em": {k: r["em"][k] for k in ("tp", "fp", "fn")}}
    return salida


def _adopcion(prueba_elegida: dict, prueba_actual: dict, por_repo: dict, elegida: dict) -> tuple[bool, str]:
    if elegida == ACTUAL:
        return False, "la elegida coincide con los umbrales PHP"
    if prueba_elegida["em"]["f1"] <= prueba_actual["em"]["f1"]:
        return False, "F1 EM en prueba no sube respecto de PHP"
    if prueba_elegida["sobreingenieria"]["tasa"] > SOBRE_MAX:
        return False, f"sobreingeniería en prueba {prueba_elegida['sobreingenieria']['tasa']} > {SOBRE_MAX}"
    peores = [repo for repo, v in por_repo.items()
              if v["elegida"]["ninguna_marcados"] > v["actual"]["ninguna_marcados"]]
    if peores:
        return False, "marca más casos NINGUNA en " + ", ".join(peores)
    return True, "mejora en prueba y no empeora ningún repositorio"


def calcular(raiz: Path = RAIZ) -> dict:
    barrido, final = {}, {}
    for lenguaje in LENGUAJES:
        cache: dict = {}
        casos = cargar_casos(raiz / "corpus" / f"casos-{lenguaje}.jsonl")
        calibracion = [c for c in casos if c["origen"] == "propio"]
        prueba = [c for c in casos if c["origen"] == "abierto"]
        filas = _barrer(calibracion, raiz, cache)
        orden = _orden(filas)
        elegida = _configuracion(orden[0])
        predictores = {"elegida": _hacer_predictor(raiz, elegida, cache),
                       "actual": _hacer_predictor(raiz, ACTUAL, cache)}
        mediciones = {
            particion: {nombre: _resumen(medir(subconjunto, p)) for nombre, p in predictores.items()}
            for particion, subconjunto in (("calibracion", calibracion), ("prueba", prueba),
                                           ("completo", casos))
        }
        por_repo = _por_repo(prueba, predictores)
        adoptada, motivo = _adopcion(mediciones["prueba"]["elegida"], mediciones["prueba"]["actual"],
                                     por_repo, elegida)
        barrido[lenguaje] = {"todas": filas, "orden_validas": orden}
        final[lenguaje] = {"elegida": elegida, "adoptada": adoptada, "motivo": motivo,
                           "propuesta": elegida if adoptada else {}, **mediciones,
                           "prueba_por_repo": por_repo}
    resultado = {"actual": ACTUAL, "barrido": barrido, "final": final}
    return json.loads(json.dumps(resultado, ensure_ascii=False))


def _linea(nombre: str, r: dict) -> str:
    s, em = r["sobreingenieria"], r["em"]
    return (f"  {nombre:8s} exactitud {r['exactitud']} | sobre {s['marcados']}/{s['casos']} ({s['tasa']}) | "
            f"EM tp {em['tp']} fp {em['fp']} fn {em['fn']} P {em['precision']} R {em['recall']} F1 {em['f1']}")


def texto(resultado: dict) -> str:
    lineas = [f"umbrales PHP vigentes: {resultado['actual']}"]
    for lenguaje in LENGUAJES:
        f = resultado["final"][lenguaje]
        validas = len(resultado["barrido"][lenguaje]["orden_validas"])
        lineas.append(f"== {lenguaje}: elegida en calibración {f['elegida']} ({validas}/{len(REJILLA)} válidas)")
        lineas.append(f"  adoptada: {'sí' if f['adoptada'] else 'no'} ({f['motivo']})")
        for particion in ("calibracion", "prueba", "completo"):
            lineas.append(f" {particion}")
            for nombre in ("elegida", "actual"):
                lineas.append(_linea(nombre, f[particion][nombre]))
        for repo, v in f["prueba_por_repo"].items():
            lineas.append(f"  prueba {repo}: NINGUNA marcados {v['actual']['ninguna_marcados']} -> "
                          f"{v['elegida']['ninguna_marcados']} | EM {v['actual']['em']} -> {v['elegida']['em']}")
    return "\n".join(lineas) + "\n"


def escribir(resultado: dict, salida: Path) -> None:
    salida.mkdir(parents=True, exist_ok=True)
    (salida / "barrido.json").write_text(
        json.dumps(resultado["barrido"], ensure_ascii=False, indent=1) + "\n", encoding="utf-8")
    (salida / "final.json").write_text(
        json.dumps({"actual": resultado["actual"], "final": resultado["final"]},
                   ensure_ascii=False, indent=1) + "\n", encoding="utf-8")
    (salida / "final.txt").write_text(texto(resultado), encoding="utf-8")


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    parser.add_argument("--salida", type=Path, default=AQUI)
    args = parser.parse_args(argv)
    escribir(calcular(), args.salida)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Generar las salidas: `.venv/bin/python docs/medicion/calibracion-lenguajes-20261123/barrido.py`. La salida esperada de `final.txt` es exactamente esta:

```text
umbrales PHP vigentes: {'frag_entradas': 3, 'frag_salidas': 2, 'frag_sent': 6, 'em_exigir_x2': False}
== php: elegida en calibración {'frag_entradas': 3, 'frag_salidas': 2, 'frag_sent': 6, 'em_exigir_x2': False} (22/24 válidas)
  adoptada: no (la elegida coincide con los umbrales PHP)
 calibracion
  elegida  exactitud 0.7333 | sobre 1/20 (0.05) | EM tp 2 fp 1 fn 5 P 0.6667 R 0.2857 F1 0.4
  actual   exactitud 0.7333 | sobre 1/20 (0.05) | EM tp 2 fp 1 fn 5 P 0.6667 R 0.2857 F1 0.4
 prueba
  elegida  exactitud 0.7 | sobre 0/19 (0.0) | EM tp 2 fp 0 fn 6 P 1.0 R 0.25 F1 0.4
  actual   exactitud 0.7 | sobre 0/19 (0.0) | EM tp 2 fp 0 fn 6 P 1.0 R 0.25 F1 0.4
 completo
  elegida  exactitud 0.7167 | sobre 1/39 (0.0256) | EM tp 4 fp 1 fn 11 P 0.8 R 0.2667 F1 0.4
  actual   exactitud 0.7167 | sobre 1/39 (0.0256) | EM tp 4 fp 1 fn 11 P 0.8 R 0.2667 F1 0.4
  prueba bookstack: NINGUNA marcados 0 -> 0 | EM {'tp': 1, 'fp': 0, 'fn': 2} -> {'tp': 1, 'fp': 0, 'fn': 2}
  prueba koel: NINGUNA marcados 0 -> 0 | EM {'tp': 1, 'fp': 0, 'fn': 3} -> {'tp': 1, 'fp': 0, 'fn': 3}
  prueba laravelio: NINGUNA marcados 0 -> 0 | EM {'tp': 0, 'fp': 0, 'fn': 1} -> {'tp': 0, 'fp': 0, 'fn': 1}
== python: elegida en calibración {'frag_entradas': 6, 'frag_salidas': 1, 'frag_sent': 4, 'em_exigir_x2': True} (12/24 válidas)
  adoptada: sí (mejora en prueba y no empeora ningún repositorio)
 calibracion
  elegida  exactitud 0.7667 | sobre 2/20 (0.1) | EM tp 3 fp 2 fn 3 P 0.6 R 0.5 F1 0.5455
  actual   exactitud 0.6 | sobre 4/20 (0.2) | EM tp 0 fp 4 fn 6 P 0.0 R 0.0 F1 0.0
 prueba
  elegida  exactitud 0.8 | sobre 0/20 (0.0) | EM tp 4 fp 1 fn 2 P 0.8 R 0.6667 F1 0.7273
  actual   exactitud 0.7 | sobre 2/20 (0.1) | EM tp 3 fp 2 fn 3 P 0.6 R 0.5 F1 0.5455
 completo
  elegida  exactitud 0.7833 | sobre 2/40 (0.05) | EM tp 7 fp 3 fn 5 P 0.7 R 0.5833 F1 0.6364
  actual   exactitud 0.65 | sobre 6/40 (0.15) | EM tp 3 fp 6 fn 9 P 0.3333 R 0.25 F1 0.2857
  prueba changedetection: NINGUNA marcados 0 -> 0 | EM {'tp': 2, 'fp': 0, 'fn': 0} -> {'tp': 2, 'fp': 1, 'fn': 0}
  prueba healthchecks: NINGUNA marcados 0 -> 0 | EM {'tp': 1, 'fp': 0, 'fn': 1} -> {'tp': 2, 'fp': 0, 'fn': 0}
  prueba linkding: NINGUNA marcados 2 -> 0 | EM {'tp': 0, 'fp': 2, 'fn': 2} -> {'tp': 0, 'fp': 0, 'fn': 2}
== typescript: elegida en calibración {'frag_entradas': 6, 'frag_salidas': 1, 'frag_sent': 4, 'em_exigir_x2': True} (18/24 válidas)
  adoptada: no (sobreingeniería en prueba 0.2 > 0.1)
 calibracion
  elegida  exactitud 0.8 | sobre 0/20 (0.0) | EM tp 4 fp 2 fn 3 P 0.6667 R 0.5714 F1 0.6154
  actual   exactitud 0.7667 | sobre 0/20 (0.0) | EM tp 3 fp 2 fn 4 P 0.6 R 0.4286 F1 0.5
 prueba
  elegida  exactitud 0.8 | sobre 4/20 (0.2) | EM tp 5 fp 4 fn 1 P 0.5556 R 0.8333 F1 0.6667
  actual   exactitud 0.8 | sobre 2/20 (0.1) | EM tp 3 fp 2 fn 3 P 0.6 R 0.5 F1 0.5455
 completo
  elegida  exactitud 0.8 | sobre 4/40 (0.1) | EM tp 9 fp 6 fn 4 P 0.6 R 0.6923 F1 0.6429
  actual   exactitud 0.7833 | sobre 2/40 (0.05) | EM tp 6 fp 4 fn 7 P 0.6 R 0.4615 F1 0.5217
  prueba excalidraw: NINGUNA marcados 1 -> 2 | EM {'tp': 2, 'fp': 1, 'fn': 1} -> {'tp': 3, 'fp': 2, 'fn': 0}
  prueba umami: NINGUNA marcados 1 -> 2 | EM {'tp': 1, 'fp': 1, 'fn': 2} -> {'tp': 2, 'fp': 2, 'fn': 1}
  prueba verdaccio: NINGUNA marcados 0 -> 0 | EM {'tp': 0, 'fp': 0, 'fn': 0} -> {'tp': 0, 'fp': 0, 'fn': 0}
```

Si `final.txt` sale distinto, **parar y reportar**. No ajustar la rejilla, el criterio ni la regla de adopción para que coincida.

Test nuevo `tests/test_calibracion_lenguajes.py` (completo):

```python
"""El barrido por lenguaje es reproducible y sigue la metodología de la calibración PHP."""

import importlib.util
import json
from pathlib import Path

import pytest

RAIZ = Path(__file__).resolve().parents[1]
DIR = RAIZ / "docs" / "medicion" / "calibracion-lenguajes-20261123"


def _modulo():
    spec = importlib.util.spec_from_file_location("barrido_lenguajes", DIR / "barrido.py")
    modulo = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(modulo)
    return modulo


@pytest.fixture(scope="module")
def corrida():
    modulo = _modulo()
    return modulo, modulo.calcular()


def _json(nombre):
    return json.loads((DIR / nombre).read_text(encoding="utf-8"))


def test_reproduce_final_json(corrida):
    _, r = corrida
    assert _json("final.json") == {"actual": r["actual"], "final": r["final"]}


def test_reproduce_barrido_json(corrida):
    _, r = corrida
    assert _json("barrido.json") == r["barrido"]


def test_final_txt_sale_del_resultado(corrida):
    modulo, r = corrida
    assert (DIR / "final.txt").read_text(encoding="utf-8") == modulo.texto(r)


def test_escribir_es_determinista_byte_a_byte(corrida, tmp_path):
    modulo, r = corrida
    modulo.escribir(r, tmp_path)
    for nombre in ("barrido.json", "final.json", "final.txt"):
        assert (tmp_path / nombre).read_bytes() == (DIR / nombre).read_bytes(), nombre


def test_metodologia_de_la_calibracion_php(corrida):
    modulo, r = corrida
    assert len(modulo.REJILLA) == 24 and modulo.SOBRE_MAX == 0.10
    for lenguaje in ("php", "python", "typescript"):
        b, f = r["barrido"][lenguaje], r["final"][lenguaje]
        assert len(b["todas"]) == 24
        assert all(fila["sobre"] <= 0.10 for fila in b["orden_validas"])
        assert f["elegida"] == {k: b["orden_validas"][0][k] for k in modulo.CLAVES}
        assert f["calibracion"]["elegida"]["total"] == 30
        assert f["prueba"]["elegida"]["total"] == 30
        assert sum(v["elegida"]["total"] for v in f["prueba_por_repo"].values()) == 30


def test_control_php_reproduce_la_calibracion_vigente(corrida):
    _, r = corrida
    php = r["final"]["php"]
    assert php["elegida"] == {"frag_entradas": 3, "frag_salidas": 2, "frag_sent": 6, "em_exigir_x2": False}
    assert php["adoptada"] is False and php["propuesta"] == {}
    assert php["prueba"]["elegida"] == php["prueba"]["actual"]


def test_resultado_del_barrido(corrida):
    _, r = corrida
    py, ts = r["final"]["python"], r["final"]["typescript"]
    assert py["elegida"] == {"frag_entradas": 6, "frag_salidas": 1, "frag_sent": 4, "em_exigir_x2": True}
    assert py["adoptada"] is True and py["propuesta"] == py["elegida"]
    assert (py["prueba"]["actual"]["em"]["f1"], py["prueba"]["elegida"]["em"]["f1"]) == (0.5455, 0.7273)
    assert py["prueba"]["elegida"]["sobreingenieria"]["marcados"] == 0
    assert ts["adoptada"] is False and ts["propuesta"] == {}
    assert ts["prueba"]["elegida"]["sobreingenieria"]["tasa"] == 0.2
```

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje 2 '.venv/bin/pytest -q tests/test_calibracion_lenguajes.py && .venv/bin/ruff check docs/medicion/calibracion-lenguajes-20261123/barrido.py tests/test_calibracion_lenguajes.py'`

Commit: `git commit --only -- docs/medicion/calibracion-lenguajes-20261123 tests/test_calibracion_lenguajes.py -m "Barrido de umbrales de Extract Method para Python y TypeScript con la metodología de PHP: Python mejora en prueba, TypeScript no"`

## Tarea 3: adoptar el override de Python y regenerar las mediciones

Archivos: `src/patron_oportuno/reglas.py` (solo la entrada `"python"`), `docs/medicion/patron-oportuno-python.{json,md}`, `docs/medicion/patron-oportuno-python-sombra.{json,md}`, `scripts/comparar_lenguajes.py` (una línea de texto), `docs/medicion/comparacion-lenguajes.md`, `tests/test_medicion_regenerada.py` (cifras de referencia), `tests/test_comparar_lenguajes.py` (fila de Python), `tests/test_umbrales_lenguaje.py` (tests añadidos al final) y `README.md` (viñeta de la línea 138).

Especificación:

1. `reglas.py`: `"python": {"frag_entradas": 6, "frag_salidas": 1, "frag_sent": 4, "em_exigir_x2": True},`. `"php"` y `"typescript"` siguen en `{}`.
2. Regenerar solo Python. PHP y TypeScript **no se regeneran**: sus archivos quedan byte a byte como están, y `test_medicion_regenerada` demuestra que regenerarlos daría lo mismo salvo `metadatos`.
   ```bash
   .venv/bin/python -m patron_oportuno.medir --casos corpus/casos-python.jsonl --raiz . --predictor patron-oportuno --json docs/medicion/patron-oportuno-python.json --md docs/medicion/patron-oportuno-python.md
   .venv/bin/python -m patron_oportuno.medir --casos corpus/casos-python.jsonl --raiz . --predictor patron-oportuno --sombra --json docs/medicion/patron-oportuno-python-sombra.json --md docs/medicion/patron-oportuno-python-sombra.md
   ```
   Resultado esperado en los dos archivos: `exactitud` 0.7833, sobreingeniería 2/40 = 0.05, EM tp 7 / fp 3 / fn 5.
3. `scripts/comparar_lenguajes.py:53`: reemplazar `"Intervalos IC95% de Wilson. Umbrales y reglas sin recalibrar por lenguaje.",` por `"Intervalos IC95% de Wilson. Umbrales de Extract Method por lenguaje en `UMBRALES_POR_LENGUAJE` (ver `docs/medicion/calibracion-lenguajes-20261123/`).",`. Después correr `.venv/bin/python scripts/comparar_lenguajes.py`.
4. `tests/test_medicion_regenerada.py:146-158`: el docstring pasa a «Fija las cifras medidas (Python recalibrado el 2026-11-23); si cambian, es una decisión de calibración.» y `"patron-oportuno-python": (0.7833, 0.05)`. El resto de las cifras queda igual.
5. `tests/test_comparar_lenguajes.py:104`: la fila de Python pasa a `"| python | patron-oportuno | 0.1.0 | 60 | 0 | 0.7833 | (0.6638, 0.8688) | 0.05 | 2/40 |",`.
6. `README.md:138-141`: reemplazar la viñeta por:
   ```markdown
   - **Calibración por lenguaje (propuesta del 2026-11-23):** Python usa sus propios umbrales de
     Extract Method (`UMBRALES_POR_LENGUAJE` en `src/patron_oportuno/reglas.py`), elegidos con la
     misma metodología que PHP (calibración en el corpus propio, prueba en repos abiertos). TypeScript
     sigue con los de PHP porque el barrido no mejoró en prueba. Detalle en
     `docs/medicion/calibracion-lenguajes-20261123/final.txt`; muestras chicas (6 casos EM por partición).
   ```
7. Agregar al final de `tests/test_umbrales_lenguaje.py`:

```python
import json
from pathlib import Path

FINAL = Path(__file__).resolve().parents[1] / "docs/medicion/calibracion-lenguajes-20261123/final.json"


def test_overrides_coinciden_con_la_propuesta_del_barrido():
    final = json.loads(FINAL.read_text(encoding="utf-8"))["final"]
    for lenguaje in ("php", "python", "typescript"):
        assert UMBRALES_POR_LENGUAJE[lenguaje] == final[lenguaje]["propuesta"], lenguaje


def test_python_calibrado_y_typescript_hereda_php():
    assert UMBRALES_POR_LENGUAJE["python"] == {
        "frag_entradas": 6, "frag_salidas": 1, "frag_sent": 4, "em_exigir_x2": True}
    assert umbrales_para("typescript") == PHP_CALIBRADO
    assert umbrales_para("tsx") == PHP_CALIBRADO
    assert umbrales_para("php") == PHP_CALIBRADO


def test_comparacion_declara_la_calibracion_por_lenguaje():
    texto = (FINAL.parents[1] / "comparacion-lenguajes.md").read_text(encoding="utf-8")
    assert "sin recalibrar" not in texto
    assert "UMBRALES_POR_LENGUAJE" in texto
```

   Para que ruff no marque E402, mover `import json` y `from pathlib import Path` al bloque de imports de arriba del archivo. `FINAL` se define después de `PHP_CALIBRADO`.

Rojo (después del paso 7 y antes de los pasos 1 a 3): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje 3 --rojo '.venv/bin/pytest -q tests/test_umbrales_lenguaje.py'`

Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje 3 '.venv/bin/pytest -q tests/test_umbrales_lenguaje.py tests/test_calibracion_lenguajes.py tests/test_medicion_regenerada.py tests/test_comparar_lenguajes.py tests/test_python.py tests/test_estado.py tests/test_flanco.py tests/test_hook.py tests/test_hook_modos.py tests/test_calibracion.py && git diff --exit-code f65adde -- docs/medicion/patron-oportuno.json docs/medicion/patron-oportuno.md docs/medicion/patron-oportuno-sombra.json docs/medicion/patron-oportuno-sombra.md docs/medicion/patron-oportuno-typescript.json docs/medicion/patron-oportuno-typescript.md docs/medicion/patron-oportuno-typescript-sombra.json docs/medicion/patron-oportuno-typescript-sombra.md docs/medicion/linea-base.json docs/medicion/linea-base-python.json docs/medicion/linea-base-typescript.json'`. El `git diff --exit-code` prueba que PHP, TypeScript y la línea base quedan idénticos byte a byte.

(Simulación previa del arquitecto con el override parchado en memoria: 317 + 264 tests de los módulos afectados en verde, salvo los dos `test_medicion_regenerada_coincide[patron-oportuno-python*]`, que se arreglan regenerando.)

Commit: `git commit --only -- src/patron_oportuno/reglas.py docs/medicion/patron-oportuno-python.json docs/medicion/patron-oportuno-python.md docs/medicion/patron-oportuno-python-sombra.json docs/medicion/patron-oportuno-python-sombra.md docs/medicion/comparacion-lenguajes.md scripts/comparar_lenguajes.py tests/test_medicion_regenerada.py tests/test_comparar_lenguajes.py tests/test_umbrales_lenguaje.py README.md -m "Propone umbrales propios de Extract Method para Python (6/1/4 con X2): en prueba sube F1 de 0.55 a 0.73 y la sobreingeniería baja de 2/20 a 0/20"`

## Tarea final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje final '.venv/bin/ruff check src tests scripts'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje final 'red-team-fuzzer --base f65adde .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-calibracion-lenguaje final 'universal-pattern-detector --with-semgrep --base f65adde .'`

Cierre (lo hace la sesión Claude, no el constructor): push de la rama y `gh pr create --draft --base develop` con la cuenta personal. El cuerpo lleva la tabla del barrido, las advertencias del Diagnóstico y «PROPUESTA: no mergear sin aprobación de César». Después del merge, el plugin instalado (venv no editable en `~/.claude/plugins/data/patron-oportuno-hefesto-local`) hay que reinstalarlo; eso no forma parte de esta rama.

## Fuera de alcance

- Cambiar cualquier umbral de PHP (`UMBRALES` queda byte a byte igual) o regenerar sus mediciones.
- Overrides para TypeScript: el barrido no sobrevive a la prueba. Queda documentado y no se cambian valores.
- Barrer otros umbrales (`em_sent`, `em_nodos`, `em_bytes`, `declarativo`, objeto parámetro, despacho) o ampliar la rejilla.
- Reglas nuevas o motivos nuevos.
- Pasar el hook de `sombra` a `avisar`.
- `revision._crecio` (`revision.py:418-419`), la línea base, subir `__version__`, reinstalar el plugin y mergear el PR.

PLAN_LISTO
