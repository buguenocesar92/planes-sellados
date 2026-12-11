## Crítica del plan `seg-ci-filtros`

Comparé el plan con `.github/workflows/ci.yml` completo y con los 12 tests que lo leen.

**Lo que está bien:**
- Las líneas que cita el plan son correctas.
- Ningún test de Pest lee `vision/app`, `vision/tests`, `transcriptor/app` ni `transcriptor/tests`. Solo se leen los Dockerfiles, en `tests/Unit/VersionDePythonFijadaPorDigestTest.php:61-62`, así que la lista cerrada de la regla 4 se sostiene.
- `shellcheck`, `jq`, `actionlint`, `vendor/bin/pest` y `lint-workflows.sh` existen.
- Las variables de entrada pasan por `env:` y no se interpolan en `run:`, así que no hay inyección.

### Objeciones

1. **El plan choca con un test que tiene una lista cerrada, y el constructor queda sin salida.**
   - `tests/Feature/JobsLivianosEnGitHubTest.php:31` fija `'ci.yml' => ['ya-probado', 'tests', 'seguridad', 'transcriptor', 'vision', 'cambios-terreno']`.
   - El test de las líneas 641-672 exige con `assertSame` que **solo** esos jobs tengan `RUNNER_CI_LIVIANO` en su `runs-on`.
   - El plan pide para `cambios` y `ci-listo` el «mismo `runs-on` que `cambios-terreno`» (`ci.yml:1105`), que sí contiene `RUNNER_CI_LIVIANO`. El test cae.
   - El plan también dice «si uno cae, se ajusta el YAML, nunca el test». El constructor tendría que elegir a ciegas otro `runs-on`, como el de `redis-reinicio`, y contradecir el plan.
   - **Corrección:** autorizar en el plan, de forma explícita, que se agreguen `'cambios'` y `'ci-listo'` a la lista de `JobsLivianosEnGitHubTest.php:31`. Es ampliar la lista, no relajar el candado, y así les aplican también la expresión exacta (579-593) y la tabla de verdad (674-692). Hay que listar ese archivo entre los que la Tarea 1 modifica.

2. **El diagnóstico contradice a la regla.**
   - La línea 24 dice «…y ningún test cita ese archivo», lo que suena a un grep dinámico.
   - La regla 4 dice «Sin grep dinámico sobre `tests/`».
   - **Corrección:** reescribir la línea 24 así: «Ningún test de Pest lee `vision/{app,tests}` ni `transcriptor/{app,tests}` (verificado: solo los Dockerfiles, `VersionDePythonFijadaPorDigestTest.php:61-62`; `HilosDeServiciosPesadosTest.php:20` es un comentario). Por eso la lista es cerrada y estática.»

3. **El test de estructura deja sin cubrir el cableado de `cambios`.** Si un nombre de output está mal escrito, todo corre siempre (falla abierto) y ningún test lo nota. Además, nada en `ci-listo` usa `NECESIDADES` si falta la variable. **Corrección:** agregar al test de estructura estas aserciones:
   - `jobs.cambios.outputs.{pest,e2e,vision,transcriptor}` == `${{ steps.filtro.outputs.<clave> }}`.
   - El paso con `id: filtro` tiene `env.EVENTO`, `env.BASE_REF` y `env.BASE_DEL_PR` con las expresiones exactas, y su `run` contiene `tools/ci/cambios-por-ruta.sh`.
   - El checkout de `cambios` lleva `fetch-depth: 0`.
   - `ci-listo` tiene `env.NECESIDADES` == `${{ toJSON(needs) }}` y su `run` contiene `tools/ci/ci-listo.sh`.
   - Ni `cambios` ni `ci-listo` tienen `permissions` ni `continue-on-error`.

4. **En `ci-listo.sh` faltan casos de borde.** Solo se prueba que falte la clave `cambios`. **Corrección:** agregar estos casos:
   - Falta `ya-probado` → 1.
   - Falta `cambios-terreno` → 1.
   - `NECESIDADES` vacío o JSON inválido → 1.
   - `tests` en `skipped` con `cambios.result == "failure"` → 1.

5. **El script debe escribir las cuatro claves de una sola vez.** Con `set -uo pipefail` y sin `-e`, un error a mitad de camino (por ejemplo una variable sin definir) podría dejar escritas solo algunas líneas. **Corrección:**
   - Exigir que el script calcule las cuatro variables y las escriba juntas al final, en un único `printf` hacia `$GITHUB_OUTPUT`.
   - Si `EVENTO` está vacío, tratarlo como «no es PR» (regla 1).
   - Caso de prueba: `EVENTO` sin definir → t/t/t/t.

6. **El `if` de `ci-listo` deja un hueco.** Con `!cancelled()`, si la corrida se cancela, «CI listo» queda en `skipped`. El propio `ci.yml:78-79` recuerda que un job saltado cuenta como éxito para un check requerido. Hoy no hay protección de rama, pero el objetivo declarado es un único check resumen. **Corrección:** usar `if: ${{ always() }}`. Así una corrida cancelada deja «CI listo» en rojo, porque el script ya trata `cancelled` como 1. El test de estructura debe exigir ese valor.

7. **El comando `gh` va a dar 404.** `gh pr checks … -R Graneros-Municipalidad/seguridad-graneros` sin token de la cuenta municipal choca con la regla fija del `CLAUDE.md` global: la cuenta activa por defecto no ve los repos de la organización. **Corrección:** anteponer `GH_TOKEN="$(gh auth token --user muni-graneros)"`. Confirmar antes que esa cuenta ve `Graneros-Municipalidad`; si no, nombrar la cuenta que sí la ve.

8. **Falta precisar el criterio de aceptación de la prueba posterior al merge.** **Corrección:**
   - Exigir también `Vision (ruff, pytest)` en `pass` y `Transcriptor (pytest, sin modelos)` en `skipping`.
   - Exigir que `Escenarios de terreno` y `Redis sobrevive al reinicio` sigan en `pass`, porque no se filtran.
   - Dejar escrito que esa corrida no cuenta como árbol probado para la release (`ci.yml:205-206`) y que el push a develop lo vuelve a correr completo.

9. **Hay un acoplamiento con `e2e-android` que conviene dejar escrito.**
   - `e2e-android` solo acepta `tests` saltado si `probado == 'true'` (`ci.yml:1158`).
   - Si un PR deja `pest=false` y `terreno=true`, el emulador se salta y «CI listo» sale en rojo.
   - Hoy eso no ocurre: `pest=false` exige rutas que el filtro de `cambios-terreno` (`ci.yml:1142`) no cubre.
   - **Corrección:** documentarlo en el plan y agregar un caso de prueba al script: `vision/app/x.py` + `android/app/build.gradle` → `pest=true`. Así, si alguien amplía la lista cerrada, el emulador no queda saltado en silencio.

CRITICA: OBJECIONES
