# Plan

Hallazgo de seguridad (decisión de César vía dev-b4, prioridad sobre el resto del panel): `ProcedimientoResource` y
`TurnoResource` no aplican `AlcanceDeIncidentes`. Una persona con alcance «solo emergencias» que tenga permisos de
procedimientos o turnos (por ejemplo, gestión de riesgo sumada a otro rol que los dé) ve procedimientos y turnos de toda
la operación, en la lista y abriendo el registro por id.

## Diagnóstico (develop)

- `app/Support/Despacho/AlcanceDeIncidentes.php`: `soloEmergencias(?User)` (:62-78; GESTION_RIESGO sin ADMINISTRADOR,
  OPERADOR, SUPERVISOR ni JEFATURA), `aplicar(Builder<Incidente>, ?User)` (:88-98, `whereHas('tipo', grupo =
  Emergencias)`), `permite(?User, Incidente)` (:101-119), `usuario()` (:49).
- `IncidenteResource::getEloquentQuery()` (`app/Filament/Resources/Incidentes/IncidenteResource.php:71-82`) y
  `IncidentePolicy` (:31-81) combinan `can(...)` con `permite`: es el patrón a seguir.
- `app/Filament/Resources/Procedimientos/ProcedimientoResource.php` y `app/Filament/Resources/Turnos/TurnoResource.php`
  NO definen `getEloquentQuery()`. `app/Policies/ProcedimientoPolicy.php` y `TurnoPolicy.php` solo miran `can(...)`.
- `Procedimiento::incidente(): BelongsTo` (`app/Models/Procedimiento.php:371`, `incidente_id` nulable: hay
  procedimientos de ronda sin incidente). `Turno::incidentes(): HasMany` (`app/Models/Turno.php:173`).
- Hoy `RolesSeeder` le da a GESTION_RIESGO solo `access_panel_admin`, `view_any_incidente`, `view_incidente` y
  `AGRUPAR_INCIDENTE` (`database/seeders/RolesSeeder.php:47-52`): el riesgo aparece si la cuenta suma otro rol con
  permisos de procedimientos/turnos. Defensa en profundidad.
- Tests a seguir: `tests/Feature/GestionDeRiesgoTest.php` y `GestionDeRiesgoPuertasTest.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se extiende la misma clase de alcance que ya usa incidentes.

## Tarea 1 — el alcance alcanza a procedimientos y turnos

Reglas (para quien `soloEmergencias()` es true; para el resto, nada cambia):
- **Procedimiento**: visible solo si tiene `incidente_id` y ese incidente está en su alcance (tipo del grupo
  Emergencias). Un procedimiento sin incidente NO es visible.
- **Turno**: no visible (los turnos son la operación de la central; gestión de riesgo no la ve: mismo criterio que las
  páginas de la sala que ya oculta `soloEmergencias`).

En `AlcanceDeIncidentes` agregar (docblock corto con la regla):
- `aplicarAProcedimientos(Builder $consulta, ?User $usuario): Builder` — `whereHas('incidente', fn ($q) => self::aplicar($q, $usuario))`.
- `permiteProcedimiento(?User $usuario, Procedimiento $procedimiento): bool` — sin incidente → false; con incidente →
  `permite()` (sin lazy loading: usa la relación si viene cargada, si no consulta, como `permite()`).
- `aplicarATurnos(Builder $consulta, ?User $usuario): Builder` — `whereRaw('1 = 0')` para `soloEmergencias`.
- `permiteTurno(?User $usuario, Turno $turno): bool` — false para `soloEmergencias`.

Y usarlas:
- `ProcedimientoResource::getEloquentQuery()` y `TurnoResource::getEloquentQuery()`:
  `parent::getEloquentQuery()` + `aplicarA…(…, AlcanceDeIncidentes::usuario())`.
- `ProcedimientoPolicy` y `TurnoPolicy`: `view`, `update`, `delete`, `restore`, `forceDelete`, `replicate` combinan el
  `can(...)` actual con `permiteProcedimiento` / `permiteTurno` (igual que `IncidentePolicy`). `viewAny` y `create` sin
  cambios.
- Relation managers que listan procedimientos o turnos fuera de sus Resources (`Turnos/RelationManagers/ProcedimientosRelationManager.php`,
  `Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php`): aplicar `aplicarAProcedimientos` a su query.
- No toques `IncidenteForm` ni `EditIncidente`.

Tests en `tests/Feature/AlcanceDeProcedimientosYTurnosTest.php` (arranque de `GestionDeRiesgoTest.php`; la cuenta de
gestión de riesgo recibe EXPLÍCITAMENTE en el test los permisos `view_any_procedimiento`, `view_procedimiento`,
`view_any_turno`, `view_turno`, para simular el riesgo):
1. Lista de procedimientos (Livewire de la página List): ve el procedimiento de un incidente de Emergencias y NO ve el de
   un incidente de otro grupo ni el procedimiento sin incidente.
2. Registro directo: GET a la página de ver/editar del procedimiento fuera de alcance → 403 o 404 (cualquiera de los dos,
   nunca 200).
3. Lista de turnos vacía para gestión de riesgo; GET directo a un turno → 403 o 404.
4. Un OPERADOR (y un SUPERVISOR) sigue viendo todos los procedimientos y turnos (lista y registro: 200).
5. `ProcedimientoPolicy::view` y `TurnoPolicy::view` devuelven false para gestión de riesgo fuera de alcance y true para
   el operador.
6. Sin lazy loading: el test corre con `Model::preventLazyLoading()` activo (ya lo está en el proyecto) y no falla.

Verificación (entorno aislado de Seguridad: contenedor propio con MariaDB, `DB_DATABASE=sistema_test`, nunca el `app`
del checkout principal; **solo los archivos filtrados, sin `--parallel`**: el Xeon está con poca memoria):

```bash
bash "$S/verificar.sh" alcance-proc-turnos 1 --rojo '<pest aislado> tests/Feature/AlcanceDeProcedimientosYTurnosTest.php'
bash "$S/verificar.sh" alcance-proc-turnos 1 '<pest aislado> tests/Feature/AlcanceDeProcedimientosYTurnosTest.php tests/Feature/GestionDeRiesgoTest.php tests/Feature/GestionDeRiesgoPuertasTest.php'
```

Salida esperada: rojo exit ≠ 0 por aserción (la lista muestra lo que no debe / 200 en el registro directo); verde exit 0.

Commit: `fix(alcance): procedimientos y turnos respetan el alcance de gestión de riesgo en la lista y en el registro`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" alcance-proc-turnos final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/AlcanceDeProcedimientosYTurnosTest.php tests/Feature/GestionDeRiesgoTest.php tests/Feature/GestionDeRiesgoPuertasTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa ni Playwright**: la valida el CI del Xeon en la PR. Una línea al CHANGELOG.

## Fuera de alcance

- Cambiar los permisos que siembra `RolesSeeder`.
- El resto del panel admin (orden, filtros, pestañas, widget).

PLAN_LISTO
