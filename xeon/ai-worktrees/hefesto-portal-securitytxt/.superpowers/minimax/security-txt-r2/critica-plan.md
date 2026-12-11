Reviso el plan contra el código. Ya leí el controlador, las rutas, el test, `config/sitio.php`, `Direccion` y `Creator.php`. Estas son mis conclusiones.

**Lo que está bien:**
- El diagnóstico del `use` que falta coincide con el código: `routes/sitio.php:63` usa `SecurityTxtController::class` y el `use` no está entre `:5-12`.
- La cita `Creator.php:642` (`@return static|null`, `?static` en `:645`) es correcta, y en `SecurityTxtController.php:122` no se comprueba el null.
- El literal suma 22 pruebas: 1+1+4+1+1+1+1+5+4+1+1+1.
- La línea mutada existe tal cual en `:127`.
- `config/sitio.php:107-111` ya cumple el punto 1 de «Cambio».

**Objeciones**

1. **El rojo de mutación del paso 5c puede salir rojo por un motivo equivocado.** Con `--rojo` basta cualquier salida ≠ 0. Si `--filter="último segundo"` no encuentra ninguna prueba, o si Pest no compara el filtro con la descripción y el acento queda transliterado en el nombre `__pest_evaluable_…`, la corrida puede salir ≠ 0 sin haber ejecutado el test, o salir 0 y dejar al constructor sin instrucciones. Así, la prueba de mutación no demuestra que el test detecta la mutación.
   **Corrección:** en el paso 5c, quitar `--rojo` y registrar
   `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php --filter="ultimo_segundo|último segundo"> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -ne 0 ] && grep -qE "Tests: +1 failed" <<<"$out" && grep -q "deja de publicarse" <<<"$out"` → 0.
   Así la verificación exige exactamente un fallo y que sea de ese test. Si da ≠ 0, el constructor restaura la línea, escribe `bloqueo.md` y PARA.

2. **No hay instrucción para cuando el verde del paso 4 no sale.** El diagnóstico dice «corregir lo que falle contra la especificación», pero los pasos solo prevén el `use`. Nunca hubo un verde que llegara a Pest, así que pueden fallar otras cosas. Por ejemplo, el caso «otro-host.test» puede chocar con un middleware de hosts confiables o de indexación, y el `Content-Type` lo puede reescribir un middleware del grupo `sitio`. Un constructor sin criterio propio podría tocar el test o archivos fuera de alcance.
   **Corrección:** agregar un paso 4a. Si el verde falla, solo se pueden editar `SecurityTxtController.php`, `config/sitio.php`, `routes/sitio.php` y `.env.example`, para cumplir la especificación de «Cambio». Hay un máximo de dos intentos, cada uno registrado con `verificar.sh`. Si la causa está en otro archivo o exige cambiar una aserción, se escribe `bloqueo.md` con la salida literal y PARA.

3. **Riesgo de caché más allá del vencimiento, sin evaluar ni probar.** El grupo `sitio` emite `Cache-Control: public` con ETag (lo dice el encabezado de `routes/sitio.php:19-28`). Un proxy o CDN puede seguir sirviendo un 200 con un `Expires` ya pasado durante el `max-age`, y eso contradice la decisión de fallar cerrado.
   **Corrección:** fijar en el controlador una cabecera `Cache-Control: no-store`, o un `max-age` que no pase del vencimiento, y agregar la aserción correspondiente. Como el test es literal, esto requiere re-sellar el plan con la aserción. Si se decide no hacerlo, declararlo explícitamente en «Fuera de alcance» con el motivo.

4. **Archivo temporal con nombre fijo en `/tmp` (paso 5a).** `/tmp/securitytxt-controlador.sha` es compartido entre sesiones paralelas, y el CLAUDE.md advierte de ellas. Otra corrida puede pisarlo, y entonces `sha256sum -c` comprobaría un hash ajeno.
   **Corrección:** usar la ruta de estado del slug, `~/.local/state/portal-securitytxt/securitytxt-controlador.sha`, tanto en 5a como en 5d.

5. **El paso 4b no dice qué hacer si PHPStan sigue fallando.** No hay criterio para un PHPStan focal ≠ 0 después de insertar el bloque (por ejemplo, `endOfDay()` o `now()->greaterThan` con tipos de Larastan).
   **Corrección:** agregar «Si PHPStan focal ≠ 0 tras el bloque, `bloqueo.md` con la salida literal y PARA; no agregar `@phpstan-ignore` ni baseline».

6. **El conteo de 18 tests con `getRoutes()` no tiene verificación.** El número es de una medición manual y nada en el plan lo comprueba. Si alguien agrega o quita tests, el constructor no sabe si eso es un problema.
   **Corrección:** quitar la cifra del criterio, o anteponer `test "$(grep -rlE "getRoutes\(\)" tests | wc -l)" -ge 18`.

CRITICA: OBJECIONES
