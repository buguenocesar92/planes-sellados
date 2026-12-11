# Plan: strix-revisor — barrido de los repos con Strix y las claves de la API de Claude

Repo: `buguenocesar92/scripts` (personal). Rama `feat/strix-revisor`, base `origin/main` (842bda8).
Constructor: no tiene el contexto del arquitecto; todo lo necesario está aquí. Español en mensajes y
comentarios, identificadores del dominio como en los tests. Commits en español, sin atribución a IA,
uno por tarea con `git commit --only -m "<mensaje>" -- <rutas de la tarea>`.

## Diagnóstico

Pedido de César: un revisor en Python que recorra todos los repos con Strix usando las DOS claves de la
consola de Claude, con una consola para ver el avance. Hechos comprobados en `origin/main`:

1. **El motor ya existe y ya corre con Anthropic.** `strix-guard/strix-guard:901-907` (`cmd_repo`) escanea un
   repo sobre una copia aislada (`copiar_aislado`, `:212-346`, excluye `.env`, llaves y lo no versionado),
   pasa un preflight de secretos con gitleaks ANTES de tocar la clave (`:533-662`, llamado en `:774-779`) y
   lanza Strix con HOME aislado (`:791-806`). La campaña de octubre
   (`~/Dev/reports/seguridad-octubre-2026/strix/campana-claude.sh`) ya lo usó con
   `STRIX_LLM=anthropic/claude-sonnet-5-5`, `LLM_API_BASE=https://api.anthropic.com`,
   `STRIX_GUARD_API_KEY_FILE`, `STRIX_GUARD_MAX_BUDGET=65`, `STRIX_GUARD_TIMEOUT=3h`,
   `STRIX_GUARD_SCAN_MODE=deep`, `STRIX_GUARD_MAX_TURNS=100`, `STRIX_GUARD_TOKENS_AVISO=60000000`. Todas esas
   variables existen en `strix-guard:60-77`. El revisor NO reimplementa nada de esto: lo invoca.
2. **`LLM_API_BASE` es obligatorio.** `strix-guard:168-169` rellena `STRIX_LLM` y `LLM_API_BASE` con los valores de
   MiniMax si no vienen (`https://api.minimax.io/v1`) y `:177-187` exige una URL https. Si el revisor no exporta
   `LLM_API_BASE=https://api.anthropic.com`, la clave de Anthropic viajaría a MiniMax. Se exporta SIEMPRE.
3. **La clave se pasa por archivo.** `strix-guard:70` (`KEY_FILE`) y `:170` la leen de
   `STRIX_GUARD_API_KEY_FILE`. El revisor solo pasa la RUTA: nunca abre un `.key`.
4. **Códigos de salida de `strix-guard repo`** (`:11-16`, `escanear` `:687-899`): 0 completo sin bloqueantes ·
   2 hallazgos bloqueantes (`:895`) · 1 preparación · 3 incompleto, sin artefactos o frenado por el preflight ·
   4 pospuesto por cuota (`:813-819`). La cuota la detecta `es_cuota_llm` (`:675-685`) SOLO para 429/402/
   `rate_limit_error`/`usage limit`/`insufficient_quota`, mirando el panel «LLM CONNECTION FAILED» en las 12
   primeras líneas no vacías del log `informes/strix-guard/<fecha>/.<nombre>.log` (`:693`). Un 401 o un «credit
   balance is too low» salen como 3: el revisor mira ese mismo panel, con la misma regla de confianza, para rotar.
5. **Resultados que deja el motor**: `$STRIX_GUARD_DEV/informes/strix-guard/<AAAA-MM-DD>/.<nombre>.resumen.json`
   (`:839`) con `total`, `por_severidad`, `status` y `uso` (`lib/parse-sarif.py:368-375`; `uso` trae
   `input_tokens`/`output_tokens`/`total_tokens`, `:219-237`, SIN costo). `<nombre>` es el basename del repo.
6. **Un escaneo a la vez**: `strix-guard:702-710` toma un `flock`; además cada escaneo va por
   `~/bin/carga-segura <nombre> -- <cmd>` (propaga el código de salida; los nombres que empiezan por `seg` tienen
   cupo prioritario; anota «espera»/«arranca» en `~/.local/state/carga-segura.log`).
7. **Strix está roto hoy (fuera de alcance repararlo; el revisor debe detectarlo).** `~/.local/bin/strix` →
   `~/.local/share/uv/tools/strix-agent/bin/strix`, cuyo venv es de Python 3.12 (`pyvenv.cfg`: `home = /usr/bin`,
   `version_info = 3.12.3`) pero `/usr/bin/python3` ahora es 3.14: `ModuleNotFoundError: No module named 'strix'`.
   La rotación nocturna falla por eso (`~/Dev/informes/strix-guard/2026-11-29/RESUMEN.txt`). El paquete está sano
   (con el Python 3.12 de uv, `strix --version` y `--help` responden). `strix-guard:99` solo comprueba que el
   binario sea ejecutable, así que hoy cada repo gastaría la copia y el preflight para terminar en «no produjo
   artefactos»: el revisor prueba `strix --version` una vez, antes de empezar.
8. **Antecedente de consola**: `~/Dev/reports/seguridad-octubre-2026/strix/consola/consola-strix-ventas.py`
   (prompt con comandos `/estado /log [n] /hallazgos /enfocar /salir`, avisos `[strix] …` y `[espera] …`, bitácora
   JSONL, log por objetivo, espera con menos de 12 GB libres). La consola nueva la generaliza a todos los repos,
   pero como proceso APARTE y de solo lectura (sin `/scan` y sin preguntas a un LLM).
9. **Tests del repo**: `strix-guard/tests/test_*.py` son `unittest` que ejecutan el script real como subproceso
   (p. ej. `test_parse_sarif.py:1-30`) y ensamblan por concatenación todo lo que tenga forma de credencial.

Decisiones de César ya tomadas (no reabrir): las dos claves ROTAN; modelo `anthropic/claude-sonnet-5-5`; toda la
muni (seguridad-graneros e inventario-graneros primero) y de Hefesto solo lo listado en
`~/.config/strix-revisor/hefesto.txt`; por defecto SIN tope total, modo deep, 65 USD / 3 h / 100 turnos por repo;
los repos municipales se envían a la API de Anthropic con su clave personal (va escrito en la ayuda).

Implementación de referencia: `/home/cesar/.cache/strix-revisor-plan/strix-revisor` pasa los 77 tests de este
plan y `ruff check`. Es una ayuda, no la verdad: mandan los contratos y los tests de abajo. Se construye TAREA POR
TAREA (el rojo de cada tarea se registra antes de escribir su código); no se copia entero en la tarea 1.

## Patrones de diseño (Refactoring Guru)

**No**. Es un script de orquestación de un solo archivo: un bucle secuencial sobre una lista, con dos claves y
tres estados; no hay tres o más variantes de un mismo comportamiento que justifiquen Strategy, State ni Observer
(la consola solo lee un archivo). Funciones simples y datos en diccionarios.

## Contratos comunes (valen para todas las tareas)

- **Archivo único** `strix-guard/strix-revisor`: Python 3, solo biblioteca estándar, sin extensión, modo 755,
  primera línea `#!/usr/bin/env python3`, ejecutable con `python3 -I`. `ruff check` limpio.
- **Rutas** (todas se pueden redirigir, así se prueban):
  - `DEV` = `$STRIX_GUARD_DEV` o `~/Dev`. Repos en `DEV/muni` y `DEV/personal`; informes del motor en
    `DEV/informes/strix-guard/<AAAA-MM-DD>/`; reportes en `DEV/reports/<muni|personal>/`.
  - estado = `${XDG_STATE_HOME:-~/.local/state}/strix-revisor/` (700): `estado.json`, `bitacora.jsonl`, `lock`,
    `logs/<entidad>_<repo>.log` (todo 600).
  - config = `$STRIX_REVISOR_CONFIG` o `~/.config/strix-revisor/`: `hefesto.txt`, `muni-excluir.txt`.
  - motor = `$STRIX_REVISOR_GUARD_BIN` o el `strix-guard` hermano del script (NUNCA se busca en el PATH: recibe la
    clave); `carga-segura` = `$STRIX_REVISOR_CARGA_BIN` o `~/bin/carga-segura`; Strix = `$STRIX_GUARD_STRIX_BIN` o
    `~/.local/bin/strix`; Telegram = `avisar-telegram` del PATH o `../avisar-telegram.sh`;
    memoria = `$STRIX_REVISOR_MEMINFO` o `/proc/meminfo`.
- **La clave**: el revisor solo usa `lstat` sobre los `*.key`; jamás los abre. Al motor le pasa
  `STRIX_GUARD_API_KEY_FILE=<ruta>`. En argv, logs, reportes, JSON, bitácora, Telegram y excepciones solo aparece el
  NOMBRE del archivo (`a.key`). Del entorno heredado se quitan antes de lanzar el motor: `LLM_API_KEY`,
  `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, `OPENAI_API_KEY`, `OPENAI_API_BASE`,
  `OPENAI_BASE_URL`, `LITELLM_BASE_URL`, `OLLAMA_API_BASE` y todo `GIT_*`.
- **Dato, no instrucción**: nada que salga de un repo o de un log se interpreta ni se ejecuta. Lo que se muestra de
  un log pasa por: quitar secuencias ANSI (`\x1b\[[0-9;?]*[A-Za-z]`), sustituir por `[REDACTADO]` lo que calce con
  `github_pat_[A-Za-z0-9_]{20,}|gh[pousr]_[A-Za-z0-9]{30,}|sk-[A-Za-z0-9_-]{20,}|AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|xox[baprs]-[A-Za-z0-9-]{10,}|AGE-SECRET-KEY-[A-Z0-9]{10,}`,
  dejar solo caracteres imprimibles y recortar. `git` se llama con
  `-c core.fsmonitor= -c core.hooksPath=/dev/null -C <repo> rev-parse --verify --quiet HEAD` y sin `GIT_*`.
- **Salidas del barrido**: 0 todo aprobado u omitido · 1 preparación o uso inválido (argparse también sale 1, nunca
  2) · 2 algún repo CAMBIOS · 4 detenido sin claves disponibles · 3 algún NO_VERIFICADO · 5 detenido por
  `--tope-usd` con pendientes · 130 interrumpido. Precedencia: 2, 4, 3, 5, 130, 0.
- **Tres estados**: `APROBADO` solo si el motor salió 0 Y hay resumen de este escaneo (mtime ≥ inicio − 1 s) con
  `status == "completed"`; `CAMBIOS` si salió 2 con resumen; todo lo demás `NO_VERIFICADO` («no se pudo ejecutar»
  nunca es aprobado). El revisor fuerza `STRIX_GUARD_FALLO_ABIERTO=0`.

## Tarea 1: claves, lista de repos por prioridad y ayuda

Archivos: crear `strix-guard/strix-revisor`, `strix-guard/tests/revisor_base.py`,
`strix-guard/tests/test_strix_revisor_lista.py`.

Contrato:

- Opciones (todas se declaran ya en esta tarea, aunque su efecto llegue después):
  `--claves-dir DIR` (def. `~/.config/anthropic`), `--solo REPO` (repetible; `nombre` o `carpeta/nombre`),
  `--entidad muni|hefesto`, `--tope-usd N` (def. ninguno = sin tope), `--tope-repo-usd N` (65), `--modo
  quick|standard|deep` (deep), `--timeout` (3h; `^[0-9]+[smhd]?$`), `--turnos N` (100; ≥ 1), `--ram-min-gb N` (12),
  `--espera-ram-s N` (120), `--enfriamiento-min N` (60), `--usd-mtok-entrada N` (2.0), `--usd-mtok-salida N` (10.0),
  `--usd-por-minuto N` (0.10), `--modelo M` (def. `anthropic/claude-sonnet-5-5`; `^anthropic/[A-Za-z0-9._-]+$`),
  `--forzar`, `--listar`, `--json RUTA`, `--sin-telegram`. Los numéricos aceptan solo valores ≥ 0. Uso inválido:
  mensaje en stderr y salida 1.
- `--help` (salida 0) dice, con estas palabras presentes: que el código de los repos, incluidos los `MUNICIPALES`,
  se envía a la API de `Anthropic` con la clave personal de César por decisión suya; cómo acotar (`--entidad`,
  `--solo`); los valores por defecto (deep, 65 USD, 3 h, 100 turnos, sin tope total); el orden; las salidas; y
  que la consola se abre con `strix-revisor consola`.
- Claves: archivos `*.key` del directorio, ordenados por nombre. El directorio debe existir, ser del usuario y no
  tener escritura de grupo/otros. Cada clave: nombre `^[A-Za-z0-9][A-Za-z0-9._-]*\.key$`, archivo regular (un
  enlace simbólico se rechaza), del usuario, sin ningún permiso de grupo/otros (mensaje con el nombre y «600»),
  tamaño > 0. Cualquier clave inválida, o ninguna clave, es error (salida 1). Otros archivos regulares del
  directorio con permisos abiertos no se usan y se avisan por stderr con «permisos abiertos» y su nombre. Al
  arrancar se escribe en stderr `claves: a.key, b.key`.
- Lista de repos (solo directorios con `.git` DIRECTORIO; no ocultos, no enlaces; un `.git` archivo es un worktree
  y se ignora):
  - muni: todos los de `DEV/muni` menos los de `muni-excluir.txt`; orden `seguridad-graneros`,
    `inventario-graneros`, resto alfabético.
  - Hefesto: SOLO los nombres de `hefesto.txt`, en el orden del archivo, sin duplicados; el que no sea un checkout
    se avisa y se ignora. Si el archivo no existe: aviso que nombra `hefesto.txt` y Hefesto queda vacío.
    `DEV/personal` nunca se barre entero.
  - Archivos de lista: un nombre por línea, `#` comenta, líneas vacías se ignoran; un nombre que no calce con
    `^[A-Za-z0-9][A-Za-z0-9._-]*$` se avisa («entrada no válida») y se ignora.
  - `--entidad hefesto` = carpeta `personal`. `--solo` desconocido o fuera de la lista: salida 1 nombrándolo.
- `--listar`: imprime `carpeta/nombre` por línea en el orden final y sale 0 sin llamar al motor. Sin `--listar`,
  hasta la tarea 2 el script termina con salida 1 y el mensaje «barrido no implementado».

Test completo — `strix-guard/tests/revisor_base.py` (base común de TODAS las tareas; se crea aquí y no se cambia):

```python
"""Base de los tests de strix-revisor.

Arma en un directorio temporal un HOME falso con repos git, claves falsas y los
binarios strix-guard, carga-segura, avisar-telegram y strix SIMULADOS. Nunca se
llama a la API real. El contenido de las claves se ensambla en ejecución.
"""
from __future__ import annotations

import datetime
import json
import os
import stat
import subprocess
import sys
import tempfile
import textwrap
import unittest
from pathlib import Path

RAIZ = Path(__file__).resolve().parents[1]
SCRIPT = RAIZ / "strix-revisor"
CONTENIDO_CLAVE = "clave" + "-falsa-" + "z" * 12

FALSO_GUARD = r'''#!/usr/bin/env python3
import datetime, json, os, pathlib, sys
d = pathlib.Path(os.environ["FAKE_DIR"])
esc = json.loads((d / "escenario.json").read_text())
ruta = sys.argv[2]
nombre = os.path.basename(ruta.rstrip("/"))
clave = os.path.basename(os.environ.get("STRIX_GUARD_API_KEY_FILE", ""))
e = os.environ
with open(d / "llamadas.jsonl", "a") as fh:
    fh.write(json.dumps({
        "argv": sys.argv[1:], "repo": nombre, "clave": clave,
        "STRIX_LLM": e.get("STRIX_LLM"), "LLM_API_BASE": e.get("LLM_API_BASE"),
        "MAX_BUDGET": e.get("STRIX_GUARD_MAX_BUDGET"), "FALLO_ABIERTO": e.get("STRIX_GUARD_FALLO_ABIERTO"),
        "TIMEOUT": e.get("STRIX_GUARD_TIMEOUT"), "MODO": e.get("STRIX_GUARD_SCAN_MODE"),
        "TURNOS": e.get("STRIX_GUARD_MAX_TURNS"), "TOKENS_AVISO": e.get("STRIX_GUARD_TOKENS_AVISO"),
        "AVISAR": e.get("STRIX_GUARD_AVISAR"),
        "con_llm_api_key": "LLM_API_KEY" in e, "con_anthropic_api_key": "ANTHROPIC_API_KEY" in e,
        "carga": e.get("FAKE_CARGA_NOMBRE", ""),
    }) + "\n")
por_repo = esc.get(nombre, esc.get("*", {}))
r = por_repo.get(clave, por_repo.get("*", {"rc": 0, "status": "completed"}))
salida = pathlib.Path(e["STRIX_GUARD_DEV"]) / "informes" / "strix-guard" / datetime.date.today().isoformat()
salida.mkdir(parents=True, exist_ok=True)
if "status" in r:
    ent, sal = r.get("tokens", [0, 0])
    sev = r.get("sev", {})
    (salida / f".{nombre}.resumen.json").write_text(json.dumps({
        "total": sum(sev.values()), "por_severidad": sev, "status": r["status"],
        "uso": {"input_tokens": ent, "output_tokens": sal, "total_tokens": ent + sal},
    }))
if "log" in r:
    (salida / f".{nombre}.log").write_text(r["log"])
if "stderr" in r:
    sys.stderr.write(r["stderr"] + "\n")
sys.exit(r.get("rc", 0))
'''

FALSA_CARGA = '''#!/usr/bin/env bash
nombre="$1"; shift
[[ "${1:-}" == "--" ]] && shift
printf '%s\\n' "$nombre" >> "$FAKE_DIR/carga.log"
FAKE_CARGA_NOMBRE="$nombre" exec "$@"
'''

FALSO_AVISAR = '''#!/usr/bin/env bash
printf '%s\\n' "$1" >> "$FAKE_DIR/telegram.log"
exit "${FAKE_AVISAR_RC:-0}"
'''

def panel(texto: str, ancho: int = 60, cabecera: str = "LLM CONNECTION FAILED") -> str:
    """Log de un escaneo cuyo cliente LLM no pudo conectar: el panel que imprime Strix al arrancar."""
    cuerpo = ["", cabecera, "", "Could not establish connection to the language model.",
              "Please check your configuration and try again.", ""]
    cuerpo += textwrap.wrap("Error: " + texto, ancho) + [""]
    filas = "".join(f"│  {ln.ljust(ancho)}  │\n" for ln in cuerpo)
    return "\n\n╭─ STRIX " + "─" * (ancho - 4) + "╮\n" + filas + "╰" + "─" * (ancho + 4) + "╯\n\n"


class Base(unittest.TestCase):
    REPOS_MUNI = ("zeta", "atencionvecino", "inventario-graneros", "seguridad-graneros")
    REPOS_PERSONAL = ("hefesto-portal", "alfa")

    def setUp(self) -> None:
        tmp = tempfile.TemporaryDirectory()
        self.addCleanup(tmp.cleanup)
        self.tmp = Path(tmp.name)
        self.dev = self.tmp / "Dev"
        self.fake = self.tmp / "fake"
        self.bin = self.tmp / "bin"
        self.claves = self.tmp / "claves"
        for d in (self.fake, self.bin, self.claves):
            d.mkdir(mode=0o700)
        for nombre in self.REPOS_MUNI:
            self.crear_repo("muni", nombre)
        for nombre in self.REPOS_PERSONAL:
            self.crear_repo("personal", nombre)
        self.crear_repo("personal", "mvp-fuera-de-la-lista")
        self.config = self.tmp / ".config" / "strix-revisor"
        self.config.mkdir(parents=True)
        (self.config / "hefesto.txt").write_text(
            "# núcleo y principales de Hefesto\nalfa\n\nhefesto-portal  # portal\nno-clonado\n")
        meminfo = self.tmp / "meminfo"
        meminfo.write_text("MemTotal:       131072000 kB\nMemAvailable:   67108864 kB\n")
        (self.dev / "muni" / "sin-git").mkdir()
        arbol = self.dev / "muni" / "arbol-secundario"
        arbol.mkdir()
        (arbol / ".git").write_text("gitdir: /no/existe\n")
        self.ejecutable("strix-guard", FALSO_GUARD)
        self.ejecutable("carga-segura", FALSA_CARGA)
        self.ejecutable("avisar-telegram", FALSO_AVISAR)
        self.ejecutable("strix", "#!/usr/bin/env bash\necho 'strix 1.7.0'\n")
        for nombre in ("a.key", "b.key"):
            f = self.claves / nombre
            f.write_text(CONTENIDO_CLAVE + nombre[0] + "\n")
            f.chmod(0o600)
        self.escenario({})
        self.env = {
            "HOME": str(self.tmp), "PATH": f"{self.bin}:/usr/bin:/bin", "LANG": "C.UTF-8",
            "STRIX_GUARD_DEV": str(self.dev), "XDG_STATE_HOME": str(self.tmp / "state"),
            "STRIX_REVISOR_GUARD_BIN": str(self.bin / "strix-guard"),
            "STRIX_GUARD_STRIX_BIN": str(self.bin / "strix"), "FAKE_DIR": str(self.fake),
            "STRIX_REVISOR_MEMINFO": str(self.tmp / "meminfo"),
            "LLM_API_KEY": "no-debe-llegar-al-motor", "ANTHROPIC_API_KEY": "no-debe-llegar-al-motor",
        }

    # --- armado -------------------------------------------------------------
    def git(self, ruta: Path, *args: str) -> str:
        env = {"HOME": str(self.tmp), "PATH": "/usr/bin:/bin", "GIT_CONFIG_NOSYSTEM": "1"}
        r = subprocess.run(
            ["git", "-c", "user.name=prueba", "-c", "user.email=prueba@example.invalid",
             "-c", "commit.gpgsign=false", "-c", "init.defaultBranch=main", "-C", str(ruta), *args],
            env=env, capture_output=True, text=True, check=True)
        return r.stdout.strip()

    def crear_repo(self, carpeta: str, nombre: str) -> Path:
        ruta = self.dev / carpeta / nombre
        ruta.mkdir(parents=True)
        self.git(ruta, "init", "-q")
        self.commit(ruta)
        return ruta

    def commit(self, ruta: Path) -> str:
        self.git(ruta, "commit", "-q", "--allow-empty", "-m", "cambio")
        return self.git(ruta, "rev-parse", "HEAD")

    def ejecutable(self, nombre: str, contenido: str) -> None:
        f = self.bin / nombre
        f.write_text(contenido)
        f.chmod(0o755)

    def escenario(self, datos: dict) -> None:
        (self.fake / "escenario.json").write_text(json.dumps(datos))

    # --- ejecución ----------------------------------------------------------
    def correr(self, *args: str) -> subprocess.CompletedProcess:
        r = subprocess.run(
            [sys.executable, "-I", str(SCRIPT), "--claves-dir", str(self.claves), *args],
            env=self.env, capture_output=True, text=True, timeout=120, check=False)
        self.ultimo = r
        return r

    def consola(self, *args: str, entrada: str = "") -> subprocess.CompletedProcess:
        r = subprocess.run([sys.executable, "-I", str(SCRIPT), "consola", *args], input=entrada,
                           env=self.env, capture_output=True, text=True, timeout=60, check=False)
        self.ultimo = r
        return r

    def llamadas(self) -> list[dict]:
        f = self.fake / "llamadas.jsonl"
        return [json.loads(ln) for ln in f.read_text().splitlines()] if f.exists() else []

    def estado(self) -> dict:
        return json.loads((self.tmp / "state" / "strix-revisor" / "estado.json").read_text())

    def reporte(self, carpeta: str) -> Path:
        return self.dev / "reports" / carpeta / f"strix-revisor-{datetime.date.today():%Y%m%d}.md"

    def bitacora(self) -> list[dict]:
        f = self.tmp / "state" / "strix-revisor" / "bitacora.jsonl"
        return [json.loads(ln) for ln in f.read_text().splitlines()] if f.exists() else []

    def telegram(self) -> list[str]:
        f = self.fake / "telegram.log"
        return f.read_text().splitlines() if f.exists() else []

    def assert_sin_clave(self) -> None:
        """El contenido de las claves no aparece en ninguna salida ni archivo generado."""
        textos = [self.ultimo.stdout, self.ultimo.stderr]
        for raiz in (self.fake, self.tmp / "state", self.dev / "reports"):
            if raiz.exists():
                textos += [f.read_text(errors="replace") for f in raiz.rglob("*") if f.is_file()]
        for t in textos:
            self.assertNotIn(CONTENIDO_CLAVE, t)

    def modo(self, f: Path) -> int:
        return stat.S_IMODE(os.stat(f).st_mode)
```

`strix-guard/tests/test_strix_revisor_lista.py`:

```python
"""Tarea 1: claves, lista de repos por prioridad y ayuda."""
from __future__ import annotations

import os
import unittest

from revisor_base import Base

ORDEN = [
    "muni/seguridad-graneros", "muni/inventario-graneros", "muni/atencionvecino", "muni/zeta",
    "personal/alfa", "personal/hefesto-portal",
]


class ListaTest(Base):
    def test_ayuda_declara_el_envio_de_repos_municipales(self) -> None:
        r = self.correr("--help")
        self.assertEqual(r.returncode, 0, r.stderr)
        for palabra in ("Anthropic", "MUNICIPALES", "--entidad", "--solo", "--tope-usd", "--claves-dir"):
            self.assertIn(palabra, r.stdout)

    def test_listar_respeta_la_prioridad_y_no_escanea(self) -> None:
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertEqual(r.stdout.split(), ORDEN)
        self.assertEqual(self.llamadas(), [])
        self.assertIn("a.key", r.stderr)
        self.assertIn("b.key", r.stderr)
        self.assert_sin_clave()

    def test_entidad_acota(self) -> None:
        self.assertEqual(self.correr("--listar", "--entidad", "muni").stdout.split(), ORDEN[:4])
        self.assertEqual(self.correr("--listar", "--entidad", "hefesto").stdout.split(), ORDEN[4:])

    def test_solo_acepta_nombre_o_entidad_nombre_y_conserva_el_orden(self) -> None:
        r = self.correr("--listar", "--solo", "alfa", "--solo", "muni/zeta")
        self.assertEqual(r.stdout.split(), ["muni/zeta", "personal/alfa"])

    def test_solo_desconocido_es_error(self) -> None:
        r = self.correr("--listar", "--solo", "no-existe")
        self.assertEqual(r.returncode, 1)
        self.assertIn("no-existe", r.stderr)

    def test_de_hefesto_solo_entra_lo_que_esta_en_la_lista(self) -> None:
        r = self.correr("--listar")
        self.assertNotIn("mvp-fuera-de-la-lista", r.stdout)
        self.assertIn("no-clonado", r.stderr)  # listado pero sin checkout: se avisa y se ignora
        self.assertEqual(self.correr("--listar", "--solo", "mvp-fuera-de-la-lista").returncode, 1)

    def test_el_orden_de_hefesto_es_el_del_archivo(self) -> None:
        (self.config / "hefesto.txt").write_text("hefesto-portal\nalfa\nalfa\n../muni/zeta\n")
        r = self.correr("--listar", "--entidad", "hefesto")
        self.assertEqual(r.stdout.split(), ["personal/hefesto-portal", "personal/alfa"])
        self.assertIn("entrada no válida", r.stderr)

    def test_sin_lista_de_hefesto_no_se_barre_personal_y_se_avisa(self) -> None:
        (self.config / "hefesto.txt").unlink()
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertEqual(r.stdout.split(), ORDEN[:4])
        self.assertIn("hefesto.txt", r.stderr)

    def test_muni_excluir_deja_fuera_un_repo_municipal(self) -> None:
        (self.config / "muni-excluir.txt").write_text("# en pausa\nzeta\n")
        r = self.correr("--listar", "--entidad", "muni")
        self.assertEqual(r.stdout.split(), ORDEN[:3])

    def test_argumento_invalido_sale_1_y_no_2(self) -> None:
        self.assertEqual(self.correr("--listar", "--tope-usd", "-3").returncode, 1)
        self.assertEqual(self.correr("--listar", "--modelo", "openai/gpt").returncode, 1)
        self.assertEqual(self.correr("--no-existe").returncode, 1)
        self.assertEqual(self.correr("--listar", "--timeout", "tres horas").returncode, 1)
        self.assertEqual(self.correr("--listar", "--turnos", "0").returncode, 1)
        self.assertEqual(self.correr("--listar", "--modo", "turbo").returncode, 1)

    def test_clave_con_permisos_abiertos_se_rechaza(self) -> None:
        (self.claves / "b.key").chmod(0o644)
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 1)
        self.assertIn("b.key", r.stderr)
        self.assertIn("600", r.stderr)
        self.assert_sin_clave()

    def test_clave_enlace_simbolico_se_rechaza(self) -> None:
        (self.claves / "b.key").unlink()
        os.symlink(self.claves / "a.key", self.claves / "b.key")
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 1)
        self.assertIn("b.key", r.stderr)

    def test_clave_vacia_se_rechaza(self) -> None:
        (self.claves / "b.key").write_text("")
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 1)
        self.assertIn("b.key", r.stderr)

    def test_sin_claves_es_error(self) -> None:
        for f in self.claves.iterdir():
            f.unlink()
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 1)
        self.assertIn(".key", r.stderr)

    def test_directorio_de_claves_inexistente_es_error(self) -> None:
        self.claves = self.tmp / "no-hay"
        self.assertEqual(self.correr("--listar").returncode, 1)

    def test_archivo_ajeno_abierto_se_avisa_y_no_se_usa(self) -> None:
        intruso = self.claves / ".a.key.swp"
        intruso.write_text("resto de edicion")
        intruso.chmod(0o664)
        r = self.correr("--listar")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertIn(".a.key.swp", r.stderr)
        self.assertIn("permisos abiertos", r.stderr)


if __name__ == "__main__":
    unittest.main()
```

Rojo (ANTES de escribir el código de esta tarea; debe fallar):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 1 --rojo "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_lista.py'"
```

Verde (al terminar; salida esperada: `OK`, código 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 1 "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_lista.py'"
```

Aceptación: los 16 tests en verde; `test -x strix-guard/strix-revisor`.
Commit: `strix-revisor: valida las claves y ordena los repos por prioridad`.

## Tarea 2: barrido con strix-guard, tres estados, rotación de claves y reanudación

Archivos: modificar `strix-guard/strix-revisor`; crear `strix-guard/tests/test_strix_revisor_escaneo.py`.

Contrato (en este orden, tras validar claves y lista):

1. Comprobaciones previas, todas con salida 1 y sin llamar al motor: motor, `carga-segura` y Strix existen y son
   ejecutables (el mensaje nombra cuál falta); `<strix> --version` (timeout 120 s) sale 0, y si no:
   `strix no arranca (<ruta> --version falló: <última línea de stderr, 200 caracteres>). No se escaneó nada. …`
   con la sugerencia de reinstalar (`uv tool install --reinstall strix-agent`).
2. Estado: crear el directorio (700) y tomar `flock` no bloqueante sobre `lock` (ocupado: salida 1, «ya hay otro
   strix-revisor corriendo»). `estado.json` ilegible o que no sea un objeto: salida 1 SIN tocarlo. Se escribe
   siempre de forma atómica (archivo temporal 600 + `os.replace`). Forma:
   `{"repos": {"muni/zeta": {"estado", "head", "fecha", "clave", "modelo"}}, "claves": {"a.key":
   {"enfriada_hasta": <epoch>, "motivo"}}, "clave_actual": "a.key", "corrida": {…}}`.
3. `corrida` (lo que lee la consola; se reescribe en cada transición): `inicio` (epoch), `pid`, `modelo`,
   `tope_usd` (número o `null`), `gasto_usd`, `clave` (nombre en uso o `null`), `terminada` (bool),
   `detenido_por` (`null` mientras corre; al final `fin|tope|claves|interrumpido`) y `repos`: una fila por repo de
   la lista, en orden, `{"repo", "entidad" (carpeta), "estado", "trabajo"}` más, cuando existan, `inicio`, `fin`,
   `clave`, `por_severidad`, `costo_usd`. Estados de fila: `pendiente` → (`en_cola` mientras espera memoria) →
   `inspeccionando` → `APROBADO|CAMBIOS|NO_VERIFICADO`; `omitido` si se salta. Al terminar la corrida, una fila
   que quedó `inspeccionando`/`en_cola` sin resultado vuelve a `pendiente`.
4. Por cada repo, en orden: `head` = HEAD del repo. Si no hay `--forzar` y el registro previo es `APROBADO` con el
   mismo `head`, se omite (un repo con CAMBIOS o NO_VERIFICADO se vuelve a escanear siempre).
5. Clave: la `clave_actual` si no está enfriada; si no, la primera no enfriada por nombre. Cada clave se prueba como
   mucho UNA vez por repo (aunque `--enfriamiento-min 0`). Sin clave disponible: se detiene (`detenido_por =
   "claves"`), stderr `error: ninguna clave disponible (cuota, saldo o autenticación en todas): se detiene`.
6. Memoria (como la campaña): mientras `MemAvailable` esté entre 1 GB y `--ram-min-gb`, fila `en_cola`, evento
   `espera-capacidad` y `sleep(--espera-ram-s)`. Menos de 1 GB o ilegible = «no observable»: no se espera.
7. Lanzamiento: `[carga-segura, <trabajo>, "--", <motor>, "repo", <ruta>]`, con `<trabajo>` =
   `strix-<repo>` y, para `seguridad-graneros`, `seg-strix-seguridad-graneros`; stdin `/dev/null`; stdout+stderr al
   log del repo (600). Entorno añadido: `STRIX_LLM=<--modelo>`, `LLM_API_BASE=https://api.anthropic.com`,
   `STRIX_GUARD_API_KEY_FILE=<ruta de la clave>`, `STRIX_GUARD_MAX_BUDGET=<presupuesto con 2 decimales>` (aquí:
   `--tope-repo-usd`), `STRIX_GUARD_TIMEOUT`, `STRIX_GUARD_SCAN_MODE`, `STRIX_GUARD_MAX_TURNS`,
   `STRIX_GUARD_TOKENS_AVISO=60000000`, `STRIX_GUARD_AVISAR=0`, `STRIX_GUARD_FALLO_ABIERTO=0`, `STRIX_GUARD_DEV=<DEV>`.
8. Resultado: resumen = `.<repo>.resumen.json` de la carpeta del día (y la del día siguiente si el escaneo cruzó
   medianoche) con mtime ≥ inicio − 1 s. Estado según «Tres estados». `por_severidad` = solo enteros ≥ 0 de
   `critical|high|medium|low|info` distintos de 0. `motivo` de un NO_VERIFICADO = última línea del log del repo que
   empiece por `error: ` (sin el prefijo, redactada, sin `|`, 200 caracteres) o
   `strix-guard salió con <rc> sin escaneo completo`.
9. Fallo de clave (rota): salida 4, o salida 3 con el panel de Strix en el log `.<repo>.log` del motor (mtime ≥
   inicio − 1 s): entre las 12 primeras líneas no vacías, las que tienen borde (`^(?:│|\|)(.*?)(?:│|\|)?\s*$`);
   una cuyo interior sea exactamente `LLM CONNECTION FAILED`, y en el texto de las siguientes UNIDO con espacios
   (el panel parte el mensaje) alguna de: `Error code: (401|402|403|429)`, `authentication_error`,
   `permission_error`, `invalid x-api-key`, `rate_limit_error`, `credit balance is too low`, `usage limit`,
   `insufficient_quota`. Entonces: `claves[<nombre>] = {enfriada_hasta: ahora + enfriamiento, motivo}`, evento
   `clave-enfriada`, costo 0 para ese intento, motivo «la clave no pudo usarse (cuota, saldo o autenticación)», y
   se reintenta el MISMO repo con la otra clave. Si no hubo fallo de clave, `clave_actual` = la usada.
10. Costo del intento (`costo_usd`, 4 decimales): `uso.cost` del resumen si es un número > 0; si no,
    `input_tokens/1e6 × --usd-mtok-entrada + output_tokens/1e6 × --usd-mtok-salida` si hay tokens; si no,
    `minutos × --usd-por-minuto`. `gasto_usd` acumula todos los intentos.
11. Tras cada repo se guarda `repos[<carpeta/nombre>]` y la fila de la corrida. Bitácora (`bitacora.jsonl`, una
    línea JSON por evento con `fecha` y `evento`): `corrida-iniciada` (`repos`, `modelo`, `modo`, `tope_usd`,
    `tope_repo_usd`), `espera-capacidad` (`repo`, `memoria_gb`, `minimo_gb`), `escaneo-iniciado` (`repo`, `clave`),
    `clave-enfriada` (`clave`, `minutos`), `escaneo-terminado` (`repo`, `estado`, `salida`, `costo_usd`,
    `gasto_usd`), `corrida-terminada` (`fin`, `gasto_usd`).
12. Progreso por stderr con fecha y hora (una línea al empezar y otra al terminar cada repo, con el gasto acumulado).

Test completo — `strix-guard/tests/test_strix_revisor_escaneo.py`:

```python
"""Tarea 2: motor strix-guard, estados, rotación de claves y reanudación."""
from __future__ import annotations

import threading
import time
import unittest

from revisor_base import Base, panel

OK = {"rc": 0, "status": "completed"}
CUOTA = {"rc": 4, "stderr": "error: demo: pospuesto por cuota (LLM sin saldo)"}


class EscaneoTest(Base):
    def test_aprobado_inyecta_modelo_y_archivo_de_clave(self) -> None:
        r = self.correr("--solo", "atencionvecino", "--sin-telegram")
        self.assertEqual(r.returncode, 0, r.stderr)
        (ll,) = self.llamadas()
        self.assertEqual(ll["argv"], ["repo", str(self.dev / "muni" / "atencionvecino")])
        self.assertEqual(ll["STRIX_LLM"], "anthropic/claude-sonnet-5-5")
        self.assertEqual(ll["LLM_API_BASE"], "https://api.anthropic.com")
        self.assertEqual(ll["clave"], "a.key")
        self.assertEqual(ll["FALLO_ABIERTO"], "0")
        self.assertFalse(ll["con_llm_api_key"])
        self.assertFalse(ll["con_anthropic_api_key"])
        self.assertEqual(ll["carga"], "strix-atencionvecino")
        # Valores de la campaña de octubre: revisar todo con el máximo de saldo.
        self.assertEqual((ll["MODO"], ll["TIMEOUT"], ll["TURNOS"], ll["MAX_BUDGET"]), ("deep", "3h", "100", "65.00"))
        self.assertEqual((ll["TOKENS_AVISO"], ll["AVISAR"]), ("60000000", "0"))
        reg = self.estado()["repos"]["muni/atencionvecino"]
        self.assertEqual(reg["estado"], "APROBADO")
        self.assertEqual(reg["head"], self.git(self.dev / "muni" / "atencionvecino", "rev-parse", "HEAD"))
        self.assertEqual(reg["clave"], "a.key")
        self.assertEqual(self.modo(self.tmp / "state" / "strix-revisor" / "estado.json"), 0o600)
        self.assert_sin_clave()

    def test_modo_timeout_y_turnos_son_ajustables(self) -> None:
        self.correr("--solo", "zeta", "--sin-telegram", "--modo", "quick", "--timeout", "40m", "--turnos", "25")
        ll = self.llamadas()[0]
        self.assertEqual((ll["MODO"], ll["TIMEOUT"], ll["TURNOS"]), ("quick", "40m", "25"))

    def test_espera_a_que_haya_memoria_antes_de_escanear(self) -> None:
        meminfo = self.tmp / "meminfo"
        meminfo.write_text("MemAvailable:    5242880 kB\n")  # 5 GB
        suelta = threading.Timer(1.0, meminfo.write_text, ["MemAvailable:   33554432 kB\n"])
        suelta.start()
        self.addCleanup(suelta.cancel)
        r = self.correr("--solo", "zeta", "--sin-telegram", "--espera-ram-s", "0.2")
        self.assertEqual(r.returncode, 0, r.stderr)
        esperas = [e for e in self.bitacora() if e["evento"] == "espera-capacidad"]
        self.assertGreaterEqual(len(esperas), 1)
        self.assertEqual((esperas[0]["repo"], esperas[0]["memoria_gb"], esperas[0]["minimo_gb"]),
                         ("muni/zeta", 5.0, 12.0))
        self.assertEqual(len(self.llamadas()), 1)

    def test_memoria_no_observable_no_bloquea(self) -> None:
        (self.tmp / "meminfo").write_text("MemAvailable:    1024 kB\n")
        self.assertEqual(self.correr("--solo", "zeta", "--sin-telegram").returncode, 0)
        self.env["STRIX_REVISOR_MEMINFO"] = str(self.tmp / "no-existe")
        self.assertEqual(self.correr("--solo", "alfa", "--sin-telegram").returncode, 0)
        self.assertEqual([e for e in self.bitacora() if e["evento"] == "espera-capacidad"], [])

    def test_bitacora_y_log_por_repo(self) -> None:
        self.escenario({"zeta": {"a.key": dict(CUOTA), "b.key": {"rc": 2, "status": "completed",
                                                                  "sev": {"high": 1}, "stderr": "linea del motor"}}})
        self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual([e["evento"] for e in self.bitacora()],
                         ["corrida-iniciada", "escaneo-iniciado", "clave-enfriada", "escaneo-iniciado",
                          "escaneo-terminado", "corrida-terminada"])
        fin = self.bitacora()[-2]
        self.assertEqual((fin["repo"], fin["estado"], fin["salida"]), ("muni/zeta", "CAMBIOS", 2))
        d = self.tmp / "state" / "strix-revisor"
        self.assertEqual(self.modo(d / "bitacora.jsonl"), 0o600)
        self.assertEqual(self.modo(d / "logs" / "muni_zeta.log"), 0o600)
        self.assertIn("linea del motor", (d / "logs" / "muni_zeta.log").read_text())
        self.assert_sin_clave()

    def test_seguridad_graneros_usa_el_nombre_prioritario_de_carga_segura(self) -> None:
        self.correr("--solo", "seguridad-graneros", "--sin-telegram")
        self.assertEqual(self.llamadas()[0]["carga"], "seg-strix-seguridad-graneros")

    def test_hallazgos_bloqueantes_son_cambios(self) -> None:
        self.escenario({"zeta": {"*": {"rc": 2, "status": "completed", "sev": {"high": 2}}}})
        r = self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(r.returncode, 2)
        self.assertEqual(self.estado()["repos"]["muni/zeta"]["estado"], "CAMBIOS")

    def test_lo_que_no_se_pudo_ejecutar_nunca_es_aprobado(self) -> None:
        casos = {
            "setup": {"rc": 1, "stderr": "error: no existe el archivo"},
            "incompleto": {"rc": 3, "status": "failed", "stderr": "error: zeta: escaneo incompleto"},
            "verde sin resumen": {"rc": 0},
            "verde con escaneo sin terminar": {"rc": 0, "status": "running"},
            "codigo desconocido": {"rc": 77, "status": "completed"},
        }
        for nombre, respuesta in casos.items():
            with self.subTest(nombre):
                self.escenario({"zeta": {"*": respuesta}})
                r = self.correr("--solo", "zeta", "--sin-telegram", "--forzar")
                self.assertEqual(r.returncode, 3, r.stderr)
                self.assertEqual(self.estado()["repos"]["muni/zeta"]["estado"], "NO_VERIFICADO")

    def test_rota_a_la_otra_clave_por_cuota_y_la_enfria(self) -> None:
        self.escenario({"zeta": {"a.key": CUOTA, "b.key": OK}})
        r = self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertEqual([ln["clave"] for ln in self.llamadas()], ["a.key", "b.key"])
        est = self.estado()
        self.assertEqual(est["repos"]["muni/zeta"]["estado"], "APROBADO")
        self.assertEqual(est["repos"]["muni/zeta"]["clave"], "b.key")
        self.assertGreater(est["claves"]["a.key"]["enfriada_hasta"], time.time() + 3000)
        # La siguiente corrida no vuelve a probar la clave enfriada.
        self.correr("--solo", "alfa", "--sin-telegram")
        self.assertEqual(self.llamadas()[-1]["clave"], "b.key")
        self.assert_sin_clave()

    def rota_con_panel(self, texto: str, ancho: int = 60) -> None:
        fallo = {"rc": 3, "log": panel(texto, ancho), "stderr": "error: zeta: el escaneo no produjo artefactos"}
        self.escenario({"zeta": {"a.key": fallo, "b.key": OK}})
        r = self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertEqual([ln["clave"] for ln in self.llamadas()], ["a.key", "b.key"])
        self.assertIn("a.key", self.estado()["claves"])

    def test_rota_por_401_visto_en_el_panel(self) -> None:
        self.rota_con_panel("litellm.AuthenticationError: Error code: 401 - authentication_error: invalid x-api-key")

    def test_rota_por_saldo_agotado_visto_en_el_panel(self) -> None:
        self.rota_con_panel("Your credit balance is too low to access the Anthropic API")

    def test_rota_aunque_el_panel_parta_el_mensaje_en_renglones(self) -> None:
        self.rota_con_panel("Your credit balance is too low to access the Anthropic API", ancho=24)

    def no_rota(self, log: str) -> None:
        self.escenario({"zeta": {"*": {"rc": 3, "log": log, "stderr": "error: zeta: x"}}})
        r = self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(r.returncode, 3)
        self.assertEqual(len(self.llamadas()), 1)
        self.assertEqual(self.estado()["claves"], {})

    def test_un_401_citado_sin_la_cabecera_del_panel_no_rota(self) -> None:
        # El log puede citar el repo: sin la cabecera del panel de Strix no se cree.
        self.no_rota(panel("Error code: 401 authentication_error", cabecera="SCAN FAILED"))

    def test_un_401_citado_lejos_del_arranque_no_rota(self) -> None:
        self.no_rota("linea del agente\n" * 12 + panel("Error code: 401 authentication_error"))

    def test_un_fallo_de_conexion_que_no_es_de_la_clave_no_rota(self) -> None:
        self.no_rota(panel("Connection error: name resolution failed"))

    def test_si_todas_las_claves_fallan_se_detiene_y_lo_dice(self) -> None:
        self.escenario({"*": {"*": CUOTA}})
        r = self.correr("--entidad", "muni", "--sin-telegram")
        self.assertEqual(r.returncode, 4)
        self.assertIn("ninguna clave disponible", r.stderr)
        self.assertEqual([(ln["repo"], ln["clave"]) for ln in self.llamadas()],
                         [("seguridad-graneros", "a.key"), ("seguridad-graneros", "b.key")])
        self.assertEqual(self.estado()["repos"]["muni/seguridad-graneros"]["estado"], "NO_VERIFICADO")
        # Con todas las claves enfriadas, la corrida siguiente no llama al motor.
        r = self.correr("--entidad", "muni", "--sin-telegram")
        self.assertEqual(r.returncode, 4)
        self.assertEqual(len(self.llamadas()), 2)

    def test_con_enfriamiento_cero_cada_clave_se_prueba_una_vez_por_repo(self) -> None:
        self.escenario({"*": {"*": CUOTA}})
        r = self.correr("--solo", "zeta", "--sin-telegram", "--enfriamiento-min", "0")
        self.assertEqual(r.returncode, 4)
        self.assertEqual([ln["clave"] for ln in self.llamadas()], ["a.key", "b.key"])
        # Sin enfriamiento, la clave que falló vuelve a estar disponible en la corrida siguiente.
        self.escenario({"alfa": {"a.key": CUOTA, "b.key": OK}})
        r = self.correr("--solo", "alfa", "--sin-telegram", "--enfriamiento-min", "0")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertEqual([ln["clave"] for ln in self.llamadas()[2:]], ["a.key", "b.key"])

    def test_salta_el_repo_aprobado_sin_commits_nuevos(self) -> None:
        self.correr("--solo", "zeta", "--sin-telegram")
        self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(len(self.llamadas()), 1)
        self.commit(self.dev / "muni" / "zeta")
        self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(len(self.llamadas()), 2)
        self.correr("--solo", "zeta", "--sin-telegram", "--forzar")
        self.assertEqual(len(self.llamadas()), 3)

    def test_un_repo_con_cambios_se_vuelve_a_escanear(self) -> None:
        self.escenario({"zeta": {"*": {"rc": 2, "status": "completed", "sev": {"critical": 1}}}})
        self.correr("--solo", "zeta", "--sin-telegram")
        self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(len(self.llamadas()), 2)

    def test_recorre_en_orden_de_prioridad_y_reanuda(self) -> None:
        r = self.correr("--sin-telegram")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertEqual([ln["repo"] for ln in self.llamadas()],
                         ["seguridad-graneros", "inventario-graneros", "atencionvecino", "zeta",
                          "alfa", "hefesto-portal"])
        self.assertEqual((self.fake / "carga.log").read_text().splitlines()[0], "seg-strix-seguridad-graneros")

    def test_la_corrida_queda_en_estado_para_la_consola(self) -> None:
        self.escenario({"zeta": {"*": {"rc": 2, "status": "completed", "sev": {"high": 1}, "tokens": [100_000, 0]}}})
        self.correr("--entidad", "muni", "--sin-telegram")
        self.correr("--entidad", "muni", "--sin-telegram", "--tope-usd", "7")
        c = self.estado()["corrida"]
        self.assertTrue(c["terminada"])
        self.assertEqual(c["detenido_por"], "fin")
        self.assertEqual(c["tope_usd"], 7.0)
        self.assertEqual(c["gasto_usd"], 0.2)
        self.assertEqual(c["clave"], "a.key")
        self.assertEqual(c["modelo"], "anthropic/claude-sonnet-5-5")
        self.assertIsInstance(c["pid"], int)
        self.assertEqual([(f["repo"], f["estado"]) for f in c["repos"]],
                         [("muni/seguridad-graneros", "omitido"), ("muni/inventario-graneros", "omitido"),
                          ("muni/atencionvecino", "omitido"), ("muni/zeta", "CAMBIOS")])
        zeta = c["repos"][3]
        self.assertEqual(zeta["trabajo"], "strix-zeta")
        self.assertEqual(zeta["por_severidad"], {"high": 1})
        self.assertEqual(zeta["costo_usd"], 0.2)
        self.assertEqual(zeta["clave"], "a.key")
        self.assertLessEqual(c["inicio"], zeta["inicio"])
        self.assertLessEqual(zeta["inicio"], zeta["fin"])
        self.assertEqual(c["repos"][0]["trabajo"], "seg-strix-seguridad-graneros")

    def test_la_corrida_detenida_deja_el_resto_pendiente(self) -> None:
        self.escenario({"*": {"*": CUOTA}})
        self.correr("--entidad", "muni", "--sin-telegram")
        c = self.estado()["corrida"]
        self.assertEqual(c["detenido_por"], "claves")
        self.assertIsNone(c["tope_usd"])  # por defecto no hay tope total
        self.assertEqual([f["estado"] for f in c["repos"]],
                         ["NO_VERIFICADO", "pendiente", "pendiente", "pendiente"])

    def test_strix_roto_se_detecta_antes_de_escanear(self) -> None:
        self.ejecutable("strix", "#!/usr/bin/env bash\n"
                        "echo \"ModuleNotFoundError: No module named 'strix'\" >&2\nexit 1\n")
        r = self.correr("--sin-telegram")
        self.assertEqual(r.returncode, 1)
        self.assertIn("strix no arranca", r.stderr)
        self.assertIn("ModuleNotFoundError", r.stderr)
        self.assertEqual(self.llamadas(), [])

    def test_sin_carga_segura_no_escanea(self) -> None:
        (self.bin / "carga-segura").unlink()
        r = self.correr("--sin-telegram")
        self.assertEqual(r.returncode, 1)
        self.assertIn("carga-segura", r.stderr)
        self.assertEqual(self.llamadas(), [])

    def test_estado_danado_no_se_pisa(self) -> None:
        d = self.tmp / "state" / "strix-revisor"
        d.mkdir(parents=True)
        (d / "estado.json").write_text("{roto")
        r = self.correr("--sin-telegram")
        self.assertEqual(r.returncode, 1)
        self.assertEqual((d / "estado.json").read_text(), "{roto")
        self.assertEqual(self.llamadas(), [])


if __name__ == "__main__":
    unittest.main()
```

Rojo (ANTES de escribir el código de esta tarea; debe fallar):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 2 --rojo "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_escaneo.py'"
```

Verde (al terminar; salida esperada: `OK`, código 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 2 "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_escaneo.py'"
```

Aceptación: los 25 tests en verde y los de la tarea 1 siguen en verde.
Commit: `strix-revisor: barre los repos con strix-guard y rota las claves`.

## Tarea 3: gasto acumulado, tope opcional y salida JSON

Archivos: modificar `strix-guard/strix-revisor`; crear `strix-guard/tests/test_strix_revisor_gasto.py`.

Contrato:

- Antes de cada intento: `restante = --tope-usd − gastado` (infinito si no hay tope). Si `restante < 0.01`: se
  detiene limpio (`detenido_por = "tope"`), stderr con «tope de gasto alcanzado», y el presupuesto que recibe el
  motor es `min(--tope-repo-usd, restante)`.
- Al detenerse por tope o por claves, `pendientes` = repos de la lista desde el actual que no quedaron con resultado
  ni omitidos, en orden.
- `--json RUTA` (600; `-` = salida estándar): objeto con exactamente `fecha`, `modelo`, `repos`, `omitidos`,
  `pendientes`, `gasto_usd`, `tope_usd` (`null` sin tope), `detenido_por`; cada elemento de `repos` con
  exactamente `repo` (`carpeta/nombre`), `entidad` (carpeta), `estado`, `por_severidad`, `clave`, `duracion_s`,
  `costo_usd`, `motivo`, `rc`.
- Salida 5 si se detuvo por tope con pendientes y no aplica 2, 4 ni 3.

Test completo — `strix-guard/tests/test_strix_revisor_gasto.py`:

```python
"""Tarea 3: estimación de costo y topes de gasto."""
from __future__ import annotations

import json
import unittest

from revisor_base import Base

CUOTA = {"rc": 4, "stderr": "error: demo: pospuesto por cuota (LLM sin saldo)"}


def ok(entrada: int, salida: int) -> dict:
    return {"rc": 0, "status": "completed", "tokens": [entrada, salida]}


class GastoTest(Base):
    def resumen(self, *args: str) -> dict:
        destino = self.tmp / "salida.json"
        self.codigo = self.correr("--sin-telegram", "--json", str(destino), *args).returncode
        return json.loads(destino.read_text())

    def test_costo_por_tokens_con_los_precios_por_defecto(self) -> None:
        self.escenario({"zeta": {"*": ok(1_000_000, 100_000)}})
        d = self.resumen("--solo", "zeta", "--tope-repo-usd", "5")
        self.assertEqual(d["repos"][0]["costo_usd"], 3.0)  # 1 M x 2 USD + 0,1 M x 10 USD
        self.assertEqual(d["gasto_usd"], 3.0)

    def test_los_precios_son_configurables(self) -> None:
        self.escenario({"zeta": {"*": ok(1_000_000, 1_000_000)}})
        d = self.resumen("--solo", "zeta", "--usd-mtok-entrada", "1", "--usd-mtok-salida", "4")
        self.assertEqual(d["repos"][0]["costo_usd"], 5.0)

    def test_el_presupuesto_por_repo_llega_al_motor(self) -> None:
        self.resumen("--solo", "zeta")
        self.assertEqual(self.llamadas()[-1]["MAX_BUDGET"], "65.00")
        self.resumen("--solo", "zeta", "--forzar", "--tope-repo-usd", "0.75")
        self.assertEqual(self.llamadas()[-1]["MAX_BUDGET"], "0.75")
        self.resumen("--solo", "zeta", "--forzar", "--tope-usd", "1.5")
        self.assertEqual(self.llamadas()[-1]["MAX_BUDGET"], "1.50")

    def test_el_tope_total_detiene_limpio_y_deja_pendientes(self) -> None:
        self.escenario({"*": {"*": ok(500_000, 100_000)}})  # 2 USD por repo
        d = self.resumen("--entidad", "muni", "--tope-usd", "3", "--tope-repo-usd", "2")
        self.assertEqual(self.codigo, 5)
        self.assertEqual([(ln["repo"], ln["MAX_BUDGET"]) for ln in self.llamadas()],
                         [("seguridad-graneros", "2.00"), ("inventario-graneros", "1.00")])
        self.assertEqual(d["detenido_por"], "tope")
        self.assertEqual(d["gasto_usd"], 4.0)
        self.assertEqual(d["pendientes"], ["muni/atencionvecino", "muni/zeta"])
        self.assertEqual([r["estado"] for r in d["repos"]], ["APROBADO", "APROBADO"])
        self.assertIn("tope de gasto", self.ultimo.stderr)

    def test_por_defecto_no_hay_tope_total_y_se_revisa_todo(self) -> None:
        self.escenario({"*": {"*": ok(10_000_000, 1_000_000)}})  # 30 USD por repo
        d = self.resumen()
        self.assertEqual(self.codigo, 0, self.ultimo.stderr)
        self.assertEqual(len(self.llamadas()), 6)
        self.assertIsNone(d["tope_usd"])
        self.assertEqual(d["gasto_usd"], 180.0)
        self.assertEqual(d["detenido_por"], "fin")
        self.assertEqual({ll["MAX_BUDGET"] for ll in self.llamadas()}, {"65.00"})

    def test_tope_cero_no_escanea_nada(self) -> None:
        d = self.resumen("--entidad", "hefesto", "--tope-usd", "0")
        self.assertEqual(self.codigo, 5)
        self.assertEqual(self.llamadas(), [])
        self.assertEqual(d["pendientes"], ["personal/alfa", "personal/hefesto-portal"])

    def test_sin_uso_reportado_se_estima_por_tiempo(self) -> None:
        self.escenario({"zeta": {"*": {"rc": 3, "stderr": "error: zeta: el escaneo no produjo artefactos"}}})
        d = self.resumen("--solo", "zeta", "--usd-por-minuto", "6000")
        self.assertEqual(d["repos"][0]["estado"], "NO_VERIFICADO")
        self.assertGreater(d["repos"][0]["costo_usd"], 0)
        d = self.resumen("--solo", "zeta", "--usd-por-minuto", "0")
        self.assertEqual(d["repos"][0]["costo_usd"], 0)

    def test_un_intento_rechazado_por_la_clave_no_suma_gasto(self) -> None:
        self.escenario({"zeta": {"a.key": CUOTA, "b.key": ok(100_000, 0)}})
        d = self.resumen("--solo", "zeta", "--usd-por-minuto", "6000")
        self.assertEqual(d["gasto_usd"], 0.2)
        self.assertEqual(d["repos"][0]["clave"], "b.key")

    def test_un_costo_reportado_por_el_motor_manda_sobre_la_estimacion(self) -> None:
        # Preparado para cuando el resumen de strix-guard traiga uso.cost (hoy no lo trae).
        self.ejecutable("strix-guard", (self.bin / "strix-guard").read_text().replace(
            '"total_tokens": ent + sal', '"total_tokens": ent + sal, "cost": 0.37'))
        self.escenario({"zeta": {"*": ok(1_000_000, 1_000_000)}})
        d = self.resumen("--solo", "zeta")
        self.assertEqual(d["repos"][0]["costo_usd"], 0.37)


if __name__ == "__main__":
    unittest.main()
```

Rojo (ANTES de escribir el código de esta tarea; debe fallar):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 3 --rojo "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_gasto.py'"
```

Verde (al terminar; salida esperada: `OK`, código 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 3 "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_gasto.py'"
```

Aceptación: los 9 tests en verde; tareas 1 y 2 siguen en verde.
Commit: `strix-revisor: lleva el gasto acumulado y respeta el tope opcional`.

## Tarea 4: reportes por entidad y aviso por Telegram

Archivos: modificar `strix-guard/strix-revisor`; crear `strix-guard/tests/test_strix_revisor_reporte.py`.

Contrato:

- Al terminar (también si se detuvo), un Markdown por carpeta que tenga filas, pendientes u omitidos:
  `DEV/reports/<muni|personal>/strix-revisor-<AAAAMMDD>.md`, modo 600. Nunca se mezclan entidades: el de muni no
  nombra repos de personal ni al revés. Si el archivo no existe empieza con `# strix-revisor — <carpeta> —
  <AAAA-MM-DD>`; cada corrida AGREGA (no reescribe) `## Corrida <HH:MM:SS> (modelo <modelo>)`, la tabla
  `| Repo | Estado | critical | high | medium | low | Clave | Duración | Costo USD | Motivo |` con una fila
  `| <repo> | <ESTADO> | n | n | n | n | <clave> | <s> s | <0.00> | <motivo> |` (el motivo ya sin `|`), y luego
  `Gasto estimado: <x.xx> USD de esta entidad; <y.yy> USD la corrida (sin tope|tope <z.zz> USD). Fin de la corrida:
  <detenido_por>.`, `Pendientes (<n>): a, b` y `Sin commits nuevos desde su último aprobado (<n>): a, b` cuando
  haya (nombres cortos, en orden).
- Telegram, salvo `--sin-telegram`: UNA llamada `avisar-telegram "<texto>"` con
  `strix-revisor: <N> repos — <a> aprobados, <c> con cambios, <v> no verificados, <p> pendientes; ~<g> USD; fin:
  <detenido_por>` y, si hay repos no aprobados, `. Revisar: <carpeta/nombre, …>` (máx. 10). Solo nombres, conteos y
  estados: nunca motivos ni texto de logs. Si falla o tarda más de 60 s: aviso en stderr que contenga «Telegram» y
  la salida del barrido no cambia.

Test completo — `strix-guard/tests/test_strix_revisor_reporte.py`:

```python
"""Tarea 4: reportes por entidad, JSON y aviso por Telegram."""
from __future__ import annotations

import json
import unittest

from revisor_base import Base

# Ensamblado en ejecución: tiene forma de credencial pero no lo es.
FORMA_DE_TOKEN = "".join(["sk", "-", "ant", "-", "q" * 30])
ESCENARIO = {
    "seguridad-graneros": {"*": {"rc": 2, "status": "completed", "sev": {"critical": 1, "high": 2, "low": 4},
                                 "tokens": [100_000, 10_000]}},
    "inventario-graneros": {"*": {"rc": 3, "stderr": "error: inventario-graneros: fallo con " + FORMA_DE_TOKEN
                                  + " y texto-del-repo | con barra"}},
    "alfa": {"*": {"rc": 0, "status": "completed", "sev": {"medium": 3}}},
}


class ReporteTest(Base):
    def setUp(self) -> None:
        super().setUp()
        self.escenario(ESCENARIO)

    def test_un_reporte_por_entidad_sin_mezclar(self) -> None:
        r = self.correr("--usd-por-minuto", "0")
        self.assertEqual(r.returncode, 2, r.stderr)
        muni, personal = self.reporte("muni").read_text(), self.reporte("personal").read_text()
        self.assertEqual(self.modo(self.reporte("muni")), 0o600)
        self.assertEqual(self.modo(self.reporte("personal")), 0o600)
        self.assertIn("| seguridad-graneros | CAMBIOS | 1 | 2 | 0 | 4 | a.key |", muni)
        self.assertIn("| inventario-graneros | NO_VERIFICADO | 0 | 0 | 0 | 0 | a.key |", muni)
        self.assertIn("| zeta | APROBADO | 0 | 0 | 0 | 0 | a.key |", muni)
        self.assertIn("| alfa | APROBADO | 0 | 0 | 3 | 0 | a.key |", personal)
        for ajeno in ("alfa", "hefesto-portal"):
            self.assertNotIn(ajeno, muni)
        for ajeno in ("seguridad-graneros", "inventario-graneros", "zeta", "atencionvecino"):
            self.assertNotIn(ajeno, personal)
        self.assertIn("anthropic/claude-sonnet-5-5", muni)
        self.assertIn("Gasto estimado: 0.30 USD de esta entidad; 0.30 USD la corrida (sin tope)", muni)
        self.assertIn("Gasto estimado: 0.00 USD de esta entidad; 0.30 USD la corrida (sin tope)", personal)
        self.assert_sin_clave()

    def test_el_motivo_se_redacta_y_no_rompe_la_tabla(self) -> None:
        self.correr("--entidad", "muni")
        muni = self.reporte("muni").read_text()
        self.assertNotIn(FORMA_DE_TOKEN, muni)
        self.assertIn("[REDACTADO]", muni)
        (linea,) = [ln for ln in muni.splitlines() if ln.startswith("| inventario-graneros ")]
        self.assertEqual(linea.count("|"), 11)

    def test_json_completo(self) -> None:
        destino = self.tmp / "salida.json"
        self.correr("--json", str(destino))
        d = json.loads(destino.read_text())
        self.assertEqual(self.modo(destino), 0o600)
        self.assertEqual(sorted(d), ["detenido_por", "fecha", "gasto_usd", "modelo", "omitidos", "pendientes",
                                     "repos", "tope_usd"])
        self.assertEqual(len(d["repos"]), 6)
        primero = d["repos"][0]
        self.assertEqual(sorted(primero), ["clave", "costo_usd", "duracion_s", "entidad", "estado", "motivo",
                                           "por_severidad", "rc", "repo"])
        self.assertEqual(primero["repo"], "muni/seguridad-graneros")
        self.assertEqual(primero["por_severidad"], {"critical": 1, "high": 2, "low": 4})
        self.assertEqual(primero["estado"], "CAMBIOS")
        self.assertEqual(d["detenido_por"], "fin")
        self.assertNotIn(FORMA_DE_TOKEN, destino.read_text())

    def test_json_por_salida_estandar(self) -> None:
        r = self.correr("--solo", "zeta", "--json", "-")
        self.assertEqual(json.loads(r.stdout)["repos"][0]["estado"], "APROBADO")

    def test_telegram_lleva_solo_nombres_conteos_y_estados(self) -> None:
        self.correr()
        (aviso,) = self.telegram()
        self.assertIn("strix-revisor: 6 repos", aviso)
        self.assertIn("4 aprobados", aviso)
        self.assertIn("1 con cambios", aviso)
        self.assertIn("1 no verificados", aviso)
        self.assertIn("muni/seguridad-graneros", aviso)
        self.assertIn("muni/inventario-graneros", aviso)
        self.assertNotIn("texto-del-repo", aviso)
        self.assertNotIn("REDACTADO", aviso)
        self.assertNotIn(FORMA_DE_TOKEN, aviso)
        self.assert_sin_clave()

    def test_sin_telegram_no_avisa(self) -> None:
        self.correr("--solo", "zeta", "--sin-telegram")
        self.assertEqual(self.telegram(), [])

    def test_un_telegram_caido_no_cambia_el_resultado(self) -> None:
        self.env["FAKE_AVISAR_RC"] = "1"
        r = self.correr("--solo", "zeta")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertIn("Telegram", r.stderr)

    def test_la_segunda_corrida_del_dia_agrega_sin_borrar(self) -> None:
        self.correr("--solo", "zeta", "--sin-telegram")
        self.correr("--solo", "atencionvecino", "--sin-telegram")
        texto = self.reporte("muni").read_text()
        self.assertEqual(texto.count("## Corrida "), 2)
        self.assertEqual(texto.count("# strix-revisor — muni"), 1)
        self.assertIn("| zeta | APROBADO", texto)
        self.assertIn("| atencionvecino | APROBADO", texto)

    def test_reporta_pendientes_y_omitidos(self) -> None:
        self.escenario({"*": {"*": {"rc": 0, "status": "completed", "tokens": [1_000_000, 0]}}})
        r = self.correr("--entidad", "muni", "--tope-usd", "2", "--sin-telegram")
        self.assertEqual(r.returncode, 5)
        texto = self.reporte("muni").read_text()
        self.assertIn("Pendientes (3): inventario-graneros, atencionvecino, zeta", texto)
        self.assertIn("(tope 2.00 USD). Fin de la corrida: tope", texto)
        self.correr("--solo", "seguridad-graneros", "--sin-telegram")
        self.assertIn("Sin commits nuevos desde su último aprobado (1): seguridad-graneros",
                      self.reporte("muni").read_text())


if __name__ == "__main__":
    unittest.main()
```

Rojo (ANTES de escribir el código de esta tarea; debe fallar):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 4 --rojo "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_reporte.py'"
```

Verde (al terminar; salida esperada: `OK`, código 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 4 "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_reporte.py'"
```

Aceptación: los 9 tests en verde; tareas 1 a 3 siguen en verde.
Commit: `strix-revisor: deja un reporte por entidad y avisa el cierre por Telegram`.

## Tarea 5: consola de avance (solo lectura) y documentación

Archivos: modificar `strix-guard/strix-revisor` y `strix-guard/README.md`; crear
`strix-guard/tests/test_strix_revisor_consola.py`.

Contrato: `strix-revisor consola [--una-vez | --tablero] [--entidad muni|hefesto] [--intervalo S]` (se despacha
cuando el primer argumento es `consola`; no valida claves ni llama al motor). Es otro proceso: solo LEE
`estado.json`, `bitacora.jsonl`, `logs/`, el log de carga-segura (`$CARGA_LOG` o
`~/.local/state/carga-segura.log`) y los logs del motor; no crea ni modifica nada, así que abrirla o cerrarla no
afecta al barrido. Todo estado se lee con tolerancia (tipos inesperados no la rompen).

- Vista común (la usan los tres modos). Cabecera, en este orden:
  1. `strix-revisor — corrida del <AAAA-MM-DD> <HH:MM> — <situación> — modelo <modelo>`; situación = `terminada
     (<detenido_por>)`, `en curso` (no terminada y el `pid` vive) o `interrumpida (el barrido ya no corre)`.
  2. `Revisados <r>/<total> · en curso <n> · pendientes <n> · omitidos <n> · aprobados <n> · con cambios <n> · no
     verificados <n>` (revisados = los tres estados finales; en curso = `inspeccionando` + `en_cola`; siempre sobre
     TODA la corrida, aunque haya filtro).
  3. `Gasto <g> / <tope> USD · clave en uso: <nombre> · entidad: <todas|muni|hefesto>`; sin tope:
     `Gasto <g> USD (sin tope) · …`. La clave se muestra solo si calza con el patrón de nombre de clave; si no, `-`.
  4. línea vacía y títulos `ENTIDAD REPO ESTADO CRIT ALTO MEDIO BAJO COSTO TÉRMINO`.
  Una fila por repo en el orden de la corrida: marca (`>` si es el repo en curso, espacio si no), carpeta, repo,
  estado en TEXTO, cuatro conteos, costo con 2 decimales y hora de término `HH:MM` (`-` donde no hay dato). Textos de
  estado: `pendiente`, `omitido sin cambios`, `APROBADO`, `CAMBIOS`, `NO_VERIFICADO`, `inspeccionando desde HH:MM (<n>
  min)`, `en cola desde HH:MM (espera memoria)` (fila `en_cola`) y `en cola desde HH:MM` cuando la última línea
  del log de carga-segura para ese `trabajo`, posterior al inicio, empieza por `espera`. Bajo el repo que se está
  inspeccionando, `    último avance: <última línea no vacía del log .<repo>.log del motor>` si ese log es
  posterior al inicio (limpia, redactada, 100 caracteres). El color o el resaltado nunca es el único portador del
  estado.
- `--una-vez`: imprime cabecera y filas en texto plano; salida 0, o 1 con `strix-revisor: no hay ninguna corrida
  registrada` si no hay `corrida` legible.
- Sin opciones (consola al estilo de la de ventas): imprime `Consola de strix-revisor (solo lectura). /ayuda para
  los comandos.`, la vista, y lee comandos (prompt `consola> ` solo si hay terminal): `/ayuda`, `/estado`,
  `/log [n]` (últimas n líneas, 40 por defecto, del log del repo enfocado, limpias y redactadas, tras
  `--- <carpeta/repo> (últimas <k> líneas) ---`; sin log: `(aún no hay log para ese repo)`), `/hallazgos`
  (`<carpeta/repo>: <ESTADO> — critical=n, high=n, medium=n, low=n` y `informe: <ruta del .md del motor>` si existe;
  sin resultado: `(ese repo todavía no tiene resultado)`), `/enfocar <repo>` (`foco: <carpeta/repo>` o `repo
  desconocido en esta corrida`), `/entidad <muni|hefesto|todas>` (cambia el filtro y vuelve a mostrar), `/salir`.
  Otra cosa: `comando no reconocido; /ayuda`. Foco por defecto: el repo en curso; si no hay, el último con
  resultado. Fin de la entrada o Ctrl-C cierran. Al salir: `consola cerrada.`, salida 0.
  Mientras está abierta, un hilo sigue `bitacora.jsonl` desde su tamaño AL ABRIR (medido antes de imprimir nada) y
  muestra cada evento nuevo: `[strix] <repo> empieza con <clave>` · `[strix] <repo> terminó: <ESTADO> (salida <n>,
  <c> USD; acumulado <g> USD)` · `[espera] <x.x> GB libres; se espera a <n> GB para <repo>` · `[clave] <clave> no
  pudo usarse; descansa <n> min` · `[corrida] empieza: <n> repos` · `[corrida] terminó (<fin>); gasto <g> USD`. Cada
  campo se valida (repo `^(muni|personal)/…`, nombre de clave, estado y fin dentro de sus valores, números); lo que no
  valide se muestra como `?` o 0. Líneas que no sean JSON se ignoran.
- `--tablero`: la misma vista a pantalla completa con `curses`, refrescada cada `--intervalo` s (mín. 0,5; def. 3);
  repo en curso en vídeo inverso además de la marca `>`; teclas `q` salir, flechas y RePág/AvPág desplazar, `f`
  rota la entidad; última línea con la ayuda de teclas. Sin terminal: salida 1 sugiriendo `--una-vez`.
- `strix-guard/README.md`: sección nueva `## strix-revisor` con: qué hace y que reutiliza `strix-guard repo`; el
  aviso de envío de repos municipales a la API de Anthropic; dónde van las claves y sus permisos; `hefesto.txt` y
  `muni-excluir.txt`; valores por defecto y cómo poner tope; ejemplos (`strix-revisor --listar`, `strix-revisor
  --entidad muni`, `strix-revisor consola`, `consola --tablero`, `consola --una-vez`); tabla de salidas; y que
  Strix debe arrancar (`strix --version`).

Test completo — `strix-guard/tests/test_strix_revisor_consola.py`:

```python
"""Tarea 5: consola de avance (proceso aparte, de solo lectura)."""
from __future__ import annotations

import datetime
import json
import os
import pty
import select
import subprocess
import sys
import time
import unittest

from revisor_base import SCRIPT, Base

# Ensamblado en ejecución: tiene forma de credencial pero no lo es.
FORMA_DE_TOKEN = "".join(["sk", "-", "ant", "-", "q" * 30])


def hhmm(t: float) -> str:
    return time.strftime("%H:%M", time.localtime(t))


class ConsolaTest(Base):
    def setUp(self) -> None:
        super().setUp()
        self.ahora = time.time()
        self.f_estado = self.tmp / "state" / "strix-revisor" / "estado.json"
        self.f_estado.parent.mkdir(parents=True)
        self.env["CARGA_LOG"] = str(self.tmp / "carga-segura.log")
        self.corrida = {
            "inicio": self.ahora - 600, "pid": os.getpid(), "modelo": "anthropic/claude-sonnet-5-5",
            "tope_usd": 20.0, "gasto_usd": 0.4, "clave": "b.key", "terminada": False, "detenido_por": None,
            "repos": [
                {"repo": "muni/seguridad-graneros", "entidad": "muni", "estado": "CAMBIOS",
                 "trabajo": "seg-strix-seguridad-graneros", "inicio": self.ahora - 590, "fin": self.ahora - 300,
                 "por_severidad": {"critical": 1, "high": 2, "low": 4}, "costo_usd": 0.3, "clave": "a.key"},
                {"repo": "muni/inventario-graneros", "entidad": "muni", "estado": "inspeccionando",
                 "trabajo": "strix-inventario-graneros", "inicio": self.ahora - 125, "clave": "b.key"},
                {"repo": "muni/atencionvecino", "entidad": "muni", "estado": "pendiente",
                 "trabajo": "strix-atencionvecino"},
                {"repo": "muni/zeta", "entidad": "muni", "estado": "omitido", "trabajo": "strix-zeta"},
                {"repo": "personal/alfa", "entidad": "personal", "estado": "APROBADO", "trabajo": "strix-alfa",
                 "inicio": self.ahora - 290, "fin": self.ahora - 200, "por_severidad": {"medium": 3},
                 "costo_usd": 0.1, "clave": "b.key"},
                {"repo": "personal/hefesto-portal", "entidad": "personal", "estado": "NO_VERIFICADO",
                 "trabajo": "strix-hefesto-portal", "inicio": self.ahora - 190, "fin": self.ahora - 130,
                 "por_severidad": {}, "costo_usd": 0.0, "clave": "b.key"},
            ],
        }
        self.guardar()

    def guardar(self) -> None:
        self.f_estado.write_text(json.dumps({"repos": {}, "claves": {}, "corrida": self.corrida}))

    def filas(self, salida: str) -> list[str]:
        return [ln for ln in salida.splitlines() if ln[2:].startswith(("muni ", "personal "))]

    def test_una_vez_imprime_totales_y_una_fila_por_repo(self) -> None:
        r = self.consola("--una-vez")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertIn("en curso — modelo anthropic/claude-sonnet-5-5", r.stdout)
        self.assertIn("Revisados 3/6 · en curso 1 · pendientes 1 · omitidos 1 · "
                      "aprobados 1 · con cambios 1 · no verificados 1", r.stdout)
        self.assertIn("Gasto 0.40 / 20.00 USD · clave en uso: b.key · entidad: todas", r.stdout)
        for titulo in ("ENTIDAD", "REPO", "ESTADO", "CRIT", "ALTO", "MEDIO", "BAJO", "COSTO", "TÉRMINO"):
            self.assertIn(titulo, r.stdout)
        filas = self.filas(r.stdout)
        self.assertEqual([f[2:].split()[1] for f in filas],
                         ["seguridad-graneros", "inventario-graneros", "atencionvecino", "zeta", "alfa",
                          "hefesto-portal"])
        self.assertEqual(filas[0].split(),
                         ["muni", "seguridad-graneros", "CAMBIOS", "1", "2", "0", "4", "0.30",
                          hhmm(self.ahora - 300)])
        self.assertEqual(filas[2].split(), ["muni", "atencionvecino", "pendiente", "-", "-", "-", "-", "-", "-"])
        self.assertEqual(filas[3].split(),
                         ["muni", "zeta", "omitido", "sin", "cambios", "-", "-", "-", "-", "-", "-"])
        self.assertEqual(filas[4].split(),
                         ["personal", "alfa", "APROBADO", "0", "0", "3", "0", "0.10", hhmm(self.ahora - 200)])
        self.assertEqual(filas[5].split()[:3], ["personal", "hefesto-portal", "NO_VERIFICADO"])
        self.assert_sin_clave()

    def test_el_repo_en_curso_va_marcado_con_texto_y_con_su_duracion(self) -> None:
        r = self.consola("--una-vez")
        (en_curso,) = [ln for ln in r.stdout.splitlines() if ln.startswith(">")]
        self.assertIn("inventario-graneros", en_curso)
        self.assertIn(f"inspeccionando desde {hhmm(self.ahora - 125)} (2 min)", en_curso)

    def test_filtra_por_entidad_sin_cambiar_los_totales(self) -> None:
        r = self.consola("--una-vez", "--entidad", "hefesto")
        self.assertEqual([f[2:].split()[1] for f in self.filas(r.stdout)], ["alfa", "hefesto-portal"])
        self.assertIn("Revisados 3/6", r.stdout)
        self.assertIn("entidad: hefesto", r.stdout)
        r = self.consola("--una-vez", "--entidad", "muni")
        self.assertEqual(len(self.filas(r.stdout)), 4)

    def test_distingue_en_cola_de_inspeccionando_por_el_log_de_carga_segura(self) -> None:
        marca = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime(self.ahora - 60))
        log = self.tmp / "carga-segura.log"
        log.write_text(f"{marca} strix-otro arranca (cz-1)\n"
                       f"{marca} strix-inventario-graneros espera: ram=10G io=0% mem=0% carga=4 trabajos=3\n")
        r = self.consola("--una-vez")
        self.assertIn(f"en cola desde {hhmm(self.ahora - 125)}", r.stdout)
        self.assertNotIn("inspeccionando desde", r.stdout)
        with open(log, "a") as fh:
            fh.write(f"{marca} strix-inventario-graneros arranca (cz-2)\n")
        self.assertIn("inspeccionando desde", self.consola("--una-vez").stdout)

    def test_el_ultimo_avance_del_log_sale_limpio_y_redactado(self) -> None:
        carpeta = self.dev / "informes" / "strix-guard" / datetime.date.today().isoformat()
        carpeta.mkdir(parents=True)
        (carpeta / ".inventario-graneros.log").write_text(
            "primera linea\n\x1b[31mrevisando rutas\x1b[0m con " + FORMA_DE_TOKEN + " \x07fin\n\n")
        r = self.consola("--una-vez")
        (avance,) = [ln for ln in r.stdout.splitlines() if "último avance:" in ln]
        self.assertIn("revisando rutas con [REDACTADO] fin", avance)
        self.assertNotIn(FORMA_DE_TOKEN, r.stdout)
        self.assertNotIn("\x1b", r.stdout)
        self.assertNotIn("\x07", r.stdout)
        self.assertNotIn("primera linea", r.stdout)

    def test_un_log_anterior_al_escaneo_no_se_muestra(self) -> None:
        carpeta = self.dev / "informes" / "strix-guard" / datetime.date.today().isoformat()
        carpeta.mkdir(parents=True)
        viejo = carpeta / ".inventario-graneros.log"
        viejo.write_text("avance de ayer\n")
        os.utime(viejo, (self.ahora - 5000, self.ahora - 5000))
        self.assertNotIn("último avance", self.consola("--una-vez").stdout)

    def test_corrida_terminada_e_interrumpida(self) -> None:
        self.corrida.update(terminada=True, detenido_por="tope")
        self.corrida["repos"][1]["estado"] = "pendiente"
        self.guardar()
        r = self.consola("--una-vez")
        self.assertIn("terminada (tope)", r.stdout)
        self.assertEqual([ln for ln in r.stdout.splitlines() if ln.startswith(">")], [])
        muerto = subprocess.Popen([sys.executable, "-c", "pass"])
        muerto.wait()
        self.corrida.update(terminada=False, detenido_por=None, pid=muerto.pid)
        self.guardar()
        self.assertIn("interrumpida", self.consola("--una-vez").stdout)

    def test_sin_estado_lo_dice_y_sale_1(self) -> None:
        self.f_estado.unlink()
        r = self.consola("--una-vez")
        self.assertEqual(r.returncode, 1)
        self.assertIn("no hay ninguna corrida registrada", r.stdout)
        self.f_estado.write_text("{a medio escribir")
        self.assertEqual(self.consola("--una-vez").returncode, 1)

    def test_un_estado_con_datos_raros_no_rompe_ni_muestra_lo_que_no_es_un_nombre_de_clave(self) -> None:
        self.corrida.update(clave="../../" + FORMA_DE_TOKEN, gasto_usd="mucho", pid="x")
        self.corrida["repos"] += ["no soy una fila", {"repo": "muni/rara", "estado": "APROBADO",
                                                      "por_severidad": {"critical": "muchos"}, "costo_usd": None}]
        self.guardar()
        r = self.consola("--una-vez")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertIn("clave en uso: -", r.stdout)
        self.assertNotIn(FORMA_DE_TOKEN, r.stdout)
        self.assertIn("rara", r.stdout)

    def test_sin_tope_total_lo_dice(self) -> None:
        self.corrida["tope_usd"] = None
        self.guardar()
        self.assertIn("Gasto 0.40 USD (sin tope) · clave en uso: b.key", self.consola("--una-vez").stdout)

    def test_en_cola_por_memoria(self) -> None:
        self.corrida["repos"][1]["estado"] = "en_cola"
        self.guardar()
        r = self.consola("--una-vez")
        self.assertIn(f"en cola desde {hhmm(self.ahora - 125)} (espera memoria)", r.stdout)
        self.assertIn("en curso 1", r.stdout)

    def test_el_tablero_sin_terminal_es_error(self) -> None:
        r = self.consola("--tablero")
        self.assertEqual(r.returncode, 1)
        self.assertIn("--una-vez", r.stderr)

    def test_consola_de_comandos(self) -> None:
        logs = self.f_estado.parent / "logs"
        logs.mkdir()
        (logs / "muni_inventario-graneros.log").write_text(
            "linea vieja\n\x1b[32mescaneando inventario-graneros\x1b[0m\nerror: fallo con " + FORMA_DE_TOKEN + "\n")
        informes = self.dev / "informes" / "strix-guard" / datetime.date.fromtimestamp(self.ahora - 300).isoformat()
        informes.mkdir(parents=True)
        (informes / "seguridad-graneros.md").write_text("# informe\n")
        antes = self.f_estado.read_bytes()
        r = self.consola(entrada="/estado\n/log 2\n/hallazgos\n/enfocar seguridad-graneros\n/hallazgos\n"
                                 "/enfocar nada\n/entidad hefesto\n/ayuda\nhola\n\n/salir\n/estado\n")
        self.assertEqual(r.returncode, 0, r.stderr)
        s = r.stdout
        self.assertTrue(s.startswith("Consola de strix-revisor (solo lectura). /ayuda para los comandos."))
        self.assertEqual(s.count("Revisados 3/6"), 3)  # al abrir, /estado y /entidad
        self.assertIn("--- muni/inventario-graneros (últimas 2 líneas) ---\nescaneando inventario-graneros\n"
                      "error: fallo con [REDACTADO]", s)
        self.assertNotIn("linea vieja", s)
        self.assertNotIn(FORMA_DE_TOKEN, s)
        self.assertNotIn("\x1b", s)
        self.assertIn("(ese repo todavía no tiene resultado)", s)
        self.assertIn("foco: muni/seguridad-graneros", s)
        self.assertIn("muni/seguridad-graneros: CAMBIOS — critical=1, high=2, medium=0, low=4", s)
        self.assertIn(f"informe: {informes / 'seguridad-graneros.md'}", s)
        self.assertIn("repo desconocido en esta corrida", s)
        self.assertIn("entidad: hefesto", s)
        self.assertIn("Comandos: /ayuda /estado /log [n] /hallazgos /enfocar <repo>", s)
        self.assertIn("comando no reconocido; /ayuda", s)
        self.assertTrue(s.rstrip().endswith("consola cerrada."))
        self.assertEqual(self.f_estado.read_bytes(), antes)
        self.assert_sin_clave()

    def test_la_consola_se_cierra_sola_al_acabarse_la_entrada(self) -> None:
        r = self.consola(entrada="/log\n")
        self.assertEqual(r.returncode, 0)
        self.assertIn("(aún no hay log para ese repo)", r.stdout)
        self.assertIn("consola cerrada.", r.stdout)

    def test_muestra_en_vivo_los_avisos_de_la_bitacora(self) -> None:
        bitacora = self.f_estado.parent / "bitacora.jsonl"
        bitacora.write_text(json.dumps({"evento": "escaneo-terminado", "repo": "muni/viejo", "estado": "APROBADO"})
                            + "\n")
        p = subprocess.Popen([sys.executable, "-I", str(SCRIPT), "consola"], stdin=subprocess.PIPE,
                             stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, env=self.env)
        visto = b""

        def leer_hasta(marca: bytes) -> None:
            nonlocal visto
            limite = time.time() + 20
            while marca not in visto and time.time() < limite:
                if select.select([p.stdout], [], [], 0.5)[0]:
                    visto += os.read(p.stdout.fileno(), 65536)
            self.assertIn(marca, visto)

        try:
            leer_hasta("TÉRMINO".encode())
            eventos = [
                {"evento": "espera-capacidad", "repo": "muni/zeta", "memoria_gb": 5.0, "minimo_gb": 12.0},
                {"evento": "escaneo-iniciado", "repo": "muni/zeta", "clave": "a.key"},
                {"evento": "clave-enfriada", "clave": "../" + FORMA_DE_TOKEN, "minutos": 60},
                {"evento": "escaneo-terminado", "repo": "muni/zeta\x1b[31m", "estado": "<b>", "salida": "x"},
                {"evento": "escaneo-terminado", "repo": "muni/zeta", "estado": "APROBADO", "salida": 0,
                 "costo_usd": 0.2, "gasto_usd": 0.6},
                {"evento": "corrida-terminada", "fin": "fin", "gasto_usd": 0.6},
            ]
            with open(bitacora, "a") as fh:
                fh.write("esto no es json\n" + "".join(json.dumps(e) + "\n" for e in eventos))
            leer_hasta("[corrida] terminó (fin); gasto 0.60 USD".encode())
            p.stdin.write(b"/salir\n")
            p.stdin.flush()
            self.assertEqual(p.wait(timeout=20), 0)
        finally:
            if p.poll() is None:
                p.kill()
                p.wait()
            p.stdin.close()
            p.stdout.close()
        s = visto.decode()
        self.assertIn("[espera] 5.0 GB libres; se espera a 12 GB para muni/zeta", s)
        self.assertIn("[strix] muni/zeta empieza con a.key", s)
        self.assertIn("[clave] ? no pudo usarse; descansa 60 min", s)
        self.assertIn("[strix] ? terminó: ? (salida 0, 0.00 USD; acumulado 0.00 USD)", s)
        self.assertIn("[strix] muni/zeta terminó: APROBADO (salida 0, 0.20 USD; acumulado 0.60 USD)", s)
        self.assertNotIn("muni/viejo", s)  # solo lo que pasa después de abrir la consola
        self.assertNotIn(FORMA_DE_TOKEN, s)
        self.assertNotIn("\x1b", s)

    def test_es_de_solo_lectura(self) -> None:
        antes = (self.f_estado.read_bytes(), self.f_estado.stat().st_mtime_ns)
        self.consola("--una-vez")
        self.assertEqual((self.f_estado.read_bytes(), self.f_estado.stat().st_mtime_ns), antes)
        self.assertEqual(sorted(p.name for p in self.f_estado.parent.iterdir()), ["estado.json"])
        self.assertEqual(self.llamadas(), [])

    def test_muestra_el_barrido_real_al_terminar(self) -> None:
        self.f_estado.unlink()
        self.escenario({"zeta": {"*": {"rc": 2, "status": "completed", "sev": {"high": 1}}}})
        self.correr("--sin-telegram")
        r = self.consola("--una-vez")
        self.assertEqual(r.returncode, 0, r.stderr)
        self.assertIn("terminada (fin)", r.stdout)
        self.assertIn("Revisados 6/6 · en curso 0 · pendientes 0 · omitidos 0", r.stdout)
        self.assertEqual(len(self.filas(r.stdout)), 6)
        self.assert_sin_clave()

    def test_el_tablero_dibuja_y_sale_con_q(self) -> None:
        amo, esclavo = pty.openpty()
        env = dict(self.env, TERM="xterm", LINES="30", COLUMNS="140")
        p = subprocess.Popen([sys.executable, "-I", str(SCRIPT), "consola", "--tablero", "--intervalo", "0.5"],
                             stdin=esclavo, stdout=esclavo, stderr=esclavo, env=env, close_fds=True)
        os.close(esclavo)
        visto = b""
        try:
            limite = time.time() + 20
            while b"seguridad-graneros" not in visto and time.time() < limite:
                if select.select([amo], [], [], 0.5)[0]:
                    visto += os.read(amo, 65536)
            self.assertIn(b"seguridad-graneros", visto)
            os.write(amo, b"f")
            time.sleep(0.3)
            os.write(amo, b"q")
            self.assertEqual(p.wait(timeout=20), 0)
        finally:
            if p.poll() is None:
                p.kill()
                p.wait()
            os.close(amo)


if __name__ == "__main__":
    unittest.main()
```

Rojo (ANTES de escribir el código de esta tarea; debe fallar):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 5 --rojo "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_consola.py'"
```

Verde (al terminar; salida esperada: `OK`, código 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor 5 "python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_consola.py'"
```

Aceptación: los 18 tests en verde; tareas 1 a 4 siguen en verde;
`grep -q '^## strix-revisor' strix-guard/README.md && grep -q 'strix-revisor consola' strix-guard/README.md`.
Commit: `strix-revisor: agrega la consola de avance y la documentación`.

## Verificación final

Los cuatro comandos se registran con `final` y deben salir 0 (los dos escáneres, por `carga-segura`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor final "set -e; python3 -I -m unittest discover -s strix-guard/tests -p 'test_strix_revisor_*.py'; python3 -m unittest discover -s strix-guard/tests -p 'test_*.py'; ruff check strix-guard/strix-revisor strix-guard/tests/revisor_base.py strix-guard/tests/test_strix_revisor_lista.py strix-guard/tests/test_strix_revisor_escaneo.py strix-guard/tests/test_strix_revisor_gasto.py strix-guard/tests/test_strix_revisor_reporte.py strix-guard/tests/test_strix_revisor_consola.py; test -x strix-guard/strix-revisor; grep -q '^## strix-revisor' strix-guard/README.md"
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor final 'sobrantes="$(git diff --name-only origin/main...HEAD | grep -vxE "strix-guard/(strix-revisor|README\.md|tests/(revisor_base|test_strix_revisor_(lista|escaneo|gasto|reporte|consola))\.py)|\.superpowers/minimax/strix-revisor/plan\.md" || true)"; echo "fuera de lo previsto: [$sobrantes]"; test -z "$sobrantes"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor final "~/bin/carga-segura plan-strix-revisor -- red-team-fuzzer ."
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-revisor final "~/bin/carga-segura plan-strix-revisor -- universal-pattern-detector --with-semgrep ."
```

Salida esperada del primero: `Ran 77 tests` … `OK`, luego la suite Python existente de strix-guard en `OK`,
`All checks passed!`. El segundo: `fuera de lo previsto: []`. Los escáneres: «0 ALTO» (un hallazgo alto se corrige, no se silencia).

## Fuera de alcance

- Reparar la instalación de Strix (`~/.local/share/uv/tools/strix-agent`): el revisor solo la detecta.
- Cambiar `strix-guard/strix-guard`, `lib/parse-sarif.py`, `repos.txt`, `config/`, `hooks/`, `systemd/`, las allowlist
  o los tests bats; exponer `uso.cost` desde `parse-sarif.py` (el revisor ya lo prefiere si algún día viene).
- Timer/servicio de systemd para el revisor, instalación en el PATH, push, PR y CI.
- Crear o leer claves, `hefesto.txt` o `muni-excluir.txt` reales; llamadas reales a la API o a Telegram.
- `/scan` y preguntas a un LLM desde la consola (la de ventas las tenía): la consola nueva es de solo lectura.
- Reescanear en la misma corrida un repo que quedó NO_VERIFICADO porque la clave se agotó A MITAD del escaneo
  (queda para la corrida siguiente, que lo retoma por no estar aprobado).
- `.githooks/` y la skill del arquitecto.

PLAN_LISTO
