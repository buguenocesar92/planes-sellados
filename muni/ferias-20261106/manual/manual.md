# Ferias de Graneros — Manual de nuevas funcionalidades (nov. 2026)

**Sistema de venta de puestos de ferias municipales · Municipalidad de Graneros**

Manual de uso para funcionarias y funcionarios: qué hay de nuevo, quién puede usarlo, cómo se hace paso a paso y qué hacer cuando algo falla.

*Versión del manual: 6 de noviembre de 2026. Borrador para revisión: las capturas de pantalla se agregarán al grabar la demostración (marcadas como* **[PENDIENTE DE CAPTURA]***).*

---

## Cómo leer este manual

**Para quién es.** Para quienes trabajan con el panel de ferias: superadmin (`devs`), administradores, vendedores y alcalde. Incluye también una guía corta para el ciudadano que se inscribe.

**Cómo está ordenado.**

1. *Por rol*: busque su rol y vea de un vistazo qué puede hacer y qué le pedirá el sistema.
2. *Por funcionalidad*: cada una explica qué es, quién puede usarla, los pasos numerados, lo que el sistema confirma (con los mensajes tal como aparecen en pantalla) y los errores frecuentes.
3. *Matriz rol por funcionalidad*: resumen en una sola tabla.
4. *Disponible al activar Blaze*: funciones ya construidas que **todavía no se pueden usar** (sección separada, no las busque en el panel hoy).
5. *Datos personales*: qué se pide, por qué y cómo se protege.
6. *Glosario* y *Puntos por confirmar*.

**Etiquetas de estado.** Cada funcionalidad lleva una de estas etiquetas:

| Etiqueta | Significa |
|---|---|
| **[DISPONIBLE]** | Ya está integrada en el sistema. |
| **[EN INTEGRACIÓN]** | Está construida o planificada, pero aún no está publicada en el sistema real. Puede cambiar levemente antes de salir. |
| **[AL ACTIVAR BLAZE]** | Depende del plan Blaze de Firebase. No funciona hasta que se active. Ver sección 5. |

**Otras convenciones.**

- Los mensajes entre comillas «así» son los textos reales del sistema, tomados del código; se confirmarán uno a uno al grabar las capturas.
- **[PENDIENTE DE CAPTURA]** indica dónde irá una imagen de pantalla.
- En la matriz: **Sí** = puede hacerlo · **Ver** = solo mira · **Código** = puede, pero el sistema le pide un código de autorización de 6 dígitos que emite un superadmin · **—** = sin acceso.
- Los nombres de personas, RUT y correos de los ejemplos son ficticios.

**Permisos del administrador.** El rol *administrador* tiene ocho permisos que el superadmin marca uno a uno (ver sección 2.2). En este manual, «necesita el permiso X» significa que el administrador debe tener marcado ese permiso. Hoy las pantallas del panel todavía miran sobre todo el rol, y el plan de *permisos granulares* hará que se apliquen de verdad (ver «Puntos por confirmar»). El manual describe el comportamiento definitivo.

---

## 1. Qué cambió en esta versión (resumen)

| Novedad | Estado | Para quién |
|---|---|---|
| Inscripción pública solo para personas de fuera de Graneros, con comuna autocompletada | [EN INTEGRACIÓN] | Ciudadano |
| Formularios de inscripción «sin feria» (se publican antes de que exista la feria), con preguntas adicionales y vinculación posterior | [EN INTEGRACIÓN] (por comandos del equipo técnico) | Equipo técnico, Fomento Productivo |
| Textos del formulario y correos configurables por feria, con versiones | [EN INTEGRACIÓN] (por comandos del equipo técnico) | Equipo técnico, administrador |
| Sesión que se cierra sola por inactividad y vigilancia de cuentas | [DISPONIBLE] | Todos los operadores |
| Lista de ferias con pestañas Activas/Inactivas, búsqueda y páginas | [DISPONIBLE] | Superadmin, administrador, alcalde |
| Feria «activa» distinta de formulario «abierto» | [DISPONIBLE] | Superadmin, administrador |
| Matriz de precios por feria con reglas ilimitadas y versiones | [DISPONIBLE] | Superadmin, administrador |
| Agenda de pago por feria (qué día paga cada grupo de puestos) | [DISPONIBLE] | Superadmin, administrador |
| Permisos finos del administrador aplicados en pantalla y en servidor | [EN INTEGRACIÓN] | Superadmin, administrador |
| Segundo factor por SMS, venta validada en servidor, reportes, bitácora con búsqueda, plantillas de feria, sectores editables, equivalencias de procedencia | [AL ACTIVAR BLAZE] | Ver sección 5 |

---

## 2. Guía por rol

### 2.1 Superadmin (`devs`)

**Quién es.** Quien mantiene el sistema. Es el único rol que crea usuarios y entrega permisos.

**Qué puede hacer.**

- Todo lo que hace un administrador, sin necesidad de código de autorización.
- Crear, activar, desactivar y eliminar el acceso de usuarios; marcar los permisos de cada administrador (funcionalidad 3.13).
- Emitir **códigos de autorización** para que administradores y vendedores hagan acciones delicadas (funcionalidad 3.8).
- Ver el historial completo y exportarlo.
- Con los comandos del equipo técnico: crear y vincular formularios sin feria y configurar textos de correos (funcionalidades 3.11 y 3.12).

**Qué debe saber.** Para el superadmin no se exige código, pero toda acción queda en el Historial con su nombre.

### 2.2 Administrador (`admin`) y sus permisos

**Quién es.** Personal de Fomento Productivo que configura ferias, revisa inscritos y asigna puestos. Solo ve ferias de **su municipio**.

**Los ocho permisos** (el superadmin los marca en *Gestión de Usuarios*; los que llevan candado piden además código):

| Permiso | Qué habilita |
|---|---|
| **Gestión de Ferias** | Crear, editar, activar/desactivar y eliminar ferias; matriz de precios y agenda; asignar vendedores. |
| **Gestión de Puestos** | Abrir la jornada de venta. |
| **Registrar Ventas** | Vender un puesto; marcar un pago o gestionar una venta ya hecha; ver reportes de ventas. |
| **Ver Historial** | Ver la bitácora (y exportarla). |
| **Sobrescribir Ventas** | Corregir los datos de una venta (con código). |
| **Eliminar Ventas** | Anular una venta (con código). |
| **Agregar Puestos** | Agregar un puesto extra a un sector (con código). |
| **Eliminar Puestos** | Quitar un puesto extra (con código). |

**Cómo se combinan permiso y código.** El permiso decide *si puede*; el código es una segunda llave para acciones delicadas. Un administrador sin permisos marcados no puede hacer esas acciones: los botones aparecen deshabilitados con el aviso «Tu cuenta no tiene el permiso «…». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin.»

**Qué ve siempre.** Inscritos, asignación de puestos, envíos del voucher, y el **RUT completo con motivo** (es el único rol que puede verlo).

### 2.3 Vendedor

**Quién es.** Atiende a los feriantes en el mesón el día de la feria. Solo ve **las ferias que le asignaron**.

**Qué puede hacer.** Vender puestos (el precio aparece solo), marcar pagos, y con código corregir o anular ventas y quitar puestos extra. Puede agregar un puesto extra confirmando la acción.

**Qué no puede.** Configurar ferias, ver inscritos, ver el historial ni crear usuarios.

**Si ve «Sin Ferias Asignadas».** Aún no le asignaron feria: avise al administrador.

### 2.4 Alcalde

**Quién es.** Mira cómo van las ventas y la actividad. **Solo lectura: no modifica nada.**

**Qué ve.** Lista de ferias, Dashboard de cada feria (con RUT parcial), Historial. Nunca ve datos personales completos ni inscripciones.

### 2.5 Ciudadano y forastero (sin cuenta)

**Quién es.** Persona que **no vive en Graneros** y quiere un puesto. No necesita cuenta: se inscribe en el formulario público de la feria y confirma desde su correo.

**Si vive en Graneros.** El formulario no la admite; debe inscribirse en persona en la Oficina de Fomento Productivo (correo `fomentoproductivo@municipalidadgraneros.cl`).

---

## 3. Guía por funcionalidad

### 3.1 Inscribirse en una feria (solo personas de fuera de Graneros) **[EN INTEGRACIÓN]**

**Qué es.** El ciudadano pide un puesto por internet. Desde esta versión la inscripción es solo para quienes **no viven en Graneros**: ya no se pregunta «¿eres de la comuna?».

**Quién puede.** Cualquier persona sin cuenta (ciudadano o forastero). Ningún operador se inscribe por esta vía.

**Pasos.**

1. Abra el enlace de la feria (o el formulario incrustado en la web municipal).
2. Escriba nombre completo, RUT, celular, correo, giro o rubro. Edad (18 a 100) y género son opcionales y el formulario puede no pedirlos.
3. En **«la comuna donde vives»** empiece a escribir (por ejemplo «Ren…»): el sistema sugiere comunas de las 346 oficiales, sin importar tildes ni la ñ («nunoa» encuentra «Ñuñoa»).
4. Elija su comuna de la lista.
5. Si el formulario trae **preguntas adicionales** (por ejemplo «¿Tiene toldo?»), respóndalas (ver 3.11).
6. Marque el consentimiento de datos y envíe.

**[PENDIENTE DE CAPTURA]** Formulario con comuna autocompletada.

**Qué confirma el sistema.** Título «Revisa tu correo» y el mensaje: «Te enviamos un correo para confirmar tu inscripción. Revisa tu bandeja de entrada y el spam.» También: «Tu inscripción se completa cuando confirmas desde el enlace que te enviamos al correo.»

**Errores frecuentes y qué hacer.**

| Mensaje | Qué hacer |
|---|---|
| «Indica la comuna donde vives.» | Escriba y elija una comuna. |
| «Elige tu comuna de la lista.» | Lo escrito no coincide con una comuna oficial: elija una sugerencia. |
| «La inscripción es solo para personas que no viven en Graneros.» | Si vive en Graneros, acuda a la Oficina de Fomento Productivo. El servidor también lo rechaza (no se puede esquivar). |
| «Ingresa tu nombre completo (mínimo 3 caracteres).» | Escriba nombre y apellido. |
| «RUT inválido. Revisa el número y el dígito verificador.» | Revise el RUT. |
| «Teléfono inválido. Usa un celular: 9 1234 5678.» | Escriba el celular con el formato indicado. |
| «Correo electrónico inválido.» | Revise el correo. |
| «La edad debe estar entre 18 y 100 años.» | Corrija la edad o déjela vacía si es opcional. |
| «Indica el giro o rubro.» | Escriba a qué se dedica. |
| «Debes aceptar el tratamiento de tus datos para inscribirte.» | Marque el consentimiento. |
| «Las inscripciones para esta feria no están abiertas.» (título «Inscripciones cerradas») | Espere la apertura. |
| «Esta feria no está activa y no recibe inscripciones.» | La feria fue desactivada. |
| «Las inscripciones de este formulario aún no abren.» / «…ya cerraron.» | El formulario tiene fecha de apertura o cierre. Se muestra desde/hasta cuándo. |
| «Demasiados intentos. Espera unos minutos e intenta de nuevo.» | Espere y reintente. |
| «No pudimos verificar el formulario. Recarga la página e intenta de nuevo.» | Recargue la página. |
| «Servicio no disponible. Intenta nuevamente en unos minutos.» | Reintente; si persiste, inscripción en persona en Fomento Productivo. |

**Dato que debe saber el funcionario.** La procedencia de toda inscripción de este formulario queda registrada como **«Otra Comuna»**, fijada por el servidor; la persona no la elige. Al vender, el operador elige la procedencia con que se calcula el precio (ver 3.10 y «Puntos por confirmar»).

### 3.2 Confirmar la inscripción desde el correo **[DISPONIBLE]**

**Qué es.** La inscripción nace «por confirmar»; solo cuenta si la persona confirma desde su correo (doble verificación).

**Quién puede.** El ciudadano que se inscribió.

**Pasos.**

1. Abra el correo «Confirma tu inscripción — nombre de la feria».
2. Pulse **Confirmar mi inscripción**. El enlace vence en **48 horas**. Si no fue usted, no haga nada.

**Qué confirma el sistema.** «Tu inscripción quedó confirmada. Este es tu número: INS-XXXXXXXX» y «La municipalidad revisará tu inscripción y te avisará por correo cuando se te asigne un puesto. Revisa también la carpeta de correo no deseado.»

**Errores frecuentes.** Enlace vencido, ya usado o falso: la misma página dice «Si ya confirmaste tu inscripción, no necesitas hacer nada. Si no, vuelve a inscribirte en el formulario de la feria.» (es igual para todos los casos a propósito, para no revelar si un RUT existe).

**Si el formulario tiene cupo máximo** (ver 3.11): el cupo se cuenta al **confirmar**, no al inscribirse. Si el cupo ya se completó, la persona queda en **lista de espera** y la página dice: «El cupo se completó. Quedaste en lista de espera; la municipalidad te contactará si se libera un lugar.» **[EN INTEGRACIÓN]**

### 3.3 Iniciar sesión y sesión que se cuida sola **[DISPONIBLE]**

**Qué es.** El panel cierra la sesión si nadie lo usa y comprueba cada 5 minutos que la cuenta siga activa.

**Quién puede.** Todos los operadores (superadmin, administrador, vendedor, alcalde).

**Pasos para entrar.**

1. Abra el panel «Sistema de Gestión · Venta de Puestos».
2. Escriba correo y contraseña (el botón del ojo permite verla) y pulse **Iniciar Sesión**.
3. Superadmin, administrador y alcalde llegan a **Gestión de Ferias**; el vendedor pasa directo al panel de su feria.

**Qué hace solo el sistema.**

- **Inactividad:** sin tocar mouse, teclado, pantalla ni scroll durante **2 horas** (valor por defecto, configurable entre 5 minutos y 24 horas) vuelve al inicio de sesión.
- **Vigilancia:** cada 5 minutos confirma que la cuenta siga activa. Si el superadmin desactiva a un vendedor, su panel se cierra en tiempo real.
- **Cerrar el navegador** cierra la sesión (vive solo en esa pestaña).
- Un corte de internet **no** expulsa.

**[PENDIENTE DE CAPTURA]** Pantalla de inicio de sesión y aviso de cierre por inactividad.

**Mensajes.**

| Mensaje | Qué significa / qué hacer |
|---|---|
| «Tu sesión se cerró por inactividad. Inicia sesión nuevamente.» | Vuelva a entrar. |
| «Tu cuenta fue desactivada. Contacta al administrador.» | Hable con el superadmin. |
| «Tu sesión fue revocada. Inicia sesión nuevamente.» | Vuelva a entrar. |
| «No se pudo verificar tu cuenta. Revisa la conexión e inténtalo de nuevo.» | Revise su internet. |
| «Correo o contraseña incorrectos» | Revise los datos. |
| «Demasiados intentos fallidos. Intenta de nuevo más tarde» | Espere unos minutos. |
| «No se encontró la ficha de usuario. Contacta al administrador.» | Su cuenta no tiene ficha: avise al superadmin. |
| «No tienes ferias asignadas. Contacta al administrador.» (título «Sin Ferias Asignadas») | Solo vendedores: pida que le asignen una feria. |

**Importante.** En el panel la sesión no tiene un límite absoluto de horas: se cierra solo por inactividad. El límite de horas existe en el servidor (token de la API de 8 horas). No diga a los usuarios que «el panel cierra a las X horas».

### 3.4 Ver la lista de ferias: pestañas, búsqueda y páginas **[DISPONIBLE]**

**Qué es.** *Gestión de Ferias* separa las ferias en **Activas** e **Inactivas**, con búsqueda y paginación de 6 en 6.

**Quién puede.** Superadmin y administrador (gestionan); alcalde (solo ve); vendedor ve únicamente las suyas.

**Pasos.**

1. Abra **Gestión de Ferias**: verá las pestañas **Activas (n)** e **Inactivas (n)**.
2. Escriba en **«Buscar por nombre, ubicación o descripción»**.
3. Use **Anterior / Siguiente**. Al cambiar de pestaña o de búsqueda vuelve a la página 1.

**Qué confirma el sistema.** Cada feria muestra la etiqueta **Activa** o **Desactivada**, y «Mostrando 1–6 de 14 · Página 1 de 3». Sin resultados: «No hay ferias activas que coincidan con la búsqueda» (o *inactivas*) y «No hay ferias registradas» si no hay ninguna.

**[PENDIENTE DE CAPTURA]** Lista de ferias con pestañas.

### 3.5 Feria «activa» y formulario «abierto» **[DISPONIBLE]**

**Qué es.** Son **dos interruptores distintos**. **Activa**: la feria está operativa (se venden puestos, trabajan los vendedores). **Abierta**: el formulario público recibe inscripciones.

**Quién puede.** Activar/desactivar: superadmin directo; administrador con permiso *Gestión de Ferias* y código. Abrir/cerrar inscripciones: superadmin y administrador (sin código).

**Pasos.**

1. En la tarjeta de la feria, pulse **Activar** (o **Desactivar**).
2. Para recibir inscripciones, vaya a **Inscritos** y abra las inscripciones. Activar la feria **no** abre el formulario.
3. Si desactiva la feria, el sistema **cierra solo** el formulario público en la misma operación.

**Qué confirma el sistema.** «Feria activada» / «Feria desactivada»; en Inscritos, «Inscripciones abiertas» / «Inscripciones cerradas». El servidor exige **ambas condiciones** (feria abierta y activa) para aceptar una inscripción.

**Errores y avisos.**

| Mensaje | Qué hacer |
|---|---|
| «Error al actualizar el estado» | Reintente; si persiste, avise a soporte. |
| «Feria guardada, pero el formulario público no se actualizó» | La feria sí quedó guardada; revise en Inscritos si el formulario quedó abierto o cerrado. |
| «Esta feria está inactiva: no se pueden registrar ventas nuevas. Los pagos y las correcciones siguen disponibles.» | Active la feria para vender. Desactivar no borra el historial. |

### 3.6 Matriz de precios por feria **[DISPONIBLE]**

**Qué es.** Cada feria tiene su propia tabla de precios, hecha de **reglas ilimitadas**. Cada regla combina: **sector**, **rango de puestos** (desde–hasta), **paridad** (pares/impares), **residencia o procedencia**, **rubro**, **ubicación especial** (ambulantes, estacionamientos, zona no numerada), **prioridad** y **precio**. «No aplica» en un criterio significa «cualquier valor».

**Quién puede.** Superadmin; administrador con *Gestión de Ferias* y código al guardar. Vendedor y alcalde no la ven; el vendedor solo ve el efecto (el precio aparece solo al vender).

**Pasos.**

1. Dentro de la feria (Crear o Editar), en **Matriz de precios**, pulse **+ Regla**.
2. Elija el **Sector**. Escriba **Desde** y **Hasta** (vacío = sin límite).
3. Elija **Paridad**: *No aplica / Impares / Pares*. Ejemplo: puestos 1–10 pares a $130.000 e impares a $140.000 (dos reglas).
4. Elija **Residencia / procedencia** y, si corresponde, **Rubro**.
5. Para estacionamientos o ambulantes escriba la **Ubicación especial**; el sistema limpia el rango y la paridad (no se pueden mezclar).
6. Escriba la **Prioridad** (entero ≥ 0). Si dos reglas se cruzan, gana la más específica y, si empatan, la de mayor prioridad. Dos reglas que se cruzan **con la misma prioridad se rechazan**.
7. Escriba el **Precio** (ej. $ 50.000) **o** marque **No aplica**.
8. En **Administrar valores disponibles** agregue o quite rubros y procedencias (botón «×»).
9. Revise el cuadro bajo la matriz y guarde la feria.

**«No aplica» no es $0.** Un precio vacío con «No aplica» significa «esta combinación no se vende» (ej. estacionamientos para Público General). El precio cero no es válido.

**[PENDIENTE DE CAPTURA]** Matriz con reglas y cuadro verde de validación.

**Qué confirma el sistema.**

- Verde: **«Matriz lista para guardar»** · «No hay rangos inválidos ni cruces ambiguos con la misma prioridad.»
- Rojo: **«Revisa la matriz antes de guardar»** con la lista de errores.
- Contador: «3 reglas configuradas. Si dos reglas se cruzan, usa prioridades distintas para hacer explícita la decisión.»
- Al guardar: «Feria actualizada correctamente» y en el Historial «Tarifa de la feria "nombre" actualizada (versión N)».

**Versiones.** Cada cambio de precios crea un registro **inmutable y numerado** (versión 1, 2, 3…) con el «antes», el «después», quién y cuándo. No hay botón de «volver atrás»: para retroceder, edite la matriz y guarde los valores anteriores (queda como una versión nueva).

**Errores frecuentes.**

| Mensaje | Qué hacer |
|---|---|
| «La regla N no tiene sector.» | Elija un sector. |
| «La regla N tiene un rango o ubicación inválida.» | Corrija Desde/Hasta o la ubicación. |
| «La regla N debe tener un precio entero positivo.» | Escriba un precio mayor que cero o marque No aplica. |
| «La regla N no puede combinar rango y ubicación.» | Use una u otra. |
| «La regla N solo puede usar paridad con un rango numérico.» | Agregue Desde/Hasta. |
| «Las reglas X y Y se solapan sin prioridad explícita distinta.» | Dé prioridades distintas. |
| «Este rubro ya existe» / «Este tipo de procedencia ya existe» | Ya está en la lista. |
| «Por favor completa todos los campos obligatorios» | Complete los campos de la feria. |

### 3.7 Agenda de pago por feria **[DISPONIBLE]**

**Qué es.** El municipio define **qué día paga cada grupo de puestos**, para repartir la afluencia (ej. 200 puestos el 8 de diciembre y 200 el 9). La fecha queda grabada en cada venta y aparece en el voucher.

**Quién puede.** Superadmin; administrador con *Gestión de Ferias* y código. El vendedor no la edita, pero cada venta suya hereda la fecha del bloque.

**Pasos.**

1. En **Agenda de pagos** pulse **+ Bloque**.
2. Escriba la **fecha** y la **Cantidad** de puestos.
3. Elija cómo asignar los puestos: **Asignar primeros** (los primeros disponibles, sin repetir los de otros bloques) o abra **Seleccionar puestos (n)** y marque uno por uno. Los puestos de otro bloque aparecen bloqueados.
4. Repita para cada día. **Eliminar** quita un bloque.
5. Guarde la feria.

**Qué confirma el sistema.** Al vender, el voucher muestra **«Pago programado: fecha»**. Sin agenda: «Sin agenda: las ventas seguirán funcionando como antes, sin fecha programada.»

**Errores frecuentes.**

| Mensaje | Qué hacer |
|---|---|
| «El bloque N tiene una fecha inválida.» | Elija una fecha real del calendario. |
| «El bloque N debe tener una cantidad positiva de puestos.» | Escriba una cantidad mayor que cero. |
| «El bloque N indica X puestos, pero selecciona Y.» | Haga coincidir la cantidad con los puestos marcados. |
| «El puesto … está repetido en el bloque N.» / «…asignado a más de un bloque.» | Quite el puesto de uno de los bloques. |

### 3.8 Códigos de autorización y asignar vendedores **[DISPONIBLE]**

**Qué es.** Las acciones delicadas del administrador (editar, activar/desactivar o eliminar una feria; asignar vendedores) y de vendedores (corregir o anular una venta, quitar un puesto extra) exigen un **código de 6 dígitos** que emite un superadmin (o un usuario marcado como autorizador). El código queda ligado a esa acción y a esa feria, y se gasta al usarse.

**Quién puede.** Pide el código: administrador y vendedor. Lo emite: superadmin y autorizadores.

**Pasos.**

1. La persona que necesita autorizar pulsa la acción (por ejemplo **Editar**); el sistema pide el código.
2. El superadmin abre **Tu Código de Autorización**, elige la feria y genera el código.
3. Se lo entrega a la otra persona, que lo escribe.

**Qué confirma el sistema.** «Edición autorizada por Tomás Rivera», «Asignación autorizada por …», «Corrección autorizada por …». El nombre del autorizador queda en el Historial.

**Asignar vendedores.** En la tarjeta de la feria: **Asignar vendedores** → marcar a la persona → guardar. «Vendedores asignados correctamente». Error: «Error al asignar vendedores». El vendedor solo verá esa feria.

**Errores frecuentes.** «La modificación necesita un código de autorización válido.» · «La anulación necesita un código de autorización válido.» · «Autoriza y corrige un puesto por vez para mantener el código ligado al recurso.» (genere un código por puesto).

### 3.9 Abrir el formulario y revisar a los inscritos **[DISPONIBLE]**

**Qué es.** La pantalla **Inscritos** de cada feria: abrir o cerrar inscripciones, ver las personas inscritas y gestionarlas.

**Quién puede.** Superadmin y administrador. El alcalde ve un aviso de «sin acceso»; el vendedor es enviado a su panel.

**Pasos.**

1. En la feria, entre a **Inscritos**.
2. Abra o cierre las inscripciones.
3. Copie el enlace o el **Código para incrustar** (**Copiar código**) para ponerlo en la web municipal.
4. Filtre por **Todas / Por confirmar / Pendientes / Asignadas / Rechazadas** o use **Buscar por nombre o RUT parcial**.

**Qué confirma el sistema.** «Inscripciones abiertas» / «Inscripciones cerradas». La lista se actualiza en vivo. El RUT se ve **parcial** (ej. «12.345.\*\*\*-5»). Cada inscrita muestra su **comuna de origen**.

**Error.** «No se pudo cambiar el estado de las inscripciones».

**Rechazar o devolver a pendiente.** **Rechazar** (confirmar en «Rechazar inscripción») o **volver a pendiente**. «Inscripción rechazada» · «Inscripción devuelta a pendiente». Las inscripciones «por confirmar» no se gestionan hasta que la persona confirme.

**Ver envíos y RUT completo.** En el detalle: **Ver envíos** muestra el historial de envíos del voucher (destinatario y quién los disparó). **Ver RUT completo** pide elegir un **motivo** (*Verificación de identidad en mesa / Solicitud ARCOP de la persona / Corrección de datos*) y deja registro de quién lo miró y para qué. **Solo el rol administrador** puede verlo: a otros la API responde «Solo el administrador puede ver el RUT completo.»

**[PENDIENTE DE CAPTURA]** Lista de Inscritos y ventana «Ver RUT completo».

**Mensajes frecuentes.** «Todavía no hay envíos registrados para esta inscripción.» · «No tienes permiso para operar esta feria.» · «Tu sesión venció. Vuelve a entrar e intenta de nuevo.» · «Hiciste demasiadas solicitudes. Espera un momento e intenta de nuevo.»

**Asignar un puesto y avisar.**

1. En una inscripción **Pendiente**, pulse **Asignar puesto**. Se abre la venta con los datos ya cargados.
2. Escriba a mano el RUT completo («El RUT completo solo lo ve el administrador. Escríbelo a mano para el comprobante.»).
3. Complete y registre.
4. La inscripción pasa a **Asignada** y la persona recibe el correo «Puesto asignado — nombre de la feria» con su voucher adjunto.

Si falla: «La venta quedó registrada, pero no se pudo actualizar la inscripción.» · «La asignación quedó registrada, pero no se pudo enviar el correo.» · «Esta inscripción no admite asignaciones.» · «No tienes permiso para asignar puestos.» Para reenviar el correo: **Reenviar voucher** (se envía solo al correo registrado; no se puede elegir otro).

### 3.10 Vender un puesto (día de feria) **[DISPONIBLE]**

**Qué es.** El vendedor atiende a un feriante, elige el puesto en el mapa y registra la venta. El precio sale **solo** de la matriz (3.6) y la fecha de pago de la agenda (3.7).

**Quién puede.** Superadmin, administrador (permiso *Registrar Ventas*) y vendedor (solo su feria). El alcalde ve la grilla en «Solo lectura».

**Pasos.**

1. Entre al panel de la feria. Si la jornada no está abierta, un superadmin o administrador la abre («Jornada de venta abierta hasta el fin del día.»).
2. Seleccione uno o varios puestos disponibles (se **reservan** unos minutos para que nadie más los venda a la vez).
3. Complete nombre, RUT, celular, correo, edad, género, giro, rubro, procedencia, dirección y comuna de origen.
4. Compruebe el precio calculado y la fecha de pago programada.
5. Pulse **Registrar Venta**.

**Qué confirma el sistema.** Se abre el **comprobante (voucher)** con el total y «Pago programado».

**[PENDIENTE DE CAPTURA]** Mapa de puestos y comprobante de venta.

**Errores frecuentes.**

| Mensaje | Qué hacer |
|---|---|
| «Este puesto no tiene precio configurado. Pídele al administrador que lo cargue en Gestión de Ferias» | La matriz no tiene regla para ese puesto: avise al administrador. |
| «Hay puestos sin precio para la procedencia elegida. No se puede guardar la venta.» | Cambie la procedencia o pida cargar el precio. |
| «Cupo diario agotado: ya se vendieron N puestos hoy. Se reabre mañana.» | Se alcanzó el límite del día. |
| «Máximo N puestos por venta.» | Haga ventas separadas. |
| «No se pudo reservar el puesto. Intenta de nuevo.» | Otro vendedor lo tomó; elija otro. |
| «RUT inválido: revisa el número y el dígito verificador.» | Revise el RUT. |

**Marcar pago, corregir o anular.** Sobre un puesto vendido: marcar **pagado**, **corregir** datos o **anular**. El superadmin lo hace directo; administrador y vendedor piden código (3.8). «Puesto N anulado exitosamente (Autorizado por nombre).» La venta anulada se conserva como respaldo inmutable.

**Agregar o quitar puestos extra.** **Agregar puesto** / **Eliminar puesto extra**. «Puesto N agregado exitosamente al sector» · «Puesto #N eliminado exitosamente del sector». Un puesto vendido no se puede quitar sin anular antes la venta.

### 3.11 Formularios de inscripción «sin feria» **[EN INTEGRACIÓN]**

**Qué es.** Un formulario público que se publica **antes** de que exista la feria. Recibe inscripciones igual que el de una feria normal (confirmación por correo y protección contra bots) y después se **vincula** a la feria real. Es solo para personas que no viven en Graneros.

**Quién puede.** Por ahora lo administra el **equipo técnico con comandos** (no hay pantalla en el panel; la pantalla «Formularios» está planificada para después, ver «Puntos por confirmar»). Fomento Productivo define qué se necesita y revisa el resultado.

**Qué se puede configurar** (lo pide Fomento Productivo; lo carga el equipo técnico):

- **Campos opcionales:** edad y género (por defecto no se piden si el formulario trae configuración).
- **Preguntas adicionales:** hasta **8** por formulario, de cuatro tipos: *texto corto*, *número*, *selección de una opción* (hasta 20 opciones) y *sí o no*; cada una puede ser obligatoria. Por la Ley 21.719 **no se aceptan preguntas de datos sensibles** (RUT, dirección, salud, discapacidad, religión, etnia, sexual, claves, tarjetas o cuentas, además de situación socioeconómica, pueblo originario, afiliación política o sindical, previsión y similares). Redacte la pregunta sin esas palabras: por ejemplo «¿Tiene toldo?» (y no «¿Cuenta con toldo?»).
- **Regla de comunas:** por defecto se excluye siempre Graneros; se puede además limitar a ciertas comunas.
- **Ventana de apertura y cierre** (fecha y hora de Chile) y un **cupo máximo** de inscripciones.

**Ciclo de vida (pasos que cumple el equipo técnico).**

1. **Crear** el formulario con nombre y su configuración (nace cerrado; se puede abrir de inmediato). El sistema entrega el enlace público.
2. **Cambiar la configuración** cuando haga falta. Con inscripciones ya guardadas solo se puede **agregar** (preguntas nuevas opcionales, opciones nuevas): no se pueden quitar preguntas ni volverlas obligatorias.
3. **Abrir o cerrar.**
4. **Contar inscritos por estado** (sin ver datos personales).
5. Cuando la feria ya existe en el panel, **vincular**: el formulario se congela y sus inscripciones se **copian** a la feria. Primero se hace una prueba en seco que informa cuántas se copiarán. Los enlaces de confirmación enviados por correo siguen funcionando. Repetir la vinculación es seguro.
6. **Limpiar** el formulario de origen una vez vinculado (borra solo lo que ya fue copiado), para no dejar datos personales duplicados sin plazo.

**Qué ve el ciudadano.** El formulario con sus preguntas adicionales; sin feria todavía, el correo «Inscripción recibida» llega **sin PDF** (aún no hay fecha ni lugar). Mientras el formulario aparece en el catálogo, solo se informa si queda cupo, nunca cuántas personas se han inscrito.

**Mensajes que puede ver el ciudadano.** «Las inscripciones de este formulario aún no abren.» · «Las inscripciones de este formulario ya cerraron.» · «Las inscripciones para esta feria no están abiertas.» · «La inscripción es solo para personas que no viven en Graneros.» · y, si se agotó el cupo, el formulario no acepta más inscripciones.

**Límites conocidos (para el equipo).** Vincular no suma al contador de cupo de la feria destino; una configuración dañada deja el formulario cerrado; el panel actual podría borrar la configuración de un formulario de feria normal al reescribirlo (por eso el camino recomendado es **vincular por copia** y no crear la feria con el mismo identificador).

### 3.12 Textos del formulario y correos por feria **[EN INTEGRACIÓN]**

**Qué es.** Cada feria puede tener sus propios **textos del formulario público** (descripción de hasta 2.000 caracteres, hasta 20 requisitos de 200 caracteres y un texto de fechas del evento) y sus propias **plantillas de correo**, con **versiones numeradas** que no se pueden editar ni borrar.

**Quién puede.** Superadmin y administrador, por ahora a través de comandos del equipo técnico (la API que usará el panel ya está planificada, para roles `devs` y `admin`).

**Qué correos se pueden personalizar.** Confirmación de inscripción, inscripción confirmada, puesto asignado y recordatorio de la feria. La plantilla reemplaza **solo el asunto y los párrafos de introducción**. Siempre quedan fijos: saludo, botón de confirmación y vencimiento, número de inscripción, lista de puestos y total, adjuntos, folio y líneas legales.

**Variables permitidas** (marcadores que el sistema reemplaza): confirmación de inscripción `{feria}` y `{enlace}`; inscripción confirmada `{feria}` y `{fecha}`; puesto asignado y recordatorio `{nombre}`, `{feria}`, `{fecha}`, `{sector}`, `{puesto}` y `{monto}`. En los dos primeros correos **no** se permite `{nombre}`, a propósito, porque la persona aún no ha confirmado su correo. Ninguna variable puede referirse al RUT: el RUT nunca entra a un correo.

**Pasos (equipo técnico).**

1. Ver el texto o la plantilla vigente.
2. Preparar el archivo con el nuevo contenido y pedir una **vista previa** (muestra el asunto y el cuerpo sin guardar).
3. Guardar: se crea una **versión nueva** («Textos guardados: versión N.» / «Plantilla guardada: versión N.»).

Si no hay plantilla personalizada o la base no responde, sale el correo institucional de siempre, idéntico al actual. El texto legal de consentimiento **no se puede editar** por esta vía.

**Errores frecuentes.** «Evento desconocido.» (use uno de los cuatro eventos) · «La descripción admite hasta 2000 caracteres.» · «Se admiten hasta 20 requisitos.» · «Cada requisito admite hasta 200 caracteres.» · «Las fechas del evento admiten hasta 300 caracteres.» · «No tienes permiso para configurar ferias.» · «No encontramos esa feria.»

### 3.13 Usuarios y permisos del administrador **[DISPONIBLE el alta; EN INTEGRACIÓN la aplicación de permisos]**

**Qué es.** La pantalla **Gestión de Usuarios** donde el superadmin crea cuentas, asigna roles y marca los permisos de cada administrador.

**Quién puede.** Solo el superadmin. Para otros: «Acceso Restringido · No tienes permisos para acceder a la gestión de usuarios.»

**Pasos.**

1. Entre a **Gestión de Usuarios** y pulse **Crear cuenta de acceso**.
2. Escriba nombre, correo y contraseña (hay generador seguro, mínimo 6 caracteres).
3. Elija el **rol**: Devs, Admin, Vendedor o Alcalde.
4. Si es *Vendedor*, marque sus ferias asignadas. Si es *Admin*, marque sus **permisos** (sección 2.2).
5. Guarde. Más tarde puede **editar**, **activar/desactivar**, enviar un **correo de restablecimiento de contraseña** o **eliminar el acceso**.

**Qué confirma el sistema.** «Usuario creado exitosamente: correo» · «Usuario actualizado exitosamente» · «Usuario activado exitosamente» / «…desactivado exitosamente» · «Se envió un correo a correo para restablecer su contraseña.» · «Usuario eliminado exitosamente», con el aviso de que la cuenta de correo sigue existiendo en Firebase y solo se elimina del todo desde su consola.

**Errores frecuentes.** «Por favor complete todos los campos obligatorios» · «La contraseña debe tener al menos 6 caracteres» · «Este correo electrónico ya está en uso» · «Correo electrónico inválido».

**Qué cambia con los permisos granulares.** Hasta ahora los permisos eran etiquetas informativas. Con la actualización, cada pantalla los consulta; un administrador sin el permiso verá el botón deshabilitado con el aviso «Tu cuenta no tiene el permiso «…». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin.» y, si insiste, «Te falta el permiso «…». Pídeselo a un superadmin.» **Los administradores que hoy no tengan un permiso marcado dejarán de ver esa acción: revise sus permisos antes de la salida.** Un administrador no puede operar ferias de otro municipio. El superadmin no puede quitarse su propio rol ni desactivar o eliminar su propia cuenta.

### 3.14 Historial, Dashboard y documentos **[DISPONIBLE]**

**Dashboard (Rodrigo, alcalde; superadmin; administrador; vendedor de su feria).** Ferias → elegir la feria → **Dashboard**: ventas por día y sector, cupo del día, **Día Específico**, **Ver Ventas** (con búsqueda) y **Exportar Datos** (PDF y CSV). El alcalde ve el RUT parcial. «PDF generado correctamente» / «Error al generar PDF» / «Error al exportar CSV».

**Historial.** Bitácora de solo agregado (nadie la edita ni borra): ferias creadas, activadas, desactivadas, eliminadas, tarifas con su versión, vendedores asignados, inscripciones abiertas o cerradas, exportaciones, ventas anuladas y quién autorizó cada acción. Muestra las últimas 500 acciones. Ven: superadmin, administrador (permiso *Ver Historial*) y alcalde. Exportan CSV: superadmin y administrador. El vendedor recibe «Acceso Denegado · No tienes permisos para ver el historial del sistema.»

**Documentos que genera el sistema.**

| Documento | Cómo se obtiene | Quién lo recibe o usa |
|---|---|---|
| Voucher de venta | Al registrar la venta | Operadores; el alcalde puede abrirlo |
| Correo «Confirma tu inscripción» | Al inscribirse | Ciudadano |
| Correo «Puesto asignado — feria» con voucher PDF | Al asignar | Ciudadano |
| Informe PDF y datos CSV de ventas | Dashboard → Exportar Datos | Superadmin, administrador, alcalde (datos reducidos), vendedor |
| Padrón de inscritos CSV | Inscritos → Exportar CSV (queda en el Historial) | Superadmin, administrador |
| Historial CSV | Historial → exportar | Superadmin, administrador |

---

## 4. Matriz rol por funcionalidad

Leyenda: **Sí** puede · **Ver** solo mira · **Código** puede con código de autorización de 6 dígitos · **Perm.** el administrador necesita el permiso indicado · **—** sin acceso.
Las columnas de administrador indican el permiso entre paréntesis. En todas, el administrador solo opera ferias de su municipio y el vendedor solo las suyas.

| Funcionalidad | Superadmin | Administrador | Vendedor | Alcalde | Ciudadano |
|---|---|---|---|---|---|
| 3.1 Inscribirse (solo fuera de Graneros) | — | — | — | — | Sí |
| 3.2 Confirmar inscripción por correo | — | — | — | — | Sí |
| 3.3 Iniciar sesión; sesión por inactividad | Sí | Sí | Sí | Sí | — |
| 3.4 Ver lista de ferias, pestañas y búsqueda | Sí | Sí | Ver (solo asignadas) | Ver | — |
| Crear feria | Sí | Sí (Gestión de Ferias) | — | — | — |
| Editar feria | Sí | Código (Gestión de Ferias) | — | — | — |
| 3.5 Activar o desactivar feria | Sí | Código (Gestión de Ferias) | — | — | — |
| Eliminar feria | Sí | Código (Gestión de Ferias) | — | — | — |
| 3.6 Matriz de precios y versiones | Sí | Código (Gestión de Ferias) | — | — | — |
| 3.7 Agenda de pago | Sí | Código (Gestión de Ferias) | — | — | — |
| 3.8 Asignar vendedores a una feria | Sí | Código (Gestión de Ferias) | — | — | — |
| 3.8 Emitir códigos de autorización | Sí | Solo si está marcado «puede autorizar» | Solo si está marcado | — | — |
| 3.9 Abrir o cerrar inscripciones | Sí | Sí | — | — | — |
| 3.9 Ver inscritos, rechazar, exportar padrón | Sí | Sí | — | — | — |
| 3.9 Ver envíos y reenviar voucher | Sí | Sí | — | — | — |
| 3.9 Ver RUT completo (con motivo) | — | Sí | — | — | — |
| 3.9 Asignar puesto a un inscrito | Sí | Sí | — | — | — |
| Abrir jornada de venta | Sí | Sí (Gestión de Puestos) | — | — | — |
| 3.10 Vender puesto | Sí | Sí (Registrar Ventas) | Sí (su feria) | — | — |
| 3.10 Marcar pago | Sí | Sí (Registrar Ventas) | Sí | — | — |
| 3.10 Corregir una venta | Sí | Código (Sobrescribir Ventas) | Código | — | — |
| 3.10 Anular una venta | Sí | Código (Eliminar Ventas) | Código | — | — |
| 3.10 Agregar puesto extra | Sí | Código (Agregar Puestos) | Sí (confirma) | — | — |
| 3.10 Quitar puesto extra | Sí | Código (Eliminar Puestos) | Código | — | — |
| 3.11 Formularios sin feria (por comandos) | Sí (equipo técnico) | — (pedirlo a Fomento/soporte) | — | — | — |
| 3.12 Textos y plantillas de correo (por comandos) | Sí (equipo técnico) | — (pedirlo a soporte) | — | — | — |
| 3.13 Gestión de usuarios y permisos | Sí | — | — | — | — |
| 3.14 Dashboard, Ver Ventas, PDF y CSV | Sí | Sí | Sí (su feria) | Ver (RUT parcial) | — |
| 3.14 Historial: ver | Sí | Sí (Ver Historial) | — | Ver | — |
| 3.14 Historial: exportar CSV | Sí | Sí (Ver Historial) | — | — | — |

**Nota sobre «Código» y permisos.** En las acciones marcadas «Código» el administrador necesita **a la vez** el permiso indicado y el código. El superadmin no necesita ninguno de los dos.

---

## 5. Disponible al activar Blaze

> **Estas funciones están construidas o planificadas, pero NO se pueden usar hoy.** Dependen del plan **Blaze** de Firebase (servicios de servidor de pago por uso) y de una publicación posterior. Hasta entonces, las pantallas correspondientes aparecen **deshabilitadas** con el aviso **«Disponible al activar el plan Blaze»**, o directamente no existen. No las incluya en capacitaciones como si estuvieran activas.

| Función | Qué hará | Quién |
|---|---|---|
| **A. Segundo factor por SMS (MFA)** | Pedir un código SMS al entrar a superadmin, administrador y vendedor. | Superadmin, administrador, vendedor (no alcalde) |
| **B. Venta validada en el servidor** | El precio, el cupo, la reserva y la agenda se vuelven a calcular en el servidor y la venta se escribe de forma atómica. No cambia lo que ve el vendedor. | Nadie opera nada nuevo |
| **C. Reportes de ventas y exportación** | Pantalla «Reportes de ventas» con filtros y exportación CSV o Excel generada en el servidor. | Superadmin, administrador, alcalde |
| **D. Búsqueda en la bitácora** | Pantalla «Búsqueda en la bitácora» con filtros y exportación auditada. | Superadmin, alcalde, administrador |
| **E. Duplicar feria y plantillas** | Crear una feria nueva copiando otra o una plantilla guardada. | Superadmin, administrador |
| **F. Sectores y puestos editables** | Editar el catálogo de sectores de una feria desde el panel. | Superadmin, administrador |
| **G. Equivalencias de procedencia** | Decir qué categoría de la matriz usa cada procedencia (por ejemplo «Otra Comuna»). | Superadmin, administrador |
| **H. Gestión de usuarios por servidor** | Las altas, cambios y asignaciones de usuarios pasan por el servidor con verificación reforzada. | Superadmin |

### A. Segundo factor por SMS (MFA)

**Estado.** El flujo de entrada con SMS y una pantalla de inscripción del teléfono existen en el código, pero el segundo factor está **apagado**: no se exige hasta que se active Blaze y el SMS MFA. Hoy se entra solo con correo y contraseña.

**Cómo será (cuando se active).**

1. Escriba correo y contraseña. Aparece «Se requiere un segundo factor para continuar.» y «Factor SMS: teléfono».
2. Pulse **Solicitar código**; llegará un SMS.
3. Escriba el **Código SMS** y pulse **Validar código**.

**Mensajes.** «Código enviado. Revisa el teléfono terminado en …» · «El código MFA no es válido.» · «El código MFA expiró. Solicita uno nuevo.» · «Se alcanzó el límite temporal de SMS. Inténtalo más tarde.» · «No se pudo validar el captcha. Inténtalo nuevamente.» · «El teléfono del segundo factor no es válido.» · «Error de conexión durante la verificación MFA.» · «Tu cuenta operativa debe tener un segundo factor inscrito. Contacta al administrador.»

### B. Venta validada en el servidor

Hoy la venta se valida en el navegador y en las reglas de Firebase. Con Blaze, un servicio propio repetirá el cálculo y registrará la venta de forma segura. Para el vendedor **no habrá cambios visibles**. Hasta activarlo, nada que hacer.

### C. Reportes de ventas y exportación

**Pantalla «Reportes de ventas».**

1. Elija la **Feria** y el rango **Desde / Hasta** (máximo 366 días) y pulse **Ver reporte**.
2. Verá totales (ventas, pagadas, pendientes, anuladas y montos) y puede **Agrupar por** sector, día, procedencia, categoría (rubro), vendedor o estado de pago. Hay un gráfico (con botón «Ocultar gráfico / Mostrar gráfico») y **siempre** una tabla equivalente.
3. Para exportar elija *Resumen* o *Detalle (una fila por venta)* y formato *CSV* o *Excel (XLSX)* y pulse **Exportar**.

**Quién.** Superadmin; administrador con permiso *Registrar Ventas* o *Ver Historial*; alcalde (solo datos agregados, sin exportar detalle). Los **datos de contacto** (nombre, teléfono y correo) solo salen para un administrador con el permiso adicional **«exportar_contacto»**, solo en el detalle, y eligiendo un **motivo**: *Avisar a los feriantes de pagos pendientes*, *Fiscalización o control municipal* o *Solicitud ARCOP de la persona*. El RUT sale siempre parcial.

**Qué confirma el sistema.** «Archivo nombre descargado (N filas).» y la exportación queda registrada en el Historial con su nombre, fecha y lo exportado.

**Límites y errores.** Máximo 5.000 filas y 5 MB por archivo, y 5 exportaciones cada 10 minutos: «Hiciste demasiadas exportaciones. Espera unos minutos e intenta de nuevo.» · «No se pudieron cargar las ferias.»

### D. Búsqueda en la bitácora

Dentro del Historial, filtros por **Feria**, **Tipo de evento**, **Usuario**, **Desde** y **Hasta**, botones **Buscar** y **Limpiar filtros**, y **Cargar más** (50 por página). Cada registro muestra qué ocurrió, quién, cuándo, la feria, quién autorizó y, si corresponde, «Registrado por el servidor». Ven: superadmin, alcalde y administrador con permiso *Ver Historial*; exportan: superadmin y administrador con *Ver Historial* («Exportar CSV», hasta 5.000 registros). Sin resultados: «No hay registros con estos filtros.» Error: «No se pudo consultar la bitácora. Inténtalo nuevamente.»

### E. Duplicar feria y plantillas de feria

Desde la tarjeta de la feria: **Duplicar feria**, **Crear desde plantilla** y **Guardar como plantilla**. El diálogo muestra «Se copia» (sectores, puestos, reglas de precio, agenda, rubros, procedencias, límite diario, normas) y «No se copia». La agenda de pago se desplaza según la nueva fecha de inicio. La feria nueva queda **desactivada y con inscripciones cerradas**: «Revísala antes de activarla.» Éxito: «Feria creada correctamente» o «Plantilla guardada correctamente». Sin plantillas: «No hay plantillas guardadas para tu municipio.» Quién: superadmin y administrador con *Gestión de Ferias*.

### F. Sectores y puestos editables

Botón **Sectores** en la tarjeta de la feria: nombre, cantidad de puestos, ubicaciones especiales, color (con etiqueta de texto de 3 letras, nunca solo color) y orden. El sistema **bloquea** reducir los puestos por debajo de uno ya registrado, quitar o renombrar un sector con ventas o usado por la matriz o la agenda; y **advierte** de choques con la matriz de precios («Revisa antes de guardar:») pidiendo **Guardar de todos modos** o **Volver a editar**. Éxito: «Sectores guardados (versión N)». Cada cambio queda como versión. Quién: superadmin y administrador con *Gestión de Puestos*.

### G. Equivalencias de procedencia

Tabla por feria que dice con qué categoría de la matriz (Residentes Compañía, Residentes Graneros, Público General) se cobra cada procedencia, por ejemplo «Otra Comuna». Resuelve el punto pendiente de 3.1. Quién: superadmin y administrador con *Gestión de Ferias*.

### H. Gestión de usuarios por servidor

Mensajes nuevos: «Este correo electrónico ya está en uso» · «No puedes quitarte el rol de superadmin ni desactivar o eliminar tu propia cuenta.» · «Se requiere verificación en dos pasos para administrar usuarios.» · «El servicio de usuarios no está disponible. Intenta de nuevo en unos minutos.»

---

## 6. Datos personales (Ley 21.719)

El sistema solo pide lo necesario para inscribir y vender un puesto. Principios: **minimización**, **base de licitud explícita (consentimiento)**, **trazabilidad** y **pseudonimización antes de servicios externos**.

### 6.1 Qué se pide y por qué

| Dato | Quién lo entrega | Para qué | Cómo se protege |
|---|---|---|---|
| Nombre completo | Ciudadano | Identificar al solicitante en el voucher. | No viaja en los correos de confirmación. |
| RUT | Ciudadano | Verificar identidad en mesa y emitir el comprobante. | **Parcial** en pantallas, listas y reportes (ej. «12.345.\*\*\*-5»); el completo solo lo ve el administrador, eligiendo un motivo, con registro. **Nunca** entra a un correo. |
| Celular y correo | Ciudadano | Confirmar y avisar la asignación. | Solo se usa para esos avisos. En los reportes solo salen con permiso y motivo. |
| Comuna donde vive | Ciudadano | Comprobar que es de fuera de Graneros y fijar la procedencia. | La procedencia la fija el servidor. |
| Giro o rubro | Ciudadano | Asignar categoría y precio. | — |
| Edad y género | Ciudadano (**opcional**) | Estadística. | Solo si el formulario lo pide; si está desactivado se ignora y no se guarda. |
| Preguntas adicionales | Ciudadano | Necesidades propias de cada feria (por ejemplo, toldo). | Se rechazan preguntas de datos sensibles. |
| Consentimiento y versión del aviso | Ciudadano | Dejar constancia de la base de licitud. | Se guarda con la inscripción. |

El formulario muestra un aviso de privacidad («Datos tratados: …») con lo que realmente se pide en ese formulario.

### 6.2 Reglas que aplican los funcionarios

1. **Alcalde:** nunca ve datos personales completos ni inscripciones.
2. **RUT completo:** solo el administrador, con motivo (*Verificación de identidad en mesa*, *Solicitud ARCOP de la persona* o *Corrección de datos*). Queda registrado quién lo miró y para qué.
3. **Exportaciones:** el padrón y las exportaciones quedan en el Historial. Los datos de contacto en reportes requieren permiso, motivo y quedan auditados.
4. **Correos:** no llevan RUT. Los dos primeros (confirmación) tampoco el nombre.
5. **Enlace de confirmación:** vence en 48 horas; las páginas de confirmación no revelan si un RUT existe.
6. **Formularios sin feria:** al vincular, los datos se **copian** a la feria; después se debe ejecutar la **limpieza** del origen para no conservar copias sin plazo.
7. **Registros del sistema:** los comandos y registros técnicos solo muestran identificadores, conteos y estados, nunca nombres, correos, RUT ni respuestas.
8. **Solicitudes ARCOP** (acceso, rectificación, cancelación, oposición): derívelas a la Oficina de Fomento Productivo y al encargado de datos del municipio; no responda con datos por correo sin verificar identidad.
9. **Inscripción repetida:** un mismo RUT puede inscribirse más de una vez a propósito; la mesa lo resuelve verificando la cédula y el panel marca los repetidos.

---

## 7. Glosario

| Término | Significado |
|---|---|
| **Activa / Abierta** | *Activa*: la feria está operativa. *Abierta*: el formulario público recibe inscripciones. Son interruptores distintos. |
| **Agenda de pago / bloque** | Calendario que dice qué día paga cada grupo de puestos. Un bloque = una fecha + una cantidad de puestos. |
| **ARCOP** | Derechos de acceso, rectificación, cancelación y oposición sobre los datos personales. |
| **Blaze** | Plan de pago por uso de Firebase que habilita funciones de servidor. Algunas novedades dependen de él. |
| **Código de autorización** | Número de 6 dígitos que emite un superadmin para autorizar una acción delicada. Se gasta al usarlo. |
| **Comuna de origen** | Comuna donde vive el inscrito. |
| **Doble confirmación** | La inscripción solo cuenta cuando la persona confirma desde su correo. |
| **Equivalencia de procedencia** | Regla que dice con qué categoría de la matriz se cobra una procedencia. |
| **Formulario sin feria** | Formulario de inscripción público creado antes de que exista la feria; luego se vincula. |
| **Forastero** | Persona que no vive en Graneros. |
| **Lista de espera** | Estado de quien confirma después de que se completó el cupo. |
| **Matriz de precios** | Tabla de reglas que fija el precio de cada puesto según sector, rango, paridad, procedencia y rubro. |
| **«No aplica» (precio)** | Esa combinación no se vende. No es $0. |
| **MFA / segundo factor** | Segunda comprobación al entrar (código SMS). |
| **Otra Comuna** | Procedencia fija de las inscripciones del formulario público. |
| **Paridad** | Puestos pares o impares dentro de un rango. |
| **Permiso** | Habilitación que el superadmin marca a un administrador (ocho en total). |
| **Prioridad** | Número que decide qué regla gana cuando dos reglas se cruzan. |
| **Procedencia** | Categoría del feriante que influye en el precio (Residentes Compañía, Residentes Graneros, Público General). |
| **RUT parcial** | RUT con los últimos dígitos del cuerpo ocultos. |
| **Vinculación** | Copiar las inscripciones de un formulario sin feria a la feria real. |
| **Versión de tarifa** | Registro numerado e inmutable de cada cambio de precios. |
| **Voucher** | Comprobante de venta o de asignación de puesto. |

---

## 8. Puntos por confirmar antes de publicar este manual

Contradicciones y vacíos entre las fuentes, para decidir antes de la capacitación:

1. **Permisos finos del administrador.** El catálogo funcional indica que hoy las pantallas solo miran el rol y no la lista de permisos; el plan *permisos granulares* los hace obligatorios. Este manual describe la versión con permisos aplicados. Antes de publicarlo hay que confirmar que ese plan esté integrado y **marcar los permisos de los administradores actuales**.
2. **Noveno permiso.** El plan de reportes agrega `exportar_contacto`, que no está entre los ocho permisos del plan de permisos granulares. Hay que decidir si se agrega a la lista.
3. **Permiso para sectores.** El plan de sectores usa *Gestión de Puestos*; las plantillas y equivalencias usan *Gestión de Ferias*. Confirmar que es lo deseado.
4. **Cupo del formulario sin feria.** `FORMULARIO-SIN-FERIA.md` dice que el contador cuenta altas y no baja; el plan de endurecimiento lo cambia a «se cobra al confirmar» con lista de espera. El manual sigue el plan de endurecimiento.
5. **Qué datos son públicos.** El documento técnico dice que `maxInscripciones` y `vinculadoA` no se exponen; la auditoría indica que sí quedan legibles en el espejo y el plan corrige la documentación. El manual no promete reserva sobre esos campos.
6. **MFA.** El catálogo dice que no existe pantalla para inscribir el teléfono; el plan de autenticación menciona un componente de enrolamiento. Confirmar con una prueba en vivo antes de decir una u otra cosa.
7. **Procedencia «Otra Comuna».** No es una de las tres categorías de la matriz oficial. Se resolverá con equivalencias (G, requiere Blaze); hasta entonces el operador elige la procedencia al vender. Falta confirmar con Fomento Productivo.
8. **Inscripción para forasteros.** La pantalla con comuna autocompletada y el servidor están en ramas aún no integradas; las capturas y la guía al ciudadano deben esperar la integración.
9. **Duración de sesión.** No hay límite absoluto en el panel; se decidirá si se agrega.
10. **Formularios y textos desde el panel.** La pantalla «Formularios» y la edición de textos y correos desde el panel están planificadas para después del 9 de noviembre; hasta entonces es por comandos del equipo técnico.
11. **Mensajes sin verificar en vivo.** Todos los textos entre comillas están tomados del código y planes; hay que leerlos en pantalla con datos ficticios y un usuario por rol al grabar las capturas.
