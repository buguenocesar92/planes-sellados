# Bloqueo — muni-p0-perfil-institucion-r2, Tarea 5 (2026-12-10)

## Qué pasó
Commit 5a (`71d18fe6`, «test: el login del panel no puede dar 500 en producción sin INSTITUCION_TENANT_ID»)
se hizo con `git commit --only -- tests/Feature/Sitio/PieDelSitioTest.php`, exactamente como dice el plan. El hook
pre-commit del repo corrió Pint sobre el archivo staged («pre-commit: formateando … archivo(s) PHP con Pint…») y
la regla `fully_qualified_strict_types` reescribió los nombres de clase completos de los dos casos nuevos como `use`:

```
+use App\Exceptions\TenantNoConfigurado;
 use App\Models\PerfilInstitucion;
 ...
+use Illuminate\Support\Facades\Exceptions;
...
+    Exceptions::fake();
...
+    Exceptions::assertReported(TenantNoConfigurado::class);
```
(`Filament\Facades\Filament::getPanel` quedó con nombre completo.)

Así que 5a toca los `use` del archivo (el plan: «Los nombres de clase van completos para no tocar los `use`») y su
contenido ya no es igual a `CASOS`.

## Salida literal del rojo estático
`bash $S/verificar.sh muni-p0-perfil-institucion-r2 5 --rojo 'python3 …/estatico5.py'`:
```
AssertionError: 1
### VERIFICAR fin tarea=5 rojo=1 exit=1
```
El plan esperaba que pasaran la 1 y la 2 y fallara la 3. Falla la 1 (`TEST.endswith(CASOS)`), y con el hook activo
va a seguir fallando en el verde: el contenido literal del plan no sobrevive al pre-commit.

## Por qué paro
No puedo usar `--no-verify` y no puedo editar el plan ni `estatico5.py` después de su primer uso. Tampoco reescribo
5a (sin `reset --hard` ni `rebase`). El cambio de Pint es semánticamente equivalente.

## Opciones para el arquitecto
a) Re-plan: `CASOS` con la forma que deja Pint (los dos `use` en orden alfabético y los nombres cortos) y las
   comprobaciones de 5a ajustadas («5a solo agrega líneas» sigue valiendo: el numstat de 5a es solo de adiciones),
   y `estatico5.py` nuevo con otro nombre, porque este ya se usó.
b) Escribir el test en el plan ya con los `use`, como lo deja Pint, y rehacer 5a en otro commit.

## Estado
- Tareas 1 a 4 en verde y commiteadas: 2e8ca42b, 3c7869bd, 4bed0679, dde1062e (T1), b3021818 (T2), 2f6170eb (T3),
  f34c3cf6 (T4).
- Tarea 5: hecho el commit 5a (71d18fe6, con el formateo de Pint). Registrado el rojo estático (exit 1, aserción 1).
  No se tocó `AdminPanelProvider.php` (5b pendiente). Tarea final pendiente.
- Árbol limpio. Nada empujado.
