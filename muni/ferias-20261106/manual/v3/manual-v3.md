# Ferias de Graneros — Manual de usuario, versión 3 (borrador)

**Sistema de venta de puestos de ferias municipales · Municipalidad de Graneros**

*Borrador del 8 de noviembre de 2026, con capturas del entorno de pruebas. Reemplaza a la versión 2. Está escrito para quien usa el sistema, tarea por tarea. Sigue siendo borrador porque nada de lo nuevo se probó todavía con una cuenta real de funcionario en producción; los puntos por confirmar están marcados en el texto y en `pendientes.md`.*

## Cómo leer este manual

**Importante: qué ya está en uso y qué no.** La versión 2 de este manual etiquetó como «en producción» funciones que en ese momento no estaban publicadas. Esta versión usa solo las etiquetas de la tabla, tomadas de los informes de despliegue del 7 y 8 de noviembre de 2026 (informe de cierre y registros de despliegue).

| Etiqueta | Significa |
|---|---|
| **[En producción, verificado el 7-nov]** | Publicada y comprobada en vivo el 7 de noviembre de 2026 (formulario público y API de inscripciones). Son las tareas 2.1 a 2.3. |
| **[En producción desde el 8-nov]** | Publicada en producción el 8 de noviembre. Los informes la dan por publicada, no por probada con una cuenta real de funcionario: los pasos y mensajes de este manual salen del código y de pruebas en un entorno de ensayo. |
| **[En producción desde el 8-nov · funciones del servidor activas]** | Como la anterior, y además necesita las funciones del servidor: el plan Blaze está activo y las 10 funciones están publicadas y encendidas en el panel el 8 de noviembre. Falta comprobar App Check con un navegador real. |
| **[Publicada el 8-nov · apagada]** | Está publicada pero apagada: hoy no cambia nada para el funcionario (venta validada en el servidor, exigencia del segundo factor). |
| **[Publicada el 8-nov · no operativa hoy]** | Está publicada, pero el panel de producción todavía trabaja con la sesión de Firebase y estas pantallas exigen la sesión de la API municipal (modo «sanctum», que además obliga a tener segundo factor). Hoy muestran el aviso «La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.» |
| **[En producción desde el 7-nov · por comandos del equipo técnico]** | La API ya lo trae en producción (7-nov), pero el panel no tiene pantalla: lo hace el equipo técnico con comandos. |

Las funciones base que ya usaban los funcionarios antes de noviembre (Dashboard, historial, venta de puestos, códigos de autorización, gestión de usuarios) se describen aquí con lo que cambia en la versión de noviembre; **su comportamiento actual no se volvió a verificar en vivo el 7-nov**.

**Elenco ficticio.** Todos los nombres, RUT (99.xxx.xxx) y correos (`@ejemplo.invalid`) de este manual son inventados:

- **Marta Olivares**, administradora de Fomento Productivo.
- **Tomás Rivera**, superadmin.
- **Nicolás Sepúlveda**, administrador al que le falta el permiso «Gestión de Ferias».
- **Paula Fuentes**, vendedora de terreno.
- **Rodrigo Valdés**, alcalde (solo lectura).
- **Carlos Mena**, vecino de Rengo que se inscribe.
- **Rosa Aguirre**, vecina de Graneros que intenta inscribirse.

**Cómo está armada cada tarea.** *Qué es* · *Pasos* · *El sistema confirma* (mensajes tal como salen en pantalla, tomados del código; los del formulario público se vieron en vivo en producción el 7-nov, y varios más aparecen en las capturas del entorno de pruebas) · *Quién puede*.

**Figuras: capturas e ilustraciones.** Todas las imágenes usan datos **ficticios** (RUT 99.xxx.xxx, correos `@ejemplo.invalid`) y salen de un entorno de pruebas, nunca de producción. Hay tres clases, y cada leyenda dice cuál es:

- **Captura real del entorno de pruebas:** la pantalla tal como la muestra el panel, con datos de ensayo.
- **Captura del entorno de pruebas con respuestas de la API simuladas:** la pantalla es la real, pero la API de ferias (o un servicio de Firebase) no está en el entorno de pruebas y sus respuestas se simularon con datos ficticios. Las pantallas de citas de pago y de formularios, el reporte y la clave del segundo factor son de esta clase.
- **Ilustración esquemática:** dibujo hecho para el manual, no es una captura. Se usa solo para los correos, que genera la API de ferias y no están en el entorno de pruebas; los textos salen del código de la API.

El panel de acceso y las pantallas del segundo factor son siempre oscuras; el resto está en tema claro. Las capturas son de escritorio (1366×768), salvo el formulario público, que también se muestra en celular.

---

## 1. Resumen de la versión de noviembre

| Novedad | Estado | Tarea |
|---|---|---|
| Inscripción pública solo para personas de fuera de Graneros, con comuna autocompletada | [En producción, verificado el 7-nov] | 2.1 |
| Confirmar la inscripción desde el correo | [En producción, verificado el 7-nov] | 2.2 |
| Formulario temporal (sin feria), creado por el equipo técnico con comandos | [En producción, verificado el 7-nov] | 2.3 |
| Pantalla «Formularios» del panel, con campos dinámicos y vinculación a una feria | [Publicada el 8-nov · no operativa hoy] | 3.1 y 3.2 |
| Matriz final de 3 columnas y «Cargar matriz oficial» con versiones | [En producción desde el 8-nov] | 4.1 y 4.2 |
| Equivalencias de procedencia («Otra Comuna» cobra como Público General) | [En producción desde el 8-nov · funciones del servidor activas] | 4.3 |
| Sectores editables y plantillas de feria | [En producción desde el 8-nov · funciones del servidor activas] | 4.4 y 4.8 |
| Textos del formulario y correos por feria | [En producción desde el 7-nov · por comandos del equipo técnico] | 4.5 |
| Lista de ferias por pestañas, feria activa distinta de formulario abierto, agenda de pago | [En producción desde el 8-nov] | 4.6 y 4.7 |
| Inscritos: revisar, asignar puesto, RUT completo con motivo | [En producción desde el 8-nov] | 4.9 |
| **Citas de pago:** fechas con cupo, asignación automática y reasignación | [Publicada el 8-nov · no operativa hoy] | 4.10 |
| Reportes y exportación | [En producción desde el 8-nov · funciones del servidor activas] | 5.1 |
| Bitácora con búsqueda | [En producción desde el 8-nov · funciones del servidor activas] | 5.2 |
| Sesión que se cuida sola | [En producción desde el 8-nov] | 6.1 |
| **Segundo factor: app autenticadora o SMS (MFA)** | [Publicada el 8-nov · apagada] | 6.2 |
| Venta en terreno con precio de la matriz | [En producción desde el 8-nov] | 6.3 |
| Venta validada en el servidor | [Publicada el 8-nov · apagada] | 6.3 |
| Permisos granulares con aviso del motivo | [En producción desde el 8-nov] | 7.1 |

---

## 2. Inscripciones de los vecinos

### 2.1 Inscribirse en una feria (solo personas de fuera de Graneros) **[En producción, verificado el 7-nov]**

**Qué es.** El vecino pide un puesto por internet. La inscripción es solo para quienes **no viven en Graneros**: ya no se pregunta «¿eres de la comuna?». La comuna se escribe y se elige de una lista de 346 comunas oficiales, sin importar tildes ni la ñ («nunoa» encuentra «Ñuñoa»).

**Pasos.**

1. Abrir el enlace de la feria (o el formulario incrustado en la web municipal). Ejemplo: Carlos Mena, de Rengo. Bajo el título «Comuna donde vives» el formulario recuerda: «Esta inscripción es para personas que no viven en Graneros.»
2. Escribir nombre completo, RUT, celular, correo y giro o rubro. Edad (18 a 100) y género son opcionales y el formulario puede no pedirlos.
3. En **«la comuna donde vives»** empezar a escribir («Ren…») y elegir la comuna de la lista.
4. Si el formulario trae preguntas adicionales (por ejemplo «¿Tiene toldo?»), responderlas (ver 3.2).
5. Marcar el consentimiento de datos y enviar.

![Formulario público en escritorio con «Ren» escrito en la comuna y la lista de sugerencias](capturas/2-1-formulario-escritorio.png)

*Figura 1. Formulario público en escritorio con «Ren» escrito en la comuna y la lista de sugerencias. Captura real del entorno de pruebas. Captura de 1366×1180 para que quepa el formulario completo.*

![El mismo formulario en un celular de 390×844](capturas/2-1-formulario-celular.png)

*Figura 2. El mismo formulario en un celular de 390×844. Captura real del entorno de pruebas.*


**El sistema confirma.** Título «Revisa tu correo» y el mensaje «Te enviamos un correo para confirmar tu inscripción. Revisa tu bandeja de entrada y el spam.» La procedencia queda fija como **«Otra Comuna»**; el vecino no la elige y el servidor la fija.

**Si la persona vive en Graneros** (Rosa Aguirre): al elegir su comuna, el formulario avisa al instante «La inscripción es solo para personas que no viven en Graneros.» El servidor también la rechaza, así que no se puede esquivar. Rosa debe inscribirse en persona en la Oficina de Fomento Productivo (`fomentoproductivo@municipalidadgraneros.cl`).

![Aviso «La inscripción es solo para personas que no viven en Graneros.» bajo el campo de la comuna](capturas/2-1-aviso-graneros.png)

*Figura 3. Aviso «La inscripción es solo para personas que no viven en Graneros.» bajo el campo de la comuna. Captura real del entorno de pruebas.*


| Mensaje | Qué hacer |
|---|---|
| «Indica la comuna donde vives.» | Escribir y elegir una comuna. |
| «Elige tu comuna de la lista.» | Lo escrito no es una comuna oficial: elegir una sugerencia. |
| «Ingresa tu nombre completo (mínimo 3 caracteres).» | Escribir nombre y apellido. |
| «RUT inválido. Revisa el número y el dígito verificador.» | Revisar el RUT. |
| «Teléfono inválido. Usa un celular: 9 1234 5678.» | Usar el formato indicado. |
| «Debes aceptar el tratamiento de tus datos para inscribirte.» | Marcar el consentimiento. |
| «Las inscripciones para esta feria no están abiertas.» | Esperar la apertura. |
| «Esta feria no está activa y no recibe inscripciones.» | La feria fue desactivada. |
| «Demasiados intentos. Espera unos minutos e intenta de nuevo.» | Esperar y reintentar. |
| «Servicio no disponible. Intenta nuevamente en unos minutos.» | Reintentar; si persiste, inscribirse en persona. |

**Detalle verificado el 7-nov.** En el celular, con «Graneros» escrito, el aviso rojo queda encima de la opción «Graneros» de la lista: elegir con el teclado (flechas y Enter). No ocurre con otras comunas.

**Quién puede.** Cualquier persona sin cuenta que viva fuera de Graneros. Ningún operador se inscribe por esta vía.

### 2.2 Confirmar la inscripción desde el correo **[En producción, verificado el 7-nov]**

**Qué es.** La inscripción nace «por confirmar» y solo cuenta cuando la persona confirma desde su correo (doble verificación).

**Pasos.**

1. Carlos abre el correo «Confirma tu inscripción — nombre de la feria».
2. Pulsa **Confirmar mi inscripción**. El enlace vence en **48 horas**; si no fue él, no hace nada.

![Correo «Confirma tu inscripción» con el botón «Confirmar mi inscripción»](capturas/2-2-correo-confirmacion.png)

*Figura 4. Correo «Confirma tu inscripción» con el botón «Confirmar mi inscripción». Ilustración esquemática (la pantalla real necesita la API de ferias; no está en el entorno de captura). No es una captura.*


**El sistema confirma.** «Tu inscripción quedó confirmada. Este es tu número: INS-XXXXXXXX» y «La municipalidad revisará tu inscripción y te avisará por correo cuando se te asigne un puesto.» Un enlace vencido, ya usado o falso muestra siempre el mismo texto, a propósito, para no revelar si un RUT existe.

**Cupo.** Si el formulario tiene cupo máximo, el cupo se cuenta **al confirmar**. Si ya se completó: «El cupo se completó. Quedaste en lista de espera; la municipalidad te contactará si se libera un lugar.»

**Quién puede.** El vecino que se inscribió.

### 2.3 Formulario temporal (sin feria) **[En producción, verificado el 7-nov]**

**Qué es.** Un formulario público que se publica **antes** de que exista la feria. Recibe inscripciones igual que el de una feria (confirmación por correo, protección contra bots) y **después puede asignarse a cualquier feria**. Hoy existe en producción un «Formulario temporal» con enlace del tipo `/inscripcion/<identificador>`.

**Cómo se maneja hoy.** Hasta que llegue la pantalla del panel (3.1), el **equipo técnico** lo crea y administra con comandos del servidor; Fomento Productivo pide lo que necesita y revisa el resultado:

1. **Crear** con nombre y configuración (nace cerrado). El sistema entrega el enlace público.
2. **Cambiar la configuración.** Con inscripciones ya guardadas solo se puede **agregar** (preguntas nuevas opcionales, opciones nuevas), no quitar ni volver obligatoria una pregunta.
3. **Abrir o cerrar** las inscripciones.
4. **Contar inscritos por estado** (sin ver datos personales) y recontar el cupo.
5. **Vincular** a la feria cuando exista: primero una prueba en seco informa cuántas inscripciones se copiarán; después las inscripciones confirmadas se **copian** a la feria. Los enlaces de confirmación ya enviados siguen funcionando y repetir la vinculación es seguro.
6. **Limpiar** el formulario de origen una vez vinculado, para no dejar copias de datos personales sin plazo (Ley 21.719).

**Qué ve el vecino.** El formulario con sus preguntas adicionales. Como aún no hay feria, el correo «Inscripción recibida» llega **sin PDF** (no hay fecha ni lugar). Mientras el formulario está en el catálogo solo se informa si queda cupo, nunca cuántas personas hay inscritas.

**Quién puede.** Hoy, el equipo técnico. Con la pantalla de la versión de noviembre, ver 3.1.

---

## 3. Formularios desde el panel

### 3.1 Crear un formulario sin feria **[Publicada el 8-nov · no operativa hoy]**

**Qué es.** La pantalla **Formularios** del panel hace sin comandos lo que hoy hace el equipo técnico (2.3).

**Pasos.** Ejemplo: Tomás Rivera crea «Emprendedores de la Feria Navideña».

1. Entrar a **Formularios** (menú lateral, «Inscripciones sin feria») y pulsar **Nuevo formulario**; escribir el **Nombre del formulario** (de 3 a 120 caracteres). Si se marca «Abrir apenas se cree», nace abierto; si no, cerrado.
2. En **Datos opcionales**, marcar **Pedir edad** y **Pedir género** si se quieren (nacen marcados).
3. En **Preguntas adicionales**, agregar las preguntas (ver 3.2).
4. En **Comunas**, elegir a quién llega: **Solo personas de fuera de Graneros** (la opción por defecto; Graneros queda siempre excluida), **Solo estas comunas** o **Cualquier comuna**.
5. En **Plazo**, escribir **Abre el** y **Cierra el** (hora de Chile continental; vacío = sin fecha) y, en **Cupo**, el **Máximo de inscripciones** (vacío = sin tope; en el ejemplo, 150). Pulsar **Crear formulario**.
6. La lista «Formularios de inscripción» muestra, por formulario: **Nombre**, **Estado** (Abierto, Cerrado, Programado, Plazo terminado o «Vinculado a …»), **Plazo**, **Cupo** y las acciones **Configurar**, **Abrir** o **Cerrar**, **Ver inscritos** y **Vincular a una feria**. «Ver inscritos» escribe «Total: N · Confirmadas: N · Cupo: N de N».

![Lista de formularios con estado, plazo y cupo](capturas/3-1-lista-formularios.png)

*Figura 5. Lista de formularios con estado, plazo y cupo. Captura del entorno de pruebas con respuestas de la API simuladas.*


**Asignarlo a una feria.** Cuando la feria existe: pulsar **Vincular a una feria**, elegir la **Feria de destino** y pulsar **Revisar**: el sistema simula y dice «Se copiarán N inscripciones.» Recién entonces pulsar **Vincular** («Vinculando… esto puede tardar unos minutos.»). Al terminar: «Vinculación terminada: N copiadas, N ya estaban, N con conflicto.» El formulario queda cerrado y sus inscritos pasan a la feria; desde ese momento se gestionan en **Inscritos** de esa feria (4.9).

![Ventana «Vincular a una feria» con el resultado de Revisar](capturas/3-1-vincular-revisar.png)

*Figura 6. Ventana «Vincular a una feria» con el resultado de Revisar. Captura del entorno de pruebas con respuestas de la API simuladas.*


**El sistema confirma / avisa.** «La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.» (es el aviso que sale **hoy** en producción, con el botón «Nuevo formulario» deshabilitado) · «No tienes permiso para gestionar formularios.» · «No encontramos ese formulario.» · «Hiciste demasiadas solicitudes. Espera un momento e intenta de nuevo.» · «El servicio no está disponible. Intenta en unos minutos.» · «Tu sesión venció. Vuelve a entrar e intenta de nuevo.»

**Quién puede.** La pantalla solo comprueba el rol: superadmin y administrador (el alcalde y el vendedor ven «No tienes permiso para gestionar formularios.»); la API valida además el permiso (ver 7.1). Necesita la API de ferias y la sesión de la API municipal (modo «sanctum»), que hoy no está activa en el panel de producción.

### 3.2 Campos dinámicos del formulario **[Publicada el 8-nov · no operativa hoy]**

**Qué es.** Preguntas adicionales que cada formulario agrega a los datos básicos: hasta **8**, de cuatro tipos: *texto corto*, *número*, *selección de una opción* (hasta 20 opciones) y *sí o no*. Cada una puede ser obligatoria u opcional. Edad y género también son opcionales. El constructor funciona con el teclado: se ordenan con **Subir** y **Bajar**, sin arrastrar.

**Pasos.**

1. En el formulario (**Nuevo formulario** o **Configurar**), bajo **Preguntas adicionales**, pulsar **Agregar pregunta**.
2. Escribir el **Texto de la pregunta N** («¿Tiene toldo?»), elegir el **Tipo de la pregunta N** (Texto corto, Número, Selección de una opción, Sí o no) y marcar **Obligatoria** si corresponde. Para una selección, escribir cada **Opción** y usar **Agregar opción** o **Quitar**.
3. Ordenar con **Subir** y **Bajar**; **Quitar** elimina la pregunta.

![Constructor de preguntas con «¿Tiene toldo?» y «¿Qué rubro trabaja?»](capturas/3-2-constructor-preguntas.png)

*Figura 7. Constructor de preguntas con «¿Tiene toldo?» y «¿Qué rubro trabaja?». Captura del entorno de pruebas con respuestas de la API simuladas.*


**El sistema confirma / avisa.** «No pidas datos sensibles (RUT, dirección, salud, cuentas o claves): el sistema los rechaza.» Con el máximo: «Llegaste al máximo de 8 preguntas.» Por la Ley 21.719 no se aceptan preguntas sobre RUT, dirección, salud, discapacidad, religión, etnia, orientación sexual, claves, tarjetas o cuentas, situación socioeconómica, pueblo originario, afiliación política o sindical ni previsión. Redactar sin esas palabras: «¿Tiene toldo?» sí; «¿Cuenta con toldo?» no. El constructor advierte y la API rechaza.

**Quién puede.** Igual que 3.1.

---

## 4. Ferias, precios y textos

### 4.1 La matriz de precios por feria y sus versiones **[En producción desde el 8-nov]**

**Qué es.** Cada feria tiene su tabla de precios, hecha de reglas sin límite. Cada regla combina sector, rango de puestos, par o impar, procedencia, rubro y ubicación especial (ambulantes, estacionamientos, zona no numerada), más prioridad y precio. «No aplica» en un criterio significa «cualquier valor»; en el precio significa que **esa combinación no se vende** (no es $0).

Cada feria se edita en el modal **Editar Feria** (botón **Editar** de su tarjeta). En la versión de `main` del 8 de noviembre el modal se ve completo: «Información General» ocupa todo el ancho y la matriz de precios ya no queda recortada.

![Parte superior del modal «Editar Feria», con «Información General»](capturas/4-1-modal-editar-feria-arriba.png)

*Figura 8. Parte superior del modal «Editar Feria», con «Información General». Captura real del entorno de pruebas.*


**Pasos para una regla a mano.** Ejemplo: Tomás abre la matriz de Primavera.

1. Pulsar **+ Regla** y elegir el **Sector**; escribir **Desde** y **Hasta** (vacío = sin límite).
2. Elegir **Paridad** (*No aplica / Impares / Pares*), **Residencia / procedencia** y, si corresponde, **Rubro**.
3. Escribir la **Prioridad** (entero de 0 en adelante). Si dos reglas se cruzan gana la más específica; si empatan, la de mayor prioridad. Dos reglas que se cruzan con la misma prioridad se rechazan.
4. Escribir el **Precio** o marcar **No aplica**. Ejemplo: Plaza Principal, pares del 1 al 200, $90.000; impares, $100.000.
5. Revisar el cuadro bajo la matriz y guardar la feria.

![Editor de la matriz con reglas y el cuadro verde «Matriz lista para guardar»](capturas/4-1-editor-matriz.png)

*Figura 9. Editor de la matriz con reglas y el cuadro verde «Matriz lista para guardar». Captura real del entorno de pruebas.*


**El sistema confirma.** Verde «Matriz lista para guardar» · rojo «Revisa la matriz antes de guardar» con la lista de errores · al guardar «Feria actualizada correctamente» y, en el historial, «Tarifa de la feria "nombre" actualizada (versión N)».

**Versiones.** Cada cambio de precios guardado crea una **versión numerada e inmutable** (versión 1, 2, 3…), con el antes, el después, quién y cuándo. Nadie puede editarla ni borrarla. Para volver atrás se guardan los valores anteriores, que quedan como una versión nueva.

![Historial con la versión 2 de la tarifa, quién la hizo y cuándo](capturas/4-1-historial-versiones.png)

*Figura 10. Historial con la versión 2 de la tarifa, quién la hizo y cuándo. Captura real del entorno de pruebas.*


| Mensaje | Qué hacer |
|---|---|
| «La regla N no tiene sector.» | Elegir un sector. |
| «La regla N debe tener un precio entero positivo.» | Escribir un precio mayor que cero o marcar No aplica. |
| «La regla N no puede combinar rango y ubicación.» | Usar una u otra. |
| «Las reglas X y Y se solapan sin prioridad explícita distinta.» | Dar prioridades distintas. |

**Quién puede.** Superadmin y administrador con «Gestión de Ferias» (el administrador, además, con código de autorización al guardar; ver 7.1). El vendedor solo ve el efecto: el precio aparece solo al vender. El alcalde no la ve.

### 4.2 La matriz final de 3 columnas y «Cargar matriz oficial» **[En producción desde el 8-nov]**

**Qué es.** La tabla oficial del municipio de noviembre de 2026: **tres columnas de cobro independientes**, **13 filas** y **39 reglas**. Molino se divide en Molino Sur (puestos impares) y Molino Norte (pares).

| Zona y rango | Residentes La Compañía | Residentes Graneros | Público General |
|---|---|---|---|
| Molino Sur, 1 al 157 (impares) · Molino Norte, 2 al 224 (pares) | $74.000 | $111.000 | $148.000 |
| Molino Sur, 159 al 297 · Molino Norte, 226 al 380 | $49.000 | $74.000 | $99.000 |
| Molino Sur, 299 al 567 · Molino Norte, 382 al 706 | $41.000 | $62.000 | $82.000 |
| Molino Sur, 569 al final · Molino Norte, 708 al final | $37.000 | $55.000 | $74.000 |
| Molino, zona no numerada | $24.000 | $36.000 | $48.000 |
| Tranque, 1 al 196 | $66.000 | $99.000 | $132.000 |
| Tranque, 197 al 233 | $37.000 | $55.000 | $74.000 |
| Estacionamientos | $150.000 | $150.000 | No aplica (no se vende) |
| Ambulantes | $12.000 | $12.000 | $12.000 |

**«Otra Comuna» no tiene columna propia.** Las personas de fuera de Graneros que se inscriben por el formulario llegan como «Otra Comuna» y **pagan la columna Público General** gracias a una equivalencia (4.3). Por eso los estacionamientos no se venden a esas personas.

**Pasos.** Ejemplo: Tomás abre una feria en borrador.

1. En el editor, dentro de **Matriz de precios**, pulsar **«Cargar matriz oficial (nov. 2026)»**.
2. El sistema pregunta «¿Cargar la matriz oficial (nov. 2026)?» y avisa que **reemplaza** las reglas del editor y que **todavía no guarda nada**. Pulsar **«Cargar en el editor»**.
3. Revisar las reglas que aparecen (sector, rango, paridad y los tres precios por fila).
4. Pulsar **Guardar**: se crea una nueva versión de la tarifa y la anterior queda en el historial.

![Botón «Cargar matriz oficial (nov. 2026)» y su ventana de confirmación](capturas/4-2-cargar-matriz-confirmacion.png)

*Figura 11. Botón «Cargar matriz oficial (nov. 2026)» y su ventana de confirmación. Captura real del entorno de pruebas. No se guarda nada: el editor se cancela.*

![Editor con las 39 reglas de la matriz oficial cargadas](capturas/4-2-matriz-39-reglas.png)

*Figura 12. Editor con las 39 reglas de la matriz oficial cargadas. Captura real del entorno de pruebas. Aún sin guardar.*


**El sistema confirma.** «Matriz oficial cargada en el editor: 39 reglas. Aún no está guardada: revisa y presiona «Guardar».» Si a la feria le falta un sector de la tabla, informa «No se cargaron estas filas:» con el motivo: *la feria no tiene ese sector*, *más de un sector corresponde a esa fila* o *el sector «X» tiene Y puestos*. Corregir los sectores de la feria (4.4) y volver a cargar.

**Quién puede.** Igual que 4.1.

### 4.3 Equivalencias de procedencia **[En producción desde el 8-nov · funciones del servidor activas]**

**Qué es.** Cada feria tiene una tabla que dice con qué columna de la matriz se cobra cada procedencia. Para el caso normal: **«Otra Comuna» → «Público General»**.

**Pasos.**

1. En la configuración de la feria, bajo la matriz, abrir las **equivalencias de procedencia**.
2. Dejar «Otra Comuna» apuntando a «Público General» (u otra categoría que decida Fomento Productivo).
3. Guardar la feria.

![Equivalencias de procedencia bajo la matriz: «Otra Comuna» → «Público General»](capturas/4-3-equivalencias.png)

*Figura 13. Equivalencias de procedencia bajo la matriz: «Otra Comuna» → «Público General». Captura real del entorno de pruebas. Sin pulsar «Guardar equivalencias».*


**El sistema confirma.** Al vender un puesto a alguien que vino del formulario, el precio calculado es el de Público General. Si una procedencia no tiene equivalencia ni regla directa, el sistema avisa y **el puesto queda sin precio**: la venta se bloquea («Este puesto no tiene precio configurado…») para no cobrar de más ni de menos. Guardar las equivalencias lo hace el servidor (función `adminGuardarEquivalencias`) y deja constancia en el historial. Esa función está publicada desde el 8-nov; si el panel avisara «Disponible al activar el plan Blaze», es que las funciones están apagadas en esa instalación.

**Quién puede.** Superadmin y administrador con «Gestión de Ferias» (el servidor la trata como «Editar feria»).

### 4.4 Sectores de la feria **[En producción desde el 8-nov · funciones del servidor activas]**

**Qué es.** El catálogo de sectores es el mapa de la feria: nombre, cantidad de puestos, ubicaciones especiales, color (siempre con etiqueta de texto de 3 letras, nunca solo color) y orden.

**Pasos.**

1. En la tarjeta de la feria, pulsar **Sectores** (o «Sectores y puestos»). Se ve la versión vigente.
2. Ordenar, renombrar o agregar sectores.
3. Pulsar **Guardar sectores**. Antes de guardar, el sistema muestra el impacto sobre precios y agenda («Revisa antes de guardar:»). Elegir **Guardar de todos modos** o **Volver a editar**. (La figura muestra el editor; no se pulsó «Guardar sectores» para no modificar datos del entorno de pruebas.)

![Editor de sectores de la Feria del Molino](capturas/4-4-sectores.png)

*Figura 14. Editor de sectores de la Feria del Molino. Captura real del entorno de pruebas. No se pulsó «Guardar sectores»; el aviso de impacto «Revisa antes de guardar:» no se muestra para no modificar datos.*


**El sistema confirma.** «Sectores guardados (versión N)»; cada cambio queda como versión. El sistema **bloquea** reducir los puestos por debajo de uno ya registrado, y quitar o renombrar un sector con ventas o usado por la matriz o la agenda.

**Quién puede.** Superadmin y administrador con «Gestión de Puestos» (el servidor lo valida como «Abrir jornada de venta»).

### 4.5 Textos del formulario y correos por feria **[En producción desde el 7-nov · por comandos del equipo técnico]**

**Qué es.** Cada feria puede tener **textos propios del formulario público** (descripción de hasta 2.000 caracteres, hasta 20 requisitos de 200 caracteres y un texto con las fechas del evento) y **plantillas propias de los cuatro correos**: confirmación de inscripción, inscripción confirmada, puesto asignado y recordatorio. Cada guardado crea una **versión numerada** que nadie puede editar ni borrar.

**Qué se puede cambiar.** Solo el asunto y los párrafos de introducción. Siempre quedan fijos: el saludo, el botón de confirmación y su vencimiento, el número de inscripción, la lista de puestos y el total, los adjuntos, el folio y las líneas legales. El texto legal de consentimiento no se edita.

**Variables** (marcadores que el sistema reemplaza): confirmación `{feria}` y `{enlace}`; inscripción confirmada `{feria}` y `{fecha}`; puesto asignado y recordatorio `{nombre}`, `{feria}`, `{fecha}`, `{sector}`, `{puesto}` y `{monto}`. En los dos primeros correos no se permite `{nombre}`, porque la persona aún no confirmó su correo. Ninguna variable puede referirse al RUT.

**Pasos (hoy, por el equipo técnico).**

1. Ver el texto o la plantilla vigente.
2. Preparar el contenido nuevo y pedir una **vista previa** (asunto y cuerpo, sin guardar).
3. Guardar.

**El sistema confirma.** «Textos guardados: versión N.» · «Plantilla guardada: versión N.» Si no hay plantilla propia, sale el correo institucional de siempre.

| Mensaje | Qué hacer |
|---|---|
| «Evento desconocido.» | Usar uno de los cuatro eventos. |
| «La descripción admite hasta 2000 caracteres.» | Acortar. |
| «Se admiten hasta 20 requisitos.» · «Cada requisito admite hasta 200 caracteres.» | Reducir la lista o acortar. |
| «Las fechas del evento admiten hasta 300 caracteres.» | Acortar. |

![Vista previa de un correo con asunto y introducción propios, y lo que no se puede editar](capturas/4-5-correo-vista-previa.png)

*Figura 15. Vista previa de un correo con asunto y introducción propios, y lo que no se puede editar. Ilustración esquemática (la pantalla real necesita la API de ferias; no está en el entorno de captura). No es una captura. El panel no tiene esta pantalla: la vista previa la pide el equipo técnico a la API. El texto de la introducción es un ejemplo.*


**Quién puede.** Superadmin y administrador; la edición desde el panel queda para una versión posterior (ver `pendientes.md`).

### 4.6 Lista de ferias, pestañas y feria «activa» **[En producción desde el 8-nov]**

**Qué es.** **Gestión de Ferias** separa las ferias en **Activas** e **Inactivas**, con conteo, búsqueda por nombre, ubicación o descripción, y páginas de seis. Cada feria lleva la etiqueta **Activa** o **Desactivada**. Desactivar no borra el historial ni las ventas.

**«Activa» y «abierta» no son lo mismo.** *Activa*: la feria opera (se venden puestos, trabajan los vendedores). *Abierta*: el formulario público recibe inscripciones. Activar la feria **no** abre el formulario, y desactivarla **cierra el formulario solo**.

**Pasos.** Ejemplo: Marta busca «Primavera».

1. Abrir **Gestión de Ferias** y elegir la pestaña **Activas (n)** o **Inactivas (n)**. Bajo las pestañas hay un recuadro «Mostrar las ferias ya desactivadas» y, si hay desactivadas ocultas, el aviso «Hay N ferias desactivadas que no se muestran.» con el mismo atajo.
2. Escribir en **«Buscar por nombre, ubicación o descripción»**.
3. Usar **Anterior / Siguiente**; al cambiar de pestaña o búsqueda vuelve a la página 1.
4. Para activar o desactivar, pulsar **Activar** o **Desactivar** en la tarjeta de la feria. Para recibir inscripciones, abrir el formulario en **Inscritos** (4.9).

![Gestión de Ferias con pestañas Activas e Inactivas, búsqueda y etiquetas](capturas/4-6-lista-ferias.png)

*Figura 16. Gestión de Ferias con pestañas Activas e Inactivas, búsqueda y etiquetas. Captura real del entorno de pruebas.*


**El sistema confirma.** «Feria activada» / «Feria desactivada»; «Mostrando 1–6 de 14 · Página 1 de 3»; sin resultados «No hay ferias activas que coincidan con la búsqueda» (o *inactivas*). Si falla: «Error al actualizar el estado»; «Feria guardada, pero el formulario público no se actualizó» (la feria sí quedó guardada; revisar el formulario en Inscritos); «Esta feria está inactiva: no se pueden registrar ventas nuevas. Los pagos y las correcciones siguen disponibles.»

**Quién puede.** Ver la lista: superadmin, administrador y alcalde (solo ve); el vendedor ve únicamente su feria. Activar o desactivar: ver 7.1 («Activar o desactivar feria»).

### 4.7 Agenda de pago **[En producción desde el 8-nov]**

**Qué es.** El municipio define qué día paga cada grupo de puestos para repartir la afluencia (ejemplo: 200 puestos el 8 de diciembre y 200 el 9). La fecha queda grabada en cada venta y sale en el comprobante como **«Pago programado»**.

**Pasos.**

1. En **Agenda de pagos**, pulsar **+ Bloque**; escribir la **fecha** y la **Cantidad** de puestos.
2. Elegir **Asignar primeros** (los primeros disponibles, sin repetir los de otros bloques) o **Seleccionar puestos (n)** y marcar uno por uno; los puestos de otro bloque aparecen bloqueados.
3. Repetir por cada día; **Eliminar** quita un bloque. Guardar la feria.

**El sistema confirma.** El comprobante muestra «Pago programado: fecha». Sin agenda: «Sin agenda: las ventas seguirán funcionando como antes, sin fecha programada.» Errores: «El bloque N indica X puestos, pero selecciona Y.» · «El puesto … está repetido en el bloque N.»

![Agenda de pagos con dos bloques y la lista «Seleccionar puestos» abierta](capturas/4-7-agenda.png)

*Figura 17. Agenda de pagos con dos bloques y la lista «Seleccionar puestos» abierta. Captura real del entorno de pruebas. Sin guardar.*


**Quién puede.** Igual que «Editar feria, matriz de precios y agenda» (7.1). El vendedor no la edita, pero sus ventas heredan la fecha.

### 4.8 Plantillas de feria y duplicar **[En producción desde el 8-nov · funciones del servidor activas]**

**Qué es.** Crear una feria nueva copiando otra o una plantilla guardada.

**Pasos.**

1. Marta guarda la Feria del Molino como plantilla con **Guardar como plantilla**.
2. Para usarla: **Crear desde plantilla**, elegir la plantilla, el nombre y la fecha de inicio. **Duplicar feria** funciona igual.

![Diálogo «Crear desde plantilla» con las listas «Se copia» y «No se copia»](capturas/4-8-crear-desde-plantilla.png)

*Figura 18. Diálogo «Crear desde plantilla» con las listas «Se copia» y «No se copia». Captura real del entorno de pruebas. No se pulsó «Crear feria».*


**El sistema confirma.** El diálogo lista lo que **se copia** (sectores, puestos, reglas de precio, agenda, rubros, procedencias, límite diario y normas) y lo que **no** (ventas, compradores, inscripciones, cupos, historial, vendedores). Las fechas de la agenda se desplazan según la fecha de inicio. La feria nace **desactivada y con inscripciones cerradas**: «Revísala antes de activarla.» Éxito: «Feria creada correctamente» o «Plantilla guardada correctamente». Sin plantillas: «No hay plantillas guardadas para tu municipio.»

**Quién puede.** Superadmin y administrador con «Gestión de Ferias».

### 4.9 Revisar inscritos y asignar un puesto **[En producción desde el 8-nov]**

**Qué es.** La pantalla **Inscritos** de cada feria: abrir o cerrar inscripciones, ver a las personas inscritas y gestionarlas.

**Pasos.** Ejemplo: Marta atiende a Carlos.

1. En la feria, entrar a **Inscritos**. Arriba aparecen los totales (Total, Pendientes, Asignadas, Rechazadas) y, si se tiene el permiso de editar ferias, el panel **Citas de pago** (ver 4.10). Para abrir o cerrar las inscripciones está el interruptor **Inscripciones abiertas**; en «Incrustar en la web municipal» están **Abrir formulario**, la URL y el **Código para incrustar** con **Copiar código**.
2. Filtrar por **Todas / Por confirmar / Pendientes / Asignadas / Rechazadas** o usar **Buscar por nombre o RUT parcial**. Los «por confirmar» no se gestionan hasta que la persona confirme su correo. La tabla muestra: Nombre y RUT, Giro, comuna y procedencia, Fecha, Estado, Puestos asignados, **Cita de pago** y Acciones. **Exportar CSV** baja la lista.
3. En una inscripción **Pendiente**, pulsar **Asignar puesto**: se abre la venta con los datos cargados. Escribir a mano el RUT completo para el comprobante, elegir el puesto y registrar.
4. La inscripción pasa a **Asignada** y la persona recibe el correo «Puesto asignado — nombre de la feria» con su voucher. **Reenviar voucher** lo manda de nuevo, solo al correo registrado.
5. Para ver el **RUT completo**, pulsar **Ver envíos** en la fila (abre el «Detalle de la inscripción», que muestra el RUT parcial y la cita), elegir un motivo en **Motivo para ver el RUT completo** y pulsar **Mostrar RUT completo**. Los motivos son una lista cerrada: *Verificación de identidad en mesa*, *Solicitud ARCOP de la persona* o *Corrección de datos*.

![Pantalla Inscritos: totales, panel Citas de pago, interruptor de inscripciones y código para incrustar](capturas/4-9-inscritos.png)

*Figura 19. Pantalla Inscritos: totales, panel Citas de pago, interruptor de inscripciones y código para incrustar. Captura del entorno de pruebas con respuestas de la API simuladas. El panel «Citas de pago» usa la API simulada; el resto es real.*


![Tabla de inscritos con los filtros, la columna «Cita de pago» y las acciones de cada fila](capturas/4-9-inscritos-tabla.png)

*Figura 20. Tabla de inscritos con los filtros, la columna «Cita de pago» y las acciones de cada fila. Captura real del entorno de pruebas.*


![Detalle de la inscripción con la lista de motivos para ver el RUT completo](capturas/4-9-ver-rut-completo.png)

*Figura 21. Detalle de la inscripción con la lista de motivos para ver el RUT completo. Captura del entorno de pruebas con respuestas de la API simuladas. La lista de motivos se muestra desplegada solo para la captura; el historial de envíos del detalle usa la API simulada. No se revela ningún RUT.*


**El sistema confirma.** «Inscripciones abiertas» / «Inscripciones cerradas»; el RUT se ve parcial («12.345.\*\*\*-5»); «Inscripción rechazada» · «Inscripción devuelta a pendiente». Si falla: «La venta quedó registrada, pero no se pudo actualizar la inscripción.» · «La asignación quedó registrada, pero no se pudo enviar el correo.» El RUT completo deja registro de quién lo miró y para qué.

**Quién puede.** Superadmin y administrador. El RUT completo, hoy, solo el rol administrador. El alcalde ve «sin acceso»; el vendedor va a su panel.

### 4.10 Citas de pago **[Publicada el 8-nov · no operativa hoy]**

**Qué es.** Para repartir la atención el día de pago, la feria define **fechas de atención** con un **cupo** por día, un **horario** y un **lugar**. El sistema asigna a cada inscrito confirmado una fecha, en orden, sin pasarse del cupo, y le avisa por correo. La cita sirve para pagar el permiso (no confundir con la agenda de pago de 4.7, que fija el día de pago de los puestos).

**Estado.** Disponible desde la versión de noviembre; el panel y la API ya están publicados (8-nov), pero necesita la API de ferias y la sesión de la API municipal (modo «sanctum»). Hoy el panel de producción sigue en el modo de Firebase, así que **«Citas de pago» y «Asignar citas» muestran el aviso «La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.»** (se comprobó en el entorno de pruebas con esa misma configuración). El informe de cierre da por pendiente probarlas con una cuenta real. Ver 6.2: el modo «sanctum» exige segundo factor a los operadores.

**Quién puede.** Todas las pantallas de esta sección usan la acción «Editar feria» de la tabla de 7.2: superadmin y administrador con «Gestión de Ferias». Quien no la tiene no ve el botón ni el panel (Nicolás Sepúlveda, sin ese permiso, no ve «Citas de pago» en las tarjetas). La API lo vuelve a comprobar: «No tienes permiso para gestionar las citas de pago.» · «No tienes permiso para gestionar las citas de esta feria.»

**Pasos 1: definir las fechas.** Ejemplo: Tomás define la atención de la Feria de Primavera.

1. En **Gestión de Ferias**, en la tarjeta de la feria, pulsar **Citas de pago**. Se abre «Citas de pago · nombre de la feria».
2. En **Generar días hábiles** escribir **Desde** (primera fecha), **Cantidad de días hábiles** (de 1 a 60) y **Cupo por día** (de 1 a 1000; viene en 40) y pulsar **Generar**. Se cuentan de lunes a viernes: **los feriados no se descuentan; hay que quitarlos a mano**. Las fechas nuevas se suman a las que ya había, sin repetirse ni cambiar el cupo de las existentes.
3. En **Calendario** (con **Mes anterior** y **Mes siguiente**) cada día es un botón: pulsarlo lo agrega o lo quita. Los días pasados no se pueden elegir y los que ya tienen citas asignadas quedan bloqueados. Para quien no use el calendario existe **Agregar fecha**: elegir la fecha y pulsar el botón del mismo nombre.
4. En la lista **Fechas de atención** cada fecha muestra «N de M asignados», un campo con su **cupo** y el botón **Quitar**. Una fecha pasada lleva la etiqueta «Pasada» y su cupo no se edita. Una fecha con citas ya asignadas dice «Tiene citas asignadas: reasígnalas antes de quitar la fecha.» y no se puede quitar.
5. Escribir el **Horario de atención** (hasta 120 caracteres) y el **Lugar de atención** (hasta 160); son obligatorios si hay fechas. El diálogo advierte: «Cambiar horario o lugar no reenvía los correos ya enviados.»
6. Pulsar **Guardar citas**. Se confirma con «Citas guardadas.» Hasta 60 fechas por feria.

![Diálogo «Citas de pago» con el generador de días hábiles y el calendario de diciembre de 2026](capturas/4-10-citas-generador.png)

*Figura 22. Diálogo «Citas de pago» con el generador de días hábiles y el calendario de diciembre de 2026. Captura del entorno de pruebas con respuestas de la API simuladas. Las fechas ya asignadas aparecen más claras y bloqueadas; las del generador, en azul fuerte. No se guardó.*


![Lista de fechas de atención, con cupo por fecha, horario y lugar](capturas/4-10-citas-fechas.png)

*Figura 23. Lista de fechas de atención, con cupo por fecha, horario y lugar. Captura del entorno de pruebas con respuestas de la API simuladas.*


**Lo que avisa el sistema al guardar.** «Revisa las citas antes de guardar:» con la lista de lo que falla: «Indica el horario de atención.» · «Indica el lugar de atención.» · «La fecha N ya pasó.» · «La fecha N está repetida.» · «El cupo de la fecha N debe ser un entero entre 1 y 1000.» · «Puedes definir hasta 60 fechas.» Si el generador no tiene datos: «Indica la fecha «Desde» y una cantidad de días hábiles entre 1 y 60.» Y desde la API: «Alguien guardó las citas antes que tú. Recarga para ver los cambios.» · «No se puede quitar una fecha que ya tiene citas. Reasígnalas primero.» · «El cupo de una fecha no puede quedar bajo las citas ya asignadas.» · «Otra persona está cambiando las citas de esta feria. Espera un momento e intenta de nuevo.» · «Este formulario todavía no está vinculado a una feria. Vincúlalo antes de definir citas.» Los errores de conexión son los de siempre: «No pudimos conectar. Revisa tu conexión e intenta de nuevo.» · «Tu sesión venció. Vuelve a entrar e intenta de nuevo.» · «No encontramos esa feria.» · «Hiciste demasiadas solicitudes. Espera un momento e intenta de nuevo.» · «El servicio no está disponible. Intenta en unos minutos.»

**Pasos 2: asignar las citas.** Ejemplo: Marta Olivares, con permiso de gestión de ferias, abre **Inscritos** de la feria.

1. En **Inscritos**, el panel **Citas de pago** dice «N inscritos sin cita» y trae el botón **Asignar citas**. Si la feria no tiene fechas futuras, el botón está deshabilitado y el panel dice «Esta feria no tiene fechas de atención. Defínelas en «Citas de pago» de la feria.»
2. Pulsar **Asignar citas**. El sistema reparte las citas entre las inscripciones **confirmadas que no estén rechazadas** y que aún no tienen cita, en orden (primero quien confirmó antes), llenando cada fecha futura hasta su cupo. Las fechas de hoy y pasadas no se usan.
3. Resultado: «Se asignaron N citas.» y, si no alcanzó el cupo: «N inscritos quedaron sin cita: agrega fechas o aumenta cupos y vuelve a asignar.» Repetir la asignación no duplica nada: solo toma a quienes siguen sin cita.
4. Cada persona con correo recibe el aviso de su cita (ver más abajo).
5. Si alguna fecha tiene más citas que cupo (por ejemplo porque se bajó el cupo después), el panel avisa en ámbar: «Hay fechas con más citas que cupo: … Reasigna a mano.»

![Panel «Citas de pago» en Inscritos después de pulsar «Asignar citas»](capturas/4-10-citas-panel-asignar.png)

*Figura 24. Panel «Citas de pago» en Inscritos después de pulsar «Asignar citas». Captura del entorno de pruebas con respuestas de la API simuladas.*


**Pasos 3: ver y cambiar la cita de una persona.** En la tabla de **Inscritos** la columna **Cita de pago** muestra la fecha o «—». Para cambiarla: pulsar **Ver envíos** en la fila. El «Detalle de la inscripción» muestra «Cita de pago» («Sin cita» si no tiene) y, si la inscripción está Pendiente o Asignada, la sección «Cita de pago: …»:

1. En **Nueva fecha de cita** elegir una fecha. Cada opción dice cuántos cupos quedan, por ejemplo «martes 1 de diciembre de 2026 (quedan 39)»; las fechas llenas no se pueden elegir.
2. Pulsar **Cambiar cita**: «Cita cambiada a martes 1 de diciembre de 2026.» Sin elegir fecha: «Elige la nueva fecha de cita.»
3. **Quitar cita** deja a la persona sin cita: «Cita quitada.» (queda disponible para la próxima asignación).
4. La API puede rechazar el cambio: «Esa fecha ya no tiene cupo.» · «Esa fecha no está entre las fechas de atención disponibles.» · «Solo se asigna cita a inscripciones confirmadas que no estén rechazadas.» · «La inscripción no existe.»

![Sección «Cita de pago» del detalle de una inscripción, con la lista de fechas y sus cupos](capturas/4-10-citas-reasignar.png)

*Figura 25. Sección «Cita de pago» del detalle de una inscripción, con la lista de fechas y sus cupos. Captura del entorno de pruebas con respuestas de la API simuladas. La lista de fechas se muestra desplegada solo para la captura; no se pulsó «Cambiar cita» (el entorno de pruebas no trae identificadores de inscripción compatibles con la API).*


**El correo y el comprobante con la cita.** Al asignarse una cita a una inscripción con correo, la persona recibe «Tu cita de pago — nombre de la feria» con la fecha, el horario y el lugar, y el **comprobante de inscripción** adjunto, que también trae un bloque «Cita de pago» (Fecha de atención, Horario, Lugar). El correo lee el horario y el lugar al momento de enviarse: si se corrigieron antes de salir, dice lo corregido; los correos ya enviados no se reenvían. Si la cita se quitó antes del envío, el correo no sale.

![Correo «Tu cita de pago» con fecha, horario, lugar y comprobante adjunto](capturas/4-10-correo-cita.png)

*Figura 26. Correo «Tu cita de pago» con fecha, horario, lugar y comprobante adjunto. Ilustración esquemática (la pantalla real necesita la API de ferias; no está en el entorno de captura). No es una captura.*


**Por confirmar.** (1) Si el correo se vuelve a enviar al **cambiar** una cita a mano: el código revisado lo hace al asignar, no se verificó para «Cambiar cita». (2) El orden exacto de asignación: el código ordena por fecha de confirmación y luego por fecha de inscripción. (3) Qué ven los funcionarios hoy en producción: el aviso de sesión de la API municipal descrito arriba.

---

---

## 5. Reportes y bitácora

### 5.1 Reportes y exportación **[En producción desde el 8-nov · funciones del servidor activas]**

**Qué es.** La pantalla **Reportes de ventas** muestra las ventas por sector, procedencia, día, categoría (rubro), vendedor o estado de pago, con lo pagado y lo pendiente, y permite exportarlas. Siempre hay una tabla equivalente al gráfico.

**Pasos.** Ejemplo: Marta abre el panel del Molino.

1. Elegir la **Feria** y el rango **Desde / Hasta** (máximo 366 días); pulsar **Ver reporte**.
2. Elegir **Agrupar por** (Sector, Día, Procedencia, Categoría (rubro), Vendedor o Estado de pago). El botón «Ocultar gráfico / Mostrar gráfico» alterna el gráfico; la tabla siempre está.
3. Para exportar, elegir *Resumen* o *Detalle (una fila por venta)*, el formato *CSV* o *Excel (XLSX)* y pulsar **Exportar**.
4. Para incluir datos de contacto (solo en el detalle): marcar **Incluir datos de contacto (nombre, teléfono y correo)** y elegir un **Motivo**: *Avisar a los feriantes de pagos pendientes*, *Fiscalización o control municipal* o *Solicitud ARCOP de la persona*. El aviso al pie recuerda: «La exportación queda registrada en el Historial con tu nombre, la fecha y lo exportado.»

![Reporte de ventas con totales, gráfico y tabla por sector](capturas/5-1-reporte.png)

*Figura 27. Reporte de ventas con totales, gráfico y tabla por sector. Captura del entorno de pruebas con respuestas de la API simuladas. La función de reportes está simulada con ventas ficticias.*

![Bloque «Exportar» con el detalle, la opción de contacto y la lista de motivos](capturas/5-1-exportar.png)

*Figura 28. Bloque «Exportar» con el detalle, la opción de contacto y la lista de motivos. Captura del entorno de pruebas con respuestas de la API simuladas. La lista de motivos se muestra desplegada solo para la captura. No se pulsó «Exportar».*


*Nota sobre las figuras:* en el entorno de pruebas la función de reportes responde «No tienes permiso para ver los reportes de esta feria. [403]» para todas las ferias de ensayo (no traen el municipio que la función exige), por lo que el reporte de la figura usa una respuesta simulada con ventas ficticias. La pantalla y sus rótulos son los reales.

**El sistema confirma.** «Archivo nombre descargado (N filas).» Cada exportación queda en el Historial, con su nombre, fecha y lo exportado, **antes** de generarse. El RUT sale siempre parcial. Límites: 5.000 filas y 5 MB por archivo, y 5 exportaciones cada 10 minutos («Hiciste demasiadas exportaciones. Espera unos minutos e intenta de nuevo.»). Si falta permiso: «No tienes permiso para exportar reportes de esta feria.» · «Tu rol solo puede exportar el resumen.» · «No tienes el permiso para exportar datos de contacto.»

**Quién puede.** Ver y exportar: superadmin y alcalde (el alcalde solo datos agregados, sin detalle); administrador con «Registrar Ventas» o «Ver Historial» (detalle incluido). **Datos de contacto:** solo un administrador con el permiso «Exportar contacto», con motivo; el superadmin **no** los exporta (ver 7.1 y `pendientes.md`). Ver la tabla de 7.1.

### 5.2 Bitácora e historial **[En producción desde el 8-nov]** · búsqueda: **[En producción desde el 8-nov · funciones del servidor activas]**

**Qué es.** El historial es un registro de solo agregado: nadie puede editarlo ni borrarlo. Anota ferias creadas, activadas, desactivadas o eliminadas, tarifas con su versión, vendedores asignados, inscripciones abiertas o cerradas, permisos, exportaciones, ventas anuladas y quién autorizó cada acción. Muestra las últimas 500 acciones. Lo que registra el servidor lleva la marca **«Registrado por el servidor»**.

**Pasos.**

1. Rodrigo Valdés, el alcalde, entra a **Historial**, en solo lectura: ve cada acción con su responsable, sin datos personales completos.
2. Con la búsqueda activa, Tomás filtra por **Feria**, **Tipo de evento**, **Usuario**, **Desde** y **Hasta**; pulsa **Buscar** (o **Limpiar filtros**) y **Cargar más** (50 por página).
3. Para exportar: **Exportar CSV** (hasta 5.000 registros). La exportación también queda registrada.

La búsqueda muestra «N registros cargados» y, en cada registro, el tipo, la descripción, la persona, la fecha, la feria y, si lo escribió el servidor, «Registrado por el servidor».

![Historial filtrado por «Permisos cambiados», con el registro «Registrado por el servidor»](capturas/5-2-historial.png)

*Figura 29. Historial filtrado por «Permisos cambiados», con el registro «Registrado por el servidor». Captura real del entorno de pruebas.*


**El sistema confirma.** Sin resultados: «No hay registros con estos filtros.» Error: «No se pudo consultar la bitácora. Inténtalo nuevamente.»

**Quién puede.** Ver: superadmin, alcalde y administrador con «Ver Historial». Exportar CSV: superadmin y administrador con «Ver Historial». El vendedor recibe «Acceso Denegado · No tienes permisos para ver el historial del sistema.»

---

## 6. Cuentas, sesión y venta

### 6.1 Iniciar sesión y sesión que se cuida sola **[En producción desde el 8-nov]**

**Qué es.** El panel cierra la sesión si nadie lo usa y revisa cada 5 minutos que la cuenta siga activa.

**Pasos.** Ejemplo: Paula Fuentes.

1. Abrir el panel «Sistema de Gestión · Venta de Puestos»; escribir correo y contraseña; pulsar **Iniciar Sesión**.
2. Superadmin, administrador y alcalde llegan a **Gestión de Ferias**; el vendedor pasa directo al panel de su feria (solo ve la que le asignaron).

**Lo que hace solo el sistema.** Tras **2 horas** sin actividad (valor por defecto) vuelve al inicio. Cada 5 minutos comprueba que la cuenta siga activa: si Tomás desactiva a Paula, su panel se cierra en el mismo instante. Cerrar el navegador cierra la sesión. Un corte de internet no expulsa. El panel no tiene un límite absoluto de horas.

![Pantalla de inicio de sesión del panel](capturas/6-1-login.png)

*Figura 30. Pantalla de inicio de sesión del panel. Captura real del entorno de pruebas. La pantalla de acceso es siempre oscura.*

![Aviso «Tu cuenta fue desactivada. Contacta al administrador.» en el inicio de sesión](capturas/6-1-cuenta-desactivada.png)

*Figura 31. Aviso «Tu cuenta fue desactivada. Contacta al administrador.» en el inicio de sesión. Captura real del entorno de pruebas. Se creó una cuenta ficticia temporal en los emuladores y se borró al terminar; no se desactivó a nadie del elenco.*


**El sistema confirma / avisa.** «Tu sesión se cerró por inactividad. Inicia sesión nuevamente.» · «Tu cuenta fue desactivada. Contacta al administrador.» (si ya estaba dentro) · «Tu cuenta ha sido desactivada. Contacta al administrador para más información.» (al intentar entrar con una cuenta desactivada; en el entorno de pruebas se vio el primer texto) · «Tu sesión fue revocada. Inicia sesión nuevamente.» · «Correo o contraseña incorrectos» · «Demasiados intentos fallidos. Intenta de nuevo más tarde» · «No se encontró la ficha de usuario. Contacta al administrador.» · «No tienes ferias asignadas. Contacta al administrador.» (título «Sin Ferias Asignadas», solo vendedores).

**Quién puede.** Todos los operadores.

### 6.2 Segundo factor: app autenticadora o SMS **[Publicada el 8-nov · apagada]**

**Qué es.** Después de la contraseña, un código más que solo tiene la persona: el de una **app autenticadora** (recomendado; Google Authenticator, Microsoft Authenticator u otra compatible, que funciona sin señal) o el de un **SMS** a un celular chileno (+56). Se pide a superadmin, administradores y vendedores; **no** al alcalde (en el código, la lista de roles que lo exigen es `devs`, `admin` y `vendedor`).

**Estado.** El 8 de noviembre quedaron publicadas las pantallas de las dos formas. **Hoy no se exige a nadie**: el panel de producción tiene `PUBLIC_EXIGIR_MFA_OPERADORES=false` y el modo de API `firebase`; en Identity Platform está habilitado el SMS (solo a Chile). Que la **app autenticadora** esté habilitada en Identity Platform **no consta** en los informes **[por confirmar]**; mientras no lo esté, elegirla da «La app autenticadora aún no está habilitada en el sistema. Usa SMS o avisa a soporte.»

**Cuándo aparece.** Cuando el equipo técnico active la exigencia, la persona entra con su correo y contraseña; si su cuenta aún no tiene segundo factor, ve la pantalla **«Inscribe tu segundo factor»** («Para operar el sistema necesitas un segundo factor además de tu contraseña: una app autenticadora o un código por SMS.») y no pasa al panel hasta terminar. El aviso de sesión dice: «Tu cuenta operativa debe inscribir un segundo factor (app autenticadora o SMS) antes de continuar.»

![Pantalla «Inscribe tu segundo factor» con las dos opciones](capturas/6-2-elegir-metodo.png)

*Figura 32. Pantalla «Inscribe tu segundo factor» con las dos opciones. Captura real del entorno de pruebas. Se grabó con la copia del panel que exige el segundo factor (puerto 8767 del entorno de pruebas). La pantalla de acceso es siempre oscura.*


**Pasos con la app autenticadora.**

1. Elegir **App autenticadora (recomendado)** y pulsar **Continuar**.
2. En **Configura tu app autenticadora**: abrir la app y **escanear el código QR**. Si no se puede escanear, **escribir la clave a mano** en la app (aparece agrupada de a cuatro letras); están los botones **Copiar clave** («Clave copiada al portapapeles.») y **Abrir en la app autenticadora**.
3. Escribir el **Código de 6 dígitos de la app** y pulsar **Activar app autenticadora**.
4. Aparece **Segundo factor inscrito** con «Ya puedes entrar con tu app autenticadora.» Pulsar **Terminar**: la sesión se cierra con «Segundo factor inscrito. Inicia sesión de nuevo y verifica con tu app autenticadora o el código SMS.» y se vuelve a entrar con el código.

![Pantalla «Configura tu app autenticadora» con QR, clave a mano y campo del código](capturas/6-2-app-qr.png)

*Figura 33. Pantalla «Configura tu app autenticadora» con QR, clave a mano y campo del código. Captura del entorno de pruebas con respuestas de la API simuladas. El emulador de Auth no implementa la app autenticadora; la clave y el QR son de demostración y no se activó ningún factor. Captura en 1366×1000 porque el contenido es más alto que la pantalla.*


**Pasos con SMS.**

1. Elegir **SMS (mensaje de texto al celular)** y **Continuar**.
2. En **Inscribe tu número de celular** escribir el **Teléfono móvil (SMS)** con el formato +56 9 1234 5678 y pulsar **Enviar código**: «Código enviado al teléfono terminado en NNNN».
3. Escribir el **Código recibido por SMS** y pulsar **Inscribir segundo factor**. Si no llegó: **Enviar otro código**.

![Pantalla «Inscribe tu número de celular»](capturas/6-2-sms.png)

*Figura 34. Pantalla «Inscribe tu número de celular». Captura real del entorno de pruebas. Solo la pantalla de inscripción; no se envía ningún SMS.*


**Un respaldo con el otro método.** Al terminar la inscripción, la pantalla ofrece **Agregar app autenticadora como respaldo** o **Agregar SMS como respaldo** (el método que ya se inscribió no se ofrece de nuevo). Conviene dejar los dos: si se pierde el teléfono con la app, queda el SMS, y al revés.

**Al iniciar sesión.** Con correo y contraseña correctos, si la cuenta tiene segundo factor, el sistema lo pide en la misma pantalla de acceso. Si la cuenta tiene los dos, primero se elige **«Elige cómo verificar tu identidad»** («App autenticadora» o «SMS al +56…»; la app aparece primero).

- **App:** escribir el **Código de 6 dígitos de tu app autenticadora** y pulsar **Verificar**.
- **SMS:** pulsar **Enviar código SMS**; aparece «Código enviado al teléfono +56…»; escribir el **Código SMS** y **Verificar**.
- **Volver** regresa al inicio de sesión.

![Verificación al iniciar sesión, con la opción de app autenticadora o SMS](capturas/6-2-desafio.png)

*Figura 35. Verificación al iniciar sesión, con la opción de app autenticadora o SMS. Captura del entorno de pruebas con respuestas de la API simuladas. La respuesta de Auth «se requiere segundo factor» está simulada (el emulador no tiene cuentas con factor inscrito).*


![Mensaje cuando el código de la app es incorrecto](capturas/6-2-desafio-error.png)

*Figura 36. Mensaje cuando el código de la app es incorrecto. Captura del entorno de pruebas con respuestas de la API simuladas. La respuesta de error de Auth está simulada.*


**Mensajes con la app autenticadora.** «Escribe los 6 dígitos que muestra la app.» · «El código no es correcto o ya cambió. Escribe el código que muestra ahora la app y revisa que la hora del teléfono sea automática.» · «El código ya cambió. Escribe el que muestra ahora la app.» · «La clave de inscripción venció. Genera una clave nueva y escanéala otra vez.» (botón **Generar una clave nueva**) · «Demasiados intentos. Espera unos minutos antes de volver a intentar.» · «Ya tienes el máximo de segundos factores inscritos.» · «Esa app autenticadora ya está inscrita en tu cuenta.» · «No se pudo generar la clave de la app autenticadora.» (botón **Reintentar**) · «No se pudo copiar. Selecciona la clave y cópiala a mano.» · «No se pudo activar la app autenticadora.» · «No se pudo verificar el código.»

**Mensajes con SMS.** «Escribe un celular chileno: +56 9 y 8 dígitos.» · «El código MFA no es válido.» · «El código MFA expiró. Solicita uno nuevo.» · «Se alcanzó el límite temporal de SMS. Inténtalo más tarde.» · «No se pudo validar el captcha. Inténtalo nuevamente.» · «El teléfono no es válido.» · «Error de conexión durante la verificación MFA.» · «Ese teléfono ya está inscrito como segundo factor.» · «El segundo factor por SMS aún no está habilitado en el sistema. Avisa a soporte.» · «Tu correo no está verificado. Pide a soporte que lo verifique antes de inscribir el segundo factor.» · «Por seguridad, inicia sesión de nuevo y vuelve a intentarlo.» · «No se pudo enviar el código SMS.» · «No se pudo inscribir el segundo factor.» · «Tu segundo factor no es compatible con este inicio de sesión. Avisa a soporte.»

**Política de seguridad.**

- La **clave de la app** vive solo en memoria mientras se ve la pantalla: no se guarda en el navegador, ni en la dirección, ni en la consola, y se descarta al terminar, al volver o al pedir una clave nueva. El código que se escribe tampoco se registra.
- El **código QR** se dibuja en el propio navegador, sin enviar la clave a ningún servicio externo.
- Quien ve el QR o la clave puede generar los códigos: **no se comparte ni se fotografía**. Si se sospecha que alguien la vio, pedir al equipo técnico que borre el factor y volver a inscribir.
- El emisor que se ve en la app es «Ferias Graneros».
- El SMS solo funciona con números +56; se rechazan los de otros países.

**Qué debe hacer el equipo técnico para activarlo** (resumen de `docs/MFA.md` y de los informes de despliegue):

1. **Identity Platform.** Actualizar la autenticación (el cambio no tiene vuelta atrás). Según los informes, esto ya se hizo el 8-nov con SMS habilitado solo para Chile.
2. **Habilitar la app autenticadora conservando el SMS.** Se hace por la API de Identity Platform: primero leer la configuración actual, luego actualizar `mfa` dejando `PHONE_SMS` en los proveedores habilitados y agregando la configuración TOTP (`adjacentIntervals` en 5, que tolera ±2,5 minutos de desajuste del reloj del teléfono). **No consta que se haya hecho [por confirmar].**
3. **Inscribir a todos antes de exigirlo.** La inscripción es autoservicio; cada operador debe tener su correo verificado. El plan de despliegue pide que los 10 usuarios de producción estén inscritos antes de la fase 2.
4. **Exigirlo.** Cambiar `PUBLIC_EXIGIR_MFA_OPERADORES` a `true` y publicar el panel de nuevo. **Ojo:** el modo de API `sanctum` (el que necesitan las citas de pago y las pantallas de formularios) **también exige segundo factor**, porque el intercambio de token con la API lo pide en el servidor: sin segundo factor nadie obtiene token.
5. Probar con números de prueba y con un número no chileno (debe ser rechazado) antes de pedírselo a los funcionarios.

**Quién puede.** Aplica a superadmin, administrador y vendedor; no al alcalde.

### 6.3 Vender un puesto el día de la feria **[En producción desde el 8-nov]**

**Qué es.** El vendedor atiende a un feriante, elige el puesto en el mapa y registra la venta. El precio sale solo de la matriz (4.1 a 4.3) y la fecha de pago de la agenda (4.7). Cuando la validación en servidor se encienda (hoy está **apagada**: `PUBLIC_VENTAS_SERVIDOR=false`), el servidor repite el cálculo de precio, cupo y fecha, guarda venta y bitácora en una sola operación, impide que dos vendedores vendan el mismo puesto y evita cobrar dos veces un reenvío; el vendedor no ve cambios.

**Pasos.** Ejemplo: Paula vende el puesto 4.

1. Entrar al panel de la feria; si la jornada no está abierta, un superadmin o administrador la abre.
2. Seleccionar el puesto (se **reserva** unos minutos para que nadie más lo venda).
3. Completar los datos del comprador. Al elegir la procedencia, el precio aparece solo (ejemplo: puesto par, Público General, $148.000).
4. Pulsar **Registrar Venta**.

![Mapa de puestos con la lista de precios por rango, paridad y procedencia](capturas/6-3-mapa-precios.png)

*Figura 37. Mapa de puestos con la lista de precios por rango, paridad y procedencia. Captura real del entorno de pruebas. Vista de Paula Fuentes (vendedora).*

![Comprobante de venta con la fecha en «Pago programado»](capturas/6-3-comprobante.png)

*Figura 38. Comprobante de venta con la fecha en «Pago programado». Captura real del entorno de pruebas. Comprobante de un puesto vendido con datos ficticios.*


**El sistema confirma.** Se abre el comprobante con el total y «Pago programado». Un puesto sin precio (por ejemplo, un estacionamiento para Público General) no se puede vender: «Este puesto no tiene precio configurado. Pídele al administrador que lo cargue en Gestión de Ferias» · «Hay puestos sin precio para la procedencia elegida. No se puede guardar la venta.» Otros avisos: «Cupo diario agotado: ya se vendieron N puestos hoy. Se reabre mañana.» · «Máximo N puestos por venta.» · «No se pudo reservar el puesto. Intenta de nuevo.»

**Quién puede.** Ver la tabla de 7.2: vender y operar una venta (marcar pago) lo hacen superadmin, vendedor y administrador con «Registrar Ventas». Corregir, anular, agregar o quitar puestos piden además un **código de autorización de 6 dígitos** que emite un superadmin y se gasta al usarse.

---

## 7. Permisos

### 7.1 Permisos granulares con motivo **[En producción desde el 8-nov]**

**Qué es.** Una sola tabla de permisos que usan las pantallas (para mostrar u apagar botones) y el servidor (que es quien autoriza de verdad). Reglas:

- **Superadmin (`devs`)**: todos los permisos **menos «Exportar contacto»**. Ningún rol fijo (superadmin, vendedor, alcalde) lo trae por defecto: se asigna como permiso individual al administrador que lo necesite.
- **Vendedor** y **alcalde**: permisos **fijos**; lo marcado en su ficha se ignora. Vendedor: Registrar Ventas, Sobrescribir Ventas, Eliminar Ventas, Agregar Puestos y Eliminar Puestos. Alcalde: Ver Historial.
- **Administrador**: solo los permisos que el superadmin le marcó, **uno por uno**. Sin ninguno, no puede nada (se deniega por defecto). Son **nueve** permisos:

| Permiso | Nombre en pantalla | Qué habilita | Pide además código |
|---|---|---|---|
| `gestion_ferias` | Gestión de Ferias | Crear, editar y eliminar ferias | Sí (según la acción) |
| `gestion_puestos` | Gestión de Puestos | Ver y administrar puestos | Sí (según la acción) |
| `ventas` | Registrar Ventas | Registrar ventas en puestos | No |
| `historial` | Ver Historial | Acceso al historial de acciones | No |
| `sobrescribir_ventas` | Sobrescribir Ventas | Modificar ventas existentes | Sí (según la acción) |
| `eliminar_ventas` | Eliminar Ventas | Cancelar/eliminar ventas | Sí (según la acción) |
| `agregar_puestos` | Agregar Puestos | Añadir nuevos puestos a ferias | Sí (según la acción) |
| `eliminar_puestos` | Eliminar Puestos | Quitar puestos de ferias | Sí (según la acción) |
| `exportar_contacto` | Exportar contacto | Exportar nombre, teléfono y correo de compradores en los reportes (con motivo y registro en el Historial) | No |

- El permiso y el **código de autorización** son independientes: donde ya se pedía código, se sigue pidiendo.
- Un administrador solo opera ferias de su municipio y un vendedor solo las que le asignaron.
- El alias antiguo «configurar_ferias» cuenta como «Gestión de Ferias».

**Pasos.** Ejemplo: Tomás marca los permisos de Nicolás Sepúlveda.

1. Entrar a **Gestión de Usuarios** (solo superadmin) y editar a Nicolás.
2. Marcar sus permisos uno por uno. Nicolás tendrá todos menos «Gestión de Ferias».
3. Guardar. El cambio queda en la bitácora.

![Ficha de Nicolás Sepúlveda con los permisos marcados (sin «Gestión de Ferias»)](capturas/7-1-ficha-nicolas.png)

*Figura 39. Ficha de Nicolás Sepúlveda con los permisos marcados (sin «Gestión de Ferias»). Captura real del entorno de pruebas.*


**El sistema confirma.** Cuando Nicolás entra a la gestión de ferias, un aviso explica «Tu cuenta no tiene el permiso «Gestión de Ferias». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin.» (si faltan varios, «Tu cuenta no tiene los permisos «…», «…». … pídeselos a un superadmin.»), y cada botón apagado repite el motivo. Los botones **no se ocultan**: aparecen deshabilitados y se anuncian así a los lectores de pantalla. Otros mensajes del servidor: «Te falta el permiso «Gestión de Ferias». Pídeselo a un superadmin.» · «Tu rol no permite esta acción.» · «Tu cuenta no está activa.» · «No tienes permiso para operar esta feria.»

![Aviso de permiso faltante y botones deshabilitados en la cuenta de Nicolás](capturas/7-1-boton-deshabilitado.png)

*Figura 40. Aviso de permiso faltante y botones deshabilitados en la cuenta de Nicolás. Captura real del entorno de pruebas. Nótese que Nicolás tampoco ve el botón «Citas de pago».*


**Con motivo.** Dos acciones exigen elegir un motivo de lista cerrada y quedan en el historial: ver el **RUT completo** de un inscrito (4.9) y exportar **datos de contacto** (5.1).

**El código es aparte.** Aun con permiso, editar o eliminar una feria pide un código de 6 dígitos que emite un superadmin («Edición autorizada por Tomás Rivera»). El superadmin abre **Tu Código de Autorización**, elige la feria y lo genera.

**Cuentas de administrador.** Quien no tenga un permiso marcado ve esa acción deshabilitada, con el motivo. Toda cuenta de administrador nueva debe crearse con sus permisos marcados. Según el simulacro de permisos del 8-nov, en producción hoy hay cinco cuentas (tres superadmin, un vendedor y un alcalde) y ningún administrador sin permisos, así que ningún funcionario perdió botones con este cambio.

**Quién puede.** Marcar permisos y gestionar usuarios: solo el superadmin («Acceso Restringido · No tienes permisos para acceder a la gestión de usuarios.» para los demás).

### 7.2 Tabla rol × acción

Derivada de `app/src/lib/permisos.js` de `origin/main` (8-nov-2026) con la función que usa el propio panel (`tablaPermisosMarkdown`); se comparó fila por fila con la tabla del 7-nov y no cambió ninguna celda. «Con «X»» significa que el administrador necesita ese permiso marcado.

| Acción | Superadmin (devs) | Administrador (admin) | Alcalde | Vendedor |
|---|---|---|---|---|
| Crear feria | Sí | Con «Gestión de Ferias» | No | No |
| Editar feria, matriz de precios y agenda | Sí | Con «Gestión de Ferias» | No | No |
| Activar o desactivar feria | Sí | Con «Gestión de Ferias» | No | No |
| Eliminar feria | Sí | Con «Gestión de Ferias» | No | No |
| Asignar vendedores a una feria | Sí | Con «Gestión de Ferias» | No | No |
| Abrir jornada de venta | Sí | Con «Gestión de Puestos» | No | No |
| Vender puesto | Sí | Con «Registrar Ventas» | No | Sí |
| Marcar pago y gestionar una venta hecha | Sí | Con «Registrar Ventas» | No | Sí |
| Sobrescribir venta | Sí | Con «Sobrescribir Ventas» | No | Sí |
| Anular venta | Sí | Con «Eliminar Ventas» | No | Sí |
| Agregar puesto | Sí | Con «Agregar Puestos» | No | Sí |
| Eliminar puesto | Sí | Con «Eliminar Puestos» | No | Sí |
| Ver historial | Sí | Con «Ver Historial» | Sí | No |
| Exportar historial (CSV) | Sí | Con «Ver Historial» | No | No |
| Gestionar usuarios y permisos | Sí | No | No | No |
| Ver reportes | Sí | No | Sí | No |
| Ver reportes (con Registrar Ventas) | No | Con «Registrar Ventas» | No | No |
| Ver reportes (con Ver Historial) | No | Con «Ver Historial» | No | No |
| Exportar reportes | Sí | No | Sí | No |
| Exportar reportes (con Registrar Ventas) | No | Con «Registrar Ventas» | No | No |
| Exportar reportes (con Ver Historial) | No | Con «Ver Historial» | No | No |
| Exportar detalle de reportes (con Registrar Ventas) | Sí | Con «Registrar Ventas» | No | No |
| Exportar detalle de reportes (con Ver Historial) | Sí | Con «Ver Historial» | No | No |
| Exportar datos de contacto en reportes | No | Con «Exportar contacto» | No | No |
| **Gestionar citas de pago** (definir fechas, asignar y reasignar; 4.10): no es una acción aparte en `permisos.js`, el panel usa «Editar feria» | Sí | Con «Gestión de Ferias» | No | No |

Lectura rápida: las **citas de pago** (4.10) las gestiona quien puede editar ferias. El **alcalde** solo ve historial y reportes (agregados) y no modifica nada; el **vendedor** vende y opera ventas y puestos, sin configurar ferias ni ver historial ni reportes; el **administrador** depende de sus permisos marcados; el **superadmin** hace todo salvo exportar datos de contacto. «Ver reportes» y «Exportar reportes» se descomponen en filas por permiso porque cada fila pide uno solo: basta con «Registrar Ventas» **o** «Ver Historial» para el administrador.

---

## 8. Datos personales (Ley 21.719)

El sistema solo pide lo necesario para inscribir y vender un puesto: minimización, base de licitud (consentimiento), trazabilidad y pseudonimización antes de servicios externos.

1. **Alcalde:** nunca ve datos personales completos ni inscripciones.
2. **RUT completo:** solo el administrador, con motivo; queda registrado quién lo miró y para qué. En pantallas, listas y reportes el RUT sale siempre **parcial**; nunca entra a un correo.
3. **Exportaciones:** quedan en el Historial. Los datos de contacto en reportes requieren permiso, motivo y quedan auditados.
4. **Correos:** no llevan RUT; los de confirmación tampoco el nombre. El enlace de confirmación vence en 48 horas.
5. **Formularios sin feria:** al vincular, los datos se copian a la feria; después se debe hacer la limpieza del origen.
6. **Preguntas adicionales:** se rechazan las de datos sensibles (3.2).
7. **ARCOP** (acceso, rectificación, cancelación, oposición): derivar a la Oficina de Fomento Productivo y al encargado de datos; no responder con datos por correo sin verificar identidad.

---

## 9. Glosario

| Término | Significado |
|---|---|
| **Activa / Abierta** | *Activa*: la feria opera. *Abierta*: el formulario público recibe inscripciones. |
| **Agenda de pago** | Qué día paga cada grupo de puestos. |
| **App autenticadora (TOTP)** | Aplicación del teléfono (Google Authenticator, Microsoft Authenticator u otra) que muestra un código de 6 dígitos que cambia cada 30 segundos. Sirve como segundo factor. |
| **Blaze** | Plan de pago de Firebase que habilita las funciones del servidor. Quedó activo el 8-nov y las 10 funciones están publicadas. |
| **Cita de pago** | Fecha, horario y lugar de atención para pagar el permiso, asignada a una inscripción confirmada (4.10). |
| **Código de autorización** | Número de 6 dígitos que emite un superadmin para una acción delicada; se gasta al usarse. |
| **Equivalencia de procedencia** | Dice con qué columna de la matriz se cobra una procedencia («Otra Comuna» → «Público General»). |
| **Formulario temporal / sin feria** | Formulario público creado antes de que exista la feria; después se asigna (vincula) a una. |
| **Matriz oficial (nov. 2026)** | Tabla municipal de tres columnas, 13 filas y 39 reglas. |
| **Otra Comuna** | Procedencia fija de quien se inscribe por el formulario público. |
| **Permiso granular** | Habilitación que el superadmin marca a un administrador (nueve en total). |
| **RUT parcial** | RUT con parte del cuerpo oculto («12.345.\*\*\*-5»). |
| **Segundo factor (MFA)** | Un código adicional a la contraseña, de una app autenticadora o de un SMS, que se pide al iniciar sesión (6.2). |
| **Versión de tarifa** | Registro numerado e inmutable de cada cambio de precios. |
| **Voucher** | Comprobante de venta o de asignación de puesto. |
