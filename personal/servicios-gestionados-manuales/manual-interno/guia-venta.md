# Manual interno — Guía de venta

> **Nota inicial.** Nada de esta guía se probó en vivo: no se levantó ninguna instancia. Las funciones descritas salen
> de la documentación oficial del software y de sus archivos de idioma en español; lo que no se pudo confirmar va
> marcado «[sin verificar]». **El servicio aún no está disponible**: la activación desde el panel, el ingreso con la
> cuenta Hefesto y los respaldos son diseño, y van marcados «[según diseño, aún no construido]». No hay precios
> definidos: donde haría falta uno dice «[precio por definir]». Los ejemplos de empresas y personas son ficticios.

## Qué es, en dos frases

«Manual interno» es un servicio de Hefesto para que una pyme tenga sus procedimientos, instructivos y políticas
escritos en un solo lugar, ordenados como una biblioteca (estantes, libros, capítulos, páginas), con buscador,
historial de cambios y control de quién lee y quién edita. Hefesto lo instala, lo mantiene y lo respalda
[según diseño, aún no construido]; la pyme solo escribe y consulta.

**Cómo se nombra el software:** en la ficha y en cualquier material, solo en texto y sin logo: «Funciona con
BookStack, software libre bajo licencia MIT. Hefesto no está afiliado a BookStack.» El nombre comercial es «Manual
interno».

---

## A qué pyme le sirve: tres perfiles

### 1. Comercio o gastronomía con más de un local y rotación de personal
*Ejemplo: una panadería y cafetería con dos locales y once trabajadores.*
Cada vez que entra alguien, el jefe de local repite la misma explicación: cómo se abre, cómo se cierra la caja, qué
se hace si falla el horno. Los dos locales hacen lo mismo de forma distinta. Le sirve porque escribe la apertura una
vez, el trabajador nuevo la busca desde el celular y, cuando algo cambia, se cambia en un solo lugar.

### 2. Taller o empresa de servicios técnicos
*Ejemplo: una empresa de mantención de climatización con seis técnicos en terreno.*
Los pasos de cada mantención, las medidas de seguridad y las fichas de los equipos están en carpetas, fotos y en la
memoria del técnico más antiguo. Le sirve porque junta los instructivos con sus fotos y planillas adjuntas, deja
registro de quién cambió qué, y puede imprimir un procedimiento en PDF cuando un cliente o un organismo se lo pide.

### 3. Oficina de servicios profesionales
*Ejemplo: una oficina contable de ocho personas, o una consulta dental con dos sillones.*
Tiene procesos administrativos que dependen de una persona: cómo se hace el cierre mensual de un cliente, cómo se
recibe a un paciente nuevo, qué se hace cuando alguien sale de vacaciones. Le sirve porque separa lo que ve todo el
equipo de lo que ve solo la jefatura, y porque el conocimiento deja de irse cuando alguien renuncia.

**A quién no le sirve todavía:** a una empresa de una o dos personas (no tiene a quién transmitirle nada), y a quien
necesita un sistema de gestión de calidad con aprobaciones formales y firmas (ver «Qué no hace»).

---

## El dolor que resuelve

- **«Solo Ignacio sabe cómo se hace.»** El conocimiento está en la cabeza de una persona, y cuando falta o se va, se
  pierde.
- **«Ya te lo mandé por WhatsApp.»** Las instrucciones están repartidas en audios, correos y un documento que nadie
  sabe si es el último.
- **«Cada vez que entra alguien pierdo una semana.»** La inducción se hace de palabra y cada jefatura la hace distinto.
- **«¿Quién cambió esto?»** No hay registro de qué decía antes un procedimiento ni de quién lo modificó.
- **«No quiero que todos vean todo.»** Una carpeta compartida no distingue bien entre lo que es para todos y lo que
  es para la jefatura.

Lo que el servicio **no** resuelve es que alguien se siente a escribir. Si la pyme no va a destinar tiempo a
redactar, el manual queda vacío. Hay que decirlo en la primera conversación.

---

## Cinco preguntas para detectar la necesidad

1. **«Si mañana falta la persona que abre el local (o hace el cierre, o atiende a tal cliente), ¿quién sabe hacerlo
   y dónde lo mira?»** — Busca dependencia de una persona.
2. **«¿Cuánto se demoran en dejar funcionando solo a un trabajador nuevo, y quién le enseña?»** — Mide el costo de la
   inducción de palabra.
3. **«Cuando cambia una forma de hacer algo, ¿cómo se enteran todos, y cómo saben cuál es la versión vigente?»** —
   Busca versiones sueltas.
4. **«¿Tienen procedimientos escritos hoy? ¿Dónde están, y cuándo fue la última vez que alguien los abrió?»** — Si
   existen y nadie los abre, el problema es encontrarlos; si no existen, el problema es escribirlos (y ahí hay que
   ser franco sobre el esfuerzo).
5. **«¿Hay información que solo debería ver la jefatura?»** — Detecta la necesidad de permisos, y también si quieren
   guardar datos personales que no conviene poner ahí.

Señal de que **no** es para ellos ahora: responden que nadie tiene tiempo de escribir y no hay quien se haga cargo.

---

## Demostración de cinco minutos

**Antes de empezar.** Hace falta una instancia de demostración con datos ficticios, ya cargada con el estante
«Operación de locales», el libro «Local Centro» y la página «Apertura del local», más tres usuarios: Rosa
(administradora), Ignacio (editor) y Camila (lectora). **Esa instancia aún no existe** y la demostración nunca se ha
ensayado: antes de mostrarla a un cliente hay que repetirla completa y corregir cualquier nombre de botón que no
coincida con este guion. Nunca demostrar con datos de un cliente real.

| Minuto | Qué haces | Qué dices |
|---|---|---|
| 0:00–0:40 | Entras como **Camila** (lectora). En el buscador escribes «apertura» y abres «Apertura del local». | «Es lunes, Camila empieza hoy y abre sola. No llama a nadie: busca y lee.» |
| 0:40–1:20 | Muestras la página: pasos numerados, una foto, la planilla adjunta. Arriba, la ruta estante › libro › capítulo. Pulsas «Añadir a favoritos». | «Está ordenado como una biblioteca. Lo que usa todos los días lo deja a mano.» |
| 1:20–2:30 | Sales y entras como **Ignacio** (editor). Abres la misma página → «Editar». Cambias el paso de la alarma, anotas en el registro de cambios «Nuevo código de zona» y pulsas «Guardar página». Aparece «Página actualizada correctamente». | «Cambió la alarma. Ignacio lo corrige en un solo lugar y deja escrito qué cambió.» |
| 2:30–3:20 | Abres «Revisiones». Muestras la lista con quién y cuándo. Abres «Cambios» en la última. Pulsas «Restaurar» en la anterior y confirmas. | «Aquí queda todo lo que se ha cambiado. Si alguien se equivoca, se vuelve atrás.» |
| 3:20–4:00 | En el capítulo, «Exportar» → «Archivo PDF». Abres el archivo descargado. | «Si la mutual o un cliente lo pide en papel, sale en un archivo.» |
| 4:00–4:40 | Entras como **Rosa**. En el libro «Personas» abres «Permisos» y muestras que solo su rol lo ve. Vuelves como Camila y buscas «turnos»: no aparece. | «Lo que es de la jefatura no lo ve el resto, ni siquiera en el buscador.» |
| 4:40–5:00 | Cierras. | «Ustedes escriben y consultan. La instalación, las actualizaciones y los respaldos son tarea nuestra.» *(Decir que esto último es el diseño del servicio y que aún no está disponible.)* |

Si queda un minuto: borrar una página como Ignacio y restaurarla como Rosa desde la papelera.

**Qué no mostrar ni prometer en la demo:** el ingreso con la cuenta Hefesto, la activación en un clic ni un panel de
respaldos, porque no existen todavía.

---

## Objeciones y respuestas honestas

**«Ya tenemos todo en Google Drive / en una carpeta compartida.»**
Sirve para guardar archivos. Lo que suele fallar es encontrar el procedimiento vigente entre varias copias, y saber
qué cambió. Aquí cada procedimiento es una sola página con su historial. Si en su carpeta ya encuentran todo rápido y
nadie duda de cuál es la última versión, no necesitan cambiar.

**«Nadie va a escribir esto.»**
Es el riesgo real, y el servicio no lo resuelve solo. Funciona cuando hay una persona a cargo y se parte por tres o
cuatro procedimientos que duelen (apertura, cierre de caja, qué hacer si falla tal equipo). Hefesto puede ofrecer
ayuda para la carga inicial como trabajo aparte [precio por definir]; no viene incluida por defecto.

**«Es software libre: ¿por qué pagar si es gratis?»**
El software no cuesta. Lo que se paga es que alguien lo instale, lo mantenga actualizado, lo respalde y responda
cuando falla [según diseño, aún no construido]. Si tienen quién haga eso, pueden instalarlo por su cuenta: la
licencia MIT lo permite y no le vamos a decir lo contrario.

**«¿Y si después nos queremos ir?»**
El contenido es suyo. Se puede sacar libro por libro en PDF, en archivo web, en Markdown o en un ZIP que se carga en
otra instalación del mismo software. Lo que no sale en esos archivos son las cuentas, los permisos y, hasta donde se
pudo confirmar, el historial [sin verificar]. No hay un botón que exporte todo el manual de una vez: es por libro.

**«¿Dónde quedan nuestros datos?»**
En una instalación exclusiva de su empresa, no compartida con otros clientes [según diseño, aún no construido]. En
qué país está el servidor y el respaldo es un dato que aún está pendiente de confirmar; no se debe afirmar nada hasta
tenerlo.

**«¿Sirve para nuestra certificación / para una fiscalización?»**
Sirve para tener los procedimientos escritos, ordenados y con historial, y para entregarlos en PDF. No es un sistema
de gestión de calidad: no tiene flujo de aprobación, ni firma, ni control de que cada trabajador leyó. No garantiza
el cumplimiento de ninguna norma.

**«¿Funciona en el celular?»**
Se usa desde el navegador del teléfono; no hay aplicación propia [sin verificar: comodidad real en pantallas chicas,
no se probó]. Necesita conexión: sin internet no abre.

**«¿Podemos guardar ahí las claves, o las fichas del personal?»**
No conviene. No es un gestor de contraseñas ni un sistema de recursos humanos. Las claves van en un gestor de claves;
los datos sensibles de personas, fuera del manual.

**«¿Qué pasa si se cae?»**
No se promete un porcentaje de disponibilidad. El diseño contempla respaldo diario y prueba de recuperación semanal
[según diseño, aún no construido]. Para lo crítico (cómo cortar el gas, a quién llamar), recomendar siempre una copia
impresa en el local.

---

## Qué NO hace (limitaciones reales)

**Del producto:**
- **No tiene aprobación formal ni firma.** El historial dice quién guardó, no quién autorizó. No hay estados
  «borrador / en revisión / aprobado» más allá del borrador personal de quien escribe.
- **No registra quién leyó qué.** No hay «acuso de lectura» ni seguimiento de inducción.
- **No permite escribir a dos manos al mismo tiempo.** Avisa que otra persona está editando; si ambos guardan, queda
  lo del último.
- **No importa documentos de Word, Google Docs ni PDF.** El contenido existente se copia y pega. Solo importa su
  propio formato ZIP.
- **Las exportaciones no son un respaldo** (lo dice la documentación oficial) y el PDF puede salir distinto de lo que
  se ve en pantalla.
- **No se exporta todo de una vez**: libro por libro.
- **El historial tiene tope**: por omisión, 100 versiones por página; las más antiguas se eliminan solas.
- **La papelera tiene plazo**: por omisión, 30 días; y solo la abre la administración.
- **Los permisos de un estante no bajan solos a sus libros.** Es la confusión más frecuente y puede dejar a la vista
  un libro que se creía restringido.
- **No está confirmado que busque dentro de los archivos adjuntos** [sin verificar].
- **Los avisos son solo por correo.** No hay avisos por WhatsApp ni notificaciones en el teléfono.
- **No funciona sin conexión** y no tiene aplicación móvil propia.
- **No trae cursos, evaluaciones ni videos alojados.** No es una plataforma de capacitación.
- **No tiene inteligencia artificial**: no responde preguntas ni resume; busca palabras.
- **Datos personales:** no hay un botón para «descargar mis datos» ni para «borrar todo lo de una persona». Eliminar
  una cuenta deja el contenido que escribió; su nombre dentro de textos, versiones antiguas y comentarios se limpia a
  mano, y el registro de actividad no se puede editar desde la pantalla [sin verificar].

**Del servicio, hoy:**
- **No está disponible para contratar.** Activación desde el panel, ingreso con cuenta Hefesto y respaldos son
  diseño [según diseño, aún no construido].
- **No incluye escribir los procedimientos del cliente.**
- **No incluye dominio propio** de la empresa en la primera etapa [según diseño, aún no construido].
- **El envío de correo** (invitaciones, avisos de cambios, recuperación de clave) no está definido en el diseño; sin
  él, esas funciones no operan.
- **Qué podrá administrar la pyme por sí misma** (usuarios, roles, papelera, registro de actividad) y qué deberá
  pedir a Hefesto tampoco está definido: el diseño reserva la administración técnica a Hefesto.

---

## Contra qué se compara

| Alternativa | En qué gana la alternativa | En qué gana «Manual interno» | Cuándo recomendar la alternativa |
|---|---|---|---|
| **Carpeta compartida con documentos** (Drive, OneDrive) | Ya la tienen, todos la conocen, permite escribir a dos manos, abre Word y planillas. | Una sola versión por procedimiento, estructura fija, buscador sobre el texto, historial legible, permisos por libro. | Pocos documentos y un equipo que ya los encuentra sin problema. |
| **Notion y herramientas similares** | Más flexibles (tablas, tableros, bases de datos), edición simultánea, aplicación móvil. | Estructura simple que no hay que diseñar, instalación exclusiva de la empresa, contenido exportable, software libre. | Equipos que además quieren gestionar tareas y proyectos en la misma herramienta. |
| **Confluence y wikis corporativas** | Flujos, integraciones y funciones para equipos grandes. | Mucho más simple de aprender para alguien que no es de oficina. | Empresas con área de sistemas y procesos formales. |
| **WhatsApp, audios y papel** | Cero esfuerzo, todos lo usan. | Se encuentra, no se pierde, tiene una versión vigente. | Nunca como reemplazo; sí como complemento (el aviso va por WhatsApp, el procedimiento vive en el manual). |
| **Instalarlo por cuenta propia** | No paga servicio; control total. | No tienen que instalar, actualizar ni respaldar [según diseño, aún no construido]. | Empresas con alguien técnico que se haga cargo de verdad. |
| **Un sistema de gestión de calidad** | Aprobaciones, firmas, control documental exigido por normas. | Costo y complejidad mucho menores. | Cuando la certificación exige control documental formal. |

No comparar por precio: no hay precios definidos [precio por definir]. No afirmar nada sobre los precios o
condiciones de terceros sin revisarlos ese día.

---

## Frases que sí y que no

**Sí:** «un lugar único para sus procedimientos» · «con historial de cambios» · «ustedes deciden quién ve cada libro»
· «funciona con BookStack, software libre bajo licencia MIT; Hefesto no está afiliado a BookStack» · «aún no está
disponible».

**No:** «nunca más perderá información» · «cumple la norma tal» · «disponible siempre» · «sus datos están en Chile»
(no confirmado) · «incluye respaldo» (aún no construido) · cualquier precio, plazo legal o porcentaje de
disponibilidad · el logo del software.
