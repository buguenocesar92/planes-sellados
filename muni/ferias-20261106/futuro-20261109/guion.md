# Guion — Ferias de Graneros: Lo que viene (actualizado 9 de noviembre de 2026, 17:00)

Voz: Kokoro `ef_dora`. 14 escenas. Texto narrado en `build/scenes.json` (campo `say`). Versión anterior (7-nov) en `../futuro/`.

1. **Ferias de Graneros** (Portada)
   Ferias de Graneros: lo que viene, actualizado el nueve de noviembre de dos mil veintiséis. Desde el siete de noviembre pasaron muchas cosas a producción. En este video resumimos lo que ya funciona, lo que se corrigió respecto de la versión anterior, lo que sigue pendiente y qué decisiones faltan.

2. **Inscripción del vecino** (1 · Ya en producción)
   Esto ya está en producción. Al confirmar su correo, el vecino recibe solo su cita de pago, con día y número de atención, en orden de confirmación y respetando el cupo de cada día. Cada RUT puede inscribirse una sola vez por feria, y solo se aceptan personas naturales. El formulario pide escribir el correo dos veces, sugiere correcciones, y exige aceptar las bases y declarar ser mayor de dieciocho años. Los vecinos de Graneros y La Compañía ven un aviso para que su trámite sea presencial. Y una feria terminada ya no recibe inscripciones. Además, el filtro antibots corregido quedó en producción el nueve de noviembre: el formulario siempre envía, mide cuánto demora el llenado, y el campo trampa ya no se autocompleta. Los vecinos de Graneros y La Compañía ven un aviso para que su trámite sea presencial.

3. **Apertura y cierre de inscripciones** (1 · Ya en producción)
   Para abrir las inscripciones, la feria debe estar lista y tener fecha de apertura y de cierre: el panel avisa qué falta. El botón Programar inscripciones reemplaza al antiguo interruptor, y desde el navegador solo se puede cerrar. El formulario funciona únicamente incrustado en el sitio municipal. Y existe un tope de inscripciones confirmadas, con lista de espera cuando se completa.

4. **Trabajo de los funcionarios** (1 · Ya en producción)
   Los funcionarios ya pueden rechazar una inscripción, y el vecino recibe un correo con el motivo. La lista de inscritos se muestra de a cincuenta, y el archivo exportado incluye la cita de pago. Se puede restaurar una versión anterior de la tarifa, renombrar un sector sin perder datos, y copiar una feria conservando las equivalencias de procedencia. Y en la venta rigen topes: tres puestos consecutivos por inscrito y un máximo por rubro.

5. **Seguridad de las cuentas** (1 · Ya en producción)
   En seguridad, el segundo factor se exige de verdad en el servidor: sin factor no hay sesión en la API. Desde el nueve de noviembre, cerca de las cinco y media de la tarde, las funciones administrativas también lo exigen. Dos de las cinco cuentas operativas ya tienen factor; las otras se enrolan al entrar. Se usa una app autenticadora o un mensaje de texto. Hay una pantalla para administrar la seguridad de la propia cuenta, y el inicio de sesión ofrece recuperar la contraseña. Cada administrador ve solo a los usuarios de su municipio, y cada rol tiene un único nombre en toda la interfaz. Todo esto corre sobre el plan Blaze de Firebase, con las funciones del servidor activas.

6. **Correcciones a la versión anterior** (2 · Lo que cambió)
   Algunas cosas que decíamos el siete de noviembre ya no son ciertas. Dijimos que el doble factor estaba apagado: hoy está exigido. Dijimos que las citas de pago no estaban operativas: hoy se asignan solas. Los formularios y las citas ya funcionan con la API. Y parte de lo que llamábamos fase dos, como el doble factor, ya pasó a producción.

7. **Venta en el servidor y reportes** (3 · Pendiente)
   Sobre la venta validada en el servidor y los reportes: las funciones quedaron operativas el nueve de noviembre, pasadas las cuatro de la tarde. Desde el ocho de noviembre respondían error cuatrocientos uno, porque su cuenta de servicio no tenía permiso para verificar App Check. Se le dio el rol Verificador de tokens de App Check. Falta decidir si la feria de diciembre vende con esa validación, que revisa precio, cupo y permisos antes de guardar. El modo estricto por municipio sigue apagado y sin fecha.

8. **Pase firmado, último aviso y duplicados** (3 · Pendiente)
   Hay tres cosas que hoy dependen del equipo técnico. El pase firmado del sitio municipal solo se registra, y todavía no se exige en la API. El correo de último aviso, para quien no confirmó, se envía solo con un comando. Y la fusión de inscripciones duplicadas también se hace por comando. Falta automatizarlas, sin fecha definida.

9. **Decisión: 1.100 inscripciones, 1.000 cupos** (3 · Pendiente)
   Hay un descalce por resolver. A pedido de la Municipalidad, el tope de inscripciones confirmadas es de mil cien, pero las citas de pago alcanzan para mil. Hay que decidir si se agregan cien cupos de pago o si se ajusta el tope. Mientras tanto, quien confirme con el cupo lleno queda en lista de espera.

10. **Seguridad y operación** (3 · Pendiente)
   En seguridad y operación: los secretos de producción de ferias quedaron cifrados con sops, como el resto de las islas, y se activaron el nueve de noviembre. Siguen pendientes una alerta de presupuesto mensual, la copia con recuperación a un punto en el tiempo, y cargar las cantidades reales de puestos de algunos sectores, que hoy son de ejemplo.

11. **Mejoras del panel, sin fecha** (3 · Pendiente)
   En el panel quedan mejoras, todas sin fecha. Una pantalla para editar los textos y correos de cada feria, que hoy se cambian por comandos. Configurar desde el panel las ferias normales, no solo los formularios sin feria. Un procedimiento para recuperar una cuenta cuyo teléfono se perdió. Y reglas más estrictas: contraseñas más largas y una duración máxima de sesión.

12. **Webpay: el feriante paga en línea** (4 · Futuro)
   En el futuro está Webpay. El objetivo es que el feriante pague su puesto en línea. Existe un ambiente de pruebas, pero sigue sin producción. Faltan las credenciales de Transbank en el gestor de secretos, una dirección pública segura y las pruebas completas. Una regla no se negocia: nunca se marca pagado desde el navegador. Solo el servidor consulta a Transbank, y solo si Transbank confirma, el pago queda registrado.

13. **Seguimos en Firebase Blaze** (5 · Plataforma)
   Sobre la plataforma, la decisión está tomada: Supabase se evaluó y se descartó el siete de noviembre. Seguimos en Firebase Blaze, sin migración. Seguimos cumpliendo la Ley de protección de datos y el decreto de accesibilidad. El autocompletado de direcciones con Google Maps sigue siendo opcional, y exige facturación, aviso de privacidad y visto bueno de Jurídica.

14. **Qué sigue, sin fechas** (6 · Cierre)
   En resumen: la inscripción, las citas, la apertura programada y el doble factor ya están en producción. Falta decidir el tope contra los cupos de pago y si la venta se valida en el servidor. Luego, automatizar el último aviso y los duplicados, y más adelante, Webpay. No hay fechas comprometidas. Gracias por su atención.

