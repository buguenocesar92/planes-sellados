# Guard canónico de destino TLS y de base de datos — 9-dic-2026

Repo canónico: `/home/cesar/Dev/personal/mvp/hefesto-boletines-listmonk-supabase`
Rama: `feature/minimax-guard-tls-canonico` (desde `origin/develop` 5252ed6).
Sin push, PR ni merge. 43 hallazgos del revisor, todos cerrados en el canónico.
Marcador de canónico final: `~/.local/state/minimax-arquitecto/CANONICO-FINAL.txt`.

## Los tres scripts y el bloque (sha256)

| Fichero | sha256 |
| --- | --- |
| `scripts/tls_destino.sh` (el guard) | `c075b94caede7efa994874efafef9d2240e0c6d0a855167c713f4cfbb67cc65d` |
| `scripts/estado-coolify.sh` | `46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6` |
| `scripts/coolify-check.sh` (fichero entero) | `bb0b00283914fe1140bde4b204dc4e5fd1ee1dca54742c66f299dbf8999731bc` |
| Bloque canónico de DSN = `scripts/verificar_base_de_datos.sh` | `64e11e5d13124a17fa0d8806ebb7209930077b3d2b8da85c81a21ea943a3e4a6` |

**El bloque ya no va embebido en el checker**: `scripts/verificar_base_de_datos.sh`
es la fuente única y `scripts/coolify-check.sh` lo llama
(`bash "$SCRIPT_DIR/verificar_base_de_datos.sh" <compose>`), igual que los kits.
El sha del bloque es el del fichero.

**Sha definitivo**: `c075b94c…` (guard), `46dbfa08…` (estado), `bb0b0028…`
(checker), `64e11e5d…` (bloque). Los shas anteriores (`d87d5bfd`, `233cd373`,
`07a15f5c`, `6f4a0420`) quedan invalidados: propagar **una sola vez**, a los
27 repos (18 + 9). El marcador queda en
`~/.local/state/minimax-arquitecto/CANONICO-FINAL.txt`.

## Receta de repropagación (por kit)

```sh
cp <canonico>/scripts/tls_destino.sh            <kit>/scripts/tls_destino.sh
cp <canonico>/scripts/estado-coolify.sh         <kit>/scripts/estado-coolify.sh
cp <canonico>/scripts/verificar_base_de_datos.sh <kit>/scripts/verificar_base_de_datos.sh
chmod +x <kit>/scripts/tls_destino.sh <kit>/scripts/estado-coolify.sh \
          <kit>/scripts/verificar_base_de_datos.sh
```

El `coolify-check.sh` del kit **no se toca**: ya llama al verificador por
subproceso (`bash "$SCRIPT_DIR/verificar_base_de_datos.sh"`). Si algún kit
tuviera el bloque embebido, se sustituye ese tramo por la llamada al
verificador. `estado-coolify.sh` no ha cambiado.

**El `ops/preflight.sh` de cada kit es suyo y sí cambia** (el guard y el
verificador no cubren el runtime del kit). Lo que tiene que llevar:
`PGSSLMODE` declarado (sin modo inventado) y exportado, el `PGHOSTADDR`
como host efectivo con el `PGHOST` como nombre del certificado, el rechazo
por variable de los overrides (`PGCONNECT_PARAMS`, `PGOPTIONS`,
`PGCONNECT_STRING`, `DATABASE_URL`, `PGDATABASE_URL`, `DATABASE_DSN` y los
params de la app) con las fronteras de su formato, y la CA saneada con
frescura (el guard la escribe, el preflight no la da por buena porque
exista).

## Los 26 casos

| # | Hallazgo | Qué se espera | Qué pasó |
| --- | --- | --- | --- |
| A | `tls_destino.sh`: la localidad se deducía de la ausencia de un punto | Un host de una sola etiqueta desconocido es **remoto** | Hecho: lista blanca de servicios; `attacker` → remoto y `disable` rechazado |
| B | La DSN se parseaba con `sed`; `postgresql+driver://` no se reconocía | Parser de URL; un esquema de la familia PostgreSQL no reconocido **falla** | Hecho: `postgresql+psycopg2://` se valida; `postgresqlx://` falla cerrado |
| C | Se validaban datos sintéticos, no la configuración efectiva | Se valida la **plantilla**; un host/`sslmode` interpolado sin valor **falla** | Hecho: `${DB_HOST}` → `host_interpolado`; `${DB_SSLMODE}` → `sslmode_interpolado` |
| D | `sslrootcert` no llegaba al guard | El `sslrootcert` llega y la CA se verifica | Hecho: la forma completa verifica la CA; `--politica` exige CA declarada |
| E | Datos sensibles en el log de error | Nunca la DSN cruda | Hecho: ni la clave ni el userinfo aparecen |
| F | La puerta miraba un solo canal | DSN en `environment`, `env_file` y `command`/`entrypoint` | Hecho: los tres canales; un servicio que habla con Postgres sin DSN → `sin_dsn` |
| G | La CA se verificaba por forma | `CA:TRUE`, huella ≠ bundle, `openssl verify` con el nombre del host | Hecho: sin `CA:TRUE` → rechazada; huella del bundle → rechazada; otro nombre → rechazada |
| H | `estado-coolify.sh`: `http` a cualquier host con ruta WireGuard | HTTPS, túnel SSH declarado o **dirección exacta** de peer con `--resolve` | Hecho: nombre resuelto por DNS → rechazado; dirección exacta → admitida |
| I | El `.env.example` con `require`; el compose podía degradar el modo | La plantilla no degrada; el compose declara el modo literal y el guard valida los valores **efectivos** en runtime | Hecho: `.env.example` con `verify-full`; compose literal; preflight y configure abortan si el destino no es admisible |
| J | El `resolver()` confundía `${V:-x}` con `${V-x}` | `${V-x}` sólo usa el default si V **no está definida** | Hecho: una variable definida y vacía se queda vacía |
| K | La rama que verifica la CA nunca se ejecutaba | La verificación de la CA corre en runtime; `--politica` rechaza el bundle | Hecho: el guard completo corre en preflight/configure; `--politica` rechaza las rutas del bundle |
| L | `estado-coolify.sh`: el token iba a un destino sin verificar | Se verifica el túnel antes de enviar nada y el guion remoto demuestra el destino antes de leer el token | Hecho: socket de proceso SSH (`ss -ltnp`); el guion lee la URL, la demuestra y **después** lee el token |
| M | `curl` cargaba el `.curlrc` del usuario | `curl -q` como **primer** argumento | Hecho: `-q` en las dos llamadas |
| N | Falso positivo `SMTP_*` | Un `SMTP_*` no es DSN de base; una variable con **nombre** de base y esquema no PostgreSQL **falla cerrado** | Hecho: `SMTP_URL=smtp://…` no dispara nada; `DATABASE_URL=foo://…` falla |
| O | El checker podía salir con 0 sin mirar `overall_status` (fail-open) | El estado acumulado se propaga; el mensaje de éxito sólo con estado cero | Hecho: `exit "$overall_status"`; test de la puerta: destino que no cumple → código distinto de cero y **sin** mensaje de éxito |
| P | El parser del compose (`grep`+`sed`) no resolvía la interpolación | El valor efectivo, resuelto; clave ausente o ilegible → error | Hecho: el runtime toma los valores del **entorno del contenedor**; la estática usa el resolver Python con la semántica de Compose; nunca un `grep` del compose |
| Q | `es_postgres` con valor por defecto `False` (fail-open) | Tri-estado: confirmado-Postgres / confirmado-otro / **sin confirmar = error** | Hecho: `tipo_base_no_confirmado`; SQLite no dispara nada; un servicio sin base no tiene destino que juzgar |
| R | `dividir_pem` reiniciaba el contador en cada bloque | Ningún certificado se pierde; el contenido que no es certificado se rechaza | Hecho: estado `in_certificate` y contador que no se reinicia (el certificado siguiente ya no trunca el anterior); la basura entre bloques → error |
| S | La cadena se verificaba contra el bundle original | Contra un fichero **saneado** con solo los certificados validados, y el cliente usa ese | Hecho: cada bloque se valida con `openssl x509`; se reconstruye la CA saneada; `openssl verify` usa la saneada; `TLS_DESTINO_CA_SANEADA` deja el fichero para el cliente |
| T | `PGHOSTADDR` ignorado (`LIBPQ` y regex de conninfo) | El hostaddr manda sobre el host y se juzga | Hecho: `PGHOSTADDR` en `LIBPQ`, `hostaddr` en la regex, en el query de la URL y en los `params`; tiene que ser una IP literal (`hostaddr_interpolado` / `hostaddr_no_parseable`); si no es loopback se aplica la **política remota** completa |
| U | `hostaddr` en forma conninfo | Igual que en variables | Hecho: `hostaddr=` en la conninfo se reconoce y se juzga |
| V | El DSN de ClickHouse contado como esquema raro | Otra familia = otra base, no un error | Hecho: la familia se normaliza (esquema sin driver) y `clickhouse` está en la lista de familias no PostgreSQL |
| W | `${VAR:?mensaje con espacios}` rompía el parseo | El parser lo soporta; «no pude parsear» ≠ «el destino no cumple» | Hecho: la URL se **blinda** antes de separarse (el `?` de la interpolación se comía el query); el motivo de parseo es un hallazgo distinto (`no se pudo determinar el destino (motivo)`) |
| X | El standalone estaba desfasado respecto al bloque embebido | Una sola fuente | Hecho: `scripts/verificar_base_de_datos.sh` es la fuente; el checker lo llama por subproceso y no lleva copia |
| Y | `estado-coolify.sh`/`tls_destino.sh` sin versionar en 11 kits; `puerta_rota.py` sin versionar en 4 | El guard tiene que estar **versionado** en el kit | Hecho en el canónico (tests que lo comprueban: `git ls-files`); en los kits lo versiona el carril de propagación |
| Z | El rechazo de `hostaddr` en el preflight no cubría todas las formas | Rechazo con fronteras sobre la conninfo **entera** | Hecho: `(^\|\[,[:space:]])(hostaddr\|host\|port)[[:space:]]*=` sobre la conninfo completa (casa con `host = 10.0.0.1` y con `,hostaddr=…`); la extracción del modo y de la CA usa un parser de conninfo con comillas, sin word splitting |
| AA | **HIGH** — la puerta del checker con una llamada obsoleta a una función que ya no existe, envuelta en un `if !` que se traga el fallo | Una sola llamada, por subproceso, con la ruta **absoluta** del compose, y el código de salida mirado **explícitamente** | Hecho: `verificar_destino()` mira el código de salida y distingue «no se pudo ejecutar» (126/127) de «se ejecutó y el destino no cumple»; `SCRIPT_DIR` definido arriba; una sola llamada; compose por ruta absoluta. El test de la puerta rompe la llamada a propósito (`tests/puerta_rota.py`, versionado): si el verificador falla o no se puede ejecutar, el checker bloquea |
| AB | El chequeo de override en runtime era derrotable por el separador (valores pegados en una sola cadena; un solo juego de fronteras) | Cada variable por separado, con las fronteras de su formato; y el host/hostaddr/port **parseado** comparado con el destino validado | Hecho: `PGCONNECT_PARAMS`, `PGOPTIONS` y los params de la app con fronteras de conninfo (espacios); `PGCONNECT_STRING`, `DATABASE_URL`, `PGDATABASE_URL` y `DATABASE_DSN` con fronteras de URI (`?`, `&`, `,`); y el host y el puerto de la URI se extraen con las reglas del cliente y se comparan con el destino validado |
| AC | Se confiaba en una «CA saneada» sin verificar (existía y no estaba vacío, pero podía ser de otra ejecución) | El guard la produce, la borra antes, la escribe solo si **todas** las comprobaciones pasan y de forma atómica; el preflight exige frescura | Hecho: el guard borra la ruta al empezar y escribe la CA saneada al final (temporal + renombrado), después de la verificación de la cadena; el preflight borra antes y exige el fichero después |
| AD | El modo TLS validado podía ser más débil que el del cliente (se inventaba si no venía declarado) | El modo tiene que estar declarado y se exporta el mismo valor validado | Hecho: sin `PGSSLMODE` el preflight aborta; se valida y se **exporta** `PGSSLMODE`; con `PGHOSTADDR` el nombre que se comprueba en el certificado es el `PGHOST` (libpq verifica contra el nombre): el guard acepta un sexto argumento |
| AE | Las claves de la DSN en tres tablas: olvidar una es un bypass (el `PGHOSTADDR` estaba en `LIBPQ` y no en `CLAVES_DSN`) | Una sola tabla de la que salgan los sufijos de variable, los nombres de conninfo y de URI y la regex | Hecho: la tabla `CLAVES` genera `CLAVES_DSN`, los nombres de conninfo/URI y `RE_CONNINFO`; los alias `hostaddr`, `host_addr` y `hostaddress` están en ella; el verificador aborta si una variable de libpq usa una clave que no está en la tabla |
| AF | El control de los montajes era un test de subcadena sobre el render | La fuente se resuelve de verdad, no por subcadena | Hecho: `violaciones_montajes()` parsea la **plantilla** y resuelve cada origen con `realpath` (relativo al compose), no una subcadena del render |
| AG | El socket de Docker se podía montar por otra ruta (`/run/docker.sock`, symlink, path relativo) | Las raíces prohibidas del host se rechazan | Hecho: se rechazan `/var/run/docker.sock`, `/run/docker.sock`, `/var/run`, `/run`, `/proc`, `/sys`, `/etc`, `/dev` y `/boot`, y todo lo que quede **bajo** ellos |
| AH | Una fuente que es una variable de valor desconocido se aceptaba en silencio | Un origen que no se puede comprobar no se admite | Hecho: si el origen tiene una interpolación que no se puede resolver con los valores reales del despliegue (`.env`, `env_file`, entorno), se rechaza: «origen con una variable de valor desconocido» |
| AI | Se montaba cualquier ruta del host (fuera del repo) | Lista blanca explícita | Hecho: solo se admiten rutas dentro del repo (resueltas) y volúmenes con nombre; el resto, «monta una ruta del host fuera de la lista blanca» |
| AJ | `privileged` y `cap_add` | Se deniegan | Hecho: los dos se rechazan sobre la plantilla, con la semántica correcta (`privileged: true`, `cap_add` no vacío) |
| AK | `pid`/`ipc`/`network_mode: host` | Se deniegan | Hecho: los tres se rechazan sobre la plantilla |
| AL | La prueba del túnel SSH era falseable: bastaba «ssh» y `host:puerto` en la línea | El PID exacto del listener es obligatorio y su `/proc/<pid>/cmdline` tiene que ser un `ssh` con el `-L` esperado | Hecho: `COOLIFY_SSH_PID` es obligatorio en esa rama; el `/proc/<pid>/cmdline` tiene que ser un proceso `ssh` (no «algo que menciona ssh») con el reenvío `-L <host>:<puerto>` (pegado o separado) |
| AM | La dirección local se comprobaba por subcadena | La dirección local **exacta** | Hecho: se saca de la columna «Local Address:Port» de `ss -ltnp` y se compara entera con la declarada |
| AN | El token podía viajar en HTTP plano si el túnel «parecía» un SSH | Si el túnel no se puede probar, el token no se manda | Hecho: sin prueba del túnel se sale con 2 y el token no se envía; el camino `http`+túnel solo se permite con el extremo probado (y `https` es el camino preferido) |
| AO | El canal `healthcheck.test` podía llevar una DSN y no se escaneaba | Todos los canales con DSN pasan por el mismo análisis y el mismo guard | Hecho: `canales_con_dsn()` recoge `healthcheck.test` (cadena o lista) y todo va por `analizar_texto()` → el host y el `sslmode` salen por el guard igual que los demás |
| AP | `build.args` y `labels` también pueden materializar una DSN | Igual | Hecho: los dos canales se analizan con la misma llamada; los `labels` se leen como `clave=valor` |
| AQ | Las huellas de los CA del sistema no cubrían los **directorios** de certificados, solo los ficheros de bundle | Los directorios se recorren (siguiendo enlaces) y, si no se pueden enumerar, se falla cerrado | Hecho: `preparar_huellas_sistema()` recorre los hijos `*.pem`/`*.crt`/`*.cer` de cada directorio y huella cada certificado; si un directorio no se puede enumerar, el guard falla cerrado (nunca deja una lista corta en silencio). El modo `--huellas-sistema` permite comprobarlo |

## Qué se aplicó y dónde

| Kit | Estado |
| --- | --- |
| `hefesto-boletines-listmonk-supabase` (canónico) | `3386a9b` — todo |
| `hefesto-boveda-vaultwarden-sqlite` | `5bc8744` — **sha anterior**, pendiente de repropagar |
| `hefesto-boletines-listmonk-supabase-cierre-7dic` | `78a3e7f` — **sha anterior**, pendiente de repropagar |
| `hefesto-metricas-umami-supabase-integracion-5dic` | `71edd86` — **sha anterior**, pendiente de repropagar |
| `hefesto-tareas-vikunja-supabase-integracion-8dic` | `264af44` — **sha anterior**, pendiente de repropagar |
| Los 18 + 9 repos de los carriles | **pendientes**: repropagar con `07a15f5c…` y `c6ce7048…` |

## Verificación

- Suite del kit: **156 tests en verde** (`bats tests/`), sin fallos.
- `shellcheck -S style -x` limpio en `scripts/` y `ops/`.
- `bash -n` / `sh -n` limpios en los tres scripts y en los dos de `ops/`.
- `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y
  `gitleaks detect`: 0 (con evidencia en `verificacion.txt`).
- Rojo registrado de los hallazgos 19-26 (el fix va detrás del test): PEM con
  contenido entre certificados, CA con dos certificados, `PGHOSTADDR` remoto,
  `hostaddr` en conninfo, DSN de ClickHouse, `${V:?con espacios}` y el
  verificador standalone desfasado.
- Rojo de los hallazgos 27-31 comprobado contra la versión anterior
  (`52f2d87`): con `DATABASE_URL` apuntando a otro host el preflight viejo
  salía con 0 (no lo detectaba) y el nuevo sale con 1.

## Pendiente / avisos

1. **`revisar` sale 5 (provisional) a propósito**: el diff toca ficheros de la
   zona sensible del arquitecto (`.env.example`, `compose.yaml`,
   `deploy/.env.example`, `deploy/compose.yaml`); salida exacta:
   `BLOQUEADO: zona sensible, MiniMax no puede aprobar: .env.example compose.yaml deploy/.env.example deploy/compose.yaml` (rc=5). La aprobación la da otra casa.
2. **Sha definitivo** (marcador `CANONICO-FINAL.txt`): `c075b94c…`,
   `46dbfa08…`, `bb0b0028…`, `64e11e5d…`. Propagar **una sola vez** a los 27
   repos; los 4 kits de la tabla de arriba tienen shas anteriores.
3. **El `preflight.sh` del canónico** lleva el rechazo de `hostaddr` con
   fronteras y la validación del `PGHOSTADDR` efectivo. Cada kit tiene su
   propio `ops/preflight.sh`: hay que llevarle **esas dos cosas** (el
   `PGHOSTADDR` manda sobre el `PGHOST` y el rechazo de `host`/`port`/
   `hostaddr` mirando la conninfo entera). El guard y el verificador no
   cubren el runtime del kit: el preflight es suyo.
4. **Los 18 repos tienen el fail-open** (O) en su `coolify-check.sh`: lo
   arregla el mismo carril al repropagar (el canónico ya lo tiene).
5. **Disco lleno a ratos** (100% en un momento): los commits a los kits
   fallaron con «falló al insertar en la base de datos» y se reintentaron
   cuando el disco se liberó.
6. **Bóveda tiene un fallo preexistente** en `deploy.bats` (el stub de docker
   no emula el render; falla igual con el checker anterior).
