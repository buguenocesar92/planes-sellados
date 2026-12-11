# Historial de cambios

Qué cambió, cuándo y por qué. Las entradas de arriba son del portal de Hefesto;
las de más abajo (desde «Generador») vienen del scaffold con el que se generó y
sirven para saber qué versión lo generó y decidir si conviene traerse algo.

El formato es deliberadamente humano: lo que cambió y qué problema resolvía. Los
detalles finos están en los mensajes de commit y en `docs/superpowers/`.

## Sin publicar

### El sitio público en Astro, al lado del sitio Blade (2026-11-17)

- `frontend-astro/`: el sitio público en Astro (estático, sin servidor, sin sesión) con las mismas direcciones, los mismos textos y las mismas clases CSS que el sitio Blade. La única pieza de React es el formulario de contacto.
- En modo simulado el sitio no se publica: `noindex`, `robots.txt` con `Disallow: /` y «Datos de demostración» en el pie.

### Seguridad

- El pre-push usa el escáner de secretos strix-guard y rechaza el push de tags salvo `HUMAN_OVERRIDE=1`.

Las entradas hasta «Correcciones de la primera semana» se agregaron el 2026-11-30
al poner la documentación al día: son las PR fusionadas a `develop` que no
estaban anotadas. Cada una dice su número de PR y su fecha de fusión.

### El CI corre en el Xeon (PR #24 y #35, 2026-11-21 y 2026-11-23)

- Todos los jobs de `ci.yml` y `consola.yml` eligen dónde correr según la variable
  de repositorio `RUNNER_CI`. Con `RUNNER_CI=xeon` van a una máquina virtual
  limpia y de un solo uso del CI del Xeon (etiqueta `xeon-ci`); sin la variable
  siguen en GitHub. Las PR desde forks van siempre a GitHub, para no correr código
  ajeno en equipo propio. Motivo: GitHub rechazaba los jobs de la cuenta por cuota.
- Los workflows de despliegue (`[self-hosted, isla-portal]`) no cambiaron.
- Una prueba (el candado de política de workflows) vigila que la regla se mantenga.

### PHP 8.5.13 por CVE-2026-126714 (PR #34, 2026-11-21)

- La imagen base pasa a FrankenPHP 1.13.6 con PHP 8.5.13, fijada por digest.
  Cierra CVE-2026-126714 (GHSA-fm2m-fjf5-v3cp, CVSS 9.2).
- Candados nuevos en `HigieneDeDespliegueTest` y en `tools/auditar.sh` para que la
  versión no vuelva a bajar.

### API pública completa y primera parte del área de cliente (PR #33, 2026-11-21)

Una sola PR de integración que trajo nueve ramas apiladas (#23 a #30 y #32). El
chat (#30) ya tiene su entrada más abajo. El resto:

- **Textos legales y textos del sitio por la API (#23).** Los legales publicados
  salen con versión y huella; el cuerpo solo si el abogado aprobó esa versión. Los
  textos del sitio pasan a la tabla `site_contents`, sembrada desde `lang/`, y se
  editan en el panel con permiso y auditoría. El HTML se rechaza en el formulario,
  en el modelo y al leer.
- **Preguntas frecuentes administrables (#25).** Tabla `faqs`, recurso en el panel
  y lectura por idioma en la API.
- **Contacto por la API (#26).** `POST /api/v1/publico/contacto` con Turnstile y
  límites; responde siempre 202 y avisa por cola. Los mensajes se guardan en
  `contact_messages` con los datos personales cifrados y la IP como HMAC, y se
  purgan a los 180 días (`contacto:purgar`).
- **Endurecimiento del contacto (#28).** El cupo global solo lo gastan los
  mensajes aceptados; los límites por IP agrupan IPv6 por /64 y usan HMAC; el
  correo de aviso no lleva datos personales, solo el enlace a la ficha del panel.
- **Derechos del titular (#29).** Índice ciego del correo
  (`CONTACTO_INDICE_HMAC_KEY`), comandos `contacto:suprimir` y `contacto:exportar`
  con modo `--seco`, y se guarda la versión de la política de privacidad que la
  persona vio.
- **API del área de cliente (#32).** `/api/v1/cliente`: ingreso y salida con la
  misma regla que la puerta Blade, segundo factor, perfil, «Mi sistema» y pedidos,
  con pruebas de que un cliente no ve los pedidos de otro. Cookie de sesión con
  CORS solo para los orígenes de `AREA_CLIENTE_ORIGENES`; vacía, no pasa ninguna
  escritura. Contrato en `docs/API-CLIENTE.md`.
- **Herramientas (#27).** `tools/dev/test-aislado.sh --pint` funciona desde un
  worktree; pruebas bats y `make test-shell`.
- SQL revisable de las cuatro migraciones en `docs/migraciones/2026-11-16-*.sql`
  y `2026-11-17-contact-messages-email-index.sql`.

### API pública de solo lectura (PR #22, 2026-11-16)

- `/api/v1/publico`: sin sesión ni cookies, CORS por lista de orígenes
  (`API_PUBLICA_ORIGENES`, nunca `*`), límite por conexión, `ETag` y errores JSON
  uniformes. Primeros recursos: los planes (leídos del registro; si el registro
  cae responde 503, nunca datos inventados) y el catálogo del Estudio.
- Contrato en `docs/API-PUBLICA.md`, amarrado por una prueba a las respuestas
  reales. Es la primera etapa para servir el sitio público desde fuera de Laravel.

### El aislamiento por tenant falla cerrado (PR #20, 2026-11-14)

- Un identificador de tenant que no es UUID devuelve cero filas. Las doce
  consultas que filtraban `tenant_uuid` a mano pasan por el scope
  (`AcotadoAlTenant`), y una prueba de arquitectura falla si aparece una nueva sin
  él. Un comando de cobro de otro tenant no mueve un pedido.
- `docs/AISLAMIENTO.md` y `database/registry/politicas-rls.sql` dicen lo que no
  cubren: el RLS del registro sigue sin aplicar.

### Laravel 13.42 (PR #21, 2026-11-14)

- `laravel/framework` sube de 13.30.1 a 13.42.0 por CVE-2026-128083, que
  bloqueaba el paso de auditoría del CI. Arrastra `brick/math` 1.0.0.
- Cuatro comandos de consola comprueban que sus argumentos sean texto.

### Symfony 8.1.11 (PR #19, 2026-11-11)

- Solo `composer.lock`. Cierra los avisos del 2026-11-04 (CVE-2026-118514,
  118516, 118517, 121373, 121949, 123339 y 123792).
- El job «Pint + Pest» queda fijo en Ubuntu 24.04 cuando corre en GitHub: con
  26.04 una prueba de PDF falla por la versión de qpdf.

### FrankenPHP 1.13.2 y capa defensiva de PHP2Shell (PR #11 y #17, 2026-10-22 y 2026-11-01)

- La imagen base sube a FrankenPHP 1.13.1 (PHP 8.5.12) y después a 1.13.2, por
  CVE-2026-109618 y CVE-2026-109619.
- `docker/99-php2shell-hardening.ini` (sin progreso de subida en sesión, sin
  trazas en errores fatales), `apk upgrade` en la etapa final y Octane recicla
  cada worker a las 100 peticiones en vez de 500.

### La purga de prospectos cae a los seis meses exactos (PR #16, 2026-11-01)

- `purge_after` usaba `addMonths`, que desborda cuando el día no existe en el mes
  de destino: el dato personal se conservaba de uno a tres días más que el plazo.
  Ahora usa `addMonthsNoOverflow`. La prueba anterior era siempre verde; la nueva
  falla si se revierte el arreglo.

### El build de la imagen vuelve a funcionar (PR #14, 2026-10-31)

- La imagen `composer:2` dejó de traer `install-php-extensions`. Se copia desde
  `mlocati/php-extension-installer` 2.13.1, fijado por digest.

### Dependencias con avisos del 2026-10-29 (PR #12 y commit `4505e75`)

- Composer: `symfony/http-foundation`, `symfony/yaml`, `symfony/mime`, Filament y
  Livewire (4.4.8). npm: `vite`, `vitest`, `undici`, `follow-redirects`,
  `source-map-js` y `shell-quote`. Las dos auditorías quedaron en cero ese día.

### Pest en local desde un worktree (PR #13, 2026-10-29)

- `bin/registry-test-up` funciona desde un worktree (`HEFESTO_REGISTRO_DIR`) y el
  README explica cómo correr Pest sin el contenedor `app`.

### Sitio Hefesto Studio y plantillas por rubro (PR #9, 2026-10-19)

- La rama `feature/sitio-studio` trajo el trabajo de plantillas web por rubro
  (spec y plan del 2026-10-10 en `docs/superpowers/`), detrás de las funciones
  `plantillas` y `plantillas-descargas`, que nacen apagadas, y el contacto público
  con Resend (su entrada está más abajo). Hasta qué fase del plan de plantillas
  llegó el código: sin verificar.
- `CacheDeLaPortadaTest` deja de depender del registro de pruebas.

### `npm audit` en cero (PR #8, 2026-10-15)

- `source-map-js` 1.2.2 (GHSA-68fv-2mgg-jv7q). Solo `package-lock.json`.

### Correcciones de la primera semana (PR #1 a #5, 2026-10-08 a 2026-10-10)

- **#1** Hallazgos de la revisión del 2026-10-05 (detalle en «Portal de Hefesto»,
  más abajo).
- **#2** Los mensajes de `/app` se ven, el RUT se conserva en el alta y se
  corrigen errores de pantallas.
- **#3** El sync de cobros del Estudio ya no depende de `user_id`, la purga
  respeta los pedidos en curso y la maqueta se revalida bajo bloqueo.
- **#4** El CI levanta el registro de tenants de pruebas (PostgreSQL) en el job
  «Pint + Pest».
- **#5** `registry-test-up` carga su fixture por una vía propia.

### Chat del portal por la API pública, con n8n sobre datos reales (2026-11-16)

- `POST /api/v1/publico/chat`: una pregunta, una respuesta, apoyada en las preguntas frecuentes **publicadas** del
  idioma pedido (nada de precios ni de planes: el FAQ los prohíbe). El portal arma el prompt —el texto de sistema
  fijo, los fragmentos del FAQ y la pregunta delimitada, con la regla re-afirmada después— y lo manda a n8n por el
  **canal interno que ya existía** (`N8N_INTERNAL_URL` + HMAC v1 + respuesta firmada), con la ruta fija
  `interno/chat`. Lo que vuelve de n8n se trata como dato no confiable: pasa por el filtro de salida antes de
  mostrarse, y si no se apoya en el FAQ la respuesta es el texto fijo.
- **Nace apagado**: sin la feature `asistente-ia` encendida la ruta responde 404; con `ASISTENTE_APAGADO`, con el
  anonimizador caído o con n8n sin configurar responde 503. **No se agrega ninguna variable de entorno ni ningún
  paquete**: el destino y el secreto son los del canal interno que ya se usaba para los comandos en cola.
- Lo que no se guarda: ni la pregunta ni la respuesta, ni anonimizadas. En `assistant_queries` queda una fila por
  consulta con el ámbito, el modelo, la latencia, el conteo de entidades y el resultado.
- El workflow de n8n queda **propuesto** en `docs/n8n/chat-publico.workflow.json`: no se instaló ni se importó en
  ninguna instancia. Antes de encenderlo falta la revisión legal de la transferencia al proveedor del modelo.

### Tokens de la consola con nombres propios de Hefesto (2026-10-11)

- `resources/css/consola.css`: `--muni-*` y `--consola-*` pasan a `--tema-*` (solo los que cambian con el
  tema o se reasignan) y los alias que repetían un `--hs-*` se eliminaron; Tailwind lee la identidad
  directo. Sin cambio visual. Actualizados `Marco.tsx`, `MarcoDelCliente.tsx`, `app.tsx` y `temaCss.test.ts`.

### Logos: una tanda fallida no gasta el cupo del cliente (decisión 2026-10-10)

- El tope mensual global sigue contando las tandas `fallida`; el cupo del cliente (3
  gratis y `logo_batch`) ya no: solo cuentan `pendiente` y `completada`
  (`LogoGeneration::scopeQueConsumenCupo`). Aplica también a las colgadas cerradas por
  `logos:liberar-colgadas`.
- Las variantes generadas ya no cuentan para `marca.maximo_logos`: el cliente siempre
  puede subir su logo propio.

### Recuperación de contraseña del portal y aviso de registro repetido (6a)

- `/recuperar-clave`: recuperación para las cuentas de clientes (broker de Laravel), con la misma
  respuesta exista o no el correo, Turnstile, límite por IP y por correo, y cierre de las demás
  sesiones al guardar la clave nueva. Registrar un correo que ya tiene cuenta ahora avisa a su
  dueño (máx. 1 cada 24 h) sin cambiar la pantalla.

### Endurecimiento para producción (decisiones 5, 6b, 6c, 6f y 6h, 2026-10-10)

- **6b** `POST /app/alta/reintentar` reenvía a a0 el cuerpo YA ENVIADO al
  confirmar (se conserva en el comando mientras el alta siga sin URL de pago; lo
  purga `commands:purgar-colgados` a los 7 días), no el reconstruido del
  borrador, y exige Turnstile (acción `alta-reintentar`). `/app/alta/enviando`
  lleva la CSP con Turnstile y muestra el widget al ofrecer el reintento.
- **6c** El tope horario de subidas del Estudio se lee y se suma dentro del
  candado de cuota: dos pedidos simultáneos ya no lo superan.
- **6f** La respuesta de n8n va firmada en producción: sin la variable,
  `N8N_RESPUESTA_FIRMADA_OBLIGATORIA` vale `true` con `APP_ENV=production`, y
  `ArranqueDeProduccion` no arranca si está en `false`.
- **6h** `TextosLegales::pendientes()` con una sola consulta (sigue fallando
  cerrado) y `ResolverTenantContext::exigido()` reemplaza el `contexto()`
  duplicado de acciones y marca.
- **5** Verificado: las rutas de cobro del Estudio ya estaban tras
  `SoloDuenoDelTenant` (commit `b101ca1`, `SoloElDuenoDelTenantTest`).

### Mis sistemas y Estudio: pantallas completas (2026-10-10)

- `App/MisSistemas`, `App/Estudio`, `App/EstudioNuevo` y `App/EstudioDetalle` dejan de
  ser marcadores «versión provisional»: tarjetas por sistema con el enlace que arma el
  servidor, lista de pedidos con estado en texto y pago pendiente, formulario de alcance
  con resumen, contador de caracteres, errores junto al campo y envío sin dobles, y
  detalle con línea de avance, montos, pago (rutas internas), entregables y adjuntos.
  Pendiente: revisión visual de César.
- `EstudioDetalleData` suma `descripcionEstado`, `creadoEl`, `saldo` (cotización menos
  anticipo, en CLP desde el servidor) y `etapas` (`EtapaDelPedidoData`);
  `EstudioResumenData` suma `cotizacion` y `pagoPendiente`. Pruebas:
  `PantallasDelEstudioTest`, `Estudio.test.tsx`, `MisSistemas.test.tsx`.
- La fila de un archivo (`FilaDeArchivo`) ya acepta `descargaBloqueada` y
  `motivoDescargaBloqueada`: con la descarga bloqueada no ofrece el enlace y dice por qué.

### Antivirus ClamAV y entregable bloqueado hasta pagar el saldo (decisiones 1, 6e y 6h, 2026-10-10)

- Las subidas pasan por clamd (servicio `clamav` de la isla, sin puertos, red interna
  `antivirus`; `ANTIVIRUS_DRIVER=clamav`). Falla cerrado: sin veredicto el archivo queda en
  cuarentena con la descarga bloqueada y `uploads:reescanear` lo reintenta cada 10 minutos;
  infectado se rechaza y queda en `portal_audit` sin datos personales. En producción el
  escáner `ninguno` no arranca. El panel muestra «En cuarentena», cuenta en el menú lo
  pendiente o infectado y permite reescanear.
- El entregable de un pedido de Estudio da 403 al cliente hasta que el saldo está pagado; la
  pantalla del pedido lo lista con «Disponible al pagar el saldo» (o «En revisión de
  seguridad») y sin enlace. César lo descarga siempre desde el panel.
- Cada subida se lee una sola vez entre la validación y el guardado.

### Marca, Maquetas y el editor de maquetas dejan de ser provisionales (2026-10-10)

- `App/Marca`, `App/Maquetas` y `App/MaquetaEditar` reemplazan sus marcadores por
  pantallas conectadas al backend real, con el marco y las piezas de Hefesto:
  marca vigente del registro, logo propio, logos con IA (aviso `logo_notice` antes
  del botón, cupo de tandas tal como lo entrega el servidor y estado de cada
  tanda), aplicar con paleta o colores propios (error de contraste con tono
  sugerido junto al campo); subida de imágenes con Turnstile, cupos del día y
  lista con estado en texto y consulta acotada; y un panel accesible que edita
  la especificación cerrada (ordenar con «Subir»/«Bajar», fotos propias,
  cotización con casilla de privacidad) con la vista previa SOLO en un iframe
  `sandbox=""` del origen de maquetas. Degradan con la feature apagada, sin
  proveedor de logos y sin `MAQUETAS_HOST`. César debe revisarlas visualmente.
- Datos nuevos para que las pantallas sean útiles: `MarcaData::tandas`
  (`TandaDeLogoData`), `MaquetasData::subidasPorDia`, `subidasRestantesHoy`
  (`CupoDeSubidas::restantesHoy`), `comentarioMaximo` y `vistaPreviaDisponible`, y
  `MaquetaEditorData::pideConsentimiento`. Sin dependencias nuevas: GrapesJS sigue
  esperando aprobación.

### Filament 5.10.1 por los avisos de seguridad del 2026-10-08

- `filament/*` sube de 5.8.4 a 5.10.1 y el piso en `composer.json` pasa a
  `^5.10.1`. Las versiones `>=5.0.0 <5.10.0` están afectadas por cuatro avisos
  (GHSA-6p72-cx74-63f5, GHSA-jpwg-8rw9-v3jj, GHSA-q2ph-j76w-c7qx,
  GHSA-9g92-9qj5-cqjc): acceso a registros tras cambiar el scope de un recurso,
  bypass del MFA por correo en apps multipanel, y dos XSS en `FileUpload` y en
  los bloques importados de `RichEditor`.
- Assets de Filament republicados en `public/` (`filament:upgrade`).
- Notas de actualización de 5.10: `FileUpload` guarda con un nombre generado por
  hash (no el del cliente), el estado de autenticación queda acotado por guard y
  modelo, y las peticiones iniciales de widgets y relation managers pasan por la
  autorización (`canView()` corre ya en el primer montaje). Arrastra Livewire
  4.4.2 → 4.4.7 y parches menores de Symfony.

### Contacto público con Resend

- **Formulario `/contacto` (y `/en/contact`)** que manda un correo real al dueño por Resend
  (`MAIL_MAILER=resend`, `RESEND_API_KEY`, `CONTACTO_DESTINO`). Vive en el grupo `web`, no en la
  landing cacheable. Envío síncrono: confirma solo si el transporte aceptó el mensaje; si falla
  conserva lo escrito. No guarda el mensaje (Ley 21.719). Detalle y despliegue en
  `docs/CORREO-RESEND.md`.
- Protecciones: Turnstile en servidor, honeypot, validación sin saltos de línea en cabeceras,
  candado L19 y límites por IP, por correo y global.
- Dependencia nueva: `resend/resend-php` `^1.0`.

### Portal de Hefesto (R1–R5, sin desplegar)

- **R1–R4**: cuenta con correo verificado, «Mi sistema» leído del registro, alta
  con comandos firmados a n8n y Flow por redirección, Estudio (catálogo, pedidos
  con adjuntos seguros, panel de César, anticipo y saldo) y Marca detrás de flag.
- **R5 — legal**: textos versionados en `legal_documents`; el registro público y
  los pedidos nuevos quedan en 503 hasta la aprobación del abogado (candado de
  datos, sin interruptor). Hoy solo hay **borradores**. `consents` y
  `portal_audit` append-only también en la base (triggers).
- **R5 — trazabilidad y purgas**: `audit:verificar` diario; purgas con rastro
  agregado, `uploads:purgar` para archivos huérfanos y aviso de 7 días en el panel.
- **R5 — observabilidad**: `/internal/health` por WireGuard, cortacircuitos de 30 s
  del registro, alertas por correo de a una, métricas diarias, logs JSON sin PII.
- **R5 — firma v1 de los webhooks a n8n**: la ruta y la clave de idempotencia van
  dentro del HMAC (un cuerpo firmado ya no se puede reenviar a otro endpoint).
  Requiere el cambio coordinado en zz-hmac de hefesto-bundle.
- **R5 — auditorías**: membresía solo para el tenant recién creado del propio
  borrador y respuestas de n8n firmables (corte con
  `N8N_RESPUESTA_FIRMADA_OBLIGATORIA`); segundo factor con código anulado tras
  5 fallos, tope diario y marca atada al usuario; acciones de cobro/marca solo
  para el dueño; exportaciones solo al bucket propio; Turnstile con hostname y
  acción; defectos heredados del scaffold (X-Forwarded-Host, cuentas demo fuera
  de local, subidas Livewire por WireGuard, trazas sin argumentos, guardas de
  arranque en producción).
- **R5 — E2E**: proyecto Playwright `portal` (alta hasta Flow, Estudio, Marca y
  axe WCAG 2.2 AA en 4 modos) contra un contenedor propio sin salida a internet.
- **Revisión 2026-10-05 (8 hallazgos)**: crear, pagar, pedir y reintentar cobros
  del Estudio solo para el dueño del tenant; cotizar desde una maqueta exige
  aceptar la privacidad (ya no se registra un consentimiento no dado); mirar
  `/app/maquetas` no crea un prospecto; el aviso de pedido nuevo sale tras el
  commit; la IPv4 mapeada en IPv6 ya no comparte un cupo global; `uploads:purgar`
  recorre por id (con más de mil huérfanas no quedaban todas fuera);
  `EXPORT_DOWNLOAD_HOSTS` obligatoria en producción; el editor y la lista de
  maquetas se cargan completos para que su CSP llegue al documento.


### Generador

- **El proyecto generado ya no nace con un `docker build` roto en CI**: las carpetas de caché
  de Laravel (`storage/framework/{views,sessions,cache/data}`) y `storage/logs` viajan con su
  `.gitkeep` en vez de excluirse enteras y recrearse vacías —git no versiona una carpeta
  vacía, así que el checkout limpio del CI no las tenía y `package:discover` moría con
  «Please provide a valid cache path» (un sistema hermano, run 36892413754)—. Además el
  Dockerfile las crea él mismo antes de `composer dump-autoload` y en la etapa final, para no
  depender de lo que traiga el checkout. Candado: `tests/Feature/CarpetasDeCacheEnElBuildTest`
  (viaja) y `tests/Generador/CarpetasDeCacheViajanConSuGitkeepTest`. Un sistema ya generado
  se arregla copiando el Dockerfile y agregando los cinco `.gitkeep` con `git add -f`.
- **Tras hacer pull, `./scaffold new` funciona aunque `vendor/` sea viejo**: si el autoload de
  Composer todavía no conoce `Generador\` (falta `composer dump-autoload`), `bin/scaffold`
  registra un autoloader de respaldo sobre `generador/`. Conviene igual correr
  `composer dump-autoload` (o `make up`) después del merge.
- **El generador es un binario PHP con manifiesto** (`bin/scaffold`; `./scaffold` queda como
  shim): `scaffold.json` es la única fuente de verdad de lo que se genera, llega validado
  antes de tocar el disco, y `--dry-run` imprime el plan completo sin escribir. Tres modos que
  producen el mismo objeto: asistente (laravel/prompts, en terminal), flags de siempre
  (`--shared`, `--frontend`, `--port`, `--no-up`, `--no-git`; nuevos `--preset`, `--con`,
  `--no-assets`, `--desde`) y `--desde=scaffold.json`. Un flag suelto pisa el campo y lo dice.
  Spec: `docs/superpowers/specs/2026-09-14-cli-scaffold-nucleo-design.md`.
- **Registro de presets que describe operaciones, no escrituras**: cada preset es
  `presets/<nombre>/{preset.json,Preset.php,archivos/}` y devuelve operaciones con
  `aplicar`/`verificar`/`describir`. Los aplicadores actuales (`usar-paquete-compartido.php`,
  `aplicar-frontend-inertia-react.php`, `parametrizar-identidad.php`,
  `quitar-lo-del-generador.php`) se envuelven, no se reescriben. Si una operación falla, el
  destino se borra: nunca un proyecto a medias con código 0.
- **Catálogo que no miente**: `scaffold catalogo [--json]` y `scaffold explicar <nombre>`
  salen del registro (incluido `livewire`, que no es un preset). `presets/esquema.json` es
  el JSON Schema del manifiesto, generado desde el registro y comparado por test.
- **Metadatos y `add`**: cada proyecto nace con `.scaffold-meta.json` (commit y rama del
  scaffold, entidad, preset, frontend, opcionales con versión, puertos, PHP y Node del
  equipo); `scaffold info` lo lee y `scaffold add <opcional>` aplica un opcional sobre un
  proyecto ya generado con árbol git limpio. El catálogo todavía no tiene opcionales
  elegibles (spec 3): el mecanismo se prueba con un preset de fixtures.
- **Contratos por preset y CI que genera de verdad**: `ContratosDePresetsTest` exige a
  todo preset descripción completa, versión semver, operaciones puras e idempotencia (los
  que envuelven una herramienta lo declaran con `"idempotente": false`); el job `generado`
  de CI genera un proyecto muni con la consola y corre adentro PHPStan, migraciones y Pest.
- **Los puertos del proyecto nuevo se deducen del compose también en el CLI**: el preset
  `completo` llama a `tools/parametrizar-puertos.php` (que trajo develop para el bash) en
  vez de los `ReemplazarTexto` con los literales `8001:8000"`/`3308:3306"`, comprueba que
  `docker-compose.yml` publique los puertos pedidos, y `localhost:<puerto>` se busca con el
  puerto que publica el compose del origen, no con uno fijo.
- **Los candados del generador ya no leen el bash**: los tests que vigilaban `scaffold` como
  texto preguntan ahora a `Exclusiones::delArbolBase()` y a las operaciones del preset
  `completo`; los que vivían en `tests/Feature` (y viajaban al proyecto nuevo) pasaron a
  `tests/Generador`.

### Arquitectura

- **Toda app nueva tiene tres capas** (decisión del 2026-09-11): landing pública
  en Blade para buscadores, app pública en Inertia + React (Fase 2, rama aparte)
  y paneles Filament en modo SPA. Este scaffold ya trae la primera: `/` es una
  portada sin JavaScript ni sesión, con `<head>` completo (description,
  canonical desde `app.url`, Open Graph, JSON-LD de la entidad), `robots.txt` y
  `sitemap.xml` generados solo para el dominio publicado, y caché con ETag. Se
  pinta con la paleta de la entidad —`tools/paletas-de-entidad.php` es ahora la
  única fuente— que `usar-paquete-compartido.php` escribe al generar. Vigilada
  por ocho archivos de tests en `tests/Feature/Sitio` y por axe en claro y
  oscuro. Spec: `docs/superpowers/specs/2026-09-11-arquitectura-tres-capas-landing-design.md`.
  Decisiones del camino: el grupo `sitio` vence una cookie vieja de «Recordarme»
  sin abrir sesión y esa única respuesta con cookie sale `no-store`; el ETag
  ignora el nonce; los enlaces internos son relativos.

### Consola de operador (--frontend=inertia-react)

- **Vuelve a generar sobre develop**: el aplicador parcheaba `SecurityHeaders.php`, que la
  política de spatie retiró; la consola hereda ahora `PoliticaDelSitio`.
- **Los tipos del front salen del PHP**: Data classes en `app/Data/Consola`, `generated.d.ts`
  generado por spatie/laravel-typescript-transformer v3 y un test que falla si quedó
  desincronizado. Ningún modelo Eloquent llega a Inertia.
- **Árbol en `pages/`, `components/ui/`, `lib/`, `types/` con alias `@/`**, y scripts `dev` /
  `types:generate` / `types:check`.

### Seguridad

- **La política de contenido la declara `spatie/laravel-csp`**, no un middleware
  artesanal. `SecurityHeaders.php` era una de 16 copias divergentes del
  ecosistema; ahora dos presets tipados dicen la política completa del sitio y
  del panel, el nonce lo reparte el contenedor y llega igual a la cabecera, a
  `@cspNonce`, a `@vite` y a Livewire. Un nonce vive exactamente una petición,
  aunque el proceso no muera (Octane): hay un test que exige dos nonces
  distintos en dos visitas seguidas. El panel sigue sin nonce en `script-src`
  a propósito —Filament 5.7.6 escribe guiones en línea sin etiquetar y un nonce
  apagaría `'unsafe-inline'`—; `worker-src` y `media-src` con `blob:` para
  FilePond vienen de fábrica. Las demás cabeceras viven en
  `CabecerasDeEndurecimiento`, con sus valores fijados por test.
- **El segundo factor entrega el código.** Antes se generaba, se guardaba y no
  se enviaba a ninguna parte: en producción, con el código oculto —lo correcto—,
  el panel quedaba cerrado para todos, incluido quien lo instaló.
- **Lo que sube alguien ya no se puede ejecutar.** Un `.php` dejado en
  `storage/app/public` se ejecutaba al pedirlo por `/storage`: comprobado en
  vivo. Cerrado en dos capas —lista de tipos permitidos en los campos, y el
  servidor negándose a servir extensiones ejecutables bajo `/storage` y
  `/uploads`—.
- **La política de contenido frena inyecciones** en vez de solo existir: nonce
  por petición fuera del panel, y la excepción que Filament necesita acotada a
  `/admin`.
- **La política la escribe `spatie/laravel-csp`, no 174 líneas propias.** Dos
  presets tipados —`PoliticaDelSitio` y `PoliticaDelPanel`— en vez de una cadena
  y una lista de prefijos escrita a mano: la del panel se cuelga donde vive el
  panel, así que un sistema generado que llame al suyo «feria» o
  «discapacidad» hereda la política correcta en vez de quedarse sin JavaScript.
  La cabecera que sale por el cable es la misma de antes, directiva por
  directiva.
- **El nonce dejó de regalarse**: el marcador fijo que se sustituía en todo el
  cuerpo permitía que una inyección reclamara un nonce válido.
- **Queda constancia de quién entra**, sin guardar la dirección IP en claro
  (huella con la sal de la aplicación, Ley 21.719) ni la contraseña tecleada.
- **Adivinar una contraseña cuesta**: se limita por cuenta y por origen a la vez.
  Contar solo por origen dejaba sin panel a toda una oficina que sale a internet
  por la misma dirección.
- **Las credenciales de ejemplo no llegan a producción**: arrancar con la
  contraseña que está publicada en este repositorio falla, diciendo qué cambiar.
- **La sesión dura una jornada** y se corta si aparece desde otra red.
- **Nada se guarda para siempre**: trabajos fallidos e historial del panel se
  podan solos.

### Panel

- **El escritorio dejó de estar vacío**: lo que requiere atención hoy, el estado
  del sistema y el movimiento reciente —este último solo de lo que cada persona
  administra—.
- **Se comporta como una sola aplicación**: navegación sin recargar, buscador con
  ⌘K y aviso antes de abandonar un formulario a medio llenar.
- **El botón de ayuda vuelve a servir**: llamaba a una función que no existía en
  ningún archivo del proyecto.
- **El ciclo ARCOP de la Ley 21.719 viene montado** desde los paquetes
  compartidos. Cada sistema pone lo único que un paquete no puede saber: cómo
  encuentra a la persona, y qué deja de tratarse de verdad cuando alguien se
  opone.

### Accesibilidad y rendimiento

- **Se comprueban solos**, en cada corrida: WCAG 2.2 AA en cinco pantallas por
  dos modos, recorrido completo por teclado, y presupuesto de rendimiento.
  Encontraron el foco invisible en el menú lateral —el panel no se podía navegar
  sin ratón—, áreas táctiles por debajo de 24 px y contrastes insuficientes.
- **Medido**: LCP 668 ms en el escritorio, CLS 0,000.

### Configuración y despliegue

- **Una feature se apaga en producción sin redeploy y sin tocar el `.env`**
  (`laravel/pennant`): `php artisan feature asistente-ia apagada` escribe un
  interruptor global en la base y Octane lo ve en la petición siguiente.
  `config/features.php` declara con qué valor nace cada una; `asistente-ia`
  nace apagada. El scope por defecto es el del sistema, no el usuario: con el
  de fábrica, «apagar para todos» no apagaba nada para quien entraba después.

- **La zona horaria y el idioma dejaron de ignorarse**: sin `config/app.php`,
  Laravel corría en UTC por más que el `.env` dijera otra cosa.
- **Subir una foto de teléfono ya no falla en silencio**: el contenedor limitaba
  a 2 MB. Y las fotos se reducen en el navegador antes de subirse.
- **Los estilos del panel llevan la huella de su contenido**: sin ella un arreglo
  tardaba hasta un día en verse, y nunca para quien tuviera la pestaña abierta.
- **Despliegue por runner dentro del servidor**: sin llaves SSH en GitHub ni
  puerto abierto a internet.

### Generador

- **El generador elige el frontend**: `--frontend=livewire|inertia-react`. `livewire` es el
  valor por defecto y produce exactamente el proyecto de siempre; `inertia-react` suma una
  consola de operador en `/consola` (Inertia 3 + React 19 + TypeScript) **sin tocar el panel**:
  Filament, Shield, ARCOP, la librería de componentes, policies, jobs y despliegue quedan igual. Vive como preset
  fuera del árbol Laravel, así que un proyecto que no la pide no arrastra React ni un segundo
  juego de tests que mantener en verde.
- **La consola nace con la política de contenido más estricta del proyecto**: nonce y sin
  `unsafe-inline` —Inertia 3 entrega el estado en un bloque de datos,
  `<script data-page="app" type="application/json">`, que el navegador no ejecuta, así que no lo
  necesita— y props compartidas sin datos personales. Un frontend nuevo es una puerta nueva.
- **La consola no queda en el disco de un equipo compartido**: se sirve con `no-store`. Con
  Inertia la pantalla entera —permisos, recuentos, la bitácora— viaja dentro del HTML, y sin eso
  la persona siguiente en el mostrador pulsa «Atrás» después de que la anterior cerró sesión y
  vuelve a verlo todo, sin pasar por el servidor.
- **Rotar una contraseña cierra también la consola**, no sólo el panel. Faltaba `auth.session`:
  quien robaba una sesión perdía `/admin` y conservaba `/consola` abierta con la misma cookie —la
  mitad del sistema que nadie revisa después de un incidente.
- **La bitácora tiene su propio techo de peticiones**, por usuario y no por dirección. Es un
  amplificador barato —una petición de nada devuelve cien filas de la tabla que más crece—, y
  reutilizar el limitador del panel comparte el contador entre pantallas que no tienen nada que
  ver: ya reventó una batería de pruebas entera en el ecosistema.
- **Cada pantalla exige su permiso en el servidor**: el escritorio, el mismo que gobierna la
  puerta del panel; la bitácora, el mismo del recurso equivalente. Esconder un botón en el
  navegador no autoriza nada, y antes el escritorio contaba cuántas cuentas hay y si esto es
  producción a cualquiera con sesión.
- **Queda constancia de quién lee la bitácora**, en un canal aparte para que no se liste a sí
  misma. Leerla es acceder a datos personales de terceros, y la Ley 21.719 pide trazabilidad de
  los accesos, no sólo de las modificaciones: era la única acción del sistema que no dejaba
  huella.
- **Publicar una ruta al navegador es un acto explícito**: la lista blanca de Ziggy las enumera
  una a una, no por familia. Con `consola.*` la pantalla siguiente que alguien agregue se publica
  sola, con su dirección y sus parámetros, sin que nadie lo haya aprobado.
- **El mismo trío de acceso, sesión acotada y segundo factor que el panel**, más `web` explícito:
  el archivo de rutas se registra por su cuenta, y sin eso los otros tres miran un request que
  nunca supo quién era y dejan pasar a todo el mundo como invitado.
- **Está escrito cuándo NO usarla**, en `docs/FRONTEND-INERTIA-REACT.md`: cuatro señales
  medidas, no imaginadas. Si ninguna se cumple, la solución es quedarse en Livewire y arreglar
  el dolor real.
- **`--shared` dejó de ser folklore oral**: `docs/PAQUETE-COMPARTIDO.md` explica qué reescribe,
  qué borra y por qué no tiene valor por defecto. El generador ya remitía a ese archivo en un
  comentario y el archivo no existía.

### Flujo git

- **El `pre-push` decide por lo que se envía, no por la rama en la que uno está
  parado**: borrar una rama remota o publicar una rama de trabajo desde
  `develop` ya no corre la suite, y `git push origin HEAD:develop` desde una
  rama de trabajo sí. Además invoca la suite con `docker compose exec -T`
  (`DC_EXEC_FLAGS` en el Makefile): dentro de un hook stdin no es una terminal
  y sin `-T` docker se negaba a arrancar, así que el hook cancelaba TODO envío
  a `develop` con los contenedores arriba —justo el caso que quería proteger.
  Un test hace `git push` de verdad contra un remoto en disco y lo prueba.

### Decisiones tomadas con medición, no con intuición

- **React no pasa a ser el default**: el sistema que «obviamente lo necesitaba» —la consola de
  seguridad— no cumplía ninguna de las cuatro señales al medirlo. Su parte interactiva ya no era
  Livewire, sino ~1.950 líneas de JavaScript suelto, y con menos de veinte móviles en calle no
  había dolor que arreglar. Cambiar de framework habría movido el problema de lugar.
- **Rust (`lightningcss`) no entra**: medido con el mismo código de entrada, sale
  0,3 % peor que el minificador de fábrica.
- **WebAssembly no hace falta**: Filament ya redimensiona las imágenes en el
  navegador, con cero kilobytes extra.
- **`filament-shield` se queda en 4.2**: la 4.3 renombra todos los permisos, que
  son filas ya asignadas a personas en sistemas en producción.
