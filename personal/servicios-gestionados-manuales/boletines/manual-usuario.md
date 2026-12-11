# Boletines — Catálogo funcional y manual de usuario

> **Boletines** es el servicio de Hefesto para que una pyme envíe correos informativos a personas que pidieron
> recibirlos: formulario de suscripción, listas, campañas, plantillas y estadísticas.
> Tiene dos caras: las **páginas públicas** (suscribirse, confirmar, darse de baja, archivo) y el **panel** donde la
> pyme trabaja.
> Funciona con listmonk, software libre bajo AGPL-3.0. Código fuente: <https://github.com/knadh/listmonk>.
> Hefesto no está afiliado a listmonk.

## Nota inicial: cómo leer este documento

- **Nada de esto se probó en vivo.** El servicio aún no está disponible y no había una instalación donde entrar.
  Los nombres de pantallas, botones y mensajes salen del archivo de idioma español de listmonk 6.2.0
  (`i18n/es.json`) y de la documentación oficial (listmonk.app/docs). Se citan tal cual, incluso con sus erratas.
- Lo que no se pudo confirmar en esas dos fuentes lleva la marca **[sin verificar]**.
- Lo que depende de Hefesto y todavía no existe lleva la marca **[según diseño, aún no construido]**: alta en un
  clic, ingreso con la cuenta Hefesto, respaldos, topes de envío y suspensión por rebotes.
- Los datos de ejemplo son ficticios (correos `@ejemplo.cl`).
- Precio del servicio: **[precio por definir]**.
- Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**.

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es la **Tostaduría Los Aromos**, una tienda ficticia de café de especialidad.

- **Rosa Cárcamo** — suscriptora · foto: `demo/assets/rosa.png` · clienta de la tostaduría; quiere saber cuándo
  llega café nuevo y poder salirse cuando quiera. Correo: `rosa.carcamo@ejemplo.cl`.
- **Ignacio Valdés** — redacta y envía las campañas · foto: `demo/assets/ignacio.png` · atiende el local y lleva
  las comunicaciones; quiere mandar el boletín del mes sin equivocarse de lista.
- **Marcela Fuentes** — administradora de la pyme · foto: `demo/assets/marcela.png` · dueña de la tostaduría;
  decide quién entra, cuida la lista y responde cuando alguien pide sus datos.
- **Tomás Rivas** — operación de Hefesto · foto: `demo/assets/tomas.png` · mantiene el servicio funcionando:
  ajustes de envío, rebotes, respaldos. No redacta ni envía por la pyme.

> Prompt de cada retrato (se generan aparte, una sola vez por personaje): rostro ficticio, expresión amable, fondo
> neutro, foto tipo carnet. Rosa: mujer de unos 60 años. Ignacio: hombre de unos 28. Marcela: mujer de unos 45.
> Tomás: hombre de unos 35. Nunca una persona real.

# El recorrido de un caso (de punta a punta)

**Rosa** compra café en Los Aromos y ve en la página de la tienda un formulario para recibir novedades. Escribe su
correo y pulsa «Suscribirse». Le llega un correo que le pide confirmar; pulsa «Confirmar la suscripción». Desde
ese momento, y no antes, está en la lista.

**Ignacio** prepara el boletín de diciembre: elige la lista «Novedades», escribe el asunto, arma el contenido
sobre la plantilla de la tostaduría y se manda una prueba a sí mismo. Cuando queda bien, lo deja agendado para el
jueves en la mañana.

El jueves el boletín sale solo. Rosa lo abre y pulsa el enlace del café nuevo. **Ignacio** mira en el panel
cuántas personas lo vieron y cuántas pulsaron el enlace. Dos direcciones rebotaron: quedan anotadas en «Rebotes».

En marzo Rosa quiere saber qué datos guarda la tostaduría sobre ella. Le escribe a **Marcela**, que busca su
ficha, pulsa «Descargar datos» y le entrega el archivo. Más tarde Rosa pide que la borren: Marcela elimina su
ficha. **Tomás**, de Hefesto, no intervino en nada de esto: su trabajo fue que el envío, los rebotes y los
respaldos estuvieran funcionando por detrás.

**Traspasos:** lo que Rosa hace en la página pública (suscribirse, confirmar, darse de baja) aparece en el panel
como estado de su suscripción. Lo que Ignacio envía produce las cifras que Marcela revisa. Lo que Marcela no puede
cambiar (ajustes de envío y de privacidad) lo cambia Tomás a pedido de ella.

---

# Parte 1 · Lo público: lo que hace quien recibe el boletín

## 1.1 Suscribirse desde el formulario

- **Qué es / para qué:** la puerta de entrada. Una persona deja su correo para recibir el boletín.
- **Pasos:**
  1. Abrir la página de suscripción de la pyme (o el formulario que la pyme puso en su sitio web).
  2. Escribir el correo electrónico. El campo «Nombre (opcional)» se puede dejar vacío.
  3. Marcar las listas que interesan, si hay más de una.
  4. Pulsar «Suscribirse».
- **El sistema confirma:** «Se le ha enviado un correo electrónico para confirmar su(s) suscripcion(es)».
- **Quién:** cualquier persona (Rosa).
- **Si algo falla:** «Correo electrónico inválido» · «No se seleccionaron listas válidas a las cuales suscribirse» ·
  «No hay listas disponibles para suscribirse» · «CAPTCHA inválido.» (si la verificación antirrobots está activa).

## 1.2 Confirmar la suscripción (doble confirmación)

- **Qué es / para qué:** la prueba de que la persona realmente quiso suscribirse. Sin este paso no recibe campañas.
  Es la base del consentimiento: queda registrado que ella misma lo confirmó desde su correo.
- **Pasos:**
  1. Abrir el correo de confirmación. Dice «Hola», «Su correo electrónico ha sido agregado a las siguientes
     listas:» y «Para confirmar su suscripción debe hacer clic en el siguiente botón.»
  2. Pulsar el botón «Confirmar la suscripción».
  3. Si se abre una página que lista las suscripciones («Ud. ha sido agregado a las siguientes listas:»), pulsar
     «Confirmar suscripción». Que esa página aparezca o se confirme directo depende de un ajuste que fija Hefesto.
- **El sistema confirma:** página «Confirmada» con el texto «Suscripción satisfactoria.»
- **Quién:** la persona suscrita (Rosa).
- **Si algo falla:** «No hay suscripciones para confirmar.» · «Enlace inválido».
- Asunto exacto del correo de confirmación: «Confirmar suscripción» **[sin verificar: el archivo de idioma trae
  también «Confirme su Suscripción a {nombre de la lista}»; no se pudo comprobar cuál llega]**.

## 1.3 Leer el boletín y verlo en el navegador

- **Qué es / para qué:** el correo que la pyme envía. Al pie trae la salida.
- **Pasos:**
  1. Abrir el correo.
  2. Si no se ve bien, pulsar «Ver en el navegador» (aparece si la plantilla lo incluye).
  3. Al pie: «¿No quiere seguir recibiendo estos correos electrónicos?» y el enlace «Darse de baja».
- **El sistema confirma:** el mensaje se abre en una página web.
- **Quién:** la persona suscrita.
- **Si algo falla:** «El mensaje de correo electrónico no fue encontrado».

## 1.4 Darse de baja

- **Qué es / para qué:** dejar de recibir el boletín, sin pedirle permiso a nadie y sin iniciar sesión.
- **Pasos:**
  1. Pulsar «Darse de baja» al pie de cualquier boletín.
  2. Se abre la página «Darse de baja» con la pregunta «¿Desea darse de baja de esta lista de correo?».
  3. Opcional: marcar «Además, darse de baja de cualquer correo electrónico futuro.» (texto tal cual aparece). Con
     esa casilla la dirección queda bloqueada para todas las listas.
  4. Pulsar «Darse de baja».
- **El sistema confirma:** «Ud. se ha dado de baja de correctamente» (texto tal cual). Si eligió la baja total, su
  estado pasa a «Dado de baja para siempre (bloqueada).»
- **Quién:** la persona suscrita.
- **Además:** muchos programas de correo muestran su propio botón para darse de baja con un clic; funciona si el
  ajuste «Incluir el encabezado para `darse de baja` de la lista» está activo (lo fija Hefesto).

## 1.5 Gestionar las preferencias

- **Qué es / para qué:** cambiar el nombre o elegir en qué listas seguir, sin salirse de todo.
- **Pasos:**
  1. Entrar por el enlace de baja o de preferencias del boletín.
  2. En «Gestionar las preferencias», corregir el nombre y desmarcar las listas que ya no interesan («Desmarcar
     las listas para Darse de baja.»).
  3. Guardar.
- **El sistema confirma:** «Sus preferencias se han guardado.»
- **Quién:** la persona suscrita. Requiere el ajuste «Permitir cambios en las preferencias» (lo fija Hefesto).

## 1.6 Pedir una copia de sus datos (por cuenta propia)

- **Qué es / para qué:** la persona recibe por correo todo lo que el servicio guarda de ella.
- **Pasos:**
  1. En la misma página de baja, ir a la sección «Privacidad y datos personales».
  2. Elegir «Exportar sus datos» («Se le enviará una copia de sus datos por correo electrónico.»).
  3. Confirmar.
- **El sistema confirma:** «Datos enviados por correo electrónico»: «Sus datos han sido enviados en un archivo
  adjunto a su correo electrónico.» Llega un correo titulado «Sus datos» con un archivo adjunto.
- **Quién:** la persona suscrita. Requiere el ajuste «Permitir exportar» (lo fija Hefesto). Si está apagado, la
  página responde «Esta función no está disponible» y el camino es pedírselo a la pyme (tarea 4.8).

## 1.7 Borrar sus datos (por cuenta propia)

- **Qué es / para qué:** la persona se elimina a sí misma, con todas sus suscripciones.
- **Pasos:**
  1. En «Privacidad y datos personales», elegir «Borrar sus datos» («Borrar todas sus suscripciones y datos
     relacionados de la base de datos de forma permanente.»).
  2. Responder la pregunta «¿Está seguro que quiere eliminar todos sus datos de suscripción permanentemente?».
- **El sistema confirma:** «Datos eliminados»: «Su suscripción y todos sus datos asociados han sido eliminados.»
- **Quién:** la persona suscrita. Requiere el ajuste «Permitir limpieza de datos» (lo fija Hefesto). Si está
  apagado, el camino es pedírselo a la pyme (tarea 4.9).
- **Qué queda:** los totales de vistas y clics de las campañas se conservan, ya sin relación con la persona.

## 1.8 Leer el archivo público de boletines

- **Qué es / para qué:** una página con los boletines ya enviados que la pyme decidió publicar, para quien quiera
  leerlos sin suscribirse.
- **Pasos:**
  1. Abrir la página «Archivo de la lista de correo» de la pyme.
  2. Elegir un boletín de la lista.
- **El sistema confirma:** se abre el boletín. Si no hay ninguno: «No hay mensajes archivados todavía.»
- **Quién:** cualquier persona. Solo aparecen las campañas que la pyme marcó para el archivo (tarea 6.8) y solo si
  el archivo público está habilitado en los ajustes.
- Dirección exacta de la página del archivo: **[sin verificar]**. La documentación confirma que existe además una
  versión para lectores de noticias (RSS) y un archivo por cada lista pública.

---

# Parte 2 · Entrar al panel

## 2.1 Ingresar

- **Qué es / para qué:** la entrada de quienes trabajan en la pyme.
- **Pasos (diseño de Hefesto):** abrir Boletines desde el panel de cliente de Hefesto y pulsar «Iniciar sesión con
  Hefesto» **[según diseño, aún no construido; el texto del botón sigue el formato «Iniciar sesión con {nombre}»
  del producto, el nombre final está sin verificar]**.
- **Pasos (lo que el producto trae hoy):** escribir «Nombre de usuario» y «Contraseña», y pulsar «Ingresar».
- **El sistema confirma:** se abre el «Tablero».
- **Quién:** Ignacio, Marcela.
- **Si algo falla:** «Inicio de sesión o contraseña no válidos».
- **Importante:** el producto advierte que al activar el ingreso con una cuenta externa se desactiva el ingreso con
  contraseña. Con el diseño de Hefesto, entonces, se entra solo con la cuenta Hefesto.

## 2.2 Recuperar la contraseña

- **Qué es / para qué:** volver a entrar si se olvidó la clave (solo aplica al ingreso con contraseña).
- **Pasos:** pulsar «¿Olvidaste la contraseña?», escribir el correo y seguir el enlace que llega.
- **El sistema confirma:** «Si la cuenta está activa, recibirás un correo de restablecimiento de contraseña.» El
  correo se titula «Restablecer tu contraseña» y avisa: «Este enlace expirará en 30 minutos.»
- **Quién:** Ignacio, Marcela.
- **Si algo falla:** «Enlace de restablecimiento inválido o expirado» · «Las contraseñas no coinciden».

## 2.3 Activar el segundo paso de seguridad

- **Qué es / para qué:** pedir, además de la clave, un código del teléfono.
- **Pasos:** abrir «Perfil», buscar «Autenticación de dos factores», escanear el código con una aplicación de
  autenticación e ingresar el «Código TOTP» de 6 dígitos.
- **El sistema confirma:** «La autenticación de dos factores está activa».
- **Quién:** Ignacio, Marcela. Con el ingreso por cuenta Hefesto, el segundo paso lo pide la cuenta Hefesto
  **[según diseño, aún no construido]**.

---

# Parte 3 · Listas y formularios

## 3.1 Crear una lista

- **Qué es / para qué:** una lista es un grupo de personas que reciben lo mismo («Novedades», «Clientes
  mayoristas»).
- **Pasos:**
  1. Menú «Listas» → «Todas las listas» → «Nueva lista».
  2. Escribir «Nombre» y «Descripción».
  3. En «Tipo», elegir «Pública» (aparece en el formulario de suscripción) o «Privada» (solo se llena desde el
     panel).
  4. En «Confirmar la inclusión (opt-in)», elegir **«Confirmación doble»**. Es la regla del servicio: solo se
     envía a quien confirmó.
  5. «Guardar».
- **El sistema confirma:** «"Novedades" creado».
- **Quién:** Marcela (y quien tenga permiso para administrar listas).
- **Para saber:** el producto también ofrece «Confirmación simple». Las reglas de uso de Boletines no la admiten
  para listas a las que se envía (ver «Reglas de uso»).

## 3.2 Obtener el formulario de suscripción

- **Qué es / para qué:** conseguir la página o el trozo de código que se pone en el sitio de la pyme.
- **Pasos:**
  1. Menú «Listas» → «Formularios».
  2. En «Listas públicas», marcar las listas que ofrecerá el formulario («Seleccione las listas para agregar al
     formulario.»).
  3. Para usar la página lista para compartir: copiar el enlace de «Página pública de suscripción».
  4. Para incrustarlo en el sitio propio: copiar el contenido de «Formulario HTML» y entregarlo a quien mantiene
     el sitio.
- **El sistema confirma:** «Copiado».
- **Quién:** Marcela, Ignacio.
- **Si algo falla:** «No hay listas públicas para generar formularios» (falta crear una lista pública).

## 3.3 Archivar o eliminar una lista

- **Qué es / para qué:** ordenar listas viejas.
- **Pasos:** en «Todas las listas», editar la lista y marcar «Archivado», o pulsar «Eliminar».
- **El sistema confirma:** al eliminar pregunta «¿Está seguro? Esto no elimina suscriptores» y luego «"…"
  eliminado». Una lista archivada deja de verse en listas, campañas y formularios, y se puede recuperar.
- **Quién:** Marcela.

---

# Parte 4 · Suscriptores

## 4.1 Agregar una persona a mano

- **Qué es / para qué:** anotar a alguien que lo pidió en el local.
- **Pasos:**
  1. Menú «Suscriptores» → «Todos los suscriptores» → «Nuevo».
  2. Escribir «Correo electrónico» y «Nombre», y elegir las listas.
  3. Dejar **sin marcar** «Pre-confirmar suscripción», para que la persona reciba el correo y confirme ella misma.
  4. «Guardar».
- **El sistema confirma:** «"rosa.carcamo@ejemplo.cl" creado» **[sin verificar: no se confirmó si el aviso muestra
  el correo o el nombre]**. La suscripción queda «Sin confirmar» hasta que la persona confirme.
- **Quién:** Ignacio, Marcela.
- **Si algo falla:** «El correo electrónico ya existe.» · «Correo electrónico inválido» · «El dominio del correo
  electrónico está en la lista de bloqueos.»

## 4.2 Importar suscriptores desde un archivo

- **Qué es / para qué:** traer de una vez una lista que la pyme ya tenía (y para la cual tiene consentimiento).
- **Pasos:**
  1. Menú «Suscriptores» → «Importar».
  2. En «Modo», elegir «Suscribir» (o «Lista de bloqueados» para cargar direcciones a las que nunca se debe
     escribir).
  3. Elegir las «Listas a suscribir».
  4. Revisar «Delimitador CSV» (por defecto, la coma).
  5. Arrastrar el archivo a «Archivo CSV o ZIP».
  6. Pulsar «Cargar».
- **El sistema confirma:** «Importación iniciada», luego el avance «{n} de {total} registros» y al terminar
  «Finalizado». Si hay correos de aviso configurados, llega uno titulado «Actualización importada» con archivo,
  registros y estado.
- **Quién:** Marcela (requiere permiso de importación).
- **Formato del archivo:** un suscriptor por fila, con correo, nombre y, si se quiere, datos adicionales. La
  pantalla muestra un «Ejemplo de CSV en crudo»; los nombres exactos de las columnas están **[sin verificar]**:
  copiarlos del ejemplo de la pantalla.
- **Cuidado con dos casillas:**
  - «Sobrescribir información de usuario»: reemplaza nombre y datos de quienes ya existen.
  - «Sobrescribir estado de suscripción»: el sistema advierte «Sobrescribirá las direcciones de correo electrónico
    que están canceladas. ¿Desea continuar?». **Dejarla sin marcar**: marcarla vuelve a suscribir a quien se dio
    de baja.
- **Si algo falla:** «Se está ejecutándo una importación. Espere a que termine o deténgala antes de intentar una
  nueva.» · «Archivo inválido: …» · «El delimitador debe ser un carácter único.» Para cortar: «Detener
  importación».
- **Consentimiento:** importar no reemplaza el consentimiento. En una lista de «Confirmación doble», los importados
  quedan «Sin confirmar» y no reciben campañas hasta confirmar; para pedírselos, ver 4.6.

## 4.3 Buscar y filtrar

- **Qué es / para qué:** encontrar a una persona o a un grupo.
- **Pasos:** en «Todos los suscriptores», escribir en «Correo electrónico o nombre», o filtrar por lista y estado.
  El modo «Avanzado» permite condiciones sobre los datos adicionales; es una función para personas con
  conocimientos técnicos y requiere un permiso aparte.
- **El sistema confirma:** la tabla muestra los resultados. Sin resultados: «Vacío».
- **Quién:** Ignacio, Marcela.

## 4.4 Corregir una ficha, cambiar sus listas o marcarla de baja

- **Qué es / para qué:** mantener los datos al día y respetar lo que la persona pidió por otro canal.
- **Pasos (una persona):** abrir la ficha, corregir nombre o correo y «Guardar». En la ficha se ve además la
  «Actividad» y sus listas con el estado de cada una.
- **Pasos (varias):** marcar las filas («{n} suscripciones seleccionados»), pulsar «Administrar listas» y elegir
  agregar, quitar o «Marcar como dado de baja».
- **El sistema confirma:** «"…" actualizado» · «Cambio de lista aplicado.»
- **Quién:** Ignacio, Marcela.
- **Para saber:** «Listas desde donde las suscripciones se han dado de baja no pueden ser eliminadas.» La baja
  queda registrada a propósito, para no volver a escribirle.

## 4.5 Bloquear una dirección

- **Qué es / para qué:** asegurar que una dirección no reciba nunca más ningún correo.
- **Pasos:** seleccionar la fila y elegir la acción de bloqueo; responder «¿Bloquear {n} suscripcion(es)?».
- **El sistema confirma:** el estado pasa a «Bloqueada». «Las suscripciones en la lista de bloqueos (blocklisted)
  nunca recibirán correos.»
- **Quién:** Marcela.

## 4.6 Pedir la confirmación a quienes no han confirmado

- **Qué es / para qué:** invitar a confirmar a las personas que quedaron «Sin confirmar».
- **Pasos (una persona):** en su ficha, usar «Enviar confirmación de suscripción voluntaria».
- **Pasos (toda la lista):** en «Todas las listas», usar «Enviar campaña de confirmación» en la lista de
  confirmación doble; se crea una campaña «Confirmar la inclusion en {lista}» lista para revisar y enviar.
- **El sistema confirma:** «Se envió la confirmación de suscripción voluntaria».
- **Quién:** Ignacio, Marcela.

## 4.7 Exportar el listado de suscriptores

- **Qué es / para qué:** descargar la lista completa o un grupo filtrado, para respaldo propio o para llevarla a
  otro sistema.
- **Pasos:** en «Todos los suscriptores», filtrar si hace falta, pulsar «Exportar» y responder «¿Exportar {n}
  suscripcion(es)?».
- **El sistema confirma:** se descarga un archivo de planilla (CSV) **[sin verificar: el contenido exacto de las
  columnas]**.
- **Quién:** Marcela.
- **Cuidado:** ese archivo contiene datos personales. Guardarlo en un lugar seguro y borrarlo cuando ya no sirva.

## 4.8 Entregar a una persona la copia de sus datos (acceso)

- **Qué es / para qué:** responder cuando alguien pide «qué datos tienen de mí». Es el derecho de acceso de la
  Ley 19.628 (y Ley 21.719, que entra en vigencia el 15 de octubre de 2027), atendido con lo que el producto permite de verdad.
- **Pasos:**
  1. Comprobar que quien pide es el dueño del correo (por ejemplo, respondiéndole a esa misma dirección).
  2. Buscar a la persona en «Todos los suscriptores» y abrir su ficha.
  3. Pulsar «Descargar datos».
  4. Entregarle el archivo por un medio seguro.
- **El sistema confirma:** se descarga un archivo con sus datos: perfil, suscripciones y actividad **[sin
  verificar: el detalle exacto del contenido]**. Es el mismo tipo de archivo que recibe la persona cuando lo pide
  ella misma (1.6): formato JSON, «puede ser visto en un editor de textos».
- **Quién:** Marcela (la pyme es la responsable de los datos; Hefesto la asiste como encargado).

## 4.9 Eliminar a una persona (borrado)

- **Qué es / para qué:** responder cuando alguien pide que borren sus datos.
- **Pasos:**
  1. Comprobar la identidad, igual que en 4.8.
  2. Buscar a la persona, seleccionarla y pulsar «Eliminar».
  3. Responder «¿Eliminar 1 suscripcion(es)?».
- **El sistema confirma:** «1 suscripcion(es) borrada(s)».
- **Quién:** Marcela.
- **Elegir bien entre borrar y bloquear:**
  - **Eliminar** quita la ficha por completo. El sistema ya no recuerda esa dirección: si aparece en una
    importación futura, entraría de nuevo.
  - **Bloquear** (4.5) conserva solo lo necesario para no volver a escribirle nunca.
  - Si la persona pide borrado, se elimina y se le explica esa diferencia. Conviene además revisar que no esté en
    los archivos que la pyme usa para importar.
- **Las copias de respaldo:** el borrado en el panel no alcanza a las copias de respaldo ya hechas; esas se
  eliminan cuando caducan **[según diseño, aún no construido]**.

---

# Parte 5 · Plantillas e imágenes

## 5.1 Crear o editar una plantilla

- **Qué es / para qué:** el diseño fijo del boletín (encabezado con la marca, pie con la baja). El contenido de
  cada campaña va en el medio.
- **Pasos:**
  1. Menú «Campañas» → «Plantillas» → «Nueva plantilla».
  2. Elegir el tipo: «Campaña / Visual» (se arma arrastrando bloques) o «Campaña / HTML» (para quien diseña en
     código). «Transaccional» es para avisos individuales y no se usa en este servicio.
  3. Poner nombre, armar el diseño y revisar con «Vista previa».
  4. «Guardar».
- **El sistema confirma:** «"Boletín Los Aromos" creado».
- **Quién:** Marcela o Ignacio (requiere permiso sobre plantillas).
- **Si algo falla:** «El marcador {…} debe aparecer exactamente una vez en la plantilla.» (la plantilla tiene que
  indicar una sola vez dónde va el contenido) · «Error compilando plantilla: …».
- **Para saber:** el kit de Hefesto incluye una plantilla de boletín base que se carga a mano al preparar el
  servicio.

## 5.2 Elegir la plantilla predeterminada

- **Qué es / para qué:** que las campañas nuevas partan con el diseño de la pyme.
- **Pasos:** en «Plantillas», usar «Establecer como plantilla predeterminada» en la fila elegida.
- **El sistema confirma:** la fila queda marcada «predeterminada».
- **Si algo falla:** «No se puede borrar la plantilla predeterminada» (primero hay que elegir otra).

## 5.3 Subir imágenes

- **Qué es / para qué:** guardar el logo y las fotos que se usan en los boletines.
- **Pasos:** menú «Campañas» → «Multimedia» → arrastrar a «Seleccione o arrastre una o más imágenes aquí» →
  «Cargar».
- **El sistema confirma:** la imagen aparece en la galería.
- **Quién:** Ignacio.
- **Si algo falla:** «Tipo de archivo no soportado (…)».

---

# Parte 6 · Campañas

Una campaña pasa por estos estados: **Borrador → Agendada → En progreso → Finalizada**. En el camino puede quedar
**Pausada** o **Cancelada**.

## 6.1 Crear una campaña

- **Pasos:**
  1. Menú «Campañas» → «Crear nueva».
  2. Completar «Nombre» (interno), «Asunto» (lo que lee la persona) y «Dirección de remitente».
  3. En «Listas a las que enviar», elegir una o más listas.
  4. Elegir la «Plantilla» y, si se quiere, «Etiquetas» para ordenar.
  5. Pulsar «Continuar».
- **El sistema confirma:** «"Boletín de diciembre" creado» y se abre la pestaña «Contenido».
- **Quién:** Ignacio.
- **Si algo falla:** «Correo de remitente inválido.» · «Longitud de asunto inválida» · «No hay suscriptores en la
  lista seleccionada para poder crear la campaña».

## 6.2 Redactar el contenido

- **Pasos:**
  1. En «Contenido», elegir el «Formato»: «Texto con formato» (como un procesador de texto), «Visual» (bloques),
     «Markdown», «HTML de origen» o «Texto plano».
  2. Escribir. Insertar imágenes desde la galería.
  3. Opcional: «Agregar mensaje en texto plano alternativo» y «Añadir archivos adjuntos».
  4. Revisar con «Vista previa» y «Guardar».
- **El sistema confirma:** «"Boletín de diciembre" actualizado».
- **Cuidado:** al cambiar de formato avisa «Este contenido podría perder el formato. ¿Continuar?»; al traer una
  plantilla visual, «Esto sobrescribirá todo el contenido. ¿Continuar?».

## 6.3 Enviarse una prueba

- **Qué es / para qué:** ver el boletín en un correo real antes de mandarlo a todos.
- **Pasos:** en «Enviar mensaje de prueba», escribir la dirección, presionar `Enter` y enviar.
- **El sistema confirma:** «Mensaje de prueba enviado».
- **Regla del producto:** «Las direcciones deben corresponder a suscriptores existentes.» Quien prueba tiene que
  estar anotado como suscriptor. Si no: «No hay ningún suscriptor para la prueba.»
- **Quién:** Ignacio.

## 6.4 Iniciar el envío ahora

- **Pasos:** pulsar «Iniciar campaña» y confirmar («¿Está seguro/a?»).
- **El sistema confirma:** «"Boletín de diciembre" iniciada». La campaña queda «En progreso» y muestra su
  «Progreso»; al terminar pasa a «Finalizada».
- **Quién:** Ignacio (enviar es un permiso aparte de redactar: se puede dejar que alguien redacte sin poder
  enviar).
- **Sin vuelta atrás:** «No es posible actualizar una campaña iniciada o finalizada.» Un correo enviado no se
  puede retirar.

## 6.5 Agendar el envío

- **Pasos:** activar «Enviar más tarde», elegir «Fecha y hora» y pulsar «Agendar campaña». Responder «Esta campaña
  iniciará automáticamente en la fecha y hora establecida. ¿Agendar ahora?».
- **El sistema confirma:** el estado pasa a «Agendada».
- **Para arrepentirse:** «Cancelar programación» la devuelve a «Borrador».
- **Si algo falla:** «La hora agendada debe ser en el futuro.» · «Una campaña necesita una fecha pra ser
  agendada.» (texto tal cual).

## 6.6 Pausar o cancelar un envío en curso

- **Pasos:** en «Todas las campañas», usar «Pausa» o «Cancelar» en la campaña «En progreso».
- **El sistema confirma:** «"Boletín de diciembre" está Pausada» (o «Cancelada»).
- **Para saber:** lo que ya salió, salió. Una campaña pausada se puede retomar; una cancelada no.
- **Si algo falla:** «Solo campañas activas pueden ser pausadas.» · «Solo campañas activas pueden ser canceladas.»

## 6.7 Clonar una campaña

- **Qué es / para qué:** partir del boletín anterior para armar el siguiente.
- **Pasos:** en la fila, «Clonar»; cambiar nombre y asunto.
- **El sistema confirma:** se crea «Copia de Boletín de diciembre» como «Borrador».

## 6.8 Publicar una campaña en el archivo público

- **Pasos:** en la campaña, pestaña «Archivo», activar «Hacer el archivo público». Completar «Slug de URL» (el
  nombre corto de la página, por ejemplo `boletin-diciembre`). Si el boletín saluda por el nombre, llenar
  «Metadata de la campaña» con un nombre genérico para que la versión pública no muestre el de nadie.
- **El sistema confirma:** «"…" actualizado». La campaña aparece en el archivo (1.8).
- **Requisito:** el archivo público tiene que estar habilitado en los ajustes generales (lo fija Hefesto).
- **Quién:** Ignacio.

---

# Parte 7 · Cifras y rebotes

## 7.1 Mirar el tablero

- **Qué es / para qué:** el resumen al entrar: listas, suscriptores, campañas y «Mensajes enviados», más los
  gráficos «Vista de campaña» y «Enlaces cliqueados». También cuenta los «Huérfanos» (personas sin ninguna lista).
- **Quién:** Ignacio, Marcela.

## 7.2 Ver los resultados de una campaña

- **Pasos:** en «Todas las campañas» cada fila muestra «Enviado», «Vistas», «Clics» y «Rebotes». Para comparar,
  menú «Campañas» → «Analítica»: elegir campañas y fechas «Desde» / «Hasta»; la pestaña «Enlaces» muestra cuáles
  enlaces se pulsaron.
- **El sistema confirma:** gráficos y conteos. Si las fechas están mal: «La fecha `desde` o `hasta` no es válida.»
- **Leer las cifras con cuidado:**
  - Las «Vistas» son aproximadas: muchos programas de correo bloquean o abren las imágenes por su cuenta.
  - Si el seguimiento por persona está apagado, el sistema avisa: «Los conteos no son únicos ya que el seguimiento
    de suscriptores individuales está desactivado.»
  - Si el seguimiento está apagado del todo: «El seguimiento de correo electrónico está desactivado globalmente.
    No se están registrando nuevas vistas ni clics.»
- **Privacidad:** registrar quién abrió y quién pulsó es un dato personal más. La pyme decide si lo necesita; el
  ajuste lo fija Hefesto a pedido.

## 7.3 Revisar los rebotes

- **Qué es / para qué:** un rebote es un correo que no se pudo entregar. Revisarlos mantiene la lista sana.
- **Pasos:** menú «Suscriptores» → «Rebotes» («Ver rebotes»). Cada fila muestra la dirección, la campaña, la
  «Fuente» y el tipo: «Duros» (la dirección no existe), «Blandos» (problema pasajero, como casilla llena) o
  «Queja» (la persona marcó el correo como no deseado).
- **El sistema confirma:** la tabla de rebotes. Se pueden borrar los registros ya revisados.
- **Quién:** Ignacio, Marcela.
- **Lo que pasa solo:** según el ajuste, tras cierta cantidad de rebotes la dirección se bloquea sin que nadie
  intervenga. Ese ajuste lo fija Hefesto.
- **Dependencia real:** los rebotes solo llegan al panel si el servicio de envío los informa. El proveedor de envío
  aún no está elegido, así que esta parte está **[según diseño, aún no construido]**.

---

# Parte 8 · Administración de la pyme

## 8.1 Decidir quién de la pyme entra a Boletines

- **Qué es / para qué:** dar o quitar acceso a las personas del equipo.
- **Pasos:** desde el panel de cliente de Hefesto, la dueña de la cuenta elige qué miembros usan Boletines
  **[según diseño, aún no construido]**.
- **Dentro del producto:** existen cuentas («Usuarios»), «Roles del usuario» (qué puede hacer: ver, redactar,
  enviar, importar) y «Roles de lista» (qué listas puede ver o administrar). En el diseño de Hefesto esa pantalla
  la opera Hefesto, y la pyme recibe el rol más alto que no incluye los ajustes generales.
- **Quién:** Marcela.

## 8.2 Pedir un cambio de ajuste

- **Qué es / para qué:** la pyme no entra a «Configuraciones»; pide los cambios a Hefesto.
- **Qué se puede pedir:** nombre y logo de las páginas públicas, remitente por defecto, correos que reciben los
  avisos, activar o apagar el archivo público, la página pública de suscripción, que las personas puedan exportar o
  borrar sus datos por su cuenta, el seguimiento de vistas y clics, y la verificación antirrobots del formulario.
- **Pasos:** escribir a soporte de Hefesto desde el panel de cliente **[según diseño, aún no construido]**.
- **Quién:** Marcela → Tomás.

## 8.3 Limpiar la lista

- **Qué es / para qué:** quitar lo que sobra: personas sin ninguna lista («Huérfanos = suscriptores sin listas») y
  «Suscripciones opt-in no confirmadas» más antiguas que cierta cantidad de días.
- **Pasos:** la pantalla «Mantenimiento» pertenece a los ajustes, así que en el diseño de Hefesto la ejecuta
  operación a pedido de la pyme. Lo que Marcela sí puede hacer sola: filtrar por estado en «Todos los
  suscriptores» y eliminar.
- **Quién:** Marcela → Tomás.

---

# Parte 9 · Lo que el servicio hace solo

- **Pide la confirmación.** Cada alta en una lista de confirmación doble dispara el correo «Confirmar la
  suscripción».
- **No le escribe a quien no confirmó.** «En las listas con la opción de confirmación doble, las campañas son
  enviadas solo a suscriptores ya confirmados.»
- **Respeta las bajas y los bloqueos.** Quien se dio de baja de una lista no recibe sus campañas; una dirección
  bloqueada no recibe nada.
- **Envía a la hora agendada.**
- **Se detiene si algo anda mal.** Si el envío acumula demasiados errores, la campaña se pausa sola para que
  alguien la revise.
- **Avisa a la pyme.** A los correos de aviso configurados les llega «Actualización de campaña» (cuando una
  campaña termina o se detiene, con la razón) y «Actualización importada».
- **Bloquea direcciones que rebotan,** según el ajuste de rebotes.
- **Topes de envío por plan y suspensión por tasa de rebote** **[según diseño, aún no construido]**: los aplica
  Hefesto fuera del panel, en el camino de salida del correo. Ver «Reglas de uso».
- **Respaldo diario cifrado con prueba de restauración** **[según diseño, aún no construido]**.

# Qué archivos y correos genera

| Qué | Quién lo recibe | Qué contiene |
|---|---|---|
| Correo «Confirmar la suscripción» | La persona que se anota | Las listas a las que fue agregada y el botón para confirmar |
| El boletín (campaña) | Suscriptores confirmados | Contenido, enlace «Ver en el navegador» y «Darse de baja» |
| Correo «Sus datos» | La persona que lo pide | «Una copia de todos sus datos recopilados está adjunta en un archivo de formato JSON.» |
| Archivo de «Descargar datos» | Quien lo descarga en el panel | Los datos de una persona, para entregárselos |
| Archivo de «Exportar» | Quien lo descarga en el panel | El listado de suscriptores filtrado, en planilla (CSV) |
| Correo «Actualización de campaña» | Correos de aviso de la pyme | Campaña, estado, enviados y razón |
| Correo «Actualización importada» | Correos de aviso de la pyme | Archivo, registros y estado |
| Correo «Restablecer tu contraseña» | Quien olvidó su clave | Enlace que vence en 30 minutos |
| Archivo público y su versión RSS | Cualquier persona | Las campañas que la pyme publicó |

# Reglas de uso (antiabuso)

1. **Solo listas con consentimiento.** Nada de listas compradas, arrendadas ni sacadas de internet.
2. **Confirmación doble siempre** en las listas a las que se envía. No usar «Pre-confirmar suscripción» ni la
   importación para saltársela.
3. **La baja se respeta siempre.** No volver a suscribir a quien se salió.
4. **Tope de envíos según el plan** **[según diseño, aún no construido]**.
5. **Suspensión por rebotes.** Si una proporción alta de los correos rebota, Hefesto suspende los envíos de esa
   cuenta hasta revisar la lista **[según diseño, aún no construido; el umbral está por definir]**. La razón: un
   solo remitente descuidado perjudica la entrega de todos.
6. **Remitente con dominio propio verificado** **[según diseño, aún no construido]**.

# Datos personales (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027): quién hace qué

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y en este servicio ya estamos preparados para ella.

- **La pyme es la responsable** de los datos de sus suscriptores. **Hefesto es el encargado**: los trata solo para
  operar el servicio.
- **Qué se guarda de cada persona:** correo, nombre (opcional), datos adicionales que la pyme decida, sus listas
  con el estado y las fechas, y —si el seguimiento está activo— qué campañas vio y qué enlaces pulsó. Recomendación:
  pedir solo el correo, y el nombre si de verdad se usa.
- **Con qué permiso:** el consentimiento de la persona, respaldado por la doble confirmación (1.2).
- **Cómo se retira:** con la baja (1.4), en cualquier momento.
- **Cómo pide una persona sus datos:** por su cuenta (1.6) si la pyme lo dejó habilitado, o escribiéndole a la
  pyme, que usa «Descargar datos» (4.8).
- **Cómo pide que la borren:** por su cuenta (1.7) si está habilitado, o escribiéndole a la pyme, que la elimina
  (4.9).
- **Corregir un dato:** la persona cambia su nombre en preferencias (1.5) o la pyme corrige la ficha (4.4).
- Este manual no entrega plazos ni asesoría legal: describe lo que el producto permite.

# Casos «qué pasa si…»

| Qué pasa si… | Respuesta |
|---|---|
| …alguien se suscribe y nunca confirma | Queda «Sin confirmar» y no recibe campañas. Se le puede reenviar la confirmación (4.6) o limpiar más adelante (8.3). |
| …alguien se suscribe dos veces | No se duplica: el correo es único («El correo electrónico ya existe.» al agregarlo a mano). |
| …importo un archivo que trae a alguien que se dio de baja | Sigue de baja, salvo que se marque «Sobrescribir estado de suscripción». No marcarla. |
| …importo a alguien bloqueado | Sigue bloqueado: no recibe correos. |
| …borro una lista | «Esto no elimina suscriptores»: las personas quedan, sin esa lista. |
| …me equivoqué en un boletín ya iniciado | Se puede pausar o cancelar lo que falta; lo enviado no se retira. Corregir en una campaña nueva. |
| …quiero cambiar una campaña agendada | «Cancelar programación», editar y agendar de nuevo. |
| …la prueba no llega | La dirección de prueba debe ser un suscriptor existente. Revisar también la carpeta de no deseados. |
| …una campaña se pausó sola | El envío acumuló errores. Avisar a Hefesto antes de retomarla. |
| …muchos correos rebotan | Revisar «Rebotes», limpiar la lista. Sobre el umbral, Hefesto suspende los envíos [según diseño, aún no construido]. |
| …una persona dice que nunca se suscribió | Revisar en su ficha el estado y la fecha de la suscripción; darla de baja o bloquearla, y responderle. |
| …una persona pide sus datos y la opción pública está apagada | La pyme usa «Descargar datos» (4.8). |
| …elimino a alguien y después vuelve a aparecer | Estaba en un archivo que se importó de nuevo. Para que no vuelva, bloquear en vez de eliminar, o limpiar el archivo de origen. |
| …no encuentro «Configuraciones» | Es correcto: esos ajustes los opera Hefesto (8.2). El producto responde «Permiso denegado: …» si se intenta. |
| …la pyme deja el servicio | Puede llevarse su listado con «Exportar» (4.7). La exportación completa y el retiro de la instancia son [según diseño, aún no construido]. |

# Matriz de cobertura por rol

| Área | Suscriptor (Rosa) | Redacta y envía (Ignacio) | Administradora (Marcela) | Operación Hefesto (Tomás) |
|---|---|---|---|---|
| Páginas públicas (suscribirse, confirmar, baja, datos) | usa | — | — | — |
| Archivo público | lee | publica campañas | publica campañas | habilita |
| Listas y formularios | — | ve | gestiona | — |
| Suscriptores (alta, edición) | — | gestiona | gestiona | — |
| Importar y exportar | — | sin acceso (sugerido) | gestiona | — |
| Acceso y borrado de datos de una persona | lo pide | deriva | resuelve | asiste |
| Plantillas e imágenes | — | gestiona | gestiona | — |
| Campañas (redactar) | — | gestiona | gestiona | — |
| Campañas (enviar, agendar, pausar) | — | gestiona | gestiona | — |
| Cifras y rebotes | — | ve | ve | ve |
| Personas con acceso | — | sin acceso | decide (desde Hefesto) | ejecuta |
| Configuraciones, mantenimiento, envío | — | sin acceso | sin acceso (pide) | gestiona |

El reparto exacto entre Ignacio y Marcela lo define la pyme con los roles del producto; la columna de Ignacio es
una sugerencia.

---

# Manuales por rol

## Manual de Rosa (quien recibe el boletín)

**Quién eres y qué vas a lograr:** quieres recibir las novedades de una tienda y mantener el control de tu correo.

1. **Te suscribes** en el formulario (1.1).
2. **Confirmas** desde el correo que te llega (1.2). Si no confirmas, no recibes nada.
3. **Lees el boletín**; si se ve mal, «Ver en el navegador» (1.3).
4. **Cambias tus preferencias** si quieres menos correos (1.5).
5. **Te das de baja** cuando quieras, desde el pie de cualquier boletín (1.4).
6. **Pides tus datos o que los borren** desde «Privacidad y datos personales» (1.6, 1.7), o escribiéndole a la
   tienda.
7. **Lees boletines antiguos** en el archivo público, si la tienda lo tiene (1.8).

## Manual de Ignacio (quien redacta y envía)

**Quién eres y qué vas a lograr:** preparas el boletín y lo mandas a la lista correcta, sin sorpresas.

*Tu día:*
1. **Entras** al panel (2.1) y miras el tablero (7.1).
2. **Anotas** a quienes pidieron suscribirse en el local (4.1). Ellos confirman desde su correo.
3. **Subes las fotos** del mes (5.3).
4. **Creas la campaña** —o clonas la anterior— (6.1, 6.7) y **redactas** (6.2).
5. **Te mandas una prueba** y la lees en el teléfono y en el computador (6.3).
6. **Inicias o agendas** el envío (6.4, 6.5).
7. **Publicas** la campaña en el archivo, si corresponde (6.8).
8. Al día siguiente, **miras los resultados** (7.2) y **los rebotes** (7.3).
9. Si alguien te pide sus datos o que lo borren, **se lo pasas a Marcela**.

*Lo que conviene recordar:* una campaña iniciada no se edita; la prueba solo llega a suscriptores existentes; nunca
marques «Pre-confirmar suscripción» para ahorrarle el paso a alguien.

## Manual de Marcela (administradora de la pyme)

**Quién eres y qué vas a lograr:** respondes por la lista: que esté bien armada, que solo tenga personas que
aceptaron y que se atienda a quien pregunta por sus datos.

*Al comenzar (una vez):*
1. **Activas Boletines** desde el panel de Hefesto **[según diseño, aún no construido]**. Precio: **[precio por
   definir]**.
2. **Eliges quién del equipo entra** (8.1).
3. **Creas las listas** con confirmación doble (3.1) y **obtienes el formulario** para el sitio (3.2).
4. **Importas** la lista que ya tenías, solo si esas personas aceptaron recibir correos (4.2), y **les pides
   confirmar** (4.6).
5. **Defines la plantilla** de la tienda (5.1, 5.2).
6. **Pides a Hefesto** los ajustes de inicio: logo, remitente, correos de aviso, privacidad (8.2).

*Cada semana:*
7. **Revisas rebotes** y limpias (7.3, 4.5).
8. **Miras las cifras** (7.2).

*Cuando ocurra:*
9. **Entregas a una persona la copia de sus datos** (4.8) o **la eliminas** (4.9).
10. **Exportas el listado** como copia propia (4.7).
11. **Pides limpieza** de no confirmados antiguos (8.3).

---

# Cómo usar esto

## Para los manuales

- Uno por persona, ordenado como su día real (los tres de arriba). Cada uno abre con «quién eres y qué vas a
  lograr».
- La guía de Rosa es además el texto de ayuda que la pyme puede poner junto a su formulario.
- Antes de publicar cualquier manual: instalar el servicio de prueba, recorrer cada tarea y reemplazar las marcas
  [sin verificar] por el texto real de la pantalla.

## Para los guiones

- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol y solo con datos ficticios.
