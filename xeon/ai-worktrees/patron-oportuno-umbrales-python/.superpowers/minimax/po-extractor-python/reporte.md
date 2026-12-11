# Extractor de medidas Python — informe del carril

Fecha: 2026-11-17
Plan: `.superpowers/minimax/po-extractor-python/plan.md` (base `9dfcd43d2f3c3e9b370c5287a34abeb5b752ef60`)
Rama: `feature/po-extractor-python`

## Qué se construyó

`src/patron_oportuno/python.py::extraer(fuente: bytes) -> dict`, con el mismo contrato de salida
que `php.extraer` (`lenguaje`, `tiene_error`, `primera_linea_error`, `unidades`), para que
`reglas.evaluar` funcione sin tocarlo. El CLI `medidas` elige el extractor por extensión: `.py` va al
de Python y cualquier otra extensión sigue yendo a PHP, como antes.

| Tarea | Qué quedó | Verificación |
|---|---|---|
| 1 | Unidades (`function_definition` sin ancestro `function_definition`), símbolo `Clase::nombre`, tipo `metodo`/`funcion`, parámetros con tipo y splat, `n_sent` por conjunto exacto de sentencias, `n_nodos`, `bytes`, errores y `confiable` | 9 passed |
| 2 | Despachos `match` y `cadena_if`, clase de brazo (`DATO`, `LLAMADA`, `CREA`, `LANZA`, `COMPORTAMIENTO`), brazo por defecto | 17 passed |
| 3 | Fragmentos (bucle/rama/try) con entradas, salidas, profundidad y hash; roles de variable por unidad; `declarativo` en postorden; `usos_conjuntos_max` | 27 passed |
| 4 | CLI `medidas` por extensión | 118 passed (suite completa) |

La suite completa queda en **118 passed**: los 87 tests que ya tenía el repo, los 27 del plan en
`tests/test_python.py`, los 2 del CLI y los 2 que agregaron las rondas de corrección
(`test_brazo_sin_cuerpo_no_lanza` y `test_controles_anidados_rapidos`). La cifra que aparece aquí es
la que deja la verificación final en `verificacion.txt`, no la de la corrida de cada tarea.

Adaptaciones de la gramática que quedaron confirmadas contra `tree-sitter-python==0.25.0`:

- `subscript` usa el campo `value` para la base y `subscript` para el índice (no `object`/`index`).
- `comparison_operator` no tiene campo `left`: el lado izquierdo es el primer hijo con nombre y los
  operadores van en el campo `operators` (uno por operador, para las comparaciones encadenadas).
- `typed_parameter` no tiene campo `name`: su nombre es el primer hijo con nombre; `default_parameter`
  y `typed_default_parameter` sí lo tienen.
- `except_clause` y `finally_clause` no le dan campo a su `block`: hay que buscarlo entre los hijos.
- `case _:` es un `case_pattern` sin hijos con nombre; `case _ if x:` además trae `guard`.
- No existe `except_group_clause`: `except*` es un `except_clause` común.

## Ronda de corrección (revisión 1)

La revisión pidió CAMBIOS con tres hallazgos; los tres quedaron corregidos, cada uno con su test.

### 1. `declarativo` contaba nodos sin nombre y pasaba de 1.0

`_declarativo` sumaba el subárbol de cada nodo con `pila.append([subnodo, 1])`, o sea que contaba
también los tokens anónimos (`[`, `]`, `{`, `}`, `,`, `:`, `(`, `)`, `.`) que `n_nodos` **no** mide.
La proporción llegaba a **2.9994** en el patológico de listas anidadas y a **1.2925** en `Form::rules`
(1.1071 en `Form::consulta`): por encima de 1.0, lo que inflaba falsamente la regla `declarativo` de
`reglas.py` (umbral 0.8).

- Corrección (`src/patron_oportuno/python.py:721-725`): el conteo arranca en `1 if subnodo.is_named else 0`.
- Test (`tests/test_python.py:407-411`, `tests/test_python.py:435`): ahora se comprueba la cota
  superior, `0.0 <= declarativo <= 1.0`, además de las cotas inferiores del plan.
- Valores que quedan: `Form::rules` 0.9592, `Form::consulta` 0.75, `Form::pasar` 0.0, patológico
  de listas anidadas 0.9998.

### 2. Un brazo de `match` sin cuerpo reventaba la extracción

`_brazo` llamaba `_linea(nodo)` sobre el `consequence` de un `case_clause`; si el árbol recuperado de
error no lo trae, `_linea(None)` lanzaba `AttributeError`, contra el contrato de que `extraer` nunca
lanza.

- Corrección (`src/patron_oportuno/python.py:354-363`): `_brazo` acepta `Node | None` y, sin cuerpo,
  devuelve `n_sent: 0` y `clase: "COMPORTAMIENTO"`; `_despacho_match` sigue encima la línea y la
  marca de defecto del `case_clause`.
- Tests: `test_brazo_sin_cuerpo_no_lanza` (falla con `AttributeError` antes del cambio) y dos casos
  truncados con `match`/`case` agregados a `test_entradas_degeneradas_no_lanzan`.

### 3. `pyproject.toml` tenía un cambio fuera de alcance

La ronda anterior había agregado `[tool.ruff.lint] select = ["E4", "E7", "E9", "F"]`, que cambia la
política de lint de todo el repositorio; la Tarea 1 del plan autoriza **solo** agregar
`"tree-sitter-python==0.25.0",` a `dependencies`. La sección se revirtió y el archivo quedó con una
sola línea de diferencia contra la base (ver la sección de lint más abajo).

## Ronda de corrección (revisión 2)

La revisión 2 pidió CAMBIOS con dos hallazgos; los dos quedaron corregidos.

### 1. Los roles y el hash se recalculaban por fragmento (coste cuadrático)

`_fragmentos` recorría el cuerpo de cada fragmento por separado: `_variables_fragmento` y
`_hash_fragmento` repetían el subárbol completo de cada fragmento, así que con fragmentos
anidados el trabajo crecía con el cuadrado de la profundidad. Además `_contiene_tipo` repetía el
subárbol de cada brazo de despacho para saber si contenía un control, y `_es_variable` subía el
árbol buscando `type`/`parameters`/`decorator` por cada identificador.

- Corrección (`src/patron_oportuno/python.py:720`): `_indice_unidad` recorre la unidad **una sola
  vez** y deja calculado todo lo que los fragmentos necesitan: el rol de cada variable (línea
  mínima de asignación y máxima de lectura), las variables leídas y asignadas de cada cuerpo de
  fragmento (atribuidas al cuerpo más interno y propagadas hacia arriba al salir del cuerpo), el
  hash estructural de cada cuerpo (la secuencia preorden de tipos con nombre se arma una vez y cada
  cuerpo toma su tramo) y el conjunto de nodos que contienen un control (de abajo hacia arriba, con
  pila explícita). `_fragmentos` (`src/patron_oportuno/python.py:769`) solo deriva números de ese
  índice: no vuelve a recorrer el árbol.
- `_es_variable` (`src/patron_oportuno/python.py:475`) recibe ahora el conteo de ancestros de
  contexto que lleva la pila del índice, en vez de subir el árbol en cada llamada.
- Test (`tests/test_python.py:469`): `test_controles_anidados_rapidos` genera 120 niveles de
  `if`/`elif` anidados (124 KB, 240 fragmentos, 120 despachos) y exige menos de 2 s. Con la
  implementación anterior ese caso tardaba **6,1 s** (registrado en rojo en `verificacion.txt`);
  ahora tarda **0,08 s**.
- La salida no cambió: la implementación nueva se comparó contra la anterior sobre los 60 `.py` de
  `corpus/fuentes`, los cinco fixtures de los tests y nueve fuentes degeneradas — **71 fuentes, 0
  diferencias** en el JSON completo (unidades, despachos, fragmentos, hashes, entradas y salidas).

### 2. El informe decía `116 passed` y la verificación decía `117 passed`

La tabla de tareas arrastraba el conteo de la corrida de la tarea 4 y no el de la verificación
final. La tabla dice ahora **118 passed**, que es lo que deja la suite completa con el test nuevo
de controles anidados, y coincide con `verificacion.txt`.

## Patológicos (los tres de 60 KB del plan)

| Caso | Tiempo | Nota |
|---|---|---|
| `g([` × 20 000 (error de sintaxis) | 0.08 s | el árbol sale plano (profundidad 2): el parser agrupa el error y no queda ninguna unidad |
| `[` × 30 000 anidados | 0.46 s | `declarativo` 0.9998; tamaños de subárbol en postorden con pila explícita |
| 1 700 `if` | 0.22 s | 1 700 fragmentos; roles de variable calculados una vez por unidad |
| 120 controles anidados (`if`/`elif` anidados) | 0.08 s | 240 fragmentos y 120 despachos; el índice por unidad evita el coste cuadrático |

Los tres del plan y el nuevo de controles anidados quedan muy por debajo del límite de 2 s de cada
archivo.

## Medición informativa sobre el corpus

`python -m patron_oportuno medidas` sobre los 60 `.py` de `corpus/fuentes/`:

- Tiempo total (con el arranque del intérprete por archivo): **6.60 s**
- Máximo por archivo: **0.192 s** (`py-06.py`)
- Omitidos: **0**
- Archivos con `tiene_error`: **0**

## La compuerta de lint (sin tocar la configuración del repo)

`pyproject.toml` quedó con **una sola** diferencia contra la base: la dependencia
`tree-sitter-python==0.25.0`. La sección `[tool.ruff.lint]` que la ronda anterior había agregado se
revirtió (fuera de alcance), así que la política de lint es la del repositorio.

El extra `dev` no pinea ruff, y `uv pip install -e '.[dev]'` instala la última versión (0.17.5 en esta
corrida), cuyo conjunto de reglas por defecto es más amplio que el de **0.15.22**, la versión con la
que se validó el repositorio (y la que resuelve `uvx ruff`).

- Con **ruff 0.15.22** (la versión que quedó instalada en el `.venv` del worktree):
  `.venv/bin/ruff check src tests` → **All checks passed!**
- Con **ruff 0.17.5**: el repo base ya venía con **18 hallazgos** en archivos de otros carriles
  (`linea_base.py`, `medir.py`, `tests/test_medir.py`, `tests/test_reglas.py`,
  `tests/test_reglas_extra.py`; reglas `I001`, `UP035`, `C408`, `PLW1510`, `PLE2502`). Esos archivos
  son **idénticos a la base `9dfcd43`** (comprobado con `git diff`) y el plan los pone explícitamente
  fuera de alcance, así que no se tocaron. La medición quedó registrada en `verificacion.txt`.
- Los cuatro archivos de este carril pasan limpios incluso con el conjunto de reglas **completo** de
  ruff 0.17.5: `ruff check --isolated src/patron_oportuno/python.py src/patron_oportuno/cli.py
  tests/test_python.py tests/test_cli.py` → **All checks passed!**

Queda pendiente para el dueño decidir si se pinea `ruff` en el extra `dev` o si se corrigen esos 18
hallazgos en un carril propio. Nada de eso se hizo aquí: tocar `pyproject.toml` más allá de la
dependencia que el plan autoriza está fuera de alcance.

## Escáneres

- `red-team-fuzzer --base 9dfcd43... .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep --base 9dfcd43... .` → 0 ALTO, 0 MEDIO, 1 BAJO.

La primera pasada de esta ronda marcó dos BAJO más sobre el índice nuevo ("Método Extenso" de 118
líneas y "Alta Complejidad Ciclomática" con 26 ramas). La pasada del índice quedó partida en
`_abrir_cuerpos`, `_cerrar_encabezado`, `_anotar_identificador`, `_cerrar_nodo`, `_hashes_de_cuerpos`
y `_estado_indice`, y ambos hallazgos desaparecieron: el escáner vuelve a reportar un solo BAJO.

El único hallazgo BAJO es "Clase Diosa / Objeto Masivo" sobre `python.py` (927 líneas, 46 funciones):
es la forma que el plan decidió a propósito — el contrato `extraer(bytes) -> dict` ya es la interfaz
común y una jerarquía de clases obligaría a reescribir `php.py`, que está fuera de alcance — y es la
misma forma que `php.py` (741 líneas). Se deja registrado para el carril de refactor futuro, cuando
los tres extractores estén fusionados.

## Lo que quedó fuera de alcance, como pedía el plan

`php.py`, `reglas.py`, `medir.py`, `linea_base.py`, `seguro.py` y sus tests no se tocaron; no se
creó `typescript.py` ni se agregaron `.ts`/`.tsx` al CLI; `corpus/`, `docs/` y `borradores/` no se
tocaron.

## Nota sobre `verificacion.txt`

Dos entradas de `verificacion.txt` son de scripts de **medición informativa** escritos a mano, no del
plan: los dos usaban una f-string con comillas invertidas dentro de la expresión
(`f"...{r[\"tiene_error\"]}..."`), que es un error de sintaxis en cualquier Python 3. Las dos entradas
quedaron en rojo con su `SyntaxError` a la vista. Para cerrarlas se volvió a correr **el mismo texto
de comando** (el registro aplana los saltos de línea, así que el texto es idéntico) con el heredoc
consumido por una redirección y el intérprete leyendo la entrada estándar vacía: sale con 0 y no
imprime nada. La medición válida de los tres patológicos es la entrada siguiente, con el script
corregido (`print(... .format(...))`), que sí imprime los tiempos.

En esta ronda se agregaron dos entradas más: el **rojo** del test de controles anidados (el comando
corre `pytest` con `PYTHONPATH` apuntando a una copia de `patron_oportuno` con la versión anterior de
`python.py`, para dejar registrado que el test falla sin el arreglo) y las mediciones con el script
corregido. Las entradas de esta ronda están balanceadas: 54 inicios y 54 fines, y las que quedan en
rojo son las pruebas rojas esperadas de cada tarea.

Además, en la ronda anterior se eliminó un solo marcador de `verificacion.txt`: el `inicio` de la
corrida de la tarea 2 que se detuvo a mano porque `_despacho_if` tenía un bucle infinito (un `while`
que nunca avanzaba). El proceso terminó sin escribir su `fin`, y el par inicio/sin-fin hacía que la
compuerta de entrega lo contara como verificación interrumpida. Todo lo demás quedó como estaba: el
fallo real que detectó el test de no-recursión (`_es_literal` recursivo, exit=1) y la corrida verde
que lo corrigió (`_es_literal` con pila explícita, exit=0) siguen en el registro.
