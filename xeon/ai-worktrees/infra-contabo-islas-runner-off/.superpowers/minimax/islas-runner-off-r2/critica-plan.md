Revisé el plan contra el código real. El worktree está en detached sobre `e92440b`, que es la base: la versión de la base de `tests/hefesto-islas.bats:157-194` coincide con lo que dice el Diagnóstico, el archivo tiene 13 `@test`, `.superpowers/` está en `.gitignore:12` y el brief del carril existe y respalda `ARQUITECTO_CADENA=claude`. La composición `"$sin_tls | $ic10"` es jq válido. Aun así, hay tres objeciones.

1. **Una regla choca con el procedimiento de bloqueo.** En «Reglas para el constructor» (`plan.md:80`) se prohíbe «tocar `.superpowers/` salvo con `verificar.sh`». Pero `plan.md:83`, `:85`, `:93`, `:146` y `:160` le piden al constructor escribir `bloqueo.md`, que vive en `.superpowers/minimax/islas-runner-off-r2/`. Un implementador que sigue el plan al pie de la letra no puede cumplir las dos cosas. Además, el plan nunca dice dónde va `bloqueo.md`.
   **Corrección:** cambiar la regla por «tocar `.superpowers/` salvo con `verificar.sh` y salvo crear `/home/cesar/ai-worktrees/infra-contabo-islas-runner-off/.superpowers/minimax/islas-runner-off-r2/bloqueo.md`». Usar esa ruta absoluta en cada mención de `bloqueo.md`.

2. **Los tests pasarían aunque la resolución del conflicto quedara mal.** El paso 4 dice «partir de la versión de la base» y deja el resto a mano. Ningún test detecta dos errores posibles:
   - Borrar las dos aserciones `[...] = '[false,false]'` (líneas 118 y 129 del bloque): el test de migración seguiría verde solo con `del(.runner)`.
   - Perder hunks de la rama en otras partes de `tests/hefesto-islas.bats` que se fusionaron solos: al copiar el archivo de la base se descartan sin que nada falle.

   **Corrección:** agregar al paso 5 y a «Tests de aceptación» una verificación registrada con `verificar.sh … 1`:
   - `git -C … diff e92440b4941c554ff139ea2af997daa21f8e6b6a -- tests/hefesto-islas.bats`: debe mostrar solo las 3 líneas de comentario más `local ic10=…`, las dos aserciones `'[false,false]'` y las dos comparaciones que cambian de `"$sin_tls"` a `"$sin_tls | $ic10"`. Lo más simple es fijarla con `grep -c` exactos: `grep -cF "\$sin_tls | \$ic10" tests/hefesto-islas.bats` = 3 y `grep -cF "'[false,false]'" tests/hefesto-islas.bats` = 2.
   - `git -C … diff HEAD -- tests/hefesto-islas.bats`, hecho antes del commit contra el HEAD de la rama: no debe quitar ninguna línea que la rama tuviera fuera del test de migración.

3. **El set de regresión local está calculado sobre una base vieja.** Las tres suites extra del paso 6 salen de `.superpowers/minimax/islas-runner-off/plan.md:78-86`, que se escribió antes de los 121 commits que trae la base. IC-10 cambia el `runner` de `islas/portal.yml` e `islas/control.yml`, y quedan fuera dos grupos de suites que leen esas islas reales:
   - Las que `tests/hefesto-islas.bats:216` clasifica como «migrados»: `isla-calify`, `islas-entrada`, `borde`, `firewall-cloudflare`, `islas` y `multi-servidor` (`isla-portal-tunel` e `islas-runner-opcional` ya están en el set).
   - El mixto `islas-canales-rol` (`:207`), que también lee las islas reales.

   Esta rama nunca tuvo PR, así que nunca pasó por el CI completo. Si una de esas suites falla, se descubre recién en el CI de la PR (y eso cuesta un r3).
   **Corrección:** agregar al paso 6, de a uno y con `carga-segura`, esas 7 suites: `isla-calify`, `islas-entrada`, `borde`, `firewall-cloudflare`, `islas`, `multi-servidor` e `islas-canales-rol`.
   Hay una salvedad: en este equipo hay 11 rojos base que son del entorno, no de la rama. Si alguna suite falla, comparar contra un `git worktree` de `e92440b` antes de abortar. Solo se aborta si el rojo no aparece también en la base.

CRITICA: OBJECIONES
