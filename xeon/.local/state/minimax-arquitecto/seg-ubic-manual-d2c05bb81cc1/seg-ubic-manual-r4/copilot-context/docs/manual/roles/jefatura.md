# Manual de jefatura — Seguridad Pública de Graneros

> **Para quién es:** la jefa o el jefe de Seguridad Pública. En los ejemplos aparece **Verónica
> Paredes**, un personaje ficticio: todas las personas, RUT, folios y patentes de las capturas son
> inventados.
>
> **Qué vas a lograr:** medir cómo funciona el servicio con los datos del propio sistema (reportes,
> tendencias, tablero de gestión, satisfacción de los vecinos), mantener las plantillas de cierre y
> la flota al día, y responder cuando te piden por oficio una foto original o una copia de audio.
> **No despachas:** la sala de operaciones la ves en modo lectura.

## Índice

1. [Tu superficie y cómo entras](#1-tu-superficie-y-cómo-entras)
2. [Tu día, en orden](#2-tu-día-en-orden)
   - [2.1 Leer el escritorio](#21-leer-el-escritorio)
   - [2.2 Leer y moderar las respuestas de los vecinos](#22-leer-y-moderar-las-respuestas-de-los-vecinos)
   - [2.3 Reporte de operación y descarga del histórico (CSV)](#23-reporte-de-operación-y-descarga-del-histórico-csv)
   - [2.4 Tendencias](#24-tendencias)
   - [2.5 Tablero de gestión](#25-tablero-de-gestión)
   - [2.6 Mapa de calor y cobertura](#26-mapa-de-calor-y-cobertura)
   - [2.7 Entregar una copia del audio (Fiscalía, oficio, sumario)](#27-entregar-una-copia-del-audio-fiscalía-oficio-sumario)
   - [2.8 Ver la foto original con motivo](#28-ver-la-foto-original-con-motivo)
   - [2.9 Reproducir un incidente cerrado](#29-reproducir-un-incidente-cerrado)
   - [2.10 Mantener las plantillas de cierre](#210-mantener-las-plantillas-de-cierre)
   - [2.11 Flota: mantenciones, vencimientos, combustible e inventario](#211-flota-mantenciones-vencimientos-combustible-e-inventario)
   - [2.12 Seguir las solicitudes ARCOP](#212-seguir-las-solicitudes-arcop)
   - [2.13 Dejar la nota de traspaso de turno](#213-dejar-la-nota-de-traspaso-de-turno)
   - [2.14 Revisar incidentes, procedimientos y capturas de cámara](#214-revisar-incidentes-procedimientos-y-capturas-de-cámara)
   - [2.15 La auditoría: lo que queda registrado y lo que puedes consultar](#215-la-auditoría-lo-que-queda-registrado-y-lo-que-puedes-consultar)
   - [2.16 Lo nuevo en la sala: fotos, derivaciones, mapa y «Enterado»](#216-lo-nuevo-en-la-sala-fotos-derivaciones-mapa-y-enterado)
3. [Lo que el sistema hace solo y te afecta](#3-lo-que-el-sistema-hace-solo-y-te-afecta)
4. [Privacidad y buenas prácticas (Ley 21.719)](#4-privacidad-y-buenas-prácticas-ley-21719)
5. [Preguntas frecuentes](#5-preguntas-frecuentes)
6. [Referencias](#6-referencias)

---

## 1. Tu superficie y cómo entras

Trabajas en el **panel de gestión** (`/admin`, rotulado «Administración» arriba a la izquierda),
desde un computador. Desde su menú también puedes abrir la **Sala de operaciones** (en modo
lectura: no ves botones para confirmar, asignar ni resolver).

> **El mapa vive solo en la sala.** Las pantallas «Mapa operativo» y «Tablero de despacho» del panel están **ocultas** (no aparecen en el menú y, si abres su enlace, el sistema dice que no tienes acceso). En su lugar, el menú del panel trae **«Sala de operaciones»** y **«Mapa de la sala»**, que muestran el mismo mapa en vivo de la sala. Si alguien necesita volver a ver las pantallas viejas, es una decisión de informática (se enciende sin reinstalar nada).

**Cómo entras (con segundo factor):**

1. En la portada de Seguridad Pública toca **«Acceso funcionarios»**. Se abre **«Acceso al sistema»**.
2. Escribe tu **«Correo electrónico»** y tu **«Contraseña»** y toca **«Entrar»**.

   ![Pantalla «Acceso al sistema» con los campos Correo electrónico y Contraseña y el botón Entrar](../img/roles/jefatura/01-acceso-al-sistema.webp)

3. En **«Verificación en dos pasos»** escribe el **«Código de 6 dígitos»** que te llegó al correo
   (vence en diez minutos) y toca **«Verificar código»**. Si no llegó, toca **«Enviar otro
   código»**; si no eres tú, **«¿No eres tú? Entra con otra cuenta»**.

   ![Pantalla «Verificación en dos pasos» con el código escrito y el botón Verificar código](../img/roles/jefatura/02-codigo-de-6-digitos.webp)

**A dónde llegas:** el sistema te deja directo en el **Escritorio del panel** (sección 2.1). La
operadora y el supervisor, en cambio, aterrizan en la sala; tu trabajo son los reportes, la flota
y la calidad del servicio.

**Si algo sale mal al entrar:**

| Mensaje | Qué pasó | Qué hacer |
|---|---|---|
| «Credenciales inválidas.» | Correo o contraseña incorrectos. | Revisa y vuelve a escribir. Si no la recuerdas, toca «¿Olvidaste tu contraseña?». |
| «Demasiados intentos. Inténtalo de nuevo en N segundos.» (en `/login` la página se detiene con un error 429) | Muchos intentos seguidos. | Espera el tiempo que indica (un minuto en `/login`). |
| «El código ingresado es incorrecto o ha expirado.» | Código mal escrito o vencido. | Pide otro con «Enviar otro código». |
| «Demasiados intentos. Espera N segundos antes de volver a probar.» | Muchos códigos erróneos. | Espera y vuelve a probar. |
| «Ya pediste varios códigos. Espera N minutos antes de pedir otro.» | Tope de reenvíos. | Espera; usa el último código que llegó. |
| «No pudimos enviarte el código. Pide uno a quien administra el sistema o vuelve a intentarlo en unos minutos.» | Falló el envío del correo. | Avisa al administrador. |

«Recordarme» no salta el segundo factor. Para recuperar la contraseña: «¿Olvidaste tu
contraseña?» → «Enviar enlace» → abre el correo «Restablece tu contraseña · …». El sistema
confirma «Tu contraseña fue restablecida. Ya puedes ingresar.»

**Ayuda dentro del panel:** el botón **«Ayuda»** (arriba, junto a tu usuario) repite el recorrido
guiado cuando quieras.

---

## 2. Tu día, en orden

### 2.1 Leer el escritorio

**Qué es:** lo primero que ves al entrar. Tarjetas con lo que hay que mirar al abrir el día.

**Pasos:**

1. Entra al panel: el **Escritorio** se abre solo (o tócalo en el menú).
2. Lee las tres franjas:
   - **Vehículos:** «Vencidos» («Revisión técnica, permiso de circulación o SOAP ya vencidos») y
     «Vencen pronto» («Dentro de los próximos 30 días»).
   - **«Satisfacción del vecino (últimos 30 días)»:** «Respuestas recibidas», «Dicen que se
     resolvió» (porcentaje, con «N dijeron que sí, M que no») y «Calificación promedio» («X de 5»).
   - **«Alertas de la sala (últimos 30 días)»:** «Pánicos», «Hasta el «Enterado» de un pánico»,
     «Alertas vencidas» («N sin «Enterado»») y «Hasta el «Enterado» de un vencido».

![Escritorio de la jefatura con las tarjetas de vencimientos, satisfacción del vecino y alertas de la sala](../img/roles/jefatura/03-escritorio.webp)

**El sistema confirma:** las cifras son un **agregado de la comuna**: «Agregado de la comuna, sin
desglose por turno ni por funcionario» y «sin desglose por operador ni por turno».

**Si algo sale mal:**

- «Sin datos suficientes — Se muestra desde 5 casos»: hubo menos de cinco casos en el período y la
  cifra no se muestra a propósito. No es un error.
- Las tarjetas de vencimientos te llevan a la flota (sección 2.11).

### 2.2 Leer y moderar las respuestas de los vecinos

**Qué es:** cuando se cierra un aviso, el vecino puede responder si se resolvió, calificar la
atención y felicitar a la patrulla. Tú ves **todas** las respuestas y decides si transmites una al
equipo (por ejemplo, una felicitación). El supervisor solo ve las «No se resolvió».

**Pasos:**

1. En el menú, entra a **«Respuestas de vecinos»**. La tabla muestra **Folio**, **«¿Se
   resolvió?»** (Se resolvió / No se resolvió / Prefirió no responder), **Calificación**,
   **«Felicita a la patrulla»**, **Moderación** (Por moderar / Aprobada para el equipo / Descartada)
   y **Recibida**. Puedes filtrar por «¿Se resolvió?» y por «Moderación».

   ![Bandeja «Respuestas de vecinos» con dos respuestas «Por moderar», el ícono Leer y el menú Moderar](../img/roles/jefatura/04-respuestas-de-vecinos.webp)

2. Toca el ícono del ojo (**«Leer la respuesta»**): se abre **«Respuesta del vecino»** con el folio, si se resolvió, la
   calificación, si quiere felicitar a la patrulla y el comentario.
3. En las que están **«Por moderar»**, abre el menú **«Moderar»** (⋮) y elige **«Aprobar para el equipo»** («Jefatura decide si la
   transmite al equipo. No se publica en ningún lugar.») o **«Descartar»**.

**El sistema confirma:** la columna **Moderación** cambia a «Aprobada para el equipo» o
«Descartada», y las acciones de esa fila desaparecen.

![La respuesta del folio 2026-000123 ya aparece «Aprobada para el equipo»](../img/roles/jefatura/05-respuesta-aprobada.webp)

**Si algo sale mal:**

- «Sin comentario.» / «Sin calificación»: el vecino no escribió texto o no calificó. Es válido.
- Una respuesta «No se resolvió» **no reabre** el caso sola: la revisa el supervisor, que puede
  llamar al vecino.

> Cada lectura y cada moderación quedan en la bitácora («Respuesta del vecino leída», «Respuesta
> del vecino moderada»). La captura del diálogo «Respuesta del vecino» no se grabó; los textos
> salen del sistema.

### 2.3 Reporte de operación y descarga del histórico (CSV)

**Qué es:** cuánto trabajó la flota en un período y cuánto tardan las etapas del despacho; y el
histórico de incidentes en planilla para tus informes.

**Pasos:**

1. Entra a **«Reporte de operación»** y elige **«Desde»** y **«Hasta»**.
2. Lee las cifras: **Turnos**, **Horas en calle**, **Horas mixtas**, **Rondas**, **Kilómetros**,
   **Incidentes atendidos**, **Patrullas de apoyo**, **Reacción promedio** y, en amarillo,
   **«Turnos sin kilometraje»** («Quedaron sin odómetro final: pedir el dato antes de cerrar el
   mes.»).
3. Más abajo, **«Tiempos de despacho»** por tramo: **Aceptación**, **Llegada al sitio**,
   **Resolución** y **Ciclo completo**, con Casos, Mediana, P90, Máximo y Promedio. Siguen
   «Llegada al sitio, por prioridad» y «Kilómetros por móvil».
4. Toca **«Descargar histórico (CSV)»**.

![Reporte de operación con el período, el botón Descargar histórico (CSV), las cifras del período y los tiempos de despacho](../img/roles/jefatura/06-reporte-de-operacion.webp)

**El sistema confirma:** se descarga el archivo CSV del período (UTF-8). Como dice la pantalla:
«El archivo trae folio, tipo, ubicación, estado y tiempos. No incluye datos del denunciante ni la
descripción del incidente.» La descarga queda registrada en la bitácora.

**Si algo sale mal:**

| Mensaje | Qué pasó | Qué hacer |
|---|---|---|
| «El período no puede superar los 400 días.» | Rango demasiado largo. | Acorta el rango o descarga en dos partes. |
| «Sin kilometraje registrado en el período.» | No hay odómetros en esas fechas. | Revisa el período o pide los datos de cierre de turno. |
| Error de demasiadas solicitudes | Más de 6 descargas por minuto. | Espera un minuto y vuelve a descargar. |

### 2.4 Tendencias

**Qué es:** compara el período elegido con el anterior del mismo largo: qué tipos de incidente
suben o bajan, cómo terminaron los resueltos y a qué hora ocurren.

**Pasos:**

1. Entra a **«Tendencias»** y elige **«Desde»** y **«Hasta»**. Debajo dice contra qué se compara
   («Comparado con …»).
2. Lee **Incidentes**, **Procedimientos**, **Derivaciones** e **Infracciones** (con «antes N» y la
   variación).
3. Revisa **«Por tipo de incidente»** (Actual, Anterior, Variación).

   ![Tendencias: cifras del período y tabla «Por tipo de incidente»](../img/roles/jefatura/07-tendencias-por-tipo.webp)

4. Baja a **«Cómo terminaron los resueltos»** (desenlaces) y **«A qué hora ocurren»** (Madrugada,
   Mañana, Tarde, Noche): ahí se ve dónde reforzar los turnos.

   ![Tendencias: «Cómo terminaron los resueltos» y «A qué hora ocurren»](../img/roles/jefatura/08-tendencias-desenlace-y-hora.webp)

**El sistema confirma:** tablas y cifras del período. Si no hubo base en el período anterior dice
«Sin base para comparar».

**Si algo sale mal:** «Sin incidentes en el período.» — elige otro rango.

> Al resolver desde la sala de operaciones, el selector **«Cómo terminó»** es opcional: si no se
> elige, el incidente queda como **«Sin tipificar»** en «Cómo terminaron los resueltos». Los
> resueltos desde la app de terreno o desde el panel sí piden el desenlace.

### 2.5 Tablero de gestión

**Qué es:** cuánto espera un aviso hasta tener patrulla y hasta que la patrulla llega, por franja
horaria y por tipo, y qué porcentaje se asignó dentro del plazo de la sala cada mes. Lo miras
junto con el supervisor.

**Pasos:**

1. Entra a **«Tablero de gestión»**.
2. Elige **«Desde el mes»** y **«Hasta el mes»** (hasta 12 meses).
3. Lee **«Espera del aviso, por franja horaria»** y **«Espera del aviso, por tipo de incidente»**:
   cada una con **«Hasta la asignación»** y **«Hasta la llegada»** (Casos, Mediana, P90).

   ![Tablero de gestión: espera del aviso por franja horaria y por tipo](../img/roles/jefatura/09-tablero-de-gestion.webp)

4. Al final, **«Asignados dentro del plazo, por mes»** (Mes, Casos, Dentro del plazo, % Dentro).

   ![Tablero de gestión: porcentaje de avisos asignados dentro del plazo, por mes](../img/roles/jefatura/10-tablero-dentro-del-plazo.webp)

**El sistema confirma:** tablas con la mediana (lo habitual) y el P90 (lo que hay que poder
explicar). Con menos de 5 casos en un grupo dice **«Pocos casos»** y no muestra la cifra: «Con uno
o dos avisos una mediana o un porcentaje invitan a conclusiones que el dato no sostiene.»

**Si algo sale mal:**

- «Sin avisos asignados en el período.» / «Sin casos»: ese mes no hubo datos.
- El plazo que usa es el de la sala (2 min pánico, 10 min el resto), **pendiente de confirmar por
  la Dirección**. Un aviso que nunca se asignó y ya pasó el plazo cuenta como fuera; uno descartado
  sin asignar no cuenta; el mes en curso todavía puede cambiar.
- El enlace «Reporte de operación» de la misma pantalla lleva a los tiempos que empiezan en la
  asignación (aceptar, llegar, resolver).

### 2.6 Mapa de calor y cobertura

**Qué es:** en el mapa de la sala de operaciones puedes ver **dónde se concentran los incidentes**
(«Calor», la prioridad alta pesa más) y **por dónde pasaron las patrullas** («Cobertura»).

**Pasos:**

1. En el menú del panel toca **«Sala de operaciones»**.
2. Ve a la zona **«Mapa»** (tecla 3) y elige la capa **«Calor»**.
3. Ajusta los filtros: **Tipo**, **Período** (de «Últimas 12 horas» a «Último mes»; por defecto
   «Últimos 12 meses»), **Franja horaria** (Madrugada, Mañana, Tarde, Noche), **Días** (Lunes a
   viernes / Fin de semana) y, si quieres un rango exacto, **Desde** y **Hasta**.
4. Para ver por dónde pasaron las patrullas, cambia a **«Cobertura»** («Verde: por dónde pasaron
   las patrullas en los últimos días (celdas de una manzana). Donde no hay verde, no pasó nadie.»).
5. **«Maximizar»** agranda el mapa; **«Leyenda del mapa»** explica los colores.

![Capa «Calor» del mapa de la sala con los filtros Tipo, Período, Franja horaria, Días, Desde y Hasta](../img/roles/jefatura/11-mapa-de-calor.webp)

**El sistema confirma:** la mancha se redibuja con los filtros. «Sin fechas: los últimos 12 meses
(calor) o los días de retención del rastro (cobertura y recorridos).»

**Si algo sale mal:** el rastro GPS se guarda 30 días; la cobertura y los recorridos no llegan más
atrás. En la sala entras solo a mirar: no verás botones de despacho.

> La captura se tomó con la cuenta del supervisor; la capa y sus filtros son los mismos para ti.

### 2.7 Entregar una copia del audio (Fiscalía, oficio, sumario)

**Qué es:** si la patrulla grabó la intervención, en la ficha del incidente aparece la
**«Cronología de audio»**. Tú puedes escucharla, retenerla y —solo tú— **entregar una copia**. Lo
que queda registrado no es que se descargó, sino **a quién se entregó**.

> **Importante:** la grabación en terreno depende del interruptor `grabacion-de-terreno`, que
> **nace apagado** y sigue así en producción hasta que Asesoría Jurídica y la Dirección lo
> aprueben. Si no ves la cronología, es por eso.

**Pasos para entregar una copia:**

1. Abre el incidente en **«Incidentes»** y baja a **«Cronología de audio»**: cada grabación dice
   quién la hizo, sus tramos con reproductor y la transcripción («Transcripción automática — el
   audio es el registro»).

   ![Cronología de audio de un incidente con el botón Retener por procedimiento en curso, el tramo con Descargar y la transcripción](../img/roles/jefatura/13-cronologia-de-audio.webp)

2. En el tramo, toca **«Descargar»**. Se abre **«Entregar una copia del audio»**.
3. Escribe **«Motivo y destinatario»** (por ejemplo «Oficio N° …») y **«Destinatario»** (por
   ejemplo «Fiscalía Local de Rancagua»). Los dos son obligatorios: quedan en el registro de
   entregas.
4. Toca **«Entregar copia»**.

**El sistema confirma:** se descarga la copia por un enlace que vale un minuto, y la entrega
queda en el registro.

**Pasos para retener (que el borrado automático no la toque):**

1. Toca **«Retener por procedimiento en curso»**. Se abre **«Retener la grabación»**.
2. Escribe el **«Motivo»** (por ejemplo «Sumario administrativo N° … / Causa RUC …») y elige
   **«Revisar el»** (máximo un año; se puede renovar antes de que venza).
3. Toca **«Retener»**. El sistema confirma **«Grabación retenida»**.
4. Para liberarla: **«Levantar la retención»**, escribe el motivo y confirma. La grabación vuelve
   a quedar sujeta al plazo de conservación.

**Si algo sale mal:**

| Mensaje | Qué pasó |
|---|---|
| «Este incidente no tiene audio grabado.» | No hubo grabación. |
| «Audio borrado por plazo de conservación. La fila se conserva como registro.» | Pasaron 180 días sin retención. |
| «Ese audio no es de este incidente.» / «Esa grabación no es de este incidente.» | Inconsistencia de datos: avisa al administrador. |

> Los diálogos de entrega y retención no se grabaron en video; los textos salen del sistema.

### 2.8 Ver la foto original con motivo

**Qué es:** con el interruptor `difuminado-de-caras` encendido, todos ven las fotos de terreno con
las **caras difuminadas**. El original solo se abre con motivo y queda registrado. Lo pueden hacer
el supervisor y la jefatura.

**Pasos:**

1. Abre el procedimiento (o el incidente) y baja a **«Fotos»**. La foto dice cuántas caras se
   difuminaron («Caras difuminadas: 2»).

   ![Fotos de un procedimiento con «Ver original» y «Caras difuminadas: 2»](../img/roles/jefatura/14-foto-caras-difuminadas.webp)

2. Toca **«Ver original»** (que se vea el original queda registrado en la bitácora). Se abre **«Ver el original con las caras»**.
3. Escribe el **«Motivo»** («Obligatorio: queda en la bitácora de fotos.»), por ejemplo el número
   del oficio, y toca **«Ver original»**.

   ![Diálogo «Ver el original con las caras» con el motivo escrito](../img/roles/jefatura/15-ver-original-motivo.webp)

**El sistema confirma:** se abre el original. «Queda registrado quién lo vio, cuándo y con qué
motivo. La copia difuminada sigue siendo la que ve el resto.» El permiso sirve **una sola vez y por
un minuto**; para volver a verlo, hay que pedirlo de nuevo con otro motivo.

**Si algo sale mal:** si el original no abre (prohibido), pasó el minuto o no tienes el permiso:
pídelo de nuevo. El motivo **nunca** viaja en la dirección web.

### 2.9 Reproducir un incidente cerrado

**Qué es:** ver, como una película, lo que pasó en un incidente ya cerrado: el recorrido del móvil
y cada cambio de estado. Sirve para revisar tiempos de reacción.

**Pasos:**

1. Abre el incidente cerrado en el panel y toca **«Reproducir en la consola»** (se abre en otra
   pestaña).
2. En **«Reproducción · <folio>»** revisa los datos del incidente y **«Lo que pasó»**.
3. Usa **«Reproducir»** / **«Pausar»**, la velocidad (1×, 4×, 16×) y la barra del recorrido.

![Reproducción de un incidente cerrado con el recorrido de la patrulla y la lista «Lo que pasó»](../img/roles/jefatura/12-reproduccion.webp)

**El sistema confirma:** el mapa muestra el móvil con su hora y lo que ya ocurrió.

**Si algo sale mal:**

- «El rastro GPS de este incidente ya no está disponible: se purgó por el plazo de retención.» —
  pasaron más de 30 días.
- «Reproducción automática desactivada (preferencia de menos movimiento).» — tu equipo pide
  reducir movimiento: avanza con la barra.
- No aparece la acción: el incidente sigue abierto.

> La captura se tomó con la cuenta del supervisor; la pantalla es la misma para ti.

### 2.10 Mantener las plantillas de cierre

**Qué es:** textos de cierre sugeridos por tipo de incidente, para que los operadores no escriban
lo mismo cada vez. Son tuyos: los operadores y supervisores solo los **usan** al resolver.

**Pasos:**

1. Entra a **«Plantillas de cierre»**. La tabla muestra Tipo, Nombre, Texto sugerido, Activa y
   Orden.

   ![Listado «Plantillas de cierre» con el botón Crear plantilla de cierre](../img/roles/jefatura/16-plantillas-de-cierre.webp)

2. Toca **«Crear plantilla de cierre»** y completa:
   - **«Tipo de incidente»** («La plantilla sólo se ofrece al resolver un incidente de este tipo.»).
   - **«Nombre»** («Lo que ve el operador en el selector, por ejemplo «Sin novedad en el lugar».»).
   - **«Texto sugerido»** («Precarga la nota de cierre; el operador puede editarla antes de
     guardar. Sin nombres, RUT, direcciones ni ningún otro dato de una persona…»).
   - **«Activa»** y **«Orden en la lista»**.

   ![Formulario «Crear plantilla de cierre» completo para el tipo Robo](../img/roles/jefatura/17-crear-plantilla.webp)

3. Toca **«Crear»** (o «Crear y crear otro»).
4. Para retirar una sin borrarla, ábrela con **«Editar»**, desmarca **«Activa»** («Una plantilla
   inactiva no se ofrece al resolver, pero se conserva.») y toca **«Guardar cambios»**.

**El sistema confirma:** «Plantilla creada» (o «Guardado» al editar) y vuelves a la lista. Desde ese momento la plantilla aparece
al resolver un incidente de ese tipo en el panel y en la sala («Elegir plantilla…»).

![Aviso «Plantilla creada» sobre la plantilla recién guardada](../img/roles/jefatura/18-plantilla-creada.webp)

**Si algo sale mal:** los campos marcados con asterisco son obligatorios; el panel los marca si
quedan vacíos. «Borrar» elimina la plantilla: si solo quieres dejar de ofrecerla, desactívala.

### 2.11 Flota: mantenciones, vencimientos, combustible e inventario

**Qué es:** respondes por el estado de los móviles ante la Dirección. Registras las mantenciones;
ves el combustible y el inventario.

**Registrar una mantención:**

1. Entra a **«Mantenciones»**: Móvil, Fecha, Tipo, Kilometraje, Nota y quién la registró.

   ![Listado de Mantenciones con el botón Crear mantención](../img/roles/jefatura/19-mantenciones.webp)

2. Toca **«Crear mantención»** y completa **«Móvil»**, **«Fecha»**, **«Tipo»** («Ej. cambio de
   aceite, frenos, neumáticos, revisión general.»), **«Kilometraje»** («Si es mayor al actual del
   móvil, lo actualiza.») y **«Nota»**.

   ![Formulario «Crear mantención» para el P-03](../img/roles/jefatura/20-crear-mantencion.webp)

3. Toca **«Crear»**.

**El sistema confirma:** «Mantención creada» y vuelves a la lista. La mantención queda en el historial del móvil y, si el
kilometraje era mayor, el del móvil se actualiza solo.

![Aviso «Mantención creada» sobre la mantención recién guardada](../img/roles/jefatura/21-mantencion-creada.webp)

Si el listado está vacío dice «Todavía no hay mantenciones registradas — Se cargan aquí las
mantenciones de cada móvil de la flota.»

**Vencimientos (revisión técnica, permiso de circulación, SOAP):** el escritorio te avisa con
«Vencidos» y «Vencen pronto» (sección 2.1). Las fechas están en la sección **«Kilometraje y
vencimientos»** de la ficha de cada móvil.

> **Hallazgo — hoy no puedes editar los vencimientos.** Las fechas se editan dentro de la edición
> del móvil («Móviles» → «Editar»), y tu rol no tiene permiso para abrirla (`update_vehiculo`), aunque
> la regla de negocio dice que jefatura gestiona los vencimientos. Por eso en el video (capítulo 19)
> esa parte la muestra el administrador. **Mientras no se corrija**, pídele al administrador que
> actualice la fecha, y registra tú la mantención. Detalle en el manual del administrador,
> sección «Móviles, kilometraje y vencimientos».

**Combustible e inventario (solo lectura):**

- **«Combustible»** muestra las cargas (Móvil, Turno, Litros, Monto, Odómetro, «Cargado el»,
  «Cargó») con el **Resumen** de litros y monto; se filtran por fecha para cuadrar el gasto del mes.
  Las cargan la central y la patrulla; tú no ves el botón para crear.

  ![Cargas de combustible con el resumen de litros y monto](../img/roles/jefatura/22-cargas-de-combustible.webp)

- **«Inventario»** muestra el equipamiento (radios, chalecos, botiquines, extintores, linternas)
  con su estado (Bueno, Regular, Dañado, De baja). Lo actualizan la central y el administrador.

### 2.12 Seguir las solicitudes ARCOP

**Qué es:** un vecino puede pedir en el mesón acceder, rectificar, suprimir, oponerse o portar
sus datos (Ley 21.719). Tú **ves** las solicitudes y sus plazos legales; **no** las recibes ni las
resuelves (eso es del operador, el supervisor y el administrador).

**Pasos:**

1. En el grupo **«Privacidad»** del menú, entra a **«Solicitudes ARCOP»**.
2. Filtra por **«Plazo legal»** («Vencidas», «Por vencer (5 días)», «Sin resolver»).

**El sistema confirma:** listado con el derecho que se ejerce, el estado (Recibida, En trámite,
Acogida, Acogida parcialmente, Rechazada), la recepción y el vencimiento.

> Esta bandeja no se grabó: en el equipo de grabación faltan `PRIVACIDAD_SISTEMA` y
> `PRIVACIDAD_DISCO_EVIDENCIA`, y sin ellas la lista sale vacía. Lo descrito sale del catálogo
> funcional. El aviso de plazos en el escritorio («Solicitudes ARCOP vencidas / por vencer»), en la
> práctica, hoy solo lo ve el administrador (hallazgo del mapa funcional): revisa tú la bandeja.

### 2.13 Dejar la nota de traspaso de turno

**Qué es:** lo que el turno siguiente tiene que saber (una calle cortada, un sector a vigilar, un
móvil en taller). Tú también puedes publicarla.

**Pasos:**

1. En la **Sala de operaciones**, abre la nota de traspaso de turno.
2. Toca **«Escribir una novedad»**, escribe y toca **«Publicar»**.

**El sistema confirma:** «Nota de traspaso publicada.» La nota muestra texto y fecha, **nunca el
autor** (aunque queda registrada con tu usuario en la bitácora).

**Si algo sale mal:** «Escribe algo antes de publicar la novedad.» (texto vacío) o «No se pudo
publicar la novedad.» (el texto no se pierde: vuelve a intentar). Sin nombres ni datos de vecinos
en la nota.

### 2.14 Revisar incidentes, procedimientos y capturas de cámara

**Qué es:** puedes abrir en modo lectura los **Incidentes**, **Turnos** y **Procedimientos** del
panel para revisar un caso.

- En **«Incidentes»**, las pestañas Todos / Por confirmar / Pendientes / En curso / Cerrados
  ordenan la lista. Un aviso de cámara trae la miniatura de su captura («Captura de <cámara>,
  <evento>, <hora>»). La captura es evidencia **del aviso, no del hecho**: si el aviso se descarta,
  se borra a los 7 días; si se confirma, se guarda más tiempo.

  ![Incidentes, pestaña «Por confirmar», con un aviso de cámara y su miniatura](../img/roles/jefatura/23-incidentes-captura-de-camara.webp)

- En **«Procedimientos»** ves lo que hizo la patrulla en la calle: pasos cumplidos, fotos,
  derivación e infracciones. Una patente leída de una foto solo queda confirmada si una persona la
  confirmó.

### 2.15 La auditoría: lo que queda registrado y lo que puedes consultar

**Qué es:** la **Auditoría** (menú **Administración → «Auditoría»**) es el registro de quién hizo qué y
cuándo. **Tú puedes abrirla, en solo lectura** (no se edita ni se borra nada): sirve para responder cuando
te piden rendir cuenta de un acceso o de un borrado. Lo que haces tú con datos de personas también queda
ahí: moderar respuestas, pedir una foto original, entregar o retener un audio, exportar el CSV.

**Pasos**

1. Entra a **Administración → «Auditoría»**. Columnas: **Fecha**, **Usuario** («Sistema» si fue automático),
   **Acción**, **Entidad**, **ID registro**, **Evento**.
2. Filtra por evento con el embudo. Para revisar **borrados de incidentes**, busca la acción **«movió el
   incidente a la papelera»** y activa la columna **«Cambios»** (botón **Alternar columnas** → «Cambios» →
   «Aplicar columnas»): muestra **quién** lo hizo, **qué folio** y el **motivo** que escribió. Nunca
   trae datos del reportante (nombre, teléfono, RUT, correo ni dirección): con el folio puedes reencontrar el
   caso. Cuando se restaura, queda **«sacó el incidente de la papelera»**.

**Quién:** administrador y jefatura. El supervisor y el operador **no** ven la Auditoría.

**Por qué importa:** solo el **administrador** puede mandar un incidente a la papelera, y siempre con un
motivo. La jefatura es quien puede **comprobar** que eso se use con criterio.

![La Auditoría vista por la jefatura, en solo lectura, con la columna «Cambios» activada: arriba, «Movió el incidente a la papelera» con quién lo hizo, el folio y el motivo, sin datos del reportante](../img/roles/jefatura/25-auditoria-papelera.webp)

![Auditoría: arriba, «Pidió ver el original de una foto con caras difuminadas» a nombre de Andrés Navarro, y debajo los cambios de estado de los incidentes](../img/roles/jefatura/24-auditoria-lo-que-queda.webp)

### 2.16 Lo nuevo en la sala: fotos, derivaciones, mapa y «Enterado»

Tú ves la sala en **solo lectura**. Lo nuevo que te toca mirar:

- **Fotos en la ficha del incidente.** Cada foto dice su origen: «Tomada por la patrulla», «Enviada con la
  denuncia» (el vecino puede adjuntar hasta 3 con su aviso) o «Recibida por otro canal» (la central las
  adjunta desde el panel cuando llegan por WhatsApp, correo o en persona). Se abren en una **galería** («2 de
  5», flechas, **Esc** para cerrar). Toda foto se guarda **sin los datos ocultos del teléfono** (GPS, modelo,
  hora) y con una huella que prueba que no se alteró; cada vez que alguien la abre queda en la Auditoría.
  Es la **cadena de custodia**: sirve si la entregas por oficio. Se conservan 180 días.

  ![La ficha del incidente 2026-000123 desplazada hasta «Fotos»: tres miniaturas de dibujos de demostración (una reja con el cerrojo forzado, un auto con patente y otra vista de la reja)](../img/roles/operador/27-ficha-con-fotos.webp)

  ![La galería de fotos abierta sobre la ficha: la foto grande, «2 de 3», las flechas para pasar de una a otra y el botón para cerrar](../img/roles/operador/28-galeria-de-fotos.webp)
- **Derivaciones ligadas al incidente.** Un incidente cerrado como «Derivado a otra unidad» muestra a quién
  se derivó y el motivo; tu **Tendencias** y tu reporte cuentan las derivaciones.
- **Mapa en otra ventana.** Si presentas la sala en una pantalla grande, el mapa puede ir en un segundo
  monitor, sincronizado y en solo lectura; la **vista muro** sigue siendo la pantalla de sala para el
  televisor.

  ![La ventana del mapa en la segunda pantalla: solo el mapa, a pantalla completa, con su indicador de conexión en vivo](../img/roles/operador/24-ventana-del-mapa.webp)
- **«Enterado».** Es el acuse de la central ante un pánico o un plazo vencido, y **solo lo marcan el
  operador y el supervisor**. A ti te llega agregado: cuántos pánicos hubo y cuánto tardó el primer
  «Enterado» (sección 2.1).
- **Papelera de incidentes.** Si un incidente desaparece de la sala, de los mapas y de tus reportes, puede
  haber ido a la papelera: solo el administrador lo hace, con motivo. Búscalo en la Auditoría (sección
  anterior) por el folio.
- **Selector de tema.** Automático, Claro u Oscuro en la consola; se guarda por navegador.

  ![La barra superior de la sala con el selector «Tema de la consola»: Automático, Claro y Oscuro, con una marca «✓» en el elegido](../img/roles/operador/25-selector-de-tema.webp)

---

## 3. Lo que el sistema hace solo y te afecta

| Qué hace | Cuándo | Qué ves tú |
|---|---|---|
| **Escala los avisos que nadie atendió** | Cada 2 minutos. Primero avisa a la central; si sigue sin atenderse (60 min por defecto), a supervisión y jefatura. | Correo «Aviso sin atender · Folio …» y luego «Sigue sin atenderse · Folio …», con tipo, ubicación y «Abrir el incidente». «Si ya lo atendieron, este correo no requiere ninguna acción.» Los plazos son un punto de partida, no política aprobada. |
| **Cierra turnos olvidados** | Cada hora, los abiertos más de 16 horas. | El turno aparece «Cerrado automáticamente»; puede sumar a «Turnos sin kilometraje» en el reporte. |
| **Borra y anonimiza por plazo (Ley 21.719)** | Cada noche. | Rastro GPS 30 días (reproducción y cobertura); fotos 180 días; audio 180 días salvo retención; datos del denunciante 180 días tras cerrar. Varios plazos siguen **pendientes de ratificar por Asesoría Jurídica**. |
| **Procesa las fotos de terreno** | Al subir cada foto. | Fotos sin metadatos (GPS, modelo, hora); copia difuminada si el interruptor está encendido. |
| **Transcribe audios y dictados** | Al recibir audio (con el interruptor encendido). | La transcripción aparece en la «Cronología de audio». |
| **Actualiza el kilometraje del móvil** | Al guardar una mantención con kilometraje mayor. | El móvil queda con el nuevo kilometraje. |

---

## 4. Privacidad y buenas prácticas (Ley 21.719)

- **Lo que ves es agregado.** La satisfacción y las alertas de la sala se muestran para toda la
  comuna, **nunca por funcionario ni por turno**. No uses la bandeja de respuestas para evaluar a
  una persona.
- **El CSV no trae datos del denunciante ni la descripción**, y su descarga queda registrada.
  Guárdalo solo donde corresponda y bórralo cuando el informe esté entregado.
- **Foto original y audio: solo con motivo.** Escribe el número de oficio, sumario o causa. Todo
  queda en la bitácora con quién, cuándo y para qué.
- **Plantillas, protocolos y notas de traspaso sin datos de personas:** nada de nombres, RUT ni
  direcciones.
- **Moderar no es publicar.** «Aprobar para el equipo» es transmitirla internamente; nada se
  publica.
- **Los datos de «Quién avisa»** se guardan cifrados; abrir una ficha con denunciante queda en la
  bitácora. Si no los necesitas, no los abras.
- **Cierra sesión** al dejar el computador (menú de tu usuario → «Cerrar sesión»).

---

## 5. Preguntas frecuentes

**¿Por qué el escritorio dice «Sin datos suficientes»?**
Porque hubo menos de 5 casos en los últimos 30 días. Con tan pocos casos una cifra engaña, así que
no se muestra.

**¿Puedo ver la satisfacción por funcionario o por turno?**
No. Es un agregado de la comuna a propósito.

**Descargué el CSV y no trae el nombre del vecino. ¿Es un error?**
No. El histórico trae folio, tipo, ubicación, estado y tiempos; nunca datos del denunciante ni la
descripción.

**El reporte dice «El período no puede superar los 400 días.»**
Acorta el rango. Si necesitas más, descarga en dos períodos.

**Tengo que actualizar la revisión técnica de un móvil y no puedo abrir su ficha.**
Es un hallazgo conocido: tu rol no tiene hoy el permiso para editar el móvil. Pídeselo al
administrador y registra tú la mantención (sección 2.11).

**¿Puedo cambiar el plazo (SLA) o el protocolo de un tipo de incidente?**
No. Tu rol solo ve el catálogo; lo editan el supervisor y el administrador. (La guía anterior
decía lo contrario: estaba desactualizada.)

**Un vecino respondió «No se resolvió». ¿El caso se reabre?**
No. El supervisor la revisa y puede llamarlo; tú decides si la transmites al equipo.

**Abrí la foto original y al recargar no se ve.**
El permiso vale una sola vez y un minuto. Pídelo de nuevo con otro motivo.

**No veo «Cronología de audio» en ningún incidente.**
La grabación en terreno está apagada en producción hasta que Jurídica y la Dirección la aprueben.

**La reproducción dice que el rastro se purgó.**
El recorrido GPS se guarda 30 días. Después solo queda el historial de estados del incidente.

**Entré a la sala y no puedo asignar nada.**
Correcto: en la sala tu rol es de solo lectura.

**¿Dónde veo quién pidió una foto original?**
En la Auditoría, que abren el administrador y la jefatura (esta última solo para leer).

---

## 6. Referencias

- **Curso en video para jefatura:** `demo/salida/final/curso-jefatura.mp4` (10:15; se genera en
  local y se distribuye aparte, no está en el repositorio). Capítulos: 01 Preparación (plantillas),
  02 Ingreso, 12 Evento de cámara, 13 Procedimiento en terreno, 14 Grabar la intervención y dictar,
  15 El caso se cierra para Marta (moderación), 18 Reportes y gestión, 19 Flota, 20 Privacidad
  (foto original).
- **Guion completo del video:** [`../guion-tutorial.md`](../guion-tutorial.md).
- **Mapa funcional** (pantallas, estados y matriz de permisos):
  [`../funcional/mapa-funcional.md`](../funcional/mapa-funcional.md) · catálogo de tareas:
  [`../funcional/catalogo-tareas.md`](../funcional/catalogo-tareas.md) (JEF-01 a JEF-08, SUP-04,
  SUP-05, SUP-07, OPE-25).
- **Reemplaza a:** la parte de jefatura de [`../jefatura-y-supervision.md`](../jefatura-y-supervision.md)
  (desactualizada: decía que jefatura configura SLA y protocolo, y que las plantillas no estaban
  en la sala). La parte de supervisión queda en el manual del supervisor.
- **Índice de manuales por rol:** [`README.md`](README.md).
