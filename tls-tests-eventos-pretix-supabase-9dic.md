# TLS destino — suites adaptadas al contrato vigente (eventos-pretix-supabase)

- Repo: `hefesto-eventos-pretix-supabase`
- Worktree: `/home/cesar/ai-worktrees/tls-eventos-pretix-supabase-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `7276322` (local, sin push)
- Canónico de referencia: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`
  (`scripts/estado-coolify.sh` sha256 `aef98d29…`, byte a byte en este kit)

## Qué cambió

`tests/coolify-estado.bats` (reescrito, 31 casos). Los 4 tests fijaban el contrato
anterior del script:

| antes (línea vieja) | ahora (línea nueva) | por qué |
|---|---|---|
| `tests/coolify-estado.bats:35` — `http://` a host no loopback → salida **6** | `:311` — mismo caso, salida **2** | el canónico codifica 2 = «la URL se rechaza (esquema, userinfo, host o destino no admisible)»; 6 ya no existe |
| `:38` — token por la variable `COOLIFY_TOKEN` | `:318` — el token se lee de `COOLIFY_TOKEN_FILE` (fichero 0600) y viaja en `--config`, nunca en argv | el canónico no lee `COOLIFY_TOKEN`: el token nunca viaja en claro en la línea de comandos |
| `:41` y `:48` — `http://127.0.0.1:8000` admitido (salida 0) | `:120` — ese mismo `http://` **se rechaza** con salida 2 sin túnel declarado | el canónico solo admite `http` por el extremo local de un túnel SSH **declarado** (`COOLIFY_SSH_TUNNEL` + listener de SSH) o por el peer WireGuard **declarado** (`--resolve`); un loopback pelado no demuestra nada |
| `:55` — redirección → salida **4** | `:249` — redirección → salida **1** | el canónico unifica los errores de uso, de token y de conexión en 1 |

Casos que la suite anterior comprobaba y que se **mantienen con la misma fuerza**
(añadidos al final del fichero): `:311` destino no admisible **sin llamar a la API**
(`[ ! -s "$STUB_LOG" ]`), `:318` el token en fichero de configuración y no en argv,
`:325` el kit registrado sale con su estado y su url.

Se incorporate los 28 casos del `tests/estado_coolify.bats` del canónico (túnel
declarado, listener que sea de un proceso SSH, peer WireGuard por dirección exacta,
URL parseada sin userinfo ni caracteres de control, `curl -q` como primer argumento,
`.curlrc` con `insecure` ignorado, modo SSH con la URL por stdin).

## Rojo y verde

- Rojo: `bats tests/coolify-estado.bats` → **4/4 not ok**, salida **1**
- Verde: `bats tests/coolify-estado.bats` → **31/31 ok**, salida **0**
- Resto de suites del kit: 13/13 en verde

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 (0 alto,
0 medio, 0 bajo) · `gitleaks` 0 (0 en el árbol de trabajo y en el historial).

## Pendiente

Ninguno en esta suite.
