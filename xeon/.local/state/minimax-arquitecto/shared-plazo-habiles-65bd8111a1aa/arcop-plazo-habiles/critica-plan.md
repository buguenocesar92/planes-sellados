Revisé el plan contra el código real: `Solicitud.php`, `Solicitudes.php`, `PlazoLegal.php`, `MuniSharedServiceProvider.php`, `DiagnosticoCommand.php`, `config/privacidad.php`, `VariableDeEntorno.php`, `TestCase.php`, `AssertNingunPermisoHuerfanoTest.php`, `RetencionProgramadaTest.php`, `DiagnosticoAdopcionTest.php`, el `NotificationFake` del vendor y el `Gate::before` de spatie.

**Lo que se sostiene.** Casi todas las referencias con archivo:línea son correctas:
- `Solicitudes.php:14-18` y `:96/:102`, `Solicitud.php:78-94`, `MuniSharedServiceProvider.php:62-65/89/301-323`, `TestCase.php:90-93`, `AssertNingunPermisoHuerfanoTest.php:16-18`.
- `PermissionRegistrar.php:135-141`, `HasPermissions.php:253-260` y `NotificationFake.php:357`.
- `VariableDeEntorno::lista`.

Recalculé a mano las fechas de los datasets y salen todas como dice el plan:
- `sumar` (15 hábiles desde el 1-dic da el 23-dic), `diasRestantes`, las cotas del prefiltro (2026-12-08 y 2026-12-11) y el 5.º y 6.º día hábil con el feriado del 8-dic.
- Las conversiones de zona horaria (UTC y Honolulu a Santiago).
- Los feriados móviles de 2027: San Pedro el 28-jun, el 12-oct movido al 11-oct y el viernes 17-sep por la Ley 20.983.

Las objeciones que siguen son las que quedan.

1. **El commit de archivos nuevos con `--only` falla** (Reglas del constructor, línea 49). Todas las tareas crean archivos que git todavía no conoce: `CalendarioDePlazos.php`, `config/feriados-chile.php`, los tests, los fixtures y las migraciones. Con esos archivos, `git commit --only -- <ruta>` termina con `error: pathspec … did not match any file(s) known to git`. Un constructor sin criterio puede "arreglarlo" con `git add -A` o un `commit -a`, y con eso arrastra el índice compartido de otras sesiones.
   **Corrección:** agregar a la regla «antes del commit, `git add -- <rutas nuevas de la tarea>` (solo esas rutas, nunca `-A` ni `.`), y después `git -c core.fsmonitor=false commit --only -m '…' -- <rutas>`».

2. **La verificación de `docs/privacidad/modulo.md` en la Tarea 4 puede pasar sin que se escriba nada** (línea 1683). Los `grep -qF` de `Gate`, `inactivos` y `lineal` miran el archivo completo, que es un manual largo del módulo. Las mismas palabras pueden estar ya en otra sección. El plan acotó el CHANGELOG justamente por este problema, pero no hizo lo mismo con `modulo.md`.
   **Corrección:** fijar el encabezado exacto de la sección nueva, por ejemplo `## Plazo en días hábiles y aviso de vencimientos`. Exigirlo con `grep -q "^## Plazo en días hábiles y aviso de vencimientos" docs/privacidad/modulo.md` y correr los `grep` sobre `awk "/^## Plazo en días hábiles/{f=1;next} /^## /{f=0} f"`, igual que con el CHANGELOG.

3. **Con la config cacheada, la lista de feriados renovada no llega sola, y eso no está documentado.** `mergeConfigFrom` no hace nada cuando la configuración está cacheada. Una versión nueva del paquete con 2028 no tiene efecto hasta correr de nuevo `php artisan config:cache` (u `optimize`) en cada consumidor. Si se olvida, `privacidad:diagnostico` y el cálculo siguen viendo la lista vieja y en enero los plazos vencen antes de lo legal.
   **Corrección:** en la Tarea 4, el CHANGELOG y `modulo.md` dicen que después de subir la versión con feriados renovados hay que volver a correr `php artisan config:cache`. Agregar `config:cache` a la lista de `grep` de las dos verificaciones.

4. **El resolvedor por `Gate` también suma a quien pase por un `Gate::before` global, y el plan no lo documenta.** El típico `super_admin` de Filament Shield devuelve `true` para cualquier habilidad. Esos usuarios entran como destinatarios aunque nadie les haya concedido `arcop.resolver`. Es exposición menor (solo id, sistema, estado y días), pero el adoptante tiene que saber quién recibe el correo.
   **Corrección:** en la Tarea 4, CHANGELOG y `modulo.md` agregan «también recibe el aviso quien pase por un `Gate::before` global (p. ej. `super_admin`)». Sumar `Gate::before` a los `grep` de las dos verificaciones.

5. **El nombre de un test contradice el diseño** (línea 516). «el aviso de año faltante sale una vez por proceso» afirma lo contrario de lo que el plan decide en la línea 151: el memo es por instancia, no por proceso. Con PHP-FPM la instancia dura una petición; con Octane dura el worker. Un lector futuro del test podría "arreglar" el memo para que sea estático.
   **Corrección:** renombrarlo a `'el aviso de año faltante sale una vez por instancia del contenedor'`.

6. **La verificación de la Tarea 2 no vuelve a correr los tests de la Tarea 1** (línea 636). La Tarea 2 toca `Solicitudes` y `Solicitud`, que dependen del calendario. Si el constructor ajusta `CalendarioDePlazos` durante la Tarea 2 para que pasen los tests nuevos, la regresión en `CalendarioDePlazosTest` recién aparece en la suite final, donde la regla de la línea 53 lo obliga a detenerse.
   **Corrección:** agregar `tests/Privacidad/Ciclo/CalendarioDePlazosTest.php` al comando de verificación de la Tarea 2. Agregar también `tests/Privacidad/PlazoDiasHabilesTest.php` al de la Tarea 3, porque la Tarea 3 modifica el provider.

Un riesgo legal, que no cuento como objeción porque el plan ya deja el plazo y la unidad a Jurídica: hay que confirmar si el art. 11 de la Ley 19.628, modificado por la Ley 21.719, fija el plazo en «días corridos». Si es así, `habiles` sería contrario a la ley y no solo una opción. Conviene que la advertencia del CHANGELOG lo diga.

CRITICA: OBJECIONES
