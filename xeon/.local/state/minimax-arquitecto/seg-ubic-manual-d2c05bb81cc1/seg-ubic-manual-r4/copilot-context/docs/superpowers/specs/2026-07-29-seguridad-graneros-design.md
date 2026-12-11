# Seguridad Graneros — diseño

**Fecha:** 2026-07-29
**Estado:** aprobado
**Sistema:** central de despacho municipal (CAD) para la Dirección de Seguridad Pública
de la Municipalidad de Graneros.

---

## 1. Problema

Hoy el despacho de seguridad pública se opera con Excel más WhatsApp y llamadas: el
operador ve una cámara o recibe una denuncia, llama o escribe a la patrulla que cree más
cercana, la patrulla va al lugar y no queda registro estructurado de nada. No hay tiempo
de reacción medible, no hay trazabilidad de quién atendió qué, y no hay forma de saber
en qué zonas se concentran los incidentes.

## 2. Alcance

Sistema **autónomo dentro del ecosistema municipal de Graneros**: base de datos propia,
contenedores propios, cero dependencias de código con Licencias, OMIL Discapacidad o
Feria Control. Lo único compartido es el paquete `muni-graneros/laravel-muni-shared`
(RUT, coordenadas, resolver de personas) y `laravel-muni-ui` para la identidad visual
institucional.

### Relación con `alerta-graneros`

`alerta-graneros` (Cloudflare + Hono + D1) es la central de emergencias por temporal:
reporte ciudadano, triage, asignación a cuadrilla. Se solapa conceptualmente con este
sistema, pero **son sistemas separados y no se tocan**: distinto stack, distinto dueño
operativo, distinto recurso despachado (cuadrilla de emergencia vs. patrulla con GPS).
Decisión tomada explícitamente; no se planifica integración.

### Fases

| Fase | Contenido | Estado |
|---|---|---|
| 1 | Modelo de datos, gestión administrativa, flujo de creación y asignación | **Este spec** |
| 2 | Tiempo real (Reverb): posición de patrullas y asignaciones sin refrescar | Posterior |
| 3 | PWA del patrullero, GPS continuo, **canal ciudadano público** | Posterior |
| 4 | Mapa en vivo del operador y mapa de calor histórico | Posterior |

Fuera de todas las fases por ahora: SSO Keycloak del ecosistema y despliegue en el VPS
de AncondaWeb.

## 3. Generación del proyecto

Generado desde el scaffold con su propio generador, no copiando archivos:

```bash
cd ~/Dev/scaffold-laravel-filament-pwa
./scaffold new "Seguridad Graneros" ~/Dev --shared=muni --no-up
```

Resultado: `~/Dev/seguridad-graneros`, app en `:8071`, base de datos en `:8072`,
contenedores/red/volúmenes renombrados sin colisión con el resto del ecosistema.

### Qué aporta el scaffold (no se reimplementa)

Laravel 13, Filament 5 con Shield 4 y `spatie/permission`, PHP 8.4, Octane sobre
FrankenPHP, MariaDB, Redis, activity log, MFA por correo, sistema de onboarding con
tours, autenticación propia en `routes/web.php` con throttle, `EncryptedSeguro` para
cifrado en reposo, `App\Support\Geocoder` (Nominatim + Photon, gratis y sin API key),
`App\Support\Coordenadas`, Pest, Playwright y el `Makefile` de operación.

### Qué NO aporta, pese a lo que dice su README

Verificado en el código, no en la documentación:

- `SincronizarOfflineAction` y el trait `SincronizaOffline` **no existen**.
- La PWA es un cascarón: `public/sw.js` cachea `/offline`, `/css/pwa.css` y `/js/pwa.js`,
  y **ninguno de los tres existe**; `manifest.webmanifest` apunta a `start_url:
  /fiscalizar`, ruta inexistente.
- No hay Reverb ni Echo (los monta la Fase 2) ni librería de mapas (Fase 4).

Consecuencia: en la Fase 3 la PWA del patrullero se **construye**, reutilizando el
manifest y el service worker como punto de partida. No es un bloqueo, pero dimensiona
esa fase correctamente.

## 4. Convenciones

Las de los sistemas municipales de Graneros, verificadas leyendo `licencias-graneros` y
`feria-graneros`:

- Modelos en español, singular: `Incidente`, `Patrulla`, `TipoIncidente`.
- Enums en `App\Enums`, casos en TitleCase, respaldados por string en minúscula, con
  método `label()`.
- Roles como constantes en `App\Support\Roles`; nunca literales sueltos en `hasRole()`.
- Migraciones con nombre descriptivo en español.
- Tests en español, `tests/Feature/*Test.php`.
- `declare(strict_types=1)` en todo archivo nuevo.

## 5. Arquitectura

Tres superficies separadas:

```
Panel Filament /admin          operador · supervisor · jefatura · administrador
PWA del patrullero (Fase 3)    fuera de Filament, rutas propias
Canal ciudadano (Fase 3)       público, fuera de Filament
```

El patrullero **nunca entra al panel**: no tiene el permiso `access_panel_admin` y
`AdminPanelProvider` lo rechaza.

Contenedores: los del scaffold más **`osrm`** (ver §8).

### Aislamiento

Un test candado `AislamientoDominioTest`, calcado del de Feria, verifica que esta base
de datos no contenga tablas, vistas, roles ni permisos de los otros dominios
municipales. Es una obligación de la Ley 21.719, no una preferencia de estilo.

## 6. Modelo de datos (Fase 1)

### `tipos_incidente`

Catálogo administrable desde el panel: la Muni cambia su tipología sin deploy.

```
id, codigo (único), nombre, color, prioridad_sugerida, activo, orden, timestamps
```

El tipo (robo, riña, VIF, comercio ambulante, ruidos molestos…) se separa
deliberadamente del **origen** del aviso. `alerta_camara` no es un tipo de delito: una
cámara puede ver un robo o una riña. Mezclarlos hace que el histórico no se pueda
desagregar después.

### `patrullas`

```
id, codigo (único, "P-01"), nombre, estado (EstadoPatrulla), user_id (nullable),
ultima_lat, ultima_lng (decimal 10,7), ultima_actualizacion, activa, timestamps
```

`user_id` es el **tripulante actual**, un dato volátil de operación.

### `patrulla_turnos`

Quién tripuló qué móvil y cuándo. Índice en `(patrulla_id, finalizado_en)`.

```
id, patrulla_id, user_id, iniciado_en, finalizado_en (nullable), timestamps
```

### `incidentes`

```
id, folio (único, "2026-000123"),
tipo_incidente_id, origen (OrigenIncidente), descripcion,
direccion, latitud, longitud (decimal 10,7), origen_ubicacion (ProcedenciaUbicacion),
estado (EstadoIncidente), prioridad (Prioridad),
reportado_por (cifrado), reportante_telefono (cifrado), reportante_rut_norm (cifrado, nullable),
registrado_por_user_id, patrulla_id (nullable), atendido_por_user_id (nullable),
asignado_en, aceptado_en, en_sitio_en, resuelto_en, cancelado_en, motivo_cancelacion,
timestamps
```

Índices en `estado`, `created_at`, `tipo_incidente_id`, `patrulla_id` y
`(latitud, longitud)`.

Dos decisiones que importan:

- Los datos del reportante usan el cast `EncryptedSeguro`: son PII bajo Ley 21.719.
- `atendido_por_user_id` se **congela al asignar**. Sin él, un incidente de hace seis
  meses apuntaría al conductor actual del móvil y el histórico mentiría.

### `incidente_notas`

```
id, incidente_id, user_id, nota, timestamps
```

### `enlaces_ubicacion`

Soporte del enlace de un solo uso para capturar el GPS del afectado (§9).

```
id, incidente_id, token_hash, expira_en, usado_en (nullable), ip_hash (nullable),
creado_por_user_id, timestamps
```

Se guarda **solo el hash** del token; el valor en claro existe únicamente en la
respuesta que el operador copia.

### Declarado para Fase 3, no construido ahora

`posiciones_patrulla` (rastro histórico del GPS) más un comando programado que lo purga
a los 30 días. En Fase 1 la posición de una patrulla se fija a mano desde el panel o por
seeder, de modo que el despacho por cercanía es probable antes de que exista el GPS.

## 7. Máquina de estados

### `EstadoIncidente`

```
sin_confirmar → pendiente → asignado → aceptado → en_sitio → resuelto
                     └──────────── cancelado ────────────┘
```

`cancelado` es alcanzable desde cualquier estado salvo `resuelto`.

Dos estados se agregan sobre la propuesta original:

- **`aceptado`**: separa "la central asignó" de "la patrulla acusó recibo". Sin él no se
  puede medir el tiempo de reacción, que es la métrica central de un CAD.
- **`sin_confirmar`**: puerta de entrada del canal ciudadano de Fase 3, para que una
  avalancha de falsas alarmas no tape el tablero de despacho.

### `EstadoPatrulla`

```
disponible | en_camino | en_sitio | fuera_servicio
```

### Enums de apoyo

```
OrigenIncidente        camara | llamada | whatsapp | presencial | radio | ciudadano | otro
ProcedenciaUbicacion   geocodificada | manual | afectado
Prioridad              baja | media | alta
```

`ciudadano` es el único origen que puede nacer en estado `sin_confirmar`, y solo lo
produce el canal público de Fase 3.

Derivado por las mismas transiciones: acepta → `en_camino`, marca en sitio → `en_sitio`,
resuelve → `disponible`.

### `Despachador`

Las transiciones **no viven en la capa de UI**. `App\Services\Despacho\Despachador` es el
único autorizado a mover un incidente de estado: sella timestamps, actualiza la patrulla,
congela `atendido_por_user_id` y deja rastro en activity log. Filament, la PWA de Fase 3
y los tests llaman al mismo servicio. Cada transición valida su origen: no se puede
marcar "en sitio" un incidente que nadie aceptó.

## 8. Despacho por cercanía

Contenedor `osrm` con la imagen oficial `ghcr.io/project-osrm/osrm-backend`, perfil
`car`, algoritmo MLD. Self-hosted y gratuito: sin costo por uso a escala.

Los datos no son Chile entero. Un `make osrm-datos`, de una sola vez, baja el extracto de
Geofabrik y lo **recorta a un bbox alrededor de Graneros** (aprox. `-70.90,-34.20` a
`-70.60,-33.95`) con `osmium-tool` en un contenedor descartable, y recién entonces corre
`osrm-extract` / `osrm-partition` / `osrm-customize`. Resultado: grafo de pocos MB,
preprocesamiento de segundos, arranque instantáneo. Artefactos en `docker/osrm/data/`,
git-ignorado.

```
App\Services\Despacho\Contracts\CalculadorProximidad
  └── masCercanas(float $lat, float $lng, Collection $patrullas): Collection
        // ordenadas; cada elemento con distancia_m, duracion_s y si es estimada

App\Services\Despacho\OsrmProximidad          // /table/v1/car/… un request para N patrullas
App\Services\Despacho\HaversineProximidad     // línea recta, sin dependencias
App\Services\Despacho\ProximidadResiliente    // decorador: intenta OSRM, degrada
```

**La degradación es el punto, no un extra.** `ProximidadResiliente` llama a OSRM con
timeout de 2 s y sin reintentos; ante timeout, 5xx o respuesta malformada cae a
haversine, registra el evento y **marca el resultado como estimado**. Una central de
emergencia no puede dejar de despachar porque se cayó un contenedor, y el operador tiene
que ver que ese ETA es aproximado en vez de creerle.

Candidatas: patrullas `activa` en estado `disponible`. En Fase 3 se suma el filtro de
frescura (`ultima_actualizacion` menor a 5 minutos). Graneros opera menos de diez
móviles, así que no hace falta prefiltrar por bounding box antes de consultar a OSRM.

La sugerencia es **orientativa**: el operador ve las tres mejores con distancia y ETA y
puede asignar cualquier otra. El sistema nunca asigna solo.

## 9. Ubicación del incidente

Tres procedencias, registradas en `origen_ubicacion` para que el histórico sea honesto:

1. **Geocodificada**: el operador escribe la dirección, `App\Support\Geocoder` resuelve
   lat/lng y quedan visibles y corregibles a mano.
2. **Manual**: el operador ajusta las coordenadas.
3. **Del afectado**: vía enlace de un solo uso.

### Enlace de ubicación

```
GET  /ubicacion/{token}   → página pública mínima
POST /ubicacion/{token}   → recibe lat/lng
```

El operador genera el enlace desde el incidente y se lo envía al denunciante por
WhatsApp o SMS. Blindaje:

- Token de 32 bytes aleatorios; en base de datos solo su SHA-256, indexado.
- Expira a los 15 minutos y es de **un solo uso** (`usado_en`), atado a un incidente.
- Throttle por IP y por token.
- La IP se guarda como `ip_hash` con sal de aplicación, nunca cruda.
- Coordenadas validadas con `Coordenadas` y **rechazadas fuera del bbox comunal** con
  margen, para filtrar bromas y basura.

Lo más importante de esa pantalla es **lo que no muestra**: ni tipo de incidente, ni
descripción, ni nombre del reportante, ni folio. Solo el mensaje de por qué se pide la
ubicación y el botón. El enlace va a viajar por WhatsApp y se va a reenviar; si el token
se filtra, no puede ser una ventana al incidente.

Al recibir coordenadas: se marca `usado_en`, se actualiza el incidente con
`origen_ubicacion = afectado`, y quedan nota automática y activity log. La notificación
al operador se encola (`ShouldQueue`) y llega con la Fase 2; en Fase 1 el operador ve el
cambio al refrescar.

## 10. Roles y permisos

Fuente única en `App\Support\Roles`.

| Rol | Puede |
|---|---|
| `operador` | Crear y editar incidentes, asignar patrulla, transicionar, ver todo el tablero |
| `supervisor` | Todo lo del operador, más reasignar y cancelar incidentes ajenos |
| `jefatura` | Solo lectura: tablero, reportes, mapa de calor |
| `patrullero` | Nada del panel. Solo su PWA y sus incidentes asignados |
| `administrador` | Usuarios, roles y catálogos |

`administrador` es además el `super_admin` de Shield, y **el nombre en
`config/filament-shield.php` debe coincidir con el rol que existe en el seeder**: la
discrepancia es exactamente lo que dejó a Feria sin recursos ni widgets.

### Superficie Filament

Recursos nuevos: `IncidenteResource`, `PatrullaResource`, `TipoIncidenteResource`. Los
tres **con policy en `app/Policies/`**: sin policy, Filament permite todo. Se conservan
`UserResource` y `ActivityResource` del scaffold.

Página `Despacho` (tablero del operador) con `HasPageShield`; los widgets con
`HasWidgetShield`. Sin esos traits el permiso se togglea y no hace nada.

Bajo Octane, el builder de nomenclatura de Shield va en `register()` más `extend()`,
nunca en `boot()`, y `PermissionRegistrar` va en `octane.flush`. Si no, la CLI y la web
calculan permisos distintos: panel en 403 con los tests en verde.

La acción "Asignar patrulla" abre un modal con las tres sugeridas —distancia, ETA y una
marca visible cuando el cálculo viene degradado a línea recta— más un selector libre. Las
acciones de transición son Filament Actions que **delegan en `Despachador`**.

## 11. Pruebas

TDD estricto por tarea: test que falla, implementación mínima, test que pasa, commit.

**Feature:** `TransicionesIncidenteTest` (cada transición válida y cada inválida
rechazada), `DespachoTest` (asignación manual y sugerida, congelado de
`atendido_por_user_id`), `EnlaceUbicacionTest` (expirado, ya usado, token de otro
incidente, coordenadas fuera del bbox, throttle, y que la página **no filtre** datos del
incidente), `AccesoRolesTest` y `AccesoPanelesTest` (el patrullero recibe 403 en
`/admin`), `AislamientoDominioTest`, `EsquemaDiagramaTest` (heredado).

**Unit:** `HaversineProximidadTest` contra distancias conocidas; `OsrmProximidadTest` con
`Http::fake`; y sobre todo **`ProximidadResilienteTest`**: con OSRM caído devuelve un
resultado marcado como estimado, no una excepción.

Los candados de permisos verifican "sin permiso no se ve **ni en el menú**" y "con
permiso sí". Un test que solo comprueba el 403 no detecta el bug que ya se propagó por
cinco sistemas del ecosistema.

**E2E Playwright** del flujo completo: el operador crea el incidente, geocodifica la
dirección, ve las sugerencias con ETA, asigna y recorre las transiciones. Verificación en
navegador real, no solo unitaria.

Puerta de calidad por tarea: `make test`, PHPStan nivel 8 **sin baseline** con
`--memory-limit=1G`, y `vendor/bin/pint`. Nada se declara listo sin la salida de esos
comandos a la vista.

## 12. Decisiones registradas

| Decisión | Elegido | Por qué |
|---|---|---|
| Destino | Sistema municipal de Graneros | Entra al ecosistema: `--shared=muni`, muni-ui |
| `alerta-graneros` | Separado, sin tocarse | Distinto stack y dueño operativo |
| Patrulla ↔ usuario | Turno explícito | El histórico debe saber quién atendió, no quién conduce hoy |
| Roles | Operador, patrullero, jefatura, supervisor | Refleja la jerarquía real de la central |
| Ubicación | Geocoder + enlace al afectado | El navegador del operador solo da la posición del operador |
| Tipo y origen | Catálogo separado de enum de canal | `alerta_camara` es canal, no tipología |
| GPS del patrullero | Última posición + rastro purgado a 30 días | Dato laboral sensible bajo Ley 21.719 |
| Cercanía | OSRM ruta real, con degradación a haversine | Precisión real; un contenedor caído no detiene el despacho |
| Canal ciudadano | RUT + teléfono, estado `sin_confirmar`, en Fase 3 | Trazable sin registro; reutiliza la infraestructura móvil de la PWA |
