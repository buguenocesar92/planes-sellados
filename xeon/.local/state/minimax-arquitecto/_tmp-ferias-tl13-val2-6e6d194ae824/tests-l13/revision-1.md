**Revisión ronda 1 — `tests-l13`: sin ítems de cambio.**

El diff coincide con el plan sellado y la evidencia de `verificacion.txt` es coherente con él. No ejecuté nada: contrasté el diff, los commits y los bloques de verificación.

**Alcance y commits**
- El diff contra `9fc2ed5` toca solo `tests/Feature/MfaProtegeAccionesTest.php` y `tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`. Nada de `app/`, `config/`, `routes/`, `composer.*` ni workflows.
- Hay dos commits, uno por archivo, con los mensajes exactos del plan (`fix(tests): …`), autor único y sin atribución a IA.

**Tarea 1 (MFA)**
- Los siete pasos del «Cambio» están textuales: los 2 `use`, el comentario «Tres cosas…» con el punto 3, el docblock y la firma con `$calls = []`, `$ruta = …match(...)`, `memo.route` con `uri` antes de `domain`, `'calls' => $calls` y los 3 tests nuevos.
- No se toca `memo.origin` y no se relaja ninguna aserción: siguen `assertRedirect(route('mfa.verify'))` y `assertOk()`.
- Los tests nuevos miden comportamiento real: sin segundo factor no hay otro código ni otra huella; con él, el redirect es exactamente `homePath()` y sigue habiendo una sola notificación; la contraprueba ve 2 notificaciones y huella distinta.
- Evidencia: rojo con los 3 fallos 404 esperados, verde 10/10, hashes 7/7 intactos, 10/10 esperados, 23/23 y 29/29 fuera de los `it(...)`, grep de prohibidos en 0 y Pint en verde.

**Tarea 2 (Exportes)**
- El `use`, el montaje previo de `$intercalada`, el `forgetInstance` con `try/finally` e `instance`, y el test-candado están textuales y en la posición pedida.
- No hay `new ValidatePanelOrigin` ni `forgetScopedInstances()`, y las aserciones y los dobles del candado quedan intactos.
- Evidencia: rojo con el único fallo esperado («en curso»), verde 16/16, hashes 14/14, 16/16, 46/46 y 48/48, grep en 0 y Pint en verde.

**Final**
- La suite de la base da 4 fallos, 60 saltados y 4746 verdes, y los rojos son exactamente los 4 del plan.
- La suite final da 60 saltados y 4754 verdes con salida 0, usando el mismo comando que el rojo.
- `sin-fallos-nuevos` reporta 4 agregados, 0 desaparecidos y 0 pasados a saltado; `exacto-clase` da 10 y 16.
- PHPStan sin errores, Pint en verde sobre los 2 archivos, `sha256sum -c` OK en ambos y los cuatro escáneres con 0 ALTO y 0 MEDIO (los BAJO son los que el plan anticipó).
- El working tree queda igual al inicial y no existe `bloqueo.md`.

**Seguridad**
- No hay secretos, inyección, IDOR ni SSRF: son solo tests.
- El acoplamiento a la clase `@internal` `ValidatePanelOrigin` es el riesgo que el plan aceptó, y queda vigilado por el test-candado.

**Observaciones (no bloquean)**
- De `verificacion.txt` leí completos los extremos y el tramo central con todos los bloques de las tareas. El interior de las dos salidas largas de Pest (aprox. líneas 201–5879 y 6140–11499) no lo leí línea a línea; me apoyo en sus resúmenes, que cuadran con `junit.py`.
- En local hay 60 saltados, frente a los 18 del CI. Es igual en la base y en el final, así que es entorno y no el cambio.
- Los dos commits están a 32 segundos uno del otro, es decir, se hicieron al final y no al cerrar cada tarea. El plan no fija el momento, el contenido por commit es correcto y no afecta la entrega.
- Es zona sensible: según el flujo, esta aprobación queda sujeta a `confirmar`.

VEREDICTO: APROBADO
