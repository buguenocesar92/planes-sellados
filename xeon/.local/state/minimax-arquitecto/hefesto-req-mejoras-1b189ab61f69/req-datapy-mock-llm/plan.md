# Plan req-datapy-mock-llm: el modo mock apaga el LLM y se prueba el límite de cuerpo sin content-length

Rama `feature/req-datapy`, worktree `/home/cesar/ai-worktrees/hefesto-req-datapy`. Continúa el carril R3, que quedó
aprobado en el slug `req-datapy`. Sin push.

## Diagnóstico

- **Fuga (Ley 21.719)** en `data-py/src/hefesto_requerimientos/api.py:157`:
  `ServicioAnalisis(anonimizador_desde_entorno(), proveedor_desde_entorno())`.
  - Con `REQUERIMIENTOS_MODO=mock`, `anonimizador_desde_entorno()` (`anonimizador.py:200-203`) devuelve un
    `AnonimizadorMock()` sin nombres, que solo tapa RUT, correo y teléfono.
  - Si además `REQUERIMIENTOS_LLM=claude`, `proveedor_desde_entorno()` enciende el LLM, y la guardia (`GuardiaPii`)
    no detecta nombres propios. Resultado: un nombre llega en claro a `https://api.anthropic.com/v1/messages`.
  - El arquitecto lo reprodujo con el test de la Tarea 1 contra el código actual: los dos primeros tests fallan con
    `Left contains one more item: <Request('POST', 'https://api.anthropic.com/v1/messages')>`.
- **Límite de cuerpo**: `api.py:52-65` (`_LimiteDeCuerpo`) cuenta los bytes en streaming cuando no hay
  `content-length`, pero ningún test lo cubre. El arquitecto comprobó que los dos tests de la Tarea 2 ya pasan contra el
  código actual: es cobertura de regresión, no un cambio de comportamiento.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una guarda de una línea en la fábrica por entorno más tests; un
  arreglo de causa no es un patrón.

## Contratos comunes

- v2 (re-sellado): la v1 traía dos errores de lint en el test (I001 por el orden de imports y E501 en la
  docstring), y el constructor se bloqueó con razón. Esta versión corrige solo eso; los casos y las aserciones son
  idénticos. Las entradas en rojo de la v1 que quedaron en `verificacion.txt` son anteriores a esta versión.

- Antes de cualquier `uv` se exporta `UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy`, y nunca se
  crea `data-py/.venv`.
- Toda verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-datapy-mock-llm <N|final> [--rojo] '<cmd>'`
  desde la raíz del repo, con el prefijo `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy && `.
- El test es de aceptación: se copia tal cual (solo se admite `ruff format`). No se toca ningún test existente.

## Tarea 1: el modo mock fuerza el proveedor LLM apagado

Primero va el test: crear `data-py/tests/test_requerimientos_mock_llm.py` con **todo** el contenido de abajo. Incluye
también los tests de la Tarea 2, que pasan desde el inicio.

Código, en `data-py/src/hefesto_requerimientos/api.py`, dentro de `app_desde_entorno()`:
- el proveedor es `None` cuando `os.environ.get("REQUERIMIENTOS_MODO") == "mock"`, la misma condición que usa
  `anonimizador_desde_entorno()`, sea cual sea `REQUERIMIENTOS_LLM`;
- en cualquier otro caso es `proveedor_desde_entorno()`;
- agregar un comentario de una línea con el porqué (el mock no anonimiza nombres; Ley 21.719).

README, en `data-py/README.md:230`: la fila de `REQUERIMIENTOS_MODO` agrega «en `mock` el LLM queda siempre apagado,
aunque `REQUERIMIENTOS_LLM=claude`».

Test `data-py/tests/test_requerimientos_mock_llm.py` (completo):

```python
import json
from collections.abc import Iterator
from pathlib import Path
from typing import Any

import httpx
import pytest
from fastapi.testclient import TestClient

from hefesto_requerimientos.anonimizador import AnonimizadorMock
from hefesto_requerimientos.api import LIMITE_CUERPO_BYTES, app_desde_entorno, crear_app
from hefesto_requerimientos.servicio import ServicioAnalisis

TOKEN = "s" * 40
H = {"Authorization": f"Bearer {TOKEN}"}
ANALIZAR = "/requerimientos/v1/analizar"
NOMBRE = "Gertrudis Valdivieso"
PEDIDO: dict[str, Any] = {
    "descripcion": f"{NOMBRE} pide cambiar la tarifa de su puesto.",
    "sistema_destino": "venta-puestos",
    "departamento": "Rentas",
}


@pytest.fixture
def salientes(monkeypatch: pytest.MonkeyPatch) -> list[httpx.Request]:
    """Registra todo envío de httpx.Client fuera de TestClient, sin salir a la red."""
    vistos: list[httpx.Request] = []
    real_send = httpx.Client.send

    def espia(self: httpx.Client, request: httpx.Request, **kwargs: Any) -> httpx.Response:
        if request.url.host == "testserver":
            return real_send(self, request, **kwargs)
        vistos.append(request)
        texto = json.dumps({"preguntas": []})
        return httpx.Response(
            200, json={"content": [{"type": "text", "text": texto}]}, request=request
        )

    monkeypatch.setattr(httpx.Client, "send", espia)
    return vistos


def _entorno_mock_con_llm(tmp_path: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    clave = tmp_path / "clave"
    clave.write_text("sk-test-" + "x" * 30 + "\n")
    clave.chmod(0o600)
    monkeypatch.setenv("REQUERIMIENTOS_SERVICIO_TOKEN", TOKEN)
    monkeypatch.setenv("REQUERIMIENTOS_MODO", "mock")
    monkeypatch.setenv("REQUERIMIENTOS_LLM", "claude")
    monkeypatch.setenv("REQUERIMIENTOS_LLM_KEY_FILE", str(clave))


def test_modo_mock_nunca_envia_un_nombre_propio_al_llm(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch, salientes: list[httpx.Request]
) -> None:
    _entorno_mock_con_llm(tmp_path, monkeypatch)
    r = TestClient(app_desde_entorno()).post(ANALIZAR, json=PEDIDO, headers=H)
    assert r.status_code == 200
    assert r.json()["origen"] == "determinista"
    assert salientes == []
    for req in salientes:
        assert NOMBRE not in req.content.decode()


def test_modo_mock_apaga_el_llm_con_cualquier_valor(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch, salientes: list[httpx.Request]
) -> None:
    _entorno_mock_con_llm(tmp_path, monkeypatch)
    for valor in ["claude", "CLAUDE", "on", "1"]:
        monkeypatch.setenv("REQUERIMIENTOS_LLM", valor)
        r = TestClient(app_desde_entorno()).post(ANALIZAR, json=PEDIDO, headers=H)
        assert r.status_code == 200
        assert r.json()["origen"] == "determinista"
    assert salientes == []


def _trozos(total: int, trozo: int = 8192) -> Iterator[bytes]:
    enviado = 0
    while enviado < total:
        n = min(trozo, total - enviado)
        enviado += n
        yield b"x" * n


@pytest.fixture
def cliente() -> TestClient:
    return TestClient(crear_app(token=TOKEN, servicio=ServicioAnalisis(AnonimizadorMock(), None)))


def test_cuerpo_sin_content_length_sobre_el_limite_413(cliente: TestClient) -> None:
    r = cliente.post(
        ANALIZAR,
        content=_trozos(LIMITE_CUERPO_BYTES + 1),
        headers={**H, "content-type": "application/json"},
    )
    assert r.request.headers.get("content-length") is None
    assert r.request.headers.get("transfer-encoding") == "chunked"
    assert r.status_code == 413
    assert r.json() == {"error": "cuerpo_demasiado_grande"}


def test_cuerpo_sin_content_length_dentro_del_limite_se_procesa(cliente: TestClient) -> None:
    cuerpo = json.dumps(
        {
            "descripcion": "Cambiar la tarifa de los puestos.",
            "sistema_destino": "venta-puestos",
            "departamento": "Rentas",
        }
    ).encode()

    def uno() -> Iterator[bytes]:
        yield cuerpo[:10]
        yield cuerpo[10:]

    r = cliente.post(ANALIZAR, content=uno(), headers={**H, "content-type": "application/json"})
    assert r.request.headers.get("content-length") is None
    assert r.status_code == 200
    assert r.json()["origen"] == "determinista"
```

Verificación:
- Rojo: `cd data-py && uv run --no-sync pytest tests/test_requerimientos_mock_llm.py -k modo_mock`. Hoy fallan los
  dos tests.
- Verde: `cd data-py && uv run --no-sync pytest tests/test_requerimientos_mock_llm.py && uv run --no-sync mypy && uv run --no-sync ruff check . && uv run --no-sync ruff format --check .`.
  Salida esperada: `4 passed`.

Criterios:
- con `REQUERIMIENTOS_MODO=mock` no sale ninguna petición a un host externo, sea cual sea `REQUERIMIENTOS_LLM`, y el
  origen es `determinista`;
- sin modo mock, el comportamiento anterior queda intacto: lo demuestran los tests de `test_requerimientos_llm.py` y
  `test_requerimientos_api.py`.

## Tarea 2: límite de cuerpo sin content-length (cobertura)

Los dos tests `test_cuerpo_sin_content_length_*` ya quedaron en el archivo de la Tarea 1. No llevan cambio de código.
Si alguno fallara, se corrige `_LimiteDeCuerpo` sin cambiar su contrato: 413 `{"error":"cuerpo_demasiado_grande"}`.

Verificación:
- Verde (sin rojo, porque es cobertura): `cd data-py && uv run --no-sync pytest tests/test_requerimientos_mock_llm.py -k content_length -v`.
  Salida esperada: `2 passed`, con el request en `transfer-encoding: chunked`.
- Final (`verificar.sh req-datapy-mock-llm final`):
  `cd data-py && uv lock --check && uv run --no-sync ruff check . && uv run --no-sync ruff format --check . && uv run --no-sync mypy && uv run --no-sync bandit -q -r src && HEFESTO_TSP_DIR=/home/cesar/ai-worktrees/req-tsp-lib/schemas/typespec uv run --no-sync pytest -rs`.
  También `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` como `final`.

## Fuera de alcance

- Que el mock reconozca nombres.
- Cambiar `GuardiaPii`.
- Cualquier otro archivo.

PLAN_LISTO
