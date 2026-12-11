# Plan po-hook-observabilidad — regla y lenguaje en los avisos, rastro de hooks muertos y presupuesto de pared

Rama `feature/po-hook-observabilidad` desde `origin/develop` (`f65adde`), worktree
`/home/cesar/.local/share/ai-worktrees/po-hook-observabilidad`, `.venv` con `[dev,mcp]`. Origen: informe
`/home/cesar/Dev/reports/personal/patron-oportuno-semana-sombra-20261123.md` (§2, §6 y §8). Este cambio solo agrega
observabilidad y un corte por tiempo. No toca reglas, umbrales ni el modo por defecto.

## Diagnóstico

1. **Los avisos no dicen qué regla ni qué lenguaje los disparó.**
   - `src/patron_oportuno/hook.py:304` registra `aviso`/`aviso_sombra` solo con `n=mostrados`. `componer`
     (`hook.py:106-127`) sabe qué reglas mostró (`mostrar`), pero devuelve solo `(salida, mostrados, extra)`.
   - `anotar` (`hook.py:171-185`) y `registrar` (`src/patron_oportuno/estado.py:360-390`) no tienen campos para la
     regla ni para el lenguaje. El lenguaje se conoce desde `hook.py:166` (extensión ya validada contra `EXTENSIONES`,
     `hook.py:44`), pero no se guarda.
   - `diagnostico.leer_eventos` (`src/patron_oportuno/diagnostico.py:40-76`) solo conserva
     `evento/motivo/ruta/modo/n`. `por_modo` (`diagnostico.py:104-138`) e `informe_modos` (`diagnostico.py:141-152`) no
     desglosan. El informe tuvo que reconstruir el reparto por regla desde `avisadas` del estado, y eso es solo una cota
     inferior (`estado.py:26`, `MAX_AVISADAS = 8`).
2. **Un hook muerto no deja rastro.**
   - Claude Code mata el hook a los 5 s (`plugin/hooks/hooks.json`, `"timeout": 5`). El propio hook fija
     `RLIMIT_CPU=(5,5)` (`hook.py:351`), y al agotarse llega SIGXCPU. El `except BaseException` de `hook.py:312` no
     atrapa SIGKILL ni la terminación por defecto de SIGTERM o SIGXCPU, así que no se escribe ningún evento.
   - Ya existen el evento `sin_presupuesto` (`estado.py:42`) y `PRESUPUESTO_FRIO = 1.5` (`hook.py:43`). Solo protegen
     la línea base de git (`hook.py:239-241`, con test en `tests/test_hook.py:191-197`). No dejan rastro de una muerte.
3. **Poco margen bajo el tope.**
   - `duracion_ms` se mide desde `t0 = reloj()` (`hook.py:144`), así que **no incluye el arranque del intérprete ni
     los imports**. Medí `python -m patron_oportuno hook` con la entrada vacía y tardó 0,14–0,19 s de pared con carga
     media de 90 a 220. Leído desde `/proc/self/stat`, el proceso ya llevaba 0,23 s al empezar. El 4,44 s observado es,
     por lo tanto, una cota inferior del tiempo real.
   - Ninguna fase posterior a `info_git` mira el reloj: ni la extracción (`hook.py:224`), ni el bloqueo
     (`hook.py:250`, hasta 25×10 ms), ni el guardado con dos `fsync` (`estado.py:314` y `327`), que con carga de I/O
     es lo más plausible detrás de los picos. Git tiene tope de 0,5 s por llamada (`src/patron_oportuno/flanco.py:21`),
     con hasta 3 llamadas en `info_git` (`flanco.py:417-445`), 3 en `linea_base` (`flanco.py:473-523`) y 1 s más por
     `_matar_grupo` (`flanco.py:394`).

**Decisión para el rastro (hallazgo 2): un marcador de archivo por invocación, no un evento `inicio`.**
Después de validar la extensión, el hook crea un archivo vacío
`diagnostico/abiertos/<sha256(sesion)[:32]>.<modo>.<lenguaje>.<pid>.<ns>` (O_CREAT|O_EXCL|O_NOFOLLOW, 0600) y lo borra
en un `finally` que cubre todos los `return` siguientes. Si el proceso muere por SIGKILL, SIGTERM o SIGXCPU, el
`finally` no corre y el marcador queda huérfano. `diagnostico --por-modo` cuenta como `sin_cierre` los marcadores con
60 s o más de antigüedad (los más nuevos pueden estar en curso), por modo y por lenguaje. `podar` los borra a los
`--dias`. Descarté el evento `inicio` en el jsonl por cuatro razones: duplica las escrituras al jsonl y la velocidad de
rotación de `MAX_DIAGNOSTICO` (1 MiB); hace falta un id de invocación para emparejar inicio y cierre; rompe las
secuencias exactas de eventos que afirman decenas de tests (`hook.nombres() == [...]`); y obliga a `diagnostico` a
cruzar flujos. El marcador no cambia ninguna línea del jsonl y no lleva ruta ni símbolo: sesión hasheada y dos
vocabularios cerrados.
**Costo medido en memoria** (2000 iteraciones, host con carga ~90): crear y borrar el marcador cuesta 61 µs de
mediana (p95 104 µs, máximo 367 µs); leer la edad del proceso desde `/proc/self/stat`, 20 µs (p95 40 µs). Son unos
0,08 ms sobre la mediana, lejos del límite de 5 ms.

**Decisión para el margen (hallazgo 3): un presupuesto de pared total `PRESUPUESTO_TOTAL = 3.5` s, contado desde el
arranque del proceso.** Se revisa en dos puntos, antes de extraer y antes de bloquear/guardar. Si se excede, registra
`sin_presupuesto` con motivo `extraccion` o `guardado` y sale con `""` sin guardar estado. La línea base fría conserva
su corte de 1,5 s, que ahora registra `motivo="linea_base"`. Son 3,5 s y no 4 porque deja 1,5 s para el último
`registrar`, la salida del intérprete y la planificación con carga alta; además, el test existente
`test_sin_presupuesto_para_el_frio` usa un reloj en 2,0 s y tiene que seguir midiendo. En el caso normal (mediana
51 ms, p99 2,66 s según el informe) ningún corte se activa y el resultado no cambia. El presupuesto no puede
interrumpir una fase que ya empezó (el análisis en C, un `fsync`): para eso está el marcador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos campos opcionales en un registro de eventos, un archivo
  marcador con `try/finally`, dos comparaciones de reloj y un contador más en un agregado existente. Un Observer o un
  Template Method para las fases del hook añadiría indirección sin quitar duplicación real.

## Tarea 1 — vocabulario de lenguajes, campos `reglas`/`lenguaje` en `registrar` y marcador de invocación

Archivos: `src/patron_oportuno/estado.py`, `tests/test_estado_observabilidad.py` (nuevo).

Especificación:

1. `estado.py`: constante `LENGUAJES = {".php": "php", ".py": "python", ".ts": "typescript", ".tsx": "tsx"}`
   (sus claves son exactamente `hook.EXTENSIONES`; no cambies `hook.EXTENSIONES`, que sigue siendo literal).
2. `registrar(..., lenguaje=None, reglas=None)` (keyword-only, junto a los actuales). **Antes de crear cualquier
   directorio** valida: `lenguaje` es `None` o uno de `LENGUAJES.values()`. `reglas` es `None` o una `list`/`tuple`
   cuyos elementos son todos `str` de `REGLAS_HOOK`. Cualquier otro valor lanza `ValueError` (también un `str` suelto
   o un `int` dentro de la lista). Si no son `None`, agrega `"lenguaje"` y `"reglas"` (como `list`) al dict del
   evento, después de `modo`. Si son `None`, la línea queda igual que hoy, sin esas claves.
3. `dir_abiertos(datos)` devuelve `dir_diagnostico(datos) / "abiertos"`.
4. `abrir_invocacion(datos, sesion, modo, lenguaje)` valida `modo in MODOS` y `lenguaje in LENGUAJES.values()`
   (`ValueError` antes de crear directorios). Luego crea `dir_abiertos` (`mkdir(parents=True, exist_ok=True,
   mode=0o700)`) y el archivo vacío `f"{clave_sesion(sesion)}.{modo}.{lenguaje}.{os.getpid()}.{time.time_ns()}"` con
   `os.open(..., O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW, 0o600)` + `os.close`, y devuelve su `Path`.
5. `cerrar_invocacion(marca)`: si `marca` es `None`, no hace nada; si no, `os.unlink` e ignora `OSError`. Nunca
   lanza.
6. `PATRON_ABIERTO = re.compile(r"([0-9a-f]{32})\.(avisar|sombra)\.(php|python|typescript|tsx)\.[0-9]{1,10}\.[0-9]{1,20}")`
   en `estado.py`, para usarlo con `fullmatch` desde `diagnostico`.

Test nuevo `tests/test_estado_observabilidad.py`, completo:

```python
import json
import time
from pathlib import Path

import pytest

from patron_oportuno import estado
from patron_oportuno import hook as modulo_hook


def test_lenguajes_cubren_las_extensiones_del_hook():
    assert estado.LENGUAJES == {".php": "php", ".py": "python", ".ts": "typescript", ".tsx": "tsx"}
    assert set(estado.LENGUAJES) == modulo_hook.EXTENSIONES


def test_registrar_reglas_y_lenguaje(tmp_path: Path):
    estado.registrar(tmp_path, "s1", "aviso_sombra", ahora=1, ruta="src/a.py", n=2, modo="sombra",
                     lenguaje="python", reglas=("extract_method", "objeto_parametro"))
    estado.registrar(tmp_path, "s1", "medido", ahora=2, ruta="src/a.py", modo="sombra")
    archivo = tmp_path / "diagnostico" / (estado.clave_sesion("s1") + ".jsonl")
    primera, segunda = [json.loads(x) for x in archivo.read_text().splitlines()]
    assert (primera["lenguaje"], primera["reglas"]) == ("python", ["extract_method", "objeto_parametro"])
    assert "lenguaje" not in segunda
    assert "reglas" not in segunda


@pytest.mark.parametrize("extra", [
    {"lenguaje": "cobol"},
    {"lenguaje": ".py"},
    {"lenguaje": 3},
    {"reglas": ["inventada"]},
    {"reglas": "extract_method"},
    {"reglas": [1]},
])
def test_registrar_rechaza_fuera_del_vocabulario(tmp_path: Path, extra):
    with pytest.raises(ValueError):
        estado.registrar(tmp_path, "s1", "aviso", ahora=1, n=1, **extra)
    assert not (tmp_path / "diagnostico").exists()


def test_abrir_y_cerrar_invocacion(tmp_path: Path):
    marca = estado.abrir_invocacion(tmp_path, "s1", "sombra", "python")
    assert marca.parent == estado.dir_abiertos(tmp_path) == tmp_path / "diagnostico" / "abiertos"
    assert estado.PATRON_ABIERTO.fullmatch(marca.name)
    assert marca.name.startswith(estado.clave_sesion("s1") + ".sombra.python.")
    assert marca.read_bytes() == b""
    assert marca.stat().st_mode & 0o777 == 0o600
    estado.cerrar_invocacion(marca)
    assert not marca.exists()
    estado.cerrar_invocacion(marca)
    estado.cerrar_invocacion(None)


@pytest.mark.parametrize("modo, lenguaje", [("ruidoso", "php"), ("sombra", "cobol"), ("sombra", "../x")])
def test_abrir_invocacion_valida_el_vocabulario(tmp_path: Path, modo, lenguaje):
    with pytest.raises(ValueError):
        estado.abrir_invocacion(tmp_path, "s1", modo, lenguaje)
    assert not (tmp_path / "diagnostico").exists()


def test_la_marca_cuesta_menos_de_5_ms_de_mediana(tmp_path: Path):
    tiempos = []
    for _ in range(51):
        inicio = time.perf_counter()
        estado.cerrar_invocacion(estado.abrir_invocacion(tmp_path, "s1", "sombra", "php"))
        tiempos.append(time.perf_counter() - inicio)
    assert sorted(tiempos)[25] < 0.005
```

Verificación:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad 1 '.venv/bin/pytest -q tests/test_estado_observabilidad.py tests/test_estado.py tests/test_hook_modos.py'`

## Tarea 2 — `diagnostico`: desglose por regla y lenguaje, `sin_cierre`, motivos de presupuesto y poda de marcadores

Archivos: `src/patron_oportuno/diagnostico.py`, `src/patron_oportuno/cli.py` (solo si hace falta para `ahora`),
`tests/test_diagnostico_modos.py` (actualizar), `tests/test_diagnostico_observabilidad.py` (nuevo).

Especificación:

1. Constantes nuevas: `DESCONOCIDA = "desconocida"`, `EDAD_SIN_CIERRE = 60`,
   `MOTIVOS_PRESUPUESTO = frozenset({"linea_base", "extraccion", "guardado"})`.
2. `leer_eventos`: el motivo se acepta si está en `MOTIVOS_OMITIDO | MOTIVOS_PRESUPUESTO` (si no, `None`). Agrega dos
   claves a cada evento devuelto:
   - `"lenguaje"`: el valor crudo si es `str` y está en `estado.LENGUAJES.values()`; si no, `None`.
   - `"reglas"`: `list(valor)` si es una `list` de 1 a 3 elementos, todos `str` de `estado.REGLAS_HOOK`; si no,
     `None`.
3. `leer_abiertos(datos, sesion=None, *, ahora)` lista `estado.dir_abiertos(datos)` (si no existe, `[]`) y devuelve
   `[{"modo": m, "lenguaje": l}, ...]` en orden de nombre, solo para las entradas que cumplan todo esto:
   `estado.PATRON_ABIERTO.fullmatch(nombre)`; con `sesion`, el primer grupo igual a `clave_sesion(sesion)`; `os.lstat`
   es un archivo regular (`stat.S_ISREG`; se descartan enlaces y directorios); y `ahora - st_mtime >=
   EDAD_SIN_CIERRE`. Un `OSError` por entrada la descarta. Nunca lanza.
4. `por_modo(eventos, abiertos=())`: un modo aparece si tiene eventos **o** marcadores. Las claves existentes no
   cambian de valor ni de orden. Después de `tasa_resueltos_tras_aviso` se agregan, en este orden:
   - `"sin_cierre"`: cantidad de `abiertos` de ese modo.
   - `"por_regla"`: dict con todas las `REGLAS_HOOK` en su orden (valor 0 si no hay). Por cada evento
     `aviso`/`aviso_sombra`, con `c = cantidad(evento)`: si `reglas` no es `None` y `len(reglas) == c`, suma 1 a cada
     regla de la lista; si no, suma `c` a `DESCONOCIDA`. La clave `DESCONOCIDA` aparece al final, y solo si es > 0.
     Invariante: la suma de `por_regla` es igual a `avisos_mostrados`.
   - `"por_lenguaje"`: para cada `l` en `("php", "python", "typescript", "tsx", DESCONOCIDA)`, en ese orden,
     `{"medidos": eventos medido con ese lenguaje, "avisos_mostrados": suma de c de aviso/aviso_sombra con ese
     lenguaje, "sin_cierre": abiertos con ese lenguaje}`. El lenguaje `None` cuenta como `DESCONOCIDA`. Solo se
     incluyen los lenguajes con algún valor > 0.
5. `informe_modos(datos, sesion, como_json, ahora=None)`: si `ahora` es `None`, toma `time.time()`. Usa
   `por_modo(leer_eventos(datos, sesion), leer_abiertos(datos, sesion, ahora=ahora))`. El JSON conserva su forma
   `{"modos": ..., "nota": NOTA_PROXY}`. En texto, por cada modo:
   - una línea `modo` + `\tclave=valor` para cada clave escalar (todas menos `por_regla` y `por_lenguaje`; o sea, la
     línea actual + `\tsin_cierre=N`);
   - una línea `modo\tpor_regla` + `\tregla=valor` por cada entrada;
   - una línea por lenguaje: `modo\tlenguaje=<l>\tmedidos=M\tavisos_mostrados=A\tsin_cierre=S`;
   - al final, la `nota:` de siempre. Si no hay modos, `sin eventos`.
6. `podar`: además borra los archivos de `estado.dir_abiertos(datos)` cuyo `_mtime` sea `< limite`, cumplan o no
   el patrón, y los suma a `borrados`. Si el directorio no existe, no lo crea.
7. `cli.main_diagnostico` sigue llamando `informe_modos(datos, args.sesion, args.json)`, sin opciones nuevas.

Actualiza `tests/test_diagnostico_modos.py` así, sin cambiar nada más:

- En `ESPERADO`, agrega al final de `"avisar"`:
  `"sin_cierre": 0, "por_regla": {"extract_method": 0, "objeto_parametro": 0, "desconocida": 3}, "por_lenguaje": {"desconocida": {"medidos": 10, "avisos_mostrados": 3, "sin_cierre": 0}}`
  y al final de `"sombra"`:
  `"sin_cierre": 0, "por_regla": {"extract_method": 0, "objeto_parametro": 0, "desconocida": 1}, "por_lenguaje": {"desconocida": {"medidos": 4, "avisos_mostrados": 1, "sin_cierre": 0}}`.
- En `test_campos_hostiles_y_divisiones_por_cero`, agrega al final del dict esperado de `"avisar"`:
  `"sin_cierre": 0, "por_regla": {"extract_method": 0, "objeto_parametro": 0, "desconocida": 2}, "por_lenguaje": {"desconocida": {"medidos": 0, "avisos_mostrados": 2, "sin_cierre": 0}}`
  y al de `"sombra"`:
  `"sin_cierre": 0, "por_regla": {"extract_method": 0, "objeto_parametro": 0}, "por_lenguaje": {"desconocida": {"medidos": 1, "avisos_mostrados": 0, "sin_cierre": 0}}`.
- En `test_cli_por_modo`, la lista esperada del texto queda:

```python
    assert p.stdout.splitlines() == [
        ("avisar\tmedidos=10\tavisos_mostrados=3\trecortados=2\tavisos_totales=5\tsilenciados=0"
         "\tresueltos_silenciados=0\tresueltos_tras_aviso=2\tmostrados_por_100=30.0\ttotales_por_100=50.0"
         "\ttasa_resueltos_tras_aviso=0.4\tsin_cierre=0"),
        "avisar\tpor_regla\textract_method=0\tobjeto_parametro=0\tdesconocida=3",
        "avisar\tlenguaje=desconocida\tmedidos=10\tavisos_mostrados=3\tsin_cierre=0",
        ("sombra\tmedidos=4\tavisos_mostrados=1\trecortados=0\tavisos_totales=1\tsilenciados=1"
         "\tresueltos_silenciados=1\tresueltos_tras_aviso=1\tmostrados_por_100=25.0\ttotales_por_100=25.0"
         "\ttasa_resueltos_tras_aviso=1.0\tsin_cierre=0"),
        "sombra\tpor_regla\textract_method=0\tobjeto_parametro=0\tdesconocida=1",
        "sombra\tlenguaje=desconocida\tmedidos=4\tavisos_mostrados=1\tsin_cierre=0",
        "nota: " + NOTA_PROXY,
    ]
```

- `test_cli_por_modo_desde_el_hook_real` se actualiza en la Tarea 3, no acá.

Test nuevo `tests/test_diagnostico_observabilidad.py`, completo:

```python
import json
import os
import subprocess
import sys
import time
from pathlib import Path

from patron_oportuno import estado
from patron_oportuno.diagnostico import (
    DESCONOCIDA,
    EDAD_SIN_CIERRE,
    NOTA_PROXY,
    informe,
    informe_modos,
    leer_abiertos,
    leer_eventos,
    podar,
    por_modo,
)

AHORA = 2_000_000_000
DIA = 86400


def poblar(datos: Path):
    reg = estado.registrar
    for i in range(3):
        reg(datos, "s1", "medido", ahora=i, ruta="src/a.py", modo="sombra", lenguaje="python")
    reg(datos, "s1", "medido", ahora=3, ruta="src/B.php", modo="sombra", lenguaje="php")
    reg(datos, "s1", "aviso_sombra", ahora=4, ruta="src/a.py", n=2, modo="sombra", lenguaje="python",
        reglas=["extract_method", "objeto_parametro"])
    reg(datos, "s1", "aviso_sombra", ahora=5, ruta="src/a.py", n=1, modo="sombra", lenguaje="python",
        reglas=["extract_method"])
    reg(datos, "s1", "aviso_sombra", ahora=6, ruta="src/B.php", n=1, modo="sombra")  # línea vieja
    reg(datos, "s1", "medido", ahora=7, ruta="src/C.php", modo="sombra")  # línea vieja


def marca(datos: Path, sesion, modo, lenguaje, edad, ahora=AHORA, sufijo="1.2") -> Path:
    directorio = estado.dir_abiertos(datos)
    directorio.mkdir(parents=True, exist_ok=True)
    ruta = directorio / f"{estado.clave_sesion(sesion)}.{modo}.{lenguaje}.{sufijo}"
    ruta.write_bytes(b"")
    os.utime(ruta, (ahora - edad, ahora - edad))
    return ruta


def marcas_de_prueba(datos: Path, ahora=AHORA):
    marca(datos, "s1", "sombra", "python", 120, ahora)
    marca(datos, "s1", "sombra", "php", 10, ahora, sufijo="3.4")  # en curso: no cuenta
    marca(datos, "s2", "avisar", "tsx", 120, ahora)


ESPERADO_S1 = {
    "sombra": {
        "medidos": 5, "avisos_mostrados": 4, "recortados": 0, "avisos_totales": 4, "silenciados": 0,
        "resueltos_silenciados": 0, "resueltos_tras_aviso": 0, "mostrados_por_100": 80.0,
        "totales_por_100": 80.0, "tasa_resueltos_tras_aviso": 0.0, "sin_cierre": 1,
        "por_regla": {"extract_method": 2, "objeto_parametro": 1, "desconocida": 1},
        "por_lenguaje": {
            "php": {"medidos": 1, "avisos_mostrados": 0, "sin_cierre": 0},
            "python": {"medidos": 3, "avisos_mostrados": 3, "sin_cierre": 1},
            "desconocida": {"medidos": 1, "avisos_mostrados": 1, "sin_cierre": 0},
        },
    }
}

TEXTO_S1 = [
    ("sombra\tmedidos=5\tavisos_mostrados=4\trecortados=0\tavisos_totales=4\tsilenciados=0"
     "\tresueltos_silenciados=0\tresueltos_tras_aviso=0\tmostrados_por_100=80.0\ttotales_por_100=80.0"
     "\ttasa_resueltos_tras_aviso=0.0\tsin_cierre=1"),
    "sombra\tpor_regla\textract_method=2\tobjeto_parametro=1\tdesconocida=1",
    "sombra\tlenguaje=php\tmedidos=1\tavisos_mostrados=0\tsin_cierre=0",
    "sombra\tlenguaje=python\tmedidos=3\tavisos_mostrados=3\tsin_cierre=1",
    "sombra\tlenguaje=desconocida\tmedidos=1\tavisos_mostrados=1\tsin_cierre=0",
    "nota: " + NOTA_PROXY,
]


def test_constantes():
    assert DESCONOCIDA == "desconocida"
    assert EDAD_SIN_CIERRE == 60


def test_leer_eventos_trae_reglas_y_lenguaje(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    leidos = leer_eventos(datos, "s1")
    assert [(e["evento"], e["lenguaje"], e["reglas"]) for e in leidos] == [
        ("medido", "python", None), ("medido", "python", None), ("medido", "python", None),
        ("medido", "php", None),
        ("aviso_sombra", "python", ["extract_method", "objeto_parametro"]),
        ("aviso_sombra", "python", ["extract_method"]),
        ("aviso_sombra", None, None),
        ("medido", None, None),
    ]


def test_por_modo_desglosa_por_regla_lenguaje_y_sin_cierre(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    marcas_de_prueba(datos)
    resultado = por_modo(leer_eventos(datos, "s1"), leer_abiertos(datos, "s1", ahora=AHORA))
    assert resultado == ESPERADO_S1
    assert list(resultado["sombra"]["por_regla"]) == ["extract_method", "objeto_parametro", "desconocida"]
    assert list(resultado["sombra"]["por_lenguaje"]) == ["php", "python", "desconocida"]
    assert sum(resultado["sombra"]["por_regla"].values()) == resultado["sombra"]["avisos_mostrados"]


def test_un_modo_solo_con_marcadores_aparece(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    marcas_de_prueba(datos)
    todos = por_modo(leer_eventos(datos), leer_abiertos(datos, ahora=AHORA))
    assert todos["avisar"] == {
        "medidos": 0, "avisos_mostrados": 0, "recortados": 0, "avisos_totales": 0, "silenciados": 0,
        "resueltos_silenciados": 0, "resueltos_tras_aviso": 0, "mostrados_por_100": None,
        "totales_por_100": None, "tasa_resueltos_tras_aviso": None, "sin_cierre": 1,
        "por_regla": {"extract_method": 0, "objeto_parametro": 0},
        "por_lenguaje": {"tsx": {"medidos": 0, "avisos_mostrados": 0, "sin_cierre": 1}},
    }
    assert por_modo([], []) == {}


def test_informe_modos_texto_y_json(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    marcas_de_prueba(datos)
    assert informe_modos(datos, "s1", False, ahora=AHORA).splitlines() == TEXTO_S1
    assert json.loads(informe_modos(datos, "s1", True, ahora=AHORA)) == {"modos": ESPERADO_S1, "nota": NOTA_PROXY}
    assert informe_modos(datos, "s9", False, ahora=AHORA) == "sin eventos"


def test_campos_hostiles_cuentan_como_desconocida(tmp_path: Path):
    d = tmp_path / "datos" / "diagnostico"
    d.mkdir(parents=True)
    lineas = [
        {"evento": "aviso_sombra", "modo": "sombra", "n": 2, "reglas": ["extract_method"], "lenguaje": "cobol"},
        {"evento": "aviso_sombra", "modo": "sombra", "n": 1, "reglas": ["rm -rf /"], "lenguaje": "php"},
        {"evento": "aviso_sombra", "modo": "sombra", "n": 1, "reglas": "extract_method", "lenguaje": ["php"]},
        {"evento": "aviso_sombra", "modo": "sombra", "reglas": ["objeto_parametro"], "lenguaje": "tsx"},
        {"evento": "aviso_sombra", "modo": "sombra", "n": 1,
         "reglas": ["extract_method"] * 4, "lenguaje": "php"},
        {"evento": "medido", "modo": "sombra", "lenguaje": "typescript"},
    ]
    (d / (estado.clave_sesion("s1") + ".jsonl")).write_text("\n".join(json.dumps(x) for x in lineas) + "\n")
    leidos = leer_eventos(tmp_path / "datos", "s1")
    assert [(e["lenguaje"], e["reglas"]) for e in leidos] == [
        (None, ["extract_method"]), ("php", None), (None, None), ("tsx", ["objeto_parametro"]),
        ("php", None), ("typescript", None)]
    sombra = por_modo(leidos)["sombra"]
    assert sombra["avisos_mostrados"] == 6
    assert sombra["por_regla"] == {"extract_method": 0, "objeto_parametro": 1, "desconocida": 5}
    assert sombra["por_lenguaje"] == {
        "php": {"medidos": 0, "avisos_mostrados": 2, "sin_cierre": 0},
        "typescript": {"medidos": 1, "avisos_mostrados": 0, "sin_cierre": 0},
        "tsx": {"medidos": 0, "avisos_mostrados": 1, "sin_cierre": 0},
        "desconocida": {"medidos": 0, "avisos_mostrados": 3, "sin_cierre": 0},
    }
    assert "rm -rf" not in json.dumps(por_modo(leidos))
    assert "cobol" not in json.dumps(por_modo(leidos))


def test_leer_abiertos_filtra_nombres_tipos_edad_y_sesion(tmp_path: Path):
    datos = tmp_path / "datos"
    assert leer_abiertos(datos, ahora=AHORA) == []
    clave = estado.clave_sesion("s1")
    marca(datos, "s1", "sombra", "python", EDAD_SIN_CIERRE)  # justo en el borde: cuenta
    marca(datos, "s1", "avisar", "php", EDAD_SIN_CIERRE - 1, sufijo="5.6")  # todavía en curso
    directorio = estado.dir_abiertos(datos)
    for nombre in ("basura", f"{clave}.ruidoso.php.1.2", f"{clave}.sombra.cobol.1.2", f"{clave}.sombra.php.x.2"):
        (directorio / nombre).write_bytes(b"")
        os.utime(directorio / nombre, (AHORA - 999, AHORA - 999))
    carpeta = directorio / f"{clave}.sombra.php.7.8"
    carpeta.mkdir()
    os.utime(carpeta, (AHORA - 999, AHORA - 999))
    enlace = directorio / f"{clave}.sombra.tsx.9.9"
    enlace.symlink_to(directorio / "basura")
    os.utime(enlace, (AHORA - 999, AHORA - 999), follow_symlinks=False)
    assert leer_abiertos(datos, "s1", ahora=AHORA) == [{"modo": "sombra", "lenguaje": "python"}]
    assert leer_abiertos(datos, "s2", ahora=AHORA) == []
    assert leer_abiertos(datos, None, ahora=AHORA) == [{"modo": "sombra", "lenguaje": "python"}]


def test_motivos_de_presupuesto_se_conservan(tmp_path: Path):
    datos = tmp_path / "datos"
    for motivo in ("linea_base", "extraccion", "guardado"):
        estado.registrar(datos, "s1", "sin_presupuesto", ahora=1, motivo=motivo, lenguaje="php", modo="sombra")
    estado.registrar(datos, "s1", "sin_presupuesto", ahora=2, motivo="inventado", modo="sombra")
    assert informe(datos, "s1", False).splitlines() == [
        "1\tsin_presupuesto\t-\t-",
        "1\tsin_presupuesto\textraccion\t-",
        "1\tsin_presupuesto\tguardado\t-",
        "1\tsin_presupuesto\tlinea_base\t-",
    ]


def test_podar_borra_marcadores_viejos(tmp_path: Path):
    datos = tmp_path / "datos"
    assert podar(datos, ahora=AHORA) == 0
    assert not datos.exists()
    viejo = marca(datos, "s1", "sombra", "php", 15 * DIA)
    nuevo = marca(datos, "s1", "sombra", "php", 60, sufijo="3.4")
    basura = estado.dir_abiertos(datos) / "basura"
    basura.write_bytes(b"")
    os.utime(basura, (AHORA - 15 * DIA, AHORA - 15 * DIA))
    assert podar(datos, ahora=AHORA) == 2
    assert not viejo.exists()
    assert not basura.exists()
    assert nuevo.exists()


def test_cli_por_modo_con_metadatos_y_sin_cierre(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    marcas_de_prueba(datos, ahora=time.time())
    env = {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(datos)}

    def cli(*args):
        return subprocess.run([sys.executable, "-m", "patron_oportuno", "diagnostico", *args],
                              capture_output=True, text=True, env=env, timeout=60, check=False)

    p = cli("--por-modo", "--json", "--sesion", "s1")
    assert p.returncode == 0
    assert json.loads(p.stdout) == {"modos": ESPERADO_S1, "nota": NOTA_PROXY}
    p = cli("--por-modo", "--sesion", "s1")
    assert (p.returncode, p.stdout.splitlines()) == (0, TEXTO_S1)
```

Ojo con `test_motivos_de_presupuesto_se_conservan`: `resumen` ordena por `(evento, motivo or "", ruta or "")`, así
que la línea con motivo `None` (de `"inventado"`) sale primero. Si la línea esperada de ese test no coincide con el
orden real de `resumen`, **no cambies `resumen`**: el orden lo fija la función existente.

Verificación:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad 2 '.venv/bin/pytest -q tests/test_diagnostico_observabilidad.py tests/test_diagnostico_modos.py tests/test_diagnostico.py'`

## Tarea 3 — el hook registra `reglas` y `lenguaje` y deja el marcador de invocación

Archivos: `src/patron_oportuno/hook.py`, `tests/test_hook_observabilidad.py` (nuevo),
`tests/test_diagnostico_modos.py` (solo `test_cli_por_modo_desde_el_hook_real`).

Especificación:

1. `componer(avisos)` devuelve 4 valores: `(salida, mostrados, extra, reglas)`, donde `reglas` es la `tuple` de
   `aviso["regla"]` de los avisos mostrados, en el orden de `mostrar`. Si no hay nada útil, `("", 0, 0, ())`.
   Ajusta su único llamador.
2. Después del chequeo de extensión (`hook.py:166`), `lenguaje = LENGUAJES[extension]` (importado de `.estado`).
   `anotar(evento, motivo=None, n=None, reglas=None)` pasa siempre `lenguaje=lenguaje` a `registrar` y `reglas`
   solo cuando no es `None`. El `registrar` de `error_interno` también pasa `lenguaje=lenguaje`.
3. El `anotar` de `aviso`/`aviso_sombra` pasa `reglas=reglas_mostradas`. `recortado`, `resuelto` y los demás no
   llevan `reglas`.
4. Justo después de calcular `lenguaje` y antes de `if not modo_valido`:
   `marca = abrir_invocacion(dir_datos(env), sesion, modo, lenguaje)` dentro de `try/except BaseException`
   (si falla, `marca = None` y el hook sigue igual, sin registrar nada nuevo). Todo lo que viene después, hasta el
   último `return`, incluido el `except BaseException` de `error_interno`, va dentro de un `try:` cuyo `finally:`
   llama `cerrar_invocacion(marca)`. Importa `abrir_invocacion` y `cerrar_invocacion` por nombre desde `.estado`, de
   modo que `monkeypatch.setattr(hook, "abrir_invocacion", ...)` funcione.
5. Las entradas que salen antes del chequeo de extensión no crean ni la marca ni el directorio de datos.

En `tests/test_diagnostico_modos.py::test_cli_por_modo_desde_el_hook_real`, agrega al final:

```python
    assert modos["sombra"]["por_regla"] == {"extract_method": 0, "objeto_parametro": 1}
    assert modos["sombra"]["por_lenguaje"] == {"php": {"medidos": 1, "avisos_mostrados": 1, "sin_cierre": 0}}
    assert modos["sombra"]["sin_cierre"] == 0
```

Test nuevo `tests/test_hook_observabilidad.py`, completo (la Tarea 4 le agrega más tests al final):

```python
import io
import json
import os
import signal
import subprocess
import sys
import time
from pathlib import Path

import pytest
from ayudas import CINCO, CUATRO

from patron_oportuno import estado
from patron_oportuno import hook as modulo_hook
from patron_oportuno.diagnostico import leer_abiertos
from patron_oportuno.hook import componer, ejecutar
from patron_oportuno.lenguajes import extractor_para

SOMBRA = {"PATRON_OPORTUNO_MODO": "sombra"}


def entrada(ruta, tool="Edit", sesion="s1") -> bytes:
    return json.dumps({"session_id": sesion, "hook_event_name": "PostToolUse", "tool_name": tool,
                       "tool_input": {"file_path": str(ruta)}, "tool_response": {}}).encode()


def correr(datos: Path, ruta: Path, entorno=None, **kw) -> str:
    env = {"CLAUDE_PLUGIN_DATA": str(datos), **(entorno or {})}
    return ejecutar(entrada(ruta), env, ahora=lambda: 1000.0, **kw)


def eventos(datos: Path) -> list[dict]:
    d = datos / "diagnostico"
    if not d.exists():
        return []
    return [json.loads(x) for f in sorted(d.glob("*.jsonl")) for x in f.read_text().splitlines()]


def abiertos(datos: Path) -> list[str]:
    d = estado.dir_abiertos(datos)
    return sorted(p.name for p in d.iterdir()) if d.exists() else []


def estados(datos: Path) -> list[Path]:
    d = datos / "estado" / "v1"
    return sorted(d.glob("*.json")) if d.exists() else []


def veredicto(regla, simbolo, linea):
    return {"regla": regla, "veredicto": "conviene", "recomendacion": None, "sombra": False, "simbolo": simbolo,
            "linea": linea, "motivo": "uso_conjunto", "mensaje": f"{regla} en {simbolo}",
            "firma_causa": [regla, simbolo, "x"]}


@pytest.fixture
def repo_cinco(hacer_repo):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    return r


def test_componer_devuelve_las_reglas_mostradas_en_orden():
    avisos = [veredicto("objeto_parametro", "b", 3), veredicto("extract_method", "a", 9),
              veredicto("objeto_parametro", "c", 1), veredicto("extract_method", "d", 2)]
    salida, mostrados, extra, reglas = componer(avisos)
    assert salida
    assert (mostrados, extra) == (3, 1)
    assert reglas == ("extract_method", "extract_method", "objeto_parametro")
    assert componer([]) == ("", 0, 0, ())


def test_aviso_sombra_registra_regla_y_lenguaje(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    assert correr(datos, repo_cinco / "src/A.php", SOMBRA) == ""
    assert [(e["evento"], e["n"], e.get("lenguaje"), e.get("reglas")) for e in eventos(datos)] == [
        ("medido", None, "php", None), ("aviso_sombra", 1, "php", ["objeto_parametro"])]


def test_aviso_en_avisar_registra_regla_y_lenguaje(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    assert "Objeto parámetro" in correr(datos, repo_cinco / "src/A.php")
    assert [(e["evento"], e.get("lenguaje"), e.get("reglas")) for e in eventos(datos)] == [
        ("medido", "php", None), ("aviso", "php", ["objeto_parametro"])]


@pytest.mark.parametrize("rel, contenido, lenguaje", [
    ("src/a.py", b"def f():\n    return 1\n", "python"),
    ("src/B.php", b"<?php\nfunction f() { return 1; }\n", "php"),
    ("src/c.ts", b"export const x = 1;\n", "typescript"),
    ("src/D.tsx", b"export const X = () => 1;\n", "tsx"),
])
def test_todo_evento_del_hook_lleva_lenguaje(hacer_repo, tmp_path: Path, rel, contenido, lenguaje):
    r = hacer_repo({rel: contenido})
    (r / rel).write_bytes(contenido + b"\n")
    datos = tmp_path / "datos"
    correr(datos, r / rel)
    registrados = eventos(datos)
    assert registrados
    assert {e.get("lenguaje") for e in registrados} == {lenguaje}
    assert all("reglas" not in e for e in registrados)


def test_excluido_y_sin_git_llevan_lenguaje(hacer_repo, tmp_path: Path):
    r = hacer_repo({"tests/test_x.py": b"x = 1\n"})
    datos = tmp_path / "datos"
    correr(datos, r / "tests/test_x.py")
    suelto = tmp_path / "suelto"
    suelto.mkdir()
    (suelto / "A.ts").write_bytes(b"export {}\n")
    correr(datos, suelto / "A.ts")
    assert [(e["evento"], e["motivo"], e.get("lenguaje")) for e in eventos(datos)] == [
        ("omitido", "excluido", "python"), ("sin_git", None, "typescript")]


def test_la_marca_existe_mientras_corre_y_se_borra_al_terminar(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    vistos = []
    real = extractor_para(Path("A.php"))

    def extraer(fuente):
        vistos.append(abiertos(datos))
        return real(fuente)

    correr(datos, repo_cinco / "src/A.php", SOMBRA, extraer=extraer)
    [[nombre]] = vistos
    assert estado.PATRON_ABIERTO.fullmatch(nombre)
    assert nombre.startswith(estado.clave_sesion("s1") + ".sombra.php.")
    assert abiertos(datos) == []


def test_la_marca_se_borra_tambien_ante_error_interno(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"

    def extraer(_fuente):
        raise RuntimeError("function ZzSecreto() {}")

    assert correr(datos, repo_cinco / "src/A.php", extraer=extraer) == ""
    ultimo = eventos(datos)[-1]
    assert (ultimo["evento"], ultimo["lenguaje"]) == ("error_interno", "php")
    assert abiertos(datos) == []


def test_entrada_que_no_se_mide_no_deja_marca(tmp_path: Path):
    datos = tmp_path / "datos"
    assert correr(datos, tmp_path / "x.rb") == ""
    assert not datos.exists()


def test_si_la_marca_falla_el_hook_sigue_igual(repo_cinco, tmp_path: Path, monkeypatch):
    def romper(*_args, **_kwargs):
        raise OSError("disco lleno")

    monkeypatch.setattr(modulo_hook, "abrir_invocacion", romper)
    datos = tmp_path / "datos"
    assert "Objeto parámetro" in correr(datos, repo_cinco / "src/A.php")
    assert [e["evento"] for e in eventos(datos)] == ["medido", "aviso"]


def test_hook_muerto_deja_marca_y_diagnostico_cuenta_sin_cierre(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    guion = (
        "import os, signal, sys\n"
        "from patron_oportuno.hook import ejecutar\n"
        "def morir(_fuente):\n"
        "    os.kill(os.getpid(), signal.SIGKILL)\n"
        "ejecutar(sys.argv[1].encode(), {'CLAUDE_PLUGIN_DATA': sys.argv[2], 'PATRON_OPORTUNO_MODO': 'sombra'},"
        " extraer=morir)\n"
    )
    p = subprocess.run([sys.executable, "-c", guion, entrada(repo_cinco / "src/A.php").decode(), str(datos)],
                       capture_output=True, timeout=60, check=False)
    assert p.returncode == -signal.SIGKILL
    [nombre] = abiertos(datos)
    assert leer_abiertos(datos, "s1", ahora=time.time()) == []  # recién creada: puede estar en curso
    viejo = time.time() - 120
    os.utime(estado.dir_abiertos(datos) / nombre, (viejo, viejo))
    env = {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(datos)}
    salida = subprocess.run([sys.executable, "-m", "patron_oportuno", "diagnostico", "--por-modo", "--json"],
                            capture_output=True, text=True, env=env, timeout=60, check=False)
    assert salida.returncode == 0
    sombra = json.loads(salida.stdout)["modos"]["sombra"]
    assert (sombra["sin_cierre"], sombra["medidos"]) == (1, 0)
    assert sombra["por_lenguaje"] == {"php": {"medidos": 0, "avisos_mostrados": 0, "sin_cierre": 1}}
```

(`io` se usa en la Tarea 4; si `ruff` marca el import sin usar al cerrar la Tarea 3, agrégalo recién en la Tarea 4.)

Verificación:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad 3 '.venv/bin/pytest -q tests/test_hook_observabilidad.py tests/test_hook.py tests/test_hook_modos.py tests/test_diagnostico_modos.py tests/test_resuelto.py tests/test_fusion_final.py'`

## Tarea 4 — presupuesto de pared total contado desde el arranque del proceso

Archivos: `src/patron_oportuno/hook.py`, `tests/test_hook_observabilidad.py` (agregar al final).

Especificación:

1. `PRESUPUESTO_TOTAL = 3.5` junto a `PRESUPUESTO_FRIO` (que sigue en 1.5).
2. `segundos_desde_arranque(stat=None, boot=None, hz=None)`: sin argumentos, lee `/proc/self/stat` (bytes),
   `time.clock_gettime(time.CLOCK_BOOTTIME)` y `os.sysconf("SC_CLK_TCK")`. Toma los campos que siguen al **último**
   `b")"` (`stat[stat.rindex(b")") + 2:].split()`); `starttime` es el índice 19 de esa lista (campo 22 de
   `proc(5)`). Devuelve `boot - starttime / hz`. Si el resultado no es finito, es `< 0` o es `> 60`, o si ocurre
   cualquier excepción, devuelve `0.0`. Nunca lanza.
3. `ejecutar(..., arranque=0.0)` (keyword nuevo). Dentro, `transcurrido()` es `arranque + (reloj() - t0)`.
   `duracion_ms` **no cambia** (sigue siendo `reloj() - t0`) por compatibilidad con los datos ya registrados.
4. Puntos de corte (el resultado del caso normal no cambia):
   - Después del `os.stat` de `hook.py:213` y **antes** de resolver o llamar a `extraer`: si
     `transcurrido() > PRESUPUESTO_TOTAL`, entonces `anotar("sin_presupuesto", motivo="extraccion")` y `return ""`.
   - El corte frío existente (`hook.py:239`) se queda igual, con `reloj() - t0 > PRESUPUESTO_FRIO`, pero ahora
     registra `anotar("sin_presupuesto", motivo="linea_base")`.
   - Justo antes de `with bloquear(...)`: si `transcurrido() > PRESUPUESTO_TOTAL`, entonces
     `anotar("sin_presupuesto", motivo="guardado")` y `return ""`, sin cargar, aplicar ni guardar estado.
   - Las comparaciones son estrictas (`>`): justo en `PRESUPUESTO_TOTAL` se mide normal.
5. `main_hook`: la **primera** sentencia dentro del `try` es `arranque = segundos_desde_arranque()`, antes de
   `_limitar_recursos()`. Luego llama `ejecutar(entrada, os.environ, modo=modo, arranque=arranque)`. Llama a
   `segundos_desde_arranque` y a `ejecutar` por su nombre global del módulo, para que `monkeypatch` funcione.

Agrega al final de `tests/test_hook_observabilidad.py`:

```python
from patron_oportuno.hook import PRESUPUESTO_FRIO, PRESUPUESTO_TOTAL, segundos_desde_arranque  # noqa: E402


def _stat(inicio_tics) -> bytes:
    return b"4242 (py) thon) " + b" ".join([b"S"] + [b"0"] * 18 + [str(inicio_tics).encode()] + [b"0"] * 10)


def test_presupuesto_total_corta_antes_de_extraer(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    llamadas = []

    def extraer(_fuente):
        llamadas.append(1)
        return {}

    marcas = iter([0.0])
    salida = correr(datos, repo_cinco / "src/A.php", reloj=lambda: next(marcas, PRESUPUESTO_TOTAL + 0.1),
                    extraer=extraer)
    assert salida == ""
    assert llamadas == []
    assert [(e["evento"], e["motivo"]) for e in eventos(datos)] == [("sin_presupuesto", "extraccion")]
    assert estados(datos) == []
    assert abiertos(datos) == []


def test_el_arranque_del_proceso_cuenta_en_el_presupuesto(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    salida = correr(datos, repo_cinco / "src/A.php", reloj=lambda: 0.0, arranque=PRESUPUESTO_TOTAL + 0.1)
    assert salida == ""
    assert [(e["evento"], e["motivo"]) for e in eventos(datos)] == [("sin_presupuesto", "extraccion")]
    assert estados(datos) == []


def test_justo_en_el_presupuesto_mide_normal(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    salida = correr(datos, repo_cinco / "src/A.php", reloj=lambda: 0.0, arranque=PRESUPUESTO_TOTAL)
    assert "Objeto parámetro" in salida
    assert [e["evento"] for e in eventos(datos)] == ["medido", "aviso"]


def test_presupuesto_total_corta_antes_de_guardar(repo_cinco, tmp_path: Path):
    datos = tmp_path / "datos"
    real = extractor_para(Path("A.php"))
    tiempo = [0.0]

    def extraer(fuente):
        tiempo[0] = PRESUPUESTO_TOTAL + 0.1
        return real(fuente)

    assert correr(datos, repo_cinco / "src/A.php", reloj=lambda: tiempo[0], extraer=extraer) == ""
    assert [(e["evento"], e["motivo"]) for e in eventos(datos)] == [
        ("sin_presupuesto", "linea_base"), ("sin_presupuesto", "guardado")]
    assert estados(datos) == []
    assert abiertos(datos) == []


def test_los_presupuestos_dejan_margen_bajo_el_tope_del_hook():
    hooks = json.loads((Path(__file__).resolve().parents[1] / "plugin/hooks/hooks.json").read_text())
    tope = hooks["hooks"]["PostToolUse"][0]["hooks"][0]["timeout"]
    assert PRESUPUESTO_FRIO < PRESUPUESTO_TOTAL <= tope - 1.5


def test_segundos_desde_arranque_sintetico():
    assert segundos_desde_arranque(stat=_stat(1000), boot=12.5, hz=100) == pytest.approx(2.5)


@pytest.mark.parametrize("stat, boot", [(b"basura", 12.5), (b"", 1.0), (_stat(1000), 5.0), (_stat(1000), 1e9)])
def test_segundos_desde_arranque_degrada_a_cero(stat, boot):
    assert segundos_desde_arranque(stat=stat, boot=boot, hz=100) == 0.0


def test_segundos_desde_arranque_real():
    assert 0.0 <= segundos_desde_arranque() < 60


def test_main_hook_pasa_el_arranque(monkeypatch):
    vistos = {}

    def falso(_entrada, _env, **kw):
        vistos.update(kw)
        return ""

    monkeypatch.setattr(modulo_hook, "_limitar_recursos", lambda: None)
    monkeypatch.setattr(modulo_hook, "segundos_desde_arranque", lambda: 1.25)
    monkeypatch.setattr(modulo_hook, "ejecutar", falso)
    monkeypatch.setattr(sys, "stdin", io.TextIOWrapper(io.BytesIO(b"{}")))
    assert modulo_hook.main_hook() == 0
    assert vistos == {"modo": None, "arranque": 1.25}
```

Puedes mover el `import` de `PRESUPUESTO_FRIO, PRESUPUESTO_TOTAL, segundos_desde_arranque` a la cabecera, junto
al de `componer, ejecutar`, y quitar el `noqa`. **Nunca** llames `main_hook` sin parchear `_limitar_recursos`: fija
`RLIMIT_CPU` de 5 s sobre el proceso de pytest.

Verificación:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad 4 '.venv/bin/pytest -q tests/test_hook_observabilidad.py tests/test_hook.py tests/test_hook_modos.py tests/test_presupuesto.py'`

## Tarea 5 — README

Archivos: `README.md`.

1. En la tabla de `## CLI`, la fila de `diagnostico` conserva su invocación entre backticks tal cual (no hay
   opciones nuevas). Solo cambia la descripción: `--por-modo` separa `avisar` de `sombra` y desglosa por regla y por
   lenguaje.
2. Después del bloque que muestra cómo leer el diagnóstico del plugin instalado, agrega un párrafo, sin citar
   invocaciones nuevas de `patron-oportuno`, que diga:
   - cada aviso registra las reglas que mostró y el lenguaje (`php`, `python`, `typescript`, `tsx`); las líneas
     registradas antes de este cambio cuentan como `desconocida`;
   - `sin_cierre` cuenta las invocaciones del hook que empezaron y no terminaron (muerte por el tope de 5 s de
     Claude Code o por el tope de CPU), con al menos 60 s de antigüedad; el rastro es un archivo vacío en
     `diagnostico/abiertos/` que no lleva rutas ni código y que `--podar` borra;
   - el hook corta con salida limpia si gasta más de 3,5 s de pared contados desde el arranque del proceso, y lo
     registra como `sin_presupuesto` con motivo `extraccion` o `guardado`; la línea base fría sigue cortando a
     1,5 s, ahora con motivo `linea_base`.

Verificación:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad 5 '.venv/bin/pytest -q tests/test_readme.py tests/test_readme_licencia.py'`

## Tarea final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'` → todo en verde.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad final '.venv/bin/ruff check src tests scripts'` → sin errores.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad final 'red-team-fuzzer --base f65adde .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-observabilidad final 'universal-pattern-detector --with-semgrep --base f65adde .'`

## Fuera de alcance

- Umbrales de `extract_method`/`objeto_parametro` (ni por lenguaje), reglas nuevas o cambios en `reglas.py`.
- Pasar a `avisar` o cambiar el modo por defecto, y tocar el `timeout` de `plugin/hooks/hooks.json`.
- Calibración, corpus y `scripts/`.
- Registrar `arranque_ms` o tiempos por fase en los eventos, y cambiar el significado de `duracion_ms`.
- `reglas` en `recortado`/`resuelto`, `sin_cierre` en `informe` sin `--por-modo` y opciones nuevas de la CLI.
- Interrumpir una fase ya empezada (análisis, `fsync`, git) o cambiar `TIMEOUT_GIT`.
- Reinstalar el plugin en `~/.claude/plugins/data/patron-oportuno-hefesto-local` y publicar o mergear la rama.

PLAN_LISTO
