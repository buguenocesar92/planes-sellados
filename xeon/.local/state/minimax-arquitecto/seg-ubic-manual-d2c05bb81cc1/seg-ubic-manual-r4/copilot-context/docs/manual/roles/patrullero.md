# Manual del patrullero — app «Terreno Graneros»

> Seguridad Pública · Municipalidad de Graneros. Este manual reemplaza a
> [`patrulleros-app-terreno.md`](../patrulleros-app-terreno.md) (que solo contaba dos cambios sueltos).
> Todas las personas, patentes, direcciones y folios de las imágenes son **ficticios**.

## 1. Para quién es y qué usas

Este manual es para ti si sales a la calle en un móvil municipal como **conductor o acompañante**.
Tu herramienta es una sola: la app **«Terreno Graneros»**, instalada en el teléfono Android del turno.
En la app se lee «Seguridad Pública · Municipalidad de Graneros» y, arriba a la derecha, el código de tu
móvil (por ejemplo **P-01**).

Con la app:

- recibes los incidentes que te despacha la central, los aceptas, llegas y los resuelves;
- registras tu checklist de salida, tus rondas y tus procedimientos (control, fiscalización, apoyo);
- pides apoyo inmediato con el botón **PÁNICO**;
- cierras el turno con el odómetro y una foto del tablero.

No entras al panel web ni a la sala de operaciones: si inicias sesión en la web con tu cuenta, llegas a la
portada pública y nada más. Todo tu trabajo está en el teléfono.

![Pantalla del turno: cabecera con conexión, GPS y cola; patrulla y dotación; botón PÁNICO siempre abajo](../img/roles/patrullero/01-pantalla-del-turno.webp)

**Cómo es la pantalla del turno.** Todo va en una sola columna que se recorre hacia abajo:

- **Cabecera** (siempre visible): el estado de la conexión («EN LÍNEA», «Sin señal» o «La central no
  responde»), el estado del GPS («GPS ok» o, si no reporta, «Sin GPS») y cuántas acciones esperan señal («0 · AL DÍA» cuando no hay
  nada pendiente). Debajo, el selector del tema de la app: **Automático**, **Claro** u **Oscuro**.
- **Ayuda** (y **Llamar a la central**, si la Municipalidad configuró el número).
- **Patrulla y dotación**: el móvil, quiénes van y con qué rol, y los botones de disponibilidad.
- **Checklist de salida**, estado del **GPS**, **cola** de envíos pendientes.
- **Ronda**, **Incidente asignado**, **Procedimiento**, **Lo de hoy**, **Cerrar turno** y **Salir del dispositivo**.
- **PÁNICO**: el botón rojo de abajo está **siempre** a mano, en cualquier parte de la pantalla. Aunque
  lleguen varios avisos de la central a la vez, o el teléfono sea chico, tenga el texto agrandado o el
  teclado abierto, el PÁNICO no se tapa ni se sale de la pantalla: lo que sobra se recorre con el dedo
  dentro de su propio recuadro.

**El ícono y la pantalla de arranque.** La app se identifica con el **escudo oficial de la Municipalidad
de Graneros**: es el ícono que ves en la pantalla de inicio del teléfono (sobre un fondo petróleo, y en
Android 13 o más nuevo se tiñe con el color de tu tema) y el que aparece un instante al abrirla. Si ves
un ícono distinto (el genérico de Android u otro dibujo), no es la app oficial: no ingreses con tu cuenta
y avisa a informática.

![El ícono de la app (el escudo oficial sobre fondo petróleo) y la pantalla de arranque con el mismo escudo](../img/roles/patrullero/48-icono-y-pantalla-de-arranque.webp)

### 1.1 Instalar la app y dar los permisos

La app la entrega la Municipalidad como un archivo APK firmado; no está en la tienda de Google. **El
teléfono lo prepara quien lo instala** (encargado de informática o tu jefatura), con la guía
[Puesta en marcha de un teléfono de patrulla](puesta-en-marcha-telefono.md): descarga el APK, concede
el permiso de «instalar apps desconocidas» solo a ese archivo, **inscribe el teléfono en el catálogo de
actualizaciones** con un código de un solo uso (en la pantalla de ingreso, «Inscribir este teléfono en el
catálogo de actualizaciones») y deja los permisos listos. Si el teléfono es tuyo y lo
preparas tú, sigue esa guía paso a paso. Nunca instales una «Terreno Graneros» que te llegue por otro
lado (WhatsApp, un enlace, un correo).

![Pantalla de ingreso con «Inscribir este teléfono en el catálogo de actualizaciones» desplegado: el campo «Código de inscripción» con un código de ejemplo y el botón Inscribir](../img/roles/patrullero/42-inscribir-en-el-catalogo.webp)

Qué debe quedar bien en **tu** teléfono antes de salir está resumido en
[Tu teléfono de patrulla: revisión y problemas frecuentes](telefono-del-patrullero.md). Lo esencial:

1. **Ubicación → «Permitir todo el tiempo» y «Usar ubicación precisa».** Sin esto, la central deja de
   verte cuando apagas la pantalla. Si solo diste «Mientras se usa la app», la app te lo dice en la
   pantalla del turno: «Dejarás de reportar con la pantalla apagada: activa «Permitir todo el tiempo».»
   con el botón **Activar reporte con pantalla apagada** (abre los ajustes de la app: **Permisos →
   Ubicación → «Permitir todo el tiempo»**; la app muestra esos pasos junto al botón).
2. **Notificaciones → Permitir.** Es lo que hace sonar y vibrar el teléfono cuando te despachan, aunque
   esté bloqueado. Si las niegas verás «Avisos apagados — Sin permiso de avisos: no vas a enterarte de un
   incidente nuevo si no tienes la app abierta.» con el botón **Activar avisos de incidentes**.
3. **Cámara** (fotos de cierre, procedimientos y odómetro). La pide la primera vez que tocas
   «Adjuntar foto» o «Foto del tablero».
4. **Batería sin restricciones** para «Terreno Graneros» (ajuste de Android, no de la app). Con el ahorro
   de batería agresivo, algunos teléfonos congelan la app en el bolsillo aunque tengan el permiso de
   ubicación. Se explica en la guía de arriba.

Mientras dure el turno, Android muestra una notificación fija **«Turno activo — Reportando tu posición a
la central mientras dure el turno.»**. Es normal: indica que el GPS sigue reportando con la pantalla
apagada. No la cierres a la fuerza. *(imagen pendiente: teléfono real)*

**Actualizaciones.** La app se actualiza sola desde el catálogo de la Municipalidad, **fuera de turno**
(sección 3.2). No hace falta que busques versiones nuevas.

### 1.2 Ingresar

**Qué es:** entras con tu correo y tu contraseña municipales. La app solo habla con el servidor de la
Municipalidad; esa dirección viene fija y no se puede cambiar.

**Pasos**

1. Abre **Terreno Graneros**.
2. En **«Ingresa a tu turno»** escribe tu **Correo** y tu **Contraseña**.
3. Toca **Ingresar** (mientras entra, el botón dice «Ingresando…»).

![Pantalla «Ingresa a tu turno» con Correo, Contraseña e Ingresar](../img/roles/patrullero/02-ingresa-a-tu-turno.webp)

> En la imagen se ve además la fila **Servidor** y, abajo, el aviso «Turno cerrado. Se cerró la sesión de
> este teléfono.» (la captura se tomó justo después de cerrar un turno). En la app oficial la dirección del
> servidor no se puede cambiar.

**El sistema confirma:** si la central ya abrió tu turno, entras directo a la pantalla del turno. Si no,
ves «Esperando que la central abra tu turno» (sección 2.1).

**Si algo sale mal**

- «Las credenciales no coinciden.» — correo o contraseña equivocados, **o** tu cuenta no tiene el rol de
  patrullero (el mensaje es el mismo a propósito). Revisa lo escrito; si sigue, pide a tu supervisor que
  revise tu cuenta.
- «Esta app solo se conecta al servidor de la Municipalidad: la dirección no se puede cambiar.» — alguien
  intentó cambiar el servidor. No es necesario: déjalo como está.
- «La sesión venció: vuelve a ingresar.» — escribe de nuevo correo y contraseña.
- «Tu sesión se cerró: la central revocó el acceso de este teléfono.» — un supervisor cortó el acceso de
  ese teléfono (por ejemplo, si se perdió). Habla con él antes de volver a entrar.

## 2. Tu turno, en orden

### 2.1 Si no tienes un turno abierto

**Qué es:** el turno lo abre la **central**, con la dotación (quiénes salen) y el móvil. Si todavía no lo
hizo, la app no tiene nada que mostrarte. **No es un problema de la app.**

**Pasos**

1. Lee el mensaje: «Esperando que la central abra tu turno. La central lo abre con la dotación y el móvil.
   No es un problema de la app: tu sesión está bien.»
2. Avisa a la central que ya ingresaste (por radio, o mira el número en **Ayuda**).
3. No tienes que tocar nada más: cuando la abran, la pantalla cambia sola (la app revisa cada minuto; dice
   «Consultando a la central…» mientras revisa). Si prefieres irte, toca **Salir del dispositivo** y confirma.

![«Esperando que la central abra tu turno» con los dos pasos, Ayuda y Salir del dispositivo](../img/roles/patrullero/03-sin-turno-abierto.webp)

**El sistema confirma:** en cuanto la central abre el turno, la app pasa sola a la pantalla del turno.

**Si algo sale mal**

- «No tienes un turno abierto. Pide a la central que lo registre.» — la central aún no lo abre, o lo abrió
  con otra persona. Verifica con ellos tu nombre en la dotación.

### 2.2 La ayuda de primera vez («Para empezar»)

**Qué es:** la primera vez que entras a un turno, la app te muestra tres tarjetas con lo esencial.

- **Pánico: dos toques** — «El botón rojo de abajo siempre está a mano. El primer toque lo arma y el
  segundo avisa a la central con tu posición. No hay nada que leer ni confirmar.»
- **Ronda y procedimiento** — «Abre la ronda al salir a la calle. Con la ronda abierta puedes registrar un
  procedimiento: eliges el tipo, cumples los pasos y lo cierras con el relato.»
- **Sin señal, sigue** — «Lo que registras queda guardado en el teléfono y se envía solo cuando vuelve la
  cobertura. La cabecera te dice cuántas acciones esperan.»

![Tarjetas «Para empezar»: Pánico, Ronda y procedimiento, Sin señal](../img/roles/patrullero/04-para-empezar.webp)

Puedes volver a verlas cuando quieras con el botón **Ayuda**, que además muestra el número de la central y
la **versión de la app** (es lo primero que te preguntará quien te dé soporte). La ayuda se cierra con
**Cerrar**. Arriba de las tarjetas, la ayuda explica la pantalla en la que estás: qué hacer mientras esperas el turno, o qué es cada parte de la pantalla del turno.

### 2.3 Checklist de salida

**Qué es:** antes de salir, la dotación marca el equipamiento del móvil. **No impide salir**, pero si falta
la radio o el chaleco, el supervisor recibe un aviso.

**Pasos**

1. Baja a **Checklist de salida**. En **Equipamiento del móvil** marca lo que llevas:
   **Radio (crítico)**, **Chaleco (crítico)**, **Luces y sirena**, **Combustible sobre el mínimo**,
   **Botiquín**, **Extintor**, **Odómetro revisado**.
2. Toca **Registrar checklist**.

![Checklist de salida con todos los ítems marcados y el botón Registrar checklist](../img/roles/patrullero/05-checklist-marcado.webp)

**El sistema confirma:** «Checklist de salida registrada.» y, en la sección, «Registrada a las hh:mm.» con
«Está todo.» (o «Falta: …»). Si te equivocaste, toca **Corregir checklist**.

![Checklist registrada: «Registrada a las hh:mm. Está todo.», GPS reportando y «Todo enviado»](../img/roles/patrullero/06-checklist-registrado.webp)

**Si algo sale mal**

- «Falta radio y chaleco: al registrar se avisará al supervisor.» — marcaste sin uno de los ítems críticos.
  Puedes registrar igual; el turno mostrará «Falta un ítem CRÍTICO (radio o chaleco): se avisó a
  supervisión.» Consigue el equipo o espera instrucciones del supervisor.

**Mira también, en la misma zona:**

- «GPS reportando — Reportando tu posición a la central.» Si dice «GPS sin reportar» o «Falta el permiso
  de ubicación: la central no te ve.», revisa el permiso de ubicación (sección 1.1).
- «Todo enviado — No queda nada en cola.»: no hay nada esperando señal.

### 2.4 Disponible o fuera de servicio

**Qué es:** le dice a la central si te puede despachar. Úsalo, por ejemplo, para almorzar o cargar
combustible.

**Pasos**

1. En **Patrulla y dotación** toca **Disponible** o **Fuera de servicio**.

**El sistema confirma:** el botón elegido queda marcado (verde en **Disponible**), el estado aparece arriba a
la derecha de la sección y cambia en la sala de la central al instante.

**Si algo sale mal**

- «Estás atendiendo un incidente: la central te ve en camino. Para salir de servicio, pide a la central que
  lo reasigne.» — con un incidente encima no puedes salir de servicio; los dos botones se ven apagados.
  Termina el incidente o pide la reasignación.
- «Tienes un incidente en curso: termínalo o pide a la central que lo reasigne.» — lo mismo, respondido por
  el servidor.
- «Tu estado cambió en la central: revisa la pantalla antes de cambiar tu disponibilidad.» — la central te
  despachó justo en ese momento. Mira la sección **Incidente asignado**.

![Disponibilidad bloqueada mientras la patrulla va «En camino»](../img/roles/patrullero/15-disponibilidad-bloqueada.webp)

### 2.5 Iniciar y cerrar la ronda

**Qué es:** la ronda marca el tiempo que pasas en la calle. **Sin ronda abierta no puedes registrar
procedimientos.**

**Pasos**

1. Al salir, en **Ronda** toca **Iniciar ronda**.
2. Al volver, toca **Cerrar ronda**.

![«Sin ronda abierta» con el botón Iniciar ronda; abajo, «Necesitas una ronda abierta para registrar.»](../img/roles/patrullero/07-sin-ronda-abierta.webp)

**El sistema confirma:** «En curso — En calle desde hh:mm» mientras la ronda está abierta; «Detenida — Sin
ronda abierta» cuando la cierras.

![Ronda en curso: «En calle desde hh:mm» y el botón Cerrar ronda](../img/roles/patrullero/08-ronda-en-curso.webp)

**Si algo sale mal**

- «Ya tienes una ronda abierta: ciérrala antes de iniciar otra.»
- «No tienes ninguna ronda abierta.» — intentaste cerrar una ronda que ya estaba cerrada.

### 2.6 Recibir un incidente y aceptarlo (acuse)

**Qué es:** cuando la central te despacha, el teléfono **suena y vibra aunque esté bloqueado**, e insiste
hasta que aceptas.

**Pasos**

1. Llega la notificación **«Incidente asignado»** (o **«Incidente · PRIORIDAD ALTA»**) con el tipo y la
   dirección, por ejemplo «Robo — Los Aromos 245». Si no aceptas, vuelve a sonar: «Sigue sin aceptar ·
   Incidente Robo». *(imagen pendiente: teléfono real — la notificación con el teléfono bloqueado, el
   sonido y la vibración solo existen en el teléfono)*
2. Abre la app. En **Incidente asignado** ves la prioridad (p. ej. «P1 ALTA»), el folio, el tipo, la
   dirección y lo que contó quien avisó.
3. Toca **Aceptar incidente**.

![Incidente asignado: P1 ALTA, folio 2026-000123, Robo en Los Aromos 245, botón Aceptar incidente](../img/roles/patrullero/09-incidente-asignado.webp)

**El sistema confirma:** el estado de la sección pasa de «Asignado» a **«Aceptado»** y el botón cambia a
**Llegué al lugar**. En la sala, la tarjeta del incidente muestra «Entregado al teléfono hh:mm»: ese es el
**acuse**, la prueba de que el aviso llegó a tu teléfono. Quien avisó ve «Una patrulla va en camino.»

> La pantalla que ves en las imágenes muestra además el botón rojo **Grabar intervención**. En producción
> ese botón **no aparece** mientras la grabación siga apagada (sección 2.11).

**Si algo sale mal**

- «Sin incidentes asignados — Cuando la central te despache algo, el teléfono sonará y vibrará aunque esté
  bloqueado.» — no tienes nada asignado; es el estado normal.
- «El incidente … cambió de patrulla mientras lo tenías abierto: vuelve a cargarlo antes de aceptar.» — la
  central se lo pasó a otro móvil. Si no tenías señal, este aviso aparece al reconectar.
- «Ese incidente no está asignado a tu patrulla.» — ya no es tuyo.
- «No se pudo acusar recibo del incidente: …» — falló el registro de la recepción. Avisa por radio que lo
  recibiste.

**Si tienes más incidentes en cola:** cuando la central te encola otro incidente mientras estás ocupado,
la sección dice «Después de este tienes N en cola.». Al resolver el actual, **el siguiente te llega solo**.
Si vas de **apoyo** en un incidente de otra patrulla, lo ves pero no lo puedes cerrar (lo cierra la
titular).

### 2.6 bis Los avisos de la central mientras trabajas

**Qué es:** la central puede avisarte cosas en vivo, arriba de la pantalla del turno, aunque no hayas
tocado nada. El teléfono vibra al llegar. Cada aviso se cierra con su propio botón.

**Los avisos ya no se cierran solos.** Antes un aviso desaparecía a los 7 segundos, a veces sin alcanzar a
leerlo. Ahora **se queda en pantalla hasta que tú lo cierras**: se va cuando haces lo siguiente (tocar
cualquier botón de la app) o cuando tocas **Cerrar** (o **Entendido**, **Leer** o **Ver**, según el aviso). Los avisos de algo que **no
quedó hecho** (por ejemplo, una acción que la central rechazó) tampoco se van solos y se leen
con prioridad. Si llegan varios, se apilan uno bajo otro, cada uno con su botón, y el PÁNICO sigue a la
vista.

![Pantalla del turno con el aviso «El móvil P-02 pidió apoyo inmediato.» y sus botones Ver y Entendido; abajo, el botón PÁNICO entero a la vista](../img/roles/patrullero/44-avisos-con-panico-siempre-visible.webp)

| Aviso | Qué significa | Qué haces |
|---|---|---|
| «La central reasignó el … a otra patrulla.» / «La central canceló el …» / «La central devolvió el … a la cola.» | Te quitaron un incidente que tenías | **Entendido**. La pantalla se actualiza sola; no hay nada más que hacer con ese incidente |
| «El móvil P-02 pidió apoyo inmediato.» | **Pánico de apoyo**: otra patrulla pidió ayuda | Toca **Ver** para abrir el detalle; espera la instrucción de la central |
| «La central anotó 1 novedad nueva. Si te toca, te la dirán por radio.» | La central dejó una nota de traspaso | **Leer** para ver «Nota de la central, hh:mm»; **Cerrar** cuando la leíste |

![Aviso sobre el botón PÁNICO: «La central anotó 1 novedad nueva. Si te toca, te la dirán por radio.» con su insignia «1» y el botón Leer](../img/roles/patrullero/37-aviso-nota-de-la-central.webp)

![Aviso «El móvil P-04 pidió apoyo inmediato.» con los botones Ver y Entendido, sobre el botón PÁNICO](../img/roles/patrullero/39-aviso-panico-de-apoyo.webp)

**El detalle del pánico de apoyo.** Al tocar **Ver** aparece el folio y «pedido a las hh:mm», la dirección
(o «Con coordenadas, sin dirección» / «Sin ubicación conocida: la central te la dirá por radio.») y la
advertencia **«La central decide si vas: espera su instrucción.»** Si el pedido trae punto en el mapa, hay
un botón **Cómo llegar**. Si la central todavía no te asignó ese apoyo, el aviso dice «… pidió apoyo, pero
la central todavía no te lo asigna. Espera su instrucción o llámala.» **No salgas por tu cuenta:** el
aviso informa, no te despacha.

![El detalle del pánico de apoyo: «El móvil P-04 pidió apoyo, pero la central todavía no te lo asigna», el folio y la hora del pedido, «Con coordenadas, sin dirección», «La central decide si vas: espera su instrucción.» y los botones «Cómo llegar» y «Entendido»](../img/roles/patrullero/40-detalle-del-panico-de-apoyo.webp)

**La nota de la central.** Es texto; nunca trae datos del reportante. Es el mismo mensaje que los
operadores se dejan entre turnos, y te llega para que sepas lo que cambió en la calle.

![El detalle «Nota de la central, hh:mm» con el texto de la novedad y el botón Cerrar](../img/roles/patrullero/38-detalle-nota-de-la-central.webp)

**Si se cae el aviso instantáneo:** «Sin conexión en vivo con la central: la app revisa si hay algo nuevo
cada 30 segundos.» Los avisos llegan igual, con hasta 30 segundos de retraso. **No necesitas tocar
«Actualizar»**: la app no tiene ese botón porque se actualiza sola.

### 2.7 Cómo llegar

**Qué es:** abre la navegación del teléfono hacia el punto del incidente. Debajo del botón de acción ves la
distancia y el tiempo estimado, por ejemplo **«A 1,9 km · ~4 min»**, y un **croquis del destino**: una
flecha que apunta hacia el lugar, la distancia y el nombre del sitio. **La distancia se actualiza en vivo**
mientras te mueves, sin tocar nada, y el croquis no usa mapa ni datos: sirve igual en un túnel o sin señal.

![Incidente asignado con el tiempo estimado («A 1,9 km · ~4 min») y, debajo, el croquis del destino: una flecha que apunta hacia el lugar (al noroeste) y la distancia en metros](../img/roles/patrullero/35-croquis-y-distancia.webp)

**Pasos**

1. Toca **Cómo llegar**. Se abre la app de mapas del teléfono con la ruta cargada. La etiqueta del destino
   es genérica: no repite el folio ni el tipo de incidente. *(imagen pendiente: teléfono real — la app de
   mapas externa solo se abre en el teléfono)*

**Si algo sale mal**

- «El incidente no tiene un punto en el mapa: pide la dirección a la central.» — en ese caso el botón no
  aparece.
- «Todavía no hay una posición de tu móvil: la ruta aparece cuando el GPS reporte.»
- «No se pudo calcular la ruta ahora. Usa «Cómo llegar».» — la distancia no se pudo calcular, pero el
  botón sigue funcionando.
- «Según tu posición de hace N min.» — la distancia se calculó con una posición antigua.
- En el croquis: **«Esperando tu posición — Activa el GPS para ver el rumbo.»** (el teléfono aún no tiene
  GPS), **«Sin ubicación en el mapa — Guíate por la dirección.»** (el incidente no tiene punto) y **«Ya
  estás en el lugar»** cuando estás a menos de 30 m: ahí toca **Llegué al lugar**.

![El croquis con «Ya estás en el lugar»: la patrulla está a menos de 30 metros del destino y el siguiente paso es «Llegué al lugar»](../img/roles/patrullero/36-ya-estas-en-el-lugar.webp)

### 2.8 Llegué al lugar

**Qué es:** avisa a la central, y a quien avisó, que la patrulla está en el lugar.

**Pasos**

1. Toca **Llegué al lugar**.

![Incidente «Aceptado» con el botón Llegué al lugar](../img/roles/patrullero/10-incidente-aceptado.webp)

**El sistema confirma:** el estado pasa a **«En sitio»** y aparece **Cómo terminó**. El vecino ve «Una
patrulla está en el lugar.»

**Si algo sale mal**

- «Pendiente de enviar: la central todavía no lo sabe. Se envía solo cuando vuelva la señal.» — no había
  señal; quedó en la cola del teléfono (sección 3.1).
- «Ese incidente no lo está atendiendo tu patrulla.» — te lo reasignaron.

### 2.9 Resolver el incidente: desenlace, respuesta rápida, nota y foto

**Qué es:** cierras el incidente diciendo cómo terminó, qué pasó y, si hace falta, con una foto de respaldo.
Solo la patrulla **titular** puede cerrarlo.

**Pasos**

1. En **Cómo terminó** elige el desenlace: **Resuelto en el lugar**, **No se constató**, **Falso aviso**,
   **Derivado a otra unidad** o **No se pudo ubicar**.

   ![«Cómo terminó» con los desenlaces](../img/roles/patrullero/11-como-termino.webp)

2. Si te sirve, toca una **respuesta rápida** (por ejemplo «Se orienta al vecino y se retira el móvil.»):
   un toque reemplaza el texto de **Qué pasó**. Si te equivocaste, toca **Deshacer**.
3. Escribe (o completa) **Qué pasó**. El campo sugiere «Sin novedad / se retiró la persona / se derivó a
   Carabineros…».
4. Opcional: toca **Adjuntar foto**. Cuando está lista, el botón dice **«Foto adjunta · cambiar»**.
5. Toca **Resolver**.

![Qué pasó con el texto escrito, «Foto adjunta · cambiar» y el botón Resolver](../img/roles/patrullero/12-que-paso-y-foto.webp)

**El sistema confirma:** el incidente queda resuelto y la sección vuelve a «Sin incidentes asignados». Si
tenías otro en cola, te llega solo. El vecino ve «Atendido y cerrado.» y en **Lo de hoy** sube el
contador.

![Después de resolver: «Sin incidentes asignados» y «Lo de hoy (1)»](../img/roles/patrullero/13-sin-incidentes-tras-resolver.webp)

**Si algo sale mal**

- «Ese desenlace no está en el catálogo: elige uno de la lista.»
- «Ese incidente ya está cerrado.» — otro lo cerró antes (por ejemplo, la central).
- «La central no aceptó el cierre de <folio>. Revisa cómo terminó y vuelve a resolver.» — lo cerraste sin
  señal y, al llegar, el servidor lo rechazó. Revisa y vuelve a tocar **Resolver**.
- «Tu patrulla está de apoyo en ese incidente: sólo la titular lo puede mover o cerrar.»
- Foto rechazada, antes de cerrar: «Solo se aceptan fotos JPG, PNG o WEBP.», «La foto pesa demasiado:
  sácala en menor calidad.», «La foto tiene una resolución demasiado alta: sácala de nuevo con menos
  calidad.» o «El archivo no es una imagen.» — saca otra foto.

> **Ojo con el dictado del teclado.** Si usas el micrófono del teclado del teléfono para escribir «Qué
> pasó», recuerda: «El dictado del teclado lo procesa el fabricante del teléfono: no dictes nombres ni
> datos de otras personas.»

### 2.10 Pánico

**Qué es:** pide apoyo inmediato a la central con la posición del móvil, en **dos toques**. No hay nada que
leer ni confirmar.

**Pasos**

1. Toca **PÁNICO** (el botón rojo de abajo). Queda **armado**: dice «¿SEGURO? TOCA DE NUEVO» y la app
   anuncia «Pánico armado. Toca de nuevo para enviar la alerta.»
2. Toca **de nuevo** antes de que se desarme.

![El botón PÁNICO al pie de la pantalla](../img/roles/patrullero/16-boton-panico.webp)

*(imagen pendiente: el estado «¿SEGURO? TOCA DE NUEVO» no quedó en ninguna captura; y la vibración del
teléfono solo existe en el teléfono real)*

**El sistema confirma:** se crea un incidente de prioridad alta **«Pánico de patrulla»** («PÁNICO de la
patrulla P-04: el móvil pidió apoyo inmediato.») asignado a tu propio móvil. En la sala aparece la franja
roja «⚠ PÁNICO» y se avisa a los supervisores.

![La sala de la central con la franja roja PÁNICO arriba](../img/roles/patrullero/17-panico-en-la-sala.webp)

En tu teléfono, el pánico aparece como un incidente más. Cuando la situación pasó, ciérralo igual que
cualquier incidente (sección 2.9).

![El pánico ya en el lugar: «Cómo terminó» con los desenlaces, «Qué pasó» y Resolver](../img/roles/patrullero/18-panico-como-incidente.webp)

**Si algo sale mal**

- «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo. Pide apoyo por radio
  ahora mismo.» — sin señal. **Usa la radio de inmediato**; la app seguirá reintentando sola. Si la
  Municipalidad configuró el número de la central, la app además muestra «Tu aviso quedó guardado y saldrá
  cuando vuelva la señal. Mientras tanto, pide apoyo:» con dos botones grandes: **Llamar a la central** y
  **Enviar SMS a la central** (el mensaje sale armado: «PÁNICO», tu móvil y tu posición). Una llamada o un
  SMS sí salen donde los datos no.

![Pánico sin señal: «Tu aviso quedó guardado y saldrá cuando vuelva la señal. Mientras tanto, pide apoyo:» con los botones «Llamar a la central» y «Enviar SMS a la central»](../img/roles/patrullero/41-panico-sin-red.webp)
- **Los reintentos no duplican el pánico.** Cada pánico lleva una marca propia: aunque la app lo reenvíe
  diez veces mientras recupera señal, o toques por segunda vez desesperado, la central ve **un solo**
  pánico, no varios.
- Si el GPS no tiene posición, el pánico **no espera más de 3 segundos**: sale igual, y la central ve «SIN
  POSICIÓN CONOCIDA: ubícala por radio.» Da tu ubicación por radio.

### 2.11 Procedimiento en terreno

**Qué es:** documenta una actuación en la calle que **no** nació de un incidente despachado (un control
preventivo, una fiscalización, un apoyo): tipo, pasos del protocolo, fotos, derivación y relato.

**Pasos**

1. Con la **ronda abierta**, en **Procedimiento → Qué estás haciendo** elige el tipo (por ejemplo
   «Control preventivo», «Consumo de alcohol en vía pública», «Apoyo a persona en situación de calle») y
   toca **Registrar procedimiento**. Queda con su folio (p. ej. «P2026-000037»).
2. En **Pasos del protocolo** marca cada paso a medida que lo cumples; los opcionales dicen «(opcional)».
   La barra de avance cuenta los cumplidos (p. ej. «0/3» → «3/3»).

   ![Procedimiento «Consumo de alcohol en vía pública» con sus 3 pasos por marcar](../img/roles/patrullero/19-procedimiento-pasos.webp)

   ![Los tres pasos marcados como «Cumplido» (3/3)](../img/roles/patrullero/20-procedimiento-pasos-cumplidos.webp)

3. **Fotos.** Toca **Adjuntar foto**. Antes de enviarla verás «Esta foto todavía no se envía: puedes
   describirla o quitarla.»: escribe, si quieres, **Descripción de la foto (opcional)** y toca **Enviar
   foto** (o **Quitar foto**). Después el botón dice «N fotos · agregar otra».

   ![Foto por enviar con su descripción, Enviar foto y Quitar foto](../img/roles/patrullero/21-foto-por-enviar.webp)

   ![«1 foto · agregar otra» con la miniatura y su descripción](../img/roles/patrullero/22-foto-enviada.webp)

4. **Patente leída de la foto** (solo si la Municipalidad encendió esa función; hoy nace apagada). Si la
   foto muestra una patente, la app sugiere **«Patente leída de la foto (revísala)»** (con «· confianza
   baja» si dudó). **Revísala siempre**: corrígela si hace falta y toca **Usar esta patente** o **Guardar
   corrección**. La sugerencia nunca se guarda sola; la confirmas tú. Confirma: «Patente confirmada:
   BBBB00». *(esta pantalla no quedó en las capturas; en el panel se ve el resultado, imagen 26)*
5. **Derivación.** Si corresponde, abre **Derivar a otra unidad**, elige **A quién** (Carabineros,
   Bomberos, SAMU, DIDECO, Tránsito municipal, Obras municipales u Otra unidad), escribe el **Motivo de
   la derivación** y toca **Derivar**. Queda anotado «Derivado a: Carabineros».
6. **Relato.** Escribe el **Relato del procedimiento** y toca **Cerrar procedimiento**.

![«Derivado a: Carabineros», Cursar una infracción y el Relato del procedimiento](../img/roles/patrullero/23-derivar-y-relato.webp)

**Infracción (solo con Carabineros en el turno).** En los tipos de procedimiento que lo permiten y **solo
si tu turno es de patrullaje mixto**, puedes cursar una infracción. Es un documento oficial.

1. Abre **Cursar una infracción**.
2. Escribe **Norma infringida (obligatoria)**, **Detalle** y **N.º de parte**.
3. Toca **Cursar infracción**. La app pregunta **«¿Cursar la infracción?»** y te recuerda que «es un
   documento oficial y no se puede deshacer desde la app». Toca **Confirmar** (o **Cancelar**).

![Diálogo «¿Cursar la infracción?» con Confirmar y Cancelar](../img/roles/patrullero/24-infraccion-confirmar.webp)

**El sistema confirma:** «1 infracción cursada en este procedimiento.»

![«1 infracción cursada en este procedimiento.»](../img/roles/patrullero/25-infraccion-cursada.webp)

Al cerrar, el procedimiento queda con su folio y la central lo ve en el panel con sus secciones: quién y
cuándo, relato, protocolo seguido, derivaciones, infracciones cursadas y fotos (con la patente confirmada
y quién la confirmó).

![El procedimiento en el panel: protocolo seguido, derivación a Tránsito municipal y la patente confirmada por Pedro Morales](../img/roles/patrullero/26-procedimiento-en-el-panel.webp)

**Si algo sale mal**

- «Necesitas una ronda abierta para registrar.» / «Inicia una ronda antes de registrar un procedimiento.»
  — toca **Iniciar ronda** primero.
- «Faltan pasos obligatorios: <pasos>.» — marca los pasos que faltan.
- «Hay una foto sin enviar: envíala o quítala antes de cerrar el procedimiento.»
- «El procedimiento <folio> ya está cerrado.»
- «La ronda ya está cerrada: abre una nueva antes de registrar el procedimiento.»
- «Ese procedimiento no es de tu turno.»
- «Este procedimiento puede terminar en infracción, pero solo se puede cursar con Carabineros en el turno.
  El tuyo es de una patrulla municipal sola.» / «No se puede cursar una infracción sin Carabineros en el
  turno: la patrulla municipal sola no tiene esa facultad.» — no cursas infracciones sin Carabineros.
- «El procedimiento «…» no termina en infracción.» — ese tipo no admite infracción.
- «Falta la norma infringida.»
- Patente: «Revisa la patente: cuatro letras y dos números, o dos letras y cuatro números.» / «La patente
  no tiene un formato chileno (BBBB00 o BB0000).» / «No se pudo guardar. Revisa la señal y vuelve a
  intentarlo.»

### 2.12 Grabar la intervención y dictar

> **En producción esta función está APAGADA** y seguirá así **hasta que Asesoría Jurídica (y las demás
> instancias que correspondan) la aprueben**. Mientras esté apagada, en tu teléfono **no aparecen** el
> botón **Grabar intervención** ni los botones **Dictar**. La Municipalidad la enciende o la apaga desde
> el servidor, sin cambiar la app. Lo que sigue describe cómo funciona **cuando se encienda**; las
> capturas vienen del ambiente de prueba.

**Qué es:** con la función encendida, la patrulla puede grabar el audio de la intervención (máximo 30
minutos) y dictar la nota de cierre, el motivo de una derivación o el relato de un procedimiento.

**Pasos para grabar**

1. En el incidente, toca **Grabar intervención**.
2. Mientras graba, abajo aparece un aviso fijo con reloj: **«Grabando · esta intervención queda
   registrada»** y el tiempo (p. ej. 00:07). Nadie graba sin que se note. El teléfono emite un bip al
   empezar y al terminar. *(imagen pendiente: teléfono real — el bip solo existe en el teléfono)*
3. Toca **Detener** para terminar.

![El botón rojo Grabar intervención en el incidente](../img/roles/patrullero/27-grabar-intervencion.webp)

![Aviso «Grabando · esta intervención queda registrada» con el reloj y el botón Detener](../img/roles/patrullero/28-grabando-aviso-tapado.webp)

> **Defecto conocido: el aviso «Grabando» queda tapado en pantallas angostas.** Como se ve en la imagen,
> el botón **Detener** se monta encima del texto «Grabando · esta intervención queda registrada». La
> grabación funciona igual; el reloj sí se lee.

**El sistema confirma:** al detener, «Grabación detenida: 1 tramo guardado. Enviándolo a la central…» y, en
cuanto el tramo sube, «Grabación enviada a la central: 1 tramo.». Si no hay señal: «Grabación guardada en
el teléfono: 1 tramo sin enviar. Se enviará solo cuando haya señal.»

![Aviso de la grabación al detenerla, con el tramo guardado](../img/roles/patrullero/29-tramos-guardados.webp)

> Para saber si queda algo por enviar, mira la cabecera («AL DÍA» = nada pendiente).

**Pasos para dictar**

1. Junto a un campo de texto (**Qué pasó**, **Motivo de la derivación**, **Relato del procedimiento**) toca
   **Dictar** y habla.
2. Toca **Detener** para terminar.

![El botón Dictar sobre el campo «Qué pasó»](../img/roles/patrullero/30-dictar.webp)

**El sistema confirma:** «Texto dictado: revísalo antes de guardar». Léelo y corrígelo antes de resolver o
cerrar. Sin señal: «Dictado en cola: el texto llega cuando haya señal. Mientras tanto puedes escribir a
mano.»

![Aviso «Dictado en cola: el texto llega cuando haya señal», bajo «Qué pasó»](../img/roles/patrullero/31-texto-dictado.webp)

**Si algo sale mal**

- «La grabación de audio no está habilitada.» — la función está apagada en el servidor (lo normal hoy).
- «Para grabar tienes que permitir el micrófono. Ábrelo en Ajustes.» — toca **Abrir Ajustes** y permite el
  micrófono.
- «Quedan 5 minutos de grabación» y luego «Se alcanzó el máximo de 30 minutos. La grabación se detuvo.»
- «El micrófono está apagado en el teléfono: no se está grabando» — quita el silencio del micrófono.
- «No queda espacio en el teléfono: la grabación se detuvo. Lo ya grabado está a salvo.»
- «Este teléfono no puede grabar en el formato que usa el sistema (necesita Android 10 o más nuevo).»
- «Sin voz detectada» — el dictado no captó nada; vuelve a intentarlo o escribe a mano.
- «El audio llegó distinto de como salió del teléfono: la huella no coincide. Vuelve a enviarlo.»

### 2.13 Lo de hoy

**Qué es:** el resumen de tu turno: incidentes, procedimientos y rondas cerrados hoy.

**Pasos**

1. Baja hasta **Lo de hoy (N)** y tócalo para desplegarlo.

![«Lo de hoy (2)» desplegado: el incidente 2026-000123 Robo y la ronda recién cerrada](../img/roles/patrullero/14-lo-de-hoy.webp)

Si todavía no cerraste nada: «Todavía no hay nada cerrado en este turno.»

### 2.14 Cerrar el turno con odómetro y foto

**Qué es:** terminas la jornada sellando el kilometraje del móvil con el odómetro y una foto del tablero.

**Pasos**

1. Toca **Cerrar turno**.
2. Escribe el **Odómetro del tablero (km)** (por ejemplo 124452).
3. Toca **Foto del tablero** y saca la foto; el botón pasa a **«Foto del tablero lista · cambiar»**.
4. Toca **Confirmar cierre** (o **Cancelar** si te arrepientes).

![Cerrar el turno: Odómetro del tablero 124452, Foto del tablero y Confirmar cierre](../img/roles/patrullero/32-cerrar-turno-odometro.webp)

![«Foto del tablero lista · cambiar» antes de confirmar](../img/roles/patrullero/33-foto-del-tablero-lista.webp)

**El sistema confirma:** «Turno cerrado. Se cerró la sesión de este teléfono.» La app vuelve a «Ingresa a
tu turno» y **borra del teléfono los datos del turno**.

![«Turno cerrado. Se cerró la sesión de este teléfono.» sobre la pantalla de ingreso](../img/roles/patrullero/34-turno-cerrado.webp)

**Si algo sale mal**

- «Sin señal no se puede cerrar el turno. Guarda la foto del odómetro; cuando vuelva la señal, cierra desde
  aquí. Si no vuelve, avisa a la central por radio o teléfono.»
- «El turno #N tiene un incidente sin resolver: pide a la central que lo reasigne antes de cerrar.»
- «Falta el odómetro final del vehículo "P-01" (Automóvil): es obligatorio en vehículos motorizados.»
- «El odómetro final (X) del vehículo "P-01" no puede ser menor al inicial (Y).» — revisa el número; el
  inicial lo registró la central al abrir el turno.

### 2.15 Salir del dispositivo (y qué se borra del teléfono)

**Qué es:** si el teléfono es compartido o terminas sin cerrar el turno (por ejemplo, entrega a otra
dotación), **Salir del dispositivo** borra del teléfono tu sesión y todos los datos del turno, en un orden
fijo, como exige la Ley 21.719.

**Pasos**

1. Toca **Salir del dispositivo** (al final de la pantalla del turno). En «¿Salir de este teléfono?» toca
   **Salir** (o **Salir y borrar lo pendiente** si quedaba algo sin enviar).

**El sistema confirma:** vuelves a «Ingresa a tu turno». Se borran del teléfono: tu sesión, el turno, lo
que estaba en pantalla, el tema elegido (Automático / Claro / Oscuro) y la clave del audio. Si quedaban
acciones sin enviar, te lo dice: **«Quedó 1 acción sin enviar y se perdió»** o **«Quedaron N acciones sin
enviar y se perdieron»**. Si había audio sin subir: «Quedan N tramos sin enviar. Se envían solos la
próxima vez que entres tú, dentro de 24 horas. Después se borran.»

> **Antes de salir, mira la cabecera.** Si no dice «AL DÍA», hay acciones esperando señal y **se pierden**
> al salir. Busca señal y espera «Todo enviado». Salir **no cierra el turno**: el turno lo cierras con
> **Cerrar turno** o lo cierra la central.

### 2.16 Llamar a la central

**Qué es:** un botón que marca directo el teléfono de la central.

**Pasos**

1. Toca **Llamar a la central** (en la parte de arriba de la pantalla del turno, o dentro de **Ayuda**). El
   teléfono abre el marcador con el número de la central. *(imagen pendiente: teléfono real — en las
   capturas el número no estaba configurado y el botón no aparece)*

**Si algo sale mal**

- Si en **Ayuda** dice «Central: sin número configurado. Usa la radio.», la Municipalidad todavía no cargó
  el número: el botón no aparece y el contacto es **por radio**.

## 3. Lo que el sistema hace solo y te afecta

### 3.1 La cola sin conexión

Lo que registras sin cobertura (aceptar, llegar, resolver, checklist, procedimientos, fotos) **queda
guardado en el teléfono y se envía solo, en orden, cuando vuelve la señal**. Sigues trabajando normal.

- La cabecera cambia de «EN LÍNEA» a «Sin señal» (o «La central no responde») y cuenta las acciones
  pendientes: «1 acción esperando señal» / «N acciones esperando señal» — «Se envían solas cuando vuelva
  la señal.»
- Al registrar sin señal: «Sin señal: queda guardado y se envía solo cuando vuelva.» o «Queda guardado: se
  envía solo, detrás de lo que ya estaba esperando.»
- Al reconectar: «Se enviaron N acciones que estaban esperando señal.» y luego «Todo enviado — No queda
  nada en cola.»
- Mientras no hay señal, lo que ves es lo último que se pudo leer: «Sin señal: se muestra lo último que se
  pudo leer.»

**Si abres la app sin señal (o Android la cerró en una zona sin cobertura).** Tu turno **no se pierde**.
La app guarda en el teléfono una copia mínima de tu turno: el móvil (por ejemplo P-04), su estado y el
checklist, y el teléfono de la central. **No guarda** quiénes van, el incidente (dirección, descripción ni
datos de quien avisó), fotos ni audio. Esa copia dura **16 horas** y se borra al salir del dispositivo.
Al abrir la app sin señal ves tu turno, la cabecera dice **Sin señal** y el **PÁNICO** está a mano. Cuando
vuelve la señal, la app revisa el turno de verdad: si la central lo cerró mientras tanto, lo verás.

![La app abierta sin señal: cabecera «Sin señal», el aviso «Sin señal: se muestra lo último que se pudo leer.» con Cerrar y el botón PÁNICO](../img/roles/patrullero/45-arranque-sin-senal-con-turno.webp)

Si **tampoco hay copia** (por ejemplo, entraste hace más de 16 horas) y no se puede consultar, la pantalla
dice **«Sin señal: no se pudo consultar tu turno»**, con el texto «Tu sesión está bien. Si estás en turno y
necesitas ayuda, toca PÁNICO: sale apenas vuelva la señal. Si es urgente, llama a la central.» **No dice
«Esperando que la central abra tu turno»**, porque sin señal la app no sabe si ya te lo abrieron.

![«Sin señal: no se pudo consultar tu turno» con el botón PÁNICO a la vista](../img/roles/patrullero/47-sin-senal-turno-no-consultado.webp)

**El pánico sin señal.** Se puede pedir igual: queda **en cola** (la cabecera muestra «1 En cola») y sale
solo apenas vuelva la señal. Pero eso puede tardar: **pide apoyo por radio o llama a la central de
inmediato** con los botones **Llamar a la central** y **Enviar SMS a la central**. Si el turno no estaba
abierto, la central rechaza ese pánico y la cola te muestra su mensaje.

![Pánico guardado sin señal: «Sin señal: queda guardado y se envía solo cuando vuelva.», «Tu aviso quedó guardado y saldrá cuando vuelva la señal. Mientras tanto, pide apoyo:», Llamar a la central, Enviar SMS a la central y el PÁNICO](../img/roles/patrullero/46-panico-en-cola-sin-senal.webp)

**Lo que no puede esperar**

- «Sin señal: busca cobertura, el dato no puede esperar.» — hay datos que deben ser inmediatos y no se
  encolan.
- **Cerrar el turno** no se puede sin señal.
- El **pánico** sí queda guardado y reintenta, pero **pide apoyo por radio** de inmediato.

**Si algo sale mal**

- «No se pudo guardar en el teléfono: repite la acción cuando tengas señal.»
- «La central rechazó una acción guardada sin señal. Revisa el incidente.» — mientras no tenías señal algo
  cambió (por ejemplo, te reasignaron el incidente).

### 3.2 Otras cosas que pasan solas

- **Reporte de posición.** Mientras dure el turno, el GPS reporta tu posición a la central (cada 25 metros
  de movimiento), también con la pantalla apagada si diste «Permitir todo el tiempo».
- **El siguiente incidente de tu cola** te llega solo al resolver el actual.
- **Si la central te reasigna** un incidente que tienes abierto, la app te avisa (sección 2.6).
- **Aviso al supervisor** si registras el checklist sin radio o sin chaleco.
- **Canal en vivo.** Si la app no logra el aviso instantáneo, lo dice: «La central no te puede avisar al
  instante: la app revisa si hay algo nuevo cada 30 segundos.»
- **Actualizaciones de la app.** Si hay una versión nueva y estás **en turno**, la app solo informa: «Hay
  una versión nueva de la app (X). Se instala al terminar el turno.» Fuera de turno (al ingresar o sin
  turno abierto) aparece **«Actualización disponible: X»** con **Actualizar ahora**; la app se cierra
  sola al instalar y la abres de nuevo desde su ícono («La app se actualizó a la versión X.»). Si la
  actualización es **obligatoria**, el aviso dice «Obligatoria: la central dejará de aceptar la versión que
  tienes.» y es la central quien lo exige. En un teléfono personal Android te pregunta «¿Quieres actualizar
  esta app?» y debes aceptar.

  ![Aviso «Actualización disponible: 1.1.1» en la pantalla de ingreso, con las notas de la versión, «Al actualizar, la app se cierra sola» y el botón «Actualizar ahora»](../img/roles/patrullero/43-actualizacion-disponible.webp)
- **Revocación.** Si un supervisor corta el acceso de tu teléfono (teléfono perdido, por ejemplo), la app
  se cierra con «Tu sesión se cerró: la central revocó el acceso de este teléfono.»
- **Fotos sin datos ocultos.** Toda foto que envías se vuelve a guardar **sin los datos internos del
  teléfono** (ubicación GPS, modelo, hora) antes de archivarse. Las fotos de incidentes y procedimientos se
  conservan 180 días; la del odómetro, 365.

## 4. Privacidad y buenas prácticas (Ley 21.719)

- **Qué ves y qué no.** Ves lo necesario para atender: tipo, dirección, prioridad y lo que contó quien
  avisó. El vecino, en cambio, **nunca** ve dónde está tu patrulla, la patente, el código del móvil ni los
  nombres de la dotación.
- **Todo queda registrado.** Tus acciones (aceptar, llegar, resolver, procedimientos, infracciones,
  confirmar una patente, grabar) quedan con tu nombre y la hora, y la central y los supervisores las
  pueden revisar. Escribe relatos objetivos: qué viste y qué hiciste.
- **Datos de terceros.** No escribas en los textos libres más datos personales de los que la actuación
  requiere. No dictes nombres ni RUT con el micrófono del teclado: ese dictado lo procesa el fabricante del
  teléfono.
- **Fotos.** Saca solo las fotos que respaldan la actuación. Evita encuadrar rostros o personas que no
  tienen que ver.
- **Grabación.** Cuando esté habilitada, el aviso «Grabando» es visible a propósito: nadie graba sin que se
  sepa. El audio se guarda cifrado en el teléfono y, al salir, se destruye la clave.
- **Teléfono compartido.** Al terminar, **cierra el turno** o usa **Salir del dispositivo**. Así no quedan
  en el teléfono datos del turno para la dotación siguiente. Nunca anotes tu contraseña en el teléfono.
- **Teléfono perdido o robado.** Avisa de inmediato a la central o a tu supervisor para que corten el
  acceso de ese teléfono y cambien tu contraseña.

## 5. Preguntas frecuentes

**Entré y me dice «Esperando que la central abra tu turno». ¿Se echó a perder la app?**
No. La central todavía no abre tu turno (o lo abrió con otra persona). Pídeles que lo registren: la
pantalla cambia sola en menos de un minuto.

**Puse bien la contraseña y me dice «Las credenciales no coinciden.»**
El mismo mensaje sale si tu cuenta no tiene el rol de patrullero. Pide a tu supervisor que lo revise.

**Quiero salir a almorzar y no me deja marcar «Fuera de servicio».**
Tienes un incidente en curso. Resuélvelo o pide a la central que lo reasigne.

**No me deja registrar un procedimiento.**
Necesitas una ronda abierta: toca **Iniciar ronda** primero.

**Estoy sin señal. ¿Pierdo lo que registro?**
No. Queda guardado y se envía solo cuando vuelve la señal; la cabecera te dice cuántas acciones esperan.
Lo único que **sí** se pierde es lo pendiente si tocas **Salir del dispositivo** antes de que se envíe.

**Toqué PÁNICO una vez y no pasó nada.**
El primer toque solo lo **arma** («¿SEGURO? TOCA DE NUEVO»). Toca de nuevo para enviar. Si no hay señal,
el aviso queda guardado y reintenta, pero usa la radio en ese mismo momento.

**No me aparece el botón «Grabar intervención» ni «Dictar».**
Es lo esperado: en producción la grabación está apagada hasta la aprobación legal.

**Grabé y no sé si se subió.** Lee el aviso: «Grabación enviada a la central: 1 tramo.» = ya está en la
central; «Grabación guardada en el teléfono: 1 tramo sin enviar…» = se enviará solo cuando haya señal.
También puedes mirar la cabecera: si dice «AL DÍA», no queda nada pendiente.

**No puedo cerrar el turno.**
Revisa: ¿tienes señal? ¿queda un incidente sin resolver? ¿escribiste el odómetro y no es menor al inicial?
Cada caso tiene su mensaje (sección 2.14). Sin señal, guarda la foto del odómetro y avisa a la central.

**La central no me ve en el mapa cuando apago la pantalla.**
Falta el permiso de ubicación «Permitir todo el tiempo». Toca **Activar reporte con pantalla apagada** y
elígelo en **Permisos → Ubicación**.

**No me sonó el teléfono cuando me despacharon.**
Revisa que las notificaciones estén permitidas (botón **Activar avisos de incidentes**) y que el teléfono
no esté en modo «No molestar».

## 6. Referencias

- **Video del curso:** `curso-patrullero.mp4` (se distribuye aparte). Capítulos:
  - 00:00 — Las superficies del sistema
  - 00:32 — Capítulo 03 · Apertura del turno y salida a la calle
  - 02:09 — Capítulo 07 · En la calle: aceptar, llegar y resolver
  - 03:49 — Capítulo 10 · Pánico de una patrulla
  - 04:54 — Capítulo 13 · Procedimiento en terreno
  - 06:13 — Capítulo 14 · Grabar la intervención y dictar
  - 07:21 — Capítulo 17a · Cierre del turno desde la app
- **Manual que reemplaza:** [`patrulleros-app-terreno.md`](../patrulleros-app-terreno.md).
- **Sobre las imágenes:** se grabaron con la app en un navegador dentro de un marco de teléfono, con un
  puente de teléfono simulado. Los momentos que solo existen en un teléfono real (la notificación con el
  teléfono bloqueado, la notificación «Turno activo», la navegación externa, la vibración y el bip de
  grabación) están descritos en el texto y marcados «(imagen pendiente: teléfono real)».
