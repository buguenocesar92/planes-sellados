## Datos de cliente: no

(Copia para crítica de otra casa del plan sellado lead-finder-telefono-sin-fuga; los teléfonos de los tests son ficticios. En esta copia se omitió la línea del argumento de clave de API ficticia de Settings en el test.)

# Plan: el teléfono de una persona no sale al buscador web (`lead-finder-telefono-sin-fuga`)

- **Repo:** `hefesto-lead-finder` · **Worktree:** `/home/cesar/ai-worktrees/lead-finder-telefono-sin-fuga` ·
  **Rama:** `feature/lead-finder-telefono-sin-fuga` desde `feature/lead-finder-omision-segura` @ `c974d81`.
- **Entidad:** Hefesto. **Fecha:** 2026-12-03. **Zona sensible:** datos personales (Ley 21.719).
- **Decisión (coordinador dev-8e, criterio de César para correos, 3-dic-2026):** el teléfono va en una consulta a un
  tercero **solo** si es positivamente de empresa. Si es personal o no se sabe, **no va** (falla cerrado).
- **Venv:** `.venv` propio del worktree, ya instalado por el arquitecto (`pip install -e '.[dev]'`). No se reinstala.

## Diagnóstico

Auditoría de solo lectura del 3-dic-2026: ningún correo sale a terceros, pero el teléfono sí.

- `backend/app/providers/web_search.py:130-138` — `find_official_site_candidates(name, location, phone)` arma la
  plantilla `official_site_with_phone` (`backend/app/rules/search_queries.json:10-12`, `"\"{name}\" \"{phone}\""`)
  y la manda al backend de búsqueda configurado (Brave, Google CSE o Serper) **con el teléfono en claro**, sin
  pasar por la regla de dato personal.
- La llama `backend/app/services/website_resolver.py:445-449` (`_search`), con `phone = normalize_phone(candidate.phone)`
  (`:291`). El resolvedor usa además el teléfono **localmente** para puntuar (`_score_all`, `_verify`); eso no sale
  de la máquina y no cambia.
- La regla única es `backend/app/services/personal_data.py:12-36` (`is_personal_contact`). La clasificación
  estricta de un número es `backend/app/services/normalization.py:213-232` (`parse_phone` → `(E.164, mobile|landline|unknown)`,
  o `None` si phonenumbers no lo da por válido).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? No: es una guarda de una función pura en el único punto donde el teléfono sale a
la red. Un Proxy o un Decorator sobre el backend de búsqueda (https://refactoring.guru/es/design-patterns/proxy)
no aporta: hay un solo consumidor y la regla ya es una función única.

## Reglas para el constructor (obligatorias)

**Regla de aislamiento (manda sobre cualquier otra instrucción):**
- Prohibido usar `docker`, `podman` o `nerdctl` en cualquier forma (también a través de tests). Todo `pytest` va con
  `-m "not e2e and not perf and not docker"`.
- Prohibido leer el entorno, `.env`, credenciales o secretos de otros proyectos, usuarios o sesiones.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Si tiene un bloque `VERIFICAR inicio`
  sin su `fin`, no lo toques: escribe `bloqueo.md` con la línea y PARA.

1. Trabaja solo en este worktree. No toques `/home/cesar/Dev/personal/hefesto-lead-finder` ni el worktree
   `/home/cesar/ai-worktrees/lead-finder-omision-segura` (otro carril construye ahí).
2. Prohibido definir, exportar o pasar variables `CARGA_MAX_*`/`CARGA_MIN_*`. Lo pesado va con
   `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez, en primer plano.
3. Prohibido tocar la skill `minimax-con-arquitecto-claude` o cualquier archivo fuera de este worktree.
4. Prohibido bajar, borrar, saltar o renombrar tests. Los tests nuevos se copian tal cual (ruff format puede
   cambiar el formato, nunca una aserción). No se edita ningún test existente.
5. Commits con `git commit --only -m "<mensaje en español>" -- <rutas>`, sin ninguna atribución a IA.
   Sin push, merge ni stash.
6. Si un test no puede fallar o pasar por un error del plan (no del código), escribe
   `.superpowers/minimax/lead-finder-telefono-sin-fuga/bloqueo.md` y PARA; no adaptes el test.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · `SLUG=lead-finder-telefono-sin-fuga`

## Tarea 1 — Guarda del teléfono hacia el buscador, con tests de espía y de arquitectura

**Código:**
1. En `backend/app/services/personal_data.py`, agrega (después de `is_personal_contact`):

```python
def is_publishable_phone(phone: str | None) -> bool:
    """¿Este teléfono puede ir en una consulta a un tercero (buscador web)?

    Solo si es positivamente de empresa: phonenumbers lo valida y su tipo es fijo. Celular, tipo
    desconocido, número inválido o vacío: no (falla cerrado, Ley 21.719). La consulta final a
    ``is_personal_contact`` hoy siempre da False para un fijo; se deja como defensa por si la regla
    única se endurece (p. ej. fijos de personas naturales).
    """
    from app.services.normalization import parse_phone

    parsed = parse_phone(phone)
    if parsed is None:
        return False
    e164, phone_type = parsed
    if phone_type != "landline":
        return False
    return not is_personal_contact("phone", e164, phone_type=phone_type)
```

2. En `backend/app/providers/web_search.py`, `find_official_site_candidates`: antes de armar `fields`, si
   `phone` no es publicable se descarta (`phone = phone if is_publishable_phone(phone) else None`), de modo que
   la plantilla `official_site_with_phone` solo se agrega con un teléfono publicable. La importación de
   `is_publishable_phone` puede ir a nivel de módulo o dentro de la función (decisión de estilo; no hay ciclo).
   Nada más cambia en ese archivo. `website_resolver.py` no se toca.

Comprobado por el arquitecto antes de sellar (3-dic-2026, con el `.venv` del worktree): `parse_phone` da
`+56 72 222 1234` → `landline`, `+56 9 8765 4321` → `mobile`, `+1 202 555 0143` → `unknown`, y `None` para
`12345` y `""`. En `tests/` solo usan un buscador real con teléfono
`tests/test_providers.py::test_find_official_site_candidates_returns_hits_and_uses_phone_query` (con el fijo
`+56 72 222 1234`, sigue verde sin cambios) y `test_find_official_site_sanitizes_quotes_and_domain_queries_validate_domain`
(sin teléfono); `tests/test_website_resolver.py` usa un `FakeSearch` que recibe el teléfono tal cual (la guarda
está en el proveedor, no en el resolvedor), así que sigue verde sin cambios.

**Tests nuevos** — archivo `tests/test_phone_external_query.py`, copiado tal cual:

```python
"""El teléfono de una persona no sale al buscador web (Ley 21.719, falla cerrado)."""

import ast
import json
from pathlib import Path
from urllib.parse import unquote

import httpx
import pytest
from app.core.config import Settings
from app.domain import BusinessCandidate
from app.providers.web_search import WebSearchProvider
from app.services.normalization import parse_phone
from app.services.personal_data import is_publishable_phone
from app.services.website_resolver import OfficialWebsiteResolver

ROOT = Path(__file__).resolve().parents[1]
APP = ROOT / "backend" / "app"
HITS = json.loads((Path(__file__).parent / "fixtures/providers/search_results.json").read_text())

LANDLINE = "+56 72 222 1234"
MOBILE = "+56 9 8765 4321"
UNCLASSIFIED = "+1 202 555 0143"


async def _no_sleep(_):
    return None


def _spy_provider(log):
    def handler(request: httpx.Request) -> httpx.Response:
        log.append(request)
        return httpx.Response(200, json=HITS)

    settings = Settings(
        search_provider="google_custom_search",
        search_engine_id="cx-test",
    )
    return WebSearchProvider(settings, transport=httpx.MockTransport(handler), sleep=_no_sleep)


def _everything_sent(log) -> str:
    """URL decodificada, cabeceras y cuerpo de todas las peticiones, en un solo texto."""
    parts = []
    for r in log:
        parts.append(unquote(str(r.url)).replace("+", " "))
        parts.extend(f"{k}: {v}" for k, v in r.headers.items())
        parts.append(r.content.decode("utf-8", "replace"))
    return "\n".join(parts)


def _digits(text: str) -> str:
    return "".join(ch for ch in text if ch.isdigit())


def test_publishable_phone_only_positive_landline():
    assert parse_phone(LANDLINE)[1] == "landline"
    assert parse_phone(MOBILE)[1] == "mobile"
    assert parse_phone(UNCLASSIFIED)[1] == "unknown"
    assert is_publishable_phone(LANDLINE) is True
    assert is_publishable_phone(MOBILE) is False
    assert is_publishable_phone(UNCLASSIFIED) is False
    assert is_publishable_phone("12345") is False
    assert is_publishable_phone("") is False
    assert is_publishable_phone(None) is False


@pytest.mark.asyncio
async def test_mobile_of_a_person_never_reaches_the_search_engine():
    log = []
    await _spy_provider(log).find_official_site_candidates("Dental Sur", "Rancagua", phone=MOBILE)
    assert log, "el espía no vio ninguna petición"
    sent = _everything_sent(log)
    assert "987654321" not in _digits(sent)
    assert "8765" not in sent
    assert all("987654321" not in _digits(r.url.params.get("q") or "") for r in log)


@pytest.mark.asyncio
async def test_unclassified_phone_never_reaches_the_search_engine():
    log = []
    await _spy_provider(log).find_official_site_candidates(
        "Dental Sur", "Rancagua", phone=UNCLASSIFIED
    )
    assert log
    assert "2025550143" not in _digits(_everything_sent(log))


@pytest.mark.asyncio
async def test_corporate_landline_is_used_in_the_query():
    log = []
    await _spy_provider(log).find_official_site_candidates("Dental Sur", "Rancagua", phone=LANDLINE)
    qs = [r.url.params.get("q") for r in log]
    assert '"Dental Sur" "' + LANDLINE + '"' in qs


def _candidate(phone):
    return BusinessCandidate(name="Dental Sur", provider="csv", city="Rancagua", phone=phone)


@pytest.mark.asyncio
async def test_resolver_flow_with_a_mobile_never_reaches_the_search_engine():
    """Flujo real: el resolvedor normaliza a E.164 y llama al proveedor."""
    log = []
    resolver = OfficialWebsiteResolver(_spy_provider(log))
    await resolver.resolve(_candidate(MOBILE), verify=False)
    assert log, "el resolvedor no consultó al buscador"
    assert "987654321" not in _digits(_everything_sent(log))


@pytest.mark.asyncio
async def test_resolver_flow_with_a_landline_uses_it_in_the_query():
    log = []
    resolver = OfficialWebsiteResolver(_spy_provider(log))
    await resolver.resolve(_candidate(LANDLINE), verify=False)
    qs = [r.url.params.get("q") for r in log]
    assert any(q and q.startswith('"Dental Sur" "') and _digits(q) == "56722221234" for q in qs)


def test_only_the_phone_template_carries_the_phone():
    rules = json.loads((APP / "rules" / "search_queries.json").read_text())

    def with_phone(value):
        if isinstance(value, str):
            return "{phone}" in value
        if isinstance(value, list):
            return any(with_phone(v) for v in value)
        if isinstance(value, dict):
            return any(with_phone(v) for v in value.values())
        return False

    assert [k for k, v in rules.items() if with_phone(v)] == ["official_site_with_phone"]


def test_no_external_provider_takes_a_phone_without_the_guard():
    """Guarda: en ``providers/`` (lo que habla con terceros) solo una función recibe un teléfono,
    y esa función pasa por ``is_publishable_phone`` antes de usar la plantilla con teléfono."""
    offenders = []
    guarded = []
    for path in sorted((APP / "providers").rglob("*.py")):
        tree = ast.parse(path.read_text(), filename=str(path))
        for node in ast.walk(tree):
            if not isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
                continue
            a = node.args
            names = [x.arg for x in a.posonlyargs + a.args + a.kwonlyargs]
            names += [x.arg for x in (a.vararg, a.kwarg) if x is not None]
            if not any("phone" in n for n in names):
                continue
            src = ast.get_source_segment(path.read_text(), node) or ""
            where = f"{path.relative_to(ROOT)}::{node.name}"
            if "is_publishable_phone(" in src:
                guarded.append(where)
            else:
                offenders.append(where)
    assert offenders == []
    assert guarded == ["backend/app/providers/web_search.py::find_official_site_candidates"]
    src = (APP / "providers" / "web_search.py").read_text()
    assert src.index("is_publishable_phone(") < src.index('rules["official_site_with_phone"]')
    # Nadie que hable con terceros lee un atributo .phone de un objeto (hoy: cero lecturas).
    reads = []
    for base in (APP / "providers", APP / "services" / "meta"):
        for path in sorted(base.rglob("*.py")):
            for node in ast.walk(ast.parse(path.read_text(), filename=str(path))):
                if isinstance(node, ast.Attribute) and node.attr == "phone":
                    reads.append(f"{path.relative_to(ROOT)}:{node.lineno}")
    assert reads == []
    # Fuera de providers/ nadie habla directo con el backend de búsqueda.
    direct = [
        str(p.relative_to(ROOT))
        for p in sorted((APP / "services").rglob("*.py"))
        if "backend.search(" in p.read_text()
    ]
    assert direct == []
```

**Orden (rojo que demuestra la fuga):**
- **1a.** Agrega solo `is_publishable_phone` en `personal_data.py` (sin tocar `web_search.py`) y commitéalo:
  `git commit --only -m "feat(teléfono): regla de teléfono publicable hacia terceros" -- backend/app/services/personal_data.py`.
- **1b.** Copia el archivo de tests y registra el rojo con el comando de abajo. El rojo es válido solo si sale
  con código **1** (no 2 ni 4), la salida **no** contiene `ImportError`, y fallan por `AssertionError` exactamente
  `test_mobile_of_a_person_never_reaches_the_search_engine`, `test_unclassified_phone_never_reaches_the_search_engine`,
  `test_resolver_flow_with_a_mobile_never_reaches_the_search_engine` y `test_no_external_provider_takes_a_phone_without_the_guard`,
  mientras pasan `test_publishable_phone_only_positive_landline`, `test_corporate_landline_is_used_in_the_query`,
  `test_resolver_flow_with_a_landline_uses_it_in_the_query` y `test_only_the_phone_template_carries_the_phone`.
  Si no se cumple, `bloqueo.md` y PARA.
- **1c.** Cambia `web_search.py` y registra el verde.

**Rojo:**

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga 1 --rojo '~/bin/carga-segura lf-tel-1 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_phone_external_query.py -m "not e2e and not perf and not docker"'
```

Commit del test en rojo: `git commit --only -m "test(teléfono): el celular de una persona no sale al buscador" -- tests/test_phone_external_query.py`.

**Verde** (después del código; mismo comando sin `--rojo`), más la regresión de lo que toca:

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga 1 '~/bin/carga-segura lf-tel-1 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_phone_external_query.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 1 '~/bin/carga-segura lf-tel-1r -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_providers.py tests/test_website_resolver.py tests/test_personal_data_rule.py tests/test_personal_data_flag.py -m "not e2e and not perf and not docker"'
```

`tests/test_providers.py::test_find_official_site_candidates_returns_hits_and_uses_phone_query` usa un fijo
(`+56 72 222 1234`) y debe seguir en verde sin editarlo. Commit del código:
`git commit --only -m "fix(teléfono): solo un fijo de empresa va en la consulta al buscador web" -- backend/app/providers/web_search.py`.

## Tarea 2 — Documentación

1. En `docs/security.md`, agrega la subsección `### Teléfonos hacia buscadores web` dentro de
   `## Controles por vector`, justo antes de `## Decisiones aparcadas`. Contenido (máximo 10 líneas): el teléfono
   solo viaja a Brave/Google/Serper si `is_publishable_phone` lo da por fijo válido de empresa; un celular, un
   número sin clasificar o inválido no sale (falla cerrado, Ley 21.719); incluye literal la frase «el resolvedor usa
   el teléfono solo en local para puntuar»; la guarda la fija `tests/test_phone_external_query.py`; las claves de
   caché `search:*` creadas antes del arreglo pueden contener un celular y expiran solas por TTL
   (`cache_ttl_seconds`, 86400 s = 24 h por omisión).
2. En `docs/providers.md`, sección `## Notas de seguridad`, agrega la viñeta: «Búsqueda web: el teléfono solo
   entra en la consulta (y en la clave de caché `search:`) si `is_publishable_phone` lo da por fijo de empresa».

Verificación:

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga 2 'bash -c "grep -q \"^### Teléfonos hacia buscadores web\" docs/security.md && grep -A14 \"^### Teléfonos hacia buscadores web\" docs/security.md | grep -q is_publishable_phone && grep -A14 \"^### Teléfonos hacia buscadores web\" docs/security.md | grep -qi celular && grep -A14 \"^### Teléfonos hacia buscadores web\" docs/security.md | grep -q \"solo en local para puntuar\" && grep -A14 \"^## Notas de seguridad\" docs/providers.md | grep -q is_publishable_phone"'
```

Commit: `git commit --only -m "docs(seguridad): qué teléfonos pueden ir a un buscador web" -- docs/security.md docs/providers.md`.

## Tarea 3 — Cierre

```
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 '~/bin/carga-segura lf-tel-suite -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 '~/bin/carga-segura lf-tel-ruff -- .venv/bin/python -m ruff check backend tests scripts'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 '~/bin/carga-segura lf-tel-fmt -- .venv/bin/python -m ruff format --check backend tests scripts'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 '~/bin/carga-segura lf-tel-fuzz -- red-team-fuzzer .'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 '~/bin/carga-segura lf-tel-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 'bash -c "! grep -nE \"CARGA_(MAX|MIN)_[A-Z_]*=[0-9]\" .superpowers/minimax/lead-finder-telefono-sin-fuga/verificacion.txt"'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 'bash -c "! git log c974d81..HEAD --format=%B%an%ae -- backend tests docs | grep -iE \"co-authored-by|generated with|signed-off-by|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 'bash -c "test -z \"$(git diff --name-only c974d81..HEAD | grep -vE \"^(backend/app/services/personal_data.py|backend/app/providers/web_search.py|tests/test_phone_external_query.py|docs/security.md|docs/providers.md|\.superpowers/)\")\""'
bash $S/verificar.sh lead-finder-telefono-sin-fuga 3 'bash -c "test -z \"$(git status --short -- backend tests docs)\""'
```

## Crítica previa

Crítica Opus del 3-dic-2026 (9 objeciones) aplicada: test del flujo real por el resolvedor (celular y fijo), aserciones de tipo de `parse_phone` (comprobadas antes de sellar), sin el falso argumento del ciclo de importación, ubicación exacta y verificación por contenido de la doc, viñeta en `docs/providers.md`, tests existentes revisados, guarda de arquitectura con `posonlyargs`/`vararg`/`kwarg` y sin llamadas directas a `backend.search(` en `services/`, y la consulta final a `is_personal_contact` documentada como defensa ante cambios de la regla. Segunda crítica Opus (6 objeciones) aplicada: rojo con el helper ya presente y fallos por `AssertionError`, atribución solo en commits del constructor, claves de caché previas declaradas, guarda AST sin lecturas de `.phone` en `providers/` y `services/meta` (el arquitecto verificó cero con grep), frase fija en la doc y aserción útil en el test del celular.

Ensayo del arquitecto antes de sellar (3-dic-2026): el archivo de tests de este plan, corrido fuera del repo con el helper de 1a simulado y el web_search.py actual, da exactamente el rojo de 1b (4 failed por AssertionError, 4 passed, código 1). Se sella con ARQ_CRITICA_PLAN=0 tras dos críticas Opus aplicadas.

## Fuera de alcance

- `website_resolver.py`, el uso local del teléfono para puntuar y cualquier otro proveedor.
- Correos: la auditoría del 3-dic-2026 no encontró salidas a terceros.
- Claves `search:*` ya guardadas en Redis con un celular: expiran por TTL (24 h por omisión); no se borran en
  este carril. Si César quiere borrarlas antes, es un paso operativo del arquitecto en producción
  (`SCAN` de `search:*` con `+569`), con su autorización.
- Push, PR y CI: los hace el arquitecto. Docker y `make test-caddy`.

PLAN_LISTO
