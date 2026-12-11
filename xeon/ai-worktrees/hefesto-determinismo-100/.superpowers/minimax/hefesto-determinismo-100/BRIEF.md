# Brief: hefesto-determinismo-100

## Objetivo
Capa determinista de la skill, sin LLM:
- estado y locks con Redis, y disco de respaldo;
- cuota por dominio (personal/muni);
- rondas con freno a los 3 intentos;
- mantenimiento systemd SIN activar;
- tests/run-all.sh.

## Archivos acotados
- scripts/determinista/{estado,cuota,ronda}.sh
- scripts/determinista/mant/*.sh + systemd/*.{service,timer}
- tests/det-*.bats, tests/run-all.sh
- Existentes, solo: SKILL.md, tests/aislar.bash, scripts/contexto/semaforo-lib.sh (1 línea condicional)

## Invariantes
- Si Redis cae, se usa disco. REDIS_URL solo del entorno, nunca en logs ni en archivos.
- Sin modelos. ronda.sh llama a verificar.sh, no lo reemplaza.
- Dominio solo personal|muni. Perfil por realpath.

## No tocar
CLAUDE.md, settings.json, sesion, verificar.sh, carga-segura, strix-guard, pre-push,
ci-github.sh, fusionar.sh, ~/.gitconfig*, ~/.bashrc, ~/.zshrc y .git/hooks.
Sin push, merge, PR ni systemctl enable/start.

## Estado y siguiente paso
- Estado: plan r1 escrito.
- Siguiente: construir T1 → T5 con TDD; máximo 3 rondas.
