Revisé el plan contra `verificar.sh`, `claude-arquitecto.sh:1308-1334`, `tests/aislar.bash`, `tests/claude-arquitecto.bats:1-58`, `CLAUDE.md:74-75` y `~/bin/carga-segura`. Las rutas, el lugar donde se inserta el aviso (entre `sellar_plan` y el `echo "SELLADO"`, líneas 1332-1333), `$SECCION` en la línea 8, el uso `carga-segura <nombre> -- <cmd>` y el contrato de `verificar.sh` existen y coinciden con lo que dice el plan. Quedan seis objeciones.

1. **`gh auth token` queda fuera del host fijo (precisión 16).** La precisión 16 solo cubre las llamadas `gh api`. La llamada que obtiene el token es `gh auth token --user <cuenta>` (línea 64) y no lleva `--hostname` ni `env -u GH_HOST`. Si la sesión tiene `GH_HOST=evil.example`, esa llamada busca el token en otro host y puede fallar o traer una credencial equivocada. El test 23 no lo detectaría, porque solo revisa las líneas `api`.
   **Corrección:** el token se pide con `env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN -u GH_TOKEN gh auth token --hostname github.com --user <cuenta>`.
   - El mock de `gh` reconoce `auth token` aunque los flags vengan en cualquier orden y toma el valor que sigue a `--user`.
   - El test 23 comprueba también que la línea `auth token` del log lleva `--hostname github.com` y que `GH_HOST` no aparece en el entorno que registra el mock en esa llamada.

2. **El test 22 (sin `jq`) no puede correr como está escrito.** Su `PATH` no incluye `timeout`, y la precisión 18 exige envolver cada test en `timeout 30`. Con `PATH=dir timeout 30 bash …`, bash busca `timeout` en el `PATH` nuevo y el test termina con 127, no con 2. Tampoco están `env`, que usa la precisión 16, ni `mktemp`, `grep` o `dirname`, si el script los llama antes de comprobar `jq`.
   **Corrección:**
   - La invocación queda así: `run timeout 30 env PATH="$dir" "$(command -v bash)" "$BATS_TEST_DIRNAME/../scripts/ci-github.sh" --repo Hefesto-spa/x --sha "$SHA" --timeout 5 --intervalo 0`. `timeout` y `env` se resuelven con el `PATH` del test, y solo el script corre con el `PATH` recortado.
   - Se agregan `env`, `mktemp`, `grep` y `dirname` a la lista de enlaces.
   - Queda escrito que la comprobación de `jq` es lo primero que hace el script, antes de cualquier otro comando externo.

3. **La segunda verificación de la Tarea 3 falla si se corre antes del commit (precisión 23).** `git diff --numstat "$(git merge-base HEAD main)" HEAD -- CLAUDE.md` compara solo contra lo ya commiteado. El flujo es rojo → mínimo → verde → commit, así que verificar antes de commitear da cadena vacía distinta de `1\t1`, y la evidencia queda en rojo.
   **Corrección:** quitar el `HEAD` final y usar `git diff --numstat "$(git merge-base HEAD main)" -- CLAUDE.md | cut -f1,2`, que compara la base con el árbol de trabajo. La otra opción es indicar en la tarea que esa verificación se corre después del commit.

4. **Agrupar por `name` puede dar verde con un check que falló (precisión 5).** Si dos workflows distintos tienen un job con el mismo nombre (por ejemplo `test` en `ci.yml` y en `e2e.yml`), el de `id` menor se descarta aunque sea `failure`. Ningún test cubre este caso.
   **Corrección:**
   - La clave pasa a ser `(check_suite.id, name)`; con `jq`: `group_by([.check_suite.id, .name]) | map(max_by(.id))`.
   - Un run `cancelled` de otra suite solo se ignora si existe un run posterior con el mismo `name` que no está cancelado. Un `failure`, `timed_out` u otro estado no verde nunca queda reemplazado por un run de otra suite.
   - **Test 24:** `{id:1, name:"test", check_suite:{id:10}, failure}` y `{id:2, name:"test", check_suite:{id:20}, success}` salen 1.
   - Los tests 20 y 21 deben poner `check_suite.id` en los fixtures.

5. **El test 19 contradice la precisión 18.** Su comando literal no pasa `--timeout`, así que usa el valor por omisión de 5400 s. La precisión 18 dice que ningún test usa el timeout por omisión y que todos van envueltos en `timeout 30`, pero un `bats` dentro de `verificar.sh` no lo lleva.
   **Corrección:** el comando del test 19 queda `"bash $BATS_TEST_DIRNAME/../scripts/ci-github.sh --repo Hefesto-spa/x --sha $SHA --timeout 5 --intervalo 0"`, y la llamada a `verificar.sh` se envuelve en `timeout 30`.

6. **Salida 4 tarda demasiado y CLAUDE.md queda contradictorio (menores).**
   - Con el timeout por omisión de 5400 s, un commit cuyo workflow no corre en esa rama espera 90 minutos para devolver 4, con el candado de `verificar.sh` tomado. **Corrección:** agregar `--gracia-sin-checks <s>` (por omisión 600). Si en ese plazo no apareció ningún check, sale 4 antes del timeout. Test: con `--gracia-sin-checks 1 --timeout 5` y la lista vacía, sale 4 en menos de 3 s.
   - La sección «Verificación» de `CLAUDE.md` sigue diciendo «PHPStan nivel 8 y tests en verde en cada tarea». Esa línea contradice la línea 75 nueva, y la Tarea 3 prohíbe tocar cualquier otra. **Corrección:** permitir esa segunda línea, con este texto: «Test focal en verde en cada tarea; PHPStan nivel 8 y suites completas en GitHub (`ci-github.sh`)». El numstat esperado pasa a `2\t2`.

CRITICA: OBJECIONES
