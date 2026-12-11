# Plan `i141-fix-llm-privacidad-r2`: `scaffold import --llm` envía valores de enum a Anthropic (PR #141, zona sensible)

**r2** reemplaza al plan sellado `i141-fix-llm-privacidad` (no construido: HEAD sigue en 0b4644e4). Cambios: la
allowlist `KNOWN_RAW_TYPES` suma los nueve métodos de columna de Laravel que no están en `TYPE_MAP`, con un test de
normalización que los deriva del propio parser, y la cita de `sql_ddl.py` apunta a la asignación real. Ver
«Copilot-2 sobre la versión sellada» en `## Crítica para sellar`. Misma rama y worktree; slug de verificación
`i141-fix-llm-privacidad-r2`.

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-i141-llm`, rama `fix/i141-llm-privacidad`, nueva desde `origin/develop` 0b4644e4 (#141 ya está en develop; re-anclado por dev-da el 6-dic: los defectos siguen y cada bloque «antes» aparece una sola vez en develop).
Origen: revisión de otra casa, hallazgo F01 de `~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md`
(carril N2). **Zona sensible**: datos personales hacia un servicio externo (Ley 21.719).
Constructor: Sonnet (MiniMax sin saldo y Codex sin cuota el 6-dic; orden de dev-8e). Revisa Copilot cuenta 2 (otra casa). Este plan no se versiona.
**Base**: PR propio contra develop, independiente de los demás fixes de #141 (no toca el fixture veterinaria). Cada bloque «antes» de abajo debe aparecer literal una sola vez;
si no aparece, el constructor escribe `bloqueo.md` con el bloque y PARA. Las comprobaciones de commit son relativas
(`HEAD~k`), no dependen del HEAD inicial.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

Todos los datos de los tests son sintéticos (marcadores `SENTINELA_*` y textos inventados en minúsculas).

## Crítica para sellar

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en `critica-codex.txt`
(veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:

- `raw_type`: se sustituyó el regex (dejaba pasar `secreto_lower` o `juan perez`) por una allowlist semántica de tipos
  conocidos (`KNOWN_RAW_TYPES`), normalizados a minúsculas y sin parámetros; lo demás sale como `unknown`. Los tests
  usan marcadores en minúsculas y un tipo conocido que sí pasa, y otro test comprueba que todo tipo que emiten los
  parsers sobre las fixtures está en la allowlist.
- El verde que buscaba `enum_values` en `overlay.py` chocaba con el docstring: ahora busca las claves entre comillas
  (`"enum_values"`, `"enums"`) y el docstring no las contiene.
- El aviso de `--llm` ahora menciona también `source_stack` (el stack de origen detectado) y que solo salen tipos
  conocidos; el test lo exige.
- El test del prompt también comprueba la ausencia de las frases antiguas.
- Pint: `vendor/bin/pint --dirty --format agent` antes del commit PHP (regla de `AGENTS.md:153`). Para el verde,
  ver la objeción 4 de Opus abajo (`AGENTS.md:154` prohíbe `--test`).

Crítica de Opus (6-dic, `critica-plan.md`, `CRITICA: OBJECIONES`). Las seis se verificaron contra el código y se
incorporaron; ninguna es falso positivo:

1. Código de salida del rojo: pytest sale con 2 (error de recolección), no con 1, y `verificar.sh --rojo` devuelve 0
   cuando el comando falla (`verificar.sh:181-184`). Corregido en el paso 2 de la Tarea 1 y en el rojo de la Tarea 2
   («Pest sale ≠0»).
2. El criterio de `verificacion.txt` pedía `exit=0` también a los rojos: reescrito por bloque (`rojo=1` con `exit≠0`,
   `rojo=0` con `exit=0`).
3. El rojo por `ImportError` no prueba que los tests detecten la fuga: el paso 3 se parte (3a-3b, rojo 1b, 3c-3e) y
   el rojo 1b falla por aserción. Comprobado en una copia aparte de `data-py` sobre develop 0b4644e4: tras 3a-3b, el
   `-k` del rojo 1b selecciona 5 tests y los 5 fallan (`5 failed`, pytest sale 1); tras 3c-3e los 5 pasan, `tests/importer`
   completo sale 0 y `ruff check`/`ruff format --check` quedan limpios.
4. Pint `--test` contradice `AGENTS.md:154`: se quita la cita del paso 4 de la Tarea 2 y el verde pasa a
   `pint --format agent <rutas> && git diff --exit-code -- <rutas>`.
5. `OVERLAY_SCHEMA` (`overlay.py:51-64`) sigue aceptando `state_machines` y `merge_overlay` (`overlay.py:190-208`)
   aplica una máquina si los valores adivinados coinciden con los reales: riesgo de integridad registrado en
   `## Fuera de alcance` (PR aparte).
6. La salvedad de «commits de `.superpowers/`» rompía los chequeos `HEAD~1`/`HEAD~2`: eliminada; son exactamente dos
   commits consecutivos.

Copilot-2 sobre la versión sellada (6-dic, cuenta cbuguenom3lla, `critica-otra-casa.md`, `CRITICA: OBJECIONES`).
Ambas verificadas contra el código de 0b4644e4:

1. «Aserción vacía en `plan.md:182`: `'"enums"' not in vista` sobre un dict siempre es verdadera». **Falso
   positivo en su premisa:** en `test_llm_view_no_lleva_source_warnings_ni_defaults` `vista` es
   `json.dumps(llm_view(veterinaria()))`, una cadena (`test_importer_overlay.py:228`), y `'"enums"'` busca la clave
   serializada, así que no era vacía. Igual se adoptó la forma que pide, `"enums" not in vista`, porque sobre la
   cadena es estrictamente más fuerte (subcadena sin comillas) y pasa con el código nuevo; el paso 1b aclara que ahí
   `vista` es cadena. Además, el test de la vista marcada, donde `vista` sí es un dict, agrega
   `assert "enums" not in vista` y `assert "enum_values" not in vista["tables"][0]["columns"][1]`. Comprobado: el
   rojo 1b sigue en `5 failed` (pytest 1) y el archivo con el código final pasa 32/32.
2. «La allowlist omite tipos de Laravel». **Correcta, e incompleta:** se verificaron `id`, `mediumincrements`,
   `tinyincrements`, `mediuminteger`, `unsignedmediuminteger` y `unsigneddecimal` (`php_laravel.py:38-41`, `:55`,
   `:60`, `:81`, emitidos en `:239`, `:249`, `:267`) y faltaban además `smallincrements` (`:39`), `smallinteger`
   (`:54`) y `tinyinteger` (`:53`). Los nueve entran en `KNOWN_RAW_TYPES` (paso 3b) y el test nuevo
   `test_los_tipos_de_laravel_pasan_normalizados` toma los métodos del propio parser, así que un tipo que se agregue
   a Laravel sin sumarlo a la allowlist lo rompe; la mutación del diagnóstico lo prueba. La cita de `sql_ddl.py` pasa
   de `:277` (inicialización) a `:281` y `:282-285` (asignaciones reales).

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

### F01 — el LLM recibe valores de enum (entra)

- `data-py/src/hefesto_data/importer/overlay.py:116-146` (`llm_view`) copia `"enum_values": c["enum_values"]`
  (`:130`) por columna y `"enums": resumen["enums"]` (`:145`) al final. Un enum puede ser dato del sistema migrado
  (categorías de salud, estados clínicos, etc.): sale a la API de Anthropic.
- El aviso al usuario dice lo contrario: `generador/Consola/ComandoImport.php:31` (`AVISO_LLM`, usada como descripción
  de `--llm` en `:47`) y el bloque de ayuda `:56-57` prometen «SOLO nombres y tipos del resumen estructural (sin datos
  ni comentarios)». El docstring de `llm_view` (`:117-118`) sí dice «enums».
- El test actual fija el defecto: `data-py/tests/importer/test_importer_overlay.py:234`
  `assert "canino" in vista  # los enums sí viajan`.
- `llm.py:15-26` (`SYSTEM_PROMPT`) le dice al modelo que recibe «enums» y que proponga `state_machines` «sobre
  columnas enum existentes y con valores existentes». Sin valores, el modelo no puede acertar las transiciones:
  `merge_overlay` (`overlay.py:190-208`) ya descarta toda máquina cuyo `initial`/`from`/`to` no esté en los valores
  reales. Decisión (la recomendada por el triaje): quitar los valores y decirle al modelo que devuelva
  `state_machines: []`. Las máquinas de estado siguen disponibles por la vía revisada por una persona
  (`FixtureProvider`); la fusión no cambia.
- Otra vía de fuga: `raw_type` se copia tal cual (`overlay.py:127`) y algunos parsers lo arman con texto del código
  fuente (`parsers/python_orm.py:410` cae a `ast.unparse(...)`; `parsers/ts_orm.py:378-381` toma el string del
  decorador); el esquema solo exige una cadena no vacía. Un tipo como `enum('activo','baja')` o `juan perez` llegaría
  al modelo. Un regex de forma no lo cierra (acepta `secreto_lower`): se usa una allowlist semántica,
  `KNOWN_RAW_TYPES` = claves de `synthesizer.TYPE_MAP` (`synthesizer.py:28-108`, los tipos que el sintetizador sabe
  mapear: SQL, Django, SQLAlchemy, Laravel) más los que los parsers emiten sin mapa: `unknown`, `number`, `bytes`
  (Prisma/TS, `ts_orm.py:41`), `time`, `timetz`, `year`, `binary`, `varbinary`, `bit`, `ulid`, `ipaddress`,
  `macaddress` (Laravel `php_laravel.py:44-79`; SQL: `sql_ddl.py:281` asigna `tipo.this.name.lower()`, y
  `:282-285` reemplaza `userdefined` por el nombre del tipo propio del esquema, texto del sistema migrado que la
  allowlist deja en `unknown`; `:277` solo inicializa en `unknown`), las relaciones `foreignkey`, `onetoone`,
  `onetoonefield`, `manytoone`, `onetomany`, `manytomany` (Django/TypeORM) y **los nueve métodos de columna de
  Laravel que no están en `TYPE_MAP`**: `id`, `mediumincrements`, `smallincrements`, `tinyincrements`
  (`php_laravel.py:38-41`, `_INCREMENTS`, emitidos en `:239` con `metodo.lower()`), `tinyinteger`, `smallinteger`,
  `mediuminteger`, `unsignedmediuminteger` (`:53-55`, `:60`, `_PLAIN_TYPES`, emitidos en `:267`) y `unsigneddecimal`
  (`:81`, `_DECIMAL_TYPES`, emitido en `:249`). Laravel es un conjunto cerrado (cinco `frozenset` del parser más los
  literales de `_shortcut`, `:279-293`, todos en `TYPE_MAP`); medido por el arquitecto sobre develop 0b4644e4: la
  unión de esos `frozenset` en minúsculas menos `TYPE_MAP` y la lista anterior da exactamente esos nueve (Copilot-2
  citó seis; faltaban `smallincrements`, `smallinteger` y `tinyinteger`). Las 8 fixtures (`data-py/tests/fixtures/
  importer/*` y `tests/Generador/fixtures/import/*`) no los ejercitan: el barrido de fixtures no los detecta y por eso
  hay un test aparte que los toma del propio parser. Se normaliza (`strip`, minúsculas, corte en el primer `(`:
  `VARCHAR(255)` → `varchar`; `enum('activo','baja')` → `enum`, sin sus parámetros); lo que no esté en la lista sale
  como `unknown`.
- Lo que SIGUE saliendo (y el aviso lo dice): `source_stack`, nombres de tablas y de columnas, tipo conocido,
  `nullable`, `primary` y claves foráneas (`columns`, `ref_table`, `ref_columns`). Un nombre de tabla o columna puede
  ser sensible en casos raros; por eso el aviso lo advierte. No se cambia.
- `llm_view` tiene un solo consumidor (`overlay.py:270`, `extract_ir`), y `AnthropicProvider.overlay` serializa lo que
  recibe (`llm.py:delimited`): cerrar `llm_view` cierra la salida.
- Comprobado por el arquitecto para r2 en una copia aparte fuera del worktree (`~/.cache/i141-r2`, `git archive
  0b4644e4` de `data-py`, `schemas` y `tests/Generador/fixtures`, venv con `uv sync --locked --offline`), con los
  tests y el código exactos de abajo:
  - Python: con los tests nuevos y el código sin tocar, pytest sale 2 (`ImportError: cannot import name
    'KNOWN_RAW_TYPES'`, error de recolección). Tras 3a-3b, el `-k` del rojo 1b da `5 failed` y pytest sale 1, y el
    archivo completo falla solo esos 5 (el test de Laravel ya pasa, porque la allowlist entra en 3b). Tras 3c-3e,
    el archivo pasa entero (32 tests), `tests/importer` completo sale 0 y `ruff check`, `ruff format --check`
    (los tres archivos quedan sin cambios), `mypy` y `bandit` salen limpios.
  - Mutación: quitando de la allowlist los nueve tipos de Laravel, `test_los_tipos_de_laravel_pasan_normalizados`
    falla y `test_los_tipos_que_emiten_los_parsers_estan_en_la_allowlist` sigue pasando (confirma la objeción de
    Copilot-2 y que el test nuevo la cubre).
  - PHP: `bin/scaffold import --help` normalizado contiene las tres frases del test y no «SOLO nombres y tipos» con el
    código nuevo, y `pint --test --format agent` pasa. El test Pest en sí NO se pudo correr en la copia (el vendor del
    worktree no es reutilizable fuera de su árbol); su rojo y verde los comprueba el constructor con el comando literal.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es reducir una función de proyección a una allowlist de campos y
  de tipos; un patrón solo añadiría indirección a algo que debe poder leerse de un vistazo como lista cerrada.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red (el `uv sync` solo con `--offline`). Prohibido leer
  el entorno, los `.env` o credenciales. Prohibido llamar a la API de Anthropic: los tests usan clientes falsos.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`, ni `# type: ignore`,
  `# noqa` ni `# nosec`.
- No crear `.env` para silenciar los avisos de `file_get_contents(.env)` de la suite en el worktree.
- Solo se editan las rutas permitidas de cada tarea. En particular no se tocan `ModeloEloquentEmitter.php`,
  `MigracionPortableEmitter.php`, `FastApiModuleEmitter.php`, `data-py/**/security_tagger.py`,
  `data-py/**/ir_validation.py`, `data-py/**/synthesizer.py`, `generador/Importador/**` (otros planes: arcop, medios,
  credenciales, emisores-datos, stepup-mfa), ni `schemas/**`. `merge_overlay` y `extract_ir` no cambian.
- Los bloques «antes» deben aparecer literales y una sola vez (los planes anteriores ya pudieron mover líneas):
  si no, `bloqueo.md` y PARAR. No reescribir otras regiones de los archivos.

## Hooks omitidos

Ninguno.

## Tarea 1 — `llm_view` es una allowlist de nombres y tipos conocidos (Python)

**Rutas permitidas:** `data-py/README.md`, `data-py/src/hefesto_data/importer/overlay.py`, `data-py/src/hefesto_data/importer/llm.py`,
`data-py/tests/importer/test_importer_overlay.py`.

**Pasos**

0. `~/bin/carga-segura i141-uv -- env -C data-py uv sync --locked --offline --extra requerimientos --extra importer`
   (solo si `data-py/.venv` no existe; no es un `verificar.sh`).

1. En `data-py/tests/importer/test_importer_overlay.py`:

   a. Reemplazar las líneas

```python
from hefesto_data.importer.llm import DEFAULT_MODEL, RESTATED_RULE, AnthropicProvider
from hefesto_data.importer.overlay import (
    OVERLAY_SCHEMA,
```

   por:

```python
from hefesto_data.importer.llm import (
    DEFAULT_MODEL,
    RESTATED_RULE,
    SYSTEM_PROMPT,
    AnthropicProvider,
    delimited,
)
from hefesto_data.importer.overlay import (
    KNOWN_RAW_TYPES,
    OVERLAY_SCHEMA,
```

   El import de `hefesto_data.importer.overlay` gana además la línea `    llm_raw_type,` justo antes de
   `    llm_view,`, y después del cierre `)` de ese import van, en este orden, las dos líneas
   `from hefesto_data.importer.parsers import php_laravel` y `from hefesto_data.importer.scanner import scan`
   (orden de isort; comprobado con `ruff check`).

   b. Reemplazar las dos líneas finales de `test_llm_view_no_lleva_source_warnings_ni_defaults` (ahí `vista` es
   `json.dumps(...)`, una cadena, `test_importer_overlay.py:228`; las búsquedas son de subcadena):

```python
    assert "default" not in vista
    assert "canino" in vista  # los enums sí viajan
```

   por (el bloque nuevo termina antes de la línea `# --- AnthropicProvider con cliente falso (sin red) ---`, que no
   se toca):

```python
    assert "default" not in vista
    assert "canino" not in vista  # los valores de enum no viajan
    assert "enum_values" not in vista
    assert "enums" not in vista  # subcadena: ni la clave ni nada que la contenga


def _resumen_con_valores_marcados() -> dict[str, Any]:
    return resumen(
        tabla(
            "pacientes_x",
            col("id", "uuid", primary=True),
            col(
                "diagnostico", "enum", enum_values=["SENTINELA_VIH_POSITIVO", "SENTINELA_DIAG_9F3"]
            ),
            col("categoria", "text", default="SENTINELA_DEFAULT"),
            col("origen", "enum('activo','baja')"),
            col("libre", "juan perez"),
            col("clave", "secreto_lower"),
            col("nota", "secreto_lower(juan perez)"),
            col("codigo", "VARCHAR(255)"),
        ),
        enums={"SENTINELA_CLAVE_ENUM": ["SENTINELA_VALOR_GLOBAL"]},
    )


MARCADORES = ("SENTINELA", "activo", "baja", "juan perez", "secreto_lower")


def test_llm_view_no_envia_valores_de_enum_ni_tipos_desconocidos() -> None:
    vista = llm_view(_resumen_con_valores_marcados())
    assert not [m for m in MARCADORES if m in json.dumps(vista, ensure_ascii=False)]
    assert "enums" not in vista
    tipos = {c["name"]: c["raw_type"] for c in vista["tables"][0]["columns"]}
    assert tipos == {
        "id": "uuid",
        "diagnostico": "enum",
        "categoria": "text",
        "origen": "enum",  # los parámetros se descartan
        "libre": "unknown",
        "clave": "unknown",
        "nota": "unknown",
        "codigo": "varchar",  # tipo conocido: pasa, sin parámetros y en minúsculas
    }
    assert "enum_values" not in vista["tables"][0]["columns"][1]


def test_los_tipos_que_emiten_los_parsers_estan_en_la_allowlist() -> None:
    raices = [
        r
        for base in (
            Path(__file__).parents[1] / "fixtures" / "importer",
            Path(__file__).parents[3] / "tests" / "Generador" / "fixtures" / "import",
        )
        for r in sorted(base.iterdir())
        if r.is_dir()
    ]
    assert len(raices) >= 8
    emitidos = {c["raw_type"] for r in raices for t in scan(r)["tables"] for c in t["columns"]}
    assert emitidos - KNOWN_RAW_TYPES == set()


def test_los_tipos_de_laravel_pasan_normalizados() -> None:
    metodos = (
        php_laravel._INCREMENTS
        | php_laravel._PLAIN_TYPES
        | php_laravel._LENGTH_TYPES
        | php_laravel._DECIMAL_TYPES
        | php_laravel._FLOAT_TYPES
    )
    fuera_de_type_map = {
        "id",
        "mediumIncrements",
        "smallIncrements",
        "tinyIncrements",
        "tinyInteger",
        "smallInteger",
        "mediumInteger",
        "unsignedMediumInteger",
        "unsignedDecimal",
    }
    assert fuera_de_type_map <= metodos
    assert {m: llm_raw_type(m) for m in metodos} == {m: m.lower() for m in metodos}


def test_llm_view_solo_deja_nombres_y_tipos() -> None:
    vista = llm_view(veterinaria())
    assert set(vista) == {"source_stack", "tables"}
    for tabla_ in vista["tables"]:
        assert set(tabla_) == {"name", "columns", "foreign_keys"}
        for columna in tabla_["columns"]:
            assert set(columna) == {"name", "raw_type", "nullable", "primary"}
        for clave in tabla_["foreign_keys"]:
            assert set(clave) == {"columns", "ref_table", "ref_columns"}


def test_extract_ir_no_entrega_marcadores_al_proveedor() -> None:
    class Espia:
        def __init__(self) -> None:
            self.vista: dict[str, Any] | None = None

        def overlay(self, resumen_llm: dict[str, Any]) -> object | None:
            self.vista = resumen_llm
            return None

    espia = Espia()
    extract_ir(_resumen_con_valores_marcados(), slug="vet", provider=espia)
    assert espia.vista is not None
    enviado = delimited(espia.vista)
    assert not [m for m in MARCADORES if m in enviado]


def test_el_prompt_no_promete_ni_pide_valores_de_enum() -> None:
    assert "no recibes los valores de los enums" in SYSTEM_PROMPT
    assert "(tablas, columnas, tipos y claves foráneas)" in SYSTEM_PROMPT
    for vieja in ("tipos, enums y claves", "columnas enum existentes", "valores existentes"):
        assert vieja not in SYSTEM_PROMPT
```

   Los tests no se ajustan después. Si alguno no puede pasar con el código del paso 3, escribir `bloqueo.md` y PARAR.

2. Rojo (tests cambiados, código sin tocar):
   `bash "$S/verificar.sh" i141-fix-llm-privacidad-r2 1 --rojo '~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py'`
   → el comando falla: pytest sale con 2 por error de recolección (`ImportError: cannot import name
   'KNOWN_RAW_TYPES'`), el bloque queda con `rojo=1 exit=2` y `verificar.sh --rojo` devuelve 0. Eso es lo esperado.

3. Editar el código, exactamente así, en dos tandas: primero solo 3a y 3b, luego el rojo 1b (paso 3bis), y recién
   después 3c, 3d y 3e.

   a. `data-py/src/hefesto_data/importer/overlay.py`: reemplazar la línea
      `from hefesto_data.importer.synthesizer import synthesize` por
      `from hefesto_data.importer.synthesizer import TYPE_MAP, synthesize`.

   b. En el mismo archivo, reemplazar

```python
def llm_view(resumen: dict[str, Any]) -> dict[str, Any]:
    """Lo único que ve el LLM: nombres, tipos, enums y FKs. Sin source, warnings, defaults
    ni políticas RLS."""
    return {
```

   por:

```python
# Tipos que el LLM puede ver: los que sabe mapear el sintetizador más los que emiten los parsers
# sin mapa (relaciones de Django/TypeORM, tipos TS, binarios y fechas sueltas de SQL/Laravel/
# Prisma, y los métodos de columna de Laravel que no están en TYPE_MAP). Cualquier otro texto
# viene del código del sistema migrado y no sale.
KNOWN_RAW_TYPES = frozenset(TYPE_MAP) | frozenset(
    {
        "unknown",
        "number",
        "bytes",
        "time",
        "timetz",
        "year",
        "binary",
        "varbinary",
        "bit",
        "ulid",
        "ipaddress",
        "macaddress",
        "foreignkey",
        "onetoone",
        "onetoonefield",
        "manytoone",
        "onetomany",
        "manytomany",
        "id",
        "mediumincrements",
        "smallincrements",
        "tinyincrements",
        "tinyinteger",
        "smallinteger",
        "mediuminteger",
        "unsignedmediuminteger",
        "unsigneddecimal",
    }
)


def llm_raw_type(raw_type: str) -> str:
    """Tipo normalizado (minúsculas, sin parámetros: `VARCHAR(255)` -> `varchar`) o `unknown`."""
    tipo = raw_type.split("(", 1)[0].strip().lower()
    return tipo if tipo in KNOWN_RAW_TYPES else "unknown"


def llm_view(resumen: dict[str, Any]) -> dict[str, Any]:
    """Lo único que ve el LLM (allowlist estricta, Ley 21.719): nombres de tablas y columnas,
    tipo conocido, nulabilidad, clave primaria y FKs. Sin valores de enum, source, warnings,
    defaults, ejemplos ni políticas RLS."""
    return {
```

   **3bis. Rojo 1b** (con 3a y 3b aplicados, sin 3c-3e): ahora el archivo se recolecta y los tests de la fuga deben
   fallar por aserción, no por recolección:
   `bash "$S/verificar.sh" i141-fix-llm-privacidad-r2 1 --rojo '~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py -k "no_lleva_source or no_envia_valores or solo_deja_nombres or no_entrega_marcadores or prompt_no_promete"'`
   → pytest sale con 1: se seleccionan 5 tests y fallan los 5 con `AssertionError` (`5 failed`). Si sale 2 (error de
   recolección) o falla un número distinto de 5, escribir `bloqueo.md` y PARAR. `verificar.sh --rojo` devuelve 0.

   c. En el mismo archivo, reemplazar

```python
                        "raw_type": c["raw_type"],
                        "nullable": c["nullable"],
                        "primary": c["primary"],
                        "enum_values": c["enum_values"],
                    }
```

   por:

```python
                        "raw_type": llm_raw_type(c["raw_type"]),
                        "nullable": c["nullable"],
                        "primary": c["primary"],
                    }
```

   d. En el mismo archivo, reemplazar

```python
            for t in resumen["tables"]
        ],
        "enums": resumen["enums"],
    }
```

   por:

```python
            for t in resumen["tables"]
        ],
    }
```

   e. `data-py/src/hefesto_data/importer/llm.py`: reemplazar `(tablas, columnas, tipos, enums y claves foráneas)` por
      `(tablas, columnas, tipos y claves foráneas)`, y reemplazar la línea
      `- state_machines: solo sobre columnas enum existentes y con valores existentes.` por
      `- state_machines: no recibes los valores de los enums, así que devuelve siempre [].`
      Nada más cambia en `llm.py`.

   f. `data-py/README.md` (`:293-295`): reemplazar `API de Claude. Al modelo va solo el resumen (nombres, tipos, enums y FKs),`
      por `API de Claude. Al modelo van el stack de origen, los nombres de tablas y columnas, los tipos conocidos (el resto como`
      y la línea siguiente `nunca \`source\`, \`warnings\`, defaults ni rutas. Modelo por` por
      `unknown), nulabilidad, claves primarias y FKs; nunca valores de enums, \`source\`, \`warnings\`, defaults ni rutas. Modelo por`.
      Nada más cambia en el README. Verificación: `! grep -n "enums y FKs" data-py/README.md`.

4. `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer/overlay.py src/hefesto_data/importer/llm.py tests/importer/test_importer_overlay.py`
   (comprobado: deja el contenido tal como está arriba, sin cambios).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(import): --llm solo envía nombres y tipos conocidos; quita valores de enum y tipos arbitrarios del resumen (Ley 21.719)" --only -- data-py/README.md data-py/src/hefesto_data/importer/overlay.py data-py/src/hefesto_data/importer/llm.py data-py/tests/importer/test_importer_overlay.py`

6. Verdes, cada uno con `1` (`bash "$S/verificar.sh" i141-fix-llm-privacidad-r2 1 '<cmd>'`), en este orden:
   - `~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py -k "no_lleva_source or no_envia_valores or solo_deja_nombres or no_entrega_marcadores or prompt_no_promete"`
     (los mismos 5 del rojo 1b, ahora pasan)
   - `~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py -k "laravel or parsers_estan"`
     (allowlist: los tipos de Laravel y los de las fixtures)
   - `~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py`
   - `~/bin/carga-segura i141-llm-py-imp -- env -C data-py uv run --no-sync pytest -q tests/importer`
   - `env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .`
   - `~/bin/carga-segura i141-llm-mypy -- env -C data-py uv run --no-sync mypy`
   - `env -C data-py uv run --no-sync bandit -q -r src`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/README.md data-py/src/hefesto_data/importer/llm.py data-py/src/hefesto_data/importer/overlay.py data-py/tests/importer/test_importer_overlay.py "`
   - `! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"`
   - `! git show HEAD:data-py/src/hefesto_data/importer/overlay.py | grep -E "\"enum_values\"|\"enums\""`
     (busca las claves entre comillas; el docstring no las contiene)

## Tarea 2 — el aviso de `--llm` dice exactamente qué sale (PHP)

**Rutas permitidas:** `generador/Consola/ComandoImport.php`, `tests/Generador/Importador/ComandoImportTest.php`.

**Pasos**

1. Al final de `tests/Generador/Importador/ComandoImportTest.php` (después del último test) agregar tal cual (los
   `use` y `binarioDeImport()` ya están en el archivo):

```php

it('el aviso de --llm dice exactamente qué sale hacia Anthropic', function () {
    $p = binarioDeImport($this->modulos, 'import', '--help');
    $ayuda = (string) preg_replace('/\s+/', ' ', $p->getOutput());

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($ayuda)->toContain('el stack de origen detectado (source_stack), los nombres de tablas y columnas, el tipo de cada columna (solo tipos conocidos; el resto como unknown), si admite nulos o es clave primaria, y las claves foráneas')
        ->and($ayuda)->toContain('NO envía valores de enums, valores por defecto, datos, comentarios ni rutas de archivos')
        ->and($ayuda)->toContain('Los nombres de tablas y columnas sí salen')
        ->and($ayuda)->not->toContain('SOLO nombres y tipos');
});
```

   Los tests no se ajustan después. Si no puede pasar con el código del paso 3, escribir `bloqueo.md` y PARAR.

2. Rojo (test agregado, código sin tocar):
   `bash "$S/verificar.sh" i141-fix-llm-privacidad-r2 2 --rojo 'o=$(mktemp); ~/bin/carga-segura i141-llm-pest -- env COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoImportTest.php --filter aviso > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed" "$o.l" && grep -qF "el stack de origen detectado" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'`
   → sale 1 solo si falló exactamente un test, por la aserción del texto nuevo, sin error de arranque; `verificar.sh --rojo` devuelve 0.

3. Editar `generador/Consola/ComandoImport.php`:

   a. Reemplazar la línea de `AVISO_LLM` (`:31`) por:

```php
    private const string AVISO_LLM = 'Envía a la API de Anthropic el stack de origen detectado (source_stack), los nombres de tablas y columnas, el tipo de cada columna (solo tipos conocidos; el resto como unknown), si admite nulos o es clave primaria, y las claves foráneas. NO envía valores de enums, valores por defecto, datos, comentarios ni rutas de archivos. Los nombres sí salen: no uses --llm si pueden revelar datos personales. Requiere ANTHROPIC_API_KEY';
```

   b. En el bloque `AYUDA` reemplazar las dos líneas

```
                --llm: Envía a la API de Anthropic SOLO nombres y tipos del resumen estructural (sin datos ni
                comentarios); requiere ANTHROPIC_API_KEY. Sin --llm no sale nada a la red salvo el clon de GitHub.
```

   por (misma sangría de 16 espacios):

```
                --llm: Envía a la API de Anthropic el stack de origen detectado (source_stack), los nombres de
                tablas y columnas, el tipo de cada columna (solo tipos conocidos; el resto como unknown), si
                admite nulos o es clave primaria, y las claves foráneas. NO envía valores de enums, valores
                por defecto, datos, comentarios ni rutas de archivos. Los nombres de tablas y columnas sí salen:
                no uses --llm si pueden revelar datos personales. Requiere ANTHROPIC_API_KEY. Sin --llm no se
                llama a la API de Anthropic.
```

   Nada más cambia en el archivo.

4. `vendor/bin/pint --dirty --format agent` (solo hay estos dos archivos PHP sin
   commitear en este punto; si toca otro, es del árbol ajeno: no commitearlo, solo estas rutas con `--only`).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(import): el aviso de --llm lista exactamente lo que se envía a Anthropic" --only -- generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php`

6. Verdes con `2` y después con `final`, en este orden:
   - `~/bin/carga-segura i141-llm-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoImportTest.php tests/Generador/Importador/SalidaDeConsolaSeguraTest.php`
   - `~/bin/carga-segura i141-llm-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `vendor/bin/pint --format agent generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php && git diff --exit-code -- generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php`
     (sin `--test`, que `AGENTS.md:154` prohíbe: si Pint reformatea algo ya commiteado, el `git diff` falla)
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php "`
   - `test "$(git diff --name-only HEAD~2 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/README.md data-py/src/hefesto_data/importer/llm.py data-py/src/hefesto_data/importer/overlay.py data-py/tests/importer/test_importer_overlay.py generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php "`
   - `! git diff HEAD~2 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors|type: ignore|noqa|nosec)"`
   - `~/bin/carga-segura i141-llm-py-final -- env -C data-py uv run --no-sync pytest -q`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

## Criterios de aceptación

- Exactamente dos commits nuevos y consecutivos (Tarea 1 y luego Tarea 2), con exactamente las rutas de cada tarea;
  `schemas/**`, `generador/Importador/**`, `synthesizer.py`, `merge_overlay`, `extract_ir` y `.github/**` no cambian.
- `llm_view` devuelve solo `source_stack` y, por tabla, `name`, `columns` (`name`, `raw_type`, `nullable`,
  `primary`) y `foreign_keys` (`columns`, `ref_table`, `ref_columns`); ningún `enum_values`, `enums`, default,
  `source` ni warning. `raw_type` es siempre un tipo de `KNOWN_RAW_TYPES` normalizado (minúsculas, sin parámetros) o
  `unknown`; `juan perez`, `secreto_lower` y `enum('activo','baja')` (como texto) no salen, y `VARCHAR(255)` sale como
  `varchar`. Un IR sintético con valores de enum marcados `SENTINELA_*` no deja ningún marcador en la vista ni en el
  texto delimitado que viaja al modelo.
- Todo `raw_type` que los parsers emiten sobre las fixtures está en `KNOWN_RAW_TYPES`, y todo método de columna que
  el parser de Laravel reconoce (`_INCREMENTS`, `_PLAIN_TYPES`, `_LENGTH_TYPES`, `_DECIMAL_TYPES`, `_FLOAT_TYPES`)
  sale por `llm_raw_type` como su nombre en minúsculas, no como `unknown` (incluidos `id`, `mediumIncrements`,
  `smallIncrements`, `tinyIncrements`, `tinyInteger`, `smallInteger`, `mediumInteger`, `unsignedMediumInteger` y
  `unsignedDecimal`).
- `SYSTEM_PROMPT` ya no promete enums ni pide máquinas con «valores existentes», y pide `state_machines: []`.
- `scaffold import --help` y la descripción de `--llm` dicen qué sale (`source_stack`, nombres de tablas y columnas,
  tipo conocido, nulos/PK, FKs), qué no (valores de enums, defaults, datos, comentarios, rutas) y que los nombres sí
  salen.
- `verificacion.txt` tiene los tres bloques `rojo=1` con `exit≠0` (Tarea 1: el de recolección con `exit=2` y el 1b
  con `exit=1`; Tarea 2: Pest con `exit≠0`), y los bloques `rojo=0` de la Tarea 1 (`1`) y de la Tarea 2 (`2` y
  `final`) todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

Tras empujar `fix/i141-llm-privacidad` y abrir su PR a develop, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh i141-fix-llm-privacidad-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'

Tiene que salir con 0 (todos los checks en verde, salvo los de firma y provenance, que no corren en PR).

## Fuera de alcance

- Anonimizar o seudonimizar nombres de tablas y columnas antes de enviarlos: hoy salen y el aviso lo dice; si un
  sistema los tiene sensibles, la salida es no usar `--llm`. Decisión de producto aparte.
- Restituir las máquinas de estado propuestas por el LLM con otro mecanismo (p. ej. enviar solo la cantidad de
  valores): hoy se proponen por `FixtureProvider`/revisión humana.
- Actualizar `docs/superpowers/specs/2026-11-26-scaffold-import-design.md` (menciona `enums` en el resumen que ve el
  LLM): es documentación del diseño, se corrige en el cierre de la rama por el arquitecto.
- Descartar en `extract_ir` las `state_machines` que vengan de `AnthropicProvider` (hoy `OVERLAY_SCHEMA` las acepta
  y `merge_overlay` las aplica si los valores adivinados coinciden con los reales, p. ej. `activo`/`inactivo`; es
  riesgo de integridad, no de privacidad): PR aparte.
- Cambiar `merge_overlay`, `extract_ir`, el resumen estructural (`summary.py`), `TYPE_MAP` o los parsers. En
  particular, los nueve tipos de Laravel entran solo en la allowlist del LLM, no en `TYPE_MAP` (el sintetizador sigue
  sin mapearlos; es otro defecto, de utilidad y no de privacidad).
- Ampliar la allowlist a familias abiertas (clases de campo de Django fuera de `TYPE_MAP`, atributos `@db.*` de
  Prisma, tipos de TypeORM/Drizzle, listas Prisma `tipo[]`, `prisma.py:306`, o tipos propios SQL de `sql_ddl.py:282-285`):
  salen como `unknown`. Es el lado seguro (pierde contexto para el modelo, no filtra texto) y se amplía con evidencia.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica de Copilot-2 (copilot2.sh, cuenta cbuguenom3lla)

1. «Sin --llm no sale nada a la red» era demasiado amplio (`PuenteDataPy.php:103-105` corre `uv run`, que puede sincronizar): la ayuda ahora dice solo «Sin --llm no se llama a la API de Anthropic».
2. El rojo PHP aceptaba cualquier salida ≠0: ahora exige `1 failed`, el texto nuevo en la salida y ningún error de arranque.
3. `data-py/README.md:293-295` decía que al modelo van enums: entra en la Tarea 1 (paso 3f) y en sus rutas.

PLAN_LISTO
