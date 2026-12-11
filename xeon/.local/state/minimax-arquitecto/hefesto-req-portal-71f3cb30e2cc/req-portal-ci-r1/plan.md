# Plan: req-portal-ci-r1 — CI de la PR #197 en verde y rama al día con develop

Repo: `/home/cesar/ai-worktrees/hefesto-req-portal` (Hefesto-spa/hefesto-scaffold), rama `feature/req-portal`,
PR #197 (draft, base `develop`). Zona sensible (cifrado de respuestas, Ley 21.719): la PR queda abierta, sin merge.

## Datos de cliente: no

## Diagnóstico

Medido el 10-dic-2026 en HEAD `fb7f545b` (= `origin/feature/req-portal`; la copia local estaba 511 commits detrás
porque otra sesión empujó el merge de develop; se avanzó con `git merge --ff-only`, sin cambios locales).

1. **CI roja, causa única visible.** Run `47675999669` (workflow CI, job «Pint + Pest», paso `./vendor/bin/pest`):
   `PHP Fatal error: Cannot redeclare function consultasDelListado() (previously declared in
   tests/Feature/ListadosSinConsultasPorFilaTest.php:36) in tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php on line 13`.
   El job «CI listo» falla en cascada. Los otros 10 checks pasan.
   - `tests/Feature/ListadosSinConsultasPorFilaTest.php:36` — `function consultasDelListado(Closure $accion): int` (vino de develop).
   - `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php:13` — `function consultasDelListado(object $test, User $u): int`
     y `:24` `function listadoConDatos(User $u, int $cuantos): void` (de esta rama). Usos en `:36`, `:38`, `:40` y siguientes del mismo archivo.
   - Pest carga todos los archivos en un solo proceso PHP y los archivos de test no tienen `namespace`: dos funciones globales
     con el mismo nombre son un fatal que **aborta toda la suite**. Por eso pueden existir rojos escondidos detrás.
   - Reproducido en local hoy **sin base de datos**: `./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` → rc=1 con «Cannot redeclare function consultasDelListado»
     (el fatal salta al cargar los archivos). Solo `PortalListadoTest.php` con `--list-tests` → rc=0.
   - `tests/Feature/ListadosSinConsultasPorFilaTest.php:25` usa `RefreshDatabase` y corre todas las migraciones; la de
     `database/migrations/2026_08_18_120000_create_personas_table.php:86-89` usa `REGEXP_REPLACE`, que SQLite no tiene: ese
     archivo **no** corre en SQLite. Su regresión queda en la CI de GitHub (MariaDB/Postgres). Sin Docker no hay MariaDB local.
   - Barrido de duplicados con el **mismo algoritmo de tokens de la guardia** (Tarea 2), ejecutado por el arquitecto sobre
     `git archive 744ac9c6 tests` (árbol ya mergeado con develop): 475 funciones globales, **un solo duplicado**:
     `consultasdellistado` (`Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`, `Feature/ListadosSinConsultasPorFilaTest.php`);
     `seomiteporherramientaausente` presente. `git status --porcelain --untracked-files=all -- tests` → vacío (no hay archivos sueltos). Los `veterinaria*` repetidos están en
     `tests/Generador/fixtures/` (excluidos de la suite en `phpunit.xml:18`), no cuentan.
2. **Rama atrasada.** `git rev-list --left-right --count origin/feature/req-portal...origin/develop` → `103 47`
   (47 detrás de `origin/develop` = `8b0321ca`). `mergeStateStatus` = `BEHIND`.
   `git merge-tree --write-tree --name-only HEAD origin/develop` → árbol `744ac9c6`, **sin conflictos** (71 archivos, todos de develop).
3. Rondas anteriores: `req-portal-defectos-r3`, `req-portal-plantilla-env` y `req-portal-segunda-casa` con `VEREDICTO: APROBADO`.
   Este plan no toca su código, solo el nombre de dos helpers de test y la integración de develop.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un choque de nombres entre dos helpers globales de test y un merge
  de la base; renombrar con prefijo del archivo es el arreglo de causa. Un patrón sería ruido.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/hefesto-req-portal`. Nunca `cd`: usa `git -C /home/cesar/ai-worktrees/hefesto-req-portal` y `env -C /home/cesar/ai-worktrees/hefesto-req-portal ...`.
- Todos los comandos usan la ruta literal de `verificar.sh` (no dependen de una variable `$S`). **Toda** evidencia con
  `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 <N|final> [--rojo] '<comando>'`.
  Nunca edites `verificacion.txt` a mano. Si `verificar.sh` sale 65 (bloque abierto) para y reporta.
- TDD: el test rojo se registra con `--rojo` **antes** del cambio de código; luego el verde sin `--rojo`.
- Commits en español, sin atribución a IA, con `git -C /home/cesar/ai-worktrees/hefesto-req-portal commit --only -- <rutas> -m "<mensaje literal>"` (salvo el
  merge de la Tarea 1, que es `git merge`). Prohibido: `--no-verify`, variables `*_OMITIR`, `SKIP_PREPUSH`, Docker,
  `git reset --hard`, `rebase`, force-push, borrar ramas o worktrees, tocar `.superpowers/` fuera de lo que escribe `verificar.sh`,
  `push` (lo hace el arquitecto), `gh pr ...`.
- No toques `tests/Feature/ListadosSinConsultasPorFilaTest.php` (viene de develop): se renombra el helper de esta rama.
- Requisito previo: el entorno del worktree ya provee `APP_KEY` (las rondas `req-portal-defectos-r3` corrieron estos mismos
  tests en SQLite). Si algún comando falla con `MissingAppKeyException` o «No application encryption key», parar y reportar;
  no crear ni editar `.env`.
- Si un test de aceptación resulta contradictorio o el merge trae conflictos, **para y reporta** con la salida literal.

## Tarea 1 — Integrar `origin/develop` (merge, sin rebase)

**Pasos**
1. `git -C /home/cesar/ai-worktrees/hefesto-req-portal fetch origin` y `git -C /home/cesar/ai-worktrees/hefesto-req-portal rev-parse origin/develop`.
   Luego `test "$(git -C /home/cesar/ai-worktrees/hefesto-req-portal rev-parse HEAD)" = "$(git -C /home/cesar/ai-worktrees/hefesto-req-portal rev-parse origin/feature/req-portal)"`:
   si sale ≠ 0 (otra sesión empujó a la rama), parar y reportar sin mergear.
   El diagnóstico se midió contra `8b0321ca660caa2be13d2ec341715f1e7d660e09`. Si es otro commit, anotar el SHA nuevo en
   `.superpowers/minimax/req-portal-ci-r1/reporte.md` y correr `git -C /home/cesar/ai-worktrees/hefesto-req-portal merge-tree --write-tree --name-only HEAD origin/develop`:
   si lista conflictos (más de una línea de salida o rc ≠ 0), parar y reportar sin mergear.
2. `git -C /home/cesar/ai-worktrees/hefesto-req-portal status --porcelain --untracked-files=no` debe salir vacío (si no, parar y reportar).
2b. Antes, **sin** `verificar.sh`: `git -C /home/cesar/ai-worktrees/hefesto-req-portal merge-base --is-ancestor origin/develop HEAD`;
   si sale 0 («develop ya integrado»), parar y reportar sin registrar nada. Si sale 1, registrar el rojo: `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 1 --rojo 'git merge-base --is-ancestor origin/develop HEAD'` (debe salir 0: hoy la rama no contiene develop).
3. `git -C /home/cesar/ai-worktrees/hefesto-req-portal merge --no-ff origin/develop -m "Merge develop en feature/req-portal: pone la rama al día con la base para la CI de la PR #197"`.
   Se espera merge limpio (medido: sin conflictos). Si `develop` avanzó y aparecen conflictos, parar y reportar los archivos.

**Tests de aceptación**
- `git merge-base --is-ancestor origin/develop HEAD` → rc 0 (hoy rc 1: rojo).
- Regresión de los tests del portal en el árbol mergeado (segundo comando de Verificación; excluye `PortalListadoTest.php`,
  que se arregla en la Tarea 2): rc 0. No es rojo hoy; es la regresión del merge.

**Verificación** (en este orden)
- `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 1 'git merge-base --is-ancestor origin/develop HEAD'`
- `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php tests/Generador/Modulos/Requerimientos/Portal/ComprobanteFirmaTest.php'`
  → rc 0. (Son todos los `*Test.php` de `Portal/` salvo `PortalListadoTest.php`.)

Si el segundo comando sale ≠ 0, parar y reportar la salida literal; no modificar código ni tests para que pase en SQLite.
El merge ya hecho no se deshace (prohibido `reset --hard`).

**Commit**: el propio merge del paso 3 (mensaje literal arriba). No hay commit adicional.

## Tarea 2 — Ningún helper global de test repetido (guardia + renombre)

**Pasos**
1. Crear `tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php` con **exactamente** este contenido:

```php
<?php

declare(strict_types=1);

/*
 * Pest carga todos los archivos de test en un solo proceso y no tienen namespace:
 * dos `function x()` globales con el mismo nombre son un fatal que aborta la suite
 * completa (PR #197: consultasDelListado). Esta guardia lo detecta antes de la CI.
 */
it('ningún archivo de test declara una función global con el nombre de otra', function () {
    $raiz = dirname(__DIR__);
    $vistas = [];
    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));

    foreach ($archivos as $archivo) {
        $ruta = $archivo->getPathname();
        // Recorre todo tests/ (también archivos sin versionar): un archivo suelto que choque también rompe Pest.
        if (! str_ends_with($ruta, '.php') || str_contains($ruta, DIRECTORY_SEPARATOR.'fixtures'.DIRECTORY_SEPARATOR)) {
            continue;
        }
        // Con tokens, no con regex: el texto de heredocs y strings (código generado) no cuenta.
        $tokens = PhpToken::tokenize((string) file_get_contents($ruta));
        if (array_filter($tokens, fn (PhpToken $t): bool => $t->is(T_NAMESPACE)) !== []) {
            continue;
        }
        $nivel = 0;
        $anterior = null;
        foreach ($tokens as $i => $t) {
            if ($t->text === '{' || $t->is([T_CURLY_OPEN, T_DOLLAR_OPEN_CURLY_BRACES])) {
                $nivel++;
            }
            if ($t->text === '}') {
                $nivel--;
            }
            // Función de primer nivel con nombre (no closure, no `use function x;`).
            if ($nivel === 0 && $t->is(T_FUNCTION) && ! $anterior?->is(T_USE)) {
                $j = $i + 1;
                while (isset($tokens[$j]) && $tokens[$j]->is([T_WHITESPACE, T_COMMENT, T_DOC_COMMENT])) {
                    $j++;
                }
                if (isset($tokens[$j]) && $tokens[$j]->text === '&') {
                    $j++;
                    while (isset($tokens[$j]) && $tokens[$j]->is(T_WHITESPACE)) {
                        $j++;
                    }
                }
                if (isset($tokens[$j]) && $tokens[$j]->is(T_STRING)) {
                    $vistas[strtolower($tokens[$j]->text)][] = substr($ruta, strlen($raiz) + 1);
                }
            }
            if (! $t->isIgnorable()) {
                $anterior = $t;
            }
        }
    }

    // La guardia no vale si no recorrió tests/: exige helpers estables de tests/Pest.php y un mínimo de funciones.
    // Límite conocido: los archivos con namespace se saltan (hoy ningún test con namespace declara funciones globales).
    expect($vistas)->toHaveKey('seomiteporherramientaausente')->toHaveKey('something');
    expect(count($vistas))->toBeGreaterThan(100);

    $repetidas = array_filter($vistas, fn (array $rutas): bool => count($rutas) > 1);

    expect($repetidas)->toBe([]);
});
```

2. Registrar el **rojo** (hoy `consultasDelListado` está dos veces):
   `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php'`
   y el rojo de la reproducción del fatal:
   `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 2 --rojo './vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'`
   (ambos deben salir 0 en `verificar.sh --rojo`, es decir, el comando falla). Copiar a `.superpowers/minimax/req-portal-ci-r1/reporte.md`
   la salida del rojo de la guardia y comprobar que muestra `consultasdellistado` con las dos rutas
   (`Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` y `Feature/ListadosSinConsultasPorFilaTest.php`). Si falla por
   otro motivo (p. ej. falta una clave), parar y reportar.
3. En `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`, renombrar **todas** las apariciones
   (declaración y llamadas) de:
   - `consultasDelListado` → `consultasDelListadoPortal`
   - `listadoConDatos` → `listadoPortalConDatos`
   Sin otro cambio en el archivo (mismas firmas, mismo cuerpo, mismas aserciones). Comprobar con
   `command grep -nE "consultasDelListado\(|listadoConDatos\(" tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` → sin salida.
   Si después del renombre la guardia sigue roja por un nombre distinto de `consultasdellistado`, **parar y reportar** la salida
   literal; no renombrar nada fuera de `PortalListadoTest.php`.
4. `./vendor/bin/pint tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`
   (si Pint reformatea la guardia, se acepta su formato).

**Tests de aceptación**
- `tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php` › «ningún archivo de test declara una función global con el nombre de otra»:
  entrada = árbol `tests/` del repo; aserciones: `$vistas` tiene las claves `seomiteporherramientaausente` y `something`
  (`tests/Pest.php:141` y `:129`), más de 100 funciones (medido: 475), y `expect($repetidas)->toBe([])`.
  **Rojo hoy únicamente** por `expect($repetidas)->toBe([])`, con `consultasdellistado` y sus dos rutas en la salida. Verde tras el paso 3.
- Carga conjunta `./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` en un solo proceso, sin base de datos: **rojo hoy**
  (fatal «Cannot redeclare», rc 1), rc 0 tras el paso 3. Prueba el síntoma real de la CI.
- `PortalListadoTest.php` › «el listado hace las mismas consultas con 2 que con 8 requerimientos» y demás casos del archivo: regresión, siguen verdes.
- `tests/Feature/ListadosSinConsultasPorFilaTest.php`: regresión en la CI de GitHub (MariaDB), que el arquitecto registra tras el
  push (Tarea final). No corre en SQLite (`REGEXP_REPLACE` en una migración); no está modificado.

**Verificación**
- `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'` → rc 0.
- `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 2 './vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'` → rc 0.
- `env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 2 './vendor/bin/pint --test tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'` → rc 0.

**Commit**
`git -C /home/cesar/ai-worktrees/hefesto-req-portal commit --only -- tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php -m "fix(tests): renombra los helpers del listado del portal que chocaban con consultasDelListado de develop y abortaban Pest; agrega guardia contra funciones globales repetidas en tests"`
(la guardia es archivo nuevo: `git -C /home/cesar/ai-worktrees/hefesto-req-portal add -- tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php` justo antes, con esa ruta exacta).

## Tarea final

Todo con `verificar.sh req-portal-ci-r1 final`:
1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php` → rc 0
   (solo `Portal/`, que es lo medido en SQLite; el resto de `Requerimientos/` corre en la CI de GitHub),
   y `./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` → rc 0.
   Si algún caso falla, parar y reportar la salida literal. No se modifica ningún test ni código para que pase en SQLite.
2. `./vendor/bin/pint --test` → rc 0. Si falla, comparar los archivos señalados con
   `git -C /home/cesar/ai-worktrees/hefesto-req-portal diff --name-only fb7f545b..HEAD`: si son de develop, parar y reportar la
   salida literal sin formatearlos; si son de la Tarea 2, `./vendor/bin/pint <archivo>`, commit aparte
   (`git commit --only -- <archivo> -m "style(tests): formato de Pint en <archivo>"`) y repetir.
3. Evidencia del cambio (registrada con `verificar.sh`): `red-team-fuzzer tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` → rc 0.
4. Árbol completo, primero **fuera** de `verificar.sh`: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
   Si sale ≠ 1, se registra ese mismo comando con `verificar.sh … final` (rc 0). Si sale 1, se compara el archivo del
   hallazgo con `git -C /home/cesar/ai-worktrees/hefesto-req-portal diff --name-only fb7f545b..HEAD`: de develop →
   se anota en `reporte.md` con la línea literal y se sigue, sin registrarlo (no bloquea ni deja un rojo); de la Tarea 2 →
   se corrige y se repite. `universal-pattern-detector` excluye `tests/`: su salida no es evidencia del diff.
5. `test -z "$(git status --porcelain --untracked-files=no)"` → rc 0.

PHPStan nivel 8 y la suite completa (Pest sobre MariaDB/Postgres, Playwright) corren en GitHub. Tras el push, el
**arquitecto** (no el constructor) registra:
`env -C /home/cesar/ai-worktrees/hefesto-req-portal bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-portal-ci-r1 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'` → rc 0,
y lo contrasta con `gh pr checks 197 -R Hefesto-spa/hefesto-scaffold` mirando el estado real (cancelado ≠ verde).
Si la CI muestra rojos nuevos que el fatal escondía, van a un plan `req-portal-ci-r2`.

## Notas para la revisión

- El merge de la Tarea 1 trae 71 archivos de develop ya revisados y mergeados allá: **no** entran en la revisión. Lo
  revisable de este plan es (a) que el merge sea limpio — `git show --remerge-diff <merge>` vacío o solo con lo que trae develop,
  sin resoluciones manuales — y (b) `git diff <merge>..HEAD`, que solo debe tocar los dos archivos de la Tarea 2.
  La revisión corre con `ARQUITECTO_CADENA=claude`. Fuentes, separadas:
  (1) César, 10-dic-2026, cita exacta de la memoria
  `/home/cesar/.claude/projects/-home-cesar-Dev/memory/feedback-solo-claude-opus-y-baratos-20261210.md:11`:
  «cierres y abras y cierres todos los planes paso a paso para completar todo muni graneros y hefesto solo con claude
  opus 5.5 y modelos más baratos para leer y escribir usa máximos sub agentes».
  (2) Regla del carril (no es dicho de César; la agrega el brief del orquestador, no versionado): «Crítica y revisión
  SOLO con Claude: `ARQ_CRITICOS=opus` para `sellar` y `ARQUITECTO_CADENA=claude` para `revisar`/`confirmar`».
  (3) El encargo de esta ronda a este arquitecto fija literalmente, para `confirmar req-portal-defectos`,
  `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude`. La regla (2)/(3) es
  específica, y manda sobre la cadena por defecto del CLAUDE.md (`copilot → …`); solo cambia **quién** revisa. Copilot no
  participa, así que su tope de 2 MiB no aplica. La regla de zona sensible sigue intacta: la aprobación de Claude sobre este
  cambio se trata como pendiente de confirmación de otra casa, la PR #197 queda abierta con CI verde y **sin merge**, y el
  reporte lo anota como «pendiente confirmación de otra casa».
- Escáneres: ver Tarea final, pasos 3-4 (hallazgo de develop → `reporte.md`, no bloquea; el de la Tarea 2 se corrige).

## Sellado forzado (César, 10-dic, ronda extra)

Ronda extra de crítica Opus autorizada por César; todas sus objeciones son menores (robustez de comandos, alcance de
escáneres y de SQLite, precisión de una cita) y quedaron aplicadas. Ninguna cambia diseño ni seguridad:
1. Rama remota movida → Tarea 1 paso 1: `test HEAD = origin/feature/req-portal`, si no, parar sin mergear.
2. Rojo 2b imposible si develop ya está integrado → comprobación previa sin `verificar.sh`; si sale 0, parar sin registrar.
3. `$S` vacío en shell nueva → todos los comandos usan la ruta literal de `verificar.sh`.
4. Escáneres del árbol completo → `red-team-fuzzer` acotado a las 2 rutas de la Tarea 2 como evidencia; el árbol
   completo se corre fuera de `verificar.sh` y un hallazgo de develop va a `reporte.md` sin bloquear.
5. Cita «textual» inexacta → cita exacta de la memoria (`:11`), separada de la regla del carril y del encargo de esta ronda.
6. Tarea final en SQLite sin medir → acotada a `Requerimientos/Portal` + la guardia; el resto en la CI de GitHub.

## Fuera de alcance

- Merge de la PR #197 (zona sensible: queda abierta con CI verde, pendiente confirmación de otra casa).
- Cambios en `tests/Feature/ListadosSinConsultasPorFilaTest.php` o en cualquier código de `presets/`/`app/`.
- Rojos de la CI que no aparezcan hasta que el fatal deje de abortar la suite (plan r2).
- Release, tag o despliegue.

PLAN_LISTO
