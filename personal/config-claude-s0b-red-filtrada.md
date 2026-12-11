# config-claude: s0b-red-filtrada (29-nov)

Aprobado en la ronda 3 por Claude (Fable 5.2). Rama `feature/s0b-red-filtrada` en `~/ai-worktrees/config-claude-s0b-red`, a partir de S0. Commits 2086723..3583422. Sin push ni merge.

- Modo opcional `ARQ_CONSTRUCTOR_RED=filtrada`:
  - el sandbox queda sin red propia (`--unshare-net`) y con un `--tmpfs /run`, que tapa los sockets unix del host: resolved, tailscaled, avahi y cups;
  - el constructor sale solo por un proxy CONNECT a través de un socket unix y socat.
- El proxy acepta únicamente el puerto 443 exacto hacia destinos públicos. Niega:
  - loopback, LAN, CGNAT/Tailscale, link-local y multicast;
  - IPv6 que lleva una IPv4 dentro (mapeada, NAT64, 6to4, compatible);
  - las IP del propio host.
- Además, el proxy:
  - valida el destino una sola vez y no vuelve a resolverlo (sin DNS rebinding);
  - admite 64 túneles a la vez, con el cupo reservado sin carrera;
  - cierra el túnel tras 300 s sin tráfico en ninguno de los dos sentidos;
  - escribe una bitácora saneada y sin cabeceras;
  - muere junto con su proceso padre (PDEATHSIG).
- Falla cerrado en estos casos:
  - no hay socat o python;
  - la ruta del socket es demasiado larga;
  - la bitácora no se puede abrir.
- `socat` se canonicaliza con realpath y entra al comando como argumento, no como texto.
- Verificación: 375 tests bats, sin skips; shellcheck, py_compile y los dos escáneres salen 0.
- Rondas:
  - Ronda 1 (Codex): seis cambios.
  - Ronda 2: MiniMax sin saldo (402), sin cambios. El plan v3 lo rehízo el arquitecto.
  - Ronda 3: la construyó Claude sonnet, porque MiniMax seguía sin saldo.
- Pendiente:
  - Encenderlo por omisión: lo hace el runner de Studio, en S2.
  - Un 503 por tope se registra como `permitido` (observación menor, sin corregir).
  - Riesgo residual: exfiltración hacia un host público por el puerto 443 y NAT de retorno del router.
- El merge a la skill viva lo decide César, junto con S0.
