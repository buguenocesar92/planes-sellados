Revisé el plan contra el código y contra la evidencia de r2 (`verificacion.txt` y `bloqueo.md` de r2). Encontré cuatro objeciones; la primera rompe la entrega por sí sola.

1. **Los verdes de las Tareas 1, 2 y 3 fallan si se vuelven a correr ahora** (`plan.md:113-115`). El plan pide registrar otra vez, bajo r3, el comando de Verificación de cada una sobre el HEAD actual (`71d18fe6`). Esos comandos se escribieron para el estado que había justo después de cada tarea:
   - **Tarea 1** (`plan.md:184`): exige `grep -c "cherry picked from commit" = 4` en `8b0321ca..HEAD`. Hoy hay 5, porque `b3021818` (Tarea 2) también es un `cherry-pick -x` (`plan.md:236`). Sale con `exit 1`.
   - **Tarea 2** (`plan.md:232`): su primer paso es `php -l tests/Feature/IdentidadDeClientesFueraDelArbolTest.php`. Ese archivo ya no existe: la Tarea 4 (`f34c3cf6`) lo movió a `tests/Generador/`. El barrido además excluye la ruta vieja, así que ahora también escanearía el test movido.
   - **Tarea 3** (`plan.md:365`): exige `git diff --numstat HEAD -- .github/workflows/ci.yml` = `12\t2`. `2f6170eb` ya está commiteado, así que el diff contra HEAD sale vacío.

   Según la memoria del proyecto («la compuerta exige el último verde», «un comando mal escrito deja la compuerta en rojo para siempre»), registrar esos tres rojos deja a r3 bloqueado sin vuelta atrás.

   **Corrección:** en la sección «r3», reemplazar «registra de nuevo el comando de Verificación de cada una» por comandos fijados a los SHA de cada commit, que valen con cualquier HEAD posterior:
   - **T1:** `git log --format=%B 8b0321ca..dde1062e | grep -c "cherry picked from commit"` = 4. El resto de las comprobaciones se hace con `git show dde1062e:<ruta> | php -l` y `git show dde1062e:.env.example | …`.
   - **T2:** `git show b3021818:tests/Feature/IdentidadDeClientesFueraDelArbolTest.php | php -l`. Las aserciones YAML se hacen sobre `git show b3021818:.github/workflows/ci.yml`, y `git diff --check 8b0321ca b3021818`.
   - **T3:** `test "$(git diff --numstat b3021818 2f6170eb -- .github/workflows/ci.yml | cut -f1,2)" = "$(printf "12\t2")"`, más ESTATICO y actionlint sobre el árbol actual.
   - **Alternativa:** declarar que la compuerta de r3 toma de r2 la evidencia de las Tareas 1 a 4 y no registrar nada para ellas.

   Hay que decir además, explícitamente, si la compuerta de r3 exige un `--rojo` por tarea. Si lo exige, la frase «los `--rojo` de las Tareas 3 y 4 no se repiten» la deja en rojo. En ese caso hay que indicar cómo se cumple, por ejemplo con un rojo reproducible sobre `b3021818`: `git show b3021818:.github/workflows/ci.yml > /tmp/x.yml` y el script estático apuntado a ese archivo.

2. **La precondición de la Tarea 5 no comprueba lo que dice** (`plan.md:519`). El comando es `test "$(… md5sum)" = "$(… md5sum)"; test "$(grep -c …)" = 1`, sin `set -e`. Si las líneas 78-82 no son `ORIG`, el primer `test` falla pero se ignora, y el código de salida es solo el del `grep -c`. El constructor tendría un `exit=0` falso y seguiría.
   - **Corrección:** anteponer `set -e;` o unir las dos comprobaciones con `&&`.
   - Este verde de «tarea 5» se registra antes del arreglo. Conviene etiquetarlo en el plan como precondición, para que el revisor no lo tome por el verde de 5b.

3. **El hook pre-commit de Pint puede reescribir 5b después del verde, y nada lo detecta.** Es justo lo que tumbó r2 (`r2/bloqueo.md:5-8`). El verde del paso 4 se mide antes del commit. Si Pint toca algo de `AdminPanelProvider.php` al commitear (el `use` nuevo, la clausura, el `catch`), lo commiteado ya no es lo verificado.
   - **Corrección:** después del commit 5b, registrar un verde adicional: `bash $S/verificar.sh muni-p0-perfil-institucion-r3 5 'set -e; python3 …/r3/estatico5b.py; test -z "$(git status --porcelain -- app/Providers/Filament/AdminPanelProvider.php)"; test "$(git show --numstat --format= HEAD -- app/Providers/Filament/AdminPanelProvider.php | cut -f1,2)" = "$(printf "11\t1")"; test "$(git show --name-only --format= HEAD)" = "app/Providers/Filament/AdminPanelProvider.php"'`.
   - Añadir la regla: si Pint cambia el archivo en el commit, para y escribe `bloqueo.md` con `git show HEAD`.

4. **La Tarea final no dice cuándo se lanza el rojo de comportamiento en GitHub ni cuál es su resultado esperado** (`plan.md:542-547`). `ci-github.sh` sobre la rama `rojo/…` sale distinto de 0 por el caso nuevo, pero también puede fallar por otros checks del workflow (E2E, generador). Así, «el único caso rojo es X» depende de que el coordinador lea un log a mano. No es un criterio verificable.
   - **Corrección:** fijar el criterio en el job `tests`: el log contiene `FAILED` exactamente para «en producción sin tenant el login del panel responde y se llama Administración», y `Tests: 1 failed`.
   - Para que la evidencia no quede ambigua, indicar con qué marca (`--rojo`) y con qué SHA exacto (`71d18fe6`) se registra.

Lo demás coincide con el código:
- `tests/Feature/Sitio/PieDelSitioTest.php:5-10` y `:120-140` calzan con `USOS` y `CASOS` de `estatico5b.py`.
- `AdminPanelProvider.php:78-82` coincide con `ORIG`.
- `use App\Exceptions\TenantNoConfigurado;` va antes de `AvatarLocalProvider` (`AdminPanelProvider.php:5`), en orden alfabético correcto.
- El rojo esperado de 5b (pasan la 1 y la 2, falla la 3) es correcto.
- No veo riesgos nuevos de inyección, IDOR, SSRF ni secretos más allá del riesgo residual de `ci.yml`, que el plan ya declara.

CRITICA: OBJECIONES
