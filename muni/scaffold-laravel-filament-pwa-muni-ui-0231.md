# scaffold-laravel-filament-pwa — muni-ui-0231 (30-nov-2026)

- **Qué:** `laravel-muni-ui` `^0.23.1` (lock v0.23.1, `30245c5`) con el tema republicado, y `laravel-muni-mfa` `^1.26.3` (`492e831`), que es la primera que acepta muni-ui 0.23.
- **PR:** #205, fusionado a develop en `b0b7a9d` (head `446e627`). CI verde estricto: 5 checks en pass sobre el head. Reemplaza al PR #186 (0.22.2), que sigue abierto y es de otra sesión.
- **Cambio de comportamiento (autenticación):** `/mfa/ajustes` redirige a `mfa.metodos` en vez de responder 403 a un autorizado que entró con factor débil. Viene de mfa 1.26.2. Pruebas: el autorizado con factor débil no ve los ajustes; la cuenta sin rol recibe 403 sin marcas de refuerzo en sesión.
- **Pruebas locales:** `tests/Feature` 948 pasan, `tests/Generador` 487, PHPStan sin errores.
- **Revisión:** aprobado por Fable en ronda 3 (plan v3).
- **Revisión visual:** sin regresiones, con cobertura parcial. No revisado: móvil medido, estados deshabilitado/inválido/hover, teclado completo, flujo MFA.
- **Defectos del tema, a cargo de dev-5d para la 0.23.2:** botón primario sin foco visible (WCAG 2.4.7) y contraste 1,21:1 del ítem enfocado de la barra lateral en modo claro (WCAG 1.4.3, medido por dev-68).
