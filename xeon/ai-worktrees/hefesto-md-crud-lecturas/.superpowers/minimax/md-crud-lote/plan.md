# Plan md-crud-lote — batch-ingest no parsea el cuerpo antes de autenticar

Worktree `~/ai-worktrees/hefesto-md-crud-lecturas` · rama `fix/md-crud-lecturas` · base `8e932fe`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- Hallazgo H-2 de dev-41 (verificado por él: `{` sin sesión → 422, no 401). `batch_ingest`
  (`data-py/src/hefesto_crud/factory.py`, ruta `@router.post("/batch-ingest", dependencies=writes)`) declara
  `body: BatchIngestBody`. FastAPI lee y parsea el cuerpo completo de un parámetro de cuerpo ANTES de resolver las
  dependencias de la ruta, así que `auth_dep`/`_auth_required` y `_limit_body` (tope de 1 MB) llegan tarde: un anónimo
  hace que el servidor parsee JSON arbitrario (DoS de memoria/CPU) y además recibe 422 en vez de 401 (oráculo de
  esquema).
- `create_record` y `update_record` ya leen el cuerpo a mano con `await request.json()` dentro del endpoint: es el
  patrón a seguir.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? **No.** Es el mismo patrón ya usado por `create_record`/`update_record`.

## Contrato

- `batch_ingest` deja de declarar `body: BatchIngestBody`; recibe `request: Request` y, ya pasadas las dependencias
  (auth → step-up → `_limit_body`), hace:
  1. `payload = await request.json()`; si lanza `json.JSONDecodeError` o `UnicodeDecodeError` →
     `_error_response([{"field": "", "rule": "type"}])` (422, mismo formato que `create_record`).
  2. `body = BatchIngestBody.model_validate(payload)`; si lanza `PydanticValidationError` →
     `_error_response(_pydantic_errors(exc))` (422).
  3. El resto (tope `MAX_BATCH_ROWS`, validación por fila, inserción) no cambia.
- Con autenticación válida, los casos que hoy dan 422 siguen dando 422 (p. ej. `{"filas": []}`,
  `test_hefesto_crud_router.py:188`). La forma exacta del cuerpo de error puede cambiar del 422 nativo de FastAPI al
  formato `{"detail": {"errors": [...]}}` del router; si algún test existente compara ese cuerpo exacto, se actualiza
  al nuevo formato (autorizado, solo esas aserciones) y se lista en `reporte.md`.
- OpenAPI: se pierde el esquema del cuerpo en la doc generada; aceptado (mismo caso que `POST /` y `PATCH`).

## Tarea 1 — el lote autentica antes de leer el cuerpo

Archivo nuevo `data-py/tests/test_hefesto_crud_lote.py`, exactamente así:

```python
"""`batch-ingest` autentica antes de leer o parsear el cuerpo."""

from pathlib import Path
from typing import Any

from fastapi import FastAPI, HTTPException, Request
from fastapi.testclient import TestClient

from hefesto_crud.factory import MAX_BODY_BYTES, build_crud_router
from hefesto_crud.repository import InMemoryRepository

MOD = Path(__file__).resolve().parents[2] / "schemas" / "modulos"
NOW = "2026-11-26T12:00:00Z"
REMATE: dict[str, Any] = {
    "titulo": "Panadería cierre 50% dcto",
    "descuento_pct": 50,
    "ticket_estimado_clp": 3500,
    "coordenadas": {"lat": -34.07, "lng": -70.73},
    "expira_en": "2026-11-26T20:00:00-03:00",
}
ANA = {"x-usuario": "ana"}


def auth(request: Request) -> dict[str, str]:
    if not request.headers.get("x-usuario"):
        raise HTTPException(status_code=401, detail="sin_sesion")
    return {"tenant": "hogar-ana"}


def make(slug: str = "onboarding_hogar", **kw: Any) -> TestClient:
    repo = InMemoryRepository()
    app = FastAPI()
    app.include_router(
        build_crud_router(MOD / f"{slug}.ui.schema.json", lambda: repo, clock=lambda: NOW, **kw),
        prefix="/x",
    )
    return TestClient(app)


def _post(c: TestClient, body: bytes, headers: dict[str, str] | None = None) -> Any:
    return c.post(
        "/x/batch-ingest",
        content=body,
        headers={"content-type": "application/json", **(headers or {})},
    )


def test_json_roto_sin_sesion_es_401_no_422() -> None:
    c = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    r = _post(c, b"{")
    assert (r.status_code, r.json()) == (401, {"detail": "sin_sesion"})


def test_json_roto_sin_auth_dep_es_401_auth_required() -> None:
    c = make(owner_of=lambda _p: "x")
    r = _post(c, b"{")
    assert (r.status_code, r.json()) == (401, {"detail": "auth_required"})


def test_forma_invalida_sin_sesion_es_401() -> None:
    c = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    assert _post(c, b'{"filas": []}').status_code == 401


def test_cuerpo_gigante_sin_sesion_es_401() -> None:
    c = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    assert _post(c, b"[" + b"1," * (MAX_BODY_BYTES // 2) + b"1]").status_code == 401


def test_con_sesion_json_roto_es_422_tipo() -> None:
    c = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    r = _post(c, b"{", ANA)
    assert r.status_code == 422
    assert r.json() == {"detail": {"errors": [{"field": "", "rule": "type"}]}}


def test_con_sesion_forma_invalida_es_422() -> None:
    c = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    assert _post(c, b'{"filas": []}', ANA).status_code == 422
    assert _post(c, b"[1, 2]", ANA).status_code == 422


def test_con_sesion_cuerpo_gigante_es_413() -> None:
    c = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    r = _post(c, b"[" + b"1," * (MAX_BODY_BYTES // 2) + b"1]", ANA)
    assert (r.status_code, r.json()) == (413, {"detail": "payload_too_large"})


def test_con_sesion_lote_valido_sigue_funcionando() -> None:
    c = make("remate_cierre", auth_dep=auth, owner_of=lambda p: p["tenant"],
             step_up_dep=lambda: None)
    r = c.post("/x/batch-ingest", json={"rows": [REMATE]}, headers=ANA)
    assert r.status_code == 200
    assert r.json() == {"accepted": 1, "rejected": []}
```

Si `REMATE` no valida en `remate_cierre` con `NOW` (p. ej. `expira_en` debe ser futura respecto del reloj), copiar los
valores de la constante `REMATE` de `data-py/tests/test_hefesto_crud_router.py` y anotarlo en `reporte.md`; las
aserciones no cambian.

Rojo (comprobado por el arquitecto): antes del cambio fallan exactamente `test_json_roto_sin_sesion_es_401_no_422`,
`test_json_roto_sin_auth_dep_es_401_auth_required` y `test_con_sesion_json_roto_es_422_tipo` (prueban que el JSON se
decodifica antes de autenticar). Los demás ya pasan y quedan como guardia de regresión.

Verificación:
- `bash $S/verificar.sh md-crud-lote 1 --rojo 'cd data-py && uv run pytest tests/test_hefesto_crud_lote.py -q'`
- `bash $S/verificar.sh md-crud-lote 1 'cd data-py && uv run pytest -q'`

## Tarea final

- `bash $S/verificar.sh md-crud-lote final 'cd data-py && uv run pytest -q && uv run ruff check . && uv run ruff format --check . && uv run mypy src'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commit local en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Rutas distintas de `batch-ingest`; README (el comportamiento con sesión no cambia); `data-py/.venv`.
- Cualquier archivo fuera de `data-py/src/hefesto_crud/factory.py` y `data-py/tests/`.

PLAN_LISTO
