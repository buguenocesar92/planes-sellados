# Operación de turnos — diseño (Bloque 1)

**Fecha:** 2026-07-30
**Estado:** aprobado
**Sistema:** Seguridad Graneros (CAD municipal)
**Precede a:** Bloque 2 (procedimientos y derivaciones), Bloque 3 (reportes y automatización)

---

## 1. Por qué existe este bloque

La Dirección de Seguridad Pública necesita **mostrar todo lo que hace**: cuántos
turnos, con qué dotación, en qué vehículos, cuántos kilómetros, con qué
equipamiento y cuántas rondas. Hoy el sistema registra incidentes despachados,
pero no la operación que los rodea.

Los requerimientos que cubre este bloque, tal como se levantaron:

- Turnos con horario, dotación y cierre explícito (R4).
- Patrullaje mixto con Carabineros, porque de eso depende si un procedimiento
  puede terminar en infracción (R4).
- Dos patrullajes por turno (R5).
- Bitácora de nueve vehículos con kilometraje y combustible, **con cambio de
  vehículo dentro del mismo turno** (R6).
- Inventario de equipamiento verificado por el acompañante (R7).

## 2. La decisión de fondo: `Turno` reemplaza a `Patrulla` como centro

Hoy `Patrulla` es dos cosas a la vez: **el móvil** (posición, estado) y **la
unidad de despacho** (a la que se asigna un incidente). Con nueve vehículos y
cambios intra-turno eso se rompe, y además no puede representar un equipo de dos
personas.

Se separan en tres entidades con una responsabilidad cada una:

### `Vehiculo` — el fierro

```
id, codigo (único), nombre, tipo (auto|moto|bicicleta), patente (nullable),
activo, timestamps
```

`lleva_odometro` se deriva del tipo: solo los motorizados. Una bicicleta registra
turno y ronda, pero no kilómetros — decisión tomada para no mezclar lecturas de
odómetro con estimaciones a ojo, que ensuciarían los promedios.

Reemplaza a la actual `patrullas` en lo que tiene de móvil: hereda `codigo`,
`nombre`, `ultima_lat`, `ultima_lng`, `ultima_actualizacion` y `activa`.

### `Turno` — la unidad que patrulla

**Es el centro del modelo.** La unidad no es un puesto fijo ni un vehículo: es el
equipo que se arma al abrir el turno y se deshace al cerrarlo.

```
id, iniciado_en, finalizado_en (nullable),
estado (abierto|cerrado|cerrado_automaticamente),
es_mixto (bool), unidad_policial (nullable),
abierto_por_user_id, cerrado_por_user_id (nullable),
observaciones (nullable), timestamps
```

Todo lo que ocurre en la calle cuelga de un turno: las rondas, los
procedimientos, el kilometraje y el inventario.

**El patrullaje mixto es propiedad del turno completo**, no de cada ronda ni de
cada procedimiento. Así el reporte puede separar horas mixtas de horas normales
sin exigir que alguien lo marque una y otra vez.

### `TurnoOcupante` — quién va

```
id, turno_id, user_id, rol (conductor|acompanante), timestamps
```

Un turno tiene uno o varios. El acompañante es quien carga el inventario desde la
app.

### Qué cambia en lo ya construido

| Antes | Ahora |
|---|---|
| Se asigna un incidente a una `Patrulla` | Se asigna a un `Turno` |
| La posición la reporta la patrulla | La reporta el turno (y se guarda también en el vehículo) |
| El mapa muestra patrullas | Muestra turnos activos con su vehículo |
| La PWA identifica por `patrulla_id` | Por el turno abierto del usuario |

Lo último ya funciona así: el middleware `SoloPatrulleroConTurno` resuelve la
patrulla **por su turno vigente**, no por `patrullas.user_id`. Esa parte se alinea
sola.

### Migración de datos

Cada `patrullas` existente se convierte en un `Vehiculo` conservando su id, y cada
`patrulla_turnos` en un `Turno` con un `TurnoOcupante` de rol `conductor`. Los
incidentes ya asignados apuntan al turno correspondiente. **Ningún dato se
pierde**: el histórico de quién atendió qué se conserva intacto, que es
precisamente lo que el modelo de turnos vino a proteger desde la Fase 1.

Detalle de la conversión, para que sea reproducible:

| Origen | Destino |
|---|---|
| `patrullas.id` | `vehiculos.id` (mismo id, para no romper referencias) |
| `patrullas.codigo`, `nombre`, `activa` | `vehiculos.codigo`, `nombre`, `activo` |
| `patrullas.ultima_lat/lng/actualizacion` | `vehiculos.ultima_lat/lng/actualizacion` |
| `patrullas.estado` | Se descarta: el estado pasa a ser del turno, no del móvil |
| `patrulla_turnos.iniciado_en`, `finalizado_en` | `turnos.iniciado_en`, `finalizado_en` |
| `patrulla_turnos.user_id` | `turno_ocupantes` con rol `conductor` |
| `patrulla_turnos.patrulla_id` | `turno_vehiculos` (tramo único, sin odómetro) |
| `incidentes.patrulla_id` | `incidentes.turno_id` (el turno vigente al asignar) |
| `posiciones_patrulla.patrulla_id` | `posiciones_patrulla.vehiculo_id` |

Los turnos históricos ya cerrados quedan en estado `cerrado`; los abiertos, en
`abierto`. Ninguno se marca `cerrado_automaticamente`: ese estado significa que el
sistema lo cerró por vencimiento, y aplicarlo a datos migrados sería mentir sobre
lo que pasó.

**La migración se verifica con un test antes de correrla en datos reales**:
misma cantidad de turnos, mismos ocupantes, y cada incidente conservando el turno
que lo atendió.

## 3. Rondas, vehículos y kilometraje

### `Ronda` — una salida dentro del turno

```
id, turno_id, iniciada_en, finalizada_en (nullable), observaciones, timestamps
```

Las patrullas hacen dos patrullajes por turno: cada salida es una ronda. Los
procedimientos (Bloque 2) se registran dentro de una ronda, y de acá salen las
métricas de «rondas por turno» y «tiempo efectivo en calle».

### `TurnoVehiculo` — el tramo de kilometraje

```
id, turno_id, vehiculo_id, desde, hasta (nullable),
odometro_inicial (nullable), odometro_final (nullable), timestamps
```

Resuelve el cambio de vehículo intra-turno, que es lo que obliga a separar el
kilometraje del turno. Un turno que cambia de móvil tiene **dos filas**, cada una
con su propio tramo.

En bicicletas los campos de odómetro quedan nulos.

**El kilometraje de un turno es la suma de sus tramos, no un campo suelto.** Un
dato calculado no puede contradecir a los tramos que lo componen.

### El kilometraje nunca queda faltante

Decisión de la Dirección: el dato siempre existe. O se ingresa a mano respaldado
por una **foto del tablero**, o se deriva del **rastro GPS**. De ahí tres reglas:

- **El odómetro es obligatorio** al cerrar un turno y al cambiar de vehículo,
  para los motorizados. No es un campo que se pueda saltear.
- **Una lectura que retrocede se rechaza en el momento**, mientras la persona
  todavía tiene el tablero delante. Después ese número no lo reconstruye nadie, y
  un tramo negativo no solo miente: le come kilómetros reales a los demás al
  promediar.
- **El único tramo que puede quedar sin medir es el del turno que cerró el
  sistema por vencimiento**, porque no hubo nadie para tipearlo. Ahí el rastro GPS
  da una estimación, que va marcada como tal y no se mezcla con las lecturas de
  odómetro: el turno sigue figurando como incompleto para reclamarlo.

Un tramo en bicicleta no es un dato faltante: es un tramo que legítimamente no se
mide. No suma kilómetros y **no** vuelve incompleto al turno. Un turno mixto auto
+ bicicleta con el auto medido está completo.

Las fotos del odómetro son dato personal de un trabajador identificable con lugar
y hora (Ley 21.719): van a un disco privado y se purgan con el mismo plazo que el
rastro GPS.

### `CargaCombustible`

```
id, vehiculo_id, turno_id (nullable), litros, monto,
odometro (nullable), cargado_en, cargado_por_user_id, timestamps
```

Con esto salen los promedios de consumo por vehículo.

## 4. Inventario

### `ItemInventario` — el catálogo

```
id, codigo (único), nombre, categoria, estado (bueno|regular|dañado|de_baja),
activo, timestamps
```

Chalecos, cascos, radios.

### `VerificacionInventario` — qué se llevó y en qué estado

```
id, turno_id, momento (apertura|cierre), verificado_por_user_id,
verificado_en, timestamps
```

### `VerificacionInventarioItem`

```
id, verificacion_id, item_inventario_id, estado_observado, observacion, timestamps
```

**Dos verificaciones por turno: al abrir y al cerrar.** Eso responde la pregunta
que hace útil un inventario — *en qué turno se dañó esto* — que con una sola
verificación al salir queda sin respuesta.

## 5. Apertura y cierre

**La central abre el turno.** El operador registra quiénes van, con qué vehículo y
si es mixto. Hay un responsable claro de que el dato esté bien, y la central sabe
desde el minuto cero quién está en la calle.

**El cierre automático marca el turno como incompleto.** Un turno abierto más de
`config('despacho.turno_horas_maximas')` (16 por defecto) lo cierra un comando
programado y lo deja en `cerrado_automaticamente`. El odómetro final queda vacío y
el turno figura como incompleto en los reportes.

Es deliberado que **el sistema no invente un kilometraje**: la central ve qué
turnos quedaron sin datos y los reclama. Un promedio calculado sobre datos
inventados es peor que un promedio con huecos declarados.

## 6. Reportes

Aunque R2 pertenece al Bloque 3, se apoya enteramente en este modelo y se incluye
acá lo que ya queda disponible:

- Turnos y horas por período, separando **mixtos de normales**.
- Kilometraje y consumo por vehículo.
- Rondas por turno y tiempo efectivo en calle.
- Turnos incompletos, para reclamarlos.

Los timestamps de los incidentes (`asignado_en`, `aceptado_en`, `en_sitio_en`,
`resuelto_en`) ya se guardan desde la Fase 1 y todavía nadie los explota: el
tiempo de reacción es la métrica que justifica el sistema ante la jefatura.

## 7. Orden de construcción

1. **La §2 primero, sola**: `Vehiculo`, `Turno`, `TurnoOcupante` y la
   migración de datos, con todo lo existente (despacho, mapa, PWA, API, eventos)
   apuntando al nuevo modelo. Es lo único que toca código ya construido y hay que
   verificarlo en vivo antes de seguir.
2. **Las §3 y §4**: rondas, tramos de vehículo, combustible e inventario. Son
   aditivas y no rompen nada.
3. **La §6**: los reportes, encima de todo lo anterior.

## 8. Decisiones registradas

| Decisión | Elegido | Por qué |
|---|---|---|
| Qué es la unidad | El equipo del turno | Permite cambiar de vehículo sin cerrar el turno y representa a dos personas |
| Kilometraje | Solo motorizados | Estimar a ojo en bicicleta ensucia los promedios |
| Quién abre el turno | La central | Un responsable de que el dato esté bien, desde el minuto cero |
| Turno sin cerrar | Cierre automático marcado incompleto | El sistema no inventa kilometraje; la central reclama lo que falta |
| Inventario | Al abrir y al cerrar | Sin las dos verificaciones no se sabe en qué turno se dañó algo |
| Patrullaje mixto | Propiedad del turno | Separa horas mixtas sin exigir marcarlo en cada procedimiento |

## 9. Fuera de este bloque

- **Procedimientos con pasos configurables, derivaciones y fiscalizaciones**:
  Bloque 2. Se registran dentro de una ronda, por eso van después.
- **Cámaras, WhatsApp y visión**: Bloque 3, y los dos últimos dependen de
  terceros con costo por uso.
