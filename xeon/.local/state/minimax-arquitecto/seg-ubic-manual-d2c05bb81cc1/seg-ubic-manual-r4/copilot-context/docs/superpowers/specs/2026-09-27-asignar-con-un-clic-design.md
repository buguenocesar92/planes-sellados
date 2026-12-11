# Asignar con un clic desde «Patrullas cercanas» y la ficha del mapa

Fecha: 2026-09-27 · Fuente: `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`
ítem 14 (💡) y `docs/superpowers/specs/../funcionalidades-faltantes-2026-09-27.md`, P1.

## Qué

Hoy, para asignar una patrulla concreta, el operador abre «Asignar patrulla…» desde la tarjeta,
espera a que el modal traiga la lista y la elige ahí — aunque ya la vio en «Patrullas cercanas»
(dentro de la propia tarjeta) o en el mapa. Se agrega un atajo de un clic en dos lugares:

1. **«Patrullas cercanas»** (`TarjetaDeIncidente.tsx`): cada fila de la lista desplegable suma un
   botón «Asignar» junto al texto.
2. **La ficha del incidente** (`FichaDeIncidente.tsx`), que es el modal que abre tanto el botón
   «Ficha» de la tarjeta como un clic en el marcador del incidente en el mapa («la ficha del
   mapa»): se agrega un botón «Asignar patrulla…»/«Reasignar…» en el pie, igual que en la tarjeta.

En los dos casos se abre **el mismo componente** `ModalDeAsignacion` que ya usa «Asignar
patrulla…», con la patrulla elegida ya preseleccionada cuando corresponde (fila de «Patrullas
cercanas»: ese turno; ficha: la sugerida del servidor, como hoy). No se salta el modal ni se
asigna directo: la lista que trae el modal es la única fuente de verdad de qué está realmente
disponible en ESE momento — la de «Patrullas cercanas» es sólo por distancia en línea recta y
puede incluir una patrulla que ya no está libre. El operador sigue confirmando con «Asignar»
dentro del modal.

## Datos

Ningún dato ni endpoint nuevo: se reutilizan `GET consola.sala.patrullas` (ya trae `ocupadas` y
`sugerida`) y `POST consola.sala.asignar`. La preselección es un `turno_id` que ya vive en el
store (`patrulla.turno_id` de «Patrullas cercanas»); si ese turno ya no aparece entre las
opciones que trae el modal (se ocupó mientras tanto), el modal cae al mismo criterio de siempre
(la `sugerida` del servidor, o la primera de la lista) — nunca se envía un `turno_id` a ciegas.

## Permisos y privacidad

Mismos que «Asignar patrulla…»: sólo con `despachar_incidente` (`PermisosDeTarjeta.despachar`) y
sólo para incidentes en estado `pendiente` (asignar) o en curso (`asignado`/`aceptado`/`en_sitio`,
reasignar). El servidor decide de verdad (`Gate::authorize` + el 409 si otro operador se
adelantó); esto es sólo un atajo de UI. Sin datos nuevos del reportante ni de terceros.

## Accesibilidad

- Botón por patrulla en «Patrullas cercanas»: nombre accesible `Asignar {código} a este
  incidente` (p. ej. «Asignar M-07 a este incidente»), no sólo «Asignar» — varias filas con el
  mismo texto visible necesitan un nombre único.
- Área táctil ≥ 24×24 (mismo patrón `botonChico` ya usado en la tarjeta).
- El modal reutilizado (`Modal.tsx`) ya devuelve el foco a quien lo abrió y atrapa el foco con
  `<dialog>` nativo: no hay nada nuevo que hacer para eso.
- El error del modal (409, sin permiso, etc.) usa el mismo `role="alert"` que ya tiene
  `ModalDeAsignacion`; el éxito cierra el modal y devuelve el foco, igual que «Asignar
  patrulla…» hoy.
