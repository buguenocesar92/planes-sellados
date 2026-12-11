# Manual del supervisor — sala de operaciones y panel

> Seguridad Pública · Municipalidad de Graneros. Este manual reemplaza, para el supervisor, a
> [`jefatura-y-supervision.md`](../jefatura-y-supervision.md) y a
> [`operadores-cambios-fase4.md`](../operadores-cambios-fase4.md) (dos guías de cambios, desactualizadas en
> partes). Todas las personas, patentes, direcciones y folios de las imágenes son **ficticios**.

## 1. Para quién es y qué usas

Este manual es para ti si tienes el rol **supervisor** en la central. En el recorrido de ejemplo eres
**Rodrigo Álvarez**, supervisor de turno: despachas cuando hace falta, pero sobre todo **decides** —
cancelas lo que no corresponde, vigilas la sala y el territorio, revisas los cierres que el vecino objetó,
escuchas audios, reproduces incidentes cerrados y ajustas el catálogo de tipos de incidente.

**Todo lo del operador también es tuyo.** Confirmar, descartar, ficha, asignar, encolar, reasignar,
desasignar, pánico, alertas de plazo, avisos de territorio, llamadas, enlace de ubicación, aviso de
cámara, apoyo, acuse por radio, nota de traspaso, «Mi turno», muro y mesón ARCOP se hacen igual: están
paso a paso en el [manual del operador](operador.md). Aquí va **lo que solo puedes hacer tú** y lo que el
operador te va a pedir.

Usas las mismas dos pantallas:

- **La sala de operaciones** (`/consola/sala`): igual que la del operador, con el botón **Cancelar…** en
  las tarjetas, la tecla **X** y las capas del mapa **Recorrido**, **Calor** y **Cobertura**. En el menú
  superior de la consola ves además **Eventos**.
- **El panel de administración** (`/admin`): tipos de incidente (plazo y protocolo), respuestas de vecinos,
  audio de terreno, fotos originales, reproducción de incidentes, revocar el acceso de terreno, tablero de
  gestión, solicitudes ARCOP y mantenciones de la flota (solo ver).

> **El mapa vive solo en la sala.** Las pantallas «Mapa operativo» y «Tablero de despacho» del panel están **ocultas** (no aparecen en el menú y, si abres su enlace, el sistema dice que no tienes acceso). En su lugar, el menú del panel trae **«Sala de operaciones»** y **«Mapa de la sala»**, que muestran el mismo mapa en vivo de la sala. Si alguien necesita volver a ver las pantallas viejas, es una decisión de informática (se enciende sin reinstalar nada).

![La sala vista por el supervisor: alertas «Por vencer» y «Al abrir», quién está en la sala y el botón rojo «Cancelar…» en las tarjetas](../img/roles/supervisor/02-sala-del-supervisor.webp)

### 1.1 Cómo entras

Igual que todo funcionario: **Acceso funcionarios** → **Correo electrónico** y **Contraseña** → **Entrar**
→ «Verificación en dos pasos» con el **Código de 6 dígitos** → **Verificar código**. Si no llegó, **Enviar
otro código**. Los errores posibles y qué hacer están en el
[manual del operador, 1.1](operador.md#11-cómo-entras-con-segundo-factor).

![Verificación en dos pasos](../img/roles/supervisor/01-verificacion-en-dos-pasos.webp)

**El sistema confirma:** te deja en la **sala de operaciones**, igual que al operador.

## 2. Tu día, en orden

### 2.1 Vigilar la sala: quién está, pánicos y plazos

**Qué es.** Tu primera tarea no es despachar todo: es que la sala funcione.

**Pasos:**

1. Arriba, en la barra, mira **quién está en la sala** (nombre y rol de cada persona conectada, p. ej.
   «Camila Fuentes · Operador»). Si nadie más está, dice «Nadie más en la sala».
2. Lee el resumen **Al abrir** («Hay 3 vencidos.») y las alertas ▲ **Por vencer** / ■ **Vencido**. Las
   tarjetas vencidas llevan borde rojo y la marca «Vencido»; las por vencer, «Por vencer».
3. Si un operador está saturado, toma tú el vencido: **Ver** → actúa → **Enterado**.
4. Un **pánico** también te llega a ti (franja roja y notificación): **Ver** → despacha apoyo por radio →
   **Enterado**. Paso a paso en el [manual del operador, 2.11](operador.md#211-atender-un-pánico-de-patrulla).

**El sistema confirma:** el «Enterado» de un vencido o un pánico queda registrado. Si nadie atiende un
aviso vencido, el sistema además escala por correo («Sigue sin atenderse · Folio …») a supervisión y
jefatura.

### 2.2 Cancelar un incidente con motivo

**Qué es.** Solo el supervisor cancela un incidente **ya confirmado** (duplicado, error, lo atendió otra
institución). El operador solo puede descartar avisos por confirmar, así que te lo va a pedir.

**Pasos:**

1. En la tarjeta toca **Cancelar…** (tecla **X**).
2. En «Cancelar el incidente» escribe el **Motivo** («Obligatorio: queda en el incidente y en la
   bitácora.»), p. ej. «Duplicado: Inspección municipal ya fiscaliza la feria.».
3. Toca **Cancelar el incidente**. **Volver** cierra sin cancelar.

También desde el panel: **Incidentes** → menú **⋮** de la fila → **Cancelar**.

![Diálogo «Cancelar el incidente» con el motivo escrito](../img/roles/supervisor/03-cancelar-el-incidente.webp)

**El sistema confirma:** el incidente queda cancelado, sale del tablero y de cualquier cola, la patrulla
(si tenía) queda disponible y el vecino ve «Cerrado por la central.» con el motivo. Escríbelo pensando en
que lo lee el vecino: sin nombres ni datos de otras personas.

**Si algo sale mal:** «Motivo es obligatorio.» / «El motivo de cancelación no puede estar vacío.» —
escríbelo. Si un operador estaba asignando ese mismo incidente, a él le aparece la franja ámbar «Otra persona cambió este incidente antes que tú. Un incidente en estado «Cancelado» no puede pasar a «Asignado». La sala ya se actualizó.»: es lo esperado.

**Cuándo cancelar y no «resolver».** La sala muestra **Resolver…** solo cuando el incidente está «En sitio»: el
sistema **no acepta cerrar uno que aún no llegó la patrulla**.
Si la patrulla nunca va a llegar porque el caso no corresponde, la salida correcta es **cancelar con
motivo**, no resolver.

### 2.3 Avisos de territorio

**Qué es.** La sala vigila el territorio: avisa si un móvil sale o vuelve a la comuna, deja de reportar su
posición 20 minutos o se queda detenido 20 minutos (fuera de un incidente en el lugar).

**Pasos:** lee el aviso («Móvil M-01 salió de la comuna»), comunícate por radio con la patrulla y ciérralo
con **Cerrar**.

![Aviso de territorio «Móvil M-01 salió de la comuna» sobre la sala](../img/roles/supervisor/04-aviso-de-territorio.webp)

Los umbrales son puntos de partida, no una política aprobada. Si ves que un móvil sale seguido sin razón,
eso es tema de supervisión, no del sistema.

### 2.4 Las capas del mapa

**Qué es.** El mapa de la sala tiene cuatro capas (**Capa del mapa**): **En vivo**, **Recorrido**,
**Calor** y **Cobertura**. Las tres últimas son históricas y las ve supervisión.

**Pasos:**

- **En vivo:** patrullas por estado, incidentes por prioridad y el rastro reciente de cada móvil. **Seguir
  a** un móvil y «Mostrar sólo ese móvil».
- **Recorrido:** en **Turno** elige un turno (p. ej. «P-04 · 28/09 23:53») y toca **Reproducir** /
  **Pausar**; la velocidad va en **1×**, **4×** y **16×** y el reloj muestra el instante. Debajo, «Lo que
  pasó en el turno».
- **Calor:** dónde se concentran los hechos. Filtra por **Tipo**, **Período**, **Franja horaria**
  (p. ej. «Mañana (6–12 h)»), **Días** (lunes a viernes / fin de semana), **Desde** y **Hasta**. «La
  mancha es más intensa donde hubo más hechos; los de prioridad alta pesan más.»
- **Cobertura:** «Verde: por dónde pasaron las patrullas en los últimos días (celdas de una manzana).
  Donde no hay verde, no pasó nadie.»
- Sin fechas: «los últimos 12 meses (calor) o los días de retención del rastro (cobertura y recorridos)».

![Capa «Recorrido»: el turno de la P-04 dibujado sobre el mapa, con el número de posiciones y su hora](../img/roles/supervisor/05-capa-recorrido.webp)

![Capa «Calor» con los filtros Tipo, Período, Franja horaria, Días, Desde y Hasta](../img/roles/supervisor/06-capa-calor.webp)

**Si algo sale mal:** «El mapa de calor muestra como máximo 12 meses de una vez.» — acorta el período.
«Sin movimiento en las últimas 12 horas.» — no hubo eventos. «No se pudo cargar el mapa. Revisa la conexión
y vuelve a intentarlo.» — **Reintentar**. El rastro GPS se guarda 30 días: recorridos más viejos ya no
existen.

### 2.5 La vista muro

**Qué es.** La pantalla grande para la pared de la central: incidentes abiertos, plazos y patrullas, en
letra grande y siempre al día.

**Pasos:** abre **Muro** (`/consola/muro`) en el computador de la pantalla de pared.

![Vista muro: mapa de la comuna, «Incidentes abiertos (8)» con su plazo y «Patrullas (5)» con su estado](../img/roles/supervisor/07-vista-muro.webp)

**El sistema confirma:** «Incidentes abiertos (N)» con «Al día», «Por vencer» o «Vencido», y las
patrullas con su estado. Si no caben, «y N más». Estados vacíos: «Sin incidentes abiertos.», «Sin
patrullas en turno.».

### 2.6 Reproducir un incidente cerrado

**Qué es.** Ver como una película lo que pasó en un incidente ya cerrado: el recorrido del móvil y cada
cambio de estado. Sirve para revisar los tiempos de reacción sin depender de la memoria de nadie.

**Pasos:**

1. En el panel abre el incidente cerrado y toca **Reproducir en la consola** (se abre en otra pestaña).
2. En «Reproducción · 2026-000111» revisa los datos del incidente y **Lo que pasó** (p. ej. «Pasó de
   Asignado a Aceptado», «Pasó de Aceptado a En sitio»).
3. Toca **Reproducir** / **Pausar**, elige la velocidad (**1×**, **4×**, **16×**) y arrastra la barra del
   instante.

![Reproducción del hurto 2026-000111: recorrido de la P-04 y la lista «Lo que pasó»](../img/roles/supervisor/08-reproduccion.webp)

**El sistema confirma:** el mapa muestra el móvil con su hora y lo que ya ocurrió.

**Si algo sale mal:**

- «El rastro GPS de este incidente ya no está disponible: se purgó por el plazo de retención.» — pasaron
  más de 30 días.
- «Reproducción automática desactivada (preferencia de menos movimiento).» — tu equipo pide reducir el
  movimiento: avanza con la barra.
- Si el incidente todavía está abierto, no se puede reproducir.

### 2.7 Tipos de incidente: plazo propio (SLA) y protocolo

**Qué es.** Cada tipo de hecho puede tener **su propio plazo** por etapa y un **protocolo** —qué hacer
primero— que el operador lee en la ficha. Lo editas tú (y el administrador); la jefatura solo lo ve.

**Pasos:**

1. En el panel entra a **Tipos de incidente** y abre el tipo (p. ej. «Riña»).
2. Revisa **Código** («Sin acentos ni eñes…»), **Nombre**, **Prioridad sugerida** («Precarga la prioridad
   al registrar; el operador puede cambiarla.»), **Color de la etiqueta** (se elige de una lista), **Orden en la lista** y **Activo**
   («Un tipo inactivo no se ofrece al registrar, pero se conserva en el histórico.»).
3. En **SLA propio y protocolo** completa solo lo que quieras cambiar (vacío = el plazo general):
   **SLA de pánico (min)**, **SLA de denuncia sin confirmar (min)**, **SLA sin atender (min)** («Plazo para
   asignar un pendiente de este tipo.») y **SLA de asignado sin acuse (min)**.
4. En **Protocolo** escribe qué hacer primero (hasta 2000 caracteres), p. ej. «Confirmar si hay lesionados
   y si siguen en el lugar. Pedir apoyo de Carabineros antes de acercarse.».
5. Toca **Guardar cambios**.

![Tipo «Riña»: SLA sin atender de 5 minutos y el protocolo, con el aviso «Guardado»](../img/roles/supervisor/09-sla-propio-y-protocolo.webp)

**El sistema confirma:** «Guardado». Desde ese momento la sala usa ese plazo en sus alertas y la ficha
muestra el protocolo. (La captura está tomada con la cuenta del administrador: el formulario es el mismo.)

**Importante:** el protocolo se redacta sin saber a qué aviso concreto se va a aplicar: **nunca nombres,
direcciones ni datos de una persona real**. El vecino nunca lo ve. Los **Tipos de procedimiento** (código,
nombre, categoría, si permite infracción) también los editas tú; los pasos de cada procedimiento vienen
cargados y no tienen pantalla para editarlos.

### 2.8 Revisar las respuestas «No se resolvió» de los vecinos

**Qué es.** Cuando la patrulla cierra un aviso, la app del vecino le pregunta si se resolvió. Si responde
**«No se resolvió»**, lo revisas tú. El caso **no se reabre solo**.

**Qué ves y qué no.** Tú ves **solo las respuestas «No se resolvió»**, y solo puedes **leerlas**. Las
demás respuestas, **aprobar para el equipo** o **descartar** (moderar) son de la **jefatura**: tú no
tienes esos botones.

**Pasos:**

1. En el panel entra a **Respuestas de vecinos**.
2. Filtra por **¿Se resolvió?** o **Moderación** si hace falta.
3. En la fila toca el ícono del ojo (**«Leer la respuesta»**): se abre «Respuesta del vecino» con el folio, **¿Se resolvió?**, la
   **Calificación**, si quiere felicitar a la patrulla y el **Comentario**. Ciérralo con **Cerrar**.
4. Decide qué hacer: llamar al vecino para orientarlo, revisar el cierre con la patrulla, reproducir el
   incidente (2.6).

**El sistema confirma:** la lectura queda en la bitácora («Respuesta del vecino leída»). Si el vecino no
dejó texto o nota verás «Sin comentario.» o «Sin calificación».

Esta forma de trabajar está pendiente de ratificar por la dirección del proyecto. El comentario del
vecino es un dato personal: léelo solo para resolver el caso y no lo copies a otros lados.

### 2.9 Escuchar el audio de terreno y retenerlo

**Qué es.** Si la patrulla grabó la intervención, el audio y su transcripción aparecen en la ficha del
incidente, en **Cronología de audio**. Tú puedes **escucharlo** y **retenerlo** para que el borrado
automático no lo toque (por un sumario o una causa). **Descargar** una copia es solo de la jefatura.

> La grabación de audio en terreno **está apagada en producción** hasta que Asesoría Jurídica y la
> Dirección la aprueben. Esta sección aplica cuando se encienda.

**Pasos:**

1. En el panel abre el incidente y baja a **Cronología de audio**: cada grabación dice cuándo y quién la
   hizo, cada tramo trae su reproductor y, si existe, la «Transcripción automática — el audio es el
   registro».
2. Para retener: **Retener por procedimiento en curso** → **Motivo** (p. ej. «Sumario administrativo N° … /
   Causa RUC …») y **Revisar el** (máximo un año) → **Retener**.
3. Para liberar: **Levantar la retención** → **Motivo** → confirma.

![Cronología de audio de un pánico: grabación, tramo con reproductor, transcripción y «Retener por procedimiento en curso»](../img/roles/supervisor/10-cronologia-de-audio.webp)

*(La captura es de la cuenta de la jefatura: el botón **Descargar** que se ve junto al tramo no aparece
para el supervisor.)*

**El sistema confirma:** «Grabación retenida» / «Retención levantada». En la sala, la tarjeta dice
«Audio: Hay grabación».

**Si algo sale mal:** «Este incidente no tiene audio grabado.»; «Audio borrado por plazo de conservación.
La fila se conserva como registro.» (pasaron 180 días sin retención); «Esa grabación no es de este
incidente.» (avisa al administrador). Escuchar y retener quedan en la bitácora.

### 2.10 Ver la foto original sin difuminar

**Qué es.** Con el difuminado de caras encendido, todos ven las fotos de terreno con las caras borrosas. El
original solo se abre **con motivo**, y queda registrado quién lo vio, cuándo y por qué.

> El difuminado de caras **nace apagado** y espera la decisión de Asesoría Jurídica. Esta sección aplica
> cuando se encienda.

**Pasos:**

1. En el panel abre el procedimiento (o el incidente) y baja a **Fotos**: cada foto dice «Caras
   difuminadas: N».
2. Toca **Ver original** (que se vea el original queda registrado en la bitácora).
3. En «Ver el original con las caras» escribe el **Motivo** («Obligatorio: queda en la bitácora de
   fotos.»), p. ej. «Oficio N° 1234 de la Fiscalía Local, …».
4. Toca **Ver original**.

![Diálogo «Ver el original con las caras» con el motivo del oficio](../img/roles/supervisor/11-ver-original.webp)

**El sistema confirma:** se abre el original. «Queda registrado quién lo vio, cuándo y con qué motivo. La
copia difuminada sigue siendo la que ve el resto.» El permiso sirve **una sola vez y por un minuto**: para
volver a verlo, pídelo de nuevo con motivo. El motivo nunca viaja en la dirección web.

**Si algo sale mal:** una página de «prohibido» (403) significa que pasó el minuto o que no tienes el
permiso: vuelve a pedirlo desde **Ver original**.

### 2.11 Revocar el acceso de terreno (teléfono perdido)

**Qué es.** Si un patrullero pierde el teléfono del turno, o deja el servicio, le cortas el acceso a la
app de terreno sin esperar al administrador.

**Pasos:**

1. En el panel entra a **Usuarios**: tú ves solo las cuentas de patrulleros. Busca a la persona.
2. En su fila toca **Revocar acceso de terreno**.
3. Escribe el **Motivo** («Obligatorio. Queda en la bitácora. Sin correos ni datos de personas.»), p. ej.
   «Teléfono extraviado durante el patrullaje».
4. En **Qué hacer** marca lo que corresponde:
   - **Cerrar sus sesiones de la app de terreno** — cierra la app en ese teléfono.
   - **Quitar el rol Patrullero: cierra la sesión abierta y no le deja abrir otra** — impide que vuelva a
     entrar.
5. Toca **Revocar**.

![Revocar acceso de terreno: motivo, las dos casillas y el error «Marca al menos una de las dos casillas.»](../img/roles/supervisor/12-revocar-acceso-de-terreno.webp)

![«Acceso de terreno revocado»: conserva el rol patrullero, puede volver a entrar con su contraseña](../img/roles/supervisor/13-acceso-revocado.webp)

**El sistema confirma:** «Acceso de terreno revocado» con el resumen («Se cerró 1 sesión de la app de terreno.» o «Se cerraron N sesiones…»): «… Ya no tiene el rol patrullero: no
puede volver a entrar a la app.» o «… Conserva el rol patrullero: con su contraseña puede volver a entrar.
Si el teléfono se perdió, quita el rol o cambia la contraseña.». En el teléfono aparece «Tu sesión se
cerró: la central revocó el acceso de este teléfono.». Si no había sesiones abiertas ni quitaste el rol,
el aviso es informativo y se titula «No había nada que revocar».

**Importante:** cerrar las sesiones **no impide volver a entrar** con la contraseña. Si el teléfono se
perdió de verdad, **quita también el rol Patrullero** (o pide al administrador que cambie la contraseña). No existe
«desactivar usuario».

**Si algo sale mal:**

| Mensaje | Qué pasó |
|---|---|
| «Marca al menos una de las dos casillas.» | No elegiste qué revocar. |
| «El motivo es obligatorio, de hasta 200 caracteres y sin correos.» | Motivo vacío, muy largo o con un correo. |
| «El acceso de un administrador no se revoca desde aquí.» | La cuenta es de un administrador. |
| «No puedes revocar tu propio acceso desde aquí.» | Intentaste revocarte a ti. |
| «No se pudieron cerrar sus sesiones de terreno — Puede que alguna sesión de la app de terreno siga abierta. …» | Falla parcial (el aviso dice si el rol SÍ o NO se quitó): vuelve a intentarlo y, si se repite, avisa al administrador. |

### 2.11 bis Lo nuevo de la sala: mapa, fotos, derivaciones y papelera

- **«Ver en el mapa» y el mapa en otra ventana:** iguales que para el operador
  ([operador.md, 2.15](operador.md#215-el-mapa-de-la-sala)). Con dos monitores, saca el mapa a uno y deja la
  sala en el otro.

  ![La sala con el aviso «El mapa se está mostrando en otra ventana.» y el botón «Volver a mostrar aquí»; las columnas se quedaron con el espacio del mapa](../img/roles/operador/23-mapa-en-otra-ventana.webp)

  ![La ventana del mapa en la segunda pantalla: solo el mapa, a pantalla completa, con su indicador de conexión en vivo](../img/roles/operador/24-ventana-del-mapa.webp)

- **Fotos del incidente.** En la ficha, la sección **Fotos** muestra miniaturas con su origen: **«Tomada por
  la patrulla»**, **«Enviada con la denuncia»** o **«Recibida por otro canal»**. Toca una miniatura para abrir
  la **galería**: foto grande, «2 de 5», flechas ← → para pasar, y **Esc** para cerrarla (el foco vuelve a la
  miniatura). Si el sistema difuminó las caras, la galería lo dice («Caras difuminadas»). «Sin fotos
  todavía.» cuando no hay. Ver la foto **original** sin difuminar sigue siendo la tarea de la sección 2.10.

  ![La ficha del incidente 2026-000123 desplazada hasta «Fotos»: tres miniaturas de dibujos de demostración (una reja con el cerrojo forzado, un auto con patente y otra vista de la reja)](../img/roles/operador/27-ficha-con-fotos.webp)

  ![La galería de fotos abierta sobre la ficha: la foto grande, «2 de 3», las flechas para pasar de una a otra y el botón para cerrar](../img/roles/operador/28-galeria-de-fotos.webp)
- **Derivaciones.** Cuando un incidente se cierra como «Derivado a otra unidad», la ficha muestra **«Derivado
  a»** con la unidad (Carabineros, Bomberos, SAMU, DIDECO, Tránsito municipal, Obras municipales u Otra
  unidad) y el motivo. Queda ligado al incidente, no a un papel suelto.
- **«Enterado».** Tú y el operador son los únicos que lo ven y lo marcan en pánicos y vencidos; la jefatura no.
- **Borrar un incidente: no puedes.** Un supervisor **no tiene** el botón de borrar. Si hay un incidente
  duplicado o cargado por error, usa **Cancelar…** con motivo (sección 2.2): queda como cancelado y en los
  reportes. Borrarlo de verdad (mandarlo a la **papelera**) lo hace solo el **administrador**, con motivo y
  constancia; si lo necesitas, pídeselo con el folio.
- **Modo demostración.** Si en la sala ves **Modo demostración**, es para capacitar con datos ficticios
  «[DEMO]» y **no existe en el sistema real**; supervisión y administración son quienes pueden usarlo en el
  ambiente de capacitación («Detener y limpiar» deja todo como estaba). El botón está en la barra de la sala; lleva a la
  **vista de demostración**, donde eliges uno de los cuatro guiones con **Reproducir** y ves a la vez el teléfono,
  la sala y el panel del mismo caso. Mientras corre, una franja dice «Paso N/M · …» y ofrece **Pausar/Reanudar**,
  **Siguiente paso** y **Detener y limpiar**.

  ![La barra de la sala del supervisor en el ambiente de capacitación: junto a «Pantalla completa», el botón «Modo demostración»](../img/roles/supervisor/14-modo-demostracion-boton.webp)

  ![La vista de demostración: los cuatro guiones con su botón «Reproducir» y, debajo, el teléfono, la sala y el panel del mismo caso](../img/roles/supervisor/15-vista-de-demostracion.webp)

  ![La vista de demostración reproduciendo la denuncia de un vecino de punta a punta](../img/roles/supervisor/16-demostracion-en-curso.webp)
- **Tema de la consola.** **Automático**, **Claro** u **Oscuro**, en la barra: se guarda por navegador.

  ![La barra superior de la sala con el selector «Tema de la consola»: Automático, Claro y Oscuro, con una marca «✓» en el elegido](../img/roles/operador/25-selector-de-tema.webp)

### 2.12 Otras tareas del panel

- **Tablero de gestión** (menú **Tablero de gestión**): cuánto espera un aviso hasta tener patrulla y hasta
  que llega (mediana y percentil 90, por franja horaria y por tipo) y qué porcentaje se asigna dentro del
  plazo cada mes. Elige **Desde el mes**, **Hasta el mes** y **Mínimo de casos**. Con pocos datos dice
  «Pocos casos». Mide a la central: por eso el operador no lo ve.
- **Solicitudes ARCOP** (derechos del titular, Ley 21.719): el operador las **recibe** en el mesón; tú las
  **resuelves**. Filtra por **Plazo legal** («Vencidas», «Por vencer (5 días)», «Sin resolver»), toca
  **Tomar** → «Tomar la solicitud» (queda «en trámite») y luego **Resolver** (con **Cómo se resuelve** y
  **Fundamento de la resolución**, que es literalmente lo que se le responde al titular), **Rectificar** o
  **Suprimir** según el derecho; para acceso o portabilidad, **Descargar el expediente**. Si fuiste tú quien
  la recibió, el diálogo te advierte: quien recibe no debería resolver. *(Esta bandeja no se pudo grabar en
  el ambiente de prueba; los textos salen del catálogo funcional.)*
- **Mantenciones y vencimientos de la flota**: ves el kilometraje, la revisión técnica, el permiso de
  circulación, el SOAP y el historial de mantenciones, sin editar (edita la jefatura).
- **Turnos**: abrir, cambiar el móvil y cerrar turnos, igual que el operador
  ([manual del operador, 2.2](operador.md#22-abrir-el-turno-de-una-patrulla-panel)). Si al registrar su
  checklist una patrulla sale sin radio o sin chaleco, te llega una notificación con el turno y lo que
  falta.

## 3. Lo que el sistema hace solo y te afecta

- **Segundo escalón de los avisos sin atender**: si un aviso sigue sin atenderse, el correo «Sigue sin
  atenderse · Folio …» llega a supervisión y jefatura (por defecto a los 60 minutos, o según el plazo del
  tipo que tú configuraste).
- **Aviso de pánico**: además de la franja en la sala, recibes una notificación.
- **Checklist incompleto**: si falta radio o chaleco al salir, recibes una notificación con enlace al turno.
- **Turnos olvidados**: un turno abierto más de 16 horas se cierra solo como «Cerrado automáticamente».
- **Borrado por plazo** (cada noche, Ley 21.719): rastro GPS a los 30 días (después no se puede reproducir
  un recorrido), audio a los 180 días salvo que lo retengas, fotos a los 180 días, datos del denunciante
  180 días después de cerrar. Varios plazos están pendientes de ratificar por Asesoría Jurídica.
- **Transcripción del audio**: cuando está lista, aparece sola en la «Cronología de audio».

## 4. Privacidad y buenas prácticas (Ley 21.719)

- Tienes más acceso que el operador (audio, fotos originales, comentarios de vecinos, reproducción). **Todo
  eso queda en la bitácora** con tu usuario: escuchar, retener, ver un original, leer una respuesta,
  revocar un acceso.
- **Motivo siempre real y sin datos personales**: un número de oficio, de sumario o de causa; nunca
  nombres, RUT ni correos.
- **Ver un original es la excepción**, no la rutina: solo con un requerimiento concreto.
- **El protocolo de un tipo** se redacta en general, sin nombres ni direcciones.
- **La satisfacción del vecino** se muestra agregada para la comuna, nunca por funcionario. Las respuestas
  «No se resolvió» son para corregir el servicio, no para evaluar personas.
- **Separación de funciones en ARCOP**: no resuelvas una solicitud que recibiste tú.
- **Usuarios**: solo ves patrulleros, a propósito (minimización). No uses esa lista para otra cosa que
  cortar un acceso.

## 5. Preguntas frecuentes

**Un operador me pide cancelar un incidente asignado. ¿Cancelo o resuelvo?** Si la patrulla no fue ni va a
ir (duplicado, otra institución), **cancela con motivo**. «Resolver…» solo aparece con el incidente «En
sitio».

**Cancelé y el operador vio una franja ámbar.** Es lo esperado: él estaba actuando sobre el mismo
incidente. La sala le muestra el estado real.

**¿Puedo aprobar una felicitación de un vecino?** No: moderar las respuestas es de la jefatura. Tú lees
solo las «No se resolvió».

**¿Por qué no veo el botón «Descargar» en el audio?** Entregar una copia (a Fiscalía, a un sumario) es
solo de la jefatura. Tú escuchas y retienes.

**El audio dice «Audio borrado por plazo de conservación».** Pasaron 180 días sin retención. La fila queda
como registro, pero el audio ya no existe. Si hay un procedimiento en curso, retén a tiempo.

**Abrí el original de una foto y al volver a abrirlo me dio «prohibido».** El permiso dura un minuto y sirve
una vez. Vuelve a pedirlo con motivo.

**La reproducción dice que el rastro GPS ya no está disponible.** El recorrido se borra a los 30 días.
Sigue disponible el historial de estados.

**Cerré las sesiones y el patrullero volvió a entrar.** Cerrar las sesiones no impide entrar con la
contraseña. Quita el rol Patrullero o pide cambiar la contraseña.

**No encuentro a una operadora en «Usuarios».** Como supervisor ves solo patrulleros. Cuentas de otros
roles: el administrador.

**Cambié el SLA de un tipo y no noto el cambio.** El plazo propio se aplica en las alertas de la sala para
ese tipo; si dejaste el campo vacío, usa el general de la central.

**¿La jefatura puede cambiar el protocolo?** No: la jefatura solo ve los tipos de incidente. Los editan el
supervisor y el administrador (la guía anterior de jefatura decía otra cosa: estaba desactualizada).

## 6. Referencias

- **Video:** `curso-supervisor.mp4` (se distribuye aparte; 12:26). Capítulos: 01 Preparación del sistema ·
  02 Ingreso de funcionarios · 05 La sala recibe el aviso · 06 Asignar la patrulla · 09 Variantes de
  despacho · 10 Pánico de una patrulla · 14 Grabar la intervención y dictar · 16 Supervisión en vivo · 17b
  Traspaso del turno en la sala · 20 Privacidad: edad del titular y foto original · 21 Control: acceso,
  auditoría y salud. En los capítulos 01, 14, 20 y 21 actúan el administrador o la jefatura; el supervisor
  tiene los mismos permisos para esas tareas, salvo descargar audio.
- **Reemplaza a:** [`jefatura-y-supervision.md`](../jefatura-y-supervision.md) y
  [`operadores-cambios-fase4.md`](../operadores-cambios-fase4.md), en lo que toca al supervisor.
- **Complemento:** [manual del operador](operador.md) (todas las tareas de despacho).
- **Fuentes:** [`funcional/catalogo-tareas.md`](../funcional/catalogo-tareas.md) (SUP-01 a SUP-10, OPE-13 a
  OPE-16, OPE-27, AUT-01, AUT-12), [`funcional/mapa-funcional.md`](../funcional/mapa-funcional.md) §11
  (hallazgos 1, 6 y 11), `RolesSeeder` y `RespuestaDelVecinoPolicy` (quién lee y quién modera). Capturas de
  `demo/salida/final/` (capítulos 01, 02, 09, 14, 16, 20 y 21).
