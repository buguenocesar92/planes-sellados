Contrasté el plan r6 con `n8n/workflows/*.json`, `n8n/README.md`, `n8n/kit.json` y `.github/workflows/ci.yml`. Lo central está bien:

- **Rojo de la Tarea 1:** el test falla de verdad. `campana-terminada.json:188` usa el modo fecha, `:205-207` lee `$json.name`, falta `saveDataErrorExecution` y no hay `consentimiento_version`.
- **Verde:** se alcanza con los literales de la Tarea 2. Comprobé contra el test literal la lista blanca del correo (`ids`, `sent_count`), las subcadenas del IF de validación, la fila `aggregate | 1` y el chequeo de `.github/workflows/ci.yml:14-18`.
- **Guarda SQL:** sigue en pie. La regex excluye comillas y la búsqueda solo se alcanza por la rama verdadera del IF.

Quedan tres objeciones concretas:

1. **Instrucción contradictoria sobre las líneas de retención del README.** El plan pide dos veces las mismas líneas:
   - En la línea 636-637 manda «Escribir literalmente las dos líneas `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`» como un punto aparte.
   - En la línea 644-649 el punto de retención ya las trae en línea y termina con «(incluye las dos líneas literales del punto siguiente)». Ese «punto siguiente» no existe; el punto de las líneas está *antes*.

   Un implementador literal puede duplicarlas o buscar un punto que no está.
   **Corrección:** borrar el punto de las líneas 636-637 y la frase «(incluye las dos líneas literales del punto siguiente)». Dejar solo el reemplazo del punto actual `README.md:104-106` con el texto ya redactado, que contiene `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`.

2. **El test de `alta-suscriptor` pasaría con la condición de «Ya existe» invertida o vaciada.** Hoy `alta-suscriptor.json:134` tiene `={{ $json.data.total > 0 }}`. El test solo mira el cableado: `sig(yaExiste, 0)` incluye `Responder 200`, y desde `sig(yaExiste, 1)` se alcanza `Responder 200`.

   Si la condición pasa a ser `$json.data.total >= 0` o `true`, nunca se crea nadie y el webhook sigue respondiendo 200 a todo. Por el diseño sin oráculo de correos, es un fallo silencioso de cara al emisor.

   **Corrección:** agregar al test `alta-suscriptor.json: consentimiento verificable…`, después de `const [yaExiste] = sig(buscar);`:
   ```js
   assert.equal(String(porNombre(yaExiste).parameters?.conditions?.conditions?.[0]?.leftValue ?? '').replace(/\s+/g, ''), '={{$json.data.total>0}}', '«Ya existe» compara data.total > 0');
   assert.deepEqual(sig(yaExiste, 1), [post.name], 'la rama falsa de «Ya existe» va directo al POST');
   assert.ok(!alcanzables(w, sig(yaExiste, 0)).has(post.name), 'la rama «ya existe» no llega al POST');
   ```
   Hay que moverlas debajo de la definición de `post`, o subir `const post = …` antes de usarlo.

3. **La regla «al menos N» no se cumple en el correo, y el plan no lo dice.** Las Reglas del carril (líneas 116-118) exigen que «un conteo o resumen que pueda llegar al tope dice "al menos N" y enlaza al panel (comparar la cantidad de páginas leídas con `maxRequests`)».

   En cambio, el asunto literal de la Tarea 2 punto 7 es `Campañas terminadas (… h): {{ $json.ids.length }}`, y el cuerpo solo agrega «(máx. 500 por resumen)». Con 500 campañas en la ventana, el asunto dice «500», no «al menos 500». Un implementador sin criterio queda frente a una contradicción entre regla y literal. La línea 653 dice que «mandan las reglas», así que podría tocar el literal y romper la asunción de la ronda 4.

   **Corrección:** elegir una de dos.
   - (a) Agregar en la Tarea 2 punto 7: «Excepción explícita a la regla "al menos N": en este kit basta "(máx. 500 por resumen)" en el cuerpo y la frase del README; no se compara la cantidad de páginas».
   - (b) Usar como asunto `=Campañas terminadas ({{ $('Config').first().json.ventana_horas }} h): {{ $json.ids.length >= 500 ? 'al menos ' : '' }}{{ $json.ids.length }}` y afirmar en el test de `campana-terminada` que el `subject` contiene `al menos`.

   Esto pasa la lista blanca del test.

CRITICA: OBJECIONES
