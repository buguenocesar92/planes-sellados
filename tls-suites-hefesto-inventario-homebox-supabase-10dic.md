# TLS destino - suite del guard (10-dic)

- Repo: `hefesto-inventario-homebox-supabase`
- Worktree: `/home/cesar/Dev/ai-worktrees/tlsfix-inventario`
- Rama: `feature/minimax-tls-destino-8dic`
- HEAD: `d049f56` (commit local; **sin push, sin PR, sin merge**)

## Que se adapto y por que

El modo `--base-datos` del comprobador estaba **antes** de la definicion de
`verificar_destino()`: la puerta no existia todavia, el verificador canonico no
se ejecutaba nunca y el caso legitimo (servicio `db`) salia con codigo 1 en
vez de 0. La puerta recibia ademas una ruta relativa al compose.

Casos anadidos (misma fuerza, contrato vigente):

| caso | por que el contrato vigente exige esa expectativa |
|---|---|
| el comprobador admite el caso legitimo (servicio `db`) -> 0 | el verificador standalone es la fuente unica y se ejecuta por el modo `--base-datos`: si la puerta no corre, el caso legitimo sale con 1 |
| el comprobador rechaza un destino no admisible y no imprime exito | un destino remoto con `sslmode=disable` se rechaza y el motivo sale al error estandar, **sin** el mensaje de exito |
| el comprobador bloquea cuando falla la fuente unica del destino | lo que se rompe es el **fichero** `scripts/verificar_base_de_datos.sh`, no una copia del bloque: si el comprobador llevara su propia copia, la puerta no probaria nada |
| una URL de otra familia en una variable que no es de base NO se valida | `SMTP_*` no es DSN: el verificador vigente no la toma como host de base (la copia anterior si lo hacia) |
| una variable de base con un esquema que no es de postgres falla cerrado | tipo de base **tri-estado**: sin confirmar es un error, no un "no aplica" |

## Rojo -> verde

- Rojo (comprobador revertido, solo los tests nuevos): 4 casos en rojo,
  `bats tests/tls_destino.bats` **rc=1**.
- Verde: `bats tests/tls_destino.bats` 37/37 **rc=0**; suite completa
  `bats tests/*.bats` 37/37 **rc=0**.

## Escaneres

`red-team-fuzzer .` 0 - `universal-pattern-detector --with-semgrep .` 0 -
`gitleaks detect --source .` **rc=1**: 2 hallazgos en
`scripts/coolify-ops-test.sh`, **falsos positivos conocidos** (constantes
sinteticas que el preflight valida por formato; ya los habia visto el carril
del 9-dic). Sobre el diff de este commit (`HEAD~1..HEAD`): **0 hallazgos**.

## Pendiente

Nada de este carril. El canonico no se modifico: solo se invoco.
