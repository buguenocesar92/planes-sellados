# hefesto-scaffold v6-pulido

Rama `bugfix/minimax-v6-pulido` (worktree `/tmp/ai-worktrees/hefesto-scaffold-minimax-v6-pulido`), base `84f9d17`. Revisión Codex, salida 0 (APROBADO). Sin push, PR ni merge: el plan los excluye.

## Qué se arregló

Dos arreglos independientes, cada uno con su propio rojo y su verde:

- **Gateway (Go).** La clave del limitador de tasa era la IP tal cual. Con IPv6 cada dirección distinta era un cliente
  distinto: un atacante con un /64 (2^64 direcciones) evadía el límite y llenaba el mapa de entradas hasta
  `maxRateKeys`, dejando sin servicio a los clientes legítimos nuevos. Ahora `ratelimit.Key` normaliza dentro de
  `Allow` (así ningún llamador futuro puede olvidarla): IPv4 conserva su texto, IPv6 colapsa a su prefijo /64
  canónico, y se descartan puerto y zona. Se cierra de paso el rodeo del `RemoteAddr` con puerto.
- **Motor de datos (Python).** `argparse` aceptaba prefijos ambiguos: `--js`, `--le`, `--am` o `--lim` se tomaban por
  las opciones largas y el comando corría con un valor equivocado en vez de fallar como uso inválido. `allow_abbrev=False`
  queda explícito en los tres parsers (raíz, `version`, `reconcile`), porque `add_parser` no lo hereda del parser padre.

## Verificación

`gateway-go`: `gofmt -l` sin salida, `go vet` limpio, `go test ./... -race` en verde (auth, config, proxy, ratelimit,
server). `data-py`: `ruff check`, `ruff format --check`, `mypy` y `bandit` limpios, `pytest` con 78 passed. Escáneres
estáticos sobre el diff: `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep` 0 ALTO /
0 MEDIO y 1 BAJO (tamaño de `server_test.go`, archivo de test que el plan exige tocar).

La evidencia completa está en `.superpowers/minimax/v6-pulido/verificacion.txt`.

## Fuera de alcance (intacto)

`server.go`, `auth/clientip.go`, `proxy.go` y la semántica de `TrustedProxies`; `maxRateKeys`, `inactivityTTL`,
`purgeInterval` y el algoritmo de purga; la lógica de conciliación y los esquemas de `data-py`.

## Nota de entorno

El `.venv` de `data-py` (ignorado por git) tenía `bin/python` como enlace simbólico a `/usr/bin/python3`, y la guarda
de enlaces simbólicos de la revisión rechaza eso dentro del repo. Se reemplazó el enlace por una copia del intérprete
dentro del `.venv`: el entorno sigue funcionando igual (los 78 tests siguen en verde).
