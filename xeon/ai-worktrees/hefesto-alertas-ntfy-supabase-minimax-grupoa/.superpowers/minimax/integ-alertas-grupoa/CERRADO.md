# CERRADO — integ-alertas-grupoa (duplicado)

- Fecha: 2026-12-10
- Motivo: rama `feature/minimax-integracion-grupoa-alertas` persigue el mismo objetivo (restore.py con confirmación,
  sha256 de files.tar.gz antes de escribir, ensayo de restauración real, catálogo) que
  `feature/integracion-ensayo-6dic` (worktree `hefesto-alertas-ntfy-supabase-integ`), que tiene tres rondas de
  revisión de otra casa y la objeción final ya corregida (`88a872b`). `git cherry` contra `origin/develop` NO la da
  por integrada: no se cierra por integración sino por duplicado, para no publicar dos implementaciones rivales.
- Qué lo cubre: plan `integ-alertas-ntfy-supabase-r4` sobre `feature/integracion-ensayo-6dic` (PR a develop, zona
  sensible, sin merge hasta confirmación).
- Lo único propio de esta rama que no está en la otra (puerto libre del Postgres efímero, `docs/CONTRATO.md`,
  permisos del volumen de adjuntos) queda como mejora opcional para un plan aparte; no se pierde: la rama local
  y su worktree se conservan.
