# Manual interno — Catálogo funcional y manuales por rol

> **Qué es.** «Manual interno» es el servicio de Hefesto para que una pyme escriba, ordene y consulte sus
> procedimientos, instructivos y políticas en un solo lugar, con buscador, historial de cambios y control de quién ve
> y quién edita.
> **Con qué funciona.** Funciona con BookStack, software libre bajo licencia MIT. Hefesto no está afiliado a BookStack.
> **Quiénes lo usan.** Quien lee (lector), quien escribe (editor) y quien administra el manual en la pyme (administrador).
> **Convención.** Cada tarea se describe igual: *Qué es / Pasos / El sistema confirma / Quién*.

## Nota inicial: qué está verificado y qué no

- **Nada de este documento se probó en vivo.** No se levantó ninguna instancia ni se ejecutó ningún flujo. El kit
  local tampoco se ha ejecutado: su propio README lo declara.
- **De dónde salen los textos de pantalla.** De los archivos de idioma español del repositorio del software
  (`lang/es`, rama `release`, leídos el 1 de diciembre de 2026) y de la documentación oficial
  (bookstackapp.com/docs). La rama leída puede no coincidir palabra por palabra con la versión que Hefesto instale.
- **«[sin verificar]»** marca todo texto de pantalla, ubicación de un botón o comportamiento que no se pudo confirmar
  en una de esas dos fuentes. Un texto entre comillas sin esa marca existe tal cual en el archivo de idioma; aun así,
  **dónde aparece exactamente en la pantalla** solo se confirma mirándola.
- **«[según diseño, aún no construido]»** marca lo que pone Hefesto y todavía no existe: la activación desde el panel,
  el ingreso con la cuenta Hefesto y los respaldos. **El servicio aún no está disponible.**
- **Idioma.** Los textos en español aparecen si la instancia está configurada en español o si cada persona lo elige
  en «Idioma preferido». La traducción oficial tiene algunos textos poco naturales («Log de cambios», «Resetear
  contraseña»); se citan tal cual porque es lo que la persona verá.
- **Datos de ejemplo.** Todas las personas, la empresa y los documentos de este manual son ficticios.
- Los precios no están definidos: donde haría falta uno dice «[precio por definir]».

---

# El elenco (quiénes lo usan)

La empresa de ejemplo es **Panadería y Cafetería La Espiga**, ficticia, con dos locales y once trabajadores.

- **Rosa Fuentes** — dueña y **administradora** del manual · foto: `demo/assets/rosa.png` · quiere que el local
  funcione igual esté ella o no, y dejar de explicar lo mismo cada vez que entra alguien nuevo.
- **Ignacio Pardo** — jefe de local y **editor** · foto: `demo/assets/ignacio.png` · sabe cómo se hace todo, pero lo
  tiene en la cabeza y en audios de WhatsApp; quiere escribirlo una vez y bien.
- **Camila Soto** — trabajadora nueva, **lectora** · foto: `demo/assets/camila.png` · empieza el lunes en el turno de
  mañana y quiere abrir el local sin llamar a nadie a las seis.
- **Hernán Vidal** — maestro panadero, editor, que **deja la empresa** · foto: `demo/assets/hernan.png` · escribió las
  recetas base; su salida muestra qué pasa con una cuenta y con lo que escribió.

> **Prompt de cada retrato** (se generan aparte, uno por personaje y se reutilizan): rostro ficticio, expresión
> amable, fondo neutro, foto tipo carnet. Rosa: mujer de unos 55 años. Ignacio: hombre de unos 35. Camila: mujer de
> unos 22. Hernán: hombre de unos 60. Nunca la cara de una persona real.

---

# El recorrido de un caso (de punta a punta)

1. **Rosa activa el servicio** desde su panel de Hefesto y recibe el aviso con el acceso
   [según diseño, aún no construido]. Decide quiénes entran: Ignacio y Hernán escriben, Camila lee.
2. **Rosa arma la estructura**: un estante «Operación de locales» y dentro el libro «Local Centro».
3. **Ignacio escribe** en ese libro el capítulo «Apertura y cierre» y la página «Apertura del local»: llaves, alarma,
   horno, caja, vitrina. Adjunta la planilla de temperaturas y guarda.
   → *Traspaso:* lo que Ignacio guarda queda de inmediato a la vista de quienes tienen permiso de lectura.
4. **Camila entra el lunes a las 5:50**, escribe «apertura» en el buscador, abre la página desde el celular y sigue los
   pasos. La marca como favorita para tenerla a mano.
5. **Cambia la alarma.** Ignacio edita la página, anota en el registro de cambios «Nuevo código de zona, se retira el
   paso 3» y guarda. → *Traspaso:* Camila, que estaba suscrita a la página, recibe el aviso por correo (si el correo
   de la instancia está configurado).
6. **Alguien se equivoca**: una edición borra por error la sección de la caja. Ignacio abre «Revisiones», compara y
   restaura la versión anterior.
7. **Rosa necesita el procedimiento en papel** para la visita de la mutual: exporta el capítulo como «Archivo PDF».
8. **Hernán deja la empresa.** Rosa elimina su cuenta y traspasa a Ignacio la propiedad de lo que Hernán escribió. Las
   recetas siguen ahí. Hernán pide saber qué datos suyos quedan: Rosa le responde con lo que el sistema muestra.
9. **Un libro borrado por error** vuelve desde la papelera.

Ese es el mapa completo: **se entra → se lee y se busca → se escribe y se ordena → se corrige con el historial → se
saca en un archivo → se administra quién entra y qué ve.**

---

# Parte 1 · Entrar

## 1.1 Activar el servicio [según diseño, aún no construido]
- **Qué es / para qué:** dejar el manual de la empresa funcionando sin instalar nada.
- **Pasos:**
  1. Rosa abre el catálogo de servicios en su panel de Hefesto y lee la ficha de «Manual interno» (qué hace, licencia,
     tratamiento de datos, «[precio por definir]»).
  2. Acepta el contrato de encargo de tratamiento de datos (una sola vez, antes del primer servicio).
  3. Pulsa «Activar» [sin verificar: nombre del botón en el panel de Hefesto].
  4. Elige qué personas de su cuenta van a usar el manual.
- **El sistema confirma:** un aviso en el panel con el acceso, cuando el servicio queda listo. Si no hay capacidad
  disponible, el panel lo dice y deja la solicitud en espera, sin cobro. [según diseño, aún no construido]
- **Quién:** la dueña de la cuenta (Rosa).

## 1.2 Ingresar
- **Qué es / para qué:** entrar al manual de la empresa.
- **Pasos (según diseño):** abrir la dirección del manual y pulsar el botón de ingreso con la cuenta Hefesto
  [según diseño, aún no construido; el texto del botón sería «Acceder con Hefesto» [sin verificar]]. La primera vez
  que una persona entra así, su cuenta en el manual se crea sola, con el rol inicial que tenga definido la instancia.
- **Pasos (si la instancia usa correo y contraseña):** escribir «Correo electrónico» y «Contraseña» y pulsar «Acceder».
- **El sistema confirma:** se abre la página de inicio del manual.
- **Qué pasa si…**
  - …la contraseña está mal: «Estas credenciales no coinciden con nuestros registros.»
  - …se intenta demasiadas veces: «Demasiados intentos de inicio de sesión. Por favor, inténtalo de nuevo en :seconds
    segundos.» (el sistema pone el número).
  - …no hay nadie con sesión iniciada: el manual no muestra nada. El acceso público queda desactivado
    [según diseño, aún no construido].
- **Quién:** todos.

## 1.3 Recuperar la contraseña (solo con ingreso por correo y contraseña)
- **Qué es / para qué:** volver a entrar si se olvidó la clave.
- **Pasos:** en la pantalla de ingreso, «¿Contraseña olvidada?» → escribir el correo → «Enviar enlace de reseteo».
- **El sistema confirma:** «Un enlace para cambiar la contraseña será enviado a su dirección de correo electrónico si
  existe en nuestro sistema.» Al terminar: «Su password ha sido reseteado de manera éxitosa.»
- **Importante:** con el ingreso por cuenta Hefesto esto no aplica: la clave se recupera en la cuenta Hefesto
  [según diseño, aún no construido]. El correo solo llega si la instancia tiene envío de correo configurado.
- **Quién:** todos.

## 1.4 Activar la verificación en dos pasos
- **Qué es / para qué:** pedir un código del teléfono además de la clave.
- **Pasos:** menú del perfil → «Mi cuenta» → «Acceso y seguridad» → «Autenticación en dos pasos» → «Configurar
  métodos» → elegir «Aplicación para móviles» (se escanea un código QR) o «Códigos de Respaldo» → «Confirmar y Activar».
- **El sistema confirma:** «Método de Autenticación en Dos Pasos configurado correctamente». En el caso de la
  aplicación, pide entrar de nuevo: «Método de dos factores configurado. Por favor, inicia sesión de nuevo utilizando
  el método configurado.»
- **Qué pasa si…** quedan pocos códigos de respaldo: «Quedan menos de 5 códigos de respaldo, Por favor, genera y
  almacena un nuevo conjunto antes de que te quedes sin códigos para evitar que te bloquees fuera de tu cuenta.»
- **Importante:** no está confirmado si esta verificación se aplica también al entrar con la cuenta Hefesto
  [sin verificar]; en ese caso lo esperable es que la verificación la pida la cuenta Hefesto.
- **Quién:** todos; el administrador puede exigirla por rol (tarea 8.4).

---

# Parte 2 · Leer y encontrar

## 2.1 Entender cómo está ordenado
- **Qué es / para qué:** ubicarse. El manual se ordena como una biblioteca:
  - **Estante**: agrupa libros («Operación de locales»). Un mismo libro puede estar en varios estantes.
  - **Libro**: el nivel principal («Local Centro»).
  - **Capítulo**: agrupa páginas dentro de un libro («Apertura y cierre»). Es opcional: una página puede ir directo en
    el libro.
  - **Página**: donde está el contenido («Apertura del local»). Solo las páginas tienen texto; estantes, libros y
    capítulos llevan nombre y una descripción corta.
- **Pasos:** entrar a «Estantes» o «Libros» desde la cabecera [sin verificar: ubicación de esos enlaces] → abrir un
  libro → abrir un capítulo → abrir una página.
- **El sistema confirma:** en la página, se ve arriba la ruta completa (estante, libro, capítulo) y a un costado la
  navegación del libro.
- **Quién:** todos.

## 2.2 La página de inicio
- **Qué es / para qué:** ver de un vistazo lo último que se movió.
- **Pasos:** al entrar se ven listas como «Actividad reciente», «Páginas actualizadas recientemente», «Mis
  visualizaciones recientes» y «Mis favoritos» [sin verificar: cuáles aparecen y en qué orden depende de la
  configuración].
- **El sistema confirma:** si aún no hay nada: «No ha visto ninguna página» o «Ninguna página ha sido actualizada
  recientemente».
- **Quién:** todos. Cada persona ve solo lo que sus permisos le permiten.

## 2.3 Buscar
- **Qué es / para qué:** llegar a un procedimiento escribiendo una palabra.
- **Pasos:**
  1. Escribir en el buscador de la cabecera («Buscar»). Aparece una vista previa mientras se escribe.
  2. Pulsar Enter para ver «Resultados de búsqueda».
  3. Para una frase exacta, ponerla entre comillas: `"cierre de caja"`.
- **El sistema confirma:** «Se han encontrado :count resultados» (con el número). Si no hay: «Ninguna página
  encontrada para la búsqueda».
- **Qué busca:** el nombre, la descripción y el texto de las páginas. Con varias palabras basta que coincida una, y
  lo que coincide con más palabras sale primero.
- **Qué no está confirmado:** que busque dentro de los archivos adjuntos (un PDF o una planilla subidos)
  [sin verificar]. Lo seguro es que el texto importante esté escrito en la página.
- **Quién:** todos. Los resultados no muestran lo que la persona no tiene permiso de ver.

## 2.4 Afinar la búsqueda
- **Qué es / para qué:** acotar cuando salen muchos resultados.
- **Pasos:** en la pantalla de resultados, usar «Búsqueda Avanzada»: «Tipo de Contenido» (página, capítulo, libro),
  «Coincidencias Exactas», «Búsquedas Etiquetadas», opciones «Vistas por mí», «No vistas por mí», «Creadas por mí»,
  «Actualizadas por mí», «De mi propiedad», y fechas «Actualizadas después de» / «Creadas antes de». Luego «Actualizar
  Búsqueda».
- **El sistema confirma:** la lista se actualiza con los filtros aplicados.
- **Quién:** todos.

## 2.5 Buscar dentro de un libro o un capítulo
- **Qué es / para qué:** buscar solo en «Local Centro», sin mezclar con otros libros.
- **Pasos:** abrir el libro o capítulo y usar el buscador de la barra lateral: «Buscar en este libro» / «Buscar este
  capítulo».
- **El sistema confirma:** se listan solo los resultados de ese libro o capítulo.
- **Quién:** todos.

## 2.6 Guardar una página como favorita
- **Qué es / para qué:** tener a mano lo que se usa todos los días.
- **Pasos:** en la página (o libro, capítulo, estante), pulsar «Añadir a favoritos». Para verlos: «Mis favoritos» en
  el menú del perfil o en la página de inicio.
- **El sistema confirma:** «"Apertura del local" ha sido añadido a sus favoritos» (el sistema pone el nombre). Para
  quitarla: «Eliminar de favoritos».
- **Quién:** todos.

## 2.7 Suscribirse a los cambios de una página
- **Qué es / para qué:** enterarse por correo cuando cambia un procedimiento.
- **Pasos:** en la página, capítulo o libro, pulsar «Suscribirme» y elegir: «Nuevas páginas», «Todas las
  actualizaciones de páginas», «Todas las actualizaciones de páginas y comentarios» o «Ignorar».
- **El sistema confirma:** «Preferencias de suscripciones actualizadas correctamente». Cuando la página cambia llega
  un correo con asunto «Página actualizada: Apertura del local».
- **Importante:** los avisos son **solo por correo** y dependen de que la instancia tenga envío de correo configurado
  [según diseño, aún no construido: no está definido]. El rol debe tener el permiso «Recibir y gestionar
  notificaciones». Para no saturar, tras un aviso el sistema deja de avisar por un rato las ediciones siguientes de la
  misma persona.
- **Quién:** todos los que tengan ese permiso.

## 2.8 Comentar una página
- **Qué es / para qué:** avisar que un paso no calza con la realidad, sin editar el procedimiento.
- **Pasos:** al final de la página, «Añadir Comentario» → escribir → «Guardar comentario». Se puede «Responder» a otro.
- **El sistema confirma:** «Comentario añadido».
- **Qué pasa si…** el comentario va vacío: «No se puede agregar un comentario vacío.» · el administrador desactivó los
  comentarios: no aparecen en ninguna página.
- **Quién:** quien tenga permiso de comentar según su rol.

## 2.9 Ajustar la vista propia
- **Qué es / para qué:** leer cómodo.
- **Pasos:** menú del perfil → «Modo Oscuro» / «Modo Claro». En «Mi cuenta»: «Idioma preferido», «Accesos directos»
  (atajos de teclado) y «Preferencias de notificaciones».
- **El sistema confirma:** el cambio se ve de inmediato; al guardar atajos: «¡Las preferencias de accesos directos han
  sido actualizadas!».
- **Quién:** todos.

---

# Parte 3 · Escribir

## 3.1 Crear una página
- **Qué es / para qué:** escribir un procedimiento nuevo.
- **Pasos:**
  1. Abrir el libro o capítulo donde irá.
  2. Pulsar «Nueva página».
  3. Escribir el «Título de página» (si se deja, queda «Página nueva»).
  4. Escribir el contenido: títulos, listas numeradas para los pasos, tablas, imágenes.
  5. Pulsar «Guardar página».
- **El sistema confirma:** «Página creada correctamente». En el historial queda como «Publicación inicial».
- **Mientras se escribe:** el sistema guarda un borrador solo y muestra «Borrador guardado» con la hora. Si se corta
  internet: «Fallo al guardar borrador. Asegúrese de que tiene conexión a Internet antes de guardar este borrador».
- **Quién:** editor, administrador.

## 3.2 Editar una página y dejar anotado el cambio
- **Qué es / para qué:** actualizar un procedimiento y que quede escrito qué cambió y por qué.
- **Pasos:**
  1. Abrir la página → «Editar».
  2. Hacer el cambio.
  3. Abrir el registro de cambios («Ajustar Log de cambios») y escribir una línea: «Introduzca una breve descripción de
     los cambios que ha realizado».
  4. «Guardar página».
- **El sistema confirma:** «Página actualizada correctamente». Bajo el título se ve «Actualizado … por Ignacio Pardo».
- **Quién:** editor, administrador.

## 3.3 Retomar o descartar un borrador
- **Qué es / para qué:** seguir donde se quedó, o tirar lo que no sirve.
- **Pasos:** al volver a editar, el sistema avisa: «Está actualmente editando un borrador que fue guardado por última
  vez el …». En «Opciones de Borrador»: «Guardar borrador», «Descartar borrador» o «Borrar borrador».
- **El sistema confirma:** «¡Borrador descartado! El editor ha sido actualizado con el contenido de la página actual».
- **Qué pasa si…** otra persona guardó la página mientras tanto: «Esta página ha sido actualizada desde que se creó
  este borrador. Se recomienda descartar este borrador o tener cuidado de no sobrescribir ningún cambio en la página.»
- **Quién:** editor, administrador. Los borradores son de cada persona: aparecen en «Mis borradores recientes».

## 3.4 Qué pasa si dos personas editan la misma página
- **Qué es / para qué:** evitar pisarse.
- **Lo que ocurre:** el sistema **no** permite escribir a dos manos al mismo tiempo; solo avisa. Quien entra segundo
  ve: «Ignacio Pardo ha comenzado a editar esta página en los últimos :minCount minutos. ¡Ten cuidado de no
  sobreescribir los cambios del otro usuario!».
- **Qué hacer:** salir sin guardar y coordinarse. Si igual se pisó un cambio, se recupera con el historial (Parte 5).
- **Quién:** editor, administrador.

## 3.5 Adjuntar un archivo o un enlace
- **Qué es / para qué:** dejar junto al procedimiento la planilla o el formulario que se usa.
- **Pasos:** editando la página, abrir «Adjuntos» en la barra lateral → «Subir Archivo» (o arrastrarlo: «Arrastre aquí
  archivos para subirlos») o «Adjuntar Enlace» con «Nombre del Enlace» y «Enlace a fichero».
- **El sistema confirma:** «Fichero subido éxitosamente» o «Enlace agregado éxitosamente a la página». «Los cambios son
  guardados de manera instantánea».
- **Qué pasa si…** el archivo es muy grande: «El servidor no permite la subida de ficheros de este tamaño. Intente
  subir un fichero de menor tamaño.» El tamaño máximo lo fija Hefesto [según diseño, aún no construido].
- **Quién:** editor, administrador. El adjunto lo ve quien puede ver la página.

## 3.6 Poner imágenes
- **Qué es / para qué:** mostrar la foto del tablero eléctrico o del orden de la vitrina.
- **Pasos:** en el editor, insertar imagen («Insertar Imagen» en el editor Markdown; en el editor visual, el botón de
  imagen [sin verificar: su etiqueta]) y subirla.
- **El sistema confirma:** la imagen aparece en la página. Si falla: «Ha ocurrido un error al subir la imagen» o «El
  tipo de imagen que se quiere subir no es válido».
- **Importante:** las imágenes quedan ligadas a la página donde se subieron. Al copiar la página a otro lugar con
  otros permisos, pueden dejar de verse para algunas personas; ahí conviene volver a subirlas.
- **Quién:** editor, administrador.

## 3.7 Etiquetar
- **Qué es / para qué:** marcar el contenido por tema o responsable («área: cocina», «revisión: marzo») para buscarlo
  después.
- **Pasos:** editando la página, abrir «Etiquetas de Página» → «Nombre de la Etiqueta» y «Valor de la etiqueta
  (Opcional)» → «Agregar otra etiqueta» → guardar la página.
- **El sistema confirma:** las etiquetas se ven en la página; se buscan desde «Búsquedas Etiquetadas».
- **Quién:** editor, administrador.

## 3.8 Usar una plantilla
- **Qué es / para qué:** que todos los procedimientos tengan la misma forma (objetivo, requisitos, pasos,
  excepciones, responsable, fecha de revisión).
- **Pasos:**
  1. Crear una página con la estructura y, en «Plantillas», marcar «La página es una plantilla».
  2. Al crear otra página, abrir «Plantillas» y elegir «Reemplazar el contenido de la página», «Añadir antes del
     contenido de la página» o «Añadir después del contenido de la página».
  3. Opcional: en un libro o capítulo, definir la «Plantilla de página por defecto».
- **El sistema confirma:** el contenido de la plantilla aparece en el editor.
- **Quién:** marcar una página como plantilla requiere el permiso «Administrar plantillas»; usarla, poder leerla.
- **Nota:** el kit de Hefesto trae modelos de procedimiento, manual de usuario, incorporación y entrega de proyecto.
  No vienen cargados: se pegan a mano [según diseño, aún no construido: cargarlos al activar].

## 3.9 Elegir el editor
- **Qué es / para qué:** escribir con botones (editor visual) o con texto plano con marcas (Markdown).
- **Pasos:** en el editor, «Cambiar editor» → «Cambiar a Editor Markdown» o «Cambiar a Editor WYSIWYG».
- **El sistema confirma:** pregunta «¿Está seguro de que desea cambiar el editor de esta página?» y advierte: «Esto
  puede llevar a una pérdida de detalle y sintaxis en ciertas circunstancias.»
- **Quién:** quien tenga el permiso «Cambiar editor de página».

---

# Parte 4 · Ordenar

## 4.1 Crear un estante
- **Pasos:** «Estantes» → «Nuevo estante» → «Nombre», «Descripción», «Imagen de portada» (opcional) → en «Añadir
  libros a este estante», elegir los libros («Arrastra los libros a continuación para añadirlos a este estante») →
  «Guardar estante».
- **Qué es / para qué:** agrupar libros por área o por local.
- **El sistema confirma:** «Estante creado correctamente». Vacío muestra: «Este estante no tiene libros asignados».
- **Quién:** quien tenga permiso de crear estantes (normalmente el administrador).

## 4.2 Crear un libro
- **Qué es / para qué:** abrir un manual nuevo («Local Centro», «Recetas base», «Personas»).
- **Pasos:** «Libros» → «Nuevo Libro» («Crear nuevo libro») → «Nombre», «Descripción», «Imagen de portada» → «Guardar
  libro».
- **El sistema confirma:** «Libro creado correctamente». Vacío muestra: «Ninguna página o capítulo ha sido creada para
  este libro.» con «Crear una nueva página» y «Agregar un capítulo».
- **Quién:** editor, administrador (según permisos del rol).

## 4.3 Crear un capítulo
- **Pasos:** dentro del libro → «Nuevo capítulo» → nombre y descripción → «Guardar capítulo».
- **Qué es / para qué:** juntar las páginas de un mismo tema.
- **El sistema confirma:** «Capítulo creado correctamente». Vacío: «No existen páginas en este capítulo.»
- **Quién:** editor, administrador.

## 4.4 Reordenar un libro
- **Qué es / para qué:** dejar las páginas en el orden en que se hacen las cosas.
- **Pasos:** en el libro → «Ordenar» → arrastrar capítulos y páginas (o usar «Subir», «Bajar», «Mover al capítulo
  anterior», etc., sin arrastrar) → «Guardar nuevo orden». Con «Mostrar otros libros» se puede pasar contenido de un
  libro a otro.
- **El sistema confirma:** «Libro reordenado correctamente».
- **Quién:** editor, administrador.

## 4.5 Mover una página o un capítulo
- **Pasos:** abrir la página → «Mover» → buscar el destino → «Mover página» (o «Mover capítulo»; sus páginas se van
  con él).
- **Qué es / para qué:** corregir dónde quedó algo.
- **El sistema confirma:** «Página movida correctamente» / «Capítulo movido correctamente».
- **Cuidado:** al cambiar de lugar, la página pasa a regirse por los permisos del destino: «Un cambio de ubicación,
  propietario o permisos puede resultar en que este contenido sea accesible para aquellos que anteriormente no
  tuvieran acceso.»
- **Quién:** editor, administrador (necesita permiso de borrar en el origen y de crear en el destino).

## 4.6 Copiar una página, capítulo o libro
- **Qué es / para qué:** partir el manual del local nuevo desde el del local que ya funciona.
- **Pasos:** «Copiar» → elegir «Destino de la copia» → confirmar.
- **El sistema confirma:** «Página copiada a correctamente», «Capítulo copiado correctamente» o «Libro copiado
  correctamente».
- **Lo que la copia no trae** (el sistema lo avisa): «Los ajustes de permisos personalizados no serán copiados.» ·
  «Usted se convertirá en el dueño de todo el contenido copiado.» · «Los archivos adjuntos de la página no serán
  copiados.» · las imágenes no se duplican y siguen ligadas a la página original.
- **Quién:** editor, administrador.

## 4.7 Borrar una página, capítulo, libro o estante
- **Qué es / para qué:** sacar lo que ya no corre.
- **Pasos:** abrir el elemento → «Borrar» → leer el aviso → «Confirmar».
- **El sistema confirma:** «Página eliminada correctamente» (o capítulo, libro, estante). Lo borrado va a la papelera
  (Parte 7).
- **Los avisos antes de confirmar:**
  - Libro: «Esto borrará el libro con el nombre 'Local Centro', Todos las páginas y capítulos serán borrados.»
  - Capítulo: «También se eliminarán todas las páginas que existen dentro de este capítulo.»
  - Estante: «Los libros que contenga no se eliminarán.»
- **Qué pasa si…** la página es la página de inicio del manual: «No se puede borrar una página mientras esté
  configurada como página de inicio».
- **Quién:** quien tenga permiso de borrar ese contenido.

---

# Parte 5 · Historial y revisiones

## 5.1 Ver el historial de una página
- **Qué es / para qué:** saber quién cambió qué y cuándo.
- **Pasos:** abrir la página → «Revisiones».
- **El sistema confirma:** la lista «Revisiones de página» con número, «Creado por», «Fecha de revisión» y «Log de
  cambios». La más reciente dice «Versión actual».
- **Quién:** quien pueda ver la página [sin verificar: si hace falta un permiso adicional].

## 5.2 Ver una versión anterior y comparar
- **Pasos:** en una revisión, «Previsualizar» muestra la página como estaba; «Cambios» marca lo que se agregó y lo que
  se quitó respecto de la versión anterior [sin verificar: contra qué versión compara].
- **Qué es / para qué:** encontrar en qué momento desapareció un paso.
- **El sistema confirma:** se abre «Revisión #… Cambios».
- **Quién:** igual que 5.1.

## 5.3 Restaurar una versión
- **Qué es / para qué:** deshacer una edición equivocada.
- **Pasos:** en la revisión correcta → «Restaurar» → confirmar: «¿Está seguro de que desea restaurar esta revisión? El
  contenido actual de la página será reemplazado.»
- **El sistema confirma:** la página vuelve a ese contenido y el historial suma una revisión nueva que dice
  «Restaurado de #…». Nada se pierde: la versión equivocada también queda en el historial.
- **Quién:** editor, administrador (quien pueda editar la página).

## 5.4 Borrar una revisión
- **Pasos:** en la revisión → «Borrar» → «¿Está seguro de que desea eliminar esta revisión?».
- **Qué es / para qué:** quitar del historial una versión que nunca debió guardarse (por ejemplo, alguien pegó un dato
  personal o una clave).
- **El sistema confirma:** «Revisión eliminada correctamente». Si es la vigente: «No se puede eliminar la última
  revisión.»
- **Quién:** quien pueda borrar la página.

## 5.5 Límites del historial que conviene conocer
- El historial guarda hasta **100 revisiones por página**; al superarlas, el sistema borra solo las más antiguas
  (valor por omisión del software; Hefesto podría fijar otro [según diseño, aún no construido]).
- El historial **no es una firma ni una aprobación formal**: registra quién guardó, no quién autorizó.
- Solo las **páginas** tienen historial. Los cambios de nombre de libros y capítulos quedan en la actividad, no como
  versiones.

---

# Parte 6 · Los archivos que salen: exportar

## 6.1 Exportar una página, un capítulo o un libro
- **Qué es / para qué:** llevarse el procedimiento en un archivo para imprimirlo, mandarlo o guardarlo.
- **Pasos:** abrir la página, capítulo o libro → «Exportar» [sin verificar: ubicación del menú] → elegir el formato.
- **El sistema confirma:** el navegador descarga el archivo.
- **Quién:** quien tenga el permiso «Exportar contenido» en su rol. No se exportan estantes ni el manual completo de
  una vez: se exporta libro por libro.

## 6.2 Qué contiene cada archivo

| Opción en pantalla | Archivo | Qué trae | Para qué sirve |
|---|---|---|---|
| «Archivo PDF» | `.pdf` | El texto con formato y las imágenes. Según la documentación oficial, el resultado «a veces puede ser inexacto o carecer de ciertas características» frente a lo que se ve en pantalla. | Imprimir, colgar en el local, entregar en una fiscalización. |
| «Archivo web» | `.html` | Un solo archivo que se abre en cualquier navegador, con las imágenes incrustadas cuando es posible. Es el que mejor reproduce cómo se ve el contenido. | Guardar una copia fiel para leer sin conexión. |
| «Archivo Markdown» | `.md` | El texto con marcas simples. Si la página se escribió en el editor Markdown, sale el original; si no, se convierte y puede quedar algo de HTML mezclado. Las imágenes no van dentro del archivo [sin verificar: quedan como enlaces a la instancia]. | Llevar el contenido a otra herramienta. |
| «Archivo de texto» | `.txt` | Solo el texto, sin formato ni imágenes. | Copiar y pegar. |
| «ZIP portable» | `.zip` | Los datos del contenido más los archivos adjuntos y las imágenes. Se puede volver a cargar en otra instancia del mismo software con «Importar». | Mudar un libro entre instancias. |

**Lo que ninguna exportación trae:** las cuentas de las personas, los roles y permisos, ni la actividad. No está
confirmado que algún formato incluya el historial de revisiones o los comentarios [sin verificar]. Los adjuntos
solo viajan en el «ZIP portable». La documentación oficial es explícita: estas exportaciones **no son un respaldo**.

**Cuidado con lo que sale:** un archivo exportado ya no tiene permisos. Quien lo recibe lo lee completo.

## 6.3 Imprimir desde el navegador
- **Pasos:** abrir la página y usar la opción de imprimir del navegador.
- **Qué es / para qué:** alternativa rápida al PDF.
- **El sistema confirma:** las páginas están preparadas para verse bien al imprimir.
- **Quién:** todos los que pueden verla.

## 6.4 Importar un «ZIP portable»
- **Qué es / para qué:** traer un libro exportado desde otra instancia.
- **Pasos:** «Libros» → «Importar» → «Seleccione archivo ZIP a subir» → «Validar importación» → revisar → elegir
  «Ubicación de Importación» → «Ejecutar Importación».
- **El sistema confirma:** «Contenido importado correctamente». El ZIP subido se elimina al terminar.
- **Qué pasa si…** el archivo no sirve: «No se pudo leer el archivo ZIP.» · faltan permisos: «Le faltan los permisos
  necesarios para crear libros.»
- **Importante:** solo se importan «ZIP portable». No hay importación desde Word, Google Docs ni PDF: ese contenido se
  copia y pega.
- **Quién:** quien tenga el permiso «Importar contenido».

---

# Parte 7 · La papelera

## 7.1 Qué va a la papelera
Los estantes, libros, capítulos y páginas borrados. Los comentarios, adjuntos y revisiones borrados **no** pasan por
la papelera [sin verificar]: se van de inmediato.

## 7.2 Restaurar algo borrado
- **Qué es / para qué:** recuperar un libro eliminado por error.
- **Pasos:** «Ajustes» → «Mantenimiento» → «Abrir papelera de reciclaje» → buscar el elemento → «Restaurar» → confirmar.
- **El sistema confirma:** «Restaurados :count artículos desde la papelera de reciclaje.» (con el número). Vuelve a su
  lugar original, con lo que tenía dentro.
- **Qué pasa si…** se borró también el libro que lo contenía: «El padre de este elemento también ha sido eliminado.
  Estos permanecerán eliminados hasta que el padre también sea restaurado.» → usar «Restaurar superior».
- **Quién:** solo quien tiene acceso a «Ajustes» y a todos los permisos de contenido [sin verificar: permisos
  exactos]. Un editor **no** puede recuperar lo que borró: se lo pide al administrador. La papelera muestra todo, sin
  filtrar por permisos.

## 7.3 Eliminar para siempre
- **Pasos:** en la papelera → «Eliminar permanentemente» sobre un elemento, o «Vaciar papelera de reciclaje».
- **Qué es / para qué:** borrar de verdad (por ejemplo, tras una solicitud de borrado de datos).
- **El sistema confirma:** antes pregunta: «Esta acción eliminará permanentemente este elemento del sistema, junto con
  los elementos secundarios listados a continuación, y no podrá restaurar este contenido de nuevo.» Después:
  «Eliminados :count artículos de la papelera de reciclaje.»
- **Quién:** igual que 7.2.

## 7.4 Cuánto dura
Por omisión del software, lo que lleva **30 días** en la papelera queda disponible para eliminarse solo. Hefesto
podría fijar otro valor [según diseño, aún no construido]. Después de eso, lo único que queda es el respaldo
[según diseño, aún no construido], y recuperar desde ahí no es una acción de la pyme.

---

# Parte 8 · Administrar (al final, porque es lo que menos se hace)

> **Antes de leer esta parte.** En el diseño de Hefesto, el administrador técnico de cada instancia lo conserva
> Hefesto y la pyme recibe «el rol más alto que no sea de sistema» [según diseño, aún no construido]. En este
> software, casi todo lo de esta parte (usuarios, roles, papelera, registro de auditoría, apariencia) depende de
> permisos de sistema. **Qué tareas de la Parte 8 hará la pyme directamente y cuáles pedirá a Hefesto aún no está
> definido.** Aquí se describen como funcionan en el producto.

## 8.1 Dar acceso a una persona
- **Qué es / para qué:** que Camila pueda entrar.
- **Pasos (según diseño):** Rosa asigna a Camila al servicio desde su panel de Hefesto; la cuenta en el manual se crea
  cuando Camila entra por primera vez [según diseño, aún no construido].
- **Pasos (en el producto):** «Ajustes» → «Usuarios» → «Agregar nuevo usuario» → nombre y correo → elegir «Roles de
  usuario» → marcar «Enviar un correo electrónico de invitación» (o fijar una contraseña) → «Guardar».
- **El sistema confirma:** «Usuario creado correctamente». La persona recibe el correo «¡Has sido invitado a unirte a
  …!» con el botón «Establecer contraseña de la cuenta».
- **Qué pasa si…** el correo no sale: «No se pudo crear el usuario porque no se pudo enviar el correo de invitación» ·
  la invitación venció: «Este enlace de invitación ha expirado. Puede resetear la contraseña de su cuenta como
  alternativa.»
- **Quién:** quien tenga «Gestionar usuarios».

## 8.2 Elegir el rol de cada persona
- **Qué es / para qué:** decidir quién lee y quién escribe.
- **Roles que trae el software** (sus nombres vienen en inglés y se pueden cambiar): «Admin» (todo), «Editor» (crea y
  edita contenido), «Viewer» (solo lee).
- **Pasos:** «Ajustes» → «Usuarios» → abrir a la persona → «Roles de usuario» → marcar → «Guardar».
- **El sistema confirma:** «Usuario actualizado correctamente». Si una persona tiene varios roles, suma lo que permite
  cada uno.
- **Quién:** quien tenga «Gestionar usuarios».

## 8.3 Crear un rol a medida
- **Qué es / para qué:** por ejemplo «Jefes de local»: editan los libros de operación, pero no ven «Personas».
- **Pasos:** «Ajustes» → «Roles» → «Crear nuevo rol» → «Nombre de rol», «Descripción corta de rol» → marcar «Permisos
  de sistema» (entre ellos «Exportar contenido», «Importar contenido», «Administrar plantillas», «Recibir y gestionar
  notificaciones») y «Permisos de contenido» (para estantes, libros, capítulos, páginas, imágenes, adjuntos y
  comentarios, con alcance «Todo» o «Propio») → «Guardar rol».
- **El sistema confirma:** «Rol creado correctamente».
- **Advertencia del propio sistema:** sobre «Gestionar usuarios», «Gestionar roles y permisos de roles» y «Gestionar
  ajustes de la aplicación»: «el acceso a cualquiera de los tres permisos anteriores puede permitir a un usuario
  alterar sus propios privilegios o los privilegios de otros en el sistema. Sólo asignar roles con estos permisos a
  usuarios de confianza.»
- **Quién:** quien tenga «Gestionar roles y permisos de roles».

## 8.4 Exigir verificación en dos pasos a un rol
- **Pasos:** «Ajustes» → «Roles» → abrir el rol → marcar «Requiere autenticación en dos pasos» → «Guardar rol».
- **Qué es / para qué:** obligar a quienes administran a usar un segundo paso.
- **El sistema confirma:** «Rol actualizado correctamente». Quien no la tenga configurada ve al entrar: «No se han
  encontrado métodos de autenticación en dos pasos para tu cuenta. Tendrás que configurar al menos un método antes de
  obtener acceso.»
- **Si alguien pierde el teléfono:** en su ficha de usuario → «Restablecer métodos de autenticación en dos pasos» →
  «Métodos de autenticación en dos pasos restablecidos».
- **Quién:** administrador.

## 8.5 Restringir un libro, capítulo o página
- **Qué es / para qué:** que el libro «Personas» (turnos, contactos de emergencia) lo vea solo Rosa.
- **Pasos:**
  1. Abrir el libro → «Permisos».
  2. En «Reemplazar permisos para el rol», elegir el rol y marcar qué puede hacer (ver, crear, editar, borrar
     [sin verificar: nombres exactos de las columnas]).
  3. En «Todos los demás», desmarcar «Heredar valores por defecto» y dejar sin marcar lo que no corresponde.
  4. «Guardar permisos».
- **El sistema confirma:** «Permisos del libro actualizados». En el libro aparece «Permisos de libro activos».
- **Cómo se heredan:** «Los permisos establecidos en los libros se aplicarán a sus capítulos y páginas, a menos que
  tengan sus propios permisos definidos.» Lo más específico manda: una regla en la página pesa más que la del libro, y
  esta más que la del rol.
- **Qué ve quien no tiene permiso:** la página no aparece en listas ni búsquedas. Si entra por un enlace directo: «Lo
  sentimos, la página a la que intenta acceder no pudo ser encontrada.» y «Si esperaba que esta página existiera,
  puede que no tenga permiso para verla.»
- **Quién:** quien tenga «Gestionar todos los permisos de libros, capítulos y páginas», o «Gestionar permisos en
  libros, capítulos y páginas propias» si es dueño del contenido.

## 8.6 Los permisos de un estante no bajan solos
- **Qué es / para qué:** evitar el error más común.
- **Lo que ocurre:** «Los permisos en los estantes no se aplican automáticamente a los libros que contengan. Esto se
  debe a que un libro puede existir en múltiples estantes.»
- **Pasos:** en el estante → «Permisos» → guardar → «Copiar permisos a los libros» → «Copiar permisos».
- **El sistema confirma:** «Permisos del estante copiados a :count libros».
- **Importante:** un libro que se agregue después al estante **no** recibe esos permisos: hay que copiarlos de nuevo.
- **Quién:** igual que 8.5.

## 8.7 Cambiar el dueño de un contenido
- **Qué es / para qué:** cada elemento tiene un «Propietario» (se ve como «Propiedad de …»). Importa cuando un rol solo
  puede editar lo «Propio».
- **Pasos:** en «Permisos» del elemento → campo «Propietario» → elegir a otra persona → «Guardar permisos».
- **El sistema confirma:** la página muestra «Propiedad de Ignacio Pardo».
- **Quién:** igual que 8.5.

## 8.8 Eliminar a una persona y qué pasa con lo que escribió
- **Qué es / para qué:** Hernán deja la empresa.
- **Pasos:**
  1. «Ajustes» → «Usuarios» → abrir a Hernán → «Borrar usuario».
  2. El sistema avisa: «Se borrará completamente el usuario con el nombre 'Hernán Vidal' del sistema.»
  3. En «Cambiar propietario», elegir a Ignacio: «Seleccione un usuario aquí si desea que otro usuario se convierta en
     el dueño de todos los elementos que actualmente son propiedad de este usuario.»
  4. Confirmar: «¿Está seguro que desea borrar este usuario?».
- **El sistema confirma:** «Usuario eliminado correctamente».
- **Qué pasa con lo que escribió:**
  - **Sus páginas, imágenes y revisiones se quedan.** No se borra contenido.
  - **La propiedad** pasa a quien se eligió. Si no se elige a nadie, el contenido queda sin dueño
    [sin verificar: cómo se muestra].
  - **La autoría histórica** («Creado por», «Actualizado por», las revisiones) deja de mostrar su nombre y pasa a
    mostrarse como «Usuario borrado» [sin verificar: el texto existe en el idioma; no se confirmó en qué pantallas
    aparece ni si se aplica a todas].
  - **Lo que no se limpia solo:** su nombre escrito dentro del texto de una página («Responsable: Hernán Vidal»), en
    el registro de cambios de revisiones anteriores o en comentarios. Eso se corrige a mano (tarea 9.3).
- **Qué pasa si…** es el único administrador: «No se puede borrar el único administrador».
- **Con ingreso por cuenta Hefesto:** quitarle el acceso en el panel de Hefesto debería impedirle entrar
  [según diseño, aún no construido], pero su cuenta dentro del manual sigue existiendo hasta que se elimine como se
  describe aquí.
- **Quién:** quien tenga «Gestionar usuarios».

## 8.9 Revisar el registro de auditoría
- **Qué es / para qué:** ver qué se hizo en el manual y quién lo hizo.
- **Pasos:** «Ajustes» → «Registro de auditoría» → filtrar con «Filtro de eventos», «Rango de fecha desde» y «Rango de
  fecha hasta».
- **El sistema confirma:** una tabla con «Usuario», «Evento», «Elemento o detalle relacionados», «Dirección IP» y
  «Fecha de la actividad». Registra, entre otros: ingresos, páginas creadas, actualizadas y eliminadas, permisos
  actualizados, usuarios creados y eliminados, y lo restaurado o eliminado de la papelera.
- **Importante:** «Esta lista no está filtrada»: muestra toda la actividad, sin aplicar permisos de contenido. Guarda
  la dirección IP completa de cada acción, salvo que Hefesto la configure recortada [según diseño, aún no construido].
- **Quién:** solo administración [sin verificar: permisos exactos].

## 8.10 Poner el nombre, el logo y los colores de la empresa
- **Pasos:** «Ajustes» → «Personalización» → «Nombre de la aplicación», «Logo de la aplicación», «Icono de la
  aplicación», «Color principal», «Página de inicio» → «Guardar ajustes».
- **Qué es / para qué:** que el manual diga «Manual La Espiga» y se reconozca como propio.
- **El sistema confirma:** «Configuración actualizada correctamente».
- **Quién:** quien tenga «Gestionar ajustes de la aplicación».

## 8.11 Ajustes de seguridad que no se deben abrir
- «Permitir acceso público» (deja ver el contenido sin iniciar sesión) y «Habilitar registro» (deja que cualquiera se
  cree una cuenta) quedan **desactivados** [según diseño, aún no construido]. Activarlos expone el manual de la
  empresa a internet.
- «Deshabilitar comentarios» apaga los comentarios en todas las páginas; «Los comentarios existentes no se muestran».
- **Quién:** quien tenga «Gestionar ajustes de la aplicación».

---

# Parte 9 · Datos personales (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027)

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y en este servicio ya estamos preparados para ella.

**Quién responde.** La pyme es la responsable de los datos de sus trabajadores que están en el manual; Hefesto opera
el servicio por encargo de la pyme. Una persona que quiere saber qué datos suyos hay, corregirlos o que se borren **se
lo pide a la pyme** (a Rosa), no a Hefesto. En el diseño, Rosa gestiona esa solicitud desde su panel de Hefesto y
Hefesto la asiste [según diseño, aún no construido]. Lo que sigue es lo que el producto permite hoy, hecho a mano.

**Qué datos de una persona guarda el manual:** nombre, correo, contraseña (cifrada, si se usa ese ingreso), foto de
perfil, idioma y preferencias; lo que escribió (páginas, revisiones, comentarios, archivos subidos); y su actividad
con fecha y dirección IP. Además, lo que otros hayan escrito sobre ella dentro de las páginas.

## 9.1 Pedir acceso a los datos propios
- **Qué es / para qué:** Hernán quiere saber qué hay de él.
- **Lo que puede ver él mismo:** «Mi cuenta» → «Detalles del perfil» (nombre, correo, foto) y «Ver perfil público»,
  que lista su «Contenido creado». Con el buscador, las opciones «Creadas por mí», «Actualizadas por mí» y «De mi
  propiedad».
- **Lo que le entrega la administradora:** su actividad, buscándolo en el «Registro de auditoría»
  [sin verificar: si se puede filtrar por persona o hay que revisar por fechas], y las páginas donde aparece su
  nombre, buscándolo en el buscador general.
- **El sistema confirma:** no hay mensaje: **no existe un botón «descargar mis datos»**. La respuesta se arma a mano
  con esas pantallas y, si hace falta, exportando las páginas (Parte 6).
- **Quién:** la persona, para lo suyo; el administrador, para el resto.

## 9.2 Corregir datos propios
- **Pasos:** «Mi cuenta» → «Detalles del perfil» → cambiar nombre o foto → guardar.
- **Qué pasa si…** no puede cambiar el correo: «Lamentablemente no tiene permiso para cambiar su dirección de correo
  electrónico. Si desea cambiar esto, necesitará pedir a un administrador que lo cambie por usted.» Con ingreso por
  cuenta Hefesto, el correo se corrige en la cuenta Hefesto [según diseño, aún no construido].
- **Quién:** cada persona; el administrador en «Ajustes» → «Usuarios» → «Editar usuario».

## 9.3 Pedir el borrado
- **Qué es / para qué:** Hernán pide que se eliminen sus datos.
- **Paso 1 — la cuenta.** La elimina la administradora (tarea 8.8) o la propia persona: «Mi cuenta» → «Eliminar
  cuenta» → «Eliminar mi cuenta» [sin verificar: si esta opción está disponible para todos los roles]. El sistema lo
  dice sin rodeos: «Esto eliminará completamente su cuenta de usuario del sistema. No podrá recuperar esta cuenta o
  revertir esta acción. El contenido que ha creado, como páginas creadas e imágenes subidas, permanecerá.»
- **Paso 2 — lo que queda y hay que revisar a mano:**
  1. Buscar su nombre en el buscador y editar las páginas donde aparece.
  2. Las versiones anteriores de esas páginas siguen teniendo el nombre: borrar esas revisiones (tarea 5.4).
  3. Si hay páginas enteras sobre la persona, borrarlas y luego «Eliminar permanentemente» desde la papelera (7.3).
  4. Comentarios suyos o que la nombran: borrarlos uno por uno.
- **Lo que la pyme no puede borrar desde la pantalla:** las líneas del «Registro de auditoría» (no tiene opción de
  borrado [sin verificar]) y las copias de respaldo, que se eliminan por vencimiento [según diseño, aún no
  construido]. Eso se le informa a la persona tal cual.
- **Lo que no corresponde borrar:** los procedimientos de la empresa que la persona escribió como parte de su trabajo
  son contenido de la empresa; se le quita la autoría (al eliminar la cuenta) y el nombre donde aparezca.
- **El sistema confirma:** «Usuario eliminado correctamente»; por cada paso manual, su propio mensaje. **No hay una
  constancia única de «borrado completo»**: la pyme deja registro de lo que hizo.
- **Quién:** la persona lo pide; la administradora lo ejecuta.

## 9.4 Recomendación de uso
El manual es para procedimientos, no para fichas de personas. No escribir en él RUT, datos de salud, sueldos, claves
ni datos de clientes. Si un procedimiento necesita nombrar a alguien, mejor nombrar el cargo («jefe de local») que a
la persona.

---

# Parte 10 · Lo que el sistema hace solo

- **Guarda borradores** mientras se escribe («Borrador guardado»).
- **Avisa** si otra persona está editando la misma página.
- **Guarda una revisión** cada vez que se guarda una página.
- **Actualiza los enlaces internos** cuando una página cambia de nombre o de lugar; queda como revisión
  «Actualización automática de enlaces internos».
- **Envía correos** a quienes están suscritos, si el correo está configurado.
- **Limpia** revisiones sobre el límite (100 por página) y elementos antiguos de la papelera (30 días), según los
  valores por omisión del software.
- **Registra la actividad** en el registro de auditoría.
- **Respalda** todos los días y prueba la recuperación cada semana [según diseño, aún no construido].
- **Aplica actualizaciones** del software, con aviso previo [según diseño, aún no construido].

---

# Parte 11 · Resumen de «qué pasa si…»

| Situación | Qué ocurre |
|---|---|
| Busco algo y no aparece | O no existe, o no tengo permiso de verlo: las búsquedas ocultan lo restringido sin avisar. |
| Abro un enlace que me mandaron y dice «no pudo ser encontrada» | Puede existir y que no tenga permiso: «Si esperaba que esta página existiera, puede que no tenga permiso para verla.» |
| Dos personas editan a la vez | Solo hay un aviso. Gana quien guarda último; lo pisado se recupera en «Revisiones». |
| Se me cerró el navegador escribiendo | Al volver a editar está el borrador guardado. |
| Borré una página por error | Está en la papelera; la restaura el administrador. |
| Borré un libro completo | Vuelve desde la papelera con sus capítulos y páginas. |
| Alguien borró una sección al editar | «Revisiones» → «Restaurar». |
| Agregué un libro a un estante restringido | El libro **no** queda restringido: hay que copiarle los permisos. |
| Copié una página a otro libro | No se copian permisos ni adjuntos; las imágenes pueden no verse para otros. |
| Exporté un PDF y se ve distinto | Es una limitación conocida; probar «Archivo web» o imprimir desde el navegador. |
| No me llegan los avisos | Dependen del correo de la instancia y del permiso de notificaciones del rol. |
| Se va un trabajador | Se elimina la cuenta y se traspasa la propiedad; el contenido queda. |
| Se va la única administradora | No se puede borrar al único administrador; primero se nombra otro. |
| No hay internet en el local | El manual no funciona sin conexión. Tener impresos los procedimientos críticos. |
| La empresa deja de pagar o se da de baja | El servicio se detiene y hay un período para pedir la exportación antes del borrado; las fechas las fija el contrato [según diseño, aún no construido]. |

---

# Matriz de cobertura por rol

G = gestiona · V = ve o usa · — = sin acceso. Corresponde a los roles «Viewer», «Editor» y «Admin» que trae el
software [sin verificar: el detalle exacto de cada rol de fábrica]; se puede ajustar.

| Área | Lector | Editor | Administrador |
|---|---|---|---|
| Ingresar, perfil, modo oscuro, favoritos | V | V | V |
| Leer estantes, libros, capítulos, páginas | V (lo permitido) | V (lo permitido) | V (todo) |
| Buscar | V | V | V |
| Comentar | según rol | V | G |
| Suscribirse a cambios | según rol | V | V |
| Crear y editar páginas, adjuntos, imágenes | — | G | G |
| Crear libros y capítulos, ordenar, mover, copiar | — | G | G |
| Crear estantes | — | según rol | G |
| Ver historial de revisiones | V [sin verificar] | V | V |
| Restaurar y borrar revisiones | — | G | G |
| Exportar | según rol | según rol | G |
| Importar | — | según rol | G |
| Borrar contenido | — | G (lo permitido) | G |
| Papelera | — | — | G |
| Permisos por contenido | — | lo propio, según rol | G |
| Usuarios y roles | — | — | G (o Hefesto, por definir) |
| Registro de auditoría | — | — | G (o Hefesto, por definir) |
| Nombre, logo y colores | — | — | G (o Hefesto, por definir) |

---

# Manuales por rol

## Manual de la lectora — Camila
**Quién eres y qué vas a lograr.** Trabajas en el local y necesitas saber cómo se hace algo, ahora, sin preguntarle a
nadie. Tu parte del recorrido: entras, buscas «apertura», sigues los pasos.

Tu día, en orden:
1. **Entrar** desde el celular o el computador del local — 1.2.
2. **Buscar** lo que necesitas — 2.3; si salen muchas cosas, acotar — 2.4 y 2.5.
3. **Leer** y ubicarte en el libro — 2.1.
4. **Guardar como favorita** la página que usas todos los días — 2.6.
5. **Suscribirte** para saber cuándo cambia — 2.7.
6. **Avisar con un comentario** si un paso ya no es así — 2.8.
7. **Imprimir o exportar** si necesitas el papel (y tu rol lo permite) — 6.1 y 6.3.
8. De vez en cuando: tu cuenta, tu clave y la verificación en dos pasos — 1.3, 1.4, 2.9.
9. Tus datos: verlos, corregirlos, pedir el borrado — 9.1 a 9.3.

Lo que no puedes hacer: editar, borrar ni ver lo que está restringido para tu rol. Si no encuentras algo, puede que
exista y no tengas permiso: pregunta a tu jefatura.

## Manual del editor — Ignacio
**Quién eres y qué vas a lograr.** Sabes cómo se hacen las cosas y te toca dejarlas escritas y al día. Tu parte del
recorrido: escribes la apertura, la corriges cuando cambia la alarma y deshaces un error con el historial.

Tu día, en orden:
1. **Entrar y revisar qué cambió**: «Actividad reciente» y comentarios nuevos — 1.2, 2.2, 2.8.
2. **Antes de escribir, buscar** si ya existe — 2.3.
3. **Crear la página** en el libro y capítulo correctos, idealmente con plantilla — 3.1, 3.8.
4. **Adjuntar** la planilla y **poner fotos** — 3.5, 3.6.
5. **Actualizar** lo que cambió, anotando el porqué — 3.2.
6. **Etiquetar** — 3.7.
7. **Ordenar** el libro: capítulos, orden, mover, copiar — 4.3 a 4.6.
8. **Corregir errores** con el historial — 5.1 a 5.4.
9. **Sacar el archivo** cuando alguien lo pide en papel — 6.1, 6.2.
10. **Borrar** lo que ya no corre — 4.7 (si te equivocas, pídele a Rosa que lo restaure — 7.2).
11. Cuidados: borradores y edición simultánea — 3.3, 3.4; nada de claves ni datos personales en las páginas — 9.4.

## Manual de la administradora — Rosa
**Quién eres y qué vas a lograr.** Eres responsable de que el manual exista, de quién entra y de qué ve cada uno. No
escribes todo: ordenas, das acceso y respondes por los datos.

Tu trabajo, en el orden en que te pasa:
1. **Activar el servicio** — 1.1.
2. **Poner nombre y logo** — 8.10; revisar que el acceso público y el registro estén cerrados — 8.11.
3. **Armar la estructura**: estantes y libros — 4.1, 4.2.
4. **Dar acceso y roles** — 8.1, 8.2; crear un rol a medida si hace falta — 8.3; exigir dos pasos — 8.4.
5. **Restringir lo sensible** — 8.5, 8.6, 8.7.
6. **En la semana:** restaurar lo borrado por error — 7.2; exportar lo que pide un tercero — 6.1.
7. **Cuando alguien se va:** eliminar la cuenta y traspasar la propiedad — 8.8.
8. **Cuando alguien pide sus datos o su borrado** — 9.1 a 9.3.
9. **Cada cierto tiempo:** mirar el registro de auditoría — 8.9; vaciar la papelera si corresponde — 7.3.

---

# Cómo usar esto

## Para los manuales
- Uno por rol (los tres de arriba), cada uno con las tareas que cita, copiadas en ese orden.
- Cada manual abre con «quién eres y qué vas a lograr» y su trozo del recorrido del caso.
- Antes de publicar cualquier manual: levantar una instancia de prueba con datos ficticios, entrar con un usuario de
  cada rol, repetir cada tarea y **reemplazar cada «[sin verificar]» por lo que se vea en pantalla**.

## Para los guiones
- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema confirma»
  cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol.
