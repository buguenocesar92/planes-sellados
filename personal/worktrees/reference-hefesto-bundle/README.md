# hefesto-bundle

Plantilla del **bundle por tenant** de Hefesto (KraftDo SpA): WordPress + WooCommerce y Odoo 19 Community,
cada uno con su base de datos, en un compose aislado por cliente.

> **Nada de este repo es desplegable todavía.** No hay remoto, no hay acceso a servidores y ningún
> contenedor se ha levantado. Lo que existe es la primera rebanada: planes como datos, validación de
> identificadores y el render del compose de un tenant, todo con tests que corren sin red.

Diseño de origen (fuera de este repo): `~/Dev/prompts-contabo/serie/diseno-03-bundle/`
(`estructura-repo.md`, `compose-borrador.yml`, `planes-borrador.yml`), las reglas de `CLIENT_ID` y slug de
`diseno-04-n8n/esquema-registro.sql`, `diseno-14-integracion/INTEGRATION.md` y las decisiones aceptadas el
2026-09-30 en `DECISIONES-PARA-CESAR.md`.

## Para qué sirve

n8n (el orquestador) llama a `scripts/render.sh` con datos que salen del **registro de tenants**
(`CLIENT_ID`, `TENANT_SLUG`, plan y dominio). El script combina la plantilla con los topes del plan y entrega
un compose plano por tenant, sin secretos: las contraseñas quedan como `${VAR}` y las inyecta Coolify desde
sus variables de entorno (que vienen de SOPS + age). El estado de cada tenant (plan contratado, estado,
complementos, marca) vive **solo en el registro**, nunca en este repo.

## Estructura

```
hefesto-bundle/
├── Makefile                  # make test | test-n8n | lint | validar | render ID=… SLUG=… PLAN=… DOMINIO=… | ejemplo
├── .sops.yaml                # regla de tenants/<id>/secretos.sops.env; clave pública age de Hefesto (privada en Vaultwarden)
├── .gitleaks.toml            # extiende las reglas por defecto + clave secreta de age
├── .githooks/pre-commit      # gitleaks sobre lo staged + sin .env en claro + secretos.sops.env cifrado (make hooks)
├── plantilla/
│   ├── compose.base.yml      # WordPress + MariaDB, Odoo + Postgres (todos los planes)
│   └── x-seguridad.yml       # defaults de seguridad; test de deriva contra infra-contabo/servicio-seguro.yml
├── planes/
│   ├── planes.yml            # FUENTE ÚNICA de topes por plan (cpu, RAM, disco, usuarios, retención)
│   └── complementos.yml      # códigos = addons.code del registro (sin precios)
├── n8n/
│   ├── README.md             # licencia (uso interno), credenciales a crear a mano, importar/exportar, hallazgos,
│   │                         #   guarda del servidor dedicado (b, c, d, d1, g, h, 02 y zz-ejecutor: alerta a César y fin)
│   └── workflows/*.json      # workflows de n8n como código (prompt 4): sin credenciales, sin IA, sin Code nodes
├── scripts/
│   ├── lib/comun.sh          # validación de CLIENT_ID y TENANT_SLUG (la usan todos los scripts)
│   ├── lib/n8n-normalizar.jq # forma canónica de un workflow exportado (sin ids de credencial ni datos de ejecución)
│   ├── n8n-importar.sh       # importa n8n/workflows en una instancia docker (FLOW_WEBHOOK_SEGMENTO) [--publicar]
│   ├── n8n-exportar.sh       # exporta la instancia al repo en forma canónica; falla si hay algo con forma de secreto
│   ├── n8n-verificar-secretos.sh # credenciales solo por nombre, sin cabeceras de auth a mano, sin segmento real
│   ├── lib/planes.py         # lee y valida planes.yml / complementos.yml; exporta los topes de un plan
│   ├── validar-id.sh         # CLI: validar-id.sh client-id <id> | slug <slug>
│   ├── generar-id.sh         # CLIENT_ID nuevo: 'c' + 7 caracteres [a-z0-9] de /dev/urandom
│   ├── validar-pack.sh       # valida un pack: esquema, placeholders, datos personales, versión y topes del plan
│   ├── packs/aplicar.sh      # aplica un pack a WordPress, Odoo y Chatwoot de un tenant (dry-run, idempotente, --revertir)
│   ├── validar-planes.sh     # valida el esquema de los planes y complementos
│   ├── planes-a-sql.sh       # planes.yml + complementos.yml → SQL idempotente para plans y addons (stdout)
│   ├── render.sh             # render.sh <CLIENT_ID> <TENANT_SLUG> <PLAN> <DOMINIO> → salida/<id>/compose.yml
│   ├── ciclo/                # alta|suspender|reactivar|eliminar.sh manuales (dry-run por defecto) + lib/ por API
│   ├── bootstrap/            # wp.sh y odoo.sh: instalación de primera vez desde la acción bootstrap del host (stdin)
│   └── branding/             # aplicar-marca.sh (kit de marca, operador) + aplicar-host.sh (acción brand-apply) + lib/marca.py
├── packs/                    # packs por rubro como DATO (minimarket); ver packs/README.md
│   └── minimarket/           # wordpress/, odoo/, chatwoot/, whatsapp/, legal/ y pack.yml
├── tests/                    # bats: unit/ (ids, planes, SQL), render/ (+ golden), estaticos/, ciclo/, branding/ y packs/ (curl y wp falsos)
│   ├── golden/               # basico|intermedio|premium.yml (c7k2m9x / ferreteria-sur / hefesto.example) y planes.sql
│   └── n8n/                  # make test-n8n: n8n real + Postgres del registro + stubs (Flow, CF, Coolify, Chatwoot, Resend, despachador mTLS)
└── salida/                   # git-ignorado: composes renderizados en pruebas locales
```

Lo que el diseño prevé y todavía **no** existe: `tenants/<id>/secretos.sops.env` (y la clave age real),
`verificar-tenant.sh`, `cuotas.sh`, `scripts/acciones/`, tests de humo y `docs/`.

## Ciclo de vida manual (prompt 3 §5)

Procedimiento determinista y sin IA para los primeros clientes; después lo envuelve n8n (workflows a, b y d de
`diseno-04-n8n/workflows.md`). **Nunca se ha corrido contra un servicio real**: los tests usan un `curl` falso
(`tests/ciclo/stubs/curl`).

```bash
scripts/ciclo/alta.sh      --id c7k2m9x --slug ferreteria-sur --plan intermedio --dominio hefesto.example
scripts/ciclo/suspender.sh --id c7k2m9x
scripts/ciclo/reactivar.sh --id c7k2m9x
scripts/ciclo/eliminar.sh  --id c7k2m9x            # plan; para borrar: --ejecutar --confirmar c7k2m9x --cancelado-el AAAA-MM-DD
```

- **`--dry-run` es el defecto**: imprime el plan exacto de llamadas (método, URL y cuerpo, sin secretos) y no toca
  nada ni escribe archivos. `--ejecutar` actúa. Las entradas también se aceptan como `CLIENT_ID`, `TENANT_SLUG`,
  `PLAN`, `DOMINIO`; se validan con las mismas reglas de `scripts/lib/comun.sh`.
- **Idempotencia**: cada paso comprueba el estado externo antes de crear (DNS por nombre: mismo destino se adopta,
  otro destino **falla**; Coolify por nombre `hf-<id>`) y anota su avance en `salida/<id>/estado.json`, el sustituto
  local de `provisioning_steps` y `tenant_resources` (solo IDs, nunca secretos). Un fallo deja el paso `fallido`;
  correr el mismo comando retoma desde ahí. Un borrado con 404 cuenta como hecho.
- **Chatwoot compartido**: la cuenta se reconoce **solo** por el `account_id` guardado, nunca por nombre (el panel
  único puede renombrarla); si el id guardado ya no existe (404), el paso falla en vez de crear otra, y un 401
  («Non permissible resource»: la cuenta no la creó esta Platform App o el token cambió) también falla, nunca se
  toma por «no existe». Nunca se renombra (suspender/reactivar mandan solo `status`, `active|suspended`; otro valor
  da 500). Se crea un usuario administrador de integración por cuenta (el cliente no recibe administrador de cuenta,
  3-3) y su `access_token` va solo a `secretos.env`; si se pierde, `GET /users/{id}` lo devuelve y el alta lo
  recupera sin crear otro usuario. La Platform API **no llega** a la API de cuenta, así que con el token de
  integración el alta crea la bandeja web widget (`POST /api/v1/accounts/{id}/inboxes`, `website_url`
  `https://<slug>.<zona>`; una cuenta nueva nace sin bandejas y la marca la necesita) y guarda `chatwoot_inbox`.
  El `DELETE` de cuenta y de usuario responde 200 pero borra Sidekiq (`DeleteObjectJob`): `eliminar` sondea `GET`
  hasta 404 (`CICLO_CW_ESPERA_SEG`, defecto 120 s, cada `CICLO_CW_ESPERA_PASO_SEG`, defecto 5 s) y si no desaparece
  falla fuerte. Los topes `limits` de la cuenta se persisten pero **Chatwoot CE no los aplica**: el tope de agentes
  del plan es solo detectivo (contar `GET /agents` a diario y alertar; `investigacion.md` §d), no preventivo.
- **Secretos**: los tokens del operador solo entran por archivo (`CF_API_TOKEN_FILE`, `COOLIFY_TOKEN_FILE`,
  `CHATWOOT_PLATFORM_TOKEN_FILE`; 0600, si no se rechazan) y viajan a curl por stdin (`-K -`), nunca por argv. Las
  respuestas no se imprimen. Los secretos generados del tenant quedan en `salida/<id>/secretos.env` (0600,
  git-ignorado): cifrarlos con `sops encrypt --filename-override tenants/<id>/secretos.sops.env …` y borrarlos (el
  script imprime el comando). A Coolify solo van las claves que el compose espera.
- **eliminar** exige `--confirmar <CLIENT_ID>` idéntico y `--cancelado-el`; se niega antes del día 31 (C1). La purga
  de respaldos (`ops-dispatch backups-purge <id>`) y el retiro del host (`tenant-host … --tags
  tenants_host_remove`) solo se imprimen en esta rebanada, igual que `tenant-host` y `verify-first-backup` del alta.
- Configuración no secreta (solo en `--ejecutar`): `CF_ZONE_ID`, `CICLO_DESTINO_DNS` (CNAME del servidor),
  `COOLIFY_URL` (https), `COOLIFY_SERVER_UUID`, `COOLIFY_ENVIRONMENT` (defecto `production`), `CHATWOOT_URL`
  (https), `CICLO_CW_ESPERA_SEG` y `CICLO_CW_ESPERA_PASO_SEG` (espera al borrado asíncrono de Chatwoot). `SALIDA_DIR`
  cambia la raíz de `salida/`.
- Fuera de esta rebanada: `mail.key` (Resend; sin `RESEND_SMTP_KEY` el alta avisa), `bundle.bootstrap`, webhooks
  del puente, marca, healthchecks automáticos y credenciales de bienvenida (se listan como pasos manuales).

**Chatwoot: verificado** contra `chatwoot/chatwoot:v4.18.0-ce` desechable
(`prompts-contabo/serie/verificacion/chatwoot.md`, 2026-10-01): todas las rutas de la Platform API que usa el ciclo
(`POST/GET/PATCH/DELETE /accounts/{id}`, `POST/GET/DELETE /users/{id}`, `POST /accounts/{id}/account_users`,
idempotente), el alcance de los tokens (el de Platform App no sirve en la API de cuenta ni el del usuario en la
Platform API), el borrado asíncrono, el 401 de una cuenta ajena, la complejidad exigida a la contraseña (el alta
agrega el sufijo que la cumple), el efecto de `suspended` (la API de cuenta responde 401 «Account is suspended»;
login y `/profile` siguen en 200) y `GET/POST /api/v1/accounts/{id}/inboxes`. **Sin verificar**: el widget público y
la entrada de mensajes por canales con la cuenta suspendida, y el 402 de bandejas WhatsApp (#13422).

**Llamadas NO VERIFICADO** (aisladas en una función cada una en `scripts/ciclo/lib/`, para corregirlas sin tocar el
resto). Cloudflare (`GET/POST /zones/{id}/dns_records`, `DELETE …/{id}`, filtros `name.exact` y `comment.exact`)
y los verbos de Coolify no marcados abajo se leyeron en la documentación oficial el 2026-10-01 (a través de un
resumidor), pero **ninguna de esas llamadas se probó contra una instancia o cuenta real**. Específicamente sin
verificar:

| API | Llamada | Qué falta comprobar |
|---|---|---|
| Coolify | `GET /api/v1/projects`, `GET /api/v1/services` | forma de la respuesta (se asume arreglo de `{uuid, name}`) |
| Coolify | `POST /api/v1/services/{uuid}/start` como despliegue inicial | que despliegue un servicio creado con `instant_deploy=false` (alternativa: `GET /deploy?uuid=`) |
| Coolify | `DELETE /api/v1/projects/{uuid}` justo después de borrar el servicio | si falla mientras el borrado del servicio sigue en cola |
| Coolify | todas | granularidad del token y que la API esté habilitada con la IP en la lista blanca |

## Branding (prompt 6 §2)

`scripts/branding/aplicar-marca.sh <CLIENT_ID> [--dry-run | --vista-previa | --ejecutar] [--forzar]` aplica el
kit de marca de un tenant. Cero IA: llamadas deterministas. Dry-run por defecto.

**Kit** (`salida/<id>/marca/`; en producción se baja de R2 `brand/<id>/` antes de correr el script):
`logo.svg`, `logo.png`, `favicon.png` y `kit.json` con `display_name`, `primary_color` (`#RRGGBB`) y, opcionales,
`sender_name`, `secondary_color`, `text_color` (texto sobre el primario; defecto `#ffffff`). Equivalen a los
campos de `tenant_brand` del registro (mapa de campos del prompt 13).

**Flujo:** `--vista-previa` escribe `salida/<id>/vista-previa.html` (estático, sin scripts ni recursos externos) para
que el dueño lo apruebe; `--ejecutar` se niega si esa vista previa no es la del kit vigente (el hash va dentro del
HTML). Luego aplica y guarda el hash en `salida/<id>/marca.json` (0600): reaplicar el mismo kit no hace nada;
si el cliente cambia el kit hay que regenerar la vista previa y volver a ejecutar. `--forzar` reaplica igual.
Un fallo a medias se reanuda: solo se repiten los sistemas que no quedaron aplicados.

**Validación (siempre, también en dry-run):** SVG por lista blanca de elementos y atributos con `xml.etree`
(rechaza `<script>`, `<style>`, `<image>`, `<foreignObject>`, `<a>`, animaciones, manejadores `on*`, DOCTYPE/entidades,
instrucciones de procesamiento, `href`/`url()` que no sean `#id` interno, más de 256 KiB); PNG con firma y CRC
verificados, logo ≤ 1 MiB y 32..2048 px, favicon cuadrado ≤ 512 KiB y 32..1024 px; colores `#RRGGBB`; contraste
WCAG ≥ 4.5:1 de `text_color` sobre `primary_color`, calculado con la fórmula de luminancia relativa; enlaces
simbólicos rechazados. `kit.json` rechaza (error, no se ignora) cualquier dirección de remitente, RUT, razón social
o clave desconocida; los nombres no pueden llevar `@` (remitente), RUT, `<>` ni empezar con `-`.

**Qué escribe en cada sistema** (solo presentación; nada tributario ni de identidad):

| Sistema | Escribe | Nunca toca |
|---|---|---|
| WordPress (WP-CLI en el sidecar `hf-<id>-wp-cli`) | `blogname`, `custom_logo` y `site_icon` (PNG por `wp media import`, reutilizando el adjunto si es el mismo PNG), theme mods de Storefront (`storefront_accent_color`, `…button_background_color`, `…button_text_color`, `…header_background_color`, `…header_text_color`), `woocommerce_email_base_color`, `woocommerce_email_from_name` | `woocommerce_email_from_address` |
| Odoo 19 (JSON-2) | `res.company` `logo`, `primary_color`, `secondary_color`, `email_primary_color`, `email_secondary_color` | `name` (razón social), `email`, `vat`, `company_registry` |
| Chatwoot (Application API) | avatar y `channel[widget_color]` de la bandeja web widget | el nombre de la cuenta (es la llave de idempotencia `hf-<CLIENT_ID>`), la Platform API |

**Configuración** (no secreta, por variables; todo se valida antes de aplicar nada): `WP_CLI_CONTAINER` (defecto
`hf-<id>-wp-cli`: el sidecar del compose, `docker exec -i <c> wp …`; los PNG entran por stdin a su `/tmp` porque
`media import` lee rutas del contenedor), `WP_CLI_BIN` (opcional: un `wp` local o envoltorio con argumentos que lea
los archivos del kit en el host; reemplaza al sidecar), `WP_PATH`, `ODOO_URL`, `ODOO_COMPANY_ID`
(defecto 1), `CHATWOOT_URL` (siempre `https://host`, sin ruta ni credenciales), `CHATWOOT_INBOX_ID` (opcional: si
falta se usa `recursos.chatwoot_inbox` de `estado.json`, la bandeja que creó el alta, y si tampoco está se lista
`GET /inboxes` y se exige una sola web widget). Secretos solo por archivo 0600: `ODOO_API_KEY_FILE` y
`CHATWOOT_INTEGRATION_TOKEN_FILE` (si falta, se usa `CHATWOOT_INTEGRACION_TOKEN` de `salida/<id>/secretos.env`, que
dejó la alta). Se rechaza cualquier token por argumento; ninguna respuesta se imprime. Chatwoot se omite si
`estado.json` no tiene `recursos.chatwoot_account` (plan sin chat).

**Limitaciones (para no prometer de más):** es consistencia visual, **no marca blanca**. Los paneles de administración
de WordPress, Odoo y Chatwoot conservan su interfaz y su nombre: los colores de Odoo pintan informes y correos, no el
backend; el widget de Chatwoot admite un solo color (el secundario no se usa); WordPress y Odoo reciben el PNG (WordPress
bloquea SVG por defecto; en Odoo y Chatwoot no se verificó), el SVG solo se valida y se muestra en la vista previa.
Los theme mods son de Storefront: con otro tema son inocuos pero sin efecto. Los adjuntos de logos anteriores quedan
en la biblioteca de medios (no se borran). `wp media import` no es idempotente: el id y el sha256 de cada PNG
importado quedan en `marca.json` (`wp_adjuntos`) y se reutilizan mientras el adjunto exista. WordPress y Chatwoot
aceptan cualquier texto como color, así que el script vuelve a exigir `#RRGGBB` justo antes de mandarlo. Los correos conservan su dirección de remitente; solo cambia el nombre en
WooCommerce, y el remitente de Odoo (`mail.alias.domain` / `ir.mail_server.from_filter`) no se toca.

**Verificado contra instancias desechables** (`prompts-contabo/serie/verificacion/wordpress.md`, 2026-10-01): `wp
media import --porcelain` (imprime el id; no idempotente; rutas del contenedor), `wp theme mod set custom_logo` y los
cinco `storefront_*_color` con Storefront 4.6.2, `option update site_icon`, `woocommerce_email_base_color` y
`woocommerce_email_from_name` (la dirección queda intacta); en Odoo (`verificacion/odoo.md`) el cuerpo de `POST
/json/2/res.company/write` con `X-Odoo-Database`, y que `logo`, `primary_color`, `secondary_color`,
`email_primary_color` y `email_secondary_color` existan y sean escribibles sin el módulo `website` (al releer vuelven
tal cual; `logo` escribe también la imagen del partner de la compañía). Un error de Odoo trae el traceback en
`debug`: el script nunca imprime el cuerpo. En Chatwoot (`verificacion/chatwoot.md`, `chatwoot:v4.18.0-ce`): la
forma de `GET /api/v1/accounts/{id}/inboxes` (`payload[]` con `channel_type: "Channel::WebWidget"`), que `PATCH
…/inboxes/{id}` multipart con `avatar` y `channel[widget_color]` cambia `avatar_url` (URL de ActiveStorage bajo el
`FRONTEND_URL` de la instalación: en producción debe ser el dominio público) y el color, que Chatwoot **no valida**
el color (guarda `red`; por eso el script exige `#RRGGBB`) y que el token del usuario administrador de integración
alcanza esa bandeja (el de Platform App no). **Sin verificar contra instalaciones reales** (probado solo con stubs):
`wp post list --post_type=attachment --post__in=<id>` para reutilizar el adjunto; que el tema activo del tenant
sea Storefront; que Chatwoot acepte el PNG del kit como avatar en todos los tamaños que admite el validador; el
mínimo de 512 px que WordPress recomienda para `site_icon` (el script solo exige 32 px).
`INTEGRATION.md` (prompt 14) no existe en este repo: al crearse debe listar estas tres conexiones.

**Desde el host (acción `brand-apply`).** `scripts/branding/aplicar-host.sh <CLIENT_ID>` es la variante sin kit ni vista
previa que corre la acción `brand-apply` del host de tenants (infra-contabo, rol `tenants_host`) con la marca que n8n lee
de `tenant_brand` por stdin: nombre, colores y remitente en WordPress (WP-CLI del sidecar) y colores en Odoo
(`res.company` por la API JSON-2 desde el host, a la IP del contenedor en la red interna `hf-<id>-interno`, con la key
del usuario técnico `hefesto-host`, que solo lee y escribe `res.company`; la deja `bootstrap … odoo` en
`<odoo-conf>/hefesto-host.key`, root 0600, fuera del contenedor). Ya no por `odoo shell`, que cargaba los addons del
tenant dentro del trabajo de root. Un tenant inicializado antes de este cambio no tiene esa key: hay que volver a correr
`bootstrap <id> odoo` con `{}` (idempotente); mientras tanto la marca responde `marca_fallida` + `paso: odoo:credencial`.
El logo y el favicon **no**: viven en R2 y el host no tiene credencial de lectura; la respuesta los lista en `omitido`.

## Bootstrap (primera instalación, acción `bootstrap` del host)

`scripts/bootstrap/wp.sh` y `scripts/bootstrap/odoo.sh` los corre como root la acción `bootstrap <id> wp|odoo` del host,
en un trabajo aparte, con los contenedores del tenant que encuentra por etiquetas. Entrada: un JSON por stdin (contrato en
`n8n/README.md`, «Contrato del host de tenants»); salida: una línea JSON sin secretos. Idempotentes (n8n reintenta).

- **WordPress** (sidecar WP-CLI): `wp core install` con la contraseña y el correo leídos de stdin (`--prompt`; el stdout de
  WP-CLI se tira porque repite lo leído y el comando con la contraseña), plugins y tema con versión fija
  (`packs/<pack>/wordpress/componentes.yml` o `scripts/bootstrap/componentes-base.yml`: WooCommerce 11.1.2 y Storefront
  4.6.2) y el mu-plugin SMTP (`hefesto-smtp.php`, lee `HEFESTO_SMTP_*` del contenedor). Ya instalado y con una contraseña
  nueva: la cuenta queda con esa (reintento de n8n).
- **Odoo 19**: `odoo.conf` con una contraseña maestra aleatoria que nadie conoce y `list_db = False` (reemplaza el
  directorio vacío que crea Docker si el contenedor arrancó sin el archivo, y reinicia Odoo); base `<CLIENT_ID>` con
  `odoo db init --country CL` y una contraseña provisoria (nunca queda admin/admin en la URL pública); módulos del plan
  (`lib/odoo-modulos.py`: contacts, crm, sale_management, account, stock, l10n_cl y point_of_sale si el plan tiene POS).
  Esos dos pasos siguen por CLI (la API de bases está apagada con `list_db = False`, e instalar módulos por HTTP lo corta
  `limit_time_real` con workers), pero solo con los addons del núcleo (`--addons-path`, nunca `/mnt/extra-addons`) y
  rechazando un data_dir con módulos plantados (`datadir_con_addons`). El resto **sin `odoo shell`**, por la API JSON-2
  desde el host (`lib/odoo-host.py`: sin proxies ni redirecciones, con tope de tiempo, secretos solo por stdin) con una key
  temporal del admin que vence a los 15 minutos y se borra al terminar: contraseña del admin, usuario técnico
  `hefesto-host`, plan contable `cl`, país Chile y sesión corta (`sessions.max_inactivity_seconds`). Las API keys (la de
  n8n en el admin, alcance `rpc`, y la del técnico) se fijan por SQL con el hash calculado en el host: la API no permite
  fijar una key conocida. Verificado en vivo con `tests/vivo/odoo-json2.sh` contra `odoo:19.0-20260926`.

## Uso

Requisitos: `bash`, `python3` con PyYAML (paquete del sistema `python3-yaml`, ya instalado; no se usa pip),
`envsubst` (gettext), `bats`, `shellcheck` y `yamllint`. `docker` es opcional: si el CLI está, un test corre
`docker compose config --quiet` sobre el render (no necesita daemon); si no, el test se salta con aviso.

```bash
make test        # todos los tests bats sin docker (incluye tests/estaticos/n8n.bats)
make test-n8n    # workflows de n8n de punta a punta en contenedores desechables (docker + ../hefesto-registro)
make n8n-secretos # n8n/workflows sin nada con forma de secreto (también corre dentro de make test)
make lint        # make secretos + shellcheck + yamllint + clave age válida (ESTRICTO=1: el marcador es error)
make secretos    # gitleaks detect sobre el historial (8.18.x); falla si gitleaks no está
make hooks       # git config core.hooksPath .githooks (una vez por clon)
make validar     # esquema de planes.yml y complementos.yml
make validar-packs  # esquema, placeholders y topes de plan de packs/* (también corre dentro de make test)
make render ID=c7k2m9x SLUG=ferreteria-sur PLAN=intermedio DOMINIO=hefesto.example
make golden      # regenera tests/golden/ (render de los 3 planes + planes.sql); revisar el diff
make ejemplo     # render de demointerno (premium) en salida/demointerno/compose.yml
scripts/generar-id.sh               # imprime un CLIENT_ID nuevo
scripts/validar-id.sh slug erp-foo  # sale con 1 y explica por qué
```

## Reglas de identificadores

- **CLIENT_ID**: `^[a-z][a-z0-9]{2,19}$`, sin guiones, aleatorio e inmutable. Se excluye `^p[0-9a-f]{9}$`
  (reservado para `prospects.order_ref`). El generador usa `c` + 7. Nombra todo lo interno: proyecto
  `hf-<id>`, redes `hf-<id>-borde` / `hf-<id>-interno`, rutas `/srv/hefesto/tenants/<id>/`, BD de Odoo.
- **TENANT_SLUG**: lo elige el cliente y solo forma los hostnames públicos (`<slug>`, `erp-<slug>`).
  `^[a-z0-9][a-z0-9-]{1,52}[a-z0-9]$` (3 a 54), no empieza con `erp-`, `chat-` ni `facturas-`, sin `--` y
  fuera de la lista de reservados del registro (`www`, `mail`, `admin`, `api`, …).

## Decisiones aplicadas (aceptadas por César el 2026-09-30)

- Secretos con **SOPS + age** (sin Infisical). El compose nunca lleva valores secretos.
- **Chatwoot compartido**, fuera del bundle del tenant: el compose no define servicios `cw-*`. En `planes.yml`
  `chatwoot:` solo fija los topes de la cuenta (agentes, números de WhatsApp).
- **Odoo 19 CE solo contabilidad** (`l10n_cl`), sin DTE.
- **Sin InvoiceNinja** (3-11): `invoiceninja: false` en todos los planes, sin servicios `in-*` ni hostname
  `facturas-<slug>`; el código `invoiceninja` sigue en `complementos.yml` con `disponible: false` para no romper
  el espejo `addons.code`.
- Coolify: proyecto `hf-<id>`, etiquetas `cl.hefesto.client_id`, `cl.hefesto.plan`, `cl.hefesto.servicio`.
- `planes/planes.yml` es la fuente de verdad de los topes; el registro es un espejo.
- 3-6: topes **solo por servicio** en el YAML, sin slice de systemd; la suma de RAM y de CPU de los servicios es
  igual al tope del plan (lo comprueba el validador).
- 3-7: WordPress con `DISALLOW_FILE_MODS=true` (los plugins se instalan a pedido).

## Decisiones de implementación (donde el diseño era ambiguo)

1. **Reparto de RAM y CPU sin Chatwoot.** El borrador sumaba la RAM del plan contando servicios `cw-*` e `in-*`.
   Al sacarlos, se mantuvieron los topes comerciales (3/5/8 GiB, 1/2/4 vCPU) y se repartió lo liberado entre
   los cuatro servicios, con Odoo como el más grande. Ningún número está medido (3-12): se ajustan tras medir
   `demointerno`.
   El sidecar `wp-cli` (ver abajo) salió del reparto de WordPress: 0.05 vCPU, 128 MiB y 50 pids en los tres planes.
2b. **Sidecar `wp-cli` en el compose** (`verificacion/wordpress.md`, 2026-10-01, contra instancias desechables): la
   imagen `wordpress` no trae WP-CLI (`docker exec <wp> wp` da 127). `wordpress:cli-php8.3` corre `sleep infinity`
   con el mismo volumen `/var/www/html`, las mismas `WORDPRESS_DB_*`, `user: "33:33"` (obligatorio: la imagen cli
   usa el uid 82 y el volumen es de www-data) y `container_name: hf-<id>-wp-cli`, para que los scripts hagan
   `docker exec -i hf-<id>-wp-cli wp …`. Lleva los mismos defaults de seguridad que el resto.
2. **`tope_tenant` eliminado** de `planes.yml`: con 3-6 no hay slice de systemd y el tope del tenant es la suma
   de los servicios.
3. **Límites de memoria de Odoo explícitos** (`limit_memory_soft_mib` / `limit_memory_hard_mib`) en vez de
   derivarlos con una fórmula; el validador exige `soft < hard ≤ mem_mib` de Odoo.
4. **PyYAML del sistema** en vez de un parser YAML hecho a mano: la biblioteca estándar de Python no lee YAML,
   `yq` no está instalado y `python3-yaml` ya viene en el sistema (sin pip). El cargador rechaza claves
   duplicadas, que PyYAML aceptaría en silencio; así se garantiza que los códigos de complemento son únicos.
5. **`render.sh` escribe en `salida/<id>/compose.yml`** (la variable `SALIDA_DIR` cambia la raíz, para tests).
   Sustituye con `envsubst` y una lista blanca de variables no secretas; las anclas YAML (`<<: *seguridad`) se
   conservan. Si Coolify no las acepta [SUP-COOLIFY], el siguiente paso es aplanar con
   `docker compose config --no-interpolate`.
6. **Dominio de avisos**: el borrador usaba `DOMINIO_AVISOS` aparte; aquí se deriva como `avisos.<DOMINIO>`
   (`avisos` ya es slug reservado). Se separa en un argumento propio cuando B6 fije la zona.
7. **Nombre de la plantilla**: `plantilla/compose.base.yml` (así lo pidió la tarea; `estructura-repo.md` decía
   `base.compose.yml`).
8. **`planes-a-sql.sh` y las columnas del registro que el YAML no tiene.** `plans.price_monthly`, `addons.price`,
   `name`, `trial_days` y `flow_plan_id` no están en los YAML (el precio vive solo en el registro). Como
   `price_monthly`/`price` son `NOT NULL` sin default, un código nuevo se inserta con precio 0, `name` = código e
   `is_active = false`: no se puede ofrecer hasta que el registro lo fije. En conflicto solo se actualizan topes
   (`cpu_limit`, `ram_limit_mb`, `disk_limit_gb`), `features`, `requires_dedicated` (desde `requiere_dedicado` de planes.yml, true solo en premium), `catalog_ref`, `allowed_tiers` y `billing`; un
   complemento con `disponible: false` solo puede apagar `is_active`, nunca encenderlo. `catalog_ref` =
   `sha256:<12 hex planes>-<12 hex complementos>` (o `CATALOG_REF=` para un tag). No se mapean `incluido_en`,
   `suma`, `unidad_gib` ni `plans.version`: el esquema no tiene dónde (o la semántica no
   coincide) y no se inventan.
9. **Clave age.** Desde el 2026-10-02 `.sops.yaml` lleva la clave pública real de Hefesto; la privada está en
   `~/.config/sops/age/hefesto.txt` del dueño y en Vaultwarden. Si se vuelve a poner el marcador
   `AGE_PUBLICA_HEFESTO_PENDIENTE` (p. ej. en una copia de plantilla), sops se niega a cifrar con él
   ("unknown recipient type", comprobado con sops 3.13), `make lint` lo señala con un aviso y `make lint ESTRICTO=1` lo
   convierte en error y es lo que debe correr cualquier verificación previa a un despliegue. gitleaks 8.18.4:
   `detect` para el historial, `protect --staged` en el hook. `make secretos` no se salta si falta gitleaks.

## Normalización para el puente

`n8n/lib/normalizacion.js` normaliza RUT, teléfono y email, y calcula la clave de deduplicación de un contacto
(RUT > email > teléfono) para el puente Odoo / WooCommerce / Chatwoot. Un solo archivo, sin dependencias ni I/O,
CommonJS con `module.exports` protegido. Tests: `make test-js` (`node:test`, Node 20, más `node --check`);
`make test` los incluye.

| Función | Devuelve |
|---|---|
| `formatearRut(x)` / `validarRut(x)` | `12345678-5` canónico (sin puntos, `K` mayúscula) / booleano; módulo 11, `null` si es basura |
| `enmascararRut(x)` / `formatearRutOError(x)` | `*****678-5` para logs / `{ok, valor}` o `{ok:false, error}` sin eco del RUT |
| `normalizarTelefono(x)` | E.164: `+569XXXXXXXX`, fijos `+56` + área; no chilenos con forma E.164 se conservan; ambiguo o inválido `null` |
| `normalizarEmail(x)` | trim + minúsculas + validación estructural básica, o `null` |
| `nombreComparable(x)` | minúsculas, sin tildes, espacios colapsados: **solo para comparar**, no se guarda |
| `dedupKey(contacto)` | `{tipo: 'rut'\|'email'\|'phone', valor}` o `null` |

Decisiones: no se quitan puntos ni `+alias` de Gmail (en otros proveedores serían personas distintas y una fusión
errónea de contactos es difícil de deshacer; es preferible un duplicado). Un campo presente pero inválido se salta
y se prueba el siguiente. `dedupKey` acepta alias de campos: `rut`/`vat` (se tolera el prefijo `CL` de Odoo),
`email`/`billing.email`, `phone`/`phone_number`/`mobile`/`telefono`/`billing.phone`. Nunca se registra un RUT
completo: usar `enmascararRut` en logs. Los números de los tests son sintéticos.

### Uso desde un Code node de n8n

El diseño de n8n (`diseno-04-n8n/workflows.md`) pide cero Code nodes salvo justificación escrita: la
normalización para dedup es esa justificación (no hay nodo nativo que valide módulo 11 ni arme E.164). Modo
"Run Once for All Items": pegar el contenido de `normalizacion.js` al inicio del nodo y debajo:

```js
// ...contenido de n8n/lib/normalizacion.js pegado aquí...
return $input.all().map((item) => {
  const clave = dedupKey(item.json);
  return { json: { ...item.json, dedup_tipo: clave?.tipo ?? null, dedup_valor: clave?.valor ?? null } };
});
```

Importarlo con `require` **NO VERIFICADO**: n8n solo permite módulos con `NODE_FUNCTION_ALLOW_BUILTIN` /
`NODE_FUNCTION_ALLOW_EXTERNAL`, y un archivo local no es un módulo instalado; no se confirmó contra la
documentación de la versión desplegada. Por eso el diseño es de pegado. Si se pega, mantener el archivo del repo
como fuente de verdad y repegar al cambiarlo (no editar la copia dentro del nodo). Tampoco se probó dentro de un
n8n real, solo con `node --test`.
