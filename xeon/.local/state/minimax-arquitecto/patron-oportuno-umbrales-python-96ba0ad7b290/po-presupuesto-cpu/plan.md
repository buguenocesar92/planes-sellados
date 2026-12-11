# po-presupuesto-cpu: tope de CPU y memoria en la CLI (`medidas`, `revisar`) y en el subproceso del MCP

Rama `bugfix/po-presupuesto-cpu` desde `main` 020b4eb. Paquete `patron_oportuno`, Python 3.11, Linux.
`verificar.sh` = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.

## Diagnóstico

- `src/patron_oportuno/hook.py:334-344` `main_hook` llama a `_limitar_recursos()` (`hook.py:347-357`): `RLIMIT_CPU (5, 5)` y `RLIMIT_AS (1 GiB, 1 GiB)`, sin manejador de `SIGXCPU` (al llegar a 5 s el kernel mata al proceso). Es el único tope de recursos del paquete.
- `src/patron_oportuno/cli.py:18-106` `main`: los subcomandos `medidas` (`cli.py:100-106`) y `revisar` (archivo: `cli.py:70-92`; árbol: `cli.py:67-68` → `_revisar_arbol` `cli.py:158-197`) llaman a `extractor_para(...)(contenido)` sin ningún tope. `leer_fuente` deja pasar hasta 1 MB por archivo, así que un archivo hostil puede consumir CPU y memoria sin límite.
- `--max-segundos` (`cli.py:33-38`) es un plazo **entre pasos**: `revision.py:243` (`--todo`) y `revision.py:442` (`--base`) lo miran antes de cada archivo, pero `_extraer` (`revision.py:192-197`) y la extracción de `--base` (`revision.py:517-520`) no se interrumpen una vez empezadas (salvedad (c) del plan `po-revisar-todo`, decisión 8).
- `src/patron_oportuno/herramientas.py:117-163` `revisar_cambio` lanza `python -I -m patron_oportuno revisar <archivo> --raiz R --json` (`herramientas.py:123-135`) con solo un timeout de pared (`TIMEOUT_REVISAR = 10.0`, `herramientas.py:25`; `mcp_servidor.py:37`). Sin tope de memoria, un archivo hostil puede llevar al subproceso a varios GiB antes de los 10 s. Todo código distinto de 0 se reporta como `fallo_interno` (`herramientas.py:140`).
- `tests/test_herramientas_revisar.py:191-199` usa `exit 3` como ejemplo de fallo genérico de la CLI; como el código 3 pasa a ser el de presupuesto, ese caso cambia a `exit 4`.
- Ninguna ruta de extracción (`revision.py`, `php.py`, `python.py`, `typescript.py`, `lenguajes.py`) captura `MemoryError` ni `BaseException`: un `MemoryError` sube hasta `cli.main`.
- No hay tests de rlimit (`grep -rn RLIMIT tests` está vacío).

### Decisiones

1. **Módulo nuevo `src/patron_oportuno/presupuesto.py`**, sin dependencias del resto del paquete. Contiene `fijar` (el bucle actual de `_limitar_recursos`, que se mueve tal cual) y `acotar` (el de la CLI). `hook._limitar_recursos()` queda como envoltorio de una línea con **los mismos valores** `(5, 5)` y `1024**3`, sin manejador: el comportamiento del hook no cambia.
2. **Flags** en `medidas` y `revisar`: `--max-cpu S` (entero 1..86400, segundos de CPU **del proceso completo**) y `--max-memoria MB` (entero 128..1048576, por defecto 2048; `RLIMIT_AS`, blando = duro).
3. **Valor por defecto de `--max-cpu`**: 60 para `medidas` y para `revisar <archivo>`; en modo árbol (`--todo`, `--base`, ruta de directorio o sin ruta) es `60 + ceil(--max-segundos)` con techo de 86400. Así un recorrido normal se trunca por el plazo de pared antes de llegar al tope de CPU, y el tope solo corta una extracción desbocada. Con un `--max-segundos` inválido (NaN, inf, negativo) el valor por defecto es 60 y `revision.validar_presupuesto` sigue rechazándolo con código 2.
4. **El tope es global por proceso**, también en `--todo`/`--base`. Un tope por archivo exigiría un subproceso o una alarma por archivo y una vía de "saltar y seguir" con excepciones a través del extractor. No es simple; queda fuera de alcance y se documenta en el `help`.
5. **CPU**: blando = `max_cpu`, duro = `max_cpu + 2` (`GRACIA`). El manejador de `SIGXCPU` se instala **antes** de `setrlimit`. Escribe el mensaje con `os.write(2, …)` y sale con `os._exit(3)`: no hay excepción que algún `except` pueda tragarse ni stdout a medio escribir. Si una extensión en C (tree-sitter) no devuelve el control, el manejador de Python no corre y a los 2 s de gracia el kernel manda `SIGKILL` (código −9). Esa salvedad queda documentada.
6. **Límite heredado más bajo**: nunca se intenta subir un duro (sin privilegios falla). Se toma `min(pedido, duro_actual)` en CPU y en memoria (`limites_cpu`, `limite_memoria`, funciones puras).
7. **Memoria**: `MemoryError` se captura en `cli.main`, alrededor de `medidas`/`revisar`. Se escribe el mensaje con `os.write(2, …)` y se devuelve 3. Si tree-sitter aborta en C por un `malloc` fallido (SIGABRT), el proceso muere igual pero acotado. Documentado.
8. **Código de salida 3** = presupuesto agotado (CPU o memoria). Hoy `revisar` usa 0 (sin hallazgos), 1 (hallazgos) y 2 (uso), y `medidas` usa 0. El stdout queda vacío; stderr lleva `patron-oportuno: error: presupuesto de CPU agotado (N s; ajuste --max-cpu)` o `… de memoria agotado (N MB; ajuste --max-memoria)`.
9. **MCP**: `revisar_cambio` pasa `--max-cpu max(1, floor(timeout * 0.8))` (techo 86400) y `--max-memoria 1024` (lo mismo que el hook). La CPU queda por debajo del timeout de pared, así que un bucle de CPU termina con el error limpio antes del kill por pared. El código 3 se traduce a `{"error": "presupuesto"}`, que se suma al vocabulario cerrado de errores, y cualquier otro código distinto de 0 sigue siendo `fallo_interno`.
10. **Plataforma**: solo Linux está validado. Si `resource` no existe (Windows), `acotar` devuelve `False`, la CLI escribe un aviso en stderr y sigue sin tope. macOS (RLIMIT_AS poco fiable) y Windows quedan fuera de alcance. Los tests nuevos llevan `skipif(not linux)`.
11. Los subcomandos `hook`, `silenciar` y `diagnostico` no cambian. `acotar` se llama después de despachar `hook`/`silenciar`/`diagnostico`, solo para `medidas` y `revisar`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son dos llamadas a `setrlimit`, un manejador de señal y un `except MemoryError`. Las variantes (hook, CLI, MCP) se reducen a valores distintos en las mismas funciones puras. No hay familias de objetos, ni estrategias intercambiables en tiempo de ejecución, ni estado que encapsular. Se aplican solo técnicas de refactorización: **Extract Function** (`_limitar_recursos` → `presupuesto.fijar`; `_modo_arbol`/`_revisar_archivo`/`_medidas` en `cli.py`) y **Replace Magic Number with Symbolic Constant** (`CODIGO_PRESUPUESTO`, `GRACIA`, `MAX_CPU`, `MAX_MEMORIA_MB`). Referencias: https://refactoring.guru/extract-method y https://refactoring.guru/replace-magic-number-with-symbolic-constant.

## Tarea 1: módulo `presupuesto.py` y el hook delegando sin cambiar sus límites

**Archivos:** crear `src/patron_oportuno/presupuesto.py`; editar `src/patron_oportuno/hook.py:347-357`; crear `tests/test_presupuesto.py`.

**Especificación de `presupuesto.py`.** Este es el contenido exacto; ya se validó en memoria `cpu_por_defecto`, `limites_cpu` y `limite_memoria`:

```python
"""Tope de CPU y de memoria del proceso (Unix con `resource`; validado en Linux).

El hook usa `fijar` con sus valores propios (5 s, 1 GiB, sin manejador). La CLI usa
`acotar`: al tope blando de CPU, SIGXCPU termina con CODIGO_PRESUPUESTO y un mensaje;
el tope duro (blando + GRACIA) es el SIGKILL de respaldo si una extensión en C no
devuelve el control. El tope es del proceso completo, no por archivo.
"""

import math
import os
import signal

CODIGO_PRESUPUESTO = 3
MAX_CPU = 60
MAX_CPU_TECHO = 86_400
MAX_MEMORIA_MB = 2048
MIN_MEMORIA_MB = 128
MAX_MEMORIA_TECHO_MB = 1024 * 1024
GRACIA = 2
MIB = 1024 * 1024


def fijar(cpu, memoria):
    """Fija RLIMIT_CPU=`cpu` (blando, duro) y RLIMIT_AS=`memoria` sin lanzar nunca."""
    try:
        import resource
    except ImportError:
        return
    for limite, valor in ((resource.RLIMIT_CPU, cpu), (resource.RLIMIT_AS, (memoria, memoria))):
        try:
            resource.setrlimit(limite, valor)
        except (OSError, ValueError):
            pass


def cpu_por_defecto(arbol, max_segundos):
    """60 s por archivo; en modo árbol, el plazo de pared más 60 s (techo MAX_CPU_TECHO)."""
    if not arbol:
        return MAX_CPU
    if type(max_segundos) not in (int, float) or not math.isfinite(max_segundos) or max_segundos < 0:
        return MAX_CPU
    return min(MAX_CPU + math.ceil(max_segundos), MAX_CPU_TECHO)


def limites_cpu(pedido, duro_actual, infinito):
    """(blando, duro) sin subir nunca un duro heredado."""
    duro = pedido + GRACIA
    if duro_actual != infinito:
        duro = min(duro, duro_actual)
    return min(pedido, duro), duro


def limite_memoria(mb, duro_actual, infinito):
    """Bytes de RLIMIT_AS sin subir nunca un duro heredado."""
    valor = mb * MIB
    if duro_actual != infinito:
        valor = min(valor, duro_actual)
    return valor


def mensaje_cpu(segundos):
    return f"patron-oportuno: error: presupuesto de CPU agotado ({segundos} s; ajuste --max-cpu)\n"


def mensaje_memoria(mb):
    return f"patron-oportuno: error: presupuesto de memoria agotado ({mb} MB; ajuste --max-memoria)\n"


def acotar(max_cpu, max_memoria_mb):
    """Instala el manejador de SIGXCPU y fija los topes. False si la plataforma no lo permite."""
    try:
        import resource
    except ImportError:
        return False
    texto = mensaje_cpu(max_cpu).encode()

    def agotado(_signum, _frame):
        os.write(2, texto)
        os._exit(CODIGO_PRESUPUESTO)

    if hasattr(signal, "SIGXCPU"):
        signal.signal(signal.SIGXCPU, agotado)
    infinito = resource.RLIM_INFINITY
    try:
        _, duro_cpu = resource.getrlimit(resource.RLIMIT_CPU)
        _, duro_as = resource.getrlimit(resource.RLIMIT_AS)
        resource.setrlimit(resource.RLIMIT_CPU, limites_cpu(max_cpu, duro_cpu, infinito))
        memoria = limite_memoria(max_memoria_mb, duro_as, infinito)
        resource.setrlimit(resource.RLIMIT_AS, (memoria, memoria))
    except (OSError, ValueError):
        return False
    return True


def memoria_agotada(max_memoria_mb):
    """Informa por stderr sin asignar objetos grandes y devuelve el código de presupuesto."""
    try:
        os.write(2, mensaje_memoria(max_memoria_mb).encode())
    except OSError:
        pass
    return CODIGO_PRESUPUESTO
```

**Cambio en `hook.py`.** `_limitar_recursos` pasa a ser:

```python
def _limitar_recursos():
    """Tope de CPU y de memoria: el hook no puede quedarse colgado en la sesion."""
    from .presupuesto import fijar

    fijar((5, 5), 1024**3)
```

No se toca nada más de `hook.py`.

**Tests**: crear `tests/test_presupuesto.py` con este contenido inicial. La Tarea 2 le agrega más.

```python
import json
import math
import resource
import subprocess
import time
import sys
from pathlib import Path

import pytest

from patron_oportuno import presupuesto

pytestmark = pytest.mark.skipif(not sys.platform.startswith("linux"), reason="RLIMIT y SIGXCPU: validado solo en Linux")

INF = resource.RLIM_INFINITY
MIB = 1024 * 1024


@pytest.mark.parametrize(
    "arbol, max_segundos, esperado",
    [
        (False, 60.0, 60),
        (True, 60.0, 120),
        (True, 0, 60),
        (True, 0.5, 61),
        (True, math.nan, 60),
        (True, math.inf, 60),
        (True, -1.0, 60),
        (True, True, 60),
        (True, None, 60),
        (True, 10**9, 86_400),
    ],
)
def test_cpu_por_defecto(arbol, max_segundos, esperado):
    assert presupuesto.cpu_por_defecto(arbol, max_segundos) == esperado


@pytest.mark.parametrize(
    "pedido, duro, esperado",
    [(60, INF, (60, 62)), (60, 30, (30, 30)), (1, 2, (1, 2)), (1, INF, (1, 3))],
)
def test_limites_cpu_no_suben_el_duro_heredado(pedido, duro, esperado):
    assert presupuesto.limites_cpu(pedido, duro, INF) == esperado


def test_limite_memoria_no_sube_el_duro_heredado():
    assert presupuesto.limite_memoria(128, INF, INF) == 128 * MIB
    assert presupuesto.limite_memoria(2048, 1024**3, INF) == 1024**3


def test_codigo_y_mensajes():
    assert presupuesto.CODIGO_PRESUPUESTO == 3
    assert "CPU" in presupuesto.mensaje_cpu(7) and "--max-cpu" in presupuesto.mensaje_cpu(7)
    assert "memoria" in presupuesto.mensaje_memoria(128) and "--max-memoria" in presupuesto.mensaje_memoria(128)


SONDA_HOOK = (
    "import json, resource, signal\n"
    "from patron_oportuno import hook\n"
    "hook._limitar_recursos()\n"
    "print(json.dumps({'cpu': list(resource.getrlimit(resource.RLIMIT_CPU)),\n"
    "                  'as': list(resource.getrlimit(resource.RLIMIT_AS)),\n"
    "                  'xcpu_por_defecto': signal.getsignal(signal.SIGXCPU) == signal.SIG_DFL}))\n"
)


def test_el_hook_conserva_sus_limites_y_no_instala_manejador(tmp_path: Path):
    p = subprocess.run([sys.executable, "-I", "-c", SONDA_HOOK], capture_output=True, text=True,
                       cwd=tmp_path, timeout=30, check=False)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout) == {"cpu": [5, 5], "as": [1024**3, 1024**3], "xcpu_por_defecto": True}


def test_el_hook_sigue_saliendo_0_con_entrada_vacia(tmp_path: Path):
    p = subprocess.run([sys.executable, "-I", "-m", "patron_oportuno", "hook", "--agente", "claude"],
                       input="{}", capture_output=True, text=True, cwd=tmp_path, timeout=30, check=False)
    assert p.returncode == 0
    assert p.stdout == ""


def test_acotar_en_proceso_hijo_fija_y_respeta_el_duro(tmp_path: Path):
    sonda = (
        "import json, resource, signal\n"
        "from patron_oportuno import presupuesto\n"
        "ok = presupuesto.acotar(7, 512)\n"
        "print(json.dumps({'ok': ok, 'cpu': list(resource.getrlimit(resource.RLIMIT_CPU)),\n"
        "                  'as': list(resource.getrlimit(resource.RLIMIT_AS)),\n"
        "                  'manejador': signal.getsignal(signal.SIGXCPU) not in (signal.SIG_DFL, signal.SIG_IGN, None)}))\n"
    )
    p = subprocess.run([sys.executable, "-I", "-c", sonda], capture_output=True, text=True,
                       cwd=tmp_path, timeout=30, check=False)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout) == {"ok": True, "cpu": [7, 9], "as": [512 * MIB, 512 * MIB], "manejador": True}

    def duro_bajo():
        resource.setrlimit(resource.RLIMIT_CPU, (30, 30))

    p = subprocess.run([sys.executable, "-I", "-c", sonda], capture_output=True, text=True,
                       cwd=tmp_path, timeout=30, check=False, preexec_fn=duro_bajo)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout)["cpu"] == [7, 9]

    sonda_60 = sonda.replace("acotar(7, 512)", "acotar(60, 512)")
    p = subprocess.run([sys.executable, "-I", "-c", sonda_60], capture_output=True, text=True,
                       cwd=tmp_path, timeout=30, check=False, preexec_fn=duro_bajo)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout)["cpu"] == [30, 30]
```

**Verificación:**
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-presupuesto-cpu 1 --rojo '.venv/bin/pytest -q tests/test_presupuesto.py'`, que falla por `ImportError` de `presupuesto`.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-presupuesto-cpu 1 '.venv/bin/pytest -q tests/test_presupuesto.py tests/test_hook.py tests/test_hook_modos.py'`.

Commit: `git commit --only -- src/patron_oportuno/presupuesto.py src/patron_oportuno/hook.py tests/test_presupuesto.py`.

## Tarea 2: `--max-cpu` y `--max-memoria` en `medidas` y `revisar`, con salida 3

**Archivos:** editar `src/patron_oportuno/cli.py`; agregar tests a `tests/test_presupuesto.py`.

**Especificación de `cli.py`:**

1. Importar `from . import presupuesto`.
2. Agregar un validador de argparse:
   ```python
   def _entero_en(minimo, maximo):
       def convertir(texto):
           try:
               valor = int(texto)
           except ValueError:
               raise argparse.ArgumentTypeError(f"entero entre {minimo} y {maximo}") from None
           if not minimo <= valor <= maximo:
               raise argparse.ArgumentTypeError(f"entero entre {minimo} y {maximo}")
           return valor
       return convertir


   def _agregar_presupuesto(sub):
       sub.add_argument(
           "--max-cpu", type=_entero_en(1, presupuesto.MAX_CPU_TECHO), default=None, metavar="S",
           help="segundos de CPU del proceso completo (tope duro, global también en --todo/--base); "
                "por defecto 60, o 60 + --max-segundos en modo árbol",
       )
       sub.add_argument(
           "--max-memoria", type=_entero_en(presupuesto.MIN_MEMORIA_MB, presupuesto.MAX_MEMORIA_TECHO_MB),
           default=presupuesto.MAX_MEMORIA_MB, metavar="MB", help="memoria virtual máxima (RLIMIT_AS), en MB",
       )
   ```
   Llamar a `_agregar_presupuesto(medidas)` y a `_agregar_presupuesto(revisar)` al definir los subparsers (`cli.py:21-38`).
3. Reestructurar `main` (`cli.py:55-106`) sin cambiar el comportamiento observable de hoy:
   - Primero despachar `hook`, `silenciar` y `diagnostico` (igual que ahora). Ninguno de los tres se acota.
   - Para `medidas`/`revisar`:
     ```python
     arbol = args.comando == "revisar" and _modo_arbol(args)
     max_cpu = args.max_cpu if args.max_cpu is not None else presupuesto.cpu_por_defecto(
         arbol, getattr(args, "max_segundos", None)
     )
     if not presupuesto.acotar(max_cpu, args.max_memoria):
         print("patron-oportuno: aviso: sin tope de CPU/memoria en esta plataforma", file=sys.stderr)
     try:
         if args.comando == "revisar":
             from . import revision

             return _revisar_arbol(args, revision) if arbol else _revisar_archivo(args, revision)
         return _medidas(args)
     except MemoryError:
         return presupuesto.memoria_agotada(args.max_memoria)
     ```
   - `_objetivo(args)` devuelve `None` si `args.ruta is None`, `args.ruta` si es absoluta y `args.raiz / args.ruta` en otro caso, como hoy en `cli.py:58-60`. `_modo_arbol(args)` es la expresión de `cli.py:61-66` usando `_objetivo(args)`.
   - `_revisar_archivo(args, revision)` es el cuerpo de `cli.py:70-92`, sin cambios, con `ruta = _objetivo(args)`. `_medidas(args)` es el cuerpo de `cli.py:100-106`, sin cambios.
   - `_revisar_arbol` (`cli.py:158-197`) no cambia.
4. Agregar al `help` de `--max-segundos` (`cli.py:37`) la frase «el tope duro es --max-cpu».

**Tests**: agregar a `tests/test_presupuesto.py`.

```python
from patron_oportuno.cli import main

PARCHE_BUCLE = (
    "import sys\n"
    "import patron_oportuno.lenguajes as lenguajes\n"
    "def _bucle(_contenido):\n"
    "    while True:\n"
    "        pass\n"
    "lenguajes.extractor_para = lambda _ruta: _bucle\n"
    "from patron_oportuno.cli import main\n"
    "raise SystemExit(main(sys.argv[1:]))\n"
)
PARCHE_GLOTON = PARCHE_BUCLE.replace(
    "    while True:\n        pass\n", "    return {'x': bytearray(8 * 1024**3)}\n"
)
PARCHE_LIMITES = PARCHE_BUCLE.replace(
    "    while True:\n        pass\n",
    "    import resource, signal\n"
    "    return {'cpu': list(resource.getrlimit(resource.RLIMIT_CPU)),\n"
    "            'as': list(resource.getrlimit(resource.RLIMIT_AS)),\n"
    "            'manejador': signal.getsignal(signal.SIGXCPU) not in (signal.SIG_DFL, signal.SIG_IGN, None)}\n",
)
PHP = "<?php\nfunction f($x) { return $x; }\n"


def _con_parche(parche, *args, cwd):
    return subprocess.run([sys.executable, "-I", "-c", parche, *args], capture_output=True, text=True,
                          cwd=cwd, timeout=60, check=False)


@pytest.fixture
def proyecto(tmp_path: Path) -> Path:
    (tmp_path / "src").mkdir()
    (tmp_path / "src" / "a.php").write_text(PHP)
    return tmp_path


@pytest.mark.parametrize(
    "args",
    [
        ("medidas", "src/a.php"),
        ("revisar", "src/a.php", "--json"),
        ("revisar", "src/a.php"),
        ("revisar", "--todo", "--json"),
        ("revisar", ".", "--todo", "--max-segundos", "600"),
    ],
)
def test_extraccion_infinita_corta_por_cpu_con_codigo_3(proyecto: Path, args):
    t0 = time.monotonic()
    p = _con_parche(PARCHE_BUCLE, *args, "--raiz", str(proyecto), "--max-cpu", "1", cwd=proyecto)
    pared = time.monotonic() - t0
    assert p.returncode == 3, (p.returncode, p.stderr)
    assert "presupuesto de CPU agotado" in p.stderr
    assert "--max-cpu" in p.stderr
    assert p.stdout == ""
    assert pared < 10


@pytest.mark.parametrize("args", [("medidas", "src/a.php"), ("revisar", "--todo", "--json")])
def test_memoria_agotada_sale_3(proyecto: Path, args):
    p = _con_parche(PARCHE_GLOTON, *args, "--raiz", str(proyecto), "--max-memoria", "128", cwd=proyecto)
    assert p.returncode == 3, (p.returncode, p.stderr)
    assert "presupuesto de memoria agotado" in p.stderr
    assert p.stdout == ""


def test_medidas_aplica_los_valores_pedidos(proyecto: Path):
    p = _con_parche(PARCHE_LIMITES, "medidas", "src/a.php", "--raiz", str(proyecto),
                    "--max-cpu", "7", "--max-memoria", "512", cwd=proyecto)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout) == {"cpu": [7, 9], "as": [512 * MIB, 512 * MIB], "manejador": True}


def test_medidas_valores_por_defecto(proyecto: Path):
    p = _con_parche(PARCHE_LIMITES, "medidas", "src/a.php", "--raiz", str(proyecto), cwd=proyecto)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout) == {"cpu": [60, 62], "as": [2048 * MIB, 2048 * MIB], "manejador": True}


def test_duro_heredado_mas_bajo_no_rompe_la_cli(proyecto: Path):
    def duro_bajo():
        resource.setrlimit(resource.RLIMIT_CPU, (30, 30))

    p = subprocess.run([sys.executable, "-I", "-c", PARCHE_LIMITES, "medidas", "src/a.php", "--raiz", str(proyecto)],
                       capture_output=True, text=True, cwd=proyecto, timeout=60, check=False, preexec_fn=duro_bajo)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout)["cpu"] == [30, 30]


def test_medidas_real_sigue_funcionando_con_los_topes(proyecto: Path):
    p = subprocess.run([sys.executable, "-I", "-m", "patron_oportuno", "medidas", "src/a.php", "--raiz", str(proyecto)],
                       capture_output=True, text=True, cwd=proyecto, timeout=60, check=False)
    assert p.returncode == 0, p.stderr
    assert [u["simbolo"] for u in json.loads(p.stdout)["unidades"]] == ["-::f"]


@pytest.mark.parametrize(
    "extra",
    [
        ("--max-cpu", "0"),
        ("--max-cpu", "-1"),
        ("--max-cpu", "abc"),
        ("--max-cpu", "1.5"),
        ("--max-cpu", "86401"),
        ("--max-memoria", "64"),
        ("--max-memoria", "1048577"),
        ("--max-memoria", "x"),
    ],
)
@pytest.mark.parametrize("comando", [("medidas", "a.php"), ("revisar", "a.php")])
def test_valores_invalidos_son_error_de_uso(comando, extra, capsys):
    with pytest.raises(SystemExit) as salida:
        main([*comando, *extra])
    assert salida.value.code == 2


def test_hook_silenciar_y_diagnostico_no_aceptan_los_flags(capsys):
    for argv in (["hook", "--agente", "claude", "--max-cpu", "5"], ["diagnostico", "--max-cpu", "5"]):
        with pytest.raises(SystemExit) as salida:
            main(argv)
        assert salida.value.code == 2
```

Nota para el constructor: `test_valores_invalidos_son_error_de_uso` corre en proceso y es seguro porque argparse falla antes de `acotar`. **Nunca** llamar `main([... "medidas" ...])` con argumentos válidos dentro del proceso de pytest, porque bajaría los límites del runner. Por eso los casos válidos van en subproceso.

**Verificación:**
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-presupuesto-cpu 2 --rojo '.venv/bin/pytest -q tests/test_presupuesto.py'`.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-presupuesto-cpu 2 '.venv/bin/pytest -q tests/test_presupuesto.py tests/test_cli.py tests/test_cli_revisar.py tests/test_cli_revisar_arbol.py'`.

Commit: `git commit --only -- src/patron_oportuno/cli.py tests/test_presupuesto.py`.

## Tarea 3: el MCP pasa el tope al subproceso y traduce el código 3

**Archivos:** editar `src/patron_oportuno/herramientas.py`; editar `tests/test_herramientas_revisar.py`.

**Especificación:**

1. Agregar `import math`, `from . import presupuesto` y la constante `MAX_MEMORIA_MCP = 1024`. Agregar también:
   ```python
   def _cpu_mcp(timeout):
       """Segundos de CPU del subproceso: por debajo del plazo de pared para que gane el error limpio."""
       try:
           return min(max(1, math.floor(timeout * 0.8)), presupuesto.MAX_CPU_TECHO)
       except (TypeError, ValueError, OverflowError):
           return presupuesto.MAX_CPU
   ```
2. En `revisar_cambio` (`herramientas.py:123-133`), agregar después de `"--json"` los argumentos `"--max-cpu", str(_cpu_mcp(timeout)), "--max-memoria", str(MAX_MEMORIA_MCP)`. Se agregan antes del `--sombra` opcional.
3. Después de `codigo, salida = corrida` (`herramientas.py:139`), agregar `if codigo == presupuesto.CODIGO_PRESUPUESTO: return {"error": "presupuesto"}` antes del chequeo genérico de `herramientas.py:140`.
4. Actualizar el docstring de `revisar_cambio` con los errores posibles. Se agrega `presupuesto`.

**Tests**: editar `tests/test_herramientas_revisar.py`.

- En `test_fallos_de_la_cli` (`tests/test_herramientas_revisar.py:191`), reemplazar `"exit 3\n"` por `"exit 4\n"`.
- Agregar:

```python
@pytest.mark.parametrize("timeout, cpu", [(0.5, "1"), (10, "8"), (10.0, "8"), (2.5, "2"), (1e9, "86400")])
def test_pasa_el_tope_de_recursos_al_subproceso(raiz, tmp_path, timeout, cpu):
    registro = tmp_path / "args.txt"
    falso = _falso(tmp_path, f"printf '%s\\n' \"$@\" > {registro}\necho '{VALIDO}'\n")
    revisar_cambio(raiz, "src/a.php", timeout=timeout, ejecutable=falso)
    args = registro.read_text().splitlines()
    assert args[args.index("--max-cpu") + 1] == cpu
    assert args[args.index("--max-memoria") + 1] == str(herramientas.MAX_MEMORIA_MCP) == "1024"


def test_codigo_3_es_presupuesto(raiz, tmp_path):
    falso = _falso(tmp_path, "exit 3\n")
    assert revisar_cambio(raiz, "src/a.php", timeout=10, ejecutable=falso) == {"error": "presupuesto"}


PARCHE_GLOTON_MCP = (
    "import sys\n"
    "import patron_oportuno.lenguajes as lenguajes\n"
    "lenguajes.extractor_para = lambda _r: (lambda _c: {'x': bytearray(8 * 1024**3)})\n"
    "from patron_oportuno.cli import main\n"
    "raise SystemExit(main(sys.argv[1:]))\n"
)


def test_extremo_a_extremo_memoria_hostil_da_presupuesto(raiz, tmp_path):
    parche = tmp_path / "parche_gloton.py"
    parche.write_text(PARCHE_GLOTON_MCP, encoding="utf-8")
    falso = _falso(tmp_path, f"shift 3\nexec {sys.executable} -I {parche} \"$@\"\n")
    assert revisar_cambio(raiz, "src/a.php", timeout=20, ejecutable=falso) == {"error": "presupuesto"}


def test_extremo_a_extremo_cli_real_sigue_funcionando(raiz):
    res = _revisar(raiz, "src/a.php")
    assert res["esquema"] == 2 and isinstance(res["veredictos"], list)
```

Agregar `import sys` a los imports del archivo si no está.

**Verificación:**
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-presupuesto-cpu 3 --rojo '.venv/bin/pytest -q tests/test_herramientas_revisar.py'`.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-presupuesto-cpu 3 '.venv/bin/pytest -q tests/test_herramientas_revisar.py tests/test_mcp_servidor.py tests/test_herramientas_aislamiento.py'`.

Commit: `git commit --only -- src/patron_oportuno/herramientas.py tests/test_herramientas_revisar.py`.

## Tarea final

Cada comando se corre con `verificar.sh po-presupuesto-cpu final '<comando>'`:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh po-presupuesto-cpu final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'
bash $S/verificar.sh po-presupuesto-cpu final '.venv/bin/ruff check src tests scripts'
bash $S/verificar.sh po-presupuesto-cpu final 'red-team-fuzzer --base 020b4eb .'
bash $S/verificar.sh po-presupuesto-cpu final 'universal-pattern-detector --with-semgrep --base 020b4eb .'
```

Al terminar, comprobar además que `git diff 020b4eb --stat` solo toca `src/patron_oportuno/{presupuesto,hook,cli,herramientas}.py`, `tests/test_presupuesto.py` y `tests/test_herramientas_revisar.py`, y que la skill del arquitecto no cambió.

## Fuera de alcance

- **Tope por archivo** en `--todo`/`--base`, ya sea con subproceso o alarma por extracción. El tope es global por proceso y su valor por defecto en modo árbol es `60 + ceil(--max-segundos)`.
- **macOS y Windows**: `RLIMIT_AS` no es fiable en macOS y `resource` no existe en Windows. En esos casos la CLI avisa por stderr y corre sin tope. No hay tests para esas plataformas.
- **Cambiar el hook**: sus valores (5 s, 1 GiB, sin manejador de `SIGXCPU`) y su salida 0 siempre se conservan. Solo cambia dónde vive el bucle de `setrlimit`.
- **Extensiones en C que no devuelven el control** (tree-sitter): el manejador de Python no corre y el respaldo es el `SIGKILL` del tope duro (+2 s, código −9). Un `abort()` de C por un `malloc` fallido tampoco da el código 3.
- Interrumpir `git` con el tope de CPU: los subprocesos de git tienen sus propios timeouts y su CPU no cuenta en el `RLIMIT_CPU` del padre.
- Los subcomandos `silenciar` y `diagnostico`, el `TIMEOUT_REVISAR` de pared y la versión del paquete.
- Documentación de usuario: el repo no tiene README. Solo cambian los `help` de argparse.

PLAN_LISTO
