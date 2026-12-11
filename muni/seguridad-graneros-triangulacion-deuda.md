# seguridad-graneros: deuda de la triangulación (23-nov-2026)

PR #294 (borrador, depende de #292): https://github.com/muni-graneros/seguridad-graneros/pull/294
Rama `feature/claude-triangulacion-deuda-20261123`, plan `triangulacion-deuda` sellado. Construyó MiniMax y la revisión dio APROBADO (Claude Opus; Gemini y Copilot sin cuota y crítica del plan omitida por la misma razón).

- Un pánico de patrulla nunca es caso principal (agrupador, despachador, lote, candidatos).
- **Seguridad:** la captura de un caso en la papelera ahora respeta el alcance. Antes Gestión de riesgo veía la captura de un robo borrado (IDOR).
- Enlace de ayuda sin JS con aria-label que nombra los tipos (WCAG 2.5.3).
- Test del lote con principal cerrado y docblock corregido.

## Para César
- #292 tenía conflicto con develop (solo CHANGELOG, por MFA 1.26.1). Se resolvió con merge (223b10e1, unión de entradas) y se empujó. #292 queda MERGEABLE con el CI corriendo en el Xeon.
- Al mergear #292, sacar #294 de borrador.
- Menores: falta un `*` en el docblock de `FotoPrivadaController.php:170`. `AgrupadorDeIncidentes` quedó en 379 líneas, sobre el umbral de 350 del detector (BAJO). `SaludDeAvisosTest` es sensible al reloj (falló una vez).
- No verifiqué el aria-label en navegador vivo; solo en el HTML renderizado.
