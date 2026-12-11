# seg-sellar-sesiones-carrera — el sello monotónico se lee y escribe bajo bloqueo

Worktree `/home/cesar/ai-worktrees/seg-sellar-sesiones`, rama `feature/sellar-sesiones-interruptor`, base = HEAD actual (tras `82876f29` y este plan). Sin push. Zona sensible (sesiones). Hallazgo de la segunda casa (Codex, `~/ai-worktrees/_logs/codex2-seg-sellar-sesiones.md`).

## Diagnóstico

- `app/Listeners/SellarSesionesAlExigirMetodoFuerte.php:51` lee las cuentas con `User::role(Roles::ADMINISTRADOR)->get()`, **sin bloqueo**, y en `:57` escribe `max($instante, corte leído)`.
- Si otra operación (por ejemplo `CorteDeAccesoPorCambioDeRoles::sellar()`, `app/Support/CorteDeAccesoPorCambioDeRoles.php:126-131`, o `DesvinculacionDeFuncionario`) escribe un corte **posterior** entre la lectura y el `save()`, el listener lo pisa con su `$instante`, que es anterior. El corte retrocede y sobrevive una sesión que la otra operación quería cerrar.
- El listener no va en cola y corre dentro de la transacción del cambio del interruptor (docblock `:28-32`). El patrón del repo para serializar sobre `users` es `lockForUpdate()` en esa misma transacción: `DesvinculacionDeFuncionario.php:145`, `RestablecimientoDeSegundoFactor.php:147` y `UltimoAdministrador.php:65-86`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se agrega un bloqueo de fila a un Observer que ya existe (Observer, https://refactoring.guru/es/design-patterns/observer, ya en uso).

## Tarea 1 — Leer bajo bloqueo, en orden estable

1. **Tests primero (rojo)**, en `tests/Feature/MetodoFuerte/SelladoDeSesionesAlEncenderTest.php` (el test del carril; mantener su `beforeEach`):
   - **(c1) La lectura es con bloqueo y en orden estable.** Activar `DB::enableQueryLog()`, encender el interruptor como hacen los demás tests del archivo y afirmar que la consulta de cuentas del listener contiene `for update` y `order by` sobre el id (`users`.`id` asc). Buscarla en `DB::getQueryLog()` como la primera `select` sobre `users` con `for update` posterior al cambio del interruptor.
   - **(c2) El corte nunca retrocede frente a uno posterior ya confirmado.** Dejar un administrador con `sesiones_validas_desde` = `CerrarSesionesRevocadas::microsegundos(now()->addMinutes(5))`, escrito con `forceFill()->save()` antes de encender. Al encender, el valor final es exactamente ese (no baja).
   - **(c3) Una sesión creada entre los dos cortes queda cerrada.** Partir de un corte posterior escrito por otra operación (como en c2, con `now()->addSeconds(30)`) y una sesión cuya marca de inicio cae entre `$instante` y ese corte. Tras encender, `CerrarSesionesRevocadas` debe considerarla revocada. Usar el helper o la forma de marcar la sesión que ya usan los tests de `CerrarSesionesRevocadas` (búscalos con `grep -rln CerrarSesionesRevocadas tests`).
   - Si c2 o c3 ya pasan en rojo (por el `max()` actual), está bien: el rojo exigible es el de c1. Anotarlo en `reporte.md`.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sellar-sesiones-carrera 1 --rojo '~/bin/carga-segura seg-sescar-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte/SelladoDeSesionesAlEncenderTest.php'`

2. **Implementación mínima** en `SellarSesionesAlExigirMetodoFuerte.php:51`:
   `User::role(Roles::ADMINISTRADOR)->orderBy('users.id')->lockForUpdate()->get()`.
   El `max()` de `:57` queda: con la fila bloqueada, el valor leído es el último confirmado y ninguna otra escritura puede intercalarse hasta el commit. Si el listener pudiera correr fuera de una transacción (comprobarlo en el despachador de `InterruptorCambiado`), envolver el bucle en `DB::transaction()`. Si ya hay una transacción abierta, no agregar otra. Actualizar el docblock con una línea que explique el bloqueo y el orden por id (evita deadlocks con `UltimoAdministrador`, que también bloquea administradores). Nada más cambia.

3. **No tocar** `CorteDeAccesoPorCambioDeRoles`, `DesvinculacionDeFuncionario`, `ExigirMetodoFuerte` ni `CorteDeConexionesEnVivo`.

Verificación (verde):
- `verificar.sh seg-sellar-sesiones-carrera 1 '~/bin/carga-segura seg-sescar-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte tests/Feature/CambioDeRolesCierraLaSesionTest.php'`
- `verificar.sh seg-sellar-sesiones-carrera 1 'git diff --exit-code 82876f29 -- app/Support/CorteDeAccesoPorCambioDeRoles.php app/Support/CorteDeConexionesEnVivo.php app/Support/Acceso app/Http/Middleware'`

Commit: `fix(mfa): el sello de sesiones al exigir método fuerte lee las cuentas bajo bloqueo; un corte posterior no retrocede`.

## Verificación final

- `verificar.sh seg-sellar-sesiones-carrera final '<el mismo Pest de la Tarea 1>'`
- `verificar.sh seg-sellar-sesiones-carrera final '~/bin/carga-segura seg-sescar-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-sellar-sesiones-carrera final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No correr la suite completa (la corre el CI). No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano.

## Fuera de alcance

Otros escritores del corte, migraciones, el modal, la documentación (salvo el docblock), push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
