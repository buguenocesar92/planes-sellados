## Revisión de la ronda 3 de seg-396-cedula: falta un cambio

Revisé el diff completo desde 8cf11cb1. La mayor parte está bien:

- **Tarea 1:** el diff de `e2e/android` deja esos archivos igual que en develop, y su verificación sale 0.
- **Aislamiento por sistema:** el filtro `where('sistema', (string) config('privacidad.sistema'))` coincide con lo que dice `SolicitudResource` en vendor. El test m1b compara byte a byte la fila del otro sistema y, de paso, demuestra que la medición también filtra; si no filtrara, la comprobación posterior revertiría la migración.
- **Clase `ContieneDatoDeCedula` y minimizador:** la limpieza ya no depende del método. Los tests m1c, m1d y m1e cubren lo que pide el plan.
- **JSON inválido:** el caso de `malformadas` hace abortar la migración (m1e) y el comando (k6), y el mensaje da solo el conteo.
- **Tarea 3:** el `Select` es nativo y obligatorio, usa el enum, y el `helperText` es el del plan, palabra por palabra. La bitácora guarda solo `tipo_documento`. Hay un test que rechaza un valor fuera del enum, y el subcomando `historicas` imprime solo el número.
- **Verificaciones:** el CI de GitHub sobre c6e183d tiene 17 de 17 checks en verde. `red-team-fuzzer` no da hallazgos altos ni medios, y `universal-pattern-detector` solo da 5 de severidad baja.
- **Seguridad:** no encontré secretos, SSRF ni IDOR.

El problema que queda:

1. **`app/Privacidad/ComprobacionDeEvidenciaDeCedula.php:78-89`: la medición sigue sin ver los RUN que no vienen como `run_hash`.**
   - **Qué está mal:** el punto 3 del diagnóstico del plan dice que una evidencia con las claves `run`, `rut`, `documento` o `numero_documento` «no aborta (`ComprobacionDeEvidenciaDeCedula.php:59-70`)». Este diff no lo resuelve. La condición nueva `! ContieneDatoDeCedula::en(...)` es lógica muerta: va unida con `||` a `! array_key_exists('run_hash', ...)`, y todo `run_hash` ya cumple `ContieneDatoDeCedula`. Por eso `conRunHash` y `runHashOtrosMetodos` siguen contando solo las filas con `run_hash` en el primer nivel.
   - **Consecuencia:**
     - la comprobación posterior de `MinimizadorDeEvidenciaDeCedula` (`:85`);
     - la fase `posterior` del comando (`ComprobarEvidenciaDeCedula.php:97`).

     Ninguna de las dos detecta que quedó en `privacidad_solicitudes` una evidencia con `rut`, `documento` o un RUN anidado. Si la limpieza falla con esas formas, la migración termina en verde aunque el RUN siga en la tabla. Eso contradice el objetivo del plan: que la cédula no quede en ningún destino.
   - **Corrección esperada:**
     - Contar como `conRunHash` (si el método es `cedula_presencial`) o como `runHashOtrosMetodos` (en otro caso) toda fila cuya `evidencia` cumpla `ContieneDatoDeCedula::en`. Es decir, quitar `|| ! array_key_exists('run_hash', $verificacion['evidencia'])`.
     - Agregar en `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php` un test que:
       - parta de una solicitud del sistema actual con evidencia `['rut' => '12.345.678-5']` y otra con `['registro' => ['obs' => '12345678-5']]`, sin `run_hash`;
       - compruebe que `medir()` informa 2 entre `conRunHash` y `runHashOtrosMetodos`;
       - y que, después de `rhcMigracion()->up()`, informa 0.

     El test debe fallar contra el código actual.

2. **`tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php:194`: el nombre del test c5 contradice lo que comprueba (menor).**
   - **Qué está mal:** el test sigue llamándose «c5: run_hash en otros métodos se informa aparte y no bloquea». Ahora comprueba que esos hashes se limpian y que quedan en 0.
   - **Corrección esperada:** renombrarlo a «c5: run_hash en otros métodos también se limpia». Solo cambia el nombre, no la aserción.

Una observación que no pido corregir, porque el plan dice «como hoy»: la minimización escribe `coincide_con_documento_registrado => true` también en métodos que no son `cedula_presencial` (lo fija el test m1c con `clave_unica`). Para esos métodos es una afirmación que nadie hizo. Conviene que César decida si se conserva el valor original.

VEREDICTO: CAMBIOS
