# Avisos multicanal en tiempo real

Diseño validado el 2026-08-27. Sistema: **seguridad-graneros** (CAD de la
Dirección de Seguridad Pública).

## El problema

Hoy el sistema sabe cosas urgentes y no se las dice a nadie. Una denuncia
ciudadana entra al tablero y **nadie se entera hasta que alguien recarga la
página**; un incidente despachado le aparece al patrullero en pantalla, pero si
el teléfono está en el bolsillo no lo ve; y no hay ningún camino de respaldo
cuando el aviso en pantalla no alcanza.

Este trabajo cubre cuatro hechos, por tres canales, con una regla común.

## Qué se avisa y a quién

| Hecho | Quién lo recibe | Urgencia | Escala a correo |
|---|---|---|---|
| Pánico de un patrullero | Operadores + supervisores | crítica | 2 min → supervisor |
| Denuncia ciudadana nueva | Operadores de turno | normal | 15 min → supervisor |
| Incidente asignado | Solo ese patrullero (APK) | crítica | 5 min sin aceptar → central |
| Incidente sin atender | Operadores + supervisor | normal | 10 min sin asignar |

Los plazos viven en `config/avisos.php`, ajustables sin desplegar.

## Arquitectura

**La decisión, separada del envío.** `app/Avisos/PoliticaDeAvisos.php` no tiene
dependencias: recibe un hecho (qué es, cuándo ocurrió, en qué estado está) y
devuelve quiénes lo reciben, con qué urgencia y a los cuántos minutos escala. Se
prueba sola, sin base de datos ni correo — mismo patrón que
`App\Support\RespaldoConfigurado` y que los módulos puros de
`resources/app-terreno/`.

**El envío, estándar.** Cuatro Notifications de Laravel (`PanicoRecibido`,
`DenunciaSinConfirmar`, `IncidenteAsignado`, `IncidenteSinAtender`), todas
`ShouldQueue`, con `via()` = `['database', 'broadcast']`. **Ninguna manda correo
directo**: el correo es siempre escalamiento.

**El escalamiento, un trabajo diferido.** Al ocurrir el hecho se encola
`EscalarSiNadieAtendio` con el retraso que dijo la política. Al vencer, **relee
el estado actual** y vuelve a consultar la MISMA política: si ya fue atendido,
no manda nada y lo registra; si no, sale el correo.

Por qué la política va afuera y no dentro de `via()`: el escalamiento obliga a
decidir dos veces —al ocurrir el hecho y al vencer el plazo—. Con la política
separada, las dos decisiones usan el mismo código. Repartida en cuatro `via()`,
el criterio habría que duplicarlo en el trabajo diferido, y ahí es donde las dos
copias se desincronizan sin que nada falle a la vista.

**Qué cuenta como «atendido»** se define por tipo, en un solo lugar:

- Pánico: un operador lo reconoce.
- Denuncia nueva: alguien la confirma o la descarta.
- Incidente asignado: el patrullero lo acepta.
- Incidente sin atender: se le asigna una patrulla.

## El evento que falta

`app/Events/` tiene `IncidenteAsignado`, `IncidenteCambioEstado` y
`VehiculoActualizoPosicion`. **No existe ningún evento para cuando NACE un
incidente.** Esa es la causa raíz de que una denuncia ciudadana no se anuncie —y,
de paso, de que no aparezca sola en el mapa—.

Este trabajo crea `IncidenteCreado`. Lo consume la notificación; el ciclo 2 (mapa)
lo consumirá para pintar el incidente en vivo.

## Los canales

### Panel

Se activa la campana de Filament con `databaseNotifications()` —hoy está
apagada—. La tarjeta muestra tipo, folio, prioridad y dirección, con un botón que
abre **directo el incidente**, no la lista.

### Sonido

Módulo propio `resources/js/avisos-sonido.js`, probable sin navegador.

- El navegador **bloquea el audio hasta que hay una interacción**. Sin resolverlo,
  el primer aviso del turno no suena y nadie sabe por qué. Se pide el desbloqueo
  al entrar y se muestra si el sonido está armado.
- Pánico: tono propio, repitiendo hasta que alguien lo reconoce con un clic.
  Resto: tono corto, una vez. Que todo suene igual enseña a ignorarlo.
- Silenciar por turno, **con un aviso visible permanente** mientras esté
  silenciado: un silencio invisible es como mueren estos sistemas.
- El sonido nunca es el único portador: la campana y la tarjeta dicen lo mismo
  (WCAG 2.2 AA).

### APK

El APK **ya** tiene WebSocket (`resources/app-terreno/tiempo-real.js`, escuchando
`turno.{id}`) y **ya** usa `LocalNotifications`. Falta unirlos: al llegar
`.incidente.asignado`, emitir la notificación local con folio, tipo y dirección, y
un `extra` con el id; al tocarla, abrir esa pantalla.

**Riesgo declarado, a medir antes de construir sobre él.** El GPS sobrevive al
segundo plano porque corre en un servicio nativo
(`BackgroundGeolocationService.java`), **fuera del WebView**. El WebSocket vive
dentro del WebView, y Android estrangula el JavaScript en segundo plano. Que el
GPS aguante NO implica que el WebSocket aguante: son capas distintas.

Se mide en el emulador (ya montado): app al fondo, despacho desde el panel, ver si
llega. Si no aguanta, el plan B es extender `UbicacionDeFondoPlugin.java` —el
plugin nativo que ya existe en este repo— para que el servicio emita la
notificación. `@capacitor/background-runner` es la alternativa, y su API se
verifica con Context7 antes de proponerla en firme.

### Correo

Solo escalamiento, con el contenido mínimo y el enlace.

**Hoy no sale de verdad**: el servidor tiene `MAIL_MAILER=log` hasta que se carguen
las credenciales de Microsoft Graph (punto B2 de
`~/Dev/QUE_FALTA_SEGURIDAD_GRANEROS.md`). Se construye y se prueba igual.

## Privacidad (Ley 21.719)

La notificación y el correo llevan **lo mínimo para pintar la tarjeta**: folio,
tipo, prioridad, dirección, enlace. **RUT y teléfono del denunciante no viajan** —
quien atiende los ve entrando al incidente, donde queda registrado quién consultó.

Las notificaciones acumulan datos personales, así que se purgan con el mismo
comando nocturno que ya limpia el resto del sistema.

## Errores

- **Reverb caído:** la notificación igual queda en base y la campana la muestra al
  recargar. Se pierde el aviso en vivo, no el aviso.
- **Correo falla:** la cola reintenta; queda en `failed_jobs`. Nunca se descarta en
  silencio.
- **El trabajador de colas no corre:** no sale nada. El chequeo de salud tiene que
  incluir «¿la cola está viva?», o el sistema se queda mudo sin avisar que lo está.

## Pruebas

- La política: sola, sin base de datos.
- El escalamiento: con el reloj congelado —se dispara el hecho, se adelanta el
  reloj, sale el correo— y el caso inverso: **no** sale si alguien atendió.
- El sonido: prueba de navegador; el audio queda armado y el pánico repite.
- El APK: en el emulador.

## Fuera de alcance

FCM, iOS, SMS y WhatsApp. El escalamiento es de un solo salto —a supervisor—, no
una cadena por jerarquía.

## Ciclo 2: el mapa en vivo (spec aparte)

No entra acá, pero queda anotado para no perderlo. Lo que hoy **ya funciona**:
iconos SVG por tipo de vehículo, incidentes como rombo (forma distinta al móvil, a
propósito, para no depender del color), y tiempo real de posición, asignación y
cambio de estado.

Lo que falta:

1. **Los móviles se teletransportan**: hoy es `setLngLat()` seco. Interpolar entre
   posiciones es lo que convierte puntos en patrullas moviéndose. El cambio con más
   impacto visual.
2. **No hay rumbo**: rotar el icono según la dirección, calculada de dos posiciones
   consecutivas, sin dato nuevo del servidor.
3. **El color del incidente es por estado, no por urgencia.**
4. **Un incidente nuevo no aparece solo** — lo resuelve `IncidenteCreado`, que crea
   este ciclo.
5. **Una posición vieja no se ve vieja.** Si la señal se cortó hace diez minutos,
   ese punto miente: el operador cree saber dónde está la patrulla y no lo sabe. Es
   el mismo problema que el indicador de conexión de la app de terreno, visto desde
   el otro lado.
