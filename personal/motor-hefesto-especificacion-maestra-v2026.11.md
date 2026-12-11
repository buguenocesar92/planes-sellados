# Motor Hefesto — Especificación Maestra de Arquitectura (v2026.11)

**Estado:** Ramas de desarrollo verificadas por CI (sin despliegue en producción).  
**Topología física:** **Cloudflare Pages** (Edge público global) + **Contabo** (producción backend elástica conectada por **Cloudflare Tunnels**) + Servidor **Xeon** (plano de control, desarrollo y respaldo local).  
**Equipo operativo:** Arquitectura mantenida por un único ingeniero (optimizada para baja fricción operativa, cero duplicación de lógica, aislamiento en Docker Rootless / K3s, secretos con SOPS + age + Infisical, observabilidad con auto-healing/auto-rollback, respaldos S3/R2 y orquestación autónoma en n8n).

---

## 1. Principios Rectores

1. **Fuente Única de Verdad (`hefesto-core`):** Toda regla crítica de negocio o criptografía (validación de RUT chileno, cálculo de IVA, aritmética entera de ventas/DTE, derivación de claves Argon2id, cifrado AES-256-GCM e índices ciegos HMAC) se define una sola vez en Rust y se valida contra **vectores de prueba JSON compartidos**.
2. **Sin FFI en PHP:** El servidor Laravel **no** invoca a Rust por FFI ni extensiones nativas (descartado tras medir caída de rendimiento bajo concurrencia multi-hilo: `28,7 s` en FFI vs. `1,05 s` en PHP nativo para 10.000 peticiones en 8 hilos). PHP ejecuta implementaciones nativas auditadas contra los mismos vectores de CI de Rust y WebAssembly.
3. **Separación Estricta de Fronteras (Cloudflare Pages + Tunnels vs. Backoffice VPN):**
   - **Frontera Pública (Edge + Túneles Cifrados):** Todo frontend público (**Astro + React + WebAssembly**) vive desplegado en **Cloudflare Pages** (cero servidores web públicos que mantener). Se comunica exclusivamente con contratos **API REST (`/api/v1/*`)** en Contabo a través de **Cloudflare Tunnels (`cloudflared`)** sin abrir puertos públicos en los VPS.
   - **Actualización Dinámica de Astro por Webhooks:** Cada vez que en el backoffice se crea o modifica un dato público, página o funcionalidad, un evento dispara automáticamente un **webhook (Deploy Hook) hacia Cloudflare Pages** para regenerar y publicar la nueva versión de Astro al instante.
   - **Frontera Privada (VPN WireGuard/Tailscale + Cloudflare Access):** Todo el backoffice administrativo, ERP y operación interna se ejecuta mediante **Laravel Filament + Livewire** y **Odoo** como monolitos internos detrás de red privada. **Prohibido** construir endpoints REST públicos para operaciones administrativas internas o exponer `/admin` y puertos de Odoo a internet.
4. **Cómputo Stateless + Respaldos Desacoplados (S3 / Cloudflare R2):** Los nodos de cómputo en Contabo no guardan estado persistente en disco local; todo estado vive en **PostgreSQL (RLS)**, **Redis** o **Contabo Object Storage (S3)**, respaldado automáticamente y cifrado hacia **Cloudflare R2** y el servidor **Xeon**.
5. **Secretos en Reposo y Rotación Automática (`SOPS + age + Infisical`):** Cero secretos en claro en Git o imágenes. Los manifiestos/IaC se cifran en repositorio con **SOPS + age** y en ejecución **Infisical** inyecta secretos en memoria (`tmpfs`) y ejecuta rotación automática.
6. **Observabilidad, Auto-Healing y Auto-Rollback desde el Día Uno:** Ningún servicio entra en despliegue sin `/healthz`, `/readyz`, rollback automático ante fallos de despliegue y limpieza automática de imágenes (retención máxima de 3 a 5 versiones).
7. **Aritmética Entera y Fail-Closed:** Prohibido usar `float`/`double` para dinero (`BIGINT` obligatorio). Ante ausencia de `tenant_id`, firma HMAC inválida, clave faltante o consentimiento revocado, el sistema aborta la operación inmediatamente.

---

## 2. Topología de Capas

### Capa 1 · Clientes Públicos (Cloudflare Pages CDN / PWA)
- **Stack obligatorio:** `Astro` (SSG/híbrido en Cloudflare Pages) + `React` (islas interactivas) + `@hefesto/wasm` (núcleo compilado desde Rust, ~72–80 KB comprimido).
- **Ciclo de actualización dinámica:** Observadores de eventos en Laravel/Filament y flujos en `n8n` disparan webhooks de build hacia Cloudflare Pages cada vez que cambia contenido público, se habilita una nueva funcionalidad o se aprovisiona una vertical.
- **Aplicaciones:** `calify-fit` (bóveda Zero-Knowledge Argon2id + AES-256-GCM), `POS` (totales enteros en navegador), `Portal Hefesto` (contratación y autoservicio) y `Verticales` (ej. Taller Mecánico, Clínicas, Comercio).

### Capa 2 · Perímetro, Túneles y Enrutamiento Global
- **Cloudflare Tunnels (`cloudflared`) + Gateway Público (Go):** Conecta las peticiones REST provenientes de Cloudflare Pages hacia el clúster Contabo sin exponer IPs ni puertos de entrada en los servidores. El Gateway Go (stateless) verifica firma HMAC por petición, ventana anti-replay y rate-limiting distribuido en Redis por IP y bloque `/64` en IPv6.
- **Perímetro Privado (WireGuard/Tailscale + Cloudflare Access):** Conecta el servidor **Xeon** con los nodos **Contabo** y restringe el tráfico administrativo hacia `Filament (/admin)`, `Odoo`, `Infisical`, `Grafana` y `n8n`.

### Capa 3 · Backends de Aplicación (Stateless en Contabo)
- **API REST Pública (Laravel / FastAPI):** Stateless; atiende peticiones desde Cloudflare Pages vía túnel aplicando `TenantScope`, compuerta de consentimiento y paquete PHP verificado por vectores.
- **Backoffice Monolítico Privado (Laravel Filament + Livewire):** Vive en el mismo proyecto Laravel que la API pública, sirve vistas Livewire exclusivamente en la red privada y emite eventos de webhook hacia Cloudflare Pages al publicar cambios.
- **Servicio de Datos y Analítica (`lead-finder` / Python FastAPI + Polars):** Procesamiento batch y búsquedas con índices ciegos HMAC.

### Capa 4 · Persistencia, Colas, Object Storage S3/R2 e Integración ERP
- **PostgreSQL / MariaDB (Nodo Dedicado Contabo + Backup cifrado en R2/Xeon):** Dinero en `BIGINT`, Row-Level Security (RLS) por `tenant_id`.
- **Contabo Object Storage (S3) + Cloudflare R2:** Blobs cifrados opacos para `calify-fit`, activos estáticos y destino de **auto-backup cifrado** (bases de datos + assets) fuera de la infraestructura primaria de Contabo.
- **Redis:** Colas aisladas por prioridad (`pos-critical`, `odoo-sync`, `provisioning-jobs`, `cf-pages-webhooks`, `backoffice-reports`) con claves hasheadas HMAC.
- **Odoo ERP (Privado):** Maestro único de inventario, contabilidad y DTE con sincronización idempotente desde un único worker dueño.

---

## 3. Infraestructura, Islas de Red, Secretos (SOPS + age + Infisical) y Docker Rootless / K3s

Todo despliegue (`Dockerfile`, `docker-compose.yml`, manifiestos K3s) debe cumplir estas especificaciones:

1. **Ejecución Rootless y Endurecimiento de Contenedores:**
   - Demonio ejecutándose en modo **Rootless** (sin socket `/var/run/docker.sock` montado y sin `privileged: true`).
   - Usuario no-root explícito (`user: "1000:1000"` o UID/GID dedicado por isla/cliente).
   - Sistema de archivos raíz inmutable (`read_only: true`) con `tmpfs` volátil (`noexec,nosuid,nodev`) solo para `/tmp` y `/run`.
   - Eliminación de capacidades (`cap_drop: ["ALL"]`) y `security_opt: ["no-new-privileges:true"]`.

2. **Gestión y Rotación Automática de Secretos (`SOPS + age + Infisical`):**
   - **En repositorios (Git / Terraform / IaC):** Todos los archivos sensibles (`.env.enc`, variables Terraform, llaves iniciales) se cifran con **Mozilla SOPS + llaves `age`**. Prohibido commitear secretos en texto plano.
   - **En tiempo de ejecución (`Infisical`):** Instancia autoalojada de **Infisical** dentro de `net-private-admin` que inyecta secretos dinámicos en memoria (`tmpfs` / permisos `0400` para el UID del contenedor) mediante Infisical Agent / Kubernetes Operator, sin persistir secretos en disco ni variables de imagen.
   - **Rotación Automática:** **Infisical** gestiona políticas de rotación periódica sin caída de servicio (*zero-downtime*) para credenciales dinámicas de PostgreSQL/Redis, llaves de firma HMAC del Gateway Go, tokens de Cloudflare Tunnels y credenciales S3/Cloudflare R2 (con ventana de gracia dual-key para firmas HMAC e índices ciegos).

3. **Segmentación en Islas de Red (`internal: true` / Kubernetes NetworkPolicies):**
   - `net-public-edge`: Cloudflare Pages (CDN), daemons `cloudflared` (túnel saliente) y Gateway Go. Cero puertos públicos entrantes abiertos en Contabo.
   - `net-api-core` (`internal: true`): Gateway Go <-> Backends API REST (Laravel API / FastAPI).
   - `net-private-admin` (`internal: true`): Laravel Filament (Livewire), Odoo ERP, **Infisical** y Plano de control Xeon <-> VPN WireGuard/Tailscale / Cloudflare Access.
   - `net-data-vault` (`internal: true`): PostgreSQL (RLS), MariaDB, Redis y endpoint S3/R2 <-> Solo backends/workers autorizados.
   - `net-workers` (`internal: true`): Workers de colas Redis (incluyendo cola `cf-pages-webhooks`) y procesos batch Python sin puertos HTTP expuestos.
   - `net-observability` (`internal: true`): Prometheus, Loki, Grafana, OpenTelemetry Collector, Wazuh Manager y n8n.

---

## 4. Observabilidad, Auto-Healing, Auto-Rollback y Respaldos S3/R2

### 4.1 Stack de Observabilidad y SIEM/SOAR
- **Telemetría:** Cada servicio expone `/healthz` (liveness), `/readyz` (readiness), métricas Prometheus y logs JSON estructurados recolectados por **Loki + Alloy/Promtail** y trazas vía **OpenTelemetry Collector**.
- **Detección y Respuesta (Wazuh → n8n → Telegram):**
  - **Wazuh** monitorea integridad de archivos (FIM), intentos de intrusión, logs de acceso y anomalías en contenedores/nodos.
  - Ante una alerta crítica, dispara un webhook hacia **n8n** (`net-observability`), que filtra ruido, enriquece la IP y envía alertas interactivas a **Telegram** con botones (*Bloquear IP*, *Aislar Contenedor*, *Falso Positivo*).

### 4.2 Auto-Healing, Auto-Rollback e Higiene de Imágenes
- **Auto-Healing Nivel 1 (Determinista):** Probes de K3s / Healthchecks Docker + unidades `systemd --user` reinician contenedores degradados, reconectan túneles `cloudflared`/workers y banean automáticamente IPs con fallos repetidos de firma HMAC en Gateway Go.
- **Auto-Rollback en Despliegues:**
  - Todo despliegue (en K3s vía `Deployment` con `progressDeadlineSeconds` o en Docker Rootless mediante script de verificación post-deploy) valida `/healthz`, `/readyz` y tasa de errores 5xx en Prometheus durante una ventana de observación (60–120 segundos).
  - Si los probes fallan o se dispara una alerta crítica tras el cambio, se ejecuta **auto-rollback automático** a la versión anterior (`kubectl rollout undo` o restauración de tag inmutable previo) y se notifica en Telegram.
- **Limpieza Automática de Imágenes (Retención 3 a 5 versiones):**
  - Un job programado (`systemd --user` timer / CronJob en K3s) ejecuta limpieza automática de imágenes locales y en el registro privado, conservando estrictamente las **últimas 3 a 5 etiquetas/respaldos funcionales** por servicio y eliminando capas huérfanas (`prune`), evitando que el disco del Xeon o de los VPS Contabo se llene.

### 4.3 Auto-Backup Cifrado de Bases de Datos y Assets en S3 / Cloudflare R2
- **Bases de datos (PostgreSQL / MariaDB):** Dumps incrementales/completos programados comprimidos (`zstd`) y cifrados (`age` con llave gestionada por Infisical) subidos automáticamente hacia **Cloudflare R2** y **Contabo Object Storage (S3)**, con copia verificada hacia el almacenamiento local del **Xeon** (regla 3-2-1).
- **Assets y Blobs:** Sincronización continua e incremental (`rclone` / S3 sync) de archivos subidos y blobs cifrados de `calify-fit` hacia bucket inmutable con versionado y ciclo de vida en **Cloudflare R2**.
- **Verificación de Restauración:** Job mensual automatizado en el Xeon que descarga el último backup cifrado desde R2, lo restaura en un contenedor efímero y valida integridad de esquemas/filas.

### 4.4 Orquestación Autónoma (`n8n`)
- **Agentes de Atención (WhatsApp / Telegram):** Responden consultas comerciales, cotizaciones y soporte L1 por paquete/vertical.
- **Regeneración Dinámica de Cloudflare Pages (Astro) por Webhooks:** Observadores en Laravel encolan en Redis (`cf-pages-webhooks`) un trigger con debounce hacia el Deploy Hook de Cloudflare Pages cada vez que se crea o edita contenido público, páginas o funcionalidades.
- **Despliegue Bajo Demanda desde el Portal Hefesto (Ej. Paquete Taller Mecánico):** Al confirmarse el pago, `n8n` instancia vía runner acotado (sin `docker.sock` expuesto) la isla Docker Rootless / namespace K3s del cliente, crea su proyecto/secreto aislado en **Infisical**, aplica RLS en PostgreSQL, enlaza Gateway Go + Cloudflare Tunnel + `net-observability`, dispara el webhook de build en Cloudflare Pages y envía credenciales por WhatsApp/Telegram.

---

## 5. Autoescalado Automático en Contabo (Xeon Control + Terraform + K3s)

1. **Plano de Control (Servidor Xeon + Nodo Master K3s):** Enlazado vía **WireGuard/Tailscale** al clúster **K3s** en Contabo.
2. **Escalamiento Intra-Nodo (HPA):** Multiplica réplicas stateless (`cloudflared`, `Gateway Go`, `Laravel API`, `FastAPI`) dentro de los nodos activos.
3. **Escalamiento Multi-Nodo (`Prometheus → n8n → Terraform + Cloud-Init`):** Ante saturación sostenida (`> 75%` CPU/RAM por 10 min o pods `Pending`), `n8n` descifra el estado/variables con `SOPS + age`, ejecuta `terraform apply` (`contabo/contabo`) con tope de presupuesto; `Cloud-Init` endurece el VPS, lo une a WireGuard, lo autentica contra **Infisical** e instala **K3s rootless** en < 3 minutos. Al bajar la carga, ejecuta `kubectl drain` y `terraform destroy`.