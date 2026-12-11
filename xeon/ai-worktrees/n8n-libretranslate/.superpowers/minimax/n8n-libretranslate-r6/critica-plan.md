Revisé el plan contra `compose.yaml`, `ops/Caddyfile` y `docs/API.md`. Las citas del diagnóstico son correctas (`compose.yaml:15,19,21,23,24,26`, `ops/Caddyfile:2,6,7-9,10-12`, `docs/API.md:17,26`). Además, `ops/Caddyfile:21` quita `Authorization` antes de pasar la petición a la app, así que el Basic Auth no llega a LibreTranslate.

Las 8 objeciones de la crítica anterior (`critica-plan.md`) ya están en el plan. Encontré estas otras:

1. **Las ramas solo se comprueban con `includes`, así que pasa un grafo que se salta la validación** (`plan.md:580-584`, con el atajo en `:611-617`).
   - `sale('IF tipo', 0).includes('IF largo')` sigue en verde si `IF tipo` también conecta con `Traducir` en la salida verdadera, o si `IF tipo` falso va a `Respond 400` y también a `Traducir`.
   - El test «el HTTP solo se alcanza pasando por el IF» bloquea los dos IF a la vez. Por eso tampoco detecta un `IF tipo → Traducir` que se salta `IF largo`: un texto de más de 3000 caracteres llegaría a LibreTranslate.
   - Lo mismo pasa con `Traducir`: su salida normal puede ir también a `Respond 502`, o su salida de error también a `Respond 200`.
   - **Corrección:** cambiar `.includes` por `deepEqual` exacto en `traducir.test.mjs`:
     ```js
     assert.deepEqual(sale('IF tipo', 0), ['IF largo']); assert.deepEqual(sale('IF tipo', 1), ['Respond 400']);
     assert.deepEqual(sale('IF largo', 0), ['Traducir']); assert.deepEqual(sale('IF largo', 1), ['Respond 413']);
     assert.deepEqual(sale('Traducir', 0), ['Respond 200']); assert.deepEqual(sale('Traducir', 1), ['Respond 502']);
     for (const n of ['IF tipo','IF largo','Traducir']) assert.equal((w.connections[n]?.main ?? []).length, 2, `${n}: exactamente dos salidas`);
     for (const r of ['Respond 200','Respond 400','Respond 413','Respond 502']) assert.equal(w.connections[r], undefined, `${r}: es terminal`);
     ```

2. **No se prueba la cadena `Webhook → Config → IF tipo`.** El test genérico (`plan.md:386-388`) solo exige que `Config` reciba desde el disparador.
   - Pasa en verde un `Webhook` cuya `main[0]` sea `['Config', 'IF tipo']`.
   - Con `executionOrder: v1`, `IF tipo` correría dos veces. La segunda vez `Traducir` llamaría a LibreTranslate de nuevo: duplica el consumo del límite de 30 por minuto (`compose.yaml:23`) y responde dos veces.
   - **Corrección:** agregar al mismo test:
     ```js
     assert.deepEqual(sale('Webhook', 0), ['Config']); assert.equal((w.connections.Webhook.main ?? []).length, 1);
     assert.deepEqual(sale('Config', 0), ['IF tipo']); assert.equal((w.connections.Config.main ?? []).length, 1);
     ```
     En el paso 2 de la Tarea 2 (`plan.md:656`), escribir explícitamente «`Webhook` → `Config` → `IF tipo`, sin otras conexiones».

3. **La forma del IF 2.2 queda incompleta y a juicio del constructor** (`plan.md:675-676`). Solo fija `conditions.conditions[0]`. Los IF 2.x guardan además `conditions.options` (`caseSensitive`, `leftValue`, `typeValidation`, `version`) y `combinator`. No confirmé qué hace n8n 1.64 si falta `options`.
   - **Corrección:** en la Tarea 2, dar el literal completo:
     `conditions: { options: { caseSensitive: true, leftValue: "", typeValidation: "strict", version: 2 }, conditions: [{ id: "<uuid>", leftValue: "={{ … }}", rightValue: "", operator: { type: "boolean", operation: "true", singleValue: true } }], combinator: "and" }`, más `options: {}` en `parameters`.
   - En el test, cambiar `cond.combinator ?? 'and'` por `assert.equal(cond.combinator, 'and')` y agregar `assert.deepEqual(cond.options, { caseSensitive: true, leftValue: '', typeValidation: 'strict', version: 2 })`.

4. **Quedan instrucciones de la plantilla que contradicen «Nada queda a juicio del constructor»** (`plan.md:680`).
   - `plan.md:806-809` pide confirmar en docs.n8n.io la versión mínima «para cada nodo usado: `Remove Duplicates` en modo incremental, `Filter`, opciones de paginación». Este kit no usa ninguno de esos nodos, y la mínima ya está fijada en `1.64` / `1.64.0`.
   - `plan.md:810` pide «cómo activar el webhook en la app (si aplica)». Aquí no aplica: el webhook es de n8n, no lo emite la app.
   - `plan.md:42-45` («Si `n8n/` ya existe…») no aplica: `n8n/` no existe en la rama.
   - Un ejecutor literal puede hacer trabajo sobrante o abrir `bloqueo.md` por no poder verificarlo.
   - **Corrección:**
     - Reemplazar `plan.md:806-809` por «versión mínima `n8n >= 1.64` con evidencia `n8n-nodes-base@1.64.0` (ya verificada por el arquitecto; no reconfirmar)».
     - Quitar «cómo activar el webhook en la app (si aplica)».
     - En «Estado previo», marcar como no aplicable a este kit el párrafo de `plan.md:42-45`.

5. **No está claro dónde nombrar las credenciales en la Tarea 2** (`plan.md:686` frente a `:694`).
   - El test genérico exige que el README contenga `libretranslate-api` y `libretranslate-webhook` (`plan.md:450`).
   - Pero la Tarea 2 prohíbe escribir `## Credenciales`, porque esa sección es el rojo de la Tarea 3.
   - **Corrección:** indicar en la Tarea 2 que los dos nombres van en una línea de la sección `## Workflows`, por ejemplo «`traducir.json` usa `libretranslate-webhook` (Header Auth) y `libretranslate-api` (Custom Auth)». La Tarea 3 los amplía después en `## Credenciales`.

CRITICA: OBJECIONES
