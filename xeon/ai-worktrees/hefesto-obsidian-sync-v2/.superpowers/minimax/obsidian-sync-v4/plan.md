# Plan: obsidian-sync-v4 (sigue a obsidian-sync-v3 con la rama aplastada en un solo commit)

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync-v2`, rama `feature/obsidian-sync-v2` (desde `origin/develop`).

## Por qué un slug nuevo y qué base tiene
- Bloqueo literal: «930cb13e contiene la IP real de infraestructura municipal en tests/Generador/ObsidianSyncTest.php; la rama
  nunca se publicó y empujarla tal cual la publicaría en un repo de Hefesto» (dev-8c, 2-dic 04:05). Decisión del coordinador,
  opción (b): aplastar en local `930cb13e` + `94f2f367` en un solo commit antes del primer push.
- Aplastado en `ea64dc4a` con `git reset --soft bb95449c` y un commit nuevo. `git diff 94f2f367 ea64dc4a` sale vacío: el árbol es
  idéntico. `git log -p origin/develop..HEAD | grep -c -F -f <ip.txt>` da 0. El respaldo local `respaldo/obsidian-sync-v2-pre-squash`
  (94f2f367) no se empuja nunca.
- La evidencia de `obsidian-sync-v3` apunta a commits que ya no están en la rama, así que este slug empieza desde cero.
- **Base de sellado: `bb95449c`** (`930cb13e~1`, comprobado). Se sella con `git checkout --detach bb95449c` y se vuelve a la rama
  con el árbol limpio. El código de `generador/` (`d699be4d`, `290775a2`) es el mismo que ya aprobaron `obsidian-sync`,
  `obsidian-ajustes`, `obsidian-ocultos` y `obsidian-fix-*`.
- Crítica del plan: `ARQ_CRITICA_PLAN=0`. Solo cambia literales de un test: no toca auth, datos personales, pagos, infra ni el
  Sanitizador. Si hiciera falta reconstruir, se trata como sensible y lo hace Claude (haiku/sonnet), nunca MiniMax.

## Reglas de carga (2-dic, César)
Nada de carga en el Xeon: ni docker, ni la suite completa, ni PHPStan completo. Solo el test puntual por `~/bin/carga-segura`.
PHPStan, la suite y gitleaks completos los corre el CI del PR en GitHub.

## Diagnóstico
- `tests/Generador/ObsidianSyncTest.php` tenía fixtures con forma de clave (`API_KEY=` con 16 caracteres literales y un token `sk-`
  de 24) que gitleaks y strix-guard detectan. No eran secretos reales.
- El test del Sanitizador usaba como muestra de `ip_privada` una IP real de infraestructura municipal. Ese literal no se escribe en
  ningún comando, log ni commit: está en una sola línea de
  `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/ip.txt`.
- `generador/Obsidian/Sanitizador.php:21` (token `sk-…`), `:23` (credencial `api_key=…`) y `:25` (`ip_privada`, que incluye CGNAT
  100.64/10) deben seguir redactando los valores nuevos: no se toca el Sanitizador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es reemplazar literales por dos funciones auxiliares del test y una IP de muestra.

## Tarea 1 — ObsidianSyncTest con fixtures armados en ejecución y muestra de IP CGNAT de documentación

Ya está construida en `ea64dc4a`. Archivo único: `tests/Generador/ObsidianSyncTest.php`.
1. `obsClaveFalsa()` devuelve `'API_'.'KEY='.str_repeat('x', 16)` y `obsSkFalso()` devuelve `'sk'.'-'.str_repeat('y', 24)`. El test
   del Sanitizador las usa en lugar de los literales, y la lista de `not->toContain` usa `str_repeat('x', 16)` y `obsSkFalso()`.
2. La muestra de `ip_privada` es `100.64.0.10` (CGNAT genérica; se queda así).
3. Aceptación: el test sigue verde; siguen apareciendo `[REDACTADO:credencial]`, `[REDACTADO:token]` y la redacción de la IP, y los
   valores no sobreviven. Ni el repo ni la historia de la rama contienen la IP de `ip.txt`.

Verificación (cada comando debe salir con 0):
`bash $S/verificar.sh obsidian-sync-v4 1 '~/bin/carga-segura obs-v4-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php'`
`bash $S/verificar.sh obsidian-sync-v4 1 '! git grep -q -F -f /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/ip.txt'`
`bash $S/verificar.sh obsidian-sync-v4 1 '! git log -p origin/develop..HEAD | grep -q -F -f /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/ip.txt'`

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-sync-v4 final 'gitleaks detect --no-git --source tests/Generador --no-banner'
bash $S/verificar.sh obsidian-sync-v4 final 'red-team-fuzzer .'
bash $S/verificar.sh obsidian-sync-v4 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh obsidian-sync-v4 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
El último lo corre el arquitecto tras el primer push y el PR a develop. P es el número del PR, y el GH_TOKEN de la cuenta
buguenocesar92 va en línea delante de `bash`. Exige todo pass o skipping y headRefOid = HEAD.

## Fuera de alcance

- Cualquier cambio en `generador/`, en otros tests o en la configuración de gitleaks/strix-guard.
- `origin/feature/obsidian-sync` (la rama vieja, que ya contiene la IP): lo decide César, y no se toca ni en local ni en el remoto.
- Merge a main.

PLAN_LISTO
