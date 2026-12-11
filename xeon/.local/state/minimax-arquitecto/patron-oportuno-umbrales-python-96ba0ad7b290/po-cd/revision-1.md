### Revisión de Implementación: Plan `po-cd` (Ronda 1 de 4)

Se revisó la implementación realizada por MiniMax contrastando el diff completo contra el plan sellado ([plan.md](file:///home/cesar/.local/state/minimax-arquitecto/po-cd-bb246f621356/po-cd/plan.md)), el registro de commits ([log.txt](file:///home/cesar/.local/state/minimax-arquitecto/po-cd-bb246f621356/po-cd/log.txt)), la lista de archivos ([archivos.txt](file:///home/cesar/.local/state/minimax-arquitecto/po-cd-bb246f621356/po-cd/archivos.txt)) y el archivo de verificación ([verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-cd/.superpowers/minimax/po-cd/verificacion.txt)).

---

#### 1. Tarea 1: `scripts/cd_deploy.sh` y `tests/test_cd_deploy.py`
- **Permisos y cabecera**: [cd_deploy.sh](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L1-L38) es ejecutable (`chmod 0755`), define `set -euo pipefail`, `umask 077` y la cabecera completa documentando reglas, códigos de salida y el comando de rollback manual sin automatismos.
- **Entorno y constantes**: Exporta `DBUS_SESSION_BUS_ADDRESS` hacia un socket inexistente (para evitar que `gh` espere el llavero del entorno gráfico) y `GIT_TERMINAL_PROMPT=0`. Los valores por defecto para `PO_CD_REPO`, `PO_CD_DATOS`, `PO_CD_ESTADO` y `PO_CD_PYTHON` coinciden exactamente con la tabla contractual.
- **Aislamiento de git**: Toda interacción sobre el checkout pasa por `g()` con `-c core.hooksPath=/dev/null -c core.fsmonitor=false`.
- **Flujo de 16 pasos**:
  1. Candado `flock -n 9` sobre `$ESTADO/cd.lock` dentro de directorio con permisos `0700` antes de invocar `gh` o `git` ([L147-L153](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L147-L153)).
  2. Directorio temporal con `trap 'rm -rf "$TMP"' EXIT` y comprobación estricta de binarios requeridos (`gh git uv python3 tar timeout`) saliendo con código 1 ([L156-L163](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L156-L163)).
  3. Token obtenido únicamente en variable en memoria vía `gh auth token --user` ([L166-L169](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L166-L169)), sin escribirse en disco ni transmitirse en avisos.
  4. Extracción del SHA de `main` en GitHub con `python3 -I` y validación de formato `^[0-9a-f]{40}$` ([L174-L192](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L174-L192)).
  5. Salida limpia previa si el commit ya está en `desplegado` o `fallido` ([L195-L204](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L195-L204)).
  6. Consulta y filtrado de corridas del CI con `python3 -I` asegurando `event == "push"`, `head_branch == "main"`, `head_sha == $SHA` y tomando la corrida más reciente ([L211-L248](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L211-L248)).
  7. Comprobación del checkout local: en rama `main` y limpio en archivos versionados (`g status --porcelain --untracked-files=no`), saliendo con código 3 si está sucio u en otra rama ([L251-L262](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L251-L262)).
  8. Fetch con refspec explícito `+refs/heads/main:refs/remotes/origin/main`, comprobación de SHA remoto y `merge-base --is-ancestor HEAD $SHA` saliendo con código 4 si hay commits locales propios ([L265-L278](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L265-L278)).
  9. Preparación de `venv.<sha12>`, detección de estados inconsistentes y purga de intentos previos huérfanos ([L281-L292](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L281-L292)).
  10. Construcción e instalación aisladas estrictamente desde `git archive` del SHA hacia `$TMP/src`, invocando `uv venv` y `uv pip install "$TMP/src[mcp]"`; ante fallo limpia el venv, marca `fallido` y sale con código 5 ([L302-L314](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L302-L314)).
  11. Prueba de humo completa: verificación de `--help` en binarios CLI y MCP con `timeout 60`, creación de repo git efímero sin hooks ni firma GPG, ejecución del hook en `--modo avisar` con `CLAUDE_PLUGIN_DATA` temporal y desvinculando `PATRON_OPORTUNO_MODO`, y validación del JSON devuelto con `hookSpecificOutput.hookEventName == "PostToolUse"`. Ante fallo limpia, marca `fallido` y sale con código 5 ([L320-L375](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L320-L375)).
  12. Adelanto del checkout local exclusivamente con `g merge --quiet --ff-only $SHA` (sin recurrir a `reset`, `stash`, `checkout` ni `clean`) ([L380-L383](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L380-L383)).
  13. Conmutación atómica del symlink relativo con `ln -sfn "$NOMBRE" "$DATOS/venv.enlace"` y `mv -T "$DATOS/venv.enlace" "$DATOS/venv"` migrando de directorio real a symlink si corresponde ([L388-L402](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L388-L402)).
  14. Persistencia atómica de `desplegado` y `anterior`, eliminando `fallido` ([L405-L407](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L405-L407)).
  15. Poda restringida a carpetas con patrón `^venv\.([0-9a-f]{12}|previo)$`, preservando la versión activa y la versión anterior ([L410-L422](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L410-L422)).
  16. Notificación vía `avisar-telegram "patron-oportuno: desplegado <sha7>"` y terminación con código 0 ([L426-L430](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/cd_deploy.sh#L426-L430)).
- **Tests**: [test_cd_deploy.py](file:///home/cesar/.local/share/ai-worktrees/po-cd/tests/test_cd_deploy.py) replica exactamente el bloque especificado en el plan, cubriendo los 27 casos de prueba (CI no verde, filtros de workflow, reintento rojo mandatorio, detección de sucios, aislamiento de hooks de git y de settings de Claude).

---

#### 2. Tarea 2: `scripts/install_cd.sh` y `tests/test_install_cd.py`
- **Permisos y robustez**: [install_cd.sh](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/install_cd.sh) cuenta con permisos ejecutables (`chmod 0755`), `set -euo pipefail` y rechaza rutas con espacios saliendo con código 2 antes de cualquier acción en disco ([L23-L28](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/install_cd.sh#L23-L28)).
- **Validación del script ejecutable**: Comprueba que `$REPO/scripts/cd_deploy.sh` exista y sea ejecutable, saliendo con código 1 sin instalar unidades ni invocar `systemctl` si no lo es ([L32-L36](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/install_cd.sh#L32-L36)).
- **Generación de unidades**: Genera `patron-oportuno-cd.service` y `patron-oportuno-cd.timer` en `$HOME/.config/systemd/user` con permisos `0644`, parámetros de entorno y timers idénticos a los requeridos ([L40-L67](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/install_cd.sh#L40-L67)).
- **Activación e idempotencia**: Ejecuta `daemon-reload`, `enable --now` y configuración no bloqueante de linger con fallback informativo ([L69-L82](file:///home/cesar/.local/share/ai-worktrees/po-cd/scripts/install_cd.sh#L69-L82)). No toca `settings.json`.
- **Tests**: [test_install_cd.py](file:///home/cesar/.local/share/ai-worktrees/po-cd/tests/test_install_cd.py) replica idénticamente los 4 tests unitarios exigidos por el plan.

---

#### 3. Seguridad, Verificaciones y Alcance
- **Seguridad**: Sin inyecciones de shell (parámetros entrecomillados y pasados vía `sys.argv`), sin fugas de credenciales (el token de GitHub nunca se imprime ni se almacena en disco), umask restrictivo (`077`), directorio de estado `0700` y ejecución hermética de git sin hooks locales (`core.hooksPath=/dev/null`).
- **Verificaciones**: En [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-cd/.superpowers/minimax/po-cd/verificacion.txt) constan las fases en rojo iniciales (exit 1), las fases verdes (exit 0) con `ruff` y `shellcheck` limpios, y la verificación final completa con los 897 tests de pytest en verde, ruff sin hallazgos, shellcheck sin observaciones, `red-team-fuzzer` con 0 hallazgos y `universal-pattern-detector` con 0 hallazgos.
- **Alcance**: No se modificaron archivos del core (`src/`), ni flujos de GitHub Actions, ni configuraciones de usuario de Claude. Solo se agregaron los 4 archivos contractuales más los registros de evidencia bajo `.superpowers/`.

VEREDICTO: APROBADO
