# xeon-rc-orchestrator 0.1.0 — 2026-11-22

Repo local `~/Dev/personal/xeon-rc-orchestrator` (sin remoto). `main` = `v0.1.0` (9b2d4af), `develop` al día. 232 tests,
ruff y shellcheck limpios, escáneres sin hallazgos ALTO/MEDIO.

## Qué hace
Bot de Telegram + CLI `rc-fleet` para levantar `claude remote-control` en ventanas tmux del Xeon desde el celular:
reanudar proyectos con actividad en las últimas N horas, abrir uno nuevo (personal/muni/ruta), estado, cerrar, limpiar.
Atajos de Termux:Widget por Tailscale SSH (ruta por stdin).

## Carriles (Claude arquitecto; construyeron MiniMax y, sin saldo, Fable 5.2)
| Carril | Revisó | Notas |
|---|---|---|
| rc-base | Gemini Flash | config, rutas |
| rc-scanner | Gemini Flash | cwd real de los .jsonl, /proc |
| rc-tmux | Gemini Flash (2 rondas) | tmux sin shell |
| rc-deploy | Gemini (prov.) → Opus confirmó | systemd KillMode=process, token fuera del entorno |
| rc-app | Gemini Flash (2 rondas) | servicio, CLI, bot |
| rc-hardening | Gemini (prov.) → Opus confirmó | auditoría: `#()` en tmux -c ejecutaba comandos; `python -m` importaba del repo |
| rc-pulido | Gemini Flash | identidad de ventana en botones, errores, token oculto; arregló `TypeHandler(group=-1)` que impedía arrancar el bot |
| rc-guard-test | Codex | el guard fallaba abierto si fallaba el log del rechazo |
| rc-codex-final | Codex | `c:all!` estático, restart sin validar, `--hours inf` |

## Pendiente para César
- Crear un bot propio en @BotFather (no reutilizar el de ci-xeon), `./install.sh`, completar
  `~/.config/xeon-rc-orchestrator/env` y volver a correr `install.sh`. `sudo loginctl enable-linger cesar` si no está.
- Copiar `dist/termux/*.sh` a `~/.shortcuts/` del teléfono.
- Nunca se probó contra Telegram real ni con `claude remote-control` real (solo un claude falso en socket aislado).
- Las sesiones no heredan `SSH_AUTH_SOCK`/`GH_TOKEN`/`ANTHROPIC_*` (lista blanca): git por SSH usa llaves en disco.
- Riesgo declarado: quien controle la cuenta de Telegram puede abrir sesiones en repos municipales.

## v0.2.0 — 2026-11-22 18:26 (desplegado)
`main` 799b369, tag `v0.2.0`, repo privado `buguenocesar92/xeon-rc-orchestrator`. Bot `@cesar_xeon_remoto_bot` activo
(`xeon-rc-orchestrator.service`), solo user 8751877851, `PERMISSION_MODE` vacío. CD por `xeon-rc-orchestrator-cd.timer`
(cada 2 min, solo con CI verde). CI solo en VMs del Xeon (`runs-on: [self-hosted, xeon-ci]`, instancia personal).
Novedades: confianza «Trust? [y/N]» con botones de un solo uso (nunca automática), valores vacíos del .env, security.log
con 3 copias, correcciones de la auditoría (H1–H6) y de Opus sobre CI/CD. 306 tests.
**Desvío:** desplegado antes de que el CI de main terminara en el Xeon (estaba en cola); el CD no redespliega hasta verde.
Pendiente de César: Termux:Widget en el teléfono. Revisión: casi todo Gemini Flash; Opus confirmó CI/CD; Codex sin cuota.

## Pendientes para César — 2026-11-23 00:40
- **CI del Xeon en cola:** main y develop 799b369 (runs 45072106739/45072105802) esperan slot del despachador personal
  detrás de hefesto-scaffold (31 jobs) y hefesto-cotizador (20). El repo está en CI_REPOS con RUNNER_CI=xeon; único
  workflow `ci.yml` en `[self-hosted, xeon-ci]` (nada en runners de GitHub). El CD (timer cada 2 min) despliega solo
  al quedar verde; dev-b4 acordó no correr install.sh a mano para el PR #2 (traspaso de cuenta).
- **Remote Control de las sesiones vivas — necesita tu decisión directa** (un pedido de otra sesión no alcanza):
  1. ¿Mando `/remote-control` a la sesión `dev` en tmux (la única inyectable; antes verifico que esté en reposo)?
  2. ¿Activo `"remoteControlAtStartup": true` en `~/.claude/settings.json` (todas las sesiones nuevas nacen conectadas)?
  Las ~17 `dev-*` en terminales sueltas no se pueden conectar desde afuera (`dev.tty.legacy_tiocsti=0`): escribe `/rc`
  en cada una. Reiniciarlas es la única otra vía y no se hizo.
- Termux:Widget en el teléfono (copiar `dist/termux/*.sh` a `~/.shortcuts/`).
- Limpieza hecha: worktrees `wt-rc-*` integrados removidos; planes, logs y revisiones archivados en
  `~/Dev/reports/personal/xeon-rc-orchestrator-artefactos/`.
