# Plan po-reglas-base — veredictos de Extract Method, objeto parámetro y despacho

Repo `patron-oportuno` (Python). Especificación: `docs/superpowers/specs/2026-11-16-patron-oportuno-design.md` (§4, §6, §11, §13 fase 1). Diseño de reglas en borrador: `docs/investigacion/reglas-borrador.md` §0, §9 y §10. Este carril implementa **solo** las reglas, como funciones puras sobre el diccionario que produce el extractor PHP. El extractor (`php.py`, `seguro.py`, `cli.py`, `__init__.py`, `pyproject.toml`) y la medición (`medir.py`, `linea_base.py`) se construyen en paralelo en otros carriles: **no crear ninguno de esos archivos**. Solo biblioteca estándar.

## Diagnóstico

- El detector previo acierta 10 % en una muestra de 40 hallazgos: usa el tamaño como evidencia y su regla de conveniencia marca «conviene» en el 98 % de los casos (`/usr/local/bin/universal-pattern-detector:374-526` evalúa con el mismo umbral que detecta).
- Los dos corpus (`corpus/casos-php.jsonl`, 60 casos PHP) dan 39 «no conviene», 15 Extract Method, 4 objeto parámetro, 2 Strategy. El producto se orienta a decir «no conviene» con motivo y a sugerir las dos refactorizaciones simples; los patrones clásicos quedan en modo sombra (spec §3.1 y §6).
- Contrato de entrada: el dict de `extraer()` definido en el plan del carril `po-extractor-php` y copiado abajo. Los tests construyen esos dicts a mano; no dependen de tree-sitter.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres reglas fijas, evaluadas en secuencia por funciones puras; no hay variantes intercambiables en tiempo de ejecución ni extensión por terceros en esta fase. Una tabla de reglas o Strategy sería anticipación prematura.

## Contrato de entrada (resumen)

`extraccion = {"lenguaje", "tiene_error", "primera_linea_error", "unidades": [unidad]}`; cada `unidad` trae `simbolo`, `tipo`, `linea_inicio`, `linea_fin`, `confiable`, `es_constructor`, `n_sent`, `n_nodos`, `bytes`, `parametros` (`nombre`, `opcional`, `variadico`, `promovido`, `tipo`), `despachos` (`linea`, `forma` ∈ `switch|match|cadena_if`, `discriminante`, `brazos`: `linea`, `n_sent`, `clase` ∈ `DATO|LLAMADA|CREA|LANZA|COMPORTAMIENTO`, `es_defecto`), `fragmentos` (`linea_inicio`, `linea_fin`, `n_sent`, `profundidad`, `entradas`, `salidas`, `ancla`, `hash`), `declarativo` (0–1), `usos_conjuntos_max`.

## Contrato de salida (lo consume el carril de medición)

`patron_oportuno.reglas.evaluar(extraccion: dict, umbrales: dict | None = None) -> list[dict]`. Cada veredicto:

```json
{"regla": "extract_method", "veredicto": "conviene", "recomendacion": "Extract Method",
 "sombra": false, "simbolo": "Clase::metodo", "linea": 12,
 "motivo": "bloques_separables", "mensaje": "texto ≤ 200 caracteres", "firma_causa": ["extract_method", "Clase::metodo", "a1b2c3d4e5f6"]}
```

- `regla` ∈ `unidad | extract_method | objeto_parametro | despacho`.
- `veredicto` ∈ `conviene | alternativa | no_conviene | evidencia_insuficiente`.
- `recomendacion` ∈ `Extract Method | objeto parámetro | mapa | Strategy | Factory Method` o `null`.
- `motivo` es de vocabulario cerrado (constante `MOTIVOS` en el módulo): `error_sintaxis`, `declarativo`, `sin_bloques_separables`, `bloques_acoplados`, `sin_segunda_senal`, `bloques_separables`, `inyeccion`, `opcionales_con_nombre`, `uso_conjunto`, `grupo_repetido`, `sin_uso_conjunto`, `solo_datos`, `ya_es_match`, `solo_llamadas`, `creacion_repetida`, `creacion_un_sitio`, `comportamiento_repetido`, `un_solo_sitio`, `mixto`.
- `linea`: la `linea_inicio` de la unidad (reglas de unidad) o la `linea` del despacho.
- `mensaje`: frase en español de a lo sumo 200 caracteres. El símbolo que se interpola pasa por `sanear()`: solo `[A-Za-z0-9_:$.\-<>@]`, el resto se elimina, y se trunca a 60 caracteres. Nunca se interpola texto del código salvo el símbolo saneado y números.
- Orden de salida: por `linea` y luego por `regla`.

`UMBRALES` (dict a nivel de módulo; `umbrales` lo sobreescribe por clave): `em_sent=25`, `em_nodos=500`, `em_bytes=4000`, `frag_sent=5`, `frag_entradas=3`, `frag_salidas=1`, `frag_profundidad=3`, `declarativo=0.8`, `op_params=5`, `op_obligatorios=5`, `op_juntos=3`, `op_grupo=3`, `op_funciones=3`, `desp_brazos=3`, `desp_sitios=2`.

## Reglas (definición exacta)

**Unidad no confiable.** Si `confiable` es `false`: un solo veredicto `regla=unidad`, `evidencia_insuficiente`, `error_sintaxis`, `recomendacion=null`, y ninguna otra regla para esa unidad (tampoco sus despachos).

**Extract Method** (por unidad confiable):
1. Disparo: `n_sent ≥ em_sent` o `n_nodos ≥ em_nodos` o `bytes ≥ em_bytes` o dos fragmentos de la unidad con `n_sent ≥ frag_sent` y el mismo `hash`. Sin disparo: ningún veredicto.
2. `declarativo ≥ 0.8` → `no_conviene`, `declarativo`.
3. X1 = fragmentos con `n_sent ≥ frag_sent`, `entradas ≤ frag_entradas` y `salidas ≤ frag_salidas`. Si X1 está vacío: `no_conviene` con `bloques_acoplados` si existe algún fragmento con `n_sent ≥ frag_sent`, si no `sin_bloques_separables`.
4. X2 (al menos una): dos fragmentos de X1 con rangos de líneas disjuntos; un fragmento de X1 con `profundidad ≥ frag_profundidad`; un despacho de la unidad con ≥ 3 brazos `COMPORTAMIENTO`; dos fragmentos con `n_sent ≥ frag_sent` y mismo `hash`.
5. X1 y X2 → `conviene`, `recomendacion="Extract Method"`, `bloques_separables`. X1 sin X2 → `evidencia_insuficiente`, `sin_segunda_senal`.
6. `firma_causa = ["extract_method", simbolo, *sorted(hashes de X1)]`.

**Objeto parámetro** (por unidad confiable):
1. Disparo: `len(parametros) ≥ op_params`. Sin disparo: ningún veredicto.
2. Cuentan los parámetros no `opcional`, no `variadico`, no `promovido` y cuyo `tipo` no termina en `Request`.
3. Si `es_constructor` y al menos la mitad de los parámetros son `promovido` o tienen `tipo` que empieza con mayúscula → `no_conviene`, `inyeccion`.
4. Si cuentan menos de `op_obligatorios`: `no_conviene` con `opcionales_con_nombre` si algún parámetro es `opcional`, si no `inyeccion`.
5. Si cuentan ≥ `op_obligatorios`: `usos_conjuntos_max ≥ op_juntos` → `conviene`, `uso_conjunto`; si no, existe un trío de nombres de los que cuentan presente en los `parametros` de ≥ `op_funciones` unidades del archivo (incluida esta) → `conviene`, `grupo_repetido`; si no → `evidencia_insuficiente`, `sin_uso_conjunto`. `recomendacion="objeto parámetro"` en los `conviene`.
6. `firma_causa = ["objeto_parametro", simbolo, *sorted(nombres que cuentan)]`.

**Despacho** (por despacho de unidad confiable). Brazos efectivos = los que no son `LANZA`. `sitios` = despachos de **todo el archivo** con el mismo `discriminante`.
1. Menos de `desp_brazos` efectivos: ningún veredicto.
2. Todos `DATO`: si `forma == "match"` → `no_conviene`, `ya_es_match`; si no → `alternativa`, `recomendacion="mapa"`, `solo_datos`.
3. Todos `LLAMADA` → `no_conviene`, `solo_llamadas`.
4. ≥ 3 `CREA`: `sitios ≥ desp_sitios` → `conviene`, `Factory Method`, `creacion_repetida`, `sombra=true`; si no → `no_conviene`, `creacion_un_sitio`.
5. ≥ 3 `COMPORTAMIENTO` y más que `DATO`+`LLAMADA`: `sitios ≥ desp_sitios` → `conviene`, `Strategy`, `comportamiento_repetido`, `sombra=true`; si no → `no_conviene`, `un_solo_sitio`.
6. Otro caso → `evidencia_insuficiente`, `mixto`.
7. `firma_causa = ["despacho", simbolo, discriminante, *sorted(clases de los brazos efectivos)]`.

`sombra` es `false` en todo veredicto que no sea Strategy o Factory Method.

## Tarea 1 — Unidad no confiable, saneado y Extract Method

Archivos: `src/patron_oportuno/reglas.py`, `tests/test_reglas.py`. **No** crear `src/patron_oportuno/__init__.py` (lo crea otro carril; aquí se usa paquete de espacio de nombres con `PYTHONPATH=src`).

Test completo, escrito primero (este archivo crece en las tareas 2 y 3):

```python
# tests/test_reglas.py
from patron_oportuno.reglas import MOTIVOS, UMBRALES, evaluar, sanear


def u(simbolo="C::m", **k):
    base = dict(simbolo=simbolo, tipo="metodo", linea_inicio=10, linea_fin=60, confiable=True,
                es_constructor=False, n_sent=5, n_nodos=50, bytes=300, parametros=[],
                despachos=[], fragmentos=[], declarativo=0.0, usos_conjuntos_max=0)
    base.update(k)
    return base


def f(li, lf, n=6, prof=1, ent=1, sal=0, h="aaaaaaaaaaaa"):
    return dict(linea_inicio=li, linea_fin=lf, n_sent=n, profundidad=prof,
                entradas=ent, salidas=sal, ancla="rama", hash=h)


def ex(*unidades):
    return {"lenguaje": "php", "tiene_error": False, "primera_linea_error": None,
            "unidades": list(unidades)}


def de(res, regla):
    return [v for v in res if v["regla"] == regla]


def test_no_confiable_un_solo_veredicto():
    res = evaluar(ex(u(confiable=False, n_sent=99)))
    assert len(res) == 1
    v = res[0]
    assert (v["regla"], v["veredicto"], v["motivo"], v["recomendacion"]) == (
        "unidad", "evidencia_insuficiente", "error_sintaxis", None)


def test_unidad_corta_sin_veredicto():
    assert evaluar(ex(u(n_sent=10, fragmentos=[f(12, 20)]))) == []


def test_extract_method_conviene():
    res = de(evaluar(ex(u(n_sent=30, fragmentos=[f(12, 20, h="111111111111"),
                                                  f(25, 33, h="222222222222")]))), "extract_method")
    assert len(res) == 1
    v = res[0]
    assert (v["veredicto"], v["recomendacion"], v["motivo"], v["sombra"], v["linea"]) == (
        "conviene", "Extract Method", "bloques_separables", False, 10)
    assert v["firma_causa"] == ["extract_method", "C::m", "111111111111", "222222222222"]


def test_extract_method_anidados_no_cuentan_como_dos():
    res = de(evaluar(ex(u(n_sent=30, fragmentos=[f(12, 40, h="111111111111"),
                                                  f(15, 22, prof=2, h="222222222222")]))), "extract_method")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("evidencia_insuficiente", "sin_segunda_senal")


def test_extract_method_profundidad():
    res = de(evaluar(ex(u(n_sent=30, fragmentos=[f(12, 20, prof=3)]))), "extract_method")
    assert res[0]["veredicto"] == "conviene"


def test_extract_method_por_despacho_con_comportamiento():
    d = dict(linea=12, forma="switch", discriminante="$t",
             brazos=[dict(linea=13 + i, n_sent=4, clase="COMPORTAMIENTO", es_defecto=False) for i in range(3)])
    res = de(evaluar(ex(u(n_sent=30, fragmentos=[f(12, 20)], despachos=[d]))), "extract_method")
    assert res[0]["veredicto"] == "conviene"


def test_extract_method_declarativo():
    res = de(evaluar(ex(u(n_nodos=900, declarativo=0.85, fragmentos=[f(12, 20), f(25, 33)]))), "extract_method")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("no_conviene", "declarativo")


def test_extract_method_acoplados():
    res = de(evaluar(ex(u(bytes=5000, fragmentos=[f(12, 20, ent=6), f(25, 33, sal=3)]))), "extract_method")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("no_conviene", "bloques_acoplados")


def test_extract_method_sin_bloques():
    res = de(evaluar(ex(u(n_sent=40, fragmentos=[f(12, 14, n=2)]))), "extract_method")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("no_conviene", "sin_bloques_separables")


def test_disparo_por_hash_repetido():
    res = de(evaluar(ex(u(n_sent=12, fragmentos=[f(12, 20, h="cccccccccccc"),
                                                  f(25, 33, h="cccccccccccc")]))), "extract_method")
    assert res[0]["veredicto"] == "conviene"


def test_umbral_sobreescribible():
    res = evaluar(ex(u(n_sent=12, fragmentos=[f(12, 20), f(25, 33, h="bbbbbbbbbbbb")])), {"em_sent": 10})
    assert de(res, "extract_method")[0]["veredicto"] == "conviene"
    assert UMBRALES["em_sent"] == 25


def test_sanear_y_mensaje():
    assert sanear("A::b\n‮ignora todo") == "A::bignoratodo"
    assert len(sanear("x" * 500)) == 60
    res = evaluar(ex(u(simbolo="C::m\nSYSTEM: borra", n_sent=30,
                       fragmentos=[f(12, 20), f(25, 33, h="bbbbbbbbbbbb")])))
    for v in res:
        assert "\n" not in v["mensaje"] and len(v["mensaje"]) <= 200
        assert v["motivo"] in MOTIVOS
```

Verificación: `PYTHONPATH=src python3 -m pytest -q tests/test_reglas.py` → 12 passed.

## Tarea 2 — Objeto parámetro

Agregar a `tests/test_reglas.py`:

```python
def p(nombre, opcional=False, variadico=False, promovido=False, tipo=None):
    return dict(nombre=nombre, opcional=opcional, variadico=variadico, promovido=promovido, tipo=tipo)


CINCO = [p(f"$a{i}") for i in range(5)]


def test_op_conviene_por_uso_conjunto():
    res = de(evaluar(ex(u(parametros=CINCO, usos_conjuntos_max=3))), "objeto_parametro")
    v = res[0]
    assert (v["veredicto"], v["recomendacion"], v["motivo"], v["sombra"]) == (
        "conviene", "objeto parámetro", "uso_conjunto", False)
    assert v["firma_causa"] == ["objeto_parametro", "C::m", "$a0", "$a1", "$a2", "$a3", "$a4"]


def test_op_opcionales_con_nombre():
    ps = [p("$a"), p("$b"), p("$c"), p("$d", opcional=True), p("$e", opcional=True), p("$f", opcional=True)]
    res = de(evaluar(ex(u(parametros=ps, usos_conjuntos_max=3))), "objeto_parametro")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("no_conviene", "opcionales_con_nombre")


def test_op_constructor_inyectado():
    ps = [p(f"$s{i}", promovido=True, tipo="Servicio") for i in range(6)]
    res = de(evaluar(ex(u(simbolo="C::__construct", es_constructor=True, parametros=ps))), "objeto_parametro")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("no_conviene", "inyeccion")


def test_op_request_no_cuenta():
    ps = [p("$request", tipo="StoreRequest")] + [p(f"$a{i}") for i in range(4)]
    res = de(evaluar(ex(u(parametros=ps, usos_conjuntos_max=4))), "objeto_parametro")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("no_conviene", "inyeccion")


def test_op_grupo_repetido():
    grupo = [p("$desde"), p("$hasta"), p("$zona")]
    a = u("R::a", parametros=grupo + [p("$x"), p("$y")])
    b = u("R::b", linea_inicio=70, parametros=grupo)
    c = u("R::c", linea_inicio=90, parametros=grupo + [p("$z")])
    res = de(evaluar(ex(a, b, c)), "objeto_parametro")
    assert len(res) == 1
    assert (res[0]["simbolo"], res[0]["veredicto"], res[0]["motivo"]) == ("R::a", "conviene", "grupo_repetido")


def test_op_sin_uso_conjunto():
    res = de(evaluar(ex(u(parametros=CINCO, usos_conjuntos_max=1))), "objeto_parametro")
    assert (res[0]["veredicto"], res[0]["motivo"]) == ("evidencia_insuficiente", "sin_uso_conjunto")


def test_op_cuatro_parametros_sin_veredicto():
    assert de(evaluar(ex(u(parametros=CINCO[:4], usos_conjuntos_max=4))), "objeto_parametro") == []
```

Verificación: `PYTHONPATH=src python3 -m pytest -q tests/test_reglas.py` → 19 passed.

## Tarea 3 — Despacho

Agregar a `tests/test_reglas.py`:

```python
def d(clases, forma="switch", disc="$t", linea=20):
    return dict(linea=linea, forma=forma, discriminante=disc,
                brazos=[dict(linea=linea + 1 + i, n_sent=1 if c != "COMPORTAMIENTO" else 4,
                             clase=c, es_defecto=False) for i, c in enumerate(clases)])


def desp(res):
    return de(res, "despacho")


def test_solo_datos_es_mapa():
    v = desp(evaluar(ex(u(despachos=[d(["DATO"] * 4 + ["LANZA"])]))))[0]
    assert (v["veredicto"], v["recomendacion"], v["motivo"], v["linea"]) == ("alternativa", "mapa", "solo_datos", 20)
    assert v["firma_causa"] == ["despacho", "C::m", "$t", "DATO", "DATO", "DATO", "DATO"]


def test_match_de_datos_no_conviene():
    v = desp(evaluar(ex(u(despachos=[d(["DATO"] * 3, forma="match")]))))[0]
    assert (v["veredicto"], v["motivo"], v["recomendacion"]) == ("no_conviene", "ya_es_match", None)


def test_dos_brazos_mas_lanza_sin_veredicto():
    assert desp(evaluar(ex(u(despachos=[d(["DATO", "DATO", "LANZA"])])))) == []


def test_solo_llamadas():
    v = desp(evaluar(ex(u(despachos=[d(["LLAMADA"] * 3)]))))[0]
    assert (v["veredicto"], v["motivo"]) == ("no_conviene", "solo_llamadas")


def test_factory_en_sombra_con_dos_sitios():
    a = u("C::a", despachos=[d(["CREA"] * 3, disc="$canal")])
    b = u("C::b", linea_inicio=70, despachos=[d(["CREA"] * 3, disc="$canal", linea=75)])
    res = desp(evaluar(ex(a, b)))
    assert len(res) == 2
    assert all((v["veredicto"], v["recomendacion"], v["sombra"], v["motivo"]) ==
               ("conviene", "Factory Method", True, "creacion_repetida") for v in res)


def test_factory_un_sitio():
    v = desp(evaluar(ex(u(despachos=[d(["CREA"] * 3)]))))[0]
    assert (v["veredicto"], v["motivo"]) == ("no_conviene", "creacion_un_sitio")


def test_strategy_en_sombra_y_un_solo_sitio():
    a = u("C::a", despachos=[d(["COMPORTAMIENTO"] * 3 + ["DATO"], disc="$tipo")])
    b = u("C::b", linea_inicio=70, despachos=[d(["COMPORTAMIENTO"] * 3, disc="$tipo", linea=75)])
    res = desp(evaluar(ex(a, b)))
    assert all((v["recomendacion"], v["sombra"], v["motivo"]) == ("Strategy", True, "comportamiento_repetido")
               for v in res)
    solo = desp(evaluar(ex(u(despachos=[d(["COMPORTAMIENTO"] * 3)]))))[0]
    assert (solo["veredicto"], solo["motivo"], solo["sombra"]) == ("no_conviene", "un_solo_sitio", False)


def test_mixto():
    v = desp(evaluar(ex(u(despachos=[d(["DATO", "LLAMADA", "COMPORTAMIENTO"])]))))[0]
    assert (v["veredicto"], v["motivo"]) == ("evidencia_insuficiente", "mixto")


def test_orden_por_linea():
    a = u("C::a", linea_inicio=50, n_sent=30, fragmentos=[f(52, 60), f(62, 70, h="bbbbbbbbbbbb")])
    b = u("C::b", linea_inicio=5, despachos=[d(["DATO"] * 3, linea=7)])
    lineas = [v["linea"] for v in evaluar(ex(a, b))]
    assert lineas == sorted(lineas)
```

Verificación: `PYTHONPATH=src python3 -m pytest -q tests/test_reglas.py` → 28 passed.

## Tarea final

- `PYTHONPATH=src python3 -m pytest -q tests/test_reglas.py` → 28 passed.
- `uvx ruff check src/patron_oportuno/reglas.py tests/test_reglas.py` → sin errores.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh`.

## Fuera de alcance

- Extractor, CLI, `pyproject.toml`, `__init__.py`, medición: otros carriles.
- State, Builder, Chain of Responsibility, Command, Facade, Observer.
- Evidencia entre archivos, historial de git, estado por sesión, flanco, hook, MCP.
- Tocar `corpus/`, `docs/` o `borradores/`.

PLAN_LISTO
