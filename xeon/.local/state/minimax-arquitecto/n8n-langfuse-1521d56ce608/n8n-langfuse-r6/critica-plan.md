Contrasté el plan con `n8n/workflows/salud.json`, `n8n/README.md`, `n8n/kit.json`, `.github/workflows/n8n.yml` y `verificar.sh`.

**Lo que está bien:**
- **Tarea 1:** el rojo es real. `kit.json:8-13` no tiene `clase`, y `salud.json:285-289` no tiene `saveDataErrorExecution`. El literal del test calza con el grafo que pide la Tarea 2: `Health 1/2` con `main[0]=[]` y el error de `Health 2` hacia el correo, al que solo se llega pasando por `Esperar 1 minuto`.
- **Tarea 2:**
  - El texto nuevo del correo pasa la lista blanca: `$('Config').first().json.base_url` se elimina con el `replace` y `$now.toISO()` no lee el ítem.
  - La ruta `/api/public/health` coincide con la fila del README que cita langfuse.com (`README.md:23`).
  - Las comillas anidadas de las verificaciones se resuelven bien, porque `verificar.sh:175` ejecuta `bash -c "$comando"`.
- **CI:** `n8n.yml:16-20` ya cumple con el test de CI.

**Objeciones:**

1. **Hay una verificación de la Tarea 3 que puede fallar aunque el trabajo esté bien.** El plan (líneas 577-580) describe la frase de retención sin darla literal: «pasa a decir que las ejecuciones con error **no** se guardan…». Si el implementador copia el énfasis y escribe `**no** se guardan`, el `grep -qi "no se guardan"` de la línea 604 falla, porque los asteriscos quedan entre «no» y «se». Ninguna otra edición del README produce esa cadena: la introducción queda «no guardan ejecuciones (ni exitosas ni con error)».
   **Corrección:** dar la frase literal, sin markdown dentro de la cadena que se busca. Por ejemplo: reemplazar «(las ejecuciones con error sí se guardan)» por «(por defecto las ejecuciones con error no se guardan: `saveDataErrorExecution: none`; si activas temporalmente «Save failed production executions» para depurar, rige esta retención y debes volver a apagarla)». Además, prohibir la negrita en esa frase.

2. **Seguridad: se envía la clave secreta real a un endpoint que no la necesita.** El README (`README.md:26-28`) y el plan (líneas 570-574) reconocen que `/api/public/health` es público y que el servidor ignora la autenticación. Aun así, el plan pide crear `langfuse-api` con `pk-lf`/`sk-lf` reales de un «proyecto vacío». Esas claves viajan cada 15 minutos a `base_url`. Si esa URL está mal configurada, o un tercero la controla, las claves se exfiltran y sirven para escribir trazas. El «proyecto vacío» y la cuota reducen el daño, pero no lo eliminan.
   **Corrección:** en el punto 1 de «Después de importar», indicar que en este kit `langfuse-api` se crea con valores **no funcionales**: usuario `salud`, contraseña `no-usar` (no son secretos). La razón: el endpoint es público y la credencial existe solo porque el contrato la exige. Las claves reales se cargan solo si un workflow futuro llama a la API autenticada.
   - Esto exige confirmar antes, en el código o la doc de Langfuse v4.63.0, que el handler de `/api/public/health` no rechaza un `Authorization` inválido. El arquitecto debe dejar esa evidencia en el plan, no el implementador.
   - Si no se puede confirmar, se mantiene la redacción actual. Hay que añadir una verificación con `grep -q "no funcionales" n8n/README.md` y cambiar el grep de «proyecto vacío».

3. **La Tarea 1 dice «Crear» un archivo que ya existe.** La línea 166 dice «Crear `n8n/test/workflows.test.mjs` (literal)», pero el archivo existe (`n8n/test/workflows.test.mjs:1-40`, del commit e4d30d2). Solo el «Estado previo» aclara que se reemplaza, y quien ejecuta al pie de la letra podría intentar crearlo, fallar o fusionar con el contenido viejo.
   **Corrección:** «Reemplazar **entero** `n8n/test/workflows.test.mjs` por este literal (el archivo existe; no se fusiona con el contenido actual)».

4. **La Tarea 1 no dice cuándo se corre la segunda verificación.** La línea 492 fija el orden «1) test, 2) rojo, 3) reemplazar `kit.json` y commitear», pero no ubica el segundo comando, `grep -q saveDataErrorExecution`. Hoy pasa en cualquier momento, pero el registro en `verificacion.txt` queda ambiguo.
   **Corrección:** fijar el orden «2b) justo después del rojo y antes de reemplazar `kit.json`, correr el segundo comando».

CRITICA: OBJECIONES
