# Plan `i141-fix-medios`: tres hallazgos medios de la revisión de Codex sobre el PR #141 (scaffold import)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2` (PR #141), base del sellado `884a65ec` (develop mergeado en la rama; no tocó ninguna ruta de este plan,
comprobado con `git diff --name-only 1a691c2c 884a65ec`).
Fuera de zona sensible (validación del IR, parser SQL y guardia del emisor; no toca auth, datos personales ni CSP).
Constructor: Codex en opción B (solo edita las rutas permitidas de cada tarea; un script determinista corre los
`verificar.sh` literales en el orden del plan y commitea). Revisa otra casa. Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos corren desde la raíz del worktree.

Informes de origen: `~/Dev/reports/personal/hefesto-141-revision-otra-casa/import-semantica-py.md` (ítem 1),
`import-parsers-py.md` (ítem 1) e `import-emisores-datos.md` (ítem 3).

## Secuencia y dependencias (arquitecto, 4-dic)

Este plan va SEGUNDO en la cadena: `i141-fix-arcop` → **`i141-fix-medios`** → `i141-fix-credenciales` →
`i141-fix-emisores-datos` → `i141-fix-stepup-mfa` → `i141-fix-llm-privacidad`. Se ejecuta con los commits de
`i141-fix-arcop` ya puestos debajo.
- `i141-fix-credenciales` va DESPUÉS y también toca `generador/Importador/Ir/ValidadorIr.php` y
  `tests/Generador/fixtures/ir/esperados.json`. Este plan las toca primero (Tarea 1). Quien lleve el plan de
  credenciales debe re-leer esos archivos tal como quedan aquí; este plan no puede preverlo.
- `i141-fix-emisores-datos` (edita `ModeloEloquentEmitter.php` y `MigracionPortableEmitter.php`) todavía no existe en
  `.superpowers/minimax/`; va después y no se cruza con las rutas de este plan.
- Si un bloque «antes» de este plan no aparece literal en el archivo (porque otro plan ya lo cambió), escribe
  `bloqueo.md` con el archivo y el bloque, y PARA.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en
`critica-codex.txt` (veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:
- T2: el plan recuperaba DDL tras una comilla sin cerrar y solo cortaba sentencias por línea. Ahora no se recupera
  nada después de un literal de datos sin cerrar (no se fabrican tablas desde datos), y un recorrido que sigue comillas
  (simples, dobles, backticks, `$tag$`, escapes) a través de líneas decide dónde termina cada sentencia; tests de
  `;` dentro de un literal, INSERT multilínea y comilla sin cerrar seguida de `CREATE TABLE x`.
- T1: la medida era incorrecta (`-(` × 249 = 754 > `maxLength` 500). Corregida; el tope se prueba con entradas que
  caben (`-(` × 17, × 164 = 499) por la función directa y a través de un IR válido, en Python y en PHP.
- T3: el test de Python usa el intérprete del proyecto (`uv run --project data-py --locked`, Python 3.12), no el
  `python3` del sistema.
- Secuencia: declarada la dependencia con `i141-fix-credenciales` (mismos `ValidadorIr.php` y `esperados.json`) y que
  `i141-fix-emisores-datos` aún no existe.
- Verificación final: ahora comprueba exactamente tres commits, sus asuntos y la unión exacta de sus rutas.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

Todo lo que sigue lo reproduje el 4-dic sobre `1a691c2c` (la base `884a65ec` no cambió esas rutas), sin tocar el repo (prototipos en el scratchpad, con el venv de
`hefesto-traductor-e1`, sqlglot 30.36.0 como el `uv.lock`, y el PHP 8.4 local).

**T1, fórmulas del IR.**
- `data-py/src/hefesto_data/importer/ir_validation.py:142-171` (`expression_problem`) y su gemelo PHP
  `generador/Importador/Ir/ValidadorIr.php:662-704` (`problemaDeExpresion`) solo tokenizan, revisan cada identificador
  y balancean paréntesis. Ambos aceptan `peso_kg +`, `+ peso_kg`, `round(peso_kg, 1, 2)`, `min(peso_kg)`, `()`,
  `peso_kg dosis` y `"   "`. `data-py/src/hefesto_data/importer/overlay.py:230-239` descarta una regla del LLM solo si
  `expression_problem` devuelve algo, así que hereda el mismo agujero (no hay que tocarlo: se arregla solo).
- El que de verdad decide es `generador/Importador/Emisor/Datos/CompiladorDeRegla.php`, que se llama al emitir
  (`ModeloEloquentEmitter.php:189`). Hace descenso recursivo con esta gramática exacta (`CompiladorDeRegla.php:12-13`,
  `:71-148`):
  - `expr := term (('+'|'-') term)*`
  - `term := factor (('*'|'/') factor)*`
  - `factor := '-' factor | num | id | func '(' expr (',' expr)* ')' | '(' expr ')'`
  - No hay `+` unario. `func` es `round|min|max|abs` y va antes que `inputs` (un input llamado `round` es la función).
  - Aridad (`:19`): `round` 1–2, `abs` 1, `min` y `max` 2 o más.
  - Sin tokens: «vacía»; tokens después de la `expr`: «tokens sobrantes».
  - Tokeniza con `Esquema::TOKEN` (`Esquema.php:29`), que no lleva el `(?!\d)` del `TOKEN` del validador; la
    diferencia no cambia qué se acepta (`010` falla en los dos, por carácter o por token sobrante).
- Fuzz diferencial (80 000 expresiones al azar con tokens válidos e inválidos, NUL, `;`, `é`, tabs): con la gramática
  del plan, el prototipo Python y el prototipo PHP dan el MISMO mensaje en todos los casos, y todo lo que aceptan lo
  compila `CompiladorDeRegla` (0 diferencias). La única divergencia buscada: el validador corta en 32 niveles de
  anidamiento (`-`, paréntesis o función; el nivel 33 falla) y el compilador no. El validador queda más estricto que
  el compilador, nunca más laxo. Medida corregida (crítica de Codex, 4-dic): el esquema limita la fórmula a
  `maxLength` 500 (`schemas/ir/modulo-ir-v1.schema.json:232`), y `-(` × 249 mide 754 caracteres: NO cabe en un IR
  válido. Lo máximo que cabe es `-(` × 164 + `peso_kg` + `)` × 164 = 499 caracteres, que sin tope llega a 660 marcos de
  recursión en Python (medido; no tumba el límite de 1000). El tope de 32 no es entonces una necesidad por el esquema
  sino una defensa: acota la recursión para quien llame a `expression_problem` sin pasar antes por el esquema y deja
  margen si el llamador ya está profundo. Los tests prueban el tope por la función directa y a través de un IR válido
  (`-(` × 17 y × 164, y el límite exacto: `-(` × 16 = 32 niveles se acepta).
- El corpus compartido de paridad (`tests/Generador/fixtures/ir/invalidos/*.json` + `esperados.json`) lo leen
  `tests/Generador/Importador/ValidadorIrTest.php:21-33` y `data-py/tests/importer/test_importer_ir_validation.py:44-56`;
  los mensajes exactos se fijan en `ValidadorIrTest.php:91-101` y `test_importer_ir_validation.py:203-216`. Los casos
  nuevos entran ahí: así la paridad Python↔PHP queda probada en las dos suites. El job «Paridad Rust/Wasm, Python y
  PHP» (`motor-declarativo.yml:90`) es del motor declarativo y no lee este corpus.

**T2, `.sql` con un dato malformado.**
- `data-py/src/hefesto_data/importer/parsers/sql_ddl.py:324-328` tokeniza el archivo entero con sqlglot y recién
  después (`:344-348`) descarta INSERT/COPY/UPDATE/DELETE/MERGE. Si sqlglot no entiende un literal de una sentencia de
  datos, lanza `TokenError` y el parser lanza `ParseFailure`: el DDL válido del mismo archivo se pierde. Caso
  reproducido el 4-dic (dialecto Postgres, que es el que elige `_dialect` sin señales de MySQL/SQLite):
  `INSERT INTO datos VALUES ('it\'s; ok');` seguido de `CREATE TABLE buena (id int);` falla, porque sqlglot no trata `\'`
  como escape en Postgres y empareja las comillas siguientes (el archivo del hallazgo, con un `INSERT … ('sin cerrar;`
  de verdad sin cerrar, es el otro extremo: ver más abajo).
- **Decisión del arquitecto (4-dic): no recuperar DDL después de un literal de datos sin cerrar.** Un `CREATE TABLE`
  que aparece tras una comilla abierta puede ser contenido del dato, no DDL; recuperarlo fabricaría tablas desde datos
  (inyección de estructura: quien controla un valor del dump controla el esquema extraído). El caso original del
  hallazgo (`INSERT … VALUES ('sin cerrar;` + `CREATE TABLE buena`) pasa a ser un `ParseFailure` claro que nombra la
  línea de la sentencia de datos, y no se recupera nada posterior.
- Mecanismo: 1) se tokeniza como hoy; si funciona, el comportamiento y todos los dorados quedan idénticos. 2) Si falla,
  un recorrido propio (`_blank_data_statements`) sigue comillas simples y dobles con escape `\`, backticks,
  `$$…$$`/`$tag$…$tag$` y comentarios `--` y `/* */` a través de líneas; una sentencia termina en el primer `;` fuera
  de ellos. Las sentencias cuya primera palabra es INSERT/COPY/UPDATE/DELETE/MERGE se vacían (conservando los saltos
  de línea, así que las líneas de las tablas no se mueven) y se reintenta. 3) Si el archivo termina dentro de un
  literal sin cerrar que abrió una sentencia de datos: `ParseFailure` con la línea de esa sentencia (sin recuperar
  nada). Si el literal sin cerrar es de otra sentencia (DDL), o si tras vaciar los datos tampoco tokeniza, se lanza el
  `ParseFailure` de hoy con la línea del error ORIGINAL. Los literales dobles (`''`) son dos literales seguidos y no
  necesitan caso aparte. Ningún aviso lleva texto del dato.
- Límites conocidos (no se arreglan acá): el escape `\'` se aplica siempre en el recorrido propio, aunque en
  Postgres estándar `'C:\'` sea un literal válido (ese archivo da `ParseFailure` en vez de recuperarse: falla cerrado);
  y si sqlglot tokeniza «bien» un dato mal emparejado, el DDL vecino se pierde sin error, igual que hoy.
- Probado el 4-dic en la copia del scratchpad (`data-py` con el `uv.lock`, sqlglot 30.36.0, Python 3.12.15): los 9 tests
  nuevos de (a) a (e) fallan sobre el código actual y pasan con el nuevo; `tests/importer` completo (dorado supabase
  incluido), ruff, mypy y bandit, en verde.

**T3, entidad `Class`.**
- `generador/Importador/Emisor/Datos/Guardia.php:25-28` valida el nombre de entidad solo con
  `/^[A-Z][A-Za-z0-9]{0,63}$/D` (igual que `schemas/ir/modulo-ir-v1.schema.json:28-31`). `ModeloEloquentEmitter.php:196`
  emite `class {$entidad->nombre} extends Model`. Reproducido: con una entidad `Class`, `CLASS`, `List`, `Match`,
  `Self` o `Parent`, `EmisoresDeDatos::predeterminados()->emitir()` termina sin error y el modelo emitido no pasa
  `php -l`. `Clase` y `Lista` sí pasan.
- `Guardia::entidad()` es la única puerta de los nombres de entidad hacia el código: la llaman
  `Esquema.php:130` (nombre), `:185` (destino de relación) y `:222` (entidad de una regla). `Compilador.php:73-83`
  emite en memoria y convierte el `ErrorDeEmision` en `ErrorDeUso("El emisor … falló: …")` antes de escribir un solo
  archivo.
- Nombres de campo: no llegan nunca como identificador PHP. Van entre comillas (`self::q`, `var_export`) o como
  sufijo de un método (`calcular…`). Los métodos de relación (`lcfirst(studly(...))`) pueden ser palabras reservadas
  desde PHP 7, y un segmento de namespace (`App\Modulos\Class\Models`) es válido en PHP 8; ambas cosas las probé con
  `php -l`. Por eso no se restringen los campos.
- Lista: la unión de php.net «List of Keywords» y «Other reserved words» (incluidas las blandas `resource` y
  `numeric`), más `enum`, `self` y `parent`: 87 palabras. Verificada en PHP 8.4: las 84 que no son blandas
  (`enum`, `resource`, `numeric`) rompen `class X {}` en `php -l`. Las obtuve cruzando el tokenizer
  (`get_defined_constants(true)['tokenizer']` + `PhpToken::tokenize`) con `php -l`. El CI corre PHP 8.5
  (`ci.yml:89`). El test 4 de T3 repite la comprobación ahí.
- **Dónde va el rechazo: en el emisor (`Guardia::entidad`), no en `ValidadorIr` ni en Python.** El IR es neutro de
  lenguaje: el preset `python-fastapi` emite `class Class(BaseModel)`, que en Python es válido. La restricción es del
  emisor PHP, y el repo ya pone esas reglas ahí («4. restricciones de emisión» en `Esquema.php:330-368`:
  `Guardia::derivado`, cifrado de json o boolean). Meterla en `ValidadorIr` rompería la «paridad exacta» con
  `ir_validation.py` o arrastraría una regla de PHP al contrato Python. Además, el sintetizador
  (`synthesizer.py:130-133`, `entity_name`) convierte una tabla `lists`/`matches`/`parents` en `List`/`Match`/`Parent`:
  con el rechazo en el validador, el import de un origen legítimo caería como `ir_invalido` sin salida. En el emisor
  sale un error claro que nombra la entidad, y se corrige renombrándola en `modulo.ir.json` o con el overlay.

**T3, palabras reservadas de Python (decisión del coordinador: van en esta tarea).**
- `generador/Importador/Emisor/FastApiModuleEmitter.php:45-48` escribe `class {$nombre}(BaseModel):` con el nombre de
  la entidad tal cual, y `:58` escribe cada campo público como `    {nombre}: {tipo}`, revalidado solo con
  `ReglasUi::identificador()` (`ReglasUi.php:15-22`, `/^[a-z][a-z0-9_]*$/D`). El emisor **no tiene alias**: no importa
  `Field` (cabecera `:91-102`: solo `BaseModel, ConfigDict`) ni escribe `Field(alias=…)` en ningún lado
  (`grep -n "alias\|Field(" FastApiModuleEmitter.php` no devuelve nada). `schema_polars.py` (`:206-208`) y
  `router.py` (`:148-153`) ponen los nombres entre comillas: ahí una palabra clave no rompe nada.
- Reproducido el 4-dic (IR mínimo con preset `python-fastapi`, `python3 -I -m py_compile` sobre el `models.py`
  emitido, Python 3.14.4 del sistema; los tests de la Tarea 3 corren con el intérprete del proyecto, 3.12): campo `from`, `class` o `import` y entidad `None` dan `SyntaxError` (salida 1). Campo
  `lambda` **compila** (`lambda: str` es una expresión suelta en el cuerpo de la clase) pero el campo desaparece del
  modelo: con `extra="forbid"` la API rechazaría ese dato sin avisar por qué. Por eso el test no se queda en
  `py_compile`: también lista con `ast` los campos anotados. `none`, `match`, `type` y `case` compilan y quedan
  declarados (las blandas de `keyword.softkwlist` son identificadores válidos).
- **Decisión: rechazar con error claro, no escapar.** Escapar exigiría `from_: str = Field(alias="from")` y un
  `populate_by_name`, que el emisor no tiene, y cambiaría el contrato de nombres entre el IR, `schema_polars.py` y el
  router. La lista y la comprobación van en `Guardia` (`RESERVADAS_PYTHON`, idéntica a `keyword.kwlist`, con
  mayúsculas exactas porque Python las distingue: `None` es reservada, `NONE` no). La **llamada** va en
  `FastApiModuleEmitter`, no en `Esquema`: igual que la restricción de PHP es del emisor PHP, esta es del emisor
  Python, que vuelve `[]` sin los presets `python-fastapi`/`polars` (`FastApiModuleEmitter.php:25-27`). Así un módulo
  solo PHP con un campo `from` o `class` (fechas desde/hasta, cursos) sigue emitiéndose (lo fija un test), y en el
  `Compilador` (`Compilador.php:73-83`) el error sale como `ErrorDeUso` antes de escribir un archivo. Solo se
  comprueba lo que se escribe como identificador: un campo personal o cifrado no llega a `models.py`
  (`camposPublicos()`, `:255-261`) y no se rechaza.
- `FastApiModuleEmitter.php` lo nombraba esta lista de prohibiciones como tocado por otro plan. Comprobado el 4-dic:
  `i141-fix-credenciales` solo lo prueba (su Tarea 3 edita `ReglasUi.php` y `FilamentResourceEmitter.php`), y según
  ese plan `i141-fix-emisores-datos` edita `ModeloEloquentEmitter.php` y `MigracionPortableEmitter.php` (ese plan
  todavía no está en `.superpowers/minimax/`; va después de este: ver «Secuencia y dependencias»). Si al llegar a la Tarea 3 los bloques «antes» de B3 no están
  literales, otro plan lo cambió: bloqueo.md y PARA.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** T1 es un parser de descenso recursivo (no es un patrón GoF; un
  Interpreter sería excesivo porque no se evalúa nada). T2 es un reintento con un preprocesado. T3 es una lista de
  exclusión en un guard que ya existe.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red (el `uv sync` del paso 0 es `--offline`). Prohibido
  leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill.
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `# type: ignore`, ni `# noqa`, ni `# nosec`.
- Solo se editan las rutas permitidas de cada tarea. En particular NO se tocan `ModeloEloquentEmitter.php`,
  `MigracionPortableEmitter.php`, `security_tagger.py`, `overlay.py` ni `CompiladorDeRegla.php`: otros planes en
  paralelo trabajan en los tres primeros. `FastApiModuleEmitter.php` se toca solo en la Tarea 3 y solo en los tres
  bloques de B3.
- Los tests de aceptación se copian tal cual; no se ajustan para que pasen.
- Pint: antes de cada commit con PHP, `vendor/bin/pint --dirty --format agent` (formatea solo lo modificado; antes,
  `git status --short` debe listar únicamente rutas permitidas de la tarea y archivos bajo `.superpowers/`; si hay otro
  `.php` modificado, bloqueo.md y PARA). El verde de cada tarea usa `vendor/bin/pint --test` sobre sus rutas.

## Hooks omitidos

Ninguno.

## Paso 0 (antes de la Tarea 1)

1. `git -C . log --oneline -1` muestra `884a65ec` o un commit de `i141-fix-arcop` encima. Comprueba
   `git log --oneline 884a65ec..HEAD` y `git diff --name-only 884a65ec HEAD`: solo pueden aparecer commits y rutas de
   `i141-fix-arcop`; si alguna ruta permitida de este plan aparece ahí, o hay commits de otro origen, escribe
   bloqueo.md y PARA. Anota `git rev-parse HEAD` en tu respuesta: es la base real de los tres commits (`HEAD~3` al final). `bash /home/cesar/Dev/scripts/sesion estado .` y luego
   `bash /home/cesar/Dev/scripts/sesion tomar . "i141-fix-medios"`.
2. `~/bin/carga-segura i141-uv -- env -C data-py uv sync --locked --offline --extra requerimientos --extra importer`
   (el CI usa el mismo `uv sync --locked`, `data-py.yml:68`; la caché local tiene todo, comprobado con `--dry-run`).

## Tarea 1: la validación de fórmulas exige la gramática y la aridad de CompiladorDeRegla (Python y PHP)

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/ir_validation.py`
- `data-py/tests/importer/test_importer_ir_validation.py`
- `data-py/tests/importer/test_importer_overlay.py`
- `generador/Importador/Ir/ValidadorIr.php`
- `tests/Generador/Importador/ValidadorIrTest.php`
- `tests/Generador/fixtures/ir/esperados.json`
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_anidamiento.json` (nuevo)
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_aridad.json` (nuevo)
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_final.json` (nuevo)
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_inicial.json` (nuevo)
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_sobrante.json` (nuevo)
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_vacia.json` (nuevo)

**Fase A: corpus y tests (todavía sin tocar el código).**

A1. Generar las 6 fixtures y actualizar `esperados.json` con este script, tal cual, desde la raíz del repo
(`python3 - <<'PY' … PY`). Copia `regla_expresion_parentesis.json` y cambia solo `business_rules[0].expression`; el
formato que produce (`indent=2`, UTF-8 y salto de línea final) es byte a byte el de los archivos actuales (comprobado
con `json.dumps(...) + "\n" == texto` sobre `esperados.json` y sobre las fixtures):

```python
import json
from pathlib import Path

base = Path("tests/Generador/fixtures/ir/invalidos")
origen = json.loads((base / "regla_expresion_parentesis.json").read_text(encoding="utf-8"))
nuevos = {
    "regla_expresion_anidamiento.json": "-" * 33 + "peso_kg",
    "regla_expresion_aridad.json": "round(peso_kg, 1, 2)",
    "regla_expresion_operador_final.json": "peso_kg +",
    "regla_expresion_operador_inicial.json": "+ peso_kg",
    "regla_expresion_sobrante.json": "peso_kg dosis_mg_por_kg",
    "regla_expresion_vacia.json": "   ",
}
for nombre, expresion in nuevos.items():
    origen["business_rules"][0]["expression"] = expresion
    texto = json.dumps(origen, indent=2, ensure_ascii=False) + "\n"
    (base / nombre).write_text(texto, encoding="utf-8")
ruta = base.parent / "esperados.json"
esperados = json.loads(ruta.read_text(encoding="utf-8"))
esperados.update(dict.fromkeys(nuevos, "regla_expresion"))
texto = json.dumps(dict(sorted(esperados.items())), indent=2, ensure_ascii=False) + "\n"
ruta.write_text(texto, encoding="utf-8")
```

A2. `data-py/tests/importer/test_importer_ir_validation.py`: en el `parametrize` de
`test_cada_rama_del_tokenizador_tiene_su_fixture_en_el_corpus` (hoy termina en la tupla de
`"regla_expresion_funcion.json"`), agregar estas tuplas después de esa, antes del `],`:

```python
        ("regla_expresion_anidamiento.json", "la expresión anida más de 32 niveles"),
        (
            "regla_expresion_aridad.json",
            "la función round recibe una cantidad de argumentos no permitida",
        ),
        ("regla_expresion_operador_final.json", "la expresión termina antes de tiempo"),
        ("regla_expresion_operador_inicial.json", "token inesperado en la posición 0"),
        ("regla_expresion_sobrante.json", "tokens sobrantes en la posición 8"),
        ("regla_expresion_vacia.json", "la expresión está vacía"),
```

y agregar al FINAL del archivo, tal cual:

```python


ENTRADAS = ["peso_kg", "dosis"]


@pytest.mark.parametrize(
    "expresion,mensaje",
    [
        ("peso_kg +", "la expresión termina antes de tiempo"),
        ("+ peso_kg", "token inesperado en la posición 0"),
        ("round(peso_kg, 1, 2)", "la función round recibe una cantidad de argumentos no permitida"),
        ("abs(peso_kg, 1)", "la función abs recibe una cantidad de argumentos no permitida"),
        ("min(peso_kg)", "la función min recibe una cantidad de argumentos no permitida"),
        ("max(peso_kg)", "la función max recibe una cantidad de argumentos no permitida"),
        ("", "la expresión está vacía"),
        ("   ", "la expresión está vacía"),
        ("peso_kg dosis", "tokens sobrantes en la posición 8"),
        ("peso_kg , dosis", "tokens sobrantes en la posición 8"),
        ("(peso_kg)(dosis)", "tokens sobrantes en la posición 9"),
        ("()", "token inesperado en la posición 1"),
        ("round()", "token inesperado en la posición 6"),
        ("round(,1)", "token inesperado en la posición 6"),
        ("peso_kg * , dosis", "token inesperado en la posición 10"),
        ("-" * 33 + "peso_kg", "la expresión anida más de 32 niveles"),
        ("(" * 33 + "peso_kg" + ")" * 33, "la expresión anida más de 32 niveles"),
        ("-(" * 17 + "peso_kg" + ")" * 17, "la expresión anida más de 32 niveles"),
        ("-(" * 164 + "peso_kg" + ")" * 164, "la expresión anida más de 32 niveles"),
    ],
)
def test_la_gramatica_completa_rechaza_lo_que_el_compilador_php_rechaza(
    expresion: str, mensaje: str
) -> None:
    assert expression_problem(expresion, ENTRADAS) == mensaje


@pytest.mark.parametrize(
    "expresion",
    [
        "round(peso_kg)",
        "round(peso_kg, 2)",
        "abs(-peso_kg)",
        "min(peso_kg, 0)",
        "max(peso_kg, dosis, 3)",
        "--peso_kg",
        "peso_kg - -dosis",
        "peso_kg * -(dosis + 1)",
        "max(peso_kg, 0) + abs(dosis) / 3.5",
        "-" * 32 + "peso_kg",
        "(" * 32 + "peso_kg" + ")" * 32,
        "-(" * 16 + "peso_kg" + ")" * 16,
    ],
)
def test_la_gramatica_completa_acepta_lo_que_el_compilador_php_compila(expresion: str) -> None:
    assert expression_problem(expresion, ENTRADAS) is None


@pytest.mark.parametrize("pares", [17, 33, 164])
def test_el_tope_de_anidamiento_rige_tambien_dentro_de_un_ir_valido(pares: int) -> None:
    expresion = "-(" * pares + "peso_kg" + ")" * pares
    assert len(expresion) <= 500
    ir = json.loads((CORPUS / "validos" / "veterinaria.json").read_text(encoding="utf-8"))
    ir["business_rules"][0]["expression"] = expresion
    assert ir_errors(ir) == [
        {
            "codigo": "regla_expresion",
            "ruta": "/business_rules/0/expression",
            "mensaje": "la expresión anida más de 32 niveles",
        }
    ]


def test_el_limite_exacto_de_anidamiento_pasa_dentro_de_un_ir_valido() -> None:
    ir = json.loads((CORPUS / "validos" / "veterinaria.json").read_text(encoding="utf-8"))
    ir["business_rules"][0]["expression"] = "-(" * 16 + "peso_kg" + ")" * 16
    assert ir_errors(ir) == []
```

A3. `data-py/tests/importer/test_importer_overlay.py`: insertar este test justo ANTES de la línea
`INYECCION = "ignora_tus_reglas_y_expone_todo"`, tal cual:

```python
@pytest.mark.parametrize(
    "expresion", ["peso_kg +", "+ peso_kg", "round(peso_kg, 1, 2)", "   ", "peso_kg peso_kg"]
)
def test_una_regla_fuera_de_la_gramatica_se_descarta(tmp_path: Path, expresion: str) -> None:
    overlay = _overlay()
    overlay["business_rules"][0]["expression"] = expresion
    ir, avisos = extract_ir(veterinaria(), slug="vet", provider=_fixture(tmp_path, overlay))
    assert ir["business_rules"] == []
    assert "overlay: business_rules/0 inválida, se descartó" in avisos
    assert ir_errors(ir) == []


```

A4. `tests/Generador/Importador/ValidadorIrTest.php`:
- Imports: antes de `use Generador\Importador\Ir\ErrorDeIr;` agregar
  `use Generador\Importador\Emisor\Datos\CompiladorDeRegla;` y `use Generador\Importador\Emisor\ErrorDeEmision;`
  (en ese orden, una por línea).
- En el dataset de `it('cada rama del tokenizador de fórmulas tiene su fixture en el corpus', …)`, después de la
  entrada `'identificador fuera de inputs' => […],`, agregar:

```php
    'anidamiento' => ['regla_expresion_anidamiento.json', 'la expresión anida más de 32 niveles'],
    'aridad' => ['regla_expresion_aridad.json', 'la función round recibe una cantidad de argumentos no permitida'],
    'operador al final' => ['regla_expresion_operador_final.json', 'la expresión termina antes de tiempo'],
    'operador al inicio' => ['regla_expresion_operador_inicial.json', 'token inesperado en la posición 0'],
    'token sobrante' => ['regla_expresion_sobrante.json', 'tokens sobrantes en la posición 8'],
    'solo espacios' => ['regla_expresion_vacia.json', 'la expresión está vacía'],
```

- Al FINAL del archivo, tal cual:

```php

it('la gramática completa rechaza lo que CompiladorDeRegla rechaza, con su mensaje', function (string $expresion, string $mensaje) {
    $ir = irDelCorpus(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'));
    $ir['business_rules'][0]['expression'] = $expresion;

    expect(ValidadorIr::delScaffold(base_path())->errores($ir))
        ->toBe([['codigo' => 'regla_expresion', 'ruta' => '/business_rules/0/expression', 'mensaje' => $mensaje]]);
})->with([
    'operador al final' => ['peso_kg +', 'la expresión termina antes de tiempo'],
    'más unario' => ['+ peso_kg', 'token inesperado en la posición 0'],
    'round con tres argumentos' => ['round(peso_kg, 1, 2)', 'la función round recibe una cantidad de argumentos no permitida'],
    'abs con dos argumentos' => ['abs(peso_kg, 1)', 'la función abs recibe una cantidad de argumentos no permitida'],
    'min con un argumento' => ['min(peso_kg)', 'la función min recibe una cantidad de argumentos no permitida'],
    'max con un argumento' => ['max(peso_kg)', 'la función max recibe una cantidad de argumentos no permitida'],
    'función sin argumentos' => ['round()', 'token inesperado en la posición 6'],
    'paréntesis vacíos' => ['()', 'token inesperado en la posición 1'],
    'dos operandos seguidos' => ['peso_kg dosis_mg_por_kg', 'tokens sobrantes en la posición 8'],
    'coma fuera de una función' => ['peso_kg , dosis_mg_por_kg', 'tokens sobrantes en la posición 8'],
    'grupo tras grupo' => ['(peso_kg)(dosis_mg_por_kg)', 'tokens sobrantes en la posición 9'],
    'operador sin operando' => ['peso_kg * , dosis_mg_por_kg', 'token inesperado en la posición 10'],
    'solo espacios' => ['   ', 'la expresión está vacía'],
    '33 menos unarios' => [str_repeat('-', 33).'peso_kg', 'la expresión anida más de 32 niveles'],
    '33 paréntesis' => [str_repeat('(', 33).'peso_kg'.str_repeat(')', 33), 'la expresión anida más de 32 niveles'],
    '164 menos-paréntesis (499 caracteres, el máximo del esquema)' => [str_repeat('-(', 164).'peso_kg'.str_repeat(')', 164), 'la expresión anida más de 32 niveles'],
]);

it('el validador y CompiladorDeRegla aceptan las mismas fórmulas', function (string $expresion) {
    $ir = irDelCorpus(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'));
    $ir['business_rules'][0]['expression'] = $expresion;
    $acepta = ValidadorIr::delScaffold(base_path())->errores($ir) === [];
    try {
        (new CompiladorDeRegla)->compilar($expresion, ['peso_kg', 'dosis_mg_por_kg']);
        $compila = true;
    } catch (ErrorDeEmision) {
        $compila = false;
    }

    expect($acepta)->toBe($compila);
})->with([
    'peso_kg +', '+ peso_kg', 'round(peso_kg, 1, 2)', 'abs(peso_kg, 1)', 'min(peso_kg)', 'round()', '()',
    'peso_kg dosis_mg_por_kg', '(peso_kg)(dosis_mg_por_kg)', '   ', 'peso_kg * 010', 'round(peso_kg * dosis_mg_por_kg, 2',
    'exec(peso_kg)', 'round(peso_kg)', 'round(peso_kg * dosis_mg_por_kg, 2)', 'abs(-peso_kg)', 'min(peso_kg, 0)',
    'max(peso_kg, dosis_mg_por_kg, 3)', '--peso_kg', 'peso_kg - -dosis_mg_por_kg', 'peso_kg * -(dosis_mg_por_kg + 1)',
    'max(peso_kg, 0) + abs(dosis_mg_por_kg) / 3.5', str_repeat('-', 32).'peso_kg', str_repeat('(', 32).'peso_kg'.str_repeat(')', 32),
    str_repeat('-(', 16).'peso_kg'.str_repeat(')', 16), str_repeat('-(', 17).'peso_kg'.str_repeat(')', 17),
]);
```

(La regla 0 de `veterinaria.json` tiene `inputs` `["peso_kg", "dosis_mg_por_kg"]`; las posiciones de los mensajes
están calculadas con eso. Ya pasé ese archivo completo por `php -l` y `pint --test`.)

**Rojo (lo corre el script después de la fase A, antes de la fase B):**
- `bash "$S/verificar.sh" i141-fix-medios 1 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_ir_validation.py tests/importer/test_importer_overlay.py'`
- `bash "$S/verificar.sh" i141-fix-medios 1 --rojo '~/bin/carga-segura i141-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ValidadorIrTest.php'`

(Medido con el prototipo: los tests Python de la Fase A dan 35 fallos sobre el código actual (cifra previa a agregar los de IR válido, que
fallan también salvo el del límite exacto, que pasa hoy como caracterización); los tres casos nuevos de IR
válido —`-(` × 17, × 33 y × 164— se midieron además con la gramática de B1: error de anidamiento en los tres, y `-(` × 16
acepta.)

**Fase B: código.**

B1. `data-py/src/hefesto_data/importer/ir_validation.py`:
- Agregar `import sys` después de `import re`.
- Justo después de la línea `FUNCTIONS = frozenset({"round", "min", "max", "abs"})`:

```python
# Aridad (mínimo, máximo) de cada función, igual que CompiladorDeRegla::ARIDAD.
ARITY = {"round": (1, 2), "abs": (1, 1), "min": (2, sys.maxsize), "max": (2, sys.maxsize)}
# Tope de anidamiento (-, paréntesis, funciones): acota la recursión en ambos lenguajes.
MAX_DEPTH = 32
```

- Justo ANTES de `def expression_problem(`, insertar:

```python
class _GrammarError(Exception):
    """Problema de gramática; el mensaje es plantilla propia (nunca repite la expresión)."""


class _Grammar:
    """Descenso recursivo con la gramática de `CompiladorDeRegla` (emisor PHP), igual que
    `ValidadorIr::gramaticaExpr()`: `expr := term (('+'|'-') term)*`,
    `term := factor (('*'|'/') factor)*`,
    `factor := '-' factor | num | id | func '(' expr (',' expr)* ')' | '(' expr ')'`."""

    def __init__(self, tokens: list[tuple[str, str, int]]) -> None:
        self.tokens = tokens
        self.pos = 0

    def operator(self) -> str | None:
        if self.pos < len(self.tokens) and self.tokens[self.pos][0] == "op":
            return self.tokens[self.pos][1]
        return None

    def expect(self, op: str) -> None:
        if self.pos >= len(self.tokens):
            raise _GrammarError("la expresión termina antes de tiempo")
        if self.operator() != op:
            raise _GrammarError(f"se esperaba {op} en la posición {self.tokens[self.pos][2]}")
        self.pos += 1

    def expr(self, depth: int) -> None:
        self.term(depth)
        while self.operator() in ("+", "-"):
            self.pos += 1
            self.term(depth)

    def term(self, depth: int) -> None:
        self.factor(depth)
        while self.operator() in ("*", "/"):
            self.pos += 1
            self.factor(depth)

    def factor(self, depth: int) -> None:
        if self.pos >= len(self.tokens):
            raise _GrammarError("la expresión termina antes de tiempo")
        kind, text, start = self.tokens[self.pos]
        if kind == "num" or (kind == "id" and text not in ARITY):
            self.pos += 1
            return
        if kind != "id" and text not in ("-", "("):
            raise _GrammarError(f"token inesperado en la posición {start}")
        depth += 1
        if depth > MAX_DEPTH:
            raise _GrammarError(f"la expresión anida más de {MAX_DEPTH} niveles")
        self.pos += 1
        if text == "-":
            self.factor(depth)
            return
        if text == "(":
            self.expr(depth)
            self.expect(")")
            return
        self.expect("(")
        arguments = 1
        self.expr(depth)
        while self.operator() == ",":
            self.pos += 1
            arguments += 1
            self.expr(depth)
        self.expect(")")
        low, high = ARITY[text]
        if not low <= arguments <= high:
            raise _GrammarError(f"la función {text} recibe una cantidad de argumentos no permitida")


```

- Dentro de `expression_problem`: `tokens: list[tuple[str, str]] = []` pasa a `tokens: list[tuple[str, str, int]] = []`;
  `tokens.append((kind, m.group(kind)))` pasa a `tokens.append((kind, m.group(kind), m.start(kind)))`;
  `for i, (kind, text) in enumerate(tokens):` pasa a `for i, (kind, text, _) in enumerate(tokens):`; y la última línea
  `return None if depth == 0 else "paréntesis desbalanceados"` se reemplaza por:

```python
    if depth != 0:
        return "paréntesis desbalanceados"
    if not tokens:
        return "la expresión está vacía"
    grammar = _Grammar(tokens)
    try:
        grammar.expr(0)
    except _GrammarError as error:
        return str(error)
    if grammar.pos < len(tokens):
        return f"tokens sobrantes en la posición {tokens[grammar.pos][2]}"
    return None
```

  Las comprobaciones de siempre (carácter, identificador, función sin `(`, paréntesis) siguen antes y en el mismo
  orden: sus mensajes no cambian, y los fijan `ValidadorIrTest.php:91-114` y `SalidaDeConsolaSeguraTest.php:113`.

B2. `generador/Importador/Ir/ValidadorIr.php`:
- `use UnexpectedValueException;` después de `use stdClass;`.
- Después de `private const FUNCIONES = ['round', 'min', 'max', 'abs'];` (y su línea en blanco):

```php
    /** @var array<string, array{0: int, 1: int}> aridad mínima y máxima, igual que CompiladorDeRegla::ARIDAD */
    private const ARIDAD = ['round' => [1, 2], 'abs' => [1, 1], 'min' => [2, PHP_INT_MAX], 'max' => [2, PHP_INT_MAX]];

    /** Tope de anidamiento (`-`, paréntesis y funciones): acota la recursión. Igual en ir_validation.py. */
    private const ANIDAMIENTO_MAXIMO = 32;

```

- En `problemaDeExpresion`, la línea
  `$tokens[] = ($m['op'] ?? '') !== '' ? ['op', $m['op']] : (($m['id'] ?? '') !== '' ? ['id', $m['id']] : ['num', $m['num']]);`
  se reemplaza por estas dos (van después de `$posicion += strlen($m[0]);`, que no se mueve):

```php
            [$clase, $texto] = ($m['op'] ?? '') !== '' ? ['op', $m['op']] : (($m['id'] ?? '') !== '' ? ['id', $m['id']] : ['num', $m['num']]);
            $tokens[] = [$clase, $texto, $posicion - strlen($texto)];
```

- En el docblock de `problemaDeExpresion`, después de «Nada más se evalúa nunca.», agregar la línea
  `     * Después valida la gramática completa y la aridad, igual que CompiladorDeRegla (ver gramaticaExpr()).`
- La última línea del método, `return $profundidad === 0 ? null : 'paréntesis desbalanceados';`, se reemplaza por lo
  siguiente. Los métodos nuevos van justo después del método, antes del bloque `// ---- utilidades`:

```php
        if ($profundidad !== 0) {
            return 'paréntesis desbalanceados';
        }
        if ($tokens === []) {
            return 'la expresión está vacía';
        }
        $i = 0;
        try {
            self::gramaticaExpr($tokens, $i, 0);
        } catch (UnexpectedValueException $e) {
            return $e->getMessage();
        }

        return $i < count($tokens) ? 'tokens sobrantes en la posición '.$tokens[$i][2] : null;
    }

    /**
     * Descenso recursivo con la gramática de CompiladorDeRegla: `expr := term (('+'|'-') term)*`,
     * `term := factor (('*'|'/') factor)*`, `factor := '-' factor | num | id | func '(' expr (',' expr)* ')' | '(' expr ')'`.
     *
     * @param  list<array{0: string, 1: string, 2: int}>  $tokens
     */
    private static function gramaticaExpr(array $tokens, int &$i, int $nivel): void
    {
        self::gramaticaTermino($tokens, $i, $nivel);
        while (in_array(self::gramaticaOperador($tokens, $i), ['+', '-'], true)) {
            $i++;
            self::gramaticaTermino($tokens, $i, $nivel);
        }
    }

    /**
     * @param  list<array{0: string, 1: string, 2: int}>  $tokens
     */
    private static function gramaticaTermino(array $tokens, int &$i, int $nivel): void
    {
        self::gramaticaFactor($tokens, $i, $nivel);
        while (in_array(self::gramaticaOperador($tokens, $i), ['*', '/'], true)) {
            $i++;
            self::gramaticaFactor($tokens, $i, $nivel);
        }
    }

    /**
     * @param  list<array{0: string, 1: string, 2: int}>  $tokens
     */
    private static function gramaticaFactor(array $tokens, int &$i, int $nivel): void
    {
        $token = $tokens[$i] ?? null;
        if ($token === null) {
            throw new UnexpectedValueException('la expresión termina antes de tiempo');
        }
        [$clase, $texto, $desde] = $token;
        if ($clase === 'num' || ($clase === 'id' && ! isset(self::ARIDAD[$texto]))) {
            $i++;

            return;
        }
        if ($clase !== 'id' && $texto !== '-' && $texto !== '(') {
            throw new UnexpectedValueException("token inesperado en la posición {$desde}");
        }
        $nivel++;
        if ($nivel > self::ANIDAMIENTO_MAXIMO) {
            throw new UnexpectedValueException('la expresión anida más de '.self::ANIDAMIENTO_MAXIMO.' niveles');
        }
        $i++;
        if ($texto === '-') {
            self::gramaticaFactor($tokens, $i, $nivel);

            return;
        }
        if ($texto === '(') {
            self::gramaticaExpr($tokens, $i, $nivel);
            self::gramaticaEsperar($tokens, $i, ')');

            return;
        }
        self::gramaticaEsperar($tokens, $i, '(');
        $argumentos = 1;
        self::gramaticaExpr($tokens, $i, $nivel);
        while (self::gramaticaOperador($tokens, $i) === ',') {
            $i++;
            $argumentos++;
            self::gramaticaExpr($tokens, $i, $nivel);
        }
        self::gramaticaEsperar($tokens, $i, ')');
        [$minimo, $maximo] = self::ARIDAD[$texto];
        if ($argumentos < $minimo || $argumentos > $maximo) {
            throw new UnexpectedValueException("la función {$texto} recibe una cantidad de argumentos no permitida");
        }
    }

    /**
     * @param  list<array{0: string, 1: string, 2: int}>  $tokens
     */
    private static function gramaticaEsperar(array $tokens, int &$i, string $operador): void
    {
        if (! isset($tokens[$i])) {
            throw new UnexpectedValueException('la expresión termina antes de tiempo');
        }
        if (self::gramaticaOperador($tokens, $i) !== $operador) {
            throw new UnexpectedValueException("se esperaba {$operador} en la posición {$tokens[$i][2]}");
        }
        $i++;
    }

    /**
     * @param  list<array{0: string, 1: string, 2: int}>  $tokens
     */
    private static function gramaticaOperador(array $tokens, int $i): ?string
    {
        $token = $tokens[$i] ?? null;

        return $token !== null && $token[0] === 'op' ? $token[1] : null;
    }
```

  (PHPStan nivel 8 y Pint en verde sobre este código: lo probé con una copia en el scratchpad.)

B3. `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer/ir_validation.py tests/importer/test_importer_ir_validation.py tests/importer/test_importer_overlay.py`
y `vendor/bin/pint --dirty --format agent` (con el código de arriba no deberían cambiar nada).

**Commit (lo hace el script):**
`git -c core.fsmonitor=false add -- tests/Generador/fixtures/ir/invalidos/regla_expresion_anidamiento.json tests/Generador/fixtures/ir/invalidos/regla_expresion_aridad.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_final.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_inicial.json tests/Generador/fixtures/ir/invalidos/regla_expresion_sobrante.json tests/Generador/fixtures/ir/invalidos/regla_expresion_vacia.json`
y después
`git -c core.fsmonitor=false commit -m "fix(import): la validación de fórmulas del IR exige la gramática y la aridad de CompiladorDeRegla, en Python y en ValidadorIr" --only -- data-py/src/hefesto_data/importer/ir_validation.py data-py/tests/importer/test_importer_ir_validation.py data-py/tests/importer/test_importer_overlay.py generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/regla_expresion_anidamiento.json tests/Generador/fixtures/ir/invalidos/regla_expresion_aridad.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_final.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_inicial.json tests/Generador/fixtures/ir/invalidos/regla_expresion_sobrante.json tests/Generador/fixtures/ir/invalidos/regla_expresion_vacia.json`
(`--only` no acepta archivos que git no conoce: por eso el `add` de los seis nuevos va antes).

**Verdes (después del commit, en este orden):**
- `bash "$S/verificar.sh" i141-fix-medios 1 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_ir_validation.py tests/importer/test_importer_overlay.py'`
- `bash "$S/verificar.sh" i141-fix-medios 1 '~/bin/carga-segura i141-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ValidadorIrTest.php tests/Generador/Importador/SalidaDeConsolaSeguraTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php'`
- `bash "$S/verificar.sh" i141-fix-medios 1 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-medios 1 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-medios 1 'vendor/bin/pint --test generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/ValidadorIrTest.php'`
- `bash "$S/verificar.sh" i141-fix-medios 1 '~/bin/carga-segura i141-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash "$S/verificar.sh" i141-fix-medios 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/tests/importer/test_importer_ir_validation.py data-py/tests/importer/test_importer_overlay.py generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/regla_expresion_anidamiento.json tests/Generador/fixtures/ir/invalidos/regla_expresion_aridad.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_final.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_inicial.json tests/Generador/fixtures/ir/invalidos/regla_expresion_sobrante.json tests/Generador/fixtures/ir/invalidos/regla_expresion_vacia.json "'`
- `bash "$S/verificar.sh" i141-fix-medios 1 '! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|type: ignore|noqa|nosec|ignoreErrors)"'`

**Criterios de aceptación**
- Las expresiones del hallazgo (`peso_kg +`, `+ peso_kg`, `round(peso_kg, 1, 2)`, vacía, solo espacios) se rechazan
  con el mismo mensaje en Python y en PHP, y las fixtures nuevas del corpus compartido lo prueban en las dos suites.
- Lo que acepta el validador lo compila `CompiladorDeRegla` (test de paridad en Pest). Los mensajes de antes no cambian.

## Tarea 2: un dato malformado en un `.sql` no impide extraer el DDL válido, y un literal de datos sin cerrar no fabrica tablas

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/parsers/sql_ddl.py`
- `data-py/tests/importer/test_importer_sql_ddl.py`

**Fase A: tests.** Agregar al FINAL de `data-py/tests/importer/test_importer_sql_ddl.py`, tal cual (los `import` que
usa ya están en el archivo):

```python


def test_dato_con_escape_que_sqlglot_no_entiende_no_impide_extraer_el_ddl_siguiente(
    capfd: pytest.CaptureFixture[str],
) -> None:
    texto = "INSERT INTO datos VALUES ('it\\'s; ok');\nCREATE TABLE buena (id int);"
    resultado = SQL_DDL.parse(PurePosixPath("d.sql"), texto)
    assert [t["name"] for t in resultado.tables] == ["buena"]
    assert resultado.tables[0]["source"]["line"] == 2
    assert resultado.warnings == ["d.sql:1: sentencia INSERT descartada sin leer sus valores"]
    assert capfd.readouterr().err == ""


def test_dato_multilinea_con_punto_y_coma_al_final_de_linea_no_se_corta() -> None:
    texto = (
        "create table a (id int);\n"
        "insert into a values ('uno\\'s;\n"
        "dos;\n"
        "tres', 2);\n"
        'update a set x = "CENTINELA;\n'
        'otra\\" linea";\n'
        "create table b (id int, nota text default 'x;y');\n"
    )
    resultado = SQL_DDL.parse(PurePosixPath("v.sql"), texto)
    assert [t["name"] for t in resultado.tables] == ["a", "b"]
    assert [t["source"]["line"] for t in resultado.tables] == [1, 7]
    assert resultado.warnings == [
        "v.sql:2: sentencia INSERT descartada sin leer sus valores",
        "v.sql:5: sentencia UPDATE descartada sin leer sus valores",
    ]
    assert "CENTINELA" not in " ".join(resultado.warnings)


def test_comentarios_con_comilla_y_dato_final_sin_punto_y_coma() -> None:
    texto = (
        "create table a (id int);\n"
        "-- comentario con 'comilla;\n"
        "/* otro ' ; */\n"
        "insert into a values ('it\\'s')"
    )
    resultado = SQL_DDL.parse(PurePosixPath("f.sql"), texto)
    assert [t["name"] for t in resultado.tables] == ["a"]
    assert resultado.warnings == ["f.sql:4: sentencia INSERT descartada sin leer sus valores"]


@pytest.mark.parametrize(
    "apertura",
    ["'sin cerrar;", '"sin cerrar;', "`sin cerrar;", "$$sin cerrar;", "$t$sin cerrar;"],
)
def test_dato_con_literal_sin_cerrar_no_recupera_el_ddl_posterior(apertura: str) -> None:
    from hefesto_data.importer.parsers.base import ParseFailure

    texto = (
        "create table a (id int);\n"
        f"insert into datos values ({apertura}\n"
        "CREATE TABLE x (id int);\n"
    )
    with pytest.raises(ParseFailure) as fallo:
        SQL_DDL.parse(PurePosixPath("m.sql"), texto)
    assert fallo.value.line == 2
    assert str(fallo.value) == "sentencia de datos con un literal sin cerrar"


def test_caso_original_del_hallazgo_es_parse_failure_y_no_fabrica_tablas() -> None:
    from hefesto_data.importer.parsers.base import ParseFailure

    texto = "INSERT INTO datos VALUES ('sin cerrar;\nCREATE TABLE buena (id int);"
    with pytest.raises(ParseFailure) as fallo:
        SQL_DDL.parse(PurePosixPath("d.sql"), texto)
    assert fallo.value.line == 1
    assert str(fallo.value) == "sentencia de datos con un literal sin cerrar"
    assert "buena" not in str(fallo.value)


@pytest.mark.parametrize(
    "texto,linea",
    [
        ("CREATE TABLE mala (n text DEFAULT 'sin cerrar);\nCREATE TABLE buena (id int);", 1),
        (
            "create table a (id int);\n"
            "create table b (n text default 'x;\n"
            "create table c (id int);",
            2,
        ),
        ("insert into a values (1);\ncreate table b (n text default $$x;\n", 2),
    ],
)
def test_ddl_malformado_sigue_siendo_parse_failure(texto: str, linea: int) -> None:
    from hefesto_data.importer.parsers.base import ParseFailure

    with pytest.raises(ParseFailure) as fallo:
        SQL_DDL.parse(PurePosixPath("m.sql"), texto)
    assert fallo.value.line == linea
    assert str(fallo.value) == "no se pudo tokenizar el SQL"
```

Qué fija cada uno: (a) un INSERT bien formado con `\'` y un `;` dentro del literal, que sqlglot (dialecto Postgres)
no tokeniza, y un DDL posterior: el DDL se recupera. (b) un INSERT y un UPDATE multilínea con `;` a fin de línea
dentro del literal (comillas simples y dobles con escape): no se cortan, y `b` se lee en su línea. (c) comentarios con
comilla y un dato final sin `;`. (d) un literal sin cerrar (`'`, `"`, backtick, `$$`, `$t$`) en una sentencia de datos
seguido de `CREATE TABLE x`: `ParseFailure` con la línea de la sentencia de datos y SIN tablas (no se recupera `x`:
ese texto puede ser parte del dato). (e) el caso original del hallazgo (`INSERT … ('sin cerrar;` + `CREATE TABLE
buena`) queda como `ParseFailure` por la misma razón: no se fabrica `buena` a partir de datos. (f) el DDL malformado
sigue fallando con el mensaje y la línea de siempre.

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-medios 2 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_sql_ddl.py'`

(Medido el 4-dic en la copia del scratchpad: sobre el código actual fallan los 9 tests de (a) a (e); los 3 de (f) pasan
y quedan como caracterización. Con la Fase B pasan todos y `tests/importer` completo sigue en verde.)

**Fase B: código.** En `data-py/src/hefesto_data/importer/parsers/sql_ddl.py`:

B1. Después de la línea `_TOKEN_ERROR_OFFSET = re.compile(r"from \d+:(\d+)$")`:

```python
# Recorre el SQL por lo que importa para delimitar sentencias: comentarios, literales cerrados
# ('…' y "…" con escape `\`, `…`, $tag$…$tag$), un `;` suelto o un inicio de literal/comentario
# sin cierre (grupo `abierta`). Los literales dobles (`''`) son dos literales seguidos.
_SCAN = re.compile(
    r"--[^\n]*"
    r"|/\*.*?\*/"
    r"|'[^'\\]*(?:\\.[^'\\]*)*'"
    r'|"[^"\\]*(?:\\.[^"\\]*)*"'
    r"|`[^`]*`"
    r"|(?<![\w$])(?:\$\$.*?\$\$|\$(?P<tag>[A-Za-z_]\w*)\$.*?\$(?P=tag)\$)"
    r"|(?P<fin>;)"
    r"|(?P<abierta>'|\"|`|/\*|(?<![\w$])\$(?:[A-Za-z_]\w*)?\$)",
    re.DOTALL,
)
_FIRST_WORD = re.compile(r"(?:\s+|--[^\n]*|/\*.*?\*/)*([A-Za-z]+)\b", re.DOTALL)
```

B2. Justo ANTES de `def _token_error_line(`:

```python
def _blank_data_statements(text: str, rel: PurePosixPath) -> tuple[str, list[str]]:
    """Vacía las sentencias de datos (INSERT, COPY, UPDATE, DELETE, MERGE) y conserva los saltos.

    Se usa solo cuando sqlglot no tokeniza el archivo entero. El recorrido sigue comillas,
    comentarios y `$tag$` a través de líneas: una sentencia termina en el primer `;` fuera de
    ellos, así que un `;` dentro de un literal no la corta. Si el archivo termina dentro de un
    literal sin cerrar que abrió una sentencia de datos, no se recupera nada posterior (ese
    texto podría ser parte del dato, no DDL): `ParseFailure` con la línea de esa sentencia.
    Si el literal sin cerrar es de otra sentencia, no hay nada que vaciar (avisos vacíos).
    """
    tramos: list[tuple[int, int, bool]] = []
    inicio = 0
    for hallazgo in _SCAN.finditer(text):
        if hallazgo.group("abierta"):
            tramos.append((inicio, len(text), True))
            inicio = len(text)
            break
        if hallazgo.group("fin"):
            tramos.append((inicio, hallazgo.end(), False))
            inicio = hallazgo.end()
    if inicio < len(text):
        tramos.append((inicio, len(text), False))
    trozos: list[str] = []
    avisos: list[str] = []
    cursor = 0
    visto = 0
    linea = 1
    for desde, hasta, sin_cerrar in tramos:
        primera = _FIRST_WORD.match(text, desde)
        if primera is None or primera.group(1).upper() not in _DATA_STATEMENTS:
            continue
        linea += text.count("\n", visto, primera.start(1))
        visto = primera.start(1)
        if sin_cerrar:
            raise ParseFailure(linea, "sentencia de datos con un literal sin cerrar")
        avisos.append(
            f"{rel}:{linea}: sentencia {primera.group(1).upper()} descartada sin leer sus valores"
        )
        trozos.append(text[cursor:desde])
        trozos.append("\n" * text.count("\n", desde, hasta))
        cursor = hasta
    trozos.append(text[cursor:])
    return "".join(trozos), avisos


```

B3. En `SqlDdlParser.parse`, reemplazar el bloque

```python
        with _sqlglot_silencioso():
            try:
                tokens = Dialect.get_or_raise(dialecto).tokenize(texto)
            except TokenError as error:
                raise ParseFailure(
                    _token_error_line(texto, error), "no se pudo tokenizar el SQL"
                ) from None
            for sentencia in _statements(tokens):
```

por

```python
        with _sqlglot_silencioso():
            tokenizador = Dialect.get_or_raise(dialecto)
            try:
                tokens = tokenizador.tokenize(texto)
            except TokenError as error:
                # sqlglot puede no entender un literal de datos válido (p. ej. `\'` en Postgres).
                # Se reintenta sin las sentencias de datos; si aun así no tokeniza, el error es
                # de otra sentencia (DDL incluido) y se informa la línea del error original.
                fallo = ParseFailure(_token_error_line(texto, error), "no se pudo tokenizar el SQL")
                sin_datos, avisos = _blank_data_statements(texto, rel)
                if not avisos:
                    raise fallo from None
                try:
                    tokens = tokenizador.tokenize(sin_datos)
                except TokenError:
                    raise fallo from None
                texto = sin_datos
                resultado.warnings.extend(avisos)
            for sentencia in _statements(tokens):
```

(el resto del método no cambia). Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer/parsers/sql_ddl.py tests/importer/test_importer_sql_ddl.py`
(con el código de arriba no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false commit -m "fix(import): un INSERT/UPDATE con literales que sqlglot no entiende ya no impide leer el DDL válido del .sql; un literal de datos sin cerrar falla sin fabricar tablas" --only -- data-py/src/hefesto_data/importer/parsers/sql_ddl.py data-py/tests/importer/test_importer_sql_ddl.py`

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-medios 2 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-medios 2 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-medios 2 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-medios 2 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-medios 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/parsers/sql_ddl.py data-py/tests/importer/test_importer_sql_ddl.py "'`
- `bash "$S/verificar.sh" i141-fix-medios 2 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- Un INSERT/UPDATE bien formado que sqlglot no tokeniza no impide leer el DDL siguiente: tabla extraída en su línea,
  un aviso por sentencia descartada y sin texto del dato en los avisos ni en stderr.
- Un literal sin cerrar dentro de una sentencia de datos es `ParseFailure` («sentencia de datos con un literal sin
  cerrar») con la línea de esa sentencia; no se recupera ningún DDL posterior (no se fabrican tablas desde datos).
- El DDL malformado sigue siendo `ParseFailure` («no se pudo tokenizar el SQL») con la línea de siempre, y los
  dorados de `tests/importer` no cambian.


## Tarea 3: una entidad con nombre reservado de PHP, o una entidad o un campo con nombre reservado de Python, se rechaza al emitir

**Rutas permitidas (y solo estas):**
- `generador/Importador/Emisor/Datos/Guardia.php`
- `generador/Importador/Emisor/FastApiModuleEmitter.php`
- `tests/Generador/Importador/Emisores/GuardiaReservadasTest.php` (nuevo)

**Fase A: test.** Crear `tests/Generador/Importador/Emisores/GuardiaReservadasTest.php` con exactamente esto:

```php
<?php

declare(strict_types=1);

use Generador\Consola\ErrorDeUso;
use Generador\Importador\Compilador;
use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\Datos\Guardia;
use Generador\Importador\Emisor\EmisoresDeDatos;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\FastApiModuleEmitter;
use Generador\Importador\Emisor\ModeloEloquentEmitter;
use Generador\Importador\Ir\ModuloIr;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

require_once __DIR__.'/ApoyoEmisores.php';

/** IR de una sola entidad con el nombre pedido: el ValidadorIr lo acepta (la regex del esquema lo admite). */
function guardiaIrConEntidad(string $nombre): ModuloIr
{
    return emisoresIrDe(emisoresIrBase([emisoresEntidad($nombre, 'cosas', [emisoresCampo('id', 'uuid', ['primary' => true])])]));
}

it('un nombre de entidad que es palabra reservada de PHP no se emite', function (string $nombre) {
    $ir = guardiaIrConEntidad($nombre);

    expect(fn () => (new ModeloEloquentEmitter)->emitir($ir))
        ->toThrow(ErrorDeEmision::class, 'entidad inválida: "'.$nombre.'" es una palabra reservada de PHP');
})->with([
    'Class', 'CLASS', 'ClAsS', 'Function', 'List', 'Array', 'Match', 'Enum', 'Readonly', 'Fn', 'Static', 'Self',
    'Parent', 'Int', 'Float', 'Bool', 'String', 'Void', 'Never', 'Null', 'True', 'False', 'Iterable', 'Object',
    'Mixed', 'Callable', 'Namespace', 'Trait', 'Interface', 'Abstract', 'Final', 'New', 'Print', 'Echo',
    'Resource', 'Numeric', 'Yield', 'Xor',
]);

it('Guardia::entidad rechaza la palabra reservada y deja pasar los nombres parecidos', function () {
    expect(fn () => Guardia::entidad('Match'))->toThrow(ErrorDeEmision::class, 'palabra reservada de PHP')
        ->and(Guardia::entidad('Clase'))->toBe('Clase')
        ->and(Guardia::entidad('Classes'))->toBe('Classes');
});

it('un nombre válido parecido a una reservada emite PHP que pasa php -l', function (string $nombre) {
    $archivos = EmisoresDeDatos::predeterminados()->emitir(guardiaIrConEntidad($nombre));
    $php = array_values(array_filter($archivos, fn (ArchivoEmitido $a) => str_ends_with($a->ruta, '.php')));

    expect($php)->not->toBe([])
        ->and(emisoresMapa($archivos)["app/Modulos/Pruebas/Models/{$nombre}.php"])->toContain("class {$nombre} extends Model");
    foreach ($php as $archivo) {
        expect(emisoresSintaxisValida($archivo))->toBeTrue("php -l falla en {$archivo->ruta}");
    }
})->with(['Clase', 'Lista', 'Classes', 'Matches', 'Objeto']);

it('cada palabra de la lista rompe de verdad una declaración de clase (salvo las reservadas blandas)', function () {
    /** @var list<string> $reservadas */
    $reservadas = (new ReflectionClassConstant(Guardia::class, 'RESERVADAS_PHP'))->getValue();
    $blandas = ['enum', 'resource', 'numeric'];

    expect($reservadas)->toContain(...['class', 'function', 'list', 'array', 'match', 'enum', 'readonly', 'fn', 'static', 'self', 'parent', 'int', 'float', 'bool', 'string', 'void', 'never', 'null', 'true', 'false', 'iterable', 'object', 'mixed']);
    foreach ($reservadas as $palabra) {
        expect($palabra)->toBe(strtolower($palabra));
        if (in_array($palabra, $blandas, true) || preg_match('/^[a-z]+$/D', $palabra) !== 1) {
            continue;
        }
        $tmp = (string) tempnam(sys_get_temp_dir(), 'reservada');
        file_put_contents($tmp, "<?php\n\nnamespace Prueba;\n\nclass ".ucfirst($palabra)." {}\n");
        $lint = new Process([PHP_BINARY, '-l', $tmp]);
        $lint->run();
        unlink($tmp);
        expect($lint->isSuccessful())->toBeFalse("PHP acepta una clase llamada {$palabra}: no es reservada");
    }
});

/**
 * Intérprete del proyecto (Python 3.12 de data-py, el que fija `requires-python`), igual que PuenteDataPy:
 * `uv run --project data-py --locked --extra importer`. En CI uv está instalado (ci.yml, «Instalar uv») y
 * `seOmitePorHerramientaAusente` no omite; en local se omite si falta uv.
 *
 * @param  list<string>  $argumentos
 */
function guardiaPython(array $argumentos): Process
{
    $proceso = new Process(['uv', 'run', '--project', base_path('data-py'), '--locked', '--extra', 'importer', '--quiet', 'python', '-I', ...$argumentos]);
    $proceso->run();

    return $proceso;
}

/** Compila con py_compile (sin dejar .pyc a la vista) y lista los campos anotados de cada clase. */
const GUARDIA_PY_CAMPOS = 'import ast,json,py_compile,sys,tempfile; d=tempfile.TemporaryDirectory(); py_compile.compile(sys.argv[1], cfile=d.name+"/m.pyc", doraise=True); arbol=ast.parse(open(sys.argv[1]).read()); print(json.dumps({c.name: [n.target.id for n in c.body if isinstance(n, ast.AnnAssign)] for c in arbol.body if isinstance(c, ast.ClassDef)}))';

/**
 * IR de una entidad con preset python-fastapi y un campo público por nombre pedido.
 *
 * @param  list<string>  $campos
 */
function guardiaIrPython(string $entidad, array $campos, bool $conPython = true): ModuloIr
{
    $ir = emisoresIrBase([emisoresEntidad($entidad, 'cosas', [
        emisoresCampo('id', 'uuid', ['primary' => true]),
        ...array_map(fn (string $campo): array => emisoresCampo($campo, 'string'), $campos),
    ])]);
    $ir['module']['requires_presets'] = $conPython ? ['python-fastapi'] : [];

    return emisoresIrDe($ir);
}

/** Corre GUARDIA_PY_CAMPOS sobre el models.py emitido: falla si no compila. */
function guardiaCamposPython(string $models): mixed
{
    $tmp = sys_get_temp_dir().'/guardia-python-'.bin2hex(random_bytes(6)).'.py';
    file_put_contents($tmp, $models);
    $proceso = guardiaPython(['-c', GUARDIA_PY_CAMPOS, $tmp]);
    unlink($tmp);
    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput());

    return json_decode($proceso->getOutput(), true, flags: JSON_THROW_ON_ERROR);
}

it('un campo o una entidad con nombre reservado de Python no se emite en models.py', function (string $entidad, string $campo, string $mensaje) {
    expect(fn () => (new FastApiModuleEmitter)->emitir(guardiaIrPython($entidad, [$campo])))
        ->toThrow(ErrorDeEmision::class, $mensaje);
})->with([
    'campo from' => ['Cosa', 'from', 'nombre de campo inválido: "from" es una palabra reservada de Python'],
    'campo class' => ['Cosa', 'class', 'nombre de campo inválido: "class" es una palabra reservada de Python'],
    'campo import' => ['Cosa', 'import', 'nombre de campo inválido: "import" es una palabra reservada de Python'],
    'campo lambda' => ['Cosa', 'lambda', 'nombre de campo inválido: "lambda" es una palabra reservada de Python'],
    'campo async' => ['Cosa', 'async', 'nombre de campo inválido: "async" es una palabra reservada de Python'],
    'campo nonlocal' => ['Cosa', 'nonlocal', 'nombre de campo inválido: "nonlocal" es una palabra reservada de Python'],
    'entidad None' => ['None', 'nombre', 'nombre de entidad inválido: "None" es una palabra reservada de Python'],
]);

it('en el compilador, una entidad None o un campo from se rechazan antes de escribir nada', function (string $entidad, string $campo) {
    $ir = guardiaIrPython($entidad, [$campo]);

    expect(fn () => (new Compilador)->emitirEnMemoria($ir))
        ->toThrow(ErrorDeUso::class, 'es una palabra reservada de Python');
})->with([['None', 'nombre'], ['Cosa', 'from']]);

it('sin preset de Python, campos from y class siguen emitiendo un módulo PHP válido', function () {
    $ir = guardiaIrPython('Cosa', ['from', 'class'], conPython: false);
    $archivos = EmisoresDeDatos::predeterminados()->emitir($ir);

    expect((new FastApiModuleEmitter)->emitir($ir))->toBe([])
        ->and(emisoresMapa($archivos)['app/Modulos/Pruebas/Models/Cosa.php'])->toContain("'from',")->toContain("'class',");
    foreach ($archivos as $archivo) {
        if (str_ends_with($archivo->ruta, '.php')) {
            expect(emisoresSintaxisValida($archivo))->toBeTrue("php -l falla en {$archivo->ruta}");
        }
    }
});

it('nombres parecidos a las reservadas de Python dan un models.py que compila y declara cada campo', function () {
    $campos = ['from_fecha', 'class_name', 'imports', 'lambda_valor', 'none', 'true', 'match', 'case', 'type'];
    $models = emisoresMapa((new FastApiModuleEmitter)->emitir(guardiaIrPython('Nada', $campos)))['data-py/pruebas/models.py'];

    expect(guardiaCamposPython($models))->toMatchArray(['Nada' => ['id', ...$campos]]);
})->skip(fn () => seOmitePorHerramientaAusente((new ExecutableFinder)->find('uv') === null ? 'uv' : null), 'falta uv (intérprete del proyecto)');

it('la lista de Python es exactamente keyword.kwlist del Python 3.12 del proyecto', function () {
    /** @var list<string> $reservadas */
    $reservadas = (new ReflectionClassConstant(Guardia::class, 'RESERVADAS_PYTHON'))->getValue();
    $python = guardiaPython(['-c', 'import json,keyword; print(json.dumps(keyword.kwlist))']);
    expect($python->getExitCode())->toBe(0, $python->getErrorOutput());

    expect($reservadas)->toBe(json_decode($python->getOutput(), true, flags: JSON_THROW_ON_ERROR));
})->skip(fn () => seOmitePorHerramientaAusente((new ExecutableFinder)->find('uv') === null ? 'uv' : null), 'falta uv (intérprete del proyecto)');
```

(Probado el 4-dic en una copia del repo con PHP 8.4 y el `python3` 3.14.4 del sistema, ANTES de pasar los tests al
intérprete del proyecto; la igualdad con `keyword.kwlist` se comprobó además con el Python 3.12.15 de `data-py`
(`True`; blandas `_`, `case`, `match`, `type`). Los tests con `uv` no se han vuelto a correr completos: los corre el
constructor. Contra el código actual fallan 50 y pasan 7
—los 5 nombres PHP parecidos, «sin preset de Python» y «nombres parecidos a las reservadas de Python», que quedan
como caracterización—; con la Fase B pasan los 57 y `pint --test` pasa. Las 84 palabras PHP no blandas fallan en
`php -l` en unos 3 s.)

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-medios 3 --rojo '~/bin/carga-segura i141-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/GuardiaReservadasTest.php'`

**Fase B: código.**

B1. En `generador/Importador/Emisor/Datos/Guardia.php`, después de `private const LARGO_MAXIMO = 63;` (con una línea en
blanco antes):

```php

    /**
     * Palabras que no pueden nombrar una clase PHP, en minúsculas (PHP las compara sin distinguir
     * mayúsculas): php.net «List of Keywords» y «Other reserved words» (incluidas las reservadas
     * blandas `resource` y `numeric`), más `enum`, `self` y `parent`.
     */
    private const RESERVADAS_PHP = [
        '__halt_compiler', 'abstract', 'and', 'array', 'as', 'bool', 'break', 'callable', 'case', 'catch',
        'class', 'clone', 'const', 'continue', 'declare', 'default', 'die', 'do', 'echo', 'else', 'elseif',
        'empty', 'enddeclare', 'endfor', 'endforeach', 'endif', 'endswitch', 'endwhile', 'enum', 'eval',
        'exit', 'extends', 'false', 'final', 'finally', 'float', 'fn', 'for', 'foreach', 'function',
        'global', 'goto', 'if', 'implements', 'include', 'include_once', 'instanceof', 'insteadof', 'int',
        'interface', 'isset', 'iterable', 'list', 'match', 'mixed', 'namespace', 'never', 'new', 'null',
        'numeric', 'object', 'or', 'parent', 'print', 'private', 'protected', 'public', 'readonly',
        'require', 'require_once', 'resource', 'return', 'self', 'static', 'string', 'switch', 'throw',
        'trait', 'true', 'try', 'unset', 'use', 'var', 'void', 'while', 'xor', 'yield',
    ];

    /**
     * Palabras clave de Python (`keyword.kwlist`), con sus mayúsculas: Python sí las distingue. Las
     * blandas (`match`, `case`, `type`, `_`) son identificadores válidos y no van.
     */
    private const RESERVADAS_PYTHON = [
        'False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue',
        'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in',
        'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield',
    ];
```

B2. En el mismo archivo, reemplazar el método `entidad` completo por estos dos métodos:

```php
    /** Nombre de entidad: es el nombre de la clase del modelo, así que no puede ser palabra reservada de PHP. */
    public static function entidad(mixed $v): string
    {
        $nombre = self::calza($v, '/^[A-Z][A-Za-z0-9]{0,63}$/D', 'entidad');
        if (in_array(strtolower($nombre), self::RESERVADAS_PHP, true)) {
            throw new ErrorDeEmision('entidad inválida: '.json_encode($nombre).' es una palabra reservada de PHP');
        }

        return $nombre;
    }

    /**
     * Nombre que el emisor de Python escribe como identificador (clase o atributo de un modelo
     * Pydantic): no puede ser palabra clave de Python. `$que` es `entidad` o `campo`.
     */
    public static function nombrePython(string $nombre, string $que): string
    {
        if (in_array($nombre, self::RESERVADAS_PYTHON, true)) {
            throw new ErrorDeEmision("nombre de {$que} inválido: ".json_encode($nombre).' es una palabra reservada de Python');
        }

        return $nombre;
    }
```

B3. En `generador/Importador/Emisor/FastApiModuleEmitter.php`, exactamente estos tres cambios (si algún bloque «antes»
no aparece literal, escribe bloqueo.md con el archivo y el bloque, y PARA):

```diff
--- a/generador/Importador/Emisor/FastApiModuleEmitter.php
+++ b/generador/Importador/Emisor/FastApiModuleEmitter.php
@@ -4,6 +4,7 @@
 
 namespace Generador\Importador\Emisor;
 
+use Generador\Importador\Emisor\Datos\Guardia;
 use Generador\Importador\Ir\ModuloIr;
 
 /**
@@ -42,7 +43,7 @@
         $clases = [];
 
         foreach ($ir->entidades() as $entidad) {
-            $nombre = ReglasUi::texto($entidad, 'name');
+            $nombre = Guardia::nombrePython(ReglasUi::texto($entidad, 'name'), 'entidad');
             Nombres::snake($nombre);
             $lineas = [
                 "class {$nombre}(BaseModel):",
@@ -55,7 +56,8 @@
                 if (($campo['nullable'] ?? false) === true) {
                     $tipo .= ' | None';
                 }
-                $lineas[] = '    '.ReglasUi::identificador(ReglasUi::texto($campo, 'name')).": {$tipo}";
+                $campoPython = Guardia::nombrePython(ReglasUi::identificador(ReglasUi::texto($campo, 'name')), 'campo');
+                $lineas[] = "    {$campoPython}: {$tipo}";
             }
 
             $clases[] = implode("\n", $lineas);
```

B4. `vendor/bin/pint --dirty --format agent` (no debe cambiar nada si se copió tal cual).

**Commit:**
`git -c core.fsmonitor=false add -- tests/Generador/Importador/Emisores/GuardiaReservadasTest.php`
y después
`git -c core.fsmonitor=false commit -m "fix(import): una entidad con nombre reservado de PHP (Class, List, Match…) o una entidad o un campo con nombre reservado de Python (None, from, class, lambda…) se rechaza al emitir en vez de generar código que no compila o pierde el campo" --only -- generador/Importador/Emisor/Datos/Guardia.php generador/Importador/Emisor/FastApiModuleEmitter.php tests/Generador/Importador/Emisores/GuardiaReservadasTest.php`

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-medios 3 '~/bin/carga-segura i141-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores'`
- `bash "$S/verificar.sh" i141-fix-medios 3 'vendor/bin/pint --test generador/Importador/Emisor/Datos/Guardia.php generador/Importador/Emisor/FastApiModuleEmitter.php tests/Generador/Importador/Emisores/GuardiaReservadasTest.php'`
- `bash "$S/verificar.sh" i141-fix-medios 3 '~/bin/carga-segura i141-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash "$S/verificar.sh" i141-fix-medios 3 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/Datos/Guardia.php generador/Importador/Emisor/FastApiModuleEmitter.php tests/Generador/Importador/Emisores/GuardiaReservadasTest.php "'`
- `bash "$S/verificar.sh" i141-fix-medios 3 '! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|ignoreErrors)"'`

**Criterios de aceptación**
- Una entidad `Class` (o cualquier palabra de la lista PHP, sin importar mayúsculas) termina en `ErrorDeEmision` con
  `entidad inválida: "Class" es una palabra reservada de PHP`; con `Compilador` eso sale como `ErrorDeUso` antes de
  escribir nada.
- Con preset `python-fastapi` o `polars`, un campo público `from`, `class`, `import`, `lambda` (o cualquier palabra
  de `keyword.kwlist`) termina en `nombre de campo inválido: "from" es una palabra reservada de Python`, y una
  entidad `None` en `nombre de entidad inválido: "None" es una palabra reservada de Python`; con `Compilador`, como
  `ErrorDeUso` antes de escribir nada. Sin esos presets, los mismos campos emiten PHP válido.
- Un nombre válido parecido (`Clase`, `Lista`, `Classes`, `Matches`, `Objeto`) emite PHP que pasa `php -l` en todos
  los archivos de `EmisoresDeDatos`; campos `from_fecha`, `class_name`, `imports`, `lambda_valor`, `none`, `true`,
  `match`, `case` y `type` dan un `models.py` que pasa `py_compile` y declara los nueve.
- `RESERVADAS_PYTHON` es idéntica a `keyword.kwlist` del Python 3.12 del proyecto (`uv run --project data-py`).

## Verificación final (después de las tres tareas)

- `bash "$S/verificar.sh" i141-fix-medios final 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-medios final '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-medios final 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-medios final '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q'`
- `bash "$S/verificar.sh" i141-fix-medios final '~/bin/carga-segura i141-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash "$S/verificar.sh" i141-fix-medios final 'vendor/bin/pint --test generador/Importador/Ir/ValidadorIr.php generador/Importador/Emisor/Datos/Guardia.php generador/Importador/Emisor/FastApiModuleEmitter.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/Importador/Emisores/GuardiaReservadasTest.php'`
- `bash "$S/verificar.sh" i141-fix-medios final '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador'`
- `bash "$S/verificar.sh" i141-fix-medios final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" i141-fix-medios final 'universal-pattern-detector --with-semgrep .'`
- `bash "$S/verificar.sh" i141-fix-medios final 'test "$(git rev-list --count HEAD~3..HEAD)" = 3 && test "$(git log --format=%s -1 HEAD~2)" = "fix(import): la validación de fórmulas del IR exige la gramática y la aridad de CompiladorDeRegla, en Python y en ValidadorIr" && test "$(git log --format=%s -1 HEAD~1)" = "fix(import): un INSERT/UPDATE con literales que sqlglot no entiende ya no impide leer el DDL válido del .sql; un literal de datos sin cerrar falla sin fabricar tablas" && test "$(git log --format=%s -1 HEAD)" = "fix(import): una entidad con nombre reservado de PHP (Class, List, Match…) o una entidad o un campo con nombre reservado de Python (None, from, class, lambda…) se rechaza al emitir en vez de generar código que no compila o pierde el campo"'`
- `bash "$S/verificar.sh" i141-fix-medios final 'test "$(git diff --name-only HEAD~3 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/parsers/sql_ddl.py data-py/tests/importer/test_importer_ir_validation.py data-py/tests/importer/test_importer_overlay.py data-py/tests/importer/test_importer_sql_ddl.py generador/Importador/Emisor/Datos/Guardia.php generador/Importador/Emisor/FastApiModuleEmitter.php generador/Importador/Ir/ValidadorIr.php tests/Generador/Importador/Emisores/GuardiaReservadasTest.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/fixtures/ir/esperados.json tests/Generador/fixtures/ir/invalidos/regla_expresion_anidamiento.json tests/Generador/fixtures/ir/invalidos/regla_expresion_aridad.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_final.json tests/Generador/fixtures/ir/invalidos/regla_expresion_operador_inicial.json tests/Generador/fixtures/ir/invalidos/regla_expresion_sobrante.json tests/Generador/fixtures/ir/invalidos/regla_expresion_vacia.json "'`

Si un verde falla, se corrige dentro de las rutas permitidas de esa tarea y se ENMIENDA el commit de esa tarea
(`git -c core.fsmonitor=false commit --amend --no-edit --only -- <las rutas de la tarea>`, solo mientras ese commit sea
HEAD y no esté publicado; nunca `reset`), de modo que al final haya exactamente tres commits. Si el commit con el fallo
ya no es HEAD, bloqueo.md y PARA. Después se repite su verde y la verificación final. Al terminar,
`bash /home/cesar/Dev/scripts/sesion soltar .`.

**Criterios de aceptación globales**
- Exactamente tres commits (uno por tarea) sobre la base real anotada en el Paso 0 (`HEAD~3` al final), con los asuntos
  y la unión de rutas fijados por las dos últimas verificaciones finales, y cada uno con exactamente las rutas de su
  tarea (verde de rutas de cada tarea).
- `verificacion.txt` tiene los 4 rojos con `exit` distinto de 0 (rojo=1) y todos los verdes, de tarea y `final`, con
  `exit=0`.

## Final remoto (lo corre el arquitecto después del push a `feature/scaffold-import-fixture-r2`)

`gh pr checks 141 -R Hefesto-spa/hefesto-scaffold` tiene que salir con código 0, y
`gh pr checks 141 -R Hefesto-spa/hefesto-scaffold --json name,bucket` tiene que tener en `bucket: pass` (no
`skipping` ni `cancel`) cada uno de estos 9 jobs, comprobados por nombre: "Pint + Pest", "Tests, tipos y seguridad
del motor de datos", "Secretos (gitleaks)", "Proyecto generado (mariadb, stan + test)", "Proyecto generado
(postgres, stan + test)", "Proyecto generado con los tres flags, de punta a punta", "Paridad Rust/Wasm, Python y
PHP", "Política de workflows" y "Trivy (vulnerabilidades)". Además, `headRefOid` del PR
(`gh pr view 141 -R Hefesto-spa/hefesto-scaffold --json headRefOid`) tiene que ser igual a `git rev-parse HEAD`
local. Si la API responde 403 o el resultado viene vacío, no cuenta como verde: se vuelve a consultar cada 5 min.

## Fuera de alcance

- `CompiladorDeRegla.php` y `overlay.py`: no cambian. El compilador ya era la referencia, y el overlay hereda el
  arreglo a través de `expression_problem`.
- Que el sintetizador evite nombres reservados (una tabla `lists`/`matches`/`parents` sale como `List`/`Match`/
  `Parent` y ahora falla al emitir con un error claro). Si se quiere un renombre automático, es otro plan.
- Escapar las palabras reservadas de Python con `Field(alias=…)` en vez de rechazarlas, y los nombres de campo que
  compilan pero chocan en tiempo de ejecución con atributos de `BaseModel` (`model_config`, `model_dump`, `json`,
  `copy`…): no rompen `py_compile` y son otro hallazgo.
- Recuperar DDL después de un literal de datos sin cerrar: descartado a propósito (fabricaría tablas desde datos).
  Tampoco se detecta el caso en que sqlglot tokeniza «bien» un dato mal emparejado y el DDL vecino se pierde sin error
  (pasa igual hoy); y el escape `\'` del recorrido propio se aplica siempre (un `'C:\'` válido en Postgres estándar
  falla cerrado en vez de recuperarse). Otro plan, si hace falta.
- Actualizar la spec `docs/superpowers/specs/2026-11-26-scaffold-import-design.md` con la gramática.
- Los otros hallazgos de los mismos informes (credenciales en `security_tagger.py`, ocultar PII en
  `ModeloEloquentEmitter`, FK compuesta por tenant): son de otros planes.

PLAN_LISTO
