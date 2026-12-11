Contrasté el plan con `n8n/test/workflows.test.mjs`, `n8n/kit.json` y `compose.yaml` en `42f84f2`. Lo que se puede comprobar localmente coincide con el código real:

- **Conteo de líneas:** el archivo queda en 416 (284 + 103 del literal + 29).
- **Nombres de credenciales:** `kit.json:4-7` y la regla de que se usen (test `:16` y `:64`).
- **`compose.yaml`:** `:33` es `MAUTIC_MAILER_DSN` y `:41` es la zona `America/Santiago`.
- **Ruta del endpoint:** el test `:277` saca `/api/stats/lead_donotcontact` de la URL.
- **Textos de los correos:** no chocan con la expresión regular de minimización (`:174`); «Contacts» y «Contactos» no casan con `\bcontact\b`.
- **Mutaciones:** cada una cae en la aserción cuyo mensaje se busca con grep.

No puedo verificar el sha256 ni las citas de Mautic 7.2.1: no tengo shell ni el clon en este worktree.

Objeciones:

1. **El JSON puede pasar el test y no importarse bien en n8n.** Ni el plan (Tarea 2, puntos 1–7) ni el test exigen tres cosas que el formato de exportación necesita:
   - `id` y `position` en cada nodo.
   - `type: "main"` e `index` en cada conexión. El test solo lee `c.node` (`workflows.test.mjs:26`, `:86` y el literal del plan `:184`, `:187`).
   - En los IF 2.2, un `id` por condición y `conditions.options.version: 2`.

   Un constructor que lo sigue al pie de la letra puede escribir `{"node": "Config"}` sin `type`/`index` y nodos sin `position`. El test queda verde, pero el editor de n8n falla al abrir el workflow o no dibuja las aristas.

   **Corrección:** agregar a la Tarea 2:
   - Cada nodo lleva `"id": "<uuid v4>"`, `"position": [x, y]` (dos enteros) y `"parameters"`.
   - Cada conexión tiene la forma `{"node": "<destino>", "type": "main", "index": 0}`.
   - En los dos IF: `conditions.options = {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2}` y un `"id": "<uuid>"` en cada condición.

   **Verificación:** como el literal del test está sellado por hash, agregar en la Tarea 2:
   ```bash
   bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-mautic-r6 2 'node -e "const w=require(\"./n8n/workflows/baja-de-contacto.json\"),U=/^[0-9a-f-]{36}$/;let ok=w.nodes.every(n=>U.test(n.id)&&Array.isArray(n.position)&&n.position.length===2&&n.position.every(Number.isInteger)&&typeof n.parameters===\"object\");for(const s of Object.values(w.connections))for(const r of s.main)for(const c of r)ok=ok&&c.type===\"main\"&&c.index===0;for(const n of w.nodes.filter(n=>n.type===\"n8n-nodes-base.if\"))ok=ok&&n.parameters.conditions.options.version===2&&n.parameters.conditions.conditions.every(c=>U.test(c.id));process.exit(ok?0:1)"'
   ```

2. **Parte de la Tarea 3 no se puede verificar como está escrita.**
   - El grep de `"UTC"` (`plan.md:460`) ya lo cumple el README de la Tarea 2, que cita `app/config/config.php:204` y `UTCDateTimeType` en «Evidencia». No prueba nada.
   - Varias exigencias no tienen ningún grep: «cómo asignar el `errorWorkflow`», «rotación», «Save failed production executions» y «permisos mínimos» de cada credencial (`plan.md:434`, `:450-452`). El constructor puede omitirlas y la tarea queda verde.

   **Corrección:**
   - Cambiar `"UTC"` por el literal `"Las fechas se comparan en UTC"`.
   - Agregar al bucle de `plan.md:460` los literales `"Save failed production executions"`, `"Workflow settings"` (dónde se elige el `errorWorkflow`) y `"rotar"`.
   - Escribir en la Tarea 3 esas frases exactas como obligatorias.

3. **El correo de error se repite cada hora sin límite, y el plan no lo documenta.** Si falta el permiso, «Respuesta válida» manda «Aviso de error de Mautic» en cada ejecución horaria, es decir, 24 correos al día. No es un fallo de corrección, pero el README de la Tarea 3 no lo menciona y quien lo opere lo verá como spam.

   **Corrección:** agregar en la Tarea 3 el literal `el correo de error se repite cada hora hasta corregir el permiso` y sumarlo al grep de `plan.md:460`.

CRITICA: OBJECIONES
