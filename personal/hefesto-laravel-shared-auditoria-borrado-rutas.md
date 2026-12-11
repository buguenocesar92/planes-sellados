# hefesto-laravel-shared: rutas de evidencia validadas (2-dic)

- PR #12 https://github.com/buguenocesar92/hefesto-laravel-shared/pull/12 (bugfix/claude-auditoria-borrado-rutas → develop), head 42c5181. Zona sensible (privacidad).
- Qué: `RutaDeEvidencia` es la única puerta de validación (forma, prefijo `prefijo_evidencia` y raíz del disco). `Bitacora::desvincular()` valida todas las rutas antes de borrar y no sale del disco. La retención salta y reporta al titular con una ruta inválida en vez de abortar tras propagar. La supresión ARCOP valida antes de tocar el maestro y deja la solicitud en trámite si falla. Consentimientos y solicitudes validan al guardar. CHANGELOG.
- Construcción: MiniMax (T1–T6) se cortó en 150 turnos y luego por 429; sonnet cerró. Un endurecimiento extra de MiniMax (canonizar el prefijo: enlace simbólico dentro del prefijo) quedó fuera del plan, apartado en `git stash` ("fuera-de-plan: canonizacion del prefijo"). Candidato a carril propio.
- Evidencia: r1 y r2 se invalidaron por errores del orquestador (PHPStan local y detector con --with-semgrep pedidos por mí; el r2 re-ejecutó comandos de MiniMax ajenos al plan). En el r3 solo van comandos literales del plan. APROBADO de Claude (opus); Codex no estaba en la cadena efectiva.
- CI 3/3 pass, headRefOid = HEAD. Control manual OK. PR marcado listo.
- Pendiente: merge (coordinador). procedencia espera esto para rebasarse.

## Auditoría de procesos MiniMax (3-dic, regla de César)
Constructor: MiniMax-M3 construyó las Tareas 1–6 (commits 1168133…42c5181, 2-dic 03:45–03:50). El log de esa corrida se
sobrescribió con un reintento a las 04:05 que solo dio 429 (`construccion-1.log` se reescribe en cada ronda 1: evidencia
del proceso perdida; la del código está en verificacion.txt y en git). El constructor Claude solo corrió la verificación final.
- a) Push: ningún `git push` ni `gh pr` en los logs del constructor; el reflog local no registra push desde este worktree.
  La rama llegó a develop por PR del orquestador (#12). Cumple.
- b) Docker: 0 apariciones en verificacion.txt (r1, r2, r3) ni en el log; el plan no tiene «## Docker permitido». Cumple.
- c) Evidencia: inicio=fin en los tres slugs (30/30, 14/14, 11/11); 0 `CARGA_MAX`, `SKIP_PREPUSH` o `--no-verify`. Cumple.
- d) Ramas: el reflog de HEAD solo muestra `fix/auditoria-borrado-rutas` y desprendimientos a la base `9681df1` (sellado
  del orquestador). El diff contra la base solo toca `src/Privacidad/*`, sus tests, `config/privacidad.php`,
  `composer.json` y `CHANGELOG.md`. MiniMax dejó trabajo fuera de plan **sin commitear** (canonización del prefijo); quedó
  en `stash@{0}` y no se integró. Cumple.
- e) Arnés: sin cambios atribuibles al constructor. `~/.config-claude/hooks/guard-bash.sh` tiene mtime 2026-12-01 20:26, antes de cualquier corrida de MiniMax de estos carriles (la primera, 2-dic 02:4x). Los commits de la skill posteriores (2-dic 05:58 y 3-dic 13:53, «zonas sensibles…» e integración de compuertas) son de otras sesiones y posteriores a las corridas. Ningún log del constructor menciona la skill ni los hooks.
