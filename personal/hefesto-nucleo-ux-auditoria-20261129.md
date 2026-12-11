# Núcleo Hefesto: auditoría de experiencia de usuario y administrador (29-nov-2026)

Auditoría de solo lectura. Entidad: Hefesto. Objetivo de César: «una plataforma perfecta y simple para el usuario».
Complementa `hefesto-benchmark-global-20261129.md`. Este informe no repite lo que ese ya cubre: cobro recurrente, DTE,
rescate, WhatsApp, couriers, asistente IA, exportación total (R5), página de estado y passkeys (R6).

## Sobre qué se evaluó

- **Núcleo:** `hefesto-scaffold` en `origin/develop` @ `a62d497`, extraído con `git archive` a un directorio temporal.
  El checkout local (`feature/headless-api-openapi-contract`) está **641 commits detrás de develop**. Por eso no se usó el
  índice de `codebase-memory` ni la ficha de la bóveda: la ficha dice «último commit 2026-10-29» y describe ese checkout
  viejo. Las rutas de abajo son relativas a la raíz del repo en develop.
- **Sistemas de referencia:** `calify-fit-api` (`origin/develop` @ `ef8de5f`) y `hefesto-portal` (`origin/develop` @ `3b062ed`).
- **Límites:** no se levantó nada. Todo sale de leer el código; no hay mediciones en vivo. Lo marcado [I] es inferencia.

---

## (a) Recorrido del usuario y puntos de fricción

### 1. Primer uso

| Paso | Qué existe hoy | Fricción |
|---|---|---|
| Alta del primer administrador | `php artisan env:provision --admin-email … --admin-password …` (`app/Console/Commands/ProvisionEnvironment.php:25-97`). En local y testing siembra `admin@example.com` / `password` (`database/seeders/RolesSeeder.php:79-104`). | Solo por consola. El dueño de la pyme recibe la contraseña por fuera del sistema. |
| Correo de bienvenida | `app/Notifications/Auth/BienvenidaUsuarioNotification.php` existe y va en cola. | **Nadie la envía.** No hay ningún `notify(new Bienvenida…)` en `app/`. Es código muerto. |
| Registro público y verificación de correo | El núcleo no tiene `->registration()` ni `->emailVerification()` (`app/Providers/Filament/AdminPanelProvider.php:49-251`). | Cada sistema se lo inventa. `hefesto-portal` lo resolvió bien (registro, «revisa tu correo», verificación firmada y recuperación de clave en `routes/web.php:109-152`, y `verified` en `routes/app.php:56-70`). `calify-fit-api` lo hizo **sin verificación de correo** y lo dice en `AuthController.php:59-62`; tampoco ofrece recuperación de clave al usuario final (`routes/api.php:119-213`). |
| Entrada al panel | Panel solo por VPN Tailscale: `EnsureVpnOrTunnelAccess.php:40-50`, `.env.example:150` `HEFESTO_ADMIN_VPN_ONLY=true`. | Para el dueño de una pyme, instalar Tailscale antes de ver su panel es la mayor barrera de todo el recorrido. Es una decisión de César (backoffice tras VPN). Ver la nota al final de la sección (a). |
| Segundo factor | Código por correo en **cada** inicio de sesión (`VerificarMfa.php`, `TwoFactorAuthentication.php:42`). «Recordarme» se ignora a propósito (`IgnorarCookieDeRecordar`). La sesión dura 2 h de inactividad y 12 h como máximo (`AcotarVidaDeSesion`). | No se puede confiar en un dispositivo. Si el correo no llega, el mensaje dice «pídele a quien administra el sistema que te entregue uno con `php artisan panel:codigo-de-rescate`» (`VerificarMfa.php:104`). El dueño de una pyme no tiene consola. |
| Tour guiado | driver.js con tours en base de datos (`OnboardingController.php`, `resources/js/tour.js`). El seeder trae **un** tour, solo para `super_admin` y la superficie `panel` (`OnboardingToursSeeder.php:16-18`). | El respaldo «cualquier tour general» solo vale para las superficies `app` y `hub` (`OnboardingController.php:55`), así que `administrator` y `user` entran sin guía. El tour explica el menú; no lleva a configurar nada. |
| Escritorio vacío | `RequiereTuAtencion` dice «Todo al día · nada pendiente» cuando no hay avisos (`requiere-tu-atencion.blade.php:27-31`). `RegistroDeFuentes` nace vacío (`AppServiceProvider.php:56-57`). | El día uno el sistema afirma «todo al día» sobre un sistema sin configurar. Falta una lista de configuración inicial como la de Shopify («Agrega tu primer producto», «Configura el dominio») o el *getting started* de Linear. |
| Datos de ejemplo | Solo los usuarios de demo locales. | No hay un «cargar datos de ejemplo / borrarlos» para probar sin miedo, como en Odoo y Notion. |
| Importar datos | No hay importadores (`grep Importer\|ImportAction` sobre `app/` da 0 resultados). | Sin CSV ni Excel con vista previa y validación por fila. Shopify y Odoo lo traen de fábrica, y Filament 5 ya trae `ImportAction` con filas fallidas descargables. |
| Datos del negocio | Nombre, contacto y textos de la portada viven en `config/sitio.php` y `.env`. El comentario de `config/sitio.php:20-27` lo justifica: «cambia dos veces al año». | Para cambiar horario, teléfono o dirección hace falta un desarrollador y un despliegue. No pide un CMS, pide una página «Datos del negocio». |

### 2. Uso diario

| Tema | Qué existe hoy | Fricción |
|---|---|---|
| Navegación | Dos niveles (grupo → ítem). `->spa()` evita la recarga completa (`AdminPanelProvider.php:86`). | Bien. |
| Búsqueda global | `->globalSearchKeyBindings(['command+k','ctrl+k'])` (`AdminPanelProvider.php:89`). | **Ningún Resource declara `$recordTitleAttribute` ni `getGloballySearchableAttributes()`.** Tampoco el portal ni Calify. Sin eso Filament no tiene qué buscar y el atajo queda muerto [I: comportamiento de Filament, no comprobado en vivo]. |
| Acciones masivas | Solo borrar (`UserResource.php:142`, `OnboardingTourResource.php:108`). | No hay masivas útiles (asignar rol, desactivar, exportar la selección). |
| Atajos de teclado | Solo Cmd/Ctrl+K. | Linear vive de atajos (`C` crea, `G I` va a…, `?` muestra la ayuda). Bastan cuatro atajos y una hoja de ayuda. |
| Deshacer | Usuarios con borrado físico (no hay `softDeletes` en `0001_01_01_000000_create_users_table.php`). Las policies declaran `restore` (`UserPolicy.php:78-95`), pero nunca se usa. | No se puede deshacer. Gmail, Linear y Notion muestran un aviso con «Deshacer». Filament lo permite con `SoftDeletes` más `RestoreAction`. |
| Borradores | `->unsavedChangesAlerts()` avisa antes de salir de un formulario a medias (`AdminPanelProvider.php:93`). | Avisa, pero no guarda. El portal sí guarda borradores del alta (`RegistrationDraft`), y ese patrón no está en el núcleo. |
| Notificaciones | `SystemNotification::via()` devuelve solo `['mail']` (`app/Notifications/SystemNotification.php:21-24`). No hay `->databaseNotifications()`. | No hay campana ni preferencias por canal. Además, Filament necesita notificaciones en base de datos para avisar cuando termina un import o export en cola, así que esto es prerrequisito del punto 1. |
| Móvil | `e2e/tests/movil.spec.ts` prueba desbordes y áreas táctiles. | Bien, salvo por la VPN. |
| PWA y mala conexión | El núcleo **ya no** trae PWA: se quitó la «PWA fantasma» y hay candado (`tests/Feature/CandadosDelEcosistemaTest.php:33-41`). Solo el preset `terreno` trae cola IndexedDB y service worker (`tests/Generador/CascaronesDETest.php:22-34`). | `presets/completo/preset.json:4` sigue diciendo «Es PWA instalable» y «MFA obligatoria por TOTP», y las dos cosas son falsas en develop: es documentación desactualizada que engaña a quien genera. El panel no avisa cuando se queda sin conexión (no hay `wire:offline`). |

### 3. Administración

| Tema | Qué existe hoy | Fricción |
|---|---|---|
| Invitar usuarios | El administrador crea la cuenta y **escribe la contraseña** (o la genera y la copia) en `UserResource.php:60-101`. | No hay invitación por enlace. Shopify, Linear y Notion envían un enlace y la persona elige su clave. Así, la contraseña viaja por WhatsApp. |
| Desactivar usuarios | Solo borrar. Hay un candado para no dejar el sistema sin `super_admin` (`UserResource.php:157-204`). | No hay «suspender» que conserve el historial de la persona. |
| Roles | Tres roles con nombre técnico en inglés: `super_admin`, `administrator`, `user` (`RolesSeeder.php:48-50`). La tabla los muestra tal cual como etiqueta (`UserResource.php:138`). Shield muestra una matriz de permisos `view_any_*`. | No son entendibles. Faltan plantillas con nombre y descripción («Dueño: todo», «Encargado: opera, no administra», «Vendedor: solo ventas»), como los roles de Shopify y Odoo. |
| Auditoría | `ActivityResource`: muestra `class_basename` de la entidad y el JSON crudo de `properties` (`ActivityResource.php:55-64`). Solo filtra por evento. | No se puede leer. Stripe y Linear muestran frases («Ana cambió los roles de Pedro: + Encargado»), filtros por persona y fecha y el detalle antes y después. El benchmark cubre que el dueño **vea** la auditoría (#14), no que la pueda leer. |
| Plan y facturación | No está en el núcleo. En el portal, `app/acciones` permite cancelar, cambiar plan, exportar y cambiar tarjeta (`hefesto-portal routes/app.php:112-126`), solo para el dueño. | Desde el panel de cada sistema no hay enlace a «Mi plan». Shopify lo tiene en *Settings → Plan*. |
| Cerrar cuenta y exportar | Calify: `DELETE /me` y `GET /me/export` (`routes/api.php:144-147`). Portal: `acciones/exportacion` y `acciones/cancelar`. Núcleo: nada. | Cada sistema lo reimplementa. La exportación total ya está en el benchmark (R5); lo que falta es cerrar la cuenta en el núcleo. |
| Membresías | Portal: `TenantMembership`, con `owner` como único rol en v1 (`app/Models/TenantMembership.php:15`). | No se puede sumar socios ni empleados al tenant del portal. |

### 4. Fallos

| Tema | Qué existe hoy | Fricción |
|---|---|---|
| Páginas de error | No hay `resources/views/errors/` ni `lang/es.json`. `withExceptions` solo conecta Sentry/GlitchTip (`bootstrap/app.php:155-163`). | Los 404, 419, 429, 500 y 503 salen con la página de Laravel **en inglés** («Not Found», «Page Expired») [I: depende de la traducción por defecto de Laravel 13], sin ID de solicitud y sin un «qué hacer». El 403 de la VPN dice algo útil (`EnsureVpnOrTunnelAccess.php:49`), pero en la página genérica. |
| Mensajes accionables | Bien resuelto en usuarios (`UserResource.php:125-127`, `:197-204`) y en la salud del sistema, que habla «en palabras» (`SaludDelSistema.php:14-58`). | El mensaje de rescate de la MFA manda a una consola (ver primer uso). |
| Reintentos | El portal reintenta el alta (`/alta/reintentar`) y muestra el estado de cada acción (`acciones/{accion}/estado`). | El núcleo no trae un patrón genérico de «tarea en cola → progreso → reintentar». |
| Estado del sistema | `SaludDelSistema` revisa base, cola, caché, disco, imágenes, correo y vencimiento del secreto. `EstadoDelSistema` va como widget del escritorio. | Es un punto fuerte. Falta enlazarlo desde las páginas de error. La página pública de estado ya es el R6 del benchmark. |

### 5. Calidad técnica que el usuario siente

| Tema | Qué existe hoy | Brecha |
|---|---|---|
| N+1 | `Model::preventLazyLoading(! isProduction())` (`AppServiceProvider.php:290`). `MovimientoReciente` hace `->with(['causer','subject'])` (`:52-60`). `rendimiento.spec.ts:73` prueba que «el escritorio no se dispara en consultas». | Se prueba con la base vacía. No hay una prueba de listado con volumen (10 mil filas), ni `deferLoading()`, ni registro de consultas lentas. |
| INP | `e2e/tests/interaccion.spec.ts:15` fija un presupuesto de 200 ms en el panel. LCP y CLS en `rendimiento.spec.ts:64-69`. | Medido en laboratorio y solo sobre el escritorio. No hay medición en campo (no se encontró `web-vitals` ni un beacon). La regla del ecosistema pide medir en campo. |
| Colas | Redis más worker; los correos van con `ShouldQueue`. | No hay nada pesado del lado del usuario que vaya a la cola, porque no hay import ni export. Llega con C4 y R5. |
| Caché | `CACHE_STORE=redis` y Octane. | Bien. |
| Bundles | `app.js` solo carga axios. `panel.js` carga motion y `tour.js` carga driver.js, cada uno por separado. | `html5-qrcode` y `axios` están en `package.json` y nada del panel los usa [I]. Revisar si entran en algún bundle. |

### Nota sobre la VPN (decisión de César, no defecto)

«Backoffice Filament tras VPN» protege bien, pero choca con «simple para el dueño de una pyme». Una salida que respeta
las dos cosas y la regla de tres capas: que las tareas diarias del **cliente** vivan en la app pública Inertia, con
cuenta, MFA y tenant, como ya hace el portal en `/app`. El panel Filament tras VPN queda para Hefesto y los operadores.
Hoy el núcleo no trae esa capa del cliente: cada sistema la arma por su cuenta (C7). Si César prefiere que el dueño use
el panel, lo coherente es Tailscale gestionado por Hefesto o un túnel con identidad, y es decisión suya.

---

## (b) Brechas priorizadas

Esfuerzo: C = chico (≤ 1 semana), M = mediano (1–3 semanas), G = grande (más de 3 semanas). Las estimaciones son [I].

| # | Brecha | Referente | Prio | Esfuerzo |
|---|---|---|---|---|
| 1 | Capa de cuenta del cliente en el núcleo: registro, verificación, recuperación y cierre de cuenta. Hoy está duplicada en el portal y en Calify, y Calify no verifica el correo. | Shopify y Stripe (el usuario se atiende solo) | P1 | M (se extrae del portal) |
| 2 | Invitar por enlace en vez de escribir la contraseña; conectar el correo de bienvenida, hoy muerto. | Linear, Notion, Shopify | P1 | C |
| 3 | Lista de configuración inicial en el escritorio: que el día uno no diga «Todo al día». | Shopify *setup guide*, Linear *getting started* | P1 | C |
| 4 | Notificaciones en base de datos con campana y preferencias por canal. Es prerrequisito de import y export en cola. | Linear, Stripe, Odoo | P1 | C |
| 5 | Importar CSV o Excel con plantilla, vista previa, validación por fila y archivo de filas fallidas. | Shopify, Odoo | P1 | M |
| 6 | Páginas de error en español con ID de solicitud, qué hacer y enlace al estado; agregar `lang/es.json`. | Stripe, GitHub | P1 | C |
| 7 | Rescate de la MFA sin consola: el administrador emite el código desde Usuarios y la persona puede confiar en un dispositivo. | Google, Stripe | P1 | C |
| 8 | Búsqueda global viva: `recordTitleAttribute` en los recursos y un candado que lo exija en los generados. | Linear, Stripe (Cmd+K) | P1 | C |
| 9 | Desactivar en vez de borrar, y deshacer con `SoftDeletes`, `RestoreAction` y un aviso con «Deshacer». | Gmail, Linear, Notion | P2 | C |
| 10 | Roles con nombre, descripción y plantillas en español, y la matriz de Shield con etiquetas humanas. | Shopify, Odoo | P2 | M |
| 11 | Auditoría legible: frases, filtros por persona y fecha, y detalle antes y después. | Stripe, Linear | P2 | C |
| 12 | Página «Datos del negocio» (nombre, logo, contacto, horario, dirección) que alimente la portada, los correos y el JSON-LD. | Shopify *Store details* | P2 | C |
| 13 | Acciones masivas útiles y cuatro atajos con su hoja de ayuda `?`. | Linear | P2 | C |
| 14 | INP medido en campo, más una prueba de listados con 10 mil filas, `deferLoading` y registro de consultas lentas. | Vercel Speed Insights, Shopify | P2 | M |
| 15 | Patrón genérico de tarea larga: cola, progreso, reintentar y aviso al terminar. | Stripe, Shopify | P2 | M |
| 16 | Guardar borradores en formularios largos, llevando al núcleo el `RegistrationDraft` del portal. | Notion, Shopify | P3 | M |
| 17 | Aviso de «sin conexión» en el panel y reconexión limpia de Livewire. | Linear, Notion | P3 | C |
| 18 | Datos de ejemplo que se cargan y se borran con un clic. | Odoo, Notion | P3 | M (por vertical) |
| 19 | Enlace «Mi plan» desde cada sistema al `/app/acciones` del portal. | Shopify *Settings → Plan* | P3 | C |
| 20 | Corregir `presets/completo/preset.json`, que promete PWA y TOTP, y refrescar la ficha de la bóveda, hecha desde el checkout viejo. | — | P3 | C |

---

## (c) Ocho carriles para planificar

| # | Carril | Repo | Objetivo (una línea) |
|---|---|---|---|
| U1 | `nucleo-notificaciones-inapp` | hefesto-scaffold | Encender `databaseNotifications()` con campana y preferencias por canal y tipo, y llevar `SystemNotification::via()` a lo que elija cada persona (brecha 4). |
| U2 | `nucleo-equipo-e-invitaciones` | hefesto-scaffold | Invitar por enlace firmado y de un solo uso, enviar la bienvenida, desactivar con `SoftDeletes` y restaurar, y dar roles con plantilla y descripción en español (brechas 2, 9 y 10). |
| U3 | `nucleo-primer-uso` | hefesto-scaffold | Fuente de avisos «Configura tu sistema» con pasos que se tachan solos, página «Datos del negocio» y tour para cada rol, no solo para `super_admin` (brechas 3 y 12). |
| U4 | `nucleo-importar-csv` | hefesto-scaffold | Importador base sobre `ImportAction` de Filament 5, con plantilla descargable, vista previa, validación por fila, CSV de filas fallidas y cola. Depende de U1 (brecha 5). |
| U5 | `nucleo-busqueda-y-teclado` | hefesto-scaffold | `recordTitleAttribute` y atributos de búsqueda en los recursos, un candado que lo exige al generar, acciones masivas útiles y hoja de atajos `?` (brechas 8 y 13). |
| U6 | `nucleo-errores-y-rescate` | hefesto-scaffold | Vistas de error 403/404/419/429/500/503 en español con ID de solicitud y salida, `lang/es.json`, código de rescate de la MFA emitido desde el panel y dispositivo de confianza acotado (brechas 6 y 7). |
| U7 | `cuenta-cliente-al-nucleo` | hefesto-scaffold (fuente: hefesto-portal; primer adoptante: calify-fit-api) | Preset `cuenta-cliente` para la app pública, con registro, verificación de correo, recuperación, membresía de tenant y cierre de cuenta. Calify lo adopta y deja de registrar sin verificar (brecha 1). |
| U8 | `nucleo-calidad-percibida` | hefesto-scaffold | INP y LCP medidos en campo hacia un endpoint propio, prueba E2E de listados con 10 mil filas, `deferLoading`, registro de consultas lentas y aviso de «sin conexión» en el panel (brechas 14 y 17). |

Orden sugerido: U1 → U4 por la dependencia; U2, U3, U5 y U6 en paralelo porque son chicos; U7 después de que César
decida qué hacer con la VPN para el dueño; U8 en cualquier momento.

### Riesgos que no se pueden pasar por alto

- **U2, invitaciones:** el enlace debe ser firmado, de un solo uso y con vencimiento corto. Cada envío necesita throttle,
  para no exponer si un correo existe ni permitir correos en masa. Quien invita no debe poder otorgar un rol que no tiene,
  igual que hoy hace `disableOptionWhen` en `UserResource.php:115`.
- **U4, importar:** los datos que llegan desde un archivo no son de confianza. Hay que limitar tamaño y número de filas,
  neutralizar fórmulas CSV (`=`, `+`, `-`, `@`) al reexportar las filas fallidas, y aplicar la policy por fila para que
  nadie importe registros ajenos. Si el archivo trae RUT u otros datos personales: definir la base de licitud y una
  retención corta del archivo de filas fallidas (Ley 21.719).
- **U6, rescate de la MFA:** el código emitido desde el panel debe quedar en la auditoría, verse una sola vez y requerir
  un rol mayor que el de la persona afectada. El dispositivo de confianza debe caer cuando cambia la contraseña.
- **U7:** la membresía decide el tenant y el request nunca lo decide, como ya vigila `MiSistemaTest` en el portal. Hay que
  conservarlo al extraer.

## Qué no se verificó

- Nada se probó en el navegador. Que la búsqueda global no aparezca y que las páginas de error salgan en inglés es
  inferencia a partir del código y del comportamiento conocido de Filament 5 y Laravel 13.
- No se revisaron los paquetes `hefesto/laravel-ui` (ARCOP, `HefestoPanel`) ni `hefesto/laravel-shared` por dentro.
- No se midieron los bundles ni el INP real.
