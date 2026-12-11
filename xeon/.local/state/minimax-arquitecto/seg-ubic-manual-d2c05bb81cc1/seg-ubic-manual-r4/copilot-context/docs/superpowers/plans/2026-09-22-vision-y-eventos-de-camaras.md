# Plan: Fase 4.9 — Visión y eventos de cámaras

> **Para el agente que ejecuta:** transcribe UNA tarea, con TDD estricto (test en ROJO → implementación
> literal → VERDE → contraprueba → Pint/PHPStan o ruff/pytest → commit), en el orden dado. El código
> viene completo: no diseñes; si algo choca con el repo real (un helper con otro nombre, una firma
> distinta), adapta lo mínimo y anótalo en el reporte. Mensajes de commit en español y explicando el
> porqué; **sin `Co-Authored-By` ni atribución a IA**. `git commit --only -- <rutas>`. Nunca `--no-verify`.
> Nunca leas `.env`. Nunca pongas un token real en un archivo.

**Spec:** `docs/superpowers/specs/2026-09-22-vision-y-eventos-de-camaras-design.md` (manda sobre este
plan). **Estado:** plan escrito el 2026-09-22 a pedido de César para ejecutarlo **después** de cerrar
el audio (Fase 4.x en curso) y con las decisiones D-1, D-2, D-6 y D-9 del spec tomadas.

## Puertas: lo que este plan NO implementa y deja apagado

- Los tres interruptores (`patente-por-foto`, `difuminado-de-caras`, `eventos-de-camaras`) nacen
  **apagados** en `config/features.php` y **siguen apagados al mergear**. Se encienden por comando en
  producción, uno por uno, según la regla de recursos del spec §6.
- No hay reconocimiento facial (spec §2). Ninguna tarea guarda coordenadas de caras ni embeddings.
- No hay cruce de patentes con bases externas (D-8).
- No hay analítica de video en el VPS: la pieza C solo transporta eventos del NVR.
- La modalidad **remota** se deja **lista** (compose, Caddy, candado de esquema) pero **no se despliega**:
  el VPS dedicado no existe todavía (D-7).

## Dependencias entre tareas

Orden lineal T1 → T14. Reales: T1 (spike) antes de T2; T2 antes de T3, T6; T4 antes de T6–T13; T5
antes de T7–T10; T6 antes de T7; T7 antes de T9, T13; T8 después de T7; T10 antes de T11; T11 antes
de T12; T14 al final. Dos carriles posibles: **servicio** (T1–T3, Python), **Laravel** (T4–T10),
**bridge** (T11–T12, repo `dahua-bridge`), con T13–T14 al cierre.

## Global Constraints

- Ley 21.719: minimización (no se guarda lo que no se usa: el servicio no persiste; las coordenadas
  de caras se descartan), pseudonimización (IP en HMAC en los registros de rechazo, nunca la IP), y
  nada de datos personales en logs (ni patente, ni nombre de archivo).
- Nunca aceptar del cliente datos que decidan a qué host conecta el servidor: los Jobs mandan bytes
  a `config('vision.url')`; el servicio no acepta `url`, `ruta` ni `modelo`.
- ShouldQueue en todo lo que llame al servicio; token de servicio en todo endpoint; throttle en el
  canal de cámaras.
- Tokens en `.env` (append a `.env.example` con `printf >>`, **sin abrir el archivo**).
- Pest 4: `expect(...)->toBeTrue($mensaje)`; nunca `toContain($mensaje)` con el mensaje en el
  argumento (candado que pasa siempre). PHPStan nivel 8 sobre `app/`. Pint.
- Python: `ruff` limpio, `pytest` verde, versiones fijas en `requirements.txt`, imagen base con
  etiqueta completa, usuario no root, red interna.
- Commits pequeños: uno por tarea como mínimo; si una tarea toca más de 6 archivos, dos commits.

## Entorno

Prefijo docker: `docker compose -f /home/cesar/Dev/<worktree>/docker-compose.yml -p <worktree>`
(el worktree lo indica el encargo; **el sistema real sigue en 8050/8051: no tocarlo**).

- **Pest:** `<prefijo> exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test -e PRIVACIDAD_SISTEMA=seguridad app php -d memory_limit=1G ./vendor/bin/pest --compact [tests/Feature/<Archivo>.php] [--filter='…']`.
  Si el encargo entrega un `phpunit-*.xml` del scratchpad, usar `vendor/bin/pest -c <ese xml>` en el
  host; **el sandbox de red no llega a MariaDB**: el coordinador corre Pest o el comando va con
  `dangerouslyDisableSandbox: true`.
- **PHPStan:** `vendor/bin/phpstan analyse --memory-limit=1G <archivos de app/>` · **Pint:**
  `vendor/bin/pint --format agent <rutas>`.
- **Python del servicio:** `python3 -m venv vision/.venv && vision/.venv/bin/pip install -r vision/requirements.txt -r vision/requirements-dev.txt` · `vision/.venv/bin/pytest -q vision` · `vision/.venv/bin/ruff check vision`.
- **Bridge:** repo `/home/cesar/Dev/dahua-bridge` (Muni; no mezclar con KraftDo), `uv run pytest -q`
  o `.venv/bin/pytest -q`; `ruff check dahua_bridge tests`.
- Docker, pip y los E2E necesitan el sandbox de red desactivado.

## Línea base a batir

La suite Pest de `fase4-1-integracion` tras el audio (el encargo dirá la cifra exacta), PHPStan 0
errores, Pint limpio, Vitest verde, `dahua-bridge` 61 tests, `transcriptor` 14 tests. Ninguna tarea
baja una cifra.

---

### Task 1: Prueba de exactitud del OCR de patentes sobre fotos reales (spike, no producción)

**Modelo sugerido: Haiku** (un script y una tabla; no se decide nada).

**Puerta:** decisión D-9 (consentimiento de la Dirección para usar 30 fotos de procedimientos).
Sin D-9, se corre sobre 30 fotos propias de César en la vía pública (patentes visibles desde la calle
son públicas; igual **no se versionan**).

**Files:**

- Create: `tools/spike-patentes.py`
- Create: `docs/superpowers/analisis/2026-09-22-spike-ocr-patentes.md` (resultado)
- Modify: `.gitignore` (append `tools/spike-patentes/`)

**Step 1: el entorno.**

```bash
python3 -m venv /tmp/claude/spike-patentes && /tmp/claude/spike-patentes/bin/pip install \
  "open-image-models[onnx]==0.4.0" "fast-plate-ocr[onnx]==1.0.1" "opencv-python-headless==4.11.0.86"
```

Si esas versiones no existen en PyPI el día que se corra, usar la última de cada una y **anotar la
versión real** en el resultado: T2 fija en `requirements.txt` la que se probó.

**Step 2: el script.** Crear `tools/spike-patentes.py`:

```python
"""Mide el OCR de patentes sobre una carpeta de fotos con la patente esperada en el nombre.

Uso: python tools/spike-patentes.py tools/spike-patentes/  (carpeta git-ignored)
Cada archivo se llama <PATENTE>[_n].jpg, p.ej. ABCD12.jpg, ABCD12_2.jpg. Sin patente visible:
NINGUNA_1.jpg. Imprime exactitud por foto y por carácter, y el tiempo por foto en CPU.
No sube nada a ninguna parte; no escribe nada fuera de stdout.
"""
from __future__ import annotations

import re
import sys
import time
from pathlib import Path

import cv2
from fast_plate_ocr import LicensePlateRecognizer
from open_image_models import create_detector

FORMATOS = (re.compile(r"^[A-Z]{4}[0-9]{2}$"), re.compile(r"^[A-Z]{2}[0-9]{4}$"))


def normalizar(texto: str) -> str | None:
    limpio = re.sub(r"[^A-Z0-9]", "", texto.upper())
    return limpio if any(f.match(limpio) for f in FORMATOS) else None


def main(carpeta: str) -> int:
    detector = create_detector("yolo-v9-t-384-license-plate-end2end")
    ocr = LicensePlateRecognizer("cct-s-v2-global-model")
    fotos = sorted(Path(carpeta).glob("*.jp*g"))
    if not fotos:
        print("sin fotos")
        return 1
    aciertos = 0
    caracteres_ok = 0
    caracteres_total = 0
    tiempos: list[float] = []
    for foto in fotos:
        esperada = foto.stem.split("_")[0]
        imagen = cv2.imread(str(foto))
        inicio = time.perf_counter()
        detecciones = detector.predict(imagen)
        leida: str | None = None
        if detecciones:
            mejor = max(detecciones, key=lambda d: d.confidence)
            x1, y1, x2, y2 = (int(v) for v in (mejor.bounding_box.x1, mejor.bounding_box.y1, mejor.bounding_box.x2, mejor.bounding_box.y2))
            recorte = imagen[max(0, y1):y2, max(0, x1):x2]
            if recorte.size:
                texto = ocr.run(cv2.cvtColor(recorte, cv2.COLOR_BGR2GRAY))
                leida = normalizar(texto[0] if isinstance(texto, list) else str(texto))
        tiempos.append(time.perf_counter() - inicio)
        if esperada == "NINGUNA":
            ok = leida is None
        else:
            ok = leida == esperada
            caracteres_total += len(esperada)
            caracteres_ok += sum(1 for a, b in zip(esperada, leida or "") if a == b)
        aciertos += int(ok)
        print(f"{foto.name:24} esperada={esperada:8} leida={leida or '-':8} {'OK' if ok else 'X'} {tiempos[-1]*1000:.0f} ms")
    print(f"\nfotos: {len(fotos)}  exactas: {aciertos} ({aciertos/len(fotos):.0%})")
    if caracteres_total:
        print(f"por caracter: {caracteres_ok/caracteres_total:.1%}")
    tiempos.sort()
    print(f"mediana: {tiempos[len(tiempos)//2]*1000:.0f} ms  p90: {tiempos[int(len(tiempos)*0.9)]*1000:.0f} ms")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1] if len(sys.argv) > 1 else "tools/spike-patentes"))
```

Si los campos de la detección no se llaman `bounding_box.x1` / `confidence`, imprimir `dir(mejor)`
una vez, corregir y anotarlo: es la única adaptación permitida.

**Step 3: correr y documentar.** `/tmp/claude/spike-patentes/bin/python tools/spike-patentes.py`.
Crear `docs/superpowers/analisis/2026-09-22-spike-ocr-patentes.md` con: versiones reales de los tres
paquetes, la tabla de salida, exactitud por foto y por carácter, mediana y p90, y **la decisión que
sale de la regla del spec §5.1**: ≥ 90 % por carácter → la pieza A devuelve texto; < 90 % → la
pieza A devuelve solo «hay patente» y el recorte, y el texto lo teclea el patrullero (en ese caso T2
deja `patente: null` siempre y T9 muestra el recorte en vez del texto; anotarlo al principio del
plan al ejecutar).

**Commit:**

```
git commit --only -- tools/spike-patentes.py docs/superpowers/analisis/2026-09-22-spike-ocr-patentes.md .gitignore -m "Medir el OCR de patentes sobre fotos reales antes de construir nada

El modelo global no esta afinado a Chile: antes de escribir Laravel se mide
exactitud por caracter y tiempo por foto en CPU, porque la regla del spec
decide con ese numero si la pieza A sugiere texto o solo recorta la patente."
```

---

### Task 2: El microservicio `vision`: FastAPI, dos motores ONNX, tres endpoints, pytest

**Modelo sugerido: Sonnet** (calca `transcriptor/` archivo por archivo; el motor tiene lógica de imagen).

**Files:**

- Create: `vision/app/__init__.py`, `vision/app/configuracion.py`, `vision/app/patente.py`,
  `vision/app/caras.py`, `vision/app/main.py`
- Create: `vision/requirements.txt`, `vision/requirements-dev.txt`, `vision/pytest.ini`
- Create: `vision/tests/__init__.py`, `vision/tests/conftest.py`, `vision/tests/test_main.py`
- Modify: `.gitignore` (append `vision/.venv/`)

**Interfaces:** produce `POST /patente`, `POST /caras`, `GET /salud` (spec §5). Los consume T6.

**Step 0: dependencias.** `vision/requirements.txt` (fijar las versiones que T1 probó; estas son
las de referencia del 2026-09-22):

```
fastapi==0.115.6
uvicorn[standard]==0.34.0
python-multipart==0.0.20
onnxruntime==1.20.1
opencv-python-headless==4.11.0.86
numpy==2.2.1
open-image-models[onnx]==0.4.0
fast-plate-ocr[onnx]==1.0.1
```

`vision/requirements-dev.txt`: `pytest==8.3.4`, `httpx==0.28.1`, `ruff==0.8.4`. `vision/pytest.ini`:
`[pytest]\ntestpaths = tests\npythonpath = .`.

**Step 1: los tests en ROJO.** `vision/tests/conftest.py`:

```python
"""Dobles de los dos motores: los tests no cargan ONNX ni tocan modelos."""
from __future__ import annotations

import io

import numpy as np
import pytest
from fastapi.testclient import TestClient

from app.configuracion import Configuracion
from app.main import crear_app

TOKEN = "token-de-prueba"


def jpeg_de_prueba(ancho: int = 64, alto: int = 48) -> bytes:
    import cv2

    lienzo = np.full((alto, ancho, 3), 200, dtype=np.uint8)
    ok, datos = cv2.imencode(".jpg", lienzo)
    assert ok
    return datos.tobytes()


class LectorFalso:
    """`leer(imagen)` devuelve lo que el test le mande."""

    def __init__(self, patente: str | None = "ABCD12", confianza: float | None = 0.93) -> None:
        self.patente = patente
        self.confianza = confianza
        self.llamadas = 0
        self.nombres = ("detector-falso", "ocr-falso")

    def leer(self, imagen):
        self.llamadas += 1
        return self.patente, self.confianza


class DifuminadorFalso:
    """`difuminar(imagen, intensidad)` devuelve la misma imagen y n caras."""

    def __init__(self, caras: int = 2) -> None:
        self.caras = caras
        self.nombre = "caras-falso"

    def difuminar(self, imagen, intensidad: str):
        return imagen, self.caras


@pytest.fixture
def motores():
    return LectorFalso(), DifuminadorFalso()


@pytest.fixture
def cliente(motores):
    lector, difuminador = motores
    app = crear_app(Configuracion(token=TOKEN, directorio_de_modelos="/no-existe"), lector, difuminador)
    with TestClient(app) as c:
        yield c


def cabecera(token: str = TOKEN) -> dict[str, str]:
    return {"Authorization": f"Bearer {token}"}


def archivo(datos: bytes | None = None, nombre: str = "foto.jpg") -> dict:
    return {"imagen": (nombre, io.BytesIO(datos if datos is not None else jpeg_de_prueba()), "image/jpeg")}
```

`vision/tests/test_main.py`:

```python
"""Contrato de `vision` (spec §5): token, tamaños, firma de imagen, patente normalizada, caras."""
from __future__ import annotations

import pytest

from app.configuracion import Configuracion
from app.main import crear_app
from app.patente import normalizar_patente
from tests.conftest import DifuminadorFalso, LectorFalso, archivo, cabecera, jpeg_de_prueba


def test_sin_token_no_arranca():
    with pytest.raises(RuntimeError):
        crear_app(Configuracion(token="", directorio_de_modelos="/x"), LectorFalso(), DifuminadorFalso())


def test_sin_token_es_401(cliente):
    assert cliente.get("/salud").status_code == 401
    assert cliente.post("/patente", files=archivo()).status_code == 401
    assert cliente.post("/caras", files=archivo(), headers=cabecera("otro")).status_code == 401


def test_salud_dice_modelos_y_version(cliente):
    r = cliente.get("/salud", headers=cabecera())
    assert r.status_code == 200
    cuerpo = r.json()
    assert cuerpo["estado"] == "ok"
    assert cuerpo["modelos"] == ["detector-falso", "ocr-falso", "caras-falso"]
    assert "version" in cuerpo and "cola" in cuerpo


def test_patente_devuelve_texto_confianza_y_modelos(cliente):
    r = cliente.post("/patente", files=archivo(), headers=cabecera())
    assert r.status_code == 200
    cuerpo = r.json()
    assert cuerpo["patente"] == "ABCD12"
    assert cuerpo["confianza"] == pytest.approx(0.93)
    assert cuerpo["modelo_detector"] == "detector-falso"
    assert cuerpo["modelo_ocr"] == "ocr-falso"
    assert cuerpo["duracion_ms"] >= 0


def test_patente_sin_lectura_es_null(motores):
    lector, difuminador = motores
    lector.patente, lector.confianza = None, None
    from fastapi.testclient import TestClient

    app = crear_app(Configuracion(token="t", directorio_de_modelos="/x"), lector, difuminador)
    with TestClient(app) as c:
        cuerpo = c.post("/patente", files=archivo(), headers=cabecera("t")).json()
    assert cuerpo["patente"] is None and cuerpo["confianza"] is None


def test_no_imagen_es_422(cliente):
    r = cliente.post("/patente", files=archivo(b"esto no es una imagen"), headers=cabecera())
    assert r.status_code == 422


def test_svg_no_entra_aunque_diga_image(cliente):
    r = cliente.post("/caras", files=archivo(b"<svg xmlns='http://www.w3.org/2000/svg'/>", "x.svg"), headers=cabecera())
    assert r.status_code == 422


def test_tamano_es_413(motores):
    lector, difuminador = motores
    from fastapi.testclient import TestClient

    app = crear_app(Configuracion(token="t", directorio_de_modelos="/x", tope_bytes=100), lector, difuminador)
    with TestClient(app) as c:
        r = c.post("/patente", files=archivo(jpeg_de_prueba(400, 400)), headers=cabecera("t"))
    assert r.status_code == 413


def test_caras_devuelve_jpeg_sin_exif_y_cuenta(cliente):
    r = cliente.post("/caras", files=archivo(), headers=cabecera())
    assert r.status_code == 200
    assert r.headers["content-type"] == "image/jpeg"
    assert r.headers["x-caras"] == "2"
    assert r.headers["x-modelo"] == "caras-falso"
    assert r.content[:2] == b"\xff\xd8"
    assert b"Exif" not in r.content


def test_caras_intensidad_invalida_es_422(cliente):
    r = cliente.post("/caras", files=archivo(), data={"intensidad": "maxima"}, headers=cabecera())
    assert r.status_code == 422


def test_el_servicio_no_acepta_url_ni_modelo(cliente):
    # Campos que NO existen en la firma: se ignoran, y sin `imagen` es 422.
    r = cliente.post("/patente", data={"url": "http://169.254.169.254/", "modelo": "x"}, headers=cabecera())
    assert r.status_code == 422


@pytest.mark.parametrize(
    "crudo,esperado",
    [("abcd-12", "ABCD12"), ("AB 1234", "AB1234"), ("ABCD123", None), ("", None), ("ABCD1O", None)],
)
def test_normalizar_patente_chilena(crudo, esperado):
    assert normalizar_patente(crudo) == esperado
```

**Verlo en rojo:** `vision/.venv/bin/pytest -q vision` → `ModuleNotFoundError: app`.

**Step 2: la configuración.** `vision/app/__init__.py` vacío. `vision/app/configuracion.py`:

```python
"""Configuración de `vision`, leída del entorno una vez al arrancar (spec §5)."""
from __future__ import annotations

import os
from dataclasses import dataclass


@dataclass(frozen=True)
class Configuracion:
    token: str
    directorio_de_modelos: str
    modelo_detector: str = "yolo-v9-t-384-license-plate-end2end"
    modelo_ocr: str = "cct-s-v2-global-model"
    modelo_caras: str = "face_detection_yunet_2023mar.onnx"
    hilos: int = 2
    tope_bytes: int = 6 * 1024 * 1024
    concurrencia: int = 2
    espera_maxima_s: float = 10.0
    lado_maximo_px: int = 1600
    calidad_jpeg: int = 85

    @classmethod
    def desde_entorno(cls) -> "Configuracion":
        return cls(
            token=os.environ.get("VISION_TOKEN", ""),
            directorio_de_modelos=os.environ.get("VISION_MODELOS", "/modelos"),
            hilos=int(os.environ.get("VISION_HILOS", "2")),
        )
```

**Step 3: el lector de patentes.** `vision/app/patente.py`:

```python
"""Detector + OCR de patentes chilenas (spec §5.1). Solo devuelve texto que calza con un formato."""
from __future__ import annotations

import re
from typing import Protocol

import numpy as np

# 2007 en adelante: BBBB00. Anterior: BB0000. Motos/remolques (D-5): BB0000 ya cubre remolques;
# las motos BBB00 y BB000 se agregan SOLO si D-5 lo aprueba.
FORMATOS = (re.compile(r"^[A-Z]{4}[0-9]{2}$"), re.compile(r"^[A-Z]{2}[0-9]{4}$"))


def normalizar_patente(crudo: str) -> str | None:
    limpio = re.sub(r"[^A-Z0-9]", "", (crudo or "").upper())
    return limpio if any(f.match(limpio) for f in FORMATOS) else None


class Lector(Protocol):
    nombres: tuple[str, str]

    def leer(self, imagen: np.ndarray) -> tuple[str | None, float | None]: ...


class LectorReal:
    """Carga ONNX una vez. `leer` recorta la mejor detección y pasa el recorte por el OCR."""

    def __init__(self, configuracion) -> None:
        from fast_plate_ocr import LicensePlateRecognizer
        from open_image_models import create_detector

        self._detector = create_detector(configuracion.modelo_detector)
        self._ocr = LicensePlateRecognizer(configuracion.modelo_ocr)
        self.nombres = (configuracion.modelo_detector, configuracion.modelo_ocr)

    def leer(self, imagen: np.ndarray) -> tuple[str | None, float | None]:
        import cv2

        detecciones = self._detector.predict(imagen)
        if not detecciones:
            return None, None
        mejor = max(detecciones, key=lambda d: d.confidence)
        caja = mejor.bounding_box
        x1, y1, x2, y2 = (max(0, int(caja.x1)), max(0, int(caja.y1)), int(caja.x2), int(caja.y2))
        recorte = imagen[y1:y2, x1:x2]
        if recorte.size == 0:
            return None, None
        textos, confianzas = self._ocr.run(cv2.cvtColor(recorte, cv2.COLOR_BGR2GRAY), return_confidence=True)
        texto = textos[0] if len(textos) else ""
        confianza = float(np.mean(confianzas[0])) if len(confianzas) else None
        return normalizar_patente(texto), confianza
```

Si `run(..., return_confidence=True)` devuelve otra forma (T1 lo vio), adaptar SOLO esa línea.

**Step 4: el difuminador.** `vision/app/caras.py`:

```python
"""Detección de caras con YuNet y mosaico por bloques (spec §5). Nunca guarda coordenadas."""
from __future__ import annotations

from typing import Protocol

import numpy as np

INTENSIDADES = {"normal": 16, "fuerte": 8}


class Difuminador(Protocol):
    nombre: str

    def difuminar(self, imagen: np.ndarray, intensidad: str) -> tuple[np.ndarray, int]: ...


def mosaico(imagen: np.ndarray, x: int, y: int, w: int, h: int, bloque: int) -> None:
    import cv2

    alto, ancho = imagen.shape[:2]
    # Se amplía la caja un 20 %: el pelo y la barbilla también identifican.
    mx, my = int(w * 0.2), int(h * 0.2)
    x1, y1 = max(0, x - mx), max(0, y - my)
    x2, y2 = min(ancho, x + w + mx), min(alto, y + h + my)
    if x2 <= x1 or y2 <= y1:
        return
    region = imagen[y1:y2, x1:x2]
    pequena = cv2.resize(region, (max(1, (x2 - x1) // bloque), max(1, (y2 - y1) // bloque)), interpolation=cv2.INTER_LINEAR)
    imagen[y1:y2, x1:x2] = cv2.resize(pequena, (x2 - x1, y2 - y1), interpolation=cv2.INTER_NEAREST)


class DifuminadorReal:
    def __init__(self, configuracion) -> None:
        import os

        import cv2

        ruta = os.path.join(configuracion.directorio_de_modelos, configuracion.modelo_caras)
        self._detector = cv2.FaceDetectorYN.create(ruta, "", (320, 320), score_threshold=0.6)
        self.nombre = configuracion.modelo_caras

    def difuminar(self, imagen: np.ndarray, intensidad: str) -> tuple[np.ndarray, int]:
        alto, ancho = imagen.shape[:2]
        self._detector.setInputSize((ancho, alto))
        _, caras = self._detector.detect(imagen)
        if caras is None:
            return imagen, 0
        bloque = INTENSIDADES[intensidad]
        for cara in caras:
            x, y, w, h = (int(v) for v in cara[:4])
            mosaico(imagen, x, y, w, h, bloque)
        return imagen, int(len(caras))
```

**Step 5: la app.** `vision/app/main.py`:

```python
"""`POST /patente`, `POST /caras`, `GET /salud`, y nada más (spec §5).

Recibe BYTES. Nunca una URL, una ruta ni un nombre de modelo. Los tres endpoints exigen el token de
servicio. Ningún log lleva la patente, el nombre del archivo ni coordenadas de caras.
"""
from __future__ import annotations

import asyncio
import hmac
import logging
import threading
import time
from contextlib import asynccontextmanager
from typing import Literal

import cv2
import numpy as np
from fastapi import Depends, FastAPI, File, Form, Header, HTTPException, Response, UploadFile
from fastapi.concurrency import run_in_threadpool

from app.caras import Difuminador, DifuminadorReal
from app.configuracion import Configuracion
from app.patente import Lector, LectorReal

logger = logging.getLogger("vision")
VERSION = "1.0.0"
Intensidad = Literal["normal", "fuerte"]
FIRMAS = (b"\xff\xd8\xff", b"\x89PNG\r\n\x1a\n", b"RIFF")


def crear_app(configuracion: Configuracion, lector: Lector | None, difuminador: Difuminador | None) -> FastAPI:
    if configuracion.token == "":
        raise RuntimeError("VISION_TOKEN está vacío: vision no arranca sin token de servicio.")

    estado = {"lector": lector, "difuminador": difuminador, "en_curso": 0}
    semaforo = threading.BoundedSemaphore(configuracion.concurrencia)
    cv2.setNumThreads(configuracion.hilos)

    @asynccontextmanager
    async def ciclo_de_vida(app: FastAPI):
        if estado["lector"] is None:
            estado["lector"] = LectorReal(configuracion)
        if estado["difuminador"] is None:
            estado["difuminador"] = DifuminadorReal(configuracion)
        logger.info("vision listo: %s", nombres())
        yield

    def nombres() -> list[str]:
        return [*estado["lector"].nombres, estado["difuminador"].nombre]

    app = FastAPI(title="vision", docs_url=None, redoc_url=None, openapi_url=None, lifespan=ciclo_de_vida)

    def exigir_token(authorization: str | None = Header(default=None)) -> None:
        esperado = f"Bearer {configuracion.token}"
        if authorization is None or not hmac.compare_digest(authorization, esperado):
            raise HTTPException(status_code=401, detail="Sin token de servicio.")

    async def decodificar(imagen: UploadFile) -> np.ndarray:
        contenido = await imagen.read(configuracion.tope_bytes + 1)
        if len(contenido) > configuracion.tope_bytes:
            raise HTTPException(status_code=413, detail="La imagen supera el tope.")
        if not contenido.startswith(FIRMAS):
            raise HTTPException(status_code=422, detail="El archivo no es JPEG, PNG ni WebP.")
        matriz = cv2.imdecode(np.frombuffer(contenido, dtype=np.uint8), cv2.IMREAD_COLOR)
        if matriz is None:
            raise HTTPException(status_code=422, detail="La imagen no se pudo decodificar.")
        alto, ancho = matriz.shape[:2]
        lado = max(alto, ancho)
        if lado > configuracion.lado_maximo_px:
            factor = configuracion.lado_maximo_px / lado
            matriz = cv2.resize(matriz, (int(ancho * factor), int(alto * factor)), interpolation=cv2.INTER_AREA)
        return matriz

    async def con_turno(trabajo):
        # Dos a la vez; la tercera espera hasta `espera_maxima_s` y después 429.
        adquirido = await run_in_threadpool(semaforo.acquire, True, configuracion.espera_maxima_s)
        if not adquirido:
            raise HTTPException(status_code=429, detail="vision está ocupado.")
        estado["en_curso"] += 1
        try:
            return await run_in_threadpool(trabajo)
        finally:
            estado["en_curso"] -= 1
            semaforo.release()

    @app.get("/salud", dependencies=[Depends(exigir_token)])
    async def salud() -> dict:
        return {"estado": "ok", "modelos": nombres(), "version": VERSION, "cola": estado["en_curso"]}

    @app.post("/patente", dependencies=[Depends(exigir_token)])
    async def patente(imagen: UploadFile = File(...)) -> dict:
        matriz = await decodificar(imagen)
        inicio = time.perf_counter()
        texto, confianza = await con_turno(lambda: estado["lector"].leer(matriz))
        duracion = int((time.perf_counter() - inicio) * 1000)
        logger.info("patente: leida=%s ms=%s", texto is not None, duracion)
        detector, ocr = estado["lector"].nombres
        return {
            "patente": texto,
            "confianza": None if confianza is None else round(float(confianza), 3),
            "modelo_detector": detector,
            "modelo_ocr": ocr,
            "version": VERSION,
            "duracion_ms": duracion,
        }

    @app.post("/caras", dependencies=[Depends(exigir_token)])
    async def caras(imagen: UploadFile = File(...), intensidad: Intensidad = Form("normal")) -> Response:
        matriz = await decodificar(imagen)
        inicio = time.perf_counter()
        salida, cuantas = await con_turno(lambda: estado["difuminador"].difuminar(matriz, intensidad))
        # Re-codificar a JPEG SIN metadatos: imencode no escribe EXIF.
        ok, datos = cv2.imencode(".jpg", salida, [int(cv2.IMWRITE_JPEG_QUALITY), configuracion.calidad_jpeg])
        if not ok:
            raise HTTPException(status_code=500, detail="No se pudo codificar la salida.")
        duracion = int((time.perf_counter() - inicio) * 1000)
        logger.info("caras: n=%s ms=%s", cuantas, duracion)
        return Response(
            content=datos.tobytes(),
            media_type="image/jpeg",
            headers={"X-Caras": str(cuantas), "X-Modelo": estado["difuminador"].nombre, "X-Version": VERSION, "X-Duracion-Ms": str(duracion)},
        )

    return app


def app_desde_entorno() -> FastAPI:
    return crear_app(Configuracion.desde_entorno(), None, None)


app = app_desde_entorno
```

`uvicorn` se lanza con `--factory app.main:app` (T3), porque `app` es una fábrica: así los tests
construyen la app con dobles sin leer el entorno.

**Step 6: VERDE.** `vision/.venv/bin/pytest -q vision` → 13 passed. `ruff check vision` limpio.

**Contraprueba:** en `main.py`, quitar `if not contenido.startswith(FIRMAS)` → `test_no_imagen_es_422`
y `test_svg…` fallan. Restaurar. Cambiar `FORMATOS` para aceptar 7 caracteres → `test_normalizar…`
falla. Restaurar.

**Commit:**

```
git commit --only -- vision/ .gitignore -m "Microservicio vision: patente y caras por foto, con token, firma de imagen y salida sin metadatos

Un solo proceso con dos motores ONNX en CPU porque separarlos duplicaba
Python y RAM base sin ganar nada. Recibe bytes y nunca una URL: el host lo
decide Laravel por configuracion. Solo devuelve una patente que calce con un
formato chileno; lo demas es null y lo teclea el patrullero. El difuminado es
mosaico por bloques, no gaussiano, porque el gaussiano se revierte."
```

---

### Task 3: Empaquetar `vision`: imagen con modelos horneados, red interna, compose nativo y remoto

**Modelo sugerido: Haiku** (calca `transcriptor/Dockerfile` y su bloque de compose).

**Files:**

- Create: `vision/Dockerfile`
- Modify: `docker-compose.yml` (servicio `vision`, red `seguridad-graneros_vision`)
- Create: `deploy/vision-remoto/docker-compose.yml`, `deploy/vision-remoto/Caddyfile`,
  `deploy/vision-remoto/README.md`
- Modify: `.github/workflows/ci.yml` (job `vision`: pytest + ruff + build de la imagen)
- Modify: `tests/Feature/CandadosDelEcosistemaTest.php` (o el test que cobra `docker compose config`
  del transcriptor en T13 del audio: agregar `vision` a la misma comprobación)

**Step 1: el Dockerfile.** `vision/Dockerfile`:

```dockerfile
# ─── Etapa 1: bajar los modelos, CON red ─────────────────────────────────────
FROM python:3.12.7-slim-bookworm AS modelos
WORKDIR /descarga
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
# Los dos paquetes bajan sus pesos al primer uso; se fuerza acá para que la
# imagen final corra sin red. YuNet se baja del zoo de OpenCV por su commit.
RUN python -c "from open_image_models import create_detector; create_detector('yolo-v9-t-384-license-plate-end2end')" \
 && python -c "from fast_plate_ocr import LicensePlateRecognizer; LicensePlateRecognizer('cct-s-v2-global-model')" \
 && mkdir -p /modelos \
 && python - <<'PY'
import shutil, pathlib, os
# Copia lo que los paquetes cachearon en ~/.cache a /modelos, para que la etapa final no dependa del HOME.
for origen in (pathlib.Path.home()/".cache"/"open-image-models", pathlib.Path.home()/".cache"/"fast-plate-ocr"):
    if origen.exists():
        shutil.copytree(origen, pathlib.Path("/modelos")/origen.name, dirs_exist_ok=True)
PY
ADD https://github.com/opencv/opencv_zoo/raw/main/models/face_detection_yunet/face_detection_yunet_2023mar.onnx /modelos/face_detection_yunet_2023mar.onnx

# ─── Etapa 2: la imagen que corre, SIN red ────────────────────────────────────
FROM python:3.12.7-slim-bookworm
RUN groupadd --system vision && useradd --system --gid vision --home /app vision \
 && apt-get update && apt-get install -y --no-install-recommends libglib2.0-0 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY --from=modelos /modelos /modelos
COPY app ./app
ENV VISION_MODELOS=/modelos \
    XDG_CACHE_HOME=/modelos \
    PYTHONUNBUFFERED=1 \
    OMP_NUM_THREADS=2
USER vision
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
    CMD python -c "import os,urllib.request; r=urllib.request.Request('http://127.0.0.1:8000/salud', headers={'Authorization': 'Bearer '+os.environ['VISION_TOKEN']}); urllib.request.urlopen(r, timeout=4)" || exit 1
CMD ["uvicorn", "app.main:app", "--factory", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

Si los paquetes guardan los pesos en otra ruta, `docker run --rm <imagen> find / -name "*.onnx"` lo
dice: ajustar SOLO las rutas de copia y `XDG_CACHE_HOME`, y anotarlo.

**Step 2: compose nativo.** En `docker-compose.yml`, después de `transcriptor:`:

```yaml
  # Visión por foto: patente y caras. Misma política que el transcriptor: red
  # interna sin salida, sin puerto publicado, modelos horneados. `cpus: 2` y el
  # semáforo de 2 del servicio son el mismo número a propósito.
  vision:
    container_name: seguridad-graneros-app-vision
    mem_limit: 1g
    mem_reservation: 384m
    cpus: 2
    restart: unless-stopped
    build:
      context: ./vision
      dockerfile: Dockerfile
    security_opt:
      - no-new-privileges:true
    environment:
      - VISION_TOKEN=${VISION_TOKEN:-token-de-desarrollo}
      - VISION_HILOS=2
    networks:
      - seguridad-graneros_vision
```

Agregar `seguridad-graneros_vision` (con `internal: true`, mismo comentario que la de transcripción)
a `networks:` y a las `networks:` de `app` y `worker`.

**Step 3: compose remoto (listo, no desplegado).** `deploy/vision-remoto/docker-compose.yml`:

```yaml
# Modalidad REMOTA de `vision` (spec §4): un VPS dedicado a microservicios.
# El contrato es el mismo; lo único que cambia en el sistema es VISION_URL y
# VISION_TOKEN. Caddy publica 443 SOLO a la IP del VPS municipal.
services:
  vision:
    image: ghcr.io/muni-graneros/seguridad-graneros-vision:${VISION_VERSION:?}
    mem_limit: 1g
    cpus: 2
    restart: unless-stopped
    security_opt: ["no-new-privileges:true"]
    environment:
      - VISION_TOKEN=${VISION_TOKEN:?}
      - VISION_HILOS=2
    networks: [interna]
  caddy:
    image: caddy:2.9.1-alpine
    restart: unless-stopped
    ports: ["443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    networks: [interna, salida]
networks:
  interna:
    internal: true
  salida: {}
volumes:
  caddy_data: {}
```

`deploy/vision-remoto/Caddyfile`:

```
{$VISION_DOMINIO} {
    @permitida remote_ip {$IP_VPS_MUNICIPAL}
    handle @permitida {
        reverse_proxy vision:8000
    }
    respond 403
}
```

`deploy/vision-remoto/README.md`: cómo publicar la imagen (`docker build -t … vision/ && docker push`),
las tres variables (`VISION_VERSION`, `VISION_TOKEN`, `VISION_DOMINIO`, `IP_VPS_MUNICIPAL`), el
`firewalld` del VPS remoto (443 solo desde esa IP) y, en el municipal, `VISION_URL=https://<dominio>`
+ el mismo token. Y la frase: «con la modalidad remota, el servicio `vision` del compose municipal se
para (`docker compose stop vision`) y no se borra: volver atrás es cambiar dos variables».

**Step 4: CI.** En `.github/workflows/ci.yml`, un job `vision` calcado del job del transcriptor
(T13 del audio): `pip install -r vision/requirements-dev.txt`, `ruff check vision`, `pytest -q vision`
con `paths` filter `vision/**`; y `docker build vision/` solo en `main`/etiquetas.

**Step 5: el candado.** En el test que cobra el compose (el de T13 del audio), agregar `vision` a la
lista de servicios que **no** tienen `ports:` y que están en una red `internal: true`. Verlo en rojo
antes de tocar el compose (correrlo con el servicio sin red interna).

**Commit:**

```
git commit --only -- vision/Dockerfile docker-compose.yml deploy/vision-remoto .github/workflows/ci.yml tests/Feature/<TestDelCompose>.php -m "Empaquetar vision: imagen sin red con modelos horneados, y las dos modalidades listas

Nativa: contenedor en la red interna del sistema, sin puerto. Remota: compose
propio con Caddy que publica 443 solo a la IP del VPS municipal, para el dia
que los microservicios se muevan; el sistema cambia dos variables y nada de
codigo. El candado del compose cobra que vision no exponga puertos."
```

---

### Task 4: Los tres interruptores, `config/vision.php`, `App\Support\Patente` y el candado de modalidad

**Modelo sugerido: Haiku** (configuración, una clase de dos métodos y tests calcados).

**Files:**

- Modify: `config/features.php`
- Create: `config/vision.php`
- Create: `app/Support/Patente.php`
- Create: `tests/Feature/InterruptoresDeVisionTest.php`
- Create: `tests/Feature/ModalidadDeVisionTest.php`
- Create: `tests/Unit/PatenteTest.php`
- Modify: `.env.example` (**solo append con `printf >>`**)

**Interfaces:** produce `Feature::active('patente-por-foto'|'difuminado-de-caras'|'eventos-de-camaras')`,
`config('vision.*')`, `Patente::normalizar()`. Los consumen T6–T13.

**Step 1: tests en ROJO.** `tests/Feature/InterruptoresDeVisionTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * Tres interruptores, uno por pieza, que nacen APAGADOS (spec §1 y §6): se
 * encienden en producción uno por uno según los recursos medidos, y se apagan
 * el mismo día en que Jurídica o la Dirección lo pidan, sin redeploy.
 */
it('los tres interruptores de visión nacen apagados', function (string $interruptor) {
    expect(Feature::active($interruptor))->toBeFalse()
        ->and(config("features.{$interruptor}"))->toBeFalse();
})->with(['patente-por-foto', 'difuminado-de-caras', 'eventos-de-camaras']);

it('cada uno se enciende y apaga por separado', function () {
    Feature::activate('patente-por-foto');

    expect(Feature::active('patente-por-foto'))->toBeTrue()
        ->and(Feature::active('difuminado-de-caras'))->toBeFalse()
        ->and(Feature::active('eventos-de-camaras'))->toBeFalse();
});
```

`tests/Feature/ModalidadDeVisionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\HostDeTiempoReal;

/*
 * Las dos modalidades del microservicio (spec §4): nativa (nombre de servicio
 * de compose, http, red interna) o remota (dominio o IP alcanzable desde
 * fuera, y entonces SOLO https). Una URL remota en http mandaría fotos de
 * procedimientos en claro por internet. El mismo candado aplica al transcriptor.
 */
function urlDeServicioEsCoherente(string $url): bool
{
    $partes = parse_url($url);
    $host = (string) ($partes['host'] ?? '');
    $esquema = (string) ($partes['scheme'] ?? '');

    if ($host === '' || ! in_array($esquema, ['http', 'https'], true)) {
        return false;
    }

    return HostDeTiempoReal::alcanzableDesdeFuera($host) ? $esquema === 'https' : true;
}

it('la URL de visión configurada es nativa por http o remota por https', function () {
    expect(urlDeServicioEsCoherente((string) config('vision.url')))->toBeTrue(
        'VISION_URL apunta a un host alcanzable desde fuera sin https, o no es una URL.'
    );
});

it('la URL del transcriptor cumple lo mismo', function () {
    expect(urlDeServicioEsCoherente((string) config('transcriptor.url')))->toBeTrue(
        'TRANSCRIPTOR_URL apunta a un host alcanzable desde fuera sin https, o no es una URL.'
    );
});

it('una remota por http se detecta', function () {
    expect(urlDeServicioEsCoherente('http://vision.ejemplo.cl'))->toBeFalse()
        ->and(urlDeServicioEsCoherente('https://vision.ejemplo.cl'))->toBeTrue()
        ->and(urlDeServicioEsCoherente('http://vision:8000'))->toBeTrue()
        ->and(urlDeServicioEsCoherente('vision:8000'))->toBeFalse();
});
```

`tests/Unit/PatenteTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Patente;

/*
 * El mismo candado que en el servicio (`vision/app/patente.py`), del lado de
 * Laravel: lo que el servicio devuelva o lo que un patrullero corrija a mano
 * tiene que calzar con un formato chileno, o no se guarda.
 */
it('normaliza y acepta los dos formatos vigentes', function (string $crudo, ?string $esperado) {
    expect(Patente::normalizar($crudo))->toBe($esperado);
})->with([
    ['abcd-12', 'ABCD12'],
    ['AB 1234', 'AB1234'],
    ['ABCD123', null],
    ['', null],
    ['ABCD1O', null],
    [' bcjt·45 ', 'BCJT45'],
]);
```

**Verlo en rojo:** los tres archivos. `config('vision.url')` es null → `urlDeServicioEsCoherente('')`
falla; `Patente` no existe.

**Step 2: interruptores.** Al final del array de `config/features.php`, antes del `];`:

```php
    // Fase 4.9, visión por foto y eventos de cámaras (spec
    // docs/superpowers/specs/2026-09-22-vision-y-eventos-de-camaras-design.md).
    // Nacen APAGADAS y se encienden UNA POR UNA en producción según los recursos
    // medidos del VPS (spec §6): primero eventos-de-camaras (cero RAM en el
    // VPS), después patente-por-foto, y difuminado-de-caras solo con la
    // respuesta de Jurídica (D-3). Apagada, la pieza no despacha ningún Job ni
    // cambia ninguna respuesta: el candado lo cobra cada test de la fase.
    'patente-por-foto' => false,
    'difuminado-de-caras' => false,
    'eventos-de-camaras' => false,
```

**Step 3: `config/vision.php`:**

```php
<?php

declare(strict_types=1);

/*
 * El microservicio `vision` (spec §4 y §5): patente y caras por foto.
 *
 * Dos modalidades y un solo contrato. Nativa: `http://vision:8000`, nombre de
 * servicio de compose en una red interna sin salida. Remota: `https://…` de un
 * VPS dedicado. Laravel no distingue: manda bytes a esta URL con este token.
 * NUNCA una URL que decida el cliente. Token vacío = el Job falla ruidoso sin
 * mandar una foto a ninguna parte (misma regla que el transcriptor).
 */
return [
    'url' => env('VISION_URL', 'http://vision:8000'),

    'token' => env('VISION_TOKEN', ''),

    // Una foto tarda menos de 1 s; 30 s deja aire a un nodo cargado.
    'timeout' => (int) env('VISION_TIMEOUT', 30),

    // Umbral bajo el cual la sugerencia se muestra con la etiqueta «confianza
    // baja» (spec §8). No decide si se guarda: se guarda siempre como sugerencia.
    'confianza_minima' => (float) env('VISION_CONFIANZA_MINIMA', 0.8),

    // Intensidad del mosaico de caras: `normal` (16 px) o `fuerte` (8 px).
    'intensidad_difuminado' => env('VISION_INTENSIDAD_DIFUMINADO', 'normal'),
];
```

**Step 4: `app/Support/Patente.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Support;

/**
 * Formato de patente chilena, el mismo regex que en `vision/app/patente.py`.
 *
 * Dos lados, un candado: lo que devuelva el servicio y lo que corrija el
 * patrullero pasan por acá antes de guardarse. Sin estado, sin dependencias.
 * Motos y otros formatos se agregan cuando D-5 lo decida, en los DOS lados.
 */
final class Patente
{
    private const FORMATOS = ['/^[A-Z]{4}[0-9]{2}$/', '/^[A-Z]{2}[0-9]{4}$/'];

    public static function normalizar(string $cruda): ?string
    {
        $limpia = (string) preg_replace('/[^A-Z0-9]/', '', mb_strtoupper($cruda));

        foreach (self::FORMATOS as $formato) {
            if (preg_match($formato, $limpia) === 1) {
                return $limpia;
            }
        }

        return null;
    }
}
```

**Step 5: `.env.example`, solo append:**

```bash
printf '\n# Vision por foto (Fase 4.9): nativa http://vision:8000 o remota https://…; token compartido con el servicio.\nVISION_URL=http://vision:8000\nVISION_TOKEN=\nVISION_TIMEOUT=30\nVISION_CONFIANZA_MINIMA=0.8\nVISION_INTENSIDAD_DIFUMINADO=normal\n' >> .env.example
```

**Step 6: VERDE**, Pint, PHPStan sobre `app/Support/Patente.php`.

**Contraprueba:** cambiar `'eventos-de-camaras' => true` → el test del dataset falla. Restaurar. En
`Patente`, quitar `mb_strtoupper` → `'abcd-12'` falla. Restaurar.

**Commit:**

```
git commit --only -- config/features.php config/vision.php app/Support/Patente.php tests/Feature/InterruptoresDeVisionTest.php tests/Feature/ModalidadDeVisionTest.php tests/Unit/PatenteTest.php .env.example -m "Declarar los tres interruptores de vision apagados, la configuracion del servicio y el candado de modalidad

Cada pieza se enciende por separado y en produccion, sin redeploy, segun los
recursos medidos. La URL del servicio es nativa por http (nombre de compose en
red interna) o remota por https, nunca remota por http: mandaria fotos de
procedimientos en claro. El mismo candado se aplica al transcriptor."
```

---

### Task 5: Migración: columnas de visión en `procedimiento_fotos`, tabla `capturas_de_camara`, modelo y factory

**Modelo sugerido: Haiku** (migración y modelo calcados de T3 del audio).

**Files:**

- Create: `database/migrations/2026_09_22_100000_agregar_vision_a_fotos_y_capturas_de_camara.php`
- Modify: `app/Models/ProcedimientoFoto.php`
- Create: `app/Models/CapturaDeCamara.php`
- Create: `database/factories/CapturaDeCamaraFactory.php`
- Create: `database/factories/ProcedimientoFotoFactory.php` (si no existe)
- Modify: `app/Services/Terreno/FotoDeTerreno.php` (`CARPETA_CAPTURAS` y `CARPETA_DIFUMINADAS` en `CARPETAS`)
- Modify: `app/Console/Commands/PurgarRastroVehiculos.php` (las dos carpetas nuevas en el `match` de olvidar)
- Create: `tests/Feature/EsquemaDeVisionTest.php`
- Create: `docs/migraciones/2026-09-22-vision.sql.txt` (el SQL para que César lo revise: **nunca se aplica solo en producción**)

**Step 1: test en ROJO.** `tests/Feature/EsquemaDeVisionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\CapturaDeCamara;
use App\Models\Incidente;
use App\Models\ProcedimientoFoto;
use App\Services\Terreno\FotoDeTerreno;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;

uses(RefreshDatabase::class);

it('procedimiento_fotos tiene las columnas de patente y difuminado, todas nulas por defecto', function () {
    foreach (['patente_leida', 'patente_confianza', 'patente_leida_en', 'patente_confirmada', 'patente_aceptada_por_user_id', 'ruta_difuminada', 'caras_difuminadas', 'procesada_en'] as $columna) {
        expect(Schema::hasColumn('procedimiento_fotos', $columna))->toBeTrue("falta {$columna}");
    }

    $foto = ProcedimientoFoto::factory()->create();

    expect($foto->patente_leida)->toBeNull()
        ->and($foto->caras_difuminadas)->toBeNull()
        ->and($foto->procesada_en)->toBeNull();
});

it('una captura de cámara cuelga de un incidente y conserva la fila al purgarse', function () {
    $incidente = Incidente::factory()->create();
    $captura = CapturaDeCamara::factory()->create(['incidente_id' => $incidente->id]);

    expect($captura->incidente->is($incidente))->toBeTrue()
        ->and($captura->ruta)->toStartWith(FotoDeTerreno::CARPETA_CAPTURAS.'/')
        ->and($captura->purgado_en)->toBeNull();

    $captura->update(['ruta' => null, 'purgado_en' => now()]);

    expect(CapturaDeCamara::count())->toBe(1);
});

it('las carpetas nuevas están en la lista blanca de FotoDeTerreno', function () {
    expect(FotoDeTerreno::CARPETAS)->toContain(FotoDeTerreno::CARPETA_CAPTURAS)
        ->toContain(FotoDeTerreno::CARPETA_DIFUMINADAS);
});
```

**Step 2: la migración.**

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Fase 4.9 (spec §3.4). En `procedimiento_fotos`: la patente LEÍDA es una
 * sugerencia y la CONFIRMADA es lo que alguien aceptó o corrigió: dos columnas
 * a propósito, porque el sistema nunca escribe una patente en un expediente
 * solo. `caras_difuminadas` null = no procesada; 0 = procesada sin caras.
 *
 * `capturas_de_camara`: la imagen del momento que manda el NVR con cada aviso.
 * La fila sobrevive al archivo (ruta null + purgado_en), como el audio.
 * NO hay índice por patente: no se busca por patente en la v1 (spec §2).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('procedimiento_fotos', function (Blueprint $tabla): void {
            $tabla->string('patente_leida', 12)->nullable()->after('ruta');
            $tabla->decimal('patente_confianza', 4, 3)->nullable()->after('patente_leida');
            $tabla->timestamp('patente_leida_en')->nullable()->after('patente_confianza');
            $tabla->string('patente_confirmada', 12)->nullable()->after('patente_leida_en');
            $tabla->foreignId('patente_aceptada_por_user_id')->nullable()->after('patente_confirmada')->constrained('users')->nullOnDelete();
            $tabla->string('ruta_difuminada', 255)->nullable()->after('patente_aceptada_por_user_id');
            $tabla->unsignedTinyInteger('caras_difuminadas')->nullable()->after('ruta_difuminada');
            $tabla->timestamp('procesada_en')->nullable()->after('caras_difuminadas');
        });

        Schema::create('capturas_de_camara', function (Blueprint $tabla): void {
            $tabla->id();
            $tabla->foreignId('incidente_id')->constrained('incidentes')->cascadeOnDelete();
            $tabla->string('camara', 60);
            $tabla->unsignedSmallInteger('canal')->nullable();
            $tabla->string('codigo_evento', 40);
            $tabla->string('ruta', 255)->nullable();
            $tabla->char('sha256', 64);
            $tabla->unsignedInteger('bytes');
            // Reloj del NVR (dato) y reloj del servidor (sello), como el audio.
            $tabla->timestamp('capturado_en')->nullable();
            $tabla->timestamp('recibido_en');
            $tabla->timestamp('purgado_en')->nullable();
            $tabla->timestamps();

            $tabla->index(['camara', 'codigo_evento', 'recibido_en']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('capturas_de_camara');

        Schema::table('procedimiento_fotos', function (Blueprint $tabla): void {
            $tabla->dropConstrainedForeignId('patente_aceptada_por_user_id');
            $tabla->dropColumn(['patente_leida', 'patente_confianza', 'patente_leida_en', 'patente_confirmada', 'ruta_difuminada', 'caras_difuminadas', 'procesada_en']);
        });
    }
};
```

**Step 3: modelos.** En `ProcedimientoFoto`: agregar a `$fillable` las ocho columnas nuevas; a
`casts()`: `'patente_confianza' => 'float', 'patente_leida_en' => 'datetime', 'caras_difuminadas' => 'integer', 'procesada_en' => 'datetime'`;
`@property` para cada una; `use HasFactory` si falta; y un método:

```php
    /** La ruta que se sirve por defecto: la difuminada si existe (spec §3.4). */
    public function rutaParaMostrar(): string
    {
        return $this->ruta_difuminada ?? $this->ruta;
    }
```

`app/Models/CapturaDeCamara.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

/**
 * La imagen del momento que el NVR manda con cada aviso (spec §3.4).
 *
 * Es evidencia del AVISO, no del hecho: si la central descarta el aviso, la
 * captura se purga con el plazo corto (D-4); si lo confirma, sigue al incidente.
 *
 * @property int $id
 * @property int $incidente_id
 * @property string $camara
 * @property int|null $canal
 * @property string $codigo_evento
 * @property string|null $ruta
 * @property string $sha256
 * @property int $bytes
 * @property \Illuminate\Support\Carbon|null $capturado_en
 * @property \Illuminate\Support\Carbon $recibido_en
 * @property \Illuminate\Support\Carbon|null $purgado_en
 */
class CapturaDeCamara extends Model
{
    /** @use HasFactory<\Database\Factories\CapturaDeCamaraFactory> */
    use HasFactory;

    protected $table = 'capturas_de_camara';

    /** @var list<string> */
    protected $fillable = ['incidente_id', 'camara', 'canal', 'codigo_evento', 'ruta', 'sha256', 'bytes', 'capturado_en', 'recibido_en', 'purgado_en'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['capturado_en' => 'datetime', 'recibido_en' => 'datetime', 'purgado_en' => 'datetime'];
    }

    /** @return BelongsTo<Incidente, $this> */
    public function incidente(): BelongsTo
    {
        return $this->belongsTo(Incidente::class);
    }
}
```

Factory `CapturaDeCamaraFactory`: `incidente_id => Incidente::factory()`, `camara => 'CAM-PLAZA-01'`,
`canal => 1`, `codigo_evento => 'CrossRegionDetection'`, `ruta => 'capturas/'.Str::ulid().'.jpg'`,
`sha256 => hash('sha256', 'x')`, `bytes => 1024`, `capturado_en => now()`, `recibido_en => now()`.
`ProcedimientoFotoFactory` (si falta): `procedimiento_id => Procedimiento::factory()`,
`ruta => 'procedimientos/'.Str::ulid().'.jpg'`.

En `FotoDeTerreno`: `public const CARPETA_CAPTURAS = 'capturas';`, `public const CARPETA_DIFUMINADAS = 'difuminadas';`
y las dos en `CARPETAS`. **Ojo:** `FotoDeTerrenoCarpetasTest` recorre `CARPETAS` y exige que la
purga sepa de cada carpeta: en `PurgarRastroVehiculos` (el `match` de la línea ~179) agregar
`FotoDeTerreno::CARPETA_DIFUMINADAS => ProcedimientoFoto::where('ruta_difuminada', $archivo)->update(['ruta_difuminada' => null])`
y `FotoDeTerreno::CARPETA_CAPTURAS => CapturaDeCamara::where('ruta', $archivo)->update(['ruta' => null, 'purgado_en' => now()])`.
El plazo de las capturas es `config('despacho.capturas_dias')` (T10 lo agrega; acá dejar el de las
fotos, 30, y anotarlo).

**Step 4: el SQL para producción.** `docs/migraciones/2026-09-22-vision.sql.txt`: la salida de
`php artisan migrate --pretend` dentro del contenedor, con cabecera «Revisar antes de aplicar; no se
aplica solo».

**Step 5: VERDE, Pint, PHPStan** sobre los dos modelos, `FotoDeTerreno` y la purga.

**Contraprueba:** quitar `->nullable()` de `caras_difuminadas` → el primer test falla. Restaurar.

**Commit:**

```
git commit --only -- database/migrations/2026_09_22_100000_agregar_vision_a_fotos_y_capturas_de_camara.php app/Models/ProcedimientoFoto.php app/Models/CapturaDeCamara.php database/factories/CapturaDeCamaraFactory.php database/factories/ProcedimientoFotoFactory.php app/Services/Terreno/FotoDeTerreno.php app/Console/Commands/PurgarRastroVehiculos.php tests/Feature/EsquemaDeVisionTest.php docs/migraciones/2026-09-22-vision.sql.txt -m "Esquema de vision: sugerencia y confirmacion de patente aparte, copia difuminada junto a la foto, y capturas del NVR con registro de borrado

La patente leida y la confirmada son dos columnas porque el sistema nunca
escribe una patente en un expediente solo. La captura del NVR conserva su fila
al purgarse, como el audio, para que un borrado no parezca destruccion de
evidencia. Sin indice por patente: no se busca por patente en la v1."
```

---

### Task 6: El cliente `Vision`, sus excepciones y `VisionCheck`

**Modelo sugerido: Sonnet** (calca `Transcriptor` y `TranscriptorCheck` del audio, T7 y T11).

**Files:**

- Create: `app/Services/Vision/Vision.php`, `app/Services/Vision/LecturaDePatente.php`,
  `app/Services/Vision/FotoDifuminada.php`, `app/Services/Vision/VisionNoDisponible.php`,
  `app/Services/Vision/VisionRechazoLaImagen.php`
- Create: `app/Support/Salud/VisionCheck.php`
- Modify: `app/Providers/AppServiceProvider.php` (`Health::checks([...])`)
- Create: `tests/Feature/ClienteDeVisionTest.php`, `tests/Feature/VisionCheckTest.php`

**Step 1: tests en ROJO.** `tests/Feature/ClienteDeVisionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Services\Vision\Vision;
use App\Services\Vision\VisionNoDisponible;
use App\Services\Vision\VisionRechazoLaImagen;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

beforeEach(function () {
    config(['vision.url' => 'http://vision:8000', 'vision.token' => 'token-de-prueba']);
});

it('manda los bytes como multipart con el token y nunca una URL', function () {
    Http::fake(['vision:8000/patente' => Http::response(['patente' => 'ABCD12', 'confianza' => 0.93, 'modelo_detector' => 'd', 'modelo_ocr' => 'o', 'version' => '1.0.0', 'duracion_ms' => 120])]);

    $lectura = app(Vision::class)->leerPatente("\xff\xd8\xffbytes");

    expect($lectura->patente)->toBe('ABCD12')
        ->and($lectura->confianza)->toBe(0.93)
        ->and($lectura->modelo)->toBe('d+o');

    Http::assertSent(function (Request $peticion): bool {
        $cuerpo = (string) $peticion->body();

        return $peticion->url() === 'http://vision:8000/patente'
            && $peticion->hasHeader('Authorization', 'Bearer token-de-prueba')
            && str_contains($cuerpo, 'name="imagen"')
            && ! str_contains($cuerpo, 'name="url"')
            && ! str_contains($cuerpo, 'name="ruta"');
    });
});

it('una patente que no calza con el formato chileno llega como null aunque el servicio la mande', function () {
    Http::fake(['vision:8000/patente' => Http::response(['patente' => 'ABCD123', 'confianza' => 0.5, 'modelo_detector' => 'd', 'modelo_ocr' => 'o', 'version' => '1', 'duracion_ms' => 1])]);

    expect(app(Vision::class)->leerPatente('x')->patente)->toBeNull();
});

it('difuminar devuelve los bytes y cuántas caras', function () {
    Http::fake(['vision:8000/caras' => Http::response("\xff\xd8\xffjpeg", 200, ['Content-Type' => 'image/jpeg', 'X-Caras' => '2', 'X-Modelo' => 'yunet', 'X-Version' => '1.0.0'])]);

    $foto = app(Vision::class)->difuminarCaras('x');

    expect($foto->caras)->toBe(2)
        ->and($foto->jpeg)->toStartWith("\xff\xd8\xff")
        ->and($foto->modelo)->toBe('yunet');
});

it('sin token no manda nada', function () {
    config(['vision.token' => '']);
    Http::fake();

    expect(fn () => app(Vision::class)->leerPatente('x'))->toThrow(RuntimeException::class);

    Http::assertNothingSent();
});

it('500 y 429 son «no disponible» (se reintenta); 422 es «rechazó» (no se reintenta)', function () {
    Http::fake([
        'vision:8000/patente' => Http::sequence()->push([], 503)->push([], 429)->push([], 422),
    ]);
    $vision = app(Vision::class);

    expect(fn () => $vision->leerPatente('x'))->toThrow(VisionNoDisponible::class)
        ->and(fn () => $vision->leerPatente('x'))->toThrow(VisionNoDisponible::class)
        ->and(fn () => $vision->leerPatente('x'))->toThrow(VisionRechazoLaImagen::class);
});

it('salud devuelve el json o null si no contesta', function () {
    Http::fake(['vision:8000/salud' => Http::sequence()->push(['estado' => 'ok', 'modelos' => ['a'], 'version' => '1', 'cola' => 0])->push([], 500)]);
    $vision = app(Vision::class);

    expect($vision->salud())->toMatchArray(['estado' => 'ok'])
        ->and($vision->salud())->toBeNull();
});
```

`tests/Feature/VisionCheckTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Salud\VisionCheck;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;
use Spatie\Health\Enums\Status;

uses(RefreshDatabase::class);

beforeEach(fn () => config(['vision.url' => 'http://vision:8000', 'vision.token' => 't']));

it('con las dos features de foto apagadas no marca error aunque el servicio no exista', function () {
    Http::fake(['vision:8000/*' => Http::response([], 500)]);

    expect(VisionCheck::new()->run()->status)->toBe(Status::skipped());
});

it('encendida y el servicio responde: ok con los modelos', function () {
    Feature::activate('patente-por-foto');
    Http::fake(['vision:8000/salud' => Http::response(['estado' => 'ok', 'modelos' => ['a', 'b'], 'version' => '1', 'cola' => 0])]);

    $resultado = VisionCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->shortSummary)->toContain('2 modelos');
});

it('encendida y el servicio no contesta: falla y lo dice sin el host', function () {
    Feature::activate('difuminado-de-caras');
    Http::fake(['vision:8000/salud' => Http::response([], 503)]);

    $resultado = VisionCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->notificationMessage)->not->toContain('vision:8000');
});
```

**Step 2: valores de retorno.** `LecturaDePatente` y `FotoDifuminada` son `final readonly class` con
constructor promocionado: `LecturaDePatente(?string $patente, ?float $confianza, string $modelo, string $version, int $duracionMs)`;
`FotoDifuminada(string $jpeg, int $caras, string $modelo, string $version)`. Las dos excepciones
extienden `RuntimeException`.

**Step 3: el cliente.** `app/Services/Vision/Vision.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Vision;

use App\Support\Patente;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Http;
use RuntimeException;

/**
 * El cliente HTTP de `vision` (spec §4 y §5). Manda BYTES; nunca una URL ni
 * una ruta. La modalidad (nativa o remota) la decide `config('vision.url')`.
 * Sin estado: bajo Octane se resuelve una vez y sirve muchos jobs.
 */
final class Vision
{
    public function leerPatente(string $binario): LecturaDePatente
    {
        $respuesta = $this->enviar('/patente', $binario, []);

        /** @var array<string, mixed> $json */
        $json = (array) $respuesta->json();

        if (! isset($json['modelo_detector'], $json['modelo_ocr'], $json['version'])) {
            throw new VisionNoDisponible('vision contestó algo que no se entiende (sin modelos o versión).');
        }

        $patente = is_string($json['patente'] ?? null) ? Patente::normalizar($json['patente']) : null;

        return new LecturaDePatente(
            patente: $patente,
            confianza: isset($json['confianza']) ? (float) $json['confianza'] : null,
            modelo: $json['modelo_detector'].'+'.$json['modelo_ocr'],
            version: (string) $json['version'],
            duracionMs: (int) ($json['duracion_ms'] ?? 0),
        );
    }

    public function difuminarCaras(string $binario): FotoDifuminada
    {
        $respuesta = $this->enviar('/caras', $binario, ['intensidad' => (string) config('vision.intensidad_difuminado', 'normal')]);

        $jpeg = (string) $respuesta->body();

        if (! str_starts_with($jpeg, "\xff\xd8\xff") || $respuesta->header('X-Caras') === '') {
            throw new VisionNoDisponible('vision devolvió algo que no es un JPEG con su conteo de caras.');
        }

        return new FotoDifuminada(
            jpeg: $jpeg,
            caras: (int) $respuesta->header('X-Caras'),
            modelo: (string) $respuesta->header('X-Modelo'),
            version: (string) $respuesta->header('X-Version'),
        );
    }

    /** @return array<string, mixed>|null */
    public function salud(): ?array
    {
        try {
            $respuesta = $this->cliente()->timeout(5)->get('/salud');
        } catch (ConnectionException) {
            return null;
        }

        if (! $respuesta->successful()) {
            return null;
        }

        /** @var array<string, mixed> $json */
        $json = (array) $respuesta->json();

        return $json;
    }

    /** @param  array<string, string>  $campos */
    private function enviar(string $ruta, string $binario, array $campos): Response
    {
        try {
            $respuesta = $this->cliente()
                ->attach('imagen', $binario, 'foto.jpg', ['Content-Type' => 'image/jpeg'])
                ->post($ruta, $campos);
        } catch (ConnectionException $error) {
            throw new VisionNoDisponible('vision no contestó: '.$error->getMessage(), previous: $error);
        }

        if ($respuesta->serverError() || $respuesta->status() === 429) {
            throw new VisionNoDisponible("vision respondió {$respuesta->status()}.");
        }

        if (! $respuesta->successful()) {
            throw new VisionRechazoLaImagen("vision rechazó la imagen con {$respuesta->status()}.");
        }

        return $respuesta;
    }

    private function cliente(): PendingRequest
    {
        $token = (string) config('vision.token');

        if ($token === '') {
            throw new RuntimeException('VISION_TOKEN está vacío: no se envía una foto a un servicio sin autenticación.');
        }

        return Http::baseUrl((string) config('vision.url'))
            ->withToken($token)
            ->connectTimeout(5)
            ->timeout((int) config('vision.timeout', 30));
    }
}
```

**Step 4: `VisionCheck`** (calcar `TranscriptorCheck` del audio): `skipped()` con resumen «apagado»
si ni `patente-por-foto` ni `difuminado-de-caras` están activas; `ok()` con «N modelos, versión X»
si `salud()` devuelve `estado: ok`; `failed('vision no contesta o contesta mal. Las fotos se
aceptan igual y se procesan cuando vuelva.')` en cualquier otro caso, **sin el host en el mensaje**.
Registrarlo en `comprobacionesDeSalud()` después del check del transcriptor.

**Step 5: VERDE, Pint, PHPStan.**

**Contraprueba:** en `leerPatente`, quitar `Patente::normalizar` → el segundo test falla. Restaurar.
En `enviar`, tratar 429 como éxito → el test de secuencia falla. Restaurar.

**Commit:**

```
git commit --only -- app/Services/Vision app/Support/Salud/VisionCheck.php app/Providers/AppServiceProvider.php tests/Feature/ClienteDeVisionTest.php tests/Feature/VisionCheckTest.php -m "Cliente de vision con bytes y token, y su comprobacion de salud que no alarma cuando esta apagado

Calcado del transcriptor: nunca una URL en el cuerpo, sin token no se manda
nada, 5xx y 429 se reintentan y 4xx no. La patente vuelve a pasar por el
formato chileno en Laravel aunque el servicio ya la haya filtrado: dos lados,
un candado. El check salta con las features apagadas porque un servicio
apagado a proposito no es una falla."
```

---

### Task 7: El Job `ProcesarFotoDeTerreno`, el despacho en `adjuntarFoto()`, el evento `FotoProcesada` y la cola `vision`

**Modelo sugerido: Sonnet** (integra controlador, Job, evento y Horizon).

**Files:**

- Create: `app/Jobs/ProcesarFotoDeTerreno.php`
- Create: `app/Events/FotoProcesada.php`
- Modify: `app/Http/Controllers/Api/ProcedimientoController.php` (`adjuntarFoto()`)
- Modify: `config/horizon.php` (supervisor `vision`)
- Modify: `tests/Feature/HorizonConfiguradoTest.php`
- Create: `tests/Feature/ProcesarFotoDeTerrenoTest.php`

**Step 1: tests en ROJO.** `tests/Feature/ProcesarFotoDeTerrenoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Events\FotoProcesada;
use App\Jobs\ProcesarFotoDeTerreno;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Vision\Vision;
use App\Services\Vision\VisionNoDisponible;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('privado');
    config(['vision.url' => 'http://vision:8000', 'vision.token' => 't']);
    $this->seed(RolesSeeder::class);
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);
    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $operador);
    $this->procedimiento = Procedimiento::factory()->create(['ronda_id' => $this->turno->id, 'registrado_por_user_id' => $this->patrullero->id]);
    Sanctum::actingAs($this->patrullero, ['terreno']);
});

/** Un JPEG mínimo que pasa `FotoDeTerreno::decodificar()` (firma real; finfo lo reconoce). */
function fotoJpegDePrueba(): string
{
    return 'data:image/jpeg;base64,'.base64_encode("\xff\xd8\xff\xe0\x00\x10JFIF\x00\x01\x01\x00\x00\x01\x00\x01\x00\x00".str_repeat("\x00", 64)."\xff\xd9");
}

function fotoDeProcedimientoEnDisco(int $procedimientoId): ProcedimientoFoto
{
    Storage::disk('privado')->put('procedimientos/a.jpg', 'original');

    return ProcedimientoFoto::factory()->create(['procedimiento_id' => $procedimientoId, 'ruta' => 'procedimientos/a.jpg']);
}

it('con los dos interruptores apagados, adjuntar una foto no encola nada', function () {
    Queue::fake();

    $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos", ['foto' => fotoJpegDePrueba()])->assertCreated();

    Queue::assertNothingPushed();
});

it('con patente-por-foto encendida, adjuntar encola el Job en la cola vision', function () {
    Queue::fake();
    Feature::activate('patente-por-foto');

    $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos", ['foto' => fotoJpegDePrueba()])->assertCreated();

    Queue::assertPushedOn('vision', ProcesarFotoDeTerreno::class);
});

it('el Job lee la patente y la guarda como sugerencia, sin tocar la foto', function () {
    Event::fake([FotoProcesada::class]);
    Feature::activate('patente-por-foto');
    Http::fake(['vision:8000/patente' => Http::response(['patente' => 'BCJT45', 'confianza' => 0.91, 'modelo_detector' => 'd', 'modelo_ocr' => 'o', 'version' => '1', 'duracion_ms' => 90])]);
    $foto = fotoDeProcedimientoEnDisco($this->procedimiento->id);

    (new ProcesarFotoDeTerreno($foto->id))->handle(app(Vision::class));

    $foto->refresh();
    expect($foto->patente_leida)->toBe('BCJT45')
        ->and($foto->patente_confianza)->toBe(0.91)
        ->and($foto->patente_leida_en)->not->toBeNull()
        ->and($foto->ruta_difuminada)->toBeNull()
        ->and($foto->procesada_en)->not->toBeNull()
        ->and(Storage::disk('privado')->get('procedimientos/a.jpg'))->toBe('original');
    Event::assertDispatched(FotoProcesada::class, fn (FotoProcesada $evento): bool => $evento->broadcastWith() === ['procedimiento_id' => $this->procedimiento->id, 'foto_id' => $foto->id, 'tiene_patente' => true, 'caras' => null]);
});

it('con difuminado-de-caras encendida, el Job guarda una copia en difuminadas/ y deja el original', function () {
    Feature::activate('difuminado-de-caras');
    Http::fake(['vision:8000/caras' => Http::response("\xff\xd8\xffdifuminada", 200, ['Content-Type' => 'image/jpeg', 'X-Caras' => '3', 'X-Modelo' => 'yunet', 'X-Version' => '1'])]);
    $foto = fotoDeProcedimientoEnDisco($this->procedimiento->id);

    (new ProcesarFotoDeTerreno($foto->id))->handle(app(Vision::class));

    $foto->refresh();
    expect($foto->caras_difuminadas)->toBe(3)
        ->and($foto->ruta_difuminada)->toStartWith('difuminadas/')
        ->and(Storage::disk('privado')->get((string) $foto->ruta_difuminada))->toBe("\xff\xd8\xffdifuminada")
        ->and(Storage::disk('privado')->get('procedimientos/a.jpg'))->toBe('original')
        ->and($foto->patente_leida)->toBeNull();
});

it('si el servicio no está disponible el Job falla y se reintenta; la foto queda sin procesar', function () {
    Feature::activate('patente-por-foto');
    Http::fake(['vision:8000/patente' => Http::response([], 503)]);
    $foto = fotoDeProcedimientoEnDisco($this->procedimiento->id);

    expect(fn () => (new ProcesarFotoDeTerreno($foto->id))->handle(app(Vision::class)))->toThrow(VisionNoDisponible::class);

    expect($foto->refresh()->procesada_en)->toBeNull();
});

it('si el servicio rechaza la imagen, el Job termina sin reintentar y lo sella', function () {
    Feature::activate('patente-por-foto');
    Http::fake(['vision:8000/patente' => Http::response([], 422)]);
    $foto = fotoDeProcedimientoEnDisco($this->procedimiento->id);

    (new ProcesarFotoDeTerreno($foto->id))->handle(app(Vision::class));

    expect($foto->refresh()->procesada_en)->not->toBeNull()
        ->and($foto->patente_leida)->toBeNull();
});

it('el Job no hace nada si las features se apagaron entre el encolado y la ejecución', function () {
    Http::fake();
    $foto = fotoDeProcedimientoEnDisco($this->procedimiento->id);

    (new ProcesarFotoDeTerreno($foto->id))->handle(app(Vision::class));

    Http::assertNothingSent();
    expect($foto->refresh()->procesada_en)->toBeNull();
});
```

Si `fotoJpegDePrueba()` no pasa `finfo` en el primer test, tomar el data URI que ya usa el test
existente de `adjuntarFoto` (`grep -rn "data:image/jpeg" tests/Feature`) y anotarlo.

**Step 2: el evento.** `app/Events/FotoProcesada.php`, `ShouldBroadcast`, constructor
`(int $procedimientoId, int $fotoId, bool $tienePatente, ?int $caras, int $turnoId)`; canales
`new PrivateChannel('central')` y `new PrivateChannel("turno.{$this->turnoId}")` (el turno es
`ronda_id` del procedimiento); `broadcastAs(): 'foto.procesada'`; `broadcastWith()` con lista
CERRADA: `['procedimiento_id', 'foto_id', 'tiene_patente', 'caras']`. Sin patente, sin ruta: mismo
criterio que `AudioDeTerrenoRecibido`.

**Step 3: el Job.** `app/Jobs/ProcesarFotoDeTerreno.php`:

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Events\FotoProcesada;
use App\Models\ProcedimientoFoto;
use App\Services\Terreno\FotoDeTerreno;
use App\Services\Vision\Vision;
use App\Services\Vision\VisionRechazoLaImagen;
use App\Support\AvisoEnVivo;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Laravel\Pennant\Feature;

/**
 * Patente y caras de una foto de procedimiento (spec §3.3).
 *
 * Lee la foto del disco privado y, por cada interruptor encendido EN EL
 * MOMENTO DE CORRER (no de encolar), llama a `vision`. La foto ya está
 * aceptada: si el servicio no está, se reintenta; si rechaza la imagen, se
 * sella como procesada sin resultado y no se insiste.
 */
class ProcesarFotoDeTerreno implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;

    public int $timeout = 90;

    public function __construct(public readonly int $fotoId) {}

    /** @return list<int> */
    public function backoff(): array
    {
        return [60, 300, 900];
    }

    public function handle(Vision $vision): void
    {
        $leerPatente = Feature::active('patente-por-foto');
        $difuminar = Feature::active('difuminado-de-caras');

        if (! $leerPatente && ! $difuminar) {
            return;
        }

        $foto = ProcedimientoFoto::query()->with('procedimiento')->find($this->fotoId);

        if ($foto === null) {
            return;
        }

        $binario = Storage::disk('privado')->get($foto->ruta);

        if ($binario === null) {
            Log::warning('La foto a procesar ya no está en el disco privado.', ['foto_id' => $foto->id]);

            return;
        }

        $cambios = ['procesada_en' => now()];
        $tienePatente = false;
        $caras = null;

        try {
            if ($leerPatente) {
                $lectura = $vision->leerPatente($binario);
                $cambios['patente_leida'] = $lectura->patente;
                $cambios['patente_confianza'] = $lectura->confianza;
                $cambios['patente_leida_en'] = now();
                $tienePatente = $lectura->patente !== null;
            }

            if ($difuminar) {
                $difuminada = $vision->difuminarCaras($binario);
                $ruta = FotoDeTerreno::CARPETA_DIFUMINADAS.'/'.Str::ulid()->toString().'.jpg';
                Storage::disk('privado')->put($ruta, $difuminada->jpeg);
                $cambios['ruta_difuminada'] = $ruta;
                $cambios['caras_difuminadas'] = $difuminada->caras;
                $caras = $difuminada->caras;
            }
        } catch (VisionRechazoLaImagen $error) {
            // Una imagen que el servicio no entiende no mejora reintentando.
            Log::info('vision rechazó una foto de procedimiento.', ['foto_id' => $foto->id, 'motivo' => $error->getMessage()]);
        }
        // VisionNoDisponible sube: el Job se reintenta con backoff.

        $foto->update($cambios);

        AvisoEnVivo::intentar(
            fn () => FotoProcesada::dispatch($foto->procedimiento_id, $foto->id, $tienePatente, $caras, (int) $foto->procedimiento?->ronda_id),
            "foto {$foto->id} procesada",
        );
    }
}
```

**Step 4: el despacho.** En `ProcedimientoController::adjuntarFoto()`, cambiar
`$procedimiento->fotos()->create([...]);` por `$foto = $procedimiento->fotos()->create([...]);` y después:

```php
        // Visión por foto (Fase 4.9): solo si alguna pieza está encendida. La
        // respuesta al teléfono no espera al servicio: la foto ya está aceptada.
        if (Feature::active('patente-por-foto') || Feature::active('difuminado-de-caras')) {
            ProcesarFotoDeTerreno::dispatch($foto->id)->onQueue('vision');
        }
```

**Step 5: Horizon.** En `config/horizon.php`, junto a los supervisores del transcriptor (T7 del
audio), un supervisor `vision` con `queue => ['vision']`, `minProcesses/maxProcesses => 1`,
`memory => 128`, `tries => 3`, `timeout => 90`, `nice => 5`. En `HorizonConfiguradoTest`, agregar
`vision` a la lista de colas que el plan efectivo supervisa (y comprobar que la suma de
`maxProcesses` sigue cabiendo en el `mem_limit` del contenedor `worker`).

**Step 6: VERDE, Pint, PHPStan.**

**Contraprueba:** en el Job, quitar el `if (! $leerPatente && ! $difuminar) return;` → el último
test falla. Restaurar. En el controlador, quitar la condición de `Feature::active` → el primer test
falla. Restaurar.

**Commit:**

```
git commit --only -- app/Jobs/ProcesarFotoDeTerreno.php app/Events/FotoProcesada.php app/Http/Controllers/Api/ProcedimientoController.php config/horizon.php tests/Feature/HorizonConfiguradoTest.php tests/Feature/ProcesarFotoDeTerrenoTest.php -m "Procesar cada foto de procedimiento en cola: patente como sugerencia y copia difuminada, solo con el interruptor encendido

La foto se acepta igual con el servicio caido: el Job corre despues, en su
propia cola con un proceso, y decide por los interruptores en el momento de
correr, no de encolar, para que apagar una pieza corte tambien lo que ya
estaba en cola. El original nunca se toca: la copia difuminada va aparte y el
evento en vivo lleva ids y conteos, nunca la patente ni la imagen."
```

---

### Task 8: Servir la copia difuminada por defecto y el original con permiso y motivo

**Modelo sugerido: Sonnet** (toca el controlador de fotos, permisos en tres sitios y una policy chica).

**Files:**

- Modify: `app/Support/Permisos.php` (`VER_FOTO_ORIGINAL = 'ver_foto_original'`)
- Modify: `config/filament-shield.php` (`custom_permissions`)
- Modify: `database/seeders/RolesSeeder.php` (supervisor y jefatura ven el original; el operador no)
- Modify: `app/Http/Controllers/FotoPrivadaController.php`
- Modify: `routes/web.php` (ruta `fotos.original`)
- Create: `tests/Feature/FotoDifuminadaYOriginalTest.php`

**Step 1: test en ROJO.** `tests/Feature/FotoDifuminadaYOriginalTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\ProcedimientoFoto;
use App\Models\User;
use App\Support\Permisos;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('privado');
    $this->seed(RolesSeeder::class);
    Storage::disk('privado')->put('procedimientos/a.jpg', 'ORIGINAL');
    Storage::disk('privado')->put('difuminadas/b.jpg', 'DIFUMINADA');
    $this->foto = ProcedimientoFoto::factory()->create(['ruta' => 'procedimientos/a.jpg', 'ruta_difuminada' => 'difuminadas/b.jpg', 'caras_difuminadas' => 2]);
});

function usuarioDeFotosCon(string $rol): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    return $usuario;
}

it('el permiso ver_foto_original está declarado y lo tienen supervisor y jefatura, no el operador', function () {
    expect(Permisos::todos())->toContain('ver_foto_original')
        ->and(usuarioDeFotosCon(Roles::SUPERVISOR)->can('ver_foto_original'))->toBeTrue()
        ->and(usuarioDeFotosCon(Roles::JEFATURA)->can('ver_foto_original'))->toBeTrue()
        ->and(usuarioDeFotosCon(Roles::OPERADOR)->can('ver_foto_original'))->toBeFalse();
});

/*
 * Pedir la ruta del ORIGINAL por la ruta normal devuelve la difuminada: el
 * operador nunca ve las caras ajenas aunque conozca la ruta.
 */
it('la ruta normal de una foto con copia difuminada sirve la copia', function () {
    $this->actingAs(usuarioDeFotosCon(Roles::OPERADOR))
        ->get(route('fotos.ver', ['ruta' => 'procedimientos/a.jpg']))
        ->assertOk()
        ->assertStreamedContent('DIFUMINADA');
});

it('una foto sin copia difuminada se sirve tal cual', function () {
    $this->foto->update(['ruta_difuminada' => null, 'caras_difuminadas' => null]);

    $this->actingAs(usuarioDeFotosCon(Roles::OPERADOR))
        ->get(route('fotos.ver', ['ruta' => 'procedimientos/a.jpg']))
        ->assertOk()
        ->assertStreamedContent('ORIGINAL');
});

it('el original exige el permiso y un motivo, y queda en la bitácora', function () {
    $this->actingAs(usuarioDeFotosCon(Roles::OPERADOR))
        ->get(route('fotos.original', ['foto' => $this->foto->id, 'motivo' => 'Sumario 12']))
        ->assertForbidden();

    $this->actingAs(usuarioDeFotosCon(Roles::SUPERVISOR))
        ->get(route('fotos.original', ['foto' => $this->foto->id]))
        ->assertStatus(422);

    $this->actingAs(usuarioDeFotosCon(Roles::SUPERVISOR))
        ->get(route('fotos.original', ['foto' => $this->foto->id, 'motivo' => 'Sumario 12']))
        ->assertOk()
        ->assertStreamedContent('ORIGINAL');

    $registro = Activity::query()->where('log_name', 'fotos')->latest('id')->first();

    expect($registro?->description)->toBe('vio el original de una foto con caras difuminadas')
        ->and($registro?->properties['motivo'])->toBe('Sumario 12')
        ->and($registro?->properties)->not->toHaveKey('ip');
});

it('la carpeta difuminadas/ no se sirve por la ruta normal: se llega solo por la foto', function () {
    $this->actingAs(usuarioDeFotosCon(Roles::OPERADOR))
        ->get(route('fotos.ver', ['ruta' => 'difuminadas/b.jpg']))
        ->assertNotFound();
});
```

**Step 2: permisos.** En `Permisos`: constante `VER_FOTO_ORIGINAL = 'ver_foto_original'` y en
`todos()`. En `filament-shield.custom_permissions`: `'ver_foto_original'`. En `RolesSeeder`:
`$verOriginal = [Permisos::VER_FOTO_ORIGINAL];` y `...$verOriginal` en supervisor y jefatura.
`PermisosPersonalizadosDeclaradosTest` y `PoliciesCubrenTodoTest` tienen que seguir en verde.

**Step 3: el controlador.** En `FotoPrivadaController::__invoke()`, después de la lista blanca y
antes de `$disco->exists($ruta)`:

```php
        // La carpeta de copias difuminadas no se pide por ruta: se llega por
        // la foto. Pedirla directo es un intento de saltarse la regla de abajo.
        if ($carpeta === FotoDeTerreno::CARPETA_DIFUMINADAS) {
            abort(Response::HTTP_NOT_FOUND);
        }

        // Fase 4.9: si la foto tiene copia con las caras ajenas difuminadas, es
        // la copia lo que se muestra por defecto (spec §3.4). El original queda
        // detrás de `fotos.original`, con permiso y motivo.
        $copia = ProcedimientoFoto::query()->where('ruta', $ruta)->whereNotNull('ruta_difuminada')->value('ruta_difuminada');

        if (is_string($copia) && $disco->exists($copia)) {
            $ruta = $copia;
        }
```

y un método nuevo:

```php
    /**
     * El original de una foto con caras difuminadas: permiso propio, motivo
     * obligatorio y registro, como la descarga de audio. Un enlace sin motivo
     * es un 422 seco: lo arma el panel, no hay formulario al que volver.
     */
    public function original(Request $request, ProcedimientoFoto $foto): Response|StreamedResponse
    {
        abort_unless($request->user()?->can(Permisos::VER_FOTO_ORIGINAL) === true, Response::HTTP_FORBIDDEN);

        $validador = Validator::make($request->query(), ['motivo' => ['required', 'string', 'max:255']]);
        abort_if($validador->fails(), Response::HTTP_UNPROCESSABLE_ENTITY, 'Ver el original exige un motivo.');

        $disco = Storage::disk('privado');

        if (! $disco->exists($foto->ruta)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        activity('fotos')
            ->causedBy($request->user())
            ->performedOn($foto)
            ->withProperties([
                'motivo' => (string) $validador->validated()['motivo'],
                'ip_hash' => hash_hmac('sha256', (string) $request->ip(), (string) config('app.key')),
            ])
            ->log('vio el original de una foto con caras difuminadas');

        return $disco->response($foto->ruta, null, [
            'Cache-Control' => 'private, no-store, max-age=0',
            'X-Content-Type-Options' => 'nosniff',
        ]);
    }
```

Ruta en `routes/web.php`, junto a `fotos.ver`, con los mismos middleware (`auth`, `mfa`):
`Route::get('/fotos-originales/{foto}', [FotoPrivadaController::class, 'original'])->name('fotos.original');`

**Step 4: VERDE, Pint, PHPStan.**

**Contraprueba:** quitar la sustitución por `$copia` → el segundo test falla. Quitar
`abort_unless(... VER_FOTO_ORIGINAL ...)` → el cuarto falla. Restaurar.

**Commit:**

```
git commit --only -- app/Support/Permisos.php config/filament-shield.php database/seeders/RolesSeeder.php app/Http/Controllers/FotoPrivadaController.php routes/web.php tests/Feature/FotoDifuminadaYOriginalTest.php -m "Servir por defecto la copia con caras difuminadas y el original solo con permiso, motivo y registro

Los vecinos que pasaban por atras no son parte del hecho: la copia es lo que
ve el operador aunque conozca la ruta. El original sigue existiendo para un
sumario o la Fiscalia, detras de un permiso propio y un motivo que queda en
la bitacora con la IP en HMAC, la misma linea de custodia que el audio."
```

---

### Task 9: La sugerencia de patente en la API de terreno: leerla y aceptarla o corregirla

**Modelo sugerido: Sonnet** (API + `tipos.ts` con su candado de contrato).

**Files:**

- Modify: `app/Http/Controllers/Api/ProcedimientoController.php` (`comoArray()`, `confirmarPatente()`)
- Modify: `routes/api.php`
- Modify: `resources/app-terreno/tipos.ts` (`PatenteSugerida`, `Procedimiento.patentes`)
- Modify: `tests/Feature/ContratoDeTiposDeTerrenoTest.php` (si compara `Procedimiento`: agregar `patentes`)
- Create: `tests/Feature/PatenteSugeridaTest.php`

**Step 1: test en ROJO.** `tests/Feature/PatenteSugeridaTest.php` (mismo `beforeEach` de
`ProcesarFotoDeTerrenoTest`: seed, turno, procedimiento del turno, `Sanctum::actingAs`):

```php
it('el procedimiento lista sus fotos con la patente leída, la confianza y si fue confirmada', function () {
    $foto = ProcedimientoFoto::factory()->create(['procedimiento_id' => $this->procedimiento->id, 'patente_leida' => 'BCJT45', 'patente_confianza' => 0.62, 'patente_leida_en' => now()]);

    $respuesta = $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/pasos/{$this->pasoCualquiera()->id}", ['cumplido' => true])->assertOk();

    expect($respuesta->json('procedimiento.patentes'))->toBe([[
        'foto_id' => $foto->id,
        'leida' => 'BCJT45',
        'confianza' => 0.62,
        'confianza_baja' => true,
        'confirmada' => null,
    ]]);
});

it('aceptar la sugerencia la copia a confirmada con quién la aceptó', function () {
    $foto = ProcedimientoFoto::factory()->create(['procedimiento_id' => $this->procedimiento->id, 'patente_leida' => 'BCJT45', 'patente_confianza' => 0.9]);

    $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos/{$foto->id}/patente", ['patente' => 'BCJT45'])->assertOk();

    $foto->refresh();
    expect($foto->patente_confirmada)->toBe('BCJT45')
        ->and($foto->patente_aceptada_por_user_id)->toBe($this->patrullero->id);
});

it('corregirla a mano normaliza y exige formato chileno', function () {
    $foto = ProcedimientoFoto::factory()->create(['procedimiento_id' => $this->procedimiento->id, 'patente_leida' => 'BCJT45']);

    $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos/{$foto->id}/patente", ['patente' => 'bcjt-46'])->assertOk();
    expect($foto->refresh()->patente_confirmada)->toBe('BCJT46');

    $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos/{$foto->id}/patente", ['patente' => 'BCJT4'])->assertStatus(422);
});

it('una foto de otro procedimiento da 403, y un procedimiento de otro turno también', function () {
    $ajena = ProcedimientoFoto::factory()->create();

    $this->postJson("/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos/{$ajena->id}/patente", ['patente' => 'BCJT45'])->assertForbidden();
});
```

Si el `beforeEach` heredado no tiene un paso, usar cualquier endpoint que devuelva
`['procedimiento' => comoArray(...)]` (por ejemplo `derivar`) y anotarlo: lo que se mide es la clave
`patentes`, no el paso.

**Step 2: `comoArray()`.** Agregar `'patentes' => $procedimiento->fotos->filter(fn (ProcedimientoFoto $f): bool => $f->patente_leida !== null || $f->patente_confirmada !== null)->map(fn (ProcedimientoFoto $f): array => ['foto_id' => $f->id, 'leida' => $f->patente_leida, 'confianza' => $f->patente_confianza, 'confianza_baja' => $f->patente_confianza !== null && $f->patente_confianza < (float) config('vision.confianza_minima'), 'confirmada' => $f->patente_confirmada])->values()->all(),`
(dejar `'fotos' => count` como está: el contrato existente no cambia).

**Step 3: el endpoint.**

```php
    /**
     * Aceptar o corregir la patente sugerida por la foto (spec §3.4). Es la
     * única forma en que una patente entra al expediente: una persona la mira.
     */
    public function confirmarPatente(Request $request, Procedimiento $procedimiento, ProcedimientoFoto $foto): JsonResponse
    {
        $this->autorizar($request, $procedimiento);
        abort_unless($foto->procedimiento_id === $procedimiento->id, Response::HTTP_FORBIDDEN);

        $datos = $request->validate(['patente' => ['required', 'string', 'max:12']]);
        $patente = Patente::normalizar($datos['patente']);

        if ($patente === null) {
            throw ValidationException::withMessages(['patente' => 'La patente no tiene un formato chileno (BBBB00 o BB0000).']);
        }

        $foto->update(['patente_confirmada' => $patente, 'patente_aceptada_por_user_id' => $this->autor($request)->id]);

        return response()->json(['procedimiento' => $this->comoArray($procedimiento->refresh())]);
    }
```

(`$this->autorizar()` es el método privado que ya usan `adjuntarFoto()` y los demás: usar su nombre
real.) Ruta: `Route::post('/procedimientos/{procedimiento}/fotos/{foto}/patente', [ProcedimientoController::class, 'confirmarPatente'])->name('procedimientos.patente');`
dentro del mismo grupo que `procedimientos.foto`.

**Step 4: `tipos.ts`.**

```ts
/** La patente leída de una foto, como SUGERENCIA (Fase 4.9). `confirmada` la escribe una persona. */
export interface PatenteSugerida {
    foto_id: number;
    leida: string | null;
    confianza: number | null;
    confianza_baja: boolean;
    confirmada: string | null;
}
```

y `patentes: PatenteSugerida[];` en `Procedimiento`. Si `ContratoDeTiposDeTerrenoTest` compara las
claves de `Procedimiento`, agregar `patentes` a su lista esperada; si no lo hace, dejar una nota.

**Step 5: VERDE, Pint, PHPStan, `npx tsc --noEmit`.**

**Contraprueba:** quitar `Patente::normalizar` del endpoint → el tercer test falla. Restaurar.

**Commit:**

```
git commit --only -- app/Http/Controllers/Api/ProcedimientoController.php routes/api.php resources/app-terreno/tipos.ts tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/PatenteSugeridaTest.php -m "Exponer la patente leida como sugerencia y dejar que solo una persona la confirme o corrija

La lectura automatica nunca entra sola al expediente: la app la muestra con su
confianza, y el patrullero acepta o corrige, con formato chileno exigido en
el servidor. Queda quien la confirmo, porque una patente equivocada en un
parte es un problema para alguien real."
```

---

### Task 10: El canal de cámaras ampliado: captura, código de evento, dedup por código, throttle y purga

**Modelo sugerido: Sonnet** (amplía un controlador con auditoría previa; la retención tiene dos plazos).

**Files:**

- Modify: `app/Http/Controllers/Api/CamaraController.php`
- Modify: `config/despacho.php` (`camaras_dedup_minutos`, `capturas_dias`)
- Modify: `app/Providers/AppServiceProvider.php` (`RateLimiter::for('camaras', …)`)
- Modify: `routes/api.php` (`throttle:camaras` en la ruta)
- Modify: `app/Console/Commands/PurgarRastroVehiculos.php` (`purgarCapturas()`)
- Modify: `tests/Feature/CamaraIncidenteTest.php` (los casos existentes siguen tal cual)
- Create: `tests/Feature/EventosDeCamaraTest.php`

**Step 1: test en ROJO.** `tests/Feature/EventosDeCamaraTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Models\CapturaDeCamara;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

const TOKEN_DE_CAMARAS = 'un-token-largo-de-camaras-1234567890';

beforeEach(function () {
    Storage::fake('privado');
    config(['despacho.camaras_token' => TOKEN_DE_CAMARAS]);
    TipoIncidente::factory()->create(['codigo' => 'camara']);
});

function eventoDelNvr(array $extra = []): array
{
    return [
        'camara' => 'CAM-PLAZA-01',
        'descripcion' => 'Intrusión en zona vigilada',
        'latitud' => -34.0672,
        'longitud' => -70.7271,
        'codigo_evento' => 'CrossRegionDetection',
        'canal' => 3,
        'capturado_en' => '2026-09-22T23:14:00-03:00',
        'captura' => 'data:image/jpeg;base64,'.base64_encode("\xff\xd8\xff\xe0\x00\x10JFIF\x00\x01\x01\x00\x00\x01\x00\x01\x00\x00".str_repeat("\x00", 64)."\xff\xd9"),
        ...$extra,
    ];
}

it('con eventos-de-camaras apagada, el canal funciona como antes y la captura se ignora', function () {
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();

    expect(Incidente::count())->toBe(1)
        ->and(CapturaDeCamara::count())->toBe(0)
        ->and(Storage::disk('privado')->allFiles())->toBe([]);
});

it('encendida, guarda la captura en capturas/ colgada del incidente, con código y canal', function () {
    Feature::activate('eventos-de-camaras');

    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();

    $captura = CapturaDeCamara::sole();
    expect($captura->incidente->estado)->toBe(EstadoIncidente::SinConfirmar)
        ->and($captura->camara)->toBe('CAM-PLAZA-01')
        ->and($captura->codigo_evento)->toBe('CrossRegionDetection')
        ->and($captura->canal)->toBe(3)
        ->and($captura->ruta)->toStartWith('capturas/')
        ->and(Storage::disk('privado')->exists((string) $captura->ruta))->toBeTrue()
        ->and($captura->capturado_en?->toIso8601String())->toBe('2026-09-22T23:14:00-03:00');
});

it('la dedup es por cámara Y código: dos códigos distintos en la misma cámara son dos avisos', function () {
    Feature::activate('eventos-de-camaras');

    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(['codigo_evento' => 'CrossLineDetection']), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertOk();

    expect(Incidente::count())->toBe(2);
});

it('un duplicado dentro de la ventana agrega su captura al incidente que ya existe', function () {
    Feature::activate('eventos-de-camaras');

    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertOk();

    expect(CapturaDeCamara::count())->toBe(2)
        ->and(CapturaDeCamara::query()->distinct('incidente_id')->count('incidente_id'))->toBe(1);
});

it('la ventana de dedup depende del código', function () {
    Feature::activate('eventos-de-camaras');
    config(['despacho.camaras_dedup_minutos' => ['CrossRegionDetection' => 1, 'por_defecto' => 10]]);

    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();
    $this->travel(2)->minutes();
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertCreated();

    expect(Incidente::count())->toBe(2);
});

it('rechaza una captura que no es imagen, un código raro o una captura de más de 2 MiB', function () {
    Feature::activate('eventos-de-camaras');

    $this->postJson('/api/camaras/incidentes', eventoDelNvr(['captura' => 'data:image/svg+xml;base64,'.base64_encode('<svg/>')]), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertStatus(422);
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(['codigo_evento' => "Cross'Line"]), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertStatus(422);
    $this->postJson('/api/camaras/incidentes', eventoDelNvr(['captura' => 'data:image/jpeg;base64,'.base64_encode("\xff\xd8\xff".str_repeat('a', 2 * 1024 * 1024 + 10))]), ['X-Camara-Token' => TOKEN_DE_CAMARAS])->assertStatus(422);

    expect(Incidente::count())->toBe(0);
});

it('la ruta lleva el limitador camaras', function () {
    $ruta = app('router')->getRoutes()->getByName('api.camaras.incidentes');

    expect($ruta?->gatherMiddleware())->toContain('throttle:camaras');
});
```

Y en `tests/Feature/PurgaDeAudioTest.php` **no** se toca; se crea el caso de purga en el mismo
`EventosDeCamaraTest.php`:

```php
it('la purga borra las capturas de avisos descartados a los 7 días y conserva la fila', function () {
    Feature::activate('eventos-de-camaras');
    config(['despacho.capturas_dias' => ['descartada' => 7, 'confirmada' => 180]]);
    $descartado = Incidente::factory()->create(['estado' => EstadoIncidente::Cancelado]);
    $confirmado = Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente]);
    foreach ([$descartado, $confirmado] as $incidente) {
        Storage::disk('privado')->put("capturas/{$incidente->id}.jpg", 'x');
        CapturaDeCamara::factory()->create(['incidente_id' => $incidente->id, 'ruta' => "capturas/{$incidente->id}.jpg", 'recibido_en' => now()->subDays(8)]);
        touch(Storage::disk('privado')->path("capturas/{$incidente->id}.jpg"), now()->subDays(8)->getTimestamp());
    }

    $this->artisan('despacho:purgar-rastro')->assertSuccessful();

    expect(Storage::disk('privado')->exists("capturas/{$descartado->id}.jpg"))->toBeFalse()
        ->and(Storage::disk('privado')->exists("capturas/{$confirmado->id}.jpg"))->toBeTrue()
        ->and(CapturaDeCamara::where('incidente_id', $descartado->id)->sole()->purgado_en)->not->toBeNull()
        ->and(CapturaDeCamara::count())->toBe(2);
});
```

El nombre real del comando y el case del enum para «descartado» se leen del repo
(`grep -n "signature" app/Console/Commands/PurgarRastroVehiculos.php`; `grep -n "case" app/Enums/EstadoIncidente.php`):
si «descartar aviso» deja el incidente en otro estado que `Cancelado`, usar ese y anotarlo.

**Step 2: configuración.** En `config/despacho.php`, junto a `camaras_token`:

```php
    /*
     * Ventana de deduplicación del canal de cámaras, en minutos y POR CÓDIGO
     * de evento del NVR (spec §3.4): una aglomeración se repite cada 30 s; un
     * vehículo detenido, cada 5 min. `por_defecto` cubre los códigos sin fila.
     */
    'camaras_dedup_minutos' => [
        'por_defecto' => 10,
        'CrossRegionDetection' => 5,
        'CrossLineDetection' => 5,
        'WanderDetection' => 15,
        'ParkingDetection' => 30,
        'RioterDetection' => 10,
        'SmartMotionHuman' => 10,
        'SmartMotionVehicle' => 10,
    ],

    /*
     * Retención de las capturas del NVR (spec §2, D-4): un aviso descartado no
     * es un hecho, así que su captura dura poco; una confirmada sigue al
     * incidente. Plazos DEFAULT hasta que Jurídica se pronuncie.
     */
    'capturas_dias' => [
        'descartada' => (int) env('CAPTURAS_DESCARTADAS_DIAS', 7),
        'confirmada' => (int) env('CAPTURAS_CONFIRMADAS_DIAS', 180),
    ],
```

`.env.example`: `printf '\nCAPTURAS_DESCARTADAS_DIAS=7\nCAPTURAS_CONFIRMADAS_DIAS=180\n' >> .env.example`.

**Step 3: el limitador.** En `AppServiceProvider`, junto a los demás:
`RateLimiter::for('camaras', fn (Request $request): Limit => Limit::perMinute(120)->by($request->ip()));`
y en `routes/api.php` agregar `->middleware('throttle:camaras')` a la ruta `api.camaras.incidentes`
(si ya lleva `throttle:lectura-publica`, reemplazarlo: 60/min por IP se queda corto con 40 cámaras).

**Step 4: el controlador.** En `CamaraController::__invoke()`:

- A la validación, agregar (todos `nullable`, para no romper el contrato viejo):
  `'codigo_evento' => ['nullable', 'string', 'max:40', 'regex:/^[A-Za-z]+$/']`,
  `'canal' => ['nullable', 'integer', 'min:1', 'max:512']`,
  `'capturado_en' => ['nullable', 'date']`,
  `'captura' => ['nullable', 'string', 'max:'.(2 * 1024 * 1024 / 3 * 4 + 100)]`.
- `$conEventos = Feature::active('eventos-de-camaras');` y `$codigo = $conEventos ? ($datos['codigo_evento'] ?? 'por_defecto') : null;`.
- La dedup: si `$conEventos`, la ventana es `config("despacho.camaras_dedup_minutos.{$codigo}", config('despacho.camaras_dedup_minutos.por_defecto'))`
  y el `where('descripcion', 'like', "[{$prefijo}]%")` se complementa con `->whereHas('capturas', fn ($q) => $q->where('codigo_evento', $codigo))`
  cuando hay código (relación `capturas()` HasMany en `Incidente`). Si no, se mantiene la ventana de
  10 minutos y el LIKE tal cual.
- Si `$conEventos` y llega `captura`: decodificar con `FotoDeTerreno::decodificar()` (lanza
  `InvalidArgumentException` → `ValidationException` en `captura`), rechazar si `strlen($binario) > 2 * 1024 * 1024`
  (422), y **después** de crear o encontrar el incidente: `FotoDeTerreno::escribir($binario, FotoDeTerreno::CARPETA_CAPTURAS)`
  y `$incidente->capturas()->create([... 'sha256' => hash('sha256', $binario), 'bytes' => strlen($binario), 'capturado_en' => $datos['capturado_en'] ?? null, 'recibido_en' => now()])`.
  En el duplicado (respuesta 200) también se guarda la captura: es otra imagen del mismo aviso.
- La descripción: si hay código, `"[{$datos['camara']}] {$datos['descripcion']} ({$codigo})"`.
- El evento `IncidenteCreado` y todo lo demás no cambian.

**Step 5: la purga.** En `PurgarRastroVehiculos`, método `purgarCapturas()` calcado de
`purgarAudios()` (T10 del audio): recorre `capturas/`, lee la fecha del archivo, y el plazo es
`capturas_dias.descartada` si el incidente de la fila está en el estado de descarte y
`capturas_dias.confirmada` en cualquier otro; `ruta => null, purgado_en => now()` en la fila.
Llamarlo desde `handle()` y sumar su cuenta al mensaje.

**Step 6: VERDE (incluido `CamaraIncidenteTest` sin cambios), Pint, PHPStan.**

**Contraprueba:** en la dedup, ignorar el código → el test «por cámara Y código» falla. Restaurar.
Quitar el tope de 2 MiB → el test de rechazos falla. Restaurar.

**Commit:**

```
git commit --only -- app/Http/Controllers/Api/CamaraController.php app/Models/Incidente.php config/despacho.php app/Providers/AppServiceProvider.php routes/api.php app/Console/Commands/PurgarRastroVehiculos.php tests/Feature/EventosDeCamaraTest.php .env.example -m "Ampliar el canal de camaras con la captura del momento, el codigo del evento y una dedup por codigo, todo tras el interruptor

Apagado, el canal responde exactamente como antes. Encendido, cada aviso del
NVR trae su imagen (2 MiB, firmada por bytes), la ventana de repeticion se
ajusta por tipo de evento porque una aglomeracion no se repite como un auto
detenido, y las capturas de avisos descartados se purgan a los 7 dias con la
fila como registro de borrado."
```

---

### Task 11: El puente de cámaras en `dahua-bridge`: sección `cameras:`, `CameraStream` y el envío al CAD

**Modelo sugerido: Sonnet** (extiende un repo Python vivo con hilos y checkpoint; calca `EventStream`).

**Repo:** `/home/cesar/Dev/dahua-bridge` (Municipalidad de Graneros). Rama nueva `feat/camaras-al-cad`
desde `develop`. **No** tocar `control-acceso-graneros`. El CAD y el control de acceso son dos
sistemas: el puente de cámaras tiene **su propio token y su propia URL** (spec §3.2 y §7).

**Files:**

- Modify: `dahua_bridge/config.py` (`Camera`, `CamarasSettings`, `load_camaras_settings`)
- Create: `dahua_bridge/camaras.py` (`CameraStream`, `iniciar_streams_de_camaras`, `EnvioAlCad`)
- Modify: `dahua_bridge/bridge.py` (`run_loop`: arrancar los streams de cámaras junto a los de acceso)
- Modify: `config.example.yml` (sección `cameras:` comentada)
- Modify: `README.md` (sección «Cámaras: eventos del NVR al CAD»)
- Create: `tests/test_camaras.py`

**Step 1: tests en ROJO.** `tests/test_camaras.py`:

```python
"""Eventos del NVR al CAD: solo los códigos configurados, con captura, deduplicados y sin credenciales en el log."""
from __future__ import annotations

import base64
import threading

from dahua_bridge import camaras
from dahua_bridge.camaras import CameraStream, EnvioAlCad, _linea_a_evento
from dahua_bridge.config import Camera, CamarasSettings, load_camaras_settings

LINEA_INICIO = b'Code=CrossRegionDetection;action=Start;index=3;data={"Name":"Plaza","EventSeq":12}'
LINEA_FIN = b'Code=CrossRegionDetection;action=Stop;index=3;data={"Name":"Plaza","EventSeq":12}'
LINEA_MOVIMIENTO = b'Code=VideoMotion;action=Start;index=3'
JPEG = b"\xff\xd8\xff\xe0" + b"\x00" * 32 + b"\xff\xd9"


def _camara() -> Camera:
    return Camera(camara_id="CAM-PLAZA-01", nombre="Plaza", nvr="http://192.168.1.50", canal=3,
                  username="admin", password="x", latitud=-34.0672, longitud=-70.7271,
                  codigos=["CrossRegionDetection", "WanderDetection"])


def _ajustes(tmp_path) -> CamarasSettings:
    return CamarasSettings(cad_url="https://cad/api/camaras/incidentes", cad_token="tok-cad",
                           db_path=str(tmp_path / "camaras.sqlite3"), segundos_entre_capturas=20, cameras=[_camara()])


def test_solo_los_codigos_configurados_y_solo_el_inicio():
    assert _linea_a_evento(LINEA_INICIO, _camara()) == {"codigo": "CrossRegionDetection", "canal": 3}
    assert _linea_a_evento(LINEA_FIN, _camara()) is None
    assert _linea_a_evento(LINEA_MOVIMIENTO, _camara()) is None


def test_la_config_exige_token_y_url_propios_y_no_hereda_los_de_acceso(tmp_path, monkeypatch):
    config = tmp_path / "config.yml"
    config.write_text(
        "cameras:\n"
        "  - camara_id: CAM-PLAZA-01\n    nombre: Plaza\n    nvr: http://192.168.1.50\n    canal: 3\n"
        "    username: admin\n    password: x\n    latitud: -34.0672\n    longitud: -70.7271\n"
        "    codigos: [CrossRegionDetection]\n",
        encoding="utf-8",
    )
    monkeypatch.delenv("CAD_URL", raising=False)
    monkeypatch.delenv("CAD_TOKEN", raising=False)
    monkeypatch.setenv("INGEST_TOKEN", "el-de-acceso")
    try:
        load_camaras_settings(str(config), str(tmp_path / ".env.no"))
    except Exception as exc:  # noqa: BLE001
        assert "CAD_TOKEN" in str(exc) or "CAD_URL" in str(exc)
    else:
        raise AssertionError("cargó sin CAD_URL/CAD_TOKEN")

    monkeypatch.setenv("CAD_URL", "https://cad/api/camaras/incidentes")
    monkeypatch.setenv("CAD_TOKEN", "tok-cad")
    ajustes = load_camaras_settings(str(config), str(tmp_path / ".env.no"))
    assert ajustes.cad_token == "tok-cad" and ajustes.cameras[0].codigos == ["CrossRegionDetection"]


class _Nvr:
    """`snapshot.cgi` falso: devuelve el JPEG y cuenta las llamadas."""

    def __init__(self) -> None:
        self.capturas = 0

    def __call__(self, camara: Camera) -> bytes:
        self.capturas += 1
        return JPEG


class _Cad:
    def __init__(self) -> None:
        self.envios: list[dict] = []

    def __call__(self, payload: dict) -> None:
        self.envios.append(payload)


def test_un_evento_produce_un_post_con_captura_y_coordenadas(tmp_path):
    nvr, cad = _Nvr(), _Cad()
    envio = EnvioAlCad(_ajustes(tmp_path), capturar=nvr, enviar=cad)

    envio.procesar_linea(LINEA_INICIO, _camara())

    assert nvr.capturas == 1 and len(cad.envios) == 1
    cuerpo = cad.envios[0]
    assert cuerpo["camara"] == "CAM-PLAZA-01"
    assert cuerpo["codigo_evento"] == "CrossRegionDetection"
    assert cuerpo["canal"] == 3
    assert cuerpo["latitud"] == -34.0672 and cuerpo["longitud"] == -70.7271
    assert cuerpo["captura"].startswith("data:image/jpeg;base64,")
    assert base64.b64decode(cuerpo["captura"].split(",", 1)[1]) == JPEG
    assert "password" not in cuerpo and "x" != cuerpo.get("username")


def test_el_mismo_evento_dentro_de_la_ventana_no_se_reenvia(tmp_path):
    nvr, cad = _Nvr(), _Cad()
    envio = EnvioAlCad(_ajustes(tmp_path), capturar=nvr, enviar=cad)

    envio.procesar_linea(LINEA_INICIO, _camara())
    envio.procesar_linea(LINEA_INICIO, _camara())

    assert nvr.capturas == 1 and len(cad.envios) == 1


def test_si_la_captura_falla_el_evento_igual_viaja_sin_imagen(tmp_path):
    def sin_captura(_camara: Camera) -> bytes:
        raise OSError("snapshot caído")

    cad = _Cad()
    EnvioAlCad(_ajustes(tmp_path), capturar=sin_captura, enviar=cad).procesar_linea(LINEA_INICIO, _camara())

    assert len(cad.envios) == 1 and "captura" not in cad.envios[0]


def test_el_hilo_sobrevive_a_un_error_inesperado(tmp_path, monkeypatch):
    class _Respuesta:
        def __enter__(self):
            return self

        def __exit__(self, *_):
            return False

        def raise_for_status(self):
            pass

        def iter_lines(self):
            yield LINEA_INICIO
            raise RuntimeError("algo raro")

    llamadas = {"n": 0}

    def get_falso(*_args, **_kwargs):
        llamadas["n"] += 1
        if llamadas["n"] >= 2:
            stream.stop()
        return _Respuesta()

    monkeypatch.setattr(camaras.requests, "get", get_falso)
    monkeypatch.setattr(camaras.time, "sleep", lambda _s: None)
    cad = _Cad()
    stream = CameraStream(_camara(), EnvioAlCad(_ajustes(tmp_path), capturar=lambda c: JPEG, enviar=cad))
    hilo = threading.Thread(target=stream._run)
    hilo.start()
    hilo.join(timeout=5)

    assert not hilo.is_alive() and llamadas["n"] >= 2 and len(cad.envios) == 1


def test_nada_del_nvr_termina_en_el_log(tmp_path, caplog):
    nvr, cad = _Nvr(), _Cad()
    with caplog.at_level("DEBUG"):
        EnvioAlCad(_ajustes(tmp_path), capturar=nvr, enviar=cad).procesar_linea(LINEA_INICIO, _camara())
    assert "x" not in [r.getMessage() for r in caplog.records if "password" in r.getMessage()]
    assert all("192.168.1.50" not in r.getMessage() for r in caplog.records)
```

**Step 2: configuración.** En `config.py`:

```python
@dataclass
class Camera:
    camara_id: str            # slug que el CAD valida: letras, números, guiones y espacios
    nombre: str
    nvr: str                  # URL base del NVR, p.ej. http://192.168.1.50
    canal: int                # canal del NVR (1..N)
    username: str
    password: str
    latitud: float
    longitud: float
    codigos: list[str] = field(default_factory=lambda: ["CrossRegionDetection", "CrossLineDetection", "WanderDetection"])
    enabled: bool = True


@dataclass
class CamarasSettings:
    """Destino PROPIO del CAD: no hereda INGEST_* del control de acceso (dos sistemas, dos tokens)."""

    cad_url: str
    cad_token: str
    db_path: str = "camaras.sqlite3"
    segundos_entre_capturas: int = 20
    request_timeout: int = 15
    cameras: list[Camera] = field(default_factory=list)


def load_camaras_settings(config_path: str | None = None, env_path: str | None = None) -> CamarasSettings:
    load_dotenv(env_path)
    raw = _load_yaml(config_path or os.getenv("BRIDGE_CONFIG", "config.yml"))
    cad_url = os.getenv("CAD_URL") or raw.get("cad_url")
    cad_token = os.getenv("CAD_TOKEN") or raw.get("cad_token")
    if not cad_url:
        raise ConfigError("Falta CAD_URL (env) o cad_url (YAML): el destino de las cámaras es el CAD, no el control de acceso.")
    if not cad_token:
        raise ConfigError("Falta CAD_TOKEN (env) o cad_token (YAML): las cámaras no reutilizan INGEST_TOKEN.")
    return CamarasSettings(
        cad_url=str(cad_url).rstrip("/"),
        cad_token=str(cad_token),
        db_path=os.getenv("BRIDGE_CAMARAS_DB_PATH", raw.get("camaras_db_path", "camaras.sqlite3")),
        segundos_entre_capturas=int(raw.get("segundos_entre_capturas", 20)),
        request_timeout=int(raw.get("request_timeout", 15)),
        cameras=_parse_cameras(raw.get("cameras", [])),
    )


def _parse_cameras(items: Any) -> list[Camera]:
    if not isinstance(items, list):
        raise ConfigError("'cameras' debe ser una lista.")
    cameras: list[Camera] = []
    seen: set[str] = set()
    for i, item in enumerate(items):
        if not isinstance(item, dict):
            raise ConfigError(f"Cámara #{i} inválida: debe ser un mapa.")
        enabled = bool(item.get("enabled", True))
        try:
            camera = Camera(
                camara_id=str(item["camara_id"]).strip(),
                nombre=str(item.get("nombre", item["camara_id"])),
                nvr=str(item["nvr"]).rstrip("/"),
                canal=int(item["canal"]),
                username=_secret(item["username"], enabled),
                password=_secret(item["password"], enabled),
                latitud=float(item["latitud"]),
                longitud=float(item["longitud"]),
                codigos=[str(c) for c in item.get("codigos", Camera.__dataclass_fields__["codigos"].default_factory())],
                enabled=enabled,
            )
        except (KeyError, ValueError) as exc:
            raise ConfigError(f"Cámara #{i}: campo inválido o faltante ({exc}).") from exc
        if camera.camara_id in seen:
            raise ConfigError(f"camara_id duplicado: {camera.camara_id}")
        seen.add(camera.camara_id)
        cameras.append(camera)
    return cameras
```

**Step 3: el módulo.** `dahua_bridge/camaras.py`:

```python
"""Eventos IVS/SMD del NVR Dahua hacia el CAD de seguridad ciudadana.

Hermano de `eventstream.py`: mismo `eventManager.cgi?action=attach`, otro destino
y otro token. El NVR hace la analítica; acá solo se transporta el evento (inicio,
no fin) con la captura JPEG del momento, y se descartan los repetidos dentro de
`segundos_entre_capturas`. Un stream caído se reintenta; un error inesperado
no mata el hilo (mismo motivo que en eventstream.py).
"""
from __future__ import annotations

import base64
import json
import logging
import re
import sqlite3
import threading
import time
from typing import Callable

import requests
from requests.auth import HTTPDigestAuth

from .config import Camera, CamarasSettings

log = logging.getLogger("dahua_bridge.camaras")

_CODE_RE = re.compile(rb"Code=([A-Za-z]+);action=([A-Za-z]+);index=(\d+)")
Captura = Callable[[Camera], bytes]
Envio = Callable[[dict], None]


def _linea_a_evento(linea: bytes, camara: Camera) -> dict | None:
    m = _CODE_RE.search(linea)
    if not m:
        return None
    codigo, accion, indice = m.group(1).decode(), m.group(2).decode(), int(m.group(3))
    # Solo el INICIO: el fin del mismo evento no es un aviso nuevo.
    if accion != "Start" or codigo not in camara.codigos:
        return None
    # El NVR indexa canales desde 0 en el stream y desde 1 en snapshot.cgi.
    if indice + 1 != camara.canal and indice != camara.canal:
        return None
    return {"codigo": codigo, "canal": camara.canal}


def capturar_del_nvr(camara: Camera, timeout: int = 10) -> bytes:
    """`snapshot.cgi?channel=N` del NVR, con Digest. Verificar el canal contra el modelo real (D-1)."""
    resp = requests.get(
        f"{camara.nvr}/cgi-bin/snapshot.cgi",
        params={"channel": camara.canal},
        auth=HTTPDigestAuth(camara.username, camara.password),
        timeout=timeout,
    )
    resp.raise_for_status()
    if not resp.content.startswith(b"\xff\xd8\xff"):
        raise OSError("snapshot.cgi no devolvió un JPEG")
    return resp.content


class EnvioAlCad:
    """Decide, deduplica, captura y manda. Los dos colaboradores se inyectan para los tests."""

    def __init__(self, ajustes: CamarasSettings, capturar: Captura | None = None, enviar: Envio | None = None) -> None:
        self.ajustes = ajustes
        self._capturar = capturar or capturar_del_nvr
        self._enviar = enviar or self._post_al_cad
        self._lock = threading.RLock()
        self._db = sqlite3.connect(ajustes.db_path, check_same_thread=False, timeout=30)
        self._db.execute("PRAGMA journal_mode=WAL")
        self._db.execute("CREATE TABLE IF NOT EXISTS ultimos (camara_id TEXT, codigo TEXT, epoch REAL, PRIMARY KEY (camara_id, codigo))")
        self._db.commit()

    def procesar_linea(self, linea: bytes, camara: Camera) -> None:
        evento = _linea_a_evento(linea, camara)
        if evento is None:
            return
        if not self._toca(camara.camara_id, evento["codigo"]):
            return
        payload = {
            "camara": camara.camara_id,
            "descripcion": f"{camara.nombre}: {evento['codigo']}",
            "latitud": camara.latitud,
            "longitud": camara.longitud,
            "codigo_evento": evento["codigo"],
            "canal": evento["canal"],
            "capturado_en": time.strftime("%Y-%m-%dT%H:%M:%S%z"),
        }
        try:
            jpeg = self._capturar(camara)
            payload["captura"] = "data:image/jpeg;base64," + base64.b64encode(jpeg).decode()
        except Exception as exc:  # noqa: BLE001 - el evento vale aunque la captura falle
            log.warning("camara=%s: sin captura (%s); el aviso viaja igual", camara.camara_id, type(exc).__name__)
        try:
            self._enviar(payload)
            log.info("camara=%s: evento %s enviado al CAD", camara.camara_id, evento["codigo"])
        except Exception as exc:  # noqa: BLE001
            log.warning("camara=%s: no pude enviar %s al CAD (%s)", camara.camara_id, evento["codigo"], type(exc).__name__)

    def _toca(self, camara_id: str, codigo: str) -> bool:
        ahora = time.time()
        with self._lock:
            fila = self._db.execute("SELECT epoch FROM ultimos WHERE camara_id=? AND codigo=?", (camara_id, codigo)).fetchone()
            if fila and ahora - fila[0] < self.ajustes.segundos_entre_capturas:
                return False
            self._db.execute("INSERT OR REPLACE INTO ultimos VALUES (?, ?, ?)", (camara_id, codigo, ahora))
            self._db.commit()
        return True

    def _post_al_cad(self, payload: dict) -> None:
        resp = requests.post(
            self.ajustes.cad_url,
            json=payload,
            headers={"X-Camara-Token": self.ajustes.cad_token, "Accept": "application/json"},
            timeout=self.ajustes.request_timeout,
        )
        if resp.status_code >= 400:
            raise RuntimeError(f"CAD respondió {resp.status_code}")


class CameraStream:
    def __init__(self, camara: Camera, envio: EnvioAlCad) -> None:
        self.camara = camara
        self.envio = envio
        self._stop = threading.Event()
        self._thread: threading.Thread | None = None

    def start(self) -> None:
        self._thread = threading.Thread(target=self._run, name=f"cam-{self.camara.camara_id}", daemon=True)
        self._thread.start()

    def stop(self) -> None:
        self._stop.set()

    def _run(self) -> None:
        codigos = "[" + ",".join(self.camara.codigos) + "]"
        url = f"{self.camara.nvr}/cgi-bin/eventManager.cgi?action=attach&codes={codigos}&heartbeat=30"
        auth = HTTPDigestAuth(self.camara.username, self.camara.password)
        while not self._stop.is_set():
            try:
                log.info("camara=%s: escuchando eventos del NVR", self.camara.camara_id)
                with requests.get(url, auth=auth, stream=True, timeout=(10, 60)) as resp:
                    resp.raise_for_status()
                    for linea in resp.iter_lines():
                        if self._stop.is_set():
                            break
                        if linea:
                            self.envio.procesar_linea(linea, self.camara)
            except requests.RequestException as exc:
                if not self._stop.is_set():
                    log.warning("camara=%s: stream caído (%s); reintento en 5s", self.camara.camara_id, type(exc).__name__)
                    time.sleep(5)
            except Exception as exc:  # noqa: BLE001 - un hilo muerto no lo levanta nadie
                if not self._stop.is_set():
                    log.error("camara=%s: el stream falló de forma inesperada (%s); reintento en 5s", self.camara.camara_id, type(exc).__name__, exc_info=True)
                    time.sleep(5)


def iniciar_streams_de_camaras(ajustes: CamarasSettings) -> list[CameraStream]:
    envio = EnvioAlCad(ajustes)
    streams = []
    for camara in ajustes.cameras:
        if not camara.enabled:
            continue
        s = CameraStream(camara, envio)
        s.start()
        streams.append(s)
    return streams
```

**Step 4: arranque.** En `bridge.run_loop()`, junto al bloque de `settings.realtime`: si existe
`BRIDGE_CAMARAS=1` (o `cameras:` no vacío y `load_camaras_settings` no lanza), llamar
`iniciar_streams_de_camaras(load_camaras_settings(...))` una vez, dentro de su propio `try` con
`log.warning` si falla (el control de acceso no debe caerse por las cámaras). En `__main__`, un flag
`--solo-camaras` que arranca únicamente los streams de cámaras y espera (para desplegar el puente de
cámaras como **segundo contenedor** del mismo compose, con su propio token, si César prefiere no
mezclar procesos).

**Step 5: `config.example.yml`** (sección comentada):

```yaml
# Cámaras: eventos IVS/SMD del NVR hacia el CAD de seguridad ciudadana.
# Destino y token PROPIOS (CAD_URL / CAD_TOKEN en .env): no se reutiliza INGEST_TOKEN.
# codigos: solo los que el NVR tiene licenciados (D-1); [All] llenaría el CAD de VideoMotion.
# cameras:
#   - camara_id: CAM-PLAZA-01
#     nombre: "Plaza de Graneros"
#     nvr: http://192.168.7.20
#     canal: 3
#     username: admin
#     password: ${DAHUA_NVR_PASS}
#     latitud: -34.0672
#     longitud: -70.7271
#     codigos: [CrossRegionDetection, WanderDetection, RioterDetection]
# segundos_entre_capturas: 20
```

El NVR entra también en `segmentos_permitidos`.

**Step 6: VERDE, ruff.** `pytest -q` → 61 + 7. **Contraprueba:** en `_linea_a_evento`, aceptar
`action=Stop` → el primer test falla. Quitar `_toca` → el de la ventana falla. Restaurar.

**Commit:**

```
git commit --only -- dahua_bridge/config.py dahua_bridge/camaras.py dahua_bridge/bridge.py dahua_bridge/__main__.py config.example.yml tests/test_camaras.py -m "Llevar los eventos del NVR al CAD con la captura del momento, por el mismo bridge y con token propio

El NVR ya hace la analitica: el bridge solo se cuelga del mismo stream que usa
con los relojes, filtra los codigos configurados, pide la captura y la manda
al canal de camaras del CAD. Destino y token son propios porque el CAD y el
control de acceso son dos sistemas. Un evento repetido en 20 s no se reenvia y
una captura fallida no bloquea el aviso."
```

---

### Task 12: Despliegue del puente de cámaras: compose, README y prueba contra un NVR simulado

**Modelo sugerido: Haiku** (compose y documentación; el simulador es un script corto).

**Files (repo `dahua-bridge`):**

- Modify: `deploy/docker-compose.yml` (servicio `camaras-bridge` con `--solo-camaras`, `mem_limit: 256m`, `cpus: 0.2`, `env_file`, `network_mode: host`, `no-new-privileges`)
- Modify: `README.md` (sección «Cámaras» + contrato `POST /api/camaras/incidentes` con los campos nuevos)
- Create: `tools/nvr-simulado.py` (un HTTP server `stdlib` que sirve `eventManager.cgi` con una línea de evento cada N segundos y `snapshot.cgi` con un JPEG fijo, en 127.0.0.1)
- Modify: `docs/DESPLIEGUE_BRIDGES.md` (párrafo: el puente de cámaras vive donde vea al NVR; `CAD_URL` apunta al dominio público del CAD por HTTPS)

**Verificación en vivo (obligatoria):** con `nvr-simulado.py` en 127.0.0.1:8899 y el CAD de
desarrollo (`fase4-…`, `eventos-de-camaras` encendida, `CAMARAS_TOKEN` puesto), un evento simulado
aparece en «Por confirmar» con miniatura en menos de 5 s; dos eventos seguidos producen un aviso.
Capturas en `.superpowers/sdd/capturas/` del worktree, no versionadas.

**Commit:** `Desplegar el puente de camaras como contenedor propio y documentar el contrato con el CAD` (cuerpo:
por qué contenedor aparte: un fallo del NVR no reinicia el bridge de los relojes; por qué HTTPS al
dominio público y no a la IP del VPS).

---

### Task 13: Lo mínimo de interfaz: miniatura del aviso en Filament, patente y caras en la ficha del procedimiento, campo de patente en la app

**Modelo sugerido: Sonnet** (tres superficies, cada una con su skill: `blade-livewire-design` para Filament y la app de terreno sigue `resources/app-terreno/ui` con sus tests).

**Files:**

- Modify: `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php` (`ImageColumn` de la última captura, solo si hay; `alt` con cámara, evento y hora; tamaño fijo 64×36 para no mover el layout)
- Modify: `app/Models/Incidente.php` (`capturas()` HasMany, ya de T10, y `ultimaCaptura()`)
- Modify: `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php` (en el `RepeatableEntry('fotos')`: texto «Patente leída: BCJT45 (confianza baja)» / «Patente confirmada: BCJT46 por Nombre»; texto «Caras difuminadas: 2 · [ver original]» que abre una `Action` con campo `motivo` obligatorio y redirige a `fotos.original`)
- Create: `resources/app-terreno/ui/PatenteSugerida.tsx` + `PatenteSugerida.test.tsx`
- Modify: `resources/app-terreno/ui/SeccionDeProcedimiento.tsx` (renderiza `PatenteSugerida` por cada `procedimiento.patentes`)
- Modify: `resources/app-terreno/api.js` + `.d.ts` (`confirmarPatente(procedimientoId, fotoId, patente)`)
- Create: `tests/Feature/CapturaEnLaTablaDeIncidentesTest.php`, `tests/Feature/FichaDeProcedimientoConVisionTest.php`

**Reglas de accesibilidad (spec §8):** la confianza baja se dice en texto, nunca solo con color;
el campo de patente lleva `<label>`; el error de formato se muestra en texto junto al campo; los
botones «Usar» y «Corregir» miden ≥ 44×44 en terreno; la miniatura tiene `alt` y dimensiones fijas.
El componente sigue `sin-color-solo.test.tsx` y `sin-guion.test.tsx` (leerlos antes).

`PatenteSugerida.tsx` (literal):

```tsx
import { useState } from 'react';

import { Boton } from './Boton';
import type { PatenteSugerida as Sugerida } from '../tipos';

interface Props {
    sugerida: Sugerida;
    onConfirmar: (fotoId: number, patente: string) => Promise<void>;
}

/** La patente leída de la foto, como sugerencia que una persona acepta o corrige (Fase 4.9). */
export function PatenteSugerida({ sugerida, onConfirmar }: Props) {
    const [valor, setValor] = useState(sugerida.confirmada ?? sugerida.leida ?? '');
    const [error, setError] = useState<string | null>(null);
    const [guardando, setGuardando] = useState(false);
    const id = `patente-${sugerida.foto_id}`;

    if (sugerida.confirmada !== null) {
        return <p className="texto-secundario">Patente confirmada: <strong>{sugerida.confirmada}</strong></p>;
    }

    const confirmar = async () => {
        const limpia = valor.toUpperCase().replace(/[^A-Z0-9]/g, '');
        if (!/^([A-Z]{4}[0-9]{2}|[A-Z]{2}[0-9]{4})$/.test(limpia)) {
            setError('Revisa la patente: cuatro letras y dos números, o dos letras y cuatro números.');
            return;
        }
        setError(null);
        setGuardando(true);
        try {
            await onConfirmar(sugerida.foto_id, limpia);
        } catch {
            setError('No se pudo guardar. Se reintentará cuando haya señal.');
        } finally {
            setGuardando(false);
        }
    };

    return (
        <div className="patente-sugerida">
            <label htmlFor={id}>
                Patente leída de la foto (revísala){sugerida.confianza_baja ? ' · confianza baja' : ''}
            </label>
            <input id={id} value={valor} onChange={(e) => setValor(e.target.value)} inputMode="text" autoCapitalize="characters" maxLength={8} aria-describedby={error ? `${id}-error` : undefined} aria-invalid={error !== null} />
            {error !== null && <p id={`${id}-error`} role="alert">{error}</p>}
            <Boton onClick={confirmar} disabled={guardando}>{valor === sugerida.leida ? 'Usar esta patente' : 'Guardar corrección'}</Boton>
        </div>
    );
}
```

Test Vitest: renderiza con `confianza_baja: true` y comprueba el texto «confianza baja»; un valor
`ABCD1` muestra el error con `role="alert"`; un valor válido llama a `onConfirmar` con la patente
normalizada; con `confirmada` no hay input.

**Verificación:** capturas escritorio y móvil, claro y oscuro, de la tabla de incidentes con
miniatura y de la ficha del procedimiento (`revisor-a11y`), y de la app con la sugerencia.

**Commit:** `Mostrar la captura del aviso, la patente sugerida y las caras difuminadas donde alguien decide` (cuerpo:
por qué la confianza baja va en texto, por qué el original abre un modal de motivo, por qué la
miniatura tiene tamaño fijo).

---

### Task 14: CHANGELOG, CLAUDE.md, DESPLIEGUE (modalidades y encendido), PENDIENTE, análisis de brechas y cierre

**Modelo sugerido: Haiku** (documentación con las cifras reales de la rama).

- `CHANGELOG.md` «Sin publicar → Agregado»: las tres piezas con sus interruptores **apagados**, el
  microservicio `vision`, el puente de cámaras del bridge, los permisos nuevos (`ver_foto_original`),
  las colas nuevas (`vision`), las variables nuevas, y «Lo que NO se hizo» (reconocimiento facial,
  analítica en el VPS, cruce de patentes).
- `CLAUDE.md` del repo: un bloque «Visión por foto y eventos de cámaras (Fase 4.9)» con: los tres
  interruptores y el orden de encendido; la regla de las dos modalidades y el candado de esquema;
  que el servicio nunca recibe URLs; que la patente confirmada solo la escribe una persona; que
  `difuminadas/` no se sirve por ruta.
- `docs/DESPLIEGUE.md`: sección «Microservicios: nativa o remota» (tabla del spec §4, comandos para
  cambiar de modalidad, cómo rotar el token), sección «Encender la Fase 4.9» (orden C → A → B, qué
  medir antes de cada uno: `docker stats` por isla, `VisionCheck` verde, D-1..D-4), y el runbook del
  bridge de cámaras.
- `docs/PENDIENTE.md`: D-1..D-9 del spec como decisiones abiertas, y la deuda técnica que la revisión
  deje.
- `docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md`: la fase 4.9 ya está
  agregada por este plan (ver el commit del análisis); actualizar el estado si cambió.
- Cierre de rama: suite completa (Pest, PHPStan, Pint, Vitest, `node --test`, E2E web y bundle,
  `pytest` de `vision` y de `dahua-bridge`), revisión final de rama en Fable (seguridad, funcional en
  navegador, despliegue), tres interruptores **apagados**, sin push ni PR sin que César lo pida.

**Commit:** `Documentar la Fase 4.9: interruptores, modalidades, encendido por recursos y lo que se decidio no construir`.

---

## Resumen de tareas, esfuerzo y modelo

| # | Tarea | Carril | Modelo | Esfuerzo |
|---|---|---|---|---|
| T1 | Spike de exactitud del OCR | servicio | Haiku | S |
| T2 | Microservicio `vision` + pytest | servicio | Sonnet | M |
| T3 | Imagen, compose nativo y remoto, CI | servicio | Haiku | S |
| T4 | Interruptores, `config/vision.php`, `Patente`, candado de modalidad | Laravel | Haiku | S |
| T5 | Esquema, modelos, factories, purga de carpetas nuevas | Laravel | Haiku | S |
| T6 | Cliente `Vision` + `VisionCheck` | Laravel | Sonnet | S |
| T7 | Job por foto, despacho, evento, cola | Laravel | Sonnet | M |
| T8 | Copia difuminada por defecto, original con motivo | Laravel | Sonnet | S |
| T9 | Sugerencia de patente en la API y `tipos.ts` | Laravel | Sonnet | S |
| T10 | Canal de cámaras ampliado, dedup por código, throttle, purga | Laravel | Sonnet | M |
| T11 | Bridge: `cameras:`, `CameraStream`, envío al CAD | bridge | Sonnet | M |
| T12 | Bridge: compose, README, NVR simulado, verificación en vivo | bridge | Haiku | S |
| T13 | UI mínima: Filament, ficha, app de terreno | Laravel/app | Sonnet | M |
| T14 | Docs, runbook, cierre y revisión final | — | Haiku + Fable | S |

**Orden obligatorio:** el lineal. Los tres carriles (servicio T1–T3, Laravel T4–T10, bridge T11–T12)
pueden correr en paralelo **después de T1**, en worktrees distintos (el bridge en su repo), y se
integran antes de T13. Cada carril integra en el checkout con docker antes de creer «verde».

## Dudas que este plan resolvió por su cuenta (para que César las confirme o corrija)

1. **Un microservicio, no dos.** `vision` junta patente y caras: comparten cola, token y política de
   recursos; separarlos duplicaba RAM base.
2. **El puente de cámaras vive en `dahua-bridge`**, como segundo perfil de destino con token propio,
   y no como repo nuevo: reutiliza el stream, el reintento y el `network_mode: host`.
3. **La lectura del NVR es «solo inicio» del evento** (`action=Start`); el fin no es un aviso.
4. **La captura del NVR va por `snapshot.cgi?channel=N`**; el índice de canal del stream se
   verifica contra el modelo real (D-1) porque Dahua lo numera distinto en dos lugares.
5. **El original de una foto con caras** lo ven supervisor y jefatura con motivo; el operador, la
   copia. Si Jurídica quiere que el operador también vea el original, es un permiso en el seeder.
6. **La confianza baja es < 0,8** y solo etiqueta; nunca decide si se guarda.
7. **La dedup por código** tiene ventanas distintas por tipo de evento (`camaras_dedup_minutos`);
   los valores son iniciales y se ajustan en operación.
8. **Retención de capturas:** 7 días si el aviso se descartó, 180 si se confirmó, hasta que D-4 lo
   cambie.
9. **Formatos de patente:** autos y remolques; motos esperan D-5.
10. **No hay lectura de patente sobre la captura del NVR** en la v1: el spec la deja para cámaras
    ANPR reales; hacerlo por foto del NVR en el VPS sería analítica de video por la puerta de atrás.
