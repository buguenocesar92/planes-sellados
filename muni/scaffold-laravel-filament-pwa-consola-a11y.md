# scaffold-laravel-filament-pwa — consola-a11y (30-nov-2026)

- **Qué:** el botón «Ver detalle» de `Eventos.tsx` del preset inertia-react tenía un `aria-label` que no contenía su texto visible (WCAG 2.5.3). Ahora el nombre accesible es «Ver detalle del evento del <fecha>».
- **PR:** #203, fusionado a develop en `2e707ea` (head `342b91b`). CI verde estricto: 5 checks en pass sobre el head.
- **Pruebas:** `Eventos.test.tsx` (copia del arreglo de inventario `d14a79e`) y `tests/Generador/ElNombreAccesibleDeVerDetalleContieneSuTextoTest.php`.
- **Revisión:** aprobado en ronda 4 (rondas 2–3 Fable, 4 Sonnet). Codex sin cuota y Antigravity sin autenticación.
- **Error mío:** en la ronda 1 repetí la revisión con la compuerta de entrega apagada; el revisor dio CAMBIOS igual. La causa real era el entorno (Composer 2.8.9 y npm 10 del host); con Composer 2.11 y npm 11 quedó verde.
- **Sin verificar:** recorrido con lector de pantalla real; solo hay prueba de nombre accesible.
