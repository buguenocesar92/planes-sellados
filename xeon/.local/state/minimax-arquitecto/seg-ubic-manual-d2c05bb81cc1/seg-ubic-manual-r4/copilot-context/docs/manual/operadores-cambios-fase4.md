> **Reemplazado por [`roles/operador.md`](roles/operador.md) y [`roles/supervisor.md`](roles/supervisor.md).** No uses este documento: se conserva solo como registro histórico (retirarlo es decisión pendiente). Era una guía de cambios, no un manual completo; los avisos de territorio que aquí «llegan pronto» ya están en la sala. El índice de los manuales vigentes está en [`roles/README.md`](roles/README.md).

# Qué cambió en la sala de operaciones

Guía corta para operadores y supervisores de la central. Léela antes de tu próximo turno.

## 1. Al iniciar sesión, cada uno llega a su pantalla

Ya no tienes que buscar dónde trabajar: el sistema te lleva solo.

1. Escribe tu usuario, tu clave y el código del segundo factor.
2. Según tu rol, llegas a:
   - **Operador y supervisor:** la sala de operaciones.
   - **Jefatura y administrador:** el panel de administración.
   - **Patrullero:** la app del teléfono. Nunca entra a la sala ni al panel, aunque tenga un enlace guardado.
3. Si eres operador y no tienes permiso para ver incidentes, llegas al panel. Pide el permiso a tu supervisor.

## 2. Encolar un incidente en una patrulla ocupada

Ahora puedes dejar un incidente esperando a una patrulla que está atendiendo otro.

1. Abre el incidente y pulsa **Asignar**.
2. En la lista aparecen también las patrullas ocupadas, por ejemplo: «P-02 · ocupada en 2026-000010 · se libera en ~12 min · 1 en cola».
3. Si esa patrulla es la indicada, pulsa **Encolar en P-02**.
4. La tarjeta del incidente dirá «En cola de P-02 (2.º)», con su lugar en la fila.
5. Cuando la patrulla termina lo que estaba haciendo, recibe sola el primer incidente de su cola.
6. Si cambias de idea, puedes sacarlo de la cola, asignarlo a otra patrulla o cancelarlo: sale de la cola en el acto.

Ten en cuenta:

- A una patrulla ocupada no se le asigna directo: solo se encola.
- A una patrulla disponible no se le encola: se le asigna directo. El sistema te lo recuerda.
- **Un pánico nunca se encola.** Se atiende de inmediato.

## 3. Aviso ámbar: otra persona se adelantó

Aparece una franja ámbar arriba de la sala cuando intentas hacer algo que otra persona de la central ya hizo un momento antes (por ejemplo, asignó o cerró el mismo incidente).

**Qué significa:** no perdiste nada ni rompiste nada. La sala ya muestra lo que hizo la otra persona.

1. Lee el mensaje de la franja.
2. Revisa la tarjeta del incidente: ya muestra su estado real.
3. Cierra el aviso de una de estas dos formas:
   - pulsa el botón **Cerrar** de la franja, o
   - presiona la tecla **Esc**.
4. Al cerrarla, vuelves a la cola de avisos.

Si tenías una ventana abierta (por ejemplo, la de asignar), **Esc cierra primero solo esa ventana**. La franja ámbar sigue a la vista hasta que la leas y la cierres.

## 4. El teléfono rechaza «aceptar» si la central reasignó

Si reasignas un incidente a otra patrulla, la primera ya no puede aceptarlo desde su teléfono, aunque lo tuviera en pantalla.

Lo que ve el patrullero:

1. Pulsa **Aceptar** en un incidente que ya no es suyo.
2. Su teléfono muestra un aviso urgente: el incidente cambió de patrulla antes de que lo aceptara.
3. Si no tenía señal, el aviso aparece cuando el teléfono vuelve a conectarse. Antes ese rechazo se perdía sin decir nada.

Lo que haces tú: si un patrullero te llama por ese aviso, confírmale por radio a qué incidente debe ir.

## 5. Las alertas de plazo ya no tapan la pantalla

Las alertas de plazo («Por vencer» y «Vencido») ahora ocupan su propia zona, arriba de la sala. **Empujan la pantalla hacia abajo en vez de quedar encima**, así nunca te tapan botones, filtros ni la franja ámbar.

1. Cada alerta dice su nivel en palabras y con una forma: ▲ Por vencer, ■ Vencido.
2. «Por vencer» se retira sola a los pocos segundos.
3. «Vencido» se queda hasta que pulses **Enterado**.
4. Si hay muchas, la zona tiene un alto máximo: desplázate dentro de ella para ver el resto.
5. El título de la pestaña del navegador cuenta los vencidos sin «Enterado», para que lo veas aunque estés en otra pestaña.

## 6. Pánico: la franja roja y «Enterado»

Cuando un patrullero activa el pánico, aparece una **franja roja** que dice ⚠ PÁNICO en lo más alto de la sala, con el folio y la dirección.

1. Pulsa **Ver** junto al folio: la sala te lleva a la tarjeta de ese incidente.
2. Atiende el pánico según el protocolo de la central.
3. Cuando ya lo tengas en tus manos, pulsa **Enterado**: la franja de ese pánico se retira.

La franja siempre queda a la vista, aunque tengas una ventana abierta.

## 7. La llegada estimada

En la columna «En curso», la tarjeta de cada incidente asignado muestra **«Llega en ~N min»**.

1. El cálculo usa las calles, desde la última posición del móvil, y se actualiza solo.
2. Si aparece **«(aprox.)»**, el cálculo por calles no estaba disponible y es solo una aproximación: tómalo con cuidado.
3. El vecino que consulta su aviso ve solo un rango («entre 5 y 10 min»). **Nunca ve dónde está la patrulla, qué móvil va ni quién va.** No se lo digas tú tampoco por teléfono.

## 8. Bandeja «Respuestas del vecino»

Es donde llegan las notas y comentarios que deja el vecino cuando se cierra su aviso.

- **Jefatura** ve la bandeja completa.
- **Supervisor** ve solo las respuestas en que el vecino dijo que **no** quedó conforme.
- **Operador y administrador técnico** no la ven.

Un «no» del vecino nunca reabre el caso solo: lo revisa el supervisor.

Este cambio está **pendiente de ratificar** por la dirección del proyecto. Si notas que te falta o te sobra algo en esta bandeja, avísale a tu jefatura.

## 9. Apagar los atajos de teclado

Si usas un lector de pantalla (NVDA, JAWS), sabes que en modo examen navegas apretando letras sueltas: «c» te lleva al próximo combo box, «r» al próximo radio, «x» a la próxima casilla, «f» al próximo campo de formulario. La sala usa esas mismas letras como atajos (confirmar, descartar, asignar, resolver, cancelar, pantalla completa), así que si los dejas activados, cada vez que navegas por letra disparas sin querer una acción de la sala.

Puedes apagarlos:

1. Presiona **?** para abrir la ayuda de atajos (o pulsa el botón de ayuda de la barra).
2. Arriba de la lista vas a ver el botón **«Atajos de teclado: activados»**.
3. Púlsalo: cambia a **«Atajos de teclado: desactivados»**.
4. Con los atajos apagados, ninguna letra ni el «1», «2» o «3» hacen nada. **Esc sigue cerrando diálogos y avisos**, porque no es un atajo de letra.
5. Vuelve a pulsar el botón cuando quieras reactivarlos.

Esta preferencia queda guardada en tu navegador, en este equipo: si trabajas desde otro computador o borras los datos del sitio, vuelve a quedar activada por defecto.

## 10. Asignar una patrulla con un clic

Antes tenías que abrir el modal «Asignar patrulla…» y elegir ahí, aunque ya habías visto la
patrulla en «Patrullas cercanas» o en el mapa. Ahora hay un atajo en los dos lugares.

**Desde «Patrullas cercanas» (dentro de la tarjeta):**

1. Abre la tarjeta del incidente y despliega «Patrullas cercanas».
2. Junto a cada patrulla de la lista aparece un botón **Asignar**.
3. Púlsalo: se abre el mismo modal de siempre, con esa patrulla ya elegida.
4. Confirma con **Asignar** dentro del modal, igual que siempre.

**Desde la ficha del incidente (la que abres con «Ficha» o al hacer clic en el marcador del mapa):**

1. Abre la ficha del incidente.
2. Al pie tienes el botón **Asignar patrulla…** (o **Reasignar…** si ya tiene una patrulla).
3. Se abre el mismo modal, con la patrulla sugerida ya elegida.
4. Confirma con **Asignar** dentro del modal.

Ten en cuenta:

- El clic rápido no asigna directo: siempre pasa por el modal, porque es el único lugar que
  confirma qué patrulla está disponible en ESE momento. Si la que elegiste ya se ocupó mientras
  tanto, el modal cae solo a otra opción disponible: nunca asigna a ciegas.
- Sólo lo ves si tienes permiso para despachar, y sólo en incidentes pendientes o en curso.

**Si algo falla:** si el botón «Asignar» no aparece en una fila, es porque ese incidente no admite
asignar en este momento (por ejemplo, ya está resuelto) o no tienes el permiso. Si el modal se
cierra con un error de «otra persona ya lo hizo», es el mismo aviso ámbar de la sección 3: revisa
la tarjeta, ya quedó con el estado real.

## 11. El semáforo de carga de la sala

Un indicador en la barra de arriba de la sala que te dice, de un vistazo, qué tan exigida está la
central en este momento: cuántos incidentes abiertos hay por cada patrulla disponible ahora mismo.

1. Míralo en la barra superior de `/consola/sala`: dice **«Carga: Normal»**, **«Carga: Exigida»**
   o **«Carga: Saturada»**, cada uno con su forma (● Normal, ▲ Exigida, ■ Saturada) además del
   color, para que se entienda sin depender del color.
2. Al lado tienes el detalle: por ejemplo «3 incidentes · 2 patrullas disponibles».
3. Se actualiza solo, con cada incidente nuevo, cada cierre y cada cambio de disponibilidad de una
   patrulla. No hace falta refrescar la página.
4. **«Saturada»** es tu señal para pedir refuerzo a Jefatura antes de que se acumulen los avisos
   vencidos: el semáforo no llama a nadie por ti, sólo te avisa que conviene hacerlo.

**Si algo falla:** el semáforo no decide ni bloquea nada — si lo ves en «Saturada» pero a tu
criterio la central está manejable, sigue trabajando normal y avísalo igual a tu supervisor para
que se revisen los umbrales.

## 12. La leyenda del mapa

Explica en palabras qué significa cada color, forma e ícono que ves dibujado en el mapa de la
sala, para que no tengas que adivinar ni preguntar.

1. En la esquina inferior izquierda del mapa hay un cuadro plegado que dice **«Leyenda del mapa»**.
2. Pulsa sobre él (o con teclado: Tab hasta llegar y Enter/Espacio) para desplegarlo.
3. Verás secciones según la capa del mapa que tengas activa: por ejemplo «Incidentes: color de
   prioridad», «Patrullas: estado», «Señales del incidente» (qué significa que un incidente
   «lata» o lleve una insignia de vencido), «Territorio» (el límite comunal), entre otras.
4. Vuelve a pulsar el resumen para plegarla.
5. Si la lista es larga, se desplaza dentro del propio cuadro: nunca tapa el mapa completo ni los
   controles de zoom o pantalla completa.

**Si algo falla:** si no ves la leyenda, revisa que estés mirando una capa que la tenga (no
aparece en las capas de calor ni cobertura, que se explican aparte en la barra del mapa).

## 13. Aviso de patrulla sin señal y de cruce del límite comunal (llega pronto)

Estas dos avisan primero al servidor y todavía no tienen pantalla en la sala. Cuando la tengan,
esta sección se actualiza con los pasos. Por ahora, esto es lo que hay que saber:

- **Patrulla que deja de reportar posición:** si una patrulla en turno no manda su GPS por más de
  20 minutos (el teléfono se apagó, se quedó sin batería o entró a una zona sin cobertura), el
  sistema ya lo detecta. Lo que falta es mostrarlo en la sala: por ahora, si sospechas que una
  patrulla perdió señal, revisa la tabla de vehículos o el mapa (ahí sí se ve, en gris, «sin
  señal») y comunícate por radio.
- **Patrulla que cruza el límite comunal:** el sistema ya sabe cuándo una patrulla en turno sale de
  Graneros. Todavía no hay un aviso en pantalla para la central; si necesitas confirmar que una
  patrulla salió de la comuna, comunícate por radio mientras se agrega la pantalla.

**Si algo falla:** si te llega un correo o una notificación mencionando alguno de estos dos avisos
antes de que aparezca en la sala, es esperable: la parte de servidor ya corre, la pantalla es lo
que falta.

## 14. Preguntas frecuentes para el vecino (a quién llamar)

El sitio público (el mismo donde el vecino denuncia un hecho) ahora tiene una página de
**Preguntas frecuentes** que explica a quién llamar según lo que está pasando: Seguridad
Municipal, Carabineros, la PDI, Bomberos o la ambulancia. Es para el vecino, pero conviene que la
conozcas porque te van a preguntar por ella.

1. El vecino la encuentra en el sitio público, en la sección de preguntas frecuentes.
2. Ahí ve los cuatro teléfonos de siempre (133 Carabineros, 134 PDI, 132 Bomberos, 131 SAMU) y una
   lista de preguntas plegables: cuándo es una emergencia en curso, qué atiende Seguridad
   Municipal, cuándo corresponde Carabineros, la PDI o Bomberos, etc.
3. La página está marcada como **borrador**: algunas respuestas dicen **[POR CONFIRMAR]** porque
   todavía las tiene que validar la Dirección de Seguridad Pública. No es un error si ves ese
   aviso: es a propósito, para no inventar una respuesta que no está confirmada.
4. Desde ahí el vecino también puede ir a «consultar su aviso con el folio», si ya denunció antes.

**Si algo falla:** si un vecino te dice que la página no resuelve su duda, recuérdale que
Seguridad Municipal no reemplaza a Carabineros, la PDI, Bomberos ni la ambulancia — cada uno
atiende algo distinto — y que ante una emergencia en curso llame primero al número que
corresponda, no que espere a escribir un aviso.

## 15. Elegir el tema en la app del teléfono (claro, oscuro o automático)

Si eres patrullero, la app del teléfono (la que usas en tu turno) tiene un selector de tema en su
cabecera, con tres opciones: **Automático**, **Claro** y **Oscuro**.

1. Toca la opción que quieras. Se aplica al instante, sin recargar nada.
2. Puedes moverte entre las tres opciones con las flechas del teclado (si usas uno conectado) o
   con Home/End para saltar directo a la primera o la última.
3. **Automático** sigue el ajuste de tu teléfono: si tu teléfono está en modo oscuro, la app se ve
   oscura, y cambia sola si tú cambias el ajuste del teléfono.
4. El tema que elegiste se recuerda mientras tengas la sesión abierta en ese teléfono. Al **salir**
   de tu turno, esa preferencia se borra junto con el resto de tus datos locales, como corresponde
   con la Ley 21.719: al volver a entrar, la app parte de nuevo en «Automático».

**Si algo falla:** si el botón no responde al tacto, revisa que no estés con el teclado físico
enfocado en otro campo; si el problema sigue, avísalo para revisar la app instalada (versión del
APK).

## ¿Dudas?

Presiona **?** dentro de la sala para ver todos los atajos de teclado. Para cualquier otra duda, habla con tu supervisor.
