revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:41:09-03:00 contexto: git archive HEAD 8b0321ca + .superpowers/minimax/i141-fix-emisores-datos/plan.md
---
### Respuestas a las cinco preguntas

1. **¿El diagnóstico y los `archivo:línea` son correctos?**
   Sí. Todas las referencias verificables en el árbol actual coinciden con el código real: [ModeloEloquentEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/ModeloEloquentEmitter.php#L96-L98), [ModeloEloquentEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/ModeloEloquentEmitter.php#L158-L160), [ModeloEloquentEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/ModeloEloquentEmitter.php#L285-L289), [ModeloEloquentEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/ModeloEloquentEmitter.php#L313-L333), [ModeloEloquentEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/ModeloEloquentEmitter.php#L338-L356), [AlcanceDeTenantEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/AlcanceDeTenantEmitter.php#L17-L104), [FilamentResourceEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/FilamentResourceEmitter.php#L245), [Esquema.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/Datos/Esquema.php#L117), [Esquema.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/Datos/Esquema.php#L177-L180), [OrdenTopologico.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/Datos/OrdenTopologico.php#L71-L97), [MigracionPortableEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/MigracionPortableEmitter.php#L39-L41), [MigracionPortableEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/MigracionPortableEmitter.php#L96-L112), [PerteneceATenant.php](file:///home/cesar/.cache/agy1.oLzEha/presets/modulos/comun/src/Tenancy/PerteneceATenant.php#L43-L57), [TenantBuilder.php](file:///home/cesar/.cache/agy1.oLzEha/presets/modulos/comun/src/Tenancy/TenantBuilder.php#L34-L36), [TestModuloEmitter.php](file:///home/cesar/.cache/agy1.oLzEha/generador/Importador/Emisor/TestModuloEmitter.php#L173-L203) y los tests/dorados citados. Todos los bloques «Antes» no marcados como `ESTADO FUTURO` aparecen literales y una sola vez.

2. **¿Los tests de aceptación prueban lo que dicen y fallarían sin el cambio?**
   Sí. Los 6 archivos nuevos de test cubren las regresiones y fallan en rojo antes de editar los emisores (en `DestinoDelMismoTenantTest.php`, incluso con la FK compuesta de dev-da ya fusionada, SQLite lanzaría `QueryException` en lugar de `AuthorizationException`, por lo que el rojo se mantiene). Solo hay una aserción redundante menor en `EdicionConCifradosTest.php` (ver DE FORMA).

3. **¿El código propuesto cierra el hallazgo de seguridad sin abrir otro?**
   Sí:
   - **F06**: `ocultos()` incluye todo campo cifrado, toda credencial y todo `_hash` en `$hidden`; `mutateFormDataBeforeFill()` en `Edit<Entidad>` solo rellena los campos cifrados visibles en el formulario (excluyendo credenciales, hashes, primaria, tenant y estado), tras la autorización de la página de edición.
   - **N1 / F04**: `alCrear()` falla cerrado si `tenantActual()` es `null` aunque el modelo traiga `tenant_id`; `comoTenant()` restaura la pila en `finally`, rechaza tenant vacío y no relaja `apply()` ni `alCrear()`.
   - **F08 (FK y pivotes)**: `exigirDestinosDelTenant()` valida en `creating` y `updating` contra el `tenant_id` de la fila; `PivoteDeTenant` valida en `creating` y `updating` que exista `tenantActual()` y que todo extremo con `AlcanceDeTenant` pertenezca a ese tenant (y falla cerrado si faltan `pivotParent`/`pivotRelated`). La coordinación atómica con `scaffold-rls-pivotes-tenant` evita publicar el pivote sin columna/RLS.

4. **¿Los comandos de verificación son válidos y literales?**
   Sí. Las listas `git diff --name-only` (15, 5, 10 archivos por tarea y 22 distintos en el cierre), los `numstat` de `manifest.json` (`4 4`, `1 1`, `2 2`), el conteo de 3 commits, las comprobaciones de `diff -r`/`cmp` de fixtures y el uso de `~/bin/carga-segura` para Pest, PHPStan y ambos escáneres (`red-team-fuzzer` y `universal-pattern-detector`) son coherentes y ejecutables tal cual.

5. **¿Hay huecos que dejen al constructor cumplir la letra y no la intención?**
   No. Los tests se copian literales, los bloques «Antes» están anclados con regla de bloqueo, los fixtures solo se regeneran con `bin/scaffold import --desde-ir` y se validan byte a byte, y el diff final queda acotado a los 22 archivos exactos.

---

### Objeciones DE FONDO

Ninguna.

---

### Objeciones DE FORMA

1. **Docblock emitido de `comoTenant()` no incluye el aviso de Swoole/corrutinas prometido en el diagnóstico** — [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L148-L150) vs [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L993-L1003): el diagnóstico afirma que el riesgo de la pila estática con corrutinas (Swoole) «Queda dicho en el docblock emitido», pero ni el docblock de `$contexto` (`:953`) ni el de `comoTenant()` (`:993-1003`) lo mencionan.
2. **Docblock emitido de `exigirDestinosDelTenant()` desfasado respecto a la dependencia de dev-da** — [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1616-L1618) vs [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L26-L30): el comentario emitido dice «La FK de la base no lo comprueba (solo mira el id)», pero la Tarea 0 exige que `scaffold-rls-falla-cerrado-fk-tenant` (FK compuestas `{tabla}_{campo}_tenant_foreign`) ya esté fusionado. Convendría redactarlo como defensa en profundidad / validación temprana antes de la base.
3. **Aserción que no ejercita `$hidden` en `EdicionConCifradosTest.php`** — [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L493-L509): en `:509` se comprueba `array_key_exists('tutor_rut_hash', $datosPaciente) === false`, pero `$paciente` se crea con `forceFill(...)` sin `tutor_rut_hash` y sin persistir, por lo que esa clave nunca existió en el modelo (aunque el comportamiento real de `tutor_rut_hash` sí queda probado en [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L408-L412)).
4. **Inconsistencia menor de redacción sobre el estado de `i141-fix-credenciales-r2`** — [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L1963-L1964) dice «plan `i141-fix-credenciales-r2`, ya fusionado», mientras [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L24) y [plan.md](file:///home/cesar/.cache/agy1.oLzEha/.superpowers/minimax/i141-fix-emisores-datos/plan.md#L64-L66) indican que aún está pendiente de fusión y que este plan se re-sella cuando entre.

CRITICA: SOLO FORMA
--- rc=0
