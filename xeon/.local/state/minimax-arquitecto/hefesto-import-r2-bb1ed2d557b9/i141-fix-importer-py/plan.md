# Plan `i141-fix-importer-py`: cuatro hallazgos del importador Python (data-py) de la revisión de Codex sobre el PR #141

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2` (PR #141), base del sellado `884a65ec`
(con los commits de `i141-fix-arcop` encima, HEAD `540ee348` al escribirlo; ninguno toca `data-py`, comprobado con
`git diff --name-only 884a65ec HEAD`).
**Zona sensible** (hallazgo de PII en `modulo.ir.json` y DoS de la API autenticada). Constructor: Codex en opción B
(solo edita las rutas permitidas de cada tarea; un script determinista corre los `verificar.sh` literales en el orden
del plan y commitea). Revisa Opus (otra casa confirma). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos corren desde la raíz del worktree.

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

Informes de origen: `~/Dev/reports/personal/hefesto-141-revision-otra-casa/import-endurecimiento.md` (ítem 1, E1) e
`import-openapi.md` (ítems 1 a 3: O1, O2, O3).

## Secuencia y dependencias (arquitecto, 4-dic)

Este plan va SÉPTIMO: `i141-fix-arcop` → `i141-fix-medios` → `i141-fix-credenciales` → `i141-fix-emisores-datos` →
`i141-fix-stepup-mfa` → `i141-fix-llm-privacidad` → **`i141-fix-importer-py`** (séptimo) → `i141-fix-module-add-atomico` (octavo).
- Todo el trabajo es Python (`data-py`). Los planes anteriores que tocan los mismos archivos son `medios`
  (`ir_validation.py`, la gramática de expresiones) y `credenciales` (`security_tagger.py`, `synthesizer.py`,
  `parsers/openapi.py`); `llm-privacidad` declara que no cambia `synthesizer.py` ni `summary.py`.
- Cada bloque «antes» de este plan se eligió para ser estable frente a esos planes. Comprobado el 4-dic aplicando
  literalmente los hunks de `security_tagger.py`, `synthesizer.py`, `parsers/openapi.py` y los dos tests de
  `i141-fix-credenciales` (Tarea 2) sobre `HEAD` y después las ediciones de este plan: los bloques «antes» aparecen
  una vez cada uno y los tests nuevos y `tests/importer` salen en verde (salvo `test_monotonia_*`, que dependen del
  enum `credential` del esquema que agrega la Tarea 1 de credenciales, no de este plan).
- `T3` (la B1 de `security_tagger.py`) no depende de que credenciales esté aplicado, pero convive con él: el
  `_credential_shape` de credenciales ya quita el `default` de una credencial; esta tarea cubre el resto de las clases.
- Si un bloque «antes» no aparece literal en el archivo (porque otro plan lo cambió), escribe `bloqueo.md` con el
  archivo y el bloque, y PARA.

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
- O3, credenciales: este plan no agrega un test específico de `credential`, a propósito. Con `i141-fix-credenciales`
  puesto debajo, `_credential_shape` ya quita `default` a todo campo `credential`, así que el comportamiento está
  cubierto por el test de ese plan (`test_importer_credenciales.py`) y es **caracterización**: la B1 de esta tarea no
  puede regresionar nada de las credenciales (solo agrega una condición posterior). Un test que use `credential`
  tampoco podría correr en la verificación sobre `HEAD` sin credenciales (la clase aún no existe en `RANK` ni en el
  esquema).
- Secuencia: este plan es el SÉPTIMO y `i141-fix-module-add-atomico` el OCTAVO (corregida también la línea de secuencia
  de ese plan). El Paso 0 comprueba ahora que los asuntos exactos de los commits de los seis predecesores estén en
  `git log` y que el árbol esté limpio en las rutas de código.
- Referencia corregida: la lógica de archivos prohibidos está en `scanner.py:41-48`.
- `$S`: la asignación ejecutable va al principio de la sección de comandos y en el Paso 0.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

Todo lo que sigue lo verifiqué el 4-dic sobre `HEAD` `540ee348`, en una copia aparte (`git worktree add --detach`, `data-py`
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
- `parsers/openapi.py:221-247` (`_resolve`): en la rama `"$ref" in schema` (`:229`) solo se mira `schema["$ref"]`; el
  `nullable` del propio objeto que lleva el `$ref` nunca se lee (la acumulación existe solo para los compositores,
  `:249-259`, y para el destino, `_scalar`). `{"$ref": "#/components/schemas/Estado", "nullable": true}` sale como
  columna NOT NULL si es requerida, y para un `$ref` a otra tabla (`_TableRef(name, nullable)`, `:231-232`) la FK
  `<prop>_id` sale NOT NULL. La API acepta `null`; la migración generada lo rechaza.
- Arreglo: acumular `nullable`/`x-nullable` del objeto antes de resolver el `$ref`, en cada eslabón de la cadena
  (un `$ref` que apunta a un esquema que a su vez es `{"$ref", "nullable"}` también cuenta). Un `$ref` sin la bandera
  no cambia.

**O2 (media): el scanner no abre `OpenAPI.YAML`.**
- `scanner.py:101-104`: `sufijo = PurePosixPath(entry.name).suffix` se compara con `extensiones` y con `p.extensions`
  (minúsculas). El parser de OpenAPI ya acepta el nombre sin distinguir mayúsculas (`openapi.py:45`,
  `re.IGNORECASE`; `_load` usa `rel.suffix.lower()`, `:130`), pero el scanner nunca llega a ofrecérselo: el origen
  termina en `sin_esquemas`. Arreglo: `.suffix.lower()`. Efecto colateral aceptado: los demás parsers también ven
  `Models.PY` o `Esquema.SQL`; no hay otro cambio (los archivos prohibidos ya se comparan en minúsculas,
  `scanner.py:41-48`). Un `PACKAGE.JSON` ajeno sigue sin abrirse (lo fija un test de caracterización).

**O3 (media, PII): los defaults de campos personales quedan en claro en `modulo.ir.json`.**
- `synthesizer.py:391-393` copia el default del origen (`_default`, `:397-410`, solo filtra tipos sin default portable y
  literales no seguros; `SAFE_DEFAULT` deja pasar `11111111-1` y `Juan Perez`). Después `tag_ir`
  (`security_tagger.py:186-213`) clasifica el campo y lo cifra (`storage = encrypted_seguro`) pero no toca `default`:
  el artefacto generado conserva el dato personal en texto claro (y, con `format: password`, también cualquier
  default de una credencial).
- Decisión: se quita en el etiquetador, después de clasificar, porque es el único punto que ve juntas las dos
  fuentes (nombre del campo y clasificación que ya traía el IR, por ejemplo la del overlay del LLM, que corre
  `tag_ir` otra vez en `overlay.py`): todo campo cuya clasificación NO sea `public` ni `internal` (`pii_identifier`,
  `pii_contact`, `pii_sensitive`, `financial`, `health`, y `credential` cuando esa clase exista) pierde `default`, con un
  aviso que nombra tabla y campo pero nunca el valor. No se usa `PII_CLASSES` porque `i141-fix-credenciales` agrega
  `credential` con un rango propio y la condición «no es public/internal» cubre las dos situaciones sin depender de él.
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
  `sql_ddl.py`, `parsers/base.py`, el esquema `schemas/ir/*` ni nada de `generador/` o `tests/Generador/`: otros planes
  de la serie trabajan ahí.
- Los tests de aceptación se copian tal cual; no se ajustan para que pasen. Los datos de prueba son sintéticos
  (`11111111-1`, `Juan Perez`): no se reemplazan por datos reales.
- Nunca se imprime ni se escribe en un aviso el valor de un default ni de un valor de enum.

## Hooks omitidos

Ninguno.

## Paso 0 (antes de la Tarea 1)

0. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ejecútalo en la shell antes de cualquier
   `bash "$S/verificar.sh" …`).
1. `git log --oneline -1` y `git rev-parse HEAD`: anota ese hash en tu respuesta, es la base real de los tres commits
   (`HEAD~3` al final). Los predecesores tienen que estar COMMITEADOS: corre este bucle; si imprime alguna línea
   `FALTA`, escribe bloqueo.md con esas líneas y PARA.

```bash
git log --format=%s 884a65ec..HEAD > /tmp/claude-1000/i141-fix-importer-py-asuntos.txt
while IFS= read -r asunto; do
  grep -qxF -- "$asunto" /tmp/claude-1000/i141-fix-importer-py-asuntos.txt || echo "FALTA: $asunto"
done <<'ASUNTOS'
fix(importador): module verify valida arcop del manifiesto contra el esquema (forma, nombres, tipos y enum)
fix(importador): module verify exige que arcop del manifiesto coincida con el derivado del IR, porque no lo cubre ningún hash
fix(import): la validación de fórmulas del IR exige la gramática y la aridad de CompiladorDeRegla, en Python y en ValidadorIr
fix(import): un INSERT/UPDATE con literales que sqlglot no entiende ya no impide leer el DDL válido del .sql; un literal de datos sin cerrar falla sin fabricar tablas
fix(import): una entidad con nombre reservado de PHP (Class, List, Match…) o una entidad o un campo con nombre reservado de Python (None, from, class, lambda…) se rechaza al emitir en vez de generar código que no compila o pierde el campo
feat(import): clase credential en el contrato del IR (cifrada, opcional, sin hash de búsqueda, nunca exportable ni expuesta en headless), con su regla en ValidadorIr y en el corpus
fix(import): el etiquetador clasifica contraseñas, tokens, claves y secretos como credential y endurece la que llegue debilitada (cifrada, opcional, sin default, fuera de headless), también por format: password
fix(import): el recurso Filament emitido nunca muestra ni edita una credencial, y tests que fijan su exclusión de FastAPI y su forma en la migración y el TypeSpec
fix(import): el modelo Eloquent emitido cifra las credenciales con el cast nativo encrypted (falla cerrado, a diferencia de EncryptedSeguro), hashea el password de un autenticable y las oculta al serializar
fix(import): el test emitido verifica con Hash::check el password hasheado de un autenticable en vez de intentar descifrarlo
test(importador): el step-up completado exige toBeNull, el estado persistido y el guardado, no solo que el motivo sea otro
fix(importador): el step-up MFA del recurso Filament acepta una Response que permite además de true, y niega todo lo demás
fix(import): --llm solo envía nombres y tipos conocidos; quita valores de enum y tipos arbitrarios del resumen (Ley 21.719)
fix(import): el aviso de --llm lista exactamente lo que se envía a Anthropic
ASUNTOS
```

   `i141-fix-emisores-datos` aún no tiene plan: **a completar por el arquitecto antes de sellar** (agregar a la lista
   anterior los asuntos exactos de sus commits, que empiezan por `fix(importador): `, tal como los fije su plan).
   Además `git status --porcelain --untracked-files=no` debe estar vacío (árbol limpio; lo untracked bajo
   `.superpowers/` no cuenta) y no puede haber commits de otro origen en `git log --oneline 884a65ec..HEAD`; si no,
   bloqueo.md y PARA. `bash /home/cesar/Dev/scripts/sesion estado .` y luego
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
from hefesto_data.importer.ir_validation import MAX_ENUM_VALUES_TOTAL
from hefesto_data.importer.synthesizer import synthesize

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
    assert str(MAX_ENUM_VALUES_TOTAL) in error.value.message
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
- `bash "$S/verificar.sh" i141-fix-importer-py 1 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_presupuesto.py'`

(Medido el 4-dic: el archivo falla al recolectar con `ImportError` —`MAX_ENUM_VALUES_TOTAL` aún no está en
`ir_validation`— y, con solo esa constante agregada, los 5 tests de rechazo fallan porque `synthesize` y la API no
cuentan: sin rechazo la API responde 200.)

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
- `bash "$S/verificar.sh" i141-fix-importer-py 1 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_enums_presupuesto.py tests/importer/test_importer_endurecimiento_enums.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_api.py tests/importer/test_importer_summary.py tests/importer/test_cli_import_ir.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py 1 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py 1 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py 1 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py 1 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_enums_presupuesto.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py 1 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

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


def test_nullable_en_un_eslabon_de_una_cadena_de_refs_se_acumula() -> None:
    columnas = _parse(
        {
            "Final": {"type": "string"},
            "Medio": {"$ref": REF + "Final", "nullable": True},
            "Cosa": {
                "type": "object",
                "required": ["id", "campo"],
                "properties": {"id": ID, "campo": {"$ref": REF + "Medio"}},
            },
        }
    )["Cosa"]
    assert columnas["campo"]["nullable"] is True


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
- `bash "$S/verificar.sh" i141-fix-importer-py 2 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_openapi_endurecimiento.py'`

(Medido el 4-dic: sobre el código actual fallan 9 tests —5 de `nullable`, 4 de extensión en mayúsculas—; el de
`PACKAGE.JSON` pasa y queda como caracterización: el arreglo no debe abrir JSON ajenos.)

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

Después: `env -C data-py uv run --no-sync ruff format src/hefesto_data/importer tests/importer` (con el código de arriba
no debe cambiar nada).

**Commit:**
`git -c core.fsmonitor=false add -- data-py/tests/importer/test_importer_openapi_endurecimiento.py`
y después
`git -c core.fsmonitor=false commit -m "fix(import): un nullable junto a un ref de OpenAPI se conserva y el scanner abre OpenAPI.YAML y demás extensiones en mayúsculas" --only -- data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/tests/importer/test_importer_openapi_endurecimiento.py`
(`--only` no acepta archivos que git no conoce: por eso el `add` del test nuevo va antes).

**Verdes (después del commit):**
- `bash "$S/verificar.sh" i141-fix-importer-py 2 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_openapi_endurecimiento.py tests/importer/test_importer_openapi.py tests/importer/test_importer_openapi_carga.py tests/importer/test_importer_openapi_seguridad.py tests/importer/test_importer_scanner_openapi.py tests/importer/test_importer_scanner.py tests/importer/test_importer_endurecimiento_scanner.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py 2 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py 2 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py 2 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py 2 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/tests/importer/test_importer_openapi_endurecimiento.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py 2 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- `{"$ref": …, "nullable": true}` y `{"$ref": …, "x-nullable": true}` producen una columna nullable (escalar) o una FK
  `<prop>_id` nullable (tabla), también cuando la bandera está en un eslabón intermedio de la cadena de `$ref`; sin la
  bandera, una propiedad requerida sigue siendo NOT NULL.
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
    assert sorted(a.split(":")[0] for a in quitados) == [
        "tutores.diagnostico",
        "tutores.nombre",
        "tutores.rut",
        "tutores.sueldo",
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
    assert "default" not in campos["rut"]
    assert campos["nota"]["default"] == "hola"
    assert ir["entities"][0]["fields"][1]["default"] == "11111111-1"  # no muta la entrada
    assert not [a for a in avisos if "11111111-1" in a]
    assert ir_errors(etiquetado) == []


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
    etiquetado, _ = tag_ir(_ir(_campo("xyz", security=seguridad, default="secreto-sintetico")))
    assert "default" not in _campos(etiquetado)["xyz"]
    assert "secreto-sintetico" not in json.dumps(etiquetado)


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
- `bash "$S/verificar.sh" i141-fix-importer-py 3 --rojo '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_defaults_pii.py'`

(Medido el 4-dic: fallan 12 tests —el del sintetizador, el de `tag_ir` por nombre y los 10 de clase ya
clasificada, cifrada y `plain`—; el de campo público/interno pasa y queda como caracterización: no se quitan defaults de datos no
personales.)

**Fase B: código.** Aplicar exactamente esta edición (si el bloque «antes» no aparece literal, `bloqueo.md` y PARA; es
estable aunque `i141-fix-credenciales` ya haya cambiado `tag_ir`: ese plan no toca estas dos líneas):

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
- `bash "$S/verificar.sh" i141-fix-importer-py 3 '~/bin/carga-segura i141-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_defaults_pii.py tests/importer/test_importer_security_tagger.py tests/importer/test_importer_synthesizer.py tests/importer/test_importer_overlay.py tests/importer/test_importer_scanner_openapi.py'`
- `bash "$S/verificar.sh" i141-fix-importer-py 3 '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q tests/importer'`
- `bash "$S/verificar.sh" i141-fix-importer-py 3 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py 3 '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py 3 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py 3 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_defaults_pii.py "'`
- `bash "$S/verificar.sh" i141-fix-importer-py 3 '! git diff HEAD~1 HEAD | grep -E "^\+.*(type: ignore|noqa|nosec)"'`

**Criterios de aceptación**
- Con `rut.default = "11111111-1"` y `nombre.default = "Juan Perez"` (datos sintéticos) el IR de `synthesize()` no trae
  `default` en esos campos ni esas cadenas en ningún lugar del JSON serializado; tampoco en `sueldo` (financiero) ni
  `diagnostico` (salud). Un default de un campo público (`estado = "activo"`, `cupos = 3`) se conserva.
- `tag_ir` quita el default de todo campo clasificado fuera de `public`/`internal` aunque el nombre no lo delate (las
  cinco clases personales, con almacenamiento cifrado y también `plain`), no muta la entrada y es idempotente; el aviso nombra `tabla.campo` y la clase, nunca el
  valor.
- El IR resultante sigue pasando `ir_errors` y los dorados no cambian.

## Verificación final (después de las tres tareas)

- `bash "$S/verificar.sh" i141-fix-importer-py final 'env -C data-py uv run --no-sync ruff check . && env -C data-py uv run --no-sync ruff format --check .'`
- `bash "$S/verificar.sh" i141-fix-importer-py final '~/bin/carga-segura i141-mypy -- env -C data-py uv run --no-sync mypy'`
- `bash "$S/verificar.sh" i141-fix-importer-py final 'env -C data-py uv run --no-sync bandit -q -r src'`
- `bash "$S/verificar.sh" i141-fix-importer-py final '~/bin/carga-segura i141-py-todo -- env -C data-py uv run --no-sync pytest -q'`
- `bash "$S/verificar.sh" i141-fix-importer-py final '~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador'`
- `bash "$S/verificar.sh" i141-fix-importer-py final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" i141-fix-importer-py final 'universal-pattern-detector --with-semgrep .'`
- `bash "$S/verificar.sh" i141-fix-importer-py final 'test "$(git rev-list --count HEAD~3..HEAD)" = 3 && test "$(git log --format=%s -1 HEAD~2)" = "fix(import): synthesize() y POST /extract-ir acotan los valores de enum expandidos antes de copiarlos (422 resumen_excesivo)" && test "$(git log --format=%s -1 HEAD~1)" = "fix(import): un nullable junto a un ref de OpenAPI se conserva y el scanner abre OpenAPI.YAML y demás extensiones en mayúsculas" && test "$(git log --format=%s -1 HEAD)" = "fix(import): el etiquetador quita el default de los campos clasificados como datos personales, financieros, de salud o credenciales"'`
- `bash "$S/verificar.sh" i141-fix-importer-py final 'test "$(git diff --name-only HEAD~3 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/ir_validation.py data-py/src/hefesto_data/importer/parsers/openapi.py data-py/src/hefesto_data/importer/scanner.py data-py/src/hefesto_data/importer/security_tagger.py data-py/src/hefesto_data/importer/summary.py data-py/src/hefesto_data/importer/synthesizer.py data-py/tests/importer/test_importer_defaults_pii.py data-py/tests/importer/test_importer_enums_presupuesto.py data-py/tests/importer/test_importer_openapi_endurecimiento.py "'`

Si un verde falla, se corrige dentro de las rutas permitidas de esa tarea y se ENMIENDA el commit de esa tarea
(`git -c core.fsmonitor=false commit --amend --no-edit --only -- <las rutas de la tarea>`, solo mientras ese commit sea
HEAD y no esté publicado; nunca `reset`), de modo que al final haya exactamente tres commits. Si el commit con el fallo
ya no es HEAD, bloqueo.md y PARA. Después se repite su verde y la verificación final. Al terminar,
`bash /home/cesar/Dev/scripts/sesion soltar .`.

**Criterios de aceptación globales**
- Exactamente tres commits (uno por tarea) sobre la base real anotada en el Paso 0 (`HEAD~3` al final), con los asuntos
  y la unión de rutas fijados por las dos últimas verificaciones finales, y cada uno con exactamente las rutas de su
  tarea (verde de rutas de cada tarea).
- `verificacion.txt` tiene los 3 rojos con `exit` distinto de 0 y todos los verdes, de tarea y `final`, con `exit=0`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen con 0 (salida 1 = hallazgo alto, se
  corrige). No prueban ausencia de vulnerabilidades: son escáneres estáticos sobre el diff.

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

- **E2** (`validate_resumen()` y `dumps_resumen()` aceptan números no finitos, `summary.py:138-151`) y **O4** (el test
  «ajenos ni se abren ni cuentan» no prueba el límite de archivos, `test_importer_scanner_openapi.py:147`): son de
  severidad baja y van al carril de bajos.
- Cambiar `api.py` (el 422 sale del mapeo de `PipelineError` que ya existe), `overlay.py`, el esquema del resumen
  (añadir `maxItems` es un cambio de contrato) o el límite de 2 MiB.
- Reemplazar el presupuesto del escáner (`_presupuesto_enums` en `summary.py`) por la cuenta nueva: se queda como está
  (mismo tope, otra resolución de claves, probada con su propio test en `test_importer_endurecimiento_enums.py`).
- Quitar defaults de campos `internal` cifrados, o redactar (en vez de quitar) los defaults personales.
- Los demás hallazgos de los mismos informes (credenciales, PII en emisores, step-up, LLM): son de otros planes de la
  serie.

PLAN_LISTO
