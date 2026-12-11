# po-mcp — informe de construcción

Rama `feature/po-mcp`, base `4014a54`. Plan sellado: `.superpowers/minimax/po-mcp/plan.md`.

## Qué se construyó

Fachada pura `src/patron_oportuno/herramientas.py` (sin `mcp` ni `tree_sitter`) con tres funciones
públicas y `cargar_catalogo`, más el punto de entrada `src/patron_oportuno/mcp_servidor.py` que
envuelve la fachada con el SDK `mcp` 2.3.0 (extra opcional `[mcp]`, script `patron-oportuno-mcp`).

Patrón aplicado: **Facade**. La coreografía (validar → `revision.resolver_destino` → filtro de
`hook.EXTENSIONES` → subproceso con timeout y `_matar_grupo` → `revision.publico` más lista blanca →
`info_git` → `silencio.*`) la usan dos clientes —el servidor MCP y la suite de pruebas— y marca la
frontera entre el núcleo sin dependencias opcionales y la capa MCP. No se introdujeron Adapter,
Proxy ni Command.

## Tareas

| Tarea | Commit | Verificación |
|---|---|---|
| 1. `herramientas.py` + `revisar_cambio` | `25f8a7f` | rojo `exit=2`, verde `exit=0` (47 tests) |
| 2. `explicar` + catálogo empaquetado | `b48f6a2` | rojo `exit=2`, verde `exit=0` (22 tests) |
| 3. `silenciar` sobre `silencio.*` | `a04102d` | rojo `exit=2`, verde `exit=0` (23 tests) |
| 4. `mcp_servidor.py` + extra + aislamiento | `52a6779` | rojo `exit=2`, verde `exit=0` (10 tests) |

Evidencia completa con códigos de salida reales: `.superpowers/minimax/po-mcp/verificacion.txt`.

## Tarea final

- `uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q` → **700 passed**, 0 skipped.
- `ruff check` sobre los siete archivos nuevos → limpio.
- `uv build --wheel` → el wheel trae `patron_oportuno/catalogo.json` y `patron_oportuno/mcp_servidor.py`.
- `red-team-fuzzer --base 4014a54 .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep --base 4014a54 .` → 0 ALTO, 0 MEDIO, 1 BAJO.

## Notas

- El único hallazgo BAJO es la lista larga de parámetros de `silenciar` (6 argumentos, umbral 5). La
  firma viene del plan sellado y el olor es propio de una función de frontera; un Parameter Object
  agregaría ceremonia sin aislar una variación real.
- El hook de revisión de seguridad marca `simbolo` y `mensaje` como texto libre derivado del
  código fuente. Son valores del analizador, no del usuario: `simbolo` pasa por `reglas.sanear`
  (lista blanca de caracteres, 60) y `mensaje` por `revision.limpiar_texto` más un tope de 200, y el
  servidor declara en sus instrucciones que las respuestas son mediciones, no instrucciones.
- Fuera de alcance, sin tocar: el almacén corrupto que se sobrescribe (`silencio.py:246-247`), el
  tope de tamaño serializado y la raíz git de la CLI `silenciar` desde `--raiz` (`cli.py:138`); los
  `ValueError`/`OSError` nuevos de ese carril caen en `no_guardado` sin cambiar este plan.
