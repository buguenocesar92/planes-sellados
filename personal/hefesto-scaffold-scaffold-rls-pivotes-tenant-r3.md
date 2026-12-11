# hefesto-scaffold · scaffold-rls-pivotes-tenant-r3 (10-dic-2026)

- Rama `fix/import-emisores-datos`, PR #268 a develop (abierta, sin merge: zona sensible RLS/tenant).
- Merge normal de origin/develop f61ce626 (Laravel 13.46) → 3f36100f; luego 3 commits:
  - ba30a763: soloDelTenantActual() agrupa los where del llamador (orWhere ya no alcanza filas de otro tenant).
  - 4646b6dd: upsert del pivote solo con $update === [] (insert); cualquier lista se rechaza.
  - 53aaae04: valores de baja entropía en CredencialesModeloTest y huella de d34ec432 justificada en .gitleaksignore.
- Plan sellado en ronda 3 (Opus sin objeciones). Revisión Opus: APROBADO. CI GitHub 19/19 verde en 53aaae04.
- Pendiente: confirmación de otra casa y merge. Ojo: la PR `gitleaks-huellas-sinteticas` de otro agente agrega
  huellas al mismo `.gitleaksignore` y al test que fija la lista: chocarán; quien fusione segundo resuelve.
