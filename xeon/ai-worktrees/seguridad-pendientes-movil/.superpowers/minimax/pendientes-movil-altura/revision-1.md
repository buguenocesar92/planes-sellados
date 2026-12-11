1. **`.superpowers/minimax/pendientes-movil-altura/verificacion.txt:79-135`**: la verificación verde de la Tarea 1 terminó con **`exit=1`**. El plan exige que el comando del plan (`Tarea 1 › Verificación`, línea 179) pase completo, y falló `e2e/tests/consola-sala.spec.ts:27` («un aviso creado en otra pestaña aparece en la cola sin recargar…»). La tarjeta `2026-000057` nunca apareció (`toBeVisible`, línea 35 del spec). Es probable que el fallo venga del entorno y no del cambio, por tres razones:
   - el indicador de conexión ya había llegado a «en vivo»;
   - el viewport por defecto de Playwright es ≥ 1280, así que las clases efectivas en `xl` no cambian;
   - el diff no toca `ColaDeAvisos`.

   Aun así, no hay ninguna prueba de eso: no existe `nota-constructor.md` ni `bloqueo.md`, y el mensaje del commit no lo menciona. La compuerta ve hoy un verde que en realidad es rojo.

   **Corrección esperada (una de las dos):**
   - **(a) Si es el entorno:** dejar el stack efímero completo para que el broadcast `IncidenteCreado` llegue a la sala, con Reverb y el broadcaster configurados en `seg-pmv-app`. Después, volver a correr **exactamente** el mismo comando de la línea 179 del plan con `verificar.sh … 1` hasta obtener `exit=0`.
   - **(b) Si no se puede levantar ese entorno:** demostrar que el fallo es previo al cambio.
     - Con el build de `679b7189`, `npm run build` y `octane:reload`, correr `bash $S/verificar.sh pendientes-movil-altura 1 --rojo 'cd e2e && … npx playwright test auth.setup consola-sala.spec --retries=0'` y confirmar que falla igual, en la línea 35.
     - Escribir `.superpowers/minimax/pendientes-movil-altura/nota-constructor.md` con la causa medida: qué falta en el stack y la evidencia de que el broadcast no llega.
     - Retirar el bloque `exit=1` actual según el procedimiento de la compuerta, es decir, relabelado con nota, sin borrarlo a ciegas.
     - Volver a registrar el verde de `consola-sala-pendientes-movil` y de `consola-sala-sin-scroll-de-pagina`.

     No se permite quitar `consola-sala.spec` del comando ni debilitar sus aserciones.

El resto cumple el plan:
- **Arreglo:** `Tablero.tsx:44`, `:152` y `:155` tienen exactamente las clases pedidas, el comentario del porqué y el `<ul>` intacto, con `relative` y `overflow-y-auto`.
- **E2E nueva:** es copia literal del plan.
- **Rojo:** se registró antes del arreglo y falla en `contenido <= visible + 1`, como pedía el plan.
- **Resto de verificaciones:**
  - el candado sin-scroll a 1366 está en verde;
  - Vitest, `types:check`, `build` y el árbol limpio, en verde;
  - los dos escáneres salen sin hallazgos altos ni medios. Los BAJO son preexistentes y quedan fuera de alcance.
- **Alcance y seguridad:** `Sala.tsx` no se tocó, no hay cambios fuera de alcance ni secretos, y el commit no tiene atribución a IA.

VEREDICTO: CAMBIOS
