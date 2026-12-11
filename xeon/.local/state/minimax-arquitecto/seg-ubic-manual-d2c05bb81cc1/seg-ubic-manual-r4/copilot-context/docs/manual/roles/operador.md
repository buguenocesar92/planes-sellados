# Manual del operador — sala de operaciones

> Seguridad Pública · Municipalidad de Graneros. Este manual reemplaza, para el operador, a
> [`operadores-cambios-fase4.md`](../operadores-cambios-fase4.md) (que contaba solo lo que cambió en la
> Fase 4). Todas las personas, patentes, direcciones y folios de las imágenes son **ficticios**.

## 1. Para quién es y qué usas

Este manual es para ti si trabajas en la **central** de Seguridad Pública con el rol **operador**. En el
recorrido de ejemplo eres **Camila Fuentes**: pasas el turno frente a la sala de operaciones, confirmas
los avisos que llegan, despachas la patrulla más cercana y no dejas que ningún aviso se te venza.

Usas dos pantallas web:

- **La sala de operaciones** (`/consola/sala`): tu lugar de trabajo. Avisos por confirmar, incidentes
  pendientes y en curso, y el mapa con las patrullas, todo en vivo.
- **El panel de administración** (`/admin`): para lo que no está en la sala — abrir y cerrar turnos,
  registrar un incidente que llegó por teléfono, pedir la ubicación a quien llamó, sumar una patrulla de
  apoyo, la flota y el mesón de derechos ARCOP. Desde la sala llegas con **Panel** (se abre en otra
  pestaña); desde el panel vuelves con **Sala de operaciones** en el menú lateral.

> **El mapa vive solo en la sala.** Las pantallas «Mapa operativo» y «Tablero de despacho» del panel están **ocultas** (no aparecen en el menú y, si abres su enlace, el sistema dice que no tienes acceso). En su lugar, el menú del panel trae **«Sala de operaciones»** y **«Mapa de la sala»**, que muestran el mismo mapa en vivo de la sala. Si alguien necesita volver a ver las pantallas viejas, es una decisión de informática (se enciende sin reinstalar nada).

![La sala de operaciones: alertas de plazo, barra superior, nota de traspaso, buscador y las tres zonas con el mapa](../img/roles/operador/03-sala-de-operaciones.webp)

Lo que **no** haces como operador (lo hace el supervisor): cancelar un incidente ya confirmado, escuchar
audios, ver fotos originales, reproducir incidentes cerrados, cambiar el plazo o el protocolo de un tipo
de incidente y resolver solicitudes ARCOP. **Tampoco borras incidentes**: no hay botón de borrar para ti
(solo el administrador puede mandar uno a la papelera, con motivo y constancia). Si ingresaste uno por error,
avisa a supervisión; si es un duplicado, se cancela con motivo.

### 1.1 Cómo entras (con segundo factor)

1. En la portada de Seguridad Pública toca **Acceso funcionarios**: llegas a «Acceso al sistema».
2. Escribe **Correo electrónico** y **Contraseña** y toca **Entrar**.
3. En «Verificación en dos pasos» escribe el **Código de 6 dígitos** que te llegó al correo (la pantalla
   dice a qué correo lo mandó, con parte del correo oculta) y toca **Verificar código**.
   - Si no llegó: **Enviar otro código**.
   - Si esa no es tu cuenta: **¿No eres tú? Entra con otra cuenta**.

![Acceso al sistema: correo, contraseña y Entrar](../img/roles/operador/01-acceso-al-sistema.webp)

![Verificación en dos pasos: código de 6 dígitos, Verificar código, Enviar otro código](../img/roles/operador/02-verificacion-en-dos-pasos.webp)

**El sistema confirma:** te deja directo en la **sala de operaciones**. Si guardaste un enlace a otra
pantalla que sí puedes abrir, te lleva ahí. (Un operador sin permiso para ver incidentes llega al panel:
pide el permiso a tu supervisor.)

**Si algo sale mal:**

| Mensaje | Qué pasó y qué hacer |
|---|---|
| «Credenciales inválidas.» | Correo o contraseña mal escritos. Revísalos. |
| «Demasiados intentos. Inténtalo de nuevo en N segundos.» | Muchos intentos seguidos. Espera ese tiempo. |
| «El código ingresado es incorrecto o ha expirado.» | El código está mal o ya venció. Pide otro con **Enviar otro código**. |
| «Demasiados intentos. Espera N segundos antes de volver a probar.» | Muchos códigos erróneos. Espera. |
| «Ya pediste varios códigos. Espera N minutos antes de pedir otro.» | Tope de reenvíos. Usa el último que llegó o espera. |
| «No pudimos enviarte el código. Pide uno a quien administra el sistema o vuelve a intentarlo en unos minutos.» | Falló el envío del correo. Avisa al administrador. |

«Recordarme» no se salta el segundo factor. ¿Olvidaste la contraseña? En «Acceso al sistema» toca
**¿Olvidaste tu contraseña?**, escribe tu correo y toca **Enviar enlace**; verás «Si el correo está
registrado, te enviamos un enlace para restablecer tu contraseña.». Cambiarla cierra las sesiones que
tengas abiertas en la sala.

## 2. Tu día, en orden

### 2.1 Leer la sala al llegar

**Qué es.** La sala se lee de arriba abajo:

1. **Franja roja de pánico** (si hay uno activo) — siempre arriba, aunque tengas un diálogo abierto.
2. **Alertas de la sala**: ▲ «Por vencer», ■ «Vencido» y el resumen **Al abrir** (p. ej. «Hay 3 vencidos.»,
   con **Cerrar**).
3. **Barra superior**: el estado de la conexión (**En vivo**), la hora, los contadores **Sin confirmar**,
   **Pendientes**, **En curso** y **Patrullas disponibles**, el semáforo **Carga: Normal / Exigida /
   Saturada** con el detalle («9 incidentes · 1 patrulla disponible») y **quién está en la sala** (nombre
   y rol, p. ej. «Camila Fuentes · Operador»). A la derecha: **Escritorio**, **Panel**, **Modo noche**,
   **Sonido**, **Pantalla completa** y **Ayuda** (guía rápida y atajos de teclado; también se abre con la tecla **?**).
4. **Nota de traspaso de turno**: lo que dejó el turno anterior (ver 2.14).
5. **Buscador y filtros**.
6. **Las tres zonas**: **Por confirmar**, **Pendientes** y **En curso**, más el **mapa** a la derecha con
   «Seguir a», «Sin ubicar» y «Últimas 12 horas». En una pantalla de menos de 1.280 px de ancho las zonas
   se muestran de a una, con las pestañas **Cola**, **Tablero** y **Mapa** (teclas 1 · 2 · 3).

**«Saturada»** es la señal para pedir refuerzo a la jefatura: el semáforo no llama a nadie solo.

Nada del vecino que denunció (nombre, RUT, teléfono) llega a la sala. La lista de quién está en la sala
muestra nombre y rol, nunca el correo.

### 2.2 Abrir el turno de una patrulla (panel)

**Qué es.** Sin turno abierto, la patrulla no puede usar la app de terreno ni recibir incidentes. La
central lo abre con quiénes salen y en qué móvil.

**Pasos:**

1. En el panel entra a **Turnos** (grupo «Seguridad Pública») y toca el botón de crear, arriba a la
   derecha: se abre **Abrir turno**.
2. En «Quiénes salen y con qué móvil» elige el **Móvil** (solo aparecen móviles activos que no lleva otra
   dotación) y, si es motorizado, el **Odómetro inicial (km)**, tomado con el móvil delante.
3. En **Dotación** agrega cada **Funcionario** con su **Rol** (Conductor / Acompañante); con **Sumar a la
   dotación** agregas otra persona. Solo se ofrecen patrulleros sin turno abierto.
4. En «Detalle del turno», si sale con Carabineros marca **Patrullaje mixto** y escribe la **Unidad
   policial**.
5. Toca **Abrir turno**.

![Abrir turno: móvil, odómetro inicial, dotación con conductor y acompañante](../img/roles/operador/04-abrir-turno.webp)

**El sistema confirma:** «Turno abierto» y la ficha «Ver turno» con Estado **Abierto** y Despacho **Disponible**.
Desde ese momento la dotación entra a la app y puedes despacharle.

**Si algo sale mal** (todos empiezan con «No se pudo abrir el turno —»):

- «La dotación tiene que llevar exactamente un conductor.» → deja un solo conductor.
- «La persona "…" ya tiene un turno abierto.» → esa persona ya salió en otro móvil; ciérralo antes.
- «El móvil "P-01" ya está en otro turno (…).» → elige otro móvil.
- «El móvil "P-01" está inactivo: reactivalo desde el panel si volvió a servicio.»
- «Falta el odómetro inicial del vehículo "P-01" (Automóvil): es obligatorio en vehículos motorizados.»

**Cambiar el móvil sin cerrar el turno** (el móvil falló a mitad de jornada): abre el turno, toca
**Cambiar móvil**, escribe «Odómetro del móvil que se deja (km)», elige «Móvil que se toma» y su
odómetro, y confirma **Cambiar móvil**. Confirma: «El turno sigue con el móvil P-02».

**Cerrar un turno desde el panel** (p. ej. el teléfono se quedó sin batería): abre el turno, toca
**Cerrar turno**, escribe el **Odómetro final (km)** y confirma. Confirma: «Turno cerrado — La dotación
quedó libre para abrir otro turno.». Si tiene un incidente en curso verás «No se pudo cerrar el turno — El
turno #N tiene un incidente sin resolver: pide a la central que lo reasigne antes de cerrar.»: reasígnalo
primero (2.8).

### 2.3 Confirmar un aviso ciudadano

**Qué es.** Las denuncias de los vecinos entran solas a **Por confirmar**. Tú las revisas y las pasas a
**Pendientes** (todavía sin mandar patrulla).

**Pasos:**

1. Mira la zona **Por confirmar** (tecla **N**). Los pánicos van primero.
2. Revisa la tarjeta: folio y tipo, dirección, relato, **Origen** («Denuncia ciudadana», «Cámara»,
   «Llamada»…), **Entró**, **Estado** y **Plazo** (● «Al día · hace 2 min · vence en 13 min»).
3. Si necesitas más contexto, abre la **Ficha** (2.4).
4. Toca **Confirmar** (o tecla **C** con la tarjeta enfocada).

**El sistema confirma:** la tarjeta pasa a **Pendientes**. Si el vecino pidió aviso, recibe «Revisado.
Esperando una patrulla disponible.».

**Si algo sale mal:**

- «No hay avisos por confirmar.» — la zona está vacía.
- «Ningún aviso coincide con los filtros.» — los filtros ocultan todo: toca **Limpiar filtros**.
- “Un incidente en estado «Pendiente» no puede pasar a «Pendiente».” — otra persona lo confirmó antes que
  tú (ver 2.9).
- «No tienes permiso para esta acción.» — pide el permiso a tu supervisor.

### 2.4 Abrir la ficha del incidente

**Qué es.** Todo lo que necesitas para decidir, en un diálogo.

**Pasos:** en la tarjeta toca **Ficha** (o el marcador en el mapa). Revisa:

- **Relato** — lo que contó quien avisó.
- **Protocolo** — qué hacer primero con este tipo de hecho (lo define el supervisor; el vecino nunca lo ve).
- **Antecedentes en la cuadra** — p. ej. «3 avisos anteriores a menos de 150 m en los últimos 12 meses».
- **Lo que agregó el vecino**, **Nota de cierre**, **Fotos** (con «Caras difuminadas» si corresponde).
- **Historial** — cada cambio de estado con su hora.

Cierra con la **×** o con **Esc**.

![Ficha del incidente 2026-000123: relato, protocolo, antecedentes en la cuadra, fotos e historial](../img/roles/operador/05-ficha-del-incidente.webp)

**El sistema confirma:** la ficha se abre y queda registrado en la bitácora que la abriste.

**Si algo sale mal:** «No se pudo cargar la ficha.» (red o servidor: vuelve a intentarlo). «Sin fotos
todavía. Los vecinos aún no pueden adjuntar fotos en la denuncia.» y «Sin avisos anteriores a menos de
150 m en los últimos 12 meses.» no son errores: no hay nada que mostrar.

**Posible mismo hecho.** Si la central encendió esta función, la ficha de un aviso abierto puede mostrar
la sección **Posible mismo hecho**: otros avisos del mismo tipo que entraron cerca y con poca diferencia
de tiempo, cada uno con su folio, su estado, su dirección y la hora en que entró. Es una sugerencia: el
sistema no une ni cierra nada. Con **Ver ficha** abres el otro aviso para comparar. Si no es el mismo
hecho, toca **No es el mismo hecho**: esa sugerencia no vuelve a aparecer y queda en el historial. Si sí
es el mismo hecho, sigue el procedimiento de siempre para un duplicado (ver 2.5).

### 2.5 Descartar un aviso con motivo

**Qué es.** Un aviso falso, duplicado o que no le corresponde a la central se descarta, siempre con
motivo. Queda en el histórico y en la bitácora.

**Pasos:**

1. En la tarjeta de **Por confirmar** toca **Descartar…** (tecla **D**).
2. En **Motivo** escribe por qué («Se guarda en el aviso y queda en la bitácora.»).
3. Toca **Descartar**. **Volver** cierra sin descartar.

![Diálogo «Descartar el aviso» con el motivo obligatorio](../img/roles/operador/06-descartar-el-aviso.webp)

**El sistema confirma:** el aviso sale de la cola como cancelado; el vecino ve «Cerrado sin despacho.»
con el motivo. Por eso el motivo tiene que estar escrito para que lo lea el vecino: sin nombres ni
datos de otras personas.

**Si algo sale mal:** «Motivo es obligatorio.» — escribe el motivo. «No tienes permiso para esta
acción.» — sin el permiso de descartar.

Descartar solo sirve para un aviso **por confirmar**. Un incidente ya confirmado solo lo puede
**cancelar un supervisor**: pídeselo.

### 2.6 Asignar la patrulla (sugerida y llegada estimada)

**Qué es.** Mandar la patrulla que llega antes. El sistema sugiere la más cercana **por ruta real** y
siempre te pide confirmar en un diálogo: un clic rápido nunca asigna a ciegas.

**Pasos:**

1. Mira antes el semáforo de carga (2.1).
2. En la tarjeta pendiente toca **Asignar patrulla…** (tecla **A**). También puedes llegar desde
   **Patrullas cercanas** o desde la ficha.
3. Mientras busca dice «Buscando patrullas cercanas…». En **Patrulla** aparecen las disponibles con
   distancia y minutos; la primera viene marcada como **Sugerida** (p. ej. «P-01 · Pedro Morales — 396 m ·
   menos de 1 min»). Debajo: «Distancias y tiempos por ruta real. La sugerencia es orientativa: puedes
   elegir cualquier patrulla.».
4. Elige otra con el mouse o con **1 · 2 · 3** si hace falta.
5. Toca **Asignar** (Enter).

![Asignar patrulla: la P-01 sugerida por ruta real y la lista de ocupadas con «Encolar en…»](../img/roles/operador/07-asignar-patrulla-sugerida.webp)

**El sistema confirma:** la tarjeta pasa a **En curso** con **Patrulla**, **Acuse** («Sin acuse del
teléfono» hasta que el teléfono lo reciba; luego «Entregado al teléfono hh:mm») y **Llegada** («Llega en
~N min»; «(aprox.)» si no hubo ruteo por calles). El teléfono de la patrulla suena y el vecino ve «Una
patrulla va en camino.».

![Tarjeta en curso: patrulla P-01, «Sin acuse del teléfono» y «Llega en ~1 min»](../img/roles/operador/08-tarjeta-en-curso.webp)

**Si algo sale mal:**

| Mensaje | Qué pasó y qué hacer |
|---|---|
| «No hay patrullas disponibles en este momento.» | Todas ocupadas o fuera de servicio: encola (2.7). |
| «No se pudieron cargar las patrullas.» | Error de red: vuelve a abrir el diálogo. |
| “El turno de P-01 no está disponible (estado actual: «En camino»).” | La patrulla se ocupó mientras decidías: el diálogo pasa a otra opción. |
| «Está fuera de servicio: elige otra patrulla.» | Esa patrulla salió de servicio. |
| «El turno no está abierto.» | El turno se cerró entre medio. |

### 2.7 Encolar en una patrulla ocupada (y sacarlo de la cola)

**Qué es.** Dejar un incidente esperando a una patrulla que está ocupada pero termina pronto. Lo recibe
sola al liberarse, y tú guardas la patrulla libre para lo urgente.

**Pasos:**

1. Abre **Asignar patrulla…**. En **Ocupadas** cada una dice en qué está y cuándo se libera, p. ej.
   «P-02 · ocupada en 2026-000114 · se libera en ~15 min · 1 en cola».
2. Toca **Encolar en P-02**.
3. Para deshacerlo, en la tarjeta toca **Sacar de la cola** (o asígnala a otra patrulla).

![Tarjeta de ruidos molestos «En cola de P-04 (1.º)» con «Sacar de la cola»](../img/roles/operador/09-en-cola-de-patrulla.webp)

**El sistema confirma:** la tarjeta dice «En cola de P-04 (1.º)». Cuando la P-04 resuelve lo que tiene,
el sistema le entrega solo el primero de su cola y la tarjeta pasa a **En curso**. En el teléfono, el
patrullero ve «Después de este tienes N en cola.».

**Si algo sale mal:**

- «El incidente … es un pánico de patrulla: un pánico no espera en fila, se despacha ya.» — un pánico
  nunca se encola.
- «Está disponible: asígnala directo a P-02.» — esa patrulla está libre: asígnala.
- «El incidente … ya está en la cola de P-02: sácalo de ahí antes de encolarlo en otra.»
- «El incidente … ya no está pendiente: sólo se encola un incidente que espera patrulla.»
- «El incidente … no está en ninguna cola.» — alguien ya lo sacó.

Si el turno de esa patrulla se cierra, sus incidentes encolados vuelven a esperar patrulla («salió de la
cola de P-01: el turno se cerró»).

### 2.8 Reasignar o desasignar

**Qué es.** Cambiar la patrulla de un incidente en curso, o devolverlo a **Pendientes**.

**Pasos:**

- **Reasignar:** en la tarjeta en curso toca **Reasignar…** → se abre «Reasignar patrulla» → elige la
  patrulla → **Asignar**.
- **Desasignar:** toca **Desasignar**: el incidente vuelve a **Pendientes** y la patrulla queda libre.

![La riña, reasignada a la P-01](../img/roles/operador/11-reasignada.webp)

**El sistema confirma:** la tarjeta muestra la patrulla nueva. Si la patrulla anterior intenta
«Aceptar» en su teléfono, la app le avisa que el incidente cambió de patrulla.

**Si algo sale mal:** «El incidente 2026-000010 cambió de patrulla mientras lo tenías abierto: vuelve a
cargarlo antes de …» — otra persona o el teléfono se adelantaron: revisa la tarjeta y vuelve a decidir.

**Sumar una patrulla de apoyo** (una segunda patrulla acompaña a la titular) **no se hace en la sala**:
se hace en el panel, ver 2.16.

### 2.9 Cuando otra persona se adelantó (franja ámbar)

**Qué es.** Si dos personas actúan sobre el mismo incidente a la vez, la segunda recibe una franja
ámbar con el motivo. Nada se rompe: la sala ya muestra el estado real.

**Pasos:**

1. Lee la franja: empieza con «Otra persona cambió este incidente antes que tú.» y sigue con el motivo
   (p. ej. “Un incidente en estado «Cancelado» no puede pasar a «Asignado».”). Si tenías un diálogo
   abierto, el mismo mensaje aparece dentro del diálogo.
2. Revisa la tarjeta: ya muestra el estado real.
3. Cierra con **Cerrar** o **Esc** (con un diálogo abierto, Esc cierra primero el diálogo).

![El supervisor canceló el comercio ambulante mientras la operadora lo asignaba: el diálogo y la franja ámbar lo explican](../img/roles/operador/10-otra-persona-se-adelanto.webp)

«No se pudo completar la acción.» es el mensaje genérico: vuelve a intentarlo; si se repite, avisa.

### 2.10 Atender las alertas de plazo (Por vencer / Vencido)

**Qué es.** Cada etapa tiene un plazo (el general de la central o el propio del tipo de incidente). La
sala avisa antes de que venza y cuando venció. En las tarjetas se ve en **Plazo**: ● «Al día», ▲ «Por
vencer» y ■ «Vencido · hace N min» (el color nunca va solo: siempre va el símbolo y la palabra).

**Pasos:**

1. Mira las **Alertas de la sala**: ▲ «Por vencer» (p. ej. «2026-000117 · Hurto · vence en 8 min») y ■
   «Vencido».
2. Toca **Ver** para ir a la tarjeta y actúa (confirma, asigna o encola).
3. Cuando lo tengas en tus manos, toca **Enterado** en el vencido. (**«Enterado» es solo del operador y del supervisor**, que son quienes despachan: la jefatura mira la sala pero no ve ese botón.)

**El sistema confirma:** «Por vencer» se retira solo a los 20 segundos. «Vencido» queda hasta que tocas
**Enterado**, y el título de la pestaña del navegador cuenta los vencidos sin «Enterado». Al abrir la
sala, el resumen **Al abrir** lista lo que ya venció (se cierra con **Cerrar**). El «Enterado» de un
vencido o de un pánico queda registrado.

**Si algo sale mal:** «Sigue sin atender · <folio · tipo> · vencido hace N min» es un recordatorio de un vencido
todavía abierto: atiéndelo.

### 2.11 Atender un pánico de patrulla

**Qué es.** Cuando un patrullero toca dos veces **PÁNICO** en su app, la sala muestra una franja roja fija
con alarma hasta que alguien toma el caso. El pánico entra como incidente de prioridad alta, ya asignado a
la propia patrulla.

**Pasos:**

1. Aparece **⚠ PÁNICO** con el folio y la dirección (o «SIN POSICIÓN CONOCIDA: ubícala por radio.»).
2. Toca **Ver 2026-000124**: la sala te lleva a la tarjeta «Pánico de patrulla».
3. Actúa según el protocolo: comunícate por radio y despacha apoyo.
4. Toca **Enterado**.

![Franja roja «⚠ PÁNICO 2026-000124» con «Ver» y «Enterado»; la tarjeta del pánico en En curso](../img/roles/operador/12-franja-de-panico.webp)

**El sistema confirma:** la franja de ese pánico se retira y el «Enterado» queda registrado. La tarjeta
sigue en curso hasta que la patrulla la cierre. Supervisores y jefatura también reciben el aviso. La
franja se ve aunque tengas un diálogo abierto. Un pánico nunca se encola.

### 2.12 Leer los avisos de territorio

**Qué es.** El sistema avisa cuando un móvil deja de reportar su posición, se queda detenido o cruza el
límite comunal.

**Pasos:**

1. Lee el aviso arriba de la sala: «Móvil P-01 lleva 20 min sin reportar posición», «Móvil P-01 lleva 20
   min detenido», «Móvil M-01 salió de la comuna» o «Móvil M-01 volvió a la comuna».
2. Comunícate por radio con la patrulla.
3. Ciérralo con **Cerrar**.

![Aviso de territorio: «Móvil M-01 salió de la comuna», con Cerrar](../img/roles/operador/13-aviso-de-territorio.webp)

**El sistema confirma:** el aviso desaparece al cerrarlo; si hay varios, se apilan. Los umbrales (20
minutos sin señal; 20 minutos sin alejarse más de 50 m, fuera de un incidente en el lugar) son puntos de
partida, no una política aprobada.

### 2.13 Resolver un incidente desde la sala

**Qué es.** Normalmente el incidente lo cierra **la patrulla** desde su teléfono, eligiendo cómo terminó.
Desde la sala puedes cerrarlo tú con una nota, usando si quieres una plantilla de cierre.

La tarjeta muestra **Resolver…** sólo cuando el incidente ya está «En sitio» (la patrulla llegó). Con uno
«Asignado» o «Aceptado» el botón no aparece:

- Si la patrulla te avisa por **radio** que ya llegó (no tiene app o no tiene señal), regístralo en el
  panel: **Incidentes** → **Aceptar** («Registrar que la patrulla acusó recibo») y luego **En sitio**
  («Registrar llegada al lugar»). Recién ahí puedes resolver (ver 2.16).
- Si el incidente hay que cerrarlo **sin que nadie llegue** (duplicado, lo atendió otra institución),
  no es «resolver»: pídele al **supervisor** que lo cancele con motivo.

**Pasos** (con el incidente **En sitio**):

1. En la tarjeta toca **Resolver…** (tecla **R**).
2. En «Resolver el incidente», si el tipo tiene plantillas, elige una en **Elegir plantilla…**: la **Nota
   de cierre** se precarga («Se cargó la plantilla: …») y la puedes editar.
3. Si quieres, elige **Cómo terminó** (opcional; si no, queda «Sin tipificar»). Si eliges **Derivado a otra
   unidad**, aparece **«Unidad a la que se derivó»** (obligatoria): elige Carabineros, Bomberos, SAMU, DIDECO,
   Tránsito municipal, Obras municipales u Otra unidad. Sin unidad el sistema avisa «Error:» y no deja
   resolver.
4. Escribe o ajusta la **Nota de cierre** («Opcional. Qué se hizo y cómo terminó.») y toca **Resolver**.

**El sistema confirma:** el incidente queda resuelto, la patrulla queda disponible (y recibe el siguiente
de su cola, si tiene) y el vecino ve «Atendido y cerrado.» y la pregunta de si se resolvió. Si derivaste,
la derivación queda **ligada al incidente**: en su ficha aparece una sección **«Derivado a»** con la unidad
y el motivo, y la jefatura la cuenta en sus reportes. Lo mismo ocurre cuando la patrulla deriva desde su
teléfono.

**Si algo sale mal:** «Sin plantillas para este tipo» (no hay plantillas activas: escribe la nota libre);
«No se pudo completar la acción. Vuelve a intentarlo.» (error del servidor).

### 2.14 Buscar, filtrar, atajos de teclado, modo noche y sonido

**Buscar y filtrar:**

1. Pulsa **/** o haz clic en el buscador: «Buscar: folio, tipo, dirección, patrulla, 23/09, 14:30…».
2. Filtra por prioridad (**Alta**, **Media**, **Baja**) y, en **Más filtros**, por «Origen», «Tipo», «Sólo
   vencidos», «Sólo pánicos» o «Sin ubicar».
3. En **Ordenar por** elige «Prioridad y vencidos», «Más antiguos primero», «Más recientes primero» o
   «Cercanía a una patrulla» («Cerca de»).
4. Quita todo con **Limpiar filtros (N)**. A la derecha, «Mostrando 9 de 9» te dice cuántos ves.

Con filtros puestos la sala avisa «Hay filtros puestos: los pánicos se muestran siempre, coincidan o
no.». Si ninguno coincide: «Ningún incidente coincide con los filtros.». Para ordenar por cercanía hace
falta al menos una patrulla con posición («Ninguna patrulla con posición»).

**Atajos de teclado** (toca **Ayuda** o la tecla **?** para verlos):

| Tecla | Acción |
|---|---|
| N | ir a la cola de avisos |
| C | confirmar |
| D | descartar |
| A | asignar |
| 1 · 2 · 3 | elegir patrulla en el diálogo, o cambiar de zona |
| R | resolver |
| / | buscar |
| F | pantalla completa |
| Esc | cerrar el diálogo o la franja |

(**X**, cancelar, es solo del supervisor.) Si usas lector de pantalla, apágalos con **Atajos de teclado:
activados**: «Los atajos están desactivados: ninguna tecla de esta lista actúa. Esc sigue cerrando
diálogos.».

**Modo noche y sonido:** en la barra, **Modo noche** oscurece la sala para el turno de noche y **Sonido
activado / Silenciado** apaga o prende la alarma. Estas preferencias (y la de los atajos) se guardan en
**ese navegador**: si cambias de computador, revísalas.

**Tema de la consola:** el selector **«Tema de la consola»** ofrece tres botones, **Automático** (sigue el
tema de tu computador), **Claro** y **Oscuro**; el elegido lleva una marca «✓». Se maneja con las flechas del
teclado. También se guarda por navegador. **Modo noche** solo atenúa más cuando el tema ya es oscuro.

![La barra superior de la sala con el selector «Tema de la consola»: Automático, Claro y Oscuro, con una marca «✓» en el elegido](../img/roles/operador/25-selector-de-tema.webp)

![La sala con el tema Oscuro elegido: fondo oscuro, texto claro y el mismo contraste en tarjetas y mapa](../img/roles/operador/26-sala-tema-oscuro.webp)

**La sala en el teléfono o en una pantalla angosta.** Bajo 1280 px la sala no cabe en tres columnas: arriba
aparecen las zonas **1 · Cola**, **2 · Tablero** y **3 · Mapa** como pestañas (o con las teclas 1, 2 y 3) y
la barra se compacta: queda lo importante a la vista (contadores y semáforo de carga) y el resto va en el
botón **Más**. Todo lo que haces en el computador lo puedes hacer desde el teléfono, con los botones de la
tarjeta; el sonido y la alarma de pánico funcionan igual si la pestaña está abierta.

![La sala en un teléfono: la barra compacta con los contadores y «Más», las pestañas «1 · Cola», «2 · Tablero» y «3 · Mapa», y las tarjetas de la cola](../img/roles/operador/20-sala-en-el-telefono.webp)

![La sala en el teléfono con la pestaña «3 · Mapa» elegida: el mapa con las patrullas y los incidentes](../img/roles/operador/21-sala-telefono-mapa.webp)

**Tiempo real.** La sala se mueve sola: una patrulla se desplaza, un aviso nuevo aparece, un pánico suena,
sin recargar. Si se cae la conexión en vivo, la barra lo dice con palabras («Sin conexión en vivo ·
actualizando cada 10 s») y la sala sigue actualizándose por consulta; un pánico que llegue en ese lapso
suena igual. Si la sesión expira dice «recarga la página».

![La sala en vivo con la sala cargada: la barra dice «En vivo» con la hora, los contadores y el semáforo de carga, y las tres zonas (cola, tablero y mapa)](../img/roles/operador/19-sala-en-vivo.webp)

**Modo demostración.** Si ves en la sala un botón **«Modo demostración»**, es una herramienta para
**mostrar** el sistema con datos ficticios marcados «[DEMO]»: te lleva a la **vista de demostración**, que reproduce solos cuatro guiones (la denuncia de un
vecino de punta a punta, el pánico de una patrulla, la ubicación del afectado y un procedimiento con foto y
cámara) con un rótulo por paso, **Pausar/Reanudar**,
**Siguiente paso**, **Guía en pantalla** y **Detener y limpiar** (borra todo lo de la demostración). **Nunca
está disponible en el sistema real de la central**: lo usan administración y supervisión en el ambiente de
capacitación. Si algún día aparece en producción, avisa al administrador. (Las capturas están en el
[manual del supervisor, 2.11 bis](supervisor.md#211-bis-lo-nuevo-de-la-sala-mapa-fotos-derivaciones-y-papelera).)


### 2.15 El mapa de la sala

**«Ver en el mapa».** En cada tarjeta de incidente que tiene ubicación, el botón **Mapa** («Ver en el mapa
2026-000123») vuela el mapa hasta ese incidente y lo destaca. En el teléfono, cambia a la pestaña **3 · Mapa** para ver el vuelo.

![La tarjeta de la riña 2026-000115 con su botón «Mapa» y, a la derecha, el mapa que voló hasta el incidente y lo destaca](../img/roles/operador/22-ver-en-el-mapa.webp)

Un aviso **sin ubicar** no tiene el botón **Mapa**: en su lugar la tarjeta trae el enlace **«Ubicar»**, que
abre la ficha del incidente en el panel, en la sección **«Dónde»** (se abre en **otra pestaña**, para no
cortar la sala), si puedes editar el incidente. El panel ya no tiene mapa propio: ahí fijas el punto con
la dirección, el callejero o la latitud y la longitud. Los avisos sin ubicar también están en la lista
**Sin ubicar** bajo el mapa.

![La sala con la tarjeta del 2026-000122 «Vehículo abandonado» con la marca «Sin ubicar» y, al lado, el enlace «Ubicar» (se abre en otra pestaña, en la ficha del panel); no tiene botón «Mapa»](../img/roles/operador/31-ubicar-un-aviso-sin-ubicar.webp)

**El mapa en una segunda pantalla.** Si la central tiene dos monitores, arriba del mapa toca **Mapa en otra
ventana**: se abre el mapa solo, a pantalla completa, para arrastrarlo al otro monitor. Es de **solo
lectura** y queda **sincronizado**: un clic en un marcador selecciona la tarjeta en la sala principal, que
sigue siendo la única que suena y avisa (la ventana del mapa no tiene sirena ni diálogos). En la sala,
mientras el mapa está afuera, aparece **«El mapa se está mostrando en otra ventana.»** con **Volver a
mostrar aquí**, y el espacio se lo quedan las columnas; también puedes tocar **Ocultar el mapa aquí**. La
ventana dice **En vivo**, **Conectando** o **Sin conexión en vivo** según su conexión.

![La sala con el aviso «El mapa se está mostrando en otra ventana.» y el botón «Volver a mostrar aquí»; las columnas se quedaron con el espacio del mapa](../img/roles/operador/23-mapa-en-otra-ventana.webp)

![La ventana del mapa en la segunda pantalla: solo el mapa, a pantalla completa, con su indicador de conexión en vivo](../img/roles/operador/24-ventana-del-mapa.webp)

- **En vivo** (la capa que usas tú): patrullas por estado e incidentes por prioridad. Arriba del mapa, el
  resumen de móviles; abajo, **Seguir a** un móvil (y «Mostrar sólo ese móvil»), la lista **Sin ubicar** y
  **Últimas 12 horas** con lo que pasó.
- **Leyenda del mapa** explica cada símbolo; **Maximizar** agranda el mapa; **Ocultar panel** lo esconde.
- El límite comunal va en rojo. Un móvil cuya última posición tiene más de 5 minutos se ve translúcido.
- Si falla: «No se pudo cargar el mapa. Revisa la conexión y vuelve a intentarlo.» con **Reintentar**.

Las capas **Recorrido**, **Calor** y **Cobertura** son de supervisión (ver el manual del supervisor).

### 2.16 En el panel: registrar llamadas, pedir ubicación, apoyo, acuse por radio y cierre con desenlace

#### Registrar un incidente que llegó por teléfono, radio u otro canal

1. En el panel entra a **Incidentes** y toca **Crear incidente**.
2. «Qué pasó»: **Tipo** (precarga la prioridad sugerida), **Canal de aviso** («Por dónde entró: no es el
   tipo de hecho.»), **Prioridad**, **Descripción**.
3. «Dónde»: escribe la **Dirección** y toca **Geocodificar** → aviso «La dirección sale a un servicio
   externo» → **Enviar y geocodificar**. O escribe **Latitud** y **Longitud** a mano.
4. «Quién avisa» (se guarda cifrado): **Nombre**, **Teléfono** («Necesario para enviarle el enlace de
   ubicación.») y **RUT**. Carga solo lo necesario para volver a contactar.
5. Guarda.

Confirma: el incidente entra como pendiente y aparece al instante en la sala. Al geocodificar: «Dirección
ubicada — Revisa el punto antes de despachar.» (o «Resultado APROXIMADO: confirma el punto antes de
despachar.»). Errores: «Escribe primero una dirección»; «No se encontró esa dirección — Carga las
coordenadas a mano o prueba con otra referencia.»; «Esa dirección quedó fuera de Graneros — …»; «Revisa tu
teléfono: escribe un celular como +56 9 1234 5678 o un fijo de 9 dígitos.»; «El campo RUT no es un
RUT/RUN válido.»; «El campo latitud es obligatorio cuando longitud está presente.».

Si no lograste la dirección, el incidente queda en la sala como **Sin ubicar**. Para eso está lo que sigue.

#### Pedir la ubicación al afectado (enlace de un solo uso)

**Qué es.** Un enlace personal que le mandas por WhatsApp o SMS a quien llamó, para que comparta dónde
está sin instalar nada.

1. En **Incidentes**, busca el folio. En la fila, abre el menú **Más** (⋮) y elige **Pedir
   ubicación**.
2. Lee el aviso «Generar enlace de ubicación — El enlace no se guarda: se muestra sólo esta vez. Mándaselo al
   afectado por WhatsApp o SMS.» y toca **Generar**.
3. Toca **Copiar enlace** en la notificación y envíalo.

![Generar enlace de ubicación: el aviso de que se muestra una sola vez](../img/roles/operador/14-pedir-ubicacion.webp)

![Notificación «Enlace generado — cópialo ahora» con el enlace](../img/roles/operador/15-enlace-generado.webp)

**El sistema confirma:** «Enlace generado — cópialo ahora» con la dirección completa. **Cópialo en ese
momento**: no se vuelve a mostrar. El enlace vence a los **15 minutos**. Cuando la persona lo usa, ve
«Ubicación recibida» y el incidente queda con su punto.

**Ojo:** la sala se entera sola de la ubicación nueva: la tarjeta deja de decir «Sin ubicar» sin recargar.
Si el enlace venció o la persona no pudo, genera otro.

#### Sumar o liberar una patrulla de apoyo

1. En **Incidentes**, en un incidente con patrulla titular, toca **Sumar apoyo**, elige la **Patrulla de
   apoyo** y toca **Sumar**.
2. Para soltarla: menú **⋮** → **Liberar apoyo** → elige → **Liberar**.

Confirma: «P-02 sumada de apoyo — Incidente 2026-000123.» y la columna «Apoyo» muestra «+1 apoyo». La
titular sigue a cargo y es la única que cierra. Errores: «No se pudo sumar la patrulla de apoyo — El
incidente … no tiene patrulla titular o ya está cerrado: primero se asigna, después se suma apoyo.»; «… El
turno de P-01 ya es la patrulla titular del incidente …»; «No se pudo liberar la patrulla de apoyo — El
turno de P-02 no está de apoyo en el incidente …».

#### Registrar por radio el acuse o la llegada

Si la patrulla avisa por radio: en el incidente asignado toca **Aceptar** («Registrar que la patrulla
acusó recibo») y, cuando llegue, **En sitio** («Registrar llegada al lugar»). El vecino ve «Una patrulla
está en el lugar.». Si el estado ya cambió: «No se pudo registrar el acuse / No se pudo registrar la
llegada — “Un incidente en estado «X» no puede pasar a «Y».”.

#### Resolver desde el panel con desenlace

1. Con el incidente **En sitio**, toca **Resolver**: se abre «Cerrar el incidente».
2. Elige **Desenlace**: «Resuelto en el lugar», «No se constató», «Falso aviso», «Derivado a otra unidad» o
   «No se pudo ubicar».
3. Si hay plantillas, elige en **Plantilla de cierre** (o «Sin plantilla»): precarga la nota. Las
   plantillas no llevan datos personales; si el caso los tiene, agrégalos tú.
4. Ajusta la **Nota de cierre** («Opcional, pero es lo que queda para el histórico.») y confirma.

A diferencia de la sala, el panel solo muestra **Resolver** cuando el incidente ya puede cerrarse. Error:
«No se pudo resolver el incidente — <motivo>».

#### Confirmar o descartar en lote

En **Incidentes**, pestaña **Por confirmar**, marca varios avisos y toca **Confirmar los seleccionados**
o **Descartar los seleccionados** (con motivo). Confirma «N avisos confirmados — Ya están en la cola de
despacho.» o «N avisos descartados — Cada uno quedó con su motivo en el histórico.». Si parte de la
selección ya había cambiado: «N de la selección ya no estaban por confirmar y se saltaron.».

#### Ver y adjuntar fotos del incidente

En la **ficha** (botón **Ficha**), la sección **Fotos** muestra cada foto con su origen: «Tomada por la
patrulla», «Enviada con la denuncia» (el vecino puede mandar hasta 3 con su aviso) o «Recibida por otro
canal». Toca una miniatura para abrir la **galería**: foto grande, «2 de 5», flechas ← → y **Esc** para cerrar
(vuelves a la ficha, no sales de ella). «Caras difuminadas» indica que el sistema las tapó; la foto sin
difuminar la ve solo el supervisor.

![La ficha del incidente 2026-000123 desplazada hasta «Fotos»: tres miniaturas de dibujos de demostración (una reja con el cerrojo forzado, un auto con patente y otra vista de la reja)](../img/roles/operador/27-ficha-con-fotos.webp)

![La galería de fotos abierta sobre la ficha: la foto grande, «2 de 3», las flechas para pasar de una a otra y el botón para cerrar](../img/roles/operador/28-galeria-de-fotos.webp)

Si el vecino te manda fotos por **WhatsApp, correo o en persona**, adjúntalas al incidente desde el panel:
**Incidentes → Editar → Adjuntar fotos**, elige hasta 3 (JPG, PNG o WEBP, 8 MB), escribe **Cómo llegó**
(solo el canal, sin teléfonos ni correos) y toca **Adjuntar**. Confirma «Se adjuntó 1 foto.» y quedan en la
sección **Fotos adjuntas** y en la sala como «Recibida por otro canal». Paso a paso:
[manual del administrador, 2.13](administrador.md#213-adjuntar-fotos-que-llegaron-por-otro-canal).

![Diálogo «Adjuntar fotos recibidas por otro canal»: el campo de fotos con la foto elegida, «Cómo llegó» con «WhatsApp del vecino» y el botón Adjuntar](../img/roles/operador/29-adjuntar-fotos-panel.webp)

![Aviso «Se adjuntó 1 foto.» y, en la ficha del incidente, la sección «Fotos adjuntas» con la miniatura, su origen, cómo llegó y quién la subió](../img/roles/operador/30-fotos-adjuntadas.webp)

### 2.17 Un aviso de cámara

**Qué es.** Si la Municipalidad encendió los eventos de cámaras, una detección de una cámara municipal
(merodeo, cruce de línea, estacionamiento…) entra sola a **Por confirmar**, con **Origen: Cámara**. Nadie
llamó: lo levantó el sistema. **Decide una persona**: tú.

**Pasos:**

1. Lee la tarjeta: qué cámara fue, qué detectó y a qué hora (p. ej. «[CAM-07 Plaza] Merodeo prolongado
   frente a local comercial»).
2. En el panel, en **Incidentes**, la fila trae la miniatura «Captura de <cámara>, <evento>, <hora>».
3. Si es una falsa alarma: **Descartar…** con motivo (2.5). Si se confirma: **Confirmar** (2.3) y asigna.

![Aviso de cámara 2026-000118 en Por confirmar, con Origen «Cámara»](../img/roles/operador/16-aviso-de-camara.webp)

La captura es evidencia **del aviso**, no del hecho: si se descarta se borra a los 7 días; si se confirma
se guarda más tiempo (180 días, pendiente de ratificar).

### 2.18 El mesón: recibir una solicitud de derechos ARCOP

**Qué es.** Un vecino pide ver, corregir, borrar, oponerse o llevarse sus datos (Ley 21.719). Tú la
**recibes** con la cédula en la mano; la **resuelve otra persona** (el supervisor): es separación de
funciones.

**Pasos:**

1. Si la persona no tiene su fecha de nacimiento acreditada, entra a **Acreditar edad (ARCOP)**: busca al
   denunciante («Buscar por RUT…»), escribe la **Fecha de nacimiento** y el **Documento con que se
   acreditó** y guarda. Confirma: «Fecha de nacimiento acreditada — Ya se puede recibir una solicitud ARCOP
   de esta persona.».
2. Entra a **Solicitudes ARCOP** y crea una nueva: **Titular de los datos**, **RUN leído de la cédula**
   («El de la cédula que el solicitante tiene en la mano, no el que dicta.»), **Quién ejerce el derecho**
   y, si no es el titular, el **Documento que acredita la representación**.
3. En «Qué pide»: **Derecho que ejerce** (Acceso, Rectificación, Supresión, Oposición, Portabilidad) y el
   **Detalle que dicta el ciudadano**. Guarda.

La solicitud queda «Recibida» con su plazo legal. Errores: «Ese denunciante ya no está en el registro»
(fue anonimizado); «Falta acreditar la fecha de nacimiento del titular» (haz el paso 1; los menores ejercen
por su representante legal).

### 2.19 La flota: móviles, combustible e inventario

- **Móviles** → crear: «Código» («Como lo nombra la radio: P-01, M-02.»), «Nombre», «Tipo» (Automóvil,
  Motocicleta, Bicicleta), «Patente», «Activo». La tabla muestra «Última posición», «Señal» (Al día /
  Retrasada / Sin señal) y «Batería». Un móvil inactivo no aparece para despachar pero conserva su
  historial.
- **Combustible** → crear: móvil, turno, litros, monto, odómetro y fecha de carga.
- **Inventario** → crear: código, nombre, categoría y estado (Bueno, Regular, Dañado, De baja).

Mantenciones y vencimientos de la flota no son del operador (los ve el supervisor y los gestiona la
jefatura).

### 2.20 Dejar la nota de traspaso de turno

**Qué es.** Lo que el turno siguiente tiene que saber (una calle a vigilar, un móvil en taller, un caso
pendiente). La nota muestra el texto y la hora, **nunca quién la escribió**, aunque queda registrado en la
bitácora con tu usuario.

**Pasos:**

1. En la sala, en **Nota de traspaso de turno**, abre **Escribir una novedad**.
2. En «Publicar una novedad nueva» escribe lo importante (hasta 2000 caracteres).
3. Toca **Publicar**.

![Nota de traspaso publicada: «Reja dañada en Los Aromos 245; vigilar el sector en la noche.»](../img/roles/operador/17-nota-de-traspaso.webp)

**El sistema confirma:** «Nota de traspaso publicada.». En los otros puestos aparece «Nueva novedad
publicada» y quien llega toca **Actualizar** para verla.

**Si algo sale mal:** «Escribe algo antes de publicar la novedad.» (texto vacío); «No se pudo publicar la
novedad.» (error del servidor: tu texto no se pierde, vuelve a intentarlo); «No se pudo cargar la
novedad.»; «Todavía no hay ninguna novedad publicada.» (no es error).

No escribas nombres ni datos de vecinos en la nota: la leen todos los turnos.

### 2.21 Revisar «Mi turno»

**Qué es.** Tu propio resumen de las **últimas 12 horas**: lo que despachaste, lo que cerraste y tu tiempo
medio de asignación. Es tuyo: no es un ranking.

**Pasos:** en el menú superior de la consola (**Sala · Mi turno · Escritorio**) toca **Mi turno** (o abre
`/consola/mi-turno`).

![Mi turno: Despachados, Cerrados, Tiempo medio de asignación, Avisos pendientes y las listas](../img/roles/operador/18-mi-turno.webp)

**El sistema confirma:** tarjetas **Despachados** («6 incidentes despachados a una patrulla.»),
**Cerrados** («1 incidente cerrado: 0 resueltos y 1 cancelado.»), **Tiempo medio de asignación** («Desde
que entró el incidente hasta la primera patrulla asignada…»), **Avisos pendientes**, y las listas «Lo que
despachaste», «Lo que cerraste» y «Avisos pendientes a tu cargo».

Estados vacíos: «Todavía no despachaste incidentes en este turno.», «Todavía no cerraste incidentes en
este turno.», «Sin datos — Todavía no hay despachos que se puedan medir en este turno.», «No tienes avisos
sin leer.».

### 2.22 La vista muro

Para la pantalla grande de la pared: abre **Muro** (`/consola/muro`). Muestra «Incidentes abiertos (N)»
con su plazo («vence en …» / «vencido hace …») y las patrullas en turno con su estado, en letra grande.
Si no caben, «y N más».

### 2.23 Cerrar sesión

En la consola toca **Salir** (arriba a la derecha); en el panel, el menú de tu usuario → cerrar sesión.
Vuelves a «Acceso al sistema». En un computador compartido, sal siempre al terminar el turno.

### 2.24 Instalar la sala en una pantalla de la sala de monitoreo

Para que la sala abra en una ventana propia, sin barra del navegador, instálala en el computador de la pantalla.
Sirve Chrome o Edge.

1. **Instalar** (en el computador de la pantalla):
   - entra a la sala (`/consola/sala`) con tu usuario;
   - en la barra de direcciones toca el ícono de instalar (un monitor con una flecha), o abre el menú ⋮ / … y elige
     «Instalar Sala de monitoreo…» (en Edge: «Aplicaciones → Instalar este sitio como aplicación»);
   - la sala queda con su propio ícono «Sala» en el escritorio y en el menú de inicio, y se abre en una ventana
     propia, a pantalla completa si el navegador lo permite.
2. **Primer ingreso:**
   - al abrir la app sin sesión ves «Acceso al sistema» dentro de la misma ventana;
   - escribe tu correo y tu contraseña;
   - te llega un **código de seis dígitos por correo**: escríbelo en «Verificar código» (el navegador puede
     ofrecértelo solo);
   - entras directo a la sala;
   - cada operador entra con SU cuenta: no se comparte la sesión de la pantalla.
3. **La pantalla no se apaga** mientras la sala está abierta y a la vista. Si la minimizas o cambias de ventana, el
   equipo vuelve a apagar la pantalla como siempre.
4. **La sesión:**
   - mientras la sala está abierta y a la vista, no se cierra por inactividad;
   - si cierras la ventana, la minimizas o se apaga el equipo, dura lo de siempre;
   - si vence, la sala muestra arriba «La sesión expiró. En unos segundos te llevamos a la pantalla de acceso…» y
     vuelve sola al ingreso;
   - entras con tu usuario y tu código y vuelves a la misma pantalla (la sala o el mapa de la segunda pantalla);
   - si se ve «Recarga la página y vuelve a entrar.», recarga con F5.
5. **Al dejar el puesto:** como la pantalla no se apaga ni se bloquea sola, bloquea el equipo (Windows: tecla
   Windows + L) o toca **Salir**. Al terminar el turno, sal siempre.
6. **La pantalla de la pared sin operador** sigue siendo la vista muro (2.22), no esta app.

## 3. Lo que el sistema hace solo y te afecta

- **Escala los avisos que nadie atendió** (cada 2 minutos). Si un aviso pasa su plazo, llega a la central
  el correo «Aviso sin atender · Folio 2026-000123» y, si sigue, «Sigue sin atenderse · Folio …» a
  supervisión y jefatura. Plazos por defecto: pánico 2 min, denuncia sin confirmar 15 min, asignado sin
  acuse 5 min, sin atender 10 min, segundo escalón 60 min (o el plazo propio del tipo). Son puntos de
  partida, no una política aprobada.
- **Entrega el siguiente de la cola**: cuando una patrulla resuelve, recibe sola el primero de su cola.
- **Avisa de patrullas sin señal, detenidas o fuera de la comuna** (2.12).
- **Cierra los turnos olvidados**: un turno abierto más de 16 horas se cierra solo como «Cerrado
  automáticamente».
- **Avisa al vecino** en cada cambio (si lo pidió): por correo y/o en su app, siempre sin detalles.
- **Si se cae la conexión en vivo**, la barra dice «Sin conexión en vivo · actualizando cada 10 s» y la
  sala se revisa sola cada 10 segundos, con «Última actualización: hh:mm:ss» y «(desactualizada)» si pasan
  más de 30 s. Si tampoco responde: «Sin conexión en vivo · no se pudo actualizar; se reintenta en N s»,
  con **Recargar estado**. Mientras tanto no se sabe quién más está en la sala. Lo que hagas igual queda
  guardado; al volver, la sala se pone al día sola. Si dice «La sesión expiró: recarga la página y vuelve a
  entrar.», recarga e ingresa de nuevo.
- **Borra y anonimiza por plazo** cada noche (Ley 21.719): rastro GPS 30 días, fotos 180 días, datos del
  denunciante 180 días después de cerrar, notas de traspaso y avisos por su plazo. Varios plazos están
  pendientes de ratificar por Asesoría Jurídica.

## 4. Privacidad y buenas prácticas (Ley 21.719)

- **Qué ves y qué no.** En la sala nunca ves quién denunció. En el panel, los datos «Quién avisa» se
  guardan cifrados y **abrir la ficha de un incidente con denunciante queda en la bitácora**, igual que
  abrir la ficha en la sala. Ábrela solo cuando la necesitas.
- **Geocodificar** envía **solo la dirección** a un servicio externo (OpenStreetMap, fuera de Chile), con
  aviso previo y registro de quién la envió. Nunca escribas nombres en el campo dirección.
- **Motivos, notas y plantillas**: el motivo de un descarte lo lee el vecino; la nota de traspaso la leen
  todos los turnos. Sin nombres, RUT ni datos de otras personas.
- **El enlace de ubicación** es personal y de un solo uso: mándalo solo al número de quien llamó.
- **Audio y fotos:** ves que un incidente tiene grabación («Hay grabación»), pero no la escuchas; las fotos
  las ves difuminadas si el difuminado está encendido. Escuchar o ver el original es del supervisor, con
  motivo.
- **Todo queda en la bitácora**: confirmar, descartar, asignar, encolar, reasignar, publicar una nota,
  marcar «Enterado». Trabaja siempre con tu propia cuenta y sal al terminar.

## 5. Preguntas frecuentes

**No veo el botón «Resolver…» en la tarjeta.** Solo aparece cuando el incidente está «En sitio». Espera el
«Llegué al lugar» de la patrulla o registra por radio **Aceptar** y **En sitio** en el panel, y luego
resuelve (2.13).

**¿Puedo cancelar un incidente duplicado que ya confirmé?** No. Descartar es solo para avisos por
confirmar. Pídele al supervisor que lo cancele con motivo.

**No hay patrullas disponibles. ¿Qué hago?** Encola el incidente en la patrulla ocupada que se libera
antes (2.7). Si el semáforo dice «Saturada», avisa a la jefatura para pedir refuerzo.

**Estaba asignando y apareció una franja ámbar.** Otra persona actuó antes sobre ese incidente. La
tarjeta ya muestra el estado real: ciérrala con **Cerrar** o **Esc** y decide de nuevo (2.9).

**Le mandé el enlace de ubicación a un vecino y la tarjeta sigue «Sin ubicar».** Espera unos segundos: la
tarjeta se actualiza sola, sin recargar. Si él no pudo o pasaron 15 minutos, genera un enlace nuevo.

**Perdí el enlace de ubicación antes de copiarlo.** No se puede recuperar (solo queda su huella). Genera
otro.

**¿Puedo encolar un pánico?** No: «un pánico no espera en fila, se despacha ya».

**La barra dice «Sin conexión en vivo».** La sala sigue funcionando y se revisa cada 10 segundos. Lo que
hagas se guarda. Si dice que la sesión expiró, recarga e ingresa de nuevo.

**¿Dónde sumo una patrulla de apoyo?** En el panel, en **Incidentes** → **Sumar apoyo**. La sala no lo
ofrece.

**Cambié de computador y no suena la alarma / se ve clara la sala.** Sonido, modo noche y atajos se
guardan por navegador: vuelve a activarlos en la barra.

**No me llegó el código de 6 dígitos.** Toca **Enviar otro código**. Si dice que no se pudo enviar, avisa
al administrador.

**¿El vecino ve qué patrulla va o dónde está?** No. Solo ve el estado en palabras («Una patrulla va en
camino.») y un rango de llegada.

## 6. Referencias

- **Video:** `curso-operador.mp4` (se distribuye aparte; 10:54). Capítulos: 02 Ingreso de funcionarios ·
  03 Apertura del turno y salida a la calle · 05 La sala recibe el aviso · 06 Asignar la patrulla · 07 En
  la calle: aceptar, llegar y resolver · 09 Variantes de despacho · 10 Pánico de una patrulla · 11 La
  central pide la ubicación al afectado · 12 Evento de cámara · 17b Traspaso del turno en la sala.
- **Reemplaza a:** [`operadores-cambios-fase4.md`](../operadores-cambios-fase4.md) (guía de cambios de la
  Fase 4), en lo que toca al operador.
- **Fuentes:** [`funcional/catalogo-tareas.md`](../funcional/catalogo-tareas.md) (ACC-01, OPE-01 a OPE-29,
  AUT-01 a AUT-09) y [`funcional/mapa-funcional.md`](../funcional/mapa-funcional.md) §11 (hallazgos 1, 2 y
  11). Capturas de `demo/salida/final/` (capítulos 02, 03, 05, 06, 09, 10, 11, 12, 16 y 17b).
