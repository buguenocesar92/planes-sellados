Revisé el plan contra el código. Casi todo coincide con el repo, pero hay tres huecos de verificación que conviene corregir antes de sellar.

**Lo que comprobé y está bien**
- `compose.yaml:4` fija la imagen con su digest y `compose.yaml:7` fija `TZ: America/Santiago`.
- `docs/MONITORES-Y-ALERTAS.md:14-17` es la sección «Alertas», y la línea 17 habla de probar con un endpoint propio.
- `.superpowers/` está ignorado vía `.git/info/exclude:7`. Así, `comprobar-caida.py` sin versionar no ensucia el `git status` final.
- Con el `caida.json` descrito en el plan, el test literal de la Tarea 1 pasa entero. Revisé la minimización del correo, que `Config` solo tenga literales y vaya justo después del disparador, la tabla de nodos del README y la sangría del YAML de CI.

**Objeciones**

1. **La Tarea 2 podría aprobarse con un workflow que no recibe nada.** Ni el test de contrato ni `comprobar-caida.py` revisan `httpMethod`, `path`, `responseMode` ni `authentication` del nodo `Webhook Uptime Kuma`. En el Webhook v2 de n8n, el método por defecto es GET. Si el constructor omite `httpMethod: POST`, el POST de Uptime Kuma no llega al workflow y todo queda en verde igual.
   - **Corrección:** agregar a `comprobar-caida.py`:
     ```python
     wh = nodos["Webhook Uptime Kuma"]["parameters"]
     assert (wh.get("httpMethod"), wh.get("path"), wh.get("authentication"), wh.get("responseMode")) == ("POST", "uptime-kuma-caida", "headerAuth", "onReceived"), wh
     assert nodos["Webhook Uptime Kuma"]["credentials"] == {"httpHeaderAuth": {"name": "uptimekuma-webhook"}}
     ```
   - Después, recalcular el sha256 en la verificación de la Tarea 2 (`plan.md:607`).

2. **El contenido del correo no se verifica.** `comprobar-caida.py` no mira `subject`, `text`, `emailFormat` ni `operation` de `Correo aviso`. El test de contrato solo impide leer campos prohibidos, no exige los correctos. Un correo sin estado, sin hora o con el cuerpo vacío pasaría.
   - **Corrección:** comparar por igualdad exacta `emailFormat == "text"`, `operation == "send"`, `credentials == {"smtp": {"name": "uptimekuma-smtp"}}`, y los literales `subject` y `text` de `plan.md:555-556`.
   - En la misma línea, comprobar los valores de `Config`: `aviso_para`, `remitente` y `panel_url` como en `plan.md:531-532`. También `Campos.parameters.mode == "manual"`.

3. **`Campos` puede tener asignaciones repetidas sin que falle.** El plan dice que la comprobación exige «tres asignaciones», pero `comprobar-caida.py:27-28` arma un diccionario por nombre. Si hay una asignación duplicada, la última pisa a la anterior y la comparación igual puede dar OK.
   - **Corrección:** agregar `assert len(p["assignments"]["assignments"]) == 3`, y lo mismo para `Config`.

4. **La Tarea 2 no deja registrado su rojo.** Las reglas de TDD (`plan.md:62`) piden empezar cada tarea con test por su verificación `--rojo`. La Tarea 2 declara que `comprobar-caida.py` «hoy es rojo», pero no lo registra.
   - **Corrección:** como primer paso de la Tarea 2, antes de crear `caida.json`:
     `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-uptimekuma-r6 2 --rojo 'bash -c "echo <sha>  .superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py | sha256sum -c --quiet && python3 .superpowers/minimax/n8n-uptimekuma-r6/comprobar-caida.py"'`

5. **El correo llevará el pie publicitario de n8n.** En `emailSend` 2.1, `appendAttribution` viene activado por defecto, así que cada correo al cliente incluiría la atribución de n8n. El plan no dice nada.
   - **Corrección:** fijar `options: {"appendAttribution": false}` en `Correo aviso` y comprobarlo en `comprobar-caida.py`. Pasa la lista negra del test, porque `appendAttribution` no contiene ninguna palabra prohibida.

6. **La excepción a la cadena de revisión se apoya en un archivo temporal.** El revisor `ARQUITECTO_CADENA=claude` se justifica con `/tmp/claude-1000/s/.../brief-carril.md`, un archivo volátil. El CLAUDE.md global fija Copilot como revisor. Si `/tmp` se borra, la excepción queda sin evidencia.
   - **Corrección:** copiar la frase textual de la decisión de César, con su fecha, a `.superpowers/minimax/n8n-uptimekuma-r6/` y citar esa ruta en vez de `/tmp`.

**No pude comprobar**
- Que `.github/` y `n8n/` no existan: el hook bloqueó el Glob.
- Las líneas `monitor.js@2.5.6:1480-1484` del repo de Uptime Kuma.
- El tgz de `n8n-nodes-base@1.64.0`.

Las doy por buenas según el diagnóstico del plan.

CRITICA: OBJECIONES
