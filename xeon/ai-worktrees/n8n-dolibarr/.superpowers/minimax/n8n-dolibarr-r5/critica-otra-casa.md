cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T19:03:10-03:00 contexto: git archive HEAD 215e8d8 + .superpowers/minimax/n8n-dolibarr-r5/plan.md
---
1. **Veracidad de la clase:** `nuevo` corresponde: Dolibarr 24.0.2 expone el identificador numérico `id` del tercero, basado en `rowid`, que crece al crear registros. `t.client:=:2` selecciona prospectos. No hace falta cambiar a `estado`. La descripción que promete incluir el nombre comercial queda reemplazada por las reglas del carril.

2. **Ramas y errores:** Con resultados, la API devuelve una lista plana de terceros; no requiere `Split Out`. El endpoint admite `sqlfilters` y paginación. Pero cuando no hay coincidencias, la API responde **404** en vez de devolver una lista vacía. Así, una consulta normal sin prospectos no llega al filtro como conjunto vacío: falla la ejecución. El `errorWorkflow` documentado puede informar del fallo si el cliente lo configura, pero no convierte ese 404 esperado en una ejecución sin aviso. **FONDO.**

3. **Datos detrás de campos permitidos:** `id` es numérico, pero Dolibarr permite que un tercero sea una persona física; el identificador persistente puede vincularse a su ficha. El filtro por tipo de tercero no excluye personas físicas. Por tanto, enviar ese ID no garantiza el compromiso de «nunca datos personales» bajo Ley 21.719. **FONDO.**

4. **URL oficial:** El endpoint existe en la versión fijada; la clase oficial documenta `index`, `sqlfilters`, filtros y paginación. El plan sí exige una fila por ruta con URL oficial y versión en el README. Referencia oficial: [API thirdparties de Dolibarr 24.0.2](https://github.com/Dolibarr/dolibarr/blob/24.0.2/htdocs/societe/class/api_thirdparties.class.php). El filtro de fecha queda sujeto a la verificación oficial que el plan ya exige.

**Objeciones**
- **[FONDO]** Líneas 487 y 495–496: no se define cómo tratar el 404 que Dolibarr devuelve cuando la consulta no encuentra prospectos; no es una condición excepcional equivalente a un fallo del servicio.
- **[FONDO]** Líneas 75–76 y 104–110; workflow, línea 487: permitir `id` en el correo no garantiza minimizar datos personales, porque el endpoint incluye terceros que pueden ser personas físicas y el plan no los excluye.

CRITICA: OBJECIONES
--- rc=0
