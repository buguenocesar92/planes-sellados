# Bloqueo security-txt-r2 — paso 4b (10-dic)

Pasos 1–4 en verde (registrados en verificacion.txt): `pest.sh` ejecutable; árbol con las 5 rutas; test llevado al
literal y rojo (22 failed, «Invalid route action: [SecurityTxtController]»); `use` agregado en `routes/sitio.php` y
verde (22 passed, 44 assertions).

Paso 4b: insertado el bloque `if ($fecha === null) { return null; }` exactamente como dice el plan. El PHPStan focal
sigue ≠ 0 (rc=1), por otra causa que el plan no previó:

```
 ------ ------------------------------------------------------------------- 
  Line   SecurityTxtController.php                                          
 ------ ------------------------------------------------------------------- 
  :133   Method App\Http\Controllers\Sitio\SecurityTxtController::expira()  
         should return Illuminate\Support\Carbon|null but returns           
         Carbon\Carbon|null.                                                
         🪪  return.type                                                    
 ------ ------------------------------------------------------------------- 
 [ERROR] Found 1 error
```

Línea 133: `return now()->greaterThan($vencimiento) ? null : $vencimiento;`. `$vencimiento` es
`$fecha->endOfDay()->setMicrosecond(0)`; PHPStan infiere `Carbon\Carbon` (no `Illuminate\Support\Carbon`) para la
cadena, aunque `$fecha` venga de `Illuminate\Support\Carbon::createFromFormat`.

Arreglos posibles (decide el arquitecto; el plan prohíbe ignores y baseline):
- cambiar el tipo de retorno de `expira()` a `?\Carbon\CarbonInterface` (o `?\Carbon\Carbon`), solo se usa en
  `texto()` para `->format(...)`;
- o importar `Carbon\Carbon` en lugar de `Illuminate\Support\Carbon` en el controlador.

Estado del árbol: sin commit. Cambios del constructor: test al literal, `use` en `routes/sitio.php`, bloque null en
el controlador. Pasos 5–7 y Tarea final sin hacer.
