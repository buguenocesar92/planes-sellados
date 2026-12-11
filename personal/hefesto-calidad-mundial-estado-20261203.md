# Hefesto calidad mundial — estado al pausar (3-dic-2026, ~16:30)

Pausa por orden de César (vía dev-8e/Brain): la cuota de Claude va a seguridad e inventario. Nada corriendo de este
carril: reintentos de crítica de las 16:50 y construcción encadenada cancelados; ningún Codex ni MiniMax lanzado.
Se retoma solo cuando Brain lo avise.

## Carriles

### #210 pos-bitacora-ancla-r2 (hefesto-scaffold, zona sensible)
- Worktree `~/ai-worktrees/hefesto-pos-ancla`, rama `feature/pos-bitacora-ancla-r2` (sin commits sobre `7e7e74fb`).
  `vendor/` rehecho con `composer install` propio (3-dic).
- Plan `.superpowers/minimax/pos-bitacora-ancla-r2/plan.md` **sin sellar**. Aplicadas las objeciones de 6 críticas
  de Opus. Ya trae: `## Datos de cliente: no`; las citas a `ci.yml` y `tools/aplicar-motor-db.php` sin forma
  `archivo:línea` (para no enviar contraseñas de prueba al crítico); el commit con `git -c core.fsmonitor=false commit
  --only` (pre-commit activo); el final remoto con los 6 jobs obligatorios por nombre y 2 en skipping declarados.
- Para retomar: sellar con crítica de otra casa (Gemini/Copilot/DeepSeek, **nunca** Opus ni `=0`), dentro de
  `flock /run/user/1000/critica-gemini.lock`, con `COPILOT_CUENTA=buguenocesar92 COPILOT_ARQUITECTO_MODEL=auto`.
  Script: `scratchpad/criticas-en-serie.sh` (de la sesión) o `sellar-ancla-r2.sh`.
- Constructor: **Codex** (`codex-construye.sh`), no sonnet ni MiniMax. Revisa Gemini; confirmación de otra casa.
- r1 (`feature/pos-bitacora-ancla`, ce70b736/bad5e331, MiniMax): solo referencia. Auditoría a)–e) limpia.
- Pendiente para el informe a dev-6d: POS-1 agrega `terminal_id` a CAMPOS → `anclaFila()`/`concurrenciaFila()` con
  `'terminal_id' => null`.
- Sin Actions (billing): ni push ni final remoto.

### movimiento-cierre-defecto (hefesto-laravel-panel-base, zona sensible por aislamiento de tenant)
- Rama `bugfix/claude-movimiento-cierre-defecto` (410aa4b, d3787b8, MiniMax), verde en local, sin push.
- Sellado sin crítica (DeepSeek sin cuota). Falta la re-crítica post hoc con Gemini sobre
  `.superpowers/minimax/movimiento-cierre-defecto-critica/plan.md` (copia + marcador; `registro.md` con sha256 del
  sellado `06b25d8a…` y de la copia `92fd2f20…`). Si objeta algo real: rN construido por Codex.
- Al volver Actions: push, PR a main, final remoto; revisar con Gemini/Codex y confirmación de otra casa. Al pedir el
  merge, listar los jobs obligatorios y mostrarlos en pass. Auditoría a)–e) limpia.

### onboarding-acciones-sha (hefesto-laravel-onboarding, no sensible)
- Worktree `~/ai-worktrees/onboarding-acciones-sha`, rama `bugfix/claude-acciones-por-sha` desde `35ce3e2`.
- Plan escrito, **sin sellar**: fija checkout v7.0.1, setup-node v7.2.0 y setup-php 2.40.0 por SHA + guarda en
  `tests/js/ci-workflow.test.mjs` (probado en copia: rojo 3 fallos, verde 8/8). Constructor previsto: MiniMax.

## Bloqueos comunes observados
- Crítico de Gemini: copia `~/.gemini` (1,5 GB) a `/tmp` por corrida; con ráfagas se agotó la cuota de `/tmp`
  (pasado a dev-8e/dev-74). Enfriamientos de flota de Gemini, Copilot (modelo `gpt-6.1-sol` no ofrecido) y DeepSeek
  (HTTP 402).
- Freno de secretos de DeepSeek: falsos positivos por contraseñas de prueba de CI en fragmentos citados.

## Herramienta tocada
- `~/Dev/reports/personal/herramientas/tests-del-plan.py` acepta ahora bloques ```js/```mjs/```ts además de ```php.

## Regla nueva al retomar (Brain vía dev-8e, 4-dic)
- **Nunca** envolver `sellar`/`criticar` con `flock /run/user/1000/critica-gemini.lock`: `criticos.sh` ya toma el
  candado; el envoltorio externo autobloquea (espera 900 s → «ocupado»). `scratchpad/criticas-en-serie.sh` usa
  `flock "$L"`: quitarlo antes de relanzar.
- Excepción temporal (agy sin sesión, Copilot sin respuesta, DeepSeek 402): crítica de Codex registrada +
  `ARQ_CRITICA_PLAN=0`, con veredicto literal anexado, objeciones incorporadas ANTES de sellar y la línea
  «agy sin sesión, 4-dic» en el plan.
- 4-dic: comprobado que no había ningún flock propio en espera (los presentes eran de otros carriles).
