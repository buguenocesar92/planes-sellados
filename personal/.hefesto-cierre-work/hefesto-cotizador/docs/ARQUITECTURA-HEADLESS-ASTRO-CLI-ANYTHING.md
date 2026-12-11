# Arquitectura Headless Zero-Exposure: Filament Auto-API + Preset `astro-react` + `CLI-Anything`

> **Documento de Arquitectura Oficial — `hefesto-scaffold`**
> Guía técnica de la arquitectura desacoplada de **Hefesto Scaffolding** que integra **Laravel 13 + Filament 5** como CMS privado *Zero-Exposure* (solo accesible vía VPN Tailscale / Cloudflare Tunnel), exposición automática de APIs REST protegidas por scopes, generación estática e islas dinámicas con **Astro 7 + React 19** en **Cloudflare Pages**, y el arnés agéntico **`CLI-Anything`** (`./scaffold architect` + `cli-anything-hefesto`).

---

## 1. Visión General

`hefesto-scaffold` resuelve el dilema entre **productividad de administración** (Filament 5 sobre Laravel 13), **seguridad operacional extrema** (*Zero-Exposure* sin puertos ni paneles administrativos abiertos a internet público) y **rendimiento global en el Edge** (Astro 7 SSG + islas interactivas en React 19 sobre Cloudflare Pages).

Los cuatro pilares de esta arquitectura son:

1. **CMS Privado Zero-Exposure (Laravel 13 + Filament 5)**:
   - El panel administrativo (`/admin`) **jamás se expone a internet público**.
   - El acceso humano a `/admin` está restringido exclusivamente a la red privada VPN (**Tailscale CGNAT `100.64.0.0/10`**, loopback o CIDRs internos autorizados) cuando `HEFESTO_ADMIN_VPN_ONLY=true`.
2. **Auto-API REST Dinámica de Filament (`/api/v1/schema` y `/api/v1/resources/{resource}`)**:
   - Sin necesidad de escribir controladores manuales por cada entidad, `FilamentResourceInspector` descubre los Resources de Filament (o modelos en `app/Models`) y `AutoFilamentApiController` expone automáticamente su esquema y registros en `/api/v1/schema`, `/api/v1/resources/{resource}` y `/api/v1/resources/{resource}/{slug}`.
   - Protegida por doble candado: **perímetro de red** (`EnsureVpnOrTunnelAccess`: VPN Tailscale o cabeceras de **Cloudflare Tunnel Service Token** `CF-Access-Client-Id` / `CF-Access-Client-Secret`) + **autenticación criptográfica SHA-256 con scopes** (`HeadlessApiToken` con `Bearer <TU_TOKEN>` y scopes `read:ssg`, `write:cms`, `*`).
3. **Preset `--frontend=astro-react` (Astro 7 + React 19 SSG Dinámico)**:
   - Genera un proyecto frontend en `frontend/` con **Astro 7 (`output: 'static'`) + React 19 + Tailwind CSS 4**.
   - En *build-time*, `src/lib/hefesto-api.ts` consume `/api/v1/schema` y `/api/v1/resources/{resource}` a través de Cloudflare Tunnel o VPN, generando automáticamente todas las rutas estáticas (`src/pages/[resource]/[slug].astro` vía `getStaticPaths()`) e hidratando islas interactivas en React 19 (`src/components/ResourceExplorer.tsx`).
   - Incluye *fallback* local determinista para garantizar builds resilientes incluso sin conectividad al backend.
4. **Arnés Agéntico `CLI-Anything` (`./scaffold architect` + `cli-anything-hefesto`)**:
   - Convierte a `hefesto-scaffold` en una plataforma 100 % operable tanto por humanos (entrevista adaptativa interactiva) como por agentes de IA (contrato JSON determinista, sin TTY, con aprovisionamiento automatizado de Cloudflare Pages y GitHub Actions).

---

## 2. Flujo Automático de Extremo a Extremo

```mermaid
sequenceDiagram
    autonumber
    actor Operador as Operador (Tailscale VPN)
    participant Admin as Filament 5 (/admin)<br/>Zero-Exposure
    participant Inspector as FilamentResourceInspector &<br/>AutoFilamentApiController
    participant Observer as AutoHeadlessRebuildObserver &<br/>CloudflareGitRebuilder
    participant GitHub as GitHub Actions /<br/>Cloudflare Pages Build
    participant Edge as Cloudflare Pages Edge<br/>(Astro 7 + React 19)

    Operador->>Admin: Entra a /admin por VPN (100.64.0.0/10)<br/>HEFESTO_ADMIN_VPN_ONLY=true
    Operador->>Admin: Crea Resource en Filament o guarda registro Eloquent
    Admin->>Inspector: Registra modelo / actualiza datos
    Note over Inspector: Expone automáticamente:<br/>GET /api/v1/schema<br/>GET /api/v1/resources/{resource}<br/>GET /api/v1/resources/{resource}/{slug}
    Admin->>Observer: Evento Eloquent saved / deleted
    Observer->>GitHub: POST repository_dispatch<br/>(event_type: "hefesto-scaffolding-updated")<br/>y/o Cloudflare Pages Deploy Hook
    GitHub->>Inspector: Build SSG solicita /api/v1/schema y /api/v1/resources/*<br/>(CF-Access-Client-Id/Secret + Bearer Token read:ssg)
    Inspector-->>GitHub: JSON con esquema y registros publicados
    GitHub->>Edge: Compila getStaticPaths() + Islas React 19 y despliega en Edge
```

### Paso 1: Operación privada del CMS por VPN (Zero-Exposure)
- El operador se conecta a la red privada **Tailscale** (`100.64.0.0/10`) e ingresa a `/admin`.
- El middleware `EnsureVpnOrTunnelAccess` verifica que la IP de origen pertenezca a `HEFESTO_VPN_ALLOWED_CIDRS` (`100.64.0.0/10,127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16`).
- Cualquier intento de acceso a `/admin` desde internet público recibe inmediatamente un `403 Forbidden (Zero-Exposure Policy)`.

### Paso 2: Introspección y exposición automática de la API REST
- Al crear un nuevo Resource en `app/Filament/Resources/*Resource.php` (o un modelo Eloquent en `app/Models/*.php`), `FilamentResourceInspector` inspecciona sus columnas, tipos, atributos `fillable`, relaciones y metadatos de navegación.
- `AutoFilamentApiController` expone de inmediato y sin configuración manual:
  - `GET /api/v1/schema`: Catálogo de todos los recursos disponibles, sus slugs, etiquetas y definición de campos.
  - `GET /api/v1/resources/{resource}`: Colección paginada de registros del recurso (filtrando automáticamente borradores o registros no publicados si existen columnas `is_published` o `status`).
  - `GET /api/v1/resources/{resource}/{slug}`: Detalle de un registro individual por `slug` o clave primaria (`id`).
  - `POST /api/v1/rebuild`: Endpoint protegido (`scope: write:cms`) para forzar manualmente la reconstrucción del frontend estático.
- Todas las rutas `/api/v1/*` exigen:
  1. Pasar el middleware `EnsureVpnOrTunnelAccess` (conexión desde VPN Tailscale o cabeceras válidas de Cloudflare Access Service Token: `CF-Access-Client-Id` y `CF-Access-Client-Secret`).
  2. Pasar la verificación de `HeadlessApiToken` mediante cabecera `Authorization: Bearer ${HEFESTO_API_TOKEN:?}` con scope `read:ssg` (para lectura SSG) o `write:cms` (para mutaciones/rebuilds).

### Paso 3: Disparo automático de reconstrucción (`AutoHeadlessRebuildObserver` + `CloudflareGitRebuilder`)
- Cuando un operador crea, edita o elimina un registro desde Filament, `AutoHeadlessRebuildObserver` detecta el cambio en el modelo y delega en `CloudflareGitRebuilder`.
- `CloudflareGitRebuilder` aplica un candado de enfriamiento (*cooldown / debounce* en caché, por defecto 60 s) para agrupar ediciones consecutivas en un único despliegue y ejecuta:
  1. **GitHub `repository_dispatch`**: Envía `POST https://api.github.com/repos/<owner>/<repo>/dispatches` con `event_type: "hefesto-scaffolding-updated"` y el payload del recurso/registro modificado.
  2. **Cloudflare Pages Deploy Hook** (si `CLOUDFLARE_PAGES_DEPLOY_HOOK_URL` está configurado): Invoca el webhook directo de Cloudflare Pages.

### Paso 4: Compilación SSG en GitHub / Cloudflare Pages y publicación en el Edge
- El workflow de GitHub Actions o el builder de Cloudflare Pages inicia la compilación del preset `astro-react` (sobre Node 24).
- Durante `astro build`, `src/pages/[resource]/[slug].astro` ejecuta `getStaticPaths()`, que consulta `/api/v1/schema` y `/api/v1/resources/{resource}` enviando el token Bearer (`HEFESTO_API_TOKEN`) y las credenciales del túnel de Cloudflare (`CF_ACCESS_CLIENT_ID` y `CF_ACCESS_CLIENT_SECRET`).
- Astro genera el HTML estático de cada recurso y página de detalle, hidrata las islas interactivas en React 19 (`ResourceExplorer.tsx`) y publica el sitio actualizado en la red global de Cloudflare Pages en segundos.

---

## 3. Configuración de Variables de Entorno (`.env`)

Todas las credenciales deben inyectarse mediante variables de entorno o secretos de CI/CD (jamás hardcodeadas en el repositorio):

```dotenv
# --- Zero-Exposure: VPN & Cloudflare Tunnel ---
HEFESTO_ADMIN_VPN_ONLY=true
HEFESTO_VPN_ALLOWED_CIDRS="100.64.0.0/10,127.0.0.1/32,::1/128,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"
CF_ACCESS_SERVICE_TOKEN_ID="${CF_ACCESS_SERVICE_TOKEN_ID:-}"
CF_ACCESS_SERVICE_TOKEN_SECRET="${CF_ACCESS_SERVICE_TOKEN_SECRET:-}"

# --- Headless Auto-API & Cooldown ---
HEFESTO_HEADLESS_API_ENABLED=true
HEFESTO_REBUILD_COOLDOWN_SECONDS=60

# --- Disparo Automático hacia Cloudflare Pages y GitHub ---
CLOUDFLARE_PAGES_DEPLOY_HOOK_URL="${CLOUDFLARE_PAGES_DEPLOY_HOOK_URL:-}"
GITHUB_DISPATCH_REPO="buguenocesar92/mi-sitio-astro"
GITHUB_DISPATCH_TOKEN="${GITHUB_DISPATCH_TOKEN:-}"
```

### Gestión de Tokens Headless por CLI (`hefesto:api-token`)

El comando Artisan `hefesto:api-token` permite crear, listar y revocar tokens de API almacenados con hash SHA-256 en la tabla `headless_api_tokens`:

```bash
# Crear un token de solo lectura para compilación SSG en Astro / Cloudflare Pages
php artisan hefesto:api-token create astro-ssg --scopes=read:ssg --json

# Crear un token con permisos de reconstrucción y administración CMS
php artisan hefesto:api-token create ci-deployer --scopes=read:ssg,write:cms --expires-days=90 --json

# Listar tokens activos e inspeccionar su último uso
php artisan hefesto:api-token list --json

# Revocar un token existente por nombre o ID
php artisan hefesto:api-token revoke astro-ssg --json
```

---

## 4. Guía de `CLI-Anything` y Recomendador de Arquitectura (`./scaffold architect`)

`hefesto-scaffold` incorpora un sistema de entrevista arquitectónica y aprovisionamiento automatizado inspirado en el estándar **CLI-Anything**, permitiendo que tanto desarrolladores humanos como agentes autónomos (Claude Code, Antigravity, Cursor, Codex) diseñen, generen y conecten proyectos de extremo a extremo.

### 4.1 Modo Interactivo (Para Humanos)

Al ejecutar el recomendador sin banderas de automatización, `./scaffold architect` inicia una entrevista adaptativa en español que analiza el objetivo del proyecto, el nivel de exposición de seguridad, la frecuencia de cambios editoriales y el tráfico esperado:

```bash
./scaffold architect
```

Durante la entrevista:
1. Evalúa si el proyecto requiere **CMS Headless Zero-Exposure + Astro 7 SSG (`astro-react`)**, **SPA SSR interna (`inertia-react`)**, **Full-Stack TALL (`livewire`)** o **API pura (`api-only`)**.
2. Emite un dictamen arquitectónico justificando el stack recomendado, los módulos sugeridos, la topología de red (Tailscale VPN + Cloudflare Tunnel) y el pipeline de CI/CD.
3. Ofrece ejecutar inmediatamente la generación del proyecto y la conexión con GitHub / Cloudflare Pages.

### 4.2 Modo Agente / JSON Determinista (Sin TTY)

Para agentes de IA y pipelines automatizados, `./scaffold architect` expone contratos JSON puros sin requerir interacción humana:

```bash
# 1. Obtener el esquema completo de preguntas, opciones válidas y reglas de decisión en JSON
./scaffold architect --esquema-preguntas --json

# 2. Evaluar respuestas desde un archivo JSON y obtener el dictamen de arquitectura en JSON
./scaffold architect --answers=respuestas.json --json

# 3. Evaluar respuestas, generar el proyecto completo y conectar el pipeline de Cloudflare Pages / GitHub
./scaffold architect \
  --answers=respuestas.json \
  --json \
  --generar \
  --nombre=mi-plataforma-headless \
  --destino=/ruta/destino \
  --conectar-cloudflare \
  --github-repo=buguenocesar92/mi-plataforma-headless \
  --cf-project=mi-plataforma-headless \
  --api-url=https://panel.mi-dominio.cl/api/v1
```

Ejemplo de archivo `respuestas.json`:

```json
{
  "tipo_proyecto": "sitio_corporativo_catalogo_headless",
  "requiere_panel_admin": true,
  "exposicion_admin": "vpn_zero_exposure",
  "seo_y_velocidad_edge": "critico_cloudflare_pages",
  "interactividad_frontend": "islas_react_astro",
  "frecuencia_actualizacion": "editorial_con_rebuild_automatico"
}
```

### 4.3 Arnés Python `CLI-Anything` (`agent-harness` / `cli-anything-hefesto`)

En el directorio `agent-harness/` se incluye el paquete Python instalable **`cli-anything-hefesto`**, diseñado bajo la especificación de herramientas nativas para agentes:

```bash
# Instalación en modo editable dentro de un entorno virtual
pip install -e ./agent-harness

# Inspeccionar el esquema de la entrevista arquitectónica en JSON
cli-anything-hefesto --json architect schema

# Ejecutar recomendación arquitectónica pasando respuestas en JSON
cli-anything-hefesto --json architect recommend --answers-file respuestas.json

# Generar un proyecto completo con el preset astro-react y configuración Cloudflare
cli-anything-hefesto --json scaffold generate \
  --name mi-portal-astro \
  --frontend astro-react \
  --output-dir /tmp/mi-portal-astro \
  --github-repo buguenocesar92/mi-portal-astro \
  --cf-project mi-portal-astro

# Gestionar tokens Headless API del backend desde el arnés agéntico
cli-anything-hefesto --json token create --name astro-ssg --scopes read:ssg

# Disparar reconstrucción remota o consultar el estado del esquema Headless
cli-anything-hefesto --json cms schema
```

---

## 5. Estructura del Preset `--frontend=astro-react`

Cuando se genera un proyecto con `./scaffold nuevo mi-proyecto --frontend=astro-react` (o mediante `./scaffold architect --generar`), el generador inyecta la siguiente estructura desacoplada en `frontend/`:

| Archivo / Directorio | Responsabilidad |
| :--- | :--- |
| `frontend/package.json` | Configuración de **Astro 7**, **React 19**, `@astrojs/react` y **Tailwind CSS 4** (requiere Node >= 22.23.4 / Node 24). |
| `frontend/astro.config.mjs` | Configuración `output: 'static'` con integración React 19 lista para Cloudflare Pages. |
| `frontend/src/lib/hefesto-api.ts` | Cliente TypeScript de build-time que consulta `/api/v1/schema` y `/api/v1/resources/{resource}` enviando `Authorization: Bearer <TU_TOKEN>` y cabeceras `CF-Access-Client-Id` / `CF-Access-Client-Secret`, con fallback local automático. |
| `frontend/src/pages/index.astro` | Portada generada dinámicamente con el catálogo de recursos descubiertos en Filament. |
| `frontend/src/pages/[resource]/index.astro` | Listado estático por cada Resource de Filament, hidratando el buscador e isla interactiva `ResourceExplorer.tsx`. |
| `frontend/src/pages/[resource]/[slug].astro` | Páginas estáticas de detalle generadas vía `getStaticPaths()` para cada registro publicado en Filament. |
| `frontend/src/components/ResourceExplorer.tsx` | Isla interactiva en **React 19** con filtrado instantáneo, búsqueda por texto y visualización de atributos del recurso. |
| `.github/workflows/deploy-cloudflare-pages.yml` | Workflow de GitHub Actions que escucha `push` a `main`, `workflow_dispatch` y `repository_dispatch: [hefesto-scaffolding-updated, cms-updated]` para compilar con Node 24 y desplegar en Cloudflare Pages. |
