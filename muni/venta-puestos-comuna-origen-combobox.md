# venta-puestos — comuna-origen-combobox

- Fecha: 15-nov-2026. Rama `feature/claude-comuna-origen-combobox-20261115` (base c114901), worktree `/tmp/ai-worktrees/vp-direccion-otra-comuna`.
- Pedido: «Comuna de Origen *» se debe autocompletar en el registro de venta.
- Hecho (MiniMax, 6 commits): el registro de venta usa `ComboboxComuna` (346 comunas oficiales, lista local, sin red); props `required`, `ayuda`, `alSalir` y `escapeBorra`; campo envuelto en `data-modo="claro"` (contraste con el sistema en oscuro).
- Correcciones tras las revisiones independientes (subagentes y prueba en Chromium): Escape con la lista cerrada ya no borra la comuna ni compite con el cierre del cajón; la opción activa se trae a la vista al moverse con las flechas (también mejora el formulario público); el test de texto libre comprueba que la venta se registra.
- Decisión: el autocompletado sugiere pero no obliga; una comuna escrita a mano sigue siendo válida.
- Verificación: suite unitaria completa y build en verde; prueba en navegador real con emuladores (escritorio y móvil, claro y oscuro) sobre la versión anterior a las dos últimas correcciones.
- Revisión final: Codex APROBADO y Antigravity (Gemini Flash; Argon sin cuota) APROBADO.
- Sin corregir (comportamiento heredado): Enter con la lista abierta y sin opción activa envía la venta con lo escrito («ranc»).
- Sin probar: las dos últimas correcciones en navegador real; un teléfono real.
- Pendiente: push, PR a main y despliegue (César pidió esperar a Tesorería).
