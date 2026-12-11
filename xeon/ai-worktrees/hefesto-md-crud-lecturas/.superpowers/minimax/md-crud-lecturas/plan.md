# Plan md-crud-lecturas — lecturas autenticadas, campos `encrypt` fuera de toda respuesta y scope por dueño

Repo: `hefesto-scaffold` (entidad Hefesto). Worktree `/home/cesar/ai-worktrees/hefesto-md-crud-lecturas`, rama
`fix/md-crud-lecturas` desde `origin/develop` 5549530. Paquete: `data-py/src/hefesto_crud`. Spec:
`docs/superpowers/specs/2026-11-26-motor-declarativo-design.md` §6.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del worktree.

## Diagnóstico

Los tres hallazgos se reprodujeron contra el código de la base (5549530) con un script que monta
`build_crud_router(onboarding_hogar, repo, clock=...)` **sin ninguna dependencia** y un registro insertado en el
repositorio. Salida literal:

```
H1 sin auth_dep: POST 401 | GET /  200 | GET id 200
H2 detalle anonimo: {'id': '…', 'nombre_hogar': 'Casa Pérez', 'ingreso_mensual_clp': 1200000, 'emisor_principal': 'bci', 'tiene_vehiculo': False, 'tipo_combustible': None, 'km_por_litro': None}
H2 listado: [{'id': '…', 'nombre_hogar': 'Casa Pérez', 'tiene_vehiculo': False, 'tipo_combustible': None, 'km_por_litro': None}]
H3 firma get: (self, record_id: 'str') -> 'dict[str, Any] | None' list: ['self', 'filters', 'search', 'sort', 'offset', 'limit']
```

### Hallazgo 1 — lecturas sin autenticación (confirmado)

- `data-py/src/hefesto_crud/factory.py:265` (`@router.get("/")`) y `data-py/src/hefesto_crud/factory.py:353`
  (`@router.get("/{record_id}")`) no llevan `dependencies=`; las escrituras sí (`factory.py:330`, `:360`, `:373`,
  `:396` usan `dependencies=writes`, armadas en `_write_dependencies`, `factory.py:208-226`).
- El docstring lo declara como diseño: `factory.py:239-240` («Las lecturas no llevan dependencias propias»), y
  `data-py/README.md:232` lo repite.
- Un test existente **fija la vulnerabilidad**: `data-py/tests/test_hefesto_crud_seguridad.py:91-95`
  (`test_lecturas_no_exigen_auth_ni_step_up`). Hay que reemplazarlo, no conservarlo.
- `onboarding_hogar` (todos sus campos `pii`) queda legible por un anónimo: listado y detalle responden 200.

### Hallazgo 2 — el detalle y las respuestas de escritura devuelven campos `encrypt` (confirmado)

- `factory.py:246` calcula `hidden_in_lists` y solo `as_list_item` (`factory.py:262-263`) lo aplica.
- `as_read` (`factory.py:258-260`) devuelve el registro entero y lo usan el detalle (`factory.py:358`), la respuesta
  de crear (`factory.py:371`) y la de actualizar (`factory.py:394`).
- Un test existente fija la fuga: `data-py/tests/test_hefesto_crud_router.py:149`
  (`assert c.get(f"/x/{rid}").json()["ingreso_mensual_clp"] == 1200000`).
- Campos afectados hoy: `onboarding_hogar.ingreso_mensual_clp`, `onboarding_hogar.emisor_principal` y
  `ficha_comercio.contacto_nombre`.

### Hallazgo 3 — el repositorio no conoce dueño ni tenant: IDOR (confirmado)

- El contrato `CrudRepository` (`data-py/src/hefesto_crud/repository.py:18-37`) no recibe dueño en ningún método.
- `InMemoryRepository.get` (`repository.py:70-73`), `update` (`:75-81`), `delete` (`:83-85`) y `list` (`:87-113`)
  operan sobre todos los registros; `insert` (`:52-57`) e `insert_many` (`:59-68`) no guardan a quién pertenecen.
- El router llama `repo.get(record_id)` (`factory.py:355` y `:375`), `repo.update(record_id, changes)` (`:391`),
  `repo.delete(record_id)` (`:398`), `repo.list(...)` (`:314-320`), `repo.insert(...)` (`:370`) y
  `repo.insert_many(...)` (`:349`) sin ningún identificador de dueño: quien conozca o adivine un id lee, modifica
  o borra el registro de otro.
- No hay otros consumidores del contrato: `hefesto_crud` solo lo usan `data-py/tests/` y
  `tools/motor-declarativo/paridad.mjs` (que usa `hefesto_crud.paridad`, no el router ni el repositorio).

### Decisiones de diseño (cerradas; el constructor no las reabre)

1. **`public_read: bool = False` es un parámetro del router, no del manifiesto.** El contrato v1 tiene
   `security.publicWritable` pero no un equivalente de lectura, y no se cambia. Hace falta un flag explícito porque
   sin él solo quedan dos opciones malas: lecturas siempre públicas (lo de hoy) o imposibilidad de montar un catálogo
   público legítimo (`remate_cierre`, sin datos personales). Inferirlo de `publicWritable` sería incorrecto:
   `ficha_comercio` es `publicWritable: true` y tiene `rut` y `contacto_nombre` con `pii`.
2. **`public_read=True` con datos personales no se construye.** Si `manifest.security["pii"]` es verdadero o algún
   campo tiene `security.pii`, `build_crud_router` lanza `ValueError` (mensaje que contiene `public_read`). La regla
   «nunca en lectura pública» (Ley 21.719) queda en el código, no solo en el README.
3. **El dueño es un `scope: str` que entrega `owner_dep`.** `owner_dep` es una dependencia FastAPI del sistema que
   devuelve el identificador del dueño o tenant (texto no vacío). El router lo valida y lo pasa como argumento
   **solo por nombre y sin valor por defecto** a todos los métodos del repositorio: olvidarlo es un `TypeError`,
   no un acceso sin filtro.
4. **`owner_dep` es obligatorio para toda escritura, siempre, y para toda lectura salvo `public_read=True`.** Es
   más estricto que «obligatorio salvo `public_read`»: con `public_read=True` las lecturas van sin filtro
   (`scope=None`), pero las escrituras siguen acotadas al dueño. Abrir la lectura no puede abrir de paso el IDOR
   de escritura. Un catálogo global se monta con `owner_dep=lambda: "global"`, de forma explícita.
5. **Falla cerrado.** Sin `owner_dep`, o si devuelve algo que no es `str` no vacío: `403` con
   `{"detail": "owner_required"}`. Sin `auth_dep` en una lectura no pública: `401` con
   `{"detail": "auth_required"}` (misma función `_auth_required` que ya usan las escrituras).
6. **Orden de rechazo.** Autenticación (401) → step-up (403 `step_up_required`, solo escrituras) → tope de cuerpo
   (413, solo escrituras) → dueño (403 `owner_required`). Sale solo de cómo FastAPI resuelve: las dependencias del
   decorador (`dependencies=[...]`) van antes que las de los parámetros del endpoint. Por eso el dueño entra como
   **parámetro** del endpoint y la autenticación de lectura como `dependencies=`. Verificado con FastAPI 0.165.0.
7. **Registro de otro dueño → `404 not_found`**, con el mismo cuerpo que un id inexistente, también cuando el
   payload del `PATCH` es inválido (el `get` con scope va antes de validar, como hoy en `factory.py:375-377`).
8. **El dueño no viaja dentro del registro.** `InMemoryRepository` lo guarda aparte (el modelo `Read` es
   `extra="forbid"` y el dueño no es un campo del manifiesto). Los registros que devuelve el repositorio no traen
   ninguna clave de dueño.
9. **`scope=None` solo existe para lecturas** (`get`, `list`) y significa «sin filtro»; el router lo usa únicamente
   con `public_read=True`. En escrituras (`insert`, `insert_many`, `update`, `delete`) el tipo es `str` y
   `InMemoryRepository` lanza `ValueError` si recibe `None`, `""` o algo que no es `str`.
10. **Los campos `encrypt` se quitan en un solo lugar** (`as_read`), que usan todas las respuestas. Se siguen
    aceptando al escribir y se siguen guardando; el `PATCH` sigue fusionando con el registro guardado para validar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres arreglos de causa sobre código existente: agregar una
  dependencia a dos rutas, filtrar claves en una función y agregar un argumento a seis métodos de un `Protocol`
  que ya existe. Hay una sola implementación del repositorio y dos modos de lectura (pública o no): un `if` basta,
  no hay 3 casos concretos ni acoplamiento probado que justifique Strategy, Proxy o Decorator.

## Tarea 1 — Lecturas autenticadas, `public_read` y scope por dueño en router y repositorio (hallazgos 1 y 3)

Van juntas porque comparten la firma de `build_crud_router` y porque cambiar el contrato del repositorio sin el
router deja la batería en rojo.

**Archivos**

- Crear `data-py/tests/test_hefesto_crud_acceso.py` (contenido completo abajo, sin cambios).
- Modificar `data-py/src/hefesto_crud/repository.py` y `data-py/src/hefesto_crud/factory.py`.
- Ajustar fixtures de `data-py/tests/test_hefesto_crud_router.py`, `data-py/tests/test_hefesto_crud_seguridad.py`
  y `data-py/tests/test_hefesto_crud_batch_paridad.py` (diff exacto abajo).

**Paso 1 — test rojo primero.** Crear `data-py/tests/test_hefesto_crud_acceso.py` con exactamente este contenido:

```python
"""Control de acceso del router CRUD: lecturas autenticadas, dueño obligatorio y `public_read`."""

from pathlib import Path
from typing import Any

import pytest
from fastapi import FastAPI, HTTPException, Request
from fastapi.testclient import TestClient

from hefesto_crud.factory import build_crud_router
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
ONB: dict[str, Any] = {
    "nombre_hogar": "Casa Pérez",
    "ingreso_mensual_clp": 1200000,
    "emisor_principal": "bci",
    "tiene_vehiculo": False,
}
ANA = {"x-usuario": "ana", "x-dueno": "hogar-ana"}
BEA = {"x-usuario": "bea", "x-dueno": "hogar-bea"}
NO_ENCONTRADO = {"detail": "not_found"}
SIN_AUTH = {"detail": "auth_required"}
SIN_DUENO = {"detail": "owner_required"}


def allow() -> None:
    return None


def auth(request: Request) -> None:
    if not request.headers.get("x-usuario"):
        raise HTTPException(status_code=401, detail="sin_sesion")


def owner(request: Request) -> str:
    return request.headers.get("x-dueno", "")


def make(slug: str, **kw: Any) -> tuple[TestClient, InMemoryRepository]:
    repo = InMemoryRepository()
    app = FastAPI()
    app.include_router(
        build_crud_router(MOD / f"{slug}.ui.schema.json", lambda: repo, clock=lambda: NOW, **kw),
        prefix="/x",
    )
    return TestClient(app), repo


def _todas(c: TestClient, rid: str, payload: dict[str, Any], **kw: Any) -> list[Any]:
    """Una petición por cada operación del router."""
    return [
        c.get("/x/", **kw),
        c.get(f"/x/{rid}", **kw),
        c.post("/x/", json=payload, **kw),
        c.patch(f"/x/{rid}", json={}, **kw),
        c.delete(f"/x/{rid}", **kw),
        c.post("/x/batch-ingest", json={"rows": [payload]}, **kw),
    ]


# --- Hallazgo 1: las lecturas exigen autenticación y fallan cerrado -------------------------


def test_lecturas_sin_auth_dep_fallan_cerrado_401() -> None:
    c, repo = make("onboarding_hogar", owner_dep=owner)
    rid = repo.insert(dict(ONB), scope="hogar-ana")["id"]
    for r in (c.get("/x/", headers=ANA), c.get(f"/x/{rid}", headers=ANA)):
        assert r.status_code == 401
        assert r.json() == SIN_AUTH


def test_lecturas_pasan_por_la_auth_dep_entregada() -> None:
    c, repo = make("onboarding_hogar", auth_dep=auth, owner_dep=owner)
    rid = repo.insert(dict(ONB), scope="hogar-ana")["id"]
    for r in (c.get("/x/"), c.get(f"/x/{rid}")):
        assert r.status_code == 401
        assert r.json() == {"detail": "sin_sesion"}
    assert c.get("/x/", headers=ANA).json()["total"] == 1
    assert c.get(f"/x/{rid}", headers=ANA).status_code == 200


def test_public_writable_no_implica_lectura_publica() -> None:
    c, repo = make("ficha_comercio", owner_dep=owner)
    rid = repo.insert({"rut": "12.345.678-5"}, scope="hogar-ana")["id"]
    for r in (c.get("/x/", headers=ANA), c.get(f"/x/{rid}", headers=ANA)):
        assert r.status_code == 401
        assert r.json() == SIN_AUTH


def test_lecturas_no_exigen_step_up() -> None:
    c, repo = make("remate_cierre", auth_dep=allow, owner_dep=owner)
    rid = repo.insert(dict(REMATE), scope="hogar-ana")["id"]
    assert c.get("/x/", headers=ANA).status_code == 200
    assert c.get(f"/x/{rid}", headers=ANA).status_code == 200


def test_public_read_lee_sin_auth_ni_dueno() -> None:
    c, repo = make("remate_cierre", public_read=True)
    rid = repo.insert(dict(REMATE), scope="hogar-ana")["id"]
    repo.insert(dict(REMATE), scope="hogar-bea")
    assert c.get("/x/").json()["total"] == 2
    r = c.get(f"/x/{rid}")
    assert r.status_code == 200 and r.json()["id"] == rid


def test_public_read_no_abre_las_escrituras() -> None:
    c, repo = make("remate_cierre", public_read=True)
    rid = repo.insert(dict(REMATE), scope="hogar-ana")["id"]
    for r in _todas(c, rid, REMATE)[2:]:
        assert r.status_code == 401
        assert r.json() == SIN_AUTH
    c2, repo2 = make("remate_cierre", public_read=True, auth_dep=allow, step_up_dep=allow)
    rid2 = repo2.insert(dict(REMATE), scope="hogar-ana")["id"]
    for r in _todas(c2, rid2, REMATE)[2:]:
        assert r.status_code == 403
        assert r.json() == SIN_DUENO
    assert repo.list(scope=None, filters={}, search=None, sort=None, offset=0, limit=10)[1] == 1
    assert repo2.list(scope=None, filters={}, search=None, sort=None, offset=0, limit=10)[1] == 1


def test_public_read_con_datos_personales_no_se_construye() -> None:
    for slug in ("onboarding_hogar", "ficha_comercio"):
        with pytest.raises(ValueError, match="public_read"):
            build_crud_router(
                MOD / f"{slug}.ui.schema.json",
                InMemoryRepository,
                auth_dep=allow,
                owner_dep=owner,
                public_read=True,
            )


# --- Hallazgo 3: toda operación se acota al dueño (IDOR) -------------------------------------


def test_sin_owner_dep_toda_operacion_es_403() -> None:
    c, repo = make("onboarding_hogar", auth_dep=allow)
    rid = repo.insert(dict(ONB), scope="hogar-ana")["id"]
    for r in _todas(c, rid, ONB, headers=ANA):
        assert r.status_code == 403
        assert r.json() == SIN_DUENO
    assert repo.get(rid, scope="hogar-ana") is not None
    assert repo.list(scope=None, filters={}, search=None, sort=None, offset=0, limit=10)[1] == 1


@pytest.mark.parametrize("valor", ["", None, 7, ["hogar-ana"]])
def test_owner_dep_sin_dueno_valido_es_403(valor: Any) -> None:
    c, repo = make("onboarding_hogar", auth_dep=allow, owner_dep=lambda: valor)
    rid = repo.insert(dict(ONB), scope="hogar-ana")["id"]
    for r in _todas(c, rid, ONB):
        assert r.status_code == 403
        assert r.json() == SIN_DUENO
    assert repo.list(scope=None, filters={}, search=None, sort=None, offset=0, limit=10)[1] == 1


def test_sin_sesion_gana_el_401_al_403_del_dueno() -> None:
    c, repo = make("onboarding_hogar", auth_dep=auth)
    rid = repo.insert(dict(ONB), scope="hogar-ana")["id"]
    for r in _todas(c, rid, ONB):
        assert r.status_code == 401
        assert r.json() == {"detail": "sin_sesion"}


def test_registro_de_otro_dueno_es_404_en_get_patch_y_delete() -> None:
    c, repo = make("onboarding_hogar", auth_dep=auth, owner_dep=owner)
    creado = c.post("/x/", json=ONB, headers=ANA)
    assert creado.status_code == 201
    rid = creado.json()["id"]
    ajenas = [
        c.get(f"/x/{rid}", headers=BEA),
        c.patch(f"/x/{rid}", json={"nombre_hogar": "Casa Tomada"}, headers=BEA),
        # Un payload inválido tampoco delata que el registro existe (sería 422).
        c.patch(f"/x/{rid}", json={"es_admin": True}, headers=BEA),
        c.delete(f"/x/{rid}", headers=BEA),
    ]
    inexistentes = [
        c.get("/x/no-existe", headers=BEA),
        c.patch("/x/no-existe", json={"nombre_hogar": "Casa Tomada"}, headers=BEA),
        c.patch("/x/no-existe", json={"es_admin": True}, headers=BEA),
        c.delete("/x/no-existe", headers=BEA),
    ]
    for ajena, inexistente in zip(ajenas, inexistentes, strict=True):
        assert ajena.status_code == 404
        assert ajena.json() == NO_ENCONTRADO
        assert (inexistente.status_code, inexistente.content) == (404, ajena.content)
    guardado = repo.get(rid, scope="hogar-ana")
    assert guardado is not None and guardado["nombre_hogar"] == "Casa Pérez"
    assert c.get(f"/x/{rid}", headers=ANA).status_code == 200
    assert c.delete(f"/x/{rid}", headers=ANA).status_code == 204


def test_listado_solo_trae_lo_del_dueno() -> None:
    c, _ = make("onboarding_hogar", auth_dep=auth, owner_dep=owner)
    de_ana = {c.post("/x/", json=ONB, headers=ANA).json()["id"] for _ in range(2)}
    de_bea = c.post("/x/", json=dict(ONB, nombre_hogar="Casa Soto"), headers=BEA).json()["id"]
    lista_ana = c.get("/x/", headers=ANA).json()
    assert lista_ana["total"] == 2
    assert {i["id"] for i in lista_ana["items"]} == de_ana
    lista_bea = c.get("/x/", headers=BEA).json()
    assert (lista_bea["total"], [i["id"] for i in lista_bea["items"]]) == (1, [de_bea])
    otro = {"x-usuario": "caro", "x-dueno": "hogar-caro"}
    assert c.get("/x/", headers=otro).json() == {
        "items": [],
        "total": 0,
        "page": 1,
        "page_size": 25,
    }


def test_batch_ingest_queda_en_el_scope_del_dueno() -> None:
    c, _ = make("onboarding_hogar", auth_dep=auth, owner_dep=owner)
    r = c.post("/x/batch-ingest", json={"rows": [ONB, ONB]}, headers=ANA)
    assert r.json() == {"accepted": 2, "rejected": []}
    assert c.get("/x/", headers=ANA).json()["total"] == 2
    assert c.get("/x/", headers=BEA).json()["total"] == 0


def test_el_dueno_no_se_asigna_desde_el_payload() -> None:
    c, _ = make("onboarding_hogar", auth_dep=auth, owner_dep=owner)
    for clave in ("scope", "owner", "owner_id", "tenant_id"):
        r = c.post("/x/", json=dict(ONB, **{clave: "hogar-bea"}), headers=ANA)
        assert r.status_code == 422
        assert r.json()["detail"]["errors"] == [{"field": clave, "rule": "unknown_field"}]
    assert c.get("/x/", headers=BEA).json()["total"] == 0


def test_public_read_las_escrituras_siguen_acotadas_al_dueno() -> None:
    c, _ = make(
        "remate_cierre", public_read=True, auth_dep=auth, step_up_dep=allow, owner_dep=owner
    )
    rid = c.post("/x/", json=REMATE, headers=ANA).json()["id"]
    assert c.get(f"/x/{rid}").status_code == 200
    assert c.get("/x/").json()["total"] == 1
    r = c.patch(f"/x/{rid}", json={"descuento_pct": 99}, headers=BEA)
    assert (r.status_code, r.json()) == (404, NO_ENCONTRADO)
    r = c.delete(f"/x/{rid}", headers=BEA)
    assert (r.status_code, r.json()) == (404, NO_ENCONTRADO)
    assert c.get(f"/x/{rid}").json()["descuento_pct"] == 50
    assert c.patch(f"/x/{rid}", json={"descuento_pct": 20}, headers=ANA).status_code == 200
    assert c.delete(f"/x/{rid}", headers=ANA).status_code == 204


# --- El repositorio en memoria aplica el scope por sí mismo ----------------------------------


def test_repo_filtra_toda_operacion_por_scope() -> None:
    repo = InMemoryRepository()
    rid = repo.insert(dict(REMATE), scope="a")["id"]
    assert repo.insert_many([dict(REMATE), dict(REMATE)], scope="b") == 2
    assert repo.get(rid, scope="b") is None
    assert repo.update(rid, {"descuento_pct": 1}, scope="b") is None
    assert repo.delete(rid, scope="b") is False
    propio = repo.get(rid, scope="a")
    assert propio is not None and propio["descuento_pct"] == 50
    publico = repo.get(rid, scope=None)
    assert publico is not None and publico["id"] == rid

    def total(scope: str | None) -> int:
        return repo.list(scope=scope, filters={}, search=None, sort=None, offset=0, limit=10)[1]

    assert (total("a"), total("b"), total("c"), total(None)) == (1, 2, 0, 3)
    actualizado = repo.update(rid, {"descuento_pct": 20}, scope="a")
    assert actualizado is not None and actualizado["descuento_pct"] == 20
    assert repo.delete(rid, scope="a") is True
    assert total(None) == 2


def test_repo_no_devuelve_el_dueno_dentro_del_registro() -> None:
    repo = InMemoryRepository()
    creado = repo.insert(dict(REMATE), scope="a")
    assert set(creado) == set(REMATE) | {"id"}
    leido = repo.get(creado["id"], scope="a")
    assert leido is not None and set(leido) == set(REMATE) | {"id"}
    items, _ = repo.list(scope="a", filters={}, search=None, sort=None, offset=0, limit=10)
    assert set(items[0]) == set(REMATE) | {"id"}


@pytest.mark.parametrize("scope", [None, "", 7])
def test_repo_escribir_sin_scope_valido_lanza(scope: Any) -> None:
    repo = InMemoryRepository()
    rid = repo.insert(dict(REMATE), scope="a")["id"]
    with pytest.raises(ValueError):
        repo.insert(dict(REMATE), scope=scope)
    with pytest.raises(ValueError):
        repo.insert_many([dict(REMATE)], scope=scope)
    with pytest.raises(ValueError):
        repo.update(rid, {"descuento_pct": 1}, scope=scope)
    with pytest.raises(ValueError):
        repo.delete(rid, scope=scope)
    assert repo.list(scope=None, filters={}, search=None, sort=None, offset=0, limit=10)[1] == 1


def test_repo_el_scope_no_tiene_valor_por_defecto() -> None:
    repo = InMemoryRepository()
    with pytest.raises(TypeError):
        repo.insert(dict(REMATE))  # type: ignore[call-arg]
    with pytest.raises(TypeError):
        repo.get("x")  # type: ignore[call-arg]
    with pytest.raises(TypeError):
        repo.list(filters={}, search=None, sort=None, offset=0, limit=10)  # type: ignore[call-arg]
```

Rojo:

```bash
bash $S/verificar.sh md-crud-lecturas 1 --rojo 'cd data-py && uv run --frozen pytest -o addopts="" tests/test_hefesto_crud_acceso.py'
```

Salida esperada: `24 failed` (hoy por `TypeError: build_crud_router() got an unexpected keyword argument` y
`InMemoryRepository.insert() got an unexpected keyword argument 'scope'`); `verificar.sh` sale 0.

**Paso 2 — contrato del repositorio** (`data-py/src/hefesto_crud/repository.py`). Firmas exactas del `Protocol`
(las de `InMemoryRepository` son las mismas):

```python
@runtime_checkable
class CrudRepository(Protocol):
    def insert(self, record: dict[str, Any], *, scope: str) -> dict[str, Any]: ...

    def insert_many(self, records: builtins.list[dict[str, Any]], *, scope: str) -> int: ...

    def get(self, record_id: str, *, scope: str | None) -> dict[str, Any] | None: ...

    def update(
        self, record_id: str, changes: dict[str, Any], *, scope: str
    ) -> dict[str, Any] | None: ...

    def delete(self, record_id: str, *, scope: str) -> bool: ...

    def list(
        self,
        *,
        scope: str | None,
        filters: Mapping[str, object],
        search: tuple[tuple[str, ...], str] | None,
        sort: tuple[str, bool] | None,
        offset: int,
        limit: int,
    ) -> tuple[builtins.list[dict[str, Any]], int]: ...
```

Contrato (va también en el docstring del módulo o del `Protocol`):

- `scope` es el dueño o tenant. Es **solo por nombre y no tiene valor por defecto** en ningún método.
- Toda operación se limita a los registros de ese `scope`. Un registro de otro dueño se comporta como inexistente:
  `get` → `None`, `update` → `None` sin modificar nada, `delete` → `False` sin borrar nada, `list` no lo trae ni lo
  cuenta en el total.
- `scope=None` solo es válido en `get` y `list`, y significa «sin filtro» (lectura pública).
- Los registros devueltos no incluyen el dueño: solo los campos guardados más `id`.

`InMemoryRepository`:

- Guarda el dueño fuera del registro (por ejemplo `self._owners: dict[str, str]`, id → scope), bajo el mismo candado.
- `insert`, `insert_many`, `update` y `delete` lanzan `ValueError` si `scope` no es un `str` no vacío, **antes** de
  tocar el estado.
- `delete` de un registro propio borra también su entrada de dueño.
- Conserva lo demás: copias profundas, candado, `update` ignora la clave `id`, filtros/búsqueda/orden como hoy.

**Paso 3 — router** (`data-py/src/hefesto_crud/factory.py`). Firma exacta:

```python
def build_crud_router(
    schema_path: str | Path,
    repo_dep: Callable[..., CrudRepository],
    *,
    clock: Clock = utc_now_rfc3339,
    auth_dep: Callable[..., Any] | None = None,
    step_up_dep: Callable[..., Any] | None = None,
    owner_dep: Callable[..., Any] | None = None,
    public_read: bool = False,
) -> APIRouter:
```

Fragmentos críticos (forma verificada con FastAPI 0.165.0; los nombres privados pueden variar, el comportamiento no):

```python
def _owner_required() -> str:
    raise HTTPException(status_code=403, detail="owner_required")


def _scope_dependency(owner_dep: Callable[..., Any] | None) -> Callable[..., str]:
    if owner_dep is None:
        return _owner_required

    def resolve(owner: Annotated[Any, Depends(owner_dep)]) -> str:
        if not isinstance(owner, str) or not owner:
            raise HTTPException(status_code=403, detail="owner_required")
        return owner

    return resolve
```

Dentro de `build_crud_router`, después de `load_manifest`:

```python
    if public_read and _has_personal_data(manifest):  # security["pii"] o algún campo con security.pii
        raise ValueError("public_read no admite un manifiesto con datos personales (pii)")
    writes = _write_dependencies(manifest, auth_dep, step_up_dep)
    write_scope = _scope_dependency(owner_dep)
    reads: list[Any] = []
    read_scope: Callable[..., str | None] = _public_scope  # devuelve None
    if not public_read:
        reads.append(Depends(auth_dep if auth_dep is not None else _auth_required))
        read_scope = write_scope
    ...
    WriteScope = Annotated[str, Depends(write_scope)]
    ReadScope = Annotated[str | None, Depends(read_scope)]
```

Reglas del cableado:

- `GET /` y `GET /{record_id}`: `dependencies=reads` y un parámetro `scope: ReadScope` declarado **antes** de
  `repo: Repo`.
- `POST /`, `PATCH /{record_id}`, `DELETE /{record_id}`, `POST /batch-ingest`: conservan `dependencies=writes`
  (no se toca `_write_dependencies`) y reciben `scope: WriteScope` antes de `repo: Repo`.
- Toda llamada al repositorio pasa `scope=scope`: `repo.list(scope=scope, ...)`, `repo.get(record_id, scope=scope)`
  (detalle y `PATCH`), `repo.insert(..., scope=scope)`, `repo.insert_many(accepted_rows, scope=scope)`,
  `repo.update(record_id, changes, scope=scope)`, `repo.delete(record_id, scope=scope)`.
- El módulo sigue **sin** `from __future__ import annotations` (ver `factory.py:7-8`).
- Actualizar el docstring de `build_crud_router` (`factory.py:237-241`): ya no dice que las lecturas no llevan
  dependencias; describe `owner_dep` y `public_read`.
- En esta tarea **no** se toca `as_read`/`as_list_item` (es la Tarea 2).

**Paso 4 — fixtures de los tests existentes.** Aplicar este diff (`git apply` desde la raíz; si no aplica limpio,
hacer a mano exactamente los mismos cambios). Solo agrega dependencias permisivas explícitas (`owner_dep`) y el
`scope` a las llamadas directas al repositorio; reemplaza el test que fijaba la vulnerabilidad
(`test_lecturas_no_exigen_auth_ni_step_up`) por uno que exige 401, y endurece el de `ficha_comercio` (sin dueño →
403). Ninguna expectativa de seguridad se relaja.

```diff
--- a/data-py/tests/test_hefesto_crud_router.py
+++ b/data-py/tests/test_hefesto_crud_router.py
@@ -10,6 +10,7 @@
 ROOT = Path(__file__).resolve().parents[2]
 MOD = ROOT / "schemas" / "modulos"
 NOW = "2026-11-26T12:00:00Z"
+DUENO = "hogar-prueba"
 REMATE: dict[str, Any] = {
     "titulo": "Panadería cierre 50% dcto",
     "descuento_pct": 50,
@@ -43,6 +44,7 @@
             clock=lambda: NOW,
             auth_dep=lambda: None,
             step_up_dep=lambda: None,
+            owner_dep=lambda: DUENO,
         ),
         prefix="/x",
     )
--- a/data-py/tests/test_hefesto_crud_seguridad.py
+++ b/data-py/tests/test_hefesto_crud_seguridad.py
@@ -10,6 +10,7 @@
 ROOT = Path(__file__).resolve().parents[2]
 MOD = ROOT / "schemas" / "modulos"
 NOW = "2026-11-26T12:00:00Z"
+DUENO = "hogar-prueba"
 REMATE: dict[str, Any] = {
     "titulo": "Panadería cierre 50% dcto",
     "descuento_pct": 50,
@@ -37,6 +38,10 @@
     return None
 
 
+def dueno() -> str:
+    return DUENO
+
+
 def deny_step_up() -> None:
     raise HTTPException(status_code=403, detail="mfa_vencido")
 
@@ -53,17 +58,17 @@
 
 def test_remate_sin_auth_dep_toda_escritura_es_401() -> None:
     c, repo = make("remate_cierre")
-    rid = repo.insert(dict(REMATE))["id"]
+    rid = repo.insert(dict(REMATE), scope=DUENO)["id"]
     assert c.post("/x/", json=REMATE).status_code == 401
     assert c.patch(f"/x/{rid}", json={"descuento_pct": 20}).json() == {"detail": "auth_required"}
     assert c.delete(f"/x/{rid}").status_code == 401
     assert c.post("/x/batch-ingest", json={"rows": [REMATE]}).status_code == 401
-    assert repo.get(rid) is not None
+    assert repo.get(rid, scope=DUENO) is not None
 
 
 def test_remate_sin_step_up_dep_falla_cerrado_con_403() -> None:
     c, repo = make("remate_cierre", auth_dep=allow)
-    rid = repo.insert(dict(REMATE))["id"]
+    rid = repo.insert(dict(REMATE), scope=DUENO)["id"]
     for r in (
         c.post("/x/", json=REMATE),
         c.patch(f"/x/{rid}", json={"descuento_pct": 20}),
@@ -72,7 +77,8 @@
     ):
         assert r.status_code == 403
         assert r.json() == {"detail": "step_up_required"}
-    assert repo.get(rid)["descuento_pct"] == 50
+    guardado = repo.get(rid, scope=DUENO)
+    assert guardado is not None and guardado["descuento_pct"] == 50
 
 
 def test_remate_step_up_dep_que_niega_manda() -> None:
@@ -82,23 +88,28 @@
 
 
 def test_remate_con_auth_y_step_up_escribe() -> None:
-    c, _ = make("remate_cierre", auth_dep=allow, step_up_dep=allow)
+    c, _ = make("remate_cierre", auth_dep=allow, step_up_dep=allow, owner_dep=dueno)
     r = c.post("/x/", json=REMATE)
     assert r.status_code == 201
     assert c.delete(f"/x/{r.json()['id']}").status_code == 204
 
 
-def test_lecturas_no_exigen_auth_ni_step_up() -> None:
+def test_lecturas_exigen_auth_pero_no_step_up() -> None:
     c, repo = make("remate_cierre")
-    rid = repo.insert(dict(REMATE))["id"]
-    assert c.get("/x/").status_code == 200
-    assert c.get(f"/x/{rid}").status_code == 200
+    rid = repo.insert(dict(REMATE), scope=DUENO)["id"]
+    assert c.get("/x/").json() == {"detail": "auth_required"}
+    assert c.get(f"/x/{rid}").json() == {"detail": "auth_required"}
+    assert c.get("/x/").status_code == 401 and c.get(f"/x/{rid}").status_code == 401
+    c2, repo2 = make("remate_cierre", auth_dep=allow, owner_dep=dueno)
+    rid2 = repo2.insert(dict(REMATE), scope=DUENO)["id"]
+    assert c2.get("/x/").status_code == 200
+    assert c2.get(f"/x/{rid2}").status_code == 200
 
 
 def test_onboarding_exige_auth_pero_no_step_up() -> None:
     c, _ = make("onboarding_hogar")
     assert c.post("/x/", json=ONB).json() == {"detail": "auth_required"}
-    c2, _ = make("onboarding_hogar", auth_dep=allow)
+    c2, _ = make("onboarding_hogar", auth_dep=allow, owner_dep=dueno)
     assert c2.post("/x/", json=ONB).status_code == 201
 
 
@@ -107,21 +118,24 @@
         if request.headers.get("x-usuario") != "ana":
             raise HTTPException(status_code=401, detail="sin_sesion")
 
-    c, _ = make("onboarding_hogar", auth_dep=auth)
+    c, _ = make("onboarding_hogar", auth_dep=auth, owner_dep=dueno)
     assert c.post("/x/", json=ONB).json() == {"detail": "sin_sesion"}
     assert c.post("/x/", json=ONB, headers={"x-usuario": "ana"}).status_code == 201
 
 
-def test_ficha_public_writable_escribe_sin_dependencias() -> None:
-    c, _ = make("ficha_comercio")
+def test_ficha_public_writable_escribe_sin_auth_pero_con_dueno() -> None:
+    c, _ = make("ficha_comercio", owner_dep=dueno)
     assert c.post("/x/", json=FICHA).status_code == 201
+    sin_dueno, _ = make("ficha_comercio")
+    r = sin_dueno.post("/x/", json=FICHA)
+    assert r.status_code == 403 and r.json() == {"detail": "owner_required"}
 
 
 def test_cuerpo_sobre_el_tope_es_413() -> None:
     assert MAX_BODY_BYTES == 1_048_576
-    c, repo = make("ficha_comercio")
+    c, repo = make("ficha_comercio", owner_dep=dueno)
     grande = dict(FICHA, sku="A" * MAX_BODY_BYTES)
     r = c.post("/x/", json=grande)
     assert r.status_code == 413 and r.json() == {"detail": "payload_too_large"}
     assert c.post("/x/batch-ingest", json={"rows": [grande]}).status_code == 413
-    assert repo.list(filters={}, search=None, sort=None, offset=0, limit=10)[1] == 0
+    assert repo.list(scope=None, filters={}, search=None, sort=None, offset=0, limit=10)[1] == 0
--- a/data-py/tests/test_hefesto_crud_batch_paridad.py
+++ b/data-py/tests/test_hefesto_crud_batch_paridad.py
@@ -19,6 +19,7 @@
             lambda: repo,
             clock=lambda: "2026-11-26T12:00:00Z",
             auth_dep=lambda: None,
+            owner_dep=lambda: "hogar-prueba",
         )
     )
     fila = {
```

**Verificación (verde)**

```bash
bash $S/verificar.sh md-crud-lecturas 1 'cd data-py && uv run --frozen pytest -o addopts="" tests/test_hefesto_crud_acceso.py tests/test_hefesto_crud_router.py tests/test_hefesto_crud_seguridad.py tests/test_hefesto_crud_batch_paridad.py tests/test_hefesto_crud_factory.py && uv run --frozen mypy && uv run --frozen ruff check && uv run --frozen ruff format --check .'
```

Salida esperada: pytest sin fallos (los 24 de `test_hefesto_crud_acceso.py` en verde), `Success: no issues found`
de mypy, `All checks passed!` de ruff y ningún archivo por reformatear; exit 0.

**Criterios de aceptación**

- `test_hefesto_crud_acceso.py` queda byte a byte como en este plan y pasa completo.
- `GET /` y `GET /{id}` responden `401 auth_required` sin `auth_dep` salvo `public_read=True`.
- Sin `owner_dep` válido toda operación (salvo lecturas con `public_read=True`) responde `403 owner_required`.
- Registro de otro dueño: `404 not_found` en `GET`, `PATCH` y `DELETE`, idéntico al de un id inexistente; ausente
  del listado y de su `total`.
- `build_crud_router(..., public_read=True)` lanza `ValueError` para `onboarding_hogar` y `ficha_comercio`.
- Los tests existentes solo cambian según el diff del Paso 4.
- Commit local: `git commit --only -- data-py/src/hefesto_crud/factory.py data-py/src/hefesto_crud/repository.py data-py/tests/test_hefesto_crud_acceso.py data-py/tests/test_hefesto_crud_router.py data-py/tests/test_hefesto_crud_seguridad.py data-py/tests/test_hefesto_crud_batch_paridad.py`,
  mensaje en español con el porqué, sin atribución a ninguna IA.

## Tarea 2 — Los campos `encrypt` no salen en ninguna respuesta (hallazgo 2)

**Archivos**

- Crear `data-py/tests/test_hefesto_crud_cifrados.py` (contenido completo abajo, sin cambios).
- Modificar `data-py/src/hefesto_crud/factory.py` (`as_read`, `as_list_item`, `hidden_in_lists`).
- Modificar `data-py/tests/test_hefesto_crud_router.py` (el test que fijaba la fuga; diff abajo).

**Paso 1 — test rojo primero.** Crear `data-py/tests/test_hefesto_crud_cifrados.py`:

```python
"""Los campos `security.encrypt` no salen en ninguna respuesta del router."""

from pathlib import Path
from typing import Any

from fastapi import FastAPI
from fastapi.testclient import TestClient

from hefesto_crud.factory import build_crud_router
from hefesto_crud.repository import InMemoryRepository

MOD = Path(__file__).resolve().parents[2] / "schemas" / "modulos"
NOW = "2026-11-26T12:00:00Z"
DUENO = "hogar-prueba"
CIFRADOS = ("ingreso_mensual_clp", "emisor_principal")
ONB: dict[str, Any] = {
    "nombre_hogar": "Casa Pérez",
    "ingreso_mensual_clp": 1200000,
    "emisor_principal": "bci",
    "tiene_vehiculo": False,
}
FICHA: dict[str, Any] = {
    "rut": "12.345.678-5",
    "sku": "ABC-1234",
    "categoria": "almacen",
    "abre_en": "2026-11-26T08:00:00-03:00",
    "cierra_en": "2026-11-26T20:00:00-03:00",
    "despacho": False,
    "contacto_nombre": "Rosa Soto",
}


def make(slug: str) -> tuple[TestClient, InMemoryRepository]:
    repo = InMemoryRepository()
    app = FastAPI()
    app.include_router(
        build_crud_router(
            MOD / f"{slug}.ui.schema.json",
            lambda: repo,
            clock=lambda: NOW,
            auth_dep=lambda: None,
            owner_dep=lambda: DUENO,
        ),
        prefix="/x",
    )
    return TestClient(app), repo


def _sin_cifrados(texto: str) -> None:
    for prohibido in (*CIFRADOS, "1200000", "bci", "santander", "999999"):
        assert prohibido not in texto


def test_detalle_no_devuelve_campos_cifrados() -> None:
    c, repo = make("onboarding_hogar")
    rid = repo.insert(dict(ONB), scope=DUENO)["id"]
    r = c.get(f"/x/{rid}")
    assert r.status_code == 200
    assert r.json() == {
        "id": rid,
        "nombre_hogar": "Casa Pérez",
        "tiene_vehiculo": False,
        "tipo_combustible": None,
        "km_por_litro": None,
    }
    _sin_cifrados(r.text)


def test_crear_no_devuelve_campos_cifrados_pero_los_guarda() -> None:
    c, repo = make("onboarding_hogar")
    r = c.post("/x/", json=ONB)
    assert r.status_code == 201
    cuerpo = r.json()
    assert cuerpo["nombre_hogar"] == "Casa Pérez"
    _sin_cifrados(r.text)
    guardado = repo.get(cuerpo["id"], scope=DUENO)
    assert guardado is not None
    assert (guardado["ingreso_mensual_clp"], guardado["emisor_principal"]) == (1200000, "bci")


def test_actualizar_no_devuelve_campos_cifrados_pero_los_guarda() -> None:
    c, repo = make("onboarding_hogar")
    rid = repo.insert(dict(ONB), scope=DUENO)["id"]
    r = c.patch(f"/x/{rid}", json={"nombre_hogar": "Casa Soto"})
    assert r.status_code == 200 and r.json()["nombre_hogar"] == "Casa Soto"
    _sin_cifrados(r.text)
    r = c.patch(f"/x/{rid}", json={"ingreso_mensual_clp": 999999, "emisor_principal": "santander"})
    assert r.status_code == 200
    _sin_cifrados(r.text)
    guardado = repo.get(rid, scope=DUENO)
    assert guardado is not None
    assert (guardado["ingreso_mensual_clp"], guardado["emisor_principal"]) == (
        999999,
        "santander",
    )


def test_listado_y_lote_no_devuelven_campos_cifrados() -> None:
    c, _ = make("onboarding_hogar")
    r = c.post("/x/batch-ingest", json={"rows": [ONB]})
    assert r.json() == {"accepted": 1, "rejected": []}
    _sin_cifrados(r.text)
    listado = c.get("/x/")
    assert listado.json()["total"] == 1
    _sin_cifrados(listado.text)


def test_error_de_validacion_no_repite_el_valor_cifrado() -> None:
    c, _ = make("onboarding_hogar")
    r = c.post("/x/", json=dict(ONB, ingreso_mensual_clp=-1200000, emisor_principal="bci"))
    assert r.status_code == 422
    assert "1200000" not in r.text and "bci" not in r.text


def test_otro_manifiesto_con_campo_cifrado() -> None:
    c, repo = make("ficha_comercio")
    r = c.post("/x/", json=FICHA)
    assert r.status_code == 201
    rid = r.json()["id"]
    for texto in (r.text, c.get(f"/x/{rid}").text, c.get("/x/").text):
        assert "contacto_nombre" not in texto and "Rosa Soto" not in texto
    guardado = repo.get(rid, scope=DUENO)
    assert guardado is not None and guardado["contacto_nombre"] == "Rosa Soto"
```

Rojo:

```bash
bash $S/verificar.sh md-crud-lecturas 2 --rojo 'cd data-py && uv run --frozen pytest -o addopts="" tests/test_hefesto_crud_cifrados.py'
```

Salida esperada: `4 failed, 2 passed` (fallan detalle, crear, actualizar y `ficha_comercio`; el de listado/lote y
el de errores de validación ya pasan y quedan como guardas de regresión); `verificar.sh` sale 0.

**Paso 2 — código.** Una sola función da la forma pública de un registro y la usan **todas** las respuestas
(listado, detalle, crear, actualizar):

```python
    hidden = {f.name for f in manifest.fields if f.security.encrypt}

    def as_read(record: dict[str, Any]) -> dict[str, Any]:
        """Forma pública de un registro: nunca incluye los campos `encrypt`."""
        dumped: dict[str, Any] = read.model_validate(record).model_dump(mode="json")
        return {k: v for k, v in dumped.items() if k not in hidden}
```

- `as_list_item` desaparece (el listado usa `as_read`); no debe quedar ninguna ruta que devuelva un registro sin
  pasar por `as_read`.
- No cambia qué se acepta ni qué se guarda: `POST`/`PATCH`/`batch-ingest` siguen recibiendo y persistiendo los
  campos `encrypt`, y el `PATCH` sigue fusionando con el registro guardado completo para validar.
- No se agregan logs ni se devuelve el valor rechazado en los errores (hoy solo salen pares `field`/`rule`).

**Paso 3 — test existente que fijaba la fuga:**

```diff
--- a/data-py/tests/test_hefesto_crud_router.py
+++ b/data-py/tests/test_hefesto_crud_router.py
@@ -142,13 +142,15 @@
     assert r.json()["detail"]["errors"] == [{"field": "despacho", "rule": "type"}]
 
 
-def test_listado_no_expone_campos_cifrados() -> None:
+def test_ni_listado_ni_detalle_exponen_campos_cifrados() -> None:
     c, _ = _client("onboarding_hogar")
     rid = c.post("/x/", json=ONB).json()["id"]
     item = c.get("/x/").json()["items"][0]
     assert "ingreso_mensual_clp" not in item and "emisor_principal" not in item
     assert item["nombre_hogar"] == "Casa Pérez" and item["id"] == rid
-    assert c.get(f"/x/{rid}").json()["ingreso_mensual_clp"] == 1200000
+    detalle = c.get(f"/x/{rid}").json()
+    assert "ingreso_mensual_clp" not in detalle and "emisor_principal" not in detalle
+    assert detalle["nombre_hogar"] == "Casa Pérez" and detalle["id"] == rid
 
 
 def test_batch_ingest() -> None:
```

**Verificación (verde)**

```bash
bash $S/verificar.sh md-crud-lecturas 2 'cd data-py && uv run --frozen pytest -o addopts="" tests/test_hefesto_crud_cifrados.py tests/test_hefesto_crud_router.py tests/test_hefesto_crud_acceso.py tests/test_hefesto_crud_seguridad.py && uv run --frozen mypy && uv run --frozen ruff check && uv run --frozen ruff format --check .'
```

Salida esperada: pytest sin fallos (los 6 de `test_hefesto_crud_cifrados.py` en verde), mypy y ruff limpios; exit 0.

**Criterios de aceptación**

- Ninguna respuesta del router (`GET /`, `GET /{id}`, `POST /`, `PATCH /{id}`, `POST /batch-ingest`, errores 422)
  contiene `ingreso_mensual_clp`, `emisor_principal` ni `contacto_nombre`, ni sus valores.
- El repositorio sigue guardando esos campos (los tests lo comprueban con `repo.get(..., scope=DUENO)`).
- Commit local con `git commit --only -- data-py/src/hefesto_crud/factory.py data-py/tests/test_hefesto_crud_cifrados.py data-py/tests/test_hefesto_crud_router.py`.

## Tarea 3 — README: cómo montar el router

**Archivos**

- Crear `data-py/tests/test_readme_crud.py` (mismo patrón que `data-py/tests/test_readme_bom.py`).
- Modificar `data-py/README.md`, sección `## hefesto_crud: CRUD y validación desde el manifiesto`.

**Paso 1 — test rojo primero.** Crear `data-py/tests/test_readme_crud.py`:

```python
from pathlib import Path

README = Path(__file__).resolve().parents[1] / "README.md"


def _seccion_crud() -> str:
    texto = README.read_text(encoding="utf-8")
    inicio = texto.index("## hefesto_crud: CRUD y validación desde el manifiesto")
    return texto[inicio:]


def test_readme_documenta_el_montaje_seguro_del_router() -> None:
    seccion = _seccion_crud()
    for esperado in (
        "auth_dep=",
        "owner_dep=",
        "step_up_dep=",
        "public_read",
        "401 auth_required",
        "403 owner_required",
        "403 step_up_required",
        "404 not_found",
        "scope",
        "Ley 21.719",
        "ValueError",
    ):
        assert esperado in seccion, esperado


def test_readme_no_conserva_las_afirmaciones_viejas() -> None:
    seccion = _seccion_crud()
    assert "no llevan estas dependencias" not in seccion
    assert "nunca aparecen en los listados" not in seccion
```

Rojo:

```bash
bash $S/verificar.sh md-crud-lecturas 3 --rojo 'cd data-py && uv run --frozen pytest -o addopts="" tests/test_readme_crud.py'
```

Salida esperada: `2 failed`; `verificar.sh` sale 0.

**Paso 2 — README.** En `data-py/README.md`:

1. Reemplazar desde el bloque de ejemplo (el ```` ```python ```` que empieza en `README.md:203`, con
   `from fastapi import FastAPI` en `:204`) hasta la línea `README.md:232` inclusive («Las lecturas (`GET /`,
   `GET /{id}`) no llevan estas dependencias.») por este texto:

````markdown
```python
from fastapi import FastAPI

from hefesto_crud import InMemoryRepository, build_crud_router

repo = InMemoryRepository()  # en producción, una implementación de CrudRepository
app = FastAPI()
app.include_router(
    build_crud_router(
        "schemas/modulos/remate_cierre.ui.schema.json",
        lambda: repo,
        auth_dep=usuario_autenticado,  # lanza 401 si no hay sesión
        owner_dep=dueno_de_la_sesion,  # devuelve el id del dueño o tenant (texto no vacío)
        step_up_dep=mfa_reciente,  # lanza 403 si el MFA no es reciente
    ),
    prefix="/api/v1/remates",
)
```

### Cómo montar el router: `auth_dep`, `owner_dep`, `step_up_dep` y `public_read`

Las cuatro piezas son del sistema que monta el router; `hefesto_crud` solo decide cuándo
son obligatorias. Todo **falla cerrado**: lo que no se entrega se responde con un rechazo,
nunca con acceso.

| Parámetro | Qué entrega | Si falta |
|---|---|---|
| `auth_dep` | Dependencia FastAPI que lanza `401` si no hay sesión | `401 auth_required` en toda lectura (salvo `public_read=True`) y en toda escritura (salvo `security.publicWritable: true`) |
| `owner_dep` | Dependencia que devuelve el identificador del dueño o tenant de la petición: un texto no vacío **sacado de la sesión o del host, nunca del cuerpo ni de un parámetro que elija el cliente** | `403 owner_required` en toda escritura y en toda lectura (salvo las lecturas con `public_read=True`); igual si devuelve `""`, `None` o algo que no es texto |
| `step_up_dep` | Dependencia que lanza `403` si el MFA no es reciente | `403 step_up_required` en toda escritura de un manifiesto con `security.stepUpMfa: true` |
| `public_read` | `True` deja `GET /` y `GET /{id}` sin autenticación y sin filtro de dueño | Por defecto es `False`: las lecturas exigen `auth_dep` y `owner_dep` |

Orden en una escritura (`POST /`, `PATCH /{id}`, `DELETE /{id}`, `POST /batch-ingest`):
autenticación, step-up MFA, tope de cuerpo (más de `MAX_BODY_BYTES`, 1 MiB, responde
`413 payload_too_large`; también acota el costo de una regex lenta en el validador) y
dueño. En una lectura (`GET /`, `GET /{id}`): autenticación y dueño; las lecturas no piden
step-up.

**El dueño acota todas las operaciones (IDOR).** El router pasa el valor de `owner_dep`
como `scope` a cada método de `CrudRepository` (`insert`, `insert_many`, `get`, `update`,
`delete`, `list`), y la implementación tiene que filtrar por él: es un argumento
obligatorio, sin valor por defecto. Un registro de otro dueño responde `404 not_found`,
idéntico al de un id que no existe, para no revelar que existe; nunca `403`. El listado y
el `total` solo cuentan lo del dueño, y `batch-ingest` guarda las filas a su nombre. El
dueño no se puede fijar desde el payload: cualquier clave fuera del manifiesto se rechaza
con `unknown_field`. Solo las lecturas con `public_read=True` llaman al repositorio con
`scope=None` (sin filtro); las escrituras llevan siempre un dueño.

**`public_read` es una decisión explícita de quien monta, no del manifiesto.** El contrato
v1 tiene `publicWritable` pero no un equivalente para lectura, y `publicWritable: true` no
implica lectura pública. Con `public_read=True` las escrituras siguen exigiendo
autenticación, step-up y dueño como siempre.

**Nunca se monta en lectura pública un manifiesto con datos personales (Ley 21.719).** Si
el manifiesto tiene `security.pii: true` o algún campo con `security.pii: true`,
`build_crud_router(..., public_read=True)` lanza `ValueError` al construir el router: no
hay forma de publicar esos datos por descuido. Para exponer una vista pública de una
entidad con datos personales se define otro manifiesto sin esos campos.
````

2. En la tabla de endpoints (`README.md:239`), la fila de `GET /{id}` pasa a:
   ``| `GET /{id}` | Un registro del dueño (`404` si no existe o es de otro dueño) |``
3. La viñeta de `README.md:253-254` («Los campos con `security.encrypt` nunca aparecen en los listados…») pasa a:

```markdown
- Los campos con `security.encrypt` no salen en ninguna respuesta del router: ni en el
  listado, ni en el detalle, ni en la respuesta de crear o actualizar. Se aceptan al
  escribir y se guardan; Python no los cifra: eso le corresponde a la capa de persistencia.
```

El resto de la sección (endpoints, errores, límites, paridad) no cambia.

**Verificación (verde)**

```bash
bash $S/verificar.sh md-crud-lecturas 3 'cd data-py && uv run --frozen pytest -o addopts="" tests/test_readme_crud.py tests/test_readme_bom.py'
```

Salida esperada: `3 passed`; exit 0.

**Criterios de aceptación**

- El README documenta `auth_dep`, `owner_dep`, `step_up_dep` y `public_read`, los rechazos (`401 auth_required`,
  `403 owner_required`, `403 step_up_required`, `404 not_found` para registros ajenos) y que un manifiesto con
  `pii` nunca se monta en lectura pública (Ley 21.719, `ValueError` al construir).
- El README no afirma nada que el código no haga (el texto describe el comportamiento de las Tareas 1 y 2).
- Commit local con `git commit --only -- data-py/README.md data-py/tests/test_readme_crud.py`.

## Verificación final

Todo con `verificar.sh md-crud-lecturas final`, con el árbol commiteado (nada sin commit fuera de `.superpowers`).

Prerrequisitos del arnés de paridad (hoy **faltan** en este worktree: `core-rs/npm/validator-wasm/dist/` y
`packages/hefesto-php/vendor/`; ambos están en `.gitignore`):

```bash
bash $S/verificar.sh md-crud-lecturas final 'test -d core-rs/npm/validator-wasm/dist || bash core-rs/npm/validator-wasm/scripts/build.sh'
bash $S/verificar.sh md-crud-lecturas final 'test -f packages/hefesto-php/vendor/autoload.php || (cd packages/hefesto-php && composer install --no-interaction)'
```

Comandos de cierre, en este orden:

```bash
bash $S/verificar.sh md-crud-lecturas final 'cd data-py && uv run --frozen pytest -o addopts="" && uv run --frozen ruff check && uv run --frozen mypy && uv run --frozen bandit -r src'
bash $S/verificar.sh md-crud-lecturas final 'cd data-py && uv run --frozen ruff format --check .'
bash $S/verificar.sh md-crud-lecturas final 'node tools/motor-declarativo/paridad.mjs --json'
bash $S/verificar.sh md-crud-lecturas final 'red-team-fuzzer .'
bash $S/verificar.sh md-crud-lecturas final 'universal-pattern-detector --with-semgrep .'
```

Salidas esperadas:

- pytest: batería completa de `data-py` sin fallos (la base tiene 413 tests; con los 32 nuevos, 445 passed);
  ruff `All checks passed!`; mypy `Success: no issues found`; bandit sin hallazgos; exit 0.
- `ruff format --check .`: ningún archivo por reformatear (el CI de `data-py` lo exige).
- `paridad.mjs --json`: `"ok": true`, con los runtimes `rust-wasm`, `python` y `php`, y `"mismatches": []`; exit 0.
  Este plan no toca `validator.py` ni `paridad.py`: una divergencia aquí es un problema de entorno, se reporta.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: exit 0 (sin hallazgo ALTO). Un hallazgo
  ALTO sobre el diff se corrige; no se silencia ni se excluye el archivo.

Después del último comando y **antes de pedir la revisión**, quitar el entorno virtual que crea `uv run`
(`data-py/.venv`; está en `.gitignore` y se regenera solo): contiene un enlace simbólico a
`~/.local/share/uv/python/…` y la guarda de `claude-arquitecto.sh` («enlace simbólico fuera del repo») rechaza
`revisar` mientras exista. Ese paso no se registra con `verificar.sh`.

Criterios de cierre:

- Tres commits locales (uno por tarea), mensajes en español, sin atribución a ninguna IA.
- No se modifica nada de `~/.claude/skills/minimax-con-arquitecto-claude/`, ni `schemas/`, ni `core-rs/vectores/`.
- Los tres archivos de test nuevos coinciden con este plan; ningún test existente pierde aserciones salvo las dos
  que fijaban las vulnerabilidades (`test_hefesto_crud_seguridad.py:91-95` y `test_hefesto_crud_router.py:149`),
  reemplazadas por las del plan.

## Fuera de alcance

- Cambiar el contrato v1 del manifiesto (`*.ui.schema.json`, TypeSpec, `schema_sha256`, agregar `publicReadable`)
  o los vectores de `core-rs/vectores/v1/`.
- Persistencia SQL real: solo se cambia el `Protocol` y `InMemoryRepository`. Quien implemente un repositorio SQL
  deberá filtrar por `scope` en cada consulta.
- Cifrado en reposo de los campos `encrypt` (sigue siendo de la capa de persistencia).
- Autorización por rol dentro de un mismo dueño, auditoría/ARCOP, rate limiting.
- Los otros runtimes (Rust, Wasm, PHP, TypeScript) y `hefesto_data`.
- `git push`, PR, merge y CI remoto.

PLAN_LISTO
