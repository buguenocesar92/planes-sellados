Se ha completado la revisión de la implementación de MiniMax para el plan `po-fusion-final` (Ronda 1 de 4), contrastando el plan sellado contra el diff, los commits, los archivos modificados y el registro en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-integracion/.superpowers/minimax/po-fusion-final/verificacion.txt).

### 1. Cumplimiento de criterios de aceptación y corrección
- **Fusión de ramas**: Los SHAs de `feature/po-extractor-python` (`21e8a75`) y `feature/po-hook-flanco` (`f4203cf`) se verificaron y fusionaron con commits `--no-ff` en español, quedando ambos como ancestros en `HEAD`.
- **Resolución de conflictos en [pyproject.toml](file:///home/cesar/.local/share/ai-worktrees/po-integracion/pyproject.toml)**: Se conservaron las tres gramáticas fijadas (`tree-sitter-php==0.25.1`, `tree-sitter-typescript==0.23.2`, `tree-sitter-python==0.25.0`), los scripts (`patron-oportuno = "patron_oportuno.cli:main"`), el extra `dev = ["pytest>=8", "ruff==0.12.12"]` con su comentario justificativo y la versión `0.1.0`.
- **Resolución de conflictos en [cli.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/src/patron_oportuno/cli.py)**: Incorpora los 4 subcomandos (`medidas`, `revisar`, `hook`, `diagnostico`). Todo el despacho de extracción pasa exclusivamente por `lenguajes.extractor_para`. No existen variables `extraer` ni diccionarios `_EXTRACTORES`.
- **Enrutamiento perezoso en [lenguajes.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/src/patron_oportuno/lenguajes.py)**: Despacha `.ts`, `.tsx` (con `partial(..., tsx=True)`), `.py` y por defecto `php.extraer`. La importación de extractores es estrictamente diferida dentro de `extractor_para`, garantizando que importar el módulo no cargue `tree_sitter` ni gramáticas innecesarias.
- **Hook y línea base multilenguaje en [hook.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/src/patron_oportuno/hook.py) y [flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/src/patron_oportuno/flanco.py)**:
  - `EXTENSIONES` incluye `.php`, `.py`, `.ts` y `.tsx`.
  - `excluida()` descarta archivos de pruebas en Python y TypeScript (`test_*.py`, `*_test.py`, `*.test.ts`, `*.spec.ts`, `*.test.tsx`, `*.spec.tsx`) y declaraciones de tipos (`*.d.ts`).
  - Importación diferida de `extractor_para(Path(rel))` cuando no se inyecta extractor.
- **Mitigación de condición de carrera en mediciones obsoletas**: Dentro de `bloquear()`, tras `aplicar_flanco()` e inmediatamente antes de `guardar()`, se valida con `os.stat(follow_symlinks=False)` el `st_ino`, `st_mtime_ns` y relectura con `leer_fuente` comprobando el prefijo SHA-256 (`medicion.sha_contenido`). Si difiere o falla, descarta la mutación, registra `medicion_vieja` y devuelve `""`.
- **Actualización de versión a `0.1.0`**: Sincronizada en [pyproject.toml](file:///home/cesar/.local/share/ai-worktrees/po-integracion/pyproject.toml), [__init__.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/src/patron_oportuno/__init__.py), [plugin.json](file:///home/cesar/.local/share/ai-worktrees/po-integracion/plugin/.claude-plugin/plugin.json) y validada en [test_medir.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/tests/test_medir.py).
- **Ajuste en pruebas heredadas**: [test_flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/tests/test_flanco.py) actualizó su caso a `frag_sent = 6` respetando la calibración previa de `reglas.py`, el cual se mantuvo intacto.

### 2. Calidad de las pruebas
- [tests/test_fusion_final.py](file:///home/cesar/.local/share/ai-worktrees/po-integracion/tests/test_fusion_final.py) implementa en su totalidad los 17 casos previstos en el plan, cubriendo aislamiento de importaciones en subprocesos, gramática TSX, detección de mediciones obsoletas con igual `mtime`, reemplazo atómico de inodo, borrado y preservación de línea base sin falsos positivos.
- Los tests previos de la integración, Python y Hook se conservaron íntegros (suite total: 315 tests pasando).

### 3. Seguridad y alcance
- **Seguridad**: No hay credenciales ni secretos en el código; no hay inyección de comandos en subprocess (se usa lista de argumentos y delimitador `--` en llamadas a Git); no hay path traversal; `red-team-fuzzer` reportó 0 ALTO y 0 MEDIO; `universal-pattern-detector` arrojó 0 ALTO y 0 MEDIO (los 14 BAJO corresponden a olores de código documentados y explícitamente fuera de alcance).
- **Alcance**: No se tocaron módulos fuera de los definidos (`reglas.py`, `predictor.py`, `typescript.py`, `medir.py`, `linea_base.py`, corpus o docs de medición permanecen intactos).

VEREDICTO: APROBADO
