# packs/ — plantillas por rubro

Un pack es **dato versionado** (YAML, Markdown y marcado de bloques de WordPress), no código. Describe la
configuración inicial de cada sistema para un rubro. Lo aplica `scripts/packs/aplicar.sh` (determinista,
idempotente, con reversión y sin IA en runtime; **nunca se ha corrido contra un sistema real**, solo contra stubs).
El registro de tenants guardará qué pack y qué versión tiene cada cliente; mientras tanto lo anota
`salida/<id>/pack.json`.

Packs: `minimarket/` (0.1.0).

## Aplicar un pack a un tenant

```bash
scripts/packs/aplicar.sh <CLIENT_ID> minimarket                       # dry-run (defecto): imprime el plan exacto
scripts/packs/aplicar.sh <CLIENT_ID> minimarket --ejecutar            # aplica (idempotente)
scripts/packs/aplicar.sh <CLIENT_ID> minimarket --revertir            # plan de reversión
scripts/packs/aplicar.sh <CLIENT_ID> minimarket --revertir --ejecutar # quita SOLO lo que el pack creó
scripts/packs/aplicar.sh <CLIENT_ID> minimarket --solo odoo           # un solo sistema
```

- **Entrada**: `salida/<id>/perfil.yml` con `plan:` y `valores:` (un valor por cada placeholder de `pack.yml`). Si
  queda cualquier `{{X}}` sin resolver, o un valor vacío, que empiece con `-`, trae `{{`, o parezca un RUT, falla
  antes de llamar a nada (también en dry-run). Las claves de `valores` que el pack no define (p. ej. `RUT`) se
  ignoran: el RUT nunca viaja a WordPress ni a Chatwoot (mapa-campos §3).
- **Configuración al ejecutar** (entorno, nunca del perfil ni del request): `WP_CLI_CONTAINER` (defecto
  `hf-<id>-wp-cli`, el sidecar `wordpress:cli` del compose: la imagen de WordPress no trae `wp`), `WP_ADMIN_USER`
  (defecto `admin`; login o id para `wp wc tax … --user=`, que sin usuario responde 401), `ODOO_URL` (https) y `ODOO_API_KEY_FILE`, `CHATWOOT_URL` (https), `CHATWOOT_ACCOUNT_ID` (o
  `chatwoot_account` de `estado.json` del ciclo) y el token del usuario de integración en `salida/<id>/secretos.env`
  (`CHATWOOT_INTEGRACION_TOKEN`, lo escribe `scripts/ciclo/alta.sh` de la rama `feat/ciclo-manual`) o en
  `CHATWOOT_INTEGRACION_TOKEN_FILE`. Los archivos con secretos deben ser 0600; los valores viajan a curl por stdin
  y nunca se imprimen ni se guardan.
- **Topes del plan** (de `planes/planes.yml`): sin POS donde `odoo.pos` es falso (básico), cajas = mínimo entre el
  pack y `cajas_pos_max`, y Chatwoot solo donde el plan tiene cuenta de Chatwoot.
- **Idempotencia y reversión**: cada elemento se busca por su clave estable (slug de página, nombre de menú y de
  categoría con su ruta, nombre de caja, plantilla `[hefesto:<pack>] <código>`, título de etiqueta, atajo de
  respuesta) antes de crearse. Solo lo que crea el pack queda en `pack.json`; lo preexistente no se toca ni se
  revierte. Las opciones guardan su valor previo y, al revertir, no se pisan si el cliente las cambió después. Un fallo
  detiene la corrida con lo hecho ya registrado; repetir el comando retoma.
- **WordPress** (verificado, ver abajo): opciones de WooCommerce, tasa IVA 19 % de Chile (`wp wc tax`, listar por
  país y nombre antes de crear porque crear dos veces la duplica; el id queda en `pack.json` para revertir), páginas
  (búsqueda por `--post_name__in`, que sí encuentra borradores), portada y menús, con el principal en la ubicación
  `primary` de Storefront. El menú del pie se crea pero Storefront no tiene ubicación de pie.
- **Odoo** (verificado, ver abajo): primero carga el plan de cuentas `cl` (`account.chart.template/try_loading`) y
  deja la compañía en Chile, porque `-i l10n_cl` no lo hace y sin plan `pos.config/create` falla; no se revierte.
  Luego categorías, impuestos resueltos por xml id `account.<compañía>_ITAX_19` / `_OTAX_19` (el de venta queda con
  precio incluido, decisión de `impuestos.yml`; el de compra no), cajas de POS, plantillas de correo, pie de
  documentos (campo Html: se compara el texto normalizado) y verificación por xml id de los grupos de los roles.
  `ODOO_COMPANY_ID` (defecto 1) elige la compañía. Los errores de Odoo traen el traceback en `debug`: nunca se
  imprime ni se guarda (solo método, ruta y código).
- **Chatwoot** (verificado, ver abajo): etiquetas y respuestas rápidas en la cuenta del tenant con el token del
  usuario de integración (el de Platform App da 401 en la API de cuenta). `GET /labels` devuelve `payload`,
  `GET /canned_responses` un array desnudo; un título de etiqueta que ya existe responde 422 y se toma como
  existente (no se trackea); `DELETE` repetido da 404 y cuenta como quitado.
- **No se aplica** (lo imprime el plan): menú del pie en una ubicación, usuarios de los roles de Odoo (necesitan
  los correos del cliente; el campo es `group_ids`), métodos de pago y ticket del POS, horarios, canales y automatizaciones de
  Chatwoot, plantillas de WhatsApp y legal.

## Estructura de un pack

```
packs/<rubro>/
├── pack.yml            # id (= carpeta), version semver, planes compatibles, sistemas, placeholders, changelog
├── wordpress/          # paginas.yml + paginas/*.html (bloques), menu.yml, textos.yml, woocommerce.yml
├── odoo/               # categorias, impuestos (l10n_cl), pos (por plan), plantillas, roles
├── chatwoot/           # etiquetas, respuestas rápidas, horarios, automatizaciones, canales (sin conectar)
├── whatsapp/           # plantillas UTILITY propuestas para aprobación de Meta
└── legal/README.md     # enlaces a los borradores de diseno-06-datos; necesitan revisión de abogado
```

## Reglas (las comprueba `scripts/validar-pack.sh`, también en `make test`)

- Todo `{{CLAVE}}` usado debe estar definido en `pack.yml` y toda clave definida debe usarse.
  Las variables de WhatsApp (`{{1}}`, `{{2}}`) son otra cosa y no se mezclan con los placeholders.
- Sin datos personales reales (RUT, teléfono, correo que no sea `@example.*`) ni credenciales o tokens.
- El bundle no emite documentos tributarios electrónicos: Odoo 19 CE se usa solo para contabilidad
  (`l10n_cl`) y las facturas y boletas se emiten en el sistema gratuito del SII. Ningún texto puede
  mencionar factura electrónica o DTE sin negarlo, y los textos de comprobantes dicen que se emite en el SII.
- Los topes salen de `planes/planes.yml`, no se repiten: POS solo en los planes con `odoo.pos: true`, tantas
  cajas como `cajas_pos_max` (básico ninguna), usuarios sugeridos dentro de `usuarios_internos_max`, y
  Chatwoot y WhatsApp solo en los planes con cuenta de Chatwoot (hoy intermedio y premium). Chatwoot es una
  instalación compartida: los datos del pack son configuración de la cuenta del tenant, sin credenciales de Meta.
- Las páginas legales del sitio nacen como borrador hasta que un abogado las revise.
- Todo lo que no se comprobó en fuentes oficiales lleva `verificado: false` o la nota `NO VERIFICADO`.

## NO VERIFICADO (minimarket 0.1.0)

Comprobado el 2026-10-01 leyendo el código oficial: los ids de plantilla `ITAX_19` (venta) y `OTAX_19` (compra) de
`l10n_cl` en la rama 19.0 de Odoo. **Verificado el 2026-10-01 contra instancias desechables**
(`prompts-contabo/serie/verificacion/wordpress.md`: WordPress 7.1.2, WP-CLI 2.12.0, WooCommerce 11.1.2, Storefront
4.6.2): todas las opciones de `woocommerce.yml` (nombres, valores y defectos; `option update` no valida, por eso el
validador exige los valores permitidos), `woocommerce_tax_display_shop` y `_cart` (`incl`/`excl`), `CL` y `CL:RM`
para el país, `left` para la posición de la moneda, la carga de la tasa de IVA con `wp wc tax create --user=…` y las
ubicaciones de menú de Storefront (`primary`, `secondary`, `handheld`). Quedan **sin verificar**:

- WooCommerce: el render en el front de los shortcodes `[products …]` (solo se verificó que se guardan intactos).
- Odoo (`verificacion/odoo.md`, `odoo:19.0-20260926` CE): verificados el xml id con prefijo de compañía de los
  impuestos, los grupos de los roles por xml id (`roles.yml`; «Contabilidad / Asesor» es de Enterprise y no existe en
  CE), el campo `group_ids` de `res.users` y el formato de creación de `mail.template`. **Sin verificar**: el campo
  `price_include_override` con que se marca el precio incluido (la verificación solo leyó `price_include`), que Odoo
  agregue los datos del documento al enviar la plantilla, y la configuración y norma del redondeo de efectivo.
- Chatwoot (`verificacion/chatwoot.md`, `chatwoot:v4.18.0-ce`): verificados `POST /labels` con `title`,
  `description`, `color` y `show_on_sidebar`, y `POST /canned_responses` con `short_code` y `content`. **Sin
  verificar**: el formato de horarios y de las reglas de automatización de su API, y que los títulos en minúsculas
  con guion del pack sean aceptados tal cual (el informe no dice qué títulos usó).
- WhatsApp: reglas de la categoría UTILITY, largo máximo del cuerpo, variables al inicio o fin, código de
  idioma `es_CL`. El validador aplica una versión conservadora, no la regla de Meta.
- Legal: todo el contenido, pendiente de abogado; la vigencia de la Ley 21.719 la debe confirmar un abogado.

## NO VERIFICADO (aplicar.sh)

Cada llamada vive en una función de `scripts/lib/aplicar.py` (`wp*`, `odoo*`, `cw*`). Las tres familias se
verificaron el 2026-10-01 contra instancias desechables (informes en `prompts-contabo/serie/verificacion/`); queda
sin verificar solo lo que se nombra en cada punto:

- WP-CLI: **verificado** (`verificacion/wordpress.md`) salvo lo que se nombra aquí. Corre en el sidecar
  (`docker exec -i hf-<id>-wp-cli wp …`, que ya es 33:33; `docker exec <wordpress> wp` da 127). Verificados: `post
  list --post_type=page --post_name__in=<slug> --post_status=any --field=ID` (con `--name` los borradores NO se
  encuentran: duplicaba las páginas legales en cada reaplicación), `post create -` por stdin con `--porcelain`,
  `option get` (1 y "Could not get" si no existe), `option update` (un valor que empieza por `--` falla: se rechaza
  antes), `menu list --format=json` (`name`, `locations`), `menu create`, `menu item add-post`, `menu delete`,
  `menu location assign <menú> primary`, `post delete --force`, `wc tax list|create|delete --user=<admin>`. **Sin
  verificar**: `menu location remove` (solo lo usa `--revertir` cuando el menú ubicado no lo creó el pack).
- Odoo 19 JSON-2: **verificado** (`verificacion/odoo.md`): `POST /json/2/<modelo>/<método>` con `Authorization:
  bearer`, cabecera `X-Odoo-Database`, cuerpo = kwargs (`domain`, `fields`, `vals_list`, `ids`, `vals`; una clave
  desconocida da 422), `create` devuelve una lista de ids, `pos.config` solo con `name` (tras el plan `cl`),
  `mail.template` con `model_id` de `ir.model`, `report_footer` (Html, vuelve en `<p>` y escapado),
  `account.chart.template/try_loading` e `ir.model.data/check_object_reference`. **Sin verificar**: escribir
  `price_include_override` en `account.tax`; leer la compañía del usuario de integración en vez de `ODOO_COMPANY_ID`
  (recomendación del informe, no aplicada). XML-RPC/JSON-RPC siguen respondiendo en 19 pero están deprecados (se
  quitan en 22): no se usan.
- Chatwoot (Application API de la cuenta): **verificado** (`verificacion/chatwoot.md`, `chatwoot:v4.18.0-ce`):
  `GET/POST /labels` (`{"payload":[…]}`; título repetido → 422 «Title has already been taken»), `GET/POST
  /canned_responses` (array desnudo, sin `payload`), `DELETE …/{id}` (repetido → 404), que el `access_token` del
  usuario administrador de integración alcanza la cuenta y que el de Platform App no («not authorized for bots»).
  Con la cuenta suspendida la API de cuenta responde 401 «Account is suspended»: aplicar un pack a un tenant
  suspendido falla con ese código. **Sin verificar**: nada de lo que usa `aplicar.sh` en Chatwoot.
