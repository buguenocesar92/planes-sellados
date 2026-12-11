1. **Falta importar `Cliente` en `ExencionesTest.php`.** El test nuevo usa `Cliente::query()`, pero la instrucción de agregar `use Hefesto\Acceso\Tests\Fixtures\Cliente;` solo aparece para `TwoFactorAuthenticationTest.php`. Añade ese `use` también en `ExencionesTest.php` o usa el nombre totalmente cualificado.

2. **No se verifica el contrato de error de `identidad()`.** El test de id no escalar prueba que comparar no lance excepción, pero no que `identidad()` lance `InvalidArgumentException` ni que `marcar()` evite escribir una marca inválida. Añade esas aserciones. En `SesionSso::marcar()`, calcula primero la identidad —antes de escribir `sso` o `sso_mfa`— para que una excepción no deje marcas parciales ni conserve una cuenta anterior.

3. **La identidad propuesta aún puede colisionar entre tenants o conexiones.** Clase e id no distinguen dos registros de la misma clase e id alojados en conexiones o ámbitos de tenant distintos. El plan debe declarar que esa situación queda fuera de alcance y que clase+id identifica inequívocamente una cuenta, o añadir el discriminador del tenant/conexión a la identidad y cubrirlo con una prueba.

4. **El cambio del README queda demasiado abierto.** Actualmente afirma que `sso_mfa_cuenta` guarda solo el id. Indica expresamente reemplazar esa descripción por «clase del modelo e id» y actualizar la frase sobre qué cuenta fue acreditada por el IdP; así no queda documentación que contradiga el contrato nuevo.

No veo en el cambio descrito una ruta de SSRF ni entrada externa que habilite inyección; el riesgo relevante es la posible colisión de identidad señalada arriba.

CRITICA: OBJECIONES
