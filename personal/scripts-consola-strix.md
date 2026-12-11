# scripts — consola-strix (consola de consolidación de seguridad)

**Fecha:** 2026-10-24 · **Rama:** `feature/claude-consola-strix` (worktree, base `cc5e2d0`) · **Estado:** APROBADO (sin push/merge)

## Qué es
CLI `consola-seguridad/` que consolida por proyecto los artefactos de Strix
(`informes/strix-guard/<fecha>/<repo>.json`) con los de MiniMax/CVE-Watcher
(`reports/cve_audit_<entidad>_<repo>_*.md`): MD por repo + índice por entidad.
Desacoplada del código de strix-guard (que no está en main). Motor masivo = MiniMax.

## Resultado
- 6 commits locales (T1–T5 + corrección de seguridad `0ce8117`).
- pytest 23/23, bats 11/11, ruff y shellcheck limpios (verificados de forma independiente).
- Invariantes con test: separación muni/personal, entidad ambigua → sin-clasificar,
  secretos nunca en el consolidado, NO VERIFICADO si el scan no terminó, idempotencia.

## Observaciones del arquitecto (no bloquean)
1. `consolidar.py:567-570`: si `--scan` falla/omite TODOS los repos, consolida lo viejo y sale 0. Debería salir != 0.
2. `consolidar.py:562`: la interfaz `strix-guard repo <ruta>` y `RAIZES_POR_ENTIDAD` (~/Dev/muni, ~/Dev/personal) no están testeadas (strix-guard no está en main).
3. `cli.bats:852`: el test 8 acepta cualquier exit 1; conviene afinar a que el mensaje mencione strix-guard.
4. `consolidar.py:723`: no limpia `.md` de corridas previas; un INDICE-sin-clasificar.md viejo podría quedar stale.

## Pendiente de César
- Push/merge de la rama (decisión suya).
- Revocar la API key de Anthropic filtrada en el historial de Codex.
