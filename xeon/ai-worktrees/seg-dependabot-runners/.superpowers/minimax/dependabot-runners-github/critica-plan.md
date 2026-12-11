Revisé el plan contra el código. Casi todo coincide con el repo:

- La forma R1 está en `ci.yml:88` y la R2 en `apk.yml:64`.
- El bloque de `RunnersPropiosDelCiTest.php:34-36` coincide literalmente.
- `expresionDeRunnerAnteriorDelCi` está en `JobsLivianosEnGitHubTest.php:59-61` y la fila `'Dependabot va al Xeon'` en `:511-514`.
- Los comentarios de `ci.yml:52`, `apk.yml:57-58` e `imagen.yml:52`, y la fila de `docs/CI-RUNNERS-XEON.md:85`, coinciden con lo que se reemplaza.
- El `if` de `imagen.yml:62-66` es el que dice el plan, y `tests/Pest.php:46-48` solo extiende el `TestCase` de Laravel en `Feature`.
- Los dos evaluadores devuelven `true` para `null != 'dependabot[bot]'`, así que el `triggering_actor` que falta en la tabla vieja no rompe nada (`ExpresionDeActions.php:299-311`, `JobsLivianosEnGitHubTest.php:394-409`).
- El rojo esperado (4 fallan, 2 pasan) es coherente con la expresión actual.

Objeciones:

1. **La Tarea final, paso 4, puede fallar según el idioma de la terminal aunque el código esté bien.** El comando compara `git diff --name-only 5c601a8c..HEAD | sort | tr "\n" " "` con un texto donde `.github/...` va antes que `docs/CI-RUNNERS-XEON.md`. Con un idioma como `es_CL.UTF-8` o `en_US.UTF-8`, `sort` ignora el punto al ordenar. Compara `github…` contra `docs…` y pone `docs/CI-RUNNERS-XEON.md` primero, así que la comparación falla. En 1d no pasa porque `.github` y `tests` quedan en el mismo orden con cualquier idioma, y el plan no dice que el paso 4 se haya medido. **Corrección:** usar `LC_ALL=C sort` en el paso 4, y por consistencia también en la comprobación de alcance de 1d (`git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | …`).

2. **La justificación del riesgo residual en «Fuera de alcance» es incorrecta a medias.** El plan dice que el evaluador propio no soporta `startsWith`, pero el candado nuevo usa `Tests\Support\ExpresionDeActions`, que sí lo soporta (`tests/Support/ExpresionDeActions.php:284`). Solo el evaluador de `JobsLivianosEnGitHubTest.php:331-335` lanza un error ante cualquier función que no sea `fromJSON`. **Corrección:** reescribir esa viñeta así: «cerrarlo exige `!startsWith(github.head_ref, 'dependabot/')`; el evaluador de `JobsLivianosEnGitHubTest.php:331-335` lanza un error ante cualquier función distinta de `fromJSON` y ese test compara la expresión literal; ampliarlo es otro cambio». No bloquea la construcción, pero el implementador y la revisión no deben quedarse con una razón falsa.

CRITICA: OBJECIONES
