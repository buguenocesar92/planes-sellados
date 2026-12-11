# infra-contabo: ci-tests-reales-r7 (PR #82)

- Fecha: 2026-12-04. Fusionado en `main` (`38a30d33`). HEAD de la rama: `a86a7d8`.
- Carril:
  - `993da24`: las guardas fallan con `TESTS_REALES=1`; `saltar_o_fallar` en `tests/ayudante.bash`.
  - `fefa78c`: el job «Tests (bats)» descarga Caddy y cloudflared por digest, habilita user namespaces y exporta `TESTS_REALES=1`.
  - `cac800b`: islas.bats en `unshare -rn`.
  - `2d81347`: el Caddy real busca `portal.hefesto-studio.cl`. El apex y www quedan reservados con 404, porque desde #77 van por Cloudflare Pages.
  - `a86a7d8` (r7): 10 guardas con `skip` directo (docker, coolify, firewall y vpn-acceso-firewall) pasan por `saltar_o_fallar`. El test estático ahora las detecta.
- Revisiones:
  - Codex, revisión independiente: CAMBIOS en r6 (las 10 guardas), corregido en r7 y luego APROBADO sin hallazgos.
  - Opus: confirmación APROBADO.
- Merges de main limpios: `d1b8469`, `1c3238e` y `c46d60b`.
- CI: los 3 jobs en pass. En el log no hay ningún skip de docker, imagen ni unshare.
- Incidencia: maté por PID dos Codex colgados sin cuota (no eran verificar.sh).
