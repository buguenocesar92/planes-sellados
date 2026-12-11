# Límites de intentos de acceso

Decisión de César del 25 de noviembre de 2026: **30 intentos por minuto por IP** y **5 intentos
FALLIDOS cada 15 minutos por cuenta**, parametrizados por `.env`, en todas las puertas de acceso.
La implementación es una sola pieza, `App\Support\Seguridad\LimiteDeIntentos`, que usan las cinco
puertas; el tope por IP lo cobra el middleware `App\Http\Middleware\LimitarIntentosPorOrigen`.

## Las cinco puertas

| Puerta | Cupo por IP (todo intento) | Cupo de fallos por cuenta | Qué cuenta como fallo | Qué ve la persona al topar |
|---|---|---|---|---|
| `POST /login` (ingreso web) | Sí | Sí | Credenciales que no calzan: cuenta inexistente, desvinculada o clave mala | Vuelve a `/login` con el aviso en rojo (`role="alert"`) |
| Ingreso del panel (`/admin/login`) | Sí | Sí | Credenciales que no calzan, formulario que no valida, cuenta sin acceso al panel | Notificación de Filament con el aviso |
| `POST /api/terreno/token` (app de terreno) | Sí | Sí | Credenciales que no calzan: cuenta inexistente, desvinculada, sin el rol de terreno o clave mala | `429` en JSON (abajo) con `Retry-After` |
| `POST /olvide-contrasena` | Sí | **No**: cupo propio de 5 solicitudes cada 15 min por cuenta, exista o no, y 3 correos por hora | Toda solicitud que pasa la validación (no lleva credencial) | Vuelve a `/olvide-contrasena` con el aviso |
| `POST /restablecer-contrasena` | Sí | Sí | Testigo inválido o cuenta inexistente (los dos se tratan igual) | Vuelve a `/olvide-contrasena` con el aviso; la contraseña **no** se cambia |

El aviso es el mismo para los dos frenos y en todas las puertas:

> Demasiados intentos. Por seguridad, espera N minutos antes de volver a intentarlo.

(«1 minuto» en singular; N son los segundos que faltan, redondeados hacia arriba a minutos.)

La app de terreno recibe:

```json
{"message": "Demasiados intentos. Por seguridad, espera 15 minutos antes de volver a intentarlo.", "codigo_de_error": "demasiados_intentos"}
```

con estado `429` y la cabecera `Retry-After` en segundos.

`POST /olvide-contrasena` tiene, además del tope por IP, dos topes por cuenta:

- un **cupo propio de solicitudes**: `SEGURIDAD_FALLOS_POR_CUENTA` (5) solicitudes cada
  `SEGURIDAD_FALLOS_POR_CUENTA_MINUTOS` (15) por dirección, exista o no la cuenta. Cuenta toda
  solicitud que pasa la validación y nunca se devuelve. Se mira antes de pedir el correo: la
  solicitud frenada no llega al envío, no gasta el tope de correos y espera 200 ms (el mismo piso
  del ingreso), no los 800 ms de una solicitud normal: la respuesta es la misma con y sin cuenta y
  no hay trabajo que dependa de la cuenta que tapar, y pagar 800 ms por cada solicitud frenada
  dejaría trabajadores retenidos sin tope. Sin este cupo, desde muchas IP se podía pedir sin freno
  por cuenta el correo de una dirección (sobre todo de una inexistente, a la que nunca se le cobra
  correo), con 800 ms de trabajador retenido por solicitud;
- el tope de **3 correos por hora por cuenta** (`SEGURIDAD_RECUPERACIONES_POR_HORA`,
  `TopeDeRecuperacion`), que no cambia.

Ninguno de los dos consulta ni alimenta el cupo de fallos del ingreso: es un contador aparte, así
que pedir el correo de recuperación no bloquea la cuenta, y una cuenta bloqueada puede seguir
pidiendo su enlace. Con el mismo riesgo aceptado: un tercero que conozca el correo puede dejarlo 15
minutos sin poder pedir el enlace.

Un envío que no pasa la validación del formulario (correo mal escrito, campos que faltan) no llega a
comprobar ninguna clave: sólo gasta el cupo por IP. En el panel la validación del formulario sí
cuenta como fallo, como ya ocurría.

## Variables de entorno

| Variable | Por omisión | Qué controla |
|---|---|---|
| `SEGURIDAD_INTENTOS_POR_IP` | `30` | Intentos (aciertos y fallos) por red de origen en cada ventana |
| `SEGURIDAD_INTENTOS_POR_IP_MINUTOS` | `1` | Duración de la ventana por IP, en minutos |
| `SEGURIDAD_FALLOS_POR_CUENTA` | `5` | Intentos FALLIDOS por cuenta en cada ventana |
| `SEGURIDAD_FALLOS_POR_CUENTA_MINUTOS` | `15` | Duración de la ventana por cuenta, en minutos |
| `SEGURIDAD_FALLOS_POR_CUENTA_POR_DIA` | `0` | Tope opcional de fallos por cuenta en 24 h; `0` = apagado |

Vacías valen como ausentes (el valor por omisión). Un `0` en las cuatro primeras vale `1`.

`SEGURIDAD_LIMITAR_INTENTOS` gobierna **sólo el tope por IP**: se apaga sola en local y en testing,
porque la batería E2E entra y sale decenas de veces desde una sola IP. El tope por cuenta rige
siempre, en todos los entornos.

Las variables viejas `SEGURIDAD_INTENTOS_POR_CUENTA`, `SEGURIDAD_INTENTOS_POR_ORIGEN` y
`SEGURIDAD_INTENTOS_POR_CUENTA_POR_DIA` **ya no se leen** y se pueden borrar del `.env` de
producción. Los nombres nuevos son distintos a propósito: un `SEGURIDAD_INTENTOS_POR_ORIGEN=20`
heredado no cambia el tope por IP.

Un cambio de valor en el `.env` rige al recargar la configuración (`php artisan config:cache` y
reinicio de Octane); no hace falta un despliegue nuevo.

## La IP: redes, NAT y CGNAT

- Una IPv4 cuenta tal cual. Una **IPv6 cuenta por su /64**, que es lo mínimo que recibe un cliente:
  contarla por dirección le daba a una sola conexión 2^64 cupos. Una IPv4 escrita como IPv6 mapeada
  (`::ffff:a.b.c.d`) es la misma IPv4.
- Toda la Municipalidad sale a internet por la misma NAT, y los teléfonos de terreno por el CGNAT de
  la operadora. 30 intentos por minuto por red cubren una oficina de 20 personas entrando a la vez,
  con sus errores de tipeo; lo prueba `tests/Feature/LimitesEnLasPuertasTest.php` en las tres puertas
  de ingreso.

## Riesgo aceptado (César, 25-nov-2026)

**Cualquiera que conozca un correo puede bloquear esa cuenta 15 minutos en TODAS las puertas** con
5 intentos fallidos, desde cualquier IP. El bloqueo se libera solo al cumplirse la ventana, que es
**fija desde el primer fallo**: insistir durante el bloqueo no la alarga. No hay comando de
desbloqueo.

Contrapartida de la ventana fija: en el borde entre dos ventanas caben hasta 10 intentos seguidos
(los 5 últimos de una y los 5 primeros de la siguiente).

## Sin tope diario por omisión

Antes regían 50 fallos por cuenta al día. Con 5 cada 15 minutos y sin tope diario, el techo teórico
pasa a **480 fallos por cuenta y día**. `SEGURIDAD_FALLOS_POR_CUENTA_POR_DIA` lo enciende sin
redeploy, a costa de que el bloqueo que un tercero puede provocar dure hasta 24 horas en vez de 15
minutos. Por eso no viene encendido.

## Por qué funciona así

- **El acierto no limpia los fallos.** Cada intento reserva un fallo ANTES de comprobar la clave y,
  si la clave calza, devuelve sólo esa reserva. Si el acierto borrara el contador, quien ataca una
  cuenta vería que su cupo «vuelve» cada vez que la dueña entra, y contra una cuenta inexistente eso
  no pasa nunca: un oráculo de qué correos tienen cuenta.
- **La reserva es atómica.** En Redis el contador, su vencimiento y su temporizador se actualizan en
  una sola operación del servidor (un script). `RateLimiter::increment()` de Laravel no es atómico
  frente a otros procesos: en una ráfaga de 20 peticiones simultáneas dejaba comprobar 9 claves en
  vez de 5 (`tests/Feature/RafagaDeIntentosTest.php`).
- **El freno no dice si la cuenta existe.** Se decide antes de mirar las credenciales, con la misma
  respuesta (código, texto y `Retry-After`) exista o no la cuenta, y la rama frenada espera el mismo
  piso de tiempo que el rechazo normal de su puerta (0,2 s en web, panel y terreno; 0,8 s en el
  restablecimiento). El rechazo normal paga además el bcrypt y el frenado no, a propósito: quemar un
  bcrypt por cada petición frenada sería regalar CPU a quien ataca, y el freno es igual con cuenta y
  sin ella.
- Las llaves de la caché no llevan el correo ni la IP en claro: la cuenta va por su huella con clave
  y la red por su SHA-1.

## Lo que esto NO resuelve

**La saturación del despacho y de los trabajadores de Octane.** Los topes son por red y por cuenta,
y sólo en las puertas de acceso. Una red de muchas IP que va rotando cuentas sigue gastando CPU
(cada rechazo cuesta un bcrypt) y nada de esto limita la carga del despacho ni de la API de terreno
ya autenticada. La propuesta de un tope por concurrencia (propuesta 2) quedó descartada por César y
no se publica; queda pendiente medirlo con la prueba de carga (decisión 5).

## Fuera de alcance

El segundo factor (`/verificar-mfa` y el de terreno), el ingreso con huella del APK y el portal del
vecino tienen sus propios contadores y no cambian con esto.

## Qué queda en la bitácora cuando se rechaza

Los rechazos del canal de cámaras y las credenciales rechazadas del ingreso se anotan en la bitácora
(`activity_log`, canal `seguridad`), pero no una fila por petición: se agregan por ventana fija de un
minuto. Nada se deja de contar (Ley 21.719): se agrega, no se elimina.

- **El primer rechazo del minuto** deja su fila de siempre, en el acto («Intento rechazado en el
  canal de cámaras» o «Credenciales rechazadas»).
- **Del segundo en adelante** hay UNA fila por minuto con la misma descripción más «(agregado por
  ventana)». En cámaras se agrupa por IP; en los ingresos, por IP y también por cuenta, para que un
  barrido contra una cuenta repartido en muchas IP se vea como uno solo.
- **El conteo exacto** lo fija un trabajo de la cola `default` cuando el minuto termina. Mientras
  tanto la fila lleva un mínimo, que sube a 2, 4, 8, 16…: nunca dice más que lo real.
- Ni el correo probado ni la IP quedan en claro en la bitácora, en la caché ni en la cola. La fila
  agrupada por cuenta no guarda el correo, su huella ni la huella de una IP (junta muchas).

Cómo leer una fila agregada (sus propiedades):

- `agrupado_por`: `ip` o `cuenta`.
- `conteo`: los rechazos de ese minuto, incluido el primero.
- `ventana_desde` y `ventana_segundos`: cuándo empezó el minuto y cuánto dura (60).
- `estado`: `abierta` (el minuto sigue o el cierre aún no corre: el conteo es un mínimo), `cerrada`
  (conteo exacto) o `cerrada_sin_contador` (la caché se vació antes del cierre: el conteo quedó como
  mínimo, no se inventa un número).

Si la caché falla al contar, se vuelve a una fila por rechazo antes que perder el rastro.

El registro de un descarte de audio de la app de terreno (`audio/descartado`) sigue dejando una fila
por descarte —es evidencia, no ruido— y tiene tope propio: 20 por minuto y 200 por hora por
patrullero.
