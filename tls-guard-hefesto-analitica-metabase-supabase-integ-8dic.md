# sslmode disable — kit Hefesto Analítica (Metabase + Supabase) — SIN CAMBIOS (carril vivo)

- Repo: `hefesto-analitica-metabase-supabase`
- Worktree: `/home/cesar/ai-worktrees/hefesto-analitica-metabase-supabase-integ`
- Rama: `feature/integracion-ensayo-6dic`
- HEAD sin cambios: `9e76a44`

## Motivo

Este repo estaba en la lista de repos con el patron, pero tambien en la lista
de **NO TOCAR** ("carril vivo"). Manda la restriccion: no se toco nada.

## Diagnostico (solo lectura, para que el carril lo sepa)

El patron esta y es el mismo que se corrigio en los kits de Postgres:

| Fichero | Que hacia |
|---|---|
| `ops/preflight.sh` | `psql` contra la base: solo exigia la CA cuando `PGSSLMODE=verify-full`; `disable`/`require`/`no-verify` con cualquier host |
| `compose.yaml` | `PGSSLMODE: ${DB_SSLMODE:-verify-full}` y el DSN de la app `jdbc:postgresql://${POSTGRES_HOST}...?sslmode=${DB_SSLMODE:-verify-full}` |
| `scripts/coolify-check.sh` | para `supabase-pg` exige que `DB_SSLMODE=disable` llegue al render, sin mirar el host de la base |

Con `DB_SSLMODE=disable` y `POSTGRES_HOST` apuntando a una base real, el
trafico (incluida la clave) viaja sin cifrar ni verificar.

## Que queda pendiente (para el carril con el repo)

Es el mismo trabajo que se hizo en los kits de Boletines, Vikunja y Umami, con
el mismo guard (`ops/tls_destino.sh`):

1. `ops/tls_destino.sh`: destino local o efimero (loopback o nombre de un
   servicio del compose) -> cualquier modo; destino remoto -> solo
   `sslmode=verify-full` con la CA.
2. `ops/preflight.sh`: llamar al guard antes de `psql`.
3. `tests/tls_destino.bats`: remoto + `disable`/`prefer`/`require`/`verify-ca` se
   rechaza; remoto + `verify-full` con CA se admite; loopback y nombre de
   servicio se admiten; el `preflight` con host remoto aborta antes de
   conectar.
4. `scripts/coolify-check.sh`: en el modo `supabase-pg`, exigir que el host de
   la base del render sea local (el Postgres del propio proyecto).

El fichero del guard es identico al de los kits ya corregidos; se puede copiar
tal cual.
