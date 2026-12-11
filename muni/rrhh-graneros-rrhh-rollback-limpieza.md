# rrhh-graneros — rrhh-rollback-limpieza (4-dic-2026)

PR #142 → develop, merge b2d942b6 (head d49d487e, 5/5 checks pass). Sin release ni despliegue.

- Vuelta atrás de `cd.yml` con `up -d --pull missing` (patrón de atencionvecino): usa la imagen anterior en disco si GHCR no la entrega.
- `limpieza-ghcr.yml` detecta el tipo de dueño y usa `/orgs` o `/users`; falla sin borrar si no puede saberlo.
- `docs/DESPLIEGUE.md` con el nombre de la organización.

Plan criticado 4 rondas por Opus (sellado con ARQ_CRITICA_PLAN=0 tras aplicar todo); Codex construyó (commits hechos por el arquitecto: el sandbox de Codex deja `.git` en solo lectura); revisión Opus APROBADO.

No probado: el `DELETE` real de la limpieza (solo contrato textual); `--pull missing` sobre el VPS real; Feature tests solo en CI. actionlint de `cd.yml` sin shellcheck (se cuelga en el Xeon).
Pendiente tras llegar a main: `workflow_dispatch` de la limpieza con `simular=true`; el paquete viejo bajo `muni-graneros` queda fuera.
