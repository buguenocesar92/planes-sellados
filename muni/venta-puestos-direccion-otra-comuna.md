# venta-puestos — direccion-otra-comuna (2026-11-15)

- Rama local `feature/claude-direccion-otra-comuna-20261115` (worktree `/tmp/ai-worktrees/vp-direccion-otra-comuna`), 3 commits sobre main c09b1e2 (último f131423). Sin push.
- Qué hace: con «Otra Comuna» el registro de venta muestra «Dirección (opcional)» bajo la comuna, pide sugerencias a la API con la comuna y sin las calles de Graneros, y guarda la dirección en la venta. «Local» no cambia.
- Evidencia: suite unitaria, tests de functions, build y escáneres en verde.
- Revisión: Codex APROBADO (final) en la segunda pasada. La primera rechazó porque el plan v1 prohibía tocar `ventaDireccionDrawer.test.js`, que afirmaba el comportamiento viejo; error del plan, corregido en v2. Al re-sellar hubo que restaurar base.txt a c09b1e2.
- Publicado el 15-nov-2026: PR #86 mergeado a main (c114901) y desplegado con `ci-cd.yml` por `workflow_dispatch` (run 43746178772): Hosting, índices y Functions (`registrarVenta` actualizada). Verificado en el JS servido de `/gestion-puestos`: etiqueta «Dirección (opcional)», `comuna` tomada de «Comuna de Origen» con «Otra Comuna» y cuerpo `{q, comuna}` hacia la API.
- Sin probar: el flujo completo en el navegador con sesión (venta con «Otra Comuna» y comprobante con QR); queda para la prueba de César.
