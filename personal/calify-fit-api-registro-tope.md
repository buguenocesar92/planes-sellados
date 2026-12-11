# calify-fit-api — registro-tope (2026-11-22)

Rama `feature/claude-registro-tope` (a6e2592) → PR #38 a `develop`.

- Tope `CALIFY_REGISTRO_MAX_CUENTAS` (50 por omisión; 0/ inválido = cerrado), solo cuentas sin rol.
- `403 registro_cerrado` uniforme (no delata correos ni el conteo); el tope se mira antes que el correo.
- Candado de fila `calify_registration_gate` (migración nueva) + transacción: PostgreSQL y MariaDB.
- Verificación: MariaDB 1930 ok / 0 fallos; PostgreSQL 1950 ok / 0 fallos; PHPStan, Pint, escáneres verdes.
  Concurrencia: 8 procesos / 3 cupos → 3 creadas; sin candado → 8 (rojo registrado).
- Revisión: Gemini hydrogen APROBADO provisional (revision-1.md) → confirmado por Claude Opus (revision-2.md).
- Crítica DeepSeek del plan: no disponible (falso positivo del freno de secretos y luego enfriamiento).
- Despliegue: migrar y fijar CALIFY_REGISTRATION_ENABLED=true + CALIFY_REGISTRO_MAX_CUENTAS.
