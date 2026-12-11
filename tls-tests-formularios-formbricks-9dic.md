# TLS destino — suites adaptadas al contrato vigente (formularios-formbricks)

- Repo: `hefesto-formularios-formbricks`
- Worktree: `/home/cesar/ai-worktrees/tls-formularios-formbricks-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `c8fe45e` (local, sin push)
- Canónico: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`
  (`scripts/tls_destino.sh` sha256 `233cd37…` byte a byte en este kit)

## Qué cambió

`tests/tls_destino.bats` (reescrito, 46 casos). La suite anterior estaba en rojo
por dos motivos independientes:

1. **No definía `RAIZ`** (`tests/tls_destino.bats:12` usaba `$RAIZ/scripts/tls_destino.sh`
   sin declararlo): el guard no se ejecutaba nunca y los 28 primeros tests caían.
   Ahora `RAIZ` se define en la cabecera y `GUARD="$RAIZ/scripts/tls_destino.sh"`.
2. **Seis casos fijaban el parser de DSN anterior** (`scripts/parser_dsn.py`,
   alimentado con la variable `DSNS`): el canónico lo sustituyó.

| antes (línea vieja) | ahora (línea nueva) | por qué |
|---|---|---|
| `:204` — el parser saca host y modo de `DSNS` | `:226` — «un servicio db del compose con su DSN es verde» | el verificador canónico juzga la **plantilla del compose**, no una lista de DSN sueltas |
| `:211` — `postgresql+psycopg2://` con `DSNS` | `:276` — la misma DSN dentro de `environment:` | el esquema con driver se reconoce (`postgresql+driver://`), pero se evalúa sobre el compose |
| `:218` — el último `@` separa el userinfo | `:226`–`:566` — el userinfo nunca se imprime en el error | el canónico parsea con `urllib.parse` y el error solo lleva el host sin userinfo |
| `:222` — `sslmode` duplicado (parser) | `:322` — «un sslmode duplicado se rechaza» (`sslmode_ambiguo`) | mismo motivo, canal nuevo |
| `:228` — esquema PostgreSQL desconocido (parser) | `:306` — «un esquema de la familia postgres no reconocido falla en vez de saltarse» (`esquema_postgres_no_reconocido`) | el canónico **falla cerrado**: no se salta una DSN que no sabe leer |
| `:236` — una URL que no es de la familia PostgreSQL se ignora | `:502` — «una URL de otra familia en una variable que no es de base no se valida» | `SMTP_*` **no es una DSN de base**: el verificador anterior la confundía y rechazaba el compose entero |

Casos nuevos del contrato vigente que la suite anterior no cubría:
`:536` tipo de base **sin confirmar = error** (`tipo_base_no_confirmado`),
`:520` esquema raro en una variable de base (`esquema_base_no_postgres`),
`:355` host interpolado sin valor declarado, `:337` `sslmode` ambiguo entre
variable y `params`, `:585` la puerta (salida ≠ 0 **sin** mensaje de éxito).
Los tres canales (`environment`, `env_file`, `command`/`entrypoint`) se comprueban
en `:397`, `:417` y `:436`.

Cambios de código que la suite nueva exige (no son relajación):

- `scripts/verificar_base_de_datos.sh`: era una copia **anterior** del bloque
  canónico (sha `1b1004ab`): rechazaba `SMTP_*` como si fuera una DSN y aceptaba
  el tipo de base sin confirmar. Se pone al día, byte a byte con el bloque del
  canónico (sha `ce08eb51`).
- `scripts/coolify-check.sh:1001`: el guard se llamaba **sin la lista de servicios**,
  así que `postgres` (servicio local del propio compose) se trataba como remoto y
  el comprobador rechazaba su propio compose. Se le pasa `$LOCALES_COMPOSE`.
- `scripts/coolify-check.sh:1080`: la puerta del destino de la base va **antes**
  del mensaje `OK: … cumplen el contrato Coolify`; si no, el comprobador anunciaba
  como conforme un compose que no cumple la política.

## Rojo y verde

- Rojo: `bats tests/tls_destino.bats` → **28/30 not ok**, salida **1**
- Verde: `bats tests/tls_destino.bats` → **46/46 ok**, salida **0**

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 ·
`gitleaks` 0.

## Pendiente

- **`tests/compose.bats:97` sigue en rojo** (1/5, salida 1): el compose del propio
  kit **no cumple** la política vigente del destino de la base. Motivo exacto: los
  DSN tienen `${VAR:?mensaje con espacios}` y van partidos en varias líneas, así que
  el verificador no puede aislar la URL (`host_no_parseable`); además
  `cube/environment/CUBEJS_DB_HOST` va sin `sslmode` (`ERROR: modo TLS desconocido`)
  y `hub*/environment/DATABASE_URL` es un `${HUB_DATABASE_URL:-…}` cuyo tipo queda
  sin confirmar. **No se tocó `compose.yaml`**: es el artefacto que se despliega y
  el arreglo (mensaje sin espacios, DSN en una línea y `sslmode` explícito) lo
  tiene que decidir el dueño del kit.
- La suite no puede afirmar «el compose del propio kit cumple la política» (el caso
  legítimo del canónico) por lo mismo: el compose no es admisible todavía.
