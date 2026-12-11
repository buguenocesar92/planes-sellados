# hefesto-laravel-ui — workflow-token-sha (4-dic) [e595f7]

- **PR:** Hefesto-spa/hefesto-laravel-ui#27 → develop. Cabeza a5dd735, sobre la base f9a171e.
- **Commits:**
  - eaa5283 (plan r2): el token de composer solo en `composer install --no-scripts --no-plugins`, y
    `composer dump-autoload` sin secretos; las acciones fijadas por SHA y versión exactos; `persist-credentials: false`;
    Pest con `--fail-on-incomplete --fail-on-skipped`.
  - a5dd735 (plan r3): `ci.yml` excluye el grupo bancos, porque sin navegador esas pruebas se saltan y
    `--fail-on-skipped` tumbaba el job. Corrige un defecto del plan r2.
- **Constructor:** Codex (opción B) en los dos commits.
- **Errores de plan**, documentados en notas.md:
  - el uso de `toHaveKey(clave, mensaje)` obligó a rehacer como r2;
  - la exclusión del grupo bancos que faltaba en ci.yml dio lugar a r3.
- **Revisión:** Opus aprobó r3 y aprobó el PR completo en el slug de solo evidencia `workflow-token-sha-evidencia`
  (revision-1.md). La revisión de r2 por sí solo repetía objeciones que el r3 ya resolvía.
- **Verificación sobre a5dd735:** suite sin el grupo bancos 1116 pasados; PHPStan OK; Pint OK; fuzzer 0.
  El universal-pattern-detector analizó 0 archivos (observación de Opus: no aporta evidencia).
  FINAL-REMOTO OK (run de bancos 47319780246, lanzado a mano: ci.yml no dispara ese workflow).
- **Zona sensible:** excepción de César del 4-dic (Copilot 402, Gemini sin cuota). La confirmación con Gemini queda
  pendiente.
- **Pendiente:** merge (dev-8e). Después: compuerta 3 del #21 cumplida; carril de runners hospedados con
  COMPOSER_GH_TOKEN; estabilizar BotonEstadosNavegadorTest.
