# Fase 4.5 — Terreno, ronda 2 · Documento de diseño

Fecha: **2026-09-22** · Repo `seguridad-graneros` · Rama `fase4-completar`.

**Fuente del alcance:** `docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md`,
sección (D) **Fase 4.5**: F4-32 a F4-42, F4-62, F4-72, la mitad de terreno de F4-43 y el texto de
F4-57, más las mediciones M2 y M3.

**Plan de ejecución:** `docs/superpowers/plans/2026-09-22-fase4-5-terreno-ronda-2.md`.

---

## 1. Objetivo

Cerrar las brechas del APK que se notan en el primer turno y que no piden una decisión de
nadie fuera de este spec. Todas caben en **una sola release firmada** del APK, y la mitad son
cambios de servidor que se despliegan antes y no rompen al APK anterior (la API **se agranda, no
cambia**: sigue vigente el congelamiento de contrato de la Fase 3).

Lo que se mide (del análisis): cada foto nueva tiene `sha256`, `capturado_en` y **cero EXIF**
sobre el binario guardado; el botón de llamar marca el número que viene del servidor; el pie
muestra el `versionName` de la etiqueta; la tarjeta del incidente muestra distancia y minutos y el
panel muestra el ETA; un aviso no aceptado vuelve a sonar a los 60 s y a los 3 min y deja de sonar
al aceptar; el panel distingue al día / retrasada / sin señal con la antigüedad exacta; «Fuera de
servicio» ya no se pinta sobre un móvil que está atendiendo; un cierre se registra entero **sin
teclear**, eligiendo desenlace y respuesta rápida.

---

## 2. Alcance, ítem por ítem, con la decisión tomada

### F4-32 — Cadena de custodia de la foto (servidor)

- `FotoDeTerreno::escribir()` **re-codifica** la imagen con GD (`imagecreatefromstring` →
  `imagejpeg` calidad 88 / `imagepng` / `imagewebp`): es lo que elimina el EXIF (GPS, modelo del
  teléfono, hora) sin una dependencia nueva. Devuelve ruta **y** `sha256` del binario guardado.
- Columnas nuevas: `procedimiento_fotos.sha256` (char 64) y `.capturado_en` (timestamp,
  nullable, sello del teléfono con el mismo patrón `marcaDeCaptura()` del GPS);
  `incidentes.foto_cierre_sha256`. El test lee el binario guardado y comprueba con
  `exif_read_data()` que no quedó nada.
- E-J4 (retención): **fotos de incidentes y de procedimientos pasan a 180 días** (Ley 21.802,
  mismo plazo que el audio); los odómetros siguen en 365 (son administración, no evidencia).
  Queda escrito en `docs/privacidad/decisiones-del-municipio.md` para Jurídica.

### F4-33 — «Llamar a la central»

- El número vive en **configuración del servidor**: `config('despacho.telefono_central')`
  (`DESPACHO_TELEFONO_CENTRAL`) y viaja en `GET /turno` como `central: { telefono }` (también
  sin turno: es lo primero que necesita quien no logra abrir uno). E-O5 (si la radio sigue
  siendo el canal formal) no cambia esto: el botón existe igual, y F4-44 (mensajería) queda en 4.6.
- En la app: botón «Llamar a la central» en la cabecera de `PantallaDeTurno` y en
  `PantallaSinTurno`, `window.open('tel:…', '_system')`, la misma técnica que `comoLlegar()`. Sin
  número configurado, el botón no se dibuja.

### F4-34 — Versión, primera ejecución y ayuda

- `versionName` entra al bundle en el build (`define` de Vite desde `VERSION_TERRENO`, que el
  workflow toma de la etiqueta); pie «v1.4.0 · servidor seguridad.municipalidadgraneros.cl».
- Primera ejecución: tres tarjetas (pánico, ronda → procedimiento, sin señal) que se cierran una
  vez y quedan en `localStorage` **hasta `salir()`** (se borran ahí, como todo).
- Hoja «Ayuda» desde la cabecera con las mismas tres tarjetas y el número de la central.

### F4-35 — Distancia y minutos hasta el incidente (M2)

- `GET /api/patrullero/incidentes/{incidente}/ruta` llama a OSRM `route/v1/car` con la última
  posición del móvil y devuelve `{ distancia_m, duracion_s, geometria }`; **503 con mensaje** si
  OSRM no responde, y la app **oculta** el dato. `comoLlegar()` se conserva para el giro a giro.
- **M2 se mide dentro de la primera tarea**: `curl` a `route/v1` en el contenedor `osrm` del
  entorno de desarrollo; en producción lo cobra `SaludDelSistema` con un check nuevo
  (`OsrmCheck`) que solo aplica si `despacho.osrm_url` está configurado.
- La ruta viaja al panel: `Incidente` guarda `eta_s` y `eta_en` al asignar (lo calcula el servidor
  con el mismo cliente) y la ficha muestra «Llega en ~7 min».

### F4-36 — Estado derivado de la señal

- `Turno::estadoDeSenal()`: `al_dia` (< 2 min), `retrasada` (2–15 min), `sin_senal` (> 15 min o
  nunca), con la antigüedad exacta. La tabla de móviles y el mapa lo muestran con texto e icono
  (no solo opacidad); `OsrmProximidad::masCercanas()` excluye `sin_senal`. Y **H5**: un móvil con
  incidente en curso nunca se etiqueta «Fuera de servicio».

### F4-37 — Escalada del aviso en el teléfono

- `avisarIncidente()` programa tres notificaciones locales (0 s, 60 s, 180 s) con ids derivados
  del incidente; `cancelarAvisosDe(incidenteId)` al aceptar o al perder el incidente.
  `LocalNotifications.schedule({ at })` ya lo permite.

### F4-38 — «Lo de hoy», sólo lectura

- `GET /turno` suma `resumen: { incidentes: [...], procedimientos: [...], rondas: [...] }` con
  folio, tipo, hora de cierre. Sección plegada en `PantallaDeTurno`. **No se guarda en el
  teléfono**: viene en cada carga.

### F4-39 — Batería (S) y M3

- `POST /ubicacion` acepta `bateria` (0–100, opcional) y `PosicionVehiculo` la guarda; el panel
  la pinta junto a la señal y avisa bajo 20 %. La app la lee con `@capacitor/device`
  **si ya está instalado** (`grep "@capacitor/device" package.json`); si no, se lee con
  `navigator.getBattery()` del WebView (existe en Android) sin dependencia nueva.
- **M3 (consumo en 8 h) no se planifica**: es una jornada con teléfono real y va al runbook.

### F4-40 — Tema (auto / claro / oscuro)

- Conmutador de tres estados en la cabecera; se guarda en `Preferences` y **se borra en
  `salir()`** (campo nuevo en el store → también en `estadoDeUnTurnoUsado()` o el candado 21.719
  no lo cobra).

### F4-41 — El trío de estado se anuncia

- `TrioDeEstado` pasa a una única región `role="status" aria-live="polite"` con un texto compuesto
  («Sin señal · GPS al día · 3 sin enviar») que cambia solo cuando cambia; el diálogo de
  infracción lleva `aria-modal="true"` y `aria-labelledby`.

### F4-42 — Galería del procedimiento

- Miniaturas de las fotos ya subidas (`GET` firmado que ya existe para el panel no sirve: la app
  usa Bearer → `GET /api/patrullero/procedimientos/{p}/fotos/{foto}` con `exigirQueSeaDeLaPatrulla`),
  descripción opcional por foto (`descripcion` 140, nueva columna), quitar **antes** de enviar
  (solo en el cliente). Varias fotos al resolver: **no** en esta fase (E-P3 pendiente): se deja
  una, como hoy, y la galería solo aplica al procedimiento.

### F4-43 (terreno) + F4-72 — Desenlace tipificado y respuestas rápidas

- Enum `Desenlace`: `resuelto`, `no_constatado`, `falso_aviso`, `derivado`, `sin_ubicar`
  (E-O4: el catálogo lo propone este spec como BORRADOR y la Dirección lo corrige en el enum, con
  su test). `POST /resolver` acepta `desenlace` (obligatorio **solo si la app lo manda**: el APK
  anterior no lo manda y sigue funcionando) y `Incidente.desenlace`.
- En la app: cinco botones grandes (44 px) y, por desenlace, tres respuestas rápidas que llenan la
  nota con un toque («Sin moradores; se deja tarjeta», …). «Dictar» ya existe (audio); si el
  interruptor de audio está apagado, «Dictar» abre el teclado con voz del sistema
  (`inputMode` + foco) y lo dice en pantalla.

### F4-57 (texto) — El cierre de turno sin señal

- Cambiar el texto: «Sin señal no se puede cerrar el turno. Guarda la foto del odómetro; cuando
  vuelva la señal, cierra desde aquí. Si no vuelve, avisa a la central por radio o teléfono.» El
  encolado del cierre es 4.7 (F4-57 encolar).

### F4-62 — Revocar desde el panel

- Acción «Revocar acceso de terreno» en `UserResource` (solo administrador y supervisor, permiso
  propio `revocar_acceso_terreno`), con motivo obligatorio y **dos casillas**: revocar tokens
  (llama al comando `terreno:revocar-tokens --patrullero=… --motivo=… --por=<usuario del panel>`)
  y quitar el rol `patrullero` (que sí corta el token vivo). Traza en `activity('terreno')`. De
  paso, `ejecutado_por` toma el usuario del panel cuando se corre desde ahí (H8).

---

## 3. Contratos que se agrandan (nunca cambian)

| Endpoint | Cambio |
|---|---|
| `GET /turno` | `+ central: {telefono: string|null}` (con y sin turno), `+ resumen` (con turno), `+ patrulla.senal: {estado, hace_s}` |
| `POST /ubicacion` | `+ bateria` (int 0–100, opcional) |
| `POST /incidentes/{i}/resolver` | `+ desenlace` (enum, opcional), `+ capturado_en` de la foto (opcional) |
| `POST /procedimientos/{p}/fotos` | `+ descripcion` (140, opcional), `+ capturado_en` (opcional) |
| `GET /incidentes/{i}/ruta` | nuevo |
| `GET /procedimientos/{p}/fotos/{foto}` | nuevo (miniatura, Bearer) |

`ContratoDeTiposDeTerrenoTest` obliga a reflejar cada clave nueva en `tipos.ts`.

---

## 4. Seguridad y privacidad

- El EXIF se elimina **al escribir**, no al servir: nunca queda un binario con GPS del teléfono
  en el disco privado. Test sobre el archivo guardado.
- `sha256` se calcula sobre lo guardado (tras re-codificar); el teléfono manda el suyo del
  original solo como comprobación de transporte cuando lo mande (opcional): si no coincide,
  422, como el audio.
- La ruta a OSRM se calcula en el servidor con la URL de `config`; el cliente nunca decide host.
- La miniatura por Bearer pasa por `exigirQueSeaDeLaPatrulla()`: un patrullero no ve fotos de
  procedimientos de otro turno.
- Revocar desde el panel: permiso propio, motivo obligatorio, y la acción **no** puede quitarle el
  rol a un administrador.
- Batería: dato no personal, va con la posición y se purga con ella (`rastro_dias`).

---

## 5. Accesibilidad

- Botones nuevos ≥ 44 px; «Llamar» con `aria-label` que incluye el número.
- El trío en una sola región viva; el conmutador de tema es un `radiogroup`.
- Desenlace: `radiogroup` con texto e icono; respuestas rápidas como botones con el texto
  completo (no abreviaturas).
- Capturas claro/oscuro del turno con incidente y del cierre; contraste por píxel.

---

## 6. Fuera de alcance

- Varias fotos al resolver (E-P3), push con la app cerrada (F4-60, E-T1), mensajería (F4-44,
  4.6), encolar el cierre de turno (4.7), consumo de batería medido (M3, jornada real).

---

## 7. Decisiones tomadas por César

| id | Decisión | Por qué |
|---|---|---|
| **E-J4** | Fotos de incidentes y procedimientos a **180 días**; odómetros 365 | Mismo plazo que el audio (Ley 21.802); se escribe para Jurídica |
| **E-O5** | El número de la central va por configuración y el botón existe aunque la radio siga siendo el canal formal | No hay decisión que lo haga inútil |
| **E-O4** | Catálogo de desenlace propuesto como BORRADOR en el enum, con respuestas rápidas por desenlace | Sin catálogo no hay Tendencias; la Dirección corrige el enum |
| **M2** | Se mide en la primera tarea de ruta y queda como check de salud | Planificar sin medir es lo que el análisis prohíbe |
| **M3** | No se planifica: va al runbook de la jornada en teléfono real | Solo se mide con teléfono |
