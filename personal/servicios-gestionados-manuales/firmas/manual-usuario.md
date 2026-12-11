# Firmas — Catálogo funcional y manual de usuario

> **Firmas** es el servicio de Hefesto para que una pyme envíe un documento y otra persona lo complete y lo firme
> en línea, desde su computador o su teléfono, sin imprimir ni escanear.
> Tiene dos caras: la **página de firma** (la abre quien recibe el enlace, sin crear cuenta) y el **panel** donde
> la pyme prepara plantillas, envía y hace seguimiento.
> Funciona con DocuSeal, software libre bajo AGPL-3.0. Código fuente: <https://github.com/docusealco/docuseal>.
> Hefesto no está afiliado a DocuSeal.

## Nota inicial: cómo leer este documento

- **Nada de esto se probó en vivo.** El servicio aún no está disponible y no había una instalación donde entrar.
  Los nombres de pantallas, botones y mensajes salen de los archivos de idioma español de DocuSeal 3.3.2 (la
  versión que fija el kit de Hefesto): `config/locales/i18n.yml`, y los textos de la página de firma y del editor
  de plantillas. Se citan tal cual, incluso cuando la traducción es rara. Qué botón aparece en qué pantalla se
  dedujo leyendo las pantallas del código publicado y la documentación oficial (docuseal.com), no viéndolas
  funcionar.
- Lo que no se pudo confirmar en esas fuentes lleva la marca **[sin verificar]**.
- Lo que depende de Hefesto y todavía no existe lleva la marca **[según diseño, aún no construido]**: alta en un
  clic, ingreso con la cuenta Hefesto y respaldos.
- **Edición libre solamente.** El producto tiene una edición de pago («Pro»). Este manual documenta solo lo que
  trae la edición libre. Lo que es Pro está listado aparte (sección «Lo que es Pro y por lo tanto no está») y
  **no está disponible** en Firmas.
- **Alcance legal, sin matices:** Firmas produce una **firma electrónica simple**. **No es firma electrónica
  avanzada** de la Ley 19.799, no reemplaza a un prestador de servicios de certificación acreditado ni a una
  notaría. Qué documentos exigen firma avanzada o intervención notarial es una **evaluación legal pendiente**.
  Este manual no afirma validez legal para ningún tipo de documento. El contrato de arriendo del ejemplo ilustra
  el recorrido de pantallas, nada más.
- Los datos de ejemplo son ficticios (correos `@ejemplo.cl`, RUT `11.111.111-K`, inválido a propósito).
- Precio del servicio: **[precio por definir]**.
- Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**.

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es **Propiedades Los Canelos**, una corredora de propiedades ficticia.

- **Julián Soto** — firmante (arrendatario) · foto: `demo/assets/julian.png` · va a arrendar un departamento;
  quiere leer el contrato con calma y firmarlo desde el teléfono. Correo: `julian.soto@ejemplo.cl`.
- **Elena Paredes** — firmante (propietaria) · foto: `demo/assets/elena.png` · dueña del departamento; firma
  después de Julián. Correo: `elena.paredes@ejemplo.cl`.
- **Camila Rojas** — prepara y envía · foto: `demo/assets/camila.png` · ejecutiva de la corredora; quiere mandar
  el contrato sin perseguir a nadie con papeles y saber en qué va cada uno.
- **Patricio Lagos** — administrador de la pyme · foto: `demo/assets/patricio.png` · dueño de la corredora;
  decide quién entra, cómo se firma y responde cuando alguien pregunta por sus datos.
- **Tomás Rivas** — operación de Hefesto · foto: `demo/assets/tomas.png` · mantiene el servicio funcionando:
  instalación, envío de correos, actualizaciones, respaldos. No prepara ni envía documentos por la pyme.

> Prompt de cada retrato (se generan aparte, una sola vez por personaje): rostro ficticio, expresión amable,
> fondo neutro, foto tipo carnet. Julián: hombre de unos 30 años. Elena: mujer de unos 65. Camila: mujer de unos
> 35. Patricio: hombre de unos 50. Tomás: hombre de unos 35. Nunca una persona real.

# El recorrido de un caso (de punta a punta)

**Julián** va a arrendar un departamento que administra Propiedades Los Canelos. Un martes le llega un correo:
«Has sido invitado/a a firmar el "Contrato de arriendo"». Pulsa «Revisar y Firmar», se abre el contrato en su
teléfono, completa su RUT y su domicilio, dibuja su firma con el dedo y pulsa «Firmar y Completar». Ve el
mensaje «¡El documento ha sido firmado!» y descarga su copia.

Ese correo lo había enviado **Camila**. Ella tiene una plantilla del contrato con los campos ya puestos: unos
para el arrendatario, otros para la propietaria. Al enviar, anotó a Julián como primera parte y a **Elena** como
segunda, y dejó marcado «Conservar orden»: a Elena no le llega nada hasta que Julián termine.

Cuando Julián firma, a Elena le llega su invitación. Elena no la abre. Dos días después Camila ve en el panel
que el envío sigue «Enviado» para Elena y pulsa «Reenviar email». Elena firma esa tarde.

Con las dos firmas, el envío queda «Completado». A Julián y a Elena les llega un correo con su copia. Camila
descarga del panel el documento firmado y el «Registro de Auditoría», que dice quién hizo qué, a qué hora y
desde qué dirección de red. Cuando el arriendo queda cerrado, archiva el envío.

Meses después Julián le escribe a la corredora: quiere saber qué datos suyos guardan. **Patricio** busca sus
envíos, descarga el contrato y el registro de auditoría, y se los entrega. **Tomás**, de Hefesto, no intervino
en nada de esto: su trabajo fue que los correos salieran, que el servicio estuviera al día y que hubiera
respaldo.

**Traspasos:** lo que Julián y Elena hacen en la página de firma aparece en el panel como estado de su parte.
Lo que Camila envía produce los documentos que Patricio usa para responder solicitudes. Lo que la pyme no debe
cambiar por su cuenta (correo de salida, almacenamiento, conexiones con otros sistemas) lo cambia Tomás a
pedido.

---

# Parte 1 · Lo público: quien recibe el enlace y firma

Quien firma no crea cuenta ni instala nada. Todo ocurre en la página que abre el enlace.

## 1.1 Abrir la invitación

- **Qué es / para qué:** la puerta de entrada del firmante: un correo con un botón.
- **Pasos:**
  1. Abrir el correo. Dice: «Hola», «Has sido invitado/a a firmar el "Contrato de arriendo".» y trae el botón
     «Revisar y Firmar». Cierra con «Por favor, contáctanos respondiendo a este correo si tienes alguna
     pregunta.» y el nombre de la pyme.
  2. Pulsar «Revisar y Firmar».
- **El sistema confirma:** se abre el documento, con los campos que le tocan a esa persona resaltados.
- **Quién:** el firmante (Julián, Elena).
- **Para saber:**
  - Asunto del correo: «Estás invitado/a a firmar un documento» **[sin verificar: es el texto del archivo de
    idioma; no se comprobó que sea el asunto por omisión]**.
  - Al pie del correo aparece «Enviado usando el software de código abierto de DocuSeal.» Es la atribución del
    producto y se conserva.
  - El enlace es personal: quien lo tenga puede firmar como esa persona. No reenviarlo.
- **Si algo falla:** «El formulario ha sido archivado.» (la pyme retiró el envío) · «El formulario expiró el
  {fecha}» (venció el plazo que fijó la pyme) · «El documento ya ha sido firmado».

## 1.2 Pasar la verificación por correo (si la pyme la pidió)

- **Qué es / para qué:** un paso extra antes de ver el documento: un código que llega al mismo correo. Comprueba
  que quien abre el enlace tiene acceso a esa casilla. No comprueba quién es la persona.
- **Pasos:**
  1. La página avisa: «El remitente ha solicitado autenticación de dos factores mediante una contraseña de un
     solo uso enviada a tu correo electrónico».
  2. Abrir el correo con el código («Tu código de verificación para acceder a "Contrato de arriendo":»).
  3. Escribir el código y continuar.
- **El sistema confirma:** se abre el documento.
- **Quién:** el firmante.
- **Si algo falla:** «Código inválido» · «Demasiados intentos.» · «Reenviar código».
- Que esta verificación esté incluida en la edición libre: **[sin verificar]**. La verificación por teléfono
  (SMS) es Pro y no está disponible.

## 1.3 Completar los campos

- **Qué es / para qué:** llenar lo que el documento le pide a esa persona: texto, fecha, casillas, un archivo.
- **Pasos:**
  1. Pulsar «Comenzar ahora» **[sin verificar: en qué casos aparece este botón inicial]**.
  2. Completar el campo resaltado y pulsar «siguiente». La página avanza campo por campo y muestra el
     «Progreso del formulario».
  3. En un campo de fecha se puede usar «Establecer Hoy». En uno de archivo o imagen, «Haz clic para cargar» o
     «Tomar foto».
- **El sistema confirma:** cada campo completado queda escrito sobre el documento.
- **Quién:** el firmante.
- **Si algo falla:** «Por favor, complete todos los campos obligatorios» · «El valor no es válido» · «Debe ser
  una dirección de correo electrónico válida» · «Debe contener solo números».
- **Para saber:** el producto no trae validación de RUT chileno. Un campo «RUT» es un campo de texto: acepta
  lo que la persona escriba.

## 1.4 Firmar

- **Qué es / para qué:** poner la firma. Es una imagen de la firma, hecha por la persona en ese momento.
- **Pasos:**
  1. Llegar al campo de firma.
  2. Elegir cómo: «Dibujar» (con el dedo o el ratón), «Escribir» (teclea su nombre; «Escribe la firma aquí») o
     «Subir» (una imagen de su firma). Las opciones que aparecen dependen de lo que la pyme permitió.
  3. Si no quedó bien: «Borrar» o «Redibujar».
  4. Desde un computador se puede usar «Firmar en pantalla táctil»: aparece un código QR («Escanea el código QR
     con la aplicación de la cámara para abrir el formulario en el móvil y dibujar tu firma»).
- **El sistema confirma:** la firma aparece en su lugar en el documento.
- **Quién:** el firmante.
- **Si algo falla:** «La firma es demasiado pequeña o simple. Por favor, vuelve a dibujarla.» · «La
  configuración de privacidad de su navegador restringe el uso del lienzo de dibujo. Utilice un navegador o
  dispositivo diferente (…)».
- Las «Iniciales» funcionan igual («Dibujar iniciales», «Escribe las iniciales aquí»).

## 1.5 Terminar: «Firmar y Completar»

- **Qué es / para qué:** el paso que cierra la parte de esa persona. Antes de esto, nada está firmado.
- **Pasos:**
  1. Revisar el documento completo.
  2. Leer el aviso junto al botón: «Al hacer clic en "Firmar y Completar", usted acepta la Divulgación de Firma
     Electrónica» **[sin verificar: si este aviso aparece siempre o solo cuando la pyme lo configura]**.
  3. Pulsar «Firmar y Completar».
- **El sistema confirma:** «¡El documento ha sido firmado!» (o «¡Los documentos han sido firmados!» si eran
  varios; «¡El formulario ha sido completado!» si no llevaba firma).
- **Quién:** el firmante.
- **Sin vuelta atrás para el firmante:** una vez completado, no puede corregir. Si se equivocó, le avisa a la
  pyme, que hace un envío nuevo.
- **Qué queda registrado en ese momento:** fecha y hora, la dirección de red (IP) desde la que firmó, el
  navegador y equipo que usó, y la zona horaria. Ver «Datos personales».

## 1.6 Obtener su copia

- **Qué es / para qué:** el firmante se lleva el documento.
- **Pasos:**
  1. En la pantalla final, pulsar «Descargar» o «Enviar copia por correo electrónico».
  2. Cuando todas las partes terminan, llega además un correo: «Por favor, revisa la copia de tu "Contrato de
     arriendo" en los archivos adjuntos del correo electrónico. Alternativamente, puedes revisar y descargar tu
     copia usando el enlace a continuación».
- **El sistema confirma:** «El correo electrónico ha sido enviado», o se descarga el archivo PDF.
- **Quién:** el firmante.
- **Para saber:**
  - Si vuelve a abrir su enlace más tarde, ve «Firmado en {fecha}» y las opciones «Enviar copia a Correo
    electrónico» y «Descargar documentos». La descarga directa sin iniciar sesión deja de ofrecerse media hora
    después de firmar; después queda la copia por correo **[sin verificar en vivo: plazo leído del código]**.
  - Que el correo final adjunte el documento, el registro de auditoría o ninguno depende de ajustes de la pyme
    (3.6).

## 1.7 Rechazar el documento

- **Qué es / para qué:** decir «no firmo» y explicar por qué, en vez de dejar el correo sin responder.
- **Pasos:**
  1. Pulsar «Rechazar».
  2. Escribir el «Motivo de rechazo» («Proporciona un motivo»). El texto avisa: «Notifica al remitente por qué
     rechazaste».
  3. Confirmar.
- **El sistema confirma:** «El formulario ha sido rechazado el {fecha}». La pyme recibe: «"Contrato de arriendo"
  ha sido rechazado por {persona} con el siguiente motivo:».
- **Quién:** el firmante. Solo aparece si la pyme dejó activo «Permitir rechazar documentos» (8.3).

## 1.8 Delegar en otra persona

- **Qué es / para qué:** pasar el documento a quien de verdad debe firmarlo (por ejemplo, el representante).
- **Pasos:**
  1. Pulsar «Delegar».
  2. «Ingresa la dirección de correo electrónico de la persona a quien deseas delegar».
  3. Confirmar.
- **El sistema confirma:** «El documento ha sido delegado el {fecha}». La nueva persona recibe su invitación y
  en el registro queda «Delegado de {origen} a {destino}».
- **Quién:** el firmante. Solo aparece si la pyme dejó activo «Permitir delegar documentos» (8.3).
- **Cuidado:** la pyme no aprueba la delegación antes de que ocurra. Si eso no es aceptable, dejar la opción
  apagada.

## 1.9 Firmar desde un enlace compartido (sin invitación)

- **Qué es / para qué:** la pyme publica un enlace y cualquiera que lo abra puede completar y firmar su propia
  copia (por ejemplo, una ficha de visita a una propiedad).
- **Pasos:**
  1. Abrir el enlace.
  2. «Proporciona tu correo electrónico para comenzar» (puede pedir además nombre o teléfono) y pulsar
     «Comenzar».
  3. Seguir como en 1.3 a 1.6.
- **El sistema confirma:** igual que 1.5.
- **Quién:** cualquier persona con el enlace.
- **Límite:** solo sirve para documentos con una sola parte firmante. Con varias, el producto avisa: «Esta
  plantilla tiene varias partes, lo que impide el uso de un enlace compartido (…)».

---

# Parte 2 · Entrar al panel

## 2.1 Ingresar

- **Qué es / para qué:** la entrada de quienes trabajan en la pyme.
- **Pasos:** escribir «Correo electrónico» y «Contraseña», y pulsar «Iniciar sesión».
- **El sistema confirma:** se abre la pantalla de «Plantillas».
- **Quién:** Camila, Patricio.
- **Cuenta propia del servicio, no la de Hefesto.** En la edición libre no existe el ingreso con una cuenta
  externa: el inicio de sesión único («SSO») es Pro. Firmas se usa con un correo y una contraseña propios de
  este servicio. El diseño de Hefesto lo asume: al activar el servicio se crea la cuenta y llega un enlace para
  fijar la clave **[según diseño, aún no construido]**. El «ingreso con cuenta Hefesto» **no aplica a Firmas**.
- **Si algo falla:** «Tu cuenta de usuario ha sido archivada. Contacta a tu administrador para restaurar el
  acceso a tu cuenta.» · mensaje de clave incorrecta **[sin verificar: texto exacto]**.

## 2.2 Fijar o recuperar la contraseña

- **Qué es / para qué:** entrar por primera vez con la invitación, o volver a entrar si se olvidó la clave.
- **Pasos (primera vez):** abrir el correo «Estás invitado a …», seguir el enlace, escribir la clave en
  «Establecer contraseña» y pulsar «Guardar contraseña e Iniciar sesión».
- **Pasos (olvido):** pulsar «¿Olvidaste tu contraseña?», escribir el correo y seguir el enlace que llega
  («Solicitaste restablecer tu contraseña. Usa el enlace a continuación para continuar.»).
- **El sistema confirma:** «Se ha enviado un correo electrónico con las instrucciones para restablecer tu
  contraseña.» y, al cambiarla, «La contraseña ha sido cambiada.»
- **Quién:** Camila, Patricio.

## 2.3 Activar el segundo paso de seguridad

- **Qué es / para qué:** pedir, además de la clave, un código del teléfono. Recomendado para todos: desde esta
  cuenta se ven contratos firmados.
- **Pasos:** «Configuración» → «Perfil» → «Autenticación de dos factores» → «Configurar 2FA». Escanear el código
  QR con una aplicación de autenticación e ingresar el código.
- **El sistema confirma:** «2FA ha sido configurado.»
- **Quién:** Camila, Patricio. El administrador puede exigirlo a todo el equipo con «Forzar 2FA con la
  aplicación Authenticator» (8.3); quien no lo tenga verá «Configura 2FA para continuar.»
- **Si algo falla:** «El código no es válido».

---

# Parte 3 · Plantillas y campos

Una **plantilla** es un documento con sus campos ya colocados, que se reutiliza: se prepara una vez y se envía
muchas veces. Cada envío es una copia independiente.

## 3.1 Crear una plantilla subiendo el documento

- **Qué es / para qué:** partir del contrato que la pyme ya tiene en PDF.
- **Pasos:**
  1. En «Plantillas», pulsar «Crear» (o «Subir» para ir directo al archivo).
  2. Escribir el «Nombre del documento» («Contrato de arriendo») y, si se quiere, la carpeta.
  3. Subir el archivo: «Haz clic para cargar» o arrastrarlo.
- **El sistema confirma:** se abre el editor con las páginas del documento a la vista.
- **Quién:** Camila, Patricio.
- **Formatos:** «Solo se admiten PDF e imágenes.» Un contrato en formato de procesador de texto hay que
  guardarlo antes como PDF. Si el PDF tiene clave: «Ingrese la contraseña del PDF».
- **Si algo falla:** «PDF inválido» · «No se pudieron subir los archivos».
- **Para saber:** si el PDF ya traía casillas rellenables, pregunta «El PDF cargado tiene campos. ¿Mantenerlos
  o eliminarlos?». También ofrece «Autodetectar campos» **[sin verificar: si funciona en la edición libre]**.

## 3.2 Definir las partes

- **Qué es / para qué:** decir cuántas personas intervienen y darles un nombre. Cada campo pertenece a una
  parte.
- **Pasos:**
  1. En el editor, abrir el selector de partes (por omisión, «Primera Parte»).
  2. Agregar una parte nueva si el documento lleva dos o más firmas («Segunda Parte», «Tercera Parte»…).
  3. Renombrarlas para que se entiendan: «Arrendatario», «Propietaria», «Corredora».
- **El sistema confirma:** la lista de partes muestra los nombres nuevos.
- **Quién:** Camila.
- **Para saber:** el orden de las partes en esta lista es el orden de firma cuando se usa «Conservar orden»
  (4.3). Se cambia con «Editar orden» **[sin verificar: ubicación exacta de esa opción]**.

## 3.3 Colocar los campos

- **Qué es / para qué:** marcar en el documento dónde escribe y dónde firma cada parte.
- **Pasos:**
  1. Elegir la parte (por ejemplo, «Arrendatario»).
  2. Elegir el tipo de campo en la lista y dibujarlo sobre la página («Dibujar un campo de texto en la página
     con el mouse»; «Arrastra y suelta cualquier otro tipo de campo en la página»).
  3. Repetir para la otra parte.
  4. Pulsar «Guardar».
- **El sistema confirma:** los campos aparecen en la lista de campos añadidos, con el color de su parte.
- **Quién:** Camila.
- **Tipos de campo de la edición libre:** «Texto», «Firma», «Iniciales», «Fecha», «Número», «Imagen»,
  «Archivo», «Seleccionar» (lista desplegable), «Casilla», «Múltiple», «Radio», «Celdas» (una letra por
  casillero) y «Sello». El sitio oficial los resume como «10 tipos de campos» **[sin verificar: la lista exacta
  de los que se pueden usar sin pagar]**.
- **No disponibles (el editor los marca «Disponible solo en Pro» o piden un servicio de pago externo):**
  «Teléfono» verificado por SMS, «Pago», «Verificar ID» y «KBA».
- **Si algo falla:** «Por favor, añade campos para {parte} o elimina {parte} si no es necesario.» (hay una
  parte sin ningún campo) · «Por favor, dibuja los campos para preparar el documento.»

## 3.4 Ajustar un campo

- **Qué es / para qué:** decidir si es obligatorio, qué valor trae y cómo se ve.
- **Pasos:** abrir la configuración del campo (el icono junto a su nombre) y ajustar: «Requerido», «Valor
  predeterminado», «Solo lectura», «Descripción», «Formato» (en fechas y números), «Validación» («Solo números»,
  «Solo letras», «Correo electrónico», largo mínimo y máximo), tamaño y alineación del texto.
- **El sistema confirma:** el campo cambia en la vista; «Guardar» fija los cambios.
- **Quién:** Camila.
- **Para saber:**
  - En un campo de firma se elige el «Método» admitido: «Dibujado», «Escrito», «Dibujado o Escrito», «Dibujado o
    Subido» o «Cualquier».
  - Un campo de fecha puede marcarse como «Fecha de Firma»: se llena solo con el día en que la persona firma.
  - «Copiar a todas las páginas» repite un campo (útil para iniciales en cada hoja).
- **No disponible:** «Condición» (mostrar un campo según la respuesta de otro) y «Fórmula» (calcular un valor)
  figuran como «Disponible en Pro».

## 3.5 Trabajar con el documento de la plantilla

- **Qué es / para qué:** corregir el archivo sin rehacer todo.
- **Pasos:** en el editor, usar «Agregar un nuevo documento» (la plantilla puede tener varios), «Reemplazar»,
  «Eliminar página», «Agregar página en blanco», «Rotar», o reordenar con «Mover arriba» / «Mover abajo».
- **El sistema confirma:** las páginas cambian en la vista.
- **Quién:** Camila.
- **Para saber:** los cambios en una plantilla **no** alteran los envíos ya hechos. La pestaña «Revisiones»
  muestra versiones anteriores de la plantilla («Aún no hay revisiones» si no hay ninguna).

## 3.6 Ajustar las preferencias de la plantilla

- **Qué es / para qué:** reglas que valen para todos los envíos de esa plantilla.
- **Pasos:** en la plantilla, abrir «Preferencias» y revisar:
  - «Vencimiento predeterminado»: cuánto tiempo tiene la persona para firmar (de «1 día» a «3 meses», o una
    «Fecha especificada»).
  - «Preferencias del formulario»: «Mensaje de finalización» (lo que lee el firmante al terminar) y «URL de
    redirección al completar».
  - «Requerir 2FA por correo electrónico para abrir» (ver 1.2).
  - Correos de la plantilla: «Correo de solicitud de firma» («Asunto del correo», «Cuerpo del correo»), «Correo
    de copia de documentos» («Adjuntar documentos al correo», «Adjuntar el PDF del registro de auditoría al
    correo», «Enviar correos automáticamente al completar») y «Correo de notificación de formulario completado».
  - «Dirección BCC para notificaciones de documentos completados»: una casilla de la pyme que recibe copia de
    todo lo firmado.
- **El sistema confirma:** «Los cambios han sido guardados.»
- **Quién:** Camila, Patricio.
- **No disponible:** «Correo de recordatorio de solicitud de firma» (los recordatorios automáticos son Pro).
- Qué pestañas exactas muestra «Preferencias» en la edición libre: **[sin verificar]**.

## 3.7 Ordenar, clonar, archivar y eliminar plantillas

- **Qué es / para qué:** mantener ordenado el listado.
- **Pasos:**
  - **Carpetas:** «Mover» → «Mover a la carpeta» o «Crear una nueva carpeta».
  - **Clonar:** «Clonar» crea una copia para adaptar (por ejemplo, «Contrato de arriendo con aval»).
  - **Archivar:** «Archivar». La plantilla sale del listado y no se puede usar para envíos nuevos.
  - **Recuperar:** «Ver Archivados» → «Restaurar».
  - **Eliminar:** desde los archivados, «Eliminar».
- **El sistema confirma:** «La plantilla de documento ha sido movida.» · «La plantilla ha sido clonada.» · «La
  plantilla ha sido archivada.» · «La plantilla ha sido desarchivada.» · «La plantilla ha sido eliminada.»
- **Quién:** Camila, Patricio.
- **Cuidado al eliminar:** el producto pregunta «La eliminación de la plantilla es irreversible y eliminará
  permanentemente todos los documentos firmados asociados. ¿Estás seguro?». Eliminar una plantilla se lleva
  **todos** los contratos firmados con ella. Para dejar de usarla, archivar.

---

# Parte 4 · Enviar a firmar

## 4.1 Enviar a una persona

- **Qué es / para qué:** el caso simple: un documento, un firmante.
- **Pasos:**
  1. Abrir la plantilla y pulsar «Enviar» (o «Enviar a los destinatarios» si aún no tiene envíos).
  2. En «Agregar nuevos destinatarios», pestaña «por Email», escribir el correo («Escribe correos electrónicos
     aquí»).
  3. Dejar marcado «Enviar email».
  4. Pulsar «Enviar».
- **El sistema confirma:** «Se han agregado nuevos destinatarios.» El envío aparece en la plantilla con el
  estado «Enviado».
- **Quién:** Camila.
- **Para saber:** varios correos en ese cuadro crean **un envío separado por cada correo** (cada persona firma
  su propia copia). No es lo mismo que varios firmantes en un mismo documento (4.2).
- **Si algo falla:** «SMTP no configurado» (el correo de salida no está listo: avisar a Hefesto) · «La
  plantilla ha sido archivada.»

## 4.2 Enviar un mismo documento a varios firmantes

- **Qué es / para qué:** un contrato con dos o más partes: todos firman la misma copia.
- **Pasos:**
  1. Abrir la plantilla (que debe tener una parte por firmante, ver 3.2) y pulsar «Enviar».
  2. Elegir la pestaña «Detallado».
  3. Para cada parte («Arrendatario», «Propietaria»), escribir «Nombre» y «Correo electrónico». El teléfono es
     opcional y, sin SMS, solo queda como dato.
  4. Si la plantilla tiene campos que la pyme llena de antemano (dirección de la propiedad, monto), completarlos
     aquí.
  5. Pulsar «Enviar».
- **El sistema confirma:** «Se han agregado nuevos destinatarios.» Aparece un solo envío con todas las partes y
  el estado de cada una.
- **Quién:** Camila.
- **Para saber:** el envío queda «Completado» solo cuando firman todas las partes; mientras tanto se ve
  «Parcialmente completado» **[sin verificar: dónde se muestra esa etiqueta]**.

## 4.3 Fijar el orden de firma

- **Qué es / para qué:** que la segunda persona reciba el documento recién cuando la primera terminó.
- **Pasos:** en el cuadro de envío, marcar «Conservar orden». El producto lo explica así: «Cuando está marcado,
  las notificaciones se enviarán a la segunda parte una vez que la primera parte haya completado el formulario.
  Desmarca esta opción para enviar notificaciones a todas las partes simultáneamente de inmediato.»
- **El sistema confirma:** al enviar, solo la primera parte queda «Enviado»; las demás, «Aún no invitado» hasta
  su turno.
- **Quién:** Camila.
- **Para toda la pyme:** el administrador puede dejarlo fijo con «Siempre imponer el orden de firma» (8.3).
- **Para saber:** sin orden, todos reciben el correo a la vez y cada uno firma cuando quiere.

## 4.4 Personalizar el mensaje del correo

- **Qué es / para qué:** cambiar el asunto y el texto de la invitación para ese envío.
- **Pasos:** en el cuadro de envío, pulsar «Editar mensaje»; cambiar «Asunto» y «Cuerpo». Con varias partes,
  «Editar por parte» permite un texto distinto para cada una. «Guardar como mensaje de plantilla predeterminado»
  lo deja para los envíos siguientes.
- **El sistema confirma:** el mensaje se usa en ese envío.
- **Quién:** Camila.
- **Para saber:** el pie con la atribución del producto se mantiene en todos los correos.

## 4.5 Crear el envío sin correo y pasar el enlace por otro medio

- **Qué es / para qué:** entregar el enlace en persona, por mensajería o dentro de otro correo.
- **Pasos:**
  1. En el cuadro de envío, desmarcar «Enviar email». El botón pasa a «Agregar destinatarios».
  2. Crear el envío.
  3. En la fila del envío, pulsar «Copiar enlace» y pegarlo donde corresponda.
- **El sistema confirma:** «Se han agregado nuevos destinatarios.» y, al copiar, «Copiado».
- **Quién:** Camila.
- **Cuidado:** el enlace es la llave. Quien lo reciba firma como esa persona. Al enviarlo por un canal que la
  pyme no controla, la evidencia de quién firmó es más débil.

## 4.6 Firmar uno mismo

- **Qué es / para qué:** cuando la corredora también firma, o cuando solo hay que firmar un documento propio.
- **Pasos:** en la plantilla, «Fírmalo tú mismo» (o «Firma tú mismo» en el editor). Si la persona de la pyme es
  una de las partes de un envío, en su fila aparece el botón «Firmar».
- **El sistema confirma:** se abre la página de firma; al terminar, igual que 1.5.
- **Quién:** Camila, Patricio.
- **Para saber:** «Recordar y prellenar firmas» (8.3) guarda la firma del usuario para la próxima vez. También
  se puede dejar una firma guardada en «Perfil» → «Firma» («La firma ha sido guardada.»).

## 4.7 Publicar un enlace compartido

- **Qué es / para qué:** un enlace fijo de la plantilla, para que cada persona que lo abra genere su propio
  envío (ver 1.9).
- **Pasos:** en la plantilla, pulsar «Enlace», activar «Habilitar enlace compartido» y «Copiar enlace».
- **El sistema confirma:** «Copiado al portapapeles». Si está apagado: «El enlace compartido está deshabilitado
  actualmente».
- **Quién:** Camila, Patricio.
- **Límites:** una sola parte firmante; el producto avisa además que «Las plantillas que requieren
  autenticación en dos pasos por correo electrónico o teléfono no se pueden usar mediante un enlace compartido.»
- **Cuidado:** cualquiera con el enlace puede crear envíos. No usarlo para contratos.

## 4.8 Firmar en persona, en el equipo de la pyme

- **Qué es / para qué:** el cliente está en la oficina y firma en la tableta o el computador de la corredora.
- **Pasos:** abrir el envío y pulsar «Firma en persona» en la parte que corresponde; pasarle el equipo.
- **El sistema confirma:** se abre la página de firma de esa parte.
- **Quién:** Camila.
- **Cuidado:** el registro de auditoría anotará la dirección de red y el equipo **de la oficina**, no los del
  cliente. Comportamiento exacto de este botón: **[sin verificar]**.

---

# Parte 5 · Saber en qué va cada envío

## 5.1 Ver el estado

- **Qué es / para qué:** saber quién firmó, quién abrió y quién no ha hecho nada.
- **Pasos:**
  1. Abrir la plantilla: debajo aparecen sus «Envíos». O usar la vista «Envíos», que los muestra todos juntos.
  2. Filtrar con «Todo», «Pendiente» o «Completado». Buscar por nombre o correo.
  3. Pulsar «Vista» en un envío para ver el detalle por firmante.
- **El sistema confirma:** cada parte muestra una etiqueta de estado:

  | Etiqueta | Qué significa |
  |---|---|
  | «Pendiente» | El envío existe, pero a esa persona aún no se le ha mandado nada |
  | «Enviado» | Se le envió la invitación |
  | «Abierto» | Abrió el correo o el enlace |
  | «Completado» | Terminó su parte |
  | «Rechazado» | Rechazó; se ve el motivo junto a «Razón» |
  | «Expirado» | Venció el plazo sin que terminara |

  En el detalle: «Visto el {fecha}», «Aún no visto», «Aún no completado», «Aún no invitado», «Expira el
  {fecha}».
- **Quién:** Camila, Patricio.
- **Leer con cuidado:** «Abierto» depende de que el programa de correo de la persona lo informe. Que no diga
  «Abierto» no prueba que no lo haya leído.

## 5.2 Recordar a quien no ha firmado

- **Qué es / para qué:** volver a mandar la invitación. **Se hace a mano.**
- **Pasos:** abrir el envío («Vista») y, en la persona pendiente, pulsar «Reenviar email».
- **El sistema confirma:** «El correo ha sido enviado.»
- **Quién:** Camila.
- **No disponible:** los recordatorios automáticos. La pantalla «Notificaciones» muestra la sección
  «Recordatorios de solicitud de firma por correo electrónico» con el aviso «Desbloquear con DocuSeal Pro». En
  Firmas nadie recibe un recordatorio si alguien de la pyme no pulsa el botón.
- El botón «Reenviar emails» a todos los pendientes de una vez: **[sin verificar que esté en la edición
  libre]**.

## 5.3 Corregir los datos de un destinatario

- **Qué es / para qué:** arreglar un correo mal escrito sin rehacer el envío.
- **Pasos:** en la fila del envío, pulsar el lápiz junto al nombre («Editar Destinatario»), corregir nombre,
  correo o teléfono y pulsar «Actualizar Destinatario». Luego reenviar la invitación (5.2).
- **El sistema confirma:** el destinatario aparece con los datos nuevos.
- **Quién:** Camila.
- **Límite:** solo mientras la persona no haya empezado a completar. Después: «No se puede editar el
  destinatario.» El camino entonces es archivar el envío y hacer uno nuevo.

## 5.4 Mirar el registro de eventos antes de que termine

- **Qué es / para qué:** ver la secuencia de lo ocurrido en un envío que sigue en curso.
- **Pasos:** en el detalle del envío, pulsar «Registro de Eventos».
- **El sistema confirma:** una lista con hora y hecho: «Correo electrónico enviado a…», «Correo electrónico
  abierto por…», «Enlace del correo electrónico clicado por…», «Formulario visto por…», «Envío iniciado por…».
  Si no hay nada: «No hay eventos».
- **Quién:** Camila, Patricio.
- **Para saber:** cuando el envío se completa, este botón se reemplaza por «Registro de Auditoría» (6.2).

## 5.5 Enterarse cuando alguien termina

- **Qué es / para qué:** un aviso a la pyme sin tener que mirar el panel.
- **Pasos:** nada. Quien envió recibe un correo: «"Contrato de arriendo" ha sido completado por {firmantes}».
- **Quién:** Camila. Cada usuario lo apaga o enciende en «Notificaciones» («Recibir notificaciones por correo
  electrónico sobre formularios completados»).

---

# Parte 6 · Los documentos que salen

## 6.1 Descargar el documento firmado

- **Qué es / para qué:** el resultado: el PDF con lo que cada parte escribió y firmó.
- **Pasos:** en la fila del envío completado, o dentro de él, pulsar «Descargar».
- **El sistema confirma:** se descarga un PDF por cada documento de la plantilla.
- **Quién:** Camila, Patricio.
- **Qué contiene:**
  - El documento original con los valores y las imágenes de firma puestos en su lugar.
  - Si está activo «Agregar ID de firma a los documentos» (8.3), un identificador y la hora junto a cada firma.
  - Un sello digital puesto por el propio servicio al generar el archivo, que permite detectar si el PDF se
    modificó después. Ese sello lo emite la instalación, **no** un prestador acreditado ni una autoridad
    reconocida. Un lector de PDF puede mostrarlo como «no confiable» o «validez desconocida» **[sin
    verificar]**. No convierte la firma en firma electrónica avanzada.

## 6.2 Descargar el registro de auditoría

- **Qué es / para qué:** el documento que respalda cómo se firmó: quién, cuándo y desde dónde.
- **Pasos:** en el envío completado, pulsar «Registro de Auditoría».
- **El sistema confirma:** se abre un PDF llamado «Registro de Auditoría - Contrato de arriendo.pdf».
- **Quién:** Camila, Patricio.
- **Qué contiene:**
  - Encabezado con el nombre y el logotipo de DocuSeal (la atribución del producto), el título «Registro de
    Auditoría», el «ID del Sobre» (número del envío) y un enlace «Verificar».
  - Por cada documento: nombre del archivo, «SHA256 Original» y «SHA256 del Resultado» (dos huellas que
    identifican el archivo antes y después de firmar) y «Generado el».
  - Por cada firmante: la parte que ocupó, su correo, su nombre y su teléfono si se anotó; «Verificación de
    correo electrónico: Verificado» si entró desde el enlace de su correo; **«IP:»** (la dirección de red desde
    la que completó), «ID de la Sesión», «User agent» (navegador y equipo) y «Time zone» (zona horaria).
  - Los valores que esa persona completó y **la imagen de su firma**.
  - El «Registro de Eventos»: cada hecho con fecha y hora («Correo electrónico enviado a…», «Formulario visto
    por…», «Envío iniciado por…», «Envío completado por…», y si ocurrieron, «Formulario rechazado por…» o
    «Delegado de … a …»).
- **Cuidado:** es el archivo con más datos personales de todo el servicio. Guardarlo con el mismo cuidado que
  el contrato.

## 6.3 Descargar todo en un solo archivo

- **Qué es / para qué:** documento y registro de auditoría juntos, para archivar.
- **Pasos:** en el envío completado, abrir el menú junto a «Descargar» y elegir «Descargar PDF combinado».
- **El sistema confirma:** se descarga un solo PDF.
- **Quién:** Camila, Patricio.
- **Para que salga siempre así:** activar «Combinar documentos completados y Registro de Auditoría» (8.3).

## 6.4 Exportar los datos de los envíos de una plantilla

- **Qué es / para qué:** una planilla con lo que respondieron todos los que firmaron esa plantilla.
- **Pasos:** en la plantilla, pulsar «Exportar» y elegir «XLSX» o «CSV». Respeta los filtros activos.
- **El sistema confirma:** se descarga la planilla. El producto aclara: XLSX es «Principalmente abierto con
  Microsoft Excel (…)»; CSV «Puede abrirse con Microsoft Excel, Google Sheets o cualquier editor de texto como
  el Bloc de notas.»
- **Quién:** Camila, Patricio.
- **Qué contiene:** una fila por envío con los datos de los firmantes y los valores de los campos **[sin
  verificar: columnas exactas]**. No incluye los PDF.
- **Cuidado:** contiene datos personales de muchas personas. Borrarla cuando ya no sirva.

## 6.5 Comprobar que un PDF no fue modificado

- **Qué es / para qué:** revisar si un archivo que alguien presenta es el mismo que salió del servicio.
- **Pasos:** «Configuración» → «Firma electrónica» → «Verificar PDF firmado» y subir el archivo.
- **El sistema confirma:** «Firma válida», o bien «Verificación de firma fallida», «Contiene cambios no firmados
  después de la última firma» o «No hay firmas».
- **Quién:** Patricio.
- **Qué comprueba y qué no:** comprueba que el archivo no cambió desde que el servicio lo selló. No comprueba
  la identidad de quien firmó ni le da valor legal.

---

# Parte 7 · Archivar y eliminar envíos

## 7.1 Archivar un envío

- **Qué es / para qué:** sacarlo de la vista de trabajo. Si estaba pendiente, además lo anula: el enlace deja
  de servir.
- **Pasos:** en la fila del envío, pulsar el botón «Archivar».
- **El sistema confirma:** «El envío ha sido archivado.» A quien intente abrir el enlace: «El formulario ha sido
  archivado.»
- **Quién:** Camila, Patricio.
- **Qué pasa con los datos:** **nada se borra.** El documento, las firmas y el registro siguen guardados.
  Archivar no es eliminar.

## 7.2 Recuperar un envío archivado

- **Pasos:** en «Envíos» (o en la plantilla), abrir «Ver Archivados» / «Envíos Archivados», entrar al envío y
  pulsar «Desarchivar».
- **El sistema confirma:** «El envío ha sido desarchivado.»
- **Quién:** Camila, Patricio.

## 7.3 Eliminar un envío para siempre

- **Qué es / para qué:** borrar de verdad un envío con sus documentos. Es la única forma de borrado que el
  panel ofrece, y es **por envío, no por persona**.
- **Pasos:**
  1. Archivar el envío (7.1).
  2. Ir a los archivados.
  3. Pulsar «Eliminar» en el envío.
  4. Responder la advertencia: «La eliminación del envío es irreversible y eliminará permanentemente todos los
     documentos firmados asociados. ¿Estás seguro?»
- **El sistema confirma:** «El envío ha sido eliminado.»
- **Quién:** Patricio (en la práctica, cualquier usuario: ver 8.1).
- **Antes de pulsar:** se pierde el contrato firmado y su registro de auditoría, para la pyme y para todas las
  partes de ese envío. No hay papelera. Descargar antes lo que la pyme deba conservar.
- Esta tarea se leyó en las pantallas del código publicado; **no se probó**. La especificación de Hefesto
  anotaba que el producto «solo archiva» (eso es cierto para la conexión automática entre sistemas); en el
  panel sí existe este borrado.

---

# Parte 8 · Administración de la pyme

## 8.1 Decidir quién de la pyme entra

- **Qué es / para qué:** dar o quitar acceso a las personas del equipo.
- **Pasos:** «Configuración» → «Usuarios» → «Nuevo usuario»; escribir nombre, apellido y correo; guardar. Para
  quitar a alguien: menú de la fila → «Eliminar».
- **El sistema confirma:** «El usuario ha sido invitado.» (le llega un correo para fijar su clave) · «El usuario
  ha sido eliminado.»
- **Quién:** Patricio. En el diseño de Hefesto, el dueño de la cuenta elige desde su panel de cliente qué
  miembros usan Firmas **[según diseño, aún no construido]**.
- **Tres cosas que hay que saber:**
  1. **Un solo rol.** En la edición libre todos los usuarios son «Administrador». Los roles «Editor» y «Visor»
     aparecen en la lista pero bloqueados («Desbloquea más roles de usuario con DocuSeal Pro.»). No se puede
     tener a alguien que «solo envíe» o «solo mire»: quien entra ve todas las plantillas, todos los envíos y la
     configuración, y puede eliminar.
  2. **«Eliminar» a un usuario lo archiva.** Pierde el acceso, pero su cuenta queda en «Usuarios Archivados» y
     se recupera con «Desarchivar». El panel no borra la cuenta de un miembro del equipo.
  3. **Sin tope dentro del producto.** Si el plan de Hefesto limita la cantidad de usuarios, ese límite se
     controla fuera **[según diseño, aún no construido]**.

## 8.2 Datos de la cuenta

- **Qué es / para qué:** el nombre con que la pyme aparece en los correos y la forma de mostrar fechas.
- **Pasos:** «Configuración» → «Cuenta»; revisar «Nombre de la empresa», «Zona horaria» e «Idioma»; pulsar
  «Actualizar».
- **El sistema confirma:** «La información de la cuenta ha sido actualizada.»
- **Quién:** Patricio.
- **Importante:** la zona horaria define las horas que quedan escritas en el registro de auditoría. Dejarla en
  la de Chile antes del primer envío.
- **No tocar «URL de la aplicación»:** la fija Hefesto. Cambiarla rompe los enlaces de los correos.

## 8.3 Reglas de firma de toda la cuenta

- **Qué es / para qué:** cómo se firma en todos los envíos de la pyme.
- **Pasos:** «Configuración» → «Cuenta» → «Preferencias»; activar o apagar cada interruptor.
- **El sistema confirma:** el interruptor cambia; se guarda al momento.
- **Quién:** Patricio.
- **Interruptores (texto de pantalla y para qué sirven):**

  | Interruptor | Efecto |
  |---|---|
  | «Forzar 2FA con la aplicación Authenticator» | Todo el equipo debe usar el segundo paso para entrar |
  | «Agregar ID de firma a los documentos» | Identificador y hora junto a cada firma |
  | «Requerir motivo de firma» | El firmante elige por qué firma («Aprobado», «Revisado», «Otro»…) |
  | «Permitir firmas de texto mecanografiadas» | Deja firmar tecleando el nombre, sin dibujar |
  | «Permitir reenviar formularios completados» | El firmante puede volver a enviar su parte |
  | «Permitir rechazar documentos» | Muestra «Rechazar» (1.7) |
  | «Permitir delegar documentos» | Muestra «Delegar» (1.8) |
  | «Recordar y prellenar firmas» | Guarda la firma de un usuario para la próxima vez |
  | «Enlaces de descarga de archivos con vencimiento» | Los enlaces de descarga caducan a los 40 minutos |
  | «Requerir autenticación para enlaces de descarga de archivos» | Solo descarga quien inició sesión |
  | «Combinar documentos completados y Registro de Auditoría» | Un solo PDF con todo (6.3) |
  | «Siempre imponer el orden de firma» | El orden de 4.3 pasa a ser obligatorio |
  | «Crear plantillas con acceso privado por defecto» | [sin verificar: efecto con un solo rol] |

- Que todos estos interruptores estén activos en la edición libre: **[sin verificar]**.
- **Recomendación:** dejar apagado «Permitir firmas de texto mecanografiadas» si la pyme quiere una firma
  dibujada, y «Permitir delegar documentos» si necesita saber de antemano quién firma.

## 8.4 Avisos y textos de los correos

- **Qué es / para qué:** quién de la pyme recibe copia y qué dicen los correos.
- **Pasos:** «Configuración» → «Notificaciones» para la «Dirección BCC para notificaciones de documentos
  completados». «Configuración» → «Personalización» → «Plantillas de correo electrónico» para los textos por
  omisión de «Correo de solicitud de firma», «Correo de copia de documentos» y «Correo de notificación de
  formulario completado».
- **El sistema confirma:** «Los ajustes han sido guardados.»
- **Quién:** Patricio.
- **No disponible:** poner el logotipo de la pyme («Logotipo de la empresa» muestra «Desbloquear con DocuSeal
  Pro»: «Muestra el nombre y logotipo de tu empresa al firmar documentos.»), quitar la atribución, y los
  recordatorios automáticos. La página de firma y los correos conservan el aspecto y la atribución del producto.
- Que la edición de los textos de correo esté en la edición libre: **[sin verificar]**.

## 8.5 Responder a quien pide «qué datos míos tienen» (acceso)

- **Qué es / para qué:** atender una solicitud de acceso de la Ley 19.628 (y de la Ley 21.719, que entra en vigencia el 15 de octubre de 2027) con lo que el producto permite.
- **Lo que el producto no tiene:** no hay ficha por persona ni botón «descargar los datos de esta persona». Una
  persona existe en el servicio solo como parte de uno o más envíos.
- **Pasos:**
  1. Comprobar que quien pide es el dueño del correo (por ejemplo, respondiéndole a esa misma dirección).
  2. En «Envíos», buscar por su correo y por su nombre. Revisar también «Ver Archivados».
  3. Por cada envío encontrado, descargar el documento (6.1) y el «Registro de Auditoría» (6.2).
  4. Entregarle esos archivos por un medio seguro.
- **El sistema confirma:** las descargas.
- **Quién:** Patricio (la pyme es la responsable de los datos; Hefesto la asiste como encargado).
- **Cuidado con los datos de terceros:** el contrato y el registro de auditoría traen también los datos de la
  otra parte (correo, dirección de red, firma). Qué se le entrega al solicitante y qué se tacha es una decisión
  de la pyme con su asesoría legal; el producto no separa los datos por persona.
- Si la persona figura como usuaria del equipo, sus datos de cuenta están en «Usuarios».

## 8.6 Responder a quien pide que lo borren (supresión)

- **Qué es / para qué:** atender una solicitud de borrado con lo que el producto permite de verdad.
- **Lo que el producto permite:**
  - **Archivar** un envío: lo oculta, **no borra nada**. No responde una solicitud de borrado.
  - **Eliminar** un envío archivado (7.3): borra ese envío completo, con el documento firmado, las firmas, el
    registro y los datos de **todas** sus partes.
  - **No existe** borrar a una persona dejando el resto, ni quitar su firma o su dirección de red de un
    documento ya firmado.
- **Pasos:**
  1. Comprobar la identidad, igual que en 8.5.
  2. Ubicar todos los envíos donde aparece (activos y archivados).
  3. Decidir, envío por envío, si la pyme debe conservarlo. Un contrato vigente o que la pyme necesita para
     defenderse puede ser una razón para no borrarlo todavía: esa evaluación es **legal y está pendiente**; el
     manual no la resuelve.
  4. Lo que sí se borra: archivar y luego «Eliminar» cada envío.
  5. Dejar constancia de qué se borró, qué se conservó y por qué, y responderle a la persona.
- **El sistema confirma:** «El envío ha sido eliminado.» por cada uno.
- **Quién:** Patricio, con asistencia de Hefesto.
- **Lo que el borrado en el panel no alcanza:**
  - Las copias que ya salieron por correo a las otras partes y a la casilla de copia de la pyme.
  - Los archivos que alguien descargó.
  - Las copias de respaldo ya hechas, que se eliminan cuando caducan **[según diseño, aún no construido]**.
  - Rastros internos que el panel no muestra. Si la solicitud exige eliminarlos, es una tarea manual de la
    operación de Hefesto, con constancia **[según diseño, aún no construido; el procedimiento no está
    escrito ni ensayado]**.
- **Corregir un dato:** antes de que la persona empiece, se corrige con 5.3. Después de firmado, el documento
  no se edita: se hace un envío nuevo.

## 8.7 Lo que la pyme no debe cambiar y pide a Hefesto

- **Qué es / para qué:** por tener un solo rol, la pyme ve pantallas de configuración que en Firmas opera
  Hefesto. Están a la vista; no hay que tocarlas.
- **Pantallas que opera Hefesto:** «Almacenamiento» (dónde se guardan los archivos), «API», «Webhooks» y «MCP»
  (conexiones con otros sistemas), «Firma electrónica» → «Certificados de firma» y «Servidor de sellado de
  tiempo», «SMS», «SSO», «Modo de prueba» y «URL de la aplicación».
- **Por qué importa:** desde ahí se puede hacer que los documentos firmados se guarden fuera del servicio o que
  cada firma se informe a un sistema externo. Un cambio ahí puede sacar datos personales del resguardo
  acordado.
- **Pasos:** escribir a soporte de Hefesto desde el panel de cliente **[según diseño, aún no construido]**.
- **Quién:** Patricio → Tomás.
- **Para saber:** en el menú aparecen además «Planes» con la marca «Pro» y «Consola»: son enlaces del producto
  hacia su edición de pago. No forman parte de Firmas y Hefesto no vende ni activa esa edición.

---

# Parte 9 · Lo que el servicio hace solo

- **Envía la invitación** a cada firmante al crear el envío (si «Enviar email» quedó marcado).
- **Respeta el turno.** Con «Conservar orden», invita a la parte siguiente cuando la anterior termina.
- **Registra cada paso** con fecha y hora: envío del correo, apertura, visita, inicio, término, rechazo,
  delegación. Al completar anota además la dirección de red, el navegador y la zona horaria de cada firmante.
- **Arma los archivos finales** cuando firma la última parte: el documento con todo lo completado y el registro
  de auditoría.
- **Entrega las copias.** Manda a cada firmante el correo con su copia y avisa a quien envió.
- **Cierra los plazos.** Vencido el plazo de la plantilla, el envío queda «Expirado» y el enlace deja de servir.
- **Lo que NO hace solo:** recordar a quien no ha firmado (Pro), borrar envíos antiguos (no hay retención
  automática: lo que no se elimina a mano, queda) y avisar si un correo no pudo entregarse **[sin verificar:
  el producto tiene eventos de «Correo electrónico rebotado», pero que lleguen depende del servicio de envío,
  aún sin definir]**.
- **Respaldo cifrado con prueba de restauración** **[según diseño, aún no construido]**: el kit trae los
  programas de respaldo y restauración, pero nunca se ejecutaron en una instalación real.

# Qué archivos y correos genera

| Qué | Quién lo recibe | Qué contiene |
|---|---|---|
| Correo de invitación | Cada firmante | Nombre del documento, botón «Revisar y Firmar», nombre de la pyme, atribución del producto |
| Correo con código de verificación | El firmante, si la pyme lo exige | Un código de un solo uso para abrir el documento |
| Documento firmado (PDF) | Quien lo descarga; los firmantes por correo | El documento con valores y firmas, sellado por el servicio |
| «Registro de Auditoría» (PDF) | Quien lo descarga; los firmantes si la pyme lo adjunta | Huellas de los archivos, datos de cada firmante con dirección de red, navegador y zona horaria, imagen de la firma, lista de eventos con hora |
| PDF combinado | Quien lo descarga | Documento y registro de auditoría en un solo archivo |
| Planilla de «Exportar» (XLSX o CSV) | Quien la descarga | Una fila por envío de la plantilla, con firmantes y valores |
| Correo «tu copia» | Cada firmante al completarse | Enlace a su copia y, según ajuste, los adjuntos |
| Correo «ha sido completado» | Quien envió y la casilla de copia de la pyme | Aviso con el nombre del documento y quiénes firmaron |
| Correo de rechazo | Quien envió | Quién rechazó y el motivo |
| Correo de invitación al equipo | Usuario nuevo de la pyme | Enlace para fijar su contraseña |

# Lo que es Pro y por lo tanto NO está en Firmas

Firmas usa solo la edición libre. Hefesto no activa funciones de pago ni elude sus bloqueos. Esto **no** está
disponible, aunque el panel lo muestre con un aviso «Desbloquear con DocuSeal Pro»:

| Función | Qué significa para la pyme |
|---|---|
| Roles de usuario («Editor», «Visor») | Todos los usuarios son administradores |
| Recordatorios automáticos | Los recordatorios se mandan a mano (5.2) |
| Envío masivo desde planilla («Subir lista») | Los envíos a muchas personas se cargan a mano o con un enlace compartido |
| Logotipo de la empresa y marca propia | La página de firma y los correos conservan el aspecto y la atribución del producto |
| Ingreso único («SSO») | Correo y contraseña propios de Firmas |
| Invitación y verificación por SMS; campo «Teléfono» verificado | Solo correo |
| Verificación de identidad y preguntas de identidad («Verificar ID», «KBA») | El servicio no comprueba quién es la persona |
| Campos con condiciones y fórmulas | Los campos son fijos |
| Formulario de firma o editor incrustados en el sitio de la pyme | La firma ocurre en la página del servicio |
| Enviar desde la casilla propia conectada (Gmail, Microsoft) | Los correos salen por el envío que configura Hefesto |
| Varias empresas o equipos en una misma instalación | Una instalación por pyme |

Fuente: página oficial de la edición autoalojada (docuseal.com/on-premises) y los avisos del propio producto.
Antes de publicar este manual hay que confirmar la lista en una instalación de prueba.

# Datos personales (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027): quién hace qué

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.

- **La pyme es la responsable** de los datos de sus firmantes. **Hefesto es el encargado**: los trata solo para
  operar el servicio.
- **Qué se guarda de cada firmante:**
  - Lo que la pyme anota al enviar: nombre, correo y, si lo pone, teléfono.
  - Lo que la persona completa: todos los valores de los campos (RUT, domicilio, lo que el documento pida) y
    los archivos o fotos que suba.
  - **La imagen de su firma** y de sus iniciales.
  - **La dirección de red (IP), el navegador y equipo, la zona horaria y la fecha y hora** en que completó. Y la
    hora de cada paso anterior: cuándo se le envió, cuándo abrió, cuándo empezó.
  - Todo eso queda además dentro del documento firmado y del registro de auditoría.
- **Minimizar:** pedir en la plantilla solo lo que el documento necesita. Cada campo de más es un dato más que
  guardar y, llegado el caso, que entregar o borrar.
- **Cuánto tiempo:** el producto no borra nada por su cuenta. Los envíos quedan hasta que alguien los elimina.
  La pyme debe definir cuánto conserva cada tipo de documento; este manual no fija plazos.
- **Acceso:** se responde con 8.5 (búsqueda manual envío por envío).
- **Borrado:** se responde con 8.6. El producto **archiva o elimina envíos completos**; no borra a una persona
  suelta. Cuando el envío debe conservarse, la respuesta honesta al titular es explicarle qué se conserva y por
  qué, no decirle que fue borrado.
- **Corrección:** antes de firmar, 5.3. Después, un envío nuevo.
- **La firma es un dato especialmente delicado.** Cómo debe tratarse la imagen de la firma está entre los
  puntos que la especificación de Hefesto dejó para revisión legal.
- Este manual no entrega plazos ni asesoría legal: describe lo que el producto permite.

# Casos «qué pasa si…»

| Qué pasa si… | Respuesta |
|---|---|
| …el firmante dice que no le llegó el correo | Revisar el estado: si sigue «Enviado» y nunca «Abierto», pedirle que mire la carpeta de no deseados; corregir el correo si estaba mal (5.3) y «Reenviar email» (5.2), o pasarle el enlace con «Copiar enlace» (4.5). |
| …escribí mal el correo del firmante | Si no ha empezado: «Editar Destinatario» (5.3). Si ya empezó: «No se puede editar el destinatario.»; archivar y enviar de nuevo. |
| …el firmante se equivocó en un dato y ya firmó | No se corrige. Archivar ese envío y hacer uno nuevo. |
| …me equivoqué en el contrato y ya lo envié | Archivar el envío (el enlace deja de servir), corregir la plantilla y enviar de nuevo. Los envíos anteriores no cambian con la plantilla. |
| …una parte firmó y la otra nunca firma | El envío queda incompleto: no hay documento final. Recordar a mano (5.2); si no hay respuesta, archivar. |
| …la segunda parte no recibe nada | Con «Conservar orden», recibe su invitación recién cuando la primera termina. |
| …el firmante rechaza | El envío queda «Rechazado» y llega el motivo. Para insistir con cambios, un envío nuevo. |
| …venció el plazo | «Expirado»: el enlace ya no sirve. Hacer un envío nuevo. |
| …el firmante reenvía su enlace a otra persona | Esa persona puede firmar en su nombre. El registro mostrará una dirección de red distinta, pero el servicio no lo impide. Para algo más de control: verificación por correo (1.2). |
| …quiero recordatorios automáticos | No están: son Pro. Se recuerda a mano. |
| …quiero que una persona del equipo solo pueda mirar | No se puede: en la edición libre todos son administradores. |
| …quiero mi logotipo en la página de firma | No está: es Pro. Se conserva el aspecto del producto. |
| …archivo un envío completado | Se oculta. Los datos siguen guardados y se puede desarchivar. |
| …elimino una plantilla | Se eliminan también todos sus documentos firmados. Archivar en vez de eliminar. |
| …alguien pide sus datos | 8.5: buscar sus envíos y descargarlos uno por uno. No hay descarga por persona. |
| …alguien pide que lo borren | 8.6: se eliminan envíos completos, no personas. Lo que deba conservarse se explica al titular. |
| …un abogado o una contraparte pregunta si esto es firma electrónica avanzada | No. Es firma electrónica simple. Ver «Alcance legal». |
| …necesito un documento con firma avanzada o ante notario | Firmas no sirve para eso. Usar un prestador acreditado o la notaría. |
| …no encuentro dónde cambiar el correo de salida | Lo opera Hefesto (8.7). |
| …quité a un usuario y sigue en una lista | «Eliminar» lo archivó: está en «Usuarios Archivados», sin acceso. |
| …la pyme deja el servicio | Puede descargar antes sus documentos, registros y planillas. La exportación completa y el retiro de la instalación son [según diseño, aún no construido]. |

# Alcance legal

- La firma que produce Firmas es una **firma electrónica simple**: una imagen de firma puesta por una persona
  que entró con un enlace enviado a un correo, más un registro de cuándo y desde dónde lo hizo.
- **No es firma electrónica avanzada** de la Ley 19.799. No interviene un prestador de servicios de
  certificación acreditado, y el sello que el servicio pone en el PDF no equivale a un certificado de firma
  avanzada.
- **No reemplaza a una notaría** ni cumple ninguna formalidad que la ley exija ante notario, conservador u otro
  ministro de fe.
- **El servicio no comprueba la identidad** del firmante. Comprueba, como mucho, que tuvo acceso a una casilla
  de correo.
- **Qué documentos exigen firma avanzada, instrumento público o intervención notarial es una evaluación legal
  pendiente.** Hasta tenerla, ni Hefesto ni este manual afirman que un tipo de documento determinado quede
  válidamente firmado con este servicio. La pyme debe consultarlo con su asesoría legal antes de usarlo para
  cada tipo de documento.

# Matriz de cobertura por rol

| Área | Firmante (Julián, Elena) | Prepara y envía (Camila) | Administrador (Patricio) | Operación Hefesto (Tomás) |
|---|---|---|---|---|
| Página de firma (completar, firmar, rechazar, delegar, copia) | usa | — | — | — |
| Plantillas y campos | — | gestiona | gestiona | — |
| Enviar, orden de firma, enlaces | — | gestiona | gestiona | — |
| Estado, recordar a mano, corregir destinatario | — | gestiona | gestiona | — |
| Documento firmado, registro de auditoría, exportación | recibe su copia | descarga | descarga | — |
| Archivar y recuperar | — | gestiona | gestiona | — |
| Eliminar para siempre | — | puede (se sugiere que no) | decide | — |
| Usuarios del equipo | — | puede (se sugiere que no) | decide | asiste |
| Reglas de firma y textos de correo | — | puede (se sugiere que no) | decide | — |
| Acceso y borrado de datos de una persona | lo pide | deriva | resuelve | asiste |
| Almacenamiento, conexiones, certificados, correo de salida | — | a la vista, no tocar | a la vista, pide | gestiona |

«Puede (se sugiere que no)» no es un permiso del producto: en la edición libre Camila y Patricio tienen el
mismo acceso. El reparto es un acuerdo interno de la pyme.

---

# Manuales por rol

## Manual de Julián y Elena (quien recibe el enlace y firma)

**Quién eres y qué vas a lograr:** recibiste un documento para firmar. Lo vas a leer, completar y firmar desde
tu teléfono o computador, sin crear cuenta, y te vas a quedar con tu copia.

1. **Abres el correo** y pulsas «Revisar y Firmar» (1.1). Si te pide un código, llega a tu mismo correo (1.2).
2. **Lees el documento completo** antes de escribir nada.
3. **Completas tus campos** (1.3) y **firmas** (1.4).
4. **Pulsas «Firmar y Completar»** (1.5). Hasta ese momento no has firmado nada.
5. **Descargas tu copia** o te la mandas por correo (1.6).
6. Si no estás de acuerdo, **rechazas y dices por qué** (1.7). Si no te corresponde a ti, **delegas** (1.8), si
   la opción aparece.

*Lo que conviene saber:* el enlace es personal, no lo reenvíes. Al firmar queda registrada la fecha, la hora y
la dirección de red desde la que firmaste. Si te equivocaste después de firmar, avísale a quien te lo envió. Y
si quieres saber qué datos tuyos guardan o pedir que los borren, escríbele a la empresa que te mandó el
documento.

## Manual de Camila (quien prepara y envía)

**Quién eres y qué vas a lograr:** mandas documentos a firmar y sabes en todo momento en qué va cada uno.

*Una vez por tipo de documento:*
1. **Subes el PDF** y creas la plantilla (3.1).
2. **Defines las partes** con nombres claros (3.2) y **colocas los campos** de cada una (3.3, 3.4).
3. **Revisas las preferencias**: plazo para firmar, qué se adjunta al correo final (3.6).
4. **Te lo envías a ti misma** como prueba, con dos correos tuyos, y lo firmas (4.2, 4.6).

*Tu día:*
5. **Entras** al panel (2.1).
6. **Envías**: una persona (4.1) o varias en un mismo documento (4.2), con «Conservar orden» si corresponde
   (4.3).
7. **Miras los pendientes** (5.1). A quien lleva días sin firmar, **le reenvías el correo** (5.2): nadie lo
   hará por ti.
8. Cuando un envío queda «Completado», **descargas el documento y el registro de auditoría** (6.1, 6.2) y los
   guardas donde la corredora lleva sus contratos.
9. **Archivas** lo cerrado (7.1).
10. Si alguien pregunta por sus datos o pide que lo borren, **se lo pasas a Patricio**.

*Lo que conviene recordar:* un envío no se edita, se rehace. Archivar no borra; eliminar no tiene vuelta. No
toques las pantallas de configuración que opera Hefesto (8.7). Y no le digas a un cliente que esto es firma
avanzada ni que reemplaza a la notaría: no lo es.

## Manual de Patricio (administrador de la pyme)

**Quién eres y qué vas a lograr:** respondes por cómo firma tu empresa: quién entra, con qué reglas, qué se
guarda y qué se le responde a quien pregunta por sus datos.

*Al comenzar (una vez):*
1. **Activas Firmas** desde el panel de Hefesto **[según diseño, aún no construido]**. Precio: **[precio por
   definir]**.
2. **Consultas con tu asesoría legal** para qué documentos puedes usar una firma electrónica simple. Es la
   decisión más importante y no la toma el servicio.
3. **Fijas tu contraseña y el segundo paso** (2.2, 2.3).
4. **Revisas los datos de la cuenta**, sobre todo la zona horaria (8.2).
5. **Defines las reglas de firma** (8.3) y **los avisos** (8.4).
6. **Invitas al equipo** (8.1), sabiendo que todos tendrán acceso completo.
7. **Acuerdas con el equipo** quién puede eliminar y quién no, porque el producto no lo impide.

*Cada mes:*
8. **Revisas los envíos pendientes** que llevan mucho tiempo (5.1) y decides si se archivan.
9. **Revisas quién tiene acceso** y quitas a quien ya no trabaja en la empresa (8.1).

*Cuando ocurra:*
10. **Respondes una solicitud de acceso** (8.5) o **de borrado** (8.6).
11. **Compruebas un PDF** que alguien presenta (6.5).
12. **Pides a Hefesto** cualquier cambio de almacenamiento, conexiones o correo de salida (8.7).

---

# Cómo usar esto

## Para los manuales

- Uno por persona, ordenado como su día real (los tres de arriba). Cada uno abre con «quién eres y qué vas a
  lograr».
- El de Julián y Elena sirve además como texto de ayuda que la pyme puede pegar en su correo de invitación.
- Antes de publicar cualquier manual: instalar el servicio de prueba, recorrer cada tarea y reemplazar las
  marcas [sin verificar] por lo que de verdad muestra la pantalla. En especial: qué funciones quedan bloqueadas
  como Pro, el borrado de envíos (7.3) y lo que contienen las descargas.
- La sección «Alcance legal» va en todos los manuales, sin recortar.

## Para los guiones

- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol y solo con datos ficticios.
