Contrasté el plan con el código. El Diagnóstico se sostiene:

- El test de main que resuelve el conflicto existe en `strix-guard/tests/hooks-regression.bats:410-418`, con la aserción `--not --remotes`.
- El gate antepone las rutas del sistema al `PATH` en `strix-guard/strix-guard:172`, que es exactamente la cadena que busca el `grep` de la Tarea 2, línea 3. Además, la suite cambia `HOME` a un directorio temporal (`preflight-allowlist.bats:70`), así que dentro del gate `$HOME/.local/bin` queda vacío y se ejecuta `/usr/local/bin/gitleaks`.
- La diferencia de `pre-vuelo.sh` entre las dos ramas es solo `:18` y `:240`.
- `preflight-allowlist.bats` tiene 12 tests, de (a) a (l). Los skips de (j) y (k) están en `:271-273` y `:290-292`.
- `secreto-gate.bats` en main tiene 15 tests; la rama aporta 2 (`:302` y `:314` del worktree de origen), así que quedan 17.
- El único skip incondicional está en `strix-guard.bats:540`.
- `verificar.sh --rojo` sale 0 cuando el comando falla (`verificar.sh:181-185`), así que "debe salir 0" es correcto.

Objeciones:

1. **Tarea final, línea 1: el número de 3 skips no está medido para 7 de las 12 suites.** `bats tests/*.bats` corre las 12 suites de `strix-guard/tests/`. Siete nunca se ejecutan en la Tarea 1 ni en la Tarea 2: `hallazgos-marcador.bats`, `hallazgos-rango.bats`, `instalar-hooks.bats`, `post-rotacion.bats`, `propagar-instalador-real.bats`, `propagar-hooks-rango.bats` y `salud-hooks.bats`. Ni el Diagnóstico ni la nota de la Tarea 2, línea 4, dicen cuántos `skip` tienen; esa nota solo cubre 4 suites. Si alguna tiene un skip condicional al entorno, la Tarea final falla y el constructor para sin que haya un defecto real. **Corrección:** añadir a la Tarea 2 una línea 6 que corra esas 7 suites con `env -u STRIX_GUARD_GITLEAKS_BIN`, exija `rc=0` y `test "$(grep -c "# skip" <<<"$out")" -eq 0`. Añadir también al Diagnóstico la medición de hoy sobre `a589de9` (número de skips por suite). Si alguna tiene skips, listarlos por nombre en las dos líneas, como se hizo con (j), (k) y `:540`.

2. **Tarea final, línea 4: `universal-pattern-detector --with-semgrep .` revisa el repo entero, no el diff.** La línea 3 limita `red-team-fuzzer` con `--base a589de9`; esta línea no tiene ningún límite. Un hallazgo alto que ya exista en main fuera de los 4 archivos fusionados la haría salir con 1, y la regla del plan ("si cualquier línea sale distinto de 0, PARA") bloquearía por algo que esta rama no introduce. **Corrección:** citar en el Diagnóstico la salida de `universal-pattern-detector --help` y usar la opción de base o de diff si existe. Si no existe, medir hoy su salida sobre `a589de9` y dejarlo escrito así: "exit 1 solo bloquea si algún hallazgo está en uno de los 4 archivos del diff; los hallazgos preexistentes se anotan con su ruta y no bloquean".

No encontré rutas ni SHAs inventados, riesgos de inyección, IDOR, SSRF o de secretos, ni tests que pasarían con el código mal. Las aserciones se encadenan bien con `rc` y `&&`.

CRITICA: OBJECIONES
