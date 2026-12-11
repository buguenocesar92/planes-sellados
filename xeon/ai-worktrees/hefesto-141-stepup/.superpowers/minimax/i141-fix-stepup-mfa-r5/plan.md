# Plan `i141-fix-stepup-mfa-r5`: cerrar el arreglo del step-up MFA del recurso Filament (PR #141) con requisitos que se pueden cumplir en este repo

Repo `Hefesto-spa/hefesto-scaffold` · worktree `/home/cesar/ai-worktrees/hefesto-141-stepup` · rama de revisión
`fix/import-stepup-mfa-r2` · base `af9b1f7f` (la base del estado del slug r2) · entidad Hefesto.
**Zona sensible: sí (auth/MFA).** Ningún push, PR ni merge: los hace el arquitecto.

Este plan no cambia el alcance del carril: recoge el arreglo del slug `i141-fix-stepup-mfa-r2` (dos commits sobre
`af9b1f7f`) y **corrige los tres puntos que la revisión de Codex (rondas 4 y 6) no pudo dar por buenos**, porque el
plan r2 exigía cosas que en este repo no se pueden cumplir. El trabajo ya está construido y commiteado: este plan
es de **verificación y cierre**, no de construcción (el constructor no vuelve a implementar nada).

**Crítica del plan:** se sella con `ARQ_CRITICA_PLAN=0` por excepción, y el porqué queda aquí: en esta corrida no
había crítico disponible (Copilot sin cuota, DeepSeek con HTTP 402, y el revisor de la sesión es el mismo
constructor). El plan no abre alcance ni inventa requisitos: recoge el trabajo ya commiteado del slug r2 y recoge,
con su medición, los tres puntos que la revisión de otra casa no pudo dar por buenos.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic, con el trabajo ya hecho)

1. **El `instanceof \Illuminate\Auth\Access\Response` literal del plan r2 no se puede commitear.** Pint (fixer
   `fully_qualified_strict_types`, preset laravel, sin `pint.json` en el repo) acorta ese FQCN y agrega el import.
   Medido sobre el archivo emitido real: `vendor/bin/pint --test` responde
   `{"result":"fail","files":[{"fixers":["fully_qualified_strict_types",…]}]}`. Y el hook `pre-commit`
   (`.githooks/pre-commit`, líneas 42-53) corre Pint sobre **todo** `.php` staged, fixtures incluidos. Con el FQCN
   literal, el fixture commiteado quedaría distinto de lo que emite el emisor: `module verify veterinaria` (sha256
   del manifiesto) y el `diff -r` de la regeneración darían distinto de 0. Por eso la clase se mira por su FQCN
   con `is_a()`, que Pint no toca, y sin import: el bloque `use` del recurso queda intacto y el archivo emitido sigue
   siendo byte a byte igual al fixture.
2. **El import sin calificar era un defecto real** (lo encontró la revisión): un `use Illuminate\Auth\Access\Response`
   deja el recurso emitido sin cargar si el módulo trae una entidad llamada `Response` («Cannot use … as Response
   because the name is already in use»). El `use` del gate ya no se emite.
3. **Los `grep -E "Tests: +N passed"` del plan r2 no pueden dar verde en este worktree.** Sin archivo de entorno,
   `vendor/vlucas/phpdotenv` deja el aviso `file_get_contents(<worktree>/.env)` y PHPUnit 11 reporta los errores
   suprimidos: Pest resume «N warnings» en vez de «N passed». El plan r2 prohíbe crear ese archivo y el entorno de
   este carril no lo trae, así que el conteo de «passed» no es una señal disponible aquí; sí lo es el **JUnit**, que
   reporta el mismo corpus con `failures="0" errors="0" skipped="0"`. En CI, con el archivo de entorno, el resumen
   de Pest es «passed».
4. **La base del alcance**: `origin/develop` ya contiene `af9b1f7f` (las tres dependencias de este carril están
   fusionadas), así que la base compuesta de los merges es redundante y el alcance del slug se mide contra
   `af9b1f7f`: exactamente 2 commits y exactamente los 6 archivos de abajo.

## Alcance (6 archivos, los 2 commits del slug sobre `af9b1f7f`)

- `generador/Importador/Emisor/FilamentResourceEmitter.php` (el gate: `is_a()` por FQCN, sin import).
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php` (el test del step-up completado exige `toBeNull()`,
  el estado persistido y el guardado; y la matriz de 15 casos del gate).
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php` (la regresión: el recurso emitido no
  importa la `Response` del gate sin calificar y la mira por su FQCN).
- `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`
- `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php`
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una comparación de clase dentro de un helper privado del
  bloque emitido, que ya lleva otros helpers estáticos privados (`estadoDe`, `etiqueta`). Un Strategy o un objeto
  de valor para «resultado de un gate» agregaría indirección en código que se copia a cada módulo importado y no
  tiene un segundo consumidor.

## Reglas del constructor (obligatorias)

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-141-stepup`, rama `fix/import-stepup-mfa-r2`. Usa `git -C <ruta>`
  o `env -C <ruta>`; nunca `cd`.
- El código ya está hecho y commiteado (2 commits sobre `af9b1f7f`): **no hay nada que implementar ni que
  commitear**. El constructor solo registra verificaciones.
- TDD: no se toca código. Si una verificación falla, se diagnostica; si el fallo es del código, `bloqueo.md` y PARAR.
- **Prohibido** editar, mover o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- **Prohibido** Docker, `gh`, `git push`, red, `.env` (ni `.env.testing`), `CARGA_MAX*`, `SKIP_PREPUSH`,
  `--no-verify`, `core.hooksPath`, `git stash`, `git reset --hard`. No se tocan `.githooks`, `.github/`,
  `composer.*`, `phpstan.neon`, `phpunit.xml`, `vendor/`, `schemas/**`, `presets/**`.
- Lo pesado (Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Ningún comando de `verificar.sh '<cmd>'` lleva comillas simples: van con comillas dobles o sin comillas.

## Tarea 1 — el test del step-up completado y la matriz del gate

Ya commiteada (commit `53a95ad9`). El constructor **no la repite**: solo registra en verde sus verificaciones.

Verificaciones (con `1`, cada una con `bash "$S/verificar.sh" i141-fix-stepup-mfa-r5 1 '<cmd>'`):

1. El corpus del archivo de la matriz, medido por JUnit (27 tests, 0 fallos, 0 errores, 0 omitidos):
   `vendor/bin/pest --log-junit /tmp/i141-r5-carga.xml --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/Emisores/CargaRealRecursoTest.php && grep -qE "tests=\"27\".*errors=\"0\" failures=\"0\" skipped=\"0\"" /tmp/i141-r5-carga.xml`
2. El formato del archivo tocado: `vendor/bin/pint --test tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`

## Tarea 2 — el gate del recurso emitido y los dorados

Ya commiteada (commit `1d51ec92`). El constructor **no la repite**: solo registra en verde sus verificaciones.

Verificaciones (con `2`, cada una con `bash "$S/verificar.sh" i141-fix-stepup-mfa-r5 2 '<cmd>'`):

1. El corpus del archivo del emisor, medido por JUnit (9 tests, 0 fallos, 0 errores, 0 omitidos):
   `vendor/bin/pest --log-junit /tmp/i141-r5-emisor.xml --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php && grep -qE "tests=\"9\".*errors=\"0\" failures=\"0\" skipped=\"0\"" /tmp/i141-r5-emisor.xml`
2. La regresión en verde, con su filtro:
   `~/bin/carga-segura i141-stepup-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite --filter="step-up MFA mira la Response del gate por su FQCN" tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`
3. El formato de los dos archivos de código:
   `vendor/bin/pint --test generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`
4. La regeneración comparada (el `diff -r` queda como evidencia):
   `( T="$(mktemp -d)" && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria; RC=$?; rm -rf "$T"; test $RC = 0 )`
5. El módulo versionado sigue íntegro: `SCAFFOLD_MODULOS_DIR=tests/Generador/fixtures/modulos php bin/scaffold module verify veterinaria --json`
6. El emisor no usa `Gate::allows` (lo que lo fija `FilamentResourceEmitterTest.php`):
   `! git diff "$(git merge-base HEAD origin/develop)" HEAD -- generador/Importador/Emisor/FilamentResourceEmitter.php | grep -E "^\+.*Gate::allows"`
7. PHPStan nivel 8: `~/bin/carga-segura i141-stepup-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
8. La suite de emisores: `~/bin/carga-segura i141-stepup-pest-emisores -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php`

## Tarea final — el alcance, los escáneres y la suite

Verificaciones (con `final`, cada una con `bash "$S/verificar.sh" i141-fix-stepup-mfa-r5 final '<cmd>'`):

1. `test "$(git rev-list --count "$(git merge-base HEAD origin/develop)"..HEAD)" = 2`
2. `test "$(git diff --name-only "$(git merge-base HEAD origin/develop)" HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`
3. `! git diff "$(git merge-base HEAD origin/develop)" HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`
4. `B="$(git merge-base HEAD origin/develop)"; red-team-fuzzer --base "$B" .`
5. `B="$(git merge-base HEAD origin/develop)"; universal-pattern-detector --with-semgrep --base "$B" generador/Importador/Emisor/FilamentResourceEmitter.php`
6. La suite de emisores otra vez, con `final` (el comando de la Tarea 2, punto 8).

## Criterios de aceptación

- El alcance del slug son 2 commits sobre `af9b1f7f` y exactamente los 6 archivos de arriba; nada más cambia.
- El gate del step-up MFA: solo `true` o una `Illuminate\Auth\Access\Response` con `allowed() === true` completan el
  step-up; `false`, `null`, `1`, `'true'`, `[true]`, un objeto cualquiera con `allowed()` y toda `Response` que niega
  se niegan (15 casos, todos en verde). Sin usuario autenticado se niega aunque el gate permita.
- El recurso emitido no importa la `Response` del gate sin calificar y la mira por su FQCN (regresión en
  `FilamentResourceEmitterTest.php`), y lo emitido coincide byte a byte con el fixture (`diff -r` = 0 y
  `module verify veterinaria` = 0).
- `verificacion.txt` tiene los verdes de la Tarea 1 con `1`, los de la Tarea 2 con `2` y los de la final con `final`,
  todos con `exit=0`.

## Fuera de alcance

- Los avisos `file_get_contents(.env)` de la suite en el worktree (el plan r2 los declaraba fuera de alcance y el
  archivo de entorno no se crea).
- El `CHANGELOG.md`: lo lleva el slug `i141-fix-stepup-mfa-r4` en la rama `fix/import-stepup-mfa`.
- Push, PR, final remoto y merge de la rama: los hace el arquitecto.

PLAN_LISTO
