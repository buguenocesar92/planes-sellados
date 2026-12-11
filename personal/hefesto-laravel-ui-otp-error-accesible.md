# hefesto-laravel-ui · otp-error-accesible (A4) — aprobado

- Rama `bugfix/claude-otp-input-error-accesible` (desde develop 3100f62), commit d418b71. Revisión: Codex, APROBADO (revision-1.md).
- Qué cierra: el `otp-input` nombra su grupo (`role="group"` + `aria-labelledby`), admite `label`, `labelHidden`, `hint` y `error`; el error va en texto en una región viva presente desde el primer render, asociado con `aria-describedby` al grupo y a la primera casilla, todas las casillas con `aria-invalid`; el foco vuelve a la primera casilla al fallar (también en el segundo intento). Cierra A11Y-3 del scaffold y A1 del portal cuando suban de versión.
- Evidencia: 11 pruebas de aceptación (idénticas al plan), suite 1435 / 30 saltadas, PHPStan 8, Pint, red-team-fuzzer y universal-pattern-detector, todo exit 0; sin bloques interrumpidos; sin docker.
- Desvíos justificados: estado de error leído de `this.$el` (no `$root`); región viva dentro del grupo; borde de error con doble clase para no romper FocoVisibleTest.
- Fusionado a develop el 1-dic (PR #20, merge be7932cb, verde estricto). Pendiente: versión del kit que lo publica (avisar a dev-88) y /design-sync.
