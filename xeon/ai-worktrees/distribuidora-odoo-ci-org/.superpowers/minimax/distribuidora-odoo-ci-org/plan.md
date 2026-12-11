# Plan: distribuidora-odoo-ci-org

- **Repo:** Hefesto-spa/hefesto-distribuidora-odoo (Hefesto, cuenta personal).
- **Worktree:** `~/ai-worktrees/distribuidora-odoo-ci-org`, rama `feature/ci-organizacion-sha`, desde `origin/main` (el repo no tiene `develop`).
- **Encargo:** traspaso de MVP, transformación (dev-8e, 6-dic). Corresponde al punto 3 del criterio de cierre: la CI de la organización.

## Datos de cliente: no

## Diagnóstico

1. **`.github/workflows/tests.yml` no cumple el patrón de la organización.**
   - No tiene bloque `permissions`, así que hereda los permisos por defecto del token.
   - Sus cuatro acciones van por tag mutable: `actions/checkout@v4` (línea 13), `actions/setup-python@v5` (15), `actions/cache@v4` (19) y `actions/upload-artifact@v4` (37).
   - Le falta `concurrency` y `timeout-minutes`.
   - El checkout deja el token en `.git/config`, porque no lleva `persist-credentials: false`.
   - `pip install --upgrade pip` y `pip install --quiet pyyaml` (25-27) se instalan sin versión.
2. **La suite real ya corre** con `make test` (`python3 -m unittest mappings.test_import -v`) y `make seed-validate`. Se mantiene.
3. **SHAs de commit**, verificados el 6-dic por el arquitecto con `gh api repos/actions/<accion>/commits/<tag> -q .sha`: el endpoint de commits desreferencia los tags anotados, y los dos tags que se conservan (checkout y setup-python) existen.
   - `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`
   - `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0`

   El verde local solo prueba el formato de los SHAs. La prueba de que resuelven es el job remoto `test`. Son la última versión mayor de cada acción (`gh api repos/actions/<accion>/releases/latest`, 6-dic), que corre sobre Node 24. No se usa v4/v5, que corren sobre Node 20, en retiro de los runners. El checkout v7.0.1 es el mismo SHA que usa `hefesto-lead-finder`.
4. Se quitan tres pasos que no aportan:
   - «Cache pip»: `pyproject.toml` declara `dependencies = []` (`pyproject.toml:6`), y la única dependencia de la CI es PyYAML con versión fija. El caché no ahorra nada; sin él hay una acción de terceros menos y un vector de envenenamiento de caché menos.
   - «Validate YAML»: el contrato ya carga el YAML.
   - «Manifest artifact» (upload-artifact) se quita entero. `mappings/manifest.json` solo lo escribe el import real: `mappings/import_to_odoo.py:494-495`, invocado por `make import` y `make import-dry-run` (`Makefile:19` y `Makefile:23`), que la CI no corre; y ni `mappings/test_import.py` ni `scripts/validate_seed.py` lo generan (comprobado con grep el 6-dic). El paso no subía nada y era una acción de terceros sin uso.
5. Se agrega `.github/dependabot.yml` para `github-actions`, apuntando a `main`, como en el patrón de la organización (`hefesto-scaffold/.github/dependabot.yml`). Sin él, las acciones fijadas por SHA quedarían congeladas.

## Historial de crítica

- 5 rondas con opus. En la última se aplicaron 3 objeciones: checkout y setup-python suben a v7 (Node 24), se quita el paso upload-artifact sin uso y se agrega `ruff check` a la verificación.
- Opinión adicional, fuera del arnés: Copilot cuenta 2 (copilot2.sh) respondió «CRITICA: OK» el 6-dic a las 15:48. Está guardada en el estado del slug como `critica-copilot2.md`.
- Esta ronda de opus es la última por decisión del coordinador (dev-8e). Si objeta, decide el coordinador.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es el endurecimiento de un workflow más un test de contrato.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Permitido en local: editar, `git`, `python3 -m unittest mappings.test_import -v`, `python3 -m unittest tests.test_ci_workflow -v` y `python3 scripts/validate_seed.py seed/distribuidora.state.json`. Todo es stdlib más PyYAML 6.0.3, que ya está en el host, y corre en segundos. También está permitido `ruff check tests/test_ci_workflow.py` (ruff 0.17.6 está en el host; si no estuviera, escribe `bloqueo.md`) y correr `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, pero solo dentro de `verificar.sh … final`.
  - Prohibido: docker, `pip install`, builds, `~/bin/carga-segura` y `gh`.
- Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- **Commits.**
  - Archivos nuevos: primero `git add -- <rutas>` y después `git -c core.fsmonitor=false commit --only -- <rutas>`.
  - Mensaje en español, sin `Co-Authored-By` ni atribución a una IA.
  - Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`. Si un hook bloquea, escribe `bloqueo.md` con el comando y el mensaje, y PARA.
  - Nada de push ni de PR.
- **Verificaciones.**
  - Cada una se registra con `bash $S/verificar.sh distribuidora-odoo-ci-org <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
  - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.
- **Alcance:** solo los archivos que nombra cada tarea. No toques `mappings/`, `seed/`, `scripts/` ni el addon.

## Tarea 1: test de contrato (rojo)

**Archivos nuevos:** `tests/__init__.py` (vacío) y `tests/test_ci_workflow.py`, con este contenido exacto:

```python
"""Contrato de la CI de la organizacion para este repo.

Permisos minimos, acciones fijadas por SHA completo (un tag es mutable), token fuera de
.git/config, dependencias de CI con version fija, limite de tiempo y la suite real ejecutandose.
"""

import re
import unittest
from pathlib import Path

import yaml

ROOT = Path(__file__).resolve().parents[1]
CI = ROOT / ".github" / "workflows" / "tests.yml"
SHA = re.compile(r"^[\w.-]+/[\w.-]+@[0-9a-f]{40}$")


def _cargar() -> dict:
    return yaml.safe_load(CI.read_text(encoding="utf-8"))


def _pasos(datos: dict) -> list:
    return [paso for job in datos["jobs"].values() for paso in job.get("steps", [])]


class ContratoCI(unittest.TestCase):
    def test_permisos_minimos_a_nivel_de_workflow(self) -> None:
        datos = _cargar()
        self.assertEqual(datos.get("permissions"), {"contents": "read"})
        for nombre, job in datos["jobs"].items():
            perms = job.get("permissions")
            if perms is not None:
                self.assertIsInstance(perms, dict, f"job {nombre}: permissions debe ser mapa")
                self.assertTrue(set(perms.values()) <= {"read", "none"}, f"job {nombre}: {perms}")

    def test_acciones_fijadas_por_sha_y_checkout_sin_credenciales(self) -> None:
        pasos = _pasos(_cargar())
        usos = [paso["uses"] for paso in pasos if "uses" in paso]
        self.assertTrue(usos, "el workflow no usa ninguna accion")
        for uso in usos:
            self.assertRegex(uso, SHA, f"accion sin SHA completo: {uso}")
        for nombre, job in _cargar()["jobs"].items():
            if "uses" in job:
                self.assertRegex(
                    job["uses"],
                    r"^[\w.-]+/[\w.-]+/\.github/workflows/[\w.-]+\.ya?ml@[0-9a-f]{40}$",
                    f"job {nombre}: workflow reutilizable sin SHA",
                )
        checkouts = [p for p in pasos if str(p.get("uses", "")).startswith("actions/checkout@")]
        self.assertTrue(checkouts, "no hay paso de checkout")
        for paso in checkouts:
            self.assertIs((paso.get("with") or {}).get("persist-credentials"), False)

    def test_corre_la_suite_real_y_valida_el_seed(self) -> None:
        runs = [str(paso.get("run", "")).strip() for paso in _pasos(_cargar())]
        self.assertIn("make test", runs)
        self.assertIn("make seed-validate", runs)
        self.assertIn("python -m unittest tests.test_ci_workflow -v", runs)
        comandos = "\n".join(runs)
        for linea in comandos.splitlines():
            if re.search(r"\bpip3?\s+install\b", linea):
                paquetes = [t for t in linea.split() if not t.startswith("-") and t not in {"python", "python3", "-m", "pip", "pip3", "install"}]
                self.assertTrue(paquetes, f"pip install sin paquetes: {linea.strip()}")
                for paquete in paquetes:
                    self.assertIn("==", paquete, f"pip install sin version fija: {linea.strip()}")

    def test_eventos_seguros_concurrencia_y_tiempo_limite(self) -> None:
        datos = _cargar()
        eventos = datos.get(True, datos.get("on"))  # PyYAML lee `on:` como True
        self.assertIsInstance(eventos, dict, "el workflow no declara eventos como mapa")
        self.assertNotIn("pull_request_target", eventos)
        self.assertNotIn("workflow_run", eventos)
        concurrencia = datos.get("concurrency")
        self.assertIsInstance(concurrencia, dict)
        self.assertEqual(concurrencia.get("group"), "tests-${{ github.ref }}")
        self.assertEqual(concurrencia.get("cancel-in-progress"), "${{ github.event_name == 'pull_request' }}")
        for nombre, job in datos["jobs"].items():
            self.assertIn("timeout-minutes", job, f"job {nombre} sin timeout")

    def test_dependabot_actualiza_las_acciones(self) -> None:
        ruta = ROOT / ".github" / "dependabot.yml"
        self.assertTrue(ruta.is_file(), "falta .github/dependabot.yml: las acciones fijadas por SHA quedarian congeladas")
        datos = yaml.safe_load(ruta.read_text(encoding="utf-8"))
        actualizaciones = [u for u in datos.get("updates", []) if u.get("package-ecosystem") == "github-actions"]
        self.assertTrue(actualizaciones, "dependabot no actualiza github-actions")
        for actualizacion in actualizaciones:
            self.assertEqual(actualizacion.get("target-branch"), "main")


if __name__ == "__main__":
    unittest.main()
```

**Criterio del rojo:** la salida debe terminar en `FAILED (failures=5)`, sin `errors=`, `ImportError` ni `ModuleNotFoundError`. Si ves un error de import, PARA y escribe `bloqueo.md`.

**Verificación:** `bash $S/verificar.sh distribuidora-odoo-ci-org 1 --rojo 'out="$(python3 -m unittest tests.test_ci_workflow -v 2>&1)"; printf "%s\n" "$out"; printf "%s\n" "$out" | tail -1 | grep -qx "FAILED (failures=5)"; test $? -ne 0'`

Así la salida completa de unittest, con los 5 fallos y sus mensajes, queda en `verificacion.txt` como evidencia.

Ese comando sale con 1 solo si hubo exactamente 5 fallos de aserción. En cualquier otro caso sale con 0, y el registro `--rojo` lo marca como inválido.

**Commit:** `git add -- tests/__init__.py tests/test_ci_workflow.py && git -c core.fsmonitor=false commit --only -- tests/__init__.py tests/test_ci_workflow.py`

## Tarea 2: el workflow endurecido (verde)

**Archivo:** `.github/workflows/tests.yml`. Reemplázalo entero por este contenido exacto:

```yaml
name: tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: tests-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Set up Python 3.11
        uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: "3.11"
      - name: Install dependencies
        run: |
          # No hay deps externas; el importador usa solo stdlib. PyYAML es para el contrato de la CI.
          python -m pip install --quiet pyyaml==6.0.3
      - name: Run tests
        run: make test
      - name: Contrato de la CI
        run: python -m unittest tests.test_ci_workflow -v
      - name: Validate seed JSON
        run: make seed-validate
```

**Archivo nuevo:** `.github/dependabot.yml`, con este contenido exacto:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: "/"
    target-branch: main   # este repo no tiene develop
    schedule:
      interval: weekly
```

**Primero** `git add -- .github/dependabot.yml`, para que `git diff --check HEAD` también lo revise.

**Guard de ruff (antes de verificar):** `command -v ruff >/dev/null || echo "ruff ausente en el PATH del constructor" > .superpowers/minimax/distribuidora-odoo-ci-org/bloqueo.md`, sin `exit`, porque cerraría tu shell. Si se creó `bloqueo.md`, PARA sin registrar la verificación.

**Verificación (después del `git add` y antes del commit):** `bash $S/verificar.sh distribuidora-odoo-ci-org 2 'python3 -m unittest tests.test_ci_workflow -v && python3 -m unittest mappings.test_import -v && python3 scripts/validate_seed.py seed/distribuidora.state.json && git diff --check HEAD && ruff check tests/test_ci_workflow.py'`

**Commit:** `git -c core.fsmonitor=false commit --only -- .github/workflows/tests.yml .github/dependabot.yml`

## Verificación final

Las corre el constructor después del commit de la Tarea 2, con `bash $S/verificar.sh distribuidora-odoo-ci-org final '<cmd>'` y salida 0. Los escáneres revisan todo el repo. Si alguno sale distinto de 0 por un archivo fuera de `tests/` y `.github/` (por ejemplo `mappings/` o `scripts/`, que son preexistentes), NO lo corrijas: escribe `bloqueo.md` con el hallazgo (archivo:línea) y PARA. Solo se corrige lo que esté en `tests/test_ci_workflow.py`, `.github/workflows/tests.yml` o `.github/dependabot.yml`.

1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

Después el arquitecto empuja, abre el PR a `main` y registra el final remoto con `ci-github.sh --repo Hefesto-spa/hefesto-distribuidora-odoo --sha <cabeza> --intervalo 120`. El job obligatorio que debe quedar en pass es `test`. Los dos SHAs se comprobaron el 6-dic con `gh api repos/actions/<accion>/git/commits/<sha> -q .sha`: los dos existen como commits (checkout `3d3c42e5…`, setup-python `6d4fd22b…`). Si aun así el job `test` falla en el paso «Set up job», el arquitecto vuelve a resolver el SHA con `gh api repos/actions/<accion>/commits/<tag> -q .sha` y lo corrige en un commit propio. Ese paso no lo hace el constructor.

## Fuera de alcance

- Crear `develop`, el despliegue, el compose, el catálogo y el respaldo.
- Cualquier cambio en el importador o en el seed.

PLAN_LISTO
