# inv-ci-rapido-r4: poner el PR #18 al día con develop

## Diagnóstico
El PR #18 (`feature/ci-rapido-develop`, head `5617183`) está `CONFLICTING`: develop avanzó 86 commits, entre ellos el
release de inventario a producción y shared 1.27.1. Un merge de prueba de `graneros/develop` sobre `5617183` da conflicto
en 12 archivos:
- `.github/workflows/ci.yml`: un solo bloque. HEAD agrega el paso «Seleccionar tests impactados» (`id: impacto`,
  `tools/ci/tests-impactados.sh`) y develop agrega en el mismo punto «Instalar age y jq», que necesitan
  `DespliegueVuelveAtrasTest` y `LimpiezaGhcrTest`. Hay que conservar los dos pasos.
- 11 tests de `tests/Feature/Terreno/` (`AmbitoDeterministaTest`, `ColaOfflinePorUsuarioTest`,
  `ConsultaAlMaestroAuditadaTest`, `DuplicadoPorDocumentoTest`, `ElementosAcotadosPorAmbitoTest`,
  `EscrituraExigeSectorTest`, `FotosDeVisitaPrivadasTest`, `HistorialAcotadoTest`, `IdempotenciaDeVisitaTest`,
  `PoliticaDeContenidoDeTerrenoTest`, `TopeDeEscrituraEnTerrenoTest`). HEAD cambió `RefreshDatabase` por
  `LazilyRefreshDatabase` y develop agregó imports y reescribió el cuerpo. La resolución toma el contenido de develop
  y cambia solo el trait a `LazilyRefreshDatabase`, en el import y en el uso.

Además, develop trae tests nuevos con `RefreshDatabase`, por ejemplo los de `tests/Feature/Seguridad/Predespliegue/`.
`tests/Unit/BaseDeTestRapidaTest.php` exige que ningún archivo de `tests/` fuera de `EXCEPCIONES` use `RefreshDatabase`
sin `Lazily`. Por eso esos archivos nuevos también se convierten. La excepción son los que hacen DDL, según el mismo
criterio de r2: si calzan
`grep -lE "Schema::(drop|table|create)|DB::statement|DROP TABLE|ALTER TABLE|migrate:|->down\(\)|->up\(\)"`,
conservan `RefreshDatabase`, se agregan a `EXCEPCIONES` y llevan un comentario de una línea con el motivo (en MariaDB el
DDL confirma la transacción).

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: es un merge con resolución mecánica de conflictos; no hay diseño nuevo.

## Reglas del constructor
- Trabajas en `/home/cesar/ai-worktrees/inv-ci-rapido`, rama `feature/ci-rapido-develop`. El remoto es `graneros`.
  `graneros/develop` ya está traído.
- Prohibido: Docker, `CARGA_MAX*`, `composer install/update`, `npm ci`, la suite completa, Playwright, push y
  `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`. Sin `--rebase` ni `reset`.
- Commits en español con el porqué, sin atribución a una IA y con hooks activos. El merge se cierra con
  `git -c core.fsmonitor=false commit --no-edit` (`--only` no aplica a un merge). Los commits siguientes usan
  `git -c core.fsmonitor=false commit --only -m '…' -- <rutas>`.
- No se toca `app/`, `database/`, `config/`, `routes/`, `resources/` ni ninguna aserción. De los tests solo cambia el
  trait (import y uso), salvo el comentario de excepción.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: merge de develop con los conflictos resueltos
1. `git -c core.fsmonitor=false merge --no-ff graneros/develop`.
2. `ci.yml`: deja los dos pasos, primero «Instalar age y jq» (el de develop) y después «Seleccionar tests impactados».
   El resto del archivo queda como lo deja git, sin marcadores.
3. Los 11 tests de Terreno: el contenido de develop (`git checkout --theirs`), con `RefreshDatabase` →
   `LazilyRefreshDatabase` en el import y en el uso. Excepción: si alguno calza el regex DDL del diagnóstico, conserva
   `RefreshDatabase` y entra a `EXCEPCIONES`.
4. Cierra el merge.

Verificación (con el `S` de la skill), primero `--rojo` y después verde, en este orden: tras el merge y antes de la
Tarea 2 el test debe fallar por los archivos nuevos de develop.
`bash $S/verificar.sh inv-ci-rapido-r4 1 --rojo 'bash -c "! grep -rlE \"^(<<<<<<<|>>>>>>>|=======$)\" tests .github && ./vendor/bin/pest tests/Unit/BaseDeTestRapidaTest.php --fail-on-skipped --fail-on-incomplete"'`

## Tarea 2: convertir los tests nuevos de develop
Lista: `git grep -lE "(?<!Lazily)RefreshDatabase" -- tests` no sirve (git grep no tiene lookbehind). Usa
`grep -rlP '^(?!\s*(//|\*|#)).*(?<!Lazily)RefreshDatabase\b' tests --include=*.php`, menos `tests/Pest.php` y menos
los archivos que ya están en `EXCEPCIONES`.
- Si un archivo de esa lista calza el regex DDL: se agrega a `EXCEPCIONES`, en orden alfabético, con el comentario del motivo.
- Si no: `RefreshDatabase` → `LazilyRefreshDatabase` en el import y en el uso.
- Commit: `Convierte a LazilyRefreshDatabase los tests que trajo develop`.

Verificación (verde):
`bash $S/verificar.sh inv-ci-rapido-r4 2 'bash -c "set -e; ./vendor/bin/pest tests/Unit/BaseDeTestRapidaTest.php tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-skipped --fail-on-incomplete; find tests -name \"*.php\" -print0 | xargs -0 -n1 php -l > /dev/null; ./vendor/bin/pint --test tests"'`

## Verificación final
- `bash $S/verificar.sh inv-ci-rapido-r4 final 'git diff --stat graneros/develop...HEAD -- app database config routes resources'`
  debe salir vacío: el PR no toca código de la aplicación.
- El arquitecto empuja y espera el CI del PR #18 en GitHub (la suite completa corre ahí: el PR toca `ci.yml`). Si un
  test cae por la base perezosa, se agrega a `EXCEPCIONES` con su motivo en una ronda nueva.

## Fuera de alcance
- Cambiar la lógica del filtro, `ci-listo.sh` o los tests impactados (r2/r3 ya aprobados).
- Shared 1.27.2, el carril de purga/PropagaSupresion, `desplegar.yml`.

## Crítica
ARQ_CRITICA_PLAN=0: es un merge mecánico de un PR ya aprobado en r2/r3; agy dio 429 (cuota individual) hoy y el cupo
de Codex se reserva para la revisión.

PLAN_LISTO
