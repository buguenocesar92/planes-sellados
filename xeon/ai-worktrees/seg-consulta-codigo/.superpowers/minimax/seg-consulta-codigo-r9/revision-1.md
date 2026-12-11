Revisé el plan, el diff (solo cambia `e2e/tests/publico-accesibilidad.spec.ts`), las vistas reales y `verificacion.txt`.

**Lo que está bien**
- **k1 se ajusta a la vista.** `resources/views/consulta/formulario.blade.php:23` tiene `#codigo` con `autofocus`, el placeholder es `ABCD-EFGH-JKMN` y el botón es «Consultar» (`:32`). El test conserva la espera del POST y la comprobación final.
- **El orden de foco de k2 coincide con la vista.** `recuperar.blade.php`: `h1` con `tabindex="-1" autofocus` → `#folio` → `#rut` → «Recuperar mi código».
- **Las verificaciones del plan quedaron en verde en su último bloque.** `tsc` sale 0 en la tarea 1 y en la final. `playwright --list` lista los dos tests nuevos en las líneas 421 y 445. `red-team-fuzzer` da 0 ALTO; sus 5 MEDIO están en archivos que este commit no toca. `universal-pattern-detector` da 0 ALTO y 0 MEDIO. Los primeros intentos con `exit=1` eran por el módulo `@playwright/test`, que faltaba, y se repitieron con el mismo comando.
- **Sin cambios fuera de alcance ni problemas de seguridad.** El commit toca un solo archivo de test.

**Problemas**

1. **`e2e/tests/publico-accesibilidad.spec.ts:445-472`: el test k2 va a fallar en CI.** No se cumple el punto 2 (k2) del plan.
   - `CanjeDeCodigoController::formulario()` (`app/Http/Controllers/CanjeDeCodigoController.php:32`) responde 404 si `CanjeDeCodigo::activo()` es falso.
   - El job e2e corre `php artisan migrate --force --seed` (`.github/workflows/ci.yml:686`). La migración `database/migrations/2026_11_30_130000_fijar_corte_del_canje.php:22-27` fija el corte en **el día siguiente**.
   - Por eso `now < corte`, el canje queda cerrado y `GET /consultar/recuperar` da 404. Esa página no tiene `#folio`, así que `toBeFocused()` falla.
   - El comentario de la línea 102 del diff («Con el canje abierto o cerrado, la respuesta es una página con encabezado») es falso para el GET.
   - El plan exigía fijar el corte con el mecanismo que ya existe en el repo o, si no lo hay, usar `test.skip` con el motivo y anotarlo en `reporte.md`. No se hizo ninguna de las dos cosas. El mecanismo sí existe: `enLaAplicacion()` en `e2e/tests/tinker.ts:17`, que en CI corre `php artisan tinker`.

   **Corrección esperada**, al inicio de k2 y antes del `page.goto`:
   - Importar `enLaAplicacion` desde `./tinker`.
   - Guardar el valor anterior de la fila `ajustes` con `clave = 'consulta.canje.corte'`.
   - Fijar el corte en ayer con este PHP fijo, sin interpolar datos externos:
     ```
     DB::table("ajustes")->upsert([["clave"=>"consulta.canje.corte","valor"=>now("America/Santiago")->subDay()->format("Y-m-d"),"created_at"=>now(),"updated_at"=>now()]],["clave"],["valor","updated_at"]);
     Cache::forget("ajustes:consulta.canje.corte");
     ```
   - En un `try/finally` que envuelva el test entero, restaurar el valor anterior (o borrar la fila si no existía) y repetir `Cache::forget("ajustes:consulta.canje.corte")`. Sin esa restauración, el enlace «Recupéralo…» quedaría visible para las pruebas de contraste y axe de «consulta de folio» que corran después.
   - Reemplazar el comentario de la línea 102 por uno que diga que el test abre la ventana del canje y la restaura al final.

VEREDICTO: CAMBIOS
