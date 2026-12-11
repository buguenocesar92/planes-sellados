# Sala: legibilidad del mapa y atajos al panel

Fecha: 2026-09-26 · Estado: **propuesto** (sin implementar) · Rama del spec:
`claude/spec-sala-legibilidad`, sobre `fase4-completar` (`82fa0cb`).

Cubre cuatro ítems chicos del backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`
(líneas 72–79): **20** (el rombo de un incidente vencido late también en el mapa), **21** (leyenda de
íconos del mapa), **22** (enlace al panel en la barra de la sala) y **22b** (indicador «hay audio» en
la tarjeta). Manda la skill `inertia-react-design`, no `blade-livewire-design` (CLAUDE.md, «Consola
de operador»); en este checkout no hay copia de esa skill en `.claude/skills/`, así que las reglas de
abajo se apoyan en el código existente y en los candados que ya corren.

Cada requisito cita el archivo y la línea que se verificaron en `82fa0cb`. Si al implementar la línea
se movió, la regla sigue valiendo; la cita es para encontrarla.

## 0. Contexto y objetivo

La sala ya dice casi todo, pero lo dice en un solo sitio cada vez:

- El SLA vencido se ve en la **tarjeta** (borde izquierdo rojo y «■ Vencido · vencido hace N min»,
  `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:74` y `:96-98`) y en el recordatorio
  cada 2 min (`resources/js/consola/sala/alertas.ts:17`, `:115`), pero **no en el mapa**: el marcador
  del incidente no sabe nada del plazo (`resources/js/consola/sala/marcadores.ts:116-118`,
  `necesitaAtencion()` mira sólo pánico y prioridad alta).
- El mapa tiene una «leyenda» que es un **conteo** en texto (`MapaDeLaSala.tsx:365-391`: «N móviles ·
  N incidentes en el mapa · N sin ubicar»), no una explicación de formas, colores e íconos. El
  significado de cada ícono vive sólo en comentarios (`resources/js/consola/sala/iconos.ts:18-41`).
- El enlace «Panel de administración» existe en el `Marco` (`resources/js/consola/components/ui/Marco.tsx:60`,
  `:142-153`), pero la sala **no usa el Marco** (`resources/js/consola/pages/Sala.tsx:1-5`, «Sin el
  Marco: la sala ocupa toda la ventana»), así que desde la sala no hay forma de volver al panel.
- El audio de terreno se ve sólo en la ficha de Filament (widget `CronologiaDeAudio`, montado por
  `app/Filament/Resources/Incidentes/Pages/EditIncidente.php:31-35`). La sala no sabe que existe.

Objetivo: que el operador **lea el mapa sin preguntar**, vea en el mapa lo mismo que la tarjeta ya
le dice del plazo, y salte al panel (portada o ficha con audio) sin salir a buscarlo. Nada de esto
cambia qué datos personales viajan a la sala.

---

## 1. Ítem 20 — El incidente vencido late también en el mapa

### 1.1 Qué se ve

- Cuando un incidente del mapa **pasa a** `vencido` (mismo `evaluarSla()` que la tarjeta,
  `resources/js/consola/sala/sla.ts:23-59`), su marcador:
  1. **late tres veces** con un anillo rojo que se abre por fuera del rombo y se desvanece (≈ 4,8 s),
     y queda quieto;
  2. muestra de forma **permanente** una insignia chica con la forma del nivel, `■`, en la esquina
     inferior derecha (la superior derecha ya la usa el número del grupo, `marcadores.ts:160`);
  3. suma al nombre accesible «, plazo vencido» (`etiquetaDeIncidente()`, `marcadores.ts:131-133`).
- Un **grupo** de incidentes en el mismo punto (`elementoDeGrupo()`, `marcadores.ts:149-166`) lleva
  la insignia y el latido si **alguno** de sus incidentes está vencido, y su nombre accesible pasa a
  «N incidentes en este punto, M con plazo vencido».
- `por_vencer` **no** late ni lleva insignia en esta entrega (ver §5, D-1).

### 1.2 Fuente de verdad en el código

- El nivel sale de `evaluarSla(incidente, umbrales, ahora)` (`sla.ts:23`) y la forma de
  `formaDe('vencido')` (`sla.ts:61-72`): la insignia **no** escribe `■` a mano, la pide a `formaDe()`.
  Así tarjeta y mapa no pueden decir cosas distintas.
- `MapaVivo` ya lee `ahora` del store (`MapaVivo.tsx:164`) y resuelve el mismo problema para la
  posición vieja: un `useMemo` que convierte «qué móviles están viejos» en un texto, y sólo ese texto
  entra a las dependencias del efecto de marcadores (`MapaVivo.tsx:166-172`, deps en `:497`). Se
  replica **exactamente** ese patrón: `vencidos` = ids de incidentes vencidos unidos por coma,
  memorizado sobre `[incidentes, umbrales, ahora]`, agregado a las deps del efecto. Sin esto el efecto
  correría en cada tic de 1 s (`useSalaEnVivo.ts:32`).
- La **clave** del marcador suma el nivel: `i:${id}:…:${estado}:${vencido ? 'v' : 'n'}`
  (`MapaVivo.tsx:434`) y la firma del grupo igual (`:436`). Al cambiar la clave el elemento se
  recrea y la animación, que es acotada, arranca de nuevo **una vez**, en la transición. Es lo que se
  quiere: late al vencer, no para siempre.
- El latido reusa los keyframes que ya existen, `consola-latido-de-panico`
  (`resources/css/consola.css:400-414`): anillo por `box-shadow`, sin tocar opacidad ni color del
  bloque. La clase hoy es una constante privada de `AvisosDeSla.tsx:57`
  (`motion-safe:animate-[consola-latido-de-panico_1.6s_ease-out_3]`); se **mueve** a un módulo
  compartido (`resources/js/consola/sala/latido.ts`, `export const LATIDO`) y la usan los dos:
  la franja/tarjeta de pánico y el marcador. Un solo sitio decide duración e iteraciones.
- El anillo se aplica al hijo que ya está girado (`forma`, `marcadores.ts:107`), no a la raíz del
  botón: la regla de la cabecera de `marcadores.ts:4-8` (la raíz no lleva transformación, MapLibre
  escribe ahí su `translate`) sigue intacta, y el anillo sale con forma de rombo.

### 1.3 Corrección que arrastra: el pulso actual es infinito

El pulso que ya tienen pánico y prioridad alta (`pulso()`, `marcadores.ts:97-102`) usa
`motion-safe:animate-ping`, que en Tailwind es `infinite`. Es el mismo defecto que 211623b le quitó a
la franja de pánico: movimiento que arranca solo, dura más de 5 s, va en paralelo con otro contenido
y no se puede pausar (WCAG 2.2.2). Este ítem lo corrige de paso: `pulso()` pasa a usar `LATIDO` (3
iteraciones) en vez de `animate-ping`. Se conserva el atributo `data-pulso` (lo mira
`MapaVivo.test.tsx:150-164`). La patrulla «en camino» (`marcadores.ts:226-228`) usa el mismo
`pulso()` y queda también acotada; eso sí es decisión (D-2).

### 1.4 Accesibilidad (WCAG 2.2 AA)

- **2.2.2 Pausar, detener, ocultar**: el latido dura < 5 s (3 × 1,6 s) y se detiene solo; no hace
  falta control de pausa. Ningún marcador del mapa queda con animación infinita (§1.3).
- **2.3.3 / preferencia del sistema**: `motion-safe:` en la clase, y además el bloque global de
  `prefers-reduced-motion` de `consola.css:360-368` deja cualquier animación en 0,01 ms como segunda
  red. `sinAnimacion()` (`MapaVivo.tsx:78-80`) no hace falta para esto: es CSS, no JS.
- **1.4.1 Uso del color**: el vencido no se comunica sólo con el rojo ni sólo con movimiento: la
  insignia `■` es **forma** y queda quieta, y el nombre accesible lo dice en texto.
- **1.4.11 Contraste de lo no textual**: la insignia es `bg-red-700` con borde blanco de 2 px, igual
  que el rombo (`marcadores.ts:107`) y el número del grupo (`:160`): el borde blanco la separa de
  cualquier tesela y del propio rombo. Las teselas OSM son claras en los dos temas (`consola.css:421-424`),
  así que la medición es una sola.
- **Sin `transform` animado**: el latido anima `box-shadow`. El motivo de 211623b (la franja se portea
  dentro del `<dialog>`, `consola.css:377-394`) no aplica al mapa, pero usar los mismos keyframes
  evita tener dos animaciones que mantener y no hace falta reescalar nada.
- **4.1.2 Nombre, función, valor**: el cambio de nombre accesible («, plazo vencido») viaja con la
  recreación del elemento; no se agrega una región viva en el mapa (el aviso hablado ya lo da
  `AvisosDeSla`, y duplicarlo sería ruido).

### 1.5 Privacidad

Sin cambios: el marcador usa `folio`, `tipo`, `estado_label` y el plazo, todos ya en
`IncidenteDeSalaData` (`app/Data/Consola/Sala/IncidenteDeSalaData.php:19-44`). Nada del reportante.

### 1.6 Tests candado

- Vitest `resources/js/consola/sala/marcadores.test.ts`:
  - `it('un incidente vencido lleva la insignia ■ de formaDe() y lo dice en su nombre')`
  - `it('un grupo con algún vencido lleva la insignia y cuenta cuántos en su nombre')`
  - `it('ningún pulso del mapa es infinito: usa LATIDO, nunca animate-ping')` — recorre incidente,
    grupo y patrulla en camino y exige que ninguna clase contenga `animate-ping` ni `infinite`.
  - `it('el latido va en el hijo girado, la raíz del botón no lleva animación ni transform')`
- Vitest `resources/js/consola/components/sala/MapaVivo.test.tsx`:
  - `it('al vencer el plazo el marcador se recrea una vez con la insignia; el tic siguiente no lo recrea')`
    — con `vi.setSystemTime` y ticks del store, cuenta creaciones de `Marker`.
- Vitest `resources/js/consola/components/sala/AvisosDeSla.test.tsx`: el test existente
  (`la franja de pánico late con un anillo…`) pasa a comprobar `LATIDO` importado de `latido.ts`, no
  el literal.

### 1.7 Fuera de alcance

Latido para `por_vencer` (D-1); volver a latir con cada recordatorio de 2 min (D-3); sonido en el
mapa (lo da `AvisosDeSla`).

---

## 2. Ítem 21 — Leyenda de íconos del mapa

### 2.1 Qué se ve

- Un `<details>` **plegado por defecto**, «Leyenda del mapa», en la esquina inferior izquierda del
  propio mapa (la derecha la ocupan el zoom y la atribución de MapLibre; arriba a la izquierda está
  «Maximizar», `MapaVivo.test.tsx:241`). Va **dentro** de `MapaVivo`, como la barra y el panel de
  capas, para que acompañe al mapa a pantalla completa (`MapaVivo.test.tsx:407`).
- Contenido, en grupos con título:
  1. **Incidentes — color de prioridad**: Pánico, Alta, Media, Baja, cada uno con una muestra de rombo.
  2. **Incidentes — tipo**: un renglón por ícono (Robo, Hurto, VIF, …, Cámara, Otro).
  3. **Señales del incidente**: número (varios en el mismo punto), latido (pide atención),
     insignia `■` (plazo vencido, §1).
  4. **Patrullas — estado**: Disponible, En camino, En sitio, Fuera de servicio; más «translúcida =
     posición de hace más de 5 min» y «anillo celeste = seguida».
  5. **Patrullas — vehículo**: Auto, Moto, Bicicleta.
  6. **Límite comunal**: línea roja (`dibujarLimite`, importado en `MapaVivo.tsx:32`).
  7. Con la capa `recorrido`: inicio, fin y evento (`COLOR_DE_PUNTO`, `marcadores.ts:266`).
- La leyenda no aparece en `calor` ni `cobertura`: esas capas ya se explican en texto
  (`MapaDeLaSala.tsx:377-380`).

### 2.2 Fuente de verdad en el código (una sola tabla)

Hoy los colores viven en `COLOR_DE_PRIORIDAD` y `COLOR_DE_ESTADO_DE_PATRULLA` (`marcadores.ts:16-29`,
privados), los íconos en `ICONO_DE_INCIDENTE` e `ICONO_DE_VEHICULO` (`iconos.ts:17`, `:53`) y los
nombres **en ningún lado del cliente** salvo comentarios. Regla: la leyenda **itera** las mismas
tablas que usan los marcadores; no se escribe una lista aparte.

- `iconos.ts`: cada entrada pasa de `string` a `{ svg: string; etiqueta: string }` (la etiqueta sale
  del comentario que ya está encima). `iconoDeIncidente()` e `iconoDeVehiculo()` conservan su firma
  y devuelven `.svg`, así que `marcadores.ts` no cambia de llamada.
- `marcadores.ts`: `COLOR_DE_PRIORIDAD` y `COLOR_DE_ESTADO_DE_PATRULLA` pasan a
  `{ clase: string; etiqueta: string }` y se **exportan**; `rombo()`, `colorDePatrulla()` y el globo
  del grupo (`:186`) leen `.clase`. Se exporta además `LEYENDA_DEL_MAPA`, **derivada** de esas tablas
  (un `Object.entries(...).map(...)`), nunca un literal.
- La muestra de cada renglón se arma con las mismas funciones de construcción (`capa()`, `rombo()`),
  exportando una variante `muestraDeIncidente(codigo, prioridad)` / `muestraDePatrulla(estado, tipo)`
  que devuelve el mismo DOM que el marcador, sin botón ni listener. El componente React la monta con
  un `ref` (igual que MapLibre monta los marcadores). `innerHTML` sigue recibiendo sólo SVG constantes
  (`marcadores.ts:10-11`).
- **Nombres que ya existen en el servidor**: las etiquetas de estado de patrulla duplican
  `App\Enums\EstadoDespacho::label()` (`app/Enums/EstadoDespacho.php:28-31`) y las de tipo duplican el
  `nombre` de `TiposIncidenteSeeder` (`database/seeders/TiposIncidenteSeeder.php:37-49`). Para que no
  se desincronicen sin que nadie se entere, un test Pest las compara (§2.5), con el mismo patrón que
  `ContratoDeTiposDeTerrenoTest` (lee el `.ts` desde PHP). Alternativa: que el servidor las mande en
  `SalaData`; ver D-4.
- `COLOR_DE_ESTADO` de `capasDelMapa.ts:23-28` (hex para el rastro, GeoJSON) es un **segundo** mapa de
  color por estado. Esta tarea agrega un test de paridad (`#15803d` ↔ `bg-green-700`, etc.) en lugar
  de fusionarlos: MapLibre necesita hex y Tailwind clases.

### 2.3 Accesibilidad (WCAG 2.2 AA)

- **1.4.1**: cada renglón es muestra **+ texto**; ningún significado queda sólo en el color. Las
  muestras van `aria-hidden` (el texto es la información).
- **1.3.1**: estructura con `<h3>` por grupo y `<ul>` por lista; el `<summary>` es el nombre del
  control. `<details>` nativo: abre y cierra con teclado y **sin JavaScript** (regla del repo: «todo
  componente debe funcionar sin JS antes de animarse»).
- **2.4.3 / 2.1.1**: el `<summary>` entra al orden de tabulación **después** de los controles del mapa
  y antes de los marcadores, sin `tabindex` positivo.
- **1.4.11 y modo oscuro**: el panel usa los tokens de superficie de la consola (`bg-superficie`,
  `text-texto`, `border-borde`, los mismos de `MapaDeLaSala.tsx:405-418`), que cambian con el tema.
  Las muestras llevan su borde blanco de 2 px (como el marcador), que las separa del fondo oscuro:
  `bg-blue-700` o `bg-gray-500` solos contra la superficie oscura podrían quedar bajo 3:1. Se mide con
  `e2e/tests/consola-accesibilidad.spec.ts` en los dos modos (`prepararModo`, `:102`) con la leyenda
  **abierta**.
- **1.4.10 / 1.4.4**: en ventanas angostas o con zoom de texto, el panel tiene alto máximo y scroll
  propio; no tapa los controles de zoom.
- **Recordar si quedó abierta**: opcional, `localStorage` con `try/catch`, como `sonido.ts`
  (`leerPreferencia`/`guardarPreferencia`). Es una comodidad por persona; sin almacenamiento, se abre
  plegada.

### 2.4 Privacidad

Sin datos: la leyenda es catálogo y constantes. Cero props nuevas si se elige la opción A de D-4.

### 2.5 Tests candado

- Vitest `resources/js/consola/sala/marcadores.test.ts`:
  - `it('la leyenda tiene un renglón por cada clave de las tablas que dibujan los marcadores')` —
    compara `LEYENDA_DEL_MAPA` contra `Object.keys` de las cuatro tablas; agregar un ícono sin
    etiqueta falla.
  - `it('la muestra de la leyenda es el mismo DOM que el marcador, sin botón')` — clases de
    `muestraDeIncidente('robo','alta')` iguales a las del rombo de `elementoDeIncidente()`.
  - `it('ningún renglón de la leyenda depende sólo del color: todos tienen texto')`.
- Vitest `resources/js/consola/sala/capasDelMapa.test.ts`:
  `it('el color hex del rastro corresponde a la clase del marcador para cada estado')`.
- Vitest `resources/js/consola/components/sala/MapaVivo.test.tsx`:
  `it('la leyenda está plegada, se abre con teclado y va dentro del mapa (sale con él a pantalla completa)')`,
  `it('en calor y cobertura no muestra la leyenda de marcadores')`.
- Pest `tests/Feature/Consola/LeyendaDelMapaAlDiaTest.php`:
  `it('cada código del catálogo tiene ícono y etiqueta en iconos.ts')` y
  `it('las etiquetas de estado de patrulla de la leyenda coinciden con EstadoDespacho::label()')`.
- E2E: `e2e/tests/consola-accesibilidad.spec.ts` agrega el caso «sala con la leyenda abierta» a los
  modos claro y oscuro.

### 2.6 Fuera de alcance

La leyenda del mapa de Filament (`resources/js/mapa.js`); leyenda para calor/cobertura; tooltip por
ícono sobre el marcador (el `title` y el nombre accesible ya lo cubren, `marcadores.ts:125-126`).

---

## 3. Ítem 22 — Enlace al panel en la barra de la sala

### 3.1 Qué se ve

En `BarraDeSala`, en el grupo de la derecha (`BarraDeSala.tsx:77-88`), junto a «Escritorio», un
enlace **«Panel»** (texto visible; nombre accesible «Panel de administración», el mismo del Marco).
Visible **sólo** si el usuario declara `access_panel_admin`.

### 3.2 Fuente de verdad en el código

- **Quién puede**: el panel lo abre quien pasa `User::canAccessPanel()`, que es
  `access_panel_{id}` = `access_panel_admin`, o el administrador (`app/Models/User.php:53-60`). El
  cliente recibe ese permiso en `auth.usuario.permisos` (`app/Http/Middleware/HandleInertiaRequests.php:95-107`,
  `app/Data/Consola/UsuarioDeConsolaData.php:42-49`, que al administrador le entrega la lista completa).
  El Marco decide con `permisos.includes('access_panel_admin')` (`Marco.tsx:60`). La barra usa
  `usePermiso('access_panel_admin')` (`resources/js/consola/lib/permisos.ts:36-40`): mismo criterio,
  sin copiar el `includes`. Como dice ese archivo (`:4-15`), esto sólo esconde; la barrera es Filament.
- **Dirección**: `ruta('filament.admin.pages.dashboard')`, que **ya** está en la lista blanca de Ziggy
  (`config/ziggy.php:55-57` y `:91`) y ya es la excepción aceptada por `ZiggyListaBlancaTest`
  (`tests/Feature/Consola/ZiggyListaBlancaTest.php:136`, `:161`). No hay cambio de servidor.
- **`<a>` y no `<Link>`**: el panel es Filament, no Inertia; una visita de Inertia pintaría el HTML en
  un modal. Mismo motivo y mismo comentario que `Marco.tsx:143-147`.

### 3.3 Accesibilidad (WCAG 2.2 AA)

- **2.5.8 Tamaño del objetivo**: `min-h-[32px]`, como «Escritorio» (`BarraDeSala.tsx:78`).
- **2.4.4 Propósito del enlace**: el texto visible es «Panel» y el nombre accesible «Panel de
  administración»; **2.5.3** se cumple porque el nombre accesible **contiene** el texto visible.
- **3.2.5 / 2.4.4** si se abre en otra pestaña (D-5): el nombre accesible lo avisa («…, se abre en otra
  pestaña»), igual que las fotos de la ficha tras 211623b.
- **2.4.7 / 1.4.11**: el foco usa `focus-visible:outline-foco` como los demás controles de la barra.

### 3.4 Privacidad

Ninguna: no se agrega ninguna ruta ni prop nueva al navegador.

### 3.5 Tests candado

- Vitest `resources/js/consola/components/sala/BarraDeSala.test.tsx` (hoy mockea `useRuta`, `:6`;
  habrá que mockear también `usePage` o `usePermiso`):
  - `it('sin access_panel_admin no ofrece el enlace al panel')`
  - `it('con access_panel_admin ofrece «Panel» como <a> (no Link de Inertia) hacia la portada del panel')`
  - Si D-5 se decide por otra pestaña: `it('el enlace al panel avisa que se abre en otra pestaña')`.
- Pest: ninguno nuevo. `ZiggyListaBlancaTest` ya cubre que la ruta sea la única del panel publicada.

### 3.6 Fuera de alcance

Atajo de teclado para ir al panel (`atajos.ts` es un solo archivo y cada tecla es decisión, E-O8);
enlace inverso panel → sala (ya existe, spec `2026-09-23-sala-permisos-cola-llegada-design.md` §1).

---

## 4. Ítem 22b — Indicador «hay audio» en la tarjeta

### 4.1 Qué se ve

- En la tarjeta del incidente (`TarjetaDeIncidente.tsx`), una fila más en el `<dl>` (`:88-119`):
  **«Audio · Hay grabación · Ver en el panel»**, donde «Ver en el panel» es un enlace a la ficha del
  incidente en Filament (`EditIncidente`), que es donde está el widget «Cronología de audio».
- Nada más: ni duración, ni cuántos tramos, ni quién grabó, ni la transcripción, ni la ruta del
  archivo, ni un reproductor.
- Visible sólo para quien tiene `widget_cronologia_de_audio` (el permiso que decide **quién ve que hay
  audio**, `app/Filament/Widgets/CronologiaDeAudio.php:30-34`, sembrado en
  `database/seeders/RolesSeeder.php:75-77`). El enlace, además, sólo si puede abrir la ficha (§4.2).
- Con `grabacion-de-terreno` apagado (`config/features.php:74`) no llegan audios nuevos, pero los que
  ya existan siguen mostrándose: el interruptor gobierna la grabación, no la lectura de lo guardado.

### 4.2 Fuente de verdad en el código

**Dato en el servidor, por persona.** `IncidenteDeSalaData` (`app/Data/Consola/Sala/IncidenteDeSalaData.php:19-44`)
gana un campo:

```php
/** true/false sólo para quien tiene widget_cronologia_de_audio; null para el resto (no le corresponde saberlo). */
public ?bool $hay_audio,
```

- `fromIncidente()` recibe si quien mira puede saberlo. Si no puede, `null` **sin consultar**. Si
  puede, lee un `withExists` (ver abajo) o, si no vino cargado, un `exists()`.
- `Incidente` no tiene relación con audios (`app/Models/Incidente.php`, grep sin resultados): se
  agrega `audios(): HasMany` hacia `AudioDeTerreno` (`app/Models/AudioDeTerreno.php:27`,
  `incidente_id`).
- Los **tres** lugares que arman el dato lo hacen dentro de una petición con usuario:
  `ArmadorDeSala::armar()` (`app/Support/Consola/ArmadorDeSala.php:20-30`, llamado por
  `SalaController::sala()` y `::estado()`, `app/Http/Controllers/Consola/SalaController.php:32`, `:40`)
  y `AccionesDeSalaController::responder()` (`app/Http/Controllers/Consola/AccionesDeSalaController.php:219`).
  `armar()` pasa a recibir el `User` y, sólo si puede, agrega `withExists(['audios as hay_audio'])` al
  query ya existente: una subconsulta, no una por incidente (mismo cuidado que el test de consultas
  de `SalaDataTest.php:131`).
- Qué cuenta como «hay»: cualquier fila de `audios_de_terreno` del incidente, igual que el widget, que
  consulta sin filtrar por archivo (`CronologiaDeAudio.php:92-97`). Si todos los tramos se purgaron,
  el widget sigue mostrando la grabación como registro; el indicador también. Ver D-6.

**Tipos.** `IncidenteDeSalaData` es de las que generan TypeScript: tras el cambio,
`php artisan typescript:transform` (o `npm run types:generate`) y se commitea
`resources/js/consola/types/generated.d.ts`; lo cobra `TiposGeneradosAlDiaTest`. `Incidente` en el
cliente es ese tipo (`resources/js/consola/sala/tipos.ts:18`), así que el campo llega solo.

**En vivo.** Los eventos de incidente se arman a mano en el reductor:

- `incidente/creado` construye el incidente campo por campo (`resources/js/consola/sala/store.ts:155-170`):
  se agrega `hay_audio: null` (un incidente recién creado no tiene audio, y `null` = «no decidido»; la
  tarjeta sólo pinta con `true`).
- `incidente/asignado` y `incidente/estado` copian el incidente actual (`store.ts:172-199`): conservan
  el valor.
- `incidente/actualizado` reemplaza el incidente completo con lo que devuelve el servidor
  (`store.ts:200-206`), que ya viene calculado para quien hizo la acción.
- **Audio que llega con la sala abierta**: el servidor ya emite `audio.recibido` por `central`
  (`app/Events/AudioDeTerrenoRecibido.php:32-60`), con `incidente_id` y sin contenido. `useSalaEnVivo`
  (`resources/js/consola/sala/useSalaEnVivo.ts:106-110`) agrega
  `.listen('.audio.recibido', …)` → `despachar({ tipo: 'incidente/audio', id })`, y el reductor pone
  `hay_audio: true` si el incidente está en la sala (si no está, no hace nada). La escucha se registra
  **únicamente** si `usePermiso('widget_cronologia_de_audio')`: quien no tiene el permiso no registra
  el listener, su servidor le manda `null` y su store nunca pasa a `true`. El `null` de un incidente
  creado en vivo (abajo) se vuelve `true` con el primer tramo, para quien sí escucha.
- `sala/tipos.ts` es el contrato a mano de los payloads de Reverb (CLAUDE.md, «Consola de operador»):
  se agrega `PayloadAudioRecibido` con **sólo** las claves que la sala usa (`id`, `incidente_id`),
  comentado como contrato de `AudioDeTerrenoRecibido::broadcastWith()`. La lista cerrada de claves del
  servidor ya la fija `tests/Feature/EventosDeAudioTest.php`; no se toca el evento.
- La reconciliación (`GET /consola/sala/estado`) vuelve a traer el valor correcto: cualquier
  desincronización se cura sola.

**Enlace a la ficha.** La ruta es `filament.admin.resources.incidentes.edit` (slug `incidentes`,
`app/Filament/Resources/Incidentes/IncidenteResource.php:46`, página `edit` en `:91`). **No** está en
la lista blanca de Ziggy (`config/ziggy.php:67-92`) y `ZiggyListaBlancaTest` falla si aparece otra
ruta `filament.*` que la portada (`:136`, `:161`). Dos caminos; ver D-7:

- **A (recomendado)**: agregar esa ruta concreta a `config/ziggy.php` con su motivo en el comentario
  de cabecera, y ampliar la excepción de `ZiggyListaBlancaTest` a esas dos rutas, nombradas. Publica
  que existe `/admin/incidentes/{record}/edit`, que ya es la forma estándar de Filament.
- B: que el servidor mande la URL armada en un campo por incidente. Se descarta: `incidente/creado` en
  vivo no la traería, y sería una URL del panel en cada payload.

El enlace se muestra sólo si además de `widget_cronologia_de_audio` el usuario declara
`access_panel_admin` **y** `update_incidente`: `EditIncidente` exige `update`
(`app/Policies/IncidentePolicy.php:30-33`), y ofrecer un enlace que responde 403 «es decirle a la
persona que el sistema está roto» (`Marco.tsx:55-56`). Sin esos permisos se ve «Hay grabación» sin
enlace. `<a>`, no `<Link>` (panel Filament).

> **Hallazgo al escribir este spec** (no se arregla acá): jefatura tiene `escuchar_audio_de_terreno` y
> `descargar_audio_de_terreno` (`RolesSeeder.php:126-127`, `:159`) pero **no** `update_incidente`, y el
> widget sólo se monta en `EditIncidente`, que exige `update`. Hoy jefatura no puede llegar a la
> cronología de audio. Ver D-8.

### 4.3 Accesibilidad (WCAG 2.2 AA)

- **1.1.1 / 1.4.1**: nada de emoji ni ícono solo; «Hay grabación» es texto. Si se agrega un ícono de
  micrófono, va `aria-hidden` y como SVG constante (misma regla de `iconos.ts:4-7`), nunca emoji.
- **2.4.4 Propósito del enlace**: el nombre accesible incluye el folio: «Ver el audio del incidente
  2026-000123 en el panel» (el texto visible «Ver en el panel» queda contenido, 2.5.3). Varias
  tarjetas no dan enlaces con el mismo nombre.
- **2.5.8**: el enlace hereda el alto mínimo de 32 px de los botones de la tarjeta (`botonChico`,
  `TarjetaDeIncidente.tsx:53`).
- **Clic dentro de la tarjeta**: el `<article>` selecciona al hacer clic (`:67-68`); el enlace no debe
  robar esa selección ni al revés (mismo cuidado que los botones de acción que ya viven ahí).

### 4.4 Privacidad (Ley 21.719)

- En la sala viaja **un booleano** y sólo a quien tiene el permiso de saberlo. Nunca la transcripción,
  la ruta, la duración, el nombre de quien grabó ni la huella de custodia.
- Nada del reportante (regla de `IncidenteDeSalaData.php:13-16`; `SalaDataTest.php:34-58` sigue
  exigiendo que `Juana`/`+5691` no aparezcan).
- **Límite honesto**: `audio.recibido` ya llega por `central` a **todo** suscriptor con
  `view_any_incidente` (`routes/channels.php:23-25`), tenga o no `widget_cronologia_de_audio`, y trae
  `grabado_por` (nombre, no correo). Este spec **no amplía** eso, pero tampoco lo cierra: esconder el
  listener en el cliente no es una barrera. Separarlo es D-9.

### 4.5 Tests candado

- Pest `tests/Feature/Consola/SalaDataTest.php`:
  - la lista exacta de claves (`:45-52`) suma `hay_audio`, con su comentario de por qué no es dato
    personal;
  - `it('hay_audio es null para quien no tiene widget_cronologia_de_audio, y no consulta audios')`;
  - `it('hay_audio es true con un tramo del incidente y false sin ninguno, para quien tiene el permiso')`;
  - `it('ArmadorDeSala::armar() resuelve hay_audio con una sola subconsulta, no una por incidente')`.
- Pest `tests/Feature/Consola/AccionesDeSalaTest.php`:
  `it('la respuesta de una acción calcula hay_audio para quien la hizo')`.
- Pest `tests/Feature/Consola/SalaDataTest.php` o nuevo `IndicadorDeAudioSinContenidoTest.php`:
  `it('nada del audio salvo el booleano llega a la sala: ni transcripción, ni ruta, ni grabado_por')`
  — crea audio con transcripción y busca esos textos en el JSON de `sala` y de `estado`.
- Pest `tests/Feature/Consola/ZiggyListaBlancaTest.php` (si D-7 = A): la excepción nombra exactamente
  `filament.admin.pages.dashboard` y `filament.admin.resources.incidentes.edit`; cualquier otra
  `filament.*` sigue fallando.
- Pest `tests/Feature/Consola/TiposGeneradosAlDiaTest.php`: sin cambios, cobra el `.d.ts` regenerado.
- Vitest `resources/js/consola/sala/store.test.ts`:
  `it('incidente/creado nace con hay_audio null')`, `it('incidente/audio marca hay_audio true')`,
  `it('incidente/audio de un incidente que no está en la sala no hace nada')`.
- Vitest `resources/js/consola/sala/useSalaEnVivo.test.tsx`:
  `it('sin widget_cronologia_de_audio no escucha .audio.recibido')`,
  `it('con el permiso, .audio.recibido marca el incidente')`.
- Vitest `resources/js/consola/components/sala/TarjetaDeIncidente.test.tsx`:
  `it('con hay_audio true y el permiso muestra «Hay grabación» y el enlace con el folio en el nombre')`,
  `it('sin update_incidente muestra «Hay grabación» sin enlace')`,
  `it('con hay_audio null o false no muestra nada')`.

### 4.6 Fuera de alcance

Reproducir o leer audio en la sala; cuántos tramos o cuánto duran; indicador en el mapa; ficha de la
sala (`FichaDeIncidente`) con audio; cambiar el canal de `audio.recibido` (D-9); arreglar el acceso de
jefatura a la cronología (D-8).

---

## 5. Decisiones abiertas para César

Ninguna bloquea el ítem 22. Las demás tienen una recomendación, que es lo que se implementa si no hay
respuesta.

- **D-1 (ítem 20)** ¿Late también `por_vencer`? Recomendación: **no**; sólo la insignia `▲` quieta
  sería posible, pero un mapa con muchos triángulos pierde la señal. Queda como está: sólo vencido.
- **D-2 (ítem 20)** La patrulla «en camino» hoy pulsa sin fin. Con §1.3 pasaría a tres latidos al
  cambiar de estado. Recomendación: **aceptar**; el color ámbar y el rastro siguen diciendo que se
  mueve. La alternativa (quitarle el pulso) también cumple 2.2.2.
- **D-3 (ítem 20)** ¿Vuelve a latir con cada recordatorio de 2 min (`alertas.ts:17`)? Recomendación:
  **no** en esta entrega; si se pide, se hace recreando el marcador sólo si el incidente no está
  «Enterado» (`alertas.ts:115`).
- **D-4 (ítem 21)** ¿Etiquetas de la leyenda en el cliente con test de paridad (A) o enviadas por el
  servidor en `SalaData` (B)? Recomendación: **A**. B sigue al instante un cambio de nombre que haga
  la Dirección en el catálogo, pero agrega una prop y un tipo generado.
- **D-5 (ítem 22)** ¿«Panel» abre en la misma pestaña (como el Marco) o en otra? Recomendación:
  **otra pestaña**: salir de la sala corta Reverb, la sirena y los recordatorios. El Marco se queda
  como está (fuera de la sala no hay nada vivo que perder).
- **D-6 (ítem 22b)** Si todos los tramos se purgaron, ¿sigue «Hay grabación»? Recomendación: **sí**,
  como «Hubo grabación (borrada por plazo)» si se quiere distinguir; mismo criterio que el widget.
- **D-7 (ítem 22b)** Publicar `filament.admin.resources.incidentes.edit` en Ziggy (A) o no poner
  enlace y sólo el texto (C). Recomendación: **A**.
- **D-8 (hallazgo)** Jefatura tiene permiso de escuchar y descargar audio pero no llega a la ficha que
  lo muestra. ¿Se le monta el widget en otra página (una `ViewIncidente` de sólo lectura) o se acepta
  que la entrega de audio pase por supervisor? Fuera de este spec; afecta al panel.
- **D-9 (privacidad)** ¿Mover `audio.recibido` a un canal propio autorizado por
  `widget_cronologia_de_audio`, y sacar `grabado_por` del payload? Hoy lo recibe todo `central`. Fuera
  de este spec; toca `EventosDeAudioTest` y el widget (`CronologiaDeAudio.php:64-69`). **RESUELTO** (canal `central.audio`,
  `grabado_por` se conserva porque el canal ya sólo llega a quien ve la cronología; ver `docs/PENDIENTE.md`).

---

## 6. Plan de tareas (TDD, una por ítem)

Orden sugerido: 22 → 20 → 21 → 22b (de menor a mayor superficie). Cada tarea: primero los tests
candado de su sección en rojo, después el código, `npm run test:js`, `php artisan test --compact` de
los archivos tocados, `vendor/bin/pint --dirty --format agent` si hubo PHP, y un commit.

1. **T22 — Enlace al panel en la barra.** Tests de §3.5 → `BarraDeSala.tsx` con `usePermiso` y `<a>`.
   Sin cambios de servidor.
2. **T20 — Vencido en el mapa y pulso acotado.** Extraer `LATIDO` a `sala/latido.ts` (AvisosDeSla la
   importa); tests de §1.6 → `marcadores.ts` (insignia, nombre, `pulso()` con `LATIDO`) →
   `MapaVivo.tsx` (`vencidos` memorizado, clave con nivel). Verificar en navegador con y sin
   `prefers-reduced-motion`.
3. **T21 — Leyenda.** Tests de §2.5 → `iconos.ts` y `marcadores.ts` a tablas con etiqueta y
   `LEYENDA_DEL_MAPA` derivada → componente `LeyendaDelMapa.tsx` dentro de `MapaVivo` →
   `LeyendaDelMapaAlDiaTest` → caso nuevo en `consola-accesibilidad.spec.ts` (claro y oscuro).
4. **T22b — Indicador de audio.** Tests Pest de §4.5 → relación `Incidente::audios()`,
   `IncidenteDeSalaData::$hay_audio`, `ArmadorDeSala::armar(User)`, `SalaController` y
   `AccionesDeSalaController` pasando el usuario → `typescript:transform` y commit del `.d.ts` →
   Ziggy (si D-7 = A) → tests Vitest → `store.ts` (`incidente/audio`), `tipos.ts`
   (`PayloadAudioRecibido`), `useSalaEnVivo.ts`, `TarjetaDeIncidente.tsx`.
