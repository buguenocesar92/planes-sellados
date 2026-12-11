# TLS destino — suites adaptadas al contrato vigente (observabilidad-signoz)

- Repo: `hefesto-observabilidad-signoz`
- Worktree: `/home/cesar/ai-worktrees/tls-observabilidad-signoz-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `e06e596` (local, sin push)
- Canónico: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`
  (`scripts/tls_destino.sh` sha256 `233cd37…` byte a byte en este kit)

## Qué cambió

`tests/tls_destino.bats` (46 casos). Los 23 primeros (el guard) y la puerta ya
funcionaban; los **6 casos del parser de DSN anterior** fijaban un contrato que el
canónico sustituyó.

| antes (línea vieja) | ahora (línea nueva) | por qué |
|---|---|---|
| `:221` — el parser saca host y modo de `DSNS` | `:226` — «un servicio db del compose con su DSN es verde» | el verificador canónico juzga la **plantilla del compose**, no una lista de DSN sueltas |
| `:228` — `postgresql+psycopg2://` con `DSNS` | `:276` — la misma DSN dentro de `environment:` | el esquema con driver se reconoce, pero se evalúa sobre el compose |
| `:235` — el último `@` separa el userinfo | `:226`–`:566` — el userinfo nunca se imprime en el error | el canónico parsea con `urllib.parse` y el error solo lleva el host sin userinfo |
| `:243` — `sslmode` duplicado (parser) | `:322` — «un sslmode duplicado se rechaza» (`sslmode_ambiguo`) | mismo motivo, canal nuevo |
| `:250` — esquema PostgreSQL desconocido (parser) | `:306` — «un esquema de la familia postgres no reconocido falla en vez de saltarse» | el canónico **falla cerrado**: no se salta una DSN que no sabe leer |
| `:255` — una URL que no es de la familia PostgreSQL se ignora | `:502` — «una URL de otra familia en una variable que no es de base no se valida» | `SMTP_*` **no es una DSN de base**: el verificador anterior la confundía |

Casos nuevos del contrato vigente que la suite anterior no cubría:
`:536` tipo de base **sin confirmar = error** (`tipo_base_no_confirmado`),
`:520` esquema raro en una variable de base, `:355` host interpolado sin valor
declarado, `:337` `sslmode` ambiguo entre variable y `params`, `:585` la puerta
(salida ≠ 0 **sin** mensaje de éxito). Los tres canales (`environment`,
`env_file`, `command`/`entrypoint`) se comprueban en `:397`, `:417` y `:436`.

Cambios de código que la suite nueva exige (no son relajación):

- `scripts/verificar_base_de_datos.sh`: **no estaba en el repo** y era una copia
  anterior del bloque canónico (sha `1b1004ab`): rechazaba `SMTP_*` como si fuera
  una DSN y aceptaba el tipo de base sin confirmar. Se versiona byte a byte con el
  bloque del canónico (sha `ce08eb51`).
- `scripts/coolify-check.sh:720`: el guard se llamaba **sin la lista de servicios**,
  así que el metastore (`signoz-metastore-postgres-0`, servicio local del compose)
  se trataba como remoto y el comprobador rechazaba su propio compose. Se le pasa
  `$LOCALES_COMPOSE`.
- `scripts/coolify-check.sh:723`: la puerta del destino de la base va **antes** de
  `pass "compose cumple el contrato de Coolify."`.

## Rojo y verde

- Rojo: `bats tests/tls_destino.bats` → **6/30 not ok**, salida **1**
- Verde: `bats tests/tls_destino.bats` → **46/46 ok**, salida **0**
- Resto de suites del kit: `tests/backup_restore.bats` 13/13 en verde

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 (0 alto,
0 medio; un olor BAJO preexistente en `scripts/respaldo_contrato.py`, que no se
toca porque lo edita el carril de la firma) · `gitleaks`: el kit trae un
`.gitleaks.toml` que declara `[allowlist]` **y** `[[allowlists]]`, forma que
gitleaks 8.19+ rechaza → el escaner termina con error de configuración, no con
fugas. **Pendiente para el dueño del kit**: dejar una sola de las dos formas.

## Pendiente

- El compose del kit **no cumple** la política vigente: `SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN`
  (ClickHouse) se rechaza con `tipo_base_no_confirmado`, porque la regla del
  canónico trata cualquier variable que acabe en `_DSN` como variable de base y
  `clickhouse` no está en la lista de familias conocidas. Es una decisión del
  dueño del canónico (o del kit: renombrar la variable), no del test.
- La suite no afirma «el compose del propio kit cumple la política» por lo mismo.
