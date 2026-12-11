## Crítica del plan `x197-req-portal-r2`

Contrasté el plan con el código del worktree y no encontré nada que bloquee su ejecución.

**Diagnóstico confirmado contra el código**
- `tests/Feature/ListadosSinConsultasPorFilaTest.php:36` declara la función global `consultasDelListado(Closure $accion): int`.
- `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php:13` declara otra con el mismo nombre, `consultasDelListado(object $test, User $u): int`. Se usa solo en las líneas 36, 38 y 40. Por eso el conteo esperado de `consultasDelListadoDelPortal`, que es 4 (la declaración más tres llamadas), es correcto.
- Los tests que nombra el grep de `lista.txt` existen donde dice el plan: `ListadosSinConsultasPorFilaTest.php:114` y `PortalListadoTest.php:65`. Los prefijos buscados se cortan antes de la palabra con acento («más»), así que no hay problema de codificación.
- `phpunit.xml:16-19` excluye `tests/Generador/fixtures`. Eso respalda dejar fuera de alcance las funciones `veterinaria*` repetidas. También coincide con el `:(exclude)` de la verificación de la Tarea 1.
- No hay copia del test del portal en `presets/modulos/requerimientos/`. Renombrar la función no deja un choque latente en los proyectos generados.
- `vendor/bin/{pest,pint,phpstan}` y `vendor/autoload.php` existen en el worktree, así que las verificaciones locales pueden correr.
- El paso de la CI en `.github/workflows/ci.yml:99` es exactamente `./vendor/bin/pint --test`, como dice la Tarea final.
- `.githooks/pre-commit` solo se ejecuta en el commit de merge cuando hay conflicto; `git merge` limpio no lo dispara y no existe un `pre-merge-commit`. En ese caso el hook pasa Pint por todos los `.php` en stage (`pre-commit:35-53`), y el plan ya lo cubre con su `test -z "$(git diff --name-only HEAD^2 HEAD …)"`.

**Solidez de las pruebas**
- El rojo y el verde usan el mismo comando, como exige la compuerta.
- El verde por sí solo podría pasar en vacío: si `carga-segura` o Pest fallan sin imprimir el mensaje, `! (… | grep -q …)` sale 0. Dos verificaciones lo impiden: la carga directa de los dos archivos tiene que salir 0, y la lista tiene que nombrar un test de cada archivo.
- `pest --list-tests` sobre todo `tests/` detecta cualquier otra función o clase redeclarada tras el merge, incluidas las que el regex `^function` no ve.

**Observaciones menores (no bloquean)**
1. Los pasos finales 4 y 5 corren `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre todo el repo, no sobre el diff. Después de traer 47 commits de develop podrían marcar código anterior al cambio, y el constructor pararía con `bloqueo.md` sin que este cambio tenga la culpa. El plan ya manda parar y documentar en ese caso, así que el resultado es seguro; solo puede costar una ronda.
2. La premisa de que `composer.lock` no cambia con el merge sale de `merge-tree`. Si resultara falsa, PHPStan y la carga local fallarían. Eso no ocultaría nada: terminaría en `bloqueo.md`.

**Seguridad**
Solo se renombra una función de test y se hace un merge. No toca rutas, autenticación, tokens ni entradas externas, así que no aparecen vectores de inyección, IDOR ni SSRF. El plan prohíbe push, Docker y `CARGA_MAX*`.

CRITICA: SIN_OBJECIONES
