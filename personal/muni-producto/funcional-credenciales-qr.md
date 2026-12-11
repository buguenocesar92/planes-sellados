# Descripción funcional — Credenciales con verificación pública por QR

Documento de «lector» para sala limpia. Describe qué hace el sistema existente desde el punto de
vista de quien lo usa. No contiene diseño interno ni datos reales. Donde algo es una inferencia
del lector y no un comportamiento observado, se dice.

Alcance de la lectura: documentación de usuario y de diseño, comportamiento del panel, de las
páginas públicas, de las tareas automáticas y de las pruebas, en la versión de integración más
reciente disponible localmente.

---

## 1. Propósito y problema que resuelve

La municipalidad entrega a cada funcionario una credencial con foto. El sistema lleva el
registro de las personas, emite la credencial con el diseño de su unidad y le asocia un código
QR. Cualquier persona que escanee ese código llega a una página pública que muestra la
credencial y dice si sigue siendo válida, sin cuenta y sin instalar nada.

Resuelve tres problemas: (a) que un tercero —un vecino, un comerciante, un guardia— pueda
comprobar en el momento que quien se presenta como funcionario lo es hoy; (b) que una credencial
perdida o de alguien que dejó el cargo deje de valer sin recuperar el plástico; (c) que quede
constancia de quién emitió o anuló cada credencial.

El sistema nació para reemplazar una herramienta anterior que exponía el directorio completo de
funcionarios, no tenía contraseña real, ni vigencia, ni anulación. Varias decisiones (el
identificador no adivinable, el estado visible, los datos mínimos en la página pública) son la
corrección directa de esos defectos.

**Sistemas vecinos y frontera funcional**

- *Registro central de personas*: es la fuente de identidad de la municipalidad. Este sistema lo
  consulta para autocompletar el nombre a partir del RUT y le devuelve las personas que registra.
  Mantiene su propia copia y sigue funcionando si el registro central no responde.
- *Control de acceso físico y asistencia*: es otro sistema (terminales biométricos, marcaciones,
  jornadas). La credencial de este sistema **no abre puertas ni registra asistencia**; es un medio
  de identificación ante terceros. Quedó expresamente fuera de alcance.
- *Inicio de sesión único municipal*: previsto como punto de extensión, no integrado aquí.

---

## 2. Actores, roles y automatismos

| Actor | Qué puede hacer |
|---|---|
| **Titular** (funcionario) | Inscribirse a sí mismo en un formulario público, con sus datos y su foto. No tiene cuenta. Porta la credencial y muestra el QR. No puede ver ni gestionar su propia credencial desde el sistema. |
| **Verificador** (cualquier persona con el QR o el enlace) | Ver la credencial y su estado. Sin cuenta. No puede buscar ni listar a nadie. |
| **Operador de credenciales** | Ver el listado de personas, crear y corregir fichas, aprobar inscripciones, emitir credenciales, anularlas con motivo, eliminar personas. Cada una de estas capacidades es un permiso separado: ver, crear, editar, eliminar, emitir y anular se otorgan de forma independiente. |
| **Diseñador de plantillas** | Usar el editor de diseño por unidad. Es un permiso aparte; quien no lo tiene no ve el editor. |
| **Administrador** | Gestionar cuentas del panel y roles, el catálogo de unidades y oficinas, consultar la bitácora y las guías de primer uso. |
| **Superadministrador** | Todo lo anterior, sin restricción. |
| **Operador técnico** | Fuera del panel: carga inicial de datos y fotos desde el sistema anterior, código de rescate cuando el correo falla, diagnóstico del entorno. |

De fábrica solo existen tres roles (superadministrador, administrador con acceso al panel,
usuario sin acceso); el resto se arma asignando permisos uno por uno.

**Automatismos** (detalle en la sección 7): reintento de envío de personas al registro central,
borrado de fotos de inscripciones nunca aprobadas, depuración de la bitácora, respaldo diario,
limpieza de archivos subidos a medias, anulación automática de la credencial anterior al emitir
una nueva.

---

## 3. Catálogo de tareas, en el orden del recorrido real

### 3.1 Preparar el catálogo de unidades y oficinas
- **Qué es:** definir la estructura organizativa que aparece en las credenciales.
- **Pasos:** crear cada unidad con nombre, sigla, unidad superior (para la jerarquía), orden de
  aparición y si está activa; opcionalmente un logo. Crear las oficinas, cada una dentro de una
  unidad.
- **Qué confirma el sistema:** no admite dos oficinas con el mismo nombre dentro de la misma
  unidad (sí en unidades distintas). Las unidades inactivas dejan de ofrecerse.
- **Quién:** administrador.

### 3.2 Diseñar la plantilla de una unidad
- **Qué es:** definir cómo se ve la credencial de las personas de esa unidad. Hay una sola
  plantilla por unidad.
- **Pasos:** elegir la unidad; subir una imagen de fondo; ubicar y dar tamaño, color y tipografía
  a nombre, apellido, cargo, nombre de la unidad, foto y QR; decidir si se muestra el QR, si se
  muestra la unidad, si el nombre va en una o dos líneas y si la foto es redonda. Una vista
  previa se actualiza mientras se edita. Guardar.
- **Qué confirma el sistema:** la vista previa y la credencial real usan el mismo dibujo, así que
  no pueden diferir. Rechaza posiciones fuera de rango, colores mal escritos y valores no
  numéricos, mostrando el error junto al campo sin perder el resto. Si la unidad no tenía
  plantilla, la crea. Acepta como fondo solo imágenes de mapa de bits; rechaza gráficos
  vectoriales aunque se declaren como imagen. Al reemplazar o quitar el fondo, el archivo
  anterior se elimina recién al guardar.
- **Quién:** diseñador de plantillas.

### 3.3 Copiar un diseño a varias unidades
- **Qué es:** aplicar la maquetación de una plantilla a otras unidades de una vez.
- **Pasos:** desde el editor, elegir las unidades destino y copiar.
- **Qué confirma el sistema:** copia posiciones, tamaños, colores, tipografías y opciones, pero
  **no** la imagen de fondo (cada unidad conserva la suya). Si el destino ya tenía plantilla, la
  actualiza. Ignora destinos repetidos y la propia unidad de origen. Si no se eligió ningún
  destino, avisa y no hace nada.
- **Quién:** diseñador de plantillas.

### 3.4 Inscripción del titular por formulario público
- **Qué es:** el propio funcionario entrega sus datos, sin cuenta.
- **Pasos:** abrir el formulario; escribir el RUT (si el registro central lo conoce, el nombre se
  completa solo); completar nombre, cargo, unidad, oficina (opcional), correo institucional
  (opcional) y subir una foto (opcional); enviar.
- **Qué confirma el sistema:** mensaje de inscripción recibida y formulario en blanco. La persona
  queda **pendiente**, marcada como venida del formulario público, sin credencial. Rechaza RUT
  con dígito verificador inválido, RUT ya inscrito (aunque venga con otro formato) y correo
  repetido. Si el registro central no responde, avisa que se puede seguir a mano; si simplemente
  no está conectado, no dice nada. Tras varios envíos seguidos desde el mismo origen, corta y
  pide esperar.
- **Quién:** titular.

### 3.5 Alta desde el panel
- **Qué es:** el operador crea la ficha directamente.
- **Pasos:** ingresar RUT (opcional), nombre, cargo, género, correo institucional, unidad,
  oficina (se filtra según la unidad), estado y origen; subir foto.
- **Qué confirma el sistema:** mismas validaciones de RUT y unicidad; el RUT se guarda en un
  formato uniforme. La foto solo admite formatos de fotografía habituales y un tamaño máximo.
- **Quién:** operador con permiso de crear.

### 3.6 Aprobar una inscripción
- **Qué es:** pasar a la persona de pendiente a activa tras revisar sus datos.
- **Pasos:** en el listado, usar la acción de activar sobre una persona pendiente y confirmar.
- **Qué confirma el sistema:** la persona queda activa; si tiene RUT, se envía al registro
  central en segundo plano. La acción solo aparece para pendientes y para quien puede editar.
- **Quién:** operador con permiso de editar.

### 3.7 Emitir la credencial
- **Qué es:** crear la credencial válida de una persona.
- **Pasos:** en el listado de personas, usar la acción de emitir y confirmar.
- **Qué confirma el sistema:** aviso con el identificador público de la credencial nueva. Queda
  con fecha de emisión y fecha de vencimiento (un plazo fijo de dos años desde la emisión) y con
  el diseño de la unidad de la persona. Si la unidad no tiene plantilla, emite igual con un
  diseño genérico y lo advierte; el listado de credenciales marca cuáles salieron así.
- **Quién:** operador con el permiso específico de emitir (distinto de editar).

### 3.8 Reemitir (reposición, cambio de datos, renovación)
- **Qué es:** entregar una credencial nueva a quien ya tenía una.
- **Pasos:** los mismos de emitir.
- **Qué confirma el sistema:** la credencial anterior queda anulada automáticamente con un motivo
  estándar de «reemplazo por nueva emisión»; la persona nunca tiene dos credenciales válidas a la
  vez, ni siquiera si dos operadores emiten al mismo tiempo. El QR antiguo pasa a mostrar que ya
  no vale; el nuevo tiene otro identificador.
- **Quién:** operador con permiso de emitir.
- **Nota:** no existe «reimprimir» como acción propia. Una credencial ya emitida se puede volver
  a mostrar abriendo su enlace; reponer el plástico con otro código exige reemitir.

### 3.9 Anular (revocar) una credencial
- **Qué es:** dejar sin efecto una credencial antes de su vencimiento (pérdida, robo, término de
  funciones, error).
- **Pasos:** en el listado de credenciales, usar la acción de anular sobre una credencial válida;
  escribir el motivo (obligatorio, texto breve); confirmar.
- **Qué confirma el sistema:** aviso de anulación; el listado muestra el estado y el motivo; la
  página pública pasa de inmediato a decir que está revocada. La acción solo aparece en
  credenciales válidas y para quien tiene el permiso.
- **Quién:** operador con permiso de anular.

### 3.10 Consultar credenciales
- **Qué es:** revisar lo emitido.
- **Pasos:** abrir el listado; buscar por identificador o por nombre; ordenar por fecha.
- **Qué confirma el sistema:** por cada credencial: identificador (copiable), persona, estado con
  color, si usó diseño propio o genérico, fecha de emisión, fecha de vencimiento y motivo de
  anulación.
- **Quién:** operador con permiso de ver.

### 3.11 Verificar una credencial (público)
- **Qué es:** comprobar que una credencial es auténtica y está al día.
- **Pasos:** escanear el QR impreso, o abrir el enlace.
- **Qué confirma el sistema:** muestra la imagen de la credencial tal como fue diseñada, el
  nombre completo, el cargo, la unidad, la foto y una etiqueta de estado: vigente, vencida o
  revocada. No muestra correo, RUT, oficina, fechas ni motivo de anulación. Un identificador
  inexistente responde «no encontrado», igual que cualquier intento de usar un número correlativo.
- **Quién:** cualquiera.

### 3.12 Obtener el QR de una credencial
- **Qué es:** el código que se imprime en la credencial.
- **Pasos:** se genera a pedido para cada credencial; apunta a su página pública.
- **Qué confirma el sistema:** código legible aun con el logo de la unidad al centro (usa el
  nivel más alto de tolerancia a errores); si la unidad no tiene logo, sale sin él.
- **Quién:** el sistema; lo usa el diseño de la credencial.

### 3.13 Corregir o eliminar una persona
- **Qué es:** mantener las fichas.
- **Pasos:** editar datos o foto; o eliminar una persona o varias seleccionadas.
- **Qué confirma el sistema:** antes de eliminar advierte, con la cifra real, cuántas
  credenciales (incluidas las anuladas) se perderán junto con la persona, y que no se puede
  deshacer. Al eliminar se borran también sus credenciales y su foto.
- **Quién:** operador con permiso de editar o de eliminar, según el caso.

### 3.14 Entrar al panel
- **Qué es:** acceso del personal autorizado.
- **Pasos:** correo y contraseña; luego un código de un solo uso enviado al correo.
- **Qué confirma el sistema:** sin el segundo paso no se llega a ninguna pantalla ni acción. Hay
  tope de intentos en contraseña, en código y en reenvíos. La opción de recordar el equipo
  recuerda el correo, no la sesión: vencida esta, pide de nuevo la contraseña. La recuperación de
  contraseña responde lo mismo exista o no la cuenta.
- **Quién:** todo usuario del panel.

### 3.15 Consultar la bitácora
- **Qué es:** ver quién hizo qué.
- **Pasos:** abrir la bitácora y revisar por fecha, autor u objeto.
- **Qué confirma el sistema:** registra altas, cambios (incluido el cambio de foto), emisiones,
  anulaciones con su motivo, y eliminaciones, incluidas las de credenciales arrastradas por la
  eliminación de una persona. Por defecto se ve el resumen de cambios y el detalle queda oculto.
- **Quién:** administrador con permiso de bitácora.

### 3.16 Gestionar cuentas y guías
- **Qué es:** altas de usuarios del panel, roles y permisos; recorridos guiados de primer uso
  configurables, con seguimiento de quién los completó.
- **Quién:** administrador.

### 3.17 Carga inicial desde el sistema anterior (una vez)
- **Qué es:** traer unidades, personas y fotos del sistema reemplazado.
- **Pasos:** el operador técnico ejecuta la importación de datos (admite un modo de ensayo que no
  escribe nada) y luego la de fotos.
- **Qué confirma el sistema:** repetir la importación no duplica; actualiza lo que cambió. Las
  fotos se asocian por correo institucional o, a falta de él, por nombre y unidad; informa
  cuántas quedaron sin dueño.
- **Quién:** operador técnico.

**No existen en el sistema** (aunque el diseño original los preveía): descarga o impresión de la
credencial en formato de tarjeta, descargas por lote, estados de «descargada» y «entregada»,
exportaciones de listado y organigrama, estadísticas, calendario de sesiones de fotografía,
consulta sin conexión. Tampoco hay operación sin conexión de ningún tipo: la verificación
requiere internet.

---

## 4. Estados y transiciones

**Persona**
- *Pendiente*: recién inscrita por formulario público (o creada así por el operador).
- *Activa*: aprobada por el operador.
- *Inactiva*: existe como valor, la pone el operador editando la ficha.
- Transiciones: pendiente → activa con la acción de aprobar; cualquier cambio entre los tres
  editando la ficha. Eliminar la saca del sistema junto con sus credenciales y su foto.
- El origen (formulario público, panel, carga inicial) se registra y es informativo.

**Credencial**
- *Vigente*: emitida, no anulada y dentro de plazo.
- *Vencida*: llegó su fecha de vencimiento. Es automático: nadie la «vence».
- *Revocada*: anulada por un operador con motivo, o por el sistema al reemitir.
- Transiciones permitidas: vigente → vencida (por el paso del tiempo); vigente → revocada (por
  anulación o reemisión). **Revocada es definitivo** y prevalece sobre todo: una credencial
  anulada se muestra como revocada aunque además esté fuera de plazo. No hay reactivación,
  suspensión temporal ni prórroga: la única forma de «renovar» es emitir otra.
- Una persona tiene como máximo una credencial sin anular a la vez; conserva el historial de las
  anteriores.

**Plantilla**: existe o no existe para cada unidad. Sin estados; los cambios se aplican al
guardar.

No hay objeto «autorización» ni flujo de aprobación de la emisión: quien tiene el permiso emite.

---

## 5. Reglas de negocio y validaciones

**De norma general chilena**

- *Ley 21.719 (datos personales) — minimización*: la página pública muestra solo lo necesario
  para verificar (imagen de la credencial, nombre, cargo, unidad, foto, estado). El correo, el
  RUT y la oficina quedan tras el panel.
- *Ley 21.719 — seguridad y prevención de acceso no autorizado*: el identificador público no es
  adivinable ni recorrible, no hay listados ni buscadores públicos, y las consultas públicas
  tienen tope de frecuencia por origen.
- *Ley 21.719 — trazabilidad*: bitácora de altas, cambios, emisiones, anulaciones y borrados con
  su autor.
- *Ley 21.719 — limitación del plazo de conservación*: las fotos de inscripciones nunca
  aprobadas se borran pasado un plazo; la bitácora se depura periódicamente; al eliminar una
  persona se elimina su foto.
- *Ley 21.719 — control de acceso*: segundo factor obligatorio y permisos por rol para todo dato
  no público, incluida la foto vista desde el panel.
- *Ley 19.628*: aplica de forma residual a lo mismo mientras la 21.719 termina de entrar en
  régimen.
- *Validación de RUT*: dígito verificador y unicidad por persona. Es práctica nacional
  generalizada más que exigencia de una ley concreta.
- *Ley 19.799 (documentos y firma electrónica)*: **el sistema no la aplica.** La credencial no
  lleva firma electrónica —ni simple ni avanzada— ni sello de tiempo. Su autenticidad descansa en
  que el QR lleva a una página servida por la institución que consulta el estado en ese momento;
  no es un documento electrónico firmado y verificable por sí solo. Un producto que quiera que la
  credencial o un certificado derivado tengan valor probatorio propio debería abordarlo.

**De diseño propio o costumbre local**

- Vigencia fija de dos años desde la emisión; no se elige al emitir.
- Una sola credencial válida por persona; reemitir anula la anterior con motivo estándar.
- El motivo de anulación es texto libre obligatorio y breve; no hay lista de causales.
- Una plantilla por unidad organizativa; sin plantilla se emite con diseño genérico y se avisa.
- Copiar un diseño no arrastra el fondo.
- El nombre en dos líneas se parte según la costumbre chilena de dos nombres y dos apellidos; no
  se imprime una línea de nombre vacía.
- El formulario público exige RUT, nombre, cargo y unidad; correo, oficina y foto son opcionales.
- La inscripción pública nace pendiente y requiere aprobación.
- El género solo ofrece dos opciones.
- Fotos y fondos: solo imágenes de mapa de bits, con tope de tamaño; se rechazan gráficos
  vectoriales por seguridad.
- La anulación solo se ofrece sobre credenciales vigentes.
- Solo se envían al registro central personas con RUT y con un nombre que pueda separarse en
  nombres y apellidos; las demás quedan localizables para corregirlas.

**Observación del lector:** la emisión se ofrece para cualquier persona del listado, sin exigir
que esté activa ni que tenga foto. No se pudo establecer si es decisión o descuido.

---

## 6. Reportes, documentos e indicadores

- **La credencial**: imagen compuesta con el diseño de la unidad, la foto, los textos y el QR,
  visible en pantalla en la página pública y en la vista previa del editor.
- **El código QR**: imagen independiente por credencial.
- **Listado de credenciales** y **listado de personas** en pantalla, con búsqueda, orden y
  columnas opcionales.
- **Bitácora** en pantalla.
- **Avisos por correo**: bienvenida a una cuenta nueva del panel, restablecimiento de contraseña,
  código de segundo factor (con el correo enmascarado en pantalla).

No hay indicadores, tableros, exportaciones ni documento imprimible. El panel de inicio es
genérico.

---

## 7. Lo que el sistema hace solo

| Automatismo | Frecuencia | Efecto |
|---|---|---|
| Vencimiento | Continuo | Una credencial pasa a vencida al llegar su fecha, sin intervención. No avisa a nadie. |
| Anulación por reemisión | Al emitir | La credencial previa queda revocada con motivo estándar. |
| Envío al registro central | Al guardar una persona con RUT, y cada pocos minutos para lo pendiente | Mantiene sincronizada la identidad; no reenvía lo que ya está al día. |
| Borrado de fotos de pendientes | Diario | Elimina la foto de inscripciones que nadie aprobó tras un plazo configurable (un mes por defecto). No toca personas activas. Si el plazo está mal configurado, no borra nada y falla de forma visible. |
| Depuración de la bitácora | Diario | Elimina entradas más antiguas que el plazo definido. |
| Limpieza de archivos subidos a medias | Cada hora | Borra temporales del formulario. |
| Respaldo de la base | Diario | Genera respaldo y elimina los antiguos. |
| Tope de frecuencia | Continuo | Cada tipo de consulta pública y el formulario de inscripción tienen su propio cupo por origen, de modo que verificar credenciales no agota el cupo de inscribirse. |

No hay alertas de próximos vencimientos, ni notificación al titular cuando se emite o se anula su
credencial, ni aviso al operador de inscripciones pendientes.

---

## 8. Datos personales

| Categoría | ¿Se trata? | Dónde es visible |
|---|---|---|
| Nombre completo | Sí | Público (página de verificación) y panel |
| **RUT** | Sí (obligatorio en el formulario público, opcional en el panel) | Solo panel |
| **Imagen: fotografía del rostro** | Sí | Público, únicamente a través del enlace de una credencial concreta; y panel |
| Cargo y unidad | Sí | Público y panel |
| Oficina | Sí | Solo panel |
| Correo institucional | Sí | Solo panel |
| Género | Sí (opcional) | Solo panel |
| **Biometría** | **No.** La foto se usa como imagen para reconocimiento visual por una persona; no se extraen plantillas ni se hace comparación automática. | — |
| **Patentes de vehículos** | No | — |
| Datos de cuentas del panel | Nombre, correo, rol | Solo administrador |
| Origen de red del visitante | Solo para aplicar topes de frecuencia | No visible |

**Finalidad:** identificar a los funcionarios ante terceros y permitir comprobar la vigencia de su
credencial; administración interna del proceso de emisión.

**Medidas visibles**

- Identificador público no secuencial y no adivinable; sin listados públicos.
- La foto se guarda en un espacio privado y se entrega solo por el enlace de la credencial
  (público) o, en el panel, a quien tiene permiso de ver personas; se sirve de forma que no pueda
  ejecutarse como contenido activo.
- Segundo factor obligatorio por correo, con topes de intento y de reenvío, y una vía de rescate
  operada por el personal técnico cuando el correo falla (en lugar de desactivar el segundo
  factor).
- Sesión que caduca por inactividad; recordar el equipo no evita la contraseña.
- Permisos granulares por acción, aplicados en el servidor y no solo ocultando botones.
- Bitácora con depuración periódica.
- Retención acotada de fotos de inscripciones no aprobadas.
- Respaldo diario.
- No se observa cifrado campo a campo de los datos de la persona.

**Punto a decidir por el producto:** la página pública muestra la foto y el nombre de una persona
a cualquiera que tenga el enlace, también cuando la credencial está vencida o revocada. El enlace
no caduca.

---

## 9. Integraciones externas y hardware

- **Registro central de personas de la institución**: consulta por RUT para autocompletar y envío
  de altas y cambios. Tolerante a caídas en ambos sentidos.
- **Correo saliente institucional**: códigos de segundo factor, bienvenida y restablecimiento.
- **Servicio de respaldo** de la base de datos.
- **Hardware**: ninguno propio. El verificador usa la cámara de cualquier teléfono. No hay
  impresora de tarjetas integrada ni lector dedicado; la producción física de la credencial ocurre
  fuera del sistema.
- **Sistema anterior**: solo como origen de la carga inicial, una vez.
- Existe una utilidad genérica de geocodificación de direcciones heredada de la base común; no
  tiene uso en este dominio.

---

## 10. Específico de la municipalidad (no debería pasar a un producto genérico)

- Nombre, escudo, logotipos, paleta y tipografías de la institución, presentes en el formulario
  público, la página de verificación y el panel.
- Las tipografías decorativas usadas en las credenciales: su licencia quedó pendiente de
  verificar.
- El aspecto visual de las páginas públicas, que se copió deliberadamente del sistema anterior
  para que los usuarios no notaran el cambio.
- El vocabulario «departamento / oficina» y el organigrama concreto; un producto general
  necesita una estructura organizativa neutra y configurable.
- La regla «una plantilla por departamento».
- La exigencia de correo de un dominio institucional y el servicio de correo concreto.
- El registro central de personas propio de la institución y su forma de separar nombres y
  apellidos.
- La carga inicial desde el sistema anterior y su criterio de emparejar fotos.
- La regla, prevista y no construida, de qué días de la semana se fotografía a cada unidad.
- El tamaño de tarjeta y la orientación asumidos por el diseño.
- La vigencia de dos años como valor único.
- Las guías de primer uso y sus textos.

---

## 11. Vacíos, dolores y lo que un producto de nivel mundial haría mejor

**Previsto y no construido**
- Salida imprimible en formato de tarjeta, individual y por lote; descarga de imagen.
- Seguimiento de entrega (pendiente, descargada, entregada).
- Estadísticas (total, con foto, sin foto), filtros ricos, vista en tarjetas, selección múltiple
  con acciones por lote, emisión masiva.
- Exportación de listados y organigrama.
- Calendario de sesiones de fotografía con cupos.
- Consulta de la propia credencial sin conexión.
- Inicio de sesión único.
- Manual de usuario específico: el que existe es una plantilla genérica que no describe este
  sistema.

**A medias o frágil**
- Se puede emitir a una persona pendiente, inactiva o sin foto.
- La vigencia no se elige ni se prorroga; no hay credenciales sin vencimiento desde el panel.
- Motivo de anulación libre, sin causales normalizadas (pérdida, robo, término de funciones,
  error de datos), lo que impide estadísticas y reglas por causal.
- Eliminar una persona borra su historial de credenciales: se pierde la evidencia de qué se
  emitió y anuló, y los QR ya impresos pasan a «no encontrado» en vez de «revocada».
- Poner a una persona como inactiva no anula su credencial: sigue saliendo vigente.
- Editar el nombre, el cargo o la unidad cambia lo que muestra una credencial ya emitida, sin
  reemitir; la credencial no es una fotografía fija de los datos al emitir. Lo mismo si se cambia
  la plantilla. Lo impreso y lo verificado pueden divergir.
- La página pública no muestra fecha de vencimiento ni fecha de consulta, y no distingue entre
  «revocada por pérdida» (señal de alerta) y «reemplazada por una nueva».
- Las verificaciones no se registran: no se sabe cuántas veces ni cuándo se consultó una
  credencial, ni se detecta un patrón anómalo.
- El titular no interviene: no recibe aviso, no puede reportar pérdida, no puede ver su
  credencial.
- Sin avisos de vencimiento próximo.
- Sin firma electrónica ni verificación sin conexión: si el servicio está caído, no se puede
  verificar nada.
- Formulario público abierto a cualquiera que conozca la dirección, protegido solo por tope de
  frecuencia y aprobación posterior; no comprueba que quien se inscribe sea funcionario.
- No se observa aviso de privacidad ni base de licitud mostrada en el formulario público ni en la
  página de verificación.
- Accesibilidad de la página pública heredada de un diseño copiado; no se pudo confirmar que
  cumpla la norma exigible a sitios del Estado.

**Generalización a otros titulares**
El sistema solo conoce «funcionario de una unidad». Un producto para varios municipios debería
tratar la credencial como un tipo configurable:
- *Tipos de titular*: inspectores, fiscalizadores, feriantes y comerciantes con permiso,
  voluntarios, personal de empresas contratistas, dirigentes, conductores autorizados.
- *Tipos de documento*: credencial de identificación, permiso (con rubro, lugar y horario
  autorizados), autorización temporal, distintivo de vehículo.
- *Campos por tipo*: definir qué datos lleva cada tipo y **cuáles se muestran al público**,
  porque no es lo mismo un inspector (conviene mostrar atribuciones) que un feriante (conviene
  mostrar el puesto y el rubro, no datos personales de más).
- *Vigencia por tipo*: plazos distintos, fechas fijas de temporada, renovación con conservación
  de historial, suspensión temporal además de anulación.
- *Causales por tipo* y efectos distintos (por ejemplo, anulación por sanción).
- *Flujo de aprobación* opcional: solicitud, revisión, aprobación por una jefatura, emisión.
- *Plantillas por tipo y por unidad*, con frente y reverso, y tamaños distintos.
- *Titulares que no son personas*: un puesto, un vehículo, un local.
- *Multi-institución*: cada municipio con su identidad visual, su dominio de verificación, su
  catálogo y sus datos aislados.
- *Prueba de autenticidad reforzada*: documento firmado electrónicamente, verificable sin
  conexión, con sello de tiempo; y página de verificación que muestre de forma inequívoca qué
  institución responde.
- *Vida del titular*: portal o billetera móvil, aviso de emisión y vencimiento, reporte de
  pérdida con anulación inmediata.
- *Para el verificador*: modo de fiscalización con registro de la verificación, y texto claro de
  qué hacer si el estado no es vigente.
- *Gestión*: emisión masiva, cola de impresión con integración a impresoras de tarjetas, tablero
  de vencimientos, registro de verificaciones, reportes por unidad y por causal.
