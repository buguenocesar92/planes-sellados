# Plan `i141-fix-llm-privacidad`: `scaffold import --llm` envía valores de enum a Anthropic (PR #141, zona sensible)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2` (PR #141), HEAD al planificar 884a65ec.
Origen: revisión de otra casa, hallazgo F01 de `~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md`
(carril N2). **Zona sensible**: datos personales hacia un servicio externo (Ley 21.719).
Constructor: Codex en opción B (solo edita las rutas permitidas; un script determinista corre los `verificar.sh`
literales y commitea). Este plan no se versiona.
**Orden**: va SEXTO: `i141-fix-arcop` → `i141-fix-medios` → `i141-fix-credenciales` → emisores-datos →
`i141-fix-stepup-mfa` → este. `i141-fix-medios` también edita `data-py/tests/importer/test_importer_overlay.py`, en otra
región (inserta un test antes de `INYECCION = ...`). Cada bloque «antes» de abajo debe aparecer literal una sola vez;
si no aparece, el constructor escribe `bloqueo.md` con el bloque y PARA. Las comprobaciones de commit son relativas
(`HEAD~k`), no dependen del HEAD inicial.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

Todos los datos de los tests son sintéticos (marcadores `SENTINELA_*` y textos inventados en minúsculas).

## Crítica del plan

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
- Pint: `vendor/bin/pint --dirty --format agent` antes del commit PHP (regla de `AGENTS.md:153-154`) y `--test` como verde.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

### F01 — el LLM recibe valores de enum (entra)

- `data-py/src/hefesto_data/importer/overlay.py:116-146` (`llm_view`) copia `"enum_values": c["enum_values"]`
  (`:130`) por columna y `"enums": resumen["enums"]` (`:145`) al final. Un enum puede ser dato del sistema migrado
  (categorías de salud, estados clínicos, etc.): sale a la API de Anthropic.
- El aviso al usuario dice lo contrario: `generador/Consola/ComandoImport.php:31` (`AVISO_LLM`, usada como descripción
  de `--llm` en `:47`) y el bloque de ayuda `:56-57` prometen «SOLO nombres y tipos del resumen estructural (sin datos
  ni comentarios)». El docstring de `llm_view` (`:117-118`) sí dice «enums».
- El test actual fija el defecto: `data-py/tests/importer/test_importer_overlay.py:222`
  `assert "canino" in vista  # los enums sí viajan`.
- `llm.py:15-20` (`SYSTEM_PROMPT`) le dice al modelo que recibe «enums» y que proponga `state_machines` «sobre
  columnas enum existentes y con valores existentes». Sin valores, el modelo no puede acertar las transiciones:
  `merge_overlay` (`overlay.py:197-210`) ya descarta toda máquina cuyo `initial`/`from`/`to` no esté en los valores
  reales. Decisión (la recomendada por el triaje): quitar los valores y decirle al modelo que devuelva
  `state_machines: []`. Las máquinas de estado siguen disponibles por la vía revisada por una persona
  (`FixtureProvider`); la fusión no cambia.
- Otra vía de fuga: `raw_type` se copia tal cual (`overlay.py:127`) y algunos parsers lo arman con texto del código
  fuente (`parsers/python_orm.py:410` cae a `ast.unparse(...)`; `parsers/ts_orm.py:379-381` toma el string del
  decorador); el esquema solo exige una cadena no vacía. Un tipo como `enum('activo','baja')` o `juan perez` llegaría
  al modelo. Un regex de forma no lo cierra (acepta `secreto_lower`): se usa una allowlist semántica,
  `KNOWN_RAW_TYPES` = claves de `synthesizer.TYPE_MAP` (`synthesizer.py:28-100`, los tipos que el sintetizador sabe
  mapear: SQL, Django, SQLAlchemy, Laravel) más los que los parsers emiten sin mapa: `unknown`, `number`, `bytes`
  (Prisma/TS, `ts_orm.py:41`), `time`, `timetz`, `year`, `binary`, `varbinary`, `bit`, `ulid`, `ipaddress`,
  `macaddress` (`php_laravel.py:44-79`, `sql_ddl.py:31`) y las relaciones `foreignkey`, `onetoone`, `onetoonefield`,
  `manytoone`, `onetomany`, `manytomany` (Django/TypeORM). Medido por el arquitecto: escaneando las 8 fixtures
  (`data-py/tests/fixtures/importer/*` y `tests/Generador/fixtures/import/*`) los `raw_type` emitidos son 27, y los
  únicos fuera de `TYPE_MAP` son `foreignkey` y `manytoone`, ambos en la lista. Se normaliza (`strip`, minúsculas,
  corte en el primer `(`: `VARCHAR(255)` → `varchar`; `enum('activo','baja')` → `enum`, sin sus parámetros); lo que
  no esté en la lista sale como `unknown`.
- Lo que SIGUE saliendo (y el aviso lo dice): `source_stack`, nombres de tablas y de columnas, tipo conocido,
  `nullable`, `primary` y claves foráneas (`columns`, `ref_table`, `ref_columns`). Un nombre de tabla o columna puede
  ser sensible en casos raros; por eso el aviso lo advierte. No se cambia.
- `llm_view` tiene un solo consumidor (`overlay.py:270`, `extract_ir`), y `AnthropicProvider.overlay` serializa lo que
  recibe (`llm.py:delimited`): cerrar `llm_view` cierra la salida.
- Comprobado por el arquitecto en una copia aparte (`worktree --detach 884a65ec`, ya eliminada), con los tests y el
  código de abajo:
  - Python: con los tests nuevos y el código sin tocar el archivo ni siquiera se recolecta (`ImportError:
    KNOWN_RAW_TYPES`), es decir, rojo; con el código pasa toda `tests/importer` y `ruff check`, `ruff format`
    (sin cambios), `mypy` y `bandit` salen limpios.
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

**Rutas permitidas:** `data-py/src/hefesto_data/importer/overlay.py`, `data-py/src/hefesto_data/importer/llm.py`,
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

   y, justo después del cierre `    llm_view,\n)` de ese import (la línea `)` que sigue a `    llm_view,`), agregar la línea
   `from hefesto_data.importer.scanner import scan`.

   b. Reemplazar las dos líneas finales de `test_llm_view_no_lleva_source_warnings_ni_defaults`:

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
    assert '"enums"' not in vista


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
   `bash "$S/verificar.sh" i141-fix-llm-privacidad 1 --rojo '~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py'`
   → sale 1 (el archivo no se recolecta: `ImportError: cannot import name 'KNOWN_RAW_TYPES'`).

3. Editar el código, exactamente así:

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
# Prisma). Cualquier otro texto viene del código del sistema migrado y no sale.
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

4. `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer/overlay.py src/hefesto_data/importer/llm.py tests/importer/test_importer_overlay.py`
   (comprobado: deja el contenido tal como está arriba, sin cambios).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(import): --llm solo envía nombres y tipos conocidos; quita valores de enum y tipos arbitrarios del resumen (Ley 21.719)" --only -- data-py/src/hefesto_data/importer/overlay.py data-py/src/hefesto_data/importer/llm.py data-py/tests/importer/test_importer_overlay.py`

6. Verdes, cada uno con `1` (`bash "$S/verificar.sh" i141-fix-llm-privacidad 1 '<cmd>'`), en este orden:
   - `~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py`
   - `~/bin/carga-segura i141-llm-py-imp -- env -C data-py uv run --no-sync pytest -q tests/importer`
   - `env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .`
   - `~/bin/carga-segura i141-llm-mypy -- env -C data-py uv run --no-sync mypy`
   - `env -C data-py uv run --no-sync bandit -q -r src`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/llm.py data-py/src/hefesto_data/importer/overlay.py data-py/tests/importer/test_importer_overlay.py "`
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
   `bash "$S/verificar.sh" i141-fix-llm-privacidad 2 --rojo '~/bin/carga-segura i141-llm-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoImportTest.php --filter aviso'`
   → sale 1.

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
                no uses --llm si pueden revelar datos personales. Requiere ANTHROPIC_API_KEY. Sin --llm no sale
                nada a la red salvo el clon de GitHub.
```

   Nada más cambia en el archivo.

4. `vendor/bin/pint --dirty --format agent` (regla de `AGENTS.md:153-154`; solo hay estos dos archivos PHP sin
   commitear en este punto; si toca otro, es del árbol ajeno: no commitearlo, solo estas rutas con `--only`).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(import): el aviso de --llm lista exactamente lo que se envía a Anthropic" --only -- generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php`

6. Verdes con `2` y después con `final`, en este orden:
   - `~/bin/carga-segura i141-llm-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoImportTest.php tests/Generador/Importador/SalidaDeConsolaSeguraTest.php`
   - `~/bin/carga-segura i141-llm-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `vendor/bin/pint --test --format agent generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php "`
   - `test "$(git diff --name-only HEAD~2 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/llm.py data-py/src/hefesto_data/importer/overlay.py data-py/tests/importer/test_importer_overlay.py generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php "`
   - `! git diff HEAD~2 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors|type: ignore|noqa|nosec)"`
   - `~/bin/carga-segura i141-llm-py-final -- env -C data-py uv run --no-sync pytest -q`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

## Criterios de aceptación

- Dos commits nuevos (más solo commits de `.superpowers/`, si los hay), con exactamente las rutas de cada tarea;
  `schemas/**`, `generador/Importador/**`, `synthesizer.py`, `merge_overlay`, `extract_ir` y `.github/**` no cambian.
- `llm_view` devuelve solo `source_stack` y, por tabla, `name`, `columns` (`name`, `raw_type`, `nullable`,
  `primary`) y `foreign_keys` (`columns`, `ref_table`, `ref_columns`); ningún `enum_values`, `enums`, default,
  `source` ni warning. `raw_type` es siempre un tipo de `KNOWN_RAW_TYPES` normalizado (minúsculas, sin parámetros) o
  `unknown`; `juan perez`, `secreto_lower` y `enum('activo','baja')` (como texto) no salen, y `VARCHAR(255)` sale como
  `varchar`. Un IR sintético con valores de enum marcados `SENTINELA_*` no deja ningún marcador en la vista ni en el
  texto delimitado que viaja al modelo.
- Todo `raw_type` que los parsers emiten sobre las fixtures está en `KNOWN_RAW_TYPES`.
- `SYSTEM_PROMPT` ya no promete enums ni pide máquinas con «valores existentes», y pide `state_machines: []`.
- `scaffold import --help` y la descripción de `--llm` dicen qué sale (`source_stack`, nombres de tablas y columnas,
  tipo conocido, nulos/PK, FKs), qué no (valores de enums, defaults, datos, comentarios, rutas) y que los nombres sí
  salen.
- `verificacion.txt` tiene los dos rojos (`--rojo` de las tareas 1 y 2) y todos los verdes de la Tarea 1 con `1`, y
  de la Tarea 2 con `2` y con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

`gh pr checks 141` con su código de salida, `headRefOid` igual al HEAD local, y estos 9 jobs comprobados por nombre,
todos en bucket `pass` (un `cancelled` o `skipping` no cuenta como verde): "Pint + Pest", "Tests, tipos y seguridad
del motor de datos", "Secretos (gitleaks)", "Proyecto generado (mariadb, stan + test)", "Proyecto generado (postgres,
stan + test)", "Proyecto generado con los tres flags, de punta a punta", "Paridad Rust/Wasm, Python y PHP", "Política
de workflows", "Trivy (vulnerabilidades)".

## Fuera de alcance

- Anonimizar o seudonimizar nombres de tablas y columnas antes de enviarlos: hoy salen y el aviso lo dice; si un
  sistema los tiene sensibles, la salida es no usar `--llm`. Decisión de producto aparte.
- Restituir las máquinas de estado propuestas por el LLM con otro mecanismo (p. ej. enviar solo la cantidad de
  valores): hoy se proponen por `FixtureProvider`/revisión humana.
- Actualizar `docs/superpowers/specs/2026-11-26-scaffold-import-design.md` (menciona `enums` en el resumen que ve el
  LLM): es documentación del diseño, se corrige en el cierre de la rama por el arquitecto.
- Cambiar `merge_overlay`, `extract_ir`, el resumen estructural (`summary.py`), `TYPE_MAP` o los parsers.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, final remoto y merge de #141: los hace el arquitecto.

PLAN_LISTO
