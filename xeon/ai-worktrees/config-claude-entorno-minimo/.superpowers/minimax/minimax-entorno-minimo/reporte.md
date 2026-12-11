# Reporte del constructor — minimax-entorno-minimo

## Fase A (solo tests, en rojo)

Archivos: `tests/entorno-minimo.bats` (nuevo, 41 tests), `tests/minimax-construye.bats` (setup + mc22…mc29d, 15 tests
nuevos; los 21 existentes sin cambios de aserciones), `tests/seccion-entorno-minimo.sh` (Tarea 2) y
`tests/aislar.bash` (`ENTORNO_MINIMO_BWRAP` y `ENTORNO_MINIMO_PERMITIR_SKIP` en el `unset`).

### Precisiones de implementación de los tests (no cambian la intención del plan)

- **em1:** el `cat` de `$HOME/.local/bin/secreto-bin` va con `2>/dev/null`: el mensaje de error de `cat` incluye la ruta,
  que contiene `secreto-`.
- **em23:** el lanzador falso es Python (se invoca con `python3 -I`): imprime `entorno-minimo-ok` si
  `sys.argv[1] == "/bin/echo"`; si no, escribe `entorno mínimo: landlock falló (prueba)` en stderr y sale 1.
- **em34:** la sonda usa `/usr/bin/printf` (ruta absoluta), no el builtin.
- **`ENTORNO_MINIMO_PERMITIR_SKIP`:** como `aislar_entorno` la quita, el `setup` de `entorno-minimo.bats` la lee
  antes de llamarla (`PERMITIR_SKIP`); si no, el skip permitido del plan no podría activarse nunca.
- **Mocks de `minimax-construye.bats`:** además de `mock.exit`, el mock de `claude-switch` siempre guarda `env` en
  `switch.env` y, si existe, ejecuta `$(dirname "$PWD")/mock.hook` (las acciones de cada mc: plantar `commondir`,
  commitear `.mcp.json`, etc.), porque dentro de `env -i` no ve variables del test. El mock de `curl` anota sus
  llamadas en `$BATS_TEST_TMPDIR/curl.llamadas` (mc23).
- **em11:** el bwrap «que no ejecuta» es `/usr/bin/true` (`command -v true` devuelve el builtin).
- **em12:** `$HOME/.ssh` contiene un archivo llamado `secreto-k`, para que el `ls` de `/proc/<PID>/root$HOME/.ssh`
  tenga algo que delatar.
- **em15:** el orden de montajes del worktree y el `HEAD` de `wt2` van dentro del mismo `@test "em15:"`, como en el plan;
  `em15b` (submódulo) es un test aparte.
- **mc28b:** además de `victima` intacta, afirma que `avisos-entorno.txt` lista `package.json`: sin eso el test pasaba
  con el código actual (el `tee` ya tenía abierto el inodo original).
- **mc29b:** se usa la versión final del plan (sale 0 y el archivo ya no existe), no la primera.

### Estado

- `bats --count`: `entorno-minimo.bats` 41; `minimax-construye.bats` 36 (15 con `--filter 'mc2[2-9]'`).
- `shellcheck tests/seccion-entorno-minimo.sh`: sin hallazgos.
- Rojo observado (corrida local, sin verificar.sh): los 21 tests existentes pasan, mc22…mc29d fallan; todos los em fallan
  en el `setup` porque falta `scripts/entorno-minimo.sh`; `seccion-entorno-minimo.sh` sale 1 (SKILL.md sin la sección).
- No corridos todavía con el código: em19 (DNS) y em29 (puertos) necesitan red/loopback reales; el coordinador registra
  la evidencia con verificar.sh.

## Fase B (código)

Archivos: `scripts/entorno-minimo.sh` (completado y revisado contra el plan; el borrador previo estaba casi
completo), `scripts/entorno-minimo-landlock.py` (nuevo), `scripts/minimax-construye.sh` (Tarea 1), `SKILL.md`
(sección «Entorno mínimo del constructor», 11 líneas no vacías, Tarea 2).

### Resultados locales (sin verificar.sh; la evidencia la registra el coordinador)

- `bats tests/minimax-construye.bats`: 36/36 verdes (mc22…mc29d incluidos).
- `bats tests/entorno-minimo.bats`: **en mi sandbox bwrap y Landlock sí funcionan**; 40/41 verdes (incluye em19 y em29).
- `shellcheck -x` de `entorno-minimo.sh` y `minimax-construye.sh`: limpio. `ruff check` del `.py`: limpio.
- `bash tests/seccion-entorno-minimo.sh`: sale 0.

### Tests que fallan y NO modifiqué (contradicciones con el plan)

- **em22** (socket abstracto): el bloqueo funciona (`PermissionError: [Errno 1] Operation not permitted` al conectar),
  pero el test usa `python3 -c '…print("conectado")'` con `2>&1`, y Python 3.13+ imprime en el traceback la línea de
  fuente del `-c`, que contiene la palabra `conectado`; la aserción `[[ "$output" != *conectado* ]]` falla por el
  texto del traceback, no por una conexión real. Arreglo propuesto en el test: capturar solo stdout en la sonda
  (`2>/dev/null`) o construir la palabra en la sonda (`"con"+"ectado"`).
- **`tests/minimax-cuentas.bats`** (9 tests rojos): el plan lo lista en la verificación, pero la fase A no lo adaptó
  al entorno mínimo. Corre `minimax-construye.sh` con el bwrap real, `env -i` y `$HOME` real: sus mocks leen `$T` y
  `$MINIMAX_KEY_FILE` (no pasan por la lista blanca) y el `claude-switch` falso se pierde. Necesita lo mismo que
  `minimax-construye.bats` (mock de bwrap vía `ENTORNO_MINIMO_BWRAP`, `HOME`/`TMPDIR` temporales, mock que escriba
  en `$(dirname "$PWD")`).

### Decisiones de implementación

- `_entorno_minimo_credenciales_git`: un `remote.*.url` con `ssh://usuario@host` (sin `:`) **no** se rechaza (el
  plan dice «`@` antes del host»; un usuario SSH no es un secreto y bloquearía todos los remotos ssh). Cualquier
  otro esquema con userinfo, o `ssh://` con `usuario:clave@`, sí falla. Si el arquitecto prefiere la regla literal,
  es quitar la excepción de ese `case`.
- Sockets de Docker: la exención de tapado usa `/run`, `/var/run`, `/tmp` y `$HOME` (`_entorno_minimo_bajo_vacios`);
  los «otros sockets» usan la lista ancha de tmpfs (incluye `/var/tmp`), como pide el plan (em8 ahí lo exige).
- Cuarentena en `$STATE/cuarentena/<ronda+1>-<aleatorio>/` (un directorio por detección, único aunque se relance).
- En `verificar_config`, además del inventario se usan `git diff --name-only HEAD_ANTES..HEAD` y las rutas nuevas de
  `git status` respecto de las de antes de la corrida: así un `.claude/settings.local.json` ya existente y sin
  cambios no bloquea cada build.
- Las capturas «antes» se toman al inicio de cada vuelta del `while` (tras `elegir_cuenta`), no una sola vez antes
  del bucle: equivalen y la comparación sigue siendo contra la corrida inmediata.
- El `tee` del lanzador es `tee -a /dev/fd/$logfd` (el `-a` evita el truncado que haría `tee` sin él al reabrir) y
  el comando lanzado cierra `logfd` con `{logfd}>&-`.
- No corrí el rojo/verde con `verificar.sh` ni las pruebas de humo (las registra el coordinador).
