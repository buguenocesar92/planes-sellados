# portafolio-backend: tokens-habilidades-cerradas r3 (2-dic-2026)

Estado: **aprobado** (Gemini provisional, confirmado por Claude Opus). Rama local `fix/auditoria-tokens-api-r3` (fa88ded test, aca9f6a arreglo, sobre 66ce637). **Sin push**: espera la excepción de strix-guard. Al empujar, primero el commit de solo prueba (CI en rojo esperado) y después el arreglo (CI en verde).

- `HeadlessApiToken::HABILIDADES = ['read:ssg','write:cms']`. `issue()` rechaza `*`, valores que no son texto y listas vacías antes de generar el secreto. La pantalla y la consola muestran el error sin emitir nada.
- Críticas: Copilot (r1, r2) y Opus (r3, Copilot sin créditos).
- La r2 se descartó: commit con `--no-verify` (prohibido) y una verificación cortada.
- Deuda: ninguna prueba ejerce la rama `catch` de la pantalla (el `CheckboxList` rechaza `*` antes).
- **Antes de desplegar**, César decide si revoca los tokens antiguos con `'*'`. Consulta de solo lectura en `.superpowers/minimax/tokens-habilidades-cerradas-r3/reporte.md`.
