> **R2 (2 de diciembre de 2026).** El r1 construyó las siete tareas (commits 9a65637a…ccd01821), pero la Tarea 3 no tuvo verde por un defecto del plan: `data-py/tests/traductor/test_lector_ensamblado.py::test_operaciones_del_ir` (líneas 63-76) fija las claves de `receive_order` sin `programa`, y la decisión 1 exige `programa` al final. **Corrección del arquitecto:** se autoriza un cambio más en tests existentes: en esa aserción se agrega `"programa"` al final de la lista esperada, y nada más en ese archivo. La base del sello se ajusta a `53624e00` (commit del plan, previo al código) justo después de sellar y antes de registrar evidencia. El código ya está commiteado: el r2 aplica esa sola edición (con su propio commit), rehace la evidencia de las siete tareas desde cero, en serie y en primer plano, y para. Para cada rojo, el código de producción de la tarea vuelve a su estado anterior solo mientras corre el comando y se restaura enseguida; el árbol queda igual a HEAD. `base-carril.txt` ya existe en `.superpowers/minimax/traductor-lector-programa/` y no se reescribe. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA. Se sella con `ARQ_CRITICA_PLAN=0`: mismo plan técnico más una constante de test.

# Plan: el lector emite el programa de cada operación y consulta (traductor E1, carril 3c-2)

Worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1` (local, sin push).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · `SLUG=traductor-lector-programa-r2` · `D=.superpowers/minimax/traductor-lector-programa-r2`
`POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source` · `RES=/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo`

**Requisito de entrada:** el carril 3c-1 (`traductor-programa`) está construido y commiteado en esta rama tal como
dice su plan (`.superpowers/minimax/traductor-programa/plan.md`): contrato `operacion.programa`/`consulta.programa`,
`data-py/src/hefesto_data/traductor/programa.py` (S8), expresiones en modo programa, `ProgramasEmitter`, el runtime
`Generador\Traductor\Programas\Runtime\{Ejecutor,Medidor,…}` y el fixture
`tests/Generador/fixtures/traductor/programa/pos/programas.json`. La primera verificación de la Tarea 1 lo comprueba;
si falla, `$D/bloqueo.md` y no se sigue.

Los comandos de data-py corren con `env -C data-py uv run --locked --all-extras …` porque `verificar.sh` ejecuta
desde la raíz del repo. Nunca `cd … &&`.

## Diagnóstico

- **Expresiones** (`data-py/src/hefesto_data/traductor/lector/expresiones.py`). `Contexto` (`:107`) no tiene modo
  programa. `_REGLAS` (`:590`) no traduce `object` ni `crypto.randomUUID()` (`_metodo`, `:373`). `_lambda` (`:234`)
  rechaza las flechas con cuerpo de sentencias. `_parentesis` (`:561`) conserva los paréntesis del origen, así que
  `(s.returns||[]).filter(…)` sale `filtrar((estado.returns || []), …)`, que no es la forma escrita a mano en 3c-1
  (`filtrar(estado.returns || [], …)`). `_ternario` (`:551`) no pliega `true ? A : B`, de ahí
  `es_entero_seguro(numero(x)) && (true ? numero(x) >= 0 : numero(x) > 0)` en las precondiciones de `amount`.
  `_no_nulo` (`:580`) rechaza `!x!`: tree-sitter analiza `!s.returns!.some(f)` como `((!s.returns)!).some(f)`
  (comprobado con el árbol), mientras TypeScript lo lee `!(s.returns!.some(f))`; por eso
  `void/una_venta_con_devoluciones…` y `purchase/el_documento_ya_esta_registrado…` quedan sin expresión.
- **Llamadas** (`lector/operaciones.py`). `Lector.resolver` (`:589`) emite `consulta.<id>(estado, …)` con **todos**
  los argumentos y resuelve un validador usado como valor con su `return` (`:605`), es decir, **descarta sus
  comprobaciones**: sirve para precondiciones, no para programas. `Marco.contexto` (`:232`) sustituye cada `const`
  por su expresión y aplica las omisiones de las normalizadoras (`:246`); en un programa cada `const` es un local y la
  normalización se transcribe.
- **Ámbitos** (`operaciones.py:897`). El prólogo de un despacho para antes de la llamada al delegado (`:875`); la
  sentencia `const extra=advanced(s,a,now,session)` y el eslabón `if(extra){detail=extra}` (`lib/pos.ts:12`) no
  están en ningún segmento. `_especializar` (`:724`) y `_evaluar` (`:676`) resuelven las comparaciones de despacho y
  se reutilizan. `_omisiones_de_normalizadora` (`:773`) se salta en silencio un `??=` no literal: no sirve para
  transcribir.
- **Precondiciones** (`operaciones.py:1087`, `:1713`). Cada sitio recibe su id en `_extraer_una`
  (`pid = _ids_unicos(…)`, `:1724`), pero el mapa sitio → id no se guarda en `Extraccion` (`:1641`). Un sitio es la
  llamada del ámbito (`Precondicion.llamada`) y, si vino de un validador, la comprobación interna
  (`Precondicion.origen`, `:1178`).
- **Consultas** (`lector/datos.py:1427`). `_consultas` decide qué parámetro es el estado (`:1440`–`:1458`) y lo quita
  de la entrada, pero no publica ese índice. `_normalizadora` (`:1211`) ya reconoce las funciones de `??=`. Los
  efectos se clasifican con una cadena de reglas (`REGLAS_DE_EFECTO`, `:1327`).
- **Ensamblado** (`lector/ensamblar.py`). `_CLAVES_DE_OPERACION` (`:41`) filtra las claves de cada operación (un
  `programa` se perdería). `_unidades` (`:151`) cuenta cinco clases. El informe se arma en `:279`.
- **Observar** (`observar/nucleo.py`). Copia el sistema con `copy.deepcopy` (`:74`) y lo refina en sitio: un
  `programa` sobrevive. `_COPIADAS` (`:35`) no incluye secciones nuevas del informe.
- **Origen POS** (solo lectura). `lib/pos.ts:11` (`act`: `structuredClone`, `upgrade(s)`, `check` del `requestId`,
  idempotencia, `now`, `session`, `let detail=''`), `:12` (delegado y `if(extra)`), `:13`–`:22` (ramas propias),
  `:23` (epílogo y `Object.assign(original,s);return original`). `lib/advanced.ts:2` (`upgrade`), `:12`–`:13`
  (`advanced` vuelve a llamar `upgrade(s)`), `:22` (`return null`). `amount` (`lib/pos.ts:8`), `cash` y `quantity`
  (`lib/advanced.ts:9`–`:10`). `sale` (`lib/pos.ts:16`) usa `new Set()` con `has`/`add`, `map` con cuerpo de
  sentencias y dos ternarios con validador o `map` en una rama; `void` (`:17`) usa `!s.returns!.some(…)`.
- **Cifras de hoy.** POS: 149 unidades, 115 por regla, 11 de oráculo, 23 para IA, `porcentaje_sin_ia` 84.6
  (`test_lector_reales.py:38` fija la meta 80). Caja: 39 / 97.4. Turnos: 14 / 92.9 (`test_lector_ensamblado.py:117`
  y `:131`). Turnos y reservas registran la bitácora con `unshift`, que no tiene sentencia: sus operaciones no tendrán
  programa (se informa; reservas no tiene meta de programas).
- **Simulación del arquitecto** (Python de solo lectura sobre `traducciones/pos/oraculo/salida/dorados.jsonl`,
  sentencia por sentencia, con la semántica del ejecutor de 3c-1: `para` sobre copia, `incluye` con SameValueZero,
  `redondear` como `Math.round`, JSON canónico con listas en orden). Programas simulados con las reglas de este
  plan: las 15 operaciones `stock`, `void`, `sale`, `return`, `payment`, `customer`, `product`, `stocktake`,
  `supplier`, `purchase`, `receive_purchase`, `cancel_purchase`, `supplier_payment`, `hold`, `remove_hold` y las
  consultas `balance`, `net_sale`, `refunded`, `supplier_balance`, `line_refund`, `tenders`: **144 de 144 dorados
  de operación y 11 de 11 de consulta coinciden**, ninguno difiere. Las otras cuatro operaciones y `expected` son
  las escritas a mano de 3c-1 (36 de 36 en su simulación). Total esperado: **190 de 190**.
- **Formas validadas antes de sellar.** Los programas esperados de los tests de las Tareas 2 y 3 pasan el S8 de
  Python de 3c-1 (copiado al scratchpad) sin errores, y sus 221 fragmentos de expresión (objetos partidos por
  miembro, `nuevo_id()` y los locales sustituidos por rutas de `entrada`) pasan hoy `Analizador::analizar` en forma
  canónica; también las 20 expresiones de la Tarea 1. Las precondiciones de `lector_caja` que fija el test de la
  Tarea 2 son las que el lector emite hoy.

## Decisiones de diseño (cerradas)

1. **Qué y dónde.** Módulo nuevo `data-py/src/hefesto_data/traductor/lector/programas.py` que, con el patrón, el
   `Lector`, las extracciones y el índice del parámetro de estado de cada consulta, construye un programa por
   operación y por consulta o un hueco. `ensamblar.leer` lo llama después de `datos_de` y pone `programa` **al final**
   de la operación (`_CLAVES_DE_OPERACION` gana `"programa"` al final) y de la consulta (una copia: la lista de
   `datos_de` no cambia, `test_lector_datos.py:225` la fija). El contrato no cambia (es el de 3c-1). Las precondiciones
   no cambian ni un byte: todo lo nuevo de las expresiones vive detrás de `Contexto.programa`. Un programa se emite
   solo si **todas** sus sentencias tienen regla; si no, la unidad queda sin `programa` y con un hueco (decisión 9).
   Nunca se aproxima: ante la duda, hueco.
2. **Expresiones en modo programa** (`expresiones.py`). `Contexto` gana `programa: bool = False`,
   `conjuntos: frozenset[str]`, `generadores: frozenset[str]` y `reemplazos: Mapping[tuple[int, int, str], str]`
   (nodo por `(start_byte, end_byte, type)` → texto ya traducido; `_traducir` lo consulta antes que la tabla).
   Función pública nueva para los tests:
   `traducir_en_programa(codigo, raices, locales=(), conjuntos=(), generadores=()) -> str` (analiza `(<codigo>);` como
   `traducir`; `locales` y `conjuntos` se traducen por su nombre). Con `programa=True`, y solo entonces:

   | TypeScript | expr-ir en modo programa |
   |---|---|
   | `{k: v, k2, ...e}` (claves `property_identifier`, forma abreviada, `spread_element`) | `{k: v', k2: k2', ...e'}`; `{}` → `{}`. Clave calculada, de cadena o número, método, getter o clave repetida → `NoTraducible` |
   | `crypto.randomUUID()` (sin argumentos, `crypto` no tapado) y `g()` con `g` en `generadores` | `nuevo_id()`; con argumentos → `NoTraducible` |
   | `(x).m(…)`, `(x).length`, `(x).reduce(…)` cuando `x` pasa a ser el primer argumento de una función (`recortar`, `cortar`, `incluye`, los de lambda, `sumar`, `largo`) | sin los paréntesis exteriores: `filtrar(estado.returns \|\| [], …)` |
   | `C ? A : B` cuya condición traducida es el literal `true` o `false` (escrito así o por sustitución de un parámetro) | la rama elegida, sin traducir la otra. Si el ternario era el único hijo de un paréntesis: sin paréntesis cuando la rama es primaria, cuando el padre del paréntesis no es un operador (argumento, elemento, valor de clave, sentencia) o cuando la rama es binaria y su operador tiene **precedencia estrictamente mayor** que el binario padre (`\|\|` `??` 1 < `&&` 2 < `==` `!=` 3 < `<` `<=` `>` `>=` 4 < `+` `-` 5 < `*` `/` `%` 6); en otro caso con paréntesis |
   | Cadena de miembros y llamadas cuya base es `non_null_expression(unary_expression(op, X))` con `op` `!` o `-` (el análisis erróneo de `!x!.m()`) | `op` + la cadena traducida con esa base reemplazada por `X` (como posfijo): `!algun(estado.items, …)`, `-largo(entrada.list)` |
   | `S.has(e)` con `S` en `conjuntos` | `incluye(S, e')`; cualquier otro uso de `S` (`S.size`, `S` suelto, `S.add` como expresión) → `NoTraducible("no_traducible", <tipo del nodo padre>)`, salvo que un parámetro de lambda lo tape |
   | omisiones de normalizadoras | ninguna: en un programa la normalización está transcrita |

3. **Locales y constantes.** Raíces como hoy: primer parámetro del despachador → `estado`, el de la acción →
   `entrada`, el tercero → `actor`; `const s = structuredClone(<estado>)` → `estado`; `new Date().toISOString()` →
   `ahora`; un local `const g = () => crypto.randomUUID()` o una función de nivel superior sin parámetros cuyo cuerpo es
   exactamente `crypto.randomUUID()` (o `return crypto.randomUUID()`) es un **generador**: no se emite, sus llamadas
   son `nuevo_id()`. Todo otro `const X = E` → `definir X = E'` (no se sustituye nunca), salvo:
   - **constante literal**: `const X = L` o `let X = L` con `L` cadena, número, `true`, `false`, `null` o
     `undefined` (→ `null`) no se emite; sus usos se reemplazan por el literal traducido. Un `let` sigue siendo
     literal mientras **toda** asignación a él en el camino de la operación sea un literal y esté en el nivel superior
     del programa (no dentro de `si`, `para` ni lambda); si no, se **materializa**: `definir X = L` en su declaración y
     `asignar X = E'` en cada asignación (se decide antes de emitir, mirando todas las asignaciones del camino de la
     operación o del cuerpo de la consulta). Así `detail` sale `'Apertura de caja'` en `open` y `definir detail = ''` +
     `asignar detail = concatenar(…)` en `stock`. Un `let X = E` con `E` no literal se materializa siempre;
   - `const X = new Set()` (sin argumentos) → `definir X = []` y `X` entra en `conjuntos`;
   - el valor de un delegado (decisión 6).

   Un nombre emitido (local del origen o generado) no puede ser reservado
   (`estado entrada ahora actor consulta nuevo_id true false null`) ni repetir uno definido en el mismo bloque del
   programa: si un local **del origen** choca → `programa_nombre`. Los nombres **generados** (decisión 5) toman el nombre
   base y, si está visible en la pila de bloques, es reservado o lo declara más adelante el mismo bloque del origen, el
   primer libre de `base_2`, `base_3`, …
4. **Sentencias** (una cadena de reglas `REGLAS_DE_SENTENCIA`, como `REGLAS_DE_EFECTO`; la primera que aplica
   decide; ninguna → `programa_sentencia` con el tipo del nodo):

   | TypeScript | Programa |
   |---|---|
   | `check(c, m)` con `check` precondición directa | `exigir` con `precondicion` = el id del sitio (decisión 8) y `condicion` = `c` linealizada (decisión 5); `mensaje` solo si `m`, resuelto como hace `_mensaje`, es una plantilla (su traducción) |
   | llamada a un validador como sentencia (`amount(x)`) | su cuerpo en línea (decisión 5); el valor se descarta |
   | llamada a una normalizadora (`_normalizadora`) pasándole una raíz de estado | por cada `p.k ??= E`: `si estado.k == null entonces [asignar estado.k = E']` (`E` en modo programa: `[]`, `{}`, literales). Una normalizadora con otra cosa que `??=` sobre ese parámetro y `return` → `programa_sentencia`. Si la misma normalizadora ya se transcribió antes en el nivel superior del programa y entre medio no hay ningún `asignar` con destino exactamente `estado.k` (`k` una de sus claves) ni `fundir` con destino `estado`, no se vuelve a transcribir |
   | `const`/`let` | decisión 3 (y decisión 5 para validadores, `map` y ternarios) |
   | `D.p1.….pn = E` (`D` raíz `estado` o local; propiedades) | `asignar D.p1.….pn = E'` |
   | `X = E` con `X` un `let` materializado | `asignar X = E'` |
   | `R.push(E)` (un argumento) | `agregar R, E'`; si `R` es un local suelto, solo cuando es una lista creada por el programa (`[]` de un `Set`, de un `map` o literal); si no → `programa_alias` |
   | `S.add(E)` con `S` conjunto | `agregar S, E'` |
   | `Object.assign(D, E)` (dos argumentos) | `fundir D, E'`; `Object.assign(<param 0 del despachador>, <clon de estado>)` es la **despedida**: no se emite |
   | `if (c) A else B` | `si c' entonces [A] sino [B]` (`sino` solo si hay `else`); si `c` es una comparación de despacho del despacho en curso (`_evaluar`), se resuelve en lectura: solo se transcribe la rama tomada, sin `si` |
   | `for (const x of E) S` y `E.forEach(x => S)` (flecha de un parámetro, cuerpo de sentencias o de expresión) | `para x de E' hacer [S]` |
   | `{ … }` | sus sentencias en línea |
   | `return` | decisión 6 (operaciones) y 7 (consultas) |
   | `throw`, `+=`, `++`, `delete`, `unshift`, `splice`, `sort`, `pop`, `shift`, `set`, `clear`, `while`, `switch`, `try`, `for…in`, subíndices como destino, `entrada`/`ahora`/`actor` como destino, otras llamadas | `programa_sentencia` |

5. **Linealización** (cuando una expresión de sentencia contiene validadores o una flecha de sentencias):
   - **Validador en línea.** Un validador (`patron.validadores`) con cuerpo de sentencias que termina en su único
     `return R` se transcribe: sus parámetros se sustituyen por los argumentos traducidos en el contexto del llamador
     (como `marco_de_llamada`; uno ausente toma su valor por omisión, o `null`); sus `const` son `definir` con nombre
     generado (decisión 3); sus `check` son `exigir`; un validador anidado se transcribe igual. Si la llamada es el
     valor entero de `const X = V(…)` y `R` es un local del validador, ese local se llama `X` (`const n=amount(…)` →
     `definir n = numero(…)`); si no, el sitio de la llamada se reemplaza (con `reemplazos`) por la traducción de `R`.
     Un argumento con `nuevo_id()` o con otro validador → `programa_orden`.
   - **Orden de evaluación.** Dentro de la expresión, en el orden de JavaScript (miembros de objeto y elementos de lista
     de izquierda a derecha, operandos izquierda → derecha, argumentos en orden), cada parte con `nuevo_id()` que se
     evalúa **antes** del último validador se iza: la unidad que se iza es siempre el **valor entero de un miembro
     directo** del objeto (`definir <clave> = <valor>`, nombre = la clave, con la regla de nombres generados; así
     `id: old?.id || uid()` da `definir id = old.id || nuevo_id()`), y se reemplaza por ese local; las partes puras
     quedan donde están. Así
     `{id:uid(),opened:now,opening:amount(a.opening,true),adjustments:[]}` da `definir id = nuevo_id()`,
     `definir n = numero(entrada.opening)`, `exigir es_entero_seguro(n) && n >= 0` y
     `{id: id, opened: ahora, opening: n, adjustments: []}`. Un validador en el operando derecho de `&&`,
     `||` o `??`, en una rama de ternario fuera de la regla siguiente o dentro de una lambda, o un `nuevo_id()` que
     habría que izar y no está en otro miembro directo del objeto (por ejemplo, dentro del mismo miembro que el
     validador) → `programa_orden` (con el tipo del nodo de la llamada).
   - **Ternario en una declaración.** `const X = C ? A : B` donde `A` o `B` tienen validador o `map` de sentencias →
     `definir X = null` y `si C' entonces [<A linealizada>; asignar X = A'] sino [<B linealizada>; asignar X = B']`.
     Un validador en `C` → `programa_orden`.
   - **`map` de sentencias.** `E.map(p => { S…; return R })` como valor entero de `const X` (o rama de la regla
     anterior) con flecha de un solo parámetro identificador, cuerpo de sentencias con un único `return R` al final →
     `definir X = []` (o `asignar X = []` en la rama), `para p de E' hacer [S…; <R linealizada>; agregar X, R']`. Si
     el cuerpo nombra `X`, → `programa_nombre`. En cualquier otro sitio, una flecha de sentencias es
     `programa_no_traducible` (tipo `arrow_function`).
   - **Guarda de alias en bucles.** Dentro de un `para p de E`, un `agregar` con destino de dos o más segmentos cuyo
     último segmento es igual al último de `E` → `programa_alias` (JavaScript recorre la lista viva y el programa una
     copia). También `programa_alias` un `agregar` sobre una lista propia (un local) **después** de que esa lista se
     usó como valor de un `definir`, `asignar`, `agregar` o `fundir` (en PHP una lista se copia al guardarla; en
     JavaScript se comparte): en el POS, `lines` y `payments` se llenan antes de guardarse en `sale`.
   - `E'` del `de` de un `para` se traduce sin los paréntesis exteriores.
6. **Despacho, delegados y fin de una operación.** El programa recorre, en orden, las sentencias de cada función del
   camino de la operación (despachador y delegados):
   - Un `if` de despacho (`es_if_de_despacho`) se recorre eslabón a eslabón: una condición se decide en lectura si es
     una comparación de despacho (`_evaluar`) o un identificador con valor conocido (constante literal → su verdad de
     JavaScript; valor de delegado «verdadero por construcción» → verdadero). El primer eslabón verdadero aporta su
     consecuencia y la cadena termina; si ninguno lo es y hay `else`, aporta el `else`. Una condición que no se puede
     decidir → `programa_despacho`.
   - Una sentencia con llamada a un delegado (`const X = D(args)` o `D(args);`) recorre el cuerpo de `D` con sus
     parámetros ligados: un argumento que es una raíz → la misma raíz; un local del programa → ese local (renombrado si
     hace falta); otro argumento → `programa_sentencia`. El recorrido de `D` termina en su primer `return V` del nivel
     superior (también dentro de un `if` de despacho resuelto) o al caer del final (`V` = `null`). Si `V` es literal,
     `X` es una constante literal; si es una plantilla con al menos un fragmento de texto no vacío, es **verdadero por
     construcción**: `definir X = V'`; cualquier otro `V` → `programa_despacho` (tipo `return_statement`). Para una
     operación que no es del delegado, todos sus `if` de despacho son falsos y el delegado aporta solo lo que haga antes
     (en el POS, el segundo `upgrade(s)`, que no se repite) y `X = null`.
   - `return` en una función del camino: en el despachador, `return <raíz de estado o parámetro 0>` → `devolver`
     (nada si es la última sentencia); en un delegado, solo el `return V` que acaba su recorrido; cualquier otro
     `return` → `programa_retorno`.
   - Un `throw` alcanzado → `programa_sentencia`.
7. **Consultas.** Cada consulta del patrón: su parámetro de estado (el índice que ya decide `_consultas`; nuevo campo
   `estado_de_consultas: dict[str, int | None]` en el resultado de `datos_de`) es `estado`; los demás son locales con su
   nombre original. Cuerpo de expresión → `[devolver E']`. Cuerpo de sentencias: `const`/`let` (decisión 3), `if` →
   `si`, `for…of` → `para`, `X = E` sobre un `let` materializado → `asignar`, `return E` → `devolver E'` (también
   dentro de `si`/`para`), `return;` → `devolver`. Cualquier otra sentencia, un `check` o un validador →
   `programa_sentencia`. Una llamada a una consulta desde cualquier programa es `consulta.<id>(…)` **sin el argumento
   en la posición del estado** de la consulta llamada; las demás posiciones se traducen en orden. Un auxiliar puro se
   sustituye como hoy, pero su cuerpo se traduce en modo programa.
8. **Ids de las precondiciones** (en un `exigir`, primero se busca el id y después se traduce la condición).
   `Extraccion` gana `ids_de_sitio: dict[tuple[str, Clave, str | None, Clave | None], str]` = `(ruta de la llamada, clave(llamada), ruta del origen o None, clave(origen) o None)` → id, lleno en `_extraer_una`
   con el mismo `pid` que hoy. Un `check` directo se busca con `(archivo, su llamada, None, None)`; uno dentro de un
   validador, con `(archivo de la llamada raíz, la llamada raíz del ámbito, archivo del validador, el check)`. Sin id
   (por ejemplo, un `check` del epílogo, que `_precondiciones_de` no recorre) → `programa_sin_precondicion`.
9. **Huecos.** La primera sentencia sin regla, en el orden del programa, decide. Hueco
   `{"nodo": "operaciones/<id>/programa" | "consultas/<id>/programa", "motivo": m, "destino": "ia", "archivo": …,
   "linea": …, "tipo_de_nodo": t}`; `archivo` y `linea` son los de la sentencia del origen que falló (puede estar en un
   delegado o en un validador). `m` sale de esta lista cerrada:

   | Motivo | Cuándo |
   |---|---|
   | `programa_sentencia` | sentencia o llamada sin regla (`unshift`, `throw`, `+=`, …) |
   | `programa_no_traducible` | una expresión lanza `NoTraducible` (tipo = el del error); si su motivo es `expresion_demasiado_larga` el hueco es `programa_excede`, y si es `programa_orden` (lo lanza el resolvedor de llamadas del programa ante un validador que no se pudo izar), `programa_orden` |
   | `programa_orden` | validador o `nuevo_id()` en una posición que no se puede linealizar sin cambiar el orden de JavaScript |
   | `programa_sin_precondicion` | `check` sin id de precondición en el IR |
   | `programa_despacho` | eslabón o valor de delegado que no se decide en lectura |
   | `programa_nombre` | local del origen con nombre reservado o repetido en el mismo bloque; `map` que nombra su destino |
   | `programa_alias` | escritura a través de un local que no es lista propia; guarda de alias en un bucle |
   | `programa_retorno` | `return` fuera de las formas de la decisión 6 |
   | `programa_excede` | una expresión de más de 1000 caracteres, más de 500 sentencias u 8 niveles |

   Antes de emitir, cada programa pasa `errores_de_programa` (S8 de Python); si da errores (no debería), no se emite:
   `programa_tope` → `programa_excede`, `programa_local` → `programa_nombre`, otro → `programa_no_traducible`, con
   `tipo_de_nodo` `""` y la línea de la operación o consulta. Los huecos no llevan texto del origen.
10. **Informe y unidades.** `informe["programas"]`, justo después de `unidades`:
    `{"operaciones": {"total": n, "con_programa": k}, "consultas": {"total": n, "con_programa": k}, "motivos": {motivo: cuántas unidades}}`
    (claves de `motivos` ordenadas; `{}` si no hay). `_unidades` suma una sexta clase `programas`, al final, con una
    unidad por operación (`operaciones/<id>/programa`) y por consulta (`consultas/<id>/programa`): por regla si tiene
    programa, para IA si tiene su hueco. `porcentaje_sin_ia` = (total − para IA) / total sobre las seis clases. Efecto:
    POS 175 unidades; con las 26 unidades con programa, 141 por regla, 11 de oráculo, 23 para IA, **86.9 %** (antes
    84.6); con la meta mínima (24), 85.7 %. Caja 48/45/2/1 → 93.8 y 97.9. Turnos 18/12/2/4 → 66.7 y 77.8 (sus tres
    operaciones quedan para IA por `unshift`). Ninguna meta existente baja: la del POS (80) se cumple y el test real
    nuevo exige además no bajar de 84.6.
11. **Observar** conserva `programa` (lo comprueba un test, sin cambiar código) y copia `programas` del informe
    (`_COPIADAS` gana `"programas"`).
12. **Meta mínima** (la exigen los tests reales de las Tareas 4 y 5):

    | Unidad | Reglas que pide | Meta |
    |---|---|---|
    | `open`, `close`, `cash`, `settings` | prólogo, validador en objeto y en asignación, constante literal, despedida | sí: iguales a `programas.json` de 3c-1 |
    | `stock`, `void`, `payment`, `customer`, `product` | `let` materializado, `para`, reasociación de `!x!`, objetos con `...`, tres validadores con nombres generados | sí |
    | `stocktake`, `supplier`, `supplier_payment`, `remove_hold`, `receive_purchase`, `cancel_purchase` | delegado con valor plantilla o literal, `if` de despacho anidado, `upgrade` repetido | sí |
    | `purchase`, `hold` | `Set`, `map` de sentencias con validadores | sí |
    | `sale`, `return` | todo lo anterior junto: ternario con validador y con `map`, consultas con bucle, `flatMap` | **esperadas, fuera del piso**: simuladas 37/37 y 22/22; son las que más reglas combinan |
    | las 7 consultas | `devolver`, `si`, `para`, `let`, llamadas sin el estado | sí (`expected`, `tenders` iguales a 3c-1) |

    Piso: 17 operaciones y 7 consultas con programa, **131 dorados en `coincide`** (111 de operación, 20 de consulta) y
    **ningún dorado en otra clase que `coincide` o `sin_programa`**. Esperado: 19 + 7 y **190 de 190**. Ninguna de las
    26 unidades del POS es no representable con estas reglas.

## Reglas duras para el constructor

**Bloques interrumpidos (2-dic-2026):** Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

**Regla de aislamiento (incidente del 1-dic-2026; manda sobre cualquier otra instrucción de este plan):**
- Prohibido usar `docker`, `podman` o `nerdctl` en cualquier forma, e inspeccionar contenedores, procesos o
  servicios ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.).
- Prohibido leer el entorno, archivos `.env`, credenciales o secretos de otros proyectos, usuarios o sesiones.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es el que fija este plan (sqlite en memoria o el intérprete indicado); no se cambia.
  Si algo exige otro motor, un contenedor o una credencial, se detiene la tarea y se escribe `bloqueo.md`.


- TDD por tarea: test rojo (`--rojo`), código mínimo, verde, commit local con `git commit --only -m "<mensaje>" --
  <rutas>`. Mensajes en español, sin `Co-Authored-By` ni mención a IA. Sin push.
- Los tests nuevos se copian **tal cual**. Se permite partir líneas, reordenar imports, lo que pidan `ruff format`,
  `ruff check --fix --select I`, Pint o PHPStan. Si una aserción contradice una regla de este plan, no se edita:
  `$D/bloqueo.md` con la evidencia y se sigue con lo que no dependa de ella. **Tests existentes que este plan autoriza a
  cambiar, y solo así:** los literales de la Tarea 3 (`test_lector_ensamblado.py` y `test_lector_reales.py`).
- **Programas esperados y dorados.** Un programa que el lector emite y difiere de un dorado es un defecto del lector:
  se corrige la regla o, si el origen no es representable, se deja de emitir con su hueco y se declara en `reporte.md`.
  Nunca se toca un dorado, `programas.json` de 3c-1 ni una expresión para que coincida. Si un programa esperado de los
  tests de este plan no sale y la regla está bien aplicada, es un defecto del plan → `bloqueo.md` con la salida literal.
- No se modifica nada de 3c-1 (`generador/`, esquemas, `programa.py`, `contracts.py`, sus tests y fixtures). Si el
  ejecutor de 3c-1 no cumple el test «agrega en una lista local definida fuera del bucle» de la Tarea 5, `bloqueo.md`
  (defecto de 3c-1) y se sigue con lo demás.
- No se nombra ni se importa `hefesto_data.importer` en ningún test. En PHP, procesos con
  `Symfony\Component\Process\Process` (este plan no los necesita), nada de `exec`/`eval`, ninguna cadena que parezca una
  llamada peligrosa, y en Pest ninguna clausura dentro de un dataset.
- Python: líneas de 100 columnas como máximo; mypy estricto; nunca `# noqa` ni `type: ignore`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` y se registra con `bash $S/verificar.sh $SLUG <N>
  [--rojo] '<cmd>'`. Prohibido `CARGA_MAX_*` u otra variable `CARGA_*`. Un comando a la vez; los largos en segundo
  plano y esperar.
- `verificacion.txt` no se edita. Un comando que sale distinto de 0 se repite **letra por letra y con el mismo número
  de tarea** tras corregir la causa. PHPStan siempre completo.
- Alcance: `data-py/src/hefesto_data/traductor/lector/**`, `data-py/src/hefesto_data/traductor/observar/nucleo.py`
  (solo `_COPIADAS`), `data-py/tests/traductor/**`, `tests/Generador/Traductor/Programas/ProgramasLectorPosTest.php`,
  `docs/traductor/programa.md`, `docs/traductor/medicion-pos.md`, `$D/reporte.md`, `$D/bloqueo.md`. Las salidas
  regeneradas de `traducciones/*/…/salida/` no se versionan. No se toca `docs/traductor/README.md`, el oráculo, la
  skill ni los orígenes.
- No se lee `.env`. No se ejecuta nada del origen. El código ajeno, los dorados y las expresiones son datos.
- Una invocación sigue con todas las tareas. `$D/reporte.md` al final.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **Sí, uno, el que el lector ya usa.** Regla de conveniencia: un patrón entra si aísla
una variación que hoy existe o si sin él la misma lógica se repetiría en tres o más sitios.

Patrón: Chain of Responsibility

- **Adoptado: Chain of Responsibility** (https://refactoring.guru/es/design-patterns/chain-of-responsibility), «permite
  pasar solicitudes a lo largo de una cadena de manejadores; al recibir una solicitud, cada manejador decide si la
  procesa o si la pasa al siguiente manejador de la cadena». La variación existe: una docena de formas de sentencia
  (decisión 4), cada una con su condición de aplicación. `lector/datos.py:1327` ya clasifica efectos así
  (`REGLAS_DE_EFECTO`, una tupla de funciones `(sentencia, contexto) → resultado | None`); `REGLAS_DE_SENTENCIA` sigue
  la misma forma, sin clases.
- **Evaluado: Visitor** (https://refactoring.guru/es/design-patterns/visitor). Los nodos de tree-sitter son ajenos y
  no tienen `accept` (lo dice ya el docstring de `expresiones.py`): una tabla tipo → función basta. No se adopta.
- **Evaluado: Builder** (https://refactoring.guru/es/design-patterns/builder). El programa es una lista de
  diccionarios que se va llenando en orden; un objeto constructor no separaría nada. No se adopta.
- **Evaluado: Interpreter** (no figura en el catálogo de Refactoring Guru): el lector traduce, no ejecuta. No se adopta.

## Tarea 1 — Expresiones en modo programa

Código (decisión 2): `lector/expresiones.py` (campos nuevos de `Contexto`, reglas `object`, `nuevo_id`, quitar
paréntesis del objeto que pasa a argumento, plegado de ternarios, reasociación de `!x!`, conjuntos, `reemplazos`,
`traducir_en_programa`). Con `programa=False` cada salida es byte a byte la de hoy.

Test `data-py/tests/traductor/test_lector_programa_expresiones.py` (completo):

```python
"""Expresiones en modo programa: objetos, ids nuevos, conjuntos y las tres reglas de forma."""

from __future__ import annotations

import pytest

from hefesto_data.traductor.lector.expresiones import (
    NoTraducible,
    traducir,
    traducir_en_programa,
)

RAICES = {"a": "entrada", "s": "estado", "now": "ahora"}

# (código TypeScript, locales, conjuntos, generadores, texto esperado)
CASOS: list[tuple[str, tuple[str, ...], tuple[str, ...], tuple[str, ...], str]] = [
    ("{id:a.id,qty:1}", (), (), (), "{id: entrada.id, qty: 1}"),
    (
        "{...a.p,sku:String(a.p.sku||'').trim().slice(0,60)}",
        (),
        (),
        (),
        "{...entrada.p, sku: cortar(recortar(texto(entrada.p.sku || '')), 0, 60)}",
    ),
    ("{lines,total,at:now}", ("lines", "total"), (), (), "{lines: lines, total: total, at: ahora}"),
    ("{}", (), (), (), "{}"),
    ("crypto.randomUUID()", (), (), (), "nuevo_id()"),
    ("uid()", (), (), ("uid",), "nuevo_id()"),
    ("{id:uid(),n:crypto.randomUUID()}", (), (), ("uid",), "{id: nuevo_id(), n: nuevo_id()}"),
    (
        "(s.returns||[]).filter((r:any)=>r.sale===a.id)",
        (),
        (),
        (),
        "filtrar(estado.returns || [], r => r.sale == entrada.id)",
    ),
    (
        "(c.adjustments||[]).reduce((n:number,x:any)=>n+x.amount,0)",
        ("c",),
        (),
        (),
        "sumar(c.adjustments || [], x => x.amount)",
    ),
    (
        "(s.orders||[]).filter((o:any)=>o.ok).length>0",
        (),
        (),
        (),
        "largo(filtrar(estado.orders || [], o => o.ok)) > 0",
    ),
    ("(a.name||'').trim()", (), (), (), "recortar(entrada.name || '')"),
    (
        "Number.isSafeInteger(n)&&(true?n>=0:n>0)",
        ("n",),
        (),
        (),
        "es_entero_seguro(n) && n >= 0",
    ),
    ("a.ok||(false?a.n>=0:a.n>0)", (), (), (), "entrada.ok || entrada.n > 0"),
    ("a.k*(true?a.x+1:0)", (), (), (), "entrada.k * (entrada.x + 1)"),
    ("true?a.x:a.y", (), (), (), "entrada.x"),
    (
        "!s.items!.some((x:any)=>x.id===a.id)",
        (),
        (),
        (),
        "!algun(estado.items, x => x.id == entrada.id)",
    ),
    ("-a.list!.length", (), (), (), "-largo(entrada.list)"),
    ("ids.has(a.id)", (), ("ids",), (), "incluye(ids, entrada.id)"),
    ("!ids.has(l.id)", ("l",), ("ids",), (), "!incluye(ids, l.id)"),
    (
        "sale.tenders||[{method:sale.method,amount:sale.total}]",
        ("sale",),
        (),
        (),
        "sale.tenders || [{method: sale.method, amount: sale.total}]",
    ),
    ("a.p?{...a.p}:null", (), (), (), "entrada.p ? {...entrada.p} : null"),
    ("a.lines.map((l:any)=>({id:l.id}))", (), (), (), "mapear(entrada.lines, l => ({id: l.id}))"),
]


@pytest.mark.parametrize(("codigo", "locales", "conjuntos", "generadores", "esperado"), CASOS)
def test_traduce_en_modo_programa(
    codigo: str,
    locales: tuple[str, ...],
    conjuntos: tuple[str, ...],
    generadores: tuple[str, ...],
    esperado: str,
) -> None:
    obtenido = traducir_en_programa(codigo, RAICES, locales, conjuntos, generadores)
    assert obtenido == esperado


NO_TRADUCIBLES: list[tuple[str, tuple[str, ...], tuple[str, ...], tuple[str, ...]]] = [
    ("{[a.k]:1}", (), (), ()),
    ("{f(){return 1}}", (), (), ()),
    ("{'k':1}", (), (), ()),
    ("{a:1,a:2}", (), (), ()),
    ("crypto.randomUUID(1)", (), (), ()),
    ("uid(1)", (), (), ("uid",)),
    ("ids.size", (), ("ids",), ()),
    ("ids.add(a.id)", (), ("ids",), ()),
    ("b.c", (), (), ()),
]


@pytest.mark.parametrize(("codigo", "locales", "conjuntos", "generadores"), NO_TRADUCIBLES)
def test_lo_que_no_tiene_regla_no_se_traduce(
    codigo: str, locales: tuple[str, ...], conjuntos: tuple[str, ...], generadores: tuple[str, ...]
) -> None:
    with pytest.raises(NoTraducible):
        traducir_en_programa(codigo, RAICES, locales, conjuntos, generadores)


def test_un_conjunto_usado_fuera_de_has_dice_el_nodo_que_lo_usa() -> None:
    with pytest.raises(NoTraducible) as error:
        traducir_en_programa("ids.size===0", RAICES, (), ("ids",), ())
    assert (error.value.motivo, error.value.tipo_de_nodo) == ("no_traducible", "member_expression")


def test_un_parametro_de_lambda_tapa_al_conjunto() -> None:
    texto = traducir_en_programa("a.l.some((ids:any)=>ids.size)", RAICES, (), ("ids",), ())
    assert texto == "algun(entrada.l, ids => ids.size)"


@pytest.mark.parametrize(
    ("codigo", "esperado"),
    [
        ("(s.r||[]).filter((x:any)=>x)", "filtrar((estado.r || []), x => x)"),
        ("a.n&&(true?a.x>=0:a.x>0)", "entrada.n && (true ? entrada.x >= 0 : entrada.x > 0)"),
        ("(a.name||'').trim()", "recortar((entrada.name || ''))"),
    ],
)
def test_en_modo_precondicion_nada_cambia(codigo: str, esperado: str) -> None:
    assert traducir(codigo, RAICES) == esperado


@pytest.mark.parametrize(
    "codigo",
    [
        "{a:1}",
        "crypto.randomUUID()",
        "!s.items!.some((x:any)=>x.id)",
        "a.lines.map((l:any)=>({id:l.id}))",
    ],
)
def test_en_modo_precondicion_lo_nuevo_sigue_sin_traducirse(codigo: str) -> None:
    with pytest.raises(NoTraducible):
        traducir(codigo, RAICES)
```

```
bash $S/verificar.sh traductor-lector-programa-r2 1 'test -f data-py/src/hefesto_data/traductor/programa.py && test -f generador/Traductor/Emisor/ProgramasEmitter.php && test -f generador/Traductor/Programas/Runtime/Ejecutor.php && test -f tests/Generador/fixtures/traductor/programa/pos/programas.json && echo 3c-1-integrado'
bash $S/verificar.sh traductor-lector-programa-r2 1 'F=.superpowers/minimax/traductor-lector-programa-r2/base-carril.txt; test -s .superpowers/minimax/traductor-lector-programa/base-carril.txt && cat .superpowers/minimax/traductor-lector-programa/base-carril.txt'
bash $S/verificar.sh traductor-lector-programa-r2 1 --rojo '~/bin/carga-segura tr-lp-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_programa_expresiones.py'
bash $S/verificar.sh traductor-lector-programa-r2 1 '~/bin/carga-segura tr-lp-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_programa_expresiones.py'
bash $S/verificar.sh traductor-lector-programa-r2 1 '~/bin/carga-segura tr-lp-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
```

El último confirma que ninguna precondición cambió. Commit:
`feat(traductor): expresiones del lector en modo programa con objetos, ids y conjuntos`.

## Tarea 2 — Programas de operaciones y consultas

Código: `lector/programas.py` (nuevo; decisiones 3 a 9), `operaciones.py` (`Extraccion.ids_de_sitio`, decisión 8),
`datos.py` (`estado_de_consultas` en el resultado de `datos_de`, extraído de `_consultas` sin cambiar su
comportamiento), `ensamblar.py` (llamar al constructor de programas, `programa` al final de operaciones y consultas,
huecos de programa en `huecos`). El informe y las unidades son de la Tarea 3.

Las fuentes `REGLAS`, `FALLOS` y `DELEGADO` del test están escritas para cubrir cada regla y cada motivo; las líneas
de los huecos son las de esas cadenas (una sentencia por línea donde importa). Test
`data-py/tests/traductor/test_lector_programas.py` (completo; la Tarea 3 añade funciones al final):

```python
"""Programas que emite el lector: cada regla de traducción sobre fuentes pequeñas (carril 3c-2).

Los programas esperados están escritos a mano desde el TypeScript de cada fuente; las precondiciones
son las que el lector ya emite hoy (este carril no las cambia).
"""

from __future__ import annotations

import tempfile
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.traductor.contracts import contract_errors
from hefesto_data.traductor.lector.ensamblar import Lectura, escribir, leer
from hefesto_data.traductor.programa import errores_de_programa

FIXTURES = Path(__file__).resolve().parent / "fixtures"
CAJA = FIXTURES / "lector_caja"
TURNOS = FIXTURES / "lector_turnos"

CHECK = "const check=(ok:any,msg:string)=>{if(!ok)throw new Error(msg)};\n"
REGLAS = (
    CHECK + "const uid=()=>crypto.randomUUID();\n"
    "function money(v:any,zero=false){const n=Number(v);"
    "check(Number.isSafeInteger(n)&&(zero?n>=0:n>0),'Importe');return n}\n"
    "function fix(s:any){s.items??=[];s.meta??={};return s}\n"
    "export function count(s:any,id:string){let k=0;for(const x of s.items){if(x.id===id){k=k+1}}"
    "return k}\n"
    "export function run(original:any,a:any){const s=structuredClone(original);fix(s);"
    "check(typeof a.requestId==='string','Falta id');const now=new Date().toISOString();"
    "let note='';\n"
    "if(a.type==='add'){const ids=new Set();const rows=a.rows.map((r:any)=>{"
    "check(!ids.has(r.id),'Repetida');ids.add(r.id);return {id:uid(),qty:money(r.qty)}});"
    "s.items.push({id:uid(),rows,price:money(a.price),cost:money(a.cost,true)});"
    "note=`Alta: ${a.id}`}\n"
    "else if(a.type==='pay'){const got=a.method==='cash'?money(a.cash,true):0;"
    "const tags=a.mixed?a.tags.map((t:any)=>{check(t.ok,'Etiqueta');return t.name}):[];"
    "s.meta.paid=got;s.meta.tags=tags;fix(s);s.items=[];fix(s);note='Pago'}\n"
    "else if(a.type==='walk'){for(const x of s.items){x.seen=true}"
    "a.rows.forEach((r:any)=>{check(count(s,r.id)<9,`Tope ${r.id}`);s.items.push({id:r.id})});"
    "note='Recorrido'}\n"
    "else if(a.type==='gone'){check(!s.items!.some((x:any)=>x.id===a.id),'Existe');"
    "if(a.skip){note='Nada'}note='Hecho'}\n"
    "else throw new Error('Desconocida');s.log.push({id:uid(),at:now,note});"
    "Object.assign(original,s);return original}\n"
)
FALLOS = (
    CHECK + "function money(v:any){const n=Number(v);check(Number.isSafeInteger(n)&&n>0,'Importe');"
    "return n}\n"
    "export function run(s:any,a:any){\n"
    "if(a.type==='front'){check(a.id,'Falta');s.items.unshift({id:a.id})}\n"
    "else if(a.type==='lazy'){check(a.id&&money(a.n)>1,'Corto')}\n"
    "else if(a.type==='size'){const ids=new Set();check(ids.size===0,'Vacío');ids.add(a.id)}\n"
    "else if(a.type==='early'){if(a.stop)return s;s.items.push({id:a.id})}\n"
    "else if(a.type==='nul'){if(a.stop)return null;s.items.push({id:a.id})}\n"
    "else if(a.type==='named'){const entrada=a.id;s.items.push({id:entrada})}\n"
    "else if(a.type==='copy'){const list=s.items;list.push({id:a.id})}\n"
    "else throw new Error('Desconocida');check(s.items.length<100,'Lleno');return s}\n"
)
DELEGADO = (
    "function norm(s:any){s.extra??=[];return s}\n"
    "function side(s:any,a:any,now:string){norm(s);\n"
    "if(a.type==='tpl'){s.extra.push({at:now});return `Hecho ${a.id}`}\n"
    "if(a.type==='lit'){return 'Literal'}\n"
    "if(a.type==='dyn'){return a.label}\n"
    "return null}\n"
    "export function run(original:any,a:any){const s=structuredClone(original);norm(s);"
    "const now=new Date().toISOString();let detail='';\n"
    "const r=side(s,a,now);if(r){detail=r}\n"
    "else if(a.type==='own'){detail='Propia'}\n"
    "else if(a.type==='other'){detail='Otra'}\n"
    "else throw new Error('Desconocida');s.log.push({at:now,detail});"
    "Object.assign(original,s);return original}\n"
)


PROLOGO_CAJA = [
    {
        "op": "exigir",
        "condicion": "es_texto(entrada.requestId) && largo(entrada.requestId) > 5",
        "precondicion": "falta_identificador",
    },
    {
        "op": "si",
        "condicion": "incluye(estado.processed, entrada.requestId)",
        "entonces": [{"op": "devolver"}],
    },
]
ORDERS = {
    "op": "si",
    "condicion": "estado.orders == null",
    "entonces": [{"op": "asignar", "destino": "estado.orders", "valor": "[]"}],
}
PROCESADA = {"op": "agregar", "destino": "estado.processed", "valor": "entrada.requestId"}


def bitacora(detalle: str) -> dict[str, str]:
    return {
        "op": "agregar",
        "destino": "estado.log",
        "valor": f"{{id: nuevo_id(), date: ahora, action: entrada.type, detail: {detalle}}}",
    }


PEDIDO = {"op": "definir", "nombre": "o", "valor": "buscar(estado.orders, x => x.id == entrada.id)"}
PEDIDO_EN_BORRADOR = {
    "op": "exigir",
    "condicion": "o && o.status == 'draft'",
    "precondicion": "el_pedido_ya_fue_procesado",
}

CAJA_PROGRAMAS = {
    "order": [
        *PROLOGO_CAJA,
        ORDERS,
        {
            "op": "exigir",
            "condicion": "algun(estado.items, x => x.id == entrada.item)",
            "precondicion": "producto_invalido",
        },
        {
            "op": "exigir",
            "condicion": "cortar(recortar(texto(entrada.ref || '')), 0, 150)",
            "precondicion": "referencia_obligatoria",
        },
        {"op": "definir", "nombre": "ids", "valor": "[]"},
        {"op": "definir", "nombre": "lines", "valor": "[]"},
        {
            "op": "para",
            "nombre": "l",
            "de": "entrada.lines",
            "hacer": [
                {
                    "op": "exigir",
                    "condicion": "!incluye(ids, l.id)",
                    "precondicion": "linea_duplicada",
                },
                {"op": "agregar", "destino": "ids", "valor": "l.id"},
                {"op": "agregar", "destino": "lines", "valor": "{id: l.id, qty: numero(l.qty)}"},
            ],
        },
        {
            "op": "agregar",
            "destino": "estado.orders",
            "valor": "{id: nuevo_id(), date: ahora, item: entrada.item, "
            "ref: cortar(recortar(texto(entrada.ref || '')), 0, 150), lines: lines, "
            "status: 'draft'}",
        },
        bitacora("'Pedido creado'"),
        PROCESADA,
    ],
    "receive_order": [
        *PROLOGO_CAJA,
        ORDERS,
        PEDIDO,
        PEDIDO_EN_BORRADOR,
        {"op": "asignar", "destino": "o.status", "valor": "'received'"},
        {"op": "asignar", "destino": "o.receivedAt", "valor": "ahora"},
        bitacora("'Pedido recibido'"),
        PROCESADA,
    ],
    "cancel_order": [
        *PROLOGO_CAJA,
        ORDERS,
        PEDIDO,
        PEDIDO_EN_BORRADOR,
        {"op": "asignar", "destino": "o.status", "valor": "'cancelled'"},
        bitacora("'Pedido cancelado'"),
        PROCESADA,
    ],
    "drop": [
        *PROLOGO_CAJA,
        ORDERS,
        {
            "op": "exigir",
            "condicion": "algun(estado.orders, x => x.id == entrada.id)",
            "precondicion": "pedido_inexistente",
        },
        {
            "op": "asignar",
            "destino": "estado.orders",
            "valor": "filtrar(estado.orders, x => x.id != entrada.id)",
        },
        bitacora("'Pedido retirado'"),
        PROCESADA,
    ],
    "sell": [
        *PROLOGO_CAJA,
        {"op": "definir", "nombre": "detail", "valor": "''"},
        ORDERS,
        {
            "op": "definir",
            "nombre": "p",
            "valor": "buscar(estado.items, x => x.id == entrada.id && x.active)",
        },
        {"op": "exigir", "condicion": "p", "precondicion": "producto_no_disponible"},
        {"op": "definir", "nombre": "q", "valor": "numero(entrada.qty)"},
        {"op": "exigir", "condicion": "es_finito(q) && q > 0", "precondicion": "cantidad_invalida"},
        {
            "op": "exigir",
            "condicion": "p.stock >= q",
            "precondicion": "stock_insuficiente",
            "mensaje": "concatenar('Stock insuficiente: ', p.name)",
        },
        {
            "op": "si",
            "condicion": "entrada.note",
            "entonces": [
                {
                    "op": "exigir",
                    "condicion": "largo(recortar(texto(entrada.note))) <= 80",
                    "precondicion": "nota_muy_larga",
                }
            ],
        },
        {
            "op": "exigir",
            "condicion": "incluye(['cash', 'card'], entrada.method)",
            "precondicion": "medio_invalido",
        },
        {"op": "definir", "nombre": "paid", "valor": "numero(entrada.paid)"},
        {
            "op": "exigir",
            "condicion": "es_entero_seguro(paid) && paid >= 0",
            "precondicion": "importe_invalido",
        },
        {"op": "asignar", "destino": "p.stock", "valor": "p.stock - q"},
        {
            "op": "agregar",
            "destino": "estado.tickets",
            "valor": "{id: nuevo_id(), date: ahora, item: p.id, qty: q, amount: paid, "
            "method: entrada.method, void: false}",
        },
        {"op": "asignar", "destino": "detail", "valor": "concatenar('Venta: ', p.name)"},
        bitacora("detail"),
        PROCESADA,
    ],
    "void_ticket": [
        *PROLOGO_CAJA,
        ORDERS,
        {
            "op": "definir",
            "nombre": "t",
            "valor": "buscar(estado.tickets, x => x.id == entrada.id)",
        },
        {"op": "exigir", "condicion": "t && !t.void", "precondicion": "ticket_no_disponible"},
        {
            "op": "exigir",
            "condicion": "(entrada.reason == null ? null : recortar(entrada.reason))",
            "precondicion": "indica_el_motivo",
        },
        {"op": "asignar", "destino": "t.void", "valor": "true"},
        {
            "op": "asignar",
            "destino": "t.voidReason",
            "valor": "cortar(texto(entrada.reason), 0, 200)",
        },
        bitacora("'Anulación'"),
        PROCESADA,
    ],
    "rename": [
        *PROLOGO_CAJA,
        ORDERS,
        {
            "op": "exigir",
            "condicion": "recortar(texto(entrada.name || ''))",
            "precondicion": "nombre_obligatorio",
        },
        {
            "op": "asignar",
            "destino": "estado.settings.name",
            "valor": "cortar(texto(entrada.name), 0, 100)",
        },
        bitacora("'Configuración'"),
        PROCESADA,
    ],
}
CAJA_CONSULTAS = {
    "total": [
        {
            "op": "devolver",
            "valor": "sumar(filtrar(estado.tickets, x => x.item == id && !x.void), x => x.amount)",
        }
    ],
    "pendiente": [
        {
            "op": "devolver",
            "valor": "largo(filtrar(estado.orders || [], o => o.item == id && o.status == 'draft'))"
            " > 0",
        }
    ],
}

FIX = [
    {
        "op": "si",
        "condicion": "estado.items == null",
        "entonces": [{"op": "asignar", "destino": "estado.items", "valor": "[]"}],
    },
    {
        "op": "si",
        "condicion": "estado.meta == null",
        "entonces": [{"op": "asignar", "destino": "estado.meta", "valor": "{}"}],
    },
]
FALTA_ID = {"op": "exigir", "condicion": "es_texto(entrada.requestId)", "precondicion": "falta_id"}
NOTA = {"op": "definir", "nombre": "note", "valor": "''"}


def bitacora_reglas(nota: str) -> dict[str, str]:
    return {
        "op": "agregar",
        "destino": "estado.log",
        "valor": f"{{id: nuevo_id(), at: ahora, note: {nota}}}",
    }


REGLAS_PROGRAMAS = {
    "add": [
        *FIX,
        FALTA_ID,
        NOTA,
        {"op": "definir", "nombre": "ids", "valor": "[]"},
        {"op": "definir", "nombre": "rows", "valor": "[]"},
        {
            "op": "para",
            "nombre": "r",
            "de": "entrada.rows",
            "hacer": [
                {"op": "exigir", "condicion": "!incluye(ids, r.id)", "precondicion": "repetida"},
                {"op": "agregar", "destino": "ids", "valor": "r.id"},
                {"op": "definir", "nombre": "id", "valor": "nuevo_id()"},
                {"op": "definir", "nombre": "n", "valor": "numero(r.qty)"},
                {
                    "op": "exigir",
                    "condicion": "es_entero_seguro(n) && n > 0",
                    "precondicion": "importe",
                },
                {"op": "agregar", "destino": "rows", "valor": "{id: id, qty: n}"},
            ],
        },
        {"op": "definir", "nombre": "id", "valor": "nuevo_id()"},
        {"op": "definir", "nombre": "n", "valor": "numero(entrada.price)"},
        {"op": "exigir", "condicion": "es_entero_seguro(n) && n > 0", "precondicion": "importe_2"},
        {"op": "definir", "nombre": "n_2", "valor": "numero(entrada.cost)"},
        {
            "op": "exigir",
            "condicion": "es_entero_seguro(n_2) && n_2 >= 0",
            "precondicion": "importe_3",
        },
        {
            "op": "agregar",
            "destino": "estado.items",
            "valor": "{id: id, rows: rows, price: n, cost: n_2}",
        },
        {"op": "asignar", "destino": "note", "valor": "concatenar('Alta: ', entrada.id)"},
        bitacora_reglas("note"),
    ],
    "pay": [
        *FIX,
        FALTA_ID,
        {"op": "definir", "nombre": "got", "valor": "null"},
        {
            "op": "si",
            "condicion": "entrada.method == 'cash'",
            "entonces": [
                {"op": "definir", "nombre": "n", "valor": "numero(entrada.cash)"},
                {
                    "op": "exigir",
                    "condicion": "es_entero_seguro(n) && n >= 0",
                    "precondicion": "importe",
                },
                {"op": "asignar", "destino": "got", "valor": "n"},
            ],
            "sino": [{"op": "asignar", "destino": "got", "valor": "0"}],
        },
        {"op": "definir", "nombre": "tags", "valor": "null"},
        {
            "op": "si",
            "condicion": "entrada.mixed",
            "entonces": [
                {"op": "asignar", "destino": "tags", "valor": "[]"},
                {
                    "op": "para",
                    "nombre": "t",
                    "de": "entrada.tags",
                    "hacer": [
                        {"op": "exigir", "condicion": "t.ok", "precondicion": "etiqueta"},
                        {"op": "agregar", "destino": "tags", "valor": "t.name"},
                    ],
                },
            ],
            "sino": [{"op": "asignar", "destino": "tags", "valor": "[]"}],
        },
        {"op": "asignar", "destino": "estado.meta.paid", "valor": "got"},
        {"op": "asignar", "destino": "estado.meta.tags", "valor": "tags"},
        {"op": "asignar", "destino": "estado.items", "valor": "[]"},
        *FIX,
        bitacora_reglas("'Pago'"),
    ],
    "walk": [
        *FIX,
        FALTA_ID,
        {
            "op": "para",
            "nombre": "x",
            "de": "estado.items",
            "hacer": [{"op": "asignar", "destino": "x.seen", "valor": "true"}],
        },
        {
            "op": "para",
            "nombre": "r",
            "de": "entrada.rows",
            "hacer": [
                {
                    "op": "exigir",
                    "condicion": "consulta.count(r.id) < 9",
                    "precondicion": "tope",
                    "mensaje": "concatenar('Tope ', r.id)",
                },
                {"op": "agregar", "destino": "estado.items", "valor": "{id: r.id}"},
            ],
        },
        bitacora_reglas("'Recorrido'"),
    ],
    "gone": [
        *FIX,
        FALTA_ID,
        NOTA,
        {
            "op": "exigir",
            "condicion": "!algun(estado.items, x => x.id == entrada.id)",
            "precondicion": "existe",
        },
        {
            "op": "si",
            "condicion": "entrada.skip",
            "entonces": [{"op": "asignar", "destino": "note", "valor": "'Nada'"}],
        },
        {"op": "asignar", "destino": "note", "valor": "'Hecho'"},
        bitacora_reglas("note"),
    ],
}
REGLAS_CONSULTAS = {
    "count": [
        {"op": "definir", "nombre": "k", "valor": "0"},
        {
            "op": "para",
            "nombre": "x",
            "de": "estado.items",
            "hacer": [
                {
                    "op": "si",
                    "condicion": "x.id == id",
                    "entonces": [{"op": "asignar", "destino": "k", "valor": "k + 1"}],
                }
            ],
        },
        {"op": "devolver", "valor": "k"},
    ]
}
EXTRA = {
    "op": "si",
    "condicion": "estado.extra == null",
    "entonces": [{"op": "asignar", "destino": "estado.extra", "valor": "[]"}],
}


def bitacora_delegado(detalle: str) -> dict[str, str]:
    return {"op": "agregar", "destino": "estado.log", "valor": f"{{at: ahora, detail: {detalle}}}"}


DELEGADO_PROGRAMAS = {
    "tpl": [
        EXTRA,
        {"op": "definir", "nombre": "detail", "valor": "''"},
        {"op": "agregar", "destino": "estado.extra", "valor": "{at: ahora}"},
        {"op": "definir", "nombre": "r", "valor": "concatenar('Hecho ', entrada.id)"},
        {"op": "asignar", "destino": "detail", "valor": "r"},
        bitacora_delegado("detail"),
    ],
    "lit": [EXTRA, bitacora_delegado("'Literal'")],
    "own": [EXTRA, bitacora_delegado("'Propia'")],
    "other": [EXTRA, bitacora_delegado("'Otra'")],
}


CAJA_PRECONDICIONES = {
    "sell/importe_invalido": "es_entero_seguro(numero(entrada.paid)) && "
    "(true ? numero(entrada.paid) >= 0 : numero(entrada.paid) > 0)",
    "sell/stock_insuficiente": "buscar(estado.items, x => x.id == entrada.id && x.active).stock"
    " >= numero(entrada.qty)",
    "receive_order/el_pedido_ya_fue_procesado": "buscar((estado.orders ?? []), x => x.id == "
    "entrada.id) && buscar((estado.orders ?? []), x => x.id == entrada.id).status == 'draft'",
}


def _leer(texto: str) -> Lectura:
    origen = Path(tempfile.mkdtemp()) / "origen"
    origen.mkdir()
    (origen / "m.ts").write_text(texto, encoding="utf-8")
    return leer(origen, ["m.ts"], "prueba")


def _caja() -> Lectura:
    return leer(CAJA, ["lib/caja.ts"], "caja")


def _operaciones(lectura: Lectura) -> dict[str, dict[str, Any]]:
    return {o["id"]: o for o in lectura.sistema["operaciones"]}


def _consultas(lectura: Lectura) -> dict[str, dict[str, Any]]:
    return {c["id"]: c for c in lectura.sistema["consultas"]}


def _huecos_de_programa(lectura: Lectura) -> set[tuple[str, str, str, str, int]]:
    return {
        (h["nodo"], h["motivo"], h["destino"], h["tipo_de_nodo"], h["linea"])
        for h in lectura.informe["huecos"]
        if h["nodo"].endswith("/programa")
    }


def _s8(lectura: Lectura) -> list[dict[str, str]]:
    errores: list[dict[str, str]] = []
    for operacion in lectura.sistema["operaciones"]:
        if "programa" in operacion:
            propias = [p["id"] for p in operacion["precondiciones"]]
            errores += errores_de_programa(operacion["programa"], propias, [], operacion["id"])
    for consulta in lectura.sistema["consultas"]:
        if "programa" in consulta:
            nombres = [e.get("nombre_original", e["campo"]) for e in consulta["entrada"]]
            errores += errores_de_programa(consulta["programa"], None, nombres, consulta["id"])
    return errores


@pytest.mark.parametrize("ident", sorted(CAJA_PROGRAMAS))
def test_caja_emite_el_programa_de_cada_operacion(ident: str) -> None:
    assert _operaciones(_caja())[ident].get("programa") == CAJA_PROGRAMAS[ident]


def test_caja_emite_el_programa_de_sus_consultas() -> None:
    consultas = _consultas(_caja())
    assert {c: consultas[c].get("programa") for c in consultas} == CAJA_CONSULTAS


def test_caja_el_programa_va_al_final_de_cada_operacion_y_consulta() -> None:
    lectura = _caja()
    for nodo in [*lectura.sistema["operaciones"], *lectura.sistema["consultas"]]:
        assert list(nodo)[-1] == "programa"


def test_caja_no_cambia_ninguna_precondicion() -> None:
    operaciones = _operaciones(_caja())
    for clave, expresion in CAJA_PRECONDICIONES.items():
        ident, precondicion = clave.split("/")
        propias = {p["id"]: p.get("expresion") for p in operaciones[ident]["precondiciones"]}
        assert propias[precondicion] == expresion


def test_caja_cumple_el_contrato_y_s8(tmp_path: Path) -> None:
    lectura = _caja()
    escribir(lectura, tmp_path)
    assert contract_errors("sistema-ir-v1", lectura.sistema, tmp_path) == []
    assert _s8(lectura) == []
    assert _huecos_de_programa(lectura) == set()


@pytest.mark.parametrize("ident", sorted(REGLAS_PROGRAMAS))
def test_reglas_de_sentencias(ident: str) -> None:
    assert _operaciones(_leer(REGLAS))[ident].get("programa") == REGLAS_PROGRAMAS[ident]


def test_reglas_consulta_con_bucle_y_let() -> None:
    assert _consultas(_leer(REGLAS))["count"].get("programa") == REGLAS_CONSULTAS["count"]


def test_reglas_cumplen_el_contrato_y_s8(tmp_path: Path) -> None:
    lectura = _leer(REGLAS)
    escribir(lectura, tmp_path)
    assert contract_errors("sistema-ir-v1", lectura.sistema, tmp_path) == []
    assert _s8(lectura) == []


def test_lo_no_representable_deja_la_operacion_sin_programa_y_un_hueco() -> None:
    lectura = _leer(FALLOS)
    assert [o for o in lectura.sistema["operaciones"] if "programa" in o] == []
    assert _huecos_de_programa(lectura) == {
        ("operaciones/front/programa", "programa_sentencia", "ia", "call_expression", 4),
        ("operaciones/lazy/programa", "programa_orden", "ia", "call_expression", 5),
        ("operaciones/size/programa", "programa_no_traducible", "ia", "member_expression", 6),
        ("operaciones/early/programa", "programa_sin_precondicion", "ia", "call_expression", 11),
        ("operaciones/nul/programa", "programa_retorno", "ia", "return_statement", 8),
        ("operaciones/named/programa", "programa_nombre", "ia", "identifier", 9),
        ("operaciones/copy/programa", "programa_alias", "ia", "call_expression", 10),
    }
    assert {h["archivo"] for h in lectura.informe["huecos"] if h["nodo"].endswith("/programa")} == {
        "m.ts"
    }


def test_delegado_con_valor_literal_plantilla_o_nulo() -> None:
    lectura = _leer(DELEGADO)
    operaciones = _operaciones(lectura)
    assert {
        i: o.get("programa") for i, o in operaciones.items() if i != "dyn"
    } == DELEGADO_PROGRAMAS
    assert "programa" not in operaciones["dyn"]
    assert _huecos_de_programa(lectura) == {
        ("operaciones/dyn/programa", "programa_despacho", "ia", "return_statement", 5)
    }


def test_turnos_unshift_no_es_representable_y_su_consulta_si() -> None:
    lectura = leer(TURNOS, ["lib/domain.ts"], "turnos")
    assert [o["id"] for o in lectura.sistema["operaciones"] if "programa" in o] == []
    assert _huecos_de_programa(lectura) == {
        (f"operaciones/{i}/programa", "programa_sentencia", "ia", "call_expression", 10)
        for i in ("customer", "status", "payment")
    }
    assert _consultas(lectura)["paid"]["programa"] == [
        {"op": "devolver", "valor": "sumar(b.payments, p => p.amount)"}
    ]


def test_dos_lecturas_dan_los_mismos_programas() -> None:
    assert _caja().sistema == _caja().sistema
    assert _leer(REGLAS).sistema == _leer(REGLAS).sistema
```

```
bash $S/verificar.sh traductor-lector-programa-r2 2 --rojo '~/bin/carga-segura tr-lp-2 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_programas.py'
bash $S/verificar.sh traductor-lector-programa-r2 2 '~/bin/carga-segura tr-lp-2 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_programas.py'
bash $S/verificar.sh traductor-lector-programa-r2 2 '~/bin/carga-segura tr-lp-2 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
bash $S/verificar.sh traductor-lector-programa-r2 2 '~/bin/carga-segura tr-lp-2 -- env -C data-py uv run --locked --all-extras mypy'
```

Commit: `feat(traductor): el lector emite el programa de cada operación y consulta representable`.

## Tarea 3 — Informe, unidades y observar

Código: `ensamblar.py` (`informe["programas"]` tras `unidades`; clase `programas` en `_unidades`, decisión 10) y
`observar/nucleo.py` (`_COPIADAS` gana `"programas"`, al final).

Al final de `data-py/tests/traductor/test_lector_programas.py` se añaden, tal cual (usan las fuentes y ayudas de la
Tarea 2; no hace falta ninguna importación nueva):

```python
def test_informe_de_programas_en_caja() -> None:
    informe = _caja().informe
    assert informe["programas"] == {
        "operaciones": {"total": 7, "con_programa": 7},
        "consultas": {"total": 2, "con_programa": 2},
        "motivos": {},
    }
    claves = list(informe)
    assert claves[claves.index("unidades") + 1] == "programas"
    assert informe["unidades"]["por_clase"]["programas"] == {"total": 9, "para_ia": 0}
    assert list(informe["unidades"]["por_clase"])[-1] == "programas"


def test_informe_de_programas_con_fallos() -> None:
    informe = _leer(FALLOS).informe
    assert informe["programas"] == {
        "operaciones": {"total": 7, "con_programa": 0},
        "consultas": {"total": 0, "con_programa": 0},
        "motivos": {
            "programa_alias": 1,
            "programa_no_traducible": 1,
            "programa_nombre": 1,
            "programa_orden": 1,
            "programa_retorno": 1,
            "programa_sentencia": 1,
            "programa_sin_precondicion": 1,
        },
    }
    unidades = informe["unidades"]
    assert unidades["por_clase"]["programas"] == {"total": 7, "para_ia": 7}
    partes = unidades["por_regla"] + unidades["para_oraculo"] + unidades["para_ia"]
    assert unidades["total"] == partes


def test_informe_de_programas_con_delegado_y_turnos() -> None:
    delegado = _leer(DELEGADO).informe["programas"]
    assert delegado == {
        "operaciones": {"total": 5, "con_programa": 4},
        "consultas": {"total": 0, "con_programa": 0},
        "motivos": {"programa_despacho": 1},
    }
    turnos = leer(TURNOS, ["lib/domain.ts"], "turnos").informe["programas"]
    assert turnos == {
        "operaciones": {"total": 3, "con_programa": 0},
        "consultas": {"total": 1, "con_programa": 1},
        "motivos": {"programa_sentencia": 3},
    }


def test_el_informe_de_programas_no_copia_codigo_del_origen() -> None:
    for lectura in (_caja(), _leer(FALLOS), _leer(DELEGADO), _leer(REGLAS)):
        texto = repr(lectura.informe)
        for marca in ("=>", "nuevo_id", "unshift", "${", "randomUUID", "Hecho"):
            assert marca not in texto
```

Test nuevo `data-py/tests/traductor/test_observar_programas.py` (completo):

```python
"""Observar conserva los programas del lector y copia su sección del informe (carril 3c-2)."""

from __future__ import annotations

import copy
from typing import Any

from apoyo_observar import dorados, lectura

from hefesto_data.traductor.observar import observar

PROGRAMA_PAY = [
    {"op": "exigir", "condicion": "entrada.id", "precondicion": "pedido_inexistente"},
    {"op": "asignar", "destino": "estado.ultimo", "valor": "entrada.amount"},
]
PROGRAMA_RATIO = [{"op": "devolver", "valor": "a + b"}]
SECCION = {
    "operaciones": {"total": 4, "con_programa": 1},
    "consultas": {"total": 4, "con_programa": 1},
    "motivos": {"programa_sentencia": 3},
}


def _con_programas() -> tuple[dict[str, Any], dict[str, Any], dict[str, Any]]:
    sistema, modulo, informe = lectura()
    pay = next(o for o in sistema["operaciones"] if o["id"] == "pay")
    pay["programa"] = copy.deepcopy(PROGRAMA_PAY)
    ratio = next(c for c in sistema["consultas"] if c["id"] == "ratio")
    ratio["programa"] = copy.deepcopy(PROGRAMA_RATIO)
    informe["programas"] = copy.deepcopy(SECCION)
    return sistema, modulo, informe


def test_observar_conserva_el_programa_de_operaciones_y_consultas() -> None:
    sistema, modulo, informe = _con_programas()
    salida = observar(sistema, modulo, informe, dorados())
    pay = next(o for o in salida.sistema["operaciones"] if o["id"] == "pay")
    ratio = next(c for c in salida.sistema["consultas"] if c["id"] == "ratio")
    assert pay["programa"] == PROGRAMA_PAY
    assert ratio["programa"] == PROGRAMA_RATIO
    assert salida.informe["programas"] == SECCION


def test_observar_sin_programas_no_inventa_nada() -> None:
    sistema, modulo, informe = lectura()
    salida = observar(sistema, modulo, informe, dorados())
    assert "programas" not in salida.informe
    assert all("programa" not in o for o in salida.sistema["operaciones"])
    assert all("programa" not in c for c in salida.sistema["consultas"])
```

**Cambios autorizados en tests existentes, y solo estos:**

- `data-py/tests/traductor/test_lector_ensamblado.py`, en `test_metrica_del_principio_rector`: el diccionario de caja
  pasa a `"total": 48, "por_regla": 45, "para_oraculo": 2, "para_ia": 1, "porcentaje_por_regla": 93.8,
  "porcentaje_sin_ia": 97.9`, y `por_clase` gana al final `"programas": {"total": 9, "para_ia": 0}`; la tupla de
  turnos pasa a `(18, 12, 2, 4)` y sus porcentajes a `(66.7, 77.8)`.
- En el mismo archivo, `test_cli_json`: `== 97.4` pasa a `== 97.9`; y en `test_cli_humano` la cuarta línea esperada
  pasa a `"sin IA: 97.9 % (48 unidades, 1 para IA, 2 para el oráculo)"` (la CLI, `cli.py:492`, no se toca).
- `data-py/tests/traductor/test_lector_reales.py`: `MOTIVOS` gana los nueve motivos de la decisión 9 (se añade una
  línea `"programa_sentencia programa_no_traducible programa_orden programa_sin_precondicion programa_despacho "` y otra
  `"programa_nombre programa_alias programa_retorno programa_excede "` dentro de la concatenación, antes del `.split()`).

```
bash $S/verificar.sh traductor-lector-programa-r2 3 --rojo '~/bin/carga-segura tr-lp-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_programas.py tests/traductor/test_observar_programas.py tests/traductor/test_lector_ensamblado.py'
bash $S/verificar.sh traductor-lector-programa-r2 3 '~/bin/carga-segura tr-lp-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_programas.py tests/traductor/test_observar_programas.py tests/traductor/test_lector_ensamblado.py'
bash $S/verificar.sh traductor-lector-programa-r2 3 '~/bin/carga-segura tr-lp-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
```

Commit: `feat(traductor): el informe del lector cuenta los programas y observar los conserva`.

## Tarea 4 — POS y reservas reales (Python) y salidas regeneradas

Test nuevo `data-py/tests/traductor/test_lector_programas_reales.py` (completo; compara con el fixture versionado de
3c-1, no con una copia):

```python
"""Programas del lector sobre los MVP reales (solo local, por variable de entorno)."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.traductor.contracts import contract_errors
from hefesto_data.traductor.lector.ensamblar import Lectura, escribir, leer
from hefesto_data.traductor.programa import errores_de_programa

RAIZ = Path(__file__).resolve().parents[3]
A_MANO = RAIZ / "tests/Generador/fixtures/traductor/programa/pos/programas.json"
MODULOS_POS = ("lib/pos.ts", "lib/advanced.ts")
# Meta mínima: estas 17 operaciones (las 19 menos `sale` y `return`) y las 7 consultas.
META_OPERACIONES = set(
    "open close cash settings stock void payment customer product stocktake supplier"
    " supplier_payment remove_hold receive_purchase cancel_purchase purchase hold".split()
)
ESPERADAS = META_OPERACIONES | {"sale", "return"}
CONSULTAS = set("balance expected tenders refunded net_sale supplier_balance line_refund".split())
MOTIVOS_DE_PROGRAMA = set(
    "programa_sentencia programa_no_traducible programa_orden programa_sin_precondicion"
    " programa_despacho programa_nombre programa_alias programa_retorno programa_excede".split()
)
SIN_IA_ANTES = 84.6


def _origen(variable: str, exigir: str, modulos: tuple[str, ...]) -> Path:
    ruta = os.environ.get(variable, "")
    origen = Path(ruta)
    if not ruta or not all((origen / m).is_file() for m in modulos):
        if os.environ.get(exigir) == "1":
            pytest.fail(f"{exigir}=1 y {variable} no apunta al origen")
        pytest.skip(f"sin {variable}: la lectura del MVP real es verificación local")
    return origen


def _huella(origen: Path, modulos: tuple[str, ...]) -> str:
    resumen = hashlib.sha256()
    for modulo in modulos:
        resumen.update((origen / modulo).read_bytes())
    return resumen.hexdigest()


@pytest.fixture(scope="module")
def pos() -> Lectura:
    origen = _origen("TRADUCTOR_ORIGEN_POS", "TRADUCTOR_EXIGIR_POS", MODULOS_POS)
    antes = _huella(origen, MODULOS_POS)
    lectura = leer(origen, ["lib/pos.ts"], "pos")
    assert _huella(origen, MODULOS_POS) == antes, "el lector no puede modificar el origen"
    return lectura


@pytest.fixture(scope="module")
def reservas() -> Lectura:
    modulos = ("lib/domain.ts",)
    origen = _origen("TRADUCTOR_ORIGEN_RESERVAS", "TRADUCTOR_EXIGIR_RESERVAS", modulos)
    antes = _huella(origen, modulos)
    lectura = leer(origen, ["lib/domain.ts"], "reservas")
    assert _huella(origen, modulos) == antes, "el lector no puede modificar el origen"
    return lectura


def _operaciones(lectura: Lectura) -> dict[str, dict[str, Any]]:
    return {o["id"]: o for o in lectura.sistema["operaciones"]}


def _consultas(lectura: Lectura) -> dict[str, dict[str, Any]]:
    return {c["id"]: c for c in lectura.sistema["consultas"]}


def test_pos_el_ir_con_programas_cumple_el_contrato(pos: Lectura, tmp_path: Path) -> None:
    escribir(pos, tmp_path)
    assert contract_errors("sistema-ir-v1", pos.sistema, tmp_path) == []
    for operacion in pos.sistema["operaciones"]:
        if "programa" in operacion:
            propias = [p["id"] for p in operacion["precondiciones"]]
            assert errores_de_programa(operacion["programa"], propias, [], "/o") == []
    for consulta in pos.sistema["consultas"]:
        if "programa" in consulta:
            nombres = [e.get("nombre_original", e["campo"]) for e in consulta["entrada"]]
            assert errores_de_programa(consulta["programa"], None, nombres, "/c") == []


def test_pos_los_seis_programas_son_los_escritos_a_mano(pos: Lectura) -> None:
    a_mano = json.loads(A_MANO.read_text(encoding="utf-8"))
    assert sorted(a_mano["operaciones"]) == ["cash", "close", "open", "settings"]
    assert sorted(a_mano["consultas"]) == ["expected", "tenders"]
    operaciones = _operaciones(pos)
    consultas = _consultas(pos)
    for ident, programa in a_mano["operaciones"].items():
        assert operaciones[ident].get("programa") == programa, ident
    for ident, programa in a_mano["consultas"].items():
        assert consultas[ident].get("programa") == programa, ident


def test_pos_meta_minima_de_programas(pos: Lectura) -> None:
    con_programa = {i for i, o in _operaciones(pos).items() if "programa" in o}
    assert META_OPERACIONES <= con_programa <= ESPERADAS
    assert {i for i, c in _consultas(pos).items() if "programa" in c} == CONSULTAS
    seccion = pos.informe["programas"]
    assert seccion["operaciones"] == {"total": 19, "con_programa": len(con_programa)}
    assert seccion["consultas"] == {"total": 7, "con_programa": 7}
    assert set(seccion["motivos"]) <= MOTIVOS_DE_PROGRAMA
    assert sum(seccion["motivos"].values()) == 19 - len(con_programa)


def test_pos_cada_operacion_sin_programa_tiene_su_hueco(pos: Lectura) -> None:
    sin_programa = {i for i, o in _operaciones(pos).items() if "programa" not in o}
    huecos = [h for h in pos.informe["huecos"] if h["nodo"].endswith("/programa")]
    assert {h["nodo"] for h in huecos} == {f"operaciones/{i}/programa" for i in sin_programa}
    for hueco in huecos:
        assert hueco["destino"] == "ia"
        assert hueco["motivo"] in MOTIVOS_DE_PROGRAMA
        assert hueco["archivo"] in MODULOS_POS
        assert hueco["linea"] >= 1


def test_pos_las_unidades_cuentan_los_programas_sin_bajar_la_meta(pos: Lectura) -> None:
    unidades = pos.informe["unidades"]
    con_programa = pos.informe["programas"]["operaciones"]["con_programa"] + 7
    assert unidades["por_clase"]["programas"] == {"total": 26, "para_ia": 26 - con_programa}
    assert unidades["total"] == 149 + 26
    assert unidades["porcentaje_sin_ia"] >= SIN_IA_ANTES, json.dumps(unidades)
    partes = unidades["por_regla"] + unidades["para_oraculo"] + unidades["para_ia"]
    assert unidades["total"] == partes


def test_reservas_se_lee_igual_e_informa_sus_programas(reservas: Lectura, tmp_path: Path) -> None:
    escribir(reservas, tmp_path)
    assert contract_errors("sistema-ir-v1", reservas.sistema, tmp_path) == []
    seccion = reservas.informe["programas"]
    operaciones = reservas.sistema["operaciones"]
    assert seccion["operaciones"] == {
        "total": len(operaciones),
        "con_programa": sum(1 for o in operaciones if "programa" in o),
    }
    assert seccion["consultas"]["total"] == len(reservas.sistema["consultas"])
    assert set(seccion["motivos"]) <= MOTIVOS_DE_PROGRAMA
    assert reservas.informe["unidades"]["porcentaje_sin_ia"] is not None
```

Orden (todo con tarea 4; el rojo es la corrida **antes** de crear el archivo):

```
bash $S/verificar.sh traductor-lector-programa-r2 4 --rojo '~/bin/carga-segura tr-lp-4 -- env -C data-py TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source TRADUCTOR_EXIGIR_RESERVAS=1 TRADUCTOR_ORIGEN_RESERVAS=/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo uv run --locked --all-extras pytest tests/traductor/test_lector_programas_reales.py'
bash $S/verificar.sh traductor-lector-programa-r2 4 '~/bin/carga-segura tr-lp-4 -- env -C data-py TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source TRADUCTOR_EXIGIR_RESERVAS=1 TRADUCTOR_ORIGEN_RESERVAS=/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo uv run --locked --all-extras pytest tests/traductor/test_lector_programas_reales.py'
bash $S/verificar.sh traductor-lector-programa-r2 4 '~/bin/carga-segura tr-lp-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-leer --origen /home/cesar/Dev/personal/mvp/hefesto-pos-source --modulo lib/pos.ts --slug pos --salida ../traducciones/pos/lector/salida'
bash $S/verificar.sh traductor-lector-programa-r2 4 '~/bin/carga-segura tr-lp-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-leer --origen /home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo --modulo lib/domain.ts --slug reservas --salida ../traducciones/reservas/lector/salida'
bash $S/verificar.sh traductor-lector-programa-r2 4 '~/bin/carga-segura tr-lp-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-observar --lectura ../traducciones/pos/lector/salida --dorados ../traducciones/pos/oraculo/salida/dorados.jsonl --salida ../traducciones/pos/observar/salida'
bash $S/verificar.sh traductor-lector-programa-r2 4 '~/bin/carga-segura tr-lp-4 -- env -C data-py TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source TRADUCTOR_EXIGIR_RESERVAS=1 TRADUCTOR_ORIGEN_RESERVAS=/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo uv run --locked --all-extras pytest tests/traductor/test_lector_reales.py tests/traductor/test_observar_reales.py tests/traductor/test_lector_ajustes2_reales.py'
```

Si una aserción del POS falla, primero se mira el origen: si la regla está bien aplicada y el test supone mal, es un
defecto del plan → `bloqueo.md` con lo obtenido. Si falta una operación del piso, `reporte.md` lleva su hueco
(motivo, archivo, línea, tipo) y la causa; si es de la meta, también `bloqueo.md`.

Commit: `test(traductor): los programas del lector sobre el POS y reservas reales`.

## Tarea 5 — Medición PHP de los programas del lector contra los 190 dorados

Test nuevo `tests/Generador/Traductor/Programas/ProgramasLectorPosTest.php` (completo; es compuerta con
`TRADUCTOR_EXIGIR_POS=1`; el primer caso comprueba la semántica del ejecutor de 3c-1 que necesitan `map` y los
conjuntos):

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Contratos\SistemaIr;
use Generador\Traductor\Contratos\ValidadorDeContratos;
use Generador\Traductor\Emisor\ProgramasEmitter;
use Generador\Traductor\Expresiones\Runtime\Js;
use Generador\Traductor\Programas\Runtime\Ejecutor;

/*
 * Compuerta del carril 3c-2: el IR del POS tal como lo emite el lector (con los programas que él mismo escribe)
 * se emite con `ProgramasEmitter` y se mide contra los 190 dorados del oráculo. Ningún programa emitido puede
 * diferir de un dorado; las unidades de la meta mínima deben coincidir enteras. El resultado va a
 * `traducciones/pos/observar/salida/medicion-programas.json` (ignorado por git). Sin la salida del POS en disco se
 * omite, salvo con TRADUCTOR_EXIGIR_POS=1.
 */

const PLP_ARCHIVOS = [
    'lector/salida/sistema.ir.json',
    'lector/salida/modulo.ir.json',
    'lector/salida/informe-lector.json',
    'oraculo/salida/dorados.jsonl',
    'oraculo/salida/observaciones.jsonl',
];

/** Meta mínima: dorados por operación que deben coincidir todos (las 19 menos `sale` y `return`). */
const PLP_META_OPERACIONES = [
    'cancel_purchase' => 2, 'cash' => 6, 'close' => 7, 'customer' => 3, 'hold' => 10, 'open' => 11,
    'payment' => 9, 'product' => 7, 'purchase' => 12, 'receive_purchase' => 6, 'remove_hold' => 2,
    'settings' => 2, 'stock' => 7, 'stocktake' => 6, 'supplier' => 4, 'supplier_payment' => 7, 'void' => 10,
];

/** Esperadas además de la meta: con programa coinciden enteras; si no, quedan `sin_programa`. */
const PLP_ESPERADAS = ['return' => 22, 'sale' => 37];

const PLP_CONSULTAS = [
    'balance' => 3, 'expected' => 9, 'line_refund' => 2, 'net_sale' => 1, 'refunded' => 1,
    'supplier_balance' => 3, 'tenders' => 1,
];

function plpRuta(string $relativa): string
{
    return base_path('traducciones/pos/'.$relativa);
}

/**
 * @return list<stdClass>
 */
function plpLineas(string $relativa): array
{
    $objetos = [];
    foreach (file(plpRuta($relativa), FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) ?: [] as $linea) {
        $objetos[] = json_decode($linea, false, 512, JSON_THROW_ON_ERROR);
    }

    return $objetos;
}

/**
 * id del dorado => `error_nombre`, solo de las observaciones que lo traen.
 *
 * @return array<string, string>
 */
function plpObservaciones(): array
{
    $observaciones = [];
    foreach (plpLineas('oraculo/salida/observaciones.jsonl') as $observacion) {
        if (is_string($observacion->id ?? null) && is_string($observacion->error_nombre ?? null)) {
            $observaciones[$observacion->id] = $observacion->error_nombre;
        }
    }

    return $observaciones;
}

/**
 * Emite el módulo `pos_lector` (nombre propio: `pos` y `pos_programa` los usan otras pruebas) una vez por proceso.
 *
 * @param  list<array<string, mixed>>  $operaciones
 * @param  list<array<string, mixed>>  $consultas
 */
function plpInstalar(array $operaciones, array $consultas): void
{
    if (class_exists('App\\Modulos\\PosLector\\Traduccion\\Programas\\Programas', false)) {
        return;
    }
    $dir = sys_get_temp_dir().'/traductor-programas-lector-pos-'.bin2hex(random_bytes(6));
    foreach ((new ProgramasEmitter)->emitir('pos_lector', $operaciones, $consultas) as $archivo) {
        $ruta = $dir.'/'.$archivo->ruta;
        if (! is_dir(dirname($ruta))) {
            mkdir(dirname($ruta), 0700, true);
        }
        file_put_contents($ruta, $archivo->contenido);
    }
    foreach (['Expresiones', 'Operaciones', 'Programas'] as $carpeta) {
        foreach (glob($dir.'/app/Modulos/PosLector/Traduccion/'.$carpeta.'/*.php') ?: [] as $php) {
            require_once $php;
        }
    }
}

it('el ejecutor agrega en una lista local definida fuera del bucle', function (): void {
    $lista = static fn (mixed $entrada, mixed $estado, mixed $ahora, mixed $actor, callable $consulta, array $locales, callable $nuevoId): mixed => [];
    $de = static fn (mixed $entrada, mixed $estado, mixed $ahora, mixed $actor, callable $consulta, array $locales, callable $nuevoId): mixed => Js::prop($entrada, 'l');
    $elemento = static fn (mixed $entrada, mixed $estado, mixed $ahora, mixed $actor, callable $consulta, array $locales, callable $nuevoId): mixed => $locales['v'];
    $cuenta = static fn (mixed $entrada, mixed $estado, mixed $ahora, mixed $actor, callable $consulta, array $locales, callable $nuevoId): mixed => Js::largo($locales['xs']);
    $programa = [
        ['op' => 'definir', 'nombre' => 'xs', 'valor' => $lista],
        ['op' => 'para', 'nombre' => 'v', 'de' => $de, 'hacer' => [
            ['op' => 'agregar', 'destino' => ['xs'], 'valor' => $elemento],
        ]],
        ['op' => 'asignar', 'destino' => ['estado', 'n'], 'valor' => $cuenta],
    ];
    $entrada = json_decode('{"l":[1,2,3]}', false, 512, JSON_THROW_ON_ERROR);

    $resultado = (new Ejecutor(static fn (string $id): ?array => null))
        ->operacion($programa, new stdClass, $entrada, '2026-01-01T00:00:00.000Z', null, []);

    expect($resultado['aceptada'])->toBeTrue()
        ->and(json_encode($resultado['estado'], JSON_THROW_ON_ERROR))->toBe('{"n":3}');
});

it('los programas que emite el lector reproducen los dorados del POS sin ninguna diferencia', function (): void {
    foreach (PLP_ARCHIVOS as $relativa) {
        if (! is_file(plpRuta($relativa))) {
            if (getenv('TRADUCTOR_EXIGIR_POS') === '1') {
                $this->fail("TRADUCTOR_EXIGIR_POS=1 y falta traducciones/pos/{$relativa}");
            }
            $this->markTestSkipped('sin la salida del POS en disco: es verificación local');
        }
    }

    $sistema = SistemaIr::desdeArchivo(plpRuta('lector/salida/sistema.ir.json'), ValidadorDeContratos::delScaffold(base_path()));
    $analisis = ProgramasEmitter::analizar($sistema->operaciones(), $sistema->consultas());
    plpInstalar($sistema->operaciones(), $sistema->consultas());
    $lector = json_decode((string) file_get_contents(plpRuta('lector/salida/informe-lector.json')), true, 512, JSON_THROW_ON_ERROR);
    $programas = 'App\\Modulos\\PosLector\\Traduccion\\Programas\\Programas';
    $medidor = 'App\\Modulos\\PosLector\\Traduccion\\Programas\\Medidor';

    $medicion = $medidor::medir(
        static fn (string $id): ?array => $programas::operacion($id),
        static fn (string $id): ?array => $programas::consulta($id),
        plpLineas('oraculo/salida/dorados.jsonl'),
        plpObservaciones(),
        ['despacho' => $lector['errores_de_despacho']],
    );

    file_put_contents(
        plpRuta('observar/salida/medicion-programas.json'),
        json_encode(
            ['medicion' => $medicion, 'analisis' => $analisis],
            JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR,
        )."\n",
    );

    $clases = array_values(array_unique(array_column($medicion['casos'], 'clase')));
    sort($clases);
    $compilados = array_keys(array_filter($analisis, static fn (string $r): bool => $r === 'compilado'));

    expect(array_values(array_diff(array_values($analisis), ['compilado', 'sin_programa'])))->toBe([])
        ->and(count($compilados))->toBeGreaterThanOrEqual(24)
        ->and($medicion['operaciones']['total'])->toBe(170)
        ->and($medicion['consultas']['total'])->toBe(20)
        ->and(array_diff($clases, ['coincide', 'sin_programa']))->toBe([])
        ->and($medicion['consultas']['por_consulta'])->toBe(array_map(static fn (int $n): array => ['coincide' => $n], PLP_CONSULTAS));
    foreach (PLP_META_OPERACIONES as $operacion => $dorados) {
        expect($medicion['operaciones']['por_operacion'][$operacion] ?? null)->toBe(['coincide' => $dorados], $operacion);
    }
    foreach (PLP_ESPERADAS as $operacion => $dorados) {
        $obtenido = $medicion['operaciones']['por_operacion'][$operacion] ?? null;
        expect(in_array($obtenido, [['coincide' => $dorados], ['sin_programa' => $dorados]], true))->toBeTrue($operacion);
    }
});
```

```
bash $S/verificar.sh traductor-lector-programa-r2 5 --rojo '~/bin/carga-segura tr-lp-5 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Programas/ProgramasLectorPosTest.php'
bash $S/verificar.sh traductor-lector-programa-r2 5 '~/bin/carga-segura tr-lp-5 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Programas/ProgramasLectorPosTest.php'
bash $S/verificar.sh traductor-lector-programa-r2 5 '~/bin/carga-segura tr-lp-5 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Operaciones/PrecondicionesPosTest.php tests/Generador/Traductor/Estado/EstadoPosTest.php tests/Generador/Traductor/Programas/ProgramaPosTest.php'
```

(El rojo es la corrida antes de crear el archivo.) La última línea comprueba que el IR de observar con programas
sigue pasando el contrato PHP (S8 compila cada expresión) y que la medición de precondiciones, la de estado y la
prueba de 3c-1 siguen en verde. Si aparece un `difiere` o un error de tipo, `reporte.md` lleva el `casos` de ese
dorado, el programa emitido y la regla que lo produjo; se corrige la regla (Tarea 2, mismo número de tarea al repetir
sus comandos) o se deja de emitir ese programa con su hueco. Nunca se toca un dorado.

Commit: `test(traductor): los programas del lector reproducen los dorados del POS`.

## Tarea 6 — Documentación y reporte

- `docs/traductor/programa.md`: sección nueva al final, «Traducción desde TypeScript», con: la tabla de sentencias
  (decisión 4), la tabla de expresiones en modo programa (decisión 2), locales y constantes (3), linealización con el
  ejemplo de `open` (5), despacho y delegados con el ejemplo del POS (`if(extra)`, segundo `upgrade`) (6), consultas
  (7), ids de precondición (8), la lista de lo **no representable** (todo lo que da un motivo de la decisión 9, con un
  ejemplo por motivo, entre ellos `unshift` de turnos y reservas) y las **pérdidas conocidas** nuevas (`para` recorre
  una copia, por eso la guarda de alias; un `Set` solo con `has`/`add`; `undefined` se lee como `null`, heredado de
  `expr-ir-v1`). En la lista de pérdidas que escribió 3c-1, la frase «el lector del carril 3c-2 los emitirá» pasa a
  «el lector los emite (carril 3c-2)».
- `docs/traductor/medicion-pos.md`: sección «Programas del lector (carril 3c-2)» con la tabla por operación (19 filas:
  dorados, clase) y por consulta (7 filas), la tabla por clase, `porcentaje_sin_ia` antes y después y los motivos de
  las unidades sin programa (POS y reservas), todo sacado de `traducciones/pos/observar/salida/medicion-programas.json`
  y de los informes regenerados.
- `$D/reporte.md`: qué quedó, commits, el piso y lo esperado frente a lo obtenido (unidades con programa, dorados por
  clase), salida resumida de cada comando, reservas (programas emitidos y motivos), desviaciones y límites. Al final,
  la misma tabla de medición que `medicion-pos.md`.

```
bash $S/verificar.sh traductor-lector-programa-r2 6 'grep -c "Traducción desde TypeScript" docs/traductor/programa.md'
bash $S/verificar.sh traductor-lector-programa-r2 6 'grep -c "Programas del lector (carril 3c-2)" docs/traductor/medicion-pos.md'
```

Commit: `docs(traductor): traducción desde TypeScript y medición de los programas del lector`.

## Tarea 7 — Cierre

Con tarea 7, uno a la vez:

```
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7py -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7py -- env -C data-py uv run --locked --all-extras ruff check .'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7py -- env -C data-py uv run --locked --all-extras ruff format --check .'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7py -- env -C data-py uv run --locked --all-extras mypy'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7py -- env -C data-py uv run --locked --all-extras bandit -q -r src'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7 -- ./vendor/bin/pint --test generador/Traductor tests/Generador/Traductor'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7 -- red-team-fuzzer .'
bash $S/verificar.sh traductor-lector-programa-r2 7 '~/bin/carga-segura tr-lp-7 -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh traductor-lector-programa-r2 7 '! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-lector-programa-r2/verificacion.txt'
bash $S/verificar.sh traductor-lector-programa-r2 7 'git log --format=%B "$(cat .superpowers/minimax/traductor-lector-programa-r2/base-carril.txt)"..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'
bash $S/verificar.sh traductor-lector-programa-r2 7 'git diff --name-only "$(cat .superpowers/minimax/traductor-lector-programa-r2/base-carril.txt)"..HEAD | grep -vE "^(data-py/src/hefesto_data/traductor/lector/|data-py/src/hefesto_data/traductor/observar/nucleo\.py$|data-py/tests/traductor/|tests/Generador/Traductor/Programas/ProgramasLectorPosTest\.php$|docs/traductor/(programa|medicion-pos)\.md$|\.superpowers/)" | grep -c . | grep -qx 0 && echo dentro-del-alcance'
bash $S/verificar.sh traductor-lector-programa-r2 7 'git -C /home/cesar/Dev/personal/mvp/hefesto-pos-source status --porcelain; git -C /home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo status --porcelain'
bash $S/verificar.sh traductor-lector-programa-r2 7 'git status --porcelain -- data-py docs generador tests schemas traducciones'
```

El último debe salir sin salida. El penúltimo debe mostrar lo mismo que antes del carril (los orígenes no se tocan;
el de reservas puede traer cambios ajenos sin commitear). Un hallazgo ALTO de los escáneres se corrige; si es un falso
positivo se explica en `$D/reporte.md` y se deja `$D/bloqueo.md`.


**Evidencia pesada en el CI del PR #182 (regla del 2-dic-2026: nada de carga en el Xeon).** La suite `Generador` completa y PHPStan completo los corre el CI de GitHub. El ARQUITECTO empuja la rama; el constructor nunca hace push y no espera el CI: termina con la Tarea 7 local. El arquitecto registra después, con checks ya terminados:

```
bash $S/verificar.sh traductor-lector-programa-r2 final 'gh pr checks 182 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 182 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 182 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

`base-carril.txt` se escribe una sola vez (la orden de la Tarea 1 no lo sobrescribe si ya existe). Corre cada `verificar.sh` en primer plano, uno a la vez, nunca en segundo plano.

## Fuera de alcance

- Cambiar el contrato, el validador S8, el ejecutor, el emisor o el medidor de 3c-1, o su `programas.json`.
- Cambiar las precondiciones del IR (también las que la reasociación de `!x!` o el plegado de ternarios podrían
  completar): es otro carril; aquí todo vive detrás de `Contexto.programa`.
- Sentencias nuevas en el contrato (`unshift`, `+=`, `delete`, `splice`, `sort`): turnos y reservas quedan sin
  programas en sus operaciones.
- `Set` con otros usos que `has`/`add`, `Map`, `for…in`, `while`, `switch`, `try`, destructuración.
- Ejecutar programas sobre tablas, integrar `ProgramasEmitter` en el manifiesto o en `module verify`.
- Tocar `docs/traductor/README.md`, el oráculo, los orígenes o la skill. Push, PR y merge.

PLAN_LISTO
