# Consola de operaciones en tiempo real — diseño (2026-09-22)

**Sistema:** seguridad-graneros (CAD municipal). **Superficie:** `/consola` (Inertia 3 + React 19 +
TypeScript + Tailwind 4). **Estado:** aprobado en sus decisiones de base por César el 2026-09-21;
el resto de este documento lo decide el diseño y deja escrito el porqué (§10).

Este spec cubre las **cinco entregas** en su alcance (§3) y la **entrega 1 al detalle** (§4–§9).
Las entregas 2 a 5 tendrán su propio spec corto y su plan cuando les toque.

## 1. Decisiones de César que mandan

| Decisión | Consecuencia en este diseño |
|---|---|
| La consola React es la sala de operaciones a **pantalla completa, en tiempo real, con todo lo interactivo**; Filament queda **solo administrativo** | Todo lo que un operador hace en un turno vive en `/consola`. Filament conserva catálogos, cuentas, ARCOP, reportes, retención de audio y la ficha administrativa |
| Roles «A»: el **operador** visualiza y actúa; el **supervisor** es el jefe de turno que administra lo demás (reasignar, cancelar, relevo, reportes de turno); **jefatura** y **administrador** en Filament | Los permisos existen (`RolesSeeder`): la consola solo los consume. Jefatura entra a la consola en modo pared, solo lectura (entrega 4) |
| Filament operativo «B»: **Despacho, Mapa operativo y Resumen operativo quedan tras un interruptor Pennant un mes** y después se retiran | Interruptor `consola-react` (§7). Nace apagado. Se enciende cuando la entrega 1 esté en producción. El retiro físico es la Fase 4.8 |
| Arquitectura «3»: **Inertia como cáscara + estado vivo en el cliente por dominio, alimentado por JSON pequeños y Reverb**, en cinco entregas | Una página Inertia (`Sala`) recibe el estado inicial; de ahí en adelante el estado se mantiene en el navegador y se corrige con eventos y con una reconciliación barata (§5) |

## 2. Lo que la entrega 1 tiene que lograr

Una **sala de operaciones mínima viable** que reemplace el tablero de despacho y el mapa operativo de
Filament para el trabajo diario de la central:

1. **Cola de avisos por confirmar**, con confirmar y descartar (con motivo) sin salir de la sala.
2. **Tablero de incidentes activos por estado** (pendientes, en curso), con asignar, reasignar,
   desasignar, resolver (con nota) y cancelar (con motivo, supervisor).
3. **Mapa vivo** con patrullas por estado de despacho, incidentes abiertos con ubicación y el pánico
   destacado; sin recargas.
4. **Acuse de recibo y SLA visibles** en cada tarjeta: cronómetro contra los umbrales que ya existen
   en `config/avisos.php`, semáforo con forma además de color, «entregado al teléfono» distinguido de
   «sin confirmar».
5. **Atajos de teclado**, foco visible y orden de tabulación por zonas.
6. **Modo pantalla completa** (`F`), claro y oscuro, indicador de conexión honesto (conectando → en
   vivo → caído), y **quién está en la sala** (presencia, sin persistir).

Lo que se mide para darla por buena está en §9.

## 3. Las cinco entregas

| Entrega | Fase del análisis | Contenido | Qué desbloquea |
|---|---|---|---|
| **1 — Sala** (este spec) | 4.2 + el núcleo accionable de 4.4 (F4-11, F4-12, F4-13, F4-14, F4-15, F4-24, F4-25 en su parte de cronómetro) | Cola, tablero accionable, mapa vivo, SLA, presencia, atajos, pantalla completa, interruptor | Encender `consola-react` y empezar el mes de respaldo |
| **2 — Caso y pánico** | 4.4 (F4-26, F4-27, F4-28, F4-29, F4-30) | Superposición de pánico con sonido y acuse, panel de caso (cronología, notas, adjuntos, audio, derivaciones), virtualización, duplicados cercanos, sugerencia con tipo y señal | El operador no vuelve a abrir Filament para leer un caso |
| **3 — Turno** | 4.6a (F4-43 consola, F4-45 consola, F4-47, F4-48) | Relevo con firma, libro de guardia, cierre tipificado, reporte de turno | El supervisor administra el turno desde la consola |
| **4 — Entradas y pared** | 4.6b (F4-44 si E-O5 lo pide, F4-49, F4-50, F4-51 si hay catálogo, F4-55) | Alta rápida por radio/teléfono, mensajería turno↔central, modo pared por panel, bitácora paginada en servidor | Jefatura mira la sala sin tocarla; la central deja de usar WhatsApp |
| **5 — Retiro** | 4.8 (F4-70, F4-71) | Menú por rol, apagado definitivo del interruptor, borrado de las páginas operativas de Filament | Una sola superficie por rol |

Fuera de las cinco: lo que el análisis dejó fuera de 4.x.

## 4. La sala: pantallas y flujos

### 4.1 Disposición

Una sola página, `/consola/sala`, sin la navegación normal del `Marco`: la sala ocupa toda la
ventana. Tres zonas en escritorio (≥ 1280 px), apiladas en pestañas `1`/`2`/`3` por debajo:

```
┌───────────────────────────────────────────────────────────────────────────┐
│ BARRA: ● En vivo · 14:03:11 · Sin confirmar 3 · Pendientes 5 · En curso 4 │
│        · Disponibles 2 · Sala: Ana (operador), Luis (supervisor) · [F] [?]│
├──────────────┬────────────────────────────────┬───────────────────────────┤
│ COLA         │ TABLERO                        │ MAPA                      │
│ por confirmar│ Pendientes │ En curso          │ patrullas · incidentes    │
│ [tarjeta]    │ [tarjeta]  │ [tarjeta]         │                           │
│  Confirmar C │  Asignar A │  Reasignar · En   │  botón por móvil para     │
│  Descartar D │            │  sitio (solo ve)  │  seguirlo                 │
│              │            │  Resolver R       │                           │
│              │            │  Cancelar X (sup.)│                           │
└──────────────┴────────────────────────────────┴───────────────────────────┘
```

- La **cola** lista los `sin_confirmar`, más antiguos arriba; el pánico siempre primero y con marco
  rojo y forma distinta (▲), aunque el evento de pánico con superposición es de la entrega 2.
- El **tablero** tiene dos columnas: `pendiente` y en curso (`asignado`, `aceptado`, `en_sitio`).
  Orden: prioridad (alta → baja) y luego antigüedad, igual que hoy en `Despacho::porEstados()`.
  Los vencidos del SLA suben a la cabeza de su columna.
- El **mapa** es MapLibre con las mismas teselas raster de OSM que `mapa.js` (E-T2 sigue pendiente
  para teselas propias). Marcadores de patrulla por `estado_despacho` con icono y etiqueta de
  código; incidentes abiertos con ubicación como rombo por prioridad; el pánico como triángulo
  pulsante (sin pulso con `prefers-reduced-motion`). Un aviso sin coordenadas no se dibuja: la cola
  lo marca «sin ubicar».

### 4.2 Tarjeta de incidente (la unidad de trabajo)

Contenido, en este orden: folio · tipo · prioridad (texto + forma) · dirección (o «Sin ubicar») ·
origen · cronómetro SLA · patrulla asignada · acuse («Entregado al teléfono 14:05» / «Sin acuse») ·
acciones. **No trae al denunciante** (nombre, teléfono, RUT): la sala es operativa, y la Ley 21.719
pide minimizar; el caso completo, con su policy y su bitácora de acceso, es la entrega 2.

Acciones por estado (todas vuelven al servidor y pasan por `Gate`):

| Estado | Acciones | Permiso |
|---|---|---|
| `sin_confirmar` | Confirmar · Descartar (motivo obligatorio) | `despachar_incidente` · `descartar_aviso` |
| `pendiente` | Asignar (elige patrulla; la primera es la sugerida) | `despachar_incidente` |
| `asignado` / `aceptado` / `en_sitio` | Reasignar · Desasignar · Resolver (nota) · Cancelar (motivo) | `despachar_incidente` · `cancelar_incidente` (cancelar) |

«Aceptar» y «En sitio» las marca el patrullero desde el teléfono; en la consola se ven, no se hacen.

### 4.3 SLA y semáforo

Umbrales de `config('avisos.escalar')`, que la Dirección todavía debe confirmar (E-O1); la consola
los **consume**, no los redefine:

| Situación | Umbral | Desde |
|---|---|---|
| Pánico sin confirmar/asignar | `panico_minutos` (2) | creación |
| Aviso ciudadano sin confirmar | `denuncia_minutos` (15) | creación |
| Pendiente sin asignar | `sin_atender_minutos` (10) | creación (no existe marca de confirmación en el modelo; agregarla es de la entrega 2) |
| Asignado sin acuse ni aceptación | `asignado_minutos` (5) | asignación |

Semáforo: **al día** (< 50 % del umbral, círculo ●), **por vencer** (50–100 %, triángulo ▲),
**vencido** (> 100 %, cuadrado ■) con el tiempo en texto («vencido hace 3 min»). Forma + texto +
color: nunca color solo. El cronómetro corre en el cliente con un `tick` por segundo compartido por
toda la sala (un solo `setInterval`), no uno por tarjeta.

### 4.4 Atajos de teclado (propuesta, E-O8 pendiente)

`N` foco a la cola · `C` confirmar el aviso enfocado · `D` descartar · `A` asignar/reasignar · `R`
resolver · `X` cancelar · `/` buscar folio · `1` `2` `3` zona · `F` pantalla completa · `?` ayuda ·
`Esc` cierra. Los atajos no actúan mientras el foco está en un campo de texto o en un modal. El mapa
de atajos vive en **un solo archivo** (`sala/atajos.ts`) para cambiarlo cuando los operadores lo
acuerden (E-O8).

## 5. Estado en el cliente

### 5.1 Arranque

`GET /consola/sala` es una página Inertia con una prop `sala: SalaData` pequeña: incidentes abiertos
(sin confirmar + pendientes + en curso), patrullas con turno abierto y su última posición, umbrales,
centro del mapa y `generado_en`. Sin paginación: hoy son decenas; con 150 abiertos la prop pesa
~60 KB. La virtualización es de la entrega 2 (F4-28).

### 5.2 Un store por dominio, sin librería

`resources/js/consola/sala/store.ts`: estado en módulo + `subscribe` + `useSyncExternalStore`
(React 19). Cero dependencias nuevas: es el mismo patrón que la app de terreno (`turno.ts`). Un
reducer puro `aplicar(estado, evento)` recibe los eventos de Reverb y las respuestas de las acciones;
tiene tests de Vitest sin DOM.

Dominios del estado: `incidentes` (por id), `patrullas` (por `turno_id`), `sala` (presencia),
`conexion`, `umbrales`, `centro`, `ahora`, `seleccion` (id enfocado), `pestana` (móvil).

### 5.3 Eventos que lo mueven

Todos por el canal privado `central`, que ya existe y ya autoriza por `view_any_incidente`:

| Evento | Qué hace el reducer |
|---|---|
| `.incidente.creado` | Inserta la tarjeta con el payload (alcanza para la cola) |
| `.incidente.asignado` | Actualiza estado, `turno_id`, `patrulla`, `asignado_en` |
| `.incidente.estado` | Actualiza estado; si `abierto` es `false`, la saca del tablero |
| `.vehiculo.posicion` | Mueve la patrulla y actualiza `estado_despacho` |

Los tres eventos de incidente pasan a `ShouldBroadcastNow` (F4-11): un worker caído no puede dejar
la sala quieta sin que nadie lo note. El de posición sigue por cola (llega uno cada pocos segundos por
móvil; no es urgente).

**Regla de reconciliación:** un evento sobre un id que el store no conoce, o cualquier reconexión
del WebSocket, dispara `GET /consola/sala/estado` (la misma `SalaData`, JSON) con un rebote de 2 s.
Es la red de seguridad que evita que un evento perdido deje una tarjeta fantasma o falte una.

### 5.4 Conexión honesta

`conexion` tiene tres valores: `conectando` (al abrir), `en_vivo` (Reverb `connected`), `caido` (más
de 10 s sin `connected` tras un `unavailable`/`disconnected`/`failed`). El primer render nunca dice
«caído» (F4-12). Caído muestra el aviso y un botón «Recargar estado» que llama a la reconciliación.

### 5.5 Presencia

Canal `presence-sala` (`routes/channels.php`), autorizado por `view_any_incidente`; devuelve
`{id, nombre, rol}`. La barra lista quién está y desde cuándo (hora local del cliente). **No se
persiste** (E-J6): es un dato de funcionario, proporcionado e interno; queda escrito en
`docs/privacidad/decisiones-del-municipio.md` como decisión 8.

## 6. Contratos y endpoints

### 6.1 Data classes (`app/Data/Consola/Sala/*`) → tipos TS generados

`IncidenteDeSalaData`: `id, folio, tipo, prioridad, estado, estado_label, origen, direccion, latitud,
longitud, resumen` (primeros 160 caracteres de la descripción, sin datos del reportante),
`es_panico, turno_id, patrulla, creado_en, asignado_en, recibido_en, actualizado_en`.

`PatrullaDeSalaData`: `turno_id, codigo, estado_despacho, estado_label, latitud, longitud,
actualizado_en, incidente_id`.

`UmbralesDeSlaData`: `panico_min, denuncia_min, sin_atender_min, asignado_min`.

`SalaData`: `incidentes[], patrullas[], umbrales, centro{lat,lng}, generado_en`.

`OpcionDePatrullaData`: `turno_id, nombre, sugerida, leyenda`.

`PropsDeLaConsolaSonDataTest` y `TiposGeneradosAlDiaTest` cobran que nada de esto sea Eloquent y que
`generated.d.ts` esté al día.

### 6.2 Rutas (mismo grupo de `routes/consola.php`, mismos middleware, lista blanca de Ziggy)

| Método y ruta | Nombre | Respuesta | Autorización |
|---|---|---|---|
| `GET /consola/sala` | `consola.sala` | Inertia `Sala` | `view_any_incidente` |
| `GET /consola/sala/estado` | `consola.sala.estado` | JSON `SalaData` | `view_any_incidente` |
| `GET /consola/sala/incidentes/{incidente}/patrullas` | `consola.sala.patrullas` | JSON `OpcionDePatrullaData[]` | `despachar_incidente` |
| `POST …/confirmar` | `consola.sala.confirmar` | JSON `{incidente}` | `despachar_incidente` |
| `POST …/descartar` `{motivo}` | `consola.sala.descartar` | JSON `{incidente}` | `descartar_aviso` |
| `POST …/asignar` `{turno_id}` | `consola.sala.asignar` | JSON `{incidente}` | `despachar_incidente` |
| `POST …/desasignar` | `consola.sala.desasignar` | JSON `{incidente}` | `despachar_incidente` |
| `POST …/resolver` `{nota?}` | `consola.sala.resolver` | JSON `{incidente}` | `despachar_incidente` |
| `POST …/cancelar` `{motivo}` | `consola.sala.cancelar` | JSON `{incidente}` | `cancelar_incidente` |

Las acciones son JSON y no visitas de Inertia, a propósito: la sala no se vuelve a pintar; el store
aplica la respuesta y el evento de Reverb la confirma. Errores: `403` sin permiso, `409` con
`{mensaje}` cuando `Despachador` lanza `TransicionInvalida` o `TurnoInvalido` (alguien se adelantó),
`422` de validación. La UI muestra el mensaje en texto junto a la tarjeta y reconcilia.

CSRF: `fetch` mismo origen con `X-XSRF-TOKEN` (cookie que Laravel ya emite) y `Accept: application/json`.
El limitador `throttle:consola` sigue aplicando a todas.

## 7. Interruptor `consola-react` y retiro de Filament operativo

- `config/features.php`: `'consola-react' => false`. Nace apagado, se enciende con
  `php artisan feature consola-react encendida` cuando la entrega 1 esté desplegada.
- **Con el interruptor encendido:** `User::homePath()` devuelve `/consola/sala` para operador y
  supervisor; `Despacho`, `MapaOperativo` y `ResumenOperativo` de Filament no se registran en la
  navegación y `canAccess()`/`canView()` devuelven `false` (403). Jefatura y administrador siguen
  en `/admin`. La entrada «Sala» aparece en el `Marco` de la consola.
- **Con el interruptor apagado:** todo sigue como hoy; `/consola/sala` existe igual, para probarla
  antes de encender.
- **Retiro (entrega 5, no antes de un mes en producción):** se borran las tres clases, sus vistas,
  `mapa.js` y `mapa-recarga.js`, sus permisos `page_despacho`, `page_mapa_operativo`,
  `widget_resumen_operativo` del seeder y sus tests; el interruptor se elimina.
- **Candados:** `InterruptorDeLaConsolaTest` (con y sin interruptor, por rol: 403 y navegación
  oculta; `homePath`), y `CandadosDelEcosistemaTest` no se toca.

> **Nota (2026-09-26, revisión final de la Fase 4):** el aterrizaje por rol **ya no depende** de
> `consola-react` (decisión de César, 2026-09-24; ver CLAUDE.md, «Consola de operador»):
> `User::homePath()` manda operador y supervisor a `/consola/sala` con el interruptor en cualquier
> posición. El interruptor gobierna sólo el 403 y la salida del menú de Despacho, Mapa y Resumen.

## 8. Seguridad, privacidad, rendimiento, accesibilidad

- **Autorización por recurso en cada acción**, en el controlador, con `Gate::authorize` sobre el
  permiso de Shield que ya usa Filament para la misma acción (§4.2). Ninguna decisión del cliente
  llega al servidor más allá del id y el dato del formulario. El `turno_id` de asignar se valida
  contra `OpcionesDeDespacho::turnosDisponibles()`.
- **Nada del cliente decide hosts:** Reverb se configura con los `<meta name="reverb-*">` que ya
  emite `partials.reverb-meta` (se incluye en `consola.blade.php`; son metas estáticos, no scripts:
  la CSP sin `'unsafe-inline'` se conserva). El secreto de Reverb nunca sale (test existente).
- **PII:** la sala no muestra reportante ni bitácora; `PropsCompartidasSinPiiTest` sigue; un test
  nuevo afirma que `IncidenteDeSalaData` no tiene campos `reportado_por`, `reportante_*`,
  `persona_id`, `ip_hash`.
- **Rendimiento:** INP < 200 ms con 150 tarjetas (medido en E2E con `performance.now()` alrededor
  de confirmar); LCP de la sala < 2,5 s; CLS 0 (alturas fijas de tarjeta y de mapa desde el primer
  render). El mapa se carga en un trozo aparte (`import()` perezoso).
- **Accesibilidad:** foco visible; orden de tabulación cola → tablero → mapa; la primera tarjeta a
  ≤ 5 tabulaciones desde el salto al contenido; modales con atrapa-foco, `Esc` y foco de vuelta;
  errores en texto asociado (`aria-describedby`); área táctil ≥ 24×24; `prefers-reduced-motion`
  apaga el pulso del pánico y las transiciones; axe en claro y oscuro; contraste por píxel con
  `e2e/tests/contraste.ts` en los dos modos.

## 9. Qué se mide para dar la entrega 1 por buena

1. Con un operador en `/consola/sala` y un supervisor creando un incidente desde otra pestaña, la
   tarjeta aparece sola (E2E con Reverb real en el compose de desarrollo).
2. Confirmar, asignar, resolver y cancelar sin cambiar de pantalla; cada una deja bitácora igual
   que desde Filament (mismos `Despachador` y `activity('despacho')`).
3. El indicador pasa por conectando → en vivo, y solo marca caído tras 10 s sin conexión.
4. La barra nombra a quién está conectado; al cerrar la pestaña desaparece.
5. Con el interruptor encendido, el operador entra y aterriza en la sala; `/admin/despacho` da 403.
6. Cuatro capturas (claro/oscuro × 1440/390), axe sin violaciones, contraste por píxel, recorrido
   por teclado completo (≤ 5 tabulaciones a la primera tarjeta, modales con `Esc`).
7. Pest, PHPStan 8, Pint, Vitest, tsc, E2E web y del bundle en verde; tipos generados al día.

## 10. Decisiones que este diseño tomó por César

| # | Decisión | Por qué |
|---|---|---|
| D-1 | La entrega 1 incluye el **tablero accionable** (F4-24) y el **cronómetro SLA** (F4-25), que el análisis ponía en 4.4 | César pidió «todo lo interactivo» en la consola y una sala que solo mira no reemplaza Despacho |
| D-2 | **Sin librerías nuevas**: store propio con `useSyncExternalStore`, MapLibre directo (ya instalado), `laravel-echo` (ya instalado), primitivas propias (`Modal`, `Boton`) | Cada dependencia se audita; lo que hay alcanza; la app de terreno ya usa el mismo patrón de store |
| D-3 | Las acciones son **JSON, no visitas de Inertia** | Una visita repinta la página y pierde el estado vivo; el spec «3» pide JSON pequeños |
| D-4 | Eventos de incidente a **`ShouldBroadcastNow`** | F4-11: la sala no puede depender del worker para enterarse de un aviso |
| D-5 | La sala **no muestra al reportante** | Minimización 21.719; el caso completo va en la entrega 2 con policy y bitácora de lectura |
| D-6 | Presencia **sin persistir** y sin historial | E-J6: proporcionado si no se guarda; si Jurídica quiere registro, es otra decisión |
| D-7 | Atajos con un mapa por defecto **en un solo archivo** | E-O8: se cambia en un commit cuando los operadores lo acuerden |
| D-8 | Reconciliación por `GET /consola/sala/estado` con rebote de 2 s ante id desconocido o reconexión | Es más barato y más robusto que confiar en que ningún evento se pierda |
| D-9 | Interruptor `consola-react` gobierna **aterrizaje y Filament**, no la existencia de la sala | Permite probar la sala en producción con una cuenta antes de mover a toda la central |
| D-10 | Mapa con teselas OSM públicas, igual que hoy | E-T2 (teselas propias) sigue pendiente; no se decide acá |

## 11. Qué NO entra en la entrega 1

Superposición de pánico con sonido (2) · panel de caso, notas, adjuntos y audio (2) · virtualización
(2) · duplicados y sugerencia mejorada (2) · relevo, libro de guardia, cierre tipificado (3) · alta
rápida, mensajería, modo pared, bitácora paginada (4) · retiro de Filament (5) · cualquier cambio de
modelo de datos (no hay migraciones en esta entrega).

## 12. Riesgos

- **Reverb en producción (P1):** sin `REVERB_*` en el servidor la sala arranca y se queda quieta; el
  indicador lo dice (caído) y la reconciliación manual sigue funcionando. P1 se resuelve en el runbook.
- **Umbrales sin confirmar (E-O1):** se muestran como están; si la Dirección los cambia, es `.env`.
- **Dos operadores actuando sobre la misma tarjeta:** el servidor gana (`409`), la UI lo dice y
  reconcilia. No hay bloqueo optimista.
- **Mes de respaldo:** el interruptor permite volver a Filament sin desplegar. El retiro no se
  arranca hasta cumplir el mes (Fase 4.8).
