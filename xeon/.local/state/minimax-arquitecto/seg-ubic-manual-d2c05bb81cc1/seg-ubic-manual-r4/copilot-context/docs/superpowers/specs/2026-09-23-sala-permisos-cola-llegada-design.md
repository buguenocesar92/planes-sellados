# Sala: permisos con Filament, cola por patrulla, tiempo de llegada y fechas

Fecha: 2026-09-23 · Decisiones de César en esta sesión (preguntas cerradas):
«Sí, todos» (permisos), «Avisar + encolar» (ocupadas), «sala + /consultar + correo» (llegada),
y filtro de fechas por calendario.

## 1. Roles y permisos (cierra los huecos de la revisión del 2026-09-23)

- `despachar_incidente`, `descartar_aviso`, `cancelar_incidente` pasan a `App\Support\Permisos` y a
  `filament-shield.custom_permissions`: se ven y se otorgan desde la pantalla de Roles. El seeder
  usa las constantes.
- Permiso propio para las capas del mapa, `ver_capas_del_mapa`, sembrado a los mismos roles que
  `page_mapa_operativo`: la consola deja de depender de una página de Filament que se va a retirar.
- **Una sola puerta**: todo `/consola` exige `access_panel_admin` (middleware del grupo), además del
  permiso de cada pantalla. Quitarle el panel a alguien le quita también la sala.
- El administrador (rol `super_admin` de Shield, que pasa por `Gate::before`) recibe en el cliente
  la lista completa de permisos: la pantalla muestra lo que el servidor ya le permite.
- El menú de la consola se filtra por permiso (Sala, Eventos). Enlaces en los dos sentidos: ítem
  «Sala de operaciones» en el panel (visible con `view_any_incidente`) y «Panel» en la consola.

## 2. Filtro de fechas (capas históricas)

Calor, cobertura y la lista de turnos del recorrido aceptan `desde`/`hasta` (fecha, calendario
nativo `input type=date`, accesible). Validado en el servidor: `hasta >= desde`, rango máximo 12
meses (calor) y la retención del rastro (cobertura/recorrido). La sala en vivo NO se filtra por
fecha: muestra lo abierto, que es lo que hay que atender.

## 3. Tiempo estimado de llegada

- Sala: para cada incidente asignado y en camino, la duración por calle (OSRM, el mismo
  `CalculadorProximidad` del selector) desde la última posición del móvil. Se recalcula en el
  servidor al llegar una posición, como mucho cada 30 s por turno, y viaja en el evento de posición
  (`eta_s` del incidente asignado). Si OSRM no responde, línea recta a 30 km/h y se dice «aprox.».
  > **Nota (2026-09-26, revisión final de la Fase 4):** se implementó por sondeo
  > (`GET /consola/sala/llegadas`, `useLlegadas.ts`; plan `sala-mejoras`, Task 4) y no en el evento
  > de posición: `VehiculoActualizoPosicion` no lleva ETA. Anotado en `docs/PENDIENTE.md`.
- `/consultar` (vecino, con folio + RUT): «Patrulla en camino · llegada estimada entre A y B min»
  (rango, redondeado a 5 min). **Nunca** la posición ni el código del móvil ni quién va: ayudaría a
  quien quiere evitar a la patrulla.
- Correo: sólo si el vecino dejó correo **y** marcó el consentimiento de recibir avisos. Un correo al
  despachar (con el rango) y uno al cerrar. `ShouldQueue`, throttle por incidente, sin datos de la
  patrulla. Ley 21.719: base de licitud = consentimiento; queda en la bitácora.

## 4. Cola por patrulla

- Tabla `cola_de_turno` (turno_id, incidente_id, posicion, encolado_por, created_at), única por
  incidente. Migración con SQL de revisión en `docs/migraciones/`; nunca se aplica sola en prod.
- El modal de asignación muestra también las patrullas ocupadas: «Ocupada en 2026-XXX · se libera
  en ~N min» y el botón «Encolar». Una ocupada no se puede asignar directo (regla actual intacta).
- Al quedar `disponible` el turno (resuelve/cancela/desasigna), el Despachador asigna el primero de
  su cola en la misma transacción, con el autor que lo encoló. Los pánicos nunca se encolan.
- La tarjeta dice «En cola de M-07 (2.º)» y se puede sacar de la cola.
