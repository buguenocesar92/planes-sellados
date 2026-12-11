# Reproducir un incidente cerrado — spec (2026-09-27)

Backlog: `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` (sección «Consola ·
sala de operaciones», ítem 💡 «Reproducir un incidente completo»);
`.superpowers/sdd/funcionalidades-faltantes-2026-09-27.md`, P3.

## Qué

Una pantalla de revisión, para después de cerrado el caso, con una línea de tiempo animable de
un incidente: cuándo entró, cuándo se asignó, cuándo llegó la patrulla, cada cambio de estado, y
el recorrido GPS del móvil mientras lo atendía, sobre el mapa. Es para supervisión y jefatura,
nunca para la operación en vivo (para eso ya está la sala).

## Por qué

La sala ya reproduce el recorrido de un TURNO completo (spec
`2026-09-23-mapa-de-la-sala-paridad-con-filament`), pero un turno dura horas y mezcla varios
casos. Revisar un incidente puntual —un reclamo, un sumario, una duda de la Dirección sobre qué
pasó con un caso— obliga hoy a abrir el recorrido del turno entero y buscar el tramo a mano. Esta
pantalla acota la reproducción a la ventana real del incidente y junta, en una sola vista, el
historial de la bitácora (qué pasó) con el rastro GPS (por dónde anduvo).

## Dónde va

**Pantalla nueva de la consola** (Inertia + React), no una acción de Filament:

- La reproducción con reproducir/pausar, velocidades y deslizador YA existe hecha en React
  (`resources/js/consola/components/sala/MapaDeLaSala.tsx`, capa «Recorrido»): reconstruir eso en
  Livewire/Filament sería duplicar una UI que ya funciona y ya está probada.
- `App\Filament\Pages\MapaOperativo` deja de existir en cuanto se enciende `consola-react`
  (Fase 4.8, retiro en curso): construir una pantalla nueva ahí es invertir en código con fecha de
  vencimiento.
- El enlace de entrada sí vive en el panel Filament (`EditIncidente`, misma idea que
  «Ver foto de cierre»): un botón «Reproducir en la consola» que abre la pantalla nueva en una
  pestaña — el patrón ya usado para enlazar panel ↔ consola (`config/ziggy.php`,
  «filament.admin.resources.incidentes.edit»).

Ruta: `GET /consola/sala/incidentes/{incidente}/reproduccion` → `consola.sala.reproduccion`.
Página Inertia: `resources/js/consola/pages/ReproduccionDeIncidente.tsx`.

## Datos — reutilizados, no recalculados

- **Bitácora**: `App\Support\Consola\ArmadorDeFicha::armar()` ya arma `FichaDeIncidenteData`
  completa (folio, tipo, patrulla, relato, notas, fotos e `historial` — la traducción de
  `activity('despacho')` a palabras). Esta pantalla reutiliza ese armador entero, sin tocar
  `FichaDeIncidenteData` ni `ArmadorDeFicha` (ambos con cambios en curso de otra sesión en este
  mismo checkout): sólo se CONSUME lo que ya arman.
- **Recorrido GPS**: `App\Support\Mapa\DatosDelMapa::recorrido($turnoId)` ya existe (mismo
  servicio que usan la sala y el panel). Se agrega un método nuevo,
  `DatosDelMapa::recorridoDelIncidente(Incidente $incidente)`, que llama a `recorrido()` y filtra
  los puntos a la ventana `[creado_en, resuelto_en ?? cancelado_en ?? ahora]`: es la única pieza
  de cálculo nueva, y es un filtro sobre datos ya traídos, no una consulta nueva.
- **Tramos del turno**: el código y tipo de vehículo salen de `Turno::vehiculoActual()` (o el
  último tramo si el turno ya cerró), mismo criterio que usa `MapaDeSalaController::recorrido()`.

Estructura de salida (`App\Data\Consola\Sala\Mapa\ReproduccionDeIncidenteData`):

```
ficha: FichaDeIncidenteData   (reutilizada completa)
recorrido: PuntoDeRecorridoData[]
codigo: string                (móvil que atendió, o «Sin patrulla asignada»)
tipo: string                  (TipoVehiculo)
rastro_purgado: bool
```

## Permisos

Permiso propio de Gate, `Permisos::REPRODUCIR_INCIDENTE_CERRADO`
(`reproducir_incidente_cerrado`), **sólo `supervisor` y `jefatura`** — ni operador ni
administrador lo reciben por rol (el administrador ya pasa por el `Gate::before` de Shield). Es
deliberadamente más estrecho que `ver_capas_del_mapa` (que sí tiene el operador): esta pantalla es
de revisión posterior, no de operación, y expone en un solo lugar el historial completo de un
caso junto al rastro de un funcionario identificado.

La ruta exige además, heredado del grupo `consola.*`: sesión, MFA y `access_panel_admin`.

Guardas del controlador:

- Sin el permiso → 403 (`Gate::authorize`).
- Incidente que sigue abierto (`$incidente->estado->estaAbierto()`) → 422: se reproduce cuando se
  cierra, no mientras se está trabajando (evita una segunda ventana a un caso en curso, que ya
  tiene la sala y el modal de ficha).
- Incidente inexistente → 404 por binding implícito de ruta (Laravel estándar).

## Privacidad (Ley 21.719)

- El recorrido GPS es la posición minuto a minuto de un funcionario municipal identificado, y la
  pantalla muestra además la ficha completa: **cada apertura** de esta pantalla, tenga o no turno
  asociado, deja UN evento en `activity('personas')` («reprodujo un incidente cerrado», con
  `incidente_id` y, si hubo patrulla, `turno_id`; nada del reportante). Corrección de la revisión
  final sobre 49ee7b2: antes se reutilizaba «consultó el recorrido GPS de un turno» sólo con
  `turno_id`, y un incidente sin turno no dejaba rastro aunque se viera su ficha.
- Respeta la retención de `vehiculos:purgar-rastro`: si el incidente es más viejo que
  `despacho.rastro_dias` y no quedan puntos en la ventana, `rastro_purgado` va en `true` y la
  pantalla lo dice en palabras («El rastro GPS ya no está disponible: se purgó por el plazo de
  retención»), en vez de mostrar un mapa vacío sin explicación.
- Nada del reportante viaja a esta pantalla: hereda esa garantía de `FichaDeIncidenteData`, que ya
  no tiene ninguna clave con datos del denunciante.
- Acceso registrado: además de la auditoría del recorrido, el permiso mismo (sólo dos roles) es la
  trazabilidad de «quién pudo ver esto»; no hace falta un evento adicional por abrir la ficha
  (ya lo hace `EditIncidente::mount()` en el panel cuando el incidente tiene datos de reportante,
  camino que esta pantalla no toca).

## Accesibilidad (WCAG 2.2 AA)

- **Reproducir/pausar por teclado**: el control es un `<button type="button">` real (no un `div`
  con `onClick`), foco visible con el mismo `focus-visible:outline-2 outline-foco` del resto de la
  consola — Enter y Espacio lo activan sin JS adicional.
- **Alternativa en lista textual**: el historial de la bitácora (`ficha.historial`) se muestra
  SIEMPRE como lista ordenada con hora y título, independiente del mapa; es la misma información
  que el recorrido anima, en texto. Quien no usa el mapa (lector de pantalla, o el rastro está
  purgado) igual reconstruye qué pasó y cuándo.
- **`prefers-reduced-motion: reduce`**: sin avance automático. El deslizador y los botones de ir a
  un hito siguen operables (avance manual, sin animación de intervalo); el botón «Reproducir»
  no se ofrece.
- El resaltado de «qué hito ya ocurrió» en la lista, sincronizado con el instante del recorrido,
  usa texto en negrita (`font-bold`) y `<span class="sr-only">(ya ocurrió)</span>`, nunca sólo
  color.

## Alcance de esta pasada

Hecho: permiso + seeder, `DatosDelMapa::recorridoDelIncidente()`, `ArmadorDeReproduccion`,
`ReproduccionDeIncidenteData`, controlador, ruta, lista blanca de Ziggy, enlace desde
`EditIncidente`, página React con reproducción y lista textual, tests Pest (permiso, incidente
abierto, auditoría, purga) y Vitest de la página.

No incluido (explícitamente fuera de esta pasada, no se inventó): exportar a PDF (ítem del
backlog marcado como que necesita decisión de César, dato personal del funcionario en un
sumario), y una capa de mapa con marcadores por hito con coordenada propia — el mapa dibuja la
línea GPS; los hitos de la bitácora van en la lista textual sincronizada, no como pines nuevos en
el mapa, para no tocar `FichaDeIncidenteData`/`ArmadorDeFicha` mientras otra sesión los edita en
paralelo.
