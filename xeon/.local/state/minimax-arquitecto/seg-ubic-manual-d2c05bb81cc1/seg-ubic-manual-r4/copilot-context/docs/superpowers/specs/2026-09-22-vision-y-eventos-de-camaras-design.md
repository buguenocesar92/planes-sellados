# Fase 4.9 — Visión y eventos de cámaras: diseño

**Fecha:** 2026-09-22 · **Sistema:** seguridad-graneros (CAD municipal) · **Estado:** propuesta, sin
código · **Decisión de César (2026-09-22):** «haz todo pero déjalo configurable con switch en la
configuración y deja activos los que alcance no más con los recursos; quizás en el futuro miremos los
microservicios a un VPS dedicado y esa integración debe quedar lista igual que la nativa: dos opciones
siempre, y cuando los recursos actuales lo permitan». Y después: «déjalo como planes escritos y dale
prioridad a terminar las aplicaciones base». Este documento es ese plan escrito. **No se implementa
antes de cerrar el audio (Fase 4.x en curso) ni sin las decisiones de la sección 9.**

Documentos hermanos: el análisis de brechas
(`docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md`, que suma esta fase a su plan de
entregas), el marco legal del audio (`…/2026-09-21-marco-legal-grabacion-audio.md`, cuyo análisis de la
Ley 21.802 aplica igual al registro audiovisual) y el estándar de microservicios que fijó el
transcriptor (`…/2026-09-21-estandar-microservicio-transcriptor.md`, 12 requisitos que acá se heredan
sin excepción).

---

## 1. Qué se construye y qué no

Tres piezas, cada una con su interruptor Pennant, que nacen **apagadas**:

| Pieza | Interruptor | Qué hace en una frase | Dónde corre el cómputo |
|---|---|---|---|
| **A. Patente por foto** | `patente-por-foto` | Cuando el patrullero adjunta una foto a un procedimiento, un Job la manda al microservicio `vision`, que devuelve la patente leída y su confianza; la app y la ficha la muestran como **sugerencia** que alguien acepta o corrige | Microservicio `vision` (CPU, por foto, en cola) |
| **B. Caras ajenas difuminadas** | `difuminado-de-caras` | La misma foto pasa por un detector de caras; las caras se pixelan **en una copia** que es la que se sirve por defecto; el original queda con retención y acceso con motivo | Microservicio `vision` (CPU, por foto, en cola) |
| **C. Eventos del NVR al CAD** | `eventos-de-camaras` | El NVR Dahua detecta (intrusión, merodeo, aglomeración, vehículo…) con **su** analítica; un puente en la LAN municipal recibe el evento y la captura JPEG y los empuja al canal de cámaras que el CAD **ya tiene** (`POST /api/camaras/incidentes`); cae en el embudo «sin confirmar» de la Fase 4.1 | El NVR. El VPS solo recibe eventos |

**Lo que queda explícitamente fuera, y por qué (sección 2):** reconocimiento facial contra listas de
personas; analítica de video en el VPS; lectura de patentes sobre el video en el VPS; cruce de patentes
contra bases externas (Carabineros, Registro Civil) sin convenio; «reconocer lugares».

**La regla de las dos modalidades (sección 4):** cada microservicio corre **igual** como contenedor
en el compose del VPS municipal (modalidad *nativa*, red interna sin salida) o en un VPS dedicado
futuro (modalidad *remota*, HTTPS con token), y Laravel no sabe cuál es: lee una URL y un token de
`config/vision.php`. Cambiar de modalidad es cambiar dos variables de entorno y nada de código.

---

## 2. Marco legal y lo que se descarta a propósito

- **Reconocimiento facial contra listas de «delincuentes»: excluido.** La imagen facial con fines
  de identificación es dato biométrico, **categoría sensible** (Ley 21.719, art. 2 y 16); tratarla
  exige una base de licitud específica que el municipio no tiene. Peor: **no existe ninguna lista
  legal de «delincuentes» que un municipio pueda consultar**; armarla es crear un fichero policial
  paralelo, y la Ley 21.802 no le da a los inspectores municipales facultades de identificación
  policial. No es un problema de recursos, así que un VPS más grande no lo cambia. Ninguna tarea del
  plan toca embeddings faciales; el detector de caras de la pieza B **solo localiza rectángulos** para
  pixelarlos y descarta las coordenadas al terminar.
- **Difuminar caras ajenas es minimización (art. 3), no vigilancia.** La foto de un procedimiento la
  ve el operador, la jefatura y, con motivo, quien la descarga; los vecinos que pasaban por atrás no
  son parte del hecho. La copia difuminada es la que se muestra; el original se conserva con el plazo
  de retención de las fotos (30 días, `PurgarRastroVehiculos`) y se sirve solo con el permiso
  `ver_foto_original` y motivo registrado, calcando la cadena de custodia del audio (T9 del audio).
  **Pregunta a Jurídica** (sección 9): si la copia difuminada puede ser la única que llegue a un
  tercero (Fiscalía suele pedir el original).
- **La patente sola no es dato sensible**, pero su titular sí es identificable: el resultado del OCR
  se guarda junto a la foto con el mismo plazo de retención y **no se indexa** ni se busca por
  patente en la v1. El cruce con encargos por robo o con el Registro Civil requiere convenio: no se
  construye, y el spec lo deja como decisión.
- **Eventos del NVR.** Ley 21.802 ya regula el registro audiovisual municipal y su plazo (180 días,
  ver marco legal del audio, §2). La captura JPEG que viaja al CAD es **una** imagen del momento,
  no video; se guarda como evidencia del aviso con el mismo tratamiento que la foto de cierre de un
  incidente y se purga con el incidente. **Pregunta a Jurídica**: plazo de esas capturas si el aviso
  se descarta (propuesta: 7 días, porque un aviso descartado no es un hecho).
- **Analítica en el VPS: fuera.** Cada cámara analizada en el VPS cuesta 1 a 3 vCPU permanentes; el
  NVR lo hace en su chip sin costo marginal. Además el video crudo nunca sale de la central de
  cámaras, que es minimización por arquitectura.

---

## 3. Arquitectura

```
  Teléfono (APK)                      VPS municipal (AncondaWeb)                       LAN municipal
  ──────────────                      ────────────────────────────                     ────────────────
  adjuntarFoto ──POST──▶ ProcedimientoController ──▶ ProcedimientoFoto (disco privado)
                                         │ Feature::active('patente-por-foto')?
                                         │ Feature::active('difuminado-de-caras')?
                                         ▼
                                   Job ProcesarFotoDeTerreno (cola `vision`)
                                         │ bytes de la foto, nunca una ruta ni URL
                                         ▼
                              ┌──── config('vision.url') ────┐
                              │  nativa: http://vision:8000   │   remota: https://vision.<vps2>/…
                              ▼                               ▼
                        [vision]  FastAPI  POST /patente · POST /caras · GET /salud
                              │  devuelve {patente, confianza} · devuelve JPEG difuminado + n_caras
                              ▼
                        ProcedimientoFoto.patente_leida / ruta_difuminada
                              │ evento FotoProcesada (ids, sin contenido) por Reverb
                              ▼
                        App de terreno · Ficha del procedimiento (panel / consola)

  NVR Dahua ──eventManager.cgi?action=attach──▶ dahua-bridge (LAN, ya existe)
             ──snapshot.cgi?channel=N────────▶     │ evento + JPEG
                                                   │ POST /api/camaras/incidentes  (token de servidor, ya existe)
                                                   ▼
                                      CamaraController (+captura, +código de evento, +canal)
                                                   │ Incidente SinConfirmar, origen Camara
                                                   ▼
                                      Embudo 4.1: pestaña «Por confirmar», bandeja «Sin ubicar», avisos
```

### 3.1 Un microservicio, tres endpoints, no tres microservicios

`vision` es **un** contenedor con dos modelos pequeños cargados una vez (detector de patentes + OCR
de patentes, y detector de caras). Separarlos en dos servicios duplicaría Python, uvicorn y RAM base
(~150 MB cada uno) para ganar nada: comparten la misma cola, el mismo token y la misma política de
recursos. El puente de cámaras (C) **no es un microservicio del VPS**: es el `dahua-bridge` que ya
corre en la LAN con los relojes de control de acceso, con una configuración `cameras:` nueva.

### 3.2 Por qué extender `dahua-bridge` y no un puente nuevo

`dahua-bridge` ya resuelve exactamente lo difícil: hilo por equipo colgado de
`eventManager.cgi?action=attach` con Digest, reintento cuando el stream cae, checkpoint SQLite con
dedup y envío at-least-once contra un servidor idempotente, `network_mode: host` para ver la LAN,
usuario no root, healthcheck por latido. Un puente nuevo copiaría 600 líneas ya probadas (61 tests).
Lo que cambia para una cámara es (1) los códigos de evento que se piden, (2) que además del evento se
pide la captura, (3) el destino: `seguridad-graneros` y no `control-acceso-graneros`, con **otro
token** y **otra URL** (los dos sistemas no comparten credenciales: regla del ecosistema). Por eso la
extensión es un **segundo perfil de destino** en el mismo proceso, no un `if` en el sender: una
sección `cameras:` con su `api_base` y su `token`, y un `EventStream` hermano (`CameraStream`) que
reutiliza el hilo y el checkpoint. Se mantiene en el repo `dahua-bridge` (Muni) y se despliega con la
misma unidad.

### 3.3 Dónde se enganchan A y B en Laravel

`ProcedimientoController::adjuntarFoto()` (línea ~192) ya valida, autoriza por turno, guarda con
`FotoDeTerreno::guardar()` y crea `ProcedimientoFoto`. Tras el `create()` se despacha
`ProcesarFotoDeTerreno::dispatch($foto->id)->onQueue('vision')` **solo si alguno de los dos
interruptores está encendido**. El Job lee el archivo del disco privado, y por cada interruptor
encendido llama al endpoint correspondiente. Nada cambia en la respuesta al teléfono: la foto se
acepta igual con el servicio caído; el resultado llega después por el evento `FotoProcesada` y por
`GET /api/patrullero/procedimientos/{id}`.

El **cierre de incidente con foto** (`PatrulleroController::resolver()`, `foto_cierre_path`) y el
odómetro **no** pasan por visión en la v1: el odómetro no tiene caras ni patentes que importen, y la
foto de cierre es del sitio; si más adelante se quiere, es el mismo Job con otra carpeta.

### 3.4 Qué guarda cada pieza

- **A.** `procedimiento_fotos.patente_leida` (string 12, nullable), `patente_confianza`
  (decimal 4,3), `patente_leida_en`, `patente_aceptada_por_user_id` (nullable: quién aceptó o corrigió
  la sugerencia) y `patente_confirmada` (string 12, nullable). La lectura es una **sugerencia**: el
  sistema nunca escribe una patente en un parte ni en un relato solo.
- **B.** `procedimiento_fotos.ruta_difuminada` (nullable), `caras_difuminadas` (tinyint, nullable:
  `null` = no procesada; `0` = procesada sin caras), `procesada_en`. `FotoPrivadaController` sirve la
  difuminada cuando existe; el original exige `ver_foto_original` y queda en la bitácora con motivo,
  igual que `AudioPrivadoController::descargar()`.
- **C.** Tabla nueva `capturas_de_camara` (`incidente_id`, `camara` slug, `canal`, `codigo_evento`,
  `ruta` en disco privado carpeta `capturas`, `sha256`, `capturado_en` reloj del NVR, `recibido_en`,
  `purgado_en`). El `CamaraController` acepta ahora, opcionales, `codigo_evento`, `canal` y `captura`
  (data URI JPEG ≤ 2 MiB, validada por `FotoDeTerreno::decodificar()`), y la dedup pasa de «misma
  cámara en 10 min» a «misma cámara + mismo código en N min», con N por código en
  `config/despacho.php` (una aglomeración se repite cada 30 s; un vehículo detenido cada 5 min).

### 3.5 Tiempo real

Un evento `FotoProcesada` (`procedimiento_id`, `foto_id`, `tiene_patente: bool`, `caras: int`) por
el canal privado del turno, y el `IncidenteCreado` que ya existe para C. Lista cerrada de claves,
sin patente ni imagen por Reverb: mismo candado que `AudioDeTerrenoRecibido` (T8 del audio).

### 3.6 Salud

`VisionCheck` hermano de `TranscriptorCheck` (T11 del audio): `GET /salud` con token, y en la página
de salud del panel la línea «Visión: modelos cargados / no contesta / apagado por interruptor». Con el
interruptor apagado el check **no** marca error: un servicio apagado a propósito no es una falla.

---

## 4. Las dos modalidades: nativa y remota

| | Nativa (hoy) | Remota (VPS dedicado, futuro) |
|---|---|---|
| Dónde corre `vision` | Servicio `vision` en `docker-compose.yml` del sistema, red `seguridad-graneros_vision` con `internal: true`, sin `ports:` | Compose propio en el otro VPS (`deploy/vision/docker-compose.yml`), detrás de Caddy con TLS, publicado **solo** a la IP del VPS municipal (allowlist en Caddy + firewalld) |
| `VISION_URL` | `http://vision:8000` | `https://vision.<dominio-interno>` |
| `VISION_TOKEN` | compartido por `.env` de los dos contenedores | el mismo valor en los dos VPS, rotable |
| Contrato HTTP | idéntico | idéntico |
| Qué viaja | bytes de la foto por la red interna de Docker | bytes de la foto por TLS; **nunca una URL para que el servicio la baje** |
| Salida a internet del servicio | ninguna (`internal: true`) | ninguna (red del contenedor sin ruta de salida; los modelos van horneados) |
| Qué mide que es la correcta | `ExposicionPuertosDesarrolloTest` + `docker compose config` | `VisionCheck` + un test de que `VISION_URL` remota es `https://` |

La regla que hace posible el cambio sin código: **Laravel manda bytes y recibe JSON o bytes**; el
servicio no recibe rutas, URLs, ids ni nombres de modelo (requisito 5 del estándar). El Job es el
mismo, el cliente `App\Services\Vision\Vision` es el mismo y `config/vision.php` decide. Un candado:
`ModalidadDeVisionTest` falla si `VISION_URL` apunta a `http://` con un host que **no** es un nombre
de servicio de compose (usa `HostDeTiempoReal::alcanzableDesdeFuera()` invertido: si el host es
alcanzable desde fuera, tiene que ser `https://`).

**Lo mismo vale para el transcriptor**: `config/transcriptor.php` ya lee `TRANSCRIPTOR_URL`; este
spec le agrega el mismo candado de esquema para que el día que se mueva no viaje audio en claro.

---

## 5. Contrato del microservicio `vision`

FastAPI, Python 3.12, `uvicorn --workers 1`, modelos cargados en el `lifespan`. Token de servicio en
`Authorization: Bearer` (401 sin él; el servicio **no arranca** con `VISION_TOKEN` vacío). Sin
`docs_url`. Sin persistencia (la imagen vive en memoria durante la petición). Logs sin nombre de
archivo, sin patente y sin coordenadas de caras: se registra duración, tamaño, endpoint y resultado
(`patente: si/no`, `caras: n`).

| Endpoint | Entrada | Salida | Errores |
|---|---|---|---|
| `POST /patente` | `multipart/form-data` con `imagen` (JPEG/PNG/WebP ≤ 6 MiB, firma verificada por bytes mágicos) | `{"patente": "ABCD12" \| null, "confianza": 0.0–1.0 \| null, "modelo_detector": "…", "modelo_ocr": "…", "version": "…", "duracion_ms": n}` | 413 tamaño, 422 no es imagen, 429 cola llena, 401 |
| `POST /caras` | igual, más `intensidad` (`normal` \| `fuerte`, opcional) | JPEG difuminado (cuerpo binario) + cabeceras `X-Caras: n`, `X-Modelo: …`, `X-Version: …`, `X-Duracion-Ms: n` | igual |
| `GET /salud` | — | `{"estado": "ok" \| "cargando", "modelos": [...], "version": "…", "cola": n}` | 401 |

Reglas de dominio dentro del servicio:

- **Patente chilena**: el OCR devuelve texto crudo; el servicio lo normaliza a mayúsculas sin
  guiones y **solo devuelve `patente` si calza** con `^[A-Z]{4}[0-9]{2}$` (formato desde 2007),
  `^[A-Z]{2}[0-9]{4}$` (anterior) o `^[A-Z]{2}[0-9]{2}[0-9A-Z]{2}$` (motos y casos especiales;
  ver decisión D-5). Si no calza, `patente: null` y `confianza` del crudo: el patrullero corrige a mano.
  El regex vive en el servicio **y** en `App\Support\Patente` de Laravel (el mismo candado, dos
  lados, como el `event_hash` del bridge).
- **Caras**: el difuminado es pixelado por bloques (mosaico de 16 px sobre el rectángulo ampliado un
  20 %), no gaussiano: el gaussiano suave se revierte con deconvolución. La imagen de salida se
  re-codifica a JPEG calidad 85 y **sin EXIF** (el original ya entra sin EXIF porque `FotoDeTerreno`
  no lo conserva; se reafirma acá).
- Concurrencia: semáforo de **2** peticiones simultáneas; la tercera espera hasta 10 s y después 429.

### 5.1 Modelos propuestos (verificados el 2026-09-22)

| Uso | Modelo | Licencia | Peso | CPU por foto (estimado, 2 hilos) | Fuente |
|---|---|---|---|---|---|
| Detector de patente | `yolo-v9-t-384-license-plate-end2end` (paquete `open-image-models`, ONNX) | MIT (ankandrew, 2024) | ~8 MB | 80–150 ms | github.com/ankandrew/open-image-models |
| OCR de patente | `cct-s-v2-global-model` (paquete `fast-plate-ocr[onnx]`) | MIT (ankandrew, 2024) | ~2 MB | < 5 ms por recorte | github.com/ankandrew/fast-plate-ocr |
| Detector de caras | YuNet `face_detection_yunet_2023mar.onnx` (OpenCV Zoo, `cv2.FaceDetectorYN`) | MIT (OpenCV Zoo) | 232 KB | 30–80 ms a 640 px | github.com/opencv/opencv_zoo |

Los tres son ONNX sobre CPU (`onnxruntime` y `opencv-python-headless`, sin CUDA), se descargan en la
**etapa de construcción** de la imagen y corren con la red del contenedor sin salida. `fast-alpr` (del
mismo autor, junta detector y OCR) se descarta porque arrastra dependencias que no hacen falta y
oculta el paso de normalización chilena que queremos controlar. **Precisión a medir en T-spike**: el
OCR «global» no está afinado a Chile; el plan arranca con una prueba sobre 30 fotos reales de
procedimientos (con consentimiento de la Dirección) antes de escribir una línea de Laravel. Si la
exactitud por carácter baja de 90 %, la pieza A se queda en «detecta que hay patente y recorta» y
el texto lo teclea el patrullero.

---

## 6. Presupuesto de recursos y la regla de qué se enciende hoy

Medido hoy en el VPS: 12 vCPU, 15 GB RAM, **8 GB disponibles**, 1 GB de swap en uso (señal de que
la memoria ya se toca; el margen de CPU **no se midió**: el `docker` de root no ve las islas
rootless; ver sección 9).

| Servicio | RAM en reposo | RAM pico | CPU en reposo | CPU en ráfaga | Disco | Cuándo trabaja |
|---|---|---|---|---|---|---|
| `transcriptor` (audio, ya planificado) | 1,9 GB (modelos) | 4 GB techo | 0 | 4 hilos | 2,3 GB imagen | por dictado / tramo, en cola |
| `vision` (A + B) | 350 MB | 1 GB techo | 0 | 2 hilos, < 1 s por foto | 900 MB imagen | por foto, en cola |
| `dahua-bridge` con cámaras (C) | 40 MB | 256 MB techo | 0,05 | 0,2 | — (corre en la LAN, no en el VPS) | permanente |
| Recepción de C en Laravel | 0 extra | — | — | un request por evento | capturas JPEG ~200 KB × eventos | por evento |

**Regla de encendido** (configurable; esto es el valor inicial que propone el spec):

1. Con **8 GB disponibles** caben `transcriptor` (4 GB techo, 2 GB reservados) **y** `vision` (1 GB
   techo): quedan ~3 GB para el resto y se deja de tocar el swap solo si se sube `mem_reservation`
   del transcriptor con cuidado. **Se enciende C primero** (cuesta cero RAM en el VPS y es lo que más
   ve la central), **después A** (barata y útil de inmediato) y **B queda encendida solo cuando
   Jurídica conteste** (sección 9), porque cambia qué imagen ve la gente.
2. Si el margen real de CPU medido con `docker stats` por isla deja **menos de 4 vCPU libres en
   hora punta**, `vision` no se levanta en el VPS municipal: se pasa a la modalidad remota o se
   espera. El transcriptor tiene prioridad porque su feature ya está construida.
3. `vision` y `transcriptor` **comparten núcleos por turnos**, no a la vez: `cpus: 2` para `vision`,
   `cpus: 4` para `transcriptor`, y Horizon con **un** proceso en la cola `vision` y otro en
   `transcripcion`. Dos peticiones de visión a la vez ya saturan sus 2 hilos: el semáforo del
   servicio lo cobra.

---

## 7. Seguridad

- **Token por canal, nunca compartido entre sistemas.** `VISION_TOKEN` (Laravel ↔ vision),
  `CAMARAS_TOKEN` (bridge ↔ CAD, ya existe; se registra el intento fallido con IP en HMAC). El bridge
  de cámaras **no** reutiliza el `INGEST_TOKEN` de control de acceso: son dos sistemas.
- **Nada del cliente decide un host.** El teléfono manda bytes; el bridge manda bytes y un slug de
  cámara que se valida con regex; el Job manda bytes al host de `config`. El servicio no acepta
  `url`, `ruta` ni `modelo`.
- **Tamaños.** 6 MiB por foto (ya tope de `FotoDeTerreno`), 2 MiB por captura del NVR, 413 en el
  servicio por si un cliente futuro se salta la validación de Laravel.
- **Throttle** del canal de cámaras: 60/min por IP ya existe (`lectura-publica`); se agrega un
  limitador propio `camaras` de 120/min por token (una central con 40 cámaras en una noche movida
  produce ráfagas) y un tope de **una captura por cámara y código cada 20 s** en el bridge.
  > **Nota (2026-09-26, revisión final de la Fase 4):** el limitador `camaras` cuenta **por IP**, a
  > propósito: la llave se calcula antes de validar el token, y contar por el token recibido le
  > daría un contador nuevo a cada intento de adivinarlo. El bridge sale de una sola IP, así que los
  > 120/min cubren lo mismo. Anotado en `docs/PENDIENTE.md`.
- **El original de una foto con caras** se sirve solo con `ver_foto_original` + motivo (bitácora
  `fotos`, misma forma que `audios`).
- **Bridge:** las cámaras/NVR entran en la lista `networks:` ya existente (el bridge descarta hosts
  fuera de las redes declaradas) y se piden **solo** los códigos configurados: pedir `[All]` al NVR
  llena el checkpoint con `VideoMotion` de cada hoja que se mueve.
- **Imagen del servicio sin root, sin shell extra, con `no-new-privileges`**; `HEALTHCHECK` con
  token desde el entorno.
- **Sin datos personales en logs** en los tres lados (requisito 9 del estándar).

---

## 8. Accesibilidad y UI (lo mínimo, porque la fase es de servidor)

- **App de terreno:** la sugerencia de patente aparece como campo editable con etiqueta «Patente
  leída de la foto (revísala)», con el valor **y** un texto «confianza baja» cuando < 0,8 (nunca solo
  color); botón «Usar» y «Corregir». Sin la feature, el campo no existe.
- **Panel/consola:** en la ficha del procedimiento, la foto difuminada lleva un texto «Caras
  difuminadas: 2 · ver original (queda registrado)»; el enlace al original abre el modal de motivo
  que ya usa la descarga de audio. Los avisos de cámara en la pestaña «Por confirmar» muestran la
  captura como miniatura con `alt` = «Captura de {cámara}, {evento}, {hora}» y tamaño fijo para no
  mover el layout (CLS).
- Contraste y foco: los de la skill `blade-livewire-design` / `inertia-react-design`; nada nuevo.

---

## 9. Decisiones que quedan para César (y quién más)

| id | Decisión | Desbloquea | Quién |
|---|---|---|---|
| **D-1** ↑ | **Modelo exacto del NVR** y si tiene **IVS / SMD / ANPR licenciados** y en cuántos canales. Un NVR sin IVS solo da `VideoMotion`, que no sirve como aviso. Con el modelo en mano se fija la lista de códigos de la pieza C | C | TI municipal / proveedor |
| **D-2** ↑ | **Convenio de televigilancia vigente**: quién opera las cámaras, qué dice de acceso a eventos y capturas, y si el CAD puede recibirlas | C | Dirección de Seguridad + Jurídica |
| **D-3** | **Jurídica:** ¿la copia difuminada puede ser la única que se entregue a un tercero? ¿Se conserva el original y con qué acceso? | B (encendido) | Asesoría Jurídica |
| **D-4** | **Jurídica:** plazo de retención de las **capturas del NVR** cuando el aviso se descarta (propuesta 7 días) y cuando se confirma (sigue al incidente, 180 días) | C | Asesoría Jurídica |
| **D-5** | Formatos de patente aceptados: solo autos (`AAAA00`/`AA0000`) o también motos y remolques | A | Dirección de Seguridad |
| **D-6** ↑ | **Margen real de CPU** en hora punta: correr en el VPS, con la VPN, `for u in $(ls /run/user); do sudo -u "#$u" DOCKER_HOST=unix:///run/user/$u/docker.sock docker stats --no-stream; done` (el `docker` de root no ve las islas rootless) y `uptime` a las 21:00 de un viernes | qué se enciende | César |
| **D-7** | Si `vision` va **nativa** (hoy) o directamente **remota** en un VPS dedicado. Con D-6 < 4 vCPU libres, remota | despliegue | César |
| **D-8** | Cruce de patentes con **encargos por robo**: solo con convenio con Carabineros. No se construye sin él | fuera de la v1 | Dirección / Alcaldía |
| **D-9** | Consentimiento para la **prueba de exactitud** del OCR sobre 30 fotos reales de procedimientos | A (spike) | Dirección de Seguridad |

---

## 10. Qué se mide para dar por buena la fase

- `vision` en el compose de desarrollo: `pytest` verde; `docker compose exec vision python -c
  "urllib…"` a internet **falla**; `GET /salud` con token responde; sin token 401.
- Laravel: los tres interruptores apagados → ningún Job se despacha, ningún endpoint nuevo cambia
  (test por interruptor); encendidos → Job en cola `vision`, resultado en la ficha, evento con lista
  cerrada de claves; original de foto con caras exige permiso y motivo; `ModalidadDeVisionTest` cobra
  el esquema por modalidad; `HorizonConfiguradoTest` supervisa la cola `vision`.
- Bridge: `pytest` verde con un stream falso de NVR (`CrossRegionDetection` con `Action: Start`) que
  produce un `POST` con captura; una línea `VideoMotion` **no** produce nada; el mismo evento dos veces
  en 20 s produce un envío.
- Extremo a extremo en desarrollo: una foto con patente y dos caras → sugerencia correcta y copia
  difuminada; un evento simulado del NVR → aviso en «Por confirmar» con miniatura, confirmable y
  descartable desde la 4.1.
- Recursos: `docker stats` con 10 fotos en cola no supera `cpus: 2` ni 1 GB en `vision`.
- Fable revisa la rama (seguridad, funcional, despliegue) antes de integrar; **los tres interruptores
  quedan apagados** al mergear.
