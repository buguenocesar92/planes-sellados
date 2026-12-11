# Atención — Catálogo funcional y manual de usuario

> **Atención** es el servicio de Hefesto para que una pyme responda a sus clientes desde una sola bandeja: el chat
> de su sitio web, el correo y otros canales llegan al mismo lugar, se reparten entre el equipo y quedan
> registrados.
> Tiene dos caras: el **chat del sitio** (lo que ve el cliente final) y el **panel** donde la pyme atiende.
> Funciona con Chatwoot (edición comunitaria), software libre bajo licencia MIT. Hefesto no está afiliado a
> Chatwoot.

## Nota inicial: cómo leer este documento

- **Nada de esto se probó en vivo.** El servicio aún no está disponible y no había una instalación donde entrar.
  Los nombres de pantallas, botones y mensajes salen de los archivos de idioma español del repositorio de Chatwoot
  (panel, chat del sitio y encuesta) y de la documentación oficial (guía de usuario en chatwoot.com y
  developers.chatwoot.com). Se citan tal cual, incluso con sus erratas.
- **Diferencia de versión.** Los archivos de idioma se leyeron de la rama principal de desarrollo del repositorio
  el 1 de diciembre de 2026. El kit de Hefesto fija la versión 4.18.0 y el diseño habla de la 4.20.x. Algunas
  pantallas pueden no existir todavía en la versión instalada o llamarse distinto. Todo debe confirmarse en la
  instalación de prueba.
- **El panel mezcla idiomas.** Varias pantallas no están traducidas y aparecen en inglés aunque el panel esté en
  español. Cuando un texto se cita en inglés es porque así figura en el archivo de idioma español.
- **Las etiquetas de menú** se citan como figuran en el archivo de idioma. Su ubicación exacta dentro del menú solo
  está confirmada donde la documentación oficial la describe; en el resto va la marca **[sin verificar]**.
- Lo que no se pudo confirmar en esas fuentes lleva la marca **[sin verificar]**.
- Lo que depende de Hefesto y todavía no existe lleva la marca **[según diseño, aún no construido]**: alta en un
  clic, ingreso con la cuenta Hefesto y respaldos.
- **Solo se documenta la edición comunitaria.** Las funciones de pago del producto no están disponibles en este
  servicio. Se listan en «Edición comunitaria y funciones de pago» para que nadie las espere.
- Los datos de ejemplo son ficticios (correos `@ejemplo.cl`, teléfonos inventados).
- Precio del servicio: **[precio por definir]**.
- Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**.

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es el **Vivero Las Camelias**, una tienda ficticia de plantas con despacho a domicilio.

- **Camila Soto** — clienta final · foto: `demo/assets/camila.png` · compró un limonero y quiere saber cuándo
  llega; escribe por el chat del sitio desde el teléfono. Correo: `camila.soto@ejemplo.cl`. Teléfono:
  `+56 9 5550 0142`.
- **Felipe Araya** — agente · foto: `demo/assets/felipe.png` · atiende las consultas del vivero; quiere responder
  rápido, sin que dos personas contesten lo mismo y sin perder el hilo de cada cliente.
- **Verónica Pizarro** — administradora de la pyme · foto: `demo/assets/veronica.png` · dueña del vivero; decide
  quién atiende, arma las bandejas y el horario, mira los informes y responde cuando alguien pregunta por sus
  datos.
- **Tomás Rivas** — operación de Hefesto · foto: `demo/assets/tomas.png` · mantiene el servicio funcionando:
  instalación, actualizaciones, correo de salida, respaldos. No atiende clientes por la pyme.

> Prompt de cada retrato (se generan aparte, una sola vez por personaje): rostro ficticio, expresión amable, fondo
> neutro, foto tipo carnet. Camila: mujer de unos 35 años. Felipe: hombre de unos 26. Verónica: mujer de unos 50.
> Tomás: hombre de unos 35. Nunca una persona real.

# El recorrido de un caso (de punta a punta)

Un martes en la tarde **Camila** entra al sitio del vivero y ve, abajo a la derecha, el botón «Chatea con
nosotros». Lo abre, deja su nombre y su correo, y escribe: «Compré un limonero el viernes y no ha llegado».

En el panel, la conversación aparece en «Sin asignar». **Felipe** la abre, pulsa «Asignar a mi» y responde con una
respuesta predefinida que pide el número de pedido. Camila lo envía. Felipe no sabe qué pasó con el despacho, así
que deja una «Nota privada» mencionando a **Verónica**: el cliente no la ve. Verónica contesta en la misma nota
que el camión sale el jueves. Felipe se lo confirma a Camila, le pone a la conversación la etiqueta `despacho` y
pulsa «Resolver».

A Camila le aparece en el chat «Califica tu conversación». Elige una carita y escribe un comentario.

El viernes Camila vuelve a escribir, esta vez después del cierre. El chat le muestra «Estamos ausentes en este
momento» y el mensaje de fuera de horario que dejó Verónica. La conversación queda igual en la bandeja y Felipe
la responde el lunes temprano.

A fin de mes **Verónica** abre «Informes»: cuántas conversaciones hubo, cuánto se demoró la primera respuesta y
qué calificaciones dejaron los clientes. Descarga el informe de agentes.

Meses después Camila pide que borren lo que el vivero guarda de ella. Verónica busca su ficha en «Contactos» y
pulsa «Eliminar contacto»: se van el contacto y todas sus conversaciones. **Tomás**, de Hefesto, no intervino en
la atención: su trabajo fue que el servicio, el correo de salida y los respaldos estuvieran funcionando por
detrás.

**Traspasos:** lo que Camila escribe en el chat aparece en el panel como conversación «Sin asignar». Lo que
Felipe resuelve y etiqueta produce las cifras que Verónica ve en los informes. La calificación de Camila llega al
informe de encuestas. Lo que Verónica no puede cambiar (instalación, correo de salida, actualizaciones) lo hace
Tomás.

---

# Parte 1 · Lo público: lo que hace el cliente final

## 1.1 Abrir el chat del sitio y escribir

- **Qué es / para qué:** la puerta de entrada. Un botón flotante en el sitio de la pyme abre una ventana de chat.
- **Pasos:**
  1. En el sitio de la pyme, pulsar el botón del chat. Según cómo lo configuró la pyme, es un círculo o un botón
     con el texto «Chatea con nosotros».
  2. Leer la cabecera de bienvenida y el aviso de disponibilidad: «Estamos en línea» y, por ejemplo,
     «Normalmente responde en unos minutos».
  3. Pulsar «Iniciar conversación».
  4. Escribir en «Escribe tu mensaje» y enviar.
- **El sistema confirma:** el mensaje queda en la ventana, bajo «Tú». Si la pyme activó el saludo automático,
  llega enseguida un mensaje de bienvenida.
- **Quién:** cualquier visitante del sitio (Camila). No necesita cuenta ni instalar nada.
- **Si algo falla:** «¡No se pudo enviar! intente nuevamente», con la opción «Enviar mensaje de nuevo».
- **Lo que se ve al pie:** la ventana muestra «Desarrollado por Chatwoot». Quitar ese texto es una función de pago
  del producto, así que en este servicio se mantiene (ver «Edición comunitaria y funciones de pago»).

## 1.2 Dejar sus datos antes de conversar

- **Qué es / para qué:** un formulario corto para que la pyme sepa con quién habla y pueda responder por correo
  si la persona cierra la página.
- **Pasos:**
  1. Si la pyme activó el formulario previo, antes del chat aparecen los campos «Nombre completo», «Dirección de
     correo» y, si la pyme lo pidió, «Número telefónico» y «Mensaje».
  2. Completar y pulsar «Iniciar conversación».
  3. Si no hay formulario previo, tras el primer mensaje el chat puede pedir el correo con el campo «Por favor
     ingrese su email».
- **El sistema confirma:** se abre la conversación.
- **Quién:** el visitante.
- **Si algo falla:** «Nombre completo es obligatorio» · «La dirección de correo es obligatoria» · «Por favor,
  introduzca una dirección de correo válida» · «Por favor ingrese un número de teléfono válido» · «Mensaje
  demasiado corto».

## 1.3 Escribir fuera del horario de atención

- **Qué es / para qué:** dejar el mensaje aunque no haya nadie atendiendo.
- **Pasos:**
  1. Abrir el chat. Muestra «Estamos ausentes en este momento» y cuándo vuelve la atención: «Volveremos a estar en
     línea a las {hora}», «Volveremos a estar en línea mañana» o «Volveremos a estar en línea el {día}».
  2. Escribir el mensaje igual.
- **El sistema confirma:** el mensaje queda enviado y llega como respuesta el texto de fuera de horario que
  definió la pyme.
- **Quién:** el visitante.
- **Para saber:** según la documentación oficial, ese aviso automático sale como máximo una vez al día por
  conversación y no bloquea nada: la persona puede seguir escribiendo y la pyme ve todo al volver.

## 1.4 Enviar un archivo o una foto

- **Qué es / para qué:** mostrar el problema (la boleta, la foto de la planta).
- **Pasos:** pulsar el icono de adjuntar en la ventana del chat, elegir el archivo y enviar. También hay un
  selector de emojis.
- **El sistema confirma:** aparece «Subiendo...» y luego el archivo en la conversación, con la opción
  «Descargar».
- **Quién:** el visitante.
- **Si algo falla:** «El archivo excede el límite de los archivos adjuntos {tamaño}». El tamaño máximo y los tipos
  de archivo admitidos están **[sin verificar]**.

## 1.5 Volver más tarde y seguir la conversación

- **Qué es / para qué:** retomar donde quedó.
- **Pasos:**
  1. Volver al sitio desde el mismo navegador y abrir el chat.
  2. Si hay respuestas nuevas, aparece «Tienes mensajes no leídos» con el botón «Ver nuevos mensajes».
  3. Pulsar «Continuar conversación».
- **El sistema confirma:** se ve el historial y se puede seguir escribiendo.
- **Quién:** el visitante.
- **Para saber:**
  - La conversación se reconoce por el navegador. Desde otro equipo o con el historial borrado, el chat parte de
    cero **[sin verificar: comportamiento exacto]**.
  - Cuando la pyme resuelve la conversación, el chat ofrece «Iniciar una nueva conversación». Que la persona
    pueda seguir escribiendo en la misma depende del ajuste «Permitir mensajes después de la conversación
    resuelta».
  - Recibir la respuesta por correo cuando la persona ya cerró la página depende del ajuste «Habilitar
    continuidad de conversación por correo electrónico» y de que el servicio tenga correo de entrada configurado.
    El archivo de idioma incluye el texto «Esta función está disponible en un plan de pago» para ese ajuste;
    si aplica o no a la edición comunitaria instalada está **[sin verificar]**. No prometerlo.

## 1.6 Calificar la atención

- **Qué es / para qué:** decir cómo fue la atención cuando la conversación termina.
- **Pasos:**
  1. Al resolverse la conversación, aparece en el chat «Califica tu conversación».
  2. Elegir una de las cinco caritas («Pobre», «Justo», «Promedio», «Bueno», «Excelente») o estrellas, según lo
     que eligió la pyme.
  3. Opcional: escribir en «Cuéntanos más...».
- **El sistema confirma:** «Gracias por enviar la valoración».
- **Quién:** el visitante. Solo si la pyme activó la encuesta en esa bandeja (6.7).
- **Para saber:** en canales que no son el chat del sitio, la encuesta se abre en una página aparte con el texto
  «Estimado cliente 👋, por favor tómate unos momentos para compartir tus comentarios sobre la conversación que
  tuviste con {nombre de la bandeja}», el campo «Tus comentarios (opcional)» y el botón «Enviar comentarios».
  Esa página también muestra «Desarrollado por Chatwoot». La encuesta se envía una sola vez por conversación.

## 1.7 Pedir una copia de la conversación por correo

- **Qué es / para qué:** quedarse con lo conversado.
- **Pasos:** en la ventana del chat, pulsar «Enviar transcripción de la conversación».
- **El sistema confirma:** «La transcripción ha sido enviada».
- **Quién:** el visitante que dejó su correo.
- **Si algo falla:** «Hubo un error, por favor inténtelo de nuevo». Requiere que el correo de salida del servicio
  esté funcionando. En qué momento aparece el botón (durante la conversación o solo al cerrarla) está **[sin
  verificar]**.

## 1.8 Escribir por correo

- **Qué es / para qué:** quien prefiere el correo escribe a la dirección de atención de la pyme, y ese correo
  entra a la misma bandeja que el chat.
- **Pasos:** enviar un correo a la dirección de atención. Responder los correos que lleguen de vuelta, sin
  cambiar el asunto.
- **El sistema confirma:** nada especial para la persona: recibe la respuesta en su correo.
- **Quién:** cualquier persona. Solo si la pyme tiene una bandeja de correo (6.9).

## 1.9 Pedir sus datos o pedir que los borren

- **Qué es / para qué:** ejercer los derechos sobre sus datos personales.
- **Pasos:** el chat no tiene una opción para esto. La persona le escribe a la pyme (por el mismo chat, por correo
  o por el medio que la pyme publique) y la pyme lo resuelve desde el panel (4.10 y 4.11).
- **El sistema confirma:** lo confirma la pyme, no el sistema.
- **Quién:** el cliente final → la administradora de la pyme.

---

# Parte 2 · Entrar al panel

## 2.1 Ingresar

- **Qué es / para qué:** la entrada de quienes atienden.
- **Pasos (diseño de Hefesto):** en el panel de cliente de Hefesto, pulsar «Abrir» en la tarjeta de Atención. Se
  entra directo, sin escribir otra contraseña **[según diseño, aún no construido]**.
- **Pasos (lo que el producto trae hoy):** en la página de ingreso, escribir «E-mail» y «Contraseña» y pulsar
  «Iniciar sesión».
- **El sistema confirma:** «Inicio de sesión exitoso» y se abre la lista de conversaciones.
- **Quién:** Felipe, Verónica.
- **Si algo falla:** «Nombre de usuario / Contraseña incorrecto. Inténtelo de nuevo».
- **Lo que se ve:** el título de la página de ingreso es «Iniciar sesión en Chatwoot». Es el nombre del software;
  cambiarlo es una función de pago.
- **Importante:** el ingreso con contraseña del producto sigue existiendo aunque se entre desde Hefesto. Ver
  «Qué pasa si…».

## 2.2 Recuperar la contraseña

- **Qué es / para qué:** volver a entrar si se olvidó la clave (solo aplica al ingreso con contraseña).
- **Pasos:** pulsar «¿Olvidaste tu contraseña?», escribir el correo y pulsar «Enviar».
- **El sistema confirma:** «El enlace para restablecer la contraseña ha sido enviado a tu correo electrónico.»
- **Quién:** Felipe, Verónica.
- **Además:** la administradora puede enviarle el correo a un agente desde su ficha, con «Restablecer contraseña»:
  «Se ha enviado un correo electrónico con instrucciones para restablecer la contraseña al agente».
- **Requisito:** el correo de salida del servicio tiene que estar funcionando.

## 2.3 Activar el segundo paso de seguridad

- **Qué es / para qué:** pedir, además de la clave, un código del teléfono.
- **Pasos:** abrir «Ajustes del perfil», ir a la sección «Security» y pulsar «Manage Two-Factor Authentication».
  Pulsar «Enable Two-Factor Authentication», escanear el código con una aplicación de autenticación, escribir el
  código y guardar los códigos de respaldo («Save Your Backup Codes»). Esta pantalla está en inglés.
- **El sistema confirma:** «Two-factor authentication has been enabled successfully».
- **Quién:** Felipe, Verónica.
- **Si algo falla:** «Invalid verification code».
- **Para saber:** si esta función existe en la versión instalada está **[sin verificar]** (ver «Diferencia de
  versión»). Con el ingreso desde Hefesto, el segundo paso lo pide la cuenta Hefesto **[según diseño, aún no
  construido]**.

## 2.4 Indicar si se está disponible

- **Qué es / para qué:** avisar al equipo y al chat del sitio si hay alguien atendiendo.
- **Pasos:** en el menú del perfil, bajo «Ponte como», elegir «En línea», «Ocupado» o «Desconectado». Existe
  además «Marcar como desconectado automáticamente» para cuando no se está usando el panel.
- **El sistema confirma:** «La disponibilidad se ha establecido con éxito».
- **Quién:** Felipe, Verónica.
- **Efecto:** si nadie de la bandeja está en línea, el chat del sitio muestra «Estamos ausentes en este momento».

## 2.5 Ajustar el perfil, la firma y los avisos

- **Qué es / para qué:** nombre visible, firma de los mensajes, contraseña y qué avisos recibir.
- **Pasos:** abrir «Ajustes del perfil». Secciones: «Firma de mensaje personal», «Contraseña» (botón «Cambiar
  contraseña»), «Alertas de audio», «Notificaciones por email» y «Preferencias de notificación». En esta última
  se marca, por correo o por aviso del navegador, cada caso: «Se ha creado una nueva conversación», «Se te ha
  asignado una conversación», «Has sido mencionado en una conversación», «Un nuevo mensaje se ha creado en una
  conversación asignada».
- **El sistema confirma:** «Tu perfil se ha actualizado correctamente» · «Su contraseña se ha cambiado
  correctamente».
- **Quién:** Felipe, Verónica.
- **Cuidado:** la sección «Token de acceso» muestra una clave para conectar otros programas. No compartirla ni
  pegarla en ningún sitio web.

---

# Parte 3 · Atender conversaciones

Una conversación tiene uno de estos estados: **Abiertas** (hay que atenderla), **Pendientes** (en espera, por
ejemplo de un bot o de una revisión), **Postpuestas** (escondida hasta una fecha o hasta que el cliente responda)
y **Resueltas** (terminada). Los nombres son los de los filtros del panel.

## 3.1 Ver la bandeja y encontrar lo que toca

- **Qué es / para qué:** la pantalla de trabajo. A la izquierda la lista, al centro la conversación, a la derecha
  los datos del contacto.
- **Pasos:**
  1. Abrir «Conversaciones». En el menú lateral: «Todas las conversaciones», «Menciones» y «Desatendido», además
     de cada bandeja, equipo y etiqueta.
  2. En la lista, elegir la pestaña: «Mías», «Sin asignar» o «Todos».
  3. Filtrar por estado («Abiertas», «Resueltas», «Pendientes», «Postpuestas», «Todos») y ordenar, por ejemplo,
     por «Respuesta pendiente: la más larga primero» o «Prioridad: el más alto primero».
- **El sistema confirma:** la lista se actualiza sola cuando entra un mensaje. Sin conversaciones: «No hay
  conversaciones activas en este grupo.»
- **Quién:** Felipe, Verónica. Un agente solo ve las bandejas donde lo agregaron; si no está en ninguna: «¡Uh Oh!
  Parece que no eres parte de ninguna bandeja de entrada. Por favor, contacta con tu administrador».

## 3.2 Tomar una conversación

- **Qué es / para qué:** dejar claro quién responde, para que no contesten dos personas.
- **Pasos:** abrir la conversación y, en el panel derecho, bajo «Agente asignado», pulsar «Asignar a mi».
- **El sistema confirma:** «Conversación cambiada de asignatario». La conversación pasa a «Mías».
- **Quién:** Felipe.
- **Para saber:** si la bandeja tiene activada la asignación automática (6.8), las conversaciones nuevas se
  reparten solas entre quienes están en línea.

## 3.3 Responder

- **Qué es / para qué:** escribirle al cliente.
- **Pasos:**
  1. En el cuadro inferior, dejar seleccionada la pestaña «Responder».
  2. Escribir. Se puede adjuntar con «Adjuntar archivos» o arrastrando («Arrastra y suelta aquí para adjuntar»),
     agregar emojis y activar la firma («Activar firma»).
  3. Pulsar «Enviar».
- **El sistema confirma:** el mensaje aparece en la conversación con su estado: «Enviado con éxito», «Entregado
  con éxito», «Leído».
- **Quién:** Felipe, Verónica.
- **Si algo falla:** «No se puede enviar este mensaje, por favor inténtalo de nuevo más tarde» · en la lista,
  «Error al enviar».

## 3.4 Usar una respuesta predefinida

- **Qué es / para qué:** no escribir veinte veces lo mismo.
- **Pasos:** en el cuadro de respuesta, escribir `/` seguido del código corto (por ejemplo `/pedido`) y elegir la
  respuesta de la lista. Revisar el texto y enviar.
- **El sistema confirma:** el texto guardado queda escrito en el cuadro, listo para editar.
- **Quién:** Felipe. Las respuestas las crea la administradora (6.11); si un agente puede crearlas también está
  **[sin verificar]**.

## 3.5 Dejar una nota privada y mencionar a un compañero

- **Qué es / para qué:** conversar con el equipo dentro de la conversación sin que el cliente lo vea.
- **Pasos:**
  1. En el cuadro inferior, cambiar a la pestaña «Nota privada».
  2. Escribir. Para avisarle a alguien, escribir `@` y elegir a la persona o al equipo.
  3. Pulsar «Añadir nota».
- **El sistema confirma:** la nota queda en la conversación con otro color. El aviso del cuadro lo dice: «Esto
  será visible sólo para los agentes». La persona mencionada la encuentra en «Menciones».
- **Quién:** Felipe, Verónica.
- **Cuidado:** revisar la pestaña antes de enviar. Lo escrito en «Responder» sí llega al cliente.

## 3.6 Etiquetar la conversación

- **Qué es / para qué:** clasificar por tema (`despacho`, `reclamo`, `cotizacion`) para filtrar y medir después.
- **Pasos:** en el panel derecho, sección «Etiquetas de conversación», pulsar «Añadir etiquetas» y elegir. También
  con clic derecho sobre la conversación en la lista: «Asignar etiqueta».
- **El sistema confirma:** «Etiqueta #despacho asignada a la conversación con id {número}».
- **Quién:** Felipe, Verónica.

## 3.7 Marcar la prioridad

- **Qué es / para qué:** ordenar qué se atiende primero.
- **Pasos:** en el panel derecho, en «Prioridad», elegir «Urgente», «Alta», «Media», «Baja» o «Ninguna».
- **El sistema confirma:** «Se ha cambiado la prioridad del id de conversación {número} a {prioridad}».
- **Quién:** Felipe, Verónica.

## 3.8 Pasar la conversación a otra persona o a un equipo

- **Qué es / para qué:** derivar a quien sabe responder.
- **Pasos:** en el panel derecho, cambiar «Agente asignado» o «Equipo asignado». Conviene dejar antes una nota
  privada con el contexto.
- **El sistema confirma:** «Conversación cambiada de asignatario» · «Equipo de conversación cambiado».
- **Quién:** Felipe, Verónica.
- **Para saber:** solo se puede asignar a agentes que pertenezcan a esa bandeja.

## 3.9 Posponer o dejar pendiente

- **Qué es / para qué:** sacar de la vista una conversación que no se puede cerrar todavía.
- **Pasos:** en el botón de estado de la conversación, elegir posponer: «Posponer hasta la siguiente respuesta»,
  hasta mañana, hasta la próxima semana o una fecha propia («Posponer hasta» → «Posponer»). O con clic derecho
  en la lista: «Marcar como pendiente».
- **El sistema confirma:** «Estado de la conversación cambiado». La conversación pasa a «Postpuestas» o
  «Pendientes» y vuelve a «Abiertas» cuando llega la fecha o el cliente responde.
- **Quién:** Felipe, Verónica.

## 3.10 Resolver y reabrir

- **Qué es / para qué:** dar por terminada la atención.
- **Pasos:** pulsar «Resolver». Si hace falta retomarla, «Reabrir».
- **El sistema confirma:** «Estado de la conversación cambiado». Si la encuesta está activa, el cliente recibe
  «Califica tu conversación» (1.6).
- **Quién:** Felipe, Verónica.
- **Para saber:** si el cliente vuelve a escribir sobre una conversación resuelta, esta se reabre o se crea una
  nueva, según los ajustes de la bandeja **[sin verificar: comportamiento exacto por canal]**.

## 3.11 Ejecutar una macro

- **Qué es / para qué:** hacer varios pasos de una vez (por ejemplo: etiquetar, enviar un mensaje y resolver).
- **Pasos:** en el panel derecho, sección «Macros», elegir la macro, revisarla con «Previsualizar macro» y pulsar
  «Ejecutar».
- **El sistema confirma:** «Macro ejecutado correctamente».
- **Quién:** Felipe, Verónica. Cada persona puede crear macros de visibilidad «Privado»; las de visibilidad
  «Público» solo las crea un administrador («Sólo los administradores pueden crear macros públicas.»). Se crean
  en «Ajustes» → «Macros» → «Añadir una nueva macro»: «Macro añadida correctamente».

## 3.12 Buscar

- **Qué es / para qué:** encontrar un mensaje antiguo, un contacto o una conversación.
- **Pasos:** usar el buscador de la lista de conversaciones y escribir. Los resultados se separan en «Contactos»,
  «Conversaciones» y «Mensajes».
- **El sistema confirma:** la lista de resultados. Sin resultados: «Ningún {tipo} encontrado para la consulta
  '{texto}'».
- **Quién:** Felipe, Verónica. Un agente solo encuentra lo de sus bandejas **[sin verificar]**.

## 3.13 Enviar la transcripción de una conversación

- **Qué es / para qué:** mandar por correo una copia de todo lo conversado. Sirve también para responder una
  solicitud de acceso a los datos (4.10).
- **Pasos:** en las acciones de la conversación, pulsar «Enviar Transcripción». Elegir «Enviar la transcripción
  al cliente», «Enviar la transcripción al agente asignado» o «Enviar la transcripción a otra dirección de
  correo», y pulsar «Enviar».
- **El sistema confirma:** «La transcripción ha sido enviada».
- **Quién:** Felipe, Verónica.
- **Si algo falla:** «Hubo un error, por favor inténtelo de nuevo». El archivo de idioma trae además un aviso en
  inglés de que la transcripción «is not available on your current plan»; si ese límite aplica a la edición
  comunitaria instalada está **[sin verificar]**. Requiere el correo de salida funcionando.

## 3.14 Actuar sobre varias conversaciones a la vez

- **Qué es / para qué:** ordenar la bandeja después de un día cargado.
- **Pasos:** marcar varias conversaciones en la lista («{n} conversaciones seleccionadas») y elegir: «Asignar un
  agente», «Asignar equipo», «Asignar etiqueta», «Cambiar estado» o «Posponer».
- **El sistema confirma:** «Conversaciones asignadas con éxito.» · «Etiquetas asignadas correctamente.» · «El
  estado de la conversación se actualizó con éxito.» · «Conversaciones resueltas con éxito.»
- **Quién:** Felipe, Verónica.
- **Para saber:** «Las conversaciones visibles en esta página sólo están seleccionadas.» (solo se marcan las que
  están cargadas en pantalla).

## 3.15 Eliminar un mensaje o una conversación

- **Qué es / para qué:** quitar algo enviado por error o una conversación que no debe conservarse.
- **Pasos (mensaje):** en el mensaje, abrir el menú y pulsar «Eliminar». Responder «¿Está seguro que desea
  eliminar este mensaje?» («No puede deshacer esta acción»).
- **Pasos (conversación):** clic derecho en la lista → «Eliminar conversación». Confirmar en «Eliminar
  conversación #{número}»: «¿Está seguro que desea eliminar esta conversación?».
- **El sistema confirma:** «Mensaje eliminado correctamente» · «Conversación eliminada con éxito».
- **Quién:** eliminar una conversación completa es solo para la administradora (Verónica). Qué mensajes puede
  eliminar un agente está **[sin verificar]**.
- **Para saber:** eliminar un mensaje en el panel no lo retira del correo del cliente si ya le llegó por correo.

---

# Parte 4 · Contactos

Cada persona que escribe queda como un **contacto**, con sus conversaciones anteriores.

## 4.1 Ver la ficha de un contacto

- **Qué es / para qué:** saber con quién se habla y qué pasó antes.
- **Pasos:** desde una conversación, mirar el panel derecho: «Detalles de contacto», «Conversaciones anteriores»,
  «Notas de contacto», «Atributos de contacto» y «Adjuntos». O abrir «Contactos» → «Todos los contactos» y pulsar
  el nombre; la ficha tiene las pestañas «Atributos», «Historial», «Notas» y «Media».
- **El sistema confirma:** se ven nombre, correo, teléfono, ciudad, país, las fechas «Creado {fecha}» y «Última
  actividad {fecha}». En las conversaciones del chat del sitio aparecen además «Navegador», «Sistema operativo»,
  «Dirección IP», «Iniciado desde» e «Iniciado el».
- **Quién:** Felipe, Verónica.

## 4.2 Agregar o corregir un contacto

- **Pasos (agregar):** «Contactos» → «Añadir contacto». Completar «Nombre completo», «Dirección de correo»,
  «Número telefónico» y lo que corresponda. «Guardar contacto».
- **Pasos (corregir):** abrir la ficha, cambiar los datos y pulsar «Actualizar contacto».
- **El sistema confirma:** «Contacto guardado correctamente» · «Contacto actualizado correctamente».
- **Quién:** Felipe, Verónica.
- **Si algo falla:** «Ésta dirección de correo está siendo utilizada por otro contacto.» · «Este número de
  teléfono está en uso para otro contacto.»
- **Para saber:** así se atiende también una solicitud de **rectificación** de datos.

## 4.3 Dejar una nota en el contacto

- **Qué es / para qué:** recordar algo de la persona para la próxima vez («prefiere que la llamen en la tarde»).
- **Pasos:** en la ficha, pestaña «Notas», escribir en «Añadir nota» y pulsar «Guardar nota».
- **El sistema confirma:** la nota queda con el nombre de quien la escribió («{nombre} escribió»).
- **Quién:** Felipe, Verónica.
- **Cuidado:** las notas son datos de la persona. Si pide sus datos, las notas forman parte de la respuesta; no
  escribir nada que no se le pueda mostrar.

## 4.4 Filtrar contactos y guardar el filtro

- **Pasos:** en «Contactos», buscar por nombre, correo o teléfono, ordenar («Nombre», «E-mail», «Última
  actividad», «Creado el») o aplicar un filtro. Para reutilizarlo: «Guardar filtro» y ponerle nombre.
- **El sistema confirma:** «Filtro guardado correctamente». El filtro aparece en el menú bajo «Segmentos».
- **Quién:** Felipe, Verónica.

## 4.5 Combinar contactos duplicados

- **Qué es / para qué:** unir dos fichas de la misma persona (escribió por el chat y por correo).
- **Pasos:** en la ficha, pulsar «Combinar contacto», elegir la otra ficha y confirmar. La pantalla lo explica:
  «Fusionar los contactos para combinar dos perfiles en uno, incluyendo todos los atributos y conversaciones.»
- **El sistema confirma:** mensaje de éxito **[sin verificar: texto exacto]**. Queda una sola ficha con todas las
  conversaciones.
- **Quién:** Verónica; si un agente puede hacerlo está **[sin verificar]**.
- **Cuidado:** no hay forma de separar dos fichas ya combinadas **[sin verificar]**. Comprobar que son la misma
  persona.

## 4.6 Bloquear un contacto

- **Qué es / para qué:** dejar de recibir avisos de alguien que abusa del canal.
- **Pasos:** en la ficha, pulsar «Bloquear contacto».
- **El sistema confirma:** «Este contacto se ha bloqueado correctamente». Para revertir: «Desbloquear contacto».
- **Quién:** Verónica; si un agente puede hacerlo está **[sin verificar]**.
- **Para saber:** bloquear no borra nada. Qué ve la persona bloqueada al escribir está **[sin verificar]**.

## 4.7 Iniciar una conversación con un contacto

- **Qué es / para qué:** escribirle primero (avisar que el pedido salió).
- **Pasos:** en la ficha, pulsar «Enviar mensaje» → «Nueva conversación». Elegir la «Bandeja de entrada»,
  escribir «Asunto» (en correo) y «Mensaje», y pulsar «Enviar mensaje».
- **El sistema confirma:** «¡Mensaje enviado!».
- **Quién:** Felipe, Verónica.
- **Si algo falla:** «No se encontró la bandeja de entrada para iniciar una nueva conversación con este
  contacto.» En la práctica esto se hace por correo: por el chat del sitio solo se puede escribir primero a
  visitantes identificados por el sitio de la pyme, lo que requiere una integración que este servicio no incluye.

## 4.8 Importar contactos desde un archivo

- **Qué es / para qué:** traer la lista de clientes que la pyme ya tenía.
- **Pasos:** «Contactos» → «Importar contactos», o «Ajustes» → «Datos» → «Nueva importación». Elegir el archivo
  de planilla (CSV). La pantalla ofrece «Download sample CSV» con los nombres de columna esperados; usarlo como
  base. Pulsar «Importar».
- **El sistema confirma:** «La importación ha comenzado.» Luego el avance «{n} de {total} importados» y el estado
  «Completado» o «Completado con errores». Las filas rechazadas se pueden bajar con «Download rejected rows».
- **Quién:** solo la administradora (Verónica).
- **Para saber:** si un contacto del archivo ya existe, se actualiza («Matching contacts are updated»). La
  pantalla «Datos» también ofrece traer información desde otros programas de atención; no forma parte de este
  manual. Si la pantalla «Datos» existe en la versión instalada está **[sin verificar]**; en versiones anteriores
  la importación se hacía solo desde «Contactos».
- **Cuidado:** importar personas a un sistema de atención es tratar sus datos. Traer solo clientes reales de la
  pyme, y solo los datos necesarios.

## 4.9 Exportar los contactos

- **Qué es / para qué:** bajar la lista de contactos, completa o filtrada.
- **Pasos:** en «Contactos», aplicar un filtro si se quiere solo un grupo y pulsar «Exportar contactos». Confirmar
  con «Start export».
- **El sistema confirma:** «We'll email you when your CSV is ready. You can also track progress and download it
  here.» El archivo se baja con «Descargar CSV» desde «Ajustes» → «Datos» → «Exports», donde queda disponible 30
  días («Export files are available for 30 days after completion.»).
- **Quién:** solo la administradora (Verónica).
- **Qué contiene el archivo:** una fila por contacto, con sus datos de ficha (nombre, correo, teléfono y demás
  campos). Las columnas exactas están **[sin verificar]**. **No incluye las conversaciones.**
- **Cuidado:** el archivo contiene datos personales. Guardarlo en un lugar seguro y borrarlo cuando ya no sirva.
  Requiere el correo de salida funcionando para recibir el aviso.

## 4.10 Entregar a una persona la copia de sus datos (acceso)

- **Qué es / para qué:** responder cuando alguien pregunta «qué datos tienen de mí». Es el derecho de acceso de la
  Ley 19.628 (y Ley 21.719, que entra en vigencia el 15 de octubre de 2027), atendido con lo que el producto permite de verdad.
- **Lo que el producto no tiene:** no existe un botón «descargar todo lo de esta persona». Hay que armar la
  respuesta en dos partes.
- **Pasos:**
  1. Comprobar que quien pide es la persona (por ejemplo, respondiéndole al mismo correo que figura en su ficha).
  2. Buscar el contacto y abrir su ficha (4.1).
  3. **Ficha:** copiar o capturar los datos de la ficha, sus atributos y sus notas. Alternativa: filtrar la
     lista por su correo y usar «Exportar contactos» (4.9); sale un archivo con solo esa fila.
  4. **Conversaciones:** en la pestaña «Historial», abrir cada conversación y usar «Enviar Transcripción» →
     «Enviar la transcripción a otra dirección de correo» hacia el correo de la administradora (3.13). Reunir las
     transcripciones.
  5. **Adjuntos:** descargarlos desde la sección «Adjuntos» de cada conversación («Descargar archivo»).
  6. Entregar todo a la persona por un medio seguro y dejar anotada la solicitud y la fecha de respuesta.
- **El sistema confirma:** «La transcripción ha sido enviada» por cada conversación.
- **Quién:** Verónica (la pyme es la responsable de los datos; Hefesto la asiste como encargado). Si la persona
  tiene muchas conversaciones, pedir a Hefesto la extracción completa **[según diseño, aún no construido]**.

## 4.11 Eliminar un contacto y sus conversaciones (borrado)

- **Qué es / para qué:** responder cuando alguien pide que borren sus datos.
- **Pasos:**
  1. Comprobar la identidad, igual que en 4.10.
  2. Si la persona tiene dos fichas (chat y correo), combinarlas antes (4.5) o repetir el borrado en cada una.
  3. Abrir la ficha del contacto. Al final aparece «Eliminar contacto» con la advertencia «Eliminar
     permanentemente este contacto. Esta acción es irreversible».
  4. Pulsar «Eliminar contacto» y, en «Confirmar eliminación» («¿Está seguro que desea eliminar este
     contacto?»), pulsar «Sí, eliminar».
- **El sistema confirma:** «Contacto eliminado correctamente».
- **Quién:** solo la administradora (Verónica). Un agente no puede eliminar contactos.
- **Qué se borra:** el contacto, **todas sus conversaciones y mensajes**, sus notas y sus respuestas a la
  encuesta. El borrado de las conversaciones ocurre por detrás y puede tardar unos momentos en completarse. Esto
  se comprobó en el código del producto, no en una instalación. Si los archivos adjuntos se eliminan también del
  almacenamiento está **[sin verificar]**.
- **Qué no se borra:**
  - Los correos que la persona ya recibió y las copias que el equipo haya recibido por aviso de correo.
  - Los archivos exportados antes (4.9, 5.5) que alguien haya guardado.
  - Las cifras de los informes dejan de contar esas conversaciones **[sin verificar]**.
  - Las copias de respaldo ya hechas; esas se eliminan cuando caducan **[según diseño, aún no construido]**.
- **Si se quiere borrar solo una conversación** y conservar al contacto: 3.15.
- **Si la persona vuelve a escribir después**, se crea un contacto nuevo, sin historia.

---

# Parte 5 · Informes y archivos que se descargan

Los informes están en «Informes». Los ve la administradora; un agente no tiene acceso **[sin verificar]**.

## 5.1 Mirar el resumen en vivo

- **Qué es / para qué:** cómo está la atención ahora mismo.
- **Pasos:** «Informes» → «Resumen».
- **El sistema confirma:** el cuadro «Conversaciones abiertas» (abiertas, «Desatendido», «Sin asignar»,
  «Pendientes»), el «Estado del agente» («En línea», «Ocupado», «Fuera de línea»), «Conversaciones por agentes» y
  el mapa «Tráfico de Conversación», que muestra a qué horas y días escriben más los clientes.
- **Quién:** Verónica.

## 5.2 Ver el informe de conversaciones

- **Pasos:** «Informes» → «Conversaciones». Elegir el período («Últimos 7 días», «Últimos 30 días», «Últimos 3
  meses», «Rango de fechas personalizado») y «Agrupar por» día, semana o mes. El interruptor «Horarios» cuenta
  solo el tiempo dentro del horario de atención.
- **El sistema confirma:** las cifras «Conversaciones», «Mensajes recibidos», «Mensajes enviados», «Tiempo de
  primera respuesta», «Tiempo de resolución» y «Número de resoluciones». Con pocos datos: «No hemos recibido
  suficientes puntos de datos para generar el informe. Inténtalo de nuevo más tarde.»
- **Quién:** Verónica.

## 5.3 Ver los informes por agente, etiqueta, bandeja y equipo

- **Pasos:** «Informes» → «Agentes» («Resumen de agentes»), «Etiquetas» («Resumen de etiquetas»), «Bandeja de
  entrada» («Resumen de bandeja de entrada») o «Equipo» («Vista general del equipo»). Pulsar un nombre para ver
  su detalle.
- **El sistema confirma:** las mismas seis cifras de 5.2, separadas por agente, etiqueta, bandeja o equipo.
- **Quién:** Verónica.
- **Cuidado:** estas cifras son datos sobre el trabajo de personas. Usarlas para mejorar la atención y avisar al
  equipo que se miden.

## 5.4 Ver los resultados de la encuesta de satisfacción

- **Pasos:** «Informes» → «Encuestas de Satisfacción». Filtrar por «Agente», «Bandeja de entrada», «Equipo» o
  «Calificación».
- **El sistema confirma:** el resumen de calificaciones y una tabla con contacto, agente, calificación,
  comentario y el enlace a la conversación. Sin respuestas: «No responses yet».
- **Quién:** Verónica.

## 5.5 Descargar los informes

- **Qué es / para qué:** llevar las cifras a una planilla.
- **Pasos:** en cada informe, pulsar su botón de descarga: «Download conversation reports», «Descargar reportes
  de agente», «Descargar reportes de etiquetas», «Descargar reportes de bandeja de entrada», «Descargar informes
  del equipo», «Descargar reportes CSAT». En el mapa de tráfico: «Descargar reporte».
- **El sistema confirma:** se descarga un archivo de planilla (CSV).
- **Quién:** Verónica.
- **Si algo falla:** «Error al descargar los informes CSAT».
- **Qué contiene cada archivo:** ver la tabla «Qué archivos y correos genera». Las columnas exactas de cada
  archivo están **[sin verificar]**.

---

# Parte 6 · Administración de la pyme

Estas tareas son de la **administradora**. En el producto solo hay dos tipos de usuario: «Administrador» y
«Agente». No hay un nivel intermedio en la edición comunitaria.

## 6.1 Agregar, cambiar o quitar agentes

- **Qué es / para qué:** decidir quién atiende.
- **Pasos (diseño de Hefesto):** desde el panel de cliente de Hefesto, la dueña de la cuenta elige qué miembros
  usan Atención **[según diseño, aún no construido]**.
- **Pasos (dentro del producto):**
  1. «Ajustes» → «Agentes» → «Añadir agente».
  2. Completar «Nombre del agente», «Tipo de agente» («Administrador» o «Agente») y «Dirección de correo».
  3. Pulsar «Añadir agente».
  4. Agregar al agente a las bandejas que le toquen (6.8). Sin eso no ve ninguna conversación.
- **El sistema confirma:** «Agente añadido correctamente». La persona recibe un correo de invitación para fijar
  su contraseña; hasta que lo haga figura como «Verificación pendiente» y después como «Verificado».
- **Quién:** Verónica.
- **Si algo falla:** «El correo electrónico del agente ya está en uso, por favor intente otra dirección de correo
  electrónico».
- **Quitar:** en la fila del agente, «Eliminar» → «Sí, eliminar»: «Agente eliminado correctamente». Qué pasa con
  las conversaciones que tenía asignadas está **[sin verificar]**; reasignarlas antes.
- **Requisito:** la invitación necesita el correo de salida del servicio funcionando.

## 6.2 Crear equipos

- **Qué es / para qué:** agrupar agentes por tarea («Ventas», «Despacho») para asignar conversaciones al grupo.
- **Pasos:** «Ajustes» → «Equipos» → «Crear un nuevo equipo». Completar «Nombre del equipo» y «Descripción del
  Equipo»; opcional, marcar «Permitir auto asignar para este equipo.». «Crear equipo». Luego marcar los agentes y
  pulsar «Añadir agentes». «Finalizar».
- **El sistema confirma:** «¡Su equipo está listo!».
- **Quién:** Verónica.
- **Eliminar:** pide escribir el nombre del equipo y avisa: «Al borrar el equipo se quitara la asignación del
  equipo en las conversaciones asignadas a éste equipo.» → «Equipo borrado correctamente.»

## 6.3 Crear la bandeja del chat del sitio

- **Qué es / para qué:** una bandeja de entrada es el lugar donde llegan las conversaciones de un canal. Esta es
  la del chat del sitio web.
- **Pasos:**
  1. «Ajustes» → «Entradas» (así llama el panel a las bandejas de entrada) → «Nuevo buzón» **[sin verificar:
     texto exacto del botón]**.
  2. En «Elija un canal», elegir «Sitio web».
  3. Completar «Nombre del sitio web», «Dominio del sitio web», «Color del widget», «Cabecera de bienvenida» y el
     texto de bienvenida. Opcional: activar «Habilitar bienvenida al canal» y escribir el «Mensaje de bienvenida
     del canal».
  4. En «Establecer tiempo de respuesta», elegir «En algunos minutos», «En unas horas» o «En un día». Es lo que
     verá el visitante; elegir algo que se pueda cumplir.
  5. Pulsar «Crear bandeja de entrada» y agregar los agentes que la atenderán.
- **El sistema confirma:** «¡Tu bandeja de entrada está lista!» y «Has terminado de crear un canal del sitio web.
  Copia el código que se muestra a continuación y pégalo en tu sitio web.»
- **Quién:** Verónica.
- **El paso que no se hace en el panel:** ese código hay que pegarlo en el sitio web de la pyme. Lo hace quien
  mantiene el sitio. Si el sitio lo mantiene Hefesto, se pide a Hefesto.

## 6.4 Ajustar el aspecto del chat

- **Pasos:** en la bandeja, pestaña «Constructor de Widget». Cambiar «Nombre del sitio web», «Cabecera de
  bienvenida», el texto de bienvenida, «Tiempo de respuesta», «Color del widget», la posición («Izquierda» o
  «Derecha») y el tipo de botón («Estándar» o «Burbuja expandida», con el texto «Chatea con nosotros»). La
  pantalla muestra una vista previa. Pulsar «Actualizar ajustes de Widget».
- **El sistema confirma:** «Configuración de Widget actualizada correctamente».
- **Quién:** Verónica.
- **Lo que no se puede cambiar:** el texto «Desarrollado por Chatwoot» al pie del chat.

## 6.5 Pedir datos antes de conversar

- **Pasos:** en la bandeja, pestaña «Pre-formulario de chat». Activar «Activar formulario de pre-chat», escribir
  el «Mensaje de prechat» y elegir qué campos pedir y cuáles son obligatorios (nombre, correo, teléfono).
  «Actualizar».
- **El sistema confirma:** «Configuración de bandeja de entrada actualizada correctamente».
- **Quién:** Verónica.
- **Alternativa más liviana:** en la pestaña «Ajustes», «Activar caja de recolección de correo electrónico» pide
  solo el correo, después del primer mensaje.
- **Recomendación:** pedir lo mínimo. El mensaje de prechat es un buen lugar para decir para qué se usan los
  datos y cómo pedir su borrado.

## 6.6 Definir el horario de atención

- **Qué es / para qué:** que el chat diga cuándo hay alguien y responda solo fuera de horario.
- **Pasos:** en la bandeja, pestaña «Horarios». Activar «Habilite la disponibilidad de atención para esta bandeja
  de entrada». Escribir el «Mensaje no disponible para visitantes». En «Establecer sus horas semanales», marcar
  cada día («Activar la disponibilidad para este día») con sus horas, y elegir la zona horaria. Pulsar «Actualice
  las horas de atención».
- **El sistema confirma:** «Configuración de bandeja de entrada actualizada correctamente» **[sin verificar: si
  esta pestaña usa ese mismo aviso]**.
- **Quién:** Verónica.
- **Límites reales, según la documentación oficial:**
  - El horario es **por bandeja**: si hay chat y correo, se configura en cada una.
  - **No hay calendario de feriados.** Para un feriado hay que marcar ese día como cerrado a mano y volver a
    abrirlo después.
  - Fuera de horario los mensajes **siguen entrando**; nada se bloquea.
  - El aviso de fuera de horario sale como máximo una vez al día por conversación.

## 6.7 Activar la encuesta de satisfacción

- **Pasos:** en la bandeja, pestaña «Encuestas de Satisfacción». Activar «Habilitar Encuesta de Satisfacción»,
  elegir el tipo de respuesta («Display type»: caritas o estrellas), escribir el «Mensaje» y, si se quiere,
  definir la regla («Survey rule») para enviarla solo a conversaciones con ciertas etiquetas, o sin ellas.
  «Actualizar». Parte de esta pantalla está en inglés.
- **El sistema confirma:** «CSAT settings updated successfully».
- **Quién:** Verónica.
- **Para saber:** viene apagada. Se envía cuando un agente resuelve la conversación, y «CSAT surveys are sent
  only once per conversation». Los resultados están en 5.4.

## 6.8 Elegir quién atiende cada bandeja y el reparto automático

- **Pasos:** en la bandeja, pestaña «Colaboradores». En «Agentes», agregar o quitar personas («Añadir o quitar
  agentes de esta bandeja de entrada»). En «Asignación de conversación», activar o apagar «Activar asignación
  automática». «Actualizar».
- **El sistema confirma:** «Auto-asignación actualizada correctamente».
- **Quién:** Verónica.
- **Para saber:** con el reparto automático, cada conversación nueva se asigna sola a un agente de la bandeja que
  esté en línea. Poner un tope de conversaciones por agente es una función de pago: no está disponible.

## 6.9 Crear una bandeja de correo

- **Qué es / para qué:** que los correos a la dirección de atención de la pyme entren a la misma bandeja.
- **Pasos:** «Ajustes» → «Entradas» → nuevo → «E-mail». En «Selecciona tu proveedor de correo», elegir el
  proveedor o la opción de otro proveedor, y entregar los datos de la casilla (recepción «IMAP» y envío «SMTP»).
  «Crear canal de email».
- **El sistema confirma:** «¡Tu bandeja de entrada está lista!». Si faltan los datos de la casilla, el panel
  avisa en inglés que sin ellos no se procesará ningún correo.
- **Quién:** Verónica, con ayuda de quien administra el correo de la pyme.
- **Límites:** el kit de Hefesto **no trae el correo entrante configurado**. Conectar una casilla exige los datos
  de acceso de esa casilla, que son de la pyme. La conexión directa con proveedores grandes de correo (el botón
  de ingreso con la cuenta del proveedor) necesita una configuración de Hefesto que no está hecha: **[según
  diseño, aún no construido]**.

## 6.10 Crear etiquetas

- **Pasos:** «Ajustes» → «Etiquetas» → «Añadir etiqueta». Completar «Nombre de la etiqueta», «Descripción» y
  «Color»; marcar «Mostrar etiqueta en la barra lateral» para tenerla a mano. «Crear».
- **El sistema confirma:** «Etiqueta añadida correctamente».
- **Quién:** Verónica.
- **Si algo falla:** «Sólo letras, números, guión y guión bajo son permitidos» (sin espacios ni tildes: `despacho`,
  `cambio-producto`) · «La longitud mínima es de 2 caracteres».

## 6.11 Crear respuestas predefinidas

- **Pasos:** «Ajustes» → «Respuestas predefinidas» → «Añadir respuesta predefinida». Completar «Código corto»
  (por ejemplo `pedido`) y «Mensaje». «Enviar».
- **El sistema confirma:** «Respuesta predefinida añadida correctamente.»
- **Quién:** Verónica.
- **Si algo falla:** «El código corto es requerido.» · «El mensaje es obligatorio.»

## 6.12 Crear una automatización

- **Qué es / para qué:** que el sistema haga solo lo repetitivo: etiquetar, asignar, avisar.
- **Pasos:**
  1. «Ajustes» → «Automatización» → «Create Automation».
  2. Completar «Nombre de regla» y «Descripción».
  3. En «Evento», elegir cuándo se dispara: «Conversación creada», «Conversación actualizada», «Mensaje creado»,
     «Conversación Resuelta» o «Conversación abierta».
  4. En «Condiciones», decir a cuáles aplica (por bandeja, por texto del mensaje, por estado, entre otras).
  5. En «Acciones», elegir qué hacer: «Asignar al agente», «Asignar equipo», «Añadir etiqueta», «Eliminar
     etiqueta», «Enviar mensaje», «Añadir una nota privada», «Enviar un email al equipo», «Enviar transcripción
     por correo», «Cambiar prioridad», «Silenciar Conversación», «Posponer conversación», «Resolver
     conversación», «Abrir conversación», «Enviar archivo adjunto».
  6. «Crear».
- **El sistema confirma:** «Regla de automatización añadida correctamente».
- **Quién:** Verónica.
- **Ejemplo:** evento «Conversación creada», condición: el mensaje contiene «despacho» → acciones «Añadir
  etiqueta» `despacho` y «Asignar equipo» Despacho.
- **Si algo falla:** «Se requiere al menos una condición» · «Se requiere al menos una acción».
- **Pausar o copiar:** el interruptor de cada regla la apaga («Regla de automatización desactivada con éxito») y
  «Clonar» la duplica.
- **Dos acciones que no son para este servicio:**
  - «Enviar Evento de Webhook» manda los datos de la conversación a una dirección de internet que se escribe a
    mano. **No usarla** sin acordarlo con Hefesto: saca datos de clientes fuera del servicio.
  - «Añadir SLA» corresponde a una función de pago; no está disponible.

## 6.13 Agregar datos propios a contactos y conversaciones

- **Qué es / para qué:** anotar algo propio del negocio (número de pedido, sucursal).
- **Pasos:** «Ajustes» → «Atributos personalizados» → «Añadir atributo personalizado». Elegir si aplica a
  contactos o a conversaciones, el nombre y el tipo (texto, número, lista, fecha).
- **El sistema confirma:** «Atributo personalizado añadido correctamente!». El campo aparece en el panel derecho
  de la conversación o en la ficha del contacto.
- **Quién:** Verónica.
- **Para saber:** exigir que un atributo esté lleno antes de resolver es una función de pago; no está disponible.

## 6.14 Ajustar la cuenta: nombre, idioma y cierre automático

- **Pasos:** «Ajustes» → «Configuración de la cuenta». Cambiar «Nombre de cuenta» e «Idioma del sitio». En
  «Auto-resolver conversaciones», definir tras cuánto tiempo sin actividad una conversación se resuelve sola.
  «Actualizar ajustes».
- **El sistema confirma:** «Configuración de cuenta actualizada correctamente».
- **Quién:** Verónica.
- **Peligro en esta pantalla:** al final hay una sección «Delete your Account» con el botón «Delete Your
  Account». **No pulsarlo**: marca para borrado toda la cuenta de atención, con contactos y conversaciones. Darse
  de baja del servicio se hace desde el panel de Hefesto **[según diseño, aún no construido]**. Si se pulsó por
  error, la misma pantalla ofrece «Cancel Scheduled Deletion» antes de la fecha indicada; avisar a Hefesto de
  inmediato.

## 6.15 Mostrar un mensaje proactivo en el sitio

- **Qué es / para qué:** que el chat se abra solo con un mensaje en una página concreta («¿Dudas con el
  despacho? Escríbenos»).
- **Pasos:** «Campañas» → «Live Chat» → «Crear campaña». Elegir la bandeja, el mensaje, la página donde aparece y
  tras cuántos segundos.
- **El sistema confirma:** «Campaña de Live Chat creada con éxito».
- **Quién:** Verónica.
- **Para saber:** solo funciona en el chat del sitio. Las campañas por SMS y WhatsApp del mismo menú no están
  disponibles en este servicio.

## 6.16 Pedir algo a Hefesto

- **Qué es / para qué:** lo que la pyme no puede o no debe cambiar sola.
- **Qué se pide:** pegar el código del chat en el sitio (si el sitio lo mantiene Hefesto), el correo de salida
  del servicio, conectar una casilla de correo, la extracción completa de los datos de una persona, restaurar un
  respaldo, cualquier conexión con otros programas (menú «Integraciones», «Bots», webhooks) y la baja del
  servicio.
- **Pasos:** escribir a soporte de Hefesto desde el panel de cliente **[según diseño, aún no construido]**.
- **Quién:** Verónica → Tomás.

## 6.17 Activar el servicio

- **Qué es / para qué:** el alta.
- **Pasos:** en el panel de cliente de Hefesto, abrir el catálogo, leer la ficha de Atención y el aviso de
  tratamiento de datos, aceptar el contrato de encargo y pulsar «Activar». Al terminar, llega un aviso con el
  acceso **[según diseño, aún no construido]**. Precio: **[precio por definir]**.
- **Quién:** Verónica (dueña de la cuenta Hefesto).
- **Para saber:** Atención pide más memoria que los otros servicios de Hefesto. Por eso el diseño lo deja solo
  para ciertos planes, y si en ese momento no hay capacidad el alta queda en espera, con aviso y sin cobro
  **[según diseño, aún no construido]**.

---

# Parte 7 · Lo que el servicio hace solo

- **Crea el contacto** la primera vez que alguien escribe, y junta sus conversaciones siguientes en la misma
  ficha mientras se le pueda reconocer.
- **Saluda** al iniciar una conversación, si la bienvenida está activada.
- **Avisa la disponibilidad** en el chat: en línea, ausente, y cuándo vuelve la atención según el horario.
- **Responde fuera de horario** con el mensaje definido, una vez al día por conversación.
- **Reparte las conversaciones nuevas** entre los agentes en línea, si la asignación automática está activa.
- **Avisa a los agentes** por correo, por el navegador y con sonido, según lo que cada uno eligió en su perfil.
- **Reabre** una conversación pospuesta cuando llega la fecha o el cliente responde.
- **Envía la encuesta** al resolver.
- **Cierra conversaciones sin actividad**, si la administradora activó «Auto-resolver conversaciones».
- **Ejecuta las automatizaciones** que la pyme creó.
- **Marca desconectado** a quien dejó de usar el panel, si esa persona lo activó.
- **No borra nada por antigüedad.** El producto no elimina conversaciones viejas por sí solo **[sin verificar:
  que no exista un ajuste de retención en la versión instalada]**. Si la pyme define un plazo de conservación,
  hay que aplicarlo a mano o pedirlo a Hefesto.
- **Respaldo cifrado con prueba de restauración** **[según diseño, aún no construido]**.

# Edición comunitaria y funciones de pago

Atención usa **solo la edición comunitaria**. Hefesto no activa funciones de pago del producto.

**Incluido en la edición comunitaria (lo que documenta este manual):** chat del sitio, bandeja de correo,
conversaciones con estados, asignación, prioridad, notas privadas y menciones, etiquetas, respuestas
predefinidas, macros, contactos (ficha, notas, filtros, combinar, importar, exportar, eliminar), equipos,
automatizaciones, atributos personalizados, horario de atención, formulario previo, encuesta de satisfacción,
mensajes proactivos del chat, informes y su descarga.

**De pago en el producto: NO disponible en este servicio.** La página oficial de planes para instalación propia
las lista así:

| Función de pago | Qué significa para la pyme |
|---|---|
| Marca propia (quitar o cambiar el nombre del software) | El chat y la encuesta muestran «Desarrollado por Chatwoot»; la página de ingreso dice «Iniciar sesión en Chatwoot» |
| Roles y permisos a medida | Solo existen «Administrador» y «Agente». No hay supervisor ni permisos por persona |
| Tope de conversaciones por agente | El reparto automático no limita cuántas recibe cada uno |
| Acuerdos de tiempo de respuesta (SLA) | No hay plazos de respuesta con alertas. El menú «SLA» y la acción «Añadir SLA» no sirven |
| Registro de auditoría | No hay historial de quién cambió qué en los ajustes. El menú «Auditoría de registros» no sirve |
| Ingreso corporativo (SAML) | La pantalla lo dice en inglés: «The SAML SSO feature is only available in the Enterprise plans.» |
| Asistente con inteligencia artificial («Capitán») | No hay respuestas automáticas con IA. El menú «Capitán» no sirve |
| Llamadas de voz | No hay canal telefónico. El menú «Llamadas» no sirve |

Además, según los textos del propio panel:

- **«Empresas»** (agrupar contactos por empresa): el panel muestra «Upgrade to use Companies». No disponible.
- **Atributos obligatorios antes de resolver:** el panel muestra «Upgrade to use required attributes». No
  disponible.
- **Continuidad por correo** y **envío de transcripción:** el archivo de idioma trae avisos de plan de pago para
  ambos. Si aplican a la edición comunitaria instalada está **[sin verificar]**; hasta confirmarlo, no ofrecerlos
  como seguros.

**Lo que la pyme va a ver igual:** varios de esos menús aparecen en el panel aunque no funcionen, y algunos
muestran un botón «Actualizar ahora» que invita a pagar al fabricante. No es un cobro de Hefesto y no hay que
pulsarlo. Si Hefesto puede ocultar esos menús sin tocar el código está **[sin verificar]**.

**Canales que el producto ofrece y este servicio no entrega hoy:** WhatsApp, Facebook, Instagram, Telegram, SMS,
Line y otros aparecen en «Elija un canal». Cada uno exige una cuenta de la pyme con ese proveedor y una
configuración que Hefesto aún no construye. En particular **WhatsApp depende de una integración de Hefesto que
aún no existe y de una cuenta de la pyme con el proveedor**.

# Qué archivos y correos genera

| Qué | Quién lo recibe | Qué contiene |
|---|---|---|
| Transcripción de una conversación (correo) | El cliente, el agente u otra dirección | Los mensajes de esa conversación, en orden. Si incluye las notas privadas: [sin verificar]; revisarlo antes de enviarla a un cliente |
| Exportación de contactos (archivo CSV) | La administradora; aviso por correo y descarga en «Datos» durante 30 días | Una fila por contacto con los datos de su ficha. Sin conversaciones. Columnas exactas [sin verificar] |
| Informe de conversaciones (CSV) | Quien lo descarga | Las cifras del período: conversaciones, mensajes, tiempos de primera respuesta y de resolución [columnas sin verificar] |
| Informe de agentes (CSV) | Quien lo descarga | Las mismas cifras, una fila por agente [columnas sin verificar] |
| Informe de etiquetas, de bandejas y de equipos (CSV) | Quien lo descarga | Las mismas cifras, por etiqueta, bandeja o equipo [columnas sin verificar] |
| Informe de encuestas (CSV) | Quien lo descarga | Una fila por respuesta: contacto, agente, calificación, comentario, conversación [columnas sin verificar] |
| Informe del mapa de tráfico (CSV) | Quien lo descarga | Cantidad de conversaciones por día y hora [sin verificar] |
| Filas rechazadas de una importación (CSV) | La administradora | Las filas que no entraron, para corregirlas |
| Archivos adjuntos | Quien los descarga desde la conversación | El archivo original que envió el cliente o el agente |
| Correo de invitación | El agente nuevo | Enlace para confirmar y fijar su contraseña |
| Correo para restablecer contraseña | Quien olvidó su clave | Enlace para cambiarla |
| Correos de aviso | Cada agente, según su perfil | Aviso de conversación nueva, asignada, mención o mensaje nuevo |
| Códigos de respaldo del segundo paso | Cada usuario | Los códigos para entrar si pierde el teléfono |

Todos los correos dependen del correo de salida del servicio, que configura Hefesto. Los correos del sistema
pueden llevar el nombre del software **[sin verificar]**.

# Datos personales (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027): quién hace qué

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.

- **La pyme es la responsable** de los datos de sus clientes. **Hefesto es el encargado**: los trata solo para
  operar el servicio.
- **Qué se guarda de cada persona:** nombre, correo, teléfono, ciudad y país si se anotan; todo lo que escribió y
  los archivos que envió; las notas que el equipo dejó sobre ella; sus calificaciones; y, cuando escribe por el
  chat del sitio, datos de su navegador, sistema operativo y dirección IP.
- **Los mensajes pueden traer cualquier cosa.** Una persona puede escribir su RUT, una dirección o un dato de
  salud sin que nadie se lo pida. Conviene decir en el saludo qué no enviar por el chat.
- **Acceso:** el producto no entrega un archivo por persona. La pyme arma la respuesta con la ficha, las notas y
  las transcripciones (4.10).
- **Rectificación:** la pyme corrige la ficha (4.2).
- **Borrado:** la administradora elimina el contacto, y con él sus conversaciones (4.11). El cliente final no
  puede borrarse por su cuenta.
- **Quién puede:** solo quien tenga el tipo «Administrador» puede exportar contactos, eliminar contactos y
  eliminar conversaciones. Un «Agente» no.
- **Conservación:** el producto no borra por antigüedad. El plazo lo decide la pyme y hoy se aplica a mano.
- **Lo que queda fuera del panel:** correos ya enviados, archivos descargados y copias de respaldo vigentes.
- Este manual no entrega plazos ni asesoría legal: describe lo que el producto permite.

# Casos «qué pasa si…»

| Qué pasa si… | Respuesta |
|---|---|
| …el cliente escribe y no hay nadie conectado | Ve «Estamos ausentes en este momento». El mensaje queda en la bandeja y se responde al volver. |
| …el cliente cierra la página antes de la respuesta | Si vuelve desde el mismo navegador, ve la respuesta y «Tienes mensajes no leídos». Que le llegue por correo depende de un ajuste sin verificar (1.5). |
| …el cliente no dejó correo ni teléfono | Solo se le puede responder por el chat, mientras vuelva al sitio. Para evitarlo, pedir el correo (6.5). |
| …dos agentes abren la misma conversación | El panel muestra quién la tiene asignada. La regla del equipo: quien responde, primero pulsa «Asignar a mi». |
| …escribí una respuesta en «Nota privada» por error | El cliente no la recibió. Copiar el texto y enviarlo desde «Responder». |
| …escribí una nota interna en «Responder» por error | El cliente la recibió. Se puede eliminar el mensaje en el panel (3.15), pero si ya la leyó o le llegó por correo, no se retira. |
| …es feriado | No hay calendario de feriados: marcar el día como cerrado a mano y volver a abrirlo después (6.6). |
| …un agente dice que no ve conversaciones | No está agregado a ninguna bandeja (6.8). |
| …la invitación del agente no llega | Depende del correo de salida del servicio. Revisar no deseados y avisar a Hefesto. |
| …la misma persona aparece dos veces | Escribió por dos canales o desde dos navegadores. Combinar las fichas (4.5). |
| …alguien pide sus datos | No hay descarga por persona: armar la respuesta a mano (4.10). |
| …alguien pide que lo borren | La administradora elimina el contacto; se van sus conversaciones (4.11). Luego vuelve a escribir: entra como contacto nuevo. |
| …se eliminó un contacto por error | No hay papelera. Solo queda pedir a Hefesto una restauración desde respaldo [según diseño, aún no construido], que devuelve todo el servicio a una fecha anterior. |
| …un agente deja la pyme | Reasignar sus conversaciones y eliminarlo en «Agentes» (6.1). Quitarle el acceso en Hefesto no basta: su cuenta dentro del producto sigue existiendo hasta que se elimina ahí [según diseño, aún no construido: que Hefesto lo haga en un solo paso]. |
| …alguien entra con su contraseña en vez de pasar por Hefesto | El producto lo permite: el ingreso con contraseña no se puede apagar en la edición comunitaria [sin verificar]. Por eso cada persona debe activar el segundo paso (2.3). |
| …aparece un botón «Actualizar ahora» o un menú que pide pagar | Es una función de pago del fabricante. No está incluida y no hay que pulsarlo. |
| …aparece un aviso de que hay una versión nueva del software | Las actualizaciones las hace Hefesto. No requiere acción de la pyme. |
| …quiero atender WhatsApp | Hoy no. Depende de una integración de Hefesto aún no construida y de una cuenta de la pyme con el proveedor. |
| …necesito un supervisor que vea informes pero no cambie ajustes | No existe ese nivel en la edición comunitaria. O es «Administrador» o es «Agente». |
| …pulsé «Delete Your Account» | Avisar a Hefesto de inmediato. La pantalla permite cancelar con «Cancel Scheduled Deletion» antes de la fecha indicada (6.14). |
| …la pyme deja el servicio | Puede llevarse sus contactos (4.9) y sus informes (5.5). Las conversaciones no tienen exportación propia en el panel; la exportación completa al retirarse es [según diseño, aún no construido]. |

# Matriz de cobertura por rol

| Área | Cliente final (Camila) | Agente (Felipe) | Administradora (Verónica) | Operación Hefesto (Tomás) |
|---|---|---|---|---|
| Chat del sitio, encuesta, transcripción propia | usa | — | — | — |
| Conversaciones de sus bandejas (responder, notas, etiquetas, estados) | — | gestiona | gestiona | — |
| Conversaciones de otras bandejas | — | sin acceso | gestiona | — |
| Eliminar conversaciones | — | sin acceso | gestiona | — |
| Contactos (ver, agregar, corregir, notas) | — | gestiona | gestiona | — |
| Importar, exportar y eliminar contactos | — | sin acceso | gestiona | — |
| Acceso y borrado de datos de una persona | lo pide | deriva | resuelve | asiste |
| Macros | — | las suyas | todas | — |
| Informes y descargas | — | sin acceso [sin verificar] | ve y descarga | — |
| Agentes y equipos | — | sin acceso | gestiona | ejecuta desde Hefesto [según diseño] |
| Bandejas, chat, horario, encuesta | — | sin acceso | gestiona | asiste |
| Etiquetas, respuestas predefinidas, automatizaciones, atributos | — | usa | gestiona | — |
| Integraciones, bots, webhooks, conexión de correo | — | sin acceso | puede, pero no debe sin acordarlo | acuerda y configura |
| Instalación, actualizaciones, correo de salida, respaldos | — | sin acceso | sin acceso (pide) | gestiona |

**Advertencia sobre esta matriz:** el producto solo distingue «Administrador» y «Agente». Para poder exportar,
borrar datos de una persona y configurar bandejas, la pyme necesita el tipo «Administrador», y ese tipo también
permite conectar otros programas, crear agentes y borrar la cuenta. La fila «puede, pero no debe» depende hoy de
un acuerdo, no de un candado.

---

# Manuales por rol

## Manual de Camila (quien escribe por el chat)

**Quién eres y qué vas a lograr:** quieres una respuesta de la tienda sin llamar por teléfono ni esperar un
correo.

1. **Abres el chat** en el sitio y escribes (1.1).
2. **Dejas tu nombre y tu correo** si te los piden, para que te puedan responder aunque cierres la página (1.2).
3. **Mandas una foto o un archivo** si ayuda (1.4).
4. Si escribes **fuera de horario**, tu mensaje queda igual y te dicen cuándo vuelven (1.3).
5. **Vuelves más tarde** desde el mismo navegador y sigues la conversación (1.5).
6. **Calificas la atención** al final, si quieres (1.6).
7. **Pides una copia** de la conversación a tu correo (1.7).
8. Si quieres saber **qué datos tuyos guarda la tienda, o que los borren**, se lo pides a la tienda (1.9).

*Para tener en cuenta:* no escribas por el chat claves ni datos que no quieras dejar guardados. Lo que envías
queda registrado en la tienda.

## Manual de Felipe (agente)

**Quién eres y qué vas a lograr:** respondes a los clientes con rapidez y dejas cada caso ordenado para quien
venga después.

*Tu día:*
1. **Entras** al panel (2.1) y te pones «En línea» (2.4).
2. **Miras «Sin asignar» y «Mías»**, ordenadas por la respuesta pendiente más larga (3.1).
3. **Tomas una conversación** con «Asignar a mi» (3.2).
4. **Miras la ficha** del contacto y sus conversaciones anteriores (4.1).
5. **Respondes**, apoyándote en las respuestas predefinidas (3.3, 3.4).
6. Si necesitas ayuda, **dejas una nota privada** y mencionas a quien sabe (3.5), o **derivas** (3.8).
7. **Etiquetas** la conversación y, si corresponde, marcas la **prioridad** (3.6, 3.7).
8. Si falta algo del cliente, **pospones** hasta su respuesta (3.9).
9. **Resuelves** (3.10). El cliente recibe la encuesta.
10. Revisas **«Menciones»** antes de irte y te pones «Desconectado».

*Cuando ocurra:*
- Corriges un dato del contacto o dejas una nota (4.2, 4.3).
- El cliente pide copia de la conversación: **«Enviar Transcripción»** (3.13).
- Alguien pide sus datos o que lo borren: **se lo pasas a Verónica**. Tú no puedes exportar ni eliminar contactos.

*Lo que conviene recordar:* mira la pestaña antes de enviar («Responder» llega al cliente, «Nota privada» no);
no escribas en las notas nada que no se le pueda mostrar a la persona; no compartas tu «Token de acceso».

## Manual de Verónica (administradora de la pyme)

**Quién eres y qué vas a lograr:** dejas el servicio armado para tu equipo, miras cómo va la atención y respondes
por los datos de tus clientes.

*Al comenzar (una vez):*
1. **Activas Atención** desde el panel de Hefesto (6.17) **[según diseño, aún no construido]**. Precio: **[precio
   por definir]**.
2. **Creas la bandeja del chat** y haces pegar el código en tu sitio (6.3). Ajustas su aspecto (6.4).
3. **Defines qué datos pedir** antes de conversar (6.5), **el horario** (6.6) y **la encuesta** (6.7).
4. **Agregas a tu equipo** y lo pones en las bandejas (6.1, 6.8). Si son varios, **creas equipos** (6.2).
5. **Creas etiquetas y respuestas predefinidas** (6.10, 6.11).
6. **Activas tu segundo paso de seguridad** y pides a cada agente que haga lo mismo (2.3).
7. Si quieres recibir también los correos de atención, **pides a Hefesto** conectar la casilla (6.9, 6.16).

*Cada semana:*
8. **Miras el resumen** y las conversaciones «Desatendido» (5.1).
9. **Revisas los informes** y las encuestas (5.2, 5.3, 5.4).
10. **Ajustas** respuestas predefinidas y automatizaciones según lo que más se repite (6.11, 6.12).

*Cuando ocurra:*
11. **Entregas a una persona la copia de sus datos** (4.10) o **la eliminas** (4.11).
12. **Exportas los contactos** o **descargas informes** (4.9, 5.5).
13. **Das de baja a un agente** que se fue (6.1).
14. **Marcas un feriado** en el horario (6.6).

*Lo que no debes tocar sin hablar con Hefesto:* «Integraciones», «Bots», la acción «Enviar Evento de Webhook» y
«Delete Your Account».

---

# Cómo usar esto

## Para los manuales

- Uno por persona, ordenado como su día real (los tres de arriba). Cada uno abre con «quién eres y qué vas a
  lograr».
- La guía de Camila es además el texto de ayuda que la pyme puede poner en su sitio junto al chat.
- Antes de publicar cualquier manual: instalar el servicio de prueba en la versión que se va a ofrecer, recorrer
  cada tarea con un usuario «Agente» y otro «Administrador», y reemplazar las marcas [sin verificar] por el texto
  real de la pantalla. Poner atención a las pantallas en inglés y a los menús de funciones de pago.

## Para los guiones

- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol y solo con datos ficticios.
