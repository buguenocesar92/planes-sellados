# TLS destino — suites adaptadas al contrato vigente (documentos-nextcloud)

- Repo: `hefesto-documentos-nextcloud-supabase`
- Worktree: `/home/cesar/ai-worktrees/tls-documentos-nextcloud-supabase-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `b0b842e` (local, sin push)
- Canónico: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`
  (`scripts/tls_destino.sh` sha256 `233cd37…` byte a byte en este kit)

## Qué cambió

Aquí **el test no estaba desfasado**: `tests/tls_destino.bats:56` ya fijaba el
contrato vigente («el comprobador sale con código distinto de cero cuando el
verificador de la base falla» **y sin mensaje de éxito**), y el código no lo
cumplía. El fallo era del comprobador, no del test.

- `scripts/coolify-check.sh:756` — el `printf 'coolify-check: receta de deploy y
  contrato Coolify OK\n'` se imprimía **antes** de la puerta del verificador
  canónico (`:762`): un compose que no cumplía la política se anunciaba como
  conforme y el mensaje de éxito salía con salida 1. La puerta va ahora **antes**
  del mensaje, como en el comprobador canónico (que imprime el OK al final, después
  de acumular el estado). El cambio no relaja nada: el código de salida sigue
  siendo 1 y ahora además **no** se imprime el mensaje de éxito.
- `tests/puerta_rota.py`: la suite lo usa para romper el verificador y **no
  estaba en el repo** (la suite no podía correr en CI). Se versiona (sha
  `f2e10b0a`, idéntico en los 18 kits).

## Rojo y verde

- Rojo: `bats tests/tls_destino.bats` → **1/5 not ok**, salida **1**
  (`[[ "$output" != *"contrato Coolify OK"* ]]` fallaba: el mensaje salía)
- Verde: `bats tests/tls_destino.bats` → **5/5 ok**, salida **0**
- Resto de suites del kit: `tests/backup_restore.bats` 14/14,
  `tests/coolify_check.bats` 5/5 y `tests/preflight_tls.bats` 4/4 en verde

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 ·
`gitleaks` 0.

## Pendiente

- `scripts/verificar_base_de_datos.sh` del kit es una copia **anterior** del bloque
  canónico (sha `1b1004ab`): rechaza `SMTP_*` como si fuera una DSN y acepta el
  tipo de base sin confirmar. No se tocó porque la suite de este kit no lo
  comprueba; si se quiere el contrato vigente completo, hay que subir ese fichero
  a `ce08eb51`.
- `scripts/estado-coolify.sh` (cópia del canónico, sha `aef98d29`) y
  `scripts/tls_destino.sh.fail` (stub de 27 bytes que siempre sale con 1) están en
  el árbol de trabajo **sin versionar**; nada los invoca. Pendiente de limpieza.
- El `compose.yaml` de la raíz no cumple la política vigente
  (`app/environment/POSTGRES_HOST` viene de una variable obligatoria → destino
  remoto → exige `verify-full` con CA dedicada); el kit usa `deploy/compose.yaml`,
  que sí es admisible. No se tocó ningún compose.
