# Reporte del constructor — import-semantica-py

Commits locales (rama feature/import-semantica-py, sin push):
- 624c1ab Tarea 1: extra `importer` (pyproject/uv.lock idénticos a la referencia), conftest, ir_validation, corpus `relations_objeto.json` + esperados.json.
- acf7307 Tarea 2: security_tagger.
- 288eb54 Tarea 3: synthesizer + tests/importer_resumenes.py.
- 44a5f1e Tarea 4: overlay.py + llm.py.
- ce90c10 Tarea 5: api.py, cli.py (import-ir), README.

Tests: copiados literalmente del plan (coinciden byte a byte con la referencia). Rojo registrado con --rojo antes de cada implementación.
Verificación final sobre ce90c10: sync, ruff, format, mypy, bandit, pytest (306 passed, 0 skipped), pip-audit — todo salida 0.
Escáneres: red-team-fuzzer 0 ALTO/0 MEDIO; universal-pattern-detector 0 ALTO/0 MEDIO, 13 BAJO (olores de tamaño/switch, sin corregir: el plan solo pide corregir altos).

Desviación respecto de la referencia (una línea, dentro del plan):
- api.py: `Content-Length` se valida con `isascii() and isdigit()`. `str.isdigit()` acepta dígitos Unicode (`²`) e `int("²")` lanzaba ValueError ⇒ 500; el plan pide 413 para un Content-Length no numérico.

Pendientes / riesgos:
- `tests/Generador/Importador/ValidadorIrTest.php` itera esperados.json: el caso `relations_objeto.json` debería fallar en PHP hasta que el carril 1 corrija `relations: {}` (el plan lo anticipa). No pude correrlo: este worktree no tiene `vendor/`.
- CI de data-py del scaffold fallará al recoger los tests del importador sin `--all-extras` (intencional según el plan; carril 6).
- Pytest dio 306 passed sin skip (la referencia decía 305 + 1 skip preexistente): no investigado, no afecta al carril.
