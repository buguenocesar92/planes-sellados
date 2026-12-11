# Guion — Ferias de Graneros: funcionalidades nuevas (9 de noviembre de 2026)

Voz: Kokoro `ef_dora`. 14 escenas. Texto narrado en `build/scenes.json` (campo `say`). Personajes ficticios.

1. **Ferias de Graneros** (Portada)
   Ferias de Graneros: funcionalidades nuevas, al nueve de noviembre de dos mil veintiséis. En este video repasamos lo que cambió en los últimos días: lo que ve el vecino al inscribirse, lo que hacen los funcionarios en el panel, la atención de Rentas el día del pago, y las mejoras de seguridad y de correo.

2. **Qué cambió, en una mirada** (Resumen)
   Estas son las novedades. El formulario del vecino es más claro y cuida mejor los datos. Al confirmar su correo, la persona recibe sola su cita de pago. Los funcionarios programan la apertura de inscripciones y pueden rechazar con aviso por correo. Y se reforzó la seguridad de las cuentas y el envío de correos. Veamos cada parte.

3. **El formulario de inscripción** (Para el vecino)
   Empecemos por el vecino. Imaginemos a Carlos, que vive en Rengo y quiere un puesto en la feria. Entra a la página de ferias del sitio de la municipalidad, porque el formulario ya solo funciona ahí. Escribe su correo dos veces, para no equivocarse, y si hay un error de tipeo, el formulario sugiere la corrección. Marca que leyó las bases y que es mayor de dieciocho años, y envía. El campo del RUT ahora permite corregir mientras se escribe.

4. **Reglas de la inscripción** (Para el vecino)
   Hay reglas nuevas. Las ferias son para personas naturales: si una empresa intenta inscribirse, el sistema le pide usar un RUT personal. Cada RUT puede inscribirse una sola vez por feria; si lo repite, la segunda inscripción queda aparte, como duplicada. Los vecinos de Graneros y de La Compañía ven un aviso: su inscripción es presencial, en la Oficina de Fomento Productivo o en la Delegación de La Compañía. Y cuando una feria ya terminó, no recibe ni confirma inscripciones.

5. **Si no te llega el correo** (Para el vecino)
   Después de enviar, aparece el mensaje: revisa tu correo. Si no llega, conviene mirar la carpeta de correo no deseado. El enlace de confirmación vale cuarenta y ocho horas. Si alguien no confirmó a tiempo, el equipo técnico puede enviarle un último aviso con un plazo nuevo. Y si el cupo de inscripciones de la feria se completa, quien confirma después queda en lista de espera, y la municipalidad lo contacta si se libera un lugar.

6. **Confirmo y recibo mi cita de pago** (Confirmación y cita)
   Carlos abre su correo y confirma. Al instante recibe un segundo correo con su inscripción, el día que debe ir a pagar y su número de atención. Antes no ocurría solo. La cita se asigna en orden de confirmación: cada día tiene un cupo, en esta feria doscientos, y cuando se llena, las siguientes personas pasan al día que sigue. El correo trae además el comprobante en PDF, con la fecha y el número de atención.

7. **Si la cita no se pudo asignar** (Confirmación y cita)
   Si por algún motivo la cita no alcanza a asignarse al confirmar, la inscripción igual queda confirmada. La cita se asigna después, desde el panel, con la opción Asignar citas, y el vecino la recibe por correo. Un funcionario también puede cambiar la cita de una persona. Lo que la ficha del correo aún no confirma es si el aviso sale también al cambiarla a mano; eso está por verificar.

8. **Programar las inscripciones** (Para funcionarios)
   Pasemos a los funcionarios. Marta, administradora, ya no abre las inscripciones con un interruptor. Entra a Programar inscripciones. Si a la feria le falta algo, como las fechas de pago o la ubicación, el sistema se lo dice y le muestra dónde corregirlo. Cuando la feria está lista, elige cuándo abre y cuándo cierra, en hora de Chile. Desde el navegador solo se puede cerrar de inmediato; abrir exige haber programado.

9. **Rechazar con aviso, y la lista de inscritos** (Para funcionarios)
   Si Marta rechaza una inscripción, el sistema le pide el motivo y se lo envía por correo a la persona. Si el correo falla, puede reenviarlo. Las inscripciones repetidas se ven aparte, con la opción Mostrar duplicadas. La lista de inscritos ahora se muestra de a cincuenta, lo que la hace más rápida, y el archivo exportado incluye la cita de pago de cada persona, y las respuestas del formulario se ven en el detalle.

10. **Citas, tarifas y topes** (Para funcionarios)
   Tomás, administrador general, define los días de pago. El generador cuenta solo los días hábiles y se salta los feriados. Fija el cupo por día, el horario y el lugar, y guarda. También se puede restaurar una versión anterior de la tarifa, renombrar un sector sin perder datos, y copiar una feria conservando las equivalencias de procedencia. En la venta de puestos rigen topes: tres puestos seguidos por inscrito y un máximo por rubro. En el servidor, la aplicación de esos topes está por confirmar.

11. **Seguridad de la cuenta** (Para funcionarios)
   En seguridad, quien olvida su contraseña puede pedir un enlace desde el inicio de sesión. Hay una pantalla nueva, Seguridad de la cuenta, donde cada persona ve, agrega y quita su segundo factor: una app autenticadora, que es lo recomendado, o un mensaje de texto. Para quitar un factor hay que escribir la contraseña otra vez. Cada rol tiene un solo nombre en toda la interfaz, y cada administrador ve solo a las personas de su municipio.

12. **El día del pago** (Para Rentas)
   Ahora, Rentas. Elena, de Rentas, recibe a Carlos el día de su cita. Con la cédula y el comprobante ve la fecha y el número de atención, y lo atiende en orden. En el panel, la lista de inscritos muestra la columna Cita de pago, con el día y el número. Si va otra persona en su lugar, debe llevar un poder simple firmado y una fotocopia de la cédula. El sistema entrega los datos; cómo se organiza la fila en terreno lo define Rentas.

13. **Mejoras del 9 de noviembre** (Seguridad y correo)
   Dos mejoras del nueve de noviembre. Primera: el filtro contra robots descartaba por error algunas inscripciones reales, por ejemplo cuando el reloj del teléfono iba adelantado, y la persona veía el mensaje de éxito sin que nada se guardara. Ahora el servidor decide por el tiempo que tarda el llenado, y el cambio ya está en producción. El ajuste del propio formulario se estaba desplegando y está por confirmar. Segunda: el buzón desde donde salen los correos alcanzó su límite diario y algunos correos rebotaron. Se amplió el límite, y los afectados se reenviaron.

14. **Resumen y qué sigue** (Cierre)
   En resumen: el vecino se inscribe con un formulario más claro y recibe su cita de pago al confirmar. Los funcionarios programan la apertura, rechazan con aviso y cuentan con topes y más seguridad. Rentas atiende por número de atención. Y el correo y el filtro antibots quedaron corregidos. Lo marcado como por confirmar se verificará antes de darlo por cerrado. Gracias por su atención.

