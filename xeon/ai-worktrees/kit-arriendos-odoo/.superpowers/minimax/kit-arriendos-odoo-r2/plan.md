# Plan MiniMax — kit arriendos → Odoo 19 CE (`kit-arriendos-odoo-r2`)

> 6-dic-2026. Arquitecto: Claude Opus. Constructor: MiniMax. Revisor: MiniMax meticuloso (no sensible: AJUSTE de
> César en `~/Dev/reports/personal/reparto-hefesto-6dic.md`). Rama `feature/ci-kit` (PR #1 de
> `Hefesto-spa/hefesto-arriendos-odoo`), base `e3ff313`.

## Ronda r2 (solo evidencia)

El código ya está construido en `732fed0..a2eabd3` (constructor sonnet, ronda 1). La verificación de la ronda 1 se cortó
porque la espera de `carga-segura` superó el límite de la herramienta y dejó un bloque abierto en `verificacion.txt`
(`bloqueo.md` de `kit-arriendos-odoo`). r2 rehace **solo la evidencia verde** de cada tarea con los mismos comandos;
el rojo de la Tarea 1 quedó registrado en la ronda 1 (`.superpowers/minimax/kit-arriendos-odoo/verificacion.txt`).
No se cambia código salvo que un comando falle.

## Diagnóstico

- `.github/workflows/ci.yml:23-31` exige `compose/`, `odoo/`, `mappings/`, `seed/` y `scripts/` con contenido, y el
  job «Estructura del kit y secretos» falla (runs del 6-dic, exit 1 en ~6 s) porque la rama solo trae `docs/`.
- El kit nunca se construyó: `docs/SPEC.md` (diseño), `docs/MAPPING.md` y `docs/superpowers/plans/2026-10-14-hefesto-arriendos-odoo.md` (plan TDD de octubre) existen;
  el código no.
- Patrón vigente de kit terminado en la org: `/home/cesar/ai-worktrees/_ref/hefesto-reservas-odoo` (`hefesto-reservas-odoo`: `compose/`, `odoo/<mod>/`,
  `mappings/import_to_odoo.py`, `scripts/`, `seed/`, `tests/`). Copia local de solo lectura.
- Fuente del dominio (ZIP original, solo lectura): `/home/cesar/ai-worktrees/hefesto-arriendos-supabase-odoo-docs-al-dia` (`lib/domain.ts`, `migration/prepare_odoo.py`,
  `tests/*.test.mjs`).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: un addon Odoo sigue el patrón del framework (modelos + vistas + seguridad declarativa) y el importador
es un script idempotente por `external_id`. Introducir patrones GoF aquí agregaría capas sin beneficio.

## Reglas del carril

- **Especificación detallada:** `docs/superpowers/plans/2026-10-14-hefesto-arriendos-odoo.md` y `docs/SPEC.md`. Lo que este plan no dice, lo dicen ellos; si se
  contradicen, manda este plan y después `docs/SPEC.md`. El plan de octubre propone tests con `pytest` sobre Odoo:
  aquí los tests que necesitan Odoo van como `odoo.tests.TransactionCase` en `odoo/hefesto_arriendos/tests/` (los corre el
  job de GitHub de la Tarea 5) y los que no lo necesitan van en `tests/` con pytest normal.
- **Sin Docker, sin red, sin `gh`, sin push.** Odoo no está instalado aquí: los tests de Odoo no se pueden correr en
  local; escríbelos con el mismo cuidado (TDD lógico) y corre localmente todo lo demás. No instales Odoo.
- Todo lo pesado por `~/bin/carga-segura <nombre> -- <cmd>`. Prohibido `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`.
- Commits: `git -c core.fsmonitor=false commit --only -m "<msg en español>" -- <rutas>` (para un archivo nuevo, antes
  `git add -- <ruta>` solo de esas rutas). Nunca `git add -A`, `.` ni `stash`. Sin atribución a IA.
- Nunca `.env` reales ni llaves: solo `compose/.env.example`, con todo secreto vacío o `REEMPLAZAR` (como reservas).
- `verificacion.txt` es de solo anexar (lo hace `verificar.sh`).
- Datos personales: el seed usa solo datos ficticios (RUT de prueba válidos, correos `@example.cl`).

## Tarea 1 — Addon: scaffolding y modelos (tareas 1 a 6 del plan de octubre)

Crear `odoo/hefesto_arriendos/` con manifest (`version` `19.0.1.0.0`, `license` `LGPL-3`, `depends` con al menos `base` y
`mail`), `__init__.py`, `models/`, `security/ir.model.access.csv` y `security/` con grupos y reglas, y los modelos de
las tareas 1 a 6 del plan de octubre con sus constraints, computeds y transiciones tal como allí se describen.
Tests de Odoo en `odoo/hefesto_arriendos/tests/` (uno o más `test_*.py` por modelo, importados en `tests/__init__.py`), que
cubran cada punto de «Review Focus» del plan de octubre con un test cuyo nombre lo diga.

**Test de aceptación, completo y literal — `tests/test_estructura_kit.py`:**

```python
"""Guarda estructural del addon sin Odoo instalado: manifest, sintaxis, XML, accesos y tests declarados."""

import ast
import csv
import pathlib
import xml.etree.ElementTree as ET

import pytest

ROOT = pathlib.Path(__file__).resolve().parents[1]
MOD = "hefesto_arriendos"
ADDON = ROOT / "odoo" / MOD
EXPECTED_MODELS = {"hefesto.arriendo.config", "hefesto.arriendo.equipo", "hefesto.arriendo.arriendo", "hefesto.arriendo.pago", "hefesto.arriendo.cargo", "hefesto.arriendo.entrega", "hefesto.arriendo.retorno", "hefesto.arriendo.mantenimiento", "hefesto.arriendo.import.wizard"}


def manifest():
    return ast.literal_eval((ADDON / "__manifest__.py").read_text(encoding="utf-8"))


def own_models():
    names = set()
    for py in sorted(ADDON.rglob("*.py")):
        if "tests" in py.relative_to(ADDON).parts:
            continue
        for node in ast.walk(ast.parse(py.read_text(encoding="utf-8"))):
            if not isinstance(node, ast.ClassDef):
                continue
            for st in node.body:
                if (
                    isinstance(st, ast.Assign)
                    and len(st.targets) == 1
                    and isinstance(st.targets[0], ast.Name)
                    and st.targets[0].id == "_name"
                    and isinstance(st.value, ast.Constant)
                ):
                    names.add(st.value.value)
    return names


def test_manifest_basico():
    m = manifest()
    assert m["version"].startswith("19.0.")
    assert m["license"] == "LGPL-3"
    assert m.get("installable", True) is True
    assert {"base", "mail"} <= set(m["depends"])


def test_archivos_declarados_en_el_manifest_existen():
    m = manifest()
    for rel in m.get("data", []) + m.get("demo", []):
        assert (ADDON / rel).is_file(), rel


@pytest.mark.parametrize("py", sorted(ADDON.rglob("*.py")), ids=lambda p: str(p.relative_to(ADDON)))
def test_python_compila(py):
    compile(py.read_text(encoding="utf-8"), str(py), "exec")


@pytest.mark.parametrize("xml", sorted(ADDON.rglob("*.xml")), ids=lambda p: str(p.relative_to(ADDON)))
def test_xml_bien_formado(xml):
    ET.parse(xml)


def test_estan_todos_los_modelos_del_spec():
    assert EXPECTED_MODELS <= own_models()


def test_cada_modelo_propio_tiene_acceso():
    rows = list(csv.DictReader((ADDON / "security" / "ir.model.access.csv").open(encoding="utf-8")))
    covered = {r["model_id:id"].split(".")[-1] for r in rows}
    missing = {"model_" + n.replace(".", "_") for n in own_models()} - covered
    assert not missing, sorted(missing)


def test_los_tests_de_odoo_existen_y_se_importan():
    tests = ADDON / "tests"
    files = sorted(p.stem for p in tests.glob("test_*.py"))
    assert len(files) >= 5, files
    init = (tests / "__init__.py").read_text(encoding="utf-8")
    for stem in files:
        assert f"import {stem}" in init or f"from . import {stem}" in init, stem


def test_ningun_secreto_ni_env_real():
    bad = [p for p in ROOT.rglob("*") if p.is_file() and ".git" not in p.parts
           and (p.name == ".env" or p.suffix in {".key", ".pem", ".p12", ".pfx"})]
    assert not bad, bad
```

Verificación (desde la raíz del worktree; el rojo antes de crear el addon):

```bash
bash $S/verificar.sh kit-arriendos-odoo-r2 1 '~/bin/carga-segura kit-arriendos-odoo-r2-t1 -- python3 -m pytest -p no:cacheprovider tests/test_estructura_kit.py'
```

Rojo esperado: exit≠0 (el addon no existe). Verde: exit=0. Hasta que existan las vistas y el asistente (Tareas 2 y
3), los modelos que falten se cubren en esas tareas: si al cerrar la Tarea 1 `test_estan_todos_los_modelos_del_spec`
solo falla por el modelo del asistente de importación, adelántalo a esta tarea (es un `TransientModel` sin vistas).
Commit(s): `feat(addon): …` / `test(addon): …`.

## Tarea 2 — Vistas, menús, reporte QWeb y traducciones (tareas 9 y 10 del plan de octubre)

Vistas list/form/search, menús, el reporte QWeb y lo de i18n de esas tareas, declarados en el manifest. Tests de Odoo
del reporte y de las vistas que el plan de octubre pide.

```bash
bash $S/verificar.sh kit-arriendos-odoo-r2 2 '~/bin/carga-segura kit-arriendos-odoo-r2-t2 -- python3 -m pytest -p no:cacheprovider tests/test_estructura_kit.py'
```

## Tarea 3 — Importación: asistente, `mappings/` y seed (tareas 7 y 8 del plan de octubre)

`mappings/import_to_odoo.py` idempotente por XML-RPC (`xmlrpc.client` de la stdlib; credenciales SOLO por variables de
entorno, nunca por argumento ni en código), con `external_id` estable, y lo que el plan de octubre pida para generar
`seed/` desde la fuente del ZIP (datos ficticios). Tests SIN Odoo en `tests/test_import.py`: el importador contra un
servidor XML-RPC falso en memoria (subclase de `xmlrpc.server.SimpleXMLRPCServer` en un hilo, o un doble del proxy)
que pruebe: (a) la primera corrida crea, (b) la segunda no duplica nada, (c) un cambio en el seed actualiza sin
duplicar, (d) faltar una variable de entorno de conexión termina con error claro y sin conectar.

```bash
bash $S/verificar.sh kit-arriendos-odoo-r2 3 '~/bin/carga-segura kit-arriendos-odoo-r2-t3 -- python3 -m pytest -p no:cacheprovider tests'
```

## Tarea 4 — Compose, `odoo.conf` y scripts (tareas 11, 12, 14 y 15 del plan de octubre)

`compose/docker-compose.yaml`, `compose/odoo.conf` (endurecido: `list_db = False`, `dbfilter`, `proxy_mode`, sin
`admin_passwd` literal) y `compose/.env.example` siguiendo el patrón de `/home/cesar/ai-worktrees/_ref/hefesto-reservas-odoo/compose/`. Scripts de `scripts/`
(`init.sh`, `smoke.sh`, `verify.sh` y los que pida el plan de octubre) con `set -euo pipefail`, que pasen shellcheck.
`verify.sh` corre el import dos veces y comprueba que no duplica (Review Focus). No se ejecutan aquí (piden Docker).

```bash
bash $S/verificar.sh kit-arriendos-odoo-r2 4 'bash -c "find scripts -name \"*.sh\" -print0 | xargs -0 -r shellcheck -S warning -x && find scripts -name \"*.sh\" -print0 | xargs -0 -r -n1 bash -n && test -s compose/docker-compose.yaml && test -s compose/.env.example"'
bash $S/verificar.sh kit-arriendos-odoo-r2 4 'python3 -c "import re,sys; bad=[l for l in open(\"compose/.env.example\") if re.match(r\"[A-Z_]*(PASSWORD|PASSWD|SECRET|TOKEN|KEY)[A-Z_]*=\", l) and l.split(\"=\",1)[1].strip() not in (\"\", \"REEMPLAZAR\")]; print(bad); sys.exit(1 if bad else 0)"'
```

## Tarea 5 — Regresión del ZIP, docs y CI (tareas 13 del plan de octubre)

1. Copiar los tests del ZIP (`/home/cesar/ai-worktrees/hefesto-arriendos-supabase-odoo-docs-al-dia/tests/*.test.mjs` y lo que importen) a `legacy/tests/` y dejarlos verdes
   con `node --test` (ajustar solo rutas de import, nunca aserciones).
2. `README.md` y `docs/INSTALACION.md` ejecutables y al día con lo construido.
3. `.github/workflows/ci.yml`: conservar el job `kit` tal cual y AGREGAR al final de `jobs:` exactamente estos dos
   jobs (son la verificación real de Odoo, en GitHub):

```yaml
  odoo:
    name: Odoo instala el módulo y pasa sus tests
    runs-on: ubuntu-24.04
    needs: kit
    services:
      db:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: odoo
          POSTGRES_HOST_AUTH_METHOD: trust
          POSTGRES_DB: postgres
        options: >-
          --health-cmd "pg_isready -U odoo"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 20
    steps:
      - uses: actions/checkout@v4
      - name: Instalar hefesto_arriendos con --test-enable
        run: |
          docker run --rm --network ${{ job.services.db.network }} \
            -v "$PWD/odoo:/mnt/extra-addons:ro" odoo:19.0 \
            odoo -d ci_test --db_host db --db_user odoo --db_password ci \
            --addons-path=/mnt/extra-addons,/usr/lib/python3/dist-packages/odoo/addons \
            -i hefesto_arriendos --test-enable --test-tags /hefesto_arriendos --stop-after-init --log-level=test 2>&1 | tee odoo.log
          ! grep -E " (ERROR|CRITICAL) " odoo.log
          grep -E "odoo.tests.result: 0 failed, 0 error\(s\) of [1-9][0-9]* tests" odoo.log

  python:
    name: Tests sin Odoo (estructura, importador y regresión del ZIP)
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - name: Compose renderiza con el .env de ejemplo
        run: docker compose --env-file compose/.env.example -f compose/docker-compose.yaml config --quiet
      - name: Scripts
        run: |
          find scripts -name '*.sh' -print0 | xargs -0 -r shellcheck -S warning -x
          find scripts -name '*.py' -print0 | xargs -0 -r python3 -m py_compile
      - name: pytest
        run: |
          python3 -m pip install --quiet pytest
          python3 -m pytest -p no:cacheprovider tests
      - name: Regresión del ZIP
        run: node --test legacy/tests/
```

```bash
bash $S/verificar.sh kit-arriendos-odoo-r2 5 '~/bin/carga-segura kit-arriendos-odoo-r2-t5 -- node --test legacy/tests/'
bash $S/verificar.sh kit-arriendos-odoo-r2 5 'python3 -c "import yaml,sys; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); j=d[\"jobs\"]; sys.exit(0 if {\"kit\",\"odoo\",\"python\"} <= set(j) else 1)"'
```

## Tarea 6 — Cierre local

```bash
bash $S/verificar.sh kit-arriendos-odoo-r2 6 '~/bin/carga-segura kit-arriendos-odoo-r2-fin -- python3 -m pytest -p no:cacheprovider tests'
bash $S/verificar.sh kit-arriendos-odoo-r2 6 '~/bin/carga-segura kit-arriendos-odoo-r2-node -- node --test legacy/tests/'
bash $S/verificar.sh kit-arriendos-odoo-r2 6 'bash -c "for d in compose odoo mappings seed scripts; do test -n \"$(find $d -type f -print -quit)\" || exit 1; done; test -s docs/SPEC.md && test -s docs/MAPPING.md && test -s docs/INSTALACION.md"'
bash $S/verificar.sh kit-arriendos-odoo-r2 6 'bash -c "! grep -E \"CARGA_MAX|SKIP_PREPUSH|no-verify\" .superpowers/minimax/kit-arriendos-odoo-r2/verificacion.txt"'
bash $S/verificar.sh kit-arriendos-odoo-r2 6 'bash -c "! git log e3ff313..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh kit-arriendos-odoo-r2 6 'bash -c "test -z \"$(git status --porcelain --untracked-files=all)\""'
```

Los tests de Odoo y `docker compose config` corren en GitHub tras el push del arquitecto; su resultado no es parte de
esta entrega local.

## Fuera de alcance

- Desplegar, crear la isla en Contabo, DNS o certificados. Push, PR o merge (los hace el arquitecto/coordinador).
- Tocar `docs/superpowers/plans/` o `docs/SPEC.md` (solo lectura), `.githooks`, la skill o los hooks.
- Datos reales de clientes. Dependencias Python externas en el addon (`external_dependencies`).

## Crítica del plan

Sellado sin crítica externa (6-dic-2026): gemini vetado desde el arnés hasta agy-token-vuelta, Copilot en
enfriamiento, DeepSeek sin saldo y Codex sin cuota hasta el 10-dic. Carril no sensible (AJUSTE de César). Los 15
comandos de verificación se ensayaron antes de sellar (sintaxis, rojo de la Tarea 1 con 5 fallas, chequeo del
`.env.example` contra reservas en 0 y chequeo de jobs del CI en 1 sobre la rama actual). La revisión la hace MiniMax
meticuloso y la CI de GitHub corre los tests de Odoo.

## Datos de cliente: no

PLAN_LISTO
