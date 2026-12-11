# Plan esqueleto-construible-r4 — re-verificación del r3 (sin cambios de código)

Repo `hefesto-scaffold` (Hefesto, cuenta `buguenocesar92`). Worktree `/home/cesar/ai-worktrees/scaffold-esqueleto-v1`,
rama `fix/esqueleto-construible`, PR `Hefesto-spa/hefesto-scaffold#262` a `develop`. HEAD al planificar:
`9b3650c5528714dc70efbcc0d861d2ea408aefb8` (publicado en `origin/fix/esqueleto-construible`).
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

## Diagnóstico

- El r3 (`.superpowers/minimax/esqueleto-construible-r3/plan.md`, especificación copiada abajo en el Anexo) se
  construyó entero: `cdd84173` (Tarea 1, merge de develop `f61ce626` con el lock regenerado solo en hash y plataforma),
  `7ab76987` (Tarea 2) y `9b3650c5` (Tarea 3), empujados. `ci-github.sh` sobre `9b3650c` dio 14 checks, 14 verdes
  (`esqueleto-construible-r3/verificacion.txt`, último bloque), con `Pint + PHPStan + audit` y `CI listo` incluidos.
- Error del arquitecto en el plan r3, Tarea final, paso 3b: `universal-pattern-detector` acepta **una sola** ruta
  (`usage: universal-pattern-detector … [ruta]`); con dos sale con «unrecognized arguments» y ese bloque quedó con
  `exit=1` (`esqueleto-construible-r3/verificacion.txt`, bloque del paso 3b). La compuerta de entrega
  (`$S/comprobar-entrega.sh`, regla 3) exige que el último bloque verde de cada comando salga 0, y la evidencia no se
  edita: se rehace en este slug con el comando corregido (un archivo por invocación).
- Qué contiene el diff revisado (`git diff f61ce626`), además del r3:
  - El slug original `esqueleto-construible` (plan `.superpowers/minimax/esqueleto-construible/plan.md`), 15 commits
    `be8fa6f1..7c518598`: `be8fa6f1`, `65d3ec5e`, `373d2cda`, `1983475d`, `0bdae383`, `e5ec7b83`, `6f2e4db2`,
    `113e6e34`, `3f1161a1`, `32d27b2e`, `4a7e4ddb`, `0919f550`, `2cde1810`, `17fc4458`, `7c518598`.
  - Lo cerrado en sus revisiones: `revision-4.md` verificó en el código los nueve ítems de `revision-2.md`
    (tabla «Ítem rev. 2 | Estado | Dónde») y dio por cumplidos los criterios de las Tareas 3, 4, 5 y 6 y el alcance.
    Lo **único** pendiente eran sus tres ítems de CAMBIOS (CI rojo sin diagnóstico, verde de la Tarea 6 sin
    explicación, suite completa local) y una observación (`ElProyectoGeneradoArrancaTest.php:94` sin redactar), que
    el r3 resuelve (Anexo; `reporte.md` del r3 con la evidencia).
  - El r2 (`esqueleto-construible-r2`) quedó abandonado sin commits: su constructor abortó el merge (`git merge --abort`).
- Medido por el arquitecto antes de sellar (fuera de `verificar.sh`), los tres comandos del detector de la Tarea
  final (pasos 4-6) salen 0, cada uno con «Alcance: archivo · 1 archivos analizados» y «0 ALTO, 0 MEDIO, 0 BAJO»:
  `tests/Generador/Nucleo/ayudas.php`, `tests/Generador/ElProyectoGeneradoArrancaTest.php` y
  `tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php`.
- También medidos antes de sellar (solo lectura, salida 0 los cuatro): Tarea 1 paso 3 (`composer audit --locked
  --no-dev`), Tarea 2 paso 2 (el `.phar` 2.8.9 existe), Tarea 2 paso 3 (`find` en la caché de `hefesto/*`) y Tarea 2
  paso 5 (2.8.9 «not up to date» y 2.11.4 válido sobre el lock de develop).
- Dónde están los rojos y la evidencia del r3 (`.superpowers/minimax/esqueleto-construible-r3/verificacion.txt`):
  Tarea 1, rojo de `composer audit` `:1-14` (exit 1); Tarea 2, rojo de «qué Composer lo juzgó» `:50-72` (exit 2);
  Tarea 3, rojo de PHPStan `:92-121` (exit 1) y rojo de los tests de la sonda `:122-293` (exit 2); el bloque 3b que
  falló y motiva este r4 `:400-407` («unrecognized arguments»); CI 14/14 verde sobre `9b3650c` `:408-424`.
- Los rojos ya quedaron registrados en el r3 y hoy **no** se pueden repetir: el código ya está (p. ej. el rojo de
  `composer audit` hoy sale 0 porque Laravel ya está en 13.46, y el rojo de PHPStan sobre `ayudas.php` hoy sale 0). En
  el r4 **no se corre ningún rojo**.

## Alcance del diff revisado (`git diff --name-only f61ce626 9b3650c5`, 16 archivos)

Todos están en alcance. Los de `generador/`, `presets/` y `tools/` vienen del slug original y su especificación es
`.superpowers/minimax/esqueleto-construible/plan.md` (Tareas 1-2 cumplidas antes; 3: el test de punta a punta decide
por sonda; 4: la suite deja de ensuciar; 5: la herramienta del motor deja el manifiesto válido y el lock sincronizado;
6: un Composer real confirma que el lock del proyecto generado está fresco). `revision-4.md` verificó esas tareas en el
código. Commits sin contar merges (`cdd84173` es el merge de develop):

| Archivo | Commits | Origen |
|---|---|---|
| `CHANGELOG.md` | `0bdae383`, `e5ec7b83`, `4a7e4ddb`, `0919f550`, `9b3650c5` | original (entrada «Sin publicar») + r3 T3 (viñeta) |
| `composer.json` | `be8fa6f1` (+ merge `cdd84173`) | original T1: `ext-pdo_mysql` |
| `composer.lock` | `be8fa6f1` (+ merge `cdd84173`) | original T1 + r3 T1: solo `content-hash` y `platform` respecto de develop |
| `generador/Consola/ComandoNew.php` | `65d3ec5e` | original T2: no entregar un esqueleto que no arranca |
| `presets/completo/Preset.php` | `e5ec7b83`, `6f2e4db2`, `32d27b2e` | original T2/T5: comprobación del lock al cambiar de motor |
| `tools/aplicar-motor-db.php` | `be8fa6f1`, `1983475d`, `e5ec7b83` | original T1/T5 |
| `tools/extensiones-del-motor.php` | `e5ec7b83`, `17fc4458` | original T5: manifiesto válido, lock siempre sincronizado |
| `tests/Generador/ComposeExtractIrGeneracionTest.php` | `113e6e34` | original: fixture del rescate con manifiesto y lock |
| `tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php` | `2cde1810` | original T4 |
| `tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php` | `7c518598`, `7ab76987` | original T6 + r3 T2 |
| `tests/Generador/ElProyectoGeneradoArrancaTest.php` | `373d2cda`, `e5ec7b83`, `0919f550`, `7c518598`, `7ab76987`, `9b3650c5` | original T3/T6 + r3 T2/T3 |
| `tests/Generador/EsqueletoConstruibleTest.php` | `65d3ec5e`, `e5ec7b83`, `2cde1810` | original T2/T4 |
| `tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php` | `be8fa6f1`, `e5ec7b83`, `3f1161a1`, `4a7e4ddb`, `17fc4458` | original T1/T5 |
| `tests/Generador/MotorPostgresTest.php` | `e5ec7b83`, `4a7e4ddb`, `2cde1810` | original T4/T5 |
| `tests/Generador/Nucleo/ComandoNewTest.php` | `65d3ec5e` | original T2 |
| `tests/Generador/Nucleo/ayudas.php` | `4a7e4ddb`, `0919f550`, `2cde1810`, `7c518598`, `7ab76987`, `9b3650c5` | original T3/T4/T6 + r3 T2/T3 |

## Base de revisión (la fija el arquitecto, no el constructor)

- `sellar` escribe como base el HEAD (`$S/claude-arquitecto.sh:732`), que será `9b3650c5…`. Con esa base el diff de
  `revisar` (`claude-arquitecto.sh:1140`) saldría **vacío**. Después de `sellar` el arquitecto reemplaza
  `~/.local/state/minimax-arquitecto/scaffold-esqueleto-v1-cba28c678308/esqueleto-construible-r4/base.txt` por
  `f61ce626158a9d61df99ef662441d9800709bc9e` (`origin/develop`, ya integrado en `cdd84173`): el diff revisado es
  exactamente lo que el PR #262 agrega sobre develop. Órdenes literales del arquitecto:
  - después de cada `sellar`: `printf '%s\n' f61ce626158a9d61df99ef662441d9800709bc9e > /home/cesar/.local/state/minimax-arquitecto/scaffold-esqueleto-v1-cba28c678308/esqueleto-construible-r4/base.txt`;
  - antes de lanzar al constructor y antes de cada `revisar`:
    `test "$(cat /home/cesar/.local/state/minimax-arquitecto/scaffold-esqueleto-v1-cba28c678308/esqueleto-construible-r4/base.txt)" = f61ce626158a9d61df99ef662441d9800709bc9e` (si sale distinto de 0, no se lanza nada).
  - antes de lanzar al constructor, en el mismo comando que lo lanza: `[ -n "${COMPOSER_AUTH:-}" ] || { echo "falta COMPOSER_AUTH"; exit 1; }`
    (solo comprueba que exista; nunca imprime su valor).
  (La comprobación de base que aparece dentro del Anexo es la del r3 y no se usa.)

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** El r4 no cambia código: solo rehace evidencia.

## Reglas para el constructor (obligatorias)

- **Lista cerrada.** Solo se ejecutan el Paso 0 y las invocaciones de `verificar.sh` de las secciones `## Tarea 1`, `## Tarea 2`,
  `## Tarea 3` y `## Tarea final`, en ese orden, copiadas literalmente. **Nada del Anexo se ejecuta**: ni ediciones,
  ni `git add`, ni `merge`, ni `composer update`/`install`, ni commits, ni push, ni rojos.
- Si una invocación sale distinto de 0, **para**: escribe en `.superpowers/minimax/esqueleto-construible-r4/bloqueo.md`
  el comando, el código de salida y la causa (sin secretos), anota también la causa en `reporte.md` debajo de la línea
  r4, y no corras ninguna invocación posterior. No la rodees ni la repitas cambiando comillas.
- Prohibido: editar archivos versionados, `--no-verify`, Docker, `reset`, force-push, editar `verificacion.txt` o
  `plan.md`, lanzar `revisar` o `sellar`. `COMPOSER_AUTH` está exportado: nunca lo imprimas ni lo escribas.
- Únicos archivos que se escriben (no versionados, `.gitignore:54`): `reporte.md` (lo crea el **primer** paso, abajo)
  y, solo si algo falla, `bloqueo.md`, ambos en `.superpowers/minimax/esqueleto-construible-r4/`.

## Paso 0 — Reporte (antes de la Tarea 1)

`env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash -c 'cp .superpowers/minimax/esqueleto-construible-r3/reporte.md .superpowers/minimax/esqueleto-construible-r4/reporte.md && printf "\n%s\n" "## r4: re-verificación por el paso 3b del r3 (universal-pattern-detector acepta una sola ruta); sin cambios de código, HEAD 9b3650c5" >> .superpowers/minimax/esqueleto-construible-r4/reporte.md'` → 0
(sin `verificar.sh`: no es una verificación).

## Tarea 1 — Evidencia de la integración de develop (`cdd84173`)

El primer comando registra que todo corre sobre el HEAD publicado y con el árbol limpio.

1. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 1 'test "$(git rev-parse HEAD)" = 9b3650c5528714dc70efbcc0d861d2ea408aefb8 && test -z "$(git status --porcelain)"'` → 0.
2. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 1 'composer validate --strict'` → 0.
3. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 1 'composer audit --locked --no-dev --format=plain'` → 0.
4. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 1 'test "$(git diff --numstat f61ce626158a9d61df99ef662441d9800709bc9e -- composer.lock composer.json)" = "$(printf "1\t0\tcomposer.json\n3\t2\tcomposer.lock")"'` → 0.
5. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 1 'git merge-base --is-ancestor f61ce626158a9d61df99ef662441d9800709bc9e HEAD'` → 0.
6. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 1 'test -z "$(git status --porcelain)"'` → 0.

## Tarea 2 — Evidencia del candado del lock y de la versión de Composer (`7ab76987`)

El comando 6 se corre **dos veces seguidas**, sin tocar nada entre una y otra.

1. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 'composer --version | grep -E "Composer version 2\.11\."'` → 0.
2. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 'ls -la --time-style=full-iso /home/cesar/.local/bin/composer /home/cesar/.local/share/composer/2025-05-13_14-01-37-2.8.9-old.phar'` → 0.
3. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 'find /home/cesar/.cache/composer/files/hefesto/laravel-ui /home/cesar/.cache/composer/files/hefesto/laravel-shared -name "*.zip" -printf "%TY-%Tm-%Td %TH:%TM:%TS %p\n"'` → 0.
4. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 '[ -n "${COMPOSER_AUTH:-}" ] && echo COMPOSER_AUTH presente || echo COMPOSER_AUTH ausente; echo "COMPOSER_HOME=${COMPOSER_HOME:-sin definir}"; command -v composer'` → 0.
5. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 'd=$(mktemp -d) && git show f61ce626158a9d61df99ef662441d9800709bc9e:composer.lock > "$d/composer.lock" && git show f61ce626158a9d61df99ef662441d9800709bc9e:composer.json > "$d/composer.json" && php /home/cesar/.local/share/composer/2025-05-13_14-01-37-2.8.9-old.phar validate --no-check-publish -d "$d" 2>&1 | grep "not up to date" && composer validate --no-check-publish -d "$d"; r=$?; rm -rf "$d"; exit "$r"'` → 0.
6. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ElProyectoGeneradoArrancaTest.php --compact --fail-on-skipped'` → 0.
7. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 2 './vendor/bin/pint --test tests/Generador/Nucleo/ayudas.php tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ElProyectoGeneradoArrancaTest.php'` → 0.

## Tarea 3 — Evidencia de la sonda (`9b3650c5`)

1. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php --compact'` → 0.
2. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --filter="el proyecto generado" --fail-on-skipped --compact'` → 0.
3. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 3 'c="$(mktemp -d)"; env -u COMPOSER_AUTH COLUMNS=400 COMPOSER_CACHE_DIR="$c" php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --filter="arranca y su suite corre" > "$c.out" 2>&1; s=$?; cat "$c.out"; grep -q "no puede bajar los paquetes privados" "$c.out" && grep -q "1 skipped" "$c.out" && [ "$s" -eq 0 ]; r=$?; rm -rf "$c" "$c.out"; exit "$r"'` → 0.
4. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 3 './vendor/bin/phpstan analyse --memory-limit=1G --no-progress --level=8 tests/Generador/Nucleo/ayudas.php'` → 0.
5. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 3 './vendor/bin/pint --test tests/Generador/Nucleo/ayudas.php tests/Generador/ElProyectoGeneradoArrancaTest.php'` → 0.

## Tarea final — Escáneres, HEAD publicado y suite completa en GitHub

Sin push (la rama ya está publicada en `9b3650c5`). La suite completa (Pest, PHPStan nivel 8, Playwright) la cubre
`ci-github.sh`, no se corre en local.

1. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final './vendor/bin/pint --test'` → 0.
2. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'red-team-fuzzer .'` → 0.
3. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'universal-pattern-detector --with-semgrep .'` → 0.
4. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'o=$(universal-pattern-detector --with-semgrep tests/Generador/Nucleo/ayudas.php 2>&1); r=$?; printf "%s\n" "$o"; [ "$r" -eq 0 ] && printf "%s\n" "$o" | grep -qE "[1-9][0-9]* archivos analizados"'` → 0.
5. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'o=$(universal-pattern-detector --with-semgrep tests/Generador/ElProyectoGeneradoArrancaTest.php 2>&1); r=$?; printf "%s\n" "$o"; [ "$r" -eq 0 ] && printf "%s\n" "$o" | grep -qE "[1-9][0-9]* archivos analizados"'` → 0.
6. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'o=$(universal-pattern-detector --with-semgrep tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php 2>&1); r=$?; printf "%s\n" "$o"; [ "$r" -eq 0 ] && printf "%s\n" "$o" | grep -qE "[1-9][0-9]* archivos analizados"'` → 0.
7. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'test "$(git rev-parse HEAD)" = 9b3650c5528714dc70efbcc0d861d2ea408aefb8 && git fetch origin fix/esqueleto-construible && test "$(git rev-parse HEAD)" = "$(git rev-parse origin/fix/esqueleto-construible)"'` → 0.
8. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh esqueleto-construible-r4 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'` → 0. Si sale 124 (checks pendientes al agotar el plazo), repetir **una vez** la misma invocación, literal (la compuerta
   toma el último resultado). Con cualquier otro código distinto de 0, parar.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica (opus) sobre el r4. Las objeciones de la ronda 5 eran menores y quedaron incorporadas sin otra
ronda: ruta absoluta de `verificar.sh` (sin depender de `$S`), el paso 7 de la Tarea final también fija el HEAD a
`9b3650c5` (medido: sale 0) y referencias exactas a los rojos del r3. Se sella con `ARQ_CRITICA_PLAN=0`, según la
instrucción del coordinador para este carril (forzar tras 5 rondas si solo quedan menores).

## Crítica del plan (registro)

- Ronda 1 (opus, 6): plan reescrito como lista cerrada. Ronda 2 (opus, 5): aceptadas todas (tercer archivo al
  detector, órdenes literales de base, contexto del slug original, `bloqueo.md`, Paso 0 del reporte). Ronda 3 (opus, 4):
  aceptadas todas (tabla de alcance, detector medido antes de sellar, comprobación de `COMPOSER_AUTH`, reintento único
  de `ci-github.sh` con 124). La ronda 4 criticó por error el texto de la ronda 3 sin cambios (falló el script de
  edición del arquitecto).

## Fuera de alcance

- Cualquier cambio de código, de lock o de manifiesto; push; merge del PR (lo hace el coordinador tras la revisión).
- Los avisos de `laravel/mcp` (dev): el CI audita con `--no-dev`.

## Anexo: especificación del r3 (ya construida; NADA de esto se ejecuta en el r4)

La revisión contrasta el diff contra esta especificación. Las órdenes de ejecución que contiene ya se cumplieron en
`cdd84173`, `7ab76987` y `9b3650c5`.

### Diagnóstico

### Ítem 1 de revision-4: el CI rojo es `composer audit`, ajeno a la rama y ya corregido en develop

- `revision-4.md` ítem 1: `Pint + PHPStan + audit` y `CI listo` en rojo sobre `7c518598`.
- Log medido por el arquitecto (`gh run view 48619354160 --job 149413059441 --log-failed`): el paso que falla es
  `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:104-105`), con seis avisos de
  `laravel/framework` publicados el 2026-12-09 (`Affected versions: <12.76.0|>=13.0.0,<13.46.0`; p. ej.
  GHSA-584h-q53v-xhgf, GHSA-ghf7-h74p-xxrm, GHSA-fm9p-5jp3-v552). La rama tiene `laravel/framework v13.45.0` en el lock.
  No lo causa el diff de la rama: la rama solo agrega `"ext-pdo_mysql": "*"` (`composer.json:16`, commit `be8fa6f1`)
  y el `content-hash`/`platform` del lock.
- `develop` ya lo corrigió: `80a4e080` sube `laravel/framework` a 13.46 y guzzle a 8.6.4 (PR #263, merge `f61ce626`).
  La rama va 2 commits detrás de `origin/develop` (`f61ce626158a9d61df99ef662441d9800709bc9e`), base común `8b0321ca`.
- `gh pr update-branch 262` da conflicto en `composer.lock`: los dos lados tocan el `content-hash`
  (`composer.lock:7`) y la rama además agrega `ext-pdo_mysql` a `platform` (`composer.lock:15099-15104` en la rama).
  `composer.json` no choca: la rama toca la línea 16 y develop la 23 (`"laravel/framework": "^13.46"`).
- Ensayo medido por el arquitecto en un directorio aparte: lock de `origin/develop` + `composer.json` de develop con la
  línea `ext-pdo_mysql` + `composer update --lock --no-install --no-scripts --no-plugins` (Composer 2.11.4) →
  `Lock file operations: 0 installs, 0 updates, 0 removals`; el lock solo cambia `content-hash` y `platform`;
  `composer validate --strict` → válido; `composer audit --locked --no-dev` → «No security vulnerability advisories
  found», salida 0. **Trampa medida:** con la API de GitHub activa, Composer reescribe el `source.url` de los tres paquetes
  privados de `https://github.com/...` a `git@github.com:...` (líneas 2865, 2949 y 11749 del lock), con o sin
  `COMPOSER_AUTH` (ver «Por qué hay un r3»). Con `use-github-api: false` en un `COMPOSER_HOME` temporal no pasa; la
  Tarea 1 lo hace así y lo comprueba con `--numstat`.
- `composer audit --locked` **con** dev da 3 avisos de `laravel/mcp` (dev). El CI audita con `--no-dev`: fuera de
  alcance (ver abajo).

### Ítem 2 de revision-4: la Tarea 6 pasó a verde porque cambió el Composer del Xeon, y la sonda tiene un hueco real

Evidencia medida por el arquitecto (2026-12-10):

- `/home/cesar/.local/bin/composer` fue reemplazado a las **15:28:48** (`ls --time-style=full-iso`): hoy es
  **Composer 2.11.4** (2026-12-09). La versión anterior quedó como
  `/home/cesar/.local/share/composer/2025-05-13_14-01-37-2.8.9-old.phar` (**2.8.9**).
- Con 2.8.9, `composer validate` sobre el lock **de develop** (`origin/develop`, que no tiene nada de esta rama)
  dice «The lock file is not up to date…», salida 2. Con 2.11.4, el mismo par manifiesto/lock es válido. Es decir:
  **2.8.9 y 2.11.4 calculan distinto el `content-hash`**, y el modelo del repo (`hashDeContenidoDeComposer`) coincide
  con 2.11.4.
- Orden de los hechos: la corrida 1 de la Tarea 6 (`esqueleto-construible/verificacion.txt:1186-1213`, «not up to
  date») corrió con 2.8.9; el binario cambió a 2.11.4 a las 15:28:48; la corrida 2 (`:1214-1266`) ya no se quejó del
  lock pero recibió 404 al bajar los dist privados; los zip de `hefesto/laravel-ui`, `-shared` y `-candados` entraron
  a la caché (`~/.cache/composer/files/hefesto/*/`) a las **15:30:31**; la corrida 3 (`:1267-1274`, «4 passed») y el
  commit `7c518598` (15:30:46) vienen justo después. Hoy el mismo comando da «4 passed» **sin** `COMPOSER_AUTH`,
  porque sirve los dist desde esa caché.
- **El hueco de la sonda (real, no de entorno):** `puedeInstalarLosPaquetesPrivados`
  (`tests/Generador/Nucleo/ayudas.php:145-171`) corre `composer show --available hefesto/laravel-shared`, que solo lee
  **metadatos**. Los metadatos se leen con las credenciales de git del sistema aunque Composer no tenga token; la
  descarga del dist (`api.github.com/.../zipball/...`) sí exige el token de Composer y da 404. Reproducido por el
  arquitecto con caché vacía y sin token: `composer create-project --no-install --prefer-dist
  --repository='{"type":"vcs","url":"https://github.com/Hefesto-spa/hefesto-laravel-shared.git"}'
  hefesto/laravel-shared <dir>` → 404, salida 100; con `COMPOSER_AUTH` del token de Hefesto → «Created project»,
  salida 0. Esa orden prueba lo mismo que necesita `composer install`: bajar un dist privado.
- Consecuencia: en un entorno con credenciales de git pero sin token de Composer, la sonda da verde, `install` cae
  con 404 y el test queda **rojo por entorno**, que es justo lo que el plan de origen quería eliminar.

### Ítem 3 de revision-4: la suite completa va a GitHub

- `esqueleto-construible/verificacion.txt` bloque `final` de `pest --compact --exclude-filter=...`: 812 fallos por
  `getaddrinfo for db failed` (no había MariaDB local). La regla vigente de la skill («Suites en GitHub»,
  `SKILL.md:162-173`) manda las suites completas a GitHub con `ci-github.sh` sobre el commit publicado. Este r3 no corre
  la suite completa en local: la evidencia es `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold` en verde
  sobre el HEAD empujado (cubre `Pint + Pest`, `Pint + PHPStan + audit`, `Playwright E2E`, `Proyecto generado …` y
  `CI listo`). El ítem 1 se cierra antes (Tarea 1), así que el segundo camino de `revision-4.md` ítem 3 queda válido.

### Observación de revision-4 (no bloqueante, se cierra igual)

- `tests/Generador/ElProyectoGeneradoArrancaTest.php:94` imprime `$resultado['salida']` sin pasar por
  `resumenSinCredenciales()`. Se cierra en el helper: `instaloElProyectoGenerado` devuelve la salida de un fallo ya
  redactada (Tarea 3), y la línea 94 queda igual.

### Base de revisión (la fija el arquitecto, no el constructor)

- `sellar` escribe como base el HEAD del momento (`$S/claude-arquitecto.sh:732`), `7c518598`. Con esa base `revisar`
  vería solo el diff del r3 (merge de develop incluido), no el PR entero.
- Después de `sellar` y antes de lanzar al constructor, el arquitecto reemplaza
  `~/.local/state/minimax-arquitecto/scaffold-esqueleto-v1-cba28c678308/esqueleto-construible-r3/base.txt` por
  `f61ce626158a9d61df99ef662441d9800709bc9e` (`origin/develop`, el commit que integra la Tarea 1). Como `revisar` hace
  `git diff <base>` contra el working tree (`claude-arquitecto.sh:1140`), tras el merge el diff revisado es
  **exactamente lo que el PR #262 agrega sobre develop**: todo el código del slug original más el r3, sin el ruido de
  la subida de Laravel de develop. (La base del slug original, `8b0321ca`, metería en el diff los 475 cambios de lock
  de `80a4e080`, que ya revisó el PR #263.)
- `sellar` reescribe `base.txt` en cada corrida: el reemplazo se rehace después de cada `sellar`, y antes de construir
  y de cada `revisar` el arquitecto comprueba `test "$(cat …/esqueleto-construible-r3/base.txt)" = f61ce626158a9d61df99ef662441d9800709bc9e`.
  El constructor no toca `~/.local/state`.

### Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son un merge, un comentario, el cambio de la orden de una sonda y
  la redacción de una salida: arreglos de causa en helpers de test, sin tres casos concretos ni acoplamiento probado.

### Reglas para el constructor (obligatorias)

- **Copia literal de los comandos de verificación.** Cada comando de este plan va ya escrito como invocación completa
  de `verificar.sh`, con las comillas resueltas: cópialo tal cual, sin cambiar comillas ni espacios (la compuerta
  empareja por la cadena exacta).

- Lee `.superpowers/minimax/esqueleto-construible/revision-4.md` entero: este plan responde a sus tres ítems.
- `git -C <wt>` y `env -C <wt>` siempre; nunca `cd`. Cada comando de verificación con
  `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 <N|final> [--rojo] '<cmd>'`.
- `COMPOSER_AUTH` llega exportado por el coordinador. **Nunca** lo imprimas, lo escribas en un archivo, en un commit,
  en `reporte.md` ni en `verificacion.txt`; para registrar si está presente usa solo
  `[ -n "${COMPOSER_AUTH:-}" ] && echo presente || echo ausente`.
- Commits con `git -C <wt> commit --only -m "<mensaje>" -- <rutas>` (archivos nuevos: antes `git add -- <ruta>`),
  salvo el commit de merge de la Tarea 1 (git no admite `--only` en un merge; ver la tarea). Mensajes en español, sin
  ninguna atribución a IA.
- Prohibido: `--no-verify`, `*_OMITIR`, Docker, `reset --hard`, `rebase`, force-push, editar `verificacion.txt`,
  `plan.md` o `critica-plan.md`, tocar archivos fuera de los listados, editar `composer.lock` a mano, `composer update`
  de paquetes (solo `--lock`), borrar ramas o worktrees, lanzar `revisar` o `sellar`.
- El push lo hace el constructor en el paso 4 de la Tarea final, después del último commit y antes de
  `ci-github.sh`. Es un push normal, nunca forzado; si falla el hook pre-push, para.
- Si un paso no da lo que el plan dice (p. ej. el `--numstat` de la Tarea 1), **para** y repórtalo con la salida
  exacta; no lo rodees.

### Especificación de la tarea 1 — Integrar `origin/develop` (Laravel 13.46) con el lock regenerado solo en hash y plataforma

**Archivos:** `composer.json` (lo resuelve git solo), `composer.lock` (conflicto). Ningún otro.

Pasos, en orden:

1. Rojo de partida (antes de tocar nada):
   `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 1 --rojo 'o=$(composer audit --locked --no-dev --format=plain 2>&1); printf "%s\n" "$o" | grep laravel/framework; ! printf "%s\n" "$o" | grep -q laravel/framework'`
   → sale 1 e imprime los avisos de `laravel/framework`. Si sale 0 (sin avisos), **para**: el diagnóstico no se cumple.
2. `git -C <wt> status --porcelain` vacío (salvo `.superpowers/`, ignorado). Si hay algo staged o modificado, para.
3. `git -C <wt> fetch origin develop` y comprobar `git -C <wt> rev-parse origin/develop` =
   `f61ce626158a9d61df99ef662441d9800709bc9e`. Si develop avanzó, para y repórtalo (la base de revisión cambiaría).
3b. Develop trae solo los dos archivos esperados:
   `test "$(git -C <wt> diff --name-only 8b0321ca655caa2be13d2ec341715f1e7d660e09 f61ce626158a9d61df99ef662441d9800709bc9e)" = "$(printf 'composer.json\ncomposer.lock')"`.
   Si sale distinto de 0 (develop tocó otro archivo), para y repórtalo.
4. `git -C <wt> merge --no-ff --no-commit f61ce626158a9d61df99ef662441d9800709bc9e` (merge normal; nunca rebase).
   Se espera conflicto solo en `composer.lock`. Si hay conflicto en otro archivo, para.
5. Tomar el lock de develop entero: `git -C <wt> checkout --theirs -- composer.lock` (en un merge, *theirs* es
   develop) y `git -C <wt> add -- composer.lock`. Comprobar que `composer.json` ya trae las dos líneas: `"ext-pdo_mysql": "*"` y
   `"laravel/framework": "^13.46"`.
6. Regenerar solo hash y plataforma, con `COMPOSER_AUTH` presente y la API de GitHub apagada en un `COMPOSER_HOME`
   temporal (así Composer no reescribe los `source.url` a SSH; medido por el arquitecto):
   `h="$(mktemp -d)" && printf '{"config":{"use-github-api":false}}\n' > "$h/config.json" && env -C <wt> COMPOSER_HOME="$h" composer update --lock --no-install --no-scripts --no-plugins --no-interaction; r=$?; rm -rf "$h"; [ "$r" -eq 0 ]`.
   Tiene que decir `Lock file operations: 0 installs, 0 updates, 0 removals`. Después,
   `git -C <wt> add -- composer.lock composer.json`.
7. Comprobar que el lock difiere de develop **solo** en `content-hash` y `platform` (3 líneas agregadas, 2 quitadas) y
   el manifiesto solo en `ext-pdo_mysql`:
   `test "$(git -C <wt> diff --numstat f61ce626158a9d61df99ef662441d9800709bc9e -- composer.lock composer.json)" = "$(printf '1\t0\tcomposer.json\n3\t2\tcomposer.lock')"`.
   Si falla (p. ej. aparecen `git@github.com:` en `source.url`), **para** y
   repórtalo con `git diff` del lock; no lo edites a mano.
8. `git -C <wt> commit -m "Integra develop (Laravel 13.46) y regenera el hash del lock con ext-pdo_mysql"`
   (commit de merge: sin `--only`, por eso el paso 2 exige el índice limpio).
9. `env -C <wt> composer install --no-interaction` para que el `vendor/` local quede en Laravel 13.46 antes de las
   tareas siguientes.

**Verificación (verde), en este orden:**

- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 1 'composer validate --strict'` → 0.
- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 1 'composer audit --locked --no-dev --format=plain'` → 0.
- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 1 'test "$(git diff --numstat f61ce626158a9d61df99ef662441d9800709bc9e -- composer.lock composer.json)" = "$(printf "1\t0\tcomposer.json\n3\t2\tcomposer.lock")"'` → 0.
- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 1 'git merge-base --is-ancestor f61ce626158a9d61df99ef662441d9800709bc9e HEAD'` → 0.
- Después del `composer install` del paso 9 (corre `post-autoload-dump`, que puede publicar assets), el árbol sigue
  limpio: `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 1 'test -z "$(git status --porcelain)"'` → 0. Si sale distinto de 0, **para** y reporta
  `git status`.

### Especificación de la tarea 2 — Explicar con evidencia el verde de la Tarea 6 y declarar la versión de Composer

**Archivos:** `tests/Generador/Nucleo/ayudas.php` (solo `elLockDelProyectoEstaFresco`, `:243-261`),
`tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php`,
`tests/Generador/ElProyectoGeneradoArrancaTest.php` (solo la línea 68) y
`.superpowers/minimax/esqueleto-construible-r3/reporte.md` (crear; no se versiona, `.gitignore:54`).

Decisión del arquitecto: con un Composer anterior a 2.11 el candado del lock **falla** (no se omite): un lock que el
Composer de la máquina no acepta es un problema real para quien va a instalar con ese Composer. Lo que cambia es que el
mensaje del fallo dice qué Composer lo juzgó, para que nadie tenga que adivinarlo como pasó en el r1.

1. Registrar la evidencia del entorno:
   - `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 'composer --version | grep -E "Composer version 2\.11\."'` → 0.
   - `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 'ls -la --time-style=full-iso /home/cesar/.local/bin/composer /home/cesar/.local/share/composer/2025-05-13_14-01-37-2.8.9-old.phar'` → 0.
   - `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 'find /home/cesar/.cache/composer/files/hefesto/laravel-ui /home/cesar/.cache/composer/files/hefesto/laravel-shared -name "*.zip" -printf "%TY-%Tm-%Td %TH:%TM:%TS %p\n"'` → 0.
   - `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 '[ -n "${COMPOSER_AUTH:-}" ] && echo COMPOSER_AUTH presente || echo COMPOSER_AUTH ausente; echo "COMPOSER_HOME=${COMPOSER_HOME:-sin definir}"; command -v composer'` → 0.
   - Composer 2.8.9 discrepa del hash incluso en el lock de develop y 2.11.4 lo acepta (temporal propio, borrado):
     `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 'd=$(mktemp -d) && git show f61ce626158a9d61df99ef662441d9800709bc9e:composer.lock > "$d/composer.lock" && git show f61ce626158a9d61df99ef662441d9800709bc9e:composer.json > "$d/composer.json" && php /home/cesar/.local/share/composer/2025-05-13_14-01-37-2.8.9-old.phar validate --no-check-publish -d "$d" 2>&1 | grep "not up to date" && composer validate --no-check-publish -d "$d"; r=$?; rm -rf "$d"; exit "$r"'` → 0.
2. Test primero, al final de `ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php`:

```php
it('el veredicto del candado dice qué Composer lo juzgó', function () {
    $dir = sys_get_temp_dir().'/scaffold-lock-version-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);

    try {
        $viejo = composerDeMentira(<<<'SH'
case "$1" in
  --version) echo "Composer version 2.8.9 2025-05-13 14:01:37"; exit 0;;
  validate) echo "./composer.json is valid but your composer.lock has some errors"; echo "- The lock file is not up to date with the latest changes in composer.json"; exit 2;;
esac
exit 0
SH, $dir);

        $resultado = elLockDelProyectoEstaFresco($dir, $viejo);

        expect($resultado['fresco'])->toBeFalse()
            ->and($resultado['version'])->toContain('2.8.9');
    } finally {
        (new Filesystem)->remove($dir);
    }
});
```

   Rojo: `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 --rojo "php -d memory_limit=1G vendor/bin/pest tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php --filter='qué Composer lo juzgó' --compact"`
   → distinto de 0 (hoy el resultado no tiene la clave `version`).

3. Código: `elLockDelProyectoEstaFresco` corre además `[$composer, '--version', '--no-interaction']` (mismo `cwd`,
   plazo 60 s) y devuelve `'version' => trim(strtok($version->getOutput(), "\n") ?: '') ?: 'desconocida'` (solo
   stdout: un aviso de PHP por stderr no puede ocupar su lugar) junto a `fresco` y `salida`; el
   `@return` pasa a `array{fresco: bool, salida: string, version: string}`. En
   `ElProyectoGeneradoArrancaTest.php:68` el mensaje pasa a
   `'el lock del proyecto generado está desfasado según '.$fresco['version'].': '.resumenSinCredenciales($fresco['salida'])`.

4. Agregar al docblock de `elLockDelProyectoEstaFresco`, inmediatamente después de la línea
   `` * Composer de verdad? `composer validate` lo dice sin red. `` (`ayudas.php:246`), este párrafo (literal):

```php
     *
     * El veredicto depende de la versión de Composer: el `content-hash` que
     * escribe el generador es el que calcula Composer 2.11 (verificado con
     * 2.11.4). Composer 2.8.9 calcula otro y da por desfasado incluso un
     * lock que Composer 2.11 acepta; con un Composer así de viejo este
     * candado se queja aunque el lock esté bien.
```

5. Repetir en serie, **dos veces seguidas sin tocar nada entre una y otra**, el comando verde de la Tarea 6 de origen:
   `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ElProyectoGeneradoArrancaTest.php --compact --fail-on-skipped'`
   → 0 las dos veces (`--fail-on-skipped`: un caso omitido no cuenta como verde).
6. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 2 './vendor/bin/pint --test tests/Generador/Nucleo/ayudas.php tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ElProyectoGeneradoArrancaTest.php'` → 0.
7. Escribir `reporte.md` con tres secciones, una por ítem de `revision-4.md`:
   - **Ítem 1:** causa del rojo (`composer audit`, avisos de `laravel/framework <13.46.0` del 9-dic, job
     `149413059441` del run `48619354160`), corregida por la integración de develop (Tarea 1) y confirmada por
     `ci-github.sh` (Tarea final).
   - **Ítem 2:** la línea de tiempo del Diagnóstico (Composer 2.8.9 → 2.11.4 a las 15:28:48; caché de dist a las
     15:30:31; commit 15:30:46), con la salida de los comandos del paso 1, qué cambió entre corridas (versión de
     Composer y caché; `COMPOSER_HOME` y `PATH` según lo registrado) y el hueco de la sonda que cierra la Tarea 3, con su **límite conocido**: la sonda prueba solo la descarga de
     `hefesto/laravel-shared`; si el token no alcanzara a `laravel-ui` o `-candados`, la instalación real podría
     servirlos desde la caché del sistema.
   - **Ítem 3:** la suite completa la cubre `ci-github.sh` sobre el HEAD publicado (Tarea final); la corrida local
     del r1 falló por falta de MariaDB (`getaddrinfo for db failed`), no por el código.
   Sin tokens ni contenido de `COMPOSER_AUTH`.
8. Commit: `git -C <wt> commit --only -m "El candado del lock dice qué Composer lo juzgó y de qué versión depende" -- tests/Generador/Nucleo/ayudas.php tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ElProyectoGeneradoArrancaTest.php`.

### Especificación de la tarea 3 — La sonda baja de verdad un paquete privado, con caché propia, y la salida de un fallo llega sin credenciales

**Archivos:** `tests/Generador/Nucleo/ayudas.php`, `tests/Generador/ElProyectoGeneradoArrancaTest.php`,
`CHANGELOG.md`.

**Línea de base de PHPStan** (antes de tocar nada; `phpstan.neon:30-39` deja `tests/` fuera de la cobertura, así que se
analiza a mano solo el archivo de helpers, que es el que tiene lógica). Medido por el arquitecto sobre `7c518598`: 1 error,
`ayudas.php:128` (`array_filter(..., 'strlen')`, `argument.type`), código de esta misma rama. Registrarlo:
`env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 --rojo './vendor/bin/phpstan analyse --memory-limit=1G --no-progress --level=8 tests/Generador/Nucleo/ayudas.php'`
→ distinto de 0.

**Tests primero** (en `ElProyectoGeneradoArrancaTest.php`, después del último `it`):

```php
it('una sonda que lee los metadatos pero no puede bajar el paquete omite, no falla', function () {
    // Corrida 2 del 10-dic: git tenía credenciales (los metadatos se leían)
    // pero la descarga del dist daba 404 sin el token de Composer.
    $sinDescarga = composerDeMentira(<<<'SH'
case "$1" in
  show) echo "hefesto/laravel-shared  v0.1.0"; exit 0;;
  create-project) echo 'The "https://api.github.com/repos/Hefesto-spa/hefesto-laravel-shared/zipball/abc" file could not be downloaded (HTTP/2 404 ):' >&2; exit 100;;
  install) echo "no debería llegar acá" >&2; exit 1;;
esac
exit 0
SH, $this->raiz.'/composer-sin-descarga');

    $resultado = instaloElProyectoGenerado($this->raiz, $sinDescarga);

    expect($resultado['estado'])->toBe('omitido')
        ->and($resultado['motivo'])->toContain('no puede bajar los paquetes privados');
});

it('una sonda que no responde a tiempo omite, no falla', function () {
    $colgado = composerDeMentira(<<<'SH'
case "$1" in
  create-project) exec sleep 5;;
  install) echo "no debería llegar acá" >&2; exit 1;;
esac
exit 0
SH, $this->raiz.'/composer-colgado');

    $resultado = instaloElProyectoGenerado($this->raiz, $colgado, 1);

    expect($resultado['estado'])->toBe('omitido')
        ->and($resultado['motivo'])->toContain('sin respuesta');
});

it('la salida de una instalación fallida llega sin credenciales', function () {
    $conToken = composerDeMentira(<<<'SH'
case "$1" in
  create-project) exit 0;;
  install) echo "token prueba0123456789abcdefghij0123456789abcdefghij" >&2; echo "Your requirements could not be resolved to an installable set of packages." >&2; exit 1;;
esac
exit 0
SH, $this->raiz.'/composer-con-token');

    $resultado = instaloElProyectoGenerado($this->raiz, $conToken);

    expect($resultado['estado'])->toBe('fallo')
        ->and($resultado['salida'])->not->toContain('prueba0123456789abcdefghij0123456789abcdefghij')
        ->and($resultado['salida'])->toContain('could not be resolved');
});

it('la versión de la sonda sale del lock solo si es una versión', function (string $version, ?string $esperada) {
    $proyecto = $this->raiz.'/proyecto';
    mkdir($proyecto, 0o755, true);
    file_put_contents($proyecto.'/composer.lock', (string) json_encode(['packages' => [[
        'name' => 'hefesto/laravel-shared',
        'version' => $version,
        'source' => ['type' => 'git', 'url' => 'https://evil.example/x.git', 'reference' => 'abc'],
    ]]]));

    expect(versionDelPaquetePrivadoEnElLock($proyecto))->toBe($esperada);
})->with([
    'versión con v' => ['v0.1.0', 'v0.1.0'],
    'versión sin v' => ['1.2.3', '1.2.3'],
    'una opción disfrazada' => ['--repository={"type":"vcs","url":"https://evil.example/x.git"}', null],
    'una rama' => ['dev-main', null],
    'con salto de línea' => ["1.2.3\n", null],
]);

it('la sonda baja el paquete de Hefesto en la versión del lock, con caché propia, y no deja temporales', function () {
    $proyecto = $this->raiz.'/proyecto';
    mkdir($proyecto, 0o755, true);
    file_put_contents($proyecto.'/composer.lock', (string) json_encode(['packages' => [[
        'name' => 'hefesto/laravel-shared',
        'version' => 'v0.1.0',
        'source' => ['type' => 'git', 'url' => 'https://evil.example/x.git', 'reference' => 'abc'],
    ]]]));

    // Un Composer espía: anota sus argumentos y su caché, CREA los dos
    // directorios (como haría Composer) y falla, así la instalación ni se
    // intenta. Si la sonda no los borrara, el test lo vería.
    $registro = $this->raiz.'/argv.txt';
    $cache = $this->raiz.'/cache.txt';
    $espia = composerDeMentira(
        'printf "%s\n" "$@" > '.escapeshellarg($registro).'; printf "%s" "$COMPOSER_CACHE_DIR" > '.escapeshellarg($cache).'; '
        .'mkdir -p "$COMPOSER_CACHE_DIR"; for a in "$@"; do case "$a" in */scaffold-sonda-*) mkdir -p "$a";; esac; done; exit 1',
        $this->raiz.'/composer-espia',
    );

    $resultado = instaloElProyectoGenerado($proyecto, $espia);
    $argumentos = explode("\n", rtrim((string) file_get_contents($registro), "\n"));
    $dirCache = (string) file_get_contents($cache);
    $dirSonda = $argumentos[count($argumentos) - 2];

    expect($resultado['estado'])->toBe('omitido')
        ->and($argumentos[0])->toBe('create-project')
        ->and($argumentos)->toContain('--repository={"type":"vcs","url":"https://github.com/Hefesto-spa/hefesto-laravel-shared.git"}')
        ->and(implode("\n", $argumentos))->not->toContain('evil.example')
        ->and($argumentos)->toContain('--')
        ->and($argumentos)->toContain('--no-install')
        ->and($argumentos)->toContain('--no-scripts')
        ->and($argumentos)->toContain('--no-plugins')
        ->and($argumentos)->toContain('--prefer-dist')
        ->and($argumentos)->toContain('--no-interaction')
        ->and($argumentos[count($argumentos) - 3])->toBe('hefesto/laravel-shared')
        ->and($argumentos[count($argumentos) - 1])->toBe('v0.1.0')
        ->and($dirSonda)->toStartWith(sys_get_temp_dir().'/scaffold-sonda-')
        ->and($dirCache)->toBe($dirSonda.'-cache')
        ->and(is_dir($dirSonda))->toBeFalse('la sonda dejó su directorio temporal')
        ->and(is_dir($dirCache))->toBeFalse('la sonda dejó su caché temporal');
});
```

Y en el test existente `un entorno que no puede bajar los paquetes privados omite la instalación…`
(`ElProyectoGeneradoArrancaTest.php:132-161`) la sonda pasa a ser `create-project`: en `$sinToken` la rama
`show)` se renombra a `create-project)` (mismo cuerpo), y en `$roto` la rama `show)` se renombra a
`create-project)` (mismo cuerpo). Nada más cambia en ese test.

Rojo: `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 --rojo "php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --filter='omite, no falla|sin credenciales|sale del lock|no deja temporales' --compact"`
→ distinto de 0. Por qué falla cada uno hoy: el primero da `fallo` (la sonda `show` pasa y `install` cae); el de
plazo da `omitido` con el motivo «sin token o sin red» (la sonda vieja llama a `show`, ignora el tercer argumento y
no espera), que no contiene «sin respuesta»; el de credenciales da `omitido` (su Composer de mentira no responde
a `show` con el nombre del paquete, así que la sonda vieja no pasa) en vez de `fallo`; los dos últimos llaman a
`versionDelPaquetePrivadoEnElLock` o esperan `create-project`, que no existen.

**Código** (`tests/Generador/Nucleo/ayudas.php`):

1. Nueva helper, con su guarda, antes de `puedeInstalarLosPaquetesPrivados`. **El repositorio no se lee del lock**:
   la sonda va siempre a `https://github.com/Hefesto-spa/hefesto-laravel-shared.git`, así que ningún lock decide el
   host. Del lock solo se toma la versión, y solo si es una versión numérica (nunca algo que empiece con `-`, que
   Composer leería como opción):

```php
if (! function_exists('versionDelPaquetePrivadoEnElLock')) {
    /**
     * La versión de hefesto/laravel-shared que fija el lock del proyecto, o
     * null (sin lock, sin el paquete o con algo que no es una versión
     * numérica: la sonda baja entonces la última).
     */
    function versionDelPaquetePrivadoEnElLock(string $destino): ?string
    {
        $lock = is_file($destino.'/composer.lock')
            ? json_decode((string) file_get_contents($destino.'/composer.lock'), true)
            : null;
        $paquetes = is_array($lock) && is_array($lock['packages'] ?? null) ? $lock['packages'] : [];
        foreach ($paquetes as $paquete) {
            if (! is_array($paquete) || ($paquete['name'] ?? null) !== 'hefesto/laravel-shared') {
                continue;
            }
            $version = $paquete['version'] ?? null;

            return is_string($version) && preg_match('/^v?\d+(\.\d+){0,3}\z/', $version) === 1 ? $version : null;
        }

        return null;
    }
}
```

2. `puedeInstalarLosPaquetesPrivados(string $destino, string $composer = 'composer', int $plazo = 300)`: en vez de
   `show --available`, **baja** el paquete por el mismo camino que la instalación, con caché propia y vacía, a un
   temporal que borra siempre, y una sonda colgada cuenta como «no puede»:

```php
    function puedeInstalarLosPaquetesPrivados(string $destino, string $composer = 'composer', int $plazo = 300): array
    {
        $version = versionDelPaquetePrivadoEnElLock($destino);
        $dir = sys_get_temp_dir().'/scaffold-sonda-'.bin2hex(random_bytes(4));
        $argv = [
            $composer, 'create-project', '--no-interaction', '--no-install', '--no-scripts', '--no-plugins', '--prefer-dist',
            '--repository={"type":"vcs","url":"https://github.com/Hefesto-spa/hefesto-laravel-shared.git"}',
            '--', 'hefesto/laravel-shared', $dir,
        ];
        if ($version !== null) {
            $argv[] = $version;
        }
        // Caché propia y vacía: con la caché del sistema, un dist bajado antes
        // pasaría la sonda sin token, aunque a otro paquete privado le faltara.
        $sonda = new Process($argv, $destino, ['COMPOSER_CACHE_DIR' => $dir.'-cache'], null, $plazo);
        $agotada = false;
        try {
            $sonda->run();
        } catch (ProcessTimedOutException) {
            $agotada = true;
        } finally {
            (new Filesystem)->remove([$dir, $dir.'-cache']);
        }

        return [
            'ok' => ! $agotada && $sonda->isSuccessful(),
            'salida' => $agotada
                ? "sonda sin respuesta en {$plazo} s"
                : $sonda->getOutput().$sonda->getErrorOutput(),
        ];
    }
```

   Actualizar el docblock de la función: la sonda baja el dist de `hefesto/laravel-shared` (la versión del lock) con
   el token del entorno y una caché vacía; `show --available` solo leía metadatos y pasaba con las credenciales de git
   aunque la descarga diera 404. Límite conocido, también en el docblock: la sonda prueba solo `hefesto/laravel-shared`;
   si el token no alcanzara a otro paquete privado, la instalación podría servirlo desde la caché del sistema. Agregar al bloque de `use` de `ayudas.php`
   `use Symfony\Component\Filesystem\Filesystem;` y `use Symfony\Component\Process\Exception\ProcessTimedOutException;`
   (`use` compuestos: la convención de `ConvencionesDeLaSuiteDelGeneradorTest.php` los permite). En el docblock de `composerDeMentira`
   (`ayudas.php:206`), el ejemplo de subcomando `show` pasa a `create-project`.

3. `instaloElProyectoGenerado(string $destino, string $composer = 'composer', int $plazo = 300)`: pasa `$plazo` a la
   sonda (la instalación conserva su plazo de 900 s), y en el `return` final
   `'salida' => $instalacion->isSuccessful() ? $salida : resumenSinCredenciales($salida)`. Así
   `ElProyectoGeneradoArrancaTest.php:94` ya imprime la salida redactada sin cambiar esa línea.

4. `resumenSinCredenciales` (`ayudas.php:128`): `array_filter(..., 'strlen')` pasa a
   `array_filter(..., static fn (string $linea): bool => $linea !== '')` (el error de PHPStan de la línea de base;
   mismo comportamiento).

5. `CHANGELOG.md`, en la entrada de esta rama (sección «## Sin publicar», subsección «### El generador entrega un
   proyecto que arranca, y ahora lo comprueba», que ya agregó el slug original), una viñeta:
   «La sonda del test de punta a punta baja de verdad un paquete privado, con caché propia: leer metadatos no prueba
   que el entorno pueda descargar. Una sonda colgada omite, y la salida de una instalación fallida llega sin
   credenciales.»

**Verificación verde**, en este orden:

- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php --compact'`
  → 0.
- Con token, los casos de punta a punta corren de verdad (la sonda real baja el paquete):
  `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --filter="el proyecto generado" --fail-on-skipped --compact'` → 0.
- El hueco cerrado, en el Xeon real: sin token de Composer (y con las credenciales de git del sistema, que leen los
  metadatos) el caso de instalación se **omite** con el motivo, no falla. `COLUMNS=400` porque Pest recorta el motivo
  al ancho de la terminal (medido por el arquitecto: sin él, la frase no aparece; con él, sí):
  `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 'c="$(mktemp -d)"; env -u COMPOSER_AUTH COLUMNS=400 COMPOSER_CACHE_DIR="$c" php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --filter="arranca y su suite corre" > "$c.out" 2>&1; s=$?; cat "$c.out"; grep -q "no puede bajar los paquetes privados" "$c.out" && grep -q "1 skipped" "$c.out" && [ "$s" -eq 0 ]; r=$?; rm -rf "$c" "$c.out"; exit "$r"'` → 0.
- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 './vendor/bin/phpstan analyse --memory-limit=1G --no-progress --level=8 tests/Generador/Nucleo/ayudas.php'` → 0.
- `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 3 './vendor/bin/pint --test tests/Generador/Nucleo/ayudas.php tests/Generador/ElProyectoGeneradoArrancaTest.php'` → 0.

Si PHPStan pide ajustes de tipos en el código de arriba, se ajustan los tipos sin cambiar el comportamiento ni los
tests, y sin `@phpstan-ignore`, `assert()` ni casts para callarlo.

Commit: `git -C <wt> commit --only -m "La sonda baja de verdad un paquete privado, con caché propia, y el fallo llega sin credenciales" -- tests/Generador/Nucleo/ayudas.php tests/Generador/ElProyectoGeneradoArrancaTest.php CHANGELOG.md`.

### Especificación de la tarea final — Escáneres, push y suite completa en GitHub

En este orden (el push del paso 4 va sin `verificar.sh`):

1. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 final './vendor/bin/pint --test'` → 0.
2. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 final 'red-team-fuzzer .'` → 0.
3. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 final 'universal-pattern-detector --with-semgrep .'` → 0.
3b. Los archivos de helpers con lógica, explícitos (medido por el arquitecto: con un archivo explícito el detector dice
   «1 archivos analizados»; el grep exige que haya analizado algo):
   `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 final 'o=$(universal-pattern-detector --with-semgrep tests/Generador/Nucleo/ayudas.php tests/Generador/ElProyectoGeneradoArrancaTest.php 2>&1); r=$?; printf "%s\n" "$o"; [ "$r" -eq 0 ] && printf "%s\n" "$o" | grep -qE "[1-9][0-9]* archivos analizados"'` → 0.
4. Push normal: `git -C <wt> push origin fix/esqueleto-construible` (sin `--force`, sin `--no-verify`). Si el hook
   pre-push falla, para y repórtalo.
5. `env -C /home/cesar/ai-worktrees/scaffold-esqueleto-v1 bash $S/verificar.sh esqueleto-construible-r3 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'` → 0 (todos los checks del HEAD publicado en verde,
   `CI listo` incluido). Si sale 1, abrir el log del job rojo (`gh run view <id> --log-failed`), anotar la causa en
   `reporte.md` y parar; no reintentar a ciegas. Si sale 124, volver a correrlo una vez.

La suite completa (Pest, PHPStan nivel 8, Playwright) **no** se corre en local: la cubre el paso 5.

### Crítica del plan (registro)

- Ronda 1 (opus, 9 objeciones): aceptadas todas. Caché propia en la sonda y verificación del hueco sin token;
  `--fail-on-skipped`; tests de la versión/fuente del lock; docblock sin «develop»; `composer --version` con grep;
  2.8.9 como verde con texto; `diff --name-only` de develop antes del merge; `env -C` en todos los `verificar.sh`;
  Pint en la Tarea 2.
- Ronda 2 (opus, 8 objeciones): aceptadas todas. La URL de la sonda ya no se lee del lock (fija a Hefesto-spa) y la
  versión solo si es numérica, con `--` antes de los posicionales; sonda colgada → omitido (plazo inyectable);
  test de caché propia y temporales borrados; PHPStan solo sobre `ayudas.php` con línea de base (`:128`);
  `composer audit --locked`; verificación del hueco sin basura y exigiendo `1 skipped`; la versión de Composer va
  en el mensaje del candado (decisión: con Composer < 2.11 el candado falla, no se omite).
- Ronda 3 (opus, 9 objeciones): aceptadas 1-7 y 9. Rojo de la Tarea 1 que imprime y distingue; invocaciones
  completas con comillas resueltas; el espía crea los temporales; filtro «sale del lock»; `COLUMNS=400` (medido);
  versión solo de stdout; árbol limpio tras `composer install`; límite conocido de la sonda documentado. La 8 era
  inexacta (con archivos explícitos el detector analiza «1 archivos», medido), pero se agrega el grep del conteo.
- Ronda 4 (opus, 6 objeciones): aceptadas todas (push del constructor sin contradicción, `git add` antes del
  `--numstat`, `\z` en la regex de versión, opciones de seguridad en el espía, causa correcta del rojo de plazo,
  temporal propio para la comparación 2.8.9/2.11.4).
- Ronda 5 (opus): SIN_OBJECIONES; sus tres observaciones (docblock de `composerDeMentira`, `exec sleep`, push antes
  de `ci-github.sh`) quedan incorporadas en este r3.

### Fuera de alcance

Se refiere solo a los cambios del r3; los archivos de `generador/`, `presets/` y `tools/` del diff vienen del slug
original y están en alcance (ver «Alcance del diff revisado»).


- Los avisos de `laravel/mcp` (dependencia de desarrollo): el CI audita con `--no-dev`.
- Subir paquetes (`composer update <paquete>`): el lock solo cambia en hash y plataforma.
- Por qué 2.8.9 y 2.11.4 calculan distinto el `content-hash`: se declara la versión, no se reimplementa el cálculo.
- `.github/workflows/ci.yml`, el generador (`generador/**`, `presets/**`, `tools/**`): no se tocan.
- Merge del PR, tag y release (los hace el coordinador tras la revisión).


PLAN_LISTO
