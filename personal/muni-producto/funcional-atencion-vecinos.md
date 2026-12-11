# Descripción funcional — sistema de atención de vecinos (lectura de sala limpia)

Documento de «lector». Describe qué hace el sistema existente desde el punto de vista de quienes lo usan.
No contiene nada de su construcción interna. Se leyó la versión más reciente de la rama de integración,
no la copia local (que estaba atrasada). Donde la documentación y el comportamiento real difieren, se indica.

---

## 1. Propósito y problema que resuelve

Es la mesa de entrada digital de una municipalidad para lo que la comunidad le plantea: reclamos, solicitudes,
sugerencias, denuncias, consultas de información y felicitaciones. El vecino ingresa su caso, recibe un folio y
un enlace personal de seguimiento; una unidad central de atención lo revisa, lo deriva a una o varias unidades
municipales, reúne lo que cada una responde y emite una respuesta oficial única, con documento formal.

Resuelve tres problemas: que los casos no se pierdan entre unidades (queda historial y responsable por área),
que el vecino pueda saber en qué va su caso sin llamar ni ir al mesón, y que la municipalidad pueda demostrar
qué hizo con cada caso y quién tocó qué dato (bitácora, firma de conformidad, documento sellado).

Además incorpora un módulo de atención presencial de derechos sobre datos personales (acceso, rectificación,
supresión, oposición y portabilidad).

---

## 2. Actores y roles

### Ciudadano (vecino)
- No tiene cuenta ni contraseña. Se identifica con su número de identificación nacional y nombre al ingresar un caso.
- Ingresa casos por formulario web; puede adjuntar fotos y marcar el lugar en un mapa.
- Consulta el estado de **un** caso mediante su enlace personal (no adivinable). No hay búsqueda por
  identificación ni por folio.
- Descarga la respuesta oficial y los documentos que la municipalidad decidió entregarle.
- Firma, si quiere, una constancia de que tomó conocimiento de la respuesta.
- Ejerce sus derechos sobre datos personales solo presencialmente, en el mesón.

### Mesa de atención — encargado
- Ve todos los casos de la municipalidad.
- Registra casos a nombre de un vecino (teléfono o presencial).
- Asigna urgencia, deriva a una o más unidades, conversa con cada unidad en su hilo.
- Decide el resultado final (resuelto o rechazado), redacta la respuesta oficial y elige qué evidencia se entrega.
- Corrige casos mal ingresados, corrige la ficha del vecino, reasigna un caso a otra persona, da de baja casos.
- Recibe **y resuelve** solicitudes de derechos sobre datos personales.

### Mesa de atención — apoyo
- Igual que el encargado en la gestión diaria de casos.
- En derechos sobre datos personales solo **recibe** la solicitud; no la resuelve (separación deliberada).

### Encargado de unidad (área)
- Ve únicamente los casos derivados a su departamento; si su cuenta está acotada a una oficina, solo los de esa oficina.
- Responde su derivación: la cierra, la rechaza o la deja en pausa, siempre con explicación, y puede adjuntar evidencia.
- Conversa con la mesa de atención en el hilo de su derivación. No ve los hilos de otras unidades del mismo caso.
- Puede corregir el punto del mapa del caso (es quien va a terreno).
- Puede capturar en su dispositivo la firma del vecino, con el vecino presente.
- No cambia el estado general del caso, no deriva, no ve indicadores.

### Director de departamento
- Solo lectura sobre los casos de su departamento.
- Ve indicadores, planilla y acta, siempre acotados a su departamento.

### Administrador (alta dirección)
- Solo lectura sobre todos los casos.
- Ve indicadores globales, incluida la distribución por departamento y la alerta del caso abierto más antiguo.

### Superadministrador
- Único que crea y edita cuentas de funcionarios, departamentos y oficinas.
- Único que ve la bitácora de auditoría.
- Único que ve la papelera de casos y restaura lo eliminado.
- Solo lectura sobre los casos (no los gestiona).

### Permisos adicionales por cuenta
Además del rol, a una cuenta se le pueden otorgar individualmente cinco permisos: ver todos los casos,
resolver/cambiar estado, registrar casos a nombre de un vecino, asignar urgencia y ver indicadores.
La pantalla de cuentas avisa cuáles ya vienen incluidos en cada rol.

### Automatismos
- Asistente conversacional por mensajería instantánea (construido, **hoy inactivo**: no hay proveedor conectado).
- Cálculo automático de la ubicación a partir de la dirección escrita.
- Envío de correos de aviso.
- Sellado electrónico del documento de respuesta firmado y reintento nocturno de lo que no se pudo sellar.
- Registro de cada lectura de datos personales en un registro central, con reintento nocturno.
- Revisión antivirus de adjuntos.
- Filtros contra envíos automatizados y topes de uso.

---

## 3. Catálogo de tareas (en el orden del recorrido real)

### 3.1 Ingresar un caso por la web
- **Qué es:** el vecino presenta su caso sin crear cuenta.
- **Pasos:** elige «ingresar solicitud» en la portada; escribe identificación y nombre (obligatorios), y si quiere
  teléfono, correo y dirección de contacto; elige el tipo (información, reclamo, sugerencia, felicitación,
  solicitud, denuncia); escribe la dirección donde ocurre el problema (con sugerencias mientras escribe) y,
  si lo pide, abre un mapa para fijar el punto exacto; describe el caso; adjunta hasta cinco fotos; marca que
  leyó el aviso de privacidad; envía.
- **Qué confirma el sistema:** muestra el folio y el enlace personal de seguimiento, pidiendo guardarlo. Si dejó
  correo, le llega el mismo enlace por correo. Si reenvía por impaciencia el mismo intento, recibe el mismo folio,
  no un caso duplicado.
- **Quién:** ciudadano.

### 3.2 Ingresar un caso por mensajería instantánea (inactivo)
- **Qué es:** un asistente que hace las mismas preguntas del formulario, una por una.
- **Pasos:** el vecino escribe; el asistente saluda y pide identificación, nombre, correo (se puede omitir),
  tipo (menú numerado), dirección del problema, descripción y una foto (se puede omitir); muestra un resumen y
  pide confirmar. El vecino puede cancelar en cualquier momento con una palabra. El teléfono se toma del número
  desde el que escribe. Si deja de responder un día, la conversación se da por abandonada.
- **Qué confirma el sistema:** responde con el folio y el enlace de seguimiento. Si la foto no pasa el antivirus,
  pide otra; si el antivirus no está disponible, pide reintentar la confirmación más tarde.
- **Quién:** ciudadano y automatismo. **Estado real:** construido y probado, sin tráfico real. La presentación
  general del sistema lo anuncia como disponible; el informe de privacidad lo declara inactivo.

### 3.3 Registrar un caso a nombre de un vecino
- **Qué es:** la mesa de atención ingresa el caso de quien llama o se presenta.
- **Pasos:** mismo formulario que el público, más el canal (telefónico o presencial). No se muestra la casilla del
  aviso de privacidad. Si la identificación ya existe, la pantalla advierte que los datos de contacto que se
  escriban reemplazarán los de la ficha.
- **Qué confirma el sistema:** abre la ficha del caso con el folio; en el historial queda quién lo registró y por
  qué canal. Avisa por correo al resto de la mesa de atención (no a quien lo registró) y al vecino si hay correo.
- **Quién:** mesa de atención (o cuenta con el permiso de registrar).

### 3.4 Revisar la bandeja
- **Qué es:** lista de casos que el funcionario puede ver, ordenada por urgencia y luego por fecha.
- **Pasos:** la mesa de atención tiene tres vistas: «por resolver» (recién ingresados, o derivados en que alguna
  unidad ya respondió), «derivados» (esperando a las unidades) e «historial» (todo). Se filtra por estado, tipo,
  urgencia y texto (folio, identificación o nombre del vecino). Las unidades ven una sola lista con lo suyo.
- **Qué confirma el sistema:** una cuenta sin departamento asignado no ve ningún caso.
- **Quién:** todos los funcionarios, cada uno con su alcance.

### 3.5 Abrir la ficha de un caso
- **Qué es:** vista completa: datos del vecino, descripción, fotos, mapa, derivaciones con sus hilos, evidencia e
  historial (ingreso, cada derivación, cada respuesta de unidad, cada cambio de estado, con autor y fecha).
- **Qué confirma el sistema:** deja constancia de que ese funcionario leyó datos personales de ese vecino.
  Si la ubicación fue calculada automáticamente, lo advierte como aproximada.
- **Quién:** quien tenga alcance sobre el caso.

### 3.6 Asignar urgencia
- **Qué es:** marcar el caso como urgencia alta, media o baja para priorizar el trabajo de la unidad.
- **Quién:** mesa de atención (o cuenta con el permiso). La unidad la ve, no la cambia.

### 3.7 Derivar a una o varias unidades
- **Qué es:** enviar el caso a los departamentos (y opcionalmente a una oficina dentro de cada uno) que deben actuar.
- **Pasos:** se eligen una o más unidades en un solo envío; cada una puede llevar un mensaje inicial propio.
- **Qué confirma el sistema:** el caso pasa a «derivado»; cada unidad recibe un correo; queda en bitácora e historial.
  Se puede volver a derivar a más unidades mientras el caso no esté finalizado.
- **Quién:** mesa de atención.

### 3.8 Conversar en el hilo de una derivación
- **Qué es:** mensajería interna entre la mesa de atención y cada unidad, separada por derivación.
- **Qué confirma el sistema:** avisa por correo a «la otra parte». El hilo se cierra a nuevos mensajes cuando el
  caso queda finalizado.
- **Quién:** mesa de atención (en cualquier hilo) y la unidad (solo en el suyo).

### 3.9 Responder una derivación
- **Qué es:** la unidad informa el resultado de su parte.
- **Pasos:** elige cerrada, rechazada o en pausa; escribe la explicación (obligatoria); puede adjuntar evidencia
  (fotos o documentos).
- **Qué confirma el sistema:** el cambio aparece como evento en el hilo y en el historial del caso; avisa por correo
  a la mesa de atención; el caso vuelve a la vista «por resolver» de la mesa.
- **Quién:** encargado de la unidad correspondiente.

### 3.10 Corregir la ubicación en el mapa
- **Qué es:** mover el punto cuando el cálculo automático cayó mal.
- **Qué confirma el sistema:** la ubicación deja de figurar como aproximada; queda en la bitácora el antes y el después.
- **Quién:** mesa de atención y la unidad a la que se derivó, mientras el caso esté abierto.

### 3.11 Ver el mapa de casos
- **Qué es:** mapa con los casos visibles para el funcionario, agrupados por zona, con los mismos filtros de la bandeja
  y una tabla equivalente accesible. Lista aparte los casos sin ubicación.
- **Qué confirma el sistema:** los puntos muestran folio, tipo, estado, urgencia, dirección y fecha; nunca el nombre
  ni la identificación del vecino. Si hay demasiados puntos, corta y lo avisa.
- **Quién:** todos los funcionarios, con su alcance.

### 3.12 Previsualizar y emitir la respuesta oficial (cierre)
- **Qué es:** la mesa de atención da el caso por resuelto o rechazado con una respuesta formal.
- **Pasos:** redacta la respuesta oficial (obligatoria para finalizar); puede subir evidencia nueva; marca, una por
  una, qué evidencias se incluyen en lo que recibe el vecino; puede generar una vista previa del documento antes
  de guardar; confirma.
- **Qué confirma el sistema:** el caso queda finalizado e inmutable en su gestión. Se envía al vecino un correo con
  la respuesta, el documento formal adjunto (con las fotos «antes» del vecino y «después» de la gestión) y, aparte,
  los documentos no fotográficos seleccionados. El correo incluye el enlace para firmar conformidad.
- **Quién:** mesa de atención.

### 3.13 Consultar el estado (seguimiento público)
- **Qué es:** el vecino abre su enlace personal.
- **Qué confirma el sistema:** muestra folio, estado, fecha de ingreso y, si está finalizado, fecha de resolución,
  descarga de la respuesta oficial y de los documentos entregados. No muestra nada de la gestión interna
  (unidades, mensajes, funcionarios). Quien perdió el enlace debe contactar a la oficina con su folio.
- **Quién:** ciudadano.

### 3.14 Firmar conformidad
- **Qué es:** constancia manuscrita en pantalla de que el vecino tomó conocimiento del resultado (no de que esté de acuerdo).
- **Pasos:** desde su enlace, el vecino dibuja su firma; o un funcionario con acceso al caso la captura en su
  dispositivo con el vecino presente.
- **Qué confirma el sistema:** registra la firma, cuándo y, si fue en terreno, qué funcionario la capturó. Luego
  genera el documento final con un código de verificación y lo sella electrónicamente; desde entonces el vecino
  descarga exactamente ese documento sellado.
- **Quién:** ciudadano, o funcionario en su presencia. Es opcional y solo una vez.

### 3.15 Corregir un caso mal ingresado
- **Qué es:** arreglar errores sin reingresar el caso.
- **Pasos:** desde la ficha, en tres acciones separadas: (a) el caso: tipo, dirección, descripción, fotos y, si
  existe, la respuesta oficial; (b) la ficha del vecino: nombre, teléfono, correo, dirección de contacto;
  (c) cambiar la identificación, con motivo escrito.
- **Qué confirma el sistema:** todo queda en bitácora con antes y después. Corregir no reenvía avisos ni la respuesta.
  Si cambia la dirección, la ubicación se recalcula sola, salvo que alguien la haya fijado a mano.
- **Quién:** mesa de atención (o cuenta con permiso de resolver que además pueda ver el caso).

### 3.16 Corregir un mensaje o comentario
- **Qué es:** arreglar un texto mal escrito en un hilo o en el historial.
- **Qué confirma el sistema:** el texto queda marcado como editado, con quién y cuándo. Los avisos automáticos
  (cierre, rechazo, pausa de una unidad) no se pueden corregir.
- **Quién:** mesa de atención.

### 3.17 Dar de baja un caso y restaurarlo
- **Qué es:** retirar un caso ingresado por error.
- **Pasos:** quien lo da de baja escribe un motivo obligatorio. El caso desaparece de bandejas, mapa, indicadores y
  del enlace público, pero se conserva íntegro en una papelera.
- **Qué confirma el sistema:** la papelera muestra folio, tipo, cuándo, quién y por qué. Restaurar deja su propio registro.
- **Quién:** da de baja la mesa de atención; ve la papelera y restaura solo el superadministrador (dos personas
  distintas a propósito).

### 3.18 Ver indicadores, exportar planilla y generar acta
- **Qué es:** panel de gestión con filtros por departamento, estado, tipo, urgencia, fechas y texto.
- **Qué confirma el sistema:** la planilla y el acta usan el mismo recorte que el panel; la descarga de la planilla
  queda en bitácora con la cantidad de filas, y cada fila exportada cuenta como lectura de datos del vecino.
- **Quién:** administrador y superadministrador (global), director (su departamento), y cuentas con el permiso.

### 3.19 Administrar departamentos y oficinas
- **Qué es:** mantener el organigrama de derivación.
- **Pasos:** crear un departamento con sus oficinas en un solo paso; renombrar; agregar oficinas; eliminar (va a
  una papelera y se puede restaurar).
- **Quién:** superadministrador.

### 3.20 Administrar cuentas de funcionarios
- **Qué es:** crear, editar, desactivar y reactivar cuentas; asignar rol, departamento, oficina y permisos adicionales;
  cambiar contraseñas.
- **Qué confirma el sistema:** cambiar la contraseña cierra las sesiones abiertas de esa cuenta.
- **Quién:** superadministrador.

### 3.21 Entrar al panel
- **Qué es:** acceso con identificación y contraseña, más un código temporal de una aplicación autenticadora.
- **Pasos:** en el primer ingreso se enrola el segundo factor y se entregan códigos de respaldo de un solo uso, que
  se muestran una única vez y se pueden regenerar. Quien perdió el teléfono entra con un código de respaldo
  (y recibe aviso por correo de que se usó).
- **Quién:** todo funcionario.

### 3.22 Recuperar la contraseña (apagado)
- **Qué es:** enlace de recuperación por correo, de vigencia corta, que exige además el segundo factor.
- **Estado real:** existe pero está deshabilitado mientras el correo saliente no sea institucional. Hay además
  procedimientos de rescate que solo puede ejecutar el personal técnico.

### 3.23 Atender derechos sobre datos personales (mesón)
- **Qué es:** tramitar acceso, rectificación, supresión, oposición y portabilidad.
- **Pasos:** el funcionario busca a la persona por identificación o nombre; verifica identidad contra el documento
  que presenta; si no se conoce la fecha de nacimiento, la acredita indicando con qué documento; registra qué
  derecho ejerce y quién (titular, representante legal o apoderado, con el documento que lo acredita); otro
  funcionario resuelve con fundamento.
- **Qué confirma el sistema:** cada solicitud tiene expediente, fecha de vencimiento y semáforo; el expediente de
  acceso se puede descargar e incluye la ficha y todos los casos de la persona, también los dados de baja.
- **Quién:** recibe la mesa de atención (encargado y apoyo); resuelve el encargado.

### 3.24 Revisar la bitácora de auditoría
- **Qué es:** consulta de quién hizo qué y cuándo, filtrable por categoría (cuenta, organigrama, sesión, caso,
  seguridad), texto y fechas, con el detalle de antes y después.
- **Quién:** superadministrador.

---

## 4. Estados y transiciones

### Estados del caso
- **Pendiente:** recién ingresado, sin derivar.
- **Derivado:** enviado a una o más unidades.
- **Resuelto** y **Rechazado:** estados finales.

### Reglas de transición del caso
- Todo caso nace pendiente, por cualquier canal.
- Al derivar por primera vez pasa automáticamente a derivado.
- La mesa de atención puede finalizar un caso (resuelto o rechazado) desde pendiente o desde derivado; no es
  obligatorio derivar ni esperar a que todas las unidades respondan.
- Para finalizar es obligatoria la respuesta oficial.
- La mesa de atención puede devolver un caso derivado a pendiente mientras no esté finalizado.
- **Un caso finalizado no se reabre.** Nadie puede cambiar su estado, derivarlo de nuevo, ni escribir en sus hilos;
  las unidades que no alcanzaron a responder ya no pueden hacerlo.
- El vecino ve exactamente estos cuatro estados; nunca ve los estados internos de cada unidad.

### Estados de cada derivación (independientes entre sí)
- **Pendiente:** la unidad aún no responde.
- **Cerrada:** la unidad resolvió su parte.
- **Rechazada:** la unidad indica que no le corresponde o no procede.
- **En pausa:** la unidad no puede avanzar (por ejemplo, falta de recursos) y lo explica.
- La unidad puede cambiar su respuesta mientras el caso siga abierto. Solo la unidad destinataria cambia su
  derivación; la mesa de atención no puede cerrarla por ella.

### Bloqueos posteriores al cierre
- Finalizado **sin** firma: los datos del caso y la respuesta oficial aún se pueden corregir.
- Con firma capturada (o sello emitido o en curso): los datos y la respuesta quedan bloqueados; solo se pueden
  corregir mensajes y comentarios.
- La firma solo se admite sobre un caso finalizado y no se reemplaza.
- Dar de baja solo se permite sobre casos no finalizados.

---

## 5. Reglas de negocio y validaciones

Leyenda: **[N]** deriva de una norma chilena general · **[L]** parece decisión o costumbre local · **[T]** resguardo
técnico o de seguridad razonable para cualquier producto.

### Identidad y ficha del vecino
- La identificación nacional se valida (dígito verificador) y se guarda en una forma única; no puede empezar con cero. [T]
- Una persona tiene una sola ficha, identificada por su identificación; todos sus casos cuelgan de ella. [L]
- El formulario público **no** puede sobrescribir los datos de contacto de una ficha existente (evita que un tercero
  redirija los avisos de otra persona); solo completa una ficha nueva. Un funcionario sí puede. [T]
- Nombre obligatorio; teléfono, correo y dirección de contacto opcionales. [L]
- Reasignar un caso a otra identificación mueve solo ese caso, exige motivo, no modifica la ficha de destino si ya
  existe, crea una ficha sin datos de contacto si no existe, y **renueva el enlace público** (el anterior deja de
  servir); se envía el enlace nuevo al titular correcto si tiene correo y no se ha opuesto. [T]
- La identificación y la fecha de nacimiento no son rectificables por el vecino (las acredita el registro civil). [N: lógica de identidad]
- No se puede eliminar la ficha de una persona que tiene casos; la única salida es la anonimización. [L]

### Caso
- Seis tipos fijos: información, reclamo, sugerencia, felicitación, solicitud, denuncia. [L]
- Descripción entre 10 y 2.000 caracteres; dirección del problema obligatoria. [L]
- Hasta 5 fotos por caso, solo imagen, con tope de peso y de dimensiones; se les quitan los metadatos y se
  registra una huella de integridad, quién la subió y cuándo. [T/L]
- Evidencia de gestión: hasta 5 archivos por envío, imágenes o documentos de oficina/PDF, con tope de peso. [L]
- La ubicación exige latitud y longitud juntas y dentro de rango; la fijada por una persona prevalece sobre la calculada. [T]
- Urgencia en tres niveles, opcional. [L]
- Respuesta oficial hasta 5.000 caracteres; explicación de la unidad obligatoria en todo cambio de su derivación. [L]
- La oficina elegida al derivar debe pertenecer al departamento elegido. [T]
- Folio legible y correlativo, sin saltos ni duplicados, que reinicia cada mes; tope de 9.999 casos por mes. [L]
- El enlace público es la única credencial del vecino; el folio por sí solo no abre nada. [T]
- Solo se entregan públicamente los documentos marcados para la respuesta, y solo cuando el caso está finalizado. [T]

### Avisos
- Al vecino se le escribe solo en dos momentos: al ingresar y al finalizar. No hay avisos intermedios. [L]
- Sin correo, el vecino no recibe ningún aviso. [L]
- A los funcionarios se les avisa solo por correo; si varias cuentas comparten buzón, llega una sola vez. [L]
- Si el vecino se opuso a los avisos, no se le escribe más; su caso se sigue atendiendo. [N: Ley 21.719, con interpretación local pendiente de validación jurídica]

### Organización y cuentas
- Nombre de departamento único; nombre de oficina único dentro de su departamento. [T]
- No se elimina un departamento u oficina con casos, ni un departamento con oficinas. [T]
- Identificación de funcionario única; dos cuentas pueden compartir correo. [L]
- El superadministrador no puede desactivarse ni quitarse su propio rol. [T]
- Una cuenta desactivada no entra. [T]
- Segundo factor obligatorio para todo el panel; sin opción de «recordar sesión». [T]

### Topes de uso (órdenes de magnitud)
- Ingreso público: pocos envíos por minuto por origen; con fotos, un tope más estricto por diez minutos y por hora. [T]
- Consulta pública: pocos accesos por minuto por origen. [T]
- Edición de casos: 30 acciones de escritura por minuto por funcionario, compartidas entre todas las acciones. [T]
- Segundo factor: pocos intentos por minuto y un tope diario por cuenta que no se recupera al acertar. [T]
- Recuperación de contraseña: pocas solicitudes por hora. [T]
- Formularios sin sesión con trampa silenciosa contra envíos automatizados: al autómata se le responde igual que a
  una persona y el intento queda en bitácora. [T]

### Plazos
- **El sistema no tiene plazos de respuesta para los casos.** No hay fecha de vencimiento, ni días hábiles, ni
  alertas de atraso. No aplica los plazos del procedimiento administrativo (Ley 19.880) ni los de acceso a la
  información pública (Ley 20.285); el propio informe de privacidad deja anotado que la Ley 19.880 no se invoca
  y pide a la asesoría jurídica pronunciarse.
- Solicitudes de derechos sobre datos: 30 días corridos desde la recepción, con alerta cuando faltan 5 o menos. [N: Ley 21.719; el cómputo en días corridos está por confirmar]
- Notificación de brechas: 3 días, valor por omisión sin decisión formal. [N: Ley 21.719, por confirmar]
- Conservación propuesta: 5 años para la atención de casos y su ubicación, 2 años para reportes, 1 año para avisos. [L: propuesta interna sin aprobar]
- Base de licitud declarada: función legal municipal para atender casos y ubicarlos (Ley 18.695); consentimiento
  para los avisos; interés legítimo para los reportes. [N, con calificación pendiente]
- Mayoría de edad para ejercer derechos por sí mismo; menores actúan por su representante legal. [N]
- Accesibilidad web exigible a sitios del Estado. [N: Decreto 1/2015; el sistema tiene pruebas automáticas de accesibilidad en lo público]

---

## 6. Reportes, documentos e indicadores

### Documentos
- **Respuesta oficial** (PDF): folio, tipo, datos del vecino, dirección, descripción, fotos del vecino en cuadrícula,
  unidades que intervinieron, respuesta oficial, fotos de evidencia y, si existe, la firma. Tras la firma, versión
  sellada con código de verificación.
- **Acta de gestión** (PDF): resumen de indicadores del período filtrado, pensada para presentar al órgano colegiado municipal.
- **Planilla de casos** (hoja de cálculo): folio, tipo, estado, unidades derivadas, nombre e identificación del
  vecino, dirección del problema, fecha de ingreso, coordenadas y si la ubicación es exacta o aproximada.
  No incluye teléfono, correo ni dirección de contacto. Si el vecino se opuso, su nombre se reemplaza por una leyenda.
- **Expediente del titular** (derecho de acceso/portabilidad): ficha completa y todos sus casos con historial.
- **Vista previa** de la respuesta antes de emitirla.

### Indicadores
- Total de casos y cuántos resueltos, rechazados y pendientes; tasa de éxito (resueltos sobre el total).
- Cantidad por cada estado.
- Tiempo promedio de resolución por departamento (del ingreso al cierre como resuelto).
- Departamentos con mayor carga.
- Tipos de caso más frecuentes.
- Distribución por departamento, incluidos los sin derivar (solo alta dirección).
- Alerta del caso abierto más antiguo de toda la municipalidad (solo alta dirección).

### Otros
- Analítica de visitas del sitio público, propia y sin cookies.

---

## 7. Lo que el sistema hace solo

| Cuándo | Qué hace | Canal / destinatario |
|---|---|---|
| Al ingresar un caso | Avisa a toda la mesa de atención (salvo a quien lo registró) | Correo |
| Al ingresar un caso | Confirma al vecino con folio y enlace, si dejó correo | Correo |
| Al derivar | Avisa a los encargados de cada unidad destinataria | Correo |
| Al responder una unidad | Avisa a la mesa de atención | Correo |
| Mensaje nuevo en un hilo | Avisa a la otra parte | Correo |
| Al finalizar | Envía respuesta, documento formal, adjuntos y enlace de firma al vecino | Correo |
| Al reasignar un caso | Envía el enlace nuevo al titular correcto | Correo |
| Al usar un código de respaldo o cambiar la contraseña | Avisa al funcionario | Correo |
| Al ingresar sin punto en el mapa | Calcula la ubicación desde la dirección y la marca como aproximada; reintenta si el servicio falla | Interno |
| Al corregir la dirección | Recalcula la ubicación (si nadie la fijó a mano) | Interno |
| Al firmar | Genera el documento final y lo sella | Interno |
| Cada noche | Reintenta los sellos que no se pudieron emitir | Interno |
| Cada noche | Reintenta enviar al registro central las lecturas de datos que no llegaron | Interno |
| Al subir un archivo | Lo revisa con antivirus; si no puede revisarlo, lo rechaza | Interno |
| En todo acceso a una ficha o exportación | Registra la lectura de datos personales | Interno |

**No existen:** recordatorios de casos sin atender, escalamiento automático, alertas de vencimiento de casos,
avisos intermedios al vecino, avisos por mensajería o SMS, encuestas de satisfacción, cierre automático.
La purga automática por vencimiento del plazo de conservación existe pero está **apagada** a la espera de una
decisión de la municipalidad. No hay notificaciones dentro del panel: se eliminaron y todo va por correo.

---

## 8. Datos personales

### Categorías y finalidad
| Categoría | De quién | Para qué |
|---|---|---|
| Identificación (número nacional, nombre) | Vecino | Atender y responder el caso; reportes |
| Contacto (teléfono, correo, dirección) | Vecino | Avisos y contacto |
| Fecha de nacimiento (solo al ejercer derechos) | Vecino | Determinar si actúa por sí o por representante |
| Lugar del problema y coordenadas (puede coincidir con el domicilio) | Vecino | Ubicar el caso y ver concentración territorial |
| Texto libre de la descripción (puede contener una denuncia) | Vecino | Atender el caso |
| Fotografías y documentos | Vecino y gestión municipal | Evidencia del caso |
| Firma manuscrita en pantalla | Vecino | Constancia de toma de conocimiento |
| Dirección de red y momento del aviso de privacidad y de la firma | Vecino | Trazabilidad |
| Identificación, nombre, correo institucional, credenciales | Funcionarios | Acceso y auditoría |

### Medidas visibles
- Contacto del vecino cifrado en reposo; identificación y nombre no.
- Segundo factor obligatorio para todo funcionario, con códigos de respaldo de un solo uso.
- Acceso por rol y por unidad; una unidad no ve casos ni hilos de otra.
- Enlace público no adivinable; sin consulta por identificación ni folio.
- Adjuntos nunca públicos: se sirven solo tras comprobar permisos; al vecino solo lo marcado para él.
- Bitácora de auditoría con antes y después de cada corrección; los datos de contacto se guardan en ella
  enmascarados, con una huella que permite acreditar el valor sin exponerlo.
- Registro central de lecturas de datos personales, donde el vecino viaja bajo seudónimo.
- El mapa interno no muestra identidad; el seguimiento público no carga mapa.
- Hacia el servicio de geocodificación sale solo el texto de la dirección del problema; nunca la identidad ni el contacto.
- Aviso de privacidad con constancia de cuándo se aceptó (solo en el formulario público).
- Módulo de derechos con verificación de identidad presencial, separación entre quien recibe y quien resuelve, y expediente.
- Cese efectivo de avisos y de aparición del nombre en planillas cuando se acoge una oposición.
- Supresión como seudonimización: se vacían contacto y fecha de nacimiento y se reemplaza el nombre; la
  identificación y los casos se conservan.
- Pantallas con sesión sin caché de navegador; cambio de contraseña cierra sesiones.
- Los datos temporales de una conversación de mensajería se borran al terminar.
- Respaldos con retención, cifrados solo si se configuró la clave.

---

## 9. Integraciones externas (por tipo)

- Correo institucional saliente.
- Pasarela de mensajería instantánea (para el asistente; no conectada).
- Servicio de sello/firma electrónica de documentos, con verificación pública por código.
- Registro central de accesos a datos personales.
- Maestro de personas (entrega el seudónimo del vecino).
- Antivirus de archivos.
- Geocodificación de direcciones y sugerencias de direcciones al escribir (servicios públicos de cartografía
  abierta, fuera del país, sin contrato).
- Fondos cartográficos que descarga directamente el navegador.
- Analítica web propia.

Todas, salvo correo y cartografía, son servicios compartidos de la propia municipalidad; el sistema funciona
aunque varios no estén (con funciones degradadas).

---

## 10. Específico de esa municipalidad (no llevar a un producto genérico)

- Nombre, escudo, colores, dominio, buzones y textos de la municipalidad en pantallas, correos y documentos.
- El nombre de la unidad de mesa de entrada y sus dos cargos fijos (encargado y apoyo), embebidos como roles.
- El organigrama de dos niveles exactos (departamento y oficina) y los seis roles fijos.
- La lista cerrada de seis tipos de caso.
- El formato del folio (prefijo fijo de la unidad + año + mes + correlativo de cuatro dígitos) y su tope mensual.
- La comuna, región y país añadidos a toda búsqueda de dirección.
- El acta pensada para el concejo municipal y su diseño.
- La dependencia de servicios compartidos propios (sello, registro de accesos, maestro de personas, antivirus, mensajería).
- La costumbre de buzones de correo compartidos entre varias cuentas, y las reglas hechas a su medida
  (un aviso por buzón; vigencia corta del enlace de recuperación; recuperación apagada).
- La decisión de eliminar las notificaciones dentro del panel.
- Los plazos de conservación propuestos y el texto exacto que se promete al vecino que se opone.
- La atención de derechos solo presencial, con el mesón como único canal.
- Los procedimientos de rescate de cuentas ejecutados por personal técnico.
- Un solo idioma, sin modo oscuro, una sola institución por instalación.

---

## 11. Vacíos y dolores visibles

### Gestión del caso
- **Sin plazos ni vencimientos:** no hay fecha comprometida, semáforo, días hábiles ni feriados. El único indicio de
  atraso es «el caso abierto más antiguo».
- **Sin escalamiento ni recordatorios:** una derivación sin respuesta queda esperando indefinidamente.
- **Sin reapertura:** un caso finalizado es definitivo; el vecino disconforme debe ingresar otro.
- **Sin asignación a persona:** se deriva a una unidad, no a un responsable; no hay carga de trabajo individual.
- **Sin canal de vuelta del vecino:** no puede responder, aportar antecedentes, ni se le puede pedir información faltante.
- **Avisos mínimos al vecino:** solo al ingresar y al cerrar; nada cuando se deriva o se pausa.
- **Vecino sin correo queda a ciegas:** no hay SMS ni mensajería saliente.
- **Enlace perdido:** no hay autoservicio para recuperarlo; exige contactar a la oficina.
- **Sin encuesta de satisfacción** ni medición de calidad percibida.
- **Sin detección de duplicados** (mismo problema, misma dirección) ni agrupación de casos relacionados.
- **Clasificación pobre:** seis tipos, sin materias, subcategorías ni enrutamiento sugerido por tema.
- **Sin plantillas de respuesta**, sin base de conocimiento, sin respuestas frecuentes.
- **Denuncias sin tratamiento especial:** no hay anonimato ni reserva de identidad; la identificación es obligatoria siempre.
- **Pausa sin seguimiento:** no registra hasta cuándo ni qué falta de forma estructurada.
- **Sin distinción de trámites con plazo legal** (solicitudes de información pública, reclamos formales).

### Canales
- El asistente de mensajería está construido pero sin proveedor; la presentación del sistema lo anuncia como vigente.
- Los canales telefónico, presencial y de mensajería no informan el aviso de privacidad.
- No hay aplicación móvil, ni ingreso por correo, redes sociales o integración con una central telefónica.
- Notificaciones internas solo por correo; quien comparte buzón puede no enterarse.

### Indicadores
- Tiempo de resolución en promedio simple y solo de resueltos; sin medianas, sin tiempos por etapa (hasta derivar,
  hasta primera respuesta), sin cumplimiento de plazo, sin tendencia temporal ni comparación entre períodos.
- Un caso derivado a varias unidades cuenta en cada una; no se separa la responsabilidad de cada unidad.
- Sin mapa de calor ni rutas de terreno (anotados como siguiente ciclo).
- El acta no lleva identidad visual configurable ni firma.

### Privacidad y cumplimiento (pendientes documentados por el propio sistema)
- El registro de tratamientos es una propuesta no aprobada; bases de licitud, normas y plazos sin validar.
- No hay delegado de protección de datos designado ni responsable del buzón de privacidad.
- Los avisos por correo se fundan en consentimiento, pero el consentimiento no se captura en ninguna parte.
- La purga por vencimiento está apagada: hoy nada se elimina por plazo.
- La «anonimización» conserva la identificación; falta pronunciamiento sobre si basta.
- La bitácora de auditoría contiene datos del vecino (descripciones, direcciones, respuestas) en claro, sin plazo ni
  purga, y la supresión no la alcanza; tampoco entra al expediente de acceso.
- La descripción libre (posibles denuncias) y la identificación con el nombre no están cifradas.
- Transferencia internacional de direcciones a servicios cartográficos sin contrato ni garantías.
- Los derechos solo se ejercen presencialmente; sin vía digital.
- La suspensión del tratamiento durante una solicitud usa un valor por omisión sin decidir.
- No se declaran encargados de tratamiento (correo, alojamiento).
- Recuperación de contraseña apagada por depender de un remitente de correo no institucional.
- El antivirus puede estar en modo transitorio «sin revisión» mientras el servicio no exista.

### Producto
- Una sola institución por instalación; organigrama, roles, tipos y textos no configurables.
- Sin interfaz de configuración: los catálogos y plazos están fijos.
- Sin modo oscuro ni otros idiomas.
- Sin interfaz programática documentada para terceros ni integraciones con otros sistemas municipales de trámite.
- Sin acuerdos de nivel de servicio ni calendario laboral.

### Lo que un producto de nivel mundial haría mejor
- Plazos configurables por tipo de caso y por norma aplicable, con días hábiles, semáforos, recordatorios y
  escalamiento jerárquico automático.
- Reapertura y apelación con trazabilidad; conversación bidireccional con el ciudadano.
- Avisos multicanal elegidos por el ciudadano, con consentimiento registrado y revocable.
- Portal del ciudadano con todos sus casos, autenticado con identidad digital, sin depender de un enlace.
- Clasificación y enrutamiento asistidos, detección de duplicados y casos masivos por zona.
- Asignación a responsables, carga de trabajo, ausencias y reemplazos.
- Encuesta de satisfacción al cierre e indicadores de calidad.
- Indicadores con cumplimiento de plazo, tiempos por etapa, tendencias, comparativos y publicación de datos abiertos.
- Multi-institución real: organigrama, roles, catálogos, identidad visual, plazos y textos configurables por municipalidad.
- Privacidad completa: derechos por vía digital, retención automática activa, anonimización efectiva, bitácora con
  plazo propio, tratamiento reservado de denuncias.
- Accesibilidad certificada, modo oscuro, uso en terreno sin conexión.
