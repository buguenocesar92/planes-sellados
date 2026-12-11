Revisé el plan contra el código real. **Ninguna objeción bloquea la ejecución.** Los hechos en los que se apoya son correctos:

- `scripts/preflight.sh:1` es `#!/bin/sh`, y en `:101` está el `[ "$CA_SANEADA" -nt "$REFERENCIA" ] || {` que se va a sustituir, con el mensaje de `:102` que el test busca. La referencia se crea en `:93-95` y el borrado previo está en `:94`.
- `compose.yaml:45-50` y `deploy/compose.supabase.yaml:26-31` lanzan el preflight con `/bin/sh` en `postgres:17-bookworm`. No hay variante alpine/busybox donde `find -H` pudiera faltar.
- `.github/workflows/ci.yml:39` es literalmente el comando que reproducen 1b y 1d. El `PATH=` va delante de `xargs`, que lo hereda al ejecutar `shellcheck`, así que 1b sí usa la 0.9.0.
- `tests/preflight_runtime.bats`:
  - El bloque `GUARD_ESCRIBE_CA` está en `:56-58`, y el guard recibe `TLS_DESTINO_CA_SANEADA` del preflight (`:97`).
  - El test de referencia existe en `:227`.
  - El preflight que corre la suite es una copia del real (`:40`), así que la mutación de 1a-bis sí llega al test.
  - Con la mutación `[ -f ]`, el psql de mentira (`:66-77`) deja salir «Preflight OK» con status 0, así que el test nuevo falla como se busca.
- Las siete suites de 1d existen y `tests/stubs/docker` también.
- `ci-github.sh` acepta `--repo`, toma el `sha` de `HEAD` (`:58-63`) y el dueño `Hefesto-spa` está asignado a la cuenta correcta (`:82`).
- `comprobar-entrega.sh` (regla 3, `:126-130`) solo mira el último bloque `rojo=0` de cada comando. Por eso 1a-ter (en verde) seguido de 1d (en verde) es coherente con la evidencia.
- El orden 1a-bis (`--rojo`) antes que 1a-ter evita el falso verde de `bats -f` cuando el filtro no encuentra ningún test (sale 0 con «0 tests»).

Observaciones que no bloquean; corregirlas sería opcional:

1. **`GUARD_ARGS` sin definir en el test nuevo.** El guard de mentira hace `printf … >> "$GUARD_ARGS"` (`tests/preflight_runtime.bats:55`). Sin la variable, la redirección a `""` falla y deja ruido en `$output`. No afecta al resultado, y los tests de `:197` y `:227` hacen lo mismo. Corrección opcional: añadir `GUARD_ARGS="$BATS_TEST_TMPDIR/args-guard.txt"` al `run env` del test nuevo.
2. **`touch -d` es de GNU.** Para ser coherente con el motivo del cambio (POSIX), mejor `touch -t 200001010000 "$TLS_DESTINO_CA_SANEADA"`. Ahora no cambia nada: shellcheck no revisa los `.bats` y el CI corre en Linux.
3. **El código 64 de `ci-github.sh` no está contemplado.** Sale 64 si los argumentos o el sha no valen (`ci-github.sh:21-78`). La regla «Las tres deben salir 0» ya lo cubre, pero para que el constructor no improvise conviene cambiar «Si sale 2, 3, 4 o 124» por «Si sale 2, 3, 4, 64 o 124, reportar y parar».
4. **Posible test inestable (riesgo previo, ya declarado fuera de alcance).** En este PR la suite bats todavía no ha corrido en la CI: el job se cae antes, en «Sintaxis de los scripts». La marca de tiempo que guarda Linux es poco precisa (un intervalo de reloj del kernel). Si `touch "$REFERENCIA"` y el guard escriben en el mismo intervalo, el test de `:212` puede fallar de forma intermitente en el runner. Eso pasa igual con `-nt` y con `find -newer`. El plan ya manda reportar sin corregir si `ci-github.sh` sale 1 por bats. Basta con saber que ese rojo, si aparece, no lo causa este diff.

CRITICA: SIN_OBJECIONES
