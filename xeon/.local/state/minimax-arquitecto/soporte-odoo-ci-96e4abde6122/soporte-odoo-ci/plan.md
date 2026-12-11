# Plan: soporte-odoo-ci

Repo: `Hefesto-spa/hefesto-soporte-odoo`. Rama `feature/soporte-odoo-ci` desde `origin/develop` 6fe59c1. PR a `develop`.
**Zona sensible:** no (workflow de CI sin secretos). Construye MiniMax en una sesión `claude-switch minimax` (pausa de Claude del 6-dic: los planes sellados van a `~/Dev/reports/planes-para-minimax.md`); revisa la cadena de `claude-arquitecto.sh revisar` de esa sesión.

## Datos de cliente: no

## Diagnóstico

1. El repo no tiene `.github/`, así que no hay CI. Por eso el PR #2 (`feature/soporte-odoo-acl`) da `ci-github.sh` salida 4 («0 checks») y no se puede fusionar.
2. La suite existe y pasa en local sobre 6fe59c1:
   - `python -m pytest -q mappings tests` (`mappings/test_import.py`);
   - `node --test tests/*.test.mjs` (`tests/test_seed.test.mjs`); `node --test tests/` falla en Node 22, que toma el directorio como módulo.
3. Se replica el contrato de CI de `hefesto-distribuidora-odoo`, ya fusionado y en verde en `main` 508d5da. Sus diferencias:
   - suma Node 22 para el test del seed;
   - gitflow: los eventos son `push` y `pull_request` a `main` y `develop`, y dependabot apunta a `develop`.
4. SHAs verificados el 6-dic con `gh api repos/actions/<accion>/git/ref/tags/<tag> --jq '.object.sha,.object.type'`; los tres dan objeto `commit`:
   - `actions/checkout` v7.0.1 → `3d3c42e5aac5ba805825da76410c181273ba90b1`;
   - `actions/setup-python` v7.1.0 → `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`;
   - `actions/setup-node` v7.2.0 → `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce`.

   Los dos primeros son también los de `.github/workflows/tests.yml` en `origin/main` de distribuidora (`git show origin/main:…`). La copia de `~/Dev/personal/mvp/hefesto-distribuidora-odoo` está en una rama vieja y no sirve de referencia.
5. Versiones de la CI: `pyyaml==6.0.3` es la del workflow en verde de distribuidora; `pytest==9.0.2` existe en PyPI (`https://pypi.org/pypi/pytest/9.0.2/json`, Python >=3.10) y es la instalada en local. En local: PyYAML 6.0.3 y ruff 0.17.6.
6. Herramientas en el PATH local (6-dic): `red-team-fuzzer` y `universal-pattern-detector` en `/usr/local/bin`, `semgrep` en `~/.local/bin`.
7. `requirements-dev.txt` pide `defusedxml` y `pytest>=7.0`, pero ningún test importa `defusedxml`. La CI fija `pytest==9.0.2 pyyaml==6.0.3` y no lee ese archivo.

## Historial de crítica

- Ronda 1 (opus): docstring y nombre del paso sin «addon», versiones de Python y Node en el contrato, dependabot completo, escáneres, constructor MiniMax por la pausa. Incorporado.
- Ronda 2 (opus): test contra `continue-on-error`/`if` (7 tests), paso 0 de herramientas, origen de las versiones. Incorporado.
- Ronda 3 (opus): los dos escáneres corren siempre (peor código), SHA de setup-node antes del push. Incorporado.
- Ronda 4 (opus): los tres SHAs verificados con `gh api`, salida de escáneres en `escaneres.txt`, un único `final`, paso 0 como evidencia. Incorporado.
- Ronda 5 (opus): los escáneres miran solo el diff, así que cualquier salida distinta de 0 bloquea (sin `bloqueo-previo.md`); paso 0 comprueba escáneres y semgrep; verde de la Tarea 1 con su test. Incorporado.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es configuración de CI y un test de contrato.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Permitido: editar, `git`, `python3 -m pytest …`, `node --test tests/*.test.mjs` y `ruff check <archivo>`. Los escáneres solo dentro de `verificar.sh … final`.
  - Prohibido: docker, `pip install`, `gh`, red, push y PR.
- Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de usar `$S`.
- **Secretos.** Nunca leas ni edites un `.env`.
- **Commits.**
  - Archivos nuevos: primero `git add <rutas>`, después `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`. En español, sin atribución a una IA.
  - Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`. Si un hook bloquea, escribe `bloqueo.md` y PARA.
- **Verificaciones:** `bash $S/verificar.sh soporte-odoo-ci <N|final> [--rojo] '<comando>'`. `verificacion.txt` solo se anexa.
- **Alcance:** solo crea los tres archivos de abajo, con el contenido exacto. No toques nada más.

## Paso 0: herramientas locales (queda como evidencia de la Tarea 1)

```
bash $S/verificar.sh soporte-odoo-ci 1 'python3 -c "import yaml; print(yaml.__version__)" && python3 -m pytest --version && ruff --version && node --version && command -v red-team-fuzzer universal-pattern-detector semgrep'
```

Si sale distinto de 0, escribe `bloqueo.md` con «falta PyYAML, pytest, ruff, node, red-team-fuzzer, universal-pattern-detector o semgrep en local; no se instala por regla» y PARA.

## Tarea 1: test de contrato (rojo)

Crea `tests/test_ci_workflow.py` con exactamente este contenido:

```python
"""Contrato de la CI de la organizacion para este repo.

Permisos minimos, acciones fijadas por SHA completo (un tag es mutable), token fuera de
.git/config, dependencias de CI con version fija, limite de tiempo, gitflow develop/main y la
suite real (pytest del importador y del contrato, node del seed) ejecutandose.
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
            self.assertNotIn("uses", job, f"job {nombre}: workflow reutilizable no permitido aqui")
        checkouts = [p for p in pasos if str(p.get("uses", "")).startswith("actions/checkout@")]
        self.assertEqual(len(checkouts), 1, "debe haber exactamente un checkout")
        self.assertIs((checkouts[0].get("with") or {}).get("persist-credentials"), False)

    def test_corre_la_suite_real(self) -> None:
        runs = [str(paso.get("run", "")).strip() for paso in _pasos(_cargar())]
        self.assertIn("python -m pip install --quiet pytest==9.0.2 pyyaml==6.0.3", runs)
        self.assertIn("python -m pytest -q mappings tests", runs)
        self.assertIn("node --test tests/*.test.mjs", runs)
        for linea in "\n".join(runs).splitlines():
            if re.search(r"\bpip3?\s+install\b", linea):
                paquetes = [t for t in linea.split() if not t.startswith("-") and t not in {"python", "python3", "-m", "pip", "pip3", "install"}]
                self.assertTrue(paquetes, f"pip install sin paquetes: {linea.strip()}")
                for paquete in paquetes:
                    self.assertIn("==", paquete, f"pip install sin version fija: {linea.strip()}")
            self.assertNotIn("${{ github.event", linea, f"expresion de evento en run (inyeccion): {linea.strip()}")

    def test_ningun_paso_ni_job_puede_silenciar_fallos(self) -> None:
        for nombre, job in _cargar()["jobs"].items():
            self.assertNotIn("continue-on-error", job, f"job {nombre}")
            self.assertNotIn("if", job, f"job {nombre}")
            for paso in job.get("steps", []):
                self.assertNotIn("continue-on-error", paso, f"paso {paso}")
                self.assertNotIn("if", paso, f"paso {paso}")

    def test_versiones_de_python_y_node_fijadas(self) -> None:
        pasos = _pasos(_cargar())
        for accion, clave, version in (
            ("actions/setup-python@", "python-version", "3.12"),
            ("actions/setup-node@", "node-version", "22"),
        ):
            encontrados = [p for p in pasos if str(p.get("uses", "")).startswith(accion)]
            self.assertEqual(len(encontrados), 1, f"debe haber exactamente un {accion}")
            self.assertEqual((encontrados[0].get("with") or {}).get(clave), version)

    def test_eventos_seguros_ramas_concurrencia_y_tiempo_limite(self) -> None:
        datos = _cargar()
        eventos = datos.get(True, datos.get("on"))  # PyYAML lee `on:` como True
        self.assertEqual(eventos, {
            "push": {"branches": ["main", "develop"]},
            "pull_request": {"branches": ["main", "develop"]},
        })
        concurrencia = datos.get("concurrency")
        self.assertIsInstance(concurrencia, dict)
        self.assertEqual(concurrencia.get("group"), "tests-${{ github.ref }}")
        self.assertEqual(concurrencia.get("cancel-in-progress"), "${{ github.event_name == 'pull_request' }}")
        for nombre, job in datos["jobs"].items():
            self.assertIn("timeout-minutes", job, f"job {nombre} sin timeout")
            self.assertLessEqual(job["timeout-minutes"], 15)

    def test_dependabot_actualiza_las_acciones_en_develop(self) -> None:
        ruta = ROOT / ".github" / "dependabot.yml"
        self.assertTrue(ruta.is_file(), "falta .github/dependabot.yml: las acciones fijadas por SHA quedarian congeladas")
        datos = yaml.safe_load(ruta.read_text(encoding="utf-8"))
        self.assertEqual(datos.get("version"), 2)
        actualizaciones = [u for u in datos.get("updates", []) if u.get("package-ecosystem") == "github-actions"]
        self.assertTrue(actualizaciones, "dependabot no actualiza github-actions")
        for actualizacion in actualizaciones:
            self.assertEqual(actualizacion.get("target-branch"), "develop")
            self.assertEqual(actualizacion.get("directory"), "/")
            self.assertIn("interval", actualizacion.get("schedule") or {})


if __name__ == "__main__":
    unittest.main()
```

Verificación en rojo. Los 7 tests fallan porque falta `.github/`:

```
bash $S/verificar.sh soporte-odoo-ci 1 --rojo 'ruff check tests/test_ci_workflow.py || exit 0; out=$(python3 -m pytest -q -p no:cacheprovider tests/test_ci_workflow.py 2>&1); printf "%s\n" "$out" | tail -n 2; printf "%s\n" "$out" | grep -qE "^7 failed in " || exit 0; exit 1'
```

Commit: `git add tests/test_ci_workflow.py && git -c core.fsmonitor=false commit --only -m "test: contrato de la CI de la organización (rojo)" -- tests/test_ci_workflow.py`

## Tarea 2: workflow y dependabot (verde)

Crea `.github/workflows/tests.yml` con exactamente:

```yaml
name: tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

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
      - name: Set up Python 3.12
        uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: "3.12"
      - name: Set up Node 22
        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: "22"
      - name: Install dependencies
        run: python -m pip install --quiet pytest==9.0.2 pyyaml==6.0.3
      - name: Importador y contrato de la CI (pytest)
        run: python -m pytest -q mappings tests
      - name: Seed (node)
        run: node --test tests/*.test.mjs
```

Crea `.github/dependabot.yml` con exactamente:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: "/"
    target-branch: develop   # gitflow: develop → release → main
    schedule:
      interval: weekly
```

Verificación en verde. Córrela **antes** del commit:

```
bash $S/verificar.sh soporte-odoo-ci 2 'python3 -m pytest -q -p no:cacheprovider tests/test_ci_workflow.py && python3 -m pytest -q -p no:cacheprovider mappings tests && node --test tests/*.test.mjs && ruff check tests/test_ci_workflow.py && test -z "$(git status --porcelain --untracked-files=all | grep -v -x -e "?? .github/workflows/tests.yml" -e "?? .github/dependabot.yml" -e "?? .superpowers/.*")"'
```

Después registra también el verde de la Tarea 1, para que su último verde sea el propio contrato:

```
bash $S/verificar.sh soporte-odoo-ci 1 'python3 -m pytest -q -p no:cacheprovider tests/test_ci_workflow.py'
```

Commit: `git add .github/workflows/tests.yml .github/dependabot.yml && git -c core.fsmonitor=false commit --only -m "ci: workflow de tests (pytest y node) con acciones fijadas por SHA y dependabot a develop" -- .github/workflows/tests.yml .github/dependabot.yml`

## Verificación final

```
bash $S/verificar.sh soporte-odoo-ci final 'E=.superpowers/minimax/soporte-odoo-ci/escaneres.txt; red-team-fuzzer . 2>&1 | tee $E; a=${PIPESTATUS[0]}; universal-pattern-detector --with-semgrep . 2>&1 | tee -a $E; b=${PIPESTATUS[0]}; [ $a -ge $b ] && exit $a || exit $b'
```

Corren los dos siempre, su salida queda en `escaneres.txt` y vale el peor código. Analizan solo el diff contra `origin/develop` (merge-base), así que un hallazgo es de los archivos nuevos.

- **Salida 0:** terminado.
- **Cualquier otra salida** (1, 2, 127…): escribe `bloqueo.md` citando `escaneres.txt` y PARA.

## Después (lo hace quien publique, no el constructor)

1. Antes del push, repetir las tres consultas `gh api … git/ref/tags/…` del Diagnóstico 4. Cada una debe dar el SHA de `.github/workflows/tests.yml` y `commit`; si da `tag`, desreferenciar con `git/tags/<sha>`.
   - Si no coincide, corregirlo antes del push.
   - Luego push de `feature/soporte-odoo-ci` y PR a `develop`. `ci-github.sh` debe salir en 0.
2. `claude-arquitecto.sh revisar soporte-odoo-ci` y merge por el coordinador.
3. Recién entonces, en `~/ai-worktrees/soporte-odoo-acl`: `git merge origin/develop` (nunca rebase), push y `ci-github.sh` del PR #2.

## Fuera de alcance

- `requirements-dev.txt` (`defusedxml` sin uso, `pytest` sin fijar).
- `ruff` en la CI.
- Tests del addon contra un Odoo real (el addon no tiene tests).

PLAN_LISTO
