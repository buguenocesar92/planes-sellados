cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:10:23-03:00 contexto: git archive HEAD 31c9c1e + .superpowers/minimax/n8n-chatwoot-r5/plan.md
---
- [FONDO] **Tarea 1, test de deduplicación (líneas 396–405):** la clase es solo una etiqueta de `kit.json`. Se puede marcar un aviso de estado como `nuevo` y el test permitirá el dedupe si cumple esa etiqueta; no comprueba que realmente avise de ítems nuevos. La corrección no cierra el caso semántico.
- [FONDO] **Tarea 1, conectividad (líneas 260–273):** prueba que hay un camino estructural desde el disparador al correo, no que la rama pueda ejecutarse ni que reciba los ítems del aviso. Un correo en una rama imposible pasa igual; tampoco demuestra que la salida de error gestione el fallo como se pretende.
- [FONDO] **Tarea 1, minimización (líneas 201 y 333–357; reglas del carril, líneas 104–106):** la lista blanca valida nombres de campo, no el contenido. Además, excluye por completo las lecturas de `Config`; se puede añadir allí un valor personal y usarlo en el correo sin que el test lo revise. Nombres genéricos permitidos como `number` tampoco garantizan que el valor no sea un dato personal.
- [FONDO] **Tarea 1, test del README:** la comprobación de documentación oficial acepta cualquier URL HTTPS que no sea de `docs.n8n.io`; la fila solo necesita incluir la ruta. Puede pasar con una URL ajena y aparentar evidencia oficial sin probarla.
- La comprobación de CI sí exige, en principio, `setup-node@v4` con Node 22 antes del test en la misma lista de pasos; no veo un bypass claro equivalente.

CRITICA: OBJECIONES
--- rc=0
