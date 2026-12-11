# Reporte parcial

- Tarea 3: `tests/Unit/RutValidoTest.php` recibió `uses(TestCase::class)`: la regla ahora llama a `__()` y un test Unit sin aplicación fallaba con «Target class [translator] does not exist». Desviación mínima del «sin tocarlos» del plan.
- Tarea 3: `lang/en/validation.php` password.* sin `:attribute` (el maestro `es` no lo lleva y la paridad de marcadores lo exige).
- Tarea 5: `HefestoPanel::departamento(?string)` y `PanelArcopPlugin::credencial(string, ?string)` solo aceptan `string` (límite del paquete, fuera de este repo): reciben `__('panel.…')`, evaluado al armar el panel, así que esos textos quedan en el locale por omisión del proyecto. `brandName` sí lleva closure.
- Tarea 5: se agregaron `Formato::DIA_CORTO` y `Formato::DIA_LARGO` para que los formatos `ddd D` / `dddd LL` no figuren como texto en duro en el escáner.
