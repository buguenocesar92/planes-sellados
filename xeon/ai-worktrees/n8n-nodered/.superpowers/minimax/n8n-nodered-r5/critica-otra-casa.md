cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:47:38-03:00 contexto: git archive HEAD 0404afe + .superpowers/minimax/n8n-nodered-r5/plan.md
---
1. **Veracidad de la clase:** El aviso `caido.json` está clasificado como `salud`, apropiado para un chequeo con reintento. No avisa por ítems creados, así que no requiere un `id` numérico creciente ni clase `nuevo`.

2. **Ramas imposibles:** El flujo puede ejecutarse cuando está disponible la ruta: la app configura `/api` como raíz HTTP y el ejemplo define `GET /hefesto/health`, que responde JSON con `ok: true`. Un error HTTP o respuesta no OK conduce a espera y segundo intento; si vuelve a fallar, envía el correo. No hay `Split Out`, filtro de ítems ni paginación que evaluar. **Pero la ruta está en el flujo de demo, que solo se copia a un volumen vacío**; el plan no contempla que una instalación con volumen existente podría responder 404.

3. **Contenido detrás de un nombre permitido:** El correo no lee campos de ítems de la API. Usa texto fijo, fecha actual y valores de `Config`; no expone contenido libre ni datos personales de negocio.

4. **URL oficial:** Node-RED documenta el nodo HTTP In, pero no la ruta personalizada `/api/hefesto/health` ni su respuesta concreta. La URL oficial del nodo no confirma por sí sola el endpoint del kit.

**Objeciones**

- [FONDO] **Diagnóstico y Tareas 2–3 (líneas 9, 128–129, 487, 501–502 y 529):** Se exige una URL oficial que confirme cada endpoint y se propone descartar el workflow si no existe en la versión fijada. `/api/hefesto/health` es una ruta del flujo de demo del kit, no una API oficial de Node-RED; la documentación upstream solo puede confirmar el mecanismo HTTP In. La regla puede llevar a descartar una ruta que sí implementa el kit, o a presentar la URL genérica como prueba de algo que no documenta. Separar la evidencia del código/documentación del kit de la referencia oficial del nodo, y aclarar que esta ruta no se verifica como API upstream.
- [FONDO] **Diagnóstico y Tarea 2 (líneas 9 y 487):** La ruta de salud solo queda provisionada cuando se copia el flujo de ejemplo a un volumen vacío. Para volúmenes ya existentes, el workflow puede alertar permanentemente por un 404 aunque Node-RED esté activo. El plan debe indicar cómo asegurar/provisionar esa ruta para esas instalaciones o definir qué hacer si no está presente.
- [FORMA] **Estado previo, línea 479:** Afirma que aún no existe `n8n/workflows/`, pero en el árbol actual sí existe `n8n/workflows/caido.json`; esa verificación ya no describe el estado presente.

CRITICA: OBJECIONES
--- rc=0
