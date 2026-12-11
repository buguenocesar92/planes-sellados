# Historial del scaffold Hefesto

Qué cambió, cuándo y por qué. Sirve para saber qué versión del scaffold generó un
sistema (`.scaffold-meta.json`) y decidir si conviene traerse algo a un sistema que ya nació.

## Sin publicar

### Despliegue sin runner: la imagen se publica en GHCR y la isla despliega con `isla-desplegar`

- `imagen.yml` (nuevo) construye la imagen en GitHub hospedado y la publica en GHCR con la etiqueta del SHA de
  `main`. No usa `docker/login-action` ni `docker/build-push-action`: el CLI de docker del runner basta. Nunca
  publica `latest` ni otra etiqueta mutable, y nunca usa `docker tag`.
- Se borran `desplegar.yml` y `migrar.yml`: los jobs corrian en `runs-on: [self-hosted, isla-hefestocotizador]`, un
  runner que la isla ya no tiene (quedaría en cola para siempre) y que además podía leer sus secretos.
- `docker-compose.endurecido.yml`: una sola imagen para `api`, `backoffice`, `worker` y `scheduler` (traída de GHCR,
  sin `build:` en la isla); sin `gateway` (el túnel reenvía directo a `api:8000`) ni `cloudflared-admin` (el
  backoffice sale solo por VPN, en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`).
- PostgreSQL con dos roles: el de administración (`POSTGRES_USER`, superusuario, el que respalda) y el de la
  aplicación, que crea `docker/postgres-rol-app/10-rol-de-aplicacion.sh` sin superusuario y sin BYPASSRLS. Las
  migraciones corren con el rol de la aplicación.
- `README-despliegue.md` reescrito: el despliegue sin runner, las migraciones a mano, la tabla de secretos por
  consumidor y la retención de respaldos (unos 4 meses: 7 diarios, 4 semanales y 3 mensuales).

### Cotización con hardware y servicios (cambio de contrato público)

- `POST /api/public/v1/quotes` ya **no** devuelve `cart` ni `warnings` (tienda, SKU, precio de proveedor, stock,
  estrategia). La respuesta lleva `id, status, sample_data, legal_notice, privacy_notice, valid_until, bom, lines,
  totals, unfillable_parts`: `lines` con precio de venta (costo + margen) y `totals` con neto, IVA y total.
  `template` pasa a ser opcional: una cotización puede ser solo de servicios; al menos hardware o un servicio.
- Nuevos: `GET /api/public/v1/services` (catálogo, tope propio `cotizador.catalog`) y
  `POST /api/public/v1/quotes/{id}/request` (solicitud formal con nombre y correo cifrados, consentimiento y huella
  del aviso de privacidad; 404 idéntico para inexistente, ya solicitada, aprobada o fuera de plazo). Cuerpo de las
  rutas públicas ≤ 16 KiB (413).
- Tablas nuevas: `service_offerings`, `quote_lines`, `quote_contacts`; `quotes` gana estado, montos con IVA,
  vigencia y responsable; `quote_settings` gana margen, IVA, vigencia y aviso de privacidad. Todo monto es entero.
- Backoffice (tras la VPN): `QuoteResource` (aprobar, rechazar, ajustar líneas, borrar contacto) y
  `ServiceOfferingResource`, con policies y permisos Shield. `cotizador:podar` corre a diario (Ley 21.719).
- La sesión de PostgreSQL toma la zona horaria de la app: sin eso las columnas `timestamptz` guardaban la hora
  corrida 3 horas.
- La pantalla pública va en la rama hermana del frontend (`feature/cotizacion-hw-servicios-front`).

### Seguridad

- El pre-push versionado rechaza el push de tags (`refs/tags/*`, también el borrado)
  salvo `HUMAN_OVERRIDE=1`: los tags los publica César a mano.

- Tokens Headless API: el permiso nuevo `manage_headless_api_token` es obligatorio para ver, emitir y revocar
  tokens; `view_any_user` ya no basta (permitía a quien solo consultaba usuarios emitir tokens `write:cms` o
  revocar el del build de Astro). Los sistemas desplegados deben dárselo a quien hoy emite tokens; si no, solo
  `super_admin` podrá (falla cerrado). Se asigna desde la pantalla de Roles de Shield, donde aparece como permiso
  personalizado. Emitir y revocar quedan en la auditoría con el prefijo del token, nunca el secreto.

- Seguridad: Filament 5.12.2, Symfony 8.1.12/8.1.13 y league/csv 9.30 (composer audit en 0) y
  `tools/security/check-composer-audit.sh`.
- Documentación del permiso de tokens Headless: el README explica que hasta asignar `manage_headless_api_token` solo `super_admin` opera los tokens (lo seguro por omisión) y que se da con un rol propio (ejemplo `operador_headless`), nunca a `administrator`: `RolesSeeder::syncPermissions` se lo quita en silencio en `env:provision`.

### Rompiente: la API headless solo publica la lista permitida (fallo cerrado)

- Adopta el cambio del scaffold (hefesto-scaffold #124): solo se publican los recursos de
  `headless.allowed_resources`, comparados por slug canónico, y `excluded_resources` resta aunque estén permitidos.
  El observador de rebuild sigue la misma lista (`ObservadoresDeRebuild`).
- El cotizador deja la lista vacía: `frontend-astro` no nombra ningún recurso y cotizar va por su propia API. Antes
  se publicaban `bom-offers` (el catálogo interno de ofertas, con precios y stock) y `onboarding-tours`, y cada
  cambio de una oferta disparaba un rebuild del sitio; ahora `GET /api/v1/schema` no lista nada.

### Paquete `hefesto/php` v0.1

- Nace en `packages/hefesto-php/` el paquete `hefesto-php` (Composer `hefesto/php`) de la Especificación Maestra
  v2026.11: el núcleo en PHP nativo, sin FFI. En `Hefesto\Chile`: `Rut`, `Iva`, `Sale` y la aritmética de caja
  (`Checkout`: total de línea en milésimas, totales, cuadratura de pagos, vuelto y porción); en `Hefesto\Crypto`:
  el índice ciego (`BlindIndex`, `KeyRing`). Aritmética entera y sin extensiones nuevas. Su suite ejecuta los mismos
  vectores que el crate Rust (`core-rs/vectores/v1`, incluido `venta.json`) y falla si aparece un vector que no
  reconoce.
- El índice ciego recibe la clave por `config/nucleo.php` (`NUCLEO_BLIND_INDEX_KEY_V1`, nunca `APP_KEY`) y falla
  cerrado sin ella.
- El `composer.json` del scaffold todavía no lo requiere y `packages/` no viaja al proyecto generado ni a la imagen;
  `Hefesto\Shared\RutHelper` no cambia.

### Compose de producción endurecido (`docker-compose.endurecido.yml`)

- Compose de producción endurecido (`docker-compose.endurecido.yml`): islas de red, raíz de solo lectura, cómputo sin estado y secretos como archivos; todavía no lo usan los workflows.

### Vectores canónicos del núcleo

- `core-rs/vectores/v1/` trae 781 casos en JSON (RUT, IVA, venta, cuadratura de DTE e índice ciego) generados por
  un script de Python que no usa el crate. Los ejecutan `hefesto-chile`, `hefesto-crypto` y el binding Wasm: cambiar
  el comportamiento del núcleo sin cambiar los vectores rompe la suite. Son el contrato del paquete PHP
  `hefesto/laravel-nucleo`. No cambia ninguna línea de código de producción.

### FrankenPHP 1.13.5 fijado por digest

- La base del `Dockerfile` sube de 1.13.4 a 1.13.5 por CVE-2026-78661 (ALTO,
  `golang.org/x/net` dentro del binario de FrankenPHP) y queda fijada con
  `@sha256:` para que dos construcciones del mismo commit usen los mismos
  bytes. El test candado de `HigieneDeDespliegueTest` exige digest y versión
  mínima 1.13.5.

### CVE-2026-126714 (GHSA-fm2m-fjf5-v3cp): sesiones nativas

- La base del `Dockerfile` sube a `dunglas/frankenphp:1.13.6-php8.5.13-alpine`,
  la primera que trae un PHP con el parche de CVE-2026-126714: el manejador de
  sesiones «files» de `ext-session` reescribe el archivo de sesión sin
  truncarlo, y una escritura interrumpida mezcla la sesión nueva con la vieja,
  lo que deja inyectar objetos al deserializar (CVSS 9.2). Las etiquetas
  anteriores quedaron congeladas con un PHP sin el parche —la 1.13.5 traía PHP
  8.5.12 y ya era vulnerable—, así que la etiqueta dice la versión EXACTA de
  PHP: «8.5» a secas no dice si el arreglo está.
- Se agrega `docker/php/99-security-cve-2026-126714.ini`, copiado a `conf.d`:
  apaga `session.upload_progress` (el manejador RFC1867 crea sesiones nativas
  «files» en cualquier petición multipart con cookie `PHPSESSID`, y Laravel no
  usa `ext-session`) y deja `serialize_handler=php_serialize` y
  `use_strict_mode=1`. Es la capa que sigue cerrada si algún día se vuelve a
  una versión de PHP sin el parche.
- Los test candados de `HigieneDeDespliegueTest` exigen ahora la versión exacta
  de PHP en la etiqueta, un mínimo de FrankenPHP 1.13.6 y la copia del ini.
- No cambia el driver de sesión de Laravel: `SESSION_DRIVER` no es `file`, así
  que la sesión de la aplicación nunca pasa por `ext-session`.

### Imagen de Composer fijada por tag y digest

- La etapa `vendor` del `Dockerfile` deja de usar `composer:2` —una etiqueta
  flotante— y usa `composer:2.11.1` fijada con `@sha256:`. El 2026-11-19
  `composer:2` pasó a traer PHP 8.6.0, y el phpredis de PECL (6.3.0, la última)
  no compila contra PHP 8.6: el build moría en `install-php-extensions` con
  «redis_cluster.h:10:23: error: expected expression before 'redisCluster'»
  y, con él, el de la imagen entera. 2.11.1 trae PHP 8.5.12, la misma línea que
  la imagen de runtime (8.5.13), así que la comprobación de requisitos de
  plataforma de Composer se hace contra el mismo PHP que corre en producción.
- El candado `InstaladorDeExtensionesPhpTest` exige ahora esa imagen fijada.

### Marcadores `.gitkeep` de las carpetas de caché

- Las carpetas de caché de Laravel y `storage/logs` viajan en git con su
  `.gitkeep`: sin él, un checkout limpio (CI, clon nuevo, worktree) no las
  tiene, y el `composer dump-autoload` de la etapa `vendor` —que arranca la
  aplicación— muere con «Please provide a valid cache path». El `.gitignore`
  raíz ya las rescataba, pero el `.gitignore` que lleva cada carpeta las volvía
  a ignorar («*» + «!.gitignore»): ahora además aceptan «!.gitkeep».

### laravel/framework 13.42.0 por el aviso del 2026-11-13

- `laravel/framework` sube de v13.30.1 a v13.42.0 para cerrar PKSA-yxbx-3c9s-cjt9
  (CVE-2026-128083, GHSA-63hm-g96r-2m2q, «Task Output Injection - Concurrency
  Process», severidad baja; afecta `>=13.0.0 <13.40.0`). Sin este cambio el paso
  `composer audit` del CI fallaba en todos los PR.
- Solo cambia `composer.lock`; el rango `^13.0` de `composer.json` ya lo admitía.
  Arrastra parches y menores de dependencias del framework (guzzle, league/uri,
  monolog, nesbot/carbon, symfony/polyfill-time nuevo, etc.).

### soupsieve 4.1 en el preset python-fastapi por CVE-2026-126190

- `soupsieve` (transitiva de `beautifulsoup4`) sube de 3.0.4 a 4.1 en `uv.lock`,
  `requirements.txt` y `requirements-dev.txt` del cascarón B. La 3.0.4 tiene una
  denegación de servicio de tiempo polinomial (CVE-2026-126190, HIGH) que hacía
  fallar el job Trivy del CI en todos los PR; se corrige en 4.0.0. Un test candado
  impide volver a fijar una versión anterior.

### Filament 5.10.1 por los avisos de seguridad del 2026-10-08

- `filament/*` sube de 5.7.6 a 5.10.1 y el piso en `composer.json` pasa a
  `^5.10.1`. Las versiones `>=5.0.0 <5.10.0` están afectadas por cuatro avisos
  (GHSA-6p72-cx74-63f5, GHSA-jpwg-8rw9-v3jj, GHSA-q2ph-j76w-c7qx,
  GHSA-9g92-9qj5-cqjc): acceso a registros tras cambiar el scope de un recurso,
  bypass del MFA por correo en apps multipanel, y dos XSS en `FileUpload` y en
  los bloques importados de `RichEditor`.
- Assets de Filament republicados en `public/` (`filament:upgrade`); se borran
  las siete fuentes Inter de 5.7.6 que `index.css` ya no referencia.
- Notas de actualización de 5.10: `FileUpload` guarda con un nombre generado por
  hash (no el del cliente), el estado de autenticación queda acotado por guard y
  modelo, y las peticiones iniciales de widgets y relation managers pasan por la
  autorización (`canView()` corre ya en el primer montaje). Arrastra Livewire
  4.4.2 → 4.4.7 y parches menores de Symfony.

### Defectos heredados corregidos (portados desde hefesto-portal, auditoría 2026-10-04)

- **Proxies de confianza, falla cerrado.** `TRUSTED_PROXIES` vacío por omisión (antes,
  todos los rangos privados: con el userland-proxy de Docker lo que entra por el puerto
  publicado llega desde la puerta de enlace del bridge, 172.x.0.1, y cualquiera de
  Internet declaraba su origen en `X-Forwarded-For`). Solo se aceptan
  `X-Forwarded-For` y `X-Forwarded-Proto`: `X-Forwarded-Host`/`Port` ya no deciden el
  host de la petición. Se cierra la caída de Laravel a «*» con la lista vacía (Host
  `.on-forge.com`/`.on-vapor.com`, Laravel Cloud). En producción el arranque rechaza
  `*`, `0.0.0.0/0`, `REMOTE_ADDR`, basura y rangos más anchos que /16 (IPv4) o /64
  (IPv6): `App\Support\Seguridad\ProxiesDeConfianza`. **Sistema ya generado**: su
  `.env` de la isla debe traer `TRUSTED_PROXIES=<ISLA_SUBRED>` (ya lo escribe el rol).
- **Cuentas demo solo en `local` y `testing`** (`RolesSeeder`): excluir solo
  `production` dejaba un staging o una demo pública con `admin@example.com`/`password`.
- **`zend.exception_ignore_args = On`** en `docker/php-seguridad.ini`: las trazas ya no
  llevan los argumentos de cada llamada (contraseñas, RUT) al log ni al reporte de errores.
- **Guardas del arranque en producción** (`App\Support\Seguridad\ArranqueDeProduccion`,
  enganchada al principio de `AppServiceProvider::boot()`): reutiliza
  `Hefesto\Shared\Seguridad\SegundoFactorEnProduccion` (MFA apagada, `MFA_SHOW_CODE=true`)
  y suma lo que el paquete no ve: `MFA_ENABLED=` vacío o no booleano, `SESSION_SECURE_COOKIE`
  distinto de true, `APP_URL` sin https o en localhost, y la cookie de sesión sin
  `__Host-` (o con `SESSION_PATH` distinto de `/` o con `SESSION_DOMAIN`). En producción la
  cookie nace segura y con `__Host-` por omisión (`config/session.php`); el comentario que
  prometía un forzado inexistente en el `AppServiceProvider` se corrigió. Cambiar el nombre
  de la cookie cierra una vez las sesiones abiertas al desplegar.
- **`desplegar.yml` solo corre con `vars.DESPLIEGUE_ISLA == 'true'`**: sin runner, el job
  quedaba en cola para siempre y bloqueaba los siguientes. Documentado en
  `README-despliegue.md` (paso «Encender el despliegue»).
- **Skills de Boost** de Pennant, laravel-backup y Livewire activadas en `boost.json`;
  `pennant-development` y `laravel-backup` copiadas desde `vendor/` a `.claude/skills/`
  (`livewire-development` la renderiza `boost:update`).

## 0.1.0 — 2026-10-05

Importación inicial desde la base propia, como generador de sistemas Hefesto.

- **Una sola entidad, `hefesto`**: paquetes `hefesto/laravel-shared` y `hefesto/laravel-ui`
  (repositorios privados `buguenocesar92/hefesto-laravel-*`), paleta Hefesto en la landing y
  la consola, y `hefesto/laravel-candados` en desarrollo.
- **`--repos-locales[=DIR]`**: genera resolviendo los paquetes desde sus copias en disco
  (repositorios `path`) y sincroniza `composer.lock`; para probar sin token.
- **Despliegue en islas Docker rootless** (infra-contabo, rol `islas`): `desplegar.yml` en el
  runner de la isla, `docker-compose.prod.yml` autónomo con un único puerto publicado en
  `${ISLA_BIND_IP}:${ISLA_PUERTO}`, `env_file` de la isla, topes por servicio y datos bajo
  `${ISLA_DATOS}`. Sin migraciones automáticas: el SQL pendiente se revisa y se aplica con
  el workflow manual `migrar.yml`. El `.env` ya no se monta como archivo (`.env.host`): la
  configuración llega sólo por entorno. Respaldos hechos por el host.
- **`scaffold provision <slug>`**: imprime la entrada de `islas_lista` y los nombres de los
  secretos sops de la isla; no se conecta a nada.
- **`--db=mariadb|postgres`**: PostgreSQL como motor opcional (compose de desarrollo y
  producción, CI, bases de pruebas). `MigracionesPortablesTest` corre y revierte las
  migraciones en el otro motor; el CI levanta los dos.
