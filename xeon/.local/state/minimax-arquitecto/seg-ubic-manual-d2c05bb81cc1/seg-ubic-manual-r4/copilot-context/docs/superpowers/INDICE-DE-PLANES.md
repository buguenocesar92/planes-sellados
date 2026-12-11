# Índice de specs, planes, traspasos y backlog — seguridad-graneros

Fecha: 2026-09-23. Repo `muni-graneros/seguridad-graneros` (CAD municipal), checkout de trabajo
`/home/cesar/Dev/seguridad-nivelar`, rama `fase4-completar` (98 commits sobre `develop`, sin
pushear).

## Qué es esto

Un único mapa de **todo** lo que hay escrito en `docs/superpowers/{specs,plans,handoff,backlog}` y
en los runbooks de nivel superior (`docs/DESPLIEGUE*.md`, `docs/PENDIENTE.md`), agrupado por la
aplicación que toca: APK del patrullero, PWA/web del vecino, consola de operador, panel Filament y
lo transversal. Para cada documento: qué es, cuándo se escribió, qué prometía y **qué hay realmente
commiteado**, verificado contra `git log` (no contra lo que dice el propio documento, que en varios
casos quedó atrás del código).

**Hallazgo al armar este índice:** el traspaso `docs/superpowers/handoff/2026-09-23-pendientes.md`
(escrito hoy a las 10:28) ya está desactualizado a las 18:00: en el medio se cerró completo el spec
de paridad del mapa de la sala con Filament, se avanzó el de permisos/cola/llegada, se creó el
backlog de la sesión y entró un cambio de límite comunal que no tiene spec propio. Este índice usa
el estado real (`git log`); el traspaso sigue siendo la mejor fuente para *cómo* trabajar (comandos,
reglas, entorno), no para *qué* falta.

## Cómo se mantiene

Este documento **no se actualiza solo**. Está pensado para regenerarse cada vez que se cierre una
fase grande o antes de retomar el trabajo tras una pausa larga: repetir la misma verificación
(`git log --oneline develop..fase4-completar`, grep por palabras clave de cada tarea, contraste con
el handoff y el backlog) en vez de confiar en el estado que un documento anterior afirma.

Leyenda de estado: ✅ terminado (commiteado y, cuando el plan lo pedía, verificado con suite) ·
🟡 parcial (se detalla qué falta) · ⬜ no empezado (solo spec/plan) · ❓ sin evidencia verificable.

---

## 1. APK del patrullero (`resources/app-terreno/`, `android/`)

| Documento | Tipo | Fecha | Objetivo | Estado | Evidencia |
|---|---|---|---|---|---|
| `specs/2026-09-16-terreno-en-react-design.md` | spec | 2026-09-16 | Reescribir la interfaz Alpine del APK en React dentro del mismo Capacitor; retirar la PWA `/terreno` | ✅ terminado | `plans/2026-09-20-terreno-en-react.md` (134 tareas) mergeado a `develop` vía rama `fase3-t1-revocar` (PR borrador `docs/PR-FASE3-BORRADOR.md`, ~102 commits, 20 sub-ramas `fase3-t*`, merges hasta `a99c02f`). `resources/app-terreno/turno.ts` existe en `develop`. |
| `specs/2026-09-21-fase4-1-desatascar-embudo-design.md` | spec | 2026-09-21 | Confirmar/descartar avisos, acuse de recibo del APK, GPS en denuncias | ✅ terminado | `plans/2026-09-21-fase4-1-desatascar-embudo.md` — handoff: «Verificada y revisada, develop local». Sin checkboxes en el plan (formato de tareas con código literal, no `- [ ]`). |
| `specs/2026-09-21-grabacion-y-transcripcion-terreno-design.md` | spec | 2026-09-21 | Grabar audio por intervención (30 min, tramos cifrados) y dictado, transcripción con Whisper autoalojado, todo detrás de un interruptor apagado | ✅ terminado (código); interruptor sigue apagado por diseño | `plans/2026-09-21-grabacion-y-transcripcion-terreno.md`. `app/Services/Terreno/AudioDeTerreno.php` existe en `develop`. Handoff: «Verificado, revisado dos veces, interruptor `grabacion-de-terreno` apagado». No se enciende sin las puertas de spec §7 (consulta jurídica pendiente). |
| `specs/2026-09-22-fase4-5-terreno-ronda-2-design.md` | spec | 2026-09-22 | 13 tareas: custodia de fotos sin EXIF, llamar a la central, ETA por OSRM, señal honesta, aviso que insiste, desenlace sin teclear, revocación desde el panel | ✅ **implementado en `fase4-completar`**, pendiente revisión final de rama y merge/push por César | `plans/2026-09-22-fase4-5-terreno-ronda-2.md` (olas A–D, `.superpowers/sdd/fase4-5-olas.md`). Las 13 tareas commiteadas y revisadas por tarea (spec ✅, calidad Approved, ver `.superpowers/sdd/fase4-5-*-review.md`): T1 custodia (`f71fa01`+`dc96c67`+`6ea9eff`), T2 central (`d348c2f`+`23c8ca6`), T3 ETA/OSRM (`47fcbe9`, API `5d9ed81` etc.), T4 señal (`75a2e72`, API en el lote C1), T5 versión/ayuda (`60fc3e2`), T6 «lo de hoy» (`6268ca3`, servidor `d348c2f`+`23c8ca6`), T7 aviso que insiste (`3747888`), T8 batería (`75a2e72`+`d01d526`), T9 tema/trío/ruta (`2ee2bc9`, `4f61a98`/`83ab767`, `6eb7ccb`), T10 galería (`8539300`+`e9f7a05`, app `4b9aed7`), T11 `Desenlace` (`33a4c44`+`d702af1`+`3943fee`), T12 cierre sin teclear (`319fbe4`+`bd1f016`), T13 revocar desde panel (`1d5f7fb`+`568f97c`). H5 (carrera «Fuera de servicio» con incidente encima) cerrada aparte (`61a7fcd`, `aef4892`, `304579c`). Pendientes aparcados (no bloqueantes): `docs/PENDIENTE.md`, «Cierre de la Fase 4.5». |
| `specs/2026-09-22-fase4-7-terreno-ronda-3-design.md` | spec | 2026-09-22 | 4.7a: cierre de turno sin señal (encolado/sellado), versión mínima del APK (HTTP 426), ver otras patrullas, geocerca de rondas, checklist de inicio de turno. 4.7b: esquema (procedimientos sin señal con `cliente_id`, relevo en calle) | ⬜ no empezado | `plans/2026-09-22-fase4-7-terreno-ronda-3.md` commiteado (`766d70c`, solo doc). Handoff: «Solo spec y plan». Depende de que la Fase 4.5 tenga un APK firmado repartido (P4); no arranca antes. |

**No tiene spec propio en `docs/superpowers/`:** `d2f2f4e` («La denuncia sólo se acepta dentro del
límite real de Graneros, y los mapas lo marcan en rojo») — límite comunal en la denuncia y en los
mapas, commiteado directo sin pasar por brainstorming/spec/plan. Verificar si corresponde documentar
retroactivamente.

**Ideas sin plan** (pánico reforzado en el APK, MDM self-hosted, inventario de funcionalidades del
APK): en el backlog, sección «APK del patrullero» — ver §6.

---

## 2. PWA / web del vecino (`/denuncia`, `/consultar`, `/`, antiabuso)

| Documento | Tipo | Fecha | Objetivo | Estado | Evidencia |
|---|---|---|---|---|---|
| `specs/2026-09-16-denuncia-en-react-design.md` | spec | 2026-09-16 | `/denuncia` de Blade+Alpine a Inertia+React con camino sin JavaScript de respaldo (mismo controlador y Form Request) | ✅ terminado | `plans/2026-09-17-denuncia-en-react.md` (89 tareas) — PR #30 mergeado a `develop` (`2b198fe Merge pull request #30 from muni-graneros/feat/denuncia-en-react`). `resources/js/publico/pages/Denuncia.tsx` existe en `develop`. |
| `specs/2026-09-22-fase4-3-direccion-design.md` | spec | 2026-09-22 | Callejero y teselas propias (sin terceros), mapa con pin, «cuándo ocurrió», catálogo con desvío a 149/1455, CSP pública sin orígenes externos, geocodificador con puerta | ✅ **implementado en `fase4-completar`** (T11 deliberadamente NO hecha), pendiente revisión final y merge/push por César | `plans/2026-09-22-fase4-3-direccion.md`. T1 (teselas), T2 (`calles`), T3 (`GET /denuncia/calles`), T4 (CSP, `19fc9c6`), T5 (mapa con pin, `9bb3f10`), T7 («cuándo ocurrió», `cc58d07`/`5706aaf`), T8 (catálogo, `723889a`) commiteados. **T6** (paridad del camino sin JS): dada por cumplida dentro de T7/T8-vistas (`bfe939e`+`d75772f`), no como tarea aparte — ruling del ledger. **T9** (`/ubicacion/{token}`): commiteada y revisada (`4b2acf9`, ronda 1 `335425e`, Spec ✅ Approved, menores aparcados). **T10** (puerta del geocodificador, H-12): commiteada y revisada (`57748d1`, Spec ✅ Approved) — documentada arriba, `docs/PENDIENTE.md` §«La puerta del geocodificador». **T11** (mapa del panel con teselas propias): **NO se hace, a propósito** — ruling del ledger: contradice la decisión de César de 2026-09-23 (el mapa de Filament sigue en OSM público; alejar el zoom con teselas propias muestra el mundo en blanco). |
| `plans/2026-09-22-fase4-4-y-4-6-complemento-al-vecino.md` | plan (spec incluido en el mismo doc) | 2026-09-22 | Varias patrullas por incidente, correo opcional al vecino, `/consultar` con motivo publicable y «agregar un dato», comprobante imprimible | ✅ terminado y verificado | Handoff: «Commiteado y verificado». Commits: `d6dcde7` (varias patrullas), `a4a048d` (correo), `02e5c85` (`/consultar`), `e829ac9` (comprobante). |
| `specs/2026-09-24-pwa-del-vecino-design.md` | spec | 2026-09-24 | PWA propia del vecino (`/vecino`, Inertia+React sin sesión de funcionario): vincular avisos por teléfono, «Mis avisos», Web Push, enlace mágico, responder al cierre y calificar, denunciar desde la PWA, todo detrás de `pwa-del-vecino` (nace apagado) | 🟢 implementada, apagada | `plans/2026-09-24-pwa-del-vecino-v1.md` (T1–T16 servidor + V1–V5 pantallas). **Servidor: T1–T13 y T15 commiteados** (T1 fundación/interruptor `ec933c1`, T2 superficie Inertia `c98bfdb`, T3 token de dispositivo, T4 `BuscadorDeAviso` `1144191`, T5 índice ciego del correo `be98eb2`, T6 worker/manifest/CSP `ac0b7e0`, T7 contrato Web Push `2babff8`, T8 respuestas del vecino y bandeja de Jefatura `703c2af`, T9 vincular/mis avisos `5146543`, T10 suscripción push `4f300bb`, T11 enlace mágico `71e8010`, T12 denuncia desde la PWA `d129532`/`6fa3835`, T13 respuesta al cierre `7f60f85`, T15 portada `1ed9e75`). **T14 (librerías de cliente) commiteada** (`5b1268c`) y **T16 (emisor real de Web Push) commiteada** (`2ef0c80`, `minishlink/web-push`, aes128gcm, VAPID, lista blanca vuelta a mirar al enviar); las claves VAPID siguen siendo de despliegue (D-1). **Pantallas implementadas** en `resources/js/vecino/pages/` (Inicio, MisAvisos, Aviso, Vincular, PedirEnlace, AbrirEnlace, Ajustes, ConfirmarCierre, Denuncia), con sus tests. Queda APAGADA (`pwa-del-vecino`) y con las decisiones abiertas de `docs/PENDIENTE.md`, «PWA del vecino». (Estado corregido en la revisión final de la Fase 4, 2026-09-26.) |

Antiabuso (señuelo + tiempo mínimo firmado, sin CAPTCHA de terceros) y la frontera de props
públicas sin identidad quedaron documentados como decisiones ya cerradas en el `CLAUDE.md` del repo
(seccion «La denuncia ciudadana en React»), no en un spec aparte.

**Ideas sin plan** (PWA completa del vecino con seguimiento y botón de pánico ciudadano, login
único): ambas requieren decisión de César antes de brainstorming — backlog §6.

---

## 3. Consola de operador (`/consola`, sala, mapa vivo, Inertia + React)

| Documento | Tipo | Fecha | Objetivo | Estado | Evidencia |
|---|---|---|---|---|---|
| `specs/2026-09-15-nivelar-con-scaffold-fase1-design.md` | spec | 2026-09-15 | Consola Inertia+React **vacía** en `/consola` como parte de nivelar el repo con el scaffold | ✅ terminado | `plans/2026-09-15-nivelar-con-scaffold-fase1.md` — PR #29 mergeado a `develop` (`67dae55`). Commit `6e6c509` «Consola vacía en /consola». |
| `specs/2026-09-22-consola-tiempo-real-design.md` | spec | 2026-09-22 | Sala de operaciones a pantalla completa (entrega 1 de 5): cola de avisos, tablero de incidentes, mapa vivo, con estado en cliente + Reverb | ✅ entrega 1 terminada | `plans/2026-09-22-consola-tiempo-real-entrega-1.md` (S1–S8, C1–C11, I1–I3). Commits S/C: `bdfed10`…`9718e7f`. I2 (E2E + accesibilidad): bug de foco del modal de descartar arreglado (`3b8284d`, `387563f`, `563bc7f`) y E2E de sala commiteadas (`d72447d`). I3 (docs): `2c0f888`. I1 (batería + capturas + LCP/INP): `4707645`, `fe5fe4b` «Cierre entrega 1 consola: CHANGELOG y PENDIENTE con LCP/INP reales». El pendiente que el handoff marcaba abierto (`IncidenteCreado::dispatch` sin protección en `DenunciaCiudadanaController`) está resuelto: `9718e7f` «Denuncia ciudadana: IncidenteCreado envuelto en AvisoEnVivo como el pánico». **Entregas 2 a 5:** solo esbozadas en el spec §3, sin plan propio — no implementar sin plan escrito (regla explícita del spec). |
| `specs/2026-09-23-mapa-de-la-sala-paridad-con-filament-design.md` | spec | 2026-09-23 | Igualar el mapa de la sala al de Filament: recorrido con reproducción, calor, cobertura, eventos en vivo, seguir móvil, más el rastro en vivo que Filament no tiene | ✅ terminado | Sin plan separado (spec corto, ejecutado directo). 15 commits del mismo día: `24e6cd5` (extrae `DatosDelMapa`), `b13ad21`/`ee612a8`/`ebe596e` (capas), `0d8a70c` (búsqueda/filtros/orden), `7303115`/`ef901fe`/`3fbe3d2` (íconos), `726680e` (alertas SLA con sonido), más 6 commits de arreglos de mapa (golfo de Guinea de la sala, teselas gzip, nombres `name:latin`, `requestAnimationFrame` en pestaña oculta, rombo rotado, encuadre inicial). |
| `specs/2026-09-23-sala-permisos-cola-llegada-design.md` | spec | 2026-09-23 | Permisos con Filament/Shield, filtro de fechas por calendario, cola por patrulla con despacho automático, ETA por OSRM, llegada visible al vecino en `/consultar` + correo | ✅ **implementado en `fase4-completar`**, pendiente revisión final de rama y merge/push por César | Plan propio escrito y ejecutado después de este índice: `plans/2026-09-23-sala-mejoras.md` (Tasks 1–6, `.superpowers/sdd/2026-09-23-sala-mejoras/progress.md`). Permisos: `98e71a5`. Task 1 filtro de fechas: `1c3dfa6`. Task 2 pánico reforzado: `ef7e249`+`552b759`. Task 3 ficha del incidente en modal: `9d920af`+`c6ae25a`+`fd16c3f`+`fdd068d`. Task 4 ETA por OSRM: núcleo `a107450`, endpoint+UI `1e0843e`. Task 5 cola por patrulla: `a4d9555`+`03eb044`+`d2fbc51`/`f5efbb4`+`d2ac9ce`+`4882bcb`+(`37ac62b` `a198e42` `d935b9f`); reforzada al cierre por `150e7fb` (fila de cola que no salía al asignar/cancelar por otra vía). Task 6 el vecino ve la llegada + correo: `0c79a72`+`199141b` (correo), `cdb2504` (`/consultar`). Todas con spec ✅ y calidad Approved por tarea. Revisión final de esta rama de la sala: primera pasada NO LISTO (B1 Reverb→500 tras commit, B2 fila de cola sin borrar, B3 sin a11y en navegador); arreglos B1/B2 en `5032657`+`150e7fb`; a11y de B3 sin confirmar en este índice. |
| `specs/2026-09-26-sala-contingencia-y-alertas-design.md` | spec | 2026-09-26 | Modo contingencia de la sala si Reverb cae (sondeo de `GET /consola/sala/estado` con backoff y jitter, dicho en palabras, hora de la última actualización, vuelta sola al tiempo real) y métricas de alertas sin «Enterado» para Jefatura (endpoint `enterado` → `activity_log`, widget con `HasWidgetShield`, sin migración) | ⬜ propuesto | Sin plan todavía. Ocho decisiones abiertas para César (D-1…D-8) en el §10 del spec. Origen: backlog 2026-09-23, «Transversal e infraestructura». |
| `specs/2026-09-26-sala-legibilidad-design.md` | spec | 2026-09-26 | Backlog 20, 21, 22 y 22b: el incidente vencido late (acotado, WCAG 2.2.2) y lleva insignia ■ en el mapa, leyenda plegable de íconos derivada de las tablas de los marcadores, enlace «Panel» en la barra de la sala, indicador «hay audio» en la tarjeta con enlace a la ficha de Filament | ⬜ propuesto | Sólo spec, sin plan ni código (rama `claude/spec-sala-legibilidad`). Decisiones abiertas D-1…D-9 en su §5 (D-8: jefatura no llega a la cronología de audio; D-9: `audio.recibido` llega a todo `central`). |

**Retiro de Filament operativo (Fase 4.8)** — ver §4 (toca al panel, no a la consola).

**Ideas sin plan:** varios operadores con «tomar» incidente, reparto por sector, pánico reforzado —
backlog §6.

---

## 4. Panel Filament (admin, Shield, reportes, recursos)

| Documento | Tipo | Fecha | Objetivo | Estado | Evidencia |
|---|---|---|---|---|---|
| `specs/2026-07-29-seguridad-graneros-design.md` | spec | 2026-07-29 | Sistema base: incidentes georreferenciados, sugerencia de patrulla por ruta OSRM, asignación y estados, administrable desde Filament | ✅ terminado | `plans/2026-07-29-seguridad-graneros-fase-1.md` (114 tareas, sin marcar en el archivo — el checklist vive en el histórico de commits, no en el `.md`). `app/Services/Despacho/Despachador.php` existe en `develop`: es el núcleo de todas las fases posteriores. |
| `specs/2026-07-30-operacion-turnos-design.md` | spec | 2026-07-30 | Turnos con dotación/horario, bitácora de 9 vehículos, inventario verificado, patrullaje mixto con Carabineros | ✅ terminado | `plans/2026-07-30-operacion-turnos.md` (105 tareas). `app/Models/Turno.php` existe en `develop`. |
| `plans/2026-08-23-despliegue-vps-tunel.md` | plan (sin spec propio) | 2026-08-23 | Sacar el sistema a producción en el VPS municipal, solo accesible por VPN + túnel SSH | ✅ terminado | Sistema corre en el VPS según `docs/PENDIENTE.md` (estado 2026-08-30: «el sistema ya corre en el VPS municipal, en su propia isla»). No indexado en detalle: es infraestructura — ver §5. |
| `specs/2026-08-24-paridad-panel-seguridad-design.md` | spec | 2026-08-24 | Igualar el panel con `web-graneros`: CSP con nonce, `->spa()`, acabado del tablero, rendimiento | ✅ terminado | `plans/2026-08-24-paridad-panel-seguridad.md` (54 tareas). Verificado en código: `app/Providers/Filament/AdminPanelProvider.php:57` tiene `->spa()` activo. |
| `specs/2026-08-27-avisos-multicanal-design.md` | spec | 2026-08-27 | 4 hechos urgentes (pánico, denuncia nueva, incidente asignado, incidente sin atender) avisados por pantalla + push + correo de escalamiento | ✅ terminado | `plans/2026-08-27-avisos-multicanal.md` (62 tareas). `app/Notifications/` existe en `develop`; `PoliticaDeAvisos` es la pieza que reutiliza la Fase 4.1. |
| `specs/2026-09-06-observabilidad-design.md` | spec | 2026-09-06 | Horizon real (reemplaza `queue:work` suelto), salud del planificador, vigilancia del worker | ✅ terminado | `plans/2026-09-06-observabilidad.md` (8 tareas, formato narrativo sin checkboxes). Commits: `544964b` (spec), `d6b0b36` (Horizon reemplaza `queue:work`), `5823e3f` (`/horizon` exige admin), `8b8ef79` (nonce del tablero Horizon), `c7fa8aa` (candados). `config/horizon.php` existe en `develop`. |
| `specs/2026-09-10-csp-con-spatie-design.md` | spec | 2026-09-10 | Migrar `SecurityHeaders` artesanal a `spatie/laravel-csp` con presets tipados | ✅ terminado | `plans/2026-09-10-csp-con-spatie.md`. `app/Support/Csp/PoliticaBase.php` existe en `develop` y es la base que Fase 4.3 (T4) extiende para la CSP pública. |
| `specs/2026-09-22-fase4-8-retiro-filament-operativo-design.md` | spec | 2026-09-22 | Una sola superficie por rol: retirar Despacho/Mapa/Resumen operativo de Filament un mes después de que la consola esté en producción | 🟡 parcial (por diseño) | `plans/2026-09-22-fase4-8-retiro-filament-operativo.md`. T1 (combustible legible) commiteado: `65f372a`. T3 (menú por rol) y T4 (borrado definitivo) **deliberadamente sin empezar**: el propio plan prohíbe arrancarlas antes de que la Fase 4.6 lleve un mes en producción con la fecha escrita en `CHANGELOG.md`. No es deuda, es una puerta temporal. |
| `specs/2026-09-22-vision-y-eventos-de-camaras-design.md` | spec | 2026-09-22 | Patente por foto, difuminado de caras, eventos de cámaras del NVR — tres interruptores Pennant, nacen apagados, doble modalidad (nativa/remota) | 🟡 parcial (código listo, decisiones y verificación pendientes) | `plans/2026-09-22-vision-y-eventos-de-camaras.md`. Handoff: «T2–T14 commiteados en el CAD; T1 espera fotos reales de César». `app/Services/Vision/Vision.php` y carpeta `vision/` (microservicio) existen en `fase4-completar`, **no en `develop`** todavía. T1 (spike de exactitud del OCR sobre 30 fotos reales) bloqueado por falta de fotos/consentimiento — no inventar. Falta también: verificación en navegador de miniaturas/«Ver original», build de la imagen `vision`. |

---

## 5. Transversal / infraestructura (despliegue, visión 4.9, microservicios, CSP, teselas, OSRM, MDM)

| Documento | Tipo | Fecha | Objetivo | Estado | Evidencia |
|---|---|---|---|---|---|
| `docs/DESPLIEGUE.md` | runbook | vigente (última edición 2026-09-22) | Cómo levantar, desplegar y operar el sistema completo: superficies, comandos, secretos, interruptores | referencia — no se resume acá | Ver el documento directamente antes de cualquier despliegue. |
| `docs/DESPLIEGUE-POST-MAIN.md` | runbook | reconciliado 2026-09-21 | Secuencia exacta post-merge a `main` para las Fases 2 y 3 (denuncia + terreno React) | referencia — cubre solo Fases 2 y 3; no incluye Fase 4 | Antes de cualquier merge a `main`, revisar si sigue vigente contra el estado real de `fase4-completar`. |
| `docs/POSTMORTEM-DESPLIEGUE.md` | runbook/postmortem | histórico | 5 bugs destapados por el endurecimiento root→`www-data` en otro sistema (discapacidad), aplicable a todo el ecosistema | referencia | Leer antes de tocar el arranque de producción de cualquier sistema del scaffold. |
| `docs/PR-FASE3-BORRADOR.md` | borrador de PR | 2026-09-21 | Cuerpo sugerido para el PR de `fase3-t1-revocar` contra `develop` | ✅ usado (Fase 3 ya está en `develop`) | La rama `fase3-t1-revocar` está mergeada; el borrador cumplió su función. |
| `docs/PENDIENTE.md` | tracker | estado al 2026-08-30 | Lo que falta para que la Muni use el sistema de verdad, por sección | 🟡 desactualizado | Escrito antes de toda la Fase 4 (4.1 a 4.9) y de la consola en tiempo real: no refleja el estado de hoy. Revisar/reescribir junto con el cierre de `fase4-completar` (lo pide el handoff §4.3). |
| `handoff/2026-09-23-pendientes.md` | handoff | 2026-09-23 10:28 | Traspaso completo para continuar `fase4-completar` sin contexto previo: entorno, comandos, reglas, tareas pendientes por fase | 🟡 desactualizado en el «qué falta» (ver nota de la intro), vigente en el «cómo trabajar» | Confirmado contra `git log`: los ítems de paridad del mapa (spec `2026-09-23-mapa-de-la-sala…`) y de permisos (parte de `2026-09-23-sala-permisos-cola-llegada…`) que el handoff no menciona ya están commiteados. |
| `backlog/2026-09-23-sala-y-ecosistema-ideas.md` | backlog | 2026-09-23 18:05 | Todo lo pedido/propuesto en la sesión del 23: hecho, en curso, a decidir y propuestas, con su propia leyenda de estado | ver el documento — no duplicado acá | Sección «Transversal e infraestructura» incluye MDM self-hosted (Headwind MDM vs. F-Droid propio), decisión de VPS y corporativo/BYOD. |

Microservicios (`transcriptor`, `vision`): ambos siguen el mismo estándar (`docs/superpowers/analisis/2026-09-21-estandar-microservicio-transcriptor.md`, no leído en detalle para este índice por no ser spec/plan/handoff/backlog, pero referenciado desde varios specs como fuente de los 12 requisitos que ambos heredan).

---

## Pendiente por aplicación

Resumen ejecutivo de lo abierto, con el documento que lo define. El detalle ítem por ítem de ideas
sin plan vive en `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` — no se repite acá.

**Nota 2026-09-24 (agente D2, cierre de la Fase 4.5):** desde este párrafo hacia abajo el resto de
la sección quedó desactualizado por el avance del 23 y el 24: la Fase 4.5 completa, la Fase 4.3
(salvo T11, descartada a propósito) y el plan de la sala (`2026-09-23-sala-mejoras.md`, Tasks 1–6)
ya están commiteados en `fase4-completar` — ver las filas actualizadas arriba (§1, §2, §3) y
`docs/PENDIENTE.md`, «Cierre de la Fase 4.5» para lo que queda aparcado. No se reescribió el resto
de esta sección entero: sigue sirviendo para Fase 4.7, Fase 4.9 y lo transversal.

**APK del patrullero**
- ~~Fase 4.5 (T1–T13)~~: **hecha**, ver §1 arriba y `docs/PENDIENTE.md`.
- Fase 4.7 completa (cierre de turno sin señal, versión mínima HTTP 426, otras patrullas, geocerca
  de rondas, checklist) — solo spec y plan, no empezada. Depende de que el APK firmado esté
  repartido (puerta de despliegue, `docs/PENDIENTE.md` Fase 3).
- Límite comunal (`d2f2f4e`) sin spec propio — decidir si se documenta retroactivamente.
- Backlog (decisión de César pendiente): pánico reforzado en el APK, inventario de qué le falta al
  APK, MDM self-hosted.

**PWA / web del vecino**
- ~~Fase 4.3 (T6, T9, T10)~~: **hecha**; **T11 descartada a propósito** (contradice la decisión de
  César sobre el mapa de Filament) — ver §2 arriba.
- **PWA propia del vecino** (`/vecino`, spec `2026-09-24-pwa-del-vecino-design.md`): servidor, T14,
  T16 (emisor Web Push real, `2ef0c80`) y pantallas commiteados; APAGADA, con las claves VAPID (D-1) y
  las decisiones de `docs/PENDIENTE.md` pendientes — ver §2 arriba.
- Backlog (decisión de César pendiente): botón de pánico ciudadano — requiere brainstorming + spec
  antes de cualquier código (el seguimiento con Web Push ya no es una idea suelta: es la PWA de
  arriba).

**Consola de operador**
- ~~Spec `2026-09-23-sala-permisos-cola-llegada`~~: **hecha** (plan `2026-09-23-sala-mejoras.md`,
  Tasks 1–6) — ver §3 arriba.
- Entregas 2 a 5 de la consola (spec `2026-09-22-consola-tiempo-real-design.md` §3): solo esbozadas,
  el propio spec prohíbe implementarlas sin plan escrito.
- Seguimiento chico sin cerrar: el color/ícono del mapa EN VIVO de la sala sigue leyendo
  `estado_despacho` crudo para una patrulla «con incidente en curso» (H5, ver `docs/PENDIENTE.md`).

**Panel Filament**
- Fase 4.9: T1 (spike de OCR con fotos reales) bloqueado esperando material de César; falta build de
  la imagen `vision` y verificación en navegador de miniaturas/«Ver original»; nada de esto está aún
  en `develop` (vive en `fase4-completar`).
- Fase 4.8 T3/T4: deliberadamente congeladas hasta un mes después de que la consola esté en
  producción — no es una tarea abierta, es una puerta con fecha.

**Transversal**
- `docs/PENDIENTE.md` se reescribió con el cierre de la Fase 4.5 (2026-09-24): sección nueva
  «Cierre de la Fase 4.5 (terreno, ronda 2) y de `fase4-completar`» con todo lo aparcado, dueño y
  porqué. El resto del documento (secciones 1–7 y las fases anteriores) sigue sin una pasada
  completa desde el 2026-08-30.
- El propio traspaso `handoff/2026-09-23-pendientes.md` sigue sin una pasada de actualización.
- Ninguna fase de Fase 4 está mergeada a `develop` ni pusheada: la Fase 4.5, la Fase 4.3 y el plan
  de la sala quedaron **implementados en `fase4-completar`**, pendientes de revisión final de rama
  y de la decisión de César para merge/push (regla del repo: nunca por iniciativa propia).
