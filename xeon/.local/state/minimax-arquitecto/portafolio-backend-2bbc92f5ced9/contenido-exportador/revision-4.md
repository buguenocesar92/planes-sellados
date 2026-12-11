## Revisión 4 — contenido-exportador

Los ítems 1 y 2 de la revisión anterior quedaron corregidos en el código y en sus tests. Falta una verificación que pedí de forma explícita y el ítem 3 no se puede comprobar con lo que tengo.

**Ítem 1 (permisos de `Caso` para `administrator`): corregido.**
- `database/seeders/RolesSeeder.php` suma la constante `PERMISOS_DE_CASO` con los seis nombres pedidos y los agrega a `$permisos` antes del `whereIn`. No los puso en `SOLO_SUPER_ADMIN`.
- `tests/Feature/Contenido/PermisosDeCasoTest.php` es un archivo nuevo con el mismo `beforeEach` que `NingunPermisoHuerfanoTest`. Afirma los seis permisos como verdaderos para `administrator` y falsos para `user`.
- `verificacion.txt` registra el rojo (líneas 1396-1422: `administrator sin view_any_caso`) y el verde (línea 1476, dentro de 29 tests pasando). Ese rojo prueba que el test detecta el defecto.

**Ítem 2 (slug con salto de línea final): corregido.**
- `app/Models/Caso.php:33` ahora usa `/^[a-z0-9]+(-[a-z0-9]+)*$/D`.
- `tests/Feature/Contenido/CasoSlugEstrictoTest.php` es un archivo nuevo y no toca `CasoTest.php`. Afirma que `"caso\n"` lanza `DomainException`.
- Quedó rojo en las líneas 1423-1435 y verde en 1445 y 1485.

### Cambios pedidos

1. **`.superpowers/minimax/contenido-exportador/verificacion.txt` — falta la suite completa posterior al cambio del seeder.**
   - La revisión anterior pidió volver a correr la suite completa. La única corrida completa (`tarea=final`, termina en la línea 1381) es anterior a los cambios de `RolesSeeder.php`, `Caso.php` y los dos tests nuevos. Después solo hay corridas parciales: `tests/Feature/Contenido` (29 tests) y `CasoSlugEstrictoTest`.
   - Un cambio en el seeder de roles puede afectar a `NingunPermisoHuerfanoTest`, `PoliciesCubrenTodoTest`, `ConvencionPermisosPanelTest` o `CandadoDeRolAdministradorTest`. Esos tests están fuera de lo corrido después del cambio.
   - Corrección esperada:
     - `bash $S/verificar.sh contenido-exportador final '~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest'`, con salida 0.
     - PHPStan nivel 8 y Pint de nuevo, porque cambió código en `app/` y `database/`.

2. **Estado de git (ítem 3 de la revisión anterior).**
   - No tengo forma de ejecutar `git status`, así que no puedo confirmar que el árbol quedó limpio. Que `ExportadorDeInstantaneaTest.php` aparezca sin cambios en el diff incremental es consistente con eso, pero no lo prueba.
   - Corrección esperada: dejar en `verificacion.txt` la salida de `git status --porcelain` vacía. Los cambios de esta ronda (`Caso.php`, `RolesSeeder.php` y los dos tests) deben quedar commiteados con `git commit --only -- <rutas>`.

VEREDICTO: CAMBIOS
