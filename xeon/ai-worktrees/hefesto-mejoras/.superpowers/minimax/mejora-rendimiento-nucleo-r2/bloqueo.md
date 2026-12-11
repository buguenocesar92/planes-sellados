# Bloqueo — Tarea 3 (EstadoEstaticoBajoOctaneTest en rojo)

El plan (Tarea 3) dice: si `EstadoEstaticoBajoOctaneTest` sale en rojo, hay estado estático que el diagnóstico no vio;
documentarlo aquí con la salida y NO ampliar la lista permitida por cuenta propia.

Comando (verificacion.txt, tarea 3):
`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t3 -- ./vendor/bin/pest tests/Feature/Rendimiento/EstadoEstaticoBajoOctaneTest.php`

Falla solo «el único estado estático mutable de app/ es el ya revisado» (los otros dos tests pasan). Estáticas propias
encontradas que NO están en la lista revisada del plan (la lista del plan sí coincide: las 4 revisadas aparecen):

- `App\Filament\Pages\Componentes::$pagePermissionKey`
- `App\Filament\Pages\Respaldos::$pagePermissionKey`
- `App\Filament\Pages\SaludDelSistema::$pagePermissionKey`
- `App\Filament\Widgets\ActividadReciente::$sort`
- `App\Filament\Widgets\EstadoDelSistema::$sort`
- `App\Filament\Widgets\MovimientoReciente::$sort`
- `App\Filament\Widgets\RequiereTuAtencion::$sort`
- `App\Filament\Widgets\WidgetDePanel::$widgetPermissionKey`
- `App\Models\User::$changesPipes` (de un trait/paquete de auditoría, declarada en User)

Las de Filament parecen configuración que se fija una vez (`$sort`, claves de permiso de Shield) y `$changesPipes`
parece estático de la librería de activity log; ninguna está en la lista `$configuracion` de
`rendimientoEsConfiguracionDeFilament` ni en `$revisado`. Decidir qué hacer (ampliar `$configuracion` con `sort`,
`pagePermissionKey`, `widgetPermissionKey`, y revisar `User::$changesPipes`) es del arquitecto.

Estado: los tests de la Tarea 3 están escritos literales en `tests/Feature/Rendimiento/` pero SIN commit. Tarea 1 (d4f6b593)
y Tarea 2 (fb1c7b1d) están commiteadas. Tarea 4 sin empezar (me detengo por el bloqueo).
