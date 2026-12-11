# TLS destino - suite del guard (10-dic)

- Repo: `hefesto-activos-snipeit-mariadb`
- Worktree: `/home/cesar/Dev/ai-worktrees/tlsfix-activos`
- Rama: `feature/integracion-activos-cierre`
- HEAD: `5eb2d6f` (commit local; **sin push, sin PR, sin merge**)

El kit tenia **su propia copia** del bloque canonico
(`scripts/verificar_base_de_datos.sh` sha `1b1004ab...`) y su propio guard
(`scripts/tls_destino.sh` sha `d87d5bfd...`): dos copias se separan y el
comprobador deja de ser el verificador. Con esa copia, una variable `SMTP_*`
se rechazaba **como si fuera una DSN** y el tipo de base sin confirmar
**pasaba** (justo al reves del contrato vigente).

Se propagan byte a byte el verificador canonico (sha `64e11e5d...`) y el guard
(sha `c075b94c...`).

## Que se adapto y por que

La suite del destino fijaba el **parser de DSN anterior**, que el canonico
sustituyo: el verificador standalone (`scripts/verificar_base_de_datos.sh`) es
ahora la **fuente unica** y juzga sobre la PLANTILLA del compose, no sobre el
render.

Casos anadidos en `tests/coolify_base_datos.bats` (misma fuerza, contrato
vigente):

| caso | por que el contrato vigente exige esa expectativa |
|---|---|
| una URL de otra familia en una variable que no es de base NO se valida | `SMTP_*` no es DSN: el verificador vigente no la toma como host de base; la copia anterior si lo hacia y rechazaba el compose |
| una variable de base con un esquema que no es de postgres falla cerrado | tipo de base **tri-estado**: sin confirmar es un error (motivo `tipo_base_no_confirmado`), no un "no aplica" |
| el comprobador bloquea cuando falla la fuente unica del destino | lo que se rompe es el **fichero** `scripts/verificar_base_de_datos.sh`, no una copia del bloque: si el comprobador llevara su propia copia, la puerta no probaria nada |

Ninguna asercion anterior se relaja: lo que el parser viejo rechazaba, el
verificador vigente lo rechaza tambien, por la razon nueva.

## Rojo -> verde

- Rojo (verificador anterior, los casos nuevos en su sitio): 2 casos en rojo
  (`SMTP_*` y el tipo sin confirmar), `bats tests/coolify_base_datos.bats`
  **rc=1**.
- Verde: `bats tests/coolify_base_datos.bats` 21/21 **rc=0**; suite completa
  `bats tests/*.bats` 83/83 **rc=0**.

## Escaneres

`red-team-fuzzer .` 0 - `universal-pattern-detector --with-semgrep .` 0 -
`gitleaks detect --source .` 0.

## Pendiente

El kit es MariaDB: el verificador canonico es de PostgreSQL y el caso del
compose propio queda con *skip* (motivo en la suite). Nada de este carril.
