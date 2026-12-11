**Revisión ronda 6 (req-portal-defectos)**

Leí el diff completo desde `3b25cf94` contra las Tareas 1 a 7 y el «Fuera de alcance». Los dos ítems de la revisión 5 siguen corregidos:
- `CifrarRespuestasTest.php` simula los fallos con `DB::beforeExecuting` y comprueba que la salida no filtre la respuesta.
- La evidencia de la Tarea 2 está al día.

**El código cumple el plan:**
- **Tarea 1:** `CifradoCast` está en el modelo y el arnés de pruebas migra solo lo necesario en SQLite (fija una clave de prueba solo si falta).
- **Tarea 2:** el comando es idempotente, `--revertir` es todo o nada y la salida nunca muestra el contenido de `respuesta`.
- **Tarea 3:** la lista blanca es por tenant, `nuevo_modulo` queda reservado y el puente usa `$r->tenant_id`.
- **Tarea 4:** `/sistemas` y `Rule::in` se acotan al tenant y la respuesta nunca expone owner, repo ni tenant.
- **Tareas 5 a 7:** selector, paginación sin valores por defecto, aviso con `role="status"` y la misma regex de login en el build y en el cliente.

No encontré IDOR, SSRF, redirección abierta ni secretos en el código.

**CAMBIOS:**

1. **`verificacion.txt` (líneas 3343-3434): falta evidencia registrada del estado final del contrato OpenAPI.** El commit `08b6a667` cambió `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json` (patrón de `sistema_destino`, líneas 107, 774, 899 y 1075) y agregó una prueba en `tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:102-111`.
   - El único verde posterior a ese cambio es texto pegado a mano bajo «## item 1 verde». No pasó por `verificar.sh`, así que no tiene marcas `inicio`/`fin` ni un código de salida comprobable.
   - Las corridas de Pest de las Tareas 4 y 6 que incluyen `ContratoOpenApiTest.php` (líneas 588-650 y 2246-2265) son anteriores al cambio y no cubren el código actual.
   - **Corrección esperada:** volver a correr con `verificar.sh`, en serie, los dos comandos del plan tal cual, ambos con salida 0:
     - `bash $S/verificar.sh req-portal-defectos 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'`
     - `bash $S/verificar.sh req-portal-defectos 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'`
   - Nada de evidencia fuera de esas marcas.

Lo dejo como nota, sin pedir cambios: `presets/modulos/requerimientos/portal/tests/sesion.test.tsx:1045` lee el layout con `join(process.cwd(), 'src/layouts/PortalLayout.astro')` y no con `new URL('../src/layouts/PortalLayout.astro', import.meta.url)` como dice el plan. Hace lo mismo cuando Vitest corre desde el directorio del portal, que es como lo ejecutan los comandos del plan.

VEREDICTO: CAMBIOS
