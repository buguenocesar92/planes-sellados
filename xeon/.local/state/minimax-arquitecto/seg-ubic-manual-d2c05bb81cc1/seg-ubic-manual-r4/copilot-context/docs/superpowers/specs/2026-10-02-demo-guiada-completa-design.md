# Demo guiada completa: todos los flujos, en vivo (2026-10-02)

Sigue a `2026-09-30-modo-demostracion-design.md` y `2026-09-30-vista-de-demostracion-design.md`.
Pedido de César: que el modo demostración muestre TODOS los flujos, sistemas y pantallas, y que
salga perfecto en vivo (cada paso con un objetivo visible, sin errores, limpieza total).

## 1. Inventario de cobertura (antes → después)

Fuentes: `docs/manual/funcional/catalogo-tareas.md`, `mapa-funcional.md`, el código y
`git log origin/develop --since=2026-09-20 --merges` (#73 a #116).

| Flujo | Antes (4 guiones) | Después |
|---|---|---|
| Denuncia del vecino desde la app, respuesta al cierre | `denuncia-de-punta-a-punta` (2 pasos sin objetivo) | ídem, todos los pasos con objetivo |
| Denuncia con fotos y consulta de estado | — | `denuncia-con-fotos` |
| Sala: barra, contadores, filtros, cola, tablero, ficha, galería, «Ver en el mapa», mapa, mapa en segunda pantalla, vista móvil | parcial (cola, tablero, mapa) | `recorrido-por-la-sala` |
| Despacho | `denuncia-de-punta-a-punta`, `ubicacion-del-afectado` | ídem |
| Re-despacho (reasignar) y aviso de retiro al teléfono | — | `redespacho-y-derivacion` |
| Derivación a otra unidad al cerrar | — | `redespacho-y-derivacion` |
| Terreno: aceptar, en camino con distancia en vivo, llegada, cierre con desenlace | sí, sin la distancia | ídem + objetivo `terreno:dato:distancia` |
| Terreno: procedimiento, fotos con custodia, patente | `procedimiento-y-camara` (5 pasos sin objetivo) | ídem, con objetivos; custodia en la ficha |
| Evento de cámara | `procedimiento-y-camara` | ídem |
| Pánico con red, «Enterado», apoyo | `panico-de-patrulla` (1 paso sin objetivo) | ídem |
| Pánico sin red, señal perdida | — | `panico-sin-red-y-apoyo` |
| Pánico de apoyo (aviso a las otras patrullas) y novedades de traspaso | — | `panico-sin-red-y-apoyo` |
| Ubicación del afectado | `ubicacion-del-afectado` (1 paso sin objetivo) | ídem |
| Turnos y móviles (abrir, checklist, ronda, cambio de móvil, cierre) | — | `turnos-y-moviles` |
| Panel: incidentes, papelera, bitácora/auditoría por rol, ARCOP | sólo la ficha | `panel-y-roles` |
| Roles (operador, supervisor, jefatura, administrador, patrullero) | — | `panel-y-roles` |
| Puesta en marcha del teléfono (APK + inscripción al catálogo) | — | `puesta-en-marcha-del-telefono` (escena explicativa: la inscripción usa el servicio externo de dispositivos y no se simula) |
| Presentación de ~10 minutos | — | `recorrido-completo` (encadena los principales) |

## 2. Decisiones

| # | Decisión | Por qué |
|---|---|---|
| D1 | **Todo paso tiene objetivo** (`superficie:objetivo`) y el objetivo existe como `data-demo` VISIBLE en su superficie. Candado: `ObjetivoDeLosPasosTest` (cada objetivo resuelto está declarado en el código de la UI) y el E2E `demo-guiada-completa.spec.ts` (visible en vivo). | Un paso sin objetivo es una pantalla quieta con un rótulo: en vivo no se sabe adónde mirar. |
| D2 | **`demo:resaltar {objetivo|null}`**: mensaje nuevo, de forma cerrada, de la vista a UN marco. `toque.ts` dibuja un anillo persistente (CSSOM, `pointer-events:none`, `aria-hidden`) que sigue al nodo; `null` lo quita. Lo aceptan todas las superficies, el panel incluido (el panel sigue sin aceptar `demo:toque`). Mismas comprobaciones de origen y fuente. | La sala dentro del marco no monta el resaltado de #84, y los objetivos del teléfono y del panel no se veían en ningún lado. Resaltar no actúa: no hace clic ni cambia datos. |
| D3 | **Zona de la sala angosta**: si el objetivo de la sala está en una zona oculta (pestañas por debajo de 1280 px, que es el caso dentro del marco), `toque.ts` emite el evento local `demo:zona` y la sala (sólo dentro de un marco) cambia de pestaña. | Sin esto, `columna:pendientes` no se veía nunca en la vista. |
| D4 | **Pantalla de la sala** (`PantallasDeDemo::sala`, `paso.sala`): el guion puede llevar el marco de la sala a otra ruta propia (`/consola/sala/mapa`, la segunda pantalla) o a la sala con `?ficha=<id>`, enlace profundo nuevo que abre la ficha (la ficha la sigue autorizando el servidor). | La ficha, la galería y la segunda pantalla son de la sala; el toque nunca hace clic. |
| D5 | **Pestaña en angosto**: el objetivo del paso pasa a decidir la pestaña cuando el panel o el teléfono no cambiaron. | El resultado del paso es lo que hay que ver. |
| D6 | **Panel**: toda tabla de Filament lleva `data-demo="tabla"` (`Table::configureUsing`, inerte) y las secciones de la ficha del incidente y del procedimiento llevan el suyo. | Recorrer el panel (papelera, bitácora, ARCOP, roles) sin tocar los paquetes de terceros. |
| D7 | **`recorrido-completo`** compone guiones: cada uno con su contexto aislado (`ContextoDeDemo` con prefijo) y una pantalla compartida. | Un solo guion de ~10 minutos sin duplicar pasos. |
| D8 | **Limpieza**: «Detener y limpiar» también borra las notas de novedades y las derivaciones de la demo y lo que cuelga de los turnos de demo. El E2E exige 0 restos para CADA guion. | Los guiones nuevos crean datos que la limpieza de antes no conocía. |
| D9 | Datos: siempre `[DEMO]`, usuarios `demo+…@seguridad.test`, móviles `DEMO-N`, fotos dibujadas por `ImagenDeDemo` (sin personas), IP de documentación (RFC 5737). Nada del elenco de `demo:preparar-contexto` se modifica. | Ley 21.719: ni un dato real. |

## 3. Fuera de alcance

- La inscripción real en el catálogo (servicio externo `dispositivos-graneros`): escena explicativa.
- Grabación de audio (`grabacion-de-terreno` nace apagada y depende de su §7).
- `tools/demo/` y los guiones de video de demo-engine (otra sesión los regraba).
