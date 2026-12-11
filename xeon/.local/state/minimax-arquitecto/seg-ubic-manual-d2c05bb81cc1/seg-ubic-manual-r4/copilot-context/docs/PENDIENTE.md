# Qué queda pendiente

> **Corte al 2026-11-30 (léelo primero).** El sistema **está publicado**: `https://seguridad.municipalidadgraneros.cl` responde 200 en `/`,
> `/login` y `/admin/login`, y 204 en `/up` (verificado 2026-11-30). Las secciones de abajo conservan su fecha; lo
> cerrado desde el 1-oct quedó marcado en su sitio con «RESUELTO» y la fecha 2026-11-30, y lo que no se pudo comprobar
> dice «sin verificar».
>
> - **Fusionado a `main`** (cada merge dispara el despliegue): R6 (#373), R7 (#377), R8a (#379) y la APK de terreno
>   1.3.11 (#381; release `v1.3.11` publicada el 2026-11-29, con el token de terreno cifrado en el Keystore,
>   `a4e37d7e`, PR #380). R9 (#383, `b0839715`: restablecimiento del segundo factor con el aviso `SegundoFactorRestablecido`, y
>   `queue-prefork` instalado y **apagado**; encenderlo lo decide César) está fusionado a `main`; su instalación
>   (run de despliegue 46345548181) queda **sin verificar**: el run no había concluido al escribir este corte.
> - **Definido en la configuración del servidor (verificado 2026-11-30), sin probar el efecto:** correo por `graph`
>   con todas sus claves (que el correo llegue: **sin verificar**); `backup.backup.password` (la copia de la clave
>   fuera del servidor: **sin verificar**); `INDICE_RUT_CLAVE` cargada y el índice de RUT al día (2/2, según dev-ec);
>   Redis con contraseña (sin ella responde `NOAUTH`, comprobado el 30-nov por dev-ec).
> - **APK:** el keystore de firma existe y su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec). El
>   environment `apk-firmado` sólo firma desde etiquetas `v*` (verificado 2026-11-30 con la API de GitHub) y **sigue
>   sin revisores obligatorios**.
> - **Interruptores:** tabla en «Interruptores en producción (30-nov)», más abajo. `exigir-telefono-identificado`
>   está encendido desde el 2026-11-28 11:07. `grabacion-de-terreno` figura encendido: **decisión pendiente de César**.
> - **Carriles abiertos al 30-nov:** #382 (tiempo límite de Pest en el Xeon), #385 (dependencias menores) y #387
>   (filtro por sector en Incidentes). En construcción, sin PR todavía: Filament 5.12, precisión de la geocerca y
>   sellado de sesiones.
> - **Lo que sigue abierto para César, la Dirección y Jurídica:** `~/Dev/reports/muni/seguridad-pendientes-20261130.md`.

> **Corte al 2026-10-01 (corte anterior).** Este archivo es el registro largo y acumulado; las secciones de abajo
> conservan su fecha y no se reescribieron. Lo vigente, verificado contra `origin/develop`:
>
> - **Resuelto desde el 09-29:** auditoría security-audit (#51), arreglos de diseño del tutorial (#52), capturas de los
>   manuales regeneradas en WebP, guiones al día, demo-engine v1.16.1 (el tag `v1.16.0` quedó por error sobre la
>   1.15.0: no fijarlo), axios 1.20, folio del primer registro del año sin deadlock, Vitest estabilizado,
>   `.env.example` con `CARGA_REVERB_AUTH_URL`, `DENUNCIA_CON_FOTOS_*` y `REDIS_QUEUE_BLOCK_FOR` (`62a8279d`; el test
>   `DocumentacionAlDiaTest` no se corrió al hacer este corte).
> - **En curso:** vista de demostración (`feat/vista-de-demostracion`, decisiones D1 a D12 revisables por César).
> - **Para César:** decisión #17 antes del merge a `main`, SQL de `docs/migraciones/` y variables nuevas en producción,
>   `docker/teselas/preparar-teselas.sh`, las 11 decisiones de la lista E del tutorial, `DEMO_VERSION_TERRENO`,
>   borrar ~40 ramas remotas mergeadas.
> - **Técnico:** regrabación del tutorial, capturas del patrullero, `patrullero/31` sin transcriptor, riesgo 1020 en
>   `CreateRecord` (folio), Ziggy con nombres de rutas de demo (leve).
>
> Detalle y orden: **`docs/PENDIENTES-TUTORIAL-Y-DEFECTOS.md`**. El traspaso del 09-29 quedó como histórico en
> `docs/PENDIENTE-2026-09-29.md`.

Estado al **2026-08-30** (la sección 5 se cerró el 2026-08-29; el 2026-08-30 se le
sumaron el escalamiento y la observabilidad. El resto sigue como estaba al
2026-08-23). El sistema **ya corre en el VPS municipal**, en su
propia isla, ~~pero **no está publicado en internet**: se llega por VPN y túnel
SSH~~ — **RESUELTO**: publicado en `https://seguridad.municipalidadgraneros.cl` (verificado 2026-11-30). Cómo entrar, cómo desplegar y cómo comprobarlo: **`docs/DESPLIEGUE.md`**.

---

## Interruptores en producción (30-nov)

Foto de la tabla `features` de producción al 2026-11-30 (verificado 2026-11-30; una fila global por interruptor). Es
una foto con fecha, no la fuente: el valor vigente se mira en el panel («Interruptores del sistema») o con
`php artisan feature`, y cómo encender cada uno está en `docs/DESPLIEGUE.md`. La última columna es el valor de
`config/features.php`, que sólo rige cuando no hay fila.

| Interruptor | Producción (30-nov) | `config/features.php` |
|---|---|---|
| `aviso-por-proximidad` | **Encendido** | apagado |
| `boton-de-emergencia` | **Encendido** | encendido |
| `escalar-por-prioridad` | **Encendido** | apagado |
| `exigir-telefono-identificado` | **Encendido** (desde el 2026-11-28 11:07) | apagado |
| `geocerca-de-terreno` | **Encendido** | apagado |
| `grabacion-de-terreno` | **Encendido** — ver «Pendiente» | apagado |
| `iconos-de-vehiculos` | **Encendido** | apagado |
| `incidentes-en-tiempo-real` | **Encendido** | apagado |
| `ingreso-con-huella` | **Encendido** | apagado |
| `medicion-de-terreno` | **Encendido** | apagado |
| `metodo-fuerte-para-administradores` | **Encendido** | apagado |
| `rastro-nativo-captura` | **Encendido** | apagado |
| `rastro-nativo-de-terreno` | **Encendido** | apagado |
| `segundo-factor-de-terreno` | **Encendido** | apagado |
| `un-reportero-por-turno` | **Encendido** | apagado |
| `cierre-por-inactividad` | Apagado | apagado |
| `consola-react` | Apagado | apagado |
| `denuncia-en-react` | Apagado | apagado |
| `difuminado-de-caras` | Apagado | apagado |
| `dotacion-en-el-mapa` | Apagado | apagado |
| `mapas-del-panel` | Apagado | apagado |
| `patente-por-foto` | Apagado | apagado |
| `pwa-del-vecino` | Apagado | apagado |
| `sugerencia-de-mismo-hecho` | Apagado | apagado |
| `tablero-de-gestion-ampliado` | Apagado | apagado |
| `version-nueva-en-pantallas` | Apagado | apagado |
| `eventos-de-camaras` | Sin fila informada: regiría el archivo (**sin verificar**) | apagado |
| `modo-demostracion` | Sin fila informada: regiría el archivo (**sin verificar**) | apagado |
| `texto-legal-del-correo` | Sin fila informada: regiría el archivo (**sin verificar**) | apagado |

**Pendiente:**

- **`grabacion-de-terreno` figura encendido y este documento no registra cerradas sus puertas** (respuesta de
  Asesoría Jurídica sobre la Ley 21.802, acto administrativo, EIPD y WER medido en teléfono real; ver «Grabación de
  audio de terreno», más abajo, y `docs/DESPLIEGUE.md`). **Decide César:** confirmar por escrito que las puertas están
  cumplidas o apagarlo. Este documento no afirma que sea lícito ni que no lo sea.
- `exigir-telefono-identificado`: el único teléfono sin identificar se usó por última vez antes del encendido y
  queda bloqueado (verificado 2026-11-30).
- `ingreso-con-huella`, `aviso-por-proximidad`, `geocerca-de-terreno` y los dos del rastro nativo están encendidos;
  las pruebas en teléfono real que este documento pide para cada uno no constan hechas acá (**sin verificar**).
- `queue-prefork` no es un interruptor de esta tabla: se enciende con `QUEUE_PREFORK=true` en el entorno, está
  instalado y apagado, y encenderlo lo decide César (`docs/DESPLIEGUE.md`, «Workers preforkeados»).

## 1. Lo que falta para que la Muni pueda usarlo de verdad

Por orden: sin lo primero, nada de lo demás se nota.

| Qué falta | Quién puede hacerlo |
|---|---|
| **Crear el administrador** (`env:provision`, ver DESPLIEGUE.md) | Quien tome el sistema |
| ~~**Publicarlo**: bloque en el Caddyfile + registro DNS en Cloudflare~~ — **RESUELTO**: `https://seguridad.municipalidadgraneros.cl` responde 200 en `/`, `/login` y `/admin/login`, y 204 en `/up` (verificado 2026-11-30) | TI municipal / quien administre el DNS |
| ~~**Credenciales de Microsoft Graph** en el `.env`~~ — **RESUELTO** en la configuración: el mailer por omisión es `graph` y sus claves (tenant, cliente, secreto, remitente y vencimiento) están definidas (verificado 2026-11-30); que el correo **llegue** sigue **sin verificar**. Texto original: el código del segundo factor viaja por correo, igual que los avisos del CAD. Con `MAIL_MAILER=log` sale al registro del servidor (sirve para desarrollar, no para operar); con `MAIL_MAILER=graph` y las credenciales incompletas no sale a ninguna parte. `php artisan app:doctor` y la pantalla **Salud del sistema** dicen cuál de los dos casos es. | Quien administre el Microsoft 365 municipal |
| **Datos reales**: patrullas, tipología de incidentes, usuarios | Dirección de Seguridad Pública |
| ~~**Keystore de firma del APK**~~ — **RESUELTO**: existe y su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec; sin verificar por esta vía). Releases firmadas `v1.3.10` y `v1.3.11` publicadas (verificado 2026-11-30 en GitHub) | La Muni |
| **Texto del aviso de privacidad de la denuncia** (`config/privacidad.php:12-24`) — quién es el responsable formal del tratamiento, la base de licitud exacta y si el RUT sigue siendo obligatorio para toda denuncia o sólo para las que identifican a alguien. Está marcado como BORRADOR en el propio código. La Fase 2 no lo redacta ni lo aprueba; sólo garantiza que siga siendo editable sin desplegar frontend (se lee de configuración en el servidor y viaja como prop, nunca escrito dentro de un `.tsx`). | Municipalidad de Graneros (Secretaría Municipal / Asesoría Jurídica) |
| **Quién atiende el buzón de derechos ARCOP** (`DENUNCIA_CORREO_CONTACTO`, `config/privacidad.php:38-45`). El correo ya se publica en el formulario y se seguirá publicando. | Mismo dueño |
| **Texto legal de la casilla del correo**: Jurídica entrega `VECINO_AVISO_CORREO` y su versión (`VECINO_VERSION_AVISO_CORREO`); luego encender `texto-legal-del-correo` (`docs/DESPLIEGUE.md`, tabla de variables del vecino). Hasta entonces el borrador no se muestra y cada consentimiento graba `solo-casilla-2026-11-24`. | Asesoría Jurídica; enciende César |

> **Corrección (2026-09-02): el «nadie puede entrar al panel» NO era culpa de
> Graph.** Este documento culpaba a las credenciales de Microsoft 365 de que el
> segundo factor no llegara. El diagnóstico era falso: la pantalla de
> verificación generaba el código, lo hasheaba y lo guardaba, pero **nunca
> llamaba a la notificación** —el scaffold sí lo hace; la línea se perdió al
> generar este proyecto—. Con Graph configurado a la perfección tampoco habría
> salido nada. Ya está arreglado: hoy el código y su correo son los del paquete
> (`laravel-muni-mfa`, que notifica con `Muni\Mfa\Notifications\CodigoDeAcceso`;
> cubierto por `tests/Feature/MfaDelPaqueteTest.php`), y `MFA_SHOW_CODE` pasó a
> ignorarse fuera de desarrollo para que la salida fácil no sea dejar el
> segundo factor impreso junto al formulario. Las credenciales de Graph siguen
> haciendo falta, pero por lo que de verdad dependen de ellas: que el correo
> salga.

*(2026-11-30: ya está publicado, ver el corte de arriba; el párrafo queda como registro.)* **Mientras no se publique, la app de terreno no sirve** —los patrulleros no
tienen VPN en la calle— **y la denuncia ciudadana es inalcanzable**. Son las dos
razones de ser del sistema, así que publicarlo no es un trámite: es lo que falta.

### Lo que hay que cambiar el día que se publique (junto, no por partes)

> **2026-11-30:** el sistema ya está publicado y el APK 1.3.11 firmado apunta al dominio real
> (`SERVIDOR_DE_PRODUCCION` en `tools/fijar-servidor-terreno.mjs`). Los puntos 1 a 3 no se comprobaron uno por
> uno en el VPS (**sin verificar**); la lista queda como registro.

1. Caddyfile → `127.0.0.1:8050`, y el WebSocket → `8051`.
2. DNS en Cloudflare, en **gris** (sin proxy), como `analitica`.
3. `.env`: `APP_URL`, `FORZAR_HTTPS=true` (marca sola la cookie de sesión como
   segura), `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME=https`.
4. ~~`trustProxies`~~: **hecho**. Estaba con `at: '*'` —confiando en cualquiera,
   que es el peor de los casos: se evadían los ocho límites por IP con una
   cabecera falsa—. Ahora confía solo en los rangos privados y se acota con
   `TRUSTED_PROXIES`. Si el proxy quedara fuera de esos rangos, hay que añadirlo
   ahí o `request->ip()` pasará a ser la del proxy para todo el mundo.
5. Recompilar el APK contra el dominio real.

### Lo que ya no aplica de la versión anterior de este documento

- ~~Nunca salió de una máquina de desarrollo~~: corre en el VPS desde el 23-08-2026.
- ~~Secretos `DEPLOY_*`~~: el despliegue ya no usa SSH desde GitHub, sino un
  runner dentro de la isla.
- ~~GitHub Actions bloqueado por facturación~~: funciona.
- ~~`BACKUP_ARCHIVE_PASSWORD` con el marcador del scaffold~~: se generó una clave
  real en el servidor. **Sigue pendiente guardarla fuera del servidor**: si se
  pierde la máquina y quedan los respaldos pero no la clave, no se recupera nada. Al 2026-11-30 la clave sigue
  definida en el servidor (`backup.backup.password`, verificado 2026-11-30); la copia fuera del servidor,
  **sin verificar**.
- ~~Migración `patrullas → vehículos`~~: no aplica, la base de producción nació
  vacía.

## 2. Datos reales de la Muni

El sistema arranca con datos de ejemplo que hay que reemplazar:

- **Patrullas**: vienen tres (`P-01`, `P-02`, `P-03`) con nombres genéricos. Los
  códigos y nombres reales se cargan desde el panel.
- **Tipos de incidente**: nueve del catálogo inicial. La tipología real la define
  la Dirección de Seguridad Pública, y se administra sin tocar código.
- **Usuarios**: los cinco de demostración (`*@seguridad.test`, contraseña
  `password`) **no se siembran en producción**, pero hay que crear los reales y
  asignarles rol.
- **Bbox de la comuna**: `config/despacho.php` trae un rectángulo aproximado. Si
  la comuna tiene sectores fuera de él, las coordenadas se rechazan.

## 3. App móvil en tiendas

El APK de pruebas se genera y se instala directamente (`apk.yml`). Publicar exige
decisiones que no son técnicas:

- **Google Play**: cuenta de Play Console (~25 USD, pago único) y un **keystore de
  firma**. Si ese keystore se pierde, no se puede volver a publicar la app con el
  mismo identificador — guardarlo como secreto y respaldarlo aparte.
- Google **revisa manualmente** el uso de ubicación en segundo plano: hay que
  justificarlo por escrito.
- **iOS**: cuenta de Apple Developer (99 USD/año) y runners macOS en el pipeline.
  No está preparado; sería trabajo nuevo.

La PWA de `/terreno` **ya no existe** (Fase 3): el patrullero sólo opera con el APK, ~~y el APK firmado
es lo que falta~~ — **RESUELTO**: releases firmadas `v1.3.10` (2026-11-26) y `v1.3.11` (2026-11-29, PR #381), verificado 2026-11-30 en GitHub (ver «Fase 3» al final).

## 4. Decisiones de producto que quedaron abiertas

Ninguna es un defecto: son cosas que se resolvieron de una manera y podrían
resolverse de otra.

- **El sistema sugiere, no decide.** La patrulla más cercana se propone y el
  operador asigna; la prioridad se precarga del catálogo y el operador la ajusta.
  Fue deliberado: que un CAD despache solo es un riesgo operativo. Si se quiere
  triage automático, es una decisión nueva.
- **La denuncia ciudadana entra como `sin_confirmar`.** Alguien de la central
  tiene que confirmarla para que se despache. Si nadie mira esa columna, las
  denuncias no llegan a ninguna parte.
- **El pánico queda asignado al propio móvil** que lo pidió. No convoca a los
  demás automáticamente.
- **El rastro GPS se purga a los 30 días** (`DESPACHO_RASTRO_DIAS`). Cambiar ese
  plazo es una decisión con implicancias legales, no de configuración.

- **La bitácora del vecino se conserva lo mismo que los vínculos: a ratificar por Jurídica.**
  `activitylog:clean vecino` borra las filas del canal `vecino` a los `vecino.bitacora_dias` días
  (`VECINO_BITACORA_DIAS`), que sin declarar sigue a `DESPACHO_DENUNCIA_CONSERVACION_DIAS` (180,
  default conservador, no una política decidida). Es el plazo que el sistema ya usa para los
  vínculos teléfono↔aviso, no un plazo legal: Jurídica debe ratificarlo o fijar otro. Mientras
  tanto, `vecino:purgar` quita `dispositivo_id` e `ip_hash` de las filas de avisos fuera de plazo y
  de teléfonos borrados.
- ~~**El `activitylog:clean` global no borra nada en producción.**~~ — **RESUELTO** en `24b09cc2` (2026-10-02): `routes/console.php` lo agenda con `--force`, y el del canal `vecino` también. Que la purga esté corriendo en producción queda **sin verificar**. Texto original: El comando de spatie usa
  `ConfirmableTrait`: con `APP_ENV=production` y sin `--force` pide confirmación, el planificador
  no es interactivo y sale sin borrar. La política de 365 días del resto de la bitácora (M2) está
  escrita y no se aplica. Agregar `--force` empieza a borrar bitácora de más de 365 días: decisión y
  respaldo previos (no se cambió junto con la del vecino a propósito).

## 5. Mejoras identificadas, no urgentes

- **Foto del E2E de emulador sin automatizar** (cámara del emulador): el caso
  «resolver con foto sin señal» de `e2e/android/terreno-apk.spec.ts` queda en
  `fixme` hasta que se confirme, en un emulador real y 3 veces seguidas con
  `E2E_FOTO=1`, que los identificadores de la cámara AOSP son los de
  `tomarLaFotoDelEmulador`. Dueño: quien mantenga el CI.
- ~~Falta el favicon~~ y ~~la pantalla de acceso dice «SISTEMA MUNICIPAL»~~:
  hechos. De paso apareció que el manifest de la PWA apuntaba a iconos que no
  existían.
- **Sin verificar**: el panel autenticado nunca se ha visto en este servidor
  (hace falta crear el administrador primero), ni se comparó el modo claro
  contra el oscuro.

- ~~**Notificar al operador** cuando llega una denuncia ciudadana~~: **hecho**
  (2026-08-29). De paso apareció que el tablero **ni siquiera escuchaba**
  `incidente.creado`: la denuncia entraba, quedaba en «por confirmar» y —como
  sin confirmar no se despacha— el vecino avisaba y no pasaba nada hasta que
  alguien recargara. El widget del resumen tenía el mismo hueco.
- ~~**Consulta de folio para el vecino**~~: **hecha** en `/consultar`, con folio
  **y RUT completo**. El RUT completo y no los últimos dígitos porque el folio es
  correlativo y predecible: con cuatro dígitos son diez mil combinaciones por
  folio y se podía confirmar «el RUT terminado en X denunció algo», que en
  seguridad pública tiene riesgo de represalia. La respuesta trae el estado y
  nada más, y **todos los fallos responden exactamente lo mismo** para que no se
  puedan recorrer los folios.
- ~~**Reasignar desde el mapa**~~: **hecho**, desde el globo de cada incidente.
  Debajo faltaba la operación: `reasignar()` mueve el incidente en una sola
  transacción, en vez de desasignar y volver a asignar dejando un hueco en el
  que nadie va.
- ~~**Exportar el histórico**~~: **hecho**, en CSV desde la pantalla del reporte.
  Sin datos del denunciante ni descripción: cuenta cuánto y cuándo, no quién.
- ~~**Métricas de tiempo de reacción**~~: **hechas**. El reporte medía un solo
  intervalo —cuánto tarda la patrulla en *tocar aceptar*—, que no dice si llegó.
  Ahora mide los cuatro tramos con mediana, percentil 90 y máximo, y abre la
  llegada por prioridad.
- ~~**Escalar lo que nadie atendió**~~: **hecho** (2026-08-30). Un comentario en
  `AvisoDelCad` decía que el correo salía «desde `EscalarSiNadieAtendio`» y esa
  clase no existía: una denuncia avisaba UNA vez y, si nadie miraba la pantalla,
  no volvía a pasar nada. `avisos:escalar` corre cada dos minutos y no reescala
  lo ya escalado.
- ~~**Enterarse de que la parte asíncrona murió**~~: **hecho** (2026-08-30). Con
  la cola caída las denuncias entraban igual y no sonaba nada: idéntico a una
  noche tranquila. Ahora el worker y el planificador dejan latido, los trabajos
  fallidos quedan en la auditoría, y hay pantalla **Salud del sistema** (misma
  lógica que `php artisan app:doctor`) más un aviso arriba de cada página del
  panel cuando la cola no entrega. Lo primero que destapó fue real: el correo
  apunta a Graph sin credenciales.
- **OSRM**: el grafo se recorta a un bbox de Graneros y hay que regenerarlo
  (`make osrm-datos`) si la comuna cambia de límites o se quiere ampliar la zona.

## 6. Deuda del ecosistema

En **`~/Dev/scaffold-laravel-filament-pwa`**, rama `fix/mfa-codigo-visible`, hay
dos commits **sin mergear** con cinco defectos del scaffold que se propagan a todo
proyecto generado desde él. El más grave: **el segundo factor no protegía ninguna
acción del panel Filament** en ningún sistema generado.

Quedaron sin mergear a propósito, para que se revisen antes — ese repo lo edita
más de una persona.

También vale una **auditoría del ecosistema**: si otros sistemas Filament tuyos
tienen middlewares propios que asumen aplicarse sobre acciones de Livewire,
probablemente tampoco se estén ejecutando.

**Sentry/GlitchTip y el cuerpo de los formularios.** Este repo ya fija `max_request_body_size =>
'never'` y filtra los campos del vecino (`config/sentry.php`, `App\Support\Errores\FiltroDeSentry`).
**Ningún otro repo del ecosistema fija esa opción**: todos mandan el default `'medium'` y, ante una
excepción, el cuerpo del POST llega en claro a GlitchTip. Lista de repos y cómo corregirlo en
`~/Dev/PENDIENTE-OTROS-REPOS.md` §5; lo natural es llevarlo al scaffold o a `laravel-muni-shared`.

**laravel-muni-ui: la cabecera oscura de la barra lateral deja el texto de la marca ilegible en modo
claro.** La hoja del tema (publicada en `public/vendor/muni-ui/filament.css`, regla
`.fi-sidebar-header`) pinta la cabecera con un degradado petróleo también con el panel en claro, pero
no aclara `.fi-logo`: Filament lo deja en `--gray-950` y «Administración» (o el nombre de marca que
tenga cada sistema) queda a 1,35:1 en el menú móvil. Afecta a todo sistema que use el tema y no tenga
logo en imagen. Arreglo en el paquete: `.fi-sidebar-header .fi-logo { color: var(--mg-sb-txt) }`.
Este repo lo tapa con un override en `resources/css/filament/admin/theme.css` (`a58040a`) que se
borra cuando llegue la versión corregida del paquete. **Para César.**

## 7. Lo que este sistema NO hace

Para que no haya sorpresas:

- No consulta antecedentes de personas ni patentes (RMS).
- No se integra con telefonía (VoIP/CTI).
- No tiene capas de puntos de interés (cámaras, colegios, zonas de riesgo).
- No comparte datos con los otros sistemas municipales: el aislamiento es
  deliberado y está protegido por un test candado (Ley 21.719).
- No usa SSO: la autenticación es propia, con segundo factor por llave de acceso, aplicación autenticadora o
  código por correo (`config/muni-mfa.php`, `metodos_permitidos`).

---

## Deudas de la Fase 4.1 — Desatascar el embudo (revisión final 2026-09-22)

Hallazgos del revisor del cierre de rama que no bloquearon el merge pero quedan para después.

| Deuda | Contexto | Prioridad |
|---|---|---|
| **Escalamiento puede duplicar correos bajo congestion** | Si `avisos:escalar` corre cada 2 min y la cola está detenida > 2 min, el mismo incidente reescala en cada corrida por nivel. El control `yaEscalados()` lee la fila que escribe el worker (`AvisoDelCad implements ShouldQueue`). Sin sincronía, vuelve a enviar. | P2 — mitiga: monitoreo de Horizon |
| **«Seleccionar todo» cruza páginas** | Filament no limita la selección a la página actual (`shouldDeselectAllRecordsWhenFiltered` está en verdadero pero no hay `selectCurrentPageOnly()`). Un lote de 566 avisos confirma sin limit y una carrera (`TransicionInvalida` de otro operador) aborta el bucle a mitad. | P3 — mitiga: tabla con paginación |
| **Motivo de descarte vive sólo en columna** | `motivo_cancelacion` se guarda en `incidentes` pero **no en `activity('despacho')`**: el help dice «queda en la auditoría» pero solo queda en la columna. Grep en las vistas: `motivo_cancelacion` nunca se pinta en ningún lado (no es un vector XSS, pero la promesa falsa molesta). | P4 — cosmético |
| **Validación del host Reverb**: falso verde y falso rojo | El paso `imagen.yml` acepta cualquier host con punto (`reverb.internal` da verde falso) y rechaza IPv6 literal. Validador en `imagen.yml` requiere refinamiento. | P3 — mitigado: el candado PHP revisa con `isValidHost()` |
| **`orderByRaw(FIELD)` anula `sortable()`** | **Preexistente** (`e59dd93`, 2026-07-29), fuera de Fase 4.1. `IncidentesTable` ordena por prioridad primero, luego por `created_at`, y un ordenamiento del usuario (`?sort=folio`) queda ignorado. Conviene tarea aparte. | P3 — UI sigue funcional |
| **Contadores de pestañas sin caché** | Cada render de `ListIncidentes` dispara 6 `COUNT` (5 pestañas + paginador). Índice `incidentes_estado_created_at_index` existe. Cachear si crece. | P3 — medible con volumen real |
| **WebSocket en producción sin infraestructura** | `docker-compose.prod.yml` lo expone en `127.0.0.1:8051` (loopback). El proxy del VPS municipal está fuera de este repo (P3/E-T3). El paso de despliegue pone en rojo si falta. | E-T3 — bloqueante para despliegue |

---

## Bloque 1 — Operación de turnos (2026-07-30)

Rama `feat/bloque-1-turnos`. 305 tests, PHPStan nivel 8 sin baseline limpio, Pint limpio.

### Pendiente ANTES de desplegar

0. **Los datos de desarrollo quedaron con la hora corrida.** El sistema corría en UTC
   pese a tener `APP_TIMEZONE=America/Santiago` en el `.env` (Laravel 11+ ignora esa
   variable si no existe `config/app.php`, y el default del framework fija UTC). Ya está
   corregido, pero **lo escrito antes del arreglo quedó guardado en UTC**: en desarrollo
   eso se ve como registros 4 horas adelantados. Como producción todavía no existe, no
   hay nada que migrar; si se hubiera desplegado antes, habría que restar el desfase a
   los timestamps históricos.

1. **Correr la migración de datos en producción.** `MigradorDePatrullas` convierte
   `patrullas`/`patrulla_turnos` a `vehiculos`/`turnos`. Es idempotente y está cubierto
   por `tests/Feature/MigracionPatrullasTest.php` (7 casos). **Sacar respaldo antes**:
   es el único punto del bloque donde un error destruye información.
   Verificar después: `Turno::count()` contra los `patrulla_turnos` previos, y que
   ningún incidente perdió su responsable.

2. **Las tablas `patrullas` y `patrulla_turnos` NO se borraron.** Deliberado: dropearlas
   en la misma entrega que migra los datos deja sin red la corrida de producción. El
   código que las usaba sí se retiró entero. Escribir la migración de drop en una
   entrega POSTERIOR, una vez confirmado que producción quedó bien.

3. **Corregir el tipo de los móviles migrados.** Los datos viejos no tenían tipo: todos
   quedan como `auto`. La Muni ajusta las motos y bicicletas desde el panel de Móviles.
   Importa porque solo los motorizados registran kilometraje.

4. ~~**La clave de los respaldos.**~~ — **RESUELTO** lo de la clave real: está definida en el servidor (`backup.backup.password`, verificado 2026-11-30). **Sigue abierto** guardarla fuera del servidor (sin verificar). Texto original: `BACKUP_ARCHIVE_PASSWORD` está con el marcador que
   trae el scaffold (`cambiame-por-algo-seguro-en-produccion`). Los respaldos van
   **cifrados** —contienen la base entera, con datos personales (Ley 21.719)— así que:

   - Cambiarla por una clave real antes de desplegar.
   - **Guardarla fuera del servidor.** Si se pierde el servidor y se conservan los
     respaldos pero no la clave, no se recupera nada: el zip es irrecuperable.

   El ciclo completo está verificado (2026-08-01): respaldo diario corriendo, extracción
   con la clave y restauración en una base limpia (44 tablas, datos íntegros). Conviene
   repetir esa prueba después del primer despliegue real:

   ```bash
   php artisan backup:run --only-db
   # extraer con la clave y restaurar en una base de prueba, NUNCA sobre la real
   ```

5. **`TURNO_HORAS_MAXIMAS`** en el `.env` de producción (16 por defecto) y confirmar que
   el scheduler corre: `turnos:cerrar-vencidos` va cada hora.

### Ya resuelto en esta rama (era pendiente y se hizo)

- ~~Recursos de Filament para inventario y combustible~~: hechos, con policy.
- ~~La app era un webview~~: ahora lleva su código, GPS de fondo, avisos y cola offline.
- ~~El rastro GPS no se dibujaba~~: recorrido por turno, reproducción y cobertura.
- ~~Portada genérica del scaffold~~: reemplazada por la landing institucional.

### Fuera del bloque (siguen pendientes)

- ~~**Bloque 2**~~: hecho. Protocolos configurables, derivaciones, infracciones (solo
  con patrullaje mixto) y fotos, en panel + PWA + app.
- ~~**Bloque 3, lo hacedero**~~: hecho. Reporte de tendencias contra el período anterior
  y endpoint de cámaras con token de servidor.

- **WhatsApp para transcribir emergencias — BLOQUEADO POR COSTO, no por código.**
  Requiere una cuenta de WhatsApp Business API a nombre del municipio, que se contrata
  por proveedor (Meta directo, Twilio, 360dialog…) y **se cobra por conversación**. Hay
  que cotizarlo antes de escribir nada: el diseño cambia según si el proveedor entrega
  el audio o hay que descargarlo, y según cuántas conversaciones al mes se puedan pagar.
  Lo que ya está listo para recibirlo: `OrigenIncidente::Whatsapp` existe, y el endpoint
  de cámaras sirve de molde para un canal autenticado por token de servidor.

- **Detección por visión en las cámaras — necesita definir la infraestructura.**
  El endpoint receptor ya existe (`POST /api/camaras/incidentes`): lo que falta es
  QUIÉN corre el modelo. Dos caminos, y la elección es de la Muni porque es plata y
  hardware, no código:
  1. En el borde (cámara o NVR con analítica propia): no consume servidor, depende de
     lo que soporte el equipo Dahua ya instalado.
  2. En un servidor con GPU: más flexible, pero es una máquina más que mantener.
  Antes de elegir conviene medir cuántos falsos positivos genera: un canal que crea
  incidentes que nadie valida termina ignorado, y ahí el sistema pierde credibilidad.
- ~~**Firma de release del APK — falta el keystore, no el código.**~~ — **RESUELTO**: el keystore existe y su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec; sin verificar por esta vía); las releases firmadas `v1.3.10` y `v1.3.11` están publicadas (verificado 2026-11-30 en GitHub). Texto original: El workflow ya firma
  si existen estos secretos en el repo; sin ellos **una release falla** (la variante
  `prueba` sigue compilando en depuración, marcada PRUEBA). Dueño: César / Municipalidad:
  `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`,
  `ANDROID_KEY_PASSWORD`. El keystore lo genera la Muni y **no se versiona**:

  ```bash
  keytool -genkey -v -keystore terreno.keystore -alias terreno \
      -keyalg RSA -keysize 2048 -validity 10000
  base64 -w0 terreno.keystore     # esto va al secreto
  ```

  Guardar el archivo original en un lugar seguro: si se pierde, **no se puede volver a
  actualizar la app publicada**, hay que republicarla con otro id.

- **Notificación push con la app CERRADA DEL TODO**: la app ya recibe los despachos en
  vivo por Reverb (WebSocket) y avisa con notificación, sonido y vibración mientras el
  proceso esté vivo — que durante un turno lo está, porque el GPS de fondo lo mantiene.
  Lo único que Reverb no puede cubrir es la app cerrada por completo: ahí el WebSocket
  no existe y solo sirve FCM, donde el propio Android mantiene la conexión. Eso implica
  crear una cuenta de Firebase a nombre del municipio — decisión de la Muni, no técnica.

  **Al desplegar**, `CORS_ORIGENES_EXTRA` en el `.env` solo si se prueba desde un origen
  distinto al del APK (`https://localhost` ya viene permitido).



---

## Auditoría de mejora (2026-08-01)

Lo que se buscó, con qué se midió y qué salió. Sirve de guía para repetirla.

| Frente | Cómo se midió | Resultado |
|---|---|---|
| Seguridad/higiene | `make auditar` | Limpio (SQL, PII en logs, open redirect, mass assignment) |
| Índices | claves foráneas sin índice, por tabla | Ninguna |
| N+1 | contar consultas con pocos y con muchos registros | **2 encontrados y corregidos** |
| Volumen del mapa | proyectar el JSON a 30 días reales | **17 MB → 0,1 MB** |
| IDOR | pedir recursos de otro turno con token válido | 403 correcto |
| XSS | payload real en un incidente, verificado en el DOM | No ejecuta |
| Degradación | apagar OSRM y medir | Cae a línea recta en 31 ms, marcado como estimado |
| Formato | `pint --test` (completo, no `--dirty`) | **35 archivos, corregidos** |
| E2E | `make e2e` | 5/5 |

### Lo que conviene recordar

- **`pint --dirty` no alcanza**: solo mira lo modificado respecto de git. Antes de
  entregar hay que correr `make pint-test`, que es lo que corre el CI.
- **Los tests de Filament pueden dar falso verde**: Laravel 13 autocarga relaciones en
  algunos contextos y se traga un error que después aparece en el navegador. Por eso el
  candado de `SinLazyLoadingTest` cuenta consultas en vez de esperar la excepción.
- **Un N+1 no se ve en desarrollo**, donde hay cuatro turnos. Hay que medirlo comparando
  pocos registros contra muchos.
- **Verificar en el navegador**: el 500 de la tabla de incidentes, el mapa con altura 0 y
  los reportes sin estilos pasaron todos los tests y solo se vieron mirando.

- **LCP de `/denuncia` (React) en el runner de CI: ~2,77 s** con 4G lenta y CPU 4× frenada, sobre el techo de 2,5 s (en local pasa). El techo en CI se subió a 3,0 s en `publico-presupuesto.spec.ts` para no bloquear la Fase 2; medir el elemento LCP y recortarlo (pantalla React en móvil) queda por hacer. Antes del cambio, el CI daba verde porque medía una página de 429 y no la denuncia.
  **El LCP ya no espera al JavaScript**: desde el 19-nov-2026 el servidor manda el marco de la denuncia (marca, título y aviso de emergencia) dibujado dentro de la raíz de Inertia (`resources/views/publico.blade.php`), y React lo reemplaza al montar. Antes el LCP dependía de que cruzaran los ~411 KB del bundle. **El CI mide sin compresión** (`php artisan serve`, en `e2e/playwright.config.ts`): 411 KB contra los ~129 KB que queda con el gzip de Caddy en producción, así que el número del CI es el peor caso, no el de producción. El techo de 3,0 s en CI **se revisa después de 4 corridas de CI con este cambio**; el mensaje del presupuesto ahora informa cuál fue el elemento LCP medido. Medir el CI con compresión (Caddy o FrankenPHP en vez de `php artisan serve`) es un cambio de infraestructura del CI y sigue fuera de alcance.

---

## Fase 3 — el terreno en React: lo que queda para César (2026-09-21)

Todo lo de esta sección **no se pudo ejecutar desde el entorno de desarrollo** (sin secretos de GitHub, sin
emulador ni teléfono, sin acceso al VPS). Qué se hizo y qué no está en `CHANGELOG.md`. Los comandos de `gh` usan
`REPO=muni-graneros/seguridad-graneros` (la cuenta de `gh` debe ser la de la Municipalidad).

> **La secuencia completa, paso a paso y lista para copiar, está en
> [`docs/DESPLIEGUE-POST-MAIN.md`](DESPLIEGUE-POST-MAIN.md)**: prerrequisitos, migración en ventana,
> interruptor, keystore, APK, revocación, lápida, monitoreo y vuelta atrás por paso. Esta sección sigue
> siendo la lista de *qué* queda y de quién es; aquella es el *cómo* y en qué orden.

**Orden recomendado, y por qué:** (1) desplegar por separado **los cambios de servidor** —el comando de
revocación, la lápida, `es_mixto` y, sobre todo, los del pánico sin coordenadas, su asignación y `capturado_en`,
que el APK nuevo ya da por hechos— por cherry-pick a `develop` → `main` (sección **0**, más abajo, y d y e; la
lista exacta y el orden están en `DESPLIEGUE-POST-MAIN.md` §7);
(2) secretos y keystore (a); (3) primer run del emulador (b); (4) release firmada y su
verificación (c); (5) instalar el firmado en TODAS las patrullas; (6) ventana de revocación (d); (7) esperar
30 días de lápida; (8) recién entonces borrar `sw.js` y mergear (puerta de despliegue, al final).

**Por qué `es_mixto` va en el paso (1) y no en el (8):** el merge de la rama es lo que despliega el único
cambio de API que trae, y entre el paso (5) y el (8) pasan ~30 días. Sin ese campo,
`resources/app-terreno/infraccion.ts` (`patrulla?.es_mixto !== true`) apaga «Cursar infracción» en **toda la
flota, en silencio, durante toda la ventana**: el APK ya estaría instalado y el servidor todavía no sabría
contestar el dato. Va antes de repartir el APK firmado, no después.

### 0) Los tres cambios de servidor que se despliegan por cherry-pick, antes del APK

Los tres cuelgan de `ec68438`, hijo directo de `origin/develop`. Dos aplican limpios y el tercero **no**:

| Commit | Qué lleva | ¿Aplica limpio sobre `develop`? |
|---|---|---|
| `fa0aa55` | `terreno:revocar-tokens` (comando + test + comentario) | Sí — sección **d** |
| `b5fb9cf` | la lápida de `public/sw.js` (+ sus tests) | Sí — sección **e** |
| `aa642fc` | `es_mixto` en la API | **No**: hay que llevarse sólo las dos piezas de servidor |

**`aa642fc` no se puede cherry-pickear entero** (comprobado en un worktree temporal desde `origin/develop`):
toca además `resources/app-terreno/tipos.ts`, `turno.test.ts` y `borrado-al-salir.test.ts`, que **no existen en
`develop`** (nacen en esta rama) y dan tres conflictos «modificar/eliminar». Las dos piezas que importan —y las
únicas que hacen falta en el servidor— sí aplican limpias. `es_mixto` ya existe como columna, en `Turno` y en la
factory de `develop`: esto sólo lo **expone por la API**.

```bash
git switch -c fase3-solo-es-mixto origin/develop
git cherry-pick -n aa642fc                 # -n: no commitea; deja los conflictos en el índice
# Se descartan los tres archivos que develop no tiene (no son de servidor):
git rm -q -f resources/app-terreno/tipos.ts resources/app-terreno/turno.test.ts \
             resources/app-terreno/borrado-al-salir.test.ts
git status --porcelain
#   M  app/Http/Controllers/Api/PatrulleroController.php
#   M  tests/Feature/ApiPatrulleroTest.php      <- y nada más
git commit -m "El turno informa si es mixto: sin ese dato la app no sabe si cursar una infracción va a fallar"
# PR hacia develop -> main; el merge a main dispara el despliegue (lo pides tú)
```

Lo que queda son exactamente **3 líneas de servidor** en `PatrulleroController::turnoComoArray()`, justo
después de `'disponible' => …` (hoy línea 513), más los tres casos de prueba que las cobran:

```php
            // La app de terreno solo ofrece «Cursar infracción» con Carabineros a bordo. Es una
            // propiedad del TURNO, no de una persona: no expone ningún dato personal.
            'es_mixto' => $turno->es_mixto,
```

Si el cherry-pick diera más guerra de la cuenta, con escribir esas tres líneas a mano en una rama desde
`origin/develop` alcanza: el cambio es aditivo y no toca `routes/api.php`.

**La lápida (e) se puede desplegar primero sin dejar a nadie sin app.** El service worker viejo sólo
precacheaba `/offline` y `offline-reintentar.js` (ver el diff de `public/sw.js` en `b5fb9cf`), así que lo único
que apaga es esa página cacheada. Nadie opera desde la PWA cuando esto se despliegue: el patrullero ya está en
el APK, o todavía en el de depuración, que habla con la API y no con el worker.

### a) ~~Keystore y los cuatro secretos~~ — **RESUELTO** — César / Municipalidad

> **2026-11-30:** el keystore existe y su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec; sin
> verificar por esta vía). Las releases firmadas `v1.3.10` y `v1.3.11` están publicadas (verificado 2026-11-30
> en GitHub). Lo de abajo queda como registro de cómo se hizo.

Sin esto una release **falla** (a propósito). El keystore no se versiona. Las contraseñas las pide `keytool` en
pantalla: no van en la línea de comandos ni en el historial.

```bash
keytool -genkeypair -v -keystore terreno.keystore -alias terreno \
    -keyalg RSA -keysize 2048 -validity 10000
# Anota la huella (SHA-256) que imprime, y guarda terreno.keystore + contraseñas en Vaultwarden y en una copia
# aparte: si se pierde, NO se puede actualizar la app instalada (hay que desinstalar y reinstalar en cada teléfono).
keytool -list -v -keystore terreno.keystore -alias terreno | grep -E "SHA256|Alias"

REPO=muni-graneros/seguridad-graneros
base64 -w0 terreno.keystore | gh secret set ANDROID_KEYSTORE_BASE64 --repo "$REPO"
gh secret set ANDROID_KEYSTORE_PASSWORD --repo "$REPO"        # pide el valor por pantalla
gh secret set ANDROID_KEY_PASSWORD --repo "$REPO"             # pide el valor por pantalla
gh secret set ANDROID_KEY_ALIAS --repo "$REPO" --body terreno # el alias no es secreto: el de -alias
gh secret list --repo "$REPO" | grep ANDROID_
```

Con un keystore PKCS12 (el de por defecto desde Java 9) la contraseña de la clave y la del almacén son **la
misma**: usa el mismo valor en `ANDROID_KEYSTORE_PASSWORD` y `ANDROID_KEY_PASSWORD`. Después borra
`terreno.keystore` del disco de trabajo (`.gitignore` ya lo cubre, pero el archivo sigue ahí).

#### a.1) CREAR el environment `apk-firmado` en GitHub — César, y no es opcional

> **Estado al 2026-11-30 (verificado con la API de GitHub):** el environment existe y sólo admite despliegues
> desde etiquetas `v*` (paso 3; según dev-ec, desde el 30-nov). **Sigue abierto el paso 2:** no tiene
> *Required reviewers*, así que quien pueda empujar una etiqueta `v*` todavía firma sin revisión.

`apk.yml` declara `environment: apk-firmado` en el job que descifra el keystore. **Eso solo no protege nada
hasta que el environment exista con revisor obligatorio**: si no existe, GitHub lo crea en la primera corrida
**sin ninguna regla**, el workflow no falla y la reja no está, aunque el YAML la nombre.

Sin la reja, los cuatro secretos `ANDROID_*` los alcanza cualquiera con permiso de push: basta empujar una
etiqueta `v*` desde cualquier rama, con el `apk.yml` que traiga esa rama.

1. Settings → Environments → **New environment** → `apk-firmado`.
2. Marcar **Required reviewers** y poner al menos a César (idealmente dos personas).
3. En *Deployment branches and tags*, limitar a etiquetas `v*` y a `main`/`develop`.
4. Comprobar: lanzar `apk.yml` con `variante=prueba` y ver que el job queda **«Waiting for review»**.

Alcanza también a la variante `prueba`, a propósito: ese APK también se instala en un teléfono de patrulla.

#### a.2) ~~CONFIRMAR el host de producción de la app~~ — **RESUELTO** — César

> **2026-11-30:** `https://seguridad.municipalidadgraneros.cl` responde 200 (verificado 2026-11-30) y es el valor de
> `SERVIDOR_DE_PRODUCCION`, contra el que se compiló la release `v1.3.11`.

`tools/fijar-servidor-terreno.mjs` exporta `SERVIDOR_DE_PRODUCCION = 'https://seguridad.municipalidadgraneros.cl'`
y en modo `release` **no acepta ningún otro** (el comodín de subdominios quedó sólo en `prueba`, porque con él
un despacho a mano con `variante=release` y `servidor=https://pruebas.municipalidadgraneros.cl` producía un APK
firmado mandando credenciales y GPS al servidor de pruebas).

Ese host sale de lo que ya figuraba en el repositorio —el valor por defecto de `apk.yml` y `docs/DESPLIEGUE.md`—,
no de una elección nueva. **Confírmalo antes de la primera release firmada.** Si es otro, se cambia en esos tres
sitios a la vez (`servidor-terreno.test.js` comprueba que la constante y el workflow no se separen); **no** se
vuelve a abrir el comodín.

### b) Primer run del workflow del emulador y ajuste de `timeout-minutes` — quien mantenga el CI

El job `e2e-android` (`.github/workflows/ci.yml`) **nunca corrió**. Hay que subir la rama (lo haces tú: desde
el entorno de desarrollo no se hace push) y correrlo dos veces: la primera crea el emulador y su instantánea
(frío), la segunda la reutiliza.

```bash
REPO=muni-graneros/seguridad-graneros
git push -u origin fase3-t1-revocar
gh workflow run ci.yml --repo "$REPO" --ref fase3-t1-revocar        # o abrir el PR hacia develop
gh run list --workflow=ci.yml --repo "$REPO" --branch fase3-t1-revocar --limit 3
gh run watch <ID> --repo "$REPO"
gh run view <ID> --repo "$REPO" --json jobs \
  --jq '.jobs[] | select(.name|test("emulador")) | {name, conclusion, startedAt, completedAt}'
gh run download <ID> --repo "$REPO" -n e2e-android-informe -D /tmp/e2e-android   # informe + logcat
```

Ajusta `timeout-minutes: 45` (en el job `e2e-android`) a unas 2 veces la duración medida **en frío**, y commitéalo
diciendo el porqué. Si falla, mira primero `test-results/logcat.txt` del artefacto. Corre también la variante de
prueba del APK: `gh workflow run apk.yml --repo "$REPO" --ref fase3-t1-revocar -f variante=prueba`.

### c) Verificar el APK firmado con `aapt2 dump badging` — César

El workflow ya lo comprueba, pero verifícalo a mano antes de repartirlo. Se etiqueta desde la rama (la etiqueta
debe ser exactamente `vMAYOR.MENOR.PARCHE`, sin sufijos; `v1.0.0` da `versionCode` 10000):

```bash
REPO=muni-graneros/seguridad-graneros
git tag -a v1.0.0 -m "Primera release firmada de la app de terreno" && git push origin v1.0.0
gh run watch --repo "$REPO" $(gh run list --workflow=apk.yml --repo "$REPO" --limit 1 --json databaseId --jq '.[0].databaseId')
gh release download v1.0.0 --repo "$REPO" -p '*.apk' -p '*.sha256' -D /tmp/apk-v1.0.0
cd /tmp/apk-v1.0.0 && sha256sum -c terreno-graneros-1.0.0.apk.sha256

BT=~/Android/Sdk/build-tools/36.0.0        # o el build-tools que tengas
"$BT/aapt2" dump badging terreno-graneros-1.0.0.apk | grep -E "^package:|application-debuggable"
#   esperado: package: name='cl.graneros.seguridad.terreno' versionCode='10000' versionName='1.0.0'
#   y NINGUNA línea application-debuggable
"$BT/apksigner" verify --print-certs terreno-graneros-1.0.0.apk      # el SHA-256 debe ser el de tu keystore, no "Android Debug"
"$BT/aapt2" dump xmltree --file AndroidManifest.xml terreno-graneros-1.0.0.apk | grep -i allowBackup   # false (Ley 21.719)
```

### d) Revocar los tokens (`terreno:revocar-tokens`) — César con la Dirección de Seguridad Pública

**Antes hay que desplegar el comando**, y no puede esperar al merge de toda la rama (la puerta de despliegue exige
la revocación *antes* de retirar `/terreno`). El commit `fa0aa55` es autónomo (comando, su test y un comentario):

```bash
git switch -c fase3-solo-revocacion origin/develop
git cherry-pick fa0aa55
# PR hacia develop -> main; el merge a main dispara el despliegue (lo pides tú)
```

Orden respecto del APK firmado: **primero** el firmado instalado en todos los teléfonos (lista por teléfono, el
de depuración desinstalado; desinstalar borra token y cola del teléfono) **y después** la revocación: si se
revoca antes, las patrullas que aún llevan el de depuración quedan sin app en la calle. La revocación también
cierra los tokens de los que ya instalaron el firmado (la app manda siempre el nombre `app-terreno`): vuelven
solos al ingreso. Avisa antes a las patrullas.

```bash
ssh graneros                                   # sólo con VPN
cd /srv/app-seguridad/repo
COMPOSE="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"
$COMPOSE exec -T --user www-data app php artisan terreno:revocar-tokens --help
# con turnos abiertos el comando se niega sin --forzar; sin terminal no pregunta.
# --motivo es OBLIGATORIO con --forzar: sin él el comando falla y no borra nada.
$COMPOSE exec -T --user www-data app php artisan terreno:revocar-tokens \
    --forzar --motivo="paso al APK firmado" --por="despliegue"
# más acotado: --patrullero=<correo> (no existe --todos). --dispositivo=<nombre> NO sirve
# para un teléfono concreto: la app manda siempre «app-terreno» (ver DESPLIEGUE.md).
```

Comprueba que un token viejo responde **401**. El token **no va en la línea de comandos**: ahí queda en el
historial del shell del VPS (`~/.bash_history`, en claro y sin caducar) y, mientras corre, en la salida de `ps`
de cualquier usuario de la máquina. Se lee por entrada estándar y viaja a `curl` en un archivo (`-H @archivo`,
curl ≥ 7.55), que es lo que lo mantiene fuera de `argv`:

```bash
umask 077                                  # el archivo nace 600
read -rs TOKEN_VIEJO                       # se pega y no se ve; una lectura no entra al historial
printf 'Authorization: Bearer %s\n' "$TOKEN_VIEJO" > ~/.cabecera-terreno
unset TOKEN_VIEJO
curl -sS -o /dev/null -w "%{http_code}\n" -H @"$HOME/.cabecera-terreno" \
     https://<dominio>/api/patrullero/turno          # esperado: 401
shred -u ~/.cabecera-terreno 2>/dev/null || rm -f ~/.cabecera-terreno
```

Comprueba también que en la base no quedan tokens de terreno anteriores a la ventana.

### e) ~~Desplegar la lápida~~ — **RESUELTO**; falta anotar la fecha y borrar `sw.js` — César (ops)

> **2026-11-30 (verificado):** en producción `/sw.js` responde 200 `text/javascript` con
> `registration.unregister`, y `/terreno` responde 404. La fecha de despliegue de la lápida no está anotada
> (**sin verificar**), así que el borrado de `public/sw.js` a los 30 días sigue abierto.

`b5fb9cf` cambia sólo el contenido de `public/sw.js` (más sus tests); se despliega **antes** que el resto:

```bash
git switch -c fase3-solo-lapida origin/develop
git cherry-pick b5fb9cf
# PR -> merge -> despliegue (lo pides tú). Después de desplegar, con el dominio real:
curl -sS -o /dev/null -w "%{http_code} %{content_type}\n" https://seguridad.municipalidadgraneros.cl/sw.js   # 200 text/javascript
curl -sS https://seguridad.municipalidadgraneros.cl/sw.js | grep -c "registration.unregister"                 # 1
date +%F    # anota AQUÍ la fecha de despliegue de la lápida: ______   -> borrar sw.js el ______ (+30 días)
```

El día 30 (o antes si el log del proxy muestra cero GETs de navegadores a `/sw.js` en ese lapso): borrar
`public/sw.js`, quitar su excepción en `CandadosDelEcosistemaTest` y el caso «la lápida … sigue publicada» de
`RetiroDeLaPwaDeTerrenoTest`, y decirlo en el mensaje del commit (`docs/DESPLIEGUE.md`, «Retiro de la PWA»).

### f) E2E del emulador que quedaron `test.fixme` — quien mantenga el CI

Sólo el caso «resolver con foto sin señal» (`e2e/android/terreno-apk.spec.ts`, guardado por `E2E_FOTO`). Hay que
confirmar, en un emulador y **3 veces seguidas**, que los identificadores de la cámara AOSP son los de
`tomarLaFotoDelEmulador`, y recién entonces poner `E2E_FOTO: 1` en el job:

```bash
# con un emulador arrancado (API 34, google_apis, -camera-back virtualscene) y el APK de depuración compilado:
npm run app:sync && (cd android && ./gradlew assembleDebug)
E2E_FOTO=1 bash tools/e2e-android/correr.sh    # repetir 3 veces
```

### g) Probar en un teléfono real — César con una patrulla

Nada de esto se probó en un teléfono (sólo Chromium y pruebas automáticas). Instala el APK firmado y prueba:
(1) **pánico**: primer toque «¿SEGURO?» con vibración, segundo toque dentro de 4 s dispara, y llega a la central
también con la pantalla bloqueada y sin señal (queda en cola y sale al volver); (2) **GPS de fondo** con la
pantalla apagada durante un recorrido real: el punto de la patrulla avanza en el mapa de la central y se detiene
al cerrar turno o salir; (3) **cámara**: foto de procedimiento y del odómetro, sin señal y luego con ella;
(4) sin `Uncaught`/`TypeError` en el registro:

```bash
adb devices
adb install -r terreno-graneros-1.0.0.apk
adb logcat -c && adb logcat | grep -Ei "Uncaught|TypeError|chromium.*Console"
adb exec-out screencap -p > terreno-apk-turno.png
```

### h) ~~Voseo que queda en el resto del sistema~~ — **RESUELTO** (`d91e1c7`, `d0aec78`)

Panel, vistas, consola y servicios pasaron al tuteo (el formulario de incidentes lo cerró `86d37b9`). Lo cobra
`tests/Feature/SinVoseoEnLaApiDeTerrenoTest.php`, que además de la lista de lo que ve el patrullero recorre
`app/`, `resources/views` y `lang` enteros: un texto nuevo en voseo pone la suite en rojo.

### i) Deuda técnica de la Fase 3 (sin dueño todavía)

- ~~**`can('terreno')` con habilidades `*` de Sanctum**~~: **RESUELTO**. `RevocarTokensDeTerreno` ya no usa
  `$token->can('terreno')` sino la comprobación estricta de `tieneLaHabilidadTerreno()` (un comodín `['*']` de otro
  sistema NO cae), y lo cobra `tests/Feature/RevocarTokensDeTerrenoTest.php`.
- **Dos vigilantes de GPS simultáneos** posibles: comprobar en teléfono real.
- ~~**Chip de conexión y aviso pueden contradecirse** en pantalla~~: **RESUELTO** (`2bafa86`). Los dos salen
  de `senalEnPantalla()` con la misma conexión; el aviso de red se pinta en la forma que coincide con el chip
  (`AVISOS_DE_RED`). Lo cobra `resources/app-terreno/ui/senal-y-aviso.test.tsx`.
- ~~Cabos que dejó abiertos el arreglo del chip (`2bafa86`)~~: **RESUELTOS**. La sincronización con envíos anota
  `ultimaPeticion: 'ok'` y el chip pasa a «En línea» (`0c2b27e`); `salir()` sin red conserva «Sin señal» (ya la
  conservaba; faltaba el caso, `39029d7`); y `resources/app-terreno/avisos-de-red-candado.test.ts` falla si un aviso
  de red de `mensajes-de-error.js` no está en `AVISOS_DE_RED`.
- **La infracción sin destinatario** la permite el modelo: el servidor no la exige.
- ~~**Rechazo del APK viejo por versión en el servidor**~~ — **RESUELTO** en `e5274009` (2026-10-01): `ExigirVersionMinimaDeTerreno` responde 426 a un APK cuyo `X-Terreno-Version` es menor que `TERRENO_VERSION_MINIMA`. El valor de esa variable en producción queda **sin verificar** (en 0 no rechaza a nadie). Texto original: (cambio de API, decisión de César): sin él, revocar no impide
  que un APK de depuración vuelva a ingresar con la contraseña y obtenga otro token.
- ~~**Acción de revocación en Filament**~~: **RESUELTO** (`1d5f7fb`, ronda de revisión `568f97c`). El supervisor
  revoca el acceso de terreno desde el panel, con motivo y traza, y puede quitar el rol `patrullero`, que es lo que
  corta el token vivo. El comentario de `resources/app-terreno/api.js:158` («la central lo revoca desde el panel»)
  ya es cierto.
- ~~**Vida del token (30 días)** sin candado~~: **RESUELTO** (`3087db5`). Sale de `config('sanctum.expiration')`
  (`SANCTUM_EXPIRACION_MINUTOS`, 30 días por defecto) y `tests/Feature/VidaDelTokenDeTerrenoTest.php` la cobra: el
  token emitido por `/api/terreno/token` entra el día 29, da 401 en la API de patrullero el 31, y la variable vacía
  o en 0 ya no deja el token sin caducidad. Si 30 días es el número correcto sigue siendo revisarlo con datos.
- **Push con la app cerrada** (Firebase): decisión de la Muni.
- ~~`alpinejs` sigue en `package.json` sin ningún import~~: **RESUELTO** (`6a4d41d`). `npm uninstall alpinejs`
  (`window.Alpine` viene de Livewire) y lo cobra `tests/js/sin-alpine-aparte.test.js`.
- ~~`public/build/assets/Denuncia.test-*.js` (454 kB)~~: **RESUELTO**. El glob excluye `*.test.tsx` en las tres
  superficies desde `87d3975`, y `tests/js/paginas-sin-tests.test.js` (`1947883`) lo cobra en toda `app.tsx` con
  glob y en el manifest del build.
- ~~`aria-modal` del diálogo de infracción: un lector de pantalla que lo respete sólo explora el diálogo.~~
  **RESUELTO** (`ae5fe61`): sin `aria-modal`; el fondo queda `inert` salvo el pánico y los avisos, y lo cobra
  `SeccionDeInfraccion.test.tsx`. ~~`Ayuda.tsx` sigue con `aria-modal="true"` y el mismo problema.~~
  **RESUELTO** (`ffc66a6`): la lógica pasó a `ui/dialogo.ts` (`useFondoInerte`), la usan los dos diálogos y
  lo cobra `Ayuda.test.tsx`.
- ~~El candado de `salir()` sólo cobra un campo nuevo si `estadoDeUnTurnoUsado()` lo ensucia~~: **RESUELTO**
  (`1838e34`). El turno usado y los sobrevivientes viven en `resources/app-terreno/turno-usado.fixture.ts`, y
  `turno-salir-candado.test.ts` falla, nombrando el campo, si una clave de `estadoInicial` no está en el turno usado
  o está con su valor inicial. Faltaban `ocupado` y `confirmandoPanico` (se cobran ahora) y `permisoDeFondo`,
  `permisoDeAvisos` y `errorDelGps`, que son del teléfono y quedan como sobrevivientes declarados.

### j) Decisiones que quedan para César (revisiones Fable, 2026-09-21)

Ninguna de éstas es un defecto que se arregle solo: cada una es una decisión. Se dejan escritas acá para que no
se pierdan entre los hallazgos ya corregidos.

1. ~~**Confirmar una denuncia se hace con el botón «Desasignar»**~~ — **RESUELTO** en `8bfc957`: la tabla tiene
   su propia acción «Confirmar el aviso» (`IncidentesTable.php`, `Action::make('confirmar')`). Se deja el texto
   original abajo como registro de lo que se decidió. (H9 funcional, viene de la Fase 2). Una denuncia
   ciudadana nace `sin_confirmar` y la ÚNICA transición que la confirma es `SinConfirmar → Pendiente`
   (`EstadoIncidente.php`), que en la tabla se ofrece como «Desasignar» —con un modal que habla de «devolver el
   incidente a la cola» y de «la patrulla queda disponible», una patrulla que nunca existió
   (`IncidentesTable.php:244`)—. Recién después aparece «Asignar». El Tablero anuncia «N avisos esperan
   confirmación» pero al tocar la tarjeta lleva a Editar, sin botón de confirmar. **Un operador nuevo no
   descubre que «Desasignar» es «Confirmar».** Lo que hay que decidir: si se agrega una acción «Confirmar el
   aviso» propia (mismo efecto, otro nombre y otro texto) y si el Tablero lleva a ella. **No se implementó en
   esta ronda a propósito**: cambia el vocabulario del panel y la Fase 2 ya está desplegada.
2. **Avance optimista de la tarjeta sin señal** (H3 funcional) — **RESUELTO** en `902843c`: encolada la acción,
   la tarjeta pasa al estado siguiente y se marca «Pendiente de enviar», y un toque repetido de la misma ruta y
   el mismo cuerpo ya no encola un duplicado. Queda por medir en un teléfono real y con las specs de
   accesibilidad (contraste y foco de la marca «Pendiente de enviar»).
3. ~~**El servidor no rechaza un APK viejo**~~ — **RESUELTO** en `e5274009` (ver §i; el valor de `TERRENO_VERSION_MINIMA` en producción, sin verificar). Texto original: (ya anotado arriba en §i): mientras no exista, revocar no impide que
   un APK de depuración vuelva a ingresar con la contraseña. Decisión de César porque implica versionar la API.
4. ~~**`file_paths.xml` declaraba `external-path path="."`**~~ — **RESUELTO** en `ac4ec18`: exponía la raíz del
   almacenamiento externo compartido. El texto original decía que la app no usaba el `FileProvider`, y sí lo usa
   (`@capacitor/camera`, `CameraUtils.createImageFile()` con `getExternalFilesDir(DIRECTORY_PICTURES)`); ahora
   `file_paths.xml` declara `<external-files-path path="Pictures" />`, acotado a esa carpeta. Candado:
   `FileProviderAcotadoTest`. Falta una foto en un teléfono real como prueba de humo (ver la sección de la
   nivelación del 27-28/09, al final).
5. **Sin pinning TLS** en la app. Hoy lo mitiga la ausencia de `network_security_config` —Android no confía en
   las CA que instale el usuario—, así que es una decisión de endurecimiento, no un agujero abierto.
6. ~~**Las fotos no se limpian de EXIF**~~ — **RESUELTO** en `f71fa01` (F4-32): toda foto se re-codifica con GD
   antes de escribir a disco (ver «Cadena de custodia de fotos de terreno» en CLAUDE.md). Texto original: El servidor guarda el binario tal como llega (`FotoDeTerreno`), y el
   plugin de cámara puede incluir GPS y modelo del teléfono en los metadatos. Hoy sólo las ven usuarios
   autorizados y la foto ya lleva sus coordenadas aparte, pero si alguna vez se descargan o se adjuntan a un
   oficio, el EXIF viaja con ellas (Ley 21.719, minimización). Decidir si se limpia al escribir.
7. **`REVERB_HOST` en producción**: la respuesta de `POST /api/terreno/token` le dice a la app dónde está el
   WebSocket, y en este equipo devolvía `reverb` (el nombre del servicio de Docker). Con ese valor el teléfono
   nunca abre el canal y la patrulla deja de recibir asignaciones **sin que nada falle a la vista**. Desde este
   commit hay un candado (`tests/Feature/HostDeReverbParaLaAppTest.php`) que rechaza un host que no sea un
   dominio, una IP o `localhost`, pero el valor real de producción hay que confirmarlo en el `.env` del VPS
   (`docs/DESPLIEGUE.md`).

### Puerta de despliegue (no se mergea a `main` hasta que TODO esté marcado, con evidencia)

- [ ] La lápida lleva >= 30 días en producción (o cero GETs a `/sw.js` en el log del proxy en ese lapso).
- [ ] **`es_mixto` desplegado en producción ANTES de repartir el APK** (sección 0): `GET /api/patrullero/turno`
      trae la clave `es_mixto` en `patrulla`. Sin esto, «Cursar infracción» queda apagado en toda la flota.
- [ ] El environment `apk-firmado` **existe en GitHub** con revisores obligatorios (sección a.1), y el host de
      producción está confirmado (a.2). *(2026-11-30: existe y sólo firma desde etiquetas `v*`, y el host está
      confirmado; **faltan los revisores obligatorios**, por eso sigue sin marcar.)*
- [x] Cuatro secretos cargados y una release etiquetada **desde la rama** con el workflow verde (firma, `versionCode`, no depurable).
      *(Release `v1.3.11` publicada el 2026-11-29, verificado 2026-11-30 en GitHub; el run del workflow no se
      revisó paso por paso.)*
- [ ] El APK firmado instalado en **todos** los teléfonos de patrulla (lista por teléfono, el de depuración desinstalado).
- [ ] Ventana de revocación comunicada y ejecutada; una petición con token viejo responde 401.
- [ ] `e2e-android` verde en el PR.
- [x] *(Verificado 2026-11-30: `/terreno` responde 404 en producción.)* Recién entonces: merge (lo pide César) y, tras el despliegue, `curl -sS -o /dev/null -w "%{http_code}\n" https://<dominio>/terreno` da 404.

## Grabación de audio de terreno (2026-09-21): implementada y APAGADA

> **Estado al 2026-11-30:** en producción el interruptor `grabacion-de-terreno` figura **encendido** (tabla
> `features`, verificado 2026-11-30), y este documento no registra cerradas las puertas de abajo. **Decide
> César:** confirmar que están cumplidas o apagarlo (ver «Interruptores en producción (30-nov)», arriba).

Todo el código está en la rama (`docs/superpowers/plans/2026-09-21-grabacion-y-transcripcion-terreno.md`).
Lo que falta NO es código: son las puertas de `docs/DESPLIEGUE.md`, «Grabación de audio de terreno».
Sin la respuesta de Asesoría Jurídica sobre la Ley 21.802, el acto administrativo, la EIPD y el WER
medido en teléfono real, el interruptor sigue apagado. Fuera de la v1, con motivo escrito en el plan:
localizar audios desde el módulo ARCOP, el audio en vivo del pánico y la búsqueda por texto.

### Deuda: audio de procedimiento sin incidente

El audio de un procedimiento sin incidente (ronda proactiva) no es alcanzable desde ninguna pantalla del
panel: hasta que exista cronología en el recurso de procedimientos, no se puede escuchar, entregar ni
retener, y la purga de 180 días lo borra sin dejar registro.

## Visión por foto y eventos de cámaras (Fase 4.9, 2026-09-22): implementada y APAGADA

Las tres piezas están en la rama `fase4-completar` detrás de `patente-por-foto`, `difuminado-de-caras`
y `eventos-de-camaras`, los tres apagados (spec
`docs/superpowers/specs/2026-09-22-vision-y-eventos-de-camaras-design.md`, plan
`docs/superpowers/plans/2026-09-22-vision-y-eventos-de-camaras.md`). Lo que falta no es código: son las
decisiones de abajo y las puertas de `docs/DESPLIEGUE.md`, «Encender la Fase 4.9».

### Decisiones abiertas (D-1 a D-9 del spec, con dueño)

| id | Decisión | Desbloquea | Quién | Estado |
|---|---|---|---|---|
| **D-1** ↑ | **Modelo exacto del NVR** y si tiene IVS / SMD / ANPR licenciados y en cuántos canales. Sin IVS sólo da `VideoMotion`, que no sirve como aviso. Con el modelo se fija la lista `codigos` de cada cámara y se verifica el índice de canal de `snapshot.cgi` contra el del stream (Dahua los numera distinto en dos lugares) | C | TI municipal / proveedor | abierta |
| **D-2** ↑ | **Convenio de televigilancia vigente**: quién opera las cámaras, qué dice de acceso a eventos y capturas, y si el CAD puede recibirlas | C | Dirección de Seguridad + Jurídica | abierta |
| **D-3** | ¿La copia difuminada puede ser la única que se entregue a un tercero? ¿Se conserva el original y con qué acceso? Hoy: original con `ver_foto_original` (supervisor y jefatura) + motivo registrado; el operador ve la copia | B (encendido) | Asesoría Jurídica | abierta |
| **D-4** | Plazo de retención de las capturas del NVR: descartado 7 días, confirmado 180 (`despacho.capturas_dias`, valores DEFAULT) | C | Asesoría Jurídica | abierta |
| **D-5** | Formatos de patente aceptados: hoy autos y remolques (`BBBB00`/`BB0000`, `App\Support\Patente`); motos no | A | Dirección de Seguridad | abierta |
| **D-6** ↑ | **Margen real de CPU** en hora punta: en el VPS, `for u in $(ls /run/user); do sudo -u "#$u" DOCKER_HOST=unix:///run/user/$u/docker.sock docker stats --no-stream; done` y `uptime` un viernes a las 21:00 (el `docker` de root no ve las islas rootless). Resultado: `<PENDIENTE>` vCPU libres | qué se enciende | César | abierta |
| **D-7** | `vision` **nativa** (VPS municipal) o **remota** (VPS dedicado). Con D-6 < 4 vCPU libres, remota. Las dos están listas (`docker-compose.yml` / `deploy/vision-remoto/`) | despliegue | César | abierta |
| **D-8** | Cruce de patentes con **encargos por robo**: sólo con convenio con Carabineros. No se construye sin él | fuera de la v1 | Dirección / Alcaldía | abierta |
| **D-9** | Consentimiento para la **prueba de exactitud del OCR** sobre 30 fotos reales de procedimientos. Sin ella, T1 del plan no se corrió y la exactitud sigue `<PENDIENTE>`: las fotos reales las aporta César | A (spike) | Dirección de Seguridad | abierta |

### Deuda técnica que deja la revisión (sin dueño todavía)

- **Exactitud del OCR sin medir** (T1). El microservicio tiene `pytest` verde sobre fixtures
  sintéticos; la cifra sobre fotos reales de patrulla (patente leída correcta / total, y cuántas
  quedan bajo 0,8) va en la tabla de `docs/DESPLIEGUE.md` cuando existan las fotos (D-9).
- **Recursos sin medir en el VPS**: `docker stats` con 10 fotos en cola no debe superar `cpus: 2` ni
  1 GB en `vision` (spec §10). Medido: `<PENDIENTE>`. Hasta entonces la regla de encendido usa los
  números del spec §6 (350 MB reposo / 1 GB techo), que son de la ficha de los modelos, no del VPS.
- ~~**La acción «Ver original» no tiene test de Pest que la ejecute**~~ — **RESUELTO en `1ce8398`**:
  `VerOriginalDeLaFotoTest` ejecuta la `hintAction` anidada (`infolist.fotos.0.caras`) desde
  Livewire con permiso y motivo (redirige y deja bitácora), sin motivo (la frena la validación) y sin
  permiso (la acción no existe). La prueba en navegador con `revisor-a11y` sigue en la línea de capturas.
- ~~**«Ver original» ponía el motivo en la URL**~~ — **RESUELTO en `1bd646f`**: el oficio o sumario iba en la
  query string de `fotos.original` y quedaba en los logs de acceso (Ley 21.719). La acción lo registra y deja un
  pase de un solo uso en la sesión (60 s, usuario y foto); la ruta sin pase da 403. Contraprueba de `->required()`
  (pendiente de `1ce8398`) hecha: sin él cae «sin motivo, la validación del modal la frena».
- **Capturas E2E y a11y de la 4.9: panel HECHO en `d04b182`, app de terreno pendiente** (plan T13,
  «Verificación»). `e2e/tests/panel-vision-4-9.spec.ts` cubre la tabla de incidentes («Por confirmar»)
  con la miniatura y la ficha del procedimiento con la patente leída y «Ver original», escritorio y
  móvil, claro y oscuro, axe (sin `color-contrast`) + contraste por píxel y teclado; capturas en
  `.superpowers/sdd/capturas-4-9/`. Lo propio de la 4.9 pasa (miniatura servida por `fotos.ver` a
  64×36, textos de la sugerencia, modal que atrapa el foco, cierra con Esc y devuelve el foco). ~~El
  spec quedaba en ROJO por tres defectos del panel, ajenos a la 4.9~~ — **RESUELTOS**, el spec pasa 10
  de 10 (1 → `603577c`, 2 → `a58040a` con override temporal, ver §6; 3 → `37b59cf`, con
  `tests/Feature/CeldasEnlazadasConTextoTest.php`, que además encontró la celda «Captura» vacía):
  (1) `.fi-in-placeholder` de los infolists («Sigue abierto», «Sin dirección» en
  `ProcedimientoInfolist.php:61,63`) a 2,62:1 en claro y 3,47:1 en oscuro: `resources/css/filament/admin/theme.css:180-188`
  sube sólo `.fi-ta-placeholder`; (2) en móvil y modo claro, el «Administración» de la cabecera del menú
  lateral queda casi negro sobre el degradado petróleo (1,35:1): `public/vendor/muni-ui/filament.css:208-214`
  oscurece `.fi-sidebar-header` sin aclarar el texto de `.fi-logo` (viene de laravel-muni-ui);
  (3) axe `link-name` (serio): la columna «En el teléfono» devuelve `null` sin turno
  (`IncidentesTable.php:168-176`) y la fila enlazada deja un `<a>` vacío. ~~Falta la app de terreno con
  la sugerencia~~: **HECHO** en `e2e/tests/terreno-a11y-fase4.spec.ts` (bundle servido sin Laravel, claro y
  oscuro, 390 y 360 px): sugerencia de patente de la 4.9, turno con incidente y «Según tu posición de hace N min»,
  cierre con desenlace, diálogo de infracción y Ayuda con el fondo inerte (`ae5fe61`, `ffc66a6`); axe sin
  `color-contrast`, contraste por píxel, anillo de foco, 44 px, teclado y pánico alcanzable. Capturas en
  `.superpowers/sdd/capturas-terreno-fase4/`. ~~138 de 140 pasan; **defecto abierto** en `test.fail`: a 390×844,
  con Tab, «Cerrar» de la Ayuda queda entero bajo la barra del pánico (WCAG 2.4.11, AA;
  `resources/app-terreno/ui/terreno.css:1078-1095`, al velo le falta `scroll-padding-bottom` con `--alto-accion`).~~
  **RESUELTO** (`49aa853`): `.confirmacion` lleva `scroll-padding-bottom: calc(1rem + var(--alto-accion, 0px))`
  (cubre Ayuda e infracción, el mismo velo) y se quitó el `test.fail`; pasan los 140.
- **`e2e/tests/panel-a11y-fase4.spec.ts` (`e63017f`): tres defectos del panel, RESUELTOS.**
  (1) ~~El campo con error no quedaba con `aria-invalid` ni `aria-describedby` hacia el mensaje (WCAG 1.3.1 /
  4.1.2)~~: **RESUELTO** (`f32d969`) para TextInput, Textarea y Select nativo en todo el panel:
  `App\Support\ErrorEnlazadoAlCampo` (`configureUsing()` + `extraInputAttributes(merge: true)`) y la vista
  publicada `resources/views/vendor/filament-forms/components/field-wrapper.blade.php`, que le pone id al
  mensaje. Filament 5.7 no tiene opción para esto; la vista es copia de la de vendor más tres líneas y
  `tests/Unit/EnvoltorioDeCampoAlDiaTest.php` falla si Filament cambia la suya (al subir Filament: volver a
  copiarla y reponer las líneas). **Queda abierto, es del framework**: el Select *buscable* («Tipo») es un
  widget JS que ignora `extraInputAttributes`, y los demás tipos (DateTimePicker, Checkbox, Radio, FileUpload,
  TagsInput…) tampoco se marcan; lo limpio es que Filament ponga `aria-invalid`/`aria-describedby` en su
  envoltorio (como ya hace `FusedGroup`) — vale un issue/PR upstream. Un campo que llame
  `extraInputAttributes([...])` sin `merge: true` pisa los atributos. Sin `test.fail` en el spec.
  (2) ~~La «Cronología de audio» aparecía en el escritorio de jefatura~~: **RESUELTO** (`f990af8`): escritorio
  propio `App\Filament\Pages\Dashboard` que filtra `SOLO_EN_SU_PAGINA`; el widget sigue descubierto para
  que Shield conserve su permiso.
  (3) ~~El Select «Tipo» cortaba su texto a 1280 px~~: **RESUELTO** (`623b93c`). No era del tema: las
  secciones van de a dos desde `lg` y repartían 3 columnas fijas (~113 px por campo); ahora son grid
  containers con `['default' => 1, '@2xl' => 3]`. No se tocó `theme.css`.
- **`PatenteSugerida` no se encola**: sin señal, el campo conserva lo escrito y pide reintentar. Si en
  operación las patentes se confirman a menudo sin cobertura, encolar el hecho sellado (patrón
  `capturado_en`) es un cambio de APK, no de servidor.
- ~~**Fixtures de la app de terreno sin `patentes`**~~: **RESUELTO** (`e028396`). `ContratoDeTiposDeTerrenoTest`
  exige la clave (siempre presente, claves de `PatenteSugerida`, obligatoria en `tipos.ts`) y
  `estado-de-prueba.ts` trae `PROCEDIMIENTO_DE_PRUEBA` tipado con `patentes`. El `?? []` de
  `SeccionDeProcedimiento` se deja a propósito: el contrato prueba el servidor actual, no un APK nuevo
  contra un servidor anterior.
- **Bridge**: `test_nvr_simulado.py` cubre el stream falso; la verificación contra el NVR real (índice
  de canal, códigos licenciados) es de terreno y espera D-1.

## Métricas de alertas sin «Enterado» (2026-09-26)

Hecha la parte 2 del spec `docs/superpowers/specs/2026-09-26-sala-contingencia-y-alertas-design.md`
(endpoint `consola.sala.enterado`, `PlazoDeLaSala` con fixture compartido, widget `AlertasDeLaSala`).
Queda para César:

- **Decisiones del §10 adoptadas con la recomendación del spec, a confirmar**: D-1 el «Enterado»
  sigue siendo por pestaña (sólo se registra); D-4 se guarda el operador como `causer`; D-5 «vencidos»
  cuenta sólo lo que `avisos:escalar` escala (no «pendiente sin atender»); D-6 el widget es sólo de
  jefatura; D-7 mínimo de 5 casos por cifra; D-8 ventana de 30 días.
- ~~**La parte 1 (modo contingencia si Reverb cae) no está hecha**~~ — **RESUELTO**: hecha en la rama `claude/sala-contingencia` (ver «Modo contingencia de la sala», más abajo; el código está en `resources/js/consola/sala/`, con `contingencia.test.ts`). Texto original: sondeo, backoff, frescura, presencia
  honesta y runbook «Si Reverb cae» siguen pendientes.
- Un «Enterado» de un vencido cuyo incidente ya no tiene plazo al marcarlo (lo atendieron entre
  medio) queda con `segundos` nulo: cuenta como «Enterado» y no entra en la mediana ni el promedio.
- *(2026-11-30: `activitylog:clean --force` está agendado desde `24b09cc2`, ver §4; que borre en producción, sin verificar.)* Las filas `sala-alertas` se purgarían con `activitylog:clean` a los 365 días, pero ese comando no
  borra nada en producción sin `--force` (ver §4): hoy se conservan sin plazo, igual que el resto de
  la bitácora.
- Si el widget se pone lento con el volumen de `activity_log`, la migración mínima es un índice
  `(log_name, event, created_at)` con su SQL de revisión (spec §4.1); no se propuso de entrada.

## Consola de operaciones, entrega 1 (2026-09-22)

La sala (`/consola/sala`) está en la rama `fase4-completar` detrás de `consola-react`, apagado (spec
`docs/superpowers/specs/2026-09-22-consola-tiempo-real-design.md`, plan
`docs/superpowers/plans/2026-09-22-consola-tiempo-real-entrega-1.md`). Encenderla es el runbook de
`docs/DESPLIEGUE.md`, «Encender la sala de operaciones».

- Entregas 2 a 5 (pánico con superposición y sonido, panel de caso, virtualización, relevo, libro de
  guardia, alta rápida, mensajería, modo pared, retiro de Filament): spec §3.
- Decisiones: E-O1 (umbrales SLA: la sala muestra los de `config/avisos.php` tal cual, sin confirmar
  por la Dirección), E-O8 (mapa de atajos: el de `sala/atajos.ts` es una propuesta hasta que los
  operadores lo acuerden), E-J6 (presencia; escrita como **decisión 9** de
  `docs/privacidad/decisiones-del-municipio.md`), E-T2 (teselas propias: el mapa de la sala usa OSM
  público, como `mapa.js`).
- Sin marca de confirmación en el modelo: el plazo de «pendiente» se mide desde la creación.
- Los payloads de Reverb no tienen test de contrato PHP↔TS (`sala/tipos.ts` es a mano); los tipos de
  dominio sí (`TiposGeneradosAlDiaTest`).
- Capturas (escritorio y móvil, claro y oscuro), contraste, LCP e INP de la sala: medido
  2026-09-23 con `e2e/tests/presupuesto-sala.spec.ts` (carga directa, Chromium, sin CPU
  frenada). LCP 312 ms, CLS 0,0006, INP 24 ms (clic real de «Confirmar», Event Timing API):
  los tres muy por debajo del presupuesto (2.500 ms / 0,1 / 200 ms). Contraste cubierto por
  axe en `consola-accesibilidad.spec.ts` (claro y oscuro, sin violaciones serias ni
  críticas). Capturas en `.superpowers/sdd/capturas-sala/` (git-ignorado, no se commitean).
- El retiro de Despacho/Mapa/Resumen de Filament (Fase 4.8) no arranca antes de un mes desde la fecha
  de encendido anotada en el runbook.

### Modo contingencia de la sala (2026-09-26, rama `claude/sala-contingencia`)

Hecha la parte 1 del spec `docs/superpowers/specs/2026-09-26-sala-contingencia-y-alertas-design.md`
(sondeo, backoff, `Retry-After`, 401/419, generación contra carreras, barra y presencia honesta),
con D-2 = 10 s y D-3 = sin cola offline tomadas de la recomendación, **sin confirmar por César**.
Falta:

- §3.4, segundo punto: agrupar en un resumen los `vencido` que traiga la primera consulta tras un
  corte largo (marca `trasCorte` en `evaluarAlertas`). Con el sondeo a 10 s el caso casi sólo se da
  tras un backoff largo o con la pestaña oculta; hoy genera una alerta por vencido.
- §3.5, último punto: test con el doble de Echo de que `here()` repuebla la presencia al volver.
- E2E de la sala con Reverb detenido (axe incluido) y medir los criterios de §3.7 en un navegador
  real (pánico ≤ 15/25 s; ≤ 60 consultas en 10 min; pestaña oculta ≤ 75 s).
- ~~Runbook en `docs/DESPLIEGUE.md`, «Si Reverb cae: qué ve la sala»~~: **HECHO**.
- ~~La parte 2 del spec (métricas de alertas sin «Enterado», endpoint y widget) entera.~~ **RESUELTO**: ver «Métricas de alertas sin «Enterado»», más arriba (ruta `consola.sala.enterado` en `routes/consola.php`).

## Cadena de custodia de la foto (Fase 4.5, ronda 2, T1, 2026-09-23)

- El spec de esta ronda (`docs/superpowers/specs/2026-09-22-fase4-5-terreno-ronda-2-design.md`, §3)
  anticipaba que `/resolver` (el cierre del incidente) también recibiera un `capturado_en` para su
  foto, igual que ya lo recibe la foto del procedimiento (`POST
  /api/patrullero/procedimientos/{id}/fotos`). Esta tarea no agregó esa columna ni el campo al
  contrato: falta una migración sobre `incidentes` (o donde se decida guardarlo) y el cambio en
  `PatrulleroController::resolver()`. Documentado también en
  `docs/privacidad/decisiones-del-municipio.md` §10.
- El spec (§4) marca como OPCIONAL que el teléfono mande, junto a la foto, el sha256 que calculó ÉL
  del binario original (antes de que el servidor lo re-codifique con GD), como huella de transporte
  para detectar si algo lo alteró en el camino. No se implementó en esta ronda: el `sha256` que hoy
  guarda el sistema es únicamente el del binario YA GUARDADO en el servidor (revisión ronda 1,
  f71fa01), que es lo correcto para la cadena de custodia pero no cubre el tramo teléfono→servidor.
  Si se necesita esa huella de transporte, es un campo nuevo en el contrato (`sha256_original` o
  similar) y su propia validación; no se descarta, sólo no está hecho.

## La puerta del geocodificador (H-12, Fase 4.3 T10, 2026-09-24)

`App\Console\Commands\GeocodeAddresses` (`geo:geocode`) exige `--confirmar` para correr sobre
cualquier modelo cuya tabla tenga la columna `reportante_rut_norm` (hoy sólo `App\Models\Incidente`;
se detecta por `Schema::hasColumn()`, no por una lista de clases a mano) y, sin ella, se niega sin
mandar ni una petición (`Http::assertNothingSent()` en `tests/Feature/ConsoleCommandsTest.php`).
Cuando corre, deja un rastro en `activity('geocodificacion')` con el modelo, CUÁNTAS direcciones
mandó y quién ejecutó el comando (mismo `quienEjecuta()` de `RevocarTokensDeTerreno`, sin correos) —
nunca las direcciones. Cierra H-12
(`docs/superpowers/specs/2026-09-15-nivelar-con-scaffold-fase1-design.md:304-315`,
`docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md` F4-20) para ESTE sistema.

**Lo que queda pendiente, y es la parte grande (E-T7):** la puerta es local, sólo en este comando.
`Muni\Shared\Geocoder` —el geocodificador del paquete compartido, el que de verdad manda las
peticiones a Nominatim— no tiene ningún candado de consentimiento, así que cualquier otro sistema
del ecosistema que lo use sigue sin puerta. Eso es una deuda del paquete compartido, con su propio
test y versión, no algo que este repo pueda cerrar solo.

La base de licitud para geocodificar direcciones de `Incidente` (si el interés legítimo o la base
contractual alcanza, o si conviene un geocodificador propio) queda registrada en
`docs/privacidad/decisiones-del-municipio.md` §8 (adenda 2026-09-24): la decide Asesoría Jurídica y
la Dirección de Seguridad Pública, no el código.

## Cierre de la Fase 4.5 (terreno, ronda 2) y de `fase4-completar`: lo que queda aparcado (2026-09-24)

Del ledger de ejecución (`.superpowers/sdd/2026-09-23-sala-mejoras/progress.md`) y de las
revisiones por tarea (`.superpowers/sdd/fase4-5-*-review.md`). Ninguno bloqueó un commit; quedan
para quien retome la rama o la lleve a revisión final.

| Qué | Por qué se aparcó | Dueño |
|---|---|---|
| **La ruta al incidente se calcula desde la última posición conocida del móvil** (`OsrmRuta`, C1-M1), que puede estar desactualizada si la señal es mala | La ruta es orientativa (F4-35) y el APK ya muestra el estado de la señal (F4-36) junto al dato: quien la lee sabe si confiar en ella. Corregirlo exige recalcular con la posición más fresca disponible o descartar la ruta cuando la señal es vieja | Quien retome T3/OSRM — sin urgencia, riesgo bajo |
| **`capturado_en` de la foto de `/resolver` (cierre del incidente)** no se agregó: sólo la foto del procedimiento (`POST …/fotos`) lleva ese campo | El spec de esta ronda (§3) lo anticipaba para las dos fotos; falta una migración sobre `incidentes` (o donde se decida guardarlo) y el cambio en `PatrulleroController::resolver()`. Detalle completo arriba, «Cadena de custodia de la foto (Fase 4.5, ronda 2, T1, 2026-09-23)» | Quien retome T1c/custodia |
| **`ColaDeTurnoTest.php` y `CandadosDelEcosistemaTest.php` con cambios sin commitear de sesiones en paralelo** (`git status` los muestra `MM`: modificados en el índice y en el árbol de trabajo a la vez) | Varias tareas del cierre (menores del servidor, T5f de la sala, revisiones B3) tocaron estos archivos en paralelo; hay que revisar el diff completo, confirmar que no quedó un hallazgo a medio resolver y commitear antes de dar la rama por estable | Quien cierre la ola en curso — **no tocar sin mirar `git diff` primero**, el índice es compartido |
| ~~**El color/ícono de la patrulla en el mapa EN VIVO de la sala sigue leyendo `estado_despacho` crudo**~~ — **RESUELTO en `4dc481b`** (`estado_despacho_para_mostrar` en `PatrullaDeSalaData` y en `VehiculoActualizoPosicion`); lo que sigue es el registro original. (`resources/js/consola/sala/marcadores.ts:198`, `capasDelMapa.ts:101`): una patrulla «Fuera de servicio» con un incidente encima puede seguir pintándose como fuera de servicio en el mapa, aunque el TEXTO ya diga «Con incidente en curso» en todos los demás lugares (H5, cerrado en `aef4892`/`304579c`/`30b9888`) | El texto es la fuente primaria de información (WCAG 1.4.1) y ya está bien; el color es una capa visual aparte que quedó fuera de la tarea H5 a propósito, documentado en `.superpowers/sdd/h5-report.md` y `h5-review.md`. Arreglo: mapear `estado_label` (o un booleano) en vez del enum crudo en esos dos archivos | Quien tome la consola/sala — seguimiento chico, no bloqueante |
| **Aviso del dictado por teclado**: junto al botón «Dictar» de la app de terreno se agregó «El dictado del teclado lo procesa el fabricante del teléfono: no dictes nombres ni datos de otras personas» (`266c250`) | Es el micrófono del TECLADO del sistema operativo (Gboard y similares), no la grabación propia de la app (`grabacion-de-terreno`, que es independiente; al 2026-11-30 figura encendida en producción, ver «Interruptores en producción (30-nov)»): con él, el audio puede salir a servidores del fabricante fuera del control municipal. El aviso es **provisorio**: falta la decisión de si se mantiene, se refuerza o se oculta el botón en los campos que piden datos de terceros | César con Asesoría Jurídica |
| **El cierre de turno encolado y rechazado (422) sólo guarda su nota y su foto EN MEMORIA del teléfono** (`turno.ts`, `cierreEnEspera`) | Si la app se cierra entre el momento en que la central rechaza el cierre y el momento en que el patrullero vuelve a elegir desenlace, esa copia se pierde y hay que volver a escribir la nota y a sacar la foto. No persiste en `localStorage` ni en la cola nativa a propósito (evitar guardar dos veces la misma foto); es un residuo aceptado de la ronda, documentado en el commit `bd1f016` | Quien retome T12/desenlace, si en operación se ve que pasa seguido |
| **Retención de la foto de procedimiento: sube de 30 a 180 días** (`config/despacho.php` → `fotos_dias`) | Ninguno de los tres plazos (180 incidente, 180 procedimiento, 365 odómetro) es una política aprobada; `docs/privacidad/decisiones-del-municipio.md` §10 deja el aumento **explícitamente pendiente de que Asesoría Jurídica lo confirme o lo corrija** | Asesoría Jurídica |
| **Riesgo residual: la miniatura de la galería del procedimiento en el APK sirve el ORIGINAL, no un 404**, si `difuminado-de-caras` está encendido y la copia difuminada todavía no se generó | Comportamiento fijado a propósito (`GaleriaDelProcedimientoTest`, commits `8539300`/`e9f7a05`) para no dejar a la patrulla sin ver la foto que acaba de tomar; cambiarlo (esperar la copia, o 404 mientras no exista) es una decisión de Jurídica (D-3 de la Fase 4.9), no un accidente de código | Asesoría Jurídica (D-3) |
| **El geocodificador compartido (`Muni\Shared\Geocoder`) sigue sin puerta de consentimiento** (E-T7) — la puerta que agregó esta rama es local a `geo:geocode`, sólo en este repo | Cualquier otro sistema del ecosistema que use el paquete compartido para geocodificar sigue mandando direcciones a Nominatim sin `--confirmar`. Detalle arriba, «La puerta del geocodificador» | Dueño del paquete `laravel-muni-shared` |
| **`tel:${estado.centralTelefono}` sin sanear** antes de interpolarlo en `window.open()` (revisión A2, bajo) | El valor viene de `config('despacho.telefono_central')` en el servidor, no de un formulario del vecino ni del patrullero: el vector de inyección es bajo, pero no hay validación de formato en ningún extremo | Quien retome T2/central, sin urgencia |
| **`marcadores.ts`/`capasDelMapa.ts`, B4-M1: no se midió la cabecera de la app de terreno a 320×568 con el texto al 200 %** (reflow, WCAG 1.4.10) | Parqueado para el cierre de la ola D1; el E2E de tema (`e2e/tests/terreno-tema.spec.ts`) mide el área táctil del conmutador a 320 px pero no el reflow del texto ampliado | Quien mantenga la accesibilidad de la app de terreno |
| ~~**`DocumentacionAlDiaTest` está en rojo en su otro candado**~~ — **RESUELTO en `d3b5fe6`**: `.env.example` nombra, comentadas y sin valores, `DESPACHO_TELEFONO_CENTRAL`, las tres `VECINO_VAPID_*`, `VECINO_VERSION_AVISO_PUSH` y los cuatro `VECINO_AVISO_*`; `VECINO_MAX_TELEFONOS_POR_AVISO` entró después con `d23def0`. Lo que sigue es el registro original: faltaban esas variables (`config/vecino.php`, `config/privacidad.php`) | Se verificó en rojo el 2026-09-24 (`2 failed, 6 passed`); la ruta está vetada para los agentes y el ejemplo se completó en `d3b5fe6` | — |
| **Menores bajos sin cerrar de la revisión B4** (parpadeo del tema al recargar antes de aplicar `data-tema`; candado de paleta de colores con lista fija en vez de leer el CSS; avisos nativos pendientes que no se reintentan en un arranque en frío de la app; un JSDoc huérfano en `turno.ts:2035`) | Ninguno afecta el contrato ni la seguridad; quedaron anotados para el cierre y no se retomaron | Quien mantenga la app de terreno |

**Otros menores «parqueados» de revisiones por tarea que SÍ se cerraron en los lotes posteriores**
(no repetir trabajo): `idBaseDeAviso` sin `Date.now()` de respaldo (A8 → `9884afa`), `Home`/`End`
en el radiogroup del tema (A9 → `e59ea54`), tope único de 40 megapíxeles entre `FotoDeTerreno` y
la miniatura de la galería (A1, ronda final → `6ea9eff`), M6 de fecha ISO estricta en el rastro
GPS (A1 → `6f9468c`), Desenlace no se borraba al reasignar (B3 → `f20e199`), la acción «Resolver»
del panel no pedía desenlace (→ `dd802f9`), fila de cola sin quitar al asignar/cancelar por otra
vía (→ `150e7fb`). El detalle línea por línea de cada revisión sigue en
`.superpowers/sdd/fase4-5-*-review.md` para quien necesite el porqué exacto de alguno.

## PWA del vecino (Fase 4, plan `pwa-vecino-v1`, 2026-09-24): servidor y pantallas implementados, APAGADA

El servidor está en la rama `fase4-completar` (spec
`docs/superpowers/specs/2026-09-24-pwa-del-vecino-design.md`, plan
`docs/superpowers/plans/2026-09-24-pwa-del-vecino-v1.md`) detrás de `pwa-del-vecino`, apagado.
Encenderla es el runbook de `docs/DESPLIEGUE.md`, «Encender la PWA del vecino». Lo que falta no es
sólo código: es lo de abajo.

- **Pruebas en teléfono real, sin hacer todavía**: Android con Chrome (push con pantalla apagada,
  vibración, sonido del sistema), iPhone con la PWA agregada a la pantalla de inicio (push iOS sólo
  funciona así, desde 16.4), y un teléfono de gama baja con 4G (LCP < 2,5 s, INP < 200 ms medidos en
  el propio teléfono). Detalle en `docs/DESPLIEGUE.md`, «Encender la PWA del vecino», punto 4.
  | Dueño: César, con un teléfono de cada clase.
- **Verificación de los hosts de la lista blanca de push** (`config('vecino.push.hosts_permitidos')`
  y `sufijos_permitidos`: `fcm.googleapis.com`, `updates.push.services.mozilla.com`,
  `web.push.apple.com`, `.notify.windows.com`) contra la documentación vigente de cada fabricante —
  no verificado en esta sesión (sin red hacia esos sitios). Sin esto, un host viejo o mal escrito es
  la lista blanca que evita un SSRF, no una validación cosmética. | Dueño: quien tenga acceso a
  internet fuera del sandbox, antes de encender.
- **Los cuatro textos de `config/privacidad.php` siguen BORRADOR** (`aviso_pwa_vecino`,
  `aviso_push_vecino`, `aviso_enlace_vecino`, `aviso_respuesta_vecino`) y `version_aviso_push_vecino`
  sigue en `2026-09-24-borrador`: no se enciende `pwa-del-vecino` sin que Asesoría Jurídica los
  revise o los corrija, y sin el RAT actualizado
  (`docs/privacidad/decisiones-del-municipio.md` §11, «PWA del vecino: actividades de tratamiento
  nuevas», escrita como punto de partida). | Dueño: Asesoría Jurídica.
- **D-1 (dependencia de Web Push) resuelta el 2026-09-24** (César: «usa la librería más
  popular»): `minishlink/web-push` v11.0.0, MIT, `composer audit` limpio. La Tarea 16 ya no está
  bloqueada: `EmisorWebPush` y `php artisan vecino:generar-claves-vapid` están commiteados. Lo que
  queda **por entorno**: correr el comando en el VPS (imprime las claves en la consola, no las
  escribe en ningún archivo), guardar la privada en SOPS/Vaultwarden y en el `.env`, y decidir el
  `VECINO_VAPID_ASUNTO` (casilla institucional). Sin `VECINO_VAPID_PRIVADA` el contenedor sigue con
  `EmisorNulo` y ningún push sale. Runbook: `docs/DESPLIEGUE.md`, «3. Push». | Dueño: César.
- ~~**La imagen PHP no trae GMP ni BCMath**~~ — **RESUELTO en `7b47eb6`**: el Dockerfile instala
  `gmp` (BCMath no hace falta: `brick/math` elige GMP primero y sólo usa BCMath si GMP falta), el
  smoke test de `imagen.yml` lo exige y el CI lo instala. Corrección de la nota original: en v11 el
  ECDH y la firma VAPID ya corren en OpenSSL (`openssl_pkey_derive`), no en `brick/math`; medido en
  la imagen, cifrado + cabeceras VAPID pasan de ~1,0 a ~0,9 ms por push. La imagen nueva entra en el
  próximo despliegue (`docs/DESPLIEGUE.md`, PWA del vecino, paso 0).
- ~~**T14 (librerías de cliente del worker) está `git add`eada pero sin commitear**~~ —
  **RESUELTO en `5b1268c`** (`resources/js/vecino/lib/**`, `app.tsx`, `PwaDelVecinoAcotadaTest.php`):
  un checkout limpio de `fase4-completar` vuelve a compilar el bundle del vecino.
- ~~**Las pantallas T21–T25 no están escritas**~~: **hechas** con el OK de César sobre v0 (V3/V4 a
  mano con el branding de v0, porque v0 se quedó sin cuota): T21 `c610cb0`/`57bb5f6`, T22 `ade5031`,
  T23 `05698a3`, T24 `bf0fe19`/`d45675c`, T25 `1ddd6f4`. T26 (E2E y accesibilidad) también está
  commiteada: `0b289a2`, `bfa26ae`, `9af3d13`, con los defectos que encontró cerrados en `b51e2d4`,
  `0af3bfd`, `13cdd09`, `541f36b`/`62b64be` y `2478ad3`.
- **`QUEUE_CONNECTION` nunca `sync` en producción**: la protección contra el canal de tiempo del
  enlace mágico (`3461128`) depende de que el trabajo corra en el worker. Detalle en
  `docs/DESPLIEGUE.md`, «Encender la PWA del vecino», punto 2b. | Dueño: quien toque el compose o el
  `.env` de producción.
- **El convenio de ClaveÚnica queda fuera de esta v1, por decisión ya cerrada** (spec §2.4, decisión
  1): vincular «mis avisos» sigue siendo folio + RUT, igual que `/consultar`. El convenio con
  Gobierno Digital, si se tramita, sólo habilita el botón de ayuda urgente de la v2 (enrolamiento,
  evaluación de impacto y protocolo escrito) — no bloquea esta v1 y no tiene dueño asignado todavía.
- **«Check 2» de la sala (backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`,
  ítem 11)**: que el operador confirme desde la sala que un aviso quedó «Resuelto» antes de que la
  PWA se lo muestre al vecino, en vez de engancharse directo al estado `Resuelto` del incidente
  (spec de esta PWA, §6.1). **No es parte de este plan**: el trabajo va en el plan de la sala,
  no acá. | Dueño: quien retome la sala de operaciones.
- **Mostrarle al vecino en cuántos teléfonos está vinculado su aviso** — **HECHO** (ficha 2 de la
  auditoría 2026-09-24): el detalle del aviso dice «Este aviso también se sigue desde N teléfono(s)
  más.» (sólo el número: ni fechas, ni ip_hash, ni ids de esos teléfonos) y el botón «Dejar de
  compartirlo con los otros teléfonos» (`POST /vecino/avisos/{folio}/dejar-de-compartir`) borra los
  vínculos de los OTROS teléfonos con ese aviso, nunca el propio.
  - ~~**El botón también sirve para echar a la víctima**~~: **RESUELTO** (pista 15 de la auditoría
    security-audit 2026-09-29, decisión #15 del spec). El pivote guarda la vía del vínculo
    (`ViaDeVinculoDelVecino`: `denuncia`, `enlace`, `folio_rut`) y sólo un teléfono que acreditó más
    que folio + RUT (denunció o abrió el enlace del correo) puede dejar de compartir; uno de
    `folio_rut` recibe 404 y, desde C21, ni siquiera ve el botón (`AvisoDelVecinoData::
    puedeDejarDeCompartir`). El enlace mágico hace lugar en el tope echando sólo a teléfonos
    `folio_rut` (`VecinoDispositivo::liberarCupoEn`), así que la víctima siempre recupera el aviso.
  - **La respuesta al cierre de un teléfono desvinculado** (`affce57`) sigue atada a su
    `dispositivo_id`: se conserva para moderación, pero nadie la puede editar mientras ese teléfono
    no vuelva a vincular el aviso; los demás ven «Este aviso ya se respondió desde otro teléfono.».
  - Un teléfono desvinculado que no sigue ningún otro aviso cae en la purga de las 24 h de teléfonos
    sin vínculos (ver más abajo) y pierde su cookie.
  - Sigue abierto: un teléfono vencido que nadie volvió a usar ocupa cupo hasta que la purga lo
    borra. | Dueño: César.
- ~~**El vecino no podía borrar su respuesta al cierre** (§11.3 de las decisiones del municipio dice
  «editar o borrar»)~~: **RESUELTO** (`c1ac923`). Se borra la fila entera desde la pantalla de la
  respuesta (no desde Ajustes, que no lista respuestas). **Queda para César:** tras borrar, el vecino
  puede volver a responder y esa respuesta nueva abre otros 7 días (no queda rastro del plazo
  anterior); si eso no se quiere, hace falta guardar el plazo aparte de la fila.
- **Ratificar que el administrador técnico no vea la bandeja «Respuestas del vecino»** (`115bf48`):
  el orquestador lo decidió siguiendo el spec §6.2 y `RolesSeeder` (la felicitación va a quien
  dirige), saltándose a propósito el `Gate::before` de Shield para esa bandeja. Es reversible: si
  César quiere que el administrador la vea, basta con volver a pasar por `can()`. Cambio de
  comportamiento para operadores, anotado en el CHANGELOG. | Dueño: César.
- **`RutValido` de `laravel-muni-shared` acepta cuerpo cero y ceros a la izquierda** (p. ej. `0-0`
  o `00012345678-5` pasan la validación): no se corrige desde este repo porque la regla la comparten
  6 sistemas del ecosistema y cambiarla altera qué RUT acepta cada uno. Espera el OK de César para
  abrirlo en el paquete, con su versión y su propagación. | Dueño: César (paquete `laravel-muni-shared`).
- ~~**`/vecino` escrito a mano sin red queda fuera del scope del worker**~~ — **RESUELTO en
  `ed35cfc` + `b7feb28`**: el 301 de `/vecino` a `/vecino/` sale ahora `public, max-age=86400`
  (`RedirigirInicioDelVecinoSinBarra`, antes del grupo `web`: sin sesión ni cookies, Location
  relativo). Después de la primera visita con red, Chromium reutiliza ese 301 sin red y el worker
  responde `/vecino/` con «Sin conexión» y el 133 (E2E en `e2e/tests/vecino-flujo.spec.ts`).
  **Lo que queda:** quien NUNCA abrió `/vecino` con red sigue viendo el error del navegador (no hay
  301 guardado ni worker), y el 301 caduca a las 24 h: un teléfono que no volvió a abrir la PWA en
  un día y la teclea sin red, también. Safari y Firefox no se midieron. Al apagar el interruptor, un
  301 ya guardado lleva hasta un día a `/vecino/`, que también da 404: aceptado, por eso el max-age
  es de un día. Ampliar el scope a `/vecino` sigue descartado (el worker controlaría `/vecinos-…`).
  | Dueño: César, sólo si en terreno se ve que pasa.
- **La purga borra a las 24 h los teléfonos sin ningún aviso vinculado**
  (`PurgarDatosDelVecino`, `whereDoesntHave('incidentes')` con un día de margen): el spec (§ de
  retención) sólo nombra los 90 días sin uso. Confirmar contra el spec que es lo que se quiere (un
  teléfono que se registró y todavía no vinculó nada pierde su cookie al día siguiente) o escribirlo
  en el spec. | Dueño: César.
- ~~**Un worker del vecino ya activo puede reescribir el shell después de «olvidar»**~~ (`c3f77bb`):
  **resuelto en `819753f`**. `purgarEsteTelefono` manda `vecino:olvidado` al worker activo y espera
  su respuesta antes de desregistrar y borrar; el worker deja de escribir (flag en memoria) y
  responde recién cuando terminan las reposiciones en vuelo. Un worker viejo sin el mensaje no
  responde y la purga sigue tras 2 s.
- **Los HMAC del vecino usan `app.key` sin separar por propósito** (token de dispositivo, índice
  ciego del correo, llave del limitador del enlace): una misma clave para varios usos, sin derivar
  una subclave por finalidad (HKDF con etiqueta). No es explotable hoy, pero rotar `APP_KEY` los
  invalida todos a la vez y el patrón se repite en el ecosistema. Va al backlog transversal, no a
  esta rama. | Dueño: backlog del ecosistema.

## Revisión final de la Fase 4 (2026-09-26): lo que queda abierto

Revisión de toda la Fase 4 (`a627c2d..`, 632 commits) contra specs y planes, seguridad, privacidad,
accesibilidad y docs. Lo que se pudo arreglar sin una decisión se arregló en la misma rama (limitador de
`/consultar/dato`, oráculo y bitácora de «confirmar la patente», historial al olvidar el teléfono, token de
`/ubicacion` en Sentry, carreras del tope de datos y de la respuesta al cierre, rango del calor, contraste del
latido de pánico, nombres accesibles en la sala, error del código MFA, E2E). Queda:

**Deuda técnica (sin dueño todavía):**

- ~~**La miniatura de la galería decodifica la imagen entera con GD en cada petición**~~: **RESUELTO** (2026-09-26).
  Se genera una vez y se guarda en el disco privado, `miniaturas/`, en una ruta que sale de la imagen fuente
  (`FotoDeTerreno::rutaDeMiniatura()`, sin columna ni migración): con la copia difuminada, la ruta cambia sola y la
  del original se borra. Retención = la de su foto: `vehiculos:purgar-rastro` la borra junto con la foto o la
  copia (y la carpeta, como toda la de `CARPETAS`, tiene además su plazo por antigüedad). No se sirve por
  `/fotos/…` (`FotoDeTerreno::CARPETAS_SIN_RUTA_DIRECTA`). Lo fijan `GaleriaDelProcedimientoTest` y
  `FotoDeTerrenoCarpetasTest`. Antes, **MITIGADO** (`c16de60`, se conserva): tope propio de 30/min por usuario con prefijo, aparte de los 120/min del grupo; la app guarda cada miniatura en
  su caché y la pide una vez. Sigue abierta la mejora de fondo (generarla una vez y guardarla). Texto original:
  (`ProcedimientoController::miniatura()`): hasta 40 MP, unos 160 MB de GD por petición, con el throttle del
  grupo (120/min por usuario) y sin caché. Un token de terreno robado pidiéndola en bucle degrada los workers
  de Octane. Arreglo: generar la miniatura una vez y guardarla (decidir dónde y su retención, que sería la de
  la foto), o un limitador propio más estrecho.
- **El token del enlace mágico queda en la sesión de Laravel** como `_previous.url` cuando el vecino abre el
  enlace del correo (`GET /vecino/enlace/{token}` corre en `web`). Riesgo bajo —un solo uso, 15 min—, pero el
  resto del diseño cuida que el token no salga de ahí (`no-referrer`, filtro de Sentry). **No hay arreglo
  barato**: `StartSession::storeCurrentUrl()` corre DESPUÉS del controlador para todo GET con ruta, así que
  evitarlo es reescribir el middleware de sesión o sacar el token de la URL (al fragmento `#`), lo que exige
  JavaScript en una página que hoy funciona sin él. Con un solo uso y 15 min de vida, se deja así.
- **F4-35, la llegada estimada en el panel no existe** (spec de la Fase 4.5 §1 y plan T3): no hay `eta_s` ni
  `eta_en` en `incidentes` ni columna en `IncidentesTable`. La sala sí la muestra (`TarjetaDeIncidente`, por
  `GET /consola/sala/llegadas`). Decidir si se implementa en el panel (migración y columna) o si se da por
  sustituida por la sala y se corrige el spec.
- ~~**F4-21, «Ubicar» en la bandeja «Sin ubicar» del mapa**~~: **RESUELTO**. Cada fila lleva «Ubicar», un enlace
  a la ficha del incidente en su sección «Dónde» (`#ubicacion`), tal como lo pedían el spec de la Fase 4.3 y su
  plan T11: ahí ya viven el bbox de la comuna, las dos coordenadas o ninguna, la procedencia del punto y la
  puerta del geocodificador, así que no se abrió un segundo camino para escribir coordenadas. La URL sólo viaja
  a quien puede editar el incidente (`IncidenteResource::canEdit()`; la jefatura ve el mapa sin el enlace).
  `tests/Feature/UbicarDesdeLaBandejaTest.php`. Texto original: no se hizo (iba en la T11 de la Fase 4.3, que se
  descartó por la decisión de las teselas; esta acción no depende de esa decisión). Hoy la bandeja sólo lista
  folio, dirección y antigüedad (`mapa-operativo.blade.php`).
- *(2026-11-30: el rechazo por versión ya existe —`X-Terreno-Version` y `TERRENO_VERSION_MINIMA`, `e5274009`— y hay APK firmado; el resto de la 4.7 no se revisó.)* **La Fase 4.7 (terreno, ronda 3) no está empezada** y hasta ahora sólo figuraba en `INDICE-DE-PLANES.md`:
  `apk_version_minima`/`X-Terreno-Version`, otras patrullas, puntos de control de rondas, checklist y
  `cliente_id` (ojo: una checklist de salida más simple ya existe desde `68d01dd`, por turno y no por tramo, sin «observación» ni cola; F4-46 tiene que partir de ella, no duplicarla). Su spec la condiciona a tener un APK firmado repartido en la flota
  (`docs/superpowers/specs/2026-09-22-fase4-7-terreno-ronda-3-design.md`).

**Desvíos deliberados del spec (se dejan así, anotados):**

- **Limitador `camaras` por IP y no «por token»** (spec de visión §7). Se mantiene por IP a propósito: la
  llave del limitador se calcula antes de validar el token, así que contar por el token recibido le daría a
  cada intento de adivinarlo un contador nuevo y anularía el freno a la fuerza bruta. El bridge sale de una
  sola IP, así que los 120/min cumplen igual lo que el spec buscaba (ráfagas de una central con 40 cámaras).
- **ETA de la sala por sondeo** (`GET /consola/sala/llegadas`) y no «en el evento de posición (`eta_s`)» como
  dice el spec de permisos, cola y llegada §3: el cambio está en el plan `sala-mejoras` (Task 4).

**Decisiones para César:**

- **El enlace mágico se salta el tope de teléfonos por aviso** (`EnlaceMagicoController::consumir()` vincula
  todos los avisos del correo sin `cupoAgotadoEn()` ni bloqueo; `vincular()` sí los aplica). Exige controlar
  el correo, así que el riesgo es bajo, pero la regla del tope queda aplicada por uno solo de sus dos caminos.
  Va junto al trade-off de «dejar de compartir con los otros teléfonos» (sección de la PWA del vecino).
- **La hora repetida del cambio de horario (Chile vuelve a UTC−4 el 2027-04-03).** Las marcas de tiempo se
  guardan en hora local de Santiago sin desfase, así que de 23:00 a 23:59 de esa noche se repiten: lo guardado
  durante la segunda pasada se lee una hora más viejo (una posición de las 23:10−04 queda «23:10:00» y vuelve como
  23:10−03, 3600 s de diferencia). Esa hora, «hace N s» de la señal, «Entregado hace…» y las cifras de SLA salen mal.
  El arreglo de fondo es guardar en UTC, con migración de datos: decisión de arquitectura. Aparte, Carbon pierde el
  −04 en `setTestNow` durante esa hora, así que una prueba con `travel`/`freeze` que corra en esa hora real puede
  fallar (límite de Carbon, toda la suite). Encontrado al estabilizar las pruebas dependientes del reloj (`f84bf36`).
- **«Confirmar la patente» sobre un procedimiento ya cerrado**: la patrulla dueña del turno puede cambiar la
  patente confirmada después del cierre. Desde esta revisión queda en la bitácora (`fotos`, con quién y si
  reemplazó una anterior, sin la patente), pero no se bloquea. Decidir si un procedimiento cerrado congela su
  patente.

### Audio en la sala (spec de legibilidad, D-8 y D-9, 2026-09-26)

- ~~**D-8: jefatura no llegaba a la cronología de audio**~~: **RESUELTO** con `ViewIncidente` (ficha de sólo
  lectura con el mismo widget).
- ~~**D-9: `audio.recibido` y `transcripcion.lista` viajan por el canal `central`, con `grabado_por`.**~~
  **RESUELTO**: los dos eventos transmiten ahora por el canal privado `central.audio`, que `routes/channels.php`
  firma sólo con `view_any_incidente` **y** `widget_cronologia_de_audio` (sin tablero no hay ficha a la que ese
  aviso sirva; sin el widget no corresponde saber que hay audio). El widget `CronologiaDeAudio` y la sala
  (`useSalaEnVivo.ts`, que ya sólo escuchaba con el permiso del widget) se suscriben a `central.audio`; quien no
  tiene el permiso ni siquiera pide la firma y no recibe ningún aviso de audio, así que no hizo falta una variante
  anónima en `central` (para él `hay_audio` ya era null). `grabado_por` se queda en el payload porque es lo que
  la cronología muestra y el canal ya sólo llega a quien la ve. Lo cobran `CanalDeAudioDeLaCentralTest` (incluido
  un rol con `view_any_incidente` sin el widget: entra a `central`, no a `central.audio`) y `useSalaEnVivo.test.tsx`.


## Auditoría de seguridad del 2026-09-27: lo que queda abierto
- ~~**El token de terreno se guarda sin cifrar en `@capacitor/preferences`**~~ (`resources/app-terreno/api.js:13,141-148`) — **RESUELTO** en la 1.3.11 (`a4e37d7e`, PR #380): el token vive cifrado con AES-GCM y una clave no exportable del Keystore (plugin propio `TokenSeguro`, sin dependencia de terceros). La migración desde Preferences borra el token en claro, la falla es cerrada (nunca vuelve a escribir en claro) y el cierre de sesión borra todo. Lo cobran `TokenDeSesionTest` (unitario, en el CI) y `token-seguro.test.ts`. Falta solo la prueba en teléfono real (`connectedDebugAndroidTest` y actualizar desde 1.3.10 con sesión abierta). Revocar el token, rotar la contraseña o quitar el rol (ver «Revocar tokens» en `CLAUDE.md`) sigue siendo la respuesta ante un teléfono perdido.
- ~~**`pip-audit` no se corrió** sobre `vision/` ni `transcriptor/`~~ — **RESUELTO**: corre en el CI de los dos
  servicios desde `2dd06ea`, y los CVE que encontró (siete de starlette vía fastapi, uno de pytest) se cerraron
  subiendo las versiones en `b47dcf1` y `326f75e`, sin ningún `--ignore-vuln`.

## Tanda 2 de deuda — nivelación (2026-09-27)

- ~~**T2-1 (PR #44): el tablero de gestión no cachea.** `App\Services\Reportes\TableroDeGestion`
  recalcula sus agregaciones (esperas por franja y por tipo, cumplimiento mensual, percentiles en
  PHP) en cada render, sin `#[Computed]` ni caché en Redis. El volumen actual (unos cientos de
  avisos al mes) lo hace tolerable; queda anotado para cuando crezca. Revisar junto con el resto de
  agregaciones pesadas del sistema (regla del ecosistema: «agregaciones pesadas cacheadas en
  Redis»).~~ — **RESUELTO**: caché de 10 minutos en `TableroDeGestion::tiemposEnCache()`. El
  cumplimiento mensual sigue sin caché a propósito: es un solo `GROUP BY` y su resultado lleva
  objetos `Carbon`.
- **T2-2 (PR #45): ~~`demo:turno` duplica el flujo de pánico~~ y no se probó con Reverb real.** La duplicación está **RESUELTA** en `56f36b1a` (2026-10-29): el simulador y `PatrulleroController` usan el mismo `RegistroDePanico`. La prueba con Reverb real **sigue abierta**. Texto original:
  `App\Console\Commands\SimuladorDeTurno::panico()` (`app/Console/Commands/SimuladorDeTurno.php:337-373`)
  repite, en vez de reusar, cerca de 10 líneas de `PatrulleroController::panico()`
  (`app/Http/Controllers/Api/PatrulleroController.php:718-763`): la construcción del `Incidente` de
  pánico (`tipo_incidente_id`, `origen`, `prioridad`, `descripción`) sale de nuevo en el simulador en
  vez de extraerse a un helper compartido. Además, el simulador no se verificó contra un Reverb real
  (sólo contra los tests, que no levantan el servidor de websockets), así que no hay evidencia de que
  los eventos de pánico que dispara lleguen a la sala en un entorno con Reverb corriendo de verdad.
  **Desvío de proceso declarado**: el PR #45 no pasó por brainstorming/spec previo (flujo TDD +
  subagentes de `~/.claude/CLAUDE.md`); se ejecutó directo a implementación.
- **`transcriptor`: revisado el mismo riesgo de `vision` (bomba de descompresión), no aplica el mismo
  arreglo.** `POST /transcribir` (`transcriptor/app/main.py:63-79`) ya limita a `tope_bytes` (2 MiB)
  antes de pasarle los bytes a `faster_whisper`/`ffmpeg` (`app/motor.py:98-105`, vía PyAV). La
  diferencia con `vision`: en JPEG/PNG/WebP el ancho y el alto van en un campo de la cabecera que el
  decodificador usa para reservar el búfer de salida ANTES de mirar ningún píxel real -de ahí que
  bastaran unos bytes para declarar una resolución absurda-. Ogg/Vorbis/Opus no tiene un campo
  equivalente: la duración real que decodifica `ffmpeg` sale de recorrer los paquetes de audio
  reales del archivo, no de un valor declarado y barato de creer (el `granule_position` de la última
  página sirve para posicionarse al buscar, no para que el decodificador reserve memoria por
  adelantado, y un atacante que lo falsee no cambia cuántos paquetes hay que decodificar de verdad).
  El riesgo que sí queda -un archivo de silencio muy comprimible que decodifica a más minutos de los
  que un audio real de ese tamaño tendría- está acotado por `tope_bytes` y por la física del códec
  (no por unos pocos bytes de cabecera declarando terabytes, como en las imágenes), así que no es el
  arreglo «chico» que pide este encargo. Si se quiere cerrar del todo: un timeout de reloj sobre el
  `run_in_threadpool(motor.transcribir, …)` de `app/main.py:79`, para cortar una transcripción que se
  cuelga sin depender de cuánto pesaba el archivo.
- **Candado de Resources sin policy — ya resuelto, verificado 2026-09-27.** El hallazgo de la
  auditoría («`AccesoRecursosTest.php:43-46` cubre sólo 2 de los ~12 Resources; un Resource nuevo
  sin policy no lo detecta ningún test») ya no aplica: `tests/Feature/ConvencionPermisosPanelTest.php`
  y `tests/Feature/ArquitecturaDelPanelTest.php` (commit `318e34e`, tanda A) recorren TODOS los
  Resources del panel con `Filament::getPanel('admin')->getResources()` y exigen
  `Gate::getPolicyFor($resource::getModel())` distinto de null (o un `canViewAny()` propio). Se
  verificó con contraprueba (sesión 2026-09-27): comentar
  `Gate::policy(Activity::class, ActivityPolicy::class)` en `AppServiceProvider` hace caer los dos
  tests de inmediato. No hizo falta ningún cambio de código.
- **Cookie de sesión sin `Secure` explícito — ya resuelto, reforzado 2026-09-27 (`aa66d83`).**
  El hallazgo («`config/session.php` no publicado, `SESSION_SECURE_COOKIE` no se fija en ninguna
  parte») ya estaba cerrado por `AppServiceProvider::cookieDebeSerSegura()`: deriva `session.secure`
  de `FORZAR_HTTPS` (una sola variable, documentada en `.env.example` y en `docs/DESPLIEGUE.md`,
  «El día que se publique»), con `SESSION_SECURE_COOKIE` como escape si alguien la fija a mano.
  Confirmado en `vendor/`: con `secure=null`, Symfony sólo marca `Secure` si detecta HTTPS vía
  `Response::prepare()` (que depende de `TrustProxies`) — frágil ante un proxy mal configurado, que
  es justo lo que `FORZAR_HTTPS` explícito evita. Lo que faltaba y se agregó:
  `tests/Feature/CookieDeSesionSeguraTest.php`, que pega una petición real y mira el `Set-Cookie` de
  la respuesta (Secure, HttpOnly, SameSite), no sólo el booleano de `config()` como hacían
  `EsquemaUrlTest` y `ConfiguracionDeProduccionTest`. **No se agregó `SESSION_SECURE_COOKIE` a
  `.env.example`**: `ConfiguracionDeProduccionTest` exige a propósito que esa variable NO aparezca
  ahí (evita volver a las dos variables que había que mover juntas).

## Aviso de cruce del límite comunal (backlog «Geocercas»): implementado solo en el servidor (2026-09-27)

`Vehiculo::registrarPosicion()` ya detecta cuándo una patrulla EN TURNO ABIERTO cruza el límite
comunal real (`LimiteComunal::contiene()`) y avisa en el cambio de estado -nunca en cada
posición-, con el evento `App\Events\PatrullaCruzoLimiteComunal` en el canal `central`
(`vehiculo.cruce_limite`: `{codigo, sentido}`, sin coordenadas ni datos del conductor) y una
entrada en la bitácora (`activity('territorio')`) sin coordenadas. Spec:
`docs/superpowers/specs/2026-09-27-aviso-cruce-limite-comunal-design.md`.

~~**Falta la interfaz**~~ — **RESUELTO** en `961620a` (y `6a6207f`, sin doble anuncio): la sala escucha
`vehiculo.cruce_limite` en `central` y lo muestra como aviso de territorio («Móvil X salió/volvió de la
comuna») en una región viva propia, sin ráfaga. Texto original:

- Suscribir `resources/js/consola/sala/useSalaEnVivo.ts` al evento `vehiculo.cruce_limite` del
  canal `central` (mismo patrón que `vehiculo.posicion`).
- Declarar el tipo del payload en `resources/js/consola/sala/tipos.ts` (los payloads de Reverb se
  declaran a mano: son el contrato de `app/Events/*`).
- Decidir cómo se muestra en la sala: ¿toast?, ¿ícono en la tarjeta de la patrulla en el mapa?,
  ¿lista de cruces recientes? Ninguna decisión de diseño quedó tomada.

## Nivelación y funcionalidades del 2026-09-27/28: lo que queda abierto

Lo que dejaron abierto las tareas de la nivelación (los agentes anotaron sus pendientes aparte, en
`.superpowers/sdd/changelog/`, y se consolidan acá). Lo que se hizo está en `CHANGELOG.md`, «[Sin publicar]».

### Decisiones de César

- **Patrulla sin señal y detenida: sin segundo escalón.** Si nadie ve el aviso en la sala, no escala ni
  manda correo (a diferencia de `avisos:escalar` con la denuncia sin confirmar). Decidir si corresponde
  antes de dar por cerrado el ítem 16 del backlog.
- **«Mi turno» mide las últimas 12 horas** (`ArmadorDeMiTurno::VENTANA_HORAS`). Decidir si se ata a los
  horarios de turno de la central, que hoy no existen en el sistema.
- **«Sonidos más suaves de 00 a 07 h»** (ítem 95 del backlog, junto al modo noche) quedó fuera: ¿por la
  hora local del equipo o atado al interruptor de modo noche?
- **Widget «Vehículos por vencer»**: muestra conteos y enlaza a «Mantenciones», no a los móviles
  vencidos, así que la jefatura no ve desde el escritorio *cuáles* vencen. Es lo que pide el spec de
  flota §1.4, pero vale revisarlo.
- **Preguntas frecuentes públicas: contenido `[POR CONFIRMAR]`** por la Dirección de Seguridad Pública:
  qué avisos recibe Seguridad Municipal y si atiende las 24 horas, cuándo conviene la PDI en vez de
  Carabineros, y si hay un teléfono directo para lo que no es emergencia, distinto del 1402, con su
  horario.

### Producción y despliegue

- ~~**Bloqueante: `database/seeders/RolesSeeder.php` no repartía los permisos nuevos.**~~ **Resuelto en
  `49ee7b2`**: el seeder reparte los de plantillas de cierre (`*_plantilla_cierre`), gestión de flota
  (`*_mantencion_vehiculo`, `widget_vehiculos_por_vencer_widget`) y traspaso de turno
  (`gestionar_novedades_de_turno`). El job `desplegar` lo re-siembra solo.
- **Seis migraciones nuevas sin aplicar en producción**, con su SQL de revisión en cinco archivos de
  `docs/migraciones/` (la de flota trae dos migraciones): `2026-09-27-checklist-de-salida`,
  `2026-09-27-gestion-de-flota`, `2026-09-27-notas-de-novedades`, `2026-09-27-plantillas-cierre` y
  `2026-09-27-sla-propio-y-protocolo-tipos-incidente`. El de SLA ya salió de `migrate --pretend`
  (`f2cc921`). Las aplica el job `desplegar` de `imagen.yml` sólo cuando César enciende
  `APLICAR_MIGRACIONES=true` para ese despliegue, después de revisar el SQL; por omisión el job no
  migra.
- **Audio cifrado en reposo** (`76b5c71`): en producción, correr `terreno:cifrar-audios-existentes --seco`,
  revisar la cuenta y después sin `--seco`. Desde ahora **rotar `APP_KEY` sin dejar la anterior en
  `APP_PREVIOUS_KEYS` deja ilegibles los audios**. Sigue abierta la puerta 6 de `docs/DESPLIEGUE.md`
  («clave que el hosting no tenga»): `APP_KEY` vive en el mismo VPS que los audios.
- ~~**Bloqueante: TrustHosts rechazaba con 400 el healthcheck en producción**~~ (`localhost:8000/up`
  del contenedor y `URL_SALUD`). **Resuelto en `5688922`**: la loopback se confía en el código, sin
  depender de `TRUSTED_HOSTS`. ~~**`TRUSTED_HOSTS` se tomaba como regex sin anclar**~~
  (`otro-dominio.cl` aceptaba `otro-dominio.cl.atacante.com`). **Resuelto en `9fcfe3c`**: cada valor es
  un host literal, escapado y anclado; `*.dominio.cl` es el único comodín. `TRUSTED_HOSTS` queda
  **opcional**: sólo se declara si el backend sirve más de un dominio. Si el `.env` de producción ya
  trae la forma vieja con `^…$`, se borra o se reescribe como hosts a secas.
- **APK: prueba de humo en un teléfono real.** Una foto con la cámara después de acotar `file_paths.xml`
  (`ac4ec18`; se verificó leyendo el código del plugin, no en un dispositivo) y la checklist de salida
  (`68d01dd`) vista en un teléfono.

### Accesibilidad

- ~~**Modo noche sin caso de contraste en E2E**~~: **RESUELTO** (`b5b6fce`, caso en `consola-accesibilidad.spec.ts` con contraprueba). falta en `e2e/tests/consola-accesibilidad.spec.ts` un caso
  que fije el tema oscuro, guarde `sala.modo-noche = 'activo'` antes de cargar, corra axe y compruebe
  que la luminancia del fondo no supera la del oscuro base.
- **Traspaso de turno en la sala sin verificar en navegador**: faltan las capturas en claro y oscuro,
  escritorio y móvil, el recorrido por teclado y axe de `NotaDeNovedades`.
- **Checklist de salida del APK**: el contraste de las casillas nuevas no se midió por píxel. Vitest
  cubre label, foco y `Esc`, y `test:bundle` el reflujo a 320/390 px con texto al 200 %.
- **Riesgo conocido: buscador en listado largo.** «Denunciante» de `AcreditarEdadArcop` (`persona_id`)
  conserva `searchable()` porque busca en el maestro de personas por RUT en el servidor, y tiene el mismo
  defecto de debounce que se corrigió en los listados cortos (`8add4c0`): un Enter antes de que lleguen
  los resultados puede dejar el campo vacío o con otra persona. Hoy lo mitiga que es obligatorio y que
  el control muestra nombre y documento antes de enviar. Arreglo de fondo: un buscador propio (campo,
  botón «Buscar» y resultados como radios) que no dependa del debounce de Filament. Si algún campo
  vuelve a necesitar el calendario de Filament, su defecto de teclado (en `vendor`) sigue ahí: los del
  panel se evitaron con fechas nativas (`1b3b657`).
- A 195 px (390 con zoom al 200 %) la sala todavía desborda por un `<p>` y un `<input>` fuera de la barra
  (página de 259 px). Está bajo los 320 px de WCAG 1.4.10, así que no es exigible: anotado por si se
  quiere.

### Seguridad

- ~~**E2E del bundle de terreno sin contraprueba** (`b03bce1`)~~: **RESUELTO** (`9178f01`): contraprueba hecha; las dos roturas que sobrevivían (longitud nula, `en_cola: 1`) ya caen. no se comprobó que los casos de la cola
  visible y de «Cómo llegar» caigan al romper el código fuente (el clasificador del harness la denegó).
  Hacerla a mano: el caso de la etiqueta genérica es el que cuida que el folio y el tipo no viajen a la
  app de mapas.

### Deuda
- ~~**Reproducir un incidente cerrado, revisión final sobre 49ee7b2:** recorrido cortado en turnos largos,
  sin auditoría cuando no hay turno, cierre `now()` en datos antiguos y móvil del último tramo.~~
  **Resuelto en 3e499bc, 4fda793, 9b90543 y 7daa026.** `vehiculos:purgar-rastro` ya estaba agendado en
  `routes/console.php` (00:30 diario).
- **Reproducir un incidente cerrado (49ee7b2):** sin verificación en navegador (capturas, axe, teclado) ni E2E,
  ~~y la contraprueba del test del enlace de `EditIncidente` no se pudo ejecutar~~ (hecha en `4b1dbfa`; ahora también fija la pestaña nueva). Cubierto sólo por Pest y Vitest.

- **Latencia de Reverb en desarrollo**: la primera corrida de `carga:reverb` (`ea2e7cf`) dio 1,6 a 2,7 s
  entre p50 y p99, alto para una sala en vivo. No se investigó la causa (candidatos: `DB::afterCommit()`
  en `AvisoEnVivo` y el Xeon compartido con varias sesiones). Medir de nuevo en un entorno quieto y,
  si se repite, perfilar.
- **Rendimiento de `/consola/sala` en móvil** (render de tarjetas memoizado en `5d056d2`; en jsdom seleccionar/tick/GPS bajan de ~20–30 ms a ~2–5 ms con 90 tarjetas; INP real sin volver a medir): con la carga perezosa de Echo (`40885bd`) el LCP queda en
  ~2,5 s con 4G lenta, justo en el límite; el siguiente peso es `maplibre-gl` (1 MB) y su worker
  (0,5 MB). El INP ronda 216 ms con CPU ×4 en escritorio, sobre el objetivo de 200: la ruta pesada es el
  render de la sala, no Echo.
- ~~**`starlette` 1.3.1 avisa que `TestClient` con `httpx` está deprecado** (pide `httpx2`).~~
  **Resuelto en `627df61` (vision) y `ae8fd6e` (transcriptor y job del CI)**: `httpx2==2.13.1` en vez de
  `httpx==0.28.1`. El aviso existe desde starlette 1.2.0 (#3291). Queda otro `DeprecationWarning` en los
  tests, de `anyio` 4.15 sobre `anyio.abc.BlockingPortal` dentro de `starlette/testclient.py`: lo tiene que
  arreglar starlette, no es nuestro. En el transcriptor `httpx` sigue instalado en la imagen porque lo
  pide `huggingface_hub` (vía faster-whisper).
- ~~**`open-image-models` arrastra `opencv-python` sin fijar** (hoy 5.0.0.93).~~ **Resuelto en `7af7c97`**:
  open-image-models 0.5.1 y fast-plate-ocr 1.0.2 dependen de `opencv-python-headless`, así que el Dockerfile
  ya no desinstala nada y falla si `opencv-python` reaparece. Antes, en el CI los tests corrían con OpenCV
  5.0.0 (la rueda con GUI pisaba `cv2/`) y la imagen con 4.11. Falta construir la imagen de verdad (se
  validó en venv, sin Docker).
- ~~**`LectorReal` pasa el recorte en gris a un OCR que espera RGB**~~ **Resuelto en `92fde75`**: `cct-s-v1-global-model` declara `image_color_mode: rgb` (64×128×3) y `app/patente.py` hacía `cv2.COLOR_BGR2GRAY`, así que onnxruntime levantaba `InvalidArgument` con la primera patente real. Ahora convierte según `self._ocr.config.image_color_mode`; probado con los modelos reales sobre una patente sintética (leyó `ABCD12`) y con `tests/test_patente.py`.
- ~~**Vista muro: los payloads de Reverb siguen llegando completos al navegador del televisor.**~~
  **Resuelto en `7fe6120`**: el muro ya no se suscribe a `central`; escucha el canal privado propio
  `central.muro` (`view_any_incidente`), por donde los incidentes llegan como `muro.actualizar` (sólo id y
  tipo de aviso, lista cerrada en `CanalDelMuroTest`) y los móviles como en la sala. Queda como riesgo
  aparte que la sesión del televisor es la de un operador: con las herramientas de desarrollador podría
  suscribirse a `central` a mano; cerrarlo pide un rol «muro» con sólo ese permiso.
- ~~**Vista muro verificada en el navegador: lista de incidentes en 0 px con 40 patrullas, props
  compartidas con nombre, permisos y rutas de sobra, presencia `sala`, letra fija en 4K, «Map» en inglés
  y «vencido hace 7024 min».**~~ **Resuelto** en `5e25b61` (alto repartido, «y N más» en las dos
  listas), `6eb8ca3` (sin `auth.usuario`, Ziggy grupo `muro`, sin presencia ni notificaciones),
  `7d1f626` (letra con `clamp()` sobre vw/vh), `fd01caf` (`locale` de MapLibre) y `fb6582e` (horas y
  días, sólo en el muro). Queda: los controles propios de MapLibre (zoom, brújula, atribución)
  vienen en px desde `maplibre-gl.css` y no crecen a 4K; el muro no los usa (no hay mouse), pero se ven
  chicos.
- ~~**Reproducir un incidente cerrado verificado en el navegador: mapa sin cargar, controles fuera de la
  pantalla completa, botones de menos de 44 px, sin fecha al cruzar de día y línea de tiempo corta.**~~
  **Resuelto** en `2377606`, `023c863`, `7effa83`, `fdc9670` y `5e0b5f4`; E2E `e2e/tests/consola-reproduccion.spec.ts`.
- ~~**Sala a 390 px todavía apretada:**~~ **Hecho en `c49a777`** (lo secundario detrás de «Más» debajo de `md`; sin medir en navegador: correr `consola-sala-reflow`). la barra (`BarraDeSala`) ocupa ~255 px partida en líneas y la zona de
  cola/tablero/mapa queda en ~107 px de alto. Revisar si la barra se compacta en móvil (la sala es de
  escritorio; el teléfono es respaldo).
- E2E `consola-sala-semaforo-de-carga.spec.ts:82` falló una vez en la corrida larga (el aviso nuevo no
  apareció en 10 s) y pasó sola: posible inestabilidad con la BD cargada de avisos.
- E2E de «Patrullas cercanas»: `despacho.spec` y `panel-spa.spec` dejan E2E-01 y E2E-SPA a ~90 m del centro;
  un spec nuevo que mida «las 3 más cercanas» debe ubicar sus patrullas más cerca que eso (`3a35b76`).
- ~~Revisión final y auditoría de seguridad del 2026-09-28, hallazgos bajos~~: comodín de un nivel en
  `TRUSTED_HOSTS` (`75b6897`), IPv6 sin corchetes (`a80951f`), checklist con `0`/`1` (`f775a59`) y `vision`
  sin cabecera legible (`8f9d01e`). Queda como decisión: `*.gob.cl`/`*.co.uk` se aceptan (no hay Public
  Suffix List). Las filas de checklist anteriores a `f775a59` no existen en producción (la checklist es de
  esta rama).
- **Vista muro, decisiones de César (auditoría 2026-09-28):** (M1, media) el televisor usa una sesión de
  operador con todos sus permisos y que no caduca mientras el muro se actualiza; quien tome el teclado ve
  dirección y relato en otra pestaña. Cierre propuesto: permiso `ver_muro` y rol «pantalla» sin
  `view_any_incidente`. (B1, baja) la posición de las patrullas llega exacta al muro; si el televisor es
  visible para público, redondearla como la de los incidentes.
- ~~Auditorías del 2026-09-28 (cobertura, comandos, frontend)~~: resueltos el comodín en `/broadcasting/auth`
  (`e0bde64`, `75ca981`), la ventana GPS y la ficha de la reproducción (`619b963`, `9803354`), la nota de
  traspaso en claro (`24e2706`), las escrituras tras `salir()` en terreno (`98b618c`), el cifrado de audios
  legados (`a0258b1`, `87407d7`), la prioridad por color y el latido del mapa (`f22eeca`), el zoom del muro
  (`13a9004`) y la línea de tiempo de 16 px (`cc5b6ca`).
- **Respaldos: el plazo real es 37 días, no 30.** La estrategia de spatie suma `keep_all_backups_for_days` (7) y
  `keep_daily_backups_for_days` (30), y `config/backup.php` dice que más allá de 30 días no queda nada; afecta
  al rastro GPS y a las notas de traspaso (plazo efectivo 90 + 37, documentado en
  `docs/privacidad/decisiones-del-municipio.md` §12). Decisión de César: bajar `keep_daily` a 23 o corregir el
  texto (Ley 21.719).
- **Vista muro a 4K:** 24 px sin zoom (antes 32). Confirmar en el televisor real, a la distancia de la sala.
- **Reproducción tras una reasignación:** se reproduce sólo el último turno desde su `asignado_en`; el móvil
  anterior no aparece porque ninguna tabla guarda el `turno_id` por transición. Hacerlo pide registrar la
  asignación (sólo serviría hacia adelante). Los apoyos no se reproducen (minimización).
- **Reproducción, a mano:** Esc real para salir de pantalla completa (Chromium sin interfaz no lo soporta).
- ~~**Terreno, residuales bajos:**~~ **RESUELTOS** en `337db0e`, `ee8ac47`, `6bd6191`, `fbb5538` y `6a32291` (además, el tramo que cierra `salir()` al custodiar queda custodiado para quien grabó). Quedan: el dictado que se detiene antes de arrancar graba hasta 60 s (el archivo se borra), y la nota de custodia cuenta un tramo menos (no incluye el que cierra `salir()`). Texto original: `anotarSincronizacion()` puede pintar «Se enviaron N acciones…» tras `salir()`
  (la cola no resucita); `panico()` captura la generación después del GPS; una grabación nativa que arranca
  justo después de `salir()` sigue grabando sin sesión (viene de antes).
- **Candado del disco de audios** (`terreno:audios-en-disco`): vive en la caché; si el proceso muere lo retiene
  hasta 1 h y la purga de audios de esa noche se salta (la del día siguiente los borra).
- **Fechas en hora de pared de `America/Santiago`: la hora repetida del atraso de abril es ambigua**
  (hallado en `5c096d3`). El primer sábado de abril, 23:00–24:00 ocurre dos veces y ambas se graban igual (sin
  desfase): «Mi turno», SLA, franjas, purgas por plazo y reproducción pueden equivocarse esa hora. Arreglo real:
  guardar en UTC y mostrar en local, con migración de datos. **Decisión de César.** Test en `skip` en
  `tests/Feature/Consola/MiTurnoTest.php` («atraso de hora de abril»): quitarlo al resolver.
- **Migración `2026_09_28_150000_crear_avisos_emitidos`** (`d70303b`): los tres `INSERT IGNORE` del relleno
  (`docs/migraciones/2026-09-28-avisos-emitidos.sql.txt`) NO se saltan; sin ellos, la primera corrida tras
  desplegar reescalaría lo abierto de 90 días. Entre el relleno y el arranque del código nuevo puede salir, como
  mucho, un aviso duplicado.
- ~~**PWA del vecino:** `DispositivoController:71` llama `Inertia::clearHistory()` pero el vecino no cifra el
  historial; si importa el teléfono compartido, activar `encryptHistory` en `HandleInertiaRequestsVecino`.~~
  **RESUELTO** en `5fccf865` (2026-09-30): `HandleInertiaRequestsVecino` llama `Inertia::encryptHistory()`.
- ~~**Consola con sesión vencida (no verificado):**~~ **RESUELTO** (`efb1a3d`): 409 + `X-Inertia-Location` al login y `url.intended`. Texto original: una visita Inertia sigue el 302 a `/login` y lo pintaría en el
  modal de error; conviene 409 + `X-Inertia-Location` en la redirección de invitado.
- **Línea de tiempo estilizada:** medida sólo en Chromium; falta Firefox y Safari reales.
- **E2E de tiempo real inestables bajo carga:** «un aviso creado en otra pestaña aparece en la cola» y
  `consola-sala-foco-avisos` fallaron alguna vez con otros runners en paralelo y pasaron solos.
- ~~**Catálogo de tipos de la base de desarrollo**~~: **RESUELTO** (`c63e742`): los E2E usan `IncidenteFactory::delCatalogo()`; para limpiar lo acumulado, `php artisan demo:limpiar-tipos-huerfanos --simular` y luego sin la opción. Texto original: ~149 tipos, casi todos con nombres de faker que dejaron
  las fábricas de E2E y tests, y aparecen en el select «Tipo de incidente» del panel. No afecta a
  producción; conviene limpiar la base local o que las fábricas de E2E borren lo que crean.

### Cerrado en esta nivelación

Para no buscarlo en el historial: ítems de `docs/PENDIENTE.md`, del backlog
(`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`) y de la auditoría del 2026-09-25
que quedaron resueltos. El detalle está en `CHANGELOG.md`.

- ~~`file_paths.xml` con la raíz del almacenamiento externo~~ (`ac4ec18`) y ~~`pip-audit` sin correr~~
  (`2dd06ea`, `b47dcf1`, `326f75e`): marcados arriba en su sección.
- ~~Interfaz del aviso de cruce del límite comunal~~ (`961620a`, `6a6207f`): marcado arriba.
- ~~Auditoría 2026-09-25, MEDIA: `X-Forwarded-Host` sin `trustHosts()`~~ (`56d0a88`) y ~~BAJA: un token
  con la habilidad `*` pasa `abilities:terreno`~~ (`c17d494`).
- ~~Escalada por `RolePolicy` de Shield y `registrado_por_user_id` editable~~ (`c2ce172`, `bee84f9`), y
  sus cabos: ~~acciones masivas de roles~~ (`4e8c6a9`) y ~~crear un procedimiento cae por `folio`~~
  (`1f2f181`).
- ~~Audio de terreno en claro en el disco `privado`~~ (`76b5c71`; queda lo de producción, arriba).
- ~~Backlog: ítem 14 asignar con un clic~~ (`2fc8196`, `0a13bc4`), ~~:105 semáforo de carga~~ (`6060ab6`,
  `ebb3c0e`), ~~:161 SLA propio y protocolo~~ (`94803fb`, `383f83d`, `0a13bc4`), ~~#19 plantillas de
  cierre, panel y sala~~ (`b5b889a`, `b11bb03`, `155582b`), ~~#17 traspaso de turno~~ (`1e9b08e`,
  `71d8f49`), ~~#16 sin señal y detenida, servidor y sala~~ (`672d467`, `bb990ab`, `7ae05cf`, `961620a`,
  `7f4943e`), ~~:95 modo noche~~ (`0cc162e`, salvo los sonidos), ~~:93 vista muro~~ (`24eebf8`), ~~:110
  Mi turno~~ (`b43b5ce`), ~~:115 y :118 «Cómo llegar» y cola visible~~ (`decd193`, `3a6b6bd`), ~~:147
  preguntas frecuentes~~ (`ddcdc48`, salvo el contenido), ~~:156 gestión de flota~~ (`335c668`), ~~:167
  prueba de carga de Reverb~~ (`ea2e7cf`) y ~~checklist de salida~~ (`68d01dd`).
- ~~Revisión final de la rama, 2026-09-28~~: vista muro con `SalaData` completa (`a8e8ac1`), FK de
  `notas_de_novedades` que bloqueaba el ARCOP (`4c2a496`), CHANGELOG contradictorio del cruce comunal
  (`55a1910`), comentario del cifrado del audio (`7cca7b8`) y `.gitignore` (`7fcfd5f`).
- ~~Revisión de la tanda~~: tipo `UmbralesCarga` escrito a mano (`721419a`), plantilla sin filtro por tipo
  (`7135b0b`), comentario falso en la migración de novedades (`2f98b57`) y candado de escape del
  comentario del vecino (`a407f24`).
- ~~Accesibilidad medida en navegador~~: sala (`2380dec`, `51fbe3a`, `591cf59`, `6bf2163`, `973366c`,
  `f3d4b5c`, `6a6207f`), `Marco` de la consola (`327a6d8`), reflujo y escudos del sitio público
  (`2491fcc`, `d73d865`), axe en las páginas públicas (`cf969a3`), selectores con buscador y fechas del
  panel (`8add4c0`, `e575fa1`, `1b3b657`).
- ~~Contaminación de hosts de confianza entre tests~~ (`9de0603`, `21ae9ba`: el `tearDown` de
  `tests/TestCase.php` lo limpia para los ocho tests «en producción» que no lo hacían), ~~CI de `vision`
  sin las dependencias del servicio~~ (`039598a`), ~~permiso del widget mal nombrado en el spec de
  flota~~ (`141a1a5`), ~~contrato del sondeo del vecino~~ (`9eea481`), ~~N+1 de `incidente_id` en la
  sala~~ (`ccea8b7`) y ~~voseo en la ayuda de plantillas y el mapa del panel~~ (`2f2eee7`, `9a0bd8c`).

## Ingreso con huella en la app de terreno (2026-11-25): implementado y APAGADO

> **Estado al 2026-11-30:** `ingreso-con-huella` figura **encendido** en producción (tabla `features`,
> verificado 2026-11-30). Las pruebas en teléfono real de abajo no constan hechas en este documento (**sin
> verificar**).

- **Prueba en teléfono real**, antes de encender (nada de esto corre en la JVM ni en el emulador): activar y entrar en
  un teléfono con StrongBox y en uno sin él; agregar una huella al teléfono y comprobar que la app pide volver a
  activarla; cancelar el diálogo al activar y al entrar; bloquear el sensor con lecturas malas; Android 9, 10 y 11 o
  posterior. Con el APK **firmado** de la release: el de depuración no puede inscribir, por diseño.
- **Lista de revocación de atestaciones de Google** (`https://android.googleapis.com/attestation/status`): el servidor
  no la consulta. Para sumarla, una copia descargada por una tarea agendada, nunca una consulta durante la petición.
