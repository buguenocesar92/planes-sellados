# Plan po-extractor-ts — extractor de medidas TypeScript/TSX sobre tree-sitter

Worktree `/tmp/ai-worktrees/patron-oportuno-po-extractor-ts`, rama `feature/po-extractor-ts`, base `9dfcd43` (extractor PHP, reglas base y medición ya fusionados). Objetivo: `src/patron_oportuno/typescript.py::extraer(fuente: bytes, tsx: bool = False) -> dict` con **exactamente** el contrato de salida de `src/patron_oportuno/php.py::extraer`, para que `reglas.evaluar` funcione sin cambios, y `.ts`/`.tsx` en el CLI `medidas`. El carril Python se construye en paralelo en otro worktree.

## Diagnóstico

- El contrato lo fija `src/patron_oportuno/php.py:721-740` (`extraer`) y `php.py:681-718` (`_unidad`: claves `simbolo, tipo, linea_inicio, linea_fin, confiable, es_constructor, n_sent, n_nodos, bytes, parametros, despachos, fragmentos, declarativo, usos_conjuntos_max`). Cada campo está definido en el plan sellado `/tmp/ai-worktrees/patron-oportuno-po-extractor-php/.superpowers/minimax/po-extractor-php/plan.md` («Contrato de salida»).
- El consumidor es `src/patron_oportuno/reglas.py:90-121` (`evaluar`): solo lee `extraccion["unidades"]`; nunca lee `lenguaje`. Usa `confiable` (`reglas.py:104`), `tipo` del parámetro con `endswith("Request")` y `[0].isupper()` (`reglas.py:235`, `reglas.py:244`), `opcional/variadico/promovido` (`reglas.py:231-233`), y `forma == "match"` solo como rama opcional (`reglas.py:275`). TypeScript no produce `match`: no hace falta tocar `reglas.py`.
- `php.py` no se puede reutilizar tal cual para TS: `_nodos_directos_sentencia` y `n_sent` filtran por sufijo `_statement` (`php.py:112-121`, `php.py:693-697`), pero en TS `lexical_declaration`/`variable_declaration` son sentencias sin ese sufijo; las variables son `variable_name` (`php.py:452-498`), en TS son `identifier`; los cuerpos usan el campo `body` y en TS el `if` usa `consequence` y `else_clause` **sin campo** para su hijo.
- Rendimiento heredado de PHP que **no** se debe copiar: `_fragmentos` recorre la unidad entera tres veces por fragmento (`php.py:600-607`) y calcula `profundidad` en O(F²) (`php.py:619-625`); `_declarativo` cuenta el subárbol de cada arreglo anidado (`php.py:642-657`), cuadrático en anidamiento. Medido el 17-nov con un prototipo del arquitecto (solo scratchpad) que copiaba ese algoritmo sobre `[`×N en TS: N=2000 → 1,47 s; N=6000 → 12,9 s. Con las restricciones de complejidad de este plan: N=30000 (60 KB) → 0,37 s; 2000 `if` hermanos (60 KB) → 0,29 s; `f([`×20000 (60 KB, con error) → 0,09 s.
- Dependencia: `tree-sitter-typescript==0.23.2` (`language_typescript()` y `language_tsx()`), verificada el 17-nov (`docs/investigacion/prueba-dependencias/extraer.py:29-30`). `pyproject.toml:9-12` hoy solo fija `tree-sitter==0.26.1` y `tree-sitter-php==0.25.1`. CLI: `src/patron_oportuno/cli.py:5` importa solo `php.extraer` y `cli.py:18` lo aplica a cualquier archivo.
- **Gramática verificada** (venv temporal con `tree-sitter==0.26.1` + `tree-sitter-typescript==0.23.2`, `Language.id_for_node_kind(nombre, True)` y parseos de prueba; ABI 14 en ambas gramáticas). Existen en `typescript` y `tsx`: `function_declaration`, `generator_function_declaration`, `method_definition`, `arrow_function`, `function_expression`, `generator_function`, `variable_declarator`, `public_field_definition`, `pair`, `class_declaration`, `abstract_class_declaration`, `class`, `class_body`, `formal_parameters`, `required_parameter`, `optional_parameter`, `rest_pattern`, `object_pattern`, `array_pattern`, `pair_pattern`, `assignment_pattern`, `object_assignment_pattern`, `shorthand_property_identifier`, `shorthand_property_identifier_pattern`, `this`, `accessibility_modifier`, `type_annotation`, `switch_statement`, `switch_body`, `switch_case`, `switch_default`, `if_statement`, `else_clause`, `binary_expression`, `unary_expression`, `parenthesized_expression`, `for_statement`, `for_in_statement`, `while_statement`, `do_statement`, `try_statement`, `catch_clause`, `finally_clause`, `statement_block`, `object`, `array`, `call_expression`, `new_expression`, `member_expression`, `subscript_expression`, `assignment_expression`, `augmented_assignment_expression`, `update_expression`, `template_string`, `template_substitution`, `string`, `number`, `true`, `false`, `null`, `undefined`, `lexical_declaration`, `variable_declaration`. Solo en `tsx`: `jsx_element`, `jsx_self_closing_element`, `jsx_opening_element`, `jsx_closing_element`, `jsx_expression`. **`jsx_fragment` no existe**: `<>…</>` es un `jsx_element` con `jsx_opening_element` sin nombre. Campos verificados: `name, parameters, parameter, pattern, value, body, condition, consequence, alternative, left, right, operator, function, arguments, object, property, key, type, kind, argument, initializer, handler, finalizer`.
- Formas verificadas por parseo: `required_parameter` = [`accessibility_modifier`]? [`readonly` anónimo]? `pattern:` (`identifier` | `this` | `object_pattern` | `array_pattern` | `rest_pattern`) `type:` `type_annotation`? `value:`?; `optional_parameter` lleva un `?` anónimo. `switch_statement` tiene `value:` (paréntesis) y `body:` `switch_body`; cada `switch_case` tiene `value:` y **cero o más** hijos con campo `body` (sentencias sueltas o un `statement_block`). `if_statement` tiene `condition`, `consequence`, `alternative` (`else_clause`), y el `else if` es `else_clause` → `if_statement` como **primer hijo con nombre** (sin campo). `for_in_statement` cubre `for…in` y `for…of` (campos `kind`, `left`, `operator`, `right`, `body`). `catch_clause` tiene `parameter` y `body`; `try_statement` tiene `body`, `handler`, `finalizer`; `finally_clause` tiene `body`. `typeof v` es `unary_expression` con `operator` = `typeof` y `argument`. `$t('x')` y `i18n.t('x')` son `call_expression` con `function` = `identifier` `$t` / `member_expression` `i18n.t`. Las etiquetas JSX (`<section>`, `<Foo.Bar>`) son `identifier`/`member_expression` en el campo `name` del elemento: **no** son variables. Las palabras clave (`class`, `else`, `typeof`, `readonly`…) también aparecen como tokens anónimos: filtrar siempre por `is_named` antes de mirar `type`.
- **Lista de sentencias** (`_SENTENCIAS`), decidida sobre todos los tipos con nombre de la gramática que terminan en `_statement`/`_declaration`: `expression_statement`, `lexical_declaration`, `variable_declaration`, `return_statement`, `throw_statement`, `if_statement`, `switch_statement`, `for_statement`, `for_in_statement`, `while_statement`, `do_statement`, `try_statement`, `continue_statement`, `debugger_statement`, `with_statement`. Excluidos y por qué: `break_statement` (paridad con PHP), `statement_block` (como `compound_statement`), `empty_statement`, `labeled_statement` (envoltorio: su sentencia interna ya cuenta), declaraciones de función/clase anidadas (paridad: en PHP `function_definition` no cuenta; su contenido sí), `import_statement`/`export_statement` (nivel de módulo) y las declaraciones de tipo (`type_alias_declaration`, `interface_declaration`, `enum_declaration`, `ambient_declaration`, `abstract_class_declaration`). Ningún nodo `jsx_*` es sentencia.
- Todos los valores esperados de las pruebas de este plan se calcularon con ese prototipo (scratchpad del arquitecto, no forma parte del repo) y las 37 pruebas de `tests/test_typescript.py` pasaron contra él (`37 passed in 1.40s`); `ruff check` sobre el archivo de pruebas: sin errores.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: Strategy, en su forma mínima (diccionario de funciones).
- Patrón: Strategy. Enlace oficial: https://refactoring.guru/design-patterns/strategy
- Regla de conveniencia: con PHP ya existente, TS en este carril y Python en paralelo hay tres variantes intercambiables con el mismo contrato, elegidas en ejecución por la extensión del archivo. En Python la estrategia es la función `extraer` de cada módulo: en `cli.py` basta un `dict` extensión → función. **Sin** clase base abstracta, sin registro dinámico, sin mover helpers comunes de `php.py` (eso tocaría PHP y chocaría con el carril Python; la duplicación de `_recorrido`/`_texto`/`_linea` se acepta y se unifica después).

## Contrato

`patron_oportuno.typescript.extraer(fuente: bytes, tsx: bool = False) -> dict` devuelve el mismo diccionario que `php.extraer` (mismas claves en todos los niveles; ver plan PHP), con estas adaptaciones. Líneas 1-based e inclusivas. El parser nunca lanza; `extraer` tampoco (bytes vacíos o binarios → `unidades: []`).

- **Gramática**: `Language(tree_sitter_typescript.language_tsx())` si `tsx`, si no `language_typescript()`; cargar ambas una vez a nivel de módulo. `lenguaje` = `"tsx"` o `"typescript"`.
- **Recorrido**: siempre con `TreeCursor` (copiar el iterador de `php.py:20-30`) o pila explícita. **Prohibida la recursión de Python** sobre el árbol (el archivo patológico tiene 30 000 niveles).
- **Errores**: `tiene_error` = `root_node.has_error`; `primera_linea_error` = menor línea de un nodo `ERROR` o `is_missing`; `confiable` = la unidad no contiene `ERROR`/`MISSING` y `linea_fin < primera_linea_error` (o no hay error). Igual que PHP.
- **Unidades**, en preorden del árbol, anidadas incluidas (como PHP):
  - `function_declaration`, `generator_function_declaration` y `method_definition`: nombre = texto del campo `name`.
  - `arrow_function`, `function_expression`, `generator_function` **solo si** el nodo es exactamente el campo `value` de su padre y el padre es `variable_declarator` (nombre = campo `name`), `public_field_definition` (campo `name`) o `pair` (campo `key`), y ese nombre es `identifier`, `property_identifier` o `private_property_identifier`. Cualquier otra (callback pasado como argumento, IIFE, valor por defecto, nombre desestructurado o computado) **no** es unidad; su contenido cuenta dentro de la unidad que la contiene.
  - El nodo de la unidad es el de la función (no el declarador): de él salen `linea_inicio`, `linea_fin`, `bytes`, `n_nodos`.
  - `simbolo` = `Clase::nombre` si algún ancestro es `class_declaration`, `abstract_class_declaration` o `class` **con** campo `name` (el más cercano); si no, `-::nombre`. Un objeto literal no es contenedor (`api.obtener` → `-::obtener`).
  - `tipo` = `"metodo"` si el padre del nodo es `class_body` (método de clase) o `public_field_definition` (propiedad flecha); si no, `"funcion"`.
  - `es_constructor` = `method_definition` llamado `constructor`.
- **`n_sent`**: nodos con nombre del subárbol cuyo tipo está en `_SENTENCIAS` (lista del diagnóstico). `n_nodos`: nodos con nombre del subárbol (incluida la unidad). `bytes` = `end_byte - start_byte`.
- **`parametros`**: hijos `required_parameter`/`optional_parameter` de `formal_parameters` (campo `parameters`), en orden. Una flecha de un solo parámetro sin paréntesis (campo `parameter`, `identifier`) da un parámetro con `opcional/variadico/promovido = False` y `tipo = None`.
  - Se excluye el parámetro cuyo `pattern` es `this`.
  - `nombre`: `pattern` `identifier` → su texto; `rest_pattern` → texto del identificador interno (sin `...`); `object_pattern`/`array_pattern` → texto del patrón sin espacios, truncado a 120 (`{titulo,items,onElegir}`). **Un patrón desestructurado es un solo parámetro.**
  - `opcional` = `optional_parameter` **o** tiene campo `value`. `variadico` = `pattern` es `rest_pattern`. `promovido` = tiene hijo `accessibility_modifier` **o** token `readonly` (propiedad de parámetro de TS). `tipo` = texto del único hijo con nombre de `type_annotation` (sin `:`), o `None`.
  - **Nombres de parámetros** (conjunto usado en `entradas` y `usos_conjuntos_max`): los identificadores ligados por cada patrón (`identifier`, `shorthand_property_identifier_pattern` en posición de ligadura; ver «Variables»), no el texto del patrón.
- **Despachos** (recorriendo todo el subárbol de la unidad; anidados incluidos, cada uno su entrada):
  - `switch_statement` → `forma` `"switch"`, `discriminante` = normalización del campo `value`. Por cada `switch_case`/`switch_default` del `switch_body`: sentencias = hijos con campo `body`, expandiendo un `statement_block` a sus hijos directos en `_SENTENCIAS` (`break` nunca cuenta); hay **barrera** si un hijo `body` es `break_statement` o un `statement_block` hijo tiene un `break_statement` directo. Las etiquetas sin sentencias ni barrera se acumulan y forman **un solo brazo** con la siguiente que tenga sentencias o barrera; `linea` del brazo = la de la primera etiqueta acumulada; `es_defecto` = alguna etiqueta acumulada es `switch_default`. Etiquetas finales sin sentencias ni barrera se descartan (paridad PHP).
  - **Cadena if** → `forma` `"cadena_if"`: solo se evalúa desde un `if_statement` cuyo padre **no** es `else_clause`. Se sigue `alternative` → `else_clause` → primer hijo con nombre: si es `if_statement`, continúa la cadena; si no, es el brazo `else` (`es_defecto: true`). Cada condición (sin paréntesis) debe ser `binary_expression` con operador `==`, `===` o `instanceof`; el lado izquierdo, si es `unary_expression` con operador `typeof`, se reemplaza por su `argument` (así `typeof x === 'n'` e `x instanceof A` comparten discriminante `x`). Despacho solo si hay ≥ 2 comparaciones y todas con el mismo discriminante; si una condición no cumple, la cadena entera no es despacho. `linea` del despacho = la del primer `if`; `linea` de cada brazo = la de su `consequence` (o del cuerpo del `else`).
  - **No existe `match`** en TS.
  - `discriminante` normalizado: quitar paréntesis envolventes, quitar todo espacio, `?.` → `.`, `['x']`/`["x"]` → `.x`; máximo 120 caracteres. `this.` queda como `this.`.
  - **Clase de brazo** sobre la lista de sentencias del brazo (en `switch`, la de arriba; en `cadena_if`, las sentencias del cuerpo: un `statement_block` da sus hijos directos en `_SENTENCIAS`, una sentencia suelta da `[ella]`):
    - `COMPORTAMIENTO` si hay ≠ 1 sentencia o la sentencia contiene `if_statement`, `switch_statement`, `for_statement`, `for_in_statement`, `while_statement`, `do_statement`, `try_statement` o `catch_clause`.
    - `LANZA` si la sentencia es `throw_statement`.
    - `CREA` si el valor directo (desenvolver `return_statement`/`expression_statement`/`parenthesized_expression` mientras tengan un solo hijo con nombre) es `new_expression`.
    - Llamadas = nodos `call_expression` dentro de la sentencia. `DATO` si no hay ninguna, o si hay exactamente una y es de traducción: texto de `function` sin espacios ∈ {`t`, `i18n.t`, `$t`} y todos sus argumentos son literales (`string`, `number`, `true`, `false`, `null`, `undefined`, o `template_string` sin `template_substitution`, admitiendo paréntesis). Un elemento JSX sin llamadas es `DATO` (`return <Check />`).
    - `LLAMADA` si hay exactamente una llamada (no traducción). `COMPORTAMIENTO` en el resto.
- **Fragmentos** (candidatos en preorden; sin duplicar el mismo rango):
  - `bucle`: campo `body` de `for_statement`, `for_in_statement`, `while_statement`, `do_statement`.
  - `rama`: `consequence` de cada `if_statement`; el primer hijo con nombre de cada `else_clause` si **no** es `if_statement`; cada nodo `switch_case`/`switch_default` (el nodo entero).
  - `try`: `body` de `try_statement`, de `catch_clause` y de `finally_clause`.
  - `linea_inicio`/`linea_fin` = las del nodo cuerpo. `n_sent`: `statement_block` → hijos directos en `_SENTENCIAS`; `switch_case`/`switch_default` → sus sentencias como en el brazo; sentencia suelta en `_SENTENCIAS` → 1; otro → 0.
  - `profundidad` = 1 + número de otros candidatos de la unidad cuyo rango contiene al suyo. Calcular con una pila tras ordenar por `(start_byte, -end_byte)`: **no** O(F²).
  - `hash`: primeros 12 hex del SHA-1 de los tipos de nodo con nombre del cuerpo en preorden, separados por un espacio (como PHP).
- **Variables** (para `entradas`/`salidas`). Ocurrencias = nodos `identifier`, `shorthand_property_identifier` (lectura en `{ suma }`) y `shorthand_property_identifier_pattern`. Se descartan los `identifier` que son nombre de etiqueta JSX (subiendo por `member_expression` se llega a `jsx_opening_element`, `jsx_closing_element` o `jsx_self_closing_element`). `this`, `property_identifier`, `type_identifier` no son variables (otro tipo de nodo).
  - **Ligadura** (rol `asigna`): la ocurrencia, subiendo solo por `object_pattern`, `array_pattern`, `rest_pattern`, `pair_pattern` (únicamente por su campo `value`), `assignment_pattern`/`object_assignment_pattern` (únicamente por su campo `left`), llega a ser exactamente: el campo `name` de `variable_declarator`, `function_declaration` o `generator_function_declaration`; el campo `left` de `for_in_statement`; el campo `pattern` de `required_parameter`/`optional_parameter`; el campo `parameter` de `arrow_function` o `catch_clause`; o un patrón (no un `identifier` suelto) en el `left` de `assignment_expression` (desestructuración `[a, b] = …`). El valor por defecto de un patrón (`{ peso = base }` → `base`) es lectura.
  - Si no es ligadura: `left` exacto de `assignment_expression` → `asigna`; `left` exacto de `augmented_assignment_expression` → `asigna` y `lee`; argumento de `update_expression` (`x++`) → `asigna` y `lee`; `object` de un `subscript_expression`/`member_expression` que es exactamente el `left` de una asignación (`x[i] = v`, `x.p = v`) → `asigna` y `lee`. En cualquier otro caso → `lee`. **`xs.push(v)` es solo lectura de `xs`** (paridad con PHP: una llamada no asigna).
  - **Locales de un fragmento**: nombres con una ligadura **dentro** del rango del fragmento cuyo sitio es `variable_declarator` hijo de `lexical_declaration` (`let`/`const`), `for_in_statement` con `kind` `let`/`const`, parámetro de una función anidada (`required_parameter`, `optional_parameter`, `arrow_function`), `catch_clause` o nombre de `function_declaration`/`generator_function_declaration`. `var` no es local. Los locales se quitan de las leídas y asignadas del fragmento (ámbito de bloque de TS; en PHP no existe).
  - **Encabezado**: cuenta como asignado antes del cuerpo lo ligado en el `left` de un `for_in_statement`, en el `initializer` de un `for_statement` y en el `parameter` de un `catch_clause`, cuando el fragmento es el cuerpo de ese nodo.
  - `entradas` = |leídas no locales dentro del fragmento ∩ (nombres de parámetros ∪ nombres con alguna ocurrencia `asigna` en la unidad en línea < `linea_inicio` ∪ encabezado)|.
  - `salidas` = |asignadas no locales dentro del fragmento ∩ nombres con alguna ocurrencia `lee` en la unidad en línea > `linea_fin`|.
  - **Complejidad obligatoria**: clasificar las ocurrencias de la unidad **una sola vez** (lista ordenada por `start_byte` con línea, nombre, roles y si es ligadura local); precalcular por nombre la primera línea con `asigna` y la última línea con `lee`; por fragmento, tomar su tramo con `bisect` y resolver `entradas`/`salidas` en O(tamaño del fragmento). Nada de recorrer la unidad entera por fragmento.
- **`declarativo`**: nodos con nombre del mayor nodo declarativo de la unidad / `n_nodos`, redondeado a 4 decimales; `0.0` si no hay. Declarativos: `object`, `array`, `jsx_element`, `jsx_self_closing_element`, y cadena de llamadas (`call_expression` cuyo `function` es `member_expression` cuyo `object` es `call_expression`). **Solo se cuentan los declarativos más externos** (si un nodo empieza antes del fin del último declarativo contado, se salta): un declarativo contenido en otro siempre es menor, así el cálculo es lineal.
- **`usos_conjuntos_max`**: máximo, sobre los `call_expression` de la unidad, del número de nombres de parámetros distintos que aparecen como argumento directo (`identifier` hijo de `arguments`). `new_expression` no cuenta (paridad con PHP).

## Tarea 1 — Dependencia, unidades, parámetros, tamaño y errores

Archivos: `pyproject.toml` (agregar `"tree-sitter-typescript==0.23.2"` a `dependencies`, sin tocar lo demás), `src/patron_oportuno/typescript.py` (nuevo), `tests/test_typescript.py` (nuevo; crece en las tareas 2-4). En esta tarea `despachos` y `fragmentos` pueden ser `[]`, `declarativo` `0.0` y `usos_conjuntos_max` `0`, pero las claves deben existir.

Test completo, escrito primero:

```python
# tests/test_typescript.py
import time

from patron_oportuno.typescript import extraer


def unidad(r, simbolo):
    return next(u for u in r["unidades"] if u["simbolo"] == simbolo)


FIRMA = b"""class Tarifa {
  constructor(private repo: Repo, readonly reloj: Reloj, zona: string) {}

  calcular(
    this: Tarifa,
    base: number,
    tipo: string,
    zona?: string,
    iva = true,
    ...extras: string[]
  ): number {
    return base;
  }

  manejar = (evento: Evento): void => {
    console.log(evento);
  };
}

function suelta(a: number, b: number) { return a + b; }

const sumar = (a: number, b: number) => a + b;

const api = {
  obtener: function (url: string) {
    return fetch(url);
  },
};

export function lista(xs: number[]) {
  return xs.map((x) => x * 2).filter(function (x) { return x > 1; });
}
"""


def test_unidades_y_simbolos():
    r = extraer(FIRMA)
    assert r["lenguaje"] == "typescript"
    assert [u["simbolo"] for u in r["unidades"]] == [
        "Tarifa::constructor",
        "Tarifa::calcular",
        "Tarifa::manejar",
        "-::suelta",
        "-::sumar",
        "-::obtener",
        "-::lista",
    ]


def test_callbacks_anonimos_no_son_unidad():
    r = extraer(FIRMA)
    u = unidad(r, "-::lista")
    assert (u["linea_inicio"], u["linea_fin"]) == (30, 32)
    assert sum(1 for x in r["unidades"] if x["linea_inicio"] == 31) == 0


def test_arrow_nombrada_tipo_y_lineas():
    r = extraer(FIRMA)
    manejar = unidad(r, "Tarifa::manejar")
    assert (manejar["tipo"], manejar["linea_inicio"], manejar["linea_fin"]) == ("metodo", 15, 17)
    assert [p["nombre"] for p in manejar["parametros"]] == ["evento"]
    assert unidad(r, "-::sumar")["tipo"] == "funcion"
    assert unidad(r, "-::obtener")["tipo"] == "funcion"
    assert unidad(r, "Tarifa::calcular")["tipo"] == "metodo"


def test_firma_multilinea_y_this_excluido():
    u = unidad(extraer(FIRMA), "Tarifa::calcular")
    assert (u["linea_inicio"], u["linea_fin"]) == (4, 13)
    p = u["parametros"]
    assert [x["nombre"] for x in p] == ["base", "tipo", "zona", "iva", "extras"]
    assert [x["opcional"] for x in p] == [False, False, True, True, False]
    assert [x["variadico"] for x in p] == [False, False, False, False, True]
    assert not any(x["promovido"] for x in p)
    assert [x["tipo"] for x in p] == ["number", "string", "string", None, "string[]"]
    assert u["n_sent"] == 1
    assert u["es_constructor"] is False


def test_constructor_promovido():
    u = unidad(extraer(FIRMA), "Tarifa::constructor")
    assert u["es_constructor"] is True
    assert [x["nombre"] for x in u["parametros"]] == ["repo", "reloj", "zona"]
    assert [x["promovido"] for x in u["parametros"]] == [True, True, False]
    assert u["parametros"][0]["tipo"] == "Repo"
    assert u["n_sent"] == 0


def test_bytes_y_nodos():
    u = unidad(extraer(FIRMA), "-::suelta")
    assert u["bytes"] == len(b"function suelta(a: number, b: number) { return a + b; }")
    assert u["n_nodos"] > 5


def test_sin_error():
    r = extraer(FIRMA)
    assert r["tiene_error"] is False and r["primera_linea_error"] is None
    assert all(u["confiable"] for u in r["unidades"])


ROTA = b"""class Rota {
  antes(a: number) {
    return a;
  }
  sinCerrar(b: number) {
    if (b) {
      return 1;

  }
  despues() { return 2; }
}
"""


def test_error_de_sintaxis():
    r = extraer(ROTA)
    assert r["tiene_error"] is True
    assert isinstance(r["primera_linea_error"], int)
    assert unidad(r, "Rota::antes")["confiable"] is True
    assert unidad(r, "Rota::sinCerrar")["confiable"] is False


def test_vacio_y_binario_no_lanzan():
    assert extraer(b"")["unidades"] == []
    r = extraer(b"\x00\xff\xfe binario")
    assert r["tiene_error"] is True and r["unidades"] == []


TSX = b"""type Props = { titulo: string; items: Item[]; onElegir: (id: string) => void };

export function Lista({ titulo, items, onElegir }: Props) {
  const [abierto, setAbierto] = useState(false);
  return (
    <section className="lista">
      <h2>{titulo}</h2>
      <ul>
        {items.map((item) => (
          <li key={item.id} onClick={() => onElegir(item.id)}>
            <span>{item.nombre}</span>
            <small>{item.detalle}</small>
          </li>
        ))}
      </ul>
      {abierto && <p>{t('abierto')}</p>}
      <button onClick={() => setAbierto(!abierto)}>Alternar</button>
    </section>
  );
}

export const Icono = ({ tipo }: { tipo: string }) => {
  switch (tipo) {
    case 'ok':
      return <Check />;
    case 'error':
      return <Cruz />;
    default:
      return null;
  }
};
"""


def test_tsx_requiere_gramatica_tsx():
    r = extraer(TSX, tsx=True)
    assert r["lenguaje"] == "tsx"
    assert r["tiene_error"] is False
    assert [u["simbolo"] for u in r["unidades"]] == ["-::Lista", "-::Icono"]
    assert extraer(TSX)["tiene_error"] is True


def test_props_desestructuradas_cuentan_uno():
    u = unidad(extraer(TSX, tsx=True), "-::Lista")
    assert len(u["parametros"]) == 1
    p = u["parametros"][0]
    assert p["nombre"] == "{titulo,items,onElegir}"
    assert (p["opcional"], p["variadico"], p["promovido"], p["tipo"]) == (False, False, False, "Props")


def test_patologico_con_error_rapido():
    fuente = b"function p() {\n  return " + b"f([" * 20000 + b"\n"
    assert len(fuente) > 60_000
    t = time.perf_counter()
    r = extraer(fuente)
    assert time.perf_counter() - t < 2.0
    assert r["tiene_error"] is True


def test_patologico_anidado_valido_sin_recursion():
    fuente = b"function p() {\n  return " + b"[" * 30000 + b"]" * 30000 + b";\n}\n"
    t = time.perf_counter()
    r = extraer(fuente)
    assert time.perf_counter() - t < 2.0
    assert r["tiene_error"] is False
    assert [u["simbolo"] for u in r["unidades"]] == ["-::p"]
```

Verificación: `uv venv .venv && uv pip install --python .venv -e '.[dev]' && .venv/bin/pytest -q tests/test_typescript.py` → `13 passed`.

Criterios: recorrido sin recursión de Python; `extraer` nunca lanza; los dos patológicos bajo 2 s; `tests/test_php.py` sigue verde (`.venv/bin/pytest -q tests/test_php.py` → `25 passed`).

## Tarea 2 — Despachos y clase de brazo

Archivos: `src/patron_oportuno/typescript.py`; agregar al final de `tests/test_typescript.py`:

```python


DESPACHOS = b"""class Estados {
  etiqueta(estado: string): string {
    switch (estado) {
      case 'a':
      case 'b':
        return 'Activo';
      case 'c':
        return t('cerrado');
      case 'd':
        return i18n.t('detenido');
      case 'e':
        return $t(`espera`);
      case 'f': {
        registrar(estado);
        break;
      }
      default:
        throw new Error(estado);
    }
  }

  crear(tipo: string) {
    switch (tipo) {
      case 'sms':
        return new Sms();
      case 'mail':
        return new Mail();
      default:
        return this.fallback();
    }
  }

  procesar(pedido: Pedido) {
    if (pedido.tipo === 'x') {
      const a = 1;
      this.log(a);
    } else if (pedido.tipo === 'y') {
      this.enviar(pedido);
    } else {
      return null;
    }
  }

  area(f: Figura): number {
    if (f instanceof Circulo) {
      return areaCirculo(f);
    } else if (f instanceof Cuadrado) {
      return areaCuadrado(f);
    } else if (typeof f === 'number') {
      return f;
    }
    return 0;
  }

  modo() {
    switch (this.cfg?.modo) { case 1: return 'a'; case 2: return 'b'; }
  }

  noEsDespacho(a: number, b: number) {
    if (a > 1) { return 1; } else if (b === 2) { return 2; }
  }

  mezcla(a: number, b: number) {
    if (a === 1) { return 1; } else if (b === 1) { return 2; }
  }
}
"""


def clases(d):
    return [b["clase"] for b in d["brazos"]]


def test_switch_agrupa_etiquetas_default_y_traduccion():
    (d,) = unidad(extraer(DESPACHOS), "Estados::etiqueta")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("switch", "estado", 3)
    assert clases(d) == ["DATO", "DATO", "DATO", "DATO", "LLAMADA", "LANZA"]
    assert [b["linea"] for b in d["brazos"]] == [4, 7, 9, 11, 13, 17]
    assert [b["es_defecto"] for b in d["brazos"]] == [False] * 5 + [True]
    assert [b["n_sent"] for b in d["brazos"]] == [1, 1, 1, 1, 1, 1]


def test_switch_crea_y_llamada():
    (d,) = unidad(extraer(DESPACHOS), "Estados::crear")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("switch", "tipo", 23)
    assert clases(d) == ["CREA", "CREA", "LLAMADA"]
    assert [b["es_defecto"] for b in d["brazos"]] == [False, False, True]


def test_cadena_else_if_con_triple_igual():
    (d,) = unidad(extraer(DESPACHOS), "Estados::procesar")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("cadena_if", "pedido.tipo", 34)
    assert clases(d) == ["COMPORTAMIENTO", "LLAMADA", "DATO"]
    assert [b["es_defecto"] for b in d["brazos"]] == [False, False, True]
    assert d["brazos"][0]["n_sent"] == 2


def test_cadena_instanceof_y_typeof():
    (d,) = unidad(extraer(DESPACHOS), "Estados::area")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("cadena_if", "f", 45)
    assert clases(d) == ["LLAMADA", "LLAMADA", "DATO"]
    assert not any(b["es_defecto"] for b in d["brazos"])


def test_discriminante_this_y_encadenamiento_opcional():
    (d,) = unidad(extraer(DESPACHOS), "Estados::modo")["despachos"]
    assert (d["forma"], d["discriminante"]) == ("switch", "this.cfg.modo")
    assert clases(d) == ["DATO", "DATO"]


def test_cadena_heterogenea_no_es_despacho():
    r = extraer(DESPACHOS)
    assert unidad(r, "Estados::noEsDespacho")["despachos"] == []
    assert unidad(r, "Estados::mezcla")["despachos"] == []


def test_no_existe_forma_match():
    r = extraer(DESPACHOS)
    formas = {d["forma"] for u in r["unidades"] for d in u["despachos"]}
    assert formas == {"switch", "cadena_if"}


def test_switch_con_jsx_es_dato():
    (d,) = unidad(extraer(TSX, tsx=True), "-::Icono")["despachos"]
    assert (d["forma"], d["discriminante"], d["linea"]) == ("switch", "tipo", 23)
    assert clases(d) == ["DATO", "DATO", "DATO"]
    assert d["brazos"][-1]["es_defecto"] is True
```

Verificación: `.venv/bin/pytest -q tests/test_typescript.py` → `21 passed`.

Criterios: un despacho anidado dentro de un brazo o de una función anónima también se reporta (en la unidad que lo contiene); una cadena de un solo `if` (sin `else if`) no es despacho.

## Tarea 3 — Fragmentos, variables, entradas y salidas

Archivos: `src/patron_oportuno/typescript.py`; agregar al final de `tests/test_typescript.py`:

```python


FRAG = b"""function reporte(filas: Fila[], formato: string) {
  let total = 0;
  const salida: number[] = [];
  for (const fila of filas) {
    const neto = fila.monto - fila.descuento;
    const iva = neto * 0.19;
    total += neto + iva;
    salida.push(neto);
    salida.push(iva);
  }
  if (formato === 'csv') {
    const texto = salida.join(',');
    return texto;
  }
  return total;
}

function dup(a: number, b: number) {
  if (a) { const x = a + 1; const y = x * 2; return y; }
  if (b) { const x = b + 1; const y = x * 2; return y; }
}

function hondo(xs: number[]) {
  for (let x of xs) {
    if (x) {
      while (x > 0) {
        x--;
      }
    }
  }
}

function acumula(datos: Dato[]) {
  let suma = 0;
  let maximo = 0;
  for (let i = 0; i < datos.length; i++) {
    const { valor, peso = 1 } = datos[i];
    suma += valor * peso;
    if (valor > maximo) {
      maximo = valor;
    }
  }
  return { suma, maximo };
}

function guardar(datos: Datos) {
  let intento = 0;
  try {
    intento += 1;
    enviar(datos);
  } catch (err) {
    registrar(err, intento);
  } finally {
    cerrar();
  }
  return intento;
}
"""


def frag(u, linea_inicio):
    return next(f for f in u["fragmentos"] if f["linea_inicio"] == linea_inicio)


def test_fragmento_for_of_entradas_salidas():
    u = unidad(extraer(FRAG), "-::reporte")
    f = frag(u, 4)
    assert (f["linea_fin"], f["n_sent"], f["ancla"], f["profundidad"]) == (10, 5, "bucle", 1)
    assert f["entradas"] == 3  # fila (encabezado), total, salida
    assert f["salidas"] == 1  # total; push es lectura


def test_fragmento_rama():
    u = unidad(extraer(FRAG), "-::reporte")
    f = frag(u, 11)
    assert (f["linea_fin"], f["n_sent"], f["ancla"]) == (14, 2, "rama")
    assert (f["entradas"], f["salidas"]) == (1, 0)  # salida; texto es local


def test_const_de_bloque_es_local():
    u = unidad(extraer(FRAG), "-::dup")
    assert [(f["entradas"], f["salidas"]) for f in u["fragmentos"]] == [(1, 0), (1, 0)]


def test_hash_estructural_igual():
    u = unidad(extraer(FRAG), "-::dup")
    hashes = [f["hash"] for f in u["fragmentos"]]
    assert len(hashes) == 2 and hashes[0] == hashes[1]
    assert len(hashes[0]) == 12 and int(hashes[0], 16) >= 0


def test_profundidad():
    u = unidad(extraer(FRAG), "-::hondo")
    assert [f["profundidad"] for f in u["fragmentos"]] == [1, 2, 3]
    assert [f["ancla"] for f in u["fragmentos"]] == ["bucle", "rama", "bucle"]


def test_for_clasico_y_desestructuracion():
    u = unidad(extraer(FRAG), "-::acumula")
    f = frag(u, 36)
    assert (f["linea_fin"], f["n_sent"], f["ancla"], f["profundidad"]) == (42, 3, "bucle", 1)
    assert (f["entradas"], f["salidas"]) == (4, 2)  # datos, i, suma, maximo / suma, maximo
    g = frag(u, 39)
    assert (g["linea_fin"], g["n_sent"], g["ancla"], g["profundidad"]) == (41, 1, "rama", 2)
    assert (g["entradas"], g["salidas"]) == (1, 1)  # valor / maximo


def test_fragmentos_try_catch_finally():
    u = unidad(extraer(FRAG), "-::guardar")
    assert [
        (f["linea_inicio"], f["linea_fin"], f["n_sent"], f["ancla"], f["entradas"], f["salidas"])
        for f in u["fragmentos"]
    ] == [
        (48, 51, 2, "try", 2, 1),
        (51, 53, 1, "try", 2, 0),
        (53, 55, 1, "try", 0, 0),
    ]


def test_fragmentos_de_switch_son_rama():
    u = unidad(extraer(TSX, tsx=True), "-::Icono")
    assert [(f["linea_inicio"], f["ancla"], f["n_sent"]) for f in u["fragmentos"]] == [
        (24, "rama", 1),
        (26, "rama", 1),
        (28, "rama", 1),
    ]


def test_patologico_ancho_lineal():
    fuente = (
        b"function grande(x: number) {\n  let y = 0;\n"
        + b"  if (x === 1) { y = x + 1; }\n" * 2000
        + b"  return y;\n}\n"
    )
    assert len(fuente) > 60_000
    t = time.perf_counter()
    r = extraer(fuente)
    assert time.perf_counter() - t < 2.0
    (u,) = r["unidades"]
    assert len(u["fragmentos"]) == 2000
    assert u["despachos"] == []
```

Verificación: `.venv/bin/pytest -q tests/test_typescript.py` → `30 passed`.

Criterios: clasificación de ocurrencias una sola vez por unidad, `bisect` por fragmento y `profundidad` con pila (ver «Complejidad obligatoria»); `test_patologico_ancho_lineal` bajo 2 s.

## Tarea 4 — Declarativo, uso conjunto de parámetros y paridad de contrato

Archivos: `src/patron_oportuno/typescript.py`; agregar al final de `tests/test_typescript.py`:

```python


DECL = b"""export const reglas = () => ({
  nombre: ['required', 'string', 'max:120'],
  email: ['required', 'email', 'unique:users'],
  edad: ['nullable', 'integer', 'min:0', 'max:120'],
  rol: ['required', 'in:a,b,c'],
  telefono: ['nullable', 'string', 'max:20'],
  direccion: ['nullable', 'string', 'max:200'],
  comuna: ['required', 'string'],
  notas: ['nullable', 'string', 'max:2000'],
});

function pasar(a: number, b: number, c: number, d: number, e: number) {
  const z = a;
  return otro(a, b, c, 5);
}
"""


def test_declarativo_objeto():
    r = extraer(DECL)
    assert unidad(r, "-::reglas")["declarativo"] >= 0.9
    assert unidad(r, "-::reglas")["n_sent"] == 0
    assert unidad(r, "-::pasar")["declarativo"] == 0.0


def test_usos_conjuntos():
    assert unidad(extraer(DECL), "-::pasar")["usos_conjuntos_max"] == 3


def test_jsx_no_es_sentencia_y_es_declarativo():
    u = unidad(extraer(TSX, tsx=True), "-::Lista")
    assert u["n_sent"] == 2
    assert u["declarativo"] >= 0.75


def test_declarativo_cadena_de_llamadas():
    u = unidad(extraer(FIRMA), "-::lista")
    assert u["declarativo"] >= 0.6
    assert u["n_sent"] == 2


def test_declarativo_profundo_lineal():
    fuente = b"function p() {\n  return " + b"[" * 30000 + b"]" * 30000 + b";\n}\n"
    t = time.perf_counter()
    (u,) = extraer(fuente)["unidades"]
    assert time.perf_counter() - t < 2.0
    assert u["declarativo"] >= 0.99


def test_mismo_contrato_que_php():
    from patron_oportuno.php import extraer as extraer_php

    p = extraer_php(
        b"<?php\nfunction f($a) { switch ($a) { case 1: return 1; } foreach ($a as $b) { $c = 1; } }\n"
    )
    t = extraer(b"function f(a) { switch (a) { case 1: return 1; } for (const b of a) { const c = 1; } }\n")
    assert set(t) == set(p)
    (up,), (ut,) = p["unidades"], t["unidades"]
    assert set(ut) == set(up)
    assert set(ut["parametros"][0]) == set(up["parametros"][0])
    assert set(ut["despachos"][0]) == set(up["despachos"][0])
    assert set(ut["despachos"][0]["brazos"][0]) == set(up["despachos"][0]["brazos"][0])
    assert set(ut["fragmentos"][0]) == set(up["fragmentos"][0])
    assert isinstance(ut["declarativo"], float)


def test_reglas_evaluan_sin_cambios():
    from patron_oportuno.reglas import evaluar

    for fuente, tsx in ((FIRMA, False), (DESPACHOS, False), (FRAG, False), (DECL, False), (TSX, True)):
        veredictos = evaluar(extraer(fuente, tsx=tsx))
        assert isinstance(veredictos, list)
        assert all("regla" in v and "veredicto" in v for v in veredictos)
```

Verificación: `.venv/bin/pytest -q tests/test_typescript.py` → `37 passed`.

Criterios: `declarativo` solo sobre declarativos más externos (lineal); `reglas.py` y `php.py` sin cambios (`git diff --stat 9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60 -- src/patron_oportuno/reglas.py src/patron_oportuno/php.py` vacío).

## Tarea 5 — CLI `medidas` con `.ts` y `.tsx`

Archivos: `src/patron_oportuno/cli.py`, agregar al final de `tests/test_cli.py`.

En `cli.py`, un diccionario de estrategias por sufijo en minúsculas: `.ts` → `typescript.extraer(contenido)`, `.tsx` → `typescript.extraer(contenido, tsx=True)`; cualquier otro sufijo sigue yendo a `php.extraer` (comportamiento actual intacto). Mismo formato de salida, mismo `{"omitido": motivo}`, mismos códigos de salida. Cambio mínimo: el carril Python agregará su entrada `.py` al mismo diccionario.

```python


def test_medidas_typescript(tmp_path: Path):
    (tmp_path / "a.ts").write_text("export function f(x: number) { return x; }\n")
    p = correr("medidas", "a.ts", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 0
    datos = json.loads(p.stdout)
    assert datos["lenguaje"] == "typescript"
    assert [u["simbolo"] for u in datos["unidades"]] == ["-::f"]


def test_medidas_tsx(tmp_path: Path):
    (tmp_path / "C.tsx").write_text("export const C = () => <div>{t('hola')}</div>;\n")
    p = correr("medidas", "C.tsx", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 0
    datos = json.loads(p.stdout)
    assert (datos["lenguaje"], datos["tiene_error"]) == ("tsx", False)
    assert [u["simbolo"] for u in datos["unidades"]] == ["-::C"]
```

Verificación: `.venv/bin/pytest -q tests/test_cli.py` → `5 passed`.

## Tarea final

- `.venv/bin/pytest -q` → `126 passed` (87 de la base + 37 de `test_typescript.py` + 2 de `test_cli.py`).
- `.venv/bin/ruff check src tests` → sin errores.
- Escáneres sobre el diff, una ruta y base explícita: `red-team-fuzzer --base 9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60 .` y `universal-pattern-detector --with-semgrep --base 9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60 .`, registrados con `verificar.sh`. Salida 1 = hallazgo alto: se corrige.
- Medición informativa (no criterio de aprobación), en `.superpowers/minimax/po-extractor-ts/reporte.md`: si hay archivos `.ts`/`.tsx` en `corpus/fuentes/`, correr `python -m patron_oportuno medidas` sobre ellos y anotar tiempo total, máximo por archivo y cuántos quedaron omitidos o con `tiene_error`; si no hay, decirlo.

## Fuera de alcance

- No tocar `src/patron_oportuno/php.py` ni `src/patron_oportuno/reglas.py` (ni sus tests). Las anti-señales de TS (unión discriminada exhaustiva) y cualquier umbral nuevo son de otro carril.
- Python es otro carril en paralelo: **no crear `python.py`** ni agregar `.py` al CLI.
- No extraer un módulo común de helpers (`_recorrido`, `_texto`…) ni una clase base de extractores.
- JavaScript puro (`.js`, `.jsx`, `.mjs`), `.mts`/`.cts`, `.d.ts` con reglas propias, decoradores, sobrecargas (`function_signature` no es unidad), `this.x = () => …` y asignaciones a `module.exports` como unidades.
- Ámbito exacto de variables más allá de la regla de locales de bloque (sombras, cierres, `var` elevado).
- `if` hermanos con salida como forma de despacho; ternarios encadenados como despacho.
- Tocar `corpus/`, `docs/`, `borradores/`, `medir.py`, `linea_base.py`.

PLAN_LISTO
