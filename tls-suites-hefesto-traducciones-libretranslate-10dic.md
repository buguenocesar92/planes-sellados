# TLS destino - suite del guard (10-dic)

- Repo: `hefesto-traducciones-libretranslate`
- Worktree: `/home/cesar/Dev/ai-worktrees/tlsfix-libretranslate`
- Rama: `coolify`
- HEAD: `db412c8` (commit local; **sin push, sin PR, sin merge**)

El kit tenia **su propia copia** del bloque canonico
(`scripts/verificar_base_de_datos.sh` sha `8ec895af...`) y un guard anterior
(`scripts/tls_destino.sh` y `ops/tls_destino.sh` sha `233cd373...`), y la suite
fijaba **la sha del guard viejo**: ese caso fijaba el comportamiento anterior,
que el canonico sustituyo.

Se propagan byte a byte el verificador canonico (sha `64e11e5d...`) y el guard
(sha `c075b94c...`), y el caso que fijaba la sha pasa a la del canonico
vigente: **la fuerza del caso no cambia** (la copia sigue siendo byte a byte el
canonico), solo cambia la sha contra la que se comprueba. El comprobador
imprime ademas el motivo del rechazo (el verificador no lo imprimia y el que
leia el log no sabia que fallo).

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

Los dos casos de familia (`SMTP_*` y tipo sin confirmar) ya estaban en este kit.

## Rojo -> verde

- Rojo (guard canonico propagado, la suite con la sha anterior): el caso «la
  copia del guard conserva la sha del canonico» fallaba (**rc=1**).
- Verde: `bats tests/coolify_base_datos.bats` 24/24 **rc=0**; suite completa
  `bats tests/*.bats` 127/127 **rc=0**.

## Escaneres

`red-team-fuzzer .` 0 - `universal-pattern-detector --with-semgrep .` 0 -
`gitleaks detect --source .` 0.

## Pendiente

Nada de este carril. `scripts/estado-coolify.sh` (canonico) no se toco.
