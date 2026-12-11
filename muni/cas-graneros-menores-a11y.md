# cas-graneros: menores-a11y (23-nov-2026)

Corresponde al ítem 12 de cierre-20261123.md, opción A. PR #5 a develop: https://github.com/muni-graneros/cas-graneros/pull/5
Rama: `bugfix/claude-menores-a11y-20261123`. Commits:
- da56df1: un solo enlace de recuperación.
- f9e43f4: placeholder legible.

## Qué se hizo
- **Login.** Filament mostraba como `hint` el enlace «¿Ha olvidado su contraseña?», con `tabindex="-1"`, y por eso no era alcanzable con el teclado. Ahora `Ingresar::getPasswordFormComponent()` lo quita. Queda solo el enlace del hook de `AppServiceProvider`, «¿Olvidaste tu contraseña?», que es alcanzable con el teclado.
  - Verificado en vivo: hay un solo enlace a password-reset y ese enlace no tiene tabindex.
- **Placeholder.** Se agregó `input.fi-input::placeholder` en `public/css/panel.css`: `--gray-600` en claro y `--gray-400` en oscuro.
  - Medido por píxel en vivo con Playwright sobre el «Buscar» de la búsqueda global: **7,72:1 en claro y 5,86:1 en oscuro**. Antes era 2,62:1 y 3,18:1.

## Verificación
- TDD con rojo y verde por tarea.
- Pest completo contra MariaDB 11: 818 pasan, 6 se omiten, 1 riesgosa.
- PHPStan, pint --test, red-team-fuzzer y universal-pattern-detector, todos con exit 0.
- Revisión: APROBADO por Claude (Opus). Copilot no tenía cuota.
- MiniMax no tenía saldo (rc=6), así que construyó Sonnet en modo headless.
- No se tocaron AdminPanelProvider (ni primary ni conColores) ni muni-ui.

## Pendiente
- Portar la regla del placeholder a laravel-muni-ui (`resources/css/muni-ui-filament.css`) para todos los paneles, y después borrarla de cas.
- Hay usos previos de `rgb(var(--gray-400))` en `public/css/panel.css`. En Filament 5, `--gray-*` es oklch, así que esa sintaxis podría ser inválida. Falta revisarlo.
- `phpunit.xml` todavía trae `HEFESTO_ADMIN_VPN_ONLY`, que es herencia del scaffold.
