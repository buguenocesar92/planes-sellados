# Plan r2: asistente-minimizacion — rama al día con develop y evidencia limpia (AN-01)

Repo `Hefesto-spa/hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-asistente` · rama
`feature/asistente-minimizacion`. Zona sensible (datos personales hacia un servicio externo): construye Sonnet,
revisa Opus, la PR queda abierta sin merge hasta la confirmación de otra casa.

## Datos de cliente: no

Sin datos de clientes ni personas: los tests usan RUT, correos y teléfonos sintéticos.

## Diagnóstico

Medido hoy (2026-12-10):

- `git -C <wt> log --oneline origin/develop..HEAD` → 4 commits; el código está en `0acabe7 feat(asistente): rechaza
  RUT, correo y teléfono antes de llamar afuera` (14 archivos: `app/Asistente/DatosPersonalesEnLaPregunta.php`,
  `app/Rules/SinDatosPersonales.php`, `app/Asistente/ResponderPregunta.php`, `app/Asistente/Chat/ResponderEnElChat.php`,
  `app/Http/Requests/Asistente/{ConsultaFaqRequest,PreguntaDelChatRequest}.php`,
  `app/Support/ApiPublica/ErrorDeLaApiPublica.php`, `app/Asistente/RespuestasFijas.php`,
  `app/Asistente/Evaluacion/Evaluador.php`, `docs/API-PUBLICA.md`, `CHANGELOG.md` y tres tests).
- `git rev-list --left-right --count origin/develop...HEAD` → `173 4`: la rama está 173 commits detrás de develop.
- `git merge-tree --write-tree --name-only origin/develop HEAD` → un solo conflicto: `CHANGELOG.md` (las dos ramas
  agregan una entrada bajo `## Sin publicar`). `docs/API-PUBLICA.md` se fusiona solo.
- `git diff --stat HEAD origin/develop -- composer.lock` → 707 líneas: develop subió dependencias (Filament 5.12.2 de
  seguridad, entre otras). El `vendor/` del worktree está en la versión vieja.
- Ronda anterior (`asistente-minimizacion`, revisión 2 = CAMBIOS, solo compuertas mecánicas):
  1. «Verificación interrumpida (tarea final): …pest.sh tests/Feature/Asistente tests/Feature/ApiPublica tests/Feature/Sitio»
  2. «Verificación interrumpida (tarea final): …phpstan analyse --memory-limit=2G»
  Causa: las dos verificaciones finales se lanzaron **en paralelo** y sus marcas quedaron intercaladas en
  `verificacion.txt` (líneas 1550-1551: dos `inicio` seguidos). Las corridas en sí terminaron en verde (380 tests,
  PHPStan `[OK] No errors`), pero la evidencia de ese slug ya no es legible y es de solo anexar. Se resuelve con este
  slug nuevo, evidencia desde cero y **una verificación a la vez**. La revisión 1 no dejó objeciones de fondo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: esta ronda solo integra develop y rehace la evidencia; no agrega diseño.

## Docker permitido

Solo el `docker exec` que hace `~/.local/state/portal-asistente/pest.sh` contra `hefesto-portal-app-mariadb` para
crear la base de test del carril y leer su usuario. Nunca `docker` invocado directamente. La credencial nunca se imprime.

## Reglas para el constructor

- No uses `cd` (un hook lo bloquea): `git -C <wt>` y `env -C <wt> bash $S/verificar.sh …`.
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Una verificación a la vez.** Nunca dos `verificar.sh` en paralelo, nunca en segundo plano, nunca envueltos en
  `timeout`. Usa el timeout máximo de la herramienta Bash y espera aunque `carga-segura` tarde en dar cupo.
- `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`. Si queda un `inicio` sin `fin`, escribe
  `bloqueo.md` con el motivo y PARA.
- Commits en español, con el porqué, sin atribución a IA, con `git -C <wt> -c core.fsmonitor=false commit --only …`
  (o `git -C <wt> commit` sin argumentos de rutas solo para cerrar la fusión, ver Tarea 1). Nada de `--no-verify`,
  `core.hooksPath`, `SKIP_PREPUSH*`, `SKIP=` ni variables `*_OMITIR`. No subas `CARGA_MAX_*`.
- Nada de push, PR, merge a remoto, `reset --hard`, rebase ni force-push. No leas `.env`. No toques nada fuera del worktree.
- No cambies dependencias: `composer install` solo sincroniza `vendor/` con el `composer.lock` que trae develop.
- Si un test es contradictorio o algo es imposible, escribe `bloqueo.md` en la carpeta de este plan con el error literal y PARA.

## Tarea 1: integrar `origin/develop` y comprobar que la minimización sigue en pie

**Pasos**
1. `git -C <wt> fetch origin` y `git -C <wt> status --porcelain` → vacío (fuera de `.superpowers/`). Si no está vacío, PARA con `bloqueo.md`.
2. `git -C <wt> merge --no-ff --no-commit origin/develop`. Debe quedar un único conflicto, en `CHANGELOG.md`. Si hay
   cualquier otro conflicto, `git -C <wt> merge --abort` y PARA con `bloqueo.md` listándolos.
3. Resolver `CHANGELOG.md`: bajo `## Sin publicar` queda **primero** la entrada de esta rama
   («### El asistente rechaza RUT, correo y teléfono antes de llamar afuera (2026-12-01)» con sus cinco viñetas tal
   cual) y **a continuación, completas y en su orden**, todas las entradas que trae develop. Ningún marcador
   `<<<<<<<`, `=======` ni `>>>>>>>` puede quedar. No se reescribe ninguna entrada.
4. `git -C <wt> add CHANGELOG.md` y cerrar la fusión con
   `git -C <wt> -c core.fsmonitor=false commit -m "Integra develop en la rama del asistente: la minimización AN-01 se prueba sobre el código actual"`.
5. `env -C <wt> composer install --no-interaction --no-progress` (sincroniza `vendor/` con el lock de develop).

**Tests de aceptación** (ya existen en la rama desde 0acabe7; no se tocan ni se debilitan):
- `tests/Feature/Asistente/MinimizacionDeLaPreguntaTest.php` completo: detección de RUT/correo/teléfono, falsos
  positivos, 422 del chat con el mensaje fijo «Por tu privacidad, borra el RUT, correo o teléfono de la pregunta y
  vuelve a enviarla.», FAQ con el error junto al campo y **cero llamadas** al anonimizador, a Claude y a n8n
  (`Http::assertNothingSent()` y los fakes sin llamadas). Hoy deberían estar verdes; si quedan rojos tras la fusión es
  una regresión que trae develop: PARA con `bloqueo.md` (no se arreglan en esta ronda sin re-plan).
- Regresión: `tests/Feature/Asistente`, `tests/Feature/ApiPublica` (incluye `ChatTest.php`) y `tests/Feature/Sitio`.

**Verificación** (cada línea por separado, en este orden, una a la vez):
- `bash $S/verificar.sh asistente-minimizacion-r2 1 'test -z "$(git status --porcelain -- . ":!.superpowers")" && ! git grep -n -E "^(<<<<<<<|=======|>>>>>>>)( |$)" -- CHANGELOG.md && git merge-base --is-ancestor origin/develop HEAD'` → 0.
- `bash $S/verificar.sh asistente-minimizacion-r2 1 '~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente/MinimizacionDeLaPreguntaTest.php'` → 0.
- `bash $S/verificar.sh asistente-minimizacion-r2 1 '~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente tests/Feature/ApiPublica'` → 0.

**Commit**: el de la fusión del paso 4 (no hay otro).

## Tarea final

Por `bash $S/verificar.sh asistente-minimizacion-r2 final '<comando>'`, **una a la vez**, en este orden:
- `~/bin/carga-segura portal-asistente-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 (nivel del
  `phpstan.neon` del repo, que es 8; sin baseline nuevo).
- `./vendor/bin/pint --test app tests` → 0.
- `~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente tests/Feature/ApiPublica tests/Feature/Sitio` → 0.
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .` → 0.
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .` → 0.
- `test -z "$(git status --porcelain -- . ":!.superpowers")"` → 0.

La suite completa y Playwright los corre el CI del PR; los registra el arquitecto con `ci-github.sh`.

## Fuera de alcance

- Cambiar el detector, la regla, los mensajes o los tests de la ronda 1.
- Mejorar el detector de nombres y direcciones del anonimizador (otra sesión).
- Encender la feature `asistente-ia`, producción, base de licitud y revisión legal L4/L10.
- Push, PR y merge: los hace el arquitecto. El merge queda pendiente de confirmación de otra casa (zona sensible).

PLAN_LISTO
