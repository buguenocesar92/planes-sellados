# Plantillas de cierre por tipo de incidente

Fecha: 2026-09-27 · Backlog ítem 19 (`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:71`).

## Qué

La jefatura mantiene, en el panel Filament, un catálogo de textos de cierre sugeridos por tipo de
incidente («Patrulla concurrió, sin novedad en el lugar», «Se orientó a las partes», etc.). Al
resolver un incidente desde el panel (`IncidentesTable::resolver()`), el operador o el supervisor
ve un selector con las plantillas activas del tipo del incidente; al elegir una, precarga el texto
en el campo «Nota de cierre», que sigue siendo editable antes de guardar. El selector es opcional:
sin plantilla, el flujo actual (nota libre) sigue igual.

## Por qué

`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` ítem 19. La nota de cierre es el
único relato de primera mano que queda en el histórico (`NotaDeCierreVisibleTest`); hoy cada
operador la escribe desde cero para el mismo tipo de caso una y otra vez. Un catálogo por tipo
reduce el tiempo de cierre y homogeneiza el registro sin quitarle al operador la posibilidad de
narrar lo que de verdad pasó.

La consola de sala (`resources/js/consola/components/sala/Tablero.tsx` + `ModalDeMotivo.tsx`)
tiene su **propio** formulario de cierre («Resolver el incidente», que postea a
`consola.sala.resolver`). Esta tarea **no lo toca**: otro agente trabaja en paralelo sobre la
consola. Ofrecer las mismas plantillas ahí queda anotado como siguiente paso en
`docs/PENDIENTE.md`.

## Datos

Tabla nueva `plantillas_cierre`:

| Columna | Tipo | Notas |
|---|---|---|
| `id` | bigint | PK |
| `tipo_incidente_id` | bigint FK → `tipos_incidente.id`, cascade on delete | La plantilla es de UN tipo; borrar el tipo borra sus plantillas |
| `nombre` | string(120) | Lo que ve el operador en el selector («Sin novedad en el lugar») |
| `texto` | string(1000) | El texto que precarga la nota. Longitud acotada a propósito (ver «Validación de largo» abajo) |
| `activo` | boolean, default true | Una plantilla inactiva no se ofrece, pero se conserva |
| `orden` | int, default 0 | Orden dentro del tipo |
| `created_at`/`updated_at` | timestamps | |

Modelo `App\Models\PlantillaCierre`, `belongsTo(TipoIncidente)`, scope `activas()`
(`activo = true`, `orderBy('orden', 'nombre')`). **Ajuste sobre el diseño inicial**: `TipoIncidente`
NO gana una relación inversa (`plantillasCierre(): HasMany`) — `app/Models/TipoIncidente.php` no
está en el alcance de archivos de esta tarea (otro agente lo toca en paralelo, y de hecho lo tocó
mientras se escribía esto) y la relación no hace falta: todo lector de plantillas consulta
`PlantillaCierre::query()->where('tipo_incidente_id', …)` directamente.

**No se persiste qué plantilla se usó al resolver**: el selector sólo precarga texto en el campo
`nota` del formulario existente (`Despachador::resolver()` no cambia de firma). Elegir una
plantilla y no editarla dista una nota corriente sólo en el origen del texto, y ese origen no es un
dato que el histórico necesite guardar.

## Privacidad (Ley 21.719)

Las plantillas son texto de catálogo, redactado por la jefatura ANTES de que exista un incidente
concreto: no pueden llevar nombres, RUT, direcciones ni ningún dato de una persona real, porque se
escriben sin saber a quién van a aplicarse. El límite es editorial (jefatura redacta plantillas
genéricas), no técnico — igual que el resto del catálogo administrable (`TipoIncidente`, sin
detección automática de PII en sus textos tampoco). Documentado en el `helperText` del formulario.

**Validación de largo** (pedido explícito del encargo): `texto` tiene `required`, `minLength(10)`
y `maxLength(1000)` en el formulario Filament, respaldados por `string(1000)` en la migración (el
mismo largo en el motor de datos, no sólo en el cliente). Un texto de una palabra («ok») no sirve
de plantilla reutilizable; un texto de más de 1000 caracteres deja de ser una plantilla y pasa a
ser un informe, que no es lo que este campo precarga.

## Permisos (Shield)

Recurso nuevo `PlantillaCierreResource` (`app/Filament/Resources/PlantillasCierre/`), con su
`PlantillaCierrePolicy` (mismo patrón que `TipoIncidentePolicy`). Permisos generados por Shield:
`view_any_plantilla_cierre`, `view_plantilla_cierre`, `create_plantilla_cierre`,
`update_plantilla_cierre`, `delete_plantilla_cierre` (y el resto que Shield genera por defecto,
sin sembrar a nadie).

- **Jefatura**: los cinco permisos anteriores — mantiene el catálogo (crear, editar, ver, borrar).
  Decisión explícita de este encargo, distinta del patrón de `TipoIncidente` (que en este repo edita
  el supervisor): las plantillas de cierre son redacción, no operación de flota, y quedan con quien
  dirige.
- **Operador y supervisor**: no reciben permisos del recurso (no navegan a «Plantillas de cierre»
  en el menú). Las **usan** desde la acción «Resolver» de `IncidentesTable`, que ya exige
  `despachar_incidente` — permiso que ambos roles tienen. El selector de plantillas no vuelve a
  comprobar Shield: es una lectura de catálogo dentro de una acción ya protegida, igual que
  `OpcionesDeDespacho::paraElSelector()` en `asignar()`.

## Accesibilidad

- El nuevo `Select::make('plantilla_id')` lleva `label` visible («Plantilla de cierre») y
  `helperText` explicando qué hace («Rellena la nota; podés editarla antes de guardar»): confirma
  en palabras el efecto de elegir una opción, no sólo con el cambio visual del textarea (WCAG 1.3.1,
  no depender sólo de la relación espacial entre dos campos).
- El formulario del recurso (`PlantillaCierreForm`) usa los mismos componentes Filament que
  `TipoIncidenteForm` (`TextInput`, `Textarea`, `Select`, `Toggle`), que ya cumplen foco visible,
  contraste y navegación por teclado por ser parte del framework auditado del panel.
- La tabla del recurso (`PlantillasCierreTable`) es de solo lectura tabular: sin imágenes ni
  contenido dinámico que requiera `alt` o `aria-live`.

## Migración

Aditiva (tabla nueva): no requiere `docs/migraciones/*.sql.txt` de revisión de ALTER sobre datos
existentes, pero igual se documenta el `CREATE TABLE` generado por `migrate --pretend` para que
César lo revise antes de aplicarla en un ambiente que no sea el local de desarrollo.

## Fuera de alcance de esta tarea

- La consola de sala no ofrece plantillas (ver «Por qué» arriba). Queda anotado en
  `docs/PENDIENTE.md` como siguiente paso para quien tenga la consola.
- No hay interruptor Pennant: es una extensión aditiva de una acción que ya existe
  (`IncidentesTable::resolver()`), sin cambio de comportamiento cuando no hay plantillas cargadas
  para un tipo (el selector queda vacío/oculto y el flujo de nota libre sigue igual).
