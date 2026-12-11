# hefesto-scaffold — obsidian:sync (2026-11-27)

Rama local `feature/obsidian-sync` (worktree `~/ai-worktrees/hefesto-obsidian-sync`), sin push. Slugs aprobados por Antigravity
(gemini-4-argon-high), salida 0: `obsidian-sync`, `obsidian-ajustes`, `obsidian-ocultos`.

- `./scaffold obsidian:sync [--vault] [--dominio] [--dry-run|--apply] [--json] [--github] [--estricto]`: fichas por dominio con
  frontmatter estándar, zona HEFESTO:AUTO + notas humanas preservadas, 4 MOCs < 1.500 tokens (estimación chars/3), archivado sin
  borrar, enlaces rotos, auditoría de secretos/PII, git neutralizado. Hook no bloqueante tras `new`/`add` (solo con OBSIDIAN_VAULT_PATH).
- Bóveda real: 159 fichas (hefesto 114, muni 39, infra 6), 0 enlaces rotos, segunda corrida 0 cambios.
- Migración: `ecosistema-obsidian.timer` desactivado; `Generado/` → `~/Dev/_archivo-20261127/`; `Proyectos/` por dominio en
  `*/Documentos/`; IP SQL CAS redactada; hook `contexto-ecosistema.sh` y `CLAUDE.md` global apuntan a 00-MOCs.
- Pendiente: push/PR a develop; timer diario de obsidian:sync tras el merge; hallazgos aceptados (contacto de los CV, RUT de
  ejemplo 12345678-x en la doc CAS); hooks en import/module/schema:compile cuando lleguen a develop.

## Cierre de rama (28-nov)

Revisiones de cierre (correctitud, fallos silenciosos, seguridad) → 5 carriles, todos construidos por MiniMax y aprobados por Antigravity en la 1.ª ronda, integrados en `feature/obsidian-sync`:
- obsidian-fix-sec: RCE por lazy fetch de git (GIT_NO_LAZY_FETCH, entorno saneado), cuerpo de llave privada, patrones de secretos, UTF-8 inválido, marcadores neutralizados.
- obsidian-fix-esc: frontmatter unicode/CRLF, sin MOVER entre dominios, carpetas symlink, E/S chequeada, `--estricto` antes de escribir, `conflictos` y ok=false en JSON.
- obsidian-fix-clasif (decisión de César): dueño desconocido o sin origin = excluido salvo `incluir`; veto fijo muni-kit/Codelco.
- obsidian-fix-restos: nota symlink = conflicto, archivo ilegible nombrado, nombre no UTF-8 no rompe JSON.
- obsidian-fix-avisos: `advertencias` (git roto no pisa la nota, raíz inexistente, manifiesto truncado, fallos de gh y tope 500).

Verificación integrada: Pest 602 aserciones sin fallos, PHPStan 8 OK, pint OK. Bóveda real: 163 sin cambios, 0 conflictos, 0 enlaces rotos; advertencia única: ~/Dev/oss no existe.
Pendiente: push/PR a develop (CI de Hefesto en pausa + autorización de César), timer diario tras merge, OBSIDIAN_VAULT_PATH.
