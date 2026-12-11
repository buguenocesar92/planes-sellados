# Capturas calify-fit PR #10 (commit 37d0592)

Nombres: `<pantalla>-<escritorio|movil>-<claro|oscuro>.png` (escritorio 1440x900, móvil 390x844).

- `acceso-demo-*`, `registro-demo-*`: build demo (sin `PUBLIC_API_MODE`/`PUBLIC_API_BASE_URL`); muestra «Entrar en 1 clic».
- `acceso-produccion-*`, `registro-produccion-*`: build con `PUBLIC_API_MODE=live PUBLIC_API_BASE_URL=https://api.example.invalid`; sin acceso demo.
- `contrasena-cuenta-{normal,error,exito}-*`: formulario «Contraseña de la cuenta» (PUT /api/v1/me/password) en Mis metas.

Cómo se generó: worktree en 37d0592, `npm ci`, `npm run build` dos veces, servidos con `python3 -m http.server`
(puertos 4781 demo y 4782 producción). Playwright (chromium) con `prefers-color-scheme` y viewport; la API se simula con
`context.route` usando `tests/support/fakeVaultServer.ts` del repo (error = 422 «La contraseña actual no es correcta.»,
éxito = 200). Los formularios de contraseña salen del build demo pasado a modo conectado contra `http://127.0.0.1:4781`
(loopback permitido), no del build de producción, porque este solo acepta su API https real. El componente es el mismo.

## Nuevo (6-dic): exportar datos y eliminar cuenta (C3)

Mismo build demo pasado a modo conectado contra la API simulada (`fakeVaultServer.ts`), commit 37d0592.

- `exportar-normal-*`: bloque «Tus datos y tu cuenta» con «Exportar mis datos» deshabilitado (falta marcar «Entiendo que el archivo queda legible»).
- `exportar-exito-*`: tras la descarga de `calify-fit-exportacion-<fecha>.json`. **La pantalla no muestra ninguna confirmación**: el único aviso es la descarga del navegador.
- `exportar-error-*`: la API responde 429 con `Retry-After: 60`; en la captura se ve «Demasiadas solicitudes.» sin «Reintenta en N s.». **Corrección (6-dic):** no es un fallo de la app sino de la captura: el servidor falso de `e2e/support/sync.ts` corre en otro origen (4517) que la app (4781) y el navegador oculta `Retry-After` en una respuesta cross-origin. La API real lo expone (`calify-fit-api/config/cors.php:43`). Para cuando no llega la cabecera, `pr10-copilot-cambios` (Tarea 4b) agrega «Espera un momento y vuelve a probar.».
- `eliminar-normal-*`: diálogo «Eliminar mi cuenta» (contraseña + escribir ELIMINAR).
- `eliminar-error-*`: contraseña incorrecta → «La contraseña de la cuenta no es correcta.» en el diálogo.
- `eliminar-exito-*`: cuenta borrada; la app vuelve a la pantalla de crear el espacio.
