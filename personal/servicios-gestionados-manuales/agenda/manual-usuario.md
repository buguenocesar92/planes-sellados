# Agenda (Hefesto) — Catálogo funcional y manual de usuario

> **Qué es:** Agenda es el servicio de Hefesto para que los clientes de una pyme reserven hora por internet y para que la pyme lleve su calendario de citas en un solo lugar.
> **Sus frentes:** (1) una página pública de reservas, (2) un panel interno para el equipo de la pyme.
> **Quiénes lo usan:** el cliente que reserva, el profesional que atiende, la persona de recepción y quien administra la pyme.
>
> Agenda funciona con Easy!Appointments, software libre bajo GPL-3.0. Hefesto no está afiliado a Easy!Appointments.

## Nota inicial: qué tan verificado está este documento

- **Nada se probó en vivo.** No se levantó el servicio, no se hizo ninguna reserva ni se envió ningún correo. El propio kit de Hefesto declara que sus archivos solo se revisaron de forma estática y que las pruebas de aceptación siguen pendientes.
- Los nombres de pantallas, botones y mensajes se copiaron **del archivo de idioma español y de las pantallas del código público de Easy!Appointments, versión 1.6.0** (la que fija el kit). Se transcriben tal cual, incluso cuando la traducción original es poco natural o trae una errata (por ejemplo, el botón «Mostar» o el mensaje «Cita guardado exitosamente»).
- Lo que no se pudo confirmar va marcado **«[sin verificar]»**.
- El servicio **todavía no está disponible**. La contratación en un clic, el ingreso con cuenta Hefesto y los respaldos automáticos son diseño. Todo lo que depende de eso va marcado **«[según diseño, aún no construido]»**.
- Todos los nombres, correos y datos de ejemplo son ficticios.
- No hay precio definido: donde haría falta, dice «[precio por definir]».

**Convención de cada tarea:** *Qué es* (para qué sirve) · *Pasos* (lo que hace la persona, con el nombre que ve en pantalla entre comillas) · *El sistema confirma* (lo que aparece al terminar) · *Quién* (quién hace esa tarea).

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es **Barbería y Peluquería Los Aromos**, un local ficticio de Rancagua con dos sillones.

- **Camila Rojas** — clienta · foto: `demo/assets/camila.png` · Trabaja en horario de oficina y quiere reservar hora de noche, desde el teléfono, sin llamar a nadie. Correo: camila.rojas@ejemplo.cl
- **Matías Fuentes** — barbero (en el sistema, «Proveedor») · foto: `demo/assets/matias.png` · Quiere saber a quién atiende hoy y que nadie le agende encima de su hora de almuerzo. Correo: matias.fuentes@ejemplo.cl
- **Rosa Díaz** — recepcionista (en el sistema, «Secretarios/as») · foto: `demo/assets/rosa.png` · Contesta el teléfono y el mesón; agenda, mueve y cancela horas de los profesionales que tiene a cargo. Correo: rosa.diaz@ejemplo.cl
- **Patricia Soto** — dueña y administradora (en el sistema, «Administradores») · foto: `demo/assets/patricia.png` · Define servicios, horarios y quién entra al sistema. Responde cuando un cliente pide ver o borrar sus datos. Correo: patricia.soto@ejemplo.cl

> **Indicación para cada retrato (si se generan aparte):** rostro ficticio generado por IA, expresión amable, fondo neutro, tipo foto carnet. Camila: mujer de unos 30 años. Matías: hombre de unos 25. Rosa: mujer de unos 50. Patricia: mujer de unos 40. Un solo retrato por personaje, reutilizado en todos los videos y manuales. Nunca la cara de una persona real.

**Cómo llama el sistema a cada uno.** En pantalla vas a leer «Proveedor» donde tú dirías «profesional», y «Secretarios/as» o «Asistente» donde dirías «recepcionista». Este manual usa la palabra de la pantalla cuando nombra un botón y la palabra corriente cuando explica.

---

# El recorrido de un caso (de punta a punta)

Es martes en la noche. **Camila** abre desde su teléfono la página de reservas de Los Aromos. Elige el servicio «Corte de pelo» y a **Matías** como profesional, mira el calendario, toma el jueves a las 18:30, escribe su nombre, correo y teléfono, y confirma. La pantalla le dice «Su cita ha sido registrada exitosamente» y le llega un correo con el detalle, un archivo para guardarla en su calendario y un enlace para cambiarla o cancelarla.

En el mismo momento, a **Matías** le llega un correo que dice «Se ha agendado una nueva cita en su calendario.» A **Rosa**, que tiene a Matías a cargo, le llega el mismo aviso, y a **Patricia** también, porque es administradora.

El miércoles, Camila se da cuenta de que el jueves no alcanza. Abre el enlace del correo, mueve la hora al viernes y pulsa «Actualizar». Matías, Rosa y Patricia reciben el aviso «Se han modificado los detalles de la cita.»

El viernes en la mañana **Rosa** abre el «Calendario», ve la agenda de Matías y, cuando un cliente llama por teléfono, le agenda una hora ella misma desde el panel. Matías avisa que el sábado sale más temprano: Rosa le marca ese tramo como «No disponible» y la página pública deja de ofrecer esas horas.

Camila llega, se atiende, y Rosa cambia el estado de la cita.

Un mes después, Camila escribe a la barbería: quiere que borren sus datos. **Patricia** entra a «Clientes», busca a Camila, revisa lo que hay guardado y pulsa «Eliminar». Con eso se borran sus datos y sus citas del sistema. Patricia le responde a Camila que está hecho.

Ese es el sistema completo: **lo que el cliente reserva en la página pública aparece en el calendario del profesional; la recepción lo gestiona; la administración define las reglas y responde por los datos.**

---

# Parte 1 · La página pública de reservas (lo que ve el cliente)

No se necesita cuenta ni contraseña para reservar.

## 1.1 Abrir la página de reservas
- **Qué es / para qué:** Es la puerta de entrada. La pyme comparte un enlace (en su Instagram, su WhatsApp, su sitio web) y cualquiera puede pedir hora.
- **Pasos:**
  1. Abre el enlace que te dio el local.
  2. Si aparece el aviso «Esta web utiliza cookies para asegurarte una mejor experiencia.», acéptalo para seguir (solo aparece si el local lo activó).
- **El sistema confirma:** Ves el nombre del local arriba y el primer paso: «Seleccione Servicio y Proveedor». Al pie de la página se lee «Powered By Easy!Appointments».
- **Quién:** Cualquier persona (Camila).
- **Qué pasa si…**
  - …el local no ha cargado servicios o profesionales: aparece «No hay servicios disponibles» con el texto «Actualmente no hay servicios ni proveedores disponibles para reservar. Por favor, vuelva más tarde o contáctenos para obtener ayuda.»
  - …el local pausó las reservas: aparece el mensaje que el local haya escrito para ese caso.

## 1.2 Elegir el servicio y el profesional
- **Qué es / para qué:** Decides qué te vas a hacer y con quién.
- **Pasos:**
  1. En «Servicio», elige uno de la lista. Verás su duración, su precio (si el local lo informó) y su descripción.
  2. En «Proveedor», elige al profesional. Si el local lo permite, puedes elegir «Cualquier Proveedor» y el sistema te muestra las horas de quien esté libre.
  3. Pulsa «Siguiente».
- **El sistema confirma:** Pasa al paso «Seleccione fecha y hora de cita».
- **Quién:** Cualquier persona.
- **Importante:** el precio que aparece es informativo. Agenda **no cobra** ni recibe pagos.

## 1.3 Elegir la fecha y la hora
- **Qué es / para qué:** El calendario muestra solo las horas que de verdad están libres para ese profesional y ese servicio.
- **Pasos:**
  1. Toca un día en el calendario.
  2. Elige una de las horas disponibles.
  3. Si estás en otro país o región, revisa «Zona horaria».
  4. Pulsa «Siguiente».
- **El sistema confirma:** Pasa al paso «Ingrese su información».
- **Quién:** Cualquier persona.
- **Qué pasa si…**
  - …ese día no hay horas: «No hay horarios disponibles para una cita en la fecha seleccionada. Por favor, elija otra fecha.»
  - …pulsas «Siguiente» sin elegir hora: «Por favor, seleccione un horario para la cita antes de continuar.»
  - …quieres una hora para dentro de un rato: el local puede exigir una anticipación mínima; las horas demasiado cercanas no se ofrecen.
  - …quieres una hora para muy adelante: el local puede fijar un límite de días hacia el futuro.

## 1.4 Ingresar tus datos
- **Qué es / para qué:** El local necesita saber quién eres y cómo avisarte.
- **Pasos:**
  1. Completa los campos que aparezcan. Los posibles son «Nombre», «Apellido», «Correo electrónico», «Número de teléfono», «Domicilio», «Ciudad», «Código postal» y «Notas». El local decide cuáles se muestran y cuáles son obligatorios (los obligatorios llevan un asterisco rojo). También puede agregar hasta cinco preguntas propias.
  2. Si quieres, marca «Recordar mi información» («Guarde sus datos para una reserva más rápida la próxima vez.»). Los datos quedan guardados en tu propio navegador.
  3. Pulsa «Siguiente».
- **El sistema confirma:** Pasa al paso «Confirme la cita».
- **Quién:** Cualquier persona.
- **Qué pasa si…**
  - …el correo está mal escrito: «Dirección de E-mail inválida».
  - …el teléfono no es válido: «Número de teléfono no válido.»
- **Consejo de privacidad:** en «Notas» escribe solo lo necesario para la atención. No pongas información de salud ni datos delicados.

## 1.5 Confirmar la cita
- **Qué es / para qué:** Revisas todo antes de dejarlo agendado.
- **Pasos:**
  1. Revisa a la izquierda los datos de la cita y a la derecha tus datos.
  2. Si aparecen, marca «He leido y estoy de acuerdo con Términos y Condiciones.» y «He leido y estoy de acuerdo con Política de Privacidad.» Puedes abrir cada texto antes de aceptar.
  3. Si aparece una verificación, complétala: puede ser un código «CAPTCHA» para copiar, o un botón «Haga clic para verificar que es humano».
  4. Pulsa «Confirmar».
- **El sistema confirma:** Una pantalla con «Su cita ha sido registrada exitosamente», «Se le ha enviado un correo electrónico con los detalles de la cita.» y «Por favor, verifique su carpeta de correo no deseado si el correo no llega dentro de unos minutos.» Debajo, el botón «Ir a la página para agendar».
- **Quién:** Cualquier persona.
- **Qué pasa si…**
  - …otra persona tomó esa hora mientras llenabas el formulario: «La cita requerida desafortunadamente no está disponible. Por favor seleccione una hora diferente para su cita.»
  - …ya tienes una cita en ese mismo horario: «Este cliente ya tiene una cita durante el período de reserva solicitado.»
  - …el código de verificación está mal: «Verificación de CAPTCHA fallida, por favor intentelo nuevamente.»
  - …no llega el correo: revisa correo no deseado. Si el local desactivó los avisos a clientes, no se envía ninguno; la cita queda agendada igual.

## 1.6 Guardar la cita en tu calendario
- **Qué es / para qué:** Para que no se te olvide. **Agenda no manda recordatorios** el día anterior; el recordatorio lo pone tu propio calendario.
- **Pasos (dos caminos):**
  1. En el correo de confirmación viene adjunto un archivo llamado `invitation.ics`. Ábrelo y tu calendario (del teléfono o del computador) te ofrece guardar la cita.
  2. Si el local lo activó, en la pantalla de confirmación aparece el botón «Agregar a Google Calendar».
- **El sistema confirma:** La cita queda en tu calendario personal.
- **Quién:** Cualquier persona.

## 1.7 Cambiar la fecha o la hora de tu cita
- **Qué es / para qué:** Reagendar sin llamar.
- **Pasos:**
  1. Abre el correo de confirmación y entra al enlace de la cita («Enlace a la cita»).
  2. Se abre la misma página de reservas, con tu cita cargada. Cambia lo que necesites (servicio, profesional, día, hora o tus datos).
  3. En el último paso pulsa «Actualizar».
- **El sistema confirma:** La pantalla de cita registrada, y un correo nuevo con el asunto «Se han modificado los detalles de la cita.»
- **Quién:** El cliente que reservó.
- **Qué pasa si…**
  - …falta muy poco para la cita: «No es posible modificar la cita.» El local define con cuánta anticipación se puede cambiar o cancelar. En ese caso, llama al local.
  - …la cita ya no existe: «No se encontró la cita» y «La cita que usted busca ya no se encuentra en la base de datos del sistema.»
- **Cuidado:** quien tenga ese enlace puede cambiar o cancelar la cita. No lo reenvíes.

## 1.8 Cancelar tu cita
- **Qué es / para qué:** Liberar la hora para que otra persona la pueda tomar.
- **Pasos:**
  1. Abre el enlace de la cita desde el correo.
  2. Arriba verás una franja con el texto «Presione el botón "Cancelar" para eliminar la cita de la agenda de la empresa.» y el botón «Eliminar». Púlsalo.
  3. Escribe el motivo cuando te lo pida y confirma [sin verificar: texto exacto de esa ventana en la página pública].
- **El sistema confirma:** La pantalla «Cita cancelada» con «Su cita ha sido cancelada exitosamente». Llega un correo «Cita cancelada» a ti, al profesional y al equipo del local, con el motivo («Razón»).
- **Quién:** El cliente que reservó.
- **Qué pasa si…** falta muy poco para la cita: aplica el mismo límite de la tarea 1.7.

## 1.9 Borrar tus datos personales por tu cuenta
- **Qué es / para qué:** Que el local deje de tener tus datos, sin tener que escribirle a nadie. **Solo está disponible si el local activó esta opción.**
- **Pasos:**
  1. Abre el enlace de la cita desde el correo.
  2. Debajo de la franja de cancelación aparece otra, en rojo, con el texto «Borrar toda la información personal del sistema.» y un botón «Eliminar». Púlsalo.
  3. Confirma en la pregunta «¿Estás seguro que quieres borrar tu información personal? Esta acción no se puede deshacer.»
- **El sistema confirma:** Se borran tu ficha de cliente y tus citas en ese local [sin verificar: pantalla exacta que se muestra al terminar].
- **Quién:** El cliente que reservó.
- **Qué pasa si…**
  - …no ves la franja roja: el local no activó la opción. Pide el borrado directamente al local (ver Parte 9).
  - …ya no tienes el correo: pide el borrado directamente al local.
  - …lo intentas muchas veces seguidas: el sistema te bloquea por unos minutos.

## 1.10 Cambiar el idioma de la página
- **Qué es / para qué:** La página puede mostrarse en otro idioma.
- **Pasos:** Al pie de la página, toca la etiqueta con el nombre del idioma y elige otro.
- **El sistema confirma:** La página se recarga en el idioma elegido.
- **Quién:** Cualquier persona.

---

# Parte 2 · Entrar al panel (el equipo del local)

> **Cómo se crea tu cuenta.** La idea es que, al contratar Agenda, el sistema cree tu cuenta y te envíe un enlace para definir tu contraseña **[según diseño, aún no construido]**. Hoy las cuentas las crea a mano quien instala el servicio.
>
> **No hay ingreso único.** Agenda usa su propio nombre de usuario y contraseña. **No** se entra con la cuenta Hefesto ni con Google. Es una limitación de la edición libre del programa, no un pendiente.

## 2.1 Iniciar sesión
- **Qué es / para qué:** Entrar al panel interno.
- **Pasos:**
  1. Abre la dirección del panel (o el botón «Iniciar sesión» al pie de la página de reservas, si el local lo dejó visible).
  2. Escribe tu «Nombre de usuario» y tu «Contraseña».
  3. Pulsa «Iniciar sesión».
- **El sistema confirma:** Entras al «Calendario». Arriba ves el menú con las áreas que te corresponden.
- **Quién:** Profesional, recepción, administración.
- **Qué pasa si…**
  - …los datos están mal: «El inicio de sesión falló. Por favor, ingrese las credenciales correctas e inténtelo nuevamente.»
  - …entras a una dirección del panel sin sesión: «¡Bienvenido! Usted deberá iniciar sesión para ver las páginas de gestión interna.»
  - …intentas abrir un área que no te corresponde: «Sin permisos» · «Usted no posee los permisos necesarios para ver esta página. Por favor, navegue hacia otra sección.»

## 2.2 Recuperar la contraseña
- **Qué es / para qué:** Volver a entrar si la olvidaste.
- **Pasos:**
  1. En la pantalla de ingreso pulsa «¿Olvidó su contraseña?».
  2. Escribe tu nombre de usuario y tu correo («Escriba su nombre de usuario y dirección de correo electrónico para recibir un enlace de restablecimiento de contraseña.»).
  3. Pulsa «Enviar enlace de restablecimiento».
  4. Abre el correo «Solicitud de restablecimiento de contraseña» y entra al enlace. Tienes una hora («Este enlace caducará en 1 hora.»).
  5. Escribe tu contraseña nueva y guarda.
- **El sistema confirma:** Primero, «Si existe una cuenta con las credenciales proporcionadas, se ha enviado un enlace de restablecimiento de contraseña a su correo electrónico.» Al terminar, «Su contraseña ha sido restablecida correctamente. Será redirigido a la página de inicio de sesión.»
- **Quién:** Profesional, recepción, administración.
- **Qué pasa si…**
  - …el enlace venció: «El enlace de restablecimiento de contraseña no es válido o ha caducado. Por favor, solicite uno nuevo.»
  - …no recuerdas tu nombre de usuario: pídeselo a quien administra (Patricia lo ve en «Usuarios»).

## 2.3 Cerrar sesión
- **Qué es / para qué:** Salir, sobre todo en un computador compartido del mesón.
- **Pasos:** Arriba a la derecha, abre el menú con tu nombre y pulsa «Cerrar sesión».
- **El sistema confirma:** «Usted ha cerrado su sesión exitosamente. Haga clic en uno de los siguientes botones para navegar hacia otra página.»
- **Quién:** Profesional, recepción, administración.

---

# Parte 3 · El calendario (el trabajo de todos los días)

## 3.1 Ver la agenda
- **Qué es / para qué:** Saber quién viene, a qué hora y con quién.
- **Pasos:**
  1. Entra a «Calendario».
  2. En el selector de arriba a la izquierda, elige un profesional o un servicio («Seleccionar un proveedor o un servicio y ver las citas en el calendario.»).
  3. Cambia entre «Hoy», «Día», «Semana» y «Mes».
  4. Si prefieres ver a varios profesionales lado a lado, cambia a la vista «Tabla»; para volver, «Predeterminado».
  5. Haz clic en una cita para ver su detalle.
- **El sistema confirma:** Las citas aparecen como bloques de color. Los tramos «Pausa» y «Fuera de la oficina» se ven marcados.
- **Quién:** Profesional (su propia agenda), recepción (los profesionales que tiene a cargo), administración (todo). [sin verificar: alcance exacto de lo que ve cada rol con los permisos de fábrica]
- **Traspaso:** aquí aparece, sin que nadie haga nada, lo que el cliente reservó en la página pública.

## 3.2 Agendar una cita desde el panel
- **Qué es / para qué:** Para el cliente que llama por teléfono, escribe por WhatsApp o llega al mesón.
- **Pasos:**
  1. En «Calendario», abre el botón de agregar y elige «Cita» [sin verificar: rótulo del botón; en el código es un botón con ícono «+»]. También puedes hacer clic en un espacio libre del calendario.
  2. En «Detalles de la cita», elige «Servicio» y «Proveedor», y ajusta «Fecha y hora de inicio» y «Fecha y hora final».
  3. Si corresponde, completa «Ubicación», «Estado» y «Notas».
  4. En «Detalles del cliente»: pulsa «Seleccionar» y escribe para buscar a un cliente que ya existe («Tipee para filtrar clientes.»), o pulsa «Nuevo» y completa «Nombre», «Apellido», «Correo electrónico» y «Número de teléfono».
  5. Pulsa «Guardar».
  6. El sistema pregunta «¿Desea notificar al cliente sobre esta nueva cita?». Elige «Sí» o «No».
- **El sistema confirma:** «Cita guardado exitosamente» y la cita aparece en el calendario.
- **Quién:** Recepción, profesional, administración.
- **Qué pasa si…**
  - …el profesional ya tiene otra cita a esa hora: «El proveedor seleccionado ya tiene otra cita en ese horario. Por favor, seleccione un horario o proveedor diferente.» y luego «¿Desea continuar de todos modos?». Con «Continuar» la guardas igual (queda doble).
  - …la hora de inicio queda después de la de término: «La fecha del inicio es posterior a la fecha del final».
  - …quieres agendar fuera del horario de trabajo: desde el panel se puede; es la página pública la que no lo ofrece.

## 3.3 Cambiar una cita
- **Qué es / para qué:** Mover la hora, cambiar de profesional o corregir un dato.
- **Pasos (dos caminos):**
  1. **Arrastrando:** toma la cita en el calendario y suéltala en el nuevo horario. Aparece «Cita actualizada exitosamente» con la opción «Deshacer».
  2. **Editando:** haz clic en la cita, pulsa «Editar», cambia lo necesario en «Editar cita» y pulsa «Guardar».
  3. El sistema pregunta «¿Desea enviar una notificación sobre este cambio?». Elige «Sí» o «No».
- **El sistema confirma:** «Cita actualizada exitosamente» o «Se han guardado exitosamente los cambios en la cita». Si elegiste avisar, sale el correo «Se han modificado los detalles de la cita.»
- **Quién:** Recepción, profesional, administración.
- **Qué pasa si…** no tienes permiso: «Usted no posee los permisos necesarios para editar citas.»

## 3.4 Cambiar el estado de una cita
- **Qué es / para qué:** Dejar anotado en qué va la cita.
- **Pasos:**
  1. Haz clic en la cita y pulsa «Editar».
  2. En «Estado», elige uno de la lista.
  3. Pulsa «Guardar».
- **El sistema confirma:** «Cita actualizada exitosamente». El estado también aparece en los correos de la cita.
- **Quién:** Recepción, profesional, administración.
- **Ojo:** de fábrica, la lista viene **en inglés**: «Booked», «Confirmed», «Rescheduled», «Cancelled», «Draft». Quien administra puede cambiarla por palabras propias (tarea 7.13). El estado es solo una etiqueta: poner «Cancelled» **no** libera la hora ni avisa a nadie. Para liberar la hora hay que eliminar la cita (3.5).

## 3.5 Eliminar (cancelar) una cita desde el panel
- **Qué es / para qué:** Cuando el cliente avisa por teléfono que no viene, o el local debe suspender.
- **Pasos:**
  1. Haz clic en la cita y pulsa «Eliminar».
  2. En «Eliminar cita», escribe el motivo («Por favor, ingrese una razón para borrar la cita:»).
  3. El sistema pregunta «¿Desea notificar al cliente sobre la cancelación de la cita?». Elige «Sí» o «No».
- **El sistema confirma:** La cita desaparece del calendario y la hora vuelve a estar disponible en la página pública. Si elegiste avisar, sale el correo «Cita cancelada» con la «Razón».
- **Quién:** Recepción, profesional, administración.
- **Cuidado:** la cita eliminada no queda en ningún historial. Si necesitas llevar la cuenta de las inasistencias, usa un estado (3.4) en vez de eliminarla.

## 3.6 Bloquear horas de un profesional («No disponible»)
- **Qué es / para qué:** Una hora al dentista, una salida temprano, un trámite. «El proveedor no podrá aceptar nuevas citas cuando se encuentre como No disponible.»
- **Pasos:**
  1. En «Calendario», abre el botón de agregar y elige «No disponible».
  2. En «Nuevo periodo No disponible», elige el profesional, el inicio, el final y, si quieres, una nota.
  3. Pulsa «Guardar».
- **El sistema confirma:** «Periodo No disponible guardado exitosamente». El tramo aparece bloqueado y la página pública deja de ofrecerlo.
- **Quién:** Profesional (el suyo), recepción, administración.
- **Para quitarlo:** haz clic en el bloqueo y pulsa «Eliminar» («Eliminar periodo No disponible»).

## 3.7 Definir un día con horario distinto («Excepción al plan de trabajo»)
- **Qué es / para qué:** Un sábado que sí se trabaja, o un día en que se abre en otro horario.
- **Pasos:**
  1. En «Calendario», abre el botón de agregar y elige «Excepción al plan de trabajo».
  2. Elige el profesional, la fecha y las horas de inicio y término de ese día, con sus descansos. Para dejar el día cerrado, márcalo como no laborable («Este proveedor no está disponible en el día seleccionado.»).
  3. Pulsa «Guardar».
- **El sistema confirma:** [sin verificar: el mensaje de guardado. En el archivo de idioma, el texto asociado a guardar una excepción dice «Plan de trabajo eliminado exitosamente.», lo que parece un error de traducción.]
- **Quién:** Solo administración (para los demás la opción aparece deshabilitada).

## 3.8 Recargar el calendario
- **Qué es / para qué:** Ver las reservas que entraron mientras tenías la pantalla abierta.
- **Pasos:** Pulsa el botón de recargar («Cargar nuevamente citas del calendario.»).
- **El sistema confirma:** El calendario se actualiza.
- **Quién:** Profesional, recepción, administración.

---

# Parte 4 · Clientes

La ficha del cliente se crea sola la primera vez que alguien reserva. No hay que digitarla.

## 4.1 Buscar a un cliente y ver su historial
- **Qué es / para qué:** Saber quién es, cómo contactarlo y cuándo ha venido.
- **Pasos:**
  1. Entra a «Clientes».
  2. Escribe nombre, correo o teléfono en el buscador y pulsa el botón de filtrar.
  3. Haz clic en el cliente.
- **El sistema confirma:** A la derecha ves sus «Detalles» y, debajo, la lista «Citas» con todas las que tiene.
- **Quién:** Recepción, profesional, administración.
- **Qué pasa si…**
  - …no hay coincidencias: «No se encontraron resultados...»
  - …no ves a un cliente que sabes que existe: si quien administra activó «Limitar el acceso a los clientes», los profesionales y la recepción solo ven a los clientes con los que tienen alguna cita.

## 4.2 Agregar un cliente a mano
- **Qué es / para qué:** Registrar a alguien antes de agendarle.
- **Pasos:**
  1. En «Clientes», pulsa «Agregar».
  2. Completa «Nombre», «Apellido», «Correo electrónico», «Número de teléfono» y lo que corresponda.
  3. Pulsa «Guardar».
- **El sistema confirma:** «Cliente guardado exitosamente».
- **Quién:** Recepción, profesional, administración.

## 4.3 Corregir los datos de un cliente
- **Qué es / para qué:** Un teléfono que cambió, un correo mal escrito. Es también la forma de atender una solicitud de **rectificación** de datos.
- **Pasos:**
  1. Busca al cliente (4.1) y pulsa «Editar».
  2. Corrige y pulsa «Guardar».
- **El sistema confirma:** «Cliente guardado exitosamente».
- **Quién:** Recepción, profesional, administración.

## 4.4 Eliminar a un cliente
- **Qué es / para qué:** Borrar a una persona del sistema. Es la forma de atender una solicitud de **borrado** de datos.
- **Pasos:**
  1. Busca al cliente (4.1) y pulsa «Eliminar».
  2. Confirma en «¿Está seguro de que quiere eliminar este registro? Esta acción no se podrá deshacer.»
- **El sistema confirma:** «Cliente eliminado exitosamente». Se borran su ficha y sus citas.
- **Quién:** Administración. [sin verificar: si el profesional y la recepción también pueden eliminar con los permisos de fábrica]
- **Cuidado:** no hay papelera. Lo borrado no vuelve.

---

# Parte 5 · Lo que el sistema genera (correos y archivos)

Esto es todo lo que «sale» de Agenda. No hay más.

| Qué | Cuándo sale | Quién lo recibe | Qué contiene |
|---|---|---|---|
| Correo **«Su cita ha sido agendada exitosamente»** | Al reservar | El cliente (si dejó correo y los avisos a clientes están activos) | Texto «Gracias por utilizar nuestro servicio para agendar su cita…», «Detalles de la cita» (Servicio, Proveedor, Inicio, Final, Zona horaria y, si existen, Estado, Descripción, Ubicación, Enlace de reunión, Notas), «Detalles del cliente» (Nombre, Correo electrónico, Número de teléfono, Domicilio y preguntas propias) y el enlace para cambiar o cancelar |
| Correo **«Se ha agendado una nueva cita en su calendario.»** | Al reservar | El profesional, las personas de recepción que lo tienen a cargo y todos los administradores, salvo quien tenga desactivado «Recibir notificaciones» | Lo mismo, con un enlace que abre la cita en el panel |
| Correo **«Se han modificado los detalles de la cita.»** | Al cambiar una cita | Los mismos de arriba | Los datos actualizados |
| Correo **«Cita cancelada»** | Al cancelar o eliminar una cita | Los mismos de arriba | Los datos de la cita y la «Razón» |
| Correo **«Solicitud de restablecimiento de contraseña»** | Al pedir una contraseña nueva | La persona del equipo que la pidió | Un botón para definir la contraseña; vence en una hora |
| Archivo **`invitation.ics`** | Adjunto a los correos de cita agendada y de cita modificada | Quien recibe el correo | La cita en formato de calendario, para abrirla en el teléfono o el computador |

Cosas que conviene saber:
- Los correos llevan el nombre del local como remitente, y también una referencia a Easy!Appointments en el título y al pie. No se puede quitar.
- El correo va en el idioma del cliente y con las horas en su zona horaria.
- **No hay** boletas, comprobantes en PDF, exportación a Excel ni listados descargables de clientes o de citas.

---

# Parte 6 · Reportes e indicadores

**Agenda no trae reportes.** No hay estadísticas de citas por mes, ni ranking de servicios, ni porcentaje de inasistencias, ni exportación de datos desde la pantalla.

Lo más cercano es la vista «Tabla» del calendario (3.1), que muestra a varios profesionales lado a lado, y el historial «Citas» de cada cliente (4.1).

Si la pyme necesita números, hoy la única vía es pedir a Hefesto una extracción de datos, con alcance y costo aparte **[precio por definir]**.

---

# Parte 7 · Administración (dejar el sistema a la medida del local)

> **Quién puede hacer esto.** Todas las tareas de esta parte exigen una cuenta de «Administradores». En el diseño del servicio, Hefesto conserva la cuenta de administración principal y **está sin decidir** si la pyme recibe también una cuenta de administrador **[según diseño, aún no construido]**. El programa solo tiene tres tipos de cuenta (administrador, proveedor, secretario) y los dos últimos no pueden crear servicios ni usuarios ni tocar la configuración. Si la pyme no recibe una cuenta de administrador, estas tareas se piden a Hefesto.

## 7.1 Crear las categorías de servicios
- **Qué es / para qué:** Ordenar la lista que ve el cliente («Barbería», «Peluquería», «Color»).
- **Pasos:**
  1. Menú «Servicios» → «Categorías».
  2. Pulsa «Agregar», escribe «Nombre» y «Descripción», y pulsa «Guardar».
- **El sistema confirma:** «Categoría de servicio guardada exitosamente».
- **Quién:** Administración.

## 7.2 Crear un servicio
- **Qué es / para qué:** Cada cosa que un cliente puede reservar.
- **Pasos:**
  1. Menú «Servicios» → «Servicios» → «Agregar».
  2. Completa: «Nombre», «Duración (en minutos)», «Precio» y «Moneda» (informativos), «Categoría», «Intervalo de franja (Minutos)» (cada cuánto se ofrece una hora: cada 15, cada 30…), «Número de Asistentes» (cuántas personas pueden tomar la misma hora), «Ubicación» y «Descripción».
  3. En «Proveedores», marca quiénes realizan este servicio.
  4. Si el servicio no debe verse en la página pública (por ejemplo, uno que solo agenda recepción), marca «Ocultar del Público».
  5. Pulsa «Guardar».
- **El sistema confirma:** «Servicio guardado exitosamente». El servicio aparece en la página pública.
- **Quién:** Administración.
- **Qué pasa si…**
  - …la duración no es válida: «Duración inválida.»
  - …el servicio no aparece en la página pública: revisa que tenga al menos un profesional marcado y que no esté oculto.

## 7.3 Crear un profesional y su horario
- **Qué es / para qué:** Cada persona que atiende tiene su cuenta, sus servicios y su horario.
- **Pasos:**
  1. Menú «Usuarios» → «Proveedores» → «Agregar».
  2. Completa sus datos («Nombre», «Apellido», «Correo electrónico», «Número de teléfono»), su «Nombre de usuario» y su «Contraseña» (dos veces).
  3. Elige «Idioma» y «Zona horaria».
  4. Marca los servicios que realiza.
  5. Deja marcado «Recibir notificaciones» si quiere que le llegue un correo por cada cita.
  6. En «Esquema del horario laboral», marca los días que trabaja y la hora de inicio y término de cada uno.
  7. En «Periodos de descanso», pulsa «Agregar un período de descanso» para la colación y otras pausas.
  8. Pulsa «Guardar».
- **El sistema confirma:** «Proveedor guardado exitosamente».
- **Quién:** Administración.
- **Qué pasa si…**
  - …el nombre de usuario ya existe: «El nombre de usuario ya está en uso.»
  - …las contraseñas no son iguales: «Las contraseñas no coinciden».
  - …la contraseña es muy corta: «La contraseña debe tener al menos … caracteres de largo.»
  - …el horario tiene un error (por ejemplo, termina antes de empezar): «Se encontró una configuración de plan de trabajo inválida.»
  - …la página pública no ofrece ninguna hora para un servicio largo: los descansos están cortando el día en tramos más cortos que el servicio. Acorta o mueve los descansos.
- **Consejo:** una cuenta por persona. No compartan usuario.

## 7.4 Crear una cuenta de recepción y asignarle profesionales
- **Qué es / para qué:** La recepción gestiona la agenda de los profesionales que tú le asignes.
- **Pasos:**
  1. Menú «Usuarios» → «Secretarios/as» → «Agregar».
  2. Completa sus datos, «Nombre de usuario» y «Contraseña».
  3. En «Proveedores», marca a los profesionales que tendrá a cargo.
  4. Decide si deja marcado «Recibir notificaciones».
  5. Pulsa «Guardar».
- **El sistema confirma:** «Asistente guardado exitosamente».
- **Quién:** Administración.

## 7.5 Crear otro administrador
- **Qué es / para qué:** Que haya más de una persona capaz de configurar.
- **Pasos:** Menú «Usuarios» → «Administradores» → «Agregar», completa y pulsa «Guardar».
- **El sistema confirma:** «Administrador guardado exitosamente».
- **Quién:** Administración.
- **Ojo:** cada administrador con «Recibir notificaciones» marcado recibe un correo por **cada** cita de **todos** los profesionales.

## 7.6 Poner los datos y la imagen del local
- **Qué es / para qué:** Que la página de reservas y los correos lleven tu nombre, tu logo y tu color.
- **Pasos:**
  1. Abre el menú con tu nombre → «Configuración» → «Configuración general».
  2. En «Empresa», completa «Nombre de la empresa», «Dirección de E-mail de la empresa» y «Enlace de la empresa». Sube el «Logotipo de la empresa» (imagen, máximo 2 MB) y elige el «Color corporativo» y el «Tema».
  3. En la segunda sección (aparece titulada «Ubicación»), revisa «Formato de Fecha», el formato de hora, «Primer día de la semana» (elige «Lunes»), «Idioma Predeterminado» y «Zona Horaria Predeterminada» (para Chile continental, la de Santiago).
  4. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente».
- **Quién:** Administración.
- **Límite:** tu logo y tu color aparecen, pero la mención «Powered By Easy!Appointments» al pie de la página pública y el nombre del programa en la barra del panel se mantienen.

## 7.7 Decidir qué datos se le piden al cliente
- **Qué es / para qué:** Pedir solo lo necesario. Menos campos es menos abandono y menos datos que cuidar.
- **Pasos:**
  1. «Configuración» → «Configuración de las citas».
  2. En «Campos», para cada dato («Nombre», «Apellido», «Correo electrónico», «Número de teléfono», «Domicilio», «Ciudad», «Código postal», «Notas») activa o desactiva «Mostar» (así está escrito) y «Requerido».
  3. En «Campos personalizados» puedes agregar hasta cinco preguntas propias: escribe la «Etiqueta» y marca si se muestra y si es obligatoria.
  4. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente».
- **Quién:** Administración.
- **Qué pasa si…** apagas todo: «Al menos un campo debe ser mostrado en la página de reservas.» y «Al menos un campo debe estar establecido como obligatorio en la página de reservas.»
- **Recomendación:** para una barbería bastan nombre, correo y teléfono. Oculta «Domicilio», «Ciudad» y «Código postal». Si de verdad necesitas el RUT, puedes pedirlo con una pregunta propia (ejemplo ficticio: 11.111.111-K), pero el sistema **no valida** que esté bien escrito y es un dato más que tendrás que proteger.

## 7.8 Ajustar las opciones de reserva
- **Qué es / para qué:** Varias reglas de comportamiento, todas en la misma pantalla.
- **Pasos:**
  1. «Configuración» → «Configuración de las citas» → sección «Opciones».
  2. Revisa cada una:
     - «Notificaciones de Clientes»: si está apagada, el cliente no recibe ningún correo (ni confirmación, ni enlace para cambiar o cancelar).
     - «Limitar el acceso a los clientes»: «Si está activado, los proveedores y los secretarios solo podrán acceder a los clientes con los que tengan alguna cita.» Recomendado.
     - «Requiere CAPTCHA»: pide una verificación antes de reservar, para frenar reservas automáticas.
     - «Cualquier Proveedor»: agrega esa opción a la lista de profesionales.
     - «Botón de inicio de sesión»: muestra u oculta el acceso al panel al pie de la página pública.
     - «Borrar información personal»: muestra al cliente el botón para borrar sus datos por su cuenta (tarea 1.9). Recomendado.
  3. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente».
- **Quién:** Administración.

## 7.9 Pausar las reservas
- **Qué es / para qué:** Vacaciones del local, una emergencia, un cambio de dirección.
- **Pasos:**
  1. «Configuración» → «Configuración de las citas».
  2. Activa «Deshabilitar reservas».
  3. En «Mensaje en pantalla», escribe lo que verá el cliente (por ejemplo: «Estamos de vacaciones hasta el 15 de febrero»).
  4. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente». La página pública muestra tu mensaje y nadie puede reservar hasta que lo desactives.
- **Quién:** Administración.

## 7.10 Definir el horario general del local
- **Qué es / para qué:** El horario que recibirá por defecto cada profesional nuevo.
- **Pasos:**
  1. «Configuración» → «Lógica del negocio».
  2. En «Esquema del horario laboral», marca días y horas.
  3. En «Periodos de descanso», pulsa «Agregar un período de descanso».
  4. Si quieres que todos los profesionales actuales queden con este horario, pulsa «Aplicar a todos los proveedores».
  5. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente». Si aplicaste a todos, antes pregunta «Esto sobreescribirá los planes de trabajo existentes del proveedor. ¿Seguro que desea continuar?» y luego confirma «Todos los planes de trabajo fueron actualizados.»
- **Quién:** Administración.

## 7.11 Cerrar el local en fechas completas («Períodos bloqueados»)
- **Qué es / para qué:** Feriados, Fiestas Patrias, vacaciones: nadie atiende.
- **Pasos:**
  1. «Configuración» → «Lógica del negocio» → en «Períodos bloqueados», pulsa «Configurar».
  2. Pulsa «Agregar», escribe un nombre, la «Fecha de inicio», la «Fecha de fin» y, si quieres, una nota.
  3. Pulsa «Guardar».
- **El sistema confirma:** «El período bloqueado se guardó satisfactoriamente.» La página pública no ofrece horas en esas fechas para ningún profesional.
- **Quién:** Administración.
- **Ojo:** los feriados no vienen cargados. Hay que ingresarlos uno por uno.

## 7.12 Fijar la anticipación mínima y hasta cuándo se puede reservar
- **Qué es / para qué:** Evitar reservas de último minuto y reservas para dentro de un año.
- **Pasos:**
  1. «Configuración» → «Lógica del negocio».
  2. En «Tiempo muerto (en minutos)», escribe con cuántos minutos de anticipación mínima se puede reservar, cambiar o cancelar. [sin verificar: el título exacto de esta sección; en el archivo de idioma figuran «Agendar tiempos muertos» y «Permitir reagendar/cancelar antes»]
  3. En «Límite de reservas futuras» → «Límite (días)», escribe hasta cuántos días hacia adelante se puede reservar.
  4. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente».
- **Quién:** Administración.

## 7.13 Definir los estados de las citas
- **Qué es / para qué:** Cambiar la lista en inglés por palabras del local.
- **Pasos:**
  1. «Configuración» → «Lógica del negocio» → «Opciones de estado de citas».
  2. Reemplaza los estados por los tuyos (por ejemplo: «Agendada», «Confirmada», «Atendida», «No vino»). El primero de la lista es el que se asigna por defecto.
  3. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente».
- **Quién:** Administración.

## 7.14 Publicar los textos legales
- **Qué es / para qué:** Informar al cliente qué haces con sus datos y pedirle que lo acepte antes de reservar.
- **Pasos:**
  1. «Configuración» → «Contenidos legales».
  2. Para «Aviso de Cookies», «Términos y Condiciones» y «Política de Privacidad»: activa «Mostrar …» y escribe el contenido.
  3. Si tienes esos textos en tu sitio web, puedes poner su dirección en «URL del aviso legal» y «URL del pie de imprenta».
  4. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente». Desde ese momento, el cliente debe marcar las casillas para poder confirmar (tarea 1.5).
- **Quién:** Administración.
- **Importante:** el sistema solo muestra los textos; **no los redacta**. La política de privacidad es responsabilidad de la pyme. Activar esta opción no significa, por sí solo, cumplir la ley.

## 7.15 Definir cuánto tiempo se guardan los datos
- **Qué es / para qué:** Que los clientes que no han vuelto en mucho tiempo se borren solos.
- **Pasos:**
  1. «Configuración» → «Contenidos legales» → «Retención de datos».
  2. En «Días de retención de datos», escribe el número de días. Con 0 no se borra nada.
  3. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente».
- **Quién:** Administración.
- **Advertencia:** este borrado automático solo ocurre si quien opera el servicio programa una tarea de limpieza periódica. El kit actual de Hefesto **no la incluye**, así que hoy escribir un número aquí no borra nada. **[según diseño, aún no construido]**

## 7.16 Revisar tu propia cuenta
- **Qué es / para qué:** Cambiar tu contraseña, tu idioma o dejar de recibir correos por cada cita.
- **Pasos:**
  1. Abre el menú con tu nombre → «Cuenta».
  2. Cambia lo que necesites: tus datos, «Contraseña» y «Reingrese su contraseña», la vista de «Calendario» que prefieres («Predeterminado» o «Tabla»), «Idioma», «Zona horaria» y «Recibir notificaciones».
  3. Pulsa «Guardar».
- **El sistema confirma:** «Configuración guardada exitosamente» [sin verificar: mensaje exacto de esta pantalla].
- **Quién:** Cada persona del equipo, sobre su propia cuenta.

## 7.17 Conocer las integraciones (y cuáles no vienen activas)
- **Qué es / para qué:** Saber qué conexiones existen en el programa para no prometer lo que no está.
- **Pasos:** «Configuración» → «Integraciones». Verás, entre otras, «Google Calendar», «Webhooks», «API», «Google Analytics», «Matomo Analytics», «LDAP», «Jitsi» y «ALTCHA».
- **El sistema confirma:** Cada una tiene su botón «Configurar».
- **Quién:** Administración.
- **Estado real en Agenda:**
  - **Google Calendar:** en el kit de Hefesto viene **desactivada**. Activarla exige una configuración aparte en Google y pruebas; no está incluida.
  - **Jitsi** (enlace de videollamada por cita) y **ALTCHA** (verificación sin imágenes): existen en el programa; no se han probado.
  - **Webhooks, API y LDAP:** son conexiones técnicas. No las actives sin hablar con Hefesto.
  - **Pagos, WhatsApp y SMS:** no existen.

---

# Parte 8 · Lo que el sistema hace solo

- **Crea la ficha del cliente** la primera vez que alguien reserva.
- **Reconoce al cliente que vuelve** por su correo y suma la cita a su historial [sin verificar: criterio exacto con que une las fichas].
- **Envía los correos** de cita agendada, modificada y cancelada (Parte 5).
- **Deja de ofrecer** en la página pública las horas ya tomadas, las pausas, los tramos «No disponible», los períodos bloqueados y lo que queda fuera del horario de cada profesional.
- **Impide** cambiar o cancelar por el enlace cuando falta menos del tiempo mínimo que definió el local.

Lo que **no** hace solo:
- **No envía recordatorios** antes de la cita (ni por correo, ni por WhatsApp, ni por SMS).
- **No borra datos antiguos** por su cuenta en la instalación actual (ver 7.15).
- **No cobra.**

Sobre los respaldos: el diseño del servicio contempla una copia de seguridad diaria y cifrada, con una prueba semanal de recuperación **[según diseño, aún no construido]**. Hoy el kit trae las herramientas para respaldar y restaurar, pero se ejecutan a mano y no se han probado en un servicio real.

---

# Parte 9 · Datos personales: cómo una persona pide ver, corregir o borrar sus datos (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027)

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.

**Quién responde.** La pyme es la responsable de los datos de sus clientes. Hefesto opera el servicio por encargo de la pyme y la asiste. Por eso, quien quiere ejercer sus derechos **le escribe a la pyme**, no a Hefesto.

**Qué datos guarda Agenda de un cliente:** nombre, apellido, correo, teléfono, y —si el local los pide— domicilio, ciudad, código postal, notas y respuestas a las preguntas propias. Además, sus citas: servicio, profesional, fecha, hora, estado y notas.

**Lo que el programa permite de verdad:**

| Lo que pide la persona | Cómo se atiende | Tarea |
|---|---|---|
| **Borrar sus datos, por su cuenta** | Desde el enlace de su correo, con el botón rojo. Solo si el local activó «Borrar información personal» | 1.9 |
| **Borrar sus datos, pidiéndolo al local** | Quien administra elimina al cliente desde «Clientes». Se borran ficha y citas | 4.4 |
| **Corregir sus datos** | Lo hace el propio cliente al reagendar con su enlace (puede editar sus datos), o el local desde «Clientes» | 1.7 · 4.3 |
| **Saber qué datos tienen de ella (acceso)** | **No hay un botón para descargar los datos de una persona.** El local abre su ficha y le informa lo que ve | 9.1 |

## 9.1 Atender una solicitud de acceso a los datos
- **Qué es / para qué:** Camila escribe: «Quiero saber qué datos míos tienen».
- **Pasos:**
  1. Confirma que quien pide es de verdad la persona (por ejemplo, respondiendo al mismo correo con que reservó).
  2. Entra a «Clientes», búscala y abre su ficha.
  3. Copia lo que aparece en «Detalles» y en «Citas» y envíaselo por un medio seguro.
  4. Deja anotado en el registro propio del local la fecha de la solicitud y la fecha de la respuesta. Agenda **no** lleva ese registro.
- **El sistema confirma:** Nada. Es una tarea manual.
- **Quién:** Administración.
- **Lo que viene:** en el diseño del servicio, la pyme podrá pedir desde su panel Hefesto la exportación y el borrado de una persona, y quedará constancia de cada solicitud **[según diseño, aún no construido]**.

**Límites que hay que conocer:**
- Borrar a un cliente en Agenda **no borra los correos ya enviados** (quedan en las casillas del cliente, del profesional y del local) **ni las copias de seguridad anteriores**, que se eliminan cuando vencen.
- El campo «Notas» es texto libre: puede terminar guardando información delicada. Instruye al equipo para no escribir ahí datos de salud ni similares. Agenda no es una ficha clínica.
- Dónde quedan alojados físicamente los datos (país del servidor y de los respaldos) es un dato que el diseño del servicio declara **pendiente de verificar**. No se puede informar todavía.

---

# Parte 10 · Contratar Agenda y recibir el acceso

> Todo este bloque es diseño. **Hoy no se puede contratar Agenda.**

## 10.1 Activar Agenda desde el panel de Hefesto **[según diseño, aún no construido]**
- **Qué es / para qué:** Que la pyme tenga su propia Agenda funcionando sin instalar nada.
- **Pasos (previstos):**
  1. Entra a tu panel de cliente Hefesto y abre el catálogo de servicios.
  2. Abre la ficha de «Agenda»: verás qué incluye, el precio **[precio por definir]**, la licencia del programa y el aviso sobre tratamiento de datos.
  3. Acepta el contrato de encargo de tratamiento de datos.
  4. Pulsa «Activar».
- **El sistema confirma (previsto):** Un aviso en tu panel con la dirección de tu Agenda. Si en ese momento no hay capacidad, quedas en lista de espera, con aviso y sin cobro.
- **Quién:** La persona dueña de la cuenta Hefesto de la pyme (Patricia).

## 10.2 Recibir tu acceso y entrar por primera vez **[según diseño, aún no construido]**
- **Qué es / para qué:** Obtener tu usuario de Agenda.
- **Pasos (previstos):**
  1. Recibes un correo con un enlace para definir tu contraseña de Agenda.
  2. Defines la contraseña y entras como en la tarea 2.1.
- **El sistema confirma (previsto):** Entras al «Calendario» de tu Agenda, vacío y listo para configurar.
- **Quién:** Patricia.
- **Recuerda:** el usuario y la contraseña de Agenda son distintos de los de tu cuenta Hefesto.

---

# Matriz de cobertura por rol

| Área | Cliente (Camila) | Profesional (Matías) | Recepción (Rosa) | Administración (Patricia) |
|---|---|---|---|---|
| Página pública de reservas | Usa | Puede verla | Puede verla | Puede verla |
| Cambiar o cancelar por enlace | Sus propias citas | — | — | — |
| Calendario | Sin acceso | Gestiona el suyo | Gestiona el de sus profesionales | Gestiona todo |
| Clientes | Sin acceso | Ve y gestiona* | Ve y gestiona* | Gestiona todo |
| Servicios y categorías | Sin acceso | Sin acceso | Sin acceso | Gestiona |
| Usuarios (cuentas del equipo) | Sin acceso | Sin acceso | Sin acceso | Gestiona |
| Configuración del local | Sin acceso | Sin acceso | Sin acceso | Gestiona |
| Su propia cuenta | — | Gestiona | Gestiona | Gestiona |
| Día con horario distinto (3.7) | — | Sin acceso | Sin acceso | Gestiona |

\* Con «Limitar el acceso a los clientes» activado, solo los clientes con los que tienen alguna cita.
[sin verificar: las columnas de Profesional y Recepción reflejan los permisos de fábrica según el menú del programa; no se probaron entrando con cada cuenta.]

---

# Manuales por rol

Cada manual sigue el día real de la persona y remite a las tareas del catálogo.

## Manual de Camila · La clienta que reserva

**Quién eres y qué vas a lograr:** quieres una hora en Los Aromos sin llamar. En dos minutos la tienes, y puedes cambiarla o cancelarla cuando quieras.

1. **Abre el enlace del local** (1.1).
2. **Elige servicio y profesional** y pulsa «Siguiente» (1.2).
3. **Elige día y hora** (1.3).
4. **Escribe tus datos** (1.4). Solo lo que te pidan.
5. **Revisa y pulsa «Confirmar»** (1.5). Espera el mensaje «Su cita ha sido registrada exitosamente».
6. **Abre el correo** y guarda la cita en tu calendario con el archivo adjunto (1.6). Hazlo: nadie te va a mandar un recordatorio.
7. **¿Cambio de planes?** Vuelve al correo, abre el enlace y cambia la hora (1.7) o cancélala (1.8).
8. **¿Quieres que borren tus datos?** Usa el botón rojo del mismo enlace si aparece (1.9); si no, escríbele al local.

**Qué pasa si…**
- *No me llegó el correo.* Revisa el correo no deseado. Si no está, la cita igual quedó agendada; llama al local para confirmar.
- *El enlace me dice «No es posible modificar la cita.»* Falta muy poco para tu hora. Llama al local.
- *Me equivoqué en el correo al reservar.* No recibirás nada. Llama al local para que lo corrijan.
- *No hay horas el día que quiero.* Prueba otro día u otro profesional, o elige «Cualquier Proveedor» si aparece.

## Manual de Matías · El profesional

**Quién eres y qué vas a lograr:** atiendes clientes. Quieres ver tu día de un vistazo y que tu agenda respete tus tiempos.

**Al empezar el día**
1. Entra al panel (2.1).
2. Abre «Calendario» y mira el día de hoy (3.1).
3. Pulsa recargar de vez en cuando (3.8): las reservas nuevas entran solas.

**Durante el día**
4. Cada reserva nueva te llega también por correo: «Se ha agendado una nueva cita en su calendario.» Si te molestan tantos correos, desactiva «Recibir notificaciones» en «Cuenta» (7.16).
5. Si un cliente te pide hora en el sillón para la próxima vez, agéndasela tú mismo (3.2).
6. Si alguien necesita cambiar su hora, muévela (3.3).
7. Cuando termines de atender, cambia el estado de la cita si el local usa estados (3.4).

**Cuando necesitas tiempo para ti**
8. Bloquea el tramo con «No disponible» (3.6). Hazlo apenas lo sepas: mientras no lo bloquees, la página pública sigue ofreciendo esa hora.
9. Si el cambio es de todo un día o de tu horario habitual, pídeselo a Patricia (3.7, 7.3).

**Qué pasa si…**
- *Me agendaron encima de otra cita.* Alguien del equipo pulsó «Continuar» al ver el aviso de choque. La página pública no lo permite.
- *No veo a un cliente en «Clientes».* Está activado el límite de acceso: solo ves a los clientes con los que tienes alguna cita.
- *Olvidé mi contraseña.* Usa «¿Olvidó su contraseña?» (2.2).

## Manual de Rosa · La recepción

**Quién eres y qué vas a lograr:** eres la voz del local. Agendas, mueves y cancelas horas de los profesionales que tienes a cargo, y resuelves lo que el cliente no pudo hacer solo.

**Al abrir**
1. Entra al panel (2.1) y abre «Calendario».
2. Elige la vista «Tabla» para ver a todos tus profesionales lado a lado (3.1).
3. Revisa los correos de la noche: cada reserva, cambio y cancelación te llegó como aviso.

**Cuando suena el teléfono**
4. *«Quiero una hora.»* Agenda desde el panel (3.2). Busca primero si el cliente ya existe con «Seleccionar»; si no, «Nuevo». Cuando el sistema pregunte si quieres notificar al cliente, di «Sí» si tienes su correo: así recibe el enlace para cambiar o cancelar por su cuenta.
5. *«Necesito cambiar mi hora.»* Arrastra la cita o edítala (3.3).
6. *«No voy a poder ir.»* Elimina la cita y escribe el motivo (3.5). La hora queda libre al instante.
7. *«Cambié de teléfono.»* Corrige la ficha (4.3).

**Cuando un profesional avisa algo**
8. *«Mañana salgo a las cuatro.»* Bloquea ese tramo con «No disponible» (3.6).
9. *«El sábado sí trabajo.»* Eso lo define Patricia (3.7).

**Al cerrar**
10. Actualiza el estado de las citas del día (3.4).
11. Cierra sesión (2.3), sobre todo si el computador es compartido.

**Lo que no puedes hacer:** crear servicios, crear o borrar cuentas del equipo, cambiar horarios habituales o la configuración. Eso lo hace la administración.

**Qué pasa si…**
- *El sistema me avisa que el profesional ya tiene otra cita.* Detente. Solo pulsa «Continuar» si de verdad quieres dos clientes a la misma hora.
- *El cliente dice que no le llegó el correo.* Revisa en su ficha que el correo esté bien escrito (4.1). Puedes editar la cita y responder «Sí» a la pregunta de notificar para que salga un correo nuevo.
- *Un cliente pide que borren sus datos.* No lo resuelvas sola: pásaselo a Patricia (Parte 9).

## Manual de Patricia · La administradora de la pyme

**Quién eres y qué vas a lograr:** decides cómo funciona la agenda del local y respondes por los datos de tus clientes.

> Recuerda la advertencia de la Parte 7: está sin decidir si la pyme tendrá una cuenta de administrador o si estas tareas se pedirán a Hefesto.

**El primer día (dejarlo andando)**
1. Contrata y recibe tu acceso (10.1, 10.2) **[según diseño, aún no construido]**.
2. Pon el nombre, el correo, el logo y el color del local; revisa zona horaria, idioma y primer día de la semana (7.6).
3. Define el horario general y los descansos (7.10).
4. Crea las categorías (7.1) y los servicios (7.2).
5. Crea a cada profesional con sus servicios y su horario (7.3).
6. Crea la cuenta de recepción y asígnale profesionales (7.4).
7. Decide qué datos se piden al cliente: los menos posibles (7.7).
8. Revisa las opciones de reserva; activa «Limitar el acceso a los clientes» y «Borrar información personal» (7.8).
9. Fija la anticipación mínima y el límite hacia el futuro (7.12).
10. Cambia los estados de cita a palabras en español (7.13).
11. Publica tu política de privacidad y tus condiciones (7.14).
12. Carga los feriados y cierres del año (7.11).
13. **Haz una reserva de prueba** desde tu teléfono, como si fueras clienta: comprueba que llega el correo, que el enlace permite cambiar y cancelar, y que la hora desaparece y reaparece en la página pública.
14. Comparte el enlace de reservas.

**Un día cualquiera**
15. Mira el «Calendario» completo (3.1).
16. Recibes un correo por cada cita de todos los profesionales. Si es demasiado, desactiva «Recibir notificaciones» en tu «Cuenta» (7.16).

**Cuando cambia algo en el local**
17. Entra alguien nuevo: créale su cuenta (7.3 o 7.4). Se va alguien: elimina su cuenta desde «Usuarios» («Proveedor eliminado exitosamente» / «Asistente eliminado exitosamente»). Antes, reasigna o cancela sus citas futuras.
18. Un servicio cambia de duración o de precio: edítalo (7.2).
19. Un día especial: agrégalo (3.7). Un cierre de varios días: bloquéalo (7.11). Vacaciones del local completo: pausa las reservas con un mensaje (7.9).

**Cuando un cliente pide algo sobre sus datos**
20. Quiere saber qué tienes: 9.1.
21. Quiere corregir: 4.3.
22. Quiere que lo borres: 4.4. Respóndele por escrito cuando esté hecho y guarda esa respuesta.

**Qué pasa si…**
- *La página pública no muestra horas.* Revisa, en este orden: que el servicio tenga profesionales marcados (7.2); que el profesional tenga ese día en su horario (7.3); que los descansos no corten el día en tramos más cortos que el servicio; que no haya un período bloqueado (7.11); que las reservas no estén pausadas (7.9).
- *Los clientes no reciben correos.* Revisa que «Notificaciones de Clientes» esté activa (7.8). Si lo está, avisa a Hefesto: el envío de correos depende de una configuración que no se ve desde el panel.
- *Dos personas reservaron la misma hora.* El programa revisa la disponibilidad al confirmar y rechaza a la segunda. El caso de dos confirmaciones en el mismo instante **no se ha probado** [sin verificar]; el propio kit lo deja como prueba pendiente antes de abrir al público.
- *Quiero cobrar la reserva o un abono.* Agenda no cobra.
- *Quiero un informe mensual.* Agenda no lo trae (Parte 6).
- *Quiero entrar con mi cuenta Hefesto.* No es posible; Agenda usa su propia contraseña.

---

# Cómo usar esto

## Para los MANUALES
- Un manual por persona, **ordenado como su día real**: los cuatro de arriba. Cada uno abre con «quién eres y qué vas a lograr».
- La guía de Camila es la que el local puede compartir con sus propios clientes; cabe en una página.
- Antes de publicar cualquier manual: **probar en vivo** cada tarea y reemplazar cada «[sin verificar]» por el texto real de la pantalla.
- Los bloques «[según diseño, aún no construido]» no se publican hacia clientes hasta que existan.

## Para los GUIONES
- **Video introductorio** = el recorrido del caso completo (Camila reserva → Matías y Rosa se enteran → Camila reagenda → Rosa gestiona → Patricia borra los datos). Guion en `guion-video.md`.
- Después, **un capítulo por parte**; cada tarea es una escena: *Qué es* → narración, *Pasos* → lo que se graba, *El sistema confirma* → cierre de la escena.
- Los capítulos por rol se graban entrando con la cuenta de ese rol, siempre con datos ficticios.
