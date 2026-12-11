# Plan de continuación: validación y reconciliación (slug `refactoring-guru-arquitecto`)

Reglas generales para quien implemente:
- Haz exactamente lo escrito. Si un "esperado" no coincide con lo que ves, **detente y reporta**. No improvises ni fuerces nada (nada de `--force`, `--3way`, `reset --hard`, `stash`, `checkout --`).
- No leas, imprimas ni copies valores de secretos. Nómbralos solo por su variable.
- No hagas `push` ni `merge` a ningún remoto.
- Orden de ejecución: A → B → C → D. B y C son independientes entre sí. D depende de que B y C estén verdes.
- Directorio de trabajo de B, C y D: `/home/cesar/Dev/worktrees/scripts-refactoring-guru` (rama `feature/minimax-refactoring-guru-arquitecto`).
- La Tarea A opera en otro repo (`/home/cesar/.config-claude`). Ese repo está fuera de mi sandbox y no pude leerlo. Todo lo que afirmo de él viene del enunciado y por eso cada paso lleva una verificación previa y una condición de parada.

## Diagnóstico

**Detector secundario (`pattern-detector.py`)**
- No tiene suite propia. `tests/test_detector_rules.py:21-23` solo carga el principal (`universal-pattern-detector`).
- CLI propia, `pattern-detector.py:909-916`. Acepta `ruta`, `--json`, `--max-smells`, `--conveniencia`. No acepta `--todo`, `--base` ni `--with-semgrep`.
- Pasar `--todo` termina con exit 2 de argparse ("unrecognized arguments"). No es un traceback; el mismo mensaje aparece en `verificacion.txt:37-42` para otro flag.
- El JSON del secundario usa `total_smells` (`:943`). El del principal usa `total` y `por_severidad` (`universal-pattern-detector:1544-1546`). Son contratos distintos y deben seguir así.
- Brecha real: `HIGH_CYCLOMATIC`.
  - El principal tiene `UMBRAL_CICLOMATICAS = 10` (`universal-pattern-detector:284`), `_eval_chain` (`:489-497`), el mapeo en `EVALUADORES` (`:509`) y la medición por AST de Python (`:1091-1100`), que es solo para `.py`.
  - El secundario no tiene nada de eso: `UMBRAL_*` en `pattern-detector.py:228-234`, `SLUG_POR_TIPO` en `:236-245`, `EVALUADORES` en `:427-436`.
  - Tampoco importa `ast`, y su `analizar_archivo` (`:704-861`) no analiza AST de Python.
- Diferencias de texto que NO se tocan: los `motivo`/`regla` de varios evaluadores, y el `patron` de `LARGE_CLASS`. En el secundario cae al smell "Large Class"; en el principal es "Extract Class" (`universal-pattern-detector:223`). Por eso la paridad de `LARGE_CLASS` compara solo `conveniente` y `umbral`.

**Auditor (`audit-ecosistema-patrones.py`)**
- Solo escribe el reporte (`:648` mkdir, `:681` write_text). No invoca git. No hay ningún test que lo demuestre.
- Tolerancia ya implementada: manifiesto ausente (`:153-155`), PyYAML ausente (`:156-158`), timeout (`:367-368`), exit 2 solo si falla el export (`:798-804`).
- Casi no tiene tests de eso. `tests/test_audit_ecosistema.py:375-422` solo cubre ruta inexistente y detector con exit 2.
- Agujero de robustez: `Path.exists()` (`:352`) y `Path.is_dir()` (`:189`) lanzan `PermissionError` si el directorio padre no es accesible. Eso rompería el auditor con traceback.
- El stub del detector (`tests/test_audit_ecosistema.py:23-58`) no puede simular lentitud.
- La matriz tiene la columna "Conveniente" (`sí`/`no`/`-`), pero el reporte Markdown (`:644-681`) no explica que `no` es una sugerencia y no trabajo pendiente.

**Catálogos**
- El versionado está en `api-exports/refactoring-guru/catalog.json`.
- El operativo está en `~/.config/universal-pattern-detector/refactoring_guru_catalog.json`. Está fuera del repo y no pude leerlo. No hay test que fije que ambos tienen los mismos slugs.
- El extractor ya valida 22 patrones y 23 smells (`tests/test_extract_refactoring_guru.py:236-245`). No hace falta tocarlo.

**Skill del arquitecto (repo `/home/cesar/.config-claude`)**
- Verificado solo por el enunciado, no por mí.
- `main` tiene trabajo ajeno sin commitear.
- La rama `feature/minimax-patron-arquitecto` (worktree `config-claude-t4b`) tiene el fix SIGPIPE de los 3 hooks sin commitear.
- Los hooks que `settings.json` realmente ejecuta están en `/home/cesar/.config-claude/hooks/arquitecto-*.sh`, sin seguimiento y sin el fix.

---

## Tarea A: Fix SIGPIPE commiteado y llegando a los hooks vivos (repo `/home/cesar/.config-claude`)

**Variables para todos los comandos de esta tarea:**
```bash
P=/home/cesar/.config-claude
WT=/home/cesar/Dev/worktrees/config-claude-t4b
SKILL=skills/minimax-con-arquitecto-claude
mkdir -p /tmp/tareaA
```

**Archivos:**
- Modifica, vía commit en la rama y vía parche en `main`, los 3 hooks `arquitecto-*.sh` que figuren en `git -C $WT diff --name-only`.
- Modifica por copia las 3 copias vivas `$P/hooks/arquitecto-*.sh`.
- No edites ningún otro archivo.

### A0. Reconocimiento (solo lectura)
```bash
git -C $P rev-parse --abbrev-ref HEAD; git -C $P rev-parse --short HEAD     # main / 843e489
git -C $P status --short | sort > /tmp/tareaA/status-antes.txt
git -C $P stash list > /tmp/tareaA/stash-antes.txt
wc -l /tmp/tareaA/status-antes.txt                                          # anota el nº (esperado ~17)
git -C $WT rev-parse --abbrev-ref HEAD; git -C $WT rev-parse --short HEAD  # feature/minimax-patron-arquitecto / 7fc80a0
git -C $WT status --short                                                   # esperado: SOLO 3 líneas " M ...arquitecto-*.sh"
HOOKS=$(git -C $WT diff --name-only); echo "$HOOKS"                         # 3 rutas, todas terminan en arquitecto-<algo>.sh
```
**Paradas:**
- Si `status-antes.txt` contiene rutas que coinciden con `(\.env|secret|token|credential|\.pem|\.key|id_rsa|\.sops|auth\.json)` (comprueba solo nombres de ruta, no contenido), **detente y reporta**: no se commitea nada.
- Si `$HOOKS` no son exactamente 3 archivos `arquitecto-*.sh`, detente.

### A1. Confirmar que el diff del worktree es solo el movimiento del `cat`
```bash
for f in $HOOKS; do
  echo "== $f"
  git -C $WT diff -U0 -- "$f" | grep -E '^\+[^+]' | sed 's/^+[[:space:]]*//'
  echo "-- quitado:"
  git -C $WT diff -U0 -- "$f" | grep -E '^-[^-]' | sed 's/^-[[:space:]]*//'
done
```
Esperado, por archivo:
- Las líneas añadidas contienen `entrada="$(cat)"` (y como mucho comentarios que empiezan con `#`).
- Las líneas quitadas contienen `entrada="$(cat)"`.
- Cualquier otra línea de código, detente y reporta.

Comprobación de orden. Debe cumplirse para los 3 archivos en el worktree, sin salida de error:
```bash
orden_ok() { # $1 = archivo
  c=$(grep -n 'entrada="$(cat)"' "$1" | head -1 | cut -d: -f1)
  e=$(grep -n 'exit 0' "$1" | head -1 | cut -d: -f1)
  [ -n "$c" ] && { [ -z "$e" ] || [ "$c" -lt "$e" ]; } && echo "OK $1 (cat=$c exit0=${e:-n/a})" || { echo "FALLA $1"; return 1; }
}
for f in $HOOKS; do orden_ok "$WT/$f"; done
```

### A2. Commitear el fix en la rama (worktree)
```bash
git -C $WT add -- $HOOKS
git -C $WT commit -m "fix(hooks): leer stdin antes de las salidas tempranas (evita SIGPIPE)"
git -C $WT status --short                      # esperado: vacío (salvo untracked ajenos si los hubiera)
git -C $WT show --stat --format=%h HEAD        # esperado: exactamente los 3 hooks
git -C $WT diff HEAD~1 HEAD > /tmp/tareaA/fix-sigpipe.patch
```

### A3. Preservar el trabajo ajeno de `main` en una rama `wip/` SIN tocar el checkout
Se usa un índice temporal. No cambia HEAD, ni el índice real, ni el working tree. No usar `git stash` ni `git switch`.
```bash
cd $P
export GIT_INDEX_FILE=$(mktemp -d)/index
git read-tree HEAD
git add -A
TREE=$(git write-tree)
WIP1=$(git commit-tree "$TREE" -p HEAD -m "wip: trabajo sin commitear de main (snapshot previo al fix SIGPIPE, 2026-10-27)")
unset GIT_INDEX_FILE
git branch wip/main-sin-commitear-20261027 "$WIP1"
echo "$WIP1" > /tmp/tareaA/wip1.txt
git diff --stat main wip/main-sin-commitear-20261027      # esperado: lista los mismos paths que status-antes.txt
git status --short | sort | diff - /tmp/tareaA/status-antes.txt && echo "STATUS INTACTO"
```
Esperado: `STATUS INTACTO`. Si `git add -A` falla o el diff no coincide con el status, detente.

### A4. Aplicar el fix al working tree de `main` (la copia instalada) y a los hooks vivos
Antes de tocar nada, comprueba que cada hook vivo es idéntico al de la skill en `main`. Esto confirma que no hay contenido extra que perder.
```bash
cd $P
for f in $HOOKS; do b=$(basename "$f"); cmp "hooks/$b" "$f" && echo "IGUAL hooks/$b"; done
grep -n 'arquitecto-' settings.json | head      # solo para confirmar que referencia $HOME/.claude/hooks/arquitecto-*.sh; no imprimas nada más del archivo
for f in $HOOKS; do b=$(basename "$f"); [ "$(readlink -f $HOME/.claude/hooks/$b)" = "$P/hooks/$b" ] && echo "VIVO $b" || echo "NO COINCIDE $b"; done
```
Paradas:
- Si algún `cmp` difiere, detente (el hook vivo tiene contenido que la skill no).
- Si algún hook sale `NO COINCIDE`, detente.

Aplicar el parche. No uses `--3way` ni `cp` forzado sobre la skill:
```bash
git apply --check /tmp/tareaA/fix-sigpipe.patch && git apply /tmp/tareaA/fix-sigpipe.patch
for f in $HOOKS; do cp "$P/$f" "$P/hooks/$(basename $f)"; done      # cp sobre archivo existente conserva su modo de ejecución
```
Si `git apply --check` falla, detente y reporta. No fuerces.

### A5. Verificación (todo debe pasar)
```bash
cd $P
for f in $HOOKS; do b=$(basename "$f")
  bash -n "$f" && bash -n "hooks/$b" && echo "SINTAXIS OK $b"
  cmp "$f" "hooks/$b" && echo "CMP vivo==skill $b"
  cmp "$f" "$WT/$f"   && echo "CMP skill-main==rama $b"
  orden_ok "$f"; orden_ok "hooks/$b"
  [ -x "hooks/$b" ] && echo "EJECUTABLE $b"
done
git rev-parse --abbrev-ref HEAD; git rev-parse --short HEAD    # main / 843e489 (sin cambios)
git stash list | diff - /tmp/tareaA/stash-antes.txt && echo "STASH SIN CAMBIOS"
git status --short | sort > /tmp/tareaA/status-despues.txt
comm -23 /tmp/tareaA/status-antes.txt /tmp/tareaA/status-despues.txt     # esperado: VACÍO (nada de lo anterior desapareció)
```
Se espera que `cmp "$f" "$WT/$f"` (skill en `main` contra la rama) pase. Si falla, **no lo ocultes**: reporta qué difiere. Significa que `main` tenía diferencias propias en ese hook.

### A6. Snapshot final del estado instalado en la misma rama `wip/`
Mismo procedimiento que A3, pero con padre = `$WIP1` y `git branch -f`:
```bash
cd $P
export GIT_INDEX_FILE=$(mktemp -d)/index
git read-tree HEAD && git add -A
TREE=$(git write-tree)
WIP2=$(git commit-tree "$TREE" -p "$(cat /tmp/tareaA/wip1.txt)" -m "wip: estado instalado de main con el fix SIGPIPE aplicado (2026-10-27)")
unset GIT_INDEX_FILE
git branch -f wip/main-sin-commitear-20261027 "$WIP2"
git log --oneline -3 wip/main-sin-commitear-20261027     # 2 commits wip encima de 843e489
git status --short | sort | diff - /tmp/tareaA/status-despues.txt && echo "STATUS INTACTO"
```

### A7. Suite bats de la skill
```bash
find $P/$SKILL -name '*.bats' -print0 | xargs -0 bats 2>&1 | tee /tmp/tareaA/bats.txt | tail -5
grep -c '^ok' /tmp/tareaA/bats.txt; grep -c '^not ok' /tmp/tareaA/bats.txt
```
Esperado:
- `1..N` con N ≥ 121.
- `^ok` es N y `^not ok` es 0.

### Criterios de aceptación
1. `git -C $WT log -1 --stat` muestra el commit del fix con los 3 hooks, y en cada uno `entrada="$(cat)"` queda antes del primer `exit 0`.
2. `cmp` entre `hooks/arquitecto-*.sh` y las copias de la skill en `main` es idéntico, en los 3 hooks.
3. Existe la rama `wip/main-sin-commitear-20261027` con 2 commits y `git stash list` no cambió.
4. `main` sigue siendo el checkout en 843e489 y `comm -23` da vacío. Los demás archivos modificados o sin seguimiento no se tocaron.
5. bats ≥ 121 ok, 0 `not ok`.
6. No hubo push ni merge.

**Nota para el reporte final:** cuando César haga merge de `feature/minimax-patron-arquitecto` a `main`, deberá antes commitear el working tree de `main`. Si no, git rechazará el merge porque los hooks tienen cambios locales. Ese flujo queda fuera de este plan.

---

## Tarea B: Suite del detector secundario + paridad de `HIGH_CYCLOMATIC`

**Archivos:**
- Crea `tests/test_detector_secundario.py`.
- Modifica `pattern-detector.py`.

### B1. Test primero: crea `tests/test_detector_secundario.py` con este contenido COMPLETO
```python
#!/usr/bin/env python3
"""
Tests del detector SECUNDARIO (pattern-detector.py), con su PROPIA CLI.

Herméticos: repos temporales con `git init`, HOME y catálogo aislados (fallback
embebido), sin red. El principal (universal-pattern-detector) solo se usa para
los tests de paridad y de contrato CLI.

    python3 -m unittest tests.test_detector_secundario -v
"""

import importlib.machinery
import importlib.util
import json
import os
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

REPO = Path(__file__).resolve().parent.parent
SECUNDARIO = REPO / "pattern-detector.py"
PRINCIPAL = REPO / "universal-pattern-detector"


def cargar_modulo(ruta, nombre):
    """Importa un detector (con o sin extensión .py) como módulo."""
    loader = importlib.machinery.SourceFileLoader(nombre, str(ruta))
    spec = importlib.util.spec_from_loader(loader.name, loader)
    modulo = importlib.util.module_from_spec(spec)
    loader.exec_module(modulo)
    return modulo


# ----------------------------------------------------------------------------- fixtures

def php_match(brazos):
    """Clase PHP con un `match` de `brazos` ramas."""
    cuerpo = "\n".join("            'k%d' => 'v%d'," % (i, i) for i in range(brazos))
    return (
        "<?php\n\nnamespace App\\Services;\n\nclass Rutas\n{\n"
        "    public function ruta(string $e): string\n    {\n"
        "        return match ($e) {\n" + cuerpo + "\n        };\n    }\n}\n"
    )


def php_clase_con_dependencias(n):
    """Clase PHP cuyo constructor inyecta `n` dependencias de tipos distintos."""
    tipos = "ABCDEFGHIJ"[:n]
    params = ",\n".join(
        "        private readonly Repo%s $repo%s" % (t, t.lower()) for t in tipos
    )
    return (
        "<?php\n\nnamespace App\\Services;\n\nclass Orquestador\n{\n"
        "    public function __construct(\n" + params + "\n    ) {\n    }\n}\n"
    )


def php_metodo_con_argumentos(n):
    """Clase PHP con un método de `n` argumentos."""
    params = ", ".join("int $p%d" % i for i in range(n))
    return (
        "<?php\n\nnamespace App\\Services;\n\nclass Registro\n{\n"
        "    public function registrar(" + params + "): void\n    {\n    }\n}\n"
    )


def py_decision(n):
    """Función Python con `n` bifurcaciones `if` (complejidad = n)."""
    cuerpo = "".join("    if x == %d:\n        return %d\n" % (i, i) for i in range(n))
    return "def decidir(x):\n" + cuerpo + "    return 0\n"


def clase_grande(lineas=400):
    """Clase PHP de `lineas` líneas con una sola dependencia."""
    cuerpo = "\n".join("        $valor%d = %d;" % (i, i) for i in range(lineas))
    return (
        "<?php\n\nnamespace App\\Services;\n\n"
        "class ProcesoPesado\n{\n"
        "    private readonly RepoUnico $repo;\n\n"
        "    public function ejecutar(): void\n    {\n"
        + cuerpo + "\n    }\n}\n"
    )


PHP_CONTROLADOR_PAGO = """<?php

namespace App\\Http\\Controllers;

class PagoController
{
    public function cobrar(array $datos): void
    {
        $cliente = new BancoClient();
        $cliente->enviar($datos);
    }
}
"""

PHP_SERVICIO_CALCULO = """<?php

namespace App\\Services;

class Calculo
{
    public function calcular(array $base): void
    {
        $cliente = new BancoClient();
        $cliente->enviar($base);
    }
}
"""

PHP_CONTROLADOR_HTTP = """<?php

namespace App\\Http\\Controllers;

use Illuminate\\Support\\Facades\\Http;

class TramiteController
{
    public function guardar(array $datos): void
    {
        $r = Http::post('https://ejemplo.invalid/api', $datos);
    }
}
"""

# Capa HTTP propia: llamada externa FUERA de la capa de entrada.
PHP_CLIENTE_HTTP = """<?php

namespace App\\Services;

use Illuminate\\Support\\Facades\\Http;

class ClienteHttp
{
    public function obtener(string $url): mixed
    {
        return Http::get($url);
    }
}
"""

PHP_DOS_TRANSVERSALES = """<?php

namespace App\\Services;

use Illuminate\\Support\\Facades\\DB;
use Illuminate\\Support\\Facades\\Log;

class Proceso
{
    public function ejecutar(): void
    {
        Log::info('inicio');
        DB::transaction(function () {
        });
    }
}
"""

PHP_UNA_TRANSVERSAL = """<?php

namespace App\\Services;

use Illuminate\\Support\\Facades\\Log;

class Proceso
{
    public function ejecutar(): void
    {
        Log::info('inicio');
    }
}
"""


# ----------------------------------------------------------------------------- base

class BaseSecundario(unittest.TestCase):
    """Repo temporal con git init + HOME y catálogo aislados (siempre fallback embebido)."""

    def setUp(self):
        self._tmp = tempfile.TemporaryDirectory(prefix="det2-")
        self.addCleanup(self._tmp.cleanup)
        raiz = Path(self._tmp.name)
        self.base = raiz / "repo"
        self.home = raiz / "home"
        self.base.mkdir()
        self.home.mkdir()
        subprocess.run(["git", "init", "-q", str(self.base)], check=True, capture_output=True)

    def escribir(self, relativa, texto):
        destino = self.base / relativa
        destino.parent.mkdir(parents=True, exist_ok=True)
        destino.write_text(texto, encoding="utf-8")

    def correr(self, ejecutable, *args):
        env = dict(
            os.environ,
            HOME=str(self.home),
            REFACTORING_GURU_CATALOG=str(self.home / "no-existe.json"),
        )
        return subprocess.run(
            [sys.executable, str(ejecutable), *args],
            capture_output=True, text=True, env=env, cwd=str(REPO),
        )

    def json_de(self, ejecutable, *args, codigos=(0,)):
        res = self.correr(ejecutable, *args)
        self.assertIn(res.returncode, codigos, res.stderr)
        return json.loads(res.stdout)

    def items_secundario(self, tipo):
        data = self.json_de(SECUNDARIO, "--json", str(self.base))
        return [i for i in data["items"] if i.get("tipo") == tipo]

    def items_principal(self, tipo):
        data = self.json_de(PRINCIPAL, "--json", "--todo", str(self.base), codigos=(0, 1))
        return [i for i in data["items"] if i.get("tipo") == tipo]


# ----------------------------------------------------------------------------- positivos

class TestReglasPositivas(BaseSecundario):
    """Cada regla cuantitativa recomienda el patrón y deja el umbral medido como evidencia."""

    def test_strategy_con_tres_ramas_es_conveniente(self):
        self.escribir("app/Services/Rutas.php", php_match(3))
        items = self.items_secundario("SWITCH_ABUSE")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertIn("Strategy", conv["patron"])
        self.assertIn("medido: 3", conv["umbral"])

    def test_factory_en_controlador_es_conveniente(self):
        self.escribir("app/Http/Controllers/PagoController.php", PHP_CONTROLADOR_PAGO)
        items = self.items_secundario("HARDCODED_COUPLING")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertIn("capa de entrada = sí", conv["umbral"])

    def test_adapter_en_controlador_sin_capa_propia_es_conveniente(self):
        self.escribir("app/Http/Controllers/TramiteController.php", PHP_CONTROLADOR_HTTP)
        items = self.items_secundario("RAW_EXTERNAL_API")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertIn("Adapter", conv["patron"])
        self.assertIn("capa de entrada = sí, capa propia = no", conv["umbral"])

    def test_builder_con_siete_argumentos_es_conveniente(self):
        self.escribir("app/Services/Registro.php", php_metodo_con_argumentos(7))
        items = self.items_secundario("LONG_PARAM_LIST")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertIn("medido: 7 argumentos, 0 arrays", conv["umbral"])

    def test_facade_con_seis_dependencias_es_conveniente(self):
        self.escribir("app/Services/Orquestador.php", php_clase_con_dependencias(6))
        items = self.items_secundario("HIGH_COUPLING")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertIn("Facade", conv["patron"])
        self.assertIn("medido: 6", conv["umbral"])

    def test_decorator_con_dos_preocupaciones_es_conveniente(self):
        self.escribir("app/Services/Proceso.php", PHP_DOS_TRANSVERSALES)
        items = self.items_secundario("CROSS_CUTTING")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertIn("medido: 2", conv["umbral"])


# ----------------------------------------------------------------------------- negativos

class TestReglasNegativas(BaseSecundario):
    """No se recomienda patrón con 2 ramas, 5 dependencias, una sola preocupación, etc."""

    def test_strategy_con_dos_ramas_no_es_conveniente(self):
        self.escribir("app/Services/Rutas.php", php_match(2))
        items = self.items_secundario("SWITCH_ABUSE")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertFalse(conv["conveniente"], conv)
        self.assertIn("medido: 2", conv["umbral"])

    def test_factory_fuera_de_la_capa_de_entrada_no_es_conveniente(self):
        self.escribir("app/Services/Calculo.php", PHP_SERVICIO_CALCULO)
        items = self.items_secundario("HARDCODED_COUPLING")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertFalse(conv["conveniente"], conv)
        self.assertIn("capa de entrada = no", conv["umbral"])

    def test_adapter_con_capa_http_propia_no_es_conveniente(self):
        self.escribir("app/Http/Controllers/TramiteController.php", PHP_CONTROLADOR_HTTP)
        self.escribir("app/Services/ClienteHttp.php", PHP_CLIENTE_HTTP)
        items = self.items_secundario("RAW_EXTERNAL_API")
        self.assertEqual(len(items), 1, items)
        conv = items[0]["conveniencia"]
        self.assertFalse(conv["conveniente"], conv)
        self.assertIn("capa propia = sí", conv["umbral"])

    def test_builder_con_cinco_argumentos_no_se_reporta(self):
        self.escribir("app/Services/Registro.php", php_metodo_con_argumentos(5))
        self.assertEqual(self.items_secundario("LONG_PARAM_LIST"), [])

    def test_facade_con_cinco_dependencias_no_se_reporta(self):
        self.escribir("app/Services/Orquestador.php", php_clase_con_dependencias(5))
        self.assertEqual(self.items_secundario("HIGH_COUPLING"), [])

    def test_decorator_con_una_sola_preocupacion_no_se_reporta(self):
        self.escribir("app/Services/Proceso.php", PHP_UNA_TRANSVERSAL)
        self.assertEqual(self.items_secundario("CROSS_CUTTING"), [])


# ----------------------------------------------------------------------------- ciclomática y paridad

class TestCiclomaticaYParidad(BaseSecundario):

    def test_secundario_reporta_high_cyclomatic_con_once_ramas(self):
        self.escribir("app/decision.py", py_decision(11))
        items = self.items_secundario("HIGH_CYCLOMATIC")
        self.assertEqual(len(items), 1, items)
        item = items[0]
        conv = item["conveniencia"]
        self.assertTrue(conv["conveniente"], conv)
        self.assertEqual(conv["umbral"], "más de 10 ramas (medido: 11)")
        self.assertEqual(conv["patron"], "Chain of Responsibility")
        self.assertTrue(item["url"].startswith("https://refactoring.guru/"), item["url"])
        self.assertIn("Complejidad Ciclomática", item["smell"])

    def test_secundario_no_reporta_high_cyclomatic_con_diez_ramas(self):
        self.escribir("app/decision.py", py_decision(10))
        self.assertEqual(self.items_secundario("HIGH_CYCLOMATIC"), [])

    def test_paridad_con_el_principal_en_high_cyclomatic(self):
        self.escribir("app/decision.py", py_decision(11))
        sec = self.items_secundario("HIGH_CYCLOMATIC")
        pri = self.items_principal("HIGH_CYCLOMATIC")
        self.assertEqual(len(sec), 1, sec)
        self.assertEqual(len(pri), 1, pri)
        self.assertEqual(sec[0]["linea"], pri[0]["linea"])
        self.assertEqual(sec[0]["detalle"], pri[0]["detalle"])
        self.assertEqual(sec[0]["conveniencia"], pri[0]["conveniencia"])

    def test_paridad_con_el_principal_en_large_class(self):
        self.escribir("app/Services/ProcesoPesado.php", clase_grande(400))
        sec = self.items_secundario("LARGE_CLASS")
        pri = self.items_principal("LARGE_CLASS")
        self.assertEqual(len(sec), 1, sec)
        self.assertEqual(len(pri), 1, pri)
        self.assertTrue(sec[0]["conveniencia"]["conveniente"])
        self.assertEqual(sec[0]["conveniencia"]["conveniente"], pri[0]["conveniencia"]["conveniente"])
        self.assertEqual(sec[0]["conveniencia"]["umbral"], pri[0]["conveniencia"]["umbral"])


# ----------------------------------------------------------------------------- evaluadores (módulo)

CASOS_COMUNES = {
    "_eval_strategy": [({"ramas": n}, {}) for n in (0, 1, 2, 3, 4, 10)],
    "_eval_factory": [({"capa_entrada": v}, {}) for v in (True, False)],
    "_eval_adapter": [({"capa_entrada": a}, {"capa_http_propia": b})
                      for a in (True, False) for b in (True, False)],
    "_eval_builder": [({"argumentos": a, "arrays_asociativos": r}, {})
                      for a in (0, 5, 6, 9) for r in (0, 1)],
    "_eval_large_class": [({"lineas": l, "metodos": m}, {})
                          for l in (0, 350, 351) for m in (0, 20, 21)],
    "_eval_facade": [({"dependencias": n}, {}) for n in (0, 5, 6, 9)],
    "_eval_decorator": [({"tipos": t}, {}) for t in ([], ["logging"], ["logging", "cache"])],
    "_eval_command": [({"lineas": n}, {}) for n in (0, 50, 51, 200)],
}

UMBRALES = (
    "UMBRAL_RAMAS", "UMBRAL_ARGUMENTOS", "UMBRAL_DEPENDENCIAS", "UMBRAL_TRANSVERSALES",
    "UMBRAL_LINEAS_METODO", "UMBRAL_CICLOMATICAS", "UMBRAL_LINEAS_CLASE", "UMBRAL_METODOS_CLASE",
)


class TestContratoDeEvaluadores(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.sec = cargar_modulo(SECUNDARIO, "pattern_detector_secundario_bajo_prueba")
        cls.pri = cargar_modulo(PRINCIPAL, "universal_pattern_detector_bajo_prueba")

    def test_los_evaluadores_deciden_exactamente_en_el_umbral(self):
        sec = self.sec
        self.assertFalse(sec._eval_strategy({"ramas": 2}, {})[0])
        self.assertTrue(sec._eval_strategy({"ramas": 3}, {})[0])
        self.assertFalse(sec._eval_facade({"dependencias": 5}, {})[0])
        self.assertTrue(sec._eval_facade({"dependencias": 6}, {})[0])
        self.assertFalse(sec._eval_decorator({"tipos": ["logging"]}, {})[0])
        self.assertTrue(sec._eval_decorator({"tipos": ["logging", "cache"]}, {})[0])
        self.assertFalse(sec._eval_builder({"argumentos": 5, "arrays_asociativos": 0}, {})[0])
        self.assertTrue(sec._eval_builder({"argumentos": 6, "arrays_asociativos": 0}, {})[0])
        self.assertFalse(sec._eval_large_class({"lineas": 350, "metodos": 20}, {})[0])
        self.assertTrue(sec._eval_large_class({"lineas": 351, "metodos": 0}, {})[0])
        self.assertFalse(sec._eval_command({"lineas": 50}, {})[0])
        self.assertTrue(sec._eval_command({"lineas": 51}, {})[0])
        self.assertFalse(sec._eval_chain({"ramas": 10}, {})[0])
        self.assertTrue(sec._eval_chain({"ramas": 11}, {})[0])

    def test_los_umbrales_son_identicos_al_principal(self):
        for nombre in UMBRALES:
            with self.subTest(umbral=nombre):
                self.assertEqual(getattr(self.sec, nombre), getattr(self.pri, nombre), nombre)

    def test_los_evaluadores_comunes_toman_la_misma_decision_que_el_principal(self):
        for nombre, casos in CASOS_COMUNES.items():
            for med, ctx in casos:
                with self.subTest(evaluador=nombre, med=med, ctx=ctx):
                    self.assertEqual(
                        getattr(self.sec, nombre)(med, ctx)[0],
                        getattr(self.pri, nombre)(med, ctx)[0],
                    )


# ----------------------------------------------------------------------------- contratos CLI separados

class TestContratosCli(BaseSecundario):
    """Los dos detectores tienen CLI y JSON distintos: no se unifican."""

    def test_el_secundario_rechaza_todo(self):
        self.escribir("app/Services/Rutas.php", php_match(3))
        res = self.correr(SECUNDARIO, "--todo", str(self.base))
        self.assertEqual(res.returncode, 2, res.stderr)
        self.assertIn("unrecognized arguments", res.stderr)
        self.assertIn("--todo", res.stderr)
        ayuda = self.correr(SECUNDARIO, "--help")
        self.assertEqual(ayuda.returncode, 0)
        self.assertNotIn("--todo", ayuda.stdout)
        self.assertIn("--conveniencia", ayuda.stdout)

    def test_el_principal_acepta_todo(self):
        self.escribir("app/Services/Rutas.php", php_match(3))
        data = self.json_de(PRINCIPAL, "--json", "--todo", str(self.base), codigos=(0, 1))
        self.assertIn("items", data)

    def test_cada_json_tiene_su_propio_contrato(self):
        self.escribir("app/Services/Rutas.php", php_match(3))
        sec = self.json_de(SECUNDARIO, "--json", str(self.base))
        pri = self.json_de(PRINCIPAL, "--json", "--todo", str(self.base), codigos=(0, 1))
        self.assertIn("total_smells", sec)
        self.assertNotIn("total", sec)
        self.assertNotIn("por_severidad", sec)
        self.assertIn("total", pri)
        self.assertIn("por_severidad", pri)
        self.assertNotIn("total_smells", pri)


if __name__ == "__main__":
    unittest.main()
```

**Verificación previa a implementar (debe FALLAR):**
```bash
cd /home/cesar/Dev/worktrees/scripts-refactoring-guru
python3 -m unittest tests.test_detector_secundario 2>&1 | tail -15
```
Esperado: `Ran 22 tests` y `FAILED`. Fallan exactamente 4 (FAIL o ERROR):
- `test_secundario_reporta_high_cyclomatic_con_once_ramas`
- `test_paridad_con_el_principal_en_high_cyclomatic`
- `test_los_evaluadores_deciden_exactamente_en_el_umbral` (`_eval_chain`)
- `test_los_umbrales_son_identicos_al_principal` (`UMBRAL_CICLOMATICAS`)

Los otros 18 pasan. Si fallan más de esos 4, el fixture o el helper está mal: corrígelo antes de tocar el detector.

### B2. Implementar en `pattern-detector.py`
Cambios exactos, todos en ese archivo. No toques el principal.

1. **Import.** Añade `import ast` en la línea 16, justo antes de `import sys`.
2. **`CATALOGO_PATRONES`.** Pon una coma tras la llave de cierre de la entrada `"CROSS_CUTTING"` (línea 74). Añade a continuación, copiada del principal (`universal-pattern-detector:107-113`):
   ```python
       "HIGH_CYCLOMATIC": {
           "smell": "Alta Complejidad Ciclomática (Complex Conditional Logic)",
           "descripcion": "Anidamiento excesivo de condicionales y bucles que disparan las rutas de ejecución independientes (> 10).",
           "patron": "Replace Conditional with Polymorphism / Chain of Responsibility",
           "url": "https://refactoring.guru/design-patterns/chain-of-responsibility",
           "solucion": "Dividir las bifurcaciones en eslabones de una Cadena de Responsabilidad o despachar handlers polimórficos."
       }
   ```
3. **`REGLA_CHAIN`.** Añádela tras `REGLA_LARGE_CLASS` (línea 112), con el texto EXACTO:
   ```python
   REGLA_CHAIN = (
       "Conveniente cuando la complejidad ciclomática supera las 10 ramas: reemplaza los condicionales por "
       "polimorfismo (handlers o cadena de responsabilidad)."
   )
   ```
4. **`CATALOGO_FALLBACK["patrones"]`.** Añade tras la entrada `"command"`:
   ```python
           "chain-of-responsibility": {
               "nombre": "Chain of Responsibility",
               "categoria": "Comportamiento",
               "url": "https://refactoring.guru/design-patterns/chain-of-responsibility",
               "conveniencia": {
                   "conveniente_si": ["La complejidad ciclomática supera las 10 ramas."],
                   "no_conveniente_si": ["La complejidad no supera las 10 ramas."],
                   "regla": REGLA_CHAIN,
                   "origen": "fallback embebido",
               },
           },
   ```
5. **`CATALOGO_FALLBACK["smells"]`.** Añade tras `"CROSS_CUTTING"`:
   ```python
           "HIGH_CYCLOMATIC": {"nombre": "Complex Conditional Logic", "categoria": "Complex Conditional Logic",
                               "url": "https://refactoring.guru/smells/complex-conditional-logic",
                               "conveniencia": {"regla": REGLA_CHAIN, "origen": "fallback embebido"}},
   ```
6. **Umbral.** Añade `UMBRAL_CICLOMATICAS = 10` tras `UMBRAL_LINEAS_METODO = 50` (línea 232).
7. **`SLUG_POR_TIPO`.** Añade `"HIGH_CYCLOMATIC": "chain-of-responsibility",` al final del diccionario.
8. **Evaluador.** Antes de `EVALUADORES` añade `_eval_chain` copiando el del principal (`universal-pattern-detector:489-497`) sin anotaciones de tipo. Los textos deben ser idénticos carácter a carácter. Añade `"HIGH_CYCLOMATIC": _eval_chain,` a `EVALUADORES`.
   ```python
   def _eval_chain(med, ctx):
       ramas = int(med.get("ramas", 0))
       conveniente = ramas > UMBRAL_CICLOMATICAS
       if conveniente:
           motivo = (f"El método tiene {ramas} ramas de decisión: conviene reemplazar los condicionales por "
                     "polimorfismo (handlers o cadena de responsabilidad).")
       else:
           motivo = (f"El método tiene {ramas} ramas de decisión: la complejidad no justifica una cadena.")
       return (conveniente, f"más de {UMBRAL_CICLOMATICAS} ramas (medido: {ramas})", motivo)
   ```
9. **Medición, solo `.py`.** Añade esta función antes de `analizar_archivo`. Es la misma medición del principal (`:1092`).
   ```python
   def _hallazgos_ciclomaticos_python(ruta_archivo, contenido):
       """HIGH_CYCLOMATIC de un archivo Python: misma medición y umbral que el detector principal."""
       try:
           arbol = ast.parse(contenido, filename=str(ruta_archivo))
       except Exception:
           return []
       res = []
       for nodo in ast.walk(arbol):
           if not isinstance(nodo, (ast.FunctionDef, ast.AsyncFunctionDef)):
               continue
           bifurcaciones = sum(1 for sub in ast.walk(nodo)
                               if isinstance(sub, (ast.If, ast.For, ast.While, ast.ExceptHandler, ast.With)))
           if bifurcaciones > UMBRAL_CICLOMATICAS:
               res.append({
                   'tipo': 'HIGH_CYCLOMATIC',
                   'archivo': str(ruta_archivo),
                   'linea': getattr(nodo, 'lineno', 1),
                   'detalle': f"Método '{nodo.name}' excede umbral de complejidad ciclomática ({bifurcaciones} ramas).",
                   'medicion': {'ramas': bifurcaciones},
               })
       return res
   ```
   Llámala en `analizar_archivo`, justo ANTES de la línea `perfil = {"contexto": ctx, ...}` (línea 860):
   ```python
       if ext == '.py':
           hallazgos.extend(_hallazgos_ciclomaticos_python(ruta_archivo, contenido))
   ```

**Verificación:**
```bash
cd /home/cesar/Dev/worktrees/scripts-refactoring-guru
python3 -m unittest tests.test_detector_secundario -v 2>&1 | tail -4
python3 pattern-detector.py --json tests/fixtures/smells_sample.php | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["total_smells"], sorted({i["tipo"] for i in d["items"]}))'
python3 -m unittest tests.test_detector_rules 2>&1 | tail -3
```
Salidas esperadas:
- Línea final de la primera: `OK`, precedida de `Ran 22 tests`.
- Segunda: `8 ['CROSS_CUTTING', 'HARDCODED_COUPLING', 'HIGH_COUPLING', 'LONG_PARAM_LIST', 'RAW_EXTERNAL_API', 'SWITCH_ABUSE']`.
- Tercera: `Ran 13 tests` y `OK`.

**Commit:** `git add tests/test_detector_secundario.py pattern-detector.py && git commit -m "test(detector): suite del detector secundario y HIGH_CYCLOMATIC con paridad"`

**Criterios de aceptación:**
1. Los 22 tests pasan.
2. Cada regla (Strategy, Factory, Adapter, Builder, Facade, Decorator) se prueba en positivo con umbral medido, y en negativo.
3. El secundario emite `HIGH_CYCLOMATIC` con el mismo umbral, y su `conveniencia` es igual a la del principal.
4. `--todo` queda fijado como rechazado en el secundario.
5. El fixture `smells_sample.php` sigue dando 8 smells.

---

## Tarea C: Pruebas del auditor, catálogos y leyenda de conveniencia

**Archivos:**
- Modifica `tests/test_audit_ecosistema.py`.
- Modifica `audit-ecosistema-patrones.py`.
- Crea `tests/test_catalogos_sincronizados.py`.

### C1. Test de catálogos (nuevo archivo, COMPLETO)
`tests/test_catalogos_sincronizados.py`:
```python
#!/usr/bin/env python3
"""El catálogo versionado y el operativo deben tener el MISMO conjunto de slugs.

El operativo vive fuera del repo (estado de la máquina): si no existe, el test se omite.

    python3 -m unittest tests.test_catalogos_sincronizados -v
"""

import json
import unittest
from pathlib import Path

REPO = Path(__file__).resolve().parent.parent
VERSIONADO = REPO / "api-exports" / "refactoring-guru" / "catalog.json"
OPERATIVO = Path.home() / ".config" / "universal-pattern-detector" / "refactoring_guru_catalog.json"


class TestCatalogosSincronizados(unittest.TestCase):

    def test_versionado_y_operativo_tienen_los_mismos_slugs(self):
        self.assertTrue(VERSIONADO.is_file(), f"falta el catálogo versionado {VERSIONADO}")
        if not OPERATIVO.is_file():
            self.skipTest(f"no existe el catálogo operativo {OPERATIVO}")
        versionado = json.loads(VERSIONADO.read_text(encoding="utf-8"))
        operativo = json.loads(OPERATIVO.read_text(encoding="utf-8"))
        self.assertEqual(sorted(versionado["patrones"]), sorted(operativo["patrones"]))
        self.assertEqual(sorted(versionado["smells"]), sorted(operativo["smells"]))


if __name__ == "__main__":
    unittest.main()
```
**Verificación:** `python3 -m unittest tests.test_catalogos_sincronizados -v 2>&1 | tail -4`. Esperado: `Ran 1 test` y `OK`. Si sale `skipped=1`, reporta que el operativo no existe. Si falla por slugs distintos, **reporta cuáles**: no copies ni regeneres el catálogo (regenerarlo es decisión de César).

### C2. Cambios de infraestructura en `tests/test_audit_ecosistema.py`
1. Añade `import hashlib` (junto a `import json`).
2. Tras `SCRIPT = ...` añade `DETECTOR_REAL = RAIZ / "universal-pattern-detector"`.
3. En `STUB_DETECTOR`:
   - Cambia los imports a `import json` / `import os` / `import sys` / `import time`.
   - Justo después del bloque `if registro: ... fh.write(...)` (y antes de `argv = sys.argv[1:]`) inserta, sin barras invertidas:
   ```python
   espera = os.environ.get("AUDIT_STUB_SLEEP")
   if espera and os.environ.get("AUDIT_STUB_SLEEP_EN", "") in sys.argv[-1]:
       time.sleep(float(espera))
   ```
4. En `BaseAuditor.correr`, junto a los otros `env.pop(...)`, añade:
   ```python
   env.pop("AUDIT_STUB_SLEEP", None)
   env.pop("AUDIT_STUB_SLEEP_EN", None)
   ```

### C3. Tests nuevos: añádelos ANTES de `if __name__ == "__main__":`
```python
class TestSoloLectura(BaseAuditor):
    """El auditor no modifica el índice ni el working tree de los repos auditados."""

    def _git(self, repo, *args):
        env = dict(os.environ, GIT_OPTIONAL_LOCKS="0")
        proc = subprocess.run(
            ["git", "-C", str(repo), *args], capture_output=True, text=True, env=env
        )
        self.assertEqual(proc.returncode, 0, f"git {' '.join(args)} falló: {proc.stderr}")
        return proc.stdout

    def _instantanea(self, repo):
        return {
            "indice_sha256": hashlib.sha256((repo / ".git" / "index").read_bytes()).hexdigest(),
            "ls_files": self._git(repo, "ls-files", "-s"),
            "status": self._git(repo, "status", "--porcelain"),
            "head": self._git(repo, "rev-parse", "HEAD"),
            "archivos": {p.name: p.read_bytes() for p in sorted(repo.glob("*.py"))},
            "raiz_git": sorted(os.listdir(repo / ".git")),
        }

    def test_el_detector_real_no_toca_el_indice_ni_el_working_tree(self):
        repo = self.crear_repo("repo-a")
        self._git(repo, "add", "app.py")
        self._git(
            repo, "-c", "user.name=Prueba", "-c", "user.email=prueba@example.invalid",
            "-c", "commit.gpgsign=false", "commit", "-q", "-m", "base",
        )
        (repo / "app.py").write_text("def hola():\n    return 2\n", encoding="utf-8")  # modificado
        (repo / "staged.py").write_text("X = 1\n", encoding="utf-8")
        self._git(repo, "add", "staged.py")                                            # en el índice
        (repo / "nuevo.py").write_text("Y = 2\n", encoding="utf-8")                    # sin seguimiento
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "python"]}})

        antes = self._instantanea(repo)
        self.assertIn(" M app.py", antes["status"])
        self.assertIn("A  staged.py", antes["status"])
        self.assertIn("?? nuevo.py", antes["status"])

        proc = self.correr(
            "--dry-run", "--sin-escaneo", "--detector", str(DETECTOR_REAL)
        )

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertEqual(self._instantanea(repo), antes)
        filas = _filas(proc.stdout)
        self.assertEqual(len(filas), 1, proc.stdout)
        self.assertNotEqual(filas[0][3], "-", "el detector real debió correr sobre el repo")

    def test_el_auditor_no_invoca_git(self):
        fuente = SCRIPT.read_text(encoding="utf-8")
        self.assertNotIn('"git"', fuente)
        self.assertNotIn("'git'", fuente)


class TestTolerancia(BaseAuditor):
    """Manifiesto ausente, PyYAML ausente, repo inaccesible y timeout: se avisa y se sigue.

    El exit code solo delata el fallo de exportación (2, ya cubierto en TestExportacion);
    el resto de problemas por repo se reportan como AVISO y la fila, con exit 0.
    """

    def _payload_env(self, **extra):
        env = {"AUDIT_STUB_PAYLOAD": json.dumps(_payload())}
        env.update(extra)
        return env

    def _repo_git(self, relativa):
        ruta = self.base / relativa
        ruta.mkdir(parents=True)
        (ruta / "app.py").write_text("x = 1\n", encoding="utf-8")
        subprocess.run(["git", "init", "-q", str(ruta)], check=True, capture_output=True)

    def test_manifiesto_ausente_avisa_y_sigue(self):
        proc = self.correr("--dry-run", "--sin-escaneo", env_extra=self._payload_env())

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("AVISO", proc.stderr)
        self.assertIn("manifiesto no encontrado", proc.stderr)
        self.assertIn(CABECERA, proc.stdout)
        self.assertEqual(_filas(proc.stdout), [])

    def test_manifiesto_ausente_sigue_con_los_repos_descubiertos(self):
        self._repo_git("muni/repo-escaneado")

        proc = self.correr("--dry-run", env_extra=self._payload_env())

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertIn("manifiesto no encontrado", proc.stderr)
        self.assertEqual([f[0] for f in _filas(proc.stdout)], ["repo-escaneado"])

    def test_pyyaml_ausente_avisa_y_sigue_con_los_repos_descubiertos(self):
        self.crear_repo("repo-declarado")
        self.crear_manifiesto({"repo-declarado": {"path": "repo-declarado", "tags": ["muni", "python"]}})
        self._repo_git("muni/repo-escaneado")
        # Un yaml.py que falla al importarse simula PyYAML ausente en el subproceso.
        bloqueo = self.base / "sin-yaml"
        bloqueo.mkdir()
        (bloqueo / "yaml.py").write_text('raise ImportError("PyYAML simulado como ausente")\n', encoding="utf-8")

        proc = self.correr(
            "--dry-run", env_extra=self._payload_env(PYTHONPATH=str(bloqueo))
        )

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("PyYAML no está instalado", proc.stderr)
        self.assertEqual([f[0] for f in _filas(proc.stdout)], ["repo-escaneado"])

    @unittest.skipIf(hasattr(os, "geteuid") and os.geteuid() == 0, "root ignora los permisos de directorio")
    def test_repo_inaccesible_se_avisa_y_se_sigue(self):
        self.crear_repo("repo-ok")
        cerrado = self.base / "cerrado"
        (cerrado / "repo-x").mkdir(parents=True)
        os.chmod(cerrado, 0)
        self.addCleanup(os.chmod, cerrado, 0o700)
        # Sin tag de lenguaje: fuerza también el camino de inferencia por disco.
        self.crear_manifiesto(
            {
                "repo-x": {"path": "cerrado/repo-x", "tags": ["muni"]},
                "repo-ok": {"path": "repo-ok", "tags": ["muni", "laravel"]},
            }
        )

        proc = self.correr("--dry-run", "--sin-escaneo", env_extra=self._payload_env())

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("AVISO", proc.stderr)
        self.assertIn("repo-x", proc.stderr)
        filas = {f[0]: f for f in _filas(proc.stdout)}
        self.assertIn("repo-x", filas)
        self.assertTrue(filas["repo-x"][7].startswith("error:"), filas["repo-x"])
        self.assertEqual(filas["repo-ok"][3], "7")

    def test_repo_que_excede_el_timeout_se_avisa_y_se_sigue(self):
        self.crear_repo("repo-lento")
        self.crear_repo("repo-rapido")
        self.crear_manifiesto(
            {
                "repo-lento": {"path": "repo-lento", "tags": ["muni", "laravel"]},
                "repo-rapido": {"path": "repo-rapido", "tags": ["muni", "laravel"]},
            }
        )

        proc = self.correr(
            "--dry-run", "--sin-escaneo", "--timeout", "1",
            env_extra=self._payload_env(AUDIT_STUB_SLEEP="20", AUDIT_STUB_SLEEP_EN="repo-lento"),
            timeout=60,
        )

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("timeout de 1s", proc.stderr)
        self.assertIn("repo-lento", proc.stderr)
        filas = {f[0]: f for f in _filas(proc.stdout)}
        self.assertTrue(filas["repo-lento"][7].startswith("error: timeout de 1s"), filas["repo-lento"])
        self.assertEqual(filas["repo-rapido"][3], "7")


class TestResumenConveniencia(BaseAuditor):
    """El reporte separa los hallazgos accionables (conveniente=sí) de las sugerencias (no)."""

    def _exportar(self, proyectos, payload):
        for nombre, cfg in proyectos.items():
            if (self.base / cfg["path"]).exists() is False and cfg["path"] != "no-existe":
                self.crear_repo(cfg["path"])
        self.crear_manifiesto(proyectos)
        destino = self.base / "reportes" / "reporte.md"
        proc = self.correr(
            "--export", str(destino), "--sin-escaneo",
            env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(payload)},
        )
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        return destino.read_text(encoding="utf-8")

    def test_el_resumen_cuenta_convenientes_y_sugerencias(self):
        contenido = self._exportar({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}}, _payload())

        self.assertIn("## Resumen de conveniencia", contenido)
        self.assertIn("sugerencias, no trabajo pendiente", contenido)
        self.assertIn(
            "- repo-a: 3 convenientes (accionables), 4 no convenientes (sugerencias, no trabajo pendiente), 0 sin dato",
            contenido,
        )
        self.assertLess(contenido.index("## Matriz comparativa"), contenido.index("## Resumen de conveniencia"))
        self.assertLess(contenido.index("## Resumen de conveniencia"), contenido.index("## Detalle por repo"))

    def test_sin_bloque_conveniencia_todo_cuenta_como_sin_dato(self):
        contenido = self._exportar(
            {"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}}, _payload(conveniencia=False)
        )

        self.assertIn(
            "- repo-a: 0 convenientes (accionables), 0 no convenientes (sugerencias, no trabajo pendiente), 7 sin dato",
            contenido,
        )

    def test_un_repo_con_error_aparece_como_sin_datos(self):
        contenido = self._exportar(
            {
                "repo-roto": {"path": "no-existe", "tags": ["muni", "laravel"]},
                "repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]},
            },
            _payload(),
        )

        self.assertIn("- repo-roto: sin datos (error de auditoría)", contenido)
```
(Si te resulta confuso el helper `_exportar`, es equivalente a hacer `crear_repo` de los paths existentes, `crear_manifiesto`, correr con `--export` y leer el archivo. No lo simplifiques cambiando las aserciones.)

**Verificación previa a implementar (debe FALLAR):**
```bash
python3 -m unittest tests.test_audit_ecosistema 2>&1 | tail -8
```
Esperado: `Ran 24 tests`.
- Fallan los 3 de `TestResumenConveniencia` (falta la sección).
- Falla `test_repo_inaccesible_se_avisa_y_se_sigue` con `PermissionError` en el stderr (Traceback), salvo que Python ≥3.14 o el usuario sea root (en ese caso se omite o pasa).
- Pasan los demás. En particular `TestSoloLectura`, `test_manifiesto_*`, `test_pyyaml_*` y `test_repo_que_excede_el_timeout_*` deberían pasar ya con el código actual: es tolerancia ya existente que faltaba probar.

### C4. Cambios en `audit-ecosistema-patrones.py`
1. **Inaccesibilidad.** En `ejecutar_detector`, sustituye las líneas 352-353 (`if not repo.ruta.exists(): return None, f"la ruta no existe: {repo.ruta}"`) por:
   ```python
       try:
           existe = repo.ruta.exists()
       except OSError as exc:
           return None, f"la ruta no es accesible: {repo.ruta_relativa} ({exc.strerror or exc})"
       if not existe:
           return None, f"la ruta no existe: {repo.ruta}"
   ```
2. **Inaccesibilidad.** En `_contar_extensiones_en_disco`, sustituye `if not ruta.is_dir(): return conteo` (líneas 189-190) por:
   ```python
       try:
           if not ruta.is_dir():
               return conteo
       except OSError:
           return conteo
   ```
3. **Resumen de conveniencia.** Añade estas dos funciones justo antes de `exportar_markdown`:
   ```python
   def _conteo_conveniencia(items: list[dict[str, Any]]) -> tuple[int, int, int]:
       """(convenientes, no convenientes, sin dato) de una lista de hallazgos."""
       si = no = sin_dato = 0
       for item in items:
           bloque = _bloque_conveniencia(item)
           if "conveniente" not in bloque:
               sin_dato += 1
           elif bloque.get("conveniente"):
               si += 1
           else:
               no += 1
       return si, no, sin_dato


   def _resumen_conveniencia(filas: list[Fila]) -> list[str]:
       """Sección del reporte que separa lo accionable (sí) de las sugerencias (no)."""
       lineas = [
           "## Resumen de conveniencia",
           "",
           "- **Leyenda**: `conveniente = sí` es un hallazgo accionable (el umbral medido se cumple); "
           "`conveniente = no` es una sugerencia del detector (el patrón NO conviene en ese contexto), "
           "no trabajo pendiente.",
           "",
       ]
       for fila in filas:
           if fila.error:
               lineas.append(f"- {fila.repo.nombre}: sin datos (error de auditoría)")
               continue
           si, no, sin_dato = _conteo_conveniencia(fila.items)
           texto = (
               f"- {fila.repo.nombre}: {si} convenientes (accionables), "
               f"{no} no convenientes (sugerencias, no trabajo pendiente), {sin_dato} sin dato"
           )
           if fila.truncado and isinstance(fila.total, int):
               texto += f" [muestra {len(fila.items)}/{fila.total}]"
           lineas.append(texto)
       lineas.append("")
       return lineas
   ```
4. **Resumen de conveniencia.** En `exportar_markdown`, sustituye la línea `lineas += ["", "## Detalle por repo", ""]` por:
   ```python
       lineas.append("")
       lineas += _resumen_conveniencia(filas)
       lineas += ["## Detalle por repo", ""]
   ```
   No cambies `matriz_texto` ni `CABECERA`: la salida de stdout es contrato.

**Verificación:**
```bash
python3 -m unittest tests.test_audit_ecosistema tests.test_catalogos_sincronizados -v 2>&1 | tail -5
```
Esperado: `Ran 25 tests` (24 + 1) y `OK`. Si corres como root, `OK (skipped=1)`; si no hay catálogo operativo, `skipped=2`.

**Commit:** `git add tests/test_audit_ecosistema.py tests/test_catalogos_sincronizados.py audit-ecosistema-patrones.py && git commit -m "test(audit): solo lectura, tolerancia, catalogos sincronizados y resumen de conveniencia"`

**Criterios de aceptación:**
1. `test_el_detector_real_no_toca_el_indice_ni_el_working_tree` pasa. Compara HEAD, status, `ls-files -s`, sha del índice, contenido de archivos y listado de `.git`.
2. Hay tests para manifiesto ausente, PyYAML ausente, repo inaccesible y timeout. Todos pasan con aviso, sin Traceback y con exit 0.
3. El test de slugs de catálogos pasa (o se omite con motivo explícito).
4. El reporte Markdown trae la sección "Resumen de conveniencia" con la leyenda.

### Suite completa del repo (tras B y C)
```bash
cd /home/cesar/Dev/worktrees/scripts-refactoring-guru
python3 -m unittest discover -s tests -t . -p 'test_*.py' 2>&1 | tail -4
```
Esperado: `OK`. Antes de empezar B, ejecuta el mismo comando y anota `Ran N0 tests`. Al final debe ser `Ran N0+23`: 22 del secundario, 10 en el auditor y 1 de catálogos, menos los ya contados. Si no cuadra con tu baseline, **reporta la diferencia en lugar de ajustar**. Las pruebas de `strix-guard/tests/test_*.py` y los bats no se tocan, pero deben seguir verdes si los corrías antes.

---

## Tarea D: Auditoría de alcance mayor y verificación de cierre

**Archivos:**
- Escribe `/home/cesar/Dev/reports/patrones-ecosistema-2026-10-27.md` (lo genera el auditor, fuera del repo).
- Añade al final de `.superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt` (con `>>` / `tee -a`).
- Crea `.superpowers/minimax/refactoring-guru-arquitecto/observaciones-ecosistema.md`.
- Prerrequisito: B y C verdes y commiteados.
- No modifiques ningún repo auditado.

```bash
cd /home/cesar/Dev/worktrees/scripts-refactoring-guru
V=.superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt
R=/home/cesar/Dev/reports/patrones-ecosistema-2026-10-27.md
printf '\n===== Continuación %s: Tarea D (validación) =====\n' "$(date -Is)" >> "$V"
```

### D1. Auditoría completa (sin `--limit`)
Tarda del orden de 10-15 min (25 repos declarados más los descubiertos, ~24 s en el más grande). Espera a que termine.
```bash
{ echo "\$ audit-ecosistema-patrones.py --timeout 180 --export $R"
  timeout 3000 python3 audit-ecosistema-patrones.py --timeout 180 --export "$R" 2>&1
  echo "exit=$?"; } | tee -a "$V"
```
Esperado:
- La matriz impresa (cabecera `Repo | Entidad | Lenguaje | Smells | Alto | Patrón más urgente | Conveniente | Impacto`, una fila por repo).
- Línea `Reporte escrito en /home/cesar/Dev/reports/patrones-ecosistema-2026-10-27.md`.
- `exit=0`. `exit=124` significa que se cortó por `timeout 3000`: repórtalo.
- Filas con `error: timeout de 180s` o `AVISO` se permiten, pero lístalas en tu reporte final.

Registra la separación `true`/`false`:
```bash
{ echo '--- resumen de conveniencia del reporte ---'
  sed -n '/^## Resumen de conveniencia/,/^## Detalle por repo/p' "$R"; } | tee -a "$V"
```
Esperado: la leyenda ("`no` ... sugerencia ... no trabajo pendiente") y una línea por repo.

### D2. Verificaciones de cierre del flujo (registrar con exit code)
```bash
command -v red-team-fuzzer || echo "red-team-fuzzer no está en PATH (reportar, no inventar ruta)"
{ echo '$ red-team-fuzzer .'; red-team-fuzzer . 2>&1; echo "exit=$?"; } | tee -a "$V"
{ echo '$ ./universal-pattern-detector --with-semgrep --base 051c30c .'
  ./universal-pattern-detector --with-semgrep --base 051c30c . 2>&1; echo "exit=$?"; } | tee -a "$V"
```
Interpretación:
- `exit=0`: limpio.
- `exit=1`: hay hallazgo ALTO. **Se corrige antes de pedir revisión**, sin modificar archivos ajenos a esta rama. Después repite el comando y registra la nueva salida.
- `exit=2` (por ejemplo, "no hay reglas semgrep locales"): regístralo y reporta. **No descargues reglas remotas.**
- Si alguna salida muestra un valor con aspecto de secreto, sustitúyelo por `<REDACTADO:NOMBRE_VARIABLE>` en `verificacion.txt` y repórtalo. No lo copies.

### D3. Observaciones (sin refactorizar nada)
Genera la lista a partir del reporte:
```bash
python3 - <<'PY'
import pathlib
reporte = pathlib.Path("/home/cesar/Dev/reports/patrones-ecosistema-2026-10-27.md")
salida = pathlib.Path(".superpowers/minimax/refactoring-guru-arquitecto/observaciones-ecosistema.md")
filas = []
for linea in reporte.read_text(encoding="utf-8").splitlines():
    if not linea.startswith("| "):
        continue
    c = [x.strip() for x in linea.strip().strip("|").split("|")]
    if len(c) == 8 and c[0] not in ("Repo", "---"):
        filas.append(c)
sugeridas = [c for c in filas if c[6] == "no"]
accionables = [c for c in filas if c[6] == "sí"]
out = ["# Observaciones de la auditoría del ecosistema (2026-10-27)", "",
       "Solo observaciones. NO se aplicó ninguna refactorización. Cada una requiere su propio plan individual",
       "(plan no iniciado). La conveniencia es la del patrón más urgente de cada repo.", "",
       "## Accionables (conveniente = sí)", ""]
out += [f"- **{c[0]}** ({c[1]}, {c[2]}): {c[5]} — {c[7]} — plan individual: pendiente" for c in accionables] or ["- (ninguno)"]
out += ["", "## Sugerencias (conveniente = no; NO son trabajo pendiente)", ""]
out += [f"- {c[0]}: {c[5]} — {c[7]}" for c in sugeridas] or ["- (ninguna)"]
salida.write_text("\n".join(out) + "\n", encoding="utf-8")
print(f"{len(accionables)} accionables, {len(sugeridas)} sugerencias, {len(filas)} repos en la matriz")
PY
```
Esperado: imprime los 3 conteos. El archivo existe.

### D4. Cierre
```bash
python3 -m unittest discover -s tests -t . -p 'test_*.py' 2>&1 | tail -3 | tee -a "$V"
git status --short
```
Esperado: `OK`. En `git status` solo aparecen `verificacion.txt` y `observaciones-ecosistema.md` (más lo que ya estuviera sin commitear antes de D).

**Commit:** `git add .superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt .superpowers/minimax/refactoring-guru-arquitecto/observaciones-ecosistema.md && git commit -m "docs(verificacion): auditoria del ecosistema y verificaciones de cierre"`

**Criterios de aceptación:**
1. `verificacion.txt` contiene la matriz completa, el resumen de conveniencia, y las salidas de `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep` cada una con su `exit=`.
2. `$R` existe y contiene `## Resumen de conveniencia`.
3. `observaciones-ecosistema.md` separa accionables y sugerencias, sin ninguna acción aplicada.
4. Ningún `exit=1` queda sin corregir.
5. Suite completa en verde.

---

## Fuera de alcance
- Refactorizar los repos auditados (solo observaciones).
- Introducir patrones por conteo sin evidencia contextual (anti-patternitis).
- Hacer de `reverse-api-engineer` una dependencia obligatoria. El parser determinista con caché sigue siendo el motor.
- Descargar reglas remotas de semgrep. Enviar código o métricas fuera de la máquina.
- Publicar, hacer push o merge a ningún remoto. Tampoco hacer merge de `feature/minimax-patron-arquitecto` a `main` (flujo de revisión aparte).
- Tocar `universal-pattern-detector`, el extractor (`extract-refactoring-guru.py`) o `api-exports/refactoring-guru/catalog.json`.
- Unificar las CLI o los JSON de los dos detectores, ni los textos `motivo`/`regla`. Tampoco el `patron` de `LARGE_CLASS`, que difiere entre los dos.
- Regenerar el catálogo operativo `~/.config/universal-pattern-detector/refactoring_guru_catalog.json` si el test de slugs falla (solo se reporta).
- Cualquier edición de los hooks distinta del movimiento de `entrada="$(cat)"`. Cualquier archivo de `/home/cesar/.config-claude` que no sea los 3 hooks de la skill y sus 3 copias vivas.
- El trabajo ajeno sin commitear de `main` (CLAUDE.md, settings.json, guard-bash.sh, revisor-spec.md, otras skills): solo se preserva en `wip/`, no se edita.
- Los bats y las pruebas de `strix-guard/`.

PLAN_LISTO
