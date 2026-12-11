# Documentos — Catálogo funcional y manual de usuario

> **Este servicio no puede anunciarse hasta contar con permiso escrito del titular de la marca; este material es
> interno.**
>
> **Documentos** es el servicio de Hefesto para que el equipo de una pyme guarde sus archivos en un solo lugar:
> carpetas compartidas, copia sincronizada en el computador y en el teléfono, y enlaces para entregar archivos a
> personas de afuera.
> Tiene tres caras: la **página pública** que ve quien recibe un enlace, el **sitio web** donde trabaja el equipo y
> las **aplicaciones de sincronización** del computador y del teléfono.
> El software con que funciona, su licencia y el enlace al código fuente están en la sección final «Avisos».

## Nota inicial: cómo leer este documento

- **Nada de esto se probó en vivo.** El servicio aún no está disponible y el kit de instalación nunca se levantó
  (su propio README lo dice: «paquete de despliegue preparado, no instancia instalada»). Los nombres de pantallas,
  botones y mensajes salen de los archivos oficiales de idioma español del software (rama de la versión 35) y de su
  manual oficial de usuario y de administración. Se citan tal cual, incluso con sus erratas y con su mezcla de «tú»
  y «usted».
- Lo que no se pudo confirmar en esas fuentes lleva la marca **[sin verificar]**. Las aplicaciones de sincronización
  del computador y del teléfono son programas aparte cuyos textos no se revisaron: todo lo que se ve dentro de ellas
  está **[sin verificar]**.
- Lo que depende de Hefesto y todavía no existe lleva la marca **[según diseño, aún no construido]**: alta en un
  clic, ingreso con la cuenta Hefesto, respaldos y panel para pedir cambios.
- Solo se documenta lo que trae la instalación base del kit. **No incluye** edición de documentos de oficina en el
  navegador, carpetas de equipo sin dueño, búsqueda dentro del contenido de los archivos, antivirus ni lectura de
  texto en imágenes.
- Los datos de ejemplo son ficticios (correos `@ejemplo.cl`).
- Precio del servicio: **[precio por definir]**.
- Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**.

Ajustes que el kit deja fijados y que este manual da por ciertos (leídos en sus archivos de configuración, no
probados):

| Ajuste | Valor del kit |
|---|---|
| Idioma y región | Español, Chile |
| Espacio por persona | 10 GB por defecto |
| Enlaces públicos | Vencen a los 7 días, sin excepción |
| Contraseña en enlaces públicos | Obligatoria según el README del kit **[sin verificar: la clave de configuración que usa el kit para esto no figura en la configuración de referencia del software; hay que comprobarlo en la instalación de prueba]** |
| Subir archivos desde un enlace público | Desactivado: quien recibe un enlace solo puede ver y descargar |
| Tamaño máximo por archivo subido desde el navegador | 512 MB **[sin verificar: cómo se comporta con archivos más grandes]** |
| Papelera y versiones | Reglas por defecto del software (ver Parte 5) |

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es **Estudio Quillay Arquitectos**, una oficina ficticia de seis personas que diseña casas y
ampliaciones. Hasta ahora se mandaban los planos por correo.

- **Hernán Olivares** — cliente de la oficina, recibe enlaces · foto: `demo/assets/hernan.png` · está construyendo
  su casa; quiere ver los planos sin instalar nada ni crear una cuenta. Correo: `hernan.olivares@ejemplo.cl`.
- **Camila Rojas** — arquitecta, integrante del equipo · foto: `demo/assets/camila.png` · trabaja todos los días con
  planos y presupuestos; quiere tener siempre la última versión y no perder nada.
- **Javiera Muñoz** — dibujante, integrante del equipo · foto: `demo/assets/javiera.png` · sube láminas a las
  carpetas de proyecto. En marzo deja la oficina: con ella se explica qué pasa al eliminar una cuenta.
- **Patricio Soto** — socio y administrador de la pyme · foto: `demo/assets/patricio.png` · decide quién entra,
  cuánto espacio tiene cada uno y responde cuando alguien pregunta por sus datos.
- **Tomás Rivas** — operación de Hefesto · foto: `demo/assets/tomas.png` · mantiene el servicio funcionando:
  instalación, actualizaciones, ajustes generales, respaldos. No abre ni ordena los archivos de la oficina.

> Prompt de cada retrato (se generan aparte, una sola vez por personaje): rostro ficticio, expresión amable, fondo
> neutro, foto tipo carnet. Hernán: hombre de unos 55 años. Camila: mujer de unos 32. Javiera: mujer de unos 24.
> Patricio: hombre de unos 48. Tomás: hombre de unos 35. Nunca una persona real.

# El recorrido de un caso (de punta a punta)

**Hernán** recibe un mensaje de la oficina con un enlace y, por otro canal, una contraseña. Abre el enlace en su
teléfono, escribe la contraseña y ve la carpeta «Láminas para revisión» de su casa. Descarga el plano de la planta
baja. No creó ninguna cuenta.

Ese enlace lo preparó **Camila**. Ella trabaja en la carpeta «Casa Olivares», que **Patricio** compartió con el
grupo «Proyectos» para que toda la oficina vea lo mismo. Camila tiene esa carpeta también en su computador: guarda
el plano desde su programa de dibujo y, sin hacer nada más, la copia de la oficina se actualiza. **Javiera** sube
desde su puesto la lámina de elevaciones a la misma carpeta.

El jueves Camila guarda por error una versión equivocada del presupuesto. Abre el archivo en el sitio, va a
«Versiones» y pulsa «Restaurar versión» en la del día anterior. El viernes alguien borra una carpeta de fotos de
terreno; Camila la encuentra en «Archivos eliminados» y pulsa «Recuperar».

A los siete días el enlace de Hernán vence solo. Cuando hay láminas nuevas, Camila crea otro.

En marzo **Javiera** deja la oficina. Antes de eliminar su cuenta, Patricio le pide que traspase a Camila la carpeta
donde tenía sus dibujos en curso. Después la cuenta se elimina y con ella todo lo que quedaba dentro. **Tomás**, de
Hefesto, no abrió ningún archivo en todo este tiempo: su trabajo fue que el servicio, el espacio y los respaldos
estuvieran funcionando por detrás.

**Traspasos:** lo que Camila comparte por enlace es lo que Hernán ve en la página pública. Lo que Patricio comparte
con un grupo aparece solo en los archivos de cada integrante. Lo que cada persona guarda en su computador llega a
los demás por la sincronización. Lo que Patricio no puede cambiar (ajustes generales) lo cambia Tomás a pedido.

---

# Parte 1 · Lo público: quien recibe un enlace

## 1.1 Abrir un enlace protegido

- **Qué es / para qué:** la puerta de entrada para alguien de afuera. Con el enlace y la contraseña se llega al
  archivo o la carpeta, sin cuenta y sin instalar nada.
- **Pasos:**
  1. Abrir el enlace que envió la oficina.
  2. Aparece el aviso «Este recurso compartido está protegido por contraseña».
  3. Escribir la contraseña en el campo «Contraseña» y enviar **[sin verificar: el texto del botón]**.
- **El sistema confirma:** se abre la página con el archivo o la carpeta compartida. Arriba se lee «{nombre} ha
  compartido una carpeta con Ud.» si es una carpeta.
- **Quién:** cualquier persona con el enlace y la contraseña (Hernán).
- **Si algo falla:** «La contraseña está mal o ha caducado. Por favor, inténtalo de nuevo o solicita una nueva.»

## 1.2 Ver y descargar lo compartido

- **Qué es / para qué:** revisar los archivos y bajarlos al teléfono o al computador.
- **Pasos:**
  1. Pulsar un archivo para verlo en pantalla (imágenes, PDF y texto se muestran; otros formatos se descargan).
  2. Pulsar «Descargar» para bajar un archivo, o toda la carpeta de una vez.
- **El sistema confirma:** el archivo se descarga. Varios archivos juntos llegan en un solo archivo comprimido
  (ZIP).
- **Quién:** Hernán.
- **Para saber:**
  - El enlace es solo para ver y descargar. No se puede subir ni cambiar nada desde él: el kit lo deja desactivado.
  - Si quien compartió marcó «Ocultar descarga», los botones de descarga no aparecen.
  - Quien compartió puede ver que el archivo fue descargado («Descargado a través de enlace público»).
  - La página muestra un enlace que invita a crear una cuenta gratuita en el sitio del software y un botón para
    agregar lo compartido a una instalación propia de ese software. No son de Hefesto ni de la oficina, y no hacen
    falta para nada. Ver «Marca visible dentro del producto».

## 1.3 Recibir un archivo directamente en el correo

- **Qué es / para qué:** en vez de un enlace suelto, la oficina puede compartir escribiendo el correo de la persona.
  Le llegan dos correos: uno con el acceso y otro con la contraseña.
- **Pasos:**
  1. Abrir el correo cuyo asunto dice «{nombre} ha compartido {archivo} contigo» y pulsar «Abrir elemento
     compartido».
  2. Buscar el segundo correo, «Contraseña para acceder a {archivo}», que dice «Está protegido con la siguiente
     contraseña:».
  3. Escribir esa contraseña en la página.
- **El sistema confirma:** se abre el archivo, igual que en 1.1.
- **Quién:** Hernán.
- **Si algo falla:** si la contraseña venció, la página ofrece «Solicitar contraseña» («Escriba su dirección de
  correo electrónico para solicitar una contraseña temporal») y responde «Si la dirección de correo electrónico era
  correcta, recibirás un correo electrónico con la contraseña.»
- **Requisito:** el servicio tiene que poder enviar correo. El kit no lo deja configurado; lo hace Hefesto al
  preparar la instalación **[según diseño, aún no construido]**.

## 1.4 El enlace ya no funciona

- **Qué es / para qué:** saber qué pasó y qué hacer.
- **Pasos:** al abrir el enlace aparece «El recurso compartido no existe o ya no está disponible». Pedirle a la
  oficina un enlace nuevo.
- **El sistema confirma:** nada más; el enlace vencido no se reactiva solo.
- **Quién:** Hernán.
- **Por qué pasa:** todos los enlaces vencen a los 7 días; también dejan de funcionar si la oficina los quitó, si
  borró el archivo, o si la cuenta de quien compartió fue deshabilitada o eliminada.

---

# Parte 2 · Entrar

## 2.1 Ingresar al sitio

- **Qué es / para qué:** la entrada de quienes trabajan en la pyme.
- **Pasos (diseño de Hefesto):** abrir Documentos desde el panel de cliente de Hefesto y entrar con la cuenta
  Hefesto **[según diseño, aún no construido; el software necesita para esto una aplicación adicional de su tienda
  oficial que el kit hoy no instala]**.
- **Pasos (lo que el producto trae hoy):** escribir «Nombre de cuenta o correo electrónico» y «Contraseña», y pulsar
  «Iniciar sesión».
- **El sistema confirma:** se abre la pantalla de inicio o «Archivos» **[sin verificar: cuál de las dos]**.
- **Quién:** Camila, Javiera, Patricio.
- **Si algo falla:** «Nombre de usuario o contraseña incorrecto.» · «Esta cuenta está deshabilitada» · «Demasiados
  intentos de inicio de sesión fallidos desde tu ubicación. Inténtalo de nuevo en 30 segundos.»

## 2.2 Recuperar la contraseña

- **Qué es / para qué:** volver a entrar si se olvidó la clave (solo aplica al ingreso con contraseña).
- **Pasos:** pulsar «¿Contraseña olvidada?», escribir el nombre de cuenta o el correo, pulsar «Restablecer
  contraseña» y seguir el enlace que llega por correo.
- **El sistema confirma:** llega un correo «Restablecer contraseña» **[sin verificar: el aviso exacto en pantalla]**.
- **Quién:** cualquier integrante.
- **Si algo falla:** «No se puede restablecer la contraseña porque el token de autenticación ha caducado.» · «El
  restablecimiento de la contraseña está deshabilitado» (pedirla a quien administra, tarea 8.6).
- **Requisito:** igual que 1.3, depende de que el envío de correo esté configurado.

## 2.3 El primer ingreso y los ajustes personales

- **Qué es / para qué:** revisar los datos propios y dejar el sitio a gusto.
- **Pasos:**
  1. Al entrar por primera vez aparece una ventana de bienvenida. Cerrarla. Sus textos presentan el software
     original y sus otros productos, no el servicio de Hefesto (ver «Marca visible dentro del producto»).
  2. Pulsar la foto o inicial arriba a la derecha («Menú de configuraciones») y entrar a los ajustes
     **[sin verificar: el nombre exacto de la opción del menú]**.
  3. En «Información personal»: revisar «Nombre completo», correo, «Foto de perfil», «Idioma» y «Región».
  4. En «Seguridad»: «Cambiar contraseña» («Contraseña actual», «Nueva contraseña»).
- **El sistema confirma:** «La contraseña se ha cambiado exitosamente» · «El correo electrónico se ha cambiado
  exitosamente» · «El nombre mostrado se ha cambiado correctamente».
- **Quién:** cualquier integrante.

## 2.4 Activar el segundo paso de seguridad

- **Qué es / para qué:** pedir, además de la clave, un código del teléfono.
- **Pasos:** en los ajustes personales, «Seguridad» → «Autenticación de dos factores»; escanear el código con una
  aplicación de autenticación y escribir el código que entrega **[sin verificar: los textos de ese formulario]**.
- **El sistema confirma:** el segundo paso queda activo y se pide en el próximo ingreso («La seguridad mejorada está
  habilitada para su cuenta. Elija una segunda forma de autenticación:»).
- **Quién:** cualquier integrante.
- **Para saber:**
  - La documentación del kit dice que el segundo paso **no se declara activo ni probado** en esta entrega. Antes de
    recomendarlo hay que probarlo en la instalación de prueba, incluidos los códigos de respaldo.
  - Con el segundo paso activo, las aplicaciones de sincronización ya no aceptan la clave normal: se conectan con el
    ingreso por navegador (6.1) o con una contraseña de aplicación (6.3).
  - Con el ingreso por cuenta Hefesto, el segundo paso lo pediría la cuenta Hefesto **[según diseño, aún no
    construido]**.

---

# Parte 3 · Los archivos de cada día

## 3.1 Subir archivos y carpetas

- **Qué es / para qué:** llevar a Documentos lo que hoy está en el computador o llega por correo.
- **Pasos:**
  1. Entrar a «Archivos» y abrir la carpeta de destino.
  2. Arrastrar los archivos desde el computador y soltarlos sobre la lista («Arrastre y suelte archivos aquí para
     subirlos»), o pulsar el botón «+» de arriba y elegir subir archivos o subir una carpeta completa
     **[sin verificar: el texto del botón y de sus opciones]**.
- **El sistema confirma:** «Se subieron los archivos exitosamente».
- **Quién:** Camila, Javiera, Patricio.
- **Si algo falla:** «No se pudieron subir algunos archivos» · «No hay espacio libre suficiente» · «Ha usado su
  cuota de almacenamiento y ya no puede subir más archivos.» · «Subida demasido grande» (texto tal cual) · «Un
  archivo o carpeta con ese nombre ya existe en esta carpeta».
- **Para saber:** lo que se sube a una carpeta que otra persona compartió ocupa el espacio de la dueña de esa
  carpeta, no el propio **[sin verificar: el manual oficial lo dice de dos maneras distintas; comprobar en la
  instalación de prueba]**.

## 3.2 Crear carpetas y ordenar

- **Qué es / para qué:** armar la estructura de la oficina y mantenerla.
- **Pasos:**
  1. Crear: botón «+» → «Nueva carpeta» → escribir el «Nombre de la carpeta» → «Crear».
  2. Renombrar, mover o copiar: menú de tres puntos de la fila → «Renombrar» o «Mover o copiar»; elegir el destino
     y pulsar «Mover a {carpeta}» o «Copiar a {carpeta}».
  3. También se puede arrastrar un archivo y soltarlo sobre una carpeta.
- **El sistema confirma:** «Se ha creado la carpeta nueva "Casa Olivares"» · «Archivos movidos exitosamente» ·
  «Archivos copiados exitosamente».
- **Quién:** cualquier integrante.
- **Si algo falla:** «El nombre "…" ya está en uso en la carpeta "…". Por favor, escoja un nombre diferente.» ·
  «"…" no está permitido dentro del nombre de una carpeta.» · «La operación de mover o copiar falló».
- **Estructura sugerida por el kit** (se puede cambiar): `01 Administración` (contratos, proveedores, finanzas; solo
  responsables) · `02 Proyectos` (una carpeta por proyecto) · `03 Clientes` (entregables) · `04 Plantillas`
  (formatos aprobados, solo lectura para el equipo) · `05 Archivo` (proyectos cerrados).

## 3.3 Favoritos, recientes y etiquetas

- **Qué es / para qué:** llegar rápido a lo que más se usa.
- **Pasos:**
  1. Menú de tres puntos → «Añadir a favoritos». Aparece en «Favoritos», en la columna izquierda.
  2. «Reciente» muestra lo último que se modificó.
  3. «Etiquetas» permite ver los archivos por etiqueta **[sin verificar: cómo se asigna una etiqueta en esta
     versión]**.
- **El sistema confirma:** el archivo queda marcado con una estrella. Para deshacer: «Quitar de favoritos».
- **Quién:** cualquier integrante.

## 3.4 Ver un archivo sin descargarlo

- **Qué es / para qué:** revisar un plano en PDF o una foto de terreno desde el navegador.
- **Pasos:** pulsar el nombre del archivo.
- **El sistema confirma:** se abre la vista previa. Si el formato no se puede mostrar, el archivo se descarga.
- **Quién:** cualquier integrante.
- **Lo que NO incluye:** los documentos de texto, planillas y presentaciones de oficina **no se editan en el
  navegador**. Para trabajar en ellos se abren en el computador, desde la carpeta sincronizada (Parte 6), y al
  guardar se actualizan solos. Las notas de texto simple sí se pueden editar en el sitio **[sin verificar en la
  instalación del kit]**. Los archivos de dibujo técnico no tienen vista previa: se descargan.

## 3.5 Descargar uno o varios archivos

- **Pasos:** menú de tres puntos → «Descargar». Para varios: marcar las casillas de la izquierda (o «Seleccionar
  todo») y pulsar «Descargar» en la barra que aparece.
- **El sistema confirma:** un archivo solo se descarga tal cual; varios llegan en un archivo comprimido (ZIP).
- **Quién:** cualquier integrante.

## 3.6 Buscar

- **Qué es / para qué:** encontrar un archivo por su nombre.
- **Pasos:**
  1. Dentro de una carpeta: escribir en «Buscar aquí …» para filtrar lo que se ve.
  2. En todo el espacio: pulsar la lupa de arriba («Búsqueda unificada»), escribir, y afinar por fecha o por
     persona si hace falta («Buscar en un rango de fechas», «Buscar personas»).
  3. También se puede filtrar la lista por «Tipo» (Documentos, Hojas de cálculo, Presentaciones, PDFs, Carpetas,
     Imágenes, Vídeos) y por «Modificado».
- **El sistema confirma:** la lista de resultados. Sin resultados: «No se encontraron elementos.»
  **[sin verificar: que ese sea el texto en la búsqueda general]**.
- **Quién:** cualquier integrante. Cada persona encuentra solo lo propio y lo que le compartieron.
- **Límite:** busca por **nombre** de archivo, no por lo que está escrito dentro. Conviene poner nombres claros
  («Casa Olivares - planta baja - rev 3.pdf»).

## 3.7 Ver cuánto espacio queda

- **Pasos:** mirar el indicador al pie de la columna izquierda de «Archivos» («Información de almacenamiento»):
  muestra «{usado} usados de {cuota}».
- **El sistema confirma:** al acercarse al tope el indicador cambia; al llenarse avisa «Su almacenamiento está
  lleno, ¡Ya no se pueden subir ni sincronizarse más archivos!».
- **Quién:** cualquier integrante.
- **Qué cuenta y qué no:** cuentan los archivos propios. **No cuentan** los archivos que otros compartieron
  contigo, ni la papelera, ni las versiones anteriores (esas tienen su propio límite, ver Parte 5).

---

# Parte 4 · Compartir

## 4.1 Compartir con una persona del equipo

- **Qué es / para qué:** que otra persona de la oficina vea o edite un archivo o una carpeta, sin duplicarlo.
- **Pasos:**
  1. Menú de tres puntos → «Detalles» → pestaña «Compartir» (o el icono de compartir de la fila).
  2. En el campo de búsqueda («Nombre o correo …»), escribir el nombre de la persona y elegirla.
  3. Elegir el permiso: «Solo lectura», «Puede editar» o «Permisos personalizados» (lectura, crear, editar,
     eliminar, compartir).
  4. Opcional: «Fijar fecha de caducidad» y «Nota para el destinatario».
  5. Pulsar «Guardar recurso compartido».
- **El sistema confirma:** «Recurso compartido guardado». A la otra persona le aparece en sus archivos y en
  «Compartidos» → «Compartido conmigo», y recibe el aviso «{nombre} compartió {archivo} contigo».
- **Quién:** cualquier integrante, sobre lo que es suyo o sobre lo que le compartieron con permiso de compartir.
- **Si algo falla:** «No tiene suficientes permisos para compartir este archivo.» · «No puedes compartir "…" con más
  permisos de los que tienes.» · «No es posible compartir con una cuenta deshabilitada.»
- **Cuidado:** si la dueña le cambia el nombre a lo compartido, la otra persona lo sigue viendo con el nombre
  anterior. Es así a propósito, para no pisar archivos del otro lado.

## 4.2 Compartir con un grupo: la carpeta de equipo

- **Qué es / para qué:** una carpeta que ve toda la oficina, o todo un proyecto. En la instalación base se logra
  compartiendo una carpeta con un **grupo**.
- **Pasos:**
  1. Quien administra crea el grupo y pone a las personas dentro (tarea 8.2).
  2. Una persona —conviene que sea siempre la misma, por ejemplo Patricio— crea la carpeta «02 Proyectos».
  3. En «Compartir», escribe el nombre del grupo, lo elige (aparece marcado como «Grupo») y fija el permiso
     «Puede editar».
  4. «Guardar recurso compartido».
- **El sistema confirma:** «Recurso compartido guardado». A cada integrante le llega «{nombre} compartió {carpeta}
  con el grupo {grupo}» y la carpeta aparece en sus archivos.
- **Quién:** crea y comparte, Patricio; usan, todos los del grupo.
- **Lo que hay que saber antes de armarla así:**
  - **La carpeta tiene dueño.** Todo lo que el equipo guarda dentro ocupa el espacio de quien la creó. Hay que darle
    a esa cuenta una cuota acorde (8.3).
  - **Si se elimina la cuenta dueña, la carpeta desaparece para todos** (8.5). Antes hay que traspasarla (4.8).
  - Quien entra al grupo después ve la carpeta de inmediato; quien sale del grupo deja de verla.
  - El software tiene una aplicación aparte para carpetas de equipo sin dueño. **El kit no la instala** y este
    manual no la documenta.
  - El campo de compartir también ofrece «equipos». Crear un equipo requiere una pantalla que la instalación base
    no trae **[sin verificar]**; usar grupos.

## 4.3 Crear un enlace público para alguien de afuera

- **Qué es / para qué:** entregar un archivo o una carpeta a un cliente o proveedor que no tiene cuenta.
- **Pasos:**
  1. En «Compartir», sección «Recursos compartidos externos», pulsar «Crear un enlace público».
  2. El sitio pide los datos obligatorios («Por favor, escriba la información necesaria antes de crear el recurso
     compartido»):
     - «Protección con contraseña (impuesta)»: escribir una contraseña o usar «Generar una nueva contraseña».
     - «Activar la caducidad del enlace (obligatoria)»: la fecha propuesta es a 7 días; se puede acortar, no
       alargar.
  3. Pulsar «Crear un recurso compartido».
  4. Copiar el enlace y enviarlo. **La contraseña va por otro canal** (si el enlace va por correo, la contraseña por
     teléfono o mensaje).
- **El sistema confirma:** «Se creó el enlace del recurso compartido» y, al copiarlo, «Se copió el enlace público
  exitosamente».
- **Quién:** cualquier integrante (Camila).
- **Opciones del enlace** (en «Personalizar enlace» y «Ajustes avanzados»):
  - Permiso: queda en «Solo lectura». Las opciones «Permitir la subida y la edición» y «Entrega de archivos» no
    están disponibles porque el kit desactiva la subida pública («La subida pública está deshabilitado por el
    administrador»).
  - «Ocultar descarga»: quita los botones de descarga. Dificulta bajar el archivo; no lo impide.
  - «Nota para el destinatario»: un mensaje que la otra persona lee al abrir.
  - «Compartir etiqueta» (texto tal cual; es el nombre interno del enlace): sirve para distinguir «Enlace para
    Hernán» de «Enlace para el calculista».
  - «Añadir otro enlace»: varios enlaces sobre lo mismo, cada uno con su contraseña y su fecha.
  - «Generar código QR»: para abrirlo desde un teléfono.
- **Si algo falla:** «Error, por favor, introduce la contraseña y/o fecha de caducidad adecuada» · «El campo de
  contraseña no puede estar vacío».
- **Para saber:** el día antes de vencer llega el aviso «Su recurso compartido {nombre} caducará mañana». Un enlace
  vencido no se renueva: se crea otro.

## 4.4 Enviar un archivo al correo de alguien de afuera

- **Qué es / para qué:** lo mismo que 4.3, pero el sitio manda el correo con el acceso.
- **Pasos:** en «Compartir», escribir el correo de la persona (por ejemplo `hernan.olivares@ejemplo.cl`) en el campo
  de destinatarios externos («Escriba una dirección de correo electrónico»), elegirlo y guardar.
- **El sistema confirma:** «Recurso compartido guardado». En la actividad queda «Has compartido {archivo} con
  {correo} por correo» y «Se ha enviado a {correo} una contraseña para acceder a {archivo}».
- **Quién:** cualquier integrante.
- **Si algo falla:** «Dirección de correo electrónico inválida» · «Fallo al enviar compartido por correo
  electrónico».
- **Para saber:** la contraseña viaja por correo, al mismo buzón que el acceso. Es más cómodo y menos seguro que
  dictarla por teléfono. Requiere el envío de correo configurado (ver 1.3). Que el vencimiento de 7 días aplique
  también a estos envíos está **[sin verificar]**.

## 4.5 Ver todo lo que tengo compartido y quién más tiene acceso

- **Qué es / para qué:** revisar de un vistazo qué salió de la oficina y con quién.
- **Pasos:**
  1. En «Archivos», columna izquierda, abrir «Compartidos»: «Compartido conmigo», «Compartido con otros»,
     «Compartido por enlace», «Recursos compartidos eliminados» y «Recursos compartidos pendientes».
  2. En un archivo concreto, pestaña «Compartir» → «Otros con acceso»: muestra quién llega a ese archivo porque
     alguien compartió una carpeta de más arriba.
- **El sistema confirma:** las listas. Vacías: «Aún no hay nada compartido» · «No hay enlaces compartidos».
- **Quién:** cualquier integrante, sobre lo suyo. **Nadie ve en una sola pantalla todo lo que comparte toda la
  oficina**: ni siquiera quien administra (ver 8.7).

## 4.6 Cambiar o quitar un compartido

- **Pasos:** en la pestaña «Compartir», abrir el compartido («Abrir detalles de recurso compartido»), cambiar el
  permiso, la fecha o la contraseña y pulsar «Actualizar recurso compartido». Para quitarlo: «No compartir» o
  «Eliminar recurso compartido».
- **El sistema confirma:** «Permisos del recurso compartido guardados» · «Fecha de caducidad del recurso compartido
  guardada» · «Se ha guardado la contraseña del recurso compartido» · «El archivo "…" se dejó de compartir».
- **Quién:** quien lo compartió.
- **Para saber:** quitar el compartido corta el acceso desde ese momento. Lo que la otra persona ya descargó, lo
  conserva.

## 4.7 Salirse de algo que me compartieron

- **Pasos:** menú de tres puntos sobre lo compartido → «Abandonar este recurso compartido».
- **El sistema confirma:** desaparece de mis archivos y queda en «Recursos compartidos eliminados», desde donde se
  puede recuperar («Restaurar recurso compartido»).
- **Quién:** quien recibió el compartido.
- **Cuidado:** en una carpeta ajena, «Eliminar» sobre un archivo de adentro **lo borra para todos**, no solo para
  mí. Va a la papelera de la dueña.

## 4.8 Traspasar una carpeta a otra persona

- **Qué es / para qué:** cambiar al dueño de una carpeta, con todo lo que tiene compartido. Es el paso previo a
  eliminar una cuenta.
- **Pasos:**
  1. Ajustes personales → «Compartir» → «Transferir la propiedad de un archivo o carpeta».
  2. Pulsar «Elegir archivo o carpeta para transferir» y seleccionar.
  3. En «Nuevo propietario», escribir el nombre de quien la recibe.
  4. Pulsar «Transferir».
  5. La otra persona recibe el aviso «Ha llegado una transferencia de propiedad de {nombre}» y acepta.
- **El sistema confirma:** «Enviada la solicitud de transferencia de propiedad» y, al terminar, «Transferencia de
  propiedad realizada». La carpeta aparece en los archivos de quien la recibe dentro de una carpeta llamada «Se
  transfirió desde {nombre} en {fecha}».
- **Quién:** la dueña de la carpeta (Javiera → Camila). Solo ella puede iniciarlo; quien administra no puede hacerlo
  por ella desde el sitio.
- **Para saber:** el propio aviso advierte que «El proceso de transferencia tras aceptar podría tardar hasta 1
  hora.» Si la otra persona rechaza: «Se denegó la transferencia de propiedad».

---

# Parte 5 · Versiones y papelera

## 5.1 Volver a una versión anterior

- **Qué es / para qué:** cada vez que un archivo cambia, el servicio guarda cómo era antes.
- **Pasos:** menú de tres puntos → «Detalles» → pestaña «Versiones». Elegir la versión por su fecha y, en su menú,
  pulsar «Restaurar versión». También: «Descargar versión» y «Comparar con la versión actual».
- **El sistema confirma:** «Versión restaurada». La que estaba vigente pasa a ser una versión más; no se pierde.
- **Quién:** cualquier integrante con permiso de edición sobre el archivo.
- **Cuánto duran las versiones** (regla por defecto del software; el kit no la cambia):
  - En la primera hora se conserva hasta una versión por minuto.
  - En las primeras 24 horas, una por hora.
  - En los primeros 30 días, una por día.
  - Después de 30 días, una por semana.
  - Las versiones nunca ocupan más de la mitad del espacio libre de la persona. Si lo superan, se borran las más
    antiguas, sin aviso.
- **En palabras simples:** no hay un plazo fijo. Se puede volver al estado de ayer casi siempre; al de hace tres
  meses, solo si hay espacio y con saltos de una semana.

## 5.2 Guardar una versión con nombre

- **Qué es / para qué:** marcar una versión para que no se borre sola («Entregada a la municipalidad»).
- **Pasos:** en «Versiones», menú de la versión → «Nombrar esta versión» → escribir el «Nombre de versión» →
  «Guardar nombre de versión».
- **El sistema confirma:** la versión queda con su nombre. El propio sitio explica: «Las versiones nombradas son
  persistidas, y, son excluidas de las limpiezas automáticas cuando su cuota de almacenamiento está al límite.»
- **Quién:** cualquier integrante con permiso de edición.

## 5.3 Recuperar algo borrado

- **Qué es / para qué:** lo que se borra no desaparece de inmediato: va a la papelera.
- **Pasos:** «Archivos» → «Archivos eliminados». La lista muestra «Ubicación original», «Borrado por» y cuándo.
  Pulsar «Recuperar» en la fila.
- **El sistema confirma:** el archivo vuelve a su lugar, con sus versiones. Si la carpeta original ya no existe,
  queda en la carpeta principal.
- **Quién:** la dueña del archivo. Quien borró algo de una carpeta ajena normalmente también lo encuentra en su
  propia papelera, pero no está garantizado.
- **Si algo falla:** «No hay espacio libre suficiente para restaurar el archivo/carpeta».
- **Cuánto dura la papelera** (regla por defecto del software; el kit no la cambia):
  - Lo borrado se guarda **al menos 30 días**.
  - Pasados los 30 días **no se borra de inmediato**: se borra cuando hace falta el espacio, empezando por lo más
    antiguo.
  - La papelera puede ocupar hasta la mitad del espacio libre de la persona. Con el espacio casi lleno, la papelera
    es chica.
  - La papelera no descuenta de la cuota.

## 5.4 Borrar definitivamente

- **Pasos:** en «Archivos eliminados», menú de la fila → «Eliminar de forma permanente». Para todo: «Vaciar
  archivos eliminados» y aceptar «¿Estás seguro de que quieres eliminar permanentemente todos los archivos y
  carpetas de la papelera? Esta acción no se puede deshacer.»
- **El sistema confirma:** «Todos los archivos han sido eliminados de forma permanente».
- **Quién:** la dueña de los archivos.
- **Para saber:** esto borra del servicio. Las copias de respaldo ya hechas se eliminan cuando caducan
  **[según diseño, aún no construido]**.

---

# Parte 6 · Sincronizar con el computador y el teléfono

## 6.1 Conectar el computador

- **Qué es / para qué:** tener las carpetas de Documentos como una carpeta más del computador. Lo que se guarda ahí
  sube solo; lo que cambia otra persona baja solo.
- **Pasos:**
  1. Instalar la aplicación de sincronización que indica la sección Avisos (existe para Windows, macOS y Linux).
  2. Abrirla y escribir la dirección de Documentos que entregó Hefesto.
  3. Se abre el navegador con «Conectar a cuenta». Iniciar sesión si lo pide.
  4. Leer «Vas a conceder acceso a "{aplicación}" a tu cuenta de {servicio}.» y pulsar «Conceder acceso».
  5. Volver a la aplicación y elegir qué carpetas sincronizar y dónde guardarlas **[sin verificar: los textos y
     pasos dentro de la aplicación]**.
- **El sistema confirma:** en el navegador, «Cuenta conectada». En la aplicación, un icono indica que todo está al
  día **[sin verificar]**.
- **Quién:** cualquier integrante.
- **Para saber:**
  - Si dos personas cambian el mismo archivo al mismo tiempo, la aplicación guarda las dos copias y avisa de un
    conflicto **[sin verificar: cómo nombra la copia]**. No mezcla los cambios.
  - Lo que se borra en el computador se borra en Documentos (y va a la papelera, 5.3).
  - Los archivos de dibujo y de oficina se abren con el programa de siempre. Es la forma de trabajar en ellos, ya
    que el sitio no los edita.
  - La aplicación se llama como el software original, no «Documentos» ni «Hefesto». No se puede cambiar.

## 6.2 Conectar el teléfono

- **Qué es / para qué:** ver los archivos en terreno y subir fotos de la obra.
- **Pasos:**
  1. Instalar la aplicación para teléfono que indica la sección Avisos (Android o iPhone). Los ajustes personales
     del sitio traen los enlaces de descarga en «Móvil y escritorio».
  2. Escribir la dirección de Documentos, o usar «Mostrar código QR para apps móviles» desde los ajustes del sitio y
     escanearlo.
  3. Conceder el acceso igual que en 6.1.
- **El sistema confirma:** la aplicación muestra las carpetas **[sin verificar]**.
- **Quién:** cualquier integrante.
- **Límites:** el teléfono no baja todo: muestra la lista y descarga lo que se abre. El manual oficial advierte que
  en Android la sincronización en los dos sentidos no está completa. La subida automática de fotos existe en la
  aplicación **[sin verificar: cómo se activa]**.

## 6.3 Ver y desconectar mis dispositivos

- **Qué es / para qué:** saber dónde está abierta la cuenta y cortar lo que ya no se usa.
- **Pasos:** ajustes personales → «Seguridad» → «Dispositivos y sesiones» («Clientes web, móviles y de escritorio
  actualmente conectados a su cuenta.»). En el menú de cada fila, «Anular». Para cortar todo menos lo que se está
  usando: «Revocar todas las otras sesiones».
- **El sistema confirma:** el dispositivo desaparece de la lista. «La aplicación o el dispositivo perderá el acceso
  en la próxima sincronización. Esta acción no se podrá deshacer.»
- **Quién:** cualquier integrante.
- **Contraseña de aplicación:** al pie de la misma lista, escribir un «Nombre de la app» y pulsar «Crear nueva
  contraseña de app». Sirve para conectar un programa que no usa el ingreso por navegador. «Por razones de
  seguridad, esta contraseña se mostrará sólo una vez.»
- **Cuidado:** anular un dispositivo le quita el acceso, pero **no borra los archivos que ya bajó**. Para eso, 6.4.

## 6.4 Borrar a distancia un equipo perdido

- **Qué es / para qué:** si se pierde un notebook o un teléfono, pedirle que borre su copia de los archivos.
- **Pasos:** en «Dispositivos y sesiones», menú del dispositivo → «Borrar dispositivo» → «Confirmar borrado»
  («¿Estás seguro de querer borrar tus datos de este dispositivo?»).
- **El sistema confirma:** la fila queda «Marcado para borrado remoto». Cuando ocurre, queda registrado «El borrado
  remoto finalizó en {dispositivo}».
- **Quién:** la dueña de la cuenta. Quien administra puede hacerlo para todos los equipos de una persona: en
  «Cuentas», menú de la fila → «Desconectar todos los dispositivos y eliminar los datos locales».
- **Límite real:** el borrado ocurre la próxima vez que el equipo se conecta a Internet con la aplicación abierta.
  Si nunca se conecta, no se borra. Borra la copia sincronizada, no otros archivos del equipo.

---

# Parte 7 · Actividad y lo propio

## 7.1 Ver la actividad

- **Qué es / para qué:** una lista de lo que pasó con mis archivos: quién creó, cambió, borró, compartió o
  descargó.
- **Pasos:**
  1. Abrir «Actividad» en el menú de arriba.
  2. Filtrar: «Todas las actividades», «Por ti», «Por otros», «Favoritos», «Archivos compartidos»; por fecha («Hoy»,
     «Últimos 7 días», «Últimos 30 días», «Rango personalizado») y «Buscar por nombre de archivo».
  3. Para un solo archivo: «Detalles» → pestaña «Actividad».
- **El sistema confirma:** líneas como «Camila ha creado {archivo}», «Javiera movió {archivo} a {carpeta}», «Ha
  compartido {archivo} con el grupo Proyectos», «{archivo} descargado vía enlace público».
- **Quién:** cada persona ve **su** actividad y la de lo que le compartieron. No hay una vista de toda la oficina.
- **Sin verificar:** cuánto tiempo se conserva la actividad antes de borrarse sola **[sin verificar]**.

## 7.2 Recibir avisos por correo

- **Pasos:** ajustes personales → «Notificaciones» → «Elija para qué actividades deseas recibir un correo
  electrónico o una notificación push.» Elegir la frecuencia en «Enviar correos de actividad»: «Lo antes posible»,
  «Cada hora», «Diariamente» o «Semanalmente». Opcional: «Enviar resumen de la actividad diaria por la mañana».
- **El sistema confirma:** «Tus ajustes han sido actualizados.»
- **Quién:** cualquier integrante.
- **Si algo falla:** «Debes configurar tu dirección de correo electrónico antes de poder recibir notificaciones.»

## 7.3 Descargar todo lo propio

- **Qué es / para qué:** llevarse una copia completa de los archivos propios.
- **Pasos (desde el sitio):** «Archivos» → «Archivos personales» o «Todos los archivos» → «Seleccionar todo» →
  «Descargar». Llega un archivo comprimido (ZIP).
- **Pasos (desde el computador):** con la aplicación de sincronización conectada y todas las carpetas marcadas, la
  copia completa ya está en el computador; basta copiarla a otro lugar.
- **El sistema confirma:** la descarga.
- **Quién:** cualquier integrante.
- **Lo que NO trae esa copia:** las versiones anteriores, la papelera, la lista de con quién se compartió cada cosa
  y la actividad. Son solo los archivos.
- **Límite del producto:** la instalación base **no tiene un botón «exportar mi cuenta»**. La aplicación del
  software que agrega esa exportación no viene incluida y el kit no la instala. Para carpetas muy grandes, el ZIP
  desde el navegador puede fallar **[sin verificar: el tope]**; usar la sincronización.

## 7.4 Ver quién puede acceder a mis datos

- **Pasos:** ajustes personales → «Privacidad». Muestra «¿Quién tiene acceso a sus datos?» (las cuentas con permisos
  de administración y las «Personas con las que ha compartido») y «¿Dónde están tus datos?».
- **El sistema confirma:** la pantalla informativa. Si nadie fijó la ubicación: «Un administrador no ha seleccionado
  la ubicación del servidor todavía.» Sobre el cifrado puede decir «Tus archivos no están protegidos por la
  encriptación.»: se refiere al cifrado dentro del propio software, que el kit no activa.
- **Quién:** cualquier integrante.
- **Para saber:** esa pantalla trae un párrafo fijo que habla en nombre del software original («En … creemos
  que…»). No es un texto de Hefesto y no se puede cambiar sin tocar el código.

---

# Parte 8 · Administración de la pyme

> **Antes de leer esta parte: qué rol recibe la pyme no está decidido.**
> El diseño de Hefesto dice que Hefesto conserva la administración del sistema y que la pyme recibe «usuario sin
> administración». Con ese rol, **Patricio no puede hacer ninguna de las tareas 8.1 a 8.6**: una cuenta común no ve
> la pantalla «Cuentas».
> El software tiene un rol intermedio, «administrador de grupo». Según su manual de administración, quien lo tiene
> puede crear, editar y eliminar cuentas **dentro de sus grupos** y cambiarles nombre, contraseña, correo y cuota.
> No entra a los ajustes del sistema y **no puede agregar a su grupo una cuenta que ya existe**. Que pueda crear
> grupos nuevos está **[sin verificar]**; lo más probable es que no.
> Las tareas siguientes están escritas para ese rol intermedio. Si la pyme recibe solo una cuenta común, cada una se
> convierte en un pedido a Hefesto (8.10) **[según diseño, aún no construido]**.

## 8.1 Crear una cuenta para alguien del equipo

- **Pasos:**
  1. Menú de arriba a la derecha → «Cuentas» → «Cuenta nueva».
  2. Completar «Nombre de la cuenta (requerido)» (por ejemplo `camila.rojas`; no se puede cambiar después), «Nombre
     mostrado» y «Correo electrónico».
  3. La «Contraseña» se puede dejar vacía si el envío de correo de bienvenida está activo: la persona recibe un
     enlace para fijar la suya.
  4. En «Miembro de los siguientes grupos», elegir el grupo. Para un administrador de grupo este campo es
     obligatorio.
  5. Elegir la «Cuota».
  6. Pulsar «Añadir cuenta nueva».
- **El sistema confirma:** la cuenta aparece en la lista. A la persona le llega el correo «Se ha creado su cuenta de
  {servicio}».
- **Quién:** Patricio (como administrador de grupo) o Tomás a pedido.
- **Si algo falla:** «Se alcanzó el límite de cuentas de esta instancia.» · «La contraseña es muy débil».
- **Para saber:** con el ingreso por cuenta Hefesto, las personas se elegirían en el panel de cliente de Hefesto y
  la cuenta se crearía sola **[según diseño, aún no construido]**. Lo que alguien cree a mano aquí no pasa por el
  tope de usuarios del plan.

## 8.2 Crear grupos y asignar personas

- **Qué es / para qué:** los grupos son la base de las carpetas de equipo (4.2): «Equipo», «Administración»,
  «Proyecto Casa Olivares».
- **Pasos:**
  1. En «Cuentas», columna izquierda, junto a «Grupos», pulsar «Crear grupo», escribir el «Nombre del grupo» y
     confirmar.
  2. Para meter a alguien: editar su cuenta («Editar cuenta») y agregarlo en «Miembro de los siguientes grupos».
- **El sistema confirma:** el grupo aparece en la columna izquierda con su cantidad de cuentas. A la persona le
  llega «Un administrador te ha añadido al grupo {grupo}».
- **Quién:** crear grupos, Tomás a pedido (administración del sistema). Patricio, como administrador de grupo, no
  puede agregar a su grupo cuentas que ya existen.
- **Para borrar un grupo:** «Eliminar grupo». El sitio advierte: «Está por eliminar el grupo "…". Las cuentas NO
  serán eliminadas.» Las carpetas compartidas con ese grupo dejan de verse para sus integrantes.

## 8.3 Fijar el espacio de cada persona

- **Pasos:** en «Cuentas», editar la cuenta y elegir un valor en «Cuota» o escribir uno («5 GB», «20 GB»). El valor
  para las cuentas nuevas está en «Ajustes de administración de cuentas» → «Cuota predeterminada» (solo
  administración del sistema).
- **El sistema confirma:** «Cuenta actualizada».
- **Quién:** Patricio dentro de su grupo; la cuota predeterminada, Tomás.
- **Para decidir bien:**
  - El kit deja 10 GB por persona. El plan tiene además un tope total de espacio **[precio y tope por definir]**.
    La suma de las cuotas individuales puede superar el tope del plan: el software no lo impide.
  - La cuenta dueña de las carpetas de equipo necesita mucho más que el resto (4.2).
  - «Ilimitado» existe como valor. No usarlo: una sola persona podría llenar el espacio de todos.

## 8.4 Deshabilitar una cuenta

- **Qué es / para qué:** cortar el acceso de alguien sin borrar nada. Es el primer paso cuando una persona se va.
- **Pasos:** en «Cuentas», menú de tres puntos de la fila → «Deshabilitar cuenta».
- **El sistema confirma:** la cuenta pasa a «Cuentas deshabilitadas». Si la persona intenta entrar: «Esta cuenta
  está deshabilitada».
- **Quién:** Patricio dentro de su grupo, o Tomás.
- **Qué pasa con lo que compartió:**
  - Sus **enlaces públicos y sus envíos por correo dejan de funcionar** de inmediato.
  - Lo que compartió **con personas y grupos de la oficina sigue funcionando**: la carpeta de equipo no se cae.
  - Sus archivos quedan intactos. Se puede volver atrás con «Habilitar cuenta».
- **No olvidar:** deshabilitar no borra la copia que la persona tiene en su computador o teléfono. Usar además
  «Desconectar todos los dispositivos y eliminar los datos locales» (6.4).

## 8.5 Eliminar una cuenta

- **Qué es / para qué:** borrar definitivamente a una persona del servicio.
- **Antes de eliminar (en este orden):**
  1. Deshabilitar la cuenta (8.4) y pedir el borrado remoto de sus equipos (6.4).
  2. Revisar qué carpetas eran suyas. Lo que la oficina necesite conservar hay que **sacarlo antes**: que la persona
     traspase la carpeta (4.8) mientras su cuenta aún funciona, o que alguien con acceso copie los archivos a una
     carpeta propia.
  3. Si la persona ya no está y su cuenta está deshabilitada, el traspaso desde el sitio no es posible. Hay que
     pedírselo a Hefesto (8.10) **[según diseño, aún no construido]**.
- **Pasos:** en «Cuentas», menú de la fila → «Eliminar cuenta». El sitio pide confirmar: «Eliminar completamente la
  cuenta de {nombre}, incluyendo todos sus archivos personales, datos de las apps, etc.»
- **El sistema confirma:** la cuenta desaparece de la lista. El manual oficial indica que por unos segundos aparece
  un botón para deshacer; después no hay vuelta atrás **[sin verificar en esta versión]**.
- **Quién:** Patricio dentro de su grupo, o Tomás.
- **Qué pasa con sus archivos y con lo que compartió:**

  | Qué | Qué pasa al eliminar la cuenta |
  |---|---|
  | Sus archivos y carpetas | Se borran de inmediato. No pasan por la papelera de nadie |
  | Sus versiones y su papelera | Se borran |
  | Lo que compartió con personas o grupos | Desaparece para todos, porque los archivos ya no existen |
  | Sus enlaces públicos y envíos por correo | Dejan de funcionar |
  | Lo que **otros** le compartieron | Sigue intacto, en manos de sus dueños |
  | Archivos que subió **dentro de una carpeta ajena** | Se quedan: pertenecen a la dueña de la carpeta **[sin verificar en la instalación de prueba]** |
  | Lo que ya descargó o sincronizó en sus equipos | Sigue en esos equipos, salvo que el borrado remoto alcance a ejecutarse |
  | Su nombre en la actividad de otras personas y en comentarios | Puede seguir apareciendo **[sin verificar]** |
  | Las copias de respaldo ya hechas | Se eliminan cuando caducan **[según diseño, aún no construido]** |

## 8.6 Restablecer la contraseña de alguien

- **Pasos:** en «Cuentas», «Editar cuenta», escribir una «Nueva contraseña» y entregársela a la persona por un medio
  seguro. O usar «Volver a enviar correo de bienvenida» para que fije una ella misma.
- **El sistema confirma:** «Cuenta actualizada». A la persona le queda registrado que su contraseña fue cambiada.
- **Quién:** Patricio dentro de su grupo, o Tomás.
- **Para saber:** la contraseña anterior no se puede ver ni recuperar. Con el ingreso por cuenta Hefesto esta tarea
  no existiría **[según diseño, aún no construido]**.

## 8.7 Revisar qué pasó con un archivo

- **Qué es / para qué:** responder «¿quién borró esto?» o «¿quién lo descargó?».
- **Pasos:** abrir «Detalles» → «Actividad» del archivo o de su carpeta; o la pantalla «Actividad» con el filtro
  «Por otros» y la fecha (7.1). Para algo borrado: «Archivos eliminados» muestra «Borrado por».
- **El sistema confirma:** la lista de hechos con nombre y hora.
- **Quién:** la dueña de la carpeta. Para las carpetas de equipo, quien las creó.
- **Límite real del producto:** **quien administra no tiene un registro de actividad de toda la oficina.** Cada
  cuenta ve lo suyo y lo que le compartieron. Lo que una persona hace en una carpeta privada que no compartió con
  nadie no lo ve nadie más. El software trae un registro de auditoría más completo, pero viene apagado, escribe en
  un archivo del servidor y no tiene pantalla: si se activa, lo consulta Hefesto a pedido **[según diseño, aún no
  construido]**.

## 8.8 Atender a una persona que pide acceso a sus datos

- **Qué es / para qué:** responder cuando alguien pregunta «qué datos tienen de mí». Es el derecho de acceso de la
  Ley 19.628 (y Ley 21.719, que entra en vigencia el 15 de octubre de 2027), atendido con lo que el producto permite de verdad. Hay dos casos muy distintos.
- **Caso A — quien pide es un integrante con cuenta** (Javiera):
  1. Sus datos de cuenta están en sus ajustes personales: nombre, correo, grupos, idioma, dispositivos conectados.
  2. Sus archivos los descarga ella misma (7.3).
  3. Su actividad la ve en «Actividad» (7.1). No hay un botón para descargarla **[sin verificar]**.
  4. Si ya no puede entrar, quien administra **no puede abrir ni descargar los archivos de otra cuenta desde el
     sitio**. La copia la saca Hefesto desde el servidor, a pedido **[según diseño, aún no construido]**.
- **Caso B — quien pide es alguien de afuera cuyos datos están dentro de los archivos** (Hernán: sus planos, su
  contrato, una copia de su cédula):
  1. Comprobar que quien pide es quien dice ser.
  2. Buscar por nombre de archivo y por carpeta (3.6). **El servicio no busca dentro del contenido**: si el nombre
     de Hernán está escrito dentro de un PDF llamado «contrato-014.pdf», la búsqueda no lo encuentra.
  3. Cada integrante tiene que buscar en lo suyo: nadie ve todos los archivos de la oficina desde una sola cuenta.
  4. Reunir lo encontrado y entregarlo por un medio seguro (por ejemplo, un enlace con contraseña, 4.3).
- **El sistema confirma:** nada especial; es un trabajo manual con las herramientas de siempre.
- **Quién:** Patricio (la pyme es la responsable de los datos; Hefesto la asiste como encargado).
- **Consejo que evita el problema:** ordenar por cliente (`03 Clientes/Olivares, Hernán/`) y nombrar los archivos
  con el nombre del cliente. Así el caso B se resuelve entregando una carpeta.

## 8.9 Atender a una persona que pide que borren sus datos

- **Caso A — un integrante con cuenta:** seguir 8.5. La cuenta y sus archivos se eliminan. Revisar la tabla de 8.5
  para lo que queda fuera: copias en equipos, archivos suyos dentro de carpetas ajenas y su nombre en la actividad
  de otros.
- **Caso B — alguien de afuera:**
  1. Ubicar sus archivos igual que en 8.8.
  2. Eliminar cada archivo o la carpeta completa.
  3. **Vaciarlos también de la papelera** (5.4). Mientras estén ahí, siguen existiendo.
  4. Quitar los enlaces y compartidos que apuntaban a esos archivos (se caen solos al borrar el archivo).
  5. Avisar a quienes tenían esas carpetas sincronizadas: el borrado baja solo a sus equipos la próxima vez que se
     conecten, pero las copias que hayan guardado fuera de la carpeta sincronizada no se tocan.
- **El sistema confirma:** «Todos los archivos han sido eliminados de forma permanente» al vaciar la papelera.
- **Quién:** Patricio, con la ayuda de cada dueño de carpeta.
- **Lo que el producto no alcanza:** archivos ya descargados por terceros desde un enlace, copias en correos
  antiguos, y las copias de respaldo ya hechas, que se eliminan cuando caducan **[según diseño, aún no
  construido]**. Hay que decírselo a la persona tal cual.
- **Antes de borrar:** la pyme puede tener obligación de conservar ciertos documentos (contratos, facturas). Esa
  decisión es de la pyme con su asesor; este manual no entrega plazos ni asesoría legal.

## 8.10 Pedir un cambio de ajuste a Hefesto

- **Qué es / para qué:** la pyme no entra a los ajustes generales del servicio; pide los cambios.
- **Qué se puede pedir:** logo de la oficina en la página de ingreso, crear o borrar grupos, cuota predeterminada,
  traspasar los archivos de una cuenta que ya no puede entrar, cambiar el plazo de los enlaces, activar el registro
  de auditoría, hacer obligatorio el segundo paso, recuperar un archivo desde un respaldo.
- **Pasos:** escribir a soporte de Hefesto desde el panel de cliente **[según diseño, aún no construido]**.
- **Quién:** Patricio → Tomás.
- **Lo que no se puede pedir:** edición de documentos en el navegador, búsqueda dentro del contenido, carpetas de
  equipo sin dueño. No vienen en el servicio.

---

# Parte 9 · Lo que el servicio hace solo

- **Guarda una versión** cada vez que un archivo cambia, y adelgaza las antiguas según la regla de 5.1.
- **Lleva a la papelera** lo que se borra, lo guarda al menos 30 días y lo elimina después cuando falta espacio.
- **Vence los enlaces públicos** a los 7 días y avisa el día anterior a quien los creó.
- **Sincroniza** los cambios entre el sitio y los equipos conectados.
- **Avisa** cuando alguien comparte algo contigo, te agrega a un grupo o te traspasa una carpeta.
- **Manda el resumen de actividad** por correo, si la persona lo pidió (7.2).
- **Frena los intentos repetidos** de adivinar una contraseña: tras varios errores hace esperar.
- **Deja de aceptar archivos** cuando una persona llena su cuota.
- **Respaldo cifrado con prueba de restauración** **[según diseño, aún no construido]**. El kit trae un programa de
  respaldo que hay que ejecutar y programar a mano, y que detiene el servicio mientras copia.

# Qué archivos y correos genera

| Qué | Quién lo recibe | Qué contiene |
|---|---|---|
| Página pública del enlace | Quien tiene el enlace y la contraseña | El archivo o la carpeta, para ver y descargar |
| Archivo comprimido (ZIP) | Quien descarga varios archivos o una carpeta | Los archivos tal como están hoy, sin versiones ni papelera |
| Correo «{nombre} ha compartido {archivo} contigo» | La persona de afuera a quien se le comparte por correo | Botón «Abrir elemento compartido», nota y fecha «Válido hasta» |
| Correo «Contraseña para acceder a {archivo}» | La misma persona | La contraseña del compartido |
| Correo «Se ha creado su cuenta de {servicio}» | Quien recibe una cuenta nueva | Su nombre de cuenta y el enlace para entrar o fijar su clave |
| Correo «Restablecer contraseña» | Quien olvidó su clave | Enlace para fijar una nueva |
| Correo de actividad o «Resumen de la actividad diaria» | Quien lo activó | Lista de lo ocurrido con sus archivos |
| Aviso «Su recurso compartido {nombre} caducará mañana» | Quien creó el enlace | El nombre de lo compartido |
| Versión descargada | Quien pulsa «Descargar versión» | El archivo como era en esa fecha |

# Marca visible dentro del producto

Hefesto no modifica el código del software. La instalación del kit cambia el nombre («Hefesto Documentos»), el lema,
el color y el enlace del pie. El logo hay que cargarlo a mano. Aun así, el nombre del software original sigue
apareciendo en estos lugares, y **no se puede quitar sin tocar el código o sin contratar al fabricante**:

- Las **aplicaciones de sincronización** del computador y del teléfono: su nombre, su icono y su ficha en las
  tiendas de aplicaciones. La documentación del kit lo dice: no incluye licencia de marca blanca para las
  aplicaciones móviles.
- La **ventana de bienvenida** del primer ingreso y sus novedades de versión. Se puede apagar entera (es un ajuste,
  no código); mientras esté encendida, muestra la marca.
- La pantalla **«Privacidad»** de los ajustes personales (7.4).
- La **página pública de un enlace**: el enlace para crear una cuenta gratuita y el botón para agregar lo compartido
  a otra instalación. El primero se apaga con un ajuste que el kit hoy no fija; el segundo depende de una función
  que viene encendida.
- Los **enlaces de ayuda** y de documentación dentro de los ajustes.
- Algunos mensajes de error poco frecuentes.

Consecuencia: cualquier persona del equipo, y cualquier cliente que abra un enlace, puede leer el nombre del
software. La sección «Avisos» lo declara. Lo que no se puede hacer hoy es usar ese nombre para anunciar el servicio.

# Datos personales (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027): quién hace qué

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.

- **La pyme es la responsable** de los datos que guarda en sus archivos y de las cuentas de su equipo. **Hefesto es
  el encargado**: los trata solo para operar el servicio.
- **Qué se guarda:** de cada integrante, nombre de cuenta, nombre, correo, grupos, dispositivos conectados y su
  actividad. De los archivos, su contenido completo —lo que la pyme suba—, nombre, tamaño, fechas, dueño, versiones
  anteriores, con quién se compartió y los enlaces creados. De quien abre un enlace público, queda registrada la
  descarga.
- **Hefesto puede acceder técnicamente a los archivos.** El kit no activa el cifrado propio del software, de modo
  que quien opera el servidor puede leer el contenido. La pantalla «Privacidad» lo declara. No es un servicio de
  «conocimiento cero».
- **Cómo pide acceso una persona:** si tiene cuenta, descarga lo suyo (7.3) y revisa sus ajustes; si es de afuera,
  le escribe a la pyme, que busca y entrega (8.8).
- **Cómo pide que la borren:** si tiene cuenta, la pyme elimina su cuenta (8.5); si es de afuera, la pyme ubica y
  borra sus archivos y vacía la papelera (8.9).
- **Corregir un dato:** cada integrante corrige su nombre y correo en sus ajustes; un archivo con un dato erróneo se
  reemplaza por el correcto (la versión anterior queda en «Versiones» hasta que se borre).
- **Límites honestos:** no hay exportación por persona hecha por quien administra; no hay búsqueda por contenido; el
  borrado no alcanza a copias descargadas ni a los respaldos hasta que caducan.
- Este manual no entrega plazos ni asesoría legal: describe lo que el producto permite.

# Casos «qué pasa si…»

| Qué pasa si… | Respuesta |
|---|---|
| …el cliente dice que el enlace no abre | Pasaron 7 días, o se quitó el compartido. Crear un enlace nuevo (4.3). |
| …el cliente perdió la contraseña del enlace | Abrir el compartido y poner una nueva («Reemplazar la contraseña actual»). El enlace es el mismo. |
| …quiero un enlace que no venza | No se puede: el vencimiento es obligatorio. Cambiar el plazo general es un pedido a Hefesto (8.10). |
| …quiero que el cliente me suba archivos | No se puede por enlace: la subida pública está desactivada. Que los mande por otro medio, o pedir a Hefesto que evalúe activarla. |
| …dos personas guardan el mismo archivo a la vez | No se mezclan los cambios. Desde el computador se conservan las dos copias y avisa un conflicto [sin verificar]. Ponerse de acuerdo y borrar la que sobra. |
| …guardé encima de un archivo bueno | «Versiones» → «Restaurar versión» (5.1). |
| …borré una carpeta entera | «Archivos eliminados» → «Recuperar» (5.3), durante al menos 30 días. |
| …borré algo hace dos meses | Puede estar o no: después de 30 días se elimina cuando hace falta espacio. Si no está, pedir a Hefesto la restauración desde un respaldo [según diseño, aún no construido]. |
| …otra persona borró algo de la carpeta de equipo | Lo recupera la dueña de la carpeta desde su papelera. «Borrado por» dice quién fue. |
| …se me llenó el espacio | Borrar lo que sobre y vaciar la papelera no libera cuota (la papelera no cuenta): hay que borrar archivos vigentes o pedir más cuota (8.3). |
| …la carpeta de equipo se llenó | El espacio es el de la cuenta dueña. Subirle la cuota a esa cuenta. |
| …se pierde un notebook | Anular el dispositivo y pedir el borrado remoto (6.3, 6.4). Cambiar la contraseña. |
| …alguien deja la oficina | Deshabilitar (8.4), borrar sus equipos a distancia (6.4), rescatar sus carpetas (4.8) y recién entonces eliminar (8.5). |
| …eliminé una cuenta y era la dueña de la carpeta de equipo | La carpeta se borró para todos. Solo queda pedir la restauración desde un respaldo [según diseño, aún no construido]. Por eso el orden de 8.5. |
| …quiero ver los archivos de otra persona de la oficina | No se puede desde el sitio, ni siendo quien administra. Tiene que compartirlos ella. |
| …quiero editar una planilla en el navegador | No está incluido. Abrirla en el computador desde la carpeta sincronizada. |
| …busco una palabra que está dentro de un documento | No la encuentra: busca por nombre de archivo. |
| …el teléfono no muestra un archivo recién subido | Actualizar la lista en la aplicación [sin verificar]. El teléfono no baja todo de antemano. |
| …no llega el correo para recuperar la clave | Revisar no deseados. Si el envío de correo no está configurado, pedir la clave a quien administra (8.6). |
| …no encuentro «Cuentas» en el menú | La cuenta no tiene permisos de administración. Es el caso por defecto del diseño (ver el aviso de la Parte 8). |
| …la pyme deja el servicio | Cada integrante puede llevarse sus archivos (7.3). La exportación completa y el retiro de la instalación son [según diseño, aún no construido]. |

# Matriz de cobertura por rol

| Área | Recibe un enlace (Hernán) | Integrante (Camila, Javiera) | Administrador de la pyme (Patricio) | Operación Hefesto (Tomás) |
|---|---|---|---|---|
| Página pública de un enlace | ve y descarga | — | — | — |
| Archivos propios (subir, ordenar, buscar) | — | gestiona | gestiona | sin acceso desde el sitio |
| Compartir con personas, grupos y por enlace | — | gestiona lo suyo | gestiona lo suyo | — |
| Carpetas de equipo | — | usa | crea y es dueño | — |
| Versiones y papelera | — | gestiona lo suyo | gestiona lo suyo | restaura desde respaldo [según diseño] |
| Sincronización y dispositivos | — | gestiona los suyos | los suyos; borra a distancia los de su grupo | — |
| Actividad | — | ve la suya | ve la suya y la de sus carpetas | auditoría, si se activa |
| Descarga de lo propio | — | sí | sí | — |
| Cuentas y cuotas | — | sin acceso | dentro de su grupo, **si recibe administración de grupo** | gestiona |
| Grupos | — | sin acceso | pide | gestiona |
| Acceso y borrado de datos de una persona | lo pide | busca en lo suyo | coordina y resuelve | asiste |
| Ajustes generales, apariencia, respaldos | — | sin acceso | sin acceso (pide) | gestiona |

---

# Manuales por rol

## Manual de Hernán (quien recibe un enlace)

**Quién eres y qué vas a lograr:** una oficina te mandó archivos. Quieres verlos y bajarlos sin instalar nada.

1. **Abres el enlace** y escribes la contraseña que te dieron por otro medio (1.1).
2. **Ves y descargas** lo que necesites (1.2). No puedes subir ni cambiar nada.
3. Si te llegó por correo, **buscas el segundo correo** con la contraseña (1.3).
4. Si el enlace ya no abre, **pides uno nuevo**: vencen a los 7 días (1.4).
5. No necesitas crear ninguna cuenta, aunque la página muestre una invitación a hacerlo.
6. Si quieres saber qué archivos tuyos guarda la oficina, o que los borren, **se lo pides a la oficina** (8.8, 8.9).

## Manual de Camila (integrante del equipo)

**Quién eres y qué vas a lograr:** trabajas con los archivos de la oficina todos los días. Quieres la última versión
siempre a mano y no perder nada.

*Una vez, al empezar:*
1. **Entras** y revisas tus datos (2.1, 2.3).
2. **Conectas tu computador** y tu teléfono (6.1, 6.2).

*Tu día:*
3. **Trabajas en la carpeta sincronizada** de tu computador: guardas y sube solo.
4. **Subes** lo que llegó por otro lado y **ordenas** (3.1, 3.2).
5. **Buscas** por nombre (3.6).
6. **Compartes** con un colega o con el grupo (4.1, 4.2).
7. **Le mandas un enlace** al cliente, con contraseña por otro canal (4.3).
8. Si algo salió mal, **vuelves a una versión anterior** o **recuperas de la papelera** (5.1, 5.3).

*De vez en cuando:*
9. **Revisas qué tienes compartido** y quitas lo que ya no corresponde (4.5, 4.6).
10. **Miras tu espacio** (3.7) y tus **dispositivos conectados** (6.3).
11. Si se pierde un equipo, **lo borras a distancia** y avisas a Patricio (6.4).

*Lo que conviene recordar:* los enlaces vencen a los 7 días; borrar dentro de una carpeta ajena borra para todos;
los documentos de oficina se editan en el computador, no en el navegador.

## Manual de Patricio (administrador de la pyme)

**Quién eres y qué vas a lograr:** respondes por los archivos de la oficina: quién entra, cuánto espacio usa, qué
sale hacia afuera y qué se hace cuando alguien se va o pregunta por sus datos.

*Al comenzar (una vez):*
1. **Activas Documentos** desde el panel de Hefesto **[según diseño, aún no construido]**. Precio: **[precio por
   definir]**.
2. **Confirmas con Hefesto qué rol tienes** dentro de Documentos (ver el aviso de la Parte 8).
3. **Pides los grupos** y **creas las cuentas** del equipo (8.2, 8.1).
4. **Armas las carpetas de equipo** desde tu cuenta y las compartes con los grupos (3.2, 4.2).
5. **Ajustas las cuotas**, empezando por la tuya, que carga las carpetas de equipo (8.3).
6. **Pides a Hefesto** el logo y los ajustes de inicio (8.10).

*Cada mes:*
7. **Revisas el espacio** y lo que la oficina tiene compartido por enlace (3.7, 4.5).

*Cuando ocurra:*
8. **Alguien entra:** cuenta, grupo, cuota (8.1).
9. **Alguien se va:** deshabilitar, borrar equipos, rescatar carpetas, eliminar (8.4, 6.4, 4.8, 8.5).
10. **Alguien pregunta por sus datos o pide que los borren** (8.8, 8.9).
11. **Algo desapareció:** actividad y papelera (8.7, 5.3).

---

# Cómo usar esto

## Para los manuales

- Uno por persona, ordenado como su día real (los tres de arriba). Cada uno abre con «quién eres y qué vas a
  lograr».
- La guía de Hernán es además el texto que la oficina puede pegar en el mensaje donde manda un enlace.
- Antes de entregar cualquier manual: instalar el servicio de prueba, recorrer cada tarea y reemplazar las marcas
  [sin verificar] por el texto real de la pantalla. Lo más urgente de comprobar: que la contraseña de los enlaces
  sea de verdad obligatoria, qué puede hacer un administrador de grupo, y qué queda al eliminar una cuenta.
- Ningún manual que salga de la empresa puede nombrar el software fuera de la sección «Avisos», y ninguno puede
  publicarse mientras no exista el permiso de marca.

## Para los guiones

- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol y solo con datos ficticios.

---

# Avisos

Documentos funciona con Nextcloud, software libre bajo AGPL-3.0 ([enlace al código fuente](https://github.com/nextcloud/server)). Hefesto no está afiliado a Nextcloud GmbH.

- Versión que fija el kit: 35.0.1. Hefesto no modifica el código del software; solo lo configura.
- La aplicación de sincronización para el computador y la aplicación para el teléfono son las oficiales de ese
  mismo software. Se descargan desde los enlaces que muestra el sitio en los ajustes personales, sección «Móvil y
  escritorio», o desde la tienda de aplicaciones del teléfono buscando el nombre indicado en este aviso.
