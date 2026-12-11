### Revisión de Implementación contra el Plan (`po-licencia`)

#### 1. Cumplimiento de Criterios de Aceptación

- **Tarea 1 — LICENSE, NOTICE y metadatos:**
  - `LICENSE`: Creado como copia exacta de Apache-2.0 con sha256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` ([LICENSE](file:///home/cesar/.local/share/ai-worktrees/po-licencia/LICENSE#L1-L202)).
  - `NOTICE`: Texto íntegro según el plan, con `Copyright 2026 Hefesto` y la delimitación explícita excluyendo el corpus de terceros (`corpus/fuentes/`, `corpus/fuentes/licencias/`) y el catálogo de `Refactoring.Guru` ([NOTICE](file:///home/cesar/.local/share/ai-worktrees/po-licencia/NOTICE#L1-L11)).
  - `pyproject.toml`: Declara `license = "Apache-2.0"` y `license-files = ["LICENSE", "NOTICE"]` conforme a PEP 639 ([pyproject.toml](file:///home/cesar/.local/share/ai-worktrees/po-licencia/pyproject.toml#L8-L9)).
  - `plugin/.claude-plugin/plugin.json`: Declara `"license": "Apache-2.0"` manteniendo inalterada la versión `0.1.0` ([plugin.json](file:///home/cesar/.local/share/ai-worktrees/po-licencia/plugin/.claude-plugin/plugin.json#L4)).
  - Tests unitarios implementados fielmente según el plan en [tests/test_licencia.py](file:///home/cesar/.local/share/ai-worktrees/po-licencia/tests/test_licencia.py#L1-L30).

- **Tarea 2 — README: licencia y limitaciones:**
  - `README.md` (`## Estado`): Viñeta agregada citando la licencia Apache-2.0, `LICENSE`, `NOTICE` y condiciones de terceros ([README.md](file:///home/cesar/.local/share/ai-worktrees/po-licencia/README.md#L14-L15)).
  - `README.md` (`## Limitaciones de la medición`): Nueva sección ubicada antes de `## Seguridad` documentando: (1) etiquetador único humano y que Copilot/Gemini son contrastación con IA, (2) los 14 casos en disputa referenciando `docs/revision-corpus-2026-11-17.md`, y (3) la calibración de umbrales con corpus PHP y precisión en Python referenciando `docs/medicion/comparacion-lenguajes.md` ([README.md](file:///home/cesar/.local/share/ai-worktrees/po-licencia/README.md#L127-L139)).
  - Tests de verificación implementados según el plan en [tests/test_readme_licencia.py](file:///home/cesar/.local/share/ai-worktrees/po-licencia/tests/test_readme_licencia.py#L1-L18). Las pruebas existentes de [tests/test_readme.py](file:///home/cesar/.local/share/ai-worktrees/po-licencia/tests/test_readme.py) permanecen en verde.

#### 2. Calidad de Tests y Verificaciones

- Los tests evalúan aserciones concretas (hash SHA256 de licencia, claves exactas en toml/json, exclusión textual en NOTICE, estructura y posicionamiento de secciones en el README).
- El archivo de verificación refleja la secuencia de TDD: fallos esperados en rojo (`exit=1`) seguidos de ejecuciones en verde (`exit=0`).
- Validación adicional del wheel empaquetado con `License-Expression: Apache-2.0`.
- Suite global completa ejecutada (903 tests pasados), `ruff` limpio, y escáneres estáticos de seguridad (`red-team-fuzzer` y `universal-pattern-detector`) sin hallazgos sobre el diff contra `ef42cc6`.

#### 3. Seguridad y Límites de Alcance

- Sin riesgos de inyección, IDOR, SSRF o exposición de secretos.
- No se realizaron publicaciones ni modificaciones a repositorios remotos.
- El corpus, el catálogo de patrones y las etiquetas se mantuvieron sin cambios, respetando los límites de alcance del plan.

VEREDICTO: APROBADO
