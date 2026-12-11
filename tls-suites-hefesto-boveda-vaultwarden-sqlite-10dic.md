# TLS destino - suite del guard (10-dic)

- Repo: `hefesto-boveda-vaultwarden-sqlite`
- Worktree: `/home/cesar/Dev/ai-worktrees/tlsfix-boveda`
- Rama: `feature/minimax-integracion-grupo-a-boveda`
- HEAD: `2029582` (commit local; **sin push, sin PR, sin merge**)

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

El unico caso que habia quedado en rojo en la suite completa («el ensayo de
respaldo y restauracion funciona sobre instancias reales») necesita Docker: en
la ronda final sale **ok** (2 casos con *skip* y motivo).

Los dos casos de `tests/estado_coolify*.bats` que salian en rojo **no se
tocaron**: el worktree traia una copia antigua del HEAD y se restauro la del
HEAD (la canonica). `scripts/estado-coolify.sh` (canonico) no se toco.

En el indice de este worktree queda **trabajo ajeno** (`.github/workflows/ci.yml`
y el borrado de `tests/ayudante_tunel.bash` y
`tests/estado_coolify_tunel.bats`): no se commiteo nada de eso; el commit
propio es `2029582` y solo toca `tests/coolify_base_datos.bats`.


## Rojo -> verde

- Rojo: con el verificador anterior, el caso de la familia se rechazaba como
  si fuera una DSN y el tipo sin confirmar pasaba (**rc=1** en los kits con el
  verificador viejo); en los kits con el canonico ya puesto la suite quedaba
  en verde pero **sin fijar** el contrato vigente (SMTP_* no DSN, tipo sin
  confirmar, la puerta sobre la fuente unica).
- Verde: `bats tests/coolify_base_datos.bats` 21/21 **rc=0**; suite completa
  `bats tests/*.bats` 107/107 **rc=0**.

## Escaneres

`red-team-fuzzer .` 0 - `universal-pattern-detector --with-semgrep .` 0 -
`gitleaks detect --source .` 0.

## Pendiente

Nada de este carril. El canonico no se modifico: solo se invoco.
