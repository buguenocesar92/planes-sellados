# hefesto-scaffold — v6-gateway-go (aprobado 2026-11-13)

- **Rama:** `feature/antigravity-v6-gateway-go` (worktree `/tmp/ai-worktrees/hefesto-scaffold-antigravity-v6-gateway-go`), 13 commits sobre `origin/develop` `0169748`. Sin push ni PR.
- **Qué entrega:** `gateway-go/`: proxy de borde `hefesto-gw` con lista de IP, límite de tasa, Bearer, firma HMAC con caché anti-repetición y JWT de Cloudflare Access (todos los factores configurados deben pasar; sin ninguno configurado no arranca); imagen distroless; workflow `gateway-go.yml`.
- **Quién hizo qué:** plan Claude (Fable); construcción Antigravity / Gemini (3 rondas); revisión Codex (ronda 1: 4 cambios; ronda 2: aprobado provisional); confirmación Claude Opus (ronda 3: 3 cambios; ronda 4: aprobado). Copilot sin cuota; DeepSeek sin saldo.
- **Verificación final:** `go test -race -count=1 ./...` en los cinco paquetes, `go vet`, build, `actionlint`, `red-team-fuzzer` y `universal-pattern-detector` en 0.
- **Defectos corregidos durante la revisión:** descargas del JWKS sin freno cuando la primera falla; desbordamiento al limitar el cuerpo en HMAC; tests débiles del proxy y de los logs; purga del límite de tasa y de la caché anti-repetición que recorría todo el mapa en cada petición (amplificación de denegación de servicio); advertencia de `HEFESTO_GW_LISTEN` en contenedor.
- **Observación para un carril posterior:** con el tope de claves del límite de tasa lleno, los clientes nuevos legítimos reciben 429 hasta 10 minutos; mitigación posible: agrupar IPv6 por /64.
- **Pendiente:** push y PR a `develop` (después de L1 y L2); en Contabo no hay Cloudflare Access, así que ese factor queda sin uso allí.
