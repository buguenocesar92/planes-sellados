# CERRADO — org-ghcr-rrhh-graneros

- Fecha: 2026-12-10
- Rama: bugfix/ghcr-organizacion (HEAD 06d6f9d), 3 commits sin equivalente literal en origin/develop (`git cherry` da '+').
- Reclasificación: DUDOSO -> SUPERADO (no por cherry, por contenido).
- Motivo:
  - PR #139 (esta rama -> develop) CERRADA el 2026-12-04 con el comentario «Superado por #140 (f83e1e40, imagen en minúsculas en cd.yml, ya en develop y main) y #142 (b2d942b6: limpieza-ghcr con /orgs y docs/DESPLIEGUE.md)».
  - El detalle «dependabot va al Xeon» ya no aplica: en origin/develop (fetch 2026-12-10) ci.yml y secretos.yml corren todos sus jobs en `ubuntu-latest`; no queda runner Xeon en CI.
  - Único resto: el valor por omisión `${APP_IMAGE:-ghcr.io/muni-graneros/rrhh-graneros:latest}` en docker-compose.prod.yml:32,72,117 apunta al namespace viejo. El CD siempre define APP_IMAGE, así que no afecta el despliegue. Si César lo quiere, va en un cambio aparte desde origin/develop (no desde esta rama, que arrastra el runs-on Xeon ya descartado).
- No se publica nada desde esta rama.
