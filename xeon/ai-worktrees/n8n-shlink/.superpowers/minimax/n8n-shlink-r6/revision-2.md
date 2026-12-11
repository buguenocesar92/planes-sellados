## Revisión de n8n-shlink-r6 (ronda 2): aprobado

**Veredicto:** el trabajo cumple el plan. Lo que el plan define está implementado, los tests prueban el comportamiento y no encontré problemas de seguridad. Tampoco hay cambios fuera de alcance.

**Alcance y commits**
- Los tres commits solo tocan `n8n/` y `.github/workflows/n8n.yml`. El working tree está limpio.
- Todos los commits son de buguenocesar92 y ninguno lleva atribución a IA.

**Contrato (Tarea 1)**
- `n8n/test/workflows.test.mjs` coincide línea a línea con el test literal del plan, con el mismo desfase constante de líneas. Revisé en particular estos puntos y no están debilitados:
  - la expresión de validación copiada tal cual del plan;
  - la prueba por comportamiento con un `$` falso;
  - las condiciones exactas del Filter;
  - el chequeo de que el correo no lista los códigos.
- `n8n/kit.json` es el literal del plan.

**Workflows (Tarea 2)**
- **`crear-enlace.json`** sigue la cadena exacta: `Webhook` → `Config` → `IF Validar` → `Switch Slug` → los dos POST → las respuestas 200, 400 y 502.
  - `Webhook` usa `headerAuth` con la credencial `shlink-webhook` y un `webhookId` en formato UUID v4.
  - `dominios_permitidos` viene vacío, así que toda solicitud responde 400 hasta que el cliente lo llene.
  - `longUrl` y `customSlug` salen solo de `$('Webhook')`, el mismo valor que valida `IF Validar`. Eso cierra el redireccionador abierto.
  - Los POST usan la clave restringida `shlink-crear-api` y su salida de error va a la respuesta 502.
  - Las respuestas de rechazo y de error tienen cuerpo fijo y no repiten la entrada.
- **`enlaces-por-vencer.json`** sigue la cadena exacta: `Schedule` (08:00, hora de Santiago) → `Config` → GET paginado (tope de 50 páginas, `excludePastValidUntil=true`) → `Split Out` → `Filter` → `Aggregate` → correo.
  - El correo lleva solo el conteo, los días y el enlace al panel, nunca los códigos.
  - Tiene asunto fijo y no agrega el pie de n8n.
- Las `typeVersion` son las del plan y las tres opciones de guardar ejecuciones están apagadas. No hay `pinData`, `staticData` ni `instanceId`, ni secretos ni hosts literales.

**CI y README**
- `.github/workflows/n8n.yml` es exactamente el YAML del plan, sin la sangría del markdown.
- El README trae todo lo que el plan pide, incluidas estas frases y datos:
  - `AUTO_RESOLVE_TITLES=false` y el riesgo de SSRF si se activa;
  - el 502 cuando un slug ya existe;
  - que con `dominios_permitidos` vacío todo responde 400;
  - los dominios en punycode;
  - el secreto de al menos 32 bytes y limitar la tasa del webhook;
  - una fila GET y una POST para `/rest/v3/short-urls`;
  - «no probado en n8n vivo» y la «Prueba de humo»;
  - la retención de 168 h, «Descartados» y el aviso de licencia (Sustainable Use).

**Verificaciones (`verificacion.txt`)**
- El rojo de la Tarea 1 se registró con salida 1 y se debe a que faltaba `n8n/workflows`, que es lo esperado.
- Las Tareas 2, 3 y final pasan 32 de 32 tests, con salida 0.
- Los dos escáneres no reportan hallazgos.

**Los puntos de la revisión 1**
- **Chequeo de autores con salida 1:** el fallo viene del comando del propio plan. El `\"$(git config user.email)\"` anidado dentro de `bash -c "…"` le pasa a `grep` el correo rodeado de comillas literales, así que nunca coincide. MiniMax lo volvió a correr con el correo en una variable (`e=$(git config user.email); …`) y sale 0. Eso concuerda con `log.txt`, donde los tres commits son de buguenocesar92. Conviene corregir esa línea en la plantilla del plan para que no vuelva a fallar.
- **Tarea 1 sin verde:** el plan solo pide el rojo para esa tarea. El mismo test, sin cambios, pasa en verde en la Tarea 2.
- **Tarea 4 sin verde:** ya está resuelto con la ejecución corregida.

Como dice el propio README, los workflows no se probaron en un n8n vivo. Eso queda fuera de alcance según el plan y se cubre con la prueba de humo documentada.

VEREDICTO: APROBADO
