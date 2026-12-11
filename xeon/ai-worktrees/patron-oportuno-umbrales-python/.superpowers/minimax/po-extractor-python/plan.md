# Plan po-extractor-python — extractor de medidas Python sobre tree-sitter

Repo `patron-oportuno`, worktree `/tmp/ai-worktrees/patron-oportuno-po-extractor-python`, rama `feature/po-extractor-python`, base `9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60` (extractor PHP, reglas y medición ya fusionados). Objetivo: `src/patron_oportuno/python.py::extraer(fuente: bytes) -> dict` con **el mismo contrato de salida** que `php.extraer`, para que `reglas.evaluar` funcione sin tocarlo, y el CLI `medidas` elige el extractor por extensión. TypeScript es otro carril en paralelo.

## Diagnóstico

- Contrato vigente (`src/patron_oportuno/php.py`): `extraer` en `php.py:721-740` devuelve `lenguaje`, `tiene_error` (`root_node.has_error`), `primera_linea_error` (menor línea de `ERROR`/`MISSING`) y `unidades`; cada unidad se arma en `php.py:681-718` (`simbolo`, `tipo`, líneas, `confiable`, `es_constructor`, `n_sent`, `n_nodos`, `bytes`, `parametros`, `despachos`, `fragmentos`, `declarativo`, `usos_conjuntos_max`). Las definiciones de cada campo están en el plan sellado `/tmp/ai-worktrees/patron-oportuno-po-extractor-php/.superpowers/minimax/po-extractor-php/plan.md` (sección «Contrato de salida»); este plan las reutiliza y solo fija la adaptación a Python.
- Consumidor (`src/patron_oportuno/reglas.py`, no se toca): recorre `unidades` (`reglas.py:95-120`), usa `confiable`, `n_sent`/`n_nodos`/`bytes` (`:154-162`), `fragmentos` con `n_sent`/`entradas`/`salidas`/`profundidad`/`hash`/líneas (`:165-187`), `parametros` con `opcional`/`variadico`/`promovido`/`tipo` (`:214-221`, tipo que termina en `Request` no cuenta), `es_constructor` + tipo con mayúscula inicial para inyección (`:224-232`), y `despachos` con `forma`, `discriminante`, `brazos[].clase` (`:246-293`; `forma == "match"` con todo `DATO` da `ya_es_match`). Nada de eso depende del lenguaje: basta respetar nombres, tipos y semántica.
- CLI (`src/patron_oportuno/cli.py:5` y `:18`): importa `from .php import extraer` y lo aplica a **todo** archivo; hay que despachar por extensión sin cambiar el comportamiento de `.php` ni de extensiones desconocidas (hoy van a PHP; `tests/test_cli.py:19-36` debe seguir verde).
- Dos costos cuadráticos del extractor PHP que **no** se deben copiar (en Python el archivo patológico sí cae dentro de una unidad):
  - `php.py:592-607`: por cada fragmento, `_roles_en_rango` y `_roles_en_lineas` recorren la unidad completa (O(fragmentos × nodos)). Con 1700 `if` en una función de 64 KB un prototipo con ese esquema tardó 1,9 s; calculando los roles **una vez por unidad** y resolviendo «antes»/«después» por línea mínima de asignación y línea máxima de lectura por nombre, 0,25 s.
  - `php.py:642-657`: `_declarativo` suma el subárbol de cada arreglo (O(n²) con arreglos anidados). Con `[[[…]]]` de 30 000 niveles es inviable; con tamaños de subárbol calculados en **una sola pasada postorden con pila explícita**, 0,57 s.
- `pyproject.toml:9-12` solo declara `tree-sitter==0.26.1` y `tree-sitter-php==0.25.1`. Falta `tree-sitter-python==0.25.0` (wheel binario MIT, sin red en tiempo de ejecución; ver `docs/investigacion/prueba-dependencias/extraer.py:23-24` y `salida-rotos.txt:11`). Carga: `Language(tree_sitter_python.language())`.
- **Gramática verificada el 17-nov** en un venv aislado (`tree-sitter==0.26.1`, `tree-sitter-python==0.25.0`) con `Language.id_for_node_kind(tipo, True)` y parseos de prueba. Existen (id): `function_definition` 145, `class_definition` 154, `decorated_definition` 158, `block` 160, `match_statement` 134, `case_clause` 136, `case_pattern` 163, `if_statement` 131, `elif_clause` 132, `else_clause` 133, `for_statement` 137, `while_statement` 138, `try_statement` 139, `except_clause` 140, `finally_clause` 141, `with_statement` 142, `with_item` 144, `as_pattern` 185, `named_expression` 123, `assignment` 198, `augmented_assignment` 199, `typed_parameter` 207, `default_parameter` 181, `typed_default_parameter` 182, `list_splat_pattern` 183, `dictionary_splat_pattern` 184, `keyword_separator` 239, `positional_separator` 238, `pattern_list` 200, `tuple_pattern` 179, `list_pattern` 180, `parenthesized_expression` 225, `dictionary` 218, `list` 215, `call` 206, `attribute` 203, `subscript` 204, `comparison_operator` 195, `raise_statement` 127, `return_statement` 125, `expression_statement` 122, `pass_statement` 128, `break_statement` 129, `string` 231, `concatenated_string` 230, `integer` 93, `float` 94, `true` 96, `false` 97, `none` 98, `type` 208, `for_in_clause` 227. **No existe** `except_group_clause` (`except*` es un `except_clause` con token `*`). Otros nombres usados y presentes en la lista de 123 tipos con nombre: `as_pattern_target`, `union_pattern`, `interpolation`, `keyword_argument`, `argument_list`, `lambda`, `lambda_parameters`, `dotted_name`, `aliased_import`, `keyword_pattern`, `global_statement`, `nonlocal_statement`, `decorator`, `expression_list`, `tuple`, `string_start`, `string_content`, `string_end`, `escape_sequence`, `comment`.
- Estructura comprobada en parseos (la usa el diseño de abajo):
  - `parameters`: `self`, `cls` y los parámetros sin tipo ni default son `identifier` **sueltos** (sin campo `name`); `typed_parameter` tampoco tiene campo `name` (su primer hijo con nombre es el `identifier` o un `list_splat_pattern`/`dictionary_splat_pattern`, y el tipo va en el campo `type`); `default_parameter` y `typed_default_parameter` sí tienen `name`, `value` (y `type`).
  - `if_statement`: campos `condition`, `consequence` y `alternative` (varios: `elif_clause` con `condition`/`consequence`, `else_clause` con `body`).
  - `comparison_operator` **no** tiene campo `left`: el lado izquierdo es el primer hijo con nombre; los operadores están en el campo `operators` (uno por operador; `a == b == c` tiene dos). `is not` y `not in` son un único token de texto `is not` / `not in`.
  - `isinstance(x, C)`: `call` con `function` = `identifier` y `arguments` = `argument_list`.
  - `match_statement`: campos `subject` (uno o varios: `match a, b:`) y `body` (`block` con `case_clause`). `case_clause`: uno o más `case_pattern`, campo opcional `guard` (`if_clause`) y `consequence` (`block`). `case _:` es un `case_pattern` **sin hijos con nombre**; `case x:` contiene `dotted_name`.
  - `except_clause` y `finally_clause`: su `block` **no tiene campo** (buscar el hijo de tipo `block`). `try_statement`, `with_statement`, `for_statement`, `while_statement` sí usan `body`.
  - `with open(p) as fh` → `with_item` > `as_pattern` > `alias: as_pattern_target` > `identifier`; `except E as e` igual (`as_pattern_target`).
  - Walrus: `named_expression` con campo `name`. `for` y comprensiones: campo `left` en `for_statement`/`for_in_clause`.
  - Un `block` empieza en la línea de su primera sentencia (no en la del `:`); con `for x in xs: total += x` el bloque está en la misma línea del encabezado.
  - Los decoradores quedan fuera del `function_definition` (están en `decorated_definition`).
- Los valores esperados de los tests de abajo se calcularon con un prototipo desechable fuera del repo (no se entrega) y se revisaron a mano: los 27 tests de `tests/test_python.py` pasan, `ruff` limpio, y con el cambio del CLI la suite completa da 116 passed. El mismo prototipo midió los 60 `.py` de `corpus/fuentes` en 2,0 s en total (máximo 0,11 s por archivo) sin excepciones.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. El contrato `extraer(bytes) -> dict` ya es la interfaz común y el CLI elige la función con un diccionario por extensión; una jerarquía adaptadora común exigiría reescribir `php.py` (fuera de alcance) mientras el carril TypeScript se construye en paralelo. La duplicación de ayudantes (`_recorrido`, `_texto`, hash) queda registrada para un carril de refactor posterior, cuando los tres extractores estén fusionados.

## Contrato

`patron_oportuno.python.extraer(fuente: bytes) -> dict`, misma forma que `php.extraer` con `"lenguaje": "python"`. Nunca lanza (bytes vacíos, binarios o truncados devuelven un dict válido). **Prohibida la recursión de Python** sobre el árbol: recorrer con `TreeCursor` o pila explícita. `python.py` no importa nada de `php.py` (evita acoplar carriles; la duplicación de 3-4 ayudantes es aceptada). Las definiciones no repetidas aquí son las del plan PHP. Adaptaciones:

- **Unidad**: todo `function_definition` (incluye `async def`) **sin** ancestro `function_definition` ni `lambda`. Las funciones anidadas (y las clases y lambdas dentro de una función) **no** son unidades: su contenido cuenta dentro de la contenedora. `simbolo` = `Clase::nombre` con la `class_definition` ancestro más cercana, o `-::nombre`. `tipo` = `metodo` si hay clase contenedora, si no `funcion`. Líneas, `bytes` y `n_nodos` se miden sobre el nodo `function_definition` (sin decoradores).
- **`n_sent`** = nodos de la unidad (excluida la propia unidad) cuyo tipo está en este conjunto exacto, verificado contra la gramática: `assert_statement`, `continue_statement`, `delete_statement`, `exec_statement`, `expression_statement`, `for_statement`, `future_import_statement`, `global_statement`, `if_statement`, `import_from_statement`, `import_statement`, `match_statement`, `nonlocal_statement`, `pass_statement`, `print_statement`, `raise_statement`, `return_statement`, `try_statement`, `type_alias_statement`, `while_statement`, `with_statement`, `function_definition`, `class_definition`. Se excluye `break_statement` (paridad con PHP). `decorated_definition` no cuenta (su `function_definition`/`class_definition` interior sí). La misma lista define las «sentencias directas» de un bloque (hijos con nombre del `block` cuyo tipo está en el conjunto).
- **`parametros`** (en orden, saltando `keyword_separator`, `positional_separator` y comentarios):
  - `identifier` → nombre, sin tipo, obligatorio. `typed_parameter` → nombre del primer hijo con nombre (o del `identifier` dentro del splat), `tipo` = texto del campo `type`. `default_parameter`/`typed_default_parameter` → `opcional: true`, nombre del campo `name`, tipo del campo `type` o `null`.
  - `list_splat_pattern` (`*args`) y `dictionary_splat_pattern` (`**kwargs`), sueltos o dentro de `typed_parameter` → `variadico: true`, `opcional: false`, nombre **sin** asteriscos.
  - Si la unidad es `metodo` y el **primer** parámetro se llama `self` o `cls`, se omite. En una `funcion` suelta no se omite nada.
  - `promovido` siempre `false`. `es_constructor` = nombre exactamente `__init__`.
- **`confiable`, `tiene_error`, `primera_linea_error`**: idénticos a PHP.
- **Despachos**:
  - `match_statement` → `forma: "match"`. `discriminante` = discriminantes normalizados de cada `subject` unidos por `,` (máx. 120). Cada `case_clause` es un brazo; `linea` = la del `case_clause`; sentencias = sentencias directas de su `consequence`; `n_sent` = su cantidad. `es_defecto` = el `case_clause` tiene **un** `case_pattern` sin hijos con nombre (`case _`) **y** no tiene `guard`. Patrones alternativos (`case "a" | "b"`) son un brazo.
  - Cadena `if`/`elif`/`else` → `forma: "cadena_if"`: la condición del `if` y la de **cada** `elif` es una comparación reconocida y todas dan el mismo discriminante, con al menos 2 comparaciones. Comparación reconocida (tras quitar `parenthesized_expression`): `comparison_operator` con **exactamente un** operador cuyo texto es `==` o `is` (lado izquierdo = primer hijo con nombre), o `call` a `isinstance` (función `identifier` con texto `isinstance`) con exactamente 2 argumentos posicionales (lado izquierdo = el primero). `is not`, `!=`, `<`, `in`, comparaciones encadenadas, `and`/`or` y `not` no son comparación reconocida. Brazos: `consequence` del `if` y de cada `elif`, y `body` del `else` con `es_defecto: true`; `linea` del brazo = línea del bloque; sentencias = sentencias directas del bloque. `linea` del despacho = la del `if_statement`. Cada `if_statement` del árbol se evalúa (los anidados en un brazo se reportan por separado).
  - `discriminante` normalizado: texto sin espacios y con `["x"]`/`['x']` → `.x`; máximo 120. `self.` se deja tal cual (no se traduce a `this.`).
- **Clase de brazo** (sobre la lista de sentencias del brazo):
  - `COMPORTAMIENTO` si no hay exactamente una sentencia o si la sentencia contiene algún nodo de control: `if_statement`, `match_statement`, `for_statement`, `while_statement`, `try_statement`, `with_statement`, `except_clause`, `function_definition`, `class_definition`.
  - `LANZA`: la sentencia es `raise_statement`.
  - Valor directo: se desenvuelve `return_statement`/`expression_statement` mientras tengan un solo hijo con nombre. `CREA`: el valor es un `call` cuya función es un `identifier`, o un `attribute` cuyo campo `attribute` es un `identifier`, y ese nombre empieza con mayúscula (`Sms()`, `canales.Mail(x)`): Python no tiene `new` y PEP 8 nombra las clases en CapWords.
  - Llamadas = nodos `call` de la sentencia. Ninguna → `DATO`. Una sola que es traducción → `DATO`: función `identifier` con texto `_`, `gettext` o `ngettext` y **todos** los argumentos literales (`integer`, `float`, `true`, `false`, `none`, `string` sin hijos fuera de `string_start`/`string_content`/`string_end`/`escape_sequence` —una f-string con `interpolation` no es literal—, o `concatenated_string` de literales; un `keyword_argument` no es literal). Una sola de otro tipo → `LLAMADA`. Dos o más → `COMPORTAMIENTO`.
- **Fragmentos** (cuerpo = `block`): `body` de `for_statement` y `while_statement` (`bucle`); `consequence` del `if`, de cada `elif` y `body` del `else` de un `if_statement` (`rama`); `consequence` de cada `case_clause` (`rama`); `body` de `try_statement`, bloque de cada `except_clause` y de `finally_clause`, y `body` de `with_statement` (`try`). No son fragmentos: `else` de `for`/`while`/`try`, comprensiones, lambdas. `linea_inicio`/`linea_fin` = las del `block`; `n_sent` = sentencias directas; `profundidad` = 1 + cantidad de cuerpos-fragmento ancestros dentro de la unidad; `hash` idéntico a PHP (SHA-1 de la secuencia preorden de tipos con nombre del bloque, 12 hex).
- **Variables**: nodos `identifier`, excepto: `self`/`cls`; el campo `attribute` de un `attribute` (en `x.y` solo `x` es variable); el `name` de `keyword_argument`; el `name` de `function_definition`/`class_definition`; hijos de `dotted_name`, `aliased_import`, `keyword_pattern`, `global_statement`, `nonlocal_statement`; y todo identificador con un ancestro `type`, `parameters`, `lambda_parameters` o `decorator` antes de llegar a un `block`/`module`.
  - Se **asigna** (sin leer): objetivo de `assignment` (campo `left`), de `for_statement` o de `for_in_clause`, directamente o dentro de `pattern_list`/`tuple_pattern`/`list_pattern`/`list_splat_pattern`/`parenthesized_expression`/`tuple`/`list`/`expression_list` (desempaque `a, (b, *c) = p`); `name` de `named_expression` (walrus); hijo de `as_pattern_target` (`with … as f`, `except … as e`).
  - Se **asigna y lee**: objetivo de `augmented_assignment` (`t += 1`); base de un subíndice (o cadena de subíndices `x[i][j]`) que es objetivo de `assignment`/`augmented_assignment` (`d[k] = v`, paridad con `$x[] = …`).
  - Se **lee**: todo lo demás, incluidos el objeto de `x.y = v` y los índices de un subíndice.
  - `entradas`: variables leídas en el fragmento que son parámetros, o se asignan en la unidad en una línea **menor** que `linea_inicio`, o se asignan en el **encabezado** del fragmento (bytes entre el inicio de su `for_statement`/`while_statement`/`with_statement`/`except_clause` y el inicio del bloque; cubre `for x in xs: total += x` en una línea). `salidas`: variables asignadas en el fragmento que se leen en la unidad en una línea **mayor** que `linea_fin`.
- **`declarativo`**: nodos con nombre del mayor `dictionary`, `list` o cadena de llamadas (`call` cuya función es un `attribute` cuyo `object` es otro `call`) de la unidad, dividido por `n_nodos`, 4 decimales, `0.0` si no hay.
- **`usos_conjuntos_max`**: máximo, sobre los `call` de la unidad, de los parámetros distintos que aparecen en su `argument_list` como argumento posicional `identifier` **o** como valor `identifier` de un `keyword_argument` (`f(c=c)`, idiomático en Python).
- **Rendimiento**: los roles de variables se calculan una sola vez por unidad; un fragmento no recorre la unidad completa. Tamaños de subárbol para `declarativo` en una pasada postorden.

## Tarea 1 — Dependencia, unidades, parámetros, errores y recorrido sin recursión

Archivos: `pyproject.toml` (agregar `"tree-sitter-python==0.25.0",` a `dependencies`, debajo de `tree-sitter-php`; nada más), `src/patron_oportuno/python.py` (nuevo), `tests/test_python.py` (nuevo; crece en las tareas 2 y 3).

Preparación (una vez, desde la raíz del worktree): `uv venv .venv && uv pip install --python .venv -e '.[dev]'`. `.venv/` no se commitea.

Implementa en esta tarea `extraer` con unidades, símbolo, tipo, líneas, `bytes`, `n_nodos`, `n_sent`, `parametros`, `es_constructor`, errores y `confiable`; `despachos`, `fragmentos` devuelven `[]`, `declarativo` `0.0` y `usos_conjuntos_max` `0` hasta las tareas 2 y 3.

Test completo, escrito primero (importaciones de esta tarea; `import time` y `evaluar` se agregan en las tareas 3 y 2):

```python
# tests/test_python.py
import ast
from pathlib import Path

import patron_oportuno.python as modulo
from patron_oportuno.python import extraer


def unidad(r, simbolo):
    return next(u for u in r["unidades"] if u["simbolo"] == simbolo)


FIRMA = b'''import os


class Tarifa:
    def __init__(self, repo: Repo, reloj: Reloj):
        self.repo = repo
        self.reloj = reloj

    @staticmethod
    def calcular(
        base: int,
        tipo,
        zona: str | None = None,
        iva=True,
        *extras: str,
        modo: str,
        **opciones,
    ) -> int:
        return base

    @classmethod
    def desde(cls, datos):
        return cls(datos)


def suelta(a, b):
    return a + b


async def remota(self, x):
    def interna(y):
        return y

    return interna(x)
'''


def test_unidades_y_simbolos():
    r = extraer(FIRMA)
    assert r["lenguaje"] == "python"
    assert [u["simbolo"] for u in r["unidades"]] == [
        "Tarifa::__init__", "Tarifa::calcular", "Tarifa::desde", "-::suelta", "-::remota",
    ]
    assert [u["tipo"] for u in r["unidades"]] == ["metodo", "metodo", "metodo", "funcion", "funcion"]


def test_firma_multilinea():
    u = unidad(extraer(FIRMA), "Tarifa::calcular")
    assert (u["linea_inicio"], u["linea_fin"]) == (10, 19)
    p = u["parametros"]
    assert [x["nombre"] for x in p] == ["base", "tipo", "zona", "iva", "extras", "modo", "opciones"]
    assert [x["opcional"] for x in p] == [False, False, True, True, False, False, False]
    assert [x["variadico"] for x in p] == [False, False, False, False, True, False, True]
    assert [x["tipo"] for x in p] == ["int", None, "str | None", None, "str", "str", None]
    assert not any(x["promovido"] for x in p)
    assert (u["n_sent"], u["es_constructor"]) == (1, False)


def test_self_y_cls_excluidos_solo_en_metodos():
    r = extraer(FIRMA)
    init = unidad(r, "Tarifa::__init__")
    assert init["es_constructor"] is True
    assert [(x["nombre"], x["tipo"]) for x in init["parametros"]] == [("repo", "Repo"), ("reloj", "Reloj")]
    assert [x["nombre"] for x in unidad(r, "Tarifa::desde")["parametros"]] == ["datos"]
    assert [x["nombre"] for x in unidad(r, "-::remota")["parametros"]] == ["self", "x"]


def test_anidada_cuenta_dentro_de_la_contenedora():
    u = unidad(extraer(FIRMA), "-::remota")
    assert (u["linea_inicio"], u["linea_fin"], u["n_sent"]) == (30, 34, 3)


def test_bytes_y_nodos():
    u = unidad(extraer(FIRMA), "-::suelta")
    assert u["bytes"] == len(b"def suelta(a, b):\n    return a + b")
    assert u["n_nodos"] == 10


def test_sin_error():
    r = extraer(FIRMA)
    assert r["tiene_error"] is False and r["primera_linea_error"] is None
    assert all(u["confiable"] for u in r["unidades"])


ROTA = b'''def antes(a):
    return a


def sin_cerrar(b):
    datos = {"a": b, "b": [b, 2
    if b:
        return 1
    return 0


def despues():
    return 2
'''


def test_error_de_sintaxis():
    r = extraer(ROTA)
    assert (r["tiene_error"], r["primera_linea_error"]) == (True, 6)
    assert unidad(r, "-::antes")["confiable"] is True
    assert unidad(r, "-::sin_cerrar")["confiable"] is False


def test_entradas_degeneradas_no_lanzan():
    for fuente in (b"", b"\x00\xff\xfe binario", b"def", b"class A:\n    def"):
        r = extraer(fuente)
        assert r["lenguaje"] == "python" and isinstance(r["unidades"], list)


def test_sin_recursion_de_python():
    arbol = ast.parse(Path(modulo.__file__).read_text(encoding="utf-8"))
    for funcion in ast.walk(arbol):
        if isinstance(funcion, (ast.FunctionDef, ast.AsyncFunctionDef)):
            llamadas = {
                n.func.id for n in ast.walk(funcion)
                if isinstance(n, ast.Call) and isinstance(n.func, ast.Name)
            }
            assert funcion.name not in llamadas, funcion.name
```

Verificación: `.venv/bin/pytest -q tests/test_python.py` → 9 passed.

Criterios: `n_nodos == 10` en `suelta` y `n_sent == 3` en `remota` (2 `return` + la `def` anidada) salen de las definiciones del contrato; ninguna función de `python.py` se llama a sí misma; no se importa `php.py`.

## Tarea 2 — Despachos y clase de brazo

Archivos: `src/patron_oportuno/python.py`; en `tests/test_python.py` agregar `from patron_oportuno.reglas import evaluar` a las importaciones y, al final:

```python
DESPACHOS = b'''class Estados:
    def etiqueta(self, estado):
        match estado:
            case "a" | "b":
                return "Activo"
            case "c":
                return _("cerrado")
            case _:
                raise ValueError(estado)

    def crear(self, tipo):
        match tipo:
            case "sms":
                return Sms()
            case "mail":
                return canales.Mail(tipo)
            case _:
                return self.fallback()

    def procesar(self, pedido):
        if pedido.tipo == "x":
            a = 1
            self.log(a)
        elif pedido.tipo == "y":
            self.enviar(pedido)
        else:
            return None

    def figura(self, f):
        if isinstance(f, Circulo):
            return f.radio ** 2 * 3.14
        elif isinstance(f, (Cuadrado, Rombo)):
            return f.lado ** 2
        elif (f is None):
            return 0
        else:
            raise TypeError(ngettext("figura", "figuras", 1))

    def modo(self):
        if self.modo == 1:
            return gettext("uno")
        elif self.modo == 2:
            return _(self.nombre)

    def no_es_despacho(self, a, b):
        if a > 1:
            return 1
        elif b == 2:
            return 2

    def otro_lado(self, a):
        if a == 1:
            return 1
        elif a.b == 2:
            return 2
        elif a is not None:
            return 3

    def con_guarda(self, x):
        match x:
            case _ if x:
                return 1
            case 2:
                return f"{x}"
'''


def clases(d):
    return [b["clase"] for b in d["brazos"]]


def defectos(d):
    return [b["es_defecto"] for b in d["brazos"]]


def test_match_clasifica_y_defecto():
    (d,) = unidad(extraer(DESPACHOS), "Estados::etiqueta")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("match", "estado", 3)
    assert clases(d) == ["DATO", "DATO", "LANZA"]
    assert defectos(d) == [False, False, True]
    assert [b["linea"] for b in d["brazos"]] == [4, 6, 8]
    assert [b["n_sent"] for b in d["brazos"]] == [1, 1, 1]


def test_match_crea_y_llamada():
    (d,) = unidad(extraer(DESPACHOS), "Estados::crear")["despachos"]
    assert (d["forma"], d["discriminante"]) == ("match", "tipo")
    assert clases(d) == ["CREA", "CREA", "LLAMADA"]
    assert defectos(d) == [False, False, True]


def test_cadena_elif():
    (d,) = unidad(extraer(DESPACHOS), "Estados::procesar")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("cadena_if", "pedido.tipo", 21)
    assert clases(d) == ["COMPORTAMIENTO", "LLAMADA", "DATO"]
    assert defectos(d) == [False, False, True]
    assert [b["n_sent"] for b in d["brazos"]] == [2, 1, 1]
    assert [b["linea"] for b in d["brazos"]] == [22, 25, 27]


def test_cadena_isinstance_e_is():
    (d,) = unidad(extraer(DESPACHOS), "Estados::figura")["despachos"]
    assert (d["forma"], d["discriminante"]) == ("cadena_if", "f")
    assert clases(d) == ["DATO", "DATO", "DATO", "LANZA"]
    assert defectos(d) == [False, False, False, True]


def test_traduccion_solo_con_literales():
    (d,) = unidad(extraer(DESPACHOS), "Estados::modo")["despachos"]
    assert d["discriminante"] == "self.modo"
    assert clases(d) == ["DATO", "LLAMADA"]
    assert defectos(d) == [False, False]


def test_cadenas_heterogeneas_no_son_despacho():
    r = extraer(DESPACHOS)
    assert unidad(r, "Estados::no_es_despacho")["despachos"] == []
    assert unidad(r, "Estados::otro_lado")["despachos"] == []


def test_case_con_guarda_no_es_defecto():
    (d,) = unidad(extraer(DESPACHOS), "Estados::con_guarda")["despachos"]
    assert defectos(d) == [False, False]
    assert clases(d) == ["DATO", "DATO"]


def test_reglas_evaluan_sin_cambios():
    veredictos = evaluar(extraer(DESPACHOS))
    figura = [v for v in veredictos if v["simbolo"] == "Estados::figura" and v["regla"] == "despacho"]
    assert [(v["veredicto"], v["motivo"]) for v in figura] == [("alternativa", "solo_datos")]
```

Verificación: `.venv/bin/pytest -q tests/test_python.py` → 17 passed.

Criterios: `procesar` tiene un único despacho aunque su primer brazo contiene dos sentencias; `(f is None)` se reconoce tras quitar paréntesis; `a is not None` corta la cadena en `otro_lado`; `test_reglas_evaluan_sin_cambios` usa `reglas.py` sin modificarlo.

## Tarea 3 — Fragmentos, variables, declarativo, uso conjunto y rendimiento

Archivos: `src/patron_oportuno/python.py`; en `tests/test_python.py` agregar `import time` a las importaciones y, al final:

```python
FRAG = b'''def reporte(filas, formato):
    total = 0
    salida = {}
    for fila in filas:
        neto = fila["monto"] - fila["descuento"]
        iva = neto * 0.19
        total += neto + iva
        salida[fila["id"]] = neto
        aviso(iva)
    if formato == "csv":
        texto = ",".join(salida)
        return texto
    return total


def dup(a, b):
    if a:
        x = a + 1
        y = x * 2
        return y
    if b:
        x = b + 1
        y = x * 2
        return y


def hondo(xs):
    for x in xs:
        if x:
            while x > 0:
                x -= 1


def suma(xs):
    total = 0
    for x in xs: total += x
    return total


def roles(p):
    if (n := len(p)) > 2:
        a, (b, *c) = p
        d = {}
        d[a] = b
        e = n + len(c)
    return d, e


def leer(ruta, modo):
    with open(ruta, modo) as fh:
        datos = fh.read()
    try:
        valor = int(datos)
    except ValueError as e:
        valor = 0
        aviso(e)
    finally:
        cerrar(fh)
    return valor
'''


def frag(u, linea_inicio):
    return next(f for f in u["fragmentos"] if f["linea_inicio"] == linea_inicio)


def resumen(f):
    return (f["linea_fin"], f["n_sent"], f["profundidad"], f["entradas"], f["salidas"], f["ancla"])


def test_fragmento_bucle_entradas_salidas():
    u = unidad(extraer(FRAG), "-::reporte")
    # entradas: fila (encabezado), total, salida; salidas: total, salida (base de subíndice)
    assert resumen(frag(u, 5)) == (9, 5, 1, 3, 2, "bucle")


def test_fragmento_rama():
    u = unidad(extraer(FRAG), "-::reporte")
    assert resumen(frag(u, 11)) == (12, 2, 1, 1, 0, "rama")
    assert len(u["fragmentos"]) == 2


def test_hash_estructural_igual():
    u = unidad(extraer(FRAG), "-::dup")
    hashes = [f["hash"] for f in u["fragmentos"]]
    assert len(hashes) == 2 and hashes[0] == hashes[1] and len(hashes[0]) == 12


def test_profundidad():
    u = unidad(extraer(FRAG), "-::hondo")
    assert sorted(f["profundidad"] for f in u["fragmentos"]) == [1, 2, 3]


def test_encabezado_en_la_misma_linea():
    u = unidad(extraer(FRAG), "-::suma")
    assert resumen(frag(u, 36)) == (36, 1, 1, 2, 1, "bucle")


def test_walrus_desempaque_y_subindice():
    u = unidad(extraer(FRAG), "-::roles")
    # entradas: p (parámetro), n (walrus antes); salidas: d, e
    assert resumen(frag(u, 42)) == (45, 4, 1, 2, 2, "rama")


def test_with_try_except_finally():
    u = unidad(extraer(FRAG), "-::leer")
    assert [resumen(f) for f in sorted(u["fragmentos"], key=lambda f: f["linea_inicio"])] == [
        (51, 1, 1, 1, 1, "try"),
        (53, 1, 1, 1, 1, "try"),
        (56, 2, 1, 1, 1, "try"),
        (58, 1, 1, 1, 0, "try"),
    ]
    assert u["usos_conjuntos_max"] == 2


DECL = b'''class Form:
    def rules(self):
        return {
            "nombre": ["required", "string", "max:120"],
            "email": ["required", "email", "unique:users"],
            "edad": ["nullable", "integer", "min:0", "max:120"],
            "rol": ["required", "in:a,b,c"],
            "telefono": ["nullable", "string", "max:20"],
            "direccion": ["nullable", "string", "max:200"],
            "comuna": ["required", "string"],
            "notas": ["nullable", "string", "max:2000"],
        }

    def pasar(self, a, b, c, d, e):
        z = a
        return self.otro(a, b, c=c, n=5)

    def consulta(self, q):
        return q.filter(activo=True).order_by("id").limit(10)
'''


def test_declarativo():
    r = extraer(DECL)
    assert unidad(r, "Form::rules")["declarativo"] >= 0.8
    assert unidad(r, "Form::pasar")["declarativo"] <= 0.5
    assert unidad(r, "Form::consulta")["declarativo"] >= 0.6


def test_usos_conjuntos_cuenta_posicionales_y_por_nombre():
    assert unidad(extraer(DECL), "Form::pasar")["usos_conjuntos_max"] == 3


PATOLOGICOS = [
    b"def f(x):\n    return " + b"g([" * 20000 + b"\n",
    b"def h(x):\n    return " + b"[" * 30000 + b"]" * 30000 + b"\n",
    b"def k(x):\n" + b"".join(b"    if x == %d:\n        y = x + %d\n" % (i, i) for i in range(1700)),
]


def test_archivos_patologicos_rapidos():
    resultados = []
    for fuente in PATOLOGICOS:
        assert len(fuente) >= 60_000
        t = time.perf_counter()
        resultados.append(extraer(fuente))
        assert time.perf_counter() - t < 2.0
    error, profundo, ifs = resultados
    assert error["tiene_error"] is True
    assert profundo["tiene_error"] is False
    assert unidad(profundo, "-::h")["declarativo"] >= 0.99
    assert len(unidad(ifs, "-::k")["fragmentos"]) == 1700
```

Verificación: `.venv/bin/pytest -q tests/test_python.py` → 27 passed.

Criterios: los roles de variables se calculan una vez por unidad (sin `_roles_en_lineas` por fragmento como en `php.py:558-607`); `declarativo` con tamaños de subárbol en una pasada postorden con pila explícita; los tres patológicos (≥ 60 KB: error, anidación válida de 30 000 niveles, 1700 `if`) terminan cada uno en < 2 s. En `dup` las salidas del primer `if` valen 2 (x, y se releen en el segundo): es la semántica por líneas del contrato PHP, no un error.

## Tarea 4 — CLI `medidas` por extensión

Archivos: `src/patron_oportuno/cli.py`, `tests/test_cli.py`.

Cambio mínimo: importar los módulos (`from . import php, python`), un diccionario `_EXTRACTORES = {".py": python.extraer}` y elegir `_EXTRACTORES.get(args.archivo.suffix.lower(), php.extraer)`. Cualquier extensión que no esté en el diccionario sigue yendo a PHP (comportamiento actual). No agregar `.ts`/`.tsx` (carril TypeScript); dejar el diccionario en una sola línea por entrada para que la fusión con ese carril sea trivial.

Test completo, escrito primero (agregar al final de `tests/test_cli.py`, sin tocar los 3 existentes):

```python

def test_medidas_python(tmp_path: Path):
    (tmp_path / "a.py").write_text("class A:\n    def f(self, x):\n        return x\n")
    p = correr("medidas", "a.py", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 0
    datos = json.loads(p.stdout)
    assert datos["lenguaje"] == "python"
    assert [(u["simbolo"], [x["nombre"] for x in u["parametros"]]) for u in datos["unidades"]] == [
        ("A::f", ["x"])
    ]


def test_medidas_php_y_otras_extensiones_siguen_en_php(tmp_path: Path):
    for nombre in ("b.php", "c.inc"):
        (tmp_path / nombre).write_text("<?php\nfunction g($y) { return $y; }\n")
        p = correr("medidas", nombre, "--raiz", str(tmp_path), cwd=tmp_path)
        assert p.returncode == 0
        datos = json.loads(p.stdout)
        assert datos["lenguaje"] == "php"
        assert [u["simbolo"] for u in datos["unidades"]] == ["-::g"]
```

Verificación: `.venv/bin/pytest -q` → 116 passed (87 previos + 27 de `test_python.py` + 2 nuevos de CLI).

## Tarea final

- `git -C /tmp/ai-worktrees/patron-oportuno-po-extractor-python rev-parse HEAD` antes de la tarea 1 → `9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60` (base de los escáneres).
- `.venv/bin/pytest -q` → 116 passed.
- `.venv/bin/ruff check src tests` → sin errores.
- `red-team-fuzzer --base 9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60 .` y `universal-pattern-detector --with-semgrep --base 9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60 .`, cada uno registrado con `verificar.sh` (una ruta: `.`; salida 1 = hallazgo alto, se corrige).
- `git diff --stat 9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60` solo muestra `pyproject.toml`, `src/patron_oportuno/python.py`, `src/patron_oportuno/cli.py`, `tests/test_python.py`, `tests/test_cli.py` (más `reporte.md` del carril).
- Medición informativa (no criterio de aprobación): `python -m patron_oportuno medidas` sobre los `.py` de `corpus/fuentes/` y dejar en `reporte.md` tiempo total, máximo por archivo y cuántos quedaron omitidos o con `tiene_error`.

## Fuera de alcance

- Tocar `src/patron_oportuno/php.py`, `reglas.py`, `medir.py`, `linea_base.py`, `seguro.py` o sus tests (salvo agregar al final de `tests/test_cli.py`).
- TypeScript: otro carril en paralelo. No crear `typescript.py` ni agregar `.ts`/`.tsx` al CLI.
- Adaptador o módulo común entre extractores (refactor posterior, con los tres fusionados).
- Funciones anidadas, lambdas y clases locales como unidades propias; `else` de `for`/`while`/`try` y comprensiones como fragmentos; `if` hermanos con salida como despacho; `dict` de despacho (`{"a": f}[x]()`) como forma de despacho.
- Excluir docstrings de `n_sent` (hoy cuentan como `expression_statement`).
- Tocar `corpus/`, `docs/` o `borradores/`; campo `license`.

PLAN_LISTO
