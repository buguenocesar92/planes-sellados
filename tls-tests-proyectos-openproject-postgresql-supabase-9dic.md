# TLS destino — suites adaptadas al contrato vigente (proyectos-openproject)

- Repo: `hefesto-proyectos-openproject-postgresql-supabase`
- Worktree: `/home/cesar/ai-worktrees/tls-proyectos-openproject-postgresql-supabase-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `2d156d8` (local, sin push)
- Canónico: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`
  (`scripts/tls_destino.sh` sha256 `233cd37…` byte a byte en este kit)

## Qué cambió

`tests/tls_destino.bats`. El único test en rojo era el de «la puerta de verdad»:
miraba `scripts/coolify-check.sh`, que **este kit no tiene** (el test moría con
`FileNotFoundError` al copiar el comprobador), así que no comprobaba nada.

| antes (línea vieja) | ahora (línea nueva) | por qué |
|---|---|---|
| `:253` — `python3 tests/puerta_rota.py scripts/coolify-check.sh` (fichero inexistente) | `:255` — «el verificador del destino de la base bloquea un destino no admisible»: `bash scripts/verificar_base_de_datos.sh <compose>` con un destino remoto y `sslmode=disable` → salida ≠ 0, mensaje «destino no admisible» y **sin** mensaje de éxito | el kit no tiene comprobador: la pieza que existe y aplica la política es el verificador canónico. La garantía se conserva con la misma fuerza (bloquea y no se autocertifica) |
| — | `:266` — «el verificador del destino de la base admite la base local del compose» → salida 0 | se añade el caso legítimo: el contrato no es «rechazar siempre» |

Los 27 tests anteriores (guard + preflight) no se tocan.

Cambio de código que la suite nueva exige: `scripts/verificar_base_de_datos.sh`
**no estaba en el repo** y era una copia anterior del bloque canónico (sha
`1b1004ab`): rechazaba `SMTP_*` como si fuera una DSN y aceptaba el tipo de base
sin confirmar. Se versiona byte a byte con el bloque del canónico (sha `ce08eb51`).

## Rojo y verde

- Rojo: `bats tests/tls_destino.bats` → **1/28 not ok**, salida **1**
  (`FileNotFoundError` sobre `scripts/coolify-check.sh`)
- Verde: `bats tests/tls_destino.bats` → **29/29 ok**, salida **0**
- Resto de suites del kit: `tests/backup_restore.bats` 25/25 y
  `tests/compose-paridad.bats` 4/4 en verde

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 ·
`gitleaks`: 4 hallazgos **preexistentes** en `tests/tls_destino.bats` (las
constantes sintéticas `PGPASSWORD=0123456789abcdef…` de los tests de preflight,
commits `524b449ce5` y `257e9e6428`). No son secretos: el preflight **valida el
formato** de esa contraseña y el test falla si se cambia (comprobado). Con el
valor actual el historial sale con 4 avisos; se deja como está y se avisa.

## Pendiente

- El kit **no cablea** el verificador del destino de la base en ningún
  comprobador: `scripts/verificar_base_de_datos.sh` no lo llama nadie (el kit no
  tiene `scripts/coolify-check.sh`). El guard sí se aplica en `scripts/preflight.sh`,
  pero la política sobre la **plantilla del compose** no llega a ejecutarse en el
  despliegue. Lo decide el dueño del kit.
- `compose.yaml` no cumple la política vigente: los cuatro `DATABASE_URL`
  (`web`, `worker`, `cron`, `seeder`) van a `db` (que **sí** es un servicio del
  compose) pero **sin `sslmode`**, y el guard no admite un modo TLS vacío
  («modo TLS desconocido ''» → destino no admisible). El arreglo es declarar el
  modo explícito (`?…&sslmode=disable` para la base local del compose). No se
  tocó el compose.
