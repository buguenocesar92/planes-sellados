# Descripción funcional — sistema de inventario de bienes municipales

Documento de sala limpia. Describe **qué hace** el sistema existente desde el punto de vista de quien lo usa. No
contiene código, nombres internos, estructura de datos, textos de interfaz literales, datos reales ni identidad de la
municipalidad de origen.

**Fuentes usadas:** la descripción general del repositorio, el historial de cambios, la lista de pendientes, la nota
técnica del lector de etiquetas, las pantallas del panel y de la app de terreno, las reglas de permisos, las tareas
programadas y los nombres de las pruebas automáticas, todo en la rama de desarrollo.
**Fuentes NO usadas:** la especificación del proponente, las planillas originales y la ficha de la bóveda. Ningún punto
de este documento se conoce solo por la especificación del proponente, así que no hay marcas «[origen: especificación
del proponente]». Lo que el sistema heredó visiblemente de la planilla municipal (listas de valores, forma del libro
exportado) está señalado en la sección 10.

**Estado del sistema de origen:** en desarrollo, sin producción, sin usuarios reales y sin manual de usuario propio.
Varias reglas son decisiones provisionales del desarrollo, no prácticas validadas por la municipalidad.

---

## 1. Propósito y problema que resuelve

El sistema lleva el catastro de los bienes muebles de una municipalidad (hoy, sobre todo equipamiento tecnológico,
vehículos y mobiliario): qué bien es, qué etiqueta lleva, en qué recinto está, de qué unidad depende, quién responde
por él y en qué condición se encuentra. Reemplaza una planilla de cálculo mantenida a mano, que no dejaba historial,
no impedía duplicados y no permitía comprobar en terreno que lo anotado coincidiera con lo que hay en cada sala.

Su aporte central es triple: un historial inalterable de cada bien (alta, traslados, verificaciones, cambios de
condición), una app de teléfono para revisar las salas escaneando etiquetas aunque no haya señal, y documentos
formales (acta de entrega de cargo, libro de inventario exportable) generados desde el mismo dato.

## 2. Actores, roles y automatismos

### Personas

| Rol | Qué puede hacer |
|---|---|
| **Superadministrador** | Todo, incluida la administración de cuentas, roles, respaldos, ajustes del segundo factor y diagnóstico. |
| **Administrador del inventario** | Ve y gestiona todos los bienes de toda la municipalidad: alta, edición, traslado a cualquier recinto, baja, estructura de unidades y recintos, bandeja de lecturas dudosas, credenciales de los equipos que se auto-informan, actas y exportaciones. Ve el nombre del responsable. |
| **Auditor de terreno** | Trabaja solo en la app de teléfono (el panel de escritorio le está cerrado). Ve los bienes de toda la municipalidad, da altas, verifica, traslada entre cualquier recinto y hace la revisión de salas. No edita fichas, no da de baja y **no ve el nombre del responsable**. |
| **Encargado de unidad** | Ve y edita solo los bienes de su propia unidad. Verifica y revisa las salas de su unidad. Traslada dentro de su unidad; hacia otra unidad solo puede dejar una solicitud. Puede dar altas desde el teléfono en recintos de su unidad. Ve el responsable de los bienes de su unidad. No da de baja ni resuelve lecturas dudosas. Si su cuenta no tiene unidad asignada, no ve nada. |
| **Funcionario genérico del panel / usuario estándar** | No tienen acceso al inventario (decisión de minimización, pendiente de revisar). |
| **Responsable de un bien** | No es usuario del sistema: es un nombre anotado en la ficha, que firma el acta en papel. |
| **Persona titular de datos** | Puede ejercer derechos de acceso, rectificación, supresión, oposición y portabilidad a través de un módulo de solicitudes atendido por un funcionario, que acredita la identidad presencialmente con el documento a la vista. |

### Automatismos

- **Agente de equipos**: un pequeño programa instalado en cada computador informa periódicamente su hardware y sus
  monitores, con una credencial propia por equipo.
- **Lector de etiquetas en dos pasos**: el teléfono lee el texto de la etiqueta; un servicio interno lo relee y un
  proceso en segundo plano compara ambas lecturas.
- **Saneador de datos**: limpia valores de relleno de fábrica y avisa incoherencias en cada alta, importación o
  lectura automática.
- **Tareas nocturnas**: respaldo, vigilancia del respaldo, y eliminación de datos vencidos (sección 7).

## 3. Catálogo de tareas, en el orden del recorrido real

### 3.1 Entrar al sistema
- **Qué es:** ingreso con correo y contraseña más un segundo factor obligatorio.
- **Pasos:** escribir credenciales; completar el segundo factor (código por correo, aplicación autenticadora o llave de
  acceso del dispositivo; existen códigos de recuperación). Quien solo trabaja en terreno es llevado directo a la app
  de teléfono.
- **Qué confirma el sistema:** deja entrar o responde con un mensaje genérico que no revela si la cuenta existe. La
  sesión caduca por inactividad y se cierra en todos los dispositivos al cambiar la contraseña.
- **Quién:** todos los usuarios.

### 3.2 Definir la estructura: unidades y recintos
- **Qué es:** mantener la lista de unidades (direcciones o departamentos) y de recintos (salas, oficinas, bodegas);
  cada recinto pertenece a una unidad.
- **Pasos:** crear o editar una unidad (nombre único y sigla); crear o editar un recinto y asignarle su unidad.
- **Qué confirma el sistema:** el registro guardado. Si un recinto cambia de unidad, todos sus bienes pasan a esa
  unidad en el mismo acto. Unidades y recintos no se pueden borrar. Existe una unidad «por asignar» para recintos que
  no dependen de una unidad municipal propiamente tal, y un recinto «por verificar» donde cae lo que no se sabe ubicar.
- **Quién:** administrador del inventario.

### 3.3 Carga inicial desde la planilla
- **Qué es:** traer el inventario histórico desde un libro de cálculo con un formato fijo (una hoja de bienes y una
  hoja de etiquetas ya impresas y aún sin usar).
- **Pasos:** un operador técnico ejecuta la carga indicando el archivo; antes puede correr un ensayo que hace todo y
  no guarda nada.
- **Qué confirma el sistema:** un resumen con bienes creados, actualizados, sin cambios y con alerta; etiquetas
  libres incorporadas; productos nuevos del catálogo; altas registradas. Si una sola fila es inválida (código mal
  formado o repetido, categoría o tipo vacío, texto demasiado largo, etiqueta libre que ya pertenece a un bien) no se
  guarda nada y se indica hoja y fila. Volver a cargar el mismo archivo no duplica.
- **Quién:** personal técnico (no hay pantalla; ver sección 11).

### 3.4 Dar de alta un bien desde el escritorio
- **Qué es:** registrar un bien nuevo con su ficha completa.
- **Pasos:** completar identificación (categoría, tipo, marca, modelo, serie de fábrica, identificador y nombre de red
  del equipo, y para vehículos placa patente, número de chasis y de motor); ubicación y condición (recinto,
  responsable, estado físico, situación de uso, observaciones); y datos contables opcionales (fecha y valor de
  adquisición, vida útil en meses, cuenta contable, número de orden de compra del portal de compras públicas, folio de
  ingreso del sistema contable, RUT del proveedor).
- **Qué confirma el sistema:** asigna el código de inventario automáticamente (no se escribe a mano), registra el
  alta en el historial y muestra la ficha.
- **Quién:** administrador del inventario.

### 3.5 Dar de alta un bien en terreno
- **Qué es:** registrar desde el teléfono un bien encontrado sin registro.
- **Pasos:** elegir recinto, indicar categoría, tipo y los datos visibles; opcionalmente tomar una foto. Sin señal, el
  alta queda en cola en el teléfono y se envía sola al recuperar conexión.
- **Qué confirma el sistema:** el código asignado (la persona pega la etiqueta correspondiente). Un reintento del
  mismo envío no crea un segundo bien. Si el asignador de códigos está ocupado, pide reintentar y no se pierde nada.
- **Quién:** auditor de terreno; administrador; encargado solo en recintos de su unidad.

### 3.6 Captura rápida de mobiliario (alta en lote)
- **Qué es:** registrar de una vez varios muebles iguales de una sala.
- **Pasos:** elegir tipo de mueble de una lista corta, el recinto y la cantidad (hasta 50); enviar.
- **Qué confirma el sistema:** tantos bienes como se pidieron, cada uno con su propio código consecutivo y su alta. Es
  todo o nada. No se permite clonar con foto ni con identificadores individuales (serie, patente).
- **Quién:** los mismos de 3.5.

### 3.7 Etiquetado y códigos
- **Qué es:** cada bien lleva una etiqueta con un código único (prefijo institucional y seis dígitos) en forma de
  código QR o de barras.
- **Pasos:** las etiquetas se imprimen por adelantado y quedan como «libres»; al dar un alta el sistema entrega
  primero la libre de número más bajo y, agotadas, el siguiente número nuevo.
- **Qué confirma el sistema:** el código asignado. Garantiza que dos altas simultáneas nunca reciban el mismo código y
  que un código anulado no se reutilice jamás. Las etiquetas antiguas, impresas con el enlace de la planilla
  anterior, siguen funcionando: al escanearlas llevan a la ficha nueva.
- **Quién:** el sistema asigna; el administrador ve la lista de etiquetas libres en la exportación.

### 3.8 Buscar y consultar un bien
- **Qué es:** encontrar un bien y ver su ficha.
- **Pasos:** en escritorio, lista con búsqueda (código, serie, patente) y filtros (unidad, recinto, categoría, estado,
  situación, con alerta, sin serie). En el teléfono, escanear la etiqueta o escribir código, serie, patente o chasis.
- **Qué confirma el sistema:** la ficha con foto, ubicación, condición e historial. Lo que la persona no tiene
  permitido ver se responde exactamente igual que lo que no existe.
- **Quién:** todos los roles de inventario, dentro de su alcance.

### 3.9 Verificar un bien en terreno
- **Qué es:** dejar constancia de que el bien se vio, y actualizar su condición.
- **Pasos:** abrir la ficha escaneando; confirmar o cambiar estado físico y situación de uso; indicar el recinto real
  si no coincide; añadir una observación.
- **Qué confirma el sistema:** registra la verificación con fecha, autor y cambios. Si el recinto es distinto y la
  persona tiene permiso, el bien queda trasladado; si no lo tiene (encargado hacia otra unidad), queda una solicitud
  de traslado y el bien marcado para revisión.
- **Quién:** auditor, administrador, encargado en su unidad.

### 3.10 Trasladar un bien
- **Qué es:** cambiar un bien de recinto dejando constancia.
- **Pasos:** elegir la acción de traslado en la ficha o en la lista; seleccionar el recinto de destino; observación
  opcional.
- **Qué confirma el sistema:** el bien aparece en el nuevo recinto (y en su unidad) y el historial muestra origen,
  destino, autor y fecha. El recinto no se puede cambiar editando la ficha: el traslado es el único camino. No permite
  «trasladar» al mismo recinto.
- **Quién:** administrador y auditor (cualquier destino); encargado (solo dentro de su unidad).

### 3.11 Asignar responsable
- **Qué es:** anotar quién tiene el bien a su cargo.
- **Pasos:** editar la ficha y escribir el nombre del responsable (texto libre).
- **Qué confirma el sistema:** guarda el nombre. No queda en el historial de movimientos como un evento propio.
- **Quién:** administrador; encargado en su unidad.

### 3.12 Acta de entrega de cargo
- **Qué es:** documento en PDF con que una persona declara recibir los bienes a su nombre.
- **Pasos:** marcar en la lista los bienes de un mismo responsable y pedir el acta; se genera en segundo plano y llega
  un aviso con el enlace de descarga.
- **Qué confirma el sistema:** rechaza de inmediato la selección vacía, con bienes sin responsable o con más de un
  responsable. El acta lleva membrete, fecha, unidad y recinto (o «varios»), responsable, tabla de bienes (código,
  serie, marca y modelo, estado, situación), total, declaración de recepción y custodia, y tres espacios de firma:
  responsable, encargado de inventario y unidad de control. Indica quién la emitió.
- **Quién:** administrador; encargado para su unidad.

### 3.13 Revisión de sala (toma de inventario en terreno)
- **Qué es:** pasada por un recinto para contrastar lo esperado con lo que hay.
- **Pasos:** elegir la sala y empezar; el sistema lista los bienes esperados (los del recinto que no están de baja);
  por cada uno se marca con un toque **presente**, **trasladado**, **dañado** o **no habido**, con observación
  opcional; al terminar se confirma el cierre. Las marcas se guardan en el teléfono y se envían por tandas, de modo
  que la sala se recorre aunque la señal vaya y venga.
- **Qué confirma el sistema:** un resumen con cuántos van revisados de cada tipo y cuántos quedan sin revisar. Si ya
  había una revisión abierta de esa sala, se retoma esa en lugar de abrir otra. Corregir una marca no duplica. Cerrada
  la revisión no admite más marcas, ni siquiera del superadministrador.
- **Quién:** auditor, administrador, encargado en salas de su unidad.

### 3.14 Leer la etiqueta de fábrica con la cámara
- **Qué es:** capturar serie, patente o número de chasis apuntando la cámara, sin tipear.
- **Pasos:** encuadrar la etiqueta en la guía (con linterna si el teléfono la ofrece); el teléfono lee el texto ahí
  mismo, sin enviar la foto; la persona acepta el valor o lo escribe a mano; opcionalmente pide «verificar con el
  servidor», que envía solo el recorte de la etiqueta.
- **Qué confirma el sistema:** avisa si la imagen está movida u oscura (se puede insistir). Si la lectura es muy
  segura, el valor queda en la ficha; el contraste posterior deja la lectura como confirmada, corregida o en
  discrepancia.
- **Quién:** quien puede editar ese bien desde el teléfono (administrador, encargado en su unidad).

### 3.15 Resolver lecturas dudosas
- **Qué es:** bandeja donde se decide qué valor vale cuando teléfono y servidor leyeron distinto.
- **Pasos:** abrir la bandeja (muestra primero lo pendiente), mirar el recorte de la etiqueta y las dos lecturas,
  aprobar una con un clic.
- **Qué confirma el sistema:** corrige el dato del bien, cierra el caso anotando quién y cuándo, y apaga la alerta si
  no quedan otros casos de ese bien. Rechaza aprobar una patente o chasis que ya pertenece a otro bien.
- **Quién:** administrador del inventario.

### 3.16 Evidencia fotográfica
- **Qué es:** una foto por bien, tomada al darlo de alta en terreno.
- **Pasos:** tomar la foto; el teléfono la reduce (tamaño y peso acotados) antes de enviarla y avisa si no cabe.
- **Qué confirma el sistema:** la foto aparece como miniatura en la lista y en la ficha, solo para quien puede ver el
  bien. Rechaza archivos que no sean realmente imágenes.
- **Quién:** quien da el alta en terreno.

### 3.17 Dar de baja un bien
- **Qué es:** sacar un bien del inventario vigente.
- **Pasos:** editar la ficha y cambiar su situación de uso a «de baja».
- **Qué confirma el sistema:** el bien deja de aparecer en las revisiones de sala, pero permanece en el registro (nada
  se borra). A quien no administra, esa opción le aparece deshabilitada y es rechazada aunque fuerce el envío.
- **Quién:** solo administrador del inventario.

### 3.18 Exportar el libro de inventario
- **Qué es:** descargar el inventario en un libro de cálculo con la misma forma de la planilla histórica, para la
  unidad de administración y finanzas.
- **Pasos:** aplicar filtros o búsqueda en la lista y pedir la exportación; llega un aviso con el enlace.
- **Qué confirma el sistema:** un libro con hojas de resumen (fecha y cantidad), guía de uso, inventario (una fila por
  bien, con enlace a su ficha), listas de valores válidos, registro de cambios (vacío: el historial vive en el
  sistema) y etiquetas libres. Exporta solo lo que la persona puede ver. Lo exportado puede volver a cargarse sin
  alterar nada.
- **Quién:** administrador; encargado para su unidad.

### 3.19 Descargar documentos generados
- **Qué es:** obtener el acta o el libro una vez listos.
- **Pasos:** abrir el aviso en la campana del panel y seguir el enlace.
- **Qué confirma el sistema:** entrega el archivo solo a quien lo pidió, con sesión y segundo factor, mientras el
  enlace esté vigente (un día) y la persona conserve acceso al inventario. Cada descarga queda registrada. Pasados
  treinta días el documento desaparece.
- **Quién:** quien lo solicitó.

### 3.20 Inventario automático de computadores
- **Qué es:** cada computador informa solo su fabricante, modelo, serie, identificador, nombre de red, sistema
  operativo y monitores conectados.
- **Pasos:** el administrador emite una credencial para un equipo (se muestra una única vez), el técnico la instala
  junto al agente; el agente envía lecturas periódicas. La credencial vence y se puede revocar.
- **Qué confirma el sistema:** si el equipo no existía, lo da de alta en el recinto «por verificar» con alerta; si
  existía, completa solo los campos vacíos y, si algo difiere de lo anotado por una persona, no lo pisa: deja una
  alerta. Nunca cambia ubicación, condición, responsable ni clasificación. Cada monitor con serie válida se registra
  como bien propio.
- **Quién:** administrador del inventario (credenciales); el agente (lecturas).

### 3.21 Atender alertas de revisión
- **Qué es:** cada bien puede llevar una marca «requiere revisión» con su motivo acumulado.
- **Pasos:** filtrar los bienes con alerta, leer el motivo, corregir lo que corresponda y quitar la marca.
- **Qué confirma el sistema:** el contador de alertas abiertas baja en el resumen.
- **Quién:** administrador; encargado en su unidad.

### 3.22 Seguimiento y administración general
- **Qué es:** tablero inicial, bitácora, cuentas y salud del sistema.
- **Pasos:** revisar el resumen; consultar la bitácora de actividad; crear cuentas y asignar roles y unidad; descargar
  un respaldo; ver el diagnóstico en lenguaje llano; seguir el recorrido guiado de bienvenida.
- **Qué confirma el sistema:** números acotados al alcance de cada persona; consultar la bitácora queda a su vez
  registrado.
- **Quién:** según permiso; cuentas, respaldos y diagnóstico, solo superadministrador.

### 3.23 Solicitudes de derechos sobre datos personales
- **Qué es:** registrar y tramitar la solicitud de una persona sobre sus datos.
- **Pasos:** el funcionario busca a la persona (los resultados salen enmascarados), acredita su identidad con el
  documento a la vista y registra la solicitud con su evidencia.
- **Qué confirma el sistema:** la solicitud registrada, con evidencia cifrada. (En el sistema de origen esta función
  estaba fallando al crear; ver sección 11.)
- **Quién:** funcionario autorizado.

## 4. Estados y transiciones

### Bien
Un bien tiene dos atributos independientes, más una marca de alerta:

- **Estado físico:** excelente, bueno, regular, defectuoso, por verificar.
- **Situación de uso:** operativo, no operativo, sin uso, de baja, por verificar.
- **Alerta de revisión:** sí o no, con motivo en texto.

Transiciones:
- Todo bien nace por alta (escritorio, terreno, lote, carga de planilla o agente automático). Si no se indica
  condición, nace «por verificar» en ambos atributos.
- Estado y situación se cambian libremente al editar o al verificar; no hay un orden obligado entre valores.
- Marcar «dañado» en una revisión de sala lleva el estado físico a defectuoso y deja constancia en el historial.
- La situación «de baja» solo la puede poner el administrador. Es un valor más: no hay acto formal, no bloquea la
  ficha y puede revertirse editando.
- Un bien nunca se elimina.

### Historial del bien
Cada bien acumula eventos inalterables: alta, traslado, solicitud de traslado, verificación y cambio de estado. No se
editan ni se borran; una corrección es un evento nuevo. (Existe el tipo «baja» previsto, pero hoy nada lo registra.)

### Etiqueta
Libre → asignada a un bien. Una etiqueta también puede quedar anulada, y entonces no vuelve a usarse.

### Revisión de sala
En curso → cerrada. Solo una en curso por recinto. Cerrada, no admite cambios. Cada bien dentro de la revisión está
sin revisar, presente, trasladado, dañado o no habido; mientras esté en curso la marca se puede corregir. Al cerrar,
lo no revisado queda como «sin revisar», no se convierte en faltante.

### Solicitud de traslado
Se crea cuando alguien sin permiso sobre el destino informa otra ubicación. Queda como evento y como alerta en el
bien. **No tiene estados propios ni flujo de aprobación o rechazo**: alguien con permiso debe hacer el traslado a mano
y quitar la alerta.

### Lectura de etiqueta
Sin lectura → pendiente de contraste → confirmada, en discrepancia o fallida. La discrepancia pasa de pendiente a
resuelta cuando una persona aprueba un valor.

### Credencial de equipo
Vigente → vencida o revocada. Una sola vigente por equipo. No se edita ni se borra.

### Documento generado
En preparación → disponible → eliminado al vencer su plazo.

## 5. Reglas de negocio y validaciones

Clasificación: **[N]** responde a una norma general del sector público chileno (se indica cuál, según mi lectura: el
sistema no cita artículos y esto debe confirmarlo un especialista); **[L]** parece costumbre o decisión local;
**[T]** es buena práctica técnica, sin origen normativo.

### Identificación y unicidad
- Código de inventario único con formato fijo y correlativo; nunca se reutiliza uno anulado. **[N]** en el principio
  (la normativa de bienes de uso de la Contraloría y el control de inventario exigen identificación individual);
  **[L]** en el formato y el prefijo.
- Primero se consumen las etiquetas ya impresas. **[L]**
- Patente y número de chasis únicos; se guardan normalizados. Serie sin espacios; «sin serie» es un valor permitido.
  **[T]**
- Categoría y tipo obligatorios; el resto de la identificación es opcional. **[L]**

### Ubicación y dependencia
- Todo bien está en un recinto, y su unidad es siempre la del recinto: no se elige por separado. **[N]** en el fondo
  (responsabilidad por unidad, Ley 18.695 y DL 1.939 sobre administración de bienes); **[T]** en la forma.
- El cambio de recinto solo existe como traslado con constancia. **[N]** (trazabilidad de la custodia).
- El encargado ve y actúa solo en su unidad; hacia otra unidad, solo solicita. **[L]**
- Lo que no se sabe ubicar cae en un recinto «por verificar». **[L]**

### Responsabilidad y cargo
- El acta es por un único responsable; todos los bienes deben tener responsable anotado. **[N]** (el cargo de
  inventario es personal: responsabilidad administrativa por la custodia, Estatuto Administrativo municipal y DL
  1.939).
- Tres firmas: quien recibe, encargado de inventario y unidad de control. **[L]** en la composición; la existencia de
  una unidad de control es **[N]** (Ley 18.695).
- El responsable es texto libre, no vinculado a una ficha de funcionario. **[L]**

### Condición y baja
- Listas cerradas de estado físico y situación de uso. **[L]** (provienen de la planilla histórica).
- Solo el administrador da de baja; nada se borra. **[N]** en el principio (la baja de bienes municipales es un acto
  formal, con decreto, y la contabilidad exige conservar el registro); el sistema **no** implementa ese acto formal.
- Marcar «trasladado» o «no habido» en una revisión no mueve ni da de baja nada: solo alerta. **[L]**, prudente.

### Datos contables
- Se pueden anotar fecha y valor de adquisición, vida útil, cuenta contable, orden de compra y proveedor. **[N]**
  (NICSP para el sector municipal y normativa contable de la Contraloría; trazabilidad con el portal de compras
  públicas). Hoy son campos informativos: no hay cálculo de depreciación, umbral de activación ni validación del RUT
  del proveedor.
- Valor no negativo; fecha de adquisición no futura. **[T]**

### Revisión de sala
- Solo se marcan bienes esperados en ese recinto y que no estén de baja; un lote con un bien ajeno se rechaza entero.
  **[T]**
- Una sola revisión abierta por recinto; cerrada es inmutable. **[N]** en el espíritu (la toma de inventario
  periódica es exigible y su resultado debe ser íntegro); **[L]** en el detalle.
- No hay periodicidad obligatoria ni programación de revisiones. La norma sí espera inventarios periódicos.

### Carga y exportación
- La planilla manda: no se corrigen sus valores; lo dudoso se convierte en alerta. Valores no reconocidos de estado o
  situación quedan «por verificar». **[L]**
- Todo o nada, con ensayo previo; recargar no duplica. **[T]**
- El libro exportado nunca contiene fórmulas y neutraliza textos que una hoja de cálculo podría interpretar como
  fórmula. **[T]**
- Topes: tamaño del archivo de carga, filas por hoja, bienes por documento. **[T]**

### Lecturas automáticas
- Una lectura automática jamás pisa un dato puesto por una persona: completa vacíos o alerta. **[T]**
- Valores de relleno de fábrica, nombres de red por defecto e identificadores clonados se descartan con alerta;
  algunas marcas y modelos mal escritos se corrigen por una lista de equivalencias. **[L]** en las listas, **[T]** en
  el principio.
- El servidor solo corrige al teléfono cuando está muy seguro y la diferencia no es de caracteres fáciles de
  confundir (cero y letra o, por ejemplo); en otro caso decide una persona. **[T]**
- Tope de monitores por equipo y de lecturas por hora por equipo. **[T]**

### Seguridad y privacidad
- Segundo factor obligatorio en todo, incluida la app de terreno. **[T]**, alineado con el deber de seguridad de la
  Ley 21.719.
- Minimización: el auditor no ve el responsable; el funcionario genérico no ve el inventario; los documentos con
  nombres se eliminan a los treinta días. **[N]** (Ley 21.719, principios de proporcionalidad y seguridad).
- Lo ajeno y lo inexistente se responden igual. **[T]**
- Reintentos de un mismo envío no duplican (clave por operación generada en el teléfono). **[T]**
- Límites de uso por cuenta, no por dirección de red (toda la municipalidad sale por la misma). **[T]**
- Accesibilidad: la información nunca se transmite solo por color; foco visible; áreas táctiles amplias. **[N]**
  (norma de accesibilidad de sitios del Estado).

## 6. Reportes, actas, documentos e indicadores

- **Acta de entrega de cargo** (PDF, tamaño carta), por responsable.
- **Libro de inventario** (hoja de cálculo de seis hojas), filtrable por lo que muestra la lista.
- **Resumen del inventario** en el tablero: cantidad de bienes por situación de uso, alertas de revisión abiertas y
  lecturas dudosas pendientes, acotado al alcance de cada persona.
- **Lista de asuntos que requieren atención** y **actividad reciente** en el tablero.
- **Historial de movimientos** de cada bien, de solo lectura.
- **Resumen de una revisión de sala**: revisados por resultado y sin revisar (solo en pantalla).
- **Bitácora de actividad** del sistema: quién hizo qué, con los cambios.
- **Resumen de la carga de planilla** (texto, para el operador técnico).
- **Diagnóstico de salud** del sistema en lenguaje llano.

No existen: informe de faltantes, acta de toma de inventario, acta de traslado, resolución o acta de baja, hoja mural
de bienes por recinto, reporte de depreciación, ni indicadores de cobertura de revisión.

## 7. Lo que el sistema hace solo

- Asigna códigos de inventario y registra el alta en el historial.
- Recalcula la unidad de un bien cuando cambia su recinto o cuando el recinto cambia de unidad.
- Limpia datos de relleno y levanta alertas de revisión con su motivo.
- Envía, al recuperar señal, lo que quedó en cola en el teléfono.
- Contrasta en segundo plano la lectura del teléfono con la del servidor y abre discrepancias.
- Genera actas y exportaciones en segundo plano y **avisa en la campana del panel** cuando están listas.
- Da de alta o completa computadores y monitores a partir de las lecturas del agente.
- **Cada noche:** respaldo de la base de datos y limpieza de respaldos antiguos; por la mañana, comprobación de que el
  respaldo existe y es reciente, con aviso por correo si falta.
- **Cada día:** elimina documentos generados con más de treinta días y recortes de etiquetas de casos ya resueltos
  hace más de noventa días.
- **Cada semana:** elimina registros técnicos de tareas fallidas con más de una semana y actividad de bitácora con más
  de un año.
- **Correos:** bienvenida a la cuenta nueva, recuperación de contraseña y códigos del segundo factor.

No hay recordatorios de negocio: ni de revisiones pendientes, ni de solicitudes de traslado sin atender, ni de actas
sin firmar, ni de credenciales por vencer.

## 8. Datos personales

| Categoría | Finalidad | Medidas visibles |
|---|---|---|
| Nombre del **responsable** de cada bien | Atribuir la custodia y emitir el acta | Oculto para el auditor y fuera de la lista general; no viaja a la app de terreno ni a la revisión de sala; no aparece en mensajes de error ni en la salida de la carga; documentos que lo contienen se eliminan a los treinta días |
| **Cuentas de funcionarios** (nombre, correo, rol, unidad) | Autenticación y autorización | Segundo factor obligatorio; política de contraseñas; cierre de sesiones al cambiar clave; caducidad por inactividad; límites de intentos; respuestas que no revelan si una cuenta existe |
| **Registros de acceso y actividad** | Trazabilidad y auditoría | El correo de un ingreso fallido se guarda seudonimizado; la bitácora se poda al año; consultar la bitácora queda registrado; cada persona ve solo la actividad de lo que administra |
| **Nombre de red del equipo** (puede contener el nombre de una persona) | Identificar el computador | No se copia en los textos de alerta |
| **Fotos de bienes y recortes de etiquetas** (podrían captar incidentalmente a personas o papeles) | Evidencia e identificación | Almacenamiento privado; se sirven solo a quien puede ver el bien; el teléfono lee la etiqueta localmente y solo envía el recorte si se pide; recortes con retención de noventa días tras resolver |
| **RUT del proveedor** | Trazabilidad de la compra | Solo en la ficha, visible para quien edita |
| **Personas titulares que ejercen derechos** (identificación, contacto, evidencia de acreditación) | Cumplir la ley de protección de datos | Búsqueda enmascarada; evidencia cifrada y mínima (se guarda cómo se acreditó, no el número); almacenamiento privado |
| **Respaldos** (contienen todo lo anterior) | Continuidad | Descarga con permiso propio; limpieza periódica |

Otras medidas generales: errores internos registrados sin los valores de los datos; ningún recurso cargado desde
terceros; pantallas con sesión que no quedan en la memoria del navegador; documentos descargables solo por quien los
pidió y con enlace que vence.

Observación: el historial de movimientos conserva indefinidamente quién hizo cada acción; no se vio política de
retención ni de anonimización para ese historial.

## 9. Integraciones externas

- **Correo saliente** (servicio de envío de correo): bienvenida, recuperación, códigos y avisos de respaldo.
- **Servicio interno de lectura de texto en imágenes**: propio, en red privada, sin salida a internet.
- **Agente en los computadores** (Windows y Linux): envía lecturas de hardware con credencial por equipo.
- **Monitoreo de errores** (servicio de reporte de fallos), con los datos saneados antes de enviarse.
- **Sonda de salud** para un monitor externo: responde solo indicadores de sí o no.
- **Canal de avisos en tiempo real** hacia el panel (propio).
- **Segundo factor**: correo, aplicación autenticadora y llaves de acceso; mensajería instantánea prevista pero
  apagada.
- **Libro de cálculo** como formato de intercambio con la unidad de administración y finanzas (entrada y salida).
- **Servicio de consulta de identidad de personas** (maestro de personas) y **geocodificación**: piezas genéricas
  heredadas de la plantilla, sin uso funcional en el inventario.

No hay integración con el sistema contable ni de adquisiciones, ni con el portal de compras públicas (solo se anotan
sus números a mano), ni con recursos humanos, ni con firma electrónica.

## 10. Lo específico de esa municipalidad que NO debe pasar a un producto genérico

- **Prefijo y formato del código de inventario**, y la compatibilidad con las etiquetas antiguas que apuntan al enlace
  de su planilla anterior.
- **Nombres de unidades y recintos** precargados, y la unidad comodín para dependencias que no son municipales en
  sentido estricto (educación, salud, organismos externos alojados).
- **La forma exacta del libro**: nombres y orden de las seis hojas, encabezados, el texto de la hoja de guía y el
  título del resumen. Reproducen la planilla de esa municipalidad y **son probablemente obra suya**: un producto
  genérico debe definir su propio formato de intercambio y un importador con mapeo de columnas.
- **Las listas de estado físico y situación de uso**, tomadas tal cual de esa planilla.
- **La lista de tipos de mobiliario** y la categoría única de mobiliario (propuesta local sin validar).
- **Las listas de saneamiento**: equivalencias de marcas y modelos mal escritos, marcas de pantallas, patrones de
  placas madre; nacen de los errores concretos de su planilla.
- **El acta**: membrete con escudo y nombre de la municipalidad, colores institucionales, texto de la declaración y la
  terna de firmantes.
- **Plantilla de correo institucional**, paleta, escudo, dominio de correo y textos de bienvenida.
- **Nombres de los roles** y la decisión de que el funcionario genérico del panel no vea el inventario.
- **Sesgo tecnológico del modelo**: los campos y la guía hablan de «equipos»; el inventario partió como catastro
  informático y luego sumó vehículos y mobiliario.
- **Referencia al sistema contable concreto** que usa esa municipalidad (folio de ingreso de un proveedor de software
  determinado): en un producto genérico debe ser un campo de referencia externa configurable.
- **La carga por línea de comandos** a cargo del informático municipal.
- **Supuesto de red**: toda la municipalidad sale por una misma dirección y los sistemas se consultan desde la red
  interna.

## 11. Vacíos y dolores visibles

### Lo que falta
- **Baja formal**: no hay solicitud, causal (obsolescencia, deterioro, pérdida, robo, donación, remate), acto
  administrativo que la respalde, acta ni destino del bien. La baja es un cambio de valor, reversible y sin evento en
  el historial.
- **Solicitudes de traslado sin flujo**: no hay bandeja, aprobación, rechazo ni aviso al destinatario.
- **Resultado de la toma de inventario**: sin acta de cierre, sin informe de faltantes y sobrantes, sin firma, sin
  plan anual ni indicador de cobertura. Los bienes encontrados en una sala que no figuraban en ella no se registran
  como sobrantes dentro de la revisión.
- **Responsable como persona**: es texto libre; no hay ficha de funcionario, ni cambio de responsable con constancia,
  ni acta de devolución al dejar el cargo, ni firma electrónica ni registro de que el acta fue firmada.
- **Contabilidad**: sin depreciación, valor libro, umbral de activación, clasificación contable validada ni
  conciliación con el sistema contable. Los campos existen y no se usan en ningún reporte.
- **Multi-entidad**: una sola municipalidad; sin separación por organización.
- **Carga y catálogo sin pantalla**: la importación es solo para técnicos; no hay mantenedor de categorías, tipos ni
  catálogo de productos (son texto libre o se infieren).
- **Impresión de etiquetas**: el sistema reserva códigos pero no genera ni imprime las etiquetas.
- **Evidencia**: una sola foto por bien, solo en el alta; no hay fotos por verificación ni por daño, ni adjuntos
  (factura, decreto, acta firmada).
- **Geolocalización** de recintos o de verificaciones: no se usa.
- **Avisos de negocio**: ninguno por correo ni programado.
- **Manual de usuario**: no existe uno propio.

### Lo que está a medias o con defectos conocidos
- No está en producción; no hay entorno ni respaldo externo configurado. Cámara, escáner y lector de etiquetas no se
  han probado en un teléfono real.
- La app de terreno necesita señal para abrirse (la cola sin señal funciona solo una vez abierta) y el lector de
  etiquetas exige descargar antes un paquete pesado.
- La app de terreno solo tiene tema oscuro.
- El módulo de solicitudes de derechos fallaba al crear una solicitud.
- Problemas de accesibilidad abiertos: cabecera fija que tapa el foco en pantallas angostas; menú lateral móvil que no
  retiene el foco; acta en PDF sin etiquetado accesible y muy pesada.
- La bitácora muestra fechas y términos técnicos sin traducir.
- Decisiones abiertas: validez del mapa recinto–unidad; si el encargado debe poder dar altas; si el auditor debe ver
  el responsable; quién cierra una revisión de sala; firma del agente de equipos.
- Conviven en la app de terreno pantallas genéricas heredadas de una plantilla (padrón de elementos, visitas con
  geolocalización, historial) que no pertenecen al inventario y confunden el recorrido.

### Lo que un producto de nivel mundial haría mejor
- Ciclo de vida completo y formal: adquisición → alta → asignación → traslado → mantención → baja → disposición final,
  cada paso con su documento, su aprobación y su firma electrónica.
- Personas y cargos como entidades: actas de entrega y devolución, cierre de cargo al desvincularse, «mis bienes» para
  cada funcionario con confirmación propia.
- Toma de inventario planificada: campañas anuales, asignación de salas, avance en vivo, conciliación automática de
  faltantes y sobrantes entre salas, acta final firmada.
- Contabilidad integrada: depreciación, valor libro, reportes de cierre y conciliación con el sistema contable y con
  las órdenes de compra.
- Configuración por municipalidad sin tocar el producto: formato de código, estructura orgánica, catálogos, plantillas
  de actas, firmantes, formato de importación con mapeo asistido.
- Etiquetas: diseño e impresión desde el sistema, y soporte para lectura por radiofrecuencia.
- Funcionamiento sin señal de verdad (abrir, consultar y registrar) y sincronización con resolución de conflictos.
- Evidencia rica: varias fotos con fecha y posición por evento, adjuntos, y detección de datos personales en imágenes.
- Tableros de gestión: cobertura de revisión, antigüedad del parque, bienes sin responsable, alertas por unidad.
- Avisos y plazos: solicitudes pendientes, revisiones atrasadas, garantías y vida útil por vencer.
- Más clases de bienes con fichas propias (vehículos, maquinaria, inmuebles, intangibles), mantenciones y seguros.
