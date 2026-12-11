# Seguridad Pública — Ilustre Municipalidad de Graneros

Sistema **CAD** (despacho asistido por computador) de la Dirección de Seguridad Pública:
recibe el incidente, lo despacha al móvil disponible, sigue el procedimiento paso a paso y
deja el registro para los reportes de gestión.

**Stack:** PHP 8.5 · Laravel 13 · Filament 5 · Livewire 4 · Tailwind 4 · FrankenPHP/Octane ·
MariaDB · Redis · Reverb (tiempo real) · Horizon (colas) · OSRM (ruteo) · Pest 4 ·
Docker Compose.

Seis servicios: `app`, `worker`, `reverb`, `db`, `redis` y `osrm`. El panel queda en
`http://localhost:8071`.

## Qué hace

| | |
| --- | --- |
| **Despacho** | La central recibe el incidente, ve qué móviles hay disponibles y despacha. Estados en vivo por Reverb: aceptado, en sitio, cerrado. |
| **Mapa operativo** | Posición de los vehículos sobre el mapa, con ruteo propio (OSRM) — sin depender de un servicio externo ni pagar por trayecto. |
| **App de terreno** | El funcionario acepta el procedimiento, marca llegada, adjunta fotos y completa los pasos desde el teléfono; también abre rondas, cursa infracciones, deriva y tiene botón de pánico. Entra con token (Sanctum, capacidad `terreno`) y solo con turno abierto, no con contraseña. |
| **App de terreno (APK)** | Además del navegador, se entrega como APK de Android que compila el CI al etiquetar una versión (`.github/workflows/apk.yml`), apuntando al servidor que se le indique. |
| **Denuncia ciudadana** | Formulario público en `/denuncia` para que el vecino reporte, sin cuenta; consulta del folio en `/consultar`; y `/ubicacion/{token}`, con el que la central le pide la ubicación al denunciante por un enlace de un solo uso. |
| **Turnos y flota** | Turnos con sus ocupantes y vehículos, cargas de combustible, inventario del móvil y su verificación por turno. |
| **Reportes** | Operación y tendencias, para la cuenta pública y la toma de decisiones. |
| **Cámaras** | API de ingesta para que el sistema de cámaras levante incidentes. |

## Datos personales

Trata denuncias e incidentes: dato sensible bajo la **Ley 21.719**.

- Acceso por rol (Shield), con policy en cada recurso.
- **Acreditación de edad ARCOP** como página propia del panel: el ciclo de derechos del
  titular no es una casilla, es un flujo con su registro.
- Segundo factor obligatorio en el panel, con límite de intentos.
- La cookie de «Recordarme» **ya no autentica en ninguna ruta**: se descarta antes de que
  ningún guard llegue a mirarla. Antes se saltaba directo al segundo factor con el correo
  del último que entró a la vista.
- **Rotar la contraseña cierra las sesiones abiertas con la anterior**, también las de
  fuera del panel (`authenticateSessions()` sobre el grupo `web`). La única ruta exenta es
  la autorización de canales de Reverb, que tiene guard dual y reventaría con 500.
- Lo que se le sirve a una sesión abierta **no queda en la caché del navegador**
  (`sin-cache`): volver atrás tras cerrar sesión no muestra una denuncia.
- La **política de contenido** la escribe `spatie/laravel-csp` desde presets tipados
  (`config/csp.php`), con nonce por petición; ya no hay una cadena de CSP armada a mano.
  Hay dos presets: el estricto del sitio y el del panel
  (Filament necesita `unsafe-eval`). Ninguna otra superficie lo concede.

## Desarrollo

```bash
make init      # construye y levanta todo de cero (migra y siembra vía entrypoint)
make up        # levanta los seis servicios
make migrate   # aplica las migraciones pendientes
make test      # suite Pest (7049+ pruebas) en BD aislada sistema_test
make stan      # PHPStan nivel 8, sin baseline
make e2e       # Playwright
```

`make help` lista todo. En producción vive como isla en el VPS municipal y está publicado en
`https://seguridad.municipalidadgraneros.cl` (verificado 2026-11-30).

### Puertos

Ningún servicio se publica en toda interfaz. `app` (8071) y `reverb` (8080) van a **dos
binds fijos**: `127.0.0.1`, para el navegador de este equipo, y `${TAILSCALE_IP}`, para el
resto de la tailnet. El valor por omisión de `TAILSCALE_IP` es `127.0.0.2` —loopback, que
existe en cualquier máquina— y nunca la IP de un equipo concreto: horneada, rompe en otro.
Para llegar por la tailnet, se define `TAILSCALE_IP` en el `.env` local de **ese** equipo
con la IP de su propia interfaz `tailscale0` (`tailscale ip -4`). El `3306` de `db` sale
por `8072` con la misma idea, vía `MARIADB_BIND_HOST`, documentada en `.env.example`. Un
cambio en esas variables no se aplica en caliente: hace falta `docker compose up -d`.

### Migraciones

En desarrollo el entrypoint migra y siembra en cada arranque. **En producción no**: solo
avisa si hay pendientes. Aplicarlas lo decide el despliegue
(`.github/workflows/imagen.yml`), que respalda la base antes y exige
`APLICAR_MIGRACIONES`. Un contenedor que migra al arrancar cambia el esquema de producción
sin que nadie lo haya revisado y sin red. El SQL revisado vive en `docs/migraciones/` y el
procedimiento completo en [`docs/DESPLIEGUE.md`](docs/DESPLIEGUE.md).

## Experiencia de uso

- **Navegación sin recargas.** El panel corre en modo SPA (`->spa()` de Filament) y las
  vistas propias navegan con `wire:navigate`: se cambia de sección sin volver a cargar
  la página entera.
- **Sistema de diseño compartido** (`laravel-muni-ui` `^0.18`): los mismos componentes,
  colores y tipografía que el resto del ecosistema municipal, con el cinturón
  institucional.
- **Animación con Motion One**, que respeta `prefers-reduced-motion`: quien pide menos
  movimiento no lo recibe.
- **Instalable como PWA**, con service worker: se agrega a la pantalla de inicio y
  arranca como una aplicación más.
- **Tours guiados** para el funcionario que entra por primera vez, en vez de un manual
  que nadie lee.
- **Tiempo real por Reverb**: lo que cambia en un puesto aparece en los demás sin
  recargar ni consultar cada pocos segundos.
- **Trazabilidad**: cada cambio queda registrado (activitylog) y se consulta desde el
  propio panel.
- **Permisos por rol** con Shield, y policy en cada recurso: un permiso que se activa
  se aplica de verdad, no solo se ve como casilla.

## Documentación

- **`CLAUDE.md`** — guía operativa del repo: comandos, gotchas y pendientes.
- `docs/` — documentación técnica, decisiones de diseño y planes.
