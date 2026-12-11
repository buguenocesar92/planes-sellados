# Gestión de flota: mantenciones y vencimientos — diseño

**Fecha:** 2026-09-27 · **Sistema:** seguridad-graneros (CAD municipal) · **Estado:** implementación
directa (spec corto, sin brainstorming previo: encargo puntual del backlog). Origen:
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:156` («Gestión de flota:
mantenciones, kilometraje, alertas de revisión técnica y seguro»).

## 1. Qué se construye

Reutiliza `App\Models\Vehiculo` y su recurso Filament (`VehiculoResource`), ya existentes. Se
agrega, sin tocar nada de la sala ni de la app de terreno:

1. **Historial de mantenciones** por vehículo: fecha, tipo (texto libre: cambio de aceite, frenos,
   revisión general…), kilometraje al momento de la mantención y una nota. Tabla nueva
   `mantenciones_vehiculo`, modelo `App\Models\MantencionVehiculo`, recurso Filament propio
   (`MantencionVehiculoResource`) — igual que `CargaCombustibleResource` ya existe aparte de
   `VehiculoResource` para las cargas de combustible.
2. **Kilometraje actual** del vehículo: columna nueva `vehiculos.kilometraje_actual`. Se edita a
   mano o se actualiza solo cuando una mantención registra un kilometraje mayor
   (`Vehiculo::registrarMantencion()`, mismo criterio de «nunca retroceder» que ya usa
   `registrarPosicion()` y `rendimientoPromedio()`: un kilometraje menor que el actual es un tipeo,
   no un retroceso real del odómetro).
3. **Tres vencimientos** por vehículo: revisión técnica, permiso de circulación y SOAP/seguro.
   Columnas nuevas `vehiculos.vencimiento_revision_tecnica`, `vencimiento_permiso_circulacion`,
   `vencimiento_soap` (date, nullable). Se editan en el mismo formulario de `VehiculoResource`, en
   una sección aparte.
4. **Alerta «vence pronto»**: widget `VehiculosPorVencerWidget` en el escritorio (mismo patrón que
   `SolicitudesArcopPorVencerWidget`), con dos conteos — vencidos y a 30 días o menos — sobre los
   tres campos de vencimiento. Un vehículo con más de un vencimiento vencido o próximo cuenta una
   sola vez en cada conteo (no se duplica por campo).

## 2. Por qué separado del formulario de mantenciones

Las mantenciones son un historial (se agregan, no se editan retroactivamente sin dejar rastro); el
kilometraje actual y los tres vencimientos son estado del vehículo, editable. Van en el mismo
`VehiculoResource` porque el vehículo ya vive ahí, pero **gateados con el permiso de mantención**
(`view_any_mantencion_vehiculo` / `update_mantencion_vehiculo`), no con `view_vehiculo` /
`update_vehiculo`: el central (operador) sigue pudiendo dar de alta un móvil y corregir su patente
—no toca esto—, pero no ve ni edita vencimientos ni kilometraje, que es jefatura la que responde por
la flota ante Contraloría.

## 3. Permisos (Shield)

Instrucción explícita del encargo: **administrador y jefatura ven y editan; supervisor solo ve.**
El operador queda fuera del todo (no se menciona, y el resto de sus permisos de flota —
`create_vehiculo`/`update_vehiculo`— siguen intactos y no alcanzan mantenciones ni vencimientos).

| Permiso (Shield, generado sobre `MantencionVehiculoResource`) | Operador | Supervisor | Jefatura | Administrador |
|---|---|---|---|---|
| `view_any_mantencion_vehiculo` / `view_mantencion_vehiculo` | No | Sí | Sí | Sí (`Gate::before`) |
| `create_mantencion_vehiculo` / `update_mantencion_vehiculo` | No | No | Sí | Sí |
| `widget_vehiculos_por_vencer_widget` | No | Sí | Sí | Sí |

Sin `create_mantencion_vehiculo`/`update_mantencion_vehiculo`, el bloque de kilometraje actual y
vencimientos aparece **deshabilitado** (no oculto) en el formulario del vehículo para quien solo
tiene `view_any_mantencion_vehiculo` (supervisor): puede ver el dato, no tocarlo. Sin ningún
permiso del grupo (operador), el bloque no aparece.

## 4. Datos y Ley 21.719

La única referencia a una persona es quién registró la mantención: `registrado_por_user_id`
(FK a `users`, nullable). **No se guarda nombre, correo ni nada más del funcionario** en la tabla
de mantenciones — la fila apunta al usuario, y quien tenga permiso para ver la ficha del usuario ve
su nombre ahí, no duplicado en cada mantención. Coherente con `cargado_por_user_id` en
`CargaCombustible`, que sigue el mismo criterio. El formulario NO ofrece un selector de «registrado
por»: se completa solo con el usuario autenticado (`auth()->id()`) al crear el registro, para que
nadie pueda atribuir una mantención a otra persona.

Sin datos de terceros (vecinos) ni datos sensibles. Las fechas de vencimiento y el kilometraje no
son dato personal.

## 5. Accesibilidad

Sigue las convenciones de `VehiculosTable`/`SolicitudesArcopPorVencerWidget` ya en el repo: la
alerta de vencimiento es texto + color (nunca solo color, WCAG 1.4.1), con badge e icono. El campo
deshabilitado del formulario usa el propio `disabled()` de Filament (foco visible se mantiene,
lector de pantalla anuncia el estado). Sin componentes nuevos de interacción.

## 6. Fuera de alcance

No se toca `VehiculoPolicy`, `VehiculoResource::table()` más allá de agregar columnas gateadas, la
sala de operaciones, la app de terreno ni la PWA del vecino. El «tipo» de mantención es texto libre
en esta entrega — un catálogo aparte (como `TipoIncidente`/`TipoProcedimiento`) queda para si la
Dirección lo pide.
