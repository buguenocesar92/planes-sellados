# Insumo: checksums fijos en las descargas del CI de ci-xeon (2026-12-01)

Solo lectura. Rutas relativas al worktree `/home/cesar/ai-worktrees/ci-xeon-descargas-vm`
(rama `feature/claude-descargas-vm-robustas`, con PR #41; `origin/main` = 805c240 NO tiene
`descargar_verificado`: `git show origin/main:guest/provisionar.sh | grep -c descargar_verificado` da 0).
Aviso: el worktree tenía cambios sin commitear en `guest/provisionar.sh` y `docs/imagen-dorada.md` y su HEAD
se movió durante la lectura (d69070d, luego e8c12e5): otra sesión lo está tocando. Los números de línea son del
estado leído; reverificar antes de citarlos.

## 0. Corrección de la premisa de la auditoría

**`actualizar-cache.sh` y `guest/construir-cache.sh` NO descargan gitleaks, trivy ni ffmpeg.** Ninguno de los
tres aparece en esos archivos (`grep -rniE 'gitleaks|trivy|ffmpeg'` solo da comentarios en `provisionar.sh`,
`config.sh:215`, `docs/imagen-dorada.md:178` y el plan). Esas descargas ocurren en otros sitios:

| Herramienta | Quién la baja | Dónde |
|---|---|---|
| gitleaks, trivy | el workflow de cada repo, dentro de la VM del job (`tar -xz -C /usr/local/bin`) | `guest/provisionar.sh:205-208` solo da permisos de escritura a `/usr/local/bin` para eso |
| ffmpeg-static | postinstall de npm en el job; hoy con espejo horneado en la imagen | `guest/provisionar.sh:381-389` (sha fijados), `:498-546` |
| PHP 8.5, yq, runner, Node, AVD | `provisionar.sh` (imagen dorada, `actualizar-imagen.sh` semanal) | ver sección 1B |

Consecuencia: para cumplir la auditoría sobre gitleaks/trivy hay que decidir ANTES dónde viven. Opciones en la sección 4.

## 1A. Descargas de la caché nocturna (`actualizar-cache.sh` -> VM -> `guest/construir-cache.sh`)

`actualizar-cache.sh` (host, root) no usa curl ni descarga nada: copia `construir-cache.sh` a la VM
(`actualizar-cache.sh:127`), escribe `cacheconf` con `NODE`/`NAVEGADORES` (`:128`) y lanza la VM (`:151-161`).
Todo lo que baja lo hace la VM constructora, como root, con red de internet. Flags de curl listados tal cual.

| # | Qué | URL | Versión | Verificación hoy | curl (archivo:línea) |
|---|---|---|---|---|---|
| 1 | zips/tars de composer | `codeload.github.com/<o>/<r>/legacy.zip\|legacy.tar.gz/<ref>` (`construir-cache.sh:72-73`) | la del `composer.lock` (ref = commit) | solo `dist.shasum` del lock **si existe** (sha1, `:190`); muchos locks lo traen vacío | `:187` `curl -fsSL --retry 3 --retry-delay 5 -m 600 --speed-limit 1000 --speed-time 120` |
| 2 | tarball `playwright-core` | `registry.npmjs.org/playwright-core/-/playwright-core-<ver>.tgz` del lock (`:239`) | la del `package-lock.json` | sí: integridad sha512 del lock (`:245-250`); URL forzada al registro oficial (`:239`) | `:244` `curl -fsSL --retry 3 -m 300` |
| 3 | navegadores (chromium) | los baja `node package/cli.js install` de Playwright (`:254`) | revisión que fija playwright-core | la que haga Playwright (no es nuestro curl); corre como `ci-obra` | sin curl propio |
| 4 | paquetes npm | `npm ci --ignore-scripts` (`:211`) | lockfile | integridad sha512 del lock (npm la verifica) | sin curl propio |
| 5 | índice de Node | `https://nodejs.org/dist/index.json` (`:293`) | **más reciente** de cada serie en `CI_CACHE_NODE` ("20 22 24 26", `config.sh:253`) | ninguna sobre el índice | `:293` `curl -fsSL -m 120` |
| 6 | tarball Node | `https://nodejs.org/dist/<v>/node-<v>-linux-x64.tar.xz` (`:298`) | la última de la serie (flotante) | sha256 contra `SHASUMS256.txt` **del mismo host** (`:299-300`): protege de corrupción, no de un nodejs.org comprometido; sin GPG | `:298` `curl -fsSL -m 600` y `:299` `curl -fsSL -m 60` (sin retry ni speed-limit) |
| 7 | squashfs-tools | `apt-get install` (`:139`) | la de Ubuntu | firmas apt | n/a |

Hallazgos de la caché: (a) sin checksum fijo en el repo, solo checksums servidos por el mismo origen o los del
lockfile; (b) Node es "latest por serie" y **cambia cada noche**; no se puede fijar un sha en el repo sin fijar la
versión (o sin verificar la firma GPG de `SHASUMS256.txt.sig`); (c) descargas 5 y 6 sin `--retry` ni `--speed-limit`,
justo el problema de slirp que `provisionar.sh` ya documenta (`:210-217`); (d) hay una guarda ya hecha para
composer/playwright: el lockfile viene de ramas `develop`/`main` (`config.sh:245`).

## 1B. Descargas de la imagen dorada (`actualizar-imagen.sh` -> `guest/provisionar.sh`), fuera de la caché

| Qué | Línea | Versión | Verificación | curl |
|---|---|---|---|---|
| Node en `/usr/local` | `provisionar.sh:100-110` | última de `NODE_MAYOR` | SHASUMS256 del mismo host | `curl -fsSL` simple (`:101,106,107`) |
| yq | `:113-170` (`instalar_yq`) | fijada 4.54.3, sha `1295346...` (`:119-120`) | sha256 fijo | `-fsSL -m 300` (`:148`) |
| runner Actions | `:179-193` | `RUNNER_VERSION`/`RUNNER_SHA256` de `provision.env` | sha256 fijo | `-fsSL` (`:185`) |
| PHP (install.sh + tarball php-builder) | `:262-353` | commit y release fijados | sha256 fijos (`:287,289`) vía `descargar_verificado` | `-fsSL --retry 3 --retry-all-errors --speed-limit 1000 --speed-time 60 -m 600` (`:299`) |
| espejo ffmpeg b6.1.1 | `:381-389`, `:498-546` | tag fijo | 3 sha256 fijos de la API de GitHub | `-fsSL --retry 3 --retry-all-errors --connect-timeout 20 --speed-limit 1000 --speed-time 60 -m 600` (`:518`) |
| commandlinetools Android | `:637-638,679-680` | zip fijo | sha256 fijo | `-fsSL` simple (`:679`) |
| sdkmanager (SDK, emulador, imagen) | `:688` | variable | sha1 del índice firmado de Google | n/a |
| docker pull `mariadb:11`, `redis:7-alpine` | `:616` | etiqueta flotante | ninguna (digest no fijado) | n/a |

Nota: `descargar_verificado` (PR #41, `:297-309`) tiene `log "PHP: ..."` con el prefijo fijo "PHP:" y escribe en la
ruta que le pasen; para reutilizarlo hay que quitarle ese prefijo.

## 2. Checksums de upstream para gitleaks y trivy

Versiones que usan los workflows hoy (búsqueda en `~/Dev`, solo lectura):
- `personal/hefesto-scaffold/.github/workflows/ci.yml:160` trivy **0.74.0** (ya verifica con `trivy_0.74.0_checksums.txt`,
  `:167-168`; el checksum viene del mismo release, así que protege de corrupción, no de release comprometido) y `:380`
  gitleaks **8.30.1** (sin verificación: `curl -sL ... | tar -xz`).
- ~30 repos MVP (`personal/mvp/hefesto-*/.github/workflows/ci.yml:25-29`) gitleaks **8.18.4** sin verificación
  (`curl -sSfL | tar xz`) y `aquasecurity/trivy-action@v0.28.0` (otra cosa: un action, no un binario).
- Últimas upstream hoy: gitleaks v8.30.1, trivy v0.77.0.

Upstream SÍ publica archivos de checksums: `gitleaks_<v>_checksums.txt`, `trivy_<v>_checksums.txt` y, solo trivy,
`trivy_<v>_checksums.txt.sigstore.json` (firma cosign del archivo de sumas). `assets[].digest` (API de GitHub):

| Release | Asset linux x64 | sha256 | Fuente |
|---|---|---|---|
| gitleaks v8.30.1 | `gitleaks_8.30.1_linux_x64.tar.gz` | `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb` | digest API **y** checksums.txt (coinciden) |
| gitleaks v8.18.4 | `gitleaks_8.18.4_linux_x64.tar.gz` | `ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d` | **solo** checksums.txt: la API da `digest: null` en releases viejas |
| trivy v0.74.0 | `trivy_0.74.0_Linux-64bit.tar.gz` | `2ae6fe3ee734b7fdf11335663e18c75ea12dccc76062f09f164a3b0f8be4371a` | digest API **y** checksums.txt (coinciden) |
| trivy v0.77.0 (latest) | `trivy_0.77.0_Linux-64bit.tar.gz` | `c9504e6ff8184b91e8e7266c84ad8538f76347f1e5488e07cb083855883cd9a6` | digest API |

(Los nombres de asset: gitleaks `..._linux_x64.tar.gz`; trivy `..._Linux-64bit.tar.gz`, con L mayúscula.)
Comando para sacar el sha de un tag: `gh api repos/<o>/<r>/releases/tags/<tag> --jq '.assets[] | "\(.name) \(.digest)"'`.
Para releases con `digest: null` bajar `*_checksums.txt` y filtrar la línea.

## 3. Cómo se prueban hoy estos scripts (tests/)

- No existe `tests/test-cache-publicar.sh` aunque los comentarios lo citan; el equivalente es `tests/test-cache.sh`
  (script suelto, no bats; carga `actualizar-cache.sh` con `source` y `construir-cache.sh` con
  `CI_CACHE_SOLO_FUNCIONES=1`, líneas 19-21 y 73-74). Prueba `publicar_cache` y `clave_composer`.
- `tests/test-extraer-entrada.bats`: mismo gancho `CI_CACHE_SOLO_FUNCIONES=1` y un `runuser` falso en
  `$BATS_TEST_TMPDIR/bin` puesto delante en el PATH (`:28-44`).
- **El bloque de descarga de Node y los curl de composer/playwright en `construir-cache.sh` no tienen test**: están
  después del `return` del gancho (`:129`) y mezclados con el flujo principal; hoy no se pueden cargar sin ejecutar.
- Patrón de `tests/test-php-imagen.bats` (el mejor modelo): extrae el bloque entre marcas con
  `sed -n '/^# --- php-ci-xeon (inicio) ---$/,/^# --- php-ci-xeon (fin) ---$/p'` (`:12`); reemplaza los sha del
  bloque por los de contenidos falsos con `sed -i` (`:23`); PATH = solo `$BIN` con symlinks a las utilidades
  reales necesarias (`:56-58`); curl falso (`:27-38`) que registra `curl $*` en `$STUB_LOG`, parsea `-o`/`-m`/
  `--retry`/`--speed-limit`/`--speed-time`, devuelve 22 si `STUB_FALLA=curl` y escribe contenido según la URL
  (`STUB_TAR_MALO=1` agrega bytes para romper el sha). Corre con `PATH="$BIN" run --separate-stderr "$BIN/bash" -c`.
  Ojo: `mktemp` debe estar entre los symlinks (lo usa `run --separate-stderr`).
- `tests/test-espejo-ffmpeg.bats` (`:43-49`): test de "el bloque fija el tag y los sha256" con `grep -q` literal.
  Mismo patrón en `test-php-imagen.bats:83-90`. Es el test que obliga a que los sha vivan en el repo.
- Otros: `test-descargas-apt-curl.bats`, `test-root-curlrc.bats`, `test-yq-imagen.bats` (curl falso similar).
- Alertas: `notificador-telegram.sh:56-85` solo lee `/var/lib/ci-xeon-mantenimiento/ultimo` (el de la imagen);
  **no lee `/var/lib/ci-xeon-mantenimiento/cache`** (`actualizar-cache.sh:171-178`). Hoy un fallo de la caché
  nocturna no avisa por Telegram. El mensaje de `terminar` (`actualizar-cache.sh:185`) ya dice "Sigue la caché
  anterior", y de hecho publicar es atómico (`publicar_cache` hace `mv -T` solo si todo salió bien).

## 4. Propuesta de plan

### 4.1 Decisión previa (alcance)
La caché no baja gitleaks/trivy/ffmpeg. Hay dos lecturas de la auditoría; recomiendo hacer ambas por orden:
1. **Lo que baja la caché hoy** (Node, composer sin shasum, playwright): endurecer (4.4).
2. **gitleaks y trivy**: hornearlos en la imagen dorada (`provisionar.sh`) o en la caché (`toolcache/bin/`) con sha
   fijo, para que los workflows dejen de bajarlos. Hornear en la caché tiene la ventaja de la actualización nocturna
   y de que el squashfs es de solo lectura; en la imagen, de que el patrón (yq/PHP/ffmpeg) ya existe y los jobs
   los ven en el PATH sin cambiar workflows. **Recomiendo la imagen** (mantenimiento semanal, patrón existente,
   extra no fatal) y, en una segunda fase, que `hefesto-scaffold` y los MVP dejen de bajarlos (cambio en otros
   repos: fuera de ci-xeon, y los MVP son Hefesto, no mezclar con muni).

### 4.2 Helper compartido
Hoy `provisionar.sh` es **el único archivo del guest que llega a la imagen** (plan `descargas-vm`: lo copian
`actualizar-imagen.sh:132-135` e `instalar-host.sh:132,303-315`) y `construir-cache.sh` es otro archivo suelto que
`actualizar-cache.sh:127` copia a la VM. No hay mecanismo para compartir una biblioteca. Dos opciones:
- **A (recomendada, mínima): duplicar, con test de paridad.** Un bloque `# --- descarga-ci-xeon (inicio/fin) ---`
  idéntico en ambos scripts (`descargar_verificado <url> <destino> <sha256>`, sin prefijo "PHP:", con `log` del
  script que lo incluya) y un test bats que extrae los dos bloques y exige `diff` vacío. Costo: ~15 líneas
  duplicadas; ninguna ruta de copia nueva; cero riesgo de que root ejecute algo editable.
- B: `guest/lib-descargas.sh` copiado a la VM junto a cada script. Exige tocar `actualizar-imagen.sh`,
  `instalar-host.sh` y `actualizar-cache.sh` (3 rutas de copia) y la regla "root nunca ejecuta algo que cesar edita"
  (copia root:root en `/usr/local/lib/ci-xeon/`). Más superficie para ahorrarse 15 líneas. No lo haría ahora.

Firma: `descargar_verificado <url> <destino> <sha256>` -> 0 si bajó y coincide; si no, borra `<destino>`, loguea el
motivo y devuelve 1. Sin `eval`; sha validado con `^[0-9a-f]{64}$` antes de bajar (como `instalar_yq`, `:133`);
destino por `mktemp` en directorio propio; flags: `-fsSL --retry 3 --retry-all-errors --connect-timeout 20
--speed-limit 1000 --speed-time 60 -m 600` (los de `:299`/`:518`).

### 4.3 Tabla de versiones y sha
En el propio script, junto al uso (como `YQ_*` y `PHP_*`), no en `config.sh`: `config.sh` lo lee root pero también se
sobreescribe por entorno (`${VAR:-...}`), y un sha sobreescribible por env anula el propósito. Un bloque por
herramienta, con la fecha y el comando para actualizarlo en el comentario:

```
GITLEAKS_VERSION=8.30.1
GITLEAKS_SHA256=551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb   # linux_x64.tar.gz
TRIVY_VERSION=0.74.0     # o 0.77.0 si se decide subir; ver abajo
TRIVY_SHA256=2ae6fe3ee734b7fdf11335663e18c75ea12dccc76062f09f164a3b0f8be4371a      # Linux-64bit.tar.gz
```
- Mantener trivy en 0.74.0 (el que usa hefesto-scaffold) y subir a 0.77.0 aparte, para no mezclar verificación y
  actualización. gitleaks 8.18.4 (MVP) solo si se decide cubrir esos repos: `ba6dbb65...28e7d`.
- Para Node (flotante): o se fija `NODE_VERSIONS="20.x.y 22.x.y 24.x.y 26.x.y"` con sha por tarball (hay que subirlo a
  mano; la caché pierde su ventaja de "última parche"), o se mantiene flotante y se **verifica la firma GPG de
  `SHASUMS256.txt.sig`** con las claves de los releasers de Node fijadas por huella en el repo. Recomiendo lo
  segundo; es la única forma de que el sha no venga del mismo origen. Decisión de César.
- Composer: si el lock no trae `shasum`, hoy se acepta sin verificar; opción: contarlo y avisar en INFO, no fijable.

### 4.4 Qué pasa ante un mismatch
Comportamiento deseado: **la caché publicada no cambia y se alerta.**
- `publicar_cache` ya es atómica (`mv -T` al final) y `terminar` ya deja `RESULTADO=fallo ... Sigue la caché
  anterior` (`actualizar-cache.sh:185`). Falta que la VM **falle de verdad** en un mismatch de herramienta fijada:
  hoy en `construir-cache.sh` un fallo de Node solo hace `log` y sigue (`:306-308`), publica un squashfs sin Node.
  Para las descargas con sha fijo: `falla "sha256 distinto en <x>"` (exit 1, sin `CACHE-OK`) -> `actualizar-cache.sh:162`
  detecta que no hay `CACHE-OK`, sale con 1 y se conserva el squashfs anterior.
- Distinguir "descarga fallida (red)" de "sha distinto (posible manipulación)": el segundo debe llevar marca
  propia `ci-xeon-cache: SHA-DISTINTO <archivo>` para que el host lo copie al DETALLE (hoy `:162` ya hace
  `grep 'ci-xeon-cache:' | tail -15`).
- **Alerta:** ampliar `notificador-telegram.sh` (`:56-85`) con el mismo bloque para
  `/var/lib/ci-xeon-mantenimiento/cache` (hoy ignorado), con avisado por ID y aviso diario si no hay `ok` hace >2
  días. Sin esto el "alertar" de la auditoría no existe.
- No se reintenta ni se baja "otra versión" ante un mismatch.

### 4.5 Tests bats a escribir
Nuevo `tests/test-descargas-verificadas.bats` (modelo `test-php-imagen.bats`: extraer bloque entre marcas, PATH
aislado, curl falso con `STUB_LOG`):
1. `descargar_verificado`: sha correcto -> rc 0 y el archivo existe.
2. sha distinto -> rc 1, **el destino no existe** y el log dice "sha256 distinto".
3. curl falla (`STUB_FALLA=curl`) -> rc 1, no queda archivo.
4. sha mal formado (no 64 hex) -> rc 1 sin llamar a curl (`grep -c '^curl' $STUB_LOG` = 0).
5. el curl lleva `--retry-all-errors`, `--speed-limit 1000`, `--speed-time 60` y `-m` (comprobar `$STUB_LOG`).
6. paridad: el bloque de `provisionar.sh` y el de `construir-cache.sh` son idénticos (`diff`).
7. tabla: `GITLEAKS_SHA256` y `TRIVY_SHA256` son `^[0-9a-f]{64}$` y los literales coinciden con los de esta sección
   (patrón de `test-espejo-ffmpeg.bats:43-49`).
8. hornear gitleaks/trivy: el tarball falso con sha correcto se instala (extrae el binario a `$BIN_DESTINO`); con sha
   alterado no se instala y el destino anterior queda intacto; el fallo no tumba la provisión (patrón
   `instalar_como_extra`, `test-php-imagen.bats:71-81`) y emite `...-HORNEADO-FALLO`.
9. caché: Node con `SHASUMS256.txt` que no coincide -> `construir-cache.sh` sale 1 (hoy solo loguea) y
   `actualizar-cache.sh` conserva `cache-deps.img` anterior y escribe `RESULTADO=fallo`. Requiere antes mover el
   bloque de Node a una función sobre el gancho `CI_CACHE_SOLO_FUNCIONES` (hoy no es probable).
10. notificador: un `cache` con `RESULTADO=fallo` y ID nuevo envía un aviso una sola vez (patrón de
    `test-alertas-enviar.bats`, con `MANT_RESULTADO` apuntando a un archivo de prueba).

### 4.6 Orden sugerido y riesgos
1. Esperar o rebasar sobre PR #41 (el helper aún no está en `main`; el worktree se movió durante la lectura).
2. Extraer `descargar_verificado` sin prefijo "PHP:" y adaptar PHP/ffmpeg (sin cambiar comportamiento).
3. Hornear gitleaks y trivy con sha fijos en `provisionar.sh` (extra no fatal, marcas `GITLEAKS-OK/FALLO`).
4. Hacer fatal el mismatch en la caché y alertar (4.4); decidir Node (4.3).
5. Fase 2, otros repos: que los workflows usen el binario horneado.
Riesgos: un sha viejo falla el horneado cada vez que upstream reemplaza un asset (como ya pasa con el asset `8.5` de
php-builder, `provisionar.sh:281-284`); las releases de gitleaks/trivy son inmutables, así que aquí es poco probable.
Un sha fijo en el repo es un cambio de código a mano por cada subida: documentar el comando de la sección 2 en
`docs/imagen-dorada.md`. Esto no verifica la procedencia (si el release se publicara comprometido, el sha fijado hoy
sigue siendo el bueno): para trivy se puede además verificar `*.sigstore.json` con cosign, fuera de alcance aquí.
