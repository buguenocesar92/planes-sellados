# Vista «muro» de la sala

Fecha: 2026-09-27 (corregido 2026-09-28) · Estado: **implementado** · Rama `fase4-completar`.

Cubre el ítem del backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:93`
(«Vista "muro" para una segunda pantalla o TV de la central: mapa grande, contadores y pánicos, sin
botones, que se refresca sola»), listado como P3 en
`.superpowers/sdd/funcionalidades-faltantes-2026-09-27.md`.

## Qué

Una pantalla nueva, `/consola/muro`, de solo lectura: el mapa en vivo, los incidentes abiertos con
su SLA, las patrullas con su estado y el semáforo de carga, en letra grande, pensada para un
televisor o segundo monitor fijo de la central. Sin botones de acción (confirmar, asignar,
descartar, resolver, cancelar): nadie opera desde ahí.

## Por qué

La sala (`/consola/sala`) está pensada para que el operador *actúe*: tiene cola, tablero, modales de
asignación, atajos de teclado. Un televisor de pared no tiene mouse ni teclado a mano y nadie debe
operar incidentes desde ahí por accidente. Separar la vista de la acción evita dos problemas: que
alguien dispare una acción sin querer en una pantalla que nadie mira de cerca, y que la pantalla del
televisor cargue todo el JavaScript de filtros, modales y atajos que nunca va a usar.

## Datos: el armador de la sala, recortado en el servidor

> **Corregido 2026-09-28 (revisión final de la rama, hallazgo MEDIA, Ley 21.719).** La primera
> versión le pasaba al muro la misma `SalaData` que a la sala: `direccion`, `resumen` (160
> caracteres de texto libre) y las coordenadas exactas quedaban en el `data-page` del HTML del
> televisor, y `MapaVivo` pintaba el pin en la casa exacta. Lo de abajo reemplaza esa decisión.

- **`ArmadorDeSala::armar()`** sigue siendo la única consulta (sin usuario: el muro no necesita
  saber si hay audio). `VistaMuroController` la recorta con **`MuroData::desdeLaSala()`** antes de
  que salga del servidor.
- **`App\Data\Consola\Muro\MuroData`** tiene la forma de `SalaData`, pero sus incidentes son
  **`IncidenteDeMuroData`**: sin `direccion`, sin `resumen`, sin nada del reportante; con la
  `zona` ya calculada (`ZonaDesdeDireccion::calcular()`) y **coordenadas redondeadas a 3
  decimales** (unos 100 m). Las patrullas viajan como en la sala: son móviles municipales.
- **`GET /consola/muro/estado`** (`consola.muro.estado`, mismo permiso) es la reconciliación del
  muro y devuelve la misma `MuroData`. El muro **no** consulta `consola.sala.estado`.
- **`resources/js/consola/sala/store.ts`** y **`useSalaEnVivo.ts`** se reutilizan. El muro llama a
  `useSalaEnVivo(inicial, ruta('consola.muro.estado'), { adaptar, incidentesSoloAvisan: true })`:
  - `adaptar` es `salaDesdeMuro()`, que lleva `MuroData` a la forma del store campo por campo, con
    la zona en el lugar de `direccion` y `resumen`, `hay_audio` y la cola en null;
  - `incidentesSoloAvisan` hace que los eventos `.incidente.*` de `central` (que sí traen la
    dirección exacta, las coordenadas y, en `IncidenteAsignado`, la descripción) **no entren al
    store**: sólo piden reconciliar, con el mismo rebote de 2 s. La sala no pasa opciones y no
    cambia.
- El mapa reutiliza **`MapaVivo`** tal cual: como sólo tiene las coordenadas redondeadas, el pin
  cae en el sector y dos hechos de la misma cuadra se agrupan («N incidentes en este punto»).
- El semáforo de carga reutiliza **`SemaforoDeCarga`** tal cual.
- Si los incidentes abiertos no caben en la pantalla, la lista mide cuántas filas caben enteras,
  deja las demás invisibles y lo dice: **«y N más»**. Nunca se cortan en silencio.

Archivos propios del muro:

- `app/Http/Controllers/Consola/VistaMuroController.php` (página y `estado()`)
- `app/Data/Consola/Muro/MuroData.php`, `app/Data/Consola/Muro/IncidenteDeMuroData.php`
- `routes/consola/muro.php` (mismo patrón que `routes/consola/novedades.php`)
- `resources/js/consola/pages/Muro.tsx`, `resources/js/consola/sala/salaDesdeMuro.ts`
- `resources/js/consola/sala/zonaDesdeDireccion.ts` (queda como segunda defensa en la fila)

## Permiso y middleware

- Permiso: `view_any_incidente` (el mismo que ya exige `SalaController::sala()`/`estado()`), vía
  `Gate::authorize()` en el controlador. Sin el permiso: 403, igual que la sala.
- Middleware: el mismo trío de rutas de `/consola` (grupo declarado en `routes/consola.php`): `web`,
  `auth`, `auth.session`, `throttle:consola`, `sesion.no.recordada`, `mfa`,
  `can:access_panel_admin`, `SinCacheParaAutenticados`, `HandleInertiaRequests`,
  `AddCspHeaders:PoliticaDeLaConsola`. La ruta nueva se registra **dentro** del mismo
  `Route::group()` (vía `require` de `routes/consola/muro.php`), así que los hereda todos sin
  declararlos de nuevo: es la misma garantía que ya vigilan `FronteraDeLaConsolaTest` e
  `InertiaVaSoloDondeCorrespondeTest` (barren TODAS las rutas registradas, no una lista escrita a
  mano) y `ZiggyListaBlancaTest` (exige que la lista sea enumerada, nunca `consola.*`).
- Ziggy: se agregan `consola.muro` y `consola.muro.estado` a `config/ziggy.php` → `only`, cada una con su motivo.

## Privacidad (Ley 21.719): el recorte es de transporte, no de presentación

`IncidenteDeSalaData` ya excluía al reportante, pero trae `resumen` y `direccion` completa porque
el operador los necesita para actuar. En un televisor que ve cualquiera que camine por la central
—visitas, personal de aseo, proveedores— eso es de más, y no basta con no pintarlo: lo que viaja en
las props queda en el `data-page` del HTML y en la memoria del navegador del televisor.

**Decisión (2026-09-28):** el recorte ocurre en el servidor. Al televisor sólo llega
`MuroData`: tipo, zona (`"Los Aromos 1234, sector norte"` → `"Los Aromos"`), coordenadas a
3 decimales, estado, móvil y plazos. Ni `direccion`, ni `resumen`, ni `reportado_por`, ni
coordenadas con más de 3 decimales, en la página ni en la reconciliación (`VistaMuroTest` lo
cobra sobre las props y sobre `GET /consola/muro/estado`).

**Residuo aceptado:** el muro sigue suscrito al canal privado `central` para enterarse en tiempo
real, y esos payloads de Reverb traen la dirección exacta. El cliente los descarta sin guardarlos
(`incidentesSoloAvisan`), así que no se pintan ni quedan en el store, pero pasan por el socket del
navegador: alguien con la sesión del muro y las herramientas de desarrollador podría verlos, igual
que hoy cualquier operador con acceso a `/consola/sala`. Cerrarlo del todo exige un canal propio
del muro con eventos recortados; queda anotado en `docs/PENDIENTE.md`.

## Accesibilidad

- Tipografía grande (`text-lg` a `text-3xl` según el elemento) para lectura a distancia; misma
  paleta de tokens (`text-texto`, `bg-superficie`, `border-borde`, los `text-{color}-800
  dark:text-{color}-300` ya usados en `TarjetaDeIncidente`/`SemaforoDeCarga`) que ya cumple 4.5:1 en
  claro y oscuro en el resto de la consola: no se inventan colores nuevos.
- Sin parpadeo (WCAG 2.3.1): el muro no reproduce el «late tres veces» del mapa como parpadeo propio
  de la lista; el estado vencido/pánico se marca con un borde y una etiqueta de texto **fijos**
  (nunca una animación de `blink`/`pulse` en bucle). `MapaVivo` decide su propio latido acotado
  (tres veces y para) y ya respeta `prefers-reduced-motion`; el muro no le agrega nada encima.
- `prefers-reduced-motion: reduce`: el muro no agrega transiciones ni animaciones propias; hereda el
  comportamiento ya condicionado de `MapaVivo`/`SemaforoDeCarga`.
- Forma + texto, nunca color solo: el nivel de SLA usa `formaDe()`/`etiquetaDe()` de `sla.ts` (●▲■),
  igual que el resto de la sala.
- Sin controles de acción: no hay botones de confirmar/asignar/descartar/resolver/cancelar, así que
  no aplica el criterio de área táctil mínima a nada operable; los únicos elementos interactivos son
  los que el propio `MapaVivo` trae de fábrica (su botón de maximizar, ya accesible).

## Sesión: nunca datos viejos pasando por actuales

`useSalaEnVivo` ya detecta la sesión expirada (401/419 al reconciliar) y deja
`sondeo.estado === 'sesion_expirada'`, con el aviso `"La sesión expiró: recarga la página y vuelve a
entrar."` en `estado.aviso` — el mismo mecanismo que usa `/consola/sala` (spec
2026-09-26-sala-contingencia-y-alertas). El muro no inventa detección propia: sólo reacciona a ese
estado con una capa de aviso a pantalla completa (`role="alert"`, `aria-live="assertive"`) que
**oscurece y desactiva el resto del contenido** (`pointer-events-none`, opacidad reducida) para que
nadie lea un mapa o una cola que dejaron de actualizarse como si fueran el estado actual. La capa no
se cierra sola: exige recargar la página (no hay botón de "reintentar" que pueda ocultar el aviso y
dejar datos congelados visibles sin más indicación).

La pantalla tampoco se bloquea sola: no hay `setTimeout` de cierre de sesión propio del muro ni
redirección automática; who la loguea es el mismo ciclo de vida de sesión de la consola
(`auth.session`, expiración del lado servidor). Al reconciliar cada 10 s en contingencia o servir el
tiempo real por Reverb, el muro se mantiene al día solo, sin que nadie tenga que tocarla.

## Fuera de alcance de esta tarea

- No se agregó un botón de pantalla completa propio: el navegador/TV ya puede entrar en pantalla
  completa con F11 o el control del dispositivo; agregar uno propio sería un control más que
  mantener sin necesidad clara.
- No se migró el concepto de "sector" a una columna nueva de `incidentes`: `zonaDesdeDireccion()`
  es un recorte de texto, no georreferenciación; es intencional (spec no pide una migración para
  esto y una migración nueva exige su SQL de revisión y no se justifica para una vista P3).
