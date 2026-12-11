# TLS destino - suite del guard (10-dic)

- Repo: `hefesto-actas-hedgedoc-supabase`
- Worktree: `/home/cesar/Dev/ai-worktrees/tlsfix-actas`
- Rama: `feature/minimax-tls-destino-8dic`
- HEAD: `c309cfa (encima de 5044ea4)` (commit local; **sin push, sin PR, sin merge**)

## Que se adapto y por que

El comprobador llevaba **su propia copia** del parser de DSN
(`scripts/parser_dsn.py` + el bloque `DSNS`): dos copias se separan y el
checker deja de ser el verificador. Ademas el mensaje de exito
(`=== coolify-check: OK ===`) se imprimia **antes** de la puerta: un destino no
admisible salia con codigo 1 y aun asi habia anunciado OK (fail-open).

La copia se borro (con el parser) y el destino lo juzga la fuente unica
`scripts/verificar_base_de_datos.sh` sobre la PLANTILLA del compose, nunca
sobre el render (el render lleva valores inventados y no demuestra nada del
host real). La puerta va antes del mensaje de exito.

Casos anadidos (misma fuerza, contrato vigente):

| caso | por que el contrato vigente exige esa expectativa |
|---|---|
| el comprobador admite el caso legitimo (servicio `db`) -> 0 | el verificador standalone es la fuente unica y se ejecuta por el modo `--base-datos`: si la puerta no corre, el caso legitimo sale con 1 |
| el comprobador rechaza un destino no admisible y no imprime exito | un destino remoto con `sslmode=disable` se rechaza y el motivo sale al error estandar, **sin** el mensaje de exito |
| el comprobador bloquea cuando falla la fuente unica del destino | lo que se rompe es el **fichero** `scripts/verificar_base_de_datos.sh`, no una copia del bloque: si el comprobador llevara su propia copia, la puerta no probaria nada |
| una URL de otra familia en una variable que no es de base NO se valida | `SMTP_*` no es DSN: el verificador vigente no la toma como host de base (la copia anterior si lo hacia) |
| una variable de base con un esquema que no es de postgres falla cerrado | tipo de base **tri-estado**: sin confirmar es un error, no un "no aplica" |

## Rojo -> verde

- Rojo (comprobador viejo + puerta rota): imprimia `=== coolify-check: OK ===`
  y salia con **rc=1** (fail-open). Con el comprobador nuevo: sin mensaje de
  exito, **rc=1**.
- Verde: `bats tests/tls_destino.bats` 35/35 **rc=0**; suite completa
  `bats tests/*.bats` 49/49 **rc=0**.

## Lo que NO se toco

`scripts/tls_destino.sh` y `scripts/verificar_base_de_datos.sh` (canonicos,
byte a byte) - `scripts/estado-coolify.sh` - `scripts/respaldo_contrato.py` y
los ficheros de la firma Ed25519.

## Escaneres

`red-team-fuzzer .` 0 - `universal-pattern-detector --with-semgrep .` 0 -
`gitleaks detect --source .` 0.

## Pendiente

En este worktree hay **trabajo ajeno en el indice** (`compose.yaml`,
`ops/config.cjs`, borrados `ops/preflight.cjs` y
`tests/preflight_destino.bats`) y dos commits por encima del mio (`f6e37a1`,
`c309cfa`): no se toco nada de eso. El commit propio es `5044ea4`.
