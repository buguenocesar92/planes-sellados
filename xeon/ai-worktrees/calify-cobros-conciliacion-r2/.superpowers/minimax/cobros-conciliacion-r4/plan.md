# Plan: cobros-conciliacion-r4 (calify-fit-api, Hefesto, zona sensible: pagos)

- **Rama y worktree:** `bugfix/claude-cobros-conciliacion-r2` en `/home/cesar/ai-worktrees/calify-cobros-conciliacion-r2`.
- **Base de la revisión:** la cabeza al sellar, `ab51aa3` (merge de `origin/develop` hecho por el arquitecto el 10-dic para dejar la rama al día: `behind_by=0`, sin conflictos). El revisor ve solo los dos commits de este plan.
- **Objetivo:** cerrar lo que dejó a medias r3: commitear la corrección de la Tarea 4 que está en el árbol sin commit y agregar la línea de `REVERSED`/`NULLIFIED` al CHANGELOG (Tarea 5). Nada más.
- **Por qué r4 y no seguir r3:** los comandos de verificación de r3 dependen de `calify-fit-api-test-git:local` y del contenedor `calify-pgtest-postgres`, que hoy no existen en el equipo (`docker image ls` y `docker ps` sin resultados el 10-dic), y r3 prohíbe levantarlos. Las suites con base de datos se verifican ahora en la CI de GitHub sobre el commit publicado (skill, «Suites en GitHub»); en local quedan comprobaciones de texto, Pint, PHPStan y los escáneres, todo con PHP del host.

## Datos de cliente: no

## Diagnóstico

Medido el 10-dic en el worktree:

1. `git status --short` muestra solo dos archivos modificados sin commit:
   - `app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php`: quita `use Illuminate\Support\HtmlString;`, `->modalContent(...)` y `->extraAttributes(['data-modal-description' => ...])`, y une los dos docblocks de `getHeaderActions` en uno (`:25-29`, con `@return array<Action|ActionGroup>`).
   - `tests/Feature/BillingOrderResourceTest.php`: agrega `use Filament\Actions\Action;` y, en la prueba «quien tiene el permiso registra una devolución hecha y la orden sale del filtro» (`:387`), cambia `->assertSee('ya se devolvió fuera del sistema')` (después de `mountAction`) por `->assertActionExists('registrarDevolucion', fn (Action $accion): bool => str_contains((string) $accion->getModalDescription(), 'ya se devolvió fuera del sistema'))` en `:396`, ANTES de `->mountAction('registrarDevolucion')` (`:397`).
   - Es exactamente lo que piden los ítems 2 y 3 de `.superpowers/minimax/cobros-conciliacion-r2/revision-2.md` y la «Adenda del arquitecto (6-dic)» de `.superpowers/minimax/cobros-conciliacion-r3/decisiones-revision-2.md`. El arquitecto leyó el diff completo el 10-dic: no hay ningún otro cambio.
2. `CHANGELOG.md:6-15` («Sin publicar») no tiene la línea de `REVERSED` (ítem 1 de `revision-2.md`). La última viñeta de la lista es `:15`, `- Devolución pendiente: el panel distingue y filtra los cobros que requieren devolución manual.`, seguida de una línea en blanco y de `### Corregido: desde un worktree, ...` (`:17`).
3. `.superpowers/minimax/cobros-conciliacion-r3/verificacion.txt`: tareas 1 a 3 registradas con exit 0 (bloques `r2-1`, `r2-2`, `r2-3`). La Tarea 4 y la Tarea 5 de r3 no se registraron: el constructor se detuvo antes.
4. Objeciones de `revision-2.md` y cómo se resuelven en r4:
   - Ítem 1 (falta la línea `REVERSED` y su comprobación): Tarea 2.
   - Ítems 2 y 3 (`modalContent`, `extraAttributes`, docblock duplicado): ya están en el árbol; Tarea 1 los comprueba y los commitea.
   - Ítem 4 (la verificación de la Tarea 5 no era el comando del plan): las suites `tests/Feature/Calify` y `tests/Feature/BillingOrderResourceTest.php` corren completas en la CI de GitHub (Pest completo sobre PostgreSQL en `.github/workflows/ci.yml:163-167`; MariaDB solo corre la portabilidad de migraciones), registradas por el arquitecto en la verificación final.
   - Ítem 5 (etiqueta `r2-3-post`): superado; r3 rehizo la evidencia de la Tarea 3 desde cero y la suite completa corre en la CI.
   - Ítem 6 (mensaje de commit de la Tarea 5): el commit de la Tarea 2 de r4 usa el mensaje literal del plan original. `a01fb49` no se reescribe.
5. Línea base de la Tarea final, medida el 10-dic sobre `ab51aa3` más los dos archivos sin commit: `php vendor/bin/pint --test` exit 0; `universal-pattern-detector --with-semgrep .` exit 0 (solo avisos, p. ej. un `match` de 3 ramas); `phpstan analyse` completo `[OK] No errors`, exit 0; `red-team-fuzzer --base ab51aa3 .` exit 0 («2 archivos analizados», 0 ALTO, 0 MEDIO; medido por el arquitecto el 10-dic, crítica ronda 4, objeción 3).
6. PHPStan: `phpstan.neon` analiza `app` y `tools` a nivel 8. `php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php` da `[OK] No errors` el 10-dic. Pint `--test` sobre los dos archivos da `passed`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un commit de una corrección ya escrita y una línea de CHANGELOG; no hay estructura nueva.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando de verificación se registra con `bash $S/verificar.sh cobros-conciliacion-r4 <N> '<comando>'`, uno por llamada, en serie, desde la raíz del worktree. Ningún comando lleva comillas simples por dentro.
- **La Tarea 1 no registra rojo y no se intenta obtenerlo** (ni editando la prueba ni levantando una base): la aserción nueva (`assertActionExists(... getModalDescription() ...)`, `BillingOrderResourceTest.php:396`) no tiene rojo registrado, porque los bloques 25 y 26 de r2 son rojos de la aserción vieja. Ninguna prueba con base de datos corre en local; su verde se registra en la CI de GitHub (Tarea final, parte del arquitecto). La Tarea 2 sí registra primero su rojo con `--rojo`.
- **No editar** `ViewBillingOrder.php` ni `BillingOrderResourceTest.php`. Si alguna comprobación de la Tarea 1 sale distinto de 0: escribir `bloqueo.md` con la salida y parar.
- Commits: mensaje literal de cada tarea, `git commit --only -m "<mensaje>" -- <rutas>`, sin atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`. Si un hook de pre-commit modifica cualquier archivo o rechaza el commit, no reintentar ni agregar rutas: escribir `bloqueo.md` con la salida y parar.
- **Prohibido:** Docker (no hay `## Docker permitido` en este plan), `git reset`, `git rebase`, `git commit --amend`, push, PR, tocar `.github/`, `tools/`, migraciones o `composer.*`, subir `CARGA_MAX_TRABAJOS`, editar `verificacion.txt` a mano. Nunca rutas de `.superpowers/` en un commit.
- Si un test o una comprobación es contradictorio con el plan, parar y reportarlo en `bloqueo.md`; no cambiar aserciones.

## Tarea 1: commitear la corrección de la acción de devolución (ítems 2 y 3 de revision-2)

**Pasos**
1. Registrar con `verificar.sh cobros-conciliacion-r4 1`: `test -z "$(git status --porcelain -- . ":!.superpowers" ":!app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php" ":!tests/Feature/BillingOrderResourceTest.php")"`. Debe salir 0. Si no: `bloqueo.md` y parar.
2. Registrar, una llamada cada una, las comprobaciones de abajo («Tests de aceptación»). Todas deben salir 0.
3. Commit (abajo).

**Tests de aceptación** (todos regresión: deben salir 0 hoy con el árbol tal cual; ninguno es rojo)
- Sin añadidos en la acción: `test "$(command grep -cE "modalContent|extraAttributes|HtmlString" app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php)" -eq 0`
- Dos docblocks exactos (clase y `getHeaderActions`): `test "$(command grep -c "/\*\*" app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php)" -eq 2`
- La aserción del modal va antes de `mountAction`: `test "$(command grep -A1 "assertActionExists(.registrarDevolucion., fn (Action" tests/Feature/BillingOrderResourceTest.php | command grep -c "mountAction(.registrarDevolucion.)")" -eq 1`
- La aserción vieja no está: `test "$(command grep -c "assertSee(.ya se devolvió fuera del sistema" tests/Feature/BillingOrderResourceTest.php)" -eq 0`
- La descripción del modal sigue (crítica ronda 4, objeción 2; hoy 1): `test "$(command grep -c "modalDescription(.Confirma que el dinero ya se devolvió fuera del sistema" app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php)" -eq 1`
- El import de `Action` está: `test "$(command grep -c "^use Filament\\\\Actions\\\\Action;" tests/Feature/BillingOrderResourceTest.php)" -eq 1`
- La prueba Pest de la acción (con base de datos) corre en la CI de GitHub: «quien tiene el permiso registra una devolución hecha y la orden sale del filtro» debe pasar con la aserción `assertActionExists(... getModalDescription() ... 'ya se devolvió fuera del sistema')`. La registra el arquitecto en la verificación final; el constructor no la corre.

**Verificación** (además de las comprobaciones de arriba)
```
php vendor/bin/pint --test app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php tests/Feature/BillingOrderResourceTest.php
~/bin/carga-segura r4-1-stan -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php
```
Salida esperada: Pint exit 0 (`--test` sin archivos por corregir; el formato del texto no importa); PHPStan `[OK] No errors` y exit 0.

**Commit** (literal):
`git -c core.fsmonitor=false commit --only -m "fix(cobros): la acción de devolución sin añadidos y la prueba lee la descripción del modal" -- app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php tests/Feature/BillingOrderResourceTest.php`

## Tarea 2: la línea de REVERSED/NULLIFIED en el CHANGELOG (ítems 1 y 6 de revision-2)

**Pasos**
1. Registrar con `verificar.sh cobros-conciliacion-r4 2`: `test -z "$(git status --porcelain -- . ":!.superpowers")"`. Debe salir 0. Si no: `bloqueo.md` y parar.
2. Registrar el rojo (hoy sale 1, `--rojo` lo registra como rojo esperado): `bash $S/verificar.sh cobros-conciliacion-r4 2 --rojo 'test "$(command grep -A1 "^- Devolución pendiente:" CHANGELOG.md | command grep -c "REVERSED")" -eq 1'`
3. En `CHANGELOG.md`, sección «Sin publicar», insertar una línea nueva justo después de la línea `- Devolución pendiente: el panel distingue y filtra los cobros que requieren devolución manual.` (hoy `:15`) y antes de la línea en blanco. La línea nueva es exactamente el contenido del bloque de abajo (empieza con guion, sin espacios delante; los acentos graves rodean `REVERSED` y `NULLIFIED`; termina en punto):

```
- `REVERSED`/`NULLIFIED`: una orden que Transbank informa reversada o anulada se cierra como rechazo definitivo y no queda en la cola de revisión.
```

   No tocar ninguna otra línea del archivo.
4. ANTES del commit, registrar una por una las cinco comprobaciones de **Verificación** con `verificar.sh cobros-conciliacion-r4 2`; después, el commit. La quinta compara contra `ab51aa3` y vale antes y después del commit (crítica ronda 4, objeción 1).

**Tests de aceptación**
- Rojo hoy, verde después (posición): `test "$(command grep -A1 "^- Devolución pendiente:" CHANGELOG.md | command grep -c "REVERSED")" -eq 1`
- Línea exacta: `test "$(command grep -cx -- "- .REVERSED./.NULLIFIED.: una orden que Transbank informa reversada o anulada se cierra como rechazo definitivo y no queda en la cola de revisión\." CHANGELOG.md)" -eq 1`
- Exactamente una línea agregada y ninguna borrada en el CHANGELOG contra la base sellada: `test "$(git diff --numstat ab51aa3 -- CHANGELOG.md | command cut -f1-2 | command tr "\t" ",")" = "1,0"`
- Regresión, la línea queda en «Sin publicar» y antes del primer `###`: `test "$(command awk "/^## Sin publicar/{s=1;next} /^###? /{s=0} s" CHANGELOG.md | command grep -c "REVERSED./.NULLIFIED.: una orden que Transbank informa reversada o anulada se cierra como rechazo definitivo")" -eq 1`
- Regresión, un solo archivo cambia en esta tarea: `test "$(git diff --name-only ab51aa3 -- . ":!.superpowers" ":!app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php" ":!tests/Feature/BillingOrderResourceTest.php")" = "CHANGELOG.md"`

**Verificación**
```
test "$(command grep -A1 "^- Devolución pendiente:" CHANGELOG.md | command grep -c "REVERSED")" -eq 1
test "$(command grep -cx -- "- .REVERSED./.NULLIFIED.: una orden que Transbank informa reversada o anulada se cierra como rechazo definitivo y no queda en la cola de revisión\." CHANGELOG.md)" -eq 1
test "$(git diff --numstat ab51aa3 -- CHANGELOG.md | command cut -f1-2 | command tr "\t" ",")" = "1,0"
test "$(command awk "/^## Sin publicar/{s=1;next} /^###? /{s=0} s" CHANGELOG.md | command grep -c "REVERSED./.NULLIFIED.: una orden que Transbank informa reversada o anulada se cierra como rechazo definitivo")" -eq 1
test "$(git diff --name-only ab51aa3 -- . ":!.superpowers" ":!app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php" ":!tests/Feature/BillingOrderResourceTest.php")" = "CHANGELOG.md"
```
Salida esperada: exit 0 en las cinco.

**Commit** (literal):
`git -c core.fsmonitor=false commit --only -m "fix(cobros): reversada y anulada son rechazos definitivos y el contador de cerradas no cuenta huérfanas en cola" -- CHANGELOG.md`

## Tarea final

La registra el constructor, en este orden, con `verificar.sh cobros-conciliacion-r4 final`:
```
test -z "$(git status --porcelain -- . ":!.superpowers")"
test "$(git rev-list --count ab51aa3..HEAD)" -eq 2
php vendor/bin/pint --test
~/bin/carga-segura r4-stan -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura r4-rtf -- red-team-fuzzer --base ab51aa3 .
~/bin/carga-segura r4-upd -- universal-pattern-detector --with-semgrep .
```
Salida esperada: exit 0 en todas (PHPStan nivel 8 `[OK] No errors`). Si `red-team-fuzzer` sale 1 por un archivo que no está en `git diff --name-only ab51aa3..HEAD`, `bloqueo.md` con la salida y parar. Si `pint --test`, PHPStan o un escáner sale distinto de 0 por un archivo que r4 no tocó (`git diff --name-only ab51aa3..HEAD`), no corregirlo: escribir `bloqueo.md` con la salida y parar.

**Parte del arquitecto (no del constructor), en este orden estricto:**
1. Empujar la rama. Si `gh pr list --head bugfix/claude-cobros-conciliacion-r2 -R Hefesto-spa/calify-fit-api --state open` no devuelve una PR, abrir la PR a `develop` (la CI solo se dispara con `pull_request` a `main` o `develop`, `ci.yml:10-11`). El 10-dic no hay ninguna PR desde esta rama (la #62 salió de `bugfix/claude-cobros-conciliacion` y está mergeada).
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cobros-conciliacion-r4 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/calify-fit-api'`. Salida esperada: exit 0 (todos los checks verdes; la suite Pest completa corre sobre PostgreSQL y cubre `tests/Feature/Calify` y `tests/Feature/BillingOrderResourceTest.php`).
3. Comprobar en el log del paso `Pest` del job `Pint + Pest` (`gh run view <id> --log -R Hefesto-spa/calify-fit-api`) que hay 0 pruebas fallidas y que `BillingOrderResourceTest` pasa completa (si el log no nombra los archivos que pasan, basta 0 fallidas y el resumen final); anotarlo en `reporte.md` del slug junto con la falta de rojo de la Tarea 1.
4. Recién entonces `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar cobros-conciliacion-r4`. La cadena solo Claude es la instrucción de César para esta tanda de carriles (10-dic: «solo Claude Opus + modelos baratos», registrada en el brief del orquestador de carriles `/tmp/claude-1000/s/077576683779/scratchpad/brief-carril.md`, regla «Crítica y revisión SOLO con Claude: `ARQ_CRITICOS=opus` para `sellar` y `ARQUITECTO_CADENA=claude` para `revisar`/`confirmar`»), que manda sobre la regla general de Copilot primero; en zona sensible el APROBADO queda igual pendiente de confirmación de otra casa y la PR no se mergea.
5. Si la CI sale distinta de 0: no hay merge y se abre r5 con el error literal.

## Fuera de alcance

- **Cobertura de la prueba de la acción (decisión de la adenda del 6-dic, no regresión):** la descripción del modal ya no se comprueba en el DOM del modal sino en la configuración de la acción (`assertActionExists`, `:396`). Que la acción se monta y se ejecuta lo cubren `mountAction` + `callMountedAction()` + `assertNotified('Devolución registrada')` (`:397-399`).
- **Rojo de la Tarea 1 (pendiente declarado de r4):** la aserción nueva no se vio fallar; el verde se toma de la CI y se anota en `reporte.md`.
- `red-team-fuzzer --base` existe: `red-team-fuzzer --help` del 10-dic dice `--base BASE  ref git contra la que se calcula el diff`.
- Cualquier cambio de lógica de cobros: Opus ya dio por correcta la lógica de las Tareas 1 a 5 en `revision-2.md`.
- Reescribir `a01fb49` o cualquier commit anterior.
- La verificación de interfaz con chrome-devtools del modal (capturas, contraste, teclado, axe): queda como pendiente declarado del arquitecto, como en r3.
- Los riesgos ya declarados en r3 para César: `applyVerification` con APPROVED tardío sobre `account_deleted_checked`, la salida de «Revisión manual» sin acción de cierre, residual 5 en el runbook.
- `tools/dev/**`, `.github/**`, `composer.*`, migraciones y la imagen de pruebas local.

PLAN_LISTO
