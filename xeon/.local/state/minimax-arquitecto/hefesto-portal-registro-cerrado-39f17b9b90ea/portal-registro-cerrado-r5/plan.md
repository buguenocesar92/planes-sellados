# Plan r5: registro público cerrado por configuración — cerrar la r3 con la evidencia local posible

Repo `Hefesto-spa/hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-registro-cerrado` · rama
`feature/registro-cerrado-por-config` (PR #62 abierta). Integración: PR a `develop`, merge normal, sin borrar la rama.

## Datos de cliente: no

Sin datos de clientes ni personas: correos y nombres de prueba sintéticos.

## Diagnóstico

**Por qué hay r5 (10-dic):** el constructor de la r4 paró en la primera verificación (`bloqueo.md` de la r4): el test
salió bien («Tests: 6 passed (20 assertions)»), pero `grep -qE "Tests:[^0-9]*6 passed"` no casa porque Pest emite
códigos ANSI (`Tests:^[[39m    ^[[32;1m6 passed`, `phpunit.xml:5` `colors="true"`). Defecto del plan, no del código.
En r5 todo `<PEST …>` lleva `--colors=never` y la salida se limpia de ANSI antes del `grep`. El resto es la r4 sin cambios.


Medido hoy (2026-12-10):

- La r3 (`portal-registro-cerrado-r3`, sellada) quedó construida **sin commit** en el árbol: `git -C <wt> diff --stat`
  → 7 archivos (`.env.example`, `.github/workflows/ci.yml`, `app/Http/Middleware/RegistroPublicoHabilitado.php`,
  `config/legal.php`, `config/portal.php`, `e2e/bin/levantar-e2e`,
  `tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php`), 19 inserciones y 16 borrados. Es exactamente el
  alcance de la Tarea 1 de la r3.
- El constructor de la r3 paró con `bloqueo.md`: el plan exigía `<PEST tests/Feature/App/AltaTest.php>` → 0 en el
  carril local y salió 1 con «Tests: 4 failed, 18 passed». Los 4 fallos («it muestra el asistente con los planes del
  registro…», «it quien ya tiene un sistema no vuelve a darse de alta», «it paso 1: plan y pack se validan…»,
  «it las rutas del asistente no aceptan tenant_uuid…») muestran «No pudimos leer los planes en este momento»: el
  registro Postgres `registry-test` de `phpunit.xml` no existe en el carril aislado de `pest.sh`. Fallaban igual en
  0aa7290, sin el cambio. **No son regresión**; la CI del PR sí levanta el registro (job «Pint + Pest» de la PR #62
  corrió AltaTest completo, run 47680331694) y los cubre.
- La guarda que rechazó la ronda 1 («no hay interruptor de configuración ni de entorno que dé los textos por
  aprobados», `tests/Feature/App/AltaTest.php:254-259`) **pasa** con el cambio (r3: `--filter` → 0).
- El resto de la evidencia r3 está en verde (rojo → 0; acepta 6 passed; TextosLegales 24, Registro 17,
  InterruptoresDeSeguridad 16, ConfiguracionPresente 4; greps; chk.sh; Pint), pero la r3 tiene `bloqueo.md` y se
  cierra con este slug nuevo.
- La rama va 19 commits detrás de `origin/develop`: la pone al día el arquitecto al publicar, no el constructor.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una condición más en un middleware existente y una clave de configuración.

## Docker permitido

Solo el `docker exec` que hace `~/.local/state/portal-pest/pest.sh` contra `hefesto-portal-app-mariadb` (base de test
del carril y su usuario). Nunca `docker` invocado directamente. La credencial nunca se imprime.

## Reglas para el constructor

- `<wt>` = `/home/cesar/ai-worktrees/hefesto-portal-registro-cerrado` (en los comandos copiables ya está sustituido).
- No uses `cd`: `git -C <wt>` y `env -C <wt> bash $S/verificar.sh …`. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- `<PEST ARCHIVO [args]>` = `~/bin/carga-segura portal-portal-registro-cerrado-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-registro-cerrado sistema_def_regcerrado_test <ARCHIVO> --colors=never [args]`.
- **Una verificación a la vez**, nunca en segundo plano ni envuelta en `timeout`; usa el timeout máximo de Bash y espera.
- `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`.
- **No cambies código**: el árbol ya tiene lo construido en la r3. Si una verificación de abajo sale distinta de lo
  esperado, escribe `bloqueo.md` con el error literal y PARA (no corrijas nada).
- Commit en español, sin atribución a IA: `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Nada de `--no-verify`, `core.hooksPath`, `SKIP_PREPUSH*`, `SKIP=`, `*_OMITIR`; no subas `CARGA_MAX_*`. Nada de push, PR ni merge. No leas `.env`.
- Si un test es contradictorio, PARA y repórtalo.
- Escáneres de la Tarea final: si `red-team-fuzzer` o `universal-pattern-detector` salen distinto de 0, escribe
  `bloqueo.md` con los archivos y reglas del hallazgo y PARA, sea o no de las 7 rutas: el arquitecto decide (no edites código).

## Tarea 1: verificar lo construido en la r3 y commitearlo

**Pasos**
1. `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-cerrado status --porcelain -- . ":!.superpowers"` → deben aparecer exactamente las 7 rutas del Diagnóstico
   con estado ` M`. Cualquier otra ruta → `bloqueo.md` y PARA.
2. Correr la Verificación de abajo, en orden.
3. Commit (abajo).

**Tests de aceptación** (no se tocan; el archivo de aceptación es el literal de la r3, ya en el árbol):
- `tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php`: 6 tests — por omisión cerrado; «no» deja cerrado;
  cerrado con textos aprobados → 503 con «El registro de cuentas y los pedidos nuevos todavía no están abiertos.» y
  sin cuenta creada; abierto + textos aprobados → registro funciona; la variable no abre sin textos (503 «revisión
  legal»); `.env.example` con `PORTAL_REGISTRO_ABIERTO=false`. Verdes (en la r3 eran rojos antes del código).
- Regresión: `TextosLegalesTest`, `Auth/RegistroTest`, `Antibots/InterruptoresDeSeguridadTest`,
  `ConfiguracionPresenteTest` completos, y la guarda de `AltaTest` («no hay interruptor…»).
- Los otros 4 tests de `AltaTest` dependen del registro Postgres y los verifica la CI del PR (el arquitecto la registra con `ci-github.sh`).

**Verificación** (cada una con `bash $S/verificar.sh portal-registro-cerrado-r5 1 '<cmd>'`, → 0):
- `out=$(<PEST tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php> 2>&1); rc=$?; out=$(printf "%s\n" "$out" | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests:[^0-9]*6 passed" <<<"$out"`
- `<PEST tests/Feature/Legal/TextosLegalesTest.php>`
- `<PEST tests/Feature/Auth/RegistroTest.php>`
- `<PEST tests/Feature/Antibots/InterruptoresDeSeguridadTest.php>`
- `<PEST tests/Feature/ConfiguracionPresenteTest.php>`
- `out=$(<PEST tests/Feature/App/AltaTest.php --filter="no hay interruptor de configuración"> 2>&1); rc=$?; out=$(printf "%s\n" "$out" | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests:[^0-9]*1 passed" <<<"$out"`
- `out=$(<PEST tests/Feature/App/AltaTest.php> 2>&1 | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; grep -qE "Tests:.*4 failed.*18 passed" <<<"$out" && [ "$(grep -c "No pudimos leer los planes" <<<"$out")" -ge 3 ] && grep -q "alta.planes.0.codigo" <<<"$out"` (exactamente los 4 fallos ambientales del registro Postgres y 18 en verde; cualquier otro conteo → `bloqueo.md` y PARA)
- `! grep -n "env(" config/legal.php`
- `! grep -n "config/legal.php" .env.example`
- `! grep -rn "legal.registro_abierto" app config resources tests`
- `grep -q -- "-e PORTAL_REGISTRO_ABIERTO=true" e2e/bin/levantar-e2e && grep -q "PORTAL_REGISTRO_ABIERTO=true" .github/workflows/ci.yml`
- `bash .superpowers/minimax/portal-registro-cerrado-r5/chk.sh`
- `./vendor/bin/pint --test config/portal.php config/legal.php app/Http/Middleware/RegistroPublicoHabilitado.php tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php`

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-cerrado -c core.fsmonitor=false commit --only -m "El cierre del registro lee portal.registro_abierto: config/legal.php no admite env() por la guarda de AltaTest" -- .env.example .github/workflows/ci.yml app/Http/Middleware/RegistroPublicoHabilitado.php config/legal.php config/portal.php e2e/bin/levantar-e2e tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php`

## Tarea final

Por `bash $S/verificar.sh portal-registro-cerrado-r5 final '<cmd>'`, una a la vez, → 0:
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`
- `test -z "$(git status --porcelain -- . ":!.superpowers")"`

PHPStan nivel 8, la suite completa (AltaTest con registro incluido) y Playwright/E2E los corre la CI del PR #62; el
arquitecto los registra con `ci-github.sh` después del push.

## Fuera de alcance

- **Crítica de Opus del 10-dic, punto 1 (asistente de alta) — respuesta del arquitecto:** el «asistente» que nombra
  `.env.example:291-293` es el asistente IA (`routes/web.php:172`, `->middleware(['feature:asistente-ia',
  RegistroPublicoHabilitado::class])`), que **sí** queda cerrado; el comentario es correcto. El alta de plan
  (`routes/app.php:86-109`, `app.alta*`) y `maquetas.cotizar` (`routes/app.php:220-223`, crea un pedido de Estudio en
  `MaquetasController::cotizar:219-236`) no llevan el middleware hoy, ni en develop. La decisión de César (4-dic) fue
  cerrar el **registro público**: con el registro cerrado desde el primer despliegue (isla vacía) no existen cuentas de
  clientes que puedan llegar a esas rutas. Extender el cierre a cuentas ya existentes es otra decisión de producto;
  queda anotada para César en el reporte del carril y, si la toma, va en un plan propio.
- **Paso del arquitecto antes de cualquier merge que despliegue** (crítica r4, punto 4): contar las cuentas de
  cliente en producción (solo el número, sin datos personales) y llevarlo a César con la decisión pendiente del alta y
  de `maquetas.cotizar`. Mientras tanto la PR #62 queda abierta sin merge.
- Punto 2 (tests de `estudio.store`/`estudio.premium`): el middleware en esas rutas viene de develop y no lo cambia
  este carril; un test que lo ate va en el mismo plan propio.

- Cambiar el candado de datos, `TextosLegales`, el panel o los textos legales; el `.env` de producción.
- Levantar el registro Postgres en el carril local.
- Poner la rama al día con develop, push y merge: los hace el arquitecto.

PLAN_LISTO
