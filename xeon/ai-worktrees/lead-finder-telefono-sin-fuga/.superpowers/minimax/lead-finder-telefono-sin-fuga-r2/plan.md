## Datos de cliente: no

# Plan: el teléfono de una persona no sale al buscador web, r2 (`lead-finder-telefono-sin-fuga-r2`)

- **Repo:** `hefesto-lead-finder` · **Worktree:** `/home/cesar/ai-worktrees/lead-finder-telefono-sin-fuga` ·
  **Rama:** `feature/lead-finder-telefono-sin-fuga`, sobre lo construido por el r1 (base `2935803`).
- **Entidad:** Hefesto. **Fecha:** 2026-12-03. **Zona sensible:** datos personales (Ley 21.719). Construye **sonnet**.
- **Por qué hay r2:** la crítica post hoc de Gemini (3-dic-2026, pedida por el coordinador porque el r1 se selló
  sin crítico de otra casa) encontró objeciones reales. Todas se aplican aquí; el r1 no se revisa por separado.

## Diagnóstico

1. **Texto libre y extensiones pasan la guarda y salen en claro (real, comprobado por el arquitecto).**
   `is_publishable_phone` (`backend/app/services/personal_data.py:39-55`) delega en `parse_phone`, que usa
   `phonenumbers.parse` y extrae el número aunque venga rodeado de texto. Con el `.venv` del worktree, hoy dan
   `True`: `"Juan Pérez juan@gmail.com +56 72 222 1234"`, `"+56 72 222 1234 ext. 45"`, `"+56 72 222 1234;ext=45"`,
   `"+56 72 222 1234 #45"` y `"Tel: +56 72 222 1234"`. Como `web_search.py:135-136` manda `_clean(phone)` (el texto
   crudo), el nombre y el correo de una persona saldrían al buscador.
2. **Los tests espía solo cubren `google_custom_search`.** Brave (por omisión, `config.py:23`) manda la consulta en
   `params` (`search_backends/brave.py:37-48`) y Serper en el cuerpo JSON de un `POST`
   (`search_backends/serper.py:36-41`). Tampoco hay test de las claves de caché `search:` (`web_search.py:79-86`,
   `services/cache.py:24-37`).
3. **La guarda de arquitectura del r1 es por subcadena** (un comentario con `is_publishable_phone(` la satisface) y
   solo busca `backend.search(` en `services/`. Hoy no hay accesos directos a `build_backend` ni a los
   `*Backend` fuera de `backend/app/providers/` (grep del arquitecto, 3-dic).
4. **Doc y comandos:** `_part` (`cache.py:26`) quita el `+`, así que un `SCAN` por `+569` no encuentra nada; la
   verificación de la doc del r1 no tolera que la frase se parta en dos líneas; los comandos de alcance del cierre
   del r1 anidan `$(...)` dentro de `bash -c "..."`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? No: es endurecer una función pura (lista blanca de caracteres) y agregar tests.
Patrón: ninguno (un Proxy sobre el backend no agrega nada con un solo consumidor).

## Reglas para el constructor (obligatorias)

**Aislamiento:** prohibido `docker`, `podman`, `nerdctl`, `gh`, push y cualquier red (los tests usan
`httpx.MockTransport` y `FakeAsyncRedis`). Todo `pytest` con `-m "not e2e and not perf and not docker"`. Prohibido
leer `.env` o secretos. Prohibido editar `verificacion.txt` a mano; si tiene un `VERIFICAR inicio` sin `fin`,
escribe `bloqueo.md` y PARA.

1. Solo este worktree. No toques `/home/cesar/ai-worktrees/lead-finder-omision-segura` ni
   `/home/cesar/Dev/personal/hefesto-lead-finder`.
2. Prohibido definir o pasar `CARGA_MAX_*`/`CARGA_MIN_*`. Lo pesado con `~/bin/carga-segura <nombre> -- <cmd>`.
3. Prohibido tocar la skill `minimax-con-arquitecto-claude`, `~/.config-claude` o cualquier archivo fuera del worktree.
4. Prohibido bajar, borrar, saltar o renombrar tests. El archivo nuevo se copia tal cual (ruff format puede cambiar
   el formato, nunca una aserción). No se edita ningún test existente.
5. Commits: `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- <rutas>`. Prohibido
   `-c core.hooksPath=/dev/null` y `--no-verify`. Sin atribución a IA.
6. Para el rojo, el código de producción NO se revierte: el test nuevo falla contra el código actual del r1.
7. Si un test no puede fallar o pasar por un error del plan, escribe
   `.superpowers/minimax/lead-finder-telefono-sin-fuga-r2/bloqueo.md` y PARA.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Tarea 1 — Lista blanca de caracteres, tests de todos los backends, caché y guarda AST

**Tests nuevos** — `tests/test_phone_external_query_hardening.py`, copiado tal cual:

```python
"""Endurecimiento del r2: texto libre, extensiones, todos los backends, caché y guarda AST."""

import ast
import json
from pathlib import Path
from urllib.parse import unquote

import httpx
import pytest
from app.core.config import Settings
from app.providers.web_search import WebSearchProvider
from app.services.cache import ProviderCache
from app.services.personal_data import is_publishable_phone
from fakeredis import FakeAsyncRedis

ROOT = Path(__file__).resolve().parents[1]
APP = ROOT / "backend" / "app"
FIX = Path(__file__).parent / "fixtures" / "providers"
FIXTURES = {
    "brave": json.loads((FIX / "brave_results.json").read_text()),
    "serper": json.loads((FIX / "serper_results.json").read_text()),
    "google_custom_search": json.loads((FIX / "search_results.json").read_text()),
}
BACKENDS = list(FIXTURES)
MOBILE = "+56 9 8765 4321"
FREE_TEXT = "Juan Pérez juan@gmail.com +56 72 222 1234"
LANDLINE = "+56 72 222 1234"
NOT_PUBLISHABLE = [
    FREE_TEXT,
    "+56 72 222 1234 ext. 45",
    "+56 72 222 1234;ext=45",
    "+56 72 222 1234 #45",
    "Tel: +56 72 222 1234",
    "+56 72 222 1234 x45",
]


async def _no_sleep(_):
    return None


FAKE_CREDENTIALS = dict.fromkeys(["search_api_key"], "k-test")  # valor ficticio de test


def _settings(backend: str) -> Settings:
    extra = {"search_engine_id": "cx-test"} if backend == "google_custom_search" else {}
    return Settings(search_provider=backend, **FAKE_CREDENTIALS, **extra)


def _spy(log, backend="google_custom_search", cache=None):
    def handler(request: httpx.Request) -> httpx.Response:
        log.append(request)
        return httpx.Response(200, json=FIXTURES[backend])

    return WebSearchProvider(
        _settings(backend), transport=httpx.MockTransport(handler), sleep=_no_sleep, cache=cache
    )


def _sent(log) -> str:
    parts = []
    for r in log:
        parts.append(unquote(str(r.url)).replace("+", " "))
        parts.extend(f"{k}: {v}" for k, v in r.headers.items())
        parts.append(r.content.decode("utf-8", "replace"))
    return "\n".join(parts)


def _digits(text: str) -> str:
    return "".join(ch for ch in text if ch.isdigit())


@pytest.mark.parametrize("value", NOT_PUBLISHABLE)
def test_free_text_or_extensions_are_not_publishable(value):
    assert is_publishable_phone(value) is False


@pytest.mark.parametrize(
    "value", [56722221234, 56722221234.0, b"+56 72 222 1234", ["+56 72 222 1234"], {"n": 1}, object()]
)
def test_anything_that_is_not_a_string_is_not_publishable(value):
    assert is_publishable_phone(value) is False


@pytest.mark.parametrize("value", ["+56 72 222 1234", "+56-72-222-1234", "(72) 222 1234"])
def test_plain_landline_formats_stay_publishable(value):
    assert is_publishable_phone(value) is True


@pytest.mark.asyncio
@pytest.mark.parametrize("backend", BACKENDS)
@pytest.mark.parametrize("value", NOT_PUBLISHABLE)
async def test_free_text_or_extensions_never_reach_any_backend(backend, value):
    log = []
    await _spy(log, backend).find_official_site_candidates("Dental Sur", "Rancagua", phone=value)
    assert log, f"{backend}: el espía no vio ninguna petición"
    sent = _sent(log)
    assert "gmail" not in sent
    assert "Juan" not in sent
    assert "2221234" not in _digits(sent)


@pytest.mark.asyncio
@pytest.mark.parametrize("backend", BACKENDS)
async def test_mobile_never_reaches_any_backend(backend):
    log = []
    await _spy(log, backend).find_official_site_candidates("Dental Sur", "Rancagua", phone=MOBILE)
    assert log, f"{backend}: el espía no vio ninguna petición"
    assert "987654321" not in _digits(_sent(log))


@pytest.mark.asyncio
@pytest.mark.parametrize("backend", BACKENDS)
async def test_corporate_landline_does_reach_every_backend(backend):
    log = []
    await _spy(log, backend).find_official_site_candidates("Dental Sur", "Rancagua", phone=LANDLINE)
    assert log
    assert "722221234" in _digits(_sent(log))


async def _cache_keys(phone, backend="google_custom_search"):
    client = FakeAsyncRedis(decode_responses=True)
    cache = ProviderCache(Settings(), client=client)
    log = []
    await _spy(log, backend, cache=cache).find_official_site_candidates(
        "Dental Sur", "Rancagua", phone=phone
    )
    keys = await client.keys("*")
    assert keys, "el test no ejercitó la caché"
    return keys


@pytest.mark.asyncio
@pytest.mark.parametrize("backend", BACKENDS)
@pytest.mark.parametrize("value", [MOBILE, *NOT_PUBLISHABLE])
async def test_personal_or_free_text_phone_never_lands_in_a_cache_key(backend, value):
    keys = await _cache_keys(value, backend)
    joined = " ".join(keys).lower()
    assert "gmail" not in joined
    assert "juan" not in joined
    assert "987654321" not in _digits(joined)
    assert "2221234" not in _digits(joined)


@pytest.mark.asyncio
async def test_corporate_landline_does_land_in_a_cache_key():
    keys = await _cache_keys(LANDLINE)
    assert "722221234" in _digits(" ".join(keys))


def _calls_named(node, name):
    return [
        n
        for n in ast.walk(node)
        if isinstance(n, ast.Call)
        and (
            (isinstance(n.func, ast.Name) and n.func.id == name)
            or (isinstance(n.func, ast.Attribute) and n.func.attr == name)
        )
    ]


def test_guard_is_a_real_call_before_the_phone_template():
    path = APP / "providers" / "web_search.py"
    tree = ast.parse(path.read_text(), filename=str(path))
    fns = [
        n
        for n in ast.walk(tree)
        if isinstance(n, (ast.FunctionDef, ast.AsyncFunctionDef))
        and n.name == "find_official_site_candidates"
    ]
    assert len(fns) == 1
    calls = _calls_named(fns[0], "is_publishable_phone")
    uses = [
        n
        for n in ast.walk(fns[0])
        if isinstance(n, ast.Constant) and n.value == "official_site_with_phone"
    ]
    assert calls, "la guarda tiene que ser una llamada real, no un comentario"
    assert uses
    guarded = [
        n
        for n in ast.walk(fns[0])
        if isinstance(n, ast.Assign)
        and any(isinstance(t, ast.Name) and t.id == "phone" for t in n.targets)
        and _calls_named(n.value, "is_publishable_phone")
    ]
    assert guarded, "phone tiene que reasignarse con el resultado de la guarda, no solo llamarla"
    first_use = min(u.lineno for u in uses)
    assert min(g.lineno for g in guarded) < first_use
    other_writes = [
        n
        for n in ast.walk(fns[0])
        if isinstance(n, (ast.Assign, ast.AugAssign, ast.AnnAssign, ast.NamedExpr))
        and n not in guarded
        and any(
            isinstance(t, ast.Name) and t.id == "phone"
            for t in (n.targets if isinstance(n, ast.Assign) else [n.target])
        )
    ]
    assert other_writes == [], "nadie vuelve a escribir phone después de la guarda"


def test_nobody_outside_providers_talks_to_a_search_backend():
    names = {"build_backend", "BraveBackend", "SerperBackend", "GoogleCustomSearchBackend"}
    offenders = []
    for path in sorted(APP.rglob("*.py")):
        if (APP / "providers") in path.parents:
            continue
        tree = ast.parse(path.read_text(), filename=str(path))
        for n in ast.walk(tree):
            hit = (isinstance(n, ast.Name) and n.id in names) or (
                isinstance(n, ast.Attribute) and n.attr in names
            )
            if isinstance(n, ast.alias) and n.name.split(".")[-1] in names:
                hit = True
            if (
                isinstance(n, ast.Attribute)
                and n.attr == "search"
                and isinstance(n.value, ast.Attribute)
                and n.value.attr == "backend"
            ):
                hit = True
            if hit:
                offenders.append(f"{path.relative_to(ROOT)}:{getattr(n, 'lineno', '?')}")
    assert offenders == []
```

**Rojo** (contra el código del r1, sin tocar producción). Salida esperada: `exit=1`, **42 failed, 21 passed**, sin
`ImportError` ni `ERROR`. Fallan los 6 casos de `test_free_text_or_extensions_are_not_publishable`, los 18 de
`test_free_text_or_extensions_never_reach_any_backend` (6 valores × 3 backends) y los 18 de
`test_personal_or_free_text_phone_never_lands_in_a_cache_key` con valores de texto libre o extensión; los 3 de esa
prueba con `MOBILE` y todo lo demás pasa:

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 1 --rojo '~/bin/carga-segura lf-tel2-1 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_phone_external_query_hardening.py -m "not e2e and not perf and not docker"'
```

Commit: `git -c core.fsmonitor=false commit --only -m "test(teléfono): texto libre, extensiones, backends y caché no filtran el teléfono" -- tests/test_phone_external_query_hardening.py`.

**Código:** en `is_publishable_phone` (`backend/app/services/personal_data.py`), antes de `parse_phone`, devuelve
`False` si `phone` no es `str` o no calza entero con `^\+?[0-9 ()\-.]{6,25}$` (`re.fullmatch`; `import re` arriba).
Actualiza el docstring: solo dígitos y separadores de formato; texto libre, extensiones (`ext`, `x`, `;`, `#`) o
cualquier letra → no publicable. Nada más cambia.

**Verde.** Salida esperada: los dos comandos con `exit=0`; el primero **71 passed** (63 del archivo nuevo y 8 del
r1), el segundo sin ningún `failed`:

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 1 '~/bin/carga-segura lf-tel2-1 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_phone_external_query_hardening.py tests/test_phone_external_query.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 1 '~/bin/carga-segura lf-tel2-1r -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_providers.py tests/test_website_resolver.py tests/test_personal_data_rule.py tests/test_personal_data_flag.py -m "not e2e and not perf and not docker"'
```

Commit: `git -c core.fsmonitor=false commit --only -m "fix(teléfono): solo dígitos y separadores pueden ir al buscador; texto libre y extensiones no" -- backend/app/services/personal_data.py`.

## Tarea 2 — Documentación

En `docs/security.md`, subsección `### Teléfonos hacia buscadores web` (la escribió el r1): agrega que solo pasan
cadenas con dígitos y separadores de formato (sin texto libre ni extensiones), que se prueba con Brave, Serper y
Google y con las claves de caché, y corrige la nota de claves previas: `_part` quita el `+` y las comillas, así que
un borrado operativo busca `search:*` cuyas cifras contengan `569`, no `+569`. Deja la frase «solo en local para
puntuar» en **una sola línea** (el primer `grep` del comando lo exige sin colapsar saltos de línea). Salida
esperada: `exit=0`.

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 2 'bash -c "grep -A20 \"^### Teléfonos hacia buscadores web\" docs/security.md | grep -q \"solo en local para puntuar\" && grep -A20 \"^### Teléfonos hacia buscadores web\" docs/security.md | tr \"\n\" \" \" | grep -qi serper && ! grep -A20 \"^### Teléfonos hacia buscadores web\" docs/security.md | grep -q \"+569\""'
```

Commit: `git -c core.fsmonitor=false commit --only -m "docs(seguridad): teléfonos al buscador, solo dígitos, todos los backends y claves de caché" -- docs/security.md`.

## Tarea 3 — Cierre

Salida esperada: los nueve comandos con `exit=0`; la suite sin ningún `failed`; los escáneres sin hallazgos altos
(salida 1 = hallazgo alto: se corrige en una ronda, no se edita la evidencia).

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 '~/bin/carga-segura lf-tel2-suite -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 '~/bin/carga-segura lf-tel2-ruff -- .venv/bin/python -m ruff check backend tests scripts'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 '~/bin/carga-segura lf-tel2-fmt -- .venv/bin/python -m ruff format --check backend tests scripts'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 '~/bin/carga-segura lf-tel2-fuzz -- red-team-fuzzer .'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 '~/bin/carga-segura lf-tel2-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 'bash -c "! grep -nE \"CARGA_(MAX|MIN)_[A-Z_]*=[0-9]\" .superpowers/minimax/lead-finder-telefono-sin-fuga-r2/verificacion.txt"'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 'bash -c "! git log c974d81..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|signed-off-by|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 'bash -c "! git diff --name-only c974d81..HEAD | grep -qvE \"^(backend/app/services/personal_data\\.py|backend/app/providers/web_search\\.py|tests/test_phone_external_query\\.py|tests/test_phone_external_query_hardening\\.py|docs/security\\.md|docs/providers\\.md|\\.superpowers/)\""'
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 3 'bash -c "! git status --porcelain --untracked-files=all | grep -q ."'
```

Ensayo del arquitecto antes de sellar (4-dic-2026, tras la crítica de Codex): el archivo de tests de la Tarea 1,
corrido fuera del repo contra el código del r1, da **42 failed, 21 passed**. Con la lista blanca simulada por
monkeypatch pasan 57; los 6 que fallan en la simulación son `test_free_text_or_extensions_are_not_publishable`, que
llama a la función importada en el módulo de test y el monkeypatch no la alcanza (con el arreglo real en
`personal_data.py` pasan). `git status --porcelain` no muestra `.superpowers/` porque está en `.gitignore`.

## Fuera de alcance

- `website_resolver.py` y el uso local del teléfono para puntuar.
- Borrar claves `search:*` ya guardadas en Redis de producción: paso operativo con autorización de César (expiran
  por TTL, 24 h por omisión).
- Push, PR y CI: los hace el arquitecto.

## Crítica de otra casa (agy sin sesión, 4-dic)

Gemini (agy) sin sesión, Copilot sin cuota y DeepSeek frenado o sin saldo. Por la excepción de Brain del 4-dic-2026
(relevada por el coordinador), crítica de **Codex** y sellado con `ARQ_CRITICA_PLAN=0`. Todas sus objeciones se
incorporaron antes de sellar: tests de texto libre y extensiones en los tres backends con su fixture propio, caché
parametrizada con caso positivo, guarda AST por flujo de datos (`phone` reasignado con la guarda y sin escrituras
posteriores), valores no cadena, `grep` de la frase sin colapsar líneas, salidas esperadas en cada tarea, y estado
global del worktree y atribución sin filtro de rutas. La revisión del constructor la hace otra casa que no sea Codex.

Veredicto literal de Codex:

```
- `.superpowers/minimax/lead-finder-telefono-sin-fuga-r2/plan.md:138-155, 95-102`: la fuga de texto libre solo se prueba con Google CSE. Brave y Serper solo reciben `MOBILE`, que ya bloqueaba r1. `HITS` usa el fixture Google (`tests/fixtures/providers/search_results.json:2-7`), no los formatos Brave o Serper. Corrección: parametrizar `FREE_TEXT` y las extensiones sobre los tres backends, usando `brave_results.json` y `serper_results.json`. Hay que inspeccionar `params["q"]` y el JSON del POST.

- `plan.md:158-168`: la prueba de caché cubre solo `MOBILE` y solo el backend Google. No demuestra que el texto libre, `ext`, `;ext=`, `#` o `x` no aparezcan en las claves `search:*`. Corrección: parametrizar esos valores y comprobar que las claves no contienen nombre, correo ni teléfono. Añadir también un caso positivo del fijo empresarial.

- `plan.md:183-201`: la prueba AST solo exige que exista una llamada a `is_publishable_phone` antes del literal de plantilla. Pasaría con una llamada cuyo resultado se ignora y que luego envía `phone` crudo. Corrección: verificar el flujo de datos. `phone` debe asignarse con el resultado de la guarda, y `official_site_with_phone` debe usarse solo bajo la condición resultante.

- `plan.md:118-127, 235-238`: el plan exige devolver `False` para cualquier valor que no sea `str`, pero los casos nuevos son todos cadenas. El test existente solo cubre `None`. Corrección: añadir enteros, bytes, listas y otros valores no cadena.

- `plan.md:254-258`: se exige que «solo en local para puntuar» esté en una sola línea. Con `tr "\n" " "` el texto puede estar partido y aun así pasar. Corrección: ejecutar el primer `grep` sin colapsar saltos de línea y usar `tr` solo en las comprobaciones que deban tolerar el ajuste de línea.

- `plan.md:240-274`: las tareas no dan la salida esperada completa. Solo el rojo indica `7 failed/9 passed`. Los verdes, la documentación y el cierre no indican códigos de salida ni conteos. Corrección: añadir a cada comando el exit code esperado y, cuando corresponda, los tests o patrones que deben aparecer.

- `plan.md:272-274`: el cierre no comprueba todo el estado del worktree. `git diff` no incluye archivos no rastreados. `git status --short -- backend tests docs` ignora lo que esté fuera de esos directorios. El filtro de `git log` excluye los commits que solo tocan `.superpowers`, y el HEAD actual `053521c` es uno de ellos. Corrección: usar una comprobación global del estado y quitar el filtro de rutas si la regla de atribución aplica a todos los commits.

CRITICA: OBJECIONES
```

PLAN_LISTO
