# Plan: parsers estáticos de `scaffold import` (carril 2, slug `import-parsers-py`)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import`, rama `feature/scaffold-import`, a partir del commit en que
el carril 1 (`import-ir-contrato`) quedó terminado. Diseño (LEERLO ANTES DE EMPEZAR):
`docs/superpowers/specs/2026-11-26-scaffold-import-design.md`, secciones 1, 2 (filas «Lo que leen los parsers» y
«SQL») y 4. Este carril es la **Etapa 1** del compilador: lee un repo origen **sin ejecutar nada** y produce el
resumen estructural `schemas/ir/resumen-estructural-v1.schema.json` (ya commiteado por el carril 1, no se toca).

Todo el código Python vive en `data-py/` (paquete `hefesto_data`, Python 3.12, uv). Los comandos de verificación se
corren desde la raíz del worktree con `cd data-py && …`.

## Diagnóstico

- El resumen estructural ya existe: `schemas/ir/resumen-estructural-v1.schema.json:8` exige
  `resumen_version, source_stack, files_scanned, tables, enums, warnings`; `:97` admite `on_delete` ∈
  `cascade|restrict|set_null|null`; `:64` `source.line` entero ≥ 1 o `null`. Ruta desde el código:
  `data-py/src/hefesto_data/importer/summary.py` → `Path(__file__).resolve().parents[4]` es la raíz del repo
  (importer → hefesto_data → src → data-py → raíz).
- CLI existente: `data-py/src/hefesto_data/cli.py:39` `_SUBCOMMANDS = ("version", "reconcile")`; `:120-160`
  `_build_parser()` con `SilentParser`, `allow_abbrev=False`, `_add_help`, `_add_json`; `:229-250` `main()` traduce
  `UsageError`→2, `PipelineError`→1 con su código, `Exception`→1 `internal` sin detalle. El sobre es
  `render()` de `data-py/src/hefesto_data/envelope.py:11`. Los códigos de error estables se modelan con
  `PipelineError(code, message)` de `data-py/src/hefesto_data/errors.py:10`: **no** se crea otra jerarquía.
  `data-py/tests/test_cli_base.py:85-89` exige `allow_abbrev is False` en **todos** los subparsers (el nuevo también).
- `data-py/pyproject.toml:10-12` solo depende de `polars`; `:37-39` ruff con `extend-exclude = [".venv"]` y
  `select = ["E","F","I","B","UP"]`; `:44-49` mypy strict sobre `src`; `:51-52` bandit excluye `tests`.
  CI (`.github/workflows/data-py.yml:55-74`): `uv sync --locked`, `ruff check .`, `ruff format --check .`, `mypy`,
  `bandit -q -r src`, `pytest`, `pip-audit`.
- **Ruff revisa `data-py/tests/**`**, incluidas las fixtures de proyectos origen: comprobado en una copia que la
  fixture SQLAlchemy con `Optional[str]` (sintaxis vieja a propósito) rompe `ruff check` (UP045). Salida: agregar
  `tests/fixtures/importer` a `extend-exclude` (comprobado: con eso `ruff check` y `ruff format --check` quedan
  verdes). Las fixtures de `tests/Generador/fixtures/import/` están fuera de `data-py/` y ruff no las ve.
- **Pint revisa todo el PHP del repo** (`.github/workflows/ci.yml:140` `./vendor/bin/pint --test`) y
  `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php:160-167` recorre todo `tests/**/*.php`. Las
  migraciones y modelos legacy de la fixture `laravel-legacy` de este plan pasan `php -l` y `pint --test` (comprobado).
- Versiones (PyPI, `uv pip compile --python-version 3.12`, 2026-11-26): `sqlglot 30.35.0`, `jsonschema 4.26.0`
  (rango `jsonschema>=4.23,<5`, el mismo que usa el carril 3 en su borrador), `tree-sitter 0.27.0`,
  `tree-sitter-typescript 0.23.2`, `tree-sitter-php 0.25.2` (las tres con wheel cp312 manylinux; cargan juntas).
  `uv add --optional importer 'sqlglot>=30.35,<31' 'jsonschema>=4.23,<5'` en una copia de `data-py/` deja `uv sync --locked`, ruff, mypy,
  bandit, pytest (111 verdes) y `pip-audit` en salida 0.
- **TypeORM/Drizzle/Laravel: lexer propio acotado, no tree-sitter.** Razones: (1) tres extensiones C nativas más
  (superficie de cadena de suministro y de memoria al parsear entradas no confiables) para leer cuatro construcciones
  muy acotadas (`@Entity/@Column`, `pgTable(...)`, `Schema::create(..., function ($t) {...})`); (2)
  `tree-sitter-typescript` está en 0.23.2 (atrasado respecto del runtime 0.27; hoy carga, pero el ABI se mueve);
  (3) el mismo lexer sirve para Prisma, que el diseño ya pide con tokenizador propio, así que es **un** lexer
  probado para tres lenguajes en vez de un tokenizador + dos gramáticas. Costo aceptado: no se entienden
  construcciones dinámicas (nombres calculados, macros); se reportan como `warnings`.
- sqlglot 30.35 (comprobado en un venv propio, no en el worktree):
  - `CREATE TABLE/TYPE … AS ENUM/INDEX` se parsean a `exp.Create` (`args["kind"]` = `"TABLE"|"TYPE"|"INDEX"`).
    `ALTER TABLE … ENABLE ROW LEVEL SECURITY` y `CREATE POLICY` **caen a `exp.Command`** y sqlglot escribe un
    WARNING por el logger `sqlglot` **con el texto de la sentencia** (que podría traer valores). Salida: esas dos se
    reconocen por tokens sin pasar por `parse_one`, y todo uso de sqlglot va con `logging.getLogger("sqlglot")`
    deshabilitado (y restaurado) para no ensuciar stderr (el CLI `--json` promete stderr vacío).
  - Imports reales: `from sqlglot import exp, parse_one`, `from sqlglot.dialects.dialect import Dialect`,
    `from sqlglot.tokens import TokenType`, `from sqlglot.errors import ParseError, TokenError`.
  - `Dialect.get_or_raise(d).tokenize(texto)` da tokens con `token_type`, `text`, `line` (1-based), `start`, `end`
    (offsets). Strings con `;` y cuerpos `$$…$$` quedan en un solo token (`STRING`/`HEREDOC_STRING`).
    `TokenError` trae `start`; `ParseError.errors[i]["line"]` es la línea relativa a la sentencia.
    **Nunca** se usa `str(exc)`: los mensajes de sqlglot citan el SQL.
  - `exp.DataType.Type.<X>.name.lower()` da `uuid, varchar, text, timestamptz, bigserial, decimal` (`numeric` se
    normaliza a `decimal`), `int` (para `int4`/`integer`), `uint` (MySQL `int unsigned`); tipos propios dan
    `USERDEFINED` con `args["kind"]` = `Dot`/`Identifier` (`public.estado_x`). Parámetros en
    `DataType.expressions` (`DataTypeParam(Literal)`). `ColumnDef.constraints[i].args["kind"]`:
    `PrimaryKeyColumnConstraint`, `NotNullColumnConstraint`, `UniqueColumnConstraint`, `DefaultColumnConstraint`
    (`this` = `Literal`/`Boolean`/`Neg`/función), `Reference` (`this` = `Schema(Table, [cols])` o `Table`;
    `args["options"]` = `["ON delete CASCADE"]`). A nivel tabla: `Constraint(expressions=[ForeignKey(expressions,
    reference=Reference)])`, `PrimaryKey(expressions)`, `UniqueColumnConstraint(this=Schema|Column…)`,
    `IndexColumnConstraint` (MySQL `KEY`). `default now()` sale como `current_timestamp` (normalización de sqlglot).
- Prisma genera `prisma/migrations/*/migration.sql` y Drizzle `drizzle/*.sql`; Laravel puede traer
  `database/schema/*.sql`. Si se leyeran, todo proyecto ORM saldría `mixed` y con tablas duplicadas. **Regla de este
  plan:** los `.sql` solo cuentan cuando no se detectó ningún stack ORM; si hay ORM se descartan con un aviso. Así
  `mixed` queda para dos ORMs reales (p. ej. Prisma + Django).
- Fixtures e2e (decisión del coordinador): `tests/Generador/fixtures/import/<fixture>/`, en minúscula junto al
  corpus `tests/Generador/fixtures/ir/` del carril 1 (`<fixture>` ∈ `supabase-sql`, `nodejs-prisma`,
  `python-django`, `laravel-legacy`; el carril 6 usa los mismos nombres). Nada de `Fixtures/` con mayúscula.
- `HEFESTO_SCHEMAS_DIR` apunta al directorio **que contiene** los `*.schema.json` (equivale a `<repo>/schemas/ir`);
  confirmado por el coordinador para los carriles 2 y 3.
- Dependencias como **extra opcional `importer`** (decisión del coordinador, igual que el carril 3, que suma
  `fastapi` y `anthropic` al mismo extra). Comprobado en una copia de `data-py/`:
  `uv add --optional importer 'sqlglot>=30.35,<31' 'jsonschema>=4.23,<5'` genera
  `[project.optional-dependencies] importer = [...]`; `uv sync --locked` (sin extra) deja `sqlglot` sin instalar;
  `uv sync --locked --extra importer` lo instala; pytest y `pip-audit` en 0. Consecuencias: (a) el CI
  (`.github/workflows/data-py.yml:57` `run: uv sync --locked`) pasa a `uv sync --locked --extra importer`, o los
  tests del importador no tendrían sus dependencias (`uv run` es inexacto: no desinstala el extra ya sincronizado,
  comprobado); (b) `hefesto_data.cli` **no** puede importar `hefesto_data.importer` a nivel de módulo: el import va
  dentro de `_respond_import_scan` y un `ImportError` de `sqlglot`/`jsonschema` se traduce a `extra_ausente`
  (`sys.modules["sqlglot"] = None` produce `ModuleNotFoundError` con `name == "sqlglot"`, comprobado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí: Strategy.**
- Regla de conveniencia (`claude-arquitecto.sh patron strategy`): «Conveniente cuando un switch/match evalúa tipos o
  estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta.»
- Casos concretos: siete parsers intercambiables (`sql`, `prisma`, `django`, `sqlalchemy`, `typeorm`, `drizzle`,
  `laravel`) que el scanner elige por archivo sin un `if` por stack. Cada uno implementa el `Protocol` `Parser`
  (`stack`, `extensions`, `claims()`, `parse()`); el contexto es `scan()`, que recibe la tupla de estrategias
  (`DEFAULT_PARSERS` o las que inyecta un test). Sin clases base abstractas: `typing.Protocol` + objetos módulo.
- Enlace oficial: https://refactoring.guru/es/design-patterns/strategy

## Contratos comunes (valen para todas las tareas)

`data-py/src/hefesto_data/importer/parsers/base.py`:

```python
OnDelete = Literal["cascade", "restrict", "set_null"]
DefaultValue = str | int | float | bool | None

class Source(TypedDict):      file: str; line: int | None
class Column(TypedDict):      name: str; raw_type: str; nullable: bool; primary: bool; unique: bool
                              default: DefaultValue; enum_values: list[str] | None
                              length: int | None; precision: int | None; scale: int | None
class ForeignKey(TypedDict):  columns: list[str]; ref_table: str; ref_columns: list[str]; on_delete: OnDelete | None
class Index(TypedDict):       columns: list[str]; unique: bool
class Table(TypedDict):       name: str; source: Source; columns: list[Column]; foreign_keys: list[ForeignKey]
                              rls_enabled: bool; rls_policies: list[str]; indexes: list[Index]
class Resumen(TypedDict):     resumen_version: Literal["1"]; source_stack: str; files_scanned: int
                              tables: list[Table]; enums: dict[str, list[str]]; warnings: list[str]

def column(name: str, raw_type: str, *, nullable: bool = False, primary: bool = False, unique: bool = False,
           default: DefaultValue = None, enum_values: list[str] | None = None, length: int | None = None,
           precision: int | None = None, scale: int | None = None) -> Column
def table(name: str, file: str, line: int | None) -> Table          # listas vacías, rls_enabled=False

@dataclass
class ParseResult:
    tables: list[Table] = field(default_factory=list)
    enums: dict[str, list[str]] = field(default_factory=dict)
    warnings: list[str] = field(default_factory=list)                 # ya con prefijo "<rel>:<línea>: "
    rls_enabled: list[str] = field(default_factory=list)              # tablas (ALTER … ENABLE RLS)
    policies: list[tuple[str, str]] = field(default_factory=list)     # (tabla, política)
    indexes: list[tuple[str, Index]] = field(default_factory=list)    # (tabla, índice) de CREATE INDEX

class ParseFailure(Exception):
    def __init__(self, line: int, reason: str) -> None   # reason: plantilla propia, NUNCA texto del origen

class Parser(Protocol):
    stack: str                     # valor de source_stack ("sql" se vuelve "supabase" por ruta, ver scanner)
    extensions: frozenset[str]     # sufijos candidatos, p. ej. frozenset({".sql"})
    def claims(self, rel: PurePosixPath, text: str) -> bool: ...
    def parse(self, rel: PurePosixPath, text: str) -> ParseResult: ...
```

Reglas de los hechos (todas las tareas):
- Los nombres son los **de la base de datos** (tabla y columna como quedarían creadas), sin esquema
  (`public.vecinos` → `vecinos`) y sin comillas. No se convierte camelCase: eso lo hace el sintetizador (carril 3).
- `raw_type` = tipo del origen en minúscula y sin parámetros. Los enumerados nativos usan `"enum"`; un tipo cuyo
  nombre coincide (sin distinguir mayúsculas) con una clave de `enums` se resuelve en `build_resumen`.
- `default`: literal → su valor (str/int/float/bool/None); expresión → su texto (`"uuid()"`, `"now()"`,
  `"Prioridad.BAJA"`); nunca se evalúa nada.
- Avisos: `"<rel>:<línea>: <mensaje>"` (o `"<rel>: <mensaje>"` cuando no hay línea), con mensajes de plantilla. Un
  aviso **nunca** contiene valores de filas ni `str()` de una excepción.
- Prohibido en `src/hefesto_data/importer/**`: `import`/`exec`/`eval`/`compile`/`importlib`/`subprocess` sobre
  contenido del origen, `assert` (bandit B101), red.

## Tarea 1: dependencias, tipos, resumen y scanner

Archivos:
- `data-py/pyproject.toml`: desde `data-py/` correr exactamente
  `uv add --optional importer 'sqlglot>=30.35,<31' 'jsonschema>=4.23,<5'` (crea el extra `importer` en
  `[project.optional-dependencies]` y regenera `uv.lock`; `dependencies` sigue siendo solo `polars`); y a mano
  `extend-exclude = [".venv", "tests/fixtures/importer"]` en `[tool.ruff]` con el comentario
  `# código de proyectos origen (fixtures del importador): se parsea, no se mantiene`.
- `.github/workflows/data-py.yml`: el paso «Instalar dependencias (uv.lock)» pasa de `run: uv sync --locked` a
  `run: uv sync --locked --extra importer` (comentario: «el extra importer trae sqlglot y jsonschema para los tests
  de scaffold import»). Si al integrar el carril 3 ya hizo el mismo cambio, es la misma línea.
- `data-py/src/hefesto_data/importer/__init__.py`: docstring de una línea, sin imports.
- `data-py/src/hefesto_data/importer/parsers/__init__.py`: `DEFAULT_PARSERS: tuple[Parser, ...] = ()` (las tareas
  2-6 lo amplían, en este orden final: `SQL_DDL, PRISMA, DJANGO, SQLALCHEMY, TYPEORM, DRIZZLE, LARAVEL`; gana el
  primero cuyo sufijo coincide y cuyo `claims()` es verdadero).
- `data-py/src/hefesto_data/importer/parsers/base.py`: los contratos de arriba.
- `data-py/src/hefesto_data/importer/summary.py`:
  - `SCHEMA_FILE = "resumen-estructural-v1.schema.json"`.
  - `schema_path() -> Path`: si `os.environ.get("HEFESTO_SCHEMAS_DIR")` no es vacío → `Path(env) / SCHEMA_FILE`;
    si no `Path(__file__).resolve().parents[4] / "schemas" / "ir" / SCHEMA_FILE`.
  - `build_resumen(source_stack: str, files_scanned: int, tables: list[Table], enums: dict[str, list[str]],
    warnings: list[str]) -> Resumen`: trabaja sobre `copy.deepcopy` (no muta la entrada) y aplica, en orden:
    1. columna con `enum_values is None` cuyo `raw_type.lower()` es igual a `k.lower()` de una clave de `enums` →
       `raw_type = "enum"`, `enum_values = list(enums[k])`;
    2. `primary` ⇒ `nullable = False`;
    3. índices duplicados (mismas columnas y `unique`) se quedan una vez; un índice `unique` de **una** columna que
       existe en la tabla se pliega: `unique=True` en la columna y el índice se quita;
    4. orden: tablas por `name`; `foreign_keys` por `(columns, ref_table, ref_columns)`; `indexes` por
       `(columns, unique)`; `rls_policies` ordenadas y sin repetir; columnas, valores de enum y avisos conservan el
       orden de declaración/descubrimiento.
  - `validate_resumen(resumen: object) -> None`: si `schema_path()` no es archivo →
    `PipelineError("esquema_no_encontrado", "no se encontró el esquema del resumen estructural")`. Valida con
    `jsonschema.Draft202012Validator`; ante errores toma el primero de `sorted(iter_errors(), key=lambda e:
    list(e.absolute_path))` y lanza `PipelineError("resumen_invalido", f"el resumen no cumple el esquema:
    {e.json_path} ({e.validator})")` (sin el valor de la instancia).
  - `dumps_resumen(resumen: Resumen) -> str`: `json.dumps(resumen, sort_keys=True, ensure_ascii=False, indent=2)
    + "\n"`.
- `data-py/src/hefesto_data/importer/scanner.py`:
  - `DEFAULT_MAX_FILES = 5000`, `DEFAULT_MAX_BYTES = 2 * 1024 * 1024`,
    `IGNORED_DIRS = frozenset({".git", "node_modules", "vendor", ".venv", "dist", "build"})`.
  - `is_forbidden(name: str) -> bool` (sin distinguir mayúsculas): empieza con `.env`, termina en `.pem`, `.key` o
    `.sql.gz`, o empieza con `id_rsa`.
  - `scan(root: Path, *, max_files: int = DEFAULT_MAX_FILES, max_bytes: int = DEFAULT_MAX_BYTES,
    parsers: Sequence[Parser] | None = None) -> Resumen` (`None` ⇒ `DEFAULT_PARSERS`):
    1. `not root.exists()` → `PipelineError("origen_inexistente", "el origen no existe")`; `not root.is_dir()` →
       `PipelineError("origen_no_directorio", "el origen no es un directorio")`. `raiz = root.resolve()`.
    2. Recorrido en profundidad **sin recursión** (pila de listas), entradas de cada directorio con `os.scandir`
       ordenadas por `entry.name`. `rel` = `PurePosixPath(Path(entry.path).relative_to(raiz))`.
       - Enlace simbólico: a directorio → aviso `f"{rel}: enlace simbólico a directorio, no se sigue"`; a archivo
         cuyo `Path(entry.path).resolve()` no está dentro de `raiz` (`is_relative_to`) → aviso
         `f"{rel}: enlace simbólico fuera del origen, se ignoró"`; a archivo dentro de la raíz → se trata como archivo.
       - Directorio en `IGNORED_DIRS` → se salta sin aviso.
       - Archivo: `is_forbidden(entry.name)` → se salta **sin abrirlo** y sin aviso. Sufijo
         (`PurePosixPath(name).suffix`) fuera de la unión de `extensions` → se salta sin abrir.
       - Candidato: si ya hay `max_files` candidatos → aviso
         `f"se alcanzó el tope de {max_files} archivos; el resto no se leyó"` y se termina el recorrido.
         `st_size > max_bytes` → aviso `f"{rel}: supera el tope de {max_bytes} bytes, se omitió"`. Lectura
         **solo** con el builtin `open(ruta, "rb")` y `.read(max_bytes + 1)` (si vuelve más de `max_bytes`, mismo
         aviso). Texto = `datos.decode("utf-8", errors="replace")`.
       - Se asigna al primer parser cuyo `extensions` contiene el sufijo y `claims(rel, texto)` es verdadero.
    3. Si hay candidatos de algún parser con `stack != "sql"`, los `.sql` se descartan sin parsear con el aviso
       `f"se ignoraron {n} archivos .sql porque el origen declara su esquema en {', '.join(sorted(stacks_orm))}"`.
    4. Parseo: `ParseFailure` → aviso `f"{rel}:{f.line}: {f.reason}"`; cualquier otra `Exception` → aviso
       `f"{rel}:1: el parser {parser.stack} no pudo interpretar el archivo ({type(e).__name__})"`. Todo archivo
       entregado a un parser suma 1 a `files_scanned` (falle o no). Los avisos de cada `ParseResult` se agregan en
       orden.
    5. Fusión: tabla repetida → se conserva la primera y aviso
       `f"{rel}:{linea}: la tabla {nombre} ya se declaró en {archivo_previo}; se conserva la primera"`; enum
       repetido → se conserva el primero sin aviso. Después se aplican `rls_enabled`, `policies` e `indexes`; si la
       tabla no existe: `f"{rel}: ENABLE ROW LEVEL SECURITY sobre la tabla {t} que no se declaró"`,
       `f"{rel}: política {p} sobre la tabla {t} que no se declaró"`,
       `f"{rel}: índice sobre la tabla {t} que no se declaró"`.
    6. `source_stack`: por archivo parseado, `parser.stack`, salvo `"sql"` con `"supabase"` y `"migrations"` en
       `rel.parts` → `"supabase"`. Un valor → ese; más de uno → `"mixed"`.
    7. Sin tablas tras la fusión → `PipelineError("sin_esquemas", f"no se encontraron esquemas en el origen
       ({len(avisos)} avisos)")`. Si no: `build_resumen(...)`, `validate_resumen(...)` y devolverlo.

Test primero — `data-py/tests/importer/conftest.py`:

```python
"""Utilidades compartidas por los tests del importador."""

import os
from collections.abc import Callable
from pathlib import Path

import pytest

from hefesto_data.importer.summary import dumps_resumen

RAIZ_REPO = Path(__file__).resolve().parents[3]
FIXTURES_E2E = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import"
FIXTURES_PY = Path(__file__).resolve().parents[1] / "fixtures" / "importer"
ESPERADOS = Path(__file__).resolve().parent / "esperados"


@pytest.fixture
def comparar_con_esperado() -> Callable[[str, object], None]:
    """Compara byte a byte con esperados/<nombre>.json.

    HEFESTO_ACTUALIZAR_ESPERADOS=1 lo (re)escribe: revisarlo a mano antes de commitear.
    """

    def comparar(nombre: str, resumen: object) -> None:
        texto = dumps_resumen(resumen)  # type: ignore[arg-type]  # mypy no revisa tests
        ruta = ESPERADOS / f"{nombre}.json"
        if os.environ.get("HEFESTO_ACTUALIZAR_ESPERADOS") == "1":
            ruta.parent.mkdir(parents=True, exist_ok=True)
            ruta.write_text(texto, encoding="utf-8")
            return
        assert ruta.is_file(), f"falta {ruta.name}: generarlo con HEFESTO_ACTUALIZAR_ESPERADOS=1"
        assert texto == ruta.read_text(encoding="utf-8")

    return comparar
```

`data-py/tests/importer/test_importer_summary.py`:

```python
import json
from pathlib import Path

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer.parsers.base import Table, column, table
from hefesto_data.importer.summary import (
    SCHEMA_FILE,
    build_resumen,
    dumps_resumen,
    schema_path,
    validate_resumen,
)

RAIZ_REPO = Path(__file__).resolve().parents[3]


def _vecinos() -> Table:
    t = table("vecinos", "db/esquema.sql", 3)
    t["columns"] = [
        column("id", "uuid", primary=True, nullable=True),
        column("rut", "varchar", length=12),
        column("estado", "Estado_Vecino"),
    ]
    t["indexes"] = [
        {"columns": ["rut"], "unique": True},
        {"columns": ["estado", "rut"], "unique": False},
        {"columns": ["estado", "rut"], "unique": False},
    ]
    t["foreign_keys"] = [
        {"columns": ["z_id"], "ref_table": "zonas", "ref_columns": ["id"], "on_delete": None},
        {"columns": ["a_id"], "ref_table": "areas", "ref_columns": ["id"], "on_delete": "cascade"},
    ]
    t["rls_policies"] = ["p2", "p1", "p2"]
    return t


def _zonas() -> Table:
    t = table("zonas", "db/zonas.sql", None)
    t["columns"] = [column("id", "int", primary=True)]
    return t


def test_build_normaliza_y_ordena() -> None:
    entrada = [_zonas(), _vecinos()]
    resumen = build_resumen("sql", 2, entrada, {"estado_vecino": ["activo", "baja"]}, ["aviso ñ"])

    assert [t["name"] for t in resumen["tables"]] == ["vecinos", "zonas"]
    vecinos = resumen["tables"][0]
    columnas = {c["name"]: c for c in vecinos["columns"]}
    assert [c["name"] for c in vecinos["columns"]] == ["id", "rut", "estado"]
    assert columnas["id"]["nullable"] is False
    assert columnas["rut"]["unique"] is True
    assert columnas["estado"]["raw_type"] == "enum"
    assert columnas["estado"]["enum_values"] == ["activo", "baja"]
    assert vecinos["indexes"] == [{"columns": ["estado", "rut"], "unique": False}]
    assert [fk["columns"] for fk in vecinos["foreign_keys"]] == [["a_id"], ["z_id"]]
    assert vecinos["rls_policies"] == ["p1", "p2"]
    assert resumen["resumen_version"] == "1"
    assert resumen["warnings"] == ["aviso ñ"]
    validate_resumen(resumen)
    # la entrada no se muta
    assert entrada[1]["columns"][0]["nullable"] is True
    assert entrada[1]["columns"][2]["raw_type"] == "Estado_Vecino"


def test_validate_rechaza_sin_citar_valores() -> None:
    t = _zonas()
    t["columns"][0]["length"] = 0
    resumen = build_resumen("sql", 1, [t], {}, [])
    with pytest.raises(PipelineError) as error:
        validate_resumen(resumen)
    assert error.value.code == "resumen_invalido"
    assert "$.tables[0].columns[0].length" in error.value.message
    assert "(minimum)" in error.value.message


def test_validate_rechaza_lo_que_no_es_resumen() -> None:
    with pytest.raises(PipelineError) as error:
        validate_resumen({"resumen_version": "2"})
    assert error.value.code == "resumen_invalido"


def test_schema_path_por_defecto_y_por_env(monkeypatch: pytest.MonkeyPatch, tmp_path: Path) -> None:
    monkeypatch.delenv("HEFESTO_SCHEMAS_DIR", raising=False)
    assert schema_path() == RAIZ_REPO / "schemas" / "ir" / SCHEMA_FILE
    assert schema_path().is_file()

    monkeypatch.setenv("HEFESTO_SCHEMAS_DIR", str(tmp_path))
    assert schema_path() == tmp_path / SCHEMA_FILE
    with pytest.raises(PipelineError) as error:
        validate_resumen(build_resumen("sql", 1, [_zonas()], {}, []))
    assert error.value.code == "esquema_no_encontrado"


def test_dumps_es_determinista_y_utf8() -> None:
    resumen = build_resumen("sql", 1, [_zonas()], {"b": ["x"], "a": ["y"]}, ["dirección ñ"])
    texto = dumps_resumen(resumen)
    assert texto.endswith("\n")
    assert "dirección ñ" in texto
    assert texto.index('"enums"') < texto.index('"files_scanned"')
    assert json.loads(texto) == resumen
    assert dumps_resumen(build_resumen("sql", 1, [_zonas()], {"a": ["y"], "b": ["x"]}, ["dirección ñ"])) == texto
```

`data-py/tests/importer/test_importer_scanner.py`:

```python
import builtins
import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer import scanner
from hefesto_data.importer.parsers.base import (
    Index,
    ParseFailure,
    ParseResult,
    column,
    table,
)
from hefesto_data.importer.scanner import is_forbidden, scan
from hefesto_data.importer.summary import dumps_resumen


class ParserFalso:
    """Una tabla por archivo, llamada como el archivo; reacciona a marcas en el texto."""

    def __init__(self, stack: str = "sql", extensions: frozenset[str] = frozenset({".sql"})):
        self.stack = stack
        self.extensions = extensions
        self.leidos: list[str] = []

    def claims(self, rel: PurePosixPath, text: str) -> bool:
        return "NO_ES_MIO" not in text

    def parse(self, rel: PurePosixPath, text: str) -> ParseResult:
        self.leidos.append(rel.as_posix())
        lineas = text.splitlines()
        if "ROMPER" in lineas:
            raise ParseFailure(lineas.index("ROMPER") + 1, "sentencia ilegible")
        if "EXPLOTAR" in text:
            raise RuntimeError("detalle con VALOR_SECRETO_9F3A")
        if text.startswith("RLS "):
            objetivo = text.split()[1]
            indice: Index = {"columns": ["id"], "unique": False}
            return ParseResult(
                rls_enabled=[objetivo], policies=[(objetivo, "p1")], indexes=[(objetivo, indice)]
            )
        t = table(rel.name.split(".")[0], rel.as_posix(), 1)
        t["columns"] = [column("id", "int", primary=True)]
        return ParseResult(tables=[t])


def _escribir(raiz: Path, rel: str, texto: str = "x") -> Path:
    ruta = raiz / rel
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text(texto, encoding="utf-8")
    return ruta


def test_recorre_ordenado_con_rutas_relativas(tmp_path: Path) -> None:
    _escribir(tmp_path, "sub/b.sql")
    _escribir(tmp_path, "a.sql")
    _escribir(tmp_path, "notas.md")
    falso = ParserFalso()
    resumen = scan(tmp_path, parsers=[falso])

    assert falso.leidos == ["a.sql", "sub/b.sql"]
    assert resumen["source_stack"] == "sql"
    assert resumen["files_scanned"] == 2
    assert [t["source"]["file"] for t in resumen["tables"]] == ["a.sql", "sub/b.sql"]
    texto = dumps_resumen(resumen)
    assert str(tmp_path) not in texto
    assert ".." not in texto
    assert dumps_resumen(scan(tmp_path, parsers=[ParserFalso()])) == texto


def test_supabase_por_ruta(tmp_path: Path) -> None:
    _escribir(tmp_path, "supabase/migrations/0001_init.sql")
    assert scan(tmp_path, parsers=[ParserFalso()])["source_stack"] == "supabase"


@pytest.mark.parametrize("carpeta", [".git", "node_modules", "vendor", ".venv", "dist", "build"])
def test_ignora_carpetas_de_dependencias(tmp_path: Path, carpeta: str) -> None:
    _escribir(tmp_path, f"{carpeta}/oculta.sql")
    _escribir(tmp_path, "visible.sql")
    falso = ParserFalso()
    scan(tmp_path, parsers=[falso])
    assert falso.leidos == ["visible.sql"]


@pytest.mark.parametrize(
    ("nombre", "prohibido"),
    [
        (".env", True),
        (".env.local", True),
        (".ENV.sql", True),
        ("llave.pem", True),
        ("servidor.key", True),
        ("id_rsa", True),
        ("id_rsa.pub", True),
        ("dump.sql.gz", True),
        ("esquema.sql", False),
        ("environment.sql", False),
    ],
)
def test_is_forbidden(nombre: str, prohibido: bool) -> None:
    assert is_forbidden(nombre) is prohibido


def test_nunca_abre_secretos_ni_dumps(tmp_path: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    secretos = [".env", ".env.local", ".env.sql", "llave.pem", "servidor.key", "id_rsa", "id_rsa.pub"]
    for nombre in [*secretos, "dump.sql.gz"]:
        _escribir(tmp_path, nombre, "CREATE TABLE secreta (clave text);")
    _escribir(tmp_path, "ok.sql")
    abiertos: list[str] = []

    def espia(ruta: Any, *args: Any, **kwargs: Any) -> Any:
        abiertos.append(Path(ruta).name)
        return builtins.open(ruta, *args, **kwargs)

    monkeypatch.setattr(scanner, "open", espia, raising=False)
    sufijos = frozenset({".sql", ".pem", ".key", ".gz", ".pub", ".local", ""})
    resumen = scan(tmp_path, parsers=[ParserFalso(extensions=sufijos)])

    assert abiertos == ["ok.sql"]
    assert [t["name"] for t in resumen["tables"]] == ["ok"]


def test_no_sigue_enlaces_que_salen_de_la_raiz(tmp_path: Path) -> None:
    origen = tmp_path / "origen"
    fuera = tmp_path / "fuera"
    _escribir(fuera, "secreto.sql")
    _escribir(origen, "ok.sql")
    (origen / "enlace.sql").symlink_to(fuera / "secreto.sql")
    (origen / "carpeta").symlink_to(fuera, target_is_directory=True)
    falso = ParserFalso()
    resumen = scan(origen, parsers=[falso])

    assert falso.leidos == ["ok.sql"]
    assert "carpeta: enlace simbólico a directorio, no se sigue" in resumen["warnings"]
    assert "enlace.sql: enlace simbólico fuera del origen, se ignoró" in resumen["warnings"]


def test_tope_de_archivos(tmp_path: Path) -> None:
    for nombre in ("a.sql", "b.sql", "c.sql"):
        _escribir(tmp_path, nombre)
    resumen = scan(tmp_path, max_files=2, parsers=[ParserFalso()])
    assert resumen["files_scanned"] == 2
    assert resumen["warnings"] == ["se alcanzó el tope de 2 archivos; el resto no se leyó"]


def test_tope_de_bytes(tmp_path: Path) -> None:
    _escribir(tmp_path, "a.sql", "x")
    _escribir(tmp_path, "grande.sql", "x" * 50)
    falso = ParserFalso()
    resumen = scan(tmp_path, max_bytes=10, parsers=[falso])
    assert falso.leidos == ["a.sql"]
    assert resumen["warnings"] == ["grande.sql: supera el tope de 10 bytes, se omitió"]


def test_archivo_que_no_parsea_es_aviso_con_linea(tmp_path: Path) -> None:
    _escribir(tmp_path, "a.sql")
    _escribir(tmp_path, "roto.sql", "linea uno\nROMPER\n")
    _escribir(tmp_path, "explota.sql", "EXPLOTAR")
    resumen = scan(tmp_path, parsers=[ParserFalso()])

    assert resumen["files_scanned"] == 3
    assert resumen["warnings"] == [
        "explota.sql:1: el parser sql no pudo interpretar el archivo (RuntimeError)",
        "roto.sql:2: sentencia ilegible",
    ]
    assert "VALOR_SECRETO_9F3A" not in json.dumps(resumen, ensure_ascii=False)


def test_tabla_repetida_conserva_la_primera(tmp_path: Path) -> None:
    _escribir(tmp_path, "a.sql")
    _escribir(tmp_path, "sub/a.sql")
    resumen = scan(tmp_path, parsers=[ParserFalso()])
    assert [t["source"]["file"] for t in resumen["tables"]] == ["a.sql"]
    assert resumen["warnings"] == [
        "sub/a.sql:1: la tabla a ya se declaró en a.sql; se conserva la primera"
    ]


def test_operaciones_diferidas_sobre_tablas(tmp_path: Path) -> None:
    _escribir(tmp_path, "a.sql")
    _escribir(tmp_path, "b_rls.sql", "RLS a")
    _escribir(tmp_path, "c_rls.sql", "RLS fantasma")
    resumen = scan(tmp_path, parsers=[ParserFalso()])
    tabla = resumen["tables"][0]
    assert tabla["rls_enabled"] is True
    assert tabla["rls_policies"] == ["p1"]
    assert tabla["indexes"] == [{"columns": ["id"], "unique": False}]
    assert resumen["warnings"] == [
        "c_rls.sql: ENABLE ROW LEVEL SECURITY sobre la tabla fantasma que no se declaró",
        "c_rls.sql: política p1 sobre la tabla fantasma que no se declaró",
        "c_rls.sql: índice sobre la tabla fantasma que no se declaró",
    ]


def test_sql_se_descarta_si_hay_orm(tmp_path: Path) -> None:
    _escribir(tmp_path, "prisma/schema.prisma")
    _escribir(tmp_path, "prisma/migrations/0001/migration.sql")
    sql = ParserFalso()
    prisma = ParserFalso("nodejs-prisma", frozenset({".prisma"}))
    resumen = scan(tmp_path, parsers=[sql, prisma])
    assert resumen["source_stack"] == "nodejs-prisma"
    assert resumen["files_scanned"] == 1
    assert sql.leidos == []
    assert resumen["warnings"] == [
        "se ignoraron 1 archivos .sql porque el origen declara su esquema en nodejs-prisma"
    ]


def test_dos_orm_es_mixed(tmp_path: Path) -> None:
    _escribir(tmp_path, "prisma/schema.prisma")
    _escribir(tmp_path, "app/models.py")
    prisma = ParserFalso("nodejs-prisma", frozenset({".prisma"}))
    django = ParserFalso("python-django", frozenset({".py"}))
    assert scan(tmp_path, parsers=[prisma, django])["source_stack"] == "mixed"


def test_errores_de_origen(tmp_path: Path) -> None:
    casos = [
        (tmp_path / "no-existe", "origen_inexistente"),
        (_escribir(tmp_path, "archivo.sql"), "origen_no_directorio"),
    ]
    vacio = tmp_path / "vacio"
    vacio.mkdir()
    _escribir(vacio, "LEEME.md")
    _escribir(vacio, "ajeno.sql", "NO_ES_MIO")
    casos.append((vacio, "sin_esquemas"))
    for ruta, codigo in casos:
        with pytest.raises(PipelineError) as error:
            scan(ruta, parsers=[ParserFalso()])
        assert error.value.code == codigo
        assert str(tmp_path) not in error.value.message
```

Verificación:
1. `cd data-py && uv sync --locked --extra importer` → salida 0.
2. `cd data-py && uv run --extra importer pytest tests/importer -q` → verde.
3. `cd data-py && uv run --extra importer ruff check . && uv run --extra importer ruff format --check . && uv run --extra importer mypy && uv run --extra importer bandit -q -r src`
   → todo en 0.

Criterios: `pyproject.toml` con los dos rangos exactos en el extra `importer` (no en `dependencies`) y `uv.lock`
coherente; `uv sync --locked` sin extra también sale 0; los 15+ tests verdes; ningún archivo
prohibido se abre.

## Tarea 2: parser SQL (sqlglot), fixture `supabase-sql` y subcomando `import-scan`

Archivos:
- `data-py/src/hefesto_data/importer/parsers/sql_ddl.py` — objeto `SQL_DDL` (`stack = "sql"`,
  `extensions = frozenset({".sql"})`, `claims` siempre verdadero). `parse(rel, text)`:
  1. Dialecto: `"mysql"` si el texto tiene `` ` `` o `ENGINE=`/`AUTO_INCREMENT` (sin distinguir mayúsculas);
     `"sqlite"` si tiene `AUTOINCREMENT` (sin guion bajo); si no `"postgres"`.
  2. Bloques `COPY … FROM stdin;`: la línea del `COPY` se conserva (para avisarla) y las líneas de datos que la
     siguen, hasta la línea `\.` inclusive, se reemplazan por líneas vacías (se conservan los números de línea; los
     datos nunca llegan al tokenizador).
  3. Todo el uso de sqlglot dentro de un context manager `_sqlglot_silencioso()` que pone
     `logging.getLogger("sqlglot").disabled = True` y lo restaura en `finally`.
  4. `Dialect.get_or_raise(d).tokenize(texto)`; `TokenError` → `ParseFailure(texto.count("\n", 0, e.start) + 1,
     "no se pudo tokenizar el SQL")`. Sentencias = grupos de tokens separados por `TokenType.SEMICOLON`; línea de la
     sentencia = `tokens[0].line`; texto = `texto[primer.start : ultimo.end + 1]`.
  5. Clasificación por las primeras palabras (`text.upper()`):
     - `INSERT|COPY|UPDATE|DELETE|MERGE` → aviso `f"{rel}:{linea}: sentencia {PALABRA} descartada sin leer sus
       valores"`; **no** se parsea.
     - `CREATE POLICY <nombre> ON <nombre calificado>` → `policies.append((tabla, nombre))` (por tokens; nombre
       calificado = identificadores separados por `.`, se toma el último).
     - `ALTER TABLE [ONLY] [IF EXISTS] <nombre calificado> … ENABLE ROW LEVEL SECURITY` (también `FORCE`) →
       `rls_enabled.append(tabla)`. Otro `ALTER TABLE` → aviso `f"{rel}:{linea}: ALTER TABLE no soportado, se
       ignoró"`.
     - `CREATE [OR REPLACE] [UNLOGGED|TEMP|TEMPORARY] TABLE`, `CREATE TYPE`, `CREATE [UNIQUE] INDEX` →
       `sqlglot.parse_one(sql, read=d)`; `ParseError` → aviso `f"{rel}:{linea + e.errors[0]['line'] - 1}: sentencia
       DDL ilegible, se ignoró"`; resultado `exp.Command` → aviso `f"{rel}:{linea}: sentencia DDL no soportada,
       se ignoró"`.
     - Cualquier otra (SET, BEGIN, GRANT, COMMENT, CREATE EXTENSION/FUNCTION, DO…) → se ignora sin aviso.
  6. `CREATE TABLE`: `name` = `create.this.this.name`; `source = {file: rel, line}`. Por `ColumnDef`:
     `raw_type` = `kind.this.name.lower()`, salvo `USERDEFINED` → último segmento de `kind.args["kind"].sql()` sin
     comillas, en minúscula. Parámetros: tipos `varchar, char, nvarchar, nchar, varbinary, binary, bit` → `length`;
     `decimal` → `precision`, `scale`; `enum` (MySQL) → `raw_type="enum"`, `enum_values` con los literales.
     Restricciones: `PrimaryKey…`→`primary`; `NotNull…`→`nullable=False` (por defecto `nullable=True`);
     `Unique…`→`unique`; `Default…`: `Literal` string → valor, `Literal` número → `int`/`float`, `Boolean` →
     `bool`, `Null` → `None`, `Neg(Literal)` → número negativo, otro → `expr.sql(dialect=d).lower()`;
     `Reference` → FK de una columna. A nivel tabla: `Constraint` con `ForeignKey` → FK (varias columnas);
     `PrimaryKey` → `primary=True` en esas columnas; `UniqueColumnConstraint` → índice `unique=True`;
     `IndexColumnConstraint` → índice `unique=False`. Nombres: `e.name` si es `Identifier`, si no
     `e.find(exp.Identifier).name`. FK: `ref_table` = nombre de la tabla referida sin esquema; `ref_columns` =
     las columnas o `["id"]` si no vienen; `on_delete` desde `options` con
     `re.search(r"ON\s+DELETE\s+(CASCADE|RESTRICT|NO\s+ACTION|SET\s+NULL|SET\s+DEFAULT)", o, re.I)`:
     cascade→`cascade`, restrict/no action→`restrict`, set null→`set_null`, set default o ausente→`None`.
  7. `CREATE TYPE … AS ENUM` → `enums[nombre_sin_esquema] = [literales]`; otro `CREATE TYPE` se ignora.
  8. `CREATE INDEX` → `indexes.append((tabla_sin_esquema, {"columns": [...], "unique": bool(create.args.get("unique"))}))`
     con las columnas de `index.args["params"].args["columns"]`.
- `data-py/src/hefesto_data/importer/parsers/__init__.py`: `DEFAULT_PARSERS = (SQL_DDL,)`.
- `data-py/src/hefesto_data/cli.py`: `_SUBCOMMANDS` agrega `"import-scan"`; subparser `import-scan`
  (`add_help=False, allow_abbrev=False`, `_add_help`, `_add_json`) con posicional `origen`, `--max-files` (`int`,
  default `5000`) y `--max-bytes` (`int`, default `2097152`) — literales en `cli.py` con un comentario que remite a
  `scanner.DEFAULT_MAX_*`, porque `cli.py` **no** importa nada de `hefesto_data.importer` a nivel de módulo (el
  extra puede faltar). `_respond_import_scan`: valores < 1 → `UsageError("--max-files debe ser mayor que cero")` /
  `("--max-bytes …")`; luego, **dentro de la función**, `from hefesto_data.importer.scanner import scan` y
  `from hefesto_data.importer.summary import dumps_resumen` envueltos en `try/except ImportError as e`: si
  `e.name` está en `{"sqlglot", "jsonschema"}` (o empieza con `"sqlglot."`/`"jsonschema."`) →
  `PipelineError("extra_ausente", "instala con: uv sync --extra importer")`; otro `ImportError` se relanza. Luego
  `scan(Path(origen), max_files=…, max_bytes=…)`; con `--json` imprime
  `render("import-scan", data={"resumen": resumen})`; sin `--json` imprime `dumps_resumen(resumen)` (`end=""`).
  Los `PipelineError` siguen el camino existente (salida 1 con su código).
- `data-py/README.md`: sección corta `## import-scan: resumen estructural de un repo origen` (qué lee, qué nunca
  abre, topes, instalación con `uv sync --extra importer`, códigos `origen_inexistente`, `origen_no_directorio`,
  `sin_esquemas`, `resumen_invalido`, `esquema_no_encontrado`, `extra_ausente`) y agregar esos códigos a la lista «Códigos de error dentro del sobre».
- Fixture e2e `tests/Generador/fixtures/import/supabase-sql/supabase/migrations/20240101000000_esquema.sql`:

```sql
-- Esquema sintético para pruebas de scaffold import. Datos 100 % ficticios.
create type public.estado_solicitud as enum ('pendiente', 'en_revision', 'resuelta');

create table public.vecinos (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null,
  rut varchar(12) not null unique,
  nombre text not null,
  telefono varchar(20),
  email text,
  creado_en timestamptz not null default now()
);

create table public.solicitudes (
  id bigserial primary key,
  tenant_id uuid not null,
  vecino_id uuid not null references public.vecinos (id) on delete cascade,
  estado public.estado_solicitud not null default 'pendiente',
  monto numeric(12, 2),
  detalle text
);

create index solicitudes_tenant_idx on public.solicitudes (tenant_id);
```

- `tests/Generador/fixtures/import/supabase-sql/supabase/migrations/20240102000000_rls.sql`:

```sql
alter table public.vecinos enable row level security;
alter table public.solicitudes enable row level security;

create policy "vecinos_por_tenant" on public.vecinos
  for select using (tenant_id = (auth.jwt() ->> 'tenant_id')::uuid);

create policy "solicitudes_por_tenant" on public.solicitudes
  for all using (tenant_id = (auth.jwt() ->> 'tenant_id')::uuid);

-- Semilla ficticia: el importador debe descartarla sin leer sus valores.
insert into public.vecinos (id, tenant_id, rut, nombre, telefono, email)
values ('00000000-0000-4000-8000-000000000001', '00000000-0000-4000-8000-0000000000aa',
        '11.111.111-1', 'Vecina Ficticia Uno', '+56 9 0000 0001', 'ficticia.uno@example.invalid');
```

- `data-py/tests/importer/esperados/supabase-sql.json`: generado con `HEFESTO_ACTUALIZAR_ESPERADOS=1` y revisado.

Test primero — `data-py/tests/importer/test_importer_sql_ddl.py`:

```python
import json
import logging
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.importer.parsers.sql_ddl import SQL_DDL
from hefesto_data.importer.scanner import scan

RAIZ_REPO = Path(__file__).resolve().parents[3]
SUPABASE = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import" / "supabase-sql"
CENTINELAS = [
    "11.111.111-1",
    "Vecina Ficticia Uno",
    "ficticia.uno@example.invalid",
    "+56 9 0000 0001",
    "00000000-0000-4000-8000-000000000001",
]


def _escanear(tmp_path: Path, archivos: dict[str, str]) -> Any:
    for rel, texto in archivos.items():
        ruta = tmp_path / rel
        ruta.parent.mkdir(parents=True, exist_ok=True)
        ruta.write_text(texto, encoding="utf-8")
    return scan(tmp_path)


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


def test_fixture_supabase_e2e(comparar_con_esperado: Any) -> None:
    resumen = scan(SUPABASE)
    assert resumen["source_stack"] == "supabase"
    assert resumen["files_scanned"] == 2
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["solicitudes", "vecinos"]

    vecinos = tablas["vecinos"]
    assert vecinos["source"] == {
        "file": "supabase/migrations/20240101000000_esquema.sql",
        "line": 4,
    }
    assert [c["name"] for c in vecinos["columns"]] == [
        "id", "tenant_id", "rut", "nombre", "telefono", "email", "creado_en",
    ]
    cols = _columnas(vecinos)
    assert cols["id"]["raw_type"] == "uuid"
    assert cols["id"]["primary"] is True
    assert cols["id"]["default"] == "gen_random_uuid()"
    assert cols["rut"] == {
        "name": "rut", "raw_type": "varchar", "nullable": False, "primary": False,
        "unique": True, "default": None, "enum_values": None, "length": 12,
        "precision": None, "scale": None,
    }
    assert (cols["telefono"]["raw_type"], cols["telefono"]["length"]) == ("varchar", 20)
    assert cols["telefono"]["nullable"] is True
    assert (cols["email"]["raw_type"], cols["email"]["nullable"]) == ("text", True)
    assert cols["creado_en"]["raw_type"] == "timestamptz"
    assert cols["creado_en"]["default"] == "current_timestamp"
    assert vecinos["rls_enabled"] is True
    assert vecinos["rls_policies"] == ["vecinos_por_tenant"]

    solicitudes = tablas["solicitudes"]
    cols = _columnas(solicitudes)
    assert cols["id"]["raw_type"] == "bigserial"
    assert cols["estado"]["raw_type"] == "enum"
    assert cols["estado"]["enum_values"] == ["pendiente", "en_revision", "resuelta"]
    assert cols["estado"]["default"] == "pendiente"
    assert (cols["monto"]["raw_type"], cols["monto"]["precision"], cols["monto"]["scale"]) == (
        "decimal", 12, 2,
    )
    assert solicitudes["foreign_keys"] == [
        {"columns": ["vecino_id"], "ref_table": "vecinos", "ref_columns": ["id"],
         "on_delete": "cascade"}
    ]
    assert solicitudes["indexes"] == [{"columns": ["tenant_id"], "unique": False}]
    assert solicitudes["rls_enabled"] is True
    assert solicitudes["rls_policies"] == ["solicitudes_por_tenant"]

    assert resumen["enums"] == {"estado_solicitud": ["pendiente", "en_revision", "resuelta"]}
    assert resumen["warnings"] == [
        "supabase/migrations/20240102000000_rls.sql:11: "
        "sentencia INSERT descartada sin leer sus valores"
    ]
    serializado = json.dumps(resumen, ensure_ascii=False)
    for centinela in CENTINELAS:
        assert centinela not in serializado
    comparar_con_esperado("supabase-sql", resumen)


def test_restricciones_a_nivel_tabla(tmp_path: Path) -> None:
    resumen = _escanear(tmp_path, {"db/esquema.sql": (
        "create table areas (id int primary key);\n"
        "create table personas (\n"
        "  a int, b int, area_id int, jefe_id int, codigo text,\n"
        "  primary key (a),\n"
        "  unique (a, b),\n"
        "  unique (codigo),\n"
        "  constraint fk_area foreign key (area_id)\n"
        "    references public.areas (id) on delete set null,\n"
        "  constraint fk_jefe foreign key (jefe_id) references areas on delete no action\n"
        ");\n"
    )})
    personas = {t["name"]: t for t in resumen["tables"]}["personas"]
    cols = _columnas(personas)
    assert cols["a"]["primary"] is True
    assert cols["a"]["nullable"] is False
    assert cols["codigo"]["unique"] is True
    assert personas["indexes"] == [{"columns": ["a", "b"], "unique": True}]
    assert personas["foreign_keys"] == [
        {"columns": ["area_id"], "ref_table": "areas", "ref_columns": ["id"], "on_delete": "set_null"},
        {"columns": ["jefe_id"], "ref_table": "areas", "ref_columns": ["id"], "on_delete": "restrict"},
    ]


def test_mysql_y_sqlite(tmp_path: Path) -> None:
    resumen = _escanear(tmp_path, {
        "mysql.sql": (
            "CREATE TABLE `usuarios` (\n"
            "  `id` int unsigned NOT NULL AUTO_INCREMENT,\n"
            "  `estado` enum('activo','baja') DEFAULT 'activo',\n"
            "  `email` varchar(255) NOT NULL,\n"
            "  PRIMARY KEY (`id`),\n"
            "  KEY `k_estado` (`estado`)\n"
            ") ENGINE=InnoDB;\n"
        ),
        "sqlite.sql": (
            "CREATE TABLE notas (id INTEGER PRIMARY KEY AUTOINCREMENT, texto TEXT NOT NULL);\n"
        ),
    })
    tablas = {t["name"]: t for t in resumen["tables"]}
    usuarios = _columnas(tablas["usuarios"])
    assert usuarios["id"]["primary"] is True
    assert usuarios["estado"]["raw_type"] == "enum"
    assert usuarios["estado"]["enum_values"] == ["activo", "baja"]
    assert usuarios["email"]["length"] == 255
    assert tablas["usuarios"]["indexes"] == [{"columns": ["estado"], "unique": False}]
    notas = _columnas(tablas["notas"])
    assert (notas["id"]["raw_type"], notas["id"]["primary"]) == ("int", True)
    assert (notas["texto"]["raw_type"], notas["texto"]["nullable"]) == ("text", False)


def test_datos_se_descartan_sin_leer_valores(tmp_path: Path, capfd: pytest.CaptureFixture[str]) -> None:
    texto = (
        "create table t (id int primary key, nombre text);\n"
        "COPY public.t (id, nombre) FROM stdin;\n"
        "1\tCENTINELA_COPY;con punto y coma\n"
        "\\.\n"
        "update t set nombre = 'CENTINELA_UPDATE';\n"
        "delete from t where nombre = 'CENTINELA_DELETE';\n"
        "create table u (id int);\n"
    )
    resultado = SQL_DDL.parse(PurePosixPath("datos.sql"), texto)
    assert [t["name"] for t in resultado.tables] == ["t", "u"]
    assert resultado.tables[1]["source"]["line"] == 7
    assert resultado.warnings == [
        "datos.sql:2: sentencia COPY descartada sin leer sus valores",
        "datos.sql:5: sentencia UPDATE descartada sin leer sus valores",
        "datos.sql:6: sentencia DELETE descartada sin leer sus valores",
    ]
    serializado = json.dumps(resultado.warnings + [t["name"] for t in resultado.tables])
    assert "CENTINELA" not in serializado
    assert capfd.readouterr().err == ""


def test_ddl_ilegible_es_aviso_sin_texto_ni_stderr(
    tmp_path: Path, capfd: pytest.CaptureFixture[str], caplog: pytest.LogCaptureFixture
) -> None:
    caplog.set_level(logging.DEBUG)
    texto = (
        "create table buena (id int);\n"
        "\n"
        "create table mala (id int default 'CENTINELA_DDL' references);\n"
        "create table rara id int;\n"
        "alter table buena add column x int;\n"
    )
    resultado = SQL_DDL.parse(PurePosixPath("m.sql"), texto)
    assert [t["name"] for t in resultado.tables] == ["buena"]
    assert resultado.warnings == [
        "m.sql:3: sentencia DDL ilegible, se ignoró",
        "m.sql:4: sentencia DDL no soportada, se ignoró",
        "m.sql:5: ALTER TABLE no soportado, se ignoró",
    ]
    assert "CENTINELA" not in " ".join(resultado.warnings)
    assert "CENTINELA" not in caplog.text
    assert capfd.readouterr().err == ""
    assert logging.getLogger("sqlglot").disabled is False


def test_texto_sin_cerrar_es_parse_failure_con_linea() -> None:
    from hefesto_data.importer.parsers.base import ParseFailure

    with pytest.raises(ParseFailure) as fallo:
        SQL_DDL.parse(PurePosixPath("x.sql"), "create table a (id int);\nselect 'sin cerrar;\n")
    assert fallo.value.line == 2
```

`data-py/tests/importer/test_importer_cli.py`:

```python
import json
import subprocess
import sys
from pathlib import Path

import pytest

from hefesto_data.cli import main

RAIZ_REPO = Path(__file__).resolve().parents[3]
SUPABASE = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import" / "supabase-sql"


def _sobre(salida: str) -> dict[str, object]:
    lineas = salida.splitlines()
    assert len(lineas) == 1
    sobre = json.loads(lineas[0])
    assert isinstance(sobre, dict)
    return sobre


def test_import_scan_json(capsys: pytest.CaptureFixture[str]) -> None:
    assert main(["--json", "import-scan", str(SUPABASE)]) == 0
    salida = capsys.readouterr()
    assert salida.err == ""
    sobre = _sobre(salida.out)
    assert sobre["ok"] is True
    assert sobre["command"] == "import-scan"
    data = sobre["data"]
    assert isinstance(data, dict)
    assert data["resumen"]["source_stack"] == "supabase"
    assert "11.111.111-1" not in salida.out


def test_import_scan_json_despues_del_subcomando(capsys: pytest.CaptureFixture[str]) -> None:
    assert main(["import-scan", str(SUPABASE), "--max-files", "10", "--json"]) == 0
    assert _sobre(capsys.readouterr().out)["ok"] is True


def test_import_scan_humano(capsys: pytest.CaptureFixture[str]) -> None:
    assert main(["import-scan", str(SUPABASE)]) == 0
    assert json.loads(capsys.readouterr().out)["resumen_version"] == "1"


@pytest.mark.parametrize(
    ("ruta", "codigo"),
    [("no-existe", "origen_inexistente"), ("archivo.txt", "origen_no_directorio"), ("vacio", "sin_esquemas")],
)
def test_import_scan_errores(
    tmp_path: Path, ruta: str, codigo: str, capsys: pytest.CaptureFixture[str]
) -> None:
    (tmp_path / "archivo.txt").write_text("x", encoding="utf-8")
    (tmp_path / "vacio").mkdir()
    assert main(["--json", "import-scan", str(tmp_path / ruta)]) == 1
    salida = capsys.readouterr()
    assert salida.err == ""
    sobre = _sobre(salida.out)
    assert sobre["ok"] is False
    assert sobre["data"] is None
    error = sobre["error"]
    assert isinstance(error, dict)
    assert error["code"] == codigo


@pytest.mark.parametrize(
    "argv",
    [
        ["--json", "import-scan"],
        ["--json", "import-scan", ".", "--max-files", "0"],
        ["--json", "import-scan", ".", "--max-bytes", "-1"],
        ["--json", "import-scan", ".", "--max-f", "3"],
    ],
)
def test_import_scan_uso_invalido(argv: list[str], capsys: pytest.CaptureFixture[str]) -> None:
    assert main(argv) == 2
    error = _sobre(capsys.readouterr().out)["error"]
    assert isinstance(error, dict)
    assert error["code"] == "usage"


def test_import_scan_sin_extra(
    monkeypatch: pytest.MonkeyPatch, capsys: pytest.CaptureFixture[str]
) -> None:
    """Sin sqlglot instalado: error estable con la instrucción, no un `internal`."""
    for modulo in list(sys.modules):
        if modulo.startswith("hefesto_data.importer"):
            monkeypatch.delitem(sys.modules, modulo)
    monkeypatch.setitem(sys.modules, "sqlglot", None)
    assert main(["--json", "import-scan", str(SUPABASE)]) == 1
    salida = capsys.readouterr()
    assert salida.err == ""
    error = _sobre(salida.out)["error"]
    assert error == {"code": "extra_ausente", "message": "instala con: uv sync --extra importer"}


def test_cli_no_importa_el_importador_al_cargar() -> None:
    codigo = (
        "import sys, hefesto_data.cli; "
        "print(any(m.startswith('hefesto_data.importer') for m in sys.modules))"
    )
    salida = subprocess.run(
        [sys.executable, "-c", codigo], capture_output=True, text=True, check=True
    ).stdout
    assert salida.strip() == "False"
```

Verificación:
1. `cd data-py && HEFESTO_ACTUALIZAR_ESPERADOS=1 uv run --extra importer pytest tests/importer/test_importer_sql_ddl.py -q`
   (genera el dorado; abrirlo y comprobar a mano que coincide con las aserciones y no trae centinelas).
2. `cd data-py && uv run --extra importer pytest -q` → verde (toda la batería, incluido `test_cli_base.py`).
3. `cd data-py && uv run --extra importer ruff check . && uv run --extra importer ruff format --check . && uv run --extra importer mypy && uv run --extra importer bandit -q -r src`.

Criterios: el dorado `supabase-sql.json` existe y la comparación es exacta sin la variable de entorno; ningún
valor del INSERT aparece; stderr vacío con `--json`.

## Tarea 3: lexer propio y parser Prisma; fixture `nodejs-prisma`

Archivos:
- `data-py/src/hefesto_data/importer/parsers/_lexer.py`:
  - `TokenKind = Literal["ident", "string", "number", "punct", "variable"]`;
    `@dataclass(frozen=True, slots=True) class Token: kind: TokenKind; text: str; line: int`;
    `class LexError(Exception)` con atributo `line: int`.
  - `tokenize(text: str, *, hash_comments: bool = False, php_variables: bool = False) -> list[Token]`: salta
    espacios, `//…` y `/* … */` (y `#…` si `hash_comments`); strings `'…'`, `"…"` y `` `…` `` con escapes `\\`,
    `\'`, `\"` (el token lleva el contenido sin comillas); números `\d+(\.\d+)?`; identificadores
    `[A-Za-z_][A-Za-z0-9_]*` (con `$` permitido dentro y al inicio si `not php_variables`); con `php_variables`,
    `$nombre` es `variable` con texto `nombre`; puntuación de varios caracteres `=>`, `->`, `::`, `?.`, `@@`, `...`
    y si no un carácter. String o comentario sin cerrar → `LexError(line)` con la línea donde empezó.
  - `@dataclass(frozen=True, slots=True) class Opaque: text: str; tokens: tuple[Token, ...]` — expresión no
    literal; `text` = tokens unidos sin espacios, con los strings re-entrecomillados con `"`.
  - `Value = str | int | float | bool | None | list["Value"] | dict[str, "Value"] | Opaque`.
  - `skip_balanced(tokens: Sequence[Token], i: int) -> int`: `tokens[i]` es `(`, `[` o `{`; devuelve el índice
    siguiente al cierre que le corresponde; cierre ausente o que no corresponde (`( ]`) →
    `LexError(tokens[i].line)`.
  - `parse_value(tokens, i) -> tuple[Value, int]`: string → `str`; número → `int`/`float`; `true/false/null`
    (sin distinguir mayúsculas) → `bool`/`None`; `-` + número → negativo; `[ … ]` → `list`, o `dict` si los
    elementos son `clave => valor` (PHP); `{ clave: valor, … }` → `dict` (clave identificador o string; clave sola
    → `Opaque` con ese identificador); cualquier otra cosa → `Opaque` que consume hasta `,` o cierre de nivel 0.
  - `parse_call_args(tokens, i) -> tuple[list[Value], dict[str, Value], int]`: `tokens[i]` es `(`; argumentos
    posicionales y nombrados (`ident :` en el nivel 0, estilo Prisma/PHP 8); devuelve el índice tras `)`.
  - `names(value: Value) -> list[str]`: `str` → `[str]`; `Opaque` → `[text]`; `list` → aplanado.
- `data-py/src/hefesto_data/importer/parsers/prisma.py` — objeto `PRISMA` (`stack = "nodejs-prisma"`,
  `extensions = frozenset({".prisma"})`, `claims` siempre verdadero). `parse`:
  - `tokenize(text)`; `LexError` → `ParseFailure(e.line, "texto sin cerrar")`. Bloques `model|enum|view|type|
    generator|datasource <Nombre> { … }`; llave sin cierre → `ParseFailure(linea_del_bloque, "bloque sin cerrar")`.
    `view` y `type` → aviso `f"{rel}:{linea}: bloque {kw} {Nombre} no se interpreta"`.
  - `enum`: un valor por línea; `@map("x")` reemplaza el nombre. `enums[Nombre] = valores`.
  - `model`: tokens del cuerpo agrupados por `line`. Línea que empieza con `@@`: `@@map("t")` → nombre de tabla,
    `@@index([..])` → índice, `@@unique([..])` → índice único, `@@id([..])` → `primary` en esas columnas.
    Línea de campo: `nombre Tipo` + `?` (nullable) o `[` `]` (lista) + atributos `@nombre(.nombre)*(args)?`.
  - Campo cuyo tipo es otro `model` del archivo (o lista) → relación, **no** columna. Si trae
    `@relation(fields: [..], references: [..], onDelete: X)` → FK con `columns` = nombres de BD de `fields`,
    `ref_table` = nombre de tabla del modelo destino (su `@@map` o su nombre), `ref_columns` = nombres de BD de
    `references` en el destino; `onDelete`: `Cascade`→cascade, `Restrict`/`NoAction`→restrict, `SetNull`→set_null,
    otro o ausente→`None`. La resolución de nombres se hace después de leer todo el archivo.
  - Columna: `name` = `@map("x")` o el nombre del campo; `raw_type` = `@db.<Tipo>` en minúscula si existe
    (`varchar`, `uuid`, `decimal`, `text`…; sus argumentos: `varchar/char` → `length`, `decimal` →
    `precision, scale`), si no el escalar en minúscula (`string`, `int`, `bigint`, `float`, `decimal`, `boolean`,
    `datetime`, `json`, `bytes`) o el nombre del enum en minúscula (lo resuelve `build_resumen`). Lista escalar →
    `raw_type + "[]"` y aviso `f"{rel}:{linea}: lista escalar {campo} no se interpreta del todo"`.
    `@id` → primary; `@unique` → unique; `@default(v)` → `default` (literal o `Opaque.text`: `uuid()`, `now()`,
    `autoincrement()`, `PENDIENTE`); `nullable` = tiene `?`.
  - `source = {file: rel, line: línea de la palabra model}`.
- `parsers/__init__.py`: `DEFAULT_PARSERS = (SQL_DDL, PRISMA)`.
- Fixture `tests/Generador/fixtures/import/nodejs-prisma/prisma/schema.prisma`:

```prisma
// Esquema sintético para pruebas de scaffold import. Datos 100 % ficticios.
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

/// Estados de una atención.
enum EstadoAtencion {
  PENDIENTE
  ATENDIDA
  CERRADA   @map("cerrada_final")
}

model Tenant {
  id      String   @id @default(uuid()) @db.Uuid
  nombre  String   @db.VarChar(120)
  vecinos Vecino[]

  @@map("tenants")
}

model Vecino {
  id         String     @id @default(uuid()) @db.Uuid
  tenantId   String     @db.Uuid
  rut        String     @unique @db.VarChar(12)
  nombre     String     @db.VarChar(120)
  telefono   String?    @db.VarChar(20)
  email      String?    @unique
  creadoEn   DateTime   @default(now()) @map("creado_en")
  tenant     Tenant     @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  atenciones Atencion[]

  @@index([tenantId])
  @@map("vecinos")
}

model Atencion {
  id       Int            @id @default(autoincrement())
  vecinoId String         @db.Uuid
  tenantId String         @db.Uuid
  estado   EstadoAtencion @default(PENDIENTE)
  monto    Decimal        @db.Decimal(10, 2)
  detalle  String?
  vecino   Vecino         @relation(fields: [vecinoId], references: [id], onDelete: Restrict)

  @@unique([vecinoId, estado])
}
```

- `tests/Generador/fixtures/import/nodejs-prisma/prisma/migrations/20260101000000_init/migration.sql`:

```sql
-- Generado por prisma migrate (sintético). El importador lo ignora porque existe schema.prisma.
CREATE TABLE "tenants" ("id" UUID NOT NULL, "nombre" VARCHAR(120) NOT NULL, CONSTRAINT "tenants_pkey" PRIMARY KEY ("id"));
```

- `data-py/tests/importer/esperados/nodejs-prisma.json` (generado y revisado).

Test primero — `data-py/tests/importer/test_importer_lexer.py`:

```python
import pytest

from hefesto_data.importer.parsers._lexer import (
    LexError,
    Opaque,
    names,
    parse_call_args,
    parse_value,
    skip_balanced,
    tokenize,
)


def test_tokeniza_strings_comentarios_y_lineas() -> None:
    tokens = tokenize("a // fin\n/* bloque\n */ 'x\\'y' \"z\" `t` 12 3.5 => -> :: ?.")
    assert [(t.kind, t.text, t.line) for t in tokens] == [
        ("ident", "a", 1),
        ("string", "x'y", 3),
        ("string", "z", 3),
        ("string", "t", 3),
        ("number", "12", 3),
        ("number", "3.5", 3),
        ("punct", "=>", 3),
        ("punct", "->", 3),
        ("punct", "::", 3),
        ("punct", "?.", 3),
    ]


def test_modo_php() -> None:
    tokens = tokenize("# comentario\n$table->string('rut');", hash_comments=True, php_variables=True)
    assert [(t.kind, t.text) for t in tokens][:3] == [
        ("variable", "table"),
        ("punct", "->"),
        ("ident", "string"),
    ]
    assert tokens[0].line == 2


@pytest.mark.parametrize("texto", ["'sin cerrar", "/* sin cerrar", "a\n\"x"])
def test_texto_sin_cerrar(texto: str) -> None:
    with pytest.raises(LexError):
        tokenize(texto)


def test_parse_value_literales_y_estructuras() -> None:
    tokens = tokenize("({ type: 'varchar', length: 12, nullable: true, n: -3, e: Especie.Canino }, ['a', 'b'])")
    posicionales, nombrados, fin = parse_call_args(tokens, 0)
    assert nombrados == {}
    assert fin == len(tokens)
    opciones, lista = posicionales
    assert isinstance(opciones, dict)
    assert opciones["type"] == "varchar"
    assert opciones["length"] == 12
    assert opciones["nullable"] is True
    assert opciones["n"] == -3
    assert isinstance(opciones["e"], Opaque)
    assert opciones["e"].text == "Especie.Canino"
    assert lista == ["a", "b"]


def test_argumentos_nombrados_estilo_prisma() -> None:
    tokens = tokenize("(fields: [tenantId], references: [id], onDelete: Cascade)")
    posicionales, nombrados, _ = parse_call_args(tokens, 0)
    assert posicionales == []
    assert names(nombrados["fields"]) == ["tenantId"]
    assert names(nombrados["onDelete"]) == ["Cascade"]


def test_arreglo_php_asociativo_y_opaco() -> None:
    valor, _ = parse_value(tokenize("['a' => 1, 'b' => now()]", php_variables=True), 0)
    assert isinstance(valor, dict)
    assert valor["a"] == 1
    assert isinstance(valor["b"], Opaque)
    assert valor["b"].text == "now()"


def test_skip_balanced() -> None:
    tokens = tokenize("{ a: [1, (2)], b: {} } x")
    assert tokens[skip_balanced(tokens, 0)].text == "x"
    with pytest.raises(LexError):
        skip_balanced(tokenize("( [ )"), 0)
```

`data-py/tests/importer/test_importer_prisma.py`:

```python
import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.importer.parsers.base import ParseFailure
from hefesto_data.importer.parsers.prisma import PRISMA
from hefesto_data.importer.scanner import scan

RAIZ_REPO = Path(__file__).resolve().parents[3]
PRISMA_E2E = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import" / "nodejs-prisma"


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


def test_fixture_prisma_e2e(comparar_con_esperado: Any) -> None:
    resumen = scan(PRISMA_E2E)
    assert resumen["source_stack"] == "nodejs-prisma"
    assert resumen["files_scanned"] == 1
    assert resumen["warnings"] == [
        "se ignoraron 1 archivos .sql porque el origen declara su esquema en nodejs-prisma"
    ]
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["Atencion", "tenants", "vecinos"]
    assert tablas["tenants"]["source"] == {"file": "prisma/schema.prisma", "line": 18}
    assert tablas["vecinos"]["source"]["line"] == 26
    assert tablas["Atencion"]["source"]["line"] == 41

    vecinos = tablas["vecinos"]
    assert [c["name"] for c in vecinos["columns"]] == [
        "id", "tenantId", "rut", "nombre", "telefono", "email", "creado_en",
    ]
    cols = _columnas(vecinos)
    assert (cols["id"]["raw_type"], cols["id"]["primary"], cols["id"]["default"]) == (
        "uuid", True, "uuid()",
    )
    assert (cols["rut"]["raw_type"], cols["rut"]["length"], cols["rut"]["unique"]) == (
        "varchar", 12, True,
    )
    assert (cols["telefono"]["raw_type"], cols["telefono"]["nullable"]) == ("varchar", True)
    assert (cols["email"]["raw_type"], cols["email"]["nullable"], cols["email"]["unique"]) == (
        "string", True, True,
    )
    assert cols["tenantId"]["raw_type"] == "uuid"
    assert (cols["creado_en"]["raw_type"], cols["creado_en"]["default"]) == ("datetime", "now()")
    assert vecinos["foreign_keys"] == [
        {"columns": ["tenantId"], "ref_table": "tenants", "ref_columns": ["id"], "on_delete": "cascade"}
    ]
    assert vecinos["indexes"] == [{"columns": ["tenantId"], "unique": False}]

    atencion = tablas["Atencion"]
    cols = _columnas(atencion)
    assert (cols["id"]["raw_type"], cols["id"]["default"]) == ("int", "autoincrement()")
    assert cols["estado"]["raw_type"] == "enum"
    assert cols["estado"]["enum_values"] == ["PENDIENTE", "ATENDIDA", "cerrada_final"]
    assert cols["estado"]["default"] == "PENDIENTE"
    assert (cols["monto"]["raw_type"], cols["monto"]["precision"], cols["monto"]["scale"]) == (
        "decimal", 10, 2,
    )
    assert (cols["detalle"]["raw_type"], cols["detalle"]["nullable"]) == ("string", True)
    assert "vecino" not in cols
    assert atencion["foreign_keys"] == [
        {"columns": ["vecinoId"], "ref_table": "vecinos", "ref_columns": ["id"], "on_delete": "restrict"}
    ]
    assert atencion["indexes"] == [{"columns": ["vecinoId", "estado"], "unique": True}]
    assert resumen["enums"] == {"EstadoAtencion": ["PENDIENTE", "ATENDIDA", "cerrada_final"]}
    assert "DATABASE_URL" not in json.dumps(resumen)
    comparar_con_esperado("nodejs-prisma", resumen)


def test_map_en_referencias_y_id_compuesto() -> None:
    texto = (
        "model A {\n"
        "  codigo String @map(\"cod\")\n"
        "  anio   Int\n"
        "  bs     B[]\n"
        "  @@id([codigo, anio])\n"
        "  @@map(\"tabla_a\")\n"
        "}\n"
        "model B {\n"
        "  id      Int    @id\n"
        "  aCodigo String @map(\"a_cod\")\n"
        "  a       A      @relation(fields: [aCodigo], references: [codigo], onDelete: SetNull)\n"
        "}\n"
    )
    resultado = PRISMA.parse(PurePosixPath("s.prisma"), texto)
    tablas = {t["name"]: t for t in resultado.tables}
    assert [c["primary"] for c in tablas["tabla_a"]["columns"]] == [True, True]
    assert tablas["B"]["foreign_keys"] == [
        {"columns": ["a_cod"], "ref_table": "tabla_a", "ref_columns": ["cod"], "on_delete": "set_null"}
    ]


def test_bloque_sin_cerrar_es_parse_failure() -> None:
    with pytest.raises(ParseFailure) as fallo:
        PRISMA.parse(PurePosixPath("s.prisma"), "model A {\n  id Int @id\n\nmodel B {\n  id Int @id\n")
    assert fallo.value.line in (1, 4)


def test_view_avisa() -> None:
    resultado = PRISMA.parse(PurePosixPath("s.prisma"), "view Resumen {\n  id Int @unique\n}\n")
    assert resultado.tables == []
    assert resultado.warnings == ["s.prisma:1: bloque view Resumen no se interpreta"]
```

Verificación:
1. `cd data-py && HEFESTO_ACTUALIZAR_ESPERADOS=1 uv run --extra importer pytest tests/importer/test_importer_prisma.py -q`
   (generar y revisar el dorado).
2. `cd data-py && uv run --extra importer pytest -q` → verde.
3. `cd data-py && uv run --extra importer ruff check . && uv run --extra importer ruff format --check . && uv run --extra importer mypy && uv run --extra importer bandit -q -r src`.

## Tarea 4: parsers Python (Django y SQLAlchemy 2, con `ast`); fixtures `python-django` y SQLAlchemy

Archivos:
- `data-py/src/hefesto_data/importer/parsers/python_orm.py` — objetos `DJANGO` (`stack = "python-django"`) y
  `SQLALCHEMY` (`stack = "python-sqlalchemy"`), ambos `extensions = frozenset({".py"})`. Solo leen con
  `ast.parse(text)`; `SyntaxError` → `ParseFailure(e.lineno or 1, "Python con error de sintaxis")`. **Nunca**
  `import`, `exec`, `eval`, `compile` del origen.
  - `claims` común: el archivo se llama `models.py` o está dentro de una carpeta `models/`. `DJANGO.claims`:
    además el texto contiene `django.db`. `SQLALCHEMY.claims`: además contiene `__tablename__` y
    (`DeclarativeBase` o `declarative_base` o `mapped_column` o `Column(`) y no contiene `django.db`.
  - Utilidades: `_default(nodo)`: `ast.Constant` → su valor (`str/int/float/bool/None`), `-Constant` numérico →
    negativo, otro → `ast.unparse(nodo)`. `_nombre_punteado(nodo)` → `"models.CharField"`, `"uuid.UUID"`.
  - Enums del archivo: clases que heredan de `enum.Enum|Enum|StrEnum|IntEnum|models.TextChoices|
    models.IntegerChoices|TextChoices|IntegerChoices` → `enums[Clase] =` valor de cada asignación del cuerpo
    (`A = "a"` → `"a"`; `A = "a", "Etiqueta"` → `"a"`; no string → nombre del miembro).
  - **Django**: clases con base `models.Model` o `Model`. `app_label` = nombre de la carpeta que contiene a
    `models.py` (o a la carpeta `models/`). Tabla = `Meta.db_table` (string) o `f"{app_label}_{Clase.lower()}"`.
    Campos = asignaciones del cuerpo `nombre = <models.>XxxField(...)|ForeignKey(...)|OneToOneField(...)`:
    `raw_type` = nombre de la clase de campo en minúscula; `max_length`→`length`, `max_digits`→`precision`,
    `decimal_places`→`scale` (solo si el argumento es una constante entera; si no, `None`), `null=True`→nullable, `unique=True`, `primary_key=True`, `default`→`_default`.
    `choices=`: lista/tupla literal de pares, o un `Name` asignado a esa lista a nivel módulo, o `X.choices` con
    `X` enum del archivo → `enum_values` (primer elemento de cada par como `str`; `raw_type` se conserva).
    `ForeignKey/OneToOneField(Destino, on_delete=models.X, db_column=…)` → columna `db_column` o
    `f"{campo}_id"`, `raw_type` `foreignkey`/`onetoonefield` (OneToOne además `unique=True`); destino `Name`,
    string `"Modelo"`, `"app.Modelo"` o `"self"`; `ref_table` = tabla del modelo si está en el archivo, si no
    `f"{app}_{modelo.lower()}"` (app = la del string o `app_label`); `ref_columns` = `[pk del destino]` o `["id"]`;
    `on_delete`: `CASCADE`→cascade, `PROTECT|RESTRICT|DO_NOTHING`→restrict, `SET_NULL`→set_null, otro→`None`.
    `ManyToManyField` → aviso `f"{rel}:{linea}: ManyToManyField {campo} no genera columna; la tabla intermedia no
    se infiere"`. Si ningún campo es `primary_key` → se antepone `column("id", "bigautofield", primary=True)`.
    Clase que hereda de otro modelo del archivo → aviso `f"{rel}:{linea}: herencia de {Base} no se resuelve"` y se
    trata con sus propios campos.
  - **SQLAlchemy 2**: clases con `__tablename__ = "<str>"` en el cuerpo. Atributos `nombre: Mapped[T] =
    mapped_column(...)` o `nombre = Column(...)`; `relationship(...)` se salta. Nombre de columna = primer
    argumento posicional `str`, si no el atributo. Tipo: primer posicional que sea `Call`/`Name`/`Attribute` y no
    `ForeignKey(...)` → `raw_type` = su nombre final en minúscula (`String(12)`→`string` + `length`,
    `Numeric(6, 2)`→`numeric` + `precision/scale`, `Enum(Clase)`→`enum` + valores de la clase del archivo,
    `Enum("a", "b")`→`enum` + esos valores); sin tipo explícito → nombre final de `T` en minúscula (`int`, `str`,
    `uuid`, `decimal`, `datetime`). `nullable`: `Optional[T]` o `T | None` en `Mapped`, o `nullable=` explícito
    (manda); `primary_key=True` → primary; `unique=True`; `default=` → `_default`.
    `ForeignKey("tabla.col", ondelete="X")` posicional → FK `[columna] → tabla [col]`, `ondelete`:
    `CASCADE`→cascade, `RESTRICT|NO ACTION`→restrict, `SET NULL`→set_null, otro/ausente→`None`.
  - `source.line` = `lineno` de la clase.
- `parsers/__init__.py`: `DEFAULT_PARSERS = (SQL_DDL, PRISMA, DJANGO, SQLALCHEMY)`.
- Fixture e2e `tests/Generador/fixtures/import/python-django/app/models.py`:

```python
"""Modelos sintéticos para pruebas de scaffold import. Datos 100 % ficticios."""

from django.db import models

ESTADOS_SOLICITUD = [
    ("pendiente", "Pendiente"),
    ("aprobada", "Aprobada"),
    ("rechazada", "Rechazada"),
]


class Prioridad(models.TextChoices):
    BAJA = "baja", "Baja"
    ALTA = "alta", "Alta"


class Departamento(models.Model):
    nombre = models.CharField(max_length=80, unique=True)

    class Meta:
        db_table = "departamentos"


class Funcionario(models.Model):
    rut = models.CharField(max_length=12, unique=True)
    nombre = models.CharField(max_length=120)
    direccion = models.CharField(max_length=200, null=True, blank=True)
    sueldo = models.DecimalField(max_digits=12, decimal_places=2)
    departamento = models.ForeignKey(
        Departamento, on_delete=models.PROTECT, related_name="funcionarios"
    )
    activo = models.BooleanField(default=True)


class Solicitud(models.Model):
    id = models.UUIDField(primary_key=True)
    funcionario = models.ForeignKey("Funcionario", on_delete=models.CASCADE)
    estado = models.CharField(max_length=20, choices=ESTADOS_SOLICITUD, default="pendiente")
    prioridad = models.CharField(max_length=10, choices=Prioridad.choices, default=Prioridad.BAJA)
    monto = models.DecimalField(max_digits=10, decimal_places=2, null=True)
    creada_en = models.DateTimeField(auto_now_add=True)
```

- Fixture extra `data-py/tests/fixtures/importer/sqlalchemy/app/models.py`:

```python
"""Modelos SQLAlchemy 2 sintéticos para pruebas de scaffold import."""

import enum
import uuid
from datetime import datetime
from decimal import Decimal
from typing import Optional

from sqlalchemy import Enum, ForeignKey, Numeric, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class Especie(enum.Enum):
    CANINO = "canino"
    FELINO = "felino"


class Tutor(Base):
    __tablename__ = "tutores"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True)
    rut: Mapped[str] = mapped_column(String(12), unique=True)
    telefono: Mapped[Optional[str]] = mapped_column(String(20))
    mascotas: Mapped[list["Mascota"]] = relationship(back_populates="tutor")


class Mascota(Base):
    __tablename__ = "mascotas"

    id: Mapped[int] = mapped_column(primary_key=True)
    nombre: Mapped[str] = mapped_column(String(80))
    especie: Mapped[Especie] = mapped_column(Enum(Especie))
    peso_kg: Mapped[Decimal | None] = mapped_column(Numeric(6, 2))
    tutor_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("tutores.id", ondelete="CASCADE"))
    creado_en: Mapped[datetime] = mapped_column("creado", default=None)
```

- `data-py/tests/importer/esperados/python-django.json` (generado y revisado).

Test primero — `data-py/tests/importer/test_importer_python_orm.py`:

```python
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.importer.parsers.base import ParseFailure
from hefesto_data.importer.parsers.python_orm import DJANGO, SQLALCHEMY
from hefesto_data.importer.scanner import scan

RAIZ_REPO = Path(__file__).resolve().parents[3]
DJANGO_E2E = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import" / "python-django"
SQLA = Path(__file__).resolve().parents[1] / "fixtures" / "importer" / "sqlalchemy"


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


def test_fixture_django_e2e(comparar_con_esperado: Any) -> None:
    resumen = scan(DJANGO_E2E)
    assert resumen["source_stack"] == "python-django"
    assert resumen["files_scanned"] == 1
    assert resumen["warnings"] == []
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["app_funcionario", "app_solicitud", "departamentos"]
    assert tablas["app_funcionario"]["source"] == {"file": "app/models.py", "line": 24}

    funcionario = tablas["app_funcionario"]
    assert [c["name"] for c in funcionario["columns"]] == [
        "id", "rut", "nombre", "direccion", "sueldo", "departamento_id", "activo",
    ]
    cols = _columnas(funcionario)
    assert (cols["id"]["raw_type"], cols["id"]["primary"]) == ("bigautofield", True)
    assert (cols["rut"]["raw_type"], cols["rut"]["length"], cols["rut"]["unique"]) == (
        "charfield", 12, True,
    )
    assert (cols["direccion"]["length"], cols["direccion"]["nullable"]) == (200, True)
    assert (cols["sueldo"]["raw_type"], cols["sueldo"]["precision"], cols["sueldo"]["scale"]) == (
        "decimalfield", 12, 2,
    )
    assert cols["departamento_id"]["raw_type"] == "foreignkey"
    assert cols["activo"]["default"] is True
    assert funcionario["foreign_keys"] == [
        {"columns": ["departamento_id"], "ref_table": "departamentos", "ref_columns": ["id"],
         "on_delete": "restrict"}
    ]

    solicitud = tablas["app_solicitud"]
    cols = _columnas(solicitud)
    assert (cols["id"]["raw_type"], cols["id"]["primary"]) == ("uuidfield", True)
    assert "bigautofield" not in [c["raw_type"] for c in solicitud["columns"]]
    assert cols["estado"]["enum_values"] == ["pendiente", "aprobada", "rechazada"]
    assert (cols["estado"]["raw_type"], cols["estado"]["default"]) == ("charfield", "pendiente")
    assert cols["prioridad"]["enum_values"] == ["baja", "alta"]
    assert cols["prioridad"]["default"] == "Prioridad.BAJA"
    assert cols["monto"]["nullable"] is True
    assert solicitud["foreign_keys"] == [
        {"columns": ["funcionario_id"], "ref_table": "app_funcionario", "ref_columns": ["id"],
         "on_delete": "cascade"}
    ]
    assert resumen["enums"] == {"Prioridad": ["baja", "alta"]}
    comparar_con_esperado("python-django", resumen)


def test_fixture_sqlalchemy() -> None:
    resumen = scan(SQLA)
    assert resumen["source_stack"] == "python-sqlalchemy"
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["mascotas", "tutores"]
    tutores = _columnas(tablas["tutores"])
    assert list(tutores) == ["id", "rut", "telefono"]
    assert (tutores["id"]["raw_type"], tutores["id"]["primary"]) == ("uuid", True)
    assert (tutores["rut"]["raw_type"], tutores["rut"]["length"], tutores["rut"]["unique"]) == (
        "string", 12, True,
    )
    assert tutores["telefono"]["nullable"] is True
    assert tutores["rut"]["nullable"] is False
    mascotas = _columnas(tablas["mascotas"])
    assert list(mascotas) == ["id", "nombre", "especie", "peso_kg", "tutor_id", "creado"]
    assert (mascotas["id"]["raw_type"], mascotas["id"]["primary"]) == ("int", True)
    assert (mascotas["especie"]["raw_type"], mascotas["especie"]["enum_values"]) == (
        "enum", ["canino", "felino"],
    )
    assert (mascotas["peso_kg"]["raw_type"], mascotas["peso_kg"]["precision"]) == ("numeric", 6)
    assert mascotas["peso_kg"]["nullable"] is True
    assert mascotas["tutor_id"]["raw_type"] == "uuid"
    assert mascotas["creado"]["raw_type"] == "datetime"
    assert tablas["mascotas"]["foreign_keys"] == [
        {"columns": ["tutor_id"], "ref_table": "tutores", "ref_columns": ["id"], "on_delete": "cascade"}
    ]
    assert resumen["enums"] == {"Especie": ["canino", "felino"]}


def test_claims_por_nombre_y_contenido() -> None:
    django = "from django.db import models\nclass A(models.Model):\n    x = models.IntegerField()\n"
    sqla = "class A(Base):\n    __tablename__ = 'a'\n    id = Column(Integer, primary_key=True)\n"
    assert DJANGO.claims(PurePosixPath("app/models.py"), django)
    assert DJANGO.claims(PurePosixPath("app/models/persona.py"), django)
    assert not DJANGO.claims(PurePosixPath("app/views.py"), django)
    assert not SQLALCHEMY.claims(PurePosixPath("app/models.py"), django)
    assert SQLALCHEMY.claims(PurePosixPath("db/models.py"), sqla)


def test_nunca_ejecuta_el_origen(tmp_path: Path) -> None:
    marca = tmp_path / "ejecutado.txt"
    texto = (
        "from django.db import models\n"
        f"open({str(marca)!r}, 'w').write('x')\n"
        "class A(models.Model):\n"
        f"    x = models.CharField(max_length=len(open({str(marca)!r}, 'w').name))\n"
    )
    resultado = DJANGO.parse(PurePosixPath("app/models.py"), texto)
    assert not marca.exists()
    assert resultado.tables[0]["columns"][1]["length"] is None


def test_sintaxis_rota_y_m2m() -> None:
    with pytest.raises(ParseFailure) as fallo:
        DJANGO.parse(PurePosixPath("app/models.py"), "from django.db import models\nclass A(:\n")
    assert fallo.value.line == 2
    texto = (
        "from django.db import models\n"
        "class Tag(models.Model):\n"
        "    nombre = models.CharField(max_length=20)\n"
        "class Nota(models.Model):\n"
        "    tags = models.ManyToManyField(Tag)\n"
        "    padre = models.OneToOneField('self', on_delete=models.SET_NULL, null=True)\n"
    )
    resultado = DJANGO.parse(PurePosixPath("blog/models.py"), texto)
    nota = {t["name"]: t for t in resultado.tables}["blog_nota"]
    assert [c["name"] for c in nota["columns"]] == ["id", "padre_id"]
    assert nota["columns"][1]["unique"] is True
    assert nota["foreign_keys"][0]["ref_table"] == "blog_nota"
    assert nota["foreign_keys"][0]["on_delete"] == "set_null"
    assert resultado.warnings == [
        "blog/models.py:5: ManyToManyField tags no genera columna; la tabla intermedia no se infiere"
    ]
```

Verificación:
1. `cd data-py && HEFESTO_ACTUALIZAR_ESPERADOS=1 uv run --extra importer pytest tests/importer/test_importer_python_orm.py -q`
   (generar y revisar el dorado).
2. `cd data-py && uv run --extra importer pytest -q` → verde.
3. `cd data-py && uv run --extra importer ruff check . && uv run --extra importer ruff format --check . && uv run --extra importer mypy && uv run --extra importer bandit -q -r src`.

## Tarea 5: parsers TypeScript (TypeORM y Drizzle) con el lexer propio

Archivos:
- `data-py/src/hefesto_data/importer/parsers/ts_orm.py` — objetos `TYPEORM` (`stack = "nodejs-typeorm"`) y
  `DRIZZLE` (`stack = "nodejs-drizzle"`), `extensions = frozenset({".ts"})`. `LexError` →
  `ParseFailure(e.line, "texto sin cerrar")`.
  - `TYPEORM.claims`: el nombre termina en `.entity.ts`. `DRIZZLE.claims`: no termina en `.d.ts` y el texto
    calza `\b(pg|mysql|sqlite)Table\s*\(`.
  - `_snake(nombre)`: `re.sub(r"(?<=[a-z0-9])([A-Z])", r"_\1", nombre).lower()`.
  - Enums TS del archivo: `enum Nombre { A = 'a', B }` → valores string o el nombre del miembro.
  - **TypeORM**: `@Entity(args)` seguido (saltando `export`/`default`) de `class Nombre {`. Tabla = primer
    posicional string, o `name` de un objeto, o `_snake(Nombre)`; `source.line` = línea de `@Entity`. En el cuerpo,
    cada propiedad = decoradores `@X(args)` + `nombre[?|!] : tipo ;`. Reglas:
    - `@PrimaryGeneratedColumn('uuid')` → `raw_type "uuid"`; sin argumento, `'increment'`, `'identity'` o
      `'rowid'` → `"int"`; `primary=True`. `@PrimaryColumn(op)` → `primary=True` + reglas de `@Column`.
    - `@Column('tipo'?, {type, length, nullable, unique, default, precision, scale, enum, name}?)`: `raw_type` =
      string posicional o `type`, si no por el tipo TS (`string`→`string`, `number`→`number`,
      `boolean`→`boolean`, `Date`→`date`, otro → su nombre en minúscula); `length` int (o string numérica);
      `enum` = arreglo literal o identificador de enum del archivo → `raw_type "enum"` + `enum_values`;
      `default` literal o `Opaque.text`; `nullable` por defecto `False`; nombre = `name` o la propiedad.
    - `@CreateDateColumn/@UpdateDateColumn(op)` → `raw_type "timestamp"`; `@DeleteDateColumn` → igual con
      `nullable=True`.
    - `@ManyToOne(() => Destino, …, {onDelete, nullable}?)` (+ `@JoinColumn({name})` opcional) → columna
      `name` o `f"{propiedad}Id"`, `raw_type "manytoone"`, `nullable` = `nullable` de las opciones o `True`;
      FK a `ref_table` = tabla de `Destino` si está en el archivo, si no `_snake(Destino)`; `ref_columns` =
      `[pk del destino]` si está en el archivo, si no `["id"]`; `onDelete` `CASCADE`/`RESTRICT`/`NO ACTION`/
      `SET NULL` (sin distinguir mayúsculas) → cascade/restrict/restrict/set_null, otro → `None`.
      `@OneToOne` + `@JoinColumn` → igual con `raw_type "onetoone"` y `unique=True`. `@OneToMany`,
      `@ManyToMany`, `@OneToOne` sin `@JoinColumn` → sin columna.
  - **Drizzle**: `const X = pgTable|mysqlTable|sqliteTable('tabla', { clave: constructor(...).mod()… }, …)` y
    `const E = pgEnum|mysqlEnum('nombre', ['a', 'b'])` → `enums[nombre]`. Por columna: nombre = primer
    posicional string del constructor o la clave; `raw_type` = constructor en minúscula, salvo que sea una
    constante enum (`raw_type "enum"` + sus valores) u opciones con `enum: [...]` (`enum_values`); opciones
    `length`, `precision`, `scale`. `nullable=True` salvo `.notNull()` o `.primaryKey()`; `.unique()`;
    `.default(v)` → literal u `Opaque.text`; `.defaultRandom()` → `"gen_random_uuid()"`; `.defaultNow()` →
    `"now()"`; `.references(() => t.c, {onDelete})` → FK a la tabla de la constante `t` (si está en el archivo; si
    no, el nombre de la constante) y a la columna de BD de la clave `c` (o `c`); `onDelete` `cascade|restrict|
    no action|set null` → cascade/restrict/restrict/set_null. El tercer argumento (callback de índices) se ignora.
    `source.line` = línea del identificador `pgTable`.
- `parsers/__init__.py`: `DEFAULT_PARSERS = (SQL_DDL, PRISMA, DJANGO, SQLALCHEMY, TYPEORM, DRIZZLE)`.
- Fixture `data-py/tests/fixtures/importer/typeorm/src/paciente.entity.ts`:

```ts
import { Column, CreateDateColumn, Entity, JoinColumn, ManyToOne, OneToMany, PrimaryGeneratedColumn } from 'typeorm';

export enum Especie {
  Canino = 'canino',
  Felino = 'felino',
}

@Entity('tutores')
export class Tutor {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ type: 'varchar', length: 12, unique: true })
  rut: string;

  @Column({ nullable: true })
  email?: string;

  @OneToMany(() => Paciente, (paciente) => paciente.tutor)
  pacientes: Paciente[];
}

@Entity()
export class Paciente {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'enum', enum: Especie, default: Especie.Canino })
  especie: Especie;

  @Column('decimal', { precision: 6, scale: 2, nullable: true })
  pesoKg: number;

  @ManyToOne(() => Tutor, (tutor) => tutor.pacientes, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'tutor_id' })
  tutor: Tutor;

  @CreateDateColumn({ name: 'creado_en' })
  creadoEn: Date;
}
```

- Fixture `data-py/tests/fixtures/importer/drizzle/src/db/schema.ts`:

```ts
import { decimal, pgEnum, pgTable, text, timestamp, uuid, varchar } from 'drizzle-orm/pg-core';

export const estadoEnum = pgEnum('estado_reserva', ['pendiente', 'confirmada']);

export const clientes = pgTable('clientes', {
  id: uuid('id').primaryKey().defaultRandom(),
  rut: varchar('rut', { length: 12 }).notNull().unique(),
  telefono: varchar('telefono', { length: 20 }),
  creadoEn: timestamp('creado_en').notNull().defaultNow(),
});

export const reservas = pgTable('reservas', {
  id: uuid('id').primaryKey().defaultRandom(),
  clienteId: uuid('cliente_id').notNull().references(() => clientes.id, { onDelete: 'cascade' }),
  estado: estadoEnum('estado').notNull().default('pendiente'),
  monto: decimal('monto', { precision: 10, scale: 2 }),
  nota: text('nota'),
});
```

Test primero — `data-py/tests/importer/test_importer_ts_orm.py`:

```python
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.importer.parsers.base import ParseFailure
from hefesto_data.importer.parsers.ts_orm import DRIZZLE, TYPEORM
from hefesto_data.importer.scanner import scan

FIXTURES_PY = Path(__file__).resolve().parents[1] / "fixtures" / "importer"


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


def test_fixture_typeorm() -> None:
    resumen = scan(FIXTURES_PY / "typeorm")
    assert resumen["source_stack"] == "nodejs-typeorm"
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["paciente", "tutores"]
    assert tablas["tutores"]["source"] == {"file": "src/paciente.entity.ts", "line": 8}
    tutores = _columnas(tablas["tutores"])
    assert list(tutores) == ["id", "rut", "email"]
    assert (tutores["id"]["raw_type"], tutores["id"]["primary"]) == ("uuid", True)
    assert (tutores["rut"]["raw_type"], tutores["rut"]["length"], tutores["rut"]["unique"]) == (
        "varchar", 12, True,
    )
    assert (tutores["email"]["raw_type"], tutores["email"]["nullable"]) == ("string", True)
    paciente = _columnas(tablas["paciente"])
    assert list(paciente) == ["id", "especie", "pesoKg", "tutor_id", "creado_en"]
    assert paciente["id"]["raw_type"] == "int"
    assert (paciente["especie"]["raw_type"], paciente["especie"]["enum_values"]) == (
        "enum", ["canino", "felino"],
    )
    assert paciente["especie"]["default"] == "Especie.Canino"
    assert (paciente["pesoKg"]["precision"], paciente["pesoKg"]["scale"]) == (6, 2)
    assert (paciente["tutor_id"]["raw_type"], paciente["tutor_id"]["nullable"]) == ("manytoone", True)
    assert paciente["creado_en"]["raw_type"] == "timestamp"
    assert tablas["paciente"]["foreign_keys"] == [
        {"columns": ["tutor_id"], "ref_table": "tutores", "ref_columns": ["id"], "on_delete": "cascade"}
    ]
    assert resumen["enums"] == {"Especie": ["canino", "felino"]}


def test_fixture_drizzle() -> None:
    resumen = scan(FIXTURES_PY / "drizzle")
    assert resumen["source_stack"] == "nodejs-drizzle"
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["clientes", "reservas"]
    assert tablas["clientes"]["source"] == {"file": "src/db/schema.ts", "line": 5}
    clientes = _columnas(tablas["clientes"])
    assert list(clientes) == ["id", "rut", "telefono", "creado_en"]
    assert (clientes["id"]["primary"], clientes["id"]["default"]) == (True, "gen_random_uuid()")
    assert (clientes["rut"]["length"], clientes["rut"]["unique"], clientes["rut"]["nullable"]) == (
        12, True, False,
    )
    assert clientes["telefono"]["nullable"] is True
    assert (clientes["creado_en"]["raw_type"], clientes["creado_en"]["default"]) == ("timestamp", "now()")
    reservas = _columnas(tablas["reservas"])
    assert (reservas["estado"]["raw_type"], reservas["estado"]["enum_values"]) == (
        "enum", ["pendiente", "confirmada"],
    )
    assert reservas["estado"]["default"] == "pendiente"
    assert (reservas["monto"]["raw_type"], reservas["monto"]["precision"]) == ("decimal", 10)
    assert reservas["nota"]["nullable"] is True
    assert tablas["reservas"]["foreign_keys"] == [
        {"columns": ["cliente_id"], "ref_table": "clientes", "ref_columns": ["id"], "on_delete": "cascade"}
    ]
    assert resumen["enums"] == {"estado_reserva": ["pendiente", "confirmada"]}


def test_claims() -> None:
    assert TYPEORM.claims(PurePosixPath("src/a.entity.ts"), "")
    assert not TYPEORM.claims(PurePosixPath("src/a.ts"), "@Entity()")
    assert DRIZZLE.claims(PurePosixPath("db/schema.ts"), "export const t = pgTable('t', {})")
    assert not DRIZZLE.claims(PurePosixPath("db/tipos.d.ts"), "pgTable(")
    assert not DRIZZLE.claims(PurePosixPath("db/util.ts"), "export const x = 1")


def test_drizzle_sin_nombre_explicito_y_mysql() -> None:
    texto = (
        "export const notas = mysqlTable('notas', {\n"
        "  id: serial().primaryKey(),\n"
        "  titulo: varchar({ length: 80 }).notNull(),\n"
        "  estado: text('estado', { enum: ['borrador', 'publicada'] }),\n"
        "});\n"
    )
    resultado = DRIZZLE.parse(PurePosixPath("schema.ts"), texto)
    cols = _columnas(resultado.tables[0])
    assert list(cols) == ["id", "titulo", "estado"]
    assert cols["titulo"]["length"] == 80
    assert cols["estado"]["enum_values"] == ["borrador", "publicada"]


def test_texto_sin_cerrar() -> None:
    with pytest.raises(ParseFailure) as fallo:
        TYPEORM.parse(PurePosixPath("a.entity.ts"), "@Entity()\nexport class A {\n  @Column('x\n")
    assert fallo.value.line == 3
```

Verificación:
1. `cd data-py && uv run --extra importer pytest -q` → verde.
2. `cd data-py && uv run --extra importer ruff check . && uv run --extra importer ruff format --check . && uv run --extra importer mypy && uv run --extra importer bandit -q -r src`.

## Tarea 6: parser Laravel, fixture `laravel-legacy`, cierre y escáneres

Archivos:
- `data-py/src/hefesto_data/importer/parsers/php_laravel.py` — objeto `LARAVEL` (`stack = "php-laravel"`,
  `extensions = frozenset({".php"})`). `claims`: `rel.parent.parts[-2:] == ("database", "migrations")` y el texto
  contiene `Schema::`. `parse`: `tokenize(text, hash_comments=True, php_variables=True)` (`LexError` →
  `ParseFailure(e.line, "texto sin cerrar")`).
  - Busca `Schema :: create (` y `Schema :: connection ( … ) -> create (`: primer argumento string = tabla (si no
    es string → aviso `f"{rel}:{linea}: Schema::create con nombre dinámico, se ignoró"`), luego
    `function ( … $param ) … {`; el cuerpo hasta su `}`. `source.line` = línea de `Schema`. `Schema::table` →
    aviso `f"{rel}:{linea}: Schema::table no se interpreta; revisar a mano"` (uno por aparición).
    `Schema::drop/dropIfExists/rename` se ignoran sin aviso.
  - Cuerpo: sentencias separadas por `;` de nivel 0; las que empiezan con `$param ->` son cadenas
    `-> metodo ( args )` (`parse_call_args`); asignaciones (`$table->engine = '…'`) se ignoran.
  - Métodos que crean columnas (`raw_type` = método en minúscula; nombre = primer argumento string):
    `increments, bigIncrements, mediumIncrements, smallIncrements, tinyIncrements` y `id` (nombre por defecto `id`)
    → `primary=True`; `string, char` → `length` = 2.º arg int o **255** (default documentado de Laravel);
    `decimal, unsignedDecimal` → `precision` = 2.º arg o **8**, `scale` = 3.º arg o **2**; `float, double` →
    precision/scale solo si vienen; `enum(nombre, [valores])` → `raw_type "enum"` + `enum_values`;
    `uuid, ulid, text, tinyText, mediumText, longText, integer, tinyInteger, smallInteger, mediumInteger,
    bigInteger, unsignedInteger, unsignedTinyInteger, unsignedSmallInteger, unsignedMediumInteger,
    unsignedBigInteger, boolean, date, dateTime, dateTimeTz, time, timeTz, timestamp, timestampTz, year, json,
    jsonb, binary, ipAddress, macAddress, foreignId, foreignUuid` → sin parámetros. Por defecto
    `nullable=False`.
  - Atajos: `timestamps()`/`nullableTimestamps()` → `created_at`, `updated_at` (`timestamp`, nullable);
    `timestampsTz()` → igual con `timestamptz`; `softDeletes(nombre='deleted_at')` → `timestamp` nullable,
    `softDeletesTz` → `timestamptz`; `rememberToken()` → `remember_token` `string` 100 nullable;
    `morphs(n)`/`nullableMorphs(n)` → `{n}_type` (`string`, 255) y `{n}_id` (`unsignedbiginteger`) + índice
    `[{n}_type, {n}_id]` (nullable en la variante `nullable`).
  - Modificadores: `nullable(v=true)`, `unique()`, `primary()`, `index()` (índice de esa columna),
    `default(v)` (literal u `Opaque.text`), `useCurrent()` → `default "current_timestamp"`; `unsigned, comment,
    after, first, charset, collation, autoIncrement, useCurrentOnUpdate, change, storedAs, virtualAs` se ignoran.
    En `foreignId(...)`: `constrained(tabla?, columna='id')` → FK; sin tabla → `ref_table` =
    nombre sin `_id` + `"s"` y aviso `f"{rel}:{linea}: constrained() sin tabla en {col}; se supuso {tabla}"`;
    `references(c)->on(t)` también sirve. `onDelete('cascade'|'restrict'|'no action'|'set null')`,
    `cascadeOnDelete()`, `restrictOnDelete()`, `noActionOnDelete()`, `nullOnDelete()` →
    cascade/restrict/restrict/set_null; otro → `None`.
  - Métodos de tabla: `primary(col|[cols])` → `primary=True`; `unique(col|[cols])` → índice único;
    `index(col|[cols])` → índice; `foreign(col|[cols])->references(c|[cs])->on(t)->onDelete(x)` (o los atajos)
    → FK sin columna nueva; `dropColumn, dropForeign, renameColumn, engine, charset, collation, temporary` →
    se ignoran. Otro método con primer argumento string → columna con `raw_type` = método en minúscula y aviso
    `f"{rel}:{linea}: método {metodo} desconocido; se registró como tipo crudo"`; sin string → aviso
    `f"{rel}:{linea}: método {metodo} desconocido, se ignoró"`.
- `parsers/__init__.py`: `DEFAULT_PARSERS = (SQL_DDL, PRISMA, DJANGO, SQLALCHEMY, TYPEORM, DRIZZLE, LARAVEL)`.
- Fixture e2e `tests/Generador/fixtures/import/laravel-legacy/` con estos cinco archivos **exactos** (pasan
  `php -l` y `pint --test`):

`database/migrations/2015_03_10_000000_create_contribuyentes_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Fixture sintética de scaffold import (estilo Laravel 5.0). Sin datos reales.
 */
class CreateContribuyentesTable extends Migration
{
    public function up()
    {
        Schema::create('contribuyentes', function (Blueprint $table) {
            $table->increments('id');
            $table->string('rut', 12)->unique();
            $table->string('nombre');
            $table->string('telefono', 20)->nullable();
            $table->string('email')->nullable();
            $table->enum('tipo', ['natural', 'juridica'])->default('natural');
            $table->boolean('activo')->default(true);
            $table->timestamps();
            $table->softDeletes();
        });
    }

    public function down()
    {
        Schema::drop('contribuyentes');
    }
}
```

`database/migrations/2015_03_11_000000_create_patentes_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreatePatentesTable extends Migration
{
    public function up()
    {
        Schema::create('patentes', function (Blueprint $table) {
            $table->increments('id');
            $table->integer('contribuyente_id')->unsigned();
            $table->string('rol', 30)->unique();
            $table->decimal('monto_anual', 12, 2)->default(0);
            $table->date('vigente_desde');
            $table->text('observaciones')->nullable();
            $table->timestamps();

            $table->foreign('contribuyente_id')->references('id')->on('contribuyentes')->onDelete('cascade');
            $table->index(['contribuyente_id', 'vigente_desde']);
        });
    }

    public function down()
    {
        Schema::drop('patentes');
    }
}
```

`database/migrations/2015_06_01_000000_add_direccion_to_contribuyentes_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class AddDireccionToContribuyentesTable extends Migration
{
    public function up()
    {
        Schema::table('contribuyentes', function (Blueprint $table) {
            $table->string('direccion', 200)->nullable();
        });
    }

    public function down()
    {
        Schema::table('contribuyentes', function (Blueprint $table) {
            $table->dropColumn('direccion');
        });
    }
}
```

`app/Models/Contribuyente.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

/**
 * Modelo legacy sintético: rut y teléfono en texto plano, sin casts.
 */
class Contribuyente extends Model
{
    use SoftDeletes;

    protected $table = 'contribuyentes';

    protected $fillable = ['rut', 'nombre', 'telefono', 'email', 'tipo', 'activo'];

    public function patentes()
    {
        return $this->hasMany('App\Models\Patente');
    }
}
```

`app/Models/Patente.php`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Patente extends Model
{
    protected $table = 'patentes';

    protected $fillable = ['contribuyente_id', 'rol', 'monto_anual', 'vigente_desde', 'observaciones'];

    public function contribuyente()
    {
        return $this->belongsTo('App\Models\Contribuyente');
    }
}
```

- `data-py/tests/importer/esperados/laravel-legacy.json` (generado y revisado).

Test primero — `data-py/tests/importer/test_importer_php_laravel.py`:

```python
from pathlib import Path, PurePosixPath
from typing import Any

from hefesto_data.importer.parsers.php_laravel import LARAVEL
from hefesto_data.importer.scanner import scan

RAIZ_REPO = Path(__file__).resolve().parents[3]
LARAVEL_E2E = RAIZ_REPO / "tests" / "Generador" / "fixtures" / "import" / "laravel-legacy"
MIGRACION = PurePosixPath("database/migrations/2020_01_01_000000_x.php")


def _columnas(tabla: Any) -> dict[str, Any]:
    return {c["name"]: c for c in tabla["columns"]}


def _crear(cuerpo: str, tabla: str = "t") -> str:
    return (
        "<?php\n"
        f"Schema::create('{tabla}', function (Blueprint $table) {{\n"
        f"{cuerpo}\n"
        "});\n"
    )


def test_fixture_laravel_e2e(comparar_con_esperado: Any) -> None:
    resumen = scan(LARAVEL_E2E)
    assert resumen["source_stack"] == "php-laravel"
    assert resumen["files_scanned"] == 3
    tablas = {t["name"]: t for t in resumen["tables"]}
    assert list(tablas) == ["contribuyentes", "patentes"]
    assert tablas["contribuyentes"]["source"] == {
        "file": "database/migrations/2015_03_10_000000_create_contribuyentes_table.php",
        "line": 14,
    }
    contribuyentes = tablas["contribuyentes"]
    assert [c["name"] for c in contribuyentes["columns"]] == [
        "id", "rut", "nombre", "telefono", "email", "tipo", "activo",
        "created_at", "updated_at", "deleted_at",
    ]
    cols = _columnas(contribuyentes)
    assert (cols["id"]["raw_type"], cols["id"]["primary"]) == ("increments", True)
    assert cols["rut"] == {
        "name": "rut", "raw_type": "string", "nullable": False, "primary": False,
        "unique": True, "default": None, "enum_values": None, "length": 12,
        "precision": None, "scale": None,
    }
    assert (cols["telefono"]["length"], cols["telefono"]["nullable"]) == (20, True)
    assert (cols["nombre"]["length"], cols["email"]["length"]) == (255, 255)
    assert (cols["tipo"]["raw_type"], cols["tipo"]["enum_values"], cols["tipo"]["default"]) == (
        "enum", ["natural", "juridica"], "natural",
    )
    assert cols["activo"]["default"] is True
    assert all(cols[c]["nullable"] for c in ("created_at", "updated_at", "deleted_at"))
    assert cols["deleted_at"]["raw_type"] == "timestamp"
    assert contribuyentes["foreign_keys"] == []

    patentes = tablas["patentes"]
    cols = _columnas(patentes)
    assert cols["contribuyente_id"]["raw_type"] == "integer"
    assert (cols["monto_anual"]["precision"], cols["monto_anual"]["scale"]) == (12, 2)
    assert cols["monto_anual"]["default"] == 0
    assert patentes["foreign_keys"] == [
        {"columns": ["contribuyente_id"], "ref_table": "contribuyentes", "ref_columns": ["id"],
         "on_delete": "cascade"}
    ]
    assert patentes["indexes"] == [{"columns": ["contribuyente_id", "vigente_desde"], "unique": False}]
    assert resumen["enums"] == {}
    agregado = "database/migrations/2015_06_01_000000_add_direccion_to_contribuyentes_table.php"
    assert resumen["warnings"] == [
        f"{agregado}:11: Schema::table no se interpreta; revisar a mano",
        f"{agregado}:18: Schema::table no se interpreta; revisar a mano",
    ]
    comparar_con_esperado("laravel-legacy", resumen)


def test_foreign_id_constrained_y_atajos() -> None:
    texto = _crear(
        "    $table->id();\n"
        "    $table->foreignId('vecino_id')->constrained()->cascadeOnDelete();\n"
        "    $table->foreignId('area_id')->nullable()->constrained('areas')->nullOnDelete();\n"
        "    $table->decimal('monto');\n"
        "    $table->uuid('codigo')->unique();\n"
        "    $table->timestamp('visto_en')->useCurrent();\n"
        "    $table->morphs('etiquetable');\n"
        "    $table->rememberToken();\n"
        "    $table->unique(['area_id', 'codigo']);"
    )
    resultado = LARAVEL.parse(MIGRACION, texto)
    tabla = resultado.tables[0]
    cols = _columnas(tabla)
    assert (cols["id"]["raw_type"], cols["id"]["primary"]) == ("id", True)
    assert cols["area_id"]["nullable"] is True
    assert (cols["monto"]["precision"], cols["monto"]["scale"]) == (8, 2)
    assert cols["visto_en"]["default"] == "current_timestamp"
    assert cols["etiquetable_type"]["length"] == 255
    assert cols["etiquetable_id"]["raw_type"] == "unsignedbiginteger"
    assert (cols["remember_token"]["length"], cols["remember_token"]["nullable"]) == (100, True)
    assert tabla["foreign_keys"] == [
        {"columns": ["vecino_id"], "ref_table": "vecinos", "ref_columns": ["id"], "on_delete": "cascade"},
        {"columns": ["area_id"], "ref_table": "areas", "ref_columns": ["id"], "on_delete": "set_null"},
    ]
    assert {"columns": ["area_id", "codigo"], "unique": True} in tabla["indexes"]
    assert {"columns": ["etiquetable_type", "etiquetable_id"], "unique": False} in tabla["indexes"]
    assert resultado.warnings == [
        f"{MIGRACION}:4: constrained() sin tabla en vecino_id; se supuso vecinos"
    ]


def test_metodo_desconocido_y_nombre_dinamico() -> None:
    texto = (
        "<?php\n"
        "Schema::create($nombre, function (Blueprint $table) {\n"
        "    $table->increments('id');\n"
        "});\n"
        + _crear("    $table->increments('id');\n    $table->geometry('zona');\n    $table->foo();", "u")
    )
    resultado = LARAVEL.parse(MIGRACION, texto)
    assert [t["name"] for t in resultado.tables] == ["u"]
    assert _columnas(resultado.tables[0])["zona"]["raw_type"] == "geometry"
    assert resultado.warnings == [
        f"{MIGRACION}:2: Schema::create con nombre dinámico, se ignoró",
        f"{MIGRACION}:8: método geometry desconocido; se registró como tipo crudo",
        f"{MIGRACION}:9: método foo desconocido, se ignoró",
    ]


def test_claims_solo_migraciones() -> None:
    assert LARAVEL.claims(MIGRACION, "Schema::create('t', function ($t) {});")
    assert not LARAVEL.claims(PurePosixPath("app/Models/Contribuyente.php"), "Schema::")
    assert not LARAVEL.claims(MIGRACION, "<?php echo 1;")
```

Verificación:
1. `cd data-py && HEFESTO_ACTUALIZAR_ESPERADOS=1 uv run --extra importer pytest tests/importer/test_importer_php_laravel.py -q`
   (generar y revisar el dorado).
2. `cd data-py && uv sync --locked --extra importer && uv run --extra importer pytest -q` → verde, y los cuatro dorados
   (`supabase-sql`, `nodejs-prisma`, `python-django`, `laravel-legacy`) existen en `data-py/tests/importer/esperados/`.
3. `cd data-py && uv run --extra importer ruff check . && uv run --extra importer ruff format --check . && uv run --extra importer mypy && uv run --extra importer bandit -q -r src && uv run --extra importer pip-audit`.
4. `./vendor/bin/pint --test tests/Generador/fixtures/import` → `{"tool":"pint","result":"passed"}` (o «PASS»).
5. `php -d memory_limit=1G vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php` → verde.
6. `cd data-py && uv run --extra importer hefesto-data --json import-scan ../tests/Generador/fixtures/import/laravel-legacy`
   → una línea con `"ok":true` y `"source_stack":"php-laravel"`.
7. Escáneres (desde la raíz del worktree):
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-parsers-py final 'red-team-fuzzer .'`
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-parsers-py final 'universal-pattern-detector --with-semgrep .'`
   - Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril; los de otros carriles se
     anotan en el informe sin tocarlos.

Criterios: 7 parsers en `DEFAULT_PARSERS`; los cuatro dorados con comparación exacta; CI de `data-py` completo en
verde localmente; fixtures PHP limpias para Pint.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-parsers-py <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias fuera de las dos de la Tarea 1 (`sqlglot`, `jsonschema`), y solo en el extra
  `importer`; nada de tree-sitter ni de composer. Todo comando de uv del importador lleva `--extra importer`.
- No tocar `schemas/ir/*`, `generador/`, `presets/` ni nada fuera de los archivos listados (incluye la línea de
  `.github/workflows/data-py.yml` de la Tarea 1 y `data-py/README.md` de la Tarea 2).
- Antes de cada commit: `cd data-py && uv run --extra importer ruff check --fix . && uv run --extra importer ruff format .` (los tests del plan
  pueden traer el orden de imports o el formato distinto de ruff; comprobado que solo quedan I001 autocorregibles).
- Los dorados se generan con `HEFESTO_ACTUALIZAR_ESPERADOS=1` **una vez**, se abren y se contrastan con las
  aserciones de la tarea; nunca se regeneran para hacer pasar un test que falla por otra razón.
- Nunca usar `str(exc)` ni texto del origen en avisos o errores; nunca `import`/`exec`/`eval` de código del origen.
- No crear `.venv` fuera de `data-py/.venv` (ignorado por `data-py/.gitignore:1`).

## Fuera de alcance

- Sintetizador, etiquetador de seguridad, overlay LLM, validador del IR en Python y FastAPI (carril 3); todo PHP
  (`scaffold import`, emisores, `module add`: carriles 4-6).
- `ALTER TABLE … ADD COLUMN/CONSTRAINT` en SQL, `Schema::table` en Laravel (solo se avisan), tablas intermedias
  de `ManyToManyField`/`@ManyToMany`, herencia de modelos Django, `__table_args__` de SQLAlchemy, callback de
  índices de Drizzle, resolución de entidades TypeORM declaradas en otro archivo (se usa la convención
  `snake_case`), parser OpenAPI.
- Mapeo `raw_type → tipo IR` y conversión camelCase → snake_case (sintetizador, carril 3).

PLAN_LISTO
