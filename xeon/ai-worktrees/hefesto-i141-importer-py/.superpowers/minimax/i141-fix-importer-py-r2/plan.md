# Plan `i141-fix-importer-py`: cuatro hallazgos del importador Python (data-py) de la revisión de Codex sobre el PR #141

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-i141-importer-py`, rama `fix/i141-importer-py` sobre `origin/develop` `0b4644e4` (PR a develop).
Nota histórica: el plan se escribió contra la rama vieja de #141 y se re-ancló a develop el 6-dic.
**Zona sensible** (hallazgo de PII en `modulo.ir.json` y DoS de la API autenticada). Constructor: Sonnet (MiniMax sin
saldo; solo edita las rutas permitidas de cada tarea; un script determinista corre los `verificar.sh` literales en el
orden del plan y commitea). Revisa Copilot cuenta 2 (otra casa). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos corren desde la raíz del worktree.

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

Informes de origen: `~/Dev/reports/personal/hefesto-141-revision-otra-casa/import-endurecimiento.md` (ítem 1, E1) e
`import-openapi.md` (ítems 1 a 3: O1, O2, O3).

## Secuencia y dependencias (arquitecto, 6-dic)

Este plan va directo sobre develop `0b4644e4`, sin predecesores de la serie.
- Todo el trabajo es Python (`data-py`).
- Comprobado el 6-dic sobre develop `0b4644e4`: los bloques «antes» aparecen una vez cada uno y los tests nuevos pasan
  tras la fase B. En develop no existe la clase `credential`: la condición «no es `public` ni `internal`» de la Tarea 3
  la cubrirá cuando se agregue.
- Si un bloque «antes» no aparece literal en el archivo, escribe `bloqueo.md` con el archivo y el bloque, y PARA.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en
`critica-codex.txt` (veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:
- E1: el test ahora prueba que el presupuesto corta ANTES de expandir: con `monkeypatch`, `_Synth`, `_enum_values` y
  `enum_value` fallan con `AssertionError` si se llaman, así que una implementación que sintetice o copie y recién
  después cuente no pasa.
- E1: el test HTTP recorre los 300 valores sintéticos y exige que ninguno aparezca en la respuesta (no solo `v1`).
- O3: los casos de clase ya asignada se prueban con `storage: "encrypted_seguro"` y con `storage: "plain"` (las cinco
  clases personales), para que quitar el default dentro de la rama cifrada no pase.
- Referencia corregida: la lógica de archivos prohibidos está en `scanner.py:41-48`.
- `$S`: la asignación ejecutable va al principio de la sección de comandos y en el Paso 0.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

Todo lo que sigue lo verifiqué el 6-dic sobre develop `0b4644e4`, en una copia aparte (`git worktree add --detach`, `data-py`
con `uv sync --locked --offline --extra requerimientos --extra importer`, Python 3.12.15). Los tests de abajo fallan sobre
el código actual y pasan con el nuevo.

**E1 (media, DoS): el presupuesto de enums solo existe en el escáner.**
- `data-py/src/hefesto_data/importer/summary.py:43-57` (`_presupuesto_enums`, tope `MAX_ENUM_VALUES_TOTAL = 100_000` en
  `:17`) se llama solo desde `build_resumen` (`:97`), es decir, desde `scan()`. `POST /importer/v1/extract-ir`
  (`api.py:59`) acepta un resumen de hasta 2 MiB (`api.py:23`, el esquema `resumen-estructural-v1.schema.json` no tiene
  `maxItems`) y lo manda por `extract_ir` (`overlay.py:258-267`) a `synthesize()` (`synthesizer.py:417`), que valida el
  esquema (`:425`) y sintetiza sin contar nada.
- Amplificación: `_enum_values` (`synthesizer.py:141-146`) hace `list(raw)` de la lista del enum por CADA columna que lo
  referencia (por tipo, `resumen["enums"]`, o en línea, `enum_values`), y `_field` (`:351`, `:361`, `:370`) lo normaliza
  otra vez con `enum_value`. Un enum de 300 valores en 800 columnas (un cuerpo de unos 200 KB) son 240.000 valores
  copiados y normalizados, y el IR de respuesta los repite; con enums mayores, memoria y CPU del worker autenticado.
- Dónde falla `_presupuesto_enums` si se reutiliza tal cual: indexa los enums por clave en MINÚSCULA
  (`por_clave = {clave.lower(): ...}`), mientras que `_enum_values` resuelve primero la clave EXACTA del tipo y
  después la minúscula. Con `enums = {"Estado": 300 valores, "estado": ["a"]}` y columnas de tipo `Estado`, el conteo
  por minúscula ve 1 valor por columna y el sintetizador copia 300. Por eso la cuenta nueva usa la MISMA resolución
  que `_enum_values` (`_enum_ref`, sin copiar) y un test lo fija (`claves_con_mayusculas`).
- Decisión: la cuenta vive en el sintetizador (`check_enum_budget`), después de validar el esquema (así cada columna
  tiene los campos que se leen) y antes de crear `_Synth`; lanza `PipelineError("resumen_excesivo", …)`, el mismo
  código que ya usa el escáner. La API ya mapea todo `PipelineError` que no empiece por `llm_` a 422
  (`api.py:110-114`), así que POST /extract-ir responde 422 sin cambios en `api.py`. El mensaje no lleva valores
  del origen.
- La constante se mueve a `ir_validation.py` (`MAX_ENUM_VALUES_TOTAL`, junto a `SUMMARY_SCHEMA`) y `summary.py` la
  importa de ahí: `synthesizer.py` NO puede importar `summary.py`, que importa `jsonschema` al cargarse
  (`summary.py:10`); el test `test_el_importador_se_importa_sin_el_extra_y_la_cli_lo_dice`
  (`tests/importer/test_cli_import_ir.py:164`) exige que el sintetizador cargue sin el extra (lo comprobé: la primera
  versión con ese import lo rompió).

**O1 (media): `nullable`/`x-nullable` junto a un `$ref` se pierde.**
- `parsers/openapi.py:221-253` (`_resolve`): en la rama `"$ref" in schema` (`:229`) solo se mira `schema["$ref"]`; el
  `nullable` del propio objeto que lleva el `$ref` nunca se lee (la acumulación existe solo para los compositores,
  `:239-252`, y para el destino, `_scalar`). `{"$ref": "#/components/schemas/Estado", "nullable": true}` sale como
  columna NOT NULL si es requerida, y para un `$ref` a otra tabla (`_TableRef(name, nullable)`, `:231-232`) la FK
  `<prop>_id` sale NOT NULL. La API acepta `null`; la migración generada lo rechaza.
- Arreglo: acumular `nullable`/`x-nullable` del objeto antes de resolver el `$ref`, en cada eslabón de la cadena
  (un `$ref` que apunta a un esquema que a su vez es `{"$ref", "nullable"}` también cuenta). Un `$ref` sin la bandera
  no cambia. El eslabón de compositor (`openapi.py:242`) solo leía `nullable`: el patrón Swagger 2
  `{"allOf": [{"$ref": …}], "x-nullable": true}` seguía saliendo NOT NULL, así que también lee `x-nullable`.

**O2 (media): el scanner no abre `OpenAPI.YAML`.**
- `scanner.py:101-104`: `sufijo = PurePosixPath(entry.name).suffix` se compara con `extensiones` y con `p.extensions`
  (minúsculas). El parser de OpenAPI ya acepta el nombre sin distinguir mayúsculas (`openapi.py:45`,
  `re.IGNORECASE`; `_load` usa `rel.suffix.lower()`, `:130`), pero el scanner nunca llega a ofrecérselo: el origen
  termina en `sin_esquemas`. Arreglo: `.suffix.lower()`. Efecto colateral aceptado: los demás parsers también ven
  `Models.PY` o `Esquema.SQL`; no hay otro cambio (los archivos prohibidos ya se comparan en minúsculas,
  `scanner.py:41-48`). Un `PACKAGE.JSON` ajeno sigue sin abrirse (lo fija un test de caracterización).

**O3 (media, PII): los defaults de campos personales quedan en claro en `modulo.ir.json`.**
- `synthesizer.py:391-393` copia el default del origen (`_default`, `:398-414`, solo filtra tipos sin default portable y
  literales no seguros; `SAFE_DEFAULT` deja pasar `11111111-1` y `Juan Perez`). Después `tag_ir`
  (`security_tagger.py:186-213`) clasifica el campo y lo cifra (`storage = encrypted_seguro`) pero no toca `default`:
  el artefacto generado conserva el dato personal en texto claro (y, con `format: password`, también cualquier
  default de una credencial).
- Decisión: se quita en el etiquetador, después de clasificar, porque es el único punto que ve juntas las dos
  fuentes (nombre del campo y clasificación que ya traía el IR, por ejemplo la del overlay del LLM, que corre
  `tag_ir` otra vez en `overlay.py`): todo campo cuya clasificación NO sea `public` ni `internal` (`pii_identifier`,
  `pii_contact`, `pii_sensitive`, `financial`, `health`, y `credential` cuando esa clase exista) pierde `default`, con un
  aviso que nombra tabla y campo pero nunca el valor. Se usa «no es public/internal» y no `PII_CLASSES` para cubrir
  también `credential` cuando esa clase exista.
- El default de un campo cifrado sin clasificación personal (`internal` + `encrypted_seguro`) se conserva: solo se
  filtra por clasificación, como pide el hallazgo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** E1 es una validación previa (guard clause) que comparte la
  resolución de enums con el copiado (extraer `_enum_ref`, sin duplicar la regla). O1 acumula una bandera en un bucle
  que ya existe. O2 es una normalización de un valor de comparación. O3 es una regla más del etiquetador monótono que
  ya existe.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red (el `uv sync` del paso 0 es `--offline`). Prohibido
  leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill.
- No se agrega `# type: ignore`, ni `# noqa`, ni `# nosec`.
- Solo se editan las rutas permitidas de cada tarea. En particular NO se tocan `api.py`, `overlay.py`, `llm.py`,
  `sql_ddl.py`, `parsers/base.py`, el esquema `schemas/ir/*` ni nada de `generador/` o `tests/Generador/`: fuera de
  alcance de este plan.
- Los tests de aceptación se copian tal cual; no se ajustan para que pasen. Los datos de prueba son sintéticos
  (`11111111-1`, `Juan Perez`): no se reemplazan por datos reales.
- Nunca se imprime ni se escribe en un aviso el valor de un default ni de un valor de enum.
- Ningún trailer ni mención a la IA en los mensajes de commit (sin `Co-Authored-By` ni «Generated with»).

## Hooks omitidos

Ninguno.

## Reanudación r2 (arquitecto, 6-dic)

La r1 (`i141-fix-importer-py`) paró con `bloqueo.md`: el lanzador no exportaba `BASH_MAX_TIMEOUT_MS` y la serie de verdes de la Tarea 1 quedó cortada mientras esperaba cupo en `carga-segura`, con un `### VERIFICAR inicio` sin `fin`. El lanzador ya está corregido (1 h por comando). Estado heredado:
- El commit de la Tarea 1 ya existe: `a1d8e040` («fix(import): synthesize() y POST /extract-ir acotan los valores de enum expandidos…»), con `HEAD~1` igual a `0b4644e4`.
- El rojo de la Tarea 1 está en la evidencia de la r1 (`rojo=1 exit=1`, 5 fallos, como pide el plan). No se rehace: el código ya está commiteado.
- Hay dos archivos sin seguimiento: `data-py/tests/importer/test_importer_openapi_endurecimiento.py` y `data-py/tests/importer/test_importer_defaults_pii.py`. No son de confianza.

Qué hace el constructor en la r2:
1. El Paso 0 exige `HEAD` igual a `a1d8e040` (no `0b4644e4`).
2. Tarea 1: **no** repitas los pasos de test, rojo, código ni commit. Corre solo sus verdes, en el orden del plan, con el slug `i141-fix-importer-py-r2`. Si alguno falla, escribe bloqueo.md y PARA.
3. Antes del rojo de la Tarea 2 y de la Tarea 3, **sobrescribe** el archivo de test de esa tarea con el contenido exacto del plan. No vale la copia que dejó la r1.
4. Tareas 2 y 3 y la verificación final, tal como están escritas. Los conteos de commits (`0b4644e4..HEAD` = 3) siguen valiendo, porque `a1d8e040` es el primero de los tres.
5. Nunca edites ni borres la `verificacion.txt` de la r1.

## Paso 0 (antes de la Tarea 1)

0. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ejecútalo en la shell antes de cualquier
   `bash "$S/verificar.sh" …`).
1. `git log --oneline -1` y `git rev-parse HEAD`: anota ese hash en tu respuesta, es la base real de los tres commits
   (`HEAD~3` al final). Comprueba `git merge-base --is-ancestor 0b4644e4 HEAD` (debe salir con 0) y que
   `git status --porcelain --untracked-files=no` esté vacío (árbol limpio; lo untracked bajo `.superpowers/` no cuenta),
   y que `test "$(git rev-parse HEAD)" = "$(git rev-parse a1d8e040)"` (ningún commit previo); si no, bloqueo.md y PARA. La rama `fix/i141-importer-py` ya existe y está checkouteada: no hay `git switch -c`.
   `bash /home/cesar/Dev/scripts/sesion estado .` y luego
   `bash /home/cesar/Dev/scripts/sesion tomar . "i141-fix-importer-py"`.
2. `~/bin/carga-segura i141-uv -- env -C data-py uv sync --locked --offline --extra requerimientos --extra importer`
   (el CI usa el mismo `uv sync --locked`).

## Tarea 1: `synthesize()` y POST /extract-ir aplican el presupuesto de enums (E1)

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/ir_validation.py`
- `data-py/src/hefesto_data/importer/summary.py`
- `data-py/src/hefesto_data/importer/synthesizer.py`
- `data-py/tests/importer/test_importer_enums_presupuesto.py` (nuevo)

**Fase A: tests.** Crear `data-py/tests/importer/test_importer_enums_presupuesto.py` con exactamente esto:

```python
"""synthesize() y POST /importer/v1/extract-ir acotan los valores de enum expandidos.

Un resumen válido de hasta 2 MiB puede referenciar un mismo enum grande desde muchas columnas:
sin presupuesto, el sintetizador lo copia y lo normaliza una vez por columna.
"""

import json
from typing import Any

import pytest
from fastapi.testclient import TestClient
from importer_resumenes import col, resumen, tabla

from hefesto_data.errors import PipelineError
from hefesto_data.importer import synthesizer as sintetizador
from hefesto_data.importer.api import create_app
from hefesto_data.importer.synthesizer import synthesize

# Literal a propósito: el rojo falla por el comportamiento, no por un import que aún no existe.
TOPE = 100_000
TOKEN = "token-de-prueba-123"
URL = "/importer/v1/extract-ir"


def _compartido(valores: int, columnas: int) -> dict[str, Any]:
    """Un enum con `valores` valores, referenciado por tipo desde `columnas` columnas."""
    enums = {"estado": [f"v{i}" for i in range(valores)]}
    campos = [col(f"c{i}", "estado") for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos), enums=enums)


def _en_linea(valores: int, columnas: int) -> dict[str, Any]:
    """El mismo enum escrito dentro de cada columna (`enum_values`)."""
    lista = [f"v{i}" for i in range(valores)]
    campos = [col(f"c{i}", "enum", enum_values=list(lista)) for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos))


def _claves_con_mayusculas(valores: int, columnas: int) -> dict[str, Any]:
    """`Estado` (enorme) y `estado` (diminuto): el sintetizador resuelve la clave exacta primero."""
    enums = {"Estado": [f"v{i}" for i in range(valores)], "estado": ["a"]}
    campos = [col(f"c{i}", "Estado") for i in range(columnas)]
    return resumen(tabla("cosas", col("id", "int", primary=True), *campos), enums=enums)


@pytest.mark.parametrize(
    "construir",
    [_compartido, _en_linea, _claves_con_mayusculas],
    ids=["compartido", "en_linea", "claves_con_mayusculas"],
)
def test_synthesize_rechaza_un_enum_amplificado_antes_de_copiarlo(
    construir: Any, monkeypatch: pytest.MonkeyPatch
) -> None:
    def no_debe_llamarse(*args: Any, **kwargs: Any) -> Any:
        raise AssertionError("el presupuesto tenía que cortar antes de copiar o sintetizar")

    # Ni se construye el sintetizador ni se copia o normaliza un solo enum antes de rechazar.
    monkeypatch.setattr(sintetizador, "_Synth", no_debe_llamarse)
    monkeypatch.setattr(sintetizador, "_enum_values", no_debe_llamarse)
    monkeypatch.setattr(sintetizador, "enum_value", no_debe_llamarse)
    with pytest.raises(PipelineError) as error:
        synthesize(construir(300, 800), slug="cosas")
    assert error.value.code == "resumen_excesivo"
    assert str(TOPE) in error.value.message
    assert "v1" not in error.value.message


def test_synthesize_acepta_el_tope_exacto_y_rechaza_un_valor_mas() -> None:
    ir, _ = synthesize(_compartido(100, 1000), slug="cosas")  # 100 000 = el tope
    assert len([c for c in ir["entities"][0]["fields"] if c["type"] == "enum"]) == 1000
    with pytest.raises(PipelineError) as error:
        synthesize(_compartido(100, 1000) | {"enums": {"estado": ["a"] * 101}}, slug="cosas")
    assert error.value.code == "resumen_excesivo"


def _cliente(monkeypatch: pytest.MonkeyPatch) -> TestClient:
    monkeypatch.setenv("HEFESTO_IMPORTER_TOKEN", TOKEN)
    monkeypatch.delenv("HEFESTO_IMPORTER_LLM", raising=False)
    return TestClient(create_app())


def test_extract_ir_responde_422_ante_un_enum_amplificado(monkeypatch: pytest.MonkeyPatch) -> None:
    valores = [f"v{i}" for i in range(300)]
    cuerpo = {"resumen": _compartido(300, 800), "slug": "cosas"}
    assert len(json.dumps(cuerpo)) < 2 * 1024 * 1024
    respuesta = _cliente(monkeypatch).post(
        URL, json=cuerpo, headers={"Authorization": f"Bearer {TOKEN}"}
    )
    assert respuesta.status_code == 422
    assert respuesta.json()["error"]["code"] == "resumen_excesivo"
    assert not [v for v in valores if v in respuesta.text]  # ningún valor del enum


def test_extract_ir_acepta_el_enum_compartido_dentro_del_presupuesto(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    respuesta = _cliente(monkeypatch).post(
        URL,
        json={"resumen": _compartido(5, 20), "slug": "cosas"},
        headers={"Authorization": f"Bearer {TOKEN}"},
    )
    assert respuesta.status_code == 200, respuesta.text
```

**Rojo (lo corre el script después de la fase A, antes de la fase B):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_presupuesto.py'`

(Medido el 6-dic: el archivo se recolecta (el test no importa la constante nueva) y sobre el código actual fallan 5
tests —los 3 de rechazo con `AssertionError` del `monkeypatch`, el del tope exacto con `DID NOT RAISE` al pasar de
100.000, y el HTTP, que responde 200 en vez de 422—; el de aceptación dentro del presupuesto pasa y queda como
caracterización.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y PARA):

B1. En `data-py/src/hefesto_data/importer/ir_validation.py`:

Antes (debe aparecer literal, una sola vez):

```python
SUMMARY_SCHEMA = "resumen-estructural-v1.schema.json"
```

Después:

```python
SUMMARY_SCHEMA = "resumen-estructural-v1.schema.json"
# Valores de enum que un resumen puede expandir (una vez por columna que los referencia).
MAX_ENUM_VALUES_TOTAL = 100_000
```

B2. En `data-py/src/hefesto_data/importer/summary.py`:

Antes (debe aparecer literal, una sola vez):

```python
from hefesto_data.importer.ir_validation import declared_names, safe_pointer
```

Después:

```python
from hefesto_data.importer.ir_validation import (
    MAX_ENUM_VALUES_TOTAL,
    declared_names,
    safe_pointer,
)
```

B3. En `data-py/src/hefesto_data/importer/summary.py`:

Antes (debe aparecer literal, una sola vez):

```python
SCHEMA_FILE = "resumen-estructural-v1.schema.json"
MAX_ENUM_VALUES_TOTAL = 100_000
```

Después:

```python
SCHEMA_FILE = "resumen-estructural-v1.schema.json"
```

B4. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
from hefesto_data.importer.ir_validation import (
    SUMMARY_SCHEMA,
```

Después:

```python
from hefesto_data.importer.ir_validation import (
    MAX_ENUM_VALUES_TOTAL,
    SUMMARY_SCHEMA,
```

B5. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
def _enum_values(column: dict[str, Any], enums: dict[str, list[str]]) -> list[str] | None:
    raw = column["enum_values"]
    if raw is None:
        raw = enums.get(column["raw_type"]) or enums.get(column["raw_type"].lower())
    return None if raw is None else list(raw)
```

Después:

```python
def _enum_ref(column: dict[str, Any], enums: dict[str, list[str]]) -> list[str] | None:
    """Valores de enum de la columna sin copiarlos: clave exacta del tipo y luego en minúscula."""
    raw: list[str] | None = column["enum_values"]
    if raw is None:
        raw = enums.get(column["raw_type"]) or enums.get(column["raw_type"].lower())
    return raw


def _enum_values(column: dict[str, Any], enums: dict[str, list[str]]) -> list[str] | None:
    raw = _enum_ref(column, enums)
    return None if raw is None else list(raw)


def check_enum_budget(resumen: dict[str, Any]) -> None:
    """Valores de enum que se copiarán, contando una vez por columna que los referencia.

    Un enum grande usado por muchas columnas es cuadrático: se cuenta con la misma resolución
    que `_enum_values` y antes de copiar nada.
    """
    total = 0
    for table in resumen["tables"]:
        for column in table["columns"]:
            raw = _enum_ref(column, resumen["enums"])
            total += 0 if raw is None else len(raw)
            if total > MAX_ENUM_VALUES_TOTAL:
                raise PipelineError(
                    "resumen_excesivo",
                    f"el resumen expande más de {MAX_ENUM_VALUES_TOTAL} valores de enum",
                )
```

B6. En `data-py/src/hefesto_data/importer/synthesizer.py`:

Antes (debe aparecer literal, una sola vez):

```python
            "resumen_invalido", "el resumen estructural no cumple su esquema", errors
        )
    if SLUG.fullmatch(slug) is None:
```

Después:

```python
            "resumen_invalido", "el resumen estructural no cumple su esquema", errors
        )
    check_enum_budget(resumen)
    if SLUG.fullmatch(slug) is None:
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_enums_presupuesto.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): synthesize() y POST /extract-ir acotan los valores de enum expandidos antes de copiarlos (422 resumen_excesivo)" --only -- data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_presupuesto.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_presupuesto.py tests/importer/test_importer_endurecimiento_enums.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_api.py tests/importer/test_importer_summary.py tests/importer/test_cli_import_ir.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_presupuesto.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 1 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- `synthesize()` rechaza con `PipelineError` código `resumen_excesivo` un resumen que referencie, sumando por columna,
  más de 100.000 valores de enum (por tipo compartido, en línea, o con claves que solo difieren en mayúsculas), sin
  copiar ninguna lista antes de rechazar; exactamente 100.000 se acepta.
- `POST /importer/v1/extract-ir` responde 422 con `error.code == "resumen_excesivo"` y sin ningún valor del enum en la
  respuesta; un resumen normal sigue dando 200.
- El rechazo ocurre antes de construir el sintetizador o copiar un enum (test con `monkeypatch`). La respuesta HTTP no
  trae ningún valor del enum. El mensaje de rechazo nombra el tope, no los valores. `tests/importer` completo (incluido el test sin el extra
  `jsonschema`) sigue en verde y `scan()` conserva su propio presupuesto.

## Tarea 2: OpenAPI conserva `nullable` junto a un `$ref` y el scanner abre extensiones en mayúsculas (O1 + O2)

Se agrupan: los dos son del parser/scanner de OpenAPI, de dos líneas cada uno, y comparten el archivo de tests.

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/parsers/openapi.py`
- `data-py/src/hefesto_data/importer/scanner.py`
- `data-py/tests/importer/test_importer_openapi_endurecimiento.py` (nuevo)

**Fase A: tests.** Crear `data-py/tests/importer/test_importer_openapi_endurecimiento.py` con exactamente esto:

```python
"""OpenAPI: `nullable` junto a un `$ref` y nombres de archivo con mayúsculas."""

import json
from pathlib import Path, PurePosixPath
from typing import Any

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.importer.parsers.openapi import OPENAPI
from hefesto_data.importer.scanner import scan

ID = {"type": "string", "format": "uuid"}
REF = "#/components/schemas/"
SPEC = json.dumps(
    {
        "openapi": "3.0.3",
        "components": {
            "schemas": {
                "Nota": {
                    "type": "object",
                    "properties": {"id": {"type": "integer"}, "texto": {"type": "string"}},
                }
            }
        },
    }
)


def _parse(schemas: dict[str, Any]) -> dict[str, dict[str, Any]]:
    texto = json.dumps({"openapi": "3.0.3", "components": {"schemas": schemas}})
    resultado = OPENAPI.parse(PurePosixPath("openapi.json"), texto)
    return {t["name"]: {c["name"]: c for c in t["columns"]} for t in resultado.tables}


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_junto_a_un_ref_a_un_escalar_se_conserva(bandera: str) -> None:
    columnas = _parse(
        {
            "Estado": {"type": "string", "maxLength": 20},
            "Cosa": {
                "type": "object",
                "required": ["id", "estado", "otro"],
                "properties": {
                    "id": ID,
                    "estado": {"$ref": REF + "Estado", bandera: True},
                    "otro": {"$ref": REF + "Estado"},
                },
            },
        }
    )["Cosa"]
    assert columnas["estado"]["nullable"] is True
    assert columnas["estado"]["length"] == 20
    assert columnas["otro"]["nullable"] is False  # sin la bandera, requerido sigue siendo NOT NULL


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_junto_a_un_ref_a_una_tabla_hace_nullable_la_fk(bandera: str) -> None:
    columnas = _parse(
        {
            "Dueno": {"type": "object", "properties": {"id": ID}},
            "Cosa": {
                "type": "object",
                "required": ["id", "dueno", "tutor"],
                "properties": {
                    "id": ID,
                    "dueno": {"$ref": REF + "Dueno", bandera: True},
                    "tutor": {"$ref": REF + "Dueno"},
                },
            },
        }
    )["Cosa"]
    assert columnas["dueno_id"]["nullable"] is True
    assert columnas["tutor_id"]["nullable"] is False


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_en_un_eslabon_de_una_cadena_de_refs_se_acumula(bandera: str) -> None:
    columnas = _parse(
        {
            "Final": {"type": "string"},
            "Medio": {"$ref": REF + "Final", bandera: True},
            "Cosa": {
                "type": "object",
                "required": ["id", "campo"],
                "properties": {"id": ID, "campo": {"$ref": REF + "Medio"}},
            },
        }
    )["Cosa"]
    assert columnas["campo"]["nullable"] is True


@pytest.mark.parametrize("bandera", ["nullable", "x-nullable"])
def test_nullable_junto_a_un_allof_con_un_ref_se_conserva(bandera: str) -> None:
    columnas = _parse(
        {
            "Estado": {"type": "string"},
            "Cosa": {
                "type": "object",
                "required": ["id", "estado"],
                "properties": {
                    "id": ID,
                    "estado": {"allOf": [{"$ref": REF + "Estado"}], bandera: True},
                },
            },
        }
    )["Cosa"]
    assert columnas["estado"]["nullable"] is True


@pytest.mark.parametrize(
    "nombre", ["OpenAPI.YAML", "OPENAPI.JSON", "Swagger.Yml", "api/OpenApi.Json"]
)
def test_el_scanner_abre_un_openapi_con_extension_en_mayusculas(
    tmp_path: Path, nombre: str
) -> None:
    ruta = tmp_path / nombre
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text(SPEC, encoding="utf-8")
    resumen = scan(tmp_path)
    assert resumen["source_stack"] == "openapi"
    assert [t["name"] for t in resumen["tables"]] == ["Nota"]


def test_un_json_ajeno_con_extension_en_mayusculas_sigue_sin_abrirse(tmp_path: Path) -> None:
    (tmp_path / "PACKAGE.JSON").write_text(SPEC, encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        scan(tmp_path)
    assert error.value.code == "sin_esquemas"
```

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_openapi_endurecimiento.py'`

(Medido el 6-dic: sobre el código actual fallan 11 tests —7 de `nullable` (la cadena y el `allOf` con `x-nullable` incluidos), 4 de
extensión en mayúsculas—; el de `PACKAGE.JSON` y el de `allOf` con `nullable` pasan y quedan como caracterización: el
arreglo no debe abrir JSON ajenos ni cambiar el `nullable` de un compositor.)

**Fase B: código.** Aplicar exactamente estas ediciones (si algún bloque «antes» no aparece literal, `bloqueo.md` y PARA):

B1. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
            if "$ref" in schema:
                name = self._target(schema["$ref"])
```

Después:

```python
            if "$ref" in schema:
                # `nullable` / `x-nullable` junto al `$ref` se acumula antes de seguirlo.
                nullable = (
                    nullable or schema.get("nullable") is True or schema.get("x-nullable") is True
                )
                name = self._target(schema["$ref"])
```

B2. En `data-py/src/hefesto_data/importer/scanner.py`:

Antes (debe aparecer literal, una sola vez):

```python
        sufijo = PurePosixPath(entry.name).suffix
```

Después:

```python
        sufijo = PurePosixPath(entry.name).suffix.lower()
```

B3. En `data-py/src/hefesto_data/importer/parsers/openapi.py`:

Antes (debe aparecer literal, una sola vez):

```python
            nullable = nullable or schema.get("nullable") is True
```

Después:

```python
            nullable = (
                nullable or schema.get("nullable") is True or schema.get("x-nullable") is True
            )
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_openapi_endurecimiento.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): un nullable junto a un ref de OpenAPI se conserva y el scanner abre OpenAPI.YAML y demás extensiones en mayúsculas" --only -- data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/tests/importer/test_importer_openapi_endurecimiento.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_openapi_endurecimiento.py tests/importer/test_importer_openapi.py tests/importer/test_importer_openapi_carga.py tests/importer/test_importer_openapi_seguridad.py tests/importer/test_importer_scanner_openapi.py tests/importer/test_importer_scanner.py tests/importer/test_importer_endurecimiento_scanner.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/tests/importer/test_importer_openapi_endurecimiento.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 2 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- `{"$ref": …, "nullable": true}` y `{"$ref": …, "x-nullable": true}` producen una columna nullable (escalar) o una FK
  `<prop>_id` nullable (tabla), también cuando la bandera está en un eslabón intermedio de la cadena de `$ref` o junto
  a un `allOf` con un `$ref` (`nullable` y `x-nullable`); sin la bandera, una propiedad requerida sigue siendo NOT NULL.
- `OpenAPI.YAML`, `OPENAPI.JSON`, `Swagger.Yml` y `api/OpenApi.Json` se leen y dan `source_stack == "openapi"`; un
  `PACKAGE.JSON` con contenido OpenAPI sigue sin abrirse (`sin_esquemas`).
- Los dorados (`tests/importer/esperados`, fixture `openapi` incluido) no cambian.

## Tarea 3: el etiquetador quita el default de los campos personales, financieros, de salud o credenciales (O3)

**Rutas permitidas (y solo estas):**
- `data-py/src/hefesto_data/importer/security_tagger.py`
- `data-py/tests/importer/test_importer_defaults_pii.py` (nuevo)

**Fase A: tests.** Crear `data-py/tests/importer/test_importer_defaults_pii.py` con exactamente esto:

```python
"""Un default de un campo personal no se escribe en `modulo.ir.json`."""

import json
from typing import Any

import pytest
from importer_resumenes import col, resumen, tabla

from hefesto_data.importer.ir_validation import ir_errors
from hefesto_data.importer.security_tagger import tag_ir
from hefesto_data.importer.synthesizer import synthesize

PUBLICO = {
    "classification": "public",
    "storage": "plain",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "not_applicable",
}


def _campos(ir: dict[str, Any]) -> dict[str, dict[str, Any]]:
    return {f["name"]: f for f in ir["entities"][0]["fields"]}


def test_el_sintetizador_no_deja_defaults_de_campos_personales_en_el_ir() -> None:
    entrada = resumen(
        tabla(
            "tutores",
            col("id", "uuid", primary=True),
            col("rut", "varchar", default="11111111-1"),
            col("nombre", "varchar", default="Juan Perez"),
            col("sueldo", "int", default=1000),
            col("diagnostico", "text", default="Sin diagnostico"),
            col("estado", "varchar", default="activo"),
            col("cupos", "int", default=3),
        )
    )
    ir, avisos = synthesize(entrada, slug="tutores")
    campos = _campos(ir)
    for nombre in ("rut", "nombre", "sueldo", "diagnostico"):
        assert "default" not in campos[nombre], nombre
        assert campos[nombre]["security"]["classification"] != "public", nombre
    assert campos["estado"]["default"] == "activo"
    assert campos["cupos"]["default"] == 3
    texto = json.dumps(ir, ensure_ascii=False)
    assert "11111111-1" not in texto
    assert "Juan Perez" not in texto
    quitados = [a for a in avisos if "se quitó el default" in a]
    assert sorted(quitados) == [
        "tutores.diagnostico: se quitó el default de un campo health",
        "tutores.nombre: se quitó el default de un campo pii_identifier",
        "tutores.rut: se quitó el default de un campo pii_identifier",
        "tutores.sueldo: se quitó el default de un campo financial",
    ]
    assert not [a for a in avisos if "11111111-1" in a or "Juan Perez" in a]


def _ir(*campos: dict[str, Any]) -> dict[str, Any]:
    return {
        "ir_version": "1",
        "module": {
            "slug": "prueba",
            "name": "Prueba",
            "version": "1.0.0",
            "source_stack": "sql",
            "requires_presets": [],
            "multi_tenant_key": None,
        },
        "entities": [
            {
                "name": "Cosa",
                "table": "cosas",
                "soft_deletes": False,
                "auditable": True,
                "rls_isolated": False,
                "expose_headless": False,
                "fields": [
                    {
                        "name": "id",
                        "type": "bigint",
                        "nullable": False,
                        "primary": True,
                        "security": dict(PUBLICO),
                    },
                    *campos,
                ],
                "relations": [],
                "state_machine": None,
            }
        ],
        "business_rules": [],
    }


def _campo(nombre: str, tipo: str = "string", **extra: Any) -> dict[str, Any]:
    return {"name": nombre, "type": tipo, "nullable": True, "security": dict(PUBLICO), **extra}


def test_tag_ir_quita_el_default_de_un_campo_clasificado_por_nombre() -> None:
    ir = _ir(_campo("rut", default="11111111-1"), _campo("nota", default="hola"))
    etiquetado, avisos = tag_ir(ir)
    campos = _campos(etiquetado)
    assert [a for a in avisos if "se quitó el default" in a] == [
        "cosas.rut: se quitó el default de un campo pii_identifier"
    ]
    assert "default" not in campos["rut"]
    assert campos["nota"]["default"] == "hola"
    assert ir["entities"][0]["fields"][1]["default"] == "11111111-1"  # no muta la entrada
    assert not [a for a in avisos if "11111111-1" in a]
    assert ir_errors(etiquetado) == []
    otra_vez, avisos2 = tag_ir(etiquetado)  # el overlay vuelve a etiquetar un IR ya etiquetado
    assert otra_vez == etiquetado
    assert not [a for a in avisos2 if "se quitó el default" in a]


@pytest.mark.parametrize("almacenamiento", ["encrypted_seguro", "plain"])
@pytest.mark.parametrize(
    "clase", ["pii_identifier", "pii_contact", "pii_sensitive", "financial", "health"]
)
def test_tag_ir_quita_el_default_de_un_campo_ya_clasificado_aunque_el_nombre_no_lo_diga(
    clase: str, almacenamiento: str
) -> None:
    # `plain` es una combinación inconsistente que el IR de entrada puede traer: se quita igual.
    seguridad = {
        "classification": clase,
        "storage": almacenamiento,
        "searchable_hash": False,
        "arcop_exportable": True,
        "arcop_erasable": "purge",
    }
    etiquetado, avisos = tag_ir(_ir(_campo("xyz", security=seguridad, default="secreto-sintetico")))
    assert [a for a in avisos if "se quitó el default" in a] == [
        f"cosas.xyz: se quitó el default de un campo {clase}"
    ]
    assert "default" not in _campos(etiquetado)["xyz"]
    assert "secreto-sintetico" not in json.dumps(etiquetado)
    assert not [a for a in avisos if "secreto-sintetico" in a]


def test_tag_ir_deja_el_default_de_un_campo_publico_o_interno() -> None:
    interno = {**PUBLICO, "classification": "internal"}
    etiquetado, avisos = tag_ir(
        _ir(_campo("canal", default="web"), _campo("codigo", security=interno, default="a1"))
    )
    campos = _campos(etiquetado)
    assert (campos["canal"]["default"], campos["codigo"]["default"]) == ("web", "a1")
    assert not [a for a in avisos if "se quitó el default" in a]
```

**Rojo:**
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_defaults_pii.py'`

(Medido el 4-dic: fallan 12 tests —el del sintetizador, el de `tag_ir` por nombre y los 10 de clase ya
clasificada, cifrada y `plain`—; el de campo público/interno pasa y queda como caracterización: no se quitan defaults de datos no
personales.)

**Fase B: código.** Aplicar exactamente esta edición (si el bloque «antes» no aparece literal, `bloqueo.md` y PARA; es
estable en develop `0b4644e4`):

B1. En `data-py/src/hefesto_data/importer/security_tagger.py`:

Antes (debe aparecer literal, una sola vez):

```python
            if field["security"]["storage"] != "encrypted_seguro":
                continue
```

Después:

```python
            classification = field["security"]["classification"]
            # Fuera de `public`/`internal` un default es un dato real: no se escribe en el IR.
            if "default" in field and classification not in ("public", "internal"):
                del field["default"]
                warnings.append(
                    f"{entity['table']}.{field['name']}: se quitó el default de un campo "
                    f"{classification}"
                )
            if field["security"]["storage"] != "encrypted_seguro":
                continue
```

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_defaults_pii.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): el etiquetador quita el default de los campos clasificados como datos personales, financieros, de salud o credenciales" --only -- data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_defaults_pii.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_defaults_pii.py tests/importer/test_importer_security_tagger.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_overlay.py tests/importer/test_importer_scanner_openapi.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_defaults_pii.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 3 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- Con `rut.default = "11111111-1"` y `nombre.default = "Juan Perez"` (datos sintéticos) el IR de `synthesize()` no trae
  `default` en esos campos ni esas cadenas en ningún lugar del JSON serializado; tampoco en `sueldo` (financiero) ni
  `diagnostico` (salud). Un default de un campo público (`estado = "activo"`, `cupos = 3`) se conserva.
- `tag_ir` quita el default de todo campo clasificado fuera de `public`/`internal` aunque el nombre no lo delate (las
  cinco clases personales, con almacenamiento cifrado y también `plain`), no muta la entrada y es idempotente; el aviso nombra `tabla.campo` y la clase, nunca el
  valor.
- El IR resultante sigue pasando `ir_errors` y los dorados no cambian.

## Verificación final (después de las tres tareas)

- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final 'universal-pattern-detector --with-semgrep .'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final '! git log --format=%B 0b4644e4..HEAD | grep -iE "co-authored-by|generated with"'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final 'test "$(git rev-list --count 0b4644e4..HEAD)" = 3 && test "$(git rev-parse HEAD~3)" = "$(git rev-parse 0b4644e4)" && test "$(git log --format=%s -1 HEAD~2)" = "fix(import): synthesize() y POST /extract-ir acotan los valores de enum expandidos antes de copiarlos (422 resumen_excesivo)" && test "$(git log --format=%s -1 HEAD~1)" = "fix(import): un nullable junto a un ref de OpenAPI se conserva y el scanner abre OpenAPI.YAML y demás extensiones en mayúsculas" && test "$(git log --format=%s -1 HEAD)" = "fix(import): el etiquetador quita el default de los campos clasificados como datos personales, financieros, de salud o credenciales"'`
- `bash "$S/verificar.sh" i141-fix-importer-py-r2 final 'test "$(git diff --name-only 0b4644e4 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/src/hefesto_data/importer/security_tagger.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_defaults_pii.py data-py/tests/importer/test_importer_enums_presupuesto.py data-py/tests/importer/test_importer_openapi_endurecimiento.py "'`

Si un verde falla, se corrige dentro de las rutas permitidas de esa tarea y se ENMIENDA el commit de esa tarea
(`git -c core.fsmonitor=false commit --amend --no-edit --only -- <las rutas de la tarea>`, solo mientras ese commit sea
HEAD y no esté publicado; nunca `reset`), de modo que al final haya exactamente tres commits. Si el commit con el fallo
ya no es HEAD, bloqueo.md y PARA. Después se repite su verde y la verificación final. Al terminar,
`bash /home/cesar/Dev/scripts/sesion soltar .`.

**Criterios de aceptación globales**
- Exactamente tres commits (uno por tarea) sobre la base `0b4644e4` (`HEAD~3` al final, comprobado con `rev-list 0b4644e4..HEAD`), con los asuntos
  y la unión de rutas fijados por las dos últimas verificaciones finales, y cada uno con exactamente las rutas de su
  tarea (verde de rutas de cada tarea).
- `verificacion.txt` tiene los 3 rojos con `exit` distinto de 0 y todos los verdes, de tarea y `final`, con `exit=0`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen con 0 (salida 1 = hallazgo alto, se
  corrige). No prueban ausencia de vulnerabilidades: son escáneres estáticos sobre el diff.

## Final remoto (lo corre el arquitecto después del push de `fix/i141-importer-py` y del PR a develop)

`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh i141-fix-importer-py-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'`
tiene que salir con 0.

## Fuera de alcance

- **E2** (`validate_resumen()` y `dumps_resumen()` aceptan números no finitos, `summary.py:130-` y `:149-`) y **O4** (el test
  «ajenos ni se abren ni cuentan» no prueba el límite de archivos, `test_importer_scanner_openapi.py:148`): son de
  severidad baja y van al carril de bajos.
- Cambiar `api.py` (el 422 sale del mapeo de `PipelineError` que ya existe), `overlay.py`, el esquema del resumen
  (añadir `maxItems` es un cambio de contrato) o el límite de 2 MiB.
- Reemplazar el presupuesto del escáner (`_presupuesto_enums` en `summary.py`) por la cuenta nueva: se queda como está
  (mismo tope, otra resolución de claves, probada con su propio test en `test_importer_endurecimiento_enums.py`).
- Quitar defaults de campos `internal` cifrados, o redactar (en vez de quitar) los defaults personales.
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica para sellar

Crítica de Opus sobre el plan re-anclado (`critica-plan.md`, veredicto `CRITICA: OBJECIONES`); las cinco incorporadas:
- 1 (conteo de commits vacuo): la verificación final usa `rev-list --count 0b4644e4..HEAD`, exige `HEAD~3` igual a `0b4644e4` y el `git diff --name-only` parte de `0b4644e4`.
- 2 (idempotencia de `tag_ir`): el test «por nombre» vuelve a etiquetar el resultado y exige igualdad y cero avisos; no cambia el conteo de rojos (12).
- 3 (`x-nullable` con compositor): B3 en `openapi.py:242` y test `allOf` con ambas banderas; el rojo pasa de 9 a 10 (el `allOf` con `nullable` pasa hoy).
- 4 (atribución a la IA): verificación final `! git log … | grep -iE "co-authored-by|generated with"` y prohibición del constructor.
- 5 (commits previos): el Paso 0 exige `HEAD` igual a `0b4644e4`, si no `bloqueo.md` y PARA.
- Copilot-2 (copilot2.sh, cuenta cbuguenom3lla), 3 objeciones incorporadas:
  - 1 (rojo de E1 por un import): el test usa `TOPE = 100_000` literal y ya no importa `MAX_ENUM_VALUES_TOTAL`; el archivo se recolecta y el rojo son 5 fallos de comportamiento (la aceptación dentro del presupuesto pasa).
  - 2 (aviso sin clase): los tests de `defaults_pii` comparan el aviso completo `tabla.campo: se quitó el default de un campo <clase>` (`pii_identifier`, `financial`, `health` y las cinco clases parametrizadas) y que no lleve el valor; el conteo de rojos sigue en 12.
  - 3 (cadena de `$ref` solo con `nullable`): la prueba de cadena se parametriza con `nullable` y `x-nullable`; el rojo de OpenAPI pasa de 10 a 11.

PLAN_LISTO
