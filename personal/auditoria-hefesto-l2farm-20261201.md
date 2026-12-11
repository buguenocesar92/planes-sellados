# Auditoría l2farm (1-dic-2026)
Rama y commit auditados: `origin/main` @ `7669d48` (worktree `~/ai-worktrees/auditoria-20261201/l2farm`) · Stack: Python 3 + OpenCV/mss/pydirectinput, servidor MCP stdio (`mcp_server/server.py`) · Qué hace: bot de autofarm por visión para Lineage 2 Interlude (lee las barras de la pantalla y pulsa teclas en la ventana del juego, en Windows), más un servidor MCP para calibrar perfiles desde Claude Code · Toca: auth no · cobro no · datos personales no (salvo lo que salga en las capturas de pantalla)
Alcance leído: `mcp_server/server.py` completo, validación de rutas y carga YAML en `src/l2farm/config.py`, `src/l2farm/input.py` (envío de teclas y control de foco), `.mcp.json`, `.gitignore`, README; barrido de secretos en todo el historial (58 commits) · No se leyó: `vision.py`, `state_machine.py`, `runner.py`, `capture.py` en detalle, `tools/calibrar.py`, tests.

Superficie de ataque: **no relevante**. No abre puertos, no usa red, no ejecuta comandos ni maneja credenciales. El servidor MCP corre por stdio para el propio usuario. No hay hallazgos de seguridad explotables.

## Hallazgos

### [BAJA] L2-1 Las capturas son de pantalla completa y pueden guardar otras ventanas en `logs/`
- Categoría: seguridad (privacidad local)
- Dónde: `mcp_server/server.py:88-93` (`capturar_ventana` → `save_capture(..., Path("logs"))`); el README dice que la captura es de la pantalla, no de la ventana, y que «si otra ventana tapa al juego, se fotografía esa»; las paradas de seguridad también guardan una captura en `logs/`.
- Vector: no hay atacante. Si al disparar una parada o una llamada MCP la ventana del juego está tapada (correo, gestor de contraseñas, un chat), esa imagen queda en `logs/` y la herramienta MCP la entrega al modelo. `logs/` está en `.gitignore`, así que no llega al repo.
- Test que lo reproduce (pytest): con un `WindowLocator` falso cuyo `is_foreground()` da `False`, llamar a `capturar_ventana(profile)` y comprobar que lanza `ToolError` en vez de escribir un PNG en `logs/` (hoy lo escribe).
- Arreglo sugerido: en `_frame`, rechazar la captura en vivo si el juego no está en primer plano (mismo control que `input.py:59`).

## Por confirmar
- `config.py:81-83` rechaza rutas absolutas y `..` en las plantillas, pero no resuelve enlaces simbólicos dentro de la carpeta del perfil. Solo permitiría leer un PNG fuera de esa carpeta, poniendo un enlace en el propio repo: impacto nulo en la práctica.

## Lo que está bien (breve)
- Sin secretos en árbol ni historial.
- El servidor MCP confina `profile` e `image` al cwd después de resolver los enlaces (`server.py:40-48`, `Path.resolve()` + `is_relative_to`) y nunca envía teclas.
- YAML con `yaml.safe_load` y modelos pydantic estrictos (`config.py:226`); las rutas de plantillas no admiten rutas absolutas ni `..` (`config.py:81-83`).
- Las teclas solo se envían con `--live` y si el handle del juego está en primer plano (`input.py:57-59`); dry-run por defecto.
- Riesgo no técnico: el propio README advierte que automatizar puede violar los términos del servidor del juego y terminar en baneo. Es decisión del usuario, no un defecto del código.
