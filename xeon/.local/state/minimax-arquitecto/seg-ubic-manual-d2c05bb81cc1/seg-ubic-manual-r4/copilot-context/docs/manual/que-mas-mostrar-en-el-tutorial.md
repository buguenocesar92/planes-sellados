# Qué más mostrar en el video — Seguridad Pública de Graneros

> Para César (dueño del sistema) y para quien regrabe. Preparado el 2026-09-29 a partir de la lectura del
> código de `/home/user/sg-develop` (rama local, sin modificar) y de los cuadros del video final de 28:31
> (`/tmp/claude-0/video/cada10/`, un cuadro cada 10 s; se revisaron los 171, más los cortes de
> `/tmp/claude-0/video/escenas/` para las dudas). Todo lo que no se pudo confirmar en el código o en los
> cuadros va marcado **(verificar)**.
>
> Fuentes principales: `docs/manual/guion-tutorial.md`, `docs/manual/funcional/mapa-funcional.md` (91 pantallas,
> 18 recorridos), `docs/manual/funcional/catalogo-tareas.md` (110 tareas), `demo/guiones/*.mjs`,
> `database/seeders/{TiposIncidenteSeeder,DemoContextoSeeder,DemoContexto}.php`,
> `app/Console/Commands/{DemoPrepararContexto,SimuladorDeTurno}.php`, `resources/js/consola/**`,
> `config/{features,avisos}.php`, `app/Avisos/PoliticaDeAvisos.php`, `routes/*.php`, `CLAUDE.md`.

---

## 0. Lo esencial en seis líneas

1. El video cubre bien **el caso de Marta**: denuncia, despacho, calle, cierre, respuesta del vecino. También cubre
   la gestión (reportes, flota, privacidad, control). Aparecen unas **62 de las 91 pantallas** (≈ 68 %) y los
   **18 recorridos**, 4 de ellos a medias.
2. **El mapa en tiempo real es casi invisible.** En la sala ocupa una columna angosta a la derecha, a unos 480 px
   de ancho, y es protagonista apenas **≈ 50 s de 28:31** (cap. 06 paso 8, cap. 16 pasos 7–10 y la reproducción).
   Nunca se usa «Maximizar mapa», la leyenda, «Seguir a», el pop-up de un marcador ni el rastro de varios móviles
   moviéndose a la vez.
3. **Tipos de incidente:** hay 12 (10 los elige el vecino y 2 son internos). Aparecen 9 en tarjetas o en el mapa.
   **Faltan VIF, Delito sexual y Otro**, y nadie explica los colores ni la letra de prioridad.
4. Quedan fuera funciones de alto valor: atajos y filtros de la sala, modo noche, contingencia sin conexión, cola
   en el APK, trabajo sin señal, registrar un aviso por llamada, sumar apoyo, confirmar en lote, retener y entregar
   audio, bandeja ARCOP, notificaciones push del vecino, olvidar el teléfono y el tour guiado.
5. **Ruido que conviene limpiar al regrabar.** La franja roja **«⚠ PÁNICO»** del pánico sembrado de la M-02
   (…-000116) sale en casi todas las tomas de la sala, desde el cap. 02 (3:30) hasta el 17b. Así el capítulo
   del pánico pierde impacto. Además, el escritorio del panel muestra «Sin datos suficientes» en 3 de las 4
   tarjetas de «Alertas de la sala (últimos 30 días)», y la vista muro se ve **en negro** en los cortes de
   21:05–21:11 (verificar).
6. Propuesta: agregar **dos capítulos** al tutorial largo («16b · El mapa en vivo» y «09b · Todos los avisos»)
   y, sobre todo, una **serie de 10 videos cortos (≤ 3 min)**, con el mapa y los tipos de incidente al principio.

---

## 1. Resumen: qué cubre hoy el video

### 1.1 Capítulo por capítulo (tiempos aproximados en el video final, deducidos de los cuadros)

| Cap. | En el video | Qué se ve (una línea) |
|---|---|---|
| intro | 0:00–0:40 | Diagrama «Las superficies del sistema» y «Recorrido del caso». |
| 00 Portada | 0:40–1:40 | Sitio público en teléfono: contadores, «Denunciar un hecho», «A quién llamar» (133/132/131/1402), «Sigue tu aviso desde el teléfono». |
| 01 Preparación | 1:40–3:00 | Usuarios, crear cuenta, Tipos de incidente (lista completa ~1 s), SLA y protocolo de Riña, Móviles, Plantillas de cierre. |
| 02 Ingreso | 3:00–4:10 | Login con segundo factor (Camila → sala, Verónica → escritorio del panel). |
| 03 Apertura de turno | 4:10–5:40 | APK «No tienes un turno abierto», Abrir turno en el panel, checklist, ronda, pantalla dividida con la sala. |
| 04 Denuncia | 5:50–6:50 | Formulario React en teléfono, «Aviso recibido» con folio 2026-000123, sala en paralelo. |
| 05 Sala recibe | 7:00–8:10 | Barra de la sala, «Por confirmar», Ficha con protocolo y antecedentes, Confirmar. |
| 06 Asignar | 8:10–8:50 | Semáforo, «Asignar patrulla…» con Sugerida/Ocupadas, «En curso», P-01 «En camino» en el mapa (pocos segundos). |
| 07 En la calle | 9:00–10:30 | APK: aceptar, «Cómo llegar», llegué, resolver con desenlace, foto y nota; sala en paralelo. |
| 08 Vecino sigue | 10:40–11:50 | PWA: inicio, vincular, «Una patrulla va en camino», sonido; /consultar y agregar un dato. |
| 09 Variantes | 12:00–13:30 | Encolar en P-04, cancelar (supervisor) con franja ámbar, reasignar la riña, entrega automática de la cola. |
| 10 Pánico | 13:40–14:40 | APK de la P-04 con doble toque, franja roja, «Ver», «Enterado», resolver. |
| 11 Ubicación | 14:50–15:40 | Panel → enlace de ubicación, Luis comparte desde el teléfono, la sala lo ubica. |
| 12 Cámara | 15:50–16:30 | Tarjeta de cámara «Por confirmar», miniatura en el panel, Descartar… / Confirmar. |
| 13 Procedimiento | 16:40–17:50 | APK de Daniela: pasos, foto, derivación, infracción; panel del procedimiento y patente confirmada. |
| 14 Audio | 18:00–18:50 | Grabar intervención, «Hay grabación», dictado, cronología de audio con transcripción sembrada. |
| 15 Cierre para Marta | 19:00–19:50 | PWA «Confirma si se resolvió tu aviso», estrellas, Respuestas de vecinos en el panel. |
| 16 Supervisión | 20:00–21:20 | Presencia, alertas «Al abrir», aviso de territorio M-01, capas En vivo / Recorrido / Calor / Cobertura, muro, reproducción del …-000111. |
| 17a Cierre de turno | 21:30–22:10 | Cerrar ronda, «Lo de hoy», odómetro con foto, confirmar cierre. |
| 17b Traspaso | 22:20–22:50 | Nota de traspaso y «Mi turno». |
| 18 Reportes | 23:00–24:30 | Escritorio, Reporte de operación, CSV, Tendencias, Tablero de gestión. |
| 19 Flota | 24:30–25:40 | Vencimientos, editar P-03, mantención, combustible, inventario. |
| 20 Privacidad | 25:40–26:50 | Acreditar edad (ARCOP), foto difuminada y «Ver original» con motivo, auditoría. |
| 21 Control | 27:00–28:30 | Revocar acceso de terreno, auditoría, Eventos de la consola, Salud del sistema. |

### 1.2 Cobertura estimada

| Medida | Mostrado | Total | Comentario |
|---|---|---|---|
| Pantallas (`mapa-funcional.md` §9) | ≈ 62 | 91 | Público 7/8 · acceso 3/7 · PWA vecino 5/10 · consola 12/15 · panel 19/27 · APK 15/17 · salidas (correos, push, notificaciones) ≈ 1/7. |
| Recorridos F00–F17 | 18 tocados (4 parciales) | 18 | Parciales: F03 (no se registra un aviso por llamada), F06 (sumar apoyo solo se nombra), F08 (dictado sin texto transcrito), F15 (sin bandeja ARCOP). |
| Tareas (`catalogo-tareas.md`) | ≈ 60 | 110 | Faltan sobre todo VEC-03/05/06/08–11, ACC-02–04, PAT-11/15/17/19, OPE-02/03/12/18/20–24/28, SUP-02/03/08/10, JEF-05/08, ADM-03/06/07 y AUT-06–12. |
| Mapa como protagonista | ≈ 50 s | 28:31 | ≈ 3 % del video. Además el mapa aparece chico, al costado, en unos 12 min de tomas de la sala. |

Pantallas **no mostradas**: `pub-denuncia-sin-js`, `acc-olvide`, `acc-restablecer`, `acc-perfil`, `acc-logout`,
`vec-denuncia`, `vec-pedir-enlace`, `vec-abrir-enlace`, `vec-ajustes`, `vec-sin-conexion`, `con-escritorio`,
`con-sala-atajos`, `con-sala-filtros`, `adm-despacho` y `adm-mapa` (ocultas: el interruptor `mapas-del-panel` nace apagado; el mapa vive en la sala y en «Mapa de la sala», `/consola/sala/mapa`),
`adm-incidente-crear`, `adm-tipos-procedimiento`, `adm-arcop`, `adm-roles`, `adm-onboarding`, `adm-horizon`,
`ter-patente` (se ve solo en el panel), `ter-cola`, `ter-ayuda`, y los correos y push (`sal-*`).

---

## 2. El mapa en tiempo real (prioridad)

### 2.1 Qué puede mostrar el mapa hoy (inventario del código)

**Mapa de la sala** (`resources/js/consola/components/sala/MapaDeLaSala.tsx`, `MapaVivo.tsx`, lógica en
`resources/js/consola/sala/{marcadores,capasDelMapa,iconos,latido,avisosDeTerritorio}.ts`):

| Elemento | Detalle en el código | ¿Se vio? | Cuánto |
|---|---|---|---|
| Capas «En vivo · Recorrido · Calor · Cobertura» | `CAPAS` en `MapaDeLaSala.tsx:27-30` | Sí | ~20 s en total (cap. 16, pasos 7–10). |
| **Patrullas por estado (color)** | `COLOR_DE_ESTADO_DE_PATRULLA`: Disponible verde `bg-green-700`, En camino ámbar, En sitio azul, Fuera de servicio gris. Sigue `estado_despacho_para_mostrar`, así que un móvil «fuera de servicio» con un incidente encima se pinta «En camino». | De pasada | Siempre chico; nunca se explica. |
| Silueta por tipo de vehículo | `ICONO_DE_VEHICULO`: auto, moto, bicicleta. | De pasada | La flota demo tiene autos y 2 motos; ninguna bicicleta. |
| Pulso «en camino» | `patrullaEnCaminoParaElMapa()` | No se nota | — |
| Posición vieja translúcida | Más de 5 min: `POSICION_VIEJA_MS` en `capasDelMapa.ts` | No | — |
| **Rastro de 30 min por móvil**, del color del estado | `VENTANA_DEL_RASTRO_S = 30*60`, `alargarRastros()` | Se nombra | La voz lo dice en el cap. 16; a ese zoom no se distingue. |
| «Seguir a» y «Mostrar sólo ese móvil» (anillo celeste) | `MapaDeLaSala.tsx:559-568` | No | Se ve el selector en «Nadie». |
| **Incidentes por prioridad**: rombo con color **y letra** (A roja, M ámbar, B azul), gris sin prioridad | `COLOR_DE_PRIORIDAD`, `LETRA_DE_PRIORIDAD` | De pasada | Se ven los rombos; nunca se explica la letra. |
| Ícono por tipo | `ICONO_DE_INCIDENTE`: robo (bolso), hurto (billetera), VIF (casa), delito sexual (escudo), riña (rayo), vehículo abandonado (auto), ruidos (parlante), consumo (botella), comercio (toldo), cámara, pánico (sirena), otro (!) | De pasada | Íconos muy chicos. |
| **Pánico**: rojo con sirena, primero en el grupo | `COLOR_DE_PANICO`, `agruparPorPunto()` | Sí (banda roja) | El marcador en el mapa no se muestra de cerca. |
| Latido (3 veces y queda quieto) en pánico, prioridad alta, plazo vencido y patrulla en camino | `latido.ts`, `latir()` | No | — |
| Insignia de plazo **vencido** | `insigniaDeVencido()` | No en el mapa | Solo en las tarjetas. |
| Número de grupo: varios incidentes en el mismo punto, con pop-up «N incidentes en este punto» | `marcadores.ts:293-296` | No | — |
| Lista «Sin ubicar» junto al mapa y filtro «Sin ubicar» | `MapaDeLaSala.tsx:571-579`, `BarraDeFiltros.tsx:140` | No | Justo el caso de Luis (cap. 11). |
| «Últimas 12 horas» (eventos recientes) | `MapaDeLaSala.tsx:588` | Se ve chico | Legible en 20:40, sin explicar. |
| **Leyenda del mapa** (plegable) | `LeyendaDelMapa.tsx`, generada de las mismas tablas | No | El botón «Leyenda del mapa» se ve cerrado. |
| **Maximizar mapa** | `MapaVivo.tsx:652-656` | **No** | Es lo que más ayudaría a «ver» el mapa. |
| Límite comunal | Línea del territorio, `COLOR_DEL_LIMITE` | De pasada | — |
| Aviso de territorio: **salió de la comuna** (en vivo, evento `vehiculo.cruce_limite`) | `PatrullaCruzoLimiteComunal`, `avisosDeTerritorio.ts` | Sí | ~8 s (cap. 16, M-01). |
| Aviso de territorio: **señal perdida** (20 min sin GPS) | `AvisarSenalPerdida` (`avisos:sin-senal`, cada 5 min), `config/avisos.php` `sin_senal_minutos=20`, notificación `AvisoDeSenalPerdida` | Solo narrado | — |
| Aviso de territorio: **patrulla detenida** (20 min en un radio de 50 m) | `AvisarPatrullaDetenida` (`avisos:detenida`), `config/avisos.php` `detenida` | Solo narrado | — |
| **ETA** «Llega en ~N min», por ruta real (OSRM) | `useLlegadas.ts` (cada 30 s), `app/Services/Despacho/OsrmRuta.php` | Sí | En la tarjeta, cap. 06. |
| Patrullas cercanas / sugerida, por ruta real | `ModalDeAsignacion.tsx`, `GET /consola/sala/incidentes/{id}/patrullas` | Sí | Cap. 06 y 09. |
| Ordenar la cola por **«Cercanía a una patrulla»** | `BarraDeFiltros.tsx:24` | No | — |
| Recorrido de un turno: reproducir 1×/4×/16×, barra de tiempo, «Lo que pasó en el turno»; marcadores de inicio, fin y hechos | `VELOCIDADES`, `MapaDeLaSala.tsx:441-489`, `marcadores.ts:396-398` | De pasada | ~5 s, sin velocidades. |
| Calor: filtros por tipo, franja horaria, «Lunes a viernes / Fin de semana»; la prioridad alta pesa más | `MapaDeLaSala.tsx:519-541` | Sí | ~8 s, sin usar los filtros. |
| Cobertura (celdas verdes de una manzana, rango de fechas) | `MapaDeLaSala.tsx:551-552` | Mal | En 21:00 el mapa se ve casi sin verde: muy acercado, y el sembrado solo trae GPS de ayer y de hoy. |
| Modo noche (el mapa se atenúa) | `BotonDeModoNoche.tsx`, `sala/modoNoche.ts` | No | — |
| Contingencia (Reverb caído → sondeo, «Conectando») | `sala/contingencia.ts`, `BarraDeSala.tsx:41-44` | No | — |
| Cámaras como capa propia | — | — | **No existe** una capa de cámaras: el aviso de cámara es un incidente con ícono de cámara. No hay mapa de ubicación de cámaras (verificar si se quiere pedir). |

**Muro** (`resources/js/consola/pages/Muro.tsx`, ruta `/consola/muro`): televisor de solo lectura con
«Incidentes abiertos (N)», «Patrullas (N)» y el `MapaVivo`. Coordenadas redondeadas a ~100 m, sin dirección ni
relato, y los latidos a la vista. **Se vio ~5 s**, y los cortes de 21:05 y 21:11 salen **en negro** (verificar:
¿no alcanzó a cargar, o el modo oscuro del muro se grabó sin teselas?).

**Reproducción** (`resources/js/consola/pages/ReproduccionDeIncidente.tsx`, `routes/consola/reproduccion.php`):
se ve el recorrido GPS de la patrulla del incidente y «Lo que pasó», con velocidad, barra y «Maximizar».
**Se vio ~15 s** (21:10–21:20, …-000111).

**Mapa operativo de Filament** (`app/Filament/Pages/MapaOperativo.php`, `resources/js/mapa.js`): capas operativo,
calor, cobertura y recorrido. **Está oculto**: el mapa operativo vive solo en la consola (la sala y «Mapa de la
sala», `/consola/sala/mapa`). `/admin/mapa` y `/admin/despacho` dan 403 y salen del menú mientras el interruptor
`mapas-del-panel` esté apagado (nace apagado; `php artisan feature mapas-del-panel encendida` los devuelve sin
desplegar), y con `consola-react` encendida siguen retiradas. **No se muestran** ni en el video ni en los
manuales: lo vigente es la sala. En la tarjeta de la sala, un incidente sin ubicación trae el enlace **«Ubicar»**
(abre la sección «Dónde» de la ficha del panel, en otra pestaña), que reemplaza la bandeja «Sin ubicar» del mapa viejo.

### 2.2 Qué sembrar para que el mapa se vea vivo

Lo que ya existe:

- `php artisan demo:preparar-contexto --escena=inicio` deja **5 turnos abiertos** con posición y 125 puntos de
  GPS de las últimas ~2 h: P-01 (-34.0625,-70.7290), P-02 en sitio con el 114, P-04 en camino a la riña 115,
  M-01 fuera de servicio y M-02 con el pánico 116 (`DemoContextoSeeder::turnosAbiertos()`, líneas 296–330).
  También deja 13 incidentes de hoy (111–123) y 110 históricos de 34 días (`DemoContexto::HISTORIA = 110`).
  Las escenas son `apertura`, `inicio`, `asignado`, `en-sitio`, `resuelto` y `respondido`.
  **Problema:** los móviles quedan **quietos**. Solo se mueve el que el guion mueve: el APK con
  `recorrer()`/`moverGps()` en `demo/guiones/_terreno.mjs:278-289`, o la sala con `reportarPosicion()` en
  `demo/guiones/_sala.mjs:97`, que abre un `tinker` en Docker por cada punto (1–2 s cada uno).
- `php artisan demo:turno --patrullas=5 --avisos=12 --ritmo=15 --con-panico` (`SimuladorDeTurno`): abre turnos
  `DEMO-1…N`, mueve cada móvil ~200 m por tick dentro de la comuna, suelta avisos (tipos `paraCiudadano()` y un
  pánico cada 5) y atiende lo que la operadora le despacha: acepta, se acerca en saltos y resuelve.
  **Sirve para el ensayo, pero no para la cámara:** los textos dicen «[DEMO] Aviso de prueba N…», las
  direcciones «Dirección de prueba N» y los móviles «DEMO-N». Eso rompe la ficción del elenco. Además, el móvil
  solo se mueve una vez por aviso (cada `--ritmo` segundos): con ritmo 15 salta, no desliza.

**Recomendación para regrabar el mapa** (1, 2 y 5 hechos: el 2 es `demo:mover-flota`; el resto, ver §5c):

1. **Hecho:** para las tomas de mapa, sembrar con `demo:preparar-contexto --escena=inicio --sin-panico`. El 116 ya
   nace resuelto (no sale en la franja en ninguna escena) y `--sin-panico` le deja además el «Enterado» de Camila por
   el mismo camino que la sala (`ConstanciaDeEnterado`), que es lo que sobrevive a recargar la pestaña.
2. Lanzar en segundo plano un **mover-flota de la demo**: un comando nuevo, o una opción de `demo:turno` sobre los
   móviles del elenco P-01…M-02. Debería reportar posición cada 2–3 s por calles reales (interpolando entre
   puntos de `LUGARES` de `_terreno.mjs` o del callejero importado con `calles:importar`), con 4–5 móviles a la
   vez. Solo así se ven **varios móviles deslizándose y dejando rastro**.
3. Para «señal perdida»: dejar un móvil con su última posición a más de 20 min, correr `php artisan avisos:sin-senal`
   y tener el worker de colas corriendo, porque las notificaciones son `ShouldQueue` (verificar que Horizon esté
   arriba en el entorno de grabación). Para «detenida»: puntos de GPS de 20 min dentro de 50 m y
   `php artisan avisos:detenida`.
4. Para «fuera de comuna», repetir lo del cap. 16: `reportarPosicion('M-01', …)` fuera del límite.
5. **Hecho:** el sembrado deja GPS de los **7 días** anteriores para P-01, P-02, P-04 y M-02 (cada uno en su turno
   cerrado del día, por su sector). Grabar alejado (zoom de comuna completa) con rango de 7 días.

### 2.3 Escenas propuestas (un capítulo nuevo «16b · El mapa en vivo», ~3:30)

| # | Dur. | Actores | Qué se ve | Voz en off (tuteo) | Qué hace falta |
|---|---|---|---|---|---|
| M1 | 20 s | Camila | Sala → **«Maximizar mapa»**. La comuna entera, 5 móviles moviéndose, rombos de incidentes. | «Toca «Maximizar» y el mapa ocupa toda la pantalla: ves la comuna entera, cada patrulla y cada aviso abierto, en vivo.» | Mover-flota en segundo plano; pánico 116 en «Enterado». |
| M2 | 25 s | Camila | Abre la **Leyenda del mapa** y la recorre: estados de patrulla, vehículo, prioridad con letra, pánico, vencido, grupo, translúcida. | «La leyenda dice qué significa cada color y cada ícono. Fíjate en la letra del rombo: A, M o B. Así distingues la prioridad aunque no veas bien el color.» | Nada nuevo. |
| M3 | 25 s | Camila | Zoom a un móvil en camino: pulso ámbar, rastro de 30 min detrás; P-02 azul en sitio; M-01 gris. | «Verde, disponible. Ámbar, en camino, con la línea de lo que recorrió en la última media hora. Azul, en el lugar. Gris, fuera de servicio.» | Mover-flota con P-04 yendo a la 115. |
| M4 | 20 s | Camila | «Seguir a» → P-04 + «Mostrar sólo ese móvil»: anillo celeste, el mapa lo acompaña. | «Si quieres no perder de vista una patrulla, elígela en «Seguir a». El mapa la acompaña mientras se mueve.» | Ídem. |
| M5 | 20 s | Camila | Clic en un número de grupo: pop-up «3 incidentes en este punto», con el pánico primero. | «Cuando varios avisos caen en el mismo punto, ves un número. Tócalo y aparecen todos, primero el más urgente.» | Sembrar 3 incidentes en la misma coordenada: dos de cámara y un ruido (verificar). |
| M6 | 25 s | Camila + Felipe | Pánico en vivo: el marcador rojo con sirena **late tres veces** en el mapa maximizado y aparece la franja. | «Un pánico se ve de inmediato: rojo, con la sirena encima, y late para llamar tu atención. Después queda quieto, pero no desaparece.» | Pánico desde el APK, como en el cap. 10. |
| M7 | 30 s | Rodrigo | Tres avisos de territorio seguidos: «salió de la comuna» (M-01), «sin señal hace 20 min» (M-02), «detenida» (P-03 o P-02). | «La sala también cuida el territorio: te avisa si un móvil sale de la comuna, si deja de reportar o si lleva veinte minutos quieto sin estar en un procedimiento.» | `reportarPosicion` + `avisos:sin-senal` + `avisos:detenida` con el worker arriba. |
| M8 | 20 s | Camila | Panel lateral: lista **«Sin ubicar»**; filtro «Sin ubicar»; orden «Cercanía a una patrulla». | «Lo que no tiene ubicación no desaparece: queda en la lista «Sin ubicar», para que pidas el punto al vecino.» | El 122 de Luis antes del cap. 11. |
| M9 | 25 s | Rodrigo | «Recorrido»: elige el turno de ayer de la P-01 y lo reproduce a **16×**; «Lo que pasó en el turno» se va marcando. | «En «Recorrido» eliges un turno y lo reproduces: a dieciséis veces, ocho horas de patrullaje pasan en un minuto.» | Ya sembrado (350 puntos de ayer). |
| M10 | 20 s | Rodrigo | «Calor» con el filtro «Fin de semana» y la franja noche; después, tipo «Robo». | «En «Calor» ves dónde se concentran los hechos. Filtra por tipo, hora o días, y compara la semana con el fin de semana.» | Los 110 históricos ya bastan (verificar densidad). |
| M11 | 15 s | Rodrigo | «Cobertura» con zoom de comuna y rango de 7 días. | «Y «Cobertura» te muestra por dónde pasaron las patrullas. Donde no hay verde, no pasó nadie esta semana.» | GPS de 7 días (hoy solo hay ayer y hoy). |
| M12 | 15 s | — | Muro en el televisor, a pantalla completa, con el mapa y el latido. | «En la pared, la vista muro muestra lo mismo sin datos personales: sin direcciones exactas y sin relatos.» | Comprobar por qué salió negro (verificar). |
| M13 | 10 s | Camila | Modo noche: el mapa se atenúa. | «De noche, el modo noche baja el brillo de la sala y del mapa.» | Grabar con `prefers-color-scheme: dark` (Playwright `colorScheme`). |

---

## 3. Todos los tipos de incidente

### 3.1 Catálogo real (`database/seeders/TiposIncidenteSeeder.php` + tipos internos)

**Plazos (SLA).** Ningún tipo trae un SLA propio sembrado: las columnas `sla_*_min` quedan `null` y rigen los
globales de `config/avisos.php`.

| Situación | Plazo global |
|---|---|
| Pánico | **2 min** |
| Denuncia sin confirmar | **15 min** |
| Confirmado sin asignar | **10 min** |
| Asignado sin aceptar | **5 min** |
| Segundo escalón (solo denuncia nueva, a supervisor, jefatura y administrador) | **60 min** |

El cap. 01 le pone a Riña un SLA propio de 5 min, pero `restaurarPanel()` lo deshace al terminar.

| Código | Nombre | Grupo | Prioridad sugerida | SLA | Desvío | Origen posible | ¿Apareció? |
|---|---|---|---|---|---|---|---|
| `vif` | Violencia intrafamiliar | Personas | **Alta** | global | **149** | ciudadano, llamada, radio, WhatsApp, presencial | **No** (solo pesa en el calor) |
| `delito_sexual` | Delito sexual | Personas | **Alta** | global | **1455** | ídem | **No** (ni siquiera en la historia sembrada) |
| `rina` | Riña | Personas | **Alta** | global (5 min en cap. 01) | — | ídem | Sí: …-000115, cap. 09 |
| `robo` | Robo | Contra la propiedad | **Alta** | global | — | ídem | Sí: …-000123 (caso de Marta) y …-000112 |
| `hurto` | Hurto | Contra la propiedad | Media | global | — | ídem | Sí: …-000117 y …-000111 (reproducción) |
| `vehiculo_abandonado` | Vehículo abandonado | Contra la propiedad | Baja | global | — | ídem | Sí: …-000122 (Luis) |
| `ruidos_molestos` | Ruidos molestos | Convivencia | Baja | global | — | ídem | Sí: …-000121 (vencido) y …-000119 |
| `consumo_via_publica` | Consumo en vía pública | Convivencia | Media | global | — | ídem | Sí: …-000114 (y procedimiento de Daniela) |
| `comercio_ambulante` | Comercio ambulante | Convivencia | Baja | global | — | ídem | Sí: …-000120 y …-000113 |
| `otro` | Otro | Otros | Media | global | — | ídem | **No** |
| `camara` (interno, `visible_ciudadano=false`) | Detección de cámara | — | Media | global (denuncia/confirmar) | — | **solo cámara** (`POST /api/camaras/incidentes`, `CamaraController`) | Sí: …-000118, cap. 12 |
| `panico_patrulla` (interno) | Pánico de patrulla | — | **Alta** | **2 min** | — | **solo APK** (`POST /api/terreno/panico`, `PatrulleroController::tipoParaPanico()`) | Sí: …-000116 sembrado y el de la P-04 en vivo, cap. 10 |

**Orígenes** (`app/Enums/OrigenIncidente.php`): `ciudadano` (web y PWA), `llamada`, `whatsapp`, `presencial`,
`radio`, `camara` y `otro`. La central registra los cuatro primeros no ciudadanos en `/admin/incidentes/create`,
que **no se mostró**. Desenlaces: `resuelto`, `no_constatado`, `falso_aviso`, `derivado` y `sin_ubicar`. En el
video solo se vio «Resuelto en el lugar».

**Colores.** En la sala y el mapa: Alta rojo `bg-red-700` con «A», Media ámbar con «M», Baja azul `bg-blue-700`
con «B» y pánico rojo con sirena. En el panel (Filament) Baja es **gris** (`Prioridad::color()` = `gray`), no
azul. Esa diferencia conviene no mostrarla lado a lado o explicarla (verificar si se quiere unificar).

### 3.2 Montaje propuesto: «Una sala cargada» (~2:00, capítulo 09b o video corto T2)

**Preparación (fuera de cámara).** Sembrar con `--escena=inicio`, marcar «Enterado» en el 116 y agregar
**VIF, Delito sexual y Otro** por el mismo camino que el sembrado. Los datos del denunciante van en `vecino` o
`reportado_por`, y no viajan a la sala.

- VIF: por llamada, «Vecina escucha gritos y golpes en la casa del lado», dirección en Villa El Parque.
- Delito sexual: denuncia ciudadana «Acoso a una estudiante en el paradero», **sin detalles**.
- Otro: por WhatsApp, «Cable eléctrico cortado colgando sobre la vereda».

**Hecho:** `demo:preparar-contexto --escena=sala-cargada --sin-panico` deja esto sembrado: `inicio` más once avisos
(folios …-000501 a …-000511) con VIF, Delito sexual y Otro con los textos de arriba, vencidos y por vencer, y un grupo
de tres en la estación (dos de CAM-03 y un ruido). Con eso, los 12 tipos quedan a la vista (el pánico, resuelto). El
semáforo queda en **«Saturada»**: pasa a ese nivel con 2 abiertos o más por patrulla disponible
(`config/avisos.php`, `carga.saturada_por_patrulla=2`), y la sala cargada deja 19 abiertos para 2 patrullas libres
(P-01 y M-02). Ojo: `inicio` ya da 8 abiertos para esas 2 patrullas, así que también sale «Saturada».

| # | Dur. | Qué se ve | Voz en off |
|---|---|---|---|
| T1 | 15 s | Sala completa, las tres columnas llenas, semáforo **«Saturada»**. | «Así se ve una tarde cargada: avisos de todo tipo y más trabajo que patrullas libres. El semáforo lo dice: saturada.» |
| T2 | 25 s | Filtro de prioridad «Alta» → quedan VIF, Delito sexual, Riña, Robo y pánico. Mapa maximizado con rombos «A». | «Filtra por prioridad alta y quedan los que no pueden esperar: violencia intrafamiliar, delito sexual, riñas, robos y pánicos.» |
| T3 | 20 s | Filtro «Media» y después «Baja»: hurto, consumo, otro y cámara; ruidos, comercio y vehículo abandonado. | «La prioridad viene sugerida por el tipo, pero no es fija: si el relato lo pide, la central la cambia.» |
| T4 | 20 s | Teléfono: el selector de la denuncia agrupado (Personas / Contra la propiedad / Convivencia / Otros); al elegir VIF aparece el aviso del **149**. | «El vecino elige el tipo en grupos. Si elige violencia intrafamiliar o delito sexual, la página le recuerda el 149 o el 1455 antes de seguir.» |
| T5 | 20 s | Tarjetas lado a lado con «Por vencer» y «Vencido» y el borde rojo; «Sólo vencidos». | «Cada tipo tiene su plazo. Cuando se acerca, la tarjeta dice «Por vencer»; cuando pasa, «Vencido», con borde rojo.» |
| T6 | 20 s | Panel → Tipos de incidente: la lista completa con prioridad, y la ficha de Riña con «SLA propio y protocolo». | «La lista la mantiene la Dirección desde el panel: nombre, prioridad, plazo propio y protocolo, sin tocar el sistema.» |

---

## 4. Otras funcionalidades no mostradas o mostradas de pasada

Orden por valor para el público (operadores, supervisores, jefatura, municipalidad). Las duraciones son de la escena
propuesta.

### 4.1 Sala de operaciones — operador y supervisor (valor ALTO)

| Funcionalidad | Dónde | Por qué vale | Escena propuesta | Dur. |
|---|---|---|---|---|
| **Atajos de teclado** (N, C, D, A, 1·2·3, R, X, /, F, ?) | `resources/js/consola/sala/atajos.ts:44-56`, `AyudaDeAtajos.tsx` | Despachar sin mouse es lo que pide un operador con experiencia. | «?» abre la ayuda. Camila hace N → C → A → 1 → Enter: confirma y asigna en 4 teclas. | 40 s |
| **Buscar y filtrar** (folio, prioridad, origen, tipo, «Sólo vencidos», «Sólo pánicos», «Sin ubicar», orden) | `BarraDeFiltros.tsx` | Con 20 avisos, encontrar el correcto es la mitad del trabajo. | «/» y escribe «Los Castaños»; después «Más filtros» → «Sólo vencidos». | 30 s |
| **Descartar un aviso con motivo** (se abrió, no se ejecutó) | `POST /consola/sala/incidentes/{id}/descartar`, OPE-06 | Los avisos falsos y duplicados son frecuentes. | Descartar el 121, duplicado del 119, con motivo. | 20 s |
| **Resolver desde la sala** (sin APK, por radio) | `sala.resolver`, OPE-11 | Pasa cuando la patrulla informa por radio. | Resolver el 115 con desenlace «No constatado» y plantilla. | 25 s |
| **Sonido de alertas y avisos del sistema** | `AvisosDeSla.tsx:304-312` («Sonido activado / Silenciado») | Explica por qué suena la sala. | Mostrar el botón y el orden de urgencia (pánico > vencido > por vencer). | 15 s |
| **Modo contingencia** (sin tiempo real: sondeo y reconciliación) | `sala/contingencia.ts`, `useSalaEnVivo.ts:300-306` | Tranquiliza: si se cae la conexión, la sala sigue. | Detener Reverb en local (`docker compose stop reverb`, verificar el nombre del servicio): la barra pasa a «Conectando» o contingencia y vuelve «En vivo». | 30 s |
| **Modo noche** | `BotonDeModoNoche.tsx` | Turnos nocturnos. | Ver M13. | 10 s |
| **Pantalla completa** (F) y «Panel de administración» en otra pestaña | `BarraDeSala.tsx:144-152` | Ergonomía. | Dentro de la escena de atajos. | — |
| **Escritorio de la consola** (`/consola`) | `resources/js/consola/pages/Escritorio.tsx`, ADM-07 | Existe y no se ve nunca. | 10 s al entrar (verificar qué indicadores muestra con datos demo). | 10 s |

### 4.2 Panel de gestión — operador y supervisor

| Funcionalidad | Dónde | Por qué vale | Escena propuesta | Dur. |
|---|---|---|---|---|
| **Registrar un aviso por llamada, radio, WhatsApp o presencial** | `/admin/incidentes/create`, `IncidenteForm.php`, OPE-18 | Es la mitad de los avisos reales (el 30 % por llamada en la historia sembrada). **Hoy el cap. 11 parte con el aviso de Luis ya sembrado.** | Camila recibe la llamada de Luis y crea el aviso: tipo, origen «Llamada», dirección aproximada con callejero y geocodificación. Enlaza con el cap. 11. | 45 s |
| **Sumar y liberar una patrulla de apoyo** | `Action::make('sumarApoyo')` / `liberarApoyo` en `EditIncidente.php`, OPE-21 | Hoy solo se nombra en el cap. 09. | Riña 115 → «Sumar apoyo» con la M-01; en el mapa, dos móviles convergen. | 30 s |
| **Confirmar o descartar en lote** | `BulkAction::make('confirmarEnLote')` / `descartarEnLote`, OPE-20 | Limpia el embudo de denuncias (el comentario de `PoliticaDeAvisos` dice que 93 de 97 seguían sin confirmar). | Pestaña «Por confirmar», marcar 3 → confirmar en lote. | 20 s |
| **Registrar por radio el acuse o la llegada** | `Action::make('aceptar')` / `enSitio` en `EditIncidente.php`, OPE-22 | La patrulla sin teléfono. | Marcar «En sitio» por radio. | 15 s |
| **Cambiar el móvil sin cerrar el turno** | `Action::make('cambiarMovil')` en `EditTurno.php`, OPE-02 | Una pana a mitad del turno. | P-01 pasa a P-03. | 20 s |
| **Cerrar un turno desde el panel** | `Action::make('cerrarTurno')`, OPE-03 | El patrullero se fue sin cerrar. | — | 15 s |
| **Revisar cierres que el vecino objetó** («No se resolvió») | Respuestas de vecinos, SUP-02 | Calidad de servicio. | Filtro por «No», abrir el incidente. | 20 s |

### 4.3 App de terreno — patrullero

| Funcionalidad | Dónde | Por qué vale | Escena | Dur. |
|---|---|---|---|---|
| **Trabajar sin señal** (cola sin conexión y reintentos) | `resources/app-terreno/ui/ColaPendiente.tsx`, `EstadoDeConexion.tsx`, PAT-17 | Graneros tiene zonas sin señal: es la duda número uno de los patrulleros. | Modo avión (Playwright `context.setOffline(true)`), resolver, ver «pendiente de enviar» y reconectar para que suba. | 40 s |
| **Cola de la patrulla** («cuántos vienen después») y trabajo de apoyo | `ter-cola`, PAT-11 | Completa el «encolar» del cap. 09 visto desde la calle. | P-04 ve «1 en cola». | 20 s |
| **Disponible / Fuera de servicio** | `TrioDeEstado.tsx`, PAT-05 | Explica el gris del mapa. | Pedro pasa a «Fuera de servicio» (almuerzo) y el mapa se pone gris. | 20 s |
| **Patente sugerida por foto** (en el APK) | `PatenteSugerida.tsx`, PAT-15; requiere `patente-por-foto` + microservicio `vision` | Hoy solo se ve la patente ya confirmada en el panel. | Foto del auto → «ZZKT42 (confianza alta)» → confirmar. **Requiere levantar `vision` en local** (verificar). | 30 s |
| **Salir del dispositivo** (teléfono compartido; borra todo) | PAT-19, `salir()` | Ley 21.719 en la práctica. | Botón «Salir del dispositivo». | 15 s |
| **Ayuda, avisos y tema** | `Ayuda.tsx`, `EstadoDeAvisos.tsx`, `ConmutadorDeTema.tsx` | Autoayuda. | 10 s. | 10 s |
| **Llamar a la central** | `LlamarALaCentral.tsx` | Solo aparece si `DESPACHO_TELEFONO_CENTRAL` está configurada (CLAUDE.md: pendiente para César). | Solo si se configura. | 10 s |

### 4.4 Vecino y afectado — municipalidad y vecinos

| Funcionalidad | Dónde | Escena | Dur. |
|---|---|---|---|
| **Denunciar desde la app del vecino** | `vec-denuncia`, VEC-03 | Marta hace un segundo aviso desde la PWA. | 30 s |
| **Activar notificaciones push** | `routes/vecino/push.php`, VEC-05 | **El navegador de grabación no tiene push**: grabar un clip en un teléfono real (ya previsto en el guion, §5). | 20 s |
| **Recuperar avisos en otro teléfono con el correo** (enlace mágico) | `routes/vecino/enlace.php`, VEC-09 | Pedir el enlace y abrirlo. El correo se muestra con Mailpit o el log local (verificar). | 30 s |
| **Olvidar este teléfono / dejar de compartir** | `routes/vecino/ajustes.php`, VEC-10/11 | Ajustes → «Olvidar este teléfono». | 20 s |
| **Cambiar la respuesta (7 días)** | VEC-08 | — | 15 s |
| **Denuncia sin JavaScript** | `pub-denuncia-sin-js` (`denuncia-en-react` apagado) | Solo para el público técnico; valor bajo. | 15 s |
| **Correo de estado al vecino** | `sal-correo-vecino` | Mostrar el correo en el buzón local. | 10 s |

### 4.5 Jefatura y municipalidad

| Funcionalidad | Dónde | Por qué vale | Escena | Dur. |
|---|---|---|---|---|
| **Retener y entregar copia de audio** (Fiscalía u oficio) | `Action::make('retener')`, `levantarRetencion`, `descargar` en `app/Filament/Widgets/CronologiaDeAudio.php`, JEF-05 / SUP-03 | Cadena de custodia: interesa a jurídica y jefatura. | Verónica retiene el audio del 116 y descarga la copia con motivo. | 40 s |
| **Bandeja «Solicitudes ARCOP»** | Plugin `PanelArcopPlugin` (`muni-ui`), widget `SolicitudesArcopPorVencerWidget`, SUP-08 / JEF-08 | Ley 21.719: la municipalidad debe responder en plazo. **No se grabó porque faltan `PRIVACIDAD_SISTEMA` y `PRIVACIDAD_DISCO_EVIDENCIA` en local.** | Recibir en el mesón (OPE-28), resolver y entregar el expediente. | 60 s |
| **Widget «Alertas de la sala (últimos 30 días)»** | `app/Filament/Widgets/AlertasDeLaSala.php` | Hoy dice «Sin datos suficientes» en 3 de 4 tarjetas. | Sembrar alertas históricas y volver a grabar el escritorio (verificar qué tabla lee). | 15 s |
| **Escalamiento por correo** si nadie atiende | `EscalarSiNadieAtendio` (cada 2 min), `PoliticaDeAvisos::decidir()`: pánico → operador y supervisor en 2 min; denuncia nueva → operador en 15 min y segundo escalón a supervisor, jefatura y administrador a los 60; asignado → patrullero en 5; sin atender → operador y supervisor en 10 | Muestra que el sistema no deja caer avisos. | Dejar vencer un aviso y mostrar el correo en el buzón local. | 30 s |
| **Tendencias con filtros**; **reporte por móvil** | `ReporteTendencias.php` | Se vio, pero sin interacción. | — | — |

### 4.6 Administración

| Funcionalidad | Dónde | Escena | Dur. | Comentario |
|---|---|---|---|---|
| **Tours guiados** (Onboarding) | `OnboardingTourResource`, `routes/api.php:27-29`, ACC-04 / ADM-06 | Un funcionario nuevo ve el tour y lo repite. | 30 s | **Hoy los guiones lo cierran** (`cerrarTour()`), y es ideal para inducción. |
| **Recuperar contraseña**, perfil y cerrar sesión | ACC-02/03 | — | 30 s | — |
| **Roles y permisos** | Shield, ADM-03 | Vista general, sin editar. | 15 s | Ver §6. |
| **Tipos de procedimiento** | `TipoProcedimientoResource` | Pasos del procedimiento de consumo. | 20 s | — |
| **Cierre automático de turnos olvidados** (`turnos:cerrar-vencidos`, cada hora) | `CerrarTurnosVencidos.php`, AUT-06 | Narrar sobre la lista de turnos. | 10 s | — |
| **Borrado y anonimización por plazo** (nocturno) | `routes/console.php`: `vehiculos:purgar-rastro` 00:30, `avisos:purgar` 00:15, `novedades:purgar` 00:20, `incidentes:anonimizar-denunciantes` 01:15, `vecino:purgar` 01:45 | Placa con la tabla de plazos. | 20 s | No se muestra en pantalla. |
| **Respaldos** (`backup:run` 01:30, `backup:monitor`) | AUT-08 | Tarjeta en «Salud del sistema». | 10 s | — |

### 4.7 Interruptores apagados por defecto: hay que encenderlos en el entorno de grabación

`config/features.php` los declara todos en `false`. `php artisan demo:preparar-contexto --interruptores` enciende
`denuncia-en-react`, `pwa-del-vecino`, `consola-react`, `eventos-de-camaras`, `patente-por-foto` y
`grabacion-de-terreno`. **`difuminado-de-caras` NO está en esa lista**
(`DemoPrepararContexto::INTERRUPTORES`): el cap. 20 usa una copia difuminada fabricada antes de grabar.

| Interruptor | Qué habilita | Qué faltó en el video | Qué hace falta para grabarlo |
|---|---|---|---|
| `patente-por-foto` | Lectura de patente en el APK | La sugerencia en vivo | Microservicio `vision` en local (`VISION_URL`, `VISION_TOKEN`) (verificar que el compose local lo levante). |
| `difuminado-de-caras` | Copia difuminada automática; «Ver original» con motivo | El difuminado ocurriendo solo (evento `FotoProcesada`) | `php artisan feature difuminado-de-caras encendida` + `vision` + worker de colas. Orden del runbook: C → A → B. |
| `eventos-de-camaras` | Código de evento, deduplicado y captura del NVR | Un evento que **entra en vivo** (hoy es sembrado) y el deduplicado | Un POST a `/api/camaras/incidentes` con `CAMARAS_TOKEN`. El guion no lee el token: hace falta un comando local de demo que lo firme (§5c). |
| `grabacion-de-terreno` | Audio de intervención y dictado | La **transcripción real** (hoy se muestra la sembrada del 116) | Microservicio `transcriptor` en local (verificar). |

---

## 5. Propuesta de estructura

### 5a. Capítulos nuevos para el tutorial completo

| Nuevo | Dónde insertarlo | Contenido | Dur. |
|---|---|---|---|
| **05b · La sala a fondo** | Después del 05 | Atajos, buscar y filtrar, descartar con motivo, sonido y modo noche (§4.1). | 2:00 |
| **09b · Todos los avisos** | Después del 09 | Montaje de §3.2 (los 12 tipos, prioridades, semáforo «Saturada», desvío 149/1455). | 2:00 |
| **11a · El aviso que llega por teléfono** | Antes del 11 (lo reemplaza en parte) | Registrar la llamada de Luis en el panel. Enlaza sin corte con el enlace de ubicación y la lista «Sin ubicar» del mapa. | 1:00 |
| **09c · Apoyo y lote** | Después del 09b | Sumar y liberar apoyo con el mapa maximizado mostrando la convergencia; confirmar en lote. | 1:00 |
| **16b · El mapa en vivo** | Después del 16 (el 16 queda solo con alertas y presencia) | Escenas M1–M13 de §2.3. | 3:30 |
| **17c · Sin señal** | Después del 17a | Trabajo offline en el APK y el aviso «sin señal» en la sala. | 1:00 |
| **20b · Derechos ARCOP y audio** | Después del 20 | Bandeja ARCOP (con `PRIVACIDAD_*` configuradas) y retener/entregar audio. | 1:30 |

Suman ≈ 12 min: el tutorial pasaría a ~40 min. Por eso conviene más la opción (b).

### 5b. Videos cortos por tema (≤ 3 min), en este orden

| # | Título | Rol | Contenido | Dur. |
|---|---|---|---|---|
| 1 | **El mapa en vivo** | Operador y supervisor | M1–M8 (maximizar, leyenda, estados, seguir, pánico, territorio, sin ubicar) | 3:00 |
| 2 | **Todos los avisos de un vistazo** | Operador | §3.2 | 2:00 |
| 3 | **Revisar un turno y dónde pasan las cosas** | Supervisor y jefatura | M9–M12 (recorrido 16×, calor con filtros, cobertura, muro) + reproducción | 2:30 |
| 4 | **Despachar con el teclado** | Operador | Atajos, filtros, descartar, resolver por radio | 2:30 |
| 5 | **Cuando el aviso llega por teléfono** | Operador | Registrar la llamada → enlace de ubicación → despachar | 2:30 |
| 6 | **Apoyo, cola y lote** | Operador y supervisor | Sumar apoyo, encolar visto desde el APK, confirmar en lote | 2:00 |
| 7 | **En la calle sin señal** | Patrullero | Offline, cola, disponible y fuera de servicio, salir del dispositivo | 2:30 |
| 8 | **Cámaras y fotos inteligentes** | Operador y jefatura | Evento de cámara en vivo con deduplicado, patente sugerida, difuminado automático (con interruptores y microservicios) | 3:00 |
| 9 | **Audio: grabar, transcribir, retener y entregar** | Patrullero y jefatura | Transcripción real y cadena de custodia | 2:30 |
| 10 | **Privacidad en la práctica** | Supervisor, jefatura y administración | Bandeja ARCOP, olvidar teléfono del vecino, plazos de borrado | 3:00 |

Opcionales: «Tu primer día» (tour guiado, recuperar contraseña, perfil) y «La app del vecino a fondo» (denuncia desde
la app, push en teléfono real, enlace mágico, ajustes).

### 5c. Cambios que necesitarían demo-engine y los guiones (1 a 5 y 7 hechos; 2, 3 y 4 en `demo:preparar-contexto`)

1. **Mover la flota de la demo en segundo plano.** *Hecho:* `php artisan demo:mover-flota` (por defecto
   `--moviles=P-01,P-02,P-04,M-01,M-02 --cada=2 --ticks=0`, o sea, hasta Ctrl+C). Mueve sólo los turnos abiertos del
   elenco, ~40 m por paso, por una ronda de su sector entre puntos que la demo ya usa, y escribe por
   `Vehiculo::registrarPosicion()` (el camino de la API, con el evento en vivo). M-01 fuera de servicio no se
   mueve, P-02 en sitio tiembla unos metros y P-04 se acerca a la 115 a 20 m por paso hasta quedar a 20 m del
   rombo. Ojo: con `--escena=inicio` P-04 parte a ~165 m, así que llega en ~9 pasos (~18 s con `--cada=2`);
   lanza el comando justo antes de la toma M3/M4. El guion c16b lo lanza con `moverFlota()` de `_sala.mjs` (`--cada=3 --ticks=25`) justo antes de M3.
2. **Hecho · Escena `sala-cargada`** (`demo:preparar-contexto --escena=sala-cargada`): `inicio` más avisos de todos
   los tipos del catálogo (VIF, Delito sexual y Otro incluidos), nueve vencidos y tres por vencer, un grupo de tres
   en la misma coordenada (dos de cámara y un ruido) y el semáforo en «Saturada» (19 abiertos para dos
   patrullas libres; umbral `avisos.carga.saturada_por_patrulla`). Folios …-000501 a …-000511, fuera del rango donde
   caen los avisos grabados en vivo; el JSON (`--json`) los entrega en `sala_cargada`.
3. **Hecho · `--sin-panico`**, combinable con cualquier escena: deja el «Enterado» de Camila en el 116 con
   `ConstanciaDeEnterado` (el camino de `EnteradoDeAlertaController`). Como el 116 ya nace resuelto, la franja no sale
   con o sin la opción. c09b graba con `--escena=sala-cargada --sin-panico` y c16b con `--escena=inicio --sin-panico`;
   el pánico que presentan el cap. 10 y la escena M6 lo crea el APK en vivo.
4. **Hecho · GPS de 7 días** para P-01, P-02, P-04 y M-02, y **alertas históricas** para `AlertasDeLaSala`: seis
   pánicos en los últimos 28 días (cinco con «Enterado») y ocho denuncias que escalaron sin confirmar (seis con
   «Enterado»), con los avisos de escalamiento ya leídos y sólo para el elenco. `--limpiar` los borra.
5. **Hecho.** **Disparador local de evento de cámara** firmado con `CAMARAS_TOKEN` (p. ej. `demo:evento-camara CAM-07
   WanderDetection`), para verlo entrar en vivo y el deduplicado. Solo `local`/`testing`, como los demás `demo:*`.
   Implementado como `php artisan demo:evento-camara {camara} {tipo=WanderDetection}` (cámaras CAM-03 y CAM-07): hace una
   petición interna a la API real, así que pasa por el token, el `throttle:camaras` y el deduplicado de producción.
6. **Disparadores de territorio** en el guion: envejecer `ultima_posicion` o sembrar puntos quietos, más
   `artisan('avisos:sin-senal')` y `artisan('avisos:detenida')`, con el worker de colas arriba.
7. **Hecho · Ayudante de mapa** en `demo/guiones/_sala.mjs`: `maximizarMapa(page)`, `abrirLeyenda(page)`, `seguir(page, 'P-04')`
   y `capa(page, 'calor', {tipo, franja, dias})`, más un `mapaQuieto()` común (ya no vive dentro de `c16`; espera `data-mapa-quieto="si"` si existe).
8. **demo-engine:** un modo de cámara que haga zoom sobre una región del mapa sin perder los marcadores (el
   `enfocar()` actual escala el DOM completo; verificar cómo se ve MapLibre escalado), y soporte de
   `colorScheme: 'dark'` por escena para el modo noche.
9. **Arreglar la toma del muro** (salió negra) y **grabar con la ventana más ancha** o con «Maximizar» siempre
   que la voz hable del mapa.
10. **Entorno de grabación:** `vision` y `transcriptor` levantados, `PRIVACIDAD_SISTEMA` y `PRIVACIDAD_DISCO_EVIDENCIA`
    configuradas, `difuminado-de-caras` encendido, Mailpit o buzón local para mostrar correos (verificar qué usa
    el compose local), y Horizon corriendo.

---

## 6. Qué NO conviene mostrar

Según `CLAUDE.md`, `docs/privacidad/decisiones-del-municipio.md` (citado en CLAUDE.md) y la Ley 21.719:

- **Datos del denunciante** en cualquier pantalla con zoom: RUT, teléfono y correo de Marta en el formulario. Hoy
  son ficticios; si alguna vez se graba con datos reales, se difuminan. La sala no los muestra por diseño («Nada
  del reportante viaja a la sala»). **No** abrir en cámara `/admin/incidentes/{id}/edit` en la sección del
  reportante con datos reales.
- **Fotos originales sin difuminar** de terceros, salvo la foto sintética de la demo. «Ver original» se muestra
  como procedimiento, con motivo y bitácora, nunca como galería.
- **Direcciones exactas y relatos en el muro**: el muro ya los recorta. No grabar la sala en un televisor como si
  fuera el muro.
- **Tokens y secretos:** `CAMARAS_TOKEN`, `VISION_TOKEN`, `INGEST_TOKEN`, el token del enlace de ubicación (se
  muestra una sola vez; en el cap. 11 conviene no dejar legible la URL completa), las claves VAPID, el keystore
  del APK, el `.env`, los códigos de segundo factor de cuentas reales (el del video es de demo y se genera en el
  momento) y la cookie `vecino_dispositivo`.
- **Pantallas de administración sensibles:** Horizon (`adm-horizon`: colas con payloads), edición de roles y
  permisos de Shield (mostrar solo la lista), la bitácora de auditoría con IPs (guarda `ip_hash`; aun así, no
  hacer zoom en filas de usuarios reales), «Salud del sistema» con rutas o hosts internos si los tuviera
  (verificar), y el comando `terreno:revocar-tokens` con correos reales.
- **Audio real** de intervenciones y transcripciones con nombres: usar solo el sembrado.
- **Comandos que no existen en producción** (`demo:*`, `carga:reverb`): no mostrarlos como parte del sistema.
  `demo:turno` escribe «[DEMO]» en pantalla.
- **Presencia de la sala** con nombres reales de funcionarios («Quién está en la sala»): en el video son del
  elenco; con personal real, se tapa.
- **Personas reales:** ningún funcionario ni vecino real. El elenco es ficticio con retratos IA
  (`demo/assets/*.png`); se mantiene así, igual que las patentes de la serie «ZZ».
