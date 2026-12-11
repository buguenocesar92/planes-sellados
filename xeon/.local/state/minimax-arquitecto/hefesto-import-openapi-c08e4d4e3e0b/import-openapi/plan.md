# Plan: parser estático OpenAPI/Swagger para `scaffold import` (carril `import-openapi`)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import`, rama base `feature/scaffold-import` (HEAD `8b19ff4`).
Diseño (LEERLO ANTES DE EMPEZAR): `docs/superpowers/specs/2026-11-26-scaffold-import-design.md`, secciones 1 y 4.
El parser OpenAPI quedó fuera de la entrega (línea 152 del diseño); este carril lo agrega **sin tocar el contrato**:
el resumen estructural y el IR ya admiten `source_stack: "openapi"`.

Todo lo que sigue se ejecutó en una copia desechable (`_planes/mejoras/import-openapi/scratch/`) sobre `8b19ff4`:
los tests del plan pasan con la implementación de referencia que se incluye, y `scaffold import` de la fixture
termina en `module verify` verde con la PII cifrada. Hay copia de cada archivo de referencia en
`/home/cesar/ai-worktrees/_planes/mejoras/import-openapi/referencia/` (el plan es autosuficiente; la carpeta solo
ahorra copiar a mano).

## Diagnóstico

- **No hay parser OpenAPI.** `data-py/src/hefesto_data/importer/parsers/__init__.py:13-21` registra siete
  estrategias (`SQL_DDL … LARAVEL`); el contrato ya lo espera: `schemas/ir/resumen-estructural-v1.schema.json:12` y
  `schemas/ir/modulo-ir-v1.schema.json:45` listan `"openapi"`.
- **Contrato de estrategia**: `parsers/base.py:128-136` (`Parser`: `stack`, `extensions`, `claims(rel, text)`,
  `parse(rel, text)`), `ParseResult` y `ParseFailure(line, reason)` (`reason` es plantilla propia, nunca texto del
  origen). Ejemplo corto a imitar: `parsers/prisma.py:193-326`.
- **El scanner abre todo archivo cuyo sufijo calce antes de preguntar `claims()`**: `scanner.py:87-89` filtra por
  sufijo, `:91-94` lo cuenta contra `max_files` y `:96-108` lo lee entero; recién `:111-114` consulta `claims`. Con
  un parser de `.json/.yaml/.yml`, cada `package.json`, `tsconfig.json` o `docker-compose.yml` del origen se leería
  y contaría, y un `package-lock.json` de más de 2 MiB dejaría un aviso «supera el tope» que no viene al caso.
  Hace falta decidir **por la ruta antes de contar y abrir**.
- **La prioridad actual trata como ORM a todo lo que no es `sql`**: `scanner.py:144` (`stacks_orm`) y `:153`. Si
  OpenAPI se registra sin tocar esto, una especificación **descartaría los `.sql`** del origen. El encargo pide lo
  contrario: OpenAPI es la fuente más débil (ORM > `.sql` > OpenAPI).
- **El sintetizador aborta el import completo** ante dos cosas que una especificación trae de sobra:
  `synthesizer.py:123-127` (`identifier`: un nombre que en snake_case no cumple `^[a-z][a-z0-9_]{0,62}$` →
  `identificador_invalido`; p. ej. `Api.V1.Cosa`, `con-guion`) y `synthesizer.py:297-306` (`_primary`: tabla sin
  clave primaria → `sin_primaria`; p. ej. los DTO `Error` o `VecinoNuevo`). El parser tiene que **no emitir** esos
  esquemas (con aviso), no dejar que lleguen.
- **`raw_type` `email` no existe en el mapa**: `synthesizer.py:106` solo conoce `"emailfield"` (Django); un
  `email` caería en «tipo desconocido, se trató como text» (`synthesizer.py:358-360`).
- **PyYAML no es dependencia del importador**: `data-py/pyproject.toml:28-33` (extra `importer`) no lo trae;
  `data-py/uv.lock:757` lo tiene en 6.0.3 solo como transitivo de `bandit` (grupo `dev`, `uv.lock:70`).
  `generador/Importador/PuenteDataPy.php:115` corre `uv run --locked --extra importer`: hoy funcionaría por el
  grupo `dev`, y dejaría de hacerlo en un entorno sin él. mypy estricto además exige `types-PyYAML`
  (comprobado: sin los stubs, `error: Library stubs not installed for "yaml"`).
- **El CLI solo reconoce `sqlglot` y `jsonschema` como extra ausente**: `cli.py:42` y `:292-294`; sin PyYAML
  respondería `internal` en vez de `extra_ausente`. `tests/importer/conftest.py:23-27` decide con la misma lista
  si los tests del importador se recogen.
- **e2e PHP**: `tests/Generador/ImportadorUniversalTest.php:83-102` corre `scaffold import` + `module verify` por
  fixture (dataset en `:101`) y exige `encrypted_seguro` en los campos que calzan con `PATRON_CAMPO_PII_E2E`
  (`:70`).
- **Comportamiento medido de PyYAML 6.0.3** (sonda en la copia desechable, proceso con 2 GiB de tope):
  `yaml.safe_load` de `!!python/object/apply:os.system` → `ConstructorError`, nada se ejecuta; bomba de alias
  clásica (9 niveles × 9) → carga en 3 ms (los alias son referencias, no copias): el riesgo está en **recorrerla**;
  bomba de **claves de fusión** (`<<: [*a, *a, *a, *a]` × 11 niveles) → `MemoryError` a los 87 s; `"[" * 100000` →
  `yaml.scan` tarda 84 s (cuadrático en el nivel de flujo) y `safe_load` da `RecursionError`; un YAML legítimo de
  2,4 MB: 4,4 s de `scan` + 9,3 s de `safe_load`. De ahí las defensas de la Tarea 2: revisión de tokens que corta
  al nivel 65, rechaza toda etiqueta y toda clave de fusión y cuenta alias, y **después** `yaml.safe_load`.
- **Amplificación por `$ref`** (sin alias): 500 esquemas con `allOf` a una base de 300 propiedades salen de 20 KB;
  un enum o un `default` grande referenciado desde cada columna se copiaría en cada una. De ahí el contador de
  pasos de la Tarea 3 (cada propiedad plegada, cada miembro de composición y cada valor de enum paga) y los topes
  de largo de valores.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí: Strategy** (el que ya usa el importador; no se agrega otro).
- Regla de conveniencia (`claude-arquitecto.sh patron strategy`): «Conveniente cuando un switch/match evalúa tipos o
  estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta.»
- Casos concretos: ya hay siete estrategias intercambiables (`sql`, `prisma`, `django`, `sqlalchemy`, `typeorm`,
  `drizzle`, `laravel`) que `scan()` elige por archivo sin un `if` por stack; `OPENAPI` es la octava e implementa el
  mismo `Protocol` `Parser`. La decisión por ruta es un segundo `Protocol` opcional (`PathAwareParser`) que el
  contexto consulta con `isinstance`: los siete parsers existentes no cambian. La prioridad entre fuentes **no** es
  una estrategia: son tres niveles fijos en una tabla (`_TIERS`) y una función.
- Enlace oficial: https://refactoring.guru/es/design-patterns/strategy

## Decisiones de este carril (no reabrir)

1. **Archivos que se leen**: el nombre calza con `^(?:openapi|swagger)[\w.-]*\.(?:json|ya?ml)$` sin distinguir
   mayúsculas (cubre `openapi.json|yaml`, `swagger.json|yaml` y `**/openapi*.y?ml` del encargo, más
   `openapi*.json` y `swagger*.…`), **y** el texto trae la clave `openapi:`/`swagger:`. Versiones: `openapi`
   `3.0.x`/`3.1.x` y `swagger` `2.0`.
2. **Qué es una tabla**: un esquema con nombre utilizable, con propiedades (propias o heredadas por `allOf`) y con
   una propiedad `id` escalar (`uuid`, `int`, `bigint`, `string`), que es su clave primaria. Los demás esquemas
   objeto no son tablas (aviso). OpenAPI no declara claves primarias: `id` es la única convención que se acepta.
3. **Nombres**: esquema y propiedad deben cumplir `^[A-Za-z][A-Za-z0-9_]{0,39}$`; el resto se cuenta y se omite
   con un aviso que **no** cita el nombre. Dos nombres que en snake_case coinciden: se conserva el primero.
4. **Tipos** (`raw_type`, todos presentes en `TYPE_MAP` del sintetizador):

   | OpenAPI | `raw_type` | Notas |
   |---|---|---|
   | `string` | `string` | `length` = `maxLength` si es entero entre 1 y 65535 |
   | `string` + `format: uuid` / `email` / `date` / `date-time` | `uuid` / `email` / `date` / `datetime` | sin `length` |
   | `string` + `enum` de textos (1 a 200 valores de hasta 100 caracteres) | `enum` | `enum_values` en el orden del documento |
   | `integer` (sin formato o `int32`) / `int64` | `int` / `bigint` | |
   | `number` / `number` + `float`\|`double` | `decimal` / `float` | |
   | `boolean` | `boolean` | |
   | `array`, `object`, sin `type`, varios tipos, `oneOf`/`anyOf`/`allOf` con más de un miembro | `json` | |

   `nullable` = la propiedad no está en `required`, o `nullable: true`, o `x-nullable: true`, o `type` lista con
   `"null"`, o un miembro `{type: "null"}` en `anyOf`/`oneOf`. `id` nunca es nullable. `default` solo si es texto de
   hasta 100 caracteres, booleano, entero de 64 bits o flotante finito, y nunca en columnas `json`.
5. **`$ref`**: solo internos. `#/components/schemas/X` (3.x) o `#/definitions/X` (2.0) hacia una **tabla** → columna
   `<propiedad>_id` del tipo del `id` destino más FK `{columns: [<propiedad>_id], ref_table: X, ref_columns: ["id"],
   on_delete: null}`; si el esquema ya declara `<propiedad>_id` o `<propiedad>Id`, esa propiedad es la columna y
   no se crea otra. Hacia un esquema que no es tabla → se sigue la cadena (máx. 16 saltos) y se usa su tipo; si es
   un enum con nombre, además se registra en `enums`. `array` de `$ref` a tabla → se omite sin aviso (lado «muchos»).
   Todo `$ref` que no empiece por `#/` (URL, `file:`, ruta relativa, no-texto) → la propiedad se omite con el aviso
   `… $ref externo, no se resuelve; se omitió la propiedad`, que no cita el destino.
6. **Prioridad**: ORM > `.sql` > OpenAPI. Los mensajes son los de la Tarea 4. `source.line` es `null` (JSON y YAML
   se cargan como datos; el esquema del resumen lo permite).
7. **Topes** (constantes de módulo en `openapi.py`): `MAX_CHARS = 2 MiB`, `MAX_ALIASES = 64`, `MAX_DEPTH = 64`,
   `MAX_STEPS = 200_000`, `MAX_SCHEMAS = 500`, `MAX_PROPERTIES = 300`, `MAX_ENUM_VALUES = 200`,
   `MAX_VALUE_CHARS = 100`, `MAX_REF_CHARS = 200`, `MAX_REF_HOPS = 16`, `MAX_COMPOSITION_DEPTH = 8`,
   `MAX_WARNINGS = 200`.

## Tarea 1: PyYAML como dependencia del extra `importer`

Archivos:
- `data-py/pyproject.toml` — en `[project.optional-dependencies] importer`, después de `jsonschema`:
  `"pyyaml>=6.0.2,<7",`; en `[dependency-groups] dev`, después de `ruff`: `"types-pyyaml>=6.0.12,<7",`.
- `data-py/uv.lock` — regenerar con `uv lock --directory data-py` (necesita red; comprobado: resuelve 71 paquetes y
  solo agrega `types-pyyaml 6.0.12.20261122`; `pyyaml` sigue en 6.0.3). No editar a mano.
- `data-py/tests/importer/conftest.py:25` — la tupla pasa a `("jsonschema", "fastapi", "anthropic", "yaml")`.
- `data-py/tests/importer/test_importer_dependencias.py` — nuevo:

```python
"""PyYAML es dependencia declarada del extra `importer`, no un transitivo de bandit."""

import tomllib
from pathlib import Path

import yaml

DATA_PY = Path(__file__).resolve().parents[2]


def test_pyyaml_es_dependencia_del_extra_importer() -> None:
    proyecto = tomllib.loads((DATA_PY / "pyproject.toml").read_text(encoding="utf-8"))
    assert "pyyaml>=6.0.2,<7" in proyecto["project"]["optional-dependencies"]["importer"]
    assert "types-pyyaml>=6.0.12,<7" in proyecto["dependency-groups"]["dev"]

    candado = tomllib.loads((DATA_PY / "uv.lock").read_text(encoding="utf-8"))
    paquete = next(p for p in candado["package"] if p["name"] == "hefesto-data")
    assert {"name": "pyyaml"} in paquete["optional-dependencies"]["importer"]
    assert {"name": "types-pyyaml"} in paquete["dev-dependencies"]["dev"]
    assert tuple(int(parte) for parte in yaml.__version__.split(".")[:2]) >= (6, 0)


def test_el_conftest_exige_pyyaml_para_recoger_los_tests_del_importador() -> None:
    conftest = (Path(__file__).resolve().parent / "conftest.py").read_text(encoding="utf-8")
    assert '("jsonschema", "fastapi", "anthropic", "yaml")' in conftest
```

Verificación (registrar primero con `--rojo`, antes de tocar `pyproject.toml`):
- `uv run --directory data-py --extra importer pytest tests/importer/test_importer_dependencias.py` → `2 passed`.
- `uv lock --check --directory data-py` → salida 0.
- `uv run --directory data-py --extra importer pytest tests/importer` → `286 passed` (los 284 de la base más estos 2).

Criterios de aceptación: `pyproject.toml` y `uv.lock` coherentes; ningún otro paquete cambia de versión en el lock
(`git diff --stat data-py/uv.lock` muestra solo las líneas de `pyyaml`/`types-pyyaml`).

## Tarea 2: carga segura del documento (`openapi.py`, primera mitad)

Archivos:
- `data-py/src/hefesto_data/importer/parsers/base.py` — agregar `runtime_checkable` al import de `typing` y, al
  final del archivo:

```python
@runtime_checkable
class PathAwareParser(Protocol):
    """Parser que decide por la ruta, antes de que el scanner cuente o abra el archivo."""

    def accepts_path(self, rel: PurePosixPath) -> bool: ...
```

- `data-py/src/hefesto_data/importer/parsers/openapi.py` — nuevo. En esta tarea carga y valida el documento y
  todavía no extrae tablas (eso es la Tarea 3). Implementación de referencia (pasa los tests de esta tarea, ruff,
  mypy estricto y bandit):

```python
"""Parser de especificaciones OpenAPI 3.0/3.1 y Swagger 2.0, en JSON o YAML.

Lee `components.schemas` (o `definitions`): cada esquema objeto con propiedad `id` es una tabla y
sus propiedades son columnas. Un `$ref` a otra tabla es una clave foránea. Solo se resuelven
referencias internas (`#/...`): nunca se abre una URL ni otro archivo. El documento no es confiable:
YAML sin etiquetas, sin claves de fusión y con alias acotados; todo el recorrido tiene un tope de
pasos.
"""

import json
import re
from pathlib import PurePosixPath
from typing import Any

import yaml

from hefesto_data.importer.parsers.base import ParseFailure, ParseResult

MAX_CHARS = 2 * 1024 * 1024
MAX_ALIASES = 64
MAX_DEPTH = 64

_FILE_NAME = re.compile(r"^(?:openapi|swagger)[\w.-]*\.(?:json|ya?ml)$", re.ASCII | re.IGNORECASE)
_VERSION_KEY = re.compile(r"""(?:^|[{,\s])["']?(?:openapi|swagger)["']?\s*:""")


_YAML_OPENERS = (
    yaml.BlockMappingStartToken,
    yaml.BlockSequenceStartToken,
    yaml.FlowMappingStartToken,
    yaml.FlowSequenceStartToken,
)
_YAML_CLOSERS = (yaml.BlockEndToken, yaml.FlowMappingEndToken, yaml.FlowSequenceEndToken)


def _load_yaml(text: str) -> object:
    """Revisa los tokens antes de construir nada y recién después llama a `yaml.safe_load`."""
    aliases = 0
    depth = 0
    try:
        for token in yaml.scan(text, Loader=yaml.SafeLoader):
            line = token.start_mark.line + 1
            if isinstance(token, _YAML_OPENERS):
                depth += 1
                if depth > MAX_DEPTH:
                    raise ParseFailure(line, "anidamiento excesivo")
            elif isinstance(token, _YAML_CLOSERS):
                depth -= 1
            if isinstance(token, yaml.TagToken):
                raise ParseFailure(line, "etiqueta YAML explícita, no se admite")
            if isinstance(token, yaml.ScalarToken) and token.plain and token.value == "<<":
                raise ParseFailure(line, "clave de fusión YAML, no se admite")
            if isinstance(token, yaml.AliasToken):
                aliases += 1
                if aliases > MAX_ALIASES:
                    raise ParseFailure(line, f"más de {MAX_ALIASES} alias YAML")
        return yaml.safe_load(text)
    except yaml.YAMLError as error:
        mark = getattr(error, "problem_mark", None)
        raise ParseFailure(1 if mark is None else mark.line + 1, "YAML inválido") from None
    except ValueError:  # un entero con más dígitos de los que Python convierte
        raise ParseFailure(1, "YAML inválido") from None


def _load(rel: PurePosixPath, text: str) -> object:
    if len(text) > MAX_CHARS:
        raise ParseFailure(1, f"supera el tope de {MAX_CHARS} caracteres")
    try:
        if rel.suffix.lower() == ".json":
            try:
                return json.loads(text)
            except json.JSONDecodeError as error:
                raise ParseFailure(error.lineno, "JSON inválido") from None
            except ValueError:  # un entero con más dígitos de los que Python convierte
                raise ParseFailure(1, "JSON inválido") from None
        return _load_yaml(text)
    except RecursionError:
        raise ParseFailure(1, "anidamiento excesivo") from None


def _schemas_of(document: object) -> tuple[dict[str, Any], str]:
    """Los esquemas con nombre y el prefijo de sus `$ref` internos."""
    if not isinstance(document, dict):
        raise ParseFailure(1, "la especificación no es un objeto")
    version = document.get("openapi")
    if isinstance(version, str) and version.startswith(("3.0.", "3.1.")):
        components = document.get("components")
        schemas = components.get("schemas") if isinstance(components, dict) else None
        prefix = "#/components/schemas/"
    elif document.get("swagger") in ("2.0", 2.0):  # YAML sin comillas lo lee como número
        schemas = document.get("definitions")
        prefix = "#/definitions/"
    else:
        raise ParseFailure(1, "no es OpenAPI 3.0/3.1 ni Swagger 2.0")
    return (schemas if isinstance(schemas, dict) else {}), prefix


class OpenApiParser:
    stack = "openapi"
    extensions = frozenset({".json", ".yaml", ".yml"})

    def accepts_path(self, rel: PurePosixPath) -> bool:
        return _FILE_NAME.fullmatch(rel.name) is not None

    def claims(self, rel: PurePosixPath, text: str) -> bool:
        return self.accepts_path(rel) and _VERSION_KEY.search(text) is not None

    def parse(self, rel: PurePosixPath, text: str) -> ParseResult:
        schemas, prefix = _schemas_of(_load(rel, text))
        resultado = ParseResult()
        if not schemas:
            resultado.warnings.append(f"{rel}: la especificación no declara esquemas")
        return resultado


OPENAPI = OpenApiParser()
```

  Contrato: `OPENAPI.accepts_path(rel)` mira solo el nombre; `claims` = `accepts_path` + clave de versión en el
  texto; `parse` lanza `ParseFailure(línea, motivo)` con estos motivos exactos: `supera el tope de N caracteres`,
  `JSON inválido`, `YAML inválido`, `anidamiento excesivo`, `etiqueta YAML explícita, no se admite`,
  `clave de fusión YAML, no se admite`, `más de 64 alias YAML`, `la especificación no es un objeto`,
  `no es OpenAPI 3.0/3.1 ni Swagger 2.0`. La revisión de tokens va **antes** de `yaml.safe_load` y `safe_load`
  se conserva (segunda barrera). Prohibido en este módulo: `yaml.load`, cargadores no seguros, red, `open`,
  `str()`/`repr()` de valores del documento.
- `data-py/tests/importer/test_importer_openapi_carga.py` — nuevo:

```python
"""Carga del documento OpenAPI: viene de un repo no confiable y nada de él se ejecuta."""

import inspect
import json
import time
from pathlib import Path, PurePosixPath

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer.parsers import openapi
from hefesto_data.importer.parsers.base import ParseFailure, PathAwareParser
from hefesto_data.importer.parsers.openapi import OPENAPI
from hefesto_data.importer.scanner import scan

YAML = PurePosixPath("openapi.yaml")
JSON = PurePosixPath("openapi.json")
SEGUNDOS = 10.0


def _falla_rapido(rel: PurePosixPath, texto: str) -> ParseFailure:
    inicio = time.perf_counter()
    with pytest.raises(ParseFailure) as fallo:
        OPENAPI.parse(rel, texto)
    assert time.perf_counter() - inicio < SEGUNDOS
    return fallo.value


@pytest.mark.parametrize(
    ("nombre", "aceptado"),
    [
        ("openapi.json", True),
        ("openapi.yaml", True),
        ("openapi.yml", True),
        ("swagger.json", True),
        ("swagger.yaml", True),
        ("api/openapi-v2.yml", True),
        ("docs/OpenAPI.YAML", True),
        ("package.json", False),
        ("docker-compose.yml", False),
        ("mi-openapi.yaml", False),
        ("openapi.txt", False),
    ],
)
def test_solo_acepta_rutas_de_especificacion(nombre: str, aceptado: bool) -> None:
    assert isinstance(OPENAPI, PathAwareParser)
    assert OPENAPI.accepts_path(PurePosixPath(nombre)) is aceptado


def test_claims_exige_la_clave_de_version() -> None:
    assert OPENAPI.stack == "openapi"
    assert OPENAPI.extensions == frozenset({".json", ".yaml", ".yml"})
    assert OPENAPI.claims(PurePosixPath("openapi.yaml"), "openapi: 3.0.3\n")
    assert OPENAPI.claims(PurePosixPath("swagger.json"), '{"swagger":"2.0"}')
    assert not OPENAPI.claims(PurePosixPath("openapitools.json"), '{"generator-cli": {}}')
    assert not OPENAPI.claims(PurePosixPath("package.json"), '{"openapi":"3.0.3"}')


def test_documento_que_no_es_una_especificacion() -> None:
    casos = [
        ("openapi.json", "{", "JSON inválido"),
        ("openapi.json", "[]", "la especificación no es un objeto"),
        ("openapi.json", '{"openapi": "2.5.0"}', "no es OpenAPI 3.0/3.1 ni Swagger 2.0"),
        ("openapi.json", '{"openapi": "4.0.0"}', "no es OpenAPI 3.0/3.1 ni Swagger 2.0"),
        ("openapi.json", '{"swagger": "1.2"}', "no es OpenAPI 3.0/3.1 ni Swagger 2.0"),
        ("openapi.yaml", "openapi: [3\n", "YAML inválido"),
        ("openapi.yaml", "openapi: 3.0.3\n---\nopenapi: 3.0.3\n", "YAML inválido"),
    ]
    for archivo, texto, motivo in casos:
        with pytest.raises(ParseFailure) as fallo:
            OPENAPI.parse(PurePosixPath(archivo), texto)
        assert fallo.value.reason == motivo
        assert fallo.value.line >= 1


@pytest.mark.parametrize(
    ("archivo", "texto"),
    [
        ("openapi.yaml", "openapi: 3.1.0\ninfo: {title: x}\n"),
        ("openapi.json", '{"openapi": "3.0.3", "components": {"schemas": []}}'),
        ("swagger.yaml", "swagger: 2.0\n"),
        ("swagger.json", '{"swagger": "2.0", "definitions": {}}'),
    ],
)
def test_especificacion_sin_esquemas_es_un_aviso(archivo: str, texto: str) -> None:
    resultado = OPENAPI.parse(PurePosixPath(archivo), texto)
    assert resultado.tables == []
    assert resultado.warnings == [f"{archivo}: la especificación no declara esquemas"]


def test_el_modulo_no_usa_red_archivos_ni_cargadores_inseguros() -> None:
    fuente = inspect.getsource(openapi)
    assert "yaml.safe_load(" in fuente
    for prohibido in (
        "yaml.load(",
        "unsafe_load",
        "full_load",
        "FullLoader",
        "UnsafeLoader",
        "urllib",
        "http.client",
        "httpx",
        "requests",
        "socket",
        "subprocess",
        "open(",
    ):
        assert prohibido not in fuente, prohibido


@pytest.mark.parametrize(
    "etiqueta",
    [
        "!!python/object/apply:os.system ['touch {centinela}']",
        "!!python/object/new:subprocess.Popen [['touch', '{centinela}']]",
        "!!python/name:os.system",
        "!personalizada valor",
        "!!binary aGVmZXN0bw==",
    ],
)
def test_yaml_con_etiqueta_se_rechaza_sin_ejecutar(etiqueta: str, tmp_path: Path) -> None:
    centinela = tmp_path / "EJECUTADO"
    texto = (
        "openapi: 3.0.3\n"
        "components:\n"
        "  schemas:\n"
        "    Cosa:\n"
        "      type: object\n"
        "      properties:\n"
        "        id: {type: string}\n"
        f"        x: {etiqueta.format(centinela=centinela)}\n"
    )
    fallo = _falla_rapido(YAML, texto)
    assert (fallo.line, fallo.reason) == (8, "etiqueta YAML explícita, no se admite")
    assert not centinela.exists()

    # de punta a punta: el scanner lo deja como aviso y no hay tablas
    origen = tmp_path / "origen"
    origen.mkdir()
    (origen / "openapi.yaml").write_text(texto, encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        scan(origen, parsers=[OPENAPI])
    assert error.value.code == "sin_esquemas"
    assert error.value.message == "no se encontraron esquemas en el origen (1 avisos)"
    assert not centinela.exists()


def test_safe_load_sigue_siendo_la_segunda_barrera(monkeypatch: pytest.MonkeyPatch) -> None:
    """Aunque la revisión de tokens no existiera, `safe_load` no construye objetos Python."""
    monkeypatch.setattr(openapi.yaml, "scan", lambda *args, **kwargs: iter(()))
    fallo = _falla_rapido(YAML, "openapi: 3.0.3\nx: !!python/object/apply:os.getcwd []\n")
    assert fallo.reason == "YAML inválido"


def test_bomba_de_alias_yaml_queda_acotada() -> None:
    niveles = ["a: &a [x, x, x, x, x, x, x, x, x]\n"]
    for i in range(1, 10):
        anterior, actual = chr(96 + i), chr(97 + i)
        niveles.append(f"{actual}: &{actual} [{', '.join([f'*{anterior}'] * 9)}]\n")
    fallo = _falla_rapido(YAML, "openapi: 3.0.3\n" + "".join(niveles))
    assert fallo.reason == "más de 64 alias YAML"


def test_alias_bajo_el_tope_se_admiten() -> None:
    texto = "openapi: 3.0.3\nx-base: &base {type: string}\nx-uso: [*base, *base]\n"
    assert OPENAPI.parse(YAML, texto).warnings == [
        "openapi.yaml: la especificación no declara esquemas"
    ]


def test_clave_de_fusion_yaml_se_rechaza() -> None:
    base = "a: &a {k1: 1, k2: 2}\n"
    capas = "".join(f"b{i}: &b{i}\n  <<: [*a, *a]\n" for i in range(3))
    fallo = _falla_rapido(YAML, "openapi: 3.0.3\n" + base + capas)
    assert (fallo.line, fallo.reason) == (4, "clave de fusión YAML, no se admite")


@pytest.mark.parametrize(
    ("rel", "texto"),
    [
        (YAML, "openapi: 3.0.3\nx: " + "[" * 100_000),
        (YAML, "openapi: 3.0.3\nx:\n  " + "- " * 100_000 + "a\n"),
        (YAML, "openapi: 3.0.3\nx: " + "{a: " * 100_000),
        (JSON, '{"openapi": "3.0.3", "x": ' + "[" * 100_000 + "]" * 100_000 + "}"),
    ],
)
def test_anidamiento_excesivo_se_rechaza_rapido(rel: PurePosixPath, texto: str) -> None:
    assert _falla_rapido(rel, texto).reason == "anidamiento excesivo"


def test_texto_sobre_el_tope_no_se_interpreta(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setattr(openapi, "MAX_CHARS", 20)
    fallo = _falla_rapido(JSON, json.dumps({"openapi": "3.0.3", "info": {"title": "x"}}))
    assert fallo.reason == "supera el tope de 20 caracteres"
```

Verificación:
- `--rojo` con el test recién creado (falla al importar `hefesto_data.importer.parsers.openapi`).
- `uv run --directory data-py --extra importer pytest tests/importer/test_importer_openapi_carga.py` → `32 passed`
  en menos de 5 s (si tarda decenas de segundos, la revisión de tokens no está cortando el anidamiento).
- `uv run --directory data-py --extra importer mypy` → `Success`.
- `uv run --directory data-py --extra importer bandit -q -r src` → sin hallazgos.

Criterios de aceptación: ningún caso con etiqueta crea el archivo centinela; los cuatro casos de anidamiento y la
bomba de alias terminan en menos de 10 s cada uno; `OPENAPI` todavía **no** está en `DEFAULT_PARSERS`.

## Tarea 3: de esquemas a tablas (`openapi.py`, segunda mitad)

Archivo: `data-py/src/hefesto_data/importer/parsers/openapi.py` — se completa con el extractor. Archivo final de
referencia (reemplaza al de la Tarea 2; lo nuevo es `_key`, `_Omit`, `_Scalar`, `_TableRef`, `_Object`,
`_Extractor`, `_is_null_schema`, `_is_list_of_tables`, las constantes de topes y la última línea de `parse`):

```python
"""Parser de especificaciones OpenAPI 3.0/3.1 y Swagger 2.0, en JSON o YAML.

Lee `components.schemas` (o `definitions`): cada esquema objeto con propiedad `id` es una tabla y
sus propiedades son columnas. Un `$ref` a otra tabla es una clave foránea. Solo se resuelven
referencias internas (`#/...`): nunca se abre una URL ni otro archivo. El documento no es confiable:
YAML sin etiquetas, sin claves de fusión y con alias acotados; todo el recorrido tiene un tope de
pasos.
"""

import json
import math
import re
from dataclasses import dataclass, field
from itertools import islice
from pathlib import PurePosixPath
from typing import Any

import yaml

from hefesto_data.importer.parsers.base import (
    Column,
    DefaultValue,
    ForeignKey,
    ParseFailure,
    ParseResult,
    Table,
    column,
    table,
)

MAX_CHARS = 2 * 1024 * 1024
MAX_ALIASES = 64
MAX_DEPTH = 64
MAX_STEPS = 200_000
MAX_SCHEMAS = 500
MAX_PROPERTIES = 300
MAX_ENUM_VALUES = 200
MAX_VALUE_CHARS = 100
MAX_REF_CHARS = 200
MAX_REF_HOPS = 16
MAX_COMPOSITION_DEPTH = 8
MAX_WARNINGS = 200
_MAX_INT = 2**63

_FILE_NAME = re.compile(r"^(?:openapi|swagger)[\w.-]*\.(?:json|ya?ml)$", re.ASCII | re.IGNORECASE)
_VERSION_KEY = re.compile(r"""(?:^|[{,\s])["']?(?:openapi|swagger)["']?\s*:""")
# 40 caracteres: en snake_case (un `_` por joroba) nunca pasa de los 63 del identificador del IR.
_NAME = re.compile(r"^[A-Za-z][A-Za-z0-9_]{0,39}$", re.ASCII)
_STRING_FORMATS = {"uuid": "uuid", "email": "email", "date": "date", "date-time": "datetime"}
_ID_TYPES = frozenset({"uuid", "int", "bigint", "string"})
_COMPOSERS = ("allOf", "anyOf", "oneOf")


def _key(name: str) -> str:
    """El nombre como lo verá el sintetizador (snake_case en minúscula)."""
    return re.sub(r"(?<=[a-z0-9])(?=[A-Z])", "_", name).lower()


class _Omit(Exception):
    """La propiedad no se puede convertir en columna; `reason` es una plantilla propia."""

    def __init__(self, reason: str) -> None:
        super().__init__(reason)
        self.reason = reason


@dataclass
class _Scalar:
    raw_type: str
    nullable: bool = False
    default: DefaultValue = None
    enum_values: list[str] | None = None
    length: int | None = None


@dataclass
class _TableRef:
    name: str
    nullable: bool = False


@dataclass
class _Object:
    properties: dict[str, Any] = field(default_factory=dict)
    required: set[str] = field(default_factory=set)


_YAML_OPENERS = (
    yaml.BlockMappingStartToken,
    yaml.BlockSequenceStartToken,
    yaml.FlowMappingStartToken,
    yaml.FlowSequenceStartToken,
)
_YAML_CLOSERS = (yaml.BlockEndToken, yaml.FlowMappingEndToken, yaml.FlowSequenceEndToken)


def _load_yaml(text: str) -> object:
    """Revisa los tokens antes de construir nada y recién después llama a `yaml.safe_load`."""
    aliases = 0
    depth = 0
    try:
        for token in yaml.scan(text, Loader=yaml.SafeLoader):
            line = token.start_mark.line + 1
            if isinstance(token, _YAML_OPENERS):
                depth += 1
                if depth > MAX_DEPTH:
                    raise ParseFailure(line, "anidamiento excesivo")
            elif isinstance(token, _YAML_CLOSERS):
                depth -= 1
            if isinstance(token, yaml.TagToken):
                raise ParseFailure(line, "etiqueta YAML explícita, no se admite")
            if isinstance(token, yaml.ScalarToken) and token.plain and token.value == "<<":
                raise ParseFailure(line, "clave de fusión YAML, no se admite")
            if isinstance(token, yaml.AliasToken):
                aliases += 1
                if aliases > MAX_ALIASES:
                    raise ParseFailure(line, f"más de {MAX_ALIASES} alias YAML")
        return yaml.safe_load(text)
    except yaml.YAMLError as error:
        mark = getattr(error, "problem_mark", None)
        raise ParseFailure(1 if mark is None else mark.line + 1, "YAML inválido") from None
    except ValueError:  # un entero con más dígitos de los que Python convierte
        raise ParseFailure(1, "YAML inválido") from None


def _load(rel: PurePosixPath, text: str) -> object:
    if len(text) > MAX_CHARS:
        raise ParseFailure(1, f"supera el tope de {MAX_CHARS} caracteres")
    try:
        if rel.suffix.lower() == ".json":
            try:
                return json.loads(text)
            except json.JSONDecodeError as error:
                raise ParseFailure(error.lineno, "JSON inválido") from None
            except ValueError:  # un entero con más dígitos de los que Python convierte
                raise ParseFailure(1, "JSON inválido") from None
        return _load_yaml(text)
    except RecursionError:
        raise ParseFailure(1, "anidamiento excesivo") from None


def _schemas_of(document: object) -> tuple[dict[str, Any], str]:
    """Los esquemas con nombre y el prefijo de sus `$ref` internos."""
    if not isinstance(document, dict):
        raise ParseFailure(1, "la especificación no es un objeto")
    version = document.get("openapi")
    if isinstance(version, str) and version.startswith(("3.0.", "3.1.")):
        components = document.get("components")
        schemas = components.get("schemas") if isinstance(components, dict) else None
        prefix = "#/components/schemas/"
    elif document.get("swagger") in ("2.0", 2.0):  # YAML sin comillas lo lee como número
        schemas = document.get("definitions")
        prefix = "#/definitions/"
    else:
        raise ParseFailure(1, "no es OpenAPI 3.0/3.1 ni Swagger 2.0")
    return (schemas if isinstance(schemas, dict) else {}), prefix


class _Extractor:
    def __init__(self, rel: PurePosixPath, schemas: dict[str, Any], prefix: str) -> None:
        self.rel = rel
        self.schemas = schemas
        self.prefix = prefix
        self.steps = 0
        self.silenced = 0
        self.result = ParseResult()
        self.objects: dict[str, _Object] = {}
        self.id_columns: dict[str, _Scalar] = {}

    def _step(self, cost: int = 1) -> None:
        """Todo recorrido paga acá: acota el trabajo y el tamaño de lo que se emite."""
        self.steps += cost
        if self.steps > MAX_STEPS:
            raise ParseFailure(1, f"la especificación supera el tope de {MAX_STEPS} pasos")

    def _warn(self, message: str) -> None:
        if len(self.result.warnings) < MAX_WARNINGS:
            self.result.warnings.append(f"{self.rel}: {message}")
        else:
            self.silenced += 1

    def _target(self, ref: object) -> str:
        if not isinstance(ref, str) or not ref.startswith("#/"):
            raise _Omit("$ref externo, no se resuelve")
        name = ref.removeprefix(self.prefix) if len(ref) <= MAX_REF_CHARS else ""
        if not ref.startswith(self.prefix) or name not in self.schemas:
            raise _Omit("$ref interno sin destino")
        return name

    def _compose(self, schema: object, seen: frozenset[str], depth: int) -> _Object:
        """Propiedades y `required` de un esquema objeto, plegando `allOf`."""
        self._step()
        merged = _Object()
        if not isinstance(schema, dict) or depth > MAX_COMPOSITION_DEPTH:
            return merged
        ref = schema.get("$ref")
        if ref is not None:
            try:
                name = self._target(ref)
            except _Omit:
                return merged
            if name in seen:
                return merged
            return self._compose(self.schemas[name], seen | {name}, depth + 1)
        members = schema.get("allOf")
        for member in members if isinstance(members, list) else []:
            part = self._compose(member, seen, depth + 1)
            self._step(len(part.properties) + len(part.required))
            merged.properties.update(part.properties)
            merged.required |= part.required
        properties = schema.get("properties")
        if isinstance(properties, dict):
            self._step(len(properties))
            merged.properties.update(properties)
        required = schema.get("required")
        if isinstance(required, list):
            self._step(len(required))
            merged.required |= {r for r in required if isinstance(r, str)}
        return merged

    def _resolve(self, schema: object, tables: frozenset[str]) -> _Scalar | _TableRef:
        nullable = False
        named: str | None = None
        seen: set[str] = set()
        for _ in range(MAX_REF_HOPS):
            self._step()
            if not isinstance(schema, dict):
                raise _Omit("esquema no interpretable")
            if "$ref" in schema:
                name = self._target(schema["$ref"])
                if name in tables:
                    return _TableRef(name, nullable)
                if name in seen:
                    raise _Omit("$ref circular")
                seen.add(name)
                named = name
                schema = self.schemas[name]
                continue
            composer = next((k for k in _COMPOSERS if isinstance(schema.get(k), list)), None)
            if composer is None:
                break
            nullable = nullable or schema.get("nullable") is True
            self._step(len(schema[composer]))
            members = [m for m in schema[composer] if not _is_null_schema(m)]
            nullable = nullable or len(members) != len(schema[composer])
            if len(members) != 1:
                return _Scalar("json", nullable)
            schema = members[0]
        else:
            raise _Omit("cadena de $ref demasiado larga")
        scalar = self._scalar(schema, named)
        scalar.nullable = scalar.nullable or nullable
        return scalar

    def _scalar(self, schema: dict[str, Any], named: str | None) -> _Scalar:
        kind = schema.get("type")
        nullable = schema.get("nullable") is True or schema.get("x-nullable") is True
        if isinstance(kind, list):
            kinds = [k for k in kind[:8] if k != "null"]
            nullable = nullable or len(kinds) != len(kind[:8])
            kind = kinds[0] if len(kinds) == 1 and len(kind) <= 8 else None
        fmt = schema.get("format")
        result = _Scalar("json", nullable)
        if kind == "string":
            result.raw_type = (
                _STRING_FORMATS.get(fmt, "string") if isinstance(fmt, str) else "string"
            )
            length = schema.get("maxLength")
            if result.raw_type == "string" and type(length) is int and 1 <= length <= 65535:
                result.length = length
        elif kind == "integer":
            result.raw_type = "bigint" if fmt == "int64" else "int"
        elif kind == "number":
            result.raw_type = "float" if fmt in ("float", "double") else "decimal"
        elif kind == "boolean":
            result.raw_type = "boolean"
        values = schema.get("enum")
        if (
            kind == "string"
            and isinstance(values, list)
            and 0 < len(values) <= MAX_ENUM_VALUES
            and all(isinstance(v, str) and len(v) <= MAX_VALUE_CHARS for v in values)
        ):
            self._step(len(values))
            result.raw_type, result.enum_values, result.length = "enum", list(values), None
            if named is not None and _NAME.fullmatch(named):
                self.result.enums.setdefault(named, list(values))
        default = schema.get("default")
        if result.raw_type != "json" and (
            (isinstance(default, str) and len(default) <= MAX_VALUE_CHARS)
            or (isinstance(default, int) and -_MAX_INT <= default < _MAX_INT)
            or (isinstance(default, float) and math.isfinite(default))
        ):
            result.default = default
        return result

    def run(self) -> ParseResult:
        if not self.schemas:
            self._warn("la especificación no declara esquemas")
            return self.result
        unusable = 0
        taken: dict[str, str] = {}
        for position, (name, schema) in enumerate(self.schemas.items()):
            if position >= MAX_SCHEMAS:
                self._warn(f"se alcanzó el tope de {MAX_SCHEMAS} esquemas; el resto no se leyó")
                break
            if not isinstance(name, str) or _NAME.fullmatch(name) is None:
                unusable += 1
                continue
            composed = self._compose(schema, frozenset({name}), 0)
            if not composed.properties:
                continue
            if _key(name) in taken:
                self._warn(f"el esquema {name} repite el nombre de {taken[_key(name)]}, se omitió")
                continue
            try:
                identifier = self._resolve(composed.properties.get("id"), frozenset())
            except _Omit:
                identifier = None
            if not isinstance(identifier, _Scalar) or identifier.raw_type not in _ID_TYPES:
                self._warn(
                    f"el esquema {name} no tiene una propiedad id escalar, no se trata como tabla"
                )
                continue
            taken[_key(name)] = name
            self.objects[name] = composed
            self.id_columns[name] = identifier
        if unusable:
            self._warn(f"{unusable} esquemas con nombre no utilizable, se omitieron")
        tables = frozenset(self.objects)
        for name, composed in self.objects.items():
            self.result.tables.append(self._table(name, composed, tables))
        if self.silenced:
            self.result.warnings.append(f"{self.rel}: se omitieron {self.silenced} avisos más")
        return self.result

    def _table(self, name: str, composed: _Object, tables: frozenset[str]) -> Table:
        tabla = table(name, self.rel.as_posix(), None)
        columns: dict[str, Column] = {}
        declared = {
            _key(p)
            for p in islice(composed.properties, MAX_PROPERTIES)
            if isinstance(p, str) and _NAME.fullmatch(p)
        }
        pending: list[tuple[str, _TableRef, bool]] = []
        unusable = 0
        for position, (prop, schema) in enumerate(composed.properties.items()):
            if position >= MAX_PROPERTIES:
                self._warn(f"{name}: se alcanzó el tope de {MAX_PROPERTIES} propiedades")
                break
            if not isinstance(prop, str) or _NAME.fullmatch(prop) is None:
                unusable += 1
                continue
            where = f"{name}.{prop}"
            if _key(prop) in columns:
                self._warn(f"{where}: nombre de columna repetido, se omitió")
                continue
            if _is_list_of_tables(schema, self._target, tables):
                continue  # el lado «muchos» de una relación: la FK vive en la otra tabla
            try:
                resolved = self._resolve(schema, tables)
            except _Omit as omitted:
                self._warn(f"{where}: {omitted.reason}; se omitió la propiedad")
                continue
            optional = prop not in composed.required
            if isinstance(resolved, _TableRef):
                pending.append((prop, resolved, optional))
                if _key(f"{prop}_id") not in declared:
                    self._foreign_column(columns, prop, resolved, optional)
                continue
            primary = prop == "id"
            columns[_key(prop)] = column(
                prop,
                resolved.raw_type,
                nullable=not primary and (optional or resolved.nullable),
                primary=primary,
                default=resolved.default,
                enum_values=resolved.enum_values,
                length=resolved.length,
            )
        if unusable:
            self._warn(f"{name}: {unusable} propiedades con nombre no utilizable, se omitieron")
        for prop, ref, optional in pending:
            # la propiedad hermana <prop>_id / <prop>Id, si se declaró, ya es la columna
            self._foreign_column(columns, prop, ref, optional)
            foreign_key: ForeignKey = {
                "columns": [columns[_key(f"{prop}_id")]["name"]],
                "ref_table": ref.name,
                "ref_columns": ["id"],
                "on_delete": None,
            }
            if foreign_key not in tabla["foreign_keys"]:
                tabla["foreign_keys"].append(foreign_key)
        tabla["columns"] = list(columns.values())
        return tabla

    def _foreign_column(
        self, columns: dict[str, Column], prop: str, ref: _TableRef, optional: bool
    ) -> None:
        if _key(f"{prop}_id") in columns:
            return
        target = self.id_columns[ref.name]
        columns[_key(f"{prop}_id")] = column(
            f"{prop}_id",
            target.raw_type,
            nullable=optional or ref.nullable,
            length=target.length,
        )


def _is_null_schema(schema: object) -> bool:
    return isinstance(schema, dict) and schema.get("type") == "null"


def _is_list_of_tables(schema: object, target: Any, tables: frozenset[str]) -> bool:
    if not isinstance(schema, dict) or schema.get("type") != "array":
        return False
    items = schema.get("items")
    if not isinstance(items, dict) or "$ref" not in items:
        return False
    try:
        return bool(target(items["$ref"]) in tables)
    except _Omit:
        return False


class OpenApiParser:
    stack = "openapi"
    extensions = frozenset({".json", ".yaml", ".yml"})

    def accepts_path(self, rel: PurePosixPath) -> bool:
        return _FILE_NAME.fullmatch(rel.name) is not None

    def claims(self, rel: PurePosixPath, text: str) -> bool:
        return self.accepts_path(rel) and _VERSION_KEY.search(text) is not None

    def parse(self, rel: PurePosixPath, text: str) -> ParseResult:
        schemas, prefix = _schemas_of(_load(rel, text))
        return _Extractor(rel, schemas, prefix).run()


OPENAPI = OpenApiParser()
```

Reglas que el extractor debe cumplir aunque no se copie la referencia: las «Decisiones» 2 a 5 y 7; **todo**
recorrido paga en `_step` (una llamada por esquema compuesto, una por salto de `$ref`, el largo de cada lista de
composición, de cada `properties`/`required` plegado y de cada enum aceptado) y al pasar `MAX_STEPS` se lanza
`ParseFailure(1, "la especificación supera el tope de 200000 pasos")`; los avisos llevan el prefijo `{rel}: ` y
solo citan nombres que pasaron `_NAME`; pasado `MAX_WARNINGS` se cuentan y se cierra con
`{rel}: se omitieron N avisos más`.

Tests nuevos:
- `data-py/tests/importer/test_importer_openapi.py`:

```python
import json
from pathlib import PurePosixPath
from typing import Any

import pytest

from hefesto_data.importer.parsers.openapi import OPENAPI


def _spec(schemas: dict[str, Any], version: str = "3.0.3") -> str:
    return json.dumps({"openapi": version, "components": {"schemas": schemas}})


def _parse(schemas: dict[str, Any], version: str = "3.0.3") -> Any:
    return OPENAPI.parse(PurePosixPath("openapi.json"), _spec(schemas, version))


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


ID = {"type": "string", "format": "uuid"}


@pytest.mark.parametrize(
    ("esquema", "raw_type", "extra"),
    [
        ({"type": "string"}, "string", {}),
        ({"type": "string", "maxLength": 40}, "string", {"length": 40}),
        ({"type": "string", "maxLength": 0}, "string", {"length": None}),
        ({"type": "string", "format": "uuid"}, "uuid", {}),
        ({"type": "string", "format": "email", "maxLength": 80}, "email", {"length": None}),
        ({"type": "string", "format": "date"}, "date", {}),
        ({"type": "string", "format": "date-time"}, "datetime", {}),
        ({"type": "string", "format": "password"}, "string", {}),
        ({"type": "integer"}, "int", {}),
        ({"type": "integer", "format": "int32"}, "int", {}),
        ({"type": "integer", "format": "int64"}, "bigint", {}),
        ({"type": "number"}, "decimal", {}),
        ({"type": "number", "format": "double"}, "float", {}),
        ({"type": "boolean", "default": False}, "boolean", {"default": False}),
        ({"type": "array", "items": {"type": "string"}}, "json", {}),
        ({"type": "object", "properties": {"a": {"type": "string"}}}, "json", {}),
        ({}, "json", {}),
        (
            {"type": "string", "enum": ["a", "b"], "default": "a"},
            "enum",
            {"enum_values": ["a", "b"], "default": "a"},
        ),
        ({"type": "integer", "enum": [1, 2]}, "int", {"enum_values": None}),
        ({"type": "string", "default": {"no": "escalar"}}, "string", {"default": None}),
    ],
)
def test_tipos_normalizados(esquema: dict[str, Any], raw_type: str, extra: dict[str, Any]) -> None:
    resultado = _parse({"Cosa": {"type": "object", "properties": {"id": ID, "campo": esquema}}})
    columna = _columnas(resultado.tables[0])["campo"]
    assert columna["raw_type"] == raw_type
    for clave, valor in extra.items():
        assert columna[clave] == valor
    assert set(columna) == {
        "name", "raw_type", "nullable", "primary", "unique", "default",
        "enum_values", "length", "precision", "scale",
    }  # fmt: skip


def test_required_decide_nullable_y_id_es_la_primaria() -> None:
    resultado = _parse(
        {
            "Persona": {
                "type": "object",
                "required": ["nombre", "apodo"],
                "properties": {
                    "id": {"type": "integer", "format": "int64"},
                    "nombre": {"type": "string"},
                    "apodo": {"type": "string", "nullable": True},
                    "edad": {"type": "integer"},
                },
            }
        }
    )
    tabla = resultado.tables[0]
    assert tabla["name"] == "Persona"
    assert tabla["source"] == {"file": "openapi.json", "line": None}
    cols = _columnas(tabla)
    assert (cols["id"]["primary"], cols["id"]["nullable"], cols["id"]["raw_type"]) == (
        True,
        False,
        "bigint",
    )
    assert [cols[n]["nullable"] for n in ("nombre", "apodo", "edad")] == [False, True, True]
    assert resultado.warnings == []


def test_openapi_31_tipo_lista_con_null_y_anyof() -> None:
    resultado = _parse(
        {
            "Otra": {"type": "object", "properties": {"id": ID}},
            "Cosa": {
                "type": "object",
                "required": ["id", "nota", "otra", "mixto"],
                "properties": {
                    "id": ID,
                    "nota": {"type": ["string", "null"], "maxLength": 10},
                    "otra": {"anyOf": [{"$ref": "#/components/schemas/Otra"}, {"type": "null"}]},
                    "mixto": {"oneOf": [{"type": "string"}, {"type": "integer"}]},
                },
            },
        },
        version="3.1.0",
    )
    tabla = {t["name"]: t for t in resultado.tables}["Cosa"]
    cols = _columnas(tabla)
    assert (cols["nota"]["raw_type"], cols["nota"]["nullable"], cols["nota"]["length"]) == (
        "string",
        True,
        10,
    )
    assert (cols["otra_id"]["raw_type"], cols["otra_id"]["nullable"]) == ("uuid", True)
    assert (cols["mixto"]["raw_type"], cols["mixto"]["nullable"]) == ("json", False)


def test_ref_a_otra_tabla_es_clave_foranea() -> None:
    resultado = _parse(
        {
            "Autor": {"type": "object", "properties": {"id": {"type": "integer"}}},
            "Libro": {
                "type": "object",
                "required": ["id", "autor"],
                "properties": {
                    "id": ID,
                    "autor": {"$ref": "#/components/schemas/Autor"},
                    "titulo": {"type": "string"},
                    "editor": {"allOf": [{"$ref": "#/components/schemas/Autor"}]},
                    "editorId": {"type": "integer", "format": "int64"},
                    "padre": {"$ref": "#/components/schemas/Libro"},
                    "autores": {"type": "array", "items": {"$ref": "#/components/schemas/Autor"}},
                },
            },
        }
    )
    libro = {t["name"]: t for t in resultado.tables}["Libro"]
    assert [c["name"] for c in libro["columns"]] == [
        "id",
        "autor_id",
        "titulo",
        "editorId",
        "padre_id",
    ]
    cols = _columnas(libro)
    assert (cols["autor_id"]["raw_type"], cols["autor_id"]["nullable"]) == ("int", False)
    assert (cols["editorId"]["raw_type"], cols["padre_id"]["raw_type"]) == ("bigint", "uuid")
    assert cols["padre_id"]["nullable"] is True
    assert libro["foreign_keys"] == [
        {"columns": ["autor_id"], "ref_table": "Autor", "ref_columns": ["id"], "on_delete": None},
        {"columns": ["editorId"], "ref_table": "Autor", "ref_columns": ["id"], "on_delete": None},
        {"columns": ["padre_id"], "ref_table": "Libro", "ref_columns": ["id"], "on_delete": None},
    ]
    assert resultado.warnings == []


def test_ref_a_enum_y_a_alias_escalar() -> None:
    resultado = _parse(
        {
            "Estado": {"type": "string", "enum": ["abierto", "cerrado"]},
            "Rut": {"type": "string", "maxLength": 12},
            "Caso": {
                "type": "object",
                "properties": {
                    "id": ID,
                    "estado": {"$ref": "#/components/schemas/Estado"},
                    "rut": {"$ref": "#/components/schemas/Rut"},
                },
            },
        }
    )
    assert [t["name"] for t in resultado.tables] == ["Caso"]
    cols = _columnas(resultado.tables[0])
    assert (cols["estado"]["raw_type"], cols["estado"]["enum_values"]) == (
        "enum",
        ["abierto", "cerrado"],
    )
    assert (cols["rut"]["raw_type"], cols["rut"]["length"]) == ("string", 12)
    assert resultado.enums == {"Estado": ["abierto", "cerrado"]}
    assert resultado.tables[0]["foreign_keys"] == []


def test_allof_hereda_propiedades_y_required() -> None:
    resultado = _parse(
        {
            "Base": {
                "type": "object",
                "required": ["id"],
                "properties": {"id": ID, "creado": {"type": "string", "format": "date-time"}},
            },
            "Perro": {
                "allOf": [
                    {"$ref": "#/components/schemas/Base"},
                    {
                        "type": "object",
                        "required": ["nombre"],
                        "properties": {"nombre": {"type": "string"}},
                    },
                ]
            },
        }
    )
    perro = {t["name"]: t for t in resultado.tables}["Perro"]
    assert [(c["name"], c["nullable"]) for c in perro["columns"]] == [
        ("id", False),
        ("creado", True),
        ("nombre", False),
    ]


def test_swagger_2_lee_definitions_en_json_y_en_yaml() -> None:
    documento = {
        "swagger": "2.0",
        "definitions": {
            "Cliente": {
                "type": "object",
                "properties": {
                    "id": {"type": "integer"},
                    "tel": {"type": "string", "x-nullable": True},
                },
            },
            "Pedido": {
                "type": "object",
                "required": ["cliente"],
                "properties": {
                    "id": {"type": "integer"},
                    "cliente": {"$ref": "#/definitions/Cliente"},
                },
            },
        },
    }
    en_json = OPENAPI.parse(PurePosixPath("swagger.json"), json.dumps(documento))
    en_yaml = OPENAPI.parse(
        PurePosixPath("swagger.yaml"),
        "swagger: 2.0\n"
        "definitions:\n"
        "  Cliente:\n"
        "    type: object\n"
        "    properties:\n"
        "      id: {type: integer}\n"
        "      tel: {type: string, x-nullable: true}\n"
        "  Pedido:\n"
        "    type: object\n"
        "    required: [cliente]\n"
        "    properties:\n"
        "      id: {type: integer}\n"
        "      cliente: {$ref: '#/definitions/Cliente'}\n",
    )
    for resultado, archivo in ((en_json, "swagger.json"), (en_yaml, "swagger.yaml")):
        tablas = {t["name"]: t for t in resultado.tables}
        assert list(tablas) == ["Cliente", "Pedido"]
        assert tablas["Pedido"]["source"]["file"] == archivo
        assert tablas["Pedido"]["foreign_keys"][0]["ref_table"] == "Cliente"
        assert _columnas(tablas["Cliente"])["tel"]["nullable"] is True
    # un $ref con el prefijo de OpenAPI 3 no existe en Swagger 2
    documento["definitions"]["Pedido"]["properties"]["cliente"] = {
        "$ref": "#/components/schemas/Cliente"
    }
    resultado = OPENAPI.parse(PurePosixPath("swagger.json"), json.dumps(documento))
    assert resultado.warnings == [
        "swagger.json: Pedido.cliente: $ref interno sin destino; se omitió la propiedad"
    ]


def test_esquemas_sin_id_o_con_nombre_raro_no_son_tablas() -> None:
    resultado = _parse(
        {
            "Error": {"type": "object", "properties": {"mensaje": {"type": "string"}}},
            "Rara": {"type": "object", "properties": {"id": {"type": "object"}}},
            "con-guion": {"type": "object", "properties": {"id": ID}},
            "Api.V1.Cosa": {"type": "object", "properties": {"id": ID}},
            "Buena": {
                "type": "object",
                "properties": {"id": ID, "x-y": {"type": "string"}, "ok": {"type": "string"}},
            },
            "buena": {"type": "object", "properties": {"id": ID}},
            "Lista": {"type": "array", "items": {"type": "string"}},
        }
    )
    assert [t["name"] for t in resultado.tables] == ["Buena"]
    assert [c["name"] for c in resultado.tables[0]["columns"]] == ["id", "ok"]
    assert resultado.warnings == [
        "openapi.json: el esquema Error no tiene una propiedad id escalar, no se trata como tabla",
        "openapi.json: el esquema Rara no tiene una propiedad id escalar, no se trata como tabla",
        "openapi.json: el esquema buena repite el nombre de Buena, se omitió",
        "openapi.json: 2 esquemas con nombre no utilizable, se omitieron",
        "openapi.json: Buena: 1 propiedades con nombre no utilizable, se omitieron",
    ]
    assert "con-guion" not in json.dumps(resultado.warnings)
```

- `data-py/tests/importer/test_importer_openapi_seguridad.py`:

```python
"""Los $ref de un documento OpenAPI no confiable: nada sale del archivo y todo recorrido termina."""

import builtins
import json
import socket
import time
from pathlib import PurePosixPath
from typing import Any

import pytest

from hefesto_data.importer.parsers import openapi
from hefesto_data.importer.parsers.base import ParseFailure
from hefesto_data.importer.parsers.openapi import OPENAPI

YAML = PurePosixPath("openapi.yaml")
JSON = PurePosixPath("openapi.json")
ID = {"type": "string", "format": "uuid"}
SEGUNDOS = 10.0


def _spec(schemas: dict[str, Any]) -> str:
    return json.dumps({"openapi": "3.0.3", "components": {"schemas": schemas}})


def _falla_rapido(rel: PurePosixPath, texto: str) -> ParseFailure:
    inicio = time.perf_counter()
    with pytest.raises(ParseFailure) as fallo:
        OPENAPI.parse(rel, texto)
    assert time.perf_counter() - inicio < SEGUNDOS
    return fallo.value


@pytest.mark.parametrize(
    "ref",
    [
        "https://evil.example.test/esquemas.yaml#/Cosa",
        "http://169.254.169.254/latest/meta-data",
        "file:///etc/passwd",
        "../secretos/otro.yaml#/components/schemas/Cosa",
        "otro.json",
        "//evil.example.test/x",
        7,
    ],
)
def test_ref_remoto_se_ignora_con_aviso_y_no_abre_nada(
    ref: object, monkeypatch: pytest.MonkeyPatch
) -> None:
    def prohibido(*args: Any, **kwargs: Any) -> Any:
        raise AssertionError("el parser intentó abrir un archivo o una conexión")

    monkeypatch.setattr(builtins, "open", prohibido)
    monkeypatch.setattr(socket, "socket", prohibido)
    monkeypatch.setattr(socket, "create_connection", prohibido)
    monkeypatch.setattr(socket, "getaddrinfo", prohibido)
    resultado = OPENAPI.parse(
        JSON,
        _spec(
            {
                "Cosa": {
                    "type": "object",
                    "properties": {"id": ID, "externo": {"$ref": ref}, "ok": {"type": "string"}},
                },
                "Alias": {"$ref": ref},
            }
        ),
    )
    assert [c["name"] for c in resultado.tables[0]["columns"]] == ["id", "ok"]
    assert resultado.tables[0]["foreign_keys"] == []
    assert resultado.warnings == [
        "openapi.json: Cosa.externo: $ref externo, no se resuelve; se omitió la propiedad"
    ]
    assert "evil" not in json.dumps(resultado.warnings)
    assert "passwd" not in json.dumps(resultado.warnings)


def test_bomba_de_alias_bajo_el_tope_la_corta_el_tope_de_pasos() -> None:
    # 6 niveles × 9 alias = 54 alias (bajo el tope) que se abren en 9^6 composiciones allOf
    niveles = ["    N0: &n0 {type: object, properties: {id: {type: string}}}\n"]
    for i in range(1, 7):
        refs = ", ".join([f"*n{i - 1}"] * 9)
        niveles.append(f"    N{i}: &n{i}\n      allOf: [{refs}]\n")
    texto = "openapi: 3.0.3\ncomponents:\n  schemas:\n" + "".join(niveles)
    fallo = _falla_rapido(YAML, texto)
    assert fallo.reason == "la especificación supera el tope de 200000 pasos"


def test_ciclos_de_ref_terminan() -> None:
    inicio = time.perf_counter()
    resultado = OPENAPI.parse(
        JSON,
        _spec(
            {
                "A": {"$ref": "#/components/schemas/B"},
                "B": {"$ref": "#/components/schemas/A"},
                "Yo": {"$ref": "#/components/schemas/Yo"},
                "C": {"allOf": [{"$ref": "#/components/schemas/D"}]},
                "D": {"allOf": [{"$ref": "#/components/schemas/C"}]},
                "Nodo": {
                    "type": "object",
                    "properties": {
                        "id": ID,
                        "ciclo": {"$ref": "#/components/schemas/A"},
                        "yo": {"$ref": "#/components/schemas/Yo"},
                        "padre": {"$ref": "#/components/schemas/Nodo"},
                        "hijos": {"type": "array", "items": {"$ref": "#/components/schemas/Nodo"}},
                    },
                },
            }
        ),
    )
    assert time.perf_counter() - inicio < SEGUNDOS
    assert [t["name"] for t in resultado.tables] == ["Nodo"]
    assert [c["name"] for c in resultado.tables[0]["columns"]] == ["id", "padre_id"]
    assert resultado.warnings == [
        "openapi.json: Nodo.ciclo: $ref circular; se omitió la propiedad",
        "openapi.json: Nodo.yo: $ref circular; se omitió la propiedad",
    ]


def test_cadena_larga_de_alias_se_corta() -> None:
    esquemas: dict[str, Any] = {
        f"E{i}": {"$ref": f"#/components/schemas/E{i + 1}"} for i in range(40)
    }
    esquemas["E40"] = {"type": "string"}
    esquemas["Cosa"] = {
        "type": "object",
        "properties": {"id": ID, "lejos": {"$ref": "#/components/schemas/E0"}},
    }
    resultado = OPENAPI.parse(JSON, _spec(esquemas))
    assert resultado.warnings == [
        "openapi.json: Cosa.lejos: cadena de $ref demasiado larga; se omitió la propiedad"
    ]


def test_topes_de_esquemas_propiedades_y_enum(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setattr(openapi, "MAX_SCHEMAS", 2)
    monkeypatch.setattr(openapi, "MAX_PROPERTIES", 3)
    monkeypatch.setattr(openapi, "MAX_ENUM_VALUES", 2)
    propiedades = {
        "id": ID,
        "e": {"type": "string", "enum": ["a", "b", "c"]},
        "b": {"type": "string"},
        "c": {"type": "string"},
    }
    tabla = {"type": "object", "properties": propiedades}
    resultado = OPENAPI.parse(JSON, _spec({"T1": tabla, "T2": tabla, "T3": tabla}))
    assert [t["name"] for t in resultado.tables] == ["T1", "T2"]
    assert [(c["name"], c["raw_type"]) for c in resultado.tables[0]["columns"]] == [
        ("id", "uuid"),
        ("e", "string"),
        ("b", "string"),
    ]
    assert resultado.warnings == [
        "openapi.json: se alcanzó el tope de 2 esquemas; el resto no se leyó",
        "openapi.json: T1: se alcanzó el tope de 3 propiedades",
        "openapi.json: T2: se alcanzó el tope de 3 propiedades",
    ]


def test_los_avisos_no_citan_valores_del_documento() -> None:
    resultado = OPENAPI.parse(
        JSON,
        _spec(
            {
                "Cosa": {
                    "type": "object",
                    "description": "CENTINELA_4K7",
                    "properties": {
                        "id": ID,
                        "clave": {"type": "string", "default": "CENTINELA_4K7", "example": "x"},
                        "CENTINELA 4K7": {"type": "string"},
                    },
                },
                "CENTINELA-4K7": {"type": "object", "properties": {"id": ID}},
            }
        ),
    )
    assert "CENTINELA" not in json.dumps(resultado.warnings)


def test_valores_gigantes_no_se_copian_al_resumen() -> None:
    largo = "x" * 5000
    resultado = OPENAPI.parse(
        JSON,
        _spec(
            {
                "Grande": {"type": "string", "default": largo, "enum": [largo, "b"]},
                "Cosa": {
                    "type": "object",
                    "properties": {
                        "id": ID,
                        "a": {"$ref": "#/components/schemas/Grande"},
                        "b": {"type": "integer", "default": 2**70},
                        "c": {"type": "string", "default": "corto"},
                        "d": {"$ref": "#/components/schemas/" + largo},
                        "e": {"type": ["string"] * 50},
                    },
                },
            }
        ),
    )
    columnas = {c["name"]: c for c in resultado.tables[0]["columns"]}
    assert (columnas["a"]["raw_type"], columnas["a"]["enum_values"]) == ("string", None)
    assert [columnas[n]["default"] for n in ("a", "b", "c")] == [None, None, "corto"]
    assert columnas["e"]["raw_type"] == "json"
    assert resultado.enums == {}
    assert resultado.warnings == [
        "openapi.json: Cosa.d: $ref interno sin destino; se omitió la propiedad"
    ]
    assert largo not in json.dumps(resultado.tables)


def test_los_avisos_tienen_tope(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setattr(openapi, "MAX_WARNINGS", 3)
    esquemas = {
        f"E{i}": {"type": "object", "properties": {"x": {"type": "string"}}} for i in range(10)
    }
    resultado = OPENAPI.parse(JSON, _spec(esquemas))
    assert len(resultado.warnings) == 4
    assert resultado.warnings[-1] == "openapi.json: se omitieron 7 avisos más"


@pytest.mark.parametrize(
    ("rel", "texto", "motivo"),
    [
        (JSON, '{"openapi": "3.0.3", "x": ' + "9" * 5000 + "}", "JSON inválido"),
        (YAML, "openapi: 3.0.3\nx: " + "9" * 5000 + "\n", "YAML inválido"),
    ],
)
def test_entero_desmesurado_es_documento_invalido(
    rel: PurePosixPath, texto: str, motivo: str
) -> None:
    assert _falla_rapido(rel, texto).reason == motivo


def test_swagger_con_version_que_no_es_texto_no_se_recorre() -> None:
    niveles = ["a: &a [x, x, x, x, x, x, x, x, x]\n"]
    for i in range(1, 7):
        anterior, actual = chr(96 + i), chr(97 + i)
        niveles.append(f"{actual}: &{actual} [{', '.join([f'*{anterior}'] * 9)}]\n")
    fallo = _falla_rapido(YAML, "".join(niveles) + "swagger: *g\n")
    assert fallo.reason == "no es OpenAPI 3.0/3.1 ni Swagger 2.0"
```

Verificación:
- `--rojo` con los dos archivos de test sobre el `openapi.py` de la Tarea 2.
- `uv run --directory data-py --extra importer pytest tests/importer/test_importer_openapi.py tests/importer/test_importer_openapi_seguridad.py tests/importer/test_importer_openapi_carga.py`
  → `76 passed`, en menos de 10 s.
- `uv run --directory data-py --extra importer mypy` → `Success`; `… bandit -q -r src` → sin hallazgos.

Criterios de aceptación: con `builtins.open` y `socket` bloqueados, los siete `$ref` externos se omiten con el
aviso exacto y sin citar el destino; los ciclos y la bomba bajo el tope de alias terminan; ningún valor de más de
100 caracteres llega al resultado.

## Tarea 4: integración al scanner, prioridad y dorado

Archivos:
- `data-py/src/hefesto_data/importer/parsers/__init__.py` — importar `OPENAPI` y agregarlo **al final** de
  `DEFAULT_PARSERS`.
- `data-py/src/hefesto_data/importer/scanner.py` — tres cambios (archivo completo de referencia en
  `referencia/scanner.py`, diff en `referencia/scanner.diff`):
  1. Importar `PathAwareParser` y, tras `_FORBIDDEN_SUFFIXES`:

     ```python
     # Fidelidad de cada fuente de esquema; todo stack que no figura es un ORM.
     _TIERS = {"openapi": 0, "sql": 1}
     _ORM_TIER = 2
     ```
  2. En `_collect`, justo después del filtro por sufijo (`scanner.py:88-89`) y **antes** del tope de archivos:

     ```python
             interesados = [p for p in parsers if sufijo in p.extensions and _accepts_path(p, rel)]
             if not interesados:
                 continue
     ```

     y el bucle final recorre `interesados` (`for parser in interesados: if parser.claims(rel, texto): …`).
  3. Reemplazar el bloque `stacks_orm` (`scanner.py:144-153`) por `candidatos = _prefer_strongest(candidatos, warnings)`
     y agregar:

     ```python
     def _accepts_path(parser: Parser, rel: PurePosixPath) -> bool:
         return not isinstance(parser, PathAwareParser) or parser.accepts_path(rel)


     def _tier(candidate: _Candidate) -> int:
         return _TIERS.get(candidate.parser.stack, _ORM_TIER)


     def _prefer_strongest(candidatos: list[_Candidate], warnings: list[str]) -> list[_Candidate]:
         """Se queda con la fuente más fiel del esquema: ORM, si no .sql, si no OpenAPI."""
         if not candidatos:
             return candidatos
         mejor = max(_tier(c) for c in candidatos)
         elegidos = [c for c in candidatos if _tier(c) == mejor]
         declarados = ", ".join(sorted({c.parser.stack for c in elegidos}))
         for stack, que in (("sql", "archivos .sql"), ("openapi", "especificaciones OpenAPI")):
             descartados = sum(1 for c in candidatos if c.parser.stack == stack)
             if descartados and _TIERS[stack] < mejor:
                 warnings.append(
                     f"se ignoraron {descartados} {que} porque el origen declara "
                     f"su esquema en {declarados}"
                 )
         return elegidos
     ```

     El aviso de los `.sql` debe quedar **byte a byte** como hoy (lo fijan `test_importer_scanner.py` y los dorados
     `nodejs-prisma`, `python-django` y `laravel-legacy`).
- `data-py/src/hefesto_data/importer/synthesizer.py:106` — `"emailfield": "email",` pasa a
  `**dict.fromkeys(("email", "emailfield"), "email"),`.
- `data-py/src/hefesto_data/cli.py:42` — `_IMPORTER_EXTRAS = ("sqlglot", "jsonschema", "yaml")`.
- `data-py/tests/importer/test_importer_cli.py` — `test_import_scan_sin_extra` se parametriza: decorador
  `@pytest.mark.parametrize("ausente", ["sqlglot", "yaml"])`, primer parámetro `ausente: str`, y
  `monkeypatch.setitem(sys.modules, ausente, None)`; la primera línea del docstring pasa a «Sin sqlglot o sin
  PyYAML instalado: error estable con la instrucción, no un `internal`.». El resto del test no cambia.
- `tests/Generador/fixtures/import/openapi/openapi.yaml` — nuevo (origen realista: 3 tablas, enum con nombre y enum
  en línea, `$ref` a tabla, `rut`/`email`/`telefono`, dos DTO sin `id` y un `$ref` externo):

```yaml
openapi: 3.0.3
info:
  title: API de atención de vecinos
  version: 1.4.0
  description: Solicitudes de trámites que ingresan los vecinos por la oficina virtual.
servers:
  - url: https://api.ejemplo.test/v1
paths:
  /vecinos:
    get:
      operationId: listarVecinos
      responses:
        "200":
          description: Lista de vecinos
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/Vecino"
        default:
          $ref: "#/components/responses/Fallo"
    post:
      operationId: crearVecino
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/VecinoNuevo"
      responses:
        "201":
          description: Vecino creado
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Vecino"
  /solicitudes/{id}:
    get:
      operationId: verSolicitud
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        "200":
          description: Una solicitud
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Solicitud"
components:
  responses:
    Fallo:
      description: Error
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Fallo"
  schemas:
    Vecino:
      type: object
      required: [id, rut, nombre, email]
      properties:
        id:
          type: string
          format: uuid
        rut:
          type: string
          maxLength: 12
          example: 11.111.111-1
        nombre:
          type: string
          maxLength: 120
        email:
          type: string
          format: email
        telefono:
          type: string
          maxLength: 20
          nullable: true
        fecha_nacimiento:
          type: string
          format: date
        solicitudes:
          type: array
          items:
            $ref: "#/components/schemas/Solicitud"
    VecinoNuevo:
      type: object
      required: [rut, nombre, email]
      properties:
        rut:
          type: string
        nombre:
          type: string
        email:
          type: string
          format: email
    Tramite:
      type: object
      required: [id, nombre, vigente]
      properties:
        id:
          type: integer
          format: int64
        nombre:
          type: string
          maxLength: 80
        vigente:
          type: boolean
          default: true
        costo:
          type: number
        dias_plazo:
          type: integer
          format: int32
          default: 15
    EstadoSolicitud:
      type: string
      enum: [ingresada, en_revision, resuelta, rechazada]
    Solicitud:
      type: object
      required: [id, vecino, tramite, estado, canal]
      properties:
        id:
          type: string
          format: uuid
        vecino:
          $ref: "#/components/schemas/Vecino"
        tramite:
          $ref: "#/components/schemas/Tramite"
        estado:
          $ref: "#/components/schemas/EstadoSolicitud"
        canal:
          type: string
          enum: [web, presencial, telefono]
          default: web
        detalle:
          type: string
        adjuntos:
          type: array
          items:
            type: string
        ingresada_el:
          type: string
          format: date-time
        externo:
          $ref: "https://ejemplo.test/esquemas/externo.yaml#/Externo"
    Fallo:
      type: object
      required: [codigo, mensaje]
      properties:
        codigo:
          type: string
        mensaje:
          type: string
```

- `data-py/tests/importer/esperados/openapi.json` — dorado: generarlo **una vez** con
  `HEFESTO_ACTUALIZAR_ESPERADOS=1 uv run --directory data-py --extra importer pytest tests/importer/test_importer_scanner_openapi.py -k fixture`,
  abrirlo y contrastarlo con las aserciones del test; debe ser idéntico a `referencia/esperados-openapi.json`
  (317 líneas, sha256 `684b682356eeb313081c57b84e67409b075330b55fe9a004154df36c70c90d38`).
- `data-py/tests/importer/test_importer_scanner_openapi.py` — nuevo:

```python
import builtins
import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer import scanner
from hefesto_data.importer.parsers import DEFAULT_PARSERS
from hefesto_data.importer.parsers.base import ParseResult, column, table
from hefesto_data.importer.parsers.openapi import OPENAPI
from hefesto_data.importer.scanner import scan
from hefesto_data.importer.synthesizer import synthesize

RAIZ_REPO = Path(__file__).resolve().parents[3]
OPENAPI_E2E = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import" / "openapi"

SPEC = (
    '{"openapi": "3.0.3", "components": {"schemas": {"Nota": {"type": "object", '
    '"properties": {"id": {"type": "integer"}, "texto": {"type": "string"}}}}}}'
)


class ParserFalso:
    """Una tabla por archivo, llamada como el archivo."""

    def __init__(self, stack: str, extensions: frozenset[str]):
        self.stack = stack
        self.extensions = extensions
        self.leidos: list[str] = []

    def claims(self, rel: PurePosixPath, text: str) -> bool:
        return True

    def parse(self, rel: PurePosixPath, text: str) -> ParseResult:
        self.leidos.append(rel.as_posix())
        t = table(rel.name.split(".")[0], rel.as_posix(), 1)
        t["columns"] = [column("id", "int", primary=True)]
        return ParseResult(tables=[t])


def _escribir(raiz: Path, rel: str, texto: str = "x") -> None:
    ruta = raiz / rel
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text(texto, encoding="utf-8")


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


def test_openapi_es_la_ultima_estrategia_por_defecto() -> None:
    assert DEFAULT_PARSERS[-1] is OPENAPI
    assert [p.stack for p in DEFAULT_PARSERS].count("openapi") == 1


def test_fixture_openapi_e2e(comparar_con_esperado: Any) -> None:
    resumen = scan(OPENAPI_E2E)
    assert resumen["source_stack"] == "openapi"
    assert resumen["files_scanned"] == 1
    assert resumen["warnings"] == [
        "openapi.yaml: el esquema VecinoNuevo no tiene una propiedad id escalar, "
        "no se trata como tabla",
        "openapi.yaml: el esquema Fallo no tiene una propiedad id escalar, no se trata como tabla",
        "openapi.yaml: Solicitud.externo: $ref externo, no se resuelve; se omitió la propiedad",
    ]
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["Solicitud", "Tramite", "Vecino"]
    assert tablas["Vecino"]["source"] == {"file": "openapi.yaml", "line": None}

    vecino = _columnas(tablas["Vecino"])
    assert list(vecino) == ["id", "rut", "nombre", "email", "telefono", "fecha_nacimiento"]
    assert (vecino["id"]["raw_type"], vecino["id"]["primary"]) == ("uuid", True)
    assert (vecino["rut"]["raw_type"], vecino["rut"]["length"], vecino["rut"]["nullable"]) == (
        "string",
        12,
        False,
    )
    assert (vecino["email"]["raw_type"], vecino["email"]["nullable"]) == ("email", False)
    assert (vecino["telefono"]["nullable"], vecino["telefono"]["length"]) == (True, 20)
    assert vecino["fecha_nacimiento"]["raw_type"] == "date"

    tramite = _columnas(tablas["Tramite"])
    assert (tramite["id"]["raw_type"], tramite["vigente"]["default"]) == ("bigint", True)
    assert (tramite["costo"]["raw_type"], tramite["dias_plazo"]["default"]) == ("decimal", 15)

    solicitud = _columnas(tablas["Solicitud"])
    assert list(solicitud) == [
        "id",
        "vecino_id",
        "tramite_id",
        "estado",
        "canal",
        "detalle",
        "adjuntos",
        "ingresada_el",
    ]
    assert (solicitud["vecino_id"]["raw_type"], solicitud["tramite_id"]["raw_type"]) == (
        "uuid",
        "bigint",
    )
    assert solicitud["estado"]["enum_values"] == [
        "ingresada",
        "en_revision",
        "resuelta",
        "rechazada",
    ]
    assert (solicitud["canal"]["raw_type"], solicitud["canal"]["default"]) == ("enum", "web")
    assert (solicitud["adjuntos"]["raw_type"], solicitud["ingresada_el"]["raw_type"]) == (
        "json",
        "datetime",
    )
    assert tablas["Solicitud"]["foreign_keys"] == [
        {
            "columns": ["tramite_id"],
            "ref_table": "Tramite",
            "ref_columns": ["id"],
            "on_delete": None,
        },
        {"columns": ["vecino_id"], "ref_table": "Vecino", "ref_columns": ["id"], "on_delete": None},
    ]
    assert resumen["enums"] == {
        "EstadoSolicitud": ["ingresada", "en_revision", "resuelta", "rechazada"]
    }
    texto = json.dumps(resumen, ensure_ascii=False)
    assert "ejemplo.test" not in texto
    assert "11.111.111-1" not in texto
    comparar_con_esperado("openapi", resumen)


def test_el_resumen_de_openapi_sintetiza_un_ir_con_la_pii_cifrada() -> None:
    ir, avisos = synthesize(scan(OPENAPI_E2E), slug="atencion", name="Atención", version="1.0.0")
    assert ir["module"]["source_stack"] == "openapi"
    entidades = {e["name"]: e for e in ir["entities"]}
    assert list(entidades) == ["Solicitud", "Tramite", "Vecino"]
    campos = {c["name"]: c for c in entidades["Vecino"]["fields"]}
    assert campos["email"]["type"] == "email"
    for nombre in ("rut", "email", "telefono"):
        assert campos[nombre]["security"]["storage"] == "encrypted_seguro", nombre
    assert [(r["type"], r["target"]) for r in entidades["Solicitud"]["relations"]] == [
        ("belongsTo", "Tramite"),
        ("belongsTo", "Vecino"),
    ]
    assert not [a for a in avisos if "tipo desconocido" in a]


def test_json_y_yaml_ajenos_ni_se_abren_ni_cuentan(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    for nombre in ("package.json", "tsconfig.json", "docker-compose.yml", "ci/pipeline.yaml"):
        _escribir(tmp_path, nombre, SPEC)
    _escribir(tmp_path, "api/openapi.json", SPEC)
    abiertos: list[str] = []

    def espia(ruta: Any, *args: Any, **kwargs: Any) -> Any:
        abiertos.append(Path(ruta).name)
        return builtins.open(ruta, *args, **kwargs)

    monkeypatch.setattr(scanner, "open", espia, raising=False)
    resumen = scan(tmp_path, max_files=1)

    assert abiertos == ["openapi.json"]
    assert resumen["files_scanned"] == 1
    assert resumen["warnings"] == []
    assert resumen["tables"][0]["source"] == {"file": "api/openapi.json", "line": None}


def test_openapi_se_descarta_si_hay_orm_o_sql(tmp_path: Path) -> None:
    _escribir(tmp_path, "openapi.json", SPEC)
    _escribir(tmp_path, "docs/swagger.yaml", "swagger: '2.0'\n")
    _escribir(tmp_path, "db/esquema.sql")
    sql = ParserFalso("sql", frozenset({".sql"}))
    assert scan(tmp_path, parsers=[sql, OPENAPI])["warnings"] == [
        "se ignoraron 2 especificaciones OpenAPI porque el origen declara su esquema en sql"
    ]

    _escribir(tmp_path, "prisma/schema.prisma")
    _escribir(tmp_path, "app/models.py")
    sql = ParserFalso("sql", frozenset({".sql"}))
    prisma = ParserFalso("nodejs-prisma", frozenset({".prisma"}))
    django = ParserFalso("python-django", frozenset({".py"}))
    resumen = scan(tmp_path, parsers=[sql, prisma, django, OPENAPI])
    assert resumen["source_stack"] == "mixed"
    assert resumen["files_scanned"] == 2
    assert sql.leidos == []
    assert [t["name"] for t in resumen["tables"]] == ["models", "schema"]
    assert resumen["warnings"] == [
        "se ignoraron 1 archivos .sql porque el origen declara su esquema en "
        "nodejs-prisma, python-django",
        "se ignoraron 2 especificaciones OpenAPI porque el origen declara su esquema en "
        "nodejs-prisma, python-django",
    ]


def test_solo_openapi_es_la_fuente_del_esquema(tmp_path: Path) -> None:
    _escribir(tmp_path, "openapi.json", SPEC)
    _escribir(tmp_path, "viejo/swagger.json", SPEC.replace("Nota", "Apunte"))
    resumen = scan(tmp_path)
    assert resumen["source_stack"] == "openapi"
    assert resumen["files_scanned"] == 2
    assert [t["name"] for t in resumen["tables"]] == ["Apunte", "Nota"]
    assert resumen["warnings"] == []


def test_especificacion_ilegible_es_aviso_y_no_hay_esquemas(tmp_path: Path) -> None:
    _escribir(tmp_path, "openapi.yaml", "openapi: 3.0.3\nx: !!python/name:os.system\n")
    with pytest.raises(PipelineError) as error:
        scan(tmp_path)
    assert error.value.code == "sin_esquemas"
    assert error.value.message == "no se encontraron esquemas en el origen (1 avisos)"
```

Verificación:
- `--rojo` con `test_importer_scanner_openapi.py` y `test_importer_cli.py` antes de tocar el código.
- `uv run --directory data-py --extra importer pytest tests/importer/test_importer_scanner_openapi.py tests/importer/test_importer_scanner.py tests/importer/test_importer_cli.py`
  → `49 passed`.
- `uv run --directory data-py --extra importer pytest tests/importer` → `370 passed`, sin tocar ningún otro dorado
  (`git status --short data-py/tests/importer/esperados` muestra solo `openapi.json`).
- `uv run --directory data-py --extra importer hefesto-data --json import-scan ../tests/Generador/fixtures/import/openapi`
  (`--directory` deja el proceso parado en `data-py/`, por eso la ruta empieza con `../`) → sobre con `"ok":true` y
  `"source_stack":"openapi"`.

Criterios de aceptación: `package.json` y demás `.json/.yaml` ajenos no se abren ni cuentan contra `max_files`;
con ORM o `.sql` presentes la especificación se descarta con su aviso; los cuatro dorados previos no cambian.

## Tarea 5: e2e PHP de `scaffold import` y documentación

Archivos:
- `tests/Generador/ImportadorUniversalTest.php:101` — el dataset pasa a
  `->with(['nodejs-prisma', 'python-django', 'supabase-sql', 'laravel-legacy', 'openapi'])`. No se agrega otro test:
  el existente ya importa, corre `module verify` y exige `encrypted_seguro` en `rut`, `email` y `telefono`.
- `data-py/README.md`, sección `import-scan` (diff exacto en `referencia/README.diff`):
  1. tras «…cuentan cuando no hay ningún ORM.», párrafo nuevo:

     ```markdown
     Si tampoco hay `.sql`, lee una especificación **OpenAPI 3.0/3.1 o Swagger 2.0**
     (`openapi*.json|yaml|yml`, `swagger*.json|yaml|yml`): cada esquema objeto de
     `components.schemas` (o `definitions`) con propiedad `id` es una tabla, sus
     propiedades son columnas y un `$ref` a otra tabla es una clave foránea
     (`source_stack: "openapi"`).
     ```
  2. antes de la viñeta «Topes:», viñeta nueva:

     ```markdown
     - **OpenAPI no confiable**: solo se resuelven `$ref` internos (`#/…`); un
       `$ref` a una URL o a otro archivo se omite con aviso y nunca se abre. El YAML
       se carga con `yaml.safe_load` y se rechaza si trae etiquetas (`!!…`), claves
       de fusión (`<<`), más de 64 alias o más de 64 niveles; el recorrido de
       esquemas tiene un tope de pasos.
     ```
  3. «(`sqlglot`, `jsonschema`)» pasa a «(`sqlglot`, `jsonschema`, `pyyaml`)».
- `data-py/tests/importer/test_readme_importer.py` — agregar al final:

```python
def test_readme_documenta_el_parser_openapi() -> None:
    texto = README.read_text(encoding="utf-8")
    for esperado in (
        "OpenAPI 3.0/3.1 o Swagger 2.0",
        '`source_stack: "openapi"`',
        "`$ref` internos",
        "yaml.safe_load",
        "(`sqlglot`, `jsonschema`, `pyyaml`)",
    ):
        assert esperado in texto, esperado
```

Verificación:
- `--rojo`: `uv run --directory data-py --extra importer pytest tests/importer/test_readme_importer.py` con el test
  nuevo y el README todavía sin editar. El caso `openapi` del e2e PHP nace verde (la Tarea 4 ya integró el parser):
  se registra solo en verde.
- `php vendor/bin/pest tests/Generador/ImportadorUniversalTest.php --filter='importa la fixture'` → 5 casos, 0
  fallos (comprobado en la copia: 35 aserciones, ~20 s; el caso `openapi` ~3 s).
- `uv run --directory data-py --extra importer pytest tests/importer/test_readme_importer.py` → `2 passed`;
  `… pytest tests/importer` → `371 passed`.
- `php vendor/bin/pint --test tests/Generador/ImportadorUniversalTest.php` → `passed`.

Criterios de aceptación: `scaffold import tests/Generador/fixtures/import/openapi --slug=…` sale 0, `module verify`
sale 0 y los tres campos de datos personales de `Vecino` quedan en `encrypted_seguro`.

## Tarea 6: escáneres y cierre

1. Calidad completa de data-py (una sola vez, al cierre):
   `uv run --directory data-py --extra importer ruff check .` · `… ruff format --check .` · `… mypy` ·
   `… bandit -q -r src` · `… pytest` · `… pip-audit` · `uv lock --check --directory data-py`. Todo en 0
   (`pip-audit` solo avisa que `hefesto-data` no está en PyPI).
2. `php vendor/bin/pest tests/Generador/ImportadorUniversalTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/PythonFastApiPresetTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/LosCandadosDelNucleoNoViajanTest.php tests/Generador/CiDelNucleoTest.php`
   → 0 fallos (son los que leen `data-py/pyproject.toml`, `uv.lock` o la lista de archivos del importador).
3. Escáneres sobre el diff:
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-openapi final 'red-team-fuzzer .'`
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-openapi final 'universal-pattern-detector --with-semgrep .'`
   Salida 1 = hallazgo alto: se corrige (no se silencia) y se vuelve a correr.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-openapi <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Única dependencia nueva: `pyyaml` en el extra `importer` y `types-pyyaml` en el grupo `dev` (Tarea 1). Nada de
  composer, ni `openapi-spec-validator`, `prance`, `jsonref`, `ruamel` u otro resolvedor de `$ref`.
- Todo comando de uv del importador lleva `--extra importer`. No crear `.venv` fuera de `data-py/.venv`.
- Antes de cada commit: `uv run --directory data-py --extra importer ruff check --fix . && uv run --directory data-py --extra importer ruff format .`.
- El dorado se genera con `HEFESTO_ACTUALIZAR_ESPERADOS=1` **una vez** y se contrasta; nunca se regenera para
  hacer pasar un test, y los otros cuatro dorados no se tocan.
- Nunca `str(exc)`, `repr()` ni texto del documento en avisos o errores; nunca `yaml.load`, `eval`, `exec`, red ni
  `open` dentro de `openapi.py`. No bajar ni quitar topes para hacer pasar un test.
- No tocar `schemas/ir/*`, `generador/`, `presets/`, los demás parsers ni nada fuera de los archivos listados.
- No editar los scripts de la skill del arquitecto ni `verificacion.txt` a mano.

## Fuera de alcance

- `paths`, parámetros, cuerpos y respuestas: solo se leen `components.schemas` / `definitions`. Nada de rutas,
  controladores ni frontends (`openapi_frontend.py` del diseño sigue pendiente).
- `$ref` a otros archivos o URLs, `$ref` con punteros JSON distintos de `#/components/schemas/X` y `#/definitions/X`,
  `discriminator`, `additionalProperties`, `patternProperties`, `readOnly`/`writeOnly`, `x-*` (salvo `x-nullable`).
- Claves primarias que no se llamen `id`, claves compuestas, índices y unicidad (OpenAPI no los declara).
- Fusionar DTO con su entidad (`VecinoNuevo` ↔ `Vecino`) y deducir FK de propiedades escalares `*_id` sin `$ref`.
- Número de línea de cada esquema (`source.line` queda en `null`).
- Cargar el YAML con libyaml (`CSafeLoader`) para acelerar archivos grandes; mezclar OpenAPI con ORM o `.sql`.
- Cambios al diseño, a los esquemas del IR, al sintetizador (salvo la línea de `email`) y a todo PHP que no sea el
  dataset del e2e. Push, PR y CI.

PLAN_LISTO
