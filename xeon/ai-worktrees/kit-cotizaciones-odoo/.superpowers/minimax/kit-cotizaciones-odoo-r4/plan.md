# Plan r4 — kit cotizaciones → Odoo 19 CE (`kit-cotizaciones-odoo-r4`)

> 10-dic-2026. Arquitecto: Claude Opus (carril c06). Constructor: `implementador-tdd` (Sonnet), una invocación por tarea.
> Revisión: `ARQUITECTO_CADENA=claude` (decisión de César del 10-dic para esta tanda: «solo Claude Opus + modelos baratos»;
> reemplaza la cadena copilot,codex,… para este carril). Rama `feature/ci-kit` del worktree `/home/cesar/ai-worktrees/kit-cotizaciones-odoo`,
> PR #1 de `Hefesto-spa/hefesto-cotizaciones-odoo` (base `develop`, `behind_by=0`). Reemplaza a r3 (sellado el 6-dic con
> crítica omitida y luego objetado por Copilot 2 en `kit-cotizaciones-odoo-r3/critica-otra-casa.md`).

## Diagnóstico (medido hoy, 10-dic, en el worktree)

Comandos: `git status --short`, `git diff --stat`, `find odoo compose legacy scripts tests -type f`,
`python3 -m pytest -p no:cacheprovider -q tests`, `node --test legacy/tests/`.

1. **Trabajo sin commitear del constructor del 6-dic (lo detuvo la pausa; no borrar).** Modificados: `.github/workflows/ci.yml`
   (+52, jobs `odoo` y `python`), `.gitignore` (+1, `compose/odoo.conf.generado`), `docs/INSTALACION.md` (reescrito).
   Sin rastrear: `README.md`, `package.json`, `compose/{docker-compose.yaml,odoo.conf,.env.example}`,
   `scripts/{init.sh,smoke.sh,verify.sh,render_config.py}`, `legacy/{lib,portable,tests}`, `tests/{test_estructura_kit.py,test_import.py,fake_odoo.py}`
   y el addon `odoo/hefesto_cotizaciones/` (manifest, hooks, 8 modelos, wizard, 8 vistas XML, `security/{groups.xml,ir.model.access.csv,rules.xml}`,
   13 módulos de test de Odoo con 79 `def test_`).
2. **Lo que falta, medido:**
   - `mappings/` y `seed/` no existen. `python3 -m pytest tests` sale 2: `tests/test_import.py:16` → `ModuleNotFoundError: No module named 'import_to_odoo'`.
     `.github/workflows/ci.yml:23-24` exige `test -d mappings` y `test -d seed`, así que el job `kit` también falla.
   - `odoo/hefesto_cotizaciones/__manifest__.py` declara en `data` solo los 3 archivos de `security/`: las 8 vistas existen pero
     no se cargan. Faltan `views/import_wizard_views.xml`, `i18n/es_CL.po`, `tests/test_reporte_pdf.py` (Review Focus #5) y
     `tests/test_vistas_cargan.py` (Task 9-11 del plan de octubre).
   - `node --test legacy/tests/` sale 0 (7 pass).
   - `.superpowers/minimax/kit-cotizaciones-odoo/plan.md` está versionado en los 5 commits locales `311a548..64b8e99`
     (no publicados): los planes no se versionan en ramas de PR.
3. **Objeciones de la crítica de r3 (`kit-cotizaciones-odoo-r3/critica-otra-casa.md`) y cómo se resuelven:**
   - «el encargo parte de `git archive`, sin `.git`»: no aplica al constructor, que trabaja en el worktree real con `.git`
     (era una limitación del contexto del crítico). Se mantiene `git status`/`git commit --only`.
   - «`job.services.db.network` no sirve / el contenedor no alcanza `db`»: se elimina la duda. El servicio publica
     `5432:5432` y el contenedor de Odoo corre con `--network host` y `--db_host 127.0.0.1` (Tarea 4). La CI real en GitHub es
     la prueba; el arquitecto la registra con `ci-github.sh`.
   - «ACL, multiempresa y Review Focus se cumplen con cualquier cosa»: la Tarea 1 fija la **matriz exacta** de
     `ir.model.access.csv`, exige una `ir.rule` multiempresa por cada modelo con `company_id`, exige por nombre los 5 archivos
     de Review Focus más uno de seguridad (`test_seguridad_acceso.py`: un usuario no borra cotizaciones y otra empresa no las
     lee), y la CI exige que cada uno de esos módulos aparezca ejecutado en el log de Odoo.
   - «la idempotencia solo se prueba con un XML-RPC falso»: la Tarea 4 agrega el job `integracion`, que levanta Odoo 19 real
     en GitHub, instala el módulo y corre `scripts/verify.sh` (dos importaciones, mismo resumen y sin duplicados).
   - «datos personales en snapshots»: el seed es el `seed()` de demostración de `legacy/lib/domain.ts:8` (`demo:true`, correos
     `@example.com`, teléfonos `+56 9 5555 050x`, RUT vacío). Un test lo fija (Tarea 2) y `.gitignore` excluye cualquier otro
     `seed/*.state.json`.

4. **Ronda 1 de crítica de r4 (Opus, `critica-plan.md`), medida y aplicada:** `tests/test_import.py:162-164` exigía
   `@example.cl` y RUT válido, contrario al seed de `legacy/lib/domain.ts:8` (se autoriza cambiar esas líneas, Tarea 2);
   `models/cotizacion.py:104` deja saltar el candado con `hefesto_skip_lock` desde cualquier cliente XML-RPC (se restringe
   a superusuario/`base.group_system`, Tarea 1); `wizards/import_wizard.py:8` usa el módulo de xmlid
   `hefesto_cotizaciones_data` (el importador usa el mismo); la imagen `odoo:19.0` inyecta `HOST/USER/PASSWORD` por
   variables (se pasan con `-e`); `! grep` no corta con `set -e` (se usa `if grep …; then exit 1; fi`); `git commit --only`
   tras `rm --cached` re-agrega el archivo (Tarea 5 sin `--only`); el reporte marca «Vigencia vencida»
   (`views/report_cotizacion.xml:56`) solo en `Enviada`; el `get_view` excluye las plantillas qweb.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Un addon Odoo sigue el patrón del framework (modelos + vistas + seguridad declarativa) y el
importador es un script idempotente por `external_id`. No hay tres variantes ni acoplamiento probado que justifique otro.

## Reglas para el constructor

- Trabaja en `/home/cesar/ai-worktrees/kit-cotizaciones-odoo` con rutas absolutas o `git -C`; sin `cd`.
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **No borres el trabajo sin commitear.** Para cada tarea: `git status`, contrasta con los criterios, completa lo que falte.
- TDD: el `--rojo` primero cuando el test es nuevo y el código no existe. Si el código ya existe (trabajo del 6-dic) y el
  test nuevo pasa de inmediato, registra igual el comando con `verificar.sh … --rojo` (quedará `exit` 1 = «no estaba rojo»),
  y sigue: la nota queda en la evidencia; no lo fuerces a rojo.
- Toda verificación con `bash $S/verificar.sh kit-cotizaciones-odoo-r4 <N|final> [--rojo] '<cmd>'`. `verificacion.txt` es de
  solo anexar: nunca lo edites.
- Commit por tarea: `git -C <wt> add -- <rutas nuevas>` (solo esas) y `git -C <wt> commit --only -m "<mensaje literal>" -- <rutas>`.
  Nunca `git add -A`, `.`, `stash`, `reset`, `--no-verify`, `*_OMITIR`, `CARGA_MAX*`, `SKIP_PREPUSH`. Sin atribución a IA.
- Sin Docker, sin `gh`, sin push, sin red (salvo lo que ya traiga el sistema). Odoo no está instalado: los tests de Odoo se
  escriben con cuidado y los corre la CI de GitHub.
- Nunca `.env` reales ni llaves. Solo `compose/.env.example` con secretos vacíos o `REEMPLAZAR`.
- Antes de empezar: `command -v actionlint shellcheck ruff node msgfmt && python3 -c "import yaml"`. Si falta alguna, anótalo en
  `bloqueo.md` y sigue con lo que no la necesita; nunca saltes un paso en silencio.
- Si un test de este plan es contradictorio con el código o con otro test, **para y reporta** en `bloqueo.md`; no edites el plan
  ni las aserciones.

## Tarea 0 — Congelar los tests del 6-dic antes de tocarlos

**Pasos**
1. `git -C <wt> add -- tests/fake_odoo.py tests/test_import.py` y
   `git -C <wt> commit --only -m "test(import): congela el Odoo falso y los tests del importador del 6-dic" -- tests/fake_odoo.py tests/test_import.py`.
   Sin cambiar su contenido. Así las comprobaciones posteriores (`git diff HEAD -- …`) miden de verdad.
2. Crear `ruff.toml` en la raíz, literal:

```toml
target-version = "py312"

[lint]
select = ["E4", "E7", "E9", "F", "B"]

[lint.per-file-ignores]
"__init__.py" = ["F401"]
```

   (El repo no tenía configuración: con la del usuario, `ruff check` daba hoy 52 hallazgos, 24 de ellos F401 en los
   `__init__.py` del addon, que Odoo necesita, y 11 de orden de imports. Con esta selección, todo hallazgo que quede se
   corrige en la tarea dueña del archivo; nunca con `# noqa`, salvo `B018` en un test de Odoo que evalúa un campo a
   propósito, con comentario del porqué.)

**Verificación**

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 0 'bash -c "git ls-files --error-unmatch tests/fake_odoo.py tests/test_import.py ruff.toml >/dev/null && git diff --quiet HEAD -- tests/fake_odoo.py tests/test_import.py"'
```

**Commit:** el del paso 1, y `git -C <wt> add -- ruff.toml` + `git -C <wt> commit --only -m "chore(lint): configuración mínima de ruff para el kit" -- ruff.toml`.

## Tarea 1 — Seguridad y Review Focus fijados (matriz ACL, reglas multiempresa, tests nombrados)

**Pasos**
1. `tests/test_estructura_kit.py`: conservar los 8 tests existentes y **agregar al final** los tres tests literales de abajo.
2. `odoo/hefesto_cotizaciones/security/ir.model.access.csv`: debe coincidir exactamente con `ACL_ESPERADA` (hoy ya coincide;
   si difiere, se ajusta el CSV, no el test).
3. `odoo/hefesto_cotizaciones/security/rules.xml`: una `ir.rule` por cada modelo con campo `company_id` (hoy: config,
   product, cotizacion, linea, payment, tarea, historial). Si `product.py` o `tarea.py` o `payment.py` no declaran
   `company_id`, agregarlo (`fields.Many2one("res.company", required=True, default=lambda s: s.env.company, index=True)`;
   en `payment` y `tarea` puede ser `related` almacenado a la cotización, como `linea.py:25`).
4. `models/cotizacion.py:104` (`write`): el contexto `hefesto_skip_lock` solo vale si `self.env.su` o
   `self.env.user.has_group("base.group_system")`; para cualquier otro usuario se ignora y el candado aplica. Motivo: un
   cliente XML-RPC controla el contexto. (El asistente de importación,
   `import_wizard.py:140-142`, lo usa un manager
   (`import_wizard.py:28-32` lo comprueba): allí cambiar `record.with_context(...)` y `self.env[model].with_context(...)` por
   sus versiones `.sudo().with_context(...)`, para no romper su flujo; lo prueba `test_manager_importa_con_el_asistente`.
   `_register` usa **siempre** `self.env["ir.model.data"].sudo().create(...)` (la ACL base solo deja crear a
   `base.group_system`). Como `sudo()` salta la `ir.rule` multiempresa, en `_upsert`, antes de escribir un registro
   encontrado con campo `company_id`, si `record.company_id and record.company_id.id != self.env.company.id`, lanzar
   `UserError(_("El registro %s pertenece a otra empresa.") % key)`.)
5. Crear `odoo/hefesto_cotizaciones/tests/test_seguridad_acceso.py`. Clase que hereda de `CotizacionesCase`
   (`tests/common.py:5`), usuarios con `odoo.tests.common.new_test_user(...)`, cotizaciones con `self.make_quote()`. Tres tests:
   - `test_usuario_no_borra_cotizacion`: `u = new_test_user(self.env, login="kit_user", groups="hefesto_cotizaciones.group_cotizaciones_user")`;
     `cot = self.make_quote()`; `with self.assertRaises(AccessError): cot.with_user(u).unlink()`.
   - `test_otra_empresa_no_lee_la_cotizacion`: `b = self.env["res.company"].create({"name": "Empresa B"})`;
     `u = new_test_user(self.env, login="kit_b", groups="hefesto_cotizaciones.group_cotizaciones_manager", company_id=b.id, company_ids=[(6, 0, [b.id])])`;
     `cot = self.make_quote()` (empresa principal); `cot_b = self.make_quote(company_id=b.id)`;
     `self.assertEqual(self.env["hefesto.cotizaciones.cotizacion"].with_user(u).search([("id", "in", [cot.id, cot_b.id])]), cot_b)`
     (control positivo: filtra la regla multiempresa y no otra cosa).
   - `test_manager_no_salta_el_candado_por_contexto`:
     `u = new_test_user(self.env, login="kit_mgr", groups="hefesto_cotizaciones.group_cotizaciones_manager")`;
     `cot = self.make_quote()`, `self.add_line(cot)`, `cot.write({"state": "Enviada"})` (superusuario); luego
     `with self.assertRaisesRegex(UserError, "Solo se modifica una cotización en Borrador") as cm: cot.with_user(u).with_context(hefesto_skip_lock=True).write({"title": "otro"})`,
     `self.assertNotIsInstance(cm.exception, AccessError)`, y como control positivo
     `cot.with_user(u).write({"sent_reference": "x"})` no lanza (`sent_reference` no está en `LOCKED_FIELDS`, `cotizacion.py:16`).
   - `test_manager_importa_con_el_asistente`: manager no-system (`login="kit_imp"`); `DATOS` = copia de
     `TestImport._state()` (`odoo/hefesto_cotizaciones/tests/test_import.py:14-39`, importada desde ese módulo o copiada
     literal, conserva `schemaVersion: 1` que exige `import_wizard.py:79-83`) con `quote["id"] = "1003"`,
     `status = "Borrador"`, sin `sentAt` ni `sentReference`, y la tarea apuntando a `"1003"`; crea el asistente como ese
     usuario con `payload=base64.b64encode(json.dumps(DATOS).encode())` y `dry_run=False`; llama `action_import()`;
     comprueba que `self.env.ref("hefesto_cotizaciones_data.quote_1003", raise_if_not_found=False)` existe.
   - `test_manager_no_pisa_otra_empresa_al_importar`: con los mismos `DATOS`, importa como superusuario con
     `with_company(b)` (la cotización queda en la empresa B), guarda su `title`; luego importa como el manager de la
     empresa principal con `DATOS` cuyo título cambió; acepta `UserError` o que `report` diga «omitida»
     (`import_wizard.py:116-119` captura por cotización), y en ambos casos el `title` de la cotización de B no cambió.
   Importarlo en `tests/__init__.py`. Si `group_ids`/`groups_id` difiere en Odoo 19, `new_test_user` lo resuelve: no
   escribir `groups_id` a mano.

**Tests de aceptación (agregar literal a `tests/test_estructura_kit.py`)**

```python
ACL_ESPERADA = {
    ("model_hefesto_cotizaciones_config", "group_cotizaciones_user"): "1000",
    ("model_hefesto_cotizaciones_config", "group_cotizaciones_manager"): "1100",
    ("model_hefesto_cotizaciones_config", "base.group_system"): "1111",
    ("model_hefesto_cotizaciones_product", "group_cotizaciones_user"): "1111",
    ("model_hefesto_cotizaciones_product", "base.group_system"): "1111",
    ("model_hefesto_cotizaciones_cotizacion", "group_cotizaciones_user"): "1000",
    ("model_hefesto_cotizaciones_cotizacion", "group_cotizaciones_manager"): "1111",
    ("model_hefesto_cotizaciones_cotizacion", "base.group_system"): "1111",
    ("model_hefesto_cotizaciones_linea", "group_cotizaciones_user"): "1000",
    ("model_hefesto_cotizaciones_linea", "group_cotizaciones_manager"): "1111",
    ("model_hefesto_cotizaciones_linea", "base.group_system"): "1111",
    ("model_hefesto_cotizaciones_payment", "group_cotizaciones_user"): "1010",
    ("model_hefesto_cotizaciones_payment", "group_cotizaciones_manager"): "1111",
    ("model_hefesto_cotizaciones_payment", "base.group_system"): "1111",
    ("model_hefesto_cotizaciones_tarea", "group_cotizaciones_user"): "1111",
    ("model_hefesto_cotizaciones_tarea", "base.group_system"): "1111",
    ("model_hefesto_cotizaciones_historial", "group_cotizaciones_user"): "1000",
    ("model_hefesto_cotizaciones_historial", "base.group_system"): "1000",
    ("model_hefesto_cotizaciones_import", "group_cotizaciones_manager"): "1111",
    ("model_hefesto_cotizaciones_import", "base.group_system"): "1111",
}

REVIEW_FOCUS = [
    "test_linea_validaciones",
    "test_cotizacion_validity_window",
    "test_cotizacion_accion_send",
    "test_import",
    "test_reporte_pdf",
    "test_seguridad_acceso",
]


def test_matriz_de_acceso_exacta():
    rows = list(csv.DictReader((ADDON / "security" / "ir.model.access.csv").open(encoding="utf-8")))
    real = {
        (r["model_id:id"], r["group_id:id"]): r["perm_read"] + r["perm_write"] + r["perm_create"] + r["perm_unlink"]
        for r in rows
    }
    assert len(rows) == len(real), "filas duplicadas en ir.model.access.csv"
    assert real == ACL_ESPERADA


def test_cada_modelo_con_empresa_tiene_regla_multiempresa():
    con_empresa = set()
    for py in sorted((ADDON / "models").glob("*.py")):
        tree = ast.parse(py.read_text(encoding="utf-8"))
        for node in ast.walk(tree):
            if not isinstance(node, ast.ClassDef):
                continue
            nombre = None
            tiene = False
            for st in node.body:
                if isinstance(st, ast.Assign) and len(st.targets) == 1 and isinstance(st.targets[0], ast.Name):
                    if st.targets[0].id == "_name" and isinstance(st.value, ast.Constant):
                        nombre = st.value.value
                    if st.targets[0].id == "company_id":
                        tiene = True
            if nombre and tiene:
                con_empresa.add("model_" + nombre.replace(".", "_"))
    assert {
        "model_hefesto_cotizaciones_config",
        "model_hefesto_cotizaciones_product",
        "model_hefesto_cotizaciones_cotizacion",
        "model_hefesto_cotizaciones_linea",
        "model_hefesto_cotizaciones_payment",
        "model_hefesto_cotizaciones_tarea",
        "model_hefesto_cotizaciones_historial",
    } <= con_empresa
    reglas = {}
    for rec in ET.parse(ADDON / "security" / "rules.xml").getroot().iter("record"):
        if rec.get("model") != "ir.rule":
            continue
        campos = {f.get("name"): f for f in rec.findall("field")}
        reglas[campos["model_id"].get("ref")] = (campos["domain_force"].text or "")
    faltan = con_empresa - set(reglas)
    assert not faltan, sorted(faltan)
    for modelo in con_empresa:
        assert "company_ids" in reglas[modelo], modelo


def test_review_focus_y_seguridad_existen_y_se_importan():
    init = (ADDON / "tests" / "__init__.py").read_text(encoding="utf-8")
    for stem in REVIEW_FOCUS:
        assert (ADDON / "tests" / f"{stem}.py").is_file(), stem
        assert f"from . import {stem}" in init, stem
```

Rojo hoy: `test_review_focus_y_seguridad_existen_y_se_importan` (faltan `test_reporte_pdf.py` y `test_seguridad_acceso.py`).
Regresión: los otros dos (deben pasar ya, o pasar tras los pasos 2-3).
Nota: `test_reporte_pdf.py` se crea en la Tarea 3; esta tarea se cierra con el tercer comando de abajo (seguridad
presente e importada) y el test de Review Focus completo queda verde en la Tarea 3.

**Verificación**

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 1 --rojo '~/bin/carga-segura kit-r4-t1 -- python3 -m pytest -p no:cacheprovider tests/test_estructura_kit.py -k "review_focus"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 1 '~/bin/carga-segura kit-r4-t1 -- python3 -m pytest -p no:cacheprovider tests/test_estructura_kit.py -k "not review_focus"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 1 'python3 -c "import pathlib,py_compile;t=pathlib.Path(\"odoo/hefesto_cotizaciones/tests\");i=(t/\"__init__.py\").read_text();py_compile.compile(str(t/\"test_seguridad_acceso.py\"),doraise=True);assert \"from . import test_seguridad_acceso\" in i;s=(t/\"test_seguridad_acceso.py\").read_text();assert all(n in s for n in (\"test_usuario_no_borra_cotizacion\",\"test_otra_empresa_no_lee_la_cotizacion\",\"test_manager_no_salta_el_candado_por_contexto\",\"test_manager_importa_con_el_asistente\",\"test_manager_no_pisa_otra_empresa_al_importar\"));print(\"ok\")"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 1 'bash -c "grep -n \"hefesto_skip_lock\" odoo/hefesto_cotizaciones/models/cotizacion.py && grep -qE \"env\\.su|has_group\\(.base\\.group_system.\\)\" odoo/hefesto_cotizaciones/models/cotizacion.py"'
```

**Commit:** rutas `tests/test_estructura_kit.py odoo/hefesto_cotizaciones/` (todo el addon, que hoy está sin rastrear),
mensaje literal: `feat(addon): modelos, seguridad multiempresa y matriz de acceso fijada por test`

## Tarea 2 — Importador XML-RPC y seed de demostración (Task 12-13 del plan de octubre)

**Pasos**
1. Crear `mappings/__init__.py` (vacío), `mappings/README.md` (uso: variables `ODOO_URL`, `ODOO_DB`, `ODOO_USER`,
   `ODOO_PASSWORD`; la clave nunca por argumento) y `mappings/import_to_odoo.py` con `main(argv, env=None) -> int`
   que hace pasar **todos** los tests de `tests/test_import.py` contra `tests/fake_odoo.py`. `fake_odoo.py` no se modifica.
   En `tests/test_import.py` **solo** se autoriza cambiar las dos aserciones de las líneas 163-164 por
   `assert customer["email"] == "" or customer["email"].endswith("@example.com"), customer["email"]` y
   `assert customer["rut"] == "", customer["rut"]` (el seed de demostración no trae RUT; `test_rut_valido` se conserva),
   y **agregar** al final dos tests:
   - `test_la_segunda_corrida_no_escribe(fake, seed_path)`: corre una vez, hace `fake.writes.clear()`, corre otra vez y
     `assert fake.writes == []`.
   - `test_http_remoto_se_rechaza_sin_conectar(fake, seed_path)`: con `conexion(fake) | {"ODOO_URL": "http://odoo.example.com:8069"}`,
     `code != 0`, `"odoo.example.com" in err` y `fake.requests == 0`.
   En `tests/fake_odoo.py` **solo** se autoriza: `self.writes = []` en `__init__` y
   `self.writes.append((model, list(args[0]), dict(args[1])))` en la rama `write` (`fake_odoo.py:68-71`). Nada más.
   Contrato del importador:
   - Solo stdlib (`xmlrpc.client`, `json`, `argparse`, `os`, `sys`, `re`). Credenciales solo del entorno.
   - `external_id` en el módulo de xmlid `hefesto_cotizaciones_data` (el mismo de `wizards/import_wizard.py:8`) con
     nombre `external_key(kind, id)` (contrato de `test_import.py:151-154`), para que asistente y script no se dupliquen.
   - Valores por modelo: exactamente los de `_upsert_customer`, `_upsert_product`, `_upsert_quote` (líneas y pagos
     incluidos) y `_upsert_task` de `wizards/import_wizard.py:146-246`, con las mismas normalizaciones
     (`_iso_to_datetime` → `"%Y-%m-%d %H:%M:%S"`, `_normalize_unit`, `json.dumps(..., ensure_ascii=False, sort_keys=True)`),
     y `company_id` = la empresa del usuario, leída con `search_read` de `res.users` (`[("id", "=", uid)]`, campo
     `company_id`). Ningún campo que no exista en esos métodos. Un `ir.model.data` cuyo `res_id` ya no existe se trata
     como ausente, y el resumen cuenta solo `res_id` existentes.
   - Métodos XML-RPC permitidos: solo `search`, `search_count`, `search_read` (para leer por id, dominio
     `[("id", "in", ids)]`), `create`, `write` y `unlink`; **nunca `read`** (el falso, `tests/fake_odoo.py:53-74`, no lo
     tiene). `xmlrpc.client.ServerProxy(..., allow_none=True)`. Los Many2one leídos (`[id, nombre]` en Odoo real) se
     normalizan a `id` antes de comparar.
   - En una corrida repetida, compara con los valores actuales y **solo escribe los campos que cambiaron**; si no cambió
     nada, no llama a `write`. Así la segunda corrida no toca cotizaciones `Enviada`/`Aceptada`.
   - Antes del resumen imprime una línea que empieza por `Importación:` (`test_import.py:68`).
   - `rut_valido(rut: str) -> bool` con dígito verificador módulo 11 (acepta puntos y guion, `K` mayúscula o minúscula),
     falso para cadena vacía (`test_import.py:167-170`).
   - Rechaza con salida ≠ 0, mensaje a stderr que contiene `http` y **sin conectar** un `ODOO_URL` con esquema distinto de
     `http`/`https`, o `http` con host distinto de `127.0.0.1`, `localhost` o `::1` (la clave de un usuario de sistema no
     viaja en claro).
   - Las escrituras sobre cotizaciones van con `context={"hefesto_skip_lock": True}`; el usuario de la importación por
     XML-RPC debe ser de `base.group_system` (documentarlo en `mappings/README.md`), único caso en que el contexto vale.
   - La **última línea** de stdout es el resumen de conteos presentes en Odoo (no operaciones), con la forma
     `res.partner=N hefesto.cotizaciones.product=N hefesto.cotizaciones.cotizacion=N hefesto.cotizaciones.linea=N hefesto.cotizaciones.payment=N hefesto.cotizaciones.tarea=N`
     (claves en ese orden, separadas por un espacio), contando solo registros con xmlid del módulo `hefesto_cotizaciones_data`.
   - `if __name__ == "__main__": sys.exit(main(sys.argv[1:]))`; con `env=None`, `main` usa `os.environ`.
2. Crear `mappings/extract.mjs` (Node ≥22, sin dependencias): `node mappings/extract.mjs <salida.json>` escribe
   `{"format": "hefesto-cotizaciones", "state": seed()}` (el mismo sobre de `legacy/tests/domain.test.mjs:8`), con
   `seed()` de `legacy/lib/domain.ts`, importado como lo hace `legacy/tests/domain.test.mjs`. `package.json:7` ya apunta a él.
3. Generar `seed/cotizaciones.state.json` con `node mappings/extract.mjs seed/cotizaciones.state.json` y crear `seed/README.md`
   («seed de demostración, datos ficticios; nunca poner aquí un respaldo real»).
4. `.gitignore`: agregar `seed/*.state.json` y la excepción `!seed/cotizaciones.state.json`.
5. Agregar a `tests/test_estructura_kit.py` el test literal de abajo.

**Test de aceptación (agregar literal a `tests/test_estructura_kit.py`)**

```python
import json
import re


def test_seed_es_de_demostracion_y_sin_datos_reales():
    data = json.loads((ROOT / "seed" / "cotizaciones.state.json").read_text(encoding="utf-8"))
    estado = data.get("state", data)
    assert estado.get("demo") is True or data.get("demo") is True
    for c in estado["customers"]:
        assert c["email"] == "" or re.fullmatch(r"[a-z]+@example\.com", c["email"]), c["email"]
        assert c["phone"] == "" or re.fullmatch(r"\+56 9 5555 05\d\d", c["phone"]), c["phone"]
        assert c.get("rut", "") == ""
```

(Los `import` van arriba del archivo junto a los existentes; la forma `data.get("state", data)` admite el sobre
`{"state": …}` que usa `tests/test_import.py:49`.)

Rojo hoy: `tests/test_import.py` completo (ImportError) y `test_seed_es_de_demostracion_y_sin_datos_reales` (no existe el seed).

**Verificación**

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 2 --rojo '~/bin/carga-segura kit-r4-t2 -- python3 -m pytest -p no:cacheprovider tests/test_import.py'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 2 '~/bin/carga-segura kit-r4-t2 -- python3 -m pytest -p no:cacheprovider tests'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 2 'bash -c "node mappings/extract.mjs /tmp/kit-r4-seed.json && cmp <(python3 -m json.tool --sort-keys /tmp/kit-r4-seed.json | grep -v -E \"\\\"(date|validUntil|sentAt|due)\\\"\") <(python3 -m json.tool --sort-keys seed/cotizaciones.state.json | grep -v -E \"\\\"(date|validUntil|sentAt|due)\\\"\")"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 2 'bash -c "grep -q \"hefesto_cotizaciones_data\" mappings/import_to_odoo.py && grep -q \"__main__\" mappings/import_to_odoo.py"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 2 'bash -c "test \"$(git diff -U0 HEAD -- tests/fake_odoo.py | grep -cE \"^-[^-]\")\" -eq 0 && test \"$(git diff -U0 HEAD -- tests/fake_odoo.py | grep -cE \"^[+][^+]\")\" -le 2 && test \"$(git diff -U0 HEAD -- tests/test_import.py | grep -cE \"^-[^-]\")\" -le 2"'
```

(El tercer comando comprueba que el seed commiteado sale del extractor, salvo las fechas, que dependen del día. Las
líneas `"date"` etc. del JSON indentado están solas en su línea, así que el filtro las quita enteras.)

(El segundo-último comando se corre **antes** del commit de la tarea: mide contra el commit de la Tarea 0.)

**Commit:** rutas `mappings/ seed/ tests/test_estructura_kit.py tests/test_import.py tests/fake_odoo.py .gitignore package.json legacy/`,
mensaje literal: `feat(import): importador XML-RPC idempotente y seed de demostración con datos ficticios`

## Tarea 3 — Vistas en el manifest, asistente, reporte, i18n (Task 9-11 del plan de octubre)

**Pasos**
1. Crear `views/import_wizard_views.xml` (form del `hefesto.cotizaciones.import` con campo binario del JSON y botón de
   importar; acción y menú bajo el menú raíz, visible solo para `group_cotizaciones_manager`).
2. Crear `i18n/es_CL.po`: cabecera con `"Language: es_CL\n"` y `"Content-Type: text/plain; charset=UTF-8\n"`, y al
   menos un `msgid` por cada `UserError(_("…"))` de `models/cotizacion.py` (hoy líneas 107-203) con `msgstr` igual al
   texto (el módulo ya está en español).
3. Declarar en `__manifest__.py` `data`, en este orden: `security/groups.xml`, `security/ir.model.access.csv`,
   `security/rules.xml`, **`views/menus.xml` primero entre las vistas** (define `menu_cotizaciones_root`, que usan
   `cotizacion_views.xml:180` y `payment_views.xml:49`), luego las vistas de modelo, `views/report_cotizacion.xml` y al final
   `views/import_wizard_views.xml`. Si `menus.xml` referencia acciones definidas en otras vistas, mover esos `menuitem`
   hijos al archivo de la vista dueña (en `menus.xml` quedan la raíz y los menús sin acción). Todo id referenciado en un XML debe estar definido en un archivo anterior.
4. Crear `tests/test_reporte_pdf.py` (Review Focus #5), clase que hereda de `CotizacionesCase`:
   - `test_reporte_marca_vigencia_vencida`: `cot = self.make_quote(date=fields.Date.add(self.today, days=-10), valid_until=fields.Date.add(self.today, days=-1))`,
     `self.add_line(cot)`, `cot.write({"state": "Enviada"})` (como superusuario, que es el usuario de los tests);
     `html = self.env["ir.actions.report"]._render_qweb_html("hefesto_cotizaciones.action_report_cotizacion", cot.ids)[0].decode()`;
     `self.assertIn("Vigencia vencida", html)`.
   - `test_reporte_vigente_no_marca_vencida`: igual con `valid_until=fields.Date.add(self.today, days=5)` y sin cambiar
     `date`; `self.assertNotIn("Vigencia vencida", html)`.
   (`is_expired()` en `models/cotizacion.py:276-281` solo es verdadero en `Enviada`; el texto está en
   `views/report_cotizacion.xml:56`.)
4b. Agregar a `tests/test_estructura_kit.py` el test `test_referencias_xml_definidas_antes`: recorre
   `manifest()["data"]` en orden; de cada XML junta los `id` de `record`, `menuitem` y `template`; exige que cada
   `ref=`, `parent=`, `action=`, `groups=` (cada elemento separado por coma), `%(x)d` y `ref('x')` sin punto, o con prefijo
   `hefesto_cotizaciones.`, esté definido en ese archivo antes o en un archivo anterior; ignora `model_*` y los que
   empiezan por `base.`, `mail.` u otro módulo. (Guardia local del orden; la CI con Odoo la confirma.)
5. Crear `tests/test_vistas_cargan.py`:
   `datos = self.env["ir.model.data"].search([("module", "=", "hefesto_cotizaciones"), ("model", "=", "ir.ui.view")])`;
   `vistas = self.env["ir.ui.view"].browse(datos.mapped("res_id")).filtered(lambda v: v.type != "qweb" and v.model and v.mode == "primary")`;
   `self.assertGreaterEqual(len(vistas), 8)`; para cada `v`, `self.env[v.model].get_view(v.id, v.type)` no lanza.
6. Importar ambos en `tests/__init__.py`.

**Tests de aceptación**: `tests/test_estructura_kit.py` completo (ahora `test_archivos_declarados_en_el_manifest_existen`
cubre las 9 vistas e i18n no se declara en `data`), más este test literal agregado al final:

```python
def test_el_manifest_carga_todas_las_vistas():
    data = manifest()["data"]
    vistas = sorted(p.relative_to(ADDON).as_posix() for p in (ADDON / "views").glob("*.xml"))
    assert len(vistas) >= 9, vistas
    for v in vistas:
        assert v in data, v
    assert data.index("views/menus.xml") < min(data.index(v) for v in vistas if v != "views/menus.xml")
    po = (ADDON / "i18n" / "es_CL.po").read_text(encoding="utf-8")
    assert '"Language: es_CL\\n"' in po
    assert "charset=UTF-8" in po
    assert 'msgid "Solo se modifica una cotización en Borrador."' in po
```

Rojo hoy: `test_el_manifest_carga_todas_las_vistas` y `test_review_focus_y_seguridad_existen_y_se_importan`.

**Verificación**

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 3 --rojo '~/bin/carga-segura kit-r4-t3 -- python3 -m pytest -p no:cacheprovider tests/test_estructura_kit.py -k "manifest_carga"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 3 '~/bin/carga-segura kit-r4-t3 -- python3 -m pytest -p no:cacheprovider tests'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 3 'msgfmt --check-format -o /dev/null odoo/hefesto_cotizaciones/i18n/es_CL.po'
```

**Commit:** rutas `odoo/hefesto_cotizaciones/ tests/test_estructura_kit.py`,
mensaje literal: `feat(addon): vistas, asistente de importación, reporte con vigencia y traducción es_CL`

## Tarea 4 — Compose, scripts y CI con Odoo real e integración

**Pasos**
1. `scripts/verify.sh`: aceptar la conexión desde el entorno. Si `ODOO_URL`, `ODOO_DB`, `ODOO_USER` y `ODOO_PASSWORD` ya
   están definidas y no vacías, no leer `compose/.env`; si falta alguna, leer `compose/.env` como hoy. Aceptar el seed como
   primer argumento opcional (por omisión `seed/cotizaciones.state.json`). Salir 1 si alguna corrida sale distinto de 0.
   Además de comparar la última línea de las dos corridas, calcular desde el seed la línea esperada con
   `python3 -c` (mismo formato y orden de claves que el resumen del importador: clientes, catálogo, cotizaciones, suma de
   líneas, suma de pagos, tareas) y exigir que la última línea de la segunda corrida sea **igual** a esa (con el seed de
   demo: `res.partner=3 … cotizacion=3 … linea=3 … tarea=1`). Así dos corridas vacías no dan verde. `set -euo pipefail` se
   mantiene.
2. `.github/workflows/ci.yml`: el job `kit` queda **tal cual**. Reemplazar los jobs `odoo` y `python` sin commitear por
   estos tres, literales:

```yaml
  odoo:
    name: Odoo instala el módulo y pasa sus tests
    runs-on: ubuntu-24.04
    needs: kit
    timeout-minutes: 30
    services:
      db:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: odoo
          POSTGRES_PASSWORD: ci
          POSTGRES_DB: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U odoo"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 20
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - name: Instalar hefesto_cotizaciones con --test-enable
        run: |
          set -o pipefail
          docker run --rm --network host \
            -e HOST=127.0.0.1 -e PORT=5432 -e USER=odoo -e PASSWORD=ci \
            -v "$PWD/odoo:/mnt/extra-addons:ro" odoo:19.0 \
            odoo -d ci_test --db_host 127.0.0.1 --db_port 5432 --db_user odoo --db_password ci \
            --addons-path=/mnt/extra-addons,/usr/lib/python3/dist-packages/odoo/addons \
            -i hefesto_cotizaciones --test-enable --test-tags /hefesto_cotizaciones --stop-after-init --log-level=test 2>&1 | tee odoo.log
          if grep -E " (ERROR|CRITICAL) " odoo.log; then exit 1; fi
          grep -E "0 failed, 0 error\(s\) of [1-9][0-9]* tests" odoo.log
          for m in test_linea_validaciones test_cotizacion_validity_window test_cotizacion_accion_send test_import test_reporte_pdf test_seguridad_acceso; do
            grep -q "odoo.addons.hefesto_cotizaciones.tests.$m" odoo.log || { echo "no corrió $m" >&2; exit 1; }
          done

  integracion:
    name: Importador contra Odoo real (dos corridas sin duplicar)
    runs-on: ubuntu-24.04
    needs: odoo
    timeout-minutes: 30
    services:
      db:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: odoo
          POSTGRES_PASSWORD: ci
          POSTGRES_DB: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U odoo"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 20
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Levantar Odoo con el módulo instalado
        run: |
          docker run -d --name odoo --network host \
            -e HOST=127.0.0.1 -e PORT=5432 -e USER=odoo -e PASSWORD=ci \
            -v "$PWD/odoo:/mnt/extra-addons:ro" odoo:19.0 \
            odoo -d integ --db_host 127.0.0.1 --db_port 5432 --db_user odoo --db_password ci \
            --addons-path=/mnt/extra-addons,/usr/lib/python3/dist-packages/odoo/addons \
            -i hefesto_cotizaciones --http-port 8069
          for _ in $(seq 1 120); do
            curl -fsS -o /dev/null http://127.0.0.1:8069/web/login && break
            sleep 5
          done
          curl -fsS -o /dev/null http://127.0.0.1:8069/web/login
      - name: Dos importaciones con el mismo resumen
        env:
          ODOO_URL: http://127.0.0.1:8069
          ODOO_DB: integ
          ODOO_USER: admin
          ODOO_PASSWORD: admin
        run: bash scripts/verify.sh seed/cotizaciones.state.json
      - name: Log de Odoo si falla
        if: failure()
        run: docker logs odoo 2>&1 | tail -n 200

  python:
    name: Tests sin Odoo (estructura, importador y regresión del ZIP)
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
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
          find scripts mappings -name '*.py' -print0 | xargs -0 -r python3 -m py_compile
      - name: pytest
        run: |
          python3 -m pip install --quiet pytest
          python3 -m pytest -p no:cacheprovider tests
      - name: Regresión del ZIP
        run: node --test legacy/tests/
```

   (`admin`/`admin` es la credencial que Odoo crea en una base nueva efímera del runner; no es un secreto. La base se
   destruye con el runner.)
3. `compose/`, `scripts/init.sh`, `scripts/smoke.sh`, `scripts/render_config.py`: se commitean como están si pasan la
   verificación; `compose/odoo.conf` debe tener `list_db = False`, `proxy_mode = True`, un `dbfilter` y ningún
   `admin_passwd` con valor literal.

**Tests de aceptación** — crear `tests/test_verify_sh.py` (pytest, sin Odoo), con `FakeOdoo` de `tests/fake_odoo.py` y
una copia del seed de demo en `tmp_path`. Cada test corre
`subprocess.run(["bash", "scripts/verify.sh", str(seed_copia)], cwd=ROOT, env=os.environ | ODOO, capture_output=True, text=True, timeout=120)`
con `ODOO = {"ODOO_URL": fake.url, "ODOO_DB": "x", "ODOO_USER": LOGIN, "ODOO_PASSWORD": PASSWORD}` salvo lo indicado:
- `test_verify_usa_el_entorno_y_da_el_resumen_esperado`: copia `scripts/`, `mappings/` y el seed a `tmp_path` (sin
  `compose/.env`) y corre desde allí (`cwd=tmp_path`, `["bash", "scripts/verify.sh", "seed.json"]`); `returncode == 0` y la
  línea esperada (calculada en el test desde el seed, mismo formato del importador) está en `stdout`.
- `test_verify_falla_con_credenciales_malas`: `ODOO_PASSWORD` distinta → `returncode != 0`.
- `test_verify_falla_si_no_hay_odoo`: `ODOO_URL` = `http://127.0.0.1:9` (puerto cerrado) → `returncode != 0`.
Rojo hoy: el primero (verify.sh exige `compose/.env` y no acepta el seed por argumento). El job `integracion` es la
integración real en GitHub.

**Verificación**

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 --rojo '~/bin/carga-segura kit-r4-t4 -- python3 -m pytest -p no:cacheprovider tests/test_verify_sh.py'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 '~/bin/carga-segura kit-r4-t4 -- python3 -m pytest -p no:cacheprovider tests'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 'bash -c "find scripts -name \"*.sh\" -print0 | xargs -0 -r shellcheck -S warning -x && find scripts -name \"*.sh\" -print0 | xargs -0 -r -n1 bash -n"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 'python3 -c "import re,sys; bad=[l for l in open(\"compose/.env.example\") if re.match(r\"[A-Z_]*(PASSWORD|PASSWD|SECRET|TOKEN|KEY)[A-Z_]*=\", l) and l.split(\"=\",1)[1].strip() not in (\"\", \"REEMPLAZAR\")]; print(bad); sys.exit(1 if bad else 0)"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 'bash -c "grep -qE \"^list_db *= *False\" compose/odoo.conf && grep -qE \"^proxy_mode *= *True\" compose/odoo.conf && grep -qE \"^dbfilter *=\" compose/odoo.conf && ! grep -qE \"^admin_passwd *= *[^ ]\" compose/odoo.conf"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 'python3 -c "import yaml,sys; j=yaml.safe_load(open(\".github/workflows/ci.yml\"))[\"jobs\"]; assert {\"kit\",\"odoo\",\"integracion\",\"python\"} == set(j), set(j); assert j[\"integracion\"][\"needs\"] == \"odoo\"; assert j[\"odoo\"][\"services\"][\"db\"][\"ports\"] == [\"5432:5432\"]; print(\"ok\")"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 4 'actionlint .github/workflows/ci.yml'
```

**Commit:** rutas `.github/workflows/ci.yml compose/ scripts/ tests/test_verify_sh.py`,
mensaje literal: `ci(kit): Odoo 19 real instala y prueba el módulo, e integra el importador dos veces sin duplicar`

## Tarea 5 — Documentación y planes fuera del índice

**Pasos**
1. `README.md` y `docs/INSTALACION.md`: al día con lo construido (comandos de `scripts/`, `mappings/`, seed de demo,
   variables de `compose/.env.example`). Conservar la reescritura del 6-dic; solo corregir lo que no coincida.
   Ninguna clave, host interno ni dato real.
2. `.gitignore`: agregar la línea `.superpowers/`.
3. Sacar del índice el plan versionado, **sin `--only`** (con `--only`, git volvería a tomar el archivo del disco):
   1. `git -C <wt> add -- README.md docs/INSTALACION.md .gitignore`
   2. `git -C <wt> rm -r --cached -- .superpowers` (los archivos quedan en disco)
   3. `git -C <wt> diff --cached --name-only` debe mostrar solo `README.md`, `docs/INSTALACION.md`, `.gitignore` y rutas
      bajo `.superpowers/`; si muestra otra, parar y reportar.
   El plan viejo queda en la historia de los 5 commits locales `311a548..64b8e99` (solo `plan.md`, sin secretos ni datos
   de cliente): se acepta así, porque sacarlo exigiría reescribir historia y el merge es `--merge`. El diff de la PR no lo
   contendrá.
   4. `git -C <wt> commit -m "<mensaje literal de abajo>"` (sin pathspec).

**Verificación**

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 5 'bash -c "test -z \"$(git ls-files .superpowers)\" && grep -qx \".superpowers/\" .gitignore"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 5 'bash -c "for f in README.md docs/INSTALACION.md; do grep -q \"scripts/verify.sh\" $f || exit 1; done; ! grep -inE \"(password|passwd|token|secret)[A-Z_]*[[:space:]]*[:=][[:space:]]*[A-Za-z0-9]{6,}\" README.md docs/INSTALACION.md | grep -v REEMPLAZAR"'
```

**Commit:** el del paso 3 (excepción explícita a `--only`), mensaje literal: `docs(kit): instalación y README al día; los planes internos no se versionan`

## Tarea final

```bash
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final '~/bin/carga-segura kit-r4-fin -- python3 -m pytest -p no:cacheprovider tests'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final '~/bin/carga-segura kit-r4-node -- node --test legacy/tests/'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'ruff check mappings tests odoo scripts'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'bash -c "for d in compose odoo mappings seed scripts; do test -n \"$(find $d -type f -print -quit)\" || exit 1; done; test -s docs/SPEC.md && test -s docs/MAPPING.md && test -s docs/INSTALACION.md"'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'red-team-fuzzer .'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'bash -c "git rev-parse --verify -q origin/feature/ci-kit >/dev/null && ! git log origin/feature/ci-kit..HEAD --format=%B | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- . \":!.superpowers\")\""'
```

Los jobs `odoo` e `integracion` corren en GitHub tras el push del arquitecto, que registra
`bash $S/verificar.sh kit-cotizaciones-odoo-r4 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-cotizaciones-odoo'`.

## Fuera de alcance

- Desplegar, crear la isla en Contabo, DNS o certificados. Push, PR o merge (los hace el arquitecto).
- Tocar `docs/superpowers/plans/` o `docs/SPEC.md` (solo lectura), `.githooks`, la skill o los hooks.
- Datos reales de clientes; respaldos reales en `seed/`. Dependencias Python externas en el addon.
- Cambiar el job `kit` de `ci.yml` o la protección de rama.

## Crítica del plan

Ronda 3 (Opus): 9 objeciones y 2 menores, todas aplicadas después de la ronda 3 (sudo del asistente con guardia de
empresa, `_register` con sudo fijo, `DATOS` desde `TestImport._state()`, mapeo de campos del importador igual al
asistente, guardia local de referencias XML, `get_view` por tipo, `msgfmt`, atribución que no pasa en vacío, sin
`--without-demo`). Falta re-sellar (ronda 4).
Ronda 2 (Opus): 16 objeciones, todas aplicadas (Tarea 0, contrato del importador sin `read`, tests de seguridad con
control positivo, orden del manifest, i18n, `test_verify_sh.py`, `ruff.toml`, `.superpowers` fuera del índice; la
historia del plan viejo se acepta explícitamente).
Ronda 1 (Opus): 14 objeciones; 13 aplicadas (ver Diagnóstico 4). La 14b (cadena de revisión) no se aplica: la cadena
`claude` es la decisión vigente de César para esta tanda (10-dic). El ítem 2 se aplica aunque el crítico no revisó el
`entrypoint.sh`: pasar `-e HOST/PORT/USER/PASSWORD` es inocuo si la imagen no los usa.

## Datos de cliente: no

PLAN_LISTO
