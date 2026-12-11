Revisé el plan contra el código real: `ci.yml`, `compose.yaml:24-42` y `verificar.sh`. Encontré dos objeciones.

Lo que comprobé y está bien:
- **Inserción en la CI.** El bloque cabe en `ci.yml:19-21` tal como dice el plan. El test de CI calcula bien la sangría desde `- name:` (`ci.yml:16`), y queda un solo workflow (`.github/workflows/ci.yml`).
- **Cuenta de pruebas.** Salen las 16 que dice el plan.
- **Ruta normalizada.** La normalización deja `/api/websites/{x}/stats`, que coincide con la fila del README.
- **Correo.** La lista blanca de campos acepta `website_id` y `*_count`, y el cuerpo no tiene palabras prohibidas.
- **Resto de verificaciones.** Las `grep` de la Tarea 2 y la Tarea 3 y las de la Tarea final están bien citadas.

1. **La cuarta verificación de la Tarea 2 (`plan.md:755`) falla aunque `ci.yml` esté bien.** `verificar.sh:175` ejecuta el comando con `bash -c "$comando"`. El shell de fuera expande las dos `$(...)` dentro de las comillas dobles, y el contenido de una `$(...)` se analiza como un comando aparte. Así, `printf \"6\t0\t.github/workflows/ci.yml\"` recibe comillas literales, y como `\t` va sin comillas el shell lo reduce a `t`. El printf devuelve `"6t0t.github/workflows/ci.yml"`, que nunca es igual a la salida de `git diff --numstat` (separada por tabulaciones). Además, las comillas vacías `""…""` dejan el valor sin comillas al re-analizarlo, y la comparación sale con código 1 o 2. El constructor se quedaría atascado o tocaría la verificación.
   **Corrección:** cambiar esa línea por esta exacta:
   ```bash
   env -C /home/cesar/ai-worktrees/n8n-umami bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-umami-r6 2 'bash -c "set -- \$(git diff --numstat 67211b9 -- .github/workflows/ci.yml); test \$# -eq 3 && test \"\$1\" = 6 && test \"\$2\" = 0 && test \"\$3\" = .github/workflows/ci.yml"'
   ```
   Así la `$` escapada llega al `bash -c` de dentro, y la comparación se hace campo a campo, sin depender de tabulaciones. Agregar al Diagnóstico que esta línea se probó con `verificar.sh`: hoy el prototipo solo prueba `node --test`.

2. **El test propio (`plan.md:515-534`) no detecta cambios en el disparador, la zona horaria, el `Aggregate` ni el correo.** Con cualquiera de estas mutaciones las 16 pruebas siguen en verde:
   - `expression: "0 8 * * *"`: un correo diario con la misma semana.
   - `timezone: "Europe/Madrid"`: cumple la expresión regular de `plan.md:259`.
   - `Juntar` sin `bounces_count`: falla solo al ejecutarse.
   - En `Correo.text`, el rebote dividido por `visitors_count` o un campo cambiado (`visits_count` por `pageviews_count`).

   Como el constructor copia literales sin criterio propio, el único control es el test.
   **Corrección:** agregar al final de `test('resumen-semanal: …')` estas aserciones:
   ```js
   const wf = leer('resumen-semanal.json');
   assert.equal(wf.settings.timezone, 'America/Santiago');
   const disp = wf.nodes.find((x) => x.name === 'Lunes 08:00');
   assert.deepEqual(disp.parameters.rule.interval, [{ field: 'cronExpression', expression: '0 8 * * 1' }]);
   const cfgSitios = wf.nodes.find((x) => x.name === 'Config').parameters.assignments.assignments.find((a) => a.name === 'sitios');
   assert.equal(cfgSitios.type, 'array');
   const j = wf.nodes.find((x) => x.name === 'Juntar');
   assert.deepEqual(j.parameters.fieldsToAggregate.fieldToAggregate.map((f) => f.fieldToAggregate),
     ['website_id', 'pageviews_count', 'visitors_count', 'visits_count', 'bounces_count']);
   const c = wf.nodes.find((x) => x.name === 'Correo');
   assert.equal(c.parameters.emailFormat, 'text');
   assert.equal(c.parameters.text, "=Resumen de Umami de lunes a domingo de la semana anterior (zona America/Santiago).\nSitios (id): {{ $json.website_id.join(', ') }}\nPáginas vistas: {{ $json.pageviews_count.reduce((a, b) => a + b, 0) }}\nVisitantes (suma de los sitios): {{ $json.visitors_count.reduce((a, b) => a + b, 0) }}\nVisitas: {{ $json.visits_count.reduce((a, b) => a + b, 0) }}\nRebote: {{ $json.visits_count.reduce((a, b) => a + b, 0) > 0 ? Math.round(100 * $json.bounces_count.reduce((a, b) => a + b, 0) / $json.visits_count.reduce((a, b) => a + b, 0)) : 0 }} %\nPanel: {{ $('Config').first().json.base_url }}");
   ```
   El conteo de pruebas sigue en 16. También hay que actualizar el párrafo «Prototipo comprobado» (`plan.md:62-65`) con estas mutaciones nuevas. De paso, corregir allí «cuatro mutaciones», porque la lista enumera cinco.

CRITICA: OBJECIONES
