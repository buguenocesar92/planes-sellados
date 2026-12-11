# Reporte apex-pages-guarda (constructor)

Commits locales: c1796ef (T1), aee7e76 (T2), 1995f41 (T3). Sin push ni PR.

## Notas
- T1 ya venía commiteada de una pasada anterior; T2 venía con cambios sin commitear (vars.yml, defaults, validar.yml y
  tests nuevos). Esos cambios estaban hechos antes de esta sesión, así que NO hay registro de su rojo previo para T2
  en verificacion.txt. El rojo de T3 sí está (`--rojo`, 4 pruebas fallando).
- Plan pedía `tests/islas-rol.bats`: no existe. Usé isla-portal-tunel, islas, borde, documentacion-desfasada,
  isla-calify y firewall-cloudflare (los que leen group_vars/contabo/vars.yml).
- Tests existentes ajustados al subdominio, ninguno borrado: tests/isla-portal-tunel.bats (TRANSICION ignora
  solo_vpn; dominio portal.*; apex/www reservados; sin redirección), tests/islas.bats (redirecciones [] y fixture
  portal_minimo en el subdominio). Ejemplos docs/islas-portal-{preparacion,corte}-ejemplo.yml actualizados; en el
  corte, portal.hefesto-studio.cl vuelve a reservarse (ya no lo sirve ninguna isla).
- Límite documentado (corrección 5 de la crítica): islas_apex_corte_aprobado es barrera operativa, no control de
  identidad; no se afirma en tests que `-e` esté bloqueado más allá de lo que T1 prueba.

## Para el CI (no corrido en local por la regla del Xeon)
yamllint, ansible-lint, make shellcheck, make secretos, make test completo.
Corrí en local solo los bats puntuales de las tareas; en final registré red-team-fuzzer y
universal-pattern-detector (0 hallazgos; el segundo analizó 0 archivos: sus extensiones no cubren este repo).
