# Bóveda — Catálogo funcional y manuales por rol

> **Qué es.** Bóveda es el gestor de contraseñas para el equipo de una pyme, ofrecido por Hefesto. Cada persona guarda
> sus claves en una caja fuerte propia y la empresa comparte las claves de trabajo por «colecciones», sin WhatsApp ni
> planillas.
> **Frentes.** La página web de la Bóveda de tu empresa, la extensión del navegador y la aplicación del teléfono.
> Bóveda es compatible con las aplicaciones Bitwarden: esas son las aplicaciones que se instalan.
> **Quiénes lo usan.** El integrante del equipo, el encargado que administra la organización y las colecciones, y el
> dueño de la pyme.
>
> Bóveda funciona con Vaultwarden, software libre bajo AGPL-3.0. Código fuente:
> <https://github.com/dani-garcia/vaultwarden>. Hefesto no está afiliado a Vaultwarden ni a Bitwarden.

## Nota inicial: léela antes de usar este documento

1. **Nada de lo que aquí se describe se probó en vivo.** No hay una Bóveda desplegada. Este manual se escribió a
   partir del kit de instalación de Hefesto, de la especificación del servicio y de la documentación oficial
   (wiki de Vaultwarden, ayuda de las aplicaciones compatibles y su catálogo público de textos en español, leídos el
   1 de diciembre de 2026). Antes de publicar el manual o grabar el video hay que recorrer cada tarea en una
   instalación de prueba con datos ficticios y corregir lo que difiera.
2. **El servicio todavía no está disponible.** La activación en un clic, el ingreso con la cuenta Hefesto y los
   respaldos con restauración probada son diseño. Cada vez que aparecen van marcados
   **[según diseño, aún no construido]**.
3. **Cómo leer los textos de pantalla.**
   - Un texto entre comillas angulares, como «Contraseña maestra», aparece tal cual en el catálogo público de textos
     en español de las aplicaciones compatibles. No se vio en una pantalla real de Bóveda, y la versión que traiga
     el servicio puede diferir.
   - Un texto seguido de **[sin verificar]** no se pudo confirmar en ninguna fuente: es la mejor aproximación y
     hay que revisarla en pantalla.
   - Las aplicaciones llaman «caja fuerte» a lo que este servicio llama Bóveda. En este manual, **Bóveda** es el
     servicio y **caja fuerte** es el espacio de cada persona dentro de él.
   - Algunos textos de las aplicaciones nombran a su fabricante. Es el texto de la aplicación, no el nombre del
     servicio.
4. **Funciones apagadas en la instalación actual.** El kit de Hefesto parte con el envío seguro («Send»), el acceso
   de emergencia, las invitaciones por correo y los avisos instantáneos al teléfono **apagados**. Encenderlos es una
   decisión pendiente de Hefesto. Las tareas correspondientes van marcadas **[apagado en la instalación actual]**.
5. Todos los nombres, correos y empresas de este documento son ficticios. Nunca aparece una contraseña real.

## Lo más importante, sin suavizar

**Si olvidas tu contraseña maestra, nadie puede recuperar tu caja fuerte. Hefesto tampoco.**

- Tu contraseña maestra no se guarda en ninguna parte. Con ella se cierra y se abre tu caja fuerte en tu propio
  equipo. Hefesto solo almacena el contenido ya cerrado y no tiene cómo abrirlo.
- No existe un botón «olvidé mi contraseña» que te devuelva tus claves. La pista de contraseña es solo un texto que
  tú escribiste para ayudarte a recordar.
- Restaurar un respaldo no sirve: el respaldo contiene la misma caja fuerte cerrada con la misma contraseña.
- La propia pantalla de registro lo advierte: «¡Las contraseñas maestras no pueden ser recuperadas si las olvidas!».
- Solo hay salidas si se prepararon **antes** del olvido, y ninguna pasa por Hefesto:
  un contacto de emergencia designado por ti (tarea 6.1) o la recuperación de cuenta por parte de tu organización, si
  tu empresa la activó y tú te inscribiste (tarea 6.3). Ambas están hoy sin habilitar o sin probar.
- Si no preparaste nada: tu cuenta se elimina, se crea una nueva y vuelves a cargar tus claves a mano. Lo que estaba
  en las colecciones de la empresa no se pierde, porque lo siguen teniendo las demás personas con acceso.

---

# El elenco (quiénes lo usan)

Una oficina contable ficticia de Rancagua, **Contadores Araucaria**, con cuatro personas. Los retratos son
ficticios, generados por IA: un solo retrato por personaje, reutilizado en todos los manuales y videos.

- **Marcela Fuentes** — dueña de la oficina · foto: `demo/assets/marcela.png` · Quiere dejar de depender de la
  memoria de cada uno y saber que, si alguien se va, las claves de los clientes no se van con esa persona.
- **Rodrigo Pizarro** — contador y encargado de la Bóveda · foto: `demo/assets/rodrigo.png` · Ordena las claves por
  cliente, decide quién ve qué y da de alta y de baja a las personas.
- **Camila Soto** — asistente contable, recién contratada · foto: `demo/assets/camila.png` · Quiere empezar a
  trabajar el primer día sin pedir claves por chat ni anotarlas en un cuaderno.
- **Javier Muñoz** — asistente contable que deja la oficina · foto: `demo/assets/javier.png` · Se va en buenos
  términos; su salida muestra qué pasa con los accesos de alguien que ya no trabaja ahí.

> Prompt de cada retrato: rostro ficticio, adulto chileno (Marcela 52, Rodrigo 38, Camila 26, Javier 31), expresión
> amable, fondo neutro, foto tipo carnet. Nunca la cara de una persona real.

# El recorrido de un caso (de punta a punta)

En Contadores Araucaria las claves viven en un grupo de WhatsApp llamado «Claves oficina» y en una planilla. Un
lunes un cliente pregunta quién entró a su portal tributario el fin de semana y nadie sabe responder.

1. **Marcela** contrata Bóveda desde su panel de Hefesto **[según diseño, aún no construido]** y nombra a
   **Rodrigo** encargado.
2. **Rodrigo** crea la organización «Contadores Araucaria» y tres colecciones: «Clientes — portales tributarios»,
   «Bancos de la oficina» y «Servicios internos». Invita a Marcela, a Camila y a Javier.
3. **Camila** recibe la invitación en su primer día. Crea su cuenta, elige su contraseña maestra, la anota en papel
   y la guarda en su casa. Activa el segundo factor con su teléfono e instala la extensión del navegador.
4. **Rodrigo confirma** a Camila. Recién entonces ella ve las colecciones que le asignaron. *Traspaso: lo que Rodrigo
   ordenó en colecciones es lo que Camila encuentra al abrir su caja fuerte.*
5. Camila entra al portal de un cliente: la extensión rellena usuario y clave. Ella nunca escribió ni vio esa clave
   en un chat.
6. Un cliente nuevo le dicta a Camila su clave por teléfono. Ella la guarda como elemento nuevo y la asigna a la
   colección de clientes. *Traspaso: desde ese momento Rodrigo y Marcela también la tienen.*
7. **Javier** renuncia. Rodrigo le quita el acceso a la organización ese mismo día y cambia las claves que Javier
   conocía, porque quitar el acceso no borra lo que una persona ya vio o copió.
8. A fin de mes **Marcela** exporta la caja fuerte de la organización, guarda el archivo protegido con contraseña
   en un lugar seguro y borra el grupo «Claves oficina».

Este recorrido es el guion del video introductorio y la primera página de cada manual.

---

# Parte 1 · Llegar a la Bóveda

## 1.1 Contratar y activar Bóveda para la empresa **[según diseño, aún no construido]**
- **Qué es / para qué:** el dueño activa el servicio para su empresa desde su panel de Hefesto. Hefesto crea una
  Bóveda exclusiva para esa empresa, separada de las de otros clientes.
- **Pasos (diseño):**
  1. Entra a tu panel de Hefesto y abre el catálogo de servicios.
  2. Abre la ficha de Bóveda: verás la descripción, el precio **[precio por definir]**, la licencia del software y
     el aviso de tratamiento de datos.
  3. Acepta el contrato de encargo de tratamiento de datos (una sola vez, antes del primer servicio).
  4. Pulsa «Activar» **[sin verificar]**.
  5. Indica qué personas de tu cuenta usarán la Bóveda.
- **El sistema confirma (diseño):** un aviso en tu panel con el acceso a la Bóveda de tu empresa
  **[sin verificar]**. Si no hay capacidad disponible, el pedido queda en espera, con aviso y sin cobro.
- **Quién:** dueño de la pyme.
- **Hoy:** la instalación la hace el equipo de Hefesto a mano. El primer acceso del propietario se crea de forma
  privada antes de publicar la dirección; Hefesto no conoce ni elige su contraseña maestra.

## 1.2 Recibir la invitación
- **Qué es / para qué:** la puerta de entrada de cada integrante. Nadie puede registrarse por su cuenta: solo entra
  quien fue invitado por el encargado.
- **Pasos:**
  1. Revisa tu correo de trabajo: llega un mensaje de la Bóveda de tu empresa con un enlace para unirte
     **[sin verificar: asunto y texto del correo]**.
  2. Abre el enlace. Verás la pantalla «Únete a la organización».
  3. Si aún no tienes cuenta, sigue con la tarea 1.3.
- **El sistema confirma:** «Invitación Aceptada». Todavía no ves nada compartido: falta que el encargado te
  confirme (tarea 7.4).
- **Quién:** integrante del equipo; también el dueño cuando lo invita el encargado.
- **[apagado en la instalación actual]** Las invitaciones por correo necesitan que Hefesto configure el envío de
  correos de la Bóveda. Sin eso, el encargado te avisa por otro medio y tú creas la cuenta con el mismo correo con
  que te invitó, en la dirección de la Bóveda de tu empresa **[sin verificar]**.
- **Qué pasa si…** el enlace venció o falla: «No se puede aceptar la invitación. Pida a un administrador de la
  organización que envíe una nueva invitación.»

## 1.3 Crear tu cuenta y tu contraseña maestra
- **Qué es / para qué:** la contraseña maestra es la única clave que vas a tener que recordar. Abre tu caja fuerte.
  **Si la olvidas, nadie puede recuperarla.**
- **Pasos:**
  1. En la pantalla «Crear cuenta» escribe tu «Correo electrónico» de trabajo y «Tu nombre».
  2. Pulsa «Continuar».
  3. En «Establece una contraseña fuerte», escribe tu «Contraseña maestra». Usa una frase larga que puedas recordar
     y que no uses en ningún otro lugar.
  4. Repítela en «Confirmar contraseña maestra».
  5. Opcional: escribe una «Pista de contraseña maestra (opcional)». Que te ayude a ti y no le sirva a otro.
  6. Pulsa «Crear cuenta».
  7. Anota la contraseña maestra en papel y guárdala fuera de la oficina, en un lugar que solo tú conozcas.
- **El sistema confirma:** «¡Tu nueva cuenta ha sido creada!».
- **Quién:** todos.
- **Qué pasa si…**
  - la contraseña es corta: «La contraseña maestra debe tener al menos $VALUE$ caracteres.» (la pantalla muestra el
    número mínimo).
  - no coinciden: «La confirmación de contraseña maestra no coincide.»
  - es fácil de adivinar: aviso «Contraseña maestra débil».
  - el correo está mal escrito: «Correo electrónico no válido.»

## 1.4 Entrar con tu cuenta Hefesto **[según diseño, aún no construido]**
- **Qué es / para qué:** entrar a la Bóveda con la misma cuenta que usas en Hefesto, sin otro usuario más.
- **Pasos (diseño):** en la pantalla de ingreso, pulsa «Entrar con Hefesto» **[sin verificar]**, identifícate en
  Hefesto y luego escribe tu contraseña maestra.
- **El sistema confirma:** se abre tu caja fuerte.
- **Quién:** todos.
- **Importante:** aun entrando con la cuenta Hefesto, la Bóveda **sigue pidiendo la contraseña maestra**. Es así a
  propósito: tu cuenta Hefesto dice quién eres; tu contraseña maestra abre tu caja fuerte. Por eso Hefesto no puede
  recuperarla.
- **Hoy:** se entra con correo y contraseña maestra (tarea 1.6).

## 1.5 Instalar la extensión del navegador y la aplicación del teléfono
- **Qué es / para qué:** la extensión guarda y rellena tus claves mientras trabajas; la aplicación te las deja a
  mano en el teléfono. Son las aplicaciones Bitwarden, que son compatibles con Bóveda.
- **Pasos:**
  1. Instala la extensión desde la tienda oficial de tu navegador y la aplicación desde la tienda oficial de tu
     teléfono.
  2. **Antes de escribir tu correo**, indica que tu cuenta está en la Bóveda de tu empresa: en la pantalla de
     ingreso abre el selector de servidor **[sin verificar: nombre del selector]** y elige «autoalojado».
  3. En «Entorno de alojamiento propio», escribe en «URL del servidor» la dirección de la Bóveda de tu empresa
     (te la entrega el encargado; ejemplo ficticio: `https://boveda-a1b2c3.servicios.example`).
  4. Pulsa «Guardar».
  5. Escribe tu correo, pulsa «Continuar» y luego tu contraseña maestra.
- **El sistema confirma:** «Las URLs del entorno han sido guardadas.» y, al entrar, tu caja fuerte.
- **Quién:** todos.
- **Qué pasa si…** te saltas el paso 2: la aplicación busca tu cuenta en otro servicio y te dice que el correo o la
  contraseña son incorrectos **[sin verificar: texto del mensaje]**. No es que tu clave esté mala: falta indicar la
  dirección de tu Bóveda.
- **Límite conocido:** Hefesto prueba el servicio con versiones concretas de las aplicaciones. No se garantiza que
  toda versión futura funcione igual; la lista de versiones probadas **[por definir]**.

## 1.6 Entrar y salir cada día
- **Qué es / para qué:** abrir tu caja fuerte al empezar y dejarla cerrada cuando te alejas.
- **Pasos:**
  1. En la página de la Bóveda de tu empresa escribe tu correo y pulsa «Continuar».
  2. Escribe tu «Contraseña maestra» y pulsa «Identificarse» (en la extensión el botón dice «Acceder»).
  3. Si tienes segundo factor, escribe el código de tu teléfono.
  4. Para cerrar sin salir del todo: «Bloquear ahora». Para volver: escribe la contraseña maestra y pulsa
     «Desbloquear».
  5. Para salir del todo: «Cerrar sesión».
- **El sistema confirma:** al entrar, la lista de tu caja fuerte. Bloqueada, la extensión muestra «Tu caja fuerte
  está bloqueada. Verifica tu identidad para continuar.»
- **Quién:** todos.
- **Qué pasa si…**
  - te equivocas: «Contraseña maestra no válida».
  - estuviste mucho rato sin usarla: «Tu sesión ha expirado.» Vuelve a entrar.
  - quieres ver tu pista: «Solicitar pista de la contraseña»; la respuesta es «Te hemos enviado un correo
    electrónico con la pista de tu contraseña maestra.» (requiere el envío de correos, hoy apagado). La pista no
    recupera nada: solo te muestra lo que tú escribiste.

# Parte 2 · Proteger tu cuenta

## 2.1 Activar el segundo factor
- **Qué es / para qué:** además de la contraseña maestra, se pide un código que solo está en tu teléfono. Si alguien
  adivina tu contraseña, igual no entra.
- **Pasos:**
  1. En la página web abre «Configuración» → «Seguridad» → «Autenticación en dos pasos»
     **[sin verificar: ruta exacta del menú]**.
  2. En «Aplicación de autenticación» pulsa «Gestionar».
  3. Escribe tu contraseña maestra.
  4. Escanea el código QR con la aplicación de autenticación de tu teléfono.
  5. Escribe el código de seis dígitos que muestra el teléfono y pulsa «Activar».
- **El sistema confirma:** el método queda marcado «Activado».
- **Quién:** todos. El encargado puede exigirlo a toda la organización (tarea 7.6).
- **Otros métodos que existen en el software:** «Correo electrónico» (necesita el envío de correos, hoy apagado) y
  llave de seguridad «FIDO2 WebAuthn». Las llaves se registran solo en la dirección definitiva de la Bóveda.

## 2.2 Guardar tu código de recuperación del segundo factor
- **Qué es / para qué:** un código de un solo uso para entrar si pierdes el teléfono. **No recupera la contraseña
  maestra**: solo apaga el segundo factor.
- **Pasos:**
  1. En «Autenticación en dos pasos» pulsa «Ver código de recuperación».
  2. Escribe tu contraseña maestra.
  3. Copia el código en papel y guárdalo junto a tu contraseña maestra, fuera de la Bóveda.
- **El sistema confirma:** muestra el «Código de recuperación».
- **Quién:** todos.
- **Qué pasa si pierdes el teléfono:** en la pantalla de ingreso elige «Recuperar autenticación en dos pasos»,
  escribe correo, contraseña maestra y el código. Eso apaga todos los métodos; actívalo de nuevo al entrar.
- **Qué pasa si pierdes el teléfono y no tienes el código:** no puedes entrar. La única salida prevista en el
  software es la recuperación de cuenta por tu organización (tarea 6.3), que hoy no está probada en Bóveda.

## 2.3 Cambiar tu contraseña maestra
- **Qué es / para qué:** cambiarla cuando crees que alguien la vio. Para cambiarla necesitas saber la actual.
- **Pasos:** «Configuración» → «Seguridad» → «Contraseña maestra» **[sin verificar: ruta]** → escribe la actual y
  la nueva → «Cambiar contraseña maestra».
- **El sistema confirma:** cierra tu sesión en todos tus equipos y te pide entrar con la nueva
  **[sin verificar: texto]**.
- **Quién:** todos.

## 2.4 Cerrar tu sesión en todos los equipos
- **Qué es / para qué:** si perdiste un computador o un teléfono con la sesión abierta.
- **Pasos:** «Configuración» → «Mi cuenta» → «Zona peligrosa» → «Desautorizar sesiones» → confirma con tu
  contraseña maestra.
- **El sistema confirma:** todas las sesiones se cierran **[sin verificar: texto]**. Según la documentación oficial,
  una sesión abierta en otro equipo puede seguir activa hasta una hora.
- **Quién:** todos.

# Parte 3 · El uso diario: guardar y rellenar claves

## 3.1 Guardar una clave mientras entras a un sitio
- **Qué es / para qué:** la forma más fácil de cargar tus claves: entras al sitio como siempre y la extensión te
  ofrece guardarla.
- **Pasos:**
  1. Entra al sitio escribiendo usuario y clave como siempre.
  2. Aparece una barra de la extensión que pregunta si debe recordar la contraseña (el texto de la aplicación nombra
     a su fabricante).
  3. Pulsa «Guardar».
- **El sistema confirma:** «Inicio de sesión guardado».
- **Quién:** todos.
- **Qué pasa si…** ya tenías guardada una clave distinta para ese sitio: la barra ofrece «Actualizar» y confirma
  «Inicio de sesión actualizado».

## 3.2 Añadir una clave a mano
- **Qué es / para qué:** guardar una clave que alguien te dicta o que tienes en un papel.
- **Pasos:**
  1. Pulsa «Nuevo» y elige «Inicio de sesión».
  2. Completa «Nombre» (ejemplo ficticio: «Portal tributario — Ferretería El Roble»), «Usuario», «Contraseña» y
     «Página web (URI)».
  3. Si corresponde, agrega «Notas» (por ejemplo, a quién llamar si la clave falla).
  4. Pulsa «Guardar».
- **El sistema confirma:** «Elemento añadido».
- **Quién:** todos.
- **Otros tipos de elemento:** «Tarjeta», «Identidad», «Nota segura» y «Clave SSH».

## 3.3 Rellenar una clave en un sitio
- **Qué es / para qué:** entrar a un sitio sin escribir ni copiar la clave.
- **Pasos:**
  1. Abre la página de ingreso del sitio.
  2. Abre la extensión: en «Sugerencias de autocompletado» aparece el elemento de ese sitio.
  3. Pulsa «Rellenar».
- **El sistema confirma:** el formulario queda completo («Elemento autocompletado»).
- **Quién:** todos.
- **Qué pasa si…** no hay nada guardado para ese sitio: «Guarda un elemento de inicio de sesión para este sitio
  para autocompletar».
- **Consejo:** si la extensión no ofrece nada en una página que dice ser tu banco, desconfía: puede ser una página
  falsa con otra dirección.

## 3.4 Crear una contraseña nueva y segura
- **Qué es / para qué:** dejar de inventar claves parecidas. El «Generador» crea una distinta para cada sitio.
- **Pasos:** al crear o editar un elemento pulsa «Generar contraseña», ajusta la «Longitud» si quieres, y guarda.
  También está en el menú «Generador».
- **El sistema confirma:** la contraseña queda en el campo, oculta con puntos.
- **Quién:** todos.

## 3.5 Buscar una clave y copiarla
- **Qué es / para qué:** para aplicaciones o equipos donde la extensión no puede rellenar.
- **Pasos:** escribe en «Buscar en caja fuerte», abre el elemento y pulsa «Copiar usuario» o «Copiar contraseña».
- **El sistema confirma:** aviso de que el valor se copió **[sin verificar: texto]**.
- **Quién:** todos.
- **Qué pasa si…** el elemento está en una colección donde tienes permiso con contraseñas ocultas: puedes rellenar,
  pero no ver ni copiar la contraseña. Ojo: ocultar no es impedir; quien rellena una clave en un sitio podría
  llegar a verla por otros medios.

## 3.6 Corregir una clave y ver su historial
- **Qué es / para qué:** actualizar una clave que cambió y ver cuál era la anterior.
- **Pasos:** abre el elemento → «Editar elemento» → cambia el dato → «Guardar». Las claves anteriores quedan en
  «Historial de contraseñas».
- **El sistema confirma:** «Elemento editado».
- **Quién:** todos en sus elementos; en las colecciones, quienes tengan «Editar elementos».

## 3.7 Eliminar una clave y recuperarla de la papelera
- **Qué es / para qué:** sacar lo que ya no sirve, con margen para arrepentirse.
- **Pasos:**
  1. Abre el elemento → «Eliminar elemento» → confirma «¿Estás seguro de que quieres eliminar este elemento?».
  2. Para recuperarlo: abre «Papelera» → «Restaurar».
  3. Para borrarlo del todo: en «Papelera» → «Eliminar de forma permanente».
- **El sistema confirma:** «Elemento eliminado», «Elemento restaurado» o «Elemento eliminado de forma permanente».
- **Quién:** todos en sus elementos; en las colecciones, según permiso.
- **Lo que el sistema hace solo:** la papelera se vacía sola pasado un tiempo **[sin verificar: plazo en Bóveda]**.

## 3.8 Poner al día tus equipos
- **Qué es / para qué:** que el teléfono y el computador muestren lo mismo.
- **Pasos:** en la extensión o la aplicación, «Ajustes» → «Sincronizar» → «Sincronizar ahora».
- **El sistema confirma:** «Sincronización completada».
- **Quién:** todos.
- **[apagado en la instalación actual]** Los avisos instantáneos al teléfono están apagados: un cambio hecho en el
  computador puede tardar en verse en el teléfono hasta que sincronices a mano.

# Parte 4 · Compartir claves con el equipo

## 4.1 Ver las claves que la empresa te compartió
- **Qué es / para qué:** las claves de trabajo no son tuyas: son de la organización y están ordenadas en
  «Colecciones». Ves solo las colecciones que te asignaron.
- **Pasos:**
  1. Espera a que el encargado te confirme (tarea 7.4).
  2. Abre tu caja fuerte: junto a «Mi caja fuerte» aparece la de tu organización, y a la izquierda sus
     «Colecciones».
  3. Pulsa una colección para ver sus elementos.
- **El sistema confirma:** la lista de elementos de la colección. Si no hay nada: «No hay elementos que listar.»
- **Quién:** integrante, encargado, dueño.
- **Traspaso:** lo que el encargado ordenó es lo que tú ves. Si te falta una clave, pídele la colección, no la clave.

## 4.2 Pasar una clave tuya a la empresa
- **Qué es / para qué:** una clave de trabajo que guardaste en tu caja fuerte personal debe quedar en la
  organización, para que no dependa de ti.
- **Pasos:**
  1. Abre el menú del elemento y elige «Asignar a colecciones» (en algunas versiones, «Mover a la organización»).
  2. Elige la organización y marca una o más colecciones.
  3. Guarda.
- **El sistema confirma:** el elemento aparece en la colección **[sin verificar: texto del aviso]**.
- **Quién:** todos, en colecciones donde puedan editar.
- **Qué pasa si…** no marcas ninguna: «Debes seleccionar al menos una colección.»
- **Importante:** desde ese momento el elemento **es de la organización**. Si te vas de la empresa, se queda.

## 4.3 Enviar un dato de forma segura a alguien de fuera («Send») **[apagado en la instalación actual]**
- **Qué es / para qué:** mandar una clave o un dato a un cliente o proveedor con un enlace que se borra solo, en
  vez de escribirlo en un correo o chat que queda para siempre.
- **Pasos (según la ayuda oficial de las aplicaciones):**
  1. Abre «Send» y pulsa «Nuevo».
  2. Elige «Texto» (o «Archivo»).
  3. Escribe un «Nombre» (lo ve quien abre el enlace) y el «Texto a compartir».
  4. Elige la «Fecha de eliminación».
  5. Opcional: limita el «Número máximo de accesos» y protégelo con contraseña.
  6. Pulsa «Guardar» y luego «Copiar enlace Send».
  7. Manda el enlace por un medio y la contraseña del enlace por otro distinto.
- **El sistema confirma:** «Send creado».
- **Quién:** todos.
- **Qué pasa si…** se alcanzó el tope de aperturas: «Nadie puede ver este Send tras alcanzar el límite.»
- **Estado:** en la instalación actual esta función está apagada; no la prometas. La persona que recibe el enlace
  no necesita cuenta.

# Parte 5 · Los archivos que salen de la Bóveda

## 5.1 Exportar tu caja fuerte personal
- **Qué es / para qué:** llevarte una copia de tus claves, por respaldo propio o para pasarlas a otro gestor.
- **Pasos:**
  1. En la página web abre «Herramientas» → exportar caja fuerte **[sin verificar: nombre de la opción]**.
  2. En «Exportar desde» elige «Mi caja fuerte».
  3. Elige el «Formato de archivo».
  4. Si elegiste el formato cifrado, elige el «Tipo de exportación»: «Cuenta restringida» o «Protegida con
     contraseña».
  5. Confirma con tu contraseña maestra («Confirmar la exportación de la bóveda»).
- **El sistema confirma:** descarga un archivo y avisa «El contenido de tu caja fuerte ha sido exportado.»
- **Quién:** todos.
- **Qué contiene el archivo (según la ayuda oficial):**

  | Formato | Qué trae | Cuidado |
  |---|---|---|
  | Planilla de texto (.csv) | Inicios de sesión y notas seguras | **Se lee a simple vista.** No trae tarjetas ni identidades |
  | Archivo de datos (.json) | Inicios de sesión, notas, tarjetas, identidades, llaves de acceso y claves SSH | **Se lee a simple vista** |
  | Archivo de datos cifrado (.json cifrado) | Lo mismo, ilegible sin la clave | «Cuenta restringida»: solo vuelve a entrar a tu misma cuenta. «Protegida con contraseña»: se abre en cualquier cuenta con la contraseña del archivo |
  | Comprimido con adjuntos (.zip) | Lo anterior más los archivos adjuntos | Solo para la caja fuerte personal |

  **No trae nunca:** lo que está en la papelera, los envíos «Send», ni los elementos que son de la organización.
- **Regla de la casa:** un archivo que se lee a simple vista es lo mismo que la planilla de claves que querías
  dejar. Si lo necesitas, úsalo y bórralo; no lo mandes por correo ni lo subas a una carpeta compartida.

## 5.2 Exportar la caja fuerte de la organización
- **Qué es / para qué:** la copia de las claves de la empresa que el dueño guarda bajo su control.
- **Pasos:** igual que 5.1, pero en «Exportar desde» elige el nombre de la organización («Exportando caja fuerte de
  la organización»).
- **El sistema confirma:** «El contenido de tu caja fuerte ha sido exportado.»
- **Quién:** dueño y encargado (propietarios y administradores). Quien tiene «Gestionar colección» puede exportar
  esas colecciones.
- **Qué contiene:** solo los elementos de las colecciones de la organización. **No** incluye las cajas fuertes
  personales de nadie: la empresa no puede exportar lo personal de sus trabajadores.

## 5.3 Traer tus claves desde otro gestor o desde el navegador
- **Qué es / para qué:** no partir de cero.
- **Pasos:** en la página web, «Herramientas» → «Importar datos» → elige de dónde viene el archivo → súbelo.
- **El sistema confirma:** cantidad de elementos importados **[sin verificar: texto]**.
- **Quién:** todos; a las colecciones, el encargado.
- **Cuidado:** prueba primero con pocos elementos. Importar dos veces duplica. El archivo de origen suele leerse a
  simple vista: bórralo al terminar.

# Parte 6 · Prepararse para lo peor (se hace antes, no después)

## 6.1 Designar un contacto de emergencia **[apagado en la instalación actual]**
- **Qué es / para qué:** eliges a una persona de confianza que, si a ti te pasa algo o olvidas tu contraseña
  maestra, puede pedir acceso a tu caja fuerte personal. Tú puedes rechazar la petición mientras corre un plazo de
  espera.
- **Pasos (según la ayuda oficial):**
  1. «Configuración» → «Acceso de emergencia» → «Añadir contacto de emergencia».
  2. Escribe el correo de la persona (debe tener cuenta en la misma Bóveda).
  3. Elige el nivel: «Ver» (solo mira tus elementos) o tomar el control de la cuenta **[sin verificar: nombre en
     español]** (crea una contraseña maestra nueva para tu cuenta).
  4. Elige el «Tiempo de espera» («Tiempo requerido antes de conceder el acceso automáticamente.»).
  5. La persona acepta la invitación y tú la confirmas.
- **El sistema confirma:** el contacto aparece en «Contactos de emergencia confiables».
- **Quién:** todos; imprescindible para el dueño.
- **Cuidado:** tomar el control reemplaza tu contraseña maestra y quita tu segundo factor. Si eres propietario de
  la organización, la pantalla advierte que tu contacto podrá usar todos tus permisos de propietario.
- **Estado:** apagado en la instalación actual. Hefesto debe decidir si lo habilita; necesita además el envío de
  correos.

## 6.2 Pedir el acceso de emergencia a la cuenta de otra persona **[apagado en la instalación actual]**
- **Qué es / para qué:** lo que hace el contacto de confianza cuando llega el momento.
- **Pasos:** «Acceso de emergencia» → junto al nombre de la persona, «Solicitar acceso» → confirma. La persona
  recibe un aviso y puede «Aprobar» o «Rechazar». Si no responde, el acceso se concede al cumplirse la espera.
- **El sistema confirma:** «Acceso de emergencia iniciado»; luego «Acceso de emergencia aprobado.» o «Acceso de
  emergencia rechazado».
- **Quién:** el contacto designado.

## 6.3 Recuperación de cuenta por la organización **[sin verificar en Bóveda]**
- **Qué es / para qué:** el software permite que la organización active una política con la que un propietario o
  administrador puede fijar una contraseña maestra nueva a un integrante que la olvidó. Solo sirve para quien se
  **inscribió antes**.
- **Pasos (según la ayuda oficial):** el encargado activa la política de recuperación de cuenta
  **[sin verificar: nombre en español]**; cada integrante elige «Inscribirse en la recuperación de la cuenta» y
  acepta el aviso «La inscripción permitirá a los administradores de la organización cambiar su contraseña
  maestra. ¿Está seguro de que desea inscribirse?».
- **Quién:** encargado (activa y recupera), integrante (se inscribe).
- **Lo que significa de verdad:** con esto, el encargado **puede entrar a la cuenta de la persona, incluida su
  caja fuerte personal**. Es una decisión del dueño que debe avisarse por escrito al equipo. Hefesto sigue sin poder
  recuperar nada. El software la ofrece, pero no está configurada ni probada en la instalación actual: no la des
  por disponible.

# Parte 7 · Administrar la organización (el encargado)

## 7.1 Crear la organización de la empresa
- **Qué es / para qué:** el espacio común donde viven las claves de trabajo.
- **Pasos:** «Nueva organización» → nombre de la empresa → guardar **[sin verificar: campos del formulario]**.
- **El sistema confirma:** la organización aparece en «Organizaciones» y se abre su «Consola de Administración».
- **Quién:** solo la persona designada al contratar (en la instalación actual, una única cuenta puede crear
  organizaciones). Normalmente el dueño, que después suma al encargado.
- **Regla de la casa:** que la organización tenga **dos propietarios** (dueño y encargado). Si el único propietario
  olvida su contraseña maestra, nadie puede volver a administrar la organización.

## 7.2 Crear las colecciones
- **Qué es / para qué:** las carpetas compartidas. Ordénalas por quién necesita verlas, no por tipo de sitio.
- **Pasos:** en la consola → «Colecciones» → «Nuevo» → nueva colección **[sin verificar: nombre de la opción]** →
  «Nombre» → guardar.
- **El sistema confirma:** «Colección $ID$ creada.» (la pantalla pone el nombre de la colección).
- **Quién:** encargado, dueño.
- **Ejemplo ficticio:** «Clientes — portales tributarios», «Bancos de la oficina», «Servicios internos».

## 7.3 Invitar a una persona
- **Qué es / para qué:** dar de alta a un integrante con su correo de trabajo. Nada de cuentas compartidas tipo
  «oficina@».
- **Pasos:** consola → «Miembros» → «Invitar miembro» → correo → rol («Usuario», «Administrador» o «Propietario») →
  colecciones y permiso → guardar.
- **El sistema confirma:** «Usuario(s) invitados.» La persona queda como «Invitado».
- **Quién:** encargado, dueño.
- **[apagado en la instalación actual]** Requiere que Hefesto habilite las invitaciones y el envío de correos.
- **Tope de personas:** el plan fija cuántas personas usan la Bóveda y se controla en el panel de Hefesto
  **[según diseño, aún no construido]** **[precio por definir]**.

## 7.4 Confirmar a quien aceptó la invitación
- **Qué es / para qué:** el segundo paso obligatorio. Hasta que confirmas, la persona no ve nada compartido. Es el
  control para que nadie entre por un correo mal escrito.
- **Pasos:** «Miembros» → busca a la persona en estado aceptado → menú de opciones → «Confirmar».
- **El sistema confirma:** la persona pasa a confirmada **[sin verificar: texto del aviso]**.
- **Quién:** encargado, dueño.
- **Traspaso:** recién ahora el integrante ve las colecciones (tarea 4.1).

## 7.5 Decidir quién ve qué
- **Qué es / para qué:** cada colección se entrega a cada persona con un nivel de permiso.
- **Pasos:** «Colecciones» → «Editar colección» → pestaña «Acceso» → «Seleccionar grupos y miembros» → elige el
  «Permiso» → guardar.
- **Permisos:**

  | Permiso | Qué puede hacer |
  |---|---|
  | «Ver elementos» | Ver y usar las claves |
  | Ver elementos con contraseñas ocultas **[sin verificar: texto en español]** | Rellenar, sin ver ni copiar la contraseña |
  | «Editar elementos» | Además, agregar y corregir |
  | Editar elementos con contraseñas ocultas **[sin verificar: texto en español]** | Agregar y corregir sin ver las contraseñas existentes |
  | «Gestionar colección» | Además, decidir quién accede y borrar |
- **El sistema confirma:** aviso de colección guardada **[sin verificar: texto]**.
- **Quién:** encargado, dueño.
- **Regla de la casa:** lo mínimo necesario. La asistente nueva parte con «Ver elementos» en una sola colección.

## 7.6 Exigir segundo factor a todo el equipo
- **Qué es / para qué:** que nadie use la Bóveda de la empresa sin segundo factor.
- **Pasos:** consola → «Configuración» → «Políticas» → «Requiere inicio de sesión en dos pasos» → activar → guardar.
- **El sistema confirma:** la política queda activada. Su descripción: «Requiere que los usuarios establezcan un
  inicio de sesión en dos pasos en sus cuentas personales.»
- **Quién:** dueño (y encargado si es propietario).
- **Cuidado:** según la documentación, a quien no tenga segundo factor se le **revoca el acceso** a la organización
  al activarla. Avisa antes y da un plazo interno para que todos lo activen. **[sin verificar en Bóveda]**

## 7.7 Suspender el acceso de una persona
- **Qué es / para qué:** cortar el acceso de inmediato sin borrar nada (licencia, investigación, salida en curso).
- **Pasos:** «Miembros» → menú de la persona → «Revocar el acceso» → confirma. Para devolverlo: «Recuperar el
  acceso».
- **El sistema confirma:** «Acceso a la organización revocado para $ID$.» (la pantalla pone el correo).
- **Quién:** encargado, dueño.

## 7.8 Sacar a una persona que deja la empresa
- **Qué es / para qué:** que quien se va deje de ver las claves de la empresa, hoy.
- **Pasos:**
  1. «Miembros» → menú de la persona → «Eliminar» → confirma «¿Estás seguro de que deseas eliminar a este
     usuario?».
  2. Abre las colecciones a las que tenía acceso y **cambia esas claves** en cada sitio (empieza por bancos y
     portales tributarios). Guarda las nuevas en la Bóveda.
  3. Revisa si era la única persona con «Gestionar colección» en alguna colección y asigna a otra.
  4. Deja registro interno de la fecha y de qué claves se cambiaron.
- **El sistema confirma:** «Usuario $ID$ eliminado.»
- **Quién:** encargado, dueño.
- **Lo que hay que saber:**
  - Sacar a alguien de la organización **no borra lo que ya vio o copió**. Por eso el paso 2 no es opcional.
  - Un equipo sin conexión puede conservar por un tiempo una copia de solo lectura de lo que tenía.
  - Sacar a alguien **no elimina su cuenta** ni su caja fuerte personal: siguen siendo suyas. Para pedir su
    eliminación, ver tareas 8.2 y 8.4.
  - Lo que esa persona guardó solo en su caja fuerte personal **la empresa no lo tiene**. Por eso las claves de
    trabajo van siempre en colecciones (tarea 4.2).

## 7.9 Revisar qué pasó («Registro de Eventos») **[sin verificar en Bóveda]**
- **Qué es / para qué:** ver quién invitó, quién entró o qué elemento se cambió.
- **Estado:** el software ofrece un registro de eventos por organización, pero no está activado en la instalación
  actual. No lo prometas hasta que Hefesto lo confirme.
- **Quién:** encargado, dueño.

# Parte 8 · Tu cuenta y tus datos personales

## 8.1 Salir de la organización por tu cuenta
- **Pasos:** en tus organizaciones, «Abandonar organización» → confirma con tu contraseña maestra.
- **El sistema confirma:** «Usted ha dejado la organización.»
- **Quién:** integrante.

## 8.2 Eliminar tu cuenta
- **Qué es / para qué:** borrar tu cuenta y todo lo que hay en tu caja fuerte personal.
- **Pasos:** «Configuración» → «Mi cuenta» → «Zona peligrosa» → «Eliminar cuenta» → lee «Proceder eliminará tu
  cuenta y todo el contenido asociado a ella.» → confirma con tu contraseña maestra.
- **El sistema confirma:** «Cuenta eliminada».
- **Quién:** cada persona, sobre su propia cuenta.
- **Lo que hay que saber:**
  - «Eliminar tu cuenta es permanente. No se puede deshacer.»
  - Si eres el único propietario de una organización, se elimina también la organización. Nombra antes a otro
    propietario.
  - Lo que pasaste a las colecciones de la empresa se queda en la empresa.
  - Las copias de respaldo que opera Hefesto pueden conservar tu cuenta cerrada hasta que esas copias caduquen
    **[según diseño, aún no construido: plazo de retención por definir]**.

## 8.3 Pedir acceso a tus datos o una copia (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027)

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.
- **Qué guarda Bóveda de ti:** tu correo y tu nombre, a qué organización y colecciones perteneces y con qué rol, los
  equipos desde los que entraste con fecha y dirección de conexión, y tu caja fuerte, que está cerrada con tu
  contraseña maestra.
- **Cómo lo haces tú misma:** tus datos de cuenta están en «Configuración» → «Mi cuenta»; el contenido de tu caja
  fuerte lo obtienes exportándolo (tarea 5.1). Puedes corregir tu nombre y tus elementos cuando quieras.
- **Lo que tu empresa y Hefesto no pueden hacer:** entregarte ni entregarle a nadie el contenido de tu caja fuerte.
  No pueden abrirla. Es una característica del servicio y se declara así.
- **A quién le pides lo demás:** a tu empresa, que es la responsable de tus datos en este servicio; Hefesto la
  asiste como encargado. El canal y los plazos **[por definir en el contrato de encargo]**.

## 8.4 Pedir el borrado de tus datos cuando no puedes entrar
- **Cuándo pasa:** olvidaste la contraseña maestra, o dejaste la empresa y ya no usas ese correo.
- **Pasos:** pídelo por escrito a tu empresa (al encargado o al dueño). La empresa lo solicita a Hefesto, que
  elimina la cuenta desde la operación del servicio y deja constancia.
- **Estado, dicho con honestidad:** el diseño prevé este borrado como una **tarea manual** del equipo de Hefesto.
  En la instalación actual el panel de administración general está deshabilitado a propósito, así que el
  procedimiento exacto **aún no está escrito ni probado** **[según diseño, aún no construido]**.
- **Quién:** cualquier persona titular de una cuenta; lo tramita el dueño o el encargado.

## 8.5 Dar de baja la Bóveda de la empresa **[según diseño, aún no construido]**
- **Qué es / para qué:** terminar el servicio y llevarse las claves.
- **Pasos (diseño):** antes de pedir la baja, exporta la caja fuerte de la organización (5.2) y pide a cada persona
  que exporte la suya (5.1). Luego solicita la baja en tu panel de Hefesto. Tras la baja hay un período para
  exportar y después los datos se eliminan, con aviso previo en cada etapa. Los plazos **[por definir]**.
- **Quién:** dueño.
- **Importante:** Hefesto no puede exportar las claves por ti. Si nadie exporta antes de la eliminación, no hay
  cómo recuperarlas.

# Parte 9 · Lo que el sistema hace solo

- **Cierra tu caja fuerte** en el equipo después de un rato sin uso; el tiempo se ajusta en «Tiempo de espera de la
  caja fuerte».
- **Ofrece guardar** cada clave nueva que escribes en un sitio y **ofrece actualizarla** cuando la cambias.
- **Mantiene tus equipos al día** al abrir la aplicación; con los avisos instantáneos apagados, puede requerir
  «Sincronizar ahora».
- **Vacía la papelera** pasado un tiempo **[sin verificar: plazo]**.
- **Guarda las contraseñas anteriores** de cada elemento en su historial.
- **Borra los envíos «Send»** al llegar su fecha de eliminación **[apagado en la instalación actual]**.
- **Respalda la Bóveda completa de la empresa** y **prueba que el respaldo se puede restaurar**
  **[según diseño, aún no construido]**. Hoy el kit trae las herramientas de respaldo y restauración, pero no hay
  respaldo programado, copia externa cifrada automática ni restauración ensayada sobre una instalación real.
- **Avisa en tu panel de Hefesto** de cada cambio de estado del servicio **[según diseño, aún no construido]**.

# Parte 10 · Qué pasa si…

| Situación | Qué pasa | Qué haces |
|---|---|---|
| Olvidé mi contraseña maestra y no preparé nada | **Tu caja fuerte personal se pierde. Nadie la recupera, tampoco Hefesto.** | Pide el borrado de la cuenta (8.4), crea una nueva y vuelve a cargar tus claves. Lo de las colecciones lo recuperas cuando el encargado te invite otra vez |
| Olvidé mi contraseña maestra y tenía contacto de emergencia | Tu contacto puede pedir el acceso (6.2) | **[apagado en la instalación actual]** |
| Perdí el teléfono del segundo factor | No puedes entrar con el código | Usa tu código de recuperación (2.2). Sin código, no entras |
| Me robaron el computador con la sesión abierta | Quien lo tenga podría ver tus claves si no estaba bloqueado | Desde otro equipo: «Desautorizar sesiones» (2.4), cambia la contraseña maestra y avisa al encargado |
| Escribí mal la contraseña maestra | «Contraseña maestra no válida» | Reintenta con calma; revisa mayúsculas y teclado |
| La extensión no rellena en un sitio | Puede no haber elemento para esa dirección o el sitio usa un formulario raro | Busca y copia (3.5). Si la página dice ser tu banco y la extensión no la reconoce, revisa la dirección |
| Acepté la invitación y no veo nada | Falta la confirmación del encargado | Avísale (7.4) |
| El encargado está de vacaciones y hay que dar de alta a alguien | Solo propietarios y administradores invitan y confirman | Por eso hay dos propietarios (7.1) |
| El único propietario olvidó su contraseña maestra | Nadie puede administrar la organización; quienes tenían acceso siguen viendo sus colecciones | Exporten lo que cada uno ve, y creen una organización nueva. Evítalo con dos propietarios |
| Se cae internet | La aplicación muestra lo último sincronizado, solo para leer | Espera la conexión para guardar cambios |
| La Bóveda no responde | No puedes entrar por la web; las aplicaciones muestran lo último sincronizado | Avisa a Hefesto por el canal de soporte **[por definir]**. No hay compromiso de disponibilidad publicado |
| Hefesto sufre una pérdida de datos | Se restaura el último respaldo **[según diseño, aún no construido]**; se pierde lo guardado después de ese respaldo | Mantén tu propia exportación de la organización (5.2) |
| Alguien se fue y no cambiamos las claves | Esa persona puede seguir entrando a los sitios con lo que anotó o recuerda | Cambia las claves ya (7.8, paso 2) |
| Un cliente pide que borren su clave | La clave es un elemento de una colección | Elimínala (3.7) y vacíala de la papelera. Puede persistir en respaldos hasta que caduquen |
| Mandé una exportación sin cifrar por correo | Todas esas claves quedaron expuestas | Trátalo como una filtración: cambia todas las claves del archivo |

---

# Matriz de cobertura por rol

| Área | Integrante | Encargado | Dueño |
|---|---|---|---|
| Contratar, plan y baja del servicio | sin acceso | ve | gestiona |
| Su cuenta, contraseña maestra y segundo factor | gestiona | gestiona | gestiona |
| Su caja fuerte personal | gestiona | gestiona (la suya) | gestiona (la suya) |
| Caja fuerte personal de otra persona | sin acceso | sin acceso | sin acceso |
| Colecciones asignadas | usa según permiso | gestiona | gestiona |
| Crear colecciones y permisos | sin acceso | gestiona | gestiona |
| Invitar, confirmar, suspender y sacar personas | sin acceso | gestiona | gestiona |
| Políticas de la organización | sin acceso | gestiona si es propietario | gestiona |
| Exportar su caja fuerte | gestiona | gestiona | gestiona |
| Exportar la de la organización | sin acceso (salvo «Gestionar colección») | gestiona | gestiona |
| Eliminar su propia cuenta | gestiona | gestiona | gestiona |
| Pedir a Hefesto el borrado de una cuenta ajena | la suya, vía la empresa | tramita | tramita |

Hefesto no aparece como columna porque **no ve el contenido de ninguna caja fuerte**: opera el servidor, lo
actualiza y lo respalda.

---

# Manuales por rol

## Manual del integrante del equipo (Camila)

**Quién eres y qué vas a lograr.** Trabajas con claves de la empresa y de sus clientes. Con Bóveda vas a recordar
una sola contraseña y a dejar de pedir, anotar y copiar claves.
**Tu parte del recorrido:** recibes la invitación, creas tu contraseña maestra, instalas la extensión y trabajas
con las colecciones que te asignaron.

**Tu primer día**
1. Recibe la invitación → 1.2
2. Crea tu cuenta y tu contraseña maestra; anótala en papel y guárdala en tu casa → 1.3
3. Activa el segundo factor y guarda el código de recuperación → 2.1 y 2.2
4. Instala la extensión y la aplicación, indicando la dirección de la Bóveda de tu empresa → 1.5
5. Avísale al encargado para que te confirme → 4.1

**Cada día**
1. Entra o desbloquea → 1.6
2. Rellena claves en los sitios → 3.3
3. Guarda las claves nuevas, y las de trabajo pásalas a la colección que corresponde → 3.1, 3.2 y 4.2
4. Crea contraseñas con el generador → 3.4
5. Bloquea al alejarte → 1.6

**De vez en cuando**
- Corregir o eliminar una clave → 3.6 y 3.7
- Mandar un dato a alguien de fuera → 4.3 **[apagado en la instalación actual]**
- Exportar tu caja fuerte → 5.1

**Si algo sale mal** → Parte 10. Recuerda: **si olvidas tu contraseña maestra, nadie puede recuperar tu caja
fuerte, tampoco Hefesto.**

**Cuando te vas de la empresa**
- Las claves de las colecciones se quedan en la empresa.
- Tu caja fuerte personal es tuya: expórtala (5.1) o elimina tu cuenta (8.2).
- Si ya no puedes entrar, pide el borrado → 8.4.

## Manual del encargado (Rodrigo)

**Quién eres y qué vas a lograr.** Ordenas las claves de la empresa y decides quién ve qué. Tu meta: que cada
persona tenga justo lo que necesita y que una salida no sea un problema.
**Tu parte del recorrido:** creas las colecciones, invitas, confirmas y, cuando alguien se va, cortas el acceso y
cambias las claves.

**Al partir (una vez)**
1. Tu propia cuenta, contraseña maestra y segundo factor → 1.3, 2.1, 2.2
2. Con el dueño, crear la organización y quedar ambos como propietarios → 7.1
3. Crear las colecciones → 7.2
4. Cargar las claves existentes: importar o a mano → 5.3 y 3.2
5. Exigir segundo factor, avisando antes → 7.6

**Cuando entra alguien**
1. Invitar → 7.3
2. Confirmar → 7.4
3. Asignar colecciones con el permiso mínimo → 7.5

**Cada semana**
1. Revisar «Miembros»: nadie invitado sin confirmar, nadie que ya no trabaje ahí.
2. Revisar que las claves nuevas de trabajo estén en colecciones y no en cajas fuertes personales.

**Cuando sale alguien**
1. Suspender o sacar el mismo día → 7.7 u 7.8
2. Cambiar las claves que conocía → 7.8, paso 2
3. Tramitar el borrado de su cuenta si lo pide → 8.4

**Lo que no puedes hacer:** ver la caja fuerte personal de nadie, ni recuperar la contraseña maestra de otra
persona (salvo la recuperación de cuenta de 6.3, si la empresa la activó antes y la persona se inscribió; hoy sin
probar).

## Manual del dueño de la pyme (Marcela)

**Quién eres y qué vas a lograr.** Respondes por las claves de tu empresa y de tus clientes. Tu meta: que la
empresa no dependa de la memoria de nadie, tampoco de la tuya.
**Tu parte del recorrido:** contratas, nombras al encargado, te aseguras de que haya dos propietarios y guardas la
exportación de la organización.

**Al contratar**
1. Activar el servicio y aceptar el contrato de encargo → 1.1 **[según diseño, aún no construido]**
2. Crear tu cuenta con una contraseña maestra que **no vas a olvidar**; anótala y guárdala bajo llave → 1.3
3. Segundo factor y código de recuperación → 2.1 y 2.2
4. Crear la organización y sumar al encargado como segundo propietario → 7.1
5. Decidir por escrito tres cosas: quién es el segundo propietario, si se activa la recuperación de cuenta (6.3) y
   quién cambia las claves cuando alguien se va.

**Cada mes**
1. Exportar la caja fuerte de la organización en formato cifrado «Protegida con contraseña» y guardar el archivo y
   su contraseña en lugares distintos → 5.2
2. Revisar con el encargado la lista de «Miembros».

**Cuando algo cambia**
- Sale un trabajador: confirma que se cambiaron las claves → 7.8
- Un trabajador pide sus datos o su borrado: tú respondes; Hefesto te asiste → 8.3 y 8.4
- Quieres terminar el servicio: exporta primero → 8.5

**Lo que tienes que saber antes de firmar**
- Si tú olvidas tu contraseña maestra, **Hefesto no puede devolvértela**. Por eso el segundo propietario y la
  exportación mensual.
- Hefesto no puede leer las claves de tu empresa. Tampoco puede exportarlas por ti.
- La empresa no puede ver las cajas fuertes personales de sus trabajadores.
- El respaldo con restauración probada es un requisito de diseño que aún no está construido. Hasta que lo esté, tu
  exportación mensual es tu resguardo.

---

# Cómo usar esto

## Para los MANUALES
- Uno por rol, en el orden de la sección «Manuales por rol»: cada uno parte por lo que esa persona hace primero.
- Cada manual abre con «quién eres y qué vas a lograr» más su parte del recorrido del caso.
- El aviso sobre la contraseña maestra va en la primera página de los tres, con el mismo texto.
- Antes de publicar: recorrer cada tarea en una instalación de prueba, reemplazar cada **[sin verificar]** por el
  texto real y quitar o confirmar cada **[apagado en la instalación actual]**.
- En cada manual, el pie de página: «Bóveda funciona con Vaultwarden, software libre bajo AGPL-3.0
  (<https://github.com/dani-garcia/vaultwarden>). Hefesto no está afiliado a Vaultwarden ni a Bitwarden.»

## Para los GUIONES
- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con la cuenta ficticia de ese personaje.
- En pantalla nunca aparece una contraseña real ni legible: campos con puntos y datos ficticios.

## Fuentes consultadas (1 de diciembre de 2026)
- Kit de Hefesto `hefesto-boveda-vaultwarden-sqlite`: README, `docs/` y `compose.yaml` (funciones encendidas y
  apagadas, respaldo, política de datos).
- Especificación del servicio: `2026-11-30-servicios-gestionados-design.md`, secciones 4.2, 6.2, 6.3, 7.3 a 7.5 y 8.
- Vaultwarden: README del proyecto y wiki («Disable registration of new users», «Enabling SSO support using
  OpenId Connect», «FAQs»).
- Ayuda oficial de las aplicaciones compatibles: exportar datos, acceso de emergencia, retirar miembros,
  recuperación de cuenta y creación de envíos.
- Catálogo público de textos en español de las aplicaciones compatibles (página web y extensión, rama principal).
