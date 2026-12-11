# laravel-muni-ui: placeholder legible en el panel (23-nov-2026)

- **Qué:** el texto de ejemplo de los campos del panel (p. ej. «Buscar» de la búsqueda global) pasa de 2,62:1 (claro) / 3,18:1 (oscuro) a 7,72:1 / 5,86:1 (WCAG 1.4.3). Reglas `::placeholder` con `gray-600` en claro y `gray-400` en oscuro en `resources/css/muni-ui-filament.css`. Portado desde cas-graneros (PR #5, f9e43f4).
- **Desviación aceptada:** en `@media print`, `--gray-400:#52525c`, porque `ImpresionGanaAlTemaTest` exige que toda regla `.dark` tome un token que el papel redefine. Efecto: en papel, los otros textos de Filament con `gray-400` también salen más oscuros.
- **Commits:** 9f820ba (CSS + `tests/PlaceholderLegibleTest.php`), 8a49f80 (CHANGELOG), 6b8c7a8 (impresión).
- **PR:** #45 a develop, mergeado (2d97f51). Repo público sin CI en GitHub: la verificación es la local.
- **Verificación:** rojo registrado (3 de 4 fallan); suite completa 1537 pasan / 28 omitidas; phpstan, pint, red-team-fuzzer y universal-pattern-detector en 0.
- **Revisión:** APROBADO por Claude (Opus); Gemini vetado en muni, Copilot y Codex en enfriamiento. MiniMax sin saldo: construyó Sonnet headless.
- **Pendiente:**
  - Sin medición en navegador. Comprobar en la verificación visual de un sistema con el panel, incluida la impresión desde modo oscuro (el `--gray-400` de impresión depende del orden de carga frente a Filament).
  - No entra en la release 0.22.3 (PR #43, ya abierta); irá en la siguiente.
  - Quitar la regla duplicada de cas-graneros (`public/css/panel.css`) cuando cas suba a esa versión.
