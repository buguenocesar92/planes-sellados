# Fotos del incidente desde la denuncia y desde el panel — diseño

Pedido de César (2026-09-30): el vecino sube fotos con su denuncia; la central adjunta las que
llegan por otro canal (WhatsApp, correo, en persona). Decisiones marcadas **(R)** son revisables.

## 1. Modelo y cadena (una sola)
- Tabla nueva `incidente_fotos`: `incidente_id` (cascade), `ruta`, `sha256`, `origen`
  (`vecino` | `otro_canal`), `como_llego` (≤ 80, sólo `otro_canal`), `subida_por_user_id`
  (null para el vecino), `ruta_difuminada`, `caras_difuminadas`, `procesada_en`. Migración
  nueva + `docs/migraciones/2026-09-30-incidente-fotos.sql.txt`; **no se aplica fuera de tests**.
- Carpeta nueva `adjuntas` en `FotoDeTerreno::CARPETAS` (fuente única: la sirve
  `FotoPrivadaController`, la purga `vehiculos:purgar-rastro`). Retención `fotos_dias.adjuntas`
  = **180** (la de incidente) **(R, Jurídica §10)**. La purga borra la fila (lleva quién subió).
- Misma cadena que terreno: `FotoDeTerreno::validarBinario()` (extraído de `decodificar()`:
  tipo real por `finfo`, tope de bytes, `getimagesizefromstring()` ≤ `MAXIMO_PIXELES` antes de
  GD, decodificación de prueba) → `escribir()` (re-codifica con GD: sin EXIF/GPS; `sha256` del
  binario guardado). Servida sólo por `fotos.ver` (`view_any_incidente`, queda en bitácora).
- Difuminado: job `DifuminarFotoDeIncidente` (ShouldQueue), se encola siempre y decide al
  correr con `difuminado-de-caras` (apagado ⇒ no hace nada). `FotoPrivadaController` sirve la
  copia si existe. **(R)** «Ver original» sigue siendo sólo de fotos de procedimiento: una foto
  adjunta difuminada no tiene original accesible desde el panel en esta entrega.
- Sin lectura de patente: la patente confirmada sólo la escribe el APK (regla existente).

## 2. (A) Denuncia — `/denuncia` (React) y `/denuncia/sin-javascript` (Blade)
- Campo `fotos[]` en el MISMO `RegistrarDenunciaRequest`: opcional, ≤ **3**, ≤ **8 MB** c/u
  **(R)**, JPEG/PNG/WebP validado por contenido. La validación de cada foto corre en la fase de
  reglas: una foto mala da **422 sin crear incidente ni escribir disco**, y no quema el testigo.
  Si el señuelo o el tiempo ya fallaron, no se decodifica nada (no se regala CPU a un bot).
- Escritura dentro de la transacción del incidente; si algo falla se borran los archivos ya
  escritos (sin huérfanos). Mismo limitador `denuncia-ciudadana`, mismo antiabuso.
- Blade: `enctype="multipart/form-data"`, `<input type="file" name="fotos[]" multiple>`.
  React: control con lista de elegidas y «Quitar», chequeo previo de cantidad/peso/tipo; Inertia
  envía FormData. `ParidadDeLosDosCaminosDeDenunciaTest` aprende `fotos[]` ≡ `fotos` e ignora
  las reglas anidadas (`fotos.*`); sigue en verde.
- Aviso antes de enviar, en los dos caminos: «No subas fotos de otras personas reconocibles
  salvo que sea necesario para mostrar el hecho. Les quitamos los datos de ubicación del archivo.»
- La sala ve la foto con origen «Enviada con la denuncia»; nada del reportante viaja.
- `post_max_size` sube a **26M** (3 × 8 MB + formulario); `upload_max_filesize` sigue en 12M.

## 3. (B) Panel — acción «Adjuntar fotos» en la edición del incidente
- `FileUpload` con `storeFiles(false)` (queda en el temporal privado de Livewire, detrás de
  `auth`+`mfa`), ≤ 3, ≤ 8 MB, tipos de imagen; cada archivo pasa por la misma cadena; el temporal
  se borra al terminar. Campo obligatorio «Cómo llegó» (texto corto, sin correos ni números
  largos: no es lugar para teléfonos ni RUT).
- Visible y ejecutable sólo con `update` sobre el incidente (Policy → `update_incidente`); la
  acción re-autoriza en el servidor. Guarda `subida_por_user_id` y `como_llego`.
- `activity('despacho')` `fotos_adjuntadas` con `{cantidad, origen}`: sin «Cómo llegó» (texto
  libre) ni rutas. Aparece en el historial de la ficha.
- Listado de solo lectura (relation manager «Fotos adjuntas») en ver/editar: miniatura por
  `fotos.ver`, origen, cómo llegó, quién subió y cuándo. Oculto sin `view_any_incidente`.

## 4. Ficha de la sala
- `FotoDeFichaData` gana `origen` (texto): «Tomada por la patrulla», «Enviada con la denuncia»,
  «Recibida por otro canal». Nunca `como_llego` ni quién subió. Tipos TS regenerados.
- Sin fotos: «Sin fotos todavía.» igual que hoy.
- Galería (pedido 2026-09-30): la miniatura abre un `Modal` apilado sobre la ficha (foto grande,
  ←/→ y botones, «2 de 5», origen, «Caras difuminadas»). Esc cierra sólo la galería (el `Modal`
  deja de propagar Esc al diálogo de abajo) y el foco vuelve a la miniatura. Sin «Ver original».

## 5. Vectores cubiertos
| Control | Vector |
|---|---|
| Tipo por contenido (`finfo`) + GD | HTML/SVG/polyglot disfrazado de `.jpg` → XSS/descarga |
| Tope de píxeles antes de GD | Bomba de descompresión (20000×20000) → OOM del worker Octane |
| Validar antes de efecto | Llenar disco / incidentes fantasma con fotos inválidas |
| ≤ 3, ≤ 8 MB, throttle, antiabuso | Inundación de disco y CPU por el canal público |
| Re-codificar con GD | Fuga de GPS/modelo del teléfono del vecino (Ley 21.719) |
| Disco privado + `fotos.ver` + bitácora | Enumeración/IDOR de evidencia por URL |
| Nombre ULID servidor | Path traversal por nombre de archivo del cliente |
| `update_incidente` + re-autorizar | Subida sin permiso armando la petición Livewire a mano |
| Temporal detrás de `auth`+`mfa` | Subida anónima al endpoint de Livewire |
| Sin texto libre en bitácora/sala | PII en `activity_log` o en la sala |

## 6. Riesgos residuales (R)
- Un POST público ahora puede traer 26 MB: PHP lo escribe en `/tmp` antes del throttle.
- El proxy delante del VPS puede tener su propio límite de cuerpo: verificarlo al desplegar.
- Retención de 180 días pendiente de Jurídica, como las demás fotos.
