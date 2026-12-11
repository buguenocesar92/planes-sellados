# Plan md-crud-publico — `publicWritable` abre solo el alta, nunca PATCH, DELETE ni el lote

Worktree `~/ai-worktrees/hefesto-md-crud-lecturas` · rama `fix/md-crud-lecturas` · base `6d8f684`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- Hallazgo de dev-2a (confirmado leyendo el código): `_write_dependencies` (`data-py/src/hefesto_crud/factory.py:221-240`)
  arma UNA lista `writes` (`factory.py:345`) que se aplica igual a las cuatro escrituras: `POST /batch-ingest`
  (`factory.py:442`), `POST /` (`:472`), `PATCH /{id}` (`:485`) y `DELETE /{id}` (`:510`). Con
  `security.publicWritable: true` y sin `auth_dep`, ninguna de las cuatro exige autenticación (`factory.py:232`).
- El dueño de esas peticiones anónimas sale de `owner_of(None)` (`_no_principal`, `factory.py:251-253`). El patrón
  documentado y testeado para formularios públicos es un `owner_of` que devuelve un dueño fijo
  (`data-py/tests/test_hefesto_crud_dueno.py:213-222`: `return "publico"`). Con eso **cualquier anónimo puede editar o
  borrar todos los registros públicos de otros** conociendo o enumerando su id (`PATCH`/`DELETE /{id}`), y además
  cargar 5000 filas por petición en `batch-ingest`. Es IDOR + abuso de escritura masiva.
- `publicWritable` existe para formularios públicos de alta (el dorado `schemas/modulos/ficha_comercio.ui.schema.json:13`).
  Editar, borrar o cargar en lote nunca es un caso público.
- README: `data-py/README.md:230` dice «en toda escritura (salvo `security.publicWritable: true`)» y `:248` describe
  `owner_of(None)` para `publicWritable`; hay que precisar que solo aplica al alta.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es separar una lista de dependencias en dos (alta pública vs.
  resto de escrituras); no hay variantes de comportamiento que justifiquen un patrón.

## Contrato nuevo

- `POST /` (alta individual) es la **única** ruta a la que aplica `publicWritable`: sin cambios respecto de hoy
  (sin `auth_dep` y con `publicWritable` no exige autenticación; con `auth_dep` la usa; dueño por `owner_of`).
- `PATCH /{id}`, `DELETE /{id}` y `POST /batch-ingest` exigen **siempre** autenticación, tenga o no el manifiesto
  `publicWritable`: `Depends(auth_dep)` si se entregó; si no, `401 {"detail": "auth_required"}` (`_auth_required`),
  y en ese caso `owner_of` **no se llama**.
- Orden de dependencias en las cuatro escrituras se mantiene: autenticación → step-up (si `stepUpMfa`) → tope de
  cuerpo. Es decir, una petición anónima a `batch-ingest` con cuerpo gigante da 401, no 413.
- Implementación sugerida (libre en el detalle): `_write_dependencies(manifest, auth_dep, step_up_dep, *, allow_public: bool)`
  y dos listas, `create_writes` (con `allow_public=True`) para `POST /` y `writes` (con `allow_public=False`) para
  las otras tres. El docstring de `build_crud_router` (`factory.py:324-341`) y el de `_write_dependencies` se
  actualizan para decirlo.

## Tarea 1 — PATCH, DELETE y batch-ingest exigen autenticación aunque el manifiesto sea `publicWritable`

Archivo nuevo `data-py/tests/test_hefesto_crud_publico.py` con exactamente estos tests (copiar tal cual):

```python
"""`publicWritable` abre solo el alta individual: editar, borrar y el lote exigen autenticación."""

from pathlib import Path
from typing import Any

from fastapi import FastAPI, HTTPException, Request
from fastapi.testclient import TestClient

from hefesto_crud.factory import MAX_BODY_BYTES, build_crud_router
from hefesto_crud.repository import InMemoryRepository

MOD = Path(__file__).resolve().parents[2] / "schemas" / "modulos"
NOW = "2026-11-26T12:00:00Z"
FICHA: dict[str, Any] = {
    "rut": "12.345.678-5",
    "sku": "ABC-1234",
    "categoria": "almacen",
    "abre_en": "2026-11-26T08:00:00-03:00",
    "cierra_en": "2026-11-26T20:00:00-03:00",
    "despacho": False,
}
SIN_AUTH = {"detail": "auth_required"}


def total(repo: InMemoryRepository, scope: str | None) -> int:
    return repo.list(scope=scope, filters={}, search=None, sort=None, offset=0, limit=10)[1]


def make(**kw: Any) -> tuple[TestClient, InMemoryRepository]:
    repo = InMemoryRepository()
    app = FastAPI()
    app.include_router(
        build_crud_router(
            MOD / "ficha_comercio.ui.schema.json", lambda: repo, clock=lambda: NOW, **kw
        ),
        prefix="/x",
    )
    return TestClient(app), repo


def auth(request: Request) -> dict[str, str]:
    usuario = request.headers.get("x-usuario")
    if not usuario:
        raise HTTPException(status_code=401, detail="sin_sesion")
    return {"tenant": f"tienda-{usuario}"}


def test_alta_publica_sigue_abierta_sin_auth() -> None:
    c, repo = make(owner_of=lambda _p: "publico")
    assert c.post("/x/", json=FICHA).status_code == 201
    assert total(repo, "publico") == 1


def test_anonimo_no_edita_ni_borra_registros_publicos() -> None:
    vistos: list[Any] = []

    def publico(principal: Any) -> str:
        vistos.append(principal)
        return "publico"

    c, repo = make(owner_of=publico)
    rid = repo.insert(dict(FICHA), scope="publico")["id"]
    r = c.patch(f"/x/{rid}", json={"sku": "HAK-0001"})
    assert (r.status_code, r.json()) == (401, SIN_AUTH)
    r = c.delete(f"/x/{rid}")
    assert (r.status_code, r.json()) == (401, SIN_AUTH)
    guardado = repo.get(rid, scope="publico")
    assert guardado is not None and guardado["sku"] == "ABC-1234"
    assert vistos == []


def test_anonimo_no_carga_lotes_en_manifiesto_publico() -> None:
    c, repo = make(owner_of=lambda _p: "publico")
    r = c.post("/x/batch-ingest", json={"rows": [FICHA]})
    assert (r.status_code, r.json()) == (401, SIN_AUTH)
    assert total(repo, None) == 0


def test_lote_anonimo_gigante_da_401_antes_que_413() -> None:
    c, _ = make(owner_of=lambda _p: "publico")
    grande = dict(FICHA, sku="A" * MAX_BODY_BYTES)
    assert c.post("/x/batch-ingest", json={"rows": [grande]}).status_code == 401


def test_con_auth_dep_editar_y_borrar_pasan_por_la_sesion_y_el_dueno() -> None:
    c, repo = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    rid = repo.insert(dict(FICHA), scope="tienda-ana")["id"]
    assert c.patch(f"/x/{rid}", json={"sku": "X"}).json() == {"detail": "sin_sesion"}
    assert c.delete(f"/x/{rid}").json() == {"detail": "sin_sesion"}
    assert c.post("/x/batch-ingest", json={"rows": [FICHA]}).json() == {"detail": "sin_sesion"}
    bea = {"x-usuario": "bea"}
    assert c.patch(f"/x/{rid}", json={"sku": "X"}, headers=bea).status_code == 404
    assert c.delete(f"/x/{rid}", headers=bea).status_code == 404
    ana = {"x-usuario": "ana"}
    assert c.patch(f"/x/{rid}", json={"sku": "XYZ-9999"}, headers=ana).status_code == 200
    assert c.post("/x/batch-ingest", json={"rows": [FICHA]}, headers=ana).json()["accepted"] == 1
    assert c.delete(f"/x/{rid}", headers=ana).status_code == 204


def test_con_auth_dep_el_alta_publica_usa_la_sesion() -> None:
    c, repo = make(auth_dep=auth, owner_of=lambda p: p["tenant"])
    assert c.post("/x/", json=FICHA).json() == {"detail": "sin_sesion"}
    assert c.post("/x/", json=FICHA, headers={"x-usuario": "ana"}).status_code == 201
    assert total(repo, "tienda-ana") == 1
```

Si `FICHA` no valida contra `ficha_comercio.ui.schema.json` (campos obligatorios distintos), **ajustar solo el
diccionario `FICHA`** con los datos válidos que ya usa `data-py/tests/test_hefesto_crud_seguridad.py` (constante
`FICHA`) y dejar constancia en `reporte.md`; las aserciones no se tocan.

Rojo: antes del cambio fallan al menos `test_anonimo_no_edita_ni_borra_registros_publicos`,
`test_anonimo_no_carga_lotes_en_manifiesto_publico` y `test_lote_anonimo_gigante_da_401_antes_que_413`.

Tests existentes que este cambio contradice (autorizado ajustarlos, solo estas líneas):
- `data-py/tests/test_hefesto_crud_seguridad.py`, `test_cuerpo_sobre_el_tope_es_413`: la línea
  `assert c.post("/x/batch-ingest", json={"rows": [grande]}).status_code == 413` pasa a usar un router con
  `auth_dep` (p. ej. `make("ficha_comercio", auth_dep=lambda: None, owner_of=dueno)`), de modo que siga probando el 413
  del lote. El resto del test no cambia.
- Cualquier otro test que hoy haga PATCH/DELETE/batch-ingest anónimo sobre `ficha_comercio` sin `auth_dep`: darle
  `auth_dep=lambda: None` conservando lo que prueba, y listarlo en `reporte.md`. No se borra ningún test.

Verificación:
- `bash $S/verificar.sh md-crud-publico 1 --rojo 'cd data-py && uv run pytest tests/test_hefesto_crud_publico.py -q'`
  (antes del cambio en `factory.py`).
- `bash $S/verificar.sh md-crud-publico 1 'cd data-py && uv run pytest -q'` (suite completa en verde).

## Tarea 2 — README

`data-py/README.md`: en la tabla (`:230`) y en el párrafo de `owner_of` (`:248`) dejar claro que `publicWritable`
abre **solo** `POST /` (alta individual) y que `PATCH`, `DELETE` y `batch-ingest` exigen siempre `auth_dep`
(`401 auth_required` si falta). Una frase basta en cada lugar.

Verificación: `bash $S/verificar.sh md-crud-publico 2 'cd data-py && uv run pytest tests/test_readme_crud.py -q && grep -q "batch-ingest" README.md'`.

## Tarea final

- `bash $S/verificar.sh md-crud-publico final 'cd data-py && uv run pytest -q && uv run ruff check . && uv run ruff format --check . && uv run mypy src'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales por tarea, mensajes en español, sin atribución a IA. **Sin push** (CI de Hefesto en pausa).

## Fuera de alcance

- El esquema del contrato (`schemas/core/*`) y los manifiestos dorados: no se tocan.
- Rate limiting del alta pública (lo pone el host); semántica de `auth_dep` que acepte anónimos (responsabilidad del
  llamador).
- Cualquier archivo fuera de `data-py/src/hefesto_crud/factory.py`, `data-py/tests/` y `data-py/README.md`.

PLAN_LISTO
