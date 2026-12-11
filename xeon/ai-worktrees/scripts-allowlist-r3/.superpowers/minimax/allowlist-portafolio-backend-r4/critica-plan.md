No encontré objeciones que bloqueen el plan. Lo contrasté con el código real:

- **Base y suites.** `strix-guard/tests/` tiene las 13 suites que el plan cuenta en el Diagnóstico 8, incluida `instalar-hook-canonico.bats`.
- **Test de main que corre la Tarea 1.** `strix-guard/tests/hooks-regression.bats:410-418` existe con el nombre exacto que usa la línea 3 de la Tarea 1. Su aserción también existe: `llamada secreto $local --not --remotes $top`.
- **El gitleaks falso no llega al gate.** `strix-guard/strix-guard:172` es exactamente `export PATH="$HOME/.local/bin:/usr/local/sbin:/usr/local/bin:…:$PATH"`, y el `grep` de la línea 3 de la Tarea 2 lo encuentra. Además, `preflight-allowlist.bats:70` cambia `HOME` a un directorio temporal, así que `$HOME/.local/bin` no tiene ningún gitleaks. El gate usa `/usr/local/bin/gitleaks`, que es justo el binario cuya versión fija la línea 1.
- **Skips (j) y (k).** En `preflight-allowlist.bats` del worktree de origen están en las líneas 269-273 y 286-292, con nombres `preflight (j)` y `preflight (k)`. Hay 12 tests, de (a) a (l). Con `env -u STRIX_GUARD_ALLOWLIST_DIR_REAL` y sin `*.toml` en `allowlist/`, los dos se saltan siempre.
- **Skip incondicional.** `strix-guard/tests/strix-guard.bats:539-540` coincide con el texto «pre-push reenvia stdin al hook previo y coexiste con setup-ai-gitflow.sh» que buscan la línea 4 de la Tarea 2 y la línea 1 de la Tarea final.
- **`verificar.sh`.** En `verificar.sh:112` y `:175` se ve que corre `bash -c` en la raíz del repo, así que funcionan `<<<`, `cd strix-guard` y el patrón `; rc=$?` de los comandos. La evidencia queda en `.superpowers/minimax/allowlist-portafolio-backend-r4/`, que no está versionada, así que no entra en el commit de fusión ni en los diffs `be07125..HEAD`.
- **shellcheck.** Las primeras líneas de `pre-vuelo.sh` no hacen `source` de archivos relativos. Comparar `shellcheck -x` sobre una copia sola en `$t` no debería dar avisos SC1091 que no estén en el original.

Tres observaciones menores, que no bloquean:

1. El paso 0 de la Tarea 1 hace una verificación normal antes del `--rojo`. Eso choca en la letra con la regla «el `--rojo` primero» de «Reglas para el constructor». La ronda 1 ya lo aceptó a propósito; si `revisar` exige que el primer bloque de la tarea sea rojo, ese paso habría que pasarlo a precondición sin `verificar.sh`.
2. En la línea 1 de la Tarea final, la segunda condición acepta cualquiera de los tres nombres sin exigir cada uno una vez. Como los nombres de los tests son únicos y la línea 4 de la Tarea 2 ya fija el skip incondicional, alcanza.
3. No pude comprobar dos cifras porque no tengo shell: que `secreto-gate.bats` tenga 17 tests y que la fusión dé un solo conflicto. Si fallan, los mismos comandos del plan lo detectan con `bats --count` y `--diff-filter=U`, y el plan manda parar.

CRITICA: SIN_OBJECIONES
