# org-ghcr-credenciales-graneros-r4 (continúa el r3 desde 3b4fa74): APP_IMAGE obligatoria y candados de imagen y runner sin falsos verdes

## Datos de cliente: no

## Diagnóstico

**Estado de partida del r4 (medido 10-dic).** El r3 (mismo diseño, sellado con 5 rondas Opus + sellado forzado) quedó así: Tarea 1 hecha y commiteada como
`3b4fa74 test: candados de imagen y runner en rojo contra los detectores actuales` y publicada (`origin/bugfix/ghcr-organizacion-r2` = `3b4fa74`, head del
PR #115). `git show 3b4fa74:tests/Unit/ImagenOrganizacionTest.php | sha256sum` → `36989b69…` y `git show 3b4fa74:tests/Unit/RedisEndurecidoTest.php | sha256sum`
→ `616985e0…`: idénticos a los archivos de referencia. El constructor cortó una espera de `ci-github.sh` y dejó un bloque abierto en el `verificacion.txt` del r3
(`.superpowers/minimax/org-ghcr-credenciales-graneros-r3/bloqueo.md`); por eso la evidencia se rehace en este slug. El CI de `3b4fa74` (run `48663263526`, job
«Pint + Pest» `149569526061`) ya terminó, y el arquitecto comprobó con `evidencia-ci.sh 3b4fa74… rojo` → salida 0: Pint y PHPStan en verde, Pest en rojo con
`15 failed` (14 de `ImagenOrganizacionTest` y 1 de `RedisEndurecidoTest`), exactamente lo esperado. La base de revisión de este slug es `e8e8530`
(el arquitecto reescribe `base.txt` tras sellar), para que `revisar` vea el diff completo del r3+r4. Los archivos de referencia, `arnes.*` y `evidencia-ci.sh`
se copiaron sin cambios a `.superpowers/minimax/org-ghcr-credenciales-graneros-r4/`.


Medido el 2026-12-10 en `/home/cesar/ai-worktrees/org-credenciales-graneros`, rama `bugfix/ghcr-organizacion-r2`, HEAD `e8e8530`
(= `origin/bugfix/ghcr-organizacion-r2`, head del PR #115, CI verde). La confirmación de Gemini (agy cuenta 2, `gemini-4-neon-high`) sobre el r2
dio `VEREDICTO: CAMBIOS` con 4 bloqueantes (`.superpowers/minimax/org-ghcr-credenciales-graneros-r2/confirmacion-gemini.md`). César los
convirtió en 4 pedidos; este r3 parte del estado commiteado del r2 y solo corrige.

1. **La imagen por defecto no existe en GHCR.** `docker-compose.prod.yml:15` y `:44` dicen
   `image: ${APP_IMAGE:-ghcr.io/graneros-municipalidad/credenciales-graneros:latest}` con `pull_policy: always` (`:16`, `:45`).
   Medido hoy con un token de pull de GHCR emitido para la cuenta `muni-graneros`:
   `GET https://ghcr.io/v2/graneros-municipalidad/credenciales-graneros/manifests/latest` → `404 MANIFEST_UNKNOWN` y `tags/list` → `NAME_UNKNOWN`;
   lo mismo para `ghcr.io/v2/muni-graneros/credenciales-graneros` (la imagen vieja tampoco existe). `gh api /orgs/graneros-municipalidad/packages/container/credenciales-graneros/versions`
   → `404` (el token de `gh` no tiene `read:packages`: scopes `gist, read:org, repo, workflow`). Ningún workflow del repo publica la imagen
   (`.github/workflows/` solo tiene `ci.yml` y `secretos.yml`, todos los jobs en `ubuntu-latest`). Conclusión: el valor por defecto lleva a un
   despliegue que apunta a una imagen inexistente (que el `pull` falle o que Compose recurra al `build:` de `docker-compose.yml:9-11,52-54` al fusionar
   los dos archivos no está comprobado: no se ejecuta Docker acá). **Decisión:** se elimina el valor por defecto y `APP_IMAGE` pasa a ser obligatoria con
   un mensaje claro, con la sintaxis de interpolación de Compose `${VAR:?mensaje}` que el mismo archivo ya usa en `:38` y `:58`
   (`REDIS_PASSWORD=${REDIS_PASSWORD:?REDIS_PASSWORD es obligatoria}`). `pull_policy: always` se mantiene. Lo que sí queda garantizado: sin `APP_IMAGE` Compose se detiene con el mensaje. Si con una `APP_IMAGE`
   inexistente Compose recurre al `build:` heredado de `docker-compose.yml` cuando el pull falla no está comprobado (riesgo: build local silencioso en el VPS; ver Fuera de alcance).
   El mensaje no lleva `": "` (rompería el escalar plano de YAML).
   El acceso del VPS a GHCR y el valor real de `APP_IMAGE` en su `.env` no se pueden comprobar desde acá (no se ejecuta nada en el VPS): queda para César.
2. **Globs sin guardia.** `tests/Unit/ImagenOrganizacionTest.php:12-21` (`imagenOrgArchivos`) y `:23-33` (`imagenOrgJobs`) devuelven `[]` si el glob no
   encuentra nada, y los casos de `:35`, `:47`, `:84`, `:120` y `:145` recorren ese arreglo sin comprobarlo: un glob vacío da verde. Además solo leen `*.yml`.
   **Corrección:** `imagenOrgArchivos` lanza `RuntimeException` si el patrón no encuentra archivos (cantidad > 0 en cada uso), usa `GLOB_BRACE` para
   `*.{yml,yaml}` (mismo patrón que `tests/Unit/CiSinXeonTest.php:14`) e `imagenOrgJobs` pasa por ella.
3. **Caso Dependabot por línea.** `tests/Unit/ImagenOrganizacionTest.php:145-157` solo marca una línea que contenga a la vez `runs-on:` y `dependabot[bot]`:
   `runs-on: self-hosted`, `runs-on: [self-hosted, xeon]` y un `runs-on:` en varias líneas pasan en verde. **Corrección:** parsear el YAML
   (`Yaml::parse`), normalizar `runs-on` (texto, lista en una o varias líneas, mapa con `labels`/`group`) y aplicar **lista blanca**: toda etiqueta
   debe cumplir `/^ubuntu-(latest|\d+\.\d+)$/`; cualquier otra (`self-hosted`, `xeon`, `municipal`, un `group`, una expresión `${{ … }}`) es infractora. Coherente con `CiSinXeonTest.php:37-64`, que ya exige `ubuntu-latest` en todo job
   (su `expect($propios)->toBe([])` de `:63` tampoco admite runners propios, pese al comentario de `:9`).
   **Decisión de César (10-dic):** «Tiene que rechazar `runs-on: self-hosted` y `[self-hosted, xeon]`»: no se permite ningún runner propio, tampoco
   uno `municipal`. El caso conservado «declara environment produccion…» queda como candado inerte mientras no haya runners propios; el día que exista
   un workflow de despliegue en el runner municipal, ese PR tendrá que cambiar este test y `CiSinXeonTest` a la vez (anotado en Fuera de alcance).
4. **Candado por lista negra.** `tests/Unit/ImagenOrganizacionTest.php:66-82` solo rechaza `ghcr.io/muni-graneros/*` salvo `muni-php-runtime`:
   `ghcr.io/graneros-muni/...`, `GHCR.io/Graneros-Municipalidad/...` o `ghcr.io/${{ github.repository_owner }}/...` pasan. **Corrección:** lista
   blanca: en workflows y en `{docker-compose,compose}*.{yml,yaml}` todo `ghcr.io[:puerto]/<dueño>/` (host sin distinguir mayúsculas, regex `#ghcr\.io(?::\d+)?/([^/\s"'}]*)#i`) debe tener dueño
   exactamente `graneros-municipalidad`; y un caso nuevo exige que `services.app.image` y `services.worker.image` de `docker-compose.prod.yml`
   sean exactamente `${APP_IMAGE:?APP_IMAGE es obligatoria, p. ej. ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>}`.
   La imagen base `ghcr.io/muni-graneros/muni-php-runtime` solo aparece en `Dockerfile:52` (fuera de los globs y fuera de alcance), así que la lista
   blanca estricta no tiene excepciones: `grep -rniE 'ghcr\.io' .github docker-compose*.yml` → solo `docker-compose.prod.yml:15,44`.
   El compose de producción usa etiquetas `!override` (`:24,26,47,64,77`), así que se parsea con `Yaml::PARSE_CUSTOM_TAGS`, como hace
   `tests/Unit/MemLimitProduccionTest.php:23`.

5. **Tests que ejecutan Compose.** Solo `tests/Unit/RedisEndurecidoTest.php` corre `docker compose` (`grep -rn "new Process" tests` → solo ese archivo;
   `MemLimitProduccionTest` y `MitigacionPhp2ShellTest` leen el YAML). Su `configEfectiva` (`:205-249`) ejecuta
   `docker compose -f docker-compose.yml -f docker-compose.prod.yml config --format json` en el escenario `produccion` (`:339-345`) con un entorno que no trae
   `APP_IMAGE` (`:233-239`); en `ubuntu-latest` hay Compose, y el CI copia `.env.example` a `.env` (`ci.yml:98`), donde `APP_IMAGE` queda comentada. Con
   `${APP_IMAGE:?…}` sus 6 casos con escenarios fallarían. **Corrección (en la Tarea 1, inocua con el compose actual):** añadir
   `'APP_IMAGE' => 'ghcr.io/graneros-municipalidad/credenciales-graneros:prueba'` a ese entorno, y un caso nuevo
   `test_produccion_exige_app_image_y_compose_se_detiene_sin_ella` que ejecuta el mismo `config` con `--env-file /dev/null` (aislado del `.env` local) y `'APP_IMAGE' => false` (Symfony Process quita del
   entorno heredado las variables en `false`, `vendor/symfony/process/Process.php:372`) y exige que falle con `APP_IMAGE es obligatoria` en la salida de error.
   Es la comprobación de verdad de lo que hará Compose en el VPS; se salta solo si no hay Compose (mismo patrón `composeDisponible()` de `:178`). Contra el
   compose actual el `config` funciona y el caso queda en rojo; con el compose nuevo, en verde. Archivo de referencia `RedisEndurecidoTest.r3.php`
   (`diff` con el actual: solo esas dos piezas; `pint --test` en verde).

**Rojo contra el código actual, sin Pest local.** El worktree no tiene `vendor/` y el Xeon no corre Pest/Docker. El rojo y el verde se registran de dos formas:
- Local, con un arnés sin vendor (`.superpowers/minimax/org-ghcr-credenciales-graneros-r4/arnes.php` + `arnes.sh`): define `it`/`expect`
  (`toBe`, `not`, `toBeEmpty`, `toThrow`, datasets con `->with`) y carga solo `symfony/yaml` desde `/home/cesar/Dev/muni/credenciales-graneros/vendor`
  en modo lectura. Ejecuta el archivo de test real del worktree contra los workflows y el compose reales.
- En GitHub, con Pest de verdad: el commit rojo se publica solo y `evidencia-ci.sh <sha> rojo` exige Pint y PHPStan en verde, el paso Pest en rojo y
  exactamente 15 casos `FAILED`: 14 de `ImagenOrganizacionTest` y 1 de `RedisEndurecidoTest` (el caso nuevo), ninguno de otro archivo;
  `evidencia-ci.sh <sha> verde` exige 26 casos pasados de `ImagenOrganizacionTest`, el caso nuevo de Redis pasado (no saltado) y ningún `failed`.
  El caso de Redis solo se ve en el CI (el arnés no ejecuta Compose).
- «Código actual» = los detectores de hoy. El archivo rojo (`ImagenOrganizacionTest.rojo.php`) trae los casos nuevos y conserva **literalmente** los
  detectores actuales (`imagenOrgArchivos` y `imagenOrgJobs` de `:12-33`, la lógica por línea de `:148-154` como `imagenOrgRunnersPropios`, la lista negra
  de `:72-77` como `imagenOrgDuenosAjenos`) y el compose actual. El archivo final (`ImagenOrganizacionTest.final.php`) cambia solo esos cuatro
  detectores (`diff` entre ambos: únicamente esas funciones). Medido por el arquitecto con el arnés en copias de los workflows y el compose:
  rojo → 14 casos en rojo (guardia del glob; 5 datasets de dueño: base municipal, dueño parecido, host en mayúsculas, dueño por expresión,
  host con puerto; imagen exacta; 7 datasets de runner: texto, lista en línea, lista en varias líneas, mapa con labels, municipal, grupo municipal,
  variable de repo) y 12 en verde; final sobre el compose corregido → 26 en verde; final sobre el compose actual → solo «exige APP_IMAGE…» en rojo. `pint --test` (preset Laravel) pasa en los dos archivos.

SHA-256 de los archivos de referencia (en `.superpowers/minimax/org-ghcr-credenciales-graneros-r4/`):
- `ImagenOrganizacionTest.rojo.php` → `36989b69dcb1e4df4618b35eb0f9b31aba39e774429943d34419b6e457b481be`
- `ImagenOrganizacionTest.final.php` → `d9c138e16fefcb2e4344eee8d171404902caf35f25f4c04bb9dbde269298f227`
- `RedisEndurecidoTest.r3.php` → `616985e0af03b9b3967a89a3c22f0df9d46dac3b000ad3ed6be4920a115f07f5`

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones auxiliares de un test y dos líneas de configuración.

## Reglas para el constructor

- **Nunca cortes un `verificar.sh` en curso** (ni con TaskStop, ni con `timeout`, ni con Ctrl-C): deja un bloque abierto y obliga a rehacer el slug. Los pasos con
  `ci-github.sh`/`evidencia-ci.sh` pueden tardar hasta 90 min: lánzalos con el timeout máximo o en segundo plano y espera su notificación.

- **Todos** los `bash $S/verificar.sh …` de los pasos se ejecutan como `env -C /home/cesar/ai-worktrees/org-credenciales-graneros bash $S/verificar.sh …`
  (`verificar.sh` sale 64 fuera del repo), aunque el paso lo abrevie.
- Trabaja solo en `/home/cesar/ai-worktrees/org-credenciales-graneros`, rama `bugfix/ghcr-organizacion-r2`. Usa `git -C <ruta>` y `env -C <ruta>`; no uses `cd`.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` y `export R=/home/cesar/ai-worktrees/org-credenciales-graneros/.superpowers/minimax/org-ghcr-credenciales-graneros-r4`
  antes de cualquier comando. Toda verificación: `env -C /home/cesar/ai-worktrees/org-credenciales-graneros bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 <N|final> [--rojo] '<comando>'`.
  En cada tarea, el `--rojo` del test va antes de su verificación en verde; la comprobación de HEAD y la del SHA-256 de los archivos copiados pueden registrarse antes.
- El contenido del test **no se escribe a mano**: se copia del archivo de referencia y se comprueba su SHA-256. No se edita ningún archivo de `$R`.
- Commit por tarea con `git -C <ruta> commit --only -m "<mensaje literal>" -- <rutas>` (en español, sin atribución a IA).
- Push permitido solo así: `git -C /home/cesar/ai-worktrees/org-credenciales-graneros push origin bugfix/ghcr-organizacion-r2` (sin `--force`, sin `--no-verify`).
- Prohibido: Docker, `composer install`, Pest/PHPStan/Pint locales, `--no-verify`, `*_OMITIR`, subir `CARGA_MAX`, `git reset --hard`, force-push, push a `main`
  o a `develop`, `gh pr merge`, `bash -x`/`set -x`, imprimir tokens, editar `verificacion.txt` a mano.
- Si un resultado contradice este plan (otro número de casos en rojo, Pint en rojo en el CI, etc.), para y escríbelo en
  `.superpowers/minimax/org-ghcr-credenciales-graneros-r4/bloqueo.md`; no improvises ni edites el test.

## Tarea 1: registrar el rojo del commit ya publicado 3b4fa74 (sin copiar, commitear ni empujar)

**Pasos** (HEAD debe ser `3b4fa74`; si no lo es, `bloqueo.md` y parar)
1. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 1 'test "$(git rev-parse HEAD)" = 3b4fa74aa26bb68e76018ece43bb659bc8295e59'`
2. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 1 'bash -c "sha256sum tests/Unit/ImagenOrganizacionTest.php | grep -q ^36989b69dcb1e4df4618b35eb0f9b31aba39e774429943d34419b6e457b481be && sha256sum tests/Unit/RedisEndurecidoTest.php | grep -q ^616985e0af03b9b3967a89a3c22f0df9d46dac3b000ad3ed6be4920a115f07f5"'`
3. Rojo local: `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 1 --rojo 'php $R/arnes.php tests/Unit/ImagenOrganizacionTest.php'`
4. Que el rojo sea el esperado: `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 1 'bash $R/arnes.sh rojo'`

**Tests de aceptación** (en el archivo de referencia; casos nuevos o cambiados)
- `falla si un patrón de archivos no encuentra nada` (guardia de glob, pedido 2).
- `rechaza cualquier dueño de ghcr.io distinto de graneros-municipalidad` con 6 datasets y `acepta la organización como dueña de la imagen` (pedido 4).
- `solo usa imágenes de ghcr.io/graneros-municipalidad en workflows y compose` (reemplaza al caso de lista negra, pedido 4).
- `exige APP_IMAGE explícita con la imagen exacta de la organización en producción` (pedidos 1 y 4).
- `detecta runners propios en runs-on de una línea, en lista y en varias líneas` con 8 datasets, `acepta ubuntu-latest y ubuntu con versión`
  con 3, y `no manda ningún job del repo a un runner propio` (reemplaza al caso por línea, pedido 3).
- Los casos de `github.repository`, mayúsculas (ahora con `/i` y `*.{yml,yaml}`), `IMAGEN` y `environment produccion` se conservan.
- `RedisEndurecidoTest::test_produccion_exige_app_image_y_compose_se_detiene_sin_ella` (pedido 1: Compose se detiene sin `APP_IMAGE`), y `APP_IMAGE`
  en el entorno de `configEfectiva` para que los 6 casos con escenario `produccion` sigan funcionando tras la Tarea 2.

**Commit**: ninguno (ya está `3b4fa74`). **Push**: ninguno (ya publicado).

**Registrar el rojo del CI de `3b4fa74`**
5. CI en rojo, exigiendo exactamente la salida 1 de `ci-github.sh` (checks terminados con alguno no verde; 2/3/4/124 son errores de consulta y no cuentan como rojo):
   `env -C /home/cesar/ai-worktrees/org-credenciales-graneros bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 1 'bash -c "bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/credenciales-graneros --sha \"\$(git rev-parse HEAD)\"; test \$? -eq 1"'`
6. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 1 'bash $R/evidencia-ci.sh "$(git rev-parse HEAD)" rojo'`
   (debe salir 0: Pint y PHPStan verdes, Pest rojo, exactamente 15 `FAILED`: 14 de `ImagenOrganizacionTest` y 1 de `RedisEndurecidoTest`, este por el `assertFalse` «aceptó el compose de producción sin APP_IMAGE»). Si sale ≠0, `bloqueo.md` con su salida y parar.

## Tarea 2: detectores nuevos y APP_IMAGE obligatoria

**Pasos**
1. `cp $R/ImagenOrganizacionTest.final.php /home/cesar/ai-worktrees/org-credenciales-graneros/tests/Unit/ImagenOrganizacionTest.php`
2. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash -c "sha256sum tests/Unit/ImagenOrganizacionTest.php | grep -q ^d9c138e16fefcb2e4344eee8d171404902caf35f25f4c04bb9dbde269298f227"'`
3. Rojo intermedio (detectores nuevos, compose todavía viejo): `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 --rojo 'php $R/arnes.php tests/Unit/ImagenOrganizacionTest.php'`
   y, sin `--rojo`, que el único caso en rojo sea el de la imagen exacta:
   `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash -c "php \$R/arnes.php tests/Unit/ImagenOrganizacionTest.php | grep \"^FAIL\" | sed \"s/ -- .*//\" | diff - <(echo \"FAIL  exige APP_IMAGE explícita con la imagen exacta de la organización en producción\")"'`
4. Cambiar las dos líneas `image:` de `docker-compose.prod.yml` (`:15` y `:44`), nada más:
   `python3 -c "p='/home/cesar/ai-worktrees/org-credenciales-graneros/docker-compose.prod.yml'; s=open(p).read(); a='image: \${APP_IMAGE:-ghcr.io/graneros-municipalidad/credenciales-graneros:latest}'; b='image: \${APP_IMAGE:?APP_IMAGE es obligatoria, p. ej. ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>}'; assert s.count(a)==2; open(p,'w').write(s.replace(a,b))"`
4b. Documentar la variable en `.env.example`, justo después de `APP_URL=http://localhost:8000` (`.env.example:6`), comentada (no cambia el entorno local):
   `python3 -c "p='/home/cesar/ai-worktrees/org-credenciales-graneros/.env.example'; s=open(p).read(); a='APP_URL=http://localhost:8000\n'; b=a+'# Imagen de producción: docker-compose.prod.yml la exige (APP_IMAGE) y no tiene\n# valor por defecto; sin ella docker compose se detiene con un mensaje claro.\n# APP_IMAGE=ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>\n'; assert s.count(a)==1; open(p,'w').write(s.replace(a,b))"`
   y registrar: `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash -c "test \"\$(git diff --numstat -- .env.example | awk \"{print \\\$1,\\\$2}\")\" = \"3 0\" && grep -qxF \"# APP_IMAGE=ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>\" .env.example"'`
5. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash -c "test \"\$(git diff --numstat -- docker-compose.prod.yml | awk \"{print \\\$1,\\\$2}\")\" = \"2 2\" && test \"\$(grep -cF \"image: \\\${APP_IMAGE:?APP_IMAGE es obligatoria, p. ej. ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>}\" docker-compose.prod.yml)\" = 2"'`
6. Verde local: `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash $R/arnes.sh verde'`

**Commit**
`git -C /home/cesar/ai-worktrees/org-credenciales-graneros commit --only -m "fix(compose): APP_IMAGE obligatoria en producción y candados de imagen y runner sin falsos verdes" -m "La imagen por defecto no existe en GHCR (404 en graneros-municipalidad y en muni-graneros); ahora Compose exige APP_IMAGE explícita y se detiene con un mensaje claro si falta. El test exige la imagen exacta de la organización, solo acepta dueños graneros-municipalidad en ghcr.io, falla si un glob no encuentra archivos y lee runs-on del YAML. .env.example documenta la variable." -- tests/Unit/ImagenOrganizacionTest.php docker-compose.prod.yml .env.example`

**Publicar el verde**
6b. (Después del commit de arriba.) Compuerta del PR otra vez, ahora con el head del commit de la Tarea 1 (`HEAD~1` = `3b4fa74`):
   `env -C /home/cesar/ai-worktrees/org-credenciales-graneros bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash -c "GH_TOKEN=\$(gh auth token --user muni-graneros) gh pr view 115 -R Graneros-Municipalidad/credenciales-graneros --json state,baseRefName,headRefOid --jq \"[.state,.baseRefName,.headRefOid]|@tsv\" | grep -qP \"^OPEN\tdevelop\t\$(git rev-parse HEAD~1)\""'`
   Si sale ≠0: `bloqueo.md` y parar (no empujar).
7. `git -C /home/cesar/ai-worktrees/org-credenciales-graneros push origin bugfix/ghcr-organizacion-r2`. Si sale ≠0 (p. ej. non-fast-forward por otra sesión):
   `bloqueo.md` con la salida y parar; prohibido `fetch`+`rebase`/`merge`/`pull` sobre la rama.
8. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/credenciales-graneros --sha "$(git rev-parse HEAD)"'`
9. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 2 'bash $R/evidencia-ci.sh "$(git rev-parse HEAD)" verde'`
   Si el paso 8 sale 1 con «Pint + Pest» en success pero con E2E o Trivy en rojo: igual registra el 9 y luego `bloqueo.md` con el nombre del check; no relanzar ni reintentar el run.
   Orden de la Tarea 2: pasos 1-6, commit, 6b, 7, 8, 9.

## Tarea final

Registrar con `final`, en este orden:
1. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 final 'php -l tests/Unit/ImagenOrganizacionTest.php'`
2. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 final 'bash $R/arnes.sh verde'` (interpreta `docker-compose.prod.yml` con Symfony Yaml y `PARSE_CUSTOM_TAGS` y exige la cadena exacta en `app` y `worker`).
3. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 final 'bash /home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh'`
4. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 final 'bash -c "test \"\$(git diff --name-only e8e8530 HEAD | LC_ALL=C sort | tr \"\n\" \" \")\" = \".env.example docker-compose.prod.yml tests/Unit/ImagenOrganizacionTest.php tests/Unit/RedisEndurecidoTest.php \""'`
5. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 final 'red-team-fuzzer .'`
6. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r4 final 'universal-pattern-detector --with-semgrep .'`

Después, el **arquitecto**: actualiza el cuerpo del PR #115 (APP_IMAGE obligatoria, la imagen no existe en GHCR, el próximo `docker compose … up` en el VPS
sin `APP_IMAGE` en su `.env` se detiene; tras el paso a `main`, **ningún** comando de Compose sobre el compose de producción funciona en el VPS
(`up`, `down` —el que se usaría para revertir—, `ps`, `logs`, `exec`, `pull`, `config`) hasta definir `APP_IMAGE`; qué tiene que confirmar César) y sigue con `revisar`, la confirmación de Gemini y, si ambos aprueban,
`update-branch` + CI verde sobre el head nuevo + `behind_by` 0 y el merge exacto:
`git -C /home/cesar/ai-worktrees/org-credenciales-graneros fetch origin bugfix/ghcr-organizacion-r2 && GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr merge 115 -R Graneros-Municipalidad/credenciales-graneros --merge --match-head-commit "$(git -C /home/cesar/ai-worktrees/org-credenciales-graneros rev-parse origin/bugfix/ghcr-organizacion-r2)"`
(ese SHA es el mismo cuyo CI se verificó tras `update-branch`). **Compuerta del merge:** antes de fusionar,
`GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view 115 -R Graneros-Municipalidad/credenciales-graneros --json baseRefName --jq .baseRefName` debe dar `develop`: ningún workflow del repo despliega (`ci.yml`, `secretos.yml`, todos en `ubuntu-latest`) y el merge a develop lo autorizó César;
el paso a `main` (lo que llega al VPS) queda fuera de esta tarea y espera a que César confirme `APP_IMAGE` en el `.env` del VPS.

## Fuera de alcance

- `Dockerfile` y la imagen base `ghcr.io/muni-graneros/muni-php-runtime` (sigue en la cuenta de usuario).
- Crear un workflow que publique la imagen en `ghcr.io/graneros-municipalidad`; tocar el VPS, su `.env` o sus permisos de GHCR.
- Anular `build:` en producción (`build: !reset null` en app y worker; requiere Compose ≥ 2.24 en el VPS): decisión de César. El cuerpo del PR #115 lo advierte.
- Etiqueta `:latest`/digest, `user: "root"`, `pull_policy` (se mantiene `always`).
- Los no bloqueantes de Gemini sobre las heurísticas de `IMAGEN` y de `environment produccion` y las variantes de `github.repository` sin espacio
  (los cubre de hecho la lista blanca, que marca `${{` como dueño ajeno).
- Referencias a ghcr.io armadas con variables (`REGISTRY=ghcr.io` … `${REGISTRY}/${OWNER}/app`): el candado es textual y no las cubre; las cubrirá la
  revisión del workflow de publicación cuando exista.
- Forma aceptada por los candados para un futuro workflow de publicación: dueño literal y solo el nombre normalizado, p. ej.
  `IMAGEN=ghcr.io/graneros-municipalidad/${NOMBRE,,}`; `IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}` cae en la lista blanca (dueño `${GITHUB_REPOSITORY,,`) a propósito.
- Jobs con `uses:` a un workflow reutilizable de **otro** repo (sin `runs-on`): el candado de runners no los cubre (los locales `./.github/workflows/` sí,
  por el mismo glob). César pidió leer `runs-on`; ampliarlo queda para cuando exista un workflow así.
- Registros distintos del literal `ghcr.io` (p. ej. `docker.pkg.github.com/...`): la lista blanca no los cubre.
- Un runner de despliegue `municipal`: hoy queda prohibido por decisión de César; el PR que lo cree cambia este test y `CiSinXeonTest` juntos.
- `tests/Unit/CiSinXeonTest.php`, `composer.json`/`composer.lock`, migraciones, `main`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Estado de las objeciones de la 5.ª, todas menores y resueltas en este plan:
1. Caso nuevo de Redis sensible a un `.env` local con `APP_IMAGE`: resuelto con `--env-file /dev/null` (SHA de `RedisEndurecidoTest.r3.php` actualizado; `pint --test` en verde).
2. `uses:` a workflows de otro repo sin `runs-on`: anotado en Fuera de alcance (el pedido de César es sobre `runs-on`; hoy no hay jobs `uses:` en el repo).
3. Regla «primero el rojo» frente a la comprobación de SHA previa: reescrita.
4. Registros distintos de `ghcr.io`: anotado en Fuera de alcance.
Las objeciones de fondo de las rondas 1-4 (rojo de `ci-github.sh` con salida exacta 1, `.env.example`, lista blanca de runners `ubuntu-*`,
puerto en el host, compuertas del PR, `RedisEndurecidoTest` con `APP_IMAGE` y caso de Compose real, `--match-head-commit` con SHA) están incorporadas.

**r4 (10-dic):** una ronda de crítica Opus. Objeciones menores, resueltas aquí: (1) `evidencia-ci.sh rojo` exige además el motivo del rojo de Redis
(comprobado por el arquitecto en el log del run `48663263526`: «docker compose config aceptó el compose de producción sin APP_IMAGE…», línea fuera del código
fuente); (2) la regla de orden admite la comprobación de HEAD antes del rojo; (3) numeración y orden explícito de la Tarea 2; (4) push rechazado → `bloqueo.md`
sin `rebase`/`merge`; (5) E2E/Trivy en rojo → `bloqueo.md`, sin relanzar.

PLAN_LISTO
