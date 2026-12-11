# Reporte del constructor: nucleo-comun-r2

## Commits (sobre 252baac6)

| Commit | Tarea | Qué |
|---|---|---|
| 374228d3 | infra de tests (desviación, ver §1) | `Arranque` registra un cargador propio antepuesto; 4 casos de `->throws(ClaseDelMódulo::class)` pasan a `toThrow` en el cuerpo |
| 260940d4 | 1 | `ViolacionDeTenant`, `TenantInmutable`, guarded + `updating` en `PerteneceATenant`, tests y test arquitectónico |
| 70e8c67e | 2 | `Cantidad` con `MAXIMO`/`MINIMO` simétricos, comparación como cadena; `CantidadRangoTest.php` |
| 1a04719c | 3 | `Arranque` migra `database/migrations` completo; salto solo con SQLite + `REGEXP_REPLACE` |
| ebc9f0ec | 4 | Dos tests del outbox con cola `sync`; `Outbox.php` sin cambios (ya era singleton) |

## Desviaciones y hallazgos (para el revisor)

1. **Falso verde previo en los tests del módulo (corregido en 374228d3).** El `->throws(X::class)` de Pest
   (`vendor/pestphp/pest/src/PendingCalls/TestCall.php:126`) llama a `class_exists` al REGISTRAR el test, antes de
   que `Arranque` agregue el PSR-4 del módulo. Composer guarda la clase en `missingClasses` y no vuelve a buscarla.
   Resultado: `throws` caía en modo «mensaje» y `new TenantNoResuelto(...)` lanzaba `Error: Class "…\TenantNoResuelto" not found`,
   cuyo texto contiene el nombre esperado, y el test pasaba. Con el cargador corregido, los 6 casos afectados mostraron
   el defecto (`Failed asserting that exception message 'No se pudo resolver el tenant…' contains 'Hefesto\…\TenantNoResuelto'`).
   Afectaba a `DineroNegativo`, `ClaveIdempotenciaReutilizada`, `TenantNoResuelto` (Idempotencia y Tenant) y
   `NucleoMisconfigured`. Sin esta corrección, el caso del plan «TenantInmutable y TenantNoResuelto se capturan como
   ViolacionDeTenant» fallaba con «Class not found». Toca `DineroYCantidadTest`, `IdempotenciaTest` e
   `IndiceDeBusquedaTest`, que no están en la lista de archivos del plan; el cambio es mecánico y no altera lo que se afirma.
2. **Prefijo SQLite.** Las órdenes del plan r2 no traen `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` (el plan de
   nucleo-comun sí lo traía). Sin él, Pest intenta MariaDB y todo falla por conexión. Exporté las dos variables en el
   entorno antes de `verificar.sh` y dejé el comando literal del plan.
3. **PHPStan por subdirectorio no puede salir en verde.** Las órdenes de PHPStan de las Tareas 1, 2 y 4 salen con 1 por
   causas de configuración ajenas al cambio: (a) `trait.unused` en `PerteneceATenant`/`HistorialDeEstados` si no se
   analiza `tests/Generador/Modulos/Comun/Fixtures` (el propio `phpstan.neon` lo explica), y (b) el patrón de ignore de
   `presets/inertia-react/archivos/app/*` aparece como «not matched» porque esa ruta no se analiza. Agregué una
   verificación complementaria por tarea con `-c /tmp/nc-r2-phpstan.neon` (incluye `phpstan.neon` del repo y solo pone
   `reportUnmatchedIgnoredErrors: false`) y con los fixtures en las rutas: las tres salen `[OK] No errors`. La marca roja
   del comando literal sigue en `verificacion.txt`; si la compuerta exige su último verde, hay que retirarla o cambiar el comando.
4. **Tarea 2:** `DineroYCantidadTest` llama a `Arranque::preparar()` para los casts, así que los casos nuevos van en
   `CantidadRangoTest.php` (lo prevé el plan). Usa `Arranque::registrarAutoload()` (sin base), que es imprescindible
   para cargar la clase. No existía ningún test de `InvalidArgumentException` por 16 dígitos que hubiera que borrar.
   La comparación usa `strlen((string) self::MAXIMO)` (19) y `strcmp` contra `(string) self::MAXIMO`, equivalente al literal del plan.
5. **Tareas 3 y 4, evidencia local extra (no está en verificacion.txt):** confirmé que el salto sale de la rama
   `REGEXP_REPLACE` (al cambiar la condición, el test cae en `QueryException: no such function: REGEXP_REPLACE`). Con
   `Arranque` recortado temporalmente al esquema viejo, sin commit, los 11 tests de `OutboxTest` pasan, y con
   `DespacharOutbox::dispatchSync()` en lugar de `afterCommit` los dos nuevos fallan. Lo revertí todo.
6. **Entorno:** `HistorialDeTransicionesTest` «el motivo se guarda cifrado…» falla en local por `MissingAppKeyException`:
   el worktree no tiene `.env` ni `APP_KEY`. No tiene relación con este cambio.

## Pendiente

- El verde real de los tests con base (Tareas 1, 3 y 4) es el CI con MariaDB: en local salen saltados.
- Sin push ni PR (lo hace el carril).
