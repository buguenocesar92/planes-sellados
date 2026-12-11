# Plan: soporte-odoo-acl

- **Repo:** Hefesto-spa/hefesto-soporte-odoo (Hefesto, cuenta personal).
- **Worktree:** `~/ai-worktrees/soporte-odoo-acl`, rama `feature/soporte-odoo-acl`, sacada de `origin/develop` en `6fe59c1` (el merge del PR #1).
- **Encargo:** traspaso de MVP. dev-8e (6-dic) pidió que el ACL del addon vaya primero y con su test, porque sin ACL el acceso a los modelos queda indefinido.
- **Zona sensible:** autorización (ACL). Construye sonnet con `/home/cesar/Dev/reports/seguridad-octubre-2026/continuacion-20261026/claude-sub-construye.sh` (lo lanza el arquitecto), por la regla de la ola del 6-dic: MiniMax no tiene saldo y la zona sensible no la construye MiniMax. Revisa otra casa: Copilot cuenta 2 (`/home/cesar/Dev/reports/personal/herramientas/copilot2.sh`, GPT; lo lanza el arquitecto, autorizado por el coordinador el 6-dic). Por ser zona sensible, la aprobación es provisional hasta que confirme otra casa que no sea GPT.

## Datos de cliente: no

## Diagnóstico

El addon `odoo/hefesto_soporte` hoy no se instala ni define accesos:

1. **Sin ACL.** `__manifest__.py:13` declara `security/ir.model.access.csv`, pero `security/` solo tiene `.gitkeep`. El modelo nuevo `hefesto_soporte.procedure` (`models/procedure.py:5`) queda sin reglas de acceso. Odoo avisa «has no access rules» y solo el superusuario lo ve. Los otros tres modelos (`project.task`, `account.analytic.account`/`account.analytic.line` y `res.partner`) son `_inherit` y usan las ACL de su módulo.
2. **El manifiesto apunta a 7 archivos que no existen**, en `__manifest__.py:14-20`:
   - `data/project_task_stage.xml`
   - `views/project_task_view.xml`, `views/analytic_account_view.xml`, `views/procedure_view.xml`, `views/res_partner_view.xml`
   - `reports/ticket_report.xml`, `reports/contract_usage_report.xml`

   Odoo aborta la instalación al no encontrarlos.
3. **El `__init__.py` raíz está vacío (0 bytes),** así que `models/` nunca se importa y ningún campo `x_*` existe.
4. **Sin `depends`.** El addon extiende `project.task` y `account.analytic.*`, pero no declara `project` ni `analytic`. Puede instalarse antes que ellos y fallar.
5. **Odoo rechaza el manifiesto aunque existan los archivos.** `__manifest__.py:27-28` termina con un comentario y `_HS_TECHNICAL_NAME = "hefesto_soporte"` después del diccionario. Odoo lee el manifiesto con `ast.literal_eval` sobre el archivo completo, y una asignación da `SyntaxError`. `git grep -n _HS_TECHNICAL_NAME` (6-dic) solo lo encuentra en el propio manifiesto: ningún test ni script lo usa. `grep -rn _HS_TECHNICAL_NAME .superpowers/` (6-dic) no da resultados fuera de este plan, y en `~/Dev/personal` solo aparece en el manifiesto de la copia `mvp/hefesto-soporte-odoo-impl`, que es el mismo addon y tampoco lo lee.
6. `__manifest__.py:9` dice `"author": "César Bugueño, KraftDo SpA"`. El nombre KraftDo ya no se usa en nada nuevo; va «Hefesto».

## Decisión de permisos (mínimo privilegio)

| Grupo | read | write | create | unlink | Motivo |
|---|---|---|---|---|---|
| `project.group_project_user` (agentes) | 1 | 0 | 0 | 0 | Consultan la base de conocimiento |
| `project.group_project_manager` | 1 | 1 | 1 | 1 | Mantienen los procedimientos |

Ninguna fila sin grupo: sin grupo sería acceso global, incluido el portal.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es configuración declarativa del addon con un test estático.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Permitido en local: editar, `git`, `python3 -m pytest -q -p no:cacheprovider tests/test_addon_estatico.py` y `python3 -m pytest -q -p no:cacheprovider mappings/test_import.py` (pytest 9.0.2 está en el host y los tests son estáticos y corren en segundos), y `ruff check tests/test_addon_estatico.py`.
  - Prohibido: docker, Odoo, `pip install`, builds, `~/bin/carga-segura` y `gh`.
  - La instalación real del addon en Odoo queda fuera de alcance; irá en un plan de CI aparte.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando que use `$S`.
- **Commits:**
  - Archivos nuevos: primero `git add -- <rutas>`, después `git -c core.fsmonitor=false commit --only -- <rutas>`.
  - En español, sin `Co-Authored-By` ni atribución a una IA.
  - Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`. Si un hook bloquea, escribe `bloqueo.md` con el comando y el mensaje, y PARA.
  - Nada de push ni de PR.
- **Verificación:**
  - Cada una se registra con `bash $S/verificar.sh soporte-odoo-acl <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
  - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.
  - CADA tarea necesita su verificación en verde; la tarea 1 además su rojo.
- **Alcance:** solo los archivos que nombra cada tarea. No crees vistas, reportes ni datos de etapas: van en otro plan.

## Tarea 1: test estático del addon (rojo)

**Paso 0, línea base:** `bash $S/verificar.sh soporte-odoo-acl 0 'python3 -m pytest -q -p no:cacheprovider mappings/test_import.py'`. Tiene que salir 0; el arquitecto midió `29 passed` el 6-dic. Después: `bash $S/verificar.sh soporte-odoo-acl 0 'ruff --version && command -v red-team-fuzzer && command -v universal-pattern-detector'`. Si alguno sale distinto de 0, escribe `bloqueo.md` y PARA.

**Archivo nuevo:** `tests/test_addon_estatico.py`, con este contenido exacto:

```python
"""Contrato estatico del addon hefesto_soporte: instalable y con accesos definidos.

No arranca Odoo: lee el manifiesto, los modelos y el CSV de accesos. Lo que comprueba es lo que
hace fallar la instalacion o deja el acceso indefinido.
"""

import ast
import csv
import re
from pathlib import Path

import pytest

ADDON = Path(__file__).resolve().parents[1] / "odoo" / "hefesto_soporte"
ACL = ADDON / "security" / "ir.model.access.csv"
CABECERA = ["id", "name", "model_id:id", "group_id:id", "perm_read", "perm_write", "perm_create", "perm_unlink"]
GRUPO_USUARIO = "project.group_project_user"
GRUPO_GESTOR = "project.group_project_manager"


def _manifiesto() -> dict:
    arbol = ast.parse((ADDON / "__manifest__.py").read_text(encoding="utf-8"))
    for nodo in arbol.body:
        if isinstance(nodo, ast.Expr) and isinstance(nodo.value, ast.Dict):
            return ast.literal_eval(nodo.value)
    raise AssertionError("__manifest__.py no tiene el diccionario del manifiesto")


def _modelos_nuevos() -> list[str]:
    nombres = []
    for ruta in sorted((ADDON / "models").glob("*.py")):
        for nodo in ast.walk(ast.parse(ruta.read_text(encoding="utf-8"))):
            if isinstance(nodo, ast.Assign) and any(
                isinstance(t, ast.Name) and t.id == "_name" for t in nodo.targets
            ):
                nombres.append(ast.literal_eval(nodo.value))
    return nombres


def _filas_acl() -> list[dict]:
    assert ACL.is_file(), "falta security/ir.model.access.csv"
    with ACL.open(encoding="utf-8", newline="") as f:
        lector = csv.reader(f)
        assert next(lector) == CABECERA, "cabecera del CSV de accesos distinta de la de Odoo"
        filas = [fila for fila in lector if fila]
        for fila in filas:
            assert len(fila) == len(CABECERA), f"fila con {len(fila)} columnas: {fila}"
            assert fila[0].strip() and fila[1].strip(), f"fila sin id o sin name: {fila}"
        return [dict(zip(CABECERA, fila)) for fila in filas]


def test_el_manifiesto_se_lee_como_odoo() -> None:
    texto = (ADDON / "__manifest__.py").read_text(encoding="utf-8")
    assert isinstance(ast.literal_eval(texto), dict), "Odoo lee el manifiesto con ast.literal_eval del archivo completo"


def test_todos_los_archivos_de_datos_existen() -> None:
    faltantes = [d for d in _manifiesto().get("data", []) if not (ADDON / d).is_file()]
    assert faltantes == [], f"el manifiesto declara archivos inexistentes: {faltantes}"


def test_el_acl_se_carga_primero() -> None:
    datos = _manifiesto().get("data", [])
    assert datos and datos[0] == "security/ir.model.access.csv"


def test_declara_las_dependencias_que_extiende() -> None:
    depende = _manifiesto().get("depends", [])
    assert "project" in depende
    assert "analytic" in depende


def test_el_paquete_importa_los_modelos() -> None:
    raiz = (ADDON / "__init__.py").read_text(encoding="utf-8")
    assert re.search(r"^from \. import models\s*$", raiz, re.MULTILINE), "__init__.py no importa models"


def test_autor_es_hefesto() -> None:
    autor = _manifiesto().get("author", "")
    assert "Hefesto" in autor
    assert "KraftDo" not in autor


def test_cada_modelo_nuevo_tiene_acceso_para_agentes_y_gestores() -> None:
    nuevos = _modelos_nuevos()
    assert "hefesto_soporte.procedure" in nuevos
    filas = _filas_acl()
    for modelo in nuevos:
        ref = "model_" + modelo.replace(".", "_")
        grupos = {f["group_id:id"] for f in filas if f["model_id:id"] == ref}
        assert {GRUPO_USUARIO, GRUPO_GESTOR} <= grupos, f"{modelo}: faltan grupos, tiene {grupos}"


@pytest.mark.parametrize("campo", ["perm_write", "perm_create", "perm_unlink"])
def test_agentes_solo_leen(campo: str) -> None:
    agentes = [f for f in _filas_acl() if f["group_id:id"] == GRUPO_USUARIO]
    assert agentes, "no hay filas del grupo de agentes"
    for fila in agentes:
        assert fila["perm_read"] == "1", f"{fila['id']}: el agente debe poder leer"
        assert fila[campo] == "0", f"{fila['id']}: el agente no debe tener {campo}"


def test_gestores_tienen_crud_completo() -> None:
    gestores = [f for f in _filas_acl() if f["group_id:id"] == GRUPO_GESTOR]
    assert gestores, "no hay filas del grupo de gestores"
    for f in gestores:
        assert [f[c] for c in CABECERA[4:]] == ["1", "1", "1", "1"], f["id"]


def test_ninguna_fila_da_acceso_global_ni_ids_repetidos() -> None:
    filas = _filas_acl()
    assert filas, "el CSV de accesos no tiene filas"
    assert all(f["group_id:id"].strip() for f in filas), "fila sin grupo: acceso global (incluye portal)"
    ids = [f["id"] for f in filas]
    assert len(ids) == len(set(ids)), "ids de acceso repetidos"
    for f in filas:
        assert {f[c] for c in CABECERA[4:]} <= {"0", "1"}, f"{f['id']}: permisos deben ser 0 o 1"
    assert {f["group_id:id"] for f in filas} <= {GRUPO_USUARIO, GRUPO_GESTOR}, "grupo no autorizado en el ACL"
    modelos = {"model_" + m.replace(".", "_") for m in _modelos_nuevos()}
    assert {f["model_id:id"] for f in filas} <= modelos, "fila para un modelo que el addon no define"
```

**Criterio del rojo:** la última línea de la salida CONTIENE `11 failed, 1 passed` (seguida del tiempo). Pasa solo `test_el_acl_se_carga_primero`, porque el manifiesto ya declara el CSV en primer lugar aunque el archivo no exista. `test_el_manifiesto_se_lee_como_odoo` falla con `SyntaxError` dentro del test, y eso cuenta como `failed`, no como error de colección. No debe haber errores de colección, `ImportError` ni `ModuleNotFoundError`; si los ves, PARA y escribe `bloqueo.md`. Prueba en seco del arquitecto (6-dic): rojo `11 failed, 1 passed`; con la Tarea 2 aplicada, `12 passed`.

**Verificación (rojo):** `bash $S/verificar.sh soporte-odoo-acl 1 --rojo 'out=$(python3 -m pytest -q -p no:cacheprovider tests/test_addon_estatico.py 2>&1); printf "%s\n" "$out"; ! printf "%s\n" "$out" | tail -n1 | grep -q "11 failed, 1 passed"'`

El comando sale 1 solo si la última línea contiene `11 failed, 1 passed`. Con cualquier otro resultado (error de colección, falta pytest, ruta mal escrita) sale 0 y `verificar.sh --rojo` lo rechaza. La salida completa queda en la evidencia.

**Verificación (verde de la Tarea 1, después del rojo y antes del commit):** `bash $S/verificar.sh soporte-odoo-acl 1 'ruff check tests/test_addon_estatico.py && out=$(python3 -m pytest -q -p no:cacheprovider --collect-only tests/test_addon_estatico.py 2>&1); rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && printf "%s\n" "$out" | tail -n1 | grep -q "12 tests collected"'`

Sale 0 si ruff pasa y se recogen exactamente 12 tests sin errores de colección. La compuerta exige un verde por tarea.

**Commit:** `git add -- tests/test_addon_estatico.py && git -c core.fsmonitor=false commit --only -m "test: contrato estático del addon (manifiesto, depends, ACL) en rojo" -- tests/test_addon_estatico.py`

## Tarea 2: ACL y addon instalable (verde)

**Archivos:**

1. `odoo/hefesto_soporte/security/ir.model.access.csv` (nuevo). Lleva este contenido exacto: cada línea empieza en la columna 1, sin espacios al inicio ni al final, y el archivo termina en un salto de línea.

```
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_hefesto_soporte_procedure_user,hefesto_soporte.procedure agente,model_hefesto_soporte_procedure,project.group_project_user,1,0,0,0
access_hefesto_soporte_procedure_manager,hefesto_soporte.procedure gestor,model_hefesto_soporte_procedure,project.group_project_manager,1,1,1,1
```
2. Borra `odoo/hefesto_soporte/security/.gitkeep` con `git rm -q`, porque el directorio ya tiene contenido.
3. `odoo/hefesto_soporte/__init__.py`: una sola línea, `from . import models`.
4. `odoo/hefesto_soporte/__manifest__.py`: reemplázalo entero por este contenido exacto (sangría de 4 espacios; termina en `}` y un salto de línea, sin `_HS_TECHNICAL_NAME`):

```python
{
    "name": "Hefesto Soporte",
    "version": "19.0.1.0.0",
    "summary": "Helpdesk + analytic timesheets for Hefesto Soporte",
    "description": "Addon Odoo 19 CE: hefesto_soporte — extiende project.task con SLA, "
                   "account.analytic.account con contratos, res.partner con flag de activo "
                   "para agentes y agrega el modelo procedure para KB. "
                   "Sin dependencias Enterprise.",
    "author": "Hefesto",
    "license": "LGPL-3",
    "category": "Services",
    "depends": ["project", "analytic"],
    "data": [
        "security/ir.model.access.csv",
    ],
    "installable": True,
    "application": False,
    "auto_install": False,
}
```

**Verificación (verde):** `bash $S/verificar.sh soporte-odoo-acl 2 'out=$(python3 -m pytest -q -p no:cacheprovider tests/test_addon_estatico.py 2>&1); rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && printf "%s\n" "$out" | tail -n1 | grep -q "12 passed" && ! printf "%s\n" "$out" | grep -q skipped && python3 -m pytest -q -p no:cacheprovider mappings/test_import.py && ruff check tests/test_addon_estatico.py && git diff --check HEAD'`

Corre la verificación después de `git add` de los archivos nuevos y del `git rm`, y antes del commit.

**Commit:** `git add -- odoo/hefesto_soporte/security/ir.model.access.csv && git -c core.fsmonitor=false commit --only -m "addon: ACL de procedure por grupo de proyecto y manifiesto instalable" -- odoo/hefesto_soporte/security/ir.model.access.csv odoo/hefesto_soporte/security/.gitkeep odoo/hefesto_soporte/__init__.py odoo/hefesto_soporte/__manifest__.py`

## Verificación final

La corre el constructor después del commit de la Tarea 2, con `bash $S/verificar.sh soporte-odoo-acl final '<cmd>'` y salida 0:

1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

El repo no tiene CI todavía (`.github/` no existe), así que no hay final remoto en este plan. La prueba de instalación en Odoo 19 real va en el plan siguiente (CI con `odoo -i hefesto_soporte --stop-after-init`). El arquitecto abre el PR a `develop` y lo declara así.

## Fuera de alcance

- Comprobar que cada `models/*.py` esté importado en `models/__init__.py` (hoy lo están todos): va al plan de CI con instalación real de Odoo, que lo detecta al instalar.

- Vistas, reportes QWeb y etapas de tarea (los 7 archivos quitados del manifiesto).
- CI del repo y prueba de instalación en Odoo real.
- Reglas de registro (`ir.rule`) por compañía o por cliente.
- Release develop→main.
- **Deuda conocida para el plan de CI e instalación** (detectada en la crítica, sin verificar): con el addon instalado, `mappings/import_to_odoo.py` escribe campos que el addon no define (`x_task_external_id` y `x_customer_external_id` en `project.project`) y manda `x_priority` como entero a un `Selection` que espera los textos `"0"`–`"3"`. El import fallaría.

PLAN_LISTO
