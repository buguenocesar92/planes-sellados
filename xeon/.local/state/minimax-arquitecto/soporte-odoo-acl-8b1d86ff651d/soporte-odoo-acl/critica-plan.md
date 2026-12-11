No encontré objeciones que bloqueen el plan: está bien hecho. Lo comparé con el código real:

**Diagnóstico (es correcto)**
- `odoo/hefesto_soporte/__manifest__.py:12-21` declara 8 archivos de datos. En el repo solo existe `security/.gitkeep`.
- En `__manifest__.py:27-28` hay una asignación `_HS_TECHNICAL_NAME = ...` después del diccionario. Odoo lee el manifiesto entero con `ast.literal_eval`, así que da `SyntaxError`.
- `__manifest__.py:9` dice «KraftDo SpA».
- El manifiesto no tiene `depends`.
- `odoo/hefesto_soporte/__init__.py` está vacío (0 bytes).
- `models/procedure.py:5` es el único `_name`. Los demás modelos son `_inherit` (`project_task.py:5`, `analytic_account.py:5,22`, `res_partner.py:5`).
- `models/__init__.py:1-4` importa los cuatro modelos.

**Tests**
- Conté el rojo a mano con el estado actual y salen 12 tests, 11 fallan y 1 pasa:
  - Pasa solo `test_el_acl_se_carga_primero`, porque el CSV ya está en `data[0]`.
  - `_manifiesto()` usa `ast.parse` sobre el módulo, así que funciona aunque esté la asignación del final. `test_el_manifiesto_se_lee_como_odoo` falla con `SyntaxError` dentro del test, no al recoger los tests.
- Con la Tarea 2 aplicada pasan los 12. El CSV tiene las dos filas con sus grupos, solo 0/1, ids únicos y únicamente `model_hefesto_soporte_procedure`. El autor es «Hefesto». En `data` solo queda el CSV.
- Ningún test pasa aunque el código esté mal:
  - `test_cada_modelo_nuevo…` exige que `hefesto_soporte.procedure` esté en la lista de modelos, así que no pasa con la lista vacía.
  - `test_todos_los_archivos_de_datos_existen` pasaría con `data` vacío, pero `test_el_acl_se_carga_primero` lo impide.
- `mappings/test_import.py` no tiene conflicto de nombres con `tests/test_addon_estatico.py`. No hay `conftest.py`, `pytest.ini`, `pyproject.toml` ni configuración de ruff. Con las reglas por defecto de ruff (E4, E7, E9, F) el archivo de test no da avisos.

**Comandos de verificación**
- `verificar.sh` corre el comando con `bash -c` en la raíz del repo (`verificar.sh:112,175`). `--rojo` sale 0 solo si el comando falló (`:181-185`).
- El comando del rojo (`! … | grep -q "11 failed, 1 passed"`) falla solo con ese resultado exacto. Así, un error al recoger los tests o la falta de pytest no se cuentan como rojo válido.
- En el verde de la Tarea 1, si ruff falla, `rc` toma su código de salida y la verificación falla, que es lo correcto.
- `.superpowers/` está en `.gitignore:12`, así que `git diff --check HEAD` no ve `verificacion.txt`.
- El commit de la Tarea 2 incluye `security/.gitkeep` ya borrado con `git rm`. Funciona porque `commit --only` compara las rutas contra HEAD.
- Las dos rutas de scripts externos existen: `claude-sub-construye.sh` y `copilot2.sh`.

**Seguridad**
- No hay ninguna fila sin grupo, así que el portal no recibe acceso.
- Los agentes solo leen y los gestores tienen permisos completos, que es mínimo privilegio razonable.
- El plan no toca secretos, URLs ni entradas externas.

**Observaciones que no bloquean** (no exigen cambiar nada):
1. `_modelos_nuevos` no detecta `_name` escrito con anotación de tipo (`_name: str = …`). Hoy no pasa en el código. Si un modelo futuro lo usara, quedaría sin ACL y el test no lo notaría. Si se quiere cubrir, se agrega `ast.AnnAssign` a la condición en otro plan.
2. Los modelos son código Python, pero sus campos usan el prefijo `x_` (`procedure.py:11,13` y los demás). No lo verifiqué: no sé si Odoo 19 avisa o rechaza ese prefijo fuera de los campos creados a mano. Conviene que el plan de CI con `odoo -i hefesto_soporte` lo confirme, junto con la deuda que el plan ya anotó.

CRITICA: SIN_OBJECIONES
