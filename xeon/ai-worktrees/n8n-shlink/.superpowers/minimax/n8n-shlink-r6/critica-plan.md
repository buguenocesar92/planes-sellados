Terminé de revisar el plan completo. Contrasté sus citas con `compose.yaml`, `Dockerfile` y `docs/oferta-y-odoo.md`, y revisé los tests literales línea por línea. Encontré 8 objeciones.

## Objeciones

1. **Falta el escaneo de seguridad obligatorio en la Tarea 4.** El cierre local (plan.md:788-795) solo corre el test, revisa atribución y autores y verifica que el árbol esté limpio. El flujo único exige `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; una salida 1 es un hallazgo alto. Esto pesa más porque `crear-enlace` es un endpoint público que crea redirecciones.
   **Corrección:** agregar a la Tarea 4
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'red-team-fuzzer .'` y
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-shlink-r6 final 'universal-pattern-detector --with-semgrep .'`.

2. **No se sabe dónde vive el script generador.** C1 (plan.md:946-947) obliga a generar los JSON con un script `node`, pero no dice dónde va ni si se commitea. «Reglas del carril» (plan.md:62) limita `n8n/` a `kit.json`, `README.md`, `workflows/*.json` y `test/`. Si el constructor lo deja sin commitear dentro de `n8n/`, falla la Tarea 4 (`git status --porcelain -- n8n .github`, plan.md:794). Si lo commitea, rompe la regla de contenido.
   **Corrección:** fijar la ruta `/home/cesar/.local/state/minimax-arquitecto/n8n-shlink-da8947faf009/n8n-shlink-r6/generar.mjs`, fuera del repo y sin commit. El script debe copiar R1 con el mismo `String.raw` del test, nunca reescribirlo.

3. **La lista de lo que exige el README en la Tarea 2 está incompleta.** plan.md:748-754 enumera solo lo genérico, pero el test `README del kit` (plan.md:684-701) corre entero en la Tarea 2 y exige frases concretas. Un implementador literal dejará el test en rojo y no sabrá por qué.
   **Corrección:** listar en la Tarea 2 cada regex de plan.md:686-700 con su frase sugerida:
   - `AUTO_RESOLVE_TITLES=false`;
   - «un slug ocupado … responde 502»;
   - `errorWorkflow`;
   - `punycode`;
   - `n8n >= 2.41` y `n8n-nodes-base@2.41.4`;
   - «solo ve los enlaces que esa clave creó»;
   - «puede escribir»;
   - «Con `dominios_permitidos` vacío, toda solicitud responde 400»;
   - `shlink-crear-enlace`;
   - «`shlink-crear-api` … `AUTHORED_SHORT_URLS`» en la misma línea;
   - «32 bytes»;
   - «limitar la tasa».

4. **Un criterio de aceptación no tiene test: el enlace al panel.** El objetivo dice «correo con el conteo y enlace al panel» (plan.md:167, 821-822). El test de `enlaces-por-vencer` (plan.md:655-681) solo exige `ids.length` y que no aparezcan los códigos. Un correo sin `panel_url`, o sin asunto, pasa igual.
   **Corrección:** agregar
   `assert.match(JSON.stringify(avisos[0].parameters), /\$\('Config'\)\.first\(\)\.json\.panel_url/)`
   y un `subject` fijo no vacío. También fijar `options.appendAttribution: false` en `emailSend` 2.1; si no, el correo agrega el pie «sent automatically with n8n».

5. **Tarea 2: falta indicar el `name` de cada workflow.** El test genérico exige que `w.name` empiece por el nombre del archivo (plan.md:246). La Tarea 2 (plan.md:726-731) no lo dice.
   **Corrección:** fijar `name: "crear-enlace (Shlink)"` y `name: "enlaces-por-vencer (Shlink)"`.

6. **El test valida R1 en Node, no en n8n.** El test (plan.md:542-549) evalúa R1 con `new Function` en Node. Eso prueba la semántica JS, no cómo la evalúa n8n 2.41: el IIFE con flechas, los literales regex `[\/?#]` dentro de `{{ }}` y la validación estricta del IF 2.2. Con Docker prohibido, ninguna tarea importa ni ejecuta los workflows en un n8n real, así que «importable» y «el IF rechaza» quedan sin evidencia de ejecución.
   **Corrección:** elegir una de dos:
   - (a) agregar `## Docker permitido` limitado a levantar `n8n@2.41.5` efímero, importar los dos JSON con `n8n import:workflow` y ejecutar el webhook con 3 cuerpos (válido, `@` en la autoridad, sin auth). La evidencia va a `verificar.sh`.
   - (b) declararlo en «Fuera de alcance». El README dice entonces «no probado en n8n vivo; prueba de humo antes de entregar» con los pasos.

7. **Falta una fila de endpoint por método.** `/rest/v3/short-urls` se usa con GET (aviso) y con POST (`crear-enlace`). El test de endpoints (plan.md:456-459) queda satisfecho con una sola fila de esa ruta, aunque la tabla declara la columna `método` (plan.md:750-751).
   **Corrección:** exigir en la Tarea 2 dos filas, `| /rest/v3/short-urls | GET | … |` y `| /rest/v3/short-urls | POST | … |`. Opcional: que el test busque una fila con `ruta` y el `method` del nodo.

8. **Una cita del diagnóstico es imprecisa.** plan.md:9 da `compose.yaml:26` como evidencia de la versión. Esa línea es `image: hefesto-enlaces:5.1.7`, un tag local. La versión real está fijada en `Dockerfile:1` (`FROM shlinkio/shlink:5.1.7@sha256:…`).
   **Corrección:** citar `Dockerfile:1` para la versión, y `compose.yaml:65` para `/rest/health` y `compose.yaml:56` para `AUTO_RESOLVE_TITLES: 'false'`.

## Lo que comprobé y está correcto

- R1 rechaza todos los casos de su lista negativa.
- El YAML de CI pasa el test de sangría y orden.
- Las credenciales cumplen `/-api$/` y el conjunto de credenciales usadas coincide con `kit.json`.
- `Config` va justo después del disparador en ambos workflows.
- La ruta `ruta` que calcula el test da `/rest/v3/short-urls`.
- Las citas `compose.yaml:56`, `compose.yaml:65`, `compose.yaml:73-76` y `docs/oferta-y-odoo.md:23` existen y dicen lo que el plan afirma.

**Lo que no pude revisar:** el hook bloqueó `Glob` sobre `.github/`, así que no confirmé que no haya otro workflow de CI que ya corra `node --test n8n/...`. Es improbable, porque el plan mide que `n8n/` no existe.

CRITICA: OBJECIONES
