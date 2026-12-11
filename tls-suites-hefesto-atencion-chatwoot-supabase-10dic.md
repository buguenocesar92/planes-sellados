# TLS destino - suite del guard (10-dic)

- Repo: `hefesto-atencion-chatwoot-supabase`
- Worktree: `/home/cesar/Dev/ai-worktrees/tlsfix-chatwoot`
- Rama: `feature/minimax-tls-destino-8dic`
- HEAD: `6765bdb` (commit local; **sin push, sin PR, sin merge**)

## Que se adapto y por que

El mensaje de exito (`coolify-check OK`) se imprimia **antes** de la puerta:
con un destino no admisible el comprobador salia con codigo 1 y aun asi
habia anunciado exito (fail-open). La puerta recibia ademas una ruta relativa
al compose (solo funcionaba desde la raiz del kit).

Casos anadidos (misma fuerza, contrato vigente):

| caso | por que el contrato vigente exige esa expectativa |
|---|---|
| el comprobador admite el caso legitimo (servicio `db`) -> 0 | el verificador standalone es la fuente unica y se ejecuta por el modo `--base-datos`: si la puerta no corre, el caso legitimo sale con 1 |
| el comprobador rechaza un destino no admisible y no imprime exito | un destino remoto con `sslmode=disable` se rechaza y el motivo sale al error estandar, **sin** el mensaje de exito |
| el comprobador bloquea cuando falla la fuente unica del destino | lo que se rompe es el **fichero** `scripts/verificar_base_de_datos.sh`, no una copia del bloque: si el comprobador llevara su propia copia, la puerta no probaria nada |
| una URL de otra familia en una variable que no es de base NO se valida | `SMTP_*` no es DSN: el verificador vigente no la toma como host de base (la copia anterior si lo hacia) |
| una variable de base con un esquema que no es de postgres falla cerrado | tipo de base **tri-estado**: sin confirmar es un error, no un "no aplica" |

Ademas, el caso «el comprobador no anuncia exito cuando la puerta falla» es
el que cazaba ese fail-open.

## Rojo -> verde

- Rojo (comprobador viejo + puerta rota): imprimia `coolify-check OK` y salia
  con **rc=1**; el caso nuevo «no anuncia exito» fallaba (suite **rc=1**).
- Verde: `bats tests/tls_destino.bats` 11/11 **rc=0**; suite completa
  `bats tests/*.bats` 51/51 **rc=0**.

## Escaneres

`red-team-fuzzer .` 0 - `universal-pattern-detector --with-semgrep .` 0 -
`gitleaks detect --source .` 0.

## Pendiente

Nada de este carril. El canonico no se modifico: solo se invoco.
