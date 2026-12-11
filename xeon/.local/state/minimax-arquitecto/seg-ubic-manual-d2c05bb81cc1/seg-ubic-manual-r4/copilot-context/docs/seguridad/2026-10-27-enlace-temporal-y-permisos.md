# Por qué el enlace temporal firmado está en develop, qué protege y qué no

**Fecha:** 27 de octubre de 2026. **Actualizado:** 29 de octubre de 2026.
**Rama de este trabajo:** `feature/enlace-temporal-firma-produccion` (PR #226, hacia `develop`).
**Antecedente:** el PR #225 (`feature/enlace-temporal-permisos-icono`) ya está en `develop` y trajo el enlace
temporal firmado y los permisos de runtime. Este documento explica ese cambio, la corrección que hace el PR #226
y qué no resuelve.

## El encargo

El pedido fue, en una sola línea: «tener a los dispositivos sincronizados en un sistema y con un
enlace temporal se le daba la descargar y luego el sistema se actualizaba la apk y mandaba una
alerta a los que tiene la apk de que hay actualizaciones, había que cambiar el icono de la apk y
arreglar que pida todos los permisos necesarios antes».

Son cuatro cosas, y las cuatro son el mismo encargo:

1. Los dispositivos consultan la versión vigente al servidor municipal.
2. La descarga del APK va por un **enlace temporal** que caduca.
3. Cuando hay versión nueva, la flota recibe un **aviso en vivo**.
4. El APK lleva el **ícono oficial**, y la app **pide sus permisos antes** del turno.

El plan sellado de la rama del PR #225 atacaba el punto 4, porque cubría sólo la corrección de los permisos de
runtime. El enlace temporal firmado y el arreglo de su firma quedaron en esa misma rama porque dependen uno del
otro. Los puntos 1 a 3 ya estaban implementados en el PR #225 (commits `044d148f` y `9d13cc13`) y son la mitad
del encargo.

## El enlace temporal, tal como estaba, no existía en producción

La firma se implementó bien —cubre ruta, `version_code` y expiración; quitarle el `expires` no
alarga la ventana porque entra en el HMAC; la expiración se evalúa en el servidor—. Pero
**estaba apagada**, por dos motivos medidos contra producción el 27 de octubre de 2026:

```
GET /api/terreno/descarga/10303                                  -> 200 (8 045 143 bytes)
GET /api/terreno/descarga/10303?signature=aaa&expires=9999999999  -> 200 (el APK entero)
GET /api/terreno/version -> "url": ".../descarga/10303"           (SIN firma)
```

- `VersionTerrenoController::generarUrlDescarga()` devuelve `terreno_version_url` si no está
  vacía, **sin firmarla**; y esa variable la poblaba el propio workflow de sincronización del VPS.
- `TERRENO_DESCARGA_EXIGIR_FIRMA` estaba en `false`.
- `esPeticionLocal()` daba por local cualquier IP privada según `$request->ip()`, que con los
  proxies de confianza por omisión es el `X-Forwarded-For` que manda el cliente: con
  `X-Forwarded-For: 10.0.0.1` la descarga sin firma se servía **y** se evadía el
  `throttle:30,1`, cuya llave es la IP.

O sea: el «enlace temporal» era nominal y el APK de producción era descargable por cualquiera,
para siempre. Eso no es un detalle de implementación: es el requisito del usuario sin cumplir.

## Qué trajo el PR #225

Estos son los cambios de ese PR. El PR #226 corrige algunos de ellos, y la tabla de más abajo dice cuáles.

- `a5b040c0`: con la firma exigida, **toda** descarga sin firma se rechaza, sin excepción por IP
  (la excepción se eliminó, no se acotó: decidir «local» por una IP controlable es un bypass).
  La cabecera quedó en `private, no-cache`; el PR #226 la cambia (ver «Cabecera»).
- `43563c1f`: el workflow deja `TERRENO_VERSION_URL` vacía (así el endpoint emite el enlace
  firmado), exige la firma, valida la etiqueta y el `version_code` antes de tocar el `.env` de
  producción, y toma la huella del resumen publicado en la release en vez de certificar lo que
  él mismo bajó.
- `91fd4b44`: la verificación descarga una sola vez.
- `2a4235e8`: la URL firmada no se imprime ni queda en la lista de procesos: es una credencial
  de un tiempo.
- `35c4d8a2`, `273f7eea`, `aeac849c`, `353a2ff1`, `90ccf8c7`: comentarios y documentación que
  dejaron de mentir, y el runbook de publicación.

## Por qué no se separan en otra rama

- Los commits de seguridad **dependen** del enlace temporal: sin exigir la firma, el enlace no
  caduca; sin el enlace firmado, exigir la firma rompe la actualización. Separarlos deja el
  sistema en un estado intermedio donde o bien el APK es público, o bien la flota no puede
  actualizar.
- La carpeta `storage/app/apks` dentro del volumen Docker de la app ya estaba en `develop` antes de
  esta rama: sin ella, la descarga daba 404 en producción.
- Los permisos de runtime y el enlace temporal son la misma cadena: el diálogo nativo de permisos
  congelaba el WebView y con él la cola del teléfono, que es justo lo que vacía el APK que se acaba
  de descargar.

## Qué protege y qué no

### Qué protege

- **El enlace caduca.** El enlace firmado vence a los 60 minutos por omisión
  (`TERRENO_VERSION_MINUTOS_EXPIRACION`). Uno vencido responde 410 y uno mal firmado 403.
- **Se cerró la excepción por IP privada.** La IP de una petición la decide quien llama, así que
  «viene de la red local» no prueba nada. Con la firma exigida, toda descarga sin firma se rechaza.
- **En producción la firma se exige por omisión.** Ya no depende de que la variable esté en el
  `.env` (ver H2).

### Qué NO protege: no es control de acceso

`GET /api/terreno/version` es público (con límite de peticiones por IP) y devuelve una URL firmada
vigente a quien la pida. La firma garantiza que el enlace caduca y que nadie lo fabrica sin la clave
del servidor, pero **no dice quién lo pide**: cualquiera que consulte ese endpoint obtiene un enlace
válido durante su vigencia y puede bajar el APK.

Por eso el enlace firmado **no** hace privado el APK. Para eso habría que autenticar la emisión de la
URL o atarla al dispositivo. Esa decisión (H1) se tomó después, en [la spec del APK solo para inscritos](../superpowers/specs/2026-10-29-apk-solo-inscritos-design.md): la app baja el APK con la sesión del patrullero por `GET /api/terreno/apk/{v}` y, en la fase 2, `/version` deja de publicar la URL firmada y la descarga pública se cierra. Este PR no la tomaba.

### Hallazgos H2 a H6 de la auditoría del 29 de octubre

| Hallazgo | Qué pasaba | Cómo queda |
|---|---|---|
| **H2**: la firma se apagaba sola en cada despliegue | `TERRENO_DESCARGA_EXIGIR_FIRMA` valía `false` por omisión. El despliegue reescribía el `.env` desde `secretos-graneros`, que no trae variables `TERRENO_*`, y el `config:cache` tomaba el `false`. | En producción la firma se exige aunque falte la variable: el valor por omisión es `APP_ENV === 'production'` (`config/despacho.php`). Fuera de producción sigue apagada por omisión, y para apagarla en producción hay que ponerla en `false` a propósito. El despliegue además conserva las `TERRENO_*` del `.env` anterior cuando el repo de secretos no las trae. |
| **H3**: el workflow avisaba antes de verificar | `sincronizar-apk-vps.yml` avisaba a la flota (`terreno:avisar-actualizacion`) y después verificaba contra `127.0.0.1` sin las cabeceras del proxy. La URL firmada salía con host de loopback, y su 200 no probaba que la URL pública validara la firma. | El workflow verifica primero y avisa después. La verificación pide la versión y la descarga al puerto local con `Host`, `X-Forwarded-Host` y `X-Forwarded-Proto: https`, usando el host de `APP_URL`, así que Laravel valida la firma contra la URL pública. Exige 200 con firma y 403 sin ella. Si la verificación falla, la flota no recibe aviso. |
| **H4**: una URL explícita se saltaba la firma | Con `TERRENO_VERSION_URL` declarada, `generarUrlDescarga()` la devolvía tal cual, aunque la firma estuviera exigida. | Con la firma exigida, la URL explícita se ignora y el endpoint entrega una firmada. Sólo se respeta cuando la firma no está exigida. |
| **H5**: el token de GitHub iba en argv | El `GITHUB_TOKEN` viajaba en `-H "Authorization: Bearer …"` de curl, visible en `ps` del runner self-hosted. | El token va por stdin (`curl --config -`) y no aparece en los argumentos del proceso. |
| **H6**: `$` aceptaba un salto de línea final | El patrón de versión era `/^\d{5,9}$/`, así que `/api/terreno/descarga/10302%0A` pasaba la validación. | El patrón usa `\z`: sólo se aceptan de cinco a nueve dígitos, sin nada al final. |
| **Cabecera** (sin código de hallazgo) | La descarga respondía `private, no-cache`. Para una URL que funciona como credencial temporal, un caché no debe guardar la respuesta. | La descarga responde `private, no-store`: ni el navegador ni un proxy guardan el APK. |

Candados de estos cambios: `tests/Unit/FirmaDeDescargaPorDefectoTest.php`,
`tests/Unit/WorkflowSincronizarApkTest.php`, `tests/Unit/WorkflowDeDespliegueTest.php`,
`tests/Feature/Api/VersionTerrenoTest.php` y `tests/Feature/Api/DescargaApkTerrenoTest.php`.

## Lo que sí queda pendiente, y no en estos PR

Un barrido de todo `/home/cesar/Dev` confirmó que este bypass era único (ningún otro repo
funciona «local» por una IP controlable), pero su **causa raíz** está propagada:
`config/proxies.php` con los rangos privados en la lista de proxies de confianza, en doce repos
municipales y en `personal/hefesto-scaffold`, que siembra el defecto en cada proyecto Hefesto
nuevo. Endurecer eso es una tarea aparte, y empieza por el scaffold.

La decisión de producto H1 (si el APK debe ser privado y quién puede pedir la URL firmada) quedó resuelta en
[la spec del APK solo para inscritos](../superpowers/specs/2026-10-29-apk-solo-inscritos-design.md): solo lo baja un
teléfono inscrito, con la sesión del patrullero, en dos fases. Mientras dure la fase 1, el enlace firmado sigue sin
presentarse como control de acceso.
