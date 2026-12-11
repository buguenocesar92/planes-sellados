# Plan `req-datapy-chunk`: el cliente Python trocea por oración y nunca supera el tope del anonimizador

Rama `feature/req-datapy` (HEAD e58a21d, PR #143 abierto). Worktree `/home/cesar/ai-worktrees/hefesto-req-datapy`.
Todo local: **el commit nuevo queda sin push** mientras el CI esté reservado. Después entra al mismo PR #143.

## Diagnóstico

- El servicio real `hefesto-anonimizador` rechaza con `422 {"error":"entrada_invalida"}` todo `texto` de más de 500
  caracteres. Está en `anonimizador/app.py:157,161-163` y `config.py:56`, y se comprobó en vivo el 27-nov.
- `POST /requerimientos/v1/analizar` acepta descripciones de hasta 8000 caracteres (`esquemas.py`). `Servicio.analizar`
  (`data-py/src/hefesto_requerimientos/servicio.py:25`) llama a `anonimizador.anonimizar(pedido.descripcion)` con el
  texto completo.
- `ClienteHttpAnonimizador.anonimizar` (`anonimizador.py:96-104`) ya trocea con `partir_en_oraciones`
  (`anonimizador.py:45-65`): junta oraciones hasta `max_caracteres` (500) y, si una oración sola pasa el tope, falla
  con `AnonimizacionFallida("oracion_sobre_tope")`. Las partes se piden por separado y se concatenan en orden.
  Hay dos huecos:
  1. El separador `_CORTE_ORACION = r"(?<=[.!?]\s)|(?<=\n)"` (`anonimizador.py:19`) es más amplio que la decisión de
     César del 27-nov, que es cortar solo en `\n`, `. `, `? ` y `! `. El actual también corta tras un tabulador o `\r`.
  2. No hay test con un texto realista de unos 3000 caracteres con un RUT y un nombre en el borde de un trozo, ni
     prueba de humo contra el servicio real.
- Entorno verificado antes de sellar:
  - `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy && cd data-py && uv run --no-sync pytest tests/test_requerimientos_anonimizador.py` → `25 passed`.
  - `uv run --no-sync ruff check .` → `All checks passed!`.
  - `humo.sh` levanta `hefesto-anonimizador:local` en 127.0.0.1:18090 con token efímero, corre los tests `-k humo`
    con el token en el entorno y nunca en argv, y siempre detiene el contenedor y borra el token.

- v2 del plan (27-nov): en la v1, la prueba de humo comparaba los primeros 60 caracteres del relleno, que incluyen
  «sector norte». El servicio real etiqueta «norte» como `DIRECCION` (lo mostró `bloqueo.md` y lo verificó el
  arquitecto en vivo: `… del sector <DIRECCION_1> con …`). En la v2 se compara el tramo
  «Se revisa el conteo de puestos en la feria», que el servicio devuelve intacto. La Tarea 1 (05dc938) ya está hecha
  y sigue valiendo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un ajuste de una expresión regular existente más tests.

## Reglas comunes

- Cada verificación se registra desde la raíz del repo con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-datapy-chunk <N> '<cmd>'`, con el
  prefijo `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy && cd data-py && `.
  El rojo previo se registra con `--rojo`.
- Nada de `data-py/.venv`. Commit local por tarea con `git commit --only -- <rutas>`, en Conventional Commits y en
  español, sin atribución. **Sin push.**
- Los tests de aceptación se copian tal cual. Solo se permite `ruff format` y partir líneas por E501.
- No se tocan `.superpowers/minimax/req-datapy-chunk/{plan.md,humo.sh}` ni los planes anteriores.

## Tarea 1: cortar solo en `\n`, `. `, `? `, `! ` y probarlo con un texto real largo

Cambio: `_CORTE_ORACION = re.compile(r"(?<=[.!?] )|(?<=\n)")` en `anonimizador.py:19`. Es un espacio literal, no
`\s`. El resto de `partir_en_oraciones` y del cliente no cambia, y el docstring de `partir_en_oraciones` menciona los
cuatro puntos de corte.

Test de aceptación: `data-py/tests/test_requerimientos_trozos.py`

```python
import json
import os

import httpx
import pytest

from hefesto_requerimientos.anonimizador import (
    AnonimizacionFallida,
    ClienteHttpAnonimizador,
    partir_en_oraciones,
)

TOKEN = "Tk-" + "a1B2c3D4e5" * 4
RUT = "12.345.678-5"
NOMBRE = "Juana Pérez"
# 5 oraciones de relleno (86 caracteres cada una) = 430; la oración con PII (97) cruza el borde de 500.
RELLENO = "Se revisa el conteo de puestos en la feria del sector norte con la jefatura de turno. "
PII = (
    "La solicitud la firma Juana Pérez, RUT 12.345.678-5, jefa de Rentas, "
    "en nombre del departamento. "
)


def texto_largo() -> str:
    texto = ""
    while len(texto) < 3000:
        texto += RELLENO * 5 + PII
    return texto + "¿Quién revierte el bloqueo? La jefatura.\n¡Urgente! Fin del pedido."


def servicio_falso(trozos: list[str]) -> httpx.MockTransport:
    """Imita al servicio real: 422 sobre 500 caracteres y marcadores <TIPO_n>."""

    def manejar(req: httpx.Request) -> httpx.Response:
        texto = json.loads(req.content)["texto"]
        trozos.append(texto)
        if len(texto) > 500:
            return httpx.Response(422, json={"error": "entrada_invalida"})
        salida = texto.replace(RUT, "<RUT_1>").replace(NOMBRE, "<PERSONA_1>")
        return httpx.Response(
            200,
            json={
                "texto": salida,
                "ref": None,
                "entidades": {"RUT": texto.count(RUT), "PERSONA": texto.count(NOMBRE)},
                "expira_en_segundos": 300,
            },
        )

    return httpx.MockTransport(manejar)


def eco(trozos: list[str]) -> httpx.MockTransport:
    def manejar(req: httpx.Request) -> httpx.Response:
        texto = json.loads(req.content)["texto"]
        trozos.append(texto)
        return httpx.Response(200, json={"texto": texto, "entidades": {}})

    return httpx.MockTransport(manejar)


def test_texto_de_3000_con_pii_en_el_borde_no_supera_500_ni_la_parte_ni_la_deja_cruda() -> None:
    trozos: list[str] = []
    texto = texto_largo()
    cliente = ClienteHttpAnonimizador("http://anon:8000", TOKEN, transport=servicio_falso(trozos))

    resultado = cliente.anonimizar(texto)

    assert len(texto) >= 3000
    assert len(trozos) > 5
    for trozo in trozos:
        assert len(trozo) <= 500
        assert trozo.count("12.345") == trozo.count(RUT)
        assert trozo.count("Juana") == trozo.count(NOMBRE)
    assert RUT not in resultado.texto
    assert NOMBRE not in resultado.texto
    assert "12.345" not in resultado.texto
    assert resultado.texto.count("<RUT_1>") == texto.count(RUT)
    assert resultado.entidades["RUT"] == texto.count(RUT)
    assert resultado.entidades["PERSONA"] == texto.count(NOMBRE)


def test_reensambla_fiel_byte_a_byte() -> None:
    trozos: list[str] = []
    texto = texto_largo()
    cliente = ClienteHttpAnonimizador("http://anon:8000", TOKEN, transport=eco(trozos))

    resultado = cliente.anonimizar(texto)

    assert resultado.texto == texto
    assert "".join(trozos) == texto
    assert all(0 < len(t) <= 500 for t in trozos)


def test_oracion_de_mas_de_500_falla_cerrado_sin_llamar_al_servicio() -> None:
    trozos: list[str] = []
    larga = "Contexto inicial. " + "palabra " * 70 + "con Juana Pérez al final. Cierre."
    cliente = ClienteHttpAnonimizador("http://anon:8000", TOKEN, transport=eco(trozos))

    with pytest.raises(AnonimizacionFallida) as error:
        cliente.anonimizar(larga)

    assert str(error.value) == "oracion_sobre_tope"
    assert "Juana" not in str(error.value)
    assert trozos == []


def test_solo_corta_en_salto_de_linea_o_tras_punto_interrogacion_o_exclamacion() -> None:
    texto = "El RUT 12.345.678-5 vale 3.5 puntos.\tSigue. ¿Listo? ¡Sí! Fin.\nOtra línea."

    assert partir_en_oraciones(texto, max_caracteres=45) == [
        "El RUT 12.345.678-5 vale 3.5 puntos.\tSigue. ",
        "¿Listo? ¡Sí! Fin.\nOtra línea.",
    ]


def test_un_tabulador_tras_el_punto_no_es_punto_de_corte() -> None:
    # Con el corte viejo ([.!?]\s) esto se partía en "A.\t" y "B. C."; ahora "A.\tB. " es una oración de 6.
    with pytest.raises(AnonimizacionFallida, match="oracion_sobre_tope"):
        partir_en_oraciones("A.\tB. C.", max_caracteres=5)


HUMO_URL = os.environ.get("REQUERIMIENTOS_ANONIMIZADOR_HUMO_URL", "")
HUMO_TOKEN = os.environ.get("REQUERIMIENTOS_ANONIMIZADOR_HUMO_TOKEN", "")


@pytest.mark.skipif(
    not (HUMO_URL and HUMO_TOKEN),
    reason="Sin anonimizador real: se corre con .superpowers/minimax/req-datapy-chunk/humo.sh",
)
def test_humo_el_servicio_real_anonimiza_un_texto_de_3000_troceado() -> None:
    texto = texto_largo()
    cliente = ClienteHttpAnonimizador(HUMO_URL, HUMO_TOKEN, timeout=30.0)

    resultado = cliente.anonimizar(texto)

    assert RUT not in resultado.texto
    assert NOMBRE not in resultado.texto
    assert resultado.entidades.get("RUT", 0) == texto.count(RUT)
    # El servicio real marca «norte» (tras «sector») como DIRECCION: se compara el tramo anterior, verificado en vivo.
    tramo = "Se revisa el conteo de puestos en la feria"
    assert resultado.texto.count(tramo) == texto.count(tramo)
```

Verificación:
- Rojo antes del cambio:
  `verificar.sh req-datapy-chunk 1 --rojo '… uv run --no-sync pytest tests/test_requerimientos_trozos.py'`. El test
  del tabulador falla con el separador viejo.
- Verde:
  `… uv run --no-sync pytest -rs && uv run --no-sync ruff check . && uv run --no-sync ruff format --check . && uv run --no-sync mypy`.
  Da 0 fallos, con el de humo saltado.

## Tarea 2: prueba de humo contra el servicio real

- Se corre `bash .superpowers/minimax/req-datapy-chunk/humo.sh` desde la raíz del repo, registrado con
  `verificar.sh req-datapy-chunk 2 'bash .superpowers/minimax/req-datapy-chunk/humo.sh'`.
  Debe dar `1 passed, 5 deselected`. Al terminar no queda el contenedor `req-datapy-chunk-humo`.
- Esta tarea no cambia código. Si el servicio real responde distinto de lo que afirma el test, **el test no se
  cambia**: se escribe `bloqueo.md` con lo observado, sin token y sin el texto, y el arquitecto replanifica.

Verificación `final`, cada paso con `verificar.sh req-datapy-chunk final`:
- `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy && cd data-py && uv lock --check && uv run --no-sync ruff check . && uv run --no-sync ruff format --check . && uv run --no-sync mypy && uv run --no-sync bandit -q -r src && uv run --no-sync pytest -rs`
- `bash .superpowers/minimax/req-datapy-chunk/humo.sh`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- El adaptador Laravel: tiene su propio plan, `req-integracion-chunk`, en `feature/req-integracion`.
- Cambiar el servicio `hefesto-anonimizador`.
- Push, CI y cambios al PR #143 en GitHub.

PLAN_LISTO
