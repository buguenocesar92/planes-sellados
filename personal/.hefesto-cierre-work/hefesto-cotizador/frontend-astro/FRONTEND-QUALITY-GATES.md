# Gates de calidad del frontend

El preset Astro + React ejecuta estos controles después de compilar `dist/`:

- `validate:a11y`: comprueba `lang`, `title`, descripción, un único `h1`, nombres accesibles, enlace de salto y `main` identificable en cada HTML.
- `validate:budget`: aplica `performance-budget.json` a los bytes generados y valida que `lighthouse-budget.json` conserve el formato de budgets de Lighthouse.
- `validate:licenses`: lee `package-lock.json`; las licencias permitidas pasan automáticamente y las marcadas en `reviewOnlySpdx` aparecen como advertencia auditable. Una licencia ausente o desconocida bloquea.
- `frontend:check`: valida el perfil de diseño, la allowlist de dependencias y las reglas `no-runtime-cdn`, accesibilidad por defecto y movimiento reducido.
- `prefers-reduced-motion`: `marca.css` elimina transiciones, animaciones y smooth scrolling cuando el usuario lo solicita; los componentes React deben usar `useReducedMotion` cuando incorporen movimiento.

El presupuesto inicial observado en el blueprint es 300 KiB de JavaScript, 75 KiB de CSS, 500 KiB por imagen/asset y 700 KiB total. Debe ajustarse por proyecto con datos de Lighthouse, no relajarse para ocultar regresiones.

Para ejecutar todos los gates localmente:

```bash
npm run validate:frontend
```
