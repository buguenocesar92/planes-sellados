# Aviso: patrulla en turno detenida hace N min

Fecha: 2026-09-27 · Backlog ítem 16 (`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:68`),
variante «detenida» que dejó pendiente `2026-09-27-patrulla-sin-senal-design.md`.
Solo la parte de SERVIDOR: la interfaz de la sala la hace otro agente (nota en
`.superpowers/sdd/changelog/patrulla-detenida.md`).

## Qué

Un comando programado, `avisos:detenida`, avisa a la central cuando una patrulla EN TURNO:

1. **sigue reportando** GPS (su señal no está «sin señal» según `EstadoDeSenal`, < 15 min), y
2. su posición **no se alejó más de X metros** de la actual durante **N minutos**, y
3. su turno **no tiene un incidente en `en_sitio`** (ahí detenerse es lo esperado y la central ya sabe
   dónde está: mismo criterio que `avisos:sin-senal`).

## Por qué

«Sin señal» cubre el teléfono apagado. No cubre lo otro que preocupa a la central: el teléfono reporta
bien, pero la patrulla lleva media hora quieta en un lugar donde no tiene nada que hacer —un
accidente, un problema con la dotación o, simplemente, un móvil ocioso—. Hoy sólo se nota si alguien
mira el mapa en el momento justo.

## Umbrales

`config('avisos.detenida')`, con las variables comentadas en `.env.example`:

- `minutos` (`AVISOS_DETENIDA_MIN`, 20): cuánto tiempo quieta antes de avisar. Igual que en sin-señal,
  generoso a propósito: una detención de 5–10 min (semáforo, conversación con un vecino, café) no es
  noticia, y una central que recibe avisos seguidos deja de leerlos.
- `radio_metros` (`AVISOS_DETENIDA_RADIO_M`, 50): tolerancia. El GPS de un teléfono deriva 5–30 m en
  reposo; con menos de ~40 m el jitter haría «moverse» a una patrulla estacionada y el aviso no
  saldría nunca.

Punto de partida, no política operativa aprobada: los ajusta la Dirección de Seguridad Pública.

## Cálculo (sin columna nueva, sin N+1)

Desde el rastro que ya se guarda (`posiciones_vehiculo`) y la posición actual (`vehiculos.ultima_lat`/
`ultima_lng`, el ancla). Una sola consulta agregada para todos los móviles candidatos, unida a su tramo
vigente (`turno_vehiculos.hasta IS NULL`, puntos con `registrado_en >= desde`):

- `ultimo_fuera` = el `registrado_en` más reciente de un punto a más de `radio_metros` del ancla;
- `primero` = el primer punto del tramo.

«Quieta desde» = `ultimo_fuera` si existe (la última vez que se la vio en otro lado) o, si no se movió
en todo el tramo, `primero` (no el inicio del tramo: antes de su primer punto no reportaba, y eso es
sin-señal, no detención). Si «quieta desde» es anterior a `now - minutos`, está detenida.

La distancia se calcula en SQL con la aproximación equirectangular
(`Δlat·111 320` y `Δlng·111 320·cos(lat)`): a 50 m el error frente a Haversine es de milímetros, y es
aritmética portable (`SQRT`, `POW`, `COS`, `RADIANS`) en vez de depender de `ST_Distance_Sphere`.

## Idempotencia por episodio

Un episodio es «quieta desde T». Ya se avisó si existe una `AvisoDePatrullaDetenida` para ese
`vehiculo_id` con `created_at >= T`: mientras la patrulla sigue quieta, T no avanza y el aviso ya
enviado lo cubre; en cuanto aparece un punto fuera del radio, T salta hacia adelante —pasa a ser
posterior al aviso anterior— y, si vuelve a quedar quieta N minutos, se avisa de nuevo. Se rearma solo,
sin estado que limpiar (mismo principio que sin-señal).

Por qué no una marca `episodio` en el payload, como sin-señal: allá la marca (`ultima_actualizacion`) es
exacta; acá T depende del ancla, que deriva con el jitter del GPS, y un punto en el borde del radio
podría mover T unos segundos y producir un aviso duplicado. `created_at >= T` es estable ante eso.

## Destinatarios y canal

Operador y supervisor (`Roles::quePuedenDespachar()`, resueltos con `whereHas`, no `role()`, para que
un rol ausente no mate el planificador). Notificación `App\Notifications\Avisos\AvisoDePatrullaDetenida`,
`database` + `broadcast`, sin correo. No reutiliza `AvisoDelCad` por el mismo motivo documentado en
sin-señal: no es un incidente.

## Datos y privacidad (Ley 21.719)

Payload: `vehiculo_id` (bookkeeping de idempotencia), `codigo` del móvil y `minutos`. **Nunca** la
posición (ni la actual ni la del rastro), la patente, el conductor ni el folio del turno: quien recibe
el aviso entra al panel si necesita más, y ahí el acceso queda registrado. El rastro GPS es dato
personal de un trabajador; el comando lo lee agregado en SQL y no lo copia a ningún lado.

## Permisos

No hay pantalla nueva ni endpoint: el aviso llega por el canal privado del usuario que ya existe y lo
reciben sólo los roles operativos. Nada de Shield que agregar.

## Accesibilidad

Sin UI en esta tarea. La nota para quien la muestre en la sala pide el mismo tratamiento que sin-señal:
texto explícito («Móvil V-01 lleva 23 min detenido»), no sólo un color o un icono, y región viva
`polite`.

## Cuándo corre

`avisos:detenida` cada 5 minutos en `routes/console.php`, `withoutOverlapping()`, mismo motivo que
sin-señal (umbral de 20 min: comprobar cada 2 no adelanta nada).

## Fuera de alcance

- La interfaz de la sala.
- Distinguir una detención legítima fuera de un incidente (base, almuerzo, carga de combustible): hoy
  no hay dato que la marque; si hace falta, una lista de lugares o un estado «en pausa» es otra tarea.
- Escalamiento a un segundo nivel si nadie lo atiende.
