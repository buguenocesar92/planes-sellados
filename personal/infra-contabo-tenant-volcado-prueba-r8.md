# infra-contabo: tenant-volcado-prueba-r8 (PR #83)

- Fecha: 2026-12-04. Rama `feature/tenant-volcado-retiro`, HEAD `3a3e3b8`, contra `main` (behind 0).
- `ba14350`: el bucket del retiro es exactamente `hefesto-retiro` en tres sitios: `validar.yml`, `acciones.sh` y README.
- `3a3e3b8`: `estado.json` guarda `listado_bytes` y `manifiesto_bytes`.
  - verify falla con `listado_truncado` o `manifiesto_truncado` si el tamaño no coincide.
  - Si faltan los campos, falla cerrado con `estado_invalido`.
- r7: solo evidencia. Se rehízo porque maté por error un verificar.sh de r6 que estaba corriendo.
- Revisión, con base `0f91deb`:
  - Codex, ronda 1: pidió registrar el cierre del guion. Corregido.
  - Codex, ronda 2 (revision-2): su única objeción fue que el detector analizó 0 archivos.
  - Opus (revision-3): APROBADO final.
- Excepción autorizada por dev-8e: `universal-pattern-detector` no cubre shell ni yml.
  - Es una limitación de la herramienta, igual que en #80 y #84.
  - La evidencia sustituta es shellcheck en local y en Lint, más la suite bats completa en CI, ambos registrados con verificar.sh.
- CI: los 3 jobs en pass.
