# Aviso: patrulla en turno sin reportar posición

Fecha: 2026-09-27 · Backlog ítem 16 (`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:68`).
Solo la parte de SERVIDOR — la interfaz de la sala queda anotada en `docs/PENDIENTE.md`.

## Qué existe ya (para no duplicar)

`EstadoDeSenal` (`app/Enums/EstadoDeSenal.php`) ya deriva, desde `vehiculos.ultima_actualizacion`,
si la señal de un móvil está «al día» (<2 min), «retrasada» (2–15 min) o «sin señal» (≥15 min), y
`Vehiculo::senalHaceSegundos()`/`estadoDeSenal()` lo exponen. Se muestra hoy en la tabla de
vehículos del panel (`VehiculosTable`) y en el mapa operativo (`MapaOperativo`, `OpcionesDeDespacho`)
como badge/color, y una patrulla «sin señal» queda fuera de la sugerencia de despacho.

Lo que **no existe**: nada avisa proactivamente a la central. Hoy alguien tiene que estar mirando
la tabla o el mapa y notar el badge para darse cuenta de que una patrulla dejó de reportar. El ítem
16 pide exactamente eso — un empujón activo, no un indicador pasivo — así que no está cubierto.

Este ítem trae dos variantes; se implementa solo la primera:

- **«Sin reportar posición hace N min»**: la app de terreno dejó de mandar el GPS (teléfono
  apagado, sin batería, offline). Es la más segura de implementar: un umbral sobre un dato que ya
  existe (`ultima_actualizacion`), sin heurística de movimiento.
- **«Detenida hace N min»** (con posición, pero sin moverse): requeriría comparar posiciones
  sucesivas y un radio de tolerancia (el GPS no es exacto ni en reposo). Sólo tendría sentido
  cuando la patrulla no está en sitio atendiendo un incidente a propósito. **No se implementa en
  esta tarea** — queda anotada como pendiente en `docs/PENDIENTE.md` junto con la interfaz.

## Por qué

Una patrulla que deja de reportar puede ser una falla de teléfono o puede ser una patrulla con un
problema real (agresión, accidente, zona sin cobertura). Hoy la central se entera solo si alguien
mira la pantalla en el momento justo. El aviso proactivo es lo que convierte un dato que ya se
calculaba (F4-36) en una acción de la central.

## Umbral y por qué no reutiliza `SIN_SENAL_DESDE_S`

`EstadoDeSenal::SIN_SENAL_DESDE_S` (900 s = 15 min) decide un COLOR en una tabla que sólo se ve si
alguien la mira. Avisar a la central con ese mismo umbral saldría demasiado seguido — un túnel
largo o un subterráneo ya lo cruza — y una central que recibe avisos frecuentes por corte de señal
deja de leerlos, que es el mismo problema que `EscalarSiNadieAtendio` documenta para los avisos sin
segundo escalón. El umbral de este aviso es independiente y configurable
(`config('avisos.sin_senal_minutos')`, `AVISOS_SIN_SENAL_MIN`, default 20 min): más generoso que
el semáforo del panel, ajustable por la Dirección de Seguridad Pública sin desplegar.

## Quién se avisa y por qué canal

Mismo patrón que el resto de los avisos del CAD (`AvisarDelIncidente`, `EscalarSiNadieAtendio`):
una `Notification` de Laravel con canales `database` + `broadcast`, enviada a los roles operativos
de la central — `Roles::quePuedenDespachar()` (operador y supervisor) —, resuelta con `whereHas`
(no `role()`, que lanza `RoleDoesNotExist` si el rol no existe todavía y mataría el comando
completo en el planificador).

**No se reutiliza `PoliticaDeAvisos::decidir()`/`AvisoDelCad`**: ambas clases están tipadas contra
`Incidente` y `EstadoIncidente` (el constructor de `AvisoDelCad` exige un `Incidente`). Una
patrulla sin reportar no es un incidente — forzarla dentro de esas clases sería peor que una clase
nueva y pequeña con el mismo patrón: se estaría fingiendo que el hecho tiene folio, dirección y
tipo cuando no los tiene. Se crea `App\Notifications\Avisos\AvisoDeSenalPerdida`, con el mismo
criterio de payload sin PII.

**Sin correo**: los avisos «del momento» (no escalados) del CAD tampoco lo llevan — el correo es
para lo que nadie atendió, y este aviso no tiene todavía su propio escalamiento a un segundo nivel.
Si hace falta, es una tarea aparte.

## Datos y privacidad (Ley 21.719)

El payload lleva **solo** el `vehiculo_id`, el código del móvil (p. ej. `V-01`, un identificador de
flota, no una persona) y los minutos sin reportar. **Nunca** posición, patente, nombre del
conductor ni folio de turno: quien reciba el aviso ya sabe qué móvil es por su código y entra al
panel si necesita más — el acceso ahí queda registrado, igual que el resto del sistema.

## Cuándo se dispara

Corre en un comando programado nuevo, `avisos:sin-senal`, agendado en `routes/console.php` cada 5
minutos (no cada 2 como `avisos:escalar`: el umbral por defecto son 20 minutos, y comprobarlo cada
2 no gana nada salvo carga). Recorre los tramos de vehículo VIGENTES (`turno_vehiculos.hasta` en
null) de turnos ABIERTOS, y para cada uno:

1. Vehículo inactivo → se ignora (no se despacha, no se espera que reporte).
2. Calcula desde cuándo no hay dato: `ultima_actualizacion` si existe, o el inicio del tramo
   (`turno_vehiculos.desde`) si el móvil nunca reportó en este turno.
3. Si no llegó al umbral → nada.
4. **Se excluye si el turno tiene un incidente en curso en estado `en_sitio`.** Al llegar a la
   escena de un incidente el patrullero baja del vehículo, entra a un domicilio o pasa a una zona
   con peor señal a propósito — es el caso esperado, no una anomalía—, y la central YA sabe dónde
   está esa patrulla (la dirección del incidente que está atendiendo). Avisar «sin reportar» encima
   sería ruido sobre algo que el operador ya tiene a la vista en el propio incidente.
5. Si ya se avisó por este MISMO episodio → nada (idempotencia, punto siguiente).
6. Si no, se envía el aviso.

## Idempotencia y «se rearma cuando vuelve la señal»

No hay una columna de «desde cuándo está sin señal»: agregar una sería un segundo dato derivado de
`ultima_actualizacion` que se puede desincronizar (mismo motivo por el que `EstadoDeSenal` no
guarda nada, ver su propio docblock). En cambio, `ultima_actualizacion` YA identifica el episodio
por sí sola: se mantiene fija mientras la patrulla no reporta y cambia en cuanto vuelve a hacerlo.

La marca de episodio que viaja en el payload de la notificación es esa misma marca de tiempo (o,
si el móvil nunca reportó en el turno, el id del tramo). Antes de avisar, el comando consulta la
tabla `notifications` (mismo mecanismo que `EscalarSiNadieAtendio::yaEscalados()`) por
`vehiculo_id` + esa marca: si ya existe, no repite. En cuanto llega una posición nueva
(`Vehiculo::registrarPosicion()`), `ultima_actualizacion` cambia, la marca de episodio cambia, y si
la patrulla vuelve a quedar en silencio el aviso se dispara de nuevo con su propia marca: se
«rearma» solo, sin ningún estado adicional que limpiar.

## Fuera de alcance de esta tarea

- La interfaz de la sala (React) que muestre este aviso: otro agente puede estar tocando
  `resources/js/consola`; queda anotado en `docs/PENDIENTE.md`.
- La variante «detenida hace N min» (con posición fija).
- Escalamiento a un segundo nivel / correo si nadie lo atiende.
