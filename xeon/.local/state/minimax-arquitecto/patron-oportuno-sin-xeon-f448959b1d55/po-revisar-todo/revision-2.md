Revisión de la implementación de MiniMax para la tarea `po-revisar-todo` contra el plan sellado (`plan.md`, ronda 3):

### Hallazgos de la revisión

1. **[tests/test_revision_base.py:205](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/tests/test_revision_base.py#L205)**  
   *Qué está mal:* Faltan 17 funciones de tests de aceptación especificadas en el plan sellado ([plan.md:396-803](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L396-L803)). MiniMax implementó únicamente 18 de los 35 tests requeridos para la Tarea 3. Los tests omitidos son:
   - `test_ref_inyectada_no_escribe_archivos` (plan.md:428-434)
   - `test_cambios_preparados_tambien_cuentan` (plan.md:482-487)
   - `test_base_contra_commit_anterior` (plan.md:505-514)
   - `test_filtro_clean_hostil_no_se_ejecuta` (plan.md:542-555)
   - `test_git_del_producto_no_hereda_el_entorno` (plan.md:567-574)
   - `test_no_usa_subprocess_directo` (plan.md:576-583)
   - `test_timeout_de_git_dentro_del_plazo_es_error` (plan.md:629-640)
   - `test_timeout_por_plazo_global_trunca` (plan.md:642-651)
   - `test_presupuesto_cero_no_llama_a_git` (plan.md:653-663)
   - `test_presupuesto_invalido_en_base` (plan.md:665-670)
   - `test_rev_parse_con_salida_basura` (plan.md:672-677)
   - `test_ls_files_con_rutas_que_escapan_se_descartan` (plan.md:679-686)
   - `test_ls_tree_malformado_se_ignora` (plan.md:688-693)
   - `test_nombres_hostiles_en_base` (plan.md:704-714)
   - `test_symlink_rastreado_redirigido_sale_omitido` (plan.md:754-762)
   - `test_oid_de_symlink_usa_bytes_de_readlink` (plan.md:764-773)
   - `test_git_solo_por_correr_git` (plan.md:775-803)  
   *Corrección exacta esperada:* Incorporar a [tests/test_revision_base.py](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/tests/test_revision_base.py) las 17 funciones de test completas tal y como figuran en el bloque de código de la Tarea 3 del plan sellado ([plan.md:428-803](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L428-L803)).

2. **[tests/test_cli_revisar_arbol.py:163](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/tests/test_cli_revisar_arbol.py#L163)**  
   *Qué está mal:* Faltan 2 funciones de tests de aceptación especificadas en el plan sellado ([plan.md:820-1013](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L820-L1013)). MiniMax implementó 14 de los 16 tests de la Tarea 4. Los tests omitidos son:
   - `test_arbol_sanea_simbolo_en_json_y_texto` (plan.md:984-991)
   - `test_presupuesto_nan_o_infinito_por_cli` (plan.md:993-1000)  
   *Corrección exacta esperada:* Incorporar a [tests/test_cli_revisar_arbol.py](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/tests/test_cli_revisar_arbol.py) las dos funciones de test faltantes tal como están especificadas en [plan.md:984-1000](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L984-L1000).

3. **[.superpowers/minimax/po-revisar-todo/verificacion.txt:1504](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/.superpowers/minimax/po-revisar-todo/verificacion.txt#L1504)**  
   *Qué está mal:* El total de tests ejecutados en la verificación final reporta `494 passed in 22.03s`, cuando el plan especifica textualmente ([plan.md:1017](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L1017)): *"Contra el prototipo del arquitecto pasa la suite completa: 520 tests (los 410 de 3d92d22 más 110 nuevos)"*. La diferencia de 26 ejecuciones corresponde a los 19 tests omitidos en los ítems 1 y 2.  
   *Corrección exacta esperada:* Una vez añadidos los tests faltantes, correr `.venv/bin/pytest -q` comprobando que pasen los 520 tests y reflejar la salida en `verificacion.txt`.

4. **[src/patron_oportuno/revision.py:540](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/src/patron_oportuno/revision.py#L540)**  
   *Qué está mal:* En `revisar_base`, al atrapar `_SinTiempo`, se ejecuta:
   ```python
   except _SinTiempo:
       return _informe("base", None, archivos, True, max(0, len(archivos)))
   ```
   Esto viola dos especificaciones del plan:
   - Decisión 8 y [plan.md:392](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L392): *"Informe `modo="base"`, `base=oid` (o `None` si se truncó antes de resolverlo)"*. Poner `base=None` fijo borra el OID ya resuelto si el timeout ocurre durante el procesamiento de candidatos.
   - Decisión 8: *"faltantes = candidatos no examinados; 0 si aún no se listaban"*. `max(0, len(archivos))` cuenta los archivos ya procesados en vez de los candidatos que quedaron sin examinar (`len(candidatos) - indice`).  
   *Corrección exacta esperada:* Inicializar `oid = None`, `candidatos = []` e `indice = 0` antes del `try` en `revisar_base`, y en el manejador `except _SinTiempo:` calcular:
   ```python
   faltantes = len(candidatos) - indice if candidatos else 0
   return _informe("base", oid, archivos, True, faltantes)
   ```

5. **[src/patron_oportuno/revision.py:507-516](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/src/patron_oportuno/revision.py#L507-L516)**  
   *Qué está mal:* En el bucle de candidatos de `revisar_base`:
   ```python
   if estado.st_size > MAX_BYTES:
       archivos.append({"ruta": rel, "veredictos": [], "omitido": "tamano"})
       continue
   if motivo:
       archivos.append({"ruta": rel, "veredictos": [], "omitido": motivo})
       continue
   lectura = leer_crudo(ruta_actual, raiz_real, max_bytes=MAX_BYTES)
   if not lectura.ok:
       archivos.append({"ruta": rel, "veredictos": [], "omitido": lectura.motivo})
       continue
   if oid_base and oid_blob(lectura.contenido, len(oid_base)) == oid_base:
       continue
   ```
   Se evalúa `if motivo:` (`motivo == "nombre_invalido"`) antes de `leer_crudo` y antes de descartar el candidato por igualdad con `oid_base`.
   La Decisión 7 ([plan.md:33](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L33)) estipula el orden exacto:
   1. `lstat`; inexistente u otro tipo → se descarta;
   2. symlink → destino = `readlink` y compara `oid_blob` con REF;
   3. regular con `st_size > MAX_BYTES` → `omitido: "tamano"` sin leerlo;
   4. `seguro.leer_crudo` y cálculo de oid sobre los bytes: igual a REF → se descarta;
   5. nombre inválido → `omitido: "nombre_invalido"` con `ruta_visible`;
   6. `es_minificado` → `omitido: "minificado"`;
   7. si no, se mide.  
   Con el orden actual, un archivo con caracteres no seguros que ya existía en REF y no fue modificado saldría erróneamente en el informe como omitido por `nombre_invalido` en vez de descartarse por no haber cambiado.  
   *Corrección exacta esperada:* Mover la guarda `if motivo:` para que se evalúe después de `if oid_base and oid_blob(lectura.contenido, len(oid_base)) == oid_base: continue`:
   ```python
   if estado.st_size > MAX_BYTES:
       archivos.append({"ruta": rel, "veredictos": [], "omitido": "tamano"})
       continue
   lectura = leer_crudo(ruta_actual, raiz_real, max_bytes=MAX_BYTES)
   if not lectura.ok:
       archivos.append({"ruta": rel, "veredictos": [], "omitido": lectura.motivo})
       continue
   if oid_base and oid_blob(lectura.contenido, len(oid_base)) == oid_base:
       continue
   if motivo:
       archivos.append({"ruta": rel, "veredictos": [], "omitido": motivo})
       continue
   if es_minificado(lectura.contenido):
       archivos.append({"ruta": rel, "veredictos": [], "omitido": "minificado"})
       continue
   ```

6. **[src/patron_oportuno/revision.py:291-310](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/src/patron_oportuno/revision.py#L291-L310) y [src/patron_oportuno/revision.py:417-447](file:///home/cesar/.local/share/ai-worktrees/po-revisar-todo/src/patron_oportuno/revision.py#L417-L447)**  
   *Qué está mal:* La Decisión 10 ([plan.md:39](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L39)) y la especificación de Tarea 3 ([plan.md:383, 392](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L383)) establecen que las operaciones git de línea base e info del repositorio reutilizan `flanco.info_git` y `flanco.linea_base` gestionando sus tuplas `(info, evento)` y `(base, evento)`:
   - `info is None and evento == "git_timeout"` → truncar si el plazo venció, si no `ErrorUso("git_timeout")`; `info is None` con otro evento → `ErrorUso("sin_git")`.
   - `base, evento = linea_base(...)`: `evento == "git_timeout"` con plazo vencido → cortar antes de agregar el archivo (cuenta en `faltantes`); en otro caso usar `base`.  
   En su lugar, MiniMax reescribió `_info_git` y `_linea_base` como funciones privadas en `revision.py`, duplicando lógica y omitiendo el manejo de eventos de timeout que exige la Decisión 10.  
   *Corrección exacta esperada:* Utilizar `flanco.info_git` y `flanco.linea_base` en `revisar_base` manejando los eventos de retorno según la Decisión 10 y [plan.md:392](file:///home/cesar/.local/state/minimax-arquitecto/po-revisar-todo-c561bec65e71/po-revisar-todo/plan.md#L392).

VEREDICTO: CAMBIOS
