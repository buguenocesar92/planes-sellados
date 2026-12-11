# Plan: import-endurecimiento (endurecimiento de `scaffold import` / `scaffold module`)

Repo `hefesto-scaffold` (Hefesto). Parte de `feature/scaffold-import` en `8b19ff4`. Todas las rutas son relativas
a la raíz del repo. Cada tarea deja su propio test en verde y se commitea sola. Nada de push, despliegue ni CI:
todo se verifica en local.

Todo el código y todos los tests de este plan se construyeron y corrieron antes en una copia desechable del árbol
de `8b19ff4` (rojo con el código original, verde con el cambio): son para pegar tal cual.

## Diagnóstico

Verificado contra el código de `8b19ff4`. Cada punto dice qué se reprodujo.

**1. Los errores de esquema de data-py repiten valores de lo que validan (confirmado).**
- `data-py/src/hefesto_data/importer/ir_validation.py:82` arma cada error con `str(e.message)`, el mensaje de
  `jsonschema`, que cita el valor: con un resumen que lleva `CENTINELA-12.345.678-9` salen
  `'CENTINELA-…' is not one of ['sql', …]` (enum), `['CENTINELA-…'] is not of type 'string', …` (type) y
  `Additional properties are not allowed ('CENTINELA-…' was unexpected)`.
- `synthesizer.py:418-422` mete esa lista en `IrValidationError("resumen_invalido", …, errors)` y
  `api.py:106-107` la devuelve entera en el 422 (`error.errores[].mensaje`). **La fuga está en la API.**
  `validate_ir` (`ir_validation.py:241-245`, usado tras el overlay en `overlay.py:274`) tiene la misma fuga con
  `ir_invalido`.
- La CLI no fuga hoy: `cli.py:327-337` solo imprime `code` y `message`, y el mensaje de `resumen_invalido` es fijo
  (`synthesizer.py:421`). PHP tampoco: `PuenteDataPy.php:123-128` solo copia `code` y `message`. Se dejan tests que
  lo fijan (hoy pasan; son candado de regresión, no rojo).
- La **ruta** también puede llevar texto de la instancia: `_pointer` (`ir_validation.py:75-76`) copia las claves, y
  en el resumen `enums` admite claves libres (`schemas/ir/resumen-estructural-v1.schema.json`, `enums` con
  `additionalProperties`): `{"enums": {"CENTINELA": [7]}}` da la ruta `/enums/CENTINELA/0`. Lo mismo
  `summary.py:100` (`primero.json_path`) y `api.py:88` (`loc` de pydantic: una clave extra de la petición sale como
  `/CENTINELA`). `api.py:89` usa `e["msg"]` de pydantic; con `include_input=False` no cita el valor, pero se pasa
  a texto fijo para que la regla sea una sola.
- Salida: ruta JSON Pointer donde toda clave que el esquema no declara sale como `*`, palabra clave del esquema y
  texto fijo. Una propiedad requerida ausente se nombra en la ruta (`/tables`), igual que hace el PHP
  (`ValidadorIr.php:257`): el nombre sale del esquema, no de la instancia.

**2. `compiled_pattern` confunde `\\$` con `\$` (confirmado).** `ir_validation.py:51` mira solo si el patrón termina
en `\$`. El patrón `^a\\$` (barra literal + ancla) termina en `\$`, así que no se convierte a `\Z` y
`compiled_pattern(r"^a\\$").search("a\\\n")` calza: el ancla vuelve a aceptar un salto de línea final. Ningún
esquema usa hoy ese patrón. Arreglo: contar las barras que preceden al `$`; número par ⇒ es el ancla.

**3. Ramas del tokenizador sin fixture (confirmado).** `ValidadorIr.php:683` (función sin `(`) y `:690` (input
usado como función) y sus gemelas `ir_validation.py:105` y `:110` no tienen fixture en
`tests/Generador/fixtures/ir/invalidos/`: `regla_expresion_funcion.json` (`exec(peso_kg)`) cae en la rama de
`:687` («identificador no está en inputs»). Los mensajes de las tres ramas son idénticos en PHP y Python.

**4. `PuenteDataPy::escanear()` está muerto (confirmado).** `generador/Importador/PuenteDataPy.php:41-51`; sus
únicos usos son `tests/Generador/Importador/OrigenYPuenteTest.php:157` y `:178`. `ComandoImport.php:164` usa
`escanearJson()`. De paso: `sintetizar()` (`PuenteDataPy.php:96-98`) acepta un `ir` que no es objeto
(`"ir":[1]` devuelve `ir_json` `[1]`), a diferencia de `escanearJson()` (`:63`), que exige objeto. No es explotable
(el PHP revalida el IR en `ComandoImport.php:177`), pero se iguala.

**5. Hallazgos de seguridad nuevos, demostrados con test.**

- **5a. Inyección de secuencias de terminal desde un IR o un módulo (CWE-150).** `module verify` existe para
  revisar un módulo ajeno, e imprime texto del módulo sin neutralizar: `ComandoModule.php:153`
  (`ruta`/`mensaje` de cada error), `:78` y `ComandoImport.php:66` (mensaje de `ErrorDeIr`, armado en
  `ErrorDeIr.php:17-20`), `ComandoModule.php:103` (`module.name`, cadena libre de 1-120 caracteres en
  `schemas/ir/modulo-ir-v1.schema.json`, en la tabla de `module list`) y `ComandoImport.php:80` (avisos de
  data-py, que nombran tablas y columnas del origen). El texto ajeno entra por la clave de una propiedad extra
  (`ValidadorIr.php:269` pone la clave en la ruta), por el nombre de un archivo del módulo
  (`VerificadorDeModulo.php:257-267`) y por `module.name`. Reproducido: un `modulo.ir.json` con la clave
  `"x\n\e[2K\r\e[32m✔\e[0m veterinaria: módulo íntegro\e]0;PWN\a"` hace que `scaffold module verify` escriba en
  la terminal un salto de línea, borre la línea del error, pinte un «✔ veterinaria: módulo íntegro» verde y cambie
  el título de la ventana. La salida sigue siendo 1, pero quien revisa a ojo ve un ✔.
- **5b. `--json` deja de ser JSON o se altera.** (i) `ValidadorIr.php:672` añade al mensaje
  `substr($expresion, $posicion, 10)`: 10 **bytes** de la fórmula. Con `"expression": "#12345678é"` el corte parte la
  «é», el mensaje queda en UTF-8 inválido y `ComandoModule.php:450` (`JSON_THROW_ON_ERROR`) lanza
  `JsonException: Malformed UTF-8 characters`, que nadie atrapa: `module verify --json` muere con el volcado de
  Symfony en vez del sobre. Un nombre de archivo con bytes inválidos en el módulo hace lo mismo. (ii) El JSON se
  escribe con `writeln()` sin `OUTPUT_RAW` (`ComandoModule.php:96,148,422-425`, `ComandoImport.php:72`), así que el
  formateador de Symfony interpreta las `<etiquetas>` que haya dentro de las cadenas: un `module.name`
  `"Clínica <info>veterinaria</info>"` sale de `import --dry-run --json` como `"Clínica veterinaria"`.
- **5c. Un número fuera de rango tumba `import --desde-ir`.** `json_decode` convierte `1e400` en `INF`;
  `ValidadorIr.php:330` lo acepta como `number`; el default llega al emisor y
  `Compilador.php:65` (`json_encode` con `JSON_THROW_ON_ERROR`) lanza `JsonException: Inf and NaN cannot be JSON
  encoded`, que `ComandoImport.php:64` no atrapa: salida 7 y volcado en vez de `✘ …` con salida 1. En Python,
  `json.loads` acepta además los literales `NaN` e `Infinity`, y `jsonschema` los da por `number`. Arreglo en los dos
  validadores: un número no finito no es `number` (código `esquema`), con fixture compartido en el corpus.
- **5d. Un origen hostil amplifica o tumba `import-scan` (data-py).**
  - *Amplificación por enums.* `summary.py:33` copia la lista de valores del enum en **cada** columna que lo usa, y
    nada acota el total. Un `.sql` de 23 KB (un enum de 1.500 valores usado en 1.500 columnas) produce 2,25 millones
    de valores y 18,9 MB de resumen (808×) en 39 s; el costo se cuadruplica al duplicar la entrada, y el tope por
    defecto de `--max-bytes` es 2 MB por archivo. Lo mismo desde Django (`choices=Estado.choices`).
  - *Una entrada ilegible aborta todo el escaneo con `internal`.* `scanner.py:67` (`entry.is_dir()` sobre un ciclo
    de enlaces `l2.sql ↔ l3.sql`, que git puede traer: `OSError ELOOP`), `scanner.py:80` (`os.scandir` de un
    directorio sin permiso: `PermissionError`) y un nombre de archivo no UTF-8 o un literal `'\ud800'` en un
    `models.py`, que dejan un sustituto suelto en el resumen y hacen fallar el `print` de `cli.py:313`
    (`UnicodeEncodeError`).
  - *`import-scan` emite `Infinity`.* `sql_ddl.py:210`, `parsers/_lexer.py:200` y `python_orm.py:87` convierten
    `DEFAULT 1e999` en `inf`; `validate_resumen` lo deja pasar y el sobre sale con `Infinity`, que no es JSON:
    `PuenteDataPy` responde «no devolvió un sobre JSON» sin decir por qué.
  - *Un resumen válido da 500 en la API.* `synthesizer.py:213` acepta como tabla puente una tabla cuya FK apunta a
    otra tabla puente (`_is_pivot`, `:201-209`, admite `id` + dos FK); `:239` busca esa otra en `entity_of` y lanza
    `KeyError`. La API responde 500 `internal` a un cuerpo autenticado y válido contra el esquema.

**Revisado y descartado (sin test que lo demuestre, o ya defendido):**
- *Inyección en el código emitido.* Fuzz con 12 cargas (`'; system('id'); //`, `*/ … /*`, `?> <?php`, saltos de
  línea, `"""` de Python, `${…}`, U+2028) en las tres cadenas libres del IR (`module.name`, `source.file`,
  `default` de `string`/`text` en claro): 0 errores de `token_get_all(…, TOKEN_PARSE)` en el PHP emitido, 0
  apariciones de la carga fuera de un literal, y `ast.parse` limpio en el Python emitido. Defensa:
  `var_export` (`Emisor/ReglasUi.php:33-35`, `MigracionPortableEmitter.php:194-199`,
  `ModeloEloquentEmitter.php:392`) y `json_encode` (`FastApiModuleEmitter.php:287`); los nombres pasan por los
  patrones del esquema y `Emisor/Datos/Esquema.php:355-373` rechaza defaults de tipo incompatible.
- *Rutas.* `Compilador.php:48,84`, `VerificadorDeModulo.php:30,172`, `DirectorioDeModulos.php:13,31` y
  `ComandoModule.php:226-238,362-375` cierran `..`, rutas absolutas y destinos fuera del proyecto.
- *Symlinks.* `VerificadorDeModulo.php:46,70,95,228,258`, `Compilador.php:189` y `ComandoModule.php:120,364` los
  tratan como error y no los siguen; `OrigenDeImportacion.php:86` clona con `core.symlinks=false`.
- *TOCTOU en `module add`.* `ComandoModule.php:195` verifica el módulo y `:200` y `:251` lo vuelven a leer del
  disco. Hace falta otro proceso escribiendo en `presets/modulos` del propio scaffold entre los dos pasos; no hay
  test determinista. Salida para otro carril: copiar los bytes de `Compilador::emitirEnMemoria()` (los mismos
  que `diferencias()` ya compara) en vez de releer.
- *TOCTOU en `Compilador::escribirAtomico`.* Directorio temporal con nombre aleatorio y `rename` atómico
  (`Compilador.php:127-160`). Con `--reemplazar` hay una ventana sin módulo entre los dos `rename`
  (`:151-154`): es disponibilidad local, no seguridad.
- *DoS por tamaño en PHP.* `ModuloIr.php:17` lee el IR sin tope; el archivo lo elige quien corre el comando y
  `memory_limit` corta. La profundidad la acota `json_decode` (512) y las fórmulas el esquema (`maxLength: 500`).
- *`stderr` de git y de `uv` en los mensajes* (`OrigenDeImportacion.php:95-96`, `PuenteDataPy.php:134-139`):
  recortado a 500 caracteres; con la Tarea 4 pasa además por `TextoDeTerminal` antes de imprimirse.
- *Costo cuadrático en parsers y en `_plegar_indices`* (`summary.py:40-43`, `prisma.py:81-82`,
  `php_laravel.py:231`, `ts_orm.py:298`): medido (5,7-8,3 s con archivos de 320-420 KB hechos a propósito; lineal
  con un `set`/`dict`). Queda fuera: el único test posible es un umbral de tiempo, frágil en un equipo cargado, y el
  daño está acotado por `--max-bytes`, `--max-files` y el `timeout` de 600 s de `PuenteDataPy.php:25`. Anotado para
  otro carril junto con un tope de bytes totales del escaneo.
- *Escáner de data-py.* Enlace a archivo o directorio de fuera, a `/dev/zero` o a `.env`: `scanner.py:66-76`.
  FIFO: `is_file()` falso. TOCTOU de `--max-bytes`: `read(max_bytes + 1)` y el chequeo de `scanner.py:99-109`.
  Anidamiento profundo (100.000+ niveles): `RecursionError`/`SyntaxError` atrapados en `scanner.py:164-170`.
  Regex del lexer: medidas lineales.
- *API de data-py.* Bearer en tiempo constante (`api.py:65`), 401/413/422 correctos con `Content-Length` negativo,
  cuerpo mayor a 2 MiB y JSON profundo. Sin salto de autenticación.
- *Menores, sin tarea:* un JSON de 200.000 niveles en `--resumen`/`--overlay` da `internal` en vez de
  `resumen_ilegible` (`cli.py:223` no atrapa `RecursionError`); `ast.parse` escribe `SyntaxWarning` en stderr con
  `--json` (`python_orm.py:60`). Ninguno fuga datos ni rompe el sobre.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son correcciones puntuales sobre funciones que ya existen: dos
  funciones puras nuevas en `ir_validation.py`, una clase estática de dos métodos (`TextoDeTerminal`) y el borrado
  de un método muerto. No hay tres variantes de nada: los cuatro sitios que imprimen texto ajeno llaman a la misma
  función; envolver el `OutputInterface` en un Decorator obligaría a tocar todos los comandos de la consola, que
  queda fuera de alcance.

## Tarea 1: data-py — los errores de esquema no repiten valores

**Archivos**
- Modificar: `data-py/src/hefesto_data/importer/ir_validation.py`, `data-py/src/hefesto_data/importer/summary.py`,
  `data-py/src/hefesto_data/importer/api.py`.
- Crear: `data-py/tests/importer/test_importer_sin_valores.py`.
- Modificar: `data-py/tests/importer/test_importer_summary.py` (una línea) y `data-py/README.md` (una nota).

**Contrato**

`ir_validation.py` (sigue importándose sin el extra `importer`: nada de `jsonschema` a nivel de módulo):
- Import nuevo: `from collections.abc import Iterable, Iterator`.
- Constantes, debajo de `ValidationIssue`:
  `RULE_MESSAGE = "no cumple la regla {keyword} del esquema"` y `MISSING_MESSAGE = "falta la propiedad requerida"`.
- `_pattern_keyword`: el `ValidationError` pasa a `ValidationError("no cumple el patrón")` (el texto ya no se usa).
- `_pointer` se **reemplaza** por `declared_names`, `safe_pointer` e `_issues`, y `schema_errors` queda así
  (pegar tal cual donde hoy están `_pointer` y `schema_errors`):

```python
def declared_names(schema: object) -> frozenset[str]:
    """Nombres de propiedad que declara el esquema: los únicos textos que una ruta puede nombrar."""
    names: set[str] = set()
    pending: list[object] = [schema]
    while pending:
        node = pending.pop()
        if isinstance(node, dict):
            properties = node.get("properties")
            if isinstance(properties, dict):
                names.update(str(name) for name in properties)
            pending.extend(node.values())
        elif isinstance(node, list):
            pending.extend(node)
    return frozenset(names)


def safe_pointer(parts: Iterable[object], declared: frozenset[str]) -> str:
    """JSON Pointer sin texto de la instancia: una clave que el esquema no declara sale como `*`."""
    pointer = ""
    for part in parts:
        if isinstance(part, int):
            pointer += f"/{part}"
        elif str(part) in declared:
            pointer += "/" + str(part).replace("~", "~0").replace("/", "~1")
        else:
            pointer += "/*"
    return pointer


def _issues(error: Any, declared: frozenset[str]) -> Iterator[tuple[str, str]]:
    """(ruta, mensaje) de un error de jsonschema: palabra clave y texto fijo, nunca el valor."""
    path = safe_pointer(error.absolute_path, declared)
    keyword = str(error.validator)
    if keyword == "required" and isinstance(error.instance, dict):
        for name in error.validator_value:
            if name not in error.instance:
                yield f"{path}/{safe_pointer([name], declared)[1:]}", MISSING_MESSAGE
        return
    yield path, RULE_MESSAGE.format(keyword=keyword)


def schema_errors(document: object, schema_name: str) -> list[ValidationIssue]:
    validator = _validator(str(schemas_dir()), schema_name)
    declared = declared_names(validator.schema)
    found = {issue for e in validator.iter_errors(document) for issue in _issues(e, declared)}
    return [
        {"codigo": "esquema", "ruta": ruta, "mensaje": mensaje} for ruta, mensaje in sorted(found)
    ]
```

`summary.py`:
- Import nuevo: `from hefesto_data.importer.ir_validation import declared_names, safe_pointer`.
- En `validate_resumen`, el mensaje pasa a (misma forma, ruta segura en vez de `json_path`):

```python
        raise PipelineError(
            "resumen_invalido",
            "el resumen no cumple el esquema: "
            f"{safe_pointer(primero.absolute_path, declared_names(esquema))} ({primero.validator})",
        )
```

`api.py`:
- Import: `from hefesto_data.importer.ir_validation import IrValidationError, safe_pointer`.
- Constante debajo de `MAX_BODY_BYTES`: `REQUEST_MESSAGE = "no cumple la regla {rule} de la petición"`.
- El bloque `except ValidationError` arma los errores así:

```python
            declared = frozenset(ExtractRequest.model_fields)
            errors = [
                {
                    "codigo": "peticion",
                    "ruta": safe_pointer(e["loc"], declared) or "/",
                    "mensaje": REQUEST_MESSAGE.format(rule=e["type"]),
                }
                for e in error.errors(include_input=False, include_url=False)
            ]
```

`data-py/tests/importer/test_importer_summary.py:75`: la aserción
`assert "$.tables[0].columns[0].length" in error.value.message` pasa a
`assert "/tables/0/columns/0/length" in error.value.message`. Nada más de ese archivo cambia.

`data-py/README.md`: al final de la viñeta **Errores** de la sección del importador (`README.md:263-268`, la que
lista `resumen_invalido`, `resumen_ilegible`, …) añadir una frase: «Los errores de esquema (`errores` en el 422 de
la API) traen `ruta` (JSON Pointer; una clave que el esquema no declara sale como `*`) y un `mensaje` fijo con la
palabra clave del esquema: nunca el valor.» No quitar nada del README (`test_readme_importer.py` busca sus
cadenas).

**Test** — `data-py/tests/importer/test_importer_sin_valores.py` (completo):

```python
"""Ningún error del importador repite valores de lo que valida: ruta, palabra clave y texto fijo."""

import json
import re
import subprocess
import sys
from pathlib import Path
from typing import Any

import pytest
from fastapi.testclient import TestClient
from importer_resumenes import veterinaria

from hefesto_data.errors import PipelineError
from hefesto_data.importer.api import create_app
from hefesto_data.importer.ir_validation import (
    IrValidationError,
    declared_names,
    ir_errors,
    safe_pointer,
    schema_errors,
)
from hefesto_data.importer.summary import validate_resumen
from hefesto_data.importer.synthesizer import synthesize

CENTINELA = "CENTINELA-12.345.678-9"
TOKEN = "token-de-prueba-123"
URL = "/importer/v1/extract-ir"
RESUMEN = "resumen-estructural-v1.schema.json"
MENSAJE_FIJO = re.compile(
    r"\A(no cumple la regla [A-Za-z]+ del esquema|falta la propiedad requerida)\Z"
)
CORPUS = Path(__file__).resolve().parents[3] / "tests" / "Generador" / "fixtures" / "ir"
CLI = "import sys; from hefesto_data.cli import main; sys.exit(main())"


def _resumen_con_centinela() -> dict[str, Any]:
    """Resumen inválido con el centinela en cada sitio donde jsonschema citaría el valor."""
    malo = veterinaria()
    malo["source_stack"] = CENTINELA  # enum
    malo["enums"] = {CENTINELA: [7]}  # clave libre con un elemento inválido
    malo["warnings"] = [CENTINELA, 7]
    tabla = malo["tables"][0]
    tabla[CENTINELA] = 1  # additionalProperties
    tabla["columns"][0]["default"] = [CENTINELA]  # type
    tabla["columns"][0]["length"] = {CENTINELA: 1}  # type
    tabla["foreign_keys"] = [
        {"columns": [], "ref_table": "", "ref_columns": ["id"], "on_delete": CENTINELA}
    ]
    return malo


def test_los_errores_de_esquema_solo_traen_ruta_palabra_clave_y_texto_fijo() -> None:
    errores = schema_errors(_resumen_con_centinela(), RESUMEN)
    assert CENTINELA not in json.dumps(errores, ensure_ascii=False)
    assert all(MENSAJE_FIJO.match(e["mensaje"]) for e in errores), errores
    assert {(e["ruta"], e["mensaje"]) for e in errores} == {
        ("/enums/*/0", "no cumple la regla type del esquema"),
        ("/source_stack", "no cumple la regla enum del esquema"),
        ("/tables/0", "no cumple la regla additionalProperties del esquema"),
        ("/tables/0/columns/0/default", "no cumple la regla type del esquema"),
        ("/tables/0/columns/0/length", "no cumple la regla type del esquema"),
        ("/tables/0/foreign_keys/0/columns", "no cumple la regla minItems del esquema"),
        ("/tables/0/foreign_keys/0/on_delete", "no cumple la regla enum del esquema"),
        ("/tables/0/foreign_keys/0/ref_table", "no cumple la regla minLength del esquema"),
        ("/warnings/1", "no cumple la regla type del esquema"),
    }


def test_una_propiedad_requerida_ausente_se_nombra_en_la_ruta() -> None:
    malo = veterinaria()
    del malo["tables"]
    del malo["warnings"]
    assert schema_errors(malo, RESUMEN) == [
        {"codigo": "esquema", "ruta": "/tables", "mensaje": "falta la propiedad requerida"},
        {"codigo": "esquema", "ruta": "/warnings", "mensaje": "falta la propiedad requerida"},
    ]


def test_safe_pointer_solo_nombra_lo_que_declara_el_esquema() -> None:
    declarados = declared_names({"properties": {"a/b": {"properties": {"c~d": {}}}, "e": {}}})
    assert declarados == frozenset({"a/b", "c~d", "e"})
    assert safe_pointer(["a/b", 3, "c~d", CENTINELA, "e"], declarados) == "/a~1b/3/c~0d/*/e"
    assert safe_pointer([], declarados) == ""


def test_synthesize_no_repite_valores_del_resumen() -> None:
    with pytest.raises(IrValidationError) as capturado:
        synthesize(_resumen_con_centinela(), slug="vet")
    error = capturado.value
    assert error.code == "resumen_invalido"
    assert error.errors != []
    assert CENTINELA not in str(error) + error.message + json.dumps(error.errors)


def test_los_errores_de_esquema_del_ir_tampoco_repiten_valores() -> None:
    ir = json.loads((CORPUS / "validos" / "minimo.json").read_text(encoding="utf-8"))
    ir["entities"][0]["fields"][0]["type"] = CENTINELA
    ir["entities"][0]["name"] = CENTINELA
    ir["entities"][0][CENTINELA] = CENTINELA
    errores = ir_errors(ir)
    assert {e["codigo"] for e in errores} == {"esquema"}
    assert CENTINELA not in json.dumps(errores, ensure_ascii=False)
    assert all(MENSAJE_FIJO.match(e["mensaje"]) for e in errores), errores


def test_validate_resumen_no_nombra_una_clave_que_el_esquema_no_declara() -> None:
    malo = veterinaria()
    malo["enums"] = {CENTINELA: [7]}
    with pytest.raises(PipelineError) as capturado:
        validate_resumen(malo)
    assert capturado.value.code == "resumen_invalido"
    assert capturado.value.message == "el resumen no cumple el esquema: /enums/*/0 (type)"


@pytest.fixture
def cliente(monkeypatch: pytest.MonkeyPatch) -> TestClient:
    monkeypatch.setenv("HEFESTO_IMPORTER_TOKEN", TOKEN)
    monkeypatch.delenv("HEFESTO_IMPORTER_LLM", raising=False)
    return TestClient(create_app())


def test_la_api_responde_422_sin_el_centinela(cliente: TestClient) -> None:
    respuesta = cliente.post(
        URL,
        json={"resumen": _resumen_con_centinela(), "slug": "vet"},
        headers={"Authorization": f"Bearer {TOKEN}"},
    )
    assert respuesta.status_code == 422
    error = respuesta.json()["error"]
    assert error["code"] == "resumen_invalido"
    assert len(error["errores"]) == 9
    assert CENTINELA not in respuesta.text


@pytest.mark.parametrize(
    "extra,ruta,regla",
    [
        ({CENTINELA: 1}, "/*", "extra_forbidden"),
        ({"slug": [CENTINELA]}, "/slug", "string_type"),
        ({"llm": CENTINELA}, "/llm", "bool_type"),
        ({"resumen": CENTINELA}, "/resumen", "dict_type"),
    ],
)
def test_la_peticion_invalida_no_repite_claves_ni_valores(
    cliente: TestClient, extra: dict[str, Any], ruta: str, regla: str
) -> None:
    cuerpo = {"resumen": veterinaria(), "slug": "vet", **extra}
    respuesta = cliente.post(URL, json=cuerpo, headers={"Authorization": f"Bearer {TOKEN}"})
    assert respuesta.status_code == 422
    assert CENTINELA not in respuesta.text
    assert respuesta.json()["error"]["errores"] == [
        {
            "codigo": "peticion",
            "ruta": ruta,
            "mensaje": f"no cumple la regla {regla} de la petición",
        }
    ]


def test_json_roto_no_repite_el_cuerpo(cliente: TestClient) -> None:
    respuesta = cliente.post(
        URL,
        content=('{"slug": "' + CENTINELA + '", ').encode(),
        headers={"Authorization": f"Bearer {TOKEN}", "Content-Type": "application/json"},
    )
    assert respuesta.status_code == 422
    assert CENTINELA not in respuesta.text
    assert respuesta.json()["error"]["errores"] == [
        {
            "codigo": "peticion",
            "ruta": "/",
            "mensaje": "no cumple la regla json_invalid de la petición",
        }
    ]


@pytest.mark.parametrize("modo", [["--json"], []])
def test_la_cli_no_repite_el_centinela_en_stdout_ni_stderr(tmp_path: Path, modo: list[str]) -> None:
    ruta = tmp_path / "resumen.json"
    ruta.write_text(json.dumps(_resumen_con_centinela()), encoding="utf-8")
    proceso = subprocess.run(
        [sys.executable, "-c", CLI, *modo, "import-ir", "--resumen", str(ruta), "--slug", "vet"],
        capture_output=True,
        text=True,
        check=False,
    )
    assert proceso.returncode == 1
    assert CENTINELA not in proceso.stdout + proceso.stderr
    assert "resumen" in proceso.stdout + proceso.stderr
    if modo:
        assert json.loads(proceso.stdout)["error"]["code"] == "resumen_invalido"
```

**Verificación** (desde la raíz del repo; registrar con `verificar.sh import-endurecimiento 1 …`)
1. Rojo, antes de tocar `src/`:
   `cd data-py && uv run --locked --extra importer pytest -q tests/importer/test_importer_sin_valores.py`
   → falla en la colección: `ImportError: cannot import name 'declared_names'`.
2. Verde: el mismo comando → `14 passed`.
3. `cd data-py && uv run --locked --extra importer pytest -q` → todo verde (el único cambio en tests que ya existían
   es la línea 75 de `test_importer_summary.py`).
4. `cd data-py && uv run --locked --extra importer ruff check . && uv run --locked --extra importer ruff format --check . && uv run --locked --extra importer mypy && uv run --locked --extra importer bandit -q -r src`
   → `All checks passed!`, `… files already formatted`, `Success: no issues found`, salida 0.

**Criterios de aceptación**
- Ningún `mensaje` de `schema_errors` sale de `jsonschema`: solo `RULE_MESSAGE` o `MISSING_MESSAGE`.
- El centinela no aparece en la respuesta 422 de la API (ni en `resumen_invalido` ni en `peticion_invalida`), ni en
  stdout/stderr de `hefesto-data import-ir` (con y sin `--json`), ni en `IrValidationError`.
- `ir_validation` se sigue importando sin el extra (lo cubre `test_el_importador_se_importa_sin_el_extra_y_la_cli_lo_dice`).

## Tarea 2: paridad del validador — ancla `\\$`, ramas del tokenizador y números no finitos

**Archivos**
- Modificar: `data-py/src/hefesto_data/importer/ir_validation.py`, `generador/Importador/Ir/ValidadorIr.php`.
- Crear: `tests/Generador/fixtures/ir/invalidos/regla_expresion_funcion_sin_parentesis.json`,
  `tests/Generador/fixtures/ir/invalidos/regla_expresion_input_como_funcion.json`,
  `tests/Generador/fixtures/ir/invalidos/default_infinito.json`.
- Modificar: `tests/Generador/fixtures/ir/esperados.json`,
  `data-py/tests/importer/test_importer_ir_validation.py`, `tests/Generador/Importador/ValidadorIrTest.php`,
  `tests/Generador/Importador/ComandoImportTest.php`.

**Fixtures** — cada uno es `validos/veterinaria.json` con UNA línea distinta. Crearlos con estos comandos (desde
`tests/Generador/fixtures/ir`) y comprobar con `diff` que solo cambia esa línea:

```bash
sed 's|"expression": "round(peso_kg \* dosis_mg_por_kg, 2)"|"expression": "round + peso_kg"|' validos/veterinaria.json > invalidos/regla_expresion_funcion_sin_parentesis.json
sed 's|"expression": "round(peso_kg \* dosis_mg_por_kg, 2)"|"expression": "peso_kg(2)"|' validos/veterinaria.json > invalidos/regla_expresion_input_como_funcion.json
sed '193s|"precision": 6,|"precision": 6,\n          "default": 1e400,|' validos/veterinaria.json > invalidos/default_infinito.json
```

(`diff validos/veterinaria.json invalidos/default_infinito.json` debe dar solo `193a194` /
`>           "default": 1e400,`: el default queda en el campo `peso_kg`, `/entities/1/fields/3`.)

`esperados.json` gana tres entradas, en orden alfabético de clave:
`"default_infinito.json": "esquema"` (entre `"decimal_sin_precision.json"` y `"dos_primarias.json"`),
`"regla_expresion_funcion_sin_parentesis.json": "regla_expresion"` (después de `"regla_expresion_funcion.json"`) y
`"regla_expresion_input_como_funcion.json": "regla_expresion"` (después de `"regla_expresion_identificador.json"`).
Los tests del corpus de PHP y de Python los recogen solos (`ValidadorIrTest.php` «rechaza cada IR inválido…»,
`test_rechaza_cada_invalido_con_su_codigo`, `test_el_corpus_tiene_un_esperado_por_cada_invalido`).

**Contrato**

`ir_validation.py`:
- `import math` (entre `import json` e `import os`).
- `compiled_pattern` queda así:

```python
@cache
def compiled_pattern(pattern: str) -> re.Pattern[str]:
    """Patrón del esquema con la semántica de ValidadorIr: `\\d` solo ASCII y `$` final como `\\Z`
    (en `re`, `$` acepta un salto de línea final)."""
    if pattern.endswith("$"):
        cuerpo = pattern[:-1]
        barras = len(cuerpo) - len(cuerpo.rstrip("\\"))
        if barras % 2 == 0:  # número par de barras: el `$` no está escapado, es el ancla
            pattern = cuerpo + r"\Z"
    return re.compile(pattern, re.ASCII)
```

- `_validator` queda así (un número no finito no es `number`, ni en el IR ni en el resumen):

```python
@cache
def _validator(directory: str, name: str) -> Any:
    # Import diferido: jsonschema viene en el extra `importer`.
    from jsonschema import Draft202012Validator, validators

    def finite_number(checker: Any, instance: object) -> bool:
        # json.loads acepta 1e400, NaN e Infinity; ningún número del contrato puede serlo.
        return Draft202012Validator.TYPE_CHECKER.is_type(instance, "number") and (
            not isinstance(instance, float) or math.isfinite(instance)
        )

    strict = validators.extend(
        Draft202012Validator,
        {"pattern": _pattern_keyword},
        type_checker=Draft202012Validator.TYPE_CHECKER.redefine("number", finite_number),
    )
    schema = json.loads((Path(directory) / name).read_text(encoding="utf-8"))
    return strict(schema)
```

`ValidadorIr.php:330`, en `tieneTipo()`:
`'number' => is_int($valor) || (is_float($valor) && is_finite($valor)),`

**Tests**

Añadir al final de `data-py/tests/importer/test_importer_ir_validation.py` (los imports que usa —`json`, `pytest`,
`compiled_pattern`, `ir_errors`, `schema_errors`, `_leer`, `CORPUS`— ya están en el archivo):

```python
@pytest.mark.parametrize(
    "patron,texto,calza",
    [
        (r"^a\\$", "a\\", True),  # barra escapada + ancla: el `$` es el ancla
        (r"^a\\$", "a\\\n", False),  # ...y como ancla no acepta un salto de línea final
        (r"^a\\$", "a\\$", False),
        (r"^a\$", "a$", True),  # una barra: `$` literal
        (r"^a\$", "a", False),
        (r"^a\\\$", "a\\$", True),  # tres barras: barra literal + `$` literal
        (r"^a\\\$", "a\\", False),
        (r"^a\\\\$", "a\\\\", True),  # cuatro barras: dos barras literales + ancla
        (r"^a\\\\$", "a\\\\\n", False),
        (r"^a$", "a\n", False),
    ],
)
def test_compiled_pattern_distingue_el_ancla_de_un_dolar_escapado(
    patron: str, texto: str, calza: bool
) -> None:
    assert (compiled_pattern(patron).search(texto) is not None) is calza

@pytest.mark.parametrize(
    "archivo,mensaje",
    [
        ("regla_expresion_funcion_sin_parentesis.json", "la función round debe ir seguida de ("),
        ("regla_expresion_input_como_funcion.json", "peso_kg no es una función"),
        (
            "regla_expresion_funcion.json",
            "el identificador exec no está en inputs ni es una función permitida",
        ),
    ],
)
def test_cada_rama_del_tokenizador_tiene_su_fixture_en_el_corpus(
    archivo: str, mensaje: str
) -> None:
    assert ir_errors(_leer(CORPUS / "invalidos" / archivo)) == [
        {"codigo": "regla_expresion", "ruta": "/business_rules/0/expression", "mensaje": mensaje}
    ]


def test_un_numero_fuera_de_rango_no_es_number() -> None:
    # json.loads convierte 1e400 en inf; PHP lo decodifica como INF: ninguno lo acepta.
    assert ir_errors(_leer(CORPUS / "invalidos" / "default_infinito.json")) == [
        {
            "codigo": "esquema",
            "ruta": "/entities/1/fields/3/default",
            "mensaje": "no cumple la regla type del esquema",
        }
    ]


@pytest.mark.parametrize("literal", ["NaN", "Infinity", "-Infinity", "1e400"])
def test_el_resumen_no_acepta_numeros_no_finitos(literal: str) -> None:
    resumen = json.loads(
        '{"resumen_version": "1", "source_stack": "sql", "files_scanned": 1, "enums": {},'
        ' "warnings": [], "tables": [{"name": "t", "source": {"file": "a.sql", "line": 1},'
        ' "foreign_keys": [], "rls_enabled": false, "rls_policies": [], "indexes": [],'
        ' "columns": [{"name": "c", "raw_type": "numeric", "nullable": false, "primary": true,'
        ' "unique": false, "enum_values": null, "length": null, "precision": null, "scale": null,'
        f' "default": {literal}}}]}}]}}'
    )
    assert schema_errors(resumen, "resumen-estructural-v1.schema.json") == [
        {
            "codigo": "esquema",
            "ruta": "/tables/0/columns/0/default",
            "mensaje": "no cumple la regla type del esquema",
        }
    ]
```

Añadir al final de `tests/Generador/Importador/ValidadorIrTest.php`:

```php
it('cada rama del tokenizador de fórmulas tiene su fixture en el corpus', function (string $archivo, string $mensaje) {
    $errores = ValidadorIr::delScaffold(base_path())->erroresDeJson((string) file_get_contents(base_path("tests/Generador/fixtures/ir/invalidos/{$archivo}")));

    expect($errores)->toBe([['codigo' => 'regla_expresion', 'ruta' => '/business_rules/0/expression', 'mensaje' => $mensaje]]);
})->with([
    'función sin paréntesis' => ['regla_expresion_funcion_sin_parentesis.json', 'la función round debe ir seguida de ('],
    'input usado como función' => ['regla_expresion_input_como_funcion.json', 'peso_kg no es una función'],
    'identificador fuera de inputs' => ['regla_expresion_funcion.json', 'el identificador exec no está en inputs ni es una función permitida'],
]);

it('un número fuera de rango (1e400 se decodifica como INF) no es number', function () {
    $errores = ValidadorIr::delScaffold(base_path())->erroresDeJson((string) file_get_contents(base_path('tests/Generador/fixtures/ir/invalidos/default_infinito.json')));

    expect($errores)->toBe([['codigo' => 'esquema', 'ruta' => '/entities/1/fields/3/default', 'mensaje' => 'debe ser de tipo "string"|"number"|"boolean"|"null"']]);
});
```

En `tests/Generador/Importador/ComandoImportTest.php`, dataset de «los errores van a stderr con salida 1 y no
escriben nada», añadir antes de `'dry-run y solo-ir'`:

```php
    'número fuera de rango en el IR' => [['--desde-ir='.dirname(__DIR__, 3).'/tests/Generador/fixtures/ir/invalidos/default_infinito.json', '--json']],
```

**Verificación** (`verificar.sh import-endurecimiento 2 …`)
1. Rojo, con los fixtures y los tests ya escritos y sin tocar `ir_validation.py` ni `ValidadorIr.php`:
   `cd data-py && uv run --locked --extra importer pytest -q tests/importer/test_importer_ir_validation.py`
   → fallan `test_compiled_pattern_distingue_el_ancla_de_un_dolar_escapado` (caso `^a\\$` con salto final),
   `test_un_numero_fuera_de_rango_no_es_number`, `test_el_resumen_no_acepta_numeros_no_finitos` y
   `test_rechaza_cada_invalido_con_su_codigo[default_infinito.json-esquema]`.
2. Rojo PHP:
   `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/ValidadorIrTest.php tests/Generador/Importador/ComandoImportTest.php`
   → fallan «un número fuera de rango…», el caso `default_infinito.json` del corpus y el caso «número fuera de
   rango en el IR» (hoy sale 7 con `Inf and NaN cannot be JSON encoded`).
3. Verde: los dos comandos anteriores sin fallos. Los dos fixtures del tokenizador pasan desde que existen: son
   cobertura de ramas que ya funcionaban; lo que se comprueba es el mensaje exacto de cada rama.
4. `cd data-py && uv run --locked --extra importer ruff check . && uv run --locked --extra importer ruff format --check . && uv run --locked --extra importer mypy`
   y `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → sin hallazgos.

**Criterios de aceptación**
- `compiled_pattern(r"^a\\$")` no acepta `"a\\\n"`; `compiled_pattern(r"^a\$")` sigue tratando el `$` como literal.
- Los tres fixtures nuevos dan el mismo código en PHP y en Python, y los dos del tokenizador el mismo mensaje.
- `scaffold import --desde-ir=<IR con 1e400>` sale 1 con `✘ … [esquema]` en stderr y no escribe nada.

## Tarea 3: `PuenteDataPy` — fuera `escanear()`, tests sobre el método vivo

**Archivos**
- Modificar: `generador/Importador/PuenteDataPy.php`, `tests/Generador/Importador/OrigenYPuenteTest.php`.

**Contrato**
- Borrar `escanear()` completo (docblock incluido, `PuenteDataPy.php:38-51`). Quedan `delScaffold()`,
  `escanearJson(string $origen): string` y `sintetizar(...)` con sus firmas actuales.
- En `sintetizar()`, después de calcular `$ir` (hoy `PuenteDataPy.php:97`) y antes del `json_encode`:

```php
            if (! is_object($ir)) {
                throw self::sinSobre($resultado);
            }
```

**Tests** — en `tests/Generador/Importador/OrigenYPuenteTest.php`:
- Añadir a los `use`: `use Symfony\Component\Process\ExecutableFinder;`.
- Reemplazar los tres últimos tests del archivo (desde `it('el puente corre uv run con argumentos en arreglo y
  devuelve resumen e IR'` hasta el final) por este bloque. No se pierde cobertura: lo que probaba `escanear()`
  (orden de `uv run`, `ok:false`, salida que no es sobre, sobre sin `resumen`) queda sobre `escanearJson()`, y se
  suma `sintetizar()`, que no tenía tests de error. `seOmitePorHerramientaAusente()` ya existe en `tests/Pest.php`.

```php
it('el puente corre uv run con argumentos en arreglo y devuelve resumen e IR', function () {
    $ejecutor = new EjecutorFalsoDeImportacion(fn (array $orden): ResultadoDeProceso => in_array('import-scan', $orden, true)
        ? new ResultadoDeProceso(0, '{"command":"import-scan","data":{"resumen":{"resumen_version":"1"}},"error":null,"ok":true}'."\n", '')
        : new ResultadoDeProceso(0, '{"command":"import-ir","data":{"ir":{"ir_version":"1","relations":{}},"warnings":["w1"]},"error":null,"ok":true}', ''));
    $puente = new PuenteDataPy('/raiz', $ejecutor, 'uv');

    expect($puente->escanearJson('/origen'))->toBe('{"resumen_version":"1"}')
        ->and($puente->sintetizar('/tmp/r.json', 'veterinaria', 'Veterinaria', '1.2.0', true))->toBe(['ir_json' => '{"ir_version":"1","relations":{}}', 'warnings' => ['w1']])
        ->and($puente->sintetizar('/tmp/r.json', 'veterinaria', null, null, false))->toBe(['ir_json' => '{"ir_version":"1","relations":{}}', 'warnings' => ['w1']]);

    $base = ['uv', 'run', '--project', '/raiz/data-py', '--locked', '--extra', 'importer', '--quiet', 'hefesto-data', '--json'];
    expect($ejecutor->llamadas[0]['orden'])->toBe([...$base, 'import-scan', '/origen'])
        ->and($ejecutor->llamadas[1]['orden'])->toBe([...$base, 'import-ir', '--resumen', '/tmp/r.json', '--slug', 'veterinaria', '--name', 'Veterinaria', '--version', '1.2.0', '--llm'])
        ->and($ejecutor->llamadas[2]['orden'])->toBe([...$base, 'import-ir', '--resumen', '/tmp/r.json', '--slug', 'veterinaria'])
        ->and($ejecutor->llamadas[0]['cwd'])->toBe('/raiz')
        ->and($ejecutor->llamadas[0]['entorno'])->toBe([])
        ->and($ejecutor->llamadas[0]['timeout'])->toBe(600.0);
});

it('el puente devuelve el resumen como JSON sin convertir un {} vacío en []', function () {
    $ejecutor = new EjecutorFalsoDeImportacion(fn (): ResultadoDeProceso => new ResultadoDeProceso(0, '{"command":"import-scan","data":{"resumen":{"enums":{},"tables":[],"ñ":"a/b"}},"error":null,"ok":true}', ''));
    $puente = new PuenteDataPy('/raiz', $ejecutor, 'uv');

    expect($puente->escanearJson('/origen'))->toBe('{"enums":{},"tables":[],"ñ":"a/b"}');
});

it('el puente traduce ok:false y salidas que no son sobre a ErrorDeUso, al escanear y al sintetizar', function (string $stdout, int $codigo, string $mensaje) {
    $puente = new PuenteDataPy('/raiz', new EjecutorFalsoDeImportacion(fn (): ResultadoDeProceso => new ResultadoDeProceso($codigo, $stdout, 'Traceback: algo')), 'uv');

    expect(fn () => $puente->escanearJson('/origen'))->toThrow(ErrorDeUso::class, $mensaje)
        ->and(fn () => $puente->sintetizar('/tmp/r.json', 'vet', null, null, false))->toThrow(ErrorDeUso::class, $mensaje);
})->with([
    'ok false' => ['{"command":"import-scan","data":null,"error":{"code":"origen_invalido","message":"no es un directorio"},"ok":false}', 1, 'hefesto-data import-scan: origen_invalido: no es un directorio'],
    'ok false sin detalle' => ['{"ok":false}', 1, 'hefesto-data ?: ?: '],
    'no json' => ['Traceback (most recent call last)', 1, 'no devolvió un sobre JSON (salida 1): Traceback: algo'],
    'json sin ok' => ['{"command":"import-scan","data":{"resumen":{},"ir":{}}}', 0, 'no devolvió un sobre JSON'],
    'sin datos' => ['{"command":"import-scan","data":{},"error":null,"ok":true}', 0, 'no devolvió un sobre JSON'],
    'data nulo' => ['{"command":"import-scan","data":null,"error":null,"ok":true}', 0, 'no devolvió un sobre JSON'],
    'resumen e ir que no son objeto' => ['{"command":"import-scan","data":{"resumen":"x","ir":"x"},"error":null,"ok":true}', 0, 'no devolvió un sobre JSON'],
    'resumen e ir como arreglo' => ['{"command":"import-scan","data":{"resumen":[],"ir":[1]},"error":null,"ok":true}', 0, 'no devolvió un sobre JSON'],
]);

it('el detalle de un fallo sin sobre se recorta a 500 caracteres', function () {
    $puente = new PuenteDataPy('/raiz', new EjecutorFalsoDeImportacion(fn (): ResultadoDeProceso => new ResultadoDeProceso(2, '', str_repeat('é', 600))), 'uv');

    expect(fn () => $puente->escanearJson('/origen'))->toThrow(function (ErrorDeUso $e) {
        expect($e->getMessage())->toBe('hefesto-data no devolvió un sobre JSON (salida 2): '.str_repeat('é', 500));
    });
});

it('PuenteDataPy ya no tiene escanear(): el resumen solo viaja como JSON', function () {
    expect(method_exists(PuenteDataPy::class, 'escanear'))->toBeFalse()
        ->and(method_exists(PuenteDataPy::class, 'escanearJson'))->toBeTrue();
});

it('un resumen inválido llega a PHP sin sus valores (data-py real)', function () {
    $centinela = 'CENTINELA-12.345.678-9';
    $archivo = (string) tempnam(sys_get_temp_dir(), 'resumen-centinela-');
    file_put_contents($archivo, json_encode([
        'resumen_version' => '1', 'source_stack' => $centinela, 'files_scanned' => 0, 'tables' => [],
        'enums' => [$centinela => [7]], 'warnings' => [$centinela, 7], $centinela => $centinela,
    ], JSON_THROW_ON_ERROR));

    try {
        expect(fn () => PuenteDataPy::delScaffold(base_path())->sintetizar($archivo, 'vet', null, null, false))->toThrow(function (ErrorDeUso $e) use ($centinela) {
            expect($e->getMessage())->toBe('hefesto-data import-ir: resumen_invalido: el resumen estructural no cumple su esquema')
                ->and($e->getMessage())->not->toContain($centinela);
        });
    } finally {
        unlink($archivo);
    }
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('uv') === null ? 'uv' : null), 'el puente real necesita uv');
```

**Verificación** (`verificar.sh import-endurecimiento 3 …`)
1. Rojo, con el test nuevo y sin tocar `PuenteDataPy.php`:
   `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/OrigenYPuenteTest.php`
   → fallan «PuenteDataPy ya no tiene escanear()…» y el caso «resumen e ir como arreglo» de «el puente traduce
   ok:false…» (`Exception "Generador\Consola\ErrorDeUso" not thrown`).
2. Verde: el mismo comando sin fallos. El test «un resumen inválido llega a PHP sin sus valores (data-py real)»
   usa `uv` de verdad (tarda unos segundos; se omite solo si no hay `uv`) y pasa antes y después: es el candado
   de que PHP nunca recibe valores del resumen.
3. `grep -rn -- "->escanear(" generador tests` → sin resultados (salida 1 de `grep`).
4. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`;
   `./vendor/bin/pint --test generador/Importador tests/Generador/Importador` → `passed`.

**Criterios de aceptación**
- `PuenteDataPy` no tiene `escanear()`; nada en `generador/` ni en `tests/` lo llama.
- `tests/Generador/Importador/ComandoImportTest.php` («importa una fixture real pasando por data-py») sigue verde.

## Tarea 4: la consola no deja pasar texto ajeno a la terminal ni rompe `--json`

**Archivos**
- Crear: `generador/Consola/TextoDeTerminal.php`, `tests/Generador/Importador/SalidaDeConsolaSeguraTest.php`.
- Modificar: `generador/Consola/ComandoModule.php`, `generador/Consola/ComandoImport.php`,
  `generador/Importador/Ir/ErrorDeIr.php`, `generador/Importador/Ir/ValidadorIr.php`,
  `tests/Generador/Importador/ValidadorIrTest.php`.

**Contrato**

`generador/Consola/TextoDeTerminal.php` (completo):

```php
<?php

declare(strict_types=1);

namespace Generador\Consola;

/**
 * Texto que el generador no controla (claves y fórmulas de un IR, nombres de archivo de un
 * módulo, avisos de data-py, stderr de git) hecho visible e inofensivo para una terminal: UTF-8
 * válido y sin caracteres de control ni de dirección —un `ESC` reescribe la pantalla de quien
 * revisa—. No toca las etiquetas del formateador de Symfony: quien lo pase a `writeln()` le
 * aplica además `OutputFormatter::escape()`. Es idempotente.
 */
final class TextoDeTerminal
{
    /** C0 salvo `\n`, DEL, C1, marcas y controles bidi, separadores de línea y de párrafo. */
    private const string CONTROL = '/[\x00-\x09\x0B-\x1F\x7F\x{80}-\x{9F}\x{200E}\x{200F}\x{2028}-\x{202E}\x{2066}-\x{2069}]/u';

    /** Una sola línea: el salto de línea también sale escapado. */
    public static function linea(string $texto): string
    {
        return str_replace("\n", '\u{000A}', self::parrafo($texto));
    }

    /** Conserva `\n`: para mensajes de varias líneas que arma el propio generador. */
    public static function parrafo(string $texto): string
    {
        return (string) preg_replace_callback(
            self::CONTROL,
            static fn (array $m): string => sprintf('\u{%04X}', mb_ord($m[0], 'UTF-8')),
            mb_scrub($texto, 'UTF-8'),
        );
    }
}
```

`generador/Importador/Ir/ErrorDeIr.php`: `use Generador\Consola\TextoDeTerminal;` y el mensaje se arma con una
línea visible por error (`$errores` no cambia: la salida JSON lleva los textos tal cual). El docblock de la clase
lo dice:

```php
/**
 * Un IR que no cumple el contrato: lleva TODOS los errores encontrados, no solo el primero.
 * El mensaje trae una línea por error, ya sin caracteres de control (el IR es texto ajeno);
 * `$errores` conserva los textos tal cual, para la salida JSON.
 */
```
```php
            static fn (array $error): string => TextoDeTerminal::linea("{$error['ruta']}: {$error['mensaje']} [{$error['codigo']}]"),
```

`generador/Importador/Ir/ValidadorIr.php:672`: el mensaje deja de citar la fórmula (igual que el de Python,
`ir_validation.py:96`):
`return 'carácter no permitido en la posición '.$posicion;`

`generador/Consola/ComandoModule.php` (`use Symfony\Component\Console\Formatter\OutputFormatter;`):
- `:78` → `$err->writeln('<error>✘ '.OutputFormatter::escape(TextoDeTerminal::parrafo($e->getMessage())).'</error>');`
- Los tres `writeln(self::json([...]))` (`:96`, `:148`, `:422-425`) llevan `OutputInterface::OUTPUT_RAW` como
  segundo argumento: `$output->writeln(self::json([...]), OutputInterface::OUTPUT_RAW);`
- `:103` → en la fila de la tabla, `$modulo['slug']` pasa a `self::celda($modulo['slug'])` y `$modulo['name'] ?? '—'`
  a `self::celda($modulo['name'] ?? '—')`. El resto de la fila no cambia.
- `:153` → `$output->writeln('<error>✘</error> '.self::celda("{$error['ruta']}: {$error['mensaje']} [{$error['codigo']}]"));`
- `:197` → en el `array_map`, `"{$e['codigo']} {$e['ruta']}"` pasa a `"{$e['codigo']} ".TextoDeTerminal::linea($e['ruta'])`.
- `json()` (`:450`) suma `JSON_INVALID_UTF8_SUBSTITUTE` a sus flags (antes de `JSON_THROW_ON_ERROR`).
- Método nuevo, antes de `json()`:

```php
    /** Texto ajeno (IR, nombres de archivo) en una línea de la consola. */
    private static function celda(string $texto): string
    {
        return OutputFormatter::escape(TextoDeTerminal::linea($texto));
    }
```

`generador/Consola/ComandoImport.php` (`use Symfony\Component\Console\Formatter\OutputFormatter;`):
- `:66` → igual que `ComandoModule.php:78`.
- `:72` → `$output->writeln(json_encode($resultado, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_INVALID_UTF8_SUBSTITUTE | JSON_THROW_ON_ERROR), OutputInterface::OUTPUT_RAW);`
- `:80` → `$output->writeln('<comment>'.OutputFormatter::escape(TextoDeTerminal::linea($aviso)).'</comment>');`

`TextoDeTerminal` vive en el mismo espacio de nombres que los dos comandos (`Generador\Consola`): no hace falta
`use` en ellos.

**Tests**

`tests/Generador/Importador/SalidaDeConsolaSeguraTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Consola\TextoDeTerminal;
use Generador\Importador\Compilador;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Symfony\Component\Console\Formatter\OutputFormatter;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

// Un IR, un módulo de presets/modulos o un aviso de data-py son texto ajeno: lo que de ellos
// llegue a la terminal no puede reescribirla (ESC, CR, BEL) ni romper la salida --json.

function scaffoldDeSalidaSegura(string $modulos, string ...$args): Process
{
    $proceso = new Process([PHP_BINARY, base_path('bin/scaffold'), ...$args], base_path(), ['SCAFFOLD_MODULOS_DIR' => $modulos]);
    $proceso->run();

    return $proceso;
}

/** Salto de línea, borrado de línea, un «✔ módulo íntegro» falso en verde, etiqueta de Symfony y título de ventana. */
function textoHostilDeTerminal(): string
{
    return "x\n\e[2K\r\e[32m✔\e[0m <info>veterinaria: módulo íntegro</info>\e]0;PWN\x07";
}

/**
 * @return array<string, mixed>
 */
function irVeterinariaDeSalidaSegura(): array
{
    return json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json')), true, flags: JSON_THROW_ON_ERROR);
}

/**
 * @param  array<string, mixed>  $ir
 */
function escribirIrDeSalidaSegura(string $modulos, string $slug, array $ir): string
{
    mkdir("{$modulos}/{$slug}");
    $ruta = "{$modulos}/{$slug}/modulo.ir.json";
    file_put_contents($ruta, json_encode($ir, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR));

    return $ruta;
}

/** Ningún carácter de control salvo el salto de línea con que la consola separa sus propias líneas. */
function sinControlesDeTerminal(string $salida): bool
{
    return preg_match('/[\x00-\x09\x0B-\x1F\x7F]/', $salida) === 0;
}

beforeEach(function () {
    $this->modulos = sys_get_temp_dir().'/salida-segura-'.bin2hex(random_bytes(4));
    mkdir($this->modulos);
});

afterEach(function () {
    (new Filesystem)->remove($this->modulos);
});

it('TextoDeTerminal deja el texto ajeno visible e inofensivo', function (string $crudo, string $linea, string $parrafo) {
    $formateador = new OutputFormatter(false);

    expect($formateador->format(OutputFormatter::escape(TextoDeTerminal::linea($crudo))))->toBe($linea)
        ->and($formateador->format(OutputFormatter::escape(TextoDeTerminal::parrafo($crudo))))->toBe($parrafo)
        ->and(TextoDeTerminal::linea(TextoDeTerminal::linea($crudo)))->toBe(TextoDeTerminal::linea($crudo));
})->with([
    'texto normal' => ['ñandú ✔ 你好 [esquema]', 'ñandú ✔ 你好 [esquema]', 'ñandú ✔ 你好 [esquema]'],
    'salto de línea' => ["a\nb", 'a\u{000A}b', "a\nb"],
    'escape ANSI y retorno de carro' => ["\e[2K\rok", '\u{001B}[2K\u{000D}ok', '\u{001B}[2K\u{000D}ok'],
    'título de ventana (OSC) y BEL' => ["\e]0;PWN\x07", '\u{001B}]0;PWN\u{0007}', '\u{001B}]0;PWN\u{0007}'],
    'tabulador, DEL, C1 y separador de línea' => ["a\tb\x7f\u{0085}\u{2028}", 'a\u{0009}b\u{007F}\u{0085}\u{2028}', 'a\u{0009}b\u{007F}\u{0085}\u{2028}'],
    'inversión bidi' => ["\u{202E}abc\u{2066}", '\u{202E}abc\u{2066}', '\u{202E}abc\u{2066}'],
    'etiqueta del formateador' => ['<info>ok</info> <fg=red>x', '<info>ok</info> <fg=red>x', '<info>ok</info> <fg=red>x'],
    'UTF-8 roto' => ["ab\xC3", 'ab?', 'ab?'],
    'barra final' => ['fin\\', 'fin\\', 'fin\\'],
]);

it('module verify no deja que una clave del IR reescriba la terminal ni falsifique un ✔', function () {
    $ir = irVeterinariaDeSalidaSegura();
    $ir[textoHostilDeTerminal()] = 1;
    escribirIrDeSalidaSegura($this->modulos, 'veterinaria', $ir);

    $humano = scaffoldDeSalidaSegura($this->modulos, 'module', 'verify', 'veterinaria');
    $json = scaffoldDeSalidaSegura($this->modulos, 'module', 'verify', 'veterinaria', '--json');
    $errores = json_decode($json->getOutput(), true, flags: JSON_THROW_ON_ERROR)['errores'];
    $lineas = array_values(array_filter(explode("\n", $humano->getOutput()), fn (string $l): bool => $l !== ''));

    expect($humano->getExitCode())->toBe(1)
        ->and(sinControlesDeTerminal($humano->getOutput().$humano->getErrorOutput()))->toBeTrue()
        ->and($lineas)->toHaveCount(count($errores))
        ->and(array_filter($lineas, fn (string $l): bool => ! str_starts_with($l, '✘ ')))->toBe([])
        ->and($humano->getOutput())->toContain('\u{001B}[2K\u{000D}', '<info>veterinaria: módulo íntegro<~1info>')
        // --json: la clave viaja entera (el formateador no se come «<info>») y sigue siendo JSON.
        ->and($json->getExitCode())->toBe(1)
        ->and($errores[0])->toBe(['codigo' => 'esquema', 'ruta' => 'modulo.ir.json#/'.str_replace('/', '~1', textoHostilDeTerminal()), 'mensaje' => 'propiedad no permitida']);
});

it('module verify --json sigue siendo JSON cuando la fórmula trae un carácter no permitido', function () {
    $ir = irVeterinariaDeSalidaSegura();
    $ir['business_rules'][0]['expression'] = '#12345678é'; // antes: eco de 10 bytes que partía la «é»
    escribirIrDeSalidaSegura($this->modulos, 'veterinaria', $ir);

    $p = scaffoldDeSalidaSegura($this->modulos, 'module', 'verify', 'veterinaria', '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(1, $p->getErrorOutput())
        ->and($salida['ok'] ?? null)->toBeFalse()
        ->and($salida['errores'][0])->toBe(['codigo' => 'regla_expresion', 'ruta' => 'modulo.ir.json#/business_rules/0/expression', 'mensaje' => 'carácter no permitido en la posición 0']);
});

it('module verify aguanta un archivo con nombre hostil dentro del módulo', function () {
    $validador = ValidadorIr::delScaffold(base_path());
    (new Compilador)->compilar(ModuloIr::desdeArchivo(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), $validador), $this->modulos, false);
    touch("{$this->modulos}/veterinaria/app/\e[2K\r\xFF.php");

    $humano = scaffoldDeSalidaSegura($this->modulos, 'module', 'verify', 'veterinaria');
    $json = scaffoldDeSalidaSegura($this->modulos, 'module', 'verify', 'veterinaria', '--json');
    $salida = json_decode($json->getOutput(), true);

    expect($humano->getExitCode())->toBe(1)
        ->and(sinControlesDeTerminal($humano->getOutput()))->toBeTrue()
        ->and(mb_check_encoding($humano->getOutput(), 'UTF-8'))->toBeTrue()
        ->and($humano->getOutput())->toContain('[archivo_no_declarado]')
        ->and($json->getExitCode())->toBe(1, $json->getErrorOutput())
        ->and(array_column($salida['errores'] ?? [], 'codigo'))->toBe(['archivo_no_declarado']);
});

it('module list no deja que el nombre de un módulo reescriba la terminal', function () {
    $ir = irVeterinariaDeSalidaSegura();
    $ir['module']['name'] = "Vet\n\e[2K\r\e]0;PWN\x07";
    $validador = ValidadorIr::delScaffold(base_path());
    (new Compilador)->compilar(ModuloIr::desdeJson(json_encode($ir, JSON_THROW_ON_ERROR), $validador), $this->modulos, false);

    $humano = scaffoldDeSalidaSegura($this->modulos, 'module', 'list');
    $json = scaffoldDeSalidaSegura($this->modulos, 'module', 'list', '--json');

    expect($humano->getExitCode())->toBe(0, $humano->getErrorOutput())
        ->and(sinControlesDeTerminal($humano->getOutput()))->toBeTrue()
        ->and($humano->getOutput())->toContain('Vet\u{000A}\u{001B}[2K\u{000D}\u{001B}]0;PWN\u{0007}')
        ->and(json_decode($json->getOutput(), true)['modulos'][0]['name'])->toBe($ir['module']['name']);
});

it('import --desde-ir no deja que el IR reescriba la terminal', function () {
    $ir = irVeterinariaDeSalidaSegura();
    $ir[textoHostilDeTerminal()] = 1;
    $ruta = escribirIrDeSalidaSegura($this->modulos, 'origen', $ir);

    $p = scaffoldDeSalidaSegura("{$this->modulos}/salida", 'import', "--desde-ir={$ruta}");

    expect($p->getExitCode())->toBe(1)
        ->and($p->getOutput())->toBe('')
        ->and(sinControlesDeTerminal($p->getErrorOutput()))->toBeTrue()
        ->and($p->getErrorOutput())->toContain('✘ /x\u{000A}\u{001B}[2K', '[esquema]')
        ->and(file_exists("{$this->modulos}/salida"))->toBeFalse();
});

it('import --dry-run --json devuelve el nombre del módulo tal cual, con sus «<etiquetas>»', function () {
    $ir = irVeterinariaDeSalidaSegura();
    $ir['module']['name'] = 'Clínica <info>veterinaria</info> <fg=red>2026';
    $ruta = escribirIrDeSalidaSegura($this->modulos, 'origen', $ir);

    $p = scaffoldDeSalidaSegura("{$this->modulos}/salida", 'import', "--desde-ir={$ruta}", '--dry-run', '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($salida['ir']['module']['name'] ?? null)->toBe('Clínica <info>veterinaria</info> <fg=red>2026');
});
```

Añadir al final de `tests/Generador/Importador/ValidadorIrTest.php`:

```php
it('el error de una fórmula no repite el texto de la fórmula', function () {
    $ir = irDelCorpus(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'));
    $ir['business_rules'][0]['expression'] = 'peso_kg ; CENTINELA';
    $errores = ValidadorIr::delScaffold(base_path())->errores($ir);

    expect($errores)->toBe([['codigo' => 'regla_expresion', 'ruta' => '/business_rules/0/expression', 'mensaje' => 'carácter no permitido en la posición 7']]);
});
```

**Verificación** (`verificar.sh import-endurecimiento 4 …`)
1. Rojo, con los tests escritos y sin tocar `generador/`:
   `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/SalidaDeConsolaSeguraTest.php tests/Generador/Importador/ValidadorIrTest.php`
   → fallan los 15 casos de `SalidaDeConsolaSeguraTest` y «el error de una fórmula no repite el texto de la fórmula».
2. Verde: el mismo comando sin fallos.
3. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde (ningún test que ya existía cambia).
4. `./vendor/bin/phpstan analyse --memory-limit=2G generador` → `[OK] No errors`;
   `./vendor/bin/pint --test generador tests/Generador/Importador` → `passed`.

**Criterios de aceptación**
- Con texto hostil en una clave del IR, en un nombre de archivo del módulo, en `module.name` o en un aviso, la
  salida para personas de `module verify`, `module list` e `import` no contiene ningún byte de control salvo `\n`,
  y cada error ocupa exactamente una línea que empieza por `✘`.
- `--json` es siempre JSON válido y lleva los textos tal cual (el formateador no toca sus `<etiquetas>`).
- Los mensajes de error de `ValidadorIr` no citan el texto de la fórmula.

## Tarea 5: data-py — un origen hostil no amplifica ni tumba el escaneo

**Archivos**
- Modificar: `data-py/src/hefesto_data/importer/summary.py`, `data-py/src/hefesto_data/importer/scanner.py`,
  `data-py/src/hefesto_data/importer/synthesizer.py`, `data-py/README.md`.
- Crear: `data-py/tests/importer/test_importer_endurecimiento_enums.py`,
  `data-py/tests/importer/test_importer_endurecimiento_scanner.py`,
  `data-py/tests/importer/test_importer_endurecimiento_json_estricto.py`.

**Contrato**

`summary.py`:
- `import math` (entre `import json` e `import os`) y, debajo de `SCHEMA_FILE`, `MAX_ENUM_VALUES_TOTAL = 100_000`.
- Tres funciones nuevas antes de `_resolver_enums`:

```python
def _texto(valor: str) -> str:
    """Un sustituto suelto (nombre de archivo no UTF-8, `'\\ud800'`) no se puede serializar."""
    return valor.encode("utf-8", "replace").decode("utf-8")


def _saneado(valor: Any) -> Any:
    if isinstance(valor, str):
        return _texto(valor)
    if isinstance(valor, list):
        return [_saneado(v) for v in valor]
    if isinstance(valor, dict):
        return {_texto(k): _saneado(v) for k, v in valor.items()}
    return valor


def _presupuesto_enums(tablas: list[Table], enums: dict[str, list[str]]) -> None:
    """Se cuenta antes de copiar o expandir: un enum grande en muchas columnas es cuadrático."""
    por_clave = {clave.lower(): len(valores) for clave, valores in enums.items()}
    total = 0
    for tabla in tablas:
        for columna in tabla["columns"]:
            if columna["enum_values"] is not None:
                total += len(columna["enum_values"])
            else:
                total += por_clave.get(columna["raw_type"].lower(), 0)
            if total > MAX_ENUM_VALUES_TOTAL:
                raise PipelineError(
                    "resumen_excesivo",
                    f"el origen expande más de {MAX_ENUM_VALUES_TOTAL} valores de enum",
                )
```

- `build_resumen` queda así (presupuesto antes de copiar; textos serializables; default no finito → `None` con
  aviso; la entrada sigue sin mutarse):

```python
def build_resumen(
    source_stack: str,
    files_scanned: int,
    tables: list[Table],
    enums: dict[str, list[str]],
    warnings: list[str],
) -> Resumen:
    """Normaliza y ordena los hechos sin mutar la entrada."""
    _presupuesto_enums(tables, enums)
    tablas = _saneado(copy.deepcopy(tables))
    enumerados = _saneado(copy.deepcopy(enums))
    avisos = [_texto(aviso) for aviso in warnings]
    for tabla in tablas:
        _resolver_enums(tabla, enumerados)
        for columna in tabla["columns"]:
            if columna["primary"]:
                columna["nullable"] = False
            por_defecto = columna["default"]
            if isinstance(por_defecto, float) and not math.isfinite(por_defecto):
                columna["default"] = None
                avisos.append(
                    f"{tabla['source']['file']}: default no finito en "
                    f"{tabla['name']}.{columna['name']}, se omitió"
                )
        _plegar_indices(tabla)
        tabla["foreign_keys"].sort(
            key=lambda fk: (fk["columns"], fk["ref_table"], fk["ref_columns"])
        )
        tabla["indexes"].sort(key=lambda i: (i["columns"], i["unique"]))
        tabla["rls_policies"] = sorted(set(tabla["rls_policies"]))
    tablas.sort(key=lambda t: t["name"])
    return {
        "resumen_version": "1",
        "source_stack": source_stack,
        "files_scanned": files_scanned,
        "tables": tablas,
        "enums": enumerados,
        "warnings": avisos,
    }
```

- Código de error nuevo: `resumen_excesivo`. El mensaje nombra el tope, nunca un valor.

`scanner.py`: el bloque que clasifica cada entrada (hoy `scanner.py:66-83`, desde `if entry.is_symlink():` hasta
el `elif not entry.is_file(): continue`) queda envuelto así; el resto de la función no cambia:

```python
        try:
            if entry.is_symlink():
                if entry.is_dir():
                    warnings.append(f"{rel}: enlace simbólico a directorio, no se sigue")
                    continue
                if not ruta.resolve().is_relative_to(raiz):
                    warnings.append(f"{rel}: enlace simbólico fuera del origen, se ignoró")
                    continue
                if is_forbidden(ruta.resolve().name):
                    warnings.append(f"{rel}: enlace simbólico a un archivo prohibido, se ignoró")
                    continue
                if not entry.is_file():
                    continue
            elif entry.is_dir():
                if entry.name not in IGNORED_DIRS:
                    pila.append(list(reversed(_sorted_entries(entry.path))))
                continue
            elif not entry.is_file():
                continue
        except (OSError, RuntimeError):  # ciclo de enlaces, directorio ilegible, ruta rota
            warnings.append(f"{rel}: no se pudo leer, se omitió")
            continue
```

`synthesizer.py`, al empezar `_Synth.run` (hoy `:212-213`): una candidata a tabla puente que apunta a otra
candidata no une dos entidades y queda como entidad (la FK hacia la puente se omite con el aviso que ya existe,
`synthesizer.py:317`):

```python
        names = {t["name"] for t in self.tables}
        candidates = [t for t in self.tables if self._is_pivot(t, names)]
        candidate_names = {t["name"] for t in candidates}
        # Un pivote que apunta a otro candidato a pivote no une dos entidades: queda como entidad.
        pivots = [
            t
            for t in candidates
            if not {fk["ref_table"] for fk in t["foreign_keys"]} & candidate_names
        ]
        pivot_names = {t["name"] for t in pivots}
```

`data-py/README.md`: en la lista de errores de `import-scan` (`README.md:131-134`) añadir `resumen_excesivo` («el
origen expande más de 100.000 valores de enum»).

**Tests** (completos; pegar tal cual)

`data-py/tests/importer/test_importer_endurecimiento_enums.py`:

```python
"""Un enum con muchos valores usado en muchas columnas no puede multiplicar el resumen."""

from pathlib import Path

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer.scanner import scan

VALORES = 300
COLUMNAS = 800  # 240.000 valores expandidos desde un archivo de ~12 KB


def _sql() -> tuple[str, str]:
    valores = ",".join(f"'v{i}'" for i in range(VALORES))
    columnas = "".join(f", c{i} estado" for i in range(COLUMNAS))
    return "db/esquema.sql", (
        f"CREATE TYPE estado AS ENUM ({valores});\n"
        f"CREATE TABLE cosas (id int PRIMARY KEY{columnas});\n"
    )


def _django() -> tuple[str, str]:
    miembros = "".join(f"    V{i} = 'v{i}'\n" for i in range(VALORES))
    campos = "".join(
        f"    c{i} = models.CharField(max_length=9, choices=Estado.choices)\n"
        for i in range(COLUMNAS)
    )
    return "app/models.py", (
        "from django.db import models\n"
        f"class Estado(models.TextChoices):\n{miembros}"
        f"class Cosa(models.Model):\n{campos}"
    )


@pytest.mark.parametrize("origen", [_sql, _django], ids=["sql", "django"])
def test_enum_repetido_no_amplifica_el_resumen(tmp_path: Path, origen) -> None:
    rel, texto = origen()
    assert len(texto) < 64 * 1024
    ruta = tmp_path / rel
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text(texto, encoding="utf-8")

    with pytest.raises(PipelineError) as error:
        scan(tmp_path)

    assert error.value.code == "resumen_excesivo"
    assert "v1" not in error.value.message
```

`data-py/tests/importer/test_importer_endurecimiento_scanner.py`:

```python
"""Una entrada hostil del origen se omite con aviso; nunca aborta el escaneo completo."""

import json
import os
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.cli import main
from hefesto_data.importer.scanner import scan
from hefesto_data.importer.summary import dumps_resumen

SQL = "CREATE TABLE cosas (id uuid PRIMARY KEY, nombre varchar(20));\n"


def _tablas(resumen: Any) -> list[str]:
    return [t["name"] for t in resumen["tables"]]


def test_ciclo_de_enlaces_simbolicos_se_omite(tmp_path: Path) -> None:
    (tmp_path / "a.sql").write_text(SQL, encoding="utf-8")
    os.symlink("l3.sql", tmp_path / "l2.sql")
    os.symlink("l2.sql", tmp_path / "l3.sql")

    resumen = scan(tmp_path)

    assert _tablas(resumen) == ["cosas"]
    assert any(aviso.startswith("l2.sql:") for aviso in resumen["warnings"])
    assert not any(str(tmp_path) in aviso for aviso in resumen["warnings"])


@pytest.mark.skipif(os.geteuid() == 0, reason="root ignora los permisos del directorio")
def test_directorio_ilegible_se_omite(tmp_path: Path) -> None:
    (tmp_path / "a.sql").write_text(SQL, encoding="utf-8")
    cerrado = tmp_path / "zz"
    cerrado.mkdir()
    cerrado.chmod(0)
    try:
        resumen = scan(tmp_path)
    finally:
        cerrado.chmod(0o700)

    assert _tablas(resumen) == ["cosas"]
    assert "zz: no se pudo leer, se omitió" in resumen["warnings"]


def test_nombre_de_archivo_no_utf8_no_rompe_la_salida(
    tmp_path: Path, capsys: pytest.CaptureFixture[str]
) -> None:
    (tmp_path / "a.sql").write_text(SQL, encoding="utf-8")
    with open(os.fsencode(tmp_path) + b"/b\xff.sql", "wb") as archivo:
        archivo.write(b"CREATE TABLE cosas (id uuid PRIMARY KEY);\n")

    codigo = main(["--json", "import-scan", str(tmp_path)])
    sobre = json.loads(capsys.readouterr().out)

    assert codigo == 0, sobre["error"]
    assert _tablas(sobre["data"]["resumen"]) == ["cosas"]


def test_sustituto_suelto_en_un_literal_no_rompe_la_salida(tmp_path: Path) -> None:
    modelos = tmp_path / "app" / "models.py"
    modelos.parent.mkdir()
    modelos.write_text(
        "from django.db import models\n"
        "class Cosa(models.Model):\n"
        "    nombre = models.CharField(max_length=5, default='\\ud800')\n",
        encoding="utf-8",
    )

    dumps_resumen(scan(tmp_path)).encode("utf-8")
```

`data-py/tests/importer/test_importer_endurecimiento_json_estricto.py`:

```python
"""La salida es JSON estricto (sin Infinity) y un resumen válido nunca da un error interno."""

import json
from pathlib import Path
from typing import Any, NoReturn

import pytest
from fastapi.testclient import TestClient
from importer_resumenes import col, fk, resumen, tabla

from hefesto_data.cli import main
from hefesto_data.importer.api import create_app
from hefesto_data.importer.synthesizer import synthesize

TOKEN = "token-de-prueba-123"


def _no_estricto(constante: str) -> NoReturn:
    raise AssertionError(f"la salida trae {constante}, que no es JSON")


@pytest.mark.parametrize(
    "rel,texto",
    [
        ("db/a.sql", "CREATE TABLE cosas (id int PRIMARY KEY, monto float DEFAULT 1e999);\n"),
        (
            "prisma/schema.prisma",
            "model cosas {\n  id Int @id\n  monto Float @default(" + "9" * 400 + ".5)\n}\n",
        ),
        (
            "app/models.py",
            "from django.db import models\nclass Cosa(models.Model):\n"
            "    monto = models.FloatField(default=1e999)\n",
        ),
    ],
    ids=["sql", "prisma", "django"],
)
def test_import_scan_no_emite_infinity(
    rel: str, texto: str, tmp_path: Path, capsys: pytest.CaptureFixture[str]
) -> None:
    ruta = tmp_path / rel
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text(texto, encoding="utf-8")

    codigo = main(["--json", "import-scan", str(tmp_path)])
    salida = capsys.readouterr()
    sobre = json.loads(salida.out, parse_constant=_no_estricto)

    assert codigo == 0 and salida.err == ""
    columnas = {c["name"]: c for c in sobre["data"]["resumen"]["tables"][0]["columns"]}
    assert columnas["monto"]["default"] is None
    assert any("default no finito" in aviso for aviso in sobre["data"]["resumen"]["warnings"])


def _pivote_sobre_pivote() -> dict[str, Any]:
    alumnos = tabla("alumnos", col("id", "uuid", primary=True))
    cursos = tabla("cursos", col("id", "uuid", primary=True))
    alumno_curso = tabla(
        "alumno_curso",
        col("alumno_id", "uuid"),
        col("curso_id", "uuid"),
        fks=[fk("alumno_id", "alumnos"), fk("curso_id", "cursos")],
    )
    notas = tabla(
        "notas",
        col("id", "uuid", primary=True),
        col("alumno_id", "uuid"),
        col("alumno_curso_id", "uuid"),
        fks=[fk("alumno_id", "alumnos"), fk("alumno_curso_id", "alumno_curso")],
    )
    return resumen(alumnos, cursos, alumno_curso, notas)


def test_pivote_que_apunta_a_otro_pivote_no_revienta() -> None:
    ir, avisos = synthesize(_pivote_sobre_pivote(), slug="colegio")

    assert [e["table"] for e in ir["entities"]] == ["alumnos", "cursos", "notas"]
    assert "notas.alumno_curso_id: apunta a alumno_curso, que no es entidad" in avisos


def test_api_no_responde_500_con_pivote_sobre_pivote(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("HEFESTO_IMPORTER_TOKEN", TOKEN)
    cliente = TestClient(create_app(), raise_server_exceptions=False)

    respuesta = cliente.post(
        "/importer/v1/extract-ir",
        json={"resumen": _pivote_sobre_pivote(), "slug": "colegio"},
        headers={"Authorization": f"Bearer {TOKEN}"},
    )

    assert respuesta.status_code == 200
```

**Verificación** (`verificar.sh import-endurecimiento 5 …`)
1. Rojo, con los tres archivos de test y sin tocar `src/`:
   `cd data-py && uv run --locked --extra importer pytest -q tests/importer/test_importer_endurecimiento_enums.py tests/importer/test_importer_endurecimiento_scanner.py tests/importer/test_importer_endurecimiento_json_estricto.py`
   → `11 failed` (`DID NOT RAISE PipelineError`, `OSError: [Errno 40]`, `PermissionError`, `UnicodeEncodeError`,
   «la salida trae Infinity, que no es JSON», `KeyError: 'alumno_curso'`, `assert 500 == 200`). Como root el test
   del directorio ilegible se omite y son `10 failed, 1 skipped`.
2. Verde: el mismo comando → `11 passed`.
3. `cd data-py && uv run --locked --extra importer pytest -q` → todo verde (los `esperados/*.json` del escáner no
   cambian: ningún fixture trae defaults no finitos ni sustitutos).
4. `cd data-py && uv run --locked --extra importer ruff check . && uv run --locked --extra importer ruff format --check . && uv run --locked --extra importer mypy && uv run --locked --extra importer bandit -q -r src`
   → sin hallazgos.

**Criterios de aceptación**
- Un origen de menos de 64 KB no puede producir un resumen de más de 100.000 valores de enum: sale
  `resumen_excesivo` (salida 1, sobre JSON).
- Un ciclo de enlaces, un directorio ilegible o un nombre no UTF-8 se omiten con aviso y el resto del origen se
  importa; los avisos no citan rutas absolutas.
- La salida de `import-scan --json` es JSON estricto (sin `Infinity` ni `NaN`).
- `POST /importer/v1/extract-ir` no responde 500 con un resumen válido contra el esquema.

## Tarea 6: escáneres y cierre

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento final 'php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'`
  → verde (unos 100 s en este equipo; es la única suite pesada: correrla una sola vez, al final).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento final './vendor/bin/phpstan analyse --memory-limit=2G'`
  → `[OK] No errors`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento final './vendor/bin/pint --test'`
  → `passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento final 'cd data-py && uv sync --locked --extra importer && uv run --locked --extra importer ruff check . && uv run --locked --extra importer ruff format --check . && uv run --locked --extra importer mypy && uv run --locked --extra importer bandit -q -r src && uv run --locked --extra importer pytest -q'`
  → todo verde.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento final 'red-team-fuzzer .'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento final 'universal-pattern-detector --with-semgrep .'`
- Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-endurecimiento <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias (ni composer ni `uv add`). No tocar `schemas/ir/*.json`, `presets/` ni nada fuera de los
  archivos listados en cada tarea.
- Los tests de este plan se pegan tal cual. Si uno no pasa con el código indicado, parar y reportarlo: no se
  ajusta el test para que pase.
- `ruff` y `pytest` de data-py se corren desde `data-py/` (con `--config` desde otra carpeta `ruff` reordena mal
  los imports y formatea las fixtures excluidas).
- Mensajes, comentarios y nombres de test en español.

## Fuera de alcance

- Cambiar los esquemas (`schemas/ir/`) o el espejo TypeSpec: p. ej. prohibir caracteres de control en
  `module.name` es un cambio de contrato; aquí se neutraliza al imprimir.
- El resto de comandos de la consola (`new`, `add`, `provision`, …): solo se tocan `import` y `module`.
- El TOCTOU de `module add` y los demás puntos de «Revisado y descartado».
- Los mensajes semánticos de `ValidadorIr` que nombran identificadores ya validados por patrón (entidades,
  campos, valores de enum).
- El tope de enums **dentro** de los parsers de Django, TypeORM y Drizzle (`python_orm.py:293`, `ts_orm.py:404,543`
  copian la lista por columna antes de llegar a `build_resumen`): el presupuesto de la Tarea 5 corta la salida, no
  esa copia intermedia. Tampoco el costo cuadrático de parsers e índices ni un tope de bytes totales del escaneo.
- Parsers, sintetizador, etiquetador y overlay de data-py más allá de lo que lista este plan.

PLAN_LISTO
