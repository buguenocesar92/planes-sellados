## Crítica del plan r4 de `kit-cotizaciones-odoo`

Comparé el plan con el código real. Lo demás calza: la matriz ACL coincide con `ir.model.access.csv`, `rules.xml` tiene las 7 reglas, `company_id` ya existe en los modelos y el xmlid del reporte existe. Quedan 9 objeciones; la 1 es un problema de seguridad que introduce el propio plan.

1. **El `.sudo()` del asistente abre escritura entre empresas (Tarea 1, paso 4).** Los xmlid `hefesto_cotizaciones_data.quote_<id>` son globales, sin empresa (`import_wizard.py:8,124`). Hoy, un manager de la empresa A que importa un respaldo con `quote_1001` ya importado por la empresa B se topa con la `ir.rule` de `rules.xml:14-18`, que lo bloquea. Con `record.sudo().with_context(...).write(values)` la regla deja de aplicar y el manager pisa la cotización, las líneas y los pagos de B; además, `(record.line_ids - seen_lines).unlink()` (`import_wizard.py:221,232`) los borra.
   **Corrección:** en `_upsert`, antes de escribir un registro encontrado que tenga campo `company_id`, si `record.company_id and record.company_id.id != self.env.company.id`, lanzar `UserError(_("El registro %s pertenece a otra empresa.") % key)`. Agregar a `test_seguridad_acceso.py` un `test_manager_no_pisa_otra_empresa_al_importar`: importar `quote_1003` como superusuario en la empresa B y luego como manager de la empresa principal. Debe lanzar `UserError`, o dejar la cotización omitida en `report`, porque `import_wizard.py:116-119` captura el error por cotización. En ambos casos el título de la cotización de B no cambia.

2. **El `sudo()` de `_register` está escrito como condicional, pero es obligatorio (Tarea 1, paso 5).** El ACL base de `ir.model.data` da a los usuarios internos solo lectura; crear exige `base.group_system`. Un manager no-system siempre falla en `import_wizard.py:127`. El constructor no tiene Odoo, así que no puede evaluar el «si falla…» y la falla aparecería recién en la CI.
   **Corrección:** el paso pasa a decir: «`_register` usa siempre `self.env["ir.model.data"].sudo().create(...)`».

3. **`DATOS` de `test_manager_importa_con_el_asistente` está descrito de forma ambigua y le falta `schemaVersion`.** `_validate_payload` exige `version == 1` (`import_wizard.py:79-83`). La descripción del plan no lo incluye, así que el test fallaría con «schemaVersion debe ser 1.».
   **Corrección:** usar como `DATOS` una copia de `TestImport._state()` (`odoo/hefesto_cotizaciones/tests/test_import.py:14-39`), con `quote["id"] = "1003"`, `status = "Borrador"`, sin `sentAt` ni `sentReference`, y la tarea apuntando a `"1003"`. Puede ir copiada en literal o importada desde ese módulo.

4. **El importador XML-RPC no tiene mapeo de campos (Tarea 2).** El falso acepta cualquier clave (`fake_odoo.py:61-69`), así que todos los tests pasan aunque se inventen campos. Contra Odoo real fallaría, por ejemplo, `contact` en `res.partner`. También fallaría `sent_at` en ISO `…T…Z`: `fields.Datetime` no lo acepta y además rompe la comparación de «solo los campos que cambiaron».
   **Corrección:** agregar al contrato: «los `values` por modelo son exactamente los de `_upsert_customer`, `_upsert_product`, `_upsert_quote` (líneas y pagos incluidos) y `_upsert_task` (`import_wizard.py:146-246`), con las mismas normalizaciones `_iso_to_datetime`, `_normalize_unit` y `json.dumps(..., ensure_ascii=False, sort_keys=True)`, y con el `company_id` de la empresa del usuario leído por `search_read` de `res.users`». Agregar además: «un `ir.model.data` cuyo `res_id` ya no existe se trata como ausente, y el resumen cuenta solo `res_id` existentes».

5. **No hay ninguna guardia local del orden de referencias XML (Tarea 3, paso 3).** «Todo id referenciado debe estar definido en un archivo anterior» solo se comprueba en la CI con Odoo. Por ejemplo, `menus.xml:3-49` define vista, acción y menú en un solo archivo.
   **Corrección:** agregar a `tests/test_estructura_kit.py` un test literal que:
   - recorra `manifest()["data"]` en orden;
   - junte los `id` de `record`, `menuitem` y `template`;
   - exija que cada `ref=`, `parent=`, `action=`, `%(x)d` y `ref('x')` sin punto, o con prefijo `hefesto_cotizaciones.`, esté definido antes. Se ignoran los `model_*`, que Odoo genera desde los modelos.

6. **`get_view` en `test_vistas_cargan.py` (Tarea 3, paso 5).** `get_view(v.id)` usa por defecto `view_type="form"`, aunque la vista sea list o search, y las vistas de extensión no son raíz.
   **Corrección:** filtrar `v.type != "qweb" and v.model and v.mode == "primary"` y llamar `self.env[v.model].get_view(v.id, v.type)`.

7. **Faltan prerrequisitos de herramientas («Reglas para el constructor»).** La Tarea 3 usa `msgfmt` y no está en la lista de chequeo; si falta, el paso queda en rojo sin aviso previo.
   **Corrección:** `command -v actionlint shellcheck ruff node msgfmt && python3 -c "import yaml"`.

8. **La verificación de atribución de la Tarea final puede pasar en vacío.** Si `origin/feature/ci-kit` no existe o no está traído, `git log` falla, `grep` no recibe entrada y el `!` lo convierte en éxito.
   **Corrección:** `bash -c "git rev-parse --verify -q origin/feature/ci-kit >/dev/null && ! git log origin/feature/ci-kit..HEAD --format=%B | grep -iE \"…\""`.

9. **`--without-demo=all` no está verificado para Odoo 19 (job `integracion`).** En la serie 18.x/19 Odoo cambió el manejo de los datos de demostración, con la opción `--with-demo` y demo apagado por defecto. Si la opción vieja ya no existe, Odoo no arranca y el job falla por el flag y no por el importador.
   **Corrección:** quitar el flag, ya que en una base nueva no influye en `verify.sh` porque solo cuenta xmlid de `hefesto_cotizaciones_data`. La alternativa es que el arquitecto lo confirme con `odoo --help` de `odoo:19.0` antes de sellar.

**Menores (pueden ir en la misma ronda):**
- **Tarea 2:** en `test_http_remoto_se_rechaza_sin_conectar`, `"http" in err` se cumple con casi cualquier mensaje. Conviene exigir además `"odoo.example.com" in err` o un texto fijo como `"solo https"`.
- **Tarea 4:** `test_verify_usa_el_entorno…` dice que pasar prueba que verify.sh no lee `compose/.env` porque el archivo no existe. Eso es falso en una máquina que sí lo tenga. Mejor ejecutar `verify.sh` desde una copia en `tmp_path` (`scripts/`, `mappings/` y el seed) sin `compose/.env`.

CRITICA: OBJECIONES
