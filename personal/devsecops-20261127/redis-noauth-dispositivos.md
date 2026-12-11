# redis-noauth-dispositivos: la sonda de redis exige PONG

Repo: muni-graneros/dispositivos-graneros
Worktree: /home/cesar/ai-worktrees/redis-noauth-dispositivos
Rama: bugfix/healthcheck-redis-pong-20261128 (desde origin/develop 6ba6cf9)

## Diagnóstico
- `redis-cli` sale con 0 aunque Redis responda NOAUTH o WRONGPASS, así que el healthcheck daba `healthy` sin autenticar.
- Confirmado con `docker compose --env-file .env.example -f docker-compose.yml -f docker-compose.prod.yml config`
  (placeholders, sin tocar contenedores): la configuración efectiva de producción conserva la sonda sin PONG.
- El compose base también lleva ACL (`redis_acl`) y el mismo comando, así que el arreglo va en los dos.

## Cambios (commits locales, sin push)
- 3182269: `docker-compose.yml` y `docker-compose.prod.yml` añaden `| grep -q PONG`. Test extendido en
  `tests/Unit/RedisEndurecidoTest.php` (mismo test, sin archivo nuevo).
- 78982f9: `docs/redis-acl.md` muestra la sonda igual que el compose. Va más allá del plan literal, para que la
  documentación no contradiga lo desplegado.

## Verificación
- `./vendor/bin/pest tests/Unit/RedisEndurecidoTest.php`: 15 passed (86 assertions), revisado en esta sesión.
- Rojo previo al cambio en las dos variantes del dataset (según el constructor).
- Sonda: sin clave, clave incorrecta y clave correcta dan 1, 1 y 0 respectivamente (según el constructor).
- Evidencia del constructor: `.superpowers/minimax/redis-pong-dispositivos/verificacion.txt`.

## Constructor y revisor
- Constructor: MiniMax (`minimax-construye.sh` bajo `carga-segura`; la sonda de cuentas dio saldo).
- Revisor: NO completo. Codex APROBADO sin hallazgos, pero provisional porque el diff toca `docker-compose*.yml`
  (zona sensible). Gemini está vetado en muni por la regla común, Copilot no opera con la cuenta muni-graneros
  (`gh copilot` rc=1), y la clave de la API de Claude responde «Invalid API key».

## Pendiente
- Push y PR a develop NO hechos. La confirmación de zona sensible sigue pendiente: hace falta una segunda casa de
  revisión (Copilot o Claude con clave válida) antes de publicar.
- Sin CI relanzado, sin tocar contenedores, sin merge.
- Sin probar en contenedor real: la sonda se validó con un Redis desechable del constructor, no en el Xeon.
