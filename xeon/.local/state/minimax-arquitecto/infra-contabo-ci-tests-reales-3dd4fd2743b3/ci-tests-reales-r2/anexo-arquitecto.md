
## Bloqueo de CI (2-dic, 05:17)
- GitHub Actions de la cuenta personal no arranca jobs (facturación; lo decide César). PROHIBIDO correr o registrar
  cualquier comando con `gh pr checks`, `gh run` o el final remoto: lo corre el arquitecto cuando vuelva el CI.
  Termina tareas, verdes puntuales y escáneres; luego PARA y deja en reporte.md que falta el final remoto.

## Revisión (2-dic)
- revisar/confirmar los corre el arquitecto con CLAUDE_ARQUITECTO_MODEL=opus y CLAUDE_REVISOR_MODEL=opus (sin caída a
  sonnet). El constructor no corre revisar ni confirmar.

## Pendiente declarado por nombre (coordinador, 3-dic)
Fuera de alcance, pero reporte.md debe listarlos en una sección «Tests que pueden no correr en ningún lado» (con el
motivo del skip, sin tocarlos):
- tests/vpn-acceso-kernel.bats «núcleo: con el bloque de before6.rules nada de IPv6 entra por wg0 y el IPv4 del administrador sigue igual» (NAT_NO_DISPONIBLE / SIN_IPV6)
- tests/vpn-acceso-kernel.bats «núcleo (control negativo): sin el bloque, si wg0 tuviera IPv6 se llegaría al 22 por IPv6» (SIN_IPV6)
- tests/vpn-acceso-kernel.bats «núcleo (V-3): la sesión abierta de un par degradado sobrevive al cambio de reglas hasta que el rol la corta» (sin conntrack)
- El único `skip "sin age…"/"sin zstd…"` de tests/*.bats (nómbralo con archivo y test).
