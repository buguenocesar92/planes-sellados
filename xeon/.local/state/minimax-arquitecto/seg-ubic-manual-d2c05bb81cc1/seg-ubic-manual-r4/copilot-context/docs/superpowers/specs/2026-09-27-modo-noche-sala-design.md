# Modo noche de la sala (`/consola/sala`)

Fecha: 2026-09-27 · Estado: **propuesto e implementado en esta rama** · Backlog:
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:95` («Modo noche de la central: tema
oscuro de bajo brillo y sonidos más suaves de 00 a 07 h») y
`.superpowers/sdd/funcionalidades-faltantes-2026-09-27.md` (P3, «Modo noche de la central»).

## 0. Qué hay hoy de tema claro/oscuro (revisado antes de escribir código)

La consola **ya tiene modo oscuro automático**, sin conmutador propio, documentado en
`resources/css/consola.css:200-267`: sigue `prefers-color-scheme` con un bloque `@media`
que reescribe los `--muni-*`/`--consola-*`. El propio archivo dice, a propósito, por qué
**no** hay un conmutador manual: el patrón habitual para que un conmutador no parpadee es
un `<script>` en línea en el `<head>` que lee `localStorage` antes del primer pintado, y
eso obliga a abrir `'unsafe-inline'` en la CSP — algo que la consola no está dispuesta a
pagar «para cambiar el aspecto de una pantalla». El test `e2e/tests/consola-accesibilidad.spec.ts:94-100`
repite la misma razón y mide el modo con `page.emulateMedia()`, no con una clase.

Con el oscuro ya puesto:

- **Fondo casi negro**: `--marca-fondo-oscuro: #081418` / superficies `#0f2025`, `#0d1c20`,
  `#142a30` (`consola.css:107-110`). Ya es oscuro de verdad, no un gris medio.
- **Sin blancos puros**: el texto en oscuro es `#eaf5f3` (no `#fff`); `--muni-on-accent` y
  `--consola-peligro-txt` usan `--marca-tinta-profunda` (~`#08252b`), nunca blanco puro
  (`consola.css:221-265`). **Esto ya está resuelto por el oscuro existente**, modo noche no
  necesita tocarlo.
- **El semáforo y las alertas de SLA usan clases `dark:` de Tailwind directas**
  (`AvisosDeSla.tsx:31-36`, `bg-red-950`/`text-red-50`/etc.), no los tokens `--muni-*`. En
  este proyecto el modo oscuro de Tailwind es el que trae `@import 'tailwindcss'` por
  defecto: **basado en `prefers-color-scheme`, no en una clase** (no hay `.dark` en ningún
  lado del repo: `consola.css:208-211` lo dice explícitamente — «tampoco hay bloque `.dark`
  ni `[data-theme]`»). Esto importa para el punto 2.
- **Lo único que el oscuro NO atenúa hoy es el mapa**: las teselas raster de OSM son
  «claras siempre, con o sin `prefers-color-scheme`» (comentario de
  `consola.css:421-429`, sobre el control de atribución de MapLibre). Es la única pieza de
  la sala que sigue deslumbrando de noche pase lo que pase con el tema.

**Conclusión: el oscuro existente ya cubre «fondo casi negro» y «sin blancos puros». Lo
único que un modo noche puede aportar de verdad es (a) un fondo todavía más oscuro para
quien prefiere menos brillo, y (b) atenuar el mapa, que hoy el oscuro no toca en absoluto.**
No se descarta la funcionalidad (sí aporta algo), pero se acota a eso.

## 1. Por qué SÍ vale la pena un interruptor manual (y no solo automatismo)

El punto 0 explica por qué la consola decidió no tener un conmutador de tema. La razón
(evitar `'unsafe-inline'` con un script de arranque) sigue siendo válida y **este cambio no
la reabre**: la consola es una SPA sin renderizado en servidor (Inertia CSR puro, sin
`renderToString` para `/consola`), así que no hay HTML ya pintado por el servidor del que
«destellar»: el `<div id="app">` está vacío hasta que React monta, y React monta con el
estado ya leído de `localStorage` en el **primer render** (mismo patrón que
`sala/sonido.ts` + `useState(leerPreferencia)` en `Sala.tsx:59`, que ya existe y no
parpadea). No hace falta ningún `<script>` en el `<head>` ni tocar la CSP.

Aun así, para no reabrir el problema real que preocupaba (que un manual quede
desincronizado con todo lo que usa `dark:` de Tailwind, incluidos archivos que esta tarea
no toca — `TarjetaDeIncidente.tsx`, `LeyendaDelMapa.tsx`, etc. — porque `dark:` en este
proyecto sigue sólo `prefers-color-scheme`, nunca una clase), **modo noche se diseña como
una capa EXTRA que sólo tiene efecto cuando el sistema YA está en oscuro**. Si el sistema
está en claro, el interruptor existe y guarda la preferencia, pero no cambia nada todavía
(evita la inconsistencia: nunca hay una pantalla con el fondo negro de modo noche y el
semáforo en sus colores de modo claro a la vez). Se documenta así en el botón
(`aria-label` y texto).

Por qué igual sirve, aunque dependa de que el sistema esté en oscuro: en un puesto de
la central con el sistema operativo bloqueado por TI en «claro» (u «según el sistema» sin
que nadie lo cambie), quien opera de noche puede forzar el oscuro completo del sistema
(sale de esta rama) o esperar; lo que este interruptor añade encima **cuando el sistema ya
está oscuro** es un fondo más negro y el mapa atenuado, que el oscuro base no da.

## 2. Diseño

### 2.1 Alcance: sólo bajo `prefers-color-scheme: dark`

Todo el CSS de modo noche vive dentro de `@media (prefers-color-scheme: dark) { .modo-noche { … } }`.
Ningún `dark:` de Tailwind en el resto de la sala se ve afectado ni tiene que cambiar: sigue
mirando la misma media query, así que semáforo, SLA y franja de pánico permanecen
sincronizados con el modo noche siempre (ambos dependen de la misma condición real del
sistema).

### 2.2 Qué cambia

- `--muni-bg`, `--muni-surface`, `--muni-surface-2`, `--muni-surface-3`, `--muni-border`,
  `--muni-border-2`: valores más oscuros que los del oscuro base. **No se toca ningún color
  de texto, acento, éxito/aviso/info/peligro**: al oscurecer sólo el fondo y dejar el mismo
  texto ya medido (`#eaf5f3` ≥ 15:1 sobre el fondo oscuro base), el contraste texto/fondo
  **sólo puede subir**, nunca bajar — no hace falta remedir cada relación, es aritmética de
  luminancia (fondo más oscuro + mismo texto claro = más contraste, nunca menos). Se verifica
  igual en el navegador (paso 3).
- El mapa: `.modo-noche .maplibregl-canvas { filter: brightness(.55) saturate(.85); }`.
  Se apunta a `.maplibregl-canvas` (el `<canvas>` que MapLibre crea para las teselas y las
  capas GeoJSON) y **no** al contenedor (`[data-contenedor-del-mapa]`): los marcadores
  (patrullas, incidentes, pánico) son elementos DOM aparte, superpuestos por MapLibre fuera
  del canvas, así que atenuar el canvas oscurece sólo el mapa base y las capas de calor/rastro
  sin tocar el contraste ya auditado de los íconos ni de la leyenda.
- Nada de `--muni-text`, `--muni-accent`, `--muni-ok/warn/info/danger-*`: ya cumplen
  «sin blancos puros» y el semáforo/SLA siguen en sus mismos colores con texto (ninguno de
  los dos usa sólo color, ver `AvisosDeSla.tsx:30-37` y `TarjetaDeIncidente.tsx`, que ya
  llevan la palabra junto al color — este cambio no toca esos archivos).

### 2.3 El interruptor

Nuevo módulo `resources/js/consola/sala/modoNoche.ts`, mismo patrón que
`sala/sonido.ts`: `leerPreferencia()` / `guardarPreferencia()` sobre
`localStorage['sala.modo-noche']`, envueltos en `try/catch` (puede no estar disponible:
navegación privada, almacenamiento bloqueado). Por defecto (sin preferencia guardada):
**apagado** — el sistema decide todo con la media query, como hasta ahora.

Nuevo componente `resources/js/consola/components/sala/BotonDeModoNoche.tsx`, mismo patrón
que `BotonDeSonido` (`AvisosDeSla.tsx:304-321`): `aria-pressed`, ícono + palabra (nunca sólo
color/ícono), área táctil de 44×44 ya la da `min-h-[32px]`… en realidad usa la misma clase
de 32px que `BotonDeSonido` — ambos son controles secundarios de la barra, con foco visible
propio; el mínimo de 24×24 de WCAG 2.2 AA (2.5.8) se cumple igual (32 > 24).

`Sala.tsx` guarda el estado con `useState(leerPreferenciaModoNoche)` (lectura síncrona en
el primer render, igual que ya hace con `conSonido`), aplica la clase `modo-noche` al `div`
raíz de la página y pasa `<BotonDeModoNoche activo={...} alCambiar={...} />` dentro de
`controles` de `BarraDeSala`, junto a `BotonDeSonido`.

## 3. Verificación

- Vitest sobre `modoNoche.ts` (TDD: leer con/sin `localStorage`, guardar, tolerar que
  `localStorage` lance) y sobre `BotonDeModoNoche.tsx` (estado, `aria-pressed`, texto).
- `npx tsc --noEmit`.
- Contraste: se añade un caso a `e2e/tests/consola-accesibilidad.spec.ts` que fija
  `prefers-color-scheme: dark`, guarda `sala.modo-noche = "activo"` y mide con axe **y**
  compara la luminancia del fondo contra el oscuro base (tiene que ser menor o igual, nunca
  mayor) — mismo criterio de «más oscuro nunca baja el contraste» del punto 2.2.
- No se toca `atajos.ts`, `AyudaDeAtajos.tsx`, `LeyendaDelMapa.tsx`, `TarjetaDeIncidente.tsx`,
  `acciones.ts`, `store.ts` ni `useSalaEnVivo.ts`.

## 4. Lo que NO se hizo (y por qué)

- **Sonidos más suaves de 00 a 07 h** (parte del ítem 95 del backlog): no entra en esta
  tarea. Bajar el volumen de `sala/sonido.ts` según la hora del EQUIPO del operador (no la
  del servidor) es una decisión de UX aparte (¿por hora local o por el interruptor?, ¿se
  guarda o se recalcula siempre?) que no estaba en el encargo explícito de este ítem y se
  deja anotada en `docs/PENDIENTE.md` (vía el changelog de esta tanda) para que se decida
  con César.
- **Vista «muro» (ítem 93)**: es un ítem propio y más grande (P3, M-L) de la misma tabla de
  funcionalidades faltantes; no se mezcla acá.
