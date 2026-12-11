# patron-oportuno — po-mcp (22-nov)

- `herramientas.py` (Facade, sin importar mcp ni tree_sitter): `revisar_cambio` (subproceso `python -I -m patron_oportuno revisar`, timeout que mata el grupo, raíz fijada al arrancar, campos en lista blanca), `explicar` (catálogo empaquetado con respaldo al repo), `silenciar` (escribe solo en dir_datos).
- `mcp_servidor.py` con `MCPServer` (mcp==2.3.0, extra `[mcp]`), script `patron-oportuno-mcp`.
- Construyó MiniMax; aprobó Antigravity (Flash). 700 tests. Humo propio: las 3 tools responden; `../../etc/passwd` → `fuera_de_raiz` (llega como resultado normal, no `is_error`).
