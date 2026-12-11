# Plan md-crud-owner — el dueño sale del principal autenticado, nunca del request

Worktree `~/ai-worktrees/hefesto-md-crud-lecturas` · rama `fix/md-crud-lecturas` · base `2dafdcd`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- Hallazgo de dev-76 (confirmado leyendo el código): `build_crud_router` recibe `owner_dep` como **dependencia FastAPI
  independiente** de `auth_dep` (`data-py/src/hefesto_crud/factory.py:255-264`). `_scope_dependency`
  (`factory.py:238-248`) la resuelve con `Depends(owner_dep)` y solo valida que devuelva texto no vacío. Nada impide
  montar un `owner_dep(x_dueno: str = Header())` o `owner_dep(request: Request)` que lea el dueño de una cabecera
  elegida por el cliente: con eso vuelve el IDOR que cerró `fix/md-crud-lecturas` (cualquiera elige su `scope`).
- El README lo pide solo en texto (`data-py/README.md:231`: «sacado de la sesión o del host, nunca del cuerpo ni de
  un parámetro que elija el cliente»), sin ninguna barrera en código.
- Las escrituras ya dependen de `auth_dep` (`_write_dependencies`, `factory.py:208-226`) y las lecturas no públicas
  también (`factory.py:286-288`); el dueño, en cambio, no se deriva de ese principal.
- Tests que usan `owner_dep` hoy (todos se migran a `owner_of`): `data-py/tests/test_hefesto_crud_acceso.py`
  (fixture `owner(request)` en :44 lee `x-dueno` — justo el patrón prohibido), `test_hefesto_crud_seguridad.py:41`
  (`dueno()`), `test_hefesto_crud_router.py:47`, `test_hefesto_crud_cifrados.py:42`,
  `test_hefesto_crud_batch_paridad.py:22`, y `test_readme_crud.py:16` (exige `"owner_dep="` en el README).
- No hay usuarios de `owner_dep` fuera de `data-py/` (`git grep` vacío).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es cambiar un parámetro de dependencia por una función pura y
  validarla al construir; no hay tres variantes de comportamiento ni acoplamiento que desacoplar.

## Contrato nuevo (lo implementa la Tarea 1)

```python
def build_crud_router(
    schema_path: str | Path,
    repo_dep: Callable[..., CrudRepository],
    *,
    clock: Clock = utc_now_rfc3339,
    auth_dep: Callable[..., Any] | None = None,
    step_up_dep: Callable[..., Any] | None = None,
    owner_of: Callable[[Any], object] | None = None,
    public_read: bool = False,
) -> APIRouter: ...
```

- **`owner_dep` desaparece** (pasarlo da `TypeError` de Python por argumento inesperado; no se deja alias).
- `owner_of(principal)` es una **función pura de un argumento**: recibe lo que devolvió `auth_dep` en esa petición (o
  `None` si no hay `auth_dep`, caso `publicWritable` sin autenticación) y devuelve el identificador del dueño/tenant.
- El router arma internamente una dependencia `principal` = `Depends(auth_dep)` (o `lambda: None` si `auth_dep` es
  `None`) y el `scope` = `owner_of(principal)`. FastAPI cachea `auth_dep` por petición: se ejecuta **una sola vez**
  aunque también figure en `dependencies` de la ruta (test).
- Validación al construir (`_check_owner_of`, llamada en `build_crud_router` antes de armar rutas), **en este orden**:
  si `owner_of` no es `None`: (1) una instancia de `fastapi.params.Depends` → `ValueError` (mensaje de abajo);
  (2) no invocable → `TypeError` cuyo mensaje contenga `owner_of`; (3) su `inspect.signature` debe tener
  **exactamente un parámetro**, de tipo `POSITIONAL_ONLY` o `POSITIONAL_OR_KEYWORD`, **sin valor por defecto**, y cuya
  anotación (si es una clase; resuelve anotaciones en texto con `typing.get_type_hints` dentro de `try`) no sea
  subclase de `starlette.requests.HTTPConnection` (cubre `Request` y `WebSocket`), `starlette.responses.Response` ni
  `fastapi.BackgroundTasks`. Si no cumple → `ValueError` con un mensaje que empiece con
  `"owner_of debe ser una función pura de un argumento (el principal de auth_dep)"`.
- Resolución en cada petición (`_scope_dependency(owner_of, principal_dep)`):
  - `owner_of is None` → `403 owner_required` (como hoy con `owner_dep=None`).
  - Llama a `owner_of(principal)`. Si lanza `HTTPException`, se propaga tal cual. Cualquier otra excepción →
    `403 owner_required` **sin** incluir el mensaje de la excepción en la respuesta (`raise HTTPException(...) from None`).
  - Si el resultado no es `str` o es `""` → `403 owner_required`.
- Orden y reglas que **no cambian**: autenticación primero (sin sesión gana el `401` y `owner_of` no se llama), luego
  step-up, tope de cuerpo y dueño; `public_read=True` → las lecturas usan `scope=None` y **no** llaman a `owner_of`; las
  escrituras siempre exigen dueño válido; `public_read` con `pii` → `ValueError` al construir.

## Tarea 1 — `owner_of` derivado del principal y validado al construir

Archivos: `data-py/src/hefesto_crud/factory.py`; test nuevo `data-py/tests/test_hefesto_crud_dueno.py`; migración de
fixtures en los cinco archivos de test listados en el Diagnóstico (ver «Migración de tests existentes»).

Test nuevo, escrito primero — `data-py/tests/test_hefesto_crud_dueno.py`:

```python
"""El dueño sale del principal que devuelve auth_dep, nunca del request (hallazgo de dev-76)."""

from pathlib import Path
from typing import Any

import pytest
from fastapi import Depends, FastAPI, Header, HTTPException, Request
from fastapi.testclient import TestClient

from hefesto_crud.factory import build_crud_router
from hefesto_crud.repository import InMemoryRepository

MOD = Path(__file__).resolve().parents[2] / "schemas" / "modulos"
NOW = "2026-11-26T12:00:00Z"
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
}
REMATE: dict[str, Any] = {
    "titulo": "Panadería cierre 50% dcto",
    "descuento_pct": 50,
    "ticket_estimado_clp": 3500,
    "coordenadas": {"lat": -34.07, "lng": -70.73},
    "expira_en": "2026-11-26T20:00:00-03:00",
}
SESIONES = {
    "tok-ana": {"usuario": "ana", "tenant": "hogar-ana"},
    "tok-bea": {"usuario": "bea", "tenant": "hogar-bea"},
}
ANA = {"authorization": "tok-ana"}
BEA = {"authorization": "tok-bea"}
SIN_DUENO = {"detail": "owner_required"}


def sesion(authorization: str = Header(default="")) -> dict[str, str]:
    principal = SESIONES.get(authorization)
    if principal is None:
        raise HTTPException(status_code=401, detail="sin_sesion")
    return principal


def tenant_de(principal: Any) -> Any:
    return principal["tenant"] if isinstance(principal, dict) else None


def allow() -> None:
    return None


def make(slug: str, **kw: Any) -> tuple[TestClient, InMemoryRepository]:
    repo = InMemoryRepository()
    app = FastAPI()
    app.include_router(
        build_crud_router(MOD / f"{slug}.ui.schema.json", lambda: repo, clock=lambda: NOW, **kw),
        prefix="/x",
    )
    return TestClient(app), repo


def total(repo: InMemoryRepository, scope: str | None) -> int:
    return repo.list(scope=scope, filters={}, search=None, sort=None, offset=0, limit=10)[1]


def test_el_dueno_se_deriva_del_principal_de_auth_dep() -> None:
    c, repo = make("onboarding_hogar", auth_dep=sesion, owner_of=tenant_de)
    creado = c.post("/x/", json=ONB, headers=ANA)
    assert creado.status_code == 201
    rid = creado.json()["id"]
    assert repo.get(rid, scope="hogar-ana") is not None
    assert repo.get(rid, scope="hogar-bea") is None
    assert c.get(f"/x/{rid}", headers=ANA).status_code == 200
    assert c.get(f"/x/{rid}", headers=BEA).status_code == 404
    assert c.get("/x/", headers=ANA).json()["total"] == 1
    assert c.get("/x/", headers=BEA).json()["total"] == 0


def test_una_cabecera_de_dueno_no_cambia_el_dueno() -> None:
    c, repo = make("onboarding_hogar", auth_dep=sesion, owner_of=tenant_de)
    rid = c.post("/x/", json=ONB, headers=ANA).json()["id"]
    falsa = dict(BEA, **{"x-dueno": "hogar-ana", "x-tenant": "hogar-ana", "x-owner": "hogar-ana"})
    assert c.get(f"/x/{rid}", headers=falsa).status_code == 404
    assert c.patch(f"/x/{rid}", json={"nombre_hogar": "Casa Tomada"}, headers=falsa).status_code == 404
    assert c.delete(f"/x/{rid}", headers=falsa).status_code == 404
    assert c.post("/x/", json=ONB, headers=falsa).status_code == 201
    assert (total(repo, "hogar-ana"), total(repo, "hogar-bea")) == (1, 1)
    guardado = repo.get(rid, scope="hogar-ana")
    assert guardado is not None and guardado["nombre_hogar"] == "Casa Pérez"


def test_auth_dep_se_ejecuta_una_sola_vez_por_peticion() -> None:
    llamadas: list[str] = []

    def contada(authorization: str = Header(default="")) -> dict[str, str]:
        llamadas.append(authorization)
        return sesion(authorization)

    c, _ = make("onboarding_hogar", auth_dep=contada, owner_of=tenant_de)
    assert c.post("/x/", json=ONB, headers=ANA).status_code == 201
    assert llamadas == ["tok-ana"]
    llamadas.clear()
    assert c.get("/x/", headers=ANA).status_code == 200
    assert llamadas == ["tok-ana"]


def dueno_desde_cabecera(x_dueno: str = Header(default="")) -> str:
    return x_dueno


def dueno_desde_request(request: Request) -> str:
    return request.headers.get("x-dueno", "")


def dos_argumentos(principal: Any, extra: Any) -> str:
    return "x"


def sin_argumentos() -> str:
    return "x"


def con_defecto(principal: Any = None) -> str:
    return "x"


def solo_nombrado(*, principal: Any) -> str:
    return "x"


@pytest.mark.parametrize(
    "malo",
    [
        dueno_desde_cabecera,
        dueno_desde_request,
        dos_argumentos,
        sin_argumentos,
        con_defecto,
        solo_nombrado,
        Depends(tenant_de),
    ],
)
def test_owner_of_que_no_es_funcion_pura_del_principal_no_se_monta(malo: Any) -> None:
    with pytest.raises(ValueError, match="owner_of debe ser una función pura de un argumento"):
        build_crud_router(
            MOD / "onboarding_hogar.ui.schema.json",
            InMemoryRepository,
            auth_dep=sesion,
            owner_of=malo,
        )


def test_owner_of_no_invocable_es_type_error() -> None:
    with pytest.raises(TypeError, match="owner_of"):
        build_crud_router(
            MOD / "onboarding_hogar.ui.schema.json",
            InMemoryRepository,
            auth_dep=sesion,
            owner_of="hogar-ana",  # type: ignore[arg-type]
        )


def test_owner_dep_ya_no_existe() -> None:
    with pytest.raises(TypeError):
        build_crud_router(  # type: ignore[call-arg]
            MOD / "onboarding_hogar.ui.schema.json",
            InMemoryRepository,
            auth_dep=sesion,
            owner_dep=lambda: "hogar-ana",
        )


@pytest.mark.parametrize("valor", ["", None, 7, ["hogar-ana"]])
def test_owner_of_sin_dueno_valido_en_escritura_es_403(valor: Any) -> None:
    c, repo = make("onboarding_hogar", auth_dep=sesion, owner_of=lambda _p: valor)
    r = c.post("/x/", json=ONB, headers=ANA)
    assert (r.status_code, r.json()) == (403, SIN_DUENO)
    r = c.post("/x/batch-ingest", json={"rows": [ONB]}, headers=ANA)
    assert (r.status_code, r.json()) == (403, SIN_DUENO)
    assert total(repo, None) == 0


def test_owner_of_que_falla_es_403_sin_filtrar_la_excepcion() -> None:
    def revienta(_principal: Any) -> str:
        raise RuntimeError("secreto-interno")

    c, repo = make("onboarding_hogar", auth_dep=sesion, owner_of=revienta)
    for r in (c.post("/x/", json=ONB, headers=ANA), c.get("/x/", headers=ANA)):
        assert (r.status_code, r.json()) == (403, SIN_DUENO)
        assert "secreto-interno" not in r.text
    assert total(repo, None) == 0


def test_owner_of_puede_lanzar_su_propio_http_exception() -> None:
    def niega(_principal: Any) -> str:
        raise HTTPException(status_code=403, detail="tenant_suspendido")

    c, _ = make("onboarding_hogar", auth_dep=sesion, owner_of=niega)
    r = c.post("/x/", json=ONB, headers=ANA)
    assert (r.status_code, r.json()) == (403, {"detail": "tenant_suspendido"})


def test_public_writable_sin_auth_dep_llama_owner_of_con_none() -> None:
    vistos: list[Any] = []

    def publico(principal: Any) -> str:
        vistos.append(principal)
        return "publico"

    c, repo = make("ficha_comercio", owner_of=publico)
    assert c.post("/x/", json=FICHA).status_code == 201
    assert vistos == [None]
    assert total(repo, "publico") == 1


def test_sin_sesion_gana_el_401_y_owner_of_no_se_llama() -> None:
    vistos: list[Any] = []

    def anota(principal: Any) -> str:
        vistos.append(principal)
        return "hogar-ana"

    c, _ = make("onboarding_hogar", auth_dep=sesion, owner_of=anota)
    assert c.post("/x/", json=ONB).json() == {"detail": "sin_sesion"}
    assert c.get("/x/").status_code == 401
    assert vistos == []


def test_public_read_no_llama_owner_of_en_lecturas() -> None:
    vistos: list[Any] = []

    def anota(principal: Any) -> str:
        vistos.append(principal)
        return "hogar-ana"

    c, repo = make(
        "remate_cierre", public_read=True, auth_dep=sesion, step_up_dep=allow, owner_of=anota
    )
    repo.insert(dict(REMATE), scope="hogar-bea")
    assert c.get("/x/").json()["total"] == 1
    assert vistos == []
    assert c.post("/x/", json=REMATE, headers=ANA).status_code == 201
    assert vistos == [SESIONES["tok-ana"]]
```

### Migración de tests existentes (obligatoria, sin relajar ninguna expectativa)

- `test_hefesto_crud_acceso.py`:
  - `auth(request)` pasa a **devolver el principal**: si falta `x-usuario` → `401 sin_sesion` (igual que hoy); si no,
    `return {"usuario": u, "tenant": f"hogar-{u}"}`.
  - `owner(request)` se reemplaza por `def owner(principal: Any) -> Any: return principal["tenant"] if isinstance(principal, dict) else ""`.
  - `ANA = {"x-usuario": "ana"}`, `BEA = {"x-usuario": "bea"}` (sin `x-dueno`); en `test_listado_solo_trae_lo_del_dueno`
    `otro = {"x-usuario": "caro"}`.
  - Todo `owner_dep=owner` → `owner_of=owner`; `owner_dep=lambda: valor` → `owner_of=lambda _p: valor`.
  - En `test_lecturas_no_exigen_step_up` (`auth_dep=allow, owner_dep=owner`) usar `auth_dep=auth, owner_of=owner`
    (con `allow` el principal es `None` y no habría dueño). Mismas aserciones.
  - Los tests que hoy usan `auth_dep=allow` sin dueño o con `lambda: valor` conservan su expectativa (`403 owner_required`).
- `test_hefesto_crud_seguridad.py`: `def dueno(_principal: Any) -> str: return DUENO`; `owner_dep=dueno` → `owner_of=dueno`.
- `test_hefesto_crud_router.py:47`, `test_hefesto_crud_cifrados.py:42`, `test_hefesto_crud_batch_paridad.py:22`:
  `owner_dep=lambda: X` → `owner_of=lambda _p: X`.
- Ningún otro cambio en tests existentes; ningún `assert` se elimina ni se debilita.

Verificación:
```
bash $S/verificar.sh md-crud-owner 1 --rojo 'cd data-py && uv run --frozen pytest -o addopts="" -q tests/test_hefesto_crud_dueno.py'
bash $S/verificar.sh md-crud-owner 1 'cd data-py && uv run --frozen pytest -o addopts="" -q tests/test_hefesto_crud_dueno.py tests/test_hefesto_crud_acceso.py tests/test_hefesto_crud_seguridad.py tests/test_hefesto_crud_router.py tests/test_hefesto_crud_cifrados.py tests/test_hefesto_crud_batch_paridad.py'
```
Salida esperada: la corrida `--rojo` falla (hoy `owner_of` no existe → `TypeError`); la segunda, todo verde.
Criterios: el contrato de arriba al pie de la letra; `git grep -n "owner_dep" -- data-py/src` vacío.

## Tarea 2 — README: «el dueño sale de la sesión, nunca del request»

Archivos: `data-py/README.md`, `data-py/tests/test_readme_crud.py`.

- Ejemplo de montaje (`README.md:203-220`): `owner_of=lambda principal: principal.tenant_id,  # función pura del principal de auth_dep`.
- Título `### Cómo montar el router: auth_dep, owner_of, step_up_dep y public_read`; fila de la tabla de `owner_dep`
  reemplazada por `owner_of` (función pura de un argumento que recibe lo que devolvió `auth_dep`; `403 owner_required`
  si falta, devuelve algo que no es texto no vacío o lanza una excepción que no sea `HTTPException`).
- Sección nueva `### El dueño sale de la sesión, nunca del request` (5–12 líneas): por qué (IDOR si el dueño se lee
  de una cabecera, parámetro o cuerpo), qué valida el router al construir (un solo parámetro posicional, sin valor por
  defecto, no `Request`/`WebSocket`/`Response`/`BackgroundTasks`, no `Depends(...)` → `ValueError`), que con
  `publicWritable` sin `auth_dep` recibe `None`, y que las lecturas con `public_read=True` no la llaman.
- `test_readme_crud.py`: en la tupla esperada, `"owner_dep="` → `"owner_of="`, y agregar
  `"El dueño sale de la sesión, nunca del request"`; nuevo test:

```python
def test_readme_ya_no_documenta_owner_dep() -> None:
    assert "owner_dep" not in _seccion_crud()
```

Verificación:
```
bash $S/verificar.sh md-crud-owner 2 --rojo 'cd data-py && uv run --frozen pytest -o addopts="" -q tests/test_readme_crud.py'
bash $S/verificar.sh md-crud-owner 2 'cd data-py && uv run --frozen pytest -o addopts="" -q tests/test_readme_crud.py'
```

## Tarea 3 — Verificación final

Antes de correrla: si existe `data-py/.venv`, moverlo a `~/ai-worktrees/papelera/` al terminar (la revisión rechaza
enlaces simbólicos fuera del repo).

```
bash $S/verificar.sh md-crud-owner 3 'cd data-py && uv run --frozen pytest -o addopts="" && uv run --frozen ruff check && uv run --frozen ruff format --check . && uv run --frozen mypy && uv run --frozen bandit -q -r src'
bash $S/verificar.sh md-crud-owner final 'cd data-py && uv run --frozen pytest -o addopts="" && uv run --frozen ruff check && uv run --frozen ruff format --check . && uv run --frozen mypy && uv run --frozen bandit -q -r src'
bash $S/verificar.sh md-crud-owner final 'red-team-fuzzer .'
bash $S/verificar.sh md-crud-owner final 'universal-pattern-detector --with-semgrep .'
```
Salida esperada: todo exit 0. El código no usa `proc_open(`/`exec(`.

## Fuera de alcance

- Cambiar el contrato v1 del manifiesto, la persistencia SQL real o el servidor PHP.
- Validar en tiempo de ejecución que `auth_dep` sea «de verdad» una sesión (es responsabilidad del sistema que monta).
- Push, PR o CI remoto.

PLAN_LISTO
