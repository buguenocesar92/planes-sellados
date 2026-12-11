# Runbook — `TERRENO_VERSION_MINIMA` en `seguridad-graneros`

**Fecha:** 2026-12-05 · **Isla:** `app-seguridad` (VPS AncondaWeb, `ssh graneros`) · **Repo:** `muni-graneros/seguridad-graneros`
**Alcance:** cambiar la variable que decide a qué `versionCode` la API de terreno acepta.
**Este runbook NO ejecuta el cambio.** Todo lo que sigue está verificado en lectura; el cambio queda a decisión de César.

---

## 1. Estado verificado (2026-12-05)

Verificado por mí, en lectura, contra la isla y contra `origin/main` del repo.

| Dato | Valor | Cómo se verificó |
|---|---|---|
| Versión que sirve el servidor | `10313` (1.3.13) | `GET https://seguridad.municipalidadgraneros.cl/api/terreno/version` → `{"disponible":true,"version":{"version_code":10313,"version_name":"1.3.13",…"obligatoria":false}}` |
| `TERRENO_VERSION_MINIMA` efectiva | **0** (apagada) | `php artisan tinker` en la isla: `config("despacho.terreno_version_minima")` → `0` |
| Dónde está el `0` | **La variable NO está escrita** en `/srv/app-seguridad/repo/.env`. Sale del valor por omisión de `config/despacho.php:121` | `grep` de los nombres `TERRENO_*` en el `.env` de la isla (salen `VIGENTE`, `NOMBRE`, `SHA256`, `TAMANO`, `URL` y `TERRENO_DESCARGA_EXIGIR_FIRMA`; **no** `MINIMA` ni `DESCARGA_SOLO_INSCRITOS`) |
| `terreno_version_vigente` | `10313` | tinker en la isla |
| `terreno_descarga_solo_inscritos` | `false` (fase 1) | tinker en la isla: se deriva de la mínima (`config/despacho.php:221`) |
| `terreno_descarga_exigir_firma` | `true` | tinker en la isla |
| Contenedores | `app-frankenphp`, `worker`, `worker-lento`, `reverb`, `mariadb`, `redis`, `osrm`, `vision`, `transcriptor` — todos `healthy` | `docker ps` en la isla |
| Docker de la isla | **rootless**, usuario `app-seguridad` (uid 1008), socket `/run/user/1008/docker.sock` | `ls -la /run/user/1008/`, `.bashrc.d-docker` |
| Token de terreno | vive 30 días (`SANCTUM_EXPIRACION_MINUTOS=43200`) | `.env` cifrado de la isla, descifrado en lectura |

**Lo que NO verifiqué (importante):** la versión que tiene **hoy** cada teléfono de la flota. La tabla `dispositivos_de_terreno` del servidor **no sirve como censo**: a la fecha tiene **2 filas** (una con `version_de_la_app` nula y una con `10311`), porque esa versión se escribe **solo al iniciar sesión** (`app/Support/Terreno/TelefonosDeTerreno.php:161`, desde `TokenTerrenoController.php:197`). El censo real está en el **panel del catálogo** (`dispositivos-graneros`, columna «Versión» = `dispositivos.version_code`), que se consulta por VPN. Tampoco verifiqué si el APK 1.3.13 se compiló con la variable de repo `CATALOGO_TERRENO` (de eso depende que un teléfono rezagado pueda actualizarse por el catálogo externo).

---

## 2. Qué pasa exactamente cuando un teléfono con versión anterior llama a la API

### 2.1 El mecanismo

`app/Http/Middleware/ExigirVersionMinimaDeTerreno.php`:

- `:29` — la app manda su `versionCode` en la cabecera **`X-Terreno-Version`** (la hornea el build del APK).
- `:36-49` — `handle()`: lee `config('despacho.terreno_version_minima')`. Si es `<= 0` deja pasar. Si la ruta es `api.patrullero.panico` (`:31`) deja pasar **siempre**. Si no, compara la cabecera con la mínima y, si es menor, responde **426**.
- `:52-59` — `versionDeclarada()`: lo que no sea un entero de 1 a 9 dígitos cuenta como `0`. Un APK que no manda la cabecera = versión `0` → bloqueado en cuanto la mínima sea `>= 1`.
- El middleware va **antes de `auth:sanctum`** (`bootstrap/app.php:260-263`, `prependToPriorityList(before: AuthenticatesRequests::class)`). A propósito: un 401 haría que la app borre su token y dijera «venció la sesión», cuando lo que tiene que hacer es **actualizarse**.

### 2.2 Los endpoints que quedan bloqueados (426)

Todo lo que lleva `ExigirVersionMinimaDeTerreno` en `routes/api.php`:

| Ruta | `routes/api.php` | Efecto con versión vieja |
|---|---|---|
| `POST /api/terreno/token` (ingreso) | `:66-68` | **426 — no puede iniciar sesión** |
| `POST /api/terreno/token/verificar` (2.º factor) | `:79-81` | 426 |
| `POST /api/terreno/token/reenviar` | `:83-85` | 426 |
| `POST /api/terreno/huella/…` (ingreso con huella) | `:96-103` | 426 |
| `GET/POST /api/patrullero/*` (turno, disponibilidad, **procedimientos**, infracciones, fotos, audios, checklist, cierre de turno) | `:186`, `:204`, `:212`, `:319` | 426 |
| `POST /api/patrullero/panico` | `:219` | **NUNCA 426** (ruta exenta) |

### 2.3 Los que NO quedan bloqueados

| Ruta | `routes/api.php` | Nota |
|---|---|---|
| `GET /api/terreno/version` | `:119-121` | Pública, **sin** el middleware: es la ruta que consulta justo la app bloqueada |
| `GET /api/terreno/descarga/{version_code}` | `:142-144` | Pública; **en fase 2 responde 403** (ver §4.2) |
| `GET /api/terreno/apk/{version_code}` | `:152-154` | **Sin** versión mínima y **sin** turno: requiere token + rol `patrullero` + habilidad `terreno` |
| `POST /api/patrullero/panico` | `:219` | Exenta por nombre de ruta |

### 2.4 El cuerpo de la respuesta 426

`ExigirVersionMinimaDeTerreno::respuestaDeActualizar()` (`:63-86`), HTTP **426 Upgrade Required**:

```json
{
  "message": "Esta versión de la app ya no se acepta. Actualiza la app de terreno para seguir trabajando.",
  "requisito": "version_minima",
  "version_minima": 10313,
  "url_actualizacion": "https://seguridad.municipalidadgraneros.cl/api/terreno/version"
}
```

Si el bloqueo fuera por **capacidad** y no por versión mínima (segundo factor, identificador de instalación, geocerca, huella), el `message` cambia y aparecen `version_requerida` y `requisito` con el nombre de la capacidad (`app/Support/Terreno/CapacidadDeLaApp.php`). Ese camino es el **blando**; el de la mínima es el **duro**.

> El cliente **no lee** `requisito`, `version_minima`, `version_requerida` ni `url_actualizacion`: sólo usa `message`. Siempre busca la versión por su cuenta contra `/api/terreno/version`.

### 2.5 Qué ve el patrullero en la app

- La app detecta el 426 **por código de estado** (no por cabecera), en cuatro puntos de `resources/app-terreno/api.js` (`ingresar()` `:393`, `pedirSinToken()` `:430`, `pedirDeHuella()` `:565`, `pedir()` `:813`). Cada uno llama `avisarVersionBloqueada()`.
- Eso enciende un **diálogo modal bloqueante**: título **«Hay que actualizar la app»** y el texto **«La central ya no acepta la versión que tiene este teléfono. Actualice ahora para seguir trabajando.»**, con el botón **«Actualizar ahora»** (`resources/app-terreno/ui/AvisoDeActualizacion.tsx:86-136`). El fondo queda `inert`: **el patrullero no puede trabajar, solo actualizar y pulsar pánico**.
- **El token NO se borra**: `olvidarToken()` solo corre ante un 401 (`api.js:557`, `:802`), nunca ante un 426. No hay logout.
- **La cola NO se descarta**: `resources/app-terreno/reintentos.js:38-42` trata el 426 como reintentable; lo que se encoló se manda cuando el teléfono se actualiza. Ojo: **los APK anteriores a la Fase 0 no mandaban la cabecera y su cola descartaba lo que recibía 426** — para esos, la regla de la flota al día es dura.
- El **pánico siempre sale**: la ruta está exenta en el servidor y en la cola el pánico va a la cabeza.
- La app **se autoactualiza, no hay tienda**: `resources/app-terreno/catalogo.ts:471-523` intenta **primero** `{base}/api/terreno/apk/{version_code}` **con el token de la sesión** y, si no puede, el enlace firmado `url`. Android cierra la app al instalar y no la reabre (comportamiento de `PackageInstaller`, documentado en `docs/DESPLIEGUE.md`).

---

## 3. Dónde vive la variable (esto es lo importante)

> **El `.env` de la isla se REGENERA en cada despliegue.** La fuente de verdad es `secretos-graneros/seguridad/produccion.enc.env` (SOPS + age). `imagen.yml`, paso **«Materializar los secretos de producción»** (`:358-424`), hace `git fetch` + `reset --hard origin/HEAD` del repo de secretos y corre `bin/materializar.sh seguridad <RUTA_DESPLIEGUE>`, que **reescribe `.env`, `.env.host` y `secretos-runtime/*`** a partir del archivo cifrado.

Verificado en el repo:

- `secretos-graneros/seguridad/produccion.enc.env` **hoy no trae ninguna variable `TERRENO_*`** (descifré la lista de nombres en lectura: no aparece `TERRENO_VERSION_MINIMA`, ni `TERRENO_VERSION_VIGENTE`, ni `TERRENO_DESCARGA_SOLO_INSCRITOS`).
- Las `TERRENO_VERSION_*` las escribe **`sincronizar-apk-vps.yml`** con `sed` sobre el `.env` **del servidor** (`.github/workflows/sincronizar-apk-vps.yml:279-304`).
- Para que el despliegue no borre esas variables, `imagen.yml` las **guarda antes** de materializar y las **repone después** —*«salvo las que el repo de secretos traiga (esas mandan)»* (`:395-424`). O sea: **lo que esté en el repo de secretos manda sobre lo que hay en el servidor.**

**Consecuencia práctica:** un cambio hecho **a mano** en el `.env` de la isla no se pierde en el siguiente despliegue (la lógica de reposición lo conserva), pero **deja dos fuentes de verdad** y el repo de secretos queda mintiendo. La forma correcta es **cambiar el archivo cifrado** y, si se quiere el efecto inmediato sin esperar un despliegue, aplicarlo además en la isla.

---

## 4. La decisión (es de César)

### 4.1 El valor recomendado: `10313`

**`TERRENO_VERSION_MINIMA=10313`** — el `versionCode` de la 1.3.13, la versión que hoy sirve el servidor.

Criterio (el del repo, `config/despacho.php:112-119` y `docs/DESPLIEGUE.md` §«Versión mínima de la app de terreno (426)»): *«Se sube SOLO cuando toda la flota tiene esa versión o más»*. 10313 es el número que hoy ofrece el servidor; un teléfono que no lo tenga no puede volver a él por su cuenta si además está bloqueado.

**Trampa dura: la mínima NO puede ser mayor que la vigente.** `ApkDeTerreno::problemaDeConfiguracion()` (`app/Support/Terreno/ApkDeTerreno.php:31-45`) devuelve `minima-sobre-vigente` cuando `$minima > $vigente`, y `GET /api/terreno/version` pasa a responder `{"disponible":false,"motivo":"configuracion-incompleta"}`: **la app no encuentra nada que instalar y el teléfono queda bloqueado sin salida**. Con `10313` y vigente `10313` no hay problema (la condición es `>`).

### 4.2 El efecto colateral que hay que decidir con la mínima: fase 1 → fase 2

`config/despacho.php:221-231`:

```php
'terreno_descarga_solo_inscritos' => (static function (): bool {
    $porDefecto = VariableDeEntorno::entero(env('TERRENO_VERSION_MINIMA'), 0) >= ApkDeTerreno::PRIMERA_VERSION_CON_DESCARGA_AUTENTICADA; // 10305
    $valor = env('TERRENO_DESCARGA_SOLO_INSCRITOS');
    if ($valor === null || (is_string($valor) && trim($valor) === '')) { return $porDefecto; }
    return filter_var($valor, FILTER_VALIDATE_BOOL, FILTER_NULL_ON_FAILURE) ?? $porDefecto;
})(),
```

**Con la mínima en 10313 la fase 2 se activa sola** (la variable no está escrita hoy, así que manda el defecto derivado de la mínima). Efectos:

| | Fase 1 (hoy) | Fase 2 (automática con 10313) |
|---|---|---|
| `GET /api/terreno/version` | publica `url` firmada | **no publica `url`** |
| `GET /api/terreno/descarga/{v}` | sirve el APK con el enlace firmado | **403 siempre** (firma o no) |
| `GET /api/terreno/apk/{v}` | activo (token) | activo (token) |
| Teléfono rezagado **con** sesión viva | se actualiza por el enlace firmado | se actualiza por la ruta autenticada |
| Teléfono rezagado **sin** sesión viva | se actualiza por el enlace firmado | **no se actualiza solo**: catálogo externo o reinstalación manual |

**Quién queda atrapado en fase 2:** el teléfono que (a) está bajo la mínima, (b) **no tiene token vivo** (no ingresa hace 30 días, o nunca ingresó — o sea, el caso de un teléfono reactivado) y (c) no está inscrito en el catálogo externo. Para ese, el único rescate es la reinstalación manual por VPN (`docs/DESPLIEGUE.md`, §«Rescate en la fase 2»).

### 4.3 Plazo de gracia: no existe como tal, pero hay un sustituto

El middleware es un **umbral duro**: no hay fecha, ni «aviso previo», ni «días de tolerancia». Los tres sustitutos reales son:

1. **Bajar la mínima** (o dejarla en 0) hasta que la flota esté al día → es el «plazo de gracia» de facto.
2. **Capabilities** (`CapacidadDeLaApp`): el servidor puede exigirle a la app una capacidad concreta y decir en el 426 *qué* falta y *a qué versión* actualizar (`exigir_segundo_factor`, `exigir_geocerca`, `exigir_identificador_de_instalacion`, `exigir_ingreso_con_huella`, `exigir_huella_con_geocerca`). Es un bloqueo blando, con mensaje útil. Para forzar **la 1.3.13 en sí** no sirve: la mínima es el único mecanismo.
3. **Mantener la fase 1** escribiendo `TERRENO_DESCARGA_SOLO_INSCRITOS=false` explícitamente: el enlace firmado sigue publicado, así que **cualquier** teléfono rezagado —con o sin token— se actualiza solo. Es la red de seguridad que hoy existe.

### 4.4 Recomendación

**Opción A — con red de seguridad (recomendada):**

```
TERRENO_VERSION_MINIMA=10313
TERRENO_DESCARGA_SOLO_INSCRITOS=false
```

Es decir: se sube la mínima a la versión vigente **y se deja explícita la fase 1**, para que todo teléfono rezagado (tenga o no token) se actualice solo por el enlace firmado. Cuando el censo confirme la flota al día, se cambia a `TERRENO_DESCARGA_SOLO_INSCRITOS=true` (fase 2) y se cierra la descarga pública. Rollback de esa segunda parte: volver a `false` (o borrar la línea, que reabre la vía pública mientras la mínima siga < 10305… ojo: con la mínima en 10313, borrar la línea vuelve a fase 2).

**Opción B — sin red:** `TERRENO_VERSION_MINIMA=10313` y nada más (fase 2 automática). Solo con la flota **confirmada** al día y con un plan de rescate por VPN para los rezagados.

**Precondición de la opción B (y deseable en la A):** confirmar en el panel del catálogo, por VPN, que **ningún** teléfono con `version_code < 10313` sigue registrado, y confirmarlo con el supervisor de turno. La tabla del servidor no sirve (2 filas, y con la versión del **último ingreso**).

### 4.5 El momento

- **Fuera del cambio de turno**, como manda el repo (`docs/DESPLIEGUE.md`, §«Versión mínima de la app de terreno (426)», paso 2). En el cambio de turno la patrulla está cerrando turno, subiendo evidencia y cerrando procedimientos: un 426 en ese minuto deja ese trabajo sin poder salir y al patrullero encerrado en el modal, en plena calle.
- **No el mismo día en que se publicó la 1.3.13.** La app consulta el catálogo cada 6 h y el aviso por Reverb salió al publicar; hay que darle al menos **un ciclo de turno completo** para que la flota se actualice sola. Lo natural: al día siguiente de la publicación, en la primera hora de turno (los teléfonos están en la base, con señal, y el patrolero puede actualizar en cualquier momento).
- **Con alguien mirando**: la sala (`/consola/sala`) abierta y el supervisor de turno avisado. Si un 426 sale mal, se sube (rollback) o se llama a informática; no se improvisa con la flota en la calle.
- Si se elige la **opción A**, el plazo de gracia es de **7 a 10 días** desde el cambio, y al final se cierra la fase 2.

---

## 5. Procedimiento (comandos literales)

> Todo lo de esta sección se ejecuta **a mano y con criterio**. Este runbook no lo ejecuta.

### 5.0 Antes de tocar nada

```bash
# Census: en el panel del catálogo (dispositivos-graneros), por VPN,
# listado de dispositivos -> columna "Versión". Ningún teléfono debe estar bajo 10313.
```

### 5.1 Paso durable — el repo de secretos (FUENTE DE VERDAD)

En tu máquina, con la llave age presente (`~/.config/sops/age/keys.txt`):

```bash
cd ~/Dev/muni/secretos-graneros

# Abrir el archivo cifrado (SOPS + age). Es la forma documentada en su README.
sops edit seguridad/produccion.enc.env
```

Agregar (al final del bloque de terreno, o donde quede prolijo):

```
# ── App de terreno ─────────────────────────────────────────────
# VersionCode mínimo que acepta la API de terreno (1.3.13 = 10313).
# Por debajo responde 426; el pánico nunca. Ver docs/DESPLIEGUE.md.
TERRENO_VERSION_MINIMA=10313
# Fase 2 del APK solo para inscritos. false explícito deja abierta la
# descarga por enlace firmado (fase 1) mientras haya teléfonos rezagados.
TERRENO_DESCARGA_SOLO_INSCRITOS=false
```

Luego:

```bash
cd ~/Dev/muni/secretos-graneros
git add seguridad/produccion.enc.env
git commit -m "seguridad: version minima de la app de terreno en 10313"
git push
```

El `push` **no** cambia nada en producción por sí solo: el valor llega al servidor en el **próximo despliegue** (el paso «Materializar los secretos de producción» de `imagen.yml`). Si se quiere que el cambio entre **sin desplegar**, se aplica además el paso 5.2.

> **Ojo:** al desplegar, `imagen.yml` repone las `TERRENO_*` del `.env` viejo **sólo si el repo de secretos no trae esa clave**. Como este runbook la mete en el repo de secretos, **manda el valor del repo** — que es lo que se quiere.

### 5.2 Paso inmediato — la isla (para no esperar el despliegue)

El Docker de la isla es **rootless** y corre como el usuario `app-seguridad` (uid 1008). Conectarse por VPN:

```bash
ssh graneros

# El alias `graneros` está en ~/.ssh/config.d/graneros.conf (root@172.16.87.10, sólo VPN).

sudo -iu app-seguridad
# (el login shell carga /srv/app-seguridad/.bashrc.d-docker, que ya exporta
#  DOCKER_HOST=unix:///run/user/1008/docker.sock y XDG_RUNTIME_DIR=/run/user/1008)

cd /srv/app-seguridad/repo
PC="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"
```

**a) Respaldar el `.env` y escribir la variable.**

```bash
# Respaldo con fecha (conserva dueño y permisos).
cp -p .env ".env.antes-minima-$(date +%Y%m%d%H%M%S)"

# Escribir la variable. El archivo NO la tiene hoy: se agrega al final.
# (Si ya existiera, reemplazar la línea con sed -i "^TERRENO_VERSION_MINIMA=.*")
cat >> .env <<'EOF'

# VersionCode mínimo de la app de terreno (1.3.13). Subido a mano el 2026-12-05;
# la fuente de verdad es secretos-graneros/seguridad/produccion.enc.env.
TERRENO_VERSION_MINIMA=10313
TERRENO_DESCARGA_SOLO_INSCRITOS=false
EOF

# Comprobar que quedó escrita (sin imprimir secretos):
grep -nE '^(TERRENO_VERSION_MINIMA|TERRENO_DESCARGA_SOLO_INSCRITOS)=' .env
```

> Se usa `cat >>` y no `sed -i` a propósito: `sed -i` reescribe el archivo con otro inode y puede dejar el `.env` (que es `600` y lo lee el entrypoint) con otro dueño o permisos. El `cat >` que usa el propio rollback de `sincronizar-apk-vps.yml:526-532` conserva inode, dueño y permisos.

**b) Copiar el `.env` al contenedor en marcha.** En producción el compose monta `./.env` en `/app/.env.host:ro` y el entrypoint lo copia a `/app/.env` **al arrancar** (`docker-compose.prod.yml`, servicio `app`). Con el contenedor ya arriba, hay que copiarlo a mano:

```bash
APP_CID="$($PC ps -q app)"
echo "app: $APP_CID"

docker cp .env "${APP_CID}:/app/.env"
docker exec -u 0 "$APP_CID" chown www-data:www-data /app/.env
docker exec -u 0 "$APP_CID" chmod 600 /app/.env
```

**c) Recargar configuración y Octane (los dos, en este orden).**

```bash
$PC exec -T --user www-data \
  -e TERRENO_VERSION_MINIMA=10313 \
  -e TERRENO_DESCARGA_SOLO_INSCRITOS=false \
  app php artisan config:cache

$PC exec -T --user www-data app php artisan octane:reload
```

- **`config:cache`** reescribe `bootstrap/cache/config.php` desde el entorno: es lo que de verdad corre. Sin esto, el cambio no existe.
- **`octane:reload`** reinicia los workers de Octane para que lean la caché nueva. Con el cambio sólo en el `.env` y sin `config:cache`, `octane:reload` no sirve de nada.
- **No hace falta** `route:cache` (no cambiaron rutas) ni `view:cache`.
- **El contenedor `worker` no se toca**: ningún comando programado lee la mínima (`routes/console.php` — lo más cercano es `terreno:purgar-telefonos`, que lee otra variable). Si se quisiera, `docker compose up -d --force-recreate app` rehace el `config:cache` solo, porque el entrypoint cachea la configuración en cada arranque (`docker/docker-entrypoint.prod.sh`).

**d) Avisar a la flota (opcional, recomendado).** El aviso por Reverb con `obligatoria: true` hace que el banner de la app pase a mandatorio:

```bash
$PC exec -T --user www-data app php artisan terreno:avisar-actualizacion
```

(Falla con «No hay versión vigente configurada» si `TERRENO_VERSION_VIGENTE` quedó en 0: no tocar esa variable.)

---

## 6. Verificación

### 6.1 La configuración cacheada (lo que de verdad corre)

```bash
$PC exec -T --user www-data app php artisan tinker --execute='echo "minima=".config("despacho.terreno_version_minima")."  vigente=".config("despacho.terreno_version_vigente")."  solo_inscritos=".var_export(config("despacho.terreno_descarga_solo_inscritos"),true)."\n";'
```

**Esperado:** `minima=10313  vigente=10313  solo_inscritos=false` (o `true` si se eligió fase 2).

### 6.2 La fase de la descarga

```bash
$PC exec -T --user www-data app php artisan terreno:verificar-apk 10313
```

**Esperado:** `FASE=1` con la opción A (fase 1 explícita) o `FASE=2` con la opción B.
Si el `config:cache` no tomó el `.env`, esta herramienta **no** va a imprimir `FASE=` — ese es el indicador de que el `.env` no se aplicó.

### 6.3 Desde fuera (lo que ve el teléfono)

```bash
A='Accept: application/json'

# 1) La versión publicada: ahora debe decir obligatoria=true
curl -s https://seguridad.municipalidadgraneros.cl/api/terreno/version | jq '{disponible, version: (.version | del(.url))}'
#   esperado: "obligatoria": true
#   fase 1: además viene la clave "url" (enlace firmado) — fase 2: NO viene

# 2) Un teléfono VIEJO debe recibir 426 (con la cabecera de versión)
curl -s -o /dev/null -w '%{http_code}\n' -H "$A" -H 'X-Terreno-Version: 10311' \
  https://seguridad.municipalidadgraneros.cl/api/patrullero/turno
#   esperado: 426        (hoy, con la mínima en 0, esto responde 401)

# 3) Un teléfono AL DÍA NO debe recibir 426
curl -s -o /dev/null -w '%{http_code}\n' -H "$A" -H 'X-Terreno-Version: 10313' \
  https://seguridad.municipalidadgraneros.cl/api/patrullero/turno
#   esperado: 401 (falta el token), o sea: NO es 426

# 4) El cuerpo del 426, para ver el mensaje que verá el patrullero
curl -s -H "$A" -H 'X-Terreno-Version: 10311' \
  https://seguridad.municipalidadgraneros.cl/api/patrullero/turno | jq
#   esperado: message "Esta versión de la app ya no se acepta…", version_minima 10313

# 5) El ingreso de un teléfono viejo también debe dar 426
curl -s -o /dev/null -w '%{http_code}\n' -X POST -H "$A" -H 'Content-Type: application/json' \
  -H 'X-Terreno-Version: 10311' -d '{}' https://seguridad.municipalidadgraneros.cl/api/terreno/token
#   esperado: 426        (hoy, con la mínima en 0, esto responde 422)

# 6) El pánico NUNCA debe dar 426 (exento por ruta)
curl -s -o /dev/null -w '%{http_code}\n' -X POST -H "$A" -H 'Content-Type: application/json' \
  -H 'X-Terreno-Version: 10311' -d '{}' https://seguridad.municipalidadgraneros.cl/api/patrullero/panico
#   esperado: 401 o 422 — NUNCA 426

# 7) La descarga pública, según la fase (petición SIN firma)
curl -s -o /dev/null -w '%{http_code}\n' https://seguridad.municipalidadgraneros.cl/api/terreno/descarga/10313
#   fase 1: 403 con "Se requiere un enlace firmado para descargar la actualización."
#           (200 sólo si se pide con el enlace firmado que publica /api/terreno/version)
#   fase 2: 403 con un mensaje que contiene "cerrada"
```

> **Ojo con la cabecera `Accept: application/json`**: sin ella, Laravel redirige (302) en vez de responder 401/422, y la comprobación queda sin valor. Verificado hoy: `GET /api/patrullero/turno` sin `Accept` → **302**; con `Accept: application/json` → **401**.

### 6.4 Desde el teléfono (la prueba que importa)

1. Con un teléfono **real** en 1.3.13: entrar, abrir turno, registrar un procedimiento → todo bien.
2. Con un teléfono emulado o con la cabecera `X-Terreno-Version: 10311` forzada: debe aparecer el modal **«Hay que actualizar la app»**, el botón **«Actualizar ahora»** debe llevar a la 1.3.13, y la app debe cerrarse al instalar y reabrir con «La app se actualizó a la versión 1.3.13».
3. Con el mismo teléfono viejo: **el pánico se registra igual** (verificado por ruta exenta).

---

## 7. Rollback

Volver a dejar la API aceptando cualquier versión:

```bash
# En la isla
cd /srv/app-seguridad/repo
PC="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"

# 1) Sacar la mínima del .env (borrar la línea o ponerla en 0)
sed -i '/^TERRENO_VERSION_MINIMA=/d' .env          # o: TERRENO_VERSION_MINIMA=0

# 2) Copiar al contenedor y recargar (los dos comandos)
APP_CID="$($PC ps -q app)"
docker cp .env "${APP_CID}:/app/.env"
docker exec -u 0 "$APP_CID" chown www-data:www-data /app/.env
docker exec -u 0 "$APP_CID" chmod 600 /app/.env
$PC exec -T --user www-data app php artisan config:cache
$PC exec -T --user www-data app php artisan octane:reload

# 3) Y, si se había abierto la fase 1 a mano, devolver la variable explícita:
#    TERRENO_DESCARGA_SOLO_INSCRITOS=false  (fase 1)
#    TERRENO_DESCARGA_SOLO_INSCRITOS=true   (fase 2)
#    (si la mínima vuelve a 0 y se borra la línea, el defecto vuelve a ser fase 1)
```

Y **en el repo de secretos**, para que el despliegue no vuelva a subirla:

```bash
cd ~/Dev/muni/secretos-graneros
sops edit seguridad/produccion.enc.env      # sacar o poner en 0 TERRENO_VERSION_MINIMA
git add seguridad/produccion.enc.env
git commit -m "seguridad: revierte la version minima de la app de terreno"
git push
```

**Rollback completo = menos de un minuto** y **sin necesidad de despliegue**: `config:cache` + `octane:reload` en el contenedor `app` son suficientes. Los contenedores `worker`/`reverb` no se tocan.

**Rollback parcial (sólo la fase):** cambiar `TERRENO_DESCARGA_SOLO_INSCRITOS` y recargar; reabre o cierra la descarga pública sin tocar la mínima.

---

## 8. Después del cambio: qué mirar

- **426s**: `ContarRespuestasDeTerreno` (`app/Http/Middleware/ContarRespuestasDeTerreno.php:30-35`) **sólo cuenta 429 y 5xx**: los 426 no aparecen en las alertas técnicas. Para verlos hay que mirar el log del contenedor:
  ```bash
  $PC logs --since 30m app | grep -i "426" | tail -50
  ```
  (el log de Laravel puede no registrar los 4xx: si no aparece nada, no significa que no haya 426).
- **La app de los teléfonos**: el aviso de actualización debe mostrar el botón «Actualizar ahora» sin «Avisas a la central».
- **El catálogo**: en el panel, la columna «Versión» de los dispositivos debería ir subiendo a 1.3.13.
- **La sala**: `/consola/sala` abierta durante la primera hora.

---

## 9. Riesgos y trampas (checklist)

1. **Mínima > vigente = flota atrapada.** `10314` con vigente `10313` → `configuracion-incompleta` → el endpoint deja de publicar la versión y **no hay actualización posible**. Verificar SIEMPRE con `terreno:verificar-apk`.
2. **La fase 2 se activa sola** con la mínima ≥ 10305. Escribir `TERRENO_DESCARGA_SOLO_INSCRITOS=false` **antes** de subir la mínima si se quiere la red de seguridad.
3. **`sed -i` sobre el `.env`** puede cambiar inode/dueno de un archivo `600`. Usar `cat`/redirección, como hace el rollback del propio repo.
4. **`config:cache` sin `--user www-data`** deja `bootstrap/cache/config.php` con dueño root. Funciona (el directorio `bootstrap/cache` es de www-data y el archivo se puede borrar y recrear), pero es mejor correrlo como el usuario de la app, como hace el entrypoint.
5. **La versión que el servidor registra es la del último ingreso**, no la actual. Un teléfono que se actualizó y no volvió a entrar sigue marcando la versión vieja. El censo es el catálogo, no la base.
6. **APK anteriores a la Fase 0**: no mandan la cabecera (cuentan como 0) y **su cola descarta** lo que recibe 426.
7. **Un 426 bloquea el cierre de turno** del teléfono viejo (la ruta de cierre de turno está en el grupo con versión mínima). Por eso el cambio va fuera del cambio de turno.
8. **El pánico nunca se bloquea** (`RUTA_EXENTA`), pero el resto de la app queda en `inert`: el patrullero sólo puede actualizar y entrar en pánico.

---

## 10. Anexo — archivos y líneas citados

| Qué | Dónde |
|---|---|
| Lectura de la variable | `config/despacho.php:121` (`terreno_version_minima`), `:167` (`terreno_version_vigente`), `:200-212` (`terreno_descarga_exigir_firma`), `:221-231` (`terreno_descarga_solo_inscritos`) |
| Middleware del 426 | `app/Http/Middleware/ExigirVersionMinimaDeTerreno.php:29` (cabecera), `:31` (exención del pánico), `:36-49` (handle), `:52-59` (`versionDeclarada`), `:63-86` (cuerpo de la respuesta) |
| Prioridad del middleware | `bootstrap/app.php:260-263` |
| Rutas de terreno | `routes/api.php:66-68`, `:79-85`, `:96-103`, `:119-121`, `:142-144`, `:152-154`, `:186`, `:204`, `:212`, `:219`, `:319` |
| Versión publicada | `app/Http/Controllers/Api/VersionTerrenoController.php:44-73` (endpoint), `:88-95` (`obligatoria`) |
| Fase 1 / fase 2 | `app/Support/Terreno/ApkDeTerreno.php:17` (`PRIMERA_VERSION_CON_DESCARGA_AUTENTICADA = 10305`), `:31-45` (`problemaDeConfiguracion`) |
| Descargas | `app/Http/Controllers/Api/DescargaApkTerrenoController.php` (pública, con firma), `DescargaApkAutenticadaController.php` (con token, sin versión mínima) |
| Versión registrada del teléfono | `app/Models/DispositivoDeTerreno.php` (`dispositivos_de_terreno.version_de_la_app`), `app/Support/Terreno/TelefonosDeTerreno.php:161`, `app/Http/Controllers/Api/TokenTerrenoController.php:197` |
| Bloqueos blando por capacidad | `app/Support/Terreno/CapacidadDeLaApp.php` |
| Aviso a la flota | `app/Console/Commands/AvisarActualizacionTerreno.php`, `app/Console/Commands/VerificarApkTerreno.php:40-43` |
| Cliente: detección del 426 | `resources/app-terreno/api.js:393`, `:430`, `:565`, `:813`; token sólo se borra ante 401 (`:557`, `:802`) |
| Cliente: cola que no descarta el 426 | `resources/app-terreno/reintentos.js:38-42` |
| Cliente: modal y actualización | `resources/app-terreno/ui/AvisoDeActualizacion.tsx:86-136`, `resources/app-terreno/ui/useActualizacion.ts:83-93`, `resources/app-terreno/catalogo.ts:195-217` (`versionDelServidor`), `:471-523` (`instalar`) |
| Despliegue y secretos | `docs/DESPLIEGUE.md` §«Secretos de producción», §«Versión mínima de la app de terreno (426)», §«La descarga del APK solo para inscritos (dos fases)»; `.github/workflows/imagen.yml:358-424`; `.github/workflows/sincronizar-apk-vps.yml:259-326` (configura), `:511-563` (rollback), `:565-573` (aviso) |
| Repositorio de secretos | `~/Dev/muni/secretos-graneros/seguridad/produccion.enc.env`, `bin/materializar.sh`, `README.md` |
| Variables de despliegue | `RUTA_DESPLIEGUE=/srv/app-seguridad/repo`; compose: `docker-compose.prod.yml` (servicio `app`: `./.env:/app/.env.host:ro`, `user: root`, entrypoint `docker/docker-entrypoint.prod.sh`) |
