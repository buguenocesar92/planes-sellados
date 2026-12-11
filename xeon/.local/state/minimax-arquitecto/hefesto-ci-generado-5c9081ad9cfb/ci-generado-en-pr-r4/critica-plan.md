Revisé el plan contra el código. Casi todo lo que afirma se sostiene:

- Los nombres de los 5 pasos y del job coinciden con `generador.yml:38,264-294`.
- El caso «conserva lo que trajo develop» existe (`tests/Generador/GeneradoEnPullRequestTest.php:290-298`). Su fallo previo al merge imprimirá `fromJSON(`, porque eso trae el `runs-on` de `generador.yml:41`.
- `verificar.sh` corre cada comando con `bash -c` (`verificar.sh:175`), así que los `exit 0` de 6c y 6d funcionan.
- `base.txt` lo escribe `sellar` (`claude-arquitecto.sh:732`) y lo lee `revisar` (`:1138`).
- La compuerta exige los dos escáneres, porque cambian archivos `.yml` y `.php` (`comprobar-entrega.sh:170-184`), y el plan los incluye.
- El r3 confirma que el único conflicto es `CHANGELOG.md`.

Quedan estas objeciones:

1. **Un comando largo cortado por el límite de tiempo deja el slug inutilizable a mitad del merge.** El paso 6c usa `timeout 1800` (30 min). Además, `carga-segura` puede esperar sin límite (ya pasó antes), y las corridas de Pest de la Tarea 1 también van con `carga-segura`. Si la herramienta Bash del constructor corta `verificar.sh` a los 10 minutos, queda un `### VERIFICAR inicio` sin su `fin`. Desde ahí, toda verificación siguiente sale con 65 (`verificar.sh:148-154`). Encima pasaría con el merge en curso, y la PHPStan de 6c nunca se midió en r3 (r3 se detuvo antes).
   **Corrección:** agregar a «Reglas para el constructor»:
   - Todo `verificar.sh` cuyo comando incluya `carga-segura`, `pest` o `phpstan` se lanza en segundo plano (`run_in_background: true`, o `nohup bash $S/verificar.sh … > /tmp/cigen-r4-<n>.out 2>&1 &`) y se consulta hasta que termine. Nunca se lanza en primer plano con el límite por defecto.
   - En 6c, bajar a `timeout 540` o declarar que la llamada va en segundo plano.
   - Nunca se lanzan dos `verificar.sh` a la vez.

2. **El paso 7 (`git commit`) vuelve a correr el hook completo sin control de tiempo.** `.githooks/pre-commit:20-22,43,132` corre gitleaks, Pint y PHPStan sobre todos los `.php` del merge, sin `carga-segura` ni `timeout`. Si la herramienta mata el commit, el merge queda a medias y puede quedar `.git/index.lock`. Ningún paso del plan cubre ese estado.
   **Corrección:** el paso 7 corre en segundo plano, con salida a `/tmp/cigen-r4-commit.out`, y se consulta hasta que termine. Si el proceso muere sin terminar:
   - Si existe `.git/index.lock`, escribir `bloqueo.md` con `ls -la .git/index.lock`, `git status --porcelain --untracked-files=no | head -50` y la salida, y parar. Sin abortar y sin reintentar.
   - Si no existe y sigue `.git/MERGE_HEAD`, `git merge --abort` y `bloqueo.md`.

3. **El script de Publicación §3 no hace lo que el texto describe al fallar.** Con un fallo, el script solo agrega el JSON de jobs a `ci-publicacion.md` y sale con 1. El texto en cambio pide distinguir «Instalar dependencias (PR sin secretos)» y «Copias locales…» (limitación conocida) de cualquier otro paso (defecto del merge), con `gh run view --log-failed`. Así, el coordinador clasifica a mano y sin criterio fijo.
   **Corrección:** dentro del bloque `[ "$ok" = true ] || { … }`, antes del `exit 1`:
   - Calcular `F=$(gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --json jobs --jq '[.jobs[].steps[] | select(.conclusion=="failure") | .name] | unique | join(", ")')`.
   - Si todo `F` está dentro de {«Instalar dependencias (PR sin secretos)», «Copias locales de hefesto/* desde vendor del scaffold (PR sin secretos)»}, escribir «limitación conocida de la opción B…» en `$B`; si no, escribir «defecto del merge: $F».
   - En los dos casos, `gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --log-failed | tail -200 >> "$B"`.

4. **Referencias de línea del hook algo corridas.** El plan cita `pre-commit:35-50` (Pint) y `:70-83` (rutas de PHPStan). Lo real es `:34-54` y `:71-83`, con la expresión `sed` en `:72-75`. No cambia ningún comando.
   **Corrección:** citar `.githooks/pre-commit:34-54`, `:72-75` y `:131-144`.

CRITICA: OBJECIONES
