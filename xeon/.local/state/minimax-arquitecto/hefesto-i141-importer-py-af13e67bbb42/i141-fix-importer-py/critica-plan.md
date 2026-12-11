Revisé el plan contra el código de develop `0b4644e4`. Los once bloques «antes» aparecen literales y una sola vez: `ir_validation.py:20`, `summary.py:13` y `:16-17`, `synthesizer.py:12-13`, `:141-145` y `:428-430`, `openapi.py:229-230`, `scanner.py:101` y `security_tagger.py:197-198`.

Hay cosas que se sostienen y no necesitan cambio:
- **422 sin tocar la API:** `api.py:110-114` ya devuelve 422 ante un `PipelineError` que no sea `llm_*`.
- **Respuesta sin valores del enum:** `_error` (`api.py:44-47`) solo pone el código y el mensaje.
- **Tope exacto de 100.000:** el esquema del resumen no tiene `uniqueItems`, así que `["a"] * 101` llega al presupuesto y no se rechaza antes. El esquema del IR no tiene `maxItems` en `fields`, así que las 1000 columnas validan.
- **Defaults fuera del LLM:** `llm_view` no le manda defaults al modelo (`overlay.py:116-146`).

Objeciones:

1. **La comprobación de «exactamente tres commits» no comprueba nada** (plan:844 y 854). Con historia lineal, `git rev-list --count HEAD~3..HEAD` siempre da 3. Un commit de más debajo de los tres de la tarea pasa igual, y el `git diff HEAD~3 HEAD` de plan:845 tampoco lo ve.
   - **Corrección:** cambiar ese tramo por `test "$(git rev-list --count 0b4644e4..HEAD)" = 3 && test "$(git rev-parse HEAD~3)" = "$(git rev-parse 0b4644e4)"`.
   - En plan:845, usar `git diff --name-only 0b4644e4 HEAD` en lugar de `HEAD~3 HEAD`.

2. **Nadie prueba que `tag_ir` sea idempotente, aunque es criterio de aceptación** (plan:831). El overlay vuelve a correr `tag_ir` sobre un IR ya etiquetado (`overlay.py:254`), así que es el caso real.
   - **Corrección:** agregar al final de `test_tag_ir_quita_el_default_de_un_campo_clasificado_por_nombre`:
     ```python
     otra_vez, avisos2 = tag_ir(etiquetado)
     assert otra_vez == etiquetado
     assert not [a for a in avisos2 if "se quitó el default" in a]
     ```
   - Ajustar el conteo de rojos de plan:777 si cambia.

3. **O1 sigue perdiendo `x-nullable` cuando va con un compositor.** El plan dice que acumula la bandera «en cada eslabón de la cadena». Pero el eslabón de compositor, `openapi.py:242`, solo lee `nullable`. El patrón de Swagger 2 `{"allOf": [{"$ref": REF + "Estado"}], "x-nullable": true}` sigue saliendo NOT NULL, y esa es justo la variante del hallazgo.
   - **Corrección:** en la Tarea 2, agregar un B3 con este «antes» y este «después»:
     ```python
     # antes
                 nullable = nullable or schema.get("nullable") is True
     # después
                 nullable = (
                     nullable or schema.get("nullable") is True or schema.get("x-nullable") is True
                 )
     ```
   - Agregar este test, parametrizado con `bandera` en `["nullable", "x-nullable"]`:
     ```python
     "estado": {"allOf": [{"$ref": REF + "Estado"}], bandera: True}
     ```
     Con `"estado"` en `required`, debe dar `columnas["estado"]["nullable"] is True`.
   - Actualizar la cuenta de rojos de plan:560: el caso `nullable` pasa hoy y queda como caracterización.

4. **Nada verifica que los commits no lleven atribución a la IA.** El constructor es Sonnet, una sesión Claude Code que suele agregar el trailer `Co-Authored-By`. El CLAUDE.md global lo prohíbe, y la verificación final solo compara asuntos.
   - **Corrección:** agregar a la verificación final:
     ```bash
     bash "$S/verificar.sh" i141-fix-importer-py final '! git log --format=%B 0b4644e4..HEAD | grep -iE "co-authored-by|generated with"'
     ```
   - Agregar a «Prohibiciones del constructor»: «ningún trailer ni mención a la IA en los mensajes de commit».

5. **La exigencia de árbol limpio del Paso 0 no aplica a los commits** (plan:144). `git status --porcelain --untracked-files=no` revisa el árbol de trabajo, pero no impide que el constructor haga un commit fuera de sus tareas. La objeción 1 lo cubre al final, pero conviene cortarlo antes.
   - **Corrección:** en el Paso 0, exigir además `test "$(git rev-parse HEAD)" = "$(git rev-parse 0b4644e4)"`. El plan ya afirma que la rama está en esa base. Si no se cumple, `bloqueo.md` y PARA.

No pude comprobar dos cosas sin una shell:
- No grepeé `MAX_ENUM_VALUES_TOTAL` en todo el repo. Un `from hefesto_data.importer.summary import MAX_ENUM_VALUES_TOTAL` seguiría funcionando igual, porque B2 lo reimporta en `summary.py`.
- No revisé si algún dorado de `tests/importer/esperados` trae un default en un campo clasificado fuera de `public`/`internal`. El plan dice haberlo medido, y si no fuera así lo detectan los verdes de `tests/importer` completo.

CRITICA: OBJECIONES
