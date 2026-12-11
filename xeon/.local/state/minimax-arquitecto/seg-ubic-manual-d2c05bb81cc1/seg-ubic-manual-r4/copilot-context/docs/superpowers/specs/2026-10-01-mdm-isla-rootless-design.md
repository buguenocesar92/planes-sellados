# Distribución y gestión de los APK municipales en una isla rootless propia — diseño

- **Fecha:** 2026-10-01 (revisión de la tarde: flota mixta, §2-bis).
- **Entidad:** Municipalidad de Graneros (infraestructura municipal, VPS de AncondaWeb). Nada de
  esto se aloja, copia ni configura en infraestructura de KraftDo.
- **Pedido de César:** «un MDM autohospedado con panel para subir las APKs y updates, en su propia
  isla rootless».
- **Decisión de César (2026-10-01):** los teléfonos de las patrullas son **de ambos tipos,
  municipales y personales**. Esta revisión la incorpora: dos niveles de gestión (§2-bis), el
  catálogo distingue el tipo de cada teléfono (§4.6) y las preguntas legales van a Jurídica (§8.2).
- **Modo:** brainstorming autónomo (César en automode). Cada decisión lleva su alternativa y el
  porqué. Lo que necesita a César, a la Dirección o a Jurídica está en §8.2 y §11.
- **Plan:** `docs/superpowers/plans/2026-10-01-catalogo-de-apps.md` (Fase 0 y Fase 1).
- **Relación con el runbook:** amplía `docs/DESPLIEGUE-POST-MAIN.md` §6 y §6-bis (rutas A–F) y
  corrige un dato de §6-bis.D2 (ver §3.1). No cambia §6: **la primera tanda sigue siendo por
  cable**.

---

## 1. El problema, en una frase

La app de terreno (`cl.graneros.seguridad.terreno`, Capacitor 8, `minSdk 24`, `targetSdk 36`) se
instala a mano en cada teléfono de patrulla, y **cada versión nueva obliga a recorrer la flota con
un cable**. Además el servidor no sabe qué versión tiene cada teléfono ni puede rechazar una vieja
(runbook §14, decisión 3), así que revocar tokens no cierra la puerta a un APK de depuración.

Lo que César pide resuelve tres cosas distintas, y conviene separarlas porque tienen costos
legales y operativos muy diferentes:

| Necesidad | ¿Exige *device owner* (reinicio de fábrica)? | ¿Sirve en un teléfono personal? |
|---|---|---|
| **N1. Subir un APK firmado a un panel y que llegue a los teléfonos** | No | **Sí** |
| **N2. Saber qué versión tiene cada teléfono y forzar un mínimo** | No | **Sí** |
| **N3. Control del teléfono: actualización 100 % silenciosa, kiosco, bloqueo y borrado remoto** | **Sí** | **No, nunca** (§2-bis) |

N1 y N2 son el 90 % del dolor actual y valen para toda la flota. N3 es «un MDM» en sentido
estricto, y con una flota mixta solo puede alcanzar a los teléfonos municipales.

---

## 2. Recomendación

**Dos piezas, en este orden, en una sola isla nueva `app-dispositivos`:**

1. **Fase 0 — mínimo forzado en `seguridad-graneros`** (§4.5): la API de terreno rechaza con 426
   un APK más viejo que el mínimo configurado. No depende de la isla y va primero.
2. **Fase 1 — «Catálogo de apps» propio** (sistema nuevo del scaffold, panel Filament): se sube
   el APK firmado, el servidor verifica firma/paquete/`versionCode`, lo publica por canales
   (`piloto` → `estable`), y la app de terreno consulta el catálogo y se actualiza con
   `PackageInstaller`. Cada teléfono queda inscrito con un código de un solo uso **que lleva el
   tipo del teléfono (municipal o personal), decidido por el administrador** (§4.6), y reporta
   solo lo que su tipo permite. **Sin ubicación.** Es **el único nivel para los teléfonos
   personales** y el nivel base de los municipales.
3. **Fase 3 (condicional) — Headwind MDM Community** en la misma isla, **solo para teléfonos
   municipales** reiniciados de fábrica, y solo si la Dirección exige kiosco o bloqueo/borrado
   remoto (N3). Antes, un piloto con un teléfono de prueba (Fase 2) que despeje lo NO VERIFICADO
   de §3.1.

**Por qué no Headwind directamente**, que es lo que la palabra «MDM» sugiere:

- Headwind solo da sus capacidades fuertes en modo *device owner*, que se activa **restableciendo
  de fábrica** cada teléfono y escaneando un QR. Con una flota mixta, Headwind no puede cubrir a
  los personales de ninguna forma (§2-bis y §3.5: tampoco por perfil de trabajo). Construir
  primero lo que sirve en **ambos** tipos no se pierde: con Headwind, el catálogo sigue siendo el
  canal de los personales y el registro de versiones (N2) de toda la flota.
- La edición Community **no trae doble factor** en el panel (tabla oficial de ediciones, §3.1). Un
  panel que puede borrar teléfonos de Seguridad Pública sin MFA no se publica: hay que encerrarlo
  detrás de la VPN, y aun así es una consola Java/Tomcat ajena al resto del ecosistema
  (Laravel/Filament, MFA y respaldos ya resueltos).
- La imagen Docker oficial está pensada para ser dueña del 443 con su propio certbot y abre el
  31000 (§3.1). En una isla rootless detrás del Caddy nativo eso hay que adaptarlo, y el 31000
  público choca con la política del VPS (solo 22, 80, 443 y 1194/udp).
- El catálogo propio da además lo que el backlog ya pedía —«qué teléfono tiene cada patrullero,
  su versión del APK y su última conexión»— **sin** el inventario de apps ni la ubicación que un
  MDM recoge por defecto (Ley 21.719, §8).

**El precio de esta recomendación, dicho claro:** sin *device owner*, Android **puede pedir
confirmación al usuario** al instalar la actualización (§4.4). En un teléfono personal eso **no es
un precio sino un requisito**: la actualización la confirma su dueño (§2-bis). En uno municipal,
la Fase 1 convierte «ir con el cable» en «el patrullero toca *Actualizar* e *Instalar*», con aviso
y un mínimo forzado por el servidor; la invisibilidad total es N3.

---

## 2-bis. Flota mixta: dos niveles de gestión

| | **Nivel A — teléfono personal** | **Nivel B — teléfono municipal** |
|---|---|---|
| Qué se instala | Solo la app de terreno, que trae dentro el actualizador del catálogo | La app de terreno + catálogo; **opcional** Headwind como *device owner* (Fase 3) |
| Reinicio de fábrica | **Nunca** | Solo si entra a Headwind (Fase 3), con el teléfono vacío de datos personales |
| Control del teléfono | **Ninguno.** El municipio no administra, no ve ni borra nada fuera de la app | Con Headwind: actualización silenciosa, kiosco, bloqueo y borrado remoto |
| Actualización | **Siempre con confirmación de su dueño** (el actualizador nunca pide la silenciosa, §4.4) | Con confirmación (catálogo) o silenciosa (Headwind) |
| Datos que recoge el catálogo | `versionCode`, nivel de API de Android, fecha de la última consulta (§4.6) | Lo del personal + modelo + n.º de inventario municipal (§4.6) |
| Alta | Código de inscripción de tipo `personal` + **consentimiento explícito** registrado (§4.6, §8) | Código de inscripción de tipo `municipal`; con Headwind, QR de *device owner* |
| Baja | Se revoca el token del catálogo y se borran sus datos del catálogo; la app borra su sesión y sus descargas. **El teléfono no se toca** (§4.6) | Igual; con Headwind, además se puede borrar o liberar el equipo |
| Obligatoriedad | **Voluntario**, con alternativa de teléfono municipal (§8.2, para Jurídica) | Herramienta de trabajo |

**Decisión: el tipo lo declara el administrador al emitir el código de inscripción, no el
teléfono.** Alternativa descartada: que la app lo pregunte o lo deduzca (p. ej. «si no es *device
owner*, es personal»). Lo que el teléfono declara lo puede falsear quien lo tenga, y un teléfono
municipal sin Headwind tampoco es *device owner*. El tipo es un hecho administrativo (de quién es
el equipo), así que lo registra quien responde por el inventario. El servidor nunca cambia el
tipo por algo que llegue en un request.

**Decisión: Headwind no se instala jamás en un teléfono marcado `personal`.** El catálogo no tiene
botón para «convertir» un personal en municipal: un teléfono que cambia de dueño (p. ej. el
municipio compra uno) se da de baja y se inscribe de nuevo como municipal.

---

## 3. Opciones evaluadas (investigadas el 2026-10-01)

### 3.1 Headwind MDM (Community)

Fuentes leídas el 2026-10-01:
<https://github.com/h-mdm/hmdm-server>, <https://github.com/h-mdm/hmdm-server/releases>,
<https://github.com/h-mdm/hmdm-docker>, <https://h-mdm.com/>,
<https://h-mdm.com/headwind-mdm-version-comparison/>, <https://h-mdm.com/compatibility/>,
<https://raw.githubusercontent.com/h-mdm/hmdm-android/master/app/src/main/java/com/hmdm/launcher/json/ServerConfig.java>,
<https://raw.githubusercontent.com/h-mdm/hmdm-android/master/app/src/main/java/com/hmdm/launcher/json/PushMessage.java>,
y el código del agente clonado (`h-mdm/hmdm-android`, commit `c9221a1` del 2026-09-15).

- **Licencia:** Apache-2.0 (servidor e imagen Docker). Proyecto vivo: v5.41.1 (3-sep), v5.40.2
  (4-ago), v5.40.1 (21-jul).
- **Stack:** Java sobre Tomcat; la imagen oficial es «Ubuntu 22.04 + Tomcat 9», con PostgreSQL en
  **contenedor aparte** («Works with the external PostgreSQL database only»), certbot opcional,
  puertos 443, 8443 interno, 80 opcional y **31000**. La documentación de la imagen **no** trata el
  caso de un proxy inverso delante.
- **Tabla oficial de ediciones** (`/headwind-mdm-version-comparison/`), columna *Community*:
  instalación por QR, **gestión silenciosa de apps**, launcher propio, push, políticas (GPS,
  Bluetooth…), información del dispositivo, bloqueo de apps y ajustes, **«Factory reset, lock,
  reboot the device»**, **«Kiosk mode»**, alta masiva, **«Tracking the device locations»**,
  contactos y fotos. **No** en Community: control remoto, filtrado de URL, **doble factor**, LDAP,
  multi-tenant. Nota de la propia tabla: el código fuente del agente y del servidor Community es
  «limited». Precio público visible: solo los plugins de control remoto y filtrado, «additional
  cost of $990» sobre Premium; el resto de precios **NO VERIFICADO**. **La tabla no menciona perfil
  de trabajo, *profile owner* ni BYOD en ninguna edición** (releída el 2026-10-01 con esa pregunta).
- **Contradicción en las fuentes oficiales — corrige el runbook.** La portada `h-mdm.com` lista
  «Run devices in single-app kiosk mode» y «Lock or wipe lost devices remotely» como beneficios
  de la *Enterprise License*, y eso es lo que recogió §6-bis.D2 el 2026-09-21 («kiosco y borrado:
  edición de pago»). Pero la tabla de ediciones los marca en Community, y el código abierto del
  agente (`ServerConfig.java`) trae los campos `kioskMode`, `mainApp`, `lock`, `lockMessage`,
  `factoryReset` y `reboot`. Lo más probable es que kiosco y borrado **sí** estén en Community y
  que la portada hable de la versión empaquetada. **NO VERIFICADO en un teléfono**: es la primera
  comprobación del piloto (Fase 2). Hasta entonces §6-bis.D2 debe leerse con esta salvedad.
- **Aprovisionamiento:** restablecer de fábrica, tocar 6 veces la pantalla de bienvenida y escanear
  el QR (fuentes de terceros que citan a h-mdm; el flujo de QR de *device owner* es estándar de
  Android Enterprise). **Borra el teléfono entero.**
- **Perfil de trabajo:** ver §3.5. En corto: el agente abierto **no** lo implementa.
- **Push por 31000:** **NO VERIFICADO** si el agente funciona solo por sondeo HTTPS sin exponer ese
  puerto. Es condición para meterlo detrás del Caddy de la isla sin abrir el firewall.

### 3.2 Catálogo propio + actualizador en la app (recomendado para Fase 1)

- Sistema nuevo del scaffold municipal (`--shared=muni`, generado con `php bin/scaffold new
  --desde=scaffold.json`, que es el camino para agentes del `CLAUDE.md` del scaffold), solo con
  panel Filament (`->spa()`) y una API JSON. No necesita app pública Inertia: no hay «vecino» ni
  cliente; los consumidores son los teléfonos. La landing que el scaffold trae queda detrás de la
  VPN (§4.2).
- **La API de los teléfonos vive en `/catalogo/v1/…`, no en `/api/…`.** El scaffold trae el candado
  `ApiExigeSegundoFactorTest` («ninguna ruta del grupo api queda sin el segundo factor»), que es
  correcto para sesiones de personas y que un teléfono no puede cumplir. Se registra en `then:`
  de `bootstrap/app.php` **sin** el grupo `web` (sin sesión, sin cookies, sin CSRF: el teléfono
  autentica con *bearer*).
- **Token de dispositivo propio, no Sanctum.** El scaffold no trae Sanctum y un teléfono no es un
  `User`: el token es aleatorio (40 bytes), se entrega una vez y se guarda solo su SHA-256 en la
  fila del `Dispositivo`. Sumar Sanctum para esto sería una dependencia nueva sin nada que ganar.
- **Verificación del APK en PHP, sin `apksigner` ni `aapt` en la imagen.** La imagen del scaffold
  es `dunglas/frankenphp:…-alpine` y Alpine no empaqueta `apksigner` ni `aapt` (búsqueda en
  pkgs.alpinelinux.org, edge, 2026-10-01; Debian trixie sí: `apksigner` 35.0.2 con JRE y `aapt`
  14~beta1). Meter una JRE o cambiar de imagen base para leer cuatro datos es desproporcionado. Se
  escribe un lector propio (`LectorDeApk`, plan T1.4) que lee del ZIP el `AndroidManifest.xml`
  binario (paquete, `versionCode`, `versionName`, `debuggable`) y del bloque de firma v2/v3 la
  huella SHA-256 del certificado del primer firmante. **Prototipo medido el 2026-10-01** contra
  `aapt2 dump badging` y `apksigner verify --print-certs` (build-tools 36.0.0) sobre el APK de
  depuración real de la app y sobre cinco APK mínimos generados: mismos datos y misma huella en
  todos; un APK sin firmar y un archivo que no es ZIP se rechazan. **Límite conocido:** el lector
  no verifica la firma criptográfica (no recalcula los resúmenes); eso lo hace Android al
  instalar y sigue siendo la raíz de confianza. El lector es una reja previa contra errores del
  publicador y contra un APK ajeno, no la garantía de autenticidad.
- **Actualización:** Android 12 introdujo `PackageInstaller.SessionParams.setRequireUserAction()`
  «for apps that use the PackageInstaller API. This method allows installer apps to perform app
  updates without requiring the user to confirm the action»
  (<https://developer.android.com/about/versions/12/features>, leído 2026-10-01). Las condiciones
  exactas para que el sistema lo respete (que el instalador sea el *installer of record* o el
  dueño de la actualización, `targetSdk` mínimo, permiso `UPDATE_PACKAGES_WITHOUT_USER_ACTION`,
  autoactualización) **NO las pude leer en la referencia oficial** (ni la página de referencia ni
  el fuente de AOSP se dejaron extraer, reintentado 2026-10-01). Por eso el diseño **asume que
  habrá confirmación** y trata la silenciosa como mejora a comprobar (§4.4, spike de la Fase 1),
  y **solo para teléfonos municipales**: en uno personal el actualizador pide siempre
  `USER_ACTION_REQUIRED`.
- **Licencia:** código propio de la Municipalidad; las dependencias son las del scaffold.

### 3.3 Descartadas

| Opción | Por qué no |
|---|---|
| **F-Droid privado** (runbook §6-bis.D1) | Resuelve N1 y actualiza solo en Android 12+, pero **no tiene panel** (se opera por CLI `fdroid update/deploy`), suma un cliente más por teléfono (F-Droid u Obtainium, a su vez por sideload) y una segunda clave permanente (la del repositorio). No da N2: el servidor sigue sin saber qué versión tiene cada patrulla. Queda como plan B si la Fase 1 no se aprueba. |
| **Fleet (fleetdm)** | Su MDM de Android exige conectar **Android Enterprise** de Google (<https://fleetdm.com/guides/android-mdm-setup>, leído 2026-10-01). Eso no es autohospedado en lo que importa: la gestión pasa por Google. Además es una plataforma multi-SO pesada para ~10 teléfonos Android. |
| **Android Management API / Managed Google Play directo** | Mismo motivo: dependencia de Google y cuenta de Android Enterprise; si la Muni quiere eso, la vía natural es Intune (§6-bis.B), no construirlo. |
| **Intune** (§6-bis.B) | No descartado: **pendiente** de saber si la licencia M365 lo incluye. Si TI confirma Intune, gana a Headwind para N3 en los **municipales** (soporte, MFA de Entra, exención de la verificación de desarrolladores). En los **personales**, su modo «personally-owned work profile» pasa por Android Enterprise de Google (§3.5): no se adopta sin decisión explícita y sin Jurídica. El catálogo de la Fase 1 sigue sirviendo para N2. |
| **MDM comerciales con tier gratuito** (Miradore, ManageEngine, Hexnode, Scalefusion…) | No publican el código y alojan los datos de la flota en su nube: incompatible con «autohospedado» y con la minimización de la Ley 21.719. |
| **Proyectos sin mantenimiento** (Flyve MDM, etc.) | Sin releases recientes; no se integra código muerto en un sistema de Seguridad Pública. |
| **Meter el catálogo dentro de `seguridad-graneros`** | Más barato hoy, pero mezcla la distribución de software con el sistema operativo de la central, y el pedido explícito es una isla propia. La isla aislada además sirve para futuros APK municipales (inspección, terreno de otras direcciones) sin tocar Seguridad. |
| **Perfil de trabajo en los teléfonos personales** | §3.5: sin una opción abierta y mantenida que lo gestione sin Google, y con más control sobre el teléfono del funcionario del que el catálogo necesita. |

### 3.4 Comparativa

| | **Catálogo propio (F1)** | **Headwind Community (F3)** | **Perfil de trabajo sin Google** | **F-Droid privado** | **Intune** | **Cable (§6)** |
|---|---|---|---|---|---|---|
| Panel para subir APK | **Sí** (Filament) | Sí (Java) | No hay servidor abierto que lo gestione | No (CLI) | Sí (Microsoft) | No |
| Actualización silenciosa | **Probable confirmación**; en personales **siempre** confirmación | **Sí** (device owner) | Posible dentro del perfil — **NO VERIFICADO** | Sí en Android 12+ tras el primer ciclo | Sí | No |
| Aprovisionamiento | Instalar con cable una vez + código de inscripción | **Reinicio de fábrica** + QR | Crear perfil desde una app DPC propia | Instalar cliente + alta del repo | Enrolamiento (según modo) | Cable |
| Bloqueo / borrado remoto | No (sí revocación de token, runbook §8) | Sí según tabla oficial — **a verificar** | Solo del perfil | No | Sí | No |
| Kiosco | No | Sí según tabla oficial — **a verificar** | No | No | Sí | No |
| Versión por teléfono y mínimo forzado | **Sí** | Sí (versión) | — | No | Sí (versión) | Tabla a mano |
| Sirve en teléfonos personales | **Sí** | **No** | Técnicamente sí; §3.5 | Sí | Solo perfil de trabajo, vía Google | Sí |
| MFA del panel | **Sí** (el del ecosistema) | **No** en Community | — | n/a | Sí (Entra) | n/a |
| Superficie pública | 3 rutas JSON bajo `/catalogo/v1` | Panel + agente (+31000?) | — | Archivos estáticos | Ninguna propia | Ninguna |
| Costo | Desarrollo (~1–2 semanas) + isla | Isla + Postgres + Tomcat; $0 licencia | Desarrollar un DPC propio | Isla mínima | Licencia M365 | Horas de terreno |
| Licencia | Propia | Apache-2.0 | — | AGPL-3.0 (servidor) | Comercial | — |

### 3.5 Perfil de trabajo (Android Work Profile) sin Google — evaluado y **no viable hoy**

La pregunta: ¿se puede dar a los teléfonos personales un perfil de trabajo separado, gestionado
por el municipio, sin pasar por Google?

- **Android lo permite a nivel de plataforma.** El perfil gestionado se crea con
  `DevicePolicyManager.ACTION_PROVISION_MANAGED_PROFILE`, lanzado por la propia app DPC
  («DPC-first work profile provisioning»,
  <https://source.android.com/docs/devices/admin/provision>, leído 2026-10-01). La prueba de que
  funciona sin Google es **Shelter** (F-Droid, GPL-3.0, Android 7+), que crea un perfil de trabajo
  sin servicios de Google; su última versión publicada en F-Droid es **1.9.1 del 12-dic-2023**, y
  advierte: «any bugs related to Work Profiles in the Android-derived system you are using will
  affect Shelter» (<https://f-droid.org/en/packages/net.typeblog.shelter/>, leído 2026-10-01).
  Shelter es una herramienta **del propio usuario**: no la gestiona ningún servidor.
- **Headwind Community no lo implementa en el código abierto.** En el agente (`hmdm-android`,
  commit `c9221a1`, 2026-09-15) todas las comprobaciones de privilegio son
  `isDeviceOwnerApp(...)` (`util/Utils.java`); no hay ninguna llamada a
  `ACTION_PROVISION_MANAGED_PROFILE`, `isProfileOwnerApp` ni `isManagedProfile`. Existe un texto
  de recurso `work_profile_message` («This device will get a managed work profile…») traducido a
  varios idiomas, pero **ningún código lo usa**. La web de h-mdm menciona «configuring a work
  profile» en páginas comerciales y un error de Samsung al «create work profile», pero la tabla de
  ediciones no lo lista en ninguna. Conclusión: **en Community, no**; en las ediciones de pago,
  **NO VERIFICADO**.
- **Las opciones gestionadas que sí lo hacen pasan por Google.** Intune, Android Management API,
  Fleet y en general «Android Enterprise work profile» usan la cuenta de Android Enterprise /
  Managed Google Play (§3.3).
- **La única vía abierta sería escribir un DPC propio** que cree el perfil, instale ahí la app de
  terreno y la actualice. Es un proyecto aparte (aprovisionamiento, compatibilidad por fabricante,
  la verificación de desarrolladores de 2027, soporte), y daría al municipio **más** control sobre
  el teléfono personal del que hoy necesita: un *profile owner* puede borrar el perfil, ver la
  lista de apps del perfil y fijar políticas sobre él. Lo único que ganaría frente al catálogo es
  la actualización sin confirmación, que en un teléfono personal **no se quiere** (§2-bis).

**Decisión: los teléfonos personales usan solo el catálogo (nivel A), sin perfil de trabajo.**
Se reconsidera solo si (a) la Dirección exige separar datos de trabajo en los personales **y**
(b) Jurídica lo aprueba **y** (c) aparece una opción abierta y mantenida, o César decide financiar
un DPC propio. Hasta entonces la separación la da el propio sandbox de Android: la app de terreno
ya cifra su audio y borra su sesión al salir (`salir()`, Ley 21.719).

---

## 4. Arquitectura de la Fase 1 (catálogo propio)

### 4.1 Isla

```
/srv/app-dispositivos/   uid <siguiente libre: 1010 o mayor, comprobar con getent passwd>
    ├── repo/                 checkout de dispositivos-graneros (llave de despliegue de solo lectura)
    ├── secretos/             SOPS + age, llave propia de la isla
    ├── almacen/              APK publicados (volumen; NO el keystore)
    └── respaldos/
Docker rootless → app (FrankenPHP/Octane) + db (MariaDB) + worker  → 127.0.0.1:<puerto libre>
```

- Se replica la isla tal como dice `vps_municipal_islas`: usuario propio, Docker rootless,
  `loginctl enable-linger`, `delegate.conf` **antes** de arrancar la sesión del usuario (gotcha 8),
  runner de GitHub como unidad **de usuario** con `Environment=DOCKER_HOST=unix:///run/user/%U/docker.sock`
  (gotcha 9), `docker compose up -d --wait`, y el `composer install` en el build (gotcha 2).
- **Puerto:** el siguiente libre en loopback. Ya hay 8010, 8030, 8040, 8050, 8051, 8060, 8063,
  8072, 8080, 8097, 8110, 8222 citados en las notas; se propone **8090**, comprobado con
  `ss -ltn` antes de fijarlo.
- **Base de datos:** MariaDB propia de la isla (el stack del ecosistema). No se comparte con
  `app-seguridad`.

### 4.2 Caddy (nativo, el único en 80/443)

Un bloque nuevo en `/etc/caddy/Caddyfile`, con el dominio pendiente de §11 (propuesta:
`dispositivos.municipalidadgraneros.cl`). TLS automático de Caddy, como las otras islas.

**Decisión (cambia respecto de la primera versión): lista blanca, no lista negra.** Solo
`/catalogo/v1/*` es público; **todo lo demás** —panel, Livewire, assets del panel, landing— solo
desde la VPN. Bloquear rutas sueltas del panel dejaba fuera cualquier ruta nueva que nadie
recordara agregar.

```caddy
dispositivos.municipalidadgraneros.cl {
    # Lo único público: la API de los teléfonos (están en la calle, por datos móviles).
    @catalogo path /catalogo/v1/*
    handle @catalogo {
        reverse_proxy 127.0.0.1:8090
    }

    # Todo lo demás, SOLO desde la VPN (OpenVPN termina en este mismo VPS: tun0 = 10.8.0.1/24).
    @vpn remote_ip 10.8.0.0/24
    handle @vpn {
        reverse_proxy 127.0.0.1:8090
    }

    handle {
        respond 404
    }
}
```

**Decisión: panel solo por VPN** (alternativa: panel público con MFA). Quien publica un APK
controla qué código corre en los teléfonos de Seguridad Pública: es el activo más sensible de la
isla. Con la VPN, un atacante en internet ni siquiera ve el login. El bloque exacto se valida con
`caddy validate` en la Fase 1d; **NO** se toca el Caddyfile de producción desde esta rama.

### 4.3 Modelo y flujo

- **`Aplicacion`** (no `App`: chocaría con el espacio de nombres `App\`): paquete
  (`cl.graneros.seguridad.terreno`), nombre, **huella SHA-256 del certificado de firma esperado**
  (pública; se copia de `apksigner verify --print-certs` del runbook §4.1), `version_minima`
  (`versionCode` bajo el cual la actualización es obligatoria).
- **`VersionDeAplicacion`**: `versionCode`, `versionName`, sha256 del archivo, tamaño, notas, canal
  (`piloto`|`estable`), ruta en el disco privado, quién la subió y cuándo, quién la promovió y
  cuándo.
- **`Dispositivo`**: alias legible («Móvil 3 – teléfono A»), **`tipo` (`personal`|`municipal`)**,
  canal, `version_code`, `android_sdk`, `ultima_consulta_en`; solo si es municipal: `modelo` y
  `inventario`; `consentimiento_en` y `consentimiento_texto_version` si es personal;
  `token_hash`; `dado_de_baja_en`. **Nada más** (§4.6, §8).
- **`CodigoDeInscripcion`**: hash del código, `tipo`, alias, canal, inventario (municipal),
  `expira_en`, `usado_en`, quién lo emitió.
- **Subida (panel, VPN + MFA, permiso `publicar_version`)**: el servicio `PublicadorDeVersiones`
  lee el APK con `LectorDeApk` y **rechaza** si: la huella no es la de la `Aplicacion`, el paquete
  no coincide, el APK es depurable, o el `versionCode` no es mayor que el último publicado. Es la
  misma reja que ya aplica `apk.yml` (§5.3), repetida en el servidor porque el panel no confía en
  de dónde vino el archivo. **Decisión: verificación síncrona, sin cola** (alternativa: un Job
  `ShouldQueue`). Leer el manifiesto y el bloque de firma toma milisegundos y unos KB de memoria
  (el lector no carga el APK entero), y el publicador necesita el rechazo en la misma pantalla. El
  hash SHA-256 del archivo sí recorre el archivo, en streaming (`hash_file`).
- **Publicación por canales**: toda versión entra a `piloto` (1–2 teléfonos); se **promueve** a
  `estable` con una acción explícita. **Cuatro ojos encendido por defecto**
  (`catalogo.cuatro_ojos`, configuración de servidor): quien subió no puede promover. Si la
  Dirección decide lo contrario (§11.6), se apaga sin tocar código.
- **Retroceso**: Android no instala un `versionCode` menor encima. Volver atrás = **publicar una
  versión nueva** (p. ej. `v1.0.2`) con el código anterior. Se documenta en el panel; no hay botón
  de «downgrade».

### 4.4 API pública y cliente en la app de terreno

| Ruta | Auth | Qué hace |
|---|---|---|
| `POST /catalogo/v1/inscripcion` | Código de un solo uso (generado en el panel, vence en 24 h, throttle por IP) y, si el código es `personal`, `consentimiento: true` + la versión del texto aceptado | Crea el `Dispositivo` con el tipo **del código** y devuelve un token de dispositivo (una sola vez) |
| `GET /catalogo/v1/apps/{paquete}/ultima` | Token de dispositivo | Devuelve la versión más nueva del canal del dispositivo (un `piloto` ve también `estable`), sha256, tamaño, `obligatoria`, `confirmacion` (`requerida` para personales) y una URL de descarga **firmada y temporal**. Registra `version_code`, `android_sdk` y `ultima_consulta_en`; `modelo` **solo** si el dispositivo es municipal |
| `GET /catalogo/v1/descargas/{version}` | URL firmada (10 min) | Sirve el APK |

Un token de un dispositivo dado de baja recibe **410** con `{"baja": true}`: la app entiende «me
dieron de baja» y no «el servidor falla» (§4.6).

En la app (`resources/app-terreno` + un plugin nativo propio `ActualizadorPlugin`, como
`UbicacionDeFondoPlugin`):

1. Al abrir y cada 6 horas (no en cada reporte GPS), consulta `/ultima` en el host del catálogo
   **horneado en el build** (`VITE_CATALOGO_TERRENO`, solo `https://*.municipalidadgraneros.cl`;
   sin la variable el actualizador está apagado). Nunca editable en release, nunca tomado del
   manifiesto.
2. Si hay versión mayor: aviso en pantalla, en español y sin voseo (`sin-voseo.test.ts`). **El
   turno lo abre la central, no el patrullero**, así que «obligatoria» no puede bloquear un botón
   de inicio: la instalación se **ofrece solo fuera de turno** (pantallas de ingreso y «sin
   turno»); durante el turno el aviso solo informa («se instala al terminar el turno»). Lo que
   obliga de verdad es el 426 de la Fase 0, y el runbook sube el mínimo solo cuando el catálogo
   muestra la flota al día (§4.5).
3. Descarga, **verifica el sha256** contra el manifiesto y entrega el archivo a `PackageInstaller`
   en una sesión. Android verifica por su cuenta que la firma coincide con la instalada: esa es la
   raíz de confianza; el sha256 protege contra descarga corrupta o sustituida.
4. Requiere `REQUEST_INSTALL_PACKAGES` en el manifiesto y que el usuario conceda **una vez**
   «Instalar apps desconocidas» a la app de terreno.
5. **Spike obligatorio** (emulador `terreno`, API 36, y un teléfono real): probar
   `setRequireUserAction(USER_ACTION_NOT_REQUIRED)` en autoactualización, con la app instalada por
   `adb` y luego por sí misma. Si Android la respeta, la actualización es silenciosa en Android 12+
   **para los municipales**; en los personales el actualizador pide siempre
   `USER_ACTION_REQUIRED` (lo decide el servidor con `confirmacion`, no el teléfono). **El diseño
   funciona en ambos casos.**

   **Resultado del spike (2026-10-01):** medido en el emulador `terreno` (Android 16, API 36,
   `sdk_gphone64_x86_64`, imagen `userdebug`), con APK de depuración del worktree
   `feat/catalogo-fase-0` (`ActualizadorPlugin`, versionCode 2→6, ~9 MB) servidos por
   `http://localhost:8099` vía `adb reverse` y el plugin llamado por CDP en el WebView.
   **Sin teléfono real**: no había ninguno conectado; los tres casos siguen **sin verificar en
   hardware** (ni en Android 12–15, ni en capas de fabricante como One UI o MIUI).

   | Caso | Instalada antes por | `sinConfirmacion` | ¿Diálogo? | `resultado` en JS | Después |
   |---|---|---|---|---|---|
   | 0 | `adb` (sin conceder «Instalar apps desconocidas») | `true` | **Sí**: «tu teléfono no puede instalar apps desconocidas de esta fuente… Ajustes» | `esperando-confirmacion`; al cancelar, `fallida` `INSTALL_FAILED_ABORTED: User rejected permissions` | versionCode 2, sin cambio |
   | a | `adb` (`installerPackageName=null`), permiso concedido | `true` | **No** | ninguno: Android mata el proceso (`installPackageLI`) antes de avisar | versionCode 3 en < 1 s desde `commit`; `installerPackageName` pasa a ser la propia app |
   | b | la propia app (installer of record) | `true` | **No** | ninguno (mismo motivo) | versionCode 4 en < 1 s |
   | c | la propia app | `false` | **Sí**: «¿Quieres actualizar esta app?» | `esperando-confirmacion`; tras «Actualizar», el proceso muere | versionCode 5 |

   Rechazos comprobados: sha256 equivocado → «La descarga no coincide con la huella del
   catálogo: no se instala.» (versionCode sin cambio, la caché `actualizaciones/` queda vacía);
   URL de otro host o `http://` a un host real → «La dirección de descarga no es la del
   catálogo.»; versión menor → `fallida` `INSTALL_FAILED_VERSION_DOWNGRADE`; APK firmado con otra
   clave y versionCode mayor → **Android muestra el diálogo aunque se pidió sin confirmación**
   y, tras aceptarlo, `fallida` `INSTALL_FAILED_UPDATE_INCOMPATIBLE` (la firma sigue siendo la
   raíz de confianza). `UPDATE_PACKAGES_WITHOUT_USER_ACTION` queda concedido solo al instalar
   (permiso normal).

   **Conclusión:** en API 36 la actualización silenciosa **funciona desde el primer caso** (a): no
   hace falta que la app ya sea su propio *installer of record*, basta con que se actualice a sí
   misma con la misma firma y con «Instalar apps desconocidas» concedido una vez. Sirve para los
   municipales; los personales siguen con `confirmacion: requerida` (caso c, también medido).
   **Consecuencias para T1.11–T1.12:** (1) tras una instalación exitosa la app **se cierra y no se
   vuelve a abrir sola** (queda el lanzador) y el evento `instalada` **nunca llega** a JS: el éxito
   se detecta al volver a abrir, comparando el versionCode, y el aviso tiene que decir antes «la app
   se cerrará; ábrela de nuevo»; (2) sin el permiso concedido, pedir sin confirmación no es
   silencioso: el flujo tiene que mirar `info().puedeInstalar` y llevar a
   `abrirPermisoDeInstalacion()` primero.

### 4.5 Mínimo forzado en `seguridad-graneros` (Fase 0; cierra la decisión 3 del runbook §14)

El catálogo informa; **quien obliga es la API de terreno**. La app manda `X-Terreno-Version:
<versionCode>` en cada petición (el valor entra al bundle en el build como
`VITE_VERSION_CODE_TERRENO`, desde el `VERSION_CODE` que ya calcula `tools/version-apk.mjs`). Un
middleware en `seguridad-graneros` responde **426** con un mensaje claro si es menor que
`TERRENO_VERSION_MINIMA` (configuración del servidor, no del request; `0` = apagado), **incluido**
`POST /api/terreno/token`, para que un APK viejo no saque token nuevo, y **antes** de autenticar,
para que la app vea «actualiza» y no «sesión vencida» (que le borraría el token).

Dos excepciones y una regla, decididas en esta revisión:

- **El pánico nunca recibe 426.** `POST /api/patrullero/panico` queda fuera: un patrullero con un
  APK viejo en peligro tiene que llegar a la central. El resto de la API sí se corta.
- **La cola sin conexión conserva lo que recibe 426** (reintenta, como un 429): lo que la patrulla
  registró no se pierde porque el servidor subió el mínimo; sale cuando el teléfono se actualiza
  (los datos de la app sobreviven a la actualización).
- **Regla de operación (runbook):** el mínimo se sube solo cuando el catálogo muestra toda la flota
  en esa versión o más, y fuera del cambio de turno. Sin catálogo (antes de la Fase 1), solo
  después de recorrer la flota.

Es un cambio de `seguridad-graneros` con su propio plan TDD (Fase 0 del plan); **no depende** de
que exista la isla.

### 4.6 Teléfono personal vs municipal en el catálogo

**Cómo se distinguen.** El administrador emite el código de inscripción eligiendo el tipo
(`personal` o `municipal`), el alias, el canal y —solo municipal— el n.º de inventario. El código
lleva el tipo; la app no lo elige ni lo declara. El tipo no se edita después (§2-bis).

**Qué datos se recogen de cada uno (mínimos y distintos).**

| Dato | Personal | Municipal | Para qué |
|---|---|---|---|
| Alias (lo pone el administrador; sin nombre de la persona, recomendado «Personal 4») | Sí | Sí | Reconocerlo en el panel |
| `version_code` de la app | Sí | Sí | N2: saber quién está al día |
| `android_sdk` (nivel de API, un entero) | Sí | Sí | Saber si una versión nueva es instalable (`minSdk`) |
| `ultima_consulta_en` | Sí | Sí | Detectar teléfonos que dejaron de consultar |
| `modelo` | **No** (se ignora aunque llegue) | Sí | Inventario y soporte del equipo municipal |
| `inventario` (n.º de activo) | **No** | Sí | Inventario |
| Consentimiento (fecha + versión del texto) | **Sí** | No | Trazabilidad del consentimiento (§8) |
| IP | Solo `ip_hash` en el registro de inscripción | Igual | Trazabilidad sin IP en claro |
| Ubicación, IMEI, n.º de teléfono, cuentas, apps instaladas | **Nunca** | **Nunca** | — |

La minimización la hace **el servidor** (el `Dispositivo` personal no guarda `modelo` aunque la
app lo mande) y además la app no lo manda si el manifiesto le dice que es personal: dos rejas.

**Consentimiento del personal.** La inscripción de un código `personal` exige que la app muestre
un texto breve (qué instala, qué datos manda, que el municipio no ve ni administra nada más del
teléfono, que puede retirarse cuando quiera) y que la persona lo acepte; el servidor guarda la
fecha y la versión del texto. **El texto final lo redacta o aprueba Jurídica** (§8.2); el plan
deja uno provisional marcado como tal.

**Baja de un teléfono personal.** En el panel, «Dar de baja»:

1. Se revoca el token (`dado_de_baja_en`; el hash del token se conserva **solo** para poder
   contestar 410 en vez de un 401 genérico, y no sirve para nada más), y se **borran**
   `version_code`, `android_sdk` y `ultima_consulta_en` de esa fila. Quedan alias, tipo, fechas de alta y baja y
   quién lo hizo, en el registro de actividad: es la trazabilidad mínima.
2. La próxima consulta del teléfono recibe **410 `{"baja": true}`**; la app borra su token del
   catálogo y los APK descargados, y deja de consultar.
3. La sesión de terreno se corta aparte, en `seguridad-graneros` (runbook §8.5: quitar el rol
   `patrullero` o revocar tokens); al recibir 401 la app ya borra su sesión, y `salir()` borra los
   datos de la app.
4. **Nunca** se toca el teléfono: ni reinicio, ni borrado, ni desinstalación remota. Desinstalar la
   app es decisión de su dueño (se le indica cómo).

**Baja de un teléfono municipal.** Los mismos pasos 1–3; si está en Headwind (Fase 3), además se
libera o borra el equipo antes de reasignarlo, con registro de quién lo ordenó.

---

## 5. Integración con el APK y el runbook

- **Firma:** no cambia nada. El keystore de §4 sigue siendo la identidad de la app y **nunca** va
  a la isla: la isla guarda solo la huella pública del certificado. Perder el keystore sigue
  obligando a desinstalar en toda la flota, con o sin catálogo.
- **`versionCode`:** se mantiene `mayor*10000 + menor*100 + parche` desde la etiqueta
  (`tools/version-apk.mjs`). El catálogo exige que crezca, igual que Android.
- **Canal de llegada al catálogo — decisión: subida manual por el panel** (alternativa: que el
  CI empuje el APK a la isla). `apk.yml` ya cuelga el firmado y su `.sha256` de la Release de
  GitHub; el publicador lo baja, compara el sha256 y lo sube. Así la isla **no** expone una API de
  escritura a internet ni guarda un token de GitHub, y el paso humano es justo el control que se
  quiere antes de que algo llegue a una patrulla. Si el volumen crece, se revisa.
- **Runbook:**
  - §6 (primera tanda) **no cambia**: la primera instalación del firmado sigue por cable. En esa
    misma visita se concede «Instalar apps desconocidas» y se **inscribe** el teléfono con su
    código del tipo que corresponda: la tabla de §6.2 pasa a tener las columnas «tipo» e «inscrito
    en el catálogo». En un teléfono personal, la visita incluye explicar el texto de
    consentimiento y que es voluntario.
  - §6-bis.F se reordena: (1) cable; (2) catálogo propio (este spec) para actualizar; (3) Intune o
    Headwind solo para municipales y solo si se pide N3.
  - §6-bis.D2 lleva la salvedad de §3.1 sobre kiosco/borrado en Community.
  - §14, decisión 3: queda resuelta por §4.5 (la sección «Versión mínima de la app de terreno»
    del runbook la agrega la Fase 0).
  - Estas ediciones del runbook van en las ramas de la Fase 0 y la Fase 1, **no** en este commit
    (este solo actualiza el spec).
- **Verificación de desarrolladores de Android (2027):** la autoactualización por `PackageInstaller`
  es *sideload* a efectos de esa política: le alcanzará. Hay que registrar el paquete como
  organización antes del despliegue global. **NO VERIFICADO** si un dispositivo gestionado por
  Headwind (sin Managed Google Play) entra en la exención «organization store, on managed
  devices». Los personales, sin gestión, quedan en el caso general de *sideload*.

---

## 6. Seguridad

| Vector | Cómo se cubre |
|---|---|
| **Publicar un APK malicioso** (robo de sesión del panel) | Panel solo por VPN + MFA del ecosistema + permiso `publicar_version` explícito; verificación de huella del certificado en el servidor (un APK firmado con otra clave **no se publica**, y aunque se publicara Android lo rechazaría como actualización); canal `piloto` antes de `estable` con cuatro ojos; registro de quién subió y quién promovió. |
| **APK manipulado que imita la huella** (copia el certificado bueno en un bloque de firma falso) | El lector lo dejaría pasar (no verifica la firma criptográfica, §3.2), pero Android lo rechaza al instalar porque la firma no valida. Se acepta: el lector es una reja contra errores, no la raíz de confianza. |
| **APK hostil contra el lector** (longitudes falsas, ZIP bomba en el manifiesto) | Todas las lecturas comprueban límites; manifiesto ≤ 4 MB y bloque de firma ≤ 16 MB; el APK nunca se carga entero en memoria; tope de tamaño de subida en el panel. Pruebas con archivos truncados y que no son ZIP. |
| **Sustituir el APK en tránsito o en disco** | HTTPS; sha256 en el manifiesto verificado por la app antes de instalar; Android verifica la firma. |
| **Redirigir la app a otro servidor (SSRF/phishing de actualización)** | El host del catálogo va horneado en el build de release, igual que el de la API; nunca viene del manifiesto ni de un campo editable. La URL de descarga se acepta solo si su host es el horneado. |
| **Enumerar o descargar APK sin ser de la flota** | Token de dispositivo para el manifiesto; descargas por URL firmada de 10 min. El APK no tiene secretos, pero revela la superficie de la API. |
| **Fuerza bruta del código de inscripción** | Códigos de un solo uso (10 caracteres de un alfabeto sin ambigüedades, ~50 bits), 24 h de vida, guardados como hash, throttle por IP y registro con `ip_hash`. |
| **Hacerse pasar por municipal** (un teléfono personal que pide trato de municipal, o al revés) | El tipo sale del código que emitió el administrador; nada del request lo cambia. |
| **Teléfono robado** | Revocar el token de dispositivo en el panel (deja de recibir actualizaciones) **y** el procedimiento del runbook §8.5 en `seguridad-graneros` (quitar rol `patrullero`). El catálogo **no** borra el teléfono: eso es N3, y solo en municipales con Headwind. |
| **APK viejo o de depuración** | Fase 0: 426 en toda la API de terreno salvo el pánico, también al pedir token. |
| **Escape de la isla** | Docker rootless por usuario, sin grupo `docker`; runner de usuario. Un compromiso de la isla no alcanza la base de `app-seguridad`. |
| **Keystore** | Nunca en la isla, nunca en el repo, nunca en el CI fuera del job de `apk.yml`. |
| **Headwind (F3)** | Sin MFA en Community → panel **solo** por VPN, igual que §4.2; Postgres solo en la red interna de la isla; no abrir el 31000 a internet sin decisión explícita; nunca un teléfono `personal`. |

---

## 7. Respaldos y operación

- MariaDB de la isla: mismo patrón cifrado (age) → R2 que el resto (`project_respaldos_r2_graneros`),
  con prueba de restauración.
- `almacen/` (APK): se respalda también, aunque cada APK es reproducible desde la Release de
  GitHub; lo que no es reproducible es la base (inscripciones, consentimientos, historial de
  publicación).
- Limpieza: conservar las últimas 5 versiones por canal; el resto se archiva.
- Observabilidad: teléfonos sin consultar en > 48 h y teléfonos bajo la versión mínima, como
  columnas y filtros del listado de dispositivos (sin ubicación).

---

## 8. Ley 21.719 (vigencia 1-dic-2026, con prórroga en discusión), régimen laboral y Ley 17.336

Lo que sigue son **decisiones de diseño y preguntas para Jurídica**, no afirmaciones legales.

### 8.1 Lo que el diseño ya hace

- **Finalidad declarada:** mantener actualizada y segura la app de trabajo. La **ubicación** de la
  patrulla ya la trata `seguridad-graneros`, durante el turno y con su propia finalidad; el
  catálogo **no** recoge ubicación, IMEI, número de teléfono, inventario de apps ni nada del resto
  del teléfono. Decisión de diseño, no opción configurable.
- **Minimización distinta por tipo** (§4.6): del personal, solo versión de la app, nivel de API y
  última consulta; del municipal, además modelo e inventario.
- **Ningún control del teléfono personal**: ni *device owner*, ni perfil de trabajo, ni borrado,
  ni actualización sin confirmación. El municipio no administra ni ve nada fuera de la app.
- **Consentimiento explícito registrado** al inscribir un personal (fecha + versión del texto), y
  **baja** que borra los datos de uso de ese teléfono sin tocar el teléfono (§4.6).
- **Trazabilidad:** registro de quién emitió códigos, publicó, promovió, revocó o dio de baja.
- **Headwind (F3)** cambia la ecuación: la tabla oficial trae «Tracking the device locations»,
  inventario y borrado remoto. Si se monta: ubicación **apagada** en la configuración (la app de
  terreno ya reporta en turno), **solo teléfonos municipales**, base de licitud escrita **antes**
  de enrolar el primero, y borrado remoto registrado con quién lo ordenó. Sobre teléfonos
  personales **no se monta**, punto.

### 8.2 Decisiones para Jurídica (antes de inscribir el primer teléfono personal)

1. **Régimen de cada integrante de las patrullas** (planta o contrata bajo el Estatuto
   Administrativo para Funcionarios Municipales, Código del Trabajo, honorarios). De eso depende
   qué norma rige el uso de un bien propio para el servicio; el pedido de César mencionó el Código
   del Trabajo, y no está verificado que aplique a todos.
2. **¿Puede el municipio pedir el uso del teléfono personal?** El diseño asume que **no es
   obligatorio**: es voluntario, con la alternativa de un teléfono municipal, y sin consecuencia
   para quien diga que no. Jurídica confirma o corrige.
3. **Compensación** por el uso del equipo y de los datos móviles personales: si corresponde, con
   qué base y monto, y si la Contraloría tiene criterio al respecto.
4. **Base de licitud del tratamiento en el teléfono personal.** El consentimiento dentro de una
   relación de dependencia puede no considerarse libre; ¿la base es el consentimiento, la función
   pública, la ejecución de la relación, o una combinación? Esto decide si basta el «acepto» de la
   app o hace falta además un acto administrativo.
5. **Texto de consentimiento e información al funcionario** (el plan deja uno provisional): qué
   instala, qué datos manda (§4.6), para qué, cuánto se guardan, cómo retirarse y a quién pedir
   acceso o supresión (derechos ARCOP).
6. **Retiro del consentimiento**: ¿equivale a pedir la baja (§4.6) y a dejar de usar la app en ese
   teléfono? ¿Qué pasa con la continuidad del servicio de esa persona?
7. **Responsabilidad por pérdida, robo o daño** de un teléfono personal usado en el servicio.
8. **Plazo de conservación** de las filas dadas de baja (alias, fechas, quién) y del registro de
   actividad.
9. **Acto administrativo o instrucción** de la Dirección que declare la finalidad, la
   voluntariedad y la información al funcionario, antes de inscribir el primer teléfono (ya
   estaba como §11.7).

### 8.3 Ley 17.336

El catálogo es código propio. Headwind es Apache-2.0: permite uso y modificación y exige
conservar avisos de licencia y `NOTICE`; si se modifica, se documenta. `fdroidserver` (plan B) es
AGPL-3.0: sin problema mientras no se modifique y sirva como servicio. Shelter (citado en §3.5) es
GPL-3.0 y **no** se integra. Ninguna de las opciones obliga a pagar para el uso descrito, salvo
Intune.

---

## 9. Plan por fases

| Fase | Qué | Depende de | Sale cuando |
|---|---|---|---|
| **0** | **Mínimo forzado en `seguridad-graneros`** (§4.5): cabecera de versión + middleware 426 (pánico exento) + la cola conserva lo que recibe 426 + runbook. | Nada | Suite verde; APK de release envía la cabecera |
| **1a** | Spike en el emulador `terreno` y un teléfono real: plugin `ActualizadorPlugin`, `REQUEST_INSTALL_PACKAGES`, `setRequireUserAction`. Resultado anotado en este spec. | Nada | Sabemos si es silenciosa (municipales) o con confirmación |
| **1b** | Sistema `dispositivos-graneros` desde el scaffold (`--shared=muni`, sin `--frontend=inertia-react`): modelos con tipo, lector de APK, canales, API `/catalogo/v1`, inscripción con consentimiento, baja, panel Filament. TDD. | Plan | Suite + PHPStan + Pint verdes |
| **1c** | Cliente en la app de terreno (consulta, aviso fuera de turno, inscripción con consentimiento, descarga, sha256, instalación, 410 de baja). Release `v1.1.0` que ya trae el actualizador. | 1a, 1b | Una versión `v1.1.1` llega desde el catálogo al emulador |
| **1d** | Isla `app-dispositivos` en AncondaWeb + bloque de Caddy + respaldos. **Lo ejecuta César** (sin VPN no se llega; ningún agente instala en el servidor). | 1b, dominio (§11) | Panel accesible solo por VPN; `/catalogo/v1` por HTTPS |
| **1e** | Inscripción de la flota (municipales y personales que acepten) en la visita de §6 o la siguiente, y actualización del runbook §6/§6-bis/§14. | 1c, 1d, primera tanda de §6, **§8.2 resuelto para los personales** | Toda la flota inscrita y en `estable` |
| **2** | Piloto Headwind Community en un teléfono **de prueba municipal** en un entorno local (no producción): confirmar kiosco/bloqueo/borrado en Community, sondeo sin 31000, detrás de proxy. | Decisión N3 de la Dirección | Informe con lo verificado |
| **3** | Headwind en la isla (o Intune, si TI lo confirma) **solo para teléfonos municipales** reiniciados de fábrica. | Fase 2 + §11 resueltas | — |

---

## 10. Lo que este spec NO hace

- No instala nada en servidores, no crea repos, no toca el Caddyfile de producción ni DNS.
- No reemplaza la primera tanda por cable (§6) ni la revocación de tokens (§8).
- No resuelve robo con borrado del teléfono: eso es N3, y solo para municipales.
- No gestiona ni crea perfiles de trabajo (§3.5).
- No da respuestas legales: §8.2 son preguntas para Jurídica.

---

## 11. Decisiones pendientes (César, Dirección de Seguridad Pública o Jurídica)

1. ~~**¿Los teléfonos de patrulla son municipales o personales?**~~ **Resuelta (César,
   2026-10-01): de ambos tipos.** Se refleja en §2-bis y §4.6.
2. **¿Se acepta reiniciar de fábrica los teléfonos municipales** para enrolarlos como *device
   owner*? (Solo si se quiere N3.)
3. **¿La Dirección necesita kiosco o borrado remoto** en los municipales? Si no, la Fase 2–3 no se
   hace.
4. **¿Hay Intune en la licencia M365?** (runbook §6-bis.B.1). Si sí, Intune reemplaza a Headwind
   en la Fase 3 para los municipales.
5. **Dominio** del catálogo (propuesta `dispositivos.municipalidadgraneros.cl`) y quién crea el
   registro DNS.
6. **Quién publica y quién promueve.** El sistema nace con cuatro ojos encendido; la Dirección
   puede apagarlo (`catalogo.cuatro_ojos`).
7. **Acto administrativo / instrucción** que declare la finalidad y la información al funcionario
   (Ley 21.719), antes de inscribir el primer teléfono — ahora parte de §8.2.
8. **Registro como desarrollador en Android (verificación 2027)** a nombre de la Municipalidad.
9. **Las nueve preguntas de §8.2** (Jurídica), antes de inscribir el primer teléfono personal.
   Mientras no estén, la Fase 1e inscribe solo municipales.
