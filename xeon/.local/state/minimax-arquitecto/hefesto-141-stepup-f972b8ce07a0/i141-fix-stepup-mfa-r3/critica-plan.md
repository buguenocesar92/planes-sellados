Revisé el plan contra el código. La mayoría de lo que afirma es correcto:

- **Tarea 1:**
  - `NombreDeCredencial.php:19,25-30` y `security_tagger.py:119,134-154` existen tal como se citan.
  - El dataset tiene 64 filas y la `false` final está en `:66`.
  - El dataset del test PHP está en `NombreDeCredencialTest.php:43-48` y el `parametrize` de Python en `:58`.
- **Tarea 2:**
  - El cuerpo actual de `comoTenant` está en `AlcanceDeTenantEmitter.php:138-151`.
  - La sentencia del middleware está en `:215`.
  - `emisoresInstalar` emite desde el emisor vivo (`ApoyoEmisores.php:120`), no desde el dorado, así que el rojo antes de tocar el emisor es real.
  - En el manifiesto solo cambia el hash de `Scopes/AlcanceDeTenant.php` (`manifest.json:42`), y no existe otro `AlcanceDeTenant.php` en `presets/`.
- **Tarea 3:**
  - La FK compuesta está en `0002_create_vet_atenciones_table.php:46`.
  - `## Sin publicar` está en `CHANGELOG.md:6` y la subsección de referencia en `:8`.
- **Listas esperadas:** las listas `LC_ALL=C sort` coinciden en orden y llevan el espacio final.

Objeciones:

1. **Hay un camino de la Tarea 2 sin test.** Es la rama donde el closure termina bien, restaurar falla y hay una transacción abierta. Las dos ramas `if ($conexion->transactionLevel() === 0)` del bloque literal son independientes. El `it` «dentro de una transacción…» solo cubre la rama del `catch` (el closure lanza). Si alguien quita esa condición en la rama de éxito y desconecta siempre, el cambio pasa los 8 tests: el `it` «si restaurar falla sin error previo…» usa nivel 0 y espera `disconnect` una vez, lo que también se cumple desconectando siempre. Pero ese cambio es justo el `Error` en `performRollBack` que el plan dice evitar.
   **Corrección:** agregar en `ComoTenantPostgresTest.php`, después del quinto `it`:
   ```php
   it('en PostgreSQL, dentro de una transacción, si restaurar falla sin error previo, no cierra la conexión y el fallo sale', function () {
       $estado = null;
       DB::partialMock()->shouldReceive('connection')->andReturn(
           comoTenantConexionPostgres('t-previo', 't-f', 't-previo', $estado, new RuntimeException('no pude restaurar'), desconecta: false, nivelTransaccion: 1),
       );

       expect(fn () => AlcanceDeTenant::comoTenant('t-f', fn () => 'ok'))->toThrow(RuntimeException::class, 'no pude restaurar');
   });
   ```
   Después, actualizar el conteo en tres lugares: Paso 2 («los siete `it`»), «Tests de aceptación» («los siete `it` «en PostgreSQL…»», nombrando este) y «Respuesta a la crítica».

2. **El rojo de la Tarea 2 puede salir rojo por la razón equivocada.** El comando usa `--filter "en PostgreSQL"` junto con `--fail-on-empty-test-suite`. Si el filtro de Pest con espacios no encuentra ningún test (Pest compara contra el nombre `__pest_evaluable_…`), el comando sale distinto de 0 con «No tests found» y queda registrado como rojo válido sin que se haya ejecutado ningún test. Además, el filtro no hace falta: los dos `it` de regresión pasan y los seis (siete, con la objeción 1) que fallan bastan para que el archivo completo salga con 1.
   **Corrección:** el rojo pasa a ser
   `~/bin/carga-segura i141r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php`
   (la misma cadena que el primer verde de la Tarea 2). En «Diagnóstico» 2, cambiar «el rojo se acota con `--filter`» por «el rojo corre el archivo completo».

3. **Hay un riesgo de seguridad sin declarar en M1.** Si restaurar falla dentro de una transacción por algo distinto de 25P02, el closure terminó bien y quien llama captura la excepción y hace `COMMIT`, entonces el `set_config(..., false)` queda confirmado en la sesión. En un worker de cola, que no pasa por `FijarTenantEnPostgres`, el siguiente job hereda ese `app.tenant_id` en la RLS. El scope de Eloquent sigue en `1 = 0` sin usuario, pero el query builder directo vería las filas de ese tenant. Es un caso raro, pero no está en «Fuera de alcance» ni en el PHPDoc.
   **Corrección:** agregar en «Fuera de alcance»:
   «- Si restaurar `app.tenant_id` falla dentro de una transacción que quien llama captura y confirma, el tenant de `comoTenant` queda en la sesión. Los workers de cola sin middleware lo heredan en la RLS (el query builder directo, no Eloquent). Se reporta a César.»
   No cambia código.

CRITICA: OBJECIONES
