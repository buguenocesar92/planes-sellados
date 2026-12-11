# Plan r3: cerrar la Tarea 3 de `fa-rollback-limpieza-r2` (control contradictorio) y la verificación final

## Ronda r3
El plan sellado `fa-rollback-limpieza-r2` se detuvo en `bloqueo.md` en la Tarea 3, paso 3(a): su control
`! grep -qE "schedule:|cron:" .github/workflows/limpieza-ghcr.yml` choca con la cabecera que el paso 3(b) del mismo plan
manda escribir literalmente («… No tiene cron: borrar imágenes sin que nadie lo pida no está autorizado.»). Error del
plan, no del constructor. Esta ronda solo reemplaza ese control por uno que mira claves YAML y termina lo que faltaba.

Base de revisión: 0cf0fae379f6e08d215c4f956ca6eb3273be2fac

## Datos de cliente: no

## Paso del arquitecto (no del constructor), tras sellar y antes de construir
`sellar` guarda `HEAD` (`aceac0f`) como base. r2 se cortó antes de `revisar`, así que la revisión de r3 debe cubrir
también las Tareas 1-2 de r2: el arquitecto escribe `0cf0fae379f6e08d215c4f956ca6eb3273be2fac` en
`~/.local/state/minimax-arquitecto/fa-rollback-a22981ceed85/fa-rollback-limpieza-r3/base.txt` y comprueba con `cat`
que son 40 caracteres hexadecimales.

## Objetivo
Commitear la Tarea 3 de r2 (ya aplicada en el árbol, sin commitear) y correr la verificación final completa.

## Diagnóstico
- Estado medido por el arquitecto en `/home/cesar/ai-worktrees/fa-rollback` (rama `bugfix/claude-vuelta-atras-limpieza-20261206`):
  - Commits de r2: `365fd0b` (Tarea 1, `desplegar.yml` + `VueltaAtrasPullMissingTest.php`) y `aceac0f` (Tarea 2,
    `limpieza-ghcr.yml` + `LimpiezaGhcrTest.php`), con su evidencia en
    `.superpowers/minimax/fa-rollback-limpieza-r2/verificacion.txt`.
  - Sin commitear (`git status --short`): ` M .github/workflows/limpieza-ghcr.yml` y ` M tests/Unit/LimpiezaGhcrTest.php`.
    Son los pasos 1 y 3 (a), (b), (c) de la Tarea 3 de r2: el arquitecto revisó el diff de `limpieza-ghcr.yml`
    (cabecera de 3 líneas, sin `schedule`/`cron`, `SIMULAR` con `format(...)`) y coincide con el plan r2.
    El rojo («2 failed, 5 passed») y el verde (7 passed) de esa tarea ya están en el `verificacion.txt` de r2
    (`.superpowers/minimax/fa-rollback-limpieza-r2/verificacion.txt`, bloques `tarea=3 rojo=1` y `tarea=3 rojo=0`).
    No se copia ese archivo a r3 (`comprobar-entrega.sh` rechaza evidencia duplicada).
- `grep -nE "schedule:|cron:" .github/workflows/limpieza-ghcr.yml` encuentra solo la línea 6, que es un comentario
  (`# etiquetadas y borra el resto. No tiene cron: …`). El control nuevo ignora comentarios: busca `schedule:` o
  `- cron:` como clave YAML (solo espacios antes).

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No: es el cierre de una tarea ya diseñada; solo se corrige un control de verificación.

## Entorno
- Directorio: `/home/cesar/ai-worktrees/fa-rollback`. Sin `.env` (el harness lo niega; no crearlo). Sin Docker. No
  borrar nada en `/tmp`. PHP: `/tmp/pest-privado-develop-verde/bin/php` (rutas absolutas en `verificar.sh`).
- No tocar el contenido de `limpieza-ghcr.yml` ni de `LimpiezaGhcrTest.php`: ya están como manda r2. Si algún paso
  pide cambiarlos (salvo `pint` del paso 3), `bloqueo.md` y detenerse.
- Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`,
  en español, sin atribución a IA, nunca `--no-verify`. Los dos archivos ya están rastreados.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-rollback-limpieza-r3 <1|final> '<comando>'`.
  `verificacion.txt` es de solo anexar.

## Tarea 1: cerrar la Tarea 3 de r2

### Pasos
0. Punto de partida (antes de todo; si sale distinto de 0, `bloqueo.md` y detenerse):
   `verificar.sh fa-rollback-limpieza-r3 1 'bash -c "test \"\$(git rev-parse HEAD)\" = \"\$(git rev-parse aceac0f)\" && test \"\$(git status --short | sort)\" = \"\$(printf \" M .github/workflows/limpieza-ghcr.yml\n M tests/Unit/LimpiezaGhcrTest.php\")\""'` (salida 0).
1. Primero, rojo del control contra la base (que sí tenía `  schedule:` y `    - cron:`), para probar que la regla detecta:
   `verificar.sh fa-rollback-limpieza-r3 1 --rojo 'bash -c "! git show 0cf0fae379f6e08d215c4f956ca6eb3273be2fac:.github/workflows/limpieza-ghcr.yml | grep -qE \"^[[:space:]]*(schedule|- cron):\""'`
   Tiene que salir `exit=1`. Si sale 0, `bloqueo.md`.
   Ese rojo queda sin pareja a propósito: `comprobar-entrega.sh:124-125` descarta los bloques `rojo=1` y solo empareja
   los `rojo=0`; el verde del control es el comando siguiente, sobre el árbol.
   Después, el control corregido de r2 3(a) (claves YAML, no comentarios):
   `verificar.sh fa-rollback-limpieza-r3 1 'bash -c "grep -c \"^on:\$\" .github/workflows/limpieza-ghcr.yml | grep -qx 1 && ! grep -qE \"^[[:space:]]*(schedule|- cron):\" .github/workflows/limpieza-ghcr.yml"'` (salida 0).
   Y que la cabecera quedó como manda r2 3(b), con «nunca se borra ninguna» una sola vez:
   `verificar.sh fa-rollback-limpieza-r3 1 'bash -c "grep -c \"nunca se borra ninguna\" .github/workflows/limpieza-ghcr.yml | grep -qx 1"'` (salida 0).
2. Verde: `verificar.sh fa-rollback-limpieza-r3 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php'` (7 en verde).
   2b. No regresión: `verificar.sh fa-rollback-limpieza-r3 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/LimpiezaGhcrTest.php'`
   tiene que salir 0 antes del commit.
3. Formato antes del commit: `verificar.sh fa-rollback-limpieza-r3 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint --test tests/Unit/LimpiezaGhcrTest.php'` (salida 0; si no, correr `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint tests/Unit/LimpiezaGhcrTest.php`, re-correr el verde de la tarea y repetir este paso).
   Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "fix(ghcr): la limpieza solo corre a mano y por omisión simula, sin cron" -- .github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php`.
   Después: `verificar.sh fa-rollback-limpieza-r3 1 'grep -q "use Tests.Support.ExpresionDeActions;" tests/Unit/LimpiezaGhcrTest.php'` (salida 0).
   Y: `verificar.sh fa-rollback-limpieza-r3 1 'bash -c "git show HEAD:tests/Unit/LimpiezaGhcrTest.php | diff - tests/Unit/LimpiezaGhcrTest.php"'` (salida 0;
   solo detecta que el hook de Pint haya dejado el archivo en disco distinto de lo commiteado). Si sale ≠0: `bloqueo.md` con
   la salida y detenerse; no hacer `--amend` ni tocar los archivos.
   Alcance del commit: `verificar.sh fa-rollback-limpieza-r3 1 'bash -c "test \"\$(git diff --name-only aceac0f HEAD | sort | tr \"\n\" \" \")\" = \".github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php \""'` (salida 0).
   Si sale ≠0: `bloqueo.md` con la salida y detenerse; no hacer `--amend` ni tocar los archivos.
   Árbol limpio tras el commit: `verificar.sh fa-rollback-limpieza-r3 1 'bash -c "test -z \"\$(git status --short --untracked-files=all)\""'` (salida 0; `.superpowers/` y `vendor/` están ignorados).


### Tests de aceptación
Los de r2, ya escritos en `tests/Unit/LimpiezaGhcrTest.php`: los dos tests de `/home/cesar/ai-worktrees/fa-rollback/.superpowers/minimax/fa-rollback-limpieza-r2/plan.md:537-569` y el `use` de
`/home/cesar/ai-worktrees/fa-rollback/.superpowers/minimax/fa-rollback-limpieza-r2/plan.md:497-499`. No se agregan tests. El revisor compara el archivo con esos bloques.

## Verificación final
1. Suite de workflows completa (todos los archivos tocados y los que los vigilan):
   `verificar.sh fa-rollback-limpieza-r3 final 'bash -c "/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; no necesita base de datos ni `.env`; los 2 casos excluidos van al CI).
   Conteo exacto: `verificar.sh fa-rollback-limpieza-r3 final 'bash -c "bash .superpowers/minimax/fa-rollback-limpieza-r3/contar.sh 99 tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/LimpiezaGhcrTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; 99 = 88 medidos + 4 de `VueltaAtrasPullMissingTest` + 7 de `LimpiezaGhcrTest`). Si da otro número,
   `bloqueo.md` con la salida; no se ajusta el número.
   Nombres globales sin duplicar en `tests/` (cada función/constante de los dos tests nuevos aparece una sola vez):
   `verificar.sh fa-rollback-limpieza-r3 final 'bash -c "test \$(grep -rhoE \"^function (vueltaAtrasPm|limpiezaGhcr)[A-Za-z]*|^const VUELTA_PM_[A-Z_]+\" tests/ | sort | uniq -d | wc -l) -eq 0"'` (salida 0).
2. Alcance exacto:
   `verificar.sh fa-rollback-limpieza-r3 final 'bash -c "diff <(git diff --name-only 0cf0fae379f6e08d215c4f956ca6eb3273be2fac...HEAD | sort) <(printf \"%s\n\" .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php tests/Unit/VueltaAtrasPullMissingTest.php | sort)"'`.
   Sale 0 solo si aparecen exactamente esos cuatro archivos.
3. `verificar.sh fa-rollback-limpieza-r3 final 'red-team-fuzzer --base 0cf0fae379f6e08d215c4f956ca6eb3273be2fac .'`
   - Salida 1 o 2: `bloqueo.md` con la salida real y detenerse; en esta ronda no se cambia código.
4. (`--base` existe: medido por el arquitecto, `universal-pattern-detector --help` muestra «usage: universal-pattern-detector [-h] [--base BASE] …» y «--base BASE  ref git contra la que se calcula el diff»; lo mismo `red-team-fuzzer --help`.)
   `verificar.sh fa-rollback-limpieza-r3 final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base 0cf0fae379f6e08d215c4f956ca6eb3273be2fac .'`
   - Salida 1 o 2: `bloqueo.md` con la salida real y detenerse; en esta ronda no se cambia código.
5. Ningún test local prueba que `--pull missing` gane sobre `pull_policy: always`: los tests usan un `docker` falso.
   Queda sin probar hasta la primera vuelta atrás real o una prueba con un daemon de verdad. `reporte.md` lo dice
   explícitamente y dice también que el fallo original **no se reprodujo** con un daemon real (el test 3 lo supone).
   `reporte.md` incluye literal: «si la copia local se podó y el registro tampoco la tiene, Compose intenta construir
   la imagen en el servidor (`build:` de `docker-compose.yml:9,63`). Añadir `--no-build` a la vuelta atrás queda como
   mejora aparte».
6. PHPStan nivel 8 y las suites completas (Pest/Playwright/E2E) van al CI de GitHub sobre el commit publicado
   (`ci-github.sh`); no se corren en local. Los dos workflows no se pueden ejecutar de verdad sin Docker/GitHub: la
   prueba real de `--pull missing` y de `gh api users/<dueño>` queda a cargo del CI y de la primera ejecución a mano.
7. `.superpowers/minimax/fa-rollback-limpieza-r3/reporte.md` con las salidas tal cual (no versionar `.superpowers`). Además de
   lo del punto 5, una sección «Prerrequisitos para César» con:
   - Compose v2 con `up --pull` en el servidor.
   - La imagen `ghcr.io/graneros-municipalidad/ferias-api-graneros:<SHA en pie>` debe existir tras el cambio de dueño
     (o hacer un `docker tag`).
   - Para borrar con `/orgs/…`, el repo debe tener rol **Admin** sobre el paquete en «Manage Actions access» de GHCR (o
     definir `GHCR_LIMPIEZA_TOKEN`); si no, la primera ejecución con `simular=false` deja avisos «No se pudo borrar…»
     y el job queda verde sin borrar nada.
   Una sección «Evidencia heredada de r2» con la salida, pegada tal cual, de estos tres comandos (se corren fuera de
   `verificar.sh`; no se copia el archivo):
   - `grep -n "### VERIFICAR inicio tarea=[123] rojo=1" /home/cesar/ai-worktrees/fa-rollback/.superpowers/minimax/fa-rollback-limpieza-r2/verificacion.txt`
   - `grep -nE "### VERIFICAR inicio tarea=[123] rojo=0 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/(VueltaAtrasPullMissingTest|LimpiezaGhcrTest)\.php$" /home/cesar/ai-worktrees/fa-rollback/.superpowers/minimax/fa-rollback-limpieza-r2/verificacion.txt`
   - `grep -n "Tests:" /home/cesar/ai-worktrees/fa-rollback/.superpowers/minimax/fa-rollback-limpieza-r2/verificacion.txt`
   Y la frase literal: «El bloque `tarea=3 rojo=0` de `verificacion.txt:565-566` (exit=1) es el control contradictorio
   de r2; lo sustituye el control de claves YAML de la Tarea 1 de r3.»
   Y estas tres frases, literales:
   - «`volver_atras()` anuncia "El sitio volvió…" aunque el `up` falle (`set +e`, `desplegar.yml:353`, aviso en `:379`); que revise el código de salida queda como mejora aparte.»
   - «Los paquetes del dueño anterior (`ghcr.io/muni-graneros/…`) quedan fuera de la limpieza: solo actúa sobre `ghcr.io/<dueño actual>/<repo>`.»
   - «`SIMULAR` usa `format('{0}', inputs.simular) == 'false'` porque en Actions `null == false` es verdadero: sin eso, un input ausente borraría.»


## Fuera de alcance
- Todo lo que el plan r2 declara fuera de alcance (`docker tag`, `--no-build`, `pull_policy`, `KEEP`, permisos).
- Cambiar la cabecera de `limpieza-ghcr.yml` o el control por otra vía distinta de la de esta ronda.
- La línea en blanco doble que deja el bloque de la Tarea 2 (solo presentación; ningún test la mira).

## Crítica del plan
- Riesgo: que el árbol sin commitear no sea exactamente lo de r2. Mitigación: el arquitecto revisó el diff; el paso 1
  lo controla por contenido; el verde (7) y la no regresión corren antes del commit; la revisión mira el diff completo.
- El control nuevo `^[[:space:]]*(schedule|- cron):` ignora comentarios porque estos empiezan con `#`.
- Las verificaciones de las Tareas 1-2 viven en el `verificacion.txt` de r2 (dos bloques fallidos de la Tarea 1 se
  repitieron en verde tras el commit). La verificación final de r3 vuelve a correr la suite completa (99) sobre la cabeza.

- Primer sellado de r3 (opus): base de revisión 0cf0fae (paso del arquitecto), punto de partida controlado, frases
  de `reporte.md` heredadas de r2, tests de aceptación citados por ruta, `fix(ghcr)` y control de alcance del commit.

- Segundo sellado de r3 (opus): línea del aviso corregida a `:379`, escáneres con salida ≠0 → `bloqueo.md`, rojo del
  control YAML contra la base.

- Tercer sellado de r3 (opus): `--base` del detector medido (falso positivo, se cita la evidencia), sección «Evidencia
  heredada de r2» en `reporte.md`, `bloqueo.md` si fallan los controles posteriores al commit.

- Cuarto sellado de r3 (opus): comandos exactos para la evidencia heredada de r2; el rojo sin pareja es válido (medido en
  `comprobar-entrega.sh`, falso positivo documentado).

PLAN_LISTO
