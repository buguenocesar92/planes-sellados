# Spec: `app-terreno` UI completa — `seguridad-graneros` — 2026-10-14

## Why

El guardia municipal no ve dos controles esperados del APK: el conmutador de tema (claro/oscuro/auto) está al **final** del `<main className="marco__contenido">` (`resources/app-terreno/ui/Marco.tsx:104-111`), dentro de un contenedor con scroll propio (`resources/app-terreno/ui/terreno.css:263` `.marco__contenido { overflow-y:auto }`), por lo que el usuario debe scrollear hasta el fondo para encontrarlo. Y no existe toggle de notificaciones en la UI — lo más cercano es el hook `usePermisoDeNotificaciones` (`resources/app-terreno/ui/hooks.ts:103-123` "Activar notificaciones") que dispara `settings.open()` para abrir Ajustes del SO sin feedback visual en la app. La PWA ya tiene Capacitor (`capacitor.config.json:1-22`, `appId=cl.graneros.seguridad.terreno`, `webDir=capacitor-www`) y edge-to-edge nativo (`capacitor.config.json:9-12` `SystemBars.insetsHandling="native"` + `initialViewportFitValueHint="cover"`); el `STATUSBAR_PLUGIN` está en `android/capacitor.settings.gradle:30` pero la app no usa `env(safe-area-inset-*)` de forma consistente más allá de los lados.

El OTA ya existe y funciona bien: `resources/app-terreno/catalogo.ts:1-70` hace polling contra `https://dispositivos.municipalidadgraneros.cl/catalogo/v1/...`; `resources/app-terreno/ui/useActualizacion.ts:15` gestiona el estado de la oferta; `resources/app-terreno/ui/InscripcionEnElCatalogo.tsx` enrolla; `ActualizadorPlugin.java:51` + `TokenDelCatalogo.java:32` cifra el token del dispositivo con Android Keystore; `app/Http/Middleware/ExigirVersionMinimaDeTerreno.php:25` rechaza con HTTP 426 toda petición del API de terreno cuya `X-Terreno-Version` sea menor que `TERRENO_VERSION_MINIMA` (`config/despacho.php:108`), con la única exención `api.patrullero.panico`. **El OTA no se toca en este spec**, solo se verifica que sigue funcionando y se documenta el comportamiento "fuera de turno".

## What changes

- `resources/app-terreno/ui/Marco.tsx:104-111` — sacar `<section className="seccion marco__tema">` (que aloja a `<ConmutadorDeTema>`) del final del `<main>` y montarlo como un slot persistente del header (`<header className="marco__cabecera">`, existente). El componente debe seguir funcionando igual (`<ConmutadorDeTema>` ya aplica `<html data-muni-theme="…">` — esto es del paquete `laravel-muni-ui` en su lado web, acá en `app-terreno` se replica como atributo propio). CSS: agregar `padding-right: env(safe-area-inset-right)` al botón de la campanita superior para no chocar con barras de sistema.
- `resources/app-terreno/ui/NotificacionesToggle.tsx` — **nuevo componente** que renderiza el estado de permiso de notificaciones (otorgado / denegado / sin decidir) con un botón "Activar" o "Desactivar". Si está denegado o sin decidir → el botón llama al hook existente `usePermisoDeNotificaciones` (`resources/app-terreno/ui/hooks.ts:103-123`); si está otorgado → muestra estado y permite gestionar desde la app sin abrir Ajustes del SO. Estado debe persistir entre sesiones (storage del lado web).
- `resources/app-terreno/ui/Marco.tsx` — agregar el `<NotificacionesToggle />` al header (a la par del conmutador de tema, no en el footer). **Crítico:** no debe tapar `.marco__accion` (panic button). CSS: `terreno.css:294` `.marco__accion { flex:none; position:relative; z-index:60 }` — los toggles del header van con `z-index: 30` (por debajo del panic).
- `resources/app-terreno/ui/__tests__/NotificacionesToggle.test.tsx` — nuevo test del componente (mockear `usePermisoDeNotificaciones`).

## Verification

TDD estricto. Tests nuevos en `resources/app-terreno/ui/__tests__/`:

- `Marco.header.test.tsx` — al renderizar `<Marco />` con `theme="auto"` y turno activo, **ambos** (`<ConmutadorDeTema>` y `<NotificacionesToggle>`) están presentes en el header (`<header className="marco__cabecera">`), no en el `<main className="marco__contenido">`. Y existe exactamente un elemento `z-index: 30` arriba en el árbol (los toggles), y `z-index: 60` abajo (panic).
- `ConmutadorDeTemaVisibility.test.tsx` — la altura del `<header>` es visible sin scroll (la altura inicial del viewport cubre `<header> + parte del contenido`, pero el `<main>` no requiere scroll para mostrar al menos el 50 % del contenido principal).
- `NotificacionesToggle.test.tsx` — prop `estado="otorgado"` muestra "Desactivar"; `estado="denegado"` muestra "Activar" y al hacer clic llama `usePermisoDeNotificaciones().solicitar()`. `estado="sin_decidir"` igual al denegado.
- `Marco.panic.test.tsx` (o nombre equivalente) — el `.marco__accion` (panic button) sigue siendo el último elemento clicable del DOM, con `z-index: 60`. **Si este test falla, panic button está tapado y se aborta el merge.**

## Risks

- **Botón de pánico:** la inserción del header persistente no debe mover `.marco__accion`. `terreno.css:294` define el panic con `z-index:60`; si por error se le superpone algo, en un turno real el guardia no podría disparar pánico — riesgo operacional severo. Test explícito arriba; verificación visual con `chrome-devtools` en emulador Android antes de merge.
- **Safe-area-inset inconsistente:** la app usa `env(safe-area-inset-*)` para los costados (`terreno.css:237`) y para el panic (`terreno.css:294`) pero no para el header. Hay que verificar que el header respete `env(safe-area-inset-top)` también (no notch de cámara frontal). Si no, en Android 15+ con edge-to-edge nativo puede quedar bajo la cápsula.
- **Persistencia del estado de notificaciones en WebView:** las cookies del WebView no necesariamente sobreviven a un kill del proceso; documentar en código y considerar lectura en cada `appUrlOpen` o `appStateChange` de Capacitor.
- **El OTA ya funciona**, no se toca, pero hay que verificar que el componente nuevo no rompa el polling de `useActualizacion.ts:15` (no debería — son módulos independientes, pero un test de humo post-merge).

## Out of scope

- **No se toca el OTA plumbing**: `resources/app-terreno/catalogo.ts`, `useActualizacion.ts`, `InscripcionEnElCatalogo.tsx`, `capacitor.config.json`, ni nada en `android/app/src/main/java/`. Si querés scheduling periódico o disparador por CVE, eso va en otro spec sobre `dispositivos-graneros`.
- **No se refactoriza** `<Marco>` más allá del header + estado del panic. Si el componente se vuelve grande, se hace en una iteración aparte.
- Push a `main`, merge, tag `v*` para release — todo queda local hasta tu mano, vos firmás con `ANDROID_KEYSTORE_*`.
- **No se agrega service worker nuevo** en esta vuelta (la APK ya es híbrida; SW adicional es otra conversación).
- Piloto MFA (`laravel-muni-mfa`) en curso por otra sesión — no tocar.
