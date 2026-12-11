# Carril 6 — xeon-python-reparar (29-nov)

Unidades de usuario rotas desde que se quitó Python 3.12 del sistema (26-nov) y desde el reinicio del 28-nov.

## Hecho (operación, sin cambios de código salvo el test de la tarea 2 de ci-notificador-400)

- **Herramientas de uv** (`ruff`, `claude-swap`, `fonttools[woff]`, `azure-cli`): reinstaladas con
  `uv tool install --reinstall --managed-python --python 3.12`. Ahora usan el Python 3.12 que gestiona uv
  (`~/.local/share/uv/python/cpython-3.12.15…`), así que un cambio del Python del sistema ya no las rompe.
  `uv tool list` ya no da «Failed». `ruff 0.17.6`, `cswap 0.26.0`, `azure-cli 2.93.0`, `fonttools 4.69.1`.
- **Origen de claude-swap:** se reinstaló la misma versión (0.26.0) que había. Los metadatos del dist-info antiguo
  apuntan a `github.com/realiti4/claude-swap`; los hashes de los archivos del paquete son idénticos a los de la
  instalación anterior (difieren solo los dos lanzadores de `bin/`, porque cambió la ruta del intérprete). Copia del
  dist-info viejo en `~/.local/share/uv/tools-respaldo-20261129/`.
- **cswap-tablero:** activo. Fallaba con `can't find window: 0` porque tmux tiene `base-index 1`; se cambió el objetivo
  `-t "$S:0.0"` por `-t "$S"` en `~/.local/bin/cswap-tablero` (copia del original en el respaldo). Ese archivo no está
  versionado: lo distribuye `~/Dev/personal/configsync` (manifest.conf); falta llevar el cambio allí.
- **cswap-auto: DETENIDO Y DESHABILITADO a propósito.** Arrancó bien, pero `cswap list` dice que las 3 cuentas guardadas
  tienen el refresh token muerto («re-login needed»). Rotar a una de ellas dejaría sin sesión a las sesiones de Claude
  que están corriendo. Se rehabilita con `systemctl --user enable --now cswap-auto` cuando César haga el re-login.
- **Podador:** el script legítimo es el commit `13d858e` (rama `feature/antigravity-podador-worktrees` de
  `buguenocesar92/ci-xeon`; solo existía en local: se publicó la rama, sin PR). Worktree estable en
  `~/.local/share/ci-xeon/podador` (detached en 13d858e), instalado con su propio `instalar-podador.sh` en modo
  **SECO** y con el timer a diario 04:15 (antes cada hora). Sus 7 pruebas unitarias pasan.
- **Test:** `comprobar-unidades.sh` + `tests/test-comprobar-unidades.bats` (carril ci-notificador-400, tarea 2).

## Por qué el podador quedó en seco

La pasada en seco (14:35) marca 247 worktrees como podables (45,5 GiB), 126 de ellos con directorio real, incluidos
worktrees municipales (`~/Dev/muni/...`, `~/ai-worktrees/*-graneros-*`) de carriles que otras sesiones pueden querer
todavía, más 1.491 archivos de `~/.claude/projects` (2,7 GiB) a cuarentena y la purga de 9 lotes de cuarentena
(3,9 GiB). Usó 9,3 GB de memoria en su pico, con el slice del usuario cerca del tope. Las reglas del podador son
prudentes (rama integrada, limpio, sin proceso, más de 6 h inactivo), pero borrar trabajo de las sesiones
municipales desde un carril personal no me toca. Activarlo en real es decisión de César:
`PODADOR_SECO=0 ~/.local/share/ci-xeon/podador/instalar-podador.sh`.

## Pendiente de César

- Re-login de las cuentas de Claude y `cswap add`; luego rehabilitar `cswap-auto`.
- Decidir si el podador pasa a modo real (y si debe excluir `~/Dev/muni` y los worktrees municipales).
- `claude-swap` 1.2.0 disponible (se dejó la 0.26.0 que había: subir de versión mayor no era parte de la reparación).
