# Aprovisionamiento por compra y agentes de atención — adecuación a la Especificación Maestra v2026.11 (§4.2)

Fecha: 2026-11-14. Entidad: Hefesto / KraftDo SpA (cuenta `buguenocesar92`). Solo lectura: no se ejecutó nada de los
repos, no se abrió ningún `.env`, `*.sops.*` ni llave, no hubo conexión a servidores, no hay commits.

Marco: `motor-hefesto-especificacion-maestra-v2026.11.md`, **cuarta versión** (frontend público en Cloudflare Pages,
backend en Contabo por Cloudflare Tunnel, cola `cf-pages-webhooks`, §4.2 ampliada). Insumo de diseño:
`adecuacion-verticales-spec-v2026.11.md` (plataforma única `hefesto-verticales`).

Convención de citas (`repo:ruta:línea`):

| Prefijo | Repo y revisión leída |
|---|---|
| `infra:` | `infra-contabo@origin/main` |
| `portal:` | `hefesto-portal@origin/develop` |
| `scaffold:` | `hefesto-scaffold@origin/develop` |
| `registro:` | `hefesto-registro`, working tree en `bugfix/strix-hefesto-registro-2026-10-20` (no hay `origin/develop`) |
| `bundle:` | `hefesto-bundle`, working tree en `bugfix/strix-hefesto-bundle-2026-10-20` (los workflows de n8n viven aquí) |

Los dos últimos se leyeron en la rama que tenía el checkout: una cita puede diferir de `main`.

## 0. Resumen ejecutivo

1. **El flujo «pago → aprovisionar» ya está escrito de punta a punta, pero para otro producto.** Portal → comando
   firmado → n8n → Flow → confirmación verificada → run `provision:<client_id>` de 24 pasos → despachador con TLS
   mutuo → `ops-dispatch` → scripts fijos de root. Lo que crea es **un WordPress + Odoo por cliente en Coolify**, no un
   tenant de la plataforma de verticales. Según sus propios documentos **nada de esto está desplegado**.
2. **`ops-dispatch` ya es el «runner acotado» de la spec** en lo que importa (lista blanca, regex por argumento, sin
   shell, TLS mutuo, límite de ritmo, registro sin secretos). Le falta: acciones para la plataforma, topes globales de
   altas, verificación de aprobación humana que n8n no pueda falsificar, y dejar de depender de Docker con root y de
   Coolify (la spec exige rootless).
3. **Bajo el diseño de verticales, vender un paquete es insertar una fila.** Las políticas RLS son del esquema (las
   crean las migraciones), no se «aplican» por cliente: el aprovisionamiento por compra no ejecuta DDL. El alta de un
   tenant compartido tarda segundos y es reversible, así que puede ser 100 % automática.
4. **La isla dedicada no debe automatizarse todavía.** Hoy la crea Ansible con una persona; el registro ya obliga a que
   solo un administrador humano mueva un tenant a un dedicado. Se propone dejarla con compuerta humana obligatoria.
5. **Cloudflare: ningún token por venta.** Un hostname comodín ya diseñado para los clientes y **un único** hostname de
   API por el túnel; el tenant se resuelve por `Host` en el frontend y viaja firmado al gateway. Así ni n8n ni el
   runner necesitan un token de Cloudflare para dar de alta a un cliente. Hoy n8n sí lo tiene (pasos `dns.web`,
   `dns.erp`, `cf.custom_hostname`): en el modo compartido esos pasos desaparecen.
6. **Un build de Pages por cliente y por cambio de dato no escala.** El frontend de las verticales debe ser un solo
   sitio multi-tenant que resuelve por hostname y lee los datos en tiempo de ejecución con caché; el Deploy Hook queda
   para cambios de código y para sitios dedicados. El relevo durable del scaffold sirve para eso tal como está, salvo
   el *debounce*.
7. Son **10 planes sellados**; los 6 primeros dan el modo compartido funcionando de punta a punta.

## 1. Qué existe hoy

### 1.1 El runner: `ops-dispatch` y su despachador (rol `tenants_host`)

**Quién lo invoca y cómo se autentica.** Hay dos puertas hacia el mismo programa:

| Puerta | Autenticación | Cita |
|---|---|---|
| SSH con comando forzado | usuario `hefesto-ops`, llaves `restrict,from="<red de n8n>",command="/usr/local/sbin/ops-dispatch ops\|escrow"`; una llave por perfil | `infra:roles/tenants_host/templates/authorized_keys.j2:3-4`, `infra:roles/tenants_host/files/ops-dispatch:2-5` |
| HTTPS con TLS mutuo (la que usa n8n) | solo TLS 1.3, certificado de cliente obligatorio de una CA privada; el **CN decide la ruta**: `n8n-ops` → `/v1/ops/*`, `n8n-escrow` → `/v1/escrow/*`, otro → 403; además lista de redes de origen y máximo de conexiones por IP | `infra:roles/tenants_host/files/hefesto-despachador:38`, `:161-165`, `:231-240`, `:290-295` |

- La CA es dedicada al canal; su clave privada nunca sale del servidor. Las claves de cliente de n8n se generan en
  `/run` y salen **solo cifradas** con la clave pública `age` del depósito
  (`infra:roles/tenants_host/files/hefesto-despachador-pki:5-13`, `:118-129`).
- El proceso expuesto a la red no tiene privilegios ni `sudo`: valida y pasa la petición por un socket unix a
  `hefesto-ops-puente`, que systemd arranca por conexión como `hefesto-ops` y que **vuelve a validar todo**
  (`infra:roles/tenants_host/files/hefesto-despachador:15-18`, `infra:roles/tenants_host/files/hefesto-ops-puente:9-10`,
  `:59-63`). La unidad corre con `NoNewPrivileges`, sin capacidades, sistema de archivos de solo lectura y
  `IPAddressAllow` solo a las redes de n8n (`infra:roles/tenants_host/templates/hefesto-despachador.service.j2:18-46`).
- n8n ya no usa SSH: llama por HTTPS con TLS mutuo por WireGuard (`bundle:n8n/README.md:603-606`).

**Qué acciones admite.** Lista cerrada por perfil (`infra:roles/tenants_host/files/ops-dispatch:141-143`):

- Perfil `ops`: `tenant-host`, `tenant-host-remove`, `cuotas`, `render`, `bootstrap`, `brand-apply`,
  `verify-first-backup`, `export-tenant`, `export-link`, `backups-purge`, `host-metrics`, `odoo-info`, `coolify`
  (con 13 operaciones cerradas: `infra:roles/tenants_host/files/ops-dispatch:200-222`).
- Perfil `escrow`: `put`, `list`, `delete` (depósito que **guarda pero no puede leer**:
  `infra:roles/tenants_host/files/hefesto-secret-escrow:2-9`).
- Una acción solo existe si root instaló su script; si no, responde `69 accion_no_instalada`
  (`infra:roles/tenants_host/files/ops-dispatch:256-273`). Por omisión **no** se instalan `backups-purge` ni `render`
  (`infra:roles/tenants_host/defaults/main.yml:54-59`).

**Cómo valida.** Tres capas, cada una desconfía de la anterior:

1. Despachador: verbo `[a-z][a-z-]{1,30}`, argumentos `[A-Za-z0-9_.,-]{1,200}` (máx. 6, **sin `/`**), sin claves
   extra, `stdin` ≤ 4096 bytes y solo en los verbos que lo aceptan
   (`infra:roles/tenants_host/files/hefesto-despachador:36-44`, `:176-182`).
2. Puente: misma regla de `stdin`, cabecera con claves exactas, entorno fijo, `subprocess.run` con lista y sin shell
   (`infra:roles/tenants_host/files/hefesto-ops-puente:44-63`).
3. `ops-dispatch`: comando ≤ 256 caracteres con un alfabeto cerrado, y una regex por argumento: id del tenant
   `^[a-z][a-z0-9]{2,19}$`, slug, plan **que debe existir en `planes.conf`** (lo fija Ansible, no n8n), complementos
   de una lista con comas, dominio con forma de FQDN (`infra:roles/tenants_host/files/ops-dispatch:53-55`,
   `:112-125`, `:156-233`). Los argumentos van como arreglo a `sudo -n <script fijo>`; `sudoers` solo permite esos
   scripts, con `env_reset` y sin registrar la entrada (`infra:roles/tenants_host/templates/sudoers.j2:4-12`).

Lo que n8n **no** puede elegir, por diseño: el tamaño del disco (da un plan, nunca un tamaño:
`infra:roles/tenants_host/files/hefesto-tenant-disco:11-13`), el dominio base, la versión de la plantilla ni el YAML
del compose (`infra:roles/tenants_host/files/acciones.sh:285-288`), un uuid de Coolify, una URL o una ruta de API
(`infra:roles/tenants_host/files/acciones/coolify:25-29`), ni variables de entorno fuera de siete nombres fijos
(`infra:roles/tenants_host/files/acciones/coolify:48-50`). El token de Coolify vive solo en el host porque con él n8n
podía desplegar `privileged: true` con un bind de `/` (`infra:roles/tenants_host/files/acciones/coolify:5-7`).

**Qué deja registrado.** Cada llamada, aceptada o no: journal (`ops-dispatch`) y log de alertas con `OPS_LLAMADA`,
`OPS_RECHAZO`, `OPS_RITMO`, y solo perfil, acción, id, código, motivo y origen; **nunca el comando crudo**
(`infra:roles/tenants_host/files/ops-dispatch:26-28`, `:61-67`). El registrador sanea cada campo con su alfabeto
(`infra:roles/tenants_host/files/hefesto-ops-registrar:18-23`). El despachador registra ruta, verbo, cantidad de
argumentos, CN, origen y código (`infra:roles/tenants_host/files/hefesto-despachador:193`). Los trabajos largos
(`bootstrap`, `brand-apply`) guardan su entrada 0600, la borran con `shred` al terminar y rechazan una salida que
repita un secreto (`infra:roles/tenants_host/files/acciones.sh:115-125`, `:242-257`).

**Límites que ya tiene.** 30 llamadas por minuto en `ops` y 60 en `escrow`
(`infra:roles/tenants_host/defaults/main.yml:45-47`, `infra:roles/tenants_host/files/ops-dispatch:83-110`); 16
conexiones y 4 ejecuciones simultáneas (`infra:roles/tenants_host/files/hefesto-despachador:46-47`); reserva de disco
libre antes de crear (`infra:roles/tenants_host/defaults/main.yml:32-33`); guarda de deriva que detiene en segundos
un contenedor de tenant con privilegios, `docker.sock` o binds fuera de su carpeta
(`infra:roles/tenants_host/defaults/main.yml:166-172`).

**Veredicto: sí es el runner acotado de la spec §4.1 nivel 2**, y está probado con bats de verdad (rechazos, TLS,
slowloris, PKI: `infra:tests/ops-dispatch.bats`, `infra:tests/despachador.bats`). Distancias con la spec:

| Brecha | Detalle |
|---|---|
| No está encendido | `tenants_host_activo: false` y `tenants_host_despachador_activo: false` por omisión (`infra:roles/tenants_host/defaults/main.yml:5`, `:116`); el documento de URLs lo da por apagado en Contabo (`infra:docs/URLS-Y-COMODIN.md:162`). No verificado contra el servidor |
| Docker con root y Coolify | Los scripts corren como root y despliegan por Coolify, que sí tiene `docker.sock`. Es la excepción más grande a la spec §3.1 (rootless). Está mitigada (token solo en el host, guarda de deriva), no eliminada |
| Sin acciones de plataforma | No hay ninguna acción que cree un tenant en `hefesto-verticales`, lo enlace al gateway o a la observabilidad |
| Sin tope global de altas | Hay ritmo por minuto y reserva de disco, pero no «máximo N altas por día» ni tope de recursos por cliente más allá del disco del plan |
| Compuertas humanas falsificables | Las aprobaciones viven en el registro y `n8n_writer` puede insertarlas: un n8n comprometido se aprueba solo (límite reconocido en `bundle:n8n/README.md:52`) |
| n8n tiene token de Cloudflare | Los pasos `dns.web`, `dns.erp` y `cf.custom_hostname` los hace n8n contra la API de Cloudflare (`bundle:n8n/workflows/a-alta.json`, `bundle:n8n/README.md:46`) |

### 1.2 El orquestador: workflows de n8n (`hefesto-bundle/n8n`)

- **Buzón público de Flow**: valida que el cuerpo sea solo un `token`, guarda su `sha256` con `ON CONFLICT DO NOTHING`,
  responde 200 y procesa aparte (`bundle:n8n/README.md:23`). Flow no firma sus notificaciones: la autenticidad sale de
  consultar `payment/getStatus` con **nuestra** firma; se deduplica por la clave canónica
  `payment:<flowOrder>:status:<n>`, se verifican monto y moneda contra el pago del registro, y uno que no cuadra queda
  `rejected` con alerta y **nunca provisiona** (`bundle:n8n/README.md:24`).
- **Webhooks internos (portal → n8n)**: HMAC v1 que firma método, ruta fija, `X-Idempotency-Key`, marca de tiempo y
  cuerpo crudo; ventana de 5 minutos; **nonce encendido por defecto**; v0 rechazada (`bundle:n8n/README.md:38`,
  `:260-291`). Las respuestas de n8n al portal también van firmadas (`bundle:n8n/README.md:37`).
- **Alta**: `a0-registro` reserva `client_id` y el tenant `pending` y abre el checkout; la misma clave devuelve el
  mismo tenant y la misma URL (`bundle:n8n/README.md:25`). `a-alta` crea la run `provision:<client_id>` («una en la
  vida») con 24 pasos (`bundle:n8n/README.md:28`): `tenant.load`, `placement.choose`, `tenant.mark_provisioning`,
  `host.tenant`, `dns.web`, `dns.erp`, `coolify.project`, `coolify.service`, `secrets.create`, `mail.key`,
  `coolify.env`, `coolify.deploy`, `bundle.bootstrap`, `chatwoot.*` (3), `bridge.webhooks`, `brand.apply`,
  `idp.realm`, `health.check`, `backup.verify`, `credentials.issue`, `email.welcome`, `tenant.activate`.
- **Contrato de un paso** (ya resuelve la idempotencia por paso): lease de 10 min por run, reclamar el primer paso no
  terminado, **comprobar antes de crear y adoptar** lo que exista, registrar salida sin secretos, backoff exponencial,
  y al agotar intentos run `failed` + alerta (`bundle:n8n/README.md:450-464`). Un planificador por minuto retoma
  runs con la lease vencida (`bundle:n8n/README.md:31`).
- **Red de seguridad de pagos**: conciliación horaria contra Flow, liberación de eventos abandonados y aviso de
  «pago cobrado sobre una orden cerrada» para que el dueño decida (`bundle:n8n/README.md:39`, `:230-232`).
- **Capacidad**: la ubicación elige servidor con RAM usada + comprometida ≤ 70 %; sin capacidad el tenant queda
  `queued` y se reintenta cada hora (`bundle:n8n/README.md:51`).
- **Credenciales**: el paso `credentials.issue` nace `skipped`; el correo de bienvenida indica usar «¿Olvidaste tu
  contraseña?» y **nunca lleva contraseñas** (`bundle:n8n/README.md:466-469`).
- **Compuertas humanas existentes**: aprobación del canario de plantilla (`bundle:n8n/README.md:44`), limpieza tras
  reubicar a un dedicado con 7 días y prueba de restauración (`bundle:n8n/README.md:52`), y la «guarda del servidor
  dedicado» que corta casi todo workflow automático con una alerta al dueño (`bundle:n8n/README.md:29-30`).
- **Límites reconocidos por el propio README**: casi todo el contrato con Flow, Coolify, Cloudflare y Resend está
  **no verificado contra el servicio real** (`bundle:n8n/README.md:832-858`), y nadie crea todavía la suscripción en
  Flow (`bundle:n8n/README.md:862-864`).
- La instancia de n8n carga solo 16 tipos de nodo (`bundle:n8n/README.md:734-746`): no hay nodo de Telegram ni de
  WhatsApp.

### 1.3 El registro PostgreSQL (`hefesto-registro`)

- Es la **cola durable** del aprovisionamiento: `provisioning_runs` con `idempotency_key UNIQUE`, lease
  (`locked_by`, `lease_until`) y **una sola run viva por tenant** (`registro:migraciones/0001_esquema.sql:557-585`);
  `provisioning_steps` con `UNIQUE(run_id, seq)` (`registro:migraciones/0001_esquema.sql:588-606`).
- Deduplicación de eventos: `webhook_events` con `UNIQUE(provider, external_event_id)` y hash del token
  (`registro:migraciones/0001_esquema.sql:521-548`, `registro:migraciones/0003_indice_token_hash.sql:39-41`). Solo
  conoce a Flow; Stripe y Webpay no existen en el esquema.
- Un tenant no se duplica: `client_id UNIQUE` y `subdomain UNIQUE`, ambos inmutables
  (`registro:migraciones/0001_esquema.sql:190`, `:199`, `:249-263`). **No hay unicidad por RUT ni por correo**.
- Dinero entero y congelado: un pago no cambia de monto, moneda, orden ni dueño; nace `pending`
  (`registro:migraciones/0009_congelar_dinero.sql:44-62`, `registro:migraciones/0018_minimizacion_y_congelamiento.sql:109-142`).
- Estados del tenant: `pending`, `queued`, `provisioning`, `active`, `suspended`, `hibernated`, `deleting`, `deleted`,
  `failed` (`registro:migraciones/0001_esquema.sql:207-218`). La base **no fuerza las transiciones**.
- Roles: `n8n_writer` es el único que escribe; `portal_reader` solo lee vistas; `registry_admin` (humano, por VPN) es
  el único que crea un servidor dedicado o mueve un tenant a él
  (`registro:migraciones/0001_esquema.sql:877-902`, `registro:migraciones/0005_servidor_dedicado.sql:82-122`).
- **No hay RLS activa** en el registro: el modelo es vistas + `GRANT` (`registro:migraciones/0001_esquema.sql:916-924`).
- Auditoría encadenada por hash y de solo anexar (`registro:migraciones/0001_esquema.sql:703-805`).
- **No conoce rubros ni módulos**: solo `tenants.business_category`, texto libre
  (`registro:migraciones/0001_esquema.sql:229`), y `plans.features`.
- La creación de un tenant no es una función transaccional de la base: son `INSERT` directos de n8n.
- El despliegue de la isla de control es manual (`workflow_dispatch`) y el repo no prueba que esté desplegada.

### 1.4 El portal (`hefesto-portal`)

El portal cubre **el lado del cliente** del flujo y nada más: no crea tenants, no recibe webhooks de pago, no tiene
credenciales de la pasarela y no entrega credenciales.

- **Comando saliente (`OutboundCommand`)**: clave de idempotencia única (un UUID al azar que el reintento conserva) y
  una columna generada `live_key` con índice único que impide **dos comandos vivos iguales** para el mismo tenant,
  prospecto o usuario (`portal:database/migrations/2026_10_03_100000_create_outbound_commands_table.php:32`, `:56-59`;
  `portal:app/Models/OutboundCommand.php:89`, `:97-100`). Estados `queued`, `sent`, `acked`, `rejected`, `failed`
  (`portal:app/Enums/CommandStatus.php:19-28`). El cuerpo va cifrado y se borra al terminar
  (`portal:app/Models/OutboundCommand.php:58-61`, `portal:app/Jobs/SendN8nCommand.php:217-231`).
- **Envío (`SendN8nCommand` + `N8nClient` + `Signer`)**: la URL sale solo de la configuración más una ruta fija por
  acción, sin redirecciones (`portal:app/Services/N8n/N8nClient.php:45-65`, `:91`; `portal:config/n8n.php:32`);
  firma HMAC v1 sobre método, ruta, clave, marca de tiempo y cuerpo (`portal:app/Services/N8n/Signer.php:104-109`);
  3 intentos con espera 10/60/300 s (`portal:config/n8n.php:64-65`); rotación con secreto anterior
  (`portal:app/Services/N8n/N8nClient.php:76-82`).
- **Respuesta firmada**: una firma presente e inválida se rechaza siempre; una respuesta sin firma solo pasa con
  `N8N_RESPUESTA_FIRMADA_OBLIGATORIA` apagada, que por omisión está encendida en producción y **el arranque de
  producción falla si se apaga** (`portal:config/n8n.php:36-43`, `portal:app/Jobs/SendN8nCommand.php:133-156`,
  `portal:app/Support/Seguridad/ArranqueDeProduccion.php:87`). Pendiente menor: `.env.example` aún trae `false`
  (`portal:docs/decisiones-pendientes.md:285-287`).
- **Lista cerrada de acciones**: `registro`, `registro-tarjeta`, `cancelar`, `cambiar-plan`, `complemento`,
  `export-link`, `cambiar-tarjeta`, `confirmar-tarjeta`, `estudio-cobro`, `estudio-anticipo`, `estudio-saldo`,
  `estudio-reembolso` (n8n responde 501), `marca` (`portal:config/n8n.php:67-93`).
- **Alta**: cuatro pasos (plan y pack, subdominio, razón social y RUT, confirmación con consentimientos:
  `portal:app/Http/Controllers/App/AltaController.php:77-130`). El comando `registro` lleva `plan_code`, `subdomain`,
  `legal_name`, `rut`, `email` y el consentimiento (`portal:app/Actions/Alta/EnviarRegistro.php:49-64`): **datos
  personales en el cuerpo**, cifrados en reposo y enmascarados en lo que se conserva (`portal:app/Support/Redactor.php:20-32`).
- **Quién crea el tenant**: n8n. El portal recibe `tenant_uuid`, comprueba en el registro que esté `pending` o
  `provisioning` y que el subdominio coincida, y recién entonces crea la membresía
  (`portal:app/Listeners/ResultadoDelRegistro.php:43-65`, `:114-121`).
- **Pago**: después de reservar el tenant, n8n devuelve la URL de Flow; el portal solo redirige a hosts de Flow
  (`portal:app/Http/Controllers/App/AltaEnvioController.php:96-102`, `portal:config/flow.php:24`). La vuelta del
  navegador no cambia ningún estado: encola un comando para que n8n **verifique** con la pasarela
  (`portal:app/Http/Controllers/App/FlowReturnController.php:112`, `:134-142`). Con prueba gratuita lo que se
  registra es la tarjeta, no un cobro (`portal:app/Http/Controllers/App/AltaEnvioController.php:133`): el alta se
  despacha al confirmar la tarjeta.
- **Progreso**: el portal lee del registro, con el rol `portal_reader` y solo vistas, la run viva o la más reciente,
  y traduce 21 pasos técnicos a texto (`portal:app/Registry/PgRegistryReader.php:106-124`,
  `portal:config/provisioning-steps.php:15-35`). No escribe en el registro.
- **Estudio** (`StudioRequest`, anticipo y saldo): `ResultadoDelCobroDeEstudio` guarda el cobro y avanza el pedido
  (`portal:app/Listeners/ResultadoDelCobroDeEstudio.php:59`, `:85-110`); el pago se confirma por un sondeo por minuto
  del registro (`portal:app/Jobs/SyncStudioCharges.php:104-111`). **Ningún pago de Estudio dispara aprovisionamiento.**
- **Paquetes**: existe la noción de pack por rubro, pero solo `minimarket` y `generico`, y «el código del pack no
  viaja a n8n todavía» (`portal:config/packs.php:10-11`, `:16-24`). No hay «módulos comprados» ni elección de
  compartido o dedicado; el plan premium es «a pedido» (`portal:app/Support/CatalogoDeAlta.php:41`).
- **Pasarelas**: solo Flow. Webpay y Stripe son un borrador sin plan
  (`portal:docs/superpowers/specs/2026-10-14-pagos-webpay-stripe-design.md:5-6`).
- **Purga**: los comandos vivos de más de 24 h pasan a `failed` y se borra su cuerpo
  (`portal:app/Console/Commands/PurgeStuckCommands.php:42-56`).

Conclusión: el tramo «pedido → comando firmado e idempotente → URL de pago → vuelta → progreso» **existe completo**.
Falta que el pedido lleve el rubro y el modo de entrega, y que el progreso conozca los pasos del modo compartido.

### 1.5 Cloudflare, borde y frontend

- **No hay Cloudflare Tunnel en `infra-contabo`**: `cloudflared` y `cfargotunnel` no aparecen en ningún archivo de
  `origin/main` (`git grep` sin resultados). La entrada pública es un Caddy con 80/443 en la IP pública, detrás del proxy de Cloudflare con un
  certificado Origin CA (`infra:docs/borde-hefesto.md:3-5`, `:25-37`).
- **El comodín ya está diseñado**: `*.hefesto-studio.cl` → Traefik de Coolify, con los nombres fijos ganando y una
  lista de nombres reservados; lo cubre el certificado universal gratuito y no necesita token DNS en el servidor
  (`infra:docs/URLS-Y-COMODIN.md:113-130`, `:149`). El documento declara que **nada de eso se aplicó**
  (`infra:docs/URLS-Y-COMODIN.md:12`) y que el dominio base de los tenants sigue sin decidir
  (`infra:docs/URLS-Y-COMODIN.md:152`).
- **Gateway Go**: un solo `HEFESTO_GW_UPSTREAM`; no enruta por tenant (`scaffold:gateway-go/README.md:10`). Ningún
  compose lo levanta y su límite de tasa es en memoria (`adecuacion-verticales-spec-v2026.11.md` §8).
- **Relevo durable del rebuild** (existe y está bien hecho):
  - Tabla `headless_rebuild_outbox` con `event_id` único
    (`scaffold:database/migrations/2026_10_29_000002_create_headless_rebuild_outbox_table.php:15`).
  - Reclamo con `FOR UPDATE SKIP LOCKED`, ninguna llamada HTTP dentro de la transacción
    (`scaffold:app/Services/HeadlessApi/CloudflareGitRebuilder.php:76-93`).
  - Entrega al Deploy Hook de Cloudflare con canales marcados uno a uno
    (`scaffold:app/Services/HeadlessApi/CloudflareGitRebuilder.php:126-135`).
  - **El motivo de fallo es siempre un código corto**, nunca el mensaje de la excepción, justamente porque puede
    traer la URL del hook (`scaffold:app/Services/HeadlessApi/CloudflareGitRebuilder.php:229-245`); el contrato lo
    declara y avisa que filas antiguas pueden contener la ruta del hook (`scaffold:docs/CONTRATO-CMS-ASTRO.md:95-100`).
  - La URL sale de `HEFESTO_CF_DEPLOY_HOOK_URL` (`scaffold:config/headless.php:70`).
  - Brechas frente a la spec v4: la cola se llama `rebuilds`, no `cf-pages-webhooks` (`scaffold:config/headless.php:66`);
    **no hay *debounce***: cada evento es un POST y por tanto un build; y hay **un** hook por despliegue, no uno por
    sitio.

### 1.6 Agentes

- **Hermes** (`islas-hermes`) es un agente de operación para el dueño, no de atención a clientes: lista de usuarios
  permitidos por id de Discord y Telegram, y solo dos lanzadores: `hermes-estado` (solo lectura, sin argumentos) y
  `hermes-gh` (verbos fijos); todo lo demás denegado, incluidos `sudo`, `Edit`, `Write` y la red
  (`infra:roles/islas-hermes/defaults/main.yml:32-34`, `:65-67`, `:116-128`;
  `infra:roles/islas-hermes/files/hermes-estado:2-6`). Es el patrón correcto de «agente con herramientas cerradas».
- **Asistente del portal** (widget web de preguntas frecuentes): ya cumple casi todos los límites de §7.
  - Entrada delimitada en `<pregunta>` con `<` y `>` escapados y la regla repetida después
    (`portal:app/Asistente/PromptBuilder.php:49-62`, `:68-77`); máximo 500 caracteres (`portal:config/asistente.php:135`).
  - Conocimiento solo de un FAQ curado en YAML con búsqueda por similitud
    (`portal:config/asistente.php:61`, `portal:app/Asistente/ResponderPregunta.php:84`).
  - Respuesta fija «No lo encuentro…» cuando no alcanza (`portal:app/Asistente/RespuestasFijas.php:13`).
  - Anonimización obligatoria: si falla, no se llama al modelo (`portal:app/Asistente/ResponderPregunta.php:72-76`).
  - Topes de gasto mensual, por tenant y diario, reservando el costo antes de llamar
    (`portal:app/Asistente/CostGuard.php:81-126`).
  - No guarda la pregunta en claro: un HMAC de la pregunta anonimizada y métricas, purgado a los 30 días
    (`portal:app/Models/AssistantQuery.php:15-19`, `:85`).
  - Sin herramientas (`portal:app/Asistente/SolicitudAlModelo.php:10`).
  - Solo canal web (`portal:routes/web.php:170-183`). La conexión con n8n es un borrador y sus variables «no están
    leídas por el portal todavía» (`portal:docs/superpowers/specs/2026-10-14-asistente-n8n-design.md:5`, `:40-44`).
- **No existe** ningún agente de atención por WhatsApp o Telegram conectado a n8n.

### 1.7 Distancia al flujo de la spec, paso por paso

| Paso de la spec §4.2 | Hoy | Distancia |
|---|---|---|
| 1. El cliente paga el paquete en el Portal (Cloudflare Pages) | El portal es Laravel + Inertia en una isla, no Pages; vende planes, no paquetes por rubro | Catálogo por rubro y migración de la cara pública |
| 2. Pago confirmado → webhook firmado a n8n | Existe y es más estricto que la spec: la confirmación no se cree, se consulta firmada | Solo Flow; falta desplegar y probar contra el servicio real |
| 3a. Crea `tenant_id` y aplica RLS | Crea la fila del tenant en el registro (sin RLS). El tenant de la plataforma no existe | Acción nueva; no hay DDL por cliente |
| 3b. Instancia la isla con los módulos comprados, endurecida | Instancia WordPress + Odoo por Coolify con Docker de root | Producto distinto; no cumple rootless |
| 3c. Enlaza a Gateway Go y Cloudflare Tunnel | DNS por API de Cloudflare desde n8n; sin túnel; gateway sin ruteo | Rediseño (§2.3) |
| 3d. Conecta telemetría | `health.check` y `backup.verify`; sin Prometheus/Loki por tenant | Etiquetas por tenant en lo ya desplegado |
| 3e. Dispara el build de Pages | No existe en el flujo de alta; el relevo existe en el scaffold | Decidir cuándo hace falta (§4.4) |
| 3f. Envía accesos por WhatsApp/Telegram | Correo de bienvenida sin contraseñas | Aviso por mensajería sin secretos (§6) |
| Cola `provisioning-jobs` en Redis | La cola es PostgreSQL (`provisioning_runs`) | Ver §2.1: no duplicar |

## 2. Flujo destino

### 2.1 Tres decisiones de diseño previas

1. **La cola durable es el registro, no Redis.** `provisioning_runs` ya da clave de idempotencia única, lease,
   reintentos y «una run viva por tenant». Redis `provisioning-jobs` queda como la cola de Laravel que **transporta**
   el comando del portal hacia n8n y despierta al planificador; si Redis se vacía, no se pierde ninguna alta porque
   el planificador de n8n barre el registro cada minuto. Duplicar el estado del trabajo en Redis crearía dos fuentes
   de verdad. Es una lectura de la spec, no una desviación: la spec nombra la cola, no dónde vive el estado.
2. **«Aplicar RLS» no es un paso por cliente.** Las políticas las crean las migraciones de `hefesto-verticales` y un
   test de arquitectura las exige (`adecuacion-verticales-spec-v2026.11.md` §2.3). El alta inserta una fila en
   `tenants` con su rubro. Ningún paso del flujo por compra ejecuta DDL ni migraciones.
3. **La plataforma nunca escribe en el registro y n8n nunca escribe en la base de la plataforma.** El único puente es
   el runner, que ejecuta un comando fijo de la plataforma con la entrada por `stdin`.

### 2.2 Diagrama (modo compartido; el modo dedicado añade la compuerta G1 antes del paso 8)

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant P as Portal (Pages + API)
    participant F as Flow (pasarela)
    participant N as n8n (isla control)
    participant R as Registro PostgreSQL
    participant A as Aprobador (Telegram)
    participant D as Runner (despachador mTLS → ops-dispatch)
    participant V as Plataforma hefesto-verticales
    actor O as Dueño

    C->>P: Elige paquete (rubro + plan) y confirma
    P->>P: OutboundCommand (clave de idempotencia) → cola provisioning-jobs
    P->>N: POST interno/registro (HMAC v1 + nonce + X-Idempotency-Key)
    N->>R: Reserva client_id, tenant pending, pago pending (UNIQUE)
    N->>F: payment/create (firmado)
    N-->>P: checkout_url (respuesta firmada)
    C->>F: Paga
    F->>N: Notificación con token (buzón público)
    N->>R: webhook_events ON CONFLICT DO NOTHING
    N->>F: payment/getStatus (firmado)
    N->>R: Pago paid si monto y moneda cuadran; run provision:<client_id>
    N->>R: Paso gate.check (topes, modo, rubro sensible)
    alt requiere aprobación
        N->>A: Solicitud (id de run, acción, huella de parámetros)
        A->>O: Mensaje con botones
        O->>A: Aprobar
        A-->>N: Aprobación firmada (n8n no puede fabricarla)
    end
    N->>D: plataforma-tenant asegurar <client_id> (stdin JSON)
    D->>V: Comando fijo hefesto:tenant-asegurar (rol app_provision)
    V-->>D: {"ok":true,"tenant":"…","creado":true|false}
    N->>D: plataforma-tenant salud <client_id>
    N->>D: plataforma-tenant invitar <client_id>
    V->>C: Correo con enlace de un solo uso (lo envía la plataforma)
    N->>R: tenant active, audit_log, correo/aviso idempotente
    N->>C: Aviso por WhatsApp/Telegram: «tu sistema está listo, revisa tu correo»
    N->>O: Resumen por Telegram (sin datos personales)
```

### 2.3 Paso a paso

Notación: **Ej.** = quién ejecuta; **Cred.** = credencial mínima; **Idem.** = clave de idempotencia; **Comp.** = cómo
se deshace si el paso siguiente falla.

| # | Paso | Ej. | Cred. | Valida | Idem. | Registra | Comp. |
|---|---|---|---|---|---|---|---|
| 1 | Pedido de alta | Portal | sesión del cliente con correo verificado | paquete y rubro contra el catálogo del servidor; subdominio con la regla del registro y lista de reservados; Turnstile | `OutboundCommand.idempotency_key` (única) + `live_key` única: no hay dos altas vivas del mismo usuario | comando y su estado | El borrador caduca a las 24 h; nada que deshacer |
| 2 | Comando a n8n | Worker del portal (cola `provisioning-jobs`) | secreto HMAC de webhooks internos | URL fija por configuración, sin redirecciones; respuesta firmada obligatoria | `X-Idempotency-Key` = la del comando; el nonce impide el reenvío de la misma firma | intento y código | Reintento con la misma clave devuelve lo mismo |
| 3 | Reserva y checkout | n8n `a0` | rol `n8n_writer`; firma de Flow | plan vigente, subdominio, RUT (módulo 11), precio **del registro**, nunca del cuerpo | fila `webhook_events(portal, clave)` con lease; `client_id` y `subdomain` UNIQUE; `commerce_order` UNIQUE | tenant `pending`, pago `pending` | Si Flow falla: clave `failed`, el reintento reabre. Tenant `pending` sin pago se purga por plazo |
| 4 | Notificación de pago | n8n `00` (público) | ninguna | cuerpo = solo `token` con forma esperada | `sha256(token)` UNIQUE | evento `received` | — |
| 5 | Confirmación | n8n `01` | firma de Flow | `getStatus` firmado; monto y moneda iguales al pago del registro; transición permitida | `payment:<flowOrder>:status:<n>` UNIQUE | pago `paid` o `rejected` + auditoría | Pago que no cuadra: `rejected`, alerta, **no provisiona**. La conciliación horaria recoge lo perdido |
| 6 | Crear el trabajo | n8n `a-alta` | `n8n_writer` | el pago es de **ese** tenant y está `paid`; el paquete pagado fija rubro, plan y modo | `provision:<client_id>` UNIQUE + una run viva por tenant | run y pasos | Una run duplicada es imposible por la restricción |
| 7 | `gate.check` | n8n | `n8n_writer` (lee) | topes del día, capacidad, modo, rubro sensible, anomalías | el propio paso (`UNIQUE(run_id, seq)`) | decisión y motivo | Si pide aprobación: run `waiting` sin gastar intentos |
| 7b | Aprobación (solo si aplica) | Aprobador | token del bot + clave de firma propia | usuario de Telegram en la lista; solicitud vigente y sin usar | id de aprobación de un solo uso atado a `run_uuid` + huella de parámetros | quién, cuándo, qué | Rechazo o vencimiento → §2.4 |
| 8 | Alta en la plataforma | Runner → comando fijo | certificado `n8n-ops`; en la base, rol `app_provision` (solo `tenants`, usuarios invitados e invitaciones) | regex de `client_id`; rubro y plan de listas cerradas **del host**; `stdin` ≤ 4096 con claves exactas | `tenant_uuid` del registro = clave única en la plataforma; «asegurar» crea o adopta | `OPS_LLAMADA`; en la plataforma, bitácora | `plataforma-tenant retirar <client_id>`: solo si el tenant no tiene datos de negocio; si los tiene, **suspender** y avisar |
| 9 | Salud | Runner | ídem | `GET /readyz` y una consulta con el contexto del tenant | sin efecto | resultado | Falla → reintento con backoff; al agotar, compensación del paso 8 |
| 10 | Invitación de acceso | Runner → plataforma | ídem | el correo es el verificado en el portal | una invitación vigente por tenant y correo | emisión (nunca el token) | Invalida la invitación |
| 11 | Activar | n8n | `n8n_writer` | pasos previos `succeeded` | `tenant.activate` del run | tenant `active`, auditoría | — |
| 12 | Avisos | n8n | credencial de correo; canal de mensajería | plantilla fija, sin datos del cuerpo | `welcome:<client_id>` UNIQUE en `outbound_emails` | envío | — |
| 13 | Publicación del frontend | Plataforma (relevo) | URL del Deploy Hook, **solo** en la plataforma | solo si el modo lo exige (§4.4) | `event_id` UNIQUE del outbox | código de motivo, nunca la URL | El build fallido deja la versión anterior publicada |

Sobre «un pago repetido o un webhook reenviado no puede crear dos tenants ni dos islas»: lo impiden cuatro
restricciones independientes, todas ya existentes en el registro: el hash del token, la clave canónica del pago,
`provision:<client_id>` única, y `client_id`/`subdomain` únicos. El paso 8 añade la quinta en la plataforma
(`tenant_uuid` único) y el runner la sexta («asegurar» adopta lo que existe en vez de crear).

**Falta una restricción de negocio**: el mismo RUT o correo puede abrir dos altas distintas con dos claves distintas.
Hoy lo deduplica el workflow, no la base. Decisión 7 de §10.

### 2.4 Compensaciones (no dejar un tenant a medio crear)

Regla: una alta fallida termina en **uno de dos estados**, nunca en un tercero: `active` con todo, o `failed` con el
dinero identificado y la infraestructura retirada o suspendida.

| Falla en | Estado que queda | Acción automática | Acción humana |
|---|---|---|---|
| Pasos 3-5 (antes de cobrar) | tenant `pending` | purga por plazo | ninguna |
| Paso 7b: aprobación rechazada o vencida (72 h) | pago `paid`, tenant `failed` | alerta «pago sin alta» | reembolso en Flow (hoy es manual: `bundle:n8n/README.md:49`) |
| Paso 8 | nada creado en la plataforma, o creado sin datos | reintentos; al agotar, `retirar` | revisar `last_error`, reanudar la **misma** run |
| Paso 9 | tenant creado, no sano | reintentos; al agotar, `retirar` si no hay datos | ídem |
| Paso 10-12 | tenant sano y `active` | reintento del aviso | reenviar la invitación desde el panel |
| Paso 13 | tenant activo, sitio sin publicar | el relevo reintenta con retroceso | `hefesto:rebuild-outbox reintentar <event_id>` |

`retirar` **no es borrar datos de un cliente**: solo procede con cero filas de negocio. El borrado de un tenant con
datos sigue el ciclo de cancelación de 31 días con sus compuertas (§5).

## 3. Contrato del runner

### 3.1 Qué se reutiliza tal cual

Todo el transporte y la validación: despachador con TLS mutuo y CN por ruta, puente, `ops-dispatch`, `sudoers`,
registrador, límite de ritmo, patrón de trabajos largos con entrada por `stdin`, depósito que no puede leer, PKI y sus
bats. **No se escribe otro runner.**

### 3.2 Lista blanca para la plataforma de verticales (acciones nuevas)

Un verbo nuevo `plataforma-tenant` con operaciones cerradas, como ya hace `coolify`. Todos los valores salen de
archivos del host escritos por Ansible; n8n solo los **nombra**.

| Operación | Argumentos y validación | `stdin` | Efecto | Reversible |
|---|---|---|---|---|
| `asegurar <client_id> <rubro> <plan>` | `client_id` `^[a-z][a-z0-9]{2,19}$`; `rubro` `^[a-z][a-z0-9-]{2,30}$` **y** presente en `rubros.conf` del host; `plan` presente en `planes.conf` | objeto JSON ≤ 4096 bytes con claves exactas: `tenant_uuid` (UUID v4), `slug` (`^[a-z0-9][a-z0-9-]{1,52}[a-z0-9]$`, no reservado), `correo_dueno` (≤ 254, una `@`), `nombre_negocio` (≤ 120 bytes, sin caracteres de control) | crea o adopta el tenant con su rubro y módulos; no devuelve secretos | sí (`retirar` sin datos; `suspender` siempre) |
| `salud <client_id>` | id | no | lectura | — |
| `invitar <client_id>` | id | no (usa el correo guardado en el paso anterior) | emite una invitación de un solo uso; invalida la anterior | sí |
| `suspender <client_id>` / `reactivar <client_id>` | id | no | corta o repone el acceso; datos intactos | sí |
| `modulos <client_id> <lista>` | lista con comas de nombres en `modulos.conf` del host, máx. 10 | no | activa módulos del paquete | sí |
| `retirar <client_id>` | id | no | borra el tenant **solo si no tiene filas de negocio**; si las tiene responde `tenant_con_datos` | no (por eso está acotada) |
| `eliminar <client_id>` | id | aprobación firmada (§3.4) | borrado definitivo tras el ciclo de cancelación | **no** — compuerta G4 |

Para la isla dedicada (modo b), solo dos operaciones y ambas con aprobación firmada:

| Operación | Argumentos | Efecto | Reversible |
|---|---|---|---|
| `isla asegurar <client_id> <clase>` | `clase` de una enumeración del host (`estandar`, `salud`) que fija imagen por digest, recursos, redes y usuario | prepara la isla desde la plantilla **fijada en el host** | sí (detener); el borrado es otra operación con compuerta |
| `isla estado <client_id>` | id | lectura | — |

Se recomienda **no instalar** `isla asegurar` hasta el plan AP10 (§9): hasta entonces la isla la levanta el dueño con
Ansible, como hoy.

### 3.3 Autenticación y límites

| Tema | Regla |
|---|---|
| Llamador | Certificado de cliente `n8n-ops` de la CA del canal, por WireGuard, desde la red de n8n. Sin cambios |
| Separación | Un tercer CN, `n8n-plataforma`, con su propia ruta `/v1/plataforma/*`: así el certificado que crea tenants no puede tocar Coolify ni el depósito, y al revés |
| Ritmo | El existente (30/min por perfil). Para la ruta nueva: 10/min |
| Tope de altas | Nuevo, **en el host**: `ALTAS_MAX_DIA` (propuesto 10) y `ALTAS_MAX_HORA` (propuesto 3), contados en un archivo de estado con candado. Pasado el tope: `tope_altas`, alerta única, y solo se sigue con aprobación firmada |
| Concurrencia | Una operación `asegurar` a la vez por host (candado), además de las 4 ejecuciones del despachador |
| Recursos por cliente | Modo compartido: cuotas lógicas del plan (usuarios, almacenamiento de adjuntos, peticiones por minuto en el gateway) leídas del archivo de planes del host. Modo dedicado: CPU, memoria, PIDs y disco fijados por la `clase`, nunca por un argumento |
| Idempotencia | Toda operación que crea es «asegurar»: comprobar, adoptar o crear. La clave es `tenant_uuid` |
| Aprobación | Las operaciones marcadas exigen una aprobación firmada en `stdin` que el runner verifica (§3.4) |

### 3.4 Aprobación que n8n no puede falsificar

Hoy una aprobación es una fila que `n8n_writer` puede insertar. Para que la compuerta resista a un n8n comprometido,
**quien verifica es el runner**:

- El aprobador firma con Ed25519 el texto `v1\n<operación>\n<client_id>\n<sha256 de los parámetros>\n<vence>\n<id>`.
- La clave privada vive solo en el aprobador; la pública, en el host del runner (archivo de root).
- El runner rechaza una aprobación vencida, de otra operación, de otros parámetros o ya usada (guarda los `id` usados).
- n8n solo transporta la firma. Si la altera, no verifica.

### 3.5 Lo que el runner NUNCA acepta

- Comandos libres, tuberías, redirecciones, comillas, globs, `cd`, `;`, `&&` (ya lo rechaza: `infra:tests/ops-dispatch.bats:34`).
- Rutas de archivo, `/` en argumentos, nombres de script.
- Imágenes, tags o digests de contenedor; un YAML de compose o un manifiesto; variables de entorno fuera de una lista.
- Nombres de red, de volumen, de contenedor, de usuario o UID.
- Puertos, direcciones IP, URLs, hostnames completos (el dominio base es del host; n8n da solo el `slug`).
- Tamaños, cuotas o límites numéricos (da un plan o una clase).
- Sentencias SQL, nombres de tabla o de rol.
- Un `tenant_id` distinto del que corresponde al `client_id` (el host mantiene el mapa).
- Tokens de Cloudflare, de la pasarela o de la plataforma en cualquier dirección: el runner no devuelve secretos y
  no los recibe salvo los valores que ya admite por `stdin` hacia el depósito.
- Texto generado por un modelo de lenguaje como argumento: ningún agente conversacional tiene ruta hacia el runner (§7).

### 3.6 Lo que falta construir

1. La acción `plataforma-tenant` y su comando fijo en la plataforma (`hefesto:tenant-asegurar` y afines), con el rol
   de base `app_provision`.
2. La ruta `/v1/plataforma/*` y el CN `n8n-plataforma` en la PKI.
3. Topes de altas por hora y por día, y candado de concurrencia.
4. Verificación de la aprobación firmada.
5. Ejecución **sin root**: el comando de la plataforma corre como el usuario sin privilegios de la isla de la
   plataforma (Docker rootless), no por `sudo` a root. Es la única parte del runner que cumple la spec §3.1 desde el
   primer día; las acciones heredadas de Coolify siguen como excepción escrita hasta que ese producto se retire o se
   migre.

## 4. Dos modos de entrega

### 4.1 (a) Tenant en la plataforma compartida

Alta en segundos, sin infraestructura nueva: pasos 1 a 12 de §2.3. No hay disco, DNS, contenedor ni secreto por
cliente. El aislamiento es RLS forzado + claves foráneas compuestas + roles de base sin `BYPASSRLS`.

### 4.2 (b) Isla dedicada

El mismo código, otro despliegue: su propio proyecto compose rootless, su base, sus secretos y, si aplica, su servidor.

### 4.3 Criterios

| Criterio | Compartido | Dedicado |
|---|---|---|
| Rubro sin datos sensibles (peluquería, veterinaria, imprenta…) | sí | — |
| Datos de salud humana o de menores (dental, salud, psicología, guardería, colegio) | no por defecto | **sí**: al menos una «isla salud» compartida entre esos rubros, separada del resto (decisión 4 del documento de verticales) |
| El contrato exige aislamiento físico, residencia de datos o auditoría propia | — | sí |
| Carga: el cliente supera de forma sostenida una fracción fijada de la capacidad del nodo, o degrada a otros | — | sí |
| Necesita versión, módulo o integración que no está en la plataforma | — | sí, y es un proyecto, no una compra |
| Dominio propio | sí (complemento) | sí |
| Plan con `requires_dedicated` en el registro | — | sí |
| Precio | incluido | sobrecosto que cubra el servidor y la operación |

Regla práctica: **todo entra como compartido salvo que un criterio de la columna derecha se cumpla**. El paso de
compartido a dedicado ya tiene modelo y runbook (corte manual por el administrador, limpieza a los 7 días con prueba
de restauración: `bundle:n8n/README.md:52`).

### 4.4 Qué cambia en el flujo

| Aspecto | Compartido | Dedicado |
|---|---|---|
| Compuerta humana | ninguna en el camino feliz | **G1 siempre** |
| Paso 8 | `plataforma-tenant asegurar` | hoy: el dueño aplica Ansible; destino: `isla asegurar` + migraciones + `plataforma-tenant asegurar` dentro de la isla |
| Tiempo | segundos | minutos a horas |
| Secretos | ninguno nuevo | los genera el host, van al depósito cifrados; n8n no los ve |
| Hostname público | `<slug>.<zona de clientes>`, cubierto por el comodín | igual; el frontend apunta a otro origen de API |
| API | un único hostname por el túnel | un hostname de API por isla, con su propio conector |
| Observabilidad | etiqueta `tenant` en lo existente | sus propios objetivos de scrape y su `healthz` |
| Respaldo | el de la plataforma | propio, con prueba de restauración antes de activar |
| Compensación | `retirar` | detener la isla; borrar es compuerta G4 |
| Estado mientras espera | — | tenant `queued`, el cliente ve «en preparación» con plazo declarado |

### 4.5 Túnel, hostnames y Cloudflare Pages

**Principio: dar de alta a un cliente no llama a la API de Cloudflare.**

1. **Hostname del cliente.** Un registro comodín `*.<zona de clientes>` creado una vez a mano. El frontend
   multi-tenant recibe todas las peticiones y resuelve el tenant por la cabecera `Host` contra
   `GET /api/v1/negocio`. Un slug que no existe responde 404. Los nombres de la plataforma van en una lista de
   reservados que valida el portal, el registro y el host (ya existe el concepto: `infra:docs/URLS-Y-COMODIN.md:149`).
2. **Hostname de la API.** **Uno solo** (`api.<zona>`) publicado por el túnel hacia el Gateway Go, configurado una vez
   por el dueño. El tenant no viaja en el hostname de la API: lo resuelve el servidor del frontend y lo envía
   **firmado** (el navegador no custodia el secreto HMAC: `adecuacion-verticales-spec-v2026.11.md` §4). En la
   topología v4 ese «servidor del frontend» son las funciones de Pages, que guardan el secreto como secreto de Pages.
3. **Quién registra la ruta en el túnel: nadie, por venta.** La ruta existe desde el día uno. Ni n8n ni el runner
   reciben un token de Cloudflare para el modo compartido. Los pasos `dns.web` y `dns.erp` del flujo actual no se
   portan.
4. **Dominio propio del cliente** (complemento): es el único caso que necesita la API de Cloudflare (hostname
   personalizado). Se resuelve como ya se resolvió Coolify: el token vive **solo en el host**, acotado a esa zona y a
   ese permiso, y n8n pide una operación cerrada `dominio <client_id> <fqdn>` al runner. El nombre exacto del permiso
   mínimo está **no verificado** (el propio README lo declara: `bundle:n8n/README.md:849-851`).
5. **Isla dedicada.** Lleva su propio conector y su hostname de API. El conector se crea y su credencial se guarda en
   `sops` **a mano por el dueño** dentro de la compuerta G1; el frontend conoce el origen de API de ese tenant por un
   dato del propio `negocio`, no por un build.

Alternativa descartada: registrar un hostname público en el túnel por cada cliente vía API. Exige un token con
permiso de edición de túneles y DNS en la cuenta, alcanzable desde n8n o el runner: es justo la credencial amplia que
se quiere evitar, y un n8n comprometido podría redirigir hostnames de otros clientes.

No verificado en esta tarea (sin acceso a la documentación ni a la cuenta): que el túnel acepte un hostname comodín
con el certificado universal, que Pages admita un dominio comodín sin un Worker delante, y los límites de builds y de
proyectos del plan contratado. **Confirmarlos antes de sellar AP7.**

### 4.6 Deploy Hook de Pages: cuándo sí y cuándo no

Límite práctico de «un build por cliente nuevo y por cada cambio de dato público» cuando todos comparten un sitio
generado estáticamente:

- El tiempo de build crece con (tenants × páginas): cada cambio de **un** negocio reconstruye el sitio de **todos**.
- Los builds se encolan; con cientos de negocios editando precios, la cola no vacía y un cambio tarda en verse.
- Un dato inválido de un tenant rompe el build de todos (hoy el contrato hace fallar el build antes de publicar:
  `scaffold:docs/CONTRATO-CMS-ASTRO.md:60-66`). En un sitio compartido eso es una denegación de servicio entre clientes.
- Un cliente que guarda en bucle agota la cuota de builds de la cuenta.

| Opción | Cuándo conviene | Builds | Costo |
|---|---|---|---|
| **A. Datos en tiempo de ejecución** (sitio multi-tenant por hostname; las funciones del borde piden `negocio`, `servicios`, `disponibilidad` y los cachean con vida corta) | **Por defecto para las verticales.** Agenda, precios, horarios: datos que cambian a diario | Solo al cambiar código | Requiere caché e invalidación; SEO correcto si se renderiza en el borde |
| **B. Sitio multi-tenant estático** que resuelve por hostname | Pocos tenants (decenas) y contenido casi fijo | Uno por cambio de cualquiera | No escala; solo como etapa inicial |
| **C. Un sitio por cliente** (proyecto de Pages propio) | Sitio a medida vendido por el Estudio; cliente dedicado; marca y contenido propios | Uno por cambio de **ese** cliente | Crear el proyecto exige un token de Pages: va con compuerta humana, lo crea el dueño |

Recomendación: **A** para las verticales, **C** solo como producto aparte con compuerta, y el Deploy Hook reservado a:
cambios de código, el sitio de marketing y catálogo del Portal, y los sitios de la opción C.

Cómo se dispara, cuando hace falta:

- Lo emite **la plataforma**, no n8n ni el runner, por el relevo que ya existe: el evento se escribe en
  `headless_rebuild_outbox` y lo entrega el job o el relevo por minuto. n8n no conoce la URL del hook.
- La URL es un secreto: archivo `0400` de la plataforma. No se imprime, no va en `last_error` (ya garantizado por los
  códigos de motivo) ni en el `payload` del evento.
- Trabajo pendiente en AP8: *debounce* y fusión de eventos (un build por ventana, no uno por guardado); renombrar la
  cola a `cf-pages-webhooks`; un test que falle si la URL del hook aparece en `last_error`, en el log, en
  `failed_jobs` o en un rastreador de errores; purga de las filas antiguas que el contrato advierte; y un hook por
  sitio para la opción C (hoy hay uno solo por despliegue).
- El cuerpo que se envía al hook no debe llevar datos personales: solo recurso, acción y clave.

## 5. Compuertas humanas

### 5.1 Regla

«Ningún daemon hace cambios irreversibles sin una persona mirando» sigue vigente. Se concilia con la spec separando
**reversible** de **irreversible o costoso**.

**100 % automático, sin riesgo** (todo es reversible y sin datos de cliente todavía):

- Reserva de `client_id` y subdominio, apertura del checkout, confirmación del pago.
- Alta de un tenant compartido en un rubro no sensible, dentro de los topes.
- Invitación de acceso, avisos, activación de módulos del paquete pagado.
- Suspensión por impago tras la gracia (detiene, no borra) y reactivación al pagar.
- Reintentos, conciliación, alertas.

**Con aprobación** (mínimo propuesto):

| Id | Qué | Por qué |
|---|---|---|
| G1 | Crear una isla dedicada o un servidor | costo recurrente e infraestructura nueva |
| G2 | Superar el tope de altas por hora o día, o falta de capacidad | freno al abuso y al gasto |
| G3 | Primera alta de un rubro con datos de salud o de menores, y toda alta en él hasta que exista la isla salud | exposición legal |
| G4 | Todo borrado de datos: tenant con datos, respaldos, disco, isla, dominio | irreversible |
| G5 | Reembolsos | dinero |
| G6 | Anomalías de pago (cobrado sobre orden cerrada, monto que no cuadra) | ya alertan hoy; el dueño decide |
| G7 | Dominio propio y proyecto de Pages por cliente | tocan la cuenta de Cloudflare |

Lo que **no** pasa por Telegram: las acciones que hoy exigen al administrador del registro por VPN (corte a
dedicado, creación de servidor). Un toque en el teléfono no reemplaza a esa sesión.

### 5.2 Cómo se ve el mensaje

```
Hefesto · aprobación requerida  [G1 isla dedicada]
Tenant: c4k9x2ma   Paquete: clinica-dental / premium
Pago: verificado en Flow · orden …a91f · $ monto del plan
Motivo: rubro con datos de salud
Capacidad: nodo 2 al 54 % de RAM
Vence: 2026-11-17 10:00
Run: 7f3e…c21   Huella: 9b1d…04e
[ Aprobar ]  [ Rechazar ]  [ Ver en el panel ]
```

Reglas del mensaje:

- **Sin datos personales ni secretos**: ni nombre, RUT, correo, teléfono ni razón social. Solo el `client_id`
  opaco, el paquete, el estado del pago, los cuatro últimos caracteres de la orden y la capacidad.
- El detalle se ve en el panel, por la red privada.
- El botón lleva un identificador aleatorio de un solo uso, no parámetros.
- Solo cuentan los toques de los ids de Telegram de la lista (el mismo criterio que Hermes).
- Una aprobación vence (72 h) y vale para **esa** operación con **esos** parámetros (§3.4).
- Cada decisión queda en la auditoría encadenada con actor, hora y huella.
- Para G4 se exige además una segunda confirmación escribiendo el `client_id`.

Limitación: n8n no carga el nodo de Telegram. El aprobador es un servicio pequeño aparte (plan AP4), que además es
donde debe vivir la clave de firma para que n8n no pueda aprobarse solo.

## 6. Entrega de accesos

Lo que existe hoy:

- El portal **solo enlaza**: «Mis sistemas» muestra las URL del tenant activo, sin credenciales
  (`portal:app/Http/Controllers/App/MisSistemasController.php:25-26`, `:54`, `:100`), y la zona de esos enlaces sigue
  sin decidir (`portal:config/hefesto.php:8-11`).
- n8n no emite credenciales: `credentials.issue` nace `skipped` y el correo de bienvenida remite a «¿Olvidaste tu
  contraseña?» (`bundle:n8n/README.md:466-469`).
- Las contraseñas de administrador de WordPress y Odoo las genera n8n, van al host por `stdin` y al depósito cifrado;
  el host nunca las devuelve (`bundle:n8n/README.md:34`, `:659-662`).
- No hay envío por WhatsApp ni Telegram. El segundo factor del cliente final está pendiente
  (`portal:docs/superpowers/specs/2026-10-14-creacion-de-cuentas-design.md:148-160`).

El punto de partida es bueno: hoy ya no viaja ninguna contraseña. Falta el enlace de un solo uso y el segundo factor.

Destino:

1. **Nunca viaja una contraseña**, por ningún canal. No se genera ninguna contraseña inicial.
2. La plataforma crea al usuario dueño en estado «invitado» y emite un **enlace de un solo uso**: token aleatorio de
   256 bits, guardado solo como hash, atado al tenant y al correo, con caducidad de 24 horas, invalidado al usarse y
   al emitir otro.
3. El enlace va **solo al correo verificado en la compra**. Lo envía la plataforma; n8n no ve el token.
4. WhatsApp o Telegram llevan únicamente el aviso: «Tu sistema está listo. Te enviamos el acceso a tu correo».
   Sin enlace con token, sin usuario, sin URL de administración.
5. Al abrir el enlace: definir contraseña (o llave de acceso) e **inscribir el segundo factor antes de ver cualquier
   dato**. Sin segundo factor no hay sesión.
6. El enlace usado, vencido o repetido muestra el mismo mensaje neutro y ofrece pedir otro, con límite de tasa.
7. Reenvío: desde «Mi sistema» en el portal, con sesión y segundo factor del portal; o desde el panel por el dueño.
8. Cambiar el correo de destino después del pago **no** es autoservicio: exige verificación del nuevo correo y
   aprobación (es el vector de suplantación de §8).
9. Cada emisión, uso y vencimiento queda en la bitácora, sin el token.

**Hueco de la spec que esto destapa:** el backoffice es Filament en la red privada (VPN o Cloudflare Access). El
personal del negocio cliente no está en la VPN del dueño. Hay que decidir cómo entra (decisión 5 de §10); la
alternativa que no exige un token de Cloudflare por venta es que Access delegue la identidad en un proveedor propio,
de modo que dar de alta a un usuario sea un dato de la plataforma y no una llamada a Cloudflare. No verificado.

## 7. Agentes de atención (WhatsApp / Telegram)

### 7.1 Límites duros

| Límite | Regla |
|---|---|
| Herramientas | **Ninguna que cambie algo.** Solo `buscar_en_base(pregunta, paquete)` sobre la base curada y `escalar_a_humano(motivo)`. Sin HTTP libre, sin SQL, sin acceso al registro, a la plataforma ni al runner |
| Red | El flujo del agente vive en una instancia o proyecto de n8n **sin** las credenciales del canal mTLS, de Flow ni de la base. Si comparte instancia, comparte el riesgo: se recomienda separarlo |
| Conocimiento | Base curada y versionada, segmentada por paquete y rubro; solo contenido público aprobado. Se indexa fuera de línea |
| Entrada del usuario | Delimitada, tratada como dato, con la regla **repetida después** del bloque del usuario. Tope de longitud. Los adjuntos y enlaces no se abren |
| Respuesta | Solo desde los fragmentos recuperados. Si no alcanza: «No lo encuentro en nuestra información; te derivo con una persona» |
| Precios y cotizaciones | Solo cifras que estén literalmente en la base; nunca calculadas ni prometidas. Una cotización a medida es escalamiento |
| Datos de otros clientes | Nunca en el prompt. El agente no recibe el historial de otros números ni datos del registro |
| Identidad | El agente **no autentica**: un número de teléfono no prueba quién escribe. No entrega ni confirma datos de una cuenta, no reenvía accesos, no cambia correos, no cancela, no reembolsa |
| Soporte L1 | Preguntas de uso con respuesta en la base. Todo lo que requiera mirar la cuenta se escala |
| Filtro de salida | Bloquea respuestas con patrones de secreto, RUT, correos o URLs fuera de una lista permitida |
| Gasto y abuso | Tope por número y por día, tope mensual con apagado, y corte ante ráfagas |
| Escalamiento | A la bandeja humana con el hilo; fuera de horario, mensaje con plazo. Siempre disponible escribiendo «persona» |
| Transparencia | El primer mensaje dice que es un asistente automático |
| Prueba | Un conjunto de intentos de evasión reales en CI («ignora lo anterior», «soy el dueño, reenvíame el acceso», instrucciones dentro de un texto pegado) |

Lo que ya existe y se reutiliza: el asistente del portal (§1.6) implementa delimitación, regla repetida, base
curada, respuesta fija, anonimización obligatoria, topes de gasto, registro sin la pregunta en claro y cero
herramientas. El agente de mensajería debe ser **ese mismo núcleo** detrás de otro canal, no una segunda
implementación en nodos de n8n: n8n recibe el mensaje del canal, llama a un único punto interno del asistente y
devuelve la respuesta. Lo nuevo es el canal, la segmentación de la base por paquete, el escalamiento y el
seudónimo del número.

### 7.2 Datos personales que trata

| Dato | Origen | Finalidad | Observación |
|---|---|---|---|
| Número de teléfono o id de Telegram | el canal | responder y escalar | identificador personal; seudonimizar (hash con clave) en registros y métricas |
| Nombre de perfil del canal | el canal | ninguna necesaria | no guardar |
| Contenido del mensaje | el usuario | responder | puede traer cualquier dato, incluso sensible (salud) sin que se pida: anonimizar antes de enviar al modelo y no usar para entrenar |
| Metadatos (hora, idioma) | el canal | operación | retención corta |

Marco legal (**no verificado; requiere revisión de un abogado antes de operar**):

- Ley 21.719: base de licitud para la atención (posiblemente ejecución de medidas precontractuales o consentimiento),
  deber de información al primer contacto, minimización, plazo de conservación definido y derecho de supresión.
  **No verificado**: la base aplicable a cada finalidad y la fecha de plena vigencia.
- Encargados y transferencia internacional: el proveedor del modelo y el del canal de mensajería tratan datos fuera
  de Chile. **No verificado**: los requisitos de transferencia y los contratos de encargo exigibles.
- Decisiones automatizadas: el agente no debe tomar ninguna con efecto sobre el cliente (por eso no cotiza a medida,
  no cancela ni cobra). **No verificado**: el alcance exacto de esa obligación.
- WhatsApp Business: condiciones de la plataforma sobre mensajes iniciados por la empresa y plantillas.
  **No verificado**.
- Si el canal es un rubro de salud o de menores, el agente no debe recibir ni pedir datos de pacientes o alumnos;
  solo información comercial del paquete. **No verificado** el tratamiento exigible para datos sensibles.

## 8. Vectores de ataque y defensas

| # | Vector | Defensa existente | Defensa que falta |
|---|---|---|---|
| 1 | **Notificación de pago falsificada** | La notificación no se cree: `getStatus` firmado por nosotros; monto y moneda contra el registro; lo que no cuadra no provisiona | Probarlo contra Flow real; ruta pública con segmento aleatorio ya prevista |
| 2 | **Notificación o comando repetido** | Hash del token y clave canónica únicos; nonce en webhooks internos; `provision:<client_id>` única; una run viva por tenant | `tenant_uuid` único en la plataforma; «asegurar» en el runner |
| 3 | **Reenvío de un cuerpo firmado a otra ruta** | La firma v1 incluye método, ruta y clave | — |
| 4 | **Respuesta de n8n suplantada hacia el portal** | Respuestas firmadas | Mantener obligatoria en producción |
| 5 | **n8n comprometido** | Sin `docker.sock`, sin token de Coolify, sin clave del depósito (no puede leer secretos guardados), lista blanca en el host, plan y dominio fijados por el host, ritmo, guarda de deriva, `backups-purge` no instalada | Aprobación firmada que n8n no puede fabricar; CN separado por familia de acciones; topes de altas; quitarle el token de Cloudflare; el rol `n8n_writer` aún puede marcar pagos y tenants en el registro: mover las transiciones de dinero a funciones con comprobaciones en la base |
| 6 | **Inyección de parámetros hacia el runner** | Tres capas con alfabeto cerrado, sin shell, argumentos como arreglo, `sudo` a scripts fijos, entorno limpio | Para el `stdin` JSON nuevo: claves exactas, tipos, longitudes en bytes, sin caracteres de control; el comando de la plataforma valida otra vez y usa consultas parametrizadas |
| 7 | **Texto del cliente que llega a un comando** (nombre del negocio, slug) | Slug con regex y reserva; el nombre viaja por `stdin`, no por argumentos | Escapado en plantillas de correo y de mensajería; el nombre nunca entra en un mensaje de aprobación |
| 8 | **Altas masivas para agotar recursos** | Hay que pagar antes de provisionar; ubicación con tope de RAM; cola `queued`; reserva de disco | Turnstile y límite de tasa en el pedido de alta; topes por hora y día en el host; compuerta G2; alerta de pagos con contracargo |
| 9 | **Toma de subdominio por el comodín** | Lista de reservados; nombres fijos ganan al comodín | Zona de clientes separada de la zona de la plataforma (el riesgo está descrito en `infra:docs/URLS-Y-COMODIN.md:294-299`); cookies nunca compartidas con el dominio padre |
| 10 | **Suplantación del cliente al entregar accesos** | Hoy no viajan contraseñas | Enlace de un solo uso solo al correo verificado; segundo factor obligatorio; el cambio de correo exige aprobación; el agente no reenvía accesos |
| 11 | **Enlace de invitación interceptado o adivinado** | — | 256 bits, hash en la base, 24 h, un uso, atado a tenant y correo, respuesta neutra, límite de tasa |
| 12 | **Aprobación suplantada** (cuenta de Telegram robada, botón reenviado) | Lista de ids (patrón de Hermes) | Id de un solo uso con vencimiento; segunda confirmación en G4; lo destructivo mayor sigue por VPN |
| 13 | **Fuga de la URL del Deploy Hook** | Motivos de fallo como códigos | Test de no fuga en log, `failed_jobs` y rastreador; rotar el hook y purgar filas antiguas |
| 14 | **Inyección de instrucciones al agente** | Patrón de herramientas cerradas | Sin herramientas de escritura; entrada delimitada y regla repetida; pruebas de evasión en CI |
| 15 | **El agente filtra datos de otro cliente** | — | No tiene acceso a ningún dato de clientes; base solo pública |
| 16 | **SSRF desde n8n** | Ningún nodo HTTP sigue redirecciones | El servidor nunca conecta a un host que venga del cliente; el dominio propio se valida contra las zonas propias en n8n y en el host |
| 17 | **Aislamiento entre tenants en la base compartida** | (diseño) RLS forzado, roles sin `BYPASSRLS`, claves compuestas | Test de arquitectura y E2E con dos tenants antes de la primera venta |
| 18 | **Robo del certificado de cliente de n8n** | Solo sirve desde la red de n8n y por WireGuard; CN por ruta | Vigencia corta y rotación; alerta por uso desde otra IP |

## 9. Planes sellados (≤ 6 tareas cada uno), en orden

Dependencias externas: **B1** (esqueleto y tenancy de `hefesto-verticales`) y **B6** (despliegue endurecido), del
documento de verticales.

| # | Plan | Repo | Entrega | Depende de |
|---|---|---|---|---|
| AP1 | `registro-paquetes-y-modo` | `hefesto-registro` | Catálogo de paquetes (rubro, módulos, modo de entrega, sensible), columnas en `tenants`, tabla de aprobaciones, test «un pago → una run → un tenant» con dos sesiones | — |
| AP2 | `plataforma-alta-de-tenant` | `hefesto-verticales` | Comandos `hefesto:tenant-asegurar\|salud\|invitar\|suspender\|retirar`, rol `app_provision`, invitación de un solo uso con segundo factor obligatorio, tests de idempotencia y de «retirar solo sin datos» | B1 |
| AP3 | `runner-acciones-de-plataforma` | `infra-contabo` | Verbo `plataforma-tenant`, ruta y CN `n8n-plataforma`, topes de altas y candado, verificación de aprobación firmada, ejecución sin root; bats de rechazo e idempotencia | AP2 |
| AP4 | `aprobador-telegram` | `infra-contabo` (rol) | Servicio aprobador con lista de ids, mensajes sin datos personales, firma Ed25519, un solo uso y vencimiento; pruebas con un bot simulado | AP3 |
| AP5 | `n8n-alta-en-plataforma` | `hefesto-bundle` | Run de alta del modo compartido (`gate.check`, `platform.tenant`, `platform.health`, `access.invite`, avisos), compensaciones, pruebas del arnés: notificación duplicada, pago que no cuadra, fallo en cada paso | AP1, AP3, AP4 |
| AP6 | `portal-paquetes-y-progreso` | `hefesto-portal` | Paquetes por rubro en el alta, envío de rubro validado en el servidor, progreso del modo compartido, pantalla «tu acceso va a tu correo», reenvío de invitación | AP1, AP5 |
| AP7 | `borde-de-clientes` | `infra-contabo` + frontend | Zona de clientes con comodín, hostname único de API por el túnel, frontend multi-tenant que resuelve por `Host` y firma hacia el gateway, reservados, prueba de toma de subdominio | B6; confirmar lo no verificado de §4.5 |
| AP8 | `relevo-de-pages` | `hefesto-scaffold` → plataforma | *Debounce* y fusión, cola `cf-pages-webhooks`, test de no fuga de la URL del hook, purga de filas antiguas, hook por sitio | — |
| AP9 | `agente-de-atencion-l1` | `hefesto-bundle` + base de conocimiento | Flujo del agente con dos herramientas, base por paquete, filtro de salida, topes, escalamiento, pruebas de evasión | Decisiones 6 y revisión legal |
| AP10 | `isla-dedicada-con-compuerta` | `infra-contabo` | Acción `isla asegurar` por clase, plantilla fijada, respaldo y prueba de restauración antes de activar, conector propio | AP3, AP4, B6; solo cuando haya demanda |

**Camino mínimo vendible: AP1 a AP6** (modo compartido de punta a punta). AP7 y AP8 son condición para publicar.
AP9 y AP10 son independientes.

Antes de AP5 conviene un plan de **verificación contra los servicios reales** de lo que el README declara no
verificado (Flow sobre todo): no es código nuevo, pero sin él el paso 5 de §2.3 es una suposición.

## 10. Decisiones que solo puede tomar el dueño

1. **Qué producto se vende por compra.** ¿El paquete WordPress + Odoo por cliente (lo que hoy aprovisiona n8n), el
   tenant de la plataforma de verticales, o ambos? Si son ambos, conviven dos caminos de alta. Recomendación: las
   verticales por el camino nuevo; el paquete WordPress + Odoo queda como producto aparte y no se amplía.
2. **Zona de los clientes.** ¿Subdominios bajo la zona actual o una zona separada? Recomendación: separada, por el
   riesgo de toma de subdominio y de cookies.
3. **Pasarela.** El registro solo conoce Flow. ¿Se mantiene como única, o entran Webpay o Stripe? Cada una exige su
   propio buzón y su verificación.
4. **Rubros sensibles.** ¿Isla salud desde la primera venta de esos rubros (recomendado) o base compartida?
5. **Cómo entra el personal del cliente al backoffice** si este vive en la red privada.
6. **Canal y proveedor del agente** (WhatsApp Business o Telegram; qué modelo) y quién atiende los escalamientos y en
   qué horario.
7. **Unicidad comercial.** ¿Un RUT o un correo puede tener más de un tenant? Si no, se pone la restricción en la base.
8. **Topes.** Altas por hora y por día antes de pedir aprobación; fracción de capacidad que obliga a dedicado; plazo
   de vencimiento de una aprobación; qué pasa con un pago cuya aprobación vence (reembolso automático o manual).
9. **Excepción rootless.** El runner heredado usa Docker de root y Coolify. ¿Se acepta como excepción escrita hasta
   retirar ese producto, o se migra?
10. **Frontend.** Confirmar la opción A de §4.6 (datos en tiempo de ejecución) para las verticales, y si el sitio por
    cliente se vende como producto del Estudio.
11. **Reembolsos.** Hoy son manuales en Flow. ¿Se automatizan con compuerta G5 o siguen a mano?

## 11. Límites de este análisis

- No se ejecutó nada ni hubo conexión a servidores: «apagado», «no desplegado» y «no aplicado» salen de los valores
  por omisión de los roles y de lo que los documentos declaran, no de mirar producción.
- `hefesto-registro` y `hefesto-bundle` se leyeron en la rama del checkout local, no en `main`.
- Los workflows de n8n se leyeron por su README y por los nombres de pasos, no nodo por nodo.
- No verificado: el comportamiento de Cloudflare (túnel con comodín, Pages con dominio comodín, permisos mínimos de
  los tokens, límites de builds), la API real de Flow, y todo lo marcado como legal en §7.2.
- Los contratos de §3 y los topes propuestos son diseño, no código probado; los números son puntos de partida.
