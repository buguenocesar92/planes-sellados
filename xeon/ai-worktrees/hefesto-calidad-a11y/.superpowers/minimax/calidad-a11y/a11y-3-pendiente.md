# A11Y-3: otp-input accesible, a la espera del release de hefesto-laravel-ui

El plan sellado de calidad-a11y no incluye A11Y-3, y el scaffold no usa hoy `otp-input` en `resources/views`.

dev-77 lo dejó en develop de hefesto-laravel-ui (PR #20, be7932cb), pero aún no hay versión publicada. No se integra
hasta que salga esa versión del kit. Entonces se abre un carril propio que use estas props:
- `label`;
- `labelHidden`;
- `hint`;
- `error`: sale en texto con `aria-describedby` y `aria-invalid`.

Además, el foco vuelve a la primera casilla.
