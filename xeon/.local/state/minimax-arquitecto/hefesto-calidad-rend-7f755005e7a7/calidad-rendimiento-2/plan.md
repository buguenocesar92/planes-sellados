# calidad-rendimiento-2: índice de fecha en la auditoría y presupuesto de listados, sin `pint.json` y con evidencia del CI

Worktree `~/ai-worktrees/hefesto-calidad-rend`, rama `feature/calidad-rendimiento-20261201` (no cambiar de rama), base
`origin/develop` @ a62d497a. Va por su propio PR a `develop`. Zona sensible: una migración.

Reemplaza al slug `calidad-rendimiento`. Su `verificacion.txt` quedó con un `inicio` de la Tarea 1 sin `fin` (el
constructor se cortó). Ese archivo no se edita a mano, así que la evidencia se rehace acá. El contenido técnico (la
migración, los umbrales y la calibración) es el de `calidad-rendimiento/plan.md`, que fue criticado y calibrado el 1-dic.
Este plan solo cambia dos cosas: cómo se cumple Pint y dónde corren los tests con base.

## Diagnóstico

- El constructor cortado dejó sin commit, en el árbol:
  - `database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php`, que cumple el contrato de
    `calidad-rendimiento` (misma conexión y tabla que el paquete activitylog, índice `activity_log_created_at_index`,
    `down()` con `dropIndex`).
  - `tests/Feature/ListadosSinConsultasPorFilaTest.php`, copia literal del test viejo.
  - Un bloque en `CHANGELOG.md`.
  - **`pint.json`, que ningún plan pide.** Saca dos tests de Pint con `notPath` para que la copia literal sobreviva al
    fixer `fully_qualified_strict_types` (`Illuminate\Support\Facades\Schema::hasIndex(...)` en línea). Además
    `tests/` viaja a los proyectos generados, así que la excepción se propagaría. **Se borra.** Los tests de aceptación
    de este slug ya vienen formateados por Pint (`use Illuminate\Support\Facades\Schema;` y `Schema::hasIndex`). Tienen
    los mismos casos, aserciones y umbrales (`CONSULTAS_MAXIMAS_POR_MEDICION = 15`,
    `MILISEGUNDOS_MAXIMOS_POR_MEDICION = 1_500`).
- Falta `tests/Feature/ListadosConDiezMilFilasTest.php`.
- Desde el 2-dic no hay carga en el Xeon (orden de César). No hay MariaDB local sin docker. Los tests con base, la suite,
  PHPStan y las migraciones los corre el CI del PR en GitHub (`ubuntu-24.04`, porque `vars.RUNNER_CI` no está definida
  en el repo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un índice y pruebas de presupuesto.

## Reglas para el constructor (obligatorias)

- Solo este worktree y esta rama. Archivos: los de cada tarea.
- Prohibido: docker en cualquier forma, tests con base de datos, suites completas, PHPStan completo, Playwright,
  `--no-verify`, `git stash`, `git add -A`, push, PR, editar `verificacion.txt` a mano, subir `CARGA_MAX*`, leer `.env`
  o credenciales, `pkill`. No tocar `.githooks`, `.github/`, `composer.*`, `phpstan.neon` ni `phpunit.xml`. No crear
  `pint.json`.
- Los tests de aceptación se copian con `cp` desde `.superpowers/minimax/calidad-rendimiento-2/aceptacion/` a
  `tests/Feature/` (mismo nombre), sin cambiar una línea. No subir umbrales.
- Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución
  a IA. El hook `pre-commit` corre normalmente.
- Registrar cada verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-rendimiento-2 <N|final> [--rojo] '<comando>'`.

## Tarea 1: índice de fecha en `activity_log`, sin `pint.json`, y prueba de N+1

Archivos: borrar `pint.json`. `tests/Feature/ListadosSinConsultasPorFilaTest.php` (copia de `aceptacion/`). La migración
`database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php` tal como está en el árbol. Si no
coincide con el contrato de `calidad-rendimiento/plan.md` («Contrato de la migración»), se ajusta a él. `CHANGELOG.md`:
el bloque «Corregido: la auditoría se leía entera…» se queda, pero sin la viñeta de `pint.json`.

La viñeta de `pint.json` del bloque de `CHANGELOG.md` ocupa dos líneas: se borran las dos. De paso, «existaban» pasa a «existían».

Verificación, primero con `--rojo` (antes de los cambios: falla porque existe `pint.json`) y después en verde, con el
comando literalmente idéntico. `verificar.sh` ya lo corre con `bash -c`: no se envuelve en otro.
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-rendimiento-2 1 --rojo 'test ! -e pint.json && ./vendor/bin/pint --test tests/Feature/ListadosSinConsultasPorFilaTest.php database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && php -l database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && diff -q .superpowers/minimax/calidad-rendimiento-2/aceptacion/ListadosSinConsultasPorFilaTest.php tests/Feature/ListadosSinConsultasPorFilaTest.php && grep -q "activity_log_created_at_index" database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && grep -q "dropIndex" database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && ! grep -q "pint.json" CHANGELOG.md && ! grep -q "byte a byte" CHANGELOG.md && ! grep -q "existaban" CHANGELOG.md && grep -q "agregar_indice_de_fecha_a_activity_log" CHANGELOG.md'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-rendimiento-2 1 'test ! -e pint.json && ./vendor/bin/pint --test tests/Feature/ListadosSinConsultasPorFilaTest.php database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && php -l database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && diff -q .superpowers/minimax/calidad-rendimiento-2/aceptacion/ListadosSinConsultasPorFilaTest.php tests/Feature/ListadosSinConsultasPorFilaTest.php && grep -q "activity_log_created_at_index" database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && grep -q "dropIndex" database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php && ! grep -q "pint.json" CHANGELOG.md && ! grep -q "byte a byte" CHANGELOG.md && ! grep -q "existaban" CHANGELOG.md && grep -q "agregar_indice_de_fecha_a_activity_log" CHANGELOG.md'
```

Commit. `pint.json` nunca estuvo versionado: se borra del árbol con `rm pint.json` y no entra en ningún commit.
```bash
git -c core.fsmonitor=false add -- tests/Feature/ListadosSinConsultasPorFilaTest.php database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php
git -c core.fsmonitor=false commit --only -m 'rendimiento: índice por fecha en la auditoría y prueba de que los listados no consultan por fila' -- tests/Feature/ListadosSinConsultasPorFilaTest.php database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php CHANGELOG.md
```

## Tarea 2: presupuesto de los listados con 10 mil filas

Archivos: `tests/Feature/ListadosConDiezMilFilasTest.php` (copia de `aceptacion/`).

Verificación (solo verde: es un archivo nuevo de prueba de cobertura):
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-rendimiento-2 2 './vendor/bin/pint --test tests/Feature/ListadosConDiezMilFilasTest.php && php -l tests/Feature/ListadosConDiezMilFilasTest.php && diff -q .superpowers/minimax/calidad-rendimiento-2/aceptacion/ListadosConDiezMilFilasTest.php tests/Feature/ListadosConDiezMilFilasTest.php'
```

Commit:
```bash
git -c core.fsmonitor=false add -- tests/Feature/ListadosConDiezMilFilasTest.php
git -c core.fsmonitor=false commit --only -m 'rendimiento: presupuesto de consultas y latencia de los listados con 10 mil filas' -- tests/Feature/ListadosConDiezMilFilasTest.php
```

## Tarea final: verificación completa [ARQUITECTO]

La hace el arquitecto, no el constructor. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` y
`SP=/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad`.
1. `bash $S/verificar.sh calidad-rendimiento-2 final 'test ! -e pint.json && test -z "$(git -c core.fsmonitor=false status --porcelain -- app database tests CHANGELOG.md)"'` (exit 0).
2. Push de la rama y PR a `develop`. Cuando ya aparezcan los checks (justo después del push sale «no checks reported»),
   se registra la evidencia remota con el script equivalente al comando literal del brief (`~/Dev/reports/personal/dev-8c-brief-carril.md`,
   «Evidencia remota en la práctica»):
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh calidad-rendimiento-2 final '$SP/evidencia-pr.sh hefesto-scaffold P'`
   (con `$SP` expandido a ruta absoluta y `P` = número del PR). Exige todos los checks en pass o skipping y `headRefOid` = `HEAD`.
   Nunca `gh pr checks` a secas como verde. El CI corre Pest con MariaDB (y `MigracionesPortablesTest` también en Postgres), PHPStan, Pint y los escáneres. Si `$SP/evidencia-pr.sh` no existe, se recrea con el comando literal del brief antes de registrar.
   `MigracionesPortablesTest` corre `migrate:fresh` y luego `migrate:reset --path=database/migrations`, así que ejecuta
   el `down()` de esta migración.
3. Las cinco líneas `[10k] …` del log del CI quedan en `verificacion.txt`. Primero
   `RUN=$(GH_TOKEN="$(gh auth token --user buguenocesar92)" gh run list -R buguenocesar92/hefesto-scaffold -w ci.yml -b feature/calidad-rendimiento-20261201 --json databaseId,headSha -q ".[] | select(.headSha==\"$(git -C ~/ai-worktrees/hefesto-calidad-rend rev-parse HEAD)\") | .databaseId" | head -1)`
   y después
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh calidad-rendimiento-2 final 'set -o pipefail; n=$(gh run view <RUN> -R buguenocesar92/hefesto-scaffold --log | grep -F "[10k]" | tee /dev/stderr | wc -l); test "$n" -eq 5'`
   (con `<RUN>` reemplazado por su número). Si `ListadosConDiezMilFilasTest` falla por umbral en GitHub, se anotan las
   líneas `[10k]` y no se suben umbrales sin un plan nuevo.

## Crítica del plan (Copilot, 2-dic, cuenta personal): OBJECIONES, respondidas

1. Que los listados muestren registros: no se acepta en este slug. El objetivo es la regresión de N+1, y la búsqueda de
   10k ya exige `assertCanSeeTableRecords`. Agregar aserciones de página sin poder correrlas en local (no hay base sin
   docker) arriesga un rojo por paginación u orden que no prueba nada del rendimiento. Queda como mejora fuera de alcance.
2. Aceptada: `dentroDelPresupuesto()` pasa a `toBeLessThanOrEqual` en las dos cotas. La copia de `aceptacion/` ya lo trae.
3. No se acepta: con `CACHE_STORE=array` (`phpunit.xml`), `Cache::flush()` no hace consultas y cuesta microsegundos.
   Sacarlo de la acción medida dejaría la caché caliente tras la pasada de calentamiento de `medirConDiezMil`.
4. Cubierta: `MigracionesPortablesTest` ejecuta el `down()` en el CI (Tarea final, punto 2).
5. Cubierta: el comando literal de evidencia remota compara `headRefOid` con `HEAD`.
6. Aceptada: Tarea final, punto 3.
7. Aceptada: el texto del commit de la Tarea 1 ya dice que `pint.json` se borra del árbol y no entra en ningún commit.
8. Anotado: estas pruebas no son cobertura de autorización ni de IDOR, y no se presentan como tal.

Ronda 2 (Copilot): OBJECIONES, respondidas.
1. No aplica. `Migrator::usingConnection()` fija la conexión por omisión a la de `--database` mientras corre, así que
   `Schema::connection(config('activitylog.database_connection'))` (null) resuelve a la conexión que se migra. Es el mismo
   patrón que la migración que crea la tabla (`2026_06_02_124830_create_activity_log_table.php:11,27`), que ya pasa
   `MigracionesPortablesTest` en MariaDB y Postgres.
2. Fuera de alcance: el guard de `MigracionesPortablesTest` es previo y este plan no lo toca.
3. Aceptada (corrige la respuesta 1 de la ronda 1). Cada prueba de N+1 suma, fuera de la medición,
   `expect(livewire(<Listado>::class)->instance()->getTableRecords()->count())->toBeGreaterThan(0)`
   (`HasRecords::getTableRecords()` es público en Filament). No depende del orden ni de la página. Ya está en la copia de `aceptacion/`.

Ronda 3 (Opus de solo lectura, porque Copilot respondió «no disponible», gh copilot rc=1): OBJECIONES, aceptadas todas.
1. Las invocaciones de `verificar.sh` van completas y sin `bash -c` anidado.
2. La verificación de la Tarea 1 exige borrar las dos líneas de la viñeta de `pint.json`, corregir «existaban» y conservar el bloque.
3. La Tarea final define `$S` y `$SP`, usa `evidencia-pr.sh` (el hook rechaza el literal en línea) y espera a que aparezcan los checks.
4. y 5. El registro de `[10k]` exige exactamente 5 líneas y dice cómo obtener `RUN`, con el token en línea.
6. El docblock de la copia de `ListadosConDiezMilFilasTest` ya no dice «Xeon» ni «verificacion.txt»; casos y umbrales iguales.

Ronda 4 (Opus de solo lectura): CRITICA: SIN_OBJECIONES. Sus dos notas menores quedaron aplicadas en la Tarea final, punto 2.

## Fuera de alcance

- Índices en `users.name`/`users.created_at` y `activity_log.event`.
- LCP/INP en navegador (`calidad-a11y`).
- Cambios de paginación o de columnas de los listados.
- Integrar en la rama del barrido: va por su propio PR.

PLAN_LISTO
