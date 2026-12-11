Revisé el diff contra el plan sellado `n8n-ghost-r5`: todo lo que exige el plan está implementado. No encontré problemas que bloqueen la aprobación.

**Criterios cumplidos:**
- **Contrato (Tarea 1):** `n8n/kit.json` y `n8n/test/workflows.test.mjs` coinciden con los literales del plan. El fallo esperado antes de implementar (exit 1, porque aún no existía `n8n/workflows/`) y el chequeo de sintaxis (exit 0) quedaron registrados.
- **Workflow (Tarea 2):** `n8n/workflows/post-publicado.json` tiene la cadena exacta de 9 nodos y las versiones de nodo fijadas en el plan. Contrasté con el plan, uno por uno, los literales de `Config`, `Ventana`, la consulta, la paginación, el filtro, la agregación, la condición y el correo.
- **CI:** `.github/workflows/ci.yml:16-25` hace solo los dos cambios pedidos: reordena el paso de checkout e inserta Node 22 y el test antes de Python. No toca nada más.
- **README (Tarea 3):** tiene la fila literal del endpoint, la sección Descartados con la URL de la doc de webhooks, el motivo de no deduplicar (el id de Ghost es ObjectId), la entrega como máximo una vez, los casos no cubiertos, la versión mínima de n8n, la licencia, y los requisitos de retención de ejecuciones (`EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`).
- **`comprobar-post-publicado.py`:** su contenido es idéntico al literal del plan; no lo debilitaron.
- **`verificacion.txt`:** concuerda con el diff. La Tarea 2 tiene un fallo previo registrado (4 tests rojos) y después 15 de 15 en verde. El cierre (`final`) también da 15 de 15. Los dos escáneres no reportan hallazgos, no hay atribución a IA en los commits y el árbol queda limpio.

**Seguridad:**
- Solo se usa la Content API (solo lectura) mediante la credencial `ghostContentApi`. No hay tokens a mano en cabeceras ni en la query.
- No hay hosts ni correos reales: todo va con `REEMPLAZAR`.
- El correo lleva solo ids, las fechas de la ventana y enlaces al editor.
- El servidor solo consulta la `base_url` literal que el administrador escribe en `Config`, así que no hay SSRF.
- No hay IDOR ni inyección aplicables.

**Alcance:** solo cambian `n8n/` y `ci.yml`, como pide el plan.

**Observación que no bloquea:** el plan pedía la frase literal «…cada ventana trae como máximo 500 posts.», con punto final. En `n8n/README.md:59-60` aparece con punto y coma, seguida de «si una ventana tuviera más, el resto se descarta sin error», que es justo lo que el plan pide declarar. El grep del plan pasa y el contenido es equivalente.

VEREDICTO: APROBADO
