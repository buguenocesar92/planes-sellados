# Descripción funcional — registro y atención de personas con discapacidad (oficina municipal)

Documento de «lector» para sala limpia. Describe QUÉ hace el sistema existente desde el punto de vista del usuario. No contiene implementación, nombres internos, textos literales de interfaz ni datos de personas. La atribución normativa ([N], [L], [T]) es lectura del lector, no criterio jurídico.

Fuentes usadas: README, CHANGELOG, documentación técnica del propio sistema (wiki interna), pantallas y acciones del panel y de la interfaz de operador, reglas de permisos y roles, notificaciones, tareas programadas y nombres de pruebas automáticas. No se abrió ningún dato de personas ni secretos.

---

## 1. Propósito y problema que resuelve

Una oficina municipal de discapacidad necesita llevar el registro comunal de personas con discapacidad (con su credencial nacional y certificados), atenderlas en el mesón, agendar y controlar citas con profesionales, anotar las ayudas técnicas que requieren y los programas sociales asociados. El sistema reemplaza planillas y papel por una ficha única por persona, con historial de atenciones, agenda y alertas de vencimiento, protegiendo datos de salud. Una persona puede tener varias discapacidades registradas, cada una con su propia documentación.

## 2. Actores y roles

**Personas con acceso al sistema (funcionarios):**
- **Operador de atención (mesón/visitador):** usa la aplicación de operador (instalable en el móvil). Registra personas, registra atenciones, agenda citas, consulta fichas e historial. No entra al panel de gestión. En la agenda solo ve y opera las citas que tiene asignadas.
- **Profesional:** en la práctica es cualquier usuario del equipo al que se le asigna una cita; atiende, cierra o reagenda sus propias citas. No existe un rol «profesional» separado.
- **Coordinación (jefatura de la oficina):** además de lo anterior, accede al panel de gestión: ve todas las citas, calendario global, reporte de agenda, mapa de personas, reporte comunal exportable, indicadores, solicitudes de derechos de datos personales (recibir y resolver), alertas de credenciales por vencer. Puede asignar citas a cualquier profesional.
- **Coordinación de agenda:** rol acotado. Solo reprograma citas de todos en el calendario global y consulta fichas en modo lectura.
- **Administración técnica:** todo lo anterior más gestión de usuarios, roles, permisos, catálogos, bitácora de actividad y tours guiados. Los permisos de cada rol son editables por pantalla sin tocar código.

**Personas sin acceso:**
- **La persona atendida:** no tiene cuenta ni portal. Recibe avisos por correo si tiene correo registrado. Sus derechos sobre datos (acceso, rectificación, supresión, oposición) se tramitan en el mesón con verificación presencial de la cédula.
- **Tutor o cuidador:** se registra como dato asociado a la persona (nombre, documento, teléfono, parentesco). No tiene acceso ni recibe avisos propios; los avisos van al correo de la persona atendida.

**Automatismos:** ver sección 7.

## 3. Catálogo de tareas (en el orden del recorrido real)

### T1. Ingresar al sistema
- **Qué es:** autenticarse con usuario y contraseña más un segundo factor.
- **Pasos:** correo y contraseña; código de un solo uso enviado por correo (el sistema también contempla aplicación autenticadora, llaves de acceso del dispositivo, códigos de rescate y «dispositivo de confianza»); entrar a la aplicación de operador o al panel según el permiso. Existe recuperación de contraseña por correo.
- **Qué confirma el sistema:** acceso o rechazo con mensaje neutro (no revela si la cuenta existe); aviso de cierre de sesión por inactividad.
- **Quién:** todos los funcionarios.

### T2. Ver el resumen del día
- **Qué es:** pantalla inicial con cifras: personas registradas, atenciones de hoy, fichas de discapacidad, atenciones pendientes, citas próximas, últimas atenciones y distribución por tipo de discapacidad.
- **Pasos:** entrar; las cifras se actualizan sin recargar.
- **Qué confirma:** números del equipo; el operador ve solo sus citas próximas, la coordinación ve las globales.
- **Quién:** operador, coordinación.

### T3. Registrar a una persona (alta unificada persona + discapacidad)
- **Qué es:** abrir la ficha de una persona y declarar una o más discapacidades en un solo formulario.
- **Pasos:**
  1. Elegir tipo de documento (RUN por omisión; también pasaporte u otro) e ingresar el número. El RUN se valida (dígito verificador) y se formatea solo; un pasaporte no se reformatea.
  2. Opcional: leer la cédula por fotografía para autocompletar RUN y nombres (si el servicio está activo; la imagen no se guarda).
  3. El sistema consulta el registro central de personas del ecosistema municipal y, si la persona ya existe allí, autocompleta datos y avisa en qué otros sistemas municipales ya está.
  4. Completar nombres, apellidos, fecha de nacimiento, sexo, teléfono, correo, dirección, sector y ubicación en mapa (buscando sugerencias de dirección o pegando coordenadas).
  5. Opcional: tutor o cuidador con documento (RUT validado o pasaporte) y parentesco.
  6. Por cada discapacidad: tipo, estado de la credencial nacional (vigente, vencida, en trámite, no tiene), cómo se entregó la credencial (la entrega y sube archivo, no la entrega, no aplica), fecha de vencimiento, estado del certificado médico (presentado, pendiente, no aplica) y su modalidad de entrega, pensión básica solidaria (sí, no, en trámite), programa social, descripción clínica libre y ayudas técnicas requeridas.
  7. Consentimiento: adjuntar documento firmado escaneado, o firma capturada en pantalla, o registrar consentimiento verbal/asistido (alternativa accesible operada por teclado).
  8. Guardar.
- **Qué confirma el sistema:** mensaje de éxito; si el documento ya existe con discapacidad registrada, lleva a la ficha existente avisando del duplicado; si existe en otro sistema municipal sin ficha aquí, ofrece asociar y reutilizar los datos; errores de campo descritos en texto (RUN inválido, teléfono mal formado, nacimiento no anterior a hoy, falta tipo de discapacidad, falta archivo cuando se dijo que se entregaba).
- **Quién:** operador, coordinación.

### T4. Validar un documento con lectura automática (opcional)
- **Qué es:** comprobar que el RUN impreso en una credencial o certificado subido coincide con el de la persona.
- **Pasos:** en la edición de la ficha desde el panel, usar la acción de validar sobre el archivo.
- **Qué confirma:** coincide, parece de otra persona (muestra el RUN detectado) o no se pudo leer/servicio no disponible; la decisión final es manual. Cada uso queda en la bitácora de accesos.
- **Quién:** operador, coordinación (panel).

### T5. Buscar y consultar la ficha de una persona
- **Qué es:** listado paginado con búsqueda y ficha completa (datos, discapacidades, documentos, ayudas, programa, atenciones, citas).
- **Pasos:** buscar por documento o nombre; abrir la ficha; desde ella iniciar una atención o una cita.
- **Qué confirma:** la ficha muestra los documentos solo a quien tiene permiso de ver fichas; abrir o descargar un documento queda registrado.
- **Quién:** operador, coordinación, coordinación de agenda (solo lectura).

### T6. Editar datos de la persona y sus fichas (panel)
- **Qué es:** modificar datos personales, discapacidades, ayudas, atenciones desde el panel de gestión, con filtros y acciones.
- **Pasos:** abrir la persona en el panel; editar secciones; guardar. Hay acción de «resumen asistido» del historial (ver T14).
- **Qué confirma:** el panel indica con una marca si la persona tiene un bloqueo vigente de tratamiento por solicitud de derechos, para no exportarla ni escribirle.
- **Quién:** coordinación, administración.

### T7. Registrar una atención en mesón
- **Qué es:** anotar una atención ya realizada o en curso.
- **Pasos:** buscar y elegir persona; elegir tipo de atención; fecha (no futura) y hora (no futura si es hoy); estado (en proceso por omisión; también pendiente, completada, derivada, cancelada); funcionario (el operador queda fijado a sí mismo; coordinación puede indicar otro); observaciones; guardar.
- **Qué confirma:** mensaje de éxito y paso al historial. Si la atención queda «completada», la persona recibe un correo si tiene dirección registrada.
- **Quién:** operador, coordinación.

### T8. Consultar el historial de atenciones
- **Qué es:** línea de tiempo de todas las atenciones.
- **Pasos:** filtrar por persona, tipo, estado y rango de fechas; atajos «atenciones de hoy» y «atenciones pendientes».
- **Qué confirma:** listado paginado; el panel también permite filtrar y editar.
- **Quién:** operador, coordinación.

### T9. Agendar una cita
- **Qué es:** reservar fecha y hora con un profesional para una persona.
- **Pasos:** elegir persona; fecha (hoy o futura; mañana propuesta); hora (09:00 propuesta; opcional); profesional del equipo (obligatorio; por omisión el propio usuario; se puede filtrar por rol); tipo de atención (opcional); motivo; guardar.
- **Qué confirma:** mensaje de éxito. Rechaza con mensaje claro si el profesional ya tiene otra cita a esa fecha y hora, o si la persona ya tiene otra cita a esa fecha y hora; rechaza horas pasadas el mismo día. Sin hora definida no se detectan choques. Se envía correo de confirmación a la persona si tiene correo.
- **Quién:** operador, coordinación.

### T10. Confirmar, iniciar, cerrar o dar por no asistida una cita
- **Qué es:** seguimiento del estado de la cita.
- **Pasos:** desde la agenda cambiar estado a confirmada o en proceso; cerrar como cancelada o «no asistió» indicando motivo de cierre opcional.
- **Qué confirma:** mensaje con el nuevo estado. Una cita ya atendida no se puede cerrar ni mover. Una cita ajena se ve como inexistente (el operador solo opera las suyas).
- **Quién:** profesional asignado; coordinación y coordinación de agenda ven todas.

### T11. Atender una cita
- **Qué es:** concretar la cita y generar automáticamente la atención en el historial.
- **Pasos:** en la agenda pulsar «atender».
- **Qué confirma:** la cita pasa a atendida de forma definitiva y aparece una atención «completada» con el tipo, hora y motivo de la cita (si la cita no tenía tipo, usa el tipo genérico del módulo). Impide atender dos veces la misma cita. La persona recibe aviso por correo de atención completada.
- **Quién:** profesional asignado, coordinación.

### T12. Reagendar una cita (formulario, arrastre en calendario personal o calendario global)
- **Qué es:** cambiar fecha y hora; la cita vuelve a «agendada».
- **Pasos:** elegir nueva fecha y hora, o arrastrar el evento en el calendario. En vista de mes sin hora se conserva la hora anterior.
- **Qué confirma:** aviso de éxito o motivo del rechazo: formato inválido, fecha pasada, hora pasada hoy, cita ya atendida, choque de franja del profesional o de la persona.
- **Quién:** profesional (sus citas), coordinación y coordinación de agenda (todas).

### T13. Ayudas técnicas
- **Qué es:** registrar qué ayudas técnicas requiere una persona.
- **Pasos:** en la ficha de cada discapacidad agregar una o más ayudas del catálogo con observación y fecha de asignación.
- **Qué confirma:** la persona recibe un correo informando la ayuda asignada (si tiene correo). El catálogo de ayudas lo mantiene la administración [omitido: catálogo definido por la institución de origen].
- **Nota importante:** el sistema NO modela solicitud con aprobación, entrega física, préstamo, devolución, inventario ni estado de la ayuda (ver sección 11). Solo registra «requerida/asignada» con fecha y observación.
- **Quién:** operador, coordinación (alta); consulta de catálogo en el panel.

### T14. Resumen asistido del historial
- **Qué es:** resumen breve (2 o 3 frases) del historial de atenciones de una persona, generado por un modelo de lenguaje alojado por la institución.
- **Pasos:** en el panel, acción «resumen» sobre la persona.
- **Qué confirma:** muestra el resumen; informa si no hay atenciones; se niega si la persona tiene bloqueo de tratamiento vigente. Solo se activa si el servicio está configurado.
- **Quién:** coordinación.

### T15. Programas sociales
- **Qué es:** asociar a cada discapacidad registrada un programa social del catálogo [omitido: catálogo definido por la institución de origen].
- **Pasos:** elegir el programa en el alta o la edición de la ficha.
- **Qué confirma:** al asignarse o cambiarse, la persona recibe correo de «programa asignado» si tiene correo. Un solo programa por discapacidad; no hay postulación, cupos ni seguimiento (ver sección 11).
- **Quién:** operador, coordinación.

### T16. Tutores y cuidadores
- **Qué es:** registrar a un tercero a cargo de la persona.
- **Pasos:** nombre, documento (RUT con dígito verificador válido, o pasaporte/otro alfanumérico de 5 a 20 caracteres con al menos un dígito; puede quedar vacío), teléfono, parentesco.
- **Qué confirma:** si el documento ya existe, se reutiliza el tutor y se autocompleta su nombre y teléfono; un tutor puede estar a cargo de varias personas. El parentesco se guarda por cada vínculo persona-tutor.
- **Quién:** operador, coordinación.

### T17. Calendario personal y calendario global
- **Qué es:** vista de calendario de citas con colores por estado.
- **Pasos:** el profesional ve el suyo; coordinación y coordinación de agenda ven el global con filtro por profesional; arrastrar para reagendar; abrir una cita para editarla.
- **Qué confirma:** avisos de éxito o rechazo (ver T12).
- **Quién:** profesional, coordinación, coordinación de agenda.

### T18. Mapa de personas
- **Qué es:** mapa con un punto por persona georreferenciada y tipo de discapacidad, con nombre y sector.
- **Pasos:** abrir la página en el panel.
- **Qué confirma:** muestra solo personas con coordenadas.
- **Quién:** coordinación.

### T19. Reporte comunal y exportación
- **Qué es:** tabla «una fila por persona» con discapacidades, estado de credencial, entregas, pensión, programa, sector, contacto y total de atenciones; exportable a archivo de planilla (CSV).
- **Pasos:** filtrar (por ejemplo por entrega de credencial o certificado) y pulsar exportar.
- **Qué confirma:** el archivo excluye a las personas que tienen bloqueo de tratamiento para el registro comunal.
- **Quién:** coordinación, administración.

### T20. Reporte de gestión de la agenda
- **Qué es:** resumen mensual de citas: totales por estado, tasa de inasistencia y desglose por profesional.
- **Pasos:** elegir mes.
- **Quién:** coordinación.

### T21. Alertas y panel de seguimiento
- **Qué es:** cifras del panel: personas registradas, con discapacidad, atenciones del mes, credenciales por vencer (60 días), citas atrasadas (abiertas con fecha pasada); gráficos de atenciones en el tiempo y de distribución por tipo; próximas citas; solicitudes de derechos próximas a vencer su plazo.
- **Quién:** coordinación.

### T22. Atender solicitudes de derechos sobre datos personales
- **Qué es:** recibir en el mesón y resolver solicitudes de acceso, rectificación, supresión u oposición de la persona.
- **Pasos:** verificar identidad presencialmente con la cédula (el RUN presentado debe coincidir con el de la persona); registrar la solicitud; resolver (tomar, acoger, rechazar, aplicar rectificación, entregar expediente). Recibir y resolver son permisos separados; si coinciden en una misma persona, el sistema lo advierte.
- **Qué confirma:** se aplica bloqueo de tratamiento donde corresponde (no se envían correos, no se resume, no se exporta); la supresión borra archivos sensibles y propaga al registro central.
- **Quién:** coordinación.

### T23. Administrar usuarios, roles, catálogos y tours
- **Qué es:** altas y bajas de usuarios (con correo de bienvenida), asignación de roles y permisos, mantención de catálogos [omitido: catálogo definido por la institución de origen], tours guiados para quien entra por primera vez, bitácora de actividad consultable.
- **Quién:** administración.

## 4. Estados y transiciones

**Persona en el registro.** No tiene un estado explícito de ciclo de vida. Se crea (por alta o asociando una persona que ya existía en otro sistema municipal), se edita, se puede eliminar de forma recuperable (se ocultan también sus discapacidades, ayudas y atenciones, y se restauran juntas), y se puede eliminar de forma definitiva (se borran sus archivos sensibles). Por retención (sección 8) puede quedar anonimizada si pasa el plazo sin atenciones ni citas. Un bloqueo de tratamiento por solicitud de derechos restringe correos, exportación y resumen asistido, sin cambiar la ficha.

**Credencial de discapacidad (por discapacidad):** no tiene → en trámite → vigente → vencida. «Por vencer» es una condición derivada (vigente con vencimiento dentro de la ventana de aviso). El estado lo digita el funcionario; no se vuelve «vencida» solo.

**Certificado médico:** pendiente → presentado, o no aplica. Entrega de documento: la entrega (con archivo obligatorio) / no la entrega / no aplica.

**Atención:** en proceso, pendiente, completada, derivada, cancelada. El estado se elige libremente al registrar o editar; no se observan restricciones de transición. Pasar a «completada» dispara aviso por correo. «Derivada» no registra a qué servicio se derivó.

**Cita:** agendada → confirmada → en proceso → atendida (definitiva). Salidas: cancelada, no asistió (con motivo opcional). Reagendar devuelve a «agendada» (no aplica a atendidas). Solo agendada, confirmada y en proceso ocupan franja horaria. Atendida, cancelada y no asistió son finales para las acciones de cierre y reagenda; el cambio de estado genérico desde la agenda no impone un orden estricto de transiciones (observación del lector).

**Ayuda técnica:** una asignación existe o no existe (con fecha y observación). No hay estados.

**Programa social:** asignado o sin programa, uno por discapacidad. No hay estados de inscripción (postulada, aprobada, en ejecución, egresada).

## 5. Reglas de negocio y validaciones

(La atribución es lectura del lector.)

- RUN válido con dígito verificador y formateo automático; pasaportes y otros documentos admitidos para extranjeros. [N] identificación; [T] validación.
- Un documento no puede repetirse: duplicado exacto en el mismo sistema lleva a la ficha existente. [T]
- Personas ya conocidas por otro sistema municipal se reutilizan y se avisa de la presencia cruzada. [L] [T]
- Al menos una discapacidad por registro de persona; tipo obligatorio. [L]
- Una persona puede tener varias discapacidades, cada una con credencial, certificado, descripción, pensión y programa propios. [L]
- Credencial nacional con vencimiento y alerta anticipada de 60 días. [N] por existir la credencial y el Registro Nacional de la Discapacidad (Ley 20.422); la ventana de 60 días es [L].
- Si se declara que se entrega el documento, el archivo es obligatorio. Formatos aceptados: PDF e imágenes comunes; tamaño máximo moderado. [T]
- Consentimiento obligatorio al crear (documento escaneado, firma en pantalla o consentimiento verbal asistido registrado). [N] Ley 19.628/21.719 y Ley 20.584 en lo clínico; la alternativa verbal es [T] de accesibilidad.
- Teléfono con formato plausible; fecha de nacimiento anterior a hoy; correo válido. [T]
- Cita: fecha no pasada; hora no pasada si es hoy; sin choque de franja del profesional ni de la persona; sin hora no se valida choque; una cita atendida no se mueve ni se cierra. [L] [T]
- Atender una cita genera exactamente una atención; no se puede atender dos veces. [T]
- Atención: fecha y hora no futuras; el operador solo puede registrarse a sí mismo como funcionario. [L]
- Un operador solo ve y opera las citas que tiene asignadas; coordinación ve todas. [L] [T] mínimo privilegio.
- Dato clínico descriptivo cifrado en reposo; documentos sensibles en almacenamiento privado fuera de acceso público. [N] Ley 21.719 (seguridad de datos sensibles), Ley 20.584.
- Base de licitud declarada para el registro, atenciones, ayudas y agenda: función legal del municipio (no consentimiento); comunicaciones de difusión son consentimiento separable. [N] lectura del lector; la propia documentación exige revisión jurídica.
- Plazos de retención por finalidad (estimados entre 2 y 10 años, pendientes de validar por el municipio) con anonimización cuando no hay atenciones ni citas recientes; el reloj cuenta desde la última atención o cita, no desde la inscripción. [N] minimización y conservación limitada; los plazos son [L].
- Derechos de acceso, rectificación, supresión y oposición con verificación presencial y plazos vigilados. [N] Ley 21.719.
- Quien tiene el tratamiento bloqueado no recibe correos, no entra al reporte exportable ni al resumen asistido. [N]
- Separación de funciones entre recibir y resolver una solicitud, con advertencia si coinciden. [T]
- Sesión con tope por inactividad y tope absoluto; sin «recordarme»; topes de intentos por cuenta y por IP; respuestas neutras que no permiten enumerar cuentas. [T]
- Segundo factor obligatorio en producción con vigencia corta del código, tope por minuto y por día. [T]
- Bitácora de cambios con lista positiva de campos (no guarda datos de salud ni de terceros) y cadena de integridad; archivado mensual sin romper la cadena. [N] minimización; [T]
- Cualquier lectura o descarga de documento sensible se registra con quién, cuándo y desde dónde. [N] trazabilidad; [T]
- Salida de datos a servicios externos (geocodificación, lectura de cédula, modelo de lenguaje) solo por acción deliberada del funcionario o con confirmación explícita. [N] [T]

## 6. Reportes, documentos e indicadores

- Resumen del día en la aplicación de operador (personas, atenciones de hoy, pendientes, citas próximas, últimas atenciones, distribución por tipo).
- Panel de gestión: personas registradas, personas con discapacidad y porcentaje, atenciones del mes, credenciales por vencer, citas atrasadas; tendencia de atenciones; distribución por tipo; próximas citas; solicitudes de derechos por vencer.
- Reporte comunal por persona, filtrable y exportable a CSV.
- Reporte mensual de gestión de la agenda: totales por estado, tasa de inasistencia, desglose por profesional.
- Mapa de personas por tipo y sector.
- Informe ejecutivo de atenciones y citas de los últimos 180 días, calculado por un servicio analítico externo (opcional).
- Calendario global de citas.
- Bitácora de actividad consultable y verificable; expediente de solicitudes de derechos.
- Documentos que el sistema NO genera: no emite certificados, constancias, comprobantes de cita ni actas imprimibles propias. Los correos a la persona son los únicos «documentos» emitidos.

## 7. Lo que el sistema hace solo

- Cada día, a primera hora, recordatorio por correo a quienes tienen cita al día siguiente (agendada o confirmada, con correo registrado).
- Cada día, a primera hora, alerta a coordinación de credenciales por vencer (aviso en campana del panel y correo, con las primeras personas listadas) y reporte del total a un concentrador municipal de vencimientos.
- Correos inmediatos a la persona: cita agendada, atención completada, ayuda técnica asignada, programa social asignado. Cada familia se puede apagar sin despliegue.
- Correo de bienvenida a usuarios nuevos y de recuperación de contraseña.
- Autocompletado desde el registro central de personas; envío de cada persona guardada hacia ese registro (hoy desactivado por decisión institucional: las personas registradas aquí no quedan visibles a otros sistemas).
- Respaldo diario de la base, limpieza de respaldos antiguos, vigilancia que avisa si el respaldo no corrió, y ensayo mensual de restauración.
- Archivado mensual de bitácora antigua y poda semanal de tareas fallidas.
- Reenvío diario de accesos a documentos pendientes de llegar al registro central de accesos.
- Anonimización por retención cuando una finalidad ya no necesita a la persona.
- Cifrado, bloqueo y cierre de sesión por inactividad; actualización en tiempo real de las pantallas abiertas cuando algo cambia.
- Servicio de consulta de datos identificatorios por RUN para otros sistemas municipales autorizados (con credencial de servicio), registrando cada consulta.

## 8. Datos personales

**Categorías, finalidad y marca de sensibilidad:**
- Identificación (documento, nombres, apellidos, fecha de nacimiento, sexo): personal. Finalidad: registro y atención.
- Contacto (teléfono, correo, dirección, sector, coordenadas de domicilio): personal; la ubicación domiciliaria merece trato reforzado. Finalidad: contacto y planificación territorial.
- **Discapacidad (tipo, estado de credencial, vencimiento): SENSIBLE.**
- **Salud (descripción clínica libre, certificado médico, observaciones de atenciones, motivos de cita): SENSIBLE.**
- **Situación socioeconómica (pensión básica solidaria, programa social): SENSIBLE/reforzado.**
- **Datos de niñas, niños y adolescentes: SENSIBLE por condición del titular.** El sistema acepta cualquier edad (no hay límite) y no distingue a menores ni exige autorización del representante; la fecha de nacimiento es opcional.
- Datos de terceros: tutor o cuidador (nombre, documento, teléfono, parentesco), que no consintieron directamente.
- Documentos escaneados: credencial, certificado, consentimiento firmado.
- Datos de funcionarios: usuarios, correos, actividad.

**Medidas visibles:**
- Cifrado en reposo del dato clínico descriptivo; documentos en almacenamiento privado; respaldos cifrados con clave aparte (en caso contrario, se avisa que salen en claro).
- Acceso por rol y permiso por pantalla, acción y página; policy de lectura de fichas; cada operador ve solo sus citas.
- Segundo factor obligatorio, límites de intentos, sesión acotada, cabeceras de seguridad.
- Bitácora de cambios (solo metadatos) con cadena de integridad; registro de lectura y exportación de documentos sensibles con envío al registro central de accesos (con reintento).
- Retención declarada por finalidad con anonimización; registro de actividades de tratamiento (finalidades, base de licitud, categorías, plazos) cargado en el sistema; falta contrato con el encargado del registro central.
- Bloqueo de tratamiento por solicitud de derechos.
- El cache del navegador/aplicación instalable no guarda pantallas autenticadas.
- Analítica de uso sin cookies.

## 9. Integraciones externas (por tipo)

- Registro central de personas del ecosistema municipal (lectura, escritura y presencia cruzada; hoy escritura desactivada).
- Servicio de lectura óptica de documentos (cédula, credencial, certificado).
- Modelo de lenguaje alojado por la institución (resumen asistido; convertir un certificado médico de texto libre en datos estructurados figura en la documentación interna, pero no lo confirmé en las pantallas leídas).
- Servicio analítico externo para informes ejecutivos.
- Servicio abierto de mapas para sugerir direcciones y coordenadas.
- Correo electrónico (transaccional, con cola).
- Concentrador municipal (vencimientos y actividad de funcionarios) y registro central de accesos a datos sensibles.
- Mensajería para segundo factor (varios canales, opcional).
- Inicio de sesión único municipal (existe, desactivado por decisión institucional).
- Monitoreo de errores y notificaciones en tiempo real entre pantallas.
- API de consulta por RUN para otros sistemas municipales.

## 10. Elementos específicos de la institución de origen

Existían elementos específicos de la institución de origen, no reproducidos.

## 11. Vacíos y dolores visibles

**Lo que falta o está a medias**
- **Ayudas técnicas:** solo catálogo y asignación con fecha y observación. No hay solicitud con prioridad, evaluación, aprobación, orden de compra, inventario, entrega con acta y firma, préstamo con fecha de devolución, devolución, mantención ni baja. Es el hueco funcional más grande frente al pedido de un producto completo.
- **Programas sociales:** un programa por discapacidad, sin postulación, cupos, fechas, estado, seguimiento ni egreso, y sin cruce con otros beneficios.
- **Derivaciones:** el estado «derivada» no registra destino, fecha de recepción ni retorno.
- **Credencial vencida:** no cambia sola; depende de que el funcionario la actualice. No se alerta a la persona, solo al equipo.
- **Atenciones:** no hay plantillas clínicas, plan de intervención, objetivos ni seguimiento de casos; observaciones libres (riesgo de datos clínicos en texto abierto).
- **Citas:** sin comprobante, sin confirmación por la persona, sin lista de espera, sin recursos (sala, equipo), sin duración ni citas recurrentes; cambio de estado sin orden estricto.
- **Avisos a la persona:** solo correo, y solo si tiene correo registrado; no hay SMS ni mensajería; no se avisa al tutor ni al cuidador; sin preferencia de canal ni de formato.
- **Datos de niñas, niños y adolescentes:** sin distinción, sin representante legal obligatorio ni consentimiento de este.
- **Consentimiento:** por una sola vez; no se registra su alcance (finalidades) ni versión, ni retiro; el consentimiento de difusión no está operativo en pantalla.
- **Registro central:** la sincronización está apagada; las personas no quedan disponibles a otros sistemas; no hay resolución de conflictos de fichas.
- **Reportes:** no hay indicadores de cobertura territorial, listas de espera, tiempos de respuesta, ni exportaciones agregadas anonimizadas para informes a organismos nacionales; el reporte exportable contiene datos identificables.
- **Documentos emitidos:** no hay certificados ni constancias imprimibles.
- **Retención:** plazos propuestos sin aprobar; contrato con el encargado sin fecha; anonimización dependiente de plazos aún no validados.
- **Resumen asistido:** envía el historial con observaciones a un modelo de lenguaje; la minimización depende del texto que escribió el funcionario.
- **Control de calidad del dato:** no hay detección de duplicados difusa (nombres similares), ni fusión de fichas.

**Lo que un producto de nivel mundial haría mejor**
- Accesibilidad real para las propias personas atendidas: portal o canal de autoservicio en lectura fácil, pictogramas, alto contraste, lengua de señas (video), subtítulos, formularios compatibles con lectores de pantalla y con ayuda de apoyo de terceros; cumplimiento WCAG 2.2 AA en todo el recorrido, incluido el mesón (la interfaz de funcionarios ya contempla teclado, foco visible y reducción de movimiento).
- Canales múltiples y preferencias: correo, SMS, mensajería, llamada automatizada y aviso al cuidador con consentimiento; elegir formato accesible.
- Recordatorios con confirmación y reprogramación autogestionada.
- Modelo de caso (plan de apoyo, objetivos, hitos) con trabajo interdisciplinario y notas con control de acceso por profesión.
- Gestión completa de ayudas técnicas: ciclo de vida, inventario, préstamo y devolución, mantenimientos y trazabilidad por activo.
- Coordinación con otros servicios (salud, educación, empleo, previsión, organismos nacionales de la discapacidad) mediante interoperabilidad estándar y derivaciones con acuse; consulta del Registro Nacional de la Discapacidad para verificar vigencia de credencial sin digitarla.
- Consentimiento granular, versionado y revocable; ciclo de vida del dato con retención automatizada y evidencia; paneles de transparencia al titular.
- Multi-municipio: separación estricta de datos entre municipios, catálogos y flujos parametrizables por municipio, indicadores comparables y consolidación opcional anonimizada.
- Funcionamiento sin conexión para operativos en terreno, con cifrado local.
- Auditoría legible por jefaturas y por el titular.
