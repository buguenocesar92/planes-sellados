# seg-ghcr-org-r4 — La imagen y los workflows funcionan desde la organización Graneros-Municipalidad

Worktree `/home/cesar/ai-worktrees/seg-ghcr-org`, rama `fix/ghcr-organizacion`, base `origin/develop` 5b9a819a. Sin push.

## Por qué existe r3

La construcción de r2 quedó completa: commits fee937dd y 27296ce0, todo en verde, sin hallazgos de los escáneres. Pero un `actionlint` colgado (por shellcheck) dejó un bloque `inicio` sin `fin` en `seg-ghcr-org-r2/verificacion.txt`, y la compuerta lo rechaza (revision-1). Ese archivo es de solo anexar y queda intacto como evidencia.

El arquitecto repite aquí las verificaciones verdes, sin cambiar código. El rojo se cita del bloque `tarea=1 rojo=1 exit=1` de r2, que no se tocó.

## Por qué existe r4

La construcción terminó en r3: commits dedb0e73 y 7d526a1d, sobre fee937dd y 27296ce0. En r3 el arquitecto anexó dos verificaciones que no podían salir en 0, y la compuerta de r3 ya no pasa:
- `actionlint` con shellcheck se cuelga y terminó por timeout (124);
- `semgrep --config auto` exige métricas, que no se envían a servicios externos.

`seg-ghcr-org-r3/verificacion.txt` queda intacto como evidencia. Ahí también está el rojo `--rojo` registrado en la ronda 3, que aquí se repite.

**Límite de la herramienta (respuesta al punto [REPETIDO] de Codex en r3, revisiones 3 y 4).** `universal-pattern-detector` solo analiza código PHP/TS/Python: con `--todo` sobre `imagen.yml`, `limpieza-ghcr.yml` o `docker-compose.prod.yml` reporta «0 archivos analizados», y sus reglas semgrep locales tampoco cubren YAML («Ran 16 rules on 0 files»). Por eso la evidencia queda así:
- los archivos PHP modificados se cubren con `--todo`;
- los workflows, con `actionlint` (sin shellcheck, que se cuelga) y con `red-team-fuzzer` sobre el diff;
- el YAML y el Markdown, con los tests de contrato de este carril (`ImagenEnMinusculasTest`).

## Diagnóstico

César migra el repo de la cuenta de usuario `muni-graneros` a la organización `Graneros-Municipalidad` (GitHub Enterprise). La transferencia la hace dev-1f. Este carril deja el código listo para que el release (#407) despliegue desde la organización.

1. `.github/workflows/imagen.yml:48` y `:310` definen `IMAGEN: ghcr.io/${{ github.repository }}`. En la organización, `github.repository` es `Graneros-Municipalidad/seguridad-graneros`. Docker rechaza mayúsculas en una referencia de imagen, así que el build (`:156-157`, `:171`, `:189`, `:223`, `:241-242`), el deploy (`:806-1144`) y el rollback (`:705-745`) fallan. Las expresiones de Actions no tienen `lower()`: hay que calcularlo en un paso de shell.
2. `.github/workflows/limpieza-ghcr.yml:79` y `:190` usan `/users/$OWNER/packages/...`. Para una organización la API es `/orgs/$OWNER/packages/...`. `OWNER` ya está en minúsculas (`:58`).
3. `docker-compose.prod.yml:28,87,151,229` traen el valor por defecto `ghcr.io/muni-graneros/seguridad-graneros:latest`.
4. El runbook tiene referencias literales a `muni-graneros/seguridad-graneros` y `ghcr.io/muni-graneros/...`:
   - `docs/DESPLIEGUE.md`
   - `docs/DESPLIEGUE-POST-MAIN.md`
   - `docs/CI-RUNNERS-XEON.md`
   - `docs/PENDIENTE.md`

**No se tocan** los paquetes de Composer privados `github.com/muni-graneros/laravel-muni-*`, porque siguen en la cuenta de usuario.

## Por qué existe este slug

César apagó la carga en el Xeon el 2-dic a las 02:35: «nada de carga en este xeon nunca mas todo por github solo construccion de codigo». El arquitecto detuvo al constructor de `seg-ghcr-org` mientras corría la verificación verde de la Tarea 1, y ese bloque quedó sin `fin`. `verificacion.txt` es de solo anexar, así que el trabajo sigue en este slug.

Lo hecho en el worktree, sin commitear (`imagen.yml`, `limpieza-ghcr.yml` y el test nuevo), se revisa y se reutiliza.

En local solo corren los tests puntuales de cada tarea. La suite completa corre en el CI del PR en GitHub, en el carril de integración.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es configuración de CI: se calcula un valor una vez y se reutiliza.

## Docker permitido

Solo para la base y Redis de prueba, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — Nombre de imagen en minúsculas y limpieza de ghcr para organizaciones

**Cambios:**
- En `imagen.yml`, ambos jobs (construir y desplegar) dejan de definir `IMAGEN` con `ghcr.io/${{ github.repository }}`. Cada job tiene un primer paso que hace `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"`, y todo lo demás sigue usando `env.IMAGEN` / `$IMAGEN` sin cambios. Ese paso va antes de cualquier uso. En el job de despliegue va antes del checkout si el checkout no lo necesita.
- Revisar con grep todos los `.github/workflows/*.yml` por cualquier otro `ghcr.io/${{ github.repository` o `ghcr.io/${{ github.repository_owner`, y aplicar la misma regla.
- En `limpieza-ghcr.yml`, las rutas `/users/$OWNER/packages` pasan a elegir el prefijo según el tipo de dueño, sin depender del nombre:
  - `PREFIJO=orgs` si `gh api "/users/$OWNER" --jq .type` devuelve `Organization`;
  - si no, `PREFIJO=users`.
  - Se usa `/$PREFIJO/$OWNER/packages/...` en las dos llamadas.
  - Si la consulta del tipo falla, el job falla con `::error::`; no se asume.

**Test de aceptación** (Pest, nuevo `tests/Unit/ImagenEnMinusculasTest.php`):
- Ningún archivo de `.github/workflows/` contiene `ghcr.io/${{ github.repository` (ni con `_owner`).
- `imagen.yml` contiene `IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}` escrito a `$GITHUB_ENV` en cada job que use `IMAGEN`. Comprobarlo parseando el YAML con `Symfony\Component\Yaml\Yaml` (como los tests vecinos): en cada job cuyo texto use `IMAGEN`, el paso que lo define aparece antes que el primer paso que lo usa.
- `limpieza-ghcr.yml` no contiene `/users/$OWNER/packages` y sí contiene `/orgs/` y la consulta `.type`.
- Siguen en verde los tests existentes que miran estos workflows: `DespliegueVuelveAtrasTest` (usa `IMAGEN` como variable de entorno del script), `MigracionesNoAutomaticasEnProduccionTest`, `HealthcheckDeArranqueTest`, `LimpiezaGhcrTest`, `ImagenBaseMunicipalTest`, `WorkflowDeDespliegueTest`, `DespliegueTrasElCiTest`.

**Verificación** (el rojo primero, con el test nuevo antes de tocar los workflows):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ghcr-org-r4 1 [--rojo] '~/bin/carga-segura seg-ghcr-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ghcr-org tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php'`

Commit: `ci: la imagen se nombra en minúsculas y la limpieza de ghcr sirve para organizaciones (migración a Graneros-Municipalidad)`.

## Tarea 2 — Compose y runbook apuntan a la organización

**Cambios:**
- En `docker-compose.prod.yml`, los cuatro valores por defecto pasan a `ghcr.io/graneros-municipalidad/seguridad-graneros:latest`.
- En `docs/` (los cuatro archivos del diagnóstico y cualquier otro que aparezca con `grep -rn 'muni-graneros/seguridad-graneros\|ghcr.io/muni-graneros' docs`):
  - `muni-graneros/seguridad-graneros` pasa a `Graneros-Municipalidad/seguridad-graneros`.
  - `ghcr.io/muni-graneros/` pasa a `ghcr.io/graneros-municipalidad/`.
  - Donde un comando use `GH_TOKEN="$(gh auth token --user muni-graneros)"`, se deja tal cual, porque la cuenta que opera sigue siendo esa.
  - Notas históricas fechadas (por ejemplo `PENDIENTE-2026-09-29.md`) **no se tocan**.
- No tocar `composer.json`, `composer.lock` ni ninguna referencia `laravel-muni-*`.

**Test de aceptación** (agregar a `ImagenEnMinusculasTest.php`):
- `docker-compose.prod.yml` no contiene `ghcr.io/muni-graneros` y contiene `ghcr.io/graneros-municipalidad/seguridad-graneros`.
- Ninguna referencia de imagen `ghcr.io/...` en `docker-compose*.yml` ni en `.github/workflows/` tiene mayúsculas (regex sobre `ghcr\.io/[^\s"'}:]+`, excluyendo `${`).
- `composer.json` sigue conteniendo `muni-graneros/laravel-muni-`, como resguardo de que no se tocó.

**Verificación:** el mismo comando Pest de la Tarea 1, con el número 2.

Commit: `docs(despliegue): compose y runbook apuntan a Graneros-Municipalidad; los paquetes laravel-muni siguen en muni-graneros`.

## Verificación final

- `verificar.sh seg-ghcr-org-r4 final '~/bin/carga-segura seg-ghcr-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ghcr-org tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php'`
- `verificar.sh seg-ghcr-org-r4 final 'timeout 120 actionlint -shellcheck= -pyflakes= -ignore municipal .github/workflows/imagen.yml .github/workflows/limpieza-ghcr.yml'`
- `verificar.sh seg-ghcr-org-r4 final 'red-team-fuzzer .'`
- `verificar.sh seg-ghcr-org-r4 final 'universal-pattern-detector --with-semgrep --todo tests/Unit/ImagenEnMinusculasTest.php'`
- `verificar.sh seg-ghcr-org-r4 final 'universal-pattern-detector --with-semgrep --todo tests/Feature/DespliegueTrasElCiTest.php'`
- **No correr** la suite completa, PHPStan completo, Playwright ni builds: van al CI del PR en GitHub.

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico. Un test ajeno que vence por tiempo se repite una vez y, si sigue, se anota en `reporte.md`.
- `verificacion.txt` es **de solo anexar**.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- No imprimir secretos ni leer `.env`.
- El candado es `/home/cesar/ai-worktrees/_planes/seg-suite.lock`.

## Fuera de alcance

- La transferencia del repo, el environment, los runners, el VPS y el re-etiquetado de la imagen actual (los hace dev-1f).
- Composer.
- Push, PR y merge.

PLAN_LISTO
