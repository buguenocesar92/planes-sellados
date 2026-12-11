# TLS destino — suites adaptadas al contrato vigente (atencion-chatwoot)

- Repo: `hefesto-atencion-chatwoot-supabase`
- Worktree: `/home/cesar/ai-worktrees/tls-atencion-chatwoot-supabase-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `0ccbb13` (local, sin push)
- Canónico: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`

## Qué cambió

`tests/env_example.bats` (3/9 en rojo). El compose declara `HEFESTO_DB_LOCALES`
(`compose.yaml:17`), que es la lista de destinos locales que lee
`ops/preflight.rb:16`, y **ni el `.env.example` de la raíz ni el de `deploy/`
la documentaban**: la comprobación «todo placeholder del compose aparece en
.env.example» no encontraba la variable.

- `.env.example` y `deploy/.env.example`: se documenta `HEFESTO_DB_LOCALES=`
  (valor vacío, como el resto de variables sin valor real; el valor por defecto
  del compose ya es vacío). No cambia el comportamiento del kit.
- `scripts/coolify-check.sh:723`: la puerta del destino de la base va **antes**
  del mensaje `coolify-check OK`, como en el comprobador canónico (aquí el test
  de la puerta no lo detectaba porque su texto no coincide con los que la suite
  prohíbe; el defecto era el mismo).
- `tests/puerta_rota.py`: lo usa la suite y **no estaba en el repo**; se versiona
  (sha `f2e10b0a`, idéntico en los 18 kits).

## Rojo y verde

- Rojo: `bats tests/env_example.bats` → **3/9 not ok**, salida **1**
  («Falta HEFESTO_DB_LOCALES en .env.example» y los dos casos de
  `check-env.py --modo ejemplo`)
- Verde: `bats tests/env_example.bats` → **9/9 ok**, salida **0**
- `bats tests/tls_destino.bats` → 2/2 en verde, salida **0**
- Resto: `tests/backup_restore.bats` 19/19 y `tests/catalogo.bats` 3/3 en verde

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 (0 alto,
0 medio; un olor BAJO preexistente en `scripts/check_backup.py`) · `gitleaks` 0.

## Pendiente

- **Este kit no está migrado al contrato canónico.** Su suite del guard tiene
  **2 tests** (los 17 kits con el guard canónico tienen 23–31): no comprueba la
  política del destino de la base en absoluto.
  - `ops/preflight.rb:16` lee `HEFESTO_DB_LOCALES`; el guard canónico usa
    `TLS_DESTINO_SERVICIOS`. Son dos nombres para lo mismo: la lista de servicios
    locales declarados.
  - `.env.example` declara `DB_SSLMODE=require` con `POSTGRES_HOST` **remoto**
    (`db.REEMPLAZAR.supabase.co`). El contrato canónico **rechaza `require` para un
    destino remoto** (`require` cifra el tráfico pero no verifica la identidad del
    servidor): ese destino necesitaría `verify-full` con la CA dedicada.
  - `scripts/verificar_base_de_datos.sh` es una copia **anterior** del bloque
    canónico (sha `1b1004ab`).
  - `scripts/estado-coolify.sh` (cópia del canónico, sha `aef98d29`),
    `scripts/tls_destino.sh` (cópia del canónico, sha `233cd37`) y
    `scripts/tls_destino.sh.fail` (stub de 27 bytes) están **sin versionar**;
    nada los invoca. El guard que sí se usa es `ops/tls_destino.sh` (versionado).
  Todo esto lo decide el dueño del kit; no se tocó ni el compose ni el preflight.
