# Crítica del plan `fapi-ci-sin-xeon-r3`

El plan está desfasado respecto del repositorio. El código de la Tarea 1 está bien; lo que falla es la fotografía del repositorio sobre la que se escribió. Si el implementador lo ejecuta tal cual, la entrega falla o termina en `bloqueo.md`.

## Estado real (reflog del worktree)

Según `…/.git/worktrees/ferias-api-graneros-ci-sin-xeon/logs/HEAD:8-10`:

- `dacc30b` es el merge de `323bcfc`.
- `f832cf0` es la Tarea 1 ya commiteada, con el mismo mensaje literal del plan.
- Después se pasó de `ci/sin-xeon` a `bugfix/claude-ci-sin-xeon-20261210`, y HEAD es `610c2ae`: un merge de develop que ya incluye #148 (`48c1059`, la subida de dependencias por los CVE).

Además:

- `desplegar.yml:203-205` ya contiene `runs-on`, el comentario y `environment: produccion`.
- `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` ya existe.
- `verificacion.txt:1-43` registra el rojo (exit 3) y los verdes de la Tarea 1 y de los pasos 1 a 4 de la final.
- `verificacion.txt:44-51` registra `ci-github.sh` sobre `f832cf0` con exit 1: **«Pint + Pest» en failure**.

## Objeciones

1. **La cabecera y el diagnóstico no describen el repositorio actual.**
   - Las líneas 4-6 dicen rama `ci/sin-xeon`, HEAD `dacc30b` y `origin/develop` = `323bcfc`.
   - La realidad es rama `bugfix/claude-ci-sin-xeon-20261210`, HEAD `610c2ae` y develop ≥ `48c1059`.
   - **Corrección:** reescribir la cabecera con rama, HEAD y base reales. Declarar que la Tarea 1 está hecha en `f832cf0`, citar su evidencia (`verificacion.txt:1-14`) y re-sellar. Si se sella en HEAD sin fijar la base, el revisor no ve nada. La base de revisión tiene que ser `dacc30b`, o la que corresponda, de forma explícita.

2. **La Tarea 1, ejecutada de nuevo, termina en `bloqueo.md`.**
   - El paso 3 exige que el par `runs-on` / `timeout-minutes: 15` aparezca consecutivo exactamente una vez. Hoy no aparece: entre ambos está el comentario y `environment` (`desplegar.yml:203-206`).
   - **Corrección:** marcar la Tarea 1 como cerrada («no ejecutar; evidencia en `verificacion.txt:1-14`, commit `f832cf0`») o quitarla del plan.

3. **El paso 2 de la Tarea final falla de forma determinista en `610c2ae`.**
   - `git diff --name-only dacc30b HEAD` ahora incluye los archivos de #148 (`composer.json`/`composer.lock` y otros).
   - `test -z "$(git rev-list --merges dacc30b..HEAD)"` falla porque `610c2ae` es un merge.
   - Ese literal ya dio verde (`verificacion.txt:26-27`), pero si se repite tras el merge da rojo, y la compuerta toma el último resultado de cada par.
   - **Corrección:** medir el alcance de r3 sobre el commit propio: `git diff --name-only dacc30b f832cf0` y `git rev-list --merges dacc30b..f832cf0`. El merge se mide aparte:
     - `git merge-base --is-ancestor 48c1059 HEAD`;
     - `test -z "$(git diff --name-only 48c1059 HEAD -- . ':!.github' ':!tests/Unit/DespliegueExigeEnvironmentProduccionTest.php' ':!tests/Unit/CiSinXeonTest.php' …)"`, completando la lista con lo que agregó r1/r2;
     - y la declaración de que `610c2ae` es un merge limpio, comprobado con `merge-tree --write-tree`, igual que se hizo con `dacc30b`.

4. **La base de los escáneres quedó vieja.**
   - `--base 323bcfc` (líneas 82, 241-242) ahora arrastra todo #148 (dependencias de terceros, que ya pasaron por su propio PR) y mezcla hallazgos ajenos a esta rama.
   - **Corrección:** usar `--base 48c1059`, o el SHA real de `origin/develop` medido al re-sellar. Así se cubre exactamente lo que la rama agrega sobre develop, que es lo que dice perseguir «Base de revisión».

5. **El fallo del CI no tiene diagnóstico.**
   - «Pint + Pest» falló sobre `f832cf0` (`verificacion.txt:45`) y el plan no dice por qué. Se puede deducir que fue el paso «Auditoría de dependencias (composer audit)» de `ci.yml`, y que por eso se mezcló #148, pero no está medido.
   - El plan prevé que, si Pint objeta el test (su contenido es literal byte a byte y no pasa por Pint en local), corresponde una ronda nueva del arquitecto.
   - **Corrección:** abrir el log del job `149439926798` y anotar en «Diagnóstico» el paso exacto que falló, con la línea del log.
     - Si fue `composer audit`, declarar que #148 lo resuelve.
     - Si fue Pint o Pest sobre `DespliegueExigeEnvironmentProduccionTest.php`, corregir el bloque `php` del plan, que es la fuente del `diff` byte a byte, y agregar una tarea nueva con su rojo.

6. **La rama de publicación es incorrecta, y con eso `evidencia-ci.sh` no encuentra corrida.**
   - El paso 1 de «Antes de `revisar`» dice «Push de `ci/sin-xeon`», pero el HEAD actual vive en `bugfix/claude-ci-sin-xeon-20261210`.
   - `ci.yml:17-18` solo corre en `pull_request` hacia main o develop, y `evidencia-ci.sh:9-12` busca la corrida «CI» del `git rev-parse HEAD`. Si se publica `ci/sin-xeon`, o el PR sigue apuntando a ella, `610c2ae` nunca tiene una corrida y el script sale 1.
   - **Corrección:** indicar la rama literal a publicar y el PR exacto: o se actualiza la cabeza del PR existente, o se cierra ese PR y se abre otro desde `bugfix/claude-ci-sin-xeon-20261210` hacia `develop`, conforme a la nomenclatura del `CLAUDE.md` del repo.

7. **El orden de la evidencia no se garantiza.**
   - Los pasos 1 y 2 de la final y los escáneres se registraron sobre `f832cf0`. El verde de CI tiene que venir sobre `610c2ae`.
   - **Corrección:** exigir que, tras el merge, se vuelvan a correr los pasos 1-4 de la final con los literales corregidos (objeciones 3 y 4), antes de `ci-github.sh` y `evidencia-ci.sh`. Así toda la evidencia corresponde al mismo HEAD.

8. **Las secciones «Crítica opus ronda 1-4» citan un estado que ya no existe** (por ejemplo, «líneas de `dacc30b` (203/204)»). Un implementador que sigue el plan al pie de la letra puede tomarlas como vigentes.
   - **Corrección:** agregar una nota de r3 «estado al re-sellar» con el reflog citado arriba, y dejar las rondas anteriores marcadas como históricas.

## Sin objeción de fondo

- El test es coherente con `desplegar.yml`: el único job con `self-hosted`/`despliegue`/`RUTA_DESPLIEGUE` es `desplegar`.
- PHPStan excluye `tests/**` (`phpstan.neon:25-27`), así que la firma `array $job` sin tipo de valor no rompe el nivel 8.
- El riesgo de que no exista `required_reviewers` está declarado: hoy no hay compuerta de aprobación, y el reporte tiene que decírselo a César.

CRITICA: OBJECIONES
