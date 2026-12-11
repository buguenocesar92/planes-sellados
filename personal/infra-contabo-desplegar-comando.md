# infra-contabo · desplegar-comando (A: esquemas, contrato y migración) — aprobado 29-nov

- Rama local del worktree infra-contabo-desplegar-comando, HEAD e2289d4 sobre a318168, sin push.
- Entrega: validador `scripts/hefesto-esquema.py` + `schemas/isla-v1`; contrato `schemas/graduacion-v1` (health{puerto,ruta},
  compuerta_e2e{commit,resultado,suites}) + `ficha-isla-v1` + `scripts/hefesto-graduacion.py` con 4 fixtures;
  migración de las islas de Contabo a `islas/<slug>.yml` (lista idéntica a a318168, barrido de 27 bats), `bin/hefesto`.
- smoke.cmd ahora es argv sin shell; respaldo.conteos solo nombres de tabla → ajuste pendiente en firma-canales,
  tablero-costo y restauración (carril desplegar-smoke-argv).
- Suite: 11 rojos conocidos con evidencia en la base (entorno: visudo, OpenSSH, OpenSSL, redis, age real).
- Constructor: MiniMax (rondas 1-2). Revisión: Claude Opus ronda 1 (CAMBIOS), Fable ronda 2 (APROBADO).
- No entrega `hefesto desplegar` completo: lo completan desplegar-comando-b (asignar, --solo-preparar, --proyecto,
  motor_destino) y el carril --aplicar/--cortar (encargo.json, Cloudflare).

## desplegar-comando-b — aprobado 29-nov
- HEAD 2a6f446 sobre e2289d4, sin push. hefesto-desplegar.bats 25/25; compuerta de suite con 11 rojos conocidos.
- Entrega: volcado.motor_destino ↔ volcado.formato (VOLCADO_FORMATO_DISTINTO), isla declara motor (omisión postgres);
  `hefesto asignar` con flock; `desplegar --solo-preparar` con par age comprobado (AGE_DISCREPANTE/AGE_PUBLICA_INVALIDA);
  `desplegar --proyecto` todo o nada, evaluando el estado en la rama destino.
- Revisión Fable: ronda 1 CAMBIOS (estado leído en la rama de partida: podía perder la privada age y saltar la guarda
  de motor), ronda 2 APROBADO.
- schemas/graduacion-v1.schema.json sha256 c486af114269ea845201de28e789d993ae721fb4d7d4c3044ba3cdb13cfd4d1b (enviado a dev-2c).
- Pendiente para desplegar-comando-2: SIN_PREPARAR y _presets.yml aún se leen en la rama de partida; encargo.json;
  --aplicar/--cortar/--retirar; TLS verify-full si se conecta a bases remotas.
