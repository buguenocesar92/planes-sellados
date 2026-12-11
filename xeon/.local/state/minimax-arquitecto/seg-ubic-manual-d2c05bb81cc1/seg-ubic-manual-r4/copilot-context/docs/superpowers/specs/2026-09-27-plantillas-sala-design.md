# Plantillas de cierre en la sala (consola)

Fecha: 2026-09-27 · Backlog ítem 19, segunda mitad (la primera, el panel Filament, ya está
mergeada: commit `b5b889a`, spec `docs/superpowers/specs/2026-09-27-plantillas-de-cierre-design.md`).

## Qué

El modal «Resolver el incidente» de la sala (`Tablero.tsx` + `ModalDeMotivo.tsx`, que postea a
`consola.sala.resolver`) ofrece las mismas plantillas de cierre que ya ve el operador en el panel:
un selector con las plantillas activas del tipo del incidente que se está resolviendo. Elegir una
precarga el texto en el campo «Nota de cierre», que sigue siendo editable. El selector es opcional:
sin elegir nada, el flujo de nota libre sigue igual que hoy. La acción «Cancelar el incidente»
-el otro uso de `ModalDeMotivo`- no lleva selector: las plantillas son de cierre, no de motivo de
cancelación.

## Por qué

El backlog pedía las dos superficies (panel y sala) y el spec del panel dejó ésta anotada como
pendiente en `docs/PENDIENTE.md` a propósito, para no bloquear esa entrega con una tarea de otro
agente sobre la sala. Ahora que el modelo, la migración y el catálogo ya existen y están
mergeados, ofrecerlas en la sala es sólo un camino de lectura nuevo sobre el mismo dato.

## Cómo llegan las plantillas: GET liviano, no Data class nueva

Se decide **pedirlas al abrir el modal** con un GET, en vez de mandarlas dentro de la ficha del
incidente (`IncidenteDeSalaData` / `SalaData` / `ArmadorDeSala`). Motivo:

- `IncidenteDeSalaData` es el contrato que ARMA la sala completa (`ArmadorDeSala`) y se recalcula
  para **todos** los incidentes en cada reconciliación (`GET /consola/sala/estado`) y en cada
  evento de Reverb. Agregarle un campo (aunque sea sólo `tipo_incidente_id`, que hoy no viaja)
  significa tocar `SalaData.php` y `ArmadorDeSala.php` -explícitamente fuera de los archivos de
  esta tarea, porque otro agente trabaja sobre ellos en paralelo- y forzar `npm run
  types:generate`, que reescribe TODO `resources/js/consola/types/generated.d.ts` (compartido,
  y con cambios de otros agentes sin commitear en este mismo checkout ahora mismo). Es exactamente
  el archivo compartido que más conviene no tocar para un selector que sólo hace falta una vez, al
  abrir un modal.
- El GET liviano, en cambio, sólo se pide cuando el modal de «Resolver» se abre (no en cada
  incidente de la sala) y **no necesita una Data class nueva**: sigue el mismo patrón que
  `AccionesDeSalaController::patrullas()` (JSON plano con `response()->json([...])`, sin pasar por
  `app/Data/Consola`) y que `MapaDeLaSala.tsx`/`useLlegadas.ts` en el cliente (`pedir<T>()` con un
  tipo TypeScript declarado a mano junto al componente, no generado). El precedente ya existe en
  este mismo repo para GETs de apoyo de la sala; no es una excepción nueva.
- El endpoint recibe el **id del incidente**, no el tipo: `GET
  /consola/sala/incidentes/{incidente}/plantillas-cierre` resuelve
  `$incidente->tipo_incidente_id` en el servidor (la misma columna que ya lee
  `IncidentesTable::opcionesDePlantillasCierre()` en el panel). El cliente nunca necesita saber
  el id numérico del tipo: sólo el id del incidente que ya tiene abierto.

Archivos nuevos, ninguno compartido con otro agente de esta tanda:

- `routes/consola/plantillas.php` (un archivo por pieza, mismo patrón que
  `routes/consola/novedades.php` y `routes/consola/muro.php`; `require`-ido desde
  `routes/consola.php` dentro del grupo de la sala -una línea nueva ahí, sin tocar las rutas de
  otro agente-).
- `app/Http/Controllers/Consola/PlantillasCierreController.php`.
- Una línea nueva en la lista blanca de `config/ziggy.php` (`consola.sala.plantillas_cierre`).

## Permiso

El mismo de «Resolver»: `despachar_incidente` (`Permisos::DESPACHAR_INCIDENTE`). El selector no
inventa un permiso nuevo -es una lectura de catálogo dentro de una acción ya protegida, igual que
`AccionesDeSalaController::patrullas()` dentro de «Asignar»-. Sin el permiso, el GET responde 403;
la sala nunca ofrece el modal de «Resolver» a quien no lo tiene, así que en la práctica nadie sin
el permiso llega a pedir este endpoint desde la UI.

## Privacidad (Ley 21.719)

Sin datos nuevos: el endpoint sólo expone `id`, `nombre` y `texto` de `PlantillaCierre`, el mismo
catálogo redactado por la jefatura sin datos de un caso concreto (ver el spec del panel). No se
persiste qué plantilla se eligió -igual que en el panel-: `AccionesDeSalaController::resolver()`
no cambia de firma, sólo recibe `nota` como texto libre, precargado o no.

## Accesibilidad

- El nuevo `<select>` en `ModalDeMotivo.tsx` lleva `<label>` visible («Plantilla de cierre»)
  asociado por `id`/`htmlFor` (mismo patrón que `Campo.tsx`), con `helperText` («Rellena la nota;
  puedes editarla antes de guardar») enlazado por `aria-describedby`.
- Al elegir una plantilla, una región `aria-live="polite"` (`sr-only`, mismo patrón que
  `Eventos.tsx`) anuncia en texto «Se cargó la plantilla: {nombre}.» -confirma el efecto para quien
  usa lector de pantalla, no sólo el cambio visual del textarea debajo (WCAG 1.3.1: no depender
  sólo de la relación espacial entre el selector y el campo).
- El foco no se mueve al elegir: queda en el `<select>`, que es donde ya estaba el usuario;
  el textarea sigue siendo editable con Tab desde ahí, como cualquier formulario.
- El selector es OPCIONAL y su ausencia (tipo sin plantillas, o error de red al pedirlas) no
  bloquea el flujo de nota libre: el modal sigue funcionando exactamente igual que hoy si el GET
  falla o no hay plantillas para el tipo.

## Fuera de alcance

- `ModalDeMotivo` en su uso de «Cancelar el incidente» no lleva selector: sólo se pasa la nueva
  prop opcional (`urlDePlantillas`) desde el uso de «Resolver» en `Tablero.tsx`.
- No se toca `store.ts`, `useSalaEnVivo.ts`, `sala/tipos.ts`, `SalaData.php`, `ArmadorDeSala.php`,
  `RolesSeeder.php` ni `config/avisos.php` (archivos de otros agentes de esta tanda).
- No se genera una Data class nueva ni se corre `npm run types:generate` para este endpoint (ver
  «Cómo llegan las plantillas» arriba): el tipo del payload se declara a mano en
  `ModalDeMotivo.tsx`, igual que `OpcionesDelMapa` en `MapaDeLaSala.tsx`.
