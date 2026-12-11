# credenciales-graneros — org-ghcr-credenciales-graneros-r2 (10-dic)

- Rama bugfix/ghcr-organizacion-r2 sobre develop 1cdd855: 3b0c1f1 (cherry-pick -x de e8dc60a: compose a ghcr.io/graneros-municipalidad
  + ImagenOrganizacionTest), be56006 (el test lee desde la raíz con dirname y guardia de glob vacío; SHA-256 del plan).
- Revisión Claude Opus: APROBADO (revision-1).
- PR #115 a develop (Graneros-Municipalidad/credenciales-graneros), con la advertencia «no mergear a main hasta confirmar que
  la imagen existe y el VPS la lee». Sin merge (zona sensible infra/Docker).
- CI: Pint y PHPStan 8 verdes; «composer audit» rojo por avisos nuevos de laravel/framework y nesbot/carbon (ajeno al cambio),
  así que Pest quedó skipped. Detalle en bloqueo.md. El rojo del caso del compose se demostró con grep, no con Pest local.
- Push: el worktree no tenía el pin local de strix-guard (archivo excluido); se copió el del checkout principal, igual al hash
  vigente de los 33 repos municipales (restaura el escáner, no lo salta).
