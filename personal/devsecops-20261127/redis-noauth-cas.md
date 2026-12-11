# redis-noauth-cas (2026-11-28)

## Hallazgo
- `docker-compose.prod.yml` (autonomo, no se combina con el base; README-despliegue.md:23): Redis con `--requirepass "$$REDISCLI_AUTH"`
  y REDISCLI_AUTH en el entorno, asi que el healthcheck SI autentica. Pero `["CMD","redis-cli","ping"]` no exige PONG:
  redis-cli sale con 0 aunque el servidor responda NOAUTH/WRONGPASS. Falso sano posible (healthcheck efectivo confirmado con
  `docker compose -f docker-compose.prod.yml config`, variables placeholder).
- `docker-compose.yml` (desarrollo): Redis sin clave y sin healthcheck. No se toca (alcance acotado por dev-6f). La linea 135 citada es `image: redis`.
- Fuera de alcance, anotado: `.github/workflows/ci.yml:67,214` usa `--health-cmd="redis-cli ping"` en Redis sin clave (sin impacto).

## Prueba en vivo (contenedor efimero, --memory 512m, ya borrado)
| sonda | con clave | sin clave (NOAUTH/WRONGPASS) |
|---|---|---|
| vieja `redis-cli ping` | rc=0 | rc=0 (falso sano) |
| nueva `redis-cli ping \| grep -q PONG` | rc=0 | rc=1 |

## Cambio
Rama `bugfix/healthcheck-redis-noauth-20261128`, commit a246895: healthcheck `["CMD-SHELL", "redis-cli ping | grep -q PONG"]`
(clave por REDISCLI_AUTH, nunca `-a`) + test nuevo en `tests/Feature/RedisDeProduccionTest.php`.
Test: rojo con el compose viejo (verificar.sh --rojo, 1 failed), verde con el nuevo (3 passed); DockerComposeDesarrolloTest verde.
Escaneres: red-team-fuzzer y universal-pattern-detector, 0 hallazgos.

## Flujo
Plan sellado (slug redis-noauth), constructor haiku (MiniMax sin sonda concluyente), revisor gemini (provisional) y confirmado por claude/opus.

## Pendiente: push bloqueado
`git push` lo rechazo el hook strix-guard por falsos positivos `generic-api-key` en archivos que NO toca el diff:
`.agents/skills/laravel-best-practices/rules/config.md:35`, `.claude/skills/laravel-best-practices/rules/config.md:35`,
`tests/Feature/EscaladaDeRolesTest.php:120` (detalle: ~/Dev/informes/strix-guard/2026-11-28/redis-noauth-cas-secretos.txt).
No se esquivo. Sin push y sin PR. Worktree: ~/ai-worktrees/redis-noauth-cas (commit local listo). Hay que revisar/allowlistear esos 3 hits
(ver memoria strix-guard pin desactualizado) y luego: push + `gh pr create -R muni-graneros/cas-graneros --base develop`.
