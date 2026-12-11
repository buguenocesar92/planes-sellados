# BRIEF — vault2fa-mvp (cierre del carril)

**Objetivo**: la puerta de destino TLS no se puede esquivar, el token del despliegue no viaja en el
argv de un proceso y el contrato publicado declara el endpoint de privacidad.

**Estado del carril**: la transformación a Hefesto (los cinco puntos) ya está hecha, revisada y
fusionada en `develop` (`94c8540`); los siete puntos de la revisión de la ronda 1 también
(`anexo-revision-1-r1.md`). El slot perdió el registro del sellado y quedó con la base en el HEAD,
así que no había diff que revisar. Una auditoría del diff del carril (`31a49d6..ba08721`) encontró
siete puntos: cuatro se arreglan aquí y tres quedan anotados con su motivo.

**Archivos acotados** (en `/home/cesar/ai-worktrees/vault2fa-mvp`, rama `feature/minimax-vault2fa-mvp`):
- `ops/preflight.sh` + `tests/tls_destino.bats` + `docker-compose.yml` (una línea): la puerta juzga
  todos los servicios que declaran destino y el destino es literal
- `.github/workflows/desplegar.yml` + `tests/test_despliegue.py`: el token admin por `--env-file`
- `api/openapi.json` + `API.md` + `tests/test_documentacion.py`: la ruta `/v1/privacidad` en el
  contrato

**Invariantes**
- La puerta BLOQUEA (código distinto de cero) con un destino no admisible, y ahora juzga el
  destino de cada servicio: un servicio declarado antes no puede taparlo.
- El destino tiene que ser literal: si el compose lo interpola, la puerta no puede garantizar que
  el contenedor recibe el mismo valor y bloquea.
- El token admin nunca viaja en el argv de un proceso (lo ve cualquier usuario del host).
- El guard canónico `ops/tls_destino.sh` no se reescribe: se invoca.
- El cliente sigue sin decidir a qué host conecta; el segundo factor sigue siendo el de Authelia.

**No tocar**: `api/server.py`, `api/privacidad/*`, `ops/tls_destino.sh`, `scripts/coolify-despliegue.sh`,
`.env` ni credenciales; nada de push, PR ni merge; nada de `--no-verify`, `SKIP_*`, `*_OMITIR` ni
`core.hooksPath`.

**Estado**: plan provisional (la crítica la da Antigravity directo; si objeta, el plan se corrige y
se vuelve a sellar). Siguiente: test rojo primero, implementación mínima, verde, commit local con
`--only` y verificación con `verificar.sh`.
